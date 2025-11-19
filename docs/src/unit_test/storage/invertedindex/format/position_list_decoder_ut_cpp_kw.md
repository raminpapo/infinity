# Keywords Index: position_list_decoder_ut.cpp

**Source:** `src/unit_test/storage/invertedindex/format/position_list_decoder_ut.cpp`
**Total Keywords:** 68

---


## A

### `ASSERT_EQ`

```
    auto pos_count2 = position_decoder->DecodeRecord(pos_buffer + MAX_POS_PER_RECORD, 2);
    ASSERT_EQ(pos_count1, MAX_POS_PER_RECORD);
    ASSERT_EQ...
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `AddPosition`

```
    for (u32 i = 0; i < MAX_DOC_PER_RECORD + 2; i++) {
        position_encoder.AddPosition(i);
    }
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `auto`

```

    auto pos_count1 = position_decoder->DecodeRecord(pos_buffer, MAX_DOC_PER_RECORD);
    auto pos_count2 = position_decoder->DecodeRecord(pos_buffer...
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)


## B

### `BUFFER_SIZE_`

```
protected:
    static constexpr size_t BUFFER_SIZE_ = 10240;
};
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `BaseTest`

```

class PositionListDecoderTest : public BaseTest {
public:
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `byte_slice_reader`

```
import :posting_list_format;
import :posting_byte_slice_reader;
import :in_doc_pos_state;
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)


## C

### `cannot`

```

    // It seems that PositionListDecoder cannot be used directly for PositionListEncoder, so its subclass InMemPositionListDecoder is used for testin...
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `class`

```

class PositionListDecoderTest : public BaseTest {
public:
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `constexpr`

```
protected:
    static constexpr size_t BUFFER_SIZE_ = 10240;
};
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)


## D

### `DecodeRecord`

```

    auto pos_count1 = position_decoder->DecodeRecord(pos_buffer, MAX_DOC_PER_RECORD);
    auto pos_count2 = position_decoder->DecodeRecord(pos_buffer...
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `delete`

```
    }
    delete position_decoder;
}
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `directly`

```

    // It seems that PositionListDecoder cannot be used directly for PositionListEncoder, so its subclass InMemPositionListDecoder is used for testin...
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)


## E

### `EndDocument`

```
    }
    position_encoder.EndDocument();

```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `expected_delta`

```
    for (size_t i = 0; i < MAX_DOC_PER_RECORD + 2; ++i) {
        pos_t expected_delta = (i > 0);
        ASSERT_EQ(pos_buffer[i], expected_delta);
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)


## F

### `file_reader`

```

import :file_reader;
import :file_writer;
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `file_writer`

```
import :file_reader;
import :file_writer;
import :index_defines;
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `for`

```
import :position_list_decoder;
import :posting_list_format;
import :posting_byte_slice_reader;
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `format_option`

```
    optionflag_t option_flag = of_position_list | of_term_frequency;
    PostingFormatOption format_option(option_flag);
    PositionListEncoder posit...
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)


## G

### `GetInMemPositionListDecoder`

```
    // here.
    PositionListDecoder *position_decoder = position_encoder.GetInMemPositionListDecoder();

```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)


## H

### `here`

```
    // It seems that PositionListDecoder cannot be used directly for PositionListEncoder, so its subclass InMemPositionListDecoder is used for testing...
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)


## I

### `InMemPositionListDecoder`

```

    // It seems that PositionListDecoder cannot be used directly for PositionListEncoder, so its subclass InMemPositionListDecoder is used for testin...
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `in_doc_pos_state`

```
import :posting_byte_slice_reader;
import :in_doc_pos_state;
import :posting_byte_slice;
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `index_defines`

```
import :file_writer;
import :index_defines;
import :position_list_encoder;
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.position_list_decoder;

```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.position_list_decoder;

```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `its`

```

    // It seems that PositionListDecoder cannot be used directly for PositionListEncoder, so its subclass InMemPositionListDecoder is used for testin...
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)


## M

### `MAX_DOC_PER_RECORD`

```

    for (u32 i = 0; i < MAX_DOC_PER_RECORD + 2; i++) {
        position_encoder.AddPosition(i);
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `MAX_POS_PER_RECORD`

```
    auto pos_count1 = position_decoder->DecodeRecord(pos_buffer, MAX_DOC_PER_RECORD);
    auto pos_count2 = position_decoder->DecodeRecord(pos_buffer ...
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)


## O

### `of_position_list`

