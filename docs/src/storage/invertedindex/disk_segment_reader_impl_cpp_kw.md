# Keywords Index: disk_segment_reader_impl.cpp

**Source:** `src/storage/invertedindex/disk_segment_reader_impl.cpp`
**Total Keywords:** 182

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `append`

```
    posting_file_ = path_str;
    posting_file_.append(POSTING_SUFFIX);
    std::string posting_file = posting_file_;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `assert`

```

#include <cassert>
#include <sys/mman.h>
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `ByteSlice`

```
    u64 file_length = fetch_position ? (term_meta.pos_end_ - term_meta.doc_start_) : (term_meta.pos_start_ - term_meta.doc_start_);
    ByteSlice *sli...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `ByteSliceList`

```
    ByteSlice *slice = ByteSlice::NewSlice(data_ptr_ + term_meta.doc_start_, file_length);
    std::shared_ptr<ByteSliceList> byte_slice_list = std::m...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `base_name`

```
                                               const std::string &index_dir,
                                               const std::string &base_na...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `base_row_id`

```
                                               const std::string &base_name,
                                               RowID base_row_id,
       ...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `base_row_id_`

```
                                               optionflag_t flag)
    : IndexSegmentReader(segment_id, chunk_id), base_row_id_(base_row_id) {
    std:...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `bool`

```

bool DiskIndexSegmentReader::GetSegmentPosting(const std::string &term, SegmentPosting &seg_posting, bool fetch_position) const {
    TermMeta term_m...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `byte_slice`

```
import :term_meta;
import :byte_slice;
import :posting_list_format;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `byte_slice_list`

```
    ByteSlice *slice = ByteSlice::NewSlice(data_ptr_ + term_meta.doc_start_, file_length);
    std::shared_ptr<ByteSliceList> byte_slice_list = std::m...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `byte_slice_reader`

```
import :posting_list_format;
import :byte_slice_reader;
import :infinity_exception;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `ChunkID`

```
DiskIndexSegmentReader::DiskIndexSegmentReader(SegmentID segment_id,
                                               ChunkID chunk_id,
                ...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>
#include <sys/mman.h>
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `chunk_id`

```
DiskIndexSegmentReader::DiskIndexSegmentReader(SegmentID segment_id,
                                               ChunkID chunk_id,
                ...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `config`

```
    : IndexSegmentReader(segment_id, chunk_id), base_row_id_(base_row_id) {
    std::filesystem::path path = std::filesystem::path(InfinityContext::in...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `const`

```
                                               ChunkID chunk_id,
                                               const std::string &index_dir,
        ...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)


## D

### `DICT_SUFFIX`

```
    dict_file_ = path_str;
    dict_file_.append(DICT_SUFFIX);
    std::string dict_file = dict_file_;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `DataDir`

```
    : IndexSegmentReader(segment_id, chunk_id), base_row_id_(base_row_id) {
    std::filesystem::path path = std::filesystem::path(InfinityContext::in...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `DictionaryReader`

```
    }
    dict_reader_ = std::make_shared<DictionaryReader>(dict_file, PostingFormatOption(flag));
}
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `DiskIndexSegmentReader`

```

DiskIndexSegmentReader::DiskIndexSegmentReader(SegmentID segment_id,
                                               ChunkID chunk_id,
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `data_len_`

```
    }
    i32 rc = VirtualStore::MmapFile(posting_file, data_ptr_, data_len_);
    assert(rc == 0);
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `data_ptr_`

```
    }
    i32 rc = VirtualStore::MmapFile(posting_file, data_ptr_, data_len_);
    assert(rc == 0);
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `dict_file`

```

    dict_file_ = path_str;
    dict_file_.append(DICT_SUFFIX);
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `dict_file_`

```

    dict_file_ = path_str;
    dict_file_.append(DICT_SUFFIX);
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `dict_reader`

```
import :file_reader;
import :dict_reader;
import :term_meta;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `dict_reader_`

```
    }
    dict_reader_ = std::make_shared<DictionaryReader>(dict_file, PostingFormatOption(flag));
}
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `disk_index_segment_reader`

```

module infinity_core:disk_index_segment_reader.impl;

```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `doc_freq_`

```
    }
    LOG_TRACE(fmt::format("DiskIndexSegmentReader::GetSegmentPosting term: {}, term_meta.doc_freq_: {}", term, term_meta.doc_freq_));
    u64 fi...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `doc_start_`

