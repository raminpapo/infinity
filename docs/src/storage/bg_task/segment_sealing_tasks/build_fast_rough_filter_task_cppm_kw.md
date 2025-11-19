# Keywords Index: build_fast_rough_filter_task.cppm

**Source:** `src/storage/bg_task/segment_sealing_tasks/build_fast_rough_filter_task.cppm`
**Total Keywords:** 150

---


## A

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `ApplyToAllFastRoughFilterInSegment`

```

    void ApplyToAllFastRoughFilterInSegment(std::invocable<FastRoughFilter *> auto func);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `arg`

```
    template <CanBuildBloomFilter ValueType>
    static void BuildOnlyBloomFilter(NewBuildFastRoughFilterArg &arg);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `auto`

```

    void ApplyToAllFastRoughFilterInSegment(std::invocable<FastRoughFilter *> auto func);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `BlockID`

```
    std::shared_ptr<FastRoughFilter> segment_filter_;
    std::unordered_map<BlockID, std::shared_ptr<FastRoughFilter>> block_filters_;

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `BuildFastRoughFilterTask`

```

export class BuildFastRoughFilterTask {
public:
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `BuildFilter`

```
    template <typename ValueType>
    static void BuildFilter(NewBuildFastRoughFilterArg &arg, bool build_min_max_filter, bool build_bloom_filter);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `BuildMinMaxAndBloomFilter`

```
    template <CanBuildMinMaxFilterAndBloomFilter ValueType>
    static void BuildMinMaxAndBloomFilter(NewBuildFastRoughFilterArg &arg);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `BuildOnlyBloomFilter`

```
    template <CanBuildBloomFilter ValueType>
    static void BuildOnlyBloomFilter(NewBuildFastRoughFilterArg &arg);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `BuildOnlyMinMaxFilter`

```
    template <CanBuildMinMaxFilter ValueType>
    static void BuildOnlyMinMaxFilter(NewBuildFastRoughFilterArg &arg);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `BuildingSegmentFastFilters`

```

