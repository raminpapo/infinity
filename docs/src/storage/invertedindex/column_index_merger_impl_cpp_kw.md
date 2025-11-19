# Keywords Index: column_index_merger_impl.cpp

**Source:** `src/storage/invertedindex/column_index_merger_impl.cpp`
**Total Keywords:** 200

---


## A

### `Append`

```
        }
        file_handle->Append(&unsafe_column_lengths[0], sizeof(unsafe_column_lengths[0]) * unsafe_column_lengths.size());
    }
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `auto`

```

    auto merge_base_rowid = base_rowids[0];
    for (auto &row_id : base_rowids) {
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)


## B

### `base_names`

```

void ColumnIndexMerger::Merge(const std::vector<std::string> &base_names, const std::vector<RowID> &base_rowids, const std::string &dst_base_name) {
...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `base_row_id`

```
                std::filesystem::path(InfinityContext::instance().config()->DataDir()) / index_dir_ / (base_names[i] + LENGTH_SUFFIX);
            Row...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `base_rowids`

```

void ColumnIndexMerger::Merge(const std::vector<std::string> &base_names, const std::vector<RowID> &base_rowids, const std::string &dst_base_name) {
...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `binary`

```
    posting_file_writer_ = std::make_shared<FileWriter>(tmp_posting_file, 1024);
    std::ofstream ofs(tmp_fst_file.c_str(), std::ios::binary | std::i...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `bool`

```
    PersistenceManager *pm = InfinityContext::instance().persistence_manager();
    bool use_object_cache = pm != nullptr;
    if (use_object_cache) {
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `build`

```
import :persist_result_handler;
import :fst.build;

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `byte_slice`

```
import :column_index_merger;
import :byte_slice;
import :byte_slice_reader;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `byte_slice_reader`

```
import :byte_slice;
import :byte_slice_reader;
import :file_reader;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)


## C

### `ColumnIndexMerger`

```
namespace infinity {
ColumnIndexMerger::ColumnIndexMerger(const std::string &index_dir, optionflag_t flag) : index_dir_(index_dir), flag_(flag) {}

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `CreatePostingMerger`

```

std::shared_ptr<PostingMerger> ColumnIndexMerger::CreatePostingMerger() { return std::make_shared<PostingMerger>(flag_, column_lengths_); }

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `CurrentObjFinalize`

```
        handler.HandleWriteResult(result3);
        PersistWriteResult result4 = pm->CurrentObjFinalize();
        handler.HandleWriteResult(result4);
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `c_str`

```
    posting_file_writer_ = std::make_shared<FileWriter>(tmp_posting_file, 1024);
    std::ofstream ofs(tmp_fst_file.c_str(), std::ios::binary | std::i...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `clear`

```
        std::vector<u32> &unsafe_column_lengths = column_lengths_.UnsafeVec();
        unsafe_column_lengths.clear();
        PersistResultHandler han...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `column`

```

module infinity_core:column_index_merger.impl;

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `column_index_iterator`

```
import :index_full_text;
import :column_index_iterator;
import :segment_term_posting;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `column_index_merger`

```

module infinity_core:column_index_merger.impl;

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `column_len_file`

```
        for (u32 i = 0; i < base_names.size(); ++i) {
            std::string column_len_file =
                std::filesystem::path(InfinityContext:...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `column_length_file`

```
    std::string posting_file = index_prefix + POSTING_SUFFIX;
    std::string column_length_file = index_prefix + LENGTH_SUFFIX;

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `column_lengths_`

```

std::shared_ptr<PostingMerger> ColumnIndexMerger::CreatePostingMerger() { return std::make_shared<PostingMerger>(flag_, column_lengths_); }

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `config`

```
    }
    std::filesystem::path path = std::filesystem::path(InfinityContext::instance().config()->DataDir()) / index_dir_ / dst_base_name;
    std::s...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `const`

```
namespace infinity {
ColumnIndexMerger::ColumnIndexMerger(const std::string &index_dir, optionflag_t flag) : index_dir_(index_dir), flag_(flag) {}

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)


## D

### `DICT`

```
    std::string index_prefix = path.string();
    std::string dict_file = index_prefix + DICT_SUFFIX;
    std::string fst_file = dict_file + ".fst";
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `DICT_SUFFIX`

