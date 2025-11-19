# Keywords Index: string_utils.h

**Source:** `src/common/analyzer/string_utils.h`
**Total Keywords:** 162

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](string_utils_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](string_utils_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](string_utils_h_docs.md)

### `a_minus1`

```
    const char *sse2_end = begin + (len & ~(SSE2_BYTES - 1));
    const auto a_minus1 = _mm_set1_epi8('A' - 1);
    const auto z_plus1 = _mm_set1_epi8...
```

[↑ Back to docs](string_utils_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](string_utils_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](string_utils_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](string_utils_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](string_utils_h_docs.md)

### `auto`

```
    const char *sse2_end = begin + (len & ~(SSE2_BYTES - 1));
    const auto a_minus1 = _mm_set1_epi8('A' - 1);
    const auto z_plus1 = _mm_set1_epi8...
```

[↑ Back to docs](string_utils_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](string_utils_h_docs.md)

### `BitScanReverse`

```
template <typename T>
inline uint32_t BitScanReverse(T x) {
    return (std::max<size_t>(sizeof(T), sizeof(unsigned int))) * 8 - 1 - GetLeadingZeroBit...
```

[↑ Back to docs](string_utils_h_docs.md)

### `begin`

```
    memcpy(out, data, len);
    char *begin = out;
    char *end = out + len;
```

[↑ Back to docs](string_utils_h_docs.md)

### `bits`

```

    const uint32_t bits = 8;
    const auto first_zero = BitScanReverse(static_cast<uint8_t>(~first_octet));
```

[↑ Back to docs](string_utils_h_docs.md)

### `bool`

```

inline bool IsUTF8Sep(const uint8_t c) { return c < 128 && !std::isalnum(c); }

```

[↑ Back to docs](string_utils_h_docs.md)

### `byte`

```
    for (; p > sse2_end; p += SSE2_BYTES) {
        auto bytes = _mm_loadu_si128((const __m128i *)p);
        _mm_maskmoveu_si128(_mm_xor_si128(bytes,...
```

[↑ Back to docs](string_utils_h_docs.md)

### `byte_index`

```
    std::size_t i = 0;
    std::size_t byte_index = 0;
    std::size_t start_byte = 0;
```

[↑ Back to docs](string_utils_h_docs.md)

### `bytes`

```
    for (; p > sse2_end; p += SSE2_BYTES) {
        auto bytes = _mm_loadu_si128((const __m128i *)p);
        _mm_maskmoveu_si128(_mm_xor_si128(bytes,...
```

[↑ Back to docs](string_utils_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](string_utils_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](string_utils_h_docs.md)

### `Cordes`

```
#ifdef __SSE2__
    while (len >= 16) { /* By Peter Cordes */
        __m128i input = _mm_loadu_si128((__m128i *)data);
```

[↑ Back to docs](string_utils_h_docs.md)

### `char`

```

inline void ToLower(char *data, size_t len) {
#ifdef __SSE2__
```

[↑ Back to docs](string_utils_h_docs.md)

### `char_len`

```
    while (byte_index < str_len && i < (start + len)) {
        std::size_t char_len = UTF8_BYTE_LENGTH_TABLE[static_cast<uint8_t>(str[byte_index])];
...
```

[↑ Back to docs](string_utils_h_docs.md)

### `char_size`

```
    uint32_t len = 0;
    for (uint32_t i = 0, char_size = 0; i < str.size(); i += char_size) {
        char_size = UTF8_BYTE_LENGTH_TABLE[static_cast...
```

[↑ Back to docs](string_utils_h_docs.md)

### `code`

```

/// return UTF-8 code point sequence length
inline uint32_t UTF8SeqLength(const uint8_t first_octet) {
```

[↑ Back to docs](string_utils_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](string_utils_h_docs.md)

### `const`

```

[[nodiscard]] constexpr uint8_t ToUpper(uint8_t ch) noexcept { return ch >= 'a' && ch <= 'z' ? ch - 32 : ch; }

```

[↑ Back to docs](string_utils_h_docs.md)

### `constexpr`

