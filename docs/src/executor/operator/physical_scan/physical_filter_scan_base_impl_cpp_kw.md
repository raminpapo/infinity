# Keywords Index: physical_filter_scan_base_impl.cpp

**Source:** `src/executor/operator/physical_scan/physical_filter_scan_base_impl.cpp`
**Total Keywords:** 107

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `All`

```

// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `AlwaysTrue`

```
    bitmask = Bitmask(row_count);
    if (common_query_filter_->AlwaysTrue()) {
        return true;
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `after`

```
    }
    // not skipped after common_query_filter
    const Bitmask &filter_result = it_filter->second;
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `auto`

```
    }
    auto it_filter = common_query_filter_->filter_result_.find(segment_id);
    if (it_filter == common_query_filter_->filter_result_.end()) {
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `Bitmask`

```

bool PhysicalFilterScanBase::CalculateFilterBitmask(SegmentID segment_id, BlockID block_id, BlockOffset row_count, Bitmask &bitmask) const {
    bitm...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `BlockID`

```

bool PhysicalFilterScanBase::CalculateFilterBitmask(SegmentID segment_id, BlockID block_id, BlockOffset row_count, Bitmask &bitmask) const {
    bitm...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `BlockOffset`

```

bool PhysicalFilterScanBase::CalculateFilterBitmask(SegmentID segment_id, BlockID block_id, BlockOffset row_count, Bitmask &bitmask) const {
    bitm...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `base_table_ref`

```
import :common_query_filter;
import :base_table_ref;
import :roaring_bitmap;
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `bitmask`

```

bool PhysicalFilterScanBase::CalculateFilterBitmask(SegmentID segment_id, BlockID block_id, BlockOffset row_count, Bitmask &bitmask) const {
    bitm...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `block_end_offset`

```
    const u32 block_start_offset = block_id * DEFAULT_BLOCK_CAPACITY;
    const u32 block_end_offset = block_start_offset + row_count;
    Bitmask mid...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `block_id`

```

bool PhysicalFilterScanBase::CalculateFilterBitmask(SegmentID segment_id, BlockID block_id, BlockOffset row_count, Bitmask &bitmask) const {
    bitm...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `block_start_offset`

```
    bitmask.SetAllFalse();
    const u32 block_start_offset = block_id * DEFAULT_BLOCK_CAPACITY;
    const u32 block_end_offset = block_start_offset +...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `bool`

```

bool PhysicalFilterScanBase::CalculateFilterBitmask(SegmentID segment_id, BlockID block_id, BlockOffset row_count, Bitmask &bitmask) const {
    bitm...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `CalculateFilterBitmask`

```

bool PhysicalFilterScanBase::CalculateFilterBitmask(SegmentID segment_id, BlockID block_id, BlockOffset row_count, Bitmask &bitmask) const {
    bitm...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `Copyright`

```

// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `common_query_filter`

```
import :physical_filter_scan_base;
import :common_query_filter;
import :base_table_ref;
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `common_query_filter_`

```
    bitmask = Bitmask(row_count);
    if (common_query_filter_->AlwaysTrue()) {
        return true;
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `const`

```

bool PhysicalFilterScanBase::CalculateFilterBitmask(SegmentID segment_id, BlockID block_id, BlockOffset row_count, Bitmask &bitmask) const {
    bitm...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `count`

```

bool PhysicalFilterScanBase::CalculateFilterBitmask(SegmentID segment_id, BlockID block_id, BlockOffset row_count, Bitmask &bitmask) const {
    bitm...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
    bitmask.SetAllFalse();
    const u32 block_start_offset = block_id * DEFAULT_BLOCK_CAPACITY;
    const u32 block_end_offset = block_start_offset +...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `default_values`

```
import :roaring_bitmap;
import :default_values;

```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `end`

```
    auto it_filter = common_query_filter_->filter_result_.find(segment_id);
    if (it_filter == common_query_filter_->filter_result_.end()) {
       ...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)


## F

### `false`

```
        bitmask.SetAllFalse();
        return false;
    }
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `filter_result`

```
    }
    auto it_filter = common_query_filter_->filter_result_.find(segment_id);
    if (it_filter == common_query_filter_->filter_result_.end()) {
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `filter_result_`

```
    }
    auto it_filter = common_query_filter_->filter_result_.find(segment_id);
    if (it_filter == common_query_filter_->filter_result_.end()) {
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `find`

```
    }
    auto it_filter = common_query_filter_->filter_result_.find(segment_id);
    if (it_filter == common_query_filter_->filter_result_.end()) {
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)


## I

### `Inc`

```

// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `InfiniFlow`

```

// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `IsAllTrue`

```
    const Bitmask &filter_result = it_filter->second;
    if (filter_result.IsAllTrue()) {
        return true;
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `import`

```

import :physical_filter_scan_base;
import :common_query_filter;
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_filter_scan_base.impl;

```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_filter_scan_base.impl;

```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `it_filter`

```
    }
    auto it_filter = common_query_filter_->filter_result_.find(segment_id);
    if (it_filter == common_query_filter_->filter_result_.end()) {
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)


## M

### `MergeAnd`

```
    middle_bitmask.SetTrueRange(block_start_offset, block_end_offset);
    middle_bitmask.MergeAnd(filter_result);
    middle_bitmask.RoaringBitmapApp...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `middle_bitmask`

```
    const u32 block_end_offset = block_start_offset + row_count;
    Bitmask middle_bitmask(filter_result.count());
    middle_bitmask.SetAllFalse();
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_filter_scan_base.impl;

```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `offset`

```
    bitmask.SetAllFalse();
    const u32 block_start_offset = block_id * DEFAULT_BLOCK_CAPACITY;
    const u32 block_end_offset = block_start_offset +...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)


## P

### `PhysicalFilterScanBase`

```

bool PhysicalFilterScanBase::CalculateFilterBitmask(SegmentID segment_id, BlockID block_id, BlockOffset row_count, Bitmask &bitmask) const {
    bitm...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `physical_filter_scan_base`

```

module infinity_core:physical_filter_scan_base.impl;

```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)


## R

### `RoaringBitmapApplyFunc`

```
    middle_bitmask.MergeAnd(filter_result);
    middle_bitmask.RoaringBitmapApplyFunc([&](const u32 offset) {
        bitmask.SetTrue(offset - block_s...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `RunOptimize`

```
    });
    bitmask.RunOptimize();
    return true;
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `reserved`

```

// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `return`

```
    if (common_query_filter_->AlwaysTrue()) {
        return true;
    }
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `rights`

```

// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `roaring_bitmap`

```
import :base_table_ref;
import :roaring_bitmap;
import :default_values;
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `row_count`

```

bool PhysicalFilterScanBase::CalculateFilterBitmask(SegmentID segment_id, BlockID block_id, BlockOffset row_count, Bitmask &bitmask) const {
    bitm...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `SegmentID`

```

bool PhysicalFilterScanBase::CalculateFilterBitmask(SegmentID segment_id, BlockID block_id, BlockOffset row_count, Bitmask &bitmask) const {
    bitm...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `SetAllFalse`

```
    if (it_filter == common_query_filter_->filter_result_.end()) {
        bitmask.SetAllFalse();
        return false;
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `SetTrue`

```
    middle_bitmask.SetAllFalse();
    middle_bitmask.SetTrueRange(block_start_offset, block_end_offset);
    middle_bitmask.MergeAnd(filter_result);
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `SetTrueRange`

```
    middle_bitmask.SetAllFalse();
    middle_bitmask.SetTrueRange(block_start_offset, block_end_offset);
    middle_bitmask.MergeAnd(filter_result);
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `second`

```
    // not skipped after common_query_filter
    const Bitmask &filter_result = it_filter->second;
    if (filter_result.IsAllTrue()) {
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `segment_id`

```

bool PhysicalFilterScanBase::CalculateFilterBitmask(SegmentID segment_id, BlockID block_id, BlockOffset row_count, Bitmask &bitmask) const {
    bitm...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `skipped`

```
    }
    // not skipped after common_query_filter
    const Bitmask &filter_result = it_filter->second;
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `true`

```
    if (common_query_filter_->AlwaysTrue()) {
        return true;
    }
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `u32`

```
    bitmask.SetAllFalse();
    const u32 block_start_offset = block_id * DEFAULT_BLOCK_CAPACITY;
    const u32 block_end_offset = block_start_offset +...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_filter_scan_base_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
