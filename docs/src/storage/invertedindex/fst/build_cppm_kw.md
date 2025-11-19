# Keywords Index: build.cppm

**Source:** `src/storage/invertedindex/fst/build.cppm`
**Total Keywords:** 354

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](build_cppm_docs.md)

### `Add`

```

    void LastCompiled(CompiledAddr addr) {
        if (last_.present_) {
```

[↑ Back to docs](build_cppm_docs.md)

### `AddOutputPrefix`

```

    void AddOutputPrefix(Output prefix) {
        if (node_.is_final_) {
```

[↑ Back to docs](build_cppm_docs.md)

### `AddSuffix`

```

    void AddSuffix(u8 *bs_ptr, size_t bs_len, Output out) {
        if (bs_len == 0)
```

[↑ Back to docs](build_cppm_docs.md)

### `Adding`

```
///
/// 1. All keys must be added in lexicographic order. Adding a key out of order
///    will result in an error. Additionally, adding a duplicate k...
```

[↑ Back to docs](build_cppm_docs.md)

### `Additionally`

```
/// 1. All keys must be added in lexicographic order. Adding a key out of order
///    will result in an error. Additionally, adding a duplicate key w...
```

[↑ Back to docs](build_cppm_docs.md)

### `Adds`

```

    /// Adds a byte string to this FST with a zero output value.
    void Add(u8 *bs_ptr, size_t bs_len) {
```

[↑ Back to docs](build_cppm_docs.md)

### `After`

```
    /// A finished node is one that has been compiled and written to `wtr`.
    /// After this point, the node is considered immutable and will never
...
```

[↑ Back to docs](build_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_cppm_docs.md)

### `about`

```
/// compression ratio. Currently, the implementation hard codes this trade off
/// which can result in about 5-20MB of heap usage during construction....
```

[↑ Back to docs](build_cppm_docs.md)

### `achieves`

```
/// the size of the fst, which defeats some of the benefit of streaming
/// it to disk. In practice, a small bounded amount of memory achieves
/// clo...
```

[↑ Back to docs](build_cppm_docs.md)

### `actually`

```
    /// to the previously compiled node. (The previously compiled node in
    /// this case actually corresponds to the next state for the transition,...
```

[↑ Back to docs](build_cppm_docs.md)

### `add_prefix`

```
            Output common_pre = t.out_.Prefix(out);
            Output add_prefix = t.out_.Sub(common_pre);
            out = out.Sub(common_pre);
```

[↑ Back to docs](build_cppm_docs.md)

### `added`

```
///
/// 1. All keys must be added in lexicographic order. Adding a key out of order
///    will result in an error. Additionally, adding a duplicate k...
```

[↑ Back to docs](build_cppm_docs.md)

### `adding`

```
/// 1. All keys must be added in lexicographic order. Adding a key out of order
///    will result in an error. Additionally, adding a duplicate key w...
```

[↑ Back to docs](build_cppm_docs.md)

### `addr`

```

    void LastCompiled(CompiledAddr addr) {
        if (last_.present_) {
```

[↑ Back to docs](build_cppm_docs.md)

### `address`

```
    std::vector<u8> last_;
    /// The address of the last compiled node.
    ///
```

[↑ Back to docs](build_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_cppm_docs.md)

### `algorithmic`

```
///
/// The algorithmic complexity of fst construction is `O(n)` where `n` is the
/// number of elements added to the fst.
```

[↑ Back to docs](build_cppm_docs.md)

### `also`

```
///    will result in an error. Additionally, adding a duplicate key with an
///    output value will also result in an error. That is, once a key is
...
```

[↑ Back to docs](build_cppm_docs.md)

### `amount`

```
/// With that said, the builder does use memory, but **memory usage is bounded
/// to a constant size**. The amount of memory used trades off with the...
```

[↑ Back to docs](build_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](build_cppm_docs.md)

### `any`

```
///    deleted.
/// 2. The representation of an fst is streamed to *any* `io::Write` as it is
///    built. For an in memory representation, this can ...
```

[↑ Back to docs](build_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_cppm_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](build_cppm_docs.md)

### `associated`

```
///    output value will also result in an error. That is, once a key is
///    associated with a value, that association can never be modified or
///...
```

[↑ Back to docs](build_cppm_docs.md)

### `association`

```
///    output value will also result in an error. That is, once a key is
///    associated with a value, that association can never be modified or
///...
```

[↑ Back to docs](build_cppm_docs.md)

### `auto`

```
        assert(stack_.size() >= 1);
        auto &unfinished = stack_[0];
        unfinished.node_.is_final_ = true;
```

[↑ Back to docs](build_cppm_docs.md)

### `average`

```
///
/// This is not your average everyday builder. It has two important qualities
/// that make it a bit unique from what you might expect:
```

[↑ Back to docs](build_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](build_cppm_docs.md)

### `BuilderNode`

```

struct BuilderNodeUnfinished {
    BuilderNode node_;
```

[↑ Back to docs](build_cppm_docs.md)

### `BuilderNodeUnfinished`

```

struct BuilderNodeUnfinished {
    BuilderNode node_;
```

[↑ Back to docs](build_cppm_docs.md)

### `BytesWritten`

```

    u64 BytesWritten() { return wtr_.Count(); }

```

[↑ Back to docs](build_cppm_docs.md)

### `back`

```
        if (last_.present_) {
            node_.trans_.emplace_back(last_.inp_, last_.out_, addr);
            last_.present_ = false;
```

[↑ Back to docs](build_cppm_docs.md)

### `because`

```
///
/// Point (2) is especially important because it means that an fst can be
/// constructed *without storing the entire fst in memory*. Namely, sinc...
```

[↑ Back to docs](build_cppm_docs.md)

### `been`

```
    ///
    /// A finished node is one that has been compiled and written to `wtr`.
    /// After this point, the node is considered immutable and wil...
```

[↑ Back to docs](build_cppm_docs.md)

### `benefit`

```
/// Guaranteeing a maximal compression ratio requires memory proportional to
/// the size of the fst, which defeats some of the benefit of streaming
/...
```

[↑ Back to docs](build_cppm_docs.md)

### `bit`

```
/// This is not your average everyday builder. It has two important qualities
/// that make it a bit unique from what you might expect:
///
```

[↑ Back to docs](build_cppm_docs.md)

### `bool`

```
struct LastTransition {
    bool present_{false};
    u8 inp_{0};
```

[↑ Back to docs](build_cppm_docs.md)

### `bounded`

```
///
/// With that said, the builder does use memory, but **memory usage is bounded
/// to a constant size**. The amount of memory used trades off with...
```

[↑ Back to docs](build_cppm_docs.md)

### `break`

```
            if (i >= stack_.size())
                break;
            auto &t = stack_[i].last_;
```

[↑ Back to docs](build_cppm_docs.md)

### `bs_len`

```

    void AddSuffix(u8 *bs_ptr, size_t bs_len, Output out) {
        if (bs_len == 0)
```

