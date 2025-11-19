# Keywords Index: serialize.h

**Source:** `src/parser/type/serialize.h`
**Total Keywords:** 129

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](serialize_h_docs.md)

### `Add`

```

    // Add bounds checking to prevent heap buffer overflow
    if (size < 0 || size > 1024 * 1024 * 1024) { // Max 1GB string size
```

[↑ Back to docs](serialize_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](serialize_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](serialize_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](serialize_h_docs.md)

### `alignment_of_v`

```
    auto ptr = reinterpret_cast<uintptr_t>(start);
    size_t t_align = std::alignment_of_v<T>;
    ptr = (ptr + t_align - 1) & ~(t_align - 1);
```

[↑ Back to docs](serialize_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](serialize_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](serialize_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](serialize_h_docs.md)

### `auto`

```
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
    auto ptr = reinterpret_cast<uintptr_t>(start);
    size_t t_align = std::alignme...
```

[↑ Back to docs](serialize_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](serialize_h_docs.md)

### `bounds`

```

    // Add bounds checking to prevent heap buffer overflow
    if (size < 0 || size > 1024 * 1024 * 1024) { // Max 1GB string size
```

[↑ Back to docs](serialize_h_docs.md)

### `buf`

```
template <typename T>
inline T ReadBuf(const char *buf) {
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
```

[↑ Back to docs](serialize_h_docs.md)

### `buffer`

```

    // Add bounds checking to prevent heap buffer overflow
    if (size < 0 || size > 1024 * 1024 * 1024) { // Max 1GB string size
```

[↑ Back to docs](serialize_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](serialize_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](serialize_h_docs.md)

### `c_str`

```
    WriteBuf(buf, len);
    memcpy(buf + sizeof(len), value.c_str(), len);
}
```

[↑ Back to docs](serialize_h_docs.md)

### `char`

```
template <typename T>
inline T ReadBuf(const char *buf) {
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
```

[↑ Back to docs](serialize_h_docs.md)

### `checking`

```

    // Add bounds checking to prevent heap buffer overflow
    if (size < 0 || size > 1024 * 1024 * 1024) { // Max 1GB string size
```

[↑ Back to docs](serialize_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](serialize_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](serialize_h_docs.md)

### `concept`

```
template <typename T>
concept POD = std::is_trivial_v<T> && std::is_standard_layout_v<T>;

```

[↑ Back to docs](serialize_h_docs.md)

### `const`

```
template <typename T>
inline int32_t GetSizeInBytes(const T &) {
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
```

[↑ Back to docs](serialize_h_docs.md)

### `const_cast`

```
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
    T *data = reinterpret_cast<T *>(const_cast<char *>(buf));
    buf += sizeof(T) *...
```

[↑ Back to docs](serialize_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](serialize_h_docs.md)

### `corrupted`

```
    if (size < 0 || size > 1024 * 1024 * 1024) { // Max 1GB string size
        // Return empty string for corrupted data
        return std::string()...
```

[↑ Back to docs](serialize_h_docs.md)


## D

### `data`

```
    if (size < 0 || size > 1024 * 1024 * 1024) { // Max 1GB string size
        // Return empty string for corrupted data
        return std::string()...
```

[↑ Back to docs](serialize_h_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](serialize_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](serialize_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](serialize_h_docs.md)

### `empty`

```
    if (size < 0 || size > 1024 * 1024 * 1024) { // Max 1GB string size
        // Return empty string for corrupted data
        return std::string()...
```

[↑ Back to docs](serialize_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](serialize_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](serialize_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](serialize_h_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](serialize_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](serialize_h_docs.md)


## G

### `GetSizeInBytes`

```
template <typename T>
inline int32_t GetSizeInBytes(const T &) {
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
```

[↑ Back to docs](serialize_h_docs.md)

### `GetSizeInBytesAligned`

```
template <typename T>
void GetSizeInBytesAligned(char *&start) {
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
```

[↑ Back to docs](serialize_h_docs.md)

### `GetSizeInBytesVecAligned`

```
template <typename T>
void GetSizeInBytesVecAligned(char *&start, size_t size) {
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
```

[↑ Back to docs](serialize_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](serialize_h_docs.md)


## H

### `heap`

```

    // Add bounds checking to prevent heap buffer overflow
    if (size < 0 || size > 1024 * 1024 * 1024) { // Max 1GB string size
```

