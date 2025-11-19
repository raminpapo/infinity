# Keywords Index: memory_indexer_ut.cpp

**Source:** `src/unit_test/storage/invertedindex/memory_indexer_ut.cpp`
**Total Keywords:** 386

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `ASSERT_EQ`

```
                doc_id = post_iter->SeekDoc(expected.doc_ids[j]);
                ASSERT_EQ(doc_id, expected.doc_ids[j]);
                u32 tf = pos...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `ASSERT_GT`

```
        // Pair<u64, float> res = reader.GetTotalDfAndAvgColumnLength();
        // ASSERT_GT(res.first, 0);     // row count
        // ASSERT_GT(res...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `ASSERT_TRUE`

```
            std::unique_ptr<PostingIterator> post_iter(reader.Lookup(term));
            ASSERT_TRUE(post_iter != nullptr);

```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Alternatively`

```
            R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphe...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Append`

```
                Value value = Value::MakeVarchar(paragraphs[j]);
                col_vec->AppendValue(value);
            }
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `AppendValue`

```
                Value value = Value::MakeVarchar(paragraphs[j]);
                col_vec->AppendValue(value);
            }
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `accepted`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `accepting`

```
            R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a f...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `act_pos`

```
        pos_t target_pos = 0;
        pos_t act_pos = 0;
        for (size_t j = 0; j < 7; ++j) {
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `also`

```
            R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a f...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `analyzer`

```

import :analyzer;
import :analyzer_pool;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `analyzer_pool`

```
import :analyzer;
import :analyzer_pool;
import :index_defines;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `another`

```
            R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a f...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `append`

```
    for (size_t i = 0; i < blocks.size(); ++i) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::k...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `auto`

```
        BaseTestParamStr::SetUp();
        auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto db_nam...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `automata`

```
            R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphe...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `automaton`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `avg`

```
        // ASSERT_GT(res.first, 0);     // row count
        // ASSERT_GT(res.second, 0.0f); // avg column length
        for (size_t i = 0; i < expec...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class MemoryIndexerTest : public BaseTestParamStr {
public:
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `BeginTxn`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status st...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `begin`

```
    auto index_name = std::make_shared<std::string>("idx1");
    std::vector<std::string> paragraphs1(wiki_paragraphs_.begin(), wiki_paragraphs_.begin...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `between`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `blocks`

```
    auto table_name = std::make_shared<std::string>("tb1");
    std::vector<std::shared_ptr<DataBlock>> blocks = {MakeInputBlock(wiki_paragraphs_)};

```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Check`

```

    void Check() {
        {
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Chunk`

```

TEST_P(MemoryIndexerTest, Chunk) {
    auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `ColumnDef`

```
        auto db_name = std::make_shared<std::string>("db1");
        auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logi...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `ColumnIndexReader`

```
        }
        ColumnIndexReader reader;
        reader.Open(flag_, *index_meta_);
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `ColumnVector`

```

    std::shared_ptr<ColumnVector> MakeColumnVector(const std::vector<std::string> &paragraphs, size_t repeats = 1) {
        auto col_vec = ColumnVec...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Commit`

```
            EXPECT_TRUE(status.ok());
            status = new_txn_mgr->CommitTxn(txn);
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `CommitSync`

```
        sleep(1);
        indexer1.CommitSync();
    }
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `CommitTxn`

```
            EXPECT_TRUE(status.ok());
            status = new_txn_mgr->CommitTxn(txn);
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `ConflictType`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status status = txn...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `ConstraintType`

```
        auto db_name = std::make_shared<std::string>("db1");
        auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logi...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `CreateDatabase`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status status = txn...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `CreateIndex`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), TransactionType::kCreateIndex);
            Sta...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `CreateTable`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            Sta...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `can`

```
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminology for Turing machines: an inp...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `case`

```
            R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a f...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `chrono`

