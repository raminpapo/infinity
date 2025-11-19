# Keywords Index: position_list_encoder_ut.cpp

**Source:** `src/unit_test/storage/invertedindex/format/position_list_encoder_ut.cpp`
**Total Keywords:** 67

---


## A

### `ASSERT_EQ`

```
    ASSERT_TRUE(reader.Decode(pos_buffer, MAX_POS_PER_RECORD, decode_count));
    ASSERT_EQ(MAX_POS_PER_RECORD, decode_count);
    for (u32 i = 0; i <...
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `ASSERT_TRUE`

```
    size_t decode_count = 0;
    ASSERT_TRUE(reader.Decode(pos_buffer, MAX_POS_PER_RECORD, decode_count));
    ASSERT_EQ(MAX_POS_PER_RECORD, decode_co...
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `AddPosition`

```
    for (u32 i = 0; i <= MAX_DOC_PER_RECORD + 1; i++) {
        position_encoder.AddPosition(i);
    }
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)


## B

### `BaseTest`

```

class PositionListEncoderTest : public BaseTest {
public:
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :index_defines;
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)


## C

### `class`

```

class PositionListEncoderTest : public BaseTest {
public:
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)


## D

### `Decode`

```
    size_t decode_count = 0;
    ASSERT_TRUE(reader.Decode(pos_buffer, MAX_POS_PER_RECORD, decode_count));
    ASSERT_EQ(MAX_POS_PER_RECORD, decode_co...
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `DeleteFile`

```

    VirtualStore::DeleteFile(file_);
}
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `Dump`

```
    std::shared_ptr<FileWriter> file_writer = std::make_shared<FileWriter>(file_, 128);
    position_encoder.Dump(file_writer);
    file_writer->Sync(...
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `decode_count`

```
    pos_t pos_buffer[MAX_POS_PER_RECORD];
    size_t decode_count = 0;
    ASSERT_TRUE(reader.Decode(pos_buffer, MAX_POS_PER_RECORD, decode_count));
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)


## E

### `EndDocument`

```
    }
    position_encoder.EndDocument();
    std::shared_ptr<FileWriter> file_writer = std::make_shared<FileWriter>(file_, 128);
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)


## F

### `FileWriter`

```
    position_encoder.EndDocument();
    std::shared_ptr<FileWriter> file_writer = std::make_shared<FileWriter>(file_, 128);
    position_encoder.Dump(...
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `file_`

```
import :posting_byte_slice_reader;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `file_reader`

```
import :file_writer;
import :file_reader;
import :virtual_store;
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `file_writer`

```
import :posting_byte_slice_reader;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `for`

```
import :posting_byte_slice;
import :posting_list_format;
import :position_list_encoder;
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `format_option`

```
    optionflag_t option_flag = of_position_list | of_term_frequency;
    PostingFormatOption format_option(option_flag);
    PositionListEncoder posit...
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)


## G

### `GetBufferedByteSlice`

```
    PostingByteSliceReader reader;
    reader.Open(position_encoder.GetBufferedByteSlice());

```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `GetFullTmpDir`

```

    void SetUp() override { file_ = std::string(GetFullTmpDir()) + "/position"; }

```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)


## I

### `import`

```

import :ut.base_test;
import :index_defines;
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `index_defines`

```
import :ut.base_test;
import :index_defines;
import :posting_byte_slice;
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.position_list_encoder;

```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.position_list_encoder;

```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)


## M

### `MAX_DOC_PER_RECORD`

```

    for (u32 i = 0; i <= MAX_DOC_PER_RECORD + 1; i++) {
        position_encoder.AddPosition(i);
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `MAX_POS_PER_RECORD`

```

    pos_t pos_buffer[MAX_POS_PER_RECORD];
    size_t decode_count = 0;
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `make_shared`

```
    position_encoder.EndDocument();
    std::shared_ptr<FileWriter> file_writer = std::make_shared<FileWriter>(file_, 128);
    position_encoder.Dump(...
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)


## O

### `Open`

```
    PostingByteSliceReader reader;
    reader.Open(position_encoder.GetBufferedByteSlice());

