# Keywords Index: inmem_doc_list_decoder_ut.cpp

**Source:** `src/unit_test/storage/invertedindex/format/inmem_doc_list_decoder_ut.cpp`
**Total Keywords:** 136

---


## A

### `ASSERT_EQ`

```

        ASSERT_EQ(docids[0], first_doc_id);
        ASSERT_EQ(docids[doc_num - 1], last_doc_id);
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `ASSERT_TRUE`

```
        docid_t doc_buffer[1024];
        ASSERT_TRUE(doc_list_decoder.DecodeSkipList(0, prev_last_doc_id, last_doc_id, current_ttf));
        ASSERT_...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `AddPosition`

```
        for (size_t i = 0; i < 128; ++i) {
            doc_list_encoder_->AddPosition();
            doc_list_encoder_->EndDocument(i, default_documen...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)


## B

### `BaseTest`

```

class InMemDocListDecoderTest : public BaseTest {
public:
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `bool`

```

    InMemDocListDecoder *CreateDecoder(uint32_t doc_count, bool need_flush, bool need_tf) {
        optionflag_t op_flag = NO_TERM_FREQUENCY;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)


## C

### `CreateDecoder`

```

    InMemDocListDecoder *CreateDecoder(uint32_t doc_count, bool need_flush, bool need_tf) {
        optionflag_t op_flag = NO_TERM_FREQUENCY;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `class`

```

class InMemDocListDecoderTest : public BaseTest {
public:
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `const`

```
using namespace infinity;
constexpr u32 default_document_legnth = 10;

```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `constexpr`

```
using namespace infinity;
constexpr u32 default_document_legnth = 10;

```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `current_ttf`

```
        docid_t last_doc_id = 0;
        ttf_t current_ttf = 0;
        docid_t doc_buffer[1024];
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)


## D

### `DecodeCurrentDocIDBuffer`

```
        ASSERT_TRUE(doc_list_decoder.DecodeSkipList(0, prev_last_doc_id, last_doc_id, current_ttf));
        ASSERT_TRUE(doc_list_decoder.DecodeCurren...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `DecodeCurrentDocPayloadBuffer`

```
            docpayload_t docPayloadBuffer[1024];
            doc_list_decoder.DecodeCurrentDocPayloadBuffer(docPayloadBuffer);
            for (size_t...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `DecodeCurrentTFBuffer`

```
            tf_t tf_buffer[1024];
            doc_list_decoder.DecodeCurrentTFBuffer(tf_buffer);
            for (size_t i = 0; i < doc_num; ++i) {
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `DecodeSkipList`

```
        docid_t doc_buffer[1024];
        ASSERT_TRUE(doc_list_decoder.DecodeSkipList(0, prev_last_doc_id, last_doc_id, current_ttf));
        ASSERT_...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `DocListEncoder`

```
        doc_list_format_ptr_.reset(new DocListFormat(DocListFormatOption(OPTION_FLAG_NONE)));
        doc_list_encoder_ = new DocListEncoder(doc_list_...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `DocListFormat`

```
    void SetUp() override {
        doc_list_format_ptr_.reset(new DocListFormat(DocListFormatOption(OPTION_FLAG_NONE)));
        doc_list_encoder_ = ...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `DocListFormatOption`

```
    void SetUp() override {
        doc_list_format_ptr_.reset(new DocListFormat(DocListFormatOption(OPTION_FLAG_NONE)));
        doc_list_encoder_ = ...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `data`

```
            ASSERT_TRUE(decoder->DecodeSkipList(i * MAX_DOC_PER_RECORD, prev_last_doc_id, last_doc_id, ttf));
            ASSERT_TRUE(decoder->DecodeC...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `decode`

```

module infinity_core:ut.inmem_doc_list_decoder;

```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `decoder`

```

module infinity_core:ut.inmem_doc_list_decoder;

```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `default_document_legnth`

```
using namespace infinity;
constexpr u32 default_document_legnth = 10;

```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `delete`

```

        delete doc_list_encoder_;
    }
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `doc1`

```

    docid_t doc1 = 1;
    docid_t doc2 = 10;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `doc2`

```
    docid_t doc1 = 1;
    docid_t doc2 = 10;
    posting_buffer->PushBack(0, doc1);
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `doc_buffer`

```
        ttf_t current_ttf = 0;
        docid_t doc_buffer[1024];
        ASSERT_TRUE(doc_list_decoder.DecodeSkipList(0, prev_last_doc_id, last_doc_id,...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `doc_count`

```

    InMemDocListDecoder *CreateDecoder(uint32_t doc_count, bool need_flush, bool need_tf) {
        optionflag_t op_flag = NO_TERM_FREQUENCY;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `doc_list_decoder`

```

module infinity_core:ut.inmem_doc_list_decoder;

```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `doc_list_decoder_`

```
        doc_list_encoder_ = nullptr;
        doc_list_decoder_ = nullptr;
    }
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `doc_list_encoder`

```
import :doc_list_format_option;
import :doc_list_encoder;

```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `doc_list_encoder_`

```
    InMemDocListDecoderTest() {
        doc_list_encoder_ = nullptr;
        doc_list_decoder_ = nullptr;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `doc_list_encoder_ptr_`

```
    void TearDown() override {
        doc_list_encoder_ptr_.reset();
        doc_list_format_ptr_.reset();
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `doc_list_format`

```
import :inmem_doc_list_decoder;
import :doc_list_format_option;
import :doc_list_encoder;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `doc_list_format_option`

```
import :inmem_doc_list_decoder;
import :doc_list_format_option;
import :doc_list_encoder;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `doc_list_format_ptr_`

```
    void SetUp() override {
        doc_list_format_ptr_.reset(new DocListFormat(DocListFormatOption(OPTION_FLAG_NONE)));
        doc_list_encoder_ = ...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `doc_num`

```
protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, size_t doc_num, docid_t *docids, tf_t *tfs, docpayload_t *doc_payloads) {
      ...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `doc_payload`

```
protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, size_t doc_num, docid_t *docids, tf_t *tfs, docpayload_t *doc_payloads) {
      ...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `doc_payloads`

```
protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, size_t doc_num, docid_t *docids, tf_t *tfs, docpayload_t *doc_payloads) {
      ...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `docid_t`

```
protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, size_t doc_num, docid_t *docids, tf_t *tfs, docpayload_t *doc_payloads) {
      ...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `docids`

```
protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, size_t doc_num, docid_t *docids, tf_t *tfs, docpayload_t *doc_payloads) {
      ...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `docpayload_t`

```
protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, size_t doc_num, docid_t *docids, tf_t *tfs, docpayload_t *doc_payloads) {
      ...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)


## E

### `EndDocument`

```
            doc_list_encoder_->AddPosition();
            doc_list_encoder_->EndDocument(i, default_document_legnth, 0);
        }
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `EndPushBack`

```
            }
            posting_buffer->EndPushBack();
        }
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `expect_ttf`

```
            ASSERT_EQ(i * MAX_DOC_PER_RECORD, decoder->GetSeekedDocCount());
            ttf_t expect_ttf = need_tf ? 2 * i * MAX_DOC_PER_RECORD : 0;
...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)


## F

### `Flush`

```
        if (need_flush) {
            doc_list_encoder_ptr_->Flush();
        }
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `false`

```

    void TestDecode(const uint32_t doc_count, bool need_flush = false, bool need_tf = false) {
        InMemDocListDecoder *decoder = CreateDecoder(d...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `first_doc_id`

```
        ASSERT_TRUE(doc_list_decoder.DecodeCurrentDocIDBuffer(doc_buffer));
        docid_t first_doc_id = prev_last_doc_id + doc_buffer[0];

```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `flag`

```
protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, size_t doc_num, docid_t *docids, tf_t *tfs, docpayload_t *doc_payloads) {
      ...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `for`

```
import :inmem_doc_list_decoder;
import :doc_list_format_option;
import :doc_list_encoder;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `format_option`

```
import :inmem_doc_list_decoder;
import :doc_list_format_option;
import :doc_list_encoder;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)


## G

### `GetDocListBuffer`

```

    PostingByteSlice *posting_buffer = doc_list_encoder_->GetDocListBuffer();
    posting_buffer->Flush();
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `GetInMemDocListDecoder`

```
        }
        InMemDocListDecoder *decoder = doc_list_encoder_ptr_->GetInMemDocListDecoder();
        return decoder;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `GetSeekedDocCount`

```
            ASSERT_EQ((docid_t)((i + 1) * MAX_DOC_PER_RECORD - 1), last_doc_id);
            ASSERT_EQ(i * MAX_DOC_PER_RECORD, decoder->GetSeekedDocCo...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `get`

```
        doc_list_format_ptr_.reset(new DocListFormat(DocListFormatOption(OPTION_FLAG_NONE)));
        doc_list_encoder_ = new DocListEncoder(doc_list_...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)


## H

### `HasDocPayload`

```
            }
            if (doc_list_format_option.HasDocPayload()) {
                posting_buffer->PushBack(row++, doc_payloads[i]);
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `HasTfList`

```
            prev_doc_id = docids[i];
            if (doc_list_format_option.HasTfList()) {
                posting_buffer->PushBack(row++, tfs[i]);
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)


## I

### `InMemDocListDecoder`

```

class InMemDocListDecoderTest : public BaseTest {
public:
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `InMemDocListDecoderTest`

```

class InMemDocListDecoderTest : public BaseTest {
public:
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `Init`

```
        PostingByteSlice *posting_buffer = new PostingByteSlice();
        posting_buffer->Init(&doc_list_format);

```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `index_defines`

```

import :index_defines;
import :posting_byte_slice;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.inmem_doc_list_decoder;

```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.inmem_doc_list_decoder;

```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `inmem_doc_list_decoder`

```

module infinity_core:ut.inmem_doc_list_decoder;

```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)


## L

### `last_doc_id`

```

        docid_t prev_last_doc_id = 0;
        docid_t last_doc_id = 0;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)


## M

### `MAX_DOC_PER_RECORD`

```
        uint32_t i = 0;
        for (; i < doc_count / MAX_DOC_PER_RECORD; ++i) {
            ASSERT_TRUE(decoder->DecodeSkipList(i * MAX_DOC_PER_RECO...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `MAX_UNCOMPRESSED_DOC_LIST_SIZE`

```
    TestDecode(1);
    TestDecode(MAX_UNCOMPRESSED_DOC_LIST_SIZE + 1);
    TestDecode(MAX_DOC_PER_RECORD);
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `MAX_UNCOMPRESSED_SKIP_LIST_SIZE`

```
    TestDecode(MAX_DOC_PER_RECORD * 5 + 1);
    TestDecode(MAX_DOC_PER_RECORD * MAX_UNCOMPRESSED_SKIP_LIST_SIZE + 1);
    TestDecode(MAX_DOC_PER_RECOR...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)


## N

### `NO_TERM_FREQUENCY`

```
    InMemDocListDecoder *CreateDecoder(uint32_t doc_count, bool need_flush, bool need_tf) {
        optionflag_t op_flag = NO_TERM_FREQUENCY;
        ...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `NeedFlush`

```
        posting_buffer->EndPushBack();
        if (posting_buffer->NeedFlush()) {
            posting_buffer->Flush();
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;
constexpr u32 default_document_legnth = 10;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `need_flush`

```

    InMemDocListDecoder *CreateDecoder(uint32_t doc_count, bool need_flush, bool need_tf) {
        optionflag_t op_flag = NO_TERM_FREQUENCY;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `need_tf`

```

    InMemDocListDecoder *CreateDecoder(uint32_t doc_count, bool need_flush, bool need_tf) {
        optionflag_t op_flag = NO_TERM_FREQUENCY;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `new`

```
    void SetUp() override {
        doc_list_format_ptr_.reset(new DocListFormat(DocListFormatOption(OPTION_FLAG_NONE)));
        doc_list_encoder_ = ...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `nullptr`

```
    InMemDocListDecoderTest() {
        doc_list_encoder_ = nullptr;
        doc_list_decoder_ = nullptr;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)


## O

### `OPTION_FLAG_NONE`

```
    void SetUp() override {
        doc_list_format_ptr_.reset(new DocListFormat(DocListFormatOption(OPTION_FLAG_NONE)));
        doc_list_encoder_ = ...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `of_doc_payload`

```
    docpayload_t docPayloads[] = {2, 4};
    TestDecodeWithOptionFlag(of_doc_payload, 2, docids, nullptr, docPayloads);
}
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `of_term_frequency`

```
        if (need_tf) {
            op_flag |= of_term_frequency;
        }
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `one`

```

    // without skiplist, we only decode one time
    ASSERT_TRUE(!doc_list_decoder.DecodeSkipList(last_doc_id, prev_last_doc_id, last_doc_id, current...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `only`

```

    // without skiplist, we only decode one time
    ASSERT_TRUE(!doc_list_decoder.DecodeSkipList(last_doc_id, prev_last_doc_id, last_doc_id, current...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `op_flag`

```
    InMemDocListDecoder *CreateDecoder(uint32_t doc_count, bool need_flush, bool need_tf) {
        optionflag_t op_flag = NO_TERM_FREQUENCY;
        ...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `option`

```
import :inmem_doc_list_decoder;
import :doc_list_format_option;
import :doc_list_encoder;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `optionflag_t`

```
protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, size_t doc_num, docid_t *docids, tf_t *tfs, docpayload_t *doc_payloads) {
      ...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `override`

```

    void SetUp() override {
        doc_list_format_ptr_.reset(new DocListFormat(DocListFormatOption(OPTION_FLAG_NONE)));
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)


## P

### `PostingByteSlice`

```
        DocListFormat doc_list_format(doc_list_format_option);
        PostingByteSlice *posting_buffer = new PostingByteSlice();
        posting_buff...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `PushBack`

```
            uint8_t row = 0;
            posting_buffer->PushBack(row++, docids[i] - prev_doc_id);
            prev_doc_id = docids[i];
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `posting_buffer`

```
        DocListFormat doc_list_format(doc_list_format_option);
        PostingByteSlice *posting_buffer = new PostingByteSlice();
        posting_buff...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `posting_byte_slice`

```
import :index_defines;
import :posting_byte_slice;
import :inmem_doc_list_decoder;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `pre_doc_id`

```

        docid_t pre_doc_id = 0;
        for (uint32_t i = 0; i < doc_count; ++i) {
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `prev_doc_id`

```

        docid_t prev_doc_id = 0;
        for (size_t i = 0; i < doc_num; ++i) {
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `prev_last_doc_id`

```

        docid_t prev_last_doc_id = 0;
        docid_t last_doc_id = 0;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `protected`

```

protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, size_t doc_num, docid_t *docids, tf_t *tfs, docpayload_t *doc_payloads) {
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `public`

```

class InMemDocListDecoderTest : public BaseTest {
public:
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)


## R

### `reset`

```
    void SetUp() override {
        doc_list_format_ptr_.reset(new DocListFormat(DocListFormatOption(OPTION_FLAG_NONE)));
        doc_list_encoder_ = ...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `return`

```
        InMemDocListDecoder *decoder = doc_list_encoder_ptr_->GetInMemDocListDecoder();
        return decoder;
    }
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `row`

```
        for (size_t i = 0; i < doc_num; ++i) {
            uint8_t row = 0;
            posting_buffer->PushBack(row++, docids[i] - prev_doc_id);
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)


## S

### `SKIP_LIST_BUFFER_SIZE`

```
    TestDecode(MAX_DOC_PER_RECORD * MAX_UNCOMPRESSED_SKIP_LIST_SIZE + 1);
    TestDecode(MAX_DOC_PER_RECORD * SKIP_LIST_BUFFER_SIZE + 1);
    TestDeco...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `SetUp`

```

    void SetUp() override {
        doc_list_format_ptr_.reset(new DocListFormat(DocListFormatOption(OPTION_FLAG_NONE)));
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<DocListFormat> doc_list_format_ptr_;
    std::shared_ptr<DocListEncoder> doc_list_encoder_ptr_;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `size_t`

```

        for (size_t i = 0; i < 128; ++i) {
            doc_list_encoder_->AddPosition();
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `skiplist`

```

    // without skiplist, we only decode one time
    ASSERT_TRUE(!doc_list_decoder.DecodeSkipList(last_doc_id, prev_last_doc_id, last_doc_id, current...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `std`

```

        std::vector<docid_t> doc_buffer(doc_count);
        std::vector<docpayload_t> doc_payload(doc_count);
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(InMemDocListDecoderTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `TearDown`

```
    }
    void TearDown() override {
        doc_list_encoder_ptr_.reset();
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `TestDecode`

```
protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, size_t doc_num, docid_t *docids, tf_t *tfs, docpayload_t *doc_payloads) {
      ...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `TestDecodeWithOptionFlag`

```
protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, size_t doc_num, docid_t *docids, tf_t *tfs, docpayload_t *doc_payloads) {
      ...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `test1`

```

TEST_F(InMemDocListDecoderTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `test10`

```

TEST_F(InMemDocListDecoderTest, test10) {
    using namespace infinity;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `test11`

```

TEST_F(InMemDocListDecoderTest, test11) {
    using namespace infinity;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `test12`

```

TEST_F(InMemDocListDecoderTest, test12) {
    using namespace infinity;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `test2`

```

TEST_F(InMemDocListDecoderTest, test2) {
    using namespace infinity;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `test3`

```

TEST_F(InMemDocListDecoderTest, test3) {
    using namespace infinity;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `test4`

```

TEST_F(InMemDocListDecoderTest, test4) {
    using namespace infinity;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `test5`

```

TEST_F(InMemDocListDecoderTest, test5) {
    using namespace infinity;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `test6`

```

TEST_F(InMemDocListDecoderTest, test6) {
    using namespace infinity;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `test7`

```

TEST_F(InMemDocListDecoderTest, test7) {
    using namespace infinity;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `test8`

```

TEST_F(InMemDocListDecoderTest, test8) {
    using namespace infinity;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `test9`

```

TEST_F(InMemDocListDecoderTest, test9) {
    using namespace infinity;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `tf_buffer`

```
        if (doc_list_format_option.HasTfList()) {
            tf_t tf_buffer[1024];
            doc_list_decoder.DecodeCurrentTFBuffer(tf_buffer);
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `tf_t`

```
protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, size_t doc_num, docid_t *docids, tf_t *tfs, docpayload_t *doc_payloads) {
      ...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `tfs`

```
protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, size_t doc_num, docid_t *docids, tf_t *tfs, docpayload_t *doc_payloads) {
      ...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `time`

```

    // without skiplist, we only decode one time
    ASSERT_TRUE(!doc_list_decoder.DecodeSkipList(last_doc_id, prev_last_doc_id, last_doc_id, current...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `true`

```

    TestDecode(1, true);
    TestDecode(MAX_UNCOMPRESSED_DOC_LIST_SIZE + 1, true);
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `ttf`

```
        docid_t last_doc_id = 0;
        ttf_t current_ttf = 0;
        docid_t doc_buffer[1024];
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `ttf_t`

```
        docid_t last_doc_id = 0;
        ttf_t current_ttf = 0;
        docid_t doc_buffer[1024];
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)


## U

### `u32`

```
using namespace infinity;
constexpr u32 default_document_legnth = 10;

```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `uint32_t`

```

    InMemDocListDecoder *CreateDecoder(uint32_t doc_count, bool need_flush, bool need_tf) {
        optionflag_t op_flag = NO_TERM_FREQUENCY;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `uint8_t`

```
        for (size_t i = 0; i < doc_num; ++i) {
            uint8_t row = 0;
            posting_buffer->PushBack(row++, docids[i] - prev_doc_id);
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
constexpr u32 default_document_legnth = 10;
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)


## V

### `vector`

```

        std::vector<docid_t> doc_buffer(doc_count);
        std::vector<docpayload_t> doc_payload(doc_count);
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)

### `void`

```

    void SetUp() override {
        doc_list_format_ptr_.reset(new DocListFormat(DocListFormatOption(OPTION_FLAG_NONE)));
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)


## W

### `without`

```

    // without skiplist, we only decode one time
    ASSERT_TRUE(!doc_list_decoder.DecodeSkipList(last_doc_id, prev_last_doc_id, last_doc_id, current...
```

[↑ Back to docs](inmem_doc_list_decoder_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
