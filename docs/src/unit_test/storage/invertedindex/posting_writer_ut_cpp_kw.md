# Keywords Index: posting_writer_ut.cpp

**Source:** `src/unit_test/storage/invertedindex/posting_writer_ut.cpp`
**Total Keywords:** 141

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `ASSERT_EQ`

```
            doc_id = iter.SeekDoc(expected[j]);
            ASSERT_EQ(doc_id, expected[j]);
            u32 tf = iter.GetCurrentTF();
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `AddPosition`

```
        for (u32 i = 0; i < expected.size(); ++i) {
            posting->AddPosition(1);
            posting->AddPosition(3);
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class PostingWriterTest : public BaseTestParamStr {
public:
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `base_row_id`

```
        SegmentPosting seg_posting;
        RowID base_row_id = 0;
        seg_posting.Init(base_row_id, posting);
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `class`

```

class PostingWriterTest : public BaseTestParamStr {
public:
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `column_length_array`

```
    std::vector<docid_t> expected = {1, 3, 5, 7, 9};
    VectorWithLock<u32> column_length_array(20, 10);
    {
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `config_path_`

```
    PostingFormat posting_format_{flag_};
    std::string config_path_{};
};
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)


## D

### `Dump`

```
        TermMeta term_meta(posting->GetDF(), posting->GetTotalTF());
        posting->Dump(file_writer, term_meta, true);
        file_writer->Sync();
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `data_type`

```

import data_type;
import internal_types;
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `doc_id`

```

        RowID doc_id = INVALID_ROWID;
        for (size_t j = 0; j < expected.size(); ++j) {
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `docid`

```
TEST_P(PostingWriterTest, test1) {
    std::vector<docid_t> expected = {1, 3, 5, 7, 9};
    VectorWithLock<u32> column_length_array(20, 10);
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `docid_t`

```
TEST_P(PostingWriterTest, test1) {
    std::vector<docid_t> expected = {1, 3, 5, 7, 9};
    VectorWithLock<u32> column_length_array(20, 10);
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)


## E

### `EndDocument`

```
            posting->AddPosition(5);
            posting->EndDocument(expected[i], 0);
        }
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `expected`

```
TEST_P(PostingWriterTest, test1) {
    std::vector<docid_t> expected = {1, 3, 5, 7, 9};
    VectorWithLock<u32> column_length_array(20, 10);
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)


## F

### `FileReader`

```
        std::shared_ptr<PostingWriter> posting = std::make_shared<PostingWriter>(posting_format_, column_length_array);
        std::shared_ptr<FileRe...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `FileWriter`

```

        std::shared_ptr<FileWriter> file_writer = std::make_shared<FileWriter>(file_, 128000);
        TermMeta term_meta(posting->GetDF(), posting->...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `file_`

```
import :posting_list_format;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `file_reader`

```
import :file_writer;
import :file_reader;
import :posting_writer;
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `file_writer`

```
import :posting_list_format;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `flag_`

```
    std::string file_;
    optionflag_t flag_{OPTION_FLAG_ALL};
    PostingFormat posting_format_{flag_};
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)


## G

### `GetCurrentTF`

```
            ASSERT_EQ(doc_id, expected[j]);
            u32 tf = iter.GetCurrentTF();
            ASSERT_EQ(tf, (u32)3);
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `GetDF`

```
        std::shared_ptr<FileWriter> file_writer = std::make_shared<FileWriter>(file_, 128000);
        TermMeta term_meta(posting->GetDF(), posting->G...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `GetFullTmpDir`

```
        BaseTestParamStr::SetUp();
        file_ = std::string(GetFullTmpDir()) + "/posting_writer";
    }
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `GetTotalTF`

```
        std::shared_ptr<FileWriter> file_writer = std::make_shared<FileWriter>(file_, 128000);
        TermMeta term_meta(posting->GetDF(), posting->G...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         PostingWriterTest,
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `INVALID_ROWID`

```

        RowID doc_id = INVALID_ROWID;
        for (size_t j = 0; j < expected.size(); ++j) {
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `Init`

```
        RowID base_row_id = 0;
        seg_posting.Init(base_row_id, posting);
        seg_postings->push_back(seg_posting);
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `index_defines`

```

import :index_defines;
import :posting_list_format;
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.posting_writer;

```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `infinity_context`

```
import :vector_with_lock;
import :infinity_context;

```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.posting_writer;

```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `internal_types`

```
import data_type;
import internal_types;

```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `iter`

```

module infinity_core:ut.posting_writer;

```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `Load`

```
        std::shared_ptr<FileReader> file_reader = std::make_shared<FileReader>(file_, 128000);
        posting->Load(file_reader);

```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)


## M

### `make_shared`

```
    {
        std::shared_ptr<PostingWriter> posting = std::make_shared<PostingWriter>(posting_format_, column_length_array);

```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)


## N

### `NULL_CONFIG_PATH`

```
                         PostingWriterTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_C...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)


## O

### `OPTION_FLAG_ALL`

```
    std::string file_;
    optionflag_t flag_{OPTION_FLAG_ALL};
    PostingFormat posting_format_{flag_};
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `optionflag_t`

