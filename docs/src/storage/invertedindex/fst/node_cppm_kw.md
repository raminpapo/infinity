# Keywords Index: node.cppm

**Source:** `src/storage/invertedindex/fst/node.cppm`
**Total Keywords:** 399

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_cppm_docs.md)

### `Addr`

```

/// CompiledAddr is the type used to address nodes in a finite state
/// transducer.
```

[↑ Back to docs](node_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](node_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](node_cppm_docs.md)

### `above`

```
/// Currently, output values must be `u64`. However, in theory, an output value
/// can be anything that satisfies the above algebra. Future versions ...
```

[↑ Back to docs](node_cppm_docs.md)

### `absent`

```
            // any value greater than or equal to the number of transitions in
            // this node indicates an absent transition.
            u8...
```

[↑ Back to docs](node_cppm_docs.md)

### `abuse`

```
            if (ntrans == 256) {
                // 256 can't be represented in a u8, so we abuse the fact that
                // the # of transition...
```

[↑ Back to docs](node_cppm_docs.md)

### `additive`

```
///
/// Note that outputs must satisfy an algebra. Namely, it must have an additive
/// identity and the following binary operations defined: `prefix`...
```

[↑ Back to docs](node_cppm_docs.md)

### `addr`

```

/// CompiledAddr is the type used to address nodes in a finite state
/// transducer.
```

[↑ Back to docs](node_cppm_docs.md)

### `addr_`

```
    /// The address of the node that this transition points to.
    CompiledAddr addr_;

```

[↑ Back to docs](node_cppm_docs.md)

### `address`

```

/// CompiledAddr is the type used to address nodes in a finite state
/// transducer.
```

[↑ Back to docs](node_cppm_docs.md)

### `addresses`

```
                    - TransIndexSize(node.ntrans_) - node.ntrans_ // inputs
                    - (i * tsize)                                 // the p...
```

[↑ Back to docs](node_cppm_docs.md)

### `against`

```
/// this crate. When a finite state transducer is read, its version number is
/// checked against this value.
const u64 VERSION = 3;
```

[↑ Back to docs](node_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](node_cppm_docs.md)

### `algebra`

```
///
/// Note that outputs must satisfy an algebra. Namely, it must have an additive
/// identity and the following binary operations defined: `prefix`...
```

[↑ Back to docs](node_cppm_docs.md)

### `always`

```
                // 256 can't be represented in a u8, so we abuse the fact that
                // the # of transitions can never be 1 here, since 1 is...
```

[↑ Back to docs](node_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](node_cppm_docs.md)

### `another`

```

/// A transition from one note to another.
struct Transition {
```

[↑ Back to docs](node_cppm_docs.md)

### `any`

```
/// Currently, output values must be `u64`. However, in theory, an output value
/// can be anything that satisfies the above algebra. Future versions ...
```

[↑ Back to docs](node_cppm_docs.md)

### `any_outs`

```
        u8 osize = PackSize(node.final_output_.Value());
        bool any_outs = !node.final_output_.IsZero();
        for (size_t i = 0; i < ntrans; ...
```

[↑ Back to docs](node_cppm_docs.md)

### `anything`

```
/// Currently, output values must be `u64`. However, in theory, an output value
/// can be anything that satisfies the above algebra. Future versions ...
```

[↑ Back to docs](node_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](node_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](node_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](node_cppm_docs.md)

### `array`

```

    /// CommonIdx translate a byte to an index in the COMMON_INPUTS_INV array.
    static u8 CommonIdx(u8 input, u8 max) {
```

[↑ Back to docs](node_cppm_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](node_cppm_docs.md)

### `associated`

```

/// An output is a value that is associated with a key in a finite state
/// transducer.
```

[↑ Back to docs](node_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](node_cppm_docs.md)

### `Basic`

```
    size_t Hash() const {
        // Basic FNV-1a hash as described:
        // https://en.wikipedia.org/wiki/Fowler%E2%80%93Noll%E2%80%93Vo_hash_func...
```

[↑ Back to docs](node_cppm_docs.md)

### `BuilderNode`

```

struct BuilderNode {
    bool is_final_;
```

[↑ Back to docs](node_cppm_docs.md)

### `because`

```
            if (ntrans == 1) {
                // "1" is never a normal legal value here, because if there
                // is only 1 transition, th...
```

[↑ Back to docs](node_cppm_docs.md)

### `binary`

```
/// Note that outputs must satisfy an algebra. Namely, it must have an additive
/// identity and the following binary operations defined: `prefix`,
//...
```

[↑ Back to docs](node_cppm_docs.md)

### `bits`

```

// high 4 bits is transition address packed size.
// low 4 bits is output value packed size.
```

[↑ Back to docs](node_cppm_docs.md)

### `bool`

```

    bool operator==(const Output &other) const { return val_ == other.val_; }

```

[↑ Back to docs](node_cppm_docs.md)

### `break`

```
            sizes_ = PackSizes();
            break;
        }
```

[↑ Back to docs](node_cppm_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](node_cppm_docs.md)

### `byte`

```
import :fst.writer;
import :fst.bytes;

```

[↑ Back to docs](node_cppm_docs.md)

### `bytes`

```
import :fst.writer;
import :fst.bytes;

```

[↑ Back to docs](node_cppm_docs.md)


## C

### `COMMON_INPUTS`

```

    /// CommonIdx translate a byte to an index in the COMMON_INPUTS_INV array.
    static u8 CommonIdx(u8 input, u8 max) {
```

[↑ Back to docs](node_cppm_docs.md)

### `COMMON_INPUTS_INV`

```

    /// CommonIdx translate a byte to an index in the COMMON_INPUTS_INV array.
    static u8 CommonIdx(u8 input, u8 max) {
```

[↑ Back to docs](node_cppm_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_cppm_docs.md)

### `Cat`

```
    /// Returns the concatenation of this output and `o`.
    Output Cat(Output o) const { return Output(val_ + o.val_); }

```

[↑ Back to docs](node_cppm_docs.md)

### `CommonIdx`

```

    /// CommonIdx translate a byte to an index in the COMMON_INPUTS_INV array.
    static u8 CommonIdx(u8 input, u8 max) {
```

[↑ Back to docs](node_cppm_docs.md)

### `CommonInput`

```

    /// CommonInput translates a common input index stored in a serialized FST
    /// to the corresponding byte.
```

[↑ Back to docs](node_cppm_docs.md)

### `Compile`

```

/// CompiledAddr is the type used to address nodes in a finite state
/// transducer.
```

[↑ Back to docs](node_cppm_docs.md)

### `CompiledAddr`

```

/// CompiledAddr is the type used to address nodes in a finite state
/// transducer.
```

[↑ Back to docs](node_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](node_cppm_docs.md)

### `Create`

```

    /// Create a new output from a `u64`.
    Output(u64 val = 0) : val_(val) {}
```

[↑ Back to docs](node_cppm_docs.md)

### `Creates`

```

    /// Creates a new note at the address given.
    /// `data` should be a slice to an entire FST.
```

[↑ Back to docs](node_cppm_docs.md)

### `Currently`

```
///
/// Currently, output values must be `u64`. However, in theory, an output value
/// can be anything that satisfies the above algebra. Future versi...
```

[↑ Back to docs](node_cppm_docs.md)

### `c_str`

```
    if (trans.out_.IsZero()) {
        os << fmt::format("{} -> {}", char(trans.inp_), trans.addr_).c_str();
    } else {
```

[↑ Back to docs](node_cppm_docs.md)

### `can`

```
/// Currently, output values must be `u64`. However, in theory, an output value
/// can be anything that satisfies the above algebra. Future versions ...
```

[↑ Back to docs](node_cppm_docs.md)

### `case`

```
    switch (val_ & 0b11000000) {
        case 0b11000000:
            return StateOneTransNext(val_).TransAt(node, i);
```

[↑ Back to docs](node_cppm_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](node_cppm_docs.md)

### `char`

