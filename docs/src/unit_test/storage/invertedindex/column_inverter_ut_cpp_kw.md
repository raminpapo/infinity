# Keywords Index: column_inverter_ut.cpp

**Source:** `src/unit_test/storage/invertedindex/column_inverter_ut.cpp`
**Total Keywords:** 268

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `ASSERT_EQ`

```
        ASSERT_TRUE(posting != nullptr);
        ASSERT_EQ(posting->GetDF(), expected.doc_ids.size());

```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `ASSERT_TRUE`

```
        auto it = postings_.find(term);
        ASSERT_TRUE(it != postings_.end());
        std::shared_ptr<PostingWriter> posting = it->second;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `Alternatively`

```
        R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphemes....
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `AppendValue`

```
        Value v = Value::MakeVarchar(std::string(paragraphs[i]));
        column->AppendValue(v);
    }
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `accepted`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `accepting`

```
        R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a funct...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `also`

```
        R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a funct...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `analyzer`

```
import :ut.base_test;
import :analyzer;
import :analyzer_pool;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `analyzer_pool`

```
import :analyzer;
import :analyzer_pool;
import :index_defines;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `another`

```
        R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a funct...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `auto`

```
    std::shared_ptr<PostingWriter> GetOrAddPosting(const std::string &term) {
        auto it = postings_.find(term);
        if (it != postings_.end(...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `automata`

```
        R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphemes....
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `automaton`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `BaseTest`

```

class ColumnInverterTest : public BaseTest {
protected:
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :analyzer;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `between`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `ColumnInverter`

```

