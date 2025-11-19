# Keywords Index: darts_trie_impl.cpp

**Source:** `src/common/analyzer/darts_trie_impl.cpp`
**Total Keywords:** 148

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `Add`

```

void DartsTrie::Add(const std::string &key, const int &value) { buffer_.push_back(DartsTuple(key, value)); }

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `auto`

```

    for (auto &x : pos_map_) {
        x.second = index++;
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `Build`

```

void DartsTrie::Build() {
    std::sort(buffer_.begin(), buffer_.end(), [](const DartsTuple &l, const DartsTuple &r) { return l.key_ < r.key_; });
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `begin`

```
void DartsTrie::Build() {
    std::sort(buffer_.begin(), buffer_.end(), [](const DartsTuple &l, const DartsTuple &r) { return l.key_ < r.key_; });
   ...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `bool`

```

bool DartsTrie::HasKeysWithPrefix(std::string_view key) const {
    if (key.empty()) [[unlikely]] {
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `buffer_`

```

void DartsTrie::Add(const std::string &key, const int &value) { buffer_.push_back(DartsTuple(key, value)); }

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `build`

```
    }
    darts_->build(keys.size(), keys.data(), lengths.data(), values.data(), nullptr);
    buffer_.clear();
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `c_str`

```

    return pos_vec_[index].c_str();
}
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `char`

```

const char *POSTable::GetPOS(i32 index) const {
    if (index < 0 || index >= table_size_)
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `clear`

```
    darts_->build(keys.size(), keys.data(), lengths.data(), values.data(), nullptr);
    buffer_.clear();
}
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `const`

```

POSTable::POSTable(const std::string &file_name) : file_(file_name) {}

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `const_iterator`

```
i32 POSTable::GetPOSIndex(const std::string &tag) const {
    std::map<std::string, i32>::const_iterator it = pos_map_.find(tag);
    if (it != pos_ma...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `constexpr`

```
// string literal "" is null-terminated
constexpr std::string_view empty_null_terminated_sv = "";

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `continue`

```
        if (line.empty())
            continue;
        pos_map_[line] = index;
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)


## D

### `DartsCore`

```

DartsTrie::DartsTrie() : darts_{std::make_unique<DartsCore>()} {}

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `DartsTrie`

```

DartsTrie::DartsTrie() : darts_{std::make_unique<DartsCore>()} {}

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `DartsTuple`

```

void DartsTrie::Add(const std::string &key, const int &value) { buffer_.push_back(DartsTuple(key, value)); }

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `darts`

```

module infinity_core:darts_trie.impl;

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `darts_`

```

module infinity_core:darts_trie.impl;

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `darts_trie`

```

module infinity_core:darts_trie.impl;

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `data`

```
    }
    darts_->build(keys.size(), keys.data(), lengths.data(), values.data(), nullptr);
    buffer_.clear();
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `empty`

```
        line = line.substr(0, line.find('\r'));
        if (line.empty())
            continue;
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `empty_null_terminated_sv`

```
// string literal "" is null-terminated
constexpr std::string_view empty_null_terminated_sv = "";

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `end`

```
    std::map<std::string, i32>::const_iterator it = pos_map_.find(tag);
    if (it != pos_map_.end())
        return it->second;
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `file_`

```

POSTable::POSTable(const std::string &file_name) : file_(file_name) {}

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `file_name`

```

POSTable::POSTable(const std::string &file_name) : file_(file_name) {}

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `find`

```
    while (getline(from, line)) {
        line = line.substr(0, line.find('\r'));
        if (line.empty())
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `first`

```
        x.second = index++;
        pos_vec_.push_back(x.first);
    }
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `from`

```
Status POSTable::Load() {
    std::ifstream from(file_);
    if (!from.good()) {
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)


## G

### `Get`

```