```

[[nodiscard]] constexpr uint8_t ToUpper(uint8_t ch) noexcept { return ch >= 'a' && ch <= 'z' ? ch - 32 : ch; }

```

[↑ Back to docs](string_utils_h_docs.md)

### `continuation`

```
    1,
    // continuation byte: 0b1000'0000 ~ 0b1011'1111
    1,
```

[↑ Back to docs](string_utils_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](string_utils_h_docs.md)

### `cstddef`

```

#include <cstddef>
#include <cstdint>
```

[↑ Back to docs](string_utils_h_docs.md)

### `cstdint`

```
#include <cstddef>
#include <cstdint>
#include <cstring>
```

[↑ Back to docs](string_utils_h_docs.md)

### `cstring`

```
#include <cstdint>
#include <cstring>
#include <string>
```

[↑ Back to docs](string_utils_h_docs.md)


## D

### `data`

```

inline void ToLower(char *data, size_t len) {
#ifdef __SSE2__
```

[↑ Back to docs](string_utils_h_docs.md)

### `defined`

```

#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <immintrin.h>
```

[↑ Back to docs](string_utils_h_docs.md)

### `delta`

```
    const auto z_plus1 = _mm_set1_epi8('Z' + 1);
    const auto delta = _mm_set1_epi8('a' - 'A');
    for (; p > sse2_end; p += SSE2_BYTES) {
```

[↑ Back to docs](string_utils_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](string_utils_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](string_utils_h_docs.md)

### `elif`

```
#include <immintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
#include <simde/x86/sse4.1.h>
```

[↑ Back to docs](string_utils_h_docs.md)

### `else`

```
        return __builtin_clz(x);
    } else if constexpr (sizeof(T) <= sizeof(unsigned long int)) {
        return __builtin_clzl(x);
```

[↑ Back to docs](string_utils_h_docs.md)

### `end`

```
#include <simde/x86/sse4.1.h>
#endif

```

[↑ Back to docs](string_utils_h_docs.md)

### `end_byte`

```
    std::size_t start_byte = 0;
    std::size_t end_byte = 0;

```

[↑ Back to docs](string_utils_h_docs.md)

### `endif`

```
#include <simde/x86/sse4.1.h>
#endif

```

[↑ Back to docs](string_utils_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](string_utils_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](string_utils_h_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](string_utils_h_docs.md)

### `first_octet`

```
/// return UTF-8 code point sequence length
inline uint32_t UTF8SeqLength(const uint8_t first_octet) {
    if (first_octet < 0x80 || first_octet >= 0x...
```

[↑ Back to docs](string_utils_h_docs.md)

### `first_zero`

```
    const uint32_t bits = 8;
    const auto first_zero = BitScanReverse(static_cast<uint8_t>(~first_octet));

```

[↑ Back to docs](string_utils_h_docs.md)

### `flip`

```
        __m128i nomodify = _mm_cmpgt_epi8(rangeshift, _mm_set1_epi8(25 - 128));
        __m128i flip = _mm_andnot_si128(nomodify, _mm_set1_epi8(0x20))...
```

[↑ Back to docs](string_utils_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](string_utils_h_docs.md)


## G

### `GetLeadingZeroBits`

```
template <typename T>
inline uint32_t GetLeadingZeroBits(T x) {
    if constexpr (sizeof(T) <= sizeof(unsigned int)) {
```

[↑ Back to docs](string_utils_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](string_utils_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](string_utils_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](string_utils_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](string_utils_h_docs.md)

### `IsUTF8Sep`

```

inline bool IsUTF8Sep(const uint8_t c) { return c < 128 && !std::isalnum(c); }

```

[↑ Back to docs](string_utils_h_docs.md)

### `ifdef`

```
inline void ToLower(char *data, size_t len) {
#ifdef __SSE2__
    while (len >= 16) { /* By Peter Cordes */
```

[↑ Back to docs](string_utils_h_docs.md)

### `immintrin`

```
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <immintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
```

[↑ Back to docs](string_utils_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](string_utils_h_docs.md)

### `include`

```
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <immintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
```

[↑ Back to docs](string_utils_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](string_utils_h_docs.md)

### `inline`

