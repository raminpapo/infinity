# Keywords Index: skiplist_writer_ut.cpp

**Source:** `src/unit_test/storage/invertedindex/format/skiplist_writer_ut.cpp`
**Total Keywords:** 105

---


## A

### `ASSERT_EQ`

```
        auto value = val_buffer[i];
        ASSERT_EQ(value, expected_values[i]);
    }
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `ASSERT_NE`

```

    ASSERT_NE(nullptr, skiplist_writer_);
    PostingFields posting_fields;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `ASSERT_TRUE`

```
    size_t decode_len;
    ASSERT_TRUE(reader->Decode<u32>(val_buffer, SKIP_LIST_BUFFER_SIZE, decode_len));
    ASSERT_TRUE(reader->Decode<u32>(val_bu...
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `AddItem`

```
    for (int i = 0; i < SKIP_LIST_BUFFER_SIZE + 2; ++i) {
        skiplist_writer_->AddItem(delta);
        now_value += delta;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `AddValue`

```
    posting_field->encoder_ = GetSkipListEncoder();
    posting_fields.AddValue(posting_field);
    skiplist_writer_->Init(&posting_fields);
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `auto`

```
    PostingFields posting_fields;
    auto posting_field = new TypedPostingField<u32>();
    posting_field->encoder_ = GetSkipListEncoder();
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)


## B

### `BUFFER_SIZE_`

```
    std::shared_ptr<SkipListWriter> skiplist_writer_ = nullptr;
    static constexpr size_t BUFFER_SIZE_ = 1024;
};
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `BaseTest`

```

class SkipListWriterTest : public BaseTest {
public:
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :skiplist_writer;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)


## C

### `CreateFileWriter`

```
protected:
    std::shared_ptr<FileWriter> CreateFileWriter(std::string file_name);

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `class`

```

class SkipListWriterTest : public BaseTest {
public:
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `const`

```
    std::shared_ptr<SkipListWriter> skiplist_writer_ = nullptr;
    static constexpr size_t BUFFER_SIZE_ = 1024;
};
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `constexpr`

```
    std::shared_ptr<SkipListWriter> skiplist_writer_ = nullptr;
    static constexpr size_t BUFFER_SIZE_ = 1024;
};
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)


## D

### `Decode`

```
    size_t decode_len;
    ASSERT_TRUE(reader->Decode<u32>(val_buffer, SKIP_LIST_BUFFER_SIZE, decode_len));
    ASSERT_TRUE(reader->Decode<u32>(val_bu...
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `Dump`

```

    skiplist_writer_->Dump(file_writer);

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `decode_len`

```
    u32 val_buffer[BUFFER_SIZE_];
    size_t decode_len;
    ASSERT_TRUE(reader->Decode<u32>(val_buffer, SKIP_LIST_BUFFER_SIZE, decode_len));
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `delta`

```
    skiplist_writer_->Init(&posting_fields);
    const u32 delta = 10;

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)


## E

### `emplace_back`

```
        now_value += delta;
        expected_values.emplace_back(now_value);
    }
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `encoder_`

```
    auto posting_field = new TypedPostingField<u32>();
    posting_field->encoder_ = GetSkipListEncoder();
    posting_fields.AddValue(posting_field);
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `expected_keys`

```

    std::vector<u32> expected_keys;
    std::vector<u32> expected_values;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `expected_values`

```

    std::vector<u32> expected_values;
    u32 now_value = 0;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `expected_values1`

```
    std::vector<u32> expected_keys;
    std::vector<u32> expected_values1;
    std::vector<u32> expected_values2;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `expected_values2`

```
    std::vector<u32> expected_values1;
    std::vector<u32> expected_values2;

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)


## F

### `FileWriter`

```
protected:
    std::shared_ptr<FileWriter> CreateFileWriter(std::string file_name);

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `file_name`

```
protected:
    std::shared_ptr<FileWriter> CreateFileWriter(std::string file_name);

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `file_path`

```

std::shared_ptr<FileWriter> SkipListWriterTest::CreateFileWriter(std::string file_path) {
    return std::make_shared<FileWriter>(file_path, BUFFER_S...
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `file_writer`

```
import :posting_field;
import :file_writer;

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `for`

```
    u32 now_value = 0;
    for (int i = 0; i < SKIP_LIST_BUFFER_SIZE + 2; ++i) {
        skiplist_writer_->AddItem(delta);
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)


## G

### `GetFullTmpDir`

```

    std::string file_path = std::string(GetFullTmpDir()) + "/skiplist_writer_test1.txt";
    auto file_writer = CreateFileWriter(file_path);
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `GetSkipListEncoder`

