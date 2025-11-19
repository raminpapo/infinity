# Keywords Index: fst.cppm

**Source:** `src/storage/invertedindex/fst/fst.cppm`
**Total Keywords:** 421

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fst_cppm_docs.md)

### `API`

```
    /// transducer builder (`Builder` qualifies). If the format is invalid or
    /// if there is a mismatch between the API version of this library a...
```

[↑ Back to docs](fst_cppm_docs.md)

### `Addr`

```
    u64 version_;
    CompiledAddr root_addr_;
    FstType ty_;
```

[↑ Back to docs](fst_cppm_docs.md)

### `After`

```
        // The root node is always the last node written, so its address should
        // be near the end. After the root node is written, we still h...
```

[↑ Back to docs](fst_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fst_cppm_docs.md)

### `And`

```
        //
        // And finally, our calculation changes somewhat based on version.
        // If the FST version is less than 3, then it does not h...
```

[↑ Back to docs](fst_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fst_cppm_docs.md)

### `Attempts`

```

    /// Attempts to verify this FST by computing its checksum.
    ///
```

[↑ Back to docs](fst_cppm_docs.md)

### `accounting`

```
    /// This theoretically should be straight-forward, but we need to make
    /// sure our stack is correct, which includes accounting for automaton
...
```

[↑ Back to docs](fst_cppm_docs.md)

### `actually`

```
        // the one-off `find` method. For the example, the given bound might
        // not actually exist in the FST.
        Node node = fst_.Root()...
```

[↑ Back to docs](fst_cppm_docs.md)

### `acyclic`

```

/// An acyclic deterministic finite state transducer.
///
```

[↑ Back to docs](fst_cppm_docs.md)

### `added`

```
    /// A checksum is missing when the FST version is <= 2. (Checksums were
    /// added in version 3.)
    std::optional<u32> checksum_;
```

[↑ Back to docs](fst_cppm_docs.md)

### `addr`

```
    u64 version_;
    CompiledAddr root_addr_;
    FstType ty_;
```

[↑ Back to docs](fst_cppm_docs.md)

### `addr_`

```
    u64 version_;
    CompiledAddr root_addr_;
    FstType ty_;
```

[↑ Back to docs](fst_cppm_docs.md)

### `addr_offset`

```
        // If the FST version is less than 3, then it does not have a checksum.
        size_t empty_total, addr_offset;
        empty_total = 36;
```

[↑ Back to docs](fst_cppm_docs.md)

### `address`

```
        size_t len = ReadU64LE(data_ptr + end - 16);
        // The root node is always the last node written, so its address should
        // be nea...
```

[↑ Back to docs](fst_cppm_docs.md)

### `addresses`

```
    ///
    /// Node addresses can be obtained by reading transitions on `Node` values.
    Node NodeAt(CompiledAddr addr) { return Node(addr, data_pt...
```

[↑ Back to docs](fst_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fst_cppm_docs.md)

### `all`

```
    ///
    /// This operation is intentionally very cheap (no allocations and no
    /// copies). In particular, no verification on the integrity of ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `allocations`

```
    ///
    /// This operation is intentionally very cheap (no allocations and no
    /// copies). In particular, no verification on the integrity of ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `along`

```
        // be near the end. After the root node is written, we still have to
        // write the root *address* and the number of keys in the FST, al...
```

[↑ Back to docs](fst_cppm_docs.md)

### `also`

```
/// The short answer: it's just like a prefix trie, which compresses keys
/// based only on their prefixes, except that a automaton/transducer also
//...
```

[↑ Back to docs](fst_cppm_docs.md)

### `always`

```
        size_t len = ReadU64LE(data_ptr + end - 16);
        // The root node is always the last node written, so its address should
        // be nea...
```