[↑ Back to docs](serialize_h_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](serialize_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](serialize_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](serialize_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](serialize_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](serialize_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](serialize_h_docs.md)

### `infinity`

```

namespace infinity {
// using String = std::string;
```

[↑ Back to docs](serialize_h_docs.md)

### `inline`

```
template <typename T>
inline int32_t GetSizeInBytes(const T &) {
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
```

[↑ Back to docs](serialize_h_docs.md)

### `int32_t`

```
template <typename T>
inline int32_t GetSizeInBytes(const T &) {
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
```

[↑ Back to docs](serialize_h_docs.md)

### `is_standard_layout_v`

```
template <typename T>
concept POD = std::is_trivial_v<T> && std::is_standard_layout_v<T>;

```

[↑ Back to docs](serialize_h_docs.md)

### `is_trivial_v`

```
template <typename T>
concept POD = std::is_trivial_v<T> && std::is_standard_layout_v<T>;

```

[↑ Back to docs](serialize_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](serialize_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](serialize_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](serialize_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](serialize_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](serialize_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](serialize_h_docs.md)

### `len`

```
inline void WriteBuf<std::string>(char *const buf, const std::string &value) {
    int32_t len = value.length();
    WriteBuf(buf, len);
```

[↑ Back to docs](serialize_h_docs.md)

### `length`

```
inline void WriteBuf<std::string>(char *const buf, const std::string &value) {
    int32_t len = value.length();
    WriteBuf(buf, len);
```

[↑ Back to docs](serialize_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](serialize_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](serialize_h_docs.md)


## M

### `Max`

```
    // Add bounds checking to prevent heap buffer overflow
    if (size < 0 || size > 1024 * 1024 * 1024) { // Max 1GB string size
        // Return e...
```

[↑ Back to docs](serialize_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](serialize_h_docs.md)

### `memcpy`

```
    T value;
    std::memcpy(&value, buf, sizeof(T));
    return value;
```

[↑ Back to docs](serialize_h_docs.md)

### `must`

```
inline int32_t GetSizeInBytes(const T &) {
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
    return sizeof(T);
```

[↑ Back to docs](serialize_h_docs.md)


## N

### `namespace`

```

namespace infinity {
// using String = std::string;
```

[↑ Back to docs](serialize_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](serialize_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](serialize_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](serialize_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](serialize_h_docs.md)

### `overflow`

```

    // Add bounds checking to prevent heap buffer overflow
    if (size < 0 || size > 1024 * 1024 * 1024) { // Max 1GB string size
```

[↑ Back to docs](serialize_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](serialize_h_docs.md)

### `POD`

```
template <typename T>
concept POD = std::is_trivial_v<T> && std::is_standard_layout_v<T>;

```

[↑ Back to docs](serialize_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](serialize_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](serialize_h_docs.md)

### `prevent`

```

    // Add bounds checking to prevent heap buffer overflow
    if (size < 0 || size > 1024 * 1024 * 1024) { // Max 1GB string size
```

[↑ Back to docs](serialize_h_docs.md)

### `ptr`

```
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
    auto ptr = reinterpret_cast<uintptr_t>(start);
    size_t t_align = std::alignme...
```

[↑ Back to docs](serialize_h_docs.md)


## R

### `ReadBuf`

```
template <typename T>
inline T ReadBuf(const char *buf) {
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
```

[↑ Back to docs](serialize_h_docs.md)

### `ReadBufAdv`

```
template <typename T>
inline T ReadBufAdv(const char *&buf) {
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
```

[↑ Back to docs](serialize_h_docs.md)

### `ReadBufAdvAligned`

```
template <typename T>
T ReadBufAdvAligned(const char *&buf) {
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
```

[↑ Back to docs](serialize_h_docs.md)

### `ReadBufVecAdv`

```
template <typename T>
const T *ReadBufVecAdv(const char *&buf, size_t size) {
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
```

[↑ Back to docs](serialize_h_docs.md)

### `ReadBufVecAdvAligned`

```
template <typename T>
const T *ReadBufVecAdvAligned(const char *&buf, size_t size) {
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
```

[↑ Back to docs](serialize_h_docs.md)

### `Return`

```
    if (size < 0 || size > 1024 * 1024 * 1024) { // Max 1GB string size
        // Return empty string for corrupted data
        return std::string()...
```

[↑ Back to docs](serialize_h_docs.md)

### `reinterpret_cast`

```
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
    T *data = reinterpret_cast<T *>(const_cast<char *>(buf));
    buf += sizeof(T) *...
```

