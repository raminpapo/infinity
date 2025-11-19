# Keywords Index: physical_export_impl.cpp

**Source:** `src/executor/operator/physical_export_impl.cpp`
**Total Keywords:** 447

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Append`

```
                    Value v = column_vectors[block_column_idx].GetValueByIndex(row_idx);
                    v.AppendToJson("_row_id", line_json);
   ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `AppendToArrowArray`

```
        auto value = column_vector.GetValueByIndex(idx);
        value.AppendToArrowArray(*column_type, array_builder.get());
    }
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `AppendToJson`

```
                    Value v = column_vectors[block_column_idx].GetValueByIndex(row_idx);
                    v.AppendToJson("_row_id", line_json);
   ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `AppendWith`

```
                        u32 segment_offset = block_id * DEFAULT_BLOCK_CAPACITY;
                        column_vectors[block_column_idx].AppendWith(Ro...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Array`

```
            switch (v.type().type()) {
                case LogicalType::kArray:
                case LogicalType::kEmbedding:
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `ArrayBuilder`

```

std::shared_ptr<arrow::ArrayBuilder> GetArrowBuilder(const DataType &column_type) {
    std::shared_ptr<arrow::ArrayBuilder> array_builder{};
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `ArrayInfo`

```
        case LogicalType::kArray: {
            const auto *array_info = static_cast<const ArrayInfo *>(column_data_type.type_info().get());
         ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `all`

```
    std::vector<ColumnID> select_columns;
    // export all columns or export specific column index
    if (column_idx_array_.empty()) {
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `append_line`

```

    auto append_line = [&](const std::string &line) {
        if (row_count > 0 && this->row_limit_ != 0 && (row_count % this->row_limit_) == 0) {
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `array`

```
import sparse_info;
import array_info;
import data_type;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `array_builder`

```
std::shared_ptr<arrow::ArrayBuilder> GetArrowBuilder(const DataType &column_type) {
    std::shared_ptr<arrow::ArrayBuilder> array_builder{};
    swit...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `array_info`

```
import sparse_info;
import array_info;
import data_type;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `arrow`

```

std::shared_ptr<arrow::DataType> GetArrowType(const DataType &column_data_type);

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `arrow_embedding_elem_type`

```
            const size_t dimension = embedding_info->Dimension();
            std::shared_ptr<arrow::DataType> arrow_embedding_elem_type;
            ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `arrow_embedding_type`

```
            }
            auto arrow_embedding_type = arrow::fixed_size_list(std::move(arrow_embedding_elem_type), dimension);
            if (column_...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `arrow_tensor_array_type`

```
            }
            auto arrow_tensor_array_type = arrow::list(std::move(arrow_tensor_type));
            if (column_logical_type == LogicalType...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `arrow_tensor_type`

```
            }
            auto arrow_tensor_type = arrow::list(std::move(arrow_embedding_type));
            if (column_logical_type == LogicalType::k...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `arrow_type`

```
        ColumnDef *column_def = column_defs[column_id].get();
        auto arrow_type = GetArrowType(*(column_def->type()));
        fields.emplace_ba...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `auto`

```

    auto result_msg = std::make_unique<std::string>(fmt::format("EXPORT {} Rows", exported_row_count));
    export_op_state->result_msg_ = std::move(...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `BeginTS`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    TxnTimeStamp begin_ts = new_txn->BeginTS();
    TxnTimeStamp commit_ts = new_txn->CommitTS();
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Bitmask`

```

            Bitmask bitmask(block_row_count);
            status = NewCatalog::SetBlockDeleteBitmask(*block_meta, begin_ts, commit_ts, bitmask);
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `BlockID`

```
                        column_vectors[block_column_idx].Initialize();
                        BlockID block_id = block_meta->block_id();
            ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `BlockIndex`

```
                               std::vector<u64> column_idx_array,
                               std::shared_ptr<BlockIndex> block_index,
            ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `BlockMeta`

```

            BlockMeta *block_meta = segment_snapshot.block_map()[block_idx].get();
            std::vector<ColumnVector> column_vectors;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `BooleanBuilder`

```
        case LogicalType::kBoolean: {
            array_builder = std::make_shared<arrow::BooleanBuilder>();
            break;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `BuildArrowArray`

```
std::shared_ptr<arrow::Array>
BuildArrowArray(const ColumnDef *column_def, const ColumnVector &column_vector, const std::vector<u32> &block_rows_for_o...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `batch`

```
            }
            std::shared_ptr<arrow::RecordBatch> block_batch = arrow::RecordBatch::Make(schema, block_rows_for_output.size(), std::move(b...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `begin_ts`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    TxnTimeStamp begin_ts = new_txn->BeginTS();
    TxnTimeStamp commit_ts = new_txn->CommitTS();
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `bitmask`

```

            Bitmask bitmask(block_row_count);
            status = NewCatalog::SetBlockDeleteBitmask(*block_meta, begin_ts, commit_ts, bitmask);
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `block`

```
import :knn_filter;
import :block_index;
import :new_txn;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `block_arrays`

```
            }
            std::vector<std::shared_ptr<arrow::Array>> block_arrays;
            for (size_t i = 0; i < select_column_count; ++i) {
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `block_batch`

```
            }
            std::shared_ptr<arrow::RecordBatch> block_batch = arrow::RecordBatch::Make(schema, block_rows_for_output.size(), std::move(b...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `block_column_idx`

```
        nlohmann::json line_json;
        for (ColumnID block_column_idx = 0; block_column_idx < column_vectors.size(); ++block_column_idx) {
        ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `block_count`

```
    for (auto &[segment_id, segment_snapshot] : segment_block_index_ref) {
        size_t block_count = segment_snapshot.block_map().size();
        L...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `block_id`

```
        LOG_DEBUG(fmt::format("Export segment_id: {}, with block count: {}", segment_id, block_count));
        for (size_t block_idx = 0; block_idx <...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `block_idx`

```
        LOG_DEBUG(fmt::format("Export segment_id: {}, with block count: {}", segment_id, block_count));
        for (size_t block_idx = 0; block_idx <...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `block_index`

```
import :knn_filter;
import :block_index;
import :new_txn;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `block_index_`

```
      delimiter_(delimiter), offset_(offset), limit_(limit), row_limit_(row_limit), column_idx_array_(std::move(column_idx_array)),
      block_index_...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `block_map`

```
    for (auto &[segment_id, segment_snapshot] : segment_block_index_ref) {
        size_t block_count = segment_snapshot.block_map().size();
        L...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `block_meta`

```
import :new_txn;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `block_row_count`

```
            column_vectors.resize(select_column_count);
            auto [block_row_count, status] = block_meta->GetRowCnt1();
            if (!status...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `block_rows_for_output`

```
std::shared_ptr<arrow::Array>
BuildArrowArray(const ColumnDef *column_def, const ColumnVector &column_vector, const std::vector<u32> &block_rows_for_o...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `bool`

```
                               std::string file_path,
                               bool header,
                               char delimiter,
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `boolean`

```
        case LogicalType::kBoolean:
            return arrow::boolean();
        case LogicalType::kTinyInt:
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `break`

```
            exported_row_count = ExportToCSV(query_context, export_op_state);
            break;
        }
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `buffer_manager`

```
import :status;
import :buffer_manager;
import :default_values;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `build`

```
std::shared_ptr<arrow::ArrayBuilder> GetArrowBuilder(const DataType &column_type) {
    std::shared_ptr<arrow::ArrayBuilder> array_builder{};
    swit...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## C

### `COLUMN_IDENTIFIER_CREATE`

```
                }
                case COLUMN_IDENTIFIER_CREATE: {
                    Value v = column_vectors[block_column_idx].GetValueByIndex(row_...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `COLUMN_IDENTIFIER_DELETE`

```
                }
                case COLUMN_IDENTIFIER_DELETE: {
                    Value v = column_vectors[block_column_idx].GetValueByIndex(row_...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `COLUMN_IDENTIFIER_ROW_ID`

```
            switch (select_column_idx) {
                case COLUMN_IDENTIFIER_ROW_ID: {
                    Value v = column_vectors[block_column_id...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `CSV`

```
    switch (file_type_) {
        case CopyFileType::kCSV: {
            exported_row_count = ExportToCSV(query_context, export_op_state);
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Close`

```
            if (switch_to_new_file) {
                if (auto status = file_writer->Close(); !status.ok()) {
                    RecoverableError(Sta...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `ColumnDef`

```
size_t PhysicalExport::ExportToJSONL(QueryContext *query_context, ExportOperatorState *export_op_state) {
    const std::vector<std::shared_ptr<Column...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `ColumnID`

```

    std::vector<ColumnID> select_columns;
    // export all columns or export specific column index
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `ColumnMeta`

```
                    default: {
                        ColumnMeta column_meta(select_column_idx, *block_meta);
                        Status status =...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `ColumnVector`

```
size_t PhysicalExport::ExportToCSV(QueryContext *query_context, ExportOperatorState *export_op_state) {
    return ExportToFileInner(query_context, ex...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `ColumnVectorMode`

```
                                                                    block_row_count,
                                                                 ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `ColumnVectorType`

```
                        column_vectors[block_column_idx] = ColumnVector(std::make_shared<DataType>(LogicalType::kBigInt));
                        col...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `CommitTS`

```
    TxnTimeStamp begin_ts = new_txn->BeginTS();
    TxnTimeStamp commit_ts = new_txn->CommitTS();

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `CopyFileType`

```
                               char delimiter,
                               CopyFileType type,
                               size_t offset,
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `c_str`

```
        }
        file_handle->Append(header.c_str(), header.size());
    }
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `can`

```
    if (column_idx_array_.size() != 1) {
        UnrecoverableError("Only one column with embedding data type can be exported as FVECS file");
    }
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `case`

```
    switch (file_type_) {
        case CopyFileType::kCSV: {
            exported_row_count = ExportToCSV(query_context, export_op_state);
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `char`

```
                               bool header,
                               char delimiter,
                               CopyFileType type,
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `clear`

```
            bool need_switch_to_new_file = false;
            for (block_rows_for_output.clear(); start_block_row_idx < block_row_count; ++start_block...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `close`

```
                if (auto status = file_writer->Close(); !status.ok()) {
                    RecoverableError(Status::IOError(fmt::format("Failed to cl...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `code`

```
            }
            UnrecoverableError("Unreachable code!");
            return {};
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `column`

```
import :logger;
import :column_vector;
import :value;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `column_count`

```
    if (column_idx_array_.empty()) {
        size_t column_count = column_defs.size();
        select_columns.reserve(column_count);
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `column_data_type`

```

std::shared_ptr<arrow::DataType> GetArrowType(const DataType &column_data_type);

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `column_def`

```
import statement_common;
import column_def;
import logical_type;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `column_defs`

```
size_t PhysicalExport::ExportToJSONL(QueryContext *query_context, ExportOperatorState *export_op_state) {
    const std::vector<std::shared_ptr<Column...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `column_defs_`

```
size_t PhysicalExport::ExportToJSONL(QueryContext *query_context, ExportOperatorState *export_op_state) {
    const std::vector<std::shared_ptr<Column...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `column_id`

```
                               size_t row_limit,
                               std::vector<u64> column_idx_array,
                               std:...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `column_idx`

```
                               size_t row_limit,
                               std::vector<u64> column_idx_array,
                               std:...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `column_idx_array`

```
                               size_t row_limit,
                               std::vector<u64> column_idx_array,
                               std:...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `column_idx_array_`

```
      file_path_(std::move(file_path)), table_name_(std::move(table_name)), schema_name_(std::move(schema_name)), header_(header),
      delimiter_(de...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `column_logical_type`

```
std::shared_ptr<arrow::DataType> GetArrowType(const DataType &column_data_type) {
    switch (const auto column_logical_type = column_data_type.type()...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :new_catalog;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `column_type`

```

std::shared_ptr<arrow::ArrayBuilder> GetArrowBuilder(const DataType &column_type) {
    std::shared_ptr<arrow::ArrayBuilder> array_builder{};
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `column_vector`

```
import :logger;
import :column_vector;
import :value;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `column_vectors`

```
size_t PhysicalExport::ExportToCSV(QueryContext *query_context, ExportOperatorState *export_op_state) {
    return ExportToFileInner(query_context, ex...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `columns`

```

    std::vector<ColumnID> select_columns;
    // export all columns or export specific column index
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `commit_ts`

```
    TxnTimeStamp begin_ts = new_txn->BeginTS();
    TxnTimeStamp commit_ts = new_txn->CommitTS();

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `const`

```
PhysicalExport::PhysicalExport(u64 id,
                               const std::shared_ptr<TableInfo> &table_info,
                               std...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `consume_block`

```
    bool switch_to_new_file = false;
    auto consume_block =
        [&](std::vector<ColumnVector> &column_vectors, const Bitmask *bitmask, SegmentOf...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `continue`

```
                if (!bitmask.IsTrue(row_idx)) {
                    continue;
                }
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `count`

```
    ExportOperatorState *export_op_state = static_cast<ExportOperatorState *>(operator_state);
    size_t exported_row_count{0};
    switch (file_type...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `create_status`

```
    if (!parent_path.empty()) {
        Status create_status = VirtualStore::MakeDirectory(parent_path);
        if (!create_status.ok()) {
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
                        BlockID block_id = block_meta->block_id();
                        u32 segment_offset = block_id * DEFAULT_BLOCK_CAPACITY;
   ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Data`

```
                    case COLUMN_IDENTIFIER_ROW_ID: {
                        column_vectors[block_column_idx] = ColumnVector(std::make_shared<DataType...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `DataType`

```
                    case COLUMN_IDENTIFIER_ROW_ID: {
                        column_vectors[block_column_idx] = ColumnVector(std::make_shared<DataType...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Date32Builder`

```
        case LogicalType::kDate: {
            array_builder = std::make_shared<arrow::Date32Builder>();
            break;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `DefaultMemoryPool`

```

    arrow::MemoryPool *pool = arrow::DefaultMemoryPool();
    std::shared_ptr<arrow::Schema> schema = arrow::schema(std::move(fields));
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Dimension`

```

    i32 dimension = embedding_type_info->Dimension();

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `DoubleBuilder`

```
        case LogicalType::kDouble: {
            array_builder = std::make_shared<arrow::DoubleBuilder>();
            break;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `data`

```
import array_info;
import data_type;
import internal_types;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `data_type`

```
import array_info;
import data_type;
import internal_types;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `date32`

```
        case LogicalType::kDate:
            return arrow::date32();
        case LogicalType::kTime:
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `default`

```
import :buffer_manager;
import :default_values;
import :virtual_store;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `default_values`

```
import :buffer_manager;
import :default_values;
import :virtual_store;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `default_writer_properties`

```
        file_stream = std::move(file_stream_result).ValueOrDie();
        auto file_writer_result = parquet::arrow::FileWriter::Open(*schema, pool, fi...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `delimiter`

```
                               bool header,
                               char delimiter,
                               CopyFileType type,
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `delimiter_`

```
      file_path_(std::move(file_path)), table_name_(std::move(table_name)), schema_name_(std::move(schema_name)), header_(header),
      delimiter_(de...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `dimension`

```

    i32 dimension = embedding_type_info->Dimension();

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `double_builder`

```
                case EmbeddingDataType::kElemDouble: {
                    auto double_builder = std::make_shared<arrow::DoubleBuilder>();
           ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `dump`

```
        }
        std::string to_write = line_json.dump() + "\n";
        return to_write;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## E

### `EXPORT`

```

    auto result_msg = std::make_unique<std::string>(fmt::format("EXPORT {} Rows", exported_row_count));
    export_op_state->result_msg_ = std::move(...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `ElemType`

```
            const auto *array_info = static_cast<const ArrayInfo *>(column_data_type.type_info().get());
            auto element_arrow_type = GetArro...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `EmbeddingDataType`

```
    switch (embedding_type_info->Type()) {
        case EmbeddingDataType::kElemFloat: {
            // Supported
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `EmbeddingDataType2String`

```
            Status status = Status::NotSupport(fmt::format("Type: {}, only float element type embedding is supported now",
                           ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `EmbeddingInfo`

```

    EmbeddingInfo *embedding_type_info = static_cast<EmbeddingInfo *>(data_type->type_info().get());
    switch (embedding_type_info->Type()) {
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `EmbeddingType`

```
            Status status = Status::NotSupport(fmt::format("Type: {}, only float element type embedding is supported now",
                           ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Execute`

```

bool PhysicalExport::Execute(QueryContext *query_context, OperatorState *operator_state) {
    ExportOperatorState *export_op_state = static_cast<Exp...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Export`

```

PhysicalExport::PhysicalExport(u64 id,
                               const std::shared_ptr<TableInfo> &table_info,
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `ExportOperatorState`

```
bool PhysicalExport::Execute(QueryContext *query_context, OperatorState *operator_state) {
    ExportOperatorState *export_op_state = static_cast<Expo...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `ExportToCSV`

```
        case CopyFileType::kCSV: {
            exported_row_count = ExportToCSV(query_context, export_op_state);
            break;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `ExportToFVECS`

```
        case CopyFileType::kFVECS: {
            exported_row_count = ExportToFVECS(query_context, export_op_state);
            break;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `ExportToFileInner`

```
size_t PhysicalExport::ExportToCSV(QueryContext *query_context, ExportOperatorState *export_op_state) {
    return ExportToFileInner(query_context, ex...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `ExportToJSONL`

```
        case CopyFileType::kJSONL: {
            exported_row_count = ExportToJSONL(query_context, export_op_state);
            break;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `ExportToPARQUET`

```
        case CopyFileType::kPARQUET: {
            exported_row_count = ExportToPARQUET(query_context, export_op_state);
            break;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `element`

```
        default: {
            Status status = Status::NotSupport(fmt::format("Type: {}, only float element type embedding is supported now",
        ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `element_arrow_builder`

```
            const auto *array_info = static_cast<const ArrayInfo *>(column_type.type_info().get());
            auto element_arrow_builder = GetArrowB...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `element_arrow_type`

```
            const auto *array_info = static_cast<const ArrayInfo *>(column_data_type.type_info().get());
            auto element_arrow_type = GetArro...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `else`

```
                line += "\n";
            } else {
                line += delimiter_;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `embedding`

```
import logical_type;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `embedding_arrow_array_builder`

```
            const size_t dimension = embedding_info->Dimension();
            auto embedding_arrow_array_builder =
                std::make_shared<ar...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `embedding_element_builder`

```
            const auto *embedding_info = static_cast<const EmbeddingInfo *>(column_type.type_info().get());
            std::shared_ptr<arrow::ArrayBu...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `embedding_info`

```
import logical_type;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `embedding_type_info`

```

    EmbeddingInfo *embedding_type_info = static_cast<EmbeddingInfo *>(data_type->type_info().get());
    switch (embedding_type_info->Type()) {
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `emplace_back`

```
        for (ColumnID idx = 0; idx < column_count; ++idx) {
            select_columns.emplace_back(idx);
        }
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `empty`

```
    // export all columns or export specific column index
    if (column_idx_array_.empty()) {
        size_t column_count = column_defs.size();
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `end`

```
                    Value v = column_vectors[block_column_idx].GetValueByIndex(row_idx);
                    v.AppendToJson("_row_id", line_json);
   ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `export`

```

module infinity_core:physical_export.impl;

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `export_op_state`

```
bool PhysicalExport::Execute(QueryContext *query_context, OperatorState *operator_state) {
    ExportOperatorState *export_op_state = static_cast<Expo...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `exported`

```
    ExportOperatorState *export_op_state = static_cast<ExportOperatorState *>(operator_state);
    size_t exported_row_count{0};
    switch (file_type...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `exported_column_idx`

```

    u64 exported_column_idx = column_idx_array_[0];
    const std::vector<std::shared_ptr<ColumnDef>> &column_defs = table_info_->column_defs_;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `exported_column_vector`

```
            ColumnMeta column_meta(exported_column_idx, *block_meta);
            ColumnVector exported_column_vector;
            status = NewCatalog...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `exported_row_count`

```
    ExportOperatorState *export_op_state = static_cast<ExportOperatorState *>(operator_state);
    size_t exported_row_count{0};
    switch (file_type...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## F

### `FVECS`

```
        }
        case CopyFileType::kFVECS: {
            exported_row_count = ExportToFVECS(query_context, export_op_state);
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Failed`

```
                        if (!status.ok()) {
                            UnrecoverableError("Failed to get column vector");
                        }
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Field`

```

    std::vector<std::shared_ptr<arrow::Field>> fields;
    for (auto &column_id : select_columns) {
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `FieldVector`

```

            arrow::FieldVector fields{arrow::field("index", std::move(index_type))};
            if (value_type.has_value()) {
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `FileAccessMode`

```

    auto [file_handle, status] = VirtualStore::Open(file_path_, FileAccessMode::kWrite);
    if (!status.ok()) {
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `FileOutputStream`

```
    std::shared_ptr<arrow::Schema> schema = arrow::schema(std::move(fields));
    std::shared_ptr<arrow::io::FileOutputStream> file_stream;
    std::u...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `FileWriter`

```
    std::shared_ptr<arrow::io::FileOutputStream> file_stream;
    std::unique_ptr<parquet::arrow::FileWriter> file_writer;

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Finish`

```
    std::shared_ptr<arrow::Array> array;
    if (auto status = array_builder->Finish(&array); !status.ok()) {
        UnrecoverableError(fmt::format("...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `FixedSizeListBuilder`

```
            auto embedding_arrow_array_builder =
                std::make_shared<arrow::FixedSizeListBuilder>(arrow::DefaultMemoryPool(), embedding_e...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `FloatBuilder`

```
        case LogicalType::kFloat: {
            array_builder = std::make_shared<arrow::FloatBuilder>();
            break;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `false`

```
        }
        return false;
    };
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `field`

```

    std::vector<std::shared_ptr<arrow::Field>> fields;
    for (auto &column_id : select_columns) {
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `field_builders`

```
            auto struct_type = arrow::struct_({arrow::field("index", index_builder->type()), arrow::field("value", value_builder->type())});
         ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `fields`

```

    std::vector<std::shared_ptr<arrow::Field>> fields;
    for (auto &column_id : select_columns) {
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `file_handle`

```
import :virtual_store;
import :local_file_handle;
import :knn_filter;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `file_no_`

```
    size_t row_count{0};
    size_t file_no_{0};

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `file_path`

```
                               std::string table_name,
                               std::string file_path,
                               bool heade...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `file_path_`

```
    : PhysicalOperator(PhysicalOperatorType::kExport, nullptr, nullptr, id, load_metas), table_info_(table_info), file_type_(type),
      file_path_(s...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `file_stream`

```
    std::shared_ptr<arrow::Schema> schema = arrow::schema(std::move(fields));
    std::shared_ptr<arrow::io::FileOutputStream> file_stream;
    std::u...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `file_stream_result`

```
        file_stream.reset();
        auto file_stream_result = arrow::io::FileOutputStream::Open(output_file_path, pool);
        if (!file_stream_res...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `file_type_`

```
                               std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalOperator(PhysicalOperatorType::kExport, nullptr, nullp...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `file_writer`

```
    std::shared_ptr<arrow::io::FileOutputStream> file_stream;
    std::unique_ptr<parquet::arrow::FileWriter> file_writer;

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `file_writer_result`

```
        file_stream = std::move(file_stream_result).ValueOrDie();
        auto file_writer_result = parquet::arrow::FileWriter::Open(*schema, pool, fi...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `fixed_size_list`

```
            }
            auto arrow_embedding_type = arrow::fixed_size_list(std::move(arrow_embedding_elem_type), dimension);
            if (column_...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `float`

```
        default: {
            Status status = Status::NotSupport(fmt::format("Type: {}, only float element type embedding is supported now",
        ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `float16`

```
        case LogicalType::kFloat16:
            return arrow::float16();
        case LogicalType::kBFloat16:
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `float16_builder`

```
                case EmbeddingDataType::kElemFloat16: {
                    auto float16_builder = std::make_shared<arrow::HalfFloatBuilder>();
      ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `float32`

```
        case LogicalType::kBFloat16:
            return arrow::float32();
        case LogicalType::kFloat:
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `float64`

```
        case LogicalType::kDouble:
            return arrow::float64();
        case LogicalType::kDate:
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `float_builder`

```
                case EmbeddingDataType::kElemFloat: {
                    auto float_builder = std::make_shared<arrow::FloatBuilder>();
              ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `fmt`

```

    auto result_msg = std::make_unique<std::string>(fmt::format("EXPORT {} Rows", exported_row_count));
    export_op_state->result_msg_ = std::move(...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `format`

```

    auto result_msg = std::make_unique<std::string>(fmt::format("EXPORT {} Rows", exported_row_count));
    export_op_state->result_msg_ = std::move(...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `function`

```
                                         ExportOperatorState *export_op_state,
                                         std::function<std::string(cons...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## G

### `GetArrowBuilder`

```

std::shared_ptr<arrow::ArrayBuilder> GetArrowBuilder(const DataType &column_type) {
    std::shared_ptr<arrow::ArrayBuilder> array_builder{};
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `GetArrowType`

```

std::shared_ptr<arrow::DataType> GetArrowType(const DataType &column_data_type);

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `GetColumnVector`

```
                        ColumnMeta column_meta(select_column_idx, *block_meta);
                        Status status = NewCatalog::GetColumnVector(co...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `GetCreateTSVector`

```
                        column_vectors[block_column_idx].Initialize(ColumnVectorType::kFlat, block_row_count);
                        Status status =...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `GetDeleteTSVector`

```
                        column_vectors[block_column_idx].Initialize(ColumnVectorType::kFlat, block_row_count);
                        Status status =...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `GetEmbedding`

```
    auto append_line = [&](const Value &v) {
        std::span<char> embedding = v.GetEmbedding();

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `GetNewTxn`

```

    NewTxn *new_txn = query_context->GetNewTxn();
    TxnTimeStamp begin_ts = new_txn->BeginTS();
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `GetParentPath`

```

    std::string parent_path = VirtualStore::GetParentPath(file_path_);
    if (!parent_path.empty()) {
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `GetRowCnt1`

```
            column_vectors.resize(select_column_count);
            auto [block_row_count, status] = block_meta->GetRowCnt1();
            if (!status...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `GetValueByIndex`

```
        for (size_t select_column_idx = 0; select_column_idx < column_vectors.size(); ++select_column_idx) {
            Value v = column_vectors[sele...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Going`

```
    const std::map<SegmentID, NewSegmentSnapshot> &segment_block_index_ref = block_index_->new_segment_block_index_;
    LOG_DEBUG(fmt::format("Going ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `get`

```
                default: {
                    ColumnDef *column_def = column_defs[select_column_idx].get();
                    Value v = column_vect...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `get_column_def`

```
                        Status status = NewCatalog::GetColumnVector(column_meta,
                                                                    c...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `goto`

```
                if (end) {
                    goto new_label_return;
                }
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## H

### `HalfFloatBuilder`

```
        case LogicalType::kFloat16: {
            array_builder = std::make_shared<arrow::HalfFloatBuilder>();
            break;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `has_value`

```
            arrow::FieldVector fields{arrow::field("index", std::move(index_type))};
            if (value_type.has_value()) {
                fields....
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `header`

```
                               std::string file_path,
                               bool header,
                               char delimiter,
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `header_`

```
    : PhysicalOperator(PhysicalOperatorType::kExport, nullptr, nullptr, id, load_metas), table_info_(table_info), file_type_(type),
      file_path_(s...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## I

### `IOError`

```
        if (!file_stream_result.ok()) {
            RecoverableError(Status::IOError(file_stream_result.status().ToString()));
        }
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Index`

```
                               std::vector<u64> column_idx_array,
                               std::shared_ptr<BlockIndex> block_index,
            ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `IndexType`

```
            std::optional<std::shared_ptr<arrow::DataType>> value_type = std::nullopt;
            switch (sparse_info->IndexType()) {
               ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Init`

```

void PhysicalExport::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Initialize`

```
                        column_vectors[block_column_idx] = ColumnVector(std::make_shared<DataType>(LogicalType::kRowID));
                        colu...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Int16Builder`

```
        case LogicalType::kSmallInt: {
            array_builder = std::make_shared<arrow::Int16Builder>();
            break;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Int32Builder`

```
        case LogicalType::kInteger: {
            array_builder = std::make_shared<arrow::Int32Builder>();
            break;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Int64Builder`

```
        case LogicalType::kBigInt: {
            array_builder = std::make_shared<arrow::Int64Builder>();
            break;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Int8Builder`

```
        case LogicalType::kTinyInt: {
            array_builder = std::make_shared<arrow::Int8Builder>();
            break;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Invalid`

```
                }
                case EmbeddingDataType::kElemInvalid: {
                    UnrecoverableError("Invalid case EmbeddingDataType::kEle...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `IsTrue`

```
            for (size_t row_idx = 0; row_idx < block_row_count; ++row_idx) {
                if (!bitmask.IsTrue(row_idx)) {
                    conti...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `i32`

```

    i32 dimension = embedding_type_info->Dimension();

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `idx`

```
                               size_t row_limit,
                               std::vector<u64> column_idx_array,
                               std:...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `implemented`

```
                    case COLUMN_IDENTIFIER_DELETE: {
                        UnrecoverableError("Not implemented");
                        break;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `import`

```

import :physical_export;
import :query_context;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `index`

```
import :knn_filter;
import :block_index;
import :new_txn;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `index_builder`

```
            const auto *sparse_info = static_cast<const SparseInfo *>(column_type.type_info().get());
            std::shared_ptr<arrow::ArrayBuilder>...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `index_type`

```
            const auto *sparse_info = static_cast<const SparseInfo *>(column_data_type.type_info().get());
            std::shared_ptr<arrow::DataType...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_export.impl;

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_export.impl;

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `init_file_stream_writer`

```

    auto init_file_stream_writer = [&pool, &schema, &file_stream, &file_writer](const std::string &output_file_path) {
        file_writer.reset();
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `int16`

```
        case LogicalType::kSmallInt:
            return arrow::int16();
        case LogicalType::kInteger:
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `int16_builder`

```
                case EmbeddingDataType::kElemInt16: {
                    auto int16_builder = std::make_shared<arrow::Int16Builder>();
              ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `int32`

```
        case LogicalType::kInteger:
            return arrow::int32();
        case LogicalType::kBigInt:
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `int32_builder`

```
                case EmbeddingDataType::kElemInt32: {
                    auto int32_builder = std::make_shared<arrow::Int32Builder>();
              ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `int64`

```
        case LogicalType::kBigInt:
            return arrow::int64();
        case LogicalType::kFloat16:
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `int64_builder`

```
                case EmbeddingDataType::kElemInt64: {
                    auto int64_builder = std::make_shared<arrow::Int64Builder>();
              ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `int8`

```
        case LogicalType::kTinyInt:
            return arrow::int8();
        case LogicalType::kSmallInt:
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `int8_builder`

```
                case EmbeddingDataType::kElemInt8: {
                    auto int8_builder = std::make_shared<arrow::Int8Builder>();
                 ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `internal_types`

```
import data_type;
import internal_types;

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `invalid`

```
                default: {
                    UnrecoverableError("Index type invalid");
                }
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## J

### `json`

```
    return ExportToFileInner(query_context, export_op_state, [&](const std::vector<ColumnVector> &column_vectors, size_t row_idx) {
        nlohmann::...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `knn_filter`

```
import :local_file_handle;
import :knn_filter;
import :block_index;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `LOG_DEBUG`

```
    const std::map<SegmentID, NewSegmentSnapshot> &segment_block_index_ref = block_index_->new_segment_block_index_;
    LOG_DEBUG(fmt::format("Going ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `ListBuilder`

```
                    auto int8_builder = std::make_shared<arrow::Int8Builder>();
                    index_builder = std::make_shared<arrow::ListBuilde...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `LoadMeta`

```
                               std::shared_ptr<BlockIndex> block_index,
                               std::shared_ptr<std::vector<LoadMeta>> load_met...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `LogicalType`

```
            switch (v.type().type()) {
                case LogicalType::kArray:
                case LogicalType::kEmbedding:
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `limit_`

```
      file_path_(std::move(file_path)), table_name_(std::move(table_name)), schema_name_(std::move(schema_name)), header_(header),
      delimiter_(de...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `line`

```
    return ExportToFileInner(query_context, export_op_state, [this](const std::vector<ColumnVector> &column_vectors, size_t row_idx) {
        std::st...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `line_json`

```
    return ExportToFileInner(query_context, export_op_state, [&](const std::vector<ColumnVector> &column_vectors, size_t row_idx) {
        nlohmann::...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `line_to_string`

```
                                         ExportOperatorState *export_op_state,
                                         std::function<std::string(cons...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `list`

```
                case EmbeddingDataType::kElemInt8: {
                    index_type = arrow::list(arrow::int8());
                    break;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `load_metas`

```
                               std::shared_ptr<BlockIndex> block_index,
                               std::shared_ptr<std::vector<LoadMeta>> load_met...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `local_file_handle`

```
import :virtual_store;
import :local_file_handle;
import :knn_filter;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `logger`

```
import :operator_state;
import :logger;
import :column_vector;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `logical_type`

```
import column_def;
import logical_type;
import embedding_info;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## M

### `Make`

```
    if (!parent_path.empty()) {
        Status create_status = VirtualStore::MakeDirectory(parent_path);
        if (!create_status.ok()) {
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `MakeDirectory`

```
    if (!parent_path.empty()) {
        Status create_status = VirtualStore::MakeDirectory(parent_path);
        if (!create_status.ok()) {
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `MemoryPool`

```

    arrow::MemoryPool *pool = arrow::DefaultMemoryPool();
    std::shared_ptr<arrow::Schema> schema = arrow::schema(std::move(fields));
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `make_shared`

```
                    case COLUMN_IDENTIFIER_ROW_ID: {
                        column_vectors[block_column_idx] = ColumnVector(std::make_shared<DataType...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `make_unique`

```

    auto result_msg = std::make_unique<std::string>(fmt::format("EXPORT {} Rows", exported_row_count));
    export_op_state->result_msg_ = std::move(...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `map`

```
import :new_catalog;
import :roaring_bitmap;

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `message`

```
            if (!status.ok()) {
                UnrecoverableError(status.message());
            }
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_export.impl;

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `move`

```
    : PhysicalOperator(PhysicalOperatorType::kExport, nullptr, nullptr, id, load_metas), table_info_(table_info), file_type_(type),
      file_path_(s...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## N

### `NewCatalog`

```
                        column_vectors[block_column_idx].Initialize(ColumnVectorType::kFlat, block_row_count);
                        Status status =...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `NewSegmentSnapshot`

```

    const std::map<SegmentID, NewSegmentSnapshot> &segment_block_index_ref = block_index_->new_segment_block_index_;
    LOG_DEBUG(fmt::format("Going...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `NewTxn`

```

    NewTxn *new_txn = query_context->GetNewTxn();
    TxnTimeStamp begin_ts = new_txn->BeginTS();
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Not`

```
        default: {
            UnrecoverableError("Not supported file type");
        }
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `NotSupport`

```
        default: {
            Status status = Status::NotSupport(fmt::format("Type: {}, only float element type embedding is supported now",
        ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `need_switch_to_new_file`

```
        for (size_t start_block_row_idx = 0; start_block_row_idx < block_row_count; ++start_block_row_idx) {
            bool need_switch_to_new_file ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `new_catalog`

```
import :column_meta;
import :new_catalog;
import :roaring_bitmap;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `new_file_handle`

```
            std::string new_file_path = fmt::format("{}.part{}", file_path_, file_no_);
            auto [new_file_handle, new_status] = VirtualStore:...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `new_file_path`

```
            ++file_no_;
            std::string new_file_path = fmt::format("{}.part{}", file_path_, file_no_);
            auto [new_file_handle, new...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `new_label_return`

```
                if (end) {
                    goto new_label_return;
                }
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `new_segment_block_index_`

```

    const std::map<SegmentID, NewSegmentSnapshot> &segment_block_index_ref = block_index_->new_segment_block_index_;
    LOG_DEBUG(fmt::format("Going...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `new_segment_block_index_ref`

```
    TxnTimeStamp commit_ts = new_txn->CommitTS();
    std::map<SegmentID, NewSegmentSnapshot> &new_segment_block_index_ref = block_index_->new_segment...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `new_status`

```
            std::string new_file_path = fmt::format("{}.part{}", file_path_, file_no_);
            auto [new_file_handle, new_status] = VirtualStore:...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `new_txn`

```
import :block_index;
import :new_txn;
import :block_meta;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `nlohmann`

```
    return ExportToFileInner(query_context, export_op_state, [&](const std::vector<ColumnVector> &column_vectors, size_t row_idx) {
        nlohmann::...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `now`

```
        default: {
            Status status = Status::NotSupport(fmt::format("Type: {}, only float element type embedding is supported now",
        ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `nullopt`

```
            std::shared_ptr<arrow::DataType> index_type;
            std::optional<std::shared_ptr<arrow::DataType>> value_type = std::nullopt;
      ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `nullptr`

```
                               std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalOperator(PhysicalOperatorType::kExport, nullptr, nullp...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## O

### `Only`

```
                                                                    block_row_count,
                                                                 ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Open`

```

    auto [file_handle, status] = VirtualStore::Open(file_path_, FileAccessMode::kWrite);
    if (!status.ok()) {
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `OperatorState`

```

bool PhysicalExport::Execute(QueryContext *query_context, OperatorState *operator_state) {
    ExportOperatorState *export_op_state = static_cast<Exp...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Output`

```
    if (header_ && file_type_ == CopyFileType::kCSV) {
        // Output CSV header
        std::string header;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `offset`

```
                               CopyFileType type,
                               size_t offset,
                               size_t limit,
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `offset_`

```
      file_path_(std::move(file_path)), table_name_(std::move(table_name)), schema_name_(std::move(schema_name)), header_(header),
      delimiter_(de...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `one`

```
    if (column_idx_array_.size() != 1) {
        UnrecoverableError("Only one column with embedding data type can be exported as FVECS file");
    }
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `only`

```
        default: {
            Status status = Status::NotSupport(fmt::format("Type: {}, only float element type embedding is supported now",
        ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :logger;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `optional`

```
            std::shared_ptr<arrow::DataType> index_type;
            std::optional<std::shared_ptr<arrow::DataType>> value_type = std::nullopt;
      ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `output_file_path`

```

    auto init_file_stream_writer = [&pool, &schema, &file_stream, &file_writer](const std::string &output_file_path) {
        file_writer.reset();
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## P

### `PARQUET`

```
        }
        case CopyFileType::kPARQUET: {
            exported_row_count = ExportToPARQUET(query_context, export_op_state);
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `PhysicalExport`

```

PhysicalExport::PhysicalExport(u64 id,
                               const std::shared_ptr<TableInfo> &table_info,
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `PhysicalOperator`

```
                               std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalOperator(PhysicalOperatorType::kExport, nullptr, nullp...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `PhysicalOperatorType`

```
                               std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalOperator(PhysicalOperatorType::kExport, nullptr, nullp...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `parent_path`

```

    std::string parent_path = VirtualStore::GetParentPath(file_path_);
    if (!parent_path.empty()) {
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `parquet`

```
    std::shared_ptr<arrow::io::FileOutputStream> file_stream;
    std::unique_ptr<parquet::arrow::FileWriter> file_writer;

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `part`

```
import std;
import third_party;

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `physical_export`

```

module infinity_core:physical_export.impl;

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `pool`

```

    arrow::MemoryPool *pool = arrow::DefaultMemoryPool();
    std::shared_ptr<arrow::Schema> schema = arrow::schema(std::move(fields));
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `push_back`

```
                }
                block_rows_for_output.push_back(start_block_row_idx);
                ++row_count;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalExport::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `query_context`

```
import :physical_export;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## R

### `RecordBatch`

```
            }
            std::shared_ptr<arrow::RecordBatch> block_batch = arrow::RecordBatch::Make(schema, block_rows_for_output.size(), std::move(b...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `RecoverableError`

```
        if (!create_status.ok()) {
            RecoverableError(create_status);
        }
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `RowID`

```
                    case COLUMN_IDENTIFIER_ROW_ID: {
                        column_vectors[block_column_idx] = ColumnVector(std::make_shared<DataType...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Rows`

```

    auto result_msg = std::make_unique<std::string>(fmt::format("EXPORT {} Rows", exported_row_count));
    export_op_state->result_msg_ = std::move(...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `record`

```
            if (auto status = file_writer->WriteRecordBatch(*block_batch); !status.ok()) {
                RecoverableError(Status::IOError(fmt::forma...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `reset`

```
    auto init_file_stream_writer = [&pool, &schema, &file_stream, &file_writer](const std::string &output_file_path) {
        file_writer.reset();
  ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `resize`

```
            std::vector<ColumnVector> column_vectors;
            column_vectors.resize(select_column_count);
            auto [block_row_count, statu...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `result_msg`

```

    auto result_msg = std::make_unique<std::string>(fmt::format("EXPORT {} Rows", exported_row_count));
    export_op_state->result_msg_ = std::move(...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `result_msg_`

```
    auto result_msg = std::make_unique<std::string>(fmt::format("EXPORT {} Rows", exported_row_count));
    export_op_state->result_msg_ = std::move(r...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `return`

```
    export_op_state->SetComplete();
    return true;
}
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `roaring_bitmap`

```
import :new_catalog;
import :roaring_bitmap;

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `row`

```
                               size_t limit,
                               size_t row_limit,
                               std::vector<u64> column_i...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `row_count`

```
    ExportOperatorState *export_op_state = static_cast<ExportOperatorState *>(operator_state);
    size_t exported_row_count{0};
    switch (file_type...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `row_idx`

```
size_t PhysicalExport::ExportToCSV(QueryContext *query_context, ExportOperatorState *export_op_state) {
    return ExportToFileInner(query_context, ex...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `row_limit`

```
                               size_t limit,
                               size_t row_limit,
                               std::vector<u64> column_i...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `row_limit_`

```
      file_path_(std::move(file_path)), table_name_(std::move(table_name)), schema_name_(std::move(schema_name)), header_(header),
      delimiter_(de...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## S

### `SECOND`

```
        case LogicalType::kTime:
            return arrow::time32(arrow::TimeUnit::SECOND);
        case LogicalType::kDateTime:
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Schema`

```
    arrow::MemoryPool *pool = arrow::DefaultMemoryPool();
    std::shared_ptr<arrow::Schema> schema = arrow::schema(std::move(fields));
    std::share...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `SegmentID`

```

    const std::map<SegmentID, NewSegmentSnapshot> &segment_block_index_ref = block_index_->new_segment_block_index_;
    LOG_DEBUG(fmt::format("Going...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `SegmentOffset`

```
    auto consume_block =
        [&](std::vector<ColumnVector> &column_vectors, const Bitmask *bitmask, SegmentOffset segment_offset, const size_t blo...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `SetBlockDeleteBitmask`

```
            Bitmask bitmask(block_row_count);
            status = NewCatalog::SetBlockDeleteBitmask(*block_meta, begin_ts, commit_ts, bitmask);
     ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `SetComplete`

```

    export_op_state->SetComplete();
    return true;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `SparseInfo`

```
        case LogicalType::kSparse: {
            const auto *sparse_info = static_cast<const SparseInfo *>(column_data_type.type_info().get());
      ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Status`

```
    if (!parent_path.empty()) {
        Status create_status = VirtualStore::MakeDirectory(parent_path);
        if (!create_status.ok()) {
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `StringBuilder`

```
        case LogicalType::kVarchar: {
            array_builder = std::make_shared<arrow::StringBuilder>();
            break;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `StructBuilder`

```
            }
            array_builder = std::make_shared<arrow::StructBuilder>(struct_type, arrow::DefaultMemoryPool(), std::move(field_builders));
...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Supported`

```
        case EmbeddingDataType::kElemFloat: {
            // Supported
            break;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `schema`

```
                               const std::shared_ptr<TableInfo> &table_info,
                               std::string schema_name,
                 ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `schema_name`

```
                               const std::shared_ptr<TableInfo> &table_info,
                               std::string schema_name,
                 ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `schema_name_`

```
    : PhysicalOperator(PhysicalOperatorType::kExport, nullptr, nullptr, id, load_metas), table_info_(table_info), file_type_(type),
      file_path_(s...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `segment`

```

    const std::map<SegmentID, NewSegmentSnapshot> &segment_block_index_ref = block_index_->new_segment_block_index_;
    LOG_DEBUG(fmt::format("Going...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `segment_block_index_ref`

```

    const std::map<SegmentID, NewSegmentSnapshot> &segment_block_index_ref = block_index_->new_segment_block_index_;
    LOG_DEBUG(fmt::format("Going...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `segment_id`

```

    for (auto &[segment_id, segment_snapshot] : segment_block_index_ref) {
        size_t block_count = segment_snapshot.block_map().size();
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `segment_offset`

```
                        BlockID block_id = block_meta->block_id();
                        u32 segment_offset = block_id * DEFAULT_BLOCK_CAPACITY;
   ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `segment_snapshot`

```

    for (auto &[segment_id, segment_snapshot] : segment_block_index_ref) {
        size_t block_count = segment_snapshot.block_map().size();
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `select_column_count`

```

    size_t select_column_count = select_columns.size();

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `select_column_idx`

```
        std::string line;
        for (size_t select_column_idx = 0; select_column_idx < column_vectors.size(); ++select_column_idx) {
            Val...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `select_columns`

```

    std::vector<ColumnID> select_columns;
    // export all columns or export specific column index
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `shared_ptr`

```
PhysicalExport::PhysicalExport(u64 id,
                               const std::shared_ptr<TableInfo> &table_info,
                               std...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `size`

```
                               CopyFileType type,
                               size_t offset,
                               size_t limit,
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `size_bytes`

```
        file_handle->Append(&dimension, sizeof(dimension));
        file_handle->Append(embedding.data(), embedding.size_bytes());

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `size_t`

```
                               CopyFileType type,
                               size_t offset,
                               size_t limit,
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `sizeof`

```

        file_handle->Append(&dimension, sizeof(dimension));
        file_handle->Append(embedding.data(), embedding.size_bytes());
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `span`

```
    auto append_line = [&](const Value &v) {
        std::span<char> embedding = v.GetEmbedding();

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `sparse_info`

```
import embedding_info;
import sparse_info;
import array_info;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `start_block_row_idx`

```
        std::vector<u32> block_rows_for_output;
        for (size_t start_block_row_idx = 0; start_block_row_idx < block_row_count; ++start_block_row_...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `statement_common`

```

import statement_common;
import column_def;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `static_cast`

```
bool PhysicalExport::Execute(QueryContext *query_context, OperatorState *operator_state) {
    ExportOperatorState *export_op_state = static_cast<Expo...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `status`

```
import :virtual_store;
import :status;
import :buffer_manager;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `string`

```
                               const std::shared_ptr<TableInfo> &table_info,
                               std::string schema_name,
                 ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `struct_`

```
            }
            return arrow::struct_(std::move(fields));
        }
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `struct_type`

```
            }
            auto struct_type = arrow::struct_({arrow::field("index", index_builder->type()), arrow::field("value", value_builder->type()...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `supported`

```
        default: {
            UnrecoverableError("Not supported file type");
        }
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `switch`

```
    size_t exported_row_count{0};
    switch (file_type_) {
        case CopyFileType::kCSV: {
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `switch_to_new_file`

```
    size_t file_no_{0};
    bool switch_to_new_file = false;
    auto consume_block =
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## T

### `TableInfo`

```
PhysicalExport::PhysicalExport(u64 id,
                               const std::shared_ptr<TableInfo> &table_info,
                               std...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Time32Builder`

```
        case LogicalType::kTime: {
            array_builder = std::make_shared<arrow::Time32Builder>(arrow::time32(arrow::TimeUnit::SECOND), arrow::D...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `TimeUnit`

```
        case LogicalType::kTime:
            return arrow::time32(arrow::TimeUnit::SECOND);
        case LogicalType::kDateTime:
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `TimestampBuilder`

```
        case LogicalType::kTimestamp: {
            array_builder = std::make_shared<arrow::TimestampBuilder>(arrow::timestamp(arrow::TimeUnit::SECOND...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `ToString`

```
                case LogicalType::kSparse: {
                    line += fmt::format("\"{}\"", v.ToString());
                    break;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `TxnTimeStamp`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    TxnTimeStamp begin_ts = new_txn->BeginTS();
    TxnTimeStamp commit_ts = new_txn->CommitTS();
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Type`

```
                               char delimiter,
                               CopyFileType type,
                               size_t offset,
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `table`

```
PhysicalExport::PhysicalExport(u64 id,
                               const std::shared_ptr<TableInfo> &table_info,
                               std...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `table_info`

```
PhysicalExport::PhysicalExport(u64 id,
                               const std::shared_ptr<TableInfo> &table_info,
                               std...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `table_info_`

```
                               std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalOperator(PhysicalOperatorType::kExport, nullptr, nullp...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `table_name`

```
                               std::string schema_name,
                               std::string table_name,
                               std::str...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `table_name_`

```
    : PhysicalOperator(PhysicalOperatorType::kExport, nullptr, nullptr, id, load_metas), table_info_(table_info), file_type_(type),
      file_path_(s...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `tensor_array_arrow_array_builder`

```
            }
            auto tensor_array_arrow_array_builder = std::make_shared<arrow::ListBuilder>(arrow::DefaultMemoryPool(), tensor_arrow_array_...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `tensor_arrow_array_builder`

```
            }
            auto tensor_arrow_array_builder = std::make_shared<arrow::ListBuilder>(arrow::DefaultMemoryPool(), embedding_arrow_array_bui...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `time32`

```
        case LogicalType::kTime:
            return arrow::time32(arrow::TimeUnit::SECOND);
        case LogicalType::kDateTime:
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `timestamp`

```
                    Value v = column_vectors[block_column_idx].GetValueByIndex(row_idx);
                    v.AppendToJson("_create_timestamp", line_...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `to_write`

```
        }
        std::string to_write = line_json.dump() + "\n";
        return to_write;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `true`

```
    export_op_state->SetComplete();
    return true;
}
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `type`

```
import column_def;
import logical_type;
import embedding_info;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `type_info`

```

    EmbeddingInfo *embedding_type_info = static_cast<EmbeddingInfo *>(data_type->type_info().get());
    switch (embedding_type_info->Type()) {
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## U

### `UInt8Builder`

```
                case EmbeddingDataType::kElemUInt8: {
                    auto uint8_builder = std::make_shared<arrow::UInt8Builder>();
              ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Unreachable`

```
            }
            UnrecoverableError("Unreachable code!");
            return {};
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `UnrecoverableError`

```
        default: {
            UnrecoverableError("Not supported file type");
        }
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `u32`

```
                        BlockID block_id = block_meta->block_id();
                        u32 segment_offset = block_id * DEFAULT_BLOCK_CAPACITY;
   ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `u64`

```

PhysicalExport::PhysicalExport(u64 id,
                               const std::shared_ptr<TableInfo> &table_info,
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `uint8`

```
                case EmbeddingDataType::kElemUInt8: {
                    value_type = arrow::list(arrow::uint8());
                    break;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `uint8_builder`

```
                case EmbeddingDataType::kElemUInt8: {
                    auto uint8_builder = std::make_shared<arrow::UInt8Builder>();
              ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `unique_ptr`

```
    std::shared_ptr<arrow::io::FileOutputStream> file_stream;
    std::unique_ptr<parquet::arrow::FileWriter> file_writer;

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `utf8`

```
        case LogicalType::kVarchar:
            return arrow::utf8();
        case LogicalType::kSparse: {
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## V

### `Value`

```
        for (size_t select_column_idx = 0; select_column_idx < column_vectors.size(); ++select_column_idx) {
            Value v = column_vectors[sele...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `ValueOrDie`

```
        }
        file_stream = std::move(file_stream_result).ValueOrDie();
        auto file_writer_result = parquet::arrow::FileWriter::Open(*schema...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `VirtualStore`

```

    std::string parent_path = VirtualStore::GetParentPath(file_path_);
    if (!parent_path.empty()) {
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :virtual_store;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `value_builder`

```
            std::shared_ptr<arrow::ArrayBuilder> index_builder = nullptr;
            std::shared_ptr<arrow::ArrayBuilder> value_builder = nullptr;
  ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `value_type`

```
            std::shared_ptr<arrow::DataType> index_type;
            std::optional<std::shared_ptr<arrow::DataType>> value_type = std::nullopt;
      ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `vector`

```
import :logger;
import :column_vector;
import :value;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `virtual_store`

```
import :value;
import :virtual_store;
import :status;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `void`

```

void PhysicalExport::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `WriteRecordBatch`

```
            std::shared_ptr<arrow::RecordBatch> block_batch = arrow::RecordBatch::Make(schema, block_rows_for_output.size(), std::move(block_arrays));...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `write`

```
        }
        std::string to_write = line_json.dump() + "\n";
        return to_write;
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


## _

### `_create_timestamp`

```
                    Value v = column_vectors[block_column_idx].GetValueByIndex(row_idx);
                    v.AppendToJson("_create_timestamp", line_...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `_delete_timestamp`

```
                    Value v = column_vectors[block_column_idx].GetValueByIndex(row_idx);
                    v.AppendToJson("_delete_timestamp", line_...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)

### `_row_id`

```
                    Value v = column_vectors[block_column_idx].GetValueByIndex(row_idx);
                    v.AppendToJson("_row_id", line_json);
   ...
```

[↑ Back to docs](physical_export_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
