# Keywords Index: build_impl.cpp

**Source:** `src/storage/invertedindex/fst/build_impl.cpp`
**Total Keywords:** 189

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `AddSuffix`

```
    CompileFrom(prefix_len);
    unfinished_.AddSuffix(bs_ptr + prefix_len, bs_len - prefix_len, out);
}
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `a`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `addr`

```
    BuilderNode &root_node = unfinished_.TopNode();
    size_t root_addr = Compile(root_node);
    unfinished_.Pop();
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `always`

```
    if (bs_len == 0) {
        len_ = 1; // must be first key, so length is always 1
        unfinished_.SetRootOutput(out);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](build_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `BuilderNode`

```
    CompileFrom(0);
    BuilderNode &root_node = unfinished_.TopNode();
    size_t root_addr = Compile(root_node);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `below`

```
        //
        // If the below assert fails, then that means we let a duplicate
        // value through even when inserting outputs.
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `bool`

```

void FstBuilder::CheckLastKey(u8 *bs_ptr, size_t bs_len, bool check_dupe) {
    if (last_.empty())
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `bs_data`

```

std::string FormatBytes(u8 *bs_data, size_t bs_len) {
    std::string output = "[";
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `bs_len`

```

void FstBuilder::InsertOutput(u8 *bs_ptr, size_t bs_len, u64 val) {
    Output out(val);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `bs_ptr`

```

void FstBuilder::InsertOutput(u8 *bs_ptr, size_t bs_len, u64 val) {
    Output out(val);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `build`

```

module infinity_core:fst.build.impl;

```

[↑ Back to docs](build_impl_cpp_docs.md)

### `bytes`

```
import :infinity_exception;
import :fst.bytes;
import :fst.node;
```

[↑ Back to docs](build_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `CheckLastKey`

```

void FstBuilder::CheckLastKey(u8 *bs_ptr, size_t bs_len, bool check_dupe) {
    if (last_.empty())
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `Compile`

```
void FstBuilder::Finish() {
    CompileFrom(0);
    BuilderNode &root_node = unfinished_.TopNode();
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `CompileFrom`

```
void FstBuilder::Finish() {
    CompileFrom(0);
    BuilderNode &root_node = unfinished_.TopNode();
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `CompiledAddr`

```

CompiledAddr FstBuilder::Compile(BuilderNode &node) {
    if (node.is_final_ && node.trans_.empty() && node.final_output_.IsZero()) {
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `Count`

```
        return ent.value_;
    CompiledAddr start_addr = wtr_.Count();
    Node::Compile(wtr_, last_addr_, start_addr, node);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `can`

```
        // the prefix *equals* the bytes given. This means it is a
        // duplicate value with no output. So we can give up here.
        //
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](build_impl_cpp_docs.md)

### `check_dupe`

```

void FstBuilder::CheckLastKey(u8 *bs_ptr, size_t bs_len, bool check_dupe) {
    if (last_.empty())
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `clear`

```
        UnrecoverableError(fmt::format("Out of order key, prev {}, got {}", FormatBytes(last_.data(), last_.size()), FormatBytes(bs_ptr, bs_len)));
  ...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `consumes`

```
    if (prefix_len == bs_len) {
        // If the prefix found consumes the entire set of bytes, then
        // the prefix *equals* the bytes given. ...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](build_impl_cpp_docs.md)


## D

### `data`

```

std::string FormatBytes(u8 *bs_data, size_t bs_len) {
    std::string output = "[";
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `duplicate`

```
        // the prefix *equals* the bytes given. This means it is a
        // duplicate value with no output. So we can give up here.
        //
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `duplicated`

```
    if (check_dupe && last_.size() == bs_len && std::memcmp(last_.data(), bs_ptr, bs_len) == 0)
        UnrecoverableError(fmt::format("FST duplicated...
```

[↑ Back to docs](build_impl_cpp_docs.md)


## E

### `EMPTY_ADDRESS`

```
    if (node.is_final_ && node.trans_.empty() && node.final_output_.IsZero()) {
        return EMPTY_ADDRESS;
    }
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `empty`

```
CompiledAddr FstBuilder::Compile(BuilderNode &node) {
    if (node.is_final_ && node.trans_.empty() && node.final_output_.IsZero()) {
        return E...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `end`

```
    last_.clear();
    last_.insert(last_.end(), bs_ptr, bs_ptr + bs_len);
}
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `ent`

```
    if (prefix_len == bs_len) {
        // If the prefix found consumes the entire set of bytes, then
        // the prefix *equals* the bytes given. ...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `entire`

```
    if (prefix_len == bs_len) {
        // If the prefix found consumes the entire set of bytes, then
        // the prefix *equals* the bytes given. ...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `equals`

```
        // If the prefix found consumes the entire set of bytes, then
        // the prefix *equals* the bytes given. This means it is a
        // du...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `even`

```
        // If the below assert fails, then that means we let a duplicate
        // value through even when inserting outputs.
        assert(out.IsZe...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](build_impl_cpp_docs.md)


## F

### `FST`

```
    if (check_dupe && last_.size() == bs_len && std::memcmp(last_.data(), bs_ptr, bs_len) == 0)
        UnrecoverableError(fmt::format("FST duplicated...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `Find`

```
    }
    size_t prefix_len = unfinished_.FindCommonPrefixAndSetOutput(bs_ptr, bs_len, out);
    if (prefix_len == bs_len) {
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `FindCommonPrefixAndSetOutput`

```
    }
    size_t prefix_len = unfinished_.FindCommonPrefixAndSetOutput(bs_ptr, bs_len, out);
    if (prefix_len == bs_len) {
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `Finish`

```

void FstBuilder::Finish() {
    CompileFrom(0);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `Flush`

```
    IoWriteU32LE(sum, inner_writer);
    inner_writer.Flush();
}
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `FormatBytes`

```

std::string FormatBytes(u8 *bs_data, size_t bs_len) {
    std::string output = "[";
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `FstBuilder`

```

void FstBuilder::Finish() {
    CompileFrom(0);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `fails`

```
        //
        // If the below assert fails, then that means we let a duplicate
        // value through even when inserting outputs.
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `final_output_`

```
CompiledAddr FstBuilder::Compile(BuilderNode &node) {
    if (node.is_final_ && node.trans_.empty() && node.final_output_.IsZero()) {
        return E...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `first`

```
    if (bs_len == 0) {
        len_ = 1; // must be first key, so length is always 1
        unfinished_.SetRootOutput(out);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `fmt`

```
    for (size_t i = 0; i < bs_len; i++) {
        output += fmt::format("{:02X}", bs_data[i]);
    }
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `format`

```
    for (size_t i = 0; i < bs_len; i++) {
        output += fmt::format("{:02X}", bs_data[i]);
    }
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `found`

```
    if (prefix_len == bs_len) {
        // If the prefix found consumes the entire set of bytes, then
        // the prefix *equals* the bytes given. ...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `found_`

```
    RegistryEntry ent = registry_.Find(node);
    if (ent.found_)
        return ent.value_;
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `fst`

```

module infinity_core:fst.build.impl;

```

[↑ Back to docs](build_impl_cpp_docs.md)


## G

### `GetRef`

```
    u32 sum = wtr_.MaskedChecksum();
    Writer &inner_writer = wtr_.GetRef();
    IoWriteU32LE(sum, inner_writer);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `give`

```
        // If the prefix found consumes the entire set of bytes, then
        // the prefix *equals* the bytes given. This means it is a
        // du...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `given`

```
        // If the prefix found consumes the entire set of bytes, then
        // the prefix *equals* the bytes given. This means it is a
        // du...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `got`

```
            UnrecoverableError(
                fmt::format("Out of order key, prev {}, got {}", FormatBytes(last_.data(), last_.size()), FormatBytes(...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](build_impl_cpp_docs.md)


## H

### `here`

```
        // the prefix *equals* the bytes given. This means it is a
        // duplicate value with no output. So we can give up here.
        //
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `Insert`

```

void FstBuilder::InsertOutput(u8 *bs_ptr, size_t bs_len, u64 val) {
    Output out(val);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `InsertOutput`

```

void FstBuilder::InsertOutput(u8 *bs_ptr, size_t bs_len, u64 val) {
    Output out(val);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `IoWriteU32LE`

```
    Writer &inner_writer = wtr_.GetRef();
    IoWriteU32LE(sum, inner_writer);
    inner_writer.Flush();
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `IoWriteU64LE`

```
    unfinished_.Pop();
    IoWriteU64LE(len_, wtr_);
    IoWriteU64LE(root_addr, wtr_);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `IsZero`

```
        // value through even when inserting outputs.
        assert(out.IsZero());
        return;
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `import`

```

import :fst.build;
import :infinity_exception;
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](build_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:fst.build.impl;

```

[↑ Back to docs](build_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:fst.build.impl;

```

[↑ Back to docs](build_impl_cpp_docs.md)

### `infinity_exception`

```
import :fst.build;
import :infinity_exception;
import :fst.bytes;
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `inner_writer`

```
    u32 sum = wtr_.MaskedChecksum();
    Writer &inner_writer = wtr_.GetRef();
    IoWriteU32LE(sum, inner_writer);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `insert`

```
        // If the below assert fails, then that means we let a duplicate
        // value through even when inserting outputs.
        assert(out.IsZe...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `inserting`

```
        // If the below assert fails, then that means we let a duplicate
        // value through even when inserting outputs.
        assert(out.IsZe...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `is_final_`

```
CompiledAddr FstBuilder::Compile(BuilderNode &node) {
    if (node.is_final_ && node.trans_.empty() && node.final_output_.IsZero()) {
        return E...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `istate`

```

void FstBuilder::CompileFrom(size_t istate) {
    size_t addr = NONE_ADDRESS;
```

[↑ Back to docs](build_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `key`

```
    if (bs_len == 0) {
        len_ = 1; // must be first key, so length is always 1
        unfinished_.SetRootOutput(out);
```

[↑ Back to docs](build_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `Len`

```
    size_t addr = NONE_ADDRESS;
    size_t remained = unfinished_.Len() - (istate + 1);
    for (size_t i = 0; i < remained; i++) {
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `last_`

```
    CompiledAddr start_addr = wtr_.Count();
    Node::Compile(wtr_, last_addr_, start_addr, node);
    last_addr_ = wtr_.Count() - 1;
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `last_addr_`

```
    CompiledAddr start_addr = wtr_.Count();
    Node::Compile(wtr_, last_addr_, start_addr, node);
    last_addr_ = wtr_.Count() - 1;
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `len_`

```
    unfinished_.Pop();
    IoWriteU64LE(len_, wtr_);
    IoWriteU64LE(root_addr, wtr_);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `length`

```
    if (bs_len == 0) {
        len_ = 1; // must be first key, so length is always 1
        unfinished_.SetRootOutput(out);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `let`

```
        //
        // If the below assert fails, then that means we let a duplicate
        // value through even when inserting outputs.
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](build_impl_cpp_docs.md)


## M

### `MaskedChecksum`

```
    IoWriteU64LE(root_addr, wtr_);
    u32 sum = wtr_.MaskedChecksum();
    Writer &inner_writer = wtr_.GetRef();
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `means`

```
        // If the prefix found consumes the entire set of bytes, then
        // the prefix *equals* the bytes given. This means it is a
        // du...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `memcmp`

```
        return;
    if (check_dupe && last_.size() == bs_len && std::memcmp(last_.data(), bs_ptr, bs_len) == 0)
        UnrecoverableError(fmt::format...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `min`

```
        UnrecoverableError(fmt::format("FST duplicated key {}", FormatBytes(bs_ptr, bs_len)));
    size_t min_len = std::min(static_cast<size_t>(last_...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `min_len`

```
        UnrecoverableError(fmt::format("FST duplicated key {}", FormatBytes(bs_ptr, bs_len)));
    size_t min_len = std::min(static_cast<size_t>(last_...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](build_impl_cpp_docs.md)

### `must`

```
    if (bs_len == 0) {
        len_ = 1; // must be first key, so length is always 1
        unfinished_.SetRootOutput(out);
```

[↑ Back to docs](build_impl_cpp_docs.md)


## N

### `NONE_ADDRESS`

```
void FstBuilder::CompileFrom(size_t istate) {
    size_t addr = NONE_ADDRESS;
    size_t remained = unfinished_.Len() - (istate + 1);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `Node`

```
    CompileFrom(0);
    BuilderNode &root_node = unfinished_.TopNode();
    size_t root_addr = Compile(root_node);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](build_impl_cpp_docs.md)

### `node`

```
import :fst.bytes;
import :fst.node;
import :fst.registry;
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](build_impl_cpp_docs.md)


## O

### `Out`

```

void FstBuilder::InsertOutput(u8 *bs_ptr, size_t bs_len, u64 val) {
    Output out(val);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `Output`

```

void FstBuilder::InsertOutput(u8 *bs_ptr, size_t bs_len, u64 val) {
    Output out(val);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `order`

```
            UnrecoverableError(
                fmt::format("Out of order key, prev {}, got {}", FormatBytes(last_.data(), last_.size()), FormatBytes(...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `out`

```
void FstBuilder::InsertOutput(u8 *bs_ptr, size_t bs_len, u64 val) {
    Output out(val);
    if (bs_len == 0) {
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `output`

```
        // the prefix *equals* the bytes given. This means it is a
        // duplicate value with no output. So we can give up here.
        //
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `outputs`

```
        // If the below assert fails, then that means we let a duplicate
        // value through even when inserting outputs.
        assert(out.IsZe...
```

[↑ Back to docs](build_impl_cpp_docs.md)


## P

### `Pop`

```
    size_t root_addr = Compile(root_node);
    unfinished_.Pop();
    IoWriteU64LE(len_, wtr_);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `prefix`

```
    }
    size_t prefix_len = unfinished_.FindCommonPrefixAndSetOutput(bs_ptr, bs_len, out);
    if (prefix_len == bs_len) {
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `prefix_len`

```
    }
    size_t prefix_len = unfinished_.FindCommonPrefixAndSetOutput(bs_ptr, bs_len, out);
    if (prefix_len == bs_len) {
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `prev`

```
            UnrecoverableError(
                fmt::format("Out of order key, prev {}, got {}", FormatBytes(last_.data(), last_.size()), FormatBytes(...
```

[↑ Back to docs](build_impl_cpp_docs.md)


## R

### `RegistryEntry`

```
    }
    RegistryEntry ent = registry_.Find(node);
    if (ent.found_)
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `registry`

```
import :fst.node;
import :fst.registry;
import :fst.writer;
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `registry_`

```
    }
    RegistryEntry ent = registry_.Find(node);
    if (ent.found_)
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `remained`

```
    size_t addr = NONE_ADDRESS;
    size_t remained = unfinished_.Len() - (istate + 1);
    for (size_t i = 0; i < remained; i++) {
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `return`

```
        unfinished_.SetRootOutput(out);
        return;
    }
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `root_addr`

```
    BuilderNode &root_node = unfinished_.TopNode();
    size_t root_addr = Compile(root_node);
    unfinished_.Pop();
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `root_node`

```
    CompileFrom(0);
    BuilderNode &root_node = unfinished_.TopNode();
    size_t root_addr = Compile(root_node);
```

[↑ Back to docs](build_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `SetRootOutput`

```
        len_ = 1; // must be first key, so length is always 1
        unfinished_.SetRootOutput(out);
        return;
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `set`

```
    if (prefix_len == bs_len) {
        // If the prefix found consumes the entire set of bytes, then
        // the prefix *equals* the bytes given. ...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `size`

```
    BuilderNode &root_node = unfinished_.TopNode();
    size_t root_addr = Compile(root_node);
    unfinished_.Pop();
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `size_t`

```
    BuilderNode &root_node = unfinished_.TopNode();
    size_t root_addr = Compile(root_node);
    unfinished_.Pop();
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `slot_`

```
    last_addr_ = wtr_.Count() - 1;
    registry_.Insert(ent.slot_, node, last_addr_);
    return last_addr_;
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `start_addr`

```
        return ent.value_;
    CompiledAddr start_addr = wtr_.Count();
    Node::Compile(wtr_, last_addr_, start_addr, node);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `static_cast`

```
        UnrecoverableError(fmt::format("FST duplicated key {}", FormatBytes(bs_ptr, bs_len)));
    size_t min_len = std::min(static_cast<size_t>(last_...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `std`

```

std::string FormatBytes(u8 *bs_data, size_t bs_len) {
    std::string output = "[";
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `string`

```

std::string FormatBytes(u8 *bs_data, size_t bs_len) {
    std::string output = "[";
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `sum`

```
    IoWriteU64LE(root_addr, wtr_);
    u32 sum = wtr_.MaskedChecksum();
    Writer &inner_writer = wtr_.GetRef();
```

[↑ Back to docs](build_impl_cpp_docs.md)


## T

### `This`

```
        // If the prefix found consumes the entire set of bytes, then
        // the prefix *equals* the bytes given. This means it is a
        // du...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `TopLastFreeze`

```
        if (addr != NONE_ADDRESS) {
            unfinished_.TopLastFreeze(addr);
        }
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `TopNode`

```
    CompileFrom(0);
    BuilderNode &root_node = unfinished_.TopNode();
    size_t root_addr = Compile(root_node);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `that`

```
        //
        // If the below assert fails, then that means we let a duplicate
        // value through even when inserting outputs.
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `then`

```
    if (prefix_len == bs_len) {
        // If the prefix found consumes the entire set of bytes, then
        // the prefix *equals* the bytes given. ...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](build_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `through`

```
        // If the below assert fails, then that means we let a duplicate
        // value through even when inserting outputs.
        assert(out.IsZe...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `trans_`

```
CompiledAddr FstBuilder::Compile(BuilderNode &node) {
    if (node.is_final_ && node.trans_.empty() && node.final_output_.IsZero()) {
        return E...
```

[↑ Back to docs](build_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (check_dupe && last_.size() == bs_len && std::memcmp(last_.data(), bs_ptr, bs_len) == 0)
        UnrecoverableError(fmt::format("FST duplicated...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `u32`

```
    IoWriteU64LE(root_addr, wtr_);
    u32 sum = wtr_.MaskedChecksum();
    Writer &inner_writer = wtr_.GetRef();
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `u64`

```

void FstBuilder::InsertOutput(u8 *bs_ptr, size_t bs_len, u64 val) {
    Output out(val);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `unfinished_`

```
    CompileFrom(0);
    BuilderNode &root_node = unfinished_.TopNode();
    size_t root_addr = Compile(root_node);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](build_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `val`

```

void FstBuilder::InsertOutput(u8 *bs_ptr, size_t bs_len, u64 val) {
    Output out(val);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `value`

```
        // the prefix *equals* the bytes given. This means it is a
        // duplicate value with no output. So we can give up here.
        //
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `value_`

```
    if (ent.found_)
        return ent.value_;
    CompiledAddr start_addr = wtr_.Count();
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `void`

```

void FstBuilder::Finish() {
    CompileFrom(0);
```

[↑ Back to docs](build_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `Writer`

```
    u32 sum = wtr_.MaskedChecksum();
    Writer &inner_writer = wtr_.GetRef();
    IoWriteU32LE(sum, inner_writer);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `when`

```
        // If the below assert fails, then that means we let a duplicate
        // value through even when inserting outputs.
        assert(out.IsZe...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `writer`

```
import :fst.registry;
import :fst.writer;

```

[↑ Back to docs](build_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `wtr_`

```
    unfinished_.Pop();
    IoWriteU64LE(len_, wtr_);
    IoWriteU64LE(root_addr, wtr_);
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](build_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](build_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
