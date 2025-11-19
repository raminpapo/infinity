# Keywords Index: NGT_CpuInfo_SimdType.h

**Source:** `src/common/simd/NGT_CpuInfo_SimdType.h`
**Total Keywords:** 155

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `apache`

```
//
//    http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `avx`

```
            case SimdTypeAVX:
                return __builtin_cpu_supports("avx") > 0;
                break;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `avx2`

```
            case SimdTypeAVX2:
                return __builtin_cpu_supports("avx2") > 0;
                break;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `avx5124fmaps`

```
            case SimdTypeAVX5124FMAPS:
                return __builtin_cpu_supports("avx5124fmaps") > 0;
                break;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `avx5124vnniw`

```
            case SimdTypeAVX5124VNNIW:
                return __builtin_cpu_supports("avx5124vnniw") > 0;
                break;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `avx512bw`

```
            case SimdTypeAVX512BW:
                return __builtin_cpu_supports("avx512bw") > 0;
                break;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `avx512cd`

```
            case SimdTypeAVX512CD:
                return __builtin_cpu_supports("avx512cd") > 0;
                break;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `avx512dq`

```
            case SimdTypeAVX512DQ:
                return __builtin_cpu_supports("avx512dq") > 0;
                break;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `avx512er`

```
            case SimdTypeAVX512ER:
                return __builtin_cpu_supports("avx512er") > 0;
                break;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `avx512f`

```
            case SimdTypeAVX512F:
                return __builtin_cpu_supports("avx512f") > 0;
                break;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `avx512ifma`

```
            case SimdTypeAVX512IFMA:
                return __builtin_cpu_supports("avx512ifma") > 0;
                break;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `avx512pf`

```
            case SimdTypeAVX512PF:
                return __builtin_cpu_supports("avx512pf") > 0;
                break;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `avx512vbmi`

```
            case SimdTypeAVX512VBMI:
                return __builtin_cpu_supports("avx512vbmi") > 0;
                break;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `avx512vbmi2`

```
            case SimdTypeAVX512VBMI2:
                return __builtin_cpu_supports("avx512vbmi2") > 0;
                break;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `avx512vl`

```
            case SimdTypeAVX512VL:
                return __builtin_cpu_supports("avx512vl") > 0;
                break;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `avx512vnni`

```
            case SimdTypeAVX512VNNI:
                return __builtin_cpu_supports("avx512vnni") > 0;
                break;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `avx512vpopcntdq`

