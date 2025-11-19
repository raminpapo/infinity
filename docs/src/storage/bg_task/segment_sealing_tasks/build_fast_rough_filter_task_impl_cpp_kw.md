# Keywords Index: build_fast_rough_filter_task_impl.cpp

**Source:** `src/storage/bg_task/segment_sealing_tasks/build_fast_rough_filter_task_impl.cpp`
**Total Keywords:** 341

---


## A

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `Advance`

```

inline void Advance(TotalRowCount &total_row_count_handler) {
    if (++total_row_count_handler.total_row_count_read_ > total_row_count_handler.total...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `ApplyToAllFastRoughFilterInSegment`

```

void BuildingSegmentFastFilters::ApplyToAllFastRoughFilterInSegment(std::invocable<FastRoughFilter *> auto func) {
    for (auto &[block_id, block_fi...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `access`

```
                if (!have_0 or !have_1) {
                    // need to access data
                    auto [byte_cnt, remain_cnt] = std::div(block_...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `arg`

```
template <CanBuildBloomFilter ValueType>
void BuildFastRoughFilterTask::BuildOnlyBloomFilter(NewBuildFastRoughFilterArg &arg) {
    LOG_TRACE(fmt::for...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `array`

```
        block_filter->BuildProbabilisticDataFilter(begin_ts, arg.column_id_, input_data.data(), input_distinct_count);
        // step 5. merge u64 di...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `atomic`

```
    ExecuteInner(segment_meta, segment_filters.get());
    // step 4. set finish build MinMax atomic flag
    segment_filters->SetSegmentFinishBuildMi...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `auto`

```

auto operator<=>(const InnerMinMaxDataFilterVarcharType &lhs, const InnerMinMaxDataFilterVarcharType &rhs) {
    return lhs.GetStringView() <=> rhs.G...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `BeginBuildMinMaxFilterTask`

```

void BuildingSegmentFastFilters::SetSegmentBeginBuildMinMaxFilterTask(u32 column_count) {
    ApplyToAllFastRoughFilterInSegment([column_count](FastR...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `BigIntT`

```
            case LogicalType::kBigInt: {
                BuildFilter<BigIntT>(arg, build_min_max_filter, build_bloom_filter);
                break;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `BlockID`

```
std::unique_ptr<BuildingSegmentFastFilters> BuildingSegmentFastFilters::Make(SegmentMeta *segment_meta) {
    auto [block_ids_ptr, status] = segment_m...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `BlockMeta`

```
    for (auto &[block_id, block_filter] : block_filters_) {
        BlockMeta block_meta(block_id, *segment_meta_);
        if (auto status = block_me...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `BlockOffset`

```
            for (auto block_off_opt = block_visitor.Next(); block_off_opt; block_off_opt = block_visitor.Next()) {
                BlockOffset block_o...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `BooleanT`

```

        if constexpr (std::is_same_v<ValueType, BooleanT>) {
            // for boolean, only 0 and 1
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `BuildFastRoughFilterArg`

```
    if (++total_row_count_handler.total_row_count_read_ > total_row_count_handler.total_row_count_in_segment_) {
        UnrecoverableError("BuildFast...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `BuildFastRoughFilterTask`

```
template <CanBuildBloomFilter ValueType>
void BuildFastRoughFilterTask::BuildOnlyBloomFilter(NewBuildFastRoughFilterArg &arg) {
    LOG_TRACE(fmt::for...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `BuildFilter`

```
            case LogicalType::kBoolean: {
                BuildFilter<BooleanT>(arg, build_min_max_filter, build_bloom_filter);
                break;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `BuildMinMaxAndBloomFilter`

```
template <CanBuildMinMaxFilterAndBloomFilter ValueType>
void BuildFastRoughFilterTask::BuildMinMaxAndBloomFilter(NewBuildFastRoughFilterArg &arg) {
  ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `BuildMinMaxDataFilter`

```
        auto block_filter = arg.segment_filters_->block_filters_[block_id];
        block_filter->BuildMinMaxDataFilter<ValueType>(arg.column_id_, std...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `BuildOnlyBloomFilter`

```
template <CanBuildBloomFilter ValueType>
void BuildFastRoughFilterTask::BuildOnlyBloomFilter(NewBuildFastRoughFilterArg &arg) {
    LOG_TRACE(fmt::for...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `BuildOnlyMinMaxFilter`

```
template <CanBuildMinMaxFilter ValueType>
void BuildFastRoughFilterTask::BuildOnlyMinMaxFilter(NewBuildFastRoughFilterArg &arg) {
    LOG_TRACE(fmt::f...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `BuildProbabilisticDataFilter`

```
        auto block_filter = arg.segment_filters_->block_filters_[block_id];
        block_filter->BuildProbabilisticDataFilter(begin_ts, arg.column_id...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `BuildingSegmentFastFilters`

```

std::unique_ptr<BuildingSegmentFastFilters> BuildingSegmentFastFilters::Make(SegmentMeta *segment_meta) {
    auto [block_ids_ptr, status] = segment_...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `begin`

```
void UpdateMin(InnerMinMaxDataFilterVarcharType &min, const std::string &input_str) {
    if (std::string_view input_str_view(input_str.begin(), input...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `begin_ts`

```
void BuildingSegmentFastFilters::CheckAndSetSegmentHaveStartedBuildMinMaxFilterTask() {
    TxnTimeStamp begin_ts = segment_meta_->begin_ts();
    App...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `block`

```
import :value;
import :block_column_iter;
import :probabilistic_data_filter;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `block_column_iter`

```
import :value;
import :block_column_iter;
import :probabilistic_data_filter;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `block_filter`

```
    for (BlockID block_id : *block_ids_ptr) {
        segment_filters->block_filters_.emplace(block_id, std::make_shared<FastRoughFilter>());
    }
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `block_filters_`

```
    for (BlockID block_id : *block_ids_ptr) {
        segment_filters->block_filters_.emplace(block_id, std::make_shared<FastRoughFilter>());
    }
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `block_id`

```
std::unique_ptr<BuildingSegmentFastFilters> BuildingSegmentFastFilters::Make(SegmentMeta *segment_meta) {
    auto [block_ids_ptr, status] = segment_m...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `block_ids_ptr`

```
std::unique_ptr<BuildingSegmentFastFilters> BuildingSegmentFastFilters::Make(SegmentMeta *segment_meta) {
    auto [block_ids_ptr, status] = segment_m...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `block_max_value`

```
        MinMaxInnerValueType block_min_value = std::numeric_limits<MinMaxInnerValueType>::max();
        MinMaxInnerValueType block_max_value = std::n...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `block_min_value`

```
        // step 1. update min and max value for block
        MinMaxInnerValueType block_min_value = std::numeric_limits<MinMaxInnerValueType>::max();...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `block_off`

```
            auto *u8_ptr = reinterpret_cast<const u8 *>(column_vector.data());
            for (auto block_off_opt = block_visitor.Next(); block_off_o...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `block_off_opt`

```
            auto *u8_ptr = reinterpret_cast<const u8 *>(column_vector.data());
            for (auto block_off_opt = block_visitor.Next(); block_off_o...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `block_row_cnt`

```
        // check row count
        auto [block_row_cnt, status] = block_meta.GetRowCnt1();
        if (!status.ok()) {
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `block_visitor`

```
        }
        NewTxnBlockVisitor block_visitor(&visit_state);

```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `blocks`

```
        }
        // step 2.2. collect distinct data from blocks and build probabilistic_data_filter for blocks and segment
        NewBuildFastRoughF...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `bool`

```
        if constexpr (std::is_same_v<ValueType, BooleanT>) {
            // for boolean, only 0 and 1
            bool have_0 = false;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `boolean`

```
        if constexpr (std::is_same_v<ValueType, BooleanT>) {
            // for boolean, only 0 and 1
            bool have_0 = false;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `break`

```
                BuildFilter<BooleanT>(arg, build_min_max_filter, build_bloom_filter);
                break;
            }
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `buffer_manager`

```
import :logger;
import :buffer_manager;
import :column_vector;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `build`

```

module infinity_core:build_fast_rough_filter_task.impl;

```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `build_bloom_filter`

```
        // check column def
        bool build_bloom_filter = can_build_probabilistic_data_filter and column_def->build_bloom_filter_;
        bool no...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `build_bloom_filter_`

```
        // check column def
        bool build_bloom_filter = can_build_probabilistic_data_filter and column_def->build_bloom_filter_;
        bool no...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `build_fast_rough_filter_task`

```

module infinity_core:build_fast_rough_filter_task.impl;

```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `build_min_max_filter`

```
        bool can_build_probabilistic_data_filter = data_type_ptr->SupportBloomFilter();
        bool build_min_max_filter = can_build_min_max_data_fil...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `building`

```
    auto segment_filters = BuildingSegmentFastFilters::Make(segment_meta);
    // step 1. when building minmax, set timestamp
    segment_filters->Che...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `byte_cnt`

```
                    // need to access data
                    auto [byte_cnt, remain_cnt] = std::div(block_off, 8);
                    bool val = u8...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `CanBuildBloomFilter`

```

template <CanBuildBloomFilter ValueType>
void BuildFastRoughFilterTask::BuildOnlyBloomFilter(NewBuildFastRoughFilterArg &arg) {
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `CanBuildMinMaxFilter`

```

template <CanBuildMinMaxFilter ValueType>
void BuildFastRoughFilterTask::BuildOnlyMinMaxFilter(NewBuildFastRoughFilterArg &arg) {
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `CanBuildMinMaxFilterAndBloomFilter`

```

template <CanBuildMinMaxFilterAndBloomFilter ValueType>
void BuildFastRoughFilterTask::BuildMinMaxAndBloomFilter(NewBuildFastRoughFilterArg &arg) {
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `CheckAndSetSegmentHaveStartedBuildMinMaxFilterTask`

```

void BuildingSegmentFastFilters::CheckAndSetSegmentHaveStartedBuildMinMaxFilterTask() {
    TxnTimeStamp begin_ts = segment_meta_->begin_ts();
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `ColumnID`

```
NewBuildFastRoughFilterArg::NewBuildFastRoughFilterArg(SegmentMeta *segment_meta,
                                                       ColumnID colu...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `ColumnMeta`

```
        }
        ColumnMeta column_meta(arg.column_id_, block_meta);
        ColumnVector column_vector;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `ColumnVector`

```
        ColumnMeta column_meta(arg.column_id_, block_meta);
        ColumnVector column_vector;
        status = NewCatalog::GetColumnVector(column_me...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `ColumnVectorMode`

```
        ColumnVector column_vector;
        status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), block_row_cnt, ColumnVecto...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `ConvertValueToU64`

```
                BooleanT false_val(false);
                input_data.push_back(ConvertValueToU64(false_val));
            }
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `can_build_min_max_data_filter`

```
        auto &data_type_ptr = column_def->type();
        bool can_build_min_max_data_filter = data_type_ptr->SupportMinMaxFilter();
        bool can_...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `can_build_probabilistic_data_filter`

```
        bool can_build_min_max_data_filter = data_type_ptr->SupportMinMaxFilter();
        bool can_build_probabilistic_data_filter = data_type_ptr->S...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `cannot`

```
            case LogicalType::kDecimal: {
                // TODO: DecimalT only support "==", cannot support MinMaxDataFilter
                BuildFi...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `case`

```
        switch (data_type_ptr->type()) {
            case LogicalType::kBoolean: {
                BuildFilter<BooleanT>(arg, build_min_max_filter, bu...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `check`

```
        BlockMeta block_meta(block_id, *arg.segment_meta_);
        // check row count
        auto [block_row_cnt, status] = block_meta.GetRowCnt1();
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `class`

```
import :fast_rough_filter;
import :filter_value_type_classification;
import :new_catalog;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `clear`

```
        }
        // clear
        input_data.clear();
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `collect`

```
        std::swap(arg.distinct_keys_, arg.distinct_keys_backup_);
        // step 2. collect data in row
        NewTxnGetVisibleRangeState visit_stat...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `column`

```
import :buffer_manager;
import :column_vector;
import :value;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `column_count`

```

void BuildingSegmentFastFilters::SetSegmentBeginBuildMinMaxFilterTask(u32 column_count) {
    ApplyToAllFastRoughFilterInSegment([column_count](FastR...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `column_def`

```
        ColumnVector column_vector;
        status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), block_row_cnt, ColumnVecto...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `column_defs`

```
    {
        auto [column_defs, status] = segment_meta->table_meta().GetColumnDefs();
        if (!status.ok()) {
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `column_id`

```
NewBuildFastRoughFilterArg::NewBuildFastRoughFilterArg(SegmentMeta *segment_meta,
                                                       ColumnID colu...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `column_id_`

```
                                                       BuildingSegmentFastFilters *segment_filters)
    : segment_meta_(segment_meta), column_id_(colu...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `column_idx`

```

    for (size_t column_idx = 0; column_idx < column_defs->size(); ++column_idx) {
        // step 2.1. check data type
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `column_vector`

```
import :buffer_manager;
import :column_vector;
import :value;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `commit_ts`

```
    TxnTimeStamp begin_ts = arg.segment_meta_->begin_ts();
    TxnTimeStamp commit_ts = arg.segment_meta_->commit_ts();
    auto [block_ids_ptr, statu...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `const`

```
public:
    static constexpr infinity::InnerMinMaxDataFilterVarcharType lowest() { return infinity::InnerMinMaxDataFilterVarcharType::lowest(); };
   ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `constexpr`

```
public:
    static constexpr infinity::InnerMinMaxDataFilterVarcharType lowest() { return infinity::InnerMinMaxDataFilterVarcharType::lowest(); };
   ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `continue`

```
            // skip empty block
            continue;
        }
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `count`

```

inline void Advance(TotalRowCount &total_row_count_handler) {
    if (++total_row_count_handler.total_row_count_read_ > total_row_count_handler.total...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
    if (!arg.distinct_keys_) {
        size_t total_row_count_in_segment = block_ids_ptr->size() * DEFAULT_BLOCK_CAPACITY;
        arg.distinct_keys_ ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `DateT`

```
template <>
class std::numeric_limits<infinity::DateT> {
public:
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `DateTimeT`

```
template <>
class std::numeric_limits<infinity::DateTimeT> {
public:
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `DecimalT`

```
            case LogicalType::kDecimal: {
                // TODO: DecimalT only support "==", cannot support MinMaxDataFilter
                BuildFi...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `DoubleT`

```
            case LogicalType::kDouble: {
                BuildFilter<DoubleT>(arg, build_min_max_filter, build_bloom_filter);
                break;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `data`

```
import :block_column_iter;
import :probabilistic_data_filter;
import :min_max_data_filter;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `data_type_ptr`

```

        auto &data_type_ptr = column_def->type();
        bool can_build_min_max_data_filter = data_type_ptr->SupportMinMaxFilter();
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `def`

```
import :status;
import :default_values;

```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `default`

```
import :status;
import :default_values;

```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `default_values`

```
import :status;
import :default_values;

```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `deprecate`

```

// deprecate except this
void BuildFastRoughFilterTask::ExecuteOnNewSealedSegment(SegmentMeta *segment_meta) {
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `distinct`

```
                                                       ColumnID column_id,
                                                       std::unique_ptr<u64[...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `distinct_count_`

```
        // step 5. merge u64 distinct key array
        arg.distinct_count_ = std::set_union(arg.distinct_keys_backup_.get(),
                        ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `distinct_keys`

```
                                                       ColumnID column_id,
                                                       std::unique_ptr<u64[...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `distinct_keys_`

```
                                                       std::unique_ptr<u64[]> &distinct_keys,
                                                       s...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `distinct_keys_backup`

```
                                                       std::unique_ptr<u64[]> &distinct_keys,
                                                       s...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `distinct_keys_backup_`

```
                                                       BuildingSegmentFastFilters *segment_filters)
    : segment_meta_(segment_meta), column_id_(colu...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `div`

```
                    // need to access data
                    auto [byte_cnt, remain_cnt] = std::div(block_off, 8);
                    bool val = u8...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `duplicate`

```
        }
        // step 3. sort data and remove duplicate
        std::sort(input_data.begin(), input_data.end());
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)


## E

### `ExecuteInner`

```
    // step 3. build filter
    ExecuteInner(segment_meta, segment_filters.get());
    // step 4. set finish build MinMax atomic flag
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `ExecuteOnNewSealedSegment`

```
// deprecate except this
void BuildFastRoughFilterTask::ExecuteOnNewSealedSegment(SegmentMeta *segment_meta) {
    LOG_TRACE(fmt::format("BuildFastRou...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `else`

```
                        have_1 = true;
                    } else {
                        have_0 = true;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `emplace`

```
    for (BlockID block_id : *block_ids_ptr) {
        segment_filters->block_filters_.emplace(block_id, std::make_shared<FastRoughFilter>());
    }
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `empty`

```
        if (block_row_cnt == 0) {
            // skip empty block
            continue;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `end`

```
void UpdateMin(InnerMinMaxDataFilterVarcharType &min, const std::string &input_str) {
    if (std::string_view input_str_view(input_str.begin(), input...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)


## F

### `FastRoughFilter`

```
    if (++total_row_count_handler.total_row_count_read_ > total_row_count_handler.total_row_count_in_segment_) {
        UnrecoverableError("BuildFast...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `FinishBuildMinMaxFilterTask`

```

void BuildingSegmentFastFilters::SetSegmentFinishBuildMinMaxFilterTask() {
    ApplyToAllFastRoughFilterInSegment([](FastRoughFilter *filter) { filte...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `FloatT`

```
            case LogicalType::kFloat: {
                BuildFilter<FloatT>(arg, build_min_max_filter, build_bloom_filter);
                break;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `false`

```
            // for boolean, only 0 and 1
            bool have_0 = false;
            bool have_1 = false;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `false_val`

```
            if (have_0) {
                BooleanT false_val(false);
                input_data.push_back(ConvertValueToU64(false_val));
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `fast`

```

module infinity_core:build_fast_rough_filter_task.impl;

```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `fast_rough_filter`

```

module infinity_core:build_fast_rough_filter_task.impl;

```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `filter`

```

module infinity_core:build_fast_rough_filter_task.impl;

```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `filter_value_type_classification`

```
import :fast_rough_filter;
import :filter_value_type_classification;
import :new_catalog;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `filters`

```

    auto segment_filters = std::make_unique<BuildingSegmentFastFilters>();
    segment_filters->segment_meta_ = segment_meta;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `finally`

```
    }
    // finally, build probabilistic_data_filter for segment
    auto segment_filter = arg.segment_filters_->segment_filter_;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `finish`

```
    ExecuteInner(segment_meta, segment_filters.get());
    // step 4. set finish build MinMax atomic flag
    segment_filters->SetSegmentFinishBuildMi...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `flag`

```
    ExecuteInner(segment_meta, segment_filters.get());
    // step 4. set finish build MinMax atomic flag
    segment_filters->SetSegmentFinishBuildMi...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `fmt`

```
void BuildFastRoughFilterTask::BuildOnlyBloomFilter(NewBuildFastRoughFilterArg &arg) {
    LOG_TRACE(fmt::format("BuildFastRoughFilterTask: BuildOnlyB...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `format`

```
void BuildFastRoughFilterTask::BuildOnlyBloomFilter(NewBuildFastRoughFilterArg &arg) {
    LOG_TRACE(fmt::format("BuildFastRoughFilterTask: BuildOnlyB...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `from`

```
        }
        // step 2.2. collect distinct data from blocks and build probabilistic_data_filter for blocks and segment
        NewBuildFastRoughF...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `func`

```

void BuildingSegmentFastFilters::ApplyToAllFastRoughFilterInSegment(std::invocable<FastRoughFilter *> auto func) {
    for (auto &[block_id, block_fi...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)


## G

### `GetBlockIDs1`

```
std::unique_ptr<BuildingSegmentFastFilters> BuildingSegmentFastFilters::Make(SegmentMeta *segment_meta) {
    auto [block_ids_ptr, status] = segment_m...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `GetBlockVisibleRange`

```
        NewTxnGetVisibleRangeState visit_state;
        status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts, commit_ts, visit_state);
     ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `GetColumnDefs`

```
    {
        auto [column_defs, status] = segment_meta->table_meta().GetColumnDefs();
        if (!status.ok()) {
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `GetColumnVector`

```
        ColumnVector column_vector;
        status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), block_row_cnt, ColumnVecto...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `GetRawPtr`

```
                } else {
                    const auto &val = *reinterpret_cast<const ValueType *>(column_vector.GetRawPtr(block_off));
             ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `GetRowCnt1`

```
        // check row count
        auto [block_row_cnt, status] = block_meta.GetRowCnt1();
        if (!status.ok()) {
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `GetStringView`

```
auto operator<=>(const InnerMinMaxDataFilterVarcharType &lhs, const InnerMinMaxDataFilterVarcharType &rhs) {
    return lhs.GetStringView() <=> rhs.Ge...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `GetValueByIndex`

```
                if constexpr (std::is_same_v<ValueType, VarcharT>) {
                    Value val = column_vector.GetValueByIndex(block_off);
       ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `GetVarchar`

```
                    Value val = column_vector.GetValueByIndex(block_off);
                    const std::string &str = val.GetVarchar();
             ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `get`

```
    for (auto &[block_id, block_filter] : block_filters_) {
        func(block_filter.get());
    }
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `get_column_def`

```
        ColumnVector column_vector;
        status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), block_row_cnt, ColumnVecto...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)


## H

### `HugeIntT`

```
template <>
class std::numeric_limits<infinity::HugeIntT> {
public:
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `have_0`

```
            // for boolean, only 0 and 1
            bool have_0 = false;
            bool have_1 = false;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `have_1`

```
            bool have_0 = false;
            bool have_1 = false;
            auto *u8_ptr = reinterpret_cast<const u8 *>(column_vector.data());
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)


## I

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `InnerMinMaxDataFilterInfo`

```
    TxnTimeStamp commit_ts = arg.segment_meta_->commit_ts();
    using MinMaxHelper = InnerMinMaxDataFilterInfo<ValueType>;
    using MinMaxInnerValue...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `InnerMinMaxDataFilterVarcharType`

```
template <>
class std::numeric_limits<infinity::InnerMinMaxDataFilterVarcharType> {
public:
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `InnerValueType`

```

template <typename InnerValueType>
void UpdateMin(InnerValueType &min, const InnerValueType &value) {
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `IntegerT`

```
            case LogicalType::kInteger: {
                BuildFilter<IntegerT>(arg, build_min_max_filter, build_bloom_filter);
                break;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `i32`

```
public:
    static constexpr infinity::DateT lowest() { return infinity::DateT(std::numeric_limits<i32>::lowest()); };
    static constexpr infinity::...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `i64`

```
    static constexpr infinity::HugeIntT lowest() {
        return infinity::HugeIntT(std::numeric_limits<i64>::lowest(), std::numeric_limits<i64>::low...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `impl`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `import`

```

import :build_fast_rough_filter_task;
import :infinity_exception;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:build_fast_rough_filter_task.impl;

```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:build_fast_rough_filter_task.impl;

```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `infinity_exception`

```
import :build_fast_rough_filter_task;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `init`

```

module infinity_core:build_fast_rough_filter_task.impl;

```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `inline`

```

inline void Advance(TotalRowCount &total_row_count_handler) {
    if (++total_row_count_handler.total_row_count_read_ > total_row_count_handler.total...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `input_data`

```
    }
    std::vector<u64> input_data; // for reuse
    for (BlockID block_id : *block_ids_ptr) {
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `input_distinct_count`

```
        std::sort(input_data.begin(), input_data.end());
        u32 input_distinct_count = std::unique(input_data.begin(), input_data.end()) - input_...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `input_str`

```

void UpdateMin(InnerMinMaxDataFilterVarcharType &min, const std::string &input_str) {
    if (std::string_view input_str_view(input_str.begin(), inpu...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `input_str_view`

```
void UpdateMin(InnerMinMaxDataFilterVarcharType &min, const std::string &input_str) {
    if (std::string_view input_str_view(input_str.begin(), input...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import logical_type;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `invocable`

```

void BuildingSegmentFastFilters::ApplyToAllFastRoughFilterInSegment(std::invocable<FastRoughFilter *> auto func) {
    for (auto &[block_id, block_fi...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `is_same_v`

```

        if constexpr (std::is_same_v<ValueType, BooleanT>) {
            // for boolean, only 0 and 1
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)


## J

### `job`

```
void BuildFastRoughFilterTask::BuildOnlyBloomFilter(NewBuildFastRoughFilterArg &arg) {
    LOG_TRACE(fmt::format("BuildFastRoughFilterTask: BuildOnlyB...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `key`

```
                                                       ColumnID column_id,
                                                       std::unique_ptr<u64[...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `LOG_TRACE`

```
void BuildFastRoughFilterTask::BuildOnlyBloomFilter(NewBuildFastRoughFilterArg &arg) {
    LOG_TRACE(fmt::format("BuildFastRoughFilterTask: BuildOnlyB...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `LogicalType`

```
        switch (data_type_ptr->type()) {
            case LogicalType::kBoolean: {
                BuildFilter<BooleanT>(arg, build_min_max_filter, bu...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `lhs`

```

auto operator<=>(const InnerMinMaxDataFilterVarcharType &lhs, const InnerMinMaxDataFilterVarcharType &rhs) {
    return lhs.GetStringView() <=> rhs.G...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :buffer_manager;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;

```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `lowest`

```
public:
    static constexpr infinity::InnerMinMaxDataFilterVarcharType lowest() { return infinity::InnerMinMaxDataFilterVarcharType::lowest(); };
   ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)


## M

### `Make`

```

std::unique_ptr<BuildingSegmentFastFilters> BuildingSegmentFastFilters::Make(SegmentMeta *segment_meta) {
    auto [block_ids_ptr, status] = segment_...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `MinMax`

```
template <>
class std::numeric_limits<infinity::InnerMinMaxDataFilterVarcharType> {
public:
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `MinMaxDataFilter`

```
template <>
class std::numeric_limits<infinity::InnerMinMaxDataFilterVarcharType> {
public:
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `MinMaxHelper`

```
    TxnTimeStamp commit_ts = arg.segment_meta_->commit_ts();
    using MinMaxHelper = InnerMinMaxDataFilterInfo<ValueType>;
    using MinMaxInnerValue...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `MinMaxInnerValueType`

```
    using MinMaxHelper = InnerMinMaxDataFilterInfo<ValueType>;
    using MinMaxInnerValueType = MinMaxHelper::InnerValueType;
    // step 0. prepare m...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `make_shared`

```
    segment_filters->segment_meta_ = segment_meta;
    segment_filters->segment_filter_ = std::make_shared<FastRoughFilter>();
    for (BlockID block_...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `make_unique`

```

    auto segment_filters = std::make_unique<BuildingSegmentFastFilters>();
    segment_filters->segment_meta_ = segment_meta;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `make_unique_for_overwrite`

```
        size_t total_row_count_in_segment = block_ids_ptr->size() * DEFAULT_BLOCK_CAPACITY;
        arg.distinct_keys_ = std::make_unique_for_overwrit...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `max`

```
import :probabilistic_data_filter;
import :min_max_data_filter;
import :fast_rough_filter;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `merge`

```
        block_filter->BuildProbabilisticDataFilter(begin_ts, arg.column_id_, input_data.data(), input_distinct_count);
        // step 5. merge u64 di...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `message`

```
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `min`

```
import :probabilistic_data_filter;
import :min_max_data_filter;
import :fast_rough_filter;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `min_max_data_filter`

```
import :probabilistic_data_filter;
import :min_max_data_filter;
import :fast_rough_filter;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `minmax`

```
    auto segment_filters = BuildingSegmentFastFilters::Make(segment_meta);
    // step 1. when building minmax, set timestamp
    segment_filters->Che...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `move`

```
        }
        // step 3. sort data and remove duplicate
        std::sort(input_data.begin(), input_data.end());
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)


## N

### `NewBuildFastRoughFilterArg`

```

NewBuildFastRoughFilterArg::NewBuildFastRoughFilterArg(SegmentMeta *segment_meta,
                                                       ColumnID col...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `NewCatalog`

```
        ColumnVector column_vector;
        status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), block_row_cnt, ColumnVecto...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `NewTxnBlockVisitor`

```
        }
        NewTxnBlockVisitor block_visitor(&visit_state);

```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `NewTxnGetVisibleRangeState`

```
        // step 2. collect data in row
        NewTxnGetVisibleRangeState visit_state;
        status = NewCatalog::GetBlockVisibleRange(block_meta, b...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `Next`

```
            auto *u8_ptr = reinterpret_cast<const u8 *>(column_vector.data());
            for (auto block_off_opt = block_visitor.Next(); block_off_o...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `necessary`

```
    if (std::string_view input_str_view(input_str.begin(), input_str.end()); input_str_view < min.GetStringView()) {
        // update min, truncate i...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `need`

```
                if (!have_0 or !have_1) {
                    // need to access data
                    auto [byte_cnt, remain_cnt] = std::div(block_...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `new_catalog`

```
import :filter_value_type_classification;
import :new_catalog;
import :segment_meta;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `no_skip`

```
        bool build_bloom_filter = can_build_probabilistic_data_filter and column_def->build_bloom_filter_;
        bool no_skip = build_min_max_filter...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `non`

```
        if (!no_skip) {
            // skip non-support data type
            continue;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `nullptr`

```
void BuildFastRoughFilterTask::ExecuteInner(SegmentMeta *segment_meta, BuildingSegmentFastFilters *segment_filters) {
    std::unique_ptr<u64[]> disti...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `numeric_limits`

```
template <>
class std::numeric_limits<infinity::InnerMinMaxDataFilterVarcharType> {
public:
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)


## O

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `only`

```
        if constexpr (std::is_same_v<ValueType, BooleanT>) {
            // for boolean, only 0 and 1
            bool have_0 = false;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `operator`

```

auto operator<=>(const InnerMinMaxDataFilterVarcharType &lhs, const InnerMinMaxDataFilterVarcharType &rhs) {
    return lhs.GetStringView() <=> rhs.G...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `overflow`

```
    if (++total_row_count_handler.total_row_count_read_ > total_row_count_handler.total_row_count_in_segment_) {
        UnrecoverableError("BuildFast...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)


## P

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `prepare`

```
    using MinMaxInnerValueType = MinMaxHelper::InnerValueType;
    // step 0. prepare min and max value
    MinMaxInnerValueType segment_min_value = s...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `probabilistic_data_filter`

```
import :block_column_iter;
import :probabilistic_data_filter;
import :min_max_data_filter;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `public`

```
class std::numeric_limits<infinity::InnerMinMaxDataFilterVarcharType> {
public:
    static constexpr infinity::InnerMinMaxDataFilterVarcharType lowest...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `push_back`

```
                BooleanT false_val(false);
                input_data.push_back(ConvertValueToU64(false_val));
            }
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)


## R

### `reinterpret_cast`

```
            bool have_1 = false;
            auto *u8_ptr = reinterpret_cast<const u8 *>(column_vector.data());
            for (auto block_off_opt = ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `remain_cnt`

```
                    // need to access data
                    auto [byte_cnt, remain_cnt] = std::div(block_off, 8);
                    bool val = u8...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `remove`

```
        }
        // step 3. sort data and remove duplicate
        std::sort(input_data.begin(), input_data.end());
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `return`

```
public:
    static constexpr infinity::InnerMinMaxDataFilterVarcharType lowest() { return infinity::InnerMinMaxDataFilterVarcharType::lowest(); };
   ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `reuse`

```
    }
    std::vector<u64> input_data; // for reuse
    for (BlockID block_id : *block_ids_ptr) {
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `rhs`

```

auto operator<=>(const InnerMinMaxDataFilterVarcharType &lhs, const InnerMinMaxDataFilterVarcharType &rhs) {
    return lhs.GetStringView() <=> rhs.G...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `rough`

```

module infinity_core:build_fast_rough_filter_task.impl;

```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `row`

```

inline void Advance(TotalRowCount &total_row_count_handler) {
    if (++total_row_count_handler.total_row_count_read_ > total_row_count_handler.total...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)


## S

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `SegmentMeta`

```

std::unique_ptr<BuildingSegmentFastFilters> BuildingSegmentFastFilters::Make(SegmentMeta *segment_meta) {
    auto [block_ids_ptr, status] = segment_...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `SetFastRoughFilter`

```
        BlockMeta block_meta(block_id, *segment_meta_);
        if (auto status = block_meta.SetFastRoughFilter(block_filter); !status.ok()) {
       ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `SetFilter`

```

void BuildingSegmentFastFilters::SetFilter() {
    for (auto &[block_id, block_filter] : block_filters_) {
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `SetHaveStartedMinMaxFilterBuildTask`

```
    TxnTimeStamp begin_ts = segment_meta_->begin_ts();
    ApplyToAllFastRoughFilterInSegment([begin_ts](FastRoughFilter *filter) { filter->SetHaveSta...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `SetSegmentBeginBuildMinMaxFilterTask`

```

void BuildingSegmentFastFilters::SetSegmentBeginBuildMinMaxFilterTask(u32 column_count) {
    ApplyToAllFastRoughFilterInSegment([column_count](FastR...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `SetSegmentFinishBuildMinMaxFilterTask`

```

void BuildingSegmentFastFilters::SetSegmentFinishBuildMinMaxFilterTask() {
    ApplyToAllFastRoughFilterInSegment([](FastRoughFilter *filter) { filte...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `SetToTruncate`

```
        // update min, truncate if necessary
        min.SetToTruncate(input_str_view);
    }
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `SmallIntT`

```
            case LogicalType::kSmallInt: {
                BuildFilter<SmallIntT>(arg, build_min_max_filter, build_bloom_filter);
                brea...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `SupportBloomFilter`

```
        bool can_build_min_max_data_filter = data_type_ptr->SupportMinMaxFilter();
        bool can_build_probabilistic_data_filter = data_type_ptr->S...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `SupportMinMaxFilter`

```
        auto &data_type_ptr = column_def->type();
        bool can_build_min_max_data_filter = data_type_ptr->SupportMinMaxFilter();
        bool can_...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `segment`

```
import :new_catalog;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `segment_filter`

```

    auto segment_filters = std::make_unique<BuildingSegmentFastFilters>();
    segment_filters->segment_meta_ = segment_meta;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `segment_filter_`

```
    segment_filters->segment_meta_ = segment_meta;
    segment_filters->segment_filter_ = std::make_shared<FastRoughFilter>();
    for (BlockID block_...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `segment_filters`

```

    auto segment_filters = std::make_unique<BuildingSegmentFastFilters>();
    segment_filters->segment_meta_ = segment_meta;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `segment_filters_`

```
    : segment_meta_(segment_meta), column_id_(column_id), distinct_keys_(distinct_keys), distinct_keys_backup_(distinct_keys_backup),
      segment_fi...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `segment_id`

```
void BuildFastRoughFilterTask::ExecuteOnNewSealedSegment(SegmentMeta *segment_meta) {
    LOG_TRACE(fmt::format("BuildFastRoughFilterTask: build fast ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `segment_max_value`

```
    MinMaxInnerValueType segment_min_value = std::numeric_limits<MinMaxInnerValueType>::max();
    MinMaxInnerValueType segment_max_value = std::numer...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `segment_meta`

```
import :new_catalog;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `segment_meta_`

```
    auto segment_filters = std::make_unique<BuildingSegmentFastFilters>();
    segment_filters->segment_meta_ = segment_meta;
    segment_filters->seg...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `segment_min_value`

```
    // step 0. prepare min and max value
    MinMaxInnerValueType segment_min_value = std::numeric_limits<MinMaxInnerValueType>::max();
    MinMaxInne...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `set`

```
            for (auto block_off_opt = block_visitor.Next(); block_off_opt; block_off_opt = block_visitor.Next()) {
                BlockOffset block_o...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `set_union`

```
        // step 5. merge u64 distinct key array
        arg.distinct_count_ = std::set_union(arg.distinct_keys_backup_.get(),
                        ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `size`

```
    if (!arg.distinct_keys_) {
        size_t total_row_count_in_segment = block_ids_ptr->size() * DEFAULT_BLOCK_CAPACITY;
        arg.distinct_keys_ ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `size_t`

```
    if (!arg.distinct_keys_) {
        size_t total_row_count_in_segment = block_ids_ptr->size() * DEFAULT_BLOCK_CAPACITY;
        arg.distinct_keys_ ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `skip`

```
        if (block_row_cnt == 0) {
            // skip empty block
            continue;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `sort`

```
        }
        // step 3. sort data and remove duplicate
        std::sort(input_data.begin(), input_data.end());
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `static`

```
public:
    static constexpr infinity::InnerMinMaxDataFilterVarcharType lowest() { return infinity::InnerMinMaxDataFilterVarcharType::lowest(); };
   ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `status`

```
import :table_meta;
import :status;
import :default_values;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `step`

```
        }
        // step 1. swap arg.distinct_keys_ and arg.distinct_keys_backup_
        std::swap(arg.distinct_keys_, arg.distinct_keys_backup_);
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `step2`

```
    segment_filters->CheckAndSetSegmentHaveStartedBuildMinMaxFilterTask();
    // step2. when building minmax, init filters to size of column_count
  ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `str`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `string`

```

void UpdateMin(InnerMinMaxDataFilterVarcharType &min, const std::string &input_str) {
    if (std::string_view input_str_view(input_str.begin(), inpu...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `string_view`

```
void UpdateMin(InnerMinMaxDataFilterVarcharType &min, const std::string &input_str) {
    if (std::string_view input_str_view(input_str.begin(), input...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `support`

```
        if (!no_skip) {
            // skip non-support data type
            continue;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `swap`

```
        }
        // step 1. swap arg.distinct_keys_ and arg.distinct_keys_backup_
        std::swap(arg.distinct_keys_, arg.distinct_keys_backup_);
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `switch`

```
        NewBuildFastRoughFilterArg arg(segment_meta, column_idx, distinct_keys, distinct_keys_backup, segment_filters);
        switch (data_type_ptr-...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)


## T

### `TODO`

```
            case LogicalType::kDecimal: {
                // TODO: DecimalT only support "==", cannot support MinMaxDataFilter
                BuildFi...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `TimeT`

```
template <>
class std::numeric_limits<infinity::TimeT> {
public:
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `TimestampT`

```
template <>
class std::numeric_limits<infinity::TimestampT> {
public:
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `TinyIntT`

```
            case LogicalType::kTinyInt: {
                BuildFilter<TinyIntT>(arg, build_min_max_filter, build_bloom_filter);
                break;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `TotalRowCount`

```

inline void Advance(TotalRowCount &total_row_count_handler) {
    if (++total_row_count_handler.total_row_count_read_ > total_row_count_handler.total...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `TxnTimeStamp`

```
void BuildingSegmentFastFilters::CheckAndSetSegmentHaveStartedBuildMinMaxFilterTask() {
    TxnTimeStamp begin_ts = segment_meta_->begin_ts();
    App...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :status;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `template`

```

template <>
class std::numeric_limits<infinity::InnerMinMaxDataFilterVarcharType> {
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `timestamp`

```
    auto segment_filters = BuildingSegmentFastFilters::Make(segment_meta);
    // step 1. when building minmax, set timestamp
    segment_filters->Che...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `total_row_count`

```

inline void Advance(TotalRowCount &total_row_count_handler) {
    if (++total_row_count_handler.total_row_count_read_ > total_row_count_handler.total...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `total_row_count_handler`

```

inline void Advance(TotalRowCount &total_row_count_handler) {
    if (++total_row_count_handler.total_row_count_read_ > total_row_count_handler.total...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `total_row_count_in_segment`

```
inline void Advance(TotalRowCount &total_row_count_handler) {
    if (++total_row_count_handler.total_row_count_read_ > total_row_count_handler.total_...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `total_row_count_in_segment_`

```
inline void Advance(TotalRowCount &total_row_count_handler) {
    if (++total_row_count_handler.total_row_count_read_ > total_row_count_handler.total_...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `total_row_count_read_`

```
inline void Advance(TotalRowCount &total_row_count_handler) {
    if (++total_row_count_handler.total_row_count_read_ > total_row_count_handler.total_...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `true`

```
                    if (val) {
                        have_1 = true;
                    } else {
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `true_val`

```
            if (have_1) {
                BooleanT true_val(true);
                input_data.push_back(ConvertValueToU64(true_val));
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `truncate`

```
    if (std::string_view input_str_view(input_str.begin(), input_str.end()); input_str_view < min.GetStringView()) {
        // update min, truncate i...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `type`

```
import :fast_rough_filter;
import :filter_value_type_classification;
import :new_catalog;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `typename`

```

template <typename InnerValueType>
void UpdateMin(InnerValueType &min, const InnerValueType &value) {
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)


## U

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (++total_row_count_handler.total_row_count_read_ > total_row_count_handler.total_row_count_in_segment_) {
        UnrecoverableError("BuildFast...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `UpdateMax`

```
template <typename InnerValueType>
void UpdateMax(InnerValueType &max, const InnerValueType &value) {
    if (value > max) {
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `UpdateMin`

```
template <typename InnerValueType>
void UpdateMin(InnerValueType &min, const InnerValueType &value) {
    if (value < min) {
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `u32`

```

void BuildingSegmentFastFilters::SetSegmentBeginBuildMinMaxFilterTask(u32 column_count) {
    ApplyToAllFastRoughFilterInSegment([column_count](FastR...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `u64`

```
                                                       ColumnID column_id,
                                                       std::unique_ptr<u64[...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `u8`

```
            bool have_1 = false;
            auto *u8_ptr = reinterpret_cast<const u8 *>(column_vector.data());
            for (auto block_off_opt = ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `u8_ptr`

```
            bool have_1 = false;
            auto *u8_ptr = reinterpret_cast<const u8 *>(column_vector.data());
            for (auto block_off_opt = ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `unique`

```

std::unique_ptr<BuildingSegmentFastFilters> BuildingSegmentFastFilters::Make(SegmentMeta *segment_meta) {
    auto [block_ids_ptr, status] = segment_...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `unique_ptr`

```

std::unique_ptr<BuildingSegmentFastFilters> BuildingSegmentFastFilters::Make(SegmentMeta *segment_meta) {
    auto [block_ids_ptr, status] = segment_...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `unsupported`

```
            default: {
                UnrecoverableError("BuildFastRoughFilterTask: unsupported data type");
            }
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `update`

```
    if (std::string_view input_str_view(input_str.begin(), input_str.end()); input_str_view < min.GetStringView()) {
        // update min, truncate i...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `using`

```
    TxnTimeStamp commit_ts = arg.segment_meta_->commit_ts();
    using MinMaxHelper = InnerMinMaxDataFilterInfo<ValueType>;
    using MinMaxInnerValue...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)


## V

### `Value`

```

template <typename InnerValueType>
void UpdateMin(InnerValueType &min, const InnerValueType &value) {
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `ValueType`

```

template <typename InnerValueType>
void UpdateMin(InnerValueType &min, const InnerValueType &value) {
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `VarcharT`

```
template <>
class std::numeric_limits<infinity::InnerMinMaxDataFilterVarcharType> {
public:
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `val`

```
import :column_vector;
import :value;
import :block_column_iter;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :block_column_iter;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `vector`

```
import :buffer_manager;
import :column_vector;
import :value;
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `visit_state`

```
        // step 2. collect data in row
        NewTxnGetVisibleRangeState visit_state;
        status = NewCatalog::GetBlockVisibleRange(block_meta, b...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `void`

```
template <typename InnerValueType>
void UpdateMin(InnerValueType &min, const InnerValueType &value) {
    if (value < min) {
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `when`

```
    auto segment_filters = BuildingSegmentFastFilters::Make(segment_meta);
    // step 1. when building minmax, set timestamp
    segment_filters->Che...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](build_fast_rough_filter_task_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
