# Keywords Index: simd_init_h.cpp

**Source:** `src/common/simd/simd_init_h.cpp`
**Total Keywords:** 85

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](simd_init_h_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `bool`

```
    std::vector<char const *> types_strs_ = NGT::CpuInfo::getSupportedSimdTypes();
    bool is_f16c_ = NGT::CpuInfo::isF16C();
    bool is_sse2_ = NGT...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `CpuInfo`

```
#include "simd_init_h.h"
#include "NGT_CpuInfo_SimdType.h"

```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `char`

```
struct SupportedSimdTypes {
    std::vector<char const *> types_strs_ = NGT::CpuInfo::getSupportedSimdTypes();
    bool is_f16c_ = NGT::CpuInfo::isF16...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `const`

```
struct SupportedSimdTypes {
    std::vector<char const *> types_strs_ = NGT::CpuInfo::getSupportedSimdTypes();
    bool is_f16c_ = NGT::CpuInfo::isF16...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](simd_init_h_cpp_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)


## G

### `GetSupportedSimdTypes`

```

const SupportedSimdTypes &GetSupportedSimdTypes() {
    static SupportedSimdTypes supported_simd_types;
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `GetSupportedSimdTypesList`

```

const std::vector<char const *> &GetSupportedSimdTypesList() { return GetSupportedSimdTypes().types_strs_; }

```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](simd_init_h_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `IsAVX2Supported`

```

bool IsAVX2Supported() { return GetSupportedSimdTypes().is_avx2_; }

```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `IsAVX512BWSupported`

```

bool IsAVX512BWSupported() { return GetSupportedSimdTypes().is_avx512bw_; }

```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `IsAVX512Supported`

```

bool IsAVX512Supported() { return GetSupportedSimdTypes().is_avx512_; }

```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `IsF16CSupported`

```

bool IsF16CSupported() { return GetSupportedSimdTypes().is_f16c_; }

```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `IsSSE2Supported`

```

bool IsSSE2Supported() { return GetSupportedSimdTypes().is_sse2_; }

```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `include`

```

#include "simd_init_h.h"
#include "NGT_CpuInfo_SimdType.h"
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `is_avx2_`

```
    bool is_sse2_ = NGT::CpuInfo::isSSE2();
    bool is_avx2_ = NGT::CpuInfo::isAVX2();
    bool is_avx512_ = NGT::CpuInfo::isAVX512();
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `is_avx512_`

```
    bool is_avx2_ = NGT::CpuInfo::isAVX2();
    bool is_avx512_ = NGT::CpuInfo::isAVX512();
    bool is_avx512bw_ = NGT::CpuInfo::isAVX512BW();
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `is_avx512bw_`

```
    bool is_avx512_ = NGT::CpuInfo::isAVX512();
    bool is_avx512bw_ = NGT::CpuInfo::isAVX512BW();
};
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `is_f16c_`

```
    std::vector<char const *> types_strs_ = NGT::CpuInfo::getSupportedSimdTypes();
    bool is_f16c_ = NGT::CpuInfo::isF16C();
    bool is_sse2_ = NGT...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `is_sse2_`

```
    bool is_f16c_ = NGT::CpuInfo::isF16C();
    bool is_sse2_ = NGT::CpuInfo::isSSE2();
    bool is_avx2_ = NGT::CpuInfo::isAVX2();
```

[↑ Back to docs](simd_init_h_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](simd_init_h_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)


## N

### `NGT`

```
#include "simd_init_h.h"
#include "NGT_CpuInfo_SimdType.h"

```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `NGT_CpuInfo_SimdType`

```
#include "simd_init_h.h"
#include "NGT_CpuInfo_SimdType.h"

```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](simd_init_h_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `return`

```
    static SupportedSimdTypes supported_simd_types;
    return supported_simd_types;
}
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](simd_init_h_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `SupportedSimdTypes`

```

struct SupportedSimdTypes {
    std::vector<char const *> types_strs_ = NGT::CpuInfo::getSupportedSimdTypes();
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `simd_init_h`

```

#include "simd_init_h.h"
#include "NGT_CpuInfo_SimdType.h"
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `static`

```
const SupportedSimdTypes &GetSupportedSimdTypes() {
    static SupportedSimdTypes supported_simd_types;
    return supported_simd_types;
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `std`

```
struct SupportedSimdTypes {
    std::vector<char const *> types_strs_ = NGT::CpuInfo::getSupportedSimdTypes();
    bool is_f16c_ = NGT::CpuInfo::isF16...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `struct`

```

struct SupportedSimdTypes {
    std::vector<char const *> types_strs_ = NGT::CpuInfo::getSupportedSimdTypes();
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `supported_simd_types`

```
const SupportedSimdTypes &GetSupportedSimdTypes() {
    static SupportedSimdTypes supported_simd_types;
    return supported_simd_types;
```

[↑ Back to docs](simd_init_h_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `types_strs_`

```
struct SupportedSimdTypes {
    std::vector<char const *> types_strs_ = NGT::CpuInfo::getSupportedSimdTypes();
    bool is_f16c_ = NGT::CpuInfo::isF16...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `vector`

```
struct SupportedSimdTypes {
    std::vector<char const *> types_strs_ = NGT::CpuInfo::getSupportedSimdTypes();
    bool is_f16c_ = NGT::CpuInfo::isF16...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](simd_init_h_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](simd_init_h_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_init_h_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