[↑ Back to docs](build_cppm_docs.md)

### `bs_ptr`

```

    void AddSuffix(u8 *bs_ptr, size_t bs_len, Output out) {
        if (bs_len == 0)
```

[↑ Back to docs](build_cppm_docs.md)

### `buffering`

```
    ///
    /// No internal buffering is done.
    CountingWriter wtr_;
```

[↑ Back to docs](build_cppm_docs.md)

### `build`

```

export module infinity_core:fst.build;

```

[↑ Back to docs](build_cppm_docs.md)

### `builder`

```

/// A builder for creating a finite state transducer.
///
```

[↑ Back to docs](build_cppm_docs.md)

### `built`

```
/// 2. The representation of an fst is streamed to *any* `io::Write` as it is
///    built. For an in memory representation, this can be a `Vec<u8>`.
...
```

[↑ Back to docs](build_cppm_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](build_cppm_docs.md)

### `byte`

```

import :fst.bytes;
import :fst.node;
```

[↑ Back to docs](build_cppm_docs.md)

### `bytes`

```

import :fst.bytes;
import :fst.node;
```

[↑ Back to docs](build_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](build_cppm_docs.md)

### `Cat`

```
        if (node_.is_final_) {
            node_.final_output_ = prefix.Cat(node_.final_output_);
        }
```

[↑ Back to docs](build_cppm_docs.md)

### `CheckLastKey`

```
    void Add(u8 *bs_ptr, size_t bs_len) {
        CheckLastKey(bs_ptr, bs_len, false);
        InsertOutput(bs_ptr, bs_len, 0);
```

[↑ Back to docs](build_cppm_docs.md)

### `Compile`

```

    void LastCompiled(CompiledAddr addr) {
        if (last_.present_) {
```

[↑ Back to docs](build_cppm_docs.md)

### `CompileFrom`

```
    void InsertOutput(u8 *bs_ptr, size_t bs_len, u64 val);
    void CompileFrom(size_t istate);
    CompiledAddr Compile(BuilderNode &node);
```

[↑ Back to docs](build_cppm_docs.md)

### `CompiledAddr`

```

    void LastCompiled(CompiledAddr addr) {
        if (last_.present_) {
```

[↑ Back to docs](build_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_cppm_docs.md)

### `Count`

```
    /// No internal buffering is done.
    CountingWriter wtr_;
    /// The stack of unfinished nodes.
```

[↑ Back to docs](build_cppm_docs.md)

### `CountingWriter`

```
    /// No internal buffering is done.
    CountingWriter wtr_;
    /// The stack of unfinished nodes.
```

[↑ Back to docs](build_cppm_docs.md)

### `Currently`

```
/// to a constant size**. The amount of memory used trades off with the
/// compression ratio. Currently, the implementation hard codes this trade off...
```

[↑ Back to docs](build_cppm_docs.md)

### `can`

```
///    output value will also result in an error. That is, once a key is
///    associated with a value, that association can never be modified or
///...
```

[↑ Back to docs](build_cppm_docs.md)

### `case`

```
    /// to the previously compiled node. (The previously compiled node in
    /// this case actually corresponds to the next state for the transition,...
```

[↑ Back to docs](build_cppm_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](build_cppm_docs.md)

### `change`

```
    /// After this point, the node is considered immutable and will never
    /// change.
    Registry<BuilderNode, CompiledAddr> registry_;
```

[↑ Back to docs](build_cppm_docs.md)

### `check_dupe`

```
    CompiledAddr Compile(BuilderNode &node);
    void CheckLastKey(u8 *bs_ptr, size_t bs_len, bool check_dupe);
};
```

[↑ Back to docs](build_cppm_docs.md)

### `class`

```
/// number of elements added to the fst.
export class FstBuilder {
private:
```

[↑ Back to docs](build_cppm_docs.md)

### `close`

```
/// it to disk. In practice, a small bounded amount of memory achieves
/// close-to-minimal compression ratios.)
///
```

[↑ Back to docs](build_cppm_docs.md)

### `codes`

```
/// to a constant size**. The amount of memory used trades off with the
/// compression ratio. Currently, the implementation hard codes this trade off...
```

[↑ Back to docs](build_cppm_docs.md)

### `common_len`

```
        size_t i = 0;
        size_t common_len = std::min(bs_len, static_cast<size_t>(stack_.size() - 1));
        for (; i < common_len; i++) {
```

[↑ Back to docs](build_cppm_docs.md)

### `common_pre`

```
                break;
            Output common_pre = t.out_.Prefix(out);
            Output add_prefix = t.out_.Sub(common_pre);
```

[↑ Back to docs](build_cppm_docs.md)

### `compiled`

```
    ///
    /// A finished node is one that has been compiled and written to `wtr`.
    /// After this point, the node is considered immutable and wil...
```

[↑ Back to docs](build_cppm_docs.md)

### `completion`

```
    /// Finishes the construction of the fst and flushes the underlying
    /// writer. After completion, the data written to `W` may be read using
  ...
```

[↑ Back to docs](build_cppm_docs.md)

### `complexity`

```
///
/// The algorithmic complexity of fst construction is `O(n)` where `n` is the
/// number of elements added to the fst.
```

[↑ Back to docs](build_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](build_cppm_docs.md)

### `compression`

```
/// to a constant size**. The amount of memory used trades off with the
/// compression ratio. Currently, the implementation hard codes this trade off...
```

[↑ Back to docs](build_cppm_docs.md)

### `considered`

```
    /// A finished node is one that has been compiled and written to `wtr`.
    /// After this point, the node is considered immutable and will never
...
```

[↑ Back to docs](build_cppm_docs.md)

### `constant`

```
/// With that said, the builder does use memory, but **memory usage is bounded
/// to a constant size**. The amount of memory used trades off with the...
```

[↑ Back to docs](build_cppm_docs.md)

### `constructed`

```
/// Point (2) is especially important because it means that an fst can be
/// constructed *without storing the entire fst in memory*. Namely, since it...
```

[↑ Back to docs](build_cppm_docs.md)

### `construction`

```
/// compression ratio. Currently, the implementation hard codes this trade off
/// which can result in about 5-20MB of heap usage during construction....
```

[↑ Back to docs](build_cppm_docs.md)

### `constructor`

```
    /// writer. After completion, the data written to `W` may be read using
    /// one of `Fst`'s constructor methods.
    void Finish();
```

[↑ Back to docs](build_cppm_docs.md)

### `convertible`

```
    ///
    /// Keys must be convertible to byte strings. Values must be a `u64`, which
    /// is a restriction of the current implementation of fini...
```

[↑ Back to docs](build_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](build_cppm_docs.md)

### `corresponds`

```
    /// to the previously compiled node. (The previously compiled node in
    /// this case actually corresponds to the next state for the transition,...
```

[↑ Back to docs](build_cppm_docs.md)

### `could`

```
    ///
    /// An unfinished node is a node that could potentially have a new
    /// transition added to it when a new word is added to the dictiona...
```

