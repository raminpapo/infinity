# Keywords Index: simd_init_impl.cpp

**Source:** `src/common/simd/simd_init_impl.cpp`
**Total Keywords:** 217

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `BatchBM25AVX2`

```
    if (IsAVX2Supported()) {
        return &BatchBM25AVX2;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `BatchBM25FuncType`

```

BatchBM25FuncType GetBatchBM25FuncPtr() {
#if defined(__AVX2__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `BatchBM25Simple`

```
#endif
    return &BatchBM25Simple;
}
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `batch_bm25_simd_funcs`

```
import :search_top_1_sgemm;
import :batch_bm25_simd_funcs;

```

[↑ Back to docs](simd_init_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `CosineDistance_avx2`

```
    if (IsAVX2Supported()) {
        return &CosineDistance_avx2;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `CosineDistance_common`

```
#endif
    return &CosineDistance_common;
}
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)


## D

### `defined`

```
F32DistanceFuncType Get_HNSW_F32L2_16_ptr() {
#if defined(__AVX512F__)
    if (IsAVX512Supported()) {
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `distance_simd_functions`

```

import :distance_simd_functions;
import :hnsw_simd_func;
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `emvb_simd_funcs`

```
import :maxsim_simd_funcs;
import :emvb_simd_funcs;
import :search_top_1_sgemm;
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `endif`

```
    }
#endif
#ifdef __SSE2__
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)


## F

### `F32CosAVX`

```
    if (IsAVX512Supported()) {
        return &F32CosAVX512;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `F32CosAVX512`

```
    if (IsAVX512Supported()) {
        return &F32CosAVX512;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `F32CosAVX512Residual`

```
    if (IsAVX512Supported()) {
        return &F32CosAVX512Residual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `F32CosAVXResidual`

```
    if (IsAVX2Supported()) {
        return &F32CosAVXResidual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `F32CosBF`

```
#endif
    return &F32CosBF;
}
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `F32CosSSE`

```
    if (IsSSE2Supported()) {
        return &F32CosSSEResidual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `F32CosSSEResidual`

```
    if (IsSSE2Supported()) {
        return &F32CosSSEResidual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `F32DistanceFuncType`

```

F32DistanceFuncType GetL2DistanceFuncPtr() {
#ifdef __AVX2__
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `F32IPAVX`

```
    if (IsAVX512Supported()) {
        return &F32IPAVX512;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `F32IPAVX512`

```
    if (IsAVX512Supported()) {
        return &F32IPAVX512;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `F32IPAVX512Residual`

```
    if (IsAVX512Supported()) {
        return &F32IPAVX512Residual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `F32IPAVXResidual`

```
    if (IsAVX2Supported()) {
        return &F32IPAVXResidual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `F32IPBF`

```
#endif
    return &F32IPBF;
}
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `F32IPSSE`

```
    if (IsSSE2Supported()) {
        return &F32IPSSEResidual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `F32IPSSEResidual`

```
    if (IsSSE2Supported()) {
        return &F32IPSSEResidual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `F32L2AVX`

```
    if (IsAVX512Supported()) {
        return &F32L2AVX512;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `F32L2AVX512`

```
    if (IsAVX512Supported()) {
        return &F32L2AVX512;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `F32L2AVX512Residual`

```
    if (IsAVX512Supported()) {
        return &F32L2AVX512Residual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `F32L2AVXResidual`

```
    if (IsAVX2Supported()) {
        return &F32L2AVXResidual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `F32L2BF`

```
#endif
    return &F32L2BF;
}
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `F32L2SSE`

```
    if (IsSSE2Supported()) {
        return &F32L2SSEResidual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `F32L2SSEResidual`

```
    if (IsSSE2Supported()) {
        return &F32L2SSEResidual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `FilterScoresOutputIdsFuncType`

```

FilterScoresOutputIdsFuncType GetFilterScoresOutputIdsFuncPtr() {
#if defined(__AVX2__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `f32`

```
    if (IsAVX512Supported()) {
        return &maxsim_f32_bit_ip_avx512;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `filter_scores_output_ids_avx2`

```
    if (IsAVX2Supported()) {
        return &filter_scores_output_ids_avx2;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `filter_scores_output_ids_common`

```
#endif
    return &filter_scores_output_ids_common;
}
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)


## G

### `GetBatchBM25FuncPtr`

```

BatchBM25FuncType GetBatchBM25FuncPtr() {
#if defined(__AVX2__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `GetCosineDistanceFuncPtr`

```

F32DistanceFuncType GetCosineDistanceFuncPtr() {
#ifdef __AVX2__
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `GetFilterScoresOutputIdsFuncPtr`

```

FilterScoresOutputIdsFuncType GetFilterScoresOutputIdsFuncPtr() {
#if defined(__AVX2__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `GetHammingDistanceFuncPtr`

```

U8HammingDistanceFuncType GetHammingDistanceFuncPtr() {
#ifdef __AVX2__
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `GetIPDistanceFuncPtr`

```

F32DistanceFuncType GetIPDistanceFuncPtr() {
#ifdef __AVX2__
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `GetL2DistanceFuncPtr`

```

F32DistanceFuncType GetL2DistanceFuncPtr() {
#ifdef __AVX2__
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `GetMaxSimF32BitIPFuncPtr`

```

MaxSimF32BitIPFuncType GetMaxSimF32BitIPFuncPtr() {
#if defined(__AVX512F__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `GetMaxSimI32BitIPFuncPtr`

```

MaxSimI32BitIPFuncType GetMaxSimI32BitIPFuncPtr() {
#if defined(__AVX512F__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `GetMaxSimI64BitIPFuncPtr`

```

MaxSimI64BitIPFuncType GetMaxSimI64BitIPFuncPtr() {
#if defined(__AVX512F__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `GetSearchTop1WithDisF32U32FuncPtr`

```

SearchTop1WithDisF32U32FuncType GetSearchTop1WithDisF32U32FuncPtr() {
#if defined(__AVX2__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_F32Cos_16_ptr`

```

F32DistanceFuncType Get_HNSW_F32Cos_16_ptr() {
#if defined(__AVX512F__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_F32Cos_ptr`

```

F32DistanceFuncType Get_HNSW_F32Cos_ptr() {
#if defined(__AVX512F__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_F32IP_16_ptr`

```

F32DistanceFuncType Get_HNSW_F32IP_16_ptr() {
#if defined(__AVX512F__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_F32IP_ptr`

```

F32DistanceFuncType Get_HNSW_F32IP_ptr() {
#if defined(__AVX512F__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_F32L2_16_ptr`

```

F32DistanceFuncType Get_HNSW_F32L2_16_ptr() {
#if defined(__AVX512F__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_F32L2_ptr`

```

F32DistanceFuncType Get_HNSW_F32L2_ptr() {
#if defined(__AVX512F__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_I8Cos_ptr`

```

I8CosDistanceFuncType Get_HNSW_I8Cos_ptr() {
#if defined(__AVX512BW__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_I8IP_16_ptr`

```

I8DistanceFuncType Get_HNSW_I8IP_16_ptr() {
#if defined(__AVX512F__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_I8IP_32_ptr`

```

I8DistanceFuncType Get_HNSW_I8IP_32_ptr() {
#if defined(__AVX512F__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_I8IP_64_ptr`

```

I8DistanceFuncType Get_HNSW_I8IP_64_ptr() {
#if defined(__AVX512F__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_I8IP_ptr`

```

I8DistanceFuncType Get_HNSW_I8IP_ptr() {
#if defined(__AVX512F__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_I8L2_16_ptr`

```

I8DistanceFuncType Get_HNSW_I8L2_16_ptr() {
#if defined(__AVX512BW__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_I8L2_32_ptr`

```

I8DistanceFuncType Get_HNSW_I8L2_32_ptr() {
#if defined(__AVX512BW__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_I8L2_64_ptr`

```

I8DistanceFuncType Get_HNSW_I8L2_64_ptr() {
#if defined(__AVX512BW__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_I8L2_ptr`

```

I8DistanceFuncType Get_HNSW_I8L2_ptr() {
#if defined(__AVX512BW__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_U8Cos_ptr`

```

U8CosDistanceFuncType Get_HNSW_U8Cos_ptr() {
#if defined(__AVX512BW__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_U8IP_16_ptr`

```

U8DistanceFuncType Get_HNSW_U8IP_16_ptr() {
#if defined(__AVX512BW__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_U8IP_32_ptr`

```

U8DistanceFuncType Get_HNSW_U8IP_32_ptr() {
#if defined(__AVX512BW__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_U8IP_64_ptr`

```

U8DistanceFuncType Get_HNSW_U8IP_64_ptr() {
#if defined(__AVX512BW__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_U8IP_ptr`

```

U8DistanceFuncType Get_HNSW_U8IP_ptr() {
#if defined(__AVX512BW__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_U8L2_16_ptr`

```

U8DistanceFuncType Get_HNSW_U8L2_16_ptr() {
#if defined(__AVX512BW__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_U8L2_32_ptr`

```

U8DistanceFuncType Get_HNSW_U8L2_32_ptr() {
#if defined(__AVX512BW__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_U8L2_64_ptr`

```

U8DistanceFuncType Get_HNSW_U8L2_64_ptr() {
#if defined(__AVX512BW__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_HNSW_U8L2_ptr`

```

U8DistanceFuncType Get_HNSW_U8L2_ptr() {
#if defined(__AVX512BW__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_Rabitq_U8IP_16_ptr`

```

U8DistanceFuncType Get_Rabitq_U8IP_16_ptr() {
#if 0
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_Rabitq_U8IP_32_ptr`

```

U8DistanceFuncType Get_Rabitq_U8IP_32_ptr() {
#if 0
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_Rabitq_U8IP_64_ptr`

```

U8DistanceFuncType Get_Rabitq_U8IP_64_ptr() {
#if 0
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Get_Rabitq_U8IP_ptr`

```

U8DistanceFuncType Get_Rabitq_U8IP_ptr() {
#if 0
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)


## H

### `HammingDistance_avx2`

```
#ifdef __AVX2__
    return &HammingDistance_avx2;
#endif
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `HammingDistance_common`

```
#endif
    return &HammingDistance_common;
}
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `HammingDistance_sse2`

```
#ifdef __SSE2__
    return &HammingDistance_sse2;
#endif
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `hnsw_simd_func`

```
import :distance_simd_functions;
import :hnsw_simd_func;
import :maxsim_simd_funcs;
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)


## I

### `I8CosAVX2`

```
    if (IsAVX2Supported()) {
        return &I8CosAVX2;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `I8CosAVX512BW`

```
    if (IsAVX512BWSupported()) {
        return &I8CosAVX512BW;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `I8CosBF`

```
#endif
    return &I8CosBF;
}
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `I8CosDistanceFuncType`

```

I8CosDistanceFuncType Get_HNSW_I8Cos_ptr() {
#if defined(__AVX512BW__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `I8CosSSE2`

```
    if (IsSSE2Supported()) {
        return &I8CosSSE2;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `I8DistanceFuncType`

```

I8DistanceFuncType Get_HNSW_I8IP_64_ptr() {
#if defined(__AVX512F__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `I8IPAVX`

```
    if (IsAVX512Supported()) {
        return &I8IPAVX512;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `I8IPAVX512`

```
    if (IsAVX512Supported()) {
        return &I8IPAVX512;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `I8IPAVX512Residual`

```
    if (IsAVX512Supported()) {
        return &I8IPAVX512Residual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `I8IPAVXResidual`

```
    if (IsAVX2Supported()) {
        return &I8IPAVXResidual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `I8IPBF`

```
#endif
    return &I8IPBF;
}
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `I8IPSSE`

```
    if (IsSSE2Supported()) {
        return &I8IPSSE;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `I8IPSSEResidual`

```
    if (IsSSE2Supported()) {
        return &I8IPSSEResidual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `I8L2AVX2`

```
    if (IsAVX2Supported()) {
        return &I8L2AVX2;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `I8L2AVX2Residual`

```
    if (IsAVX2Supported()) {
        return &I8L2AVX2Residual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `I8L2AVX512BW`

```
    if (IsAVX512BWSupported()) {
        return &I8L2AVX512BW;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `I8L2AVX512BWResidual`

```
    if (IsAVX512BWSupported()) {
        return &I8L2AVX512BWResidual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `I8L2BF`

```
#endif
    return &I8L2BF;
}
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `I8L2SSE2`

```
    if (IsSSE2Supported()) {
        return &I8L2SSE2;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `I8L2SSE2Residual`

```
    if (IsSSE2Supported()) {
        return &I8L2SSE2Residual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `IPDistance_avx2`

```
    if (IsAVX2Supported()) {
        return &IPDistance_avx2;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `IPDistance_common`

```
#endif
    return &IPDistance_common;
}
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `IsAVX2Supported`

```
#ifdef __AVX2__
    if (IsAVX2Supported()) {
        return &L2Distance_avx2;
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `IsAVX512BWSupported`

```
#if defined(__AVX512BW__)
    if (IsAVX512BWSupported()) {
        return &I8L2AVX512BW;
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `IsAVX512Supported`

```
#if defined(__AVX512F__)
    if (IsAVX512Supported()) {
        return &F32L2AVX512;
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `IsSSE2Supported`

```
#ifdef __SSE2__
    if (IsSSE2Supported()) {
        return &F32L2SSEResidual;
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `ifdef`

```
F32DistanceFuncType GetL2DistanceFuncPtr() {
#ifdef __AVX2__
    if (IsAVX2Supported()) {
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `import`

```

import :distance_simd_functions;
import :hnsw_simd_func;
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:simd_init.impl;

```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:simd_init.impl;

```

[↑ Back to docs](simd_init_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)


## L

### `L2Distance_avx2`

```
    if (IsAVX2Supported()) {
        return &L2Distance_avx2;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `L2Distance_common`

```
#endif
    return &L2Distance_common;
}
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](simd_init_impl_cpp_docs.md)


## M

### `MaxSimF32BitIPFuncType`

```

MaxSimF32BitIPFuncType GetMaxSimF32BitIPFuncPtr() {
#if defined(__AVX512F__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `MaxSimI32BitIPFuncType`

```

MaxSimI32BitIPFuncType GetMaxSimI32BitIPFuncPtr() {
#if defined(__AVX512F__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `MaxSimI64BitIPFuncType`

```

MaxSimI64BitIPFuncType GetMaxSimI64BitIPFuncPtr() {
#if defined(__AVX512F__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `maxsim_f32_bit_ip_avx2`

```
    if (IsAVX2Supported()) {
        return &maxsim_f32_bit_ip_avx2;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `maxsim_f32_bit_ip_avx512`

```
    if (IsAVX512Supported()) {
        return &maxsim_f32_bit_ip_avx512;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `maxsim_f32_bit_ip_plain`

```
#endif
    return &maxsim_f32_bit_ip_plain;
}
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `maxsim_i32_bit_ip_avx2`

```
    if (IsAVX2Supported()) {
        return &maxsim_i32_bit_ip_avx2;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `maxsim_i32_bit_ip_avx512`

```
    if (IsAVX512Supported()) {
        return &maxsim_i32_bit_ip_avx512;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `maxsim_i32_bit_ip_plain`

```
#endif
    return &maxsim_i32_bit_ip_plain;
}
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `maxsim_i64_bit_ip_avx2`

```
    if (IsAVX2Supported()) {
        return &maxsim_i64_bit_ip_avx2;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `maxsim_i64_bit_ip_avx512`

```
    if (IsAVX512Supported()) {
        return &maxsim_i64_bit_ip_avx512;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `maxsim_i64_bit_ip_plain`

```
#endif
    return &maxsim_i64_bit_ip_plain;
}
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `maxsim_simd_funcs`

```
import :hnsw_simd_func;
import :maxsim_simd_funcs;
import :emvb_simd_funcs;
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `module`

```

module infinity_core:simd_init.impl;

```

[↑ Back to docs](simd_init_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `return`

```
    if (IsAVX2Supported()) {
        return &L2Distance_avx2;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)


## S

### `SearchTop1WithDisF32U32FuncType`

```

SearchTop1WithDisF32U32FuncType GetSearchTop1WithDisF32U32FuncPtr() {
#if defined(__AVX2__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `search_top_1_sgemm`

```
import :emvb_simd_funcs;
import :search_top_1_sgemm;
import :batch_bm25_simd_funcs;
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `search_top_1_simple_with_dis`

```
#endif
    return &search_top_1_simple_with_dis<f32, f32, u32, f32>;
}
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `search_top_1_with_dis_avx2`

```
    if (IsAVX2Supported()) {
        return &search_top_1_with_dis_avx2<u32>;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `search_top_1_with_dis_sse2`

```
    if (IsSSE2Supported()) {
        return &search_top_1_with_dis_sse2<u32>;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `simd_init`

```

module infinity_core:simd_init.impl;

```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)


## U

### `U8BinIPAVX2`

```
    if (IsAVX2Supported()) {
        return &U8BinIPAVX2;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8BinIPAVX2Residual`

```
    if (IsAVX2Supported()) {
        return &U8BinIPAVX2Residual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8BinIPAVX512BW`

```
    if (IsAVX512BWSupported()) {
        return &U8BinIPAVX512BW;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8BinIPAVX512BWResidual`

```
    if (IsAVX512BWSupported()) {
        return &U8BinIPAVX512BWResidual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8BinIPBF`

```
#endif
    return &U8BinIPBF;
}
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8BinIPSSE2`

```
    if (IsSSE2Supported()) {
        return &U8BinIPSSE2;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8BinIPSSE2Residual`

```
    if (IsSSE2Supported()) {
        return &U8BinIPSSE2Residual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8CosAVX2`

```
    if (IsAVX2Supported()) {
        return &U8CosAVX2;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8CosAVX512BW`

```
    if (IsAVX512BWSupported()) {
        return &U8CosAVX512BW;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8CosBF`

```
#endif
    return &U8CosBF;
}
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8CosDistanceFuncType`

```

U8CosDistanceFuncType Get_HNSW_U8Cos_ptr() {
#if defined(__AVX512BW__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8CosSSE2`

```
    if (IsSSE2Supported()) {
        return &U8CosSSE2;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8DistanceFuncType`

```

U8DistanceFuncType Get_HNSW_U8L2_64_ptr() {
#if defined(__AVX512BW__)
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8HammingDistanceFuncType`

```

U8HammingDistanceFuncType GetHammingDistanceFuncPtr() {
#ifdef __AVX2__
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8IPAVX2`

```
    if (IsAVX2Supported()) {
        return &U8IPAVX2;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8IPAVX2Residual`

```
    if (IsAVX2Supported()) {
        return &U8IPAVX2Residual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8IPAVX512BW`

```
    if (IsAVX512BWSupported()) {
        return &U8IPAVX512BW;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8IPAVX512BWResidual`

```
    if (IsAVX512BWSupported()) {
        return &U8IPAVX512BWResidual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8IPBF`

```
#endif
    return &U8IPBF;
}
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8IPSSE2`

```
    if (IsSSE2Supported()) {
        return &U8IPSSE2;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8IPSSE2Residual`

```
    if (IsSSE2Supported()) {
        return &U8IPSSE2Residual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8L2AVX2`

```
    if (IsAVX2Supported()) {
        return &U8L2AVX2;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8L2AVX2Residual`

```
    if (IsAVX2Supported()) {
        return &U8L2AVX2Residual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8L2AVX512BW`

```
    if (IsAVX512BWSupported()) {
        return &U8L2AVX512BW;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8L2AVX512BWResidual`

```
    if (IsAVX512BWSupported()) {
        return &U8L2AVX512BWResidual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8L2BF`

```
#endif
    return &U8L2BF;
}
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8L2SSE2`

```
    if (IsSSE2Supported()) {
        return &U8L2SSE2;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `U8L2SSE2Residual`

```
    if (IsSSE2Supported()) {
        return &U8L2SSE2Residual;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `u32`

```
    if (IsAVX2Supported()) {
        return &search_top_1_with_dis_avx2<u32>;
    }
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_init_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
