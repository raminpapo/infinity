# Keywords Index: inmem_segment_reader_impl.cpp

**Source:** `src/storage/invertedindex/inmem_segment_reader_impl.cpp`
**Total Keywords:** 105

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `base_row_id_`

```
    : IndexSegmentReader(segment_id, std::numeric_limits<ChunkID>::max()), posting_table_(memory_indexer->GetPostingTable()),
      base_row_id_(memor...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `bool`

```

bool InMemIndexSegmentReader::GetSegmentPosting(const std::string &term, SegmentPosting &seg_posting, bool fetch_position) const {
    std::shared_pt...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `ChunkID`

```
InMemIndexSegmentReader::InMemIndexSegmentReader(SegmentID segment_id, MemoryIndexer *memory_indexer)
    : IndexSegmentReader(segment_id, std::numeri...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `const`

```

bool InMemIndexSegmentReader::GetSegmentPosting(const std::string &term, SegmentPosting &seg_posting, bool fetch_position) const {
    std::shared_pt...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `doc_freq_`

```
        LOG_TRACE(
            fmt::format("InMemIndexSegmentReader::GetSegmentPosting term: {}, term_meta.doc_freq_: {}", term, seg_posting.GetTermMe...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)


## F

### `false`

```
    }
    return false;
}
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `fetch_position`