[↑ Back to docs](build_cppm_docs.md)

### `creating`

```

/// A builder for creating a finite state transducer.
///
```

[↑ Back to docs](build_cppm_docs.md)

### `current`

```
    /// Keys must be convertible to byte strings. Values must be a `u64`, which
    /// is a restriction of the current implementation of finite state...
```

[↑ Back to docs](build_cppm_docs.md)


## D

### `data`

```
private:
    /// The FST raw data is written directly to `wtr`.
    ///
```

[↑ Back to docs](build_cppm_docs.md)

### `day`

```
///
/// This is not your average everyday builder. It has two important qualities
/// that make it a bit unique from what you might expect:
```

[↑ Back to docs](build_cppm_docs.md)

### `default`

```
    Output out_{0};
    LastTransition() = default;
    LastTransition(u8 inp, Output out) : present_(true), inp_(inp), out_(out) {};
```

[↑ Back to docs](build_cppm_docs.md)

### `defeats`

```
/// Guaranteeing a maximal compression ratio requires memory proportional to
/// the size of the fst, which defeats some of the benefit of streaming
/...
```

[↑ Back to docs](build_cppm_docs.md)

### `deleted`

```
///    associated with a value, that association can never be modified or
///    deleted.
/// 2. The representation of an fst is streamed to *any* `io...
```

[↑ Back to docs](build_cppm_docs.md)

### `dictionary`

```
    /// An unfinished node is a node that could potentially have a new
    /// transition added to it when a new word is added to the dictionary.
    ...
```

[↑ Back to docs](build_cppm_docs.md)

### `directly`

```
/// constructed *without storing the entire fst in memory*. Namely, since it
/// works with any `io::Write`, it can be streamed directly to a file.
//...
```

[↑ Back to docs](build_cppm_docs.md)

### `disk`

```
/// the size of the fst, which defeats some of the benefit of streaming
/// it to disk. In practice, a small bounded amount of memory achieves
/// clo...
```

[↑ Back to docs](build_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](build_cppm_docs.md)

### `does`

```
///
/// With that said, the builder does use memory, but **memory usage is bounded
/// to a constant size**. The amount of memory used trades off with...
```

[↑ Back to docs](build_cppm_docs.md)

### `done`

```
    ///
    /// No internal buffering is done.
    CountingWriter wtr_;
