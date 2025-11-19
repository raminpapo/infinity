# Keywords Index: term_meta_ut.cpp

**Source:** `src/unit_test/storage/invertedindex/format/term_meta_ut.cpp`
**Total Keywords:** 70

---


## A

### `ASSERT_EQ`

```
        term_loader.Load(file_reader, new_term_meta);
        ASSERT_EQ(term_meta.doc_freq_, new_term_meta.doc_freq_);
        ASSERT_EQ(term_meta.tot...
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)


## B

### `BaseTest`

```

class TermMetaTest : public BaseTest {
public:
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](term_meta_ut_cpp_docs.md)


## C

### `cassert`

```
#include "unit_test/gtest_expand.h"
#include <cassert>

```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `class`

```

class TermMetaTest : public BaseTest {
public:
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)


## D

### `DeleteFile`

```

        VirtualStore::DeleteFile(file_name_);
    }
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `DoTest1`

```

    void DoTest1() {
        std::shared_ptr<FileWriter> file_writer = std::make_shared<FileWriter>(file_name_, 128);
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `Dump`

```
        PostingFormatOption format_option(option_flag);
        TermMetaDumper term_dumper(format_option);
        term_dumper.Dump(file_writer, term_...
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `doc_freq_`

```
        term_loader.Load(file_reader, new_term_meta);
        ASSERT_EQ(term_meta.doc_freq_, new_term_meta.doc_freq_);
        ASSERT_EQ(term_meta.tot...
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
#ifdef INFINITY_DEBUG
        EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
        EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMe...
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `endif`

```
        infinity::GlobalResourceUsage::Init();
#endif

```

[↑ Back to docs](term_meta_ut_cpp_docs.md)


## F

### `FileReader`

```

        std::shared_ptr<FileReader> file_reader = std::make_shared<FileReader>(file_name_, 128);

```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `FileWriter`

```
    void DoTest1() {
        std::shared_ptr<FileWriter> file_writer = std::make_shared<FileWriter>(file_name_, 128);
        TermMeta term_meta(1, 2,...
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `file_name_`

```

        file_name_ = std::string(GetFullTmpDir()) + "/term_meta";
    }
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `file_reader`

```
import :file_writer;
import :file_reader;
import :index_defines;
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `file_writer`

```
import :term_meta;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `format_option`

```
        optionflag_t option_flag = OPTION_FLAG_ALL;
        PostingFormatOption format_option(option_flag);
        TermMetaDumper term_dumper(format_...
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)


## G

### `GetFullTmpDir`

```

        file_name_ = std::string(GetFullTmpDir()) + "/term_meta";
    }
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `GetObjectCount`

```
#ifdef INFINITY_DEBUG
        EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
        EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMe...
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `GetRawMemoryCount`

```
        EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
        EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMemoryCount(), 0);
     ...
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
#endif
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"
#include <cassert>
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
        BaseTest::SetUp();
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `Init`

```
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
#endif
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `ifdef`

```
        BaseTest::SetUp();
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"
#include <cassert>
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `index_defines`

```
import :file_reader;
import :index_defines;
import :posting_list_format;
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.term_meta;

```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `infinity_context`

```
import :virtual_store;
import :infinity_context;

```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.term_meta;

```

[↑ Back to docs](term_meta_ut_cpp_docs.md)


## L

### `Load`

```
        TermMeta new_term_meta;
        TermMetaLoader term_loader(format_option);
        term_loader.Load(file_reader, new_term_meta);
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)


## M

### `make_shared`

```
    void DoTest1() {
        std::shared_ptr<FileWriter> file_writer = std::make_shared<FileWriter>(file_name_, 128);
        TermMeta term_meta(1, 2,...
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](term_meta_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `new_term_meta`

```

        TermMeta new_term_meta;
        TermMetaLoader term_loader(format_option);
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)


## O

### `OPTION_FLAG_ALL`

```
        TermMeta term_meta(1, 2, 3);
        optionflag_t option_flag = OPTION_FLAG_ALL;
        PostingFormatOption format_option(option_flag);
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `option_flag`

```
        TermMeta term_meta(1, 2, 3);
        optionflag_t option_flag = OPTION_FLAG_ALL;
        PostingFormatOption format_option(option_flag);
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `optionflag_t`

```
        TermMeta term_meta(1, 2, 3);
        optionflag_t option_flag = OPTION_FLAG_ALL;
        PostingFormatOption format_option(option_flag);
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `override`

```
public:
    void SetUp() override {
        BaseTest::SetUp();
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)


## P

### `PostingFormatOption`

```
        optionflag_t option_flag = OPTION_FLAG_ALL;
        PostingFormatOption format_option(option_flag);
        TermMetaDumper term_dumper(format_...
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `payload_`

```
        ASSERT_EQ(term_meta.total_tf_, new_term_meta.total_tf_);
        ASSERT_EQ(term_meta.payload_, new_term_meta.payload_);

```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `posting_byte_slice`

```

import :posting_byte_slice;
import :posting_byte_slice_reader;
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `posting_byte_slice_reader`

```
import :posting_byte_slice;
import :posting_byte_slice_reader;
import :term_meta;
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `posting_list_format`

```
import :index_defines;
import :posting_list_format;
import :virtual_store;
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `protected`

```

protected:
    std::string file_name_;
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `public`

```

class TermMetaTest : public BaseTest {
public:
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)


## S

### `SetUp`

```
public:
    void SetUp() override {
        BaseTest::SetUp();
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `Sync`

```
        term_dumper.Dump(file_writer, term_meta);
        file_writer->Sync();

```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `shared_ptr`

```
    void DoTest1() {
        std::shared_ptr<FileWriter> file_writer = std::make_shared<FileWriter>(file_name_, 128);
        TermMeta term_meta(1, 2,...
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `std`

```

        file_name_ = std::string(GetFullTmpDir()) + "/term_meta";
    }
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `string`

```

        file_name_ = std::string(GetFullTmpDir()) + "/term_meta";
    }
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(TermMetaTest, test1) { DoTest1(); }

```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `TearDown`

```
    }
    void TearDown() override {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `TermMeta`

```

class TermMetaTest : public BaseTest {
public:
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `TermMetaDumper`

```
        PostingFormatOption format_option(option_flag);
        TermMetaDumper term_dumper(format_option);
        term_dumper.Dump(file_writer, term_...
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `TermMetaLoader`

```
        TermMeta new_term_meta;
        TermMetaLoader term_loader(format_option);
        term_loader.Load(file_reader, new_term_meta);
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `TermMetaTest`

```

class TermMetaTest : public BaseTest {
public:
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `term_dumper`

```
        PostingFormatOption format_option(option_flag);
        TermMetaDumper term_dumper(format_option);
        term_dumper.Dump(file_writer, term_...
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `term_loader`

```
        TermMeta new_term_meta;
        TermMetaLoader term_loader(format_option);
        term_loader.Load(file_reader, new_term_meta);
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `term_meta`

```

module infinity_core:ut.term_meta;

```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `test1`

```

TEST_F(TermMetaTest, test1) { DoTest1(); }

```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `total_tf_`

```
        ASSERT_EQ(term_meta.doc_freq_, new_term_meta.doc_freq_);
        ASSERT_EQ(term_meta.total_tf_, new_term_meta.total_tf_);
        ASSERT_EQ(te...
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)


## U

### `UnInit`

```
        EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMemoryCount(), 0);
        infinity::GlobalResourceUsage::UnInit();
#endif
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"
#include <cassert>
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](term_meta_ut_cpp_docs.md)


## V

### `VirtualStore`

```

        VirtualStore::DeleteFile(file_name_);
    }
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `virtual_store`

```
import :posting_list_format;
import :virtual_store;
import :infinity_context;
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)

### `void`

```
public:
    void SetUp() override {
        BaseTest::SetUp();
```

[↑ Back to docs](term_meta_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
