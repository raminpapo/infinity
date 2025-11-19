# Keywords Index: fastpfor_impl.cpp

**Source:** `src/storage/common/fastpfor_impl.cpp`
**Total Keywords:** 117

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `ApplyDelta`

```
// template <FastPForCodec Codec>
// void FastPForWrapper<Codec>::ApplyDelta(u32 *src, size_t count) {
//     using namespace FastPForLib;
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `auto`

```
u32 FastPForWrapper<Codec>::Compress(const u32 *src, u32 count, u32 *dest, size_t &outsize) const {
    auto &codec = this->impl_->codec;
    codec.en...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `Codec`

```
template <>
struct FastPForWrapper<FastPForCodec::SIMDFastPFor>::Impl {
    // FastPFor128
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `CompositeCodec`

```
    // FastPFor128
    // FastPForLib::CompositeCodec<FastPForLib::SIMDFastPFor<4>, FastPForLib::VariableByte> codec;
    // FastPFor256
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `Compress`

```
template <FastPForCodec Codec>
u32 FastPForWrapper<Codec>::Compress(const u32 *src, u32 count, u32 *dest, size_t &outsize) const {
    auto &codec = t...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `codec`

```

#include <compositecodec.h>
#include <deltautil.h>
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `compositecodec`

```

#include <compositecodec.h>
#include <deltautil.h>
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `const`

```
template <FastPForCodec Codec>
u32 FastPForWrapper<Codec>::Compress(const u32 *src, u32 count, u32 *dest, size_t &outsize) const {
    auto &codec = t...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `count`

```
template <FastPForCodec Codec>
u32 FastPForWrapper<Codec>::Compress(const u32 *src, u32 count, u32 *dest, size_t &outsize) const {
    auto &codec = t...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)


## D

### `Decompress`

```
template <FastPForCodec Codec>
const u32 *FastPForWrapper<Codec>::Decompress(const u32 *src, u32 count, u32 *dest, size_t &outsize) const {
    auto &...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `Delta`

```
// template <FastPForCodec Codec>
// void FastPForWrapper<Codec>::ApplyDelta(u32 *src, size_t count) {
//     using namespace FastPForLib;
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `default`

```
template <FastPForCodec Codec>
FastPForWrapper<Codec>::~FastPForWrapper() = default;

```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `deltautil`

```
#include <compositecodec.h>
#include <deltautil.h>
#include <simdbinarypacking.h>
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `dest`

```
template <FastPForCodec Codec>
u32 FastPForWrapper<Codec>::Compress(const u32 *src, u32 count, u32 *dest, size_t &outsize) const {
    auto &codec = t...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `diagnostic`

```

#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wuninitialized"
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)


## F

### `FastPFor`

```
template <>
struct FastPForWrapper<FastPForCodec::SIMDFastPFor>::Impl {
    // FastPFor128
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `FastPFor128`

```
struct FastPForWrapper<FastPForCodec::SIMDFastPFor>::Impl {
    // FastPFor128
    // FastPForLib::CompositeCodec<FastPForLib::SIMDFastPFor<4>, FastPF...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `FastPFor256`

```
    // FastPForLib::CompositeCodec<FastPForLib::SIMDFastPFor<4>, FastPForLib::VariableByte> codec;
    // FastPFor256
    FastPForLib::CompositeCodec<...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `FastPForCodec`

```
template <>
struct FastPForWrapper<FastPForCodec::SIMDFastPFor>::Impl {
    // FastPFor128
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `FastPForLib`

```
    // FastPFor128
    // FastPForLib::CompositeCodec<FastPForLib::SIMDFastPFor<4>, FastPForLib::VariableByte> codec;
    // FastPFor256
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `FastPForWrapper`

```
template <>
struct FastPForWrapper<FastPForCodec::SIMDFastPFor>::Impl {
    // FastPFor128
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `false`

```
struct FastPForWrapper<FastPForCodec::SIMDNewPFor>::Impl {
    FastPForLib::CompositeCodec<FastPForLib::SIMDNewPFor<4, FastPForLib::Simple16<false>>, ...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `fastpfor`

```
#include <simdbinarypacking.h>
#include <simdfastpfor.h>
#include <simdnewpfor.h>
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)


## G

### `GCC`

```

#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wuninitialized"
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)


## I

### `Impl`

```
template <>
struct FastPForWrapper<FastPForCodec::SIMDFastPFor>::Impl {
    // FastPFor128
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `ignored`

```
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wuninitialized"

```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `impl_`

```
template <FastPForCodec Codec>
FastPForWrapper<Codec>::FastPForWrapper() : impl_(new FastPForWrapper<Codec>::Impl) {}

```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `import`

```

import :fastpfor;

```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `include`

```

#include <compositecodec.h>
#include <deltautil.h>
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:fastpfor.impl;

```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:fastpfor.impl;

```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `new`

```
#include <simdfastpfor.h>
#include <simdnewpfor.h>
#include <streamvariablebyte.h>
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `outsize`

```
template <FastPForCodec Codec>
u32 FastPForWrapper<Codec>::Compress(const u32 *src, u32 count, u32 *dest, size_t &outsize) const {
    auto &codec = t...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `pop`

```

#pragma GCC diagnostic pop

```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `pragma`

```

#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wuninitialized"
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `push`

```

#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wuninitialized"
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)


## R

### `RevertDelta`

```
// template <FastPForCodec Codec>
// void FastPForWrapper<Codec>::RevertDelta(u32 *src, size_t count) {
//     using namespace FastPForLib;
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `reinterpret_cast`

```
    auto &codec = this->impl_->codec;
    codec.encodeArray(src, count, dest, reinterpret_cast<size_t &>(outsize));
    return outsize;
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `return`

```
    codec.encodeArray(src, count, dest, reinterpret_cast<size_t &>(outsize));
    return outsize;
}
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)


## S

### `SIMDBinaryPacking`

```
struct FastPForWrapper<FastPForCodec::SIMDBitPacking>::Impl {
    FastPForLib::CompositeCodec<FastPForLib::SIMDBinaryPacking, FastPForLib::VariableByt...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `SIMDBitPacking`

```
template <>
struct FastPForWrapper<FastPForCodec::SIMDBitPacking>::Impl {
    FastPForLib::CompositeCodec<FastPForLib::SIMDBinaryPacking, FastPForLib:...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `SIMDFastPFor`

```
template <>
struct FastPForWrapper<FastPForCodec::SIMDFastPFor>::Impl {
    // FastPFor128
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `SIMDNewPFor`

```
template <>
struct FastPForWrapper<FastPForCodec::SIMDNewPFor>::Impl {
    FastPForLib::CompositeCodec<FastPForLib::SIMDNewPFor<4, FastPForLib::Simple...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `Simple16`

```
struct FastPForWrapper<FastPForCodec::SIMDNewPFor>::Impl {
    FastPForLib::CompositeCodec<FastPForLib::SIMDNewPFor<4, FastPForLib::Simple16<false>>, ...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `StreamVByte`

```
template <>
struct FastPForWrapper<FastPForCodec::StreamVByte>::Impl {
    FastPForLib::StreamVByte codec;
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `simdbinarypacking`

```
#include <deltautil.h>
#include <simdbinarypacking.h>
#include <simdfastpfor.h>
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `simdfastpfor`

```
#include <simdbinarypacking.h>
#include <simdfastpfor.h>
#include <simdnewpfor.h>
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `simdnewpfor`

```
#include <simdfastpfor.h>
#include <simdnewpfor.h>
#include <streamvariablebyte.h>
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `size_t`

```
template <FastPForCodec Codec>
u32 FastPForWrapper<Codec>::Compress(const u32 *src, u32 count, u32 *dest, size_t &outsize) const {
    auto &codec = t...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `src`

```
template <FastPForCodec Codec>
u32 FastPForWrapper<Codec>::Compress(const u32 *src, u32 count, u32 *dest, size_t &outsize) const {
    auto &codec = t...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `streamvariablebyte`

```
#include <simdnewpfor.h>
#include <streamvariablebyte.h>
#include <variablebyte.h>
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `struct`

```
template <>
struct FastPForWrapper<FastPForCodec::SIMDFastPFor>::Impl {
    // FastPFor128
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)


## T

### `template`

```

template <>
struct FastPForWrapper<FastPForCodec::SIMDFastPFor>::Impl {
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `u32`

```
template <FastPForCodec Codec>
u32 FastPForWrapper<Codec>::Compress(const u32 *src, u32 count, u32 *dest, size_t &outsize) const {
    auto &codec = t...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `using`

```
// void FastPForWrapper<Codec>::ApplyDelta(u32 *src, size_t count) {
//     using namespace FastPForLib;
//     FastPForLib::Delta::deltaSIMD(src, cou...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)


## V

### `VariableByte`

```
    // FastPFor128
    // FastPForLib::CompositeCodec<FastPForLib::SIMDFastPFor<4>, FastPForLib::VariableByte> codec;
    // FastPFor256
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `variablebyte`

```
#include <simdnewpfor.h>
#include <streamvariablebyte.h>
#include <variablebyte.h>
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `void`

```
// template <FastPForCodec Codec>
// void FastPForWrapper<Codec>::ApplyDelta(u32 *src, size_t count) {
//     using namespace FastPForLib;
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `Wuninitialized`

```
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wuninitialized"

```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fastpfor_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
