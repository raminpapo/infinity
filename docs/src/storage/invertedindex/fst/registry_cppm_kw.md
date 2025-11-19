# Keywords Index: registry.cppm

**Source:** `src/storage/invertedindex/fst/registry.cppm`
**Total Keywords:** 126

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](registry_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](registry_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](registry_cppm_docs.md)

### `Assume`

```

    // Insert the pair into the given slot. Assume key.Hash()==slot. The existing one at the given slot is discared silently.
    void Insert(size_t ...
```

[↑ Back to docs](registry_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](registry_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](registry_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](registry_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](registry_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](registry_cppm_docs.md)

### `bool`

```
struct RegistryEntry {
    bool found_{false};
    union {
```

[↑ Back to docs](registry_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](registry_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](registry_cppm_docs.md)

### `can`

```
/**
A registry is fixed-capacity hash table that can be used to store the pairs of (Key, Val).
*/
```

[↑ Back to docs](registry_cppm_docs.md)

### `capacity`

```
/**
A registry is fixed-capacity hash table that can be used to store the pairs of (Key, Val).
*/
```

[↑ Back to docs](registry_cppm_docs.md)

### `class`

```
export template <typename Key, typename Val>
class Registry {
private:
```

[↑ Back to docs](registry_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](registry_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](registry_cppm_docs.md)

### `const`

```
    // Find the entry with the given key.
    RegistryEntry<Val> Find(const Key &key) {
        RegistryEntry<Val> ent;
```

[↑ Back to docs](registry_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](registry_cppm_docs.md)


## D

### `default`

```
    };
    RegistryEntry() = default;
};
```

[↑ Back to docs](registry_cppm_docs.md)

### `discared`

```

    // Insert the pair into the given slot. Assume key.Hash()==slot. The existing one at the given slot is discared silently.
    void Insert(size_t ...
```

[↑ Back to docs](registry_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](registry_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](registry_cppm_docs.md)

### `else`

```
            ent.value_ = table_[slot].value_;
        } else {
            ent.slot_ = slot;
```

[↑ Back to docs](registry_cppm_docs.md)

### `ent`

```

    // Find the entry with the given key.
    RegistryEntry<Val> Find(const Key &key) {
```

[↑ Back to docs](registry_cppm_docs.md)

### `entry`

```

    // Find the entry with the given key.
    RegistryEntry<Val> Find(const Key &key) {
```

[↑ Back to docs](registry_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](registry_cppm_docs.md)

### `existing`

```

    // Insert the pair into the given slot. Assume key.Hash()==slot. The existing one at the given slot is discared silently.
    void Insert(size_t ...
```

[↑ Back to docs](registry_cppm_docs.md)

### `explicit`

```
public:
    explicit Registry(size_t table_size_shift) : mask_((1ULL << table_size_shift) - 1ULL) { table_.resize(1ULL << table_size_shift); }

```

[↑ Back to docs](registry_cppm_docs.md)

### `export`

```

export module infinity_core:fst.registry;

```

[↑ Back to docs](registry_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](registry_cppm_docs.md)


## F

### `Find`

```

    // Find the entry with the given key.
    RegistryEntry<Val> Find(const Key &key) {
```

[↑ Back to docs](registry_cppm_docs.md)

### `false`

```
struct RegistryEntry {
    bool found_{false};
    union {
```

[↑ Back to docs](registry_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](registry_cppm_docs.md)

### `fixed`

```
/**
A registry is fixed-capacity hash table that can be used to store the pairs of (Key, Val).
*/
```

[↑ Back to docs](registry_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](registry_cppm_docs.md)

### `found`

```
struct RegistryEntry {
    bool found_{false};
    union {
```

[↑ Back to docs](registry_cppm_docs.md)

### `found_`

```
struct RegistryEntry {
    bool found_{false};
    union {
```

[↑ Back to docs](registry_cppm_docs.md)

### `fst`

```

export module infinity_core:fst.registry;

```

[↑ Back to docs](registry_cppm_docs.md)


## G

### `given`

```

    // Find the entry with the given key.
    RegistryEntry<Val> Find(const Key &key) {
```

[↑ Back to docs](registry_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](registry_cppm_docs.md)


## H

### `Hash`