```
    std::string index_prefix = path.string();
    std::string dict_file = index_prefix + DICT_SUFFIX;
    std::string fst_file = dict_file + ".fst";
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `DataDir`

```
    }
    std::filesystem::path path = std::filesystem::path(InfinityContext::instance().config()->DataDir()) / index_dir_ / dst_base_name;
    std::s...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `Delete`

```

    LOG_INFO(fmt::format("Delete FST file: {}", tmp_fst_file));
    VirtualStore::DeleteFile(tmp_fst_file);
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `DeleteFile`

```
    LOG_INFO(fmt::format("Delete FST file: {}", tmp_fst_file));
    VirtualStore::DeleteFile(tmp_fst_file);
    if (use_object_cache) {
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `Dump`

```
    std::shared_ptr<FileWriter> dict_file_writer = std::make_shared<FileWriter>(tmp_dict_file, 1024);
    TermMetaDumper term_meta_dumpler((PostingFor...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `data`

```
            }
            auto [read_count, read_status] = file_handle->Read(unsafe_column_lengths.data() + id_offset, file_size);
            if (!re...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `defer_op`

```
import :infinity_context;
import :defer_op;
import :utility;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `dict_file`

```
    std::string index_prefix = path.string();
    std::string dict_file = index_prefix + DICT_SUFFIX;
    std::string fst_file = dict_file + ".fst";
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `dict_file_writer`

```

    std::shared_ptr<FileWriter> dict_file_writer = std::make_shared<FileWriter>(tmp_dict_file, 1024);
    TermMetaDumper term_meta_dumpler((PostingFo...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `doc_freq_`

```
    posting_merger->Dump(posting_file_writer_, term_meta);
    LOG_TRACE(fmt::format("ColumnIndexMerger::MergeTerm term: {}, term_meta.doc_freq_: {}",...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `dst_base_name`

```

void ColumnIndexMerger::Merge(const std::vector<std::string> &base_names, const std::vector<RowID> &base_rowids, const std::string &dst_base_name) {
...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)


## E

### `Empty`

```

    while (!term_posting_queue.Empty()) {
        const std::vector<SegmentTermPosting *> &merging_term_postings = term_posting_queue.GetCurrentMergi...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `empty`

```
    assert(base_names.size() == base_rowids.size());
    if (base_rowids.empty()) {
        return;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)


## F

### `FST`

```

    LOG_INFO(fmt::format("Merge from FST file: {}, to DICT file: {}", tmp_fst_file, tmp_dict_file));
    VirtualStore::Merge(tmp_dict_file, tmp_fst_f...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `FileAccessMode`

```

            auto [file_handle, open_status] = VirtualStore::Open(column_len_file, FileAccessMode::kRead);
            if (!open_status.ok()) {
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `FileSize`

```

            const u32 file_size = file_handle->FileSize();
            if (u32 file_read_array_len = file_size / sizeof(u32); unsafe_column_lengths.s...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `FileWriter`

```

    std::shared_ptr<FileWriter> dict_file_writer = std::make_shared<FileWriter>(tmp_dict_file, 1024);
    TermMetaDumper term_meta_dumpler((PostingFo...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `Finish`

```
    posting_file_writer_->Sync();
    fst_builder.Finish();

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `FstBuilder`

```
    OstreamWriter wtr(ofs);
    FstBuilder fst_builder(wtr);

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `false`

```
        PersistResultHandler handler(pm);
        PersistWriteResult result1 = pm->Persist(dict_file, tmp_dict_file, false);
        PersistWriteResul...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `file`

```
import :byte_slice_reader;
import :file_reader;
import :posting_decoder;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `file_handle`

```
import :virtual_store;
import :local_file_handle;
import :infinity_exception;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `file_read_array_len`

```
            const u32 file_size = file_handle->FileSize();
            if (u32 file_read_array_len = file_size / sizeof(u32); unsafe_column_lengths.si...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `file_reader`

```
import :byte_slice_reader;
import :file_reader;
import :posting_decoder;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `file_size`

```

            const u32 file_size = file_handle->FileSize();
            if (u32 file_read_array_len = file_size / sizeof(u32); unsafe_column_lengths.s...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `filesystem`

```
    }
    std::filesystem::path path = std::filesystem::path(InfinityContext::instance().config()->DataDir()) / index_dir_ / dst_base_name;
    std::s...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `flag`

```
namespace infinity {
ColumnIndexMerger::ColumnIndexMerger(const std::string &index_dir, optionflag_t flag) : index_dir_(index_dir), flag_(flag) {}

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `flag_`

```
namespace infinity {
ColumnIndexMerger::ColumnIndexMerger(const std::string &index_dir, optionflag_t flag) : index_dir_(index_dir), flag_(flag) {}

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `fmt`

```

    LOG_INFO(fmt::format("Merge from FST file: {}, to DICT file: {}", tmp_fst_file, tmp_dict_file));
    VirtualStore::Merge(tmp_dict_file, tmp_fst_f...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `for`

```
import :posting_decoder;
import :posting_list_format;
import :index_defines;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `format`

```
import :posting_decoder;
import :posting_list_format;
import :index_defines;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `from`

```
        // prepare column length info
        // the indexes to be merged should be from the same segment
        // otherwise the range of row_id wil...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `fst`

```
import :segment_term_posting;
import :fst.fst;
import :posting_byte_slice_reader;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `fst_builder`

```
    OstreamWriter wtr(ofs);
    FstBuilder fst_builder(wtr);

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `fst_file`

```
    std::string dict_file = index_prefix + DICT_SUFFIX;
    std::string fst_file = dict_file + ".fst";
    std::string posting_file = index_prefix + P...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)


## G

### `GetCurrentMerging`

```
    while (!term_posting_queue.Empty()) {
        const std::vector<SegmentTermPosting *> &merging_term_postings = term_posting_queue.GetCurrentMergin...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `GetObjCache`

```
            if (use_object_cache) {
                PersistReadResult result = pm->GetObjCache(column_len_file);
                const ObjAddr &obj_ad...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `GetObjPath`

```
                const ObjAddr &obj_addr = handler.HandleReadResult(result);
                column_len_file = pm->GetObjPath(obj_addr.obj_key_);
     ...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)


## H

### `HandleReadResult`

```
                PersistReadResult result = pm->GetObjCache(column_len_file);
                const ObjAddr &obj_addr = handler.HandleReadResult(result...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `HandleWriteResult`

```
                PersistWriteResult res = pm->PutObjCache(column_len_file);
                handler.HandleWriteResult(res);
            }
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `handle`

```
import :virtual_store;
import :local_file_handle;
import :infinity_exception;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `handler`

```
import :utility;
import :persist_result_handler;
import :fst.build;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)


## I

### `InfinityContext`

```
    }
    std::filesystem::path path = std::filesystem::path(InfinityContext::instance().config()->DataDir()) / index_dir_ / dst_base_name;
    std::s...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `Insert`

```

        fst_builder.Insert((u8 *)term.c_str(), term.length(), term_meta_offset);
        term_meta_offset = dict_file_writer->TotalWrittenBytes();
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `id_offset`

```
            RowID base_row_id = base_rowids[i];
            u32 id_offset = base_row_id - merge_base_rowid;

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `impl`

```

module infinity_core:column_index_merger.impl;

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `import`

```

import :column_index_merger;
import :byte_slice;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `index_defines`

```
import :posting_list_format;
import :index_defines;
import :term_meta;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `index_dir`

```
namespace infinity {
ColumnIndexMerger::ColumnIndexMerger(const std::string &index_dir, optionflag_t flag) : index_dir_(index_dir), flag_(flag) {}

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `index_dir_`

```
namespace infinity {
ColumnIndexMerger::ColumnIndexMerger(const std::string &index_dir, optionflag_t flag) : index_dir_(index_dir), flag_(flag) {}

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `index_full_text`

```
import :term_meta;
import :index_full_text;
import :column_index_iterator;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `index_prefix`

```
    std::filesystem::path path = std::filesystem::path(InfinityContext::instance().config()->DataDir()) / index_dir_ / dst_base_name;
    std::string ...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `indexes`

```
        // prepare column length info
        // the indexes to be merged should be from the same segment
        // otherwise the range of row_id wil...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:column_index_merger.impl;

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `infinity_context`

```
import :persistence_manager;
import :infinity_context;
import :defer_op;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:column_index_merger.impl;

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `infinity_exception`

```
import :local_file_handle;
import :infinity_exception;
import :vector_with_lock;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `info`

```
    {
        // prepare column length info
        // the indexes to be merged should be from the same segment
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `instance`

```
    }
    std::filesystem::path path = std::filesystem::path(InfinityContext::instance().config()->DataDir()) / index_dir_ / dst_base_name;
    std::s...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `ios`

```
    posting_file_writer_ = std::make_shared<FileWriter>(tmp_posting_file, 1024);
    std::ofstream ofs(tmp_fst_file.c_str(), std::ios::binary | std::i...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)


## L

### `LENGTH_SUFFIX`

```
    std::string posting_file = index_prefix + POSTING_SUFFIX;
    std::string column_length_file = index_prefix + LENGTH_SUFFIX;

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `LOG_INFO`

```

    LOG_INFO(fmt::format("Merge from FST file: {}, to DICT file: {}", tmp_fst_file, tmp_dict_file));
    VirtualStore::Merge(tmp_dict_file, tmp_fst_f...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `LOG_TRACE`

```
    posting_merger->Dump(posting_file_writer_, term_meta);
    LOG_TRACE(fmt::format("ColumnIndexMerger::MergeTerm term: {}, term_meta.doc_freq_: {}",...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `large`

```
        // the indexes to be merged should be from the same segment
        // otherwise the range of row_id will be very large ( >= 2^32)
        std...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `length`

```

std::shared_ptr<PostingMerger> ColumnIndexMerger::CreatePostingMerger() { return std::make_shared<PostingMerger>(flag_, column_lengths_); }

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `loading`

```
            if (read_count != file_size) {
                UnrecoverableError("ColumnIndexMerger: when loading column length file, read_count != file_...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `local_file_handle`

```
import :virtual_store;
import :local_file_handle;
import :infinity_exception;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `logger`

```
import :vector_with_lock;
import :logger;
import :persistence_manager;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)


## M

### `Merge`

```
namespace infinity {
ColumnIndexMerger::ColumnIndexMerger(const std::string &index_dir, optionflag_t flag) : index_dir_(index_dir), flag_(flag) {}

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `MergeTerm`

```

        MergeTerm(term, term_meta, merging_term_postings, merge_base_rowid);

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `MoveToNextTerm`

```
        term_meta_offset = dict_file_writer->TotalWrittenBytes();
        term_posting_queue.MoveToNextTerm();
    }
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `make_shared`

```

std::shared_ptr<PostingMerger> ColumnIndexMerger::CreatePostingMerger() { return std::make_shared<PostingMerger>(flag_, column_lengths_); }

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `merge_base_rowid`

```

    auto merge_base_rowid = base_rowids[0];
    for (auto &row_id : base_rowids) {
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `merged`

```
        // prepare column length info
        // the indexes to be merged should be from the same segment
        // otherwise the range of row_id wil...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `merging_term_postings`

```
    while (!term_posting_queue.Empty()) {
        const std::vector<SegmentTermPosting *> &merging_term_postings = term_posting_queue.GetCurrentMergin...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `message`

```
            if (!open_status.ok()) {
                UnrecoverableError(open_status.message());
            }
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `min`

```
    for (auto &row_id : base_rowids) {
        merge_base_rowid = std::min(merge_base_rowid, row_id);
    }
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {
ColumnIndexMerger::ColumnIndexMerger(const std::string &index_dir, optionflag_t flag) : index_dir_(index_dir), flag_(flag) {}
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `nullptr`

```
    PersistenceManager *pm = InfinityContext::instance().persistence_manager();
    bool use_object_cache = pm != nullptr;
    if (use_object_cache) {
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)


## O

### `ObjAddr`

```
                PersistReadResult result = pm->GetObjCache(column_len_file);
                const ObjAddr &obj_addr = handler.HandleReadResult(result...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `Open`

```

            auto [file_handle, open_status] = VirtualStore::Open(column_len_file, FileAccessMode::kRead);
            if (!open_status.ok()) {
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `OstreamWriter`

```
    std::ofstream ofs(tmp_fst_file.c_str(), std::ios::binary | std::ios::trunc);
    OstreamWriter wtr(ofs);
    FstBuilder fst_builder(wtr);
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `obj_addr`

```

    // handle persistence obj_addrs
    PersistenceManager *pm = InfinityContext::instance().persistence_manager();
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `obj_addrs`

```

    // handle persistence obj_addrs
    PersistenceManager *pm = InfinityContext::instance().persistence_manager();
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `obj_key_`

```
                const ObjAddr &obj_addr = handler.HandleReadResult(result);
                column_len_file = pm->GetObjPath(obj_addr.obj_key_);
     ...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `ofs`

```
    posting_file_writer_ = std::make_shared<FileWriter>(tmp_posting_file, 1024);
    std::ofstream ofs(tmp_fst_file.c_str(), std::ios::binary | std::i...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `ofstream`

```
    posting_file_writer_ = std::make_shared<FileWriter>(tmp_posting_file, 1024);
    std::ofstream ofs(tmp_fst_file.c_str(), std::ios::binary | std::i...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `open_status`

```

            auto [file_handle, open_status] = VirtualStore::Open(column_len_file, FileAccessMode::kRead);
            if (!open_status.ok()) {
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `optionflag_t`

```
namespace infinity {
ColumnIndexMerger::ColumnIndexMerger(const std::string &index_dir, optionflag_t flag) : index_dir_(index_dir), flag_(flag) {}

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `otherwise`

```
        // the indexes to be merged should be from the same segment
        // otherwise the range of row_id will be very large ( >= 2^32)
        std...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)


## P

### `POSTING_SUFFIX`

```
    std::string fst_file = dict_file + ".fst";
    std::string posting_file = index_prefix + POSTING_SUFFIX;
    std::string column_length_file = inde...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `Persist`

```
    // handle persistence obj_addrs
    PersistenceManager *pm = InfinityContext::instance().persistence_manager();
    bool use_object_cache = pm != ...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `PersistReadResult`

```
            if (use_object_cache) {
                PersistReadResult result = pm->GetObjCache(column_len_file);
                const ObjAddr &obj_ad...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `PersistResultHandler`

```
        unsafe_column_lengths.clear();
        PersistResultHandler handler(pm);
        for (u32 i = 0; i < base_names.size(); ++i) {
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `PersistWriteResult`

```
                    std::filesystem::path(InfinityContext::instance().config()->DataDir()) / index_dir_ / (base_names[i] + LENGTH_SUFFIX);
           ...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `PersistenceManager`

```
    // handle persistence obj_addrs
    PersistenceManager *pm = InfinityContext::instance().persistence_manager();
    bool use_object_cache = pm != ...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `PostingFormatOption`

```
    std::shared_ptr<FileWriter> dict_file_writer = std::make_shared<FileWriter>(tmp_dict_file, 1024);
    TermMetaDumper term_meta_dumpler((PostingFor...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `PostingMerger`

```

std::shared_ptr<PostingMerger> ColumnIndexMerger::CreatePostingMerger() { return std::make_shared<PostingMerger>(flag_, column_lengths_); }

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `PutObjCache`

```
                    std::filesystem::path(InfinityContext::instance().config()->DataDir()) / index_dir_ / (base_names[i] + LENGTH_SUFFIX);
           ...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `path`

```
    }
    std::filesystem::path path = std::filesystem::path(InfinityContext::instance().config()->DataDir()) / index_dir_ / dst_base_name;
    std::s...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `persist_result_handler`

```
import :utility;
import :persist_result_handler;
import :fst.build;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `persistence`

```
import :logger;
import :persistence_manager;
import :infinity_context;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `persistence_manager`

```
import :logger;
import :persistence_manager;
import :infinity_context;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `posting_byte_slice_reader`

```
import :fst.fst;
import :posting_byte_slice_reader;
import :posting_merger;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `posting_decoder`

```
import :file_reader;
import :posting_decoder;
import :posting_list_format;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `posting_file`

```
    std::string fst_file = dict_file + ".fst";
    std::string posting_file = index_prefix + POSTING_SUFFIX;
    std::string column_length_file = inde...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `posting_file_writer_`

```
    TermMetaDumper term_meta_dumpler((PostingFormatOption(flag_)));
    posting_file_writer_ = std::make_shared<FileWriter>(tmp_posting_file, 1024);
 ...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `posting_list_format`

```
import :posting_decoder;
import :posting_list_format;
import :index_defines;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `posting_merger`

```
import :posting_byte_slice_reader;
import :posting_merger;
import :virtual_store;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `prepare`

```
    {
        // prepare column length info
        // the indexes to be merged should be from the same segment
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)


## R

### `Read`

```
            if (use_object_cache) {
                PersistReadResult result = pm->GetObjCache(column_len_file);
                const ObjAddr &obj_ad...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `RowID`

```

void ColumnIndexMerger::Merge(const std::vector<std::string> &base_names, const std::vector<RowID> &base_rowids, const std::string &dst_base_name) {
...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `range`

```
        // the indexes to be merged should be from the same segment
        // otherwise the range of row_id will be very large ( >= 2^32)
        std...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `read_count`

```
            }
            auto [read_count, read_status] = file_handle->Read(unsafe_column_lengths.data() + id_offset, file_size);
            if (!re...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `read_status`

```
            }
            auto [read_count, read_status] = file_handle->Read(unsafe_column_lengths.data() + id_offset, file_size);
            if (!re...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `res`

```
import :utility;
import :persist_result_handler;
import :fst.build;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `resize`

```
            if (u32 file_read_array_len = file_size / sizeof(u32); unsafe_column_lengths.size() < id_offset + file_read_array_len) {
                u...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `result`

```
import :utility;
import :persist_result_handler;
import :fst.build;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `result1`

```
        PersistResultHandler handler(pm);
        PersistWriteResult result1 = pm->Persist(dict_file, tmp_dict_file, false);
        PersistWriteResul...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `result2`

```
        PersistWriteResult result1 = pm->Persist(dict_file, tmp_dict_file, false);
        PersistWriteResult result2 = pm->Persist(posting_file, tmp_...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `result3`

```
        PersistWriteResult result2 = pm->Persist(posting_file, tmp_posting_file, false);
        PersistWriteResult result3 = pm->Persist(column_lengt...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `result4`

```
        handler.HandleWriteResult(result3);
        PersistWriteResult result4 = pm->CurrentObjFinalize();
        handler.HandleWriteResult(result4);
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `return`

```

std::shared_ptr<PostingMerger> ColumnIndexMerger::CreatePostingMerger() { return std::make_shared<PostingMerger>(flag_, column_lengths_); }

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `row_id`

```
    auto merge_base_rowid = base_rowids[0];
    for (auto &row_id : base_rowids) {
        merge_base_rowid = std::min(merge_base_rowid, row_id);
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)


## S

### `SegmentTermPosting`

```

    SegmentTermPostingQueue term_posting_queue(index_dir_, base_names, base_rowids, flag_);
    std::string term;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `SegmentTermPostingQueue`

```

    SegmentTermPostingQueue term_posting_queue(index_dir_, base_names, base_rowids, flag_);
    std::string term;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `StringTransform`

```
        std::filesystem::path temp_dir = std::filesystem::path(InfinityContext::instance().config()->TempDir());
        tmp_dict_file = temp_dir / St...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `Sync`

```
    }
    dict_file_writer->Sync();
    posting_file_writer_->Sync();
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `same`

```
        // prepare column length info
        // the indexes to be merged should be from the same segment
        // otherwise the range of row_id wil...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `segment`

```
import :column_index_iterator;
import :segment_term_posting;
import :fst.fst;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `segment_term_posting`

```
import :column_index_iterator;
import :segment_term_posting;
import :fst.fst;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<PostingMerger> ColumnIndexMerger::CreatePostingMerger() { return std::make_shared<PostingMerger>(flag_, column_lengths_); }

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `should`

```
        // prepare column length info
        // the indexes to be merged should be from the same segment
        // otherwise the range of row_id wil...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `size`

```
void ColumnIndexMerger::Merge(const std::vector<std::string> &base_names, const std::vector<RowID> &base_rowids, const std::string &dst_base_name) {
 ...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `size_t`

```
    TermMeta term_meta;
    size_t term_meta_offset = 0;

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `sizeof`

```
            const u32 file_size = file_handle->FileSize();
            if (u32 file_read_array_len = file_size / sizeof(u32); unsafe_column_lengths.si...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `status`

```

            auto [file_handle, open_status] = VirtualStore::Open(column_len_file, FileAccessMode::kRead);
            if (!open_status.ok()) {
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `string`

```
namespace infinity {
ColumnIndexMerger::ColumnIndexMerger(const std::string &index_dir, optionflag_t flag) : index_dir_(index_dir), flag_(flag) {}

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)


## T

### `TempDir`

```
    if (use_object_cache) {
        std::filesystem::path temp_dir = std::filesystem::path(InfinityContext::instance().config()->TempDir());
        t...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `TermMeta`

```
    std::shared_ptr<FileWriter> dict_file_writer = std::make_shared<FileWriter>(tmp_dict_file, 1024);
    TermMetaDumper term_meta_dumpler((PostingFor...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `TermMetaDumper`

```
    std::shared_ptr<FileWriter> dict_file_writer = std::make_shared<FileWriter>(tmp_dict_file, 1024);
    TermMetaDumper term_meta_dumpler((PostingFor...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `TotalWrittenBytes`

```
        fst_builder.Insert((u8 *)term.c_str(), term.length(), term_meta_offset);
        term_meta_offset = dict_file_writer->TotalWrittenBytes();
   ...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `temp_dir`

```
    if (use_object_cache) {
        std::filesystem::path temp_dir = std::filesystem::path(InfinityContext::instance().config()->TempDir());
        t...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `term`

```
import :index_defines;
import :term_meta;
import :index_full_text;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `term_meta`

```
import :index_defines;
import :term_meta;
import :index_full_text;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `term_meta_dumpler`

```
    std::shared_ptr<FileWriter> dict_file_writer = std::make_shared<FileWriter>(tmp_dict_file, 1024);
    TermMetaDumper term_meta_dumpler((PostingFor...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `term_meta_offset`

```
    TermMeta term_meta;
    size_t term_meta_offset = 0;

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `term_posting_queue`

```

    SegmentTermPostingQueue term_posting_queue(index_dir_, base_names, base_rowids, flag_);
    std::string term;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `the`

```
        // prepare column length info
        // the indexes to be merged should be from the same segment
        // otherwise the range of row_id wil...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `tmp_column_length_file`

```
    std::string tmp_posting_file(posting_file);
    std::string tmp_column_length_file(column_length_file);
    std::string tmp_fst_file(fst_file);
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `tmp_dict_file`

```

    std::string tmp_dict_file(dict_file);
    std::string tmp_posting_file(posting_file);
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `tmp_fst_file`

```
    std::string tmp_column_length_file(column_length_file);
    std::string tmp_fst_file(fst_file);

```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `tmp_posting_file`

```
    std::string tmp_dict_file(dict_file);
    std::string tmp_posting_file(posting_file);
    std::string tmp_column_length_file(column_length_file);
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `trunc`

```
    posting_file_writer_ = std::make_shared<FileWriter>(tmp_posting_file, 1024);
    std::ofstream ofs(tmp_fst_file.c_str(), std::ios::binary | std::i...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)


## U

### `UnrecoverableError`

```
            if (!open_status.ok()) {
                UnrecoverableError(open_status.message());
            }
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `UnsafeVec`

```
        // otherwise the range of row_id will be very large ( >= 2^32)
        std::vector<u32> &unsafe_column_lengths = column_lengths_.UnsafeVec();
...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `u32`

```
        // otherwise the range of row_id will be very large ( >= 2^32)
        std::vector<u32> &unsafe_column_lengths = column_lengths_.UnsafeVec();
...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `unsafe_column_lengths`

```
        // otherwise the range of row_id will be very large ( >= 2^32)
        std::vector<u32> &unsafe_column_lengths = column_lengths_.UnsafeVec();
...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `use_object_cache`

```
    PersistenceManager *pm = InfinityContext::instance().persistence_manager();
    bool use_object_cache = pm != nullptr;
    if (use_object_cache) {
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `utility`

```
import :defer_op;
import :utility;
import :persist_result_handler;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)


## V

### `VirtualStore`

```

            auto [file_handle, open_status] = VirtualStore::Open(column_len_file, FileAccessMode::kRead);
            if (!open_status.ok()) {
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `vector`

```
import :infinity_exception;
import :vector_with_lock;
import :logger;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `vector_with_lock`

```
import :infinity_exception;
import :vector_with_lock;
import :logger;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `very`

```
        // the indexes to be merged should be from the same segment
        // otherwise the range of row_id will be very large ( >= 2^32)
        std...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `virtual_store`

```
import :posting_merger;
import :virtual_store;
import :local_file_handle;
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `void`

```

void ColumnIndexMerger::Merge(const std::vector<std::string> &base_names, const std::vector<RowID> &base_rowids, const std::string &dst_base_name) {
...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)


## W

### `when`

```
            if (read_count != file_size) {
                UnrecoverableError("ColumnIndexMerger: when loading column length file, read_count != file_...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `while`

```

    while (!term_posting_queue.Empty()) {
        const std::vector<SegmentTermPosting *> &merging_term_postings = term_posting_queue.GetCurrentMergi...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `will`

```
        // the indexes to be merged should be from the same segment
        // otherwise the range of row_id will be very large ( >= 2^32)
        std...
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)

### `wtr`

```
    std::ofstream ofs(tmp_fst_file.c_str(), std::ios::binary | std::ios::trunc);
    OstreamWriter wtr(ofs);
    FstBuilder fst_builder(wtr);
```

[↑ Back to docs](column_index_merger_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
