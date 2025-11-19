# Keywords Index: posting_merger_ut.cpp

**Source:** `src/unit_test/storage/invertedindex/posting_merger_ut.cpp`
**Total Keywords:** 204

---


## A

### `AppendValue`

```
        Value v = Value::MakeVarchar(std::string(paragraphs[i]));
        column->AppendValue(v);
    }
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `append`

```
    std::string dict_file = index_prefix;
    dict_file.append(DICT_SUFFIX);

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `auto`

```
    for (size_t i = 0; i < base_names.size(); ++i) {
        auto base_name = base_names[i];
        auto row_id = row_ids[i];
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)


## B

### `BUFFER_SIZE_`

```
    optionflag_t flag_{OPTION_FLAG_ALL};
    static constexpr size_t BUFFER_SIZE_ = 1024;
    std::string config_path_{};
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class PostingMergerTest : public BaseTestParamStr {
public:
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `Basic`

```

TEST_P(PostingMergerTest, Basic) {
    // using namespace infinity;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `base_name`

```

    std::string dst_base_name = "merged_index";
    std::filesystem::path path = std::filesystem::path(index_dir) / dst_base_name;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `base_names`

```

    std::vector<std::string> base_names = {"chunk1", "chunk2"};
    std::vector<RowID> row_ids = {RowID{0U, 0U}, RowID{0U, 1U}};
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `base_row_id`

```
            }
            RowID base_row_id = row_ids[i];
            u32 id_offset = base_row_id - merge_base_rowid;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :posting_merger;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)


## C

### `ColumnIndexMerger`

```
            if (read_count != (size_t)file_size) {
                UnrecoverableError("ColumnIndexMerger: when loading column length file, read_count ...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `ColumnVector`

```

    std::shared_ptr<ColumnVector> column = ColumnVector::Make(std::make_shared<DataType>(LogicalType::kVarchar));
    column->Initialize();
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `CreateIndex`

