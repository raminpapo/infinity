# Keywords Index: skiplist_reader_ut.cpp

**Source:** `src/unit_test/storage/invertedindex/format/skiplist_reader_ut.cpp`
**Total Keywords:** 98

---


## A

### `AddItem`

```
        now_offset += deltas.back();
        skiplist_writer_->AddItem(doc_ids.back(), tfs.back(), deltas.back());
    }
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `AddValue`

```

    posting_fields.AddValue(posting_field_doc_id);
    posting_fields.AddValue(posting_field_tf);
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `auto`

```

    auto posting_field_doc_id = new TypedPostingField<u32>;
    posting_field_doc_id->location_ = row_count++;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)


## B

### `BUFFER_SIZE_`

```
    std::shared_ptr<SkipListWriter> skiplist_writer_ = nullptr;
    static constexpr size_t BUFFER_SIZE_ = 1024;
};
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `BaseTest`

```

class SkiplistReaderTest : public BaseTest {
public:
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `back`

```
    for (size_t i = 0; i < doc_num; ++i) {
        doc_ids.emplace_back(i);
        tfs.emplace_back(i * 10);
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :posting_byte_slice;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `byte_slice`

```
import :ut.base_test;
import :posting_byte_slice;
import :in_doc_pos_state;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `byte_slice_list`

```

    auto byte_slice_list = skiplist_writer_->GetByteSliceList();

```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `byte_slice_reader`

```
import :posting_field;
import :posting_byte_slice_reader;
import :skiplist_reader;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)


## C

### `class`

```

class SkiplistReaderTest : public BaseTest {
public:
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `constexpr`

```
    std::shared_ptr<SkipListWriter> skiplist_writer_ = nullptr;
    static constexpr size_t BUFFER_SIZE_ = 1024;
};
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)


## D

### `deltas`

```
                            std::vector<u32> &tfs,
                            std::vector<u32> &deltas,
                            std::vector<u32> ...
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `doc_ids`

```
                            size_t doc_num,
                            std::vector<u32> &doc_ids,
                            std::vector<u32> &tfs,
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `doc_list_format_option`

```
    PostingFormatOption format_option(of_term_frequency);
    auto doc_list_format_option = format_option.GetDocListFormatOption();

```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `doc_num`

```
    void InitSkiplistWriter(PostingFields &posting_fields,
                            size_t doc_num,
                            std::vector<u32> &d...
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
            skiplist_reader->SkipTo(query_doc_id, res_doc_id, res_prev_doc_id, res_offset, res_delta);
            EXPECT_EQ(res_doc_id, doc_ids[query...
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `emplace_back`

```
    for (size_t i = 0; i < doc_num; ++i) {
        doc_ids.emplace_back(i);
        tfs.emplace_back(i * 10);
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `encoder_`

```
    posting_field_doc_id->offset_ = offset;
    posting_field_doc_id->encoder_ = GetSkipListEncoder();
    offset += sizeof(u32);
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)


## F

### `Flush`

```
    }
    skiplist_writer_->Flush();
}
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `file_writer`

```
import :skiplist_writer;
import :file_writer;
import :posting_field;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `for`

```
import :skiplist_reader;
import :posting_list_format;
import third_party;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `format_option`

```

    PostingFormatOption format_option(of_term_frequency);
    auto doc_list_format_option = format_option.GetDocListFormatOption();
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)


## G

### `GetByteSliceList`

```

    auto byte_slice_list = skiplist_writer_->GetByteSliceList();

```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `GetDocListFormatOption`

```
    PostingFormatOption format_option(of_term_frequency);
    auto doc_list_format_option = format_option.GetDocListFormatOption();

```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `GetSkipListEncoder`

```
    posting_field_doc_id->offset_ = offset;
    posting_field_doc_id->encoder_ = GetSkipListEncoder();
    offset += sizeof(u32);
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `GetTotalSize`

```
        auto skiplist_reader = std::make_shared<SkipListReaderByteSlice>(doc_list_format_option);
        skiplist_reader->Load(byte_slice_list, stati...
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `get`

```
        auto skiplist_reader = std::make_shared<SkipListReaderPostingByteSlice>(doc_list_format_option);
        skiplist_reader->Load(skiplist_writer...
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)


## I

### `Init`

