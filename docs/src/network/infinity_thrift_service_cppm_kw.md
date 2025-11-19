# Keywords Index: infinity_thrift_service.cppm

**Source:** `src/network/infinity_thrift_service.cppm`
**Total Keywords:** 352

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `AddColumns`

```

    void AddColumns(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::AddColumnsRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `AddColumnsRequest`

```

    void AddColumns(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::AddColumnsRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `AlterIndex`

```

    void AlterIndex(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::AlterIndexRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `AlterIndexOptions`

```

    static AlterIndexOptions GetParsedAlterIndexOptionFromProto(const infinity_thrift_rpc::AlterIndexOptions &options);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `AlterIndexRequest`

```

    void AlterIndex(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::AlterIndexRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `all_column_vectors`

```
                         std::shared_ptr<TableDef> table_def,
                         std::vector<infinity_thrift_rpc::ColumnField> &all_column_vecto...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `Cleanup`

```

    void Cleanup(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CommonRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ClearSessionMap`

```
public:
    static u32 ClearSessionMap();

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ClientVersions`

```

struct ClientVersions {
    ClientVersions();
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ColumnDef`

```

    static std::tuple<ColumnDef *, Status> GetColumnDefFromProto(const infinity_thrift_rpc::ColumnDef &column_def);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ColumnExpr`

```

    static ColumnExpr *GetColumnExprFromProto(const infinity_thrift_rpc::ColumnExpr &column_expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ColumnField`

```
                           infinity_thrift_rpc::SelectResponse &response,
                           std::vector<infinity_thrift_rpc::ColumnField> &co...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ColumnType`

```

    static std::shared_ptr<DataType> GetColumnTypeFromProto(const infinity_thrift_rpc::DataType &type);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ColumnVector`

```
                                           const T &data_value,
                                           const std::shared_ptr<ColumnVector> &column...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `Command`

```

    void Command(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CommandRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `CommandRequest`

```

    void Command(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CommandRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `CommonRequest`

```

    void Disconnect(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CommonRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `CommonResponse`

```

    void Connect(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::ConnectRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `Compact`

```

    void Compact(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CompactRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `CompactRequest`

```

    void Compact(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CompactRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `Connect`

```

    void Connect(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::ConnectRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ConnectRequest`

```

    void Connect(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::ConnectRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ConstantExpr`

```

    static ConstantExpr *GetConstantFromProto(Status &status, const infinity_thrift_rpc::ConstantExpr &expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `Constraint`

```

    static ConstraintType GetConstraintTypeFromProto(infinity_thrift_rpc::Constraint::type constraint);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ConstraintType`

```

    static ConstraintType GetConstraintTypeFromProto(infinity_thrift_rpc::Constraint::type constraint);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `CopyFileType`

```

    std::tuple<CopyFileType, Status> GetCopyFileType(infinity_thrift_rpc::CopyFileType::type copy_file_type);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `CreateDatabase`

```

    void CreateDatabase(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CreateDatabaseRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `CreateDatabaseRequest`

```

    void CreateDatabase(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CreateDatabaseRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `CreateDatabaseSnapshot`

```

    void CreateDatabaseSnapshot(infinity_thrift_rpc::CommonResponse &response,
                                const infinity_thrift_rpc::CreateDatab...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `CreateDatabaseSnapshotRequest`

```
    void CreateDatabaseSnapshot(infinity_thrift_rpc::CommonResponse &response,
                                const infinity_thrift_rpc::CreateDataba...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `CreateIndex`

```

    void CreateIndex(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CreateIndexRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `CreateIndexRequest`

```

    void CreateIndex(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CreateIndexRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `CreateSystemSnapshot`

```

    void CreateSystemSnapshot(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CreateSystemSnapshotRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `CreateSystemSnapshotRequest`

```

    void CreateSystemSnapshot(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CreateSystemSnapshotRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `CreateTable`

```

    void CreateTable(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CreateTableRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `CreateTableRequest`

```

    void CreateTable(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CreateTableRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `CreateTableSnapshot`

```

    void CreateTableSnapshot(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CreateTableSnapshotRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `CreateTableSnapshotRequest`

```

    void CreateTableSnapshot(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CreateTableSnapshotRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `char`

```

    std::pair<const char *, Status> GetVersionByIndex(i64);
};
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `class`

```

export class InfinityThriftService final : public infinity_thrift_rpc::InfinityServiceIf {
private:
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `client_version_`

```

    std::unordered_map<i64, std::string> client_version_map_;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `client_version_map_`

```

    std::unordered_map<i64, std::string> client_version_map_;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `column_count`

```

    Status ProcessColumns(const std::shared_ptr<DataBlock> &data_block, size_t column_count, std::vector<infinity_thrift_rpc::ColumnField> &columns);...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `column_def`

```

import column_def;
import statement_common;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `column_expr`

```
import constant_expr;
import column_expr;
import function_expr;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `column_vector`

```
import :table_def;
import :column_vector;
import :query_result;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `columns`

```
                           infinity_thrift_rpc::SelectResponse &response,
                           std::vector<infinity_thrift_rpc::ColumnField> &co...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `const`

```
import embedding_info;
import constant_expr;
import column_expr;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `constant_expr`

```
import embedding_info;
import constant_expr;
import column_expr;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `constexpr`

```
private:
    static constexpr std::string_view ErrorMsgHeader = "[THRIFT ERROR]";
    static constexpr i64 current_version_index_{32}; // 0.6.5
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `constraint`

```

    static ConstraintType GetConstraintTypeFromProto(infinity_thrift_rpc::Constraint::type constraint);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `copy_file_type`

```

    std::tuple<CopyFileType, Status> GetCopyFileType(infinity_thrift_rpc::CopyFileType::type copy_file_type);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `create_index_info`

```
import explain_statement;
import create_index_info;
import internal_types;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `current_version_index_`

```
    static constexpr std::string_view ErrorMsgHeader = "[THRIFT ERROR]";
    static constexpr i64 current_version_index_{32}; // 0.6.5

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


## D

### `DataBlock`

```

    void ProcessDataBlocks(const QueryResult &result,
                           infinity_thrift_rpc::SelectResponse &response,
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `DataType`

```
    static void HandleArrayTypeRecursively(std::string &output_str,
                                           const DataType &data_type,
            ...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `DataTypeToProtoColumnType`

```

    static infinity_thrift_rpc::ColumnType::type DataTypeToProtoColumnType(const std::shared_ptr<DataType> &data_type);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `DataTypeToProtoDataType`

```

    std::unique_ptr<infinity_thrift_rpc::DataType> DataTypeToProtoDataType(const std::shared_ptr<DataType> &data_type);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("InfinityThriftService");
#endif
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `Delete`

```

    void Delete(infinity_thrift_rpc::DeleteResponse &response, const infinity_thrift_rpc::DeleteRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `DeleteRequest`

```

    void Delete(infinity_thrift_rpc::DeleteResponse &response, const infinity_thrift_rpc::DeleteRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `DeleteResponse`

```

    void Delete(infinity_thrift_rpc::DeleteResponse &response, const infinity_thrift_rpc::DeleteRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `Disconnect`

```

    void Disconnect(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CommonRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `DropColumns`

```

    void DropColumns(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DropColumnsRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `DropColumnsRequest`

```

    void DropColumns(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DropColumnsRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `DropDatabase`

```

    void DropDatabase(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DropDatabaseRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `DropDatabaseRequest`

```

    void DropDatabase(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DropDatabaseRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `DropIndex`

```

    void DropIndex(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DropIndexRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `DropIndexRequest`

```

    void DropIndex(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DropIndexRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `DropSnapshot`

```

    void DropSnapshot(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DropSnapshotRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `DropSnapshotRequest`

```

    void DropSnapshot(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DropSnapshotRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `DropTable`

```

    void DropTable(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DropTableRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `DropTableRequest`

```

    void DropTable(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DropTableRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `DumpIndex`

```

    void DumpIndex(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DumpIndexRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `DumpIndexRequest`

```

    void DumpIndex(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DumpIndexRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `data_block`

```
import :query_options;
import :data_block;
import :table_def;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `data_type`

```
import statement_common;
import data_type;
import embedding_info;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `data_value`

```
                                           const DataType &data_type,
                                           const T &data_value,
                ...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


## E

### `ERROR`

```
private:
    static constexpr std::string_view ErrorMsgHeader = "[THRIFT ERROR]";
    static constexpr i64 current_version_index_{32}; // 0.6.5
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ElementType`

```

    static EmbeddingDataType GetEmbeddingDataTypeFromProto(const infinity_thrift_rpc::ElementType::type &type);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `EmbeddingData`

```

    static EmbeddingDataType GetEmbeddingDataTypeFromProto(const infinity_thrift_rpc::ElementType::type &type);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `EmbeddingDataType`

```

    static EmbeddingDataType GetEmbeddingDataTypeFromProto(const infinity_thrift_rpc::ElementType::type &type);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `EmbeddingDataTypeToProtoElementType`

```

    infinity_thrift_rpc::ElementType::type EmbeddingDataTypeToProtoElementType(const EmbeddingDataType &embedding_data_type);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ErrorMsgHeader`

```
private:
    static constexpr std::string_view ErrorMsgHeader = "[THRIFT ERROR]";
    static constexpr i64 current_version_index_{32}; // 0.6.5
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `Explain`

```

    void Explain(infinity_thrift_rpc::SelectResponse &response, const infinity_thrift_rpc::ExplainRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ExplainRequest`

```

    void Explain(infinity_thrift_rpc::SelectResponse &response, const infinity_thrift_rpc::ExplainRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ExplainType`

```

    static ExplainType GetExplainTypeFromProto(const infinity_thrift_rpc::ExplainType::type &type);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `Export`

```

    void Export(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::ExportRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ExportRequest`

```

    void Export(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::ExportRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `embedding_data`

```

    static std::tuple<void *, i64, Status> GetEmbeddingDataTypeDataPtrFromProto(const infinity_thrift_rpc::EmbeddingData &embedding_data);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `embedding_data_type`

```

    infinity_thrift_rpc::ElementType::type EmbeddingDataTypeToProtoElementType(const EmbeddingDataType &embedding_data_type);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `embedding_info`

```
import data_type;
import embedding_info;
import constant_expr;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("InfinityThriftService");
#endif
    }
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `error_header`

```
    static void
    ProcessStatus(infinity_thrift_rpc::CommonResponse &response, const Status &status, const std::string_view error_header = ErrorMsgH...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `explain_statement`

```
import search_expr;
import explain_statement;
import create_index_info;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `export`

```

export module infinity_core:infinity_thrift_service;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


## F

### `Flush`

```

    void Flush(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::FlushRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `FlushRequest`

```

    void Flush(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::FlushRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `FunctionExpr`

```

    static FunctionExpr *GetFunctionExprFromProto(Status &status, const infinity_thrift_rpc::FunctionExpr &function_expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `FusionExpr`

```

    static FusionExpr *GetFusionExprFromProto(const infinity_thrift_rpc::FusionExpr &expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `final`

```

export class InfinityThriftService final : public infinity_thrift_rpc::InfinityServiceIf {
private:
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `function_expr`

```
import column_expr;
import function_expr;
import in_expr;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `fusion_expr`

```
import match_expr;
import fusion_expr;
import parsed_expr;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


## G

### `GenericMatchExpr`

```

    static ParsedExpr *GetGenericMatchExprFromProto(Status &status, const infinity_thrift_rpc::GenericMatchExpr &expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetAndRemoveSessionID`

```

    Status GetAndRemoveSessionID(i64 session_id);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetColumnDefFromProto`

```

    static std::tuple<ColumnDef *, Status> GetColumnDefFromProto(const infinity_thrift_rpc::ColumnDef &column_def);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetColumnExprFromProto`

```

    static ColumnExpr *GetColumnExprFromProto(const infinity_thrift_rpc::ColumnExpr &column_expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetColumnTypeFromProto`

```

    static std::shared_ptr<DataType> GetColumnTypeFromProto(const infinity_thrift_rpc::DataType &type);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetConstantFromProto`

```

    static ConstantExpr *GetConstantFromProto(Status &status, const infinity_thrift_rpc::ConstantExpr &expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetConstraintTypeFromProto`

```

    static ConstraintType GetConstraintTypeFromProto(infinity_thrift_rpc::Constraint::type constraint);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetCopyFileType`

```

    std::tuple<CopyFileType, Status> GetCopyFileType(infinity_thrift_rpc::CopyFileType::type copy_file_type);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetDatabase`

```

    void GetDatabase(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::GetDatabaseRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetDatabaseRequest`

```

    void GetDatabase(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::GetDatabaseRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetDistanceTypeFormProto`

```

    static KnnDistanceType GetDistanceTypeFormProto(const infinity_thrift_rpc::KnnDistanceType::type &type);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetEmbeddingDataTypeDataPtrFromProto`

```

    static std::tuple<void *, i64, Status> GetEmbeddingDataTypeDataPtrFromProto(const infinity_thrift_rpc::EmbeddingData &embedding_data);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetEmbeddingDataTypeFromProto`

```

    static EmbeddingDataType GetEmbeddingDataTypeFromProto(const infinity_thrift_rpc::ElementType::type &type);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetExplainTypeFromProto`

```

    static ExplainType GetExplainTypeFromProto(const infinity_thrift_rpc::ExplainType::type &type);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetFunctionExprFromProto`

```

    static FunctionExpr *GetFunctionExprFromProto(Status &status, const infinity_thrift_rpc::FunctionExpr &function_expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetFusionExprFromProto`

```

    static FusionExpr *GetFusionExprFromProto(const infinity_thrift_rpc::FusionExpr &expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetGenericMatchExprFromProto`

```

    static ParsedExpr *GetGenericMatchExprFromProto(Status &status, const infinity_thrift_rpc::GenericMatchExpr &expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetInExprFromProto`

```

    static InExpr *GetInExprFromProto(Status &status, const infinity_thrift_rpc::InExpr &in_expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetIndexTypeFromProto`

```

    static IndexType GetIndexTypeFromProto(const infinity_thrift_rpc::IndexType::type &type);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetInfinityBySessionID`

```
private:
    std::tuple<Infinity *, Status> GetInfinityBySessionID(i64 session_id);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetKnnExprFromProto`

```

    static KnnExpr *GetKnnExprFromProto(Status &status, const infinity_thrift_rpc::KnnExpr &expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetMatchExprFromProto`

```

    static MatchExpr *GetMatchExprFromProto(Status &status, const infinity_thrift_rpc::MatchExpr &expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetMatchSparseExprFromProto`

```

    static MatchSparseExpr *GetMatchSparseExprFromProto(Status &status, const infinity_thrift_rpc::MatchSparseExpr &expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetMatchTensorExprFromProto`

```

    static MatchTensorExpr *GetMatchTensorExprFromProto(Status &status, const infinity_thrift_rpc::MatchTensorExpr &expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetOrderByExprFromProto`

```

    static OrderByExpr *GetOrderByExprFromProto(Status &status, const infinity_thrift_rpc::OrderByExpr &expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetParsedAlterIndexOptionFromProto`

```

    static AlterIndexOptions GetParsedAlterIndexOptionFromProto(const infinity_thrift_rpc::AlterIndexOptions &options);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetParsedExprFromProto`

```

    static ParsedExpr *GetParsedExprFromProto(Status &status, const infinity_thrift_rpc::ParsedExpr &expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetTable`

```

    void GetTable(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::GetTableRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetTableRequest`

```

    void GetTable(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::GetTableRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetUpdateExprFromProto`

```

    static std::tuple<UpdateExpr *, Status> GetUpdateExprFromProto(const infinity_thrift_rpc::UpdateExpr &update_expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GetVersionByIndex`

```

    std::pair<const char *, Status> GetVersionByIndex(i64);
};
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("InfinityThriftService");
#endif
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `global_resource_usage`

```
import select_statement;
import global_resource_usage;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


## H

### `HandleArrayType`

```
    template <typename T>
    static void HandleArrayTypeRecursively(std::string &output_str,
                                           const DataTyp...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `HandleArrayTypeRecursively`

```
    template <typename T>
    static void HandleArrayTypeRecursively(std::string &output_str,
                                           const DataTyp...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `HandleBoolType`

```
    static void
    HandleBoolType(infinity_thrift_rpc::ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &colum...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `HandleColumnDef`

```

    void HandleColumnDef(infinity_thrift_rpc::SelectResponse &response,
                         size_t column_count,
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `HandleEmbeddingType`

```
    static void
    HandleEmbeddingType(infinity_thrift_rpc::ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `HandleMultiVectorType`

```

    static void HandleMultiVectorType(infinity_thrift_rpc::ColumnField &output_column_field,
                                      size_t row_count,
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `HandlePodType`

```
    static void
    HandlePodType(infinity_thrift_rpc::ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &column...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `HandleRowIDType`

```
    static void
    HandleRowIDType(infinity_thrift_rpc::ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &colu...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `HandleSparseType`

```
    static void
    HandleSparseType(infinity_thrift_rpc::ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &col...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `HandleTensorArrayType`

```

    static void HandleTensorArrayType(infinity_thrift_rpc::ColumnField &output_column_field,
                                      size_t row_count,
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `HandleTensorType`

```
    static void
    HandleTensorType(infinity_thrift_rpc::ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &col...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `HandleTimeRelatedTypes`

```

    static void HandleTimeRelatedTypes(infinity_thrift_rpc::ColumnField &output_column_field,
                                       size_t row_count...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `HandleVarcharType`

```
    static void
    HandleVarcharType(infinity_thrift_rpc::ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &co...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
    InfinityThriftService() {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("InfinityThriftService");
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `Import`

```

    void Import(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::ImportRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ImportRequest`

```

    void Import(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::ImportRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `InExpr`

```

    static InExpr *GetInExprFromProto(Status &status, const infinity_thrift_rpc::InExpr &in_expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("InfinityThriftService");
#endif
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `IndexType`

```

    static IndexType GetIndexTypeFromProto(const infinity_thrift_rpc::IndexType::type &type);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `Infinity`

```

export class InfinityThriftService final : public infinity_thrift_rpc::InfinityServiceIf {
private:
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `InfinityServiceIf`

```

export class InfinityThriftService final : public infinity_thrift_rpc::InfinityServiceIf {
private:
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `InfinityThriftService`

```

export class InfinityThriftService final : public infinity_thrift_rpc::InfinityServiceIf {
private:
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `Insert`

```

    void Insert(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::InsertRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `InsertRequest`

```

    void Insert(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::InsertRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `i64`

```

    std::unordered_map<i64, std::string> client_version_map_;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ifdef`

```
    InfinityThriftService() {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("InfinityThriftService");
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `import`

```

import :infinity_thrift_types;
import :infinity;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `in_expr`

```
import function_expr;
import in_expr;
import knn_expr;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `infinity`

```

export module infinity_core:infinity_thrift_service;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:infinity_thrift_service;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `infinity_session_map_`

```

    static std::mutex infinity_session_map_mutex_;
    static std::unordered_map<u64, std::shared_ptr<Infinity>> infinity_session_map_;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `infinity_session_map_mutex_`

```

    static std::mutex infinity_session_map_mutex_;
    static std::unordered_map<u64, std::shared_ptr<Infinity>> infinity_session_map_;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `infinity_thrift_rpc`

```

export class InfinityThriftService final : public infinity_thrift_rpc::InfinityServiceIf {
private:
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `infinity_thrift_service`

```

export module infinity_core:infinity_thrift_service;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `infinity_thrift_types`

```

import :infinity_thrift_types;
import :infinity;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `internal_types`

```
import create_index_info;
import internal_types;
import select_statement;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `KnnDistanceType`

```

    static KnnDistanceType GetDistanceTypeFormProto(const infinity_thrift_rpc::KnnDistanceType::type &type);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `KnnExpr`

```

    static KnnExpr *GetKnnExprFromProto(Status &status, const infinity_thrift_rpc::KnnExpr &expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `knn_expr`

```
import in_expr;
import knn_expr;
import match_sparse_expr;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ListDatabase`

```

    void ListDatabase(infinity_thrift_rpc::ListDatabaseResponse &response, const infinity_thrift_rpc::ListDatabaseRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ListDatabaseRequest`

```

    void ListDatabase(infinity_thrift_rpc::ListDatabaseResponse &response, const infinity_thrift_rpc::ListDatabaseRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ListDatabaseResponse`

```

    void ListDatabase(infinity_thrift_rpc::ListDatabaseResponse &response, const infinity_thrift_rpc::ListDatabaseRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ListIndex`

```

    void ListIndex(infinity_thrift_rpc::ListIndexResponse &response, const infinity_thrift_rpc::ListIndexRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ListIndexRequest`

```

    void ListIndex(infinity_thrift_rpc::ListIndexResponse &response, const infinity_thrift_rpc::ListIndexRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ListIndexResponse`

```

    void ListIndex(infinity_thrift_rpc::ListIndexResponse &response, const infinity_thrift_rpc::ListIndexRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ListSnapshots`

```

    void ListSnapshots(infinity_thrift_rpc::ListSnapshotsResponse &response, const infinity_thrift_rpc::ListSnapshotsRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ListSnapshotsRequest`

```

    void ListSnapshots(infinity_thrift_rpc::ListSnapshotsResponse &response, const infinity_thrift_rpc::ListSnapshotsRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ListSnapshotsResponse`

```

    void ListSnapshots(infinity_thrift_rpc::ListSnapshotsResponse &response, const infinity_thrift_rpc::ListSnapshotsRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ListTable`

```

    void ListTable(infinity_thrift_rpc::ListTableResponse &response, const infinity_thrift_rpc::ListTableRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ListTableRequest`

```

    void ListTable(infinity_thrift_rpc::ListTableResponse &response, const infinity_thrift_rpc::ListTableRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ListTableResponse`

```

    void ListTable(infinity_thrift_rpc::ListTableResponse &response, const infinity_thrift_rpc::ListTableRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


## M

### `MatchExpr`

```

    static MatchExpr *GetMatchExprFromProto(Status &status, const infinity_thrift_rpc::MatchExpr &expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `MatchSparseExpr`

```

    static MatchSparseExpr *GetMatchSparseExprFromProto(Status &status, const infinity_thrift_rpc::MatchSparseExpr &expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `MatchTensorExpr`

```

    static MatchTensorExpr *GetMatchTensorExprFromProto(Status &status, const infinity_thrift_rpc::MatchTensorExpr &expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `match_expr`

```
import match_tensor_expr;
import match_expr;
import fusion_expr;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `match_sparse_expr`

```
import knn_expr;
import match_sparse_expr;
import match_tensor_expr;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `match_tensor_expr`

```
import match_sparse_expr;
import match_tensor_expr;
import match_expr;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `mutex`

```

    static std::mutex infinity_session_map_mutex_;
    static std::unordered_map<u64, std::shared_ptr<Infinity>> infinity_session_map_;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


## O

### `Optimize`

```

    void Optimize(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::OptimizeRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `OptimizeRequest`

```

    void Optimize(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::OptimizeRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `OrderByExpr`

```

    static OrderByExpr *GetOrderByExprFromProto(Status &status, const infinity_thrift_rpc::OrderByExpr &expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `options`

```
import :infinity;
import :query_options;
import :data_block;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `output_column_field`

```

    Status ProcessColumnFieldType(infinity_thrift_rpc::ColumnField &output_column_field,
                                  size_t row_count,
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `output_str`

```
    template <typename T>
    static void HandleArrayTypeRecursively(std::string &output_str,
                                           const DataTyp...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


## P

### `ParsedExpr`

```

    static ParsedExpr *GetGenericMatchExprFromProto(Status &status, const infinity_thrift_rpc::GenericMatchExpr &expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ProcessColumnFieldType`

```

    Status ProcessColumnFieldType(infinity_thrift_rpc::ColumnField &output_column_field,
                                  size_t row_count,
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ProcessColumns`

```

    Status ProcessColumns(const std::shared_ptr<DataBlock> &data_block, size_t column_count, std::vector<infinity_thrift_rpc::ColumnField> &columns);...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ProcessDataBlocks`

```

    void ProcessDataBlocks(const QueryResult &result,
                           infinity_thrift_rpc::SelectResponse &response,
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ProcessQueryResult`

```

    static void ProcessQueryResult(infinity_thrift_rpc::CommonResponse &response,
                                   const QueryResult &result,
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ProcessStatus`

```
    static void
    ProcessStatus(infinity_thrift_rpc::CommonResponse &response, const Status &status, const std::string_view error_header = ErrorMsgH...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `pair`

```

    std::pair<const char *, Status> GetVersionByIndex(i64);
};
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `parsed_expr`

```
import fusion_expr;
import parsed_expr;
import update_statement;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `private`

```
export class InfinityThriftService final : public infinity_thrift_rpc::InfinityServiceIf {
private:
    static constexpr std::string_view ErrorMsgHead...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `public`

```

export class InfinityThriftService final : public infinity_thrift_rpc::InfinityServiceIf {
private:
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


## Q

### `QueryResult`

```

    void ProcessDataBlocks(const QueryResult &result,
                           infinity_thrift_rpc::SelectResponse &response,
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `query_options`

```
import :infinity;
import :query_options;
import :data_block;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `query_result`

```
import :column_vector;
import :query_result;
import :status;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


## R

### `RenameTable`

```

    void RenameTable(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::RenameTableRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `RenameTableRequest`

```

    void RenameTable(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::RenameTableRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `RestoreSnapshot`

```

    void RestoreSnapshot(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::RestoreSnapshotRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `RestoreSnapshotRequest`

```

    void RestoreSnapshot(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::RestoreSnapshotRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `request`

```

    void Connect(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::ConnectRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `response`

```

    void Connect(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::ConnectRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `result`

```
import :column_vector;
import :query_result;
import :status;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `row_count`

```
    Status ProcessColumnFieldType(infinity_thrift_rpc::ColumnField &output_column_field,
                                  size_t row_count,
         ...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `Select`

```

    void Select(infinity_thrift_rpc::SelectResponse &response, const infinity_thrift_rpc::SelectRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `SelectRequest`

```

    void Select(infinity_thrift_rpc::SelectResponse &response, const infinity_thrift_rpc::SelectRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `SelectResponse`

```

    void Select(infinity_thrift_rpc::SelectResponse &response, const infinity_thrift_rpc::SelectRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `SetConfig`

```

    void SetConfig(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::SetConfigRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `SetConfigRequest`

```

    void SetConfig(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::SetConfigRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowBlock`

```

    void ShowBlocks(infinity_thrift_rpc::SelectResponse &_return, const infinity_thrift_rpc::ShowBlocksRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowBlockColumn`

```

    void ShowBlockColumn(infinity_thrift_rpc::ShowBlockColumnResponse &_return, const infinity_thrift_rpc::ShowBlockColumnRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowBlockColumnRequest`

```

    void ShowBlockColumn(infinity_thrift_rpc::ShowBlockColumnResponse &_return, const infinity_thrift_rpc::ShowBlockColumnRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowBlockColumnResponse`

```

    void ShowBlockColumn(infinity_thrift_rpc::ShowBlockColumnResponse &_return, const infinity_thrift_rpc::ShowBlockColumnRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowBlockRequest`

```

    void ShowBlock(infinity_thrift_rpc::ShowBlockResponse &_return, const infinity_thrift_rpc::ShowBlockRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowBlockResponse`

```

    void ShowBlock(infinity_thrift_rpc::ShowBlockResponse &_return, const infinity_thrift_rpc::ShowBlockRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowBlocks`

```

    void ShowBlocks(infinity_thrift_rpc::SelectResponse &_return, const infinity_thrift_rpc::ShowBlocksRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowBlocksRequest`

```

    void ShowBlocks(infinity_thrift_rpc::SelectResponse &_return, const infinity_thrift_rpc::ShowBlocksRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowColumns`

```

    void ShowColumns(infinity_thrift_rpc::SelectResponse &response, const infinity_thrift_rpc::ShowColumnsRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowColumnsRequest`

```

    void ShowColumns(infinity_thrift_rpc::SelectResponse &response, const infinity_thrift_rpc::ShowColumnsRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowConfig`

```

    void ShowConfig(infinity_thrift_rpc::ShowConfigResponse &response, const infinity_thrift_rpc::ShowConfigRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowConfigRequest`

```

    void ShowConfig(infinity_thrift_rpc::ShowConfigResponse &response, const infinity_thrift_rpc::ShowConfigRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowConfigResponse`

```

    void ShowConfig(infinity_thrift_rpc::ShowConfigResponse &response, const infinity_thrift_rpc::ShowConfigRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowCurrentNode`

```

    void ShowCurrentNode(infinity_thrift_rpc::ShowCurrentNodeResponse &response, const infinity_thrift_rpc::ShowCurrentNodeRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowCurrentNodeRequest`

```

    void ShowCurrentNode(infinity_thrift_rpc::ShowCurrentNodeResponse &response, const infinity_thrift_rpc::ShowCurrentNodeRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowCurrentNodeResponse`

```

    void ShowCurrentNode(infinity_thrift_rpc::ShowCurrentNodeResponse &response, const infinity_thrift_rpc::ShowCurrentNodeRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowDatabase`

```

    void ShowDatabase(infinity_thrift_rpc::ShowDatabaseResponse &response, const infinity_thrift_rpc::ShowDatabaseRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowDatabaseRequest`

```

    void ShowDatabase(infinity_thrift_rpc::ShowDatabaseResponse &response, const infinity_thrift_rpc::ShowDatabaseRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowDatabaseResponse`

```

    void ShowDatabase(infinity_thrift_rpc::ShowDatabaseResponse &response, const infinity_thrift_rpc::ShowDatabaseRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowIndex`

```

    void ShowIndex(infinity_thrift_rpc::ShowIndexResponse &response, const infinity_thrift_rpc::ShowIndexRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowIndexRequest`

```

    void ShowIndex(infinity_thrift_rpc::ShowIndexResponse &response, const infinity_thrift_rpc::ShowIndexRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowIndexResponse`

```

    void ShowIndex(infinity_thrift_rpc::ShowIndexResponse &response, const infinity_thrift_rpc::ShowIndexRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowSegment`

```

    void ShowSegments(infinity_thrift_rpc::SelectResponse &_return, const infinity_thrift_rpc::ShowSegmentsRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowSegmentRequest`

```

    void ShowSegment(infinity_thrift_rpc::ShowSegmentResponse &_return, const infinity_thrift_rpc::ShowSegmentRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowSegmentResponse`

```

    void ShowSegment(infinity_thrift_rpc::ShowSegmentResponse &_return, const infinity_thrift_rpc::ShowSegmentRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowSegments`

```

    void ShowSegments(infinity_thrift_rpc::SelectResponse &_return, const infinity_thrift_rpc::ShowSegmentsRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowSegmentsRequest`

```

    void ShowSegments(infinity_thrift_rpc::SelectResponse &_return, const infinity_thrift_rpc::ShowSegmentsRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowSnapshot`

```

    void ShowSnapshot(infinity_thrift_rpc::ShowSnapshotResponse &response, const infinity_thrift_rpc::ShowSnapshotRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowSnapshotRequest`

```

    void ShowSnapshot(infinity_thrift_rpc::ShowSnapshotResponse &response, const infinity_thrift_rpc::ShowSnapshotRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowSnapshotResponse`

```

    void ShowSnapshot(infinity_thrift_rpc::ShowSnapshotResponse &response, const infinity_thrift_rpc::ShowSnapshotRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowTable`

```

    void ShowTable(infinity_thrift_rpc::ShowTableResponse &response, const infinity_thrift_rpc::ShowTableRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowTableRequest`

```

    void ShowTable(infinity_thrift_rpc::ShowTableResponse &response, const infinity_thrift_rpc::ShowTableRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `ShowTableResponse`

```

    void ShowTable(infinity_thrift_rpc::ShowTableResponse &response, const infinity_thrift_rpc::ShowTableRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `Status`

```

    std::pair<const char *, Status> GetVersionByIndex(i64);
};
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `search_expr`

```
import update_statement;
import search_expr;
import explain_statement;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `select_statement`

```
import internal_types;
import select_statement;
import global_resource_usage;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `session_id`

```
private:
    std::tuple<Infinity *, Status> GetInfinityBySessionID(i64 session_id);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `shared_ptr`

```
    static std::mutex infinity_session_map_mutex_;
    static std::unordered_map<u64, std::shared_ptr<Infinity>> infinity_session_map_;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `size_t`

```

    Status ProcessColumns(const std::shared_ptr<DataBlock> &data_block, size_t column_count, std::vector<infinity_thrift_rpc::ColumnField> &columns);...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `statement_common`

```
import column_def;
import statement_common;
import data_type;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `static`

```
private:
    static constexpr std::string_view ErrorMsgHeader = "[THRIFT ERROR]";
    static constexpr i64 current_version_index_{32}; // 0.6.5
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `status`

```
import :query_result;
import :status;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `string`

```

    std::unordered_map<i64, std::string> client_version_map_;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `string_view`

```
private:
    static constexpr std::string_view ErrorMsgHeader = "[THRIFT ERROR]";
    static constexpr i64 current_version_index_{32}; // 0.6.5
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `struct`

```

struct ClientVersions {
    ClientVersions();
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


## T

### `T`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `THRIFT`

```
private:
    static constexpr std::string_view ErrorMsgHeader = "[THRIFT ERROR]";
    static constexpr i64 current_version_index_{32}; // 0.6.5
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `TableDef`

```
                         size_t column_count,
                         std::shared_ptr<TableDef> table_def,
                         std::vector<infin...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `table_def`

```
import :data_block;
import :table_def;
import :column_vector;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `template`

```

    template <typename T>
    static void HandleArrayTypeRecursively(std::string &output_str,
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `tuple`

```

    std::tuple<CopyFileType, Status> GetCopyFileType(infinity_thrift_rpc::CopyFileType::type copy_file_type);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `type`

```

import :infinity_thrift_types;
import :infinity;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `typename`

```

    template <typename T>
    static void HandleArrayTypeRecursively(std::string &output_str,
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `Update`

```

    void Update(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::UpdateRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `UpdateExpr`

```

    static std::tuple<UpdateExpr *, Status> GetUpdateExprFromProto(const infinity_thrift_rpc::UpdateExpr &update_expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `UpdateRequest`

```

    void Update(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::UpdateRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `u32`

```
public:
    static u32 ClearSessionMap();

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `u64`

```
    static std::mutex infinity_session_map_mutex_;
    static std::unordered_map<u64, std::shared_ptr<Infinity>> infinity_session_map_;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `unique_ptr`

```

    std::unique_ptr<infinity_thrift_rpc::DataType> DataTypeToProtoDataType(const std::shared_ptr<DataType> &data_type);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `unordered_map`

```

    std::unordered_map<i64, std::string> client_version_map_;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `update_expr`

```

    static std::tuple<UpdateExpr *, Status> GetUpdateExprFromProto(const infinity_thrift_rpc::UpdateExpr &update_expr);

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `update_statement`

```
import parsed_expr;
import update_statement;
import search_expr;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `vector`

```
import :table_def;
import :column_vector;
import :query_result;
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `virtual`

```

    virtual ~InfinityThriftService() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `void`

```

    void Connect(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::ConnectRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


## _

### `_return`

```

    void ShowSegments(infinity_thrift_rpc::SelectResponse &_return, const infinity_thrift_rpc::ShowSegmentsRequest &request) final;

```

[↑ Back to docs](infinity_thrift_service_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
