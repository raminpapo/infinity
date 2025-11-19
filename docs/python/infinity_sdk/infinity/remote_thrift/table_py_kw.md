# Keywords Index: table.py

**Source:** `python/infinity_sdk/infinity/remote_thrift/table.py`
**Total Keywords:** 349

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](table_py_docs.md)

### `All`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](table_py_docs.md)

### `AlterIndexOptions`

```
    def alter_index(self, index_name: str, opt_params: dict[str, str]):
        opt_options = ttypes.AlterIndexOptions()
        opt_options.index_nam...
```

[↑ Back to docs](table_py_docs.md)

### `Any`

```
import inspect
from typing import Optional, Union, List, Any

```

[↑ Back to docs](table_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_py_docs.md)

### `Argument`

```
                if param.annotation is not param.empty and not isinstance(arg, param.annotation):
                    raise TypeError(f"TypeError: Arg...
```

[↑ Back to docs](table_py_docs.md)

### `Asc`

```
                                        "order_by_expr_list must be a list of [column_name, sort_type]")
            if order_by_expr[1] not in [SortT...
```

[↑ Back to docs](table_py_docs.md)

### `add_columns`

```

    def add_columns(self, column_defs: dict):
        column_defs_list = []
```

[↑ Back to docs](table_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_py_docs.md)

### `alter_index`

```

    def alter_index(self, index_name: str, opt_params: dict[str, str]):
        opt_options = ttypes.AlterIndexOptions()
```

[↑ Back to docs](table_py_docs.md)

### `alter_index_opt`

```
        opt_options.opt_params = [ttypes.InitParameter(k, v) for k, v in opt_params.items()]
        return self._conn.alter_index(db_name=self._db_na...
```

[↑ Back to docs](table_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](table_py_docs.md)

### `annotation`

```
            for arg, param in zip(args, params.values()):
                if param.annotation is not param.empty and not isinstance(arg, param.annotat...
```

[↑ Back to docs](table_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](table_py_docs.md)

### `append`

```
            for column_name, value in row.items():
                column_names.append(column_name)

```

[↑ Back to docs](table_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_py_docs.md)

### `arg`

```
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            sig = inspect.signature(func)
```

[↑ Back to docs](table_py_docs.md)

### `args`

```
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            sig = inspect.signature(func)
```

[↑ Back to docs](table_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](table_py_docs.md)

### `BVECS`

```
                    elif file_type == 'bvecs':
                        options.copy_file_type = ttypes.CopyFileType.BVECS
                    else:
```

[↑ Back to docs](table_py_docs.md)

### `Boolean`

```
                        raise InfinityException(ErrorCode.IMPORT_FILE_FORMAT_ERROR,
                                                "Boolean value is ...
```

[↑ Back to docs](table_py_docs.md)

### `block_id`

```

    def show_block(self, segment_id: int, block_id: int):
        res = self._conn.show_block(db_name=self._db_name, table_name=self._table_name, seg...
```

[↑ Back to docs](table_py_docs.md)

### `bool`

```
                elif key == 'header':
                    if isinstance(v, bool):
                        options.has_header = v
```

[↑ Back to docs](table_py_docs.md)

### `build_result`

```
from infinity.remote_thrift.query_builder import Query, InfinityThriftQueryBuilder, ExplainQuery
from infinity.remote_thrift.types import build_result...
```

[↑ Back to docs](table_py_docs.md)

### `bvecs`

```
                        options.copy_file_type = ttypes.CopyFileType.CSR
                    elif file_type == 'bvecs':
                        option...
```

[↑ Back to docs](table_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](table_py_docs.md)

### `CSR`

```
                    elif file_type == 'csr':
                        options.copy_file_type = ttypes.CopyFileType.CSR
                    elif file_ty...
```

[↑ Back to docs](table_py_docs.md)

### `CSV`

```
        options.delimiter = ','
        options.copy_file_type = ttypes.CopyFileType.CSV
        if import_options != None:
```

[↑ Back to docs](table_py_docs.md)

### `Check`

```

                # Check if value is FDE object
                from infinity.common import FDE
```

[↑ Back to docs](table_py_docs.md)

### `Column`

```
        for index, (column_name, column_info) in enumerate(column_defs.items()):
            check_valid_name(column_name, "Column")
            get_o...
```

[↑ Back to docs](table_py_docs.md)

### `ConflictType`

```
from infinity.table import ExplainType
from infinity.common import ConflictType, DEFAULT_MATCH_VECTOR_TOPN, SortType
from infinity.utils import deprec...
```

[↑ Back to docs](table_py_docs.md)

### `CopyFileType`

```
        options.delimiter = ','
        options.copy_file_type = ttypes.CopyFileType.CSV
        if import_options != None:
```

[↑ Back to docs](table_py_docs.md)

### `Copyright`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](table_py_docs.md)

### `Create`

```

        create_index_conflict: ttypes.CreateConflict
        if conflict_type == ConflictType.Error:
```

[↑ Back to docs](table_py_docs.md)

### `CreateConflict`

```

        create_index_conflict: ttypes.CreateConflict
        if conflict_type == ConflictType.Error:
```

[↑ Back to docs](table_py_docs.md)

### `case`

```
        match cond:
            case None:
                where_expr = None
```

[↑ Back to docs](table_py_docs.md)

### `check_valid_name`

```
    select_res_to_polars,
    check_valid_name,
    get_remote_constant_expr_from_python_value,
```

[↑ Back to docs](table_py_docs.md)

### `class`

```

class RemoteTable():

```

[↑ Back to docs](table_py_docs.md)

### `column`

```

    def show_columns(self):
        res = self._conn.show_columns(db_name=self._db_name, table_name=self._table_name)
```

[↑ Back to docs](table_py_docs.md)

### `column_defs`

```

    def add_columns(self, column_defs: dict):
        column_defs_list = []
```

[↑ Back to docs](table_py_docs.md)

### `column_defs_list`

```
    def add_columns(self, column_defs: dict):
        column_defs_list = []
        for index, (column_name, column_info) in enumerate(column_defs.ite...
```

[↑ Back to docs](table_py_docs.md)

### `column_id`

```

    def show_block_column(self, segment_id: int, block_id: int, column_id: int):
        res = self._conn.show_block_column(db_name=self._db_name, ta...
```

[↑ Back to docs](table_py_docs.md)

### `column_info`

```
        column_defs_list = []
        for index, (column_name, column_info) in enumerate(column_defs.items()):
            check_valid_name(column_nam...
```

[↑ Back to docs](table_py_docs.md)

### `column_name`

```
        for row in data:
            column_names = []
            parse_exprs = []
```

[↑ Back to docs](table_py_docs.md)

### `column_names`

```
        for row in data:
            column_names = []
            parse_exprs = []
```

[↑ Back to docs](table_py_docs.md)

### `columns`