```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `of_position_list`

```
TEST_F(PositionListEncoderTest, test1) {
    optionflag_t option_flag = of_position_list | of_term_frequency;
    PostingFormatOption format_option(op...
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `of_term_frequency`

```
TEST_F(PositionListEncoderTest, test1) {
    optionflag_t option_flag = of_position_list | of_term_frequency;
    PostingFormatOption format_option(op...
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `option_flag`

```
TEST_F(PositionListEncoderTest, test1) {
    optionflag_t option_flag = of_position_list | of_term_frequency;
    PostingFormatOption format_option(op...
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `optionflag_t`

```
TEST_F(PositionListEncoderTest, test1) {
    optionflag_t option_flag = of_position_list | of_term_frequency;
    PostingFormatOption format_option(op...
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `override`

```

    void SetUp() override { file_ = std::string(GetFullTmpDir()) + "/position"; }

```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)


## P

### `PositionListEncoder`

```

class PositionListEncoderTest : public BaseTest {
public:
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `PositionListEncoderTest`

```

class PositionListEncoderTest : public BaseTest {
public:
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `PostingByteSliceReader`

```
    position_encoder.EndDocument();
    PostingByteSliceReader reader;
    reader.Open(position_encoder.GetBufferedByteSlice());
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `PostingFormatOption`

```
    optionflag_t option_flag = of_position_list | of_term_frequency;
    PostingFormatOption format_option(option_flag);
    PositionListEncoder posit...
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `pos_buffer`

```

    pos_t pos_buffer[MAX_POS_PER_RECORD];
    size_t decode_count = 0;
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `pos_t`

```

    pos_t pos_buffer[MAX_POS_PER_RECORD];
    size_t decode_count = 0;
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `position`

```

module infinity_core:ut.position_list_encoder;

```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `position_encoder`

```
    PostingFormatOption format_option(option_flag);
    PositionListEncoder position_encoder(format_option);

```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `position_list_encoder`

```

module infinity_core:ut.position_list_encoder;

```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `posting_byte_slice`

```
import :index_defines;
import :posting_byte_slice;
import :posting_list_format;
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `posting_byte_slice_reader`

```
import :skiplist_writer;
import :posting_byte_slice_reader;
import :file_writer;
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `posting_list_format`

```
import :posting_byte_slice;
import :posting_list_format;
import :position_list_encoder;
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `protected`

```

protected:
    std::string file_;
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `public`

```

class PositionListEncoderTest : public BaseTest {
public:
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)


## R

### `reader`

```
import :skiplist_writer;
import :posting_byte_slice_reader;
import :file_writer;
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)


## S

### `SetUp`

```

    void SetUp() override { file_ = std::string(GetFullTmpDir()) + "/position"; }

```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `Sync`

```
    position_encoder.Dump(file_writer);
    file_writer->Sync();

```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `shared_ptr`

```
    position_encoder.EndDocument();
    std::shared_ptr<FileWriter> file_writer = std::make_shared<FileWriter>(file_, 128);
    position_encoder.Dump(...
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `size_t`

```
    pos_t pos_buffer[MAX_POS_PER_RECORD];
    size_t decode_count = 0;
    ASSERT_TRUE(reader.Decode(pos_buffer, MAX_POS_PER_RECORD, decode_count));
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `skiplist_writer`

```
import :position_list_encoder;
import :skiplist_writer;
import :posting_byte_slice_reader;
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `std`

```

    void SetUp() override { file_ = std::string(GetFullTmpDir()) + "/position"; }

```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `string`

```

    void SetUp() override { file_ = std::string(GetFullTmpDir()) + "/position"; }

```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(PositionListEncoderTest, test1) {
    optionflag_t option_flag = of_position_list | of_term_frequency;
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `test1`

```

TEST_F(PositionListEncoderTest, test1) {
    optionflag_t option_flag = of_position_list | of_term_frequency;
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `test2`

```

TEST_F(PositionListEncoderTest, test2) {
    optionflag_t option_flag = of_position_list | of_term_frequency;
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)


## U

### `u32`

```

    for (u32 i = 0; i <= MAX_DOC_PER_RECORD + 1; i++) {
        position_encoder.AddPosition(i);
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)


## V

### `VirtualStore`

```

    VirtualStore::DeleteFile(file_);
}
```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `virtual_store`

```
import :file_reader;
import :virtual_store;

```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)

### `void`

```

    void SetUp() override { file_ = std::string(GetFullTmpDir()) + "/position"; }

```

[↑ Back to docs](position_list_encoder_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
