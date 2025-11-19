# Keywords Index: disk_segment_reader.cppm

**Source:** `src/storage/invertedindex/disk_segment_reader.cppm`
**Total Keywords:** 108

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `base_name`

```
                           const std::string &index_dir,
                           const std::string &base_name,
                           RowID bas...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `base_row_id`

```
                           const std::string &base_name,
                           RowID base_row_id,
                           optionflag_t flag);
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `base_row_id_`

```
private:
    RowID base_row_id_{INVALID_ROWID};
    std::shared_ptr<DictionaryReader> dict_reader_;
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `bool`

```

    bool GetSegmentPosting(const std::string &term, SegmentPosting &seg_posting, bool fetch_position = true) const override;

```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `ChunkID`

```
    DiskIndexSegmentReader(SegmentID segment_id,
                           ChunkID chunk_id,
                           const std::string &index_dir,
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `chunk_id`

```
    DiskIndexSegmentReader(SegmentID segment_id,
                           ChunkID chunk_id,
                           const std::string &index_dir,
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `class`

```
namespace infinity {
export class DiskIndexSegmentReader : public IndexSegmentReader {
public:
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `const`

```
                           ChunkID chunk_id,
                           const std::string &index_dir,
                           const std::string &ba...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)


## D

### `DictionaryReader`

```
    RowID base_row_id_{INVALID_ROWID};
    std::shared_ptr<DictionaryReader> dict_reader_;
    std::string posting_file_{};
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `DiskIndexSegmentReader`

```
namespace infinity {
export class DiskIndexSegmentReader : public IndexSegmentReader {
public:
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `data_len_`

```
    u8 *data_ptr_{};
    size_t data_len_{};
};
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `data_ptr_`

```
    std::string dict_file_{};
    u8 *data_ptr_{};
    size_t data_len_{};
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `dict_file_`

```
    std::string posting_file_obj_{};
    std::string dict_file_{};
    u8 *data_ptr_{};
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `dict_reader`

```
import :index_segment_reader;
import :dict_reader;
import :file_reader;
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `dict_reader_`

```
    RowID base_row_id_{INVALID_ROWID};
    std::shared_ptr<DictionaryReader> dict_reader_;
    std::string posting_file_{};
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `disk_index_segment_reader`

```

export module infinity_core:disk_index_segment_reader;

```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `export`

```

export module infinity_core:disk_index_segment_reader;

```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)


## F

### `fetch_position`

```

    bool GetSegmentPosting(const std::string &term, SegmentPosting &seg_posting, bool fetch_position = true) const override;

```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `file_reader`

```
import :dict_reader;
import :file_reader;
import :posting_list_format;
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `flag`

```
                           RowID base_row_id,
                           optionflag_t flag);

```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)


## G

### `GetSegmentPosting`

```

    bool GetSegmentPosting(const std::string &term, SegmentPosting &seg_posting, bool fetch_position = true) const override;

```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)


## I

### `INVALID_ROWID`

```
private:
    RowID base_row_id_{INVALID_ROWID};
    std::shared_ptr<DictionaryReader> dict_reader_;
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `IndexSegmentReader`

```
namespace infinity {
export class DiskIndexSegmentReader : public IndexSegmentReader {
public:
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `import`

```

import :segment_posting;
import :index_defines;
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `index_defines`

```
import :segment_posting;
import :index_defines;
import :index_segment_reader;
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `index_dir`

```
                           ChunkID chunk_id,
                           const std::string &index_dir,
                           const std::string &ba...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `index_segment_reader`

```

export module infinity_core:disk_index_segment_reader;

```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `infinity`

```

export module infinity_core:disk_index_segment_reader;

```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:disk_index_segment_reader;

```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `module`

```

export module infinity_core:disk_index_segment_reader;

```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
export class DiskIndexSegmentReader : public IndexSegmentReader {
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `optionflag_t`

```
                           RowID base_row_id,
                           optionflag_t flag);

```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `override`

```

    bool GetSegmentPosting(const std::string &term, SegmentPosting &seg_posting, bool fetch_position = true) const override;

```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `posting_file_`

```
    std::shared_ptr<DictionaryReader> dict_reader_;
    std::string posting_file_{};
    std::string posting_file_obj_{};
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `posting_file_obj_`

```
    std::string posting_file_{};
    std::string posting_file_obj_{};
    std::string dict_file_{};
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `posting_list_format`

```
import :file_reader;
import :posting_list_format;
import :term_meta;
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `private`

```

private:
    RowID base_row_id_{INVALID_ROWID};
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `public`

```
namespace infinity {
export class DiskIndexSegmentReader : public IndexSegmentReader {
public:
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)


## R

### `RowID`

```
                           const std::string &base_name,
                           RowID base_row_id,
                           optionflag_t flag);
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `SegmentID`

```
public:
    DiskIndexSegmentReader(SegmentID segment_id,
                           ChunkID chunk_id,
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `SegmentPosting`

```

    bool GetSegmentPosting(const std::string &term, SegmentPosting &seg_posting, bool fetch_position = true) const override;

```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `seg_posting`

```

    bool GetSegmentPosting(const std::string &term, SegmentPosting &seg_posting, bool fetch_position = true) const override;

```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `segment_id`

```
public:
    DiskIndexSegmentReader(SegmentID segment_id,
                           ChunkID chunk_id,
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `segment_posting`

```

import :segment_posting;
import :index_defines;
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `shared_ptr`

```
    RowID base_row_id_{INVALID_ROWID};
    std::shared_ptr<DictionaryReader> dict_reader_;
    std::string posting_file_{};
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `size_t`

```
    u8 *data_ptr_{};
    size_t data_len_{};
};
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `std`

```
                           ChunkID chunk_id,
                           const std::string &index_dir,
                           const std::string &ba...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `string`

```
                           ChunkID chunk_id,
                           const std::string &index_dir,
                           const std::string &ba...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)


## T

### `term`

```
import :posting_list_format;
import :term_meta;

```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `term_meta`

```
import :posting_list_format;
import :term_meta;

```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `true`

```

    bool GetSegmentPosting(const std::string &term, SegmentPosting &seg_posting, bool fetch_position = true) const override;

```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `virtual`

```

    virtual ~DiskIndexSegmentReader();

```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](disk_segment_reader_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