```
    std::string file_;
    optionflag_t flag_{OPTION_FLAG_ALL};
    PostingFormat posting_format_{flag_};
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `override`

```

    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)


## P

### `PostingFormat`

```
    optionflag_t flag_{OPTION_FLAG_ALL};
    PostingFormat posting_format_{flag_};
    std::string config_path_{};
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `PostingIterator`

```
        seg_postings->push_back(seg_posting);
        PostingIterator iter(flag_);
        iter.Init(seg_postings, 0);
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `PostingWriter`

```

class PostingWriterTest : public BaseTestParamStr {
public:
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `PostingWriterTest`

```

class PostingWriterTest : public BaseTestParamStr {
public:
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `posting`

```

module infinity_core:ut.posting_writer;

```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `posting_format_`

```
    optionflag_t flag_{OPTION_FLAG_ALL};
    PostingFormat posting_format_{flag_};
    std::string config_path_{};
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `posting_iterator`

```
import :segment_posting;
import :posting_iterator;
import :vector_with_lock;
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `posting_list_format`

```
import :index_defines;
import :posting_list_format;
import :file_writer;
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `posting_writer`

```

module infinity_core:ut.posting_writer;

```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `protected`

```

protected:
    std::string file_;
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `public`

```

class PostingWriterTest : public BaseTestParamStr {
public:
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `push_back`

```
        seg_posting.Init(base_row_id, posting);
        seg_postings->push_back(seg_posting);
        PostingIterator iter(flag_);
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)


## R

### `RowID`

```
        SegmentPosting seg_posting;
        RowID base_row_id = 0;
        seg_posting.Init(base_row_id, posting);
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `SeekDoc`

```
        for (size_t j = 0; j < expected.size(); ++j) {
            doc_id = iter.SeekDoc(expected[j]);
            ASSERT_EQ(doc_id, expected[j]);
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `SegmentPosting`

```

        std::shared_ptr<std::vector<SegmentPosting>> seg_postings = std::make_shared<std::vector<SegmentPosting>>();
        SegmentPosting seg_posti...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `SetUp`

```

    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `Sync`

```
        posting->Dump(file_writer, term_meta, true);
        file_writer->Sync();
    }
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `seg_posting`

```

        std::shared_ptr<std::vector<SegmentPosting>> seg_postings = std::make_shared<std::vector<SegmentPosting>>();
        SegmentPosting seg_posti...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `seg_postings`

```

        std::shared_ptr<std::vector<SegmentPosting>> seg_postings = std::make_shared<std::vector<SegmentPosting>>();
        SegmentPosting seg_posti...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `segment_posting`

```
import :term_meta;
import :segment_posting;
import :posting_iterator;
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `shared_ptr`

```
    {
        std::shared_ptr<PostingWriter> posting = std::make_shared<PostingWriter>(posting_format_, column_length_array);

```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `size`

```

        for (u32 i = 0; i < expected.size(); ++i) {
            posting->AddPosition(1);
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `size_t`

```
        RowID doc_id = INVALID_ROWID;
        for (size_t j = 0; j < expected.size(); ++j) {
            doc_id = iter.SeekDoc(expected[j]);
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `std`

```
        BaseTestParamStr::SetUp();
        file_ = std::string(GetFullTmpDir()) + "/posting_writer";
    }
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `string`

```
        BaseTestParamStr::SetUp();
        file_ = std::string(GetFullTmpDir()) + "/posting_writer";
    }
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(PostingWriterTest, test1) {
    std::vector<docid_t> expected = {1, 3, 5, 7, 9};
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `TermMeta`

```
        std::shared_ptr<FileWriter> file_writer = std::make_shared<FileWriter>(file_, 128000);
        TermMeta term_meta(posting->GetDF(), posting->G...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         PostingWriterTest,
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `term_meta`

```
import :posting_writer;
import :term_meta;
import :segment_posting;
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `test1`

```

TEST_P(PostingWriterTest, test1) {
    std::vector<docid_t> expected = {1, 3, 5, 7, 9};
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `testing`

```
                         PostingWriterTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_C...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `true`

```
        TermMeta term_meta(posting->GetDF(), posting->GetTotalTF());
        posting->Dump(file_writer, term_meta, true);
        file_writer->Sync();
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `u32`

```
    std::vector<docid_t> expected = {1, 3, 5, 7, 9};
    VectorWithLock<u32> column_length_array(20, 10);
    {
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)


## V

### `VFS_OFF_CONFIG_PATH`

```
                         PostingWriterTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_C...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `Values`

```
                         PostingWriterTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_C...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `VectorWithLock`

```
    std::vector<docid_t> expected = {1, 3, 5, 7, 9};
    VectorWithLock<u32> column_length_array(20, 10);
    {
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `vector`

```
import :posting_iterator;
import :vector_with_lock;
import :infinity_context;
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `vector_with_lock`

```
import :posting_iterator;
import :vector_with_lock;
import :infinity_context;
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `void`

```

    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](posting_writer_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
