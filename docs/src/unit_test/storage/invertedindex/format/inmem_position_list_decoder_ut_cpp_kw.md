# Keywords Index: inmem_position_list_decoder_ut.cpp

**Source:** `src/unit_test/storage/invertedindex/format/inmem_position_list_decoder_ut.cpp`
**Total Keywords:** 103

---


## A

### `ASSERT_EQ`

```
        ASSERT_TRUE(position_list_decoder->LocateRecord(&state, temp_tf));
        ASSERT_EQ((i32)0, state.GetRecordOffset());
        ASSERT_EQ((i32)...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `ASSERT_FALSE`

```
            } else {
                ASSERT_FALSE(position_list_decoder->LocateRecord(&state, temp_tf));
                ASSERT_EQ(record_offset, stat...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `ASSERT_TRUE`

```
        InMemPositionListDecoder *position_list_decoder(position_list_encoder.GetInMemPositionListDecoder());
        ASSERT_TRUE(position_list_decode...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `AddPosition`

```
        for (size_t i = 0; i < (size_t)tf; ++i) {
            position_list_encoder.AddPosition(pos_list[i]);
        }
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)


## B

### `BaseTest`

```

class InMemPositionListDecoderTest : public BaseTest {
public:
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `bool`

```
protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, tf_t tf, pos_t *pos_list, bool need_flush) {
        PostingFormatOption option(...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `buffer`

```

        pos_t pos_buffer[MAX_POS_PER_RECORD];

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)


## C

### `check`

```
                record_offset = state.GetRecordOffset();
                // check decode buffer
                u32 decode_count = position_list_decod...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `class`

```

class InMemPositionListDecoderTest : public BaseTest {
public:
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `compress`

```

        // compress mode is useless in decoder
        infinity::InDocPositionState state(option.GetPosListFormatOption());
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `const`

```
protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, tf_t tf, pos_t *pos_list, bool need_flush) {
        PostingFormatOption option(...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `constexpr`

```
TEST_F(InMemPositionListDecoderTest, test1) {
    constexpr optionflag_t NO_PAYLOAD = of_position_list | of_term_frequency;
    PostingFormatOption op...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `current`

```

    // current ttf over totalTF
    ASSERT_FALSE(decoder.SkipTo(101, &state));
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)


## D

### `DecodeRecord`

```
        for (size_t i = 0; i < tf / MAX_POS_PER_RECORD; ++i) {
            u32 decode_count = position_list_decoder->DecodeRecord(pos_buffer, MAX_POS_...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `decode`

```

module infinity_core:ut.inmem_position_list_decoder;

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `decode_count`

```
        for (size_t i = 0; i < tf / MAX_POS_PER_RECORD; ++i) {
            u32 decode_count = position_list_decoder->DecodeRecord(pos_buffer, MAX_POS_...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `decoder`

```

module infinity_core:ut.inmem_position_list_decoder;

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `delete`

```
        }
        delete position_list_decoder;
    }
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `doc_list_format_option`

```
import :inmem_position_list_decoder;
import :doc_list_format_option;
import :posting_list_format;
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)


## E

### `EndDocument`

```
        }
        position_list_encoder.EndDocument();
        if (need_flush) {
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `else`

```
                }
            } else {
                ASSERT_FALSE(position_list_decoder->LocateRecord(&state, temp_tf));
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)


## F

### `Flush`

```
        if (need_flush) {
            position_list_encoder.Flush();
        }
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `false`

```

        TestDecodeWithOptionFlag(flag, tf, pos_list, false);
        TestDecodeWithOptionFlag(flag, tf, pos_list, true);
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `flag`

```
protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, tf_t tf, pos_t *pos_list, bool need_flush) {
        PostingFormatOption option(...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `for`

```
import :inmem_position_list_decoder;
import :doc_list_format_option;
import :posting_list_format;
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)


## G

### `GetInMemPositionListDecoder`

```

        InMemPositionListDecoder *position_list_decoder(position_list_encoder.GetInMemPositionListDecoder());
        ASSERT_TRUE(position_list_decod...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `GetOffsetInRecord`

```
        ASSERT_EQ((i32)0, state.GetRecordOffset());
        ASSERT_EQ((i32)0, state.GetOffsetInRecord());

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `GetPosListFormatOption`

```
        // compress mode is useless in decoder
        infinity::InDocPositionState state(option.GetPosListFormatOption());
        ASSERT_TRUE(positi...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `GetRecordOffset`

```
        ASSERT_TRUE(position_list_decoder->LocateRecord(&state, temp_tf));
        ASSERT_EQ((i32)0, state.GetRecordOffset());
        ASSERT_EQ((i32)...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)


## I

### `InDocPositionState`

```
        // compress mode is useless in decoder
        infinity::InDocPositionState state(option.GetPosListFormatOption());
        ASSERT_TRUE(positi...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `InMemPositionListDecoder`

```

class InMemPositionListDecoderTest : public BaseTest {
public:
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `InMemPositionListDecoderTest`

```

class InMemPositionListDecoderTest : public BaseTest {
public:
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `Init`

```
    InMemPositionListDecoder decoder(option);
    decoder.Init(100, NULL, 0, pos_list_buffer);

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `InnerTestDecode`

```

    void InnerTestDecode(const optionflag_t flag, tf_t tf) {
        pos_t *pos_list = new pos_t[tf];
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `InnerTestSkipAndLocateAndDecode`

```

    void InnerTestSkipAndLocateAndDecode(optionflag_t flag, ttf_t ttf, bool need_flush) {
        PostingFormatOption option(flag);
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `i32`

```
        ASSERT_TRUE(position_list_decoder->LocateRecord(&state, temp_tf));
        ASSERT_EQ((i32)0, state.GetRecordOffset());
        ASSERT_EQ((i32)...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `in_doc_pos_state`

```
import :position_list_encoder;
import :in_doc_pos_state;
import :position_list_format_option;
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `index_defines`

```

import :index_defines;
import :posting_byte_slice;
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.inmem_position_list_decoder;

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.inmem_position_list_decoder;

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `inmem_position_list_decoder`

```

module infinity_core:ut.inmem_position_list_decoder;

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)


## L

### `LocateRecord`

```
        u32 temp_tf = 0;
        ASSERT_TRUE(position_list_decoder->LocateRecord(&state, temp_tf));
        ASSERT_EQ((i32)0, state.GetRecordOffset())...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `last_pos`

```
        size_t pos_idx = 0;
        pos_t last_pos = 0;
        for (size_t i = 0; i < tf / MAX_POS_PER_RECORD; ++i) {
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)


## M

### `MAX_POS_PER_RECORD`

```

        pos_t pos_buffer[MAX_POS_PER_RECORD];

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `MAX_UNCOMPRESSED_POS_LIST_SIZE`

```
    InnerTestDecode(flag, 1);
    InnerTestDecode(flag, MAX_UNCOMPRESSED_POS_LIST_SIZE + 1);
    InnerTestDecode(flag, MAX_POS_PER_RECORD);
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `MAX_UNCOMPRESSED_SKIP_LIST_SIZE`

```
    InnerTestDecode(flag, MAX_POS_PER_RECORD * 5 + 1);
    InnerTestDecode(flag, MAX_POS_PER_RECORD * MAX_UNCOMPRESSED_SKIP_LIST_SIZE + 1);
    InnerT...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `min`

```
                u32 decode_count = position_list_decoder->DecodeRecord(pos_buffer, MAX_POS_PER_RECORD);
                u32 expectDecodeCount = std::m...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `mode`

```

        // compress mode is useless in decoder
        infinity::InDocPositionState state(option.GetPosListFormatOption());
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)


## N

### `NO_PAYLOAD`

```
TEST_F(InMemPositionListDecoderTest, test1) {
    constexpr optionflag_t NO_PAYLOAD = of_position_list | of_term_frequency;
    PostingFormatOption op...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `NULL`

```
    InMemPositionListDecoder decoder(option);
    decoder.Init(100, NULL, 0, pos_list_buffer);

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `need_flush`

```
protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, tf_t tf, pos_t *pos_list, bool need_flush) {
        PostingFormatOption option(...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `new`

```
    void InnerTestDecode(const optionflag_t flag, tf_t tf) {
        pos_t *pos_list = new pos_t[tf];

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)


## O

### `of_position_list`

```
TEST_F(InMemPositionListDecoderTest, test1) {
    constexpr optionflag_t NO_PAYLOAD = of_position_list | of_term_frequency;
    PostingFormatOption op...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `of_term_frequency`

```
TEST_F(InMemPositionListDecoderTest, test1) {
    constexpr optionflag_t NO_PAYLOAD = of_position_list | of_term_frequency;
    PostingFormatOption op...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `option`

```
import :inmem_position_list_decoder;
import :doc_list_format_option;
import :posting_list_format;
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `optionflag_t`

```
protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, tf_t tf, pos_t *pos_list, bool need_flush) {
        PostingFormatOption option(...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `over`

```

    // current ttf over totalTF
    ASSERT_FALSE(decoder.SkipTo(101, &state));
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)


## P

### `PositionListEncoder`

```

        PositionListEncoder position_list_encoder(option);
        for (size_t i = 0; i < (size_t)tf; ++i) {
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `PostingByteSlice`

```

    PostingByteSlice *pos_list_buffer = new PostingByteSlice();
    InMemPositionListDecoder decoder(option);
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `PostingFormatOption`

```
    void TestDecodeWithOptionFlag(const optionflag_t flag, tf_t tf, pos_t *pos_list, bool need_flush) {
        PostingFormatOption option(flag);

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `pos_buffer`

```

        pos_t pos_buffer[MAX_POS_PER_RECORD];

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `pos_idx`

```

        size_t pos_idx = 0;
        pos_t last_pos = 0;
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `pos_list`

```
protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, tf_t tf, pos_t *pos_list, bool need_flush) {
        PostingFormatOption option(...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `pos_list_buffer`

```

    PostingByteSlice *pos_list_buffer = new PostingByteSlice();
    InMemPositionListDecoder decoder(option);
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `pos_t`

```
protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, tf_t tf, pos_t *pos_list, bool need_flush) {
        PostingFormatOption option(...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `position_list_decoder`

```

module infinity_core:ut.inmem_position_list_decoder;

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `position_list_encoder`

```
import :skiplist_reader;
import :position_list_encoder;
import :in_doc_pos_state;
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `position_list_format_option`

```
import :in_doc_pos_state;
import :position_list_format_option;

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `posting_byte_slice`

```
import :index_defines;
import :posting_byte_slice;
import :inmem_position_list_decoder;
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `posting_list_format`

```
import :doc_list_format_option;
import :posting_list_format;
import :skiplist_reader;
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `protected`

```

protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, tf_t tf, pos_t *pos_list, bool need_flush) {
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `public`

```

class InMemPositionListDecoderTest : public BaseTest {
public:
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)


## R

### `record_offset`

```

        i32 record_offset = 0;
        u32 temp_tf = 0;
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)


## S

### `SKIP_LIST_BUFFER_SIZE`

```
    InnerTestDecode(flag, MAX_POS_PER_RECORD * MAX_UNCOMPRESSED_SKIP_LIST_SIZE + 1);
    InnerTestDecode(flag, MAX_POS_PER_RECORD * SKIP_LIST_BUFFER_S...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `SkipTo`

```
        infinity::InDocPositionState state(option.GetPosListFormatOption());
        ASSERT_TRUE(position_list_decoder->SkipTo(0, &state));

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `size_t`

```
        PositionListEncoder position_list_encoder(option);
        for (size_t i = 0; i < (size_t)tf; ++i) {
            position_list_encoder.AddPosi...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `skiplist_reader`

```
import :posting_list_format;
import :skiplist_reader;
import :position_list_encoder;
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `state`

```
import :position_list_encoder;
import :in_doc_pos_state;
import :position_list_format_option;
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `std`

```
                u32 decode_count = position_list_decoder->DecodeRecord(pos_buffer, MAX_POS_PER_RECORD);
                u32 expectDecodeCount = std::m...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `sum`

```
        PositionListEncoder position_list_encoder(option);
        pos_t sum = 0;
        for (size_t i = 0; i < (size_t)ttf; ++i) {
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(InMemPositionListDecoderTest, test1) {
    constexpr optionflag_t NO_PAYLOAD = of_position_list | of_term_frequency;
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `TestDecodeWithOptionFlag`

```
protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, tf_t tf, pos_t *pos_list, bool need_flush) {
        PostingFormatOption option(...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `temp_tf`

```

        u32 temp_tf = 0;
        ASSERT_TRUE(position_list_decoder->LocateRecord(&state, temp_tf));
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `test1`

```

TEST_F(InMemPositionListDecoderTest, test1) {
    constexpr optionflag_t NO_PAYLOAD = of_position_list | of_term_frequency;
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `test2`

```

TEST_F(InMemPositionListDecoderTest, test2) {
    const optionflag_t flag = of_position_list;
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `test3`

```

TEST_F(InMemPositionListDecoderTest, test3) {
    const optionflag_t flag = of_position_list;
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `test4`

```

TEST_F(InMemPositionListDecoderTest, test4) {
    PostingFormatOption option(of_position_list);
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `test5`

```

TEST_F(InMemPositionListDecoderTest, test5) {
    const optionflag_t flag = of_position_list;
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `tf_t`

```
protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, tf_t tf, pos_t *pos_list, bool need_flush) {
        PostingFormatOption option(...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `true`

```
        TestDecodeWithOptionFlag(flag, tf, pos_list, false);
        TestDecodeWithOptionFlag(flag, tf, pos_list, true);

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `ttf`

```

    void InnerTestSkipAndLocateAndDecode(optionflag_t flag, ttf_t ttf, bool need_flush) {
        PostingFormatOption option(flag);
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `ttf_t`

```

    void InnerTestSkipAndLocateAndDecode(optionflag_t flag, ttf_t ttf, bool need_flush) {
        PostingFormatOption option(flag);
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)


## U

### `u32`

```

        u32 temp_tf = 0;
        ASSERT_TRUE(position_list_decoder->LocateRecord(&state, temp_tf));
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `useless`

```

        // compress mode is useless in decoder
        infinity::InDocPositionState state(option.GetPosListFormatOption());
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)


## V

### `void`

```
protected:
    void TestDecodeWithOptionFlag(const optionflag_t flag, tf_t tf, pos_t *pos_list, bool need_flush) {
        PostingFormatOption option(...
```

[↑ Back to docs](inmem_position_list_decoder_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
