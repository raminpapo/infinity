# Keywords Index: query_match_ut.cpp

**Source:** `src/unit_test/storage/invertedindex/search/query_match_ut.cpp`
**Total Keywords:** 358

---


## A

### `AFC`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Academy`

```
        {"2",
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in ...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `American`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Animalia`

```
        {"1",
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally publishe...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Animation`

```
        {"3",
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the t...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `AppendByStringView`

```
            auto &cell = row[column_id];
            col1->AppendByStringView(cell);
        }
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Art`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Award`

```
        {"2",
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in ...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Awards`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `achievement`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `achievements`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `add`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `also`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `analyzer`

```
import :doc_iterator;
import :analyzer;
import :term;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `analyzer_pool`

```
import :search_driver;
import :analyzer_pool;
import :index_defines;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `analyzers`

```
    CreateDBAndTable(db_name_, table_name_);
    std::vector<std::string> analyzers = {std::string("standard")};
    for (auto &analyzer : analyzers) ...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `anarchism`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `and`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `anniversary`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `are`

```
    std::vector<std::vector<std::string>> datas_;
    std::shared_ptr<TableDef> table_def_;
};
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `art`

```

import third_party;
import :infinity_context;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `auto`

```
    for (size_t i = 0; i < terms.size(); ++i) {
        auto term = terms[i];
        auto doc_freq = expected_doc_freq[i];
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `awards`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `awesome`

```
         "Foobar",
         R"#(周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”的“peripheral devices...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)


## B

### `BM25Params`

```
    }
    FullTextQueryContext full_text_query_context(FulltextSimilarity::kBM25, BM25Params{}, MinimumShouldMatchOption{}, RankFeaturesOption{}, 10);...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Base`

```

class QueryMatchTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class QueryMatchTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `BeginTxn`

```
    {
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        txn->DropTable(db_name,...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Best`

```
        {"2",
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in ...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `base_table_ref`

```
import :block_index;
import :base_table_ref;
import :column_vector;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `basic_term`

```

TEST_P(QueryMatchTest, basic_term) {
    CreateDBAndTable(db_name_, table_name_);
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `been`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `being`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `block_index`

```
import :index_base;
import :block_index;
import :base_table_ref;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `book`

