# Keywords Index: fast_rough_filter.cppm

**Source:** `src/storage/fast_rough_filter/fast_rough_filter.cppm`
**Total Keywords:** 208

---


## A

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `after`

```

    // call after check finished_build_minmax_filter_, thus no need to lock
    inline TxnTimeStamp GetMinMaxBuildTime() const { return build_time_; ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `already`

```
        if (build_time_ != UNCOMMIT_TS) {
            UnrecoverableError("FastRoughFilter::SetHaveStartedBuildTask(): Job already started.");
        ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `apply`

```
        if (!filter.HaveMinMaxFilter()) {
            LOG_TRACE("FastRoughFilterEvaluator: filter not finished build, cannot apply, return true.");
  ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `atomic_flag`

```
    TxnTimeStamp build_time_{UNCOMMIT_TS};            // for minmax filter
    std::atomic_flag finished_build_minmax_filter_{}; // for minmax filter
...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `auto`

```
public:
    auto Tag() const { return tag_; }

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `BeginBuildMinMaxFilterTask`

```

    void BeginBuildMinMaxFilterTask(u32 column_count) {
        probabilistic_data_filter_ = std::make_unique<ProbabilisticDataFilter>(column_count);
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `Build`

```

class BuildFastRoughFilterTask;
export class FastRoughFilterEvaluator;
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `BuildFastRoughFilterTask`

```

class BuildFastRoughFilterTask;
export class FastRoughFilterEvaluator;
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `BuildMinMaxDataFilter`

```
    template <typename OriginalValueType, typename MinMaxInnerValT>
    void BuildMinMaxDataFilter(ColumnID column_id, MinMaxInnerValT &&min, MinMaxIn...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `BuildProbabilisticDataFilter`

```

    void BuildProbabilisticDataFilter(TxnTimeStamp begin_ts, ColumnID column_id, u64 *data, u32 count) {
        probabilistic_data_filter_->Build(be...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `BuildingSegmentFastFilters`

```
    friend class FastRoughFilterEvaluator;
    friend struct BuildingSegmentFastFilters;
    static constexpr std::string_view JsonTagBuildTime = "fas...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `begin_ts`

```

    // in minmax build task, first set build_time_ to be the begin_ts of the task txn
    // if set to valid time, we know one job has started
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `block_entry`

```

// used in block_entry and segment_entry
// sealed segment will have minmax filter
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `bloom`

```
// sealed segment will have minmax filter
// some columns may have bloom filter
export class FastRoughFilter {
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `bool`

```
    // bloom filter test
    inline bool MayContain(TxnTimeStamp query_ts, ColumnID column_id, const Value &value) const {
        return probabilisti...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `build`

```
    friend struct BuildingSegmentFastFilters;
    static constexpr std::string_view JsonTagBuildTime = "fast_rough_filter_build_time";

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `build_fast_rough_filter_task`

```

    // used in build_fast_rough_filter_task
    template <typename OriginalValueType, typename MinMaxInnerValT>
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `build_time_`

```

    // in minmax build task, first set build_time_ to be the begin_ts of the task txn
    // if set to valid time, we know one job has started
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `ColumnID`

```
    // bloom filter test
    inline bool MayContain(TxnTimeStamp query_ts, ColumnID column_id, const Value &value) const {
        return probabilisti...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `call`

```

    // call after check finished_build_minmax_filter_, thus no need to lock
    inline TxnTimeStamp GetMinMaxBuildTime() const { return build_time_; ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `cannot`

```
        if (!filter.HaveMinMaxFilter()) {
            LOG_TRACE("FastRoughFilterEvaluator: filter not finished build, cannot apply, return true.");
  ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `check`

```
    // if set to valid time, we know one job has started
    mutable std::mutex mutex_check_task_start_;
    TxnTimeStamp build_time_{UNCOMMIT_TS};   ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `class`

```

class BuildFastRoughFilterTask;
export class FastRoughFilterEvaluator;
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `column_count`

```

    void BeginBuildMinMaxFilterTask(u32 column_count) {
        probabilistic_data_filter_ = std::make_unique<ProbabilisticDataFilter>(column_count);
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `column_id`

```
    // bloom filter test
    inline bool MayContain(TxnTimeStamp query_ts, ColumnID column_id, const Value &value) const {
        return probabilisti...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `columns`

```
// sealed segment will have minmax filter
// some columns may have bloom filter
export class FastRoughFilter {
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `compare_type`

```
    // minmax filter test
    inline bool MayInRange(ColumnID column_id, const Value &value, FilterCompareType compare_type) const {
        return mi...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `const`

```
    friend struct BuildingSegmentFastFilters;
    static constexpr std::string_view JsonTagBuildTime = "fast_rough_filter_build_time";

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `constexpr`

```
    friend struct BuildingSegmentFastFilters;
    static constexpr std::string_view JsonTagBuildTime = "fast_rough_filter_build_time";

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `count`

```

    void BeginBuildMinMaxFilterTask(u32 column_count) {
        probabilistic_data_filter_ = std::make_unique<ProbabilisticDataFilter>(column_count);
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


## D

### `DeserializeFromString`

```

    void DeserializeFromString(const std::string &str);

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `data`

```
import :default_values;
import :probabilistic_data_filter;
import :min_max_data_filter;
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `default`

```
import :value;
import :default_values;
import :probabilistic_data_filter;
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `default_values`

```
import :value;
import :default_values;
import :probabilistic_data_filter;
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


## E

### `Evaluate`

```

    inline bool Evaluate(TxnTimeStamp query_ts, const FastRoughFilter &filter) const {
        // check filter and query_ts here
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `EvaluateInner`

```
        }
        return EvaluateInner(query_ts, filter);
    }
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `earlier`

```
        if (query_ts < filter.GetMinMaxBuildTime()) [[unlikely]] {
            LOG_TRACE("FastRoughFilterEvaluator: query timestamp earlier than filte...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `entry_json`

```

    void SaveToJsonFile(nlohmann::json &entry_json) const;

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `enum`

```

export enum class FastRoughFilterEvaluatorTag : u8 {
    kAlwaysTrue,
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `explicit`

```
protected:
    explicit FastRoughFilterEvaluator(const FastRoughFilterEvaluatorTag tag) : tag_(tag) {}

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `export`

```

export module infinity_core:fast_rough_filter;

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


## F

### `FastRoughFilter`

```

class BuildFastRoughFilterTask;
export class FastRoughFilterEvaluator;
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `FastRoughFilterEvaluator`

```
class BuildFastRoughFilterTask;
export class FastRoughFilterEvaluator;

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `FastRoughFilterEvaluatorTag`

```

export enum class FastRoughFilterEvaluatorTag : u8 {
    kAlwaysTrue,
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `FilterCompareType`

```
    // minmax filter test
    inline bool MayInRange(ColumnID column_id, const Value &value, FilterCompareType compare_type) const {
        return mi...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `FinishBuildMinMaxFilterTask`

```

    void FinishBuildMinMaxFilterTask() { finished_build_minmax_filter_.test_and_set(std::memory_order_release); }

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `fast_rough_filter`

```

export module infinity_core:fast_rough_filter;

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `fast_rough_filter_build_time`

```
    friend struct BuildingSegmentFastFilters;
    static constexpr std::string_view JsonTagBuildTime = "fast_rough_filter_build_time";

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `filter`

```

export module infinity_core:fast_rough_filter;

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `filter_expression_push_down_helper`

```
import :infinity_exception;
import :filter_expression_push_down_helper;

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `finished`

```
    TxnTimeStamp build_time_{UNCOMMIT_TS};            // for minmax filter
    std::atomic_flag finished_build_minmax_filter_{}; // for minmax filter
...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `finished_build_minmax_filter_`

```
    TxnTimeStamp build_time_{UNCOMMIT_TS};            // for minmax filter
    std::atomic_flag finished_build_minmax_filter_{}; // for minmax filter
...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `first`

```

    // in minmax build task, first set build_time_ to be the begin_ts of the task txn
    // if set to valid time, we know one job has started
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `forward`

```
    void BuildMinMaxDataFilter(ColumnID column_id, MinMaxInnerValT &&min, MinMaxInnerValT &&max) {
        min_max_data_filter_->Build<OriginalValueTy...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `friend`

```
private:
    friend class BuildFastRoughFilterTask;
    friend class FastRoughFilterEvaluator;
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


## G

### `GetMinMaxBuildTime`

```
    // call after check finished_build_minmax_filter_, thus no need to lock
    inline TxnTimeStamp GetMinMaxBuildTime() const { return build_time_; }...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


## H

### `HaveMinMaxFilter`

```
private:
    inline bool HaveMinMaxFilter() const { return finished_build_minmax_filter_.test(std::memory_order_acquire); }

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `HaveStartedMinMaxFilterBuildTask`

```

    void SetHaveStartedMinMaxFilterBuildTask(TxnTimeStamp begin_ts) {
        std::lock_guard lock(mutex_check_task_start_);
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `has`

```
    // in minmax build task, first set build_time_ to be the begin_ts of the task txn
    // if set to valid time, we know one job has started
    mut...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `have`

```
// used in block_entry and segment_entry
// sealed segment will have minmax filter
// some columns may have bloom filter
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `here`

```
    inline bool Evaluate(TxnTimeStamp query_ts, const FastRoughFilter &filter) const {
        // check filter and query_ts here
        if (!filter.H...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


## I

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `IsValid`

```

    bool IsValid() const;

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `import`

```

import :value;
import :default_values;
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `infinity`

```

export module infinity_core:fast_rough_filter;

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:fast_rough_filter;

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :filter_expression_push_down_helper;
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `inline`

```
    // bloom filter test
    inline bool MayContain(TxnTimeStamp query_ts, ColumnID column_id, const Value &value) const {
        return probabilisti...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


## J

### `Job`

```
        if (build_time_ != UNCOMMIT_TS) {
            UnrecoverableError("FastRoughFilter::SetHaveStartedBuildTask(): Job already started.");
        ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `JsonTagBuildTime`

```
    friend struct BuildingSegmentFastFilters;
    static constexpr std::string_view JsonTagBuildTime = "fast_rough_filter_build_time";

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `job`

```
    // in minmax build task, first set build_time_ to be the begin_ts of the task txn
    // if set to valid time, we know one job has started
    mut...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `json`

```

    void SaveToJsonFile(nlohmann::json &entry_json) const;

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `json_sv`

```

    bool LoadFromJsonFile(std::string_view json_sv);

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `know`

```
    // in minmax build task, first set build_time_ to be the begin_ts of the task txn
    // if set to valid time, we know one job has started
    mut...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `LOG_TRACE`

```
        if (!filter.HaveMinMaxFilter()) {
            LOG_TRACE("FastRoughFilterEvaluator: filter not finished build, cannot apply, return true.");
  ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `LoadFromJsonFile`

```

    bool LoadFromJsonFile(std::string_view json_sv);

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `lock`

```

// used in block_entry and segment_entry
// sealed segment will have minmax filter
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `lock_guard`

```
    void SetHaveStartedMinMaxFilterBuildTask(TxnTimeStamp begin_ts) {
        std::lock_guard lock(mutex_check_task_start_);
        if (build_time_ !...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `logger`

```
import :min_max_data_filter;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


## M

### `MayContain`

```
    // bloom filter test
    inline bool MayContain(TxnTimeStamp query_ts, ColumnID column_id, const Value &value) const {
        return probabilisti...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `MayInRange`

```
    // minmax filter test
    inline bool MayInRange(ColumnID column_id, const Value &value, FilterCompareType compare_type) const {
        return mi...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `MinMaxDataFilter`

```
    std::atomic_flag finished_build_minmax_filter_{}; // for minmax filter
    std::unique_ptr<MinMaxDataFilter> min_max_data_filter_{};

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `MinMaxInnerValT`

```
    // used in build_fast_rough_filter_task
    template <typename OriginalValueType, typename MinMaxInnerValT>
    void BuildMinMaxDataFilter(ColumnI...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `make_unique`

```
    void BeginBuildMinMaxFilterTask(u32 column_count) {
        probabilistic_data_filter_ = std::make_unique<ProbabilisticDataFilter>(column_count);
...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `max`

```
import :probabilistic_data_filter;
import :min_max_data_filter;
import :logger;
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `memory_order_acquire`

```
private:
    inline bool HaveMinMaxFilter() const { return finished_build_minmax_filter_.test(std::memory_order_acquire); }

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `memory_order_release`

```

    void FinishBuildMinMaxFilterTask() { finished_build_minmax_filter_.test_and_set(std::memory_order_release); }

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `min`

```
import :probabilistic_data_filter;
import :min_max_data_filter;
import :logger;
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `min_max_data_filter`

```
import :probabilistic_data_filter;
import :min_max_data_filter;
import :logger;
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `min_max_data_filter_`

```
    std::atomic_flag finished_build_minmax_filter_{}; // for minmax filter
    std::unique_ptr<MinMaxDataFilter> min_max_data_filter_{};

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `minmax`

```
// used in block_entry and segment_entry
// sealed segment will have minmax filter
// some columns may have bloom filter
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `module`

```

export module infinity_core:fast_rough_filter;

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `mutable`

```
    // if set to valid time, we know one job has started
    mutable std::mutex mutex_check_task_start_;
    TxnTimeStamp build_time_{UNCOMMIT_TS};   ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `mutex`

```
    // if set to valid time, we know one job has started
    mutable std::mutex mutex_check_task_start_;
    TxnTimeStamp build_time_{UNCOMMIT_TS};   ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `mutex_check_task_start_`

```
    // if set to valid time, we know one job has started
    mutable std::mutex mutex_check_task_start_;
    TxnTimeStamp build_time_{UNCOMMIT_TS};   ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `need`

```

    // call after check finished_build_minmax_filter_, thus no need to lock
    inline TxnTimeStamp GetMinMaxBuildTime() const { return build_time_; ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `nlohmann`

```

    void SaveToJsonFile(nlohmann::json &entry_json) const;

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


## O

### `OriginalValueType`

```
    // used in build_fast_rough_filter_task
    template <typename OriginalValueType, typename MinMaxInnerValT>
    void BuildMinMaxDataFilter(ColumnI...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `one`

```
    // in minmax build task, first set build_time_ to be the begin_ts of the task txn
    // if set to valid time, we know one job has started
    mut...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


## P

### `ProbabilisticDataFilter`

```

    std::unique_ptr<ProbabilisticDataFilter> probabilistic_data_filter_{};

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `private`

```
export class FastRoughFilter {
private:
    friend class BuildFastRoughFilterTask;
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `probabilistic_data_filter`

```
import :default_values;
import :probabilistic_data_filter;
import :min_max_data_filter;
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `probabilistic_data_filter_`

```

    std::unique_ptr<ProbabilisticDataFilter> probabilistic_data_filter_{};

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `protected`

```

protected:
    explicit FastRoughFilterEvaluator(const FastRoughFilterEvaluatorTag tag) : tag_(tag) {}
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `public`

```

public:
    // bloom filter test
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


## Q

### `query`

```
    // bloom filter test
    inline bool MayContain(TxnTimeStamp query_ts, ColumnID column_id, const Value &value) const {
        return probabilisti...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `query_ts`

```
    // bloom filter test
    inline bool MayContain(TxnTimeStamp query_ts, ColumnID column_id, const Value &value) const {
        return probabilisti...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


## R

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `return`

```
    inline bool MayContain(TxnTimeStamp query_ts, ColumnID column_id, const Value &value) const {
        return probabilistic_data_filter_->MayContai...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


## S

### `SaveToJsonFile`

```

    void SaveToJsonFile(nlohmann::json &entry_json) const;

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `SerializeToString`

```

    std::string SerializeToString() const;

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `SetHaveStartedBuildTask`

```
        if (build_time_ != UNCOMMIT_TS) {
            UnrecoverableError("FastRoughFilter::SetHaveStartedBuildTask(): Job already started.");
        ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `SetHaveStartedMinMaxFilterBuildTask`

```

    void SetHaveStartedMinMaxFilterBuildTask(TxnTimeStamp begin_ts) {
        std::lock_guard lock(mutex_check_task_start_);
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `sealed`

```
// used in block_entry and segment_entry
// sealed segment will have minmax filter
// some columns may have bloom filter
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `segment`

```

// used in block_entry and segment_entry
// sealed segment will have minmax filter
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `segment_entry`

```

// used in block_entry and segment_entry
// sealed segment will have minmax filter
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `set`

```

    // in minmax build task, first set build_time_ to be the begin_ts of the task txn
    // if set to valid time, we know one job has started
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `some`

```
// sealed segment will have minmax filter
// some columns may have bloom filter
export class FastRoughFilter {
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `started`

```
    // in minmax build task, first set build_time_ to be the begin_ts of the task txn
    // if set to valid time, we know one job has started
    mut...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `static`

```
    friend struct BuildingSegmentFastFilters;
    static constexpr std::string_view JsonTagBuildTime = "fast_rough_filter_build_time";

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `std`

```
    friend struct BuildingSegmentFastFilters;
    static constexpr std::string_view JsonTagBuildTime = "fast_rough_filter_build_time";

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `str`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `string`

```
    friend struct BuildingSegmentFastFilters;
    static constexpr std::string_view JsonTagBuildTime = "fast_rough_filter_build_time";

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `string_view`

```
    friend struct BuildingSegmentFastFilters;
    static constexpr std::string_view JsonTagBuildTime = "fast_rough_filter_build_time";

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `struct`

```
    friend class FastRoughFilterEvaluator;
    friend struct BuildingSegmentFastFilters;
    static constexpr std::string_view JsonTagBuildTime = "fas...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


## T

### `Tag`

```
    friend struct BuildingSegmentFastFilters;
    static constexpr std::string_view JsonTagBuildTime = "fast_rough_filter_build_time";

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `TxnTimeStamp`

```
    mutable std::mutex mutex_check_task_start_;
    TxnTimeStamp build_time_{UNCOMMIT_TS};            // for minmax filter
    std::atomic_flag finish...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `tag`

```
class FastRoughFilterEvaluator {
    FastRoughFilterEvaluatorTag tag_;

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `tag_`

```
class FastRoughFilterEvaluator {
    FastRoughFilterEvaluatorTag tag_;

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `task`

```

    // in minmax build task, first set build_time_ to be the begin_ts of the task txn
    // if set to valid time, we know one job has started
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `template`

```
    // used in build_fast_rough_filter_task
    template <typename OriginalValueType, typename MinMaxInnerValT>
    void BuildMinMaxDataFilter(ColumnI...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `test`

```
public:
    // bloom filter test
    inline bool MayContain(TxnTimeStamp query_ts, ColumnID column_id, const Value &value) const {
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `test_and_set`

```

    void FinishBuildMinMaxFilterTask() { finished_build_minmax_filter_.test_and_set(std::memory_order_release); }

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `than`

```
        if (query_ts < filter.GetMinMaxBuildTime()) [[unlikely]] {
            LOG_TRACE("FastRoughFilterEvaluator: query timestamp earlier than filte...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `thus`

```

    // call after check finished_build_minmax_filter_, thus no need to lock
    inline TxnTimeStamp GetMinMaxBuildTime() const { return build_time_; ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `time`

```
    friend struct BuildingSegmentFastFilters;
    static constexpr std::string_view JsonTagBuildTime = "fast_rough_filter_build_time";

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `timestamp`

```
        if (query_ts < filter.GetMinMaxBuildTime()) [[unlikely]] {
            LOG_TRACE("FastRoughFilterEvaluator: query timestamp earlier than filte...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `true`

```
        if (!filter.HaveMinMaxFilter()) {
            LOG_TRACE("FastRoughFilterEvaluator: filter not finished build, cannot apply, return true.");
  ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `txn`

```

    // in minmax build task, first set build_time_ to be the begin_ts of the task txn
    // if set to valid time, we know one job has started
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `typename`

```
    // used in build_fast_rough_filter_task
    template <typename OriginalValueType, typename MinMaxInnerValT>
    void BuildMinMaxDataFilter(ColumnI...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


## U

### `UNCOMMIT_TS`

```
    mutable std::mutex mutex_check_task_start_;
    TxnTimeStamp build_time_{UNCOMMIT_TS};            // for minmax filter
    std::atomic_flag finish...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `UnrecoverableError`

```
        if (build_time_ != UNCOMMIT_TS) {
            UnrecoverableError("FastRoughFilter::SetHaveStartedBuildTask(): Job already started.");
        ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `u32`

```

    void BeginBuildMinMaxFilterTask(u32 column_count) {
        probabilistic_data_filter_ = std::make_unique<ProbabilisticDataFilter>(column_count);
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `u64`

```

    void BuildProbabilisticDataFilter(TxnTimeStamp begin_ts, ColumnID column_id, u64 *data, u32 count) {
        probabilistic_data_filter_->Build(be...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `unique_ptr`

```
    std::atomic_flag finished_build_minmax_filter_{}; // for minmax filter
    std::unique_ptr<MinMaxDataFilter> min_max_data_filter_{};

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `unlikely`

```
        }
        if (query_ts < filter.GetMinMaxBuildTime()) [[unlikely]] {
            LOG_TRACE("FastRoughFilterEvaluator: query timestamp earlier ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `used`

```

// used in block_entry and segment_entry
// sealed segment will have minmax filter
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


## V

### `Value`

```
    // bloom filter test
    inline bool MayContain(TxnTimeStamp query_ts, ColumnID column_id, const Value &value) const {
        return probabilisti...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `valid`

```
    // in minmax build task, first set build_time_ to be the begin_ts of the task txn
    // if set to valid time, we know one job has started
    mut...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `value`

```

import :value;
import :default_values;
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `virtual`

```

    virtual ~FastRoughFilterEvaluator() = default;

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `void`

```

    void DeserializeFromString(const std::string &str);

```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `will`

```
// used in block_entry and segment_entry
// sealed segment will have minmax filter
// some columns may have bloom filter
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](fast_rough_filter_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
