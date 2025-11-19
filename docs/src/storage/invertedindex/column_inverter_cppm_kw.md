# Keywords Index: column_inverter.cppm

**Source:** `src/storage/invertedindex/column_inverter.cppm`
**Total Keywords:** 165

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `AddSema`

```

    void AddSema(std::binary_semaphore *sema) { semas_.push_back(sema); }

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `AddTerm`

```

    u32 AddTerm(StringRef term);

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `Analyzer`

```

    void InitAnalyzer(const std::string &analyzer);

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `analyzer`

```

import :analyzer;
import :column_vector;
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `analyzer_`

```

    std::unique_ptr<Analyzer> analyzer_{nullptr};
    u32 begin_doc_id_{0};
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_inverter_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `BufWriter`

```

    void SpillSortResults(FILE *spill_file, u64 &tuple_count, std::unique_ptr<BufWriter> &buf_writer);

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `begin_doc_id`

```

    size_t InvertColumn(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, u32 begin_doc_id);

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `begin_doc_id_`

```
    std::unique_ptr<Analyzer> analyzer_{nullptr};
    u32 begin_doc_id_{0};
    u32 doc_count_{0};
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `binary_semaphore`

```

    void AddSema(std::binary_semaphore *sema) { semas_.push_back(sema); }

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `bool`

```

        bool operator<(const PosInfo &rhs) const {
            if (term_num_ != rhs.term_num_) {
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `buf_writer`

```
import :vector_with_lock;
import :buf_writer;
import :mem_usage_change;
```

[↑ Back to docs](column_inverter_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `ColumnInverter`

```

export class ColumnInverter {
public:
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `ColumnVector`

```

    size_t InvertColumn(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, u32 begin_doc_id);

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `CompareTermRef`

```

    struct CompareTermRef {
        const char *const term_buffer_;
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `char`

```
private:
    using TermBuffer = std::vector<char>;
    using PosInfoVec = std::vector<PosInfo>;
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `class`

```

export class ColumnInverter {
public:
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `column_inverter`

```

export module infinity_core:column_inverter;

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `column_lengths`

```
public:
    ColumnInverter(PostingWriterProvider posting_writer_provider, VectorWithLock<u32> &column_lengths);
    ColumnInverter(const ColumnInverte...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `column_lengths_`

```
    PostingWriterProvider posting_writer_provider_{};
    VectorWithLock<u32> &column_lengths_;
    std::vector<std::binary_semaphore *> semas_{};
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `column_vector`

```
import :analyzer;
import :column_vector;
import :term;
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `const`

```
    ColumnInverter(PostingWriterProvider posting_writer_provider, VectorWithLock<u32> &column_lengths);
    ColumnInverter(const ColumnInverter &) = d...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_inverter_cppm_docs.md)


## D

### `delete`

```
    ColumnInverter(PostingWriterProvider posting_writer_provider, VectorWithLock<u32> &column_lengths);
    ColumnInverter(const ColumnInverter &) = d...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `doc_count_`

```

    u32 GetDocCount() { return doc_count_; }

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `doc_id`

```

    size_t InvertColumn(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, u32 begin_doc_id);

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `doc_id_`

```
        u32 term_num_{0};
        u32 doc_id_{0};
        u32 term_pos_{0};
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `doc_payload_`

```
        u32 term_pos_{0};
        u16 doc_payload_{0};

```

[↑ Back to docs](column_inverter_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `export`

```

export module infinity_core:column_inverter;

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_cppm_docs.md)


## F

### `FILE`

```

    void SpillSortResults(FILE *spill_file, u64 &tuple_count, std::unique_ptr<BufWriter> &buf_writer);

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_inverter_cppm_docs.md)


## G

### `GeneratePosting`

```

    MemUsageChange GeneratePosting();

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `GetDocCount`

```

    u32 GetDocCount() { return doc_count_; }

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `GetMerged`

```

    u32 GetMerged() { return merged_; }

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `GetTerm`

```

        const char *GetTerm(u32 term_ref) const { return &term_buffer_[term_ref << 2]; }

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `GetTermFromNum`

```

    const char *GetTermFromNum(u32 term_num) const { return GetTermFromRef(term_refs_[term_num]); }

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `GetTermFromRef`

```

    const char *GetTermFromRef(u32 term_ref) const { return &terms_[term_ref << 2]; }

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `GetTermNum`

```

    u32 GetTermNum(u32 term_ref) const {
        const char *p = &terms_[(term_ref - 1) << 2];
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_inverter_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_inverter_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `InitAnalyzer`

```

    void InitAnalyzer(const std::string &analyzer);

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `InvertColumn`

```

    size_t InvertColumn(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, u32 begin_doc_id);

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `import`

```

import :analyzer;
import :column_vector;
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `infinity`

```

export module infinity_core:column_inverter;

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:column_inverter;

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `inverters`

```

    static void Merge(std::vector<std::shared_ptr<ColumnInverter>> &inverters);

```

[↑ Back to docs](column_inverter_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `lhs`

```

        bool operator()(const u32 lhs, const u32 rhs) const;
    };
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_inverter_cppm_docs.md)


