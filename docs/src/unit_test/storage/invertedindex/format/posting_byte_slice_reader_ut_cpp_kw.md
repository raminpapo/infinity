# Keywords Index: posting_byte_slice_reader_ut.cpp

**Source:** `src/unit_test/storage/invertedindex/format/posting_byte_slice_reader_ut.cpp`
**Total Keywords:** 88

---


## A

### `ASSERT_EQ`

```
            ASSERT_TRUE(reader->Decode(doc_id_buffer.data() + i * flush_count, flush_count, decode_len));
            ASSERT_EQ(decode_len, (size_t)fl...
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `ASSERT_TRUE`

```
        for (; i < doc_count / flush_count; ++i) {
            ASSERT_TRUE(reader->Decode(doc_id_buffer.data() + i * flush_count, flush_count, decode_...
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `and`

```

#include "unit_test/gtest_expand.h"
#include <cassert>
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `assert`

```
#include "unit_test/gtest_expand.h"
#include <cassert>

```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)


## B

### `BaseTest`

```

class PostingByteSliceReaderTest : public BaseTest {
public:
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `buffer`

```

        std::vector<u32> doc_id_buffer(doc_count * 2);
        std::vector<uint16_t> doc_payload_buffer(doc_count * 2);
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `byte`

```

module infinity_core:ut.posting_byte_slice_reader;

```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)


## C

### `CheckDecode`

```
protected:
    void CheckDecode(u32 doc_count, u32 flush_count, std::shared_ptr<PostingByteSliceReader> &reader) {
        std::vector<u32> doc_id(doc...
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `CreateReader`

```

    std::shared_ptr<PostingByteSliceReader> CreateReader(u32 doc_id[], uint16_t doc_payload[], u32 doc_count, u32 flush_count) {
        posting_byte...
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `cassert`

```
#include "unit_test/gtest_expand.h"
#include <cassert>

```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `class`

```

class PostingByteSliceReaderTest : public BaseTest {
public:
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `const`

```

    void TestCheck(const u32 doc_count, u32 flush_count) {
        std::shared_ptr<PostingByteSliceReader> reader = CreateReader(doc_count, flush_cou...
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)


## D

### `Decode`

```
protected:
    void CheckDecode(u32 doc_count, u32 flush_count, std::shared_ptr<PostingByteSliceReader> &reader) {
        std::vector<u32> doc_id(doc...
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `DocListFormat`

```
    void SetUp() override {
        DocListFormatOption option(NO_TERM_FREQUENCY);
        doc_list_format_.reset(new DocListFormat(option));
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `DocListFormatOption`

```
    void SetUp() override {
        DocListFormatOption option(NO_TERM_FREQUENCY);
        doc_list_format_.reset(new DocListFormat(option));
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `data`

```
        for (; i < doc_count / flush_count; ++i) {
            ASSERT_TRUE(reader->Decode(doc_id_buffer.data() + i * flush_count, flush_count, decode_...
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `decode_len`

```

        size_t decode_len;
        u32 i = 0;
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `doc_count`

```
protected:
    void CheckDecode(u32 doc_count, u32 flush_count, std::shared_ptr<PostingByteSliceReader> &reader) {
        std::vector<u32> doc_id(doc...
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `doc_id`

```
    void CheckDecode(u32 doc_count, u32 flush_count, std::shared_ptr<PostingByteSliceReader> &reader) {
        std::vector<u32> doc_id(doc_count);
  ...
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `doc_id_buffer`

```

        std::vector<u32> doc_id_buffer(doc_count * 2);
        std::vector<uint16_t> doc_payload_buffer(doc_count * 2);
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `doc_list_format`

```
import :posting_byte_slice_reader;
import :doc_list_format_option;
import :index_defines;
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `doc_list_format_`

```
import :posting_byte_slice_reader;
import :doc_list_format_option;
import :index_defines;
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `doc_list_format_option`

```
import :posting_byte_slice_reader;
import :doc_list_format_option;
import :index_defines;
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `doc_payload`

```
        std::vector<u32> doc_id_buffer(doc_count * 2);
        std::vector<uint16_t> doc_payload_buffer(doc_count * 2);

```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `doc_payload_buffer`

```
        std::vector<u32> doc_id_buffer(doc_count * 2);
        std::vector<uint16_t> doc_payload_buffer(doc_count * 2);

```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `docid_t`

```

    docid_t doc_id_buffer[MAX_DOC_PER_RECORD];
    docpayload_t doc_payload_buffer[MAX_DOC_PER_RECORD];
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `docpayload_t`

```
    docid_t doc_id_buffer[MAX_DOC_PER_RECORD];
    docpayload_t doc_payload_buffer[MAX_DOC_PER_RECORD];

```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)


## E

### `EndPushBack`

```
            posting_byte_slice_->PushBack(1, doc_payload[i]);
            posting_byte_slice_->EndPushBack();
            if (posting_byte_slice_->Nee...
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `empty`

```
    {
        // empty posting buffer
        PostingByteSlice posting_buffer;
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)


## F

### `Flush`

```
            posting_byte_slice_->EndPushBack();
            if (posting_byte_slice_->NeedFlush(flush_count)) {
                posting_byte_slice_->Fl...
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `flush_count`

```
protected:
    void CheckDecode(u32 doc_count, u32 flush_count, std::shared_ptr<PostingByteSliceReader> &reader) {
        std::vector<u32> doc_id(doc...
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `flush_size`

```
    using namespace infinity;
    u32 flush_size = 5;
    std::shared_ptr<PostingByteSliceReader> reader = CreateReader(33, flush_size);
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `flushed`

```
    {
        // only has flushed byte slice
        PostingByteSlice posting_buffer;
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `for`

```
import :posting_byte_slice_reader;
import :doc_list_format_option;
import :index_defines;
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)


## G

### `get`

```
        posting_byte_slice_.reset(new PostingByteSlice());
        posting_byte_slice_->Init(doc_list_format_.get());
    }
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"
#include <cassert>
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)


## H

### `has`

```
    {
        // only has short buffer
        PostingByteSlice posting_buffer;
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)


## I

### `Init`

```
        posting_byte_slice_.reset(new PostingByteSlice());
        posting_byte_slice_->Init(doc_list_format_.get());
    }
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"
#include <cassert>
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `index_defines`

```
import :doc_list_format_option;
import :index_defines;

```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.posting_byte_slice_reader;

```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.posting_byte_slice_reader;

```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)


## M

### `MAX_DOC_PER_RECORD`

```

        u32 doc_id_buffer[MAX_DOC_PER_RECORD];
        size_t decode_len;
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)


## N

### `NO_TERM_FREQUENCY`

```
    void SetUp() override {
        DocListFormatOption option(NO_TERM_FREQUENCY);
        doc_list_format_.reset(new DocListFormat(option));
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `NeedFlush`

```
            posting_byte_slice_->EndPushBack();
            if (posting_byte_slice_->NeedFlush(flush_count)) {
                posting_byte_slice_->Fl...
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `new`

```
        DocListFormatOption option(NO_TERM_FREQUENCY);
        doc_list_format_.reset(new DocListFormat(option));
        posting_byte_slice_.reset(ne...
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)


## O

### `Open`

```
        std::shared_ptr<PostingByteSliceReader> reader(new PostingByteSliceReader);
        reader->Open(posting_byte_slice_.get());
        return re...
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `of_none`

```
    using namespace infinity;
    DocListFormatOption option(of_none);
    DocListFormat doc_list_format(option);
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `only`

```
    {
        // only has short buffer
        PostingByteSlice posting_buffer;
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `option`

```
import :posting_byte_slice_reader;
import :doc_list_format_option;
import :index_defines;
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `override`

```

    void SetUp() override {
        DocListFormatOption option(NO_TERM_FREQUENCY);
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)


## P

### `PostingByteSlice`

```

class PostingByteSliceReaderTest : public BaseTest {
public:
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `PostingByteSliceReader`

```

class PostingByteSliceReaderTest : public BaseTest {
public:
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `PostingByteSliceReaderTest`

```

class PostingByteSliceReaderTest : public BaseTest {
public:
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `PushBack`

```
        for (size_t i = 0; i < doc_count; ++i) {
            posting_byte_slice_->PushBack(0, doc_id[i]);
            posting_byte_slice_->PushBack(1,...
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `payload`

```
        std::vector<u32> doc_id(doc_count);
        std::vector<uint16_t> payload(doc_count);

```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `posting`

```

module infinity_core:ut.posting_byte_slice_reader;

```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `posting_buffer`

```
        // empty posting buffer
        PostingByteSlice posting_buffer;
        posting_buffer.Init(&doc_list_format);
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `posting_byte_slice`

```

module infinity_core:ut.posting_byte_slice_reader;

```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `posting_byte_slice_`

```

module infinity_core:ut.posting_byte_slice_reader;

```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `posting_byte_slice_reader`

```

module infinity_core:ut.posting_byte_slice_reader;

```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `protected`

```

protected:
    void CheckDecode(u32 doc_count, u32 flush_count, std::shared_ptr<PostingByteSliceReader> &reader) {
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `public`

```

class PostingByteSliceReaderTest : public BaseTest {
public:
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)


## R

### `reader`

```

module infinity_core:ut.posting_byte_slice_reader;

```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `reset`

```
        DocListFormatOption option(NO_TERM_FREQUENCY);
        doc_list_format_.reset(new DocListFormat(option));
        posting_byte_slice_.reset(ne...
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `return`

```
        reader->Open(posting_byte_slice_.get());
        return reader;
    }
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)


## S

### `SetUp`

```

    void SetUp() override {
        DocListFormatOption option(NO_TERM_FREQUENCY);
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `shared_ptr`

```
protected:
    void CheckDecode(u32 doc_count, u32 flush_count, std::shared_ptr<PostingByteSliceReader> &reader) {
        std::vector<u32> doc_id(doc...
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `short`

```
    {
        // only has short buffer
        PostingByteSlice posting_buffer;
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `size_t`

```

        size_t decode_len;
        u32 i = 0;
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `slice`

```

module infinity_core:ut.posting_byte_slice_reader;

```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `std`

```
protected:
    void CheckDecode(u32 doc_count, u32 flush_count, std::shared_ptr<PostingByteSliceReader> &reader) {
        std::vector<u32> doc_id(doc...
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(PostingByteSliceReaderTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `TearDown`

```
    }
    void TearDown() override {
        posting_byte_slice_.reset();
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `TestCheck`

```

    void TestCheck(const u32 doc_count, u32 flush_count) {
        std::shared_ptr<PostingByteSliceReader> reader = CreateReader(doc_count, flush_cou...
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `test1`

```

TEST_F(PostingByteSliceReaderTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `test2`

```

TEST_F(PostingByteSliceReaderTest, test2) {
    using namespace infinity;
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `test3`

```

TEST_F(PostingByteSliceReaderTest, test3) {
    using namespace infinity;
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)


## U

### `u32`

```
protected:
    void CheckDecode(u32 doc_count, u32 flush_count, std::shared_ptr<PostingByteSliceReader> &reader) {
        std::vector<u32> doc_id(doc...
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `uint16_t`

```
        std::vector<u32> doc_id(doc_count);
        std::vector<uint16_t> payload(doc_count);

```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"
#include <cassert>
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)


## V

### `vector`

```
    void CheckDecode(u32 doc_count, u32 flush_count, std::shared_ptr<PostingByteSliceReader> &reader) {
        std::vector<u32> doc_id(doc_count);
  ...
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)

### `void`

```

    void SetUp() override {
        DocListFormatOption option(NO_TERM_FREQUENCY);
```

[↑ Back to docs](posting_byte_slice_reader_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
