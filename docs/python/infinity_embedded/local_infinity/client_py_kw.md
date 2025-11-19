# Keywords Index: client.py

**Source:** `python/infinity_embedded/local_infinity/client.py`
**Total Keywords:** 252

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](client_py_docs.md)

### `AddColumns`

```
    def add_columns(self, db_name: str, table_name: str, column_defs: list[WrapColumnDef]):
        return self.convert_res(self.client.AddColumns(db_...
```

[↑ Back to docs](client_py_docs.md)

### `All`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](client_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](client_py_docs.md)

### `add_columns`

```

    def add_columns(self, db_name: str, table_name: str, column_defs: list[WrapColumnDef]):
        return self.convert_res(self.client.AddColumns(db...
```

[↑ Back to docs](client_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](client_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](client_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](client_py_docs.md)

### `block_id`

```

    def show_block(self, db_name: str, table_name: str, segment_id: int, block_id: int):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `bool`

```
               having_expr: WrapParsedExpr = None,
               total_hits_count_flag: bool = False,
               search_expr: WrapSearchExpr = No...
```

[↑ Back to docs](client_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](client_py_docs.md)

### `ConflictType`

```

    def create_database(self, db_name: str, conflict_type: ConflictType = ConflictType.kError, comment: str = None):
        create_database_options ...
```

[↑ Back to docs](client_py_docs.md)

### `Copyright`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](client_py_docs.md)

### `CreateDatabase`

```
    def create_database(self, db_name: str, conflict_type: ConflictType = ConflictType.kError, comment: str = None):
        create_database_options =...
```

[↑ Back to docs](client_py_docs.md)

### `CreateDatabaseOptions`

```
    def create_database(self, db_name: str, conflict_type: ConflictType = ConflictType.kError, comment: str = None):
        create_database_options =...
```

[↑ Back to docs](client_py_docs.md)

### `CreateIndex`

```
            raise Exception("Local infinity is not connected")
        create_index_options = CreateIndexOptions()
        create_index_options.confli...
```

[↑ Back to docs](client_py_docs.md)

### `CreateIndexOptions`

```
            raise Exception("Local infinity is not connected")
        create_index_options = CreateIndexOptions()
        create_index_options.confli...
```

[↑ Back to docs](client_py_docs.md)

### `CreateTable`

```
            raise Exception("Local infinity is not connected")
        create_table_options = WrapCreateTableOptions()
        create_table_options.co...
```

[↑ Back to docs](client_py_docs.md)

### `class`

```

