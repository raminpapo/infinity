# Keywords Index: dict_reader_impl.cpp

**Source:** `src/storage/invertedindex/dict_reader_impl.cpp`
**Total Keywords:** 158

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `addr_offset`

```

    // fst_root_addr + addr_offset(21) == fst_len
    size_t fst_root_addr = ReadU64LE(data_ptr_ + data_len_ - 4 - 8);
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `address`

```
    }
    // Check if file is large enough to read FST root address
    if (data_len_ < 12) {
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `before`

```
    : dict_path_(dict_path), meta_loader_(option), data_ptr_(nullptr), data_len_(0) {
    // Check if file exists before mmap
    if (!VirtualStore::E...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `bool`

```

bool DictionaryReader::Lookup(const std::string &key, TermMeta &term_meta) {
    u64 val;
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `Check`

```
    : dict_path_(dict_path), meta_loader_(option), data_ptr_(nullptr), data_len_(0) {
    // Check if file exists before mmap
    if (!VirtualStore::E...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `c_str`

```
    u64 val;
    bool found = fst_->Get((u8 *)key.c_str(), key.length(), val);
    if (!found) {
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `char`

```
    }
    term = std::string((char *)key.data(), key.size());
    u8 *data_cursor = data_ptr_ + val;
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `clang`

```
    if (data_ptr_ != nullptr) {
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `const`

```

DictionaryReader::DictionaryReader(const std::string &dict_path, const PostingFormatOption &option)
    : dict_path_(dict_path), meta_loader_(option)...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)


## D

### `Dictionary`

```

DictionaryReader::DictionaryReader(const std::string &dict_path, const PostingFormatOption &option)
    : dict_path_(dict_path), meta_loader_(option)...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `DictionaryReader`

```

DictionaryReader::DictionaryReader(const std::string &dict_path, const PostingFormatOption &option)
    : dict_path_(dict_path), meta_loader_(option)...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `data`

```
DictionaryReader::DictionaryReader(const std::string &dict_path, const PostingFormatOption &option)
    : dict_path_(dict_path), meta_loader_(option),...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `data_cursor`

```
    }
    u8 *data_cursor = data_ptr_ + val;
    size_t left_size = data_len_ - val;
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `data_len_`

```
DictionaryReader::DictionaryReader(const std::string &dict_path, const PostingFormatOption &option)
    : dict_path_(dict_path), meta_loader_(option),...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `data_ptr_`

```
DictionaryReader::DictionaryReader(const std::string &dict_path, const PostingFormatOption &option)
    : dict_path_(dict_path), meta_loader_(option),...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `diagnostic`

```
    if (data_ptr_ != nullptr) {
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `dict_path`

```

DictionaryReader::DictionaryReader(const std::string &dict_path, const PostingFormatOption &option)
    : dict_path_(dict_path), meta_loader_(option)...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `dict_path_`

```
DictionaryReader::DictionaryReader(const std::string &dict_path, const PostingFormatOption &option)
    : dict_path_(dict_path), meta_loader_(option),...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `dict_reader`

```

module infinity_core:dict_reader.impl;

```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `does`

```
    if (!VirtualStore::Exists(dict_path)) {
        throw UnrecoverableException(fmt::format("Dictionary file does not exist, path: {}", dict_path));
...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)


## E

### `Exists`

```
    // Check if file exists before mmap
    if (!VirtualStore::Exists(dict_path)) {
        throw UnrecoverableException(fmt::format("Dictionary file ...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `else`

```
        fst_len = 36;
    else
        fst_len = fst_root_addr + 21;
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `enough`

```
    }
    // Check if file is large enough to read FST root address
    if (data_len_ < 12) {
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `exceeds`

```
    if (fst_len > data_len_) {
        throw UnrecoverableException(fmt::format("FST length exceeds file size, path: {}", dict_path));
    }
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `exist`

```
    : dict_path_(dict_path), meta_loader_(option), data_ptr_(nullptr), data_len_(0) {
    // Check if file exists before mmap
    if (!VirtualStore::E...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `exists`

```
    : dict_path_(dict_path), meta_loader_(option), data_ptr_(nullptr), data_len_(0) {
    // Check if file exists before mmap
    if (!VirtualStore::E...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)


## F

### `FST`

```
    }
    // Check if file is large enough to read FST root address
    if (data_len_ < 12) {
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `Fst`

```

    fst_ = std::make_unique<Fst>(fst_data, fst_len);
    s_ = std::make_unique<FstStream>(*fst_);
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `FstStream`

```
    fst_ = std::make_unique<Fst>(fst_data, fst_len);
    s_ = std::make_unique<FstStream>(*fst_);
}
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `failed`

```
    if (rc < 0) {
        throw UnrecoverableException(fmt::format("MmapFile failed, path: {}", dict_path));
    }
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `false`

```
    if (!found) {
        return false;
    }
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `fmt`

```
    if (!VirtualStore::Exists(dict_path)) {
        throw UnrecoverableException(fmt::format("Dictionary file does not exist, path: {}", dict_path));
...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `format`

```
import :term_meta;
import :posting_list_format;
import :fst.fst;
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `found`

```
    u64 val;
    bool found = fst_->Get((u8 *)key.c_str(), key.length(), val);
    if (!found) {
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `fst`

```
import :posting_list_format;
import :fst.fst;
import :mmap;
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `fst_`

```

    // fst_root_addr + addr_offset(21) == fst_len
    size_t fst_root_addr = ReadU64LE(data_ptr_ + data_len_ - 4 - 8);
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `fst_data`

```

    u8 *fst_data = data_ptr_ + (data_len_ - fst_len);

```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `fst_len`

```

    // fst_root_addr + addr_offset(21) == fst_len
    size_t fst_root_addr = ReadU64LE(data_ptr_ + data_len_ - 4 - 8);
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `fst_root_addr`

```

    // fst_root_addr + addr_offset(21) == fst_len
    size_t fst_root_addr = ReadU64LE(data_ptr_ + data_len_ - 4 - 8);
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)


## G

### `Get`

```
    u64 val;
    bool found = fst_->Get((u8 *)key.c_str(), key.length(), val);
    if (!found) {
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `InitIterator`

```

void DictionaryReader::InitIterator(const std::string &min, const std::string &max) {
    s_->Reset((u8 *)min.c_str(), min.length(), (u8 *)max.c_str(...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `Invalid`

```
    if (fst_data < data_ptr_ || fst_data >= data_ptr_ + data_len_) {
        throw UnrecoverableException(fmt::format("Invalid FST data pointer, path:...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `ignored`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
        int rc = MunmapFile(data_ptr_, data_len_);
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `import`

```

import :dict_reader;
import :term_meta;
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:dict_reader.impl;

```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:dict_reader.impl;

```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `infinity_exception`

```
import :mmap;
import :infinity_exception;

```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `int`

```

    int rc = MmapFile(dict_path, data_ptr_, data_len_);
    if (rc < 0) {
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `key`

```

bool DictionaryReader::Lookup(const std::string &key, TermMeta &term_meta) {
    u64 val;
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `Load`

```
    size_t left_size = data_len_ - val;
    meta_loader_.Load(data_cursor, left_size, term_meta);
    return true;
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `Lookup`

```

bool DictionaryReader::Lookup(const std::string &key, TermMeta &term_meta) {
    u64 val;
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `large`

```
    }
    // Check if file is large enough to read FST root address
    if (data_len_ < 12) {
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `left_size`

```
    u8 *data_cursor = data_ptr_ + val;
    size_t left_size = data_len_ - val;
    meta_loader_.Load(data_cursor, left_size, term_meta);
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `length`

```

    // Validate FST length
    if (fst_len > data_len_) {
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)


## M

### `MmapFile`

```

    int rc = MmapFile(dict_path, data_ptr_, data_len_);
    if (rc < 0) {
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `MunmapFile`

```
#pragma clang diagnostic ignored "-Wunused-variable"
        int rc = MunmapFile(data_ptr_, data_len_);
        assert(rc == 0);
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `make_unique`

```

    fst_ = std::make_unique<Fst>(fst_data, fst_len);
    s_ = std::make_unique<FstStream>(*fst_);
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `max`

```

void DictionaryReader::InitIterator(const std::string &min, const std::string &max) {
    s_->Reset((u8 *)min.c_str(), min.length(), (u8 *)max.c_str(...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `meta_loader_`

```
DictionaryReader::DictionaryReader(const std::string &dict_path, const PostingFormatOption &option)
    : dict_path_(dict_path), meta_loader_(option),...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `min`

```

void DictionaryReader::InitIterator(const std::string &min, const std::string &max) {
    s_->Reset((u8 *)min.c_str(), min.length(), (u8 *)max.c_str(...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `mmap`

```
import :fst.fst;
import :mmap;
import :infinity_exception;
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)


## N

### `Next`

```

bool DictionaryReader::Next(std::string &term, TermMeta &term_meta) {
    std::vector<u8> key;
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `nullptr`

```
DictionaryReader::DictionaryReader(const std::string &dict_path, const PostingFormatOption &option)
    : dict_path_(dict_path), meta_loader_(option),...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `option`

```

DictionaryReader::DictionaryReader(const std::string &dict_path, const PostingFormatOption &option)
    : dict_path_(dict_path), meta_loader_(option)...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)


## P

### `PostingFormatOption`

```

DictionaryReader::DictionaryReader(const std::string &dict_path, const PostingFormatOption &option)
    : dict_path_(dict_path), meta_loader_(option)...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `path`

```

DictionaryReader::DictionaryReader(const std::string &dict_path, const PostingFormatOption &option)
    : dict_path_(dict_path), meta_loader_(option)...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `pointer`

```

    // Validate FST data pointer
    if (fst_data < data_ptr_ || fst_data >= data_ptr_ + data_len_) {
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `pop`

```
        assert(rc == 0);
#pragma clang diagnostic pop
    }
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `posting_list_format`

```
import :term_meta;
import :posting_list_format;
import :fst.fst;
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `pragma`

```
    if (data_ptr_ != nullptr) {
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `prefix`

```

void DictionaryReader::InitIterator(const std::string &prefix) { s_->Reset((u8 *)prefix.c_str(), prefix.length()); }

```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `push`

```
    if (data_ptr_ != nullptr) {
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)


## R

### `ReadU64LE`

```
    // fst_root_addr + addr_offset(21) == fst_len
    size_t fst_root_addr = ReadU64LE(data_ptr_ + data_len_ - 4 - 8);
    size_t fst_len;
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `Reset`

```
void DictionaryReader::InitIterator(const std::string &min, const std::string &max) {
    s_->Reset((u8 *)min.c_str(), min.length(), (u8 *)max.c_str()...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `read`

```

module infinity_core:dict_reader.impl;

```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `return`

```
    if (!found) {
        return false;
    }
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `root`

```
    }
    // Check if file is large enough to read FST root address
    if (data_len_ < 12) {
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `size`

```
    // fst_root_addr + addr_offset(21) == fst_len
    size_t fst_root_addr = ReadU64LE(data_ptr_ + data_len_ - 4 - 8);
    size_t fst_len;
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `size_t`

```
    // fst_root_addr + addr_offset(21) == fst_len
    size_t fst_root_addr = ReadU64LE(data_ptr_ + data_len_ - 4 - 8);
    size_t fst_len;
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `small`

```
    if (data_len_ < 12) {
        throw UnrecoverableException(fmt::format("Dictionary file too small, path: {}", dict_path));
    }
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `std`

```

DictionaryReader::DictionaryReader(const std::string &dict_path, const PostingFormatOption &option)
    : dict_path_(dict_path), meta_loader_(option)...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `string`

```

DictionaryReader::DictionaryReader(const std::string &dict_path, const PostingFormatOption &option)
    : dict_path_(dict_path), meta_loader_(option)...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)


## T

### `TermMeta`

```

bool DictionaryReader::Lookup(const std::string &key, TermMeta &term_meta) {
    u64 val;
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `term`

```
import :dict_reader;
import :term_meta;
import :posting_list_format;
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `term_meta`

```
import :dict_reader;
import :term_meta;
import :posting_list_format;
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `throw`

```
    if (!VirtualStore::Exists(dict_path)) {
        throw UnrecoverableException(fmt::format("Dictionary file does not exist, path: {}", dict_path));
...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `too`

```
    if (data_len_ < 12) {
        throw UnrecoverableException(fmt::format("Dictionary file too small, path: {}", dict_path));
    }
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `true`

```
    meta_loader_.Load(data_cursor, left_size, term_meta);
    return true;
}
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `UnrecoverableException`

```
    if (!VirtualStore::Exists(dict_path)) {
        throw UnrecoverableException(fmt::format("Dictionary file does not exist, path: {}", dict_path));
...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `u64`

```
bool DictionaryReader::Lookup(const std::string &key, TermMeta &term_meta) {
    u64 val;
    bool found = fst_->Get((u8 *)key.c_str(), key.length(), ...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)


## V

### `Validate`

```

    // Validate FST length
    if (fst_len > data_len_) {
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `VirtualStore`

```
    // Check if file exists before mmap
    if (!VirtualStore::Exists(dict_path)) {
        throw UnrecoverableException(fmt::format("Dictionary file ...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `val`

```
    if (fst_data < data_ptr_ || fst_data >= data_ptr_ + data_len_) {
        throw UnrecoverableException(fmt::format("Invalid FST data pointer, path:...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `variable`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
        int rc = MunmapFile(data_ptr_, data_len_);
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `vector`

```
bool DictionaryReader::Next(std::string &term, TermMeta &term_meta) {
    std::vector<u8> key;
    u64 val;
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `void`

```

void DictionaryReader::InitIterator(const std::string &min, const std::string &max) {
    s_->Reset((u8 *)min.c_str(), min.length(), (u8 *)max.c_str(...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `Wunused`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
        int rc = MunmapFile(data_ptr_, data_len_);
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dict_reader_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