```
protected:
    void InitSkiplistWriter(PostingFields &posting_fields,
                            size_t doc_num,
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `InitSkiplistWriter`

```
protected:
    void InitSkiplistWriter(PostingFields &posting_fields,
                            size_t doc_num,
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :posting_byte_slice;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `in_doc_pos_state`

```
import :posting_byte_slice;
import :in_doc_pos_state;
import :byte_slice;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `index_defines`

```
import :byte_slice;
import :index_defines;
import :skiplist_writer;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.skiplist_reader;

```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.skiplist_reader;

```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)


## L

### `Load`

```
        auto skiplist_reader = std::make_shared<SkipListReaderByteSlice>(doc_list_format_option);
        skiplist_reader->Load(byte_slice_list, stati...
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `location_`

```
    auto posting_field_doc_id = new TypedPostingField<u32>;
    posting_field_doc_id->location_ = row_count++;
    posting_field_doc_id->offset_ = off...
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)


## M

### `make_shared`

```
    ~SkiplistReaderTest() {}
    void SetUp() override { skiplist_writer_ = std::make_shared<SkipListWriter>(); }
    void TearDown() override { skipl...
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `new`

```

    auto posting_field_doc_id = new TypedPostingField<u32>;
    posting_field_doc_id->location_ = row_count++;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `now_offset`

```

    u32 now_offset = 0;
    for (size_t i = 0; i < doc_num; ++i) {
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `nullptr`

```
protected:
    std::shared_ptr<SkipListWriter> skiplist_writer_ = nullptr;
    static constexpr size_t BUFFER_SIZE_ = 1024;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)


## O

### `of_term_frequency`

```

    PostingFormatOption format_option(of_term_frequency);
    auto doc_list_format_option = format_option.GetDocListFormatOption();
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `offset`

```
                            std::vector<u32> &deltas,
                            std::vector<u32> &offsets);

```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `offset_`

```
    posting_field_doc_id->location_ = row_count++;
    posting_field_doc_id->offset_ = offset;
    posting_field_doc_id->encoder_ = GetSkipListEncoder...
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `offsets`

```
                            std::vector<u32> &deltas,
                            std::vector<u32> &offsets);

```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `override`

