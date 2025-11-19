# Keywords Index: physical_import_impl.cpp

**Source:** `src/executor/operator/physical_import_impl.cpp`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Abort`

```

        parser.Abort(); // return zsv_status_cancelled
        return;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `AddRowCnt`

```

    void AddRowCnt() {
        ++row_count_;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `AppendByConstantExpr`

```
            auto const_expr = dynamic_cast<ConstantExpr *>(column_def->default_expr_.get());
            column_vector.AppendByConstantExpr(const_expr...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `AppendByPtr`

```
        ColumnVector &column_vector = import_ctx->GetColumnVector(0);
        column_vector.AppendByPtr(reinterpret_cast<char *>(buffer.get()));

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `AppendByStringView`

```
                std::string_view str_view = std::string_view((char *)cell.str, cell.len);
                column_vector.AppendByStringView(str_view);
...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `AppendSparse`

```
        size_t nnz = index_vec.size();
        column_vector.AppendSparse(nnz, static_cast<DataType *>(nullptr), index_vec.data());
    } else {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `AppendToTensorArray`

```
                }
                value.AppendToTensorArray(embedding_data);
            }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `AppendValue`

```
        ColumnVector &column_vector = import_ctx->GetColumnVector(0);
        column_vector.AppendValue(value);

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Array`

```
                        case simdjson::number_type::signed_integer: {
                            auto res = std::make_shared<ConstantExpr>(LiteralTyp...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ArrayInfo`

```
        case LogicalType::kArray: {
            auto array_info = std::static_pointer_cast<ArrayInfo>(data_type.type_info());
            const auto &...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Arrow`

```

    // Configure Arrow-specific Parquet reader settings
    auto arrow_reader_props = arrow::ParquetArrowReaderProperties();
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ArrowResult`

```

    for (arrow::ArrowResult<std::shared_ptr<arrow::RecordBatch>> maybe_batch : *rb_reader) {
        if (!maybe_batch.ok()) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Attempt`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `array`

```
import sparse_info;
import array_info;
import column_def;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `array_elements`

```
            const auto end_offset = list_array->value_offset(value_idx + 1);
            const auto array_elements = list_array->values();
           ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `array_info`