[↑ Back to docs](fst_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `answer`

```
///
/// The short answer: it's just like a prefix trie, which compresses keys
/// based only on their prefixes, except that a automaton/transducer als...
```

[↑ Back to docs](fst_cppm_docs.md)

### `any`

```
                // This is a little tricky. We're in this case if the
                // given bound is not a prefix of any key in the FST.
          ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fst_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fst_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fst_cppm_docs.md)

### `associated`

```

    /// Retrieves the value associated with a key.
    bool Get(u8 *key_ptr, size_t key_len, u64 &val) {
```

[↑ Back to docs](fst_cppm_docs.md)

### `automaton`

```
/// The short answer: it's just like a prefix trie, which compresses keys
/// based only on their prefixes, except that a automaton/transducer also
//...
```

[↑ Back to docs](fst_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fst_cppm_docs.md)

### `Bound`

```

export struct Bound {
    enum BoundType {
```

[↑ Back to docs](fst_cppm_docs.md)

### `BoundType`

```
export struct Bound {
    enum BoundType {
        kIncluded,
```

[↑ Back to docs](fst_cppm_docs.md)

### `Builder`

```
    /// The fst must have been written with a compatible finite state
    /// transducer builder (`Builder` qualifies). If the format is invalid or
  ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `back`

```
        while (!stack_.empty()) {
            StreamState &state = stack_.back();
            if (state.trans_ >= state.node_.Len()) {
```

[↑ Back to docs](fst_cppm_docs.md)

### `based`

```
/// The short answer: it's just like a prefix trie, which compresses keys
/// based only on their prefixes, except that a automaton/transducer also
//...
```

[↑ Back to docs](fst_cppm_docs.md)

### `been`

```
    ///
    /// The fst must have been written with a compatible finite state
    /// transducer builder (`Builder` qualifies). If the format is inval...
```

[↑ Back to docs](fst_cppm_docs.md)

### `before`

```
    /// 1. When a checksum does not exist, which is the case for FSTs that were
    ///    produced by the `fst` crate before version `0.4`.
    /// 2...
```

[↑ Back to docs](fst_cppm_docs.md)

### `below`

```
        // write the root *address* and the number of keys in the FST, along
        // with the checksum. That's 20 bytes. The extra byte used below ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `between`

```
    /// transducer builder (`Builder` qualifies). If the format is invalid or
    /// if there is a mismatch between the API version of this library a...
```

[↑ Back to docs](fst_cppm_docs.md)

### `bool`

```
    /// Returns true if and only if this fst has no keys.
    bool IsEmpty() const { return meta_.len_ == 0; }

```

[↑ Back to docs](fst_cppm_docs.md)

### `bound`

```
        kExcluded,
        kUnbounded,
    } ty_ = kUnbounded;
```

[↑ Back to docs](fst_cppm_docs.md)

### `break`

```
            if (prefix_ptr[i] != 0x00) {
                break;
            }
```

[↑ Back to docs](fst_cppm_docs.md)

### `brief`

```

    /// @brief Get next key-value pair per lexicographical order
    /// @param key Stores the key of the pair when found
```

[↑ Back to docs](fst_cppm_docs.md)

### `builder`

```
    /// The fst must have been written with a compatible finite state
    /// transducer builder (`Builder` qualifies). If the format is invalid or
  ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fst_cppm_docs.md)

### `byte`

```
import :crc;
import :fst.bytes;
import :fst.node;
```

[↑ Back to docs](fst_cppm_docs.md)

### `bytes`

```
import :crc;
import :fst.bytes;
import :fst.node;
```

[↑ Back to docs](fst_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fst_cppm_docs.md)

### `CRC32IEEE`

```
        u32 expected = meta_.checksum_.value();
        u32 sum = CRC32IEEE::makeCRC(data_ptr_, data_len_ - 4);
        u32 got = ((sum >> 15) | (sum ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `Callers`

```
    /// copies). In particular, no verification on the integrity of the
    /// FST is performed. Callers may opt into integrity checks via the
    //...
```

[↑ Back to docs](fst_cppm_docs.md)

### `Cat`

```
            node = NodeAt(t.addr_);
            out = out.Cat(t.out_);
        }
```

[↑ Back to docs](fst_cppm_docs.md)

### `Checksums`

```
    size_t len_;
    /// A checksum is missing when the FST version is <= 2. (Checksums were
    /// added in version 3.)
```

[↑ Back to docs](fst_cppm_docs.md)

### `CompareBytes`

```
        }
        int cmp = CompareBytes(inp_ptr, inp_len, key_.data(), key_.size());
        if (ty_ == kIncluded) {
```

[↑ Back to docs](fst_cppm_docs.md)

### `CompiledAddr`

```
    u64 version_;
    CompiledAddr root_addr_;
    FstType ty_;
```

[↑ Back to docs](fst_cppm_docs.md)

### `ContainsKey`

```
    /// Returns true if and only if the given key is in this FST.
    bool ContainsKey(u8 *key_ptr, size_t key_len) {
        u64 val;
```

[↑ Back to docs](fst_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fst_cppm_docs.md)

### `Creates`

```
public:
    /// Creates a transducer from its representation as a raw byte sequence.
    ///
```

[↑ Back to docs](fst_cppm_docs.md)

### `calculation`

```
        //
        // And finally, our calculation changes somewhat based on version.
        // If the FST version is less than 3, then it does not h...
```

[↑ Back to docs](fst_cppm_docs.md)

### `can`

```
        // has a root node that is empty and final, which means it has the
        // special address `0`. In that case, the FST is the smallest it ca...
```

[↑ Back to docs](fst_cppm_docs.md)

### `case`

```
        // but probably unlikely. If this check reports a false positive, then
        // the program will probably panic. In the worst case, the FST ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `cases`

```
    ///
    /// This returns an error in two cases:
    ///
```

[↑ Back to docs](fst_cppm_docs.md)

### `changes`

```
        //
        // And finally, our calculation changes somewhat based on version.
        // If the FST version is less than 3, then it does not h...
```

[↑ Back to docs](fst_cppm_docs.md)

### `cheap`

```
    ///
    /// This operation is intentionally very cheap (no allocations and no
    /// copies). In particular, no verification on the integrity of ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `check`

```
    size_t len_;
    /// A checksum is missing when the FST version is <= 2. (Checksums were
    /// added in version 3.)
```

[↑ Back to docs](fst_cppm_docs.md)

### `checks`

```
    size_t len_;
    /// A checksum is missing when the FST version is <= 2. (Checksums were
    /// added in version 3.)
```

[↑ Back to docs](fst_cppm_docs.md)

### `checksum`

```
    size_t len_;
    /// A checksum is missing when the FST version is <= 2. (Checksums were
    /// added in version 3.)
```

[↑ Back to docs](fst_cppm_docs.md)

### `checksum_`

```
    /// added in version 3.)
    std::optional<u32> checksum_;
};
```

[↑ Back to docs](fst_cppm_docs.md)

### `class`

```

export class Fst {
private:
```

[↑ Back to docs](fst_cppm_docs.md)

### `clear`

```
                // We are done, forever.
                stack_.clear();
                return false;
```

[↑ Back to docs](fst_cppm_docs.md)

### `cmp`

```
        }
        int cmp = CompareBytes(inp_ptr, inp_len, key_.data(), key_.size());
        if (ty_ == kIncluded) {
```

[↑ Back to docs](fst_cppm_docs.md)

### `comes`

```
        // with the checksum. That's 20 bytes. The extra byte used below (21
        // and not 20) comes from the fact that the root address points t...
```

[↑ Back to docs](fst_cppm_docs.md)

### `compatible`

```
    ///
    /// The fst must have been written with a compatible finite state
    /// transducer builder (`Builder` qualifies). If the format is inval...
```

[↑ Back to docs](fst_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fst_cppm_docs.md)

### `compresses`

```
///
/// The short answer: it's just like a prefix trie, which compresses keys
/// based only on their prefixes, except that a automaton/transducer als...
```

[↑ Back to docs](fst_cppm_docs.md)

### `computed`

```
    ///    produced by the `fst` crate before version `0.4`.
    /// 2. When the checksum in the FST does not match the computed checksum
    ///    p...
```

[↑ Back to docs](fst_cppm_docs.md)

### `computing`

```

    /// Attempts to verify this FST by computing its checksum.
    ///
```

[↑ Back to docs](fst_cppm_docs.md)

### `const`

```
    /// Returns the number of keys in this fst.
    size_t Len() const { return meta_.len_; }

```

[↑ Back to docs](fst_cppm_docs.md)

### `continue`

```
                stack_.pop_back();
                continue;
            }
```

[↑ Back to docs](fst_cppm_docs.md)

### `convention`

```
    ///
    /// FstType is a convention used to indicate the type of the underlying
    /// transducer.
```

[↑ Back to docs](fst_cppm_docs.md)

### `copies`

```
    /// This operation is intentionally very cheap (no allocations and no
    /// copies). In particular, no verification on the integrity of the
    ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fst_cppm_docs.md)

### `correct`

```
    /// This theoretically should be straight-forward, but we need to make
    /// sure our stack is correct, which includes accounting for automaton
...
```

[↑ Back to docs](fst_cppm_docs.md)

### `crate`

```
    /// 1. When a checksum does not exist, which is the case for FSTs that were
    ///    produced by the `fst` crate before version `0.4`.
    /// 2...
```

[↑ Back to docs](fst_cppm_docs.md)

### `crc`

```
import :infinity_exception;
import :crc;
import :fst.bytes;
```

[↑ Back to docs](fst_cppm_docs.md)

### `current`

```
                // Since this is a minimum bound, we need to find the
                // first transition in this node that proceeds the current
     ...
```

[↑ Back to docs](fst_cppm_docs.md)


## D

### `data`

```
    Meta meta_;
    u8 *data_ptr_;
    size_t data_len_;
```

[↑ Back to docs](fst_cppm_docs.md)

### `data_len`

```
    u8 *data_ptr_;
    size_t data_len_;

```

[↑ Back to docs](fst_cppm_docs.md)

### `data_len_`

```
    u8 *data_ptr_;
    size_t data_len_;

```

[↑ Back to docs](fst_cppm_docs.md)

### `data_ptr`

```
    Meta meta_;
    u8 *data_ptr_;
    size_t data_len_;
```

[↑ Back to docs](fst_cppm_docs.md)

### `data_ptr_`

```
    Meta meta_;
    u8 *data_ptr_;
    size_t data_len_;
```

[↑ Back to docs](fst_cppm_docs.md)

### `depending`

```
    /// This will scan over all of the bytes in the underlying FST, so this
    /// may be an expensive operation depending on the size of the FST.
  ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `deterministic`

```

/// An acyclic deterministic finite state transducer.
///
```

[↑ Back to docs](fst_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fst_cppm_docs.md)

### `does`

```
///
/// # How does it work?
///
```

[↑ Back to docs](fst_cppm_docs.md)

### `done`

```
            if (end_at_.ExceededBy(inp_.data(), inp_.size())) {
                // We are done, forever.
                stack_.clear();
```

[↑ Back to docs](fst_cppm_docs.md)


## E

### `EMPTY_ADDRESS`

```
        //
        // The special check for EMPTY_ADDRESS is needed since an empty FST
        // has a root node that is empty and final, which means...
```

[↑ Back to docs](fst_cppm_docs.md)

### `ExceededBy`

```

    bool ExceededBy(u8 *inp_ptr, size_t inp_len) {
        if (ty_ == kUnbounded) {
```

[↑ Back to docs](fst_cppm_docs.md)

### `each`

```
        // be: the version, type, root address and number of nodes. That's
        // 36 bytes (8 byte u64 each).
        //
```

[↑ Back to docs](fst_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fst_cppm_docs.md)

### `else`

```
            return cmp > 0;
        } else {
            return cmp >= 0;
```

[↑ Back to docs](fst_cppm_docs.md)

### `emplace_back`

```
            state.trans_++;
            stack_.emplace_back(next_node, 0, out);
            if (is_final)
```

[↑ Back to docs](fst_cppm_docs.md)

### `empty`

```
        //
        // The special check for EMPTY_ADDRESS is needed since an empty FST
        // has a root node that is empty and final, which means...
```

[↑ Back to docs](fst_cppm_docs.md)

### `empty_total`

```
        // If the FST version is less than 3, then it does not have a checksum.
        size_t empty_total, addr_offset;
        empty_total = 36;
```

[↑ Back to docs](fst_cppm_docs.md)

### `end`

```

    friend class FstStream;

```

[↑ Back to docs](fst_cppm_docs.md)

### `end_at_`

```
    Fst &fst_;
    Bound end_at_;
    std::vector<u8> inp_;
```

[↑ Back to docs](fst_cppm_docs.md)

### `enum`

```
export struct Bound {
    enum BoundType {
        kIncluded,
```

[↑ Back to docs](fst_cppm_docs.md)

### `error`

```
    /// if there is a mismatch between the API version of this library and the
    /// fst, then an error is returned.
    Fst(u8 *data_ptr, size_t da...
```

[↑ Back to docs](fst_cppm_docs.md)

### `example`

```
        // N.B. We do not necessarily need to stop in a final state, unlike
        // the one-off `find` method. For the example, the given bound mig...
```

[↑ Back to docs](fst_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fst_cppm_docs.md)

### `exist`

```
    ///
    /// 1. When a checksum does not exist, which is the case for FSTs that were
    ///    produced by the `fst` crate before version `0.4`.
```

[↑ Back to docs](fst_cppm_docs.md)

### `expected`

```
        if (version != VERSION) {
            UnrecoverableError(fmt::format("FST version mismatch, expected {}, got {}", VERSION, version));
        ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `expensive`

```
    /// This will scan over all of the bytes in the underlying FST, so this
    /// may be an expensive operation depending on the size of the FST.
  ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `export`

```

export module infinity_core:fst.fst;

```

[↑ Back to docs](fst_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fst_cppm_docs.md)

### `extra`

```
        // write the root *address* and the number of keys in the FST, along
        // with the checksum. That's 20 bytes. The extra byte used below ...
```

[↑ Back to docs](fst_cppm_docs.md)


## F

### `FST`

```
    size_t len_;
    /// A checksum is missing when the FST version is <= 2. (Checksums were
    /// added in version 3.)
```

[↑ Back to docs](fst_cppm_docs.md)

### `FSTs`

```
    ///
    /// 1. When a checksum does not exist, which is the case for FSTs that were
    ///    produced by the `fst` crate before version `0.4`.
```

[↑ Back to docs](fst_cppm_docs.md)

### `FinalOutput`

```
        }
        out = out.Cat(node.FinalOutput());
        val = out.Value();
```

[↑ Back to docs](fst_cppm_docs.md)

### `FindInput`

```
        for (size_t i = 0; i < key_len; i++) {
            bool found = node.FindInput(key_ptr[i], ti);
            if (!found) {
```

[↑ Back to docs](fst_cppm_docs.md)

### `For`

```
        // N.B. We do not necessarily need to stop in a final state, unlike
        // the one-off `find` method. For the example, the given bound mig...
```

[↑ Back to docs](fst_cppm_docs.md)

### `Fst`

```
    CompiledAddr root_addr_;
    FstType ty_;
    size_t len_;
```

[↑ Back to docs](fst_cppm_docs.md)

### `FstStream`

```

    friend class FstStream;

```

[↑ Back to docs](fst_cppm_docs.md)

### `FstType`

```
    CompiledAddr root_addr_;
    FstType ty_;
    size_t len_;
```

[↑ Back to docs](fst_cppm_docs.md)

### `fact`

```
        // with the checksum. That's 20 bytes. The extra byte used below (21
        // and not 20) comes from the fact that the root address points t...
```

[↑ Back to docs](fst_cppm_docs.md)

### `false`

```
        // If this check passes, it is still possible that the FST is invalid
        // but probably unlikely. If this check reports a false positive...
```

[↑ Back to docs](fst_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fst_cppm_docs.md)

### `final`

```
        // The special check for EMPTY_ADDRESS is needed since an empty FST
        // has a root node that is empty and final, which means it has the...
```

[↑ Back to docs](fst_cppm_docs.md)

### `finally`

```
        //
        // And finally, our calculation changes somewhat based on version.
        // If the FST version is less than 3, then it does not h...
```

[↑ Back to docs](fst_cppm_docs.md)

### `find`

```
        bool inclusive = min.IsInclusive();
        // At this point, we need to find the starting location of `min` in
        // the FST. However, a...
```

[↑ Back to docs](fst_cppm_docs.md)

### `finite`

```

/// An acyclic deterministic finite state transducer.
///
```

[↑ Back to docs](fst_cppm_docs.md)

### `first`

```
                // Since this is a minimum bound, we need to find the
                // first transition in this node that proceeds the current
     ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `fmt`

```
        if (data_len < 36) {
            UnrecoverableError(fmt::format("FST invalid fst size, data_len {}", data_len));
        }
```

[↑ Back to docs](fst_cppm_docs.md)

### `following`

```
        // the last byte in the root node, rather than the byte immediately
        // following the root node.
        //
```

[↑ Back to docs](fst_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `forever`

```
            if (end_at_.ExceededBy(inp_.data(), inp_.size())) {
                // We are done, forever.
                stack_.clear();
```

[↑ Back to docs](fst_cppm_docs.md)

### `format`

```
    /// The fst must have been written with a compatible finite state
    /// transducer builder (`Builder` qualifies). If the format is invalid or
  ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `forward`

```
    ///
    /// This theoretically should be straight-forward, but we need to make
    /// sure our stack is correct, which includes accounting for au...
```

[↑ Back to docs](fst_cppm_docs.md)

### `found`

```
        for (size_t i = 0; i < key_len; i++) {
            bool found = node.FindInput(key_ptr[i], ti);
            if (!found) {
```

[↑ Back to docs](fst_cppm_docs.md)

### `friend`

```

    friend class FstStream;

```

[↑ Back to docs](fst_cppm_docs.md)

### `from`

```
public:
    /// Creates a transducer from its representation as a raw byte sequence.
    ///
```

[↑ Back to docs](fst_cppm_docs.md)

### `fst`

```

export module infinity_core:fst.fst;

```

[↑ Back to docs](fst_cppm_docs.md)

### `fst_`

```
private:
    Fst &fst_;
    Bound end_at_;
```

[↑ Back to docs](fst_cppm_docs.md)


## G

### `Get`

```
    /// Retrieves the value associated with a key.
    bool Get(u8 *key_ptr, size_t key_len, u64 &val) {
        Output out;
```

[↑ Back to docs](fst_cppm_docs.md)

### `given`

```

    /// Returns true if and only if the given key is in this FST.
    bool ContainsKey(u8 *key_ptr, size_t key_len) {
```

[↑ Back to docs](fst_cppm_docs.md)

### `got`

```
        if (version != VERSION) {
            UnrecoverableError(fmt::format("FST version mismatch, expected {}, got {}", VERSION, version));
        ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fst_cppm_docs.md)


## H

### `How`

```
///
/// # How does it work?
///
```

[↑ Back to docs](fst_cppm_docs.md)

### `However`

```
        // At this point, we need to find the starting location of `min` in
        // the FST. However, as we search, we need to maintain a stack of
...
```

[↑ Back to docs](fst_cppm_docs.md)

### `has`

```
        // The special check for EMPTY_ADDRESS is needed since an empty FST
        // has a root node that is empty and final, which means it has the...
```

[↑ Back to docs](fst_cppm_docs.md)

### `has_value`

```
    void Verify() {
        if (!meta_.checksum_.has_value()) {
            UnrecoverableError("FST checksum is missing");
```

[↑ Back to docs](fst_cppm_docs.md)

### `have`

```
    ///
    /// The fst must have been written with a compatible finite state
    /// transducer builder (`Builder` qualifies). If the format is inval...
```

[↑ Back to docs](fst_cppm_docs.md)

### `html`

```
    /// FST is performed. Callers may opt into integrity checks via the
    /// [`Fst::verify`](struct.Fst.html#method.verify) method.
    ///
```

[↑ Back to docs](fst_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fst_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fst_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fst_cppm_docs.md)

### `IsEmpty`

```
    /// Returns true if and only if this fst has no keys.
    bool IsEmpty() const { return meta_.len_ == 0; }

```

[↑ Back to docs](fst_cppm_docs.md)

### `IsFinal`

```
        }
        if (!node.IsFinal()) {
            return false;
```

[↑ Back to docs](fst_cppm_docs.md)

### `IsInclusive`

```

    bool IsInclusive() { return ty_ != kExcluded; }
};
```

[↑ Back to docs](fst_cppm_docs.md)

### `immediately`

```
        // and not 20) comes from the fact that the root address points to
        // the last byte in the root node, rather than the byte immediately...
```

[↑ Back to docs](fst_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fst_cppm_docs.md)

### `import`

```

import :infinity_exception;
import :crc;
```

[↑ Back to docs](fst_cppm_docs.md)

### `includes`

```
    /// This theoretically should be straight-forward, but we need to make
    /// sure our stack is correct, which includes accounting for automaton
...
```

[↑ Back to docs](fst_cppm_docs.md)

### `inclusive`

```
        std::vector<u8> &key = min.key_;
        bool inclusive = min.IsInclusive();
        // At this point, we need to find the starting location o...
```

[↑ Back to docs](fst_cppm_docs.md)

### `incredibly`

```
        // operate but be subtly wrong. (This would require the bytes to be in
        // a format expected by an FST, which is incredibly unlikely.)
...
```

[↑ Back to docs](fst_cppm_docs.md)

### `indicate`

```
    ///
    /// FstType is a convention used to indicate the type of the underlying
    /// transducer.
```

[↑ Back to docs](fst_cppm_docs.md)

### `infinity`

```

export module infinity_core:fst.fst;

```

[↑ Back to docs](fst_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:fst.fst;

```

[↑ Back to docs](fst_cppm_docs.md)

### `infinity_exception`

```

import :infinity_exception;
import :crc;
```

[↑ Back to docs](fst_cppm_docs.md)

### `inp_`

```

    bool ExceededBy(u8 *inp_ptr, size_t inp_len) {
        if (ty_ == kUnbounded) {
```

[↑ Back to docs](fst_cppm_docs.md)

### `inp_len`

```

    bool ExceededBy(u8 *inp_ptr, size_t inp_len) {
        if (ty_ == kUnbounded) {
```

[↑ Back to docs](fst_cppm_docs.md)

### `inp_ptr`

```

    bool ExceededBy(u8 *inp_ptr, size_t inp_len) {
        if (ty_ == kUnbounded) {
```

[↑ Back to docs](fst_cppm_docs.md)

### `input`

```
                // first transition in this node that proceeds the current
                // input byte.
                size_t j = 0;
```

[↑ Back to docs](fst_cppm_docs.md)

### `int`

```
    ///
    /// This operation is intentionally very cheap (no allocations and no
    /// copies). In particular, no verification on the integrity of ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `integrity`

```
    /// This operation is intentionally very cheap (no allocations and no
    /// copies). In particular, no verification on the integrity of the
    ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `intentionally`

```
    ///
    /// This operation is intentionally very cheap (no allocations and no
    /// copies). In particular, no verification on the integrity of ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `into`

```
    /// copies). In particular, no verification on the integrity of the
    /// FST is performed. Callers may opt into integrity checks via the
    //...
```

[↑ Back to docs](fst_cppm_docs.md)

### `invalid`

```
    /// The fst must have been written with a compatible finite state
    /// transducer builder (`Builder` qualifies). If the format is invalid or
  ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `is_final`

```
            }
            bool is_final = next_node.IsFinal();
            if (is_final) {
```

[↑ Back to docs](fst_cppm_docs.md)

### `its`

```
public:
    /// Creates a transducer from its representation as a raw byte sequence.
    ///
```

[↑ Back to docs](fst_cppm_docs.md)


## J

### `just`

```
///
/// The short answer: it's just like a prefix trie, which compresses keys
/// based only on their prefixes, except that a automaton/transducer als...
```

[↑ Back to docs](fst_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fst_cppm_docs.md)

### `key`

```
///
/// The short answer: it's just like a prefix trie, which compresses keys
/// based only on their prefixes, except that a automaton/transducer als...
```

[↑ Back to docs](fst_cppm_docs.md)

### `key_`

```
    /// Retrieves the value associated with a key.
    bool Get(u8 *key_ptr, size_t key_len, u64 &val) {
        Output out;
```

[↑ Back to docs](fst_cppm_docs.md)

### `key_len`

```
    /// Retrieves the value associated with a key.
    bool Get(u8 *key_ptr, size_t key_len, u64 &val) {
        Output out;
```

[↑ Back to docs](fst_cppm_docs.md)

### `key_ptr`

```
    /// Retrieves the value associated with a key.
    bool Get(u8 *key_ptr, size_t key_len, u64 &val) {
        Output out;
```

[↑ Back to docs](fst_cppm_docs.md)

### `keys`

```
///
/// The short answer: it's just like a prefix trie, which compresses keys
/// based only on their prefixes, except that a automaton/transducer als...
```

[↑ Back to docs](fst_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fst_cppm_docs.md)

### `Len`

```
    /// Returns the number of keys in this fst.
    size_t Len() const { return meta_.len_; }

```

[↑ Back to docs](fst_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fst_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fst_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `last`

```
        size_t len = ReadU64LE(data_ptr + end - 16);
        // The root node is always the last node written, so its address should
        // be nea...
```

[↑ Back to docs](fst_cppm_docs.md)

### `last_state`

```
        if (!stack_.empty()) {
            StreamState &last_state = stack_.back();
            if (inclusive) {
```

[↑ Back to docs](fst_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fst_cppm_docs.md)

### `left`

```
        // the FST. However, as we search, we need to maintain a stack of
        // reader states so that the reader can pick up where we left off.
 ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `len`

```
    FstType ty_;
    size_t len_;
    /// A checksum is missing when the FST version is <= 2. (Checksums were
```

[↑ Back to docs](fst_cppm_docs.md)

### `len_`

```
    FstType ty_;
    size_t len_;
    /// A checksum is missing when the FST version is <= 2. (Checksums were
```

[↑ Back to docs](fst_cppm_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fst_cppm_docs.md)

### `lexicographical`

```

/// A lexicographically ordered stream of key-value pairs from an fst.
export class FstStream {
```

[↑ Back to docs](fst_cppm_docs.md)

### `lexicographically`

```

/// A lexicographically ordered stream of key-value pairs from an fst.
export class FstStream {
```

[↑ Back to docs](fst_cppm_docs.md)

### `library`

```
    /// transducer builder (`Builder` qualifies). If the format is invalid or
    /// if there is a mismatch between the API version of this library a...
```

[↑ Back to docs](fst_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fst_cppm_docs.md)

### `like`

```
///
/// The short answer: it's just like a prefix trie, which compresses keys
/// based only on their prefixes, except that a automaton/transducer als...
```

[↑ Back to docs](fst_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](fst_cppm_docs.md)

### `little`

```
            } else {
                // This is a little tricky. We're in this case if the
                // given bound is not a prefix of any key i...
```

[↑ Back to docs](fst_cppm_docs.md)

### `location`

```
    ///
    /// This operation is intentionally very cheap (no allocations and no
    /// copies). In particular, no verification on the integrity of ...
```

[↑ Back to docs](fst_cppm_docs.md)


## M

### `Meta`

```

struct Meta {
    u64 version_;
```

[↑ Back to docs](fst_cppm_docs.md)

### `maintain`

```
        // At this point, we need to find the starting location of `min` in
        // the FST. However, as we search, we need to maintain a stack of
...
```

[↑ Back to docs](fst_cppm_docs.md)

### `make`

```
        u32 expected = meta_.checksum_.value();
        u32 sum = CRC32IEEE::makeCRC(data_ptr_, data_len_ - 4);
        u32 got = ((sum >> 15) | (sum ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `match`

```
    /// transducer builder (`Builder` qualifies). If the format is invalid or
    /// if there is a mismatch between the API version of this library a...
```

[↑ Back to docs](fst_cppm_docs.md)

### `max`

```
public:
    FstStream(Fst &fst, Bound min = Bound(), Bound max = Bound()) : fst_(fst) { Reset(min, max); }
    FstStream(Fst &fst, u8 *prefix_ptr, siz...
```

[↑ Back to docs](fst_cppm_docs.md)

### `max_len`

```

    void Reset(u8 *min_ptr, size_t min_len, u8 *max_ptr, size_t max_len) {
        Bound min(Bound::kIncluded, min_ptr, min_len);
```

[↑ Back to docs](fst_cppm_docs.md)

### `max_ptr`

```

    void Reset(u8 *min_ptr, size_t min_len, u8 *max_ptr, size_t max_len) {
        Bound min(Bound::kIncluded, min_ptr, min_len);
```

[↑ Back to docs](fst_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fst_cppm_docs.md)

### `means`

```
        // The special check for EMPTY_ADDRESS is needed since an empty FST
        // has a root node that is empty and final, which means it has the...
```

[↑ Back to docs](fst_cppm_docs.md)

### `meta_`

```
private:
    Meta meta_;
    u8 *data_ptr_;
```

[↑ Back to docs](fst_cppm_docs.md)

### `method`

```
    /// FST is performed. Callers may opt into integrity checks via the
    /// [`Fst::verify`](struct.Fst.html#method.verify) method.
    ///
```

[↑ Back to docs](fst_cppm_docs.md)

### `might`

```
        // N.B. We do not necessarily need to stop in a final state, unlike
        // the one-off `find` method. For the example, the given bound mig...
```

[↑ Back to docs](fst_cppm_docs.md)

### `min`

```

/// An acyclic deterministic finite state transducer.
///
```

[↑ Back to docs](fst_cppm_docs.md)

### `min_len`

```

    void Reset(u8 *min_ptr, size_t min_len, u8 *max_ptr, size_t max_len) {
        Bound min(Bound::kIncluded, min_ptr, min_len);
```

[↑ Back to docs](fst_cppm_docs.md)

### `min_ptr`

```

    void Reset(u8 *min_ptr, size_t min_len, u8 *max_ptr, size_t max_len) {
        Bound min(Bound::kIncluded, min_ptr, min_len);
```

[↑ Back to docs](fst_cppm_docs.md)

### `minimum`

```
    /// Seeks the underlying stream such that the next key to be read is the
    /// smallest key in the underlying fst that satisfies the given minim...
```

[↑ Back to docs](fst_cppm_docs.md)

### `mismatch`

```
    /// transducer builder (`Builder` qualifies). If the format is invalid or
    /// if there is a mismatch between the API version of this library a...
```

[↑ Back to docs](fst_cppm_docs.md)

### `missing`

```
    size_t len_;
    /// A checksum is missing when the FST version is <= 2. (Checksums were
    /// added in version 3.)
```

[↑ Back to docs](fst_cppm_docs.md)

### `module`

```

export module infinity_core:fst.fst;

```

[↑ Back to docs](fst_cppm_docs.md)

### `must`

```
    ///
    /// The fst must have been written with a compatible finite state
    /// transducer builder (`Builder` qualifies). If the format is inval...
```

[↑ Back to docs](fst_cppm_docs.md)


## N

### `Next`

```
    /// @return true if found next pair, false if not
    bool Next(std::vector<u8> &key, u64 &val) {
        while (!stack_.empty()) {
```

[↑ Back to docs](fst_cppm_docs.md)

### `Node`

```
        size_t ti;
        Node node = Root();
        for (size_t i = 0; i < key_len; i++) {
```

[↑ Back to docs](fst_cppm_docs.md)

### `NodeAt`

```
            Transition t = node.TransAt(ti);
            node = NodeAt(t.addr_);
            out = out.Cat(t.out_);
```

[↑ Back to docs](fst_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](fst_cppm_docs.md)

### `near`

```
        // The root node is always the last node written, so its address should
        // be near the end. After the root node is written, we still h...
```

[↑ Back to docs](fst_cppm_docs.md)

### `necessarily`

```
        // reader states so that the reader can pick up where we left off.
        // N.B. We do not necessarily need to stop in a final state, unlike...
```

[↑ Back to docs](fst_cppm_docs.md)

### `need`

```
        //
        // The special check for EMPTY_ADDRESS is needed since an empty FST
        // has a root node that is empty and final, which means...
```

[↑ Back to docs](fst_cppm_docs.md)

### `needed`

```
        //
        // The special check for EMPTY_ADDRESS is needed since an empty FST
        // has a root node that is empty and final, which means...
```

[↑ Back to docs](fst_cppm_docs.md)

### `next`

```

    /// @brief Get next key-value pair per lexicographical order
    /// @param key Stores the key of the pair when found
```

[↑ Back to docs](fst_cppm_docs.md)

### `next_node`

```
            Output out = state.out_.Cat(trans.out_);
            Node next_node = fst_.NodeAt(trans.addr_);
            inp_.push_back(trans.inp_);
```

[↑ Back to docs](fst_cppm_docs.md)

### `node`

```
import :fst.bytes;
import :fst.node;

```

[↑ Back to docs](fst_cppm_docs.md)

### `node_`

```
struct StreamState {
    Node node_;
    size_t trans_;
```

[↑ Back to docs](fst_cppm_docs.md)

### `nodes`

```
        // special address `0`. In that case, the FST is the smallest it can
        // be: the version, type, root address and number of nodes. That'...
```

[↑ Back to docs](fst_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fst_cppm_docs.md)

### `ntrans_`

```
                size_t j = 0;
                for (; j < node.ntrans_; j++) {
                    Transition t = node.TransAt(j);
```

[↑ Back to docs](fst_cppm_docs.md)

### `number`

```
        // be near the end. After the root node is written, we still have to
        // write the root *address* and the number of keys in the FST, al...
```

[↑ Back to docs](fst_cppm_docs.md)


## O

### `Output`

```
    bool Get(u8 *key_ptr, size_t key_len, u64 &val) {
        Output out;
        size_t ti;
```

[↑ Back to docs](fst_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fst_cppm_docs.md)

### `obtained`

```
    ///
    /// Node addresses can be obtained by reading transitions on `Node` values.
    Node NodeAt(CompiledAddr addr) { return Node(addr, data_pt...
```

[↑ Back to docs](fst_cppm_docs.md)

### `off`

```
        // If the FST version is less than 3, then it does not have a checksum.
        size_t empty_total, addr_offset;
        empty_total = 36;
```

[↑ Back to docs](fst_cppm_docs.md)

### `one`

```
            if (end_at_.ExceededBy(inp_.data(), inp_.size())) {
                // We are done, forever.
                stack_.clear();
```

[↑ Back to docs](fst_cppm_docs.md)

### `only`

```
/// The short answer: it's just like a prefix trie, which compresses keys
/// based only on their prefixes, except that a automaton/transducer also
//...
```

[↑ Back to docs](fst_cppm_docs.md)

### `operate`

```
        // the program will probably panic. In the worst case, the FST will
        // operate but be subtly wrong. (This would require the bytes to b...
```

[↑ Back to docs](fst_cppm_docs.md)

### `operation`

```
    ///
    /// This operation is intentionally very cheap (no allocations and no
    /// copies). In particular, no verification on the integrity of ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `opt`

```
    /// added in version 3.)
    std::optional<u32> checksum_;
};
```

[↑ Back to docs](fst_cppm_docs.md)

### `optional`

```
    /// added in version 3.)
    std::optional<u32> checksum_;
};
```

[↑ Back to docs](fst_cppm_docs.md)

### `order`

```

/// A lexicographically ordered stream of key-value pairs from an fst.
export class FstStream {
```

[↑ Back to docs](fst_cppm_docs.md)

### `ordered`

```

/// A lexicographically ordered stream of key-value pairs from an fst.
export class FstStream {
```

[↑ Back to docs](fst_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fst_cppm_docs.md)

### `other`

```
    StreamState(const Node &node, size_t trans, Output out) : node_(node), trans_(trans), out_(out) {}
    StreamState(const StreamState &other) : nod...
```

[↑ Back to docs](fst_cppm_docs.md)

### `our`

```
        //
        // And finally, our calculation changes somewhat based on version.
        // If the FST version is less than 3, then it does not h...
```

[↑ Back to docs](fst_cppm_docs.md)

### `out`

```
    bool Get(u8 *key_ptr, size_t key_len, u64 &val) {
        Output out;
        size_t ti;
```

[↑ Back to docs](fst_cppm_docs.md)

### `out_`

```
            node = NodeAt(t.addr_);
            out = out.Cat(t.out_);
        }
```

[↑ Back to docs](fst_cppm_docs.md)

### `over`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fst_cppm_docs.md)


## P

### `pair`

```

/// A lexicographically ordered stream of key-value pairs from an fst.
export class FstStream {
```

[↑ Back to docs](fst_cppm_docs.md)

### `pairs`

```

/// A lexicographically ordered stream of key-value pairs from an fst.
export class FstStream {
```

[↑ Back to docs](fst_cppm_docs.md)

### `panic`

```
        // but probably unlikely. If this check reports a false positive, then
        // the program will probably panic. In the worst case, the FST ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `param`

```
    /// @brief Get next key-value pair per lexicographical order
    /// @param key Stores the key of the pair when found
    /// @param val Stores th...
```

[↑ Back to docs](fst_cppm_docs.md)

### `particular`

```
    /// This operation is intentionally very cheap (no allocations and no
    /// copies). In particular, no verification on the integrity of the
    ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `passes`

```
        //
        // If this check passes, it is still possible that the FST is invalid
        // but probably unlikely. If this check reports a fal...
```

[↑ Back to docs](fst_cppm_docs.md)

### `per`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `performed`

```
    /// copies). In particular, no verification on the integrity of the
    /// FST is performed. Callers may opt into integrity checks via the
    //...
```

[↑ Back to docs](fst_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `pick`

```
        // the FST. However, as we search, we need to maintain a stack of
        // reader states so that the reader can pick up where we left off.
 ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `point`

```
        // with the checksum. That's 20 bytes. The extra byte used below (21
        // and not 20) comes from the fact that the root address points t...
```

[↑ Back to docs](fst_cppm_docs.md)

### `points`

```
        // with the checksum. That's 20 bytes. The extra byte used below (21
        // and not 20) comes from the fact that the root address points t...
```

[↑ Back to docs](fst_cppm_docs.md)

### `pop_back`

```
                if (state.node_.Addr() != fst_.RootAddr()) {
                    inp_.pop_back();
                }
```

[↑ Back to docs](fst_cppm_docs.md)

### `positive`

```
        // If this check passes, it is still possible that the FST is invalid
        // but probably unlikely. If this check reports a false positive...
```

[↑ Back to docs](fst_cppm_docs.md)

### `possible`

```
        //
        // If this check passes, it is still possible that the FST is invalid
        // but probably unlikely. If this check reports a fal...
```

[↑ Back to docs](fst_cppm_docs.md)

### `prefix`

```
///
/// The short answer: it's just like a prefix trie, which compresses keys
/// based only on their prefixes, except that a automaton/transducer als...
```

[↑ Back to docs](fst_cppm_docs.md)

### `prefix_len`

```
    FstStream(Fst &fst, Bound min = Bound(), Bound max = Bound()) : fst_(fst) { Reset(min, max); }
    FstStream(Fst &fst, u8 *prefix_ptr, size_t pref...
```

[↑ Back to docs](fst_cppm_docs.md)

### `prefix_ptr`

```
    FstStream(Fst &fst, Bound min = Bound(), Bound max = Bound()) : fst_(fst) { Reset(min, max); }
    FstStream(Fst &fst, u8 *prefix_ptr, size_t pref...
```

[↑ Back to docs](fst_cppm_docs.md)

### `prefixes`

```
/// The short answer: it's just like a prefix trie, which compresses keys
/// based only on their prefixes, except that a automaton/transducer also
//...
```

[↑ Back to docs](fst_cppm_docs.md)

### `private`

```
export class Fst {
private:
    Meta meta_;
```

[↑ Back to docs](fst_cppm_docs.md)

### `probably`

```
        // If this check passes, it is still possible that the FST is invalid
        // but probably unlikely. If this check reports a false positive...
```

[↑ Back to docs](fst_cppm_docs.md)

### `procedure`

```
    /// 2. When the checksum in the FST does not match the computed checksum
    ///    performed by this procedure.
    void Verify() {
```

[↑ Back to docs](fst_cppm_docs.md)

### `proceeds`

```
                // Since this is a minimum bound, we need to find the
                // first transition in this node that proceeds the current
     ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `produced`

```
    /// 1. When a checksum does not exist, which is the case for FSTs that were
    ///    produced by the `fst` crate before version `0.4`.
    /// 2...
```

[↑ Back to docs](fst_cppm_docs.md)

### `program`

```
        // but probably unlikely. If this check reports a false positive, then
        // the program will probably panic. In the worst case, the FST ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `public`

```

public:
    /// Creates a transducer from its representation as a raw byte sequence.
```

[↑ Back to docs](fst_cppm_docs.md)

### `push_back`

```
            Node next_node = fst_.NodeAt(trans.addr_);
            inp_.push_back(trans.inp_);
            if (end_at_.ExceededBy(inp_.data(), inp_.si...
```

[↑ Back to docs](fst_cppm_docs.md)


## Q

### `qualifies`

```
    /// The fst must have been written with a compatible finite state
    /// transducer builder (`Builder` qualifies). If the format is invalid or
  ...
```

[↑ Back to docs](fst_cppm_docs.md)


## R

### `ReadU32LE`

```
        end = data_len - 4;
        checksum = ReadU32LE(data_ptr + data_len - 4);
        size_t root_addr = ReadU64LE(data_ptr + end - 8);
```

[↑ Back to docs](fst_cppm_docs.md)

### `ReadU64LE`

```
        }
        u64 version = ReadU64LE(data_ptr);
        if (version != VERSION) {
```

[↑ Back to docs](fst_cppm_docs.md)

### `Reset`

```
public:
    FstStream(Fst &fst, Bound min = Bound(), Bound max = Bound()) : fst_(fst) { Reset(min, max); }
    FstStream(Fst &fst, u8 *prefix_ptr, siz...
```

[↑ Back to docs](fst_cppm_docs.md)

### `Retrieves`

```

    /// Retrieves the value associated with a key.
    bool Get(u8 *key_ptr, size_t key_len, u64 &val) {
```

[↑ Back to docs](fst_cppm_docs.md)

### `Returns`

```

    /// Returns the number of keys in this fst.
    size_t Len() const { return meta_.len_; }
```

[↑ Back to docs](fst_cppm_docs.md)

### `Root`

```
    /// Returns the address of the root node of this fst.
    CompiledAddr RootAddr() { return meta_.root_addr_; }

```

[↑ Back to docs](fst_cppm_docs.md)

### `RootAddr`

```
    /// Returns the address of the root node of this fst.
    CompiledAddr RootAddr() { return meta_.root_addr_; }

```

[↑ Back to docs](fst_cppm_docs.md)

### `rather`

```
        // and not 20) comes from the fact that the root address points to
        // the last byte in the root node, rather than the byte immediately...
```

[↑ Back to docs](fst_cppm_docs.md)

### `raw`

```
public:
    /// Creates a transducer from its representation as a raw byte sequence.
    ///
```

[↑ Back to docs](fst_cppm_docs.md)

### `read`

```
    ///
    /// Node addresses can be obtained by reading transitions on `Node` values.
    Node NodeAt(CompiledAddr addr) { return Node(addr, data_pt...
```

[↑ Back to docs](fst_cppm_docs.md)

### `reader`

```
        // the FST. However, as we search, we need to maintain a stack of
        // reader states so that the reader can pick up where we left off.
 ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `reading`

```
    ///
    /// Node addresses can be obtained by reading transitions on `Node` values.
    Node NodeAt(CompiledAddr addr) { return Node(addr, data_pt...
```

[↑ Back to docs](fst_cppm_docs.md)

### `reports`

```
        // If this check passes, it is still possible that the FST is invalid
        // but probably unlikely. If this check reports a false positive...
```

[↑ Back to docs](fst_cppm_docs.md)

### `representation`

```
public:
    /// Creates a transducer from its representation as a raw byte sequence.
    ///
```

[↑ Back to docs](fst_cppm_docs.md)

### `require`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fst_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fst_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fst_cppm_docs.md)

### `return`

```
    /// if there is a mismatch between the API version of this library and the
    /// fst, then an error is returned.
    Fst(u8 *data_ptr, size_t da...
```

[↑ Back to docs](fst_cppm_docs.md)

### `returned`

```
    /// if there is a mismatch between the API version of this library and the
    /// fst, then an error is returned.
    Fst(u8 *data_ptr, size_t da...
```

[↑ Back to docs](fst_cppm_docs.md)

### `returns`

```
    ///
    /// This returns an error in two cases:
    ///
```

[↑ Back to docs](fst_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fst_cppm_docs.md)

### `root`

```
    u64 version_;
    CompiledAddr root_addr_;
    FstType ty_;
```

[↑ Back to docs](fst_cppm_docs.md)

### `root_addr`

```
    u64 version_;
    CompiledAddr root_addr_;
    FstType ty_;
```

[↑ Back to docs](fst_cppm_docs.md)

### `root_addr_`

```
    u64 version_;
    CompiledAddr root_addr_;
    FstType ty_;
```

[↑ Back to docs](fst_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `SeekMin`

```
        end_at_ = max;
        SeekMin(min);
    }
```

[↑ Back to docs](fst_cppm_docs.md)

### `Seeks`

```
private:
    /// Seeks the underlying stream such that the next key to be read is the
    /// smallest key in the underlying fst that satisfies the gi...
```

[↑ Back to docs](fst_cppm_docs.md)

### `Since`

```
                // given bound is not a prefix of any key in the FST.
                // Since this is a minimum bound, we need to find the
          ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `Size`

```
    /// Returns the number of bytes used by this fst.
    size_t Size() const { return data_len_; }

```

[↑ Back to docs](fst_cppm_docs.md)

### `Stores`

```
    /// @brief Get next key-value pair per lexicographical order
    /// @param key Stores the key of the pair when found
    /// @param val Stores th...
```

[↑ Back to docs](fst_cppm_docs.md)

### `StreamState`

```

struct StreamState {
    Node node_;
```

[↑ Back to docs](fst_cppm_docs.md)

### `satisfies`

```
    /// Seeks the underlying stream such that the next key to be read is the
    /// smallest key in the underlying fst that satisfies the given minim...
```

[↑ Back to docs](fst_cppm_docs.md)

### `scan`

```
    ///
    /// This will scan over all of the bytes in the underlying FST, so this
    /// may be an expensive operation depending on the size of the...
```

[↑ Back to docs](fst_cppm_docs.md)

### `search`

```
        // At this point, we need to find the starting location of `min` in
        // the FST. However, as we search, we need to maintain a stack of
...
```

[↑ Back to docs](fst_cppm_docs.md)

### `sequence`

```
public:
    /// Creates a transducer from its representation as a raw byte sequence.
    ///
```

[↑ Back to docs](fst_cppm_docs.md)

### `short`

```
///
/// The short answer: it's just like a prefix trie, which compresses keys
/// based only on their prefixes, except that a automaton/transducer als...
```

[↑ Back to docs](fst_cppm_docs.md)

### `should`

```
        size_t len = ReadU64LE(data_ptr + end - 16);
        // The root node is always the last node written, so its address should
        // be nea...
```

[↑ Back to docs](fst_cppm_docs.md)

### `since`

```
        //
        // The special check for EMPTY_ADDRESS is needed since an empty FST
        // has a root node that is empty and final, which means...
```

[↑ Back to docs](fst_cppm_docs.md)

### `size`

```
    FstType ty_;
    size_t len_;
    /// A checksum is missing when the FST version is <= 2. (Checksums were
```

[↑ Back to docs](fst_cppm_docs.md)

### `size_t`

```
    FstType ty_;
    size_t len_;
    /// A checksum is missing when the FST version is <= 2. (Checksums were
```

[↑ Back to docs](fst_cppm_docs.md)

### `smallest`

```
        // has a root node that is empty and final, which means it has the
        // special address `0`. In that case, the FST is the smallest it ca...
```

[↑ Back to docs](fst_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fst_cppm_docs.md)

### `somewhat`

```
        //
        // And finally, our calculation changes somewhat based on version.
        // If the FST version is less than 3, then it does not h...
```

[↑ Back to docs](fst_cppm_docs.md)

### `special`

```
        //
        // The special check for EMPTY_ADDRESS is needed since an empty FST
        // has a root node that is empty and final, which means...
```

[↑ Back to docs](fst_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `stack`

```
    std::vector<u8> inp_;
    std::vector<StreamState> stack_;

```

[↑ Back to docs](fst_cppm_docs.md)

### `stack_`

```
    std::vector<u8> inp_;
    std::vector<StreamState> stack_;

```

[↑ Back to docs](fst_cppm_docs.md)

### `starting`

```
        bool inclusive = min.IsInclusive();
        // At this point, we need to find the starting location of `min` in
        // the FST. However, a...
```

[↑ Back to docs](fst_cppm_docs.md)

### `state`

```

/// An acyclic deterministic finite state transducer.
///
```

[↑ Back to docs](fst_cppm_docs.md)

### `states`

```
    /// sure our stack is correct, which includes accounting for automaton
    /// states.
    void SeekMin(Bound min) {
```

[↑ Back to docs](fst_cppm_docs.md)

### `std`

```
    /// added in version 3.)
    std::optional<u32> checksum_;
};
```

[↑ Back to docs](fst_cppm_docs.md)

### `still`

```
        // The root node is always the last node written, so its address should
        // be near the end. After the root node is written, we still h...
```

[↑ Back to docs](fst_cppm_docs.md)

### `stop`

```
        // reader states so that the reader can pick up where we left off.
        // N.B. We do not necessarily need to stop in a final state, unlike...
```

[↑ Back to docs](fst_cppm_docs.md)

### `straight`

```
    ///
    /// This theoretically should be straight-forward, but we need to make
    /// sure our stack is correct, which includes accounting for au...
```

[↑ Back to docs](fst_cppm_docs.md)

### `stream`

```

/// A lexicographically ordered stream of key-value pairs from an fst.
export class FstStream {
```

[↑ Back to docs](fst_cppm_docs.md)

### `struct`

```

struct Meta {
    u64 version_;
```

[↑ Back to docs](fst_cppm_docs.md)

### `subtly`

```
        // the program will probably panic. In the worst case, the FST will
        // operate but be subtly wrong. (This would require the bytes to b...
```

[↑ Back to docs](fst_cppm_docs.md)

### `such`

```
private:
    /// Seeks the underlying stream such that the next key to be read is the
    /// smallest key in the underlying fst that satisfies the gi...
```

[↑ Back to docs](fst_cppm_docs.md)

### `suffixes`

```
/// based only on their prefixes, except that a automaton/transducer also
/// compresses suffixes.

```

[↑ Back to docs](fst_cppm_docs.md)

### `sum`

```
    size_t len_;
    /// A checksum is missing when the FST version is <= 2. (Checksums were
    /// added in version 3.)
```

[↑ Back to docs](fst_cppm_docs.md)

### `sure`

```
    /// This theoretically should be straight-forward, but we need to make
    /// sure our stack is correct, which includes accounting for automaton
...
```

[↑ Back to docs](fst_cppm_docs.md)


## T

### `That`

```
        // write the root *address* and the number of keys in the FST, along
        // with the checksum. That's 20 bytes. The extra byte used below ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `The`

```
///
/// The short answer: it's just like a prefix trie, which compresses keys
/// based only on their prefixes, except that a automaton/transducer als...
```

[↑ Back to docs](fst_cppm_docs.md)

### `This`

```
    ///
    /// This operation is intentionally very cheap (no allocations and no
    /// copies). In particular, no verification on the integrity of ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `TransAt`

```
            }
            Transition t = node.TransAt(ti);
            node = NodeAt(t.addr_);
```

[↑ Back to docs](fst_cppm_docs.md)

### `Transition`

```
            }
            Transition t = node.TransAt(ti);
            node = NodeAt(t.addr_);
```

[↑ Back to docs](fst_cppm_docs.md)

### `than`

```
        // and not 20) comes from the fact that the root address points to
        // the last byte in the root node, rather than the byte immediately...
```

[↑ Back to docs](fst_cppm_docs.md)

### `that`

```
/// The short answer: it's just like a prefix trie, which compresses keys
/// based only on their prefixes, except that a automaton/transducer also
//...
```

[↑ Back to docs](fst_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fst_cppm_docs.md)

### `their`

```
/// The short answer: it's just like a prefix trie, which compresses keys
/// based only on their prefixes, except that a automaton/transducer also
//...
```

[↑ Back to docs](fst_cppm_docs.md)

### `then`

```
    /// if there is a mismatch between the API version of this library and the
    /// fst, then an error is returned.
    Fst(u8 *data_ptr, size_t da...
```

[↑ Back to docs](fst_cppm_docs.md)

### `theoretically`

```
    ///
    /// This theoretically should be straight-forward, but we need to make
    /// sure our stack is correct, which includes accounting for au...
```

[↑ Back to docs](fst_cppm_docs.md)

### `there`

```
    /// transducer builder (`Builder` qualifies). If the format is invalid or
    /// if there is a mismatch between the API version of this library a...
```

[↑ Back to docs](fst_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](fst_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fst_cppm_docs.md)

### `trans`

```

/// An acyclic deterministic finite state transducer.
///
```

[↑ Back to docs](fst_cppm_docs.md)

### `trans_`

```
    Node node_;
    size_t trans_;
    Output out_;
```

[↑ Back to docs](fst_cppm_docs.md)

### `transducer`

```

/// An acyclic deterministic finite state transducer.
///
```

[↑ Back to docs](fst_cppm_docs.md)

### `transition`

```
    ///
    /// Node addresses can be obtained by reading transitions on `Node` values.
    Node NodeAt(CompiledAddr addr) { return Node(addr, data_pt...
```

[↑ Back to docs](fst_cppm_docs.md)

### `transitions`

```
    ///
    /// Node addresses can be obtained by reading transitions on `Node` values.
    Node NodeAt(CompiledAddr addr) { return Node(addr, data_pt...
```

[↑ Back to docs](fst_cppm_docs.md)

### `tricky`

```
            } else {
                // This is a little tricky. We're in this case if the
                // given bound is not a prefix of any key i...
```

[↑ Back to docs](fst_cppm_docs.md)

### `trie`

```
///
/// The short answer: it's just like a prefix trie, which compresses keys
/// based only on their prefixes, except that a automaton/transducer als...
```

[↑ Back to docs](fst_cppm_docs.md)

### `true`

```

    /// Returns true if and only if this fst has no keys.
    bool IsEmpty() const { return meta_.len_ == 0; }
```

[↑ Back to docs](fst_cppm_docs.md)

### `two`

```
    ///
    /// This returns an error in two cases:
    ///
```

[↑ Back to docs](fst_cppm_docs.md)

### `ty_`

```

export module infinity_core:fst.fst;

```

[↑ Back to docs](fst_cppm_docs.md)

### `type`

```
        // special address `0`. In that case, the FST is the smallest it can
        // be: the version, type, root address and number of nodes. That'...
```

[↑ Back to docs](fst_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fst_cppm_docs.md)

### `UnrecoverableError`

```
        if (data_len < 36) {
            UnrecoverableError(fmt::format("FST invalid fst size, data_len {}", data_len));
        }
```

[↑ Back to docs](fst_cppm_docs.md)

### `u32`

```
    /// added in version 3.)
    std::optional<u32> checksum_;
};
```

[↑ Back to docs](fst_cppm_docs.md)

### `u64`

```
struct Meta {
    u64 version_;
    CompiledAddr root_addr_;
```

[↑ Back to docs](fst_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fst_cppm_docs.md)

### `underlying`

```
    ///
    /// This will scan over all of the bytes in the underlying FST, so this
    /// may be an expensive operation depending on the size of the...
```

[↑ Back to docs](fst_cppm_docs.md)

### `unlike`

```
        // If this check passes, it is still possible that the FST is invalid
        // but probably unlikely. If this check reports a false positive...
```

[↑ Back to docs](fst_cppm_docs.md)

### `unlikely`

```
        // If this check passes, it is still possible that the FST is invalid
        // but probably unlikely. If this check reports a false positive...
```

[↑ Back to docs](fst_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fst_cppm_docs.md)

### `used`

```
        // write the root *address* and the number of keys in the FST, along
        // with the checksum. That's 20 bytes. The extra byte used below ...
```

[↑ Back to docs](fst_cppm_docs.md)


## V

### `VERSION`

```
        u64 version = ReadU64LE(data_ptr);
        if (version != VERSION) {
            UnrecoverableError(fmt::format("FST version mismatch, expecte...
```

[↑ Back to docs](fst_cppm_docs.md)

### `Value`

```
        out = out.Cat(node.FinalOutput());
        val = out.Value();
        return true;
```

[↑ Back to docs](fst_cppm_docs.md)

### `Verify`

```
    ///    performed by this procedure.
    void Verify() {
        if (!meta_.checksum_.has_value()) {
```

[↑ Back to docs](fst_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fst_cppm_docs.md)

### `val`

```
    /// The fst must have been written with a compatible finite state
    /// transducer builder (`Builder` qualifies). If the format is invalid or
  ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `value`

```
    void Verify() {
        if (!meta_.checksum_.has_value()) {
            UnrecoverableError("FST checksum is missing");
```

[↑ Back to docs](fst_cppm_docs.md)

### `values`

```
    ///
    /// Node addresses can be obtained by reading transitions on `Node` values.
    Node NodeAt(CompiledAddr addr) { return Node(addr, data_pt...
```

[↑ Back to docs](fst_cppm_docs.md)

### `vector`

```
    } ty_ = kUnbounded;
    std::vector<u8> key_;

```

[↑ Back to docs](fst_cppm_docs.md)

### `verification`

```
    /// This operation is intentionally very cheap (no allocations and no
    /// copies). In particular, no verification on the integrity of the
    ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `verify`

```
    /// FST is performed. Callers may opt into integrity checks via the
    /// [`Fst::verify`](struct.Fst.html#method.verify) method.
    ///
```

[↑ Back to docs](fst_cppm_docs.md)

### `version`

```
struct Meta {
    u64 version_;
    CompiledAddr root_addr_;
```

[↑ Back to docs](fst_cppm_docs.md)

### `version_`

```
struct Meta {
    u64 version_;
    CompiledAddr root_addr_;
```

[↑ Back to docs](fst_cppm_docs.md)

### `very`

```
    ///
    /// This operation is intentionally very cheap (no allocations and no
    /// copies). In particular, no verification on the integrity of ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `via`

```
    /// copies). In particular, no verification on the integrity of the
    /// FST is performed. Callers may opt into integrity checks via the
    //...
```

[↑ Back to docs](fst_cppm_docs.md)

### `void`

```
    ///    performed by this procedure.
    void Verify() {
        if (!meta_.checksum_.has_value()) {
```

[↑ Back to docs](fst_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fst_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fst_cppm_docs.md)

### `When`

```
    ///
    /// 1. When a checksum does not exist, which is the case for FSTs that were
    ///    produced by the `fst` crate before version `0.4`.
```

[↑ Back to docs](fst_cppm_docs.md)

### `were`

```
    size_t len_;
    /// A checksum is missing when the FST version is <= 2. (Checksums were
    /// added in version 3.)
```

[↑ Back to docs](fst_cppm_docs.md)

### `when`

```
    size_t len_;
    /// A checksum is missing when the FST version is <= 2. (Checksums were
    /// added in version 3.)
```

[↑ Back to docs](fst_cppm_docs.md)

### `where`

```
        // the FST. However, as we search, we need to maintain a stack of
        // reader states so that the reader can pick up where we left off.
 ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `which`

```
///
/// The short answer: it's just like a prefix trie, which compresses keys
/// based only on their prefixes, except that a automaton/transducer als...
```

[↑ Back to docs](fst_cppm_docs.md)

### `while`

```
    bool Next(std::vector<u8> &key, u64 &val) {
        while (!stack_.empty()) {
            StreamState &state = stack_.back();
```

[↑ Back to docs](fst_cppm_docs.md)

### `will`

```
        // but probably unlikely. If this check reports a false positive, then
        // the program will probably panic. In the worst case, the FST ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fst_cppm_docs.md)

### `work`

```
///
/// # How does it work?
///
```

[↑ Back to docs](fst_cppm_docs.md)

### `worst`

```
        // but probably unlikely. If this check reports a false positive, then
        // the program will probably panic. In the worst case, the FST ...
```

[↑ Back to docs](fst_cppm_docs.md)

### `would`

```
        // the program will probably panic. In the worst case, the FST will
        // operate but be subtly wrong. (This would require the bytes to b...
```

[↑ Back to docs](fst_cppm_docs.md)

### `write`

```
        // be near the end. After the root node is written, we still have to
        // write the root *address* and the number of keys in the FST, al...
```

[↑ Back to docs](fst_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fst_cppm_docs.md)

### `written`

```
    ///
    /// The fst must have been written with a compatible finite state
    /// transducer builder (`Builder` qualifies). If the format is inval...
```

[↑ Back to docs](fst_cppm_docs.md)

### `wrong`

```
        // the program will probably panic. In the worst case, the FST will
        // operate but be subtly wrong. (This would require the bytes to b...
```

[↑ Back to docs](fst_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fst_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fst_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fst_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