```
        RegistryEntry<Val> ent;
        size_t slot = key.Hash() & mask_;
        if (table_[slot].key_ == key) {
```

[↑ Back to docs](registry_cppm_docs.md)

### `hash`

```
/**
A registry is fixed-capacity hash table that can be used to store the pairs of (Key, Val).
*/
```

[↑ Back to docs](registry_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](registry_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](registry_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](registry_cppm_docs.md)

### `Insert`

```

    // Insert the pair into the given slot. Assume key.Hash()==slot. The existing one at the given slot is discared silently.
    void Insert(size_t ...
```

[↑ Back to docs](registry_cppm_docs.md)

### `iff`

```
    union {
        size_t slot_; // valid iff found==false
        Val value_;   // valid iff found==true
```

[↑ Back to docs](registry_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](registry_cppm_docs.md)

### `import`

```

import std.compat;

```

[↑ Back to docs](registry_cppm_docs.md)

### `infinity`

```

export module infinity_core:fst.registry;

```

[↑ Back to docs](registry_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:fst.registry;

```

[↑ Back to docs](registry_cppm_docs.md)

### `into`

```

    // Insert the pair into the given slot. Assume key.Hash()==slot. The existing one at the given slot is discared silently.
    void Insert(size_t ...
```

[↑ Back to docs](registry_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](registry_cppm_docs.md)

### `Key`

```
/**
A registry is fixed-capacity hash table that can be used to store the pairs of (Key, Val).
*/
```

[↑ Back to docs](registry_cppm_docs.md)

### `key`

```
struct RegistryCell {
    Key key_;
    Val value_;
```

[↑ Back to docs](registry_cppm_docs.md)

### `key_`

```
struct RegistryCell {
    Key key_;
    Val value_;
```

[↑ Back to docs](registry_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](registry_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](registry_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](registry_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](registry_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](registry_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](registry_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](registry_cppm_docs.md)


## M

### `mask_`

```
    std::vector<RegistryCell<Key, Val>> table_;
    size_t mask_;

```

[↑ Back to docs](registry_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](registry_cppm_docs.md)

### `module`

```

export module infinity_core:fst.registry;

```

[↑ Back to docs](registry_cppm_docs.md)

### `move`

```
    void Insert(size_t slot, Key &key, Val value) {
        table_[slot].key_ = std::move(key);
        table_[slot].value_ = value;
```

[↑ Back to docs](registry_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](registry_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](registry_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](registry_cppm_docs.md)

### `one`

```

    // Insert the pair into the given slot. Assume key.Hash()==slot. The existing one at the given slot is discared silently.
    void Insert(size_t ...
```

[↑ Back to docs](registry_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](registry_cppm_docs.md)


## P

### `pair`

```
/**
A registry is fixed-capacity hash table that can be used to store the pairs of (Key, Val).
*/
```

[↑ Back to docs](registry_cppm_docs.md)

### `pairs`

```
/**
A registry is fixed-capacity hash table that can be used to store the pairs of (Key, Val).
*/
```

[↑ Back to docs](registry_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](registry_cppm_docs.md)

### `private`

```
class Registry {
private:
    std::vector<RegistryCell<Key, Val>> table_;
```

[↑ Back to docs](registry_cppm_docs.md)

### `public`

```

public:
    explicit Registry(size_t table_size_shift) : mask_((1ULL << table_size_shift) - 1ULL) { table_.resize(1ULL << table_size_shift); }
```

[↑ Back to docs](registry_cppm_docs.md)


## R

### `Registry`

```
template <typename Key, typename Val>
struct RegistryCell {
    Key key_;
```

[↑ Back to docs](registry_cppm_docs.md)

### `RegistryCell`

```
template <typename Key, typename Val>
struct RegistryCell {
    Key key_;
```

[↑ Back to docs](registry_cppm_docs.md)

### `RegistryEntry`

```
export template <typename Val>
struct RegistryEntry {
    bool found_{false};
```

[↑ Back to docs](registry_cppm_docs.md)

### `registry`

```

export module infinity_core:fst.registry;

```

[↑ Back to docs](registry_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](registry_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](registry_cppm_docs.md)

### `resize`

```
public:
    explicit Registry(size_t table_size_shift) : mask_((1ULL << table_size_shift) - 1ULL) { table_.resize(1ULL << table_size_shift); }

```

[↑ Back to docs](registry_cppm_docs.md)

### `return`

```
        }
        return ent;
    }
```

[↑ Back to docs](registry_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](registry_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](registry_cppm_docs.md)

### `silently`

```

    // Insert the pair into the given slot. Assume key.Hash()==slot. The existing one at the given slot is discared silently.
    void Insert(size_t ...
```

[↑ Back to docs](registry_cppm_docs.md)

### `size_t`

```
    union {
        size_t slot_; // valid iff found==false
        Val value_;   // valid iff found==true
```

[↑ Back to docs](registry_cppm_docs.md)

### `slot`

```
    union {
        size_t slot_; // valid iff found==false
        Val value_;   // valid iff found==true
```

[↑ Back to docs](registry_cppm_docs.md)

### `slot_`

```
    union {
        size_t slot_; // valid iff found==false
        Val value_;   // valid iff found==true
```

[↑ Back to docs](registry_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](registry_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](registry_cppm_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](registry_cppm_docs.md)

### `store`

```
/**
A registry is fixed-capacity hash table that can be used to store the pairs of (Key, Val).
*/
```

[↑ Back to docs](registry_cppm_docs.md)

### `struct`

```
template <typename Key, typename Val>
struct RegistryCell {
    Key key_;
```

[↑ Back to docs](registry_cppm_docs.md)


## T

### `The`

```

    // Insert the pair into the given slot. Assume key.Hash()==slot. The existing one at the given slot is discared silently.
    void Insert(size_t ...
```

[↑ Back to docs](registry_cppm_docs.md)

### `table`

```
/**
A registry is fixed-capacity hash table that can be used to store the pairs of (Key, Val).
*/
```

[↑ Back to docs](registry_cppm_docs.md)

### `table_`

```
private:
    std::vector<RegistryCell<Key, Val>> table_;
    size_t mask_;
```

[↑ Back to docs](registry_cppm_docs.md)

### `table_size_shift`

```
public:
    explicit Registry(size_t table_size_shift) : mask_((1ULL << table_size_shift) - 1ULL) { table_.resize(1ULL << table_size_shift); }

```

[↑ Back to docs](registry_cppm_docs.md)

### `template`

```

template <typename Key, typename Val>
struct RegistryCell {
```

[↑ Back to docs](registry_cppm_docs.md)

### `that`

```
/**
A registry is fixed-capacity hash table that can be used to store the pairs of (Key, Val).
*/
```

[↑ Back to docs](registry_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](registry_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](registry_cppm_docs.md)

### `true`

```
        size_t slot_; // valid iff found==false
        Val value_;   // valid iff found==true
    };
```

[↑ Back to docs](registry_cppm_docs.md)

### `typename`

```

template <typename Key, typename Val>
struct RegistryCell {
```

[↑ Back to docs](registry_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](registry_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](registry_cppm_docs.md)

### `union`

```
    bool found_{false};
    union {
        size_t slot_; // valid iff found==false
```

[↑ Back to docs](registry_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](registry_cppm_docs.md)

### `used`

```
/**
A registry is fixed-capacity hash table that can be used to store the pairs of (Key, Val).
*/
```

[↑ Back to docs](registry_cppm_docs.md)


## V

### `Val`

```
/**
A registry is fixed-capacity hash table that can be used to store the pairs of (Key, Val).
*/
```

[↑ Back to docs](registry_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](registry_cppm_docs.md)

### `valid`

```
    union {
        size_t slot_; // valid iff found==false
        Val value_;   // valid iff found==true
```

[↑ Back to docs](registry_cppm_docs.md)

### `value`

```
    Key key_;
    Val value_;
};
```

[↑ Back to docs](registry_cppm_docs.md)

### `value_`

```
    Key key_;
    Val value_;
};
```

[↑ Back to docs](registry_cppm_docs.md)

### `vector`

```
private:
    std::vector<RegistryCell<Key, Val>> table_;
    size_t mask_;
```

[↑ Back to docs](registry_cppm_docs.md)

### `void`

```
    // Insert the pair into the given slot. Assume key.Hash()==slot. The existing one at the given slot is discared silently.
    void Insert(size_t s...
```

[↑ Back to docs](registry_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](registry_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](registry_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](registry_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](registry_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](registry_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](registry_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](registry_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