[↑ Back to docs](serialize_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](serialize_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](serialize_h_docs.md)

### `return`

```
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
    return sizeof(T);
}
```

[↑ Back to docs](serialize_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](serialize_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](serialize_h_docs.md)

### `String`

```
namespace infinity {
// using String = std::string;

```

[↑ Back to docs](serialize_h_docs.md)

### `size`

```
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
    return sizeof(T);
}
```

[↑ Back to docs](serialize_h_docs.md)

### `size_t`

```
template <typename T>
const T *ReadBufVecAdv(const char *&buf, size_t size) {
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
```

[↑ Back to docs](serialize_h_docs.md)

### `sizeof`

```
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
    return sizeof(T);
}
```

[↑ Back to docs](serialize_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](serialize_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](serialize_h_docs.md)

### `start`

```
template <typename T>
void GetSizeInBytesAligned(char *&start) {
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
```

[↑ Back to docs](serialize_h_docs.md)

### `static_assert`

```
inline int32_t GetSizeInBytes(const T &) {
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
    return sizeof(T);
```

[↑ Back to docs](serialize_h_docs.md)

### `static_cast`

```
    T value;
    std::memcpy(static_cast<void *>(&value), buf, sizeof(T));
    buf += sizeof(T);
```

[↑ Back to docs](serialize_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](serialize_h_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](serialize_h_docs.md)

### `string`

```
namespace infinity {
// using String = std::string;

```

[↑ Back to docs](serialize_h_docs.md)


## T

### `T`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](serialize_h_docs.md)

### `t_align`

```
    auto ptr = reinterpret_cast<uintptr_t>(start);
    size_t t_align = std::alignment_of_v<T>;
    ptr = (ptr + t_align - 1) & ~(t_align - 1);
```

[↑ Back to docs](serialize_h_docs.md)

### `template`

```

template <typename T>
concept POD = std::is_trivial_v<T> && std::is_standard_layout_v<T>;
```

[↑ Back to docs](serialize_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](serialize_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](serialize_h_docs.md)

### `tuple`

```
template <>
inline std::tuple<> ReadBuf<std::tuple<>>(const char *buf) {
    return {};
```

[↑ Back to docs](serialize_h_docs.md)

### `typename`

```

template <typename T>
concept POD = std::is_trivial_v<T> && std::is_standard_layout_v<T>;
```

[↑ Back to docs](serialize_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](serialize_h_docs.md)

### `uintptr_t`

```
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
    auto ptr = reinterpret_cast<uintptr_t>(start);
    size_t t_align = std::alignme...
```

[↑ Back to docs](serialize_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](serialize_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](serialize_h_docs.md)

### `using`

```
namespace infinity {
// using String = std::string;

```

[↑ Back to docs](serialize_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](serialize_h_docs.md)

### `value`

```
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
    T value;
    std::memcpy(&value, buf, sizeof(T));
```

[↑ Back to docs](serialize_h_docs.md)

### `void`

```
    T value;
    std::memcpy(static_cast<void *>(&value), buf, sizeof(T));
    buf += sizeof(T);
```

[↑ Back to docs](serialize_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](serialize_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](serialize_h_docs.md)

### `WriteBuf`

```
template <typename T>
inline void WriteBuf(char *const buf, const T &value) {
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
```

[↑ Back to docs](serialize_h_docs.md)

### `WriteBufAdv`

```
template <typename T>
inline void WriteBufAdv(char *&buf, const T &value) {
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
```

[↑ Back to docs](serialize_h_docs.md)

### `WriteBufAdvAligned`

```
template <typename T>
void WriteBufAdvAligned(char *&buf, const T &value) {
    static_assert(std::is_standard_layout_v<T>, "T must be POD");
```

[↑ Back to docs](serialize_h_docs.md)

### `WriteBufVecAdv`

```
template <typename T>
inline void WriteBufVecAdv(char *&buf, const T *data, size_t size) {
    static_assert(std::is_standard_layout_v<T>, "T must be ...
```

[↑ Back to docs](serialize_h_docs.md)

### `WriteBufVecAdvAligned`

```
template <typename T>
void WriteBufVecAdvAligned(char *&buf, const T *data, size_t size) {
    static_assert(std::is_standard_layout_v<T>, "T must be ...
```

[↑ Back to docs](serialize_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](serialize_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](serialize_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](serialize_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](serialize_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](serialize_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