```

inline void ToLower(char *data, size_t len) {
#ifdef __SSE2__
```

[↑ Back to docs](string_utils_h_docs.md)

### `input`

```
    while (len >= 16) { /* By Peter Cordes */
        __m128i input = _mm_loadu_si128((__m128i *)data);
        __m128i rangeshift = _mm_sub_epi8(inpu...
```

[↑ Back to docs](string_utils_h_docs.md)

### `int`

```
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <immintrin.h>
#elif defined(__GNUC__) && defined(__aarch64__)
```

[↑ Back to docs](string_utils_h_docs.md)

### `invalid`

```
    // start byte of 4-byte utf8 char: 0b1111'0000 ~ 0b1111'0111
    // invalid utf8 byte: 0b1111'1000~ 0b1111'1111
    4,
```

[↑ Back to docs](string_utils_h_docs.md)

### `isalnum`

```

inline bool IsUTF8Sep(const uint8_t c) { return c < 128 && !std::isalnum(c); }

```

[↑ Back to docs](string_utils_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](string_utils_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](string_utils_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](string_utils_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](string_utils_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](string_utils_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](string_utils_h_docs.md)

### `len`

```

inline void ToLower(char *data, size_t len) {
#ifdef __SSE2__
```

[↑ Back to docs](string_utils_h_docs.md)

### `length`

```

/// return UTF-8 code point sequence length
inline uint32_t UTF8SeqLength(const uint8_t first_octet) {
```