```

    def show_columns(self):
        res = self._conn.show_columns(db_name=self._db_name, table_name=self._table_name)
```

[↑ Back to docs](table_py_docs.md)

### `common`

```
import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.common import INSERT_DATA, VEC, InfinityException, SparseVector
from ...
```

[↑ Back to docs](table_py_docs.md)

### `compact`

```

    def compact(self):
        return self._conn.compact(db_name=self._db_name, table_name=self._table_name)
```

[↑ Back to docs](table_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](table_py_docs.md)

### `cond`

```

from sqlglot import condition

```

[↑ Back to docs](table_py_docs.md)

### `condition`

```

from sqlglot import condition

```

[↑ Back to docs](table_py_docs.md)

### `conflict`

```
    def create_index(self, index_name: str, index_info: IndexInfo,
                     conflict_type: ConflictType = ConflictType.Error, index_commen...
```

[↑ Back to docs](table_py_docs.md)

### `conflict_type`

```
    def create_index(self, index_name: str, index_info: IndexInfo,
                     conflict_type: ConflictType = ConflictType.Error, index_commen...
```

[↑ Back to docs](table_py_docs.md)

### `conn`

```

    def __init__(self, conn, db_name, table_name):
        self._conn = conn
```

[↑ Back to docs](table_py_docs.md)

### `constant`

```
    check_valid_name,
    get_remote_constant_expr_from_python_value,
    get_remote_function_expr_from_fde,
```

[↑ Back to docs](table_py_docs.md)

### `constant_expr`

```
    check_valid_name,
    get_remote_constant_expr_from_python_value,
    get_remote_function_expr_from_fde,
```

[↑ Back to docs](table_py_docs.md)

### `constant_expression`

```
                    # Create constant expression for regular values
                    constant_expression = get_remote_constant_expr_from_python_val...
```

[↑ Back to docs](table_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](table_py_docs.md)

### `copy_file_type`

```
        options.delimiter = ','
        options.copy_file_type = ttypes.CopyFileType.CSV
        if import_options != None:
```

[↑ Back to docs](table_py_docs.md)

### `create_index`

```
    @name_validity_check("index_name", "Index")
    def create_index(self, index_name: str, index_info: IndexInfo,
                     conflict_type:...
```

[↑ Back to docs](table_py_docs.md)

### `create_index_conflict`

```

        create_index_conflict: ttypes.CreateConflict
        if conflict_type == ConflictType.Error:
```

[↑ Back to docs](table_py_docs.md)

### `csr`

```
                        options.copy_file_type = ttypes.CopyFileType.FVECS
                    elif file_type == 'csr':
                        option...
```

[↑ Back to docs](table_py_docs.md)

### `csv`

```
                    file_type = v.lower()
                    if file_type == 'csv':
                        options.copy_file_type = ttypes.CopyFileT...
```

[↑ Back to docs](table_py_docs.md)


## D

### `DEFAULT_MATCH_VECTOR_TOPN`

```
from infinity.table import ExplainType
from infinity.common import ConflictType, DEFAULT_MATCH_VECTOR_TOPN, SortType
from infinity.utils import deprec...
```

[↑ Back to docs](table_py_docs.md)

### `Desc`

```
                                        "order_by_expr_list must be a list of [column_name, sort_type]")
            if order_by_expr[1] not in [SortT...
```

[↑ Back to docs](table_py_docs.md)

### `DropConflict`

```
    def drop_index(self, index_name: str, conflict_type: ConflictType = ConflictType.Error):
        drop_index_conflict: ttypes.DropConflict
        ...
```

[↑ Back to docs](table_py_docs.md)

### `data`

```

    def insert(self, data: Union[INSERT_DATA, list[INSERT_DATA]]):
        # [{"c1": 1, "c2": 1.1}, {"c1": 2, "c2": 2.2}]
```

[↑ Back to docs](table_py_docs.md)

### `db_name`

```

    def __init__(self, conn, db_name, table_name):
        self._conn = conn
```

[↑ Back to docs](table_py_docs.md)

### `def`

```

    def __init__(self, conn, db_name, table_name):
        self._conn = conn
```

[↑ Back to docs](table_py_docs.md)

### `delete`

```

    def delete(self, cond: Optional[str] = None):
        match cond:
```

[↑ Back to docs](table_py_docs.md)

### `delimiter`

```
        options.has_header = False
        options.delimiter = ','
        options.copy_file_type = ttypes.CopyFileType.CSV
```

[↑ Back to docs](table_py_docs.md)

### `deprecated`

```
from infinity.common import ConflictType, DEFAULT_MATCH_VECTOR_TOPN, SortType
from infinity.utils import deprecated_api

```

[↑ Back to docs](table_py_docs.md)

### `deprecated_api`

```
from infinity.common import ConflictType, DEFAULT_MATCH_VECTOR_TOPN, SortType
from infinity.utils import deprecated_api

```

[↑ Back to docs](table_py_docs.md)

### `dict`

```

        if isinstance(data, dict):
            data = [data]
```

[↑ Back to docs](table_py_docs.md)

### `distance_type`

```

    def match_dense(self, vector_column_name: str, embedding_data: VEC, embedding_data_type: str, distance_type: str,
                    topn: int =...
```

[↑ Back to docs](table_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](table_py_docs.md)

### `drop_columns`

```

    def drop_columns(self, column_names: list[str] | str):
        if isinstance(column_names, str):
```

[↑ Back to docs](table_py_docs.md)

### `drop_index`

```
    @name_validity_check("index_name", "Index")
    def drop_index(self, index_name: str, conflict_type: ConflictType = ConflictType.Error):
        d...
```

[↑ Back to docs](table_py_docs.md)

### `drop_index_conflict`

```
    def drop_index(self, index_name: str, conflict_type: ConflictType = ConflictType.Error):
        drop_index_conflict: ttypes.DropConflict
        ...
```

[↑ Back to docs](table_py_docs.md)

### `dump_index`

```

    def dump_index(self, index_name: str):
        res = self._conn.dump_index(db_name=self._db_name, table_name=self._table_name, index_name=index_n...
```

[↑ Back to docs](table_py_docs.md)

### `dumps`

```

        return json.dumps(res)

```

[↑ Back to docs](table_py_docs.md)


## E

### `Error`

```
from infinity.common import INSERT_DATA, VEC, InfinityException, SparseVector
from infinity.errors import ErrorCode
from infinity.index import IndexIn...
```

[↑ Back to docs](table_py_docs.md)

### `ErrorCode`

```
from infinity.common import INSERT_DATA, VEC, InfinityException, SparseVector
from infinity.errors import ErrorCode
from infinity.index import IndexIn...
```

[↑ Back to docs](table_py_docs.md)

### `ExplainQuery`

```
from infinity.index import IndexInfo
from infinity.remote_thrift.query_builder import Query, InfinityThriftQueryBuilder, ExplainQuery
from infinity.re...
```

[↑ Back to docs](table_py_docs.md)