```
            case SimdTypeAVX512VPOPCNTDQ:
                return __builtin_cpu_supports("avx512vpopcntdq") > 0;
                break;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `bool`

```
    };
    static bool is(SimdType type) {
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `break`

```
                return __builtin_cpu_supports("f16c") > 0;
                break;
#endif
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `Copyright`

```
//
// Copyright (C) 2015 Yahoo Japan Corporation
//
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `Corporation`

```
//
// Copyright (C) 2015 Yahoo Japan Corporation
//
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `CpuInfo`

```
namespace NGT {
class CpuInfo {
public:
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `case`

```
#if defined(__F16C__)
            case SimdTypeF16C:
                return __builtin_cpu_supports("f16c") > 0;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `char`

```
    static bool isAVX512BW() { return is(SimdTypeAVX512BW); }
    static std::vector<char const *> getSupportedSimdTypes() {
        static constexpr ...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `class`

```
namespace NGT {
class CpuInfo {
public:
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `codes`

```

// NOTOCE: This file includes codes modified from NGT v2.2.2, which is licensed under the Apache License, Version 2.0.
// NOTICE: For more informatio...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `com`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `const`

```
    static bool isAVX512BW() { return is(SimdTypeAVX512BW); }
    static std::vector<char const *> getSupportedSimdTypes() {
        static constexpr ...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `constexpr`

```
    static std::vector<char const *> getSupportedSimdTypes() {
        static constexpr char const *simdTypes[] = {"f16c",
                           ...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `correct`

```
        static constexpr int size = std::size(simdTypes);
        static_assert(size == SimdType::SimdTypeAVX512VNNI + 1, "The number of SIMD types is...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)


## D

### `default`

```
#endif
            default:
                break;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `defined`

```
    static bool is(SimdType type) {
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
        __builtin_cpu_init();
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `elif`

```
        return false;
#elif defined(__GNUC__) && defined(__aarch64__)
        // use simde SSE2
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `else`

```
        }
#else
#error "Unsupported platform."
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `enum`

```
public:
    enum SimdType {
        SimdTypeF16C,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `error`

```
#else
#error "Unsupported platform."
        return false;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)


## F

### `For`

```
// NOTOCE: This file includes codes modified from NGT v2.2.2, which is licensed under the Apache License, Version 2.0.
// NOTICE: For more information...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `f16c`

```
            case SimdTypeF16C:
                return __builtin_cpu_supports("f16c") > 0;
                break;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `false`

```
        }
        return false;
#elif defined(__GNUC__) && defined(__aarch64__)
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `from`

```

// NOTOCE: This file includes codes modified from NGT v2.2.2, which is licensed under the Apache License, Version 2.0.
// NOTICE: For more informatio...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)


## G

### `github`

```
// NOTOCE: This file includes codes modified from NGT v2.2.2, which is licensed under the Apache License, Version 2.0.
// NOTICE: For more information...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)


## H

### `http`

```
//
//    http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `https`

```
// NOTOCE: This file includes codes modified from NGT v2.2.2, which is licensed under the Apache License, Version 2.0.
// NOTICE: For more information...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)


## I

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `includes`

```

// NOTOCE: This file includes codes modified from NGT v2.2.2, which is licensed under the Apache License, Version 2.0.
// NOTICE: For more informatio...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `information`

```
// NOTOCE: This file includes codes modified from NGT v2.2.2, which is licensed under the Apache License, Version 2.0.
// NOTICE: For more information...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `int`

```
        // use simde SSE2
        // ref: simd_common_intrin_include.h
        switch (type) {
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)


## J

### `Japan`

```
//
// Copyright (C) 2015 Yahoo Japan Corporation
//
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)


## L

### `LICENSE`

```
//
//    http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `licensed`

```

// NOTOCE: This file includes codes modified from NGT v2.2.2, which is licensed under the Apache License, Version 2.0.
// NOTICE: For more informatio...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `licenses`

```
//
//    http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `modified`

```

// NOTOCE: This file includes codes modified from NGT v2.2.2, which is licensed under the Apache License, Version 2.0.
// NOTICE: For more informatio...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `more`

```
// NOTOCE: This file includes codes modified from NGT v2.2.2, which is licensed under the Apache License, Version 2.0.
// NOTICE: For more information...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)


## N

### `NGT`

```

// NOTOCE: This file includes codes modified from NGT v2.2.2, which is licensed under the Apache License, Version 2.0.
// NOTICE: For more informatio...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `NOTICE`

```
// NOTOCE: This file includes codes modified from NGT v2.2.2, which is licensed under the Apache License, Version 2.0.
// NOTICE: For more information...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `NOTOCE`

```

// NOTOCE: This file includes codes modified from NGT v2.2.2, which is licensed under the Apache License, Version 2.0.
// NOTICE: For more informatio...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `namespace`

```

namespace NGT {
class CpuInfo {
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `number`

```
        static constexpr int size = std::size(simdTypes);
        static_assert(size == SimdType::SimdTypeAVX512VNNI + 1, "The number of SIMD types is...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `org`

```
//
//    http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `platform`

```
#else
#error "Unsupported platform."
        return false;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `public`

```
class CpuInfo {
public:
    enum SimdType {
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `push_back`

```
            if (is(static_cast<SimdType>(i))) {
                types.push_back(simdTypes[i]);
            }
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)


## R

### `ref`

```
        // use simde SSE2
        // ref: simd_common_intrin_include.h
        switch (type) {
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `return`

```
            case SimdTypeF16C:
                return __builtin_cpu_supports("f16c") > 0;
                break;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)


## S

### `SIMD`

```
        static constexpr int size = std::size(simdTypes);
        static_assert(size == SimdType::SimdTypeAVX512VNNI + 1, "The number of SIMD types is...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `SSE2`

```
        SimdTypeF16C,
        SimdTypeSSE2,
        SimdTypeAVX,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `SimdType`

```
public:
    enum SimdType {
        SimdTypeF16C,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `SimdTypeAVX`

```
        SimdTypeSSE2,
        SimdTypeAVX,
        SimdTypeAVX2,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `SimdTypeAVX2`

```
        SimdTypeAVX,
        SimdTypeAVX2,
        SimdTypeAVX512F,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `SimdTypeAVX5124FMAPS`

```
        SimdTypeAVX5124VNNIW,
        SimdTypeAVX5124FMAPS,
        SimdTypeAVX512VPOPCNTDQ,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `SimdTypeAVX5124VNNIW`

```
        SimdTypeAVX512IFMA,
        SimdTypeAVX5124VNNIW,
        SimdTypeAVX5124FMAPS,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `SimdTypeAVX512BW`

```
        SimdTypeAVX512VL,
        SimdTypeAVX512BW,
        SimdTypeAVX512DQ,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `SimdTypeAVX512CD`

```
        SimdTypeAVX512DQ,
        SimdTypeAVX512CD,
        SimdTypeAVX512ER,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `SimdTypeAVX512DQ`

```
        SimdTypeAVX512BW,
        SimdTypeAVX512DQ,
        SimdTypeAVX512CD,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `SimdTypeAVX512ER`

```
        SimdTypeAVX512CD,
        SimdTypeAVX512ER,
        SimdTypeAVX512PF,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `SimdTypeAVX512F`

```
        SimdTypeAVX2,
        SimdTypeAVX512F,
        SimdTypeAVX512VL,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `SimdTypeAVX512IFMA`

```
        SimdTypeAVX512VBMI,
        SimdTypeAVX512IFMA,
        SimdTypeAVX5124VNNIW,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `SimdTypeAVX512PF`

```
        SimdTypeAVX512ER,
        SimdTypeAVX512PF,
        SimdTypeAVX512VBMI,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `SimdTypeAVX512VBMI`

```
        SimdTypeAVX512PF,
        SimdTypeAVX512VBMI,
        SimdTypeAVX512IFMA,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `SimdTypeAVX512VBMI2`

```
        SimdTypeAVX512VPOPCNTDQ,
        SimdTypeAVX512VBMI2,
        SimdTypeAVX512VNNI,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `SimdTypeAVX512VL`

```
        SimdTypeAVX512F,
        SimdTypeAVX512VL,
        SimdTypeAVX512BW,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `SimdTypeAVX512VNNI`

```
        SimdTypeAVX512VBMI2,
        SimdTypeAVX512VNNI,
    };
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `SimdTypeAVX512VPOPCNTDQ`

```
        SimdTypeAVX5124FMAPS,
        SimdTypeAVX512VPOPCNTDQ,
        SimdTypeAVX512VBMI2,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `SimdTypeF16C`

```
    enum SimdType {
        SimdTypeF16C,
        SimdTypeSSE2,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `SimdTypeSSE2`

```
        SimdTypeF16C,
        SimdTypeSSE2,
        SimdTypeAVX,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `simd_common_intrin_include`

```
        // use simde SSE2
        // ref: simd_common_intrin_include.h
        switch (type) {
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `simde`

```
#elif defined(__GNUC__) && defined(__aarch64__)
        // use simde SSE2
        // ref: simd_common_intrin_include.h
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `size`

```
                                                    "avx512vnni"};
        static constexpr int size = std::size(simdTypes);
        static_assert(siz...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `sse2`

```
            case SimdTypeSSE2:
                return __builtin_cpu_supports("sse2") > 0;
                break;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `static`

```
    };
    static bool is(SimdType type) {
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `static_assert`

```
        static constexpr int size = std::size(simdTypes);
        static_assert(size == SimdType::SimdTypeAVX512VNNI + 1, "The number of SIMD types is...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `static_cast`

```
        for (int i = 0; i < size; ++i) {
            if (is(static_cast<SimdType>(i))) {
                types.push_back(simdTypes[i]);
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `switch`

```
        __builtin_cpu_init();
        switch (type) {
#if defined(__F16C__)
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)


## T

### `The`

```
        static constexpr int size = std::size(simdTypes);
        static_assert(size == SimdType::SimdTypeAVX512VNNI + 1, "The number of SIMD types is...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `This`

```

// NOTOCE: This file includes codes modified from NGT v2.2.2, which is licensed under the Apache License, Version 2.0.
// NOTICE: For more informatio...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `true`

```
            case SimdTypeSSE2:
                return true;
            default:
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `type`

```
    };
    static bool is(SimdType type) {
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `types`

```
        static constexpr int size = std::size(simdTypes);
        static_assert(size == SimdType::SimdTypeAVX512VNNI + 1, "The number of SIMD types is...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `Unsupported`

```
#else
#error "Unsupported platform."
        return false;
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `vector`

```
    static bool isAVX512BW() { return is(SimdTypeAVX512BW); }
    static std::vector<char const *> getSupportedSimdTypes() {
        static constexpr ...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `which`

```

// NOTOCE: This file includes codes modified from NGT v2.2.2, which is licensed under the Apache License, Version 2.0.
// NOTICE: For more informatio...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `www`

```
//
//    http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)


## Y

### `Yahoo`

```
//
// Copyright (C) 2015 Yahoo Japan Corporation
//
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `yahoojapan`

```
// NOTOCE: This file includes codes modified from NGT v2.2.2, which is licensed under the Apache License, Version 2.0.
// NOTICE: For more information...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](NGT_CpuInfo_SimdType_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