```

[↑ Back to docs](build_cppm_docs.md)

### `duplicate`

```
/// 1. All keys must be added in lexicographic order. Adding a key out of order
///    will result in an error. Additionally, adding a duplicate key w...
```

[↑ Back to docs](build_cppm_docs.md)

### `during`

```
/// compression ratio. Currently, the implementation hard codes this trade off
/// which can result in about 5-20MB of heap usage during construction....
```

[↑ Back to docs](build_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](build_cppm_docs.md)

### `elements`

```
/// The algorithmic complexity of fst construction is `O(n)` where `n` is the
/// number of elements added to the fst.
export class FstBuilder {
```

[↑ Back to docs](build_cppm_docs.md)

### `emplace_back`

```
        if (last_.present_) {
            node_.trans_.emplace_back(last_.inp_, last_.out_, addr);
            last_.present_ = false;
```

[↑ Back to docs](build_cppm_docs.md)

### `enforce`

```
    ///
    /// This is used to enforce the invariant that words are added in sorted
    /// order.
```

[↑ Back to docs](build_cppm_docs.md)

### `entire`

```
/// Point (2) is especially important because it means that an fst can be
/// constructed *without storing the entire fst in memory*. Namely, since it...
```

[↑ Back to docs](build_cppm_docs.md)

### `equal`

```
    ///
    /// If a key is inserted that is less than or equal to any previous key
    /// added, then an error is returned. Similarly, if there was ...
```

[↑ Back to docs](build_cppm_docs.md)

### `error`

```
/// 1. All keys must be added in lexicographic order. Adding a key out of order
///    will result in an error. Additionally, adding a duplicate key w...
```

[↑ Back to docs](build_cppm_docs.md)

### `especially`

```
///
/// Point (2) is especially important because it means that an fst can be
/// constructed *without storing the entire fst in memory*. Namely, sinc...
```

[↑ Back to docs](build_cppm_docs.md)

### `everyday`

```
///
/// This is not your average everyday builder. It has two important qualities
/// that make it a bit unique from what you might expect:
```

[↑ Back to docs](build_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](build_cppm_docs.md)

### `expanded`

```
    /// is a restriction of the current implementation of finite state
    /// transducers. (Values may one day be expanded to other types.)
    ///
```

[↑ Back to docs](build_cppm_docs.md)

### `expect`

```
/// This is not your average everyday builder. It has two important qualities
/// that make it a bit unique from what you might expect:
///
```

[↑ Back to docs](build_cppm_docs.md)

### `export`

```

export module infinity_core:fst.build;

```

[↑ Back to docs](build_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](build_cppm_docs.md)


## F

### `FST`

```
private:
    /// The FST raw data is written directly to `wtr`.
    ///
```

[↑ Back to docs](build_cppm_docs.md)

### `FindCommonPrefix`

```

    size_t FindCommonPrefix(u8 *bs_ptr, size_t bs_len) {
        size_t i = 0;
```

[↑ Back to docs](build_cppm_docs.md)

### `FindCommonPrefixAndSetOutput`

```

    size_t FindCommonPrefixAndSetOutput(u8 *bs_ptr, size_t bs_len, Output &out) {
        assert(stack_.size() >= 1);
```

[↑ Back to docs](build_cppm_docs.md)

### `Finish`

```

    /// Finishes the construction of the fst and flushes the underlying
    /// writer. After completion, the data written to `W` may be read using
```

[↑ Back to docs](build_cppm_docs.md)

### `Finishes`

```

    /// Finishes the construction of the fst and flushes the underlying
    /// writer. After completion, the data written to `W` may be read using
```

[↑ Back to docs](build_cppm_docs.md)

### `For`

```
/// 2. The representation of an fst is streamed to *any* `io::Write` as it is
///    built. For an in memory representation, this can be a `Vec<u8>`.
...
```

[↑ Back to docs](build_cppm_docs.md)

### `Fst`

```
/// number of elements added to the fst.
export class FstBuilder {
private:
```

[↑ Back to docs](build_cppm_docs.md)

### `FstBuilder`

```
/// number of elements added to the fst.
export class FstBuilder {
private:
```

[↑ Back to docs](build_cppm_docs.md)

### `FstType`

```
public:
    FstBuilder(Writer &wtr, FstType ty = 0) : wtr_(wtr), registry_(16), last_addr_(NONE_ADDRESS), len_(0) {
        IoWriteU64LE(VERSION, wtr_...
```

[↑ Back to docs](build_cppm_docs.md)

### `false`

```
struct LastTransition {
    bool present_{false};
    u8 inp_{0};
```

[↑ Back to docs](build_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](build_cppm_docs.md)

### `final_output_`

```
        if (node_.is_final_) {
            node_.final_output_ = prefix.Cat(node_.final_output_);
        }
```

[↑ Back to docs](build_cppm_docs.md)

### `finished`

```

struct BuilderNodeUnfinished {
    BuilderNode node_;
```

[↑ Back to docs](build_cppm_docs.md)

### `finite`

```

/// A builder for creating a finite state transducer.
///
```

[↑ Back to docs](build_cppm_docs.md)

### `flushes`

```

    /// Finishes the construction of the fst and flushes the underlying
    /// writer. After completion, the data written to `W` may be read using
```

[↑ Back to docs](build_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](build_cppm_docs.md)

### `from`

```
/// This is not your average everyday builder. It has two important qualities
/// that make it a bit unique from what you might expect:
///
```

[↑ Back to docs](build_cppm_docs.md)

### `fst`

```

export module infinity_core:fst.build;

```

[↑ Back to docs](build_cppm_docs.md)


## G

### `GetRef`

```

    Writer &GetWriter() { return wtr_.GetRef(); }

```

[↑ Back to docs](build_cppm_docs.md)

### `GetWriter`

```

    Writer &GetWriter() { return wtr_.GetRef(); }

```

[↑ Back to docs](build_cppm_docs.md)

### `Guaranteeing`

```
/// which can result in about 5-20MB of heap usage during construction. (N.B.
/// Guaranteeing a maximal compression ratio requires memory proportiona...
```

[↑ Back to docs](build_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](build_cppm_docs.md)


## H

### `hard`

```
/// to a constant size**. The amount of memory used trades off with the
/// compression ratio. Currently, the implementation hard codes this trade off...
```

[↑ Back to docs](build_cppm_docs.md)

### `has`

```
///
/// This is not your average everyday builder. It has two important qualities
/// that make it a bit unique from what you might expect:
```

[↑ Back to docs](build_cppm_docs.md)

### `have`

```
    ///
    /// An unfinished node is a node that could potentially have a new
    /// transition added to it when a new word is added to the dictiona...
```

[↑ Back to docs](build_cppm_docs.md)

### `heap`

```
/// compression ratio. Currently, the implementation hard codes this trade off
/// which can result in about 5-20MB of heap usage during construction....
```

[↑ Back to docs](build_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_cppm_docs.md)

### `Insert`

```
        CheckLastKey(bs_ptr, bs_len, false);
        InsertOutput(bs_ptr, bs_len, 0);
    }
```

[↑ Back to docs](build_cppm_docs.md)

### `InsertOutput`

```
        CheckLastKey(bs_ptr, bs_len, false);
        InsertOutput(bs_ptr, bs_len, 0);
    }
```

[↑ Back to docs](build_cppm_docs.md)

### `IoWriteU64LE`

```
    FstBuilder(Writer &wtr, FstType ty = 0) : wtr_(wtr), registry_(16), last_addr_(NONE_ADDRESS), len_(0) {
        IoWriteU64LE(VERSION, wtr_);
     ...
```

[↑ Back to docs](build_cppm_docs.md)

### `IsZero`

```
            out = out.Sub(common_pre);
            if (!add_prefix.IsZero()) {
                t.out_ = common_pre;
```

[↑ Back to docs](build_cppm_docs.md)

### `immutable`

```
    /// A finished node is one that has been compiled and written to `wtr`.
    /// After this point, the node is considered immutable and will never
...
```

[↑ Back to docs](build_cppm_docs.md)

### `implementation`

```
/// to a constant size**. The amount of memory used trades off with the
/// compression ratio. Currently, the implementation hard codes this trade off...
```

[↑ Back to docs](build_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](build_cppm_docs.md)

### `import`

```

import :fst.bytes;
import :fst.node;
```

[↑ Back to docs](build_cppm_docs.md)

### `important`

```
///
/// This is not your average everyday builder. It has two important qualities
/// that make it a bit unique from what you might expect:
```

[↑ Back to docs](build_cppm_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](build_cppm_docs.md)

### `infinity`

```

export module infinity_core:fst.build;

```

[↑ Back to docs](build_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:fst.build;

```

[↑ Back to docs](build_cppm_docs.md)

### `inp`

```
    bool present_{false};
    u8 inp_{0};
    Output out_{0};
```

[↑ Back to docs](build_cppm_docs.md)

### `inp_`

```
    bool present_{false};
    u8 inp_{0};
    Output out_{0};
```

[↑ Back to docs](build_cppm_docs.md)

### `inserted`

```
    ///
    /// If a key is inserted that is less than or equal to any previous key
    /// added, then an error is returned. Similarly, if there was ...
```

[↑ Back to docs](build_cppm_docs.md)

### `internal`

```
    ///
    /// No internal buffering is done.
    CountingWriter wtr_;
```

[↑ Back to docs](build_cppm_docs.md)

### `into`

```

    /// Insert a new key-value pair into the fst.
    ///
```

[↑ Back to docs](build_cppm_docs.md)

### `invariant`

```
    ///
    /// This is used to enforce the invariant that words are added in sorted
    /// order.
```

[↑ Back to docs](build_cppm_docs.md)

### `is_final`

```
    void AddOutputPrefix(Output prefix) {
        if (node_.is_final_) {
            node_.final_output_ = prefix.Cat(node_.final_output_);
```

[↑ Back to docs](build_cppm_docs.md)

### `is_final_`

```
    void AddOutputPrefix(Output prefix) {
        if (node_.is_final_) {
            node_.final_output_ = prefix.Cat(node_.final_output_);
```

[↑ Back to docs](build_cppm_docs.md)

### `istate`

```
    void InsertOutput(u8 *bs_ptr, size_t bs_len, u64 val);
    void CompileFrom(size_t istate);
    CompiledAddr Compile(BuilderNode &node);
```

[↑ Back to docs](build_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](build_cppm_docs.md)

### `Keys`

```
    ///
    /// Keys must be convertible to byte strings. Values must be a `u64`, which
    /// is a restriction of the current implementation of fini...
```

[↑ Back to docs](build_cppm_docs.md)

### `key`

```
///
/// 1. All keys must be added in lexicographic order. Adding a key out of order
///    will result in an error. Additionally, adding a duplicate k...
```

[↑ Back to docs](build_cppm_docs.md)

### `keys`

```
///
/// 1. All keys must be added in lexicographic order. Adding a key out of order
///    will result in an error. Additionally, adding a duplicate k...
```

[↑ Back to docs](build_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_cppm_docs.md)

### `LastCompiled`

```

    void LastCompiled(CompiledAddr addr) {
        if (last_.present_) {
```

[↑ Back to docs](build_cppm_docs.md)

### `LastTransition`

```

struct LastTransition {
    bool present_{false};
```

[↑ Back to docs](build_cppm_docs.md)

### `Len`

```

    size_t Len() { return stack_.size(); }

```

[↑ Back to docs](build_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](build_cppm_docs.md)

### `last`

```
    BuilderNode node_;
    LastTransition last_;

```

[↑ Back to docs](build_cppm_docs.md)

### `last_`

```
    BuilderNode node_;
    LastTransition last_;

```

[↑ Back to docs](build_cppm_docs.md)

### `last_addr_`

```
    /// since states are compiled in reverse.)
    CompiledAddr last_addr_;
    /// The number of keys added.
```

[↑ Back to docs](build_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_cppm_docs.md)

### `len`

```

    void AddSuffix(u8 *bs_ptr, size_t bs_len, Output out) {
        if (bs_len == 0)
```

[↑ Back to docs](build_cppm_docs.md)

### `len_`

```
    /// The number of keys added.
    size_t len_;

```

[↑ Back to docs](build_cppm_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_cppm_docs.md)

### `lexicographic`

```
///
/// 1. All keys must be added in lexicographic order. Adding a key out of order
///    will result in an error. Additionally, adding a duplicate k...
```

[↑ Back to docs](build_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](build_cppm_docs.md)


## M

### `make`

```
/// This is not your average everyday builder. It has two important qualities
/// that make it a bit unique from what you might expect:
///
```

[↑ Back to docs](build_cppm_docs.md)

### `map`

```
    UnfinishedNodes unfinished_;
    /// A map of finished nodes.
    ///
```

[↑ Back to docs](build_cppm_docs.md)

### `maximal`

```
/// which can result in about 5-20MB of heap usage during construction. (N.B.
/// Guaranteeing a maximal compression ratio requires memory proportiona...
```

[↑ Back to docs](build_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](build_cppm_docs.md)

### `means`

```
///
/// Point (2) is especially important because it means that an fst can be
/// constructed *without storing the entire fst in memory*. Namely, sinc...
```

[↑ Back to docs](build_cppm_docs.md)

### `memory`

```
/// 2. The representation of an fst is streamed to *any* `io::Write` as it is
///    built. For an in memory representation, this can be a `Vec<u8>`.
...
```

[↑ Back to docs](build_cppm_docs.md)

### `methods`

```
    /// writer. After completion, the data written to `W` may be read using
    /// one of `Fst`'s constructor methods.
    void Finish();
```

[↑ Back to docs](build_cppm_docs.md)

### `might`

```
/// This is not your average everyday builder. It has two important qualities
/// that make it a bit unique from what you might expect:
///
```

[↑ Back to docs](build_cppm_docs.md)

### `min`

```
        size_t i = 0;
        size_t common_len = std::min(bs_len, static_cast<size_t>(stack_.size() - 1));
        for (; i < common_len; i++) {
```

[↑ Back to docs](build_cppm_docs.md)

### `minimal`

```
/// it to disk. In practice, a small bounded amount of memory achieves
/// close-to-minimal compression ratios.)
///
```

[↑ Back to docs](build_cppm_docs.md)

### `modified`

```
///    output value will also result in an error. That is, once a key is
///    associated with a value, that association can never be modified or
///...
```

[↑ Back to docs](build_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](build_cppm_docs.md)

### `must`

```
///
/// 1. All keys must be added in lexicographic order. Adding a key out of order
///    will result in an error. Additionally, adding a duplicate k...
```

[↑ Back to docs](build_cppm_docs.md)


## N

### `NONE_ADDRESS`

```
public:
    FstBuilder(Writer &wtr, FstType ty = 0) : wtr_(wtr), registry_(16), last_addr_(NONE_ADDRESS), len_(0) {
        IoWriteU64LE(VERSION, wtr_...
```

[↑ Back to docs](build_cppm_docs.md)

### `Namely`

```
/// Point (2) is especially important because it means that an fst can be
/// constructed *without storing the entire fst in memory*. Namely, since it...
```

[↑ Back to docs](build_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](build_cppm_docs.md)

### `never`

```
///    output value will also result in an error. That is, once a key is
///    associated with a value, that association can never be modified or
///...
```

[↑ Back to docs](build_cppm_docs.md)

### `new`

```
    ///
    /// An unfinished node is a node that could potentially have a new
    /// transition added to it when a new word is added to the dictiona...
```

[↑ Back to docs](build_cppm_docs.md)

### `next`

```
    /// to the previously compiled node. (The previously compiled node in
    /// this case actually corresponds to the next state for the transition,...
```

[↑ Back to docs](build_cppm_docs.md)

### `node`

```
import :fst.bytes;
import :fst.node;
import :fst.registry;
```

[↑ Back to docs](build_cppm_docs.md)

### `node_`

```
struct BuilderNodeUnfinished {
    BuilderNode node_;
    LastTransition last_;
```

[↑ Back to docs](build_cppm_docs.md)

### `nodes`

```
    CountingWriter wtr_;
    /// The stack of unfinished nodes.
    ///
```

[↑ Back to docs](build_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](build_cppm_docs.md)

### `ntrans`

```
        }
        size_t ntrans = node_.trans_.size();
        for (size_t i = 0; i < ntrans; i++) {
```

[↑ Back to docs](build_cppm_docs.md)

### `number`

```
/// The algorithmic complexity of fst construction is `O(n)` where `n` is the
/// number of elements added to the fst.
export class FstBuilder {
```

[↑ Back to docs](build_cppm_docs.md)


## O

### `Output`

```
    u8 inp_{0};
    Output out_{0};
    LastTransition() = default;
```

[↑ Back to docs](build_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](build_cppm_docs.md)

### `off`

```
/// With that said, the builder does use memory, but **memory usage is bounded
/// to a constant size**. The amount of memory used trades off with the...
```

[↑ Back to docs](build_cppm_docs.md)

### `once`

```
///    will result in an error. Additionally, adding a duplicate key with an
///    output value will also result in an error. That is, once a key is
...
```

[↑ Back to docs](build_cppm_docs.md)

### `one`

```
    ///
    /// No internal buffering is done.
    CountingWriter wtr_;
```

[↑ Back to docs](build_cppm_docs.md)

### `optimize`

```
    ///
    /// This is used to optimize states with one transition that point
    /// to the previously compiled node. (The previously compiled node ...
```

[↑ Back to docs](build_cppm_docs.md)

### `order`

```
///
/// 1. All keys must be added in lexicographic order. Adding a key out of order
///    will result in an error. Additionally, adding a duplicate k...
```

[↑ Back to docs](build_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_cppm_docs.md)

### `other`

```
    /// is a restriction of the current implementation of finite state
    /// transducers. (Values may one day be expanded to other types.)
    ///
```

[↑ Back to docs](build_cppm_docs.md)

### `out`

```
    u8 inp_{0};
    Output out_{0};
    LastTransition() = default;
```

[↑ Back to docs](build_cppm_docs.md)

### `out_`

```
    u8 inp_{0};
    Output out_{0};
    LastTransition() = default;
```

[↑ Back to docs](build_cppm_docs.md)

### `output`

```
        if (node_.is_final_) {
            node_.final_output_ = prefix.Cat(node_.final_output_);
        }
```

[↑ Back to docs](build_cppm_docs.md)


## P

### `Point`

```
///
/// Point (2) is especially important because it means that an fst can be
/// constructed *without storing the entire fst in memory*. Namely, sinc...
```

[↑ Back to docs](build_cppm_docs.md)

### `Pop`

```

    void Pop() { return stack_.pop_back(); }

```

[↑ Back to docs](build_cppm_docs.md)

### `Prefix`

```

    void AddOutputPrefix(Output prefix) {
        if (node_.is_final_) {
```

[↑ Back to docs](build_cppm_docs.md)

### `PushEmpty`

```
        stack_.reserve(256);
        PushEmpty(false);
    }
```

[↑ Back to docs](build_cppm_docs.md)

### `pair`

```

    /// Insert a new key-value pair into the fst.
    ///
```

[↑ Back to docs](build_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](build_cppm_docs.md)

### `point`

```
    /// A finished node is one that has been compiled and written to `wtr`.
    /// After this point, the node is considered immutable and will never
...
```

[↑ Back to docs](build_cppm_docs.md)

### `pop_back`

```

    void Pop() { return stack_.pop_back(); }

```

[↑ Back to docs](build_cppm_docs.md)

### `potentially`

```
    ///
    /// An unfinished node is a node that could potentially have a new
    /// transition added to it when a new word is added to the dictiona...
```

[↑ Back to docs](build_cppm_docs.md)

### `practice`

```
/// the size of the fst, which defeats some of the benefit of streaming
/// it to disk. In practice, a small bounded amount of memory achieves
/// clo...
```

[↑ Back to docs](build_cppm_docs.md)

### `prefix`

```

    void AddOutputPrefix(Output prefix) {
        if (node_.is_final_) {
```

[↑ Back to docs](build_cppm_docs.md)

### `present_`

```
struct LastTransition {
    bool present_{false};
    u8 inp_{0};
```

[↑ Back to docs](build_cppm_docs.md)

### `previous`

```
    /// This is used to optimize states with one transition that point
    /// to the previously compiled node. (The previously compiled node in
    /...
```

[↑ Back to docs](build_cppm_docs.md)

### `previously`

```
    /// This is used to optimize states with one transition that point
    /// to the previously compiled node. (The previously compiled node in
    /...
```

[↑ Back to docs](build_cppm_docs.md)

### `private`

```
export class FstBuilder {
private:
    /// The FST raw data is written directly to `wtr`.
```

[↑ Back to docs](build_cppm_docs.md)

### `problem`

```
    /// If a key is inserted that is less than or equal to any previous key
    /// added, then an error is returned. Similarly, if there was a proble...
```

[↑ Back to docs](build_cppm_docs.md)

### `proportional`

```
/// which can result in about 5-20MB of heap usage during construction. (N.B.
/// Guaranteeing a maximal compression ratio requires memory proportiona...
```

[↑ Back to docs](build_cppm_docs.md)

### `public`

```

public:
    FstBuilder(Writer &wtr, FstType ty = 0) : wtr_(wtr), registry_(16), last_addr_(NONE_ADDRESS), len_(0) {
```

[↑ Back to docs](build_cppm_docs.md)


## Q

### `qualities`

```
///
/// This is not your average everyday builder. It has two important qualities
/// that make it a bit unique from what you might expect:
```

[↑ Back to docs](build_cppm_docs.md)


## R

### `Registry`

```
    /// change.
    Registry<BuilderNode, CompiledAddr> registry_;
    /// The last word added.
```

[↑ Back to docs](build_cppm_docs.md)

### `ratio`

```
/// to a constant size**. The amount of memory used trades off with the
/// compression ratio. Currently, the implementation hard codes this trade off...
```

[↑ Back to docs](build_cppm_docs.md)

### `ratios`

```
/// it to disk. In practice, a small bounded amount of memory achieves
/// close-to-minimal compression ratios.)
///
```

[↑ Back to docs](build_cppm_docs.md)

### `raw`

```
private:
    /// The FST raw data is written directly to `wtr`.
    ///
```

[↑ Back to docs](build_cppm_docs.md)

### `read`

```
    /// Finishes the construction of the fst and flushes the underlying
    /// writer. After completion, the data written to `W` may be read using
  ...
```

[↑ Back to docs](build_cppm_docs.md)

### `registry`

```
import :fst.node;
import :fst.registry;
import :fst.writer;
```

[↑ Back to docs](build_cppm_docs.md)

### `registry_`

```
    /// change.
    Registry<BuilderNode, CompiledAddr> registry_;
    /// The last word added.
```

[↑ Back to docs](build_cppm_docs.md)

### `representation`

```
///    deleted.
/// 2. The representation of an fst is streamed to *any* `io::Write` as it is
///    built. For an in memory representation, this can ...
```

[↑ Back to docs](build_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_cppm_docs.md)

### `requires`

```
/// which can result in about 5-20MB of heap usage during construction. (N.B.
/// Guaranteeing a maximal compression ratio requires memory proportiona...
```

[↑ Back to docs](build_cppm_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_cppm_docs.md)

### `resize`

```
    void PushEmpty(bool is_final) {
        stack_.resize(stack_.size() + 1);
        stack_.back().node_.is_final_ = is_final;
```

[↑ Back to docs](build_cppm_docs.md)

### `restriction`

```
    /// Keys must be convertible to byte strings. Values must be a `u64`, which
    /// is a restriction of the current implementation of finite state...
```

[↑ Back to docs](build_cppm_docs.md)

### `result`

```
/// 1. All keys must be added in lexicographic order. Adding a key out of order
///    will result in an error. Additionally, adding a duplicate key w...
```

[↑ Back to docs](build_cppm_docs.md)

### `return`

```

    size_t Len() { return stack_.size(); }

```

[↑ Back to docs](build_cppm_docs.md)

### `returned`

```
    /// If a key is inserted that is less than or equal to any previous key
    /// added, then an error is returned. Similarly, if there was a proble...
```

[↑ Back to docs](build_cppm_docs.md)

### `reverse`

```
    /// this case actually corresponds to the next state for the transition,
    /// since states are compiled in reverse.)
    CompiledAddr last_addr...
```

[↑ Back to docs](build_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](build_cppm_docs.md)

### `SetRootOutput`

```

    void SetRootOutput(Output out) {
        assert(stack_.size() >= 1);
```

[↑ Back to docs](build_cppm_docs.md)

### `Similarly`

```
    /// If a key is inserted that is less than or equal to any previous key
    /// added, then an error is returned. Similarly, if there was a proble...
```

[↑ Back to docs](build_cppm_docs.md)

### `Sub`

```
            Output common_pre = t.out_.Prefix(out);
            Output add_prefix = t.out_.Sub(common_pre);
            out = out.Sub(common_pre);
```

[↑ Back to docs](build_cppm_docs.md)

### `said`

```
///
/// With that said, the builder does use memory, but **memory usage is bounded
/// to a constant size**. The amount of memory used trades off with...
```

[↑ Back to docs](build_cppm_docs.md)

### `since`

```
/// Point (2) is especially important because it means that an fst can be
/// constructed *without storing the entire fst in memory*. Namely, since it...
```

[↑ Back to docs](build_cppm_docs.md)

### `size`

```
        }
        size_t ntrans = node_.trans_.size();
        for (size_t i = 0; i < ntrans; i++) {
```

[↑ Back to docs](build_cppm_docs.md)

### `size_t`

```
        }
        size_t ntrans = node_.trans_.size();
        for (size_t i = 0; i < ntrans; i++) {
```

[↑ Back to docs](build_cppm_docs.md)

### `small`

```
/// the size of the fst, which defeats some of the benefit of streaming
/// it to disk. In practice, a small bounded amount of memory achieves
/// clo...
```

[↑ Back to docs](build_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_cppm_docs.md)

### `some`

```
/// Guaranteeing a maximal compression ratio requires memory proportional to
/// the size of the fst, which defeats some of the benefit of streaming
/...
```

[↑ Back to docs](build_cppm_docs.md)

### `sorted`

```
    ///
    /// This is used to enforce the invariant that words are added in sorted
    /// order.
```

[↑ Back to docs](build_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](build_cppm_docs.md)

### `stack`

```
struct UnfinishedNodes {
    std::vector<BuilderNodeUnfinished> stack_;

```

[↑ Back to docs](build_cppm_docs.md)

### `stack_`

```
struct UnfinishedNodes {
    std::vector<BuilderNodeUnfinished> stack_;

```

[↑ Back to docs](build_cppm_docs.md)

### `state`

```

/// A builder for creating a finite state transducer.
///
```

[↑ Back to docs](build_cppm_docs.md)

### `states`

```
    ///
    /// This is used to optimize states with one transition that point
    /// to the previously compiled node. (The previously compiled node ...
```

[↑ Back to docs](build_cppm_docs.md)

### `static_cast`

```
        size_t i = 0;
        size_t common_len = std::min(bs_len, static_cast<size_t>(stack_.size() - 1));
        for (; i < common_len; i++) {
```

[↑ Back to docs](build_cppm_docs.md)

### `std`

```
struct UnfinishedNodes {
    std::vector<BuilderNodeUnfinished> stack_;

```

[↑ Back to docs](build_cppm_docs.md)

### `storing`

```
/// Point (2) is especially important because it means that an fst can be
/// constructed *without storing the entire fst in memory*. Namely, since it...
```

[↑ Back to docs](build_cppm_docs.md)

### `streamed`

```
///    deleted.
/// 2. The representation of an fst is streamed to *any* `io::Write` as it is
///    built. For an in memory representation, this can ...
```

[↑ Back to docs](build_cppm_docs.md)

### `streaming`

```
/// Guaranteeing a maximal compression ratio requires memory proportional to
/// the size of the fst, which defeats some of the benefit of streaming
/...
```

[↑ Back to docs](build_cppm_docs.md)

### `string`

```

    /// Adds a byte string to this FST with a zero output value.
    void Add(u8 *bs_ptr, size_t bs_len) {
```

[↑ Back to docs](build_cppm_docs.md)

### `strings`

```
    ///
    /// Keys must be convertible to byte strings. Values must be a `u64`, which
    /// is a restriction of the current implementation of fini...
```

[↑ Back to docs](build_cppm_docs.md)

### `struct`

```

struct LastTransition {
    bool present_{false};
```

[↑ Back to docs](build_cppm_docs.md)


## T

### `That`

```
///    will result in an error. Additionally, adding a duplicate key with an
///    output value will also result in an error. That is, once a key is
...
```

[↑ Back to docs](build_cppm_docs.md)

### `The`

```
///    deleted.
/// 2. The representation of an fst is streamed to *any* `io::Write` as it is
///    built. For an in memory representation, this can ...
```

[↑ Back to docs](build_cppm_docs.md)

### `This`

```
///
/// This is not your average everyday builder. It has two important qualities
/// that make it a bit unique from what you might expect:
```

[↑ Back to docs](build_cppm_docs.md)

### `TopLastFreeze`

```

    void TopLastFreeze(CompiledAddr addr) {
        assert(stack_.size() >= 1);
```

[↑ Back to docs](build_cppm_docs.md)

### `TopNode`

```

    BuilderNode &TopNode() { return stack_.back().node_; }

```

[↑ Back to docs](build_cppm_docs.md)

### `Transition`

```

struct LastTransition {
    bool present_{false};
```

[↑ Back to docs](build_cppm_docs.md)

### `than`

```
    ///
    /// If a key is inserted that is less than or equal to any previous key
    /// added, then an error is returned. Similarly, if there was ...
```

[↑ Back to docs](build_cppm_docs.md)

### `that`

```
/// This is not your average everyday builder. It has two important qualities
/// that make it a bit unique from what you might expect:
///
```

[↑ Back to docs](build_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_cppm_docs.md)

### `then`

```
    /// If a key is inserted that is less than or equal to any previous key
    /// added, then an error is returned. Similarly, if there was a proble...
```

[↑ Back to docs](build_cppm_docs.md)

### `there`

```
    /// If a key is inserted that is less than or equal to any previous key
    /// added, then an error is returned. Similarly, if there was a proble...
```

[↑ Back to docs](build_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](build_cppm_docs.md)

### `trade`

```
/// With that said, the builder does use memory, but **memory usage is bounded
/// to a constant size**. The amount of memory used trades off with the...
```

[↑ Back to docs](build_cppm_docs.md)

### `trades`

```
/// With that said, the builder does use memory, but **memory usage is bounded
/// to a constant size**. The amount of memory used trades off with the...
```

[↑ Back to docs](build_cppm_docs.md)

### `trans_`

```
        if (last_.present_) {
            node_.trans_.emplace_back(last_.inp_, last_.out_, addr);
            last_.present_ = false;
```

[↑ Back to docs](build_cppm_docs.md)

### `transducer`

```

/// A builder for creating a finite state transducer.
///
```

[↑ Back to docs](build_cppm_docs.md)

### `transducers`

```
    /// is a restriction of the current implementation of finite state
    /// transducers. (Values may one day be expanded to other types.)
    ///
```

[↑ Back to docs](build_cppm_docs.md)

### `transition`

```
    /// An unfinished node is a node that could potentially have a new
    /// transition added to it when a new word is added to the dictionary.
    ...
```

[↑ Back to docs](build_cppm_docs.md)

### `true`

```
    LastTransition() = default;
    LastTransition(u8 inp, Output out) : present_(true), inp_(inp), out_(out) {};
};
```

[↑ Back to docs](build_cppm_docs.md)

### `two`

```
///
/// This is not your average everyday builder. It has two important qualities
/// that make it a bit unique from what you might expect:
```

[↑ Back to docs](build_cppm_docs.md)

### `types`

```
    /// is a restriction of the current implementation of finite state
    /// transducers. (Values may one day be expanded to other types.)
    ///
```

[↑ Back to docs](build_cppm_docs.md)


## U

### `UnfinishedNodes`

```

struct UnfinishedNodes {
    std::vector<BuilderNodeUnfinished> stack_;
```

[↑ Back to docs](build_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_cppm_docs.md)

### `u64`

```
    ///
    /// Keys must be convertible to byte strings. Values must be a `u64`, which
    /// is a restriction of the current implementation of fini...
```

[↑ Back to docs](build_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_cppm_docs.md)

### `underlying`

```
    /// added, then an error is returned. Similarly, if there was a problem
    /// writing to the underlying writer, an error is returned.
    void I...
```

[↑ Back to docs](build_cppm_docs.md)

### `unfinished`

```
        assert(stack_.size() >= 1);
        auto &unfinished = stack_[0];
        unfinished.node_.is_final_ = true;
```

[↑ Back to docs](build_cppm_docs.md)

### `unfinished_`

```
    /// transition added to it when a new word is added to the dictionary.
    UnfinishedNodes unfinished_;
    /// A map of finished nodes.
```

[↑ Back to docs](build_cppm_docs.md)

### `unique`

```
/// This is not your average everyday builder. It has two important qualities
/// that make it a bit unique from what you might expect:
///
```

[↑ Back to docs](build_cppm_docs.md)

### `usage`

```
///
/// With that said, the builder does use memory, but **memory usage is bounded
/// to a constant size**. The amount of memory used trades off with...
```

[↑ Back to docs](build_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](build_cppm_docs.md)

### `used`

```
/// With that said, the builder does use memory, but **memory usage is bounded
/// to a constant size**. The amount of memory used trades off with the...
```

[↑ Back to docs](build_cppm_docs.md)

### `using`

```
    /// Finishes the construction of the fst and flushes the underlying
    /// writer. After completion, the data written to `W` may be read using
  ...
```

[↑ Back to docs](build_cppm_docs.md)


## V

### `VERSION`

```
    FstBuilder(Writer &wtr, FstType ty = 0) : wtr_(wtr), registry_(16), last_addr_(NONE_ADDRESS), len_(0) {
        IoWriteU64LE(VERSION, wtr_);
     ...
```

[↑ Back to docs](build_cppm_docs.md)

### `Values`

```
    ///
    /// Keys must be convertible to byte strings. Values must be a `u64`, which
    /// is a restriction of the current implementation of fini...
```

[↑ Back to docs](build_cppm_docs.md)

### `Vec`

```
/// 2. The representation of an fst is streamed to *any* `io::Write` as it is
///    built. For an in memory representation, this can be a `Vec<u8>`.
...
```

[↑ Back to docs](build_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_cppm_docs.md)

### `val`

```
///    will result in an error. Additionally, adding a duplicate key with an
///    output value will also result in an error. That is, once a key is
...
```

[↑ Back to docs](build_cppm_docs.md)

### `value`

```
///    will result in an error. Additionally, adding a duplicate key with an
///    output value will also result in an error. That is, once a key is
...
```

[↑ Back to docs](build_cppm_docs.md)

### `vector`

```
struct UnfinishedNodes {
    std::vector<BuilderNodeUnfinished> stack_;

```

[↑ Back to docs](build_cppm_docs.md)

### `void`

```

    void LastCompiled(CompiledAddr addr) {
        if (last_.present_) {
```

[↑ Back to docs](build_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](build_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](build_cppm_docs.md)

### `With`

```
///
/// With that said, the builder does use memory, but **memory usage is bounded
/// to a constant size**. The amount of memory used trades off with...
```

[↑ Back to docs](build_cppm_docs.md)

### `Write`

```
///    deleted.
/// 2. The representation of an fst is streamed to *any* `io::Write` as it is
///    built. For an in memory representation, this can ...
```

[↑ Back to docs](build_cppm_docs.md)

### `Writer`

```
    /// No internal buffering is done.
    CountingWriter wtr_;
    /// The stack of unfinished nodes.
```

[↑ Back to docs](build_cppm_docs.md)

### `was`

```
    /// If a key is inserted that is less than or equal to any previous key
    /// added, then an error is returned. Similarly, if there was a proble...
```

[↑ Back to docs](build_cppm_docs.md)

### `what`

```
/// This is not your average everyday builder. It has two important qualities
/// that make it a bit unique from what you might expect:
///
```

[↑ Back to docs](build_cppm_docs.md)

### `when`

```
    /// An unfinished node is a node that could potentially have a new
    /// transition added to it when a new word is added to the dictionary.
    ...
```

[↑ Back to docs](build_cppm_docs.md)

### `where`

```
///
/// The algorithmic complexity of fst construction is `O(n)` where `n` is the
/// number of elements added to the fst.
```

[↑ Back to docs](build_cppm_docs.md)

### `which`

```
/// compression ratio. Currently, the implementation hard codes this trade off
/// which can result in about 5-20MB of heap usage during construction....
```

[↑ Back to docs](build_cppm_docs.md)

### `will`

```
/// 1. All keys must be added in lexicographic order. Adding a key out of order
///    will result in an error. Additionally, adding a duplicate key w...
```

[↑ Back to docs](build_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](build_cppm_docs.md)

### `without`

```
/// Point (2) is especially important because it means that an fst can be
/// constructed *without storing the entire fst in memory*. Namely, since it...
```

[↑ Back to docs](build_cppm_docs.md)

### `word`

```
    /// An unfinished node is a node that could potentially have a new
    /// transition added to it when a new word is added to the dictionary.
    ...
```

[↑ Back to docs](build_cppm_docs.md)

### `words`

```
    ///
    /// This is used to enforce the invariant that words are added in sorted
    /// order.
```

[↑ Back to docs](build_cppm_docs.md)

### `works`

```
/// constructed *without storing the entire fst in memory*. Namely, since it
/// works with any `io::Write`, it can be streamed directly to a file.
//...
```

[↑ Back to docs](build_cppm_docs.md)

### `writer`

```
import :fst.registry;
import :fst.writer;

```

[↑ Back to docs](build_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_cppm_docs.md)

### `written`

```
private:
    /// The FST raw data is written directly to `wtr`.
    ///
```

[↑ Back to docs](build_cppm_docs.md)

### `wtr`

```
private:
    /// The FST raw data is written directly to `wtr`.
    ///
```

[↑ Back to docs](build_cppm_docs.md)

### `wtr_`

```
    /// No internal buffering is done.
    CountingWriter wtr_;
    /// The stack of unfinished nodes.
```

[↑ Back to docs](build_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](build_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](build_cppm_docs.md)

### `your`

```
///
/// This is not your average everyday builder. It has two important qualities
/// that make it a bit unique from what you might expect:
```

[↑ Back to docs](build_cppm_docs.md)


## Z

### `zero`

```

    /// Adds a byte string to this FST with a zero output value.
    void Add(u8 *bs_ptr, size_t bs_len) {
```

[↑ Back to docs](build_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