```
    LOG_TRACE(fmt::format("DiskIndexSegmentReader::GetSegmentPosting term: {}, term_meta.doc_freq_: {}", term, term_meta.doc_freq_));
    u64 file_len...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)


## E

### `Empty`

```
        if (!obj_addr.Valid()) {
            // Empty posting
            return;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `empty`

```
    }
    if (posting_file.empty() || std::filesystem::file_size(posting_file) == 0) {
        // Empty posting
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)


## F

### `false`

```
    if (!dict_reader_.get() || !dict_reader_->Lookup(term, term_meta)) {
        return false;
    }
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `fetch_position`

```

bool DiskIndexSegmentReader::GetSegmentPosting(const std::string &term, SegmentPosting &seg_posting, bool fetch_position) const {
    TermMeta term_m...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `file_length`

```
    LOG_TRACE(fmt::format("DiskIndexSegmentReader::GetSegmentPosting term: {}, term_meta.doc_freq_: {}", term, term_meta.doc_freq_));
    u64 file_len...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `file_reader`

```
import :index_segment_reader;
import :file_reader;
import :dict_reader;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `file_size`

```
    }
    if (posting_file.empty() || std::filesystem::file_size(posting_file) == 0) {
        // Empty posting
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `filesystem`

```
    : IndexSegmentReader(segment_id, chunk_id), base_row_id_(base_row_id) {
    std::filesystem::path path = std::filesystem::path(InfinityContext::in...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `flag`

```
                                               RowID base_row_id,
                                               optionflag_t flag)
    : IndexSegment...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `fmt`

```
        PersistReadResult result = pm->GetObjCache(posting_file);
        LOG_DEBUG(fmt::format("DiskIndexSegmentReader pm->GetObjCache(posting_file) ...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `format`

```
import :byte_slice;
import :posting_list_format;
import :byte_slice_reader;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)


## G

### `GetObjCache`

```
        PersistResultHandler handler(pm);
        PersistReadResult result = pm->GetObjCache(posting_file);
        LOG_DEBUG(fmt::format("DiskIndexSe...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `GetObjPath`

```
        }
        posting_file_obj_ = pm->GetObjPath(obj_addr.obj_key_);
        posting_file = posting_file_obj_;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `GetSegmentPosting`

```

bool DiskIndexSegmentReader::GetSegmentPosting(const std::string &term, SegmentPosting &seg_posting, bool fetch_position) const {
    TermMeta term_m...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `get`

```
    TermMeta term_meta;
    if (!dict_reader_.get() || !dict_reader_->Lookup(term, term_meta)) {
        return false;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)


## H

### `HandleReadResult`

```
        LOG_DEBUG(fmt::format("DiskIndexSegmentReader pm->GetObjCache(posting_file) {}", posting_file));
        const ObjAddr &obj_addr = handler.Han...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `HandleWriteResult`

```
        LOG_DEBUG(fmt::format("~DiskIndexSegmentReader pm->PutObjCache(posting_file) {}", posting_file_));
        handler.HandleWriteResult(res1);
  ...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `handler`

```
import :infinity_context;
import :persist_result_handler;
import :virtual_store;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `IndexSegmentReader`

```

