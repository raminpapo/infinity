# Keywords Index: ring_buffer_iterator.cppm

**Source:** `src/network/ring_buffer_iterator.cppm`
**Total Keywords:** 139

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `Assert`

```
    RingBufferIterator &operator=(const RingBufferIterator &other) {
        //        Assert<NetworkException>(&data_ == &other.data_, "The two itera...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `array`

```
public:
    explicit RingBufferIterator(std::array<char, PG_MSG_BUFFER_SIZE> &data, size_t position = 0) : data_(data), position_(position) {
#ifdef I...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `array_idx`

```
    static inline void CopyN(const char *src, size_t len, RingBufferIterator &result_iter) {
        for (size_t str_idx = 0, array_idx = result_iter....
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `arrays`

```
    RingBufferIterator &operator=(const RingBufferIterator &other) {
        //        Assert<NetworkException>(&data_ == &other.data_, "The two itera...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `Below`

```

    // Below three member function are used by boost::iterator::iterator_facade
    [[nodiscard]] inline bool equal(RingBufferIterator const &other) ...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `begin_iter`

```

    static inline i64 Distance(const RingBufferIterator &begin_iter, const RingBufferIterator &end_iter) {
        return static_cast<i64>(end_iter.p...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `bool`

```
    // Below three member function are used by boost::iterator::iterator_facade
    [[nodiscard]] inline bool equal(RingBufferIterator const &other) c...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `boost`

```

    // Below three member function are used by boost::iterator::iterator_facade
    [[nodiscard]] inline bool equal(RingBufferIterator const &other) ...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `Copy`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `CopyN`

```

    static inline void CopyN(const RingBufferIterator &begin_iter, size_t len, char *output) {
        RingBufferIterator iter = begin_iter;
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `char`

```
public:
    explicit RingBufferIterator(std::array<char, PG_MSG_BUFFER_SIZE> &data, size_t position = 0) : data_(data), position_(position) {
#ifdef I...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `class`

```

export class RingBufferIterator {
public:
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `const`

```

    RingBufferIterator(const RingBufferIterator &other) : data_(other.data_), position_(other.position_) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("RingBufferIterator");
#endif
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `Distance`

```

    static inline i64 Distance(const RingBufferIterator &begin_iter, const RingBufferIterator &end_iter) {
        return static_cast<i64>(end_iter.p...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `data`

```
public:
    explicit RingBufferIterator(std::array<char, PG_MSG_BUFFER_SIZE> &data, size_t position = 0) : data_(data), position_(position) {
#ifdef I...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `data_`

```
public:
    explicit RingBufferIterator(std::array<char, PG_MSG_BUFFER_SIZE> &data, size_t position = 0) : data_(data), position_(position) {
#ifdef I...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `default_values`

```

import :default_values;

```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `dereference`

```

    [[nodiscard]] inline char dereference() const { return data_[position_]; }

```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `different`

```
    RingBufferIterator &operator=(const RingBufferIterator &other) {
        //        Assert<NetworkException>(&data_ == &other.data_, "The two itera...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `else`

```
                return iter;
            } else {
                iter.increment();
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `end_iter`

```

    static inline i64 Distance(const RingBufferIterator &begin_iter, const RingBufferIterator &end_iter) {
        return static_cast<i64>(end_iter.p...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("RingBufferIterator");
#endif
    }
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `equal`

```
    // Below three member function are used by boost::iterator::iterator_facade
    [[nodiscard]] inline bool equal(RingBufferIterator const &other) c...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `explicit`

```
public:
    explicit RingBufferIterator(std::array<char, PG_MSG_BUFFER_SIZE> &data, size_t position = 0) : data_(data), position_(position) {
#ifdef I...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `export`

```

export module infinity_core:ring_buffer_iterator;

```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)


## F

### `Find`

```

    static inline RingBufferIterator Find(const RingBufferIterator &begin_iter, const RingBufferIterator &end_iter, char finding) {
        RingBuffe...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `finding`

```

    static inline RingBufferIterator Find(const RingBufferIterator &begin_iter, const RingBufferIterator &end_iter, char finding) {
        RingBuffe...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `from`

```
    RingBufferIterator &operator=(const RingBufferIterator &other) {
        //        Assert<NetworkException>(&data_ == &other.data_, "The two itera...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `function`

```

    // Below three member function are used by boost::iterator::iterator_facade
    [[nodiscard]] inline bool equal(RingBufferIterator const &other) ...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)


## G

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("RingBufferIterator");
#endif
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
    explicit RingBufferIterator(std::array<char, PG_MSG_BUFFER_SIZE> &data, size_t position = 0) : data_(data), position_(position) {
#ifdef INFINITY_...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("RingBufferIterator");
#endif
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `i64`

```

    static inline i64 Distance(const RingBufferIterator &begin_iter, const RingBufferIterator &end_iter) {
        return static_cast<i64>(end_iter.p...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `idx`

```
        RingBufferIterator iter = begin_iter;
        for (size_t idx = 0; idx < len; ++idx) {
            output[idx] = iter.dereference();
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `ifdef`

```
    explicit RingBufferIterator(std::array<char, PG_MSG_BUFFER_SIZE> &data, size_t position = 0) : data_(data), position_(position) {
#ifdef INFINITY_...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `import`

```

import :default_values;

```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `increment`

```

    inline void increment() { position_ = (position_ + 1) % PG_MSG_BUFFER_SIZE; }

```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `infinity`

```

export module infinity_core:ring_buffer_iterator;

```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:ring_buffer_iterator;

```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `inline`

```
    // Below three member function are used by boost::iterator::iterator_facade
    [[nodiscard]] inline bool equal(RingBufferIterator const &other) c...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `iter`

```

export module infinity_core:ring_buffer_iterator;

```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `iterator`

```

export module infinity_core:ring_buffer_iterator;

```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `iterator_facade`

```

    // Below three member function are used by boost::iterator::iterator_facade
    [[nodiscard]] inline bool equal(RingBufferIterator const &other) ...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `iterators`

```
    RingBufferIterator &operator=(const RingBufferIterator &other) {
        //        Assert<NetworkException>(&data_ == &other.data_, "The two itera...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `len`

```

    static inline void CopyN(const RingBufferIterator &begin_iter, size_t len, char *output) {
        RingBufferIterator iter = begin_iter;
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `member`

```

    // Below three member function are used by boost::iterator::iterator_facade
    [[nodiscard]] inline bool equal(RingBufferIterator const &other) ...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `module`

```

export module infinity_core:ring_buffer_iterator;

```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)


## N

### `NetworkException`

```
    RingBufferIterator &operator=(const RingBufferIterator &other) {
        //        Assert<NetworkException>(&data_ == &other.data_, "The two itera...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `nodiscard`

```
    // Below three member function are used by boost::iterator::iterator_facade
    [[nodiscard]] inline bool equal(RingBufferIterator const &other) c...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `operator`

```

    RingBufferIterator &operator=(const RingBufferIterator &other) {
        //        Assert<NetworkException>(&data_ == &other.data_, "The two iter...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `other`

```

    RingBufferIterator(const RingBufferIterator &other) : data_(other.data_), position_(other.position_) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `output`

```

    static inline void Copy(const RingBufferIterator &begin_iter, const RingBufferIterator &end_iter, std::string &output) {
        size_t size = Di...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)


## P

### `PG_MSG_BUFFER_SIZE`

```
public:
    explicit RingBufferIterator(std::array<char, PG_MSG_BUFFER_SIZE> &data, size_t position = 0) : data_(data), position_(position) {
#ifdef I...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `position`

```
public:
    explicit RingBufferIterator(std::array<char, PG_MSG_BUFFER_SIZE> &data, size_t position = 0) : data_(data), position_(position) {
#ifdef I...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `position_`

```
public:
    explicit RingBufferIterator(std::array<char, PG_MSG_BUFFER_SIZE> &data, size_t position = 0) : data_(data), position_(position) {
#ifdef I...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `position_addr`

```

    inline char *position_addr() const { return &data_[position_]; }

```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `public`

```
export class RingBufferIterator {
public:
    explicit RingBufferIterator(std::array<char, PG_MSG_BUFFER_SIZE> &data, size_t position = 0) : data_(dat...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `push_back`

```
        while (!iter.equal(end_iter)) {
            output.push_back(iter.dereference());
            iter.increment();
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)


## R

### `RingBufferIterator`

```

export class RingBufferIterator {
public:
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `result`

```

    static inline void CopyN(const RingBufferIterator &begin_iter, size_t len, std::string &result) {
        RingBufferIterator iter = begin_iter;
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `result_iter`

```

    static inline void CopyN(const char *src, size_t len, RingBufferIterator &result_iter) {
        for (size_t str_idx = 0, array_idx = result_iter...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `return`

```
        position_ = other.position_;
        return *this;
    }
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `ring_buffer_iterator`

```

export module infinity_core:ring_buffer_iterator;

```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `size`

```
public:
    explicit RingBufferIterator(std::array<char, PG_MSG_BUFFER_SIZE> &data, size_t position = 0) : data_(data), position_(position) {
#ifdef I...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `size_t`

```
public:
    explicit RingBufferIterator(std::array<char, PG_MSG_BUFFER_SIZE> &data, size_t position = 0) : data_(data), position_(position) {
#ifdef I...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `src`

```

    static inline void CopyN(const char *src, size_t len, RingBufferIterator &result_iter) {
        for (size_t str_idx = 0, array_idx = result_iter...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `static`

```

    static inline i64 Distance(const RingBufferIterator &begin_iter, const RingBufferIterator &end_iter) {
        return static_cast<i64>(end_iter.p...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `static_cast`

```
    static inline i64 Distance(const RingBufferIterator &begin_iter, const RingBufferIterator &end_iter) {
        return static_cast<i64>(end_iter.po...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `str_idx`

```
    static inline void CopyN(const char *src, size_t len, RingBufferIterator &result_iter) {
        for (size_t str_idx = 0, array_idx = result_iter....
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `string`

```

    static inline void Copy(const RingBufferIterator &begin_iter, const RingBufferIterator &end_iter, std::string &output) {
        size_t size = Di...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)


## T

### `The`

```
    RingBufferIterator &operator=(const RingBufferIterator &other) {
        //        Assert<NetworkException>(&data_ == &other.data_, "The two itera...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `three`

```

    // Below three member function are used by boost::iterator::iterator_facade
    [[nodiscard]] inline bool equal(RingBufferIterator const &other) ...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `two`

```
    RingBufferIterator &operator=(const RingBufferIterator &other) {
        //        Assert<NetworkException>(&data_ == &other.data_, "The two itera...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `u32`

```
    std::array<char, PG_MSG_BUFFER_SIZE> &data_;
    u32 position_;
};
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `used`

```

    // Below three member function are used by boost::iterator::iterator_facade
    [[nodiscard]] inline bool equal(RingBufferIterator const &other) ...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `void`

```

    inline void increment() { position_ = (position_ + 1) % PG_MSG_BUFFER_SIZE; }

```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `while`

```
        RingBufferIterator iter = begin_iter;
        while (!iter.equal(end_iter)) {
            if (iter.dereference() == finding) {
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ring_buffer_iterator_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