const char *POSTable::GetPOS(i32 index) const {
    if (index < 0 || index >= table_size_)
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `GetPOS`

```

const char *POSTable::GetPOS(i32 index) const {
    if (index < 0 || index >= table_size_)
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `GetPOSIndex`

```

i32 POSTable::GetPOSIndex(const std::string &tag) const {
    std::map<std::string, i32>::const_iterator it = pos_map_.find(tag);
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `getline`

```

    while (getline(from, line)) {
        line = line.substr(0, line.find('\r'));
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `good`

```
    std::ifstream from(file_);
    if (!from.good()) {
        return Status::InvalidAnalyzerFile(file_);
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)


## H

### `HasKeysWithPrefix`

```

bool DartsTrie::HasKeysWithPrefix(std::string_view key) const {
    if (key.empty()) [[unlikely]] {
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `InvalidAnalyzerFile`

```
    if (!from.good()) {
        return Status::InvalidAnalyzerFile(file_);
    }
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `i32`

```
    std::string line;
    i32 index = 0;

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `ifstream`

```
Status POSTable::Load() {
    std::ifstream from(file_);
    if (!from.good()) {
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `import`

```

import :darts_trie;
import :darts;
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `index`

```
    std::string line;
    i32 index = 0;

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:darts_trie.impl;

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:darts_trie.impl;

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `int`

```

void DartsTrie::Add(const std::string &key, const int &value) { buffer_.push_back(DartsTuple(key, value)); }

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `key`

```

void DartsTrie::Add(const std::string &key, const int &value) { buffer_.push_back(DartsTuple(key, value)); }

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `key_`

```
void DartsTrie::Build() {
    std::sort(buffer_.begin(), buffer_.end(), [](const DartsTuple &l, const DartsTuple &r) { return l.key_ < r.key_; });
   ...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `key_pos`

```
    std::size_t id = 0;
    std::size_t key_pos = 0;
    const auto result = darts_->traverse(key.data(), id, key_pos, key.size());
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `keys`

```
    std::sort(buffer_.begin(), buffer_.end(), [](const DartsTuple &l, const DartsTuple &r) { return l.key_ < r.key_; });
    std::vector<const char *>...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `Load`

```

Status POSTable::Load() {
    std::ifstream from(file_);
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `length`

```
    std::vector<const char *> keys;
    std::vector<std::size_t> lengths;
    std::vector<int> values;
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `lengths`

```
    std::vector<const char *> keys;
    std::vector<std::size_t> lengths;
    std::vector<int> values;
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `line`

```

    std::string line;
    i32 index = 0;
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `literal`

```

// string literal "" is null-terminated
constexpr std::string_view empty_null_terminated_sv = "";
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)


## M

### `make_unique`

```

DartsTrie::DartsTrie() : darts_{std::make_unique<DartsCore>()} {}

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `map`

```
            continue;
        pos_map_[line] = index;
    }
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `module`

```

module infinity_core:darts_trie.impl;

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `node_pos`

```

int DartsTrie::Traverse(const char *key, std::size_t &node_pos, std::size_t &key_pos, const std::size_t length) const {
    return darts_->traverse(k...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `null`

```
    }
    darts_->build(keys.size(), keys.data(), lengths.data(), values.data(), nullptr);
    buffer_.clear();
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `nullptr`

```
    }
    darts_->build(keys.size(), keys.data(), lengths.data(), values.data(), nullptr);
    buffer_.clear();
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `open`

```

void DartsTrie::Load(const std::string &file_name) { darts_->open(file_name.c_str()); }

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)


## P

### `POSTable`

```

POSTable::POSTable(const std::string &file_name) : file_(file_name) {}

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `pos_map_`

```
            continue;
        pos_map_[line] = index;
    }
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `pos_vec_`

```
        x.second = index++;
        pos_vec_.push_back(x.first);
    }
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `push_back`

```
        x.second = index++;
        pos_vec_.push_back(x.first);
    }
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `result`

```
    std::size_t key_pos = 0;
    const auto result = darts_->traverse(key.data(), id, key_pos, key.size());
    return result != -2;
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `return`

```
    if (!from.good()) {
        return Status::InvalidAnalyzerFile(file_);
    }
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)


## S

### `Save`

```

void DartsTrie::Save(const std::string &file_name) { darts_->save(file_name.c_str()); }

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `Status`

```

Status POSTable::Load() {
    std::ifstream from(file_);
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `save`

```

void DartsTrie::Save(const std::string &file_name) { darts_->save(file_name.c_str()); }

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `second`

```
    for (auto &x : pos_map_) {
        x.second = index++;
        pos_vec_.push_back(x.first);
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `size`

```
const char *POSTable::GetPOS(i32 index) const {
    if (index < 0 || index >= table_size_)
        return "";
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `size_t`

```
    std::vector<const char *> keys;
    std::vector<std::size_t> lengths;
    std::vector<int> values;
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `sort`

```
void DartsTrie::Build() {
    std::sort(buffer_.begin(), buffer_.end(), [](const DartsTuple &l, const DartsTuple &r) { return l.key_ < r.key_; });
   ...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `status`

```
import :darts;
import :status;

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `string`

```

POSTable::POSTable(const std::string &file_name) : file_(file_name) {}

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `string_view`

```
// string literal "" is null-terminated
constexpr std::string_view empty_null_terminated_sv = "";

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `substr`

```
    while (getline(from, line)) {
        line = line.substr(0, line.find('\r'));
        if (line.empty())
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)


## T

### `Traverse`

```

int DartsTrie::Traverse(const char *key, std::size_t &node_pos, std::size_t &key_pos, const std::size_t length) const {
    return darts_->traverse(k...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `table_size_`

```
const char *POSTable::GetPOS(i32 index) const {
    if (index < 0 || index >= table_size_)
        return "";
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `tag`

```

i32 POSTable::GetPOSIndex(const std::string &tag) const {
    std::map<std::string, i32>::const_iterator it = pos_map_.find(tag);
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `terminated`

```

// string literal "" is null-terminated
constexpr std::string_view empty_null_terminated_sv = "";
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `traverse`

```
    std::size_t key_pos = 0;
    const auto result = darts_->traverse(key.data(), id, key_pos, key.size());
    return result != -2;
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `unlikely`

```
bool DartsTrie::HasKeysWithPrefix(std::string_view key) const {
    if (key.empty()) [[unlikely]] {
        key = empty_null_terminated_sv;
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `value`

```

void DartsTrie::Add(const std::string &key, const int &value) { buffer_.push_back(DartsTuple(key, value)); }

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `value_`

```
        lengths.push_back(o.key_.size());
        values.push_back(o.value_);
    }
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `value_type`

```
    }
    return darts_->exactMatchSearch<DartsCore::value_type>(key.data(), key.size());
}
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `values`

```
    std::vector<std::size_t> lengths;
    std::vector<int> values;
    for (auto &o : buffer_) {
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `vector`

```
    std::sort(buffer_.begin(), buffer_.end(), [](const DartsTuple &l, const DartsTuple &r) { return l.key_ < r.key_; });
    std::vector<const char *>...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `void`

```

void DartsTrie::Add(const std::string &key, const int &value) { buffer_.push_back(DartsTuple(key, value)); }

```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `while`

```

    while (getline(from, line)) {
        line = line.substr(0, line.find('\r'));
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](darts_trie_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