```
    ~SkiplistReaderTest() {}
    void SetUp() override { skiplist_writer_ = std::make_shared<SkipListWriter>(); }
    void TearDown() override { skipl...
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)


## P

### `PostingFields`

```
protected:
    void InitSkiplistWriter(PostingFields &posting_fields,
                            size_t doc_num,
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `PostingFormatOption`

```

    PostingFormatOption format_option(of_term_frequency);
    auto doc_list_format_option = format_option.GetDocListFormatOption();
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `posting_byte_slice`

```
import :ut.base_test;
import :posting_byte_slice;
import :in_doc_pos_state;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `posting_byte_slice_reader`

```
import :posting_field;
import :posting_byte_slice_reader;
import :skiplist_reader;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `posting_field`

```
import :file_writer;
import :posting_field;
import :posting_byte_slice_reader;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `posting_field_doc_id`

```

    auto posting_field_doc_id = new TypedPostingField<u32>;
    posting_field_doc_id->location_ = row_count++;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `posting_field_offset`

```

    auto posting_field_offset = new TypedPostingField<u32>;
    posting_field_offset->location_ = row_count++;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `posting_field_tf`

```

    auto posting_field_tf = new TypedPostingField<u32>;
    posting_field_tf->location_ = row_count++;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `posting_fields`

```
protected:
    void InitSkiplistWriter(PostingFields &posting_fields,
                            size_t doc_num,
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `posting_list_format`

```
import :skiplist_reader;
import :posting_list_format;
import third_party;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `protected`

```

protected:
    void InitSkiplistWriter(PostingFields &posting_fields,
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `public`

```

class SkiplistReaderTest : public BaseTest {
public:
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)


## Q

### `query_doc_id`

```
        skiplist_reader->Load(byte_slice_list, static_cast<u32>(0), static_cast<u32>(byte_slice_list->GetTotalSize()));
        for (auto query_doc_id...
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)


## R

### `random`

```
import :byte_slice_reader;
import :random;

```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `res_delta`

```
    u32 res_offset = -1;
    u32 res_delta = -1;

```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `res_doc_id`

```

    u32 res_doc_id = -1;
    u32 res_prev_doc_id = -1;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `res_offset`

```
    u32 res_prev_doc_id = -1;
    u32 res_offset = -1;
    u32 res_delta = -1;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `res_prev_doc_id`

```
    u32 res_doc_id = -1;
    u32 res_prev_doc_id = -1;
    u32 res_offset = -1;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `reset`

```
    void SetUp() override { skiplist_writer_ = std::make_shared<SkipListWriter>(); }
    void TearDown() override { skiplist_writer_.reset(); }

```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `row_count`

```
                                            std::vector<u32> &offsets) {
    u8 row_count = 0;
    u32 offset = 0;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)


## S

### `SKIP_LIST_BUFFER_SIZE`

```
    PostingFields posting_fields;
    auto doc_num = SKIP_LIST_BUFFER_SIZE + 2;
    std::vector<u32> doc_ids;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `SetUp`

```
    ~SkiplistReaderTest() {}
    void SetUp() override { skiplist_writer_ = std::make_shared<SkipListWriter>(); }
    void TearDown() override { skipl...
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `SkipListReaderByteSlice`

```

TEST_F(SkiplistReaderTest, SkipListReaderByteSliceTest) {
    PostingFields posting_fields;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `SkipListReaderByteSliceTest`

```

TEST_F(SkiplistReaderTest, SkipListReaderByteSliceTest) {
    PostingFields posting_fields;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `SkipListReaderPostingByteSlice`

```

TEST_F(SkiplistReaderTest, SkipListReaderPostingByteSliceTest) {
    PostingFields posting_fields;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `SkipListReaderPostingByteSliceTest`

```

TEST_F(SkiplistReaderTest, SkipListReaderPostingByteSliceTest) {
    PostingFields posting_fields;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `SkipListWriter`

```
    ~SkiplistReaderTest() {}
    void SetUp() override { skiplist_writer_ = std::make_shared<SkipListWriter>(); }
    void TearDown() override { skipl...
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `SkipTo`

```
        for (auto query_doc_id = 0; query_doc_id < doc_num; ++query_doc_id) {
            skiplist_reader->SkipTo(query_doc_id, res_doc_id, res_prev_d...
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `SkiplistReaderTest`

```

class SkiplistReaderTest : public BaseTest {
public:
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `shared_ptr`

```
protected:
    std::shared_ptr<SkipListWriter> skiplist_writer_ = nullptr;
    static constexpr size_t BUFFER_SIZE_ = 1024;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `size_t`

```
    void InitSkiplistWriter(PostingFields &posting_fields,
                            size_t doc_num,
                            std::vector<u32> &d...
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `sizeof`

```
    posting_field_doc_id->encoder_ = GetSkipListEncoder();
    offset += sizeof(u32);

```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `skiplist_reader`

```

module infinity_core:ut.skiplist_reader;

```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `skiplist_writer`

```
import :index_defines;
import :skiplist_writer;
import :file_writer;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `skiplist_writer_`

```
    ~SkiplistReaderTest() {}
    void SetUp() override { skiplist_writer_ = std::make_shared<SkipListWriter>(); }
    void TearDown() override { skipl...
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `static`

```
    std::shared_ptr<SkipListWriter> skiplist_writer_ = nullptr;
    static constexpr size_t BUFFER_SIZE_ = 1024;
};
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `static_cast`

```
        auto skiplist_reader = std::make_shared<SkipListReaderByteSlice>(doc_list_format_option);
        skiplist_reader->Load(byte_slice_list, stati...
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `std`

```
    ~SkiplistReaderTest() {}
    void SetUp() override { skiplist_writer_ = std::make_shared<SkipListWriter>(); }
    void TearDown() override { skipl...
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(SkiplistReaderTest, SkipListReaderByteSliceTest) {
    PostingFields posting_fields;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `TearDown`

```
    void SetUp() override { skiplist_writer_ = std::make_shared<SkipListWriter>(); }
    void TearDown() override { skiplist_writer_.reset(); }

```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `TypedPostingField`

```

    auto posting_field_doc_id = new TypedPostingField<u32>;
    posting_field_doc_id->location_ = row_count++;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `tfs`

```
                            std::vector<u32> &doc_ids,
                            std::vector<u32> &tfs,
                            std::vector<u32>...
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `third_party`

```
import :posting_list_format;
import third_party;
import :byte_slice_reader;
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)


## U

### `u32`

```
                            size_t doc_num,
                            std::vector<u32> &doc_ids,
                            std::vector<u32> &tfs,
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)


## V

### `vector`

```
                            size_t doc_num,
                            std::vector<u32> &doc_ids,
                            std::vector<u32> &tfs,
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)

### `void`

```
    ~SkiplistReaderTest() {}
    void SetUp() override { skiplist_writer_ = std::make_shared<SkipListWriter>(); }
    void TearDown() override { skipl...
```

[↑ Back to docs](skiplist_reader_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