export struct BuildingSegmentFastFilters {
    SegmentMeta *segment_meta_ = nullptr;
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `block_filters_`

```
    std::shared_ptr<FastRoughFilter> segment_filter_;
    std::unordered_map<BlockID, std::shared_ptr<FastRoughFilter>> block_filters_;

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `bloom`

```
    template <typename ValueType>
    static void BuildFilter(NewBuildFastRoughFilterArg &arg, bool build_min_max_filter, bool build_bloom_filter);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `bool`

```
    explicit TotalRowCount(u32 total_row_count_in_segment) : total_row_count_in_segment_(total_row_count_in_segment) {}
    bool IsAtEnd() const { ret...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `branch`

```
        } else if (build_min_max_filter) {
            // TODO: now only use this branch
            BuildOnlyMinMaxFilter<ValueType>(arg);
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `buffer_manager`

```

import :buffer_manager;
import :infinity_exception;
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `build`

```

export module infinity_core:build_fast_rough_filter_task;

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `build_bloom_filter`

```
    template <typename ValueType>
    static void BuildFilter(NewBuildFastRoughFilterArg &arg, bool build_min_max_filter, bool build_bloom_filter);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `build_fast_rough_filter_task`

```

export module infinity_core:build_fast_rough_filter_task;

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `build_min_max_filter`

```
    template <typename ValueType>
    static void BuildFilter(NewBuildFastRoughFilterArg &arg, bool build_min_max_filter, bool build_bloom_filter);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `but`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `CanBuildBloomFilter`

```

    template <CanBuildBloomFilter ValueType>
    static void BuildOnlyBloomFilter(NewBuildFastRoughFilterArg &arg);
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `CanBuildMinMaxFilter`

```

    template <CanBuildMinMaxFilter ValueType>
    static void BuildOnlyMinMaxFilter(NewBuildFastRoughFilterArg &arg);
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `CanBuildMinMaxFilterAndBloomFilter`

```

    template <CanBuildMinMaxFilterAndBloomFilter ValueType>
    static void BuildMinMaxAndBloomFilter(NewBuildFastRoughFilterArg &arg);
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `CanOnlyBuildBloomFilter`

```

    template <CanOnlyBuildBloomFilter ValueType>
    static void BuildFilter(NewBuildFastRoughFilterArg &arg, bool build_min_max_filter, bool build_b...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `CanOnlyBuildMinMaxFilter`

```

    template <CanOnlyBuildMinMaxFilter ValueType>
    static void BuildFilter(NewBuildFastRoughFilterArg &arg, bool build_min_max_filter, bool build_...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `CheckAndSetSegmentHaveStartedBuildMinMaxFilterTask`

```

    void CheckAndSetSegmentHaveStartedBuildMinMaxFilterTask();

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `ColumnID`

```
    SegmentMeta *segment_meta_{};
    ColumnID column_id_{};
    std::unique_ptr<u64[]> &distinct_keys_;
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `can`

```
        if (build_bloom_filter) [[unlikely]] {
            UnrecoverableError("BuildFilter: build_bloom_filter is true, but ValueType can only build m...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `class`

```
import :infinity_exception;
import :filter_value_type_classification;

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `column_count`

```

    void SetSegmentBeginBuildMinMaxFilterTask(u32 column_count);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `column_id`

```
    SegmentMeta *segment_meta_{};
    ColumnID column_id_{};
    std::unique_ptr<u64[]> &distinct_keys_;
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `column_id_`

```
    SegmentMeta *segment_meta_{};
    ColumnID column_id_{};
    std::unique_ptr<u64[]> &distinct_keys_;
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `const`

```
    explicit TotalRowCount(u32 total_row_count_in_segment) : total_row_count_in_segment_(total_row_count_in_segment) {}
    bool IsAtEnd() const { ret...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)


## D

### `distinct_count_`

```
    std::unique_ptr<u64[]> &distinct_keys_backup_;
    u32 distinct_count_{};
    BuildingSegmentFastFilters *segment_filters_{};
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `distinct_keys`

```
    ColumnID column_id_{};
    std::unique_ptr<u64[]> &distinct_keys_;
    std::unique_ptr<u64[]> &distinct_keys_backup_;
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `distinct_keys_`

```
    ColumnID column_id_{};
    std::unique_ptr<u64[]> &distinct_keys_;
    std::unique_ptr<u64[]> &distinct_keys_backup_;
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `distinct_keys_backup`

```
    std::unique_ptr<u64[]> &distinct_keys_;
    std::unique_ptr<u64[]> &distinct_keys_backup_;
    u32 distinct_count_{};
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `distinct_keys_backup_`

```
    std::unique_ptr<u64[]> &distinct_keys_;
    std::unique_ptr<u64[]> &distinct_keys_backup_;
    u32 distinct_count_{};
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)


## E

### `ExecuteInner`

```
private:
    static void ExecuteInner(SegmentMeta *sement_meta, BuildingSegmentFastFilters *segment_filters);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `ExecuteOnNewSealedSegment`

```
public:
    static void ExecuteOnNewSealedSegment(SegmentMeta *segment_meta);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `else`

```
            BuildMinMaxAndBloomFilter<ValueType>(arg);
        } else if (build_min_max_filter) {
            // TODO: now only use this branch
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `explicit`

```

    explicit TotalRowCount(u32 total_row_count_in_segment) : total_row_count_in_segment_(total_row_count_in_segment) {}
    bool IsAtEnd() const { re...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `export`

```

export module infinity_core:build_fast_rough_filter_task;

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)


## F

### `FastRoughFilter`

```
class SegmentMeta;
class FastRoughFilter;

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `filter`

```

export module infinity_core:build_fast_rough_filter_task;

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `filter_value_type_classification`

```
import :infinity_exception;
import :filter_value_type_classification;

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `func`

```

    void ApplyToAllFastRoughFilterInSegment(std::invocable<FastRoughFilter *> auto func);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)


## G

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)


## H

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)


## I

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `IsAtEnd`

```
    explicit TotalRowCount(u32 total_row_count_in_segment) : total_row_count_in_segment_(total_row_count_in_segment) {}
    bool IsAtEnd() const { ret...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `import`

```

import :buffer_manager;
import :infinity_exception;
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `infinity`

```

export module infinity_core:build_fast_rough_filter_task;

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:build_fast_rough_filter_task;

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `infinity_exception`

```
import :buffer_manager;
import :infinity_exception;
import :filter_value_type_classification;
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `invocable`

```

    void ApplyToAllFastRoughFilterInSegment(std::invocable<FastRoughFilter *> auto func);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)


## M

### `Make`

```

    static std::unique_ptr<BuildingSegmentFastFilters> Make(SegmentMeta *segment_meta);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `max`

```
    template <typename ValueType>
    static void BuildFilter(NewBuildFastRoughFilterArg &arg, bool build_min_max_filter, bool build_bloom_filter);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `min`

```
    template <typename ValueType>
    static void BuildFilter(NewBuildFastRoughFilterArg &arg, bool build_min_max_filter, bool build_bloom_filter);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)


## N

### `NewBuildFastRoughFilterArg`

```

struct NewBuildFastRoughFilterArg {
    SegmentMeta *segment_meta_{};
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `now`

```
        } else if (build_min_max_filter) {
            // TODO: now only use this branch
            BuildOnlyMinMaxFilter<ValueType>(arg);
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `nullptr`

```
export struct BuildingSegmentFastFilters {
    SegmentMeta *segment_meta_ = nullptr;
    std::shared_ptr<FastRoughFilter> segment_filter_;
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)


## O

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `only`

```
        } else if (build_min_max_filter) {
            // TODO: now only use this branch
            BuildOnlyMinMaxFilter<ValueType>(arg);
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)


## P

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `private`