## M

### `MemUsageChange`

```

    MemUsageChange GeneratePosting();

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `Merge`

```

    void MergePrepare();

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `MergePrepare`

```

    void MergePrepare();

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `mem_usage_change`

```
import :buf_writer;
import :mem_usage_change;

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `merged_`

```

    u32 GetMerged() { return merged_; }

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `module`

```

export module infinity_core:column_inverter;

```

[↑ Back to docs](column_inverter_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `nullptr`

```

    std::unique_ptr<Analyzer> analyzer_{nullptr};
    u32 begin_doc_id_{0};
```

[↑ Back to docs](column_inverter_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `operator`

```
    ColumnInverter(const ColumnInverter &&) = delete;
    ColumnInverter &operator=(const ColumnInverter &) = delete;
    ColumnInverter &operator=(co...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_inverter_cppm_docs.md)


## P

### `PosInfo`

```

    struct PosInfo {
        u32 term_num_{0};
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `PosInfoVec`

```
    using TermBuffer = std::vector<char>;
    using PosInfoVec = std::vector<PosInfo>;
    using U32Vec = std::vector<u32>;
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `PostingWriterProvider`

```
public:
    ColumnInverter(PostingWriterProvider posting_writer_provider, VectorWithLock<u32> &column_lengths);
    ColumnInverter(const ColumnInverte...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `pair`

```
    U32Vec term_refs_;
    std::vector<std::pair<u32, std::unique_ptr<TermList>>> terms_per_doc_;
    PostingWriterProvider posting_writer_provider_{}...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `positions_`

```
    TermBuffer terms_;
    PosInfoVec positions_;
    U32Vec term_refs_;
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `posting_writer`

```
import :string_ref;
import :posting_writer;
import :vector_with_lock;
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `posting_writer_provider`

```
public:
    ColumnInverter(PostingWriterProvider posting_writer_provider, VectorWithLock<u32> &column_lengths);
    ColumnInverter(const ColumnInverte...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `posting_writer_provider_`

```
    std::vector<std::pair<u32, std::unique_ptr<TermList>>> terms_per_doc_;
    PostingWriterProvider posting_writer_provider_{};
    VectorWithLock<u3...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `private`

```

private:
    using TermBuffer = std::vector<char>;
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `public`

```
export class ColumnInverter {
public:
    ColumnInverter(PostingWriterProvider posting_writer_provider, VectorWithLock<u32> &column_lengths);
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `push_back`

```

    void AddSema(std::binary_semaphore *sema) { semas_.push_back(sema); }

```

[↑ Back to docs](column_inverter_cppm_docs.md)


## R

### `reinterpret_cast`

```
        const char *p = &terms_[(term_ref - 1) << 2];
        return *reinterpret_cast<const u32 *>(p);
    }
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `return`

```

    u32 GetDocCount() { return doc_count_; }

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `rhs`

```

    void Merge(ColumnInverter &rhs);

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `row_count`

```