### `ExplainType`

```
)
from infinity.table import ExplainType
from infinity.common import ConflictType, DEFAULT_MATCH_VECTOR_TOPN, SortType
```

[↑ Back to docs](table_py_docs.md)

### `ExportOption`

```
    def export_data(self, file_path: str, export_options: {} = None, columns: [str] = None):
        options = ttypes.ExportOption()
        options.h...
```

[↑ Back to docs](table_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](table_py_docs.md)

### `elif`

```
            create_index_conflict = ttypes.CreateConflict.Error
        elif conflict_type == ConflictType.Ignore:
            create_index_conflict =...
```

[↑ Back to docs](table_py_docs.md)

### `else`

```
            return res
        else:
            raise InfinityException(res.error_code, res.error_msg)
```

[↑ Back to docs](table_py_docs.md)

### `embedding_data`

```

    def match_dense(self, vector_column_name: str, embedding_data: VEC, embedding_data_type: str, distance_type: str,
                    topn: int =...
```

[↑ Back to docs](table_py_docs.md)

### `embedding_data_type`

```

    def match_dense(self, vector_column_name: str, embedding_data: VEC, embedding_data_type: str, distance_type: str,
                    topn: int =...
```

[↑ Back to docs](table_py_docs.md)

### `empty`

```
            for arg, param in zip(args, params.values()):
                if param.annotation is not param.empty and not isinstance(arg, param.annotat...
```

[↑ Back to docs](table_py_docs.md)

### `enumerate`

```
        column_defs_list = []
        for index, (column_name, column_info) in enumerate(column_defs.items()):
            check_valid_name(column_nam...
```

[↑ Back to docs](table_py_docs.md)

### `error_code`

```
        res = self._conn.rename_table(db_name=self._db_name, table_name=self._table_name, new_table_name=new_table_name)
        if res.error_code == ...
```

[↑ Back to docs](table_py_docs.md)

### `error_msg`

```
        else:
            raise InfinityException(res.error_code, res.error_msg)

```

[↑ Back to docs](table_py_docs.md)

### `errors`

```
from infinity.common import INSERT_DATA, VEC, InfinityException, SparseVector
from infinity.errors import ErrorCode
from infinity.index import IndexIn...
```

[↑ Back to docs](table_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](table_py_docs.md)

### `execute`

```

    def _execute_query(self, query: Query) -> tuple[dict[str, list[Any]], dict[str, Any]]:

```

[↑ Back to docs](table_py_docs.md)

### `expected`

```
                        raise InfinityException(ErrorCode.IMPORT_FILE_FORMAT_ERROR,
                                                "Boolean value is ...
```

[↑ Back to docs](table_py_docs.md)

### `explain`

```

    def explain(self, explain_type: ExplainType = ExplainType.Physical):
        return self.query_builder.explain(explain_type)
```

[↑ Back to docs](table_py_docs.md)

### `explain_type`

```

    def explain(self, explain_type: ExplainType = ExplainType.Physical):
        return self.query_builder.explain(explain_type)
```

[↑ Back to docs](table_py_docs.md)

### `export`

```

    def export_data(self, file_path: str, export_options: {} = None, columns: [str] = None):
        options = ttypes.ExportOption()
```

[↑ Back to docs](table_py_docs.md)

### `export_data`

```

    def export_data(self, file_path: str, export_options: {} = None, columns: [str] = None):
        options = ttypes.ExportOption()
```

[↑ Back to docs](table_py_docs.md)

### `export_options`

```

    def export_data(self, file_path: str, export_options: {} = None, columns: [str] = None):
        options = ttypes.ExportOption()
```

[↑ Back to docs](table_py_docs.md)

### `expr_type`

```
                    function_expr = get_remote_function_expr_from_fde(value)
                    expr_type = ttypes.ParsedExprType(function_expr=funct...
```

[↑ Back to docs](table_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](table_py_docs.md)

### `expression`

```
    get_ordinary_info,
    parsed_expression_to_string,
    search_to_string
```

[↑ Back to docs](table_py_docs.md)

### `extra_option`

```
    @params_type_check
    def match_text(self, fields: str, matching_text: str, topn: int, extra_options: Optional[dict] = None):
        self.query_...
```

[↑ Back to docs](table_py_docs.md)

### `extra_options`

```
    @params_type_check
    def match_text(self, fields: str, matching_text: str, topn: int, extra_options: Optional[dict] = None):
        self.query_...
```

[↑ Back to docs](table_py_docs.md)


## F

### `FDE`

```

                # Check if value is FDE object
                from infinity.common import FDE
```

[↑ Back to docs](table_py_docs.md)

### `FVECS`

```
                    elif file_type == 'fvecs':
                        options.copy_file_type = ttypes.CopyFileType.FVECS
                    elif fil...
```

[↑ Back to docs](table_py_docs.md)

### `False`

```
        options = ttypes.ImportOption()
        options.has_header = False
        options.delimiter = ','
```

[↑ Back to docs](table_py_docs.md)

### `Field`

```
        table_name = self._table_name
        fields: list[ttypes.Field] = []

```

[↑ Back to docs](table_py_docs.md)

### `field`

```
        table_name = self._table_name
        fields: list[ttypes.Field] = []

```

[↑ Back to docs](table_py_docs.md)

### `fields`

```
        table_name = self._table_name
        fields: list[ttypes.Field] = []

```

[↑ Back to docs](table_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](table_py_docs.md)

### `file_name`

```
                                     table_name=self._table_name,
                                     file_name=file_path,
                          ...
```

[↑ Back to docs](table_py_docs.md)

### `file_path`

```

    def import_data(self, file_path: str, import_options: {} = None):
        options = ttypes.ImportOption()
```

[↑ Back to docs](table_py_docs.md)

### `file_type`

```
        options.delimiter = ','
        options.copy_file_type = ttypes.CopyFileType.CSV
        if import_options != None:
```

[↑ Back to docs](table_py_docs.md)

### `filter`

```

    def filter(self, filter: Optional[str]):
        self.query_builder.filter(filter)
```

[↑ Back to docs](table_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](table_py_docs.md)

### `from`

```
import inspect
from typing import Optional, Union, List, Any

```

[↑ Back to docs](table_py_docs.md)

### `func`

```
import json
import functools
import inspect
```

[↑ Back to docs](table_py_docs.md)

### `function`

```
    get_remote_constant_expr_from_python_value,
    get_remote_function_expr_from_fde,
    get_ordinary_info,
```

[↑ Back to docs](table_py_docs.md)

### `function_expr`

```
    get_remote_constant_expr_from_python_value,
    get_remote_function_expr_from_fde,
    get_ordinary_info,
```

[↑ Back to docs](table_py_docs.md)

### `functools`

```
import json
import functools
import inspect
```

[↑ Back to docs](table_py_docs.md)

### `fusion`

