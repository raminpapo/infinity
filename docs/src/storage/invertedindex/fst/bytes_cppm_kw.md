# Keywords Index: bytes.cppm

**Source:** `src/storage/invertedindex/fst/bytes.cppm`
**Total Keywords:** 168

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bytes_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bytes_cppm_docs.md)

### `access`

```
/// Read a u32 in little endian format from the beginning of the given slice.
/// Refers to https://www.kernel.org/doc/html/latest/core-api/unaligned-...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `according`

```

/// Compare two byte slice according to the lexicographically order
int CompareBytes(u8 *bs1_data, size_t bs1_len, u8 *bs2_data, size_t bs2_len) {
```

[↑ Back to docs](bytes_cppm_docs.md)

### `after`

```
/// UnpackUint is the dual of PackUint. It unpacks the integer at the current
/// position in `ptr` after reading `nbytes` bytes.
///
```

[↑ Back to docs](bytes_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bytes_cppm_docs.md)

### `always`

```

/// PackUintIn is like PackUint, but always uses the number of bytes given
/// to pack the number given.
```

[↑ Back to docs](bytes_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bytes_cppm_docs.md)

### `api`

```
/// Read a u32 in little endian format from the beginning of the given slice.
/// Refers to https://www.kernel.org/doc/html/latest/core-api/unaligned-...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bytes_cppm_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](bytes_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `beginning`

```

/// Read a u32 in little endian format from the beginning of the given slice.
/// Refers to https://www.kernel.org/doc/html/latest/core-api/unaligned...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `bit`

```
u8 PackSize(u64 n) {
    // __builtin_clzl is a bit slower than cascaded if:
    // return n==0 ? 1 : 8 - (__builtin_clzl(n) >> 3);
```

[↑ Back to docs](bytes_cppm_docs.md)

### `bs1_data`

```
/// Compare two byte slice according to the lexicographically order
int CompareBytes(u8 *bs1_data, size_t bs1_len, u8 *bs2_data, size_t bs2_len) {
   ...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `bs1_len`

```
/// Compare two byte slice according to the lexicographically order
int CompareBytes(u8 *bs1_data, size_t bs1_len, u8 *bs2_data, size_t bs2_len) {
   ...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `bs2_data`

```
/// Compare two byte slice according to the lexicographically order
int CompareBytes(u8 *bs1_data, size_t bs1_len, u8 *bs2_data, size_t bs2_len) {
   ...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `bs2_len`

```
/// Compare two byte slice according to the lexicographically order
int CompareBytes(u8 *bs1_data, size_t bs1_len, u8 *bs2_data, size_t bs2_len) {
   ...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `byte`

```

export module infinity_core:fst.bytes;

```

[↑ Back to docs](bytes_cppm_docs.md)

### `bytes`

```

export module infinity_core:fst.bytes;

```

[↑ Back to docs](bytes_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `Compare`

```

/// Compare two byte slice according to the lexicographically order
int CompareBytes(u8 *bs1_data, size_t bs1_len, u8 *bs2_data, size_t bs2_len) {
```

[↑ Back to docs](bytes_cppm_docs.md)

### `CompareBytes`

```
/// Compare two byte slice according to the lexicographically order
int CompareBytes(u8 *bs1_data, size_t bs1_len, u8 *bs2_data, size_t bs2_len) {
   ...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bytes_cppm_docs.md)

### `can`

```

/// PackSize returns the smallest number of bytes that can encode `n`.
u8 PackSize(u64 n) {
```

[↑ Back to docs](bytes_cppm_docs.md)

### `cascaded`

```
u8 PackSize(u64 n) {
    // __builtin_clzl is a bit slower than cascaded if:
    // return n==0 ? 1 : 8 - (__builtin_clzl(n) >> 3);
```

[↑ Back to docs](bytes_cppm_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](bytes_cppm_docs.md)

### `common_len`

```
int CompareBytes(u8 *bs1_data, size_t bs1_len, u8 *bs2_data, size_t bs2_len) {
    size_t common_len = std::min(bs1_len, bs2_len);
    int ret = std::...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `const`

```
/// Refers to https://www.kernel.org/doc/html/latest/core-api/unaligned-memory-access.html
u32 ReadU32LE(const u8 *ptr) {
#ifdef HAVE_EFFICIENT_UNALIG...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bytes_cppm_docs.md)

### `core`

```

export module infinity_core:fst.bytes;

```

[↑ Back to docs](bytes_cppm_docs.md)

### `current`

```

/// UnpackUint is the dual of PackUint. It unpacks the integer at the current
/// position in `ptr` after reading `nbytes` bytes.
```

[↑ Back to docs](bytes_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `doc`

```
/// Read a u32 in little endian format from the beginning of the given slice.
/// Refers to https://www.kernel.org/doc/html/latest/core-api/unaligned-...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `dual`

```

/// UnpackUint is the dual of PackUint. It unpacks the integer at the current
/// position in `ptr` after reading `nbytes` bytes.
```

[↑ Back to docs](bytes_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `else`

```
    u32 result = *(u32 *)ptr;
#else
    u32 result = ((u32)ptr[0]) | ((u32)ptr[1] << 8) | ((u32)ptr[2] << 16) | ((u32)ptr[3] << 24);
```

[↑ Back to docs](bytes_cppm_docs.md)

### `encode`

```

/// PackSize returns the smallest number of bytes that can encode `n`.
u8 PackSize(u64 n) {
```

[↑ Back to docs](bytes_cppm_docs.md)

### `endian`

```

/// Read a u32 in little endian format from the beginning of the given slice.
/// Refers to https://www.kernel.org/doc/html/latest/core-api/unaligned...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `endif`

```
    u32 result = ((u32)ptr[0]) | ((u32)ptr[1] << 8) | ((u32)ptr[2] << 16) | ((u32)ptr[3] << 24);
#endif
#ifdef __BIG_ENDIAN__
```

[↑ Back to docs](bytes_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `export`

```

export module infinity_core:fst.bytes;

```

[↑ Back to docs](bytes_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bytes_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `format`

```

/// Read a u32 in little endian format from the beginning of the given slice.
/// Refers to https://www.kernel.org/doc/html/latest/core-api/unaligned...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `from`

```

/// Read a u32 in little endian format from the beginning of the given slice.
/// Refers to https://www.kernel.org/doc/html/latest/core-api/unaligned...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `fst`

```

export module infinity_core:fst.bytes;

```

[↑ Back to docs](bytes_cppm_docs.md)


## G

### `given`

```

/// Read a u32 in little endian format from the beginning of the given slice.
/// Refers to https://www.kernel.org/doc/html/latest/core-api/unaligned...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bytes_cppm_docs.md)


## H

### `HAVE_EFFICIENT_UNALIGNED_ACCESS`

```
u32 ReadU32LE(const u8 *ptr) {
#ifdef HAVE_EFFICIENT_UNALIGNED_ACCESS
    u32 result = *(u32 *)ptr;
```

[↑ Back to docs](bytes_cppm_docs.md)

### `html`

```
/// Read a u32 in little endian format from the beginning of the given slice.
/// Refers to https://www.kernel.org/doc/html/latest/core-api/unaligned-...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bytes_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bytes_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bytes_cppm_docs.md)

### `IoWriteU32LE`

```
/// Like WriteU32LE, but to an ostream implementation.
void IoWriteU32LE(u32 n, Writer &wtr) {
#ifdef __BIG_ENDIAN__
```

[↑ Back to docs](bytes_cppm_docs.md)

### `IoWriteU64LE`

```
/// Like WriteU64LE, but to an ostream implementation.
void IoWriteU64LE(u64 n, Writer &wtr) {
#ifdef __BIG_ENDIAN__
```

[↑ Back to docs](bytes_cppm_docs.md)

### `ifdef`

```
u32 ReadU32LE(const u8 *ptr) {
#ifdef HAVE_EFFICIENT_UNALIGNED_ACCESS
    u32 result = *(u32 *)ptr;
```

[↑ Back to docs](bytes_cppm_docs.md)

### `implementation`

```

/// Like WriteU32LE, but to an ostream implementation.
void IoWriteU32LE(u32 n, Writer &wtr) {
```

[↑ Back to docs](bytes_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `import`

```

import :fst.writer;

```

[↑ Back to docs](bytes_cppm_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](bytes_cppm_docs.md)

### `infinity`

```

export module infinity_core:fst.bytes;

```

[↑ Back to docs](bytes_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:fst.bytes;

```

[↑ Back to docs](bytes_cppm_docs.md)

### `int`

```

/// PackUintIn is like PackUint, but always uses the number of bytes given
/// to pack the number given.
```

[↑ Back to docs](bytes_cppm_docs.md)

### `integer`

```
/// `nbytes` must be >= pack_size(n) and <= 8, where `pack_size(n)` is the
/// smallest number of bytes that can store the integer given.
void PackUin...
```

[↑ Back to docs](bytes_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `kernel`

```
/// Read a u32 in little endian format from the beginning of the given slice.
/// Refers to https://www.kernel.org/doc/html/latest/core-api/unaligned-...
```

[↑ Back to docs](bytes_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bytes_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bytes_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bytes_cppm_docs.md)

### `Like`

```

/// Like WriteU32LE, but to an ostream implementation.
void IoWriteU32LE(u32 n, Writer &wtr) {
```

[↑ Back to docs](bytes_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `latest`

```
/// Read a u32 in little endian format from the beginning of the given slice.
/// Refers to https://www.kernel.org/doc/html/latest/core-api/unaligned-...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bytes_cppm_docs.md)

### `lexicographically`

```

/// Compare two byte slice according to the lexicographically order
int CompareBytes(u8 *bs1_data, size_t bs1_len, u8 *bs2_data, size_t bs2_len) {
```

[↑ Back to docs](bytes_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bytes_cppm_docs.md)

### `like`

```

/// PackUintIn is like PackUint, but always uses the number of bytes given
/// to pack the number given.
```

[↑ Back to docs](bytes_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bytes_cppm_docs.md)

### `little`

```

/// Read a u32 in little endian format from the beginning of the given slice.
/// Refers to https://www.kernel.org/doc/html/latest/core-api/unaligned...
```

[↑ Back to docs](bytes_cppm_docs.md)


## M

### `masks`

```
#ifdef HAVE_EFFICIENT_UNALIGNED_ACCESS
    static const u64 masks[] = {
        0x0000000000000000,
```

[↑ Back to docs](bytes_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `memcmp`

```
    size_t common_len = std::min(bs1_len, bs2_len);
    int ret = std::memcmp(bs1_data, bs2_data, common_len);
    if (ret != 0) {
```

[↑ Back to docs](bytes_cppm_docs.md)

### `memory`

```
/// Read a u32 in little endian format from the beginning of the given slice.
/// Refers to https://www.kernel.org/doc/html/latest/core-api/unaligned-...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `min`

```
int CompareBytes(u8 *bs1_data, size_t bs1_len, u8 *bs2_data, size_t bs2_len) {
    size_t common_len = std::min(bs1_len, bs2_len);
    int ret = std::...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](bytes_cppm_docs.md)

### `must`

```
///
/// `nbytes` must be >= pack_size(n) and <= 8, where `pack_size(n)` is the
/// smallest number of bytes that can store the integer given.
```

[↑ Back to docs](bytes_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bytes_cppm_docs.md)

### `nbytes`

```
///
/// `nbytes` must be >= pack_size(n) and <= 8, where `pack_size(n)` is the
/// smallest number of bytes that can store the integer given.
```

[↑ Back to docs](bytes_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `number`

```

/// PackSize returns the smallest number of bytes that can encode `n`.
u8 PackSize(u64 n) {
```

[↑ Back to docs](bytes_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bytes_cppm_docs.md)

### `order`

```

/// Compare two byte slice according to the lexicographically order
int CompareBytes(u8 *bs1_data, size_t bs1_len, u8 *bs2_data, size_t bs2_len) {
```

[↑ Back to docs](bytes_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bytes_cppm_docs.md)

### `ostream`

```

/// Like WriteU32LE, but to an ostream implementation.
void IoWriteU32LE(u32 n, Writer &wtr) {
```

[↑ Back to docs](bytes_cppm_docs.md)


## P

### `PackSize`

```

/// PackSize returns the smallest number of bytes that can encode `n`.
u8 PackSize(u64 n) {
```

[↑ Back to docs](bytes_cppm_docs.md)

### `PackUint`

```

/// PackUintIn is like PackUint, but always uses the number of bytes given
/// to pack the number given.
```

[↑ Back to docs](bytes_cppm_docs.md)

### `PackUintIn`

```

/// PackUintIn is like PackUint, but always uses the number of bytes given
/// to pack the number given.
```

[↑ Back to docs](bytes_cppm_docs.md)

### `pack`

```
/// PackUintIn is like PackUint, but always uses the number of bytes given
/// to pack the number given.
///
```

[↑ Back to docs](bytes_cppm_docs.md)

### `pack_size`

```
///
/// `nbytes` must be >= pack_size(n) and <= 8, where `pack_size(n)` is the
/// smallest number of bytes that can store the integer given.
```

[↑ Back to docs](bytes_cppm_docs.md)

### `packs`

```

/// PackUint packs the given integer in the smallest number of bytes possible,
/// and writes it to the given writer. The number of bytes written is ...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `position`

```
/// UnpackUint is the dual of PackUint. It unpacks the integer at the current
/// position in `ptr` after reading `nbytes` bytes.
///
```

[↑ Back to docs](bytes_cppm_docs.md)

### `possible`

```

/// PackUint packs the given integer in the smallest number of bytes possible,
/// and writes it to the given writer. The number of bytes written is ...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `ptr`

```
/// Refers to https://www.kernel.org/doc/html/latest/core-api/unaligned-memory-access.html
u32 ReadU32LE(const u8 *ptr) {
#ifdef HAVE_EFFICIENT_UNALIG...
```

[↑ Back to docs](bytes_cppm_docs.md)


## R

### `Read`

```

/// Read a u32 in little endian format from the beginning of the given slice.
/// Refers to https://www.kernel.org/doc/html/latest/core-api/unaligned...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `ReadU32LE`

```
/// Refers to https://www.kernel.org/doc/html/latest/core-api/unaligned-memory-access.html
u32 ReadU32LE(const u8 *ptr) {
#ifdef HAVE_EFFICIENT_UNALIG...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `ReadU64LE`

```
/// Read a u64 in little endian format from the beginning of the given slice.
export u64 ReadU64LE(const u8 *ptr) {
#ifdef HAVE_EFFICIENT_UNALIGNED_AC...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `Refers`

```
/// Read a u32 in little endian format from the beginning of the given slice.
/// Refers to https://www.kernel.org/doc/html/latest/core-api/unaligned-...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `reading`

```
/// UnpackUint is the dual of PackUint. It unpacks the integer at the current
/// position in `ptr` after reading `nbytes` bytes.
///
```

[↑ Back to docs](bytes_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bytes_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bytes_cppm_docs.md)

### `result`

```
#ifdef HAVE_EFFICIENT_UNALIGNED_ACCESS
    u32 result = *(u32 *)ptr;
#else
```

[↑ Back to docs](bytes_cppm_docs.md)

### `ret`

```
#ifdef __BIG_ENDIAN__
    return __builtin_bswap32(result);
#else
```

[↑ Back to docs](bytes_cppm_docs.md)

### `return`

```
#ifdef __BIG_ENDIAN__
    return __builtin_bswap32(result);
#else
```

[↑ Back to docs](bytes_cppm_docs.md)

### `returned`

```
/// PackUint packs the given integer in the smallest number of bytes possible,
/// and writes it to the given writer. The number of bytes written is r...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `returns`

```

/// PackSize returns the smallest number of bytes that can encode `n`.
u8 PackSize(u64 n) {
```

[↑ Back to docs](bytes_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bytes_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `size_t`

```
/// Compare two byte slice according to the lexicographically order
int CompareBytes(u8 *bs1_data, size_t bs1_len, u8 *bs2_data, size_t bs2_len) {
   ...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `slice`

```

/// Read a u32 in little endian format from the beginning of the given slice.
/// Refers to https://www.kernel.org/doc/html/latest/core-api/unaligned...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `slower`

```
u8 PackSize(u64 n) {
    // __builtin_clzl is a bit slower than cascaded if:
    // return n==0 ? 1 : 8 - (__builtin_clzl(n) >> 3);
```

[↑ Back to docs](bytes_cppm_docs.md)

### `smallest`

```

/// PackSize returns the smallest number of bytes that can encode `n`.
u8 PackSize(u64 n) {
```

[↑ Back to docs](bytes_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bytes_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `static`

```
#ifdef HAVE_EFFICIENT_UNALIGNED_ACCESS
    static const u64 masks[] = {
        0x0000000000000000,
```

[↑ Back to docs](bytes_cppm_docs.md)

### `std`

```
int CompareBytes(u8 *bs1_data, size_t bs1_len, u8 *bs2_data, size_t bs2_len) {
    size_t common_len = std::min(bs1_len, bs2_len);
    int ret = std::...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `store`

```
/// `nbytes` must be >= pack_size(n) and <= 8, where `pack_size(n)` is the
/// smallest number of bytes that can store the integer given.
void PackUin...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `success`

```
/// and writes it to the given writer. The number of bytes written is returned
/// on success.
u8 PackUint(Writer &wtr, u64 n) {
```

[↑ Back to docs](bytes_cppm_docs.md)


## T

### `The`

```
/// PackUint packs the given integer in the smallest number of bytes possible,
/// and writes it to the given writer. The number of bytes written is r...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `than`

```
u8 PackSize(u64 n) {
    // __builtin_clzl is a bit slower than cascaded if:
    // return n==0 ? 1 : 8 - (__builtin_clzl(n) >> 3);
```

[↑ Back to docs](bytes_cppm_docs.md)

### `that`

```

/// PackSize returns the smallest number of bytes that can encode `n`.
u8 PackSize(u64 n) {
```

[↑ Back to docs](bytes_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bytes_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](bytes_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `two`

```

/// Compare two byte slice according to the lexicographically order
int CompareBytes(u8 *bs1_data, size_t bs1_len, u8 *bs2_data, size_t bs2_len) {
```

[↑ Back to docs](bytes_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bytes_cppm_docs.md)

### `UnpackUint`

```

/// UnpackUint is the dual of PackUint. It unpacks the integer at the current
/// position in `ptr` after reading `nbytes` bytes.
```

[↑ Back to docs](bytes_cppm_docs.md)

### `u32`

```

/// Read a u32 in little endian format from the beginning of the given slice.
/// Refers to https://www.kernel.org/doc/html/latest/core-api/unaligned...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `u64`

```

/// Read a u64 in little endian format from the beginning of the given slice.
export u64 ReadU64LE(const u8 *ptr) {
```

[↑ Back to docs](bytes_cppm_docs.md)

### `u8`

```
/// Refers to https://www.kernel.org/doc/html/latest/core-api/unaligned-memory-access.html
u32 ReadU32LE(const u8 *ptr) {
#ifdef HAVE_EFFICIENT_UNALIG...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `unaligned`

```
/// Read a u32 in little endian format from the beginning of the given slice.
/// Refers to https://www.kernel.org/doc/html/latest/core-api/unaligned-...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bytes_cppm_docs.md)

### `unpacks`

```

/// UnpackUint is the dual of PackUint. It unpacks the integer at the current
/// position in `ptr` after reading `nbytes` bytes.
```

[↑ Back to docs](bytes_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `uses`

```

/// PackUintIn is like PackUint, but always uses the number of bytes given
/// to pack the number given.
```

[↑ Back to docs](bytes_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bytes_cppm_docs.md)

### `void`

```
/// Write a u32 in little endian format to the beginning of the given ptr.
void WriteU32LE(u32 n, u8 *ptr) {
#ifdef __BIG_ENDIAN__
```

[↑ Back to docs](bytes_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `Write`

```

/// Write a u32 in little endian format to the beginning of the given ptr.
void WriteU32LE(u32 n, u8 *ptr) {
```

[↑ Back to docs](bytes_cppm_docs.md)

### `WriteU32LE`

```
/// Write a u32 in little endian format to the beginning of the given ptr.
void WriteU32LE(u32 n, u8 *ptr) {
#ifdef __BIG_ENDIAN__
```

[↑ Back to docs](bytes_cppm_docs.md)

### `WriteU64LE`

```
/// Write a u64 in little endian format to the beginning of the given ptr.
void WriteU64LE(u64 n, u8 *ptr) {
#ifdef __BIG_ENDIAN__
```

[↑ Back to docs](bytes_cppm_docs.md)

### `Writer`

```
/// Like WriteU32LE, but to an ostream implementation.
void IoWriteU32LE(u32 n, Writer &wtr) {
#ifdef __BIG_ENDIAN__
```

[↑ Back to docs](bytes_cppm_docs.md)

### `where`

```
///
/// `nbytes` must be >= pack_size(n) and <= 8, where `pack_size(n)` is the
/// smallest number of bytes that can store the integer given.
```

[↑ Back to docs](bytes_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `writer`

```

import :fst.writer;

```

[↑ Back to docs](bytes_cppm_docs.md)

### `writes`

```
/// PackUint packs the given integer in the smallest number of bytes possible,
/// and writes it to the given writer. The number of bytes written is r...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bytes_cppm_docs.md)

### `written`

```
/// PackUint packs the given integer in the smallest number of bytes possible,
/// and writes it to the given writer. The number of bytes written is r...
```

[↑ Back to docs](bytes_cppm_docs.md)

### `wtr`

```
/// Like WriteU32LE, but to an ostream implementation.
void IoWriteU32LE(u32 n, Writer &wtr) {
#ifdef __BIG_ENDIAN__
```

[↑ Back to docs](bytes_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bytes_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bytes_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bytes_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