```
    auto posting_field = new TypedPostingField<u32>();
    posting_field->encoder_ = GetSkipListEncoder();
    posting_fields.AddValue(posting_field);
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `get`

```
    auto reader = std::make_shared<PostingByteSliceReader>();
    reader->Open(skiplist_writer_.get());

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)


## I

### `Init`

```
    posting_fields.AddValue(posting_field);
    skiplist_writer_->Init(&posting_fields);
    const u32 delta = 10;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :skiplist_writer;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `index_defines`

```
import :posting_byte_slice;
import :index_defines;
import :posting_field;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.skiplist_writer;

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.skiplist_writer;

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `int`

```
    u32 now_value = 0;
    for (int i = 0; i < SKIP_LIST_BUFFER_SIZE + 2; ++i) {
        skiplist_writer_->AddItem(delta);
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)


## K

### `key_buffer`

```

    u32 key_buffer[BUFFER_SIZE_];
    u32 val_buffer[BUFFER_SIZE_];
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)


## L

### `location_`

```
    auto posting_field_key = new TypedPostingField<u32>;
    posting_field_key->location_ = row_count++;
    posting_field_key->offset_ = offset;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)


## M

### `make_shared`

```
    ~SkipListWriterTest() {}
    void SetUp() override { skiplist_writer_ = std::make_shared<SkipListWriter>(); }

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `new`

```
    PostingFields posting_fields;
    auto posting_field = new TypedPostingField<u32>();
    posting_field->encoder_ = GetSkipListEncoder();
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `now_key`

```

    u32 now_key = 0;
    u32 now_value = 0;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `now_value`

```
    std::vector<u32> expected_values;
    u32 now_value = 0;
    for (int i = 0; i < SKIP_LIST_BUFFER_SIZE + 2; ++i) {
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `now_value1`

```
    u32 now_key = 0;
    u32 now_value1 = 0;
    u32 now_value2 = 0;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `now_value2`

```
    u32 now_value1 = 0;
    u32 now_value2 = 0;
    skiplist_writer_->AddItem(now_key, now_value1, now_value2);
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `nullptr`

```
protected:
    std::shared_ptr<SkipListWriter> skiplist_writer_ = nullptr;
    static constexpr size_t BUFFER_SIZE_ = 1024;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)


## O

### `Open`

```
    auto reader = std::make_shared<PostingByteSliceReader>();
    reader->Open(skiplist_writer_.get());

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `offset`

```
    u8 row_count = 0;
    u32 offset = 0;

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `offset_`

```
    posting_field_key->location_ = row_count++;
    posting_field_key->offset_ = offset;
    posting_field_key->encoder_ = GetSkipListEncoder();
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `override`

```
    ~SkipListWriterTest() {}
    void SetUp() override { skiplist_writer_ = std::make_shared<SkipListWriter>(); }

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)


## P

### `PostingByteSliceReader`

```

    auto reader = std::make_shared<PostingByteSliceReader>();
    reader->Open(skiplist_writer_.get());
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `PostingFields`

```
    ASSERT_NE(nullptr, skiplist_writer_);
    PostingFields posting_fields;
    auto posting_field = new TypedPostingField<u32>();
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `posting_byte_slice`

```
import :skiplist_writer;
import :posting_byte_slice_reader;
import :posting_byte_slice;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `posting_byte_slice_reader`

```
import :skiplist_writer;
import :posting_byte_slice_reader;
import :posting_byte_slice;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `posting_field`

```
import :index_defines;
import :posting_field;
import :file_writer;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `posting_field_key`

```

    auto posting_field_key = new TypedPostingField<u32>;
    posting_field_key->location_ = row_count++;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `posting_field_value`

```

    auto posting_field_value = new TypedPostingField<u32>;
    posting_field_value->location_ = row_count++;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `posting_field_value1`

```

    auto posting_field_value1 = new TypedPostingField<u32>;
    posting_field_value1->location_ = row_count++;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `posting_field_value2`

```

    auto posting_field_value2 = new TypedPostingField<u32>;
    posting_field_value2->location_ = row_count++;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `posting_fields`

```
    ASSERT_NE(nullptr, skiplist_writer_);
    PostingFields posting_fields;
    auto posting_field = new TypedPostingField<u32>();
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `protected`

```

protected:
    std::shared_ptr<FileWriter> CreateFileWriter(std::string file_name);
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `public`

```

class SkipListWriterTest : public BaseTest {
public:
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)


## R

### `read_key`