```
    @params_type_check
    def fusion(self, method: str, topn: int, fusion_params: Optional[dict] = None):
        self.query_builder.fusion(method, t...
```

[↑ Back to docs](table_py_docs.md)

### `fusion_params`

```
    @params_type_check
    def fusion(self, method: str, topn: int, fusion_params: Optional[dict] = None):
        self.query_builder.fusion(method, t...
```

[↑ Back to docs](table_py_docs.md)

### `fvecs`

```
                        options.copy_file_type = ttypes.CopyFileType.JSONL
                    elif file_type == 'fvecs':
                        opti...
```

[↑ Back to docs](table_py_docs.md)


## G

### `get_ordinary_info`

```
    get_remote_function_expr_from_fde,
    get_ordinary_info,
    parsed_expression_to_string,
```

[↑ Back to docs](table_py_docs.md)

### `get_remote_constant_expr_from_python_value`

```
    check_valid_name,
    get_remote_constant_expr_from_python_value,
    get_remote_function_expr_from_fde,
```

[↑ Back to docs](table_py_docs.md)

### `get_remote_function_expr_from_fde`

```
    get_remote_constant_expr_from_python_value,
    get_remote_function_expr_from_fde,
    get_ordinary_info,
```

[↑ Back to docs](table_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](table_py_docs.md)

### `group_by`

```

    def group_by(self, group_by_expr_list: Optional[List[str]] | Optional[str]):
        if group_by_expr_list is None:
```

[↑ Back to docs](table_py_docs.md)

### `group_by_expr_list`

```

    def group_by(self, group_by_expr_list: Optional[List[str]] | Optional[str]):
        if group_by_expr_list is None:
```

[↑ Back to docs](table_py_docs.md)

### `group_by_list`

```
                                where_expr=query.filter,
                                group_by_list=query.groupby,
                                ...
```

[↑ Back to docs](table_py_docs.md)

### `groupby`

```
        # filter: Optional[ParsedExpr],
        # groupby: Optional[List[ParsedExpr]],
        # limit: Optional[ParsedExpr],
```

[↑ Back to docs](table_py_docs.md)


## H

### `has_header`

```
        options = ttypes.ImportOption()
        options.has_header = False
        options.delimiter = ','
```

[↑ Back to docs](table_py_docs.md)

### `having`

```

    def having(self, having_expr: Optional[str]):
        self.query_builder.having(having_expr)
```

[↑ Back to docs](table_py_docs.md)

### `having_expr`

```

    def having(self, having_expr: Optional[str]):
        self.query_builder.having(having_expr)
```

[↑ Back to docs](table_py_docs.md)

### `header`

```
        options = ttypes.ImportOption()
        options.has_header = False
        options.delimiter = ','
```

[↑ Back to docs](table_py_docs.md)

### `highlight`

```

    def highlight(self, columns: Optional[List[str]]):
        self.query_builder.highlight(columns)
```

[↑ Back to docs](table_py_docs.md)

### `highlight_list`

```
                                select_list=query.columns,
                                highlight_list=query.highlight,
                           ...
```

[↑ Back to docs](table_py_docs.md)

### `highlights`

```
        if query.highlight:
            res["highlights"] = []
            for highlight in query.highlight:
```

[↑ Back to docs](table_py_docs.md)

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](table_py_docs.md)


## I

### `IMPORT_FILE_FORMAT_ERROR`

```
                    else:
                        raise InfinityException(ErrorCode.IMPORT_FILE_FORMAT_ERROR,
                                        ...
```

[↑ Back to docs](table_py_docs.md)

### `INSERT_DATA`

```
import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.common import INSERT_DATA, VEC, InfinityException, SparseVector
from ...
```

[↑ Back to docs](table_py_docs.md)

### `INVALID_CONFLICT_TYPE`

```
        else:
            raise InfinityException(ErrorCode.INVALID_CONFLICT_TYPE, "Invalid conflict type")

```

[↑ Back to docs](table_py_docs.md)

### `INVALID_PARAMETER_VALUE`

```
            if len(order_by_expr) != 2:
                raise InfinityException(ErrorCode.INVALID_PARAMETER_VALUE,
                                   ...
```

[↑ Back to docs](table_py_docs.md)

### `Ignore`

```
            create_index_conflict = ttypes.CreateConflict.Error
        elif conflict_type == ConflictType.Ignore:
            create_index_conflict =...
```

[↑ Back to docs](table_py_docs.md)

### `ImportOption`

```
    def import_data(self, file_path: str, import_options: {} = None):
        options = ttypes.ImportOption()
        options.has_header = False
```

[↑ Back to docs](table_py_docs.md)

### `Inc`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](table_py_docs.md)

### `Index`

```
from infinity.errors import ErrorCode
from infinity.index import IndexInfo
from infinity.remote_thrift.query_builder import Query, InfinityThriftQuery...
```

[↑ Back to docs](table_py_docs.md)

### `IndexInfo`

```
from infinity.errors import ErrorCode
from infinity.index import IndexInfo
from infinity.remote_thrift.query_builder import Query, InfinityThriftQuery...
```

[↑ Back to docs](table_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](table_py_docs.md)

### `InfinityException`

```
import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.common import INSERT_DATA, VEC, InfinityException, SparseVector
from ...
```

[↑ Back to docs](table_py_docs.md)

### `InfinityThriftQueryBuilder`

```
from infinity.index import IndexInfo
from infinity.remote_thrift.query_builder import Query, InfinityThriftQueryBuilder, ExplainQuery
from infinity.re...
```

[↑ Back to docs](table_py_docs.md)

### `InitParameter`

```
        opt_options.index_name = index_name
        opt_options.opt_params = [ttypes.InitParameter(k, v) for k, v in opt_params.items()]
        retur...
```

[↑ Back to docs](table_py_docs.md)

### `Integer`

```
                        raise InfinityException(ErrorCode.IMPORT_FILE_FORMAT_ERROR,
                                                "Integer value is ...
```

[↑ Back to docs](table_py_docs.md)

### `Invalid`

```
        else:
            raise InfinityException(ErrorCode.INVALID_CONFLICT_TYPE, "Invalid conflict type")

```

[↑ Back to docs](table_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](table_py_docs.md)

### `import`

```

import json
import functools
```

[↑ Back to docs](table_py_docs.md)

### `import_data`

```

    def import_data(self, file_path: str, import_options: {} = None):
        options = ttypes.ImportOption()
```

[↑ Back to docs](table_py_docs.md)

### `import_options`

```

    def import_data(self, file_path: str, import_options: {} = None):
        options = ttypes.ImportOption()
```

[↑ Back to docs](table_py_docs.md)

### `index`

```
from infinity.errors import ErrorCode
from infinity.index import IndexInfo
from infinity.remote_thrift.query_builder import Query, InfinityThriftQuery...
```

[↑ Back to docs](table_py_docs.md)

### `index_comment`