    size_t InvertColumn(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, u32 begin_doc_id);

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `row_offset`

```

    size_t InvertColumn(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, u32 begin_doc_id);

```

[↑ Back to docs](column_inverter_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `Sort`

```

    void SortForOfflineDump();

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `SortForOfflineDump`

```

    void SortForOfflineDump();

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `SortTerms`

```

    void SortTerms();

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `SpillSortResults`

```

    void SpillSortResults(FILE *spill_file, u64 &tuple_count, std::unique_ptr<BufWriter> &buf_writer);

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `StringRef`

```

    u32 AddTerm(StringRef term);

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `sema`

```

    void AddSema(std::binary_semaphore *sema) { semas_.push_back(sema); }

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `semas`

```

    void AddSema(std::binary_semaphore *sema) { semas_.push_back(sema); }

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `semas_`

```

    void AddSema(std::binary_semaphore *sema) { semas_.push_back(sema); }

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `shared_ptr`

```

    size_t InvertColumn(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, u32 begin_doc_id);

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `size_t`

```

    size_t InvertColumn(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count, u32 begin_doc_id);

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `spill_file`

```

    void SpillSortResults(FILE *spill_file, u64 &tuple_count, std::unique_ptr<BufWriter> &buf_writer);

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `static`

```

    static void Merge(std::vector<std::shared_ptr<ColumnInverter>> &inverters);

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `string`

```
import :term;
import :string_ref;
import :posting_writer;
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `string_ref`

```
import :term;
import :string_ref;
import :posting_writer;
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `struct`

```

    struct PosInfo {
        u32 term_num_{0};
```

[↑ Back to docs](column_inverter_cppm_docs.md)


## T

### `TermBuffer`

```
private:
    using TermBuffer = std::vector<char>;
    using PosInfoVec = std::vector<PosInfo>;
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `TermList`

```
    U32Vec term_refs_;
    std::vector<std::pair<u32, std::unique_ptr<TermList>>> terms_per_doc_;
    PostingWriterProvider posting_writer_provider_{}...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `term`

```
import :column_vector;
import :term;
import :string_ref;
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `term_buffer`

```
    struct CompareTermRef {
        const char *const term_buffer_;

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `term_buffer_`

```
    struct CompareTermRef {
        const char *const term_buffer_;

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `term_num`

```
    struct PosInfo {
        u32 term_num_{0};
        u32 doc_id_{0};
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `term_num_`

```
    struct PosInfo {
        u32 term_num_{0};
        u32 doc_id_{0};
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `term_pos_`

```
        u32 doc_id_{0};
        u32 term_pos_{0};
        u16 doc_payload_{0};
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `term_ref`

```

        const char *GetTerm(u32 term_ref) const { return &term_buffer_[term_ref << 2]; }

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `term_refs_`

```

    const char *GetTermFromNum(u32 term_num) const { return GetTermFromRef(term_refs_[term_num]); }

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `terms_`

```

    const char *GetTermFromRef(u32 term_ref) const { return &terms_[term_ref << 2]; }

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `terms_per_doc_`

```
    U32Vec term_refs_;
    std::vector<std::pair<u32, std::unique_ptr<TermList>>> terms_per_doc_;
    PostingWriterProvider posting_writer_provider_{}...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `tuple_count`

```

    void SpillSortResults(FILE *spill_file, u64 &tuple_count, std::unique_ptr<BufWriter> &buf_writer);

```

[↑ Back to docs](column_inverter_cppm_docs.md)


## U

### `U32Vec`

```
    using PosInfoVec = std::vector<PosInfo>;
    using U32Vec = std::vector<u32>;

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `UpdateTermNum`

```

    void UpdateTermNum(u32 term_ref, u32 term_num) {
        char *p = &terms_[(term_ref - 1) << 2];
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `u16`

```
        u32 term_pos_{0};
        u16 doc_payload_{0};

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `u32`

```
public:
    ColumnInverter(PostingWriterProvider posting_writer_provider, VectorWithLock<u32> &column_lengths);
    ColumnInverter(const ColumnInverte...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `u64`

```

    void SpillSortResults(FILE *spill_file, u64 &tuple_count, std::unique_ptr<BufWriter> &buf_writer);

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `unique_ptr`

```

    void SpillSortResults(FILE *spill_file, u64 &tuple_count, std::unique_ptr<BufWriter> &buf_writer);

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `using`

```
private:
    using TermBuffer = std::vector<char>;
    using PosInfoVec = std::vector<PosInfo>;
```

[↑ Back to docs](column_inverter_cppm_docs.md)


## V

### `VectorWithLock`

```
public:
    ColumnInverter(PostingWriterProvider posting_writer_provider, VectorWithLock<u32> &column_lengths);
    ColumnInverter(const ColumnInverte...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `val`

```

    size_t InvertColumn(u32 doc_id, const std::string &val);

```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `vector`

```
import :analyzer;
import :column_vector;
import :term;
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `vector_with_lock`

```
import :posting_writer;
import :vector_with_lock;
import :buf_writer;
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `void`

```

    void InitAnalyzer(const std::string &analyzer);

```

[↑ Back to docs](column_inverter_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_inverter_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_inverter_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_inverter_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