```
        {"1",
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally publishe...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `branch`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `but`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)


## C

### `ColumnDef`

```
void QueryMatchTest::CreateDBAndTable(const std::string &db_name, const std::string &table_name) {
    std::vector<std::shared_ptr<ColumnDef>> column_...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `ColumnVector`

```
    for (size_t column_id = 0; column_id < table_def_->column_count(); ++column_id) {
        auto col1 = ColumnVector::Make(table_def_->columns()[col...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `CommitTxn`

```
        txn->DropTable(db_name, table_name, ConflictType::kIgnore);
        Status status = txn_mgr->CommitTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Conference`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `ConflictType`

```
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        txn->DropTable(db_name, table...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `ConstraintType`

```
        auto col1_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col1_def = std::make_shared<ColumnDef>(0, col1_type, std::mov...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `CreateDBAndTable`

```

    void CreateDBAndTable(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `CreateIndex`

```

    void CreateIndex(const std::string &db_name, const std::string &table_name, const std::string &index_name, const std::string &analyzer);

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `CreateSearch`

```
    full_text_query_context.query_tree_ = std::move(query_tree);
    std::unique_ptr<DocIterator> doc_iterator = query_builder.CreateSearch(full_text_...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `CreateTable`

```
    {
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        txn->CreateTable(db...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `card`

```
         "Foobar",
         R"#(周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”的“peripheral devices...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `category`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `cell`

```
            auto &row = datas_[row_id];
            auto &cell = row[column_id];
            col1->AppendByStringView(cell);
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `ceremony`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `change`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `changed`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `chemical`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `children`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `class`

```

class QueryMatchTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `col1`

```
    {
        std::string col1_name = "id";
        auto col1_type = std::make_shared<DataType>(LogicalType::kVarchar);
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `col1_def`

```
        auto col1_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col1_def = std::make_shared<ColumnDef>(0, col1_type, std::mov...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `col1_name`

```
    {
        std::string col1_name = "id";
        auto col1_type = std::make_shared<DataType>(LogicalType::kVarchar);
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `col1_type`

```
        std::string col1_name = "id";
        auto col1_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col1_def = std::make_sh...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `col2_def`

```
        auto col2_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col2_def = std::make_shared<ColumnDef>(1, col2_type, std::mov...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `col2_name`

```
    {
        std::string col2_name = "title";
        auto col2_type = std::make_shared<DataType>(LogicalType::kVarchar);
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `col2_type`

```
        std::string col2_name = "title";
        auto col2_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col2_def = std::make...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `col3_def`

```
        auto col3_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col3_def = std::make_shared<ColumnDef>(2, col3_type, std::mov...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `col3_name`

```
    {
        std::string col3_name = "text";
        auto col3_type = std::make_shared<DataType>(LogicalType::kVarchar);
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `col3_type`

```
        std::string col3_name = "text";
        auto col3_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col3_def = std::make_...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `col_name_list`

```

    std::vector<std::string> col_name_list{"text"};
    std::string index_file_name = index_name + ".json";
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `column2analyzer`

```
    query_builder.Init(index_reader);
    std::map<std::string, std::map<std::string, std::string>> column2analyzer = query_builder.GetColumn2Analyzer...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `column_count`

```
    auto input_block = std::make_shared<DataBlock>();
    for (size_t column_id = 0; column_id < table_def_->column_count(); ++column_id) {
        au...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `column_def`

```
import logical_type;
import column_def;
import data_type;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `column_defs`

```
void QueryMatchTest::CreateDBAndTable(const std::string &db_name, const std::string &table_name) {
    std::vector<std::shared_ptr<ColumnDef>> column_...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `column_id`

```
    auto input_block = std::make_shared<DataBlock>();
    for (size_t column_id = 0; column_id < table_def_->column_count(); ++column_id) {
        au...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `column_index_reader`

```
import :logger;
import :column_index_reader;
import :parse_fulltext_options;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `column_vector`

```
import :base_table_ref;
import :column_vector;
import :query_builder;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `columns`

```
    for (size_t column_id = 0; column_id < table_def_->column_count(); ++column_id) {
        auto col1 = ColumnVector::Make(table_def_->columns()[col...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `comment`

```
    auto index_def = std::make_shared<IndexFullText>(std::make_shared<std::string>(index_name),
                                                     s...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `conference`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `conferences`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `config_path_`

```
    const std::string index_name_ = "test_fulltext_index";
    std::string config_path_{};
    std::vector<std::vector<std::string>> datas_;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `const`

```

    void CreateDBAndTable(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `contain`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `copies`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `counterpart`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `create`

```
import extra_ddl_info;
import create_index_info;
import logical_type;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `create_index_info`

```
import extra_ddl_info;
import create_index_info;
import logical_type;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `current`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `currently`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)


## D

### `DataBlock`

```
    auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("import data"), TransactionType::kImport);
    auto input_block = std::make_shared<Dat...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `DataType`

```
        std::string col1_name = "id";
        auto col1_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col1_def = std::make_sh...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Design`

```
        {"2",
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in ...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Designer`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Direction`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Director`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `DocID`

```

    RowID iter_row_id = doc_iterator.get() == nullptr ? INVALID_ROWID : (doc_iterator->Next(), doc_iterator->DocID());
    if (iter_row_id == INVALID...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `DocIterator`

```
                    const float &expected_matched_freq,
                    const DocIteratorType &query_type);

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `DocIteratorType`

```
                    const float &expected_matched_freq,
                    const DocIteratorType &query_type);

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `DropIndexByName`

```
    auto *txn_idx = txn_mgr->BeginTxn(std::make_unique<std::string>("get db"), TransactionType::kRead);
    Status status = txn_idx->DropIndexByName(d...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `DropTable`

```
    {
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        txn->DropTable(db_name,...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `data`

```
import :new_txn;
import :data_block;

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `data_block`

```
import :new_txn;
import :data_block;

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `data_path_`

```
public:
    const std::string data_path_ = "/var/infinity";
    const std::string db_name_ = "default_db";
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import extra_ddl_info;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `datas_`

```
    std::string config_path_{};
    std::vector<std::vector<std::string>> datas_;
    std::shared_ptr<TableDef> table_def_;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `db_name`

```

    void CreateDBAndTable(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `db_name_`

```
    const std::string data_path_ = "/var/infinity";
    const std::string db_name_ = "default_db";
    const std::string table_name_ = "test_table";
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `default_db`

```
    const std::string data_path_ = "/var/infinity";
    const std::string db_name_ = "default_db";
    const std::string table_name_ = "test_table";
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `default_field`

```
    SearchOptions search_ops(match_expr->options_text_);
    const std::string &default_field = search_ops.options_["default_field"];

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `devices`

```
         "Foobar",
         R"#(周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”的“peripheral devices...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `direction`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `doc_freq`

```
                    const std::string &match_text,
                    const u32 &expected_doc_freq,
                    const float &expected_matched...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `doc_iterator`

```
import :query_node;
import :doc_iterator;
import :analyzer;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `driver`

```
import :term;
import :search_driver;
import :analyzer_pool;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `drop`

```
    {
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        txn->DropTable(db_name,...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `dynamic_cast`

```
            EXPECT_EQ(doc_iterator->GetType(), DocIteratorType::kPhraseIterator);
            auto phrase_iterator = dynamic_cast<PhraseDocIterator *>...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    std::vector<float> expected_term_freq = {16.0F, 2.0F, 2.0F, 2.0F};
    EXPECT_EQ(terms.size(), expected_doc_freq.size());
    EXPECT_EQ(terms.size...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `EXPECT_FLOAT_EQ`

```
            EXPECT_EQ(res_df, expected_doc_freq);
            EXPECT_FLOAT_EQ(res_phrase_freq, expected_matched_freq);
        } else {
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn_mgr->CommitTxn(txn);
        EXPECT_TRUE(status.ok());
    }
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `EarlyTermAlgo`

```
    FullTextQueryContext full_text_query_context(FulltextSimilarity::kBM25, BM25Params{}, MinimumShouldMatchOption{}, RankFeaturesOption{}, 10);
    f...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `England`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `each`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `early_term_algo_`

```
    FullTextQueryContext full_text_query_context(FulltextSimilarity::kBM25, BM25Params{}, MinimumShouldMatchOption{}, RankFeaturesOption{}, 10);
    f...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `edition`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `else`

```
        fmt::print("iter_row_id is INVALID_ROWID\n");
    } else {
        do {
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `embossed`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `expected_doc_freq`

```
                    const std::string &match_text,
                    const u32 &expected_doc_freq,
                    const float &expected_matched...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `expected_matched_freq`

```
                    const u32 &expected_doc_freq,
                    const float &expected_matched_freq,
                    const DocIteratorType &q...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `expected_phrase_freq`

```
        std::vector<u32> expected_doc_freq = {1, 2, 0, 2, 1, 1, 1, 1};
        std::vector<float> expected_phrase_freq = {
            1.0F,
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `expected_term_freq`

```
    std::vector<u32> expected_doc_freq = {2, 1, 1, 2};
    std::vector<float> expected_term_freq = {16.0F, 2.0F, 2.0F, 2.0F};
    EXPECT_EQ(terms.size...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `extra_ddl_info`

```
import data_type;
import extra_ddl_info;
import create_index_info;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)


## F

### `Finalize`

```
    }
    input_block->Finalize();
    std::vector<std::shared_ptr<DataBlock>> input_blocks{input_block};
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Foobar`

```
        {"4",
         "Foobar",
         R"#(周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”的“peri...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Football`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `FullTextQueryContext`

```
    }
    FullTextQueryContext full_text_query_context(FulltextSimilarity::kBM25, BM25Params{}, MinimumShouldMatchOption{}, RankFeaturesOption{}, 10);...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `FulltextSimilarity`

```
    }
    FullTextQueryContext full_text_query_context(FulltextSimilarity::kBM25, BM25Params{}, MinimumShouldMatchOption{}, RankFeaturesOption{}, 10);...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `fields`

```
                    const std::string &index_name,
                    const std::string &fields,
                    const std::string &match_text,
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `fields_`

```
    auto match_expr = std::make_shared<MatchExpr>();
    match_expr->fields_ = fields;
    match_expr->matching_text_ = match_text;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `film`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `float`

```
                    const u32 &expected_doc_freq,
                    const float &expected_matched_freq,
                    const DocIteratorType &q...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `fmt`

```
    if (iter_row_id == INVALID_ROWID) {
        fmt::print("iter_row_id is INVALID_ROWID\n");
    } else {
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `followed`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `for`

```
        {"2",
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in ...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `from`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `full_text_query_context`

```
    }
    FullTextQueryContext full_text_query_context(FulltextSimilarity::kBM25, BM25Params{}, MinimumShouldMatchOption{}, RankFeaturesOption{}, 10);...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)


## G

### `GetColumn2Analyzer`

```
    query_builder.Init(index_reader);
    std::map<std::string, std::map<std::string, std::string>> column2analyzer = query_builder.GetColumn2Analyzer...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `GetDocFreq`

```
            auto phrase_iterator = dynamic_cast<PhraseDocIterator *>(doc_iterator.get());
            auto res_df = phrase_iterator->GetDocFreq();
   ...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `GetFullTextIndexReader`

```
    std::shared_ptr<IndexReader> index_reader;
    status = txn->GetFullTextIndexReader(db_name, table_name, index_reader);
    EXPECT_TRUE(status.ok(...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `GetPhraseFreq`

```
            auto res_df = phrase_iterator->GetDocFreq();
            auto res_phrase_freq = phrase_iterator->GetPhraseFreq();
            EXPECT_EQ(re...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `GetTableInfo`

```
    auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("query match"), TransactionType::kRead);
    auto [table_info, status] = txn->GetTable...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `GetTermFreq`

```
            auto res_df = term_iterator->GetDocFreq();
            auto res_term_freq = term_iterator->GetTermFreq();
            EXPECT_EQ(res_df, ex...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `GetType`

```
        if (query_type == DocIteratorType::kPhraseIterator) {
            EXPECT_EQ(doc_iterator->GetType(), DocIteratorType::kPhraseIterator);
      ...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Graeme`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `get`

```
    NewTxnManager *txn_mgr = storage->new_txn_manager();
    auto *txn_idx = txn_mgr->BeginTxn(std::make_unique<std::string>("get db"), TransactionTyp...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `global_resource_usage`

```
import search_options;
import global_resource_usage;

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `gold`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `graphics`

```
         "Foobar",
         R"#(周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”的“peripheral devices...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](query_match_ut_cpp_docs.md)


## H

### `happily`

```
         "Foobar",
         R"#(周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”的“peripheral devices...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `hardware`

```
         "Foobar",
         R"#(周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”的“peripheral devices...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `harm`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `harmful`

```
    std::string fields = "text";
    std::vector<std::string> terms = {"the", "harmful", "chemical", "anarchism"};
    std::vector<u32> expected_doc_f...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `have`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `high`

```
         "Foobar",
         R"#(周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”的“peripheral devices...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `holder`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         QueryMatchTest,
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `INVALID_ROWID`

```

    RowID iter_row_id = doc_iterator.get() == nullptr ? INVALID_ROWID : (doc_iterator->Next(), doc_iterator->DocID());
    if (iter_row_id == INVALID...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Import`

```

    auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("import data"), TransactionType::kImport);
    auto input_block = std::make_shared<Da...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `IndexFullText`

```
    std::string index_file_name = index_name + ".json";
    auto index_def = std::make_shared<IndexFullText>(std::make_shared<std::string>(index_name)...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `IndexReader`

```

    std::shared_ptr<IndexReader> index_reader;
    status = txn->GetFullTextIndexReader(db_name, table_name, index_reader);
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `InfinityContext`

```
                                    std::move(column_defs));
    NewTxnManager *txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
  ...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Init`

```
        BaseTestParamStr::SetUp();
        InitData();
    }
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `InitData`

```
        BaseTestParamStr::SetUp();
        InitData();
    }
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Initialize`

```
        auto col1 = ColumnVector::Make(table_def_->columns()[column_id]->type());
        col1->Initialize();
        for (size_t row_id = 0; row_id <...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `InsertData`

```

    void InsertData(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `InsertVector`

```
        }
        input_block->InsertVector(col1, column_id);
    }
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `illustrated`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `index`

```
import :table_def;
import :index_full_text;
import :index_base;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `index_base`

```
import :index_full_text;
import :index_base;
import :block_index;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `index_def`

```
import :analyzer_pool;
import :index_defines;
import :status;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `index_defines`

```
import :analyzer_pool;
import :index_defines;
import :status;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `index_file_name`

```
    std::vector<std::string> col_name_list{"text"};
    std::string index_file_name = index_name + ".json";
    auto index_def = std::make_shared<Inde...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `index_full_text`

```
import :table_def;
import :index_full_text;
import :index_base;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `index_name`

```

    void CreateIndex(const std::string &db_name, const std::string &table_name, const std::string &index_name, const std::string &analyzer);

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `index_name_`

```
    const std::string table_name_ = "test_table";
    const std::string index_name_ = "test_fulltext_index";
    std::string config_path_{};
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `index_reader`

```
import :logger;
import :column_index_reader;
import :parse_fulltext_options;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.query_match;

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `infinity_context`

```
import third_party;
import :infinity_context;
import :storage;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.query_match;

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :phrase_doc_iterator;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `input_block`

```
    auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("import data"), TransactionType::kImport);
    auto input_block = std::make_shared<Dat...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `input_blocks`

```
    input_block->Finalize();
    std::vector<std::shared_ptr<DataBlock>> input_blocks{input_block};
    txn->Import(db_name, table_name, input_blocks)...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `instance`

```
                                    std::move(column_defs));
    NewTxnManager *txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
  ...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `internal_types`

```
import match_expr;
import internal_types;
import search_options;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `iter_row_id`

```

    RowID iter_row_id = doc_iterator.get() == nullptr ? INVALID_ROWID : (doc_iterator->Next(), doc_iterator->DocID());
    if (iter_row_id == INVALID...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `its`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)


## J

### `jacket`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `json`

```
    std::vector<std::string> col_name_list{"text"};
    std::string index_file_name = index_name + ".json";
    auto index_def = std::make_shared<Inde...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)


## K

### `keyboard`

```
         "Foobar",
         R"#(周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”的“peripheral devices...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)


## L

### `League`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `LogicalType`

```
        std::string col1_name = "id";
        auto col1_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col1_def = std::make_sh...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `logger`

```
import :term_doc_iterator;
import :logger;
import :column_index_reader;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `logical_type`

```

import logical_type;
import column_def;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)


## M

### `Make`

```
    }
    auto table_def = TableDef::Make(std::make_shared<std::string>(db_name),
                                    std::make_shared<std::string>(ta...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `MatchExpr`

```

    auto match_expr = std::make_shared<MatchExpr>();
    match_expr->fields_ = fields;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `MinimumShouldMatchOption`

```
    }
    FullTextQueryContext full_text_query_context(FulltextSimilarity::kBM25, BM25Params{}, MinimumShouldMatchOption{}, RankFeaturesOption{}, 10);...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `make`

```
                                            R"#("harmful chemical"~10)#",
                                            R"#("make up team"~2)#"};
      ...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `make_shared`

```
        std::string col1_name = "id";
        auto col1_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col1_def = std::make_sh...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `make_unique`

```
    {
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        txn->DropTable(db_name,...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `making`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `map`

```
    query_builder.Init(index_reader);
    std::map<std::string, std::map<std::string, std::string>> column2analyzer = query_builder.GetColumn2Analyzer...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `match`

```

module infinity_core:ut.query_match;

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `match_expr`

```
import logical_type;
import match_expr;
import internal_types;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `match_text`

```
                    const std::string &fields,
                    const std::string &match_text,
                    const u32 &expected_doc_freq,
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `matching_text_`

```
    match_expr->fields_ = fields;
    match_expr->matching_text_ = match_text;

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `million`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `motherboard`

```
         "Foobar",
         R"#(周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”的“peripheral devices...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `motion`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `mouse`

```
         "Foobar",
         R"#(周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”的“peripheral devices...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `move`

```
        auto col1_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col1_def = std::make_shared<ColumnDef>(0, col1_type, std::mov...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)


## N

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         QueryMatchTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `NFC`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `NFL`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `NULL_CONFIG_PATH`

```
                         QueryMatchTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `National`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `New`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `NewTxnManager`

```
                                    std::move(column_defs));
    NewTxnManager *txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
  ...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Next`

```

    RowID iter_row_id = doc_iterator.get() == nullptr ? INVALID_ROWID : (doc_iterator->Next(), doc_iterator->DocID());
    if (iter_row_id == INVALID...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `new_txn`

```
import :txn_state;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `new_txn_manager`

```
import :txn_state;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `nullptr`

```

    RowID iter_row_id = doc_iterator.get() == nullptr ? INVALID_ROWID : (doc_iterator->Next(), doc_iterator->DocID());
    if (iter_row_id == INVALID...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `numbered`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)


## O

### `Over`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `oldest`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `one`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `options_`

```

    SearchOptions search_ops(match_expr->options_text_);
    const std::string &default_field = search_ops.options_["default_field"];
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `options_text_`

```

    SearchOptions search_ops(match_expr->options_text_);
    const std::string &default_field = search_ops.options_["default_field"];
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `original`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `originally`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `override`

```
protected:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](query_match_ut_cpp_docs.md)


## P

### `ParseMatchExprFailed`

```
    if (!query_tree) {
        Status status = Status::ParseMatchExprFailed(match_expr->fields_, match_expr->matching_text_);
        RecoverableError...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `ParseSingleWithFields`

```

    std::unique_ptr<QueryNode> query_tree = driver.ParseSingleWithFields(match_expr->fields_, match_expr->matching_text_);
    if (!query_tree) {
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Patriots`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `PhraseDocIterator`

```
            EXPECT_EQ(doc_iterator->GetType(), DocIteratorType::kPhraseIterator);
            auto phrase_iterator = dynamic_cast<PhraseDocIterator *>...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Production`

```
        {"2",
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in ...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `parse_fulltext_options`

```
import :column_index_reader;
import :parse_fulltext_options;
import :txn_state;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `peripheral`

```
         "Foobar",
         R"#(周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”的“peripheral devices...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `phrase`

```
import :infinity_exception;
import :phrase_doc_iterator;
import :term_doc_iterator;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `phrase_doc_iterator`

```
import :infinity_exception;
import :phrase_doc_iterator;
import :term_doc_iterator;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `phrase_freq`

```
        std::vector<u32> expected_doc_freq = {1, 2, 0, 2, 1, 1, 1, 1};
        std::vector<float> expected_phrase_freq = {
            1.0F,
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `phrase_iterator`

```
            EXPECT_EQ(doc_iterator->GetType(), DocIteratorType::kPhraseIterator);
            auto phrase_iterator = dynamic_cast<PhraseDocIterator *>...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `phrases`

```
        std::string fields = "text";
        std::vector<std::string> phrases = {R"#("Animalia is an")#",
                                            ...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `pictures`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `power`

```
         "Foobar",
         R"#(周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”的“peripheral devices...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `print`

```
    if (iter_row_id == INVALID_ROWID) {
        fmt::print("iter_row_id is INVALID_ROWID\n");
    } else {
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `protected`

```
class QueryMatchTest : public BaseTestParamStr {
protected:
    void SetUp() override {
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `public`

```

class QueryMatchTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `published`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `push_back`

```
        auto col1_def = std::make_shared<ColumnDef>(0, col1_type, std::move(col1_name), std::set<ConstraintType>());
        column_defs.push_back(col...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)


## Q

### `QueryBuilder`

```

    QueryBuilder query_builder(table_info);
    query_builder.Init(index_reader);
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `QueryMatch`

```

class QueryMatchTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `QueryMatchTest`

```

class QueryMatchTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `QueryNode`

```

    std::unique_ptr<QueryNode> query_tree = driver.ParseSingleWithFields(match_expr->fields_, match_expr->matching_text_);
    if (!query_tree) {
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `query`

```

module infinity_core:ut.query_match;

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `query_builder`

```
import :column_vector;
import :query_builder;
import :query_node;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `query_match`

```

module infinity_core:ut.query_match;

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `query_node`

```
import :query_builder;
import :query_node;
import :doc_iterator;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `query_tree`

```

    std::unique_ptr<QueryNode> query_tree = driver.ParseSingleWithFields(match_expr->fields_, match_expr->matching_text_);
    if (!query_tree) {
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `query_tree_`

```
    full_text_query_context.early_term_algo_ = EarlyTermAlgo::kNaive;
    full_text_query_context.query_tree_ = std::move(query_tree);
    std::unique...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `query_type`

```
                    const float &expected_matched_freq,
                    const DocIteratorType &query_type);

```

[↑ Back to docs](query_match_ut_cpp_docs.md)


## R

### `RankFeaturesOption`

```
    }
    FullTextQueryContext full_text_query_context(FulltextSimilarity::kBM25, BM25Params{}, MinimumShouldMatchOption{}, RankFeaturesOption{}, 10);...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `RecoverableError`

```
        Status status = Status::ParseMatchExprFailed(match_expr->fields_, match_expr->matching_text_);
        RecoverableError(status);
    }
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `RowID`

```

    RowID iter_row_id = doc_iterator.get() == nullptr ? INVALID_ROWID : (doc_iterator->Next(), doc_iterator->DocID());
    if (iter_row_id == INVALID...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `recognizes`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `renamed`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `res_df`

```
            auto phrase_iterator = dynamic_cast<PhraseDocIterator *>(doc_iterator.get());
            auto res_df = phrase_iterator->GetDocFreq();
   ...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `res_phrase_freq`

```
            auto res_df = phrase_iterator->GetDocFreq();
            auto res_phrase_freq = phrase_iterator->GetPhraseFreq();
            EXPECT_EQ(re...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `res_term_freq`

```
            auto res_df = term_iterator->GetDocFreq();
            auto res_term_freq = term_iterator->GetTermFreq();
            EXPECT_EQ(res_df, ex...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `resulted`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `row`

```
        col1->Initialize();
        for (size_t row_id = 0; row_id < datas_.size(); ++row_id) {
            auto &row = datas_[row_id];
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `row_id`

```
        col1->Initialize();
        for (size_t row_id = 0; row_id < datas_.size(); ++row_id) {
            auto &row = datas_[row_id];
```

[↑ Back to docs](query_match_ut_cpp_docs.md)


## S

### `Score`

```
        do {
            auto score = doc_iterator->Score();
            fmt::print("iter_row_id = {}, score = {}\n", iter_row_id.ToUint64(), score);
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `SearchDriver`

```

    SearchDriver driver(std::move(column2analyzer), default_field);

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `SearchOptions`

```

    SearchOptions search_ops(match_expr->options_text_);
    const std::string &default_field = search_ops.options_["default_field"];
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `SetUp`

```
protected:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Status`

```
        txn->DropTable(db_name, table_name, ConflictType::kIgnore);
        Status status = txn_mgr->CommitTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `Storage`

```
                                 const std::string &analyzer) {
    Storage *storage = InfinityContext::instance().storage();

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `score`

```
        do {
            auto score = doc_iterator->Score();
            fmt::print("iter_row_id = {}, score = {}\n", iter_row_id.ToUint64(), score);
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `search_driver`

```
import :term;
import :search_driver;
import :analyzer_pool;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `search_ops`

```

    SearchOptions search_ops(match_expr->options_text_);
    const std::string &default_field = search_ops.options_["default_field"];
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `search_options`

```
import internal_types;
import search_options;
import global_resource_usage;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `set`

```
        auto col1_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col1_def = std::make_shared<ColumnDef>(0, col1_type, std::mov...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `shared_ptr`

```
    std::vector<std::vector<std::string>> datas_;
    std::shared_ptr<TableDef> table_def_;
};
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `signed`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `size`

```
    std::vector<float> expected_term_freq = {16.0F, 2.0F, 2.0F, 2.0F};
    EXPECT_EQ(terms.size(), expected_doc_freq.size());
    EXPECT_EQ(terms.size...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `size_t`

```
    EXPECT_EQ(terms.size(), expected_term_freq.size());
    for (size_t i = 0; i < terms.size(); ++i) {
        auto term = terms[i];
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `sold`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `special`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `standard`

```
    CreateDBAndTable(db_name_, table_name_);
    CreateIndex(db_name_, table_name_, index_name_, "standard");
    InsertData(db_name_, table_name_);
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `status`

```
import :index_defines;
import :status;
import :infinity_exception;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `std`

```

    void CreateDBAndTable(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `storage`

```
import :infinity_context;
import :storage;
import :table_def;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `string`

```

    void CreateDBAndTable(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `supply`

```
         "Foobar",
         R"#(周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”的“peripheral devices...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(QueryMatchTest, basic_term) {
    CreateDBAndTable(db_name_, table_name_);
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `TableDef`

```
    std::vector<std::vector<std::string>> datas_;
    std::shared_ptr<TableDef> table_def_;
};
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `TermDocIterator`

```
        auto term_freq = expected_term_freq[i];
        QueryMatch(db_name_, table_name_, index_name_, fields, term, doc_freq, term_freq, DocIteratorT...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         QueryMatchTest,
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `The`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `This`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `ToUint64`

```
            auto score = doc_iterator->Score();
            fmt::print("iter_row_id = {}, score = {}\n", iter_row_id.ToUint64(), score);
            d...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `TransactionType`

```
    {
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        txn->DropTable(db_name,...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `table`

```
import :storage;
import :table_def;
import :index_full_text;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `table_def`

```
import :storage;
import :table_def;
import :index_full_text;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `table_def_`

```
    std::vector<std::vector<std::string>> datas_;
    std::shared_ptr<TableDef> table_def_;
};
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `table_info`

```
    auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("query match"), TransactionType::kRead);
    auto [table_info, status] = txn->GetTable...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `table_name`

```

    void CreateDBAndTable(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `table_name_`

```
    const std::string db_name_ = "default_db";
    const std::string table_name_ = "test_table";
    const std::string index_name_ = "test_fulltext_in...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `team`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `teams`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `tech`

```
         "Foobar",
         R"#(周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”的“peripheral devices...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `tenth`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `term`

```
import :analyzer;
import :term;
import :search_driver;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `term_doc_iterator`

```
import :phrase_doc_iterator;
import :term_doc_iterator;
import :logger;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `term_freq`

```
    std::vector<u32> expected_doc_freq = {2, 1, 1, 2};
    std::vector<float> expected_term_freq = {16.0F, 2.0F, 2.0F, 2.0F};
    EXPECT_EQ(terms.size...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `term_iterator`

```
            EXPECT_EQ(doc_iterator->GetType(), DocIteratorType::kTermDocIterator);
            auto term_iterator = dynamic_cast<TermDocIterator *>(do...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `terms`

```
    std::string fields = "text";
    std::vector<std::string> terms = {"the", "harmful", "chemical", "anarchism"};
    std::vector<u32> expected_doc_f...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `test_fulltext_index`

```
    const std::string table_name_ = "test_table";
    const std::string index_name_ = "test_fulltext_index";
    std::string config_path_{};
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `test_table`

```
    const std::string db_name_ = "default_db";
    const std::string table_name_ = "test_table";
    const std::string index_name_ = "test_fulltext_in...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `testing`

```
                         QueryMatchTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `text`

```
import third_party;
import :infinity_context;
import :storage;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `the`

```
         "Academy Award for Best Production Design",
         R"#(The Academy Awards are the oldest awards ceremony for achievements in motion picture...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :infinity_context;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `three`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `title`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `two`

```
         "Animation",
         R"#(The American Football Conference (AFC) harm chemical anarchism add test is one of harm chemical the two conferences...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `txn`

```
import :parse_fulltext_options;
import :txn_state;
import :new_txn_manager;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `txn7`

```
                                                     analyzer);
    auto *txn7 = txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), Tran...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `txn_idx`

```
    NewTxnManager *txn_mgr = storage->new_txn_manager();
    auto *txn_idx = txn_mgr->BeginTxn(std::make_unique<std::string>("get db"), TransactionTyp...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `txn_mgr`

```
                                    std::move(column_defs));
    NewTxnManager *txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
  ...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `txn_state`

```
import :parse_fulltext_options;
import :txn_state;
import :new_txn_manager;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `type`

```

import logical_type;
import column_def;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)


## U

### `u32`

```
                    const std::string &match_text,
                    const u32 &expected_doc_freq,
                    const float &expected_matched...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `unique_ptr`

```

    std::unique_ptr<QueryNode> query_tree = driver.ParseSingleWithFields(match_expr->fields_, match_expr->matching_text_);
    if (!query_tree) {
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](query_match_ut_cpp_docs.md)


## V

### `Values`

```
                         QueryMatchTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `var`

```
public:
    const std::string data_path_ = "/var/infinity";
    const std::string db_name_ = "default_db";
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `vector`

```
import :base_table_ref;
import :column_vector;
import :query_builder;
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `void`

```
protected:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](query_match_ut_cpp_docs.md)


## W

### `was`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `while`

```
            iter_row_id = doc_iterator->DocID();
        } while (iter_row_id != INVALID_ROWID);
        if (query_type == DocIteratorType::kPhraseIte...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)

### `with`

```
         "Animalia (book)",
         R"#(Animalia is an illustrated children's book by anarchism Graeme Base. It was originally published in 1986, fol...
```

[↑ Back to docs](query_match_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
