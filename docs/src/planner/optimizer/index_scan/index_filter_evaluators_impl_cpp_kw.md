# Keywords Index: index_filter_evaluators_impl.cpp

**Source:** `src/planner/optimizer/index_scan/index_filter_evaluators_impl.cpp`
**Total Keywords:** 500

---


## A

### `AND`

```
    }
    auto result = std::make_unique<IndexFilterEvaluatorAND>();
    result->secondary_index_evaluators_ = std::move(secondary_index_evaluators);
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Add`

```

void AddToFulltextEvaluator(std::unique_ptr<IndexFilterEvaluatorFulltext> &target_fulltext_evaluator,
                            std::vector<std::un...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `AddToFulltextEvaluator`

```

void AddToFulltextEvaluator(std::unique_ptr<IndexFilterEvaluatorFulltext> &target_fulltext_evaluator,
                            std::vector<std::un...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Already`

```
    if (after_optimize_.test(std::memory_order_acquire)) {
        UnrecoverableError(std::format("{}: Already optimized!", __func__));
    }
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `And`

```
//
// case IndexFilterEvaluator::Type::kAnd:
// case IndexFilterEvaluator::Type::kOr:
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `AndQueryNode`

```
                // merge two node
                auto new_node = std::make_unique<AndQueryNode>();
                new_node->Add(std::move(target_ful...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `according`

```
// true: use evaluators
// false: return all true / all false according to op
bool SimplifySecondaryIndexEvaluators(std::vector<std::unique_ptr<IndexF...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `add`

```

            // For each key in range, add its offsets to the result
            for (auto it = begin_it; it != end_it; ++it) {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `after_optimize_`

```
void IndexFilterEvaluatorFulltext::OptimizeQueryTree() {
    if (after_optimize_.test(std::memory_order_acquire)) {
        UnrecoverableError(std::fo...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `all`

```

// all cases for candidates:
//
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `approach`

```
        if constexpr (std::is_same_v<CardinalityTag, HighCardinalityTag>) {
            // High cardinality: use traditional approach
            cons...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `approximate`

```
        const auto [begin_val, end_val] = interval_range;
        // 1. search PGM and get approximate search range
        // result:
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `arg_tuple`

```
        const auto [begin_val, end_val] = interval_range;
        std::tuple<u32, KeyType, KeyType> arg_tuple = {segment_row_count_, begin_val, end_va...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `auto`

```
                // merge two node
                auto new_node = std::make_unique<AndQueryNode>();
                new_node->Add(std::move(target_ful...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `BaseExpression`

```

    IndexFilterEvaluatorSecondaryT(const BaseExpression *src_expr,
                                   const ColumnID column_id,
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Begin`

```
        } else {
            auto roaring_begin = result.Begin();
            const auto &roaring_end = result.End();
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `BigIntT`

```
        case LogicalType::kBigInt: {
            return IndexFilterEvaluatorSecondaryT<BigIntT>::Make(src_expr, column_id, new_secondary_index, compar...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Bitmap`

```
        } else {
            // Low cardinality: use RoaringBitmap approach
            const auto [begin_val, end_val] = current_range_;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Bitmask`

```

    Bitmask Evaluate(SegmentID segment_id, SegmentOffset segment_row_count) const override;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `BufferHandle`

```
    u32 GetResultCnt(const std::pair<KeyType, KeyType> interval_range) override {
        std::optional<BufferHandle> index_handle;
        const Seco...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `BufferObj`

```
    const u32 segment_row_count_;
    BufferObj *index_buffer_ = nullptr;
    const SecondaryIndexDataBase<CardinalityTag> *index_ = nullptr;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `back_v`

```
        if (op == Type::kOr) {
            auto back_v = std::min(*self_it, *other_it);
            while (self_it != self_end || other_it != other_en...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `backward`

```
        } else {
            // search backward
            auto test_begin_pos = begin_pos;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `base`

```

            // Get unique keys count and pointer through base class interface
            u32 unique_key_count = index->GetUniqueKeyCount();
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `begin`

```
            target_fulltext_evaluator->src_filter_fulltext_expressions_.insert(target_fulltext_evaluator->src_filter_fulltext_expressions_.end(),
    ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `begin_approx_pos`

```
        // NOTICE: but the range may not include the complete [start, end] range
        const auto [begin_approx_pos, begin_lower, begin_upper] = ind...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `begin_it`

```
            // Find keys in range [begin_val, end_val]
            auto begin_it = std::lower_bound(unique_keys, unique_keys + unique_key_count, begin...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `begin_lower`

```
        // NOTICE: but the range may not include the complete [start, end] range
        const auto [begin_approx_pos, begin_lower, begin_upper] = ind...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `begin_pos`

```
    const SecondaryIndexDataBase<CardinalityTag> *index_ = nullptr;
    u32 begin_pos_ = 0;
    u32 end_pos_ = 0;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `begin_pos_`

```
    const SecondaryIndexDataBase<CardinalityTag> *index_ = nullptr;
    u32 begin_pos_ = 0;
    u32 end_pos_ = 0;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `begin_rowid`

```
    result.SetAllFalse();
    const RowID begin_rowid(segment_id, 0);
    const RowID end_rowid(segment_id, segment_row_count);
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `begin_upper`

```
        // NOTICE: but the range may not include the complete [start, end] range
        const auto [begin_approx_pos, begin_lower, begin_upper] = ind...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `begin_val`

```
            // Low cardinality: use RoaringBitmap approach
            const auto [begin_val, end_val] = current_range_;
            const auto index_...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `bitmap`

```
import :index_filter_evaluators;
import :roaring_bitmap;
import :secondary_index_data;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `bm25_params_`

```
    const RowID end_rowid(segment_id, segment_row_count);
    const CreateSearchParams params{table_info_, index_reader_.get(), early_term_algo_, ft_s...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `bool`

```
// false: return all true / all false according to op
bool SimplifySecondaryIndexEvaluators(std::vector<std::unique_ptr<IndexFilterEvaluatorSecondary>...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `bound`

```
            // Find keys in range [begin_val, end_val]
            auto begin_it = std::lower_bound(unique_keys, unique_keys + unique_key_count, begin...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `break`

```
                UnrecoverableError("Check type first!");
                break;
            }
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `buffer_handle`

```
import :buffer_obj;
import :buffer_handle;
import :filter_expression_push_down;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `buffer_obj`

```
import :secondary_index_in_mem;
import :buffer_obj;
import :buffer_handle;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `but`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `CardinalityTag`

```

template <typename ColumnValueType, typename CardinalityTag>
struct TrunkReader {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Check`

```
            case Type::kInvalid: {
                UnrecoverableError("Check type first!");
                break;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `ChunkID`

```
    std::vector<std::unique_ptr<TrunkReader<ColumnValueType, HighCardinalityTag>>> trunk_readers;
    auto [chunk_ids_ptr, status] = index_meta->GetCh...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `ChunkIndexMeta`

```
    for (ChunkID chunk_id : *chunk_ids_ptr) {
        ChunkIndexMeta chunk_index_meta(chunk_id, *index_meta);
        BufferObj *index_buffer = nullpt...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `ColumnDef`

```
                                                                                   const Value &val) {
    ColumnDef *column_def;
    auto [column_def...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `ColumnID`

```
    }
    std::map<ColumnID, std::vector<std::unique_ptr<IndexFilterEvaluatorSecondary>>> classify_evaluators;
    for (auto &evaluator : evaluators) ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `ColumnValueT`

```

template <typename ColumnValueT>
ConvertToOrderedType<ColumnValueT> GetOrderedV(const Value &val) {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `ColumnValueType`

```

template <typename ColumnValueType, typename CardinalityTag>
struct TrunkReader {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `ConvertToOrderedKeyValue`

```
ConvertToOrderedType<ColumnValueT> GetOrderedV(const Value &val) {
    return ConvertToOrderedKeyValue(val.GetValue<ColumnValueT>());
}
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `ConvertToOrderedType`

```
template <typename ColumnValueT>
ConvertToOrderedType<ColumnValueT> GetOrderedV(const Value &val) {
    return ConvertToOrderedKeyValue(val.GetValue<C...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `CountFalse`

```
        result.MergeOr(child_result);
        if (result.CountFalse() == 0) {
            // full now
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `CountTrue`

```
        result.MergeAnd(child_result);
        if (result.CountTrue() == 0) {
            // empty now
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `CreateSearch`

```
    const RowID end_rowid(segment_id, segment_row_count);
    const CreateSearchParams params{table_info_, index_reader_.get(), early_term_algo_, ft_s...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `CreateSearchParams`

```
    const RowID end_rowid(segment_id, segment_row_count);
    const CreateSearchParams params{table_info_, index_reader_.get(), early_term_algo_, ft_s...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `calculation`

```
    for (auto &trunk_reader : trunk_readers) {
        // real calculation is done here
        if (const auto part_result_size = trunk_reader->GetRes...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `can`

```

// all cases for candidates:
//
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `candidates`

```

// all cases for candidates:
//
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `cardinality`

```
        if constexpr (std::is_same_v<CardinalityTag, HighCardinalityTag>) {
            // High cardinality: use traditional approach
            cons...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `case`

```

// all cases for candidates:
//
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `cases`

```

// all cases for candidates:
//
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `cbegin`

```
        std::vector<std::pair<SecondaryIndexOrderedT, SecondaryIndexOrderedT>> new_start_end_pairs;
        auto self_it = secondary_index_start_end_p...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `cend`

```
        auto other_it = other_start_end_pairs.cbegin();
        const auto self_end = secondary_index_start_end_pairs_.cend();
        const auto othe...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `char`

```
template <>
ConvertToOrderedType<VarcharT> GetOrderedV<VarcharT>(const Value &val) {
    const std::string &str = val.GetVarchar();
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `chi`

```
void AddToFulltextEvaluator(std::unique_ptr<IndexFilterEvaluatorFulltext> &target_fulltext_evaluator,
                            std::vector<std::uni...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `child`

```
void AddToFulltextEvaluator(std::unique_ptr<IndexFilterEvaluatorFulltext> &target_fulltext_evaluator,
                            std::vector<std::uni...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `child_logical`

```
                // flatten all children
                std::unique_ptr<IndexFilterEvaluatorLogicalChildren> child_logical(
                    static...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `child_result`

```
    for (const auto &child : secondary_index_evaluators_) {
        const auto child_result = child->Evaluate(segment_id, segment_row_count);
        ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `children`

```
void AddToFulltextEvaluator(std::unique_ptr<IndexFilterEvaluatorFulltext> &target_fulltext_evaluator,
                            std::vector<std::uni...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `chunk_id`

```
    std::vector<std::unique_ptr<TrunkReader<ColumnValueType, HighCardinalityTag>>> trunk_readers;
    auto [chunk_ids_ptr, status] = index_meta->GetCh...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `chunk_ids_ptr`

```
    std::vector<std::unique_ptr<TrunkReader<ColumnValueType, HighCardinalityTag>>> trunk_readers;
    auto [chunk_ids_ptr, status] = index_meta->GetCh...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :mem_index;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `class`

```
    }
    std::map<ColumnID, std::vector<std::unique_ptr<IndexFilterEvaluatorSecondary>>> classify_evaluators;
    for (auto &evaluator : evaluators) ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `classify_evaluators`

```
    }
    std::map<ColumnID, std::vector<std::unique_ptr<IndexFilterEvaluatorSecondary>>> classify_evaluators;
    for (auto &evaluator : evaluators) ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `clear`

```
    }
    evaluators.clear();
    for (auto &[k, v] : classify_evaluators) {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `column`

```
import :query_node;
import :column_index_reader;
import :infinity_exception;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `column_def`

```
import internal_types;
import column_def;
import logical_type;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `column_def_ptr`

```
    ColumnDef *column_def;
    auto [column_def_ptr, status] = new_secondary_index->GetColumnDef();
    if (!status.ok()) {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `column_id`

```
    for (auto &evaluator : evaluators) {
        const auto column_id = evaluator->column_id();
        classify_evaluators[column_id].push_back(std::...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `column_id_`

```
        assert(column_logical_type_ == other.column_logical_type_);
        assert(column_id_ == other.column_id_);
        if (column_id() != other.c...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `column_index_reader`

```
import :query_node;
import :column_index_reader;
import :infinity_exception;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `column_logical_type`

```
    void Merge(IndexFilterEvaluatorSecondary &other, const Type op) override {
        assert(column_logical_type_ == other.column_logical_type_);
   ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `column_logical_type_`

```
    void Merge(IndexFilterEvaluatorSecondary &other, const Type op) override {
        assert(column_logical_type_ == other.column_logical_type_);
   ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `columns`

```
    assert(candidates.size() == 2);
    // 1. several IndexFilterEvaluatorSecondary from different columns
    std::vector<std::unique_ptr<IndexFilter...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `combine_type`

```
    using Type = IndexFilterEvaluator::Type;
    constexpr auto combine_type = Type::kAnd;
    assert(candidates.size() == 2);
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `combined`

```

// maybe combined from multiple exprs
// [start, end] pairs
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `compare`

```
                                                                std::shared_ptr<TableIndexMeta> new_secondary_index,
                                 ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `compare_type`

```
                                                                std::shared_ptr<TableIndexMeta> new_secondary_index,
                                 ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `comparison`

```
            default: {
                UnrecoverableError("Wrong comparison type");
            }
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `complete`

```
        // NOTICE: PGM return a range [lower_bound_, upper_bound_) which must include **one** key when the key exists
        // NOTICE: but the range...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `complex`

```
    std::unique_ptr<IndexFilterEvaluatorFulltext> fulltext_evaluator;
    // 3. complex logic
    std::vector<std::unique_ptr<IndexFilterEvaluator>> o...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `const`

```
                            std::unique_ptr<IndexFilterEvaluatorFulltext> input,
                            const IndexFilterEvaluator::Type op) {
  ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `constexpr`

```
    using Type = IndexFilterEvaluator::Type;
    constexpr auto combine_type = Type::kAnd;
    assert(candidates.size() == 2);
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `continue`

```
                    ++self_it;
                    continue;
                }
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `count`

```

    Bitmask Evaluate(SegmentID segment_id, SegmentOffset segment_row_count) const override;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `current_range_`

```
    // For LowCardinality: store the range for processing
    std::pair<KeyType, KeyType> current_range_;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)


## D

### `DateT`

```
        case LogicalType::kDate: {
            return IndexFilterEvaluatorSecondaryT<DateT>::Make(src_expr, column_id, new_secondary_index, compare_ty...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `DateTimeT`

```
        case LogicalType::kDateTime: {
            return IndexFilterEvaluatorSecondaryT<DateTimeT>::Make(src_expr, column_id, new_secondary_index, co...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Default`

```
    if (!status.ok()) {
        // Default to HighCardinality if unable to determine
        cardinality = SecondaryIndexCardinality::kHighCardinality...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Different`

```
        if (column_id() != other.column_id()) [[unlikely]] {
            UnrecoverableError("Invalid Merge! Different column id.");
        }
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `DocID`

```
    if (ft_iter && ft_iter->Next(begin_rowid)) {
        while (ft_iter->DocID() < end_rowid) {
            result.SetTrue(ft_iter->DocID().segment_of...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `DoubleT`

```
        case LogicalType::kDouble: {
            return IndexFilterEvaluatorSecondaryT<DoubleT>::Make(src_expr, column_id, new_secondary_index, compar...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `default`

```
            }
            default: {
                UnrecoverableError("Wrong comparison type");
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `determine`

```

    // Check cardinality to determine which execution path to use
    auto [cardinality, status] = new_secondary_index_->GetSecondaryIndexCardinality...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `different`

```
    assert(candidates.size() == 2);
    // 1. several IndexFilterEvaluatorSecondary from different columns
    std::vector<std::unique_ptr<IndexFilter...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `directly`

```
        typed_reader->SetRange(interval_range);
        // directly output without GetResultCnt optimization
        trunk_reader->OutPut(part_result)...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `doc_iterator`

```
import :status;
import :doc_iterator;
import :score_threshold_iterator;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `don`

```
    for (auto &trunk_reader : trunk_readers) {
        // real calculation is done here
        if (const auto part_result_size = trunk_reader->GetRes...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `done`

```
    for (auto &trunk_reader : trunk_readers) {
        // real calculation is done here
        if (const auto part_result_size = trunk_reader->GetRes...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)


## E

### `End`

```
            auto roaring_begin = result.Begin();
            const auto &roaring_end = result.End();
            Bitmask new_result(segment_row_count)...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Evaluate`

```

    Bitmask Evaluate(SegmentID segment_id, SegmentOffset segment_row_count) const override;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `ExecuteSingleRangeHighCardinalityT`

```
Bitmask
ExecuteSingleRangeHighCardinalityT(const std::pair<ConvertToOrderedType<ColumnValueType>, ConvertToOrderedType<ColumnValueType>> interval_rang...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `ExecuteSingleRangeLowCardinalityT`

```
Bitmask
ExecuteSingleRangeLowCardinalityT(const std::pair<ConvertToOrderedType<ColumnValueType>, ConvertToOrderedType<ColumnValueType>> interval_range...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `each`

```

            // For each key in range, add its offsets to the result
            for (auto it = begin_it; it != end_it; ++it) {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `early_term_algo_`

```
            target_fulltext_evaluator->score_threshold_ > 0.0f || input->score_threshold_ > 0.0f ||
            target_fulltext_evaluator->early_term_...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `element`

```
            }
            // final element
            const auto full_range_v = std::pair<SecondaryIndexOrderedT, SecondaryIndexOrderedT>{std::numeri...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `else`

```
        target_fulltext_evaluator = std::move(input);
    } else {
        if (target_fulltext_evaluator->HaveMinimumShouldMatchOption() || input->Hav...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `emplace`

```
            case Type::kSecondaryIndex: {
                secondary_index_evaluators.emplace_back(static_cast<IndexFilterEvaluatorSecondary *>(child.r...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `emplace_back`

```
            case Type::kSecondaryIndex: {
                secondary_index_evaluators.emplace_back(static_cast<IndexFilterEvaluatorSecondary *>(child.r...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `empty`

```
bool SimplifySecondaryIndexEvaluators(std::vector<std::unique_ptr<IndexFilterEvaluatorSecondary>> &evaluators, const IndexFilterEvaluator::Type op) {
...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `end`

```
        } else {
            target_fulltext_evaluator->src_filter_fulltext_expressions_.insert(target_fulltext_evaluator->src_filter_fulltext_express...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `end_approx_pos`

```
        const auto [begin_approx_pos, begin_lower, begin_upper] = index->SearchPGM(&begin_val);
        const auto [end_approx_pos, end_lower, end_upp...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `end_it`

```
            auto begin_it = std::lower_bound(unique_keys, unique_keys + unique_key_count, begin_val);
            auto end_it = std::upper_bound(uniqu...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `end_lower`

```
        const auto [begin_approx_pos, begin_lower, begin_upper] = index->SearchPGM(&begin_val);
        const auto [end_approx_pos, end_lower, end_upp...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `end_pos`

```
    u32 begin_pos_ = 0;
    u32 end_pos_ = 0;
    // For LowCardinality: store the range for processing
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `end_pos_`

```
    u32 begin_pos_ = 0;
    u32 end_pos_ = 0;
    // For LowCardinality: store the range for processing
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `end_rowid`

```
    const RowID begin_rowid(segment_id, 0);
    const RowID end_rowid(segment_id, segment_row_count);
    const CreateSearchParams params{table_info_,...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `end_upper`

```
        const auto [begin_approx_pos, begin_lower, begin_upper] = index->SearchPGM(&begin_val);
        const auto [end_approx_pos, end_lower, end_upp...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `end_val`

```
            // Low cardinality: use RoaringBitmap approach
            const auto [begin_val, end_val] = current_range_;
            const auto index_...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `equalorlarger`

```
                        assert((ft_pos.segment_offset_ > *roaring_begin));
                        roaring_begin.equalorlarger(ft_pos.segment_offset_)...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `evaluator`

```

module infinity_core:index_filter_evaluators.impl;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `evaluators`

```

module infinity_core:index_filter_evaluators.impl;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `exact`

```
        };
        // 2. find the exact range
        // 2.1 find the exact begin_pos which is the first position that index_key >= begin_val
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `execution`

```

    // Check cardinality to determine which execution path to use
    auto [cardinality, status] = new_secondary_index_->GetSecondaryIndexCardinality...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `exists`

```
        //    3. size_t upper_bound_; ///< The upper bound of the range.
        // NOTICE: PGM return a range [lower_bound_, upper_bound_) which must...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `expect_logical_type`

```
                                                                const Value &val) {
        constexpr auto expect_logical_type = GetLogicalType<Column...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `expr`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `exprs`

```

// maybe combined from multiple exprs
// [start, end] pairs
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)


## F

### `FilterCompareType`

```
                                                                std::shared_ptr<TableIndexMeta> new_secondary_index,
                                 ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Find`

```

            // Find keys in range [begin_val, end_val]
            auto begin_it = std::lower_bound(unique_keys, unique_keys + unique_key_count, begi...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `FloatT`

```
        case LogicalType::kFloat: {
            return IndexFilterEvaluatorSecondaryT<FloatT>::Make(src_expr, column_id, new_secondary_index, compare_...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `For`

```
    u32 end_pos_ = 0;
    // For LowCardinality: store the range for processing
    std::pair<KeyType, KeyType> current_range_;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `false`

```
// true: use evaluators
// false: return all true / all false according to op
bool SimplifySecondaryIndexEvaluators(std::vector<std::unique_ptr<IndexF...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `filter_expression_push_down`

```
import :buffer_handle;
import :filter_expression_push_down;
import :filter_fulltext_expression;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `filter_fulltext`

```
import :filter_expression_push_down;
import :filter_fulltext_expression;
import :query_node;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `filter_fulltext_expression`

```
import :filter_expression_push_down;
import :filter_fulltext_expression;
import :query_node;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `final`

```
template <typename ColumnValueT>
struct IndexFilterEvaluatorSecondaryT final : IndexFilterEvaluatorSecondary {
    using SecondaryIndexOrderedT = Conv...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `find`

```
        };
        // 2. find the exact range
        // 2.1 find the exact begin_pos which is the first position that index_key >= begin_val
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `first`

```
            case Type::kInvalid: {
                UnrecoverableError("Check type first!");
                break;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `flatten`

```
            case Type::kAnd: {
                // flatten all children
                std::unique_ptr<IndexFilterEvaluatorLogicalChildren> child_logi...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `fmt`

```
        default: {
            UnrecoverableError(fmt::format("Unexpected type for secondary index: {}", column_def->type()->ToString()));
           ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `format`

```
        default: {
            UnrecoverableError(fmt::format("Unexpected type for secondary index: {}", column_def->type()->ToString()));
           ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `forward`

```
        if (index_key_ptr(begin_pos) < begin_val) {
            // search forward
            while (index_key_ptr(begin_pos) < begin_val) {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `found`

```
                if (++begin_pos == index_data_num) {
                    // nothing found
                    return 0;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `from`

```
    assert(candidates.size() == 2);
    // 1. several IndexFilterEvaluatorSecondary from different columns
    std::vector<std::unique_ptr<IndexFilter...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `front`

```
        if (secondary_index_evaluators.empty() && other_children_evaluators.size() == 1) {
            return std::move(other_children_evaluators.fron...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `ft_iter`

```
    const CreateSearchParams params{table_info_, index_reader_.get(), early_term_algo_, ft_similarity_, bm25_params_, minimum_should_match_, 0u};
    ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `ft_pos`

```
                while (roaring_begin != roaring_end && ft_iter->Next(RowID(segment_id, *roaring_begin))) {
                    const RowID ft_pos = ft...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `ft_similarity_`

```
            target_fulltext_evaluator->early_term_algo_ != input->early_term_algo_ ||
            target_fulltext_evaluator->ft_similarity_ != input->...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `full`

```
import :filter_expression_push_down;
import :filter_fulltext_expression;
import :query_node;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `full_range_v`

```
            // final element
            const auto full_range_v = std::pair<SecondaryIndexOrderedT, SecondaryIndexOrderedT>{std::numeric_limits<Secon...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `fulltext_evaluator`

```

void AddToFulltextEvaluator(std::unique_ptr<IndexFilterEvaluatorFulltext> &target_fulltext_evaluator,
                            std::vector<std::un...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `fulltext_evaluator_`

```
                }
                if (child_logical->fulltext_evaluator_) {
                    AddToFulltextEvaluator(fulltext_evaluator,
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)


## G

### `Get`

```
template <typename ColumnValueT>
ConvertToOrderedType<ColumnValueT> GetOrderedV(const Value &val) {
    return ConvertToOrderedKeyValue(val.GetValue<C...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `GetChunkIDs1`

```
    std::vector<std::unique_ptr<TrunkReader<ColumnValueType, HighCardinalityTag>>> trunk_readers;
    auto [chunk_ids_ptr, status] = index_meta->GetCh...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `GetChunkRowCount`

```
        }
        const u32 index_data_num = index->GetChunkRowCount();
        const auto [begin_val, end_val] = interval_range;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `GetColumnDef`

```
    ColumnDef *column_def;
    auto [column_def_ptr, status] = new_secondary_index->GetColumnDef();
    if (!status.ok()) {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `GetData`

```
            const auto index_handle = index_buffer_->Load();
            const auto index = static_cast<const SecondaryIndexDataBase<CardinalityTag> *...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `GetIndexBuffer`

```
        BufferObj *index_buffer = nullptr;
        Status status = chunk_index_meta.GetIndexBuffer(index_buffer);
        if (!status.ok()) {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `GetKeyOffsetPointer`

```
            const auto index = static_cast<const SecondaryIndexDataBase<CardinalityTag> *>(index_handle.GetData());
            const auto [key_ptr, o...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `GetLogicalType`

```
                                                                const Value &val) {
        constexpr auto expect_logical_type = GetLogicalType<Column...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `GetMemIndex`

```
    }
    std::shared_ptr<MemIndex> mem_index = index_meta->GetMemIndex();
    if (mem_index) {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `GetMinimumShouldMatchParameter`

```
        const auto leaf_count = query_tree_->LeafCount();
        minimum_should_match_ = GetMinimumShouldMatchParameter(minimum_should_match_option_,...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `GetOffsetsForKeyPtr`

```
            for (auto it = begin_it; it != end_it; ++it) {
                const auto *bitmap = static_cast<const Bitmap *>(index->GetOffsetsForKeyPtr...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `GetOptimizedQueryTree`

```
    }
    auto new_query_tree = QueryNode::GetOptimizedQueryTree(std::move(query_tree_));
    query_tree_ = std::move(new_query_tree);
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `GetOrderedV`

```
template <typename ColumnValueT>
ConvertToOrderedType<ColumnValueT> GetOrderedV(const Value &val) {
    return ConvertToOrderedKeyValue(val.GetValue<C...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `GetResultCnt`

```

// Specialization for HighCardinalityTag - includes GetResultCnt
template <typename ColumnValueType>
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `GetSecondaryIndex`

```
    if (mem_index) {
        std::shared_ptr<SecondaryIndexInMem> secondary_index = mem_index->GetSecondaryIndex();
        if (secondary_index) {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `GetSecondaryIndexCardinality`

```
    // Check cardinality to determine which execution path to use
    auto [cardinality, status] = new_secondary_index_->GetSecondaryIndexCardinality(...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `GetUniqueKeyCount`

```
            // Get unique keys count and pointer through base class interface
            u32 unique_key_count = index->GetUniqueKeyCount();
         ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `GetUniqueKeysPtr`

```

            const KeyType *unique_keys = static_cast<const KeyType *>(index->GetUniqueKeysPtr());

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `GetValue`

```
ConvertToOrderedType<ColumnValueT> GetOrderedV(const Value &val) {
    return ConvertToOrderedKeyValue(val.GetValue<ColumnValueT>());
}
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `GetVarchar`

```
ConvertToOrderedType<VarcharT> GetOrderedV<VarcharT>(const Value &val) {
    const std::string &str = val.GetVarchar();
    return ConvertToOrderedKey...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `get`

```

void AddToFulltextEvaluator(std::unique_ptr<IndexFilterEvaluatorFulltext> &target_fulltext_evaluator,
                            std::vector<std::un...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)


## H

### `HaveMinimumShouldMatchOption`

```
    } else {
        if (target_fulltext_evaluator->HaveMinimumShouldMatchOption() || input->HaveMinimumShouldMatchOption() ||
            target_full...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `High`

```

// Specialization for HighCardinalityTag - includes GetResultCnt
template <typename ColumnValueType>
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `HighCardinality`

```

// Specialization for HighCardinalityTag - includes GetResultCnt
template <typename ColumnValueType>
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `HighCardinalityTag`

```

// Specialization for HighCardinalityTag - includes GetResultCnt
template <typename ColumnValueType>
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `have`

```
        }
        // have result
        begin_pos_ = begin_pos;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `here`

```
    for (auto &trunk_reader : trunk_readers) {
        // real calculation is done here
        if (const auto part_result_size = trunk_reader->GetRes...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)


## I

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `IndexFilterEvaluator`

```
//
// case IndexFilterEvaluator::Type::kAnd:
// case IndexFilterEvaluator::Type::kOr:
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `IndexFilterEvaluatorAND`

```
    }
    auto result = std::make_unique<IndexFilterEvaluatorAND>();
    result->secondary_index_evaluators_ = std::move(secondary_index_evaluators);
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `IndexFilterEvaluatorAllFalse`

```
    if (!SimplifySecondaryIndexEvaluators(secondary_index_evaluators, combine_type)) {
        return std::make_unique<IndexFilterEvaluatorAllFalse>()...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `IndexFilterEvaluatorAllTrue`

```
    if (!SimplifySecondaryIndexEvaluators(secondary_index_evaluators, combine_type)) {
        return std::make_unique<IndexFilterEvaluatorAllTrue>();...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `IndexFilterEvaluatorBuildFromAnd`

```

std::unique_ptr<IndexFilterEvaluator> IndexFilterEvaluatorBuildFromAnd(std::vector<std::unique_ptr<IndexFilterEvaluator>> candidates) {
    using Typ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `IndexFilterEvaluatorBuildFromOr`

```

std::unique_ptr<IndexFilterEvaluator> IndexFilterEvaluatorBuildFromOr(std::vector<std::unique_ptr<IndexFilterEvaluator>> candidates) {
    using Type...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `IndexFilterEvaluatorFulltext`

```

void AddToFulltextEvaluator(std::unique_ptr<IndexFilterEvaluatorFulltext> &target_fulltext_evaluator,
                            std::vector<std::un...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `IndexFilterEvaluatorLogicalChildren`

```
                // flatten all children
                std::unique_ptr<IndexFilterEvaluatorLogicalChildren> child_logical(
                    static...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `IndexFilterEvaluatorOR`

```
    }
    auto result = std::make_unique<IndexFilterEvaluatorOR>();
    result->secondary_index_evaluators_ = std::move(secondary_index_evaluators);
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `IndexFilterEvaluatorSecondary`

```

std::unique_ptr<IndexFilterEvaluatorSecondary> MergeSameColumn(std::vector<std::unique_ptr<IndexFilterEvaluatorSecondary>> &evaluators,
             ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `IndexFilterEvaluatorSecondaryT`

```
template <typename ColumnValueT>
struct IndexFilterEvaluatorSecondaryT final : IndexFilterEvaluatorSecondary {
    using SecondaryIndexOrderedT = Conv...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `IntegerT`

```
        case LogicalType::kInteger: {
            return IndexFilterEvaluatorSecondaryT<IntegerT>::Make(src_expr, column_id, new_secondary_index, comp...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Invalid`

```
            case Type::kAllFalse:
            case Type::kInvalid: {
                UnrecoverableError("Check type first!");
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `IsAllTrue`

```
    if (fulltext_evaluator_) {
        if (result.IsAllTrue()) {
            result = fulltext_evaluator_->Evaluate(segment_id, segment_row_count);
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `IsValid`

```
        result->Merge(*evaluators[i], op);
        if (!result->IsValid()) {
            return {};
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `i64`

```
    column_def = column_def_ptr.get();
    if (column_def->id() != static_cast<i64>(column_id)) {
        UnrecoverableError("Invalid column id");
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `impl`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `import`

```

import :index_filter_evaluators;
import :roaring_bitmap;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `includes`

```

// Specialization for HighCardinalityTag - includes GetResultCnt
template <typename ColumnValueType>
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `index`

```

module infinity_core:index_filter_evaluators.impl;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `index_`

```

module infinity_core:index_filter_evaluators.impl;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `index_buffer`

```
    const u32 segment_row_count_;
    BufferObj *index_buffer_ = nullptr;
    const SecondaryIndexDataBase<CardinalityTag> *index_ = nullptr;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `index_buffer_`

```
    const u32 segment_row_count_;
    BufferObj *index_buffer_ = nullptr;
    const SecondaryIndexDataBase<CardinalityTag> *index_ = nullptr;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `index_data_num`

```
        }
        const u32 index_data_num = index->GetChunkRowCount();
        const auto [begin_val, end_val] = interval_range;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `index_filter_evaluators`

```

module infinity_core:index_filter_evaluators.impl;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `index_handle`

```
            const u32 end_pos = end_pos_;
            const auto index_handle = index_buffer_->Load();
            const auto index = static_cast<cons...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `index_key`

```
        const auto [key_ptr, offset_ptr] = index->GetKeyOffsetPointer();
        auto index_key_ptr = [key_ptr](const u32 i) -> KeyType {
            ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `index_key_ptr`

```
        const auto [key_ptr, offset_ptr] = index->GetKeyOffsetPointer();
        auto index_key_ptr = [key_ptr](const u32 i) -> KeyType {
            ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `index_meta`

```
import :score_threshold_iterator;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `index_reader_`

```
    const RowID end_rowid(segment_id, segment_row_count);
    const CreateSearchParams params{table_info_, index_reader_.get(), early_term_algo_, ft_s...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:index_filter_evaluators.impl;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:index_filter_evaluators.impl;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `infinity_exception`

```
import :column_index_reader;
import :infinity_exception;
import :status;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `input`

```
                            std::vector<std::unique_ptr<IndexFilterEvaluator>> &other_children_evaluators,
                            std::unique_ptr...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `insert`

```
        } else {
            target_fulltext_evaluator->src_filter_fulltext_expressions_.insert(target_fulltext_evaluator->src_filter_fulltext_express...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `interface`

```

            // Get unique keys count and pointer through base class interface
            u32 unique_key_count = index->GetUniqueKeyCount();
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import column_def;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `interval_range`

```
    virtual ~TrunkReader() = default;
    virtual u32 GetResultCnt(std::pair<SecondaryIndexOrderedT, SecondaryIndexOrderedT> interval_range) = 0;
    ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `into`

```
            target_fulltext_evaluator->ft_similarity_ != input->ft_similarity_) {
            // put into others
            other_children_evaluators...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `is_same_v`

```
    void OutPut(Bitmask &selected_rows) override {
        if constexpr (std::is_same_v<CardinalityTag, HighCardinalityTag>) {
            // High car...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `iteration`

```
                        selected_rows.SetTrue(offset);
                        return true; // continue iteration
                    });
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `its`

```
            // final element
            const auto full_range_v = std::pair<SecondaryIndexOrderedT, SecondaryIndexOrderedT>{std::numeric_limits<Secon...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `KeyType`

```
struct TrunkReaderT final : TrunkReader<ColumnValueType, CardinalityTag> {
    using KeyType = typename TrunkReader<ColumnValueType, CardinalityTag>::...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `keep`

```
            while (index_key_ptr(test_begin_pos) >= begin_val) {
                // keep valid begin_pos
                begin_pos = test_begin_pos;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `key`

```
            const auto index = static_cast<const SecondaryIndexDataBase<CardinalityTag> *>(index_handle.GetData());
            const auto [key_ptr, o...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `key_ptr`

```
            const auto index = static_cast<const SecondaryIndexDataBase<CardinalityTag> *>(index_handle.GetData());
            const auto [key_ptr, o...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `keys`

```

            // Get unique keys count and pointer through base class interface
            u32 unique_key_count = index->GetUniqueKeyCount();
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `know`

```
        }
        // 3. now we know result size
        if (end_pos <= begin_pos) {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `LeafCount`

```
    if (!minimum_should_match_option_.empty()) {
        const auto leaf_count = query_tree_->LeafCount();
        minimum_should_match_ = GetMinimumS...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Load`

```
            const u32 end_pos = end_pos_;
            const auto index_handle = index_buffer_->Load();
            const auto index = static_cast<cons...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `LogicalType`

```
                                   const ColumnID column_id,
                                   const LogicalType column_logical_type,
               ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Low`

```
    u32 end_pos_ = 0;
    // For LowCardinality: store the range for processing
    std::pair<KeyType, KeyType> current_range_;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `LowCardinality`

```
    u32 end_pos_ = 0;
    // For LowCardinality: store the range for processing
    std::pair<KeyType, KeyType> current_range_;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `LowCardinalityTag`

```
                                  const SegmentOffset segment_row_count) {
    std::vector<std::unique_ptr<TrunkReader<ColumnValueType, LowCardinality...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `leaf_count`

```
    if (!minimum_should_match_option_.empty()) {
        const auto leaf_count = query_tree_->LeafCount();
        minimum_should_match_ = GetMinimumS...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `left`

```
                if (test_begin_pos-- == 0) {
                    // left bound is the leftmost
                    break;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `leftmost`

```
                if (test_begin_pos-- == 0) {
                    // left bound is the leftmost
                    break;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `logic`

```
import column_def;
import logical_type;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `logical_type`

```
import column_def;
import logical_type;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `lower`

```
            // Find keys in range [begin_val, end_val]
            auto begin_it = std::lower_bound(unique_keys, unique_keys + unique_key_count, begin...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `lower_bound`

```
            // Find keys in range [begin_val, end_val]
            auto begin_it = std::lower_bound(unique_keys, unique_keys + unique_key_count, begin...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `lower_bound_`

```
        //    1. size_t pos_;         ///< The approximate position of the key.
        //    2. size_t lower_bound_; ///< The lower bound of the rang...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `lowest`

```
            // final element
            const auto full_range_v = std::pair<SecondaryIndexOrderedT, SecondaryIndexOrderedT>{std::numeric_limits<Secon...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)


## M

### `Make`

```

    static std::unique_ptr<IndexFilterEvaluatorSecondaryT> Make(const BaseExpression *src_expr,
                                                     ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `MemIndex`

```
    }
    std::shared_ptr<MemIndex> mem_index = index_meta->GetMemIndex();
    if (mem_index) {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Merge`

```

std::unique_ptr<IndexFilterEvaluatorSecondary> MergeSameColumn(std::vector<std::unique_ptr<IndexFilterEvaluatorSecondary>> &evaluators,
             ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `MergeAnd`

```
        const auto child_result = child->Evaluate(segment_id, segment_row_count);
        result.MergeAnd(child_result);
        if (result.CountTrue(...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `MergeOr`

```
        const auto child_result = child->Evaluate(segment_id, segment_row_count);
        result.MergeOr(child_result);
        if (result.CountFalse(...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `MergeSameColumn`

```

std::unique_ptr<IndexFilterEvaluatorSecondary> MergeSameColumn(std::vector<std::unique_ptr<IndexFilterEvaluatorSecondary>> &evaluators,
             ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Method`

```

    // Method to set range for LowCardinality processing
    void SetRange(const std::pair<KeyType, KeyType> &range) { current_range_ = range; }
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `make_unique`

```
                // merge two node
                auto new_node = std::make_unique<AndQueryNode>();
                new_node->Add(std::move(target_ful...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `map`

```
import :index_filter_evaluators;
import :roaring_bitmap;
import :secondary_index_data;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `max`

```
                } else {
                    back_v.second = std::max(back_v.second, to_merge.second);
                }
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `maybe`

```

// maybe combined from multiple exprs
// [start, end] pairs
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `mem_index`

```
import :chunk_index_meta;
import :mem_index;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `memcpy`

```
            KeyType key{};
            std::memcpy(&key, static_cast<const char *>(key_ptr) + i * sizeof(KeyType), sizeof(KeyType));
            retur...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `memory_order_acquire`

```
void IndexFilterEvaluatorFulltext::OptimizeQueryTree() {
    if (after_optimize_.test(std::memory_order_acquire)) {
        UnrecoverableError(std::fo...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `memory_order_release`

```
    }
    after_optimize_.test_and_set(std::memory_order_release);
}
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `memory_secondary_index`

```
    const u32 segment_row_count_;
    std::shared_ptr<SecondaryIndexInMem> memory_secondary_index_;
    std::pair<u32, Bitmask> result_cache_;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `memory_secondary_index_`

```
    const u32 segment_row_count_;
    std::shared_ptr<SecondaryIndexInMem> memory_secondary_index_;
    std::pair<u32, Bitmask> result_cache_;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `merge`

```
            if (op == IndexFilterEvaluator::Type::kAnd) {
                // merge two node
                auto new_node = std::make_unique<AndQueryN...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `merge_self`

```
            while (self_it != self_end || other_it != other_end) {
                bool merge_self = true;
                if (self_it == self_end || ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `message`

```
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `min`

```
        if (op == Type::kOr) {
            auto back_v = std::min(*self_it, *other_it);
            while (self_it != self_end || other_it != other_en...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `minimum_should_match_`

```
    query_tree_ = std::move(new_query_tree);
    if (!minimum_should_match_option_.empty()) {
        const auto leaf_count = query_tree_->LeafCount()...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `minimum_should_match_option_`

```
    query_tree_ = std::move(new_query_tree);
    if (!minimum_should_match_option_.empty()) {
        const auto leaf_count = query_tree_->LeafCount()...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `move`

```
    if (!target_fulltext_evaluator) {
        target_fulltext_evaluator = std::move(input);
    } else {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `multiple`

```

// maybe combined from multiple exprs
// [start, end] pairs
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `must`

```
        //    3. size_t upper_bound_; ///< The upper bound of the range.
        // NOTICE: PGM return a range [lower_bound_, upper_bound_) which must...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)


## N

### `NOTICE`

```
        //    3. size_t upper_bound_; ///< The upper bound of the range.
        // NOTICE: PGM return a range [lower_bound_, upper_bound_) which must...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Next`

```
    }
    if (ft_iter && ft_iter->Next(begin_rowid)) {
        while (ft_iter->DocID() < end_rowid) {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Not`

```
    if (!after_optimize_.test(std::memory_order_acquire)) {
        UnrecoverableError(std::format("{}: Not optimized!", __func__));
    }
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `new_ft_iter`

```
    if (ft_iter && score_threshold_ > 0.0f) {
        auto new_ft_iter = std::make_unique<ScoreThresholdIterator>(std::move(ft_iter), score_threshold_...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `new_node`

```
                // merge two node
                auto new_node = std::make_unique<AndQueryNode>();
                new_node->Add(std::move(target_ful...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `new_query_tree`

```
    }
    auto new_query_tree = QueryNode::GetOptimizedQueryTree(std::move(query_tree_));
    query_tree_ = std::move(new_query_tree);
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `new_result`

```
            const auto &roaring_end = result.End();
            Bitmask new_result(segment_row_count);
            new_result.SetAllFalse();
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `new_secondary_index`

```
                                   const LogicalType column_logical_type,
                                   std::shared_ptr<TableIndexMeta> new_secon...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `new_secondary_index_`

```
    std::optional<SegmentIndexMeta> index_meta;
    index_meta.emplace(segment_id, *new_secondary_index_);

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `new_start_end_pairs`

```
        }
        std::vector<std::pair<SecondaryIndexOrderedT, SecondaryIndexOrderedT>> new_start_end_pairs;
        auto self_it = secondary_index_s...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `node`

```
import :filter_fulltext_expression;
import :query_node;
import :column_index_reader;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `nothing`

```
                if (++begin_pos == index_data_num) {
                    // nothing found
                    return 0;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `now`

```
                }
                // now o1 <= s2, s1 <= o2
                new_start_end_pairs.emplace_back(std::max(s1, o1), std::min(s2, o2));
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `nullptr`

```
    const u32 segment_row_count_;
    BufferObj *index_buffer_ = nullptr;
    const SecondaryIndexDataBase<CardinalityTag> *index_ = nullptr;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `numeric_limits`

```
            // final element
            const auto full_range_v = std::pair<SecondaryIndexOrderedT, SecondaryIndexOrderedT>{std::numeric_limits<Secon...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)


## O

### `OptimizeQueryTree`

```

void IndexFilterEvaluatorFulltext::OptimizeQueryTree() {
    if (after_optimize_.test(std::memory_order_acquire)) {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `OrQueryNode`

```
                // merge two node
                auto new_node = std::make_unique<OrQueryNode>();
                new_node->Add(std::move(target_full...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `OutPut`

```
    virtual ~TrunkReader() = default;
    virtual void OutPut(Bitmask &selected_rows) = 0;
};
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `offset`

```
        while (ft_iter->DocID() < end_rowid) {
            result.SetTrue(ft_iter->DocID().segment_offset_);
            ft_iter->Next();
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `offset_ptr`

```
            const auto index = static_cast<const SecondaryIndexDataBase<CardinalityTag> *>(index_handle.GetData());
            const auto [key_ptr, o...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `offsets`

```

            // For each key in range, add its offsets to the result
            for (auto it = begin_it; it != end_it; ++it) {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `one`

```
        //    3. size_t upper_bound_; ///< The upper bound of the range.
        // NOTICE: PGM return a range [lower_bound_, upper_bound_) which must...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `only`

```
        } else {
            UnrecoverableError("Invalid Merge! Type can only be And / Or");
        }
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `optimization`

```

    // output result - for LowCardinality, we don't use GetResultCnt optimization
    Bitmask part_result(segment_row_count);
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `optimized`

```
    if (after_optimize_.test(std::memory_order_acquire)) {
        UnrecoverableError(std::format("{}: Already optimized!", __func__));
    }
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `optional`

```
    std::vector<std::unique_ptr<IndexFilterEvaluatorSecondary>> secondary_index_evaluators;
    // 2. optional filter_fulltext expr
    std::unique_pt...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `other`

```
void AddToFulltextEvaluator(std::unique_ptr<IndexFilterEvaluatorFulltext> &target_fulltext_evaluator,
                            std::vector<std::uni...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `other_children_evaluators`

```
void AddToFulltextEvaluator(std::unique_ptr<IndexFilterEvaluatorFulltext> &target_fulltext_evaluator,
                            std::vector<std::uni...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `other_children_evaluators_`

```
                }
                for (auto &chi : child_logical->other_children_evaluators_) {
                    other_children_evaluators.push_bac...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `other_end`

```
        const auto self_end = secondary_index_start_end_pairs_.cend();
        const auto other_end = other_start_end_pairs.cend();
        if (op == ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `other_it`

```
        auto self_it = secondary_index_start_end_pairs_.cbegin();
        auto other_it = other_start_end_pairs.cbegin();
        const auto self_end ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `other_start_end_pairs`

```
        const auto &ot = static_cast<const IndexFilterEvaluatorSecondaryT &>(other);
        const auto &other_start_end_pairs = ot.secondary_index_st...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `others`

```
            target_fulltext_evaluator->ft_similarity_ != input->ft_similarity_) {
            // put into others
            other_children_evaluators...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `output`

```
            const auto [key_ptr, offset_ptr] = index->GetKeyOffsetPointer();
            // output result
            for (u32 i = begin_pos; i < end_...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `override`

```

    Bitmask Evaluate(SegmentID segment_id, SegmentOffset segment_row_count) const override;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)


## P

### `PGM`

```
        const auto [begin_val, end_val] = interval_range;
        // 1. search PGM and get approximate search range
        // result:
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `pair`

```
// maybe combined from multiple exprs
// [start, end] pairs
template <typename ColumnValueT>
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `pairs`

```
// maybe combined from multiple exprs
// [start, end] pairs
template <typename ColumnValueT>
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `params`

```
    const RowID end_rowid(segment_id, segment_row_count);
    const CreateSearchParams params{table_info_, index_reader_.get(), early_term_algo_, ft_s...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `part`

```
import std;
import third_party;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `part_result`

```
    // output result
    Bitmask part_result(segment_row_count);
    part_result.SetAllFalse();
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `part_result_size`

```
        // real calculation is done here
        if (const auto part_result_size = trunk_reader->GetResultCnt(interval_range); part_result_size) {
   ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `past`

```
        }
        // 2.2 find the exact end_pos which is the first position that index_key > end_val (or the position past the end)
        if (index_...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `path`

```

    // Check cardinality to determine which execution path to use
    auto [cardinality, status] = new_secondary_index_->GetSecondaryIndexCardinality...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `pointer`

```

            // Get unique keys count and pointer through base class interface
            u32 unique_key_count = index->GetUniqueKeyCount();
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `pos_`

```
    const SecondaryIndexDataBase<CardinalityTag> *index_ = nullptr;
    u32 begin_pos_ = 0;
    u32 end_pos_ = 0;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `position`

```
        // result:
        //    1. size_t pos_;         ///< The approximate position of the key.
        //    2. size_t lower_bound_; ///< The lowe...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `processing`

```
    u32 end_pos_ = 0;
    // For LowCardinality: store the range for processing
    std::pair<KeyType, KeyType> current_range_;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `push_back`

```
            // put into others
            other_children_evaluators.push_back(std::move(input));
        } else {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `put`

```
                            std::vector<std::unique_ptr<IndexFilterEvaluator>> &other_children_evaluators,
                            std::unique_ptr...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)


## Q

### `QueryNode`

```
                // merge two node
                auto new_node = std::make_unique<AndQueryNode>();
                new_node->Add(std::move(target_ful...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `query`

```
import :filter_fulltext_expression;
import :query_node;
import :column_index_reader;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `query_node`

```
import :filter_fulltext_expression;
import :query_node;
import :column_index_reader;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `query_tree_`

```
                auto new_node = std::make_unique<AndQueryNode>();
                new_node->Add(std::move(target_fulltext_evaluator->query_tree_));
  ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)


## R

### `RangeQuery`

```
        std::tuple<u32, KeyType, KeyType> arg_tuple = {segment_row_count_, begin_val, end_val};
        result_cache_ = memory_secondary_index_->Range...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `RecoverableError`

```
            }
            RecoverableError(Status::SyntaxError("VarcharT only support kEqual compare type in secondary index."));
            return {...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `RoaringBitmap`

```
        } else {
            // Low cardinality: use RoaringBitmap approach
            const auto [begin_val, end_val] = current_range_;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `RoaringBitmapApplyFunc`

```
                if (bitmap) {
                    bitmap->RoaringBitmapApplyFunc([&selected_rows](u32 offset) -> bool {
                        select...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `RowID`

```
    result.SetAllFalse();
    const RowID begin_rowid(segment_id, 0);
    const RowID end_rowid(segment_id, segment_row_count);
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `RunOptimize`

```
        }
        result.RunOptimize();
    }
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `range`

```
            // final element
            const auto full_range_v = std::pair<SecondaryIndexOrderedT, SecondaryIndexOrderedT>{std::numeric_limits<Secon...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `real`

```
    for (auto &trunk_reader : trunk_readers) {
        // real calculation is done here
        if (const auto part_result_size = trunk_reader->GetRes...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `release`

```
            case Type::kSecondaryIndex: {
                secondary_index_evaluators.emplace_back(static_cast<IndexFilterEvaluatorSecondary *>(child.r...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `result`

```
    assert(evaluators.size() > 0);
    std::unique_ptr<IndexFilterEvaluatorSecondary> result = std::move(evaluators[0]);
    for (size_t i = 1; i < ev...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `result_cache_`

```
    std::shared_ptr<SecondaryIndexInMem> memory_secondary_index_;
    std::pair<u32, Bitmask> result_cache_;
    TrunkReaderM(const u32 segment_row_co...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `result_size`

```
        end_pos_ = end_pos;
        const u32 result_size = end_pos - begin_pos;
        return result_size;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `return`

```
        if (!result->IsValid()) {
            return {};
        }
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `right`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `rightmost`

```
                if (++end_pos == index_data_num) {
                    // right bound is the rightmost
                    break;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `rng`

```
    result.SetAllFalse();
    for (const auto rng : secondary_index_start_end_pairs_) {
        Bitmask part_result(segment_row_count);
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `roaring_begin`

```
        } else {
            auto roaring_begin = result.Begin();
            const auto &roaring_end = result.End();
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `roaring_bitmap`

```
import :index_filter_evaluators;
import :roaring_bitmap;
import :secondary_index_data;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `roaring_end`

```
            auto roaring_begin = result.Begin();
            const auto &roaring_end = result.End();
            Bitmask new_result(segment_row_count)...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)


## S

### `ScoreThresholdIterator`

```
    if (ft_iter && score_threshold_ > 0.0f) {
        auto new_ft_iter = std::make_unique<ScoreThresholdIterator>(std::move(ft_iter), score_threshold_...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `SearchPGM`

```
        // NOTICE: but the range may not include the complete [start, end] range
        const auto [begin_approx_pos, begin_lower, begin_upper] = ind...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `SecondaryIndexCardinality`

```
    // Check cardinality to determine which execution path to use
    auto [cardinality, status] = new_secondary_index_->GetSecondaryIndexCardinality(...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `SecondaryIndexDataBase`

```
    BufferObj *index_buffer_ = nullptr;
    const SecondaryIndexDataBase<CardinalityTag> *index_ = nullptr;
    u32 begin_pos_ = 0;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `SecondaryIndexInMem`

```
    const u32 segment_row_count_;
    std::shared_ptr<SecondaryIndexInMem> memory_secondary_index_;
    std::pair<u32, Bitmask> result_cache_;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `SecondaryIndexOrderedT`

```
struct IndexFilterEvaluatorSecondaryT final : IndexFilterEvaluatorSecondary {
    using SecondaryIndexOrderedT = ConvertToOrderedType<ColumnValueT>;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `SegmentID`

```

    Bitmask Evaluate(SegmentID segment_id, SegmentOffset segment_row_count) const override;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `SegmentIndexMeta`

```
ExecuteSingleRangeHighCardinalityT(const std::pair<ConvertToOrderedType<ColumnValueType>, ConvertToOrderedType<ColumnValueType>> interval_range,
     ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `SegmentOffset`

```

    Bitmask Evaluate(SegmentID segment_id, SegmentOffset segment_row_count) const override;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Set`

```
    Bitmask result(segment_row_count);
    result.SetAllFalse();
    const RowID begin_rowid(segment_id, 0);
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `SetAllFalse`

```
    Bitmask result(segment_row_count);
    result.SetAllFalse();
    const RowID begin_rowid(segment_id, 0);
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `SetRange`

```
    // Method to set range for LowCardinality processing
    void SetRange(const std::pair<KeyType, KeyType> &range) { current_range_ = range; }

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `SetTrue`

```
        while (ft_iter->DocID() < end_rowid) {
            result.SetTrue(ft_iter->DocID().segment_offset_);
            ft_iter->Next();
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `SimplifySecondaryIndexEvaluators`

```
// false: return all true / all false according to op
bool SimplifySecondaryIndexEvaluators(std::vector<std::unique_ptr<IndexFilterEvaluatorSecondary>...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `SmallIntT`

```
        case LogicalType::kSmallInt: {
            return IndexFilterEvaluatorSecondaryT<SmallIntT>::Make(src_expr, column_id, new_secondary_index, co...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Specialization`

```

// Specialization for HighCardinalityTag - includes GetResultCnt
template <typename ColumnValueType>
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Status`

```
            }
            RecoverableError(Status::SyntaxError("VarcharT only support kEqual compare type in secondary index."));
            return {...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `SyntaxError`

```
            }
            RecoverableError(Status::SyntaxError("VarcharT only support kEqual compare type in secondary index."));
            return {...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `score_threshold_`

```
import :doc_iterator;
import :score_threshold_iterator;
import :table_index_meta;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `score_threshold_iterator`

```
import :doc_iterator;
import :score_threshold_iterator;
import :table_index_meta;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `search`

```
        const auto [begin_val, end_val] = interval_range;
        // 1. search PGM and get approximate search range
        // result:
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `second`

```
import :roaring_bitmap;
import :secondary_index_data;
import :secondary_index_in_mem;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `secondary`

```
import :roaring_bitmap;
import :secondary_index_data;
import :secondary_index_in_mem;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `secondary_index`

```
import :roaring_bitmap;
import :secondary_index_data;
import :secondary_index_in_mem;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `secondary_index_data`

```
import :roaring_bitmap;
import :secondary_index_data;
import :secondary_index_in_mem;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `secondary_index_evaluators`

```
    // 1. several IndexFilterEvaluatorSecondary from different columns
    std::vector<std::unique_ptr<IndexFilterEvaluatorSecondary>> secondary_index...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `secondary_index_evaluators_`

```
                    static_cast<IndexFilterEvaluatorLogicalChildren *>(child.release()));
                for (auto &chi : child_logical->secondary_in...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `secondary_index_in_mem`

```
import :secondary_index_data;
import :secondary_index_in_mem;
import :buffer_obj;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `secondary_index_start_end_pairs_`

```

    std::vector<std::pair<SecondaryIndexOrderedT, SecondaryIndexOrderedT>> secondary_index_start_end_pairs_;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `segment_id`

```

    Bitmask Evaluate(SegmentID segment_id, SegmentOffset segment_row_count) const override;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `segment_offset_`

```
        while (ft_iter->DocID() < end_rowid) {
            result.SetTrue(ft_iter->DocID().segment_offset_);
            ft_iter->Next();
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `segment_row_count`

```

    Bitmask Evaluate(SegmentID segment_id, SegmentOffset segment_row_count) const override;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `segment_row_count_`

```
    using KeyType = typename TrunkReader<ColumnValueType, CardinalityTag>::SecondaryIndexOrderedT;
    const u32 segment_row_count_;
    BufferObj *in...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `selected_rows`

```
    virtual ~TrunkReader() = default;
    virtual void OutPut(Bitmask &selected_rows) = 0;
};
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `self_end`

```
        auto other_it = other_start_end_pairs.cbegin();
        const auto self_end = secondary_index_start_end_pairs_.cend();
        const auto othe...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `self_it`

```
        std::vector<std::pair<SecondaryIndexOrderedT, SecondaryIndexOrderedT>> new_start_end_pairs;
        auto self_it = secondary_index_start_end_p...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `set`

```

    Bitmask Evaluate(SegmentID segment_id, SegmentOffset segment_row_count) const override;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `several`

```
    assert(candidates.size() == 2);
    // 1. several IndexFilterEvaluatorSecondary from different columns
    std::vector<std::unique_ptr<IndexFilter...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `shared_ptr`

```
                                   const LogicalType column_logical_type,
                                   std::shared_ptr<TableIndexMeta> new_secon...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `size`

```
                                                               const IndexFilterEvaluator::Type op) {
    assert(evaluators.size() > 0);
    std::uniq...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `size_t`

```
    std::unique_ptr<IndexFilterEvaluatorSecondary> result = std::move(evaluators[0]);
    for (size_t i = 1; i < evaluators.size(); ++i) {
        res...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `sizeof`

```
            KeyType key{};
            std::memcpy(&key, static_cast<const char *>(key_ptr) + i * sizeof(KeyType), sizeof(KeyType));
            retur...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `src_expr`

```

    IndexFilterEvaluatorSecondaryT(const BaseExpression *src_expr,
                                   const ColumnID column_id,
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `src_filter_fulltext_expressions_`

```
        } else {
            target_fulltext_evaluator->src_filter_fulltext_expressions_.insert(target_fulltext_evaluator->src_filter_fulltext_express...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `src_filter_secondary_index_expressions_`

```
        }
        src_filter_secondary_index_expressions_.insert(src_filter_secondary_index_expressions_.end(),
                                      ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `start`

```
// maybe combined from multiple exprs
// [start, end] pairs
template <typename ColumnValueT>
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `static`

```
            case Type::kSecondaryIndex: {
                secondary_index_evaluators.emplace_back(static_cast<IndexFilterEvaluatorSecondary *>(child.r...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `static_cast`

```
            case Type::kSecondaryIndex: {
                secondary_index_evaluators.emplace_back(static_cast<IndexFilterEvaluatorSecondary *>(child.r...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import :doc_iterator;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `store`

```
    u32 end_pos_ = 0;
    // For LowCardinality: store the range for processing
    std::pair<KeyType, KeyType> current_range_;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `str`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `string`

```
ConvertToOrderedType<VarcharT> GetOrderedV<VarcharT>(const Value &val) {
    const std::string &str = val.GetVarchar();
    return ConvertToOrderedKey...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `string_view`

```
    const std::string &str = val.GetVarchar();
    return ConvertToOrderedKeyValue(static_cast<std::string_view>(str));
}
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `struct`

```
template <typename ColumnValueT>
struct IndexFilterEvaluatorSecondaryT final : IndexFilterEvaluatorSecondary {
    using SecondaryIndexOrderedT = Conv...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `sub_result`

```
    for (auto &[k, v] : classify_evaluators) {
        auto sub_result = MergeSameColumn(v, op);
        if (!sub_result) {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `support`

```
            }
            RecoverableError(Status::SyntaxError("VarcharT only support kEqual compare type in secondary index."));
            return {...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `switch`

```
    for (auto &child : candidates) {
        switch (child->type()) {
            case Type::kAllTrue:
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)


## T

### `TableIndexMeta`

```
                                   const LogicalType column_logical_type,
                                   std::shared_ptr<TableIndexMeta> new_secon...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `The`

```
        // result:
        //    1. size_t pos_;         ///< The approximate position of the key.
        //    2. size_t lower_bound_; ///< The lowe...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `TimeT`

```
        case LogicalType::kTime: {
            return IndexFilterEvaluatorSecondaryT<TimeT>::Make(src_expr, column_id, new_secondary_index, compare_ty...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `TimestampT`

```
        case LogicalType::kTimestamp: {
            return IndexFilterEvaluatorSecondaryT<TimestampT>::Make(src_expr, column_id, new_secondary_index, ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `TinyIntT`

```
        case LogicalType::kTinyInt: {
            return IndexFilterEvaluatorSecondaryT<TinyIntT>::Make(src_expr, column_id, new_secondary_index, comp...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `ToString`

```
        default: {
            UnrecoverableError(fmt::format("Unexpected type for secondary index: {}", column_def->type()->ToString()));
           ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `TrunkReader`

```
template <typename ColumnValueType, typename CardinalityTag>
struct TrunkReader {
    using SecondaryIndexOrderedT = ConvertToOrderedType<ColumnValueT...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `TrunkReaderM`

```
template <typename ColumnValueType, typename CardinalityTag>
struct TrunkReaderM final : TrunkReader<ColumnValueType, CardinalityTag> {
    using KeyT...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `TrunkReaderT`

```
template <typename ColumnValueType, typename CardinalityTag>
struct TrunkReaderT final : TrunkReader<ColumnValueType, CardinalityTag> {
    using KeyT...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Type`

```
//
// case IndexFilterEvaluator::Type::kAnd:
// case IndexFilterEvaluator::Type::kOr:
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `table_index_meta`

```
import :score_threshold_iterator;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `table_info_`

```
    const RowID end_rowid(segment_id, segment_row_count);
    const CreateSearchParams params{table_info_, index_reader_.get(), early_term_algo_, ft_s...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `target_fulltext_evaluator`

```

void AddToFulltextEvaluator(std::unique_ptr<IndexFilterEvaluatorFulltext> &target_fulltext_evaluator,
                            std::vector<std::un...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `template`

```

template <typename ColumnValueT>
ConvertToOrderedType<ColumnValueT> GetOrderedV(const Value &val) {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `test`

```
void IndexFilterEvaluatorFulltext::OptimizeQueryTree() {
    if (after_optimize_.test(std::memory_order_acquire)) {
        UnrecoverableError(std::fo...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `test_and_set`

```
    }
    after_optimize_.test_and_set(std::memory_order_release);
}
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `test_begin_pos`

```
            // search backward
            auto test_begin_pos = begin_pos;
            while (index_key_ptr(test_begin_pos) >= begin_val) {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `test_end_pos`

```
            // search backward
            auto test_end_pos = end_pos;
            while (index_key_ptr(test_end_pos) > end_val) {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `that`

```

// Specialization for HighCardinalityTag that includes GetResultCnt
template <typename ColumnValueType>
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `through`

```

            // Get unique keys count and pointer through base class interface
            u32 unique_key_count = index->GetUniqueKeyCount();
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `to_merge`

```
                }
                const auto to_merge = merge_self ? *self_it : *other_it;
                if (to_merge.first > back_v.second) {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `traditional`

```
        if constexpr (std::is_same_v<CardinalityTag, HighCardinalityTag>) {
            // High cardinality: use traditional approach
            cons...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `true`

```
// return:
// true: use evaluators
// false: return all true / all false according to op
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `trunk_reader`

```
                                   const SegmentOffset segment_row_count) {
    std::vector<std::unique_ptr<TrunkReader<ColumnValueType, HighCardinali...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `trunk_readers`

```
                                   const SegmentOffset segment_row_count) {
    std::vector<std::unique_ptr<TrunkReader<ColumnValueType, HighCardinali...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `tuple`

```
        const auto [begin_val, end_val] = interval_range;
        std::tuple<u32, KeyType, KeyType> arg_tuple = {segment_row_count_, begin_val, end_va...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `two`

```
            if (op == IndexFilterEvaluator::Type::kAnd) {
                // merge two node
                auto new_node = std::make_unique<AndQueryN...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `type`

```

import internal_types;
import column_def;
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `typed_reader`

```
        // Set the range for LowCardinality processing
        auto *typed_reader = static_cast<TrunkReaderT<ColumnValueType, LowCardinalityTag> *>(tr...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)


## U

### `Unexpected`

```
        default: {
            UnrecoverableError(fmt::format("Unexpected type for secondary index: {}", column_def->type()->ToString()));
           ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `UnrecoverableError`

```
            } else {
                UnrecoverableError("Wrong type of query node");
            }
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)


## V

### `Value`

```

template <typename ColumnValueT>
ConvertToOrderedType<ColumnValueT> GetOrderedV(const Value &val) {
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `VarcharT`

```
template <>
ConvertToOrderedType<VarcharT> GetOrderedV<VarcharT>(const Value &val) {
    const std::string &str = val.GetVarchar();
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)

### `Wrong`

```
            } else {
                UnrecoverableError("Wrong type of query node");
            }
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](index_filter_evaluators_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