```
import sparse_info;
import array_info;
import column_def;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `array_size`

```
        case simdjson::json_type::array: {
            const u32 array_size = doc.count_elements();
            if (array_size == 0) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `array_value_vec`

```
            const auto array_elements = list_array->values();
            std::vector<Value> array_value_vec;
            for (auto j = start_offset; ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `arrow`

```

Status CheckParquetColumns(TableInfo *table_info, arrow::ParquetFileReader *arrow_reader) {
    std::shared_ptr<arrow::Schema> schema;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `arrow_reader`

```

Status CheckParquetColumns(TableInfo *table_info, arrow::ParquetFileReader *arrow_reader) {
    std::shared_ptr<arrow::Schema> schema;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `arrow_reader_props`

```
    // Configure Arrow-specific Parquet reader settings
    auto arrow_reader_props = arrow::ParquetArrowReaderProperties();
    arrow_reader_props.se...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `assert`

```

#include <cassert>
#include <cerrno>
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `auto`

```
        column_types_.reserve(column_defs_.size());
        for (const auto &column_def : column_defs_) {
            column_types_.push_back(column_d...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `BFloat16T`

```
                    float v = val.get<float>(v);
                    BFloat16T bfloat16_v(v);
                    column_vector.AppendByPtr(reinterpre...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `BigIntT`

```
        case EmbeddingDataType::kElemInt64: {
            return ConvertCSRIndice<BigIntT>(reinterpret_cast<i32 *>(tmp_indice_ptr.get()), nnz);
      ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `BooleanArray`

```
        case EmbeddingDataType::kElemBit: {
            ParquetSparseValueHandler<IndexType, IndexArray, bool, arrow::BooleanArray>(sparse_info,
     ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `BufferManager`

```

        BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
        for (auto &object_path : object_paths) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Build`

```

std::shared_ptr<ConstantExpr> BuildConstantExprFromJson(std::string_view object_sv) {
    simdjson::padded_string json_str(object_sv);
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `BuildConstantExprFromJson`

```

std::shared_ptr<ConstantExpr> BuildConstantExprFromJson(std::string_view object_sv) {
    simdjson::padded_string json_str(object_sv);
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `BuildConstantSparseExprFromJson`

```

std::shared_ptr<ConstantExpr> BuildConstantSparseExprFromJson(std::string_view object_sv, const SparseInfo *sparse_info) {
    std::shared_ptr<Consta...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `batch`

```
    auto arrow_reader_props = arrow::ParquetArrowReaderProperties();
    arrow_reader_props.set_batch_size(DEFAULT_BLOCK_CAPACITY);

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `batch_col_count`

```
        const auto batch_row_count = batch->num_rows();
        const auto batch_col_count = batch->num_columns();

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `batch_row_count`

```
        auto batch = maybe_batch.MoveValueUnsafe();
        const auto batch_row_count = batch->num_rows();
        const auto batch_col_count = batch...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `batch_row_id`

```

        for (i64 batch_row_id = 0; batch_row_id < batch_row_count; ++batch_row_id) {
            if (!import_ctx->CheckInit()) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `bfloat16_v`

```
                    float v = val.get<float>(v);
                    BFloat16T bfloat16_v(v);
                    column_vector.AppendByPtr(reinterpre...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `bfloat16_value`

```
            auto value = std::static_pointer_cast<arrow::FloatArray>(array)->Value(value_idx);
            const BFloat16T bfloat16_value(value);
    ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `bit`

```
                            if (embedding_dim == 0 or embedding_dim % 8 != 0) {
                                Status status = Status::InvalidJsonFor...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `bit_vector`

```
                            }
                            std::vector<u8> bit_vector(embedding_dim / 8);
                            for (size_t k = 0...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `block_capacity`

```
public:
    NewImportCtx(NewTxn *txn, std::shared_ptr<TableInfo> table_info, size_t block_capacity = DEFAULT_BLOCK_CAPACITY)
        : txn_(txn), bloc...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `block_capacity_`

```
    NewImportCtx(NewTxn *txn, std::shared_ptr<TableInfo> table_info, size_t block_capacity = DEFAULT_BLOCK_CAPACITY)
        : txn_(txn), block_capaci...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `block_idx`

```
        cur_block_row_count_ = 0;
        block_idx_++;
    }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `block_idx_`

```
        cur_block_row_count_ = 0;
        block_idx_++;
    }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `block_row_cnts_`

```
    std::shared_ptr<DataBlock> &GetDataBlock() { return data_block_; }
    std::vector<size_t> GetBlockRowCnts() { return block_row_cnts_; }

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `bool`

```

    bool CheckInit() const { return cur_block_ != nullptr; }

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `bool_array`

```
            auto embedding = std::make_unique<char[]>(byte_size);
            auto bool_array = std::static_pointer_cast<arrow::BooleanArray>(list_arr...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `bool_value_`

```
            auto res = std::make_shared<ConstantExpr>(LiteralType::kBoolean);
            res->bool_value_ = doc.get<bool>();
            return res;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `boolean`

```
    switch (doc.type()) {
        case simdjson::json_type::boolean: {
            auto res = std::make_shared<ConstantExpr>(LiteralType::kBoolean);
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `break`

```
            NewImportCSV(query_context, import_op_state);
            break;
        }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `brief`

```
/**
 * @brief copy statement execute function
 * @param query_context
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `buf_obj`

```
        for (auto &object_path : object_paths) {
            auto buf_obj = buffer_mgr->GetBufferObject(object_path);
            buffer_mgr->RemoveFr...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `buffer`

```
import :defer_op;
import :buffer_handle;
import :data_file_worker;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `buffer_handle`

```
import :defer_op;
import :buffer_handle;
import :data_file_worker;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `buffer_manager`

```

        BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
        for (auto &object_path : object_paths) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `buffer_mgr`

```

        BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
        for (auto &object_path : object_paths) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `buffsize`

```
    opts->ctx = parser_context.get();
    opts->buffsize = (1 << 20); // default buffer size 256k, we use 1M

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `build`

```
import :value;
import :build_fast_rough_filter_task;
import :stream_reader;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `build_fast_rough_filter_task`

```
import :value;
import :build_fast_rough_filter_task;
import :stream_reader;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `build_result`

```

    auto build_result = reader_builder.Build();
    if (!build_result.ok()) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `bvecs`

```
            file_type_ = CopyFileType::kFVECS;
        } else if (extension == ".bvecs") {
            file_type_ = CopyFileType::kBVECS;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `byte_size`

```
            }
            const size_t byte_size = dim / 8;
            auto embedding = std::make_unique<char[]>(byte_size);
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `CSR`

```
        } else if (extension == ".csr") {
            file_type_ = CopyFileType::kCSR;
        }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `CSV`

```
        } else if (extension == ".csv") {
            file_type_ = CopyFileType::kCSV;
        } else if (extension == ".parquet") {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Can`

```
    if (file_size == -1) {
        UnrecoverableError("Can't get file size");
    }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `CellCount`

```
    ZsvParser &parser = parser_context->parser_;
    size_t csv_column_count = parser.CellCount();

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `CheckFull`

```

    bool CheckFull() const { return cur_block_row_count_ >= cur_block_->capacity(); }

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `CheckInit`

```

    bool CheckInit() const { return cur_block_ != nullptr; }

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `CheckParquetColumns`

```

Status CheckParquetColumns(TableInfo *table_info, arrow::ParquetFileReader *arrow_reader) {
    std::shared_ptr<arrow::Schema> schema;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Column`

```

    ColumnVector &GetColumnVector(size_t column_idx) {
        assert(column_idx < column_defs_.size());
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ColumnCount`

```
    size_t GetCurBlockRowCount() const { return cur_block_row_count_; }
    size_t GetColumnCount() const { return column_defs_.size(); }
    size_t G...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ColumnCountMismatch`

```
    if (column_count > table_column_count) {
        Status status = Status::ColumnCountMismatch(
            fmt::format("CSV file column count isn't...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ColumnDef`

```
    std::string GetTableName() const { return table_name_; }
    std::shared_ptr<ColumnDef> GetColumnDef(size_t column_idx) {
        assert(column_id...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ColumnVector`

```

    ColumnVector &GetColumnVector(size_t column_idx) {
        assert(column_idx < column_defs_.size());
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Configure`

```

    // Configure general Parquet reader settings
    auto reader_properties = arrow::ParquetReaderProperties(pool);
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ConstantExpr`

```
        if (column_def->has_default_value()) {
            auto const_expr = dynamic_cast<ConstantExpr *>(column_def->default_expr_.get());
          ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ConvertCSRIndice`

```
template <typename IdxT>
std::unique_ptr<char[]> ConvertCSRIndice(const i32 *tmp_indice_ptr, size_t nnz) {
    auto res = std::make_unique<char[]>(siz...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `CopyFileType`

```

    if (file_type_ == CopyFileType::kInvalid) {
        std::string extension = std::filesystem::path(file_path_).filename().extension().string();
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `c_str`

```
void PhysicalImport::NewImportCSV(QueryContext *query_context, ImportOperatorState *import_op_state) {
    FILE *fp = fopen(file_path_.c_str(), "rb");...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `capacity`

```
public:
    NewImportCtx(NewTxn *txn, std::shared_ptr<TableInfo> table_info, size_t block_capacity = DEFAULT_BLOCK_CAPACITY)
        : txn_(txn), bloc...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `case`

```
    switch (file_type_) {
        case CopyFileType::kCSV: {
            NewImportCSV(query_context, import_op_state);
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>
#include <cerrno>
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `cell`

```

        parser.Abort(); // return zsv_status_cancelled
        return;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `cerrno`

```
#include <cassert>
#include <cerrno>
#include <cstring>
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `char`

```
        ColumnVector &column_vector = import_ctx->GetColumnVector(0);
        column_vector.AppendByPtr(reinterpret_cast<char *>(buffer.get()));

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `check`

```
    }
    // nocheck sort or not sort
    auto sparse_info = std::static_pointer_cast<SparseInfo>(column_type->type_info());
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `class`

```

class NewImportCtx {
public:
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `column`

```
import :status;
import :column_vector;
import :default_values;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `column_count`

```
void PhysicalImport::NewImportTypeVecs(QueryContext *query_context, ImportOperatorState *import_op_state, EmbeddingDataType embedding_data_type) {
   ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `column_count_`

```
void PhysicalImport::NewImportTypeVecs(QueryContext *query_context, ImportOperatorState *import_op_state, EmbeddingDataType embedding_data_type) {
   ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `column_data_logical_type`

```
void PhysicalImport::ParquetValueHandler(const std::shared_ptr<arrow::Array> &array, ColumnVector &column_vector, u64 value_idx) {
    switch (const a...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `column_def`

```
import array_info;
import column_def;
import constant_expr;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `column_defs`

```
        : txn_(txn), block_capacity_(block_capacity), db_name_(*table_info->db_name_), table_name_(*table_info->table_name_),
          column_defs_(t...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `column_defs_`

```
        : txn_(txn), block_capacity_(block_capacity), db_name_(*table_info->db_name_), table_name_(*table_info->table_name_),
          column_defs_(t...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `column_idx`

```

    ColumnVector &GetColumnVector(size_t column_idx) {
        assert(column_idx < column_defs_.size());
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `column_type`

```
          column_defs_(table_info->column_defs_) {
        column_types_.reserve(column_defs_.size());
        for (const auto &column_def : column_de...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `column_type_`

```
    }
    auto &column_type = table_info_->GetColumnDefByIdx(0)->column_type_;
    if (column_type->type() != LogicalType::kEmbedding) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `column_types_`

```
          column_defs_(table_info->column_defs_) {
        column_types_.reserve(column_defs_.size());
        for (const auto &column_def : column_de...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `column_vector`

```
import :status;
import :column_vector;
import :default_values;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `column_vector_ptr`

```
    simdjson::document doc = parser.iterate(json_str);
    for (size_t i = 0; auto &column_vector_ptr : column_vectors) {
        ColumnVector &column...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `column_vectors`

```
        assert(column_idx < column_defs_.size());
        return *cur_block_->column_vectors[column_idx];
    }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `compactible`

```
        if (tmp_indice_ptr[i] < 0 || tmp_indice_ptr[i] > std::numeric_limits<IdxT>::max()) {
            UnrecoverableError(fmt::format("In compactibl...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `const`

```
import column_def;
import constant_expr;

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `const_expr`

```
        if (column_def->has_default_value()) {
            auto const_expr = dynamic_cast<ConstantExpr *>(column_def->default_expr_.get());
          ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `constant_expr`

```
import column_def;
import constant_expr;

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `constexpr`

```
    std::vector<IndexType> index_vec;
    if constexpr (std::is_same_v<DataType, bool>) {
        for (i64 j = start_offset; j < end_offset; ++j) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `context_raw_ptr`

```

void PhysicalImport::NewCSVHeaderHandler(void *context_raw_ptr) {
    auto *parser_context = static_cast<NewZxvParserCtx *>(context_raw_ptr);
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `continue`

```
                column_vector.AppendByStringView(str_view);
                continue;
            }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `count`

```
        cur_block_ = nullptr;
        cur_block_row_count_ = 0;
        block_idx_++;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `count_elements`

```
        case simdjson::json_type::array: {
            const u32 array_size = doc.count_elements();
            if (array_size == 0) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `count_fields`

```
        case simdjson::json_type::object: {
            const u32 array_size = doc.count_fields();
            if (array_size != 1) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `csr`

```
            file_type_ = CopyFileType::kBVECS;
        } else if (extension == ".csr") {
            file_type_ = CopyFileType::kCSR;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `cstring`

```
#include <cerrno>
#include <cstring>

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `csv`

```
            file_type_ = CopyFileType::kJSON;
        } else if (extension == ".csv") {
            file_type_ = CopyFileType::kCSV;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `csv_col_name`

```
    for (size_t idx = 0; idx < csv_column_count; ++idx) {
        auto *csv_col_name = reinterpret_cast<const char *>(parser.GetCellStr(idx));
       ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `csv_column_count`

```
    ZsvParser &parser = parser_context->parser_;
    size_t csv_column_count = parser.CellCount();

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `csv_parser_status`

```

    ZsvStatus csv_parser_status;
    while ((csv_parser_status = parser_context->parser_.ParseMore()) == zsv_status_ok) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ctx`

```

    auto import_ctx = std::make_unique<NewImportCtx>(query_context->GetNewTxn(), table_info_);

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `cur_block_`

```

    bool CheckInit() const { return cur_block_ != nullptr; }

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `cur_block_row_count_`

```
        cur_block_ = nullptr;
        cur_block_row_count_ = 0;
        block_idx_++;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `curly_brackets_array_`

```
                    }
                    res->curly_brackets_array_.push_back(std::move(elem_expr));
                }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
public:
    NewImportCtx(NewTxn *txn, std::shared_ptr<TableInfo> table_info, size_t block_capacity = DEFAULT_BLOCK_CAPACITY)
        : txn_(txn), bloc...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `DataArray`

```

template <typename IndexType, typename IndexArray, typename DataType, typename DataArray>
void ParquetSparseValueHandler(const SparseInfo *sparse_inf...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `DataBlock`

```
    void Init() {
        data_block_ = std::make_shared<DataBlock>();
        data_block_->Init(column_types_, block_capacity_);
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `DataSize`

```
        prev_off = off;
        size_t data_len = sparse_info->DataSize(nnz);
        auto tmp_indice_ptr = std::make_unique<char[]>(sizeof(i32) * nnz...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `DataType`

```
    std::vector<std::shared_ptr<ColumnDef>> column_defs_;
    std::vector<std::shared_ptr<DataType>> column_types_;

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Date32Array`

```
        case LogicalType::kDate: {
            auto value = std::static_pointer_cast<arrow::Date32Array>(array)->Value(value_idx);
            const D...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `DateT`

```
                case LogicalType::kTime:
                case LogicalType::kDateTime:
                case LogicalType::kTimestamp:
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `DateTimeT`

```
            auto value = std::static_pointer_cast<arrow::TimestampArray>(array)->Value(value_idx);
            const DateTimeT datetime_value(value);
...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `DefaultMemoryPool`

```
void PhysicalImport::NewImportPARQUET(QueryContext *query_context, ImportOperatorState *import_op_state) {
    arrow::MemoryPool *pool = arrow::Defaul...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `DeferFn`

```
    }
    DeferFn defer_op([&]() {
        if (fp) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Dimension`

```
    }
    if ((int)embedding_info->Dimension() != dimension) {
        Status status = Status::ImportFileFormatError(
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `DoubleArray`

```
                        case simdjson::number_type::floating_point_number: {
                            auto res = std::make_shared<ConstantExpr>(Lit...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Duplicate`

```
                if (!insert_ok) {
                    const auto error_info = fmt::format("Duplicate key {} in sparse array!", field_key);
           ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `data`

```
import :table_def;
import :data_table;
import :physical_operator_type;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `data_array`

```
                               std::shared_ptr<IndexArray> index_array,
                               std::shared_ptr<DataArray> data_array,
        ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `data_block`

```
import :expression_state;
import :data_block;
import :logger;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `data_block_`

```
    void Init() {
        data_block_ = std::make_shared<DataBlock>();
        data_block_->Init(column_types_, block_capacity_);
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `data_bytes`

```
            std::vector<std::pair<char *, size_t>> embedding_data;
            for (const auto &[data_ptr, data_bytes] : embedding_vec) {
            ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `data_file_handle`

```
    idx_file_handle->Seek(3 * sizeof(i64) + (nrow + 1) * sizeof(i64));
    auto [data_file_handle, data_status] = VirtualStore::Open(file_path_, FileA...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `data_file_worker`

```
import :buffer_handle;
import :data_file_worker;
import :infinity_exception;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `data_len`

```
        prev_off = off;
        size_t data_len = sparse_info->DataSize(nnz);
        auto tmp_indice_ptr = std::make_unique<char[]>(sizeof(i32) * nnz...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `data_logical_type`

```
void PhysicalImport::ParquetValueHandler(const std::shared_ptr<arrow::Array> &array, ColumnVector &column_vector, u64 value_idx) {
    switch (const a...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `data_ptr`

```
        auto tmp_indice_ptr = std::make_unique<char[]>(sizeof(i32) * nnz);
        auto data_ptr = std::make_unique<char[]>(data_len);
        idx_fil...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `data_status`

```
    idx_file_handle->Seek(3 * sizeof(i64) + (nrow + 1) * sizeof(i64));
    auto [data_file_handle, data_status] = VirtualStore::Open(file_path_, FileA...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `data_table`

```
import :table_def;
import :data_table;
import :physical_operator_type;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `data_type`

```

import data_type;
import internal_types;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `data_vec`

```
    } else {
        std::vector<DataType> data_vec;
        for (i64 j = start_offset; j < end_offset; ++j) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `date_value`

```
            auto value = std::static_pointer_cast<arrow::Date32Array>(array)->Value(value_idx);
            const DateT date_value(value);
           ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `datetime_value`

```
            auto value = std::static_pointer_cast<arrow::TimestampArray>(array)->Value(value_idx);
            const DateTimeT datetime_value(value);
...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `db_name_`

```
    NewImportCtx(NewTxn *txn, std::shared_ptr<TableInfo> table_info, size_t block_capacity = DEFAULT_BLOCK_CAPACITY)
        : txn_(txn), block_capaci...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `default`

```
import :column_vector;
import :default_values;
import :wal_entry;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `default_expr_`

```
        if (column_def->has_default_value()) {
            auto const_expr = dynamic_cast<ConstantExpr *>(column_def->default_expr_.get());
          ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `default_values`

```
import :column_vector;
import :default_values;
import :wal_entry;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `defer_op`

```
import :logger;
import :defer_op;
import :buffer_handle;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `definition`

```
        Status status = Status::ImportFileFormatError(
            fmt::format("Dimension in file ({}) doesn't match with table definition ({}).", dim...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `delimiter`

```
    }
    opts->delimiter = delimiter_;
    opts->stream = fp;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `delimiter_`

```
    }
    opts->delimiter = delimiter_;
    opts->stream = fp;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `dim`

```

    i32 dimension = 0;
    auto [nbytes, status_read] = file_handle->Read(&dimension, sizeof(dimension));
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `dimension`

```

    i32 dimension = 0;
    auto [nbytes, status_read] = file_handle->Read(&dimension, sizeof(dimension));
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `doc`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json_arr);
    if (doc.type() != simdjson::json_type::array) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `document`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json_arr);
    if (doc.type() != simdjson::json_type::array) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `doesn`

```
        Status status = Status::ImportFileFormatError(
            fmt::format("Dimension in file ({}) doesn't match with table definition ({}).", dim...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `double`

```
                    auto res = std::make_shared<ConstantExpr>(LiteralType::kDouble);
                    res->double_value_ = (double)num;
           ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `double_array`

```
                            auto res = std::make_shared<ConstantExpr>(LiteralType::kDoubleArray);
                            res->double_array_.resiz...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `double_array_`

```
                            auto res = std::make_shared<ConstantExpr>(LiteralType::kDoubleArray);
                            res->double_array_.resiz...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `double_sparse_array_`

```
                        case simdjson::number_type::floating_point_number: {
                            res->double_sparse_array_.first.push_back(fie...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `double_value_`

```
                    auto res = std::make_shared<ConstantExpr>(LiteralType::kDouble);
                    res->double_value_ = (double)num;
           ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `double_value_array`

```
        case EmbeddingDataType::kElemDouble: {
            auto double_value_array = std::static_pointer_cast<arrow::DoubleArray>(data_array->values()...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `dynamic_cast`

```
        if (column_def->has_default_value()) {
            auto const_expr = dynamic_cast<ConstantExpr *>(column_def->default_expr_.get());
          ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `dynamic_pointer_cast`

```
    std::vector<std::pair<std::unique_ptr<char[]>, size_t>> embedding_vec;
    if (auto fixed_tensor_ele_array = std::dynamic_pointer_cast<arrow::Fixe...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## E

### `ElemType`

```
            auto array_info = std::static_pointer_cast<ArrayInfo>(data_type.type_info());
            const auto &elem_type = array_info->ElemType();
...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Embedding`

```
void PhysicalImport::NewImportFVECS(QueryContext *query_context, ImportOperatorState *import_op_state) {
    NewImportTypeVecs(query_context, import_o...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `EmbeddingDataType`

```
void PhysicalImport::NewImportFVECS(QueryContext *query_context, ImportOperatorState *import_op_state) {
    NewImportTypeVecs(query_context, import_o...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `EmbeddingDataType2String`

```
        default: {
            UnrecoverableError(fmt::format("Unsupported index type {}.", EmbeddingT::EmbeddingDataType2String(sparse_info->IndexTyp...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `EmbeddingInfo`

```
    }
    auto embedding_info = static_cast<EmbeddingInfo *>(column_type->type_info().get());
    if (embedding_info->Type() != embedding_data_type) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `EmbeddingT`

```
    }
    size_t embedding_width = EmbeddingType::embedding_type_width[static_cast<int>(embedding_data_type)];
    size_t row_size = dimension * embed...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `EmbeddingType`

```
    }
    size_t embedding_width = EmbeddingType::embedding_type_width[static_cast<int>(embedding_data_type)];
    size_t row_size = dimension * embed...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Empty`

```
    if (read_n == 0) {
        auto result_msg = std::make_unique<std::string>(fmt::format("Empty JSON file, IMPORT 0 Rows"));
        import_op_state...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Execute`

```
 */
bool PhysicalImport::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instanc...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Expacted`

```
            if (array_size != 1) {
                const auto error_info = fmt::format("Unrecognized json object size: Expacted 1, but got {}", array_...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `elem`

```
    if (embedding_info->Type() != embedding_data_type) {
        Status status = Status::ImportFileFormatError(" file must have only one embedding col...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `elem_expr`

```
                for (auto elem : value) {
                    auto elem_expr = BuildConstantExprFromJson(elem.raw_json());
                    if (!el...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `elem_type`

```
            auto array_info = std::static_pointer_cast<ArrayInfo>(data_type.type_info());
            const auto &elem_type = array_info->ElemType();
...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `element`

```
    if (embedding_info->Type() != embedding_data_type) {
        Status status = Status::ImportFileFormatError(" file must have only one embedding col...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `else`

```
            file_type_ = CopyFileType::kJSONL;
        } else if (extension == ".json") {
            file_type_ = CopyFileType::kJSON;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `embedding`

```
import knn_expr;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `embedding_data`

```

void PhysicalImport::NewImportTypeVecs(QueryContext *query_context, ImportOperatorState *import_op_state, EmbeddingDataType embedding_data_type) {
  ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `embedding_data_type`

```

void PhysicalImport::NewImportTypeVecs(QueryContext *query_context, ImportOperatorState *import_op_state, EmbeddingDataType embedding_data_type) {
  ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `embedding_dim`

```
                            const std::vector<i8> i8_embedding = doc[column_def->name_].get<std::vector<i8>>();
                            const size...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `embedding_info`

```
import knn_expr;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `embedding_type_width`

```
    }
    size_t embedding_width = EmbeddingType::embedding_type_width[static_cast<int>(embedding_data_type)];
    size_t row_size = dimension * embed...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `embedding_vec`

```

    std::vector<std::pair<std::unique_ptr<char[]>, size_t>> embedding_vec;
    if (auto fixed_tensor_ele_array = std::dynamic_pointer_cast<arrow::Fix...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `embedding_width`

```
    }
    size_t embedding_width = EmbeddingType::embedding_type_width[static_cast<int>(embedding_data_type)];
    size_t row_size = dimension * embed...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `emplace_back`

```
            for (const auto &[data_ptr, data_bytes] : embedding_vec) {
                embedding_data.emplace_back(data_ptr.get(), data_bytes);
      ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `empty`

```
    if (nbytes == 0) {
        // file is empty
        auto result_msg = std::make_unique<std::string>("IMPORT 0 Rows");
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `enable_buffered_stream`

```
    auto reader_properties = arrow::ParquetReaderProperties(pool);
    reader_properties.enable_buffered_stream();

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `end_offset`

```
                               i64 start_offset,
                               i64 end_offset) {
    std::vector<IndexType> index_vec;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `end_offset1`

```
                i64 start_offset1 = index_array->value_offset(value_idx);
                i64 end_offset1 = index_array->value_offset(value_idx + 1);
...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `err_msg`

```
    ZsvParser parser_;
    std::shared_ptr<std::string> err_msg_;
};
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `err_msg_`

```
    ZsvParser parser_;
    std::shared_ptr<std::string> err_msg_;
};
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `errno`

```
#include <cassert>
#include <cerrno>
#include <cstring>
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `error_info`

```
                default: {
                    const auto error_info = fmt::format("Unrecognized object number type");
                    Recoverable...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `error_msg`

```
    if (end_offset - start_offset != (i64)dim) {
        std::string error_msg = fmt::format("Attempt to import {} dimension embedding into {} dimensi...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `execute`

```
/**
 * @brief copy statement execute function
 * @param query_context
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `expression_state`

```
import :operator_state;
import :expression_state;
import :data_block;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `extension`

```
    if (file_type_ == CopyFileType::kInvalid) {
        std::string extension = std::filesystem::path(file_path_).filename().extension().string();
   ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## F

### `FILE`

```
void PhysicalImport::NewImportCSV(QueryContext *query_context, ImportOperatorState *import_op_state) {
    FILE *fp = fopen(file_path_.c_str(), "rb");...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `FVECS`

```
        } else if (extension == ".fvecs") {
            file_type_ = CopyFileType::kFVECS;
        } else if (extension == ".bvecs") {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Failed`

```
                    if (!elem_expr) {
                        RecoverableError(Status::ImportFileFormatError("Failed to build expr for element of arra...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `FieldVector`

```
    }
    const arrow::FieldVector &fields = schema->fields();
    const std::vector<std::shared_ptr<ColumnDef>> &column_defs = table_info->column_def...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `FileAccessMode`

```

    auto [file_handle, status_open] = VirtualStore::Open(file_path_, FileAccessMode::kRead);
    if (!status_open.ok()) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `FileSize`

```
    }
    i64 file_size = file_handle->FileSize();
    if (file_size == -1) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Finalize`

```

    void FinalizeBlock() {
        cur_block_->Finalize();
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `FinalizeAndWriteDataBlock`

```

    void FinalizeAndWriteDataBlock() {
        size_t row_cnt = cur_block_row_count_;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `FinalizeBlock`

```

    void FinalizeBlock() {
        cur_block_->Finalize();
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Finish`

```
    }
    parser_context->parser_.Finish();

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `FixedSizeListArray`

```
    std::vector<std::pair<std::unique_ptr<char[]>, size_t>> embedding_vec;
    if (auto fixed_tensor_ele_array = std::dynamic_pointer_cast<arrow::Fixe...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Float16T`

```
                    float v = val.get<float>();
                    Float16T float16_v(v);
                    column_vector.AppendByPtr(reinterpret_c...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `FloatArray`

```
        case EmbeddingDataType::kElemFloat16: {
            auto float16_value_array = std::static_pointer_cast<arrow::HalfFloatArray>(data_array->val...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `FloatT`

```
    i64 file_size = file_handle->FileSize();
    if ((size_t)file_size != 3 * sizeof(i64) + (nrow + 1) * sizeof(i64) + nnz * sizeof(i32) + nnz * sizeo...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Free`

```
            buffer_mgr->RemoveFromGCQueue(buf_obj);
            buf_obj->Free();
        }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `f32`

```

    auto buffer = std::make_unique<f32[]>(dimension);
    while (import_ctx->GetRowCount() < vector_n) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `f_embedding`

```
                        case EmbeddingDataType::kElemFloat16: {
                            const std::vector<float> f_embedding = doc[column_def->nam...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `fclose`

```
        if (fp) {
            fclose(fp);
        }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `field`

```
            std::vector<simdjson::value> values(array_size);
            for (size_t index = 0; auto field : doc.get_array()) {
                values...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `field_key`

```
            for (auto field : doc.get_object()) {
                i64 field_key = std::stoll(std::string((std::string_view)field.unescaped_key()));
  ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `field_value`

```
                i64 field_key = std::stoll(std::string((std::string_view)field.unescaped_key()));
                auto field_value = field.value();
  ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `fields`

```
        case simdjson::json_type::object: {
            const u32 array_size = doc.count_fields();
            if (array_size != 1) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `file_handle`

```
import :virtual_store;
import :local_file_handle;
import :wal_manager;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `file_path_`

```
    if (file_type_ == CopyFileType::kInvalid) {
        std::string extension = std::filesystem::path(file_path_).filename().extension().string();
   ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `file_size`

```
    }
    i64 file_size = file_handle->FileSize();
    if (file_size == -1) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `file_type_`

```

    if (file_type_ == CopyFileType::kInvalid) {
        std::string extension = std::filesystem::path(file_path_).filename().extension().string();
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `filename`

```
    if (file_type_ == CopyFileType::kInvalid) {
        std::string extension = std::filesystem::path(file_path_).filename().extension().string();
   ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `filesystem`

```
    if (file_type_ == CopyFileType::kInvalid) {
        std::string extension = std::filesystem::path(file_path_).filename().extension().string();
   ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `first`

```
                        case simdjson::number_type::signed_integer: {
                            res->long_sparse_array_.first.push_back(field_key);
...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `fixed_list_array`

```
            auto embedding_info = static_cast<EmbeddingInfo *>(column_vector.data_type()->type_info().get());
            if (auto fixed_list_array = ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `fixed_tensor_ele_array`

```
    std::vector<std::pair<std::unique_ptr<char[]>, size_t>> embedding_vec;
    if (auto fixed_tensor_ele_array = std::dynamic_pointer_cast<arrow::Fixe...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `float`

```
    if (embedding_info->Type() != embedding_data_type) {
        Status status = Status::ImportFileFormatError(" file must have only one embedding col...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `float16_array`

```
            auto embedding = std::make_unique<char[]>(dim * sizeof(Float16T));
            auto float16_array = std::static_pointer_cast<arrow::HalfFl...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `float16_v`

```
                    float v = val.get<float>();
                    Float16T float16_v(v);
                    column_vector.AppendByPtr(reinterpret_c...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `float16_value`

```
        case EmbeddingDataType::kElemFloat16: {
            auto float16_value_array = std::static_pointer_cast<arrow::HalfFloatArray>(data_array->val...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `float16_value_array`

```
        case EmbeddingDataType::kElemFloat16: {
            auto float16_value_array = std::static_pointer_cast<arrow::HalfFloatArray>(data_array->val...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `float_array`

```
            auto embedding = std::make_unique<char[]>(dim * sizeof(BFloat16T));
            auto float_array = std::static_pointer_cast<arrow::FloatAr...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `float_value_array`

```
        case EmbeddingDataType::kElemBFloat16: {
            auto float_value_array = std::static_pointer_cast<arrow::FloatArray>(data_array->values()...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `floating_point_number`

```
                }
                case simdjson::number_type::floating_point_number: {
                    auto res = std::make_shared<ConstantExpr>(L...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `fmt`

```
    if (nbytes != sizeof(dimension)) {
        Status status = Status::ImportFileFormatError(fmt::format("Read dimension which length isn't {}.", nbyt...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `fopen`

```
void PhysicalImport::NewImportCSV(QueryContext *query_context, ImportOperatorState *import_op_state) {
    FILE *fp = fopen(file_path_.c_str(), "rb");...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `format`

```
    if (nbytes != sizeof(dimension)) {
        Status status = Status::ImportFileFormatError(fmt::format("Read dimension which length isn't {}.", nbyt...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `found`

```
        } else {
            Status status = Status::ImportFileFormatError(fmt::format("Column {} not found in JSON.", column_def->name_));
          ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `function`

```
/**
 * @brief copy statement execute function
 * @param query_context
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `fvecs`

```
            file_type_ = CopyFileType::kPARQUET;
        } else if (extension == ".fvecs") {
            file_type_ = CopyFileType::kFVECS;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## G

### `GetBlockIdx`

```
    size_t GetColumnCount() const { return column_defs_.size(); }
    size_t GetBlockIdx() const { return block_idx_; }

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `GetBlockRowCnts`

```
    std::shared_ptr<DataBlock> &GetDataBlock() { return data_block_; }
    std::vector<size_t> GetBlockRowCnts() { return block_row_cnts_; }

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `GetBufferObject`

```
        for (auto &object_path : object_paths) {
            auto buf_obj = buffer_mgr->GetBufferObject(object_path);
            buffer_mgr->RemoveFr...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `GetCell`

```
    for (size_t idx = 0; idx < csv_column_count; ++idx) {
        auto *csv_col_name = reinterpret_cast<const char *>(parser.GetCellStr(idx));
       ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `GetCellStr`

```
    for (size_t idx = 0; idx < csv_column_count; ++idx) {
        auto *csv_col_name = reinterpret_cast<const char *>(parser.GetCellStr(idx));
       ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `GetColumnCount`

```
    size_t GetCurBlockRowCount() const { return cur_block_row_count_; }
    size_t GetColumnCount() const { return column_defs_.size(); }
    size_t G...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `GetColumnDef`

```
    std::string GetTableName() const { return table_name_; }
    std::shared_ptr<ColumnDef> GetColumnDef(size_t column_idx) {
        assert(column_id...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `GetColumnDefByIdx`

```
    }
    auto &column_type = table_info_->GetColumnDefByIdx(0)->column_type_;
    if (column_type->type() != LogicalType::kEmbedding) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `GetColumnVector`

```

    ColumnVector &GetColumnVector(size_t column_idx) {
        assert(column_idx < column_defs_.size());
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `GetColumnVectors`

```

    std::vector<std::shared_ptr<ColumnVector>> &GetColumnVectors() { return cur_block_->column_vectors; }

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `GetCurBlockRowCount`

```
    size_t GetRowCount() const { return row_count_; }
    size_t GetCurBlockRowCount() const { return cur_block_row_count_; }
    size_t GetColumnCoun...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `GetDBName`

```

    std::string GetDBName() const { return db_name_; }
    std::string GetTableName() const { return table_name_; }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `GetDataBlock`

```

    std::shared_ptr<DataBlock> &GetDataBlock() { return data_block_; }
    std::vector<size_t> GetBlockRowCnts() { return block_row_cnts_; }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `GetFieldByName`

```

            auto index_raw_array = struct_array->GetFieldByName("index");
            auto index_array = std::static_pointer_cast<arrow::ListArray>(i...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `GetNewTxn`

```

    NewTxn *txn = query_context->GetNewTxn();

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `GetRecordBatchReader`

```
    std::shared_ptr<arrow::RecordBatchReader> rb_reader;
    if (auto status = arrow_reader->GetRecordBatchReader(&rb_reader); !status.ok()) {
       ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `GetRowCount`

```

    size_t GetRowCount() const { return row_count_; }
    size_t GetCurBlockRowCount() const { return cur_block_row_count_; }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `GetSchema`

```
    std::shared_ptr<arrow::Schema> schema;
    arrow::Status status = arrow_reader->GetSchema(&schema);
    if (!status.ok()) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `GetSparseValueFromParquet`

```
template <typename IndexType, typename IndexArray, typename DataType, typename DataArray>
Value GetSparseValueFromParquet(const std::shared_ptr<Sparse...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `GetStorageMode`

```
bool PhysicalImport::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `GetString`

```
        case LogicalType::kVarchar: {
            std::string value_str = std::static_pointer_cast<arrow::StringArray>(array)->GetString(value_idx);
 ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `GetTableName`

```
    std::string GetDBName() const { return db_name_; }
    std::string GetTableName() const { return table_name_; }
    std::shared_ptr<ColumnDef> Get...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `GetValueFromParquetRecursively`

```

Value GetValueFromParquetRecursively(const DataType &data_type, const std::shared_ptr<arrow::Array> &array, u64 value_idx);

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `general`

```

    // Configure general Parquet reader settings
    auto reader_properties = arrow::ParquetReaderProperties(pool);
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `get`

```

        cur_block_ = data_block_.get();
    }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `get_array`

```
    auto import_ctx = std::make_unique<NewImportCtx>(query_context->GetNewTxn(), table_info_);
    for (auto element : doc.get_array()) {
        if (...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `get_number`

```
        case simdjson::json_type::number: {
            simdjson::number num = doc.get_number();
            switch (num.get_number_type()) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `get_number_type`

```
            simdjson::number num = doc.get_number();
            switch (num.get_number_type()) {
                case simdjson::number_type::unsigned...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `get_object`

```
            }
            for (auto obj : doc.get_object()) {
                std::string key = std::string((std::string_view)obj.unescaped_key());
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `got`

```
            if (array_size != 1) {
                const auto error_info = fmt::format("Unrecognized json object size: Expacted 1, but got {}", array_...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## H

### `HalfFloatArray`

```
        case EmbeddingDataType::kElemFloat16: {
            auto float16_value_array = std::static_pointer_cast<arrow::HalfFloatArray>(data_array->val...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `has`

```
    if (sparse_info->DataType() != EmbeddingDataType::kElemFloat) {
        Status status = Status::ImportFileFormatError("FVECS file must has only on...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `has_default_value`

```
        std::shared_ptr<ColumnDef> column_def = parser_context->GetColumnDef(column_idx);
        if (column_def->has_default_value()) {
            a...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `have`

```
    if (table_info_->column_count_ != 1) {
        Status status = Status::ImportFileFormatError("file must have only one column.");
        Recoverab...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `header`

```
    auto opts = std::make_unique<ZsvOpts>();
    if (header_) {
        opts->row_handler = NewCSVHeaderHandler;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `header_`

```
    auto opts = std::make_unique<ZsvOpts>();
    if (header_) {
        opts->row_handler = NewCSVHeaderHandler;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## I

### `IMPORT`

```
        // file is empty
        auto result_msg = std::make_unique<std::string>("IMPORT 0 Rows");
        import_op_state->result_msg_ = std::move(re...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `IOError`

```
    if (const auto status = reader_builder.OpenFile(file_path_, /*memory_map=*/true, reader_properties); !status.ok()) {
        RecoverableError(Stat...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `IdxT`

```

template <typename IdxT>
std::unique_ptr<char[]> ConvertCSRIndice(const i32 *tmp_indice_ptr, size_t nnz) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Import`

```

class NewImportCtx {
public:
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ImportFileFormatError`

```
    if (table_info_->column_count_ != 1) {
        Status status = Status::ImportFileFormatError("file must have only one column.");
        Recoverab...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ImportOperatorState`

```

    ImportOperatorState *import_op_state = static_cast<ImportOperatorState *>(operator_state);

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `IndexArray`

```

template <typename IndexType, typename IndexArray, typename DataType, typename DataArray>
void ParquetSparseValueHandler(const SparseInfo *sparse_inf...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `IndexType`

```
std::unique_ptr<char[]> ConvertCSRIndice(std::unique_ptr<char[]> tmp_indice_ptr, SparseInfo *sparse_info, size_t nnz) {
    switch (sparse_info->Index...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `InfinityContext`

```

        BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
        for (auto &object_path : object_paths) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Init`

```

    bool CheckInit() const { return cur_block_ != nullptr; }

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Int16Array`

```
        case EmbeddingDataType::kElemInt16: {
            auto int16_value_array = std::static_pointer_cast<arrow::Int16Array>(data_array->values());
...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Int32Array`

```
        case EmbeddingDataType::kElemInt32: {
            auto int32_value_array = std::static_pointer_cast<arrow::Int32Array>(data_array->values());
...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Int64Array`

```
        case EmbeddingDataType::kElemInt64: {
            auto int64_value_array = std::static_pointer_cast<arrow::Int64Array>(data_array->values());
...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Int8Array`

```
        case EmbeddingDataType::kElemUInt8: {
            auto uint8_value_array = std::static_pointer_cast<arrow::UInt8Array>(data_array->values());
...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Invalid`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `InvalidJsonFormat`

```
                            if (embedding_dim != dim) {
                                Status status = Status::InvalidJsonFormat(
                   ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `InvalidNodeRole`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `i16`

```
                case LogicalType::kSmallInt: {
                    i16 v = val.get<i16>();
                    column_vector.AppendByPtr(reinterpret_c...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `i32`

```

    i32 dimension = 0;
    auto [nbytes, status_read] = file_handle->Read(&dimension, sizeof(dimension));
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `i64`

```
    }
    i64 file_size = file_handle->FileSize();
    if (file_size == -1) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `i8_embedding`

```
                        case EmbeddingDataType::kElemBit: {
                            const std::vector<i8> i8_embedding = doc[column_def->name_].ge...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `idx`

```
        cur_block_row_count_ = 0;
        block_idx_++;
    }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `idx_file_handle`

```
    }
    auto [idx_file_handle, idx_status] = VirtualStore::Open(file_path_, FileAccessMode::kRead);
    if (!idx_status.ok()) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `idx_status`

```
    }
    auto [idx_file_handle, idx_status] = VirtualStore::Open(file_path_, FileAccessMode::kRead);
    if (!idx_status.ok()) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `implement`

```
        default: {
            UnrecoverableError("Unimplemented");
        }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `import`

```

module infinity_core:physical_import.impl;

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `import_ctx`

```

    auto import_ctx = std::make_unique<NewImportCtx>(query_context->GetNewTxn(), table_info_);

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `import_op_state`

```

    ImportOperatorState *import_op_state = static_cast<ImportOperatorState *>(operator_state);

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `include`

```

#include <cassert>
#include <cerrno>
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `index`

```
        default: {
            UnrecoverableError(fmt::format("Unsupported index type {}.", EmbeddingT::EmbeddingDataType2String(sparse_info->IndexTyp...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `index_array`

```
void ParquetSparseValueHandler(const SparseInfo *sparse_info,
                               std::shared_ptr<IndexArray> index_array,
                ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `index_raw_array`

```

            auto index_raw_array = struct_array->GetFieldByName("index");
            auto index_array = std::static_pointer_cast<arrow::ListArray>(i...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `index_vec`

```
                               i64 end_offset) {
    std::vector<IndexType> index_vec;
    if constexpr (std::is_same_v<DataType, bool>) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `indice_ptr`

```
template <typename IdxT>
std::unique_ptr<char[]> ConvertCSRIndice(const i32 *tmp_indice_ptr, size_t nnz) {
    auto res = std::make_unique<char[]>(siz...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_import.impl;

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `infinity_context`

```
import :wal_manager;
import :infinity_context;
import :new_txn;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_import.impl;

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `infinity_exception`

```
import :data_file_worker;
import :infinity_exception;
import :zsv;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `input_state`

```
 * @param query_context
 * @param input_state
 * @param output_state
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `insert`

```
                auto field_value = field.value();
                auto [_, insert_ok] = key_set.insert(field_key);
                if (!insert_ok) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `insert_ok`

```
                auto field_value = field.value();
                auto [_, insert_ok] = key_set.insert(field_key);
                if (!insert_ok) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `instance`

```

        BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
        for (auto &object_path : object_paths) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `int`

```
import data_type;
import internal_types;
import logical_type;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `int16_array`

```
            auto embedding = std::make_unique<char[]>(dim * sizeof(i16));
            auto int16_array = std::static_pointer_cast<arrow::Int16Array>(l...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `int16_index_array`

```
                case EmbeddingDataType::kElemInt16: {
                    auto int16_index_array = std::static_pointer_cast<arrow::Int16Array>(index_a...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `int16_value_array`

```
        case EmbeddingDataType::kElemInt16: {
            auto int16_value_array = std::static_pointer_cast<arrow::Int16Array>(data_array->values());
...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `int32_array`

```
            auto embedding = std::make_unique<char[]>(dim * sizeof(i32));
            auto int32_array = std::static_pointer_cast<arrow::Int32Array>(l...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `int32_index_array`

```
                case EmbeddingDataType::kElemInt32: {
                    auto int32_index_array = std::static_pointer_cast<arrow::Int32Array>(index_a...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `int32_value_array`

```
        case EmbeddingDataType::kElemInt32: {
            auto int32_value_array = std::static_pointer_cast<arrow::Int32Array>(data_array->values());
...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `int64_array`

```
            auto embedding = std::make_unique<char[]>(dim * sizeof(i64));
            auto int64_array = std::static_pointer_cast<arrow::Int64Array>(l...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `int64_index_array`

```
                case EmbeddingDataType::kElemInt64: {
                    auto int64_index_array = std::static_pointer_cast<arrow::Int64Array>(index_a...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `int64_value_array`

```
        case EmbeddingDataType::kElemInt64: {
            auto int64_value_array = std::static_pointer_cast<arrow::Int64Array>(data_array->values());
...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `int8_array`

```
            auto embedding = std::make_unique<char[]>(dim * sizeof(u8));
            auto uint8_array = std::static_pointer_cast<arrow::UInt8Array>(li...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `int8_index_array`

```
                case EmbeddingDataType::kElemInt8: {
                    auto int8_index_array = std::static_pointer_cast<arrow::Int8Array>(index_arra...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `int8_value_array`

```
        case EmbeddingDataType::kElemUInt8: {
            auto uint8_value_array = std::static_pointer_cast<arrow::UInt8Array>(data_array->values());
...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `integer_value_`

```
                    auto res = std::make_shared<ConstantExpr>(LiteralType::kInteger);
                    res->integer_value_ = (i64)num;
            ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `internal_types`

```
import data_type;
import internal_types;
import logical_type;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `into`

```
                                Status status = Status::InvalidJsonFormat(
                                    fmt::format("Attempt to import {} dimen...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `is_same_v`

```
    std::vector<IndexType> index_vec;
    if constexpr (std::is_same_v<DataType, bool>) {
        for (i64 j = start_offset; j < end_offset; ++j) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `isn`

```
    if (nbytes != sizeof(dimension)) {
        Status status = Status::ImportFileFormatError(fmt::format("Read dimension which length isn't {}.", nbyt...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `item`

```
                    std::vector<simdjson::number> nums(array_size);
                    for (size_t index = 0; auto item : values) {
                 ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `iterate`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json_arr);
    if (doc.type() != simdjson::json_type::array) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## J

### `JSON`

```
        if (extension == ".jsonl") {
            file_type_ = CopyFileType::kJSONL;
        } else if (extension == ".json") {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `JSONLRowHandler`

```
        }
        JSONLRowHandler(json_str, import_ctx->GetColumnVectors());
        import_ctx->AddRowCnt();
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `json`

```
        std::string extension = std::filesystem::path(file_path_).filename().extension().string();
        if (extension == ".jsonl") {
            fi...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `json_arr`

```

    simdjson::padded_string json_arr(json_str);
    simdjson::parser parser;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `json_str`

```
    while (true) {
        std::string json_str;
        if (!stream_reader->ReadLine(json_str)) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `json_strs`

```
            }
            std::vector<std::string_view> json_strs(array_size);
            std::vector<simdjson::value> values(array_size);
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `json_type`

```
    simdjson::document doc = parser.iterate(json_arr);
    if (doc.type() != simdjson::json_type::array) {
        auto result_msg = std::make_unique<...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `jsonl`

```
        std::string extension = std::filesystem::path(file_path_).filename().extension().string();
        if (extension == ".jsonl") {
            fi...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `key`

```
            for (auto obj : doc.get_object()) {
                std::string key = std::string((std::string_view)obj.unescaped_key());
                ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `LOG_ERROR`

```
        std::string error_msg = fmt::format("Attempt to import {} dimension embedding into {} dimension column.", dim, end_offset - start_offset);
   ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ListArray`

```
                               std::shared_ptr<IndexArray> index_array,
                               std::shared_ptr<arrow::ListArray> data_array,
 ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `LiteralType`

```
        case simdjson::json_type::boolean: {
            auto res = std::make_shared<ConstantExpr>(LiteralType::kBoolean);
            res->bool_value...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `LogicalType`

```
    auto &column_type = table_info_->GetColumnDefByIdx(0)->column_type_;
    if (column_type->type() != LogicalType::kEmbedding) {
        Status stat...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `LstArray`

```

template <typename LstArray>
std::pair<std::unique_ptr<char[]>, size_t>
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## M

### `MakeArray`

```
            }
            return Value::MakeArray(std::move(array_value_vec), std::move(array_info));
        }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `MakeBFloat16`

```
            const BFloat16T bfloat16_value(value);
            return Value::MakeBFloat16(bfloat16_value);
        }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `MakeBigInt`

```
            auto value = std::static_pointer_cast<arrow::Int64Array>(array)->Value(value_idx);
            return Value::MakeBigInt(value);
        }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `MakeBool`

```
            auto value = std::static_pointer_cast<arrow::BooleanArray>(array)->Value(value_idx);
            return Value::MakeBool(value);
        }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `MakeDate`

```
            const DateT date_value(value);
            return Value::MakeDate(date_value);
        }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `MakeDateTime`

```
            const DateTimeT datetime_value(value);
            return Value::MakeDateTime(datetime_value);
        }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `MakeDouble`

```
            auto value = std::static_pointer_cast<arrow::DoubleArray>(array)->Value(value_idx);
            return Value::MakeDouble(value);
        }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `MakeEmbedding`

```
                auto [data, size] = ParquetEmbeddingHandler(fixed_list_array, embedding_info, value_idx);
                return Value::MakeEmbedding(...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `MakeFloat`

```
            const Float16T float16_value(value);
            return Value::MakeFloat16(float16_value);
        }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `MakeFloat16`

```
            const Float16T float16_value(value);
            return Value::MakeFloat16(float16_value);
        }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `MakeInt`

```
            auto value = std::static_pointer_cast<arrow::Int32Array>(array)->Value(value_idx);
            return Value::MakeInt(value);
        }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `MakeInvalid`

```
            UnrecoverableError("Invalid sparse data type.");
            return Value::MakeInvalid();
        }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `MakeMultiVector`

```
            if (column_data_logical_type == LogicalType::kMultiVector) {
                column_vector.AppendValue(Value::MakeMultiVector(embedding_da...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `MakeSmallInt`

```
            auto value = std::static_pointer_cast<arrow::Int16Array>(array)->Value(value_idx);
            return Value::MakeSmallInt(value);
        ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `MakeSparse`

```

        auto value = Value::MakeSparse(nnz, std::move(indice_ptr), std::move(data_ptr), sparse_info);

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `MakeTensor`

```
            } else if (column_data_logical_type == LogicalType::kTensor) {
                column_vector.AppendValue(Value::MakeTensor(embedding_data,...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `MakeTensorArray`

```
            const auto embedding_info = std::static_pointer_cast<EmbeddingInfo>(column_vector.data_type()->type_info());
            auto value = Valu...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `MakeTime`

```
            const TimeT time_value(value);
            return Value::MakeTime(time_value);
        }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `MakeTimestamp`

```
            const TimestampT timestamp_value(value);
            return Value::MakeTimestamp(timestamp_value);
        }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `MakeTinyInt`

```
            auto value = std::static_pointer_cast<arrow::Int8Array>(array)->Value(value_idx);
            return Value::MakeTinyInt(value);
        }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `MakeVarchar`

```
            std::string value_str = std::static_pointer_cast<arrow::StringArray>(array)->GetString(value_idx);
            return Value::MakeVarchar(s...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `MemoryPool`

```
void PhysicalImport::NewImportPARQUET(QueryContext *query_context, ImportOperatorState *import_op_state) {
    arrow::MemoryPool *pool = arrow::Defaul...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `MoveValueUnsafe`

```
    }
    std::unique_ptr<arrow::ParquetFileReader> arrow_reader = build_result.MoveValueUnsafe();

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## N

### `NewCSVHeaderHandler`

```
    if (header_) {
        opts->row_handler = NewCSVHeaderHandler;
    } else {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `NewCSVRowHandler`

```
    } else {
        opts->row_handler = NewCSVRowHandler;
    }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `NewImportBVECS`

```
        case CopyFileType::kBVECS: {
            NewImportBVECS(query_context, import_op_state);
            break;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `NewImportCSR`

```
        case CopyFileType::kCSR: {
            NewImportCSR(query_context, import_op_state);
            break;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `NewImportCSV`

```
        case CopyFileType::kCSV: {
            NewImportCSV(query_context, import_op_state);
            break;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `NewImportCtx`

```

class NewImportCtx {
public:
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `NewImportFVECS`

```
        case CopyFileType::kFVECS: {
            NewImportFVECS(query_context, import_op_state);
            break;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `NewImportJSON`

```
        case CopyFileType::kJSON: {
            NewImportJSON(query_context, import_op_state);
            break;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `NewImportJSONL`

```
        case CopyFileType::kJSONL: {
            NewImportJSONL(query_context, import_op_state);
            break;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `NewImportPARQUET`

```
        case CopyFileType::kPARQUET: {
            NewImportPARQUET(query_context, import_op_state);
            break;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `NewImportTypeVecs`

```
void PhysicalImport::NewImportFVECS(QueryContext *query_context, ImportOperatorState *import_op_state) {
    NewImportTypeVecs(query_context, import_o...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `NewTxn`

```
public:
    NewImportCtx(NewTxn *txn, std::shared_ptr<TableInfo> table_info, size_t block_capacity = DEFAULT_BLOCK_CAPACITY)
        : txn_(txn), bloc...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `NewZxvParserCtx`

```

class NewZxvParserCtx : public NewImportCtx {
public:
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Not`

```

    // Not check the header column name
    for (size_t idx = 0; idx < csv_column_count; ++idx) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## O

### `Open`

```

    auto [file_handle, status_open] = VirtualStore::Open(file_path_, FileAccessMode::kRead);
    if (!status_open.ok()) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `OpenFile`

```
    arrow::ParquetFileReaderBuilder reader_builder;
    if (const auto status = reader_builder.OpenFile(file_path_, /*memory_map=*/true, reader_proper...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `OpenStreamReader`

```
void PhysicalImport::NewImportJSONL(QueryContext *query_context, ImportOperatorState *import_op_state) {
    std::unique_ptr<StreamReader> stream_read...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `OperatorState`

```
 */
bool PhysicalImport::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instanc...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## P

### `Parquet`

```

Status CheckParquetColumns(TableInfo *table_info, arrow::ParquetFileReader *arrow_reader) {
    std::shared_ptr<arrow::Schema> schema;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ParquetArrowReaderProperties`

```
    // Configure Arrow-specific Parquet reader settings
    auto arrow_reader_props = arrow::ParquetArrowReaderProperties();
    arrow_reader_props.se...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ParquetEmbeddingHandler`

```
std::pair<std::unique_ptr<char[]>, size_t>
ParquetEmbeddingHandler(std::shared_ptr<LstArray> list_array, const EmbeddingInfo *embedding_info, u64 valu...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ParquetFileReader`

```

Status CheckParquetColumns(TableInfo *table_info, arrow::ParquetFileReader *arrow_reader) {
    std::shared_ptr<arrow::Schema> schema;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ParquetFileReaderBuilder`

```

    arrow::ParquetFileReaderBuilder reader_builder;
    if (const auto status = reader_builder.OpenFile(file_path_, /*memory_map=*/true, reader_prope...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ParquetReaderProperties`

```
    // Configure general Parquet reader settings
    auto reader_properties = arrow::ParquetReaderProperties(pool);
    reader_properties.enable_buffe...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ParquetSparseValueHandler`

```
template <typename IndexType, typename IndexArray, typename DataType, typename DataArray>
void ParquetSparseValueHandler(const SparseInfo *sparse_info...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ParquetTensorHandler`

```
std::vector<std::pair<std::unique_ptr<char[]>, size_t>>
ParquetTensorHandler(std::shared_ptr<arrow::ListArray> list_array, const EmbeddingInfo *embedd...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ParquetValueHandler`

```
                }
                ParquetValueHandler(column, import_ctx->GetColumnVector(column_idx), batch_row_id);
            }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ParseMore`

```
    ZsvStatus csv_parser_status;
    while ((csv_parser_status = parser_context->parser_.ParseMore()) == zsv_status_ok) {
        ;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ParseStatusDesc`

```
        } else {
            std::string err_msg = ZsvParser::ParseStatusDesc(csv_parser_status);
            UnrecoverableError(err_msg);
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `PhysicalImport`

```

void PhysicalImport::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalImport::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## R

### `Read`

```

    auto [file_handle, status_open] = VirtualStore::Open(file_path_, FileAccessMode::kRead);
    if (!status_open.ok()) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ReadLine`

```
        std::string json_str;
        if (!stream_reader->ReadLine(json_str)) {
            break;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `RecordBatch`

```

    std::shared_ptr<arrow::RecordBatchReader> rb_reader;
    if (auto status = arrow_reader->GetRecordBatchReader(&rb_reader); !status.ok()) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `RecordBatchReader`

```

    std::shared_ptr<arrow::RecordBatchReader> rb_reader;
    if (auto status = arrow_reader->GetRecordBatchReader(&rb_reader); !status.ok()) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `RecoverableError`

```
        Status status = Status::ImportFileFormatError("file must have only one column.");
        RecoverableError(status);
    }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `RemoveBufferObjects`

```
        }
        buffer_mgr->RemoveBufferObjects(object_paths);
    }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `RemoveFromGCQueue`

```
            auto buf_obj = buffer_mgr->GetBufferObject(object_path);
            buffer_mgr->RemoveFromGCQueue(buf_obj);
            buf_obj->Free();
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Rows`

```
        // file is empty
        auto result_msg = std::make_unique<std::string>("IMPORT 0 Rows");
        import_op_state->result_msg_ = std::move(re...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## S

### `SUCCESS`

```

        if (simdjson::value val; doc[column_def->name_].get(val) == simdjson::SUCCESS) {
            switch (column_vector.data_type()->type()) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Schema`

```
Status CheckParquetColumns(TableInfo *table_info, arrow::ParquetFileReader *arrow_reader) {
    std::shared_ptr<arrow::Schema> schema;
    arrow::Stat...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Seek`

```
    }
    file_handle->Seek(0);
    if (nbytes == 0) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `SetComplete`

```
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
        operator_state->SetComplete();
        ret...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `SetRowHandler`

```
    // This is header, doesn't count in row number
    parser.SetRowHandler(NewCSVRowHandler);
}
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `SmallIntT`

```
        case EmbeddingDataType::kElemInt16: {
            return ConvertCSRIndice<SmallIntT>(reinterpret_cast<i32 *>(tmp_indice_ptr.get()), nnz);
    ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `SparseInfo`

```

std::unique_ptr<char[]> ConvertCSRIndice(std::unique_ptr<char[]> tmp_indice_ptr, SparseInfo *sparse_info, size_t nnz) {
    switch (sparse_info->Inde...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Status`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `StorageMode`

```
bool PhysicalImport::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `StreamReader`

```
void PhysicalImport::NewImportJSONL(QueryContext *query_context, ImportOperatorState *import_op_state) {
    std::unique_ptr<StreamReader> stream_read...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `StringArray`

```
        case LogicalType::kVarchar: {
            std::string value_str = std::static_pointer_cast<arrow::StringArray>(array)->GetString(value_idx);
 ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `StructArray`

```

            auto struct_array = std::static_pointer_cast<arrow::StructArray>(array);

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## T

### `TableInfo`

```
public:
    NewImportCtx(NewTxn *txn, std::shared_ptr<TableInfo> table_info, size_t block_capacity = DEFAULT_BLOCK_CAPACITY)
        : txn_(txn), bloc...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `This`

```

    // This is header, doesn't count in row number
    parser.SetRowHandler(NewCSVRowHandler);
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Time32Array`

```
        case LogicalType::kTime: {
            auto value = std::static_pointer_cast<arrow::Time32Array>(array)->Value(value_idx);
            const T...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `TimeT`

```
            auto value = std::static_pointer_cast<arrow::Time32Array>(array)->Value(value_idx);
            const TimeT time_value(value);
           ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `TimestampArray`

```
        case LogicalType::kDateTime: {
            auto value = std::static_pointer_cast<arrow::TimestampArray>(array)->Value(value_idx);
            ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `TimestampT`

```
            auto value = std::static_pointer_cast<arrow::TimestampArray>(array)->Value(value_idx);
            const TimestampT timestamp_value(value)...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `TinyIntT`

```
        case EmbeddingDataType::kElemInt8: {
            return ConvertCSRIndice<TinyIntT>(reinterpret_cast<i32 *>(tmp_indice_ptr.get()), nnz);
      ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ToString`

```
    if (!status.ok()) {
        return Status::ImportFileFormatError(status.ToString());
    }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `TrySortSparseVec`

```
                    std::shared_ptr<ConstantExpr> const_expr = BuildConstantSparseExprFromJson(doc[column_def->name_].raw_json(), sparse_info);
      ...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Txn`

```
public:
    NewImportCtx(NewTxn *txn, std::shared_ptr<TableInfo> table_info, size_t block_capacity = DEFAULT_BLOCK_CAPACITY)
        : txn_(txn), bloc...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Type`

```
    std::vector<std::shared_ptr<ColumnDef>> column_defs_;
    std::vector<std::shared_ptr<DataType>> column_types_;

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## U

### `UInt8Array`

```
        case EmbeddingDataType::kElemUInt8: {
            auto uint8_value_array = std::static_pointer_cast<arrow::UInt8Array>(data_array->values());
...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Unhandled`

```
            } else {
                UnrecoverableError("Unhandled case.");
            }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Unimplemented`

```
        default: {
            UnrecoverableError("Unimplemented");
        }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Uninitialized`

```
    if (storage_mode == StorageMode::kUnInitialized) {
        UnrecoverableError("Uninitialized storage mode");
    }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Unmatched`

```
        parser_context->err_msg_ =
            std::make_shared<std::string>(fmt::format("Unmatched column count ({} != {})", csv_column_count, table_...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Unrecognized`

```
                default: {
                    const auto error_info = fmt::format("Unrecognized object number type");
                    Recoverable...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `UnrecoverableError`

```
        if (txn_ == nullptr) {
            UnrecoverableError("Txn is nullptr");
        }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Unsupported`

```
        default: {
            UnrecoverableError(fmt::format("Unsupported index type {}.", EmbeddingT::EmbeddingDataType2String(sparse_info->IndexTyp...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## V

### `Value`

```

        auto value = Value::MakeSparse(nnz, std::move(indice_ptr), std::move(data_ptr), sparse_info);

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `VirtualStore`

```

    auto [file_handle, status_open] = VirtualStore::Open(file_path_, FileAccessMode::kRead);
    if (!status_open.ok()) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `Weird`

```
    if (file_size % row_size != 0) {
        UnrecoverableError("Weird file size.");
    }
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `WriteDataBlockToFile`

```
        }
        txn_->WriteDataBlockToFile(db_name_, table_name_, std::move(data_block_), block_idx, &object_paths);

```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


## Z

### `ZsvCell`

```
        if (column_idx < column_count) {
            ZsvCell cell = parser_context->parser_.GetCell(column_idx);
            if (cell.len) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ZsvOpts`

```

    auto opts = std::make_unique<ZsvOpts>();
    if (header_) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ZsvParser`

```
public:
    ZsvParser parser_;
    std::shared_ptr<std::string> err_msg_;
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)

### `ZsvStatus`

```

    ZsvStatus csv_parser_status;
    while ((csv_parser_status = parser_context->parser_.ParseMore()) == zsv_status_ok) {
```

[↑ Back to docs](physical_import_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