```
    if (trans.out_.IsZero()) {
        os << fmt::format("{} -> {}", char(trans.inp_), trans.addr_).c_str();
    } else {
```

[↑ Back to docs](node_cppm_docs.md)

### `cheap`

```
/// Node represents a single state in a finite state transducer.
/// Nodes are very cheap to construct.
struct Node {
```

[↑ Back to docs](node_cppm_docs.md)

### `checked`

```
/// this crate. When a finite state transducer is read, its version number is
/// checked against this value.
const u64 VERSION = 3;
```

[↑ Back to docs](node_cppm_docs.md)

### `class`

```

class State;

```

[↑ Back to docs](node_cppm_docs.md)

### `common`

```

import :fst.common_inputs;
import :fst.writer;
```

[↑ Back to docs](node_cppm_docs.md)

### `common_input`

```

import :fst.common_inputs;
import :fst.writer;
```

[↑ Back to docs](node_cppm_docs.md)

### `common_inputs`

```

import :fst.common_inputs;
import :fst.writer;
```

[↑ Back to docs](node_cppm_docs.md)

### `commutative`

```
/// `concatenation` and `subtraction`. `prefix` and `concatenation` are
/// commutative while `subtraction` is not. `subtraction` is only defined on
/...
```

[↑ Back to docs](node_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_cppm_docs.md)

### `compression`

```
        //
        // In unscientific experiments, this provides the same compression
        // as `std::hash::SipHasher` but is much much faster.
```

[↑ Back to docs](node_cppm_docs.md)

### `concatenation`

```
/// identity and the following binary operations defined: `prefix`,
/// `concatenation` and `subtraction`. `prefix` and `concatenation` are
/// commut...
```

[↑ Back to docs](node_cppm_docs.md)

### `const`

```
/// checked against this value.
const u64 VERSION = 3;

```

[↑ Back to docs](node_cppm_docs.md)

### `construct`

```
/// Node represents a single state in a finite state transducer.
/// Nodes are very cheap to construct.
struct Node {
```

[↑ Back to docs](node_cppm_docs.md)

### `convention`

```

/// FstType is a convention used to indicate the type of the underlying
/// transducer.
```

[↑ Back to docs](node_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](node_cppm_docs.md)

### `corresponding`

```

    /// Finds the `i`th transition corresponding to the given input byte.
    bool FindInput(u8 b, size_t &ti);
```

[↑ Back to docs](node_cppm_docs.md)

### `corresponds`

```

    /// Returns true if and only if this node corresponds to a final or "match"
    /// state in the finite state transducer.
```

[↑ Back to docs](node_cppm_docs.md)

### `crate`

```
/// This version number is written to every finite state transducer created by
/// this crate. When a finite state transducer is read, its version num...
```

[↑ Back to docs](node_cppm_docs.md)

### `created`

```

/// This version number is written to every finite state transducer created by
/// this crate. When a finite state transducer is read, its version nu...
```

[↑ Back to docs](node_cppm_docs.md)


## D

### `data`

```
    u8 ntrans_;
    u8 *data_ptr_;
    size_t data_len_;
```

[↑ Back to docs](node_cppm_docs.md)

### `data_len`

```
    u8 *data_ptr_;
    size_t data_len_;
    CompiledAddr start_;
```

[↑ Back to docs](node_cppm_docs.md)

### `data_len_`

```
    u8 *data_ptr_;
    size_t data_len_;
    CompiledAddr start_;
```

[↑ Back to docs](node_cppm_docs.md)

### `data_ptr`

```
    u8 ntrans_;
    u8 *data_ptr_;
    size_t data_len_;
```

[↑ Back to docs](node_cppm_docs.md)

### `data_ptr_`

```
    u8 ntrans_;
    u8 *data_ptr_;
    size_t data_len_;
```

[↑ Back to docs](node_cppm_docs.md)

### `default`

```

    Node(const Node &source) = default;

```

[↑ Back to docs](node_cppm_docs.md)

### `defined`

```
/// Note that outputs must satisfy an algebra. Namely, it must have an additive
/// identity and the following binary operations defined: `prefix`,
//...
```

[↑ Back to docs](node_cppm_docs.md)

### `delete`

```
public:
    State() = delete;
    State(u8 val) : val_(val) {}
```

[↑ Back to docs](node_cppm_docs.md)

### `delta`

```
    static void PackDeltaIn(Writer &wtr, CompiledAddr node_addr, CompiledAddr trans_addr, u8 nbytes) {
        size_t delta_addr;
        if (trans_ad...
```

[↑ Back to docs](node_cppm_docs.md)

### `delta_addr`

```
    static void PackDeltaIn(Writer &wtr, CompiledAddr node_addr, CompiledAddr trans_addr, u8 nbytes) {
        size_t delta_addr;
        if (trans_ad...
```

[↑ Back to docs](node_cppm_docs.md)

### `described`

```
    size_t Hash() const {
        // Basic FNV-1a hash as described:
        // https://en.wikipedia.org/wiki/Fowler%E2%80%93Noll%E2%80%93Vo_hash_func...
```

[↑ Back to docs](node_cppm_docs.md)

### `desired`

```
                    - TotalTransSize(sizes, ntrans) - (ntrans * osize) // output values
                    - osize;                                  ...
```

[↑ Back to docs](node_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](node_cppm_docs.md)


## E

### `EMPTY_ADDRESS`

```
/// A sentinel value used to indicate an empty final state.
const CompiledAddr EMPTY_ADDRESS = 0;

```

[↑ Back to docs](node_cppm_docs.md)

### `EndAddr`

```

    size_t EndAddr(size_t data_len) const { return data_len - 1 - InputLen(); }

```

[↑ Back to docs](node_cppm_docs.md)

### `Except`

```
            // A value of 255 indicates that no transition exists for the byte
            // at that index. (Except when there are 256 transitions.) ...
```

[↑ Back to docs](node_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_cppm_docs.md)

### `else`

```
        os << fmt::format("{} -> {}", char(trans.inp_), trans.addr_).c_str();
    } else {
        os << fmt::format("({}, {}) -> {}", char(trans.inp_...
```

[↑ Back to docs](node_cppm_docs.md)

### `empty`

```

/// A sentinel value used to indicate an empty final state.
const CompiledAddr EMPTY_ADDRESS = 0;
```

[↑ Back to docs](node_cppm_docs.md)

### `encoded`

```
                // the # of transitions can never be 1 here, since 1 is always
                // encoded in the state byte.
                ntrans = ...
```

[↑ Back to docs](node_cppm_docs.md)

### `end`

```
    CompiledAddr start_;
    size_t end_;
    PackSizes sizes_;
```

[↑ Back to docs](node_cppm_docs.md)

### `end_`

```
    CompiledAddr start_;
    size_t end_;
    PackSizes sizes_;
```

[↑ Back to docs](node_cppm_docs.md)

### `entire`

```
    /// Creates a new note at the address given.
    /// `data` should be a slice to an entire FST.
    Node(CompiledAddr addr, u8 *data_ptr);
```

[↑ Back to docs](node_cppm_docs.md)

### `equal`

```
/// commutative while `subtraction` is not. `subtraction` is only defined on
/// pairs of operands where the first operand is greater than or equal to...
```

[↑ Back to docs](node_cppm_docs.md)

### `every`

```

/// This version number is written to every finite state transducer created by
/// this crate. When a finite state transducer is read, its version nu...
```

[↑ Back to docs](node_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_cppm_docs.md)

### `exists`

```
        if (ntrans > TRANS_INDEX_THRESHOLD) {
            // A value of 255 indicates that no transition exists for the byte
            // at that in...
```

[↑ Back to docs](node_cppm_docs.md)

### `expense`

```
/// The threshold (in number of transitions) at which an index is created for
/// a node's transitions. This speeds up lookup time at the expense of F...
```

[↑ Back to docs](node_cppm_docs.md)

### `experiments`

```
        //
        // In unscientific experiments, this provides the same compression
        // as `std::hash::SipHasher` but is much much faster.
```

[↑ Back to docs](node_cppm_docs.md)