DiskIndexSegmentReader::DiskIndexSegmentReader(SegmentID segment_id,
                                               ChunkID chunk_id,
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `InfinityContext`

```
    : IndexSegmentReader(segment_id, chunk_id), base_row_id_(base_row_id) {
    std::filesystem::path path = std::filesystem::path(InfinityContext::in...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `Init`

```
    std::shared_ptr<ByteSliceList> byte_slice_list = std::make_shared<ByteSliceList>(slice);
    seg_posting.Init(std::move(byte_slice_list), base_row...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `i32`

```
    }
    i32 rc = VirtualStore::MmapFile(posting_file, data_ptr_, data_len_);
    assert(rc == 0);
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `import`

```

import :disk_index_segment_reader;
import :segment_posting;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `include`

```

#include <cassert>
#include <sys/mman.h>
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `index_defines`

```
import :segment_posting;
import :index_defines;
import :index_segment_reader;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `index_dir`

```
                                               ChunkID chunk_id,
                                               const std::string &index_dir,
        ...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `index_segment_reader`

```

module infinity_core:disk_index_segment_reader.impl;

```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:disk_index_segment_reader.impl;

```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `infinity_context`

```
import :persistence_manager;
import :infinity_context;
import :persist_result_handler;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:disk_index_segment_reader.impl;

```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `infinity_exception`

```
import :byte_slice_reader;
import :infinity_exception;
import :status;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `instance`

```
    : IndexSegmentReader(segment_id, chunk_id), base_row_id_(base_row_id) {
    std::filesystem::path path = std::filesystem::path(InfinityContext::in...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import third_party;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `LOG_DEBUG`

```
        PersistReadResult result = pm->GetObjCache(posting_file);
        LOG_DEBUG(fmt::format("DiskIndexSegmentReader pm->GetObjCache(posting_file) ...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `LOG_TRACE`

```
    }
    LOG_TRACE(fmt::format("DiskIndexSegmentReader::GetSegmentPosting term: {}, term_meta.doc_freq_: {}", term, term_meta.doc_freq_));
    u64 fi...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `Lookup`

```
    TermMeta term_meta;
    if (!dict_reader_.get() || !dict_reader_->Lookup(term, term_meta)) {
        return false;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `logger`

```
import :status;
import :logger;
import :persistence_manager;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)


## M

### `MmapFile`

```
    }
    i32 rc = VirtualStore::MmapFile(posting_file, data_ptr_, data_len_);
    assert(rc == 0);
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `MmapFileError`

```
    if (rc != 0) {
        Status status = Status::MmapFileError(posting_file);
        RecoverableError(status);
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `MunmapFile`

```
    }
    i32 rc = VirtualStore::MunmapFile(posting_file);
    assert(rc == 0);
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `MunmapFileError`

```
    if (rc != 0) {
        Status status = Status::MunmapFileError(posting_file);
        RecoverableError(status);
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `make_shared`

```
    }
    dict_reader_ = std::make_shared<DictionaryReader>(dict_file, PostingFormatOption(flag));
}
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `mman`

```
#include <cassert>
#include <sys/mman.h>

```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `move`

```
    std::shared_ptr<ByteSliceList> byte_slice_list = std::make_shared<ByteSliceList>(slice);
    seg_posting.Init(std::move(byte_slice_list), base_row...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)


## N

### `NewSlice`

```
    u64 file_length = fetch_position ? (term_meta.pos_end_ - term_meta.doc_start_) : (term_meta.pos_start_ - term_meta.doc_start_);
    ByteSlice *sli...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `nullptr`

```
    std::string posting_file = posting_file_;
    if (nullptr != pm) {
        PersistResultHandler handler(pm);
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)


## O

### `ObjAddr`

```
        LOG_DEBUG(fmt::format("DiskIndexSegmentReader pm->GetObjCache(posting_file) {}", posting_file));
        const ObjAddr &obj_addr = handler.Han...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `obj_addr`

```
        LOG_DEBUG(fmt::format("DiskIndexSegmentReader pm->GetObjCache(posting_file) {}", posting_file));
        const ObjAddr &obj_addr = handler.Han...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `obj_key_`

```
        }
        posting_file_obj_ = pm->GetObjPath(obj_addr.obj_key_);
        posting_file = posting_file_obj_;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `optionflag_t`

```
                                               RowID base_row_id,
                                               optionflag_t flag)
    : IndexSegment...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)


## P

### `POSTING_SUFFIX`

```
    posting_file_ = path_str;
    posting_file_.append(POSTING_SUFFIX);
    std::string posting_file = posting_file_;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `PersistReadResult`

```
        PersistResultHandler handler(pm);
        PersistReadResult result = pm->GetObjCache(posting_file);
        LOG_DEBUG(fmt::format("DiskIndexSe...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `PersistResultHandler`

```
    if (nullptr != pm) {
        PersistResultHandler handler(pm);
        PersistReadResult result = pm->GetObjCache(posting_file);
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `PersistWriteResult`

```
        PersistResultHandler handler(pm);
        PersistWriteResult res1 = pm->PutObjCache(dict_file_);
        LOG_DEBUG(fmt::format("~DiskIndexSegm...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `PersistenceManager`

```
    std::string path_str = path.string();
    PersistenceManager *pm = InfinityContext::instance().persistence_manager();

```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `PostingFormatOption`

```
    }
    dict_reader_ = std::make_shared<DictionaryReader>(dict_file, PostingFormatOption(flag));
}
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `PutObjCache`

```
        PersistResultHandler handler(pm);
        PersistWriteResult res1 = pm->PutObjCache(dict_file_);
        LOG_DEBUG(fmt::format("~DiskIndexSegm...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `path`

```
    : IndexSegmentReader(segment_id, chunk_id), base_row_id_(base_row_id) {
    std::filesystem::path path = std::filesystem::path(InfinityContext::in...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `path_str`

```
    std::filesystem::path path = std::filesystem::path(InfinityContext::instance().config()->DataDir()) / index_dir / base_name;
    std::string path_...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `persist_result_handler`

```
import :infinity_context;
import :persist_result_handler;
import :virtual_store;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `persistence_manager`

```
import :logger;
import :persistence_manager;
import :infinity_context;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `pos_end_`

```
    LOG_TRACE(fmt::format("DiskIndexSegmentReader::GetSegmentPosting term: {}, term_meta.doc_freq_: {}", term, term_meta.doc_freq_));
    u64 file_len...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `pos_start_`

```
    LOG_TRACE(fmt::format("DiskIndexSegmentReader::GetSegmentPosting term: {}, term_meta.doc_freq_: {}", term, term_meta.doc_freq_));
    u64 file_len...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `posting`

```
import :disk_index_segment_reader;
import :segment_posting;
import :index_defines;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `posting_file`

```

    posting_file_ = path_str;
    posting_file_.append(POSTING_SUFFIX);
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `posting_file_`

```

    posting_file_ = path_str;
    posting_file_.append(POSTING_SUFFIX);
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `posting_file_obj_`

```
        }
        posting_file_obj_ = pm->GetObjPath(obj_addr.obj_key_);
        posting_file = posting_file_obj_;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `posting_list_format`

```
import :byte_slice;
import :posting_list_format;
import :byte_slice_reader;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::MmapFileError(posting_file);
        RecoverableError(status);
    }
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `RowID`

```
                                               const std::string &base_name,
                                               RowID base_row_id,
       ...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `res1`

```
        PersistResultHandler handler(pm);
        PersistWriteResult res1 = pm->PutObjCache(dict_file_);
        LOG_DEBUG(fmt::format("~DiskIndexSegm...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `res2`

```
        LOG_DEBUG(fmt::format("~DiskIndexSegmentReader pm->PutObjCache(dict_file) {}", dict_file_));
        PersistWriteResult res2 = pm->PutObjCache...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `result`

```
import :infinity_context;
import :persist_result_handler;
import :virtual_store;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `return`

```
            // Empty posting
            return;
        }
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `SegmentID`

```

DiskIndexSegmentReader::DiskIndexSegmentReader(SegmentID segment_id,
                                               ChunkID chunk_id,
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `SegmentPosting`

```

bool DiskIndexSegmentReader::GetSegmentPosting(const std::string &term, SegmentPosting &seg_posting, bool fetch_position) const {
    TermMeta term_m...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `Status`

```
    if (rc != 0) {
        Status status = Status::MmapFileError(posting_file);
        RecoverableError(status);
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `seg_posting`

```

bool DiskIndexSegmentReader::GetSegmentPosting(const std::string &term, SegmentPosting &seg_posting, bool fetch_position) const {
    TermMeta term_m...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `segment_id`

```

DiskIndexSegmentReader::DiskIndexSegmentReader(SegmentID segment_id,
                                               ChunkID chunk_id,
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `segment_posting`

```
import :disk_index_segment_reader;
import :segment_posting;
import :index_defines;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `shared_ptr`

```
    ByteSlice *slice = ByteSlice::NewSlice(data_ptr_ + term_meta.doc_start_, file_length);
    std::shared_ptr<ByteSliceList> byte_slice_list = std::m...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `slice`

```
import :term_meta;
import :byte_slice;
import :posting_list_format;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import :logger;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `std`

```
                                               ChunkID chunk_id,
                                               const std::string &index_dir,
        ...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `string`

```
                                               ChunkID chunk_id,
                                               const std::string &index_dir,
        ...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `sys`

```
#include <cassert>
#include <sys/mman.h>

```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)


## T

### `TermMeta`

```
bool DiskIndexSegmentReader::GetSegmentPosting(const std::string &term, SegmentPosting &seg_posting, bool fetch_position) const {
    TermMeta term_me...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `term`

```
import :dict_reader;
import :term_meta;
import :byte_slice;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `term_meta`

```
import :dict_reader;
import :term_meta;
import :byte_slice;
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `third_party`

```
import internal_types;
import third_party;

```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `true`

```
    seg_posting.Init(std::move(byte_slice_list), base_row_id_, term_meta.doc_freq_, term_meta);
    return true;
}
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `u64`

```
    LOG_TRACE(fmt::format("DiskIndexSegmentReader::GetSegmentPosting term: {}, term_meta.doc_freq_: {}", term, term_meta.doc_freq_));
    u64 file_len...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)


## V

### `Valid`

```
        const ObjAddr &obj_addr = handler.HandleReadResult(result);
        if (!obj_addr.Valid()) {
            // Empty posting
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `VirtualStore`

```
    }
    i32 rc = VirtualStore::MmapFile(posting_file, data_ptr_, data_len_);
    assert(rc == 0);
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `virtual_store`

```
import :persist_result_handler;
import :virtual_store;

```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](disk_segment_reader_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