```
    def create_index(self, index_name: str, index_info: IndexInfo,
                     conflict_type: ConflictType = ConflictType.Error, index_commen...
```

[↑ Back to docs](table_py_docs.md)

### `index_info`

```
    @name_validity_check("index_name", "Index")
    def create_index(self, index_name: str, index_info: IndexInfo,
                     conflict_type:...
```

[↑ Back to docs](table_py_docs.md)

### `index_info_to_use`

```

        index_info_to_use = index_info.to_ttype()

```

[↑ Back to docs](table_py_docs.md)

### `index_name`

```

    @name_validity_check("index_name", "Index")
    def create_index(self, index_name: str, index_info: IndexInfo,
```

[↑ Back to docs](table_py_docs.md)

### `infinity`

```

import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.common import INSERT_DATA, VEC, InfinityException, SparseVector
```

[↑ Back to docs](table_py_docs.md)

### `infinity_thrift_rpc`

```

import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.common import INSERT_DATA, VEC, InfinityException, SparseVector
```

[↑ Back to docs](table_py_docs.md)

### `insert`

```

    def insert(self, data: Union[INSERT_DATA, list[INSERT_DATA]]):
        # [{"c1": 1, "c2": 1.1}, {"c1": 2, "c2": 2.2}]
```

[↑ Back to docs](table_py_docs.md)

### `inspect`

```
import functools
import inspect
from typing import Optional, Union, List, Any
```

[↑ Back to docs](table_py_docs.md)

### `instead`

```
    def knn(self, *args, **kwargs):
        deprecated_api("knn is deprecated, please use match_dense instead")
        return self.match_dense(*args,...
```

[↑ Back to docs](table_py_docs.md)

### `int`

```

    def show_segment(self, segment_id: int):
        res = self._conn.show_segment(db_name=self._db_name, table_name=self._table_name, segment_id=seg...
```

[↑ Back to docs](table_py_docs.md)

### `isinstance`

```
            for arg, param in zip(args, params.values()):
                if param.annotation is not param.empty and not isinstance(arg, param.annotat...
```

[↑ Back to docs](table_py_docs.md)

### `items`

```
                    raise TypeError(f"TypeError: Argument {param.name} must be {param.annotation}")
            for kwarg, value in kwargs.items():
  ...
```

[↑ Back to docs](table_py_docs.md)


## J

### `JSON`

```
                    elif file_type == 'json':
                        options.copy_file_type = ttypes.CopyFileType.JSON
                    elif file_...
```

[↑ Back to docs](table_py_docs.md)

### `JSONL`

```
                    elif file_type == 'jsonl':
                        options.copy_file_type = ttypes.CopyFileType.JSONL
                    elif fil...
```

[↑ Back to docs](table_py_docs.md)

### `json`

```

import json
import functools
```

[↑ Back to docs](table_py_docs.md)

### `jsonl`

```
                        options.copy_file_type = ttypes.CopyFileType.JSON
                    elif file_type == 'jsonl':
                        optio...
```

[↑ Back to docs](table_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](table_py_docs.md)

### `key`

```
            for k, v in import_options.items():
                key = k.lower()
                if key == 'file_type':
```

[↑ Back to docs](table_py_docs.md)

### `knn`

```
    def match_dense(self, vector_column_name: str, embedding_data: VEC, embedding_data_type: str, distance_type: str,
                    topn: int = ...
```

[↑ Back to docs](table_py_docs.md)

### `knn_params`

```
    def match_dense(self, vector_column_name: str, embedding_data: VEC, embedding_data_type: str, distance_type: str,
                    topn: int = ...
```

[↑ Back to docs](table_py_docs.md)

### `kwarg`

```
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            sig = inspect.signature(func)
```

[↑ Back to docs](table_py_docs.md)

### `kwargs`

```
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            sig = inspect.signature(func)
```

[↑ Back to docs](table_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](table_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_py_docs.md)

### `List`

```
import inspect
from typing import Optional, Union, List, Any

```

[↑ Back to docs](table_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](table_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_py_docs.md)

### `len`

```
                    delimiter = v.lower()
                    if len(delimiter) != 1:
                        raise InfinityException(ErrorCode.IMPORT...
```

[↑ Back to docs](table_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](table_py_docs.md)

### `limit`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](table_py_docs.md)

### `limit_expr`

```
                                having_expr=query.having,
                                limit_expr=query.limit,
                                offs...
```

[↑ Back to docs](table_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](table_py_docs.md)

### `list`

```

    def list_indexes(self):
        res = self._conn.list_indexes(db_name=self._db_name, table_name=self._table_name)
```

[↑ Back to docs](table_py_docs.md)

### `list_indexes`

```

    def list_indexes(self):
        res = self._conn.list_indexes(db_name=self._db_name, table_name=self._table_name)
```

[↑ Back to docs](table_py_docs.md)

### `lower`

```
            for k, v in import_options.items():
                key = k.lower()
                if key == 'file_type':
```

[↑ Back to docs](table_py_docs.md)


## M

### `match`

```
    def delete(self, cond: Optional[str] = None):
        match cond:
            case None:
```

[↑ Back to docs](table_py_docs.md)

### `match_dense`

```

    def match_dense(self, vector_column_name: str, embedding_data: VEC, embedding_data_type: str, distance_type: str,
                    topn: int =...
```

[↑ Back to docs](table_py_docs.md)

### `match_sparse`

```

    def match_sparse(self, vector_column_name: str, sparse_data: SparseVector | dict, distance_type: str, topn: int,
                     opt_params:...
```

[↑ Back to docs](table_py_docs.md)

### `match_tensor`

```
    @params_type_check
    def match_tensor(self, column_name: str, query_data: VEC, query_data_type: str, topn: int,
                     extra_optio...
```

[↑ Back to docs](table_py_docs.md)

### `match_text`

```
    @params_type_check
    def match_text(self, fields: str, matching_text: str, topn: int, extra_options: Optional[dict] = None):
        self.query_...
```

[↑ Back to docs](table_py_docs.md)

### `matching_text`

```
    @params_type_check
    def match_text(self, fields: str, matching_text: str, topn: int, extra_options: Optional[dict] = None):
        self.query_...
```

[↑ Back to docs](table_py_docs.md)

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](table_py_docs.md)

### `method`

```
    @params_type_check
    def fusion(self, method: str, topn: int, fusion_params: Optional[dict] = None):
        self.query_builder.fusion(method, t...
```

[↑ Back to docs](table_py_docs.md)

### `must`

```
                if param.annotation is not param.empty and not isinstance(arg, param.annotation):
                    raise TypeError(f"TypeError: Arg...
```

[↑ Back to docs](table_py_docs.md)


## N

### `None`

```

    def import_data(self, file_path: str, import_options: {} = None):
        options = ttypes.ImportOption()
```

[↑ Back to docs](table_py_docs.md)

### `name`

```
    traverse_conditions,
    name_validity_check,
    select_res_to_polars,
```

