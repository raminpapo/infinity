# Keywords Index: global_block_id.cppm

**Source:** `src/storage/common/global_block_id.cppm`
**Total Keywords:** 82

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](global_block_id_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `BlockID`

```

export struct GlobalBlockID {
    SegmentID segment_id_;
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `block_id`

```

export module infinity_core:global_block_id;

```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `block_id_`

```
    SegmentID segment_id_;
    BlockID block_id_;

```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `bool`

```

    bool operator==(const GlobalBlockID &other) const { return segment_id_ == other.segment_id_ && block_id_ == other.block_id_; }
};
```

[↑ Back to docs](global_block_id_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `class`

```

export class GlobalBlockIDHash {
public:
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `const`

```

    bool operator==(const GlobalBlockID &other) const { return segment_id_ == other.segment_id_ && block_id_ == other.block_id_; }
};
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](global_block_id_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](global_block_id_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `export`

```

export module infinity_core:global_block_id;

```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](global_block_id_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](global_block_id_cppm_docs.md)


## G

### `GlobalBlockID`

```

export struct GlobalBlockID {
    SegmentID segment_id_;
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `GlobalBlockIDHash`

```

export class GlobalBlockIDHash {
public:
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `global_block_id`

```

export module infinity_core:global_block_id;

```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](global_block_id_cppm_docs.md)


## H

### `hash`

```
    size_t operator()(const GlobalBlockID &global_block_id) const {
        return std::hash<SegmentID>()(global_block_id.segment_id_) ^ std::hash<Blo...
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](global_block_id_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `infinity`

```

export module infinity_core:global_block_id;

```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:global_block_id;

```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](global_block_id_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](global_block_id_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](global_block_id_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `module`

```

export module infinity_core:global_block_id;

```

[↑ Back to docs](global_block_id_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](global_block_id_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `operator`

```

    bool operator==(const GlobalBlockID &other) const { return segment_id_ == other.segment_id_ && block_id_ == other.block_id_; }
};
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `other`

```

    bool operator==(const GlobalBlockID &other) const { return segment_id_ == other.segment_id_ && block_id_ == other.block_id_; }
};
```

[↑ Back to docs](global_block_id_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `public`

```
export class GlobalBlockIDHash {
public:
    size_t operator()(const GlobalBlockID &global_block_id) const {
```

[↑ Back to docs](global_block_id_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `return`

```

    bool operator==(const GlobalBlockID &other) const { return segment_id_ == other.segment_id_ && block_id_ == other.block_id_; }
};
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](global_block_id_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `SegmentID`

```
export struct GlobalBlockID {
    SegmentID segment_id_;
    BlockID block_id_;
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `segment_id`

```
export struct GlobalBlockID {
    SegmentID segment_id_;
    BlockID block_id_;
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `segment_id_`

```
export struct GlobalBlockID {
    SegmentID segment_id_;
    BlockID block_id_;
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `size_t`

```
public:
    size_t operator()(const GlobalBlockID &global_block_id) const {
        return std::hash<SegmentID>()(global_block_id.segment_id_) ^ std::...
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `struct`

```

export struct GlobalBlockID {
    SegmentID segment_id_;
```

[↑ Back to docs](global_block_id_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](global_block_id_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](global_block_id_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](global_block_id_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](global_block_id_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](global_block_id_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](global_block_id_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