class ColumnInverterTest : public BaseTest {
protected:
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `ColumnInverterTest`

```

class ColumnInverterTest : public BaseTest {
protected:
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `ColumnVector`

```
    const size_t num_paragraph = sizeof(paragraphs) / sizeof(char *);
    std::shared_ptr<ColumnVector> column = ColumnVector::Make(std::make_shared<D...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `can`

```
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminology for Turing machines: an input t...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `case`

```
        R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a funct...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `char`

```
    // https://en.wikipedia.org/wiki/Finite-state_transducer
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `class`

```

class ColumnInverterTest : public BaseTest {
protected:
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `column`

```

module infinity_core:ut.column_inverter;

```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `column_inverter`

```

module infinity_core:ut.column_inverter;

```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `column_lengths_`

```
    std::map<std::string, std::shared_ptr<PostingWriter>> postings_;
    VectorWithLock<u32> column_lengths_;

```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `column_vector`

```
import :posting_list_format;
import :column_vector;
import :value;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `computes`

```
        R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphemes....
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `const`

```
public:
    std::shared_ptr<PostingWriter> GetOrAddPosting(const std::string &term) {
        auto it = postings_.find(term);
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `content`

```
        R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphemes....
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `contents`

```
        R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a funct...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `contrasts`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)


## D

### `DataType`

```
    const size_t num_paragraph = sizeof(paragraphs) / sizeof(char *);
    std::shared_ptr<ColumnVector> column = ColumnVector::Make(std::make_shared<D...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `data_type`

```

import data_type;
import internal_types;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `defines`

```
import :analyzer_pool;
import :index_defines;
import :posting_writer;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `defining`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `doc_id`

```
        std::string term;
        std::vector<RowID> doc_ids;
        std::vector<u32> tfs;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `doc_ids`

```
        std::string term;
        std::vector<RowID> doc_ids;
        std::vector<u32> tfs;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)


## E

### `ExpectedPosting`

```
public:
    struct ExpectedPosting {
        std::string term;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `each`

```
        R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a funct...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `end`

```
        auto it = postings_.find(term);
        if (it != postings_.end()) {
            return it->second;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `equivalent`

```
        R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphemes....
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `example`

```
        R"#(An FST will read a set of strings on the input tape and generates a set of relations on the output tape. An FST can be thought of as a tra...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `expected`

```
    }
    std::vector<ExpectedPosting> expected_postings = {{"fst", {0, 1, 2}, {4, 2, 2}}, {"automaton", {0, 3}, {2, 5}}, {"transducer", {0, 4}, {1, 4...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `expected_postings`

```
    }
    std::vector<ExpectedPosting> expected_postings = {{"fst", {0, 1, 2}, {4, 2, 2}}, {"automaton", {0, 3}, {2, 5}}, {"transducer", {0, 4}, {1, 4...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)


## F

### `FSA`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `FST`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `Finite`

```
TEST_F(ColumnInverterTest, Invert) {
    // https://en.wikipedia.org/wiki/Finite-state_transducer
    const char *paragraphs[] = {
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `find`

```
    std::shared_ptr<PostingWriter> GetOrAddPosting(const std::string &term) {
        auto it = postings_.find(term);
        if (it != postings_.end(...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `finite`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `flag_`

```
protected:
    optionflag_t flag_{OPTION_FLAG_ALL};
    PostingFormat posting_format_{PostingFormatOption(flag_)};
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `following`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `formal`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `fst`

```
    }
    std::vector<ExpectedPosting> expected_postings = {{"fst", {0, 1, 2}, {4, 2, 2}}, {"automaton", {0, 3}, {2, 5}}, {"transducer", {0, 4}, {1, 4...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `function`

```
        R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphemes....
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)


## G

### `GeneratePosting`

```

    inverter1.GeneratePosting();

```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `GetCurrentTF`

```
            ASSERT_EQ(doc_id, expected.doc_ids[j]);
            u32 tf = post_iter.GetCurrentTF();
            ASSERT_EQ(tf, expected.tfs[j]);
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `GetDF`

```
        ASSERT_TRUE(posting != nullptr);
        ASSERT_EQ(posting->GetDF(), expected.doc_ids.size());

```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `GetOrAddPosting`

```
public:
    std::shared_ptr<PostingWriter> GetOrAddPosting(const std::string &term) {
        auto it = postings_.find(term);
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `general`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `generated`

```
        R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphemes....
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `generates`

```
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminology for Turing machines: an input t...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `generating`

```
        R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a funct...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `given`

```
        R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a funct...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)


## H

### `has`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)


## I

### `INVALID_POSITION`

```
        pos_t pos = 0;
        pos_t ret_occ = INVALID_POSITION;
        do {
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `INVALID_ROWID`

```

        RowID doc_id = INVALID_ROWID;
        for (size_t j = 0; j < expected.doc_ids.size(); ++j) {
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `Init`

```
    std::shared_ptr<ColumnVector> column = ColumnVector::Make(std::make_shared<DataType>(LogicalType::kVarchar));
    column->Initialize();
    for (s...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `InitAnalyzer`

```
    ColumnInverter inverter1(provider, column_lengths_);
    inverter1.InitAnalyzer("standard");
    ColumnInverter inverter2(provider, column_lengths...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `Initialize`

```
    std::shared_ptr<ColumnVector> column = ColumnVector::Make(std::make_shared<DataType>(LogicalType::kVarchar));
    column->Initialize();
    for (s...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `Invert`

```

class ColumnInverterTest : public BaseTest {
protected:
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `InvertColumn`

```
    inverter2.InitAnalyzer("standard");
    inverter1.InvertColumn(column, 0, 3, 0);
    inverter2.InvertColumn(column, 3, 2, 3);
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :analyzer;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `index_defines`

```
import :analyzer_pool;
import :index_defines;
import :posting_writer;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `indicator`

```
        R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphemes....
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.column_inverter;

```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.column_inverter;

```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `input`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `inputting`

```
        R"#(An FST will read a set of strings on the input tape and generates a set of relations on the output tape. An FST can be thought of as a tra...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `internal_types`

```
import data_type;
import internal_types;
import logical_type;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `into`

```
        R"#(An FST will read a set of strings on the input tape and generates a set of relations on the output tape. An FST can be thought of as a tra...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `inverter1`

```
    PostingWriterProvider provider = [this](const std::string &term) -> std::shared_ptr<PostingWriter> { return GetOrAddPosting(term); };
    ColumnIn...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `inverter2`

```
    inverter1.InitAnalyzer("standard");
    ColumnInverter inverter2(provider, column_lengths_);
    inverter2.InitAnalyzer("standard");
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `its`

```
        R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphemes....
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `known`

```
        R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphemes....
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `LogicalType`

```
    const size_t num_paragraph = sizeof(paragraphs) / sizeof(char *);
    std::shared_ptr<ColumnVector> column = ColumnVector::Make(std::make_shared<D...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `languages`

```
        R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphemes....
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `letters`

```
        R"#(An FST will read a set of strings on the input tape and generates a set of relations on the output tape. An FST can be thought of as a tra...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;

```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)


## M

### `Make`

```
    const size_t num_paragraph = sizeof(paragraphs) / sizeof(char *);
    std::shared_ptr<ColumnVector> column = ColumnVector::Make(std::make_shared<D...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `MakeVarchar`

```
    for (size_t i = 0; i < num_paragraph; ++i) {
        Value v = Value::MakeVarchar(std::string(paragraphs[i]));
        column->AppendValue(v);
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `Merge`

```

    inverter1.Merge(inverter2);

```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `machine`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `machines`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `make_shared`

```
        }
        std::shared_ptr<PostingWriter> posting = std::make_shared<PostingWriter>(posting_format_, column_lengths_);
        postings_[term] ...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `map`

```
    PostingFormat posting_format_{PostingFormatOption(flag_)};
    std::map<std::string, std::shared_ptr<PostingWriter>> postings_;
    VectorWithLock...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `maps`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `means`

```
        R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphemes....
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `memory`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `more`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `morphemes`

```
        R"#(An FST will read a set of strings on the input tape and generates a set of relations on the output tape. An FST can be thought of as a tra...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `morphological`

```
        R"#(An FST will read a set of strings on the input tape and generates a set of relations on the output tape. An FST can be thought of as a tra...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `nondeterministically`

```
        R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a funct...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `nullptr`

```
        std::shared_ptr<PostingWriter> posting = it->second;
        ASSERT_TRUE(posting != nullptr);
        ASSERT_EQ(posting->GetDF(), expected.doc...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `num_paragraph`

```
    };
    const size_t num_paragraph = sizeof(paragraphs) / sizeof(char *);
    std::shared_ptr<ColumnVector> column = ColumnVector::Make(std::make_s...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)


## O

### `OPTION_FLAG_ALL`

```
protected:
    optionflag_t flag_{OPTION_FLAG_ALL};
    PostingFormat posting_format_{PostingFormatOption(flag_)};
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `of`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `one`

```
        R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a funct...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `optionflag_t`

```
protected:
    optionflag_t flag_{OPTION_FLAG_ALL};
    PostingFormat posting_format_{PostingFormatOption(flag_)};
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `ordinary`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `other`

```
        R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphemes....
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `output`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)


## P

### `PostingFormat`

```
    optionflag_t flag_{OPTION_FLAG_ALL};
    PostingFormat posting_format_{PostingFormatOption(flag_)};
    std::map<std::string, std::shared_ptr<Post...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `PostingFormatOption`

```
    optionflag_t flag_{OPTION_FLAG_ALL};
    PostingFormat posting_format_{PostingFormatOption(flag_)};
    std::map<std::string, std::shared_ptr<Post...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `PostingIterator`

```

        PostingIterator post_iter(flag_);
        post_iter.Init(seg_postings, 0);
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `PostingWriter`

```
    PostingFormat posting_format_{PostingFormatOption(flag_)};
    std::map<std::string, std::shared_ptr<PostingWriter>> postings_;
    VectorWithLock...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `PostingWriterProvider`

```

    PostingWriterProvider provider = [this](const std::string &term) -> std::shared_ptr<PostingWriter> { return GetOrAddPosting(term); };
    ColumnI...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `paragraphs`

```
    // https://en.wikipedia.org/wiki/Finite-state_transducer
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `parsing`

```
        R"#(An FST will read a set of strings on the input tape and generates a set of relations on the output tape. An FST can be thought of as a tra...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `persistence_manager`

```
import :vector_with_lock;
import :persistence_manager;

```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `pos`

```
import :index_defines;
import :posting_writer;
import :posting_list_format;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `pos_t`

```

        pos_t pos = 0;
        pos_t ret_occ = INVALID_POSITION;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `post_iter`

```

        PostingIterator post_iter(flag_);
        post_iter.Init(seg_postings, 0);
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `posting`

```
import :index_defines;
import :posting_writer;
import :posting_list_format;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `posting_format_`

```
    optionflag_t flag_{OPTION_FLAG_ALL};
    PostingFormat posting_format_{PostingFormatOption(flag_)};
    std::map<std::string, std::shared_ptr<Post...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `posting_iterator`

```
import :segment_posting;
import :posting_iterator;
import :vector_with_lock;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `posting_list_format`

```
import :posting_writer;
import :posting_list_format;
import :column_vector;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `posting_writer`

```
import :index_defines;
import :posting_writer;
import :posting_list_format;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `postings_`

```
    PostingFormat posting_format_{PostingFormatOption(flag_)};
    std::map<std::string, std::shared_ptr<PostingWriter>> postings_;
    VectorWithLock...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `precisely`

```
        R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphemes....
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `produce`

```
        R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a funct...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `protected`

```
class ColumnInverterTest : public BaseTest {
protected:
    optionflag_t flag_{OPTION_FLAG_ALL};
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `provider`

```

    PostingWriterProvider provider = [this](const std::string &term) -> std::shared_ptr<PostingWriter> { return GetOrAddPosting(term); };
    ColumnI...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `public`

```

class ColumnInverterTest : public BaseTest {
protected:
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)


## R

### `RowID`

```
        std::string term;
        std::vector<RowID> doc_ids;
        std::vector<u32> tfs;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `read`

```
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminology for Turing machines: an input t...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `recognize`

```
        R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphemes....
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `regular`

```
        R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphemes....
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `reject`

```
        R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a funct...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `relater`

```
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminology for Turing machines: an input t...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `relation`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `relations`

```
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminology for Turing machines: an input t...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `ret_occ`

```
        pos_t pos = 0;
        pos_t ret_occ = INVALID_POSITION;
        do {
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `return`

```
        if (it != postings_.end()) {
            return it->second;
        }
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `SeekDoc`

```
        for (size_t j = 0; j < expected.doc_ids.size(); ++j) {
            doc_id = post_iter.SeekDoc(expected.doc_ids[j]);
            ASSERT_EQ(doc_...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `SeekPosition`

```
        do {
            post_iter.SeekPosition(pos, ret_occ);
            pos = ret_occ + 1;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `SegmentPosting`

```

        std::shared_ptr<std::vector<SegmentPosting>> seg_postings = std::make_shared<std::vector<SegmentPosting>>(1);
        seg_postings->at(0).Ini...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `Sort`

```

    inverter1.Sort();

```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `said`

```
        R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphemes....
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `say`

```
        R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphemes....
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `second`

```
        if (it != postings_.end()) {
            return it->second;
        }
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `seg_postings`

```

        std::shared_ptr<std::vector<SegmentPosting>> seg_postings = std::make_shared<std::vector<SegmentPosting>>(1);
        seg_postings->at(0).Ini...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `segment_posting`

```
import :column_inverter;
import :segment_posting;
import :posting_iterator;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `set`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `sets`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `shared_ptr`

```
    PostingFormat posting_format_{PostingFormatOption(flag_)};
    std::map<std::string, std::shared_ptr<PostingWriter>> postings_;
    VectorWithLock...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `single`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `size`

```
    };
    const size_t num_paragraph = sizeof(paragraphs) / sizeof(char *);
    std::shared_ptr<ColumnVector> column = ColumnVector::Make(std::make_s...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `size_t`

```
    };
    const size_t num_paragraph = sizeof(paragraphs) / sizeof(char *);
    std::shared_ptr<ColumnVector> column = ColumnVector::Make(std::make_s...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `sizeof`

```
    };
    const size_t num_paragraph = sizeof(paragraphs) / sizeof(char *);
    std::shared_ptr<ColumnVector> column = ColumnVector::Make(std::make_s...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `standard`

```
    ColumnInverter inverter1(provider, column_lengths_);
    inverter1.InitAnalyzer("standard");
    ColumnInverter inverter2(provider, column_lengths...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `state`

```
TEST_F(ColumnInverterTest, Invert) {
    // https://en.wikipedia.org/wiki/Finite-state_transducer
    const char *paragraphs[] = {
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `state_transducer`

```
TEST_F(ColumnInverterTest, Invert) {
    // https://en.wikipedia.org/wiki/Finite-state_transducer
    const char *paragraphs[] = {
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `std`

```
    PostingFormat posting_format_{PostingFormatOption(flag_)};
    std::map<std::string, std::shared_ptr<PostingWriter>> postings_;
    VectorWithLock...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `string`

```
    PostingFormat posting_format_{PostingFormatOption(flag_)};
    std::map<std::string, std::shared_ptr<PostingWriter>> postings_;
    VectorWithLock...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `strings`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `struct`

```
public:
    struct ExpectedPosting {
        std::string term;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `symbols`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(ColumnInverterTest, Invert) {
    // https://en.wikipedia.org/wiki/Finite-state_transducer
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `The`

```
        R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphemes....
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `This`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `Turing`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `tape`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `tapes`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `term`

```
    struct ExpectedPosting {
        std::string term;
        std::vector<RowID> doc_ids;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `terminology`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `tfs`

```
        std::vector<RowID> doc_ids;
        std::vector<u32> tfs;
    };
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `than`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `that`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `then`

```
        R"#(An FST will read a set of strings on the input tape and generates a set of relations on the output tape. An FST can be thought of as a tra...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `thought`

```
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminology for Turing machines: an input t...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `transduce`

```
TEST_F(ColumnInverterTest, Invert) {
    // https://en.wikipedia.org/wiki/Finite-state_transducer
    const char *paragraphs[] = {
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `transducer`

```
TEST_F(ColumnInverterTest, Invert) {
    // https://en.wikipedia.org/wiki/Finite-state_transducer
    const char *paragraphs[] = {
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `translate`

```
        R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a funct...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `translator`

```
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminology for Turing machines: an input t...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `two`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `type`

```

import data_type;
import internal_types;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `typically`

```
        R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a funct...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `u32`

```
    std::map<std::string, std::shared_ptr<PostingWriter>> postings_;
    VectorWithLock<u32> column_lengths_;

```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `u64`

```
        std::shared_ptr<std::vector<SegmentPosting>> seg_postings = std::make_shared<std::vector<SegmentPosting>>(1);
        seg_postings->at(0).Init...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)


## V

### `Value`

```
    for (size_t i = 0; i < num_paragraph; ++i) {
        Value v = Value::MakeVarchar(std::string(paragraphs[i]));
        column->AppendValue(v);
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `VectorWithLock`

```
    std::map<std::string, std::shared_ptr<PostingWriter>> postings_;
    VectorWithLock<u32> column_lengths_;

```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :column_inverter;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `vector`

```
import :posting_list_format;
import :column_vector;
import :value;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `vector_with_lock`

```
import :posting_iterator;
import :vector_with_lock;
import :persistence_manager;
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `view`

```
        R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphemes....
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `viewed`

```
        R"#(An automaton can be said to recognize a string if we view the content of its tape as input. In other words, the automaton computes a funct...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `viewing`

```
        R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphemes....
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `views`

```
        R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphemes....
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `which`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `while`

```
    const char *paragraphs[] = {
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminolog...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `wiki`

```
TEST_F(ColumnInverterTest, Invert) {
    // https://en.wikipedia.org/wiki/Finite-state_transducer
    const char *paragraphs[] = {
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `wikipedia`

```
TEST_F(ColumnInverterTest, Invert) {
    // https://en.wikipedia.org/wiki/Finite-state_transducer
    const char *paragraphs[] = {
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `will`

```
        R"#(A finite-state transducer (FST) is a finite-state machine with two memory tapes, following the terminology for Turing machines: an input t...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `words`

```
        R"#(In morphological parsing, an example would be inputting a string of letters into the FST, the FST would then output a string of morphemes....
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `would`

```
        R"#(An FST will read a set of strings on the input tape and generates a set of relations on the output tape. An FST can be thought of as a tra...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