[↑ Back to docs](table_py_docs.md)

### `name_validity_check`

```
    traverse_conditions,
    name_validity_check,
    select_res_to_polars,
```

[↑ Back to docs](table_py_docs.md)

### `new_table_name`

```

    @name_validity_check("new_table_name", "Table")
    def rename(self, new_table_name: str):
```

[↑ Back to docs](table_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](table_py_docs.md)


## O

### `Optional`

```
import inspect
from typing import Optional, Union, List, Any

```

[↑ Back to docs](table_py_docs.md)

### `OrderByExpr`

```
        # offset: Optional[ParsedExpr],
        # sort: Optional[List[OrderByExpr]],
        # total_hits_count: Optional[bool]
```

[↑ Back to docs](table_py_docs.md)

### `object`

```

                # Check if value is FDE object
                from infinity.common import FDE
```

[↑ Back to docs](table_py_docs.md)

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](table_py_docs.md)

### `offset`

```
        options.copy_file_type = ttypes.CopyFileType.CSV
        options.offset = 0
        options.limit = 0
```

[↑ Back to docs](table_py_docs.md)

### `offset_expr`

```
                                limit_expr=query.limit,
                                offset_expr=query.offset,
                                orde...
```

[↑ Back to docs](table_py_docs.md)

### `opt_options`

```
    def alter_index(self, index_name: str, opt_params: dict[str, str]):
        opt_options = ttypes.AlterIndexOptions()
        opt_options.index_nam...
```

[↑ Back to docs](table_py_docs.md)

### `opt_params`

```
    def match_sparse(self, vector_column_name: str, sparse_data: SparseVector | dict, distance_type: str, topn: int,
                     opt_params: ...
```

[↑ Back to docs](table_py_docs.md)

### `optimize`

```

    def optimize(self):
        return self._conn.optimize(db_name=self._db_name, table_name=self._table_name)
```

[↑ Back to docs](table_py_docs.md)

### `option`

```

    def import_data(self, file_path: str, import_options: {} = None):
        options = ttypes.ImportOption()
```

[↑ Back to docs](table_py_docs.md)

### `option_kv`

```

    def option(self, option_kv: {}):
        self.query_builder.option(option_kv)
```

[↑ Back to docs](table_py_docs.md)

### `options`

```

    def import_data(self, file_path: str, import_options: {} = None):
        options = ttypes.ImportOption()
```

[↑ Back to docs](table_py_docs.md)

### `order_by_expr`

```

    def sort(self, order_by_expr_list: Optional[List[list[str, SortType]]]):
        for order_by_expr in order_by_expr_list:
```

[↑ Back to docs](table_py_docs.md)

### `order_by_expr_list`

```

    def sort(self, order_by_expr_list: Optional[List[list[str, SortType]]]):
        for order_by_expr in order_by_expr_list:
```

[↑ Back to docs](table_py_docs.md)

### `order_by_list`

```
                                offset_expr=query.offset,
                                order_by_list=query.sort,
                                to...
```

[↑ Back to docs](table_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](table_py_docs.md)

### `output`

```

    def output(self, columns: Optional[List[str]]):
        self.query_builder.output(columns)
```

[↑ Back to docs](table_py_docs.md)


## P

### `ParsedExpr`

```
                    function_expr = get_remote_function_expr_from_fde(value)
                    expr_type = ttypes.ParsedExprType(function_expr=funct...
```

[↑ Back to docs](table_py_docs.md)

### `ParsedExprType`

```
                    function_expr = get_remote_function_expr_from_fde(value)
                    expr_type = ttypes.ParsedExprType(function_expr=funct...
```

[↑ Back to docs](table_py_docs.md)

### `Physical`

```

    def explain(self, explain_type: ExplainType = ExplainType.Physical):
        return self.query_builder.explain(explain_type)
```

[↑ Back to docs](table_py_docs.md)

### `param`

```

    def params_type_check(func):
        @functools.wraps(func)
```

[↑ Back to docs](table_py_docs.md)

### `parameter`

```
            sig = inspect.signature(func)
            params = sig.parameters
            for arg, param in zip(args, params.values()):
```

[↑ Back to docs](table_py_docs.md)

### `parameters`

```
            sig = inspect.signature(func)
            params = sig.parameters
            for arg, param in zip(args, params.values()):
```

[↑ Back to docs](table_py_docs.md)

### `params`

```

    def params_type_check(func):
        @functools.wraps(func)
```

[↑ Back to docs](table_py_docs.md)

### `params_type_check`

```

    def params_type_check(func):
        @functools.wraps(func)
```

[↑ Back to docs](table_py_docs.md)

### `parse_exprs`

```
            column_names = []
            parse_exprs = []
            for column_name, value in row.items():
```

[↑ Back to docs](table_py_docs.md)

### `parsed_expression_to_string`

```
    get_ordinary_info,
    parsed_expression_to_string,
    search_to_string
```

[↑ Back to docs](table_py_docs.md)

### `paser_expr`

```
                    expr_type = ttypes.ParsedExprType(function_expr=function_expr)
                    paser_expr = ttypes.ParsedExpr(type=expr_type)
...
```

[↑ Back to docs](table_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](table_py_docs.md)

### `please`

```
    def knn(self, *args, **kwargs):
        deprecated_api("knn is deprecated, please use match_dense instead")
        return self.match_dense(*args,...
```

[↑ Back to docs](table_py_docs.md)

### `process`

```

        # process the results
        if res.error_code == ErrorCode.OK:
```

[↑ Back to docs](table_py_docs.md)


## Q

### `Query`

```
from infinity.index import IndexInfo
from infinity.remote_thrift.query_builder import Query, InfinityThriftQueryBuilder, ExplainQuery
from infinity.re...
```

[↑ Back to docs](table_py_docs.md)

### `query`

```
from infinity.index import IndexInfo
from infinity.remote_thrift.query_builder import Query, InfinityThriftQueryBuilder, ExplainQuery
from infinity.re...
```

[↑ Back to docs](table_py_docs.md)

### `query_builder`

```
from infinity.index import IndexInfo
from infinity.remote_thrift.query_builder import Query, InfinityThriftQueryBuilder, ExplainQuery
from infinity.re...
```

[↑ Back to docs](table_py_docs.md)

### `query_data`

```
    @params_type_check
    def match_tensor(self, column_name: str, query_data: VEC, query_data_type: str, topn: int,
                     extra_optio...
```

[↑ Back to docs](table_py_docs.md)

### `query_data_type`

```
    @params_type_check
    def match_tensor(self, column_name: str, query_data: VEC, query_data_type: str, topn: int,
                     extra_optio...
```

[↑ Back to docs](table_py_docs.md)


## R

### `RemoteTable`

```

class RemoteTable():

```

[↑ Back to docs](table_py_docs.md)

### `Replace`