[↑ Back to docs](string_utils_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](string_utils_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
#pragma once
```

[↑ Back to docs](string_utils_h_docs.md)

### `long`

```
        return __builtin_clz(x);
    } else if constexpr (sizeof(T) <= sizeof(unsigned long int)) {
        return __builtin_clzl(x);
```

[↑ Back to docs](string_utils_h_docs.md)


## M

### `max`

```
inline uint32_t BitScanReverse(T x) {
    return (std::max<size_t>(sizeof(T), sizeof(unsigned int))) * 8 - 1 - GetLeadingZeroBits(x);
}
```

[↑ Back to docs](string_utils_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](string_utils_h_docs.md)

### `memcpy`

```
inline void ToLower(const char *data, size_t len, char *out, size_t out_limit) {
    memcpy(out, data, len);
    char *begin = out;
```

[↑ Back to docs](string_utils_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](string_utils_h_docs.md)

### `nodiscard`

```

[[nodiscard]] constexpr uint8_t ToUpper(uint8_t ch) noexcept { return ch >= 'a' && ch <= 'z' ? ch - 32 : ch; }

```

[↑ Back to docs](string_utils_h_docs.md)

### `noexcept`

```

[[nodiscard]] constexpr uint8_t ToUpper(uint8_t ch) noexcept { return ch >= 'a' && ch <= 'z' ? ch - 32 : ch; }

```

[↑ Back to docs](string_utils_h_docs.md)

### `nomodify`

```
        __m128i rangeshift = _mm_sub_epi8(input, _mm_set1_epi8('A' - 128));
        __m128i nomodify = _mm_cmpgt_epi8(rangeshift, _mm_set1_epi8(25 - 1...
```

[↑ Back to docs](string_utils_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](string_utils_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](string_utils_h_docs.md)

### `once`

```
// limitations under the License.
#pragma once

```

[↑ Back to docs](string_utils_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](string_utils_h_docs.md)

### `out`

```

inline void ToLower(const char *data, size_t len, char *out, size_t out_limit) {
    memcpy(out, data, len);
```

[↑ Back to docs](string_utils_h_docs.md)

### `out_limit`

```

inline void ToLower(const char *data, size_t len, char *out, size_t out_limit) {
    memcpy(out, data, len);
```

[↑ Back to docs](string_utils_h_docs.md)


## P

### `Peter`

```
#ifdef __SSE2__
    while (len >= 16) { /* By Peter Cordes */
        __m128i input = _mm_loadu_si128((__m128i *)data);
```

[↑ Back to docs](string_utils_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](string_utils_h_docs.md)

### `point`

```

/// return UTF-8 code point sequence length
inline uint32_t UTF8SeqLength(const uint8_t first_octet) {
```

[↑ Back to docs](string_utils_h_docs.md)

### `pragma`

```
// limitations under the License.
#pragma once

```

[↑ Back to docs](string_utils_h_docs.md)


## R

### `rangeshift`

```
        __m128i input = _mm_loadu_si128((__m128i *)data);
        __m128i rangeshift = _mm_sub_epi8(input, _mm_set1_epi8('A' - 128));
        __m128i ...
```

[↑ Back to docs](string_utils_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](string_utils_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](string_utils_h_docs.md)

### `result`

```
inline std::string ToLowerString(std::string_view s) {
    std::string result{s.data(), s.size()};
    char *begin = result.data();
```

[↑ Back to docs](string_utils_h_docs.md)

### `return`

```

[[nodiscard]] constexpr uint8_t ToUpper(uint8_t ch) noexcept { return ch >= 'a' && ch <= 'z' ? ch - 32 : ch; }

```

[↑ Back to docs](string_utils_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](string_utils_h_docs.md)


## S

### `SSE2_BYTES`

```
#if defined(__SSE2__)
    static constexpr int SSE2_BYTES = sizeof(__m128i);
    const char *sse2_end = begin + (len & ~(SSE2_BYTES - 1));
```

[↑ Back to docs](string_utils_h_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](string_utils_h_docs.md)

### `sequence`

```

/// return UTF-8 code point sequence length
inline uint32_t UTF8SeqLength(const uint8_t first_octet) {
```

[↑ Back to docs](string_utils_h_docs.md)

### `simde`

```
#elif defined(__GNUC__) && defined(__aarch64__)
#include <simde/x86/sse4.1.h>
#endif
```

[↑ Back to docs](string_utils_h_docs.md)

### `size`

```

inline void ToLower(char *data, size_t len) {
#ifdef __SSE2__
```

[↑ Back to docs](string_utils_h_docs.md)

### `size_t`

```

inline void ToLower(char *data, size_t len) {
#ifdef __SSE2__
```

[↑ Back to docs](string_utils_h_docs.md)

### `sizeof`

```
#if defined(__SSE2__)
    static constexpr int SSE2_BYTES = sizeof(__m128i);
    const char *sse2_end = begin + (len & ~(SSE2_BYTES - 1));
```

[↑ Back to docs](string_utils_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](string_utils_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](string_utils_h_docs.md)

### `sse2_end`

```
    static constexpr int SSE2_BYTES = sizeof(__m128i);
    const char *sse2_end = begin + (len & ~(SSE2_BYTES - 1));
    const auto a_minus1 = _mm_set...
```

[↑ Back to docs](string_utils_h_docs.md)

### `sse4`

```
#elif defined(__GNUC__) && defined(__aarch64__)
#include <simde/x86/sse4.1.h>
#endif
```

[↑ Back to docs](string_utils_h_docs.md)

### `start`

```
static const uint8_t UTF8_BYTE_LENGTH_TABLE[256] = {
    // start byte of 1-byte utf8 char: 0b0000'0000 ~ 0b0111'1111
    1,
```

[↑ Back to docs](string_utils_h_docs.md)

### `start_byte`

```
    std::size_t byte_index = 0;
    std::size_t start_byte = 0;
    std::size_t end_byte = 0;
```

[↑ Back to docs](string_utils_h_docs.md)

### `static`

```
#if defined(__SSE2__)
    static constexpr int SSE2_BYTES = sizeof(__m128i);
    const char *sse2_end = begin + (len & ~(SSE2_BYTES - 1));
```

[↑ Back to docs](string_utils_h_docs.md)

### `static_cast`

```
    const uint32_t bits = 8;
    const auto first_zero = BitScanReverse(static_cast<uint8_t>(~first_octet));

```

[↑ Back to docs](string_utils_h_docs.md)

### `std`

```

#include <cstddef>
#include <cstdint>
```

[↑ Back to docs](string_utils_h_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](string_utils_h_docs.md)

### `str_len`

```
static inline std::string UTF8Substr(const std::string &str, std::size_t start, std::size_t len) {
    std::size_t str_len = str.length();
    std::si...
```

[↑ Back to docs](string_utils_h_docs.md)

### `string`

```
#include <cstdint>
#include <cstring>
#include <string>
```

[↑ Back to docs](string_utils_h_docs.md)

### `string_view`

```

inline std::string ToLowerString(std::string_view s) {
    std::string result{s.data(), s.size()};
```

[↑ Back to docs](string_utils_h_docs.md)

### `substr`

```

    return str.substr(start_byte, end_byte - start_byte);
}
```

[↑ Back to docs](string_utils_h_docs.md)


## T

### `ToLower`

```

[[nodiscard]] constexpr uint8_t ToLower(uint8_t ch) noexcept { return ch >= 'A' && ch <= 'Z' ? ch + 32 : ch; }

```

[↑ Back to docs](string_utils_h_docs.md)

### `ToLowerString`

```

inline std::string ToLowerString(std::string_view s) {
    std::string result{s.data(), s.size()};
```

[↑ Back to docs](string_utils_h_docs.md)

### `ToUpper`

```

[[nodiscard]] constexpr uint8_t ToUpper(uint8_t ch) noexcept { return ch >= 'a' && ch <= 'z' ? ch - 32 : ch; }

```

[↑ Back to docs](string_utils_h_docs.md)

### `template`

```

template <typename T>
inline uint32_t GetLeadingZeroBits(T x) {
```

[↑ Back to docs](string_utils_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](string_utils_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](string_utils_h_docs.md)

### `typename`

```

template <typename T>
inline uint32_t GetLeadingZeroBits(T x) {
```

[↑ Back to docs](string_utils_h_docs.md)


## U

### `UTF`

```

inline bool IsUTF8Sep(const uint8_t c) { return c < 128 && !std::isalnum(c); }

```

[↑ Back to docs](string_utils_h_docs.md)

### `UTF8Length`

```

inline uint32_t UTF8Length(const std::string_view str) {
    uint32_t len = 0;
```

[↑ Back to docs](string_utils_h_docs.md)

### `UTF8SeqLength`

```
/// return UTF-8 code point sequence length
inline uint32_t UTF8SeqLength(const uint8_t first_octet) {
    if (first_octet < 0x80 || first_octet >= 0x...
```

[↑ Back to docs](string_utils_h_docs.md)

### `UTF8Substr`

```

static inline std::string UTF8Substr(const std::string &str, std::size_t start, std::size_t len) {
    std::size_t str_len = str.length();
```

[↑ Back to docs](string_utils_h_docs.md)

### `UTF8Substrview`

```

static inline std::string_view UTF8Substrview(const std::string_view str, const std::size_t start, const std::size_t len) {
    const std::size_t str...
```

[↑ Back to docs](string_utils_h_docs.md)

### `UTF8_BYTE_LENGTH_TABLE`

```

static const uint8_t UTF8_BYTE_LENGTH_TABLE[256] = {
    // start byte of 1-byte utf8 char: 0b0000'0000 ~ 0b0111'1111
```

[↑ Back to docs](string_utils_h_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](string_utils_h_docs.md)

### `uint32_t`

```
template <typename T>
inline uint32_t GetLeadingZeroBits(T x) {
    if constexpr (sizeof(T) <= sizeof(unsigned int)) {
```

[↑ Back to docs](string_utils_h_docs.md)

### `uint8_t`

```

[[nodiscard]] constexpr uint8_t ToUpper(uint8_t ch) noexcept { return ch >= 'a' && ch <= 'z' ? ch - 32 : ch; }

```

[↑ Back to docs](string_utils_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](string_utils_h_docs.md)

### `unsigned`

```
    while (len-- > 0) {
        *data += ((unsigned char)(*data - 'A') < 26) << 5;
        ++data;
```

[↑ Back to docs](string_utils_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](string_utils_h_docs.md)

### `utf8`

```
static const uint8_t UTF8_BYTE_LENGTH_TABLE[256] = {
    // start byte of 1-byte utf8 char: 0b0000'0000 ~ 0b0111'1111
    1,
```

[↑ Back to docs](string_utils_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](string_utils_h_docs.md)

### `void`

```

inline void ToLower(char *data, size_t len) {
#ifdef __SSE2__
```

[↑ Back to docs](string_utils_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](string_utils_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](string_utils_h_docs.md)

### `while`

```
#ifdef __SSE2__
    while (len >= 16) { /* By Peter Cordes */
        __m128i input = _mm_loadu_si128((__m128i *)data);
```

[↑ Back to docs](string_utils_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](string_utils_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](string_utils_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](string_utils_h_docs.md)


## X

### `x86`

```

#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <immintrin.h>
```

[↑ Back to docs](string_utils_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](string_utils_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](string_utils_h_docs.md)


## Z

### `z_plus1`

```
    const auto a_minus1 = _mm_set1_epi8('A' - 1);
    const auto z_plus1 = _mm_set1_epi8('Z' + 1);
    const auto delta = _mm_set1_epi8('a' - 'A');
```

[↑ Back to docs](string_utils_h_docs.md)


## _

### `__m128i`

```
    while (len >= 16) { /* By Peter Cordes */
        __m128i input = _mm_loadu_si128((__m128i *)data);
        __m128i rangeshift = _mm_sub_epi8(inpu...
```

[↑ Back to docs](string_utils_h_docs.md)

### `_mm_and_si128`

```
        auto bytes = _mm_loadu_si128((const __m128i *)p);
        _mm_maskmoveu_si128(_mm_xor_si128(bytes, delta), _mm_and_si128(_mm_cmpgt_epi8(bytes,...
```

[↑ Back to docs](string_utils_h_docs.md)

### `_mm_andnot_si128`

```
        __m128i nomodify = _mm_cmpgt_epi8(rangeshift, _mm_set1_epi8(25 - 128));
        __m128i flip = _mm_andnot_si128(nomodify, _mm_set1_epi8(0x20))...
```

[↑ Back to docs](string_utils_h_docs.md)

### `_mm_cmpgt_epi8`

```
        __m128i rangeshift = _mm_sub_epi8(input, _mm_set1_epi8('A' - 128));
        __m128i nomodify = _mm_cmpgt_epi8(rangeshift, _mm_set1_epi8(25 - 1...
```

[↑ Back to docs](string_utils_h_docs.md)

### `_mm_loadu_si128`

```
    while (len >= 16) { /* By Peter Cordes */
        __m128i input = _mm_loadu_si128((__m128i *)data);
        __m128i rangeshift = _mm_sub_epi8(inpu...
```

[↑ Back to docs](string_utils_h_docs.md)

### `_mm_maskmoveu_si128`

```
        auto bytes = _mm_loadu_si128((const __m128i *)p);
        _mm_maskmoveu_si128(_mm_xor_si128(bytes, delta), _mm_and_si128(_mm_cmpgt_epi8(bytes,...
```

[↑ Back to docs](string_utils_h_docs.md)

### `_mm_set1_epi8`

```
        __m128i input = _mm_loadu_si128((__m128i *)data);
        __m128i rangeshift = _mm_sub_epi8(input, _mm_set1_epi8('A' - 128));
        __m128i ...
```

[↑ Back to docs](string_utils_h_docs.md)

### `_mm_storeu_si128`

```
        __m128i flip = _mm_andnot_si128(nomodify, _mm_set1_epi8(0x20));
        _mm_storeu_si128((__m128i *)data, _mm_xor_si128(input, flip));
       ...
```

[↑ Back to docs](string_utils_h_docs.md)

### `_mm_sub_epi8`

```
        __m128i input = _mm_loadu_si128((__m128i *)data);
        __m128i rangeshift = _mm_sub_epi8(input, _mm_set1_epi8('A' - 128));
        __m128i ...
```

[↑ Back to docs](string_utils_h_docs.md)

### `_mm_xor_si128`

```
        __m128i flip = _mm_andnot_si128(nomodify, _mm_set1_epi8(0x20));
        _mm_storeu_si128((__m128i *)data, _mm_xor_si128(input, flip));
       ...
```

[↑ Back to docs](string_utils_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