```
    }
    std::this_thread::sleep_for(std::chrono::seconds(5));
    Check();
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `chunk1`

```
TEST_P(MemoryIndexerTest, SpillLoadTest) {
    auto indexer1 = std::make_unique<MemoryIndexer>(GetFullDataDir(), "chunk1", RowID(0U, 0U), flag_, "stan...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `class`

```

class MemoryIndexerTest : public BaseTestParamStr {
public:
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `col1`

```
        auto db_name = std::make_shared<std::string>("db1");
        auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logi...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `col_vec`

```
    std::shared_ptr<ColumnVector> MakeColumnVector(const std::vector<std::string> &paragraphs, size_t repeats = 1) {
        auto col_vec = ColumnVect...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `column`

```
import :posting_list_format;
import :column_vector;
import :value;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `column_def`

```
import global_resource_usage;
import column_def;
import extra_ddl_info;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `column_def1`

```
        auto db_name = std::make_shared<std::string>("db1");
        auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logi...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `column_index_merger`

```
import :column_inverter;
import :column_index_merger;
import third_party;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `column_index_reader`

```
import :memory_indexer;
import :column_index_reader;
import :posting_iterator;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `column_inverter`

```
import :posting_iterator;
import :column_inverter;
import :column_index_merger;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `column_vector`

```
import :posting_list_format;
import :column_vector;
import :value;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `computes`

```
            R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphe...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `const`

```

    std::shared_ptr<ColumnVector> MakeColumnVector(const std::vector<std::string> &paragraphs, size_t repeats = 1) {
        auto col_vec = ColumnVec...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `content`

```
            R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphe...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `contents`

```
            R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a f...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `contrasts`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `count`

```
        // Pair<u64, float> res = reader.GetTotalDfAndAvgColumnLength();
        // ASSERT_GT(res.first, 0);     // row count
        // ASSERT_GT(res...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `create`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status st...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `cur_pos`

```
                ASSERT_EQ(tf, expected.tfs[j]);
                pos_t cur_pos = 0;
                pos_t res_pos = INVALID_POSITION;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)


## D

### `DBMeta`

```
    std::vector<ExpectedPosting> expected_postings_;
    std::shared_ptr<DBMeta> db_meta_;
    std::shared_ptr<TableMeta> table_meta_;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `DISABLED_SLOW_Memory`

```

TEST_P(MemoryIndexerTest, DISABLED_SLOW_Memory) {
    auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `DISABLED_SLOW_SeekPosition`

```

TEST_P(MemoryIndexerTest, DISABLED_SLOW_SeekPosition) {
    // "A B C" repeats 7 times
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `DataBlock`

```

    std::shared_ptr<DataBlock> MakeInputBlock(const std::vector<std::string> &paragraphs, size_t repeats = 1) {
        auto data_block = DataBlock::...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `DataType`

```
        auto db_name = std::make_shared<std::string>("db1");
        auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logi...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Dump`

```
    indexer1->Insert(column_vector, 4, 1);
    indexer1->Dump(false, true);
    std::unique_ptr<MemoryIndexer> loaded_indexer = std::make_unique<Memor...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `data_block`

```
import :new_txn_manager;
import :data_block;
import :table_def;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `data_type`

```

import data_type;
import internal_types;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `db1`

```
        auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto db_name = std::make_shared<std::string>("...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `db_meta`

```
import third_party;
import :db_meta;
import :table_meta;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `db_meta_`

```
    std::vector<ExpectedPosting> expected_postings_;
    std::shared_ptr<DBMeta> db_meta_;
    std::shared_ptr<TableMeta> table_meta_;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `db_name`

```
        auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto db_name = std::make_shared<std::string>("...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `defines`

```
import :analyzer_pool;
import :index_defines;
import :posting_list_format;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `defining`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `doc_id`

```
        std::string term;
        std::vector<RowID> doc_ids;
        std::vector<u32> tfs;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `doc_ids`

```
        std::string term;
        std::vector<RowID> doc_ids;
        std::vector<u32> tfs;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `dummy`

```
            auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
            auto *txn = new_txn_mgr->BeginTxn(std:...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)


## E

### `EXPECT_TRUE`

```
            Status status = txn->CreateDatabase(*db_name, ConflictType::kError, std::make_shared<std::string>());
            EXPECT_TRUE(status.ok())...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `ExpectedPosting`

```
public:
    struct ExpectedPosting {
        std::string term;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `each`

```
            R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a f...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `end`

```
                Value value = Value::MakeVarchar(paragraphs[j]);
                col_vec->AppendValue(value);
            }
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `equivalent`

```
            R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphe...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `example`

```
            R"#(An FST will read a set of strings on the input tape and generates a set of relations on the output tape. An FST can be thought of as a...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `expected`

```
    std::vector<std::string> wiki_paragraphs_;
    std::vector<ExpectedPosting> expected_postings_;
    std::shared_ptr<DBMeta> db_meta_;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `expected_postings_`

```
    std::vector<std::string> wiki_paragraphs_;
    std::vector<ExpectedPosting> expected_postings_;
    std::shared_ptr<DBMeta> db_meta_;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `extra_ddl_info`

```
import column_def;
import extra_ddl_info;
import statement_common;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)


## F

### `FSA`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `FST`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Finalize`

```
        data_block->InsertVector(col_vec, 0);
        data_block->Finalize();
        return data_block;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Finite`

```

        // https://en.wikipedia.org/wiki/Finite-state_transducer
        wiki_paragraphs_ = {
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `FromUint64`

```
    for (size_t i = 0; i < doc_ids.size(); ++i) {
        doc_id = RowID::FromUint64(doc_ids[i]);
        doc_id = posting_iter->SeekDoc(doc_id);
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `false`

```
    indexer1->Insert(column_vector, 4, 1);
    indexer1->Dump(false, true);
    std::unique_ptr<MemoryIndexer> loaded_indexer = std::make_unique<Memor...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `file_name`

```
        std::vector<InitParameter *> index_param_list;
        auto index_base = IndexFullText::Make(index_name, std::make_shared<std::string>(), "fil...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `finite`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `first`

```
        // Pair<u64, float> res = reader.GetTotalDfAndAvgColumnLength();
        // ASSERT_GT(res.first, 0);     // row count
        // ASSERT_GT(res...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `flag_`

```
protected:
    optionflag_t flag_{OPTION_FLAG_ALL};
    std::vector<std::string> wiki_paragraphs_;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `float`

```
        reader.Open(flag_, *index_meta_);
        // Pair<u64, float> res = reader.GetTotalDfAndAvgColumnLength();
        // ASSERT_GT(res.first, 0);...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `following`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `formal`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `fst`

```

        expected_postings_ = {{"fst", {0, 1, 2}, {4, 2, 2}}, {"automaton", {0, 3}, {2, 5}}, {"transducer", {0, 4}, {1, 4}}};
    }
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `function`

```
            R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphe...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)


## G

### `GetCurrentTF`

```
                ASSERT_EQ(doc_id, expected.doc_ids[j]);
                u32 tf = post_iter->GetCurrentTF();
                ASSERT_EQ(tf, expected.tfs...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `GetFullDataDir`

```
TEST_P(MemoryIndexerTest, SpillLoadTest) {
    auto indexer1 = std::make_unique<MemoryIndexer>(GetFullDataDir(), "chunk1", RowID(0U, 0U), flag_, "stan...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `GetInflightTasks`

```
    indexer1.Insert(column, 0, 8192);
    while (indexer1.GetInflightTasks() > 0) {
        sleep(1);
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `GetSegmentPosting`

```

        auto ret = segment_reader->GetSegmentPosting(term, seg_posting);
        if (ret) {
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `GetTableIndexMeta`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("dummy"), TransactionType::kRead);
            Status status = txn->GetTab...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `GetTotalDfAndAvgColumnLength`

```
        reader.Open(flag_, *index_meta_);
        // Pair<u64, float> res = reader.GetTotalDfAndAvgColumnLength();
        // ASSERT_GT(res.first, 0);...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `general`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `generated`

```
            R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphe...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `generates`

```
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminology for Turing machines: an inp...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `generating`

```
            R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a f...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `get`

```
    SegmentID segment_id = 0;
    auto segment_reader = std::make_shared<InMemIndexSegmentReader>(segment_id, loaded_indexer.get());
    for (size_t i...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `given`

```
            R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a f...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `global_resource_usage`

```
import logical_type;
import global_resource_usage;
import column_def;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)


## H

### `has`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         MemoryIndexerTest,
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `INVALID_POSITION`

```
                pos_t cur_pos = 0;
                pos_t res_pos = INVALID_POSITION;
                do {
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `INVALID_ROWID`

```

            RowID doc_id = INVALID_ROWID;
            for (size_t j = 0; j < expected.doc_ids.size(); ++j) {
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Import`

```

    auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
    Status status = txn->Import(*db_name, *...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `InMemIndexSegmentReader`

```
    SegmentID segment_id = 0;
    auto segment_reader = std::make_shared<InMemIndexSegmentReader>(segment_id, loaded_indexer.get());
    for (size_t i...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `IndexFullText`

```
        std::vector<InitParameter *> index_param_list;
        auto index_base = IndexFullText::Make(index_name, std::make_shared<std::string>(), "fil...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `InfinityContext`

```
        BaseTestParamStr::SetUp();
        auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto db_nam...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Init`

```
        auto index_name = std::make_shared<std::string>("idx1");
        std::vector<InitParameter *> index_param_list;
        auto index_base = Inde...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `InitParameter`

```
        auto index_name = std::make_shared<std::string>("idx1");
        std::vector<InitParameter *> index_param_list;
        auto index_base = Inde...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Initialize`

```
        auto col_vec = ColumnVector::Make(std::make_shared<DataType>(LogicalType::kVarchar));
        col_vec->Initialize();
        for (size_t i = 0...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Insert`

```
        auto col_vec = MakeColumnVector(paragraphs, repeats);
        data_block->InsertVector(col_vec, 0);
        data_block->Finalize();
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `InsertVector`

```
        auto col_vec = MakeColumnVector(paragraphs, repeats);
        data_block->InsertVector(col_vec, 0);
        data_block->Finalize();
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `idx1`

```
        auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1});
        auto index_name = std::make_shar...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `index`

```

module infinity_core:ut.memory_indexer;

```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `index_base`

```
        std::vector<InitParameter *> index_param_list;
        auto index_base = IndexFullText::Make(index_name, std::make_shared<std::string>(), "fil...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `index_defines`

```
import :analyzer_pool;
import :index_defines;
import :posting_list_format;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `index_full_text`

```
import :table_def;
import :index_full_text;
import :status;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `index_key`

```
            std::string table_key;
            std::string index_key;
            auto *new_txn_mgr = infinity::InfinityContext::instance().storage()-...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `index_meta_`

```
    std::shared_ptr<TableMeta> table_meta_;
    std::shared_ptr<TableIndexMeta> index_meta_;

```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `index_name`

```
        auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1});
        auto index_name = std::make_shar...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `index_param_list`

```
        auto index_name = std::make_shared<std::string>("idx1");
        std::vector<InitParameter *> index_param_list;
        auto index_base = Inde...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `indexer1`

```
TEST_P(MemoryIndexerTest, SpillLoadTest) {
    auto indexer1 = std::make_unique<MemoryIndexer>(GetFullDataDir(), "chunk1", RowID(0U, 0U), flag_, "stan...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `indicator`

```
            R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphe...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.memory_indexer;

```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `infinity_context`

```
import :segment_posting;
import :infinity_context;
import third_party;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.memory_indexer;

```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `inmem_index_segment_reader`

```
import :inmem_position_list_decoder;
import :inmem_index_segment_reader;
import :segment_posting;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `inmem_position_list_decoder`

```
import :inmem_posting_decoder;
import :inmem_position_list_decoder;
import :inmem_index_segment_reader;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `inmem_posting_decoder`

```
import third_party;
import :inmem_posting_decoder;
import :inmem_position_list_decoder;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `input`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `inputting`

```
            R"#(An FST will read a set of strings on the input tape and generates a set of relations on the output tape. An FST can be thought of as a...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `instance`

```
        BaseTestParamStr::SetUp();
        auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto db_nam...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `internal_types`

```
import data_type;
import internal_types;
import logical_type;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `into`

```
            R"#(An FST will read a set of strings on the input tape and generates a set of relations on the output tape. An FST can be thought of as a...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `its`

```
            R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphe...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `known`

```
            R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphe...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Load`

```

TEST_P(MemoryIndexerTest, SpillLoadTest) {
    auto indexer1 = std::make_unique<MemoryIndexer>(GetFullDataDir(), "chunk1", RowID(0U, 0U), flag_, "sta...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `LogicalType`

```
        auto db_name = std::make_shared<std::string>("db1");
        auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logi...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Lookup`

```

            std::unique_ptr<PostingIterator> post_iter(reader.Lookup(term));
            ASSERT_TRUE(post_iter != nullptr);
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `languages`

```
            R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphe...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `length`

```
        // ASSERT_GT(res.first, 0);     // row count
        // ASSERT_GT(res.second, 0.0f); // avg column length
        for (size_t i = 0; i < expec...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `letters`

```
            R"#(An FST will read a set of strings on the input tape and generates a set of relations on the output tape. An FST can be thought of as a...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `loaded_indexer`

```
    indexer1->Dump(false, true);
    std::unique_ptr<MemoryIndexer> loaded_indexer = std::make_unique<MemoryIndexer>(GetFullDataDir(), "chunk1", RowID...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import global_resource_usage;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)


## M

### `Make`

```
        auto table_name = std::make_shared<std::string>("tb1");
        auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::str...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `MakeColumnVector`

```

    std::shared_ptr<ColumnVector> MakeColumnVector(const std::vector<std::string> &paragraphs, size_t repeats = 1) {
        auto col_vec = ColumnVec...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `MakeInputBlock`

```

    std::shared_ptr<DataBlock> MakeInputBlock(const std::vector<std::string> &paragraphs, size_t repeats = 1) {
        auto data_block = DataBlock::...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `MakeVarchar`

```
            for (size_t j = 0; j < paragraphs.size(); ++j) {
                Value value = Value::MakeVarchar(paragraphs[j]);
                col_vec-...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `MemoryIndexer`

```

class MemoryIndexerTest : public BaseTestParamStr {
public:
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `MemoryIndexerTest`

```

class MemoryIndexerTest : public BaseTestParamStr {
public:
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `machine`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `machines`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `make_shared`

```
        auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto db_name = std::make_shared<std::string>("...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `make_unique`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status st...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `maps`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `means`

```
            R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphe...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `memory`

```

module infinity_core:ut.memory_indexer;

```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `memory_indexer`

```

module infinity_core:ut.memory_indexer;

```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `more`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `morphemes`

```
            R"#(An FST will read a set of strings on the input tape and generates a set of relations on the output tape. An FST can be thought of as a...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `morphological`

```
            R"#(An FST will read a set of strings on the input tape and generates a set of relations on the output tape. An FST can be thought of as a...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `move`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            Status status...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)


## N

### `NULL_CONFIG_PATH`

```
                         MemoryIndexerTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_C...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `new_txn`

```
import :table_index_meta;
import :new_txn;
import :txn_state;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `new_txn_manager`

```
import :txn_state;
import :new_txn_manager;
import :data_block;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `new_txn_mgr`

```
        BaseTestParamStr::SetUp();
        auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto db_nam...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `nondeterministically`

```
            R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a f...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `nullptr`

```
            std::unique_ptr<PostingIterator> post_iter(reader.Lookup(term));
            ASSERT_TRUE(post_iter != nullptr);

```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)


## O

### `OPTION_FLAG_ALL`

```
protected:
    optionflag_t flag_{OPTION_FLAG_ALL};
    std::vector<std::string> wiki_paragraphs_;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Open`

```
        ColumnIndexReader reader;
        reader.Open(flag_, *index_meta_);
        // Pair<u64, float> res = reader.GetTotalDfAndAvgColumnLength();
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `of`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `one`

```
            R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a f...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `optionflag_t`

```
protected:
    optionflag_t flag_{OPTION_FLAG_ALL};
    std::vector<std::string> wiki_paragraphs_;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `ordinary`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `other`

```
            R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphe...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `output`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `override`

```
public:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)


## P

### `Pair`

```
        reader.Open(flag_, *index_meta_);
        // Pair<u64, float> res = reader.GetTotalDfAndAvgColumnLength();
        // ASSERT_GT(res.first, 0);...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `PostingIterator`

```

            std::unique_ptr<PostingIterator> post_iter(reader.Lookup(term));
            ASSERT_TRUE(post_iter != nullptr);
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `paragraph`

```
    optionflag_t flag_{OPTION_FLAG_ALL};
    std::vector<std::string> wiki_paragraphs_;
    std::vector<ExpectedPosting> expected_postings_;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `paragraphs`

```
    optionflag_t flag_{OPTION_FLAG_ALL};
    std::vector<std::string> wiki_paragraphs_;
    std::vector<ExpectedPosting> expected_postings_;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `paragraphs1`

```
    auto index_name = std::make_shared<std::string>("idx1");
    std::vector<std::string> paragraphs1(wiki_paragraphs_.begin(), wiki_paragraphs_.begin...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `paragraphs2`

```
    std::vector<std::string> paragraphs1(wiki_paragraphs_.begin(), wiki_paragraphs_.begin() + 4); // 4 rows
    std::vector<std::string> paragraphs2(w...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `parsing`

```
            R"#(An FST will read a set of strings on the input tape and generates a set of relations on the output tape. An FST can be thought of as a...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `pos_t`

```
                ASSERT_EQ(tf, expected.tfs[j]);
                pos_t cur_pos = 0;
                pos_t res_pos = INVALID_POSITION;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `post_iter`

```

            std::unique_ptr<PostingIterator> post_iter(reader.Lookup(term));
            ASSERT_TRUE(post_iter != nullptr);
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `posting_iter`

```
import :column_index_reader;
import :posting_iterator;
import :column_inverter;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `posting_iterator`

```
import :column_index_reader;
import :posting_iterator;
import :column_inverter;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `posting_list_format`

```
import :index_defines;
import :posting_list_format;
import :column_vector;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `precisely`

```
            R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphe...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `produce`

```
            R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a f...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `protected`

```

protected:
    optionflag_t flag_{OPTION_FLAG_ALL};
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `public`

```

class MemoryIndexerTest : public BaseTestParamStr {
public:
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `push_back`

```
        if (ret) {
            seg_postings->push_back(seg_posting);
        }
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)


## R

### `RowID`

```
        std::string term;
        std::vector<RowID> doc_ids;
        std::vector<u32> tfs;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `read`

```
import :memory_indexer;
import :column_index_reader;
import :posting_iterator;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `reader`

```
import :memory_indexer;
import :column_index_reader;
import :posting_iterator;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `recognize`

```
            R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphe...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `regular`

```
            R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphe...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `reject`

```
            R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a f...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `relater`

```
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminology for Turing machines: an inp...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `relation`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `relations`

```
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminology for Turing machines: an inp...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `repeats`

```

    std::shared_ptr<ColumnVector> MakeColumnVector(const std::vector<std::string> &paragraphs, size_t repeats = 1) {
        auto col_vec = ColumnVec...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `res_pos`

```
                pos_t cur_pos = 0;
                pos_t res_pos = INVALID_POSITION;
                do {
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `ret`

```
        }
        return col_vec;
    }
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `return`

```
        }
        return col_vec;
    }
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `row`

```
        // Pair<u64, float> res = reader.GetTotalDfAndAvgColumnLength();
        // ASSERT_GT(res.first, 0);     // row count
        // ASSERT_GT(res...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `rows`

```
    auto index_name = std::make_shared<std::string>("idx1");
    std::vector<std::string> paragraphs1(wiki_paragraphs_.begin(), wiki_paragraphs_.begin...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `SeekDoc`

```
            for (size_t j = 0; j < expected.doc_ids.size(); ++j) {
                doc_id = post_iter->SeekDoc(expected.doc_ids[j]);
                A...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `SeekPosition`

```
                do {
                    post_iter->SeekPosition(cur_pos, res_pos);
                    cur_pos = res_pos + 1;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `SegmentID`

```
    loaded_indexer->Load();
    SegmentID segment_id = 0;
    auto segment_reader = std::make_shared<InMemIndexSegmentReader>(segment_id, loaded_index...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `SegmentPosting`

```
        const std::string &term = expected.term;
        SegmentPosting seg_posting;
        std::shared_ptr<std::vector<SegmentPosting>> seg_postings...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `SetUp`

```
public:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `SpillLoadTest`

```

TEST_P(MemoryIndexerTest, SpillLoadTest) {
    auto indexer1 = std::make_unique<MemoryIndexer>(GetFullDataDir(), "chunk1", RowID(0U, 0U), flag_, "sta...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Status`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status status = txn...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `said`

```
            R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphe...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `say`

```
            R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphe...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `second`

```
        // ASSERT_GT(res.first, 0);     // row count
        // ASSERT_GT(res.second, 0.0f); // avg column length
        for (size_t i = 0; i < expec...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `seconds`

```
    }
    std::this_thread::sleep_for(std::chrono::seconds(5));
    Check();
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `seg_posting`

```
        const std::string &term = expected.term;
        SegmentPosting seg_posting;
        std::shared_ptr<std::vector<SegmentPosting>> seg_postings...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `seg_postings`

```
        SegmentPosting seg_posting;
        std::shared_ptr<std::vector<SegmentPosting>> seg_postings = std::make_shared<std::vector<SegmentPosting>>(...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `segment_id`

```
    loaded_indexer->Load();
    SegmentID segment_id = 0;
    auto segment_reader = std::make_shared<InMemIndexSegmentReader>(segment_id, loaded_index...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `segment_posting`

```
import :inmem_index_segment_reader;
import :segment_posting;
import :infinity_context;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `segment_reader`

```
import :inmem_position_list_decoder;
import :inmem_index_segment_reader;
import :segment_posting;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `set`

```
        auto db_name = std::make_shared<std::string>("db1");
        auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logi...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `sets`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `shared_ptr`

```
    std::vector<ExpectedPosting> expected_postings_;
    std::shared_ptr<DBMeta> db_meta_;
    std::shared_ptr<TableMeta> table_meta_;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `single`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `size`

```

    std::shared_ptr<ColumnVector> MakeColumnVector(const std::vector<std::string> &paragraphs, size_t repeats = 1) {
        auto col_vec = ColumnVec...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `size_t`

```

    std::shared_ptr<ColumnVector> MakeColumnVector(const std::vector<std::string> &paragraphs, size_t repeats = 1) {
        auto col_vec = ColumnVec...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `sleep`

```
    }
    std::this_thread::sleep_for(std::chrono::seconds(5));
    Check();
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `sleep_for`

```
    }
    std::this_thread::sleep_for(std::chrono::seconds(5));
    Check();
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `standard`

```
TEST_P(MemoryIndexerTest, SpillLoadTest) {
    auto indexer1 = std::make_unique<MemoryIndexer>(GetFullDataDir(), "chunk1", RowID(0U, 0U), flag_, "stan...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `state`

```
import :new_txn;
import :txn_state;
import :new_txn_manager;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `state_pool_size`

```
        auto posting_iter = std::make_unique<PostingIterator>(flag_);
        u32 state_pool_size = 0;
        posting_iter->Init(seg_postings, state_...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `state_transducer`

```

        // https://en.wikipedia.org/wiki/Finite-state_transducer
        wiki_paragraphs_ = {
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `statement_common`

```
import extra_ddl_info;
import statement_common;

```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `status`

```
import :index_full_text;
import :status;

```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `std`

```
    struct ExpectedPosting {
        std::string term;
        std::vector<RowID> doc_ids;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `storage`

```
        BaseTestParamStr::SetUp();
        auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto db_nam...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `string`

```
    struct ExpectedPosting {
        std::string term;
        std::vector<RowID> doc_ids;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `strings`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `struct`

```
public:
    struct ExpectedPosting {
        std::string term;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `symbols`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(MemoryIndexerTest, Chunk) {
    auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `TableDef`

```
        auto table_name = std::make_shared<std::string>("tb1");
        auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::str...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `TableIndexMeta`

```
    std::shared_ptr<TableMeta> table_meta_;
    std::shared_ptr<TableIndexMeta> index_meta_;

```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `TableMeta`

```
    std::shared_ptr<DBMeta> db_meta_;
    std::shared_ptr<TableMeta> table_meta_;
    std::shared_ptr<TableIndexMeta> index_meta_;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         MemoryIndexerTest,
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `The`

```
            R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphe...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `This`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `TransactionType`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status st...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Turing`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `table`

```
import :db_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `table_def`

```
import :data_block;
import :table_def;
import :index_full_text;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :new_txn;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `table_key`

```
        {
            std::string table_key;
            std::string index_key;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `table_meta`

```
import :db_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `table_meta_`

```
    std::shared_ptr<DBMeta> db_meta_;
    std::shared_ptr<TableMeta> table_meta_;
    std::shared_ptr<TableIndexMeta> index_meta_;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `table_name`

```
        auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kVarchar), "col1", std::set<ConstraintType>());
    ...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `tape`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `tapes`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `target_pos`

```
        ASSERT_EQ(tf, 7);
        pos_t target_pos = 0;
        pos_t act_pos = 0;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `tb1`

```
        auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kVarchar), "col1", std::set<ConstraintType>());
    ...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `term`

```
    struct ExpectedPosting {
        std::string term;
        std::vector<RowID> doc_ids;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `terminology`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `testing`

```
                         MemoryIndexerTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_C...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `tfs`

```
        std::vector<RowID> doc_ids;
        std::vector<u32> tfs;
    };
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `than`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `that`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `then`

```
            R"#(An FST will read a set of strings on the input tape and generates a set of relations on the output tape. An FST can be thought of as a...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `third_party`

```
import :column_index_merger;
import third_party;
import :inmem_posting_decoder;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `this_thread`

```
    }
    std::this_thread::sleep_for(std::chrono::seconds(5));
    Check();
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `thought`

```
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminology for Turing machines: an inp...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `times`

```
TEST_P(MemoryIndexerTest, DISABLED_SLOW_SeekPosition) {
    // "A B C" repeats 7 times
    std::string paragraph(R"#(A B C A B C A B C A B C A B C A B...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `transduce`

```

        // https://en.wikipedia.org/wiki/Finite-state_transducer
        wiki_paragraphs_ = {
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `transducer`

```

        // https://en.wikipedia.org/wiki/Finite-state_transducer
        wiki_paragraphs_ = {
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `translate`

```
            R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a f...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `translator`

```
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminology for Turing machines: an inp...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `true`

```
    indexer1->Insert(column_vector, 4, 1);
    indexer1->Dump(false, true);
    std::unique_ptr<MemoryIndexer> loaded_indexer = std::make_unique<Memor...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `two`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `txn`

```
import :table_index_meta;
import :new_txn;
import :txn_state;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `txn_state`

```
import :new_txn;
import :txn_state;
import :new_txn_manager;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `type`

```

import data_type;
import internal_types;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `typically`

```
            R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a f...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `u32`

```
        std::vector<RowID> doc_ids;
        std::vector<u32> tfs;
    };
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `u64`

```
        reader.Open(flag_, *index_meta_);
        // Pair<u64, float> res = reader.GetTotalDfAndAvgColumnLength();
        // ASSERT_GT(res.first, 0);...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `unique_ptr`

```

            std::unique_ptr<PostingIterator> post_iter(reader.Lookup(term));
            ASSERT_TRUE(post_iter != nullptr);
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)


## V

### `VFS_OFF_CONFIG_PATH`

```
                         MemoryIndexerTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_C...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Value`

```
            for (size_t j = 0; j < paragraphs.size(); ++j) {
                Value value = Value::MakeVarchar(paragraphs[j]);
                col_vec-...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Values`

```
                         MemoryIndexerTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_C...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :memory_indexer;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `vector`

```
import :posting_list_format;
import :column_vector;
import :value;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `view`

```
            R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphe...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `viewed`

```
            R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a f...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `viewing`

```
            R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphe...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `views`

```
            R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphe...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `void`

```
public:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `which`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `while`

```
        wiki_paragraphs_ = {
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `wiki`

```
    optionflag_t flag_{OPTION_FLAG_ALL};
    std::vector<std::string> wiki_paragraphs_;
    std::vector<ExpectedPosting> expected_postings_;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `wiki_paragraphs_`

```
    optionflag_t flag_{OPTION_FLAG_ALL};
    std::vector<std::string> wiki_paragraphs_;
    std::vector<ExpectedPosting> expected_postings_;
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `wikipedia`

```

        // https://en.wikipedia.org/wiki/Finite-state_transducer
        wiki_paragraphs_ = {
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `will`

```
            R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminology for Turing machines: an inp...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `words`

```
            R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphe...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `would`

```
            R"#(An FST will read a set of strings on the input tape and generates a set of relations on the output tape. An FST can be thought of as a...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
