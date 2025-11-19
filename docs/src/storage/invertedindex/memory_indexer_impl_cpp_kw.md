# Keywords Index: memory_indexer_impl.cpp

**Source:** `src/storage/invertedindex/memory_indexer_impl.cpp`
**Total Keywords:** 482

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Add`

```
    if (offline) {
        PostingWriterProvider provider = [this](const std::string &term) -> std::shared_ptr<PostingWriter> { return GetOrAddPosting...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `AddPosition`

```
                last_doc_payload = doc_payload;
                posting->AddPosition(term_pos);
            }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `AddSema`

```
    inverter->InitAnalyzer(this->analyzer_);
    inverter->AddSema(sema.get());
    auto func = [this, task, inverter](int id) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Append`

```

void MemoryIndexer::AsyncInsertTop(AppendMemIndexTask *append_mem_index_task) {
    if (is_spilled_) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `AppendMemIndexBatch`

```
                                      u32 doc_count,
                                      AppendMemIndexBatch *append_batch) {
    if (is_spilled_) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `AppendMemIndexTask`

```

void MemoryIndexer::AsyncInsertTop(AppendMemIndexTask *append_mem_index_task) {
    if (is_spilled_) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `ApplyMemUseChange`

```

void MemoryIndexer::ApplyMemUseChange(MemUsageChange mem_change) {
    if (mem_change.is_add_) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `AsyncInsert`

```

void MemoryIndexer::AsyncInsertTop(AppendMemIndexTask *append_mem_index_task) {
    if (is_spilled_) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `AsyncInsertBottom`

```

void MemoryIndexer::AsyncInsertBottom(const std::shared_ptr<ColumnVector> &column_vector,
                                      u32 row_offset,
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `AsyncInsertTop`

```

void MemoryIndexer::AsyncInsertTop(AppendMemIndexTask *append_mem_index_task) {
    if (is_spilled_) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `add`

```
    }
    if (mem_usage_change.is_add_) {
        IncreaseMemoryUsage(mem_usage_change.mem_);
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `analyzer`

```
import :column_vector;
import :analyzer;
import :analyzer_pool;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `analyzer_`

```
import :analyzer;
import :analyzer_pool;
import :term;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `analyzer_pool`

```
import :analyzer;
import :analyzer_pool;
import :term;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `append_batch`

```
                                      u32 doc_count,
                                      AppendMemIndexBatch *append_batch) {
    if (is_spilled_) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `append_mem_index_task`

```

void MemoryIndexer::AsyncInsertTop(AppendMemIndexTask *append_mem_index_task) {
    if (is_spilled_) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `assert`

```

#include <cassert>
#include <cerrno>
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `auto`

```

    auto task = std::make_shared<BatchInvertTask>(seq_inserted, column_vector, row_offset, row_count, doc_count);
    if (offline) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `BaseMemIndex`

```
    mem_used_ += mem;
    BaseMemIndex::IncreaseMemoryUsageBase(mem);
}
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `BatchInvertTask`

```

    auto task = std::make_shared<BatchInvertTask>(seq_inserted, column_vector, row_offset, row_count, doc_count);
    if (offline) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `BufWriter`

```
    const size_t write_buf_size = 128000;
    buf_writer_ = std::make_unique<BufWriter>(spill_file_handle_, write_buf_size);
}
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `base_name`

```
MemoryIndexer::MemoryIndexer(const std::string &index_dir,
                             const std::string &base_name,
                             Row...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `base_name_`

```
                             const std::string &analyzer)
    : index_dir_(index_dir), base_name_(base_name), base_row_id_(base_row_id), flag_(flag), ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `base_row_id`

```
                             const std::string &base_name,
                             RowID base_row_id,
                             optionflag_t f...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `base_row_id_`

```
                             const std::string &analyzer)
    : index_dir_(index_dir), base_name_(base_name), base_row_id_(base_row_id), flag_(flag), ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `begin`

```
        auto func = [this, task, inverter](int id) {
            // LOG_INFO(fmt::format("online inverter {} begin", id));
            size_t column_l...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `bg_task`

```
import :mem_usage_change;
import :bg_task;
import :fst.build;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `binary`

```

std::unique_ptr<std::binary_semaphore> MemoryIndexer::AsyncInsert(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count) {
    i...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `binary_semaphore`

```

std::unique_ptr<std::binary_semaphore> MemoryIndexer::AsyncInsert(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count) {
    i...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `bind`

```
    std::unique_ptr<std::thread> output_thread =
        std::make_unique<std::thread>(std::bind(&MemoryIndexer::TupleListToIndexFile, this, std::ref(...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `blocking_queue`

```
import :defer_op;
import :blocking_queue;
import :persistence_manager;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `bool`

```
namespace infinity {
bool MemoryIndexer::KeyComp::operator()(const std::string &lhs, const std::string &rhs) const {
    int ret = strcmp(lhs.c_str(),...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `break`

```
        if (inverters.empty()) {
            break;
        }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `buf_writer`

```
import :mmap;
import :buf_writer;
import :profiler;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `buf_writer_`

```
    for (auto &inverter : inverters) {
        inverter->SpillSortResults(this->spill_file_handle_, this->tuple_count_, buf_writer_);
        num_runs...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `buffer_size_of_each_run`

```
    FinalSpillFile();
    constexpr u32 buffer_size_of_each_run = 2 * 1024 * 1024;
    std::unique_ptr<SortMergerTermTuple<TermTuple, u32>> merger =
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `build`

```
import :bg_task;
import :fst.build;
import :default_values;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `ChunkIndexMetaInfo`

```

const ChunkIndexMetaInfo MemoryIndexer::GetChunkIndexMetaInfo() const {
    auto [doc_cnt, term_cnt] = GetDocTermCount();
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Clear`

```
    if (posting_table_.get()) {
        posting_table_->store_.Clear();
    }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `ColumnInverter`

```
        PostingWriterProvider provider = [this](const std::string &term) -> std::shared_ptr<PostingWriter> { return GetOrAddPosting(term); };
        ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `ColumnVector`

```

void MemoryIndexer::Insert(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, bool offline) {
    if (is_spilled_) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Commit`

```
      analyzer_(analyzer), inverting_thread_pool_(infinity::InfinityContext::instance().GetFulltextInvertingThreadPool()),
      commiting_thread_pool...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `CommitOffline`

```
            if (offline) {
                memory_indexer->CommitOffline();
            } else {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `CommitSync`

```
    while (GetInflightTasks() > 0) {
        CommitSync(100);
    }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Count`

```
const ChunkIndexMetaInfo MemoryIndexer::GetChunkIndexMetaInfo() const {
    auto [doc_cnt, term_cnt] = GetDocTermCount();
    return ChunkIndexMetaInf...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `CurrentObjFinalize`

```
        handler.HandleWriteResult(result3);
        PersistWriteResult result4 = pm->CurrentObjFinalize();
        handler.HandleWriteResult(result4);
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `c_str`

```
bool MemoryIndexer::KeyComp::operator()(const std::string &lhs, const std::string &rhs) const {
    int ret = strcmp(lhs.c_str(), rhs.c_str());
    re...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>
#include <cerrno>
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `cerrno`

```
#include <cassert>
#include <cerrno>
#include <cstdio>
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `clang`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `column_inverter`

```
import :term;
import :column_inverter;
import :invert_task;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `column_length_array`

```

    std::vector<u32> &column_length_array = column_lengths_.UnsafeVec();
    file_handle->Append(&column_length_array[0], sizeof(column_length_array[...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `column_length_file`

```
    std::string dict_file = std::filesystem::path(index_dir_) / (base_name_ + DICT_SUFFIX + (spill ? SPILL_SUFFIX : ""));
    std::string column_lengt...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `column_length_sum`

```
        auto func = [this, task, inverter](int id) {
            size_t column_length_sum = inverter->InvertColumn(task->column_vector_, task->row_off...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `column_lengths`

```
    posting_table_ = std::make_shared<PostingTable>();
    prepared_posting_ = std::make_shared<PostingWriter>(posting_format_, column_lengths_);
    ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `column_lengths_`

```
    posting_table_ = std::make_shared<PostingTable>();
    prepared_posting_ = std::make_shared<PostingWriter>(posting_format_, column_lengths_);
    ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `column_vector`

```
import :posting_writer;
import :column_vector;
import :analyzer;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `column_vector_`

```
        auto func = [this, task, inverter](int id) {
            size_t column_length_sum = inverter->InvertColumn(task->column_vector_, task->row_off...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `commit_sync_lock`

```
    }
    std::unique_lock commit_sync_lock(mutex_commit_sync_share_);

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `commiting_que_size`

```
    //     size_t inverting_que_size = inverting_thread_pool_.queue_size();
    //     size_t commiting_que_size = commiting_thread_pool_.queue_size()...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `commiting_thread_pool_`

```
      analyzer_(analyzer), inverting_thread_pool_(infinity::InfinityContext::instance().GetFulltextInvertingThreadPool()),
      commiting_thread_pool...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `config`

```
    spill_full_path_ = std::filesystem::path(index_dir) / (base_name + ".tmp.merge");
    spill_full_path_ = std::filesystem::path(InfinityContext::in...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `const`

```
namespace infinity {
bool MemoryIndexer::KeyComp::operator()(const std::string &lhs, const std::string &rhs) const {
    int ret = strcmp(lhs.c_str(),...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `constexpr`

```
    FinalSpillFile();
    constexpr u32 buffer_size_of_each_run = 2 * 1024 * 1024;
    std::unique_ptr<SortMergerTermTuple<TermTuple, u32>> merger =
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `continue`

```
            if (term_length >= MAX_TUPLE_LENGTH) {
                continue;
            }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `count`

```

void MemoryIndexer::Insert(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, bool offline) {
    if (is_spilled_) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `cstdio`

```
#include <cerrno>
#include <cstdio>

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `cv_`

```
            if (append_batch->task_count_ == 0) {
                append_batch->cv_.notify_one();
            }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


## D

### `DICT`

```
    std::string posting_file = std::filesystem::path(index_dir_) / (base_name_ + POSTING_SUFFIX + (spill ? SPILL_SUFFIX : ""));
    std::string dict_f...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `DICT_SUFFIX`

```
    std::string posting_file = std::filesystem::path(index_dir_) / (base_name_ + POSTING_SUFFIX + (spill ? SPILL_SUFFIX : ""));
    std::string dict_f...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `DecreaseMemoryUsage`

```
    } else {
        DecreaseMemoryUsage(mem_usage_change.mem_);
    }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `DecreaseMemoryUsageBase`

```
    mem_used_ -= mem;
    BaseMemIndex::DecreaseMemoryUsageBase(mem);
}
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Delete`

```

        LOG_INFO(fmt::format("Delete FST file: {}", tmp_fst_file));
        VirtualStore::DeleteFile(tmp_fst_file);
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `DeleteFile`

```
        LOG_INFO(fmt::format("Delete FST file: {}", tmp_fst_file));
        VirtualStore::DeleteFile(tmp_fst_file);
    }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `DequeueBulk`

```
        std::deque<std::shared_ptr<TermTupleList>> temp_term_tuple_queue;
        term_tuple_list_queue.DequeueBulk(temp_term_tuple_queue);

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `DictionaryReader`

```

    std::shared_ptr<DictionaryReader> dict_reader = std::make_shared<DictionaryReader>(dict_file, PostingFormatOption(flag_));
    std::shared_ptr<Fi...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `DiskIndexSegmentReader`

```

// Similar to DiskIndexSegmentReader::GetSegmentPosting
void MemoryIndexer::Load() {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Dump`

```
            if (column_length_sum > 0) {
                inverter->SortForOfflineDump();
            }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `data`

```
                    term_meta_dumpler.Dump(dict_file_writer, term_meta);
                    fst_builder.Insert((u8 *)last_term.data(), last_term.leng...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `db_name_`

```
                              std::make_shared<std::string>(table_name_),
                              std::make_shared<std::string>(db_name_),
     ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `default_values`

```
import :fst.build;
import :default_values;

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `defer_lock`

```
size_t MemoryIndexer::CommitOffline(size_t wait_if_empty_ms) {
    std::unique_lock<std::mutex> lock(mutex_commit_, std::defer_lock);
    if (!lock.tr...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `defer_op`

```
import :infinity_context;
import :defer_op;
import :blocking_queue;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `deque`

```
    while (count > 0) {
        std::deque<std::shared_ptr<TermTupleList>> temp_term_tuple_queue;
        term_tuple_list_queue.DequeueBulk(temp_term_...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `diagnostic`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `dict_file`

```
    std::string posting_file = std::filesystem::path(index_dir_) / (base_name_ + POSTING_SUFFIX + (spill ? SPILL_SUFFIX : ""));
    std::string dict_f...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `dict_file_writer`

```
    std::shared_ptr<FileWriter> posting_file_writer = std::make_shared<FileWriter>(tmp_posting_file, 128000);
    std::shared_ptr<FileWriter> dict_fil...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `dict_reader`

```
import :posting_list_format;
import :dict_reader;
import :file_reader;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `disk`

```
    // 2. Generate posting
    // 3. Dump disk segment data
    // LOG_INFO(fmt::format("MemoryIndexer::OfflineDump begin, num_runs_ {}\n", num_runs_)...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `doc_cnt`

```
const ChunkIndexMetaInfo MemoryIndexer::GetChunkIndexMetaInfo() const {
    auto [doc_cnt, term_cnt] = GetDocTermCount();
    return ChunkIndexMetaInf...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `doc_count`

```
    u64 seq_inserted(0);
    u32 doc_count(0);
    {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `doc_count_`

```
        seq_inserted = seq_inserted_++;
        doc_count = doc_count_;
        doc_count_ += row_count;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `doc_id`

```
        auto func = [this, task, inverter](int id) {
            size_t column_length_sum = inverter->InvertColumn(task->column_vector_, task->row_off...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `doc_payload`

```
    u32 last_doc_id = INVALID_DOCID;
    u32 last_doc_payload = 0;
    std::unique_ptr<PostingWriter> posting;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `doc_pos_list_`

```
    u32 term_length = 0;
    u32 doc_pos_list_size = 0;

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `doc_pos_list_size`

```
    u32 term_length = 0;
    u32 doc_pos_list_size = 0;

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `doc_start_`

```
        std::shared_ptr<PostingWriter> posting = GetOrAddPosting(term);
        posting_reader->Seek(term_meta.doc_start_);
        posting->Load(post...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `dump`

```
    std::shared_ptr<FileWriter> dict_file_writer = std::make_shared<FileWriter>(tmp_dict_file, 128000);
    TermMetaDumper term_meta_dumpler((PostingF...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


## E

### `EndDocument`

```
                if (last_doc_id != INVALID_DOCID) {
                    posting->EndDocument(last_doc_id, last_doc_payload);
                }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `External`

```
    // Steps of offline dump:
    // 1. External sort merge
    // 2. Generate posting
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `else`

```
        inverting_thread_pool_.push(std::move(func));
    } else {
        // mem trace : the column_lengths_;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `emplace_back`

```
        std::make_unique<std::thread>(std::bind(&MemoryIndexer::TupleListToIndexFile, this, std::ref(merger)));
    threads.emplace_back(std::move(out...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `empty`

```

size_t MemoryIndexer::CommitOffline(size_t wait_if_empty_ms) {
    std::unique_lock<std::mutex> lock(mutex_commit_, std::defer_lock);
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `end`

```
            this->ring_sorted_.Put(task->task_seq_, inverter);
            // LOG_INFO(fmt::format("online inverter {} end", id));
        };
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `errno`

```
#include <cassert>
#include <cerrno>
#include <cstdio>
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `error`

```
            if (count < temp_term_tuple->Size()) {
                UnrecoverableError("Unexpected error in TupleListToIndexFile");
            }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `error_message`

```
    if (spill_file_handle_ == nullptr) {
        std::string error_message = fmt::format("Failed to open spill file: {}, error: {}", spill_full_path_,...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `external_sort_merger`

```
import :ring;
import :external_sort_merger;
import :file_writer;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


## F

### `FST`

```

        LOG_INFO(fmt::format("Merge from FST file: {}, to DICT file: {}", tmp_fst_file, tmp_dict_file));
        VirtualStore::Merge(tmp_dict_file, t...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Failed`

```
    if (spill_file_handle_ == nullptr) {
        std::string error_message = fmt::format("Failed to open spill file: {}, error: {}", spill_full_path_,...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `FileAccessMode`

```
    }
    auto [file_handle, status] = VirtualStore::Open(tmp_column_length_file, FileAccessMode::kWrite);
    if (!status.ok()) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `FileReader`

```
    std::shared_ptr<DictionaryReader> dict_reader = std::make_shared<DictionaryReader>(dict_file, PostingFormatOption(flag_));
    std::shared_ptr<Fil...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `FileWriter`

```

    std::shared_ptr<FileWriter> posting_file_writer = std::make_shared<FileWriter>(tmp_posting_file, 128000);
    std::shared_ptr<FileWriter> dict_fi...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `FinalSpillFile`

```
    // LOG_INFO(fmt::format("MemoryIndexer::OfflineDump begin, num_runs_ {}\n", num_runs_));
    FinalSpillFile();
    constexpr u32 buffer_size_of_ea...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Finish`

```
        dict_file_writer->Sync();
        fst_builder.Finish();

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `FstBuilder`

```
    OstreamWriter wtr(ofs);
    FstBuilder fst_builder(wtr);

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `false`

```
        PersistResultHandler handler(pm);
        PersistWriteResult result1 = pm->Persist(posting_file, tmp_posting_file, false);
        PersistWrit...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `fclose`

```
    fwrite(&tuple_count_, sizeof(u64), 1, spill_file_handle_);
    fclose(spill_file_handle_);
    tuple_count_ = 0;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `field`

```
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
#pragma clang diagnostic ignored "-Wmissing-field-initializers"
#pragma clang diagnostic ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `file_handle`

```
import :virtual_store;
import :local_file_handle;
import :mem_usage_change;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `file_reader`

```
import :dict_reader;
import :file_reader;
import :logger;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `file_writer`

```
import :external_sort_merger;
import :file_writer;
import :term_meta;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `filesystem`

```
      commiting_thread_pool_(infinity::InfinityContext::instance().GetFulltextCommitingThreadPool()), ring_sorted_(13UL) {
    assert(std::filesystem:...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `first`

```
            term_meta_dumpler.Dump(dict_file_writer, term_meta);
            const std::string &term = it->first;
            fst_builder.Insert((u8 *...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `flag`

```
                             RowID base_row_id,
                             optionflag_t flag,
                             const std::string &analyz...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `flag_`

```
                             RowID base_row_id,
                             optionflag_t flag,
                             const std::string &analyz...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `fmt`

```
    //     size_t sorted_ring_size = ring_sorted_.Size();
    //     LOG_INFO(fmt::format("doc_count {}, inverting_que_size {}, commiting_que_size {},...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `fopen`

```
void MemoryIndexer::PrepareSpillFile() {
    spill_file_handle_ = fopen(spill_full_path_.c_str(), "w");
    if (spill_file_handle_ == nullptr) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `format`

```
import :fst.fst;
import :posting_list_format;
import :dict_reader;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `found`

```
    PostingPtr posting;
    bool found = posting_store.GetOrAdd(term, posting, prepared_posting_);
    if (!found) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `from`

```
void MemoryIndexer::Commit(bool offline) {
    commiting_thread_pool_.push([offline, weak_ptr = weak_from_this()](int id) {
        if (const auto sha...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `front`

```
        while (!temp_term_tuple_queue.empty()) {
            std::shared_ptr<TermTupleList> temp_term_tuple = temp_term_tuple_queue.front();
         ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `fseek`

```
void MemoryIndexer::FinalSpillFile() {
    fseek(spill_file_handle_, 0, SEEK_SET);
    fwrite(&tuple_count_, sizeof(u64), 1, spill_file_handle_);
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `fst`

```
import :term_meta;
import :fst.fst;
import :posting_list_format;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `fst_builder`

```
    OstreamWriter wtr(ofs);
    FstBuilder fst_builder(wtr);

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `func`

```
        inverter->InitAnalyzer(this->analyzer_);
        auto func = [this, task, inverter](int id) {
            size_t column_length_sum = inverter-...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `fwrite`

```
    fseek(spill_file_handle_, 0, SEEK_SET);
    fwrite(&tuple_count_, sizeof(u64), 1, spill_file_handle_);
    fclose(spill_file_handle_);
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


## G

### `Generate`

```
        for (auto &inverter : inverters) {
            mem_usage_change.Add(inverter->GeneratePosting());
            num_generated += inverter->GetMe...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `GeneratePosting`

```
        for (auto &inverter : inverters) {
            mem_usage_change.Add(inverter->GeneratePosting());
            num_generated += inverter->GetMe...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `GetBatch`

```
    std::vector<std::shared_ptr<ColumnInverter>> inverters;
    this->ring_sorted_.GetBatch(inverters, wait_if_empty_ms);
    size_t num = inverters.s...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `GetChunkIndexMetaInfo`

```

const ChunkIndexMetaInfo MemoryIndexer::GetChunkIndexMetaInfo() const {
    auto [doc_cnt, term_cnt] = GetDocTermCount();
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `GetDF`

```
            const MemoryIndexer::PostingPtr posting_writer = it->second;
            TermMeta term_meta(posting_writer->GetDF(), posting_writer->GetTo...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `GetDocTermCount`

```
const ChunkIndexMetaInfo MemoryIndexer::GetChunkIndexMetaInfo() const {
    auto [doc_cnt, term_cnt] = GetDocTermCount();
    return ChunkIndexMetaInf...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `GetFulltextCommitingThreadPool`

```
      analyzer_(analyzer), inverting_thread_pool_(infinity::InfinityContext::instance().GetFulltextInvertingThreadPool()),
      commiting_thread_pool...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `GetFulltextInvertingThreadPool`

```
    : index_dir_(index_dir), base_name_(base_name), base_row_id_(base_row_id), flag_(flag), posting_format_(PostingFormatOption(flag_)),
      analyze...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `GetInflightTasks`

```
MemoryIndexer::~MemoryIndexer() {
    while (GetInflightTasks() > 0) {
        CommitSync(100);
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `GetInfo`

```

MemIndexTracerInfo MemoryIndexer::GetInfo() const {
    return MemIndexTracerInfo(std::make_shared<std::string>(index_name_),
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `GetMerged`

```
            mem_usage_change.Add(inverter->GeneratePosting());
            num_generated += inverter->GetMerged();

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `GetOrAdd`

```
    if (offline) {
        PostingWriterProvider provider = [this](const std::string &term) -> std::shared_ptr<PostingWriter> { return GetOrAddPosting...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `GetOrAddPosting`

```
    if (offline) {
        PostingWriterProvider provider = [this](const std::string &term) -> std::shared_ptr<PostingWriter> { return GetOrAddPosting...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `GetSegmentPosting`

```

// Similar to DiskIndexSegmentReader::GetSegmentPosting
void MemoryIndexer::Load() {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `GetTotalTF`

```
            const MemoryIndexer::PostingPtr posting_writer = it->second;
            TermMeta term_meta(posting_writer->GetDF(), posting_writer->GetTo...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `generated`

```
    }
    size_t num_generated = 0;
    std::vector<std::shared_ptr<ColumnInverter>> inverters;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `get`

```
    inverter->InitAnalyzer(this->analyzer_);
    inverter->AddSema(sema.get());
    auto func = [this, task, inverter](int id) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


## H

### `HandleWriteResult`

```
        PersistWriteResult result3 = pm->Persist(column_length_file, tmp_column_length_file, false);
        handler.HandleWriteResult(result1);
     ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `handler`

```
import :utility;
import :persist_result_handler;
import :virtual_store;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


## I

### `INVALID_DOCID`

```
    std::string_view last_term;
    u32 last_doc_id = INVALID_DOCID;
    u32 last_doc_payload = 0;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `IncreaseMemoryUsage`

```
        // mem trace : the column_lengths_;
        IncreaseMemoryUsage(sizeof(u32) * row_count);
        PostingWriterProvider provider = [this](cons...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `IncreaseMemoryUsageBase`

```
    mem_used_ += mem;
    BaseMemIndex::IncreaseMemoryUsageBase(mem);
}
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `InfinityContext`

```
    : index_dir_(index_dir), base_name_(base_name), base_row_id_(base_row_id), flag_(flag), posting_format_(PostingFormatOption(flag_)),
      analyze...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `InitAnalyzer`

```
        auto inverter = std::make_shared<ColumnInverter>(provider, column_lengths_);
        inverter->InitAnalyzer(this->analyzer_);
        auto fun...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Insert`

```

void MemoryIndexer::Insert(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, bool offline) {
    if (is_spilled_) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `InsertGap`

```

void MemoryIndexer::InsertGap(u32 row_count) {
    if (is_spilled_) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `InvertColumn`

```
        auto func = [this, task, inverter](int id) {
            size_t column_length_sum = inverter->InvertColumn(task->column_vector_, task->row_off...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `i32`

```
    if (spill) {
        posting_file_writer->WriteVInt(i32(doc_count_));
    }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `ignored`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `import`

```

import :memory_indexer;
import :status;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `include`

```

#include <cassert>
#include <cerrno>
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `index_defines`

```
import :status;
import :index_defines;
import :posting_writer;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `index_dir`

```

MemoryIndexer::MemoryIndexer(const std::string &index_dir,
                             const std::string &base_name,
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `index_dir_`

```
                             const std::string &analyzer)
    : index_dir_(index_dir), base_name_(base_name), base_row_id_(base_row_id), flag_(flag), ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `index_name_`

```
MemIndexTracerInfo MemoryIndexer::GetInfo() const {
    return MemIndexTracerInfo(std::make_shared<std::string>(index_name_),
                        ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `index_prefix`

```
    std::filesystem::path path = std::filesystem::path(index_dir_) / base_name_;
    std::string index_prefix = path.string();
    std::string posting...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:memory_indexer.impl;

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `infinity_context`

```
import :profiler;
import :infinity_context;
import :defer_op;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:memory_indexer.impl;

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `infinity_exception`

```
import :vector_with_lock;
import :infinity_exception;
import :mmap;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `inflight_tasks_`

```
            std::unique_lock<std::mutex> lock(mutex_);
            inflight_tasks_++;
        }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `initializers`

```
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
#pragma clang diagnostic ignored "-Wmissing-field-initializers"
#pragma clang diagnostic ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `instance`

```
    : index_dir_(index_dir), base_name_(base_name), base_row_id_(base_row_id), flag_(flag), posting_format_(PostingFormatOption(flag_)),
      analyze...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `int`

```
bool MemoryIndexer::KeyComp::operator()(const std::string &lhs, const std::string &rhs) const {
    int ret = strcmp(lhs.c_str(), rhs.c_str());
    re...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `invert_task`

```
import :column_inverter;
import :invert_task;
import :ring;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `inverted_ring_size`

```
    //     size_t commiting_que_size = commiting_thread_pool_.queue_size();
    //     size_t inverted_ring_size = ring_inverted_.Size();
    //     s...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `inverter`

```
import :term;
import :column_inverter;
import :invert_task;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `inverters`

```

    std::vector<std::shared_ptr<ColumnInverter>> inverters;
    this->ring_sorted_.GetBatch(inverters, wait_if_empty_ms);
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `inverting_que_size`

```
    // if ((doc_count & 0x0FFF) == 0) {
    //     size_t inverting_que_size = inverting_thread_pool_.queue_size();
    //     size_t commiting_que_si...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `inverting_thread_pool_`

```
    : index_dir_(index_dir), base_name_(base_name), base_row_id_(base_row_id), flag_(flag), posting_format_(PostingFormatOption(flag_)),
      analyze...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `ios`

```
    std::string tmp_fst_file = tmp_dict_file + ".fst";
    std::ofstream ofs(tmp_fst_file.c_str(), std::ios::binary | std::ios::trunc);
    OstreamWri...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `is_absolute`

```
      commiting_thread_pool_(infinity::InfinityContext::instance().GetFulltextCommitingThreadPool()), ring_sorted_(13UL) {
    assert(std::filesystem:...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `is_add_`

```
    }
    if (mem_usage_change.is_add_) {
        IncreaseMemoryUsage(mem_usage_change.mem_);
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `is_spilled_`

```
void MemoryIndexer::Insert(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, bool offline) {
    if (is_spilled_) {
        ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


## J

### `JoinThreads`

```

    merger->JoinThreads(threads);
    merger->UnInitRunFile();
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `KeyComp`

```
namespace infinity {
bool MemoryIndexer::KeyComp::operator()(const std::string &lhs, const std::string &rhs) const {
    int ret = strcmp(lhs.c_str(),...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


## L

### `LENGTH_SUFFIX`

```
    std::string dict_file = std::filesystem::path(index_dir_) / (base_name_ + DICT_SUFFIX + (spill ? SPILL_SUFFIX : ""));
    std::string column_lengt...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `LOG_INFO`

```
    //     size_t sorted_ring_size = ring_sorted_.Size();
    //     LOG_INFO(fmt::format("doc_count {}, inverting_que_size {}, commiting_que_size {},...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Load`

```
    if (is_spilled_) {
        Load();
    }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `last_doc_id`

```
    std::string_view last_term;
    u32 last_doc_id = INVALID_DOCID;
    u32 last_doc_payload = 0;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `last_doc_payload`

```
    u32 last_doc_id = INVALID_DOCID;
    u32 last_doc_payload = 0;
    std::unique_ptr<PostingWriter> posting;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `last_term`

```

    std::string last_term_str;
    std::string_view last_term;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `last_term_str`

```

    std::string last_term_str;
    std::string_view last_term;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `length`

```
    posting_table_ = std::make_shared<PostingTable>();
    prepared_posting_ = std::make_shared<PostingWriter>(posting_format_, column_lengths_);
    ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `lhs`

```
namespace infinity {
bool MemoryIndexer::KeyComp::operator()(const std::string &lhs, const std::string &rhs) const {
    int ret = strcmp(lhs.c_str(),...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `local_file_handle`

```
import :virtual_store;
import :local_file_handle;
import :mem_usage_change;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `lock`

```
import :logger;
import :vector_with_lock;
import :infinity_exception;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `logger`

```
import :file_reader;
import :logger;
import :vector_with_lock;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


## M

### `MAX_TUPLE_LENGTH`

```

            if (term_length >= MAX_TUPLE_LENGTH) {
                continue;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `MakeDirectory`

```
    } else {
        Status status = VirtualStore::MakeDirectory(index_dir_);
        if (!status.ok()) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `MemIndexTracerInfo`

```

MemIndexTracerInfo MemoryIndexer::GetInfo() const {
    return MemIndexTracerInfo(std::make_shared<std::string>(index_name_),
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `MemUsageChange`

```
    std::vector<std::shared_ptr<ColumnInverter>> inverters;
    MemUsageChange mem_usage_change = {true, 0};
    while (true) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `MemUsed`

```
                              std::make_shared<std::string>(db_name_),
                              MemUsed(),
                              doc_coun...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `MemoryIndexer`

```
namespace infinity {
bool MemoryIndexer::KeyComp::operator()(const std::string &lhs, const std::string &rhs) const {
    int ret = strcmp(lhs.c_str(),...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Merge`

```
            term_cnt_ += column_length_sum;
            inverter->MergePrepare();
            inverter->Sort();
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `MergePrepare`

```
            term_cnt_ += column_length_sum;
            inverter->MergePrepare();
            inverter->Sort();
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `make_shared`

```
    assert(std::filesystem::path(index_dir).is_absolute());
    posting_table_ = std::make_shared<PostingTable>();
    prepared_posting_ = std::make_s...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `make_unique`

```
    auto task = std::make_shared<BatchInvertTask>(seq_inserted, column_vector, row_offset, row_count, doc_count);
    auto sema = std::make_unique<std...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `mem`

```

module infinity_core:memory_indexer.impl;

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `mem_`

```
import :local_file_handle;
import :mem_usage_change;
import :bg_task;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `mem_change`

```

void MemoryIndexer::ApplyMemUseChange(MemUsageChange mem_change) {
    if (mem_change.is_add_) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `mem_usage_change`

```
import :local_file_handle;
import :mem_usage_change;
import :bg_task;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `mem_used_`

```
    column_lengths_.Clear();
    DecreaseMemoryUsage(mem_used_);
    mem_used_ = 0;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `memory_indexer`

```

module infinity_core:memory_indexer.impl;

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `merge`

```
import :ring;
import :external_sort_merger;
import :file_writer;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `merged`

```
        this->ring_sorted_.GetBatch(inverters, wait_if_empty_ms);
        // num_merged = inverters.size();
        if (inverters.empty()) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `merger`

```
import :ring;
import :external_sort_merger;
import :file_writer;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `message`

```
#pragma clang diagnostic ignored "-Wmissing-field-initializers"
#pragma clang diagnostic ignored "-W#pragma-messages"

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `messages`

```
#pragma clang diagnostic ignored "-Wmissing-field-initializers"
#pragma clang diagnostic ignored "-W#pragma-messages"

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `mmap`

```
import :infinity_exception;
import :mmap;
import :buf_writer;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `move`

```
        }
        inverting_thread_pool_.push(std::move(func));
    } else {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `mtx_`

```
        {
            std::unique_lock lock(append_batch->mtx_);
            --append_batch->task_count_;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `mutex`

```
    {
        std::unique_lock<std::mutex> lock(mutex_);
        seq_inserted = seq_inserted_++;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `mutex_`

```
    {
        std::unique_lock<std::mutex> lock(mutex_);
        seq_inserted = seq_inserted_++;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `mutex_commit_`

```
size_t MemoryIndexer::CommitOffline(size_t wait_if_empty_ms) {
    std::unique_lock<std::mutex> lock(mutex_commit_, std::defer_lock);
    if (!lock.tr...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `mutex_commit_sync_share_`

```
    }
    std::unique_lock commit_sync_lock(mutex_commit_sync_share_);

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


## N

### `Next`

```

    while (dict_reader->Next(term, term_meta)) {
        std::shared_ptr<PostingWriter> posting = GetOrAddPosting(term);
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {
bool MemoryIndexer::KeyComp::operator()(const std::string &lhs, const std::string &rhs) const {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `notify_all`

```
    if (inflight_tasks_ == 0) {
        cv_.notify_all();
    }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `notify_one`

```
            if (append_batch->task_count_ == 0) {
                append_batch->cv_.notify_one();
            }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `nullptr`

```

    if (nullptr == spill_file_handle_) {
        PrepareSpillFile();
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `num`

```
    this->ring_sorted_.GetBatch(inverters, wait_if_empty_ms);
    size_t num = inverters.size();
    if (!num) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `num_generated`

```
    }
    size_t num_generated = 0;
    std::vector<std::shared_ptr<ColumnInverter>> inverters;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `num_merged`

```
        this->ring_sorted_.GetBatch(inverters, wait_if_empty_ms);
        // num_merged = inverters.size();
        if (inverters.empty()) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `num_runs_`

```
        inverter->SpillSortResults(this->spill_file_handle_, this->tuple_count_, buf_writer_);
        num_runs_++;
    }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `num_sorted`

```
    // LOG_INFO(fmt::format("MemoryIndexer::CommitSync sorted {} inverters, generated posting for {} inverters(merged to {}), inflight_tasks_ is {}",
...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


## O

### `OfflineDump`

```
            if (column_length_sum > 0) {
                inverter->SortForOfflineDump();
            }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Open`

```
    }
    auto [file_handle, status] = VirtualStore::Open(tmp_column_length_file, FileAccessMode::kWrite);
    if (!status.ok()) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `OstreamWriter`

```
    std::ofstream ofs(tmp_fst_file.c_str(), std::ios::binary | std::ios::trunc);
    OstreamWriter wtr(ofs);
    FstBuilder fst_builder(wtr);
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `offline`

```

void MemoryIndexer::Insert(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, bool offline) {
    if (is_spilled_) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `ofs`

```
    std::string tmp_fst_file = tmp_dict_file + ".fst";
    std::ofstream ofs(tmp_fst_file.c_str(), std::ios::binary | std::ios::trunc);
    OstreamWri...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `ofstream`

```
    std::string tmp_fst_file = tmp_dict_file + ".fst";
    std::ofstream ofs(tmp_fst_file.c_str(), std::ios::binary | std::ios::trunc);
    OstreamWri...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `online`

```
        auto func = [this, task, inverter](int id) {
            // LOG_INFO(fmt::format("online inverter {} begin", id));
            size_t column_l...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `open`

```
void MemoryIndexer::PrepareSpillFile() {
    spill_file_handle_ = fopen(spill_full_path_.c_str(), "w");
    if (spill_file_handle_ == nullptr) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `operator`

```
namespace infinity {
bool MemoryIndexer::KeyComp::operator()(const std::string &lhs, const std::string &rhs) const {
    int ret = strcmp(lhs.c_str(),...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `optionflag_t`

```
                             RowID base_row_id,
                             optionflag_t flag,
                             const std::string &analyz...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `output_thread`

```
    merger->Run(threads);
    std::unique_ptr<std::thread> output_thread =
        std::make_unique<std::thread>(std::bind(&MemoryIndexer::TupleListTo...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


## P

### `POSTING_SUFFIX`

```

    std::string posting_file = std::filesystem::path(index_dir_) / (base_name_ + POSTING_SUFFIX + (spill ? SPILL_SUFFIX : ""));
    std::string dict_...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Persist`

```

    PersistenceManager *pm = InfinityContext::instance().persistence_manager();
    bool use_object_cache = pm != nullptr && !spill;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `PersistResultHandler`

```
    if (use_object_cache) {
        PersistResultHandler handler(pm);
        PersistWriteResult result1 = pm->Persist(posting_file, tmp_posting_file,...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `PersistWriteResult`

```
        PersistResultHandler handler(pm);
        PersistWriteResult result1 = pm->Persist(posting_file, tmp_posting_file, false);
        PersistWrit...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `PersistenceManager`

```

    PersistenceManager *pm = InfinityContext::instance().persistence_manager();
    bool use_object_cache = pm != nullptr && !spill;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `PostingFormatOption`

```
                             const std::string &analyzer)
    : index_dir_(index_dir), base_name_(base_name), base_row_id_(base_row_id), flag_(flag), ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `PostingPtr`

```
        for (auto it = posting_store.UnsafeBegin(); it != posting_store.UnsafeEnd(); ++it) {
            const MemoryIndexer::PostingPtr posting_write...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `PostingTable`

```

MemoryIndexer::PostingTable::PostingTable() {}

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `PostingTableStore`

```
    if (posting_table_.get() != nullptr) {
        MemoryIndexer::PostingTableStore &posting_store = posting_table_->store_;
        for (auto it = po...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `PostingWriter`

```
    posting_table_ = std::make_shared<PostingTable>();
    prepared_posting_ = std::make_shared<PostingWriter>(posting_format_, column_lengths_);
    ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `PostingWriterProvider`

```
    if (offline) {
        PostingWriterProvider provider = [this](const std::string &term) -> std::shared_ptr<PostingWriter> { return GetOrAddPosting...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `PrepareSpillFile`

```
    if (nullptr == spill_file_handle_) {
        PrepareSpillFile();
    }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Put`

```
            }
            this->ring_sorted_.Put(task->task_seq_, inverter);
        };
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `path`

```
      commiting_thread_pool_(infinity::InfinityContext::instance().GetFulltextCommitingThreadPool()), ring_sorted_(13UL) {
    assert(std::filesystem:...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `persist_result_handler`

```
import :utility;
import :persist_result_handler;
import :virtual_store;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `persistence_manager`

```
import :blocking_queue;
import :persistence_manager;
import :utility;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `pop`

```

#pragma clang diagnostic pop

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `pop_front`

```
            std::shared_ptr<TermTupleList> temp_term_tuple = temp_term_tuple_queue.front();
            temp_term_tuple_queue.pop_front();
           ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `posting`

```
import :index_defines;
import :posting_writer;
import :column_vector;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `posting_file`

```

    std::string posting_file = std::filesystem::path(index_dir_) / (base_name_ + POSTING_SUFFIX + (spill ? SPILL_SUFFIX : ""));
    std::string dict_...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `posting_file_writer`

```

    std::shared_ptr<FileWriter> posting_file_writer = std::make_shared<FileWriter>(tmp_posting_file, 128000);
    std::shared_ptr<FileWriter> dict_fi...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `posting_format_`

```
                             const std::string &analyzer)
    : index_dir_(index_dir), base_name_(base_name), base_row_id_(base_row_id), flag_(flag), ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `posting_list_format`

```
import :fst.fst;
import :posting_list_format;
import :dict_reader;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `posting_reader`

```
    std::shared_ptr<DictionaryReader> dict_reader = std::make_shared<DictionaryReader>(dict_file, PostingFormatOption(flag_));
    std::shared_ptr<Fil...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `posting_store`

```
    if (posting_table_.get() != nullptr) {
        MemoryIndexer::PostingTableStore &posting_store = posting_table_->store_;
        for (auto it = po...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `posting_table_`

```
    assert(std::filesystem::path(index_dir).is_absolute());
    posting_table_ = std::make_shared<PostingTable>();
    prepared_posting_ = std::make_s...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `posting_writer`

```
import :index_defines;
import :posting_writer;
import :column_vector;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `pragma`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `prepared_posting_`

```
    posting_table_ = std::make_shared<PostingTable>();
    prepared_posting_ = std::make_shared<PostingWriter>(posting_format_, column_lengths_);
    ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `profiler`

```
import :buf_writer;
import :profiler;
import :infinity_context;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `provider`

```
    if (offline) {
        PostingWriterProvider provider = [this](const std::string &term) -> std::shared_ptr<PostingWriter> { return GetOrAddPosting...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `push`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


## Q

### `queue_size`

```
    // if ((doc_count & 0x0FFF) == 0) {
    //     size_t inverting_que_size = inverting_thread_pool_.queue_size();
    //     size_t commiting_que_si...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


## R

### `Read`

```

// Similar to DiskIndexSegmentReader::GetSegmentPosting
void MemoryIndexer::Load() {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `ReadVInt`

```
    TermMeta term_meta;
    doc_count_ = (u32)posting_reader->ReadVInt();

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Reset`

```
    }
    Reset();
}
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `RowID`

```
                             const std::string &base_name,
                             RowID base_row_id,
                             optionflag_t f...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Run`

```
    std::vector<std::unique_ptr<std::thread>> threads;
    merger->Run(threads);
    std::unique_ptr<std::thread> output_thread =
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `ref`

```
    std::filesystem::path path = std::filesystem::path(index_dir_) / base_name_;
    std::string index_prefix = path.string();
    std::string posting...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `release`

```
                for (auto sema : semas) {
                    sema->release();
                }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `remove`

```

    std::filesystem::remove(spill_full_path_);
    num_runs_ = 0;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `resize`

```
    std::vector<u32> &column_lengths = column_lengths_.UnsafeVec();
    column_lengths.resize(doc_count_);
    file_handle->Read(&column_lengths[0], s...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `result1`

```
        PersistResultHandler handler(pm);
        PersistWriteResult result1 = pm->Persist(posting_file, tmp_posting_file, false);
        PersistWrit...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `result2`

```
        PersistWriteResult result1 = pm->Persist(posting_file, tmp_posting_file, false);
        PersistWriteResult result2 = pm->Persist(dict_file, t...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `result3`

```
        PersistWriteResult result2 = pm->Persist(dict_file, tmp_dict_file, false);
        PersistWriteResult result3 = pm->Persist(column_length_file...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `result4`

```
        handler.HandleWriteResult(result3);
        PersistWriteResult result4 = pm->CurrentObjFinalize();
        handler.HandleWriteResult(result4);
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `ret`

```
bool MemoryIndexer::KeyComp::operator()(const std::string &lhs, const std::string &rhs) const {
    int ret = strcmp(lhs.c_str(), rhs.c_str());
    re...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `return`

```
    int ret = strcmp(lhs.c_str(), rhs.c_str());
    return ret < 0;
}
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `rhs`

```
namespace infinity {
bool MemoryIndexer::KeyComp::operator()(const std::string &lhs, const std::string &rhs) const {
    int ret = strcmp(lhs.c_str(),...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `ring`

```
import :invert_task;
import :ring;
import :external_sort_merger;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `ring_inverted_`

```
    //     size_t commiting_que_size = commiting_thread_pool_.queue_size();
    //     size_t inverted_ring_size = ring_inverted_.Size();
    //     s...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `ring_sorted_`

```
      analyzer_(analyzer), inverting_thread_pool_(infinity::InfinityContext::instance().GetFulltextInvertingThreadPool()),
      commiting_thread_pool...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `row_cnt_`

```
        doc_count = doc_count_;
        doc_count_ += append_mem_index_task->row_cnt_;
        ++inflight_tasks_;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `row_count`

```

void MemoryIndexer::Insert(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, bool offline) {
    if (is_spilled_) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `row_count_`

```
        auto func = [this, task, inverter](int id) {
            size_t column_length_sum = inverter->InvertColumn(task->column_vector_, task->row_off...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `row_id`

```

import row_id;

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `row_offset`

```

void MemoryIndexer::Insert(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, bool offline) {
    if (is_spilled_) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `row_offset_`

```
        auto func = [this, task, inverter](int id) {
            size_t column_length_sum = inverter->InvertColumn(task->column_vector_, task->row_off...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


## S

### `SEEK_SET`

```
void MemoryIndexer::FinalSpillFile() {
    fseek(spill_file_handle_, 0, SEEK_SET);
    fwrite(&tuple_count_, sizeof(u64), 1, spill_file_handle_);
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `SPILL_SUFFIX`

```

    std::string posting_file = std::filesystem::path(index_dir_) / (base_name_ + POSTING_SUFFIX + (spill ? SPILL_SUFFIX : ""));
    std::string dict_...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Seek`

```
        std::shared_ptr<PostingWriter> posting = GetOrAddPosting(term);
        posting_reader->Seek(term_meta.doc_start_);
        posting->Load(post...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Similar`

```

// Similar to DiskIndexSegmentReader::GetSegmentPosting
void MemoryIndexer::Load() {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Size`

```
    //     size_t commiting_que_size = commiting_thread_pool_.queue_size();
    //     size_t inverted_ring_size = ring_inverted_.Size();
    //     s...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Sort`

```
            if (column_length_sum > 0) {
                inverter->SortForOfflineDump();
            }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `SortForOfflineDump`

```
            if (column_length_sum > 0) {
                inverter->SortForOfflineDump();
            }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `SortMergerTermTuple`

```

void MemoryIndexer::TupleListToIndexFile(std::unique_ptr<SortMergerTermTuple<TermTuple, u32>> &merger) {
    auto &count = merger->Count();
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `SpillSortResults`

```
    for (auto &inverter : inverters) {
        inverter->SpillSortResults(this->spill_file_handle_, this->tuple_count_, buf_writer_);
        num_runs...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Status`

```
    } else {
        Status status = VirtualStore::MakeDirectory(index_dir_);
        if (!status.ok()) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Steps`

```
void MemoryIndexer::OfflineDump() {
    // Steps of offline dump:
    // 1. External sort merge
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `StringTransform`

```
    spill_full_path_ = std::filesystem::path(index_dir) / (base_name + ".tmp.merge");
    spill_full_path_ = std::filesystem::path(InfinityContext::in...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Sum`

```
    file_handle->Read(&column_lengths[0], sizeof(column_lengths[0]) * column_lengths.size());
    u32 column_length_sum = column_lengths_.Sum();
    t...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Sync`

```
    while (GetInflightTasks() > 0) {
        CommitSync(100);
    }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `second`

```
        for (auto it = posting_store.UnsafeBegin(); it != posting_store.UnsafeEnd(); ++it) {
            const MemoryIndexer::PostingPtr posting_write...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `segment`

```
    // 2. Generate posting
    // 3. Dump disk segment data
    // LOG_INFO(fmt::format("MemoryIndexer::OfflineDump begin, num_runs_ {}\n", num_runs_)...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `sema`

```

std::unique_ptr<std::binary_semaphore> MemoryIndexer::AsyncInsert(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count) {
    i...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `semas`

```

            if (const auto &semas = inverter->semas(); !semas.empty()) {
                for (auto sema : semas) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `seq_inserted`

```

    u64 seq_inserted(0);
    u32 doc_count(0);
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `seq_inserted_`

```
        std::unique_lock<std::mutex> lock(mutex_);
        seq_inserted = seq_inserted_++;
        doc_count = doc_count_;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `set`

```
#pragma clang diagnostic ignored "-Wunused-variable"
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
#pragma clang diagnostic ignored "-W...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `shared_ptr`

```

void MemoryIndexer::Insert(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, bool offline) {
    if (is_spilled_) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `size`

```
    // if ((doc_count & 0x0FFF) == 0) {
    //     size_t inverting_que_size = inverting_thread_pool_.queue_size();
    //     size_t commiting_que_si...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `size_t`

```
    // if ((doc_count & 0x0FFF) == 0) {
    //     size_t inverting_que_size = inverting_thread_pool_.queue_size();
    //     size_t commiting_que_si...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `sizeof`

```
        // mem trace : the column_lengths_;
        IncreaseMemoryUsage(sizeof(u32) * row_count);
        PostingWriterProvider provider = [this](cons...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `sort`

```
import :ring;
import :external_sort_merger;
import :file_writer;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `sorted`

```
      analyzer_(analyzer), inverting_thread_pool_(infinity::InfinityContext::instance().GetFulltextInvertingThreadPool()),
      commiting_thread_pool...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `sorted_ring_size`

```
    //     size_t inverted_ring_size = ring_inverted_.Size();
    //     size_t sorted_ring_size = ring_sorted_.Size();
    //     LOG_INFO(fmt::forma...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `spill`

```
    prepared_posting_ = std::make_shared<PostingWriter>(posting_format_, column_lengths_);
    spill_full_path_ = std::filesystem::path(index_dir) / (...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `spill_file_handle_`

```

    if (nullptr == spill_file_handle_) {
        PrepareSpillFile();
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `spill_full_path_`

```
    prepared_posting_ = std::make_shared<PostingWriter>(posting_format_, column_lengths_);
    spill_full_path_ = std::filesystem::path(index_dir) / (...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `start_doc_id_`

```
        auto func = [this, task, inverter](int id) {
            size_t column_length_sum = inverter->InvertColumn(task->column_vector_, task->row_off...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `static_cast`

```
        if (const auto shared_ptr = weak_ptr.lock(); shared_ptr) {
            auto *memory_indexer = static_cast<MemoryIndexer *>(shared_ptr.get());
...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `status`

```
import :memory_indexer;
import :status;
import :index_defines;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `std`

```
#include <cerrno>
#include <cstdio>

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `store`

```
import :persist_result_handler;
import :virtual_store;
import :local_file_handle;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `store_`

```
    if (posting_table_.get() != nullptr) {
        MemoryIndexer::PostingTableStore &posting_store = posting_table_->store_;
        for (auto it = po...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `strcmp`

```
bool MemoryIndexer::KeyComp::operator()(const std::string &lhs, const std::string &rhs) const {
    int ret = strcmp(lhs.c_str(), rhs.c_str());
    re...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `strerror`

```
    if (spill_file_handle_ == nullptr) {
        std::string error_message = fmt::format("Failed to open spill file: {}, error: {}", spill_full_path_,...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `string`

```
namespace infinity {
bool MemoryIndexer::KeyComp::operator()(const std::string &lhs, const std::string &rhs) const {
    int ret = strcmp(lhs.c_str(),...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `string_view`

```
    std::string last_term_str;
    std::string_view last_term;
    u32 last_doc_id = INVALID_DOCID;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


## T

### `TempDir`

```
    spill_full_path_ = std::filesystem::path(index_dir) / (base_name + ".tmp.merge");
    spill_full_path_ = std::filesystem::path(InfinityContext::in...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `TermMeta`

```
    std::shared_ptr<FileWriter> dict_file_writer = std::make_shared<FileWriter>(tmp_dict_file, 128000);
    TermMetaDumper term_meta_dumpler((PostingF...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `TermMetaDumper`

```
    std::shared_ptr<FileWriter> dict_file_writer = std::make_shared<FileWriter>(tmp_dict_file, 128000);
    TermMetaDumper term_meta_dumpler((PostingF...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `TermTuple`

```

void MemoryIndexer::TupleListToIndexFile(std::unique_ptr<SortMergerTermTuple<TermTuple, u32>> &merger) {
    auto &count = merger->Count();
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `TermTupleList`

```
    auto &count = merger->Count();
    auto &term_tuple_list_queue = merger->TermTupleListQueue();
    std::filesystem::path path = std::filesystem::p...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `TermTupleListQueue`

```
    auto &count = merger->Count();
    auto &term_tuple_list_queue = merger->TermTupleListQueue();
    std::filesystem::path path = std::filesystem::p...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `TotalWrittenBytes`

```
            posting_writer->Dump(posting_file_writer, term_meta, spill);
            size_t term_meta_offset = dict_file_writer->TotalWrittenBytes();
...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `TupleListToIndexFile`

```

void MemoryIndexer::TupleListToIndexFile(std::unique_ptr<SortMergerTermTuple<TermTuple, u32>> &merger) {
    auto &count = merger->Count();
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `table_name_`

```
    return MemIndexTracerInfo(std::make_shared<std::string>(index_name_),
                              std::make_shared<std::string>(table_name_),
  ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `task`

```
import :column_inverter;
import :invert_task;
import :ring;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `task_count_`

```
            std::unique_lock lock(append_batch->mtx_);
            --append_batch->task_count_;
            if (append_batch->task_count_ == 0) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `task_lock`

```

    std::unique_lock<std::mutex> task_lock(mutex_);
    inflight_tasks_ -= num;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `task_seq_`

```
            }
            this->ring_sorted_.Put(task->task_seq_, inverter);
        };
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `temp_term_tuple`

```
    while (count > 0) {
        std::deque<std::shared_ptr<TermTupleList>> temp_term_tuple_queue;
        term_tuple_list_queue.DequeueBulk(temp_term_...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `temp_term_tuple_queue`

```
    while (count > 0) {
        std::deque<std::shared_ptr<TermTupleList>> temp_term_tuple_queue;
        term_tuple_list_queue.DequeueBulk(temp_term_...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `term`

```
import :analyzer_pool;
import :term;
import :column_inverter;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `term_`

```
import :file_writer;
import :term_meta;
import :fst.fst;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `term_cnt`

```
            size_t column_length_sum = inverter->InvertColumn(task->column_vector_, task->row_offset_, task->row_count_, task->start_doc_id_);
       ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `term_cnt_`

```
            size_t column_length_sum = inverter->InvertColumn(task->column_vector_, task->row_offset_, task->row_count_, task->start_doc_id_);
       ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `term_length`

```

    u32 term_length = 0;
    u32 doc_pos_list_size = 0;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `term_meta`

```
import :file_writer;
import :term_meta;
import :fst.fst;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `term_meta_dumpler`

```
    std::shared_ptr<FileWriter> dict_file_writer = std::make_shared<FileWriter>(tmp_dict_file, 128000);
    TermMetaDumper term_meta_dumpler((PostingF...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `term_meta_offset`

```
            posting_writer->Dump(posting_file_writer, term_meta, spill);
            size_t term_meta_offset = dict_file_writer->TotalWrittenBytes();
...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `term_pos`

```
                u32 &doc_id = std::get<0>(temp_term_tuple->doc_pos_list_[i]);
                u32 &term_pos = std::get<1>(temp_term_tuple->doc_pos_lis...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `term_tuple_list_queue`

```
    auto &count = merger->Count();
    auto &term_tuple_list_queue = merger->TermTupleListQueue();
    std::filesystem::path path = std::filesystem::p...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `thread`

```
    : index_dir_(index_dir), base_name_(base_name), base_row_id_(base_row_id), flag_(flag), posting_format_(PostingFormatOption(flag_)),
      analyze...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `threads`

```
        std::make_unique<SortMergerTermTuple<TermTuple, u32>>(spill_full_path_.c_str(), num_runs_, buffer_size_of_each_run * num_runs_, 2);
    std::v...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `tmp`

```
    prepared_posting_ = std::make_shared<PostingWriter>(posting_format_, column_lengths_);
    spill_full_path_ = std::filesystem::path(index_dir) / (...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `tmp_column_length_file`

```
    std::string tmp_dict_file(dict_file);
    std::string tmp_column_length_file(column_length_file);

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `tmp_dict_file`

```
    std::string tmp_posting_file(posting_file);
    std::string tmp_dict_file(dict_file);
    std::string tmp_column_length_file(column_length_file);
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `tmp_dir`

```
    if (use_object_cache) {
        std::filesystem::path tmp_dir = std::filesystem::path(InfinityContext::instance().config()->TempDir());
        tm...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `tmp_fst_file`

```

    std::string tmp_fst_file = tmp_dict_file + ".fst";
    std::ofstream ofs(tmp_fst_file.c_str(), std::ios::binary | std::ios::trunc);
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `tmp_posting_file`

```
    std::string column_length_file = std::filesystem::path(index_dir_) / (base_name_ + LENGTH_SUFFIX + (spill ? SPILL_SUFFIX : ""));
    std::string t...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `trace`

```
    } else {
        // mem trace : the column_lengths_;
        IncreaseMemoryUsage(sizeof(u32) * row_count);
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `true`

```
    std::vector<std::shared_ptr<ColumnInverter>> inverters;
    MemUsageChange mem_usage_change = {true, 0};
    while (true) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `trunc`

```
    std::string tmp_fst_file = tmp_dict_file + ".fst";
    std::ofstream ofs(tmp_fst_file.c_str(), std::ios::binary | std::ios::trunc);
    OstreamWri...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `try_lock`

```
    std::unique_lock<std::mutex> lock(mutex_commit_, std::defer_lock);
    if (!lock.try_lock()) {
        return 0;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `tuple_count_`

```
    for (auto &inverter : inverters) {
        inverter->SpillSortResults(this->spill_file_handle_, this->tuple_count_, buf_writer_);
        num_runs...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


## U

### `UnInitRunFile`

```
    merger->JoinThreads(threads);
    merger->UnInitRunFile();

```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Unexpected`

```
            if (count < temp_term_tuple->Size()) {
                UnrecoverableError("Unexpected error in TupleListToIndexFile");
            }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `UnrecoverableError`

```
        if (!status.ok()) {
            UnrecoverableError(status.message());
        }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `UnsafeBegin`

```
        MemoryIndexer::PostingTableStore &posting_store = posting_table_->store_;
        for (auto it = posting_store.UnsafeBegin(); it != posting_st...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `UnsafeEnd`

```
        MemoryIndexer::PostingTableStore &posting_store = posting_table_->store_;
        for (auto it = posting_store.UnsafeBegin(); it != posting_st...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `UnsafeVec`

```

    std::vector<u32> &column_length_array = column_lengths_.UnsafeVec();
    file_handle->Append(&column_length_array[0], sizeof(column_length_array[...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `u16`

```
                u32 &term_pos = std::get<1>(temp_term_tuple->doc_pos_list_[i]);
                u16 &doc_payload = std::get<2>(temp_term_tuple->doc_po...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `u32`

```

void MemoryIndexer::Insert(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, bool offline) {
    if (is_spilled_) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `u64`

```

    u64 seq_inserted(0);
    u32 doc_count(0);
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `unique_lock`

```
    {
        std::unique_lock<std::mutex> lock(mutex_);
        seq_inserted = seq_inserted_++;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `unique_ptr`

```

std::unique_ptr<std::binary_semaphore> MemoryIndexer::AsyncInsert(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count) {
    i...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `unsafe_column_lengths`

```

    std::vector<u32> &unsafe_column_lengths = column_lengths_.UnsafeVec();
    file_handle->Append(&unsafe_column_lengths[0], sizeof(unsafe_column_le...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `use_object_cache`

```
    PersistenceManager *pm = InfinityContext::instance().persistence_manager();
    bool use_object_cache = pm != nullptr && !spill;
    if (use_objec...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `utility`

```
import :persistence_manager;
import :utility;
import :persist_result_handler;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `VirtualStore`

```
    } else {
        Status status = VirtualStore::MakeDirectory(index_dir_);
        if (!status.ok()) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `variable`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `vector`

```
import :posting_writer;
import :column_vector;
import :analyzer;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `vector_with_lock`

```
import :logger;
import :vector_with_lock;
import :infinity_exception;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `virtual_store`

```
import :persist_result_handler;
import :virtual_store;
import :local_file_handle;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `void`

```

void MemoryIndexer::Insert(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, bool offline) {
    if (is_spilled_) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Wmissing`

```
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
#pragma clang diagnostic ignored "-Wmissing-field-initializers"
#pragma clang diagnostic ...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `WriteVInt`

```
    if (spill) {
        posting_file_writer->WriteVInt(i32(doc_count_));
    }
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `Wunused`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `wait_if_empty_ms`

```

size_t MemoryIndexer::CommitOffline(size_t wait_if_empty_ms) {
    std::unique_lock<std::mutex> lock(mutex_commit_, std::defer_lock);
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `weak_from_this`

```
void MemoryIndexer::Commit(bool offline) {
    commiting_thread_pool_.push([offline, weak_ptr = weak_from_this()](int id) {
        if (const auto sha...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `weak_ptr`

```
void MemoryIndexer::Commit(bool offline) {
    commiting_thread_pool_.push([offline, weak_ptr = weak_from_this()](int id) {
        if (const auto sha...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `while`

```
MemoryIndexer::~MemoryIndexer() {
    while (GetInflightTasks() > 0) {
        CommitSync(100);
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `write`

```
import :index_defines;
import :posting_writer;
import :column_vector;
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `write_buf_size`

```

    const size_t write_buf_size = 128000;
    buf_writer_ = std::make_unique<BufWriter>(spill_file_handle_, write_buf_size);
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `written`

```

    size_t written = fwrite(&tuple_count_, sizeof(u64), 1, spill_file_handle_);
    if (written != 1) {
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `wtr`

```
    std::ofstream ofs(tmp_fst_file.c_str(), std::ios::binary | std::ios::trunc);
    OstreamWriter wtr(ofs);
    FstBuilder fst_builder(wtr);
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