### `export`

```

export module infinity_core:fst.node;

```

[↑ Back to docs](node_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_cppm_docs.md)


## F

### `FNV`

```
    size_t Hash() const {
        // Basic FNV-1a hash as described:
        // https://en.wikipedia.org/wiki/Fowler%E2%80%93Noll%E2%80%93Vo_hash_func...
```

[↑ Back to docs](node_cppm_docs.md)

### `FNV_PRIME`

```
        // as `std::hash::SipHasher` but is much much faster.
        const u64 FNV_PRIME = 1099511628211ULL;
        u64 h = 14695981039346656037ULL;
```

[↑ Back to docs](node_cppm_docs.md)

### `FST`

```
/// The threshold (in number of transitions) at which an index is created for
/// a node's transitions. This speeds up lookup time at the expense of F...
```

[↑ Back to docs](node_cppm_docs.md)

### `FinalOutput`

```
    /// returned. Otherwise, a zero output is returned.
    Output FinalOutput() { return is_final_ ? final_output_ : Output::Zero(); }

```

[↑ Back to docs](node_cppm_docs.md)

### `FindInput`

```
    /// Finds the `i`th transition corresponding to the given input byte.
    bool FindInput(u8 b, size_t &ti);

```

[↑ Back to docs](node_cppm_docs.md)

### `Finds`

```

    /// Finds the `i`th transition corresponding to the given input byte.
    bool FindInput(u8 b, size_t &ti);
```

[↑ Back to docs](node_cppm_docs.md)

### `Fowler`

```
        // Basic FNV-1a hash as described:
        // https://en.wikipedia.org/wiki/Fowler%E2%80%93Noll%E2%80%93Vo_hash_function
        //
```

[↑ Back to docs](node_cppm_docs.md)

### `FstType`

```

/// FstType is a convention used to indicate the type of the underlying
/// transducer.
```

[↑ Back to docs](node_cppm_docs.md)

### `Future`

```
/// Currently, output values must be `u64`. However, in theory, an output value
/// can be anything that satisfies the above algebra. Future versions ...
```

[↑ Back to docs](node_cppm_docs.md)

### `fact`

```
            if (ntrans == 256) {
                // 256 can't be represented in a u8, so we abuse the fact that
                // the # of transition...
```

[↑ Back to docs](node_cppm_docs.md)

### `false`

```
        if (is_final_ != other.is_final_ || final_output_ != other.final_output_ || trans_.size() != other.trans_.size())
            return false;
  ...
```

[↑ Back to docs](node_cppm_docs.md)

### `faster`

```
        // In unscientific experiments, this provides the same compression
        // as `std::hash::SipHasher` but is much much faster.
        const...
```

[↑ Back to docs](node_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_cppm_docs.md)

### `final`

```

/// A sentinel value used to indicate an empty final state.
const CompiledAddr EMPTY_ADDRESS = 0;
```

[↑ Back to docs](node_cppm_docs.md)

### `final_osize`

```
        size_t osize = sizes.OutputPackSize();
        size_t final_osize = 0;
        if (IsFinalState()) {
```

[↑ Back to docs](node_cppm_docs.md)

### `final_output`

```
    bool is_final_;
    Output final_output_;
    std::vector<Transition> trans_;
```

[↑ Back to docs](node_cppm_docs.md)

### `final_output_`

```
    bool is_final_;
    Output final_output_;
    std::vector<Transition> trans_;
```

[↑ Back to docs](node_cppm_docs.md)

### `finite`

```

/// CompiledAddr is the type used to address nodes in a finite state
/// transducer.
```

[↑ Back to docs](node_cppm_docs.md)

### `first`

```
/// commutative while `subtraction` is not. `subtraction` is only defined on
/// pairs of operands where the first operand is greater than or equal to...
```

[↑ Back to docs](node_cppm_docs.md)

### `fmt`

```
    if (trans.out_.IsZero()) {
        os << fmt::format("{} -> {}", char(trans.inp_), trans.addr_).c_str();
    } else {
```

[↑ Back to docs](node_cppm_docs.md)

### `following`

```
/// Note that outputs must satisfy an algebra. Namely, it must have an additive
/// identity and the following binary operations defined: `prefix`,
//...
```

[↑ Back to docs](node_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](node_cppm_docs.md)

### `format`

```
    if (trans.out_.IsZero()) {
        os << fmt::format("{} -> {}", char(trans.inp_), trans.addr_).c_str();
    } else {
```

[↑ Back to docs](node_cppm_docs.md)

### `found`

```
        u8 inp;
        bool found = CommonInput(inp);
        if (found) {
```

[↑ Back to docs](node_cppm_docs.md)

### `from`

```

    /// Create a new output from a `u64`.
    Output(u64 val = 0) : val_(val) {}
```

[↑ Back to docs](node_cppm_docs.md)

### `fst`

```

export module infinity_core:fst.node;

```

[↑ Back to docs](node_cppm_docs.md)

### `function`

```
    /// Returns the subtraction of `o` from this output.
    /// This function panics if `self < o`.
    Output Sub(Output o) const {
```

[↑ Back to docs](node_cppm_docs.md)


## G

### `generic`

```
/// can be anything that satisfies the above algebra. Future versions of this
/// crate may make outputs generic on this algebra.
export struct Output...
```

[↑ Back to docs](node_cppm_docs.md)

### `given`

```

    /// Creates a new note at the address given.
    /// `data` should be a slice to an entire FST.
```

[↑ Back to docs](node_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](node_cppm_docs.md)

### `greater`

```
/// commutative while `subtraction` is not. `subtraction` is only defined on
/// pairs of operands where the first operand is greater than or equal to...
```

[↑ Back to docs](node_cppm_docs.md)


## H

### `Hash`

```
    // Need to provide a hash function and operator== for BuilderNode so that it can be used as a key in a std::unordered_map.
    size_t Hash() const...
```

[↑ Back to docs](node_cppm_docs.md)

### `However`

```
///
/// Currently, output values must be `u64`. However, in theory, an output value
/// can be anything that satisfies the above algebra. Future versi...
```

[↑ Back to docs](node_cppm_docs.md)

### `has`

```

    // Need to provide a hash function and operator== for BuilderNode so that it can be used as a key in a std::unordered_map.
    size_t Hash() cons...
```

[↑ Back to docs](node_cppm_docs.md)

### `hash`

```

    // Need to provide a hash function and operator== for BuilderNode so that it can be used as a key in a std::unordered_map.
    size_t Hash() cons...
```

[↑ Back to docs](node_cppm_docs.md)

### `have`

```
///
/// Note that outputs must satisfy an algebra. Namely, it must have an additive
/// identity and the following binary operations defined: `prefix`...
```

[↑ Back to docs](node_cppm_docs.md)

### `here`

```
/// commutative while `subtraction` is not. `subtraction` is only defined on
/// pairs of operands where the first operand is greater than or equal to...
```

[↑ Back to docs](node_cppm_docs.md)

### `high`

```

// high 4 bits is transition address packed size.
// low 4 bits is output value packed size.
```

[↑ Back to docs](node_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](node_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](node_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](node_cppm_docs.md)

### `Input`

```
    /// Finds the `i`th transition corresponding to the given input byte.
    bool FindInput(u8 b, size_t &ti);

```

[↑ Back to docs](node_cppm_docs.md)

### `InputAt`

```

    /// InputAt returns the input byte for the transition at the given index.
    u8 InputAt(const Node &node, size_t i) const {
```

[↑ Back to docs](node_cppm_docs.md)

### `InputLen`

```
        state.SetCommonInput(input);
        if (state.InputLen()) {
            wtr.Write(&input, 1);
```

[↑ Back to docs](node_cppm_docs.md)

### `IsEmpty`

```
    /// Returns true if and only if this node has zero transitions.
    bool IsEmpty() { return ntrans_ == 0; }

```

[↑ Back to docs](node_cppm_docs.md)

### `IsFinal`

```
    /// state in the finite state transducer.
    bool IsFinal() { return is_final_; }

```