```
            create_index_conflict = ttypes.CreateConflict.Ignore
        elif conflict_type == ConflictType.Replace:
            create_index_conflict...
```

[↑ Back to docs](table_py_docs.md)

### `raise`

```
                if param.annotation is not param.empty and not isinstance(arg, param.annotation):
                    raise TypeError(f"TypeError: Arg...
```

[↑ Back to docs](table_py_docs.md)

### `regular`

```
                else:
                    # Create constant expression for regular values
                    constant_expression = get_remote_constan...
```

[↑ Back to docs](table_py_docs.md)

### `remote_thrift`

```

import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.common import INSERT_DATA, VEC, InfinityException, SparseVector
```

[↑ Back to docs](table_py_docs.md)

### `rename`

```
    @name_validity_check("new_table_name", "Table")
    def rename(self, new_table_name: str):
        res = self._conn.rename_table(db_name=self._db_...
```

[↑ Back to docs](table_py_docs.md)

### `rename_table`

```
    def rename(self, new_table_name: str):
        res = self._conn.rename_table(db_name=self._db_name, table_name=self._table_name, new_table_name=ne...
```

[↑ Back to docs](table_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_py_docs.md)

### `res`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](table_py_docs.md)

### `reserved`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](table_py_docs.md)

### `results`

```

        # process the results
        if res.error_code == ErrorCode.OK:
```

[↑ Back to docs](table_py_docs.md)

### `return`

```
                    raise TypeError(f"TypeError: Argument {kwarg} must be {params[kwarg].annotation}")
            return func(*args, **kwargs)

```

[↑ Back to docs](table_py_docs.md)

### `rights`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](table_py_docs.md)

### `row`

```

        for row in data:
            column_names = []
```

[↑ Back to docs](table_py_docs.md)

### `row_limit`

```
        options.limit = 0
        options.row_limit = 0

```

[↑ Back to docs](table_py_docs.md)


## S

### `SearchExpr`

```
        # highlight: Optional[List[ParsedExpr]],
        # search: Optional[SearchExpr],
        # filter: Optional[ParsedExpr],
```

[↑ Back to docs](table_py_docs.md)

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](table_py_docs.md)

### `SortType`

```
from infinity.table import ExplainType
from infinity.common import ConflictType, DEFAULT_MATCH_VECTOR_TOPN, SortType
from infinity.utils import deprec...
```

[↑ Back to docs](table_py_docs.md)

### `SparseVector`

```
import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.common import INSERT_DATA, VEC, InfinityException, SparseVector
from ...
```

[↑ Back to docs](table_py_docs.md)

### `search`

```
    parsed_expression_to_string,
    search_to_string
)
```

[↑ Back to docs](table_py_docs.md)

### `search_expr`

```
                                highlight_list=query.highlight,
                                search_expr=query.search,
                            ...
```

[↑ Back to docs](table_py_docs.md)

### `search_to_string`

```
    parsed_expression_to_string,
    search_to_string
)
```

[↑ Back to docs](table_py_docs.md)

### `segment_id`

```

    def show_segment(self, segment_id: int):
        res = self._conn.show_segment(db_name=self._db_name, table_name=self._table_name, segment_id=seg...
```

[↑ Back to docs](table_py_docs.md)

### `select`

```
    name_validity_check,
    select_res_to_polars,
    check_valid_name,
```

[↑ Back to docs](table_py_docs.md)

### `select_list`

```
                                table_name=self._table_name,
                                select_list=query.columns,
                              ...
```

[↑ Back to docs](table_py_docs.md)

### `select_res_to_polars`

```
    name_validity_check,
    select_res_to_polars,
    check_valid_name,
```

[↑ Back to docs](table_py_docs.md)

### `self`

```

    def __init__(self, conn, db_name, table_name):
        self._conn = conn
```

[↑ Back to docs](table_py_docs.md)

### `show_block`

```

    def show_blocks(self, segment_id: int):
        res = self._conn.show_blocks(db_name=self._db_name, table_name=self._table_name, segment_id=segme...
```

[↑ Back to docs](table_py_docs.md)

### `show_block_column`

```

    def show_block_column(self, segment_id: int, block_id: int, column_id: int):
        res = self._conn.show_block_column(db_name=self._db_name, ta...
```

[↑ Back to docs](table_py_docs.md)

### `show_blocks`

```

    def show_blocks(self, segment_id: int):
        res = self._conn.show_blocks(db_name=self._db_name, table_name=self._table_name, segment_id=segme...
```

[↑ Back to docs](table_py_docs.md)

### `show_columns`

```

    def show_columns(self):
        res = self._conn.show_columns(db_name=self._db_name, table_name=self._table_name)
```

[↑ Back to docs](table_py_docs.md)

### `show_index`

```
    @name_validity_check("index_name", "Index")
    def show_index(self, index_name: str):
        res = self._conn.show_index(db_name=self._db_name, ...
```

[↑ Back to docs](table_py_docs.md)

### `show_segment`

```

    def show_segments(self):
        res = self._conn.show_segments(db_name=self._db_name, table_name=self._table_name)
```

[↑ Back to docs](table_py_docs.md)

### `show_segments`

```

    def show_segments(self):
        res = self._conn.show_segments(db_name=self._db_name, table_name=self._table_name)
```

[↑ Back to docs](table_py_docs.md)

### `sig`

```
        def wrapper(*args, **kwargs):
            sig = inspect.signature(func)
            params = sig.parameters
```

[↑ Back to docs](table_py_docs.md)

### `signature`

```
        def wrapper(*args, **kwargs):
            sig = inspect.signature(func)
            params = sig.parameters
```

[↑ Back to docs](table_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_py_docs.md)

### `sort`

```

    def sort(self, order_by_expr_list: Optional[List[list[str, SortType]]]):
        for order_by_expr in order_by_expr_list:
```

[↑ Back to docs](table_py_docs.md)

### `sort_type`

```
                raise InfinityException(ErrorCode.INVALID_PARAMETER_VALUE,
                                        "order_by_expr_list must be a list ...
```

[↑ Back to docs](table_py_docs.md)

### `sparse_data`

```

    def match_sparse(self, vector_column_name: str, sparse_data: SparseVector | dict, distance_type: str, topn: int,
                     opt_params:...
```

[↑ Back to docs](table_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](table_py_docs.md)

### `sqlglot`

```

from sqlglot import condition

```

[↑ Back to docs](table_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](table_py_docs.md)

### `strip`

```
                     conflict_type: ConflictType = ConflictType.Error, index_comment=""):
        index_name = index_name.strip()

```

[↑ Back to docs](table_py_docs.md)


## T

### `Table`

```

class RemoteTable():

```

[↑ Back to docs](table_py_docs.md)

### `TypeError`

```
                if param.annotation is not param.empty and not isinstance(arg, param.annotation):
                    raise TypeError(f"TypeError: Arg...
```

[↑ Back to docs](table_py_docs.md)