```

private:
    static void ExecuteInner(SegmentMeta *sement_meta, BuildingSegmentFastFilters *segment_filters);
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `public`

```
export class BuildFastRoughFilterTask {
public:
    static void ExecuteOnNewSealedSegment(SegmentMeta *segment_meta);
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)


## R

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `return`

```
    explicit TotalRowCount(u32 total_row_count_in_segment) : total_row_count_in_segment_(total_row_count_in_segment) {}
    bool IsAtEnd() const { ret...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)


## S

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `SegmentMeta`

```

class SegmentMeta;
class FastRoughFilter;
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `SetFilter`

```

    void SetFilter();
};
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `SetSegmentBeginBuildMinMaxFilterTask`

```

    void SetSegmentBeginBuildMinMaxFilterTask(u32 column_count);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `SetSegmentFinishBuildMinMaxFilterTask`

```

    void SetSegmentFinishBuildMinMaxFilterTask();

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `segment_filter_`

```
    SegmentMeta *segment_meta_ = nullptr;
    std::shared_ptr<FastRoughFilter> segment_filter_;
    std::unordered_map<BlockID, std::shared_ptr<FastRo...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `segment_filters`

```
    u32 distinct_count_{};
    BuildingSegmentFastFilters *segment_filters_{};

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `segment_filters_`

```
    u32 distinct_count_{};
    BuildingSegmentFastFilters *segment_filters_{};

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `segment_meta`

```
export struct BuildingSegmentFastFilters {
    SegmentMeta *segment_meta_ = nullptr;
    std::shared_ptr<FastRoughFilter> segment_filter_;
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `segment_meta_`

```
export struct BuildingSegmentFastFilters {
    SegmentMeta *segment_meta_ = nullptr;
    std::shared_ptr<FastRoughFilter> segment_filter_;
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `sement_meta`

```
private:
    static void ExecuteInner(SegmentMeta *sement_meta, BuildingSegmentFastFilters *segment_filters);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `shared_ptr`

```
    SegmentMeta *segment_meta_ = nullptr;
    std::shared_ptr<FastRoughFilter> segment_filter_;
    std::unordered_map<BlockID, std::shared_ptr<FastRo...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `static`

```

    static std::unique_ptr<BuildingSegmentFastFilters> Make(SegmentMeta *segment_meta);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `struct`

```

export struct BuildingSegmentFastFilters {
    SegmentMeta *segment_meta_ = nullptr;
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)


## T

### `TODO`

```
        } else if (build_min_max_filter) {
            // TODO: now only use this branch
            BuildOnlyMinMaxFilter<ValueType>(arg);
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `TotalRowCount`

```

struct TotalRowCount {
    u32 total_row_count_read_{};
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `template`

```

    template <CanBuildBloomFilter ValueType>
    static void BuildOnlyBloomFilter(NewBuildFastRoughFilterArg &arg);
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `total_row_count_in_segment`

```
    u32 total_row_count_read_{};
    u32 total_row_count_in_segment_{};

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `total_row_count_in_segment_`

```
    u32 total_row_count_read_{};
    u32 total_row_count_in_segment_{};

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `total_row_count_read_`

```
struct TotalRowCount {
    u32 total_row_count_read_{};
    u32 total_row_count_in_segment_{};
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `true`

```
        if (build_bloom_filter) [[unlikely]] {
            UnrecoverableError("BuildFilter: build_bloom_filter is true, but ValueType can only build m...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `typename`

```

    template <typename ValueType>
    static void BuildFilter(NewBuildFastRoughFilterArg &arg, bool build_min_max_filter, bool build_bloom_filter);
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)


## U

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `UnrecoverableError`

```
        if (build_bloom_filter) [[unlikely]] {
            UnrecoverableError("BuildFilter: build_bloom_filter is true, but ValueType can only build m...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `u32`

```

    void SetSegmentBeginBuildMinMaxFilterTask(u32 column_count);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `u64`

```
    ColumnID column_id_{};
    std::unique_ptr<u64[]> &distinct_keys_;
    std::unique_ptr<u64[]> &distinct_keys_backup_;
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `unique_ptr`

```

    static std::unique_ptr<BuildingSegmentFastFilters> Make(SegmentMeta *segment_meta);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `unlikely`

```
    static void BuildFilter(NewBuildFastRoughFilterArg &arg, bool build_min_max_filter, bool build_bloom_filter) {
        if (build_bloom_filter) [[u...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `unordered_map`

```
    std::shared_ptr<FastRoughFilter> segment_filter_;
    std::unordered_map<BlockID, std::shared_ptr<FastRoughFilter>> block_filters_;

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)


## V

### `ValueType`

```

    template <CanBuildBloomFilter ValueType>
    static void BuildOnlyBloomFilter(NewBuildFastRoughFilterArg &arg);
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `void`

```

    void ApplyToAllFastRoughFilterInSegment(std::invocable<FastRoughFilter *> auto func);

```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](build_fast_rough_filter_task_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