```

bool InMemIndexSegmentReader::GetSegmentPosting(const std::string &term, SegmentPosting &seg_posting, bool fetch_position) const {
    std::shared_pt...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `fmt`

```
        LOG_TRACE(
            fmt::format("InMemIndexSegmentReader::GetSegmentPosting term: {}, term_meta.doc_freq_: {}", term, seg_posting.GetTermMe...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `format`

```
        LOG_TRACE(
            fmt::format("InMemIndexSegmentReader::GetSegmentPosting term: {}, term_meta.doc_freq_: {}", term, seg_posting.GetTermMe...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `found`

```
    std::shared_ptr<PostingWriter> writer;
    bool found = posting_table_->store_.Get(term, writer);
    if (found) {
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)


## G

### `Get`

```
InMemIndexSegmentReader::InMemIndexSegmentReader(SegmentID segment_id, MemoryIndexer *memory_indexer)
    : IndexSegmentReader(segment_id, std::numeri...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `GetBeginRowID`

```
    : IndexSegmentReader(segment_id, std::numeric_limits<ChunkID>::max()), posting_table_(memory_indexer->GetPostingTable()),
      base_row_id_(memor...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `GetPostingTable`

```
InMemIndexSegmentReader::InMemIndexSegmentReader(SegmentID segment_id, MemoryIndexer *memory_indexer)
    : IndexSegmentReader(segment_id, std::numeri...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `GetSegmentPosting`

```

bool InMemIndexSegmentReader::GetSegmentPosting(const std::string &term, SegmentPosting &seg_posting, bool fetch_position) const {
    std::shared_pt...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `GetTermMeta`

```
        LOG_TRACE(
            fmt::format("InMemIndexSegmentReader::GetSegmentPosting term: {}, term_meta.doc_freq_: {}", term, seg_posting.GetTermMe...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)


## I

### `InMemIndexSegmentReader`

```
namespace infinity {
InMemIndexSegmentReader::InMemIndexSegmentReader(SegmentID segment_id, MemoryIndexer *memory_indexer)
    : IndexSegmentReader(se...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `IndexSegmentReader`

```
namespace infinity {
InMemIndexSegmentReader::InMemIndexSegmentReader(SegmentID segment_id, MemoryIndexer *memory_indexer)
    : IndexSegmentReader(se...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `Init`

```
    if (found) {
        seg_posting.Init(base_row_id_, writer);
        LOG_TRACE(
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `import`

```

import :inmem_index_segment_reader;
import :segment_posting;
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `index_defines`

```
import :index_segment_reader;
import :index_defines;
import :posting_writer;
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `index_segment_reader`

```

module infinity_core:inmem_index_segment_reader.impl;

```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:inmem_index_segment_reader.impl;

```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:inmem_index_segment_reader.impl;

```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `inmem_index_segment_reader`

```

module infinity_core:inmem_index_segment_reader.impl;

```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `LOG_TRACE`

```
        seg_posting.Init(base_row_id_, writer);
        LOG_TRACE(
            fmt::format("InMemIndexSegmentReader::GetSegmentPosting term: {}, term_...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.module;

```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)


## M

### `MemoryIndexer`

```
namespace infinity {
InMemIndexSegmentReader::InMemIndexSegmentReader(SegmentID segment_id, MemoryIndexer *memory_indexer)
    : IndexSegmentReader(se...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `max`

```
InMemIndexSegmentReader::InMemIndexSegmentReader(SegmentID segment_id, MemoryIndexer *memory_indexer)
    : IndexSegmentReader(segment_id, std::numeri...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `memory_indexer`

```
import :posting_writer;
import :memory_indexer;
import third_party;
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `module`

```
// See the License for the specific language governing permissions and
// limitations under the License.module;

```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {
InMemIndexSegmentReader::InMemIndexSegmentReader(SegmentID segment_id, MemoryIndexer *memory_indexer)
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `numeric_limits`

```
InMemIndexSegmentReader::InMemIndexSegmentReader(SegmentID segment_id, MemoryIndexer *memory_indexer)
    : IndexSegmentReader(segment_id, std::numeri...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)


## P

### `PostingWriter`

```
bool InMemIndexSegmentReader::GetSegmentPosting(const std::string &term, SegmentPosting &seg_posting, bool fetch_position) const {
    std::shared_ptr...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `posting_table_`

```
InMemIndexSegmentReader::InMemIndexSegmentReader(SegmentID segment_id, MemoryIndexer *memory_indexer)
    : IndexSegmentReader(segment_id, std::numeri...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `posting_writer`

```
import :index_defines;
import :posting_writer;
import :memory_indexer;
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `return`

```
            fmt::format("InMemIndexSegmentReader::GetSegmentPosting term: {}, term_meta.doc_freq_: {}", term, seg_posting.GetTermMeta().doc_freq_));
 ...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `SegmentID`

```
namespace infinity {
InMemIndexSegmentReader::InMemIndexSegmentReader(SegmentID segment_id, MemoryIndexer *memory_indexer)
    : IndexSegmentReader(se...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `SegmentPosting`

```

bool InMemIndexSegmentReader::GetSegmentPosting(const std::string &term, SegmentPosting &seg_posting, bool fetch_position) const {
    std::shared_pt...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `seg_posting`

```

bool InMemIndexSegmentReader::GetSegmentPosting(const std::string &term, SegmentPosting &seg_posting, bool fetch_position) const {
    std::shared_pt...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `segment_id`

```
namespace infinity {
InMemIndexSegmentReader::InMemIndexSegmentReader(SegmentID segment_id, MemoryIndexer *memory_indexer)
    : IndexSegmentReader(se...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `segment_posting`

```
import :inmem_index_segment_reader;
import :segment_posting;
import :index_segment_reader;
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `shared_ptr`

```
bool InMemIndexSegmentReader::GetSegmentPosting(const std::string &term, SegmentPosting &seg_posting, bool fetch_position) const {
    std::shared_ptr...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `std`

```
InMemIndexSegmentReader::InMemIndexSegmentReader(SegmentID segment_id, MemoryIndexer *memory_indexer)
    : IndexSegmentReader(segment_id, std::numeri...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `store_`

```
    std::shared_ptr<PostingWriter> writer;
    bool found = posting_table_->store_.Get(term, writer);
    if (found) {
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `string`

```

bool InMemIndexSegmentReader::GetSegmentPosting(const std::string &term, SegmentPosting &seg_posting, bool fetch_position) const {
    std::shared_pt...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)


## T

### `term`

```

bool InMemIndexSegmentReader::GetSegmentPosting(const std::string &term, SegmentPosting &seg_posting, bool fetch_position) const {
    std::shared_pt...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `term_meta`

```
        LOG_TRACE(
            fmt::format("InMemIndexSegmentReader::GetSegmentPosting term: {}, term_meta.doc_freq_: {}", term, seg_posting.GetTermMe...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `third_party`

```
import :memory_indexer;
import third_party;

```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `true`

```
            fmt::format("InMemIndexSegmentReader::GetSegmentPosting term: {}, term_meta.doc_freq_: {}", term, seg_posting.GetTermMeta().doc_freq_));
 ...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `writer`

```
import :index_defines;
import :posting_writer;
import :memory_indexer;
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](inmem_segment_reader_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
