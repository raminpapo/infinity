# Keywords Index: byte_slice_write_read_ut.cpp

**Source:** `src/unit_test/storage/io/byte_slice_write_read_ut.cpp`
**Total Keywords:** 106

---


## A

### `ASSERT_EQ`

```
    void CheckList(const ByteSliceList *list, u32 num_elem, T value = 0) {
        ASSERT_EQ(num_elem * sizeof(T), list->GetTotalSize());
        u8 *...
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `ASSERT_TRUE`

```
            n += slice->size_;
            ASSERT_TRUE(n <= list->GetTotalSize());
            slice = slice->next_;
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `auto`

```
        }
        auto buffer_1 = GetData(list_1);
        auto buffer_2 = GetData(list_2);
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)


## B

### `BaseTest`

```

class ByteSliceReaderWriterTest : public BaseTest {
public:
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `ByteSlice`

```

class ByteSliceReaderWriterTest : public BaseTest {
public:
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `ByteSliceList`

```
    template <typename T>
    void CheckList(const ByteSliceList *list, u32 num_elem, T value = 0) {
        ASSERT_EQ(num_elem * sizeof(T), list->Get...
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `ByteSliceReader`

```

class ByteSliceReaderWriterTest : public BaseTest {
public:
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `ByteSliceReaderWriterTest`

```

class ByteSliceReaderWriterTest : public BaseTest {
public:
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `ByteSliceWriter`

```
    using namespace infinity;
    ByteSliceWriter writer;
    u32 size = 0;
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import third_party;
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `bool`

```

    bool CheckListEq(const ByteSliceList *list_1, const ByteSliceList *list_2) {
        if (list_1->GetTotalSize() != list_2->GetTotalSize()) {
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `buffer`

```
        ASSERT_EQ(num_elem * sizeof(T), list->GetTotalSize());
        u8 *buffer = new u8[list->GetTotalSize()];
        size_t n = 0;
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `buffer_1`

```
        }
        auto buffer_1 = GetData(list_1);
        auto buffer_2 = GetData(list_2);
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `buffer_2`

```
        auto buffer_1 = GetData(list_1);
        auto buffer_2 = GetData(list_2);

```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `byte_slice`

```

module infinity_core:ut.byte_slice_write_read;

```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `byte_slice_reader`

```
import :byte_slice;
import :byte_slice_reader;
import :byte_slice_writer;
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `byte_slice_write_read`

```

module infinity_core:ut.byte_slice_write_read;

```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `byte_slice_writer`

```
import :byte_slice_reader;
import :byte_slice_writer;

```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `byte_value`

```

    u8 byte_value = 12;
    writer.WriteByte(byte_value);
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)


## C

### `CheckList`

```
    template <typename T>
    void CheckList(const ByteSliceList *list, u32 num_elem, T value = 0) {
        ASSERT_EQ(num_elem * sizeof(T), list->Get...
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `CheckListEq`

```

    bool CheckListEq(const ByteSliceList *list_1, const ByteSliceList *list_2) {
        if (list_1->GetTotalSize() != list_2->GetTotalSize()) {
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `c_str`

```
    std::string str(16000, 'x');
    writer.Write(str.c_str(), str.size());
    ASSERT_EQ(str.size(), writer.GetSize());
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `char`

```
    ASSERT_EQ(str.size(), writer.GetSize());
    CheckList<char>(writer.GetByteSliceList(), 16000, 'x');
}
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `class`

```

class ByteSliceReaderWriterTest : public BaseTest {
public:
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `consistency`

```

    // Verify data consistency
    ASSERT_EQ(reader.ReadByte(), 255);
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `const`

```
    template <typename T>
    void CheckList(const ByteSliceList *list, u32 num_elem, T value = 0) {
        ASSERT_EQ(num_elem * sizeof(T), list->Get...
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `cout`

```
            n += slice->size_;
            // std::cout << "n: " << n << ", list->GetTotalSize(): " << list->GetTotalSize() << std::endl;
            ...
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)


## D

### `data`

```
        while (slice) {
            memcpy(buffer + n, slice->data_, slice->size_);
            n += slice->size_;
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `data_`

```
        while (slice) {
            memcpy(buffer + n, slice->data_, slice->size_);
            n += slice->size_;
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `delete`

```
        ASSERT_EQ(i, num_elem);
        delete[] buffer;
    }
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)


## E

### `else`

```
                ASSERT_EQ((T)i, *(T *)(buffer + n));
            } else {
                ASSERT_EQ((T)value, *(T *)(buffer + n));
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `endl`

```
            n += slice->size_;
            // std::cout << "n: " << n << ", list->GetTotalSize(): " << list->GetTotalSize() << std::endl;
            ...
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)


## F

### `false`

```
        if (list_1->GetTotalSize() != list_2->GetTotalSize()) {
            return false;
        }
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `file_reader`

```
import :file_writer;
import :file_reader;
import :byte_slice;
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `file_writer`

```
import third_party;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `for`

```
        u32 i;
        for (i = 0; i < num_elem; i++) {
            if (value == (T)0) {
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)


## G

### `GetByteSliceList`

```
    ASSERT_EQ(i * sizeof(i16), writer.GetSize());
    CheckList<i16>(writer.GetByteSliceList(), i);
}
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `GetData`

```

    u8 *GetData(const ByteSliceList *list) {
        u8 *buffer = new u8[list->GetTotalSize()];
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `GetHead`

```
        size_t n = 0;
        ByteSlice *slice = list->GetHead();
        while (slice) {
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `GetSize`

```
    size += sizeof(byte_value);
    ASSERT_EQ(size, writer.GetSize());

```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `GetTotalSize`

```
    void CheckList(const ByteSliceList *list, u32 num_elem, T value = 0) {
        ASSERT_EQ(num_elem * sizeof(T), list->GetTotalSize());
        u8 *...
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)


## I

### `i16`

```

    i16 i16_value = 120;
    writer.WriteInt16(i16_value);
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `i16_value`

```

    i16 i16_value = 120;
    writer.WriteInt16(i16_value);
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `i32`

```

    i32 i32_value = 12;
    writer.WriteInt32(i32_value);
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `i32_value`

```

    i32 i32_value = 12;
    writer.WriteInt32(i32_value);
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `i64`

```
    ByteSliceWriter writer;
    i64 i = 0;
    for (i = 0; i < 10000; i++) {
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import third_party;
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.byte_slice_write_read;

```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.byte_slice_write_read;

```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)


## L

### `list`

```
    template <typename T>
    void CheckList(const ByteSliceList *list, u32 num_elem, T value = 0) {
        ASSERT_EQ(num_elem * sizeof(T), list->Get...
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `list_1`

```

    bool CheckListEq(const ByteSliceList *list_1, const ByteSliceList *list_2) {
        if (list_1->GetTotalSize() != list_2->GetTotalSize()) {
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `list_2`

```

    bool CheckListEq(const ByteSliceList *list_1, const ByteSliceList *list_2) {
        if (list_1->GetTotalSize() != list_2->GetTotalSize()) {
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)


## M

### `memcmp`

```

        bool eq = memcmp(buffer_1, buffer_2, list_1->GetTotalSize()) == 0;

```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `memcpy`

```
        while (slice) {
            memcpy(buffer + n, slice->data_, slice->size_);
            n += slice->size_;
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `new`

```
        ASSERT_EQ(num_elem * sizeof(T), list->GetTotalSize());
        u8 *buffer = new u8[list->GetTotalSize()];
        size_t n = 0;
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `next_`

```
            ASSERT_TRUE(n <= list->GetTotalSize());
            slice = slice->next_;
        }
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `num_elem`

```
    template <typename T>
    void CheckList(const ByteSliceList *list, u32 num_elem, T value = 0) {
        ASSERT_EQ(num_elem * sizeof(T), list->Get...
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)


## P

### `public`

```

class ByteSliceReaderWriterTest : public BaseTest {
public:
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)


## R

### `ReadByte`

```
    // Verify data consistency
    ASSERT_EQ(reader.ReadByte(), 255);
    ASSERT_EQ(reader.ReadInt16(), -12345);
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `ReadInt16`

```
    ASSERT_EQ(reader.ReadByte(), 255);
    ASSERT_EQ(reader.ReadInt16(), -12345);
    ASSERT_EQ(reader.ReadInt32(), 123456789);
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `ReadInt32`

```
    ASSERT_EQ(reader.ReadInt16(), -12345);
    ASSERT_EQ(reader.ReadInt32(), 123456789);
    ASSERT_EQ(reader.ReadUInt32(), 987654321);
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `ReadUInt32`

```
    ASSERT_EQ(reader.ReadInt32(), 123456789);
    ASSERT_EQ(reader.ReadUInt32(), 987654321);
}
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `ReadVInt32`

```
    for (i = 0; i < 10000; i++) {
        i32 value = reader.ReadVInt32();
        ASSERT_EQ(value, i);
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `ReadVUInt64`

```
    for (i = 0; i < 10000; i++) {
        i64 value = reader.ReadVUInt64();
        ASSERT_EQ(value, i);
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `reader`

```
import :file_writer;
import :file_reader;
import :byte_slice;
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `return`

```
        }
        return buffer;
    }
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)


## S

### `size`

```
    void CheckList(const ByteSliceList *list, u32 num_elem, T value = 0) {
        ASSERT_EQ(num_elem * sizeof(T), list->GetTotalSize());
        u8 *...
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `size_`

```
        u8 *buffer = new u8[list->GetTotalSize()];
        size_t n = 0;
        ByteSlice *slice = list->GetHead();
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `size_t`

```
        u8 *buffer = new u8[list->GetTotalSize()];
        size_t n = 0;
        ByteSlice *slice = list->GetHead();
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `sizeof`

```
    void CheckList(const ByteSliceList *list, u32 num_elem, T value = 0) {
        ASSERT_EQ(num_elem * sizeof(T), list->GetTotalSize());
        u8 *...
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `slice`

```

module infinity_core:ut.byte_slice_write_read;

```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `std`

```
            n += slice->size_;
            // std::cout << "n: " << n << ", list->GetTotalSize(): " << list->GetTotalSize() << std::endl;
            ...
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `str`

```
    ByteSliceWriter writer;
    std::string str(16000, 'x');
    writer.Write(str.c_str(), str.size());
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `string`

```
    ByteSliceWriter writer;
    std::string str(16000, 'x');
    writer.Write(str.c_str(), str.size());
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(ByteSliceReaderWriterTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `TestDataConsistency`

```

TEST_F(ByteSliceReaderWriterTest, TestDataConsistency) {
    using namespace infinity;
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `template`

```
public:
    template <typename T>
    void CheckList(const ByteSliceList *list, u32 num_elem, T value = 0) {
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `test1`

```

TEST_F(ByteSliceReaderWriterTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `test2`

```

TEST_F(ByteSliceReaderWriterTest, test2) {
    using namespace infinity;
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `test3`

```

TEST_F(ByteSliceReaderWriterTest, test3) {
    using namespace infinity;
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `test4`

```

TEST_F(ByteSliceReaderWriterTest, test4) {
    using namespace infinity;
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `test5`

```

TEST_F(ByteSliceReaderWriterTest, test5) {
    using namespace infinity;
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `third_party`

```
import :ut.base_test;
import third_party;
import :file_writer;
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `typename`

```
public:
    template <typename T>
    void CheckList(const ByteSliceList *list, u32 num_elem, T value = 0) {
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)


## U

### `u32`

```
    template <typename T>
    void CheckList(const ByteSliceList *list, u32 num_elem, T value = 0) {
        ASSERT_EQ(num_elem * sizeof(T), list->Get...
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `u32_value`

```

    u32 u32_value = 21;
    writer.WriteUInt32(u32_value);
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)


## V

### `Verify`

```

    // Verify data consistency
    ASSERT_EQ(reader.ReadByte(), 255);
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `value`

```
    template <typename T>
    void CheckList(const ByteSliceList *list, u32 num_elem, T value = 0) {
        ASSERT_EQ(num_elem * sizeof(T), list->Get...
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `various`

```

    // Write various data
    writer.WriteByte(255);
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `void`

```
    template <typename T>
    void CheckList(const ByteSliceList *list, u32 num_elem, T value = 0) {
        ASSERT_EQ(num_elem * sizeof(T), list->Get...
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)


## W

### `Write`

```

class ByteSliceReaderWriterTest : public BaseTest {
public:
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `WriteByte`

```
    u8 byte_value = 12;
    writer.WriteByte(byte_value);
    size += sizeof(byte_value);
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `WriteInt16`

```
    i16 i16_value = 120;
    writer.WriteInt16(i16_value);
    size += sizeof(i16);
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `WriteInt32`

```
    i32 i32_value = 12;
    writer.WriteInt32(i32_value);
    size += sizeof(i32);
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `WriteUInt32`

```
    u32 u32_value = 21;
    writer.WriteUInt32(u32_value);
    size += sizeof(u32);
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `WriteVInt`

```
    for (i = 0; i < 10000; i++) {
        writer.WriteVInt(i);
    }
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `WriteVLong`

```
    for (i = 0; i < 10000; i++) {
        writer.WriteVLong(i);
    }
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `while`

```
        ByteSlice *slice = list->GetHead();
        while (slice) {
            memcpy(buffer + n, slice->data_, slice->size_);
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)

### `writer`

```
import third_party;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](byte_slice_write_read_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
