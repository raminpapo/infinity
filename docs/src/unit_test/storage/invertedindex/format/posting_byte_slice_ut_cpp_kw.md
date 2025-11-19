# Keywords Index: posting_byte_slice_ut.cpp

**Source:** `src/unit_test/storage/invertedindex/format/posting_byte_slice_ut.cpp`
**Total Keywords:** 73

---


## A

### `ASSERT_EQ`

```
    reader.Decode(doc_id_buffer, MAX_DOC_PER_RECORD, decode_len);
    ASSERT_EQ((uint32_t)1, doc_id_buffer[0]);
    ASSERT_EQ((uint32_t)2, doc_id_buff...
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `ASSERT_TRUE`

```
    FlushInfo flush_info = posting_byte_slice_->GetFlushInfo();
    ASSERT_TRUE(flush_info.IsValidPostingBuffer());

```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `actual_decode_len`

```
    uint16_t doc_payload_buffer[count * 2];
    size_t actual_decode_len;
    reader.Decode(buffer, decode_len, actual_decode_len);
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)


## B

### `BaseTest`

```

class PostingByteSliceTest : public BaseTest {
public:
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `buffer`

```

    uint32_t doc_id_buffer[MAX_DOC_PER_RECORD];
    uint16_t doc_payload_buffer[MAX_DOC_PER_RECORD];
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)


## C

### `class`

```

class PostingByteSliceTest : public BaseTest {
public:
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `const`

```

    const int32_t decode_len = 5;
    const int32_t count = 11;
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `count`

```
    const int32_t decode_len = 5;
    const int32_t count = 11;
    for (uint32_t i = 0; i < count; ++i) {
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)


## D

### `Decode`

```
    size_t decode_len;
    reader.Decode(doc_id_buffer, MAX_DOC_PER_RECORD, decode_len);
    ASSERT_EQ((uint32_t)1, doc_id_buffer[0]);
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `DocListFormat`

```
    void SetUp() override {
        DocListFormatOption option(NO_TERM_FREQUENCY);
        doc_list_format_.reset(new DocListFormat(option));
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `DocListFormatOption`

```
    void SetUp() override {
        DocListFormatOption option(NO_TERM_FREQUENCY);
        doc_list_format_.reset(new DocListFormat(option));
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `decode_len`

```

    size_t decode_len;
    reader.Decode(doc_id_buffer, MAX_DOC_PER_RECORD, decode_len);
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `doc_id_buffer`

```

    uint32_t doc_id_buffer[MAX_DOC_PER_RECORD];
    uint16_t doc_payload_buffer[MAX_DOC_PER_RECORD];
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `doc_list_format_`

```
import :posting_byte_slice_reader;
import :doc_list_format_option;
import :index_defines;
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `doc_list_format_option`

```
import :posting_byte_slice_reader;
import :doc_list_format_option;
import :index_defines;
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `doc_payload_buffer`

```
    uint32_t doc_id_buffer[MAX_DOC_PER_RECORD];
    uint16_t doc_payload_buffer[MAX_DOC_PER_RECORD];

```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)


## E

### `EndPushBack`

```
    posting_byte_slice_->PushBack(1, (uint16_t)2);
    posting_byte_slice_->EndPushBack();

```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)


## F

### `Flush`

```

    FlushInfo flush_info = posting_byte_slice_->GetFlushInfo();
    ASSERT_TRUE(flush_info.IsValidPostingBuffer());
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `FlushInfo`

```

    FlushInfo flush_info = posting_byte_slice_->GetFlushInfo();
    ASSERT_TRUE(flush_info.IsValidPostingBuffer());
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `flush_info`

```
import :index_defines;
import :flush_info;

```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `for`

