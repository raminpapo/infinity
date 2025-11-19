# Keywords Index: new_pfordelta_compressor.h

**Source:** `third_party/newpfor/new_pfordelta_compressor.h`
**Total Keywords:** 342

---


## A

### `ANY`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `Alibaba`

```
/*
 * Copyright 2014-present Alibaba Inc.
 *
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `Apache`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `after`

```
    const static uint32_t SPECIAL_EXCEPTION_POS_FOR_SAME_VALUE_INLINE = 255;     // value store in exceptionIntRange
    const static uint32_t SPECIAL...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `agreed`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `algorithm`

```
#pragma once
#include <algorithm>
#include <assert.h>
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `and`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `apache`

```
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `applicable`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `arm_neon`

```
#if defined(__aarch64__)
#include <arm_neon.h>
inline uint32_t NewPForDeltaCompressor::HighBitIdx(uint32_t value)
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `array`

```
    /**
     * Compress int32 array to /dest/
     * @param dest byte array to store compressed bytes
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `assert`

```
#include <algorithm>
#include <assert.h>
#include <cmath>
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `atomic`

```
    const static uint32_t EXCEPTION_THRESHOLD_RATE = 10; // exception rate 10%
    const static uint32_t BLOCK_SIZE = 128;              // atomic bloc...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `auto`

```
        uint32_t bestFrameBits = SelectCompressBits(src + off, len, enableBlockOpt, bestExceptions);
        auto blkCompSize =
            CompressBl...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `avoid`

```
    size_t j = 0;
    miss[0] = 0; // avoid warn miss[0] uninitialized
    for (size_t i = 0; i < srcLen; i++) {
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)


## B

### `BASIC_MASK`

```

    static int64_t BASIC_MASK[];
    static uint32_t FRAME_BIT_MAP[];
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `BASIS`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `BLOCK_SIZE`

```
    const static uint32_t EXCEPTION_THRESHOLD_RATE = 10; // exception rate 10%
    const static uint32_t BLOCK_SIZE = 128;              // atomic bloc...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `bit`

```
    assert(j == numExceptions);
    // Loop 2: create offset and upper-bit value list for patch .
    uint32_t exceptionOffset[BLOCK_SIZE];
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `bitwidth`

```
        switch (header) {
        case 0: // code num : 28, bitwidth : 1
        {
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `blk`

```
    template <typename T>
    static uint32_t SelectCompressBits(const T* block, size_t blkLen, bool enableBlockOpt, uint32_t& numExceptions);

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `block`

```
    const static uint32_t EXCEPTION_THRESHOLD_RATE = 10; // exception rate 10%
    const static uint32_t BLOCK_SIZE = 128;              // atomic bloc...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `bool`

```
    size_t CompressInt32(uint32_t* dest, size_t destLen, const uint32_t* src, size_t srcLen,
                                            bool enableBl...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `break`

```
        if (exceptionNum > maxExceptionNum || maxBits > frameBits + 28) {
            break;
        }
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `bsrl`

```

    __asm__("bsrl %1,%0\n\t"
            "cmovzl %2,%0"
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `byte`

```
    const static uint32_t SPECIAL_EXCEPTION_POS_FOR_SAME_VALUE_INLINE = 255;     // value store in exceptionIntRange
    const static uint32_t SPECIAL...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `bytes`

```
     * Compress int32 array to /dest/
     * @param dest byte array to store compressed bytes
     * @param destLen length of /dest/ array
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)


## C

### `CONDITIONS`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `Check`

```
    /**
     * Check if this compressed block is the last block
     * @return true if it's last block, otherwise false
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `Compress`

```
namespace indexlib {
struct NewPForDeltaCompressorHeader {
    uint32_t isLastBlock       : 1;
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `CompressBlock`

```
    template <typename T>
    static size_t CompressBlock(uint32_t* dest, size_t destLen, const T* src, size_t srcLen,
                               ...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `CompressInt16`

```
     */
    size_t CompressInt16(uint32_t* dest, size_t destLen, const uint16_t* src, size_t srcLen,
                                            bool ...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `CompressInt32`

```
     */
    size_t CompressInt32(uint32_t* dest, size_t destLen, const uint32_t* src, size_t srcLen,
                                            bool ...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `CompressInt8`

```
     */
    size_t CompressInt8(uint32_t* dest, size_t destLen, const uint8_t* src, size_t srcLen,
                                           bool ena...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `Copyright`

```
/*
 * Copyright 2014-present Alibaba Inc.
 *
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `case`

```
    switch (firstExceptionPos) {
    case SPECIAL_EXCEPTION_POS_FOR_SAME_VALUE_INLINE: {
        FastMemSet(dest, dataNum, (T)value);
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `class`

```

class NewPForDeltaCompressor
{
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `cmath`

```
#include <assert.h>
#include <cmath>
#include <memory>
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `cmovzl`

```
    __asm__("bsrl %1,%0\n\t"
            "cmovzl %2,%0"
            : "=&r"(r)
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `code`

```
    static size_t TransformToFrame(uint32_t* dest, size_t destLen, uint32_t frameBits,
                                                      size_t fi...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `compliance`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `component`

```
    // Step 1. decode header value
    // Header component is encoded as follow:
    //
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `compressed`

```
     * Compress int32 array to /dest/
     * @param dest byte array to store compressed bytes
     * @param destLen length of /dest/ array
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `compression`

```
    const static uint32_t EXCEPTION_THRESHOLD_RATE = 10; // exception rate 10%
    const static uint32_t BLOCK_SIZE = 128;              // atomic bloc...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `const`

```
    }
    inline uint32_t ToUint32() const { return *(const uint32_t*)(this); }
};
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `continue`

```
        if ((int32_t)FRAME_BIT_MAP[i] != i) {
            continue;
        }
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `copy`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `create`

```
    assert(j == numExceptions);
    // Loop 2: create offset and upper-bit value list for patch .
    uint32_t exceptionOffset[BLOCK_SIZE];
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `cur`

```

    T cur = miss[0];
    exception[0] = (uint32_t)(code[cur] >> frameBits);
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)


## D

### `Decompress`

```
    /**
     * Decompress compressed array to uint32 array
     * @param dest int32 array to store decompressed bytes
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `DecompressBlock`

```
    template <typename T>
    static size_t DecompressBlock(T* dest, size_t destLen, uint32_t*& src, size_t& srcLen, bool& lastFlag);

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `DecompressInt16`

```
     */
    size_t DecompressInt16(uint16_t* dest, size_t destLen, const uint32_t* src, size_t srcLen) const;

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `DecompressInt32`

```
     */
    size_t DecompressInt32(uint32_t* dest, size_t destLen, const uint32_t* src, size_t srcLen) const;

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `DecompressInt8`

```
     */
    size_t DecompressInt8(uint8_t* dest, size_t destLen, const uint32_t* src, size_t srcLen) const;

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `data`

```
    uint32_t firstExceptionPos : 8; // 0:no exception, 1~128: first execption pos, 250 ~255: optimize flag
    uint32_t dataNum           : 7;
    inl...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decode`

```
{
    // Step 1. decode header value
    // Header component is encoded as follow:
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4`

```

#include "decompress_sse4.h"
#include "pack.h"
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c0`

```
    static unpack_sse_function unpack_sse_func[33] = {
        decompress_sse4_c0,  decompress_sse4_c1,  decompress_sse4_c2,  decompress_sse4_c3,  dec...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c1`

```
    static unpack_sse_function unpack_sse_func[33] = {
        decompress_sse4_c0,  decompress_sse4_c1,  decompress_sse4_c2,  decompress_sse4_c3,  dec...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c10`

```
        decompress_sse4_c5,  unpack_6<uint32_t>,  decompress_sse4_c7,  decompress_sse4_c8,  decompress_sse4_c9,
        decompress_sse4_c10, decompres...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c11`

```
        decompress_sse4_c5,  unpack_6<uint32_t>,  decompress_sse4_c7,  decompress_sse4_c8,  decompress_sse4_c9,
        decompress_sse4_c10, decompres...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c12`

```
        decompress_sse4_c5,  unpack_6<uint32_t>,  decompress_sse4_c7,  decompress_sse4_c8,  decompress_sse4_c9,
        decompress_sse4_c10, decompres...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c13`

```
        decompress_sse4_c5,  unpack_6<uint32_t>,  decompress_sse4_c7,  decompress_sse4_c8,  decompress_sse4_c9,
        decompress_sse4_c10, decompres...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c14`

```
        decompress_sse4_c5,  unpack_6<uint32_t>,  decompress_sse4_c7,  decompress_sse4_c8,  decompress_sse4_c9,
        decompress_sse4_c10, decompres...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c16`

```
        decompress_sse4_c10, decompress_sse4_c11, decompress_sse4_c12, decompress_sse4_c13, decompress_sse4_c14,
        unpack_15<uint32_t>, decompre...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c17`

```
        decompress_sse4_c10, decompress_sse4_c11, decompress_sse4_c12, decompress_sse4_c13, decompress_sse4_c14,
        unpack_15<uint32_t>, decompre...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c18`

```
        decompress_sse4_c10, decompress_sse4_c11, decompress_sse4_c12, decompress_sse4_c13, decompress_sse4_c14,
        unpack_15<uint32_t>, decompre...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c19`

```
        decompress_sse4_c10, decompress_sse4_c11, decompress_sse4_c12, decompress_sse4_c13, decompress_sse4_c14,
        unpack_15<uint32_t>, decompre...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c2`

```
    static unpack_sse_function unpack_sse_func[33] = {
        decompress_sse4_c0,  decompress_sse4_c1,  decompress_sse4_c2,  decompress_sse4_c3,  dec...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c20`

```
        unpack_15<uint32_t>, decompress_sse4_c16, decompress_sse4_c17, decompress_sse4_c18, decompress_sse4_c19,
        decompress_sse4_c20, decompre...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c21`

```
        unpack_15<uint32_t>, decompress_sse4_c16, decompress_sse4_c17, decompress_sse4_c18, decompress_sse4_c19,
        decompress_sse4_c20, decompre...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c22`

```
        unpack_15<uint32_t>, decompress_sse4_c16, decompress_sse4_c17, decompress_sse4_c18, decompress_sse4_c19,
        decompress_sse4_c20, decompre...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c23`

```
        unpack_15<uint32_t>, decompress_sse4_c16, decompress_sse4_c17, decompress_sse4_c18, decompress_sse4_c19,
        decompress_sse4_c20, decompre...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c24`

```
        unpack_15<uint32_t>, decompress_sse4_c16, decompress_sse4_c17, decompress_sse4_c18, decompress_sse4_c19,
        decompress_sse4_c20, decompre...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c25`

```
        decompress_sse4_c20, decompress_sse4_c21, decompress_sse4_c22, decompress_sse4_c23, decompress_sse4_c24,
        decompress_sse4_c25, decompre...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c26`

```
        decompress_sse4_c20, decompress_sse4_c21, decompress_sse4_c22, decompress_sse4_c23, decompress_sse4_c24,
        decompress_sse4_c25, decompre...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c27`

```
        decompress_sse4_c20, decompress_sse4_c21, decompress_sse4_c22, decompress_sse4_c23, decompress_sse4_c24,
        decompress_sse4_c25, decompre...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c28`

```
        decompress_sse4_c20, decompress_sse4_c21, decompress_sse4_c22, decompress_sse4_c23, decompress_sse4_c24,
        decompress_sse4_c25, decompre...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c29`

```
        decompress_sse4_c20, decompress_sse4_c21, decompress_sse4_c22, decompress_sse4_c23, decompress_sse4_c24,
        decompress_sse4_c25, decompre...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c3`

```
    static unpack_sse_function unpack_sse_func[33] = {
        decompress_sse4_c0,  decompress_sse4_c1,  decompress_sse4_c2,  decompress_sse4_c3,  dec...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c30`

```
        decompress_sse4_c25, decompress_sse4_c26, decompress_sse4_c27, decompress_sse4_c28, decompress_sse4_c29,
        decompress_sse4_c30, decompre...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c31`

```
        decompress_sse4_c25, decompress_sse4_c26, decompress_sse4_c27, decompress_sse4_c28, decompress_sse4_c29,
        decompress_sse4_c30, decompre...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c32`

```
        decompress_sse4_c25, decompress_sse4_c26, decompress_sse4_c27, decompress_sse4_c28, decompress_sse4_c29,
        decompress_sse4_c30, decompre...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c4`

```
    static unpack_sse_function unpack_sse_func[33] = {
        decompress_sse4_c0,  decompress_sse4_c1,  decompress_sse4_c2,  decompress_sse4_c3,  dec...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c5`

```
        decompress_sse4_c0,  decompress_sse4_c1,  decompress_sse4_c2,  decompress_sse4_c3,  decompress_sse4_c4,
        decompress_sse4_c5,  unpack_6<...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c7`

```
        decompress_sse4_c0,  decompress_sse4_c1,  decompress_sse4_c2,  decompress_sse4_c3,  decompress_sse4_c4,
        decompress_sse4_c5,  unpack_6<...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c8`

```
        decompress_sse4_c0,  decompress_sse4_c1,  decompress_sse4_c2,  decompress_sse4_c3,  decompress_sse4_c4,
        decompress_sse4_c5,  unpack_6<...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompress_sse4_c9`

```
        decompress_sse4_c0,  decompress_sse4_c1,  decompress_sse4_c2,  decompress_sse4_c3,  decompress_sse4_c4,
        decompress_sse4_c5,  unpack_6<...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `decompressed`

```
     * Decompress compressed array to uint32 array
     * @param dest int32 array to store decompressed bytes
     * @param destLen length of /dest/ a...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `default`

```
    }
    default:
        return false;
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `defined`

```

#if defined(__aarch64__)
#include <arm_neon.h>
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `dest`

```
    /**
     * Compress int32 array to /dest/
     * @param dest byte array to store compressed bytes
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `distributed`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)


## E

### `EXCEPTION_THRESHOLD_RATE`

```
public:
    const static uint32_t EXCEPTION_THRESHOLD_RATE = 10; // exception rate 10%
    const static uint32_t BLOCK_SIZE = 128;              // ato...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `Encode`

```
    template <typename T>
    static size_t S9Encode(uint32_t* dest, size_t destLen, T* src, size_t srcLen);

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `either`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `else`

```
            bytesPerException = 2;
        } else if (exceptionBits <= 9) {
            bytesPerException = 3;
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `encoded`

```

    // 2: make encoded value
    Pack(dest, code, codeLen, frameBits);
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `end`

```
}
#endif

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `endif`

```
}
#endif

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `except`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `exception`

```
    uint32_t isLastBlock       : 1;
    uint32_t exceptionIntRange : 11;
    uint32_t frameBits         : 5;
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `execption`

```
    uint32_t frameBits         : 5;
    uint32_t firstExceptionPos : 8; // 0:no exception, 1~128: first execption pos, 250 ~255: optimize flag
    uin...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `express`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)


## F

### `FRAME_BIT_MAP`

```
    static int64_t BASIC_MASK[];
    static uint32_t FRAME_BIT_MAP[];

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `FastMemSet`

```
    template <typename T>
    inline static void FastMemSet(T* dest, size_t destLen, T value);

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `FastMemZero`

```

    inline static void FastMemZero(uint32_t* dest, size_t destLen);

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `false`

```
    size_t CompressInt32(uint32_t* dest, size_t destLen, const uint32_t* src, size_t srcLen,
                                            bool enableBl...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `file`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `find`

```

    // Loop 1: find exception
    size_t j = 0;
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `first`

```
    uint32_t frameBits         : 5;
    uint32_t firstExceptionPos : 8; // 0:no exception, 1~128: first execption pos, 250 ~255: optimize flag
    uin...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `flag`

```
    uint32_t frameBits         : 5;
    uint32_t firstExceptionPos : 8; // 0:no exception, 1~128: first execption pos, 250 ~255: optimize flag
    uin...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `follow`

```
    // Step 1. decode header value
    // Header component is encoded as follow:
    //
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `for`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `frame`

```
    uint32_t exceptionIntRange : 11;
    uint32_t frameBits         : 5;
    uint32_t firstExceptionPos : 8; // 0:no exception, 1~128: first execption...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `functions`

```
//////////////////////////////////////////////////////////////
// inline functions

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)


## G

### `Get`

```
    /**
     * Get compressed length by parsing header
     * @return the length of compressed block in int32 size, including header bytes
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `GetCompressedLength`

```
     */
    inline size_t GetCompressedLength(uint32_t header) const;

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `governing`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)


## H

### `HEADER_INT_SIZE`

```
    const static uint32_t BLOCK_SIZE = 128;              // atomic block size for compression
    const static uint32_t HEADER_INT_SIZE = 1;

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `Header`

```
namespace indexlib {
struct NewPForDeltaCompressorHeader {
    uint32_t isLastBlock       : 1;
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `HighBitIdx`

```

    inline static uint32_t HighBitIdx(uint32_t value);

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `has`

```
    // 11bit : exception byte range
    // 1bit : has next frame or not
    //
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `head`

```
    const static uint32_t SPECIAL_EXCEPTION_POS_FOR_SAME_VALUE_INLINE = 255;     // value store in exceptionIntRange
    const static uint32_t SPECIAL...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `header`

```
    const static uint32_t SPECIAL_EXCEPTION_POS_FOR_SAME_VALUE_INLINE = 255;     // value store in exceptionIntRange
    const static uint32_t SPECIAL...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `http`

```
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)


## I

### `Inc`

```
/*
 * Copyright 2014-present Alibaba Inc.
 *
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `IsLastBlock`

```
     */
    inline bool IsLastBlock(uint32_t header) const;

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `IsUniqValueStoreInline`

```

    inline static bool IsUniqValueStoreInline(uint32_t value);

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `implied`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `include`

```
#pragma once
#include <algorithm>
#include <assert.h>
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `including`

```
     * Get compressed length by parsing header
     * @return the length of compressed block in int32 size, including header bytes
     */
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `indexlib`

```

namespace indexlib {
struct NewPForDeltaCompressorHeader {
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `inline`

```
    uint32_t dataNum           : 7;
    inline NewPForDeltaCompressorHeader(uint32_t x = 0)
    {
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `int`

```
struct NewPForDeltaCompressorHeader {
    uint32_t isLastBlock       : 1;
    uint32_t exceptionIntRange : 11;
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `int16`

```
    /**
     * Compress int16 array to /dest/
     * @param dest byte array to store compressed bytes
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `int32`

```
struct NewPForDeltaCompressorHeader {
    uint32_t isLastBlock       : 1;
    uint32_t exceptionIntRange : 11;
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `int32_t`

```
struct NewPForDeltaCompressorHeader {
    uint32_t isLastBlock       : 1;
    uint32_t exceptionIntRange : 11;
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `int64_t`

```

    static int64_t BASIC_MASK[];
    static uint32_t FRAME_BIT_MAP[];
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `int8`

```
    /**
     * Compress int8 array to /dest/
     * @param dest byte array to store compressed bytes
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `integers`

```
     * @param srcLen length of /src/ array
     * @return number of decompressed integers
     */
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)


## K

### `KIND`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)


## L

### `LICENSE`

```
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `License`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `Licensed`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `Loop`

```

    // Loop 1: find exception
    size_t j = 0;
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `language`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `last`

```
    /**
     * Check if this compressed block is the last block
     * @return true if it's last block, otherwise false
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `law`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `left`

```
    for (size_t off = 0, blk = 0; blk < totalBlk; off += BLOCK_SIZE, ++blk) {
        size_t left = srcLen - off;
        size_t len = (left <= BLOCK_...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `len`

```
     * @param dest byte array to store compressed bytes
     * @param destLen length of /dest/ array
     * @param src source uint32 array
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `length`

```
     * @param dest byte array to store compressed bytes
     * @param destLen length of /dest/ array
     * @param src source uint32 array
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `licenses`

```
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `limitations`

```
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `list`

```
    assert(j == numExceptions);
    // Loop 2: create offset and upper-bit value list for patch .
    uint32_t exceptionOffset[BLOCK_SIZE];
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)


## M

### `MakeHeader`

```
protected:
    static uint32_t MakeHeader(uint32_t frameBits, size_t firstExceptionPos, size_t codeLen, uint32_t numException,
                       ...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `make`

```

    // make exception region
    uint32_t exceptionOffsetNum = numExceptions - 1; // exceptionOffset.length;
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `max`

```
    bool isDecrease = true;
    uint32_t maxBits = 0;
    for (size_t i = 0; i < blkLen; ++i) {
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `may`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `memory`

```
#include <cmath>
#include <memory>
#include <sstream>
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `min`

```
    const static uint32_t SPECIAL_EXCEPTION_POS_FOR_SAME_VALUE_ALONE = 254;      // value store in 4 byte after header
    const static uint32_t SPECI...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `miss`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)


## N

### `NULL`

```
        // firstExceptionPos = 0 represent no exception
        return TransformToFrame(dest, destLen, frameBits, 0, src, srcLen, NULL, NULL, 0, isLas...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `NewPForDeltaCompressor`

```
namespace indexlib {
struct NewPForDeltaCompressorHeader {
    uint32_t isLastBlock       : 1;
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `NewPForDeltaCompressorHeader`

```
namespace indexlib {
struct NewPForDeltaCompressorHeader {
    uint32_t isLastBlock       : 1;
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `NewPForDeltaCompressorPtr`

```

typedef std::shared_ptr<NewPForDeltaCompressor> NewPForDeltaCompressorPtr;

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `namespace`

```

namespace indexlib {
struct NewPForDeltaCompressorHeader {
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `next`

```
    // 11bit : exception byte range
    // 1bit : has next frame or not
    //
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `normal`

```

    /// Step 2. decode normal data
    (*unpack_func[frameBits])(dest, src + 1, (uint32_t)dataNum);
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `not`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `num`

```
     * @param srcLen length of /src/ array
     * @return number of decompressed integers
     */
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `number`

```
     * @param srcLen length of /src/ array
     * @return number of decompressed integers
     */
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)


## O

### `obtain`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `off`

```
    size_t totalBlk = (srcLen + BLOCK_SIZE - 1) / BLOCK_SIZE;
    for (size_t off = 0, blk = 0; blk < totalBlk; off += BLOCK_SIZE, ++blk) {
        si...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `offset`

```
    assert(j == numExceptions);
    // Loop 2: create offset and upper-bit value list for patch .
    uint32_t exceptionOffset[BLOCK_SIZE];
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `once`

```
 */
#pragma once
#include <algorithm>
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `optimization`

```

    // special exception pos value for optimization
    const static uint32_t SPECIAL_EXCEPTION_POS_FOR_SAME_VALUE_INLINE = 255;     // value store i...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `optimize`

```
    uint32_t frameBits         : 5;
    uint32_t firstExceptionPos : 8; // 0:no exception, 1~128: first execption pos, 250 ~255: optimize flag
    uin...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `org`

```
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `otherwise`

```
     * Check if this compressed block is the last block
     * @return true if it's last block, otherwise false
     */
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)


## P

### `Pack`

```
    template <typename T>
    static void Pack(uint32_t* dest, const T* src, size_t srcLen, uint32_t frameBits);

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `PackException`

```

    static void PackException(uint32_t* dest, size_t exceptionOffsetIntSize, uint32_t* compressedExceptionDatum,
                              size_t...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack`

```
#include "decompress_sse4.h"
#include "pack.h"
#include "s9compressor.h"
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_0`

```
    static pack_function pack_func[33] = {
        pack_0<T>,  pack_1<T>,  pack_2<T>,  pack_3<T>,  pack_4<T>,  pack_5<T>,  pack_6<T>,  pack_7<T>,  pac...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_1`

```
    static pack_function pack_func[33] = {
        pack_0<T>,  pack_1<T>,  pack_2<T>,  pack_3<T>,  pack_4<T>,  pack_5<T>,  pack_6<T>,  pack_7<T>,  pac...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_10`

```
        pack_0<T>,  pack_1<T>,  pack_2<T>,  pack_3<T>,  pack_4<T>,  pack_5<T>,  pack_6<T>,  pack_7<T>,  pack_8<T>,
        pack_9<T>,  pack_10<T>, pac...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_11`

```
        pack_0<T>,  pack_1<T>,  pack_2<T>,  pack_3<T>,  pack_4<T>,  pack_5<T>,  pack_6<T>,  pack_7<T>,  pack_8<T>,
        pack_9<T>,  pack_10<T>, pac...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_12`

```
        pack_0<T>,  pack_1<T>,  pack_2<T>,  pack_3<T>,  pack_4<T>,  pack_5<T>,  pack_6<T>,  pack_7<T>,  pack_8<T>,
        pack_9<T>,  pack_10<T>, pac...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_13`

```
        pack_0<T>,  pack_1<T>,  pack_2<T>,  pack_3<T>,  pack_4<T>,  pack_5<T>,  pack_6<T>,  pack_7<T>,  pack_8<T>,
        pack_9<T>,  pack_10<T>, pac...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_14`

```
        pack_0<T>,  pack_1<T>,  pack_2<T>,  pack_3<T>,  pack_4<T>,  pack_5<T>,  pack_6<T>,  pack_7<T>,  pack_8<T>,
        pack_9<T>,  pack_10<T>, pac...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_15`

```
        pack_0<T>,  pack_1<T>,  pack_2<T>,  pack_3<T>,  pack_4<T>,  pack_5<T>,  pack_6<T>,  pack_7<T>,  pack_8<T>,
        pack_9<T>,  pack_10<T>, pac...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_16`

```
        pack_0<T>,  pack_1<T>,  pack_2<T>,  pack_3<T>,  pack_4<T>,  pack_5<T>,  pack_6<T>,  pack_7<T>,  pack_8<T>,
        pack_9<T>,  pack_10<T>, pac...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_17`

```
        pack_0<T>,  pack_1<T>,  pack_2<T>,  pack_3<T>,  pack_4<T>,  pack_5<T>,  pack_6<T>,  pack_7<T>,  pack_8<T>,
        pack_9<T>,  pack_10<T>, pac...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_18`

```
        pack_9<T>,  pack_10<T>, pack_11<T>, pack_12<T>, pack_13<T>, pack_14<T>, pack_15<T>, pack_16<T>, pack_17<T>,
        pack_18<T>, pack_19<T>, pa...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_19`

```
        pack_9<T>,  pack_10<T>, pack_11<T>, pack_12<T>, pack_13<T>, pack_14<T>, pack_15<T>, pack_16<T>, pack_17<T>,
        pack_18<T>, pack_19<T>, pa...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_2`

```
    static pack_function pack_func[33] = {
        pack_0<T>,  pack_1<T>,  pack_2<T>,  pack_3<T>,  pack_4<T>,  pack_5<T>,  pack_6<T>,  pack_7<T>,  pac...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_20`

```
        pack_9<T>,  pack_10<T>, pack_11<T>, pack_12<T>, pack_13<T>, pack_14<T>, pack_15<T>, pack_16<T>, pack_17<T>,
        pack_18<T>, pack_19<T>, pa...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_21`

```
        pack_9<T>,  pack_10<T>, pack_11<T>, pack_12<T>, pack_13<T>, pack_14<T>, pack_15<T>, pack_16<T>, pack_17<T>,
        pack_18<T>, pack_19<T>, pa...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_22`

```
        pack_9<T>,  pack_10<T>, pack_11<T>, pack_12<T>, pack_13<T>, pack_14<T>, pack_15<T>, pack_16<T>, pack_17<T>,
        pack_18<T>, pack_19<T>, pa...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_23`

```
        pack_9<T>,  pack_10<T>, pack_11<T>, pack_12<T>, pack_13<T>, pack_14<T>, pack_15<T>, pack_16<T>, pack_17<T>,
        pack_18<T>, pack_19<T>, pa...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_24`

```
        pack_9<T>,  pack_10<T>, pack_11<T>, pack_12<T>, pack_13<T>, pack_14<T>, pack_15<T>, pack_16<T>, pack_17<T>,
        pack_18<T>, pack_19<T>, pa...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_25`

```
        pack_9<T>,  pack_10<T>, pack_11<T>, pack_12<T>, pack_13<T>, pack_14<T>, pack_15<T>, pack_16<T>, pack_17<T>,
        pack_18<T>, pack_19<T>, pa...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_26`

```
        pack_9<T>,  pack_10<T>, pack_11<T>, pack_12<T>, pack_13<T>, pack_14<T>, pack_15<T>, pack_16<T>, pack_17<T>,
        pack_18<T>, pack_19<T>, pa...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_27`

```
        pack_18<T>, pack_19<T>, pack_20<T>, pack_21<T>, pack_22<T>, pack_23<T>, pack_24<T>, pack_25<T>, pack_26<T>,
        pack_27<T>, pack_28<T>, pa...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_28`

```
        pack_18<T>, pack_19<T>, pack_20<T>, pack_21<T>, pack_22<T>, pack_23<T>, pack_24<T>, pack_25<T>, pack_26<T>,
        pack_27<T>, pack_28<T>, pa...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_29`

```
        pack_18<T>, pack_19<T>, pack_20<T>, pack_21<T>, pack_22<T>, pack_23<T>, pack_24<T>, pack_25<T>, pack_26<T>,
        pack_27<T>, pack_28<T>, pa...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_3`

```
    static pack_function pack_func[33] = {
        pack_0<T>,  pack_1<T>,  pack_2<T>,  pack_3<T>,  pack_4<T>,  pack_5<T>,  pack_6<T>,  pack_7<T>,  pac...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_30`

```
        pack_18<T>, pack_19<T>, pack_20<T>, pack_21<T>, pack_22<T>, pack_23<T>, pack_24<T>, pack_25<T>, pack_26<T>,
        pack_27<T>, pack_28<T>, pa...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_31`

```
        pack_18<T>, pack_19<T>, pack_20<T>, pack_21<T>, pack_22<T>, pack_23<T>, pack_24<T>, pack_25<T>, pack_26<T>,
        pack_27<T>, pack_28<T>, pa...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_32`

```
        pack_18<T>, pack_19<T>, pack_20<T>, pack_21<T>, pack_22<T>, pack_23<T>, pack_24<T>, pack_25<T>, pack_26<T>,
        pack_27<T>, pack_28<T>, pa...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_4`

```
    static pack_function pack_func[33] = {
        pack_0<T>,  pack_1<T>,  pack_2<T>,  pack_3<T>,  pack_4<T>,  pack_5<T>,  pack_6<T>,  pack_7<T>,  pac...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_5`

```
    static pack_function pack_func[33] = {
        pack_0<T>,  pack_1<T>,  pack_2<T>,  pack_3<T>,  pack_4<T>,  pack_5<T>,  pack_6<T>,  pack_7<T>,  pac...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_6`

```
    static pack_function pack_func[33] = {
        pack_0<T>,  pack_1<T>,  pack_2<T>,  pack_3<T>,  pack_4<T>,  pack_5<T>,  pack_6<T>,  pack_7<T>,  pac...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_7`

```
    static pack_function pack_func[33] = {
        pack_0<T>,  pack_1<T>,  pack_2<T>,  pack_3<T>,  pack_4<T>,  pack_5<T>,  pack_6<T>,  pack_7<T>,  pac...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_8`

```
    static pack_function pack_func[33] = {
        pack_0<T>,  pack_1<T>,  pack_2<T>,  pack_3<T>,  pack_4<T>,  pack_5<T>,  pack_6<T>,  pack_7<T>,  pac...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_9`

```
        pack_0<T>,  pack_1<T>,  pack_2<T>,  pack_3<T>,  pack_4<T>,  pack_5<T>,  pack_6<T>,  pack_7<T>,  pack_8<T>,
        pack_9<T>,  pack_10<T>, pac...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_func`

```
{
    typedef void (*pack_function)(uint32_t*, const T*, uint32_t n);
    static pack_function pack_func[33] = {
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pack_function`

```
{
    typedef void (*pack_function)(uint32_t*, const T*, uint32_t n);
    static pack_function pack_func[33] = {
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `param`

```
     * Compress int32 array to /dest/
     * @param dest byte array to store compressed bytes
     * @param destLen length of /dest/ array
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `parsing`

```
    /**
     * Get compressed length by parsing header
     * @return the length of compressed block in int32 size, including header bytes
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `patch`

```
    assert(j == numExceptions);
    // Loop 2: create offset and upper-bit value list for patch .
    uint32_t exceptionOffset[BLOCK_SIZE];
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `permissions`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pos`

```
    uint32_t frameBits         : 5;
    uint32_t firstExceptionPos : 8; // 0:no exception, 1~128: first execption pos, 250 ~255: optimize flag
    uin...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pragma`

```
 */
#pragma once
#include <algorithm>
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `pre`

```
/*
 * Copyright 2014-present Alibaba Inc.
 *
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `present`

```
/*
 * Copyright 2014-present Alibaba Inc.
 *
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `protected`

```

protected:
    template <typename T>
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `public`

```
{
public:
    const static uint32_t EXCEPTION_THRESHOLD_RATE = 10; // exception rate 10%
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)


## R

### `range`

```
    // 5bit : numFramebit
    // 11bit : exception byte range
    // 1bit : has next frame or not
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `rate`

```
public:
    const static uint32_t EXCEPTION_THRESHOLD_RATE = 10; // exception rate 10%
    const static uint32_t BLOCK_SIZE = 128;              // ato...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `region`

```

    // make exception region
    uint32_t exceptionOffsetNum = numExceptions - 1; // exceptionOffset.length;
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `represent`

```
    if (numExceptions == 0) {
        // firstExceptionPos = 0 represent no exception
        return TransformToFrame(dest, destLen, frameBits, 0, src...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `required`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `rest`

```
    uint32_t maxBlocks = destLen >> 4;
    uint32_t rest = destLen % 16;

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `return`

```
    }
    inline uint32_t ToUint32() const { return *(const uint32_t*)(this); }
};
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `round`

```

        uint32_t bytesForFrame = (blkLen * frameBits + 31) / 32 * 4;                 // round to 4x
        uint32_t bytesForException = (exceptionNu...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)


## S

### `S9Compressor`

```
{
    return S9Compressor::Encode(dest, destLen, src, srcLen);
}
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `S9Decode`

```
    template <typename T>
    static void S9Decode(T* dest, uint32_t* src, size_t srcLen, size_t firstExceptionPos, uint32_t frameBits);

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `S9Encode`

```
    template <typename T>
    static size_t S9Encode(uint32_t* dest, size_t destLen, T* src, size_t srcLen);

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `SPECIAL_EXCEPTION_POS_FOR_DECREASE_VALUE_ALONE`

```
    const static uint32_t SPECIAL_EXCEPTION_POS_FOR_DECREASE_VALUE_INLINE = 251; // min value store in exceptionIntRange
    const static uint32_t SPE...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `SPECIAL_EXCEPTION_POS_FOR_DECREASE_VALUE_INLINE`

```
        252; // min value store in 4 byte after header
    const static uint32_t SPECIAL_EXCEPTION_POS_FOR_DECREASE_VALUE_INLINE = 251; // min value s...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `SPECIAL_EXCEPTION_POS_FOR_INCREASE_VALUE_ALONE`

```
    const static uint32_t SPECIAL_EXCEPTION_POS_FOR_INCREASE_VALUE_INLINE = 253; // min value store in exceptionIntRange
    const static uint32_t SPE...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `SPECIAL_EXCEPTION_POS_FOR_INCREASE_VALUE_INLINE`

```
    const static uint32_t SPECIAL_EXCEPTION_POS_FOR_SAME_VALUE_ALONE = 254;      // value store in 4 byte after header
    const static uint32_t SPECI...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `SPECIAL_EXCEPTION_POS_FOR_SAME_VALUE_ALONE`

```
    const static uint32_t SPECIAL_EXCEPTION_POS_FOR_SAME_VALUE_INLINE = 255;     // value store in exceptionIntRange
    const static uint32_t SPECIAL...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `SPECIAL_EXCEPTION_POS_FOR_SAME_VALUE_INLINE`

```
    // special exception pos value for optimization
    const static uint32_t SPECIAL_EXCEPTION_POS_FOR_SAME_VALUE_INLINE = 255;     // value store in...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `See`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `SelectCompressBits`

```
    template <typename T>
    static uint32_t SelectCompressBits(const T* block, size_t blkLen, bool enableBlockOpt, uint32_t& numExceptions);

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `Step`

```
{
    // Step 1. decode header value
    // Header component is encoded as follow:
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `s9compressor`

```
#include "pack.h"
#include "s9compressor.h"
#include "unaligned_unpack.h"
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `shared_ptr`

```

typedef std::shared_ptr<NewPForDeltaCompressor> NewPForDeltaCompressorPtr;

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `size`

```
    {
        assert(sizeof(*this) == sizeof(uint32_t));
        *(uint32_t*)(this) = x;
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `size_t`

```
     */
    size_t CompressInt32(uint32_t* dest, size_t destLen, const uint32_t* src, size_t srcLen,
                                            bool ...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `sizeof`

```
    {
        assert(sizeof(*this) == sizeof(uint32_t));
        *(uint32_t*)(this) = x;
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `software`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `source`

```
     * @param destLen length of /dest/ array
     * @param src source uint32 array
     * @param srcLen length of /src/ array
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `special`

```

    // special exception pos value for optimization
    const static uint32_t SPECIAL_EXCEPTION_POS_FOR_SAME_VALUE_INLINE = 255;     // value store i...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `specific`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `src`

```
     * @param destLen length of /dest/ array
     * @param src source uint32 array
     * @param srcLen length of /src/ array
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `sstream`

```
#include <memory>
#include <sstream>

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `static`

```
public:
    const static uint32_t EXCEPTION_THRESHOLD_RATE = 10; // exception rate 10%
    const static uint32_t BLOCK_SIZE = 128;              // ato...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `static_cast`

```

    return static_cast<uint32_t>(r + 1);
}
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `std`

```

typedef std::shared_ptr<NewPForDeltaCompressor> NewPForDeltaCompressorPtr;

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `store`

```
    // special exception pos value for optimization
    const static uint32_t SPECIAL_EXCEPTION_POS_FOR_SAME_VALUE_INLINE = 255;     // value store in...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `struct`

```
namespace indexlib {
struct NewPForDeltaCompressorHeader {
    uint32_t isLastBlock       : 1;
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `switch`

```
    uint32_t value = exceptionIntRange;
    switch (firstExceptionPos) {
    case SPECIAL_EXCEPTION_POS_FOR_SAME_VALUE_INLINE: {
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)


## T

### `T`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `ToUint32`

```
    }
    inline uint32_t ToUint32() const { return *(const uint32_t*)(this); }
};
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `TransformToFrame`

```
    template <typename T>
    static size_t TransformToFrame(uint32_t* dest, size_t destLen, uint32_t frameBits,
                                     ...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `TransformToSpecialFrame`

```
    template <typename T>
    static size_t TransformToSpecialFrame(uint32_t* dest, size_t destLen, const T* code, size_t codeLen,
                   ...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `TryDecompressSpecialBlock`

```
    template <typename T>
    static bool TryDecompressSpecialBlock(T* dest, uint32_t dataNum, uint32_t firstExceptionPos,
                           ...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `template`

```
public:
    template <typename T>
    static size_t Decompress(T* dest, size_t destLen, const uint32_t* src, size_t srcLen);
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `the`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `this`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `true`

```
     * Check if this compressed block is the last block
     * @return true if it's last block, otherwise false
     */
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `typedef`

```
{
    typedef void (*pack_function)(uint32_t*, const T*, uint32_t n);
    static pack_function pack_func[33] = {
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `typename`

```
public:
    template <typename T>
    static size_t Decompress(T* dest, size_t destLen, const uint32_t* src, size_t srcLen);
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)


## U

### `Unless`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `uint16`

```
     * @param destLen length of /dest/ array
     * @param src source uint16 array
     * @param srcLen length of /src/ array
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `uint16_t`

```
     */
    size_t CompressInt16(uint32_t* dest, size_t destLen, const uint16_t* src, size_t srcLen,
                                            bool ...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `uint32`

```
struct NewPForDeltaCompressorHeader {
    uint32_t isLastBlock       : 1;
    uint32_t exceptionIntRange : 11;
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `uint32_t`

```
struct NewPForDeltaCompressorHeader {
    uint32_t isLastBlock       : 1;
    uint32_t exceptionIntRange : 11;
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `uint32x2_t`

```
    {
        uint32x2_t v = vdup_n_u32(value);
        r = 31 - __builtin_clz(vget_lane_u32(v, 1));
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `uint8`

```
     * @param destLen length of /dest/ array
     * @param src source uint8 array
     * @param srcLen length of /src/ array
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `uint8_t`

```
     */
    size_t CompressInt8(uint32_t* dest, size_t destLen, const uint8_t* src, size_t srcLen,
                                           bool ena...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unaligned_unpack`

```
#include "s9compressor.h"
#include "unaligned_unpack.h"
#include "unpack.h"
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `under`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `uninitialized`

```
    size_t j = 0;
    miss[0] = 0; // avoid warn miss[0] uninitialized
    for (size_t i = 0; i < srcLen; i++) {
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack`

```
#include "s9compressor.h"
#include "unaligned_unpack.h"
#include "unpack.h"
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_0`

```
    static unpack_function unpack_func[33] = {
        unpack_0<T>,  unpack_1<T>,  unpack_2<T>,  unpack_3<T>,  unpack_4<T>,  unpack_5<T>,  unpack_6<T>...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_1`

```
    static unpack_function unpack_func[33] = {
        unpack_0<T>,  unpack_1<T>,  unpack_2<T>,  unpack_3<T>,  unpack_4<T>,  unpack_5<T>,  unpack_6<T>...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_10`

```
        unpack_0<T>,  unpack_1<T>,  unpack_2<T>,  unpack_3<T>,  unpack_4<T>,  unpack_5<T>,  unpack_6<T>,
        unpack_7<T>,  unpack_8<T>,  unpack_9<...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_11`

```
        unpack_0<T>,  unpack_1<T>,  unpack_2<T>,  unpack_3<T>,  unpack_4<T>,  unpack_5<T>,  unpack_6<T>,
        unpack_7<T>,  unpack_8<T>,  unpack_9<...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_12`

```
        unpack_0<T>,  unpack_1<T>,  unpack_2<T>,  unpack_3<T>,  unpack_4<T>,  unpack_5<T>,  unpack_6<T>,
        unpack_7<T>,  unpack_8<T>,  unpack_9<...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_13`

```
        unpack_0<T>,  unpack_1<T>,  unpack_2<T>,  unpack_3<T>,  unpack_4<T>,  unpack_5<T>,  unpack_6<T>,
        unpack_7<T>,  unpack_8<T>,  unpack_9<...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_14`

```
        unpack_7<T>,  unpack_8<T>,  unpack_9<T>,  unpack_10<T>, unpack_11<T>, unpack_12<T>, unpack_13<T>,
        unpack_14<T>, unpack_15<T>, unpack_1...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_15`

```
        unpack_7<T>,  unpack_8<T>,  unpack_9<T>,  unpack_10<T>, unpack_11<T>, unpack_12<T>, unpack_13<T>,
        unpack_14<T>, unpack_15<T>, unpack_1...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_16`

```
        unpack_7<T>,  unpack_8<T>,  unpack_9<T>,  unpack_10<T>, unpack_11<T>, unpack_12<T>, unpack_13<T>,
        unpack_14<T>, unpack_15<T>, unpack_1...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_17`

```
        unpack_7<T>,  unpack_8<T>,  unpack_9<T>,  unpack_10<T>, unpack_11<T>, unpack_12<T>, unpack_13<T>,
        unpack_14<T>, unpack_15<T>, unpack_1...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_18`

```
        unpack_7<T>,  unpack_8<T>,  unpack_9<T>,  unpack_10<T>, unpack_11<T>, unpack_12<T>, unpack_13<T>,
        unpack_14<T>, unpack_15<T>, unpack_1...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_19`

```
        unpack_7<T>,  unpack_8<T>,  unpack_9<T>,  unpack_10<T>, unpack_11<T>, unpack_12<T>, unpack_13<T>,
        unpack_14<T>, unpack_15<T>, unpack_1...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_2`

```
    static unpack_function unpack_func[33] = {
        unpack_0<T>,  unpack_1<T>,  unpack_2<T>,  unpack_3<T>,  unpack_4<T>,  unpack_5<T>,  unpack_6<T>...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_20`

```
        unpack_7<T>,  unpack_8<T>,  unpack_9<T>,  unpack_10<T>, unpack_11<T>, unpack_12<T>, unpack_13<T>,
        unpack_14<T>, unpack_15<T>, unpack_1...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_21`

```
        unpack_14<T>, unpack_15<T>, unpack_16<T>, unpack_17<T>, unpack_18<T>, unpack_19<T>, unpack_20<T>,
        unpack_21<T>, unpack_22<T>, unpack_2...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_22`

```
        unpack_14<T>, unpack_15<T>, unpack_16<T>, unpack_17<T>, unpack_18<T>, unpack_19<T>, unpack_20<T>,
        unpack_21<T>, unpack_22<T>, unpack_2...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_23`

```
        unpack_14<T>, unpack_15<T>, unpack_16<T>, unpack_17<T>, unpack_18<T>, unpack_19<T>, unpack_20<T>,
        unpack_21<T>, unpack_22<T>, unpack_2...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_24`

```
        unpack_14<T>, unpack_15<T>, unpack_16<T>, unpack_17<T>, unpack_18<T>, unpack_19<T>, unpack_20<T>,
        unpack_21<T>, unpack_22<T>, unpack_2...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_25`

```
        unpack_14<T>, unpack_15<T>, unpack_16<T>, unpack_17<T>, unpack_18<T>, unpack_19<T>, unpack_20<T>,
        unpack_21<T>, unpack_22<T>, unpack_2...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_26`

```
        unpack_14<T>, unpack_15<T>, unpack_16<T>, unpack_17<T>, unpack_18<T>, unpack_19<T>, unpack_20<T>,
        unpack_21<T>, unpack_22<T>, unpack_2...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_27`

```
        unpack_14<T>, unpack_15<T>, unpack_16<T>, unpack_17<T>, unpack_18<T>, unpack_19<T>, unpack_20<T>,
        unpack_21<T>, unpack_22<T>, unpack_2...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_28`

```
        unpack_21<T>, unpack_22<T>, unpack_23<T>, unpack_24<T>, unpack_25<T>, unpack_26<T>, unpack_27<T>,
        unpack_28<T>, unpack_29<T>, unpack_3...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_29`

```
        unpack_21<T>, unpack_22<T>, unpack_23<T>, unpack_24<T>, unpack_25<T>, unpack_26<T>, unpack_27<T>,
        unpack_28<T>, unpack_29<T>, unpack_3...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_3`

```
    static unpack_function unpack_func[33] = {
        unpack_0<T>,  unpack_1<T>,  unpack_2<T>,  unpack_3<T>,  unpack_4<T>,  unpack_5<T>,  unpack_6<T>...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_30`

```
        unpack_21<T>, unpack_22<T>, unpack_23<T>, unpack_24<T>, unpack_25<T>, unpack_26<T>, unpack_27<T>,
        unpack_28<T>, unpack_29<T>, unpack_3...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_31`

```
        unpack_21<T>, unpack_22<T>, unpack_23<T>, unpack_24<T>, unpack_25<T>, unpack_26<T>, unpack_27<T>,
        unpack_28<T>, unpack_29<T>, unpack_3...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_32`

```
        unpack_21<T>, unpack_22<T>, unpack_23<T>, unpack_24<T>, unpack_25<T>, unpack_26<T>, unpack_27<T>,
        unpack_28<T>, unpack_29<T>, unpack_3...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_4`

```
    static unpack_function unpack_func[33] = {
        unpack_0<T>,  unpack_1<T>,  unpack_2<T>,  unpack_3<T>,  unpack_4<T>,  unpack_5<T>,  unpack_6<T>...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_5`

```
    static unpack_function unpack_func[33] = {
        unpack_0<T>,  unpack_1<T>,  unpack_2<T>,  unpack_3<T>,  unpack_4<T>,  unpack_5<T>,  unpack_6<T>...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_6`

```
    static unpack_function unpack_func[33] = {
        unpack_0<T>,  unpack_1<T>,  unpack_2<T>,  unpack_3<T>,  unpack_4<T>,  unpack_5<T>,  unpack_6<T>...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_7`

```
        unpack_0<T>,  unpack_1<T>,  unpack_2<T>,  unpack_3<T>,  unpack_4<T>,  unpack_5<T>,  unpack_6<T>,
        unpack_7<T>,  unpack_8<T>,  unpack_9<...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_8`

```
        unpack_0<T>,  unpack_1<T>,  unpack_2<T>,  unpack_3<T>,  unpack_4<T>,  unpack_5<T>,  unpack_6<T>,
        unpack_7<T>,  unpack_8<T>,  unpack_9<...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_9`

```
        unpack_0<T>,  unpack_1<T>,  unpack_2<T>,  unpack_3<T>,  unpack_4<T>,  unpack_5<T>,  unpack_6<T>,
        unpack_7<T>,  unpack_8<T>,  unpack_9<...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_func`

```

    typedef void (*unpack_function)(T*, const uint32_t*, uint32_t n);
    static unpack_function unpack_func[33] = {
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_function`

```

    typedef void (*unpack_function)(T*, const uint32_t*, uint32_t n);
    static unpack_function unpack_func[33] = {
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_sse_func`

```

    typedef void (*unpack_sse_function)(uint32_t*, const uint32_t*, uint32_t n);
    static unpack_sse_function unpack_sse_func[33] = {
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `unpack_sse_function`

```

    typedef void (*unpack_sse_function)(uint32_t*, const uint32_t*, uint32_t n);
    static unpack_sse_function unpack_sse_func[33] = {
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `upper`

```
    assert(j == numExceptions);
    // Loop 2: create offset and upper-bit value list for patch .
    uint32_t exceptionOffset[BLOCK_SIZE];
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `use`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)


## V

### `Version`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `val`

```

    // special exception pos value for optimization
    const static uint32_t SPECIAL_EXCEPTION_POS_FOR_SAME_VALUE_INLINE = 255;     // value store i...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `value`

```

    // special exception pos value for optimization
    const static uint32_t SPECIAL_EXCEPTION_POS_FOR_SAME_VALUE_INLINE = 255;     // value store i...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `vdup_n_u32`

```
    {
        uint32x2_t v = vdup_n_u32(value);
        r = 31 - __builtin_clz(vget_lane_u32(v, 1));
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `vget_lane_u32`

```
        uint32x2_t v = vdup_n_u32(value);
        r = 31 - __builtin_clz(vget_lane_u32(v, 1));

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `void`

```
    template <typename T>
    static void Pack(uint32_t* dest, const T* src, size_t srcLen, uint32_t frameBits);

```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)


## W

### `WARRANTIES`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `WITHOUT`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `warn`

```
    size_t j = 0;
    miss[0] = 0; // avoid warn miss[0] uninitialized
    for (size_t i = 0; i < srcLen; i++) {
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `while`

```
    bool isLastBlock = false;
    while (!isLastBlock) {
        totalDecodeSize +=
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `with`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `writing`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `www`

```
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)


## Y

### `You`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)

### `you`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](new_pfordelta_compressor_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