[↑ Back to docs](node_cppm_docs.md)

### `IsFinalState`

```

    bool IsFinalState() const { return val_ & 0b01000000; }

```

[↑ Back to docs](node_cppm_docs.md)

### `IsZero`

```
    /// Returns true if this is a zero output.
    bool IsZero() const { return val_ == 0; }

```

[↑ Back to docs](node_cppm_docs.md)

### `identity`

```
/// Note that outputs must satisfy an algebra. Namely, it must have an additive
/// identity and the following binary operations defined: `prefix`,
//...
```

[↑ Back to docs](node_cppm_docs.md)

### `idx`

```
    /// to the corresponding byte.
    static bool CommonInput(u8 idx, u8 &common_input) {
        if (idx == 0) {
```

[↑ Back to docs](node_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_cppm_docs.md)

### `import`

```

import :fst.common_inputs;
import :fst.writer;
```

[↑ Back to docs](node_cppm_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](node_cppm_docs.md)

### `index`

```

/// The threshold (in number of transitions) at which an index is created for
/// a node's transitions. This speeds up lookup time at the expense of ...
```

[↑ Back to docs](node_cppm_docs.md)

### `index_size`

```
    size_t TotalTransSize(PackSizes sizes, size_t ntrans) const {
        size_t index_size = TransIndexSize(ntrans);
        return ntrans + (ntrans ...
```

[↑ Back to docs](node_cppm_docs.md)

### `indicate`

```

/// FstType is a convention used to indicate the type of the underlying
/// transducer.
```

[↑ Back to docs](node_cppm_docs.md)

### `indicates`

```
        if (ntrans > TRANS_INDEX_THRESHOLD) {
            // A value of 255 indicates that no transition exists for the byte
            // at that in...
```

[↑ Back to docs](node_cppm_docs.md)

### `infinity`

```

export module infinity_core:fst.node;

```