```

    u32 read_key = 0;
    u32 read_value = 0;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `read_value`

```
    u32 read_key = 0;
    u32 read_value = 0;
    for (size_t i = 0; i < SKIP_LIST_BUFFER_SIZE + 2; ++i) {
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `read_value1`

```
    u32 read_key = 0;
    u32 read_value1 = 0;
    u32 read_value2 = 0;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `read_value2`

```
    u32 read_value1 = 0;
    u32 read_value2 = 0;
    for (size_t i = 0; i < SKIP_LIST_BUFFER_SIZE + 3; ++i) {
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `reader`

```
import :skiplist_writer;
import :posting_byte_slice_reader;
import :posting_byte_slice;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `reset`

```

    void TearDown() override { skiplist_writer_.reset(); }

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `return`

```
std::shared_ptr<FileWriter> SkipListWriterTest::CreateFileWriter(std::string file_path) {
    return std::make_shared<FileWriter>(file_path, BUFFER_SI...
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `row_count`

```

    u8 row_count = 0;
    u32 offset = 0;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)


## S

### `SKIP_LIST_BUFFER_SIZE`

```
    u32 now_value = 0;
    for (int i = 0; i < SKIP_LIST_BUFFER_SIZE + 2; ++i) {
        skiplist_writer_->AddItem(delta);
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `SetUp`

```
    ~SkipListWriterTest() {}
    void SetUp() override { skiplist_writer_ = std::make_shared<SkipListWriter>(); }

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `SkipListWriter`

```

class SkipListWriterTest : public BaseTest {
public:
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `SkipListWriterTest`

```

class SkipListWriterTest : public BaseTest {
public:
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `shared_ptr`

```
protected:
    std::shared_ptr<FileWriter> CreateFileWriter(std::string file_name);

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `size_t`

```
    std::shared_ptr<SkipListWriter> skiplist_writer_ = nullptr;
    static constexpr size_t BUFFER_SIZE_ = 1024;
};
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `sizeof`

```
    posting_field_key->encoder_ = GetSkipListEncoder();
    offset += sizeof(u32);

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `skiplist_writer`

```

module infinity_core:ut.skiplist_writer;

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `skiplist_writer_`

```
    ~SkipListWriterTest() {}
    void SetUp() override { skiplist_writer_ = std::make_shared<SkipListWriter>(); }

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `skiplist_writer_test1`

```

    std::string file_path = std::string(GetFullTmpDir()) + "/skiplist_writer_test1.txt";
    auto file_writer = CreateFileWriter(file_path);
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `skiplist_writer_test2`

```

    std::string file_path = std::string(GetFullTmpDir()) + "/skiplist_writer_test2.txt";
    auto file_writer = CreateFileWriter(file_path);
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `skiplist_writer_test3`

```

    std::string file_path = std::string(GetFullTmpDir()) + "/skiplist_writer_test3.txt";
    auto file_writer = CreateFileWriter(file_path);
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `static`

```
    std::shared_ptr<SkipListWriter> skiplist_writer_ = nullptr;
    static constexpr size_t BUFFER_SIZE_ = 1024;
};
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `std`

```
    ~SkipListWriterTest() {}
    void SetUp() override { skiplist_writer_ = std::make_shared<SkipListWriter>(); }

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `string`

```
protected:
    std::shared_ptr<FileWriter> CreateFileWriter(std::string file_name);

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(SkipListWriterTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override { skiplist_writer_.reset(); }

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `TypedPostingField`

```
    PostingFields posting_fields;
    auto posting_field = new TypedPostingField<u32>();
    posting_field->encoder_ = GetSkipListEncoder();
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `test1`

```

TEST_F(SkipListWriterTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `test2`

```

TEST_F(SkipListWriterTest, test2) {
    using namespace infinity;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `test3`

```

TEST_F(SkipListWriterTest, test3) {
    using namespace infinity;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `txt`

```

    std::string file_path = std::string(GetFullTmpDir()) + "/skiplist_writer_test1.txt";
    auto file_writer = CreateFileWriter(file_path);
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)


## U

### `u32`

```
    PostingFields posting_fields;
    auto posting_field = new TypedPostingField<u32>();
    posting_field->encoder_ = GetSkipListEncoder();
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)


## V

### `val1_buffer`

```
    u32 key_buffer[BUFFER_SIZE_];
    u32 val1_buffer[BUFFER_SIZE_];
    u32 val2_buffer[BUFFER_SIZE_];
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `val2_buffer`

```
    u32 val1_buffer[BUFFER_SIZE_];
    u32 val2_buffer[BUFFER_SIZE_];
    size_t decode_len;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `val_buffer`

```

    u32 val_buffer[BUFFER_SIZE_];
    size_t decode_len;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `value`

```

    std::vector<u32> expected_values;
    u32 now_value = 0;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `vector`

```

    std::vector<u32> expected_values;
    u32 now_value = 0;
```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)

### `void`

```
    ~SkipListWriterTest() {}
    void SetUp() override { skiplist_writer_ = std::make_shared<SkipListWriter>(); }

```

[↑ Back to docs](skiplist_writer_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