```
import :posting_byte_slice_reader;
import :doc_list_format_option;
import :index_defines;
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)


## G

### `GetBufferSize`

```
    ASSERT_EQ((uint32_t)1, flush_info.GetFlushCount());
    ASSERT_EQ((size_t)0, posting_byte_slice_->GetBufferSize());
    ASSERT_EQ((size_t)0, posti...
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `GetByteSliceList`

```
    ASSERT_EQ(snapshot_posting_byte_slice.GetTotalCount(), posting_byte_slice_->GetTotalCount());
    ASSERT_EQ(snapshot_posting_byte_slice.GetByteSli...
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `GetFlushCount`

```
    ASSERT_TRUE(!flush_info.IsValidPostingBuffer());
    ASSERT_EQ((uint32_t)1, flush_info.GetFlushCount());
    ASSERT_EQ((size_t)0, posting_byte_sli...
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `GetFlushInfo`

```

    FlushInfo flush_info = posting_byte_slice_->GetFlushInfo();
    ASSERT_TRUE(flush_info.IsValidPostingBuffer());
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `GetTotalCount`

```

    ASSERT_EQ(snapshot_posting_byte_slice.GetTotalCount(), posting_byte_slice_->GetTotalCount());
    ASSERT_EQ(snapshot_posting_byte_slice.GetByteSl...
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `get`

```
        posting_byte_slice_.reset(new PostingByteSlice());
        posting_byte_slice_->Init(doc_list_format_.get());
    }
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)


## I

### `Init`

```
        posting_byte_slice_.reset(new PostingByteSlice());
        posting_byte_slice_->Init(doc_list_format_.get());
    }
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `IsValidPostingBuffer`

```
    FlushInfo flush_info = posting_byte_slice_->GetFlushInfo();
    ASSERT_TRUE(flush_info.IsValidPostingBuffer());

```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `index_defines`

```
import :doc_list_format_option;
import :index_defines;
import :flush_info;
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.posting_byte_slice;

```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.posting_byte_slice;

```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `int32_t`

```

    posting_byte_slice_->PushBack(0, (uint32_t)1);
    posting_byte_slice_->PushBack(1, (uint16_t)2);
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)


## M

### `MAX_DOC_PER_RECORD`

```

    uint32_t doc_id_buffer[MAX_DOC_PER_RECORD];
    uint16_t doc_payload_buffer[MAX_DOC_PER_RECORD];
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)


## N

### `NO_TERM_FREQUENCY`

```
    void SetUp() override {
        DocListFormatOption option(NO_TERM_FREQUENCY);
        doc_list_format_.reset(new DocListFormat(option));
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `NeedFlush`

```

        if (posting_byte_slice_->NeedFlush(decode_len)) {
            posting_byte_slice_->Flush();
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `new`

```
        DocListFormatOption option(NO_TERM_FREQUENCY);
        doc_list_format_.reset(new DocListFormat(option));
        posting_byte_slice_.reset(ne...
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)


## O

### `Open`

```
    PostingByteSliceReader reader;
    reader.Open(posting_byte_slice_.get());

```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `option`

```
import :posting_byte_slice_reader;
import :doc_list_format_option;
import :index_defines;
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `override`

```
    ~PostingByteSliceTest() {}
    void SetUp() override {
        DocListFormatOption option(NO_TERM_FREQUENCY);
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)


## P

### `PostingByteSlice`

```

class PostingByteSliceTest : public BaseTest {
public:
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `PostingByteSliceReader`

```

    PostingByteSliceReader reader;
    reader.Open(posting_byte_slice_.get());
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `PostingByteSliceTest`

```

class PostingByteSliceTest : public BaseTest {
public:
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `PushBack`

```

    posting_byte_slice_->PushBack(0, (uint32_t)1);
    posting_byte_slice_->PushBack(1, (uint16_t)2);
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `posting_byte_slice`

```

module infinity_core:ut.posting_byte_slice;

```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `posting_byte_slice_`

```
import :posting_byte_slice;
import :posting_byte_slice_reader;
import :doc_list_format_option;
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `posting_byte_slice_reader`

```
import :posting_byte_slice;
import :posting_byte_slice_reader;
import :doc_list_format_option;
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `protected`

```

protected:
    std::shared_ptr<PostingByteSlice> posting_byte_slice_;
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `public`

```

class PostingByteSliceTest : public BaseTest {
public:
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)


## R

### `reader`

```
import :posting_byte_slice;
import :posting_byte_slice_reader;
import :doc_list_format_option;
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `reset`

```
        DocListFormatOption option(NO_TERM_FREQUENCY);
        doc_list_format_.reset(new DocListFormat(option));
        posting_byte_slice_.reset(ne...
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)


## S

### `SetUp`

```
    ~PostingByteSliceTest() {}
    void SetUp() override {
        DocListFormatOption option(NO_TERM_FREQUENCY);
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `SnapShot`

```
    PostingByteSlice snapshot_posting_byte_slice;
    posting_byte_slice_->SnapShot(&snapshot_posting_byte_slice);

```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `shared_ptr`

```
protected:
    std::shared_ptr<PostingByteSlice> posting_byte_slice_;
    std::shared_ptr<DocListFormat> doc_list_format_;
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `size_t`

```

    size_t decode_len;
    reader.Decode(doc_id_buffer, MAX_DOC_PER_RECORD, decode_len);
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `snapshot_posting_byte_slice`

```

    PostingByteSlice snapshot_posting_byte_slice;
    posting_byte_slice_->SnapShot(&snapshot_posting_byte_slice);
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `std`

```
protected:
    std::shared_ptr<PostingByteSlice> posting_byte_slice_;
    std::shared_ptr<DocListFormat> doc_list_format_;
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(PostingByteSliceTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override {
        posting_byte_slice_.reset();
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `test1`

```

TEST_F(PostingByteSliceTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `test2`

```

TEST_F(PostingByteSliceTest, test2) {
    using namespace infinity;
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `test3`

```

TEST_F(PostingByteSliceTest, test3) {
    using namespace infinity;
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)


## U

### `uint16_t`

```
    posting_byte_slice_->PushBack(0, (uint32_t)1);
    posting_byte_slice_->PushBack(1, (uint16_t)2);
    posting_byte_slice_->EndPushBack();
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `uint32_t`

```

    posting_byte_slice_->PushBack(0, (uint32_t)1);
    posting_byte_slice_->PushBack(1, (uint16_t)2);
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)


## V

### `void`

```
    ~PostingByteSliceTest() {}
    void SetUp() override {
        DocListFormatOption option(NO_TERM_FREQUENCY);
```

[↑ Back to docs](posting_byte_slice_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