```
protected:
    void CreateIndex();

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `char`

```

    const char *paragraphs[] = {
        R"#(A)#",
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `chunk1`

```

    MemoryIndexer indexer1(GetFullDataDir(), "chunk1", RowID(0U, 0U), flag_, "standard");
    indexer1.Insert(column, 0, 1);
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `chunk2`

```

    MemoryIndexer indexer2(GetFullDataDir(), "chunk2", RowID(0U, 1U), flag_, "standard");
    indexer2.Insert(column, 1, 1);
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `class`

```

class PostingMergerTest : public BaseTestParamStr {
public:
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `clear`

```
        PersistResultHandler handler(pm);
        unsafe_column_length_array.clear();
        for (u32 i = 0; i < base_names.size(); ++i) {
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `column`

```
import :memory_indexer;
import :column_vector;
import :value;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `column_index_iterator`

```
            auto segment_term_posting1 = std::make_unique<SegmentTermPosting>(index_dir, base_name, row_id, flag_);
            auto column_index_iter...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `column_index_iterator_`

```
            auto segment_term_posting1 = std::make_unique<SegmentTermPosting>(index_dir, base_name, row_id, flag_);
            auto column_index_iter...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `column_index_merger`

```
import :posting_decoder;
import :column_index_merger;
import :infinity_exception;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `column_index_reader`

```
import :index_defines;
import :column_index_reader;
import :posting_iterator;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `column_inverter`

```
import :value;
import :column_inverter;
import :index_defines;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `column_len_file`

```
        for (u32 i = 0; i < base_names.size(); ++i) {
            std::string column_len_file = (std::filesystem::path(index_dir) / base_names[i]).str...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `column_length_array`

```

    VectorWithLock<u32> column_length_array;
    std::vector<u32> &unsafe_column_length_array = column_length_array.UnsafeVec();
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `column_length_io`

```
import :posting_list_format;
import :column_length_io;
import :posting_decoder;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `column_vector`

```
import :memory_indexer;
import :column_vector;
import :value;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `config_path_`

```
    static constexpr size_t BUFFER_SIZE_ = 1024;
    std::string config_path_{};
};
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `const`

```
    optionflag_t flag_{OPTION_FLAG_ALL};
    static constexpr size_t BUFFER_SIZE_ = 1024;
    std::string config_path_{};
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `constexpr`

```
    optionflag_t flag_{OPTION_FLAG_ALL};
    static constexpr size_t BUFFER_SIZE_ = 1024;
    std::string config_path_{};
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)


## D

### `DICT_SUFFIX`

```
    std::string dict_file = index_prefix;
    dict_file.append(DICT_SUFFIX);

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `DataType`

```

    std::shared_ptr<ColumnVector> column = ColumnVector::Make(std::make_shared<DataType>(LogicalType::kVarchar));
    column->Initialize();
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `DecodePosList`

```
                u32 pos_list_buf[1000];
                auto pos_num = decoder->DecodePosList(pos_list_buf, 1000);
                u32 pos = 0;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `Dump`

```
    indexer1.Insert(column, 0, 1);
    indexer1.Dump();

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `data`

```

import data_type;
import internal_types;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `data_type`

```

import data_type;
import internal_types;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `decoder`

```
import :column_length_io;
import :posting_decoder;
import :column_index_merger;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `delete`

```
        if (!segment_term_posting->HasNext()) {
            delete segment_term_posting;
        } else {
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `dict_file`

```
    std::string index_prefix = path.string();
    std::string dict_file = index_prefix;
    dict_file.append(DICT_SUFFIX);
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `doc_ids`

```
        std::string term;
        std::vector<RowID> doc_ids;
        std::vector<u32> tfs;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `dst_base_name`

```

    std::string dst_base_name = "merged_index";
    std::filesystem::path path = std::filesystem::path(index_dir) / dst_base_name;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
            while (column_index_iterator->Next(term_str, decoder)) {
                EXPECT_EQ(term_str, expected_term);
                u32 pos_list_...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `ExpectedPosting`

```
public:
    struct ExpectedPosting {
        std::string term;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `else`

```
            delete segment_term_posting;
        } else {
            segment_term_postings.push_back(segment_term_posting);
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `expected_pos`

```

    std::vector<std::vector<u32>> expected_pos{{0}, {0, 1}};
    for (size_t i = 0; i < base_names.size(); ++i) {
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `expected_term`

```
        {
            std::string expected_term("a");
            auto segment_term_posting1 = std::make_unique<SegmentTermPosting>(index_dir, base_na...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)


## F

### `FileAccessMode`

```
            u32 id_offset = base_row_id - merge_base_rowid;
            auto [file_handle, status] = VirtualStore::Open(real_column_len_file, FileAcce...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `FileSize`

```
            }
            const i64 file_size = file_handle->FileSize();
            u32 file_read_array_len = file_size / sizeof(u32);
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `file`

```
import :virtual_store;
import :file_writer;
import :term_meta;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `file_handle`

```
import :persist_result_handler;
import :local_file_handle;

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `file_read_array_len`

```
            const i64 file_size = file_handle->FileSize();
            u32 file_read_array_len = file_size / sizeof(u32);
            unsafe_column_le...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `file_size`

```
            }
            const i64 file_size = file_handle->FileSize();
            u32 file_read_array_len = file_size / sizeof(u32);
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `file_writer`

```
import :virtual_store;
import :file_writer;
import :term_meta;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `filesystem`

```
    std::string dst_base_name = "merged_index";
    std::filesystem::path path = std::filesystem::path(index_dir) / dst_base_name;
    std::string ind...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `flag_`

```
protected:
    optionflag_t flag_{OPTION_FLAG_ALL};
    static constexpr size_t BUFFER_SIZE_ = 1024;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `for`

```
import :index_defines;
import :posting_list_format;
import :column_length_io;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `from`

```
        // prepare column length info
        // the indexes to be merged should be from the same segment
        // otherwise the range of row_id wil...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)


## G

### `GetDF`

```
    posting_merger->Merge(segment_term_postings, merge_base_rowid);
    EXPECT_EQ(posting_merger->GetDF(), static_cast<u32>(2));
    EXPECT_EQ(posting...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `GetFullDataDir`

```

    MemoryIndexer indexer1(GetFullDataDir(), "chunk1", RowID(0U, 0U), flag_, "standard");
    indexer1.Insert(column, 0, 1);
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `GetObjCache`

```
            if (pm != nullptr) {
                PersistReadResult result = pm->GetObjCache(real_column_len_file);
                const ObjAddr &obj_...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `GetObjPath`

```
                const ObjAddr &obj_addr = handler.HandleReadResult(result);
                real_column_len_file = pm->GetObjPath(obj_addr.obj_key_);
...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `GetTotalTF`

```
    EXPECT_EQ(posting_merger->GetDF(), static_cast<u32>(2));
    EXPECT_EQ(posting_merger->GetTotalTF(), static_cast<u32>(3));
    for (auto segment_t...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)


## H

### `HandleReadResult`

```
                PersistReadResult result = pm->GetObjCache(real_column_len_file);
                const ObjAddr &obj_addr = handler.HandleReadResult(r...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `HandleWriteResult`

```
                PersistWriteResult res = pm->PutObjCache(column_len_file);
                handler.HandleWriteResult(res);
            }
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `HasNext`

```
        auto segment_term_posting = new SegmentTermPosting(index_dir, base_name, row_id, flag_);
        if (!segment_term_posting->HasNext()) {
     ...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `handler`

```
import :persistence_manager;
import :persist_result_handler;
import :local_file_handle;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         PostingMergerTest,
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `InfinityContext`

```
        // otherwise the range of row_id will be very large ( >= 2^32)
        PersistenceManager *pm = InfinityContext::instance().persistence_manage...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `Initialize`

```
    std::shared_ptr<ColumnVector> column = ColumnVector::Make(std::make_shared<DataType>(LogicalType::kVarchar));
    column->Initialize();
    for (s...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `Insert`

```
    MemoryIndexer indexer1(GetFullDataDir(), "chunk1", RowID(0U, 0U), flag_, "standard");
    indexer1.Insert(column, 0, 1);
    indexer1.Dump();
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `i64`

```
            }
            const i64 file_size = file_handle->FileSize();
            u32 file_read_array_len = file_size / sizeof(u32);
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `id_offset`

```
            RowID base_row_id = row_ids[i];
            u32 id_offset = base_row_id - merge_base_rowid;
            auto [file_handle, status] = Virtu...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :posting_merger;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `index_defines`

```
import :column_inverter;
import :index_defines;
import :column_index_reader;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `index_dir`

```

    const std::string index_dir = GetFullDataDir();

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `index_prefix`

```
    std::filesystem::path path = std::filesystem::path(index_dir) / dst_base_name;
    std::string index_prefix = path.string();
    std::string dict_...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `indexer1`

```

    MemoryIndexer indexer1(GetFullDataDir(), "chunk1", RowID(0U, 0U), flag_, "standard");
    indexer1.Insert(column, 0, 1);
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `indexer2`

```

    MemoryIndexer indexer2(GetFullDataDir(), "chunk2", RowID(0U, 1U), flag_, "standard");
    indexer2.Insert(column, 1, 1);
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `indexes`

```
        // prepare column length info
        // the indexes to be merged should be from the same segment
        // otherwise the range of row_id wil...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.posting_merger;

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;
import :persistence_manager;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.posting_merger;

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `infinity_exception`

```
import :column_index_merger;
import :infinity_exception;
import :vector_with_lock;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `info`

```
    {
        // prepare column length info
        // the indexes to be merged should be from the same segment
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `instance`

```
        // otherwise the range of row_id will be very large ( >= 2^32)
        PersistenceManager *pm = InfinityContext::instance().persistence_manage...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `internal_types`

```
import data_type;
import internal_types;
import logical_type;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)


## L

### `LENGTH_SUFFIX`

```
        for (u32 i = 0; i < base_names.size(); ++i) {
            std::string column_len_file = (std::filesystem::path(index_dir) / base_names[i]).str...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `LogicalType`

```

    std::shared_ptr<ColumnVector> column = ColumnVector::Make(std::make_shared<DataType>(LogicalType::kVarchar));
    column->Initialize();
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `large`

```
        // the indexes to be merged should be from the same segment
        // otherwise the range of row_id will be very large ( >= 2^32)
        Per...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `length`

```
import :posting_list_format;
import :column_length_io;
import :posting_decoder;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `loading`

```
            if (read_count != (size_t)file_size) {
                UnrecoverableError("ColumnIndexMerger: when loading column length file, read_count ...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `local_file_handle`

```
import :persist_result_handler;
import :local_file_handle;

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `logger`

```
import :vector_with_lock;
import :logger;
import :infinity_context;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)


## M

### `Make`

```

    std::shared_ptr<ColumnVector> column = ColumnVector::Make(std::make_shared<DataType>(LogicalType::kVarchar));
    column->Initialize();
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `MakeVarchar`

```
    for (size_t i = 0; i < num_paragraph; ++i) {
        Value v = Value::MakeVarchar(std::string(paragraphs[i]));
        column->AppendValue(v);
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `MemoryIndexer`

```

    MemoryIndexer indexer1(GetFullDataDir(), "chunk1", RowID(0U, 0U), flag_, "standard");
    indexer1.Insert(column, 0, 1);
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `Merge`

```

class PostingMergerTest : public BaseTestParamStr {
public:
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<ColumnVector> column = ColumnVector::Make(std::make_shared<DataType>(LogicalType::kVarchar));
    column->Initialize();
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `make_unique`

```
            std::string expected_term("a");
            auto segment_term_posting1 = std::make_unique<SegmentTermPosting>(index_dir, base_name, row_id...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `memory_indexer`

```
import :segment_term_posting;
import :memory_indexer;
import :column_vector;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `merge_base_rowid`

```

    auto merge_base_rowid = row_ids[0];
    for (auto &row_id : row_ids) {
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `merged`

```

    std::string dst_base_name = "merged_index";
    std::filesystem::path path = std::filesystem::path(index_dir) / dst_base_name;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `merged_index`

```

    std::string dst_base_name = "merged_index";
    std::filesystem::path path = std::filesystem::path(index_dir) / dst_base_name;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `message`

```
            if (!status.ok()) {
                UnrecoverableError(status.message());
            }
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `min`

```
    for (auto &row_id : row_ids) {
        merge_base_rowid = std::min(merge_base_rowid, row_id);
    }
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)


## N

### `NULL_CONFIG_PATH`

```
                         PostingMergerTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_C...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `Next`

```
            std::string term_str;
            while (column_index_iterator->Next(term_str, decoder)) {
                EXPECT_EQ(term_str, expected_te...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `new`

```
        }
        auto segment_term_posting = new SegmentTermPosting(index_dir, base_name, row_id, flag_);
        if (!segment_term_posting->HasNext(...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `nullptr`

```
            std::string real_column_len_file = column_len_file;
            if (pm != nullptr) {
                PersistReadResult result = pm->GetObj...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `num_paragraph`

```
    };
    const size_t num_paragraph = sizeof(paragraphs) / sizeof(char *);

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)


## O

### `OPTION_FLAG_ALL`

```
protected:
    optionflag_t flag_{OPTION_FLAG_ALL};
    static constexpr size_t BUFFER_SIZE_ = 1024;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `ObjAddr`

```
                PersistReadResult result = pm->GetObjCache(real_column_len_file);
                const ObjAddr &obj_addr = handler.HandleReadResult(r...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `Open`

```
            u32 id_offset = base_row_id - merge_base_rowid;
            auto [file_handle, status] = VirtualStore::Open(real_column_len_file, FileAcce...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `obj_addr`

```
                PersistReadResult result = pm->GetObjCache(real_column_len_file);
                const ObjAddr &obj_addr = handler.HandleReadResult(r...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `obj_key_`

```
                const ObjAddr &obj_addr = handler.HandleReadResult(result);
                real_column_len_file = pm->GetObjPath(obj_addr.obj_key_);
...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `optionflag_t`

```
protected:
    optionflag_t flag_{OPTION_FLAG_ALL};
    static constexpr size_t BUFFER_SIZE_ = 1024;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `otherwise`

```
        // the indexes to be merged should be from the same segment
        // otherwise the range of row_id will be very large ( >= 2^32)
        Per...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)


## P

### `POSTING_SUFFIX`

```
    std::string posting_file = path.string();
    posting_file.append(POSTING_SUFFIX);

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `PersistReadResult`

```
            if (pm != nullptr) {
                PersistReadResult result = pm->GetObjCache(real_column_len_file);
                const ObjAddr &obj_...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `PersistResultHandler`

```
        PersistenceManager *pm = InfinityContext::instance().persistence_manager();
        PersistResultHandler handler(pm);
        unsafe_column_le...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `PersistWriteResult`

```
            if (pm != nullptr) {
                PersistWriteResult res = pm->PutObjCache(column_len_file);
                handler.HandleWriteResult(...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `PersistenceManager`

```
        // otherwise the range of row_id will be very large ( >= 2^32)
        PersistenceManager *pm = InfinityContext::instance().persistence_manage...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `PostingDecoder`

```
            auto column_index_iterator = segment_term_posting1->column_index_iterator_;
            PostingDecoder *decoder;
            std::string t...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `PostingMerger`

```

class PostingMergerTest : public BaseTestParamStr {
public:
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `PostingMergerTest`

```

class PostingMergerTest : public BaseTestParamStr {
public:
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `PutObjCache`

```
            if (pm != nullptr) {
                PersistWriteResult res = pm->PutObjCache(column_len_file);
                handler.HandleWriteResult(...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `paragraphs`

```

    const char *paragraphs[] = {
        R"#(A)#",
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `path`

```
    static constexpr size_t BUFFER_SIZE_ = 1024;
    std::string config_path_{};
};
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `persist_result_handler`

```
import :persistence_manager;
import :persist_result_handler;
import :local_file_handle;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `persistence_manager`

```
import :infinity_context;
import :persistence_manager;
import :persist_result_handler;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `pos`

```

module infinity_core:ut.posting_merger;

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `pos_list_buf`

```
                EXPECT_EQ(term_str, expected_term);
                u32 pos_list_buf[1000];
                auto pos_num = decoder->DecodePosList(pos_...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `pos_num`

```
                u32 pos_list_buf[1000];
                auto pos_num = decoder->DecodePosList(pos_list_buf, 1000);
                u32 pos = 0;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `posting_decoder`

```
import :column_length_io;
import :posting_decoder;
import :column_index_merger;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `posting_file`

```

    std::string posting_file = path.string();
    posting_file.append(POSTING_SUFFIX);
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `posting_iterator`

```
import :column_index_reader;
import :posting_iterator;
import :virtual_store;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `posting_list_format`

```
import :index_defines;
import :posting_list_format;
import :column_length_io;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `posting_merger`

```

module infinity_core:ut.posting_merger;

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `prepare`

```
    {
        // prepare column length info
        // the indexes to be merged should be from the same segment
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `protected`

```

protected:
    void CreateIndex();
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `public`

```

class PostingMergerTest : public BaseTestParamStr {
public:
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `push_back`

```
        } else {
            segment_term_postings.push_back(segment_term_posting);
        }
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)


## R

### `Read`

```
            if (pm != nullptr) {
                PersistReadResult result = pm->GetObjCache(real_column_len_file);
                const ObjAddr &obj_...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `RowID`

```
        std::string term;
        std::vector<RowID> doc_ids;
        std::vector<u32> tfs;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `range`

```
        // the indexes to be merged should be from the same segment
        // otherwise the range of row_id will be very large ( >= 2^32)
        Per...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `read_count`

```
            unsafe_column_length_array.resize(id_offset + file_read_array_len);
            auto [read_count, _] = file_handle->Read(unsafe_column_len...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `real_column_len_file`

```
            std::string column_len_file = (std::filesystem::path(index_dir) / base_names[i]).string() + LENGTH_SUFFIX;
            std::string real_co...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `res`

```
import :persistence_manager;
import :persist_result_handler;
import :local_file_handle;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `resize`

```
            u32 file_read_array_len = file_size / sizeof(u32);
            unsafe_column_length_array.resize(id_offset + file_read_array_len);
       ...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `result`

```
import :persistence_manager;
import :persist_result_handler;
import :local_file_handle;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `row_id`

```
    std::vector<std::string> base_names = {"chunk1", "chunk2"};
    std::vector<RowID> row_ids = {RowID{0U, 0U}, RowID{0U, 1U}};
    std::vector<Segme...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `row_ids`

```
    std::vector<std::string> base_names = {"chunk1", "chunk2"};
    std::vector<RowID> row_ids = {RowID{0U, 0U}, RowID{0U, 1U}};
    std::vector<Segme...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)


## S

### `SegmentTermPosting`

```
    std::vector<RowID> row_ids = {RowID{0U, 0U}, RowID{0U, 1U}};
    std::vector<SegmentTermPosting *> segment_term_postings;

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `same`

```
        // prepare column length info
        // the indexes to be merged should be from the same segment
        // otherwise the range of row_id wil...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `segment`

```

import :segment_term_posting;
import :memory_indexer;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `segment_term_posting`

```

import :segment_term_posting;
import :memory_indexer;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `segment_term_posting1`

```
            std::string expected_term("a");
            auto segment_term_posting1 = std::make_unique<SegmentTermPosting>(index_dir, base_name, row_id...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `segment_term_postings`

```
    std::vector<RowID> row_ids = {RowID{0U, 0U}, RowID{0U, 1U}};
    std::vector<SegmentTermPosting *> segment_term_postings;

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ColumnVector> column = ColumnVector::Make(std::make_shared<DataType>(LogicalType::kVarchar));
    column->Initialize();
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `should`

```
        // prepare column length info
        // the indexes to be merged should be from the same segment
        // otherwise the range of row_id wil...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `size`

```
    optionflag_t flag_{OPTION_FLAG_ALL};
    static constexpr size_t BUFFER_SIZE_ = 1024;
    std::string config_path_{};
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `size_t`

```
    optionflag_t flag_{OPTION_FLAG_ALL};
    static constexpr size_t BUFFER_SIZE_ = 1024;
    std::string config_path_{};
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `sizeof`

```
    };
    const size_t num_paragraph = sizeof(paragraphs) / sizeof(char *);

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `standard`

```

    MemoryIndexer indexer1(GetFullDataDir(), "chunk1", RowID(0U, 0U), flag_, "standard");
    indexer1.Insert(column, 0, 1);
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `static`

```
    optionflag_t flag_{OPTION_FLAG_ALL};
    static constexpr size_t BUFFER_SIZE_ = 1024;
    std::string config_path_{};
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `static_cast`

```
    posting_merger->Merge(segment_term_postings, merge_base_rowid);
    EXPECT_EQ(posting_merger->GetDF(), static_cast<u32>(2));
    EXPECT_EQ(posting...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `status`

```
            u32 id_offset = base_row_id - merge_base_rowid;
            auto [file_handle, status] = VirtualStore::Open(real_column_len_file, FileAcce...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `std`

```
    struct ExpectedPosting {
        std::string term;
        std::vector<RowID> doc_ids;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `string`

```
    struct ExpectedPosting {
        std::string term;
        std::vector<RowID> doc_ids;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `struct`

```
public:
    struct ExpectedPosting {
        std::string term;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(PostingMergerTest, Basic) {
    // using namespace infinity;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         PostingMergerTest,
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `term`

```

import :segment_term_posting;
import :memory_indexer;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `term_meta`

```
import :file_writer;
import :term_meta;
import :index_defines;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `term_str`

```
            PostingDecoder *decoder;
            std::string term_str;
            while (column_index_iterator->Next(term_str, decoder)) {
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `testing`

```
                         PostingMergerTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_C...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `tfs`

```
        std::vector<RowID> doc_ids;
        std::vector<u32> tfs;
    };
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `the`

```
        // prepare column length info
        // the indexes to be merged should be from the same segment
        // otherwise the range of row_id wil...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)


## U

### `UnrecoverableError`

```
            if (!status.ok()) {
                UnrecoverableError(status.message());
            }
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `UnsafeVec`

```
    VectorWithLock<u32> column_length_array;
    std::vector<u32> &unsafe_column_length_array = column_length_array.UnsafeVec();
    {
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `u32`

```
        std::vector<RowID> doc_ids;
        std::vector<u32> tfs;
    };
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `unsafe_column_length_array`

```
    VectorWithLock<u32> column_length_array;
    std::vector<u32> &unsafe_column_length_array = column_length_array.UnsafeVec();
    {
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)


## V

### `VFS_OFF_CONFIG_PATH`

```
                         PostingMergerTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_C...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `Value`

```
                         PostingMergerTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_C...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `Values`

```
                         PostingMergerTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_C...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `VectorWithLock`

```

    VectorWithLock<u32> column_length_array;
    std::vector<u32> &unsafe_column_length_array = column_length_array.UnsafeVec();
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `VirtualStore`

```
            u32 id_offset = base_row_id - merge_base_rowid;
            auto [file_handle, status] = VirtualStore::Open(real_column_len_file, FileAcce...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :column_inverter;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `vector`

```
import :memory_indexer;
import :column_vector;
import :value;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `vector_with_lock`

```
import :infinity_exception;
import :vector_with_lock;
import :logger;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `very`

```
        // the indexes to be merged should be from the same segment
        // otherwise the range of row_id will be very large ( >= 2^32)
        Per...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `virtual_store`

```
import :posting_iterator;
import :virtual_store;
import :file_writer;
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `void`

```
protected:
    void CreateIndex();

```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)


## W

### `when`

```
            if (read_count != (size_t)file_size) {
                UnrecoverableError("ColumnIndexMerger: when loading column length file, read_count ...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `while`

```
            std::string term_str;
            while (column_index_iterator->Next(term_str, decoder)) {
                EXPECT_EQ(term_str, expected_te...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)

### `will`

```
        // the indexes to be merged should be from the same segment
        // otherwise the range of row_id will be very large ( >= 2^32)
        Per...
```

[↑ Back to docs](posting_merger_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