class LocalQueryResult:
    def __init__(self, error_code: PyErrorCode, error_msg: str, db_names=None, table_names=None, index_names=None,
```

[↑ Back to docs](client_py_docs.md)

### `client`

```
        Infinity.LocalInit(path, config_path)
        self.client = Infinity.LocalConnect()

```

[↑ Back to docs](client_py_docs.md)

### `code`

```
class LocalQueryResult:
    def __init__(self, error_code: PyErrorCode, error_msg: str, db_names=None, table_names=None, index_names=None,
           ...
```

[↑ Back to docs](client_py_docs.md)

### `column_defs`

```
    def __init__(self, error_code: PyErrorCode, error_msg: str, db_names=None, table_names=None, index_names=None,
                 column_defs=None, ...
```

[↑ Back to docs](client_py_docs.md)

### `column_fields`

```
    def __init__(self, error_code: PyErrorCode, error_msg: str, db_names=None, table_names=None, index_names=None,
                 column_defs=None, ...
```

[↑ Back to docs](client_py_docs.md)

### `column_id`

```

    def show_block_column(self, db_name: str, table_name: str, segment_id: int, block_id: int, column_id: int):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `column_names`

```

    def drop_columns(self, db_name: str, table_name: str, column_names: list[str]):
        return self.convert_res(self.client.DropColumns(db_name, ...
```

[↑ Back to docs](client_py_docs.md)

### `columns`

```

    def export_data(self, db_name: str, table_name: str, file_name: str, export_options, columns: list[str]):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `comment`

```
                 column_defs=None, column_fields=None, database_name=None, store_dir=None, table_count=None,
                 comment=None,
          ...
```

[↑ Back to docs](client_py_docs.md)

### `common`

```
from infinity_embedded.errors import ErrorCode as PyErrorCode
from infinity_embedded.common import LOCAL_INFINITY_PATH, LOCAL_INFINITY_CONFIG_PATH
fro...
```

[↑ Back to docs](client_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](client_py_docs.md)

### `config_path`

```
class LocalInfinityClient:
    def __init__(self, path: str = LOCAL_INFINITY_PATH, config_path=LOCAL_INFINITY_CONFIG_PATH):
        self.path = path
```

[↑ Back to docs](client_py_docs.md)

### `conflict_type`

```

    def create_database(self, db_name: str, conflict_type: ConflictType = ConflictType.kError, comment: str = None):
        create_database_options ...
```

[↑ Back to docs](client_py_docs.md)

### `connected`

```
        if self.client is None:
            raise Exception("Local infinity is not connected")

```

[↑ Back to docs](client_py_docs.md)

### `convert`

```

    # convert embedded_error code to python error code
    def convert_res(self, res, has_db_names=False, has_table_names=False, has_result_data=Fals...
```

[↑ Back to docs](client_py_docs.md)

### `convert_res`

```
    # convert embedded_error code to python error code
    def convert_res(self, res, has_db_names=False, has_table_names=False, has_result_data=False...
```

[↑ Back to docs](client_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](client_py_docs.md)

### `create_database`

```

    def create_database(self, db_name: str, conflict_type: ConflictType = ConflictType.kError, comment: str = None):
        create_database_options ...
```

[↑ Back to docs](client_py_docs.md)

### `create_database_options`

```
    def create_database(self, db_name: str, conflict_type: ConflictType = ConflictType.kError, comment: str = None):
        create_database_options =...
```

[↑ Back to docs](client_py_docs.md)

### `create_index`

```

    def create_index(self, db_name: str, table_name: str, index_name: str, index_info: WrapIndexInfo,
                     conflict_type: ConflictTyp...
```

[↑ Back to docs](client_py_docs.md)

### `create_index_options`

```
            raise Exception("Local infinity is not connected")
        create_index_options = CreateIndexOptions()
        create_index_options.confli...
```

[↑ Back to docs](client_py_docs.md)

### `create_table`

```

    def create_table(self, db_name: str, table_name: str, column_defs: list[WrapColumnDef],
                     conflict_type: ConflictType = Confli...
```

[↑ Back to docs](client_py_docs.md)

### `create_table_options`

```
            raise Exception("Local infinity is not connected")
        create_table_options = WrapCreateTableOptions()
        create_table_options.co...
```

[↑ Back to docs](client_py_docs.md)


## D

### `Delete`

```
            raise Exception("Local infinity is not connected")
        return self.convert_res(self.client.Delete(db_name, table_name, where_expr), ha...
```

[↑ Back to docs](client_py_docs.md)

### `DropColumns`

```
    def drop_columns(self, db_name: str, table_name: str, column_names: list[str]):
        return self.convert_res(self.client.DropColumns(db_name, t...
```

[↑ Back to docs](client_py_docs.md)

### `DropDatabase`

```
    def drop_database(self, db_name: str, conflict_type: ConflictType = ConflictType.kError):
        drop_database_options = DropDatabaseOptions()
  ...
```

[↑ Back to docs](client_py_docs.md)

### `DropDatabaseOptions`

```
    def drop_database(self, db_name: str, conflict_type: ConflictType = ConflictType.kError):
        drop_database_options = DropDatabaseOptions()
  ...
```

[↑ Back to docs](client_py_docs.md)

### `DropIndex`

```
            raise Exception("Local infinity is not connected")
        drop_index_options = DropIndexOptions()
        drop_index_options.conflict_typ...
```

[↑ Back to docs](client_py_docs.md)

### `DropIndexOptions`

```
            raise Exception("Local infinity is not connected")
        drop_index_options = DropIndexOptions()
        drop_index_options.conflict_typ...
```

[↑ Back to docs](client_py_docs.md)

### `DropTable`

```
            raise Exception("Local infinity is not connected")
        drop_table_options = DropTableOptions()
        drop_table_options.conflict_typ...
```

[↑ Back to docs](client_py_docs.md)

### `DropTableOptions`

```
            raise Exception("Local infinity is not connected")
        drop_table_options = DropTableOptions()
        drop_table_options.conflict_typ...
```

[↑ Back to docs](client_py_docs.md)

### `database_name`

```
    def __init__(self, error_code: PyErrorCode, error_msg: str, db_names=None, table_names=None, index_names=None,
                 column_defs=None, ...
```

[↑ Back to docs](client_py_docs.md)

### `db_comment`

```
        create_database_options.conflict_type = conflict_type
        db_comment: str = None
        if comment is None:
```

[↑ Back to docs](client_py_docs.md)

### `db_name`

```
class LocalQueryResult:
    def __init__(self, error_code: PyErrorCode, error_msg: str, db_names=None, table_names=None, index_names=None,
           ...
```

[↑ Back to docs](client_py_docs.md)

### `db_names`

```
class LocalQueryResult:
    def __init__(self, error_code: PyErrorCode, error_msg: str, db_names=None, table_names=None, index_names=None,
           ...
```

[↑ Back to docs](client_py_docs.md)

### `def`

```
class LocalQueryResult:
    def __init__(self, error_code: PyErrorCode, error_msg: str, db_names=None, table_names=None, index_names=None,
           ...
```

[↑ Back to docs](client_py_docs.md)

### `delete`

```
                 comment=None,
                 table_name=None, index_name=None, index_type=None, index_comment=None, deleted_rows=0,
               ...
```

[↑ Back to docs](client_py_docs.md)

### `deleted_rows`

```
                 comment=None,
                 table_name=None, index_name=None, index_type=None, index_comment=None, deleted_rows=0,
               ...
```

[↑ Back to docs](client_py_docs.md)

### `disconnect`

```
        if self.client is not None:
            self.disconnect()

```

[↑ Back to docs](client_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](client_py_docs.md)

### `drop_columns`

```

    def drop_columns(self, db_name: str, table_name: str, column_names: list[str]):
        return self.convert_res(self.client.DropColumns(db_name, ...
```

[↑ Back to docs](client_py_docs.md)

### `drop_database`

```

    def drop_database(self, db_name: str, conflict_type: ConflictType = ConflictType.kError):
        drop_database_options = DropDatabaseOptions()
```

[↑ Back to docs](client_py_docs.md)

### `drop_database_options`

```
    def drop_database(self, db_name: str, conflict_type: ConflictType = ConflictType.kError):
        drop_database_options = DropDatabaseOptions()
  ...
```

[↑ Back to docs](client_py_docs.md)

### `drop_index`

```

    def drop_index(self, db_name: str, table_name: str, index_name: str,
                   conflict_type: ConflictType = ConflictType.kError):
```

[↑ Back to docs](client_py_docs.md)

### `drop_index_options`

```
            raise Exception("Local infinity is not connected")
        drop_index_options = DropIndexOptions()
        drop_index_options.conflict_typ...
```

[↑ Back to docs](client_py_docs.md)

### `drop_table`

```

    def drop_table(self, db_name: str, table_name: str, conflict_type: ConflictType = ConflictType.kError):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `drop_table_options`

```
            raise Exception("Local infinity is not connected")
        drop_table_options = DropTableOptions()
        drop_table_options.conflict_typ...
```

[↑ Back to docs](client_py_docs.md)


## E

### `ErrorCode`

```

from infinity_embedded.errors import ErrorCode as PyErrorCode
from infinity_embedded.common import LOCAL_INFINITY_PATH, LOCAL_INFINITY_CONFIG_PATH
```

[↑ Back to docs](client_py_docs.md)

### `Exception`

```
        if self.client is None:
            raise Exception("Local infinity is not connected")

```

[↑ Back to docs](client_py_docs.md)

### `Explain`

```
            raise Exception("Local infinity is not connected")
        return self.convert_res(self.client.Explain(db_name,
                          ...
```

[↑ Back to docs](client_py_docs.md)

### `Export`

```
            raise Exception("Local infinity is not connected")
        return self.convert_res(self.client.Export(db_name, table_name, columns, file_n...
```

[↑ Back to docs](client_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](client_py_docs.md)

### `else`

```
            db_comment = ""
        else:
            db_comment = comment
```

[↑ Back to docs](client_py_docs.md)

### `embedded_error`

```

    # convert embedded_error code to python error code
    def convert_res(self, res, has_db_names=False, has_table_names=False, has_result_data=Fals...
```

[↑ Back to docs](client_py_docs.md)

### `embedded_infinity_ext`

```
from infinity_embedded.common import LOCAL_INFINITY_PATH, LOCAL_INFINITY_CONFIG_PATH
from infinity_embedded.embedded_infinity_ext import *
from typing...
```

[↑ Back to docs](client_py_docs.md)

### `error`

```

from infinity_embedded.errors import ErrorCode as PyErrorCode
from infinity_embedded.common import LOCAL_INFINITY_PATH, LOCAL_INFINITY_CONFIG_PATH
```

[↑ Back to docs](client_py_docs.md)

### `error_code`

```
class LocalQueryResult:
    def __init__(self, error_code: PyErrorCode, error_msg: str, db_names=None, table_names=None, index_names=None,
           ...
```

[↑ Back to docs](client_py_docs.md)

### `error_msg`

```
class LocalQueryResult:
    def __init__(self, error_code: PyErrorCode, error_msg: str, db_names=None, table_names=None, index_names=None,
           ...
```

[↑ Back to docs](client_py_docs.md)

### `errors`

```

from infinity_embedded.errors import ErrorCode as PyErrorCode
from infinity_embedded.common import LOCAL_INFINITY_PATH, LOCAL_INFINITY_CONFIG_PATH
```

[↑ Back to docs](client_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](client_py_docs.md)

### `exception`

```
                retry += 1
        return PyErrorCode.TOO_MANY_CONNECTIONS, "insert failed with exception: " + str(inner_ex)

```

[↑ Back to docs](client_py_docs.md)

### `explain`

```

    def explain(self,
                db_name: str,
```

[↑ Back to docs](client_py_docs.md)

### `explain_type`

```
                table_name: str,
                explain_type,
                select_list: list[WrapParsedExpr],
```

[↑ Back to docs](client_py_docs.md)

### `export_data`

```

    def export_data(self, db_name: str, table_name: str, file_name: str, export_options, columns: list[str]):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `export_options`

```

    def export_data(self, db_name: str, table_name: str, file_name: str, export_options, columns: list[str]):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](client_py_docs.md)

### `extra_result`

```
                 table_name=None, index_name=None, index_type=None, index_comment=None, deleted_rows=0,
                 extra_result=None):
        s...
```

[↑ Back to docs](client_py_docs.md)


## F

### `False`

```
    # convert embedded_error code to python error code
    def convert_res(self, res, has_db_names=False, has_table_names=False, has_result_data=False...
```

[↑ Back to docs](client_py_docs.md)

### `failed`

```
                retry += 1
        return PyErrorCode.TOO_MANY_CONNECTIONS, "insert failed with exception: " + str(inner_ex)

```

[↑ Back to docs](client_py_docs.md)

### `fields`

```
    def __init__(self, error_code: PyErrorCode, error_msg: str, db_names=None, table_names=None, index_names=None,
                 column_defs=None, ...
```

[↑ Back to docs](client_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](client_py_docs.md)

### `file_name`

```

    def import_data(self, db_name: str, table_name: str, file_name: str, import_options):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](client_py_docs.md)

### `from`

```

from infinity_embedded.errors import ErrorCode as PyErrorCode
from infinity_embedded.common import LOCAL_INFINITY_PATH, LOCAL_INFINITY_CONFIG_PATH
```

[↑ Back to docs](client_py_docs.md)


## G

### `GetDatabase`

```
    def get_database(self, db_name: str):
        return self.convert_res(self.client.GetDatabase(db_name))

```

[↑ Back to docs](client_py_docs.md)

### `GetTable`

```
            raise Exception("Local infinity is not connected")
        return self.convert_res(self.client.GetTable(db_name, table_name))

```

[↑ Back to docs](client_py_docs.md)

### `get_database`

```

    def get_database(self, db_name: str):
        return self.convert_res(self.client.GetDatabase(db_name))
```

[↑ Back to docs](client_py_docs.md)

### `get_table`

```

    def get_table(self, db_name: str, table_name: str):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](client_py_docs.md)

### `group_by_list`

```
               order_by_list: list[WrapOrderByExpr] = [],
               group_by_list: list[WrapParsedExpr] = [],
               having_expr: WrapPar...
```

[↑ Back to docs](client_py_docs.md)


## H

### `Hello`

```
    def hello(self):
        self.client.Hello()

```

[↑ Back to docs](client_py_docs.md)

### `has_db_name`

```
    # convert embedded_error code to python error code
    def convert_res(self, res, has_db_names=False, has_table_names=False, has_result_data=False...
```

[↑ Back to docs](client_py_docs.md)

### `has_db_names`

```
    # convert embedded_error code to python error code
    def convert_res(self, res, has_db_names=False, has_table_names=False, has_result_data=False...
```

[↑ Back to docs](client_py_docs.md)

### `has_deleted_rows`

```
    def convert_res(self, res, has_db_names=False, has_table_names=False, has_result_data=False, has_db_name=False,
                    has_index_name...
```

[↑ Back to docs](client_py_docs.md)

### `has_index_info`

```
    def convert_res(self, res, has_db_names=False, has_table_names=False, has_result_data=False, has_db_name=False,
                    has_index_name...
```

[↑ Back to docs](client_py_docs.md)

### `has_index_names`

```
    def convert_res(self, res, has_db_names=False, has_table_names=False, has_result_data=False, has_db_name=False,
                    has_index_name...
```

[↑ Back to docs](client_py_docs.md)

### `has_result_data`

```
    # convert embedded_error code to python error code
    def convert_res(self, res, has_db_names=False, has_table_names=False, has_result_data=False...
```

[↑ Back to docs](client_py_docs.md)

### `has_table_names`

```
    # convert embedded_error code to python error code
    def convert_res(self, res, has_db_names=False, has_table_names=False, has_result_data=False...
```

[↑ Back to docs](client_py_docs.md)

### `having_expr`

```
               group_by_list: list[WrapParsedExpr] = [],
               having_expr: WrapParsedExpr = None,
               total_hits_count_flag: bool...
```

[↑ Back to docs](client_py_docs.md)

### `hello`

```

    def hello(self):
        self.client.Hello()
```

[↑ Back to docs](client_py_docs.md)

### `highlight_list`

```
               select_list: list[WrapParsedExpr],
               highlight_list: list[WrapParsedExpr] = [],
               order_by_list: list[WrapOrd...
```

[↑ Back to docs](client_py_docs.md)

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](client_py_docs.md)


## I

### `Import`

```
            raise Exception("Local infinity is not connected")
        return self.convert_res(self.client.Import(db_name, table_name, file_name, impo...
```

[↑ Back to docs](client_py_docs.md)

### `Inc`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](client_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](client_py_docs.md)

### `Infinity`

```

class LocalInfinityClient:
    def __init__(self, path: str = LOCAL_INFINITY_PATH, config_path=LOCAL_INFINITY_CONFIG_PATH):
```

[↑ Back to docs](client_py_docs.md)

### `Insert`

```
            try:
                res = self.client.Insert(db_name, table_name, fields)
                return self.convert_res(res)
```

[↑ Back to docs](client_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](client_py_docs.md)

### `import`

```

from infinity_embedded.errors import ErrorCode as PyErrorCode
from infinity_embedded.common import LOCAL_INFINITY_PATH, LOCAL_INFINITY_CONFIG_PATH
```

[↑ Back to docs](client_py_docs.md)

### `import_data`

```

    def import_data(self, db_name: str, table_name: str, file_name: str, import_options):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `import_options`

```

    def import_data(self, db_name: str, table_name: str, file_name: str, import_options):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `index_comment`

```
                 comment=None,
                 table_name=None, index_name=None, index_type=None, index_comment=None, deleted_rows=0,
               ...
```

[↑ Back to docs](client_py_docs.md)

### `index_info`

```
    def convert_res(self, res, has_db_names=False, has_table_names=False, has_result_data=False, has_db_name=False,
                    has_index_name...
```

[↑ Back to docs](client_py_docs.md)

### `index_name`

```
class LocalQueryResult:
    def __init__(self, error_code: PyErrorCode, error_msg: str, db_names=None, table_names=None, index_names=None,
           ...
```

[↑ Back to docs](client_py_docs.md)

### `index_names`

```
class LocalQueryResult:
    def __init__(self, error_code: PyErrorCode, error_msg: str, db_names=None, table_names=None, index_names=None,
           ...
```

[↑ Back to docs](client_py_docs.md)

### `index_type`

```
                 comment=None,
                 table_name=None, index_name=None, index_type=None, index_comment=None, deleted_rows=0,
               ...
```

[↑ Back to docs](client_py_docs.md)

### `infinity`

```

from infinity_embedded.errors import ErrorCode as PyErrorCode
from infinity_embedded.common import LOCAL_INFINITY_PATH, LOCAL_INFINITY_CONFIG_PATH
```

[↑ Back to docs](client_py_docs.md)

### `infinity_embedded`

```

from infinity_embedded.errors import ErrorCode as PyErrorCode
from infinity_embedded.common import LOCAL_INFINITY_PATH, LOCAL_INFINITY_CONFIG_PATH
```

[↑ Back to docs](client_py_docs.md)

### `info_name`

```

    def show_info(self, info_name: str):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `inner_ex`

```
        retry = 0
        inner_ex = None
        while retry <= 2:
```

[↑ Back to docs](client_py_docs.md)

### `insert`

```

    def insert(self, db_name: str, table_name: str, fields):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `int`

```

    def show_segment(self, db_name: str, table_name: str, segment_id: int):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](client_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](client_py_docs.md)

### `LOCAL_INFINITY_CONFIG_PATH`

```
from infinity_embedded.errors import ErrorCode as PyErrorCode
from infinity_embedded.common import LOCAL_INFINITY_PATH, LOCAL_INFINITY_CONFIG_PATH
fro...
```

[↑ Back to docs](client_py_docs.md)

### `LOCAL_INFINITY_PATH`

```
from infinity_embedded.errors import ErrorCode as PyErrorCode
from infinity_embedded.common import LOCAL_INFINITY_PATH, LOCAL_INFINITY_CONFIG_PATH
fro...
```

[↑ Back to docs](client_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](client_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](client_py_docs.md)

### `List`

```
from infinity_embedded.embedded_infinity_ext import *
from typing import List

```

[↑ Back to docs](client_py_docs.md)

### `ListDatabases`

```
    def list_databases(self):
        return self.convert_res(self.client.ListDatabases(), has_db_names=True)

```

[↑ Back to docs](client_py_docs.md)

### `ListTableIndexes`

```
            raise Exception("Local infinity is not connected")
        return self.convert_res(self.client.ListTableIndexes(db_name, table_name), has_...
```

[↑ Back to docs](client_py_docs.md)

### `ListTables`

```
            raise Exception("Local infinity is not connected")
        return self.convert_res(self.client.ListTables(db_name), has_table_names=True)

```

[↑ Back to docs](client_py_docs.md)

### `Local`

```

class LocalQueryResult:
    def __init__(self, error_code: PyErrorCode, error_msg: str, db_names=None, table_names=None, index_names=None,
```

[↑ Back to docs](client_py_docs.md)

### `LocalConnect`

```
        Infinity.LocalInit(path, config_path)
        self.client = Infinity.LocalConnect()

```

[↑ Back to docs](client_py_docs.md)

### `LocalInfinityClient`

```

class LocalInfinityClient:
    def __init__(self, path: str = LOCAL_INFINITY_PATH, config_path=LOCAL_INFINITY_CONFIG_PATH):
```

[↑ Back to docs](client_py_docs.md)

### `LocalInit`

```
        self.path = path
        Infinity.LocalInit(path, config_path)
        self.client = Infinity.LocalConnect()
```

[↑ Back to docs](client_py_docs.md)

### `LocalQueryResult`

```

class LocalQueryResult:
    def __init__(self, error_code: PyErrorCode, error_msg: str, db_names=None, table_names=None, index_names=None,
```

[↑ Back to docs](client_py_docs.md)

### `LocalUnInit`

```
    def disconnect(self):
        Infinity.LocalUnInit()
        self.client = None
```

[↑ Back to docs](client_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](client_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](client_py_docs.md)

### `limit_expr`

```
               where_expr: WrapParsedExpr = None,
               limit_expr: WrapParsedExpr = None,
               offset_expr: WrapParsedExpr = None)...
```

[↑ Back to docs](client_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](client_py_docs.md)

### `list`

```

    def list_databases(self):
        return self.convert_res(self.client.ListDatabases(), has_db_names=True)
```

[↑ Back to docs](client_py_docs.md)

### `list_databases`

```

    def list_databases(self):
        return self.convert_res(self.client.ListDatabases(), has_db_names=True)
```

[↑ Back to docs](client_py_docs.md)

### `list_indexes`

```

    def list_indexes(self, db_name: str, table_name: str):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `list_tables`

```

    def list_tables(self, db_name: str):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)


## M

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](client_py_docs.md)


## N

### `None`

```
class LocalQueryResult:
    def __init__(self, error_code: PyErrorCode, error_msg: str, db_names=None, table_names=None, index_names=None,
           ...
```

[↑ Back to docs](client_py_docs.md)

### `names`

```
class LocalQueryResult:
    def __init__(self, error_code: PyErrorCode, error_msg: str, db_names=None, table_names=None, index_names=None,
           ...
```

[↑ Back to docs](client_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](client_py_docs.md)


## O

### `Optimize`

```

    def optimize(self, db_name: str, table_name: str, optimize_opt: WrapOptimizeOptions):
        return self.convert_res(self.client.Optimize(db_nam...
```

[↑ Back to docs](client_py_docs.md)

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](client_py_docs.md)

### `offset_expr`

```
               limit_expr: WrapParsedExpr = None,
               offset_expr: WrapParsedExpr = None):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `optimize`

```

    def optimize(self, db_name: str, table_name: str, optimize_opt: WrapOptimizeOptions):
        return self.convert_res(self.client.Optimize(db_nam...
```

[↑ Back to docs](client_py_docs.md)

### `optimize_opt`

```

    def optimize(self, db_name: str, table_name: str, optimize_opt: WrapOptimizeOptions):
        return self.convert_res(self.client.Optimize(db_nam...
```

[↑ Back to docs](client_py_docs.md)

### `order_by_list`

```
               highlight_list: list[WrapParsedExpr] = [],
               order_by_list: list[WrapOrderByExpr] = [],
               group_by_list: list...
```

[↑ Back to docs](client_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](client_py_docs.md)


## P

### `PyErrorCode`

```

from infinity_embedded.errors import ErrorCode as PyErrorCode
from infinity_embedded.common import LOCAL_INFINITY_PATH, LOCAL_INFINITY_CONFIG_PATH
```

[↑ Back to docs](client_py_docs.md)

### `path`

```
class LocalInfinityClient:
    def __init__(self, path: str = LOCAL_INFINITY_PATH, config_path=LOCAL_INFINITY_CONFIG_PATH):
        self.path = path
```

[↑ Back to docs](client_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](client_py_docs.md)

### `properties`

```
    def create_table(self, db_name: str, table_name: str, column_defs: list[WrapColumnDef],
                     conflict_type: ConflictType = Conflic...
```

[↑ Back to docs](client_py_docs.md)

### `python`

```

    # convert embedded_error code to python error code
    def convert_res(self, res, has_db_names=False, has_table_names=False, has_result_data=Fals...
```

[↑ Back to docs](client_py_docs.md)


## R

### `raise`

```
        if self.client is None:
            raise Exception("Local infinity is not connected")

```

[↑ Back to docs](client_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_py_docs.md)

### `res`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](client_py_docs.md)

### `reserved`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](client_py_docs.md)

### `result_data`

```
        self.index_names = index_names
        # self.result_data = result_data
        self.column_defs = column_defs
```

[↑ Back to docs](client_py_docs.md)

### `retry`

```
            raise Exception("Local infinity is not connected")
        retry = 0
        inner_ex = None
```

[↑ Back to docs](client_py_docs.md)

### `return`

```
        self.client = None
        return LocalQueryResult(PyErrorCode.OK, "")

```

[↑ Back to docs](client_py_docs.md)

### `rights`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](client_py_docs.md)


## S

### `Search`

```
               total_hits_count_flag: bool = False,
               search_expr: WrapSearchExpr = None,
               where_expr: WrapParsedExpr = Non...
```

[↑ Back to docs](client_py_docs.md)

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](client_py_docs.md)

### `ShowBlock`

```
            raise Exception("Local infinity is not connected")
        return self.convert_res(self.client.ShowBlocks(db_name, table_name, segment_id)...
```

[↑ Back to docs](client_py_docs.md)

### `ShowBlockColumn`

```
            raise Exception("Local infinity is not connected")
        return self.convert_res(self.client.ShowBlockColumn(db_name, table_name, segmen...
```

[↑ Back to docs](client_py_docs.md)

### `ShowBlocks`

```
            raise Exception("Local infinity is not connected")
        return self.convert_res(self.client.ShowBlocks(db_name, table_name, segment_id)...
```

[↑ Back to docs](client_py_docs.md)

### `ShowColumns`

```
            raise Exception("Local infinity is not connected")
        return self.convert_res(self.client.ShowColumns(db_name, table_name), has_resul...
```

[↑ Back to docs](client_py_docs.md)

### `ShowCurrentNode`

```
            raise Exception("Local infinity is not connected")
        return self.convert_res(self.client.ShowCurrentNode())

```

[↑ Back to docs](client_py_docs.md)

### `ShowDatabase`

```
    def show_database(self, db_name: str):
        return self.convert_res(self.client.ShowDatabase(db_name), has_db_name=True)

```

[↑ Back to docs](client_py_docs.md)

### `ShowIndex`

```
            raise Exception("Local infinity is not connected")
        return self.convert_res(self.client.ShowIndex(db_name, table_name, index_name),...
```

[↑ Back to docs](client_py_docs.md)

### `ShowInfo`

```

        return self.convert_res(self.client.ShowInfo(info_name))

```

[↑ Back to docs](client_py_docs.md)

### `ShowSegment`

```
            raise Exception("Local infinity is not connected")
        return self.convert_res(self.client.ShowSegments(db_name, table_name))

```

[↑ Back to docs](client_py_docs.md)

### `ShowSegments`

```
            raise Exception("Local infinity is not connected")
        return self.convert_res(self.client.ShowSegments(db_name, table_name))

```

[↑ Back to docs](client_py_docs.md)

### `ShowTable`

```
            raise Exception("Local infinity is not connected")
        return self.convert_res(self.client.ShowTable(db_name, table_name))

```

[↑ Back to docs](client_py_docs.md)

### `ShowTables`

```
            raise Exception("Local infinity is not connected")
        return self.convert_res(self.client.ShowTables(db_name), has_result_data=True)

```

[↑ Back to docs](client_py_docs.md)

### `search`

```

    def search(self,
               db_name: str,
```

[↑ Back to docs](client_py_docs.md)

### `search_expr`

```
               total_hits_count_flag: bool = False,
               search_expr: WrapSearchExpr = None,
               where_expr: WrapParsedExpr = Non...
```

[↑ Back to docs](client_py_docs.md)

### `segment_id`

```

    def show_segment(self, db_name: str, table_name: str, segment_id: int):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `select_list`

```
               table_name: str,
               select_list: list[WrapParsedExpr],
               highlight_list: list[WrapParsedExpr] = [],
```

[↑ Back to docs](client_py_docs.md)

### `self`

```
class LocalQueryResult:
    def __init__(self, error_code: PyErrorCode, error_msg: str, db_names=None, table_names=None, index_names=None,
           ...
```

[↑ Back to docs](client_py_docs.md)

### `show_block`

```

    def show_blocks(self, db_name: str, table_name: str, segment_id: int):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `show_block_column`

```

    def show_block_column(self, db_name: str, table_name: str, segment_id: int, block_id: int, column_id: int):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `show_blocks`

```

    def show_blocks(self, db_name: str, table_name: str, segment_id: int):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `show_columns`

```

    def show_columns(self, db_name: str, table_name: str):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `show_current_node`

```

    def show_current_node(self):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `show_database`

```

    def show_database(self, db_name: str):
        return self.convert_res(self.client.ShowDatabase(db_name), has_db_name=True)
```

[↑ Back to docs](client_py_docs.md)

### `show_index`

```

    def show_index(self, db_name: str, table_name: str, index_name: str):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `show_info`

```

    def show_info(self, info_name: str):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `show_segment`

```

    def show_segments(self, db_name: str, table_name: str):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `show_segments`

```

    def show_segments(self, db_name: str, table_name: str):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `show_table`

```

    def show_table(self, db_name: str, table_name: str):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `show_tables`

```

    def show_tables(self, db_name: str):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](client_py_docs.md)

### `store_dir`

```
    def __init__(self, error_code: PyErrorCode, error_msg: str, db_names=None, table_names=None, index_names=None,
                 column_defs=None, ...
```

[↑ Back to docs](client_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](client_py_docs.md)


## T

### `TOO_MANY_CONNECTIONS`

```
                retry += 1
        return PyErrorCode.TOO_MANY_CONNECTIONS, "insert failed with exception: " + str(inner_ex)

```

[↑ Back to docs](client_py_docs.md)

### `True`

```
    def list_databases(self):
        return self.convert_res(self.client.ListDatabases(), has_db_names=True)

```

[↑ Back to docs](client_py_docs.md)

### `table_count`

```
    def __init__(self, error_code: PyErrorCode, error_msg: str, db_names=None, table_names=None, index_names=None,
                 column_defs=None, ...
```

[↑ Back to docs](client_py_docs.md)

### `table_name`

```
class LocalQueryResult:
    def __init__(self, error_code: PyErrorCode, error_msg: str, db_names=None, table_names=None, index_names=None,
           ...
```

[↑ Back to docs](client_py_docs.md)

### `table_names`

```
class LocalQueryResult:
    def __init__(self, error_code: PyErrorCode, error_msg: str, db_names=None, table_names=None, index_names=None,
           ...
```

[↑ Back to docs](client_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](client_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](client_py_docs.md)

### `total_hits_count_flag`

```
               having_expr: WrapParsedExpr = None,
               total_hits_count_flag: bool = False,
               search_expr: WrapSearchExpr = No...
```

[↑ Back to docs](client_py_docs.md)

### `try`

```
            raise Exception("Local infinity is not connected")
        retry = 0
        inner_ex = None
```

[↑ Back to docs](client_py_docs.md)

### `typing`

```
from infinity_embedded.embedded_infinity_ext import *
from typing import List

```

[↑ Back to docs](client_py_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_py_docs.md)

### `Update`

```
            raise Exception("Local infinity is not connected")
        return self.convert_res(self.client.Update(db_name, table_name, where_expr, upd...
```

[↑ Back to docs](client_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](client_py_docs.md)

### `update`

```

    def update(self, db_name: str, table_name: str, where_expr, update_expr_array):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `update_expr_array`

```

    def update(self, db_name: str, table_name: str, where_expr, update_expr_array):
        if self.client is None:
```

[↑ Back to docs](client_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](client_py_docs.md)


## V

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](client_py_docs.md)

### `value`

```
        if has_db_names:
            return LocalQueryResult(PyErrorCode(res.error_code.value), res.error_msg, db_names=res.names)
        if has_tabl...
```

[↑ Back to docs](client_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](client_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](client_py_docs.md)

### `WrapColumnDef`

```

    def create_table(self, db_name: str, table_name: str, column_defs: list[WrapColumnDef],
                     conflict_type: ConflictType = Confli...
```

[↑ Back to docs](client_py_docs.md)

### `WrapCreateTableOptions`

```
            raise Exception("Local infinity is not connected")
        create_table_options = WrapCreateTableOptions()
        create_table_options.co...
```

[↑ Back to docs](client_py_docs.md)

### `WrapIndexInfo`

```

    def create_index(self, db_name: str, table_name: str, index_name: str, index_info: WrapIndexInfo,
                     conflict_type: ConflictTyp...
```

[↑ Back to docs](client_py_docs.md)

### `WrapOptimizeOptions`

```

    def optimize(self, db_name: str, table_name: str, optimize_opt: WrapOptimizeOptions):
        return self.convert_res(self.client.Optimize(db_nam...
```

[↑ Back to docs](client_py_docs.md)

### `WrapOrderByExpr`

```
               highlight_list: list[WrapParsedExpr] = [],
               order_by_list: list[WrapOrderByExpr] = [],
               group_by_list: list...
```

[↑ Back to docs](client_py_docs.md)

### `WrapParsedExpr`

```
               table_name: str,
               select_list: list[WrapParsedExpr],
               highlight_list: list[WrapParsedExpr] = [],
```

[↑ Back to docs](client_py_docs.md)

### `WrapSearchExpr`

```
               total_hits_count_flag: bool = False,
               search_expr: WrapSearchExpr = None,
               where_expr: WrapParsedExpr = Non...
```

[↑ Back to docs](client_py_docs.md)

### `where_expr`

```
               search_expr: WrapSearchExpr = None,
               where_expr: WrapParsedExpr = None,
               limit_expr: WrapParsedExpr = None,
```

[↑ Back to docs](client_py_docs.md)

### `while`

```
        inner_ex = None
        while retry <= 2:
            try:
```

[↑ Back to docs](client_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](client_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](client_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](client_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](client_py_docs.md)


## _

### `__del__`

```

    def __del__(self):
        if self.client is not None:
```

[↑ Back to docs](client_py_docs.md)

### `__init__`

```
class LocalQueryResult:
    def __init__(self, error_code: PyErrorCode, error_msg: str, db_names=None, table_names=None, index_names=None,
           ...
```

[↑ Back to docs](client_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
