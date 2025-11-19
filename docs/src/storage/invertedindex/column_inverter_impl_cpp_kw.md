# Keywords Index: column_inverter_impl.cpp

**Source:** `src/storage/invertedindex/column_inverter_impl.cpp`
**Total Keywords:** 301

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `Add`

```

u32 ColumnInverter::AddTerm(StringRef term) {
    const u32 terms_size = terms_.size();
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `AddPosition`

```
        last_doc_payload = i.doc_payload_;
        posting->AddPosition(i.term_pos_);
        // printf(" pos-%u", i.term_pos_);
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `AddTerm`

```

u32 ColumnInverter::AddTerm(StringRef term) {
    const u32 terms_size = terms_.size();
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `Align`

```
template <u32 T>
static u32 Align(u32 unaligned) {
    return (unaligned + T - 1) & (-T);
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `Analyze`

```

void ColumnInverter::InitAnalyzer(const std::string &analyzer_name) {
    auto [analyzer, status] = AnalyzerPool::instance().GetAnalyzer(analyzer_nam...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `AnalyzerPool`

```
void ColumnInverter::InitAnalyzer(const std::string &analyzer_name) {
    auto [analyzer, status] = AnalyzerPool::instance().GetAnalyzer(analyzer_name...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `analyzer`

```
import :column_inverter;
import :analyzer;
import :analyzer_pool;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `analyzer_`

```
import :analyzer;
import :analyzer_pool;
import :string_ref;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `analyzer_name`

```

void ColumnInverter::InitAnalyzer(const std::string &analyzer_name) {
    auto [analyzer, status] = AnalyzerPool::instance().GetAnalyzer(analyzer_nam...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `analyzer_pool`

```
import :analyzer;
import :analyzer_pool;
import :string_ref;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `arpa`

```

#include <arpa/inet.h>
#include <cassert>
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `assert`

```
#include <arpa/inet.h>
#include <cassert>
#include <cstdio>
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `auto`

```
void ColumnInverter::InitAnalyzer(const std::string &analyzer_name) {
    auto [analyzer, status] = AnalyzerPool::instance().GetAnalyzer(analyzer_name...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `BufWriter`

```

void ColumnInverter::SpillSortResults(FILE *spill_file, u64 &tuple_count, std::unique_ptr<BufWriter> &buf_writer) {
    // spill sort results for ext...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `back_inserter`

```
        semas_.reserve(semas_.size() + rhs.semas_.size());
        std::move(rhs.semas_.begin(), rhs.semas_.end(), std::back_inserter(semas_));
      ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `begin`

```

size_t ColumnInverter::InvertColumn(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, u32 begin_doc_id) {
    begin_doc_id_...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `begin_doc_id`

```

size_t ColumnInverter::InvertColumn(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, u32 begin_doc_id) {
    begin_doc_id_...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `begin_doc_id_`

```
size_t ColumnInverter::InvertColumn(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, u32 begin_doc_id) {
    begin_doc_id_ ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `bool`

```

bool ColumnInverter::CompareTermRef::operator()(const u32 lhs, const u32 rhs) const { return std::strcmp(GetTerm(lhs), GetTerm(rhs)) < 0; }

```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `buf`

```
import :logger;
import :buf_writer;
import :profiler;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `buf_writer`

```
import :logger;
import :buf_writer;
import :profiler;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `bytes`

```
        return;
    std::vector<u64> first_four_bytes(term_refs_.size());
    for (u32 i = 0; i < term_refs_.size(); ++i) {
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `ColumnInverter`

```

ColumnInverter::ColumnInverter(PostingWriterProvider posting_writer_provider, VectorWithLock<u32> &column_lengths)
    : posting_writer_provider_(pos...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `ColumnVector`

```

size_t ColumnInverter::InvertColumn(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, u32 begin_doc_id) {
    begin_doc_id_...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `CompareTermRef`

```

bool ColumnInverter::CompareTermRef::operator()(const u32 lhs, const u32 rhs) const { return std::strcmp(GetTerm(lhs), GetTerm(rhs)) < 0; }

```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `Count`

```
//    |           |  |                ||                    ||                          ||                                                       |
// ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `cassert`

```
#include <arpa/inet.h>
#include <cassert>
#include <cstdio>
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `char`

```

    char *buf = &terms_[0] + terms_size;
    memset(buf, 0, 4);
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `clear`

```
    }
    terms_per_doc_.clear();
}
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `cmpres`

```
        const char *term = GetTermFromRef(*term_ref_begin);
        int cmpres = strcmp(last_term, term);
        // assert(cmpres <= 0);
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `column_inverter`

```

module infinity_core:column_inverter.impl;

```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `column_lengths`

```

ColumnInverter::ColumnInverter(PostingWriterProvider posting_writer_provider, VectorWithLock<u32> &column_lengths)
    : posting_writer_provider_(pos...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `column_lengths_`

```
ColumnInverter::ColumnInverter(PostingWriterProvider posting_writer_provider, VectorWithLock<u32> &column_lengths)
    : posting_writer_provider_(post...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `column_vector`

```

size_t ColumnInverter::InvertColumn(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, u32 begin_doc_id) {
    begin_doc_id_...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `const`

```

void ColumnInverter::InitAnalyzer(const std::string &analyzer_name) {
    auto [analyzer, status] = AnalyzerPool::instance().GetAnalyzer(analyzer_nam...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `continue`

```
        if (data.empty()) {
            continue;
        }
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `cstdio`

```
#include <cassert>
#include <cstdio>

```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)


## D

### `Data`

```
//    |           |  |                ||                    ||                          ||                                                       |
// ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `data`

```
    for (size_t i = 0; i < row_count; ++i) {
        std::string data = column_vector->ToString(row_offset + i);
        if (data.empty()) {
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `data_size`

```
    // size of this Run in bytes
    u32 data_size = 0;
    u64 data_size_pos = spill_file_tell;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `data_size_pos`

```
    u32 data_size = 0;
    u64 data_size_pos = spill_file_tell;
    buf_writer->Write((const char *)&data_size, sizeof(u32));
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `data_start_offset`

```

    u64 data_start_offset = spill_file_tell;
    // sorted data
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `default`

```

ColumnInverter::~ColumnInverter() = default;

```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `doc_count_`

```
    begin_doc_id_ = begin_doc_id;
    doc_count_ = row_count;
    std::vector<u32> column_lengths(row_count);
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `doc_id`

```

size_t ColumnInverter::InvertColumn(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, u32 begin_doc_id) {
    begin_doc_id_...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `doc_id_`

```
size_t ColumnInverter::InvertColumn(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, u32 begin_doc_id) {
    begin_doc_id_ ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `doc_payload_`

```
        last_doc_id = i.doc_id_;
        last_doc_payload = i.doc_payload_;
        posting->AddPosition(i.term_pos_);
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `doc_terms`

```
void ColumnInverter::MergePrepare() {
    for (auto &doc_terms : terms_per_doc_) {
        u32 doc_id = doc_terms.first;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `docid_t`

```
        }
        record_length = term.size() + sizeof(docid_t) + sizeof(u32) + sizeof(u16) + 1;

```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)


## E

### `EndDocument`

```
                assert(posting.get() != nullptr);
                posting->EndDocument(last_doc_id, last_doc_payload);
                // printf(" End...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `EndDocument1`

```
                posting->EndDocument(last_doc_id, last_doc_payload);
                // printf(" EndDocument1-%u\n", last_doc_id);
            }
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `EndDocument2`

```
            posting->EndDocument(last_doc_id, last_doc_payload);
            // printf(" EndDocument2-%u\n", last_doc_id);
        }
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `EndDocument3`

```
        posting->EndDocument(last_doc_id, last_doc_payload);
        // printf(" EndDocument3-%u\n", last_doc_id);
    }
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `each`

```
//                   ----------------------------------------------------------------------------------------------------------------------------+
// ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `else`

```
        semas_ = std::move(rhs.semas_);
    } else {
        semas_.reserve(semas_.size() + rhs.semas_.size());
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `emplace_back`

```
            u32 term_ref = AddTerm(term);
            positions_.emplace_back(term_ref, doc_id, it->word_offset_, it->payload_);
        }
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `empty`

```
        std::string data = column_vector->ToString(row_offset + i);
        if (data.empty()) {
            continue;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `end`

```
        auto &terms_once = doc_terms.second;
        for (auto it = terms_once->begin(); it != terms_once->end(); ++it) {
            StringRef term(i...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `external`

```

/// Layout of the input of external sort file
//    +-----------+  +----------------++--------------------++--------------------------++-------------...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)


## F

### `FILE`

```

void ColumnInverter::SpillSortResults(FILE *spill_file, u64 &tuple_count, std::unique_ptr<BufWriter> &buf_writer) {
    // spill sort results for ext...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `First`

```
    auto term_ref_begin(term_refs_.begin());
    uint32_t term_num = 0; // First valid term number
    const char *last_term = GetTermFromRef(*term_re...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `Flush`

```
    }
    buf_writer->Flush();
    // update data size
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `FullRadix`

```

struct FullRadix {
    u64 operator()(const ColumnInverter::PosInfo &p) const { return (static_cast<u64>(p.term_num_) << 32) | p.doc_id_; }
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `find`

```
            posting = posting_writer_provider_(std::string(term.data()));
            if (modified_writers.find(term) == modified_writers.end()) {
   ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `first`

```
    for (auto &doc_terms : terms_per_doc_) {
        u32 doc_id = doc_terms.first;
        auto &terms_once = doc_terms.second;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `first_four`

```
        return;
    std::vector<u64> first_four_bytes(term_refs_.size());
    for (u32 i = 0; i < term_refs_.size(); ++i) {
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `first_four_bytes`

```
        return;
    std::vector<u64> first_four_bytes(term_refs_.size());
    for (u32 i = 0; i < term_refs_.size(); ++i) {
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `fmt`

```
    if (!status.ok()) {
        Status status = Status::UnexpectedError(fmt::format("Invalid analyzer: {}", analyzer_name));
        RecoverableError(...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `format`

```
    if (!status.ok()) {
        Status status = Status::UnexpectedError(fmt::format("Invalid analyzer: {}", analyzer_name));
        RecoverableError(...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `fseek`

```
    data_size = next_start_offset - data_start_offset;
    fseek(spill_file, data_size_pos, SEEK_SET);
    fwrite(&data_size, sizeof(u32), 1, spill_fi...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `ftell`

```
    //}
    size_t spill_file_tell = ftell(spill_file);
    // size of this Run in bytes
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `fully_padded_size`

```
    const u32 unpadded_size = terms_size + 4 + term.size() + 1;
    const u32 fully_padded_size = Align<4>(unpadded_size);
    terms_.resize(fully_pad...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `fwrite`

```
    fseek(spill_file, data_size_pos, SEEK_SET);
    fwrite(&data_size, sizeof(u32), 1, spill_file); // update offset for next spill
    fseek(spill_fi...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)


## G

### `GeneratePosting`

```

MemUsageChange ColumnInverter::GeneratePosting() {
    u32 last_term_num = std::numeric_limits<u32>::max();
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `GetAnalyzer`

```
void ColumnInverter::InitAnalyzer(const std::string &analyzer_name) {
    auto [analyzer, status] = AnalyzerPool::instance().GetAnalyzer(analyzer_name...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `GetSizeChange`

```
        PostingWriter *writer = kv.second;
        ret.Add(writer->GetSizeChange());
    }
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `GetTerm`

```

bool ColumnInverter::CompareTermRef::operator()(const u32 lhs, const u32 rhs) const { return std::strcmp(GetTerm(lhs), GetTerm(rhs)) < 0; }

```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `GetTermFromNum`

```
            }
            term = GetTermFromNum(i.term_num_);
            posting = posting_writer_provider_(std::string(term.data()));
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `GetTermFromRef`

```
    for (u32 i = 0; i < term_refs_.size(); ++i) {
        u64 first_four = ntohl(*reinterpret_cast<const u32 *>(GetTermFromRef(term_refs_[i])));
     ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `GetTermNum`

```
    for (auto &p : positions_) {
        p.term_num_ = GetTermNum(p.term_num_);
    }
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `get`

```
            if (last_doc_id != INVALID_DOCID) {
                assert(posting.get() != nullptr);
                posting->EndDocument(last_doc_id, la...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `group`

```
//                   ----------------------------------------------------------------------------------------------------------------------------+
// ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)


## I

### `INVALID_DOCID`

```
    u32 last_term_num = std::numeric_limits<u32>::max();
    u32 last_doc_id = INVALID_DOCID;
    u16 last_doc_payload = 0;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `InitAnalyzer`

```

void ColumnInverter::InitAnalyzer(const std::string &analyzer_name) {
    auto [analyzer, status] = AnalyzerPool::instance().GetAnalyzer(analyzer_nam...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `Invalid`

```
    if (!status.ok()) {
        Status status = Status::UnexpectedError(fmt::format("Invalid analyzer: {}", analyzer_name));
        RecoverableError(...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `InvertColumn`

```

size_t ColumnInverter::InvertColumn(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, u32 begin_doc_id) {
    begin_doc_id_...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `import`

```

import :column_inverter;
import :analyzer;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `include`

```

#include <arpa/inet.h>
#include <cassert>
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `index_defines`

```
import :radix_sort;
import :index_defines;
import :posting_writer;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `inet`

```

#include <arpa/inet.h>
#include <cassert>
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:column_inverter.impl;

```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:column_inverter.impl;

```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `infinity_exception`

```
import :vector_with_lock;
import :infinity_exception;
import :status;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `initial`

```
    term_refs_.resize(term_num + 1);
    // Replace initial word reference by word number.
    for (auto &p : positions_) {
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `input`

```

/// Layout of the input of external sort file
//    +-----------+  +----------------++--------------------++--------------------------++-------------...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `instance`

```
void ColumnInverter::InitAnalyzer(const std::string &analyzer_name) {
    auto [analyzer, status] = AnalyzerPool::instance().GetAnalyzer(analyzer_name...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `int`

```
    for (u32 i = 0; i < term_refs_.size(); ++i) {
        u64 first_four = ntohl(*reinterpret_cast<const u32 *>(GetTermFromRef(term_refs_[i])));
     ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `inverters`

```

void ColumnInverter::Merge(std::vector<std::shared_ptr<ColumnInverter>> &inverters) {
    assert(!inverters.empty());
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `is_add_`

```
    }
    LOG_TRACE(fmt::format("MemUsageChange : {}, {}", ret.is_add_, ret.mem_));
    return ret;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `LOG_TRACE`

```
    }
    LOG_TRACE(fmt::format("MemUsageChange : {}, {}", ret.is_add_, ret.mem_));
    return ret;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `Layout`

```

/// Layout of the input of external sort file
//    +-----------+  +----------------++--------------------++--------------------------++-------------...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `last_doc_id`

```
    u32 last_term_num = std::numeric_limits<u32>::max();
    u32 last_doc_id = INVALID_DOCID;
    u16 last_doc_payload = 0;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `last_doc_payload`

```
    u32 last_doc_id = INVALID_DOCID;
    u16 last_doc_payload = 0;
    StringRef last_term, term;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `last_term`

```
    uint32_t term_num = 0; // First valid term number
    const char *last_term = GetTermFromRef(*term_ref_begin);
    UpdateTermNum(*term_ref_begin, ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `last_term_num`

```
MemUsageChange ColumnInverter::GeneratePosting() {
    u32 last_term_num = std::numeric_limits<u32>::max();
    u32 last_doc_id = INVALID_DOCID;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `lhs`

```

bool ColumnInverter::CompareTermRef::operator()(const u32 lhs, const u32 rhs) const { return std::strcmp(GetTerm(lhs), GetTerm(rhs)) < 0; }

```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `logger`

```
import :status;
import :logger;
import :buf_writer;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)


## M

### `MemUsageChange`

```

MemUsageChange ColumnInverter::GeneratePosting() {
    u32 last_term_num = std::numeric_limits<u32>::max();
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `Merge`

```

void ColumnInverter::MergePrepare() {
    for (auto &doc_terms : terms_per_doc_) {
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `MergePrepare`

```

void ColumnInverter::MergePrepare() {
    for (auto &doc_terms : terms_per_doc_) {
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `make_unique`

```
size_t ColumnInverter::InvertColumn(u32 doc_id, const std::string &val) {
    auto terms_once_ = std::make_unique<TermList>();
    analyzer_->Analyze(...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `map`

```
    MemUsageChange ret{true, 0};
    std::map<StringRef, PostingWriter *> modified_writers;
    // printf("GeneratePosting() begin begin_doc_id_ %u, d...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `max`

```
MemUsageChange ColumnInverter::GeneratePosting() {
    u32 last_term_num = std::numeric_limits<u32>::max();
    u32 last_doc_id = INVALID_DOCID;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `mem_`

```
    }
    LOG_TRACE(fmt::format("MemUsageChange : {}, {}", ret.is_add_, ret.mem_));
    return ret;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `memcpy`

```
    memset(buf, 0, 4);
    memcpy(buf + 4, term.data(), term.size());
    memset(buf + 4 + term.size(), 0, fully_padded_size - unpadded_size + 1);
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `memset`

```
    char *buf = &terms_[0] + terms_size;
    memset(buf, 0, 4);
    memcpy(buf + 4, term.data(), term.size());
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `merge`

```
    doc_count_ += rhs.doc_count_;
    merged_++;
    if (semas_.empty()) {
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `merged_`

```
    doc_count_ += rhs.doc_count_;
    merged_++;
    if (semas_.empty()) {
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `modified_writers`

```
    MemUsageChange ret{true, 0};
    std::map<StringRef, PostingWriter *> modified_writers;
    // printf("GeneratePosting() begin begin_doc_id_ %u, d...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `move`

```
    }
    analyzer_ = std::move(analyzer);
}
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)


## N

### `Next`

```
//    |           |  |                ||                    ||                          ||                                                       |
// ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `Num`

```
    const char *last_term = GetTermFromRef(*term_ref_begin);
    UpdateTermNum(*term_ref_begin, term_num);
    for (++term_ref_begin; term_ref_begin !...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `next`

```

    // start offset for next spill
    u64 next_start_offset = 0;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `next_start_offset`

```
    // start offset for next spill
    u64 next_start_offset = 0;
    u64 next_start_offset_pos = spill_file_tell;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `next_start_offset_pos`

```
    u64 next_start_offset = 0;
    u64 next_start_offset_pos = spill_file_tell;
    buf_writer->Write((const char *)&next_start_offset, sizeof(u64));
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `nswitched`

```
            }
            // printf("\nswitched-term-%d-<%s>\n", i.term_num_, term.data());
            if (last_term_num != (u32)(-1)) {
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `ntohl`

```
    for (u32 i = 0; i < term_refs_.size(); ++i) {
        u64 first_four = ntohl(*reinterpret_cast<const u32 *>(GetTermFromRef(term_refs_[i])));
     ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `nullptr`

```
    StringRef last_term, term;
    std::shared_ptr<PostingWriter> posting = nullptr;
    MemUsageChange ret{true, 0};
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `num_of_tuples`

```
    // number of tuples
    u32 num_of_tuples = positions_.size();
    tuple_count += num_of_tuples;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `number`

```
    auto term_ref_begin(term_refs_.begin());
    uint32_t term_num = 0; // First valid term number
    const char *last_term = GetTermFromRef(*term_re...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `numeric_limits`

```
MemUsageChange ColumnInverter::GeneratePosting() {
    u32 last_term_num = std::numeric_limits<u32>::max();
    u32 last_doc_id = INVALID_DOCID;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `offset`

```

size_t ColumnInverter::InvertColumn(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, u32 begin_doc_id) {
    begin_doc_id_...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `operator`

```

bool ColumnInverter::CompareTermRef::operator()(const u32 lhs, const u32 rhs) const { return std::strcmp(GetTerm(lhs), GetTerm(rhs)) < 0; }

```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)


## P

### `PosInfo`

```
struct FullRadix {
    u64 operator()(const ColumnInverter::PosInfo &p) const { return (static_cast<u64>(p.term_num_) << 32) | p.doc_id_; }
};
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `Position`

```
        last_doc_payload = i.doc_payload_;
        posting->AddPosition(i.term_pos_);
        // printf(" pos-%u", i.term_pos_);
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `PostingWriter`

```

ColumnInverter::ColumnInverter(PostingWriterProvider posting_writer_provider, VectorWithLock<u32> &column_lengths)
    : posting_writer_provider_(pos...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `PostingWriterProvider`

```

ColumnInverter::ColumnInverter(PostingWriterProvider posting_writer_provider, VectorWithLock<u32> &column_lengths)
    : posting_writer_provider_(pos...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `pair`

```
    size_t term_count = terms_once_->size();
    terms_per_doc_.push_back(std::pair<u32, std::unique_ptr<TermList>>(doc_id, std::move(terms_once_)));
...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `payload_`

```
            u32 term_ref = AddTerm(term);
            positions_.emplace_back(term_ref, doc_id, it->word_offset_, it->payload_);
        }
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `pos`

```
import :index_defines;
import :posting_writer;
import :vector_with_lock;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `positions_`

```
            u32 term_ref = AddTerm(term);
            positions_.emplace_back(term_ref, doc_id, it->word_offset_, it->payload_);
        }
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `posting`

```
import :index_defines;
import :posting_writer;
import :vector_with_lock;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `posting_writer`

```
import :index_defines;
import :posting_writer;
import :vector_with_lock;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `posting_writer_provider`

```

ColumnInverter::ColumnInverter(PostingWriterProvider posting_writer_provider, VectorWithLock<u32> &column_lengths)
    : posting_writer_provider_(pos...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `posting_writer_provider_`

```
ColumnInverter::ColumnInverter(PostingWriterProvider posting_writer_provider, VectorWithLock<u32> &column_lengths)
    : posting_writer_provider_(post...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `printf`

```
    std::map<StringRef, PostingWriter *> modified_writers;
    // printf("GeneratePosting() begin begin_doc_id_ %u, doc_count_ %u, merged_ %u", begin_...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `profiler`

```
import :buf_writer;
import :profiler;

```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `push_back`

```
    size_t term_count = terms_once_->size();
    terms_per_doc_.push_back(std::pair<u32, std::unique_ptr<TermList>>(doc_id, std::move(terms_once_)));
...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)


## R

### `RadixSort`

```
    }
    ShiftBasedRadixSorter<u64, TermRefRadix, CompareTermRef, 24, true>::RadixSort(TermRefRadix(),
                                              ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `RecoverableError`

```
        Status status = Status::UnexpectedError(fmt::format("Invalid analyzer: {}", analyzer_name));
        RecoverableError(status);
    }
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `Replace`

```
    term_refs_.resize(term_num + 1);
    // Replace initial word reference by word number.
    for (auto &p : positions_) {
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `Run`

```
//    |           |  |                ||                    ||                          ||                                                       |
// ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `radix_sort`

```
import :term;
import :radix_sort;
import :index_defines;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `record_length`

```
    StringRef term;
    u32 record_length = 0;
    char str_null = '\0';
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `records`

```
//    |           |  |                ||                    ||                          ||                                                       |
// ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `reference`

```
    term_refs_.resize(term_num + 1);
    // Replace initial word reference by word number.
    for (auto &p : positions_) {
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `reinterpret_cast`

```
    for (u32 i = 0; i < term_refs_.size(); ++i) {
        u64 first_four = ntohl(*reinterpret_cast<const u32 *>(GetTermFromRef(term_refs_[i])));
     ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `resize`

```
    const u32 fully_padded_size = Align<4>(unpadded_size);
    terms_.resize(fully_padded_size);

```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `results`

```
void ColumnInverter::SpillSortResults(FILE *spill_file, u64 &tuple_count, std::unique_ptr<BufWriter> &buf_writer) {
    // spill sort results for exte...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `ret`

```
static u32 Align(u32 unaligned) {
    return (unaligned + T - 1) & (-T);
}
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `return`

```
static u32 Align(u32 unaligned) {
    return (unaligned + T - 1) & (-T);
}
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `rhs`

```

bool ColumnInverter::CompareTermRef::operator()(const u32 lhs, const u32 rhs) const { return std::strcmp(GetTerm(lhs), GetTerm(rhs)) < 0; }

```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `row_count`

```

size_t ColumnInverter::InvertColumn(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, u32 begin_doc_id) {
    begin_doc_id_...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `row_offset`

```

size_t ColumnInverter::InvertColumn(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, u32 begin_doc_id) {
    begin_doc_id_...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)


## S

### `SEEK_SET`

```
    data_size = next_start_offset - data_start_offset;
    fseek(spill_file, data_size_pos, SEEK_SET);
    fwrite(&data_size, sizeof(u32), 1, spill_fi...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `SetBatch`

```
    }
    column_lengths_.SetBatch(begin_doc_id, column_lengths);
    return term_count_sum;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `ShiftBasedRadixSorter`

```
    }
    ShiftBasedRadixSorter<u64, TermRefRadix, CompareTermRef, 24, true>::RadixSort(TermRefRadix(),
                                              ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `Size`

```
        PostingWriter *writer = kv.second;
        ret.Add(writer->GetSizeChange());
    }
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `Sort`

```

void ColumnInverter::SortTerms() {
    if (term_refs_.empty())
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `SortForOfflineDump`

```

void ColumnInverter::SortForOfflineDump() {
    MergePrepare();
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `SortTerms`

```

void ColumnInverter::SortTerms() {
    if (term_refs_.empty())
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `SpillSortResults`

```

void ColumnInverter::SpillSortResults(FILE *spill_file, u64 &tuple_count, std::unique_ptr<BufWriter> &buf_writer) {
    // spill sort results for ext...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `Status`

```
    if (!status.ok()) {
        Status status = Status::UnexpectedError(fmt::format("Invalid analyzer: {}", analyzer_name));
        RecoverableError(...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `StringRef`

```

u32 ColumnInverter::AddTerm(StringRef term) {
    const u32 terms_size = terms_.size();
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `second`

```
        u32 doc_id = doc_terms.first;
        auto &terms_once = doc_terms.second;
        for (auto it = terms_once->begin(); it != terms_once->end()...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `semas_`

```
    merged_++;
    if (semas_.empty()) {
        semas_ = std::move(rhs.semas_);
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `shared_ptr`

```

size_t ColumnInverter::InvertColumn(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, u32 begin_doc_id) {
    begin_doc_id_...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `size`

```

size_t ColumnInverter::InvertColumn(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, u32 begin_doc_id) {
    begin_doc_id_...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `size_t`

```

size_t ColumnInverter::InvertColumn(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, u32 begin_doc_id) {
    begin_doc_id_...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `sizeof`

```
    u64 data_size_pos = spill_file_tell;
    buf_writer->Write((const char *)&data_size, sizeof(u32));
    spill_file_tell += sizeof(u32);
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `sort`

```
import :term;
import :radix_sort;
import :index_defines;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `sorted`

```
    u64 data_start_offset = spill_file_tell;
    // sorted data
    u32 last_term_num = std::numeric_limits<u32>::max();
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `spill`

```

void ColumnInverter::SpillSortResults(FILE *spill_file, u64 &tuple_count, std::unique_ptr<BufWriter> &buf_writer) {
    // spill sort results for ext...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `spill_file`

```

void ColumnInverter::SpillSortResults(FILE *spill_file, u64 &tuple_count, std::unique_ptr<BufWriter> &buf_writer) {
    // spill sort results for ext...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `spill_file_tell`

```
    //}
    size_t spill_file_tell = ftell(spill_file);
    // size of this Run in bytes
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `start`

```

    // start offset for next spill
    u64 next_start_offset = 0;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `static`

```
template <u32 T>
static u32 Align(u32 unaligned) {
    return (unaligned + T - 1) & (-T);
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `static_cast`

```
struct FullRadix {
    u64 operator()(const ColumnInverter::PosInfo &p) const { return (static_cast<u64>(p.term_num_) << 32) | p.doc_id_; }
};
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import :logger;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `std`

```
#include <cassert>
#include <cstdio>

```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `str_null`

```
    u32 record_length = 0;
    char str_null = '\0';
    for (auto &i : positions_) {
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `strcmp`

```

bool ColumnInverter::CompareTermRef::operator()(const u32 lhs, const u32 rhs) const { return std::strcmp(GetTerm(lhs), GetTerm(rhs)) < 0; }

```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `string`

```
import :analyzer_pool;
import :string_ref;
import :term;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `string_ref`

```
import :analyzer_pool;
import :string_ref;
import :term;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `struct`

```

struct TermRefRadix {
    u32 operator()(const u64 v) { return v >> 32; }
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)


## T

### `Tell`

```
    // update data size
    next_start_offset = buf_writer->Tell();
    data_size = next_start_offset - data_start_offset;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `TermList`

```
size_t ColumnInverter::InvertColumn(u32 doc_id, const std::string &val) {
    auto terms_once_ = std::make_unique<TermList>();
    analyzer_->Analyze(...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `TermRefRadix`

```

struct TermRefRadix {
    u32 operator()(const u64 v) { return v >> 32; }
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `ToString`

```
    for (size_t i = 0; i < row_count; ++i) {
        std::string data = column_vector->ToString(row_offset + i);
        if (data.empty()) {
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `template`

```

template <u32 T>
static u32 Align(u32 unaligned) {
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `term`

```
import :string_ref;
import :term;
import :radix_sort;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `term_count`

```
    std::vector<u32> column_lengths(row_count);
    size_t term_count_sum = 0;
    for (size_t i = 0; i < row_count; ++i) {
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `term_count_sum`

```
    std::vector<u32> column_lengths(row_count);
    size_t term_count_sum = 0;
    for (size_t i = 0; i < row_count; ++i) {
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `term_num`

```
    auto term_ref_begin(term_refs_.begin());
    uint32_t term_num = 0; // First valid term number
    const char *last_term = GetTermFromRef(*term_re...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `term_num_`

```
    for (auto &p : positions_) {
        p.term_num_ = GetTermNum(p.term_num_);
    }
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `term_pos_`

```
        last_doc_payload = i.doc_payload_;
        posting->AddPosition(i.term_pos_);
        // printf(" pos-%u", i.term_pos_);
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `term_ref`

```

    u32 term_ref = (terms_size + 4) >> 2;
    term_refs_.push_back(term_ref);
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `term_ref_begin`

```
    }
    auto term_ref_begin(term_refs_.begin());
    uint32_t term_num = 0; // First valid term number
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `term_refs_`

```
    u32 term_ref = (terms_size + 4) >> 2;
    term_refs_.push_back(term_ref);
    return term_ref;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `terms_`

```
size_t ColumnInverter::InvertColumn(u32 doc_id, const std::string &val) {
    auto terms_once_ = std::make_unique<TermList>();
    analyzer_->Analyze(...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `terms_once`

```
size_t ColumnInverter::InvertColumn(u32 doc_id, const std::string &val) {
    auto terms_once_ = std::make_unique<TermList>();
    analyzer_->Analyze(...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `terms_once_`

```
size_t ColumnInverter::InvertColumn(u32 doc_id, const std::string &val) {
    auto terms_once_ = std::make_unique<TermList>();
    analyzer_->Analyze(...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `terms_per_doc_`

```
    size_t term_count = terms_once_->size();
    terms_per_doc_.push_back(std::pair<u32, std::unique_ptr<TermList>>(doc_id, std::move(terms_once_)));
...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `terms_size`

```
u32 ColumnInverter::AddTerm(StringRef term) {
    const u32 terms_size = terms_.size();
    const u32 unpadded_size = terms_size + 4 + term.size() + 1...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `text_`

```
        for (auto it = terms_once->begin(); it != terms_once->end(); ++it) {
            StringRef term(it->text_);
            u32 term_ref = AddTerm...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `true`

```
    }
    ShiftBasedRadixSorter<u64, TermRefRadix, CompareTermRef, 24, true>::RadixSort(TermRefRadix(),
                                              ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `tuple_count`

```

void ColumnInverter::SpillSortResults(FILE *spill_file, u64 &tuple_count, std::unique_ptr<BufWriter> &buf_writer) {
    // spill sort results for ext...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `tuples`

```

    // number of tuples
    u32 num_of_tuples = positions_.size();
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)


## U

### `UnexpectedError`

```
    if (!status.ok()) {
        Status status = Status::UnexpectedError(fmt::format("Invalid analyzer: {}", analyzer_name));
        RecoverableError(...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `UpdateTermNum`

```
    const char *last_term = GetTermFromRef(*term_ref_begin);
    UpdateTermNum(*term_ref_begin, term_num);
    for (++term_ref_begin; term_ref_begin !...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `u16`

```
    u32 last_doc_id = INVALID_DOCID;
    u16 last_doc_payload = 0;
    StringRef last_term, term;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `u32`

```

template <u32 T>
static u32 Align(u32 unaligned) {
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `u64`

```
struct TermRefRadix {
    u32 operator()(const u64 v) { return v >> 32; }
};
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `uint32_t`

```
    auto term_ref_begin(term_refs_.begin());
    uint32_t term_num = 0; // First valid term number
    const char *last_term = GetTermFromRef(*term_re...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `unaligned`

```
template <u32 T>
static u32 Align(u32 unaligned) {
    return (unaligned + T - 1) & (-T);
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `unique_ptr`

```
    size_t term_count = terms_once_->size();
    terms_per_doc_.push_back(std::pair<u32, std::unique_ptr<TermList>>(doc_id, std::move(terms_once_)));
...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `unpadded_size`

```
    const u32 terms_size = terms_.size();
    const u32 unpadded_size = terms_size + 4 + term.size() + 1;
    const u32 fully_padded_size = Align<4>(u...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `update`

```
    buf_writer->Flush();
    // update data size
    next_start_offset = buf_writer->Tell();
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)


## V

### `VectorWithLock`

```

ColumnInverter::ColumnInverter(PostingWriterProvider posting_writer_provider, VectorWithLock<u32> &column_lengths)
    : posting_writer_provider_(pos...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `val`

```
    if (!status.ok()) {
        Status status = Status::UnexpectedError(fmt::format("Invalid analyzer: {}", analyzer_name));
        RecoverableError(...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `valid`

```
    if (!status.ok()) {
        Status status = Status::UnexpectedError(fmt::format("Invalid analyzer: {}", analyzer_name));
        RecoverableError(...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `vector`

```
import :posting_writer;
import :vector_with_lock;
import :infinity_exception;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `vector_with_lock`

```
import :posting_writer;
import :vector_with_lock;
import :infinity_exception;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `void`

```

void ColumnInverter::InitAnalyzer(const std::string &analyzer_name) {
    auto [analyzer, status] = AnalyzerPool::instance().GetAnalyzer(analyzer_nam...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `Write`

```

ColumnInverter::ColumnInverter(PostingWriterProvider posting_writer_provider, VectorWithLock<u32> &column_lengths)
    : posting_writer_provider_(pos...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `within`

```
//    |   Count   |  |  Size of A Run ||   Num of records   ||   Position of Next Run   ||             Data of a Run                             |
// ...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `word`

```
            u32 term_ref = AddTerm(term);
            positions_.emplace_back(term_ref, doc_id, it->word_offset_, it->payload_);
        }
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `word_offset_`

```
            u32 term_ref = AddTerm(term);
            positions_.emplace_back(term_ref, doc_id, it->word_offset_, it->payload_);
        }
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `writer`

```
import :index_defines;
import :posting_writer;
import :vector_with_lock;
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
