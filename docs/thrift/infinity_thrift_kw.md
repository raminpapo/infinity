# Keywords Index: infinity.thrift

**Source:** `thrift/infinity.thrift`
**Total Keywords:** 461

---


## A

### `AddColumns`

```

struct AddColumnsRequest {
1:  string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `AddColumnsRequest`

```

struct AddColumnsRequest {
1:  string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `AlterIndex`

```

struct AlterIndexOptions {
1:  string index_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `AlterIndexOptions`

```

struct AlterIndexOptions {
1:  string index_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `AlterIndexRequest`

```

struct AlterIndexRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Analyze`

```
enum ExplainType {
Analyze,
Ast,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Array`

```
Tensor,
TensorArray,
Sparse,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ArrayType`

```

struct ArrayType {
1:  DataType & element_data_type,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Ast`

```
Analyze,
Ast,
UnOpt,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `alias_name`

```
1: ParsedExprType type,
2: string alias_name,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `alter_index_options`

```
2: string table_name,
3: AlterIndexOptions alter_index_options,
4: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `apache`

```

// https://github.com/apache/thrift/blob/master/test/Recursive.thrift

```

[↑ Back to docs](infinity_thrift_docs.md)

### `arguments`

```
1: string function_name,
2: list<ParsedExpr> arguments,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `array_type`

```
4:  SparseType sparse_type,
5:  ArrayType array_type,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `asc`

```
1: ParsedExpr expr,
2: bool asc,
}
```

[↑ Back to docs](infinity_thrift_docs.md)


## B

### `BFloat16`

```
Float16,
BFloat16,
Varchar,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `BMP`

```
FullText,
BMP,
Secondary,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `BVECS`

```
CSR,
BVECS,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `BetweenExpr`

```
3: FunctionExpr & function_expr,
4: BetweenExpr & between_expr,
5: KnnExpr  & knn_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `BigInt`

```
Integer,
BigInt,
HugeInt,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Boolean`

```
enum LogicType{
Boolean,
TinyInt,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `between_expr`

```
3: FunctionExpr & function_expr,
4: BetweenExpr & between_expr,
5: KnnExpr  & knn_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `bf16_array_value`

```
9: list<double> f16_array_value,
10: list<double> bf16_array_value,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `binary`

```
1: ColumnType column_type,
2: list<binary> column_vectors = [],
3: string column_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `blob`

```

// https://github.com/apache/thrift/blob/master/test/Recursive.thrift

```

[↑ Back to docs](infinity_thrift_docs.md)

### `block_count`

```
6: string size,
7: i64 block_count,
8: i64 row_capacity,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `block_id`

```
4: i64 segment_id,
5: i64 block_id,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `bool`

```
1: list<string> column_name = [],
2: bool star,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `bool_array_value`

```
union EmbeddingData {
1: list<bool> bool_array_value,
2: list<i16> u8_array_value,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `bool_value`

```
1: LiteralType literal_type,
2: optional bool bool_value,
3: optional i64 i64_value,
```

[↑ Back to docs](infinity_thrift_docs.md)


## C

### `CSR`

```
FVECS,
CSR,
BVECS,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `CSV`

```
enum CopyFileType {
CSV,
JSON,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Cleanup`

```

CommonResponse Cleanup(1:CommonRequest request),
CommonResponse DumpIndex(1:DumpIndexRequest request),
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnArray`

```
ColumnInterval,
ColumnArray,
ColumnInvalid,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnBFloat16`

```
ColumnFloat16,
ColumnBFloat16,
ColumnVarchar,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnBool`

```
enum ColumnType {
ColumnBool,
ColumnInt8,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnDate`

```
ColumnRowID,
ColumnDate,
ColumnTime,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnDateTime`

```
ColumnTime,
ColumnDateTime,
ColumnTimestamp,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnDef`

```

struct ColumnDef {
1:  i32 id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnEmbedding`

```
ColumnVarchar,
ColumnEmbedding,
ColumnTensor,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnExpr`

```
1: ConstantExpr & constant_expr,
2: ColumnExpr & column_expr,
3: FunctionExpr & function_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnField`

```

struct ColumnField {
1: ColumnType column_type,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnFloat16`

```
ColumnFloat64,
ColumnFloat16,
ColumnBFloat16,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnFloat32`

```
ColumnInt64,
ColumnFloat32,
ColumnFloat64,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnFloat64`

```
ColumnFloat32,
ColumnFloat64,
ColumnFloat16,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnInt16`

```
ColumnInt8,
ColumnInt16,
ColumnInt32,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnInt32`

```
ColumnInt16,
ColumnInt32,
ColumnInt64,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnInt64`

```
ColumnInt32,
ColumnInt64,
ColumnFloat32,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnInt8`

```
ColumnBool,
ColumnInt8,
ColumnInt16,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnInterval`

```
ColumnTimestamp,
ColumnInterval,
ColumnArray,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnInvalid`

```
ColumnArray,
ColumnInvalid,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnMultiVector`

```
ColumnSparse,
ColumnMultiVector,
ColumnRowID,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnRowID`

```
ColumnMultiVector,
ColumnRowID,
ColumnDate,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnSparse`

```
ColumnTensorArray,
ColumnSparse,
ColumnMultiVector,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnTensor`

```
ColumnEmbedding,
ColumnTensor,
ColumnTensorArray,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnTensorArray`

```
ColumnTensor,
ColumnTensorArray,
ColumnSparse,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnTime`

```
ColumnDate,
ColumnTime,
ColumnDateTime,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnTimestamp`

```
ColumnDateTime,
ColumnTimestamp,
ColumnInterval,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnType`

```

enum ColumnType {
ColumnBool,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ColumnVarchar`

```
ColumnBFloat16,
ColumnVarchar,
ColumnEmbedding,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Command`

```

struct CommandRequest {
1: i64 session_id
```

[↑ Back to docs](infinity_thrift_docs.md)

### `CommandRequest`

```

struct CommandRequest {
1: i64 session_id
```

[↑ Back to docs](infinity_thrift_docs.md)

### `CommonRequest`

```

struct CommonRequest {
1:  i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `CommonResponse`

```

struct CommonResponse {
1:  i64 error_code,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Compact`

```

struct CompactRequest {
1: i64 session_id
```

[↑ Back to docs](infinity_thrift_docs.md)

### `CompactRequest`

```

struct CompactRequest {
1: i64 session_id
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ConfigValue`

```

union ConfigValue {
1: string string_value,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Connect`

```

struct ConnectRequest {
1: i64 client_version,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ConnectRequest`

```

struct ConnectRequest {
1: i64 client_version,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ConstantExpr`

```
union ParsedExprType {
1: ConstantExpr & constant_expr,
2: ColumnExpr & column_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Constraint`

```

enum Constraint {
PrimaryKey,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `CopyFileType`

```

enum CopyFileType {
CSV,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Cosine`

```
L2,
Cosine,
InnerProduct,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `CreateConflict`

```

enum CreateConflict {
Ignore,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `CreateDatabase`

```

struct CreateDatabaseRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `CreateDatabaseRequest`

```

struct CreateDatabaseRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `CreateDatabaseSnapshot`

```

struct CreateDatabaseSnapshotRequest {
1: i64 session_id
```

[↑ Back to docs](infinity_thrift_docs.md)

### `CreateDatabaseSnapshotRequest`

```

struct CreateDatabaseSnapshotRequest {
1: i64 session_id
```

[↑ Back to docs](infinity_thrift_docs.md)

### `CreateIndex`

```

struct CreateIndexRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `CreateIndexRequest`

```

struct CreateIndexRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `CreateOption`

```

struct CreateOption {
1:  CreateConflict conflict_type,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `CreateSystemSnapshot`

```

struct CreateSystemSnapshotRequest {
1: i64 session_id
```

[↑ Back to docs](infinity_thrift_docs.md)

### `CreateSystemSnapshotRequest`

```

struct CreateSystemSnapshotRequest {
1: i64 session_id
```

[↑ Back to docs](infinity_thrift_docs.md)

### `CreateTable`

```

struct CreateTableRequest {
1:  string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `CreateTableRequest`

```

struct CreateTableRequest {
1:  string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `CreateTableSnapshot`

```

struct CreateTableSnapshotRequest {
1: i64 session_id
```

[↑ Back to docs](infinity_thrift_docs.md)

### `CreateTableSnapshotRequest`

```

struct CreateTableSnapshotRequest {
1: i64 session_id
```

[↑ Back to docs](infinity_thrift_docs.md)

### `CurlyBracketsArray`

```
Timestamp,
CurlyBracketsArray,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `client_version`

```
struct ConnectRequest {
1: i64 client_version,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `column_count`

```
5: string store_dir,
6: i64 column_count,
7: i64 segment_count,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `column_defs`

```
2:  string table_name,
3:  list<ColumnDef> column_defs = [],
6:  i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `column_expr`

```
1: ConstantExpr & constant_expr,
2: ColumnExpr & column_expr,
3: FunctionExpr & function_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `column_fields`

```
3: list<ColumnDef> column_defs = [],
4: list<ColumnField> column_fields = [];
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `column_id`

```
8: string index_column_names,
9: string index_column_ids,
10: string other_parameters,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `column_name`

```
struct ColumnExpr {
1: list<string> column_name = [],
2: bool star,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `column_names`

```
struct Field {
1: list<string> column_names = [],
2: list<ParsedExpr> parse_exprs = [],
```

[↑ Back to docs](infinity_thrift_docs.md)

### `column_type`

```
struct ColumnField {
1: ColumnType column_type,
2: list<binary> column_vectors = [],
```

[↑ Back to docs](infinity_thrift_docs.md)

### `column_vectors`

```
1: ColumnType column_type,
2: list<binary> column_vectors = [],
3: string column_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `columns`

```
2:  string table_name,
3:  list<string> columns,
4:  string file_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `com`

```

// https://github.com/apache/thrift/blob/master/test/Recursive.thrift

```

[↑ Back to docs](infinity_thrift_docs.md)

### `command_type`

```
1: i64 session_id
2: string command_type,
3: string test_command_content
```

[↑ Back to docs](infinity_thrift_docs.md)

### `comment`

```
5:  ConstantExpr constant_expr,
6:  string comment,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `commit`

```
3:  string time,
4:  i64 commit,
5:  string size,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `config_name`

```
1: i64 session_id,
2: string config_name,
3: ConfigValue config_value,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `config_value`

```
2: string config_name,
3: ConfigValue config_value,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `conflict_type`

```
struct CreateOption {
1:  CreateConflict conflict_type,
2:  list<Property> properties = [],
```

[↑ Back to docs](infinity_thrift_docs.md)

### `constant_expr`

```
union ParsedExprType {
1: ConstantExpr & constant_expr,
2: ColumnExpr & column_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `constraints`

```
3:  DataType data_type,
4:  list<Constraint> constraints = [],
5:  ConstantExpr constant_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `copy_file_type`

```
2:  bool has_header,
3:  CopyFileType copy_file_type,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `cpp`

```
namespace py infinity_thrift_rpc
namespace cpp infinity_thrift_rpc

```

[↑ Back to docs](infinity_thrift_docs.md)

### `create_option`

```
6: i64 session_id,
7: CreateOption create_option,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `curly_brackets_array`

```
12: optional list<i64> i64_array_idx,
13: optional list<ConstantExpr> curly_brackets_array,
}
```

[↑ Back to docs](infinity_thrift_docs.md)


## D

### `DataType`

```
struct ArrayType {
1:  DataType & element_data_type,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Date`

```
MultiVector,
Date,
Time,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `DateTime`

```
Time,
DateTime,
Timestamp,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Decimal`

```
HugeInt,
Decimal,
Float,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Delete`

```

struct DeleteRequest {
1:  string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `DeleteRequest`

```

struct DeleteRequest {
1:  string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `DeleteResponse`

```

struct DeleteResponse {
1:  i64 error_code,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Disconnect`

```
CommonResponse Connect(1:ConnectRequest request),
CommonResponse Disconnect(1:CommonRequest request),

```

[↑ Back to docs](infinity_thrift_docs.md)

### `DiskAnn`

```
EMVB,
DiskAnn,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Double`

```
Float,
Double,
Float16,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `DoubleArray`

```
IntegerArray,
DoubleArray,
IntegerTensor,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `DoubleTensor`

```
IntegerTensor,
DoubleTensor,
IntegerTensorArray,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `DoubleTensorArray`

```
IntegerTensorArray,
DoubleTensorArray,
SparseIntegerArray,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `DropColumns`

```

struct DropColumnsRequest {
1:  string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `DropColumnsRequest`

```

struct DropColumnsRequest {
1:  string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `DropConflict`

```

enum DropConflict {
Ignore,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `DropDatabase`

```

struct DropDatabaseRequest {
1:  string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `DropDatabaseRequest`

```

struct DropDatabaseRequest {
1:  string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `DropIndex`

```

struct DropIndexRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `DropIndexRequest`

```

struct DropIndexRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `DropOption`

```

struct DropOption {
1:  DropConflict conflict_type,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `DropSnapshot`

```

struct DropSnapshotRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `DropSnapshotRequest`

```

struct DropSnapshotRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `DropTable`

```

struct DropTableRequest {
1:  string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `DropTableRequest`

```

struct DropTableRequest {
1:  string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `DumpIndex`

```

struct DumpIndexRequest {
1:  string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `DumpIndexRequest`

```

struct DumpIndexRequest {
1:  string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `data_type`

```
struct ArrayType {
1:  DataType & element_data_type,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `database_name`

```
2: string error_msg,
3: string database_name,
4: string store_dir,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `db_comment`

```
4: list<string> db_dirs = [],
5: list<string> db_comments = [],
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `db_comments`

```
4: list<string> db_dirs = [],
5: list<string> db_comments = [],
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `db_dirs`

```
3: list<string> db_names = [],
4: list<string> db_dirs = [],
5: list<string> db_comments = [],
```

[↑ Back to docs](infinity_thrift_docs.md)

### `db_name`

```
2: string error_msg,
3: list<string> db_names = [],
4: list<string> db_dirs = [],
```

[↑ Back to docs](infinity_thrift_docs.md)

### `db_names`

```
2: string error_msg,
3: list<string> db_names = [],
4: list<string> db_dirs = [],
```

[↑ Back to docs](infinity_thrift_docs.md)

### `deleted_rows`

```
2:  string error_msg,
3:  i64 deleted_rows,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `delimiter`

```
struct ImportOption {
1:  string delimiter,
2:  bool has_header,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `dimension`

```
struct EmbeddingType {
1:  i32 dimension,
2:  ElementType element_type,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `distance_type`

```
3: ElementType embedding_data_type,
4: KnnDistanceType distance_type,
5: i64 topn,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `double`

```
6: list<i64> i64_array_value,
7: list<double> f32_array_value,
8: list<double> f64_array_value,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `double_value`

```
3: bool bool_value,
4: double double_value,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `drop_option`

```
4: i64 session_id,
5: DropOption drop_option,
}
```

[↑ Back to docs](infinity_thrift_docs.md)


## E

### `EMVB`

```
Secondary,
EMVB,
DiskAnn,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ElementBFloat16`

```
ElementFloat16,
ElementBFloat16,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ElementBit`

```
enum ElementType {
ElementBit,
ElementUInt8,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ElementFloat16`

```
ElementFloat64,
ElementFloat16,
ElementBFloat16,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ElementFloat32`

```
ElementInt64,
ElementFloat32,
ElementFloat64,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ElementFloat64`

```
ElementFloat32,
ElementFloat64,
ElementFloat16,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ElementInt16`

```
ElementInt8,
ElementInt16,
ElementInt32,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ElementInt32`

```
ElementInt16,
ElementInt32,
ElementInt64,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ElementInt64`

```
ElementInt32,
ElementInt64,
ElementFloat32,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ElementInt8`

```
ElementUInt8,
ElementInt8,
ElementInt16,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ElementType`

```

enum ElementType {
ElementBit,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ElementUInt8`

```
ElementBit,
ElementUInt8,
ElementInt8,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Embedding`

```
Varchar,
Embedding,
Tensor,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `EmbeddingData`

```

union EmbeddingData {
1: list<bool> bool_array_value,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `EmbeddingType`

```

struct EmbeddingType {
1:  i32 dimension,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Error`

```
Ignore,
Error,
Replace,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Explain`

```

enum ExplainType {
Analyze,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ExplainRequest`

```

struct ExplainRequest {
1:  i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ExplainResponse`

```

struct ExplainResponse {
1: i64 error_code,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ExplainType`

```

enum ExplainType {
Analyze,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Export`

```

struct ExportOption {
1:  string delimiter,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ExportOption`

```

struct ExportOption {
1:  string delimiter,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ExportRequest`

```

struct ExportRequest{
1:  string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `element_data_type`

```
struct ArrayType {
1:  DataType & element_data_type,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `element_type`

```
1:  i32 dimension,
2:  ElementType element_type,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `embedding_data`

```
1: ColumnExpr  column_expr,
2: EmbeddingData embedding_data,
3: ElementType embedding_data_type,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `embedding_data_type`

```
2: EmbeddingData embedding_data,
3: ElementType embedding_data_type,
4: KnnDistanceType distance_type,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `embedding_type`

```
2:  VarcharType varchar_type,
3:  EmbeddingType embedding_type,
4:  SparseType sparse_type,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `enum`

```

enum LogicType{
Boolean,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `error_code`

```
struct CommonResponse {
1:  i64 error_code,
2:  string error_msg,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `error_msg`

```
1:  i64 error_code,
2:  string error_msg,
3:  i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `explain_type`

```
12:  optional list<OrderByExpr> order_by_list = [],
13:  ExplainType explain_type,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `export_option`

```
4:  string file_name,
5:  ExportOption export_option,
6:  i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `expr`

```
union ParsedExprType {
1: ConstantExpr & constant_expr,
2: ColumnExpr & column_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `extra_file_count`

```
6: string path,
7: i64 extra_file_count,
8: string extra_file_names,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `extra_file_names`

```
7: i64 extra_file_count,
8: string extra_file_names,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `extra_options`

```
4: EmbeddingData embedding_data,
5: string extra_options,
6: optional ParsedExpr filter_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `extra_result`

```
4: list<ColumnField> column_fields = [];
5: string extra_result;
}
```

[↑ Back to docs](infinity_thrift_docs.md)


## F

### `FVECS`

```
JSONL,
FVECS,
CSR,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Field`

```

struct Field {
1: list<string> column_names = [],
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Float`

```
Decimal,
Float,
Double,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Float16`

```
Double,
Float16,
BFloat16,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Flush`

```

struct FlushRequest {
1: i64 session_id
```

[↑ Back to docs](infinity_thrift_docs.md)

### `FlushRequest`

```

struct FlushRequest {
1: i64 session_id
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Fragment`

```
Pipeline,
Fragment,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `FullText`

```
Hnsw,
FullText,
BMP,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `FunctionExpr`

```
2: ColumnExpr & column_expr,
3: FunctionExpr & function_expr,
4: BetweenExpr & between_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `FusionExpr`

```
8: MatchExpr  & match_expr,
9: FusionExpr & fusion_expr,
10: SearchExpr & search_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `f16_array_value`

```
8: list<double> f64_array_value,
9: list<double> f16_array_value,
10: list<double> bf16_array_value,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `f32_array_value`

```
6: list<i64> i64_array_value,
7: list<double> f32_array_value,
8: list<double> f64_array_value,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `f64_array_value`

```
7: list<double> f32_array_value,
8: list<double> f64_array_value,
9: list<double> f16_array_value,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `f64_tensor_array_value`

```
10: optional list<list<list<i64>>> i64_tensor_array_value,
11: optional list<list<list<double>>> f64_tensor_array_value,
12: optional list<i64> i64_ar...
```

[↑ Back to docs](infinity_thrift_docs.md)

### `f64_tensor_value`

```
8: optional list<list<i64>> i64_tensor_value,
9: optional list<list<double>> f64_tensor_value,
10: optional list<list<list<i64>>> i64_tensor_array_val...
```

[↑ Back to docs](infinity_thrift_docs.md)

### `f64_value`

```
3: optional i64 i64_value,
4: optional double f64_value,
5: optional string str_value,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `fields`

```
struct MatchExpr {
	1: string fields,
	2: string matching_text,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `file_name`

```
2:  string table_name,
3:  string file_name,
4:  ImportOption import_option,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `filter_expr`

```
6: list<InitParameter> opt_params = [],
7: optional ParsedExpr filter_expr,
8: optional FunctionExpr query_embedding_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `flush_type`

```
1: i64 session_id
2: string flush_type,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `function_expr`

```
2: ColumnExpr & column_expr,
3: FunctionExpr & function_expr,
4: BetweenExpr & between_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `function_name`

```
struct FunctionExpr {
1: string function_name,
2: list<ParsedExpr> arguments,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `fusion_expr`

```
8: MatchExpr  & match_expr,
9: FusionExpr & fusion_expr,
10: SearchExpr & search_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `fusion_exprs`

```
	1: optional list<GenericMatchExpr> match_exprs,
	2: optional list<FusionExpr> fusion_exprs,
}
```

[↑ Back to docs](infinity_thrift_docs.md)


## G

### `GenericMatchExpr`

```

union GenericMatchExpr {
	1: KnnExpr & match_vector_expr;
```

[↑ Back to docs](infinity_thrift_docs.md)

### `GetDatabase`

```

struct GetDatabaseRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `GetDatabaseRequest`

```

struct GetDatabaseRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `GetTable`

```

struct GetTableRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `GetTableRequest`

```

struct GetTableRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `github`

```

// https://github.com/apache/thrift/blob/master/test/Recursive.thrift

```

[↑ Back to docs](infinity_thrift_docs.md)

### `group_by_list`

```
7:  optional ParsedExpr where_expr,
8:  optional list<ParsedExpr> group_by_list = [],
9:  optional ParsedExpr having_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)


## H

### `Hamming`

```
InnerProduct,
Hamming,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Hnsw`

```
IVF,
Hnsw,
FullText,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `HugeInt`

```
BigInt,
HugeInt,
Decimal,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `has_header`

```
1:  string delimiter,
2:  bool has_header,
3:  CopyFileType copy_file_type,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `having_expr`

```
8:  optional list<ParsedExpr> group_by_list = [],
9:  optional ParsedExpr having_expr,
10:  optional ParsedExpr limit_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `highlight_list`

```
4:  list<ParsedExpr> select_list = [],
5:  optional list<ParsedExpr> highlight_list = [],
6:  optional SearchExpr search_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `https`

```

// https://github.com/apache/thrift/blob/master/test/Recursive.thrift

```

[↑ Back to docs](infinity_thrift_docs.md)


## I

### `IVF`

```
enum IndexType {
IVF,
Hnsw,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Ignore`

```
enum CreateConflict {
Ignore,
Error,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Import`

```

struct ImportOption {
1:  string delimiter,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ImportOption`

```

struct ImportOption {
1:  string delimiter,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ImportRequest`

```

struct ImportRequest{
1:  string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `InExpr`

```
10: SearchExpr & search_expr,
11 : InExpr & in_expr,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `IndexInfo`

```

struct IndexInfo {
1: string column_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `IndexType`

```

enum IndexType {
IVF,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `InfinityService`

```
// Service
service InfinityService {
CommonResponse Connect(1:ConnectRequest request),
```

[↑ Back to docs](infinity_thrift_docs.md)

### `InitParameter`

```

struct InitParameter {
1: string param_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `InnerProduct`

```
Cosine,
InnerProduct,
Hamming,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Insert`

```

struct InsertRequest {
1:  string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `InsertRequest`

```

struct InsertRequest {
1:  string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Int64`

```
ElementInt32,
ElementInt64,
ElementFloat32,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Integer`

```
SmallInt,
Integer,
BigInt,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `IntegerArray`

```
Null,
IntegerArray,
DoubleArray,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `IntegerTensor`

```
DoubleArray,
IntegerTensor,
DoubleTensor,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `IntegerTensorArray`

```
DoubleTensor,
IntegerTensorArray,
DoubleTensorArray,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Interval`

```
Timestamp,
Interval,
Array,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Inteval`

```
Time,
Inteval,
DateTime,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Invalid`

```
Array,
Invalid
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `i16`

```
1: list<bool> bool_array_value,
2: list<i16> u8_array_value,
3: list<i16> i8_array_value,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `i16_array_value`

```
3: list<i16> i8_array_value,
4: list<i16> i16_array_value,
5: list<i32> i32_array_value,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `i32`

```
struct EmbeddingType {
1:  i32 dimension,
2:  ElementType element_type,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `i32_array_value`

```
4: list<i16> i16_array_value,
5: list<i32> i32_array_value,
6: list<i64> i64_array_value,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `i64`

```
struct SparseType {
1:  i64 dimension,
2:  ElementType element_type,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `i64_array_idx`

```
11: optional list<list<list<double>>> f64_tensor_array_value,
12: optional list<i64> i64_array_idx,
13: optional list<ConstantExpr> curly_brackets_arr...
```

[↑ Back to docs](infinity_thrift_docs.md)

### `i64_array_value`

```
5: list<i32> i32_array_value,
6: list<i64> i64_array_value,
7: list<double> f32_array_value,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `i64_tensor_array_value`

```
9: optional list<list<double>> f64_tensor_value,
10: optional list<list<list<i64>>> i64_tensor_array_value,
11: optional list<list<list<double>>> f64_...
```

[↑ Back to docs](infinity_thrift_docs.md)

### `i64_tensor_value`

```
7: optional list<double> f64_array_value,
8: optional list<list<i64>> i64_tensor_value,
9: optional list<list<double>> f64_tensor_value,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `i64_value`

```
2: optional bool bool_value,
3: optional i64 i64_value,
4: optional double f64_value,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `i8_array_value`

```
2: list<i16> u8_array_value,
3: list<i16> i8_array_value,
4: list<i16> i16_array_value,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `import_option`

```
3:  string file_name,
4:  ImportOption import_option,
5:  i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `in_expr`

```
10: SearchExpr & search_expr,
11 : InExpr & in_expr,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `in_type`

```
2: list<ParsedExpr> arguments,
3: bool in_type,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `index_column_ids`

```
8: string index_column_names,
9: string index_column_ids,
10: string other_parameters,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `index_column_names`

```
7: string index_type,
8: string index_column_names,
9: string index_column_ids,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `index_comment`

```
3: string index_name,
4: string index_comment,
5: IndexInfo index_info,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `index_info`

```
4: string index_comment,
5: IndexInfo index_info,
6: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `index_name`

```
struct AlterIndexOptions {
1:  string index_name,
2:  list<InitParameter> opt_params = []
```

[↑ Back to docs](infinity_thrift_docs.md)

### `index_names`

```
2: string error_msg,
3: list<string> index_names = [],
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `index_param_list`

```
2: IndexType index_type,
3: list<InitParameter> index_param_list = [],
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `index_type`

```
2:  ElementType element_type,
3:  ElementType index_type,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `infinity_thrift_rpc`

```
namespace py infinity_thrift_rpc
namespace cpp infinity_thrift_rpc
```

[↑ Back to docs](infinity_thrift_docs.md)

### `int_value`

```
1: string string_value,
2: i64 int_value,
3: bool bool_value,
```

[↑ Back to docs](infinity_thrift_docs.md)


## J

### `JSON`

```
CSV,
JSON,
JSONL,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `JSONL`

```
JSON,
JSONL,
FVECS,
```

[↑ Back to docs](infinity_thrift_docs.md)


## K

### `KnnDistanceType`

```

enum KnnDistanceType{
L2,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `KnnExpr`

```
4: BetweenExpr & between_expr,
5: KnnExpr  & knn_expr,
6: MatchSparseExpr & match_sparse_expr;
```

[↑ Back to docs](infinity_thrift_docs.md)

### `key`

```
struct Property {
1:  string key,
2:  string value
```

[↑ Back to docs](infinity_thrift_docs.md)

### `knn_expr`

```
4: BetweenExpr & between_expr,
5: KnnExpr  & knn_expr,
6: MatchSparseExpr & match_sparse_expr;
```

[↑ Back to docs](infinity_thrift_docs.md)


## L

### `ListDatabase`

```

struct ListDatabaseRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ListDatabaseRequest`

```

struct ListDatabaseRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ListDatabaseResponse`

```

struct ListDatabaseResponse {
1: i64 error_code,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ListIndex`

```

struct ListIndexRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ListIndexRequest`

```

struct ListIndexRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ListIndexResponse`

```

struct ListIndexResponse {
1: i64 error_code,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ListSnapshots`

```

struct ListSnapshotsRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ListSnapshotsRequest`

```

struct ListSnapshotsRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ListSnapshotsResponse`

```

struct ListSnapshotsResponse {
1: i64 error_code,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ListTable`

```

struct ListTableRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ListTableRequest`

```

struct ListTableRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ListTableResponse`

```

struct ListTableResponse {
1: i64 error_code,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `LiteralType`

```

enum LiteralType {
Boolean,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `LogicType`

```

enum LogicType{
Boolean,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `left_operand`

```
struct InExpr {
1: ParsedExpr left_operand,
2: list<ParsedExpr> arguments,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `limit`

```
struct ImportOption {
1:  string delimiter,
2:  bool has_header,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `limit_expr`

```
9:  optional ParsedExpr having_expr,
10:  optional ParsedExpr limit_expr,
11:  optional ParsedExpr offset_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `list`

```
1:  CreateConflict conflict_type,
2:  list<Property> properties = [],
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `literal_type`

```
struct ConstantExpr {
1: LiteralType literal_type,
2: optional bool bool_value,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `logic_type`

```
struct DataType {
1:  LogicType logic_type,
2:  PhysicalType physical_type,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `lower_bound`

```
2: ParsedExpr upper_bound,
3: ParsedExpr lower_bound,
}
```

[↑ Back to docs](infinity_thrift_docs.md)


## M

### `MatchExpr`

```
7: MatchTensorExpr & match_tensor_expr;
8: MatchExpr  & match_expr,
9: FusionExpr & fusion_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `MatchSparseExpr`

```
5: KnnExpr  & knn_expr,
6: MatchSparseExpr & match_sparse_expr;
7: MatchTensorExpr & match_tensor_expr;
```

[↑ Back to docs](infinity_thrift_docs.md)

### `MatchTensorExpr`

```
6: MatchSparseExpr & match_sparse_expr;
7: MatchTensorExpr & match_tensor_expr;
8: MatchExpr  & match_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `MultiVector`

```
Sparse,
MultiVector,
Date,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `master`

```

// https://github.com/apache/thrift/blob/master/test/Recursive.thrift

```

[↑ Back to docs](infinity_thrift_docs.md)

### `match_expr`

```
7: MatchTensorExpr & match_tensor_expr;
8: MatchExpr  & match_expr,
9: FusionExpr & fusion_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `match_exprs`

```
struct SearchExpr {
	1: optional list<GenericMatchExpr> match_exprs,
	2: optional list<FusionExpr> fusion_exprs,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `match_sparse_expr`

```
5: KnnExpr  & knn_expr,
6: MatchSparseExpr & match_sparse_expr;
7: MatchTensorExpr & match_tensor_expr;
```

[↑ Back to docs](infinity_thrift_docs.md)

### `match_tensor_expr`

```
6: MatchSparseExpr & match_sparse_expr;
7: MatchTensorExpr & match_tensor_expr;
8: MatchExpr  & match_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `match_text_expr`

```
	3: MatchTensorExpr & match_tensor_expr;
	4: MatchExpr & match_text_expr;
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `match_vector_expr`

```
union GenericMatchExpr {
	1: KnnExpr & match_vector_expr;
	2: MatchSparseExpr & match_sparse_expr;
```

[↑ Back to docs](infinity_thrift_docs.md)

### `matching_text`

```
	1: string fields,
	2: string matching_text,
	3: string options_text,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `method`

```
struct MatchTensorExpr {
1: string search_method,
2: ColumnExpr column_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `metric_type`

```
2: ConstantExpr  query_sparse_expr,
3: string  metric_type,
4: i64  topn,
```

[↑ Back to docs](infinity_thrift_docs.md)


## N

### `NotNull`

```
PrimaryKey,
NotNull,
Null,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Null`

```
PrimaryKey,
NotNull,
Null,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `NumberType`

```

struct NumberType {}

```

[↑ Back to docs](infinity_thrift_docs.md)

### `name`

```
namespace py infinity_thrift_rpc
namespace cpp infinity_thrift_rpc
```

[↑ Back to docs](infinity_thrift_docs.md)

### `namespace`

```
namespace py infinity_thrift_rpc
namespace cpp infinity_thrift_rpc
```

[↑ Back to docs](infinity_thrift_docs.md)

### `new_table_name`

```
2:  string table_name,
3:  string new_table_name,
4:  i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `node_role`

```
2: string error_msg,
3: string node_role,
4: string server_status
```

[↑ Back to docs](infinity_thrift_docs.md)

### `number_type`

```
union PhysicalType {
1:  NumberType number_type,
2:  VarcharType varchar_type,
```

[↑ Back to docs](infinity_thrift_docs.md)


## O

### `Opt`

```

struct CreateOption {
1:  CreateConflict conflict_type,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Optimize`

```

struct OptimizeRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `OptimizeRequest`

```

struct OptimizeRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `OrderByExpr`

```

struct OrderByExpr {
1: ParsedExpr expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `offset`

```
3:  CopyFileType copy_file_type,
4:  i64 offset,
5:  i64 limit,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `offset_expr`

```
10:  optional ParsedExpr limit_expr,
11:  optional ParsedExpr offset_expr,
12:  optional list<OrderByExpr> order_by_list = [],
```

[↑ Back to docs](infinity_thrift_docs.md)

### `opt_params`

```
5: i64 topn,
6: list<InitParameter> opt_params = [],
7: optional ParsedExpr filter_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `optional`

```
1: LiteralType literal_type,
2: optional bool bool_value,
3: optional i64 i64_value,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `optional_match_tensor_expr`

```
	2: string options_text,
	3: optional MatchTensorExpr optional_match_tensor_expr,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `options_text`

```
	2: string matching_text,
	3: string options_text,
    4: optional ParsedExpr filter_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `order_by_list`

```
11:  optional ParsedExpr offset_expr,
12:  optional list<OrderByExpr> order_by_list = [],
13:  ExplainType explain_type,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `other_parameters`

```
9: string index_column_ids,
10: string other_parameters,
11: string store_dir,
```

[↑ Back to docs](infinity_thrift_docs.md)


## P

### `ParsedExpr`

```

union ParsedExprType {
1: ConstantExpr & constant_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ParsedExprType`

```

union ParsedExprType {
1: ConstantExpr & constant_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Physical`

```

union PhysicalType {
1:  NumberType number_type,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `PhysicalType`

```

union PhysicalType {
1:  NumberType number_type,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Pipeline`

```
Physical,
Pipeline,
Fragment,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `PrimaryKey`

```
enum Constraint {
PrimaryKey,
NotNull,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Property`

```

struct Property {
1:  string key,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `param_name`

```
struct InitParameter {
1: string param_name,
2: string param_value,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `param_value`

```
1: string param_name,
2: string param_value,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `parse_exprs`

```
1: list<string> column_names = [],
2: list<ParsedExpr> parse_exprs = [],
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `path`

```
4: string status,
5: string path,
6: string size,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `physical_type`

```
1:  LogicType logic_type,
2:  PhysicalType physical_type,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `properties`

```
1:  CreateConflict conflict_type,
2:  list<Property> properties = [],
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `py`

```
namespace py infinity_thrift_rpc
namespace cpp infinity_thrift_rpc
```

[↑ Back to docs](infinity_thrift_docs.md)


## Q

### `query_embedding_expr`

```
7: optional ParsedExpr filter_expr,
8: optional FunctionExpr query_embedding_expr,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `query_sparse_expr`

```
1: ColumnExpr  column_expr,
2: ConstantExpr  query_sparse_expr,
3: string  metric_type,
```

[↑ Back to docs](infinity_thrift_docs.md)


## R

### `Recursive`

```

// https://github.com/apache/thrift/blob/master/test/Recursive.thrift

```

[↑ Back to docs](infinity_thrift_docs.md)

### `RenameTable`

```

struct RenameTableRequest {
1:  string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `RenameTableRequest`

```

struct RenameTableRequest {
1:  string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Replace`

```
Error,
Replace,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `RestoreSnapshot`

```

struct RestoreSnapshotRequest {
1: i64 session_id
```

[↑ Back to docs](infinity_thrift_docs.md)

### `RestoreSnapshotRequest`

```

struct RestoreSnapshotRequest {
1: i64 session_id
```

[↑ Back to docs](infinity_thrift_docs.md)

### `request`

```
service InfinityService {
CommonResponse Connect(1:ConnectRequest request),
CommonResponse Disconnect(1:CommonRequest request),
```

[↑ Back to docs](infinity_thrift_docs.md)

### `room`

```
9: i64 row_count,
10: i64 room,
11: i64 column_count,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `row_capacity`

```
7: i64 block_count,
8: i64 row_capacity,
9: i64 row_count,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `row_count`

```
7: i64 segment_count,
8: i64 row_count,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `row_limit`

```
5:  i64 limit,
6:  i64 row_limit,
}
```

[↑ Back to docs](infinity_thrift_docs.md)


## S

### `SearchExpr`

```
9: FusionExpr & fusion_expr,
10: SearchExpr & search_expr,
11 : InExpr & in_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Secondary`

```
BMP,
Secondary,
EMVB,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Select`

```

struct SelectRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `SelectRequest`

```

struct SelectRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `SelectResponse`

```

struct SelectResponse {
1: i64 error_code,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Service`

```

// Service
service InfinityService {
```

[↑ Back to docs](infinity_thrift_docs.md)

### `SetConfig`

```

struct SetConfigRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `SetConfigRequest`

```

struct SetConfigRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowBlock`

```

struct ShowBlocksRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowBlockColumn`

```

struct ShowBlockColumnRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowBlockColumnRequest`

```

struct ShowBlockColumnRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowBlockColumnResponse`

```

struct ShowBlockColumnResponse {
1: i64 error_code,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowBlockRequest`

```

struct ShowBlockRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowBlockResponse`

```

struct ShowBlockResponse {
1: i64 error_code,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowBlocks`

```

struct ShowBlocksRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowBlocksRequest`

```

struct ShowBlocksRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowColumns`

```

struct ShowColumnsRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowColumnsRequest`

```

struct ShowColumnsRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowConfig`

```

struct ShowConfigRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowConfigRequest`

```

struct ShowConfigRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowConfigResponse`

```

struct ShowConfigResponse {
1: i64 error_code,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowCurrentNode`

```

struct ShowCurrentNodeRequest {
1: i64 session_id
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowCurrentNodeRequest`

```

struct ShowCurrentNodeRequest {
1: i64 session_id
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowCurrentNodeResponse`

```

struct ShowCurrentNodeResponse {
1: i64 error_code,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowDatabase`

```

struct ShowDatabaseRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowDatabaseRequest`

```

struct ShowDatabaseRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowDatabaseResponse`

```

struct ShowDatabaseResponse {
1: i64 error_code,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowIndex`

```

struct ShowIndexRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowIndexRequest`

```

struct ShowIndexRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowIndexResponse`

```

struct ShowIndexResponse {
1: i64 error_code,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowSegment`

```

struct ShowSegmentsRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowSegmentRequest`

```

struct ShowSegmentRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowSegmentResponse`

```

struct ShowSegmentResponse {
1: i64 error_code,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowSegments`

```

struct ShowSegmentsRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowSegmentsRequest`

```

struct ShowSegmentsRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowSnapshot`

```

struct ShowSnapshotRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowSnapshotRequest`

```

struct ShowSnapshotRequest {
1: i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowSnapshotResponse`

```

struct ShowSnapshotResponse {
1: i64 error_code,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowTable`

```

struct ShowTableRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowTableRequest`

```

struct ShowTableRequest {
1: string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `ShowTableResponse`

```

struct ShowTableResponse {
1: i64 error_code,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `SmallInt`

```
TinyInt,
SmallInt,
Integer,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `SnapshotInfo`

```

struct SnapshotInfo {
1:  string name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Sparse`

```
TensorArray,
Sparse,
MultiVector,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `SparseDoubleArray`

```
SparseIntegerArray,
SparseDoubleArray,
Date,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `SparseIntegerArray`

```
DoubleTensorArray,
SparseIntegerArray,
SparseDoubleArray,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `SparseType`

```

struct SparseType {
1:  i64 dimension,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `String`

```
Double,
String,
Int64,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `scope`

```
2: string snapshot_name,
3: string scope,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `search_expr`

```
9: FusionExpr & fusion_expr,
10: SearchExpr & search_expr,
11 : InExpr & in_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `search_method`

```
struct MatchTensorExpr {
1: string search_method,
2: ColumnExpr column_expr,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `segment_count`

```
6: i64 column_count,
7: i64 segment_count,
8: i64 row_count,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `segment_id`

```
3: string table_name,
4: i64 segment_id,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `segment_index_count`

```
11: string store_dir,
12: string segment_index_count,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `select_list`

```
3:  string table_name,
4:  list<ParsedExpr> select_list = [],
5:  optional list<ParsedExpr> highlight_list = [],
```

[↑ Back to docs](infinity_thrift_docs.md)

### `server_status`

```
3: string node_role,
4: string server_status
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `service`

```
// Service
service InfinityService {
CommonResponse Connect(1:ConnectRequest request),
```

[↑ Back to docs](infinity_thrift_docs.md)

### `session_id`

```
struct CommonRequest {
1:  i64 session_id,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `size`

```
5: string path,
6: string size,
7: i64 block_count,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `snapshot`

```
3: string table_name,
4: string snapshot_name,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `snapshot_name`

```
3: string table_name,
4: string snapshot_name,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `snapshots`

```
2: string error_msg,
3: list<SnapshotInfo> snapshots = [],
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `sparse_type`

```
3:  EmbeddingType embedding_type,
4:  SparseType sparse_type,
5:  ArrayType array_type,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `star`

```
1: list<string> column_name = [],
2: bool star,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `status`

```
3: i64 segment_id,
4: string status,
5: string path,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `store_dir`

```
3: string database_name,
4: string store_dir,
5: i64 table_count,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `str_value`

```
4: optional double f64_value,
5: optional string str_value,
6: optional list<i64> i64_array_value,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `string`

```
struct Property {
1:  string key,
2:  string value
```

[↑ Back to docs](infinity_thrift_docs.md)

### `string_value`

```
union ConfigValue {
1: string string_value,
2: i64 int_value,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `struct`

```

struct Property {
1:  string key,
```

[↑ Back to docs](infinity_thrift_docs.md)


## T

### `Tensor`

```
Embedding,
Tensor,
TensorArray,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `TensorArray`

```
Tensor,
TensorArray,
Sparse,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Time`

```
Date,
Time,
DateTime,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Timestamp`

```
DateTime,
Timestamp,
Interval,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `TinyInt`

```
Boolean,
TinyInt,
SmallInt,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `table_count`

```
4: string store_dir,
5: i64 table_count,
6: string comment
```

[↑ Back to docs](infinity_thrift_docs.md)

### `table_name`

```
2: string error_msg,
3: list<string> table_names = [],
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `table_names`

```
2: string error_msg,
3: list<string> table_names = [],
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `test`

```

// https://github.com/apache/thrift/blob/master/test/Recursive.thrift

```

[↑ Back to docs](infinity_thrift_docs.md)

### `test_command_content`

```
2: string command_type,
3: string test_command_content
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `thrift`

```
namespace py infinity_thrift_rpc
namespace cpp infinity_thrift_rpc
```

[↑ Back to docs](infinity_thrift_docs.md)

### `time`

```
2:  string scope,
3:  string time,
4:  i64 commit,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `topn`

```
4: KnnDistanceType distance_type,
5: i64 topn,
6: list<InitParameter> opt_params = [],
```

[↑ Back to docs](infinity_thrift_docs.md)

### `total_hits_count`

```
12: optional list<OrderByExpr> order_by_list = [],
13: optional bool total_hits_count,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `type`

```
struct CreateOption {
1:  CreateConflict conflict_type,
2:  list<Property> properties = [],
```

[↑ Back to docs](infinity_thrift_docs.md)


## U

### `UnOpt`

```
Ast,
UnOpt,
Opt,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Unique`

```
Null,
Unique,
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `Update`

```

struct UpdateExpr {
1: string column_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `UpdateExpr`

```

struct UpdateExpr {
1: string column_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `UpdateRequest`

```

struct UpdateRequest {
1:  string db_name,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `u8_array_value`

```
1: list<bool> bool_array_value,
2: list<i16> u8_array_value,
3: list<i16> i8_array_value,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `union`

```

union PhysicalType {
1:  NumberType number_type,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `update_expr_array`

```
3:  ParsedExpr where_expr,
4:  list<UpdateExpr> update_expr_array = [],
5:  i64 session_id,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `upper_bound`

```
1: ParsedExpr value,
2: ParsedExpr upper_bound,
3: ParsedExpr lower_bound,
```

[↑ Back to docs](infinity_thrift_docs.md)


## V

### `Varchar`

```
BFloat16,
Varchar,
Embedding,
```

[↑ Back to docs](infinity_thrift_docs.md)

### `VarcharType`

```

struct VarcharType {}

```

[↑ Back to docs](infinity_thrift_docs.md)

### `value`

```
1:  string key,
2:  string value
}
```

[↑ Back to docs](infinity_thrift_docs.md)

### `varchar_type`

```
1:  NumberType number_type,
2:  VarcharType varchar_type,
3:  EmbeddingType embedding_type,
```

[↑ Back to docs](infinity_thrift_docs.md)


## W

### `where_expr`

```
6:  optional SearchExpr search_expr,
7:  optional ParsedExpr where_expr,
8:  optional list<ParsedExpr> group_by_list = [],
```

[↑ Back to docs](infinity_thrift_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
