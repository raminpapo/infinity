# Keywords Index: embedding_type.h

**Source:** `src/parser/type/complex/embedding_type.h`
**Total Keywords:** 252

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_type_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_type_h_docs.md)

### `additional`

```
        // This is a simplified implementation that cannot determine the exact type and dimension
        // without additional context. In practice, ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_type_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_type_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_type_h_docs.md)

### `apply`

```
            if constexpr (std::is_same_v<T, float16_t> || std::is_same_v<T, bfloat16_t> || std::is_same_v<T, float> || std::is_same_v<T, double>) {
  ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `array`

```
        str.push_back('[');
        auto *array = reinterpret_cast<const uint8_t *>(embedding.ptr);
        for (size_t i = 0; i < dimension / 8; ++i)...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `arrow`

```

bool operator==(const EmbeddingDataType &type, const arrow::Type::type &arrow_type);

```

[↑ Back to docs](embedding_type_h_docs.md)

### `arrow_type`

```

bool operator==(const EmbeddingDataType &type, const arrow::Type::type &arrow_type);

```

[↑ Back to docs](embedding_type_h_docs.md)

### `auto`

```

constexpr auto to_underlying_val(EmbeddingDataType type) { return static_cast<std::underlying_type_t<EmbeddingDataType>>(type); }

```

[↑ Back to docs](embedding_type_h_docs.md)

### `avoid`

```
            } else {
                // Need to cast i8, u8 to int to avoid printing as character.
                using FormatIntType = std::conditio...
```

[↑ Back to docs](embedding_type_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `BF16`

```
            return EmbeddingDataType::kElemFloat16;
        } else if (sv == "BFLOAT16" || sv == "BF16") {
            return EmbeddingDataType::kElem...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `BFLOAT16`

```
            case EmbeddingDataType::kElemBFloat16:
                return "BFLOAT16";
            case EmbeddingDataType::kElemInvalid: {
```

[↑ Back to docs](embedding_type_h_docs.md)

### `BIT`

```
            case EmbeddingDataType::kElemBit:
                return "BIT";
            case EmbeddingDataType::kElemInt8:
```

[↑ Back to docs](embedding_type_h_docs.md)

### `Binary`

```
        // TODO:  This is for bitmap, and high-performance implementation is needed here.
        ParserAssert(dimension % 8 == 0, "Binary embedding d...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `BitmapEmbedding2StringInternal`

```
            case EmbeddingDataType::kElemBit:
                return BitmapEmbedding2StringInternal(embedding, dimension);
            case EmbeddingD...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `bfloat16`

```
#include "parser_assert.h"
#include "type/number/bfloat16.h"
#include "type/number/float16.h"
```

[↑ Back to docs](embedding_type_h_docs.md)

### `bfloat16_t`

```
template <>
inline EmbeddingDataType ToEmbeddingDataType<bfloat16_t>() {
    return EmbeddingDataType::kElemBFloat16;
```

[↑ Back to docs](embedding_type_h_docs.md)

### `bit`

```
    static inline std::string Embedding2StringInternal(const EmbeddingType &embedding, size_t dimension) {
        static_assert(!std::is_same_v<T, bo...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `bitmap`

```
    [[nodiscard]] static inline std::string BitmapEmbedding2StringInternal(const EmbeddingType &embedding, size_t dimension) {
        // TODO:  This ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `bool`

```

bool operator==(const EmbeddingDataType &type, const arrow::Type::type &arrow_type);

```

[↑ Back to docs](embedding_type_h_docs.md)

### `break`

```
                        CastFromDataType<uint8_t>(to, from_addr, to_addr);
                        break;
                    }
```

[↑ Back to docs](embedding_type_h_docs.md)

### `buffer`

```
                using FormatFloatType = std::conditional_t<std::is_same_v<T, double>, double, float>;
                char buffer[30];
               ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `byte`

```
        if (type == EmbeddingDataType::kElemBit) {
            size_t byte_count = (dimension + 7) >> 3;
            return byte_count;
```

[↑ Back to docs](embedding_type_h_docs.md)

### `byte_count`

```
        if (type == EmbeddingDataType::kElemBit) {
            size_t byte_count = (dimension + 7) >> 3;
            return byte_count;
```

[↑ Back to docs](embedding_type_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `Cast`

```

    std::shared_ptr<char[]> Cast(EmbeddingDataType from, EmbeddingDataType to, size_t dimension) const {
        size_t from_size = EmbeddingSize(fro...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `CastFromDataType`

```
                    case EmbeddingDataType::kElemUInt8: {
                        CastFromDataType<uint8_t>(to, from_addr, to_addr);
                 ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_type_h_docs.md)

### `cannot`

```
    [[nodiscard]] inline std::string ToString() const {
        // This is a simplified implementation that cannot determine the exact type and dimens...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `case`

```
        switch (type) {
            case EmbeddingDataType::kElemBit:
                return "BIT";
```

[↑ Back to docs](embedding_type_h_docs.md)

### `cast`

```

constexpr auto to_underlying_val(EmbeddingDataType type) { return static_cast<std::underlying_type_t<EmbeddingDataType>>(type); }

```

[↑ Back to docs](embedding_type_h_docs.md)

### `char`

```
public:
    char *ptr{};
    bool new_allocated_{};
```

[↑ Back to docs](embedding_type_h_docs.md)

### `character`

```
            } else {
                // Need to cast i8, u8 to int to avoid printing as character.
                using FormatIntType = std::conditio...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `class`

```

enum class EmbeddingDataType : int8_t {
    kElemBit,
```

[↑ Back to docs](embedding_type_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](embedding_type_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `conditional_t`

```
                // Need to cast float16, bfloat16 to float to apply std::to_chars.
                using FormatFloatType = std::conditional_t<std::is_...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `const`

```

bool operator==(const EmbeddingDataType &type, const arrow::Type::type &arrow_type);

```

[↑ Back to docs](embedding_type_h_docs.md)

### `constexpr`

```

constexpr auto to_underlying_val(EmbeddingDataType type) { return static_cast<std::underlying_type_t<EmbeddingDataType>>(type); }

```

[↑ Back to docs](embedding_type_h_docs.md)

### `context`

```
        // This is a simplified implementation that cannot determine the exact type and dimension
        // without additional context. In practice, ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_type_h_docs.md)


## D

### `DOUBLE`

```
            return EmbeddingDataType::kElemFloat;
        } else if (sv == "FLOAT64" || sv == "DOUBLE" || sv == "F64") {
            return EmbeddingD...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `data`

```
    [[nodiscard]] static inline size_t EmbeddingSize(EmbeddingDataType type, size_t dimension) {
        ParserAssert(type != EmbeddingDataType::kElem...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `default`

```

    inline EmbeddingType(const EmbeddingType &other) = default;

```

[↑ Back to docs](embedding_type_h_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](embedding_type_h_docs.md)

### `delete`

```

    EmbeddingType &operator=(const EmbeddingType &other) = delete;

```

[↑ Back to docs](embedding_type_h_docs.md)

### `determine`

```
    [[nodiscard]] inline std::string ToString() const {
        // This is a simplified implementation that cannot determine the exact type and dimens...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `dimension`

```

    void Own(EmbeddingDataType type, size_t dimension) {
        if (new_allocated_) {
```

[↑ Back to docs](embedding_type_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `double`

```
template <>
inline EmbeddingDataType ToEmbeddingDataType<double>() {
    return EmbeddingDataType::kElemDouble;
```

[↑ Back to docs](embedding_type_h_docs.md)


## E

### `EMBEDDING_DATA`

```
        }
        return "[EMBEDDING_DATA]";
    }
```

[↑ Back to docs](embedding_type_h_docs.md)

### `Embedding2String`

```

    [[nodiscard]] static inline std::string Embedding2String(const EmbeddingType &embedding, EmbeddingDataType type, size_t dimension) {
        swit...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `Embedding2StringInternal`

```
            case EmbeddingDataType::kElemBit:
                return BitmapEmbedding2StringInternal(embedding, dimension);
            case EmbeddingD...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `EmbeddingDataType`

```

enum class EmbeddingDataType : int8_t {
    kElemBit,
```

[↑ Back to docs](embedding_type_h_docs.md)

### `EmbeddingDataType2String`

```

    [[nodiscard]] static inline std::string EmbeddingDataType2String(EmbeddingDataType type) {
        switch (type) {
```

[↑ Back to docs](embedding_type_h_docs.md)

### `EmbeddingDataWidth`

```
public:
    static inline size_t EmbeddingDataWidth(EmbeddingDataType type_index) { return embedding_type_width[to_underlying_val(type_index)]; }

```

[↑ Back to docs](embedding_type_h_docs.md)

### `EmbeddingSize`

```
        }
        size_t mem_size = EmbeddingSize(type, dimension);
        char *new_ptr = new char[mem_size];
```

[↑ Back to docs](embedding_type_h_docs.md)

### `EmbeddingType`

```

struct EmbeddingType {
public:
```

[↑ Back to docs](embedding_type_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `else`

```
            return EmbeddingDataType::kElemBit;
        } else if (sv == "INT8" || sv == "I8") {
            return EmbeddingDataType::kElemInt8;
```

[↑ Back to docs](embedding_type_h_docs.md)

### `embedding`

```

    static size_t embedding_type_width[];

```

[↑ Back to docs](embedding_type_h_docs.md)

### `embedding_type_width`

```

    static size_t embedding_type_width[];

```

[↑ Back to docs](embedding_type_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](embedding_type_h_docs.md)

### `enum`

```

enum class EmbeddingDataType : int8_t {
    kElemBit,
```

[↑ Back to docs](embedding_type_h_docs.md)

### `exact`

```
    [[nodiscard]] inline std::string ToString() const {
        // This is a simplified implementation that cannot determine the exact type and dimens...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `explicit`

```
public:
    inline explicit EmbeddingType(char *&&from_ptr, bool new_alllocated) : ptr(from_ptr), new_allocated_(new_alllocated) { from_ptr = nullptr;...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_type_h_docs.md)


## F

### `F16`

```
            return EmbeddingDataType::kElemUInt8;
        } else if (sv == "FLOAT16" || sv == "F16") {
            return EmbeddingDataType::kElemFloa...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `F32`

```
            return EmbeddingDataType::kElemInt64;
        } else if (sv == "FLOAT32" || sv == "FLOAT" || sv == "F32") {
            return EmbeddingDa...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `F64`

```
            return EmbeddingDataType::kElemFloat;
        } else if (sv == "FLOAT64" || sv == "DOUBLE" || sv == "F64") {
            return EmbeddingD...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `FLOAT`

```
            case EmbeddingDataType::kElemFloat:
                return "FLOAT32";
            case EmbeddingDataType::kElemDouble:
```

[↑ Back to docs](embedding_type_h_docs.md)

### `FLOAT16`

```
            case EmbeddingDataType::kElemFloat16:
                return "FLOAT16";
            case EmbeddingDataType::kElemBFloat16:
```

[↑ Back to docs](embedding_type_h_docs.md)

### `FLOAT32`

```
            case EmbeddingDataType::kElemFloat:
                return "FLOAT32";
            case EmbeddingDataType::kElemDouble:
```

[↑ Back to docs](embedding_type_h_docs.md)

### `FLOAT64`

```
            case EmbeddingDataType::kElemDouble:
                return "FLOAT64";
            case EmbeddingDataType::kElemUInt8:
```

[↑ Back to docs](embedding_type_h_docs.md)

### `FormatFloatType`

```
                // Need to cast float16, bfloat16 to float to apply std::to_chars.
                using FormatFloatType = std::conditional_t<std::is_...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `FormatIntType`

```
                // Need to cast i8, u8 to int to avoid printing as character.
                using FormatIntType = std::conditional_t<(std::is_same_v...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `FromDataType`

```
                    case EmbeddingDataType::kElemUInt8: {
                        CastFromDataType<uint8_t>(to, from_addr, to_addr);
                 ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `fallthrough`

```
                    case EmbeddingDataType::kElemBit:
                        [[fallthrough]];
                    case EmbeddingDataType::kElemInt16:
```

[↑ Back to docs](embedding_type_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `float`

```
#include "parser_assert.h"
#include "type/number/bfloat16.h"
#include "type/number/float16.h"
```

[↑ Back to docs](embedding_type_h_docs.md)

### `float16`

```
#include "parser_assert.h"
#include "type/number/bfloat16.h"
#include "type/number/float16.h"
```

[↑ Back to docs](embedding_type_h_docs.md)

### `float16_t`

```
template <>
inline EmbeddingDataType ToEmbeddingDataType<float16_t>() {
    return EmbeddingDataType::kElemFloat16;
```

[↑ Back to docs](embedding_type_h_docs.md)

### `fmt`

```
                    case EmbeddingDataType::kElemInvalid: {
                        ParserError(fmt::format("Cast: Invalid embedding data type {}.", E...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `format`

```
                    case EmbeddingDataType::kElemInvalid: {
                        ParserError(fmt::format("Cast: Invalid embedding data type {}.", E...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `from`

```
public:
    inline explicit EmbeddingType(char *&&from_ptr, bool new_alllocated) : ptr(from_ptr), new_allocated_(new_alllocated) { from_ptr = nullptr;...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `from_addr`

```
            size_t to_width = EmbeddingDataWidth(to);
            char *from_addr = ptr;
            char *to_addr = to_buf.get();
```

[↑ Back to docs](embedding_type_h_docs.md)

### `from_ptr`

```
public:
    inline explicit EmbeddingType(char *&&from_ptr, bool new_alllocated) : ptr(from_ptr), new_allocated_(new_alllocated) { from_ptr = nullptr;...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `from_size`

```
    std::shared_ptr<char[]> Cast(EmbeddingDataType from, EmbeddingDataType to, size_t dimension) const {
        size_t from_size = EmbeddingSize(from...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `from_width`

```
        } else {
            size_t from_width = EmbeddingDataWidth(from);
            size_t to_width = EmbeddingDataWidth(to);
```

[↑ Back to docs](embedding_type_h_docs.md)

### `function`

```
    static inline std::string Embedding2StringInternal(const EmbeddingType &embedding, size_t dimension) {
        static_assert(!std::is_same_v<T, bo...
```

[↑ Back to docs](embedding_type_h_docs.md)


## G

### `get`

```
        if (from_size == to_size) {
            std::memcpy(to_buf.get(), ptr, from_size);
        } else {
```

[↑ Back to docs](embedding_type_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_type_h_docs.md)


## H

### `here`

```
    [[nodiscard]] static inline std::string BitmapEmbedding2StringInternal(const EmbeddingType &embedding, size_t dimension) {
        // TODO:  This ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `high`

```
    [[nodiscard]] static inline std::string BitmapEmbedding2StringInternal(const EmbeddingType &embedding, size_t dimension) {
        // TODO:  This ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_type_h_docs.md)


## I

### `I16`

```
            return EmbeddingDataType::kElemInt8;
        } else if (sv == "INT16" || sv == "I16") {
            return EmbeddingDataType::kElemInt16;
```

[↑ Back to docs](embedding_type_h_docs.md)

### `I32`

```
            return EmbeddingDataType::kElemInt16;
        } else if (sv == "INT32" || sv == "I32" || sv == "INT" || sv == "INTEGER") {
            ret...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `INT`

```
            case EmbeddingDataType::kElemInt8:
                return "INT8";
            case EmbeddingDataType::kElemInt16:
```

[↑ Back to docs](embedding_type_h_docs.md)

### `INT16`

```
            case EmbeddingDataType::kElemInt16:
                return "INT16";
            case EmbeddingDataType::kElemInt32:
```

[↑ Back to docs](embedding_type_h_docs.md)

### `INT32`

```
            case EmbeddingDataType::kElemInt32:
                return "INT32";
            case EmbeddingDataType::kElemInt64:
```

[↑ Back to docs](embedding_type_h_docs.md)

### `INT64`

```
            case EmbeddingDataType::kElemInt64:
                return "INT64";
            case EmbeddingDataType::kElemFloat:
```

[↑ Back to docs](embedding_type_h_docs.md)

### `INT8`

```
            case EmbeddingDataType::kElemInt8:
                return "INT8";
            case EmbeddingDataType::kElemInt16:
```

[↑ Back to docs](embedding_type_h_docs.md)

### `INTEGER`

```
            return EmbeddingDataType::kElemInt16;
        } else if (sv == "INT32" || sv == "I32" || sv == "INT" || sv == "INTEGER") {
            ret...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_type_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_type_h_docs.md)

### `Init`

```

    void Init(const void *ptr, size_t size);

```

[↑ Back to docs](embedding_type_h_docs.md)

### `Invalid`

```
    kElemBFloat16,
    kElemInvalid,
};
```

[↑ Back to docs](embedding_type_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](embedding_type_h_docs.md)

### `implementation`

```
    [[nodiscard]] static inline std::string BitmapEmbedding2StringInternal(const EmbeddingType &embedding, size_t dimension) {
        // TODO:  This ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](embedding_type_h_docs.md)

### `include`

```

#include "parser_assert.h"
#include "type/number/bfloat16.h"
```

[↑ Back to docs](embedding_type_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](embedding_type_h_docs.md)

### `inline`

```
template <typename T>
inline EmbeddingDataType ToEmbeddingDataType() {
    return EmbeddingDataType::kElemInvalid;
```

[↑ Back to docs](embedding_type_h_docs.md)

### `int`

```

enum class EmbeddingDataType : int8_t {
    kElemBit,
```

[↑ Back to docs](embedding_type_h_docs.md)

### `int16_t`

```
template <>
inline EmbeddingDataType ToEmbeddingDataType<int16_t>() {
    return EmbeddingDataType::kElemInt16;
```

[↑ Back to docs](embedding_type_h_docs.md)

### `int32_t`

```
template <>
inline EmbeddingDataType ToEmbeddingDataType<int32_t>() {
    return EmbeddingDataType::kElemInt32;
```

[↑ Back to docs](embedding_type_h_docs.md)

### `int64_t`

```
template <>
inline EmbeddingDataType ToEmbeddingDataType<int64_t>() {
    return EmbeddingDataType::kElemInt64;
```

[↑ Back to docs](embedding_type_h_docs.md)

### `int8_t`

```

enum class EmbeddingDataType : int8_t {
    kElemBit,
```

[↑ Back to docs](embedding_type_h_docs.md)

### `is_same_v`

```
    static inline std::string Embedding2StringInternal(const EmbeddingType &embedding, size_t dimension) {
        static_assert(!std::is_same_v<T, bo...
```

[↑ Back to docs](embedding_type_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_type_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_type_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_type_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_type_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_type_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_type_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](embedding_type_h_docs.md)


## M

### `make_shared`

```
        size_t to_size = EmbeddingSize(to, dimension);
        std::shared_ptr<char[]> to_buf = std::make_shared<char[]>(to_size);
        if (from_si...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `mem_size`

```
        }
        size_t mem_size = EmbeddingSize(type, dimension);
        char *new_ptr = new char[mem_size];
```

[↑ Back to docs](embedding_type_h_docs.md)

### `member`

```
        // without additional context. In practice, you would need to pass the EmbeddingDataType
        // and dimension as parameters or store them ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `memcmp`

```
    bool Eq(const EmbeddingType &other, EmbeddingDataType type, size_t dimension) const {
        return std::memcmp(ptr, other.ptr, EmbeddingSize(typ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `memcpy`

```
        char *new_ptr = new char[mem_size];
        std::memcpy(new_ptr, ptr, mem_size);
        ptr = new_ptr;
```

[↑ Back to docs](embedding_type_h_docs.md)

### `move`

```
        ss << ']';
        return std::move(ss).str();
    }
```

[↑ Back to docs](embedding_type_h_docs.md)


## N

### `NULL`

```
        if (ptr == nullptr) {
            return "NULL";
        }
```

[↑ Back to docs](embedding_type_h_docs.md)

### `Need`

```
            if constexpr (std::is_same_v<T, float16_t> || std::is_same_v<T, bfloat16_t> || std::is_same_v<T, float> || std::is_same_v<T, double>) {
  ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](embedding_type_h_docs.md)

### `need`

```
    [[nodiscard]] static inline std::string BitmapEmbedding2StringInternal(const EmbeddingType &embedding, size_t dimension) {
        // TODO:  This ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `needed`

```
    [[nodiscard]] static inline std::string BitmapEmbedding2StringInternal(const EmbeddingType &embedding, size_t dimension) {
        // TODO:  This ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `new`

```
    char *ptr{};
    bool new_allocated_{};

```

[↑ Back to docs](embedding_type_h_docs.md)

### `new_alllocated`

```
public:
    inline explicit EmbeddingType(char *&&from_ptr, bool new_alllocated) : ptr(from_ptr), new_allocated_(new_alllocated) { from_ptr = nullptr;...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `new_allocated_`

```
    char *ptr{};
    bool new_allocated_{};

```

[↑ Back to docs](embedding_type_h_docs.md)

### `new_ptr`

```
        size_t mem_size = EmbeddingSize(type, dimension);
        char *new_ptr = new char[mem_size];
        std::memcpy(new_ptr, ptr, mem_size);
```

[↑ Back to docs](embedding_type_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] static inline size_t EmbeddingSize(EmbeddingDataType type, size_t dimension) {
        ParserAssert(type != EmbeddingDataType::kEle...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `noexcept`

```

    inline EmbeddingType(EmbeddingType &&other) noexcept : new_allocated_(other.new_allocated_) {
        this->ptr = other.ptr;
```

[↑ Back to docs](embedding_type_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `nullptr`

```
public:
    inline explicit EmbeddingType(char *&&from_ptr, bool new_alllocated) : ptr(from_ptr), new_allocated_(new_alllocated) { from_ptr = nullptr;...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `number`

```
#include "parser_assert.h"
#include "type/number/bfloat16.h"
#include "type/number/float16.h"
```

[↑ Back to docs](embedding_type_h_docs.md)


## O

### `Own`

```

    void Own(EmbeddingDataType type, size_t dimension) {
        if (new_allocated_) {
```

[↑ Back to docs](embedding_type_h_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_type_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](embedding_type_h_docs.md)

### `operator`

```

bool operator==(const EmbeddingDataType &type, const arrow::Type::type &arrow_type);

```

[↑ Back to docs](embedding_type_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_type_h_docs.md)

### `other`

```

    inline EmbeddingType(const EmbeddingType &other) = default;

```

[↑ Back to docs](embedding_type_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](embedding_type_h_docs.md)

### `PARESER_USE_THIRD_PARTY_MODULE`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](embedding_type_h_docs.md)

### `ParserAssert`

```
    [[nodiscard]] static inline size_t EmbeddingSize(EmbeddingDataType type, size_t dimension) {
        ParserAssert(type != EmbeddingDataType::kElem...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `ParserError`

```
            case EmbeddingDataType::kElemInvalid: {
                ParserError("Unexpected embedding type");
            }
```

[↑ Back to docs](embedding_type_h_docs.md)

### `parameters`

```
        // without additional context. In practice, you would need to pass the EmbeddingDataType
        // and dimension as parameters or store them ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `parser_assert`

```

#include "parser_assert.h"
#include "type/number/bfloat16.h"
```

[↑ Back to docs](embedding_type_h_docs.md)

### `pass`

```
        // This is a simplified implementation that cannot determine the exact type and dimension
        // without additional context. In practice, ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `performance`

```
    [[nodiscard]] static inline std::string BitmapEmbedding2StringInternal(const EmbeddingType &embedding, size_t dimension) {
        // TODO:  This ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `practice`

```
        // This is a simplified implementation that cannot determine the exact type and dimension
        // without additional context. In practice, ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](embedding_type_h_docs.md)

### `printing`

```
            } else {
                // Need to cast i8, u8 to int to avoid printing as character.
                using FormatIntType = std::conditio...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `private`

```

private:
    template <typename T>
```

[↑ Back to docs](embedding_type_h_docs.md)

### `ptr`

```
public:
    char *ptr{};
    bool new_allocated_{};
```

[↑ Back to docs](embedding_type_h_docs.md)

### `public`

```
struct EmbeddingType {
public:
    char *ptr{};
```

[↑ Back to docs](embedding_type_h_docs.md)

### `push_back`

```
        str.reserve(2 * dimension + 2);
        str.push_back('[');
        auto *array = reinterpret_cast<const uint8_t *>(embedding.ptr);
```

[↑ Back to docs](embedding_type_h_docs.md)


## R

### `Reset`

```
        if (ptr != nullptr) {
            Reset();
        }
```

[↑ Back to docs](embedding_type_h_docs.md)

### `reinterpret_cast`

```
        static_assert(!std::is_same_v<T, bool>, "bit embedding is not supported in this function.");
        auto *val_ptr = reinterpret_cast<T *>(emb...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_type_h_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_type_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_type_h_docs.md)

### `return`

```

constexpr auto to_underlying_val(EmbeddingDataType type) { return static_cast<std::underlying_type_t<EmbeddingDataType>>(type); }

```

[↑ Back to docs](embedding_type_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_type_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `SetNull`

```

    inline void SetNull() { ptr = nullptr; }

```

[↑ Back to docs](embedding_type_h_docs.md)

### `String2EmbeddingDataType`

```

    static EmbeddingDataType String2EmbeddingDataType(std::string_view sv) {
        if (sv == "BIT") {
```

[↑ Back to docs](embedding_type_h_docs.md)

### `shared_ptr`

```

    std::shared_ptr<char[]> Cast(EmbeddingDataType from, EmbeddingDataType to, size_t dimension) const {
        size_t from_size = EmbeddingSize(fro...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `should`

```
        // TODO:  This is for bitmap, and high-performance implementation is needed here.
        ParserAssert(dimension % 8 == 0, "Binary embedding d...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `simplified`

```
    [[nodiscard]] inline std::string ToString() const {
        // This is a simplified implementation that cannot determine the exact type and dimens...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `size`

```

    static size_t embedding_type_width[];

```

[↑ Back to docs](embedding_type_h_docs.md)

### `size_t`

```

    static size_t embedding_type_width[];

```

[↑ Back to docs](embedding_type_h_docs.md)

### `sizeof`

```
                char buffer[30];
                auto [ptr, ec] = std::to_chars(buffer, buffer + sizeof(buffer), static_cast<FormatFloatType>(val_ptr[...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_type_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `static`

```

constexpr auto to_underlying_val(EmbeddingDataType type) { return static_cast<std::underlying_type_t<EmbeddingDataType>>(type); }

```

[↑ Back to docs](embedding_type_h_docs.md)

### `static_assert`

```
    static inline std::string Embedding2StringInternal(const EmbeddingType &embedding, size_t dimension) {
        static_assert(!std::is_same_v<T, bo...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `static_cast`

```

constexpr auto to_underlying_val(EmbeddingDataType type) { return static_cast<std::underlying_type_t<EmbeddingDataType>>(type); }

```

[↑ Back to docs](embedding_type_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](embedding_type_h_docs.md)

### `store`

```
        // without additional context. In practice, you would need to pass the EmbeddingDataType
        // and dimension as parameters or store them ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `string`

```

    [[nodiscard]] static inline std::string EmbeddingDataType2String(EmbeddingDataType type) {
        switch (type) {
```

[↑ Back to docs](embedding_type_h_docs.md)

### `string_view`

```

    static EmbeddingDataType String2EmbeddingDataType(std::string_view sv) {
        if (sv == "BIT") {
```

[↑ Back to docs](embedding_type_h_docs.md)

### `stringstream`

```
        auto *val_ptr = reinterpret_cast<T *>(embedding.ptr);
        std::stringstream ss;
        ss << '[';
```

[↑ Back to docs](embedding_type_h_docs.md)

### `struct`

```

struct EmbeddingType {
public:
```

[↑ Back to docs](embedding_type_h_docs.md)

### `supported`

```
    static inline std::string Embedding2StringInternal(const EmbeddingType &embedding, size_t dimension) {
        static_assert(!std::is_same_v<T, bo...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `switch`

```
    [[nodiscard]] static inline std::string EmbeddingDataType2String(EmbeddingDataType type) {
        switch (type) {
            case EmbeddingDataT...
```

[↑ Back to docs](embedding_type_h_docs.md)


## T

### `TODO`

```
    [[nodiscard]] static inline std::string BitmapEmbedding2StringInternal(const EmbeddingType &embedding, size_t dimension) {
        // TODO:  This ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `This`

```
    [[nodiscard]] static inline std::string BitmapEmbedding2StringInternal(const EmbeddingType &embedding, size_t dimension) {
        // TODO:  This ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `ToEmbeddingDataType`

```
template <typename T>
inline EmbeddingDataType ToEmbeddingDataType() {
    return EmbeddingDataType::kElemInvalid;
```

[↑ Back to docs](embedding_type_h_docs.md)

### `ToString`

```

    [[nodiscard]] inline std::string ToString() const {
        // This is a simplified implementation that cannot determine the exact type and dimen...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `Type`

```

enum class EmbeddingDataType : int8_t {
    kElemBit,
```

[↑ Back to docs](embedding_type_h_docs.md)

### `template`

```

template <typename T>
inline EmbeddingDataType ToEmbeddingDataType() {
```

[↑ Back to docs](embedding_type_h_docs.md)

### `that`

```
    [[nodiscard]] inline std::string ToString() const {
        // This is a simplified implementation that cannot determine the exact type and dimens...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_type_h_docs.md)

### `them`

```
        // without additional context. In practice, you would need to pass the EmbeddingDataType
        // and dimension as parameters or store them ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `third_party`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](embedding_type_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `times`

```
        // TODO:  This is for bitmap, and high-performance implementation is needed here.
        ParserAssert(dimension % 8 == 0, "Binary embedding d...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `to_addr`

```
            char *from_addr = ptr;
            char *to_addr = to_buf.get();
            for (size_t i = 0; i < dimension; ++i) {
```

[↑ Back to docs](embedding_type_h_docs.md)

### `to_buf`

```
        size_t to_size = EmbeddingSize(to, dimension);
        std::shared_ptr<char[]> to_buf = std::make_shared<char[]>(to_size);
        if (from_si...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `to_chars`

```
            if constexpr (std::is_same_v<T, float16_t> || std::is_same_v<T, bfloat16_t> || std::is_same_v<T, float> || std::is_same_v<T, double>) {
  ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `to_size`

```
        size_t from_size = EmbeddingSize(from, dimension);
        size_t to_size = EmbeddingSize(to, dimension);
        std::shared_ptr<char[]> to_b...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `to_underlying_val`

```

constexpr auto to_underlying_val(EmbeddingDataType type) { return static_cast<std::underlying_type_t<EmbeddingDataType>>(type); }

```

[↑ Back to docs](embedding_type_h_docs.md)

### `to_width`

```
            size_t from_width = EmbeddingDataWidth(from);
            size_t to_width = EmbeddingDataWidth(to);
            char *from_addr = ptr;
```

[↑ Back to docs](embedding_type_h_docs.md)

### `true`

```
        ptr = new_ptr;
        new_allocated_ = true;
    }
```

[↑ Back to docs](embedding_type_h_docs.md)

### `type`

```
#include "parser_assert.h"
#include "type/number/bfloat16.h"
#include "type/number/float16.h"
```

[↑ Back to docs](embedding_type_h_docs.md)

### `type_index`

```
public:
    static inline size_t EmbeddingDataWidth(EmbeddingDataType type_index) { return embedding_type_width[to_underlying_val(type_index)]; }

```

[↑ Back to docs](embedding_type_h_docs.md)

### `typename`

```

template <typename T>
inline EmbeddingDataType ToEmbeddingDataType() {
```

[↑ Back to docs](embedding_type_h_docs.md)


## U

### `UINT8`

```
            case EmbeddingDataType::kElemUInt8:
                return "UINT8";
            case EmbeddingDataType::kElemFloat16:
```

[↑ Back to docs](embedding_type_h_docs.md)

### `Unexpected`

```
            case EmbeddingDataType::kElemInvalid: {
                ParserError("Unexpected embedding type");
            }
```

[↑ Back to docs](embedding_type_h_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_type_h_docs.md)

### `uint8_t`

```
template <>
inline EmbeddingDataType ToEmbeddingDataType<uint8_t>() {
    return EmbeddingDataType::kElemUInt8;
```

[↑ Back to docs](embedding_type_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_type_h_docs.md)

### `underlying_type_t`

```

constexpr auto to_underlying_val(EmbeddingDataType type) { return static_cast<std::underlying_type_t<EmbeddingDataType>>(type); }

```

[↑ Back to docs](embedding_type_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `using`

```
                // Need to cast float16, bfloat16 to float to apply std::to_chars.
                using FormatFloatType = std::conditional_t<std::is_...
```

[↑ Back to docs](embedding_type_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_type_h_docs.md)

### `val_ptr`

```
        static_assert(!std::is_same_v<T, bool>, "bit embedding is not supported in this function.");
        auto *val_ptr = reinterpret_cast<T *>(emb...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `variables`

```
        // without additional context. In practice, you would need to pass the EmbeddingDataType
        // and dimension as parameters or store them ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `void`

```

    void Own(EmbeddingDataType type, size_t dimension) {
        if (new_allocated_) {
```

[↑ Back to docs](embedding_type_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `without`

```
        // This is a simplified implementation that cannot determine the exact type and dimension
        // without additional context. In practice, ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `would`

```
        // This is a simplified implementation that cannot determine the exact type and dimension
        // without additional context. In practice, ...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `write`

```
                auto [ptr, ec] = std::to_chars(buffer, buffer + sizeof(buffer), static_cast<FormatFloatType>(val_ptr[i]));
                ss.write(st...
```

[↑ Back to docs](embedding_type_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_type_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_type_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_type_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_type_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
