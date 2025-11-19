# Keywords Index: posting_buffer_ut.cpp

**Source:** `src/unit_test/storage/invertedindex/format/posting_buffer_ut.cpp`
**Total Keywords:** 93

---


## A

### `ADD_VALUE_HELPER_FOR_TEST`

```

#define ADD_VALUE_HELPER_FOR_TEST(type)                                                                                                              ...
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `ASSERT_EQ`

```
    u8 cur_capacity = capacity == nullptr ? 0 : *capacity;
    ASSERT_EQ(cur_capacity, posting_buffer->Capacity());
    ASSERT_EQ((u8)0, posting_buffe...
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `ASSERT_GET_VALUE_HELPER`

```
        pos = 0;
#define ASSERT_GET_VALUE_HELPER(type) ASSERT_EQ((type)(i), posting_buffer.GetRowTyped<type>(pos++)[i]);

```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `ASSERT_TRUE`

```
        for (size_t r = 0; r < row_num; ++r) {
            ASSERT_TRUE(posting_buffer->PushBack(r, expect_posting_buffer[c + r * col_num]));
        }
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `AddValue`

```
        offset += sizeof(type);                                                                                                                      \...
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `AllocatePlan`

```
        ASSERT_EQ((u8)(c + 1), posting_buffer->Size());
        u8 cur_capacity = capacity == nullptr ? posting_buffer->AllocatePlan(c) : *capacity;
 ...
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `and`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)


## B

### `BaseTest`

```

class PostingBufferTest : public BaseTest {

```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)


## C

### `Capacity`

```
    u8 cur_capacity = capacity == nullptr ? 0 : *capacity;
    ASSERT_EQ(cur_capacity, posting_buffer->Capacity());
    ASSERT_EQ((u8)0, posting_buffe...
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `CheckEqual`

```

    void CheckEqual(u32 *expect_posting_buffer, size_t row_num, size_t col_num, PostingBuffer *posting_buffer);
};
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `CheckPostingBuffer`

```
    void
    CheckPostingBuffer(u32 *expect_posting_buffer, size_t row_num, size_t col_num, PostingBuffer *posting_buffer = nullptr, u8 *capacity = nu...
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `Clear`

```

    posting_buffer.Clear();

```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `capacity`

```
    void
    CheckPostingBuffer(u32 *expect_posting_buffer, size_t row_num, size_t col_num, PostingBuffer *posting_buffer = nullptr, u8 *capacity = nu...
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `capcity`

```

    u8 capcity = 128;
    CheckPostingBuffer((u32 *)expect_posting_buffer, 8, 128, &posting_buffer, &capcity);
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `class`

```
template <typename T>
class SimpleFormat : public PostingFields {
public:
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `col`

```
    void
    CheckPostingBuffer(u32 *expect_posting_buffer, size_t row_num, size_t col_num, PostingBuffer *posting_buffer = nullptr, u8 *capacity = nu...
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `col_num`

```
    void
    CheckPostingBuffer(u32 *expect_posting_buffer, size_t row_num, size_t col_num, PostingBuffer *posting_buffer = nullptr, u8 *capacity = nu...
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `count`

```
public:
    SimpleFormat(size_t count) {
        for (size_t i = 0; i < count; ++i) {
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `cur_capacity`

```
    }
    u8 cur_capacity = capacity == nullptr ? 0 : *capacity;
    ASSERT_EQ(cur_capacity, posting_buffer->Capacity());
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)


## D

### `define`

```

import :index_defines;
import :posting_field;
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)


## E

### `EndPushBack`

```
        }
        posting_buffer->EndPushBack();
        ASSERT_EQ((u8)(c + 1), posting_buffer->Size());
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `expect_posting_buffer`

```
    void
    CheckPostingBuffer(u32 *expect_posting_buffer, size_t row_num, size_t col_num, PostingBuffer *posting_buffer = nullptr, u8 *capacity = nu...
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)


## F

### `for`

```
    SimpleFormat(size_t count) {
        for (size_t i = 0; i < count; ++i) {
            PostingField *value = new TypedPostingField<T>();
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `full`

```
    {
        // push when posting_buffer is full and hit max capacity
        PostingBuffer posting_buffer;
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)


## G

### `GetRowCount`

```
    ASSERT_EQ((u8)0, posting_buffer->Size());
    ASSERT_EQ(row_num, posting_buffer->GetRowCount());

```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `GetRowTyped`

```
    for (size_t r = 0; r < row_num; ++r) {
        u32 *row = posting_buffer->GetRowTyped<u32>(r);
        for (size_t c = 0; c < col_num; ++c) {
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)


## H

### `hit`

```
    {
        // push when posting_buffer is full and hit max capacity
        PostingBuffer posting_buffer;
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)


## I

### `Init`

```
        posting_buffer_ptr.reset(posting_buffer);
        posting_buffer_ptr->Init(&posting_fields);
    }
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `index_defines`

```

import :index_defines;
import :posting_field;
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.posting_buffer;

```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.posting_buffer;

```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)


## L

### `location_`

```
            PostingField *value = new TypedPostingField<T>();
            value->location_ = i;
            value->offset_ = i * sizeof(T);
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)


## M

### `macro`

```

#define NUMBER_TYPE_HELPER_FOR_TEST(macro)                                                                                                           ...
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `max`

```
    {
        // push when posting_buffer is full and hit max capacity
        PostingBuffer posting_buffer;
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)


## N

### `NUMBER_TYPE_HELPER_FOR_TEST`

```

#define NUMBER_TYPE_HELPER_FOR_TEST(macro)                                                                                                           ...
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `new`

```
        for (size_t i = 0; i < count; ++i) {
            PostingField *value = new TypedPostingField<T>();
            value->location_ = i;
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `nullptr`

```
    void
    CheckPostingBuffer(u32 *expect_posting_buffer, size_t row_num, size_t col_num, PostingBuffer *posting_buffer = nullptr, u8 *capacity = nu...
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)


## O

### `offset`

```
            value->location_ = i;
            value->offset_ = i * sizeof(T);
            values_.push_back(value);
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `offset_`

```
            value->location_ = i;
            value->offset_ = i * sizeof(T);
            values_.push_back(value);
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)


## P

### `PostingBuffer`

```

class PostingBufferTest : public BaseTest {

```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `PostingBufferTest`

```

class PostingBufferTest : public BaseTest {

```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `PostingField`

```
template <typename T>
class SimpleFormat : public PostingFields {
public:
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `PostingFields`

```
template <typename T>
class SimpleFormat : public PostingFields {
public:
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `PushBack`

```
        for (size_t r = 0; r < row_num; ++r) {
            ASSERT_TRUE(posting_buffer->PushBack(r, expect_posting_buffer[c + r * col_num]));
        }
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `pos`

```

module infinity_core:ut.posting_buffer;

```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `posting_buffer`

```

module infinity_core:ut.posting_buffer;

```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `posting_buffer_ptr`

```
    using namespace infinity;
    std::unique_ptr<PostingBuffer> posting_buffer_ptr;
    SimpleFormat<u32> posting_fields(row_num);
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `posting_field`

```
import :index_defines;
import :posting_field;
import :posting_buffer;
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `posting_fields`

```
    std::unique_ptr<PostingBuffer> posting_buffer_ptr;
    SimpleFormat<u32> posting_fields(row_num);
    if (!posting_buffer) {
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `protected`

```

protected:
    void
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `public`

```
template <typename T>
class SimpleFormat : public PostingFields {
public:
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `push`

```
            value->offset_ = i * sizeof(T);
            values_.push_back(value);
        }
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `push_back`

```
            value->offset_ = i * sizeof(T);
            values_.push_back(value);
        }
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)


## R

### `random`

```
        for (size_t r = 0; r < 8; ++r) {
            expect_posting_buffer[c + r * 128] = random();
        }
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `repeatedly`

```
    {
        // push same row repeatedly
        PostingBuffer posting_buffer;
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `reset`

```
        posting_buffer = new PostingBuffer;
        posting_buffer_ptr.reset(posting_buffer);
        posting_buffer_ptr->Init(&posting_fields);
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `row`

```
    void
    CheckPostingBuffer(u32 *expect_posting_buffer, size_t row_num, size_t col_num, PostingBuffer *posting_buffer = nullptr, u8 *capacity = nu...
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `row_num`

```
    void
    CheckPostingBuffer(u32 *expect_posting_buffer, size_t row_num, size_t col_num, PostingBuffer *posting_buffer = nullptr, u8 *capacity = nu...
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)


## S

### `SimpleFormat`

```
template <typename T>
class SimpleFormat : public PostingFields {
public:
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `Size`

```
    ASSERT_EQ(cur_capacity, posting_buffer->Capacity());
    ASSERT_EQ((u8)0, posting_buffer->Size());
    ASSERT_EQ(row_num, posting_buffer->GetRowCo...
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `same`

```
    {
        // push same row repeatedly
        PostingBuffer posting_buffer;
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `size_t`

```
public:
    SimpleFormat(size_t count) {
        for (size_t i = 0; i < count; ++i) {
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `sizeof`

```
            value->location_ = i;
            value->offset_ = i * sizeof(T);
            values_.push_back(value);
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `std`

```
    using namespace infinity;
    std::unique_ptr<PostingBuffer> posting_buffer_ptr;
    SimpleFormat<u32> posting_fields(row_num);
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(PostingBufferTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `TEST_PUSH_BACK_HELPER`

```
        pos = 0;
#define TEST_PUSH_BACK_HELPER(type) ASSERT_TRUE(posting_buffer.PushBack<type>(pos++, i));

```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `TypedPostingField`

```
        for (size_t i = 0; i < count; ++i) {
            PostingField *value = new TypedPostingField<T>();
            value->location_ = i;
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `template`

```

template <typename T>
class SimpleFormat : public PostingFields {
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `test1`

```

TEST_F(PostingBufferTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `test2`

```

TEST_F(PostingBufferTest, test2) {
    using namespace infinity;
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `test3`

```

TEST_F(PostingBufferTest, test3) {
    using namespace infinity;
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `test4`

```

TEST_F(PostingBufferTest, test4) {
    using namespace infinity;
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `test5`

```

TEST_F(PostingBufferTest, test5) {
    using namespace infinity;
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `test6`

```

TEST_F(PostingBufferTest, test6) {
    using namespace infinity;
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `test7`

```

TEST_F(PostingBufferTest, test7) {
    using namespace infinity;
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `test8`

```

TEST_F(PostingBufferTest, test8) {
    using namespace infinity;
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `type`

```

template <typename T>
class SimpleFormat : public PostingFields {
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `typename`

```

template <typename T>
class SimpleFormat : public PostingFields {
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)


## U

### `u32`

```
    void
    CheckPostingBuffer(u32 *expect_posting_buffer, size_t row_num, size_t col_num, PostingBuffer *posting_buffer = nullptr, u8 *capacity = nu...
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `uint16_t`

```
    macro(u32);                                                                                                                                      \...
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `unique_ptr`

```
    using namespace infinity;
    std::unique_ptr<PostingBuffer> posting_buffer_ptr;
    SimpleFormat<u32> posting_fields(row_num);
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)


## V

### `value`

```
        for (size_t i = 0; i < count; ++i) {
            PostingField *value = new TypedPostingField<T>();
            value->location_ = i;
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `values_`

```
            value->offset_ = i * sizeof(T);
            values_.push_back(value);
        }
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)

### `void`

```
protected:
    void
    CheckPostingBuffer(u32 *expect_posting_buffer, size_t row_num, size_t col_num, PostingBuffer *posting_buffer = nullptr, u8 *ca...
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)


## W

### `when`

```
    {
        // push when posting_buffer is full and hit max capacity
        PostingBuffer posting_buffer;
```

[↑ Back to docs](posting_buffer_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