### `table`

```
)
from infinity.table import ExplainType
from infinity.common import ConflictType, DEFAULT_MATCH_VECTOR_TOPN, SortType
```

[↑ Back to docs](table_py_docs.md)

### `table_name`

```

    def __init__(self, conn, db_name, table_name):
        self._conn = conn
```

[↑ Back to docs](table_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](table_py_docs.md)

### `to_arrow`

```

    def to_arrow(self):
        return self.query_builder.to_arrow()
```

[↑ Back to docs](table_py_docs.md)

### `to_df`

```

    def to_df(self):
        return self.query_builder.to_df()
```

[↑ Back to docs](table_py_docs.md)

### `to_pl`

```

    def to_pl(self):
        return self.query_builder.to_pl()
```

[↑ Back to docs](table_py_docs.md)

### `to_result`

```

    def to_result(self):
        return self.query_builder.to_result()
```

[↑ Back to docs](table_py_docs.md)

### `to_string`

```
    get_ordinary_info,
    parsed_expression_to_string,
    search_to_string
```

[↑ Back to docs](table_py_docs.md)

### `to_ttype`

```

        index_info_to_use = index_info.to_ttype()

```

[↑ Back to docs](table_py_docs.md)

### `topn`

```
    def match_dense(self, vector_column_name: str, embedding_data: VEC, embedding_data_type: str, distance_type: str,
                    topn: int = ...
```

[↑ Back to docs](table_py_docs.md)

### `total_hits_count`

```
        # sort: Optional[List[OrderByExpr]],
        # total_hits_count: Optional[bool]
        res = {"db": self._db_name, "table": self._table_name}
```

[↑ Back to docs](table_py_docs.md)

### `traverse_conditions`

```
from infinity.remote_thrift.utils import (
    traverse_conditions,
    name_validity_check,
```

[↑ Back to docs](table_py_docs.md)

### `ttypes`

```

import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.common import INSERT_DATA, VEC, InfinityException, SparseVector
```

[↑ Back to docs](table_py_docs.md)

### `tuple`

```

    def _execute_query(self, query: Query) -> tuple[dict[str, list[Any]], dict[str, Any]]:

```

[↑ Back to docs](table_py_docs.md)

### `type`

```

import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.common import INSERT_DATA, VEC, InfinityException, SparseVector
```

[↑ Back to docs](table_py_docs.md)

### `types`

```

import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.common import INSERT_DATA, VEC, InfinityException, SparseVector
```

[↑ Back to docs](table_py_docs.md)

### `typing`

```
import inspect
from typing import Optional, Union, List, Any

```

[↑ Back to docs](table_py_docs.md)


## U

### `Union`

```
import inspect
from typing import Optional, Union, List, Any

```

[↑ Back to docs](table_py_docs.md)

### `Unknown`

```
                else:
                    raise InfinityException(ErrorCode.IMPORT_FILE_FORMAT_ERROR, f"Unknown import parameter: {k}")

```

[↑ Back to docs](table_py_docs.md)

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_py_docs.md)

### `Unrecognized`

```
                        raise InfinityException(ErrorCode.IMPORT_FILE_FORMAT_ERROR,
                                                f"Unrecognized imp...
```

[↑ Back to docs](table_py_docs.md)

### `UpdateExpr`

```
            where_expr = traverse_conditions(condition(cond))
        update_expr_array: list[ttypes.UpdateExpr] = []
        for column_name, value i...
```

[↑ Back to docs](table_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_py_docs.md)

### `update`

```

    def update(self, cond: str, data: dict[str, Any]):
        # {"c1": 1, "c2": 1.1}
```

[↑ Back to docs](table_py_docs.md)

### `update_expr`

```
            where_expr = traverse_conditions(condition(cond))
        update_expr_array: list[ttypes.UpdateExpr] = []
        for column_name, value i...
```

[↑ Back to docs](table_py_docs.md)

### `update_expr_array`

```
            where_expr = traverse_conditions(condition(cond))
        update_expr_array: list[ttypes.UpdateExpr] = []
        for column_name, value i...
```

[↑ Back to docs](table_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](table_py_docs.md)

### `utils`

```
from infinity.remote_thrift.types import build_result
from infinity.remote_thrift.utils import (
    traverse_conditions,
```

[↑ Back to docs](table_py_docs.md)


## V

### `VEC`

```
import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.common import INSERT_DATA, VEC, InfinityException, SparseVector
from ...
```

[↑ Back to docs](table_py_docs.md)

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_py_docs.md)

### `value`

```
    check_valid_name,
    get_remote_constant_expr_from_python_value,
    get_remote_function_expr_from_fde,
```

[↑ Back to docs](table_py_docs.md)

### `values`

```
            params = sig.parameters
            for arg, param in zip(args, params.values()):
                if param.annotation is not param.empty a...
```

[↑ Back to docs](table_py_docs.md)

### `vector_column_name`

```

    def match_dense(self, vector_column_name: str, embedding_data: VEC, embedding_data_type: str, distance_type: str,
                    topn: int =...
```

[↑ Back to docs](table_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](table_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](table_py_docs.md)

### `where_expr`

```
            case None:
                where_expr = None
            case _:
```

[↑ Back to docs](table_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](table_py_docs.md)

### `wrapper`

```
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            sig = inspect.signature(func)
```

[↑ Back to docs](table_py_docs.md)

### `wraps`

```
    def params_type_check(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
```

[↑ Back to docs](table_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](table_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](table_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](table_py_docs.md)


## Z

### `zip`

```
            params = sig.parameters
            for arg, param in zip(args, params.values()):
                if param.annotation is not param.empty a...
```

[↑ Back to docs](table_py_docs.md)


## _

### `__init__`

```

    def __init__(self, conn, db_name, table_name):
        self._conn = conn
```

[↑ Back to docs](table_py_docs.md)

### `_conn`

```
    def __init__(self, conn, db_name, table_name):
        self._conn = conn
        self._db_name = db_name
```

[↑ Back to docs](table_py_docs.md)

### `_db_name`

```
        self._conn = conn
        self._db_name = db_name
        self._table_name = table_name
```

[↑ Back to docs](table_py_docs.md)

### `_execute_query`

```

    def _execute_query(self, query: Query) -> tuple[dict[str, list[Any]], dict[str, Any]]:

```

[↑ Back to docs](table_py_docs.md)

### `_explain_query`

```

    def _explain_query(self, query: ExplainQuery) -> Any:
        res = self._conn.explain(db_name=self._db_name,
```

[↑ Back to docs](table_py_docs.md)

### `_table_name`

```
        self._db_name = db_name
        self._table_name = table_name
        self.query_builder = InfinityThriftQueryBuilder(table=self)
```

[↑ Back to docs](table_py_docs.md)

### `_to_string`

```
    get_ordinary_info,
    parsed_expression_to_string,
    search_to_string
```

[↑ Back to docs](table_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
