# Keywords Index: knn_filter.cppm

**Source:** `src/function/table/knn_filter.cppm`
**Total Keywords:** 88

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `AppendFilter`

```

export class AppendFilter final : public FilterBase<SegmentOffset> {
public:
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_filter_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `Bitmask`

```
export template <typename LabelType>
class BitmaskFilter final : public FilterBase<LabelType> {
public:
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `BitmaskFilter`

```
export template <typename LabelType>
class BitmaskFilter final : public FilterBase<LabelType> {
public:
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `bitmask`

```
public:
    explicit BitmaskFilter(const Bitmask &bitmask) : bitmask_(bitmask) {}

```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `bitmask_`

```
public:
    explicit BitmaskFilter(const Bitmask &bitmask) : bitmask_(bitmask) {}

```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `bool`

```

    bool operator()(const LabelType &label) const final { return bitmask_.IsTrue(label); }

```

[↑ Back to docs](knn_filter_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `class`

```
export template <typename LabelType>
class BitmaskFilter final : public FilterBase<LabelType> {
public:
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `const`

```
public:
    explicit BitmaskFilter(const Bitmask &bitmask) : bitmask_(bitmask) {}

```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_filter_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_filter_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `explicit`

```
public:
    explicit BitmaskFilter(const Bitmask &bitmask) : bitmask_(bitmask) {}

```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `export`

```

export module infinity_core:knn_filter;

```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_filter_cppm_docs.md)


## F

### `FilterBase`

```
export template <typename LabelType>
class BitmaskFilter final : public FilterBase<LabelType> {
public:
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `final`

```
export template <typename LabelType>
class BitmaskFilter final : public FilterBase<LabelType> {
public:
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_filter_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_filter_cppm_docs.md)


## H

### `hnsw_common`

```

import :hnsw_common;
import :roaring_bitmap;
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_filter_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `IsTrue`

```

    bool operator()(const LabelType &label) const final { return bitmask_.IsTrue(label); }

```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `import`

```

import :hnsw_common;
import :roaring_bitmap;
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `infinity`

```

export module infinity_core:knn_filter;

```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:knn_filter;

```

[↑ Back to docs](knn_filter_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `knn_filter`

```

export module infinity_core:knn_filter;

```

[↑ Back to docs](knn_filter_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `LabelType`

```

export template <typename LabelType>
class BitmaskFilter final : public FilterBase<LabelType> {
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `label`

```

    bool operator()(const LabelType &label) const final { return bitmask_.IsTrue(label); }

```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](knn_filter_cppm_docs.md)


## M

### `max_segment_offset`

```
public:
    AppendFilter(SegmentOffset max_segment_offset) : max_segment_offset_(max_segment_offset) {}

```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `max_segment_offset_`

```
public:
    AppendFilter(SegmentOffset max_segment_offset) : max_segment_offset_(max_segment_offset) {}

```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `module`

```

export module infinity_core:knn_filter;

```

[↑ Back to docs](knn_filter_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_filter_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `operator`

```

    bool operator()(const LabelType &label) const final { return bitmask_.IsTrue(label); }

```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_filter_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `private`

```

private:
    const Bitmask &bitmask_;
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `public`

```
export template <typename LabelType>
class BitmaskFilter final : public FilterBase<LabelType> {
public:
```

[↑ Back to docs](knn_filter_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `return`

```

    bool operator()(const LabelType &label) const final { return bitmask_.IsTrue(label); }

```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `roaring_bitmap`

```
import :hnsw_common;
import :roaring_bitmap;

```

[↑ Back to docs](knn_filter_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `SegmentOffset`

```

export class AppendFilter final : public FilterBase<SegmentOffset> {
public:
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `segment_offset`

```
public:
    AppendFilter(SegmentOffset max_segment_offset) : max_segment_offset_(max_segment_offset) {}

```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_filter_cppm_docs.md)


## T

### `template`

```

export template <typename LabelType>
class BitmaskFilter final : public FilterBase<LabelType> {
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `typename`

```

export template <typename LabelType>
class BitmaskFilter final : public FilterBase<LabelType> {
```

[↑ Back to docs](knn_filter_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_filter_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_filter_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_filter_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_filter_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_filter_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