[↑ Back to docs](node_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:fst.node;

```

[↑ Back to docs](node_cppm_docs.md)

### `inp`

```

import :fst.common_inputs;
import :fst.writer;
```

[↑ Back to docs](node_cppm_docs.md)

### `inp_`

```
    /// The byte input associated with this transition.
    u8 inp_;
    /// The output associated with this transition.
```

[↑ Back to docs](node_cppm_docs.md)

### `input`

```

import :fst.common_inputs;
import :fst.writer;
```

[↑ Back to docs](node_cppm_docs.md)

### `inputs`

```

import :fst.common_inputs;
import :fst.writer;
```

[↑ Back to docs](node_cppm_docs.md)

### `inside`

```

    /// Retrieve the value inside this output.
    u64 Value() const { return val_; }
```

[↑ Back to docs](node_cppm_docs.md)

### `int`

```
    Output out_;
    /// The address of the node that this transition points to.
    CompiledAddr addr_;
```

[↑ Back to docs](node_cppm_docs.md)

### `invalid`

```

/// A sentinel value used to indicate an invalid state.
/// This is never the address of a node in a serialized transducer.
```

[↑ Back to docs](node_cppm_docs.md)

### `is_final`

```
struct BuilderNode {
    bool is_final_;
    Output final_output_;
```

[↑ Back to docs](node_cppm_docs.md)

### `is_final_`

```
struct BuilderNode {
    bool is_final_;
    Output final_output_;
```

[↑ Back to docs](node_cppm_docs.md)

### `its`

```
/// This version number is written to every finite state transducer created by
/// this crate. When a finite state transducer is read, its version num...
```

[↑ Back to docs](node_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_cppm_docs.md)

### `key`

```

/// An output is a value that is associated with a key in a finite state
/// transducer.
```

[↑ Back to docs](node_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](node_cppm_docs.md)

### `Len`

```
    /// The maximum number of transitions is 256.
    size_t Len() { return ntrans_; }

```

[↑ Back to docs](node_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](node_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](node_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](node_cppm_docs.md)

### `last_addr`

```

    static void Compile(Writer &wtr, CompiledAddr last_addr, CompiledAddr addr, BuilderNode &node);

```

[↑ Back to docs](node_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](node_cppm_docs.md)

### `legal`

```
//
// `0` is a legal value which means there are no transitions/outputs.
struct PackSizes {
```

[↑ Back to docs](node_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](node_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](node_cppm_docs.md)

### `lookup`

```
/// The threshold (in number of transitions) at which an index is created for
/// a node's transitions. This speeds up lookup time at the expense of F...
```

[↑ Back to docs](node_cppm_docs.md)

### `low`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](node_cppm_docs.md)


## M

### `MSB`

```
private:
    // MSB 2 bits of val_ is the type of state.
    // 11: StateOneTransNext
```

[↑ Back to docs](node_cppm_docs.md)

### `make`

```
/// can be anything that satisfies the above algebra. Future versions of this
/// crate may make outputs generic on this algebra.
export struct Output...
```

[↑ Back to docs](node_cppm_docs.md)

### `match`

```

    /// Returns true if and only if this node corresponds to a final or "match"
    /// state in the finite state transducer.
```

[↑ Back to docs](node_cppm_docs.md)

### `max`

```
    ///
    /// The maximum number of transitions is 256.
    size_t Len() { return ntrans_; }
```

[↑ Back to docs](node_cppm_docs.md)

### `maximum`

```
    ///
    /// The maximum number of transitions is 256.
    size_t Len() { return ntrans_; }
```

[↑ Back to docs](node_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_cppm_docs.md)

### `means`

```
//
// `0` is a legal value which means there are no transitions/outputs.
struct PackSizes {
```

[↑ Back to docs](node_cppm_docs.md)

### `memset`

```
            u8 index[256];
            std::memset(index, 255, 256);
            for (size_t i = 0; i < ntrans; i++) {
```

[↑ Back to docs](node_cppm_docs.md)

### `min`

```
    /// Returns the prefix of this output and `o`.
    Output Prefix(Output o) const { return Output(std::min(val_, o.val_)); }

```

[↑ Back to docs](node_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](node_cppm_docs.md)

### `move`

```
    BuilderNode(bool is_final, Output final_output, std::vector<Transition> &&trans)
        : is_final_(is_final), final_output_(final_output), trans...
```

[↑ Back to docs](node_cppm_docs.md)

### `much`

```
        // In unscientific experiments, this provides the same compression
        // as `std::hash::SipHasher` but is much much faster.
        const...
```

[↑ Back to docs](node_cppm_docs.md)

### `must`

```
///
/// Note that outputs must satisfy an algebra. Namely, it must have an additive
/// identity and the following binary operations defined: `prefix`...
```

[↑ Back to docs](node_cppm_docs.md)


## N

### `NONE_ADDRESS`

```
/// This is never the address of a node in a serialized transducer.
const CompiledAddr NONE_ADDRESS = 1;

```

[↑ Back to docs](node_cppm_docs.md)

### `Namely`

```
///
/// Note that outputs must satisfy an algebra. Namely, it must have an additive
/// identity and the following binary operations defined: `prefix`...
```

[↑ Back to docs](node_cppm_docs.md)

### `Need`

```

    // Need to provide a hash function and operator== for BuilderNode so that it can be used as a key in a std::unordered_map.
    size_t Hash() cons...
```

[↑ Back to docs](node_cppm_docs.md)

### `Node`

```

struct BuilderNode {
    bool is_final_;
```

[↑ Back to docs](node_cppm_docs.md)

### `Nodes`

```
/// Node represents a single state in a finite state transducer.
/// Nodes are very cheap to construct.
struct Node {
```

[↑ Back to docs](node_cppm_docs.md)

### `Note`

```
///
/// Note that outputs must satisfy an algebra. Namely, it must have an additive
/// identity and the following binary operations defined: `prefix`...
```

[↑ Back to docs](node_cppm_docs.md)

### `Ntrans`

```
        state.SetFinalState(node.is_final_);
        state.SetStateNtrans(ntrans);

```

[↑ Back to docs](node_cppm_docs.md)

### `NtransLen`

```
        PackSizes pack_sizes;
        pack_sizes.val_ = data_ptr[data_len - 1 - NtransLen() - 1];
        return pack_sizes;
```

[↑ Back to docs](node_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](node_cppm_docs.md)

### `nbytes`

```
    static u8 PackDelta(Writer &wtr, CompiledAddr node_addr, CompiledAddr trans_addr) {
        u8 nbytes = PackDeltaSize(node_addr, trans_addr);
    ...
```

[↑ Back to docs](node_cppm_docs.md)

### `never`

```
/// A sentinel value used to indicate an invalid state.
/// This is never the address of a node in a serialized transducer.
const CompiledAddr NONE_AD...
```

[↑ Back to docs](node_cppm_docs.md)

### `new`

```

    /// Create a new output from a `u64`.
    Output(u64 val = 0) : val_(val) {}
```

[↑ Back to docs](node_cppm_docs.md)

### `node`

```

export module infinity_core:fst.node;

```

[↑ Back to docs](node_cppm_docs.md)

### `node_addr`

```

    static u8 PackDelta(Writer &wtr, CompiledAddr node_addr, CompiledAddr trans_addr) {
        u8 nbytes = PackDeltaSize(node_addr, trans_addr);
```

[↑ Back to docs](node_cppm_docs.md)

### `nodes`

```

/// CompiledAddr is the type used to address nodes in a finite state
/// transducer.
```

[↑ Back to docs](node_cppm_docs.md)

### `noexcept`

```

    BuilderNode &operator=(BuilderNode &&source) noexcept {
        is_final_ = source.is_final_;
```

[↑ Back to docs](node_cppm_docs.md)

### `normal`

```
            if (ntrans == 1) {
                // "1" is never a normal legal value here, because if there
                // is only 1 transition, th...
```

[↑ Back to docs](node_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_cppm_docs.md)

### `note`

```

/// A transition from one note to another.
struct Transition {
```

[↑ Back to docs](node_cppm_docs.md)

### `ntrans`

```
        h = (h ^ final_output_.Value()) * FNV_PRIME;
        size_t ntrans = trans_.size();
        for (size_t i = 0; i < ntrans; i++) {
```

[↑ Back to docs](node_cppm_docs.md)

### `ntrans_`

```
    bool is_final_;
    u8 ntrans_;
    u8 *data_ptr_;
```

[↑ Back to docs](node_cppm_docs.md)

### `number`

```

/// This version number is written to every finite state transducer created by
/// this crate. When a finite state transducer is read, its version nu...
```

[↑ Back to docs](node_cppm_docs.md)


## O

### `Otherwise`

```
    /// If this node is final and has a terminal output value, then it is
    /// returned. Otherwise, a zero output is returned.
    Output FinalOutp...
```

[↑ Back to docs](node_cppm_docs.md)

### `Output`

```
/// crate may make outputs generic on this algebra.
export struct Output {
    u64 val_;
```

[↑ Back to docs](node_cppm_docs.md)

### `OutputAt`

```

    /// OutputAt returns the output for the transition at the given index.
    Output OutputAt(const Node &node, size_t i) const {
```

[↑ Back to docs](node_cppm_docs.md)

### `OutputOf`

```

    Output OutputOf(const Node &node) const {
        size_t osize = node.sizes_.OutputPackSize();
```

[↑ Back to docs](node_cppm_docs.md)

### `OutputPackSize`

```
    size_t TransitionPackSize() const { return size_t(val_ >> 4); }
    void SetOutputPackSize(u8 size) {
        assert(size <= 8);
```

[↑ Back to docs](node_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](node_cppm_docs.md)

### `one`

```

/// A transition from one note to another.
struct Transition {
```

[↑ Back to docs](node_cppm_docs.md)

### `only`

```
/// `concatenation` and `subtraction`. `prefix` and `concatenation` are
/// commutative while `subtraction` is not. `subtraction` is only defined on
/...
```

[↑ Back to docs](node_cppm_docs.md)

### `operand`

```
/// commutative while `subtraction` is not. `subtraction` is only defined on
/// pairs of operands where the first operand is greater than or equal to...
```

[↑ Back to docs](node_cppm_docs.md)

### `operands`

```
/// commutative while `subtraction` is not. `subtraction` is only defined on
/// pairs of operands where the first operand is greater than or equal to...
```

[↑ Back to docs](node_cppm_docs.md)

### `operations`

```
/// Note that outputs must satisfy an algebra. Namely, it must have an additive
/// identity and the following binary operations defined: `prefix`,
//...
```

[↑ Back to docs](node_cppm_docs.md)

### `operator`

```

    bool operator==(const Output &other) const { return val_ == other.val_; }

```

[↑ Back to docs](node_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](node_cppm_docs.md)

### `osize`

```
    Output OutputOf(const Node &node) const {
        size_t osize = node.sizes_.OutputPackSize();
        if (osize == 0)
```

[↑ Back to docs](node_cppm_docs.md)

### `ostream`

```

std::ostream &operator<<(std::ostream &os, const Transition &trans) {
    if (trans.out_.IsZero()) {
```

[↑ Back to docs](node_cppm_docs.md)

### `other`

```

    bool operator==(const Output &other) const { return val_ == other.val_; }

```

[↑ Back to docs](node_cppm_docs.md)

### `others`

```
    // 10: StateOneTrans
    // others: StateAnyTrans
    u8 val_;
```

[↑ Back to docs](node_cppm_docs.md)

### `out`

```

/// An output is a value that is associated with a key in a finite state
/// transducer.
```

[↑ Back to docs](node_cppm_docs.md)

### `out_`

```
    /// The output associated with this transition.
    Output out_;
    /// The address of the node that this transition points to.
```

[↑ Back to docs](node_cppm_docs.md)

### `output`

```

/// An output is a value that is associated with a key in a finite state
/// transducer.
```

[↑ Back to docs](node_cppm_docs.md)

### `output_pack_size`

```
        u64 out = trans.out_.Value();
        u8 output_pack_size = 0;
        if (out != 0) {
```

[↑ Back to docs](node_cppm_docs.md)

### `outputs`

```
///
/// Note that outputs must satisfy an algebra. Namely, it must have an additive
/// identity and the following binary operations defined: `prefix`...
```

[↑ Back to docs](node_cppm_docs.md)


## P

### `PackDelta`

```

    static u8 PackDelta(Writer &wtr, CompiledAddr node_addr, CompiledAddr trans_addr) {
        u8 nbytes = PackDeltaSize(node_addr, trans_addr);
```

[↑ Back to docs](node_cppm_docs.md)

### `PackDeltaIn`

```
        u8 nbytes = PackDeltaSize(node_addr, trans_addr);
        PackDeltaIn(wtr, node_addr, trans_addr, nbytes);
        return nbytes;
```

[↑ Back to docs](node_cppm_docs.md)

### `PackDeltaSize`

```
    static u8 PackDelta(Writer &wtr, CompiledAddr node_addr, CompiledAddr trans_addr) {
        u8 nbytes = PackDeltaSize(node_addr, trans_addr);
    ...
```

[↑ Back to docs](node_cppm_docs.md)

### `PackSize`

```
// `0` is a legal value which means there are no transitions/outputs.
struct PackSizes {
    u8 val_;
```

[↑ Back to docs](node_cppm_docs.md)

### `PackSizes`

```
// `0` is a legal value which means there are no transitions/outputs.
struct PackSizes {
    u8 val_;
```

[↑ Back to docs](node_cppm_docs.md)

### `PackUint`

```
        }
        PackUintIn(wtr, delta_addr, nbytes);
    }
```

[↑ Back to docs](node_cppm_docs.md)

### `PackUintIn`

```
        }
        PackUintIn(wtr, delta_addr, nbytes);
    }
```

[↑ Back to docs](node_cppm_docs.md)

### `Prefix`

```
    /// Returns the prefix of this output and `o`.
    Output Prefix(Output o) const { return Output(std::min(val_, o.val_)); }

```

[↑ Back to docs](node_cppm_docs.md)

### `pack`

```

// high 4 bits is transition address packed size.
// low 4 bits is output value packed size.
```

[↑ Back to docs](node_cppm_docs.md)

### `pack_sizes`

```

        PackSizes pack_sizes;
        pack_sizes.SetOutputPackSize(output_pack_size);
```

[↑ Back to docs](node_cppm_docs.md)

### `packed`

```

// high 4 bits is transition address packed size.
// low 4 bits is output value packed size.
```

[↑ Back to docs](node_cppm_docs.md)

### `pairs`

```
/// commutative while `subtraction` is not. `subtraction` is only defined on
/// pairs of operands where the first operand is greater than or equal to...
```

[↑ Back to docs](node_cppm_docs.md)

### `panics`

```
    /// Returns the subtraction of `o` from this output.
    /// This function panics if `self < o`.
    Output Sub(Output o) const {
```

[↑ Back to docs](node_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](node_cppm_docs.md)

### `points`

```
    Output out_;
    /// The address of the node that this transition points to.
    CompiledAddr addr_;
```

[↑ Back to docs](node_cppm_docs.md)

### `prefix`

```
/// Note that outputs must satisfy an algebra. Namely, it must have an additive
/// identity and the following binary operations defined: `prefix`,
//...
```

[↑ Back to docs](node_cppm_docs.md)

### `previous`

```
                    - TransIndexSize(node.ntrans_) - node.ntrans_ // inputs
                    - (i * tsize)                                 // the p...
```

[↑ Back to docs](node_cppm_docs.md)

### `private`

```
class State {
private:
    // MSB 2 bits of val_ is the type of state.
```

[↑ Back to docs](node_cppm_docs.md)

### `provide`

```

    // Need to provide a hash function and operator== for BuilderNode so that it can be used as a key in a std::unordered_map.
    size_t Hash() cons...
```

[↑ Back to docs](node_cppm_docs.md)

### `provides`

```
        //
        // In unscientific experiments, this provides the same compression
        // as `std::hash::SipHasher` but is much much faster.
```

[↑ Back to docs](node_cppm_docs.md)

### `public`

```

public:
    State() = delete;
```

[↑ Back to docs](node_cppm_docs.md)


## R

### `Retrieve`

```

    /// Retrieve the value inside this output.
    u64 Value() const { return val_; }
```

[↑ Back to docs](node_cppm_docs.md)

### `Return`

```

    /// Returns true if this is a zero output.
    bool IsZero() const { return val_ == 0; }
```

[↑ Back to docs](node_cppm_docs.md)

### `Returns`

```

    /// Returns true if this is a zero output.
    bool IsZero() const { return val_ == 0; }
```

[↑ Back to docs](node_cppm_docs.md)

### `read`

```
/// This version number is written to every finite state transducer created by
/// this crate. When a finite state transducer is read, its version num...
```

[↑ Back to docs](node_cppm_docs.md)

### `represented`

```
            if (ntrans == 256) {
                // 256 can't be represented in a u8, so we abuse the fact that
                // the # of transition...
```

[↑ Back to docs](node_cppm_docs.md)

### `represents`

```

/// Node represents a single state in a finite state transducer.
/// Nodes are very cheap to construct.
```

[↑ Back to docs](node_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](node_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](node_cppm_docs.md)

### `return`

```

    bool operator==(const Output &other) const { return val_ == other.val_; }

```

[↑ Back to docs](node_cppm_docs.md)

### `returned`

```
    /// If this node is final and has a terminal output value, then it is
    /// returned. Otherwise, a zero output is returned.
    Output FinalOutp...
```

[↑ Back to docs](node_cppm_docs.md)

### `returns`

```

    /// FindInput returns the index of the transition with the given input.
    bool FindInput(const Node &node, u8 b, size_t &ti) const;
```

[↑ Back to docs](node_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](node_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](node_cppm_docs.md)

### `SetCommonInput`

```
        StateOneTransNext state;
        state.SetCommonInput(input);
        if (state.InputLen()) {
```

[↑ Back to docs](node_cppm_docs.md)

### `SetFinalState`

```
        StateAnyTrans state;
        state.SetFinalState(node.is_final_);
        state.SetStateNtrans(ntrans);
```

[↑ Back to docs](node_cppm_docs.md)

### `SetOutputPackSize`

```
    size_t TransitionPackSize() const { return size_t(val_ >> 4); }
    void SetOutputPackSize(u8 size) {
        assert(size <= 8);
```

[↑ Back to docs](node_cppm_docs.md)

### `SetStateNtrans`

```
        state.SetFinalState(node.is_final_);
        state.SetStateNtrans(ntrans);

```

[↑ Back to docs](node_cppm_docs.md)

### `SetTransitionPackSize`

```
    PackSizes(u8 val) : val_(val) {}
    void SetTransitionPackSize(u8 size) {
        assert(size <= 8);
```

[↑ Back to docs](node_cppm_docs.md)

### `SipHasher`

```
        // In unscientific experiments, this provides the same compression
        // as `std::hash::SipHasher` but is much much faster.
        const...
```

[↑ Back to docs](node_cppm_docs.md)

### `Sizes`

```
// `0` is a legal value which means there are no transitions/outputs.
struct PackSizes {
    u8 val_;
```

[↑ Back to docs](node_cppm_docs.md)

### `State`

```

class State;

```

[↑ Back to docs](node_cppm_docs.md)

### `StateAnyTrans`

```
    // 10: StateOneTrans
    // others: StateAnyTrans
    u8 val_;
```

[↑ Back to docs](node_cppm_docs.md)

### `StateNtrans`

```
        state.SetFinalState(node.is_final_);
        state.SetStateNtrans(ntrans);

```

[↑ Back to docs](node_cppm_docs.md)

### `StateOneTrans`

```
    // MSB 2 bits of val_ is the type of state.
    // 11: StateOneTransNext
    // 10: StateOneTrans
```

[↑ Back to docs](node_cppm_docs.md)

### `StateOneTransNext`

```
    // MSB 2 bits of val_ is the type of state.
    // 11: StateOneTransNext
    // 10: StateOneTrans
```

[↑ Back to docs](node_cppm_docs.md)

### `Sub`

```
    /// This function panics if `self < o`.
    Output Sub(Output o) const {
        assert(val_ >= o.val_);
```

[↑ Back to docs](node_cppm_docs.md)

### `same`

```
        //
        // In unscientific experiments, this provides the same compression
        // as `std::hash::SipHasher` but is much much faster.
```

[↑ Back to docs](node_cppm_docs.md)

### `satisfies`

```
/// Currently, output values must be `u64`. However, in theory, an output value
/// can be anything that satisfies the above algebra. Future versions ...
```

[↑ Back to docs](node_cppm_docs.md)

### `satisfy`

```
///
/// Note that outputs must satisfy an algebra. Namely, it must have an additive
/// identity and the following binary operations defined: `prefix`...
```

[↑ Back to docs](node_cppm_docs.md)

### `second`

```
/// pairs of operands where the first operand is greater than or equal to the
/// second operand.
///
```

[↑ Back to docs](node_cppm_docs.md)

### `self`

```
    /// Returns the subtraction of `o` from this output.
    /// This function panics if `self < o`.
    Output Sub(Output o) const {
```

[↑ Back to docs](node_cppm_docs.md)

### `sentinel`

```

/// A sentinel value used to indicate an empty final state.
const CompiledAddr EMPTY_ADDRESS = 0;
```

[↑ Back to docs](node_cppm_docs.md)

### `serialized`

```
/// A sentinel value used to indicate an invalid state.
/// This is never the address of a node in a serialized transducer.
const CompiledAddr NONE_AD...
```

[↑ Back to docs](node_cppm_docs.md)

### `should`

```
    /// Creates a new note at the address given.
    /// `data` should be a slice to an entire FST.
    Node(CompiledAddr addr, u8 *data_ptr);
```

[↑ Back to docs](node_cppm_docs.md)

### `since`

```
                // 256 can't be represented in a u8, so we abuse the fact that
                // the # of transitions can never be 1 here, since 1 is...
```

[↑ Back to docs](node_cppm_docs.md)

### `single`

```

/// Node represents a single state in a finite state transducer.
/// Nodes are very cheap to construct.
```

[↑ Back to docs](node_cppm_docs.md)

### `size`

```
/// transducer.
using CompiledAddr = size_t;

```

[↑ Back to docs](node_cppm_docs.md)

### `size_t`

```
/// transducer.
using CompiledAddr = size_t;

```

[↑ Back to docs](node_cppm_docs.md)

### `sizes`

```
    size_t end_;
    PackSizes sizes_;
    Output final_output_;
```

[↑ Back to docs](node_cppm_docs.md)

### `sizes_`

```
    size_t end_;
    PackSizes sizes_;
    Output final_output_;
```

[↑ Back to docs](node_cppm_docs.md)

### `slice`

```
    /// Creates a new note at the address given.
    /// `data` should be a slice to an entire FST.
    Node(CompiledAddr addr, u8 *data_ptr);
```

[↑ Back to docs](node_cppm_docs.md)

### `slice_ptr`

```

    static CompiledAddr UnpackDelta(u8 *slice_ptr, size_t trans_pack_size, size_t node_addr) {
        u64 delta = UnpackUint(slice_ptr, trans_pack_s...
```

[↑ Back to docs](node_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](node_cppm_docs.md)

### `source`

```

    BuilderNode(const BuilderNode &source) : is_final_(source.is_final_), final_output_(source.final_output_), trans_(source.trans_) {}

```

[↑ Back to docs](node_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](node_cppm_docs.md)

### `speeds`

```
/// The threshold (in number of transitions) at which an index is created for
/// a node's transitions. This speeds up lookup time at the expense of F...
```

[↑ Back to docs](node_cppm_docs.md)

### `start`

```
    size_t data_len_;
    CompiledAddr start_;
    size_t end_;
```

[↑ Back to docs](node_cppm_docs.md)

### `start_`

```
    size_t data_len_;
    CompiledAddr start_;
    size_t end_;
```

[↑ Back to docs](node_cppm_docs.md)

### `state`

```

/// CompiledAddr is the type used to address nodes in a finite state
/// transducer.
```

[↑ Back to docs](node_cppm_docs.md)

### `state_`

```
struct Node {
    u8 state_;
    bool is_final_;
```

[↑ Back to docs](node_cppm_docs.md)

### `static`

```
    /// Create a zero output.
    static Output Zero() { return Output(0); }

```

[↑ Back to docs](node_cppm_docs.md)

### `std`

```
    /// Returns the prefix of this output and `o`.
    Output Prefix(Output o) const { return Output(std::min(val_, o.val_)); }

```

[↑ Back to docs](node_cppm_docs.md)

### `stored`

```

    /// CommonInput translates a common input index stored in a serialized FST
    /// to the corresponding byte.
```

[↑ Back to docs](node_cppm_docs.md)

### `struct`

```
/// crate may make outputs generic on this algebra.
export struct Output {
    u64 val_;
```

[↑ Back to docs](node_cppm_docs.md)

### `subtraction`

```
/// identity and the following binary operations defined: `prefix`,
/// `concatenation` and `subtraction`. `prefix` and `concatenation` are
/// commut...
```

[↑ Back to docs](node_cppm_docs.md)

### `switch`

```
struct Transition State::TransAt(const Node &node, size_t i) const {
    switch (val_ & 0b11000000) {
        case 0b11000000:
```

[↑ Back to docs](node_cppm_docs.md)


## T

### `TRANS_INDEX_THRESHOLD`

```
/// size.
const size_t TRANS_INDEX_THRESHOLD = 32;

```

[↑ Back to docs](node_cppm_docs.md)

### `The`

```

/// The threshold (in number of transitions) at which an index is created for
/// a node's transitions. This speeds up lookup time at the expense of ...
```

[↑ Back to docs](node_cppm_docs.md)

### `This`

```

/// This version number is written to every finite state transducer created by
/// this crate. When a finite state transducer is read, its version nu...
```

[↑ Back to docs](node_cppm_docs.md)

### `TotalTransSize`

```

    size_t TotalTransSize(PackSizes sizes, size_t ntrans) const {
        size_t index_size = TransIndexSize(ntrans);
```

[↑ Back to docs](node_cppm_docs.md)

### `TransAddr`

```
    /// Returns the transition address of the `i`th transition.
    CompiledAddr TransAddr(size_t i);

```

[↑ Back to docs](node_cppm_docs.md)

### `TransAt`

```
    /// Returns the transition at index `i`.
    Transition TransAt(size_t i);

```

[↑ Back to docs](node_cppm_docs.md)

### `TransIndexSize`

```
    size_t TotalTransSize(PackSizes sizes, size_t ntrans) const {
        size_t index_size = TransIndexSize(ntrans);
        return ntrans + (ntrans ...
```

[↑ Back to docs](node_cppm_docs.md)

### `Transition`

```
/// A transition from one note to another.
struct Transition {
    /// The byte input associated with this transition.
```

[↑ Back to docs](node_cppm_docs.md)

### `TransitionPackSize`

```
    PackSizes(u8 val) : val_(val) {}
    void SetTransitionPackSize(u8 size) {
        assert(size <= 8);
```

[↑ Back to docs](node_cppm_docs.md)

### `terminal`

```

    /// If this node is final and has a terminal output value, then it is
    /// returned. Otherwise, a zero output is returned.
```

[↑ Back to docs](node_cppm_docs.md)

### `than`

```
/// commutative while `subtraction` is not. `subtraction` is only defined on
/// pairs of operands where the first operand is greater than or equal to...
```

[↑ Back to docs](node_cppm_docs.md)

### `that`

```

/// An output is a value that is associated with a key in a finite state
/// transducer.
```

[↑ Back to docs](node_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](node_cppm_docs.md)

### `then`

```

    /// If this node is final and has a terminal output value, then it is
    /// returned. Otherwise, a zero output is returned.
```

[↑ Back to docs](node_cppm_docs.md)

### `theory`

```
///
/// Currently, output values must be `u64`. However, in theory, an output value
/// can be anything that satisfies the above algebra. Future versi...
```

[↑ Back to docs](node_cppm_docs.md)

### `there`

```
//
// `0` is a legal value which means there are no transitions/outputs.
struct PackSizes {
```

[↑ Back to docs](node_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](node_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_cppm_docs.md)

### `threshold`

```

/// The threshold (in number of transitions) at which an index is created for
/// a node's transitions. This speeds up lookup time at the expense of ...
```

[↑ Back to docs](node_cppm_docs.md)

### `time`

```
/// The threshold (in number of transitions) at which an index is created for
/// a node's transitions. This speeds up lookup time at the expense of F...
```

[↑ Back to docs](node_cppm_docs.md)

### `trans`

```
/// CompiledAddr is the type used to address nodes in a finite state
/// transducer.
using CompiledAddr = size_t;
```

[↑ Back to docs](node_cppm_docs.md)

### `trans_`

```
    Output final_output_;
    std::vector<Transition> trans_;

```

[↑ Back to docs](node_cppm_docs.md)

### `trans_addr`

```

    static u8 PackDelta(Writer &wtr, CompiledAddr node_addr, CompiledAddr trans_addr) {
        u8 nbytes = PackDeltaSize(node_addr, trans_addr);
```

[↑ Back to docs](node_cppm_docs.md)

### `trans_pack_size`

```

    static CompiledAddr UnpackDelta(u8 *slice_ptr, size_t trans_pack_size, size_t node_addr) {
        u64 delta = UnpackUint(slice_ptr, trans_pack_s...
```

[↑ Back to docs](node_cppm_docs.md)

### `transducer`

```
/// CompiledAddr is the type used to address nodes in a finite state
/// transducer.
using CompiledAddr = size_t;
```

[↑ Back to docs](node_cppm_docs.md)

### `transition`

```

/// The threshold (in number of transitions) at which an index is created for
/// a node's transitions. This speeds up lookup time at the expense of ...
```

[↑ Back to docs](node_cppm_docs.md)

### `transitions`

```

/// The threshold (in number of transitions) at which an index is created for
/// a node's transitions. This speeds up lookup time at the expense of ...
```

[↑ Back to docs](node_cppm_docs.md)

### `translate`

```

    /// CommonIdx translate a byte to an index in the COMMON_INPUTS_INV array.
    static u8 CommonIdx(u8 input, u8 max) {
```

[↑ Back to docs](node_cppm_docs.md)

### `translates`

```

    /// CommonInput translates a common input index stored in a serialized FST
    /// to the corresponding byte.
```

[↑ Back to docs](node_cppm_docs.md)

### `true`

```

    /// Returns true if this is a zero output.
    bool IsZero() const { return val_ == 0; }
```

[↑ Back to docs](node_cppm_docs.md)

### `tsize`

```
            return Output::Zero();
        size_t tsize = node.sizes_.TransitionPackSize();
        size_t i = node.start_ - InputLen() - 1 - tsize - ...
```

[↑ Back to docs](node_cppm_docs.md)

### `type`

```

/// CompiledAddr is the type used to address nodes in a finite state
/// transducer.
```

[↑ Back to docs](node_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](node_cppm_docs.md)

### `UnpackDelta`

```

    static CompiledAddr UnpackDelta(u8 *slice_ptr, size_t trans_pack_size, size_t node_addr) {
        u64 delta = UnpackUint(slice_ptr, trans_pack_s...
```

[↑ Back to docs](node_cppm_docs.md)

### `UnpackUint`

```
    static CompiledAddr UnpackDelta(u8 *slice_ptr, size_t trans_pack_size, size_t node_addr) {
        u64 delta = UnpackUint(slice_ptr, trans_pack_si...
```

[↑ Back to docs](node_cppm_docs.md)

### `u32`

```
    static u8 CommonIdx(u8 input, u8 max) {
        u8 val = u8((u32(COMMON_INPUTS[size_t(input)]) + 1) % 256);
        if (val > max) {
```

[↑ Back to docs](node_cppm_docs.md)

### `u64`

```
/// transducer.
export using FstType = u64;

```

[↑ Back to docs](node_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](node_cppm_docs.md)

### `underlying`

```

/// FstType is a convention used to indicate the type of the underlying
/// transducer.
```

[↑ Back to docs](node_cppm_docs.md)

### `unordered_map`

```

    // Need to provide a hash function and operator== for BuilderNode so that it can be used as a key in a std::unordered_map.
    size_t Hash() cons...
```

[↑ Back to docs](node_cppm_docs.md)

### `unscientific`

```
        //
        // In unscientific experiments, this provides the same compression
        // as `std::hash::SipHasher` but is much much faster.
```

[↑ Back to docs](node_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_cppm_docs.md)

### `used`

```

/// CompiledAddr is the type used to address nodes in a finite state
/// transducer.
```

[↑ Back to docs](node_cppm_docs.md)

### `using`

```
/// transducer.
using CompiledAddr = size_t;

```

[↑ Back to docs](node_cppm_docs.md)


## V

### `VERSION`

```
/// checked against this value.
const u64 VERSION = 3;

```

[↑ Back to docs](node_cppm_docs.md)

### `Value`

```
    /// Retrieve the value inside this output.
    u64 Value() const { return val_; }

```

[↑ Back to docs](node_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](node_cppm_docs.md)

### `val`

```
/// this crate. When a finite state transducer is read, its version number is
/// checked against this value.
const u64 VERSION = 3;
```

[↑ Back to docs](node_cppm_docs.md)

### `val_`

```
export struct Output {
    u64 val_;

```

[↑ Back to docs](node_cppm_docs.md)

### `value`

```
/// this crate. When a finite state transducer is read, its version number is
/// checked against this value.
const u64 VERSION = 3;
```

[↑ Back to docs](node_cppm_docs.md)

### `values`

```
///
/// Currently, output values must be `u64`. However, in theory, an output value
/// can be anything that satisfies the above algebra. Future versi...
```

[↑ Back to docs](node_cppm_docs.md)

### `vector`

```
    Output final_output_;
    std::vector<Transition> trans_;

```

[↑ Back to docs](node_cppm_docs.md)

### `version`

```

/// This version number is written to every finite state transducer created by
/// this crate. When a finite state transducer is read, its version nu...
```

[↑ Back to docs](node_cppm_docs.md)

### `versions`

```
/// Currently, output values must be `u64`. However, in theory, an output value
/// can be anything that satisfies the above algebra. Future versions ...
```

[↑ Back to docs](node_cppm_docs.md)

### `very`

```

/// This version number is written to every finite state transducer created by
/// this crate. When a finite state transducer is read, its version nu...
```

[↑ Back to docs](node_cppm_docs.md)

### `void`

```
    PackSizes(u8 val) : val_(val) {}
    void SetTransitionPackSize(u8 size) {
        assert(size <= 8);
```

[↑ Back to docs](node_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](node_cppm_docs.md)

### `When`

```
/// This version number is written to every finite state transducer created by
/// this crate. When a finite state transducer is read, its version num...
```

[↑ Back to docs](node_cppm_docs.md)

### `Write`

```

    static void Compile(Writer &wtr, CompiledAddr last_addr, CompiledAddr addr, BuilderNode &node);

```

[↑ Back to docs](node_cppm_docs.md)

### `Writer`

```

    static void Compile(Writer &wtr, CompiledAddr last_addr, CompiledAddr addr, BuilderNode &node);

```

[↑ Back to docs](node_cppm_docs.md)

### `when`

```
            // A value of 255 indicates that no transition exists for the byte
            // at that index. (Except when there are 256 transitions.) ...
```

[↑ Back to docs](node_cppm_docs.md)

### `where`

```
/// commutative while `subtraction` is not. `subtraction` is only defined on
/// pairs of operands where the first operand is greater than or equal to...
```

[↑ Back to docs](node_cppm_docs.md)

### `which`

```

/// The threshold (in number of transitions) at which an index is created for
/// a node's transitions. This speeds up lookup time at the expense of ...
```

[↑ Back to docs](node_cppm_docs.md)

### `while`

```
/// `concatenation` and `subtraction`. `prefix` and `concatenation` are
/// commutative while `subtraction` is not. `subtraction` is only defined on
/...
```

[↑ Back to docs](node_cppm_docs.md)

### `wiki`

```
        // Basic FNV-1a hash as described:
        // https://en.wikipedia.org/wiki/Fowler%E2%80%93Noll%E2%80%93Vo_hash_function
        //
```

[↑ Back to docs](node_cppm_docs.md)

### `wikipedia`

```
        // Basic FNV-1a hash as described:
        // https://en.wikipedia.org/wiki/Fowler%E2%80%93Noll%E2%80%93Vo_hash_function
        //
```

[↑ Back to docs](node_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_cppm_docs.md)

### `writer`

```
import :fst.common_inputs;
import :fst.writer;
import :fst.bytes;
```

[↑ Back to docs](node_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](node_cppm_docs.md)

### `written`

```

/// This version number is written to every finite state transducer created by
/// this crate. When a finite state transducer is read, its version nu...
```

[↑ Back to docs](node_cppm_docs.md)

### `wtr`

```

    static void Compile(Writer &wtr, CompiledAddr last_addr, CompiledAddr addr, BuilderNode &node);

```

[↑ Back to docs](node_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](node_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](node_cppm_docs.md)

### `yes`

```

    void SetFinalState(bool yes) {
        if (yes) {
```

[↑ Back to docs](node_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](node_cppm_docs.md)


## Z

### `Zero`

```
    /// Create a zero output.
    static Output Zero() { return Output(0); }

```

[↑ Back to docs](node_cppm_docs.md)

### `zero`

```

    /// Create a zero output.
    static Output Zero() { return Output(0); }
```

[↑ Back to docs](node_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