```
TEST_F(PositionListDecoderTest, test1) {
    optionflag_t option_flag = of_position_list | of_term_frequency;
    PostingFormatOption format_option(op...
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `of_term_frequency`

```
TEST_F(PositionListDecoderTest, test1) {
    optionflag_t option_flag = of_position_list | of_term_frequency;
    PostingFormatOption format_option(op...
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `option_flag`

```
TEST_F(PositionListDecoderTest, test1) {
    optionflag_t option_flag = of_position_list | of_term_frequency;
    PostingFormatOption format_option(op...
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `optionflag_t`

```
TEST_F(PositionListDecoderTest, test1) {
    optionflag_t option_flag = of_position_list | of_term_frequency;
    PostingFormatOption format_option(op...
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)


## P

### `PositionListDecoder`

```

class PositionListDecoderTest : public BaseTest {
public:
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `PositionListDecoderTest`

```

class PositionListDecoderTest : public BaseTest {
public:
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `PositionListEncoder`

```
    PostingFormatOption format_option(option_flag);
    PositionListEncoder position_encoder(format_option);

```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `PostingFormatOption`

```
    optionflag_t option_flag = of_position_list | of_term_frequency;
    PostingFormatOption format_option(option_flag);
    PositionListEncoder posit...
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `pos_buffer`

```

    pos_t pos_buffer[BUFFER_SIZE_];

```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `pos_count1`

```

    auto pos_count1 = position_decoder->DecodeRecord(pos_buffer, MAX_DOC_PER_RECORD);
    auto pos_count2 = position_decoder->DecodeRecord(pos_buffer...
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `pos_count2`

```
    auto pos_count1 = position_decoder->DecodeRecord(pos_buffer, MAX_DOC_PER_RECORD);
    auto pos_count2 = position_decoder->DecodeRecord(pos_buffer ...
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `pos_t`

```

    pos_t pos_buffer[BUFFER_SIZE_];

```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `position_decoder`

```
    // here.
    PositionListDecoder *position_decoder = position_encoder.GetInMemPositionListDecoder();

```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `position_encoder`

```
    PostingFormatOption format_option(option_flag);
    PositionListEncoder position_encoder(format_option);

```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `position_list_decoder`

```

module infinity_core:ut.position_list_decoder;

```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `position_list_encoder`

```
import :index_defines;
import :position_list_encoder;
import :position_list_decoder;
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `posting_byte_slice`

```
import :posting_list_format;
import :posting_byte_slice_reader;
import :in_doc_pos_state;
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `posting_byte_slice_reader`

```
import :posting_list_format;
import :posting_byte_slice_reader;
import :in_doc_pos_state;
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `posting_list_format`

```
import :position_list_decoder;
import :posting_list_format;
import :posting_byte_slice_reader;
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `protected`

```

protected:
    static constexpr size_t BUFFER_SIZE_ = 10240;
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `public`

```

class PositionListDecoderTest : public BaseTest {
public:
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)


## S

### `seems`

```

    // It seems that PositionListDecoder cannot be used directly for PositionListEncoder, so its subclass InMemPositionListDecoder is used for testin...
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `size_t`

```
protected:
    static constexpr size_t BUFFER_SIZE_ = 10240;
};
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `static`

```
protected:
    static constexpr size_t BUFFER_SIZE_ = 10240;
};
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `static_cast`

```
    ASSERT_EQ(pos_count1, MAX_POS_PER_RECORD);
    ASSERT_EQ(pos_count2, static_cast<u32>(2));
    ASSERT_EQ(pos_count1 + pos_count2, MAX_POS_PER_RECO...
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `subclass`

```

    // It seems that PositionListDecoder cannot be used directly for PositionListEncoder, so its subclass InMemPositionListDecoder is used for testin...
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(PositionListDecoderTest, test1) {
    optionflag_t option_flag = of_position_list | of_term_frequency;
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `test1`

```

TEST_F(PositionListDecoderTest, test1) {
    optionflag_t option_flag = of_position_list | of_term_frequency;
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `testing`

```

    // It seems that PositionListDecoder cannot be used directly for PositionListEncoder, so its subclass InMemPositionListDecoder is used for testin...
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `that`

```

    // It seems that PositionListDecoder cannot be used directly for PositionListEncoder, so its subclass InMemPositionListDecoder is used for testin...
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)


## U

### `u32`

```

    for (u32 i = 0; i < MAX_DOC_PER_RECORD + 2; i++) {
        position_encoder.AddPosition(i);
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `used`

```

    // It seems that PositionListDecoder cannot be used directly for PositionListEncoder, so its subclass InMemPositionListDecoder is used for testin...
```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](position_list_decoder_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
