# Keywords Index: client.py

**Source:** `python/infinity_sdk/infinity/remote_thrift/client.py`
**Total Keywords:** 379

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
    def add_columns(self, db_name: str, table_name: str, column_defs: list):
        return self.client.AddColumns(
            AddColumnsRequest(sess...
```

[↑ Back to docs](client_py_docs.md)

### `AddColumnsRequest`

```
        return self.client.AddColumns(
            AddColumnsRequest(session_id=self.session_id, db_name=db_name, table_name=table_name,
             ...
```

[↑ Back to docs](client_py_docs.md)

### `All`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](client_py_docs.md)

### `Already`

```
        if not self._is_connected:
            return CommonResponse(ErrorCode.OK, "Already disconnected")
        try:
```

[↑ Back to docs](client_py_docs.md)

### `AlterIndex`

```
    @retry_wrapper
    def alter_index(self, db_name: str, table_name: str, alter_index_opt: ttypes.AlterIndexOptions):
        return self.client.Alt...
```

[↑ Back to docs](client_py_docs.md)

### `AlterIndexOptions`

```
    @retry_wrapper
    def alter_index(self, db_name: str, table_name: str, alter_index_opt: ttypes.AlterIndexOptions):
        return self.client.Alt...
```

[↑ Back to docs](client_py_docs.md)

### `AlterIndexRequest`

```
        return self.client.AlterIndex(
            AlterIndexRequest(session_id=self.session_id, db_name=db_name, table_name=table_name,
             ...
```

[↑ Back to docs](client_py_docs.md)

### `Any`

```
from infinity.common import InfinityException
from typing import Any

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
    @retry_wrapper
    def add_columns(self, db_name: str, table_name: str, column_defs: list):
        return self.client.AddColumns(
```

[↑ Back to docs](client_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_py_docs.md)

### `alter_index`

```
    @retry_wrapper
    def alter_index(self, db_name: str, table_name: str, alter_index_opt: ttypes.AlterIndexOptions):
        return self.client.Alt...
```

[↑ Back to docs](client_py_docs.md)

### `alter_index_opt`

```
    @retry_wrapper
    def alter_index(self, db_name: str, table_name: str, alter_index_opt: ttypes.AlterIndexOptions):
        return self.client.Alt...
```

[↑ Back to docs](client_py_docs.md)

### `alter_index_options`

```
            AlterIndexRequest(session_id=self.session_id, db_name=db_name, table_name=table_name,
                              alter_index_options=al...
```

[↑ Back to docs](client_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](client_py_docs.md)

### `any`

```
    @retry_wrapper
    def set_config(self, config_name: str, config_value: any):
        if isinstance(config_value, str):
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

### `args`

```
        @wraps(func)
        def wrapper(self, *args, **kwargs):
            for i in range(self.try_times):
```

[↑ Back to docs](client_py_docs.md)

### `asctime`

```
        if not self.logger.handlers:
            formatter = logging.Formatter('%(asctime)s - %(threadName)s - %(levelname)s - %(message)s')
         ...
```

[↑ Back to docs](client_py_docs.md)

### `async`

```
            self.transport = None
        # self.transport = TTransport.TFramedTransport(TSocket.TSocket(self.uri.ip, self.uri.port))  # async
       ...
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
    @retry_wrapper
    def show_block(self, db_name: str, table_name: str, segment_id: int, block_id: int):
        return self.client.ShowBlock(
```

[↑ Back to docs](client_py_docs.md)

### `bool`

```
            value = ConfigValue(int_value=config_value)
        elif isinstance(config_value, bool):
            value = ConfigValue(bool_value=config...
```

[↑ Back to docs](client_py_docs.md)

### `bool_value`

```
        elif isinstance(config_value, bool):
            value = ConfigValue(bool_value=config_value)
        elif isinstance(config_value, double):
```

[↑ Back to docs](client_py_docs.md)

### `break`

```
                        ret = func(self, *args, **kwargs)
                        break
                except TTransportException as e:
```

[↑ Back to docs](client_py_docs.md)

### `but`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](client_py_docs.md)


## C

### `CLIENT_CLOSE`

```
        except Exception as e:
            res = CommonResponse(ErrorCode.CLIENT_CLOSE, str(e))
        self.transport.close()
```

[↑ Back to docs](client_py_docs.md)

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](client_py_docs.md)

### `Cleanup`

```
    def cleanup(self):
        return self.client.Cleanup(CommonRequest(session_id=self.session_id))

```

[↑ Back to docs](client_py_docs.md)

### `Client`

```

class ThriftInfinityClient:
    def __init__(self, uri: URI, *, try_times: int = TRY_TIMES, logger: logging.Logger = None):
```

[↑ Back to docs](client_py_docs.md)

### `Command`

```
    @retry_wrapper
    def command(self, command: ttypes.CommandRequest):
        command.session_id = self.session_id
```

[↑ Back to docs](client_py_docs.md)

### `CommandRequest`

```
    @retry_wrapper
    def command(self, command: ttypes.CommandRequest):
        command.session_id = self.session_id
```

[↑ Back to docs](client_py_docs.md)

### `CommonRequest`

```
        try:
            res = self.client.Disconnect(CommonRequest(session_id=self.session_id))
        except Exception as e:
```

[↑ Back to docs](client_py_docs.md)

### `CommonResponse`

```
            else:
                return CommonResponse(ErrorCode.TOO_MANY_CONNECTIONS, f"Try {self.try_times} times, but still failed")
            r...
```

[↑ Back to docs](client_py_docs.md)

### `Compact`

```
        self.protocol = TBinaryProtocol.TBinaryProtocol(self.transport)
        # self.protocol = TCompactProtocol.TCompactProtocol(self.transport)
  ...
```

[↑ Back to docs](client_py_docs.md)

### `CompactRequest`

```
    def compact(self, db_name: str, table_name: str):
        return self.client.Compact(CompactRequest(session_id=self.session_id, db_name=db_name, t...
```

[↑ Back to docs](client_py_docs.md)

### `ConfigValue`

```
        if isinstance(config_value, str):
            value = ConfigValue(string_value=config_value)
        elif isinstance(config_value, int):
```

[↑ Back to docs](client_py_docs.md)

### `Connect`

```
        # version: 0.6.0.dev7 and 0.6.0 and 0.6.1 and 0.6.2 and 0.6.3 and 0.6.4 and 0.6.5, client_version: 32
        res = self.client.Connect(Connec...
```

[↑ Back to docs](client_py_docs.md)

### `ConnectRequest`

```
        # version: 0.6.0.dev7 and 0.6.0 and 0.6.1 and 0.6.2 and 0.6.3 and 0.6.4 and 0.6.5, client_version: 32
        res = self.client.Connect(Connec...
```

[↑ Back to docs](client_py_docs.md)

### `Copyright`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](client_py_docs.md)

### `CreateConflict`

```
    @retry_wrapper
    def create_database(self, db_name: str, conflict_type: CreateConflict = CreateConflict.Error, comment: str = None):
        db_...
```

[↑ Back to docs](client_py_docs.md)

### `CreateDatabase`

```
            db_comment = comment
        return self.client.CreateDatabase(CreateDatabaseRequest(session_id=self.session_id,
                         ...
```

[↑ Back to docs](client_py_docs.md)

### `CreateDatabaseRequest`

```
            db_comment = comment
        return self.client.CreateDatabase(CreateDatabaseRequest(session_id=self.session_id,
                         ...
```

[↑ Back to docs](client_py_docs.md)

### `CreateDatabaseSnapshot`

```
    def create_database_snapshot(self, db_name: str, snapshot_name: str):
        return self.client.CreateDatabaseSnapshot(CreateDatabaseSnapshotRequ...
```

[↑ Back to docs](client_py_docs.md)

### `CreateDatabaseSnapshotRequest`

```
    def create_database_snapshot(self, db_name: str, snapshot_name: str):
        return self.client.CreateDatabaseSnapshot(CreateDatabaseSnapshotRequ...
```

[↑ Back to docs](client_py_docs.md)

### `CreateIndex`

```
                     conflict_type: CreateConflict = CreateConflict.Error, index_comment: str = ""):
        return self.client.CreateIndex(CreateInde...
```

[↑ Back to docs](client_py_docs.md)

### `CreateIndexRequest`

```
                     conflict_type: CreateConflict = CreateConflict.Error, index_comment: str = ""):
        return self.client.CreateIndex(CreateInde...
```

[↑ Back to docs](client_py_docs.md)

### `CreateOption`

```
                                                                db_comment=db_comment,
                                                               ...
```

[↑ Back to docs](client_py_docs.md)

### `CreateSystemSnapshot`

```
    def create_system_snapshot(self, snapshot_name: str):
        return self.client.CreateSystemSnapshot(CreateSystemSnapshotRequest(session_id=self....
```

[↑ Back to docs](client_py_docs.md)

### `CreateSystemSnapshotRequest`

```
    def create_system_snapshot(self, snapshot_name: str):
        return self.client.CreateSystemSnapshot(CreateSystemSnapshotRequest(session_id=self....
```

[↑ Back to docs](client_py_docs.md)

### `CreateTable`

```
                     conflict_type: CreateConflict = CreateConflict.Error, properties: list = None):
        return self.client.CreateTable(CreateTabl...
```

[↑ Back to docs](client_py_docs.md)

### `CreateTableRequest`

```
                     conflict_type: CreateConflict = CreateConflict.Error, properties: list = None):
        return self.client.CreateTable(CreateTabl...
```

[↑ Back to docs](client_py_docs.md)

### `CreateTableSnapshot`

```
    def create_table_snapshot(self, db_name: str, table_name: str, snapshot_name: str):
        return self.client.CreateTableSnapshot(CreateTableSnap...
```

[↑ Back to docs](client_py_docs.md)

### `CreateTableSnapshotRequest`

```
    def create_table_snapshot(self, db_name: str, table_name: str, snapshot_name: str):
        return self.client.CreateTableSnapshot(CreateTableSnap...
```

[↑ Back to docs](client_py_docs.md)

### `class`

```

class ThriftInfinityClient:
    def __init__(self, uri: URI, *, try_times: int = TRY_TIMES, logger: logging.Logger = None):
```

[↑ Back to docs](client_py_docs.md)

### `cleanup`

```
    @retry_wrapper
    def cleanup(self):
        return self.client.Cleanup(CommonRequest(session_id=self.session_id))
```

[↑ Back to docs](client_py_docs.md)

### `client`

```
        # self.protocol = TCompactProtocol.TCompactProtocol(self.transport)
        self.client = InfinityService.Client(self.protocol)
        self.t...
```

[↑ Back to docs](client_py_docs.md)

### `client_version`

```

        # version: 0.2.0.dev2, client_version: 1
        # version: 0.2.0.dev3, client_version: 2
```

[↑ Back to docs](client_py_docs.md)

### `close`

```
        if self.transport is not None:
            self.transport.close()
            self.transport = None
```

[↑ Back to docs](client_py_docs.md)

### `column_defs`

```
    @retry_wrapper
    def create_table(self, db_name: str, table_name: str, column_defs,
                     conflict_type: CreateConflict = CreateC...
```

[↑ Back to docs](client_py_docs.md)

### `column_id`

```
    @retry_wrapper
    def show_block_column(self, db_name: str, table_name: str, segment_id: int, block_id: int, column_id: int):
        return self...
```

[↑ Back to docs](client_py_docs.md)

### `column_names`

```
    @retry_wrapper
    def drop_columns(self, db_name: str, table_name: str, column_names: list):
        return self.client.DropColumns(
```

[↑ Back to docs](client_py_docs.md)

### `columns`

```
    @retry_wrapper
    def show_columns(self, db_name: str, table_name: str):
        return self.client.ShowColumns(ShowColumnsRequest(session_id=sel...
```

[↑ Back to docs](client_py_docs.md)

### `command`

```
    @retry_wrapper
    def command(self, command: ttypes.CommandRequest):
        command.session_id = self.session_id
```

[↑ Back to docs](client_py_docs.md)

### `comment`

```
    @retry_wrapper
    def create_database(self, db_name: str, conflict_type: CreateConflict = CreateConflict.Error, comment: str = None):
        db_...
```

[↑ Back to docs](client_py_docs.md)

### `common`

```
from infinity.errors import ErrorCode
from infinity.common import InfinityException
from typing import Any
```

[↑ Back to docs](client_py_docs.md)

### `compact`

```
    @retry_wrapper
    def compact(self, db_name: str, table_name: str):
        return self.client.Compact(CompactRequest(session_id=self.session_id,...
```

[↑ Back to docs](client_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](client_py_docs.md)

### `config_name`

```
    @retry_wrapper
    def set_config(self, config_name: str, config_value: any):
        if isinstance(config_value, str):
```

[↑ Back to docs](client_py_docs.md)

### `config_value`

```
    @retry_wrapper
    def set_config(self, config_name: str, config_value: any):
        if isinstance(config_value, str):
```

[↑ Back to docs](client_py_docs.md)

### `conflict_type`

```
    @retry_wrapper
    def create_database(self, db_name: str, conflict_type: CreateConflict = CreateConflict.Error, comment: str = None):
        db_...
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
    @retry_wrapper
    def create_database(self, db_name: str, conflict_type: CreateConflict = CreateConflict.Error, comment: str = None):
        db_...
```

[↑ Back to docs](client_py_docs.md)

### `create_database_snapshot`

```
    @retry_wrapper
    def create_database_snapshot(self, db_name: str, snapshot_name: str):
        return self.client.CreateDatabaseSnapshot(CreateD...
```

[↑ Back to docs](client_py_docs.md)

### `create_index`

```
    @retry_wrapper
    def create_index(self, db_name: str, table_name: str, index_name: str, index_info: IndexInfo,
                     conflict_typ...
```

[↑ Back to docs](client_py_docs.md)

### `create_option`

```
                                                                db_comment=db_comment,
                                                               ...
```

[↑ Back to docs](client_py_docs.md)

### `create_system_snapshot`

```
    @retry_wrapper
    def create_system_snapshot(self, snapshot_name: str):
        return self.client.CreateSystemSnapshot(CreateSystemSnapshotReque...
```

[↑ Back to docs](client_py_docs.md)

### `create_table`

```
    @retry_wrapper
    def create_table(self, db_name: str, table_name: str, column_defs,
                     conflict_type: CreateConflict = CreateC...
```

[↑ Back to docs](client_py_docs.md)

### `create_table_snapshot`

```
    @retry_wrapper
    def create_table_snapshot(self, db_name: str, table_name: str, snapshot_name: str):
        return self.client.CreateTableSnaps...
```

[↑ Back to docs](client_py_docs.md)


## D

### `DEBUG`

```
        self.logger = logging.getLogger("ThriftInfinityClient")
        self.logger.setLevel(logging.DEBUG)
        if not self.logger.handlers:
```

[↑ Back to docs](client_py_docs.md)

### `Delete`

```
    def delete(self, db_name: str, table_name: str, where_expr):
        return self.client.Delete(DeleteRequest(session_id=self.session_id,
         ...
```

[↑ Back to docs](client_py_docs.md)

### `DeleteRequest`

```
    def delete(self, db_name: str, table_name: str, where_expr):
        return self.client.Delete(DeleteRequest(session_id=self.session_id,
         ...
```

[↑ Back to docs](client_py_docs.md)

### `Disconnect`

```
        try:
            res = self.client.Disconnect(CommonRequest(session_id=self.session_id))
        except Exception as e:
```

[↑ Back to docs](client_py_docs.md)

### `DropColumns`

```
    def drop_columns(self, db_name: str, table_name: str, column_names: list):
        return self.client.DropColumns(
            DropColumnsRequest(...
```

[↑ Back to docs](client_py_docs.md)

### `DropColumnsRequest`

```
        return self.client.DropColumns(
            DropColumnsRequest(session_id=self.session_id, db_name=db_name, table_name=table_name,
           ...
```

[↑ Back to docs](client_py_docs.md)

### `DropConflict`

```
    @retry_wrapper
    def drop_database(self, db_name: str, conflict_type: DropConflict = DropConflict.Error):
        return self.client.DropDatabas...
```

[↑ Back to docs](client_py_docs.md)

### `DropDatabase`

```
    def drop_database(self, db_name: str, conflict_type: DropConflict = DropConflict.Error):
        return self.client.DropDatabase(DropDatabaseReque...
```

[↑ Back to docs](client_py_docs.md)

### `DropDatabaseRequest`

```
    def drop_database(self, db_name: str, conflict_type: DropConflict = DropConflict.Error):
        return self.client.DropDatabase(DropDatabaseReque...
```

[↑ Back to docs](client_py_docs.md)

### `DropIndex`

```
                   conflict_type: DropConflict = DropConflict.Error):
        return self.client.DropIndex(DropIndexRequest(session_id=self.session_id...
```

[↑ Back to docs](client_py_docs.md)

### `DropIndexRequest`

```
                   conflict_type: DropConflict = DropConflict.Error):
        return self.client.DropIndex(DropIndexRequest(session_id=self.session_id...
```

[↑ Back to docs](client_py_docs.md)

### `DropOption`

```
                                                            db_name=db_name,
                                                            drop_option=D...
```

[↑ Back to docs](client_py_docs.md)

### `DropSnapshot`

```
    def drop_snapshot(self, snapshot_name: str):
        return self.client.DropSnapshot(DropSnapshotRequest(session_id=self.session_id,
             ...
```

[↑ Back to docs](client_py_docs.md)

### `DropSnapshotRequest`

```
    def drop_snapshot(self, snapshot_name: str):
        return self.client.DropSnapshot(DropSnapshotRequest(session_id=self.session_id,
             ...
```

[↑ Back to docs](client_py_docs.md)

### `DropTable`

```
    def drop_table(self, db_name: str, table_name: str, conflict_type: DropConflict = DropConflict.Error):
        return self.client.DropTable(DropTa...
```

[↑ Back to docs](client_py_docs.md)

### `DropTableRequest`

```
    def drop_table(self, db_name: str, table_name: str, conflict_type: DropConflict = DropConflict.Error):
        return self.client.DropTable(DropTa...
```

[↑ Back to docs](client_py_docs.md)

### `DumpIndex`

```
    def dump_index(self, db_name: str, table_name: str, index_name: str):
        return self.client.DumpIndex(DumpIndexRequest(session_id=self.sessio...
```

[↑ Back to docs](client_py_docs.md)

### `DumpIndexRequest`

```
    def dump_index(self, db_name: str, table_name: str, index_name: str):
        return self.client.DumpIndex(DumpIndexRequest(session_id=self.sessio...
```

[↑ Back to docs](client_py_docs.md)

### `db_comment`

```
    def create_database(self, db_name: str, conflict_type: CreateConflict = CreateConflict.Error, comment: str = None):
        db_comment: str
      ...
```

[↑ Back to docs](client_py_docs.md)

### `db_name`

```
    @retry_wrapper
    def create_database(self, db_name: str, conflict_type: CreateConflict = CreateConflict.Error, comment: str = None):
        db_...
```

[↑ Back to docs](client_py_docs.md)

### `debug`

```
                            self.session_i += 1
                            self.logger.debug(
                                f"Tried {i} times, sess...
```

[↑ Back to docs](client_py_docs.md)

### `def`

```
class ThriftInfinityClient:
    def __init__(self, uri: URI, *, try_times: int = TRY_TIMES, logger: logging.Logger = None):
        self.lock = rwlock...
```

[↑ Back to docs](client_py_docs.md)

### `delete`

```
    @retry_wrapper
    def delete(self, db_name: str, table_name: str, where_expr):
        return self.client.Delete(DeleteRequest(session_id=self.se...
```

[↑ Back to docs](client_py_docs.md)

### `dev1`

```
        # version: 0.2.1, client_version: 10
        # version: 0.3.0.dev1, client_version: 11
        # version: 0.3.0.dev3, client_version: 12
```

[↑ Back to docs](client_py_docs.md)

### `dev2`

```

        # version: 0.2.0.dev2, client_version: 1
        # version: 0.2.0.dev3, client_version: 2
```

[↑ Back to docs](client_py_docs.md)

### `dev3`

```
        # version: 0.2.0.dev2, client_version: 1
        # version: 0.2.0.dev3, client_version: 2
        # version: 0.2.0.dev4, client_version: 3
```

[↑ Back to docs](client_py_docs.md)

### `dev4`

```
        # version: 0.2.0.dev3, client_version: 2
        # version: 0.2.0.dev4, client_version: 3
        # version: 0.2.0.dev5, client_version: 4
```

[↑ Back to docs](client_py_docs.md)

### `dev5`

```
        # version: 0.2.0.dev4, client_version: 3
        # version: 0.2.0.dev5, client_version: 4
        # version: 0.2.0.dev6, client_version: 5
```

[↑ Back to docs](client_py_docs.md)

### `dev6`

```
        # version: 0.2.0.dev5, client_version: 4
        # version: 0.2.0.dev6, client_version: 5
        # version: 0.2.0.dev7, client_version: 6
```

[↑ Back to docs](client_py_docs.md)

### `dev7`

```
        # version: 0.2.0.dev6, client_version: 5
        # version: 0.2.0.dev7, client_version: 6
        # version: 0.2.0.dev8, client_version: 7
```

[↑ Back to docs](client_py_docs.md)

### `dev8`

```
        # version: 0.2.0.dev7, client_version: 6
        # version: 0.2.0.dev8, client_version: 7
        # version: 0.2.0, client_version: 8
```

[↑ Back to docs](client_py_docs.md)

### `dict`

```
    @retry_wrapper
    def export_data(self, db_name: str, table_name: str, file_name: str, export_options: dict, columns: list[str]):
        return ...
```

[↑ Back to docs](client_py_docs.md)

### `disconnect`

```
        if self._is_connected:
            self.disconnect()

```

[↑ Back to docs](client_py_docs.md)

### `disconnected`

```
        if not self._is_connected:
            return CommonResponse(ErrorCode.OK, "Already disconnected")
        try:
```

[↑ Back to docs](client_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](client_py_docs.md)

### `double`

```
            value = ConfigValue(bool_value=config_value)
        elif isinstance(config_value, double):
            value = ConfigValue(double_value=c...
```

[↑ Back to docs](client_py_docs.md)

### `double_value`

```
        elif isinstance(config_value, double):
            value = ConfigValue(double_value=config_value)
        else:
```

[↑ Back to docs](client_py_docs.md)

### `drop_columns`

```
    @retry_wrapper
    def drop_columns(self, db_name: str, table_name: str, column_names: list):
        return self.client.DropColumns(
```

[↑ Back to docs](client_py_docs.md)

### `drop_database`

```
    @retry_wrapper
    def drop_database(self, db_name: str, conflict_type: DropConflict = DropConflict.Error):
        return self.client.DropDatabas...
```

[↑ Back to docs](client_py_docs.md)

### `drop_index`

```
    @retry_wrapper
    def drop_index(self, db_name: str, table_name: str, index_name: str,
                   conflict_type: DropConflict = DropConfl...
```

[↑ Back to docs](client_py_docs.md)

### `drop_option`

```
                                                            db_name=db_name,
                                                            drop_option=D...
```

[↑ Back to docs](client_py_docs.md)

### `drop_snapshot`

```
    @retry_wrapper
    def drop_snapshot(self, snapshot_name: str):
        return self.client.DropSnapshot(DropSnapshotRequest(session_id=self.sessio...
```

[↑ Back to docs](client_py_docs.md)

### `drop_table`

```
    @retry_wrapper
    def drop_table(self, db_name: str, table_name: str, conflict_type: DropConflict = DropConflict.Error):
        return self.clie...
```

[↑ Back to docs](client_py_docs.md)

### `dump_index`

```
    @retry_wrapper
    def dump_index(self, db_name: str, table_name: str, index_name: str):
        return self.client.DumpIndex(DumpIndexRequest(ses...
```

[↑ Back to docs](client_py_docs.md)


## E

### `Error`

```
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
from infinity.errors import ErrorCode
from infinity.common import InfinityException
```

[↑ Back to docs](client_py_docs.md)

### `ErrorCode`

```
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
from infinity.errors import ErrorCode
from infinity.common import InfinityException
```

[↑ Back to docs](client_py_docs.md)

### `Exception`

```
from thrift.transport import TSocket
from thrift.transport.TTransport import TTransportException

```

[↑ Back to docs](client_py_docs.md)

### `Explain`

```
                where_expr, group_by_list, limit_expr, offset_expr, explain_type):
        return self.client.Explain(ExplainRequest(session_id=self.s...
```

[↑ Back to docs](client_py_docs.md)

### `ExplainRequest`

```
                where_expr, group_by_list, limit_expr, offset_expr, explain_type):
        return self.client.Explain(ExplainRequest(session_id=self.s...
```

[↑ Back to docs](client_py_docs.md)

### `Export`

```
    def export_data(self, db_name: str, table_name: str, file_name: str, export_options: dict, columns: list[str]):
        return self.client.Export(...
```

[↑ Back to docs](client_py_docs.md)

### `ExportRequest`

```
    def export_data(self, db_name: str, table_name: str, file_name: str, export_options: dict, columns: list[str]):
        return self.client.Export(...
```

[↑ Back to docs](client_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](client_py_docs.md)

### `elif`

```
            value = ConfigValue(string_value=config_value)
        elif isinstance(config_value, int):
            value = ConfigValue(int_value=confi...
```

[↑ Back to docs](client_py_docs.md)

### `else`

```
                    raise
            else:
                return CommonResponse(ErrorCode.TOO_MANY_CONNECTIONS, f"Try {self.try_times} times, but st...
```

[↑ Back to docs](client_py_docs.md)

### `error_code`

```
        res = self.client.Connect(ConnectRequest(client_version=32))  # 0.6.5
        if res.error_code != 0:
            raise InfinityException(res....
```

[↑ Back to docs](client_py_docs.md)

### `error_msg`

```
        if res.error_code != 0:
            raise InfinityException(res.error_code, res.error_msg)
        self.session_id = res.session_id
```

[↑ Back to docs](client_py_docs.md)

### `errors`

```
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
from infinity.errors import ErrorCode
from infinity.common import InfinityException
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
                            self.logger.debug(
                                f"Tried {i} times, session_id: {self.session_id}, session_i: {self.sess...
```

[↑ Back to docs](client_py_docs.md)

### `explain`

```
    @retry_wrapper
    def explain(self, db_name: str, table_name: str, select_list, highlight_list, search_expr,
                where_expr, group_by...
```

[↑ Back to docs](client_py_docs.md)

### `explain_type`

```
    def explain(self, db_name: str, table_name: str, select_list, highlight_list, search_expr,
                where_expr, group_by_list, limit_expr, ...
```

[↑ Back to docs](client_py_docs.md)

### `export_data`

```
    @retry_wrapper
    def export_data(self, db_name: str, table_name: str, file_name: str, export_options: dict, columns: list[str]):
        return ...
```

[↑ Back to docs](client_py_docs.md)

### `export_option`

```
    @retry_wrapper
    def export_data(self, db_name: str, table_name: str, file_name: str, export_options: dict, columns: list[str]):
        return ...
```

[↑ Back to docs](client_py_docs.md)

### `export_options`

```
    @retry_wrapper
    def export_data(self, db_name: str, table_name: str, file_name: str, export_options: dict, columns: list[str]):
        return ...
```

[↑ Back to docs](client_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](client_py_docs.md)


## F

### `False`

```
        self.transport.close()
        self._is_connected = False
        return res
```

[↑ Back to docs](client_py_docs.md)

### `Field`

```
    @retry_wrapper
    def insert(self, db_name: str, table_name: str, fields: list[Field]):
        return self.client.Insert(
```

[↑ Back to docs](client_py_docs.md)

### `Flush`

```
    @retry_wrapper
    def flush(self, flush_request: ttypes.FlushRequest):
        flush_request.session_id = self.session_id
```

[↑ Back to docs](client_py_docs.md)

### `FlushRequest`

```
    @retry_wrapper
    def flush(self, flush_request: ttypes.FlushRequest):
        flush_request.session_id = self.session_id
```

[↑ Back to docs](client_py_docs.md)

### `Formatter`

```
        if not self.logger.handlers:
            formatter = logging.Formatter('%(asctime)s - %(threadName)s - %(levelname)s - %(message)s')
         ...
```

[↑ Back to docs](client_py_docs.md)

### `failed`

```
            else:
                return CommonResponse(ErrorCode.TOO_MANY_CONNECTIONS, f"Try {self.try_times} times, but still failed")
            r...
```

[↑ Back to docs](client_py_docs.md)

### `fields`

```
    @retry_wrapper
    def insert(self, db_name: str, table_name: str, fields: list[Field]):
        return self.client.Insert(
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
    @retry_wrapper
    def import_data(self, db_name: str, table_name: str, file_name: str, import_options):
        return self.client.Import(ImportR...
```

[↑ Back to docs](client_py_docs.md)

### `flush`

```
    @retry_wrapper
    def flush(self, flush_request: ttypes.FlushRequest):
        flush_request.session_id = self.session_id
```

[↑ Back to docs](client_py_docs.md)

### `flush_request`

```
    @retry_wrapper
    def flush(self, flush_request: ttypes.FlushRequest):
        flush_request.session_id = self.session_id
```

[↑ Back to docs](client_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](client_py_docs.md)

### `formatter`

```
        if not self.logger.handlers:
            formatter = logging.Formatter('%(asctime)s - %(threadName)s - %(levelname)s - %(message)s')
         ...
```

[↑ Back to docs](client_py_docs.md)

### `from`

```
import logging
from functools import wraps
from readerwriterlock import rwlock
```

[↑ Back to docs](client_py_docs.md)

### `func`

```
import logging
from functools import wraps
from readerwriterlock import rwlock
```

[↑ Back to docs](client_py_docs.md)

### `functools`

```
import logging
from functools import wraps
from readerwriterlock import rwlock
```

[↑ Back to docs](client_py_docs.md)


## G

### `GetDatabase`

```
    def get_database(self, db_name: str):
        return self.client.GetDatabase(GetDatabaseRequest(session_id=self.session_id,
                      ...
```

[↑ Back to docs](client_py_docs.md)

### `GetDatabaseRequest`

```
    def get_database(self, db_name: str):
        return self.client.GetDatabase(GetDatabaseRequest(session_id=self.session_id,
                      ...
```

[↑ Back to docs](client_py_docs.md)

### `GetTable`

```
    def get_table(self, db_name: str, table_name: str):
        return self.client.GetTable(GetTableRequest(session_id=self.session_id,
              ...
```

[↑ Back to docs](client_py_docs.md)

### `GetTableRequest`

```
    def get_table(self, db_name: str, table_name: str):
        return self.client.GetTable(GetTableRequest(session_id=self.session_id,
              ...
```

[↑ Back to docs](client_py_docs.md)

### `gen_rlock`

```
                try:
                    with self.lock.gen_rlock():
                        old_session_i = self.session_i
```

[↑ Back to docs](client_py_docs.md)

### `gen_wlock`

```
                except TTransportException as e:
                    with self.lock.gen_wlock():
                        if old_session_i == self.sess...
```

[↑ Back to docs](client_py_docs.md)

### `get_database`

```
    @retry_wrapper
    def get_database(self, db_name: str):
        return self.client.GetDatabase(GetDatabaseRequest(session_id=self.session_id,
```

[↑ Back to docs](client_py_docs.md)

### `get_table`

```
    @retry_wrapper
    def get_table(self, db_name: str, table_name: str):
        return self.client.GetTable(GetTableRequest(session_id=self.session...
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
    def select(self, db_name: str, table_name: str, select_list, highlight_list, search_expr,
               where_expr, group_by_list, having_expr, l...
```

[↑ Back to docs](client_py_docs.md)


## H

### `handlers`

```
        self.logger.setLevel(logging.DEBUG)
        if not self.logger.handlers:
            formatter = logging.Formatter('%(asctime)s - %(threadName...
```

[↑ Back to docs](client_py_docs.md)

### `having_expr`

```
    def select(self, db_name: str, table_name: str, select_list, highlight_list, search_expr,
               where_expr, group_by_list, having_expr, l...
```

[↑ Back to docs](client_py_docs.md)

### `highlight_list`

```
    @retry_wrapper
    def select(self, db_name: str, table_name: str, select_list, highlight_list, search_expr,
               where_expr, group_by_l...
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
    def import_data(self, db_name: str, table_name: str, file_name: str, import_options):
        return self.client.Import(ImportRequest(session_id=s...
```

[↑ Back to docs](client_py_docs.md)

### `ImportRequest`

```
    def import_data(self, db_name: str, table_name: str, file_name: str, import_options):
        return self.client.Import(ImportRequest(session_id=s...
```

[↑ Back to docs](client_py_docs.md)

### `Inc`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](client_py_docs.md)

### `IndexInfo`

```
    @retry_wrapper
    def create_index(self, db_name: str, table_name: str, index_name: str, index_info: IndexInfo,
                     conflict_typ...
```

[↑ Back to docs](client_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](client_py_docs.md)

### `InfinityException`

```
from infinity.errors import ErrorCode
from infinity.common import InfinityException
from typing import Any
```

[↑ Back to docs](client_py_docs.md)

### `InfinityService`

```
        # self.protocol = TCompactProtocol.TCompactProtocol(self.transport)
        self.client = InfinityService.Client(self.protocol)
        self.t...
```

[↑ Back to docs](client_py_docs.md)

### `Insert`

```
    def insert(self, db_name: str, table_name: str, fields: list[Field]):
        return self.client.Insert(
            InsertRequest(
```

[↑ Back to docs](client_py_docs.md)

### `InsertRequest`

```
        return self.client.Insert(
            InsertRequest(
                session_id=self.session_id,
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

import logging
from functools import wraps
```

[↑ Back to docs](client_py_docs.md)

### `import_data`

```
    @retry_wrapper
    def import_data(self, db_name: str, table_name: str, file_name: str, import_options):
        return self.client.Import(ImportR...
```

[↑ Back to docs](client_py_docs.md)

### `import_option`

```
    @retry_wrapper
    def import_data(self, db_name: str, table_name: str, file_name: str, import_options):
        return self.client.Import(ImportR...
```

[↑ Back to docs](client_py_docs.md)

### `import_options`

```
    @retry_wrapper
    def import_data(self, db_name: str, table_name: str, file_name: str, import_options):
        return self.client.Import(ImportR...
```

[↑ Back to docs](client_py_docs.md)

### `index_comment`

```
    def create_index(self, db_name: str, table_name: str, index_name: str, index_info: IndexInfo,
                     conflict_type: CreateConflict =...
```

[↑ Back to docs](client_py_docs.md)

### `index_info`

```
    @retry_wrapper
    def create_index(self, db_name: str, table_name: str, index_name: str, index_info: IndexInfo,
                     conflict_typ...
```

[↑ Back to docs](client_py_docs.md)

### `index_name`

```
    @retry_wrapper
    def create_index(self, db_name: str, table_name: str, index_name: str, index_info: IndexInfo,
                     conflict_typ...
```

[↑ Back to docs](client_py_docs.md)

### `infinity`

```

from infinity import URI
from infinity.remote_thrift.infinity_thrift_rpc import *
```

[↑ Back to docs](client_py_docs.md)

### `infinity_thrift_rpc`

```
from infinity import URI
from infinity.remote_thrift.infinity_thrift_rpc import *
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
```

[↑ Back to docs](client_py_docs.md)

### `insert`

```
    @retry_wrapper
    def insert(self, db_name: str, table_name: str, fields: list[Field]):
        return self.client.Insert(
```

[↑ Back to docs](client_py_docs.md)

### `int`

```
class ThriftInfinityClient:
    def __init__(self, uri: URI, *, try_times: int = TRY_TIMES, logger: logging.Logger = None):
        self.lock = rwlock...
```

[↑ Back to docs](client_py_docs.md)

### `int_value`

```
        elif isinstance(config_value, int):
            value = ConfigValue(int_value=config_value)
        elif isinstance(config_value, bool):
```

[↑ Back to docs](client_py_docs.md)

### `isinstance`

```
    def set_config(self, config_name: str, config_value: any):
        if isinstance(config_value, str):
            value = ConfigValue(string_value=...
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

### `kwargs`

```
        @wraps(func)
        def wrapper(self, *args, **kwargs):
            for i in range(self.try_times):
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

### `ListDatabase`

```
    def list_databases(self):
        return self.client.ListDatabase(ListDatabaseRequest(session_id=self.session_id))

```

[↑ Back to docs](client_py_docs.md)

### `ListDatabaseRequest`

```
    def list_databases(self):
        return self.client.ListDatabase(ListDatabaseRequest(session_id=self.session_id))

```

[↑ Back to docs](client_py_docs.md)

### `ListIndex`

```
    def list_indexes(self, db_name: str, table_name: str):
        return self.client.ListIndex(ListIndexRequest(session_id=self.session_id,
         ...
```

[↑ Back to docs](client_py_docs.md)

### `ListIndexRequest`

```
    def list_indexes(self, db_name: str, table_name: str):
        return self.client.ListIndex(ListIndexRequest(session_id=self.session_id,
         ...
```

[↑ Back to docs](client_py_docs.md)

### `ListSnapshots`

```
    def list_snapshots(self):
        return self.client.ListSnapshots(ListSnapshotsRequest(session_id=self.session_id))

```

[↑ Back to docs](client_py_docs.md)

### `ListSnapshotsRequest`

```
    def list_snapshots(self):
        return self.client.ListSnapshots(ListSnapshotsRequest(session_id=self.session_id))

```

[↑ Back to docs](client_py_docs.md)

### `ListTable`

```
    def list_tables(self, db_name: str):
        return self.client.ListTable(ListTableRequest(session_id=self.session_id,
                           ...
```

[↑ Back to docs](client_py_docs.md)

### `ListTableRequest`

```
    def list_tables(self, db_name: str):
        return self.client.ListTable(ListTableRequest(session_id=self.session_id,
                           ...
```

[↑ Back to docs](client_py_docs.md)

### `Logger`

```
class ThriftInfinityClient:
    def __init__(self, uri: URI, *, try_times: int = TRY_TIMES, logger: logging.Logger = None):
        self.lock = rwlock...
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

### `levelname`

```
        if not self.logger.handlers:
            formatter = logging.Formatter('%(asctime)s - %(threadName)s - %(levelname)s - %(message)s')
         ...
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
    def select(self, db_name: str, table_name: str, select_list, highlight_list, search_expr,
               where_expr, group_by_list, having_expr, l...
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
    @retry_wrapper
    def list_databases(self):
        return self.client.ListDatabase(ListDatabaseRequest(session_id=self.session_id))
```

[↑ Back to docs](client_py_docs.md)

### `list_databases`

```
    @retry_wrapper
    def list_databases(self):
        return self.client.ListDatabase(ListDatabaseRequest(session_id=self.session_id))
```

[↑ Back to docs](client_py_docs.md)

### `list_indexes`

```
    @retry_wrapper
    def list_indexes(self, db_name: str, table_name: str):
        return self.client.ListIndex(ListIndexRequest(session_id=self.se...
```

[↑ Back to docs](client_py_docs.md)

### `list_snapshots`

```
    @retry_wrapper
    def list_snapshots(self):
        return self.client.ListSnapshots(ListSnapshotsRequest(session_id=self.session_id))
```

[↑ Back to docs](client_py_docs.md)

### `list_tables`

```
    @retry_wrapper
    def list_tables(self, db_name: str):
        return self.client.ListTable(ListTableRequest(session_id=self.session_id,
```

[↑ Back to docs](client_py_docs.md)

### `lock`

```
from functools import wraps
from readerwriterlock import rwlock

```

[↑ Back to docs](client_py_docs.md)

### `logger`

```
class ThriftInfinityClient:
    def __init__(self, uri: URI, *, try_times: int = TRY_TIMES, logger: logging.Logger = None):
        self.lock = rwlock...
```

[↑ Back to docs](client_py_docs.md)

### `logging`

```

import logging
from functools import wraps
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

### `message`

```
        if not self.logger.handlers:
            formatter = logging.Formatter('%(asctime)s - %(threadName)s - %(levelname)s - %(message)s')
         ...
```

[↑ Back to docs](client_py_docs.md)


## N

### `None`

```
class ThriftInfinityClient:
    def __init__(self, uri: URI, *, try_times: int = TRY_TIMES, logger: logging.Logger = None):
        self.lock = rwlock...
```

[↑ Back to docs](client_py_docs.md)

### `new_table_name`

```
    @retry_wrapper
    def rename_table(self, db_name: str, table_name: str, new_table_name: str):
        return self.client.RenameTable(RenameTableR...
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
    def optimize(self, db_name: str, table_name: str):
        return self.client.Optimize(OptimizeRequest(session_id=self.session_id, db_name=db_name...
```

[↑ Back to docs](client_py_docs.md)

### `OptimizeRequest`

```
    def optimize(self, db_name: str, table_name: str):
        return self.client.Optimize(OptimizeRequest(session_id=self.session_id, db_name=db_name...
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
    def select(self, db_name: str, table_name: str, select_list, highlight_list, search_expr,
               where_expr, group_by_list, having_expr, l...
```

[↑ Back to docs](client_py_docs.md)

### `old_session_i`

```
                    with self.lock.gen_rlock():
                        old_session_i = self.session_i
                        ret = func(self, *args,...
```

[↑ Back to docs](client_py_docs.md)

### `open`

```
        self.client = InfinityService.Client(self.protocol)
        self.transport.open()

```

[↑ Back to docs](client_py_docs.md)

### `optimize`

```
    @retry_wrapper
    def optimize(self, db_name: str, table_name: str):
        return self.client.Optimize(OptimizeRequest(session_id=self.session_...
```

[↑ Back to docs](client_py_docs.md)

### `order_by_list`

```
    def select(self, db_name: str, table_name: str, select_list, highlight_list, search_expr,
               where_expr, group_by_list, having_expr, l...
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

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](client_py_docs.md)

### `port`

```

import logging
from functools import wraps
```

[↑ Back to docs](client_py_docs.md)

### `properties`

```
    def create_table(self, db_name: str, table_name: str, column_defs,
                     conflict_type: CreateConflict = CreateConflict.Error, prop...
```

[↑ Back to docs](client_py_docs.md)

### `protocol`

```

from thrift.protocol import TBinaryProtocol
from thrift.transport import TSocket
```

[↑ Back to docs](client_py_docs.md)


## R

### `RWLockRead`

```
    def __init__(self, uri: URI, *, try_times: int = TRY_TIMES, logger: logging.Logger = None):
        self.lock = rwlock.RWLockRead()

```

[↑ Back to docs](client_py_docs.md)

### `RenameTable`

```
    def rename_table(self, db_name: str, table_name: str, new_table_name: str):
        return self.client.RenameTable(RenameTableRequest(session_id=s...
```

[↑ Back to docs](client_py_docs.md)

### `RenameTableRequest`

```
    def rename_table(self, db_name: str, table_name: str, new_table_name: str):
        return self.client.RenameTable(RenameTableRequest(session_id=s...
```

[↑ Back to docs](client_py_docs.md)

### `RestoreSnapshot`

```
    def restore_snapshot(self, snapshot_name: str, scope: str):
        return self.client.RestoreSnapshot(RestoreSnapshotRequest(session_id=self.sess...
```

[↑ Back to docs](client_py_docs.md)

### `RestoreSnapshotRequest`

```
    def restore_snapshot(self, snapshot_name: str, scope: str):
        return self.client.RestoreSnapshot(RestoreSnapshotRequest(session_id=self.sess...
```

[↑ Back to docs](client_py_docs.md)

### `RestoreTableSnapshot`

```
    def restore_table_snapshot(self, db_name: str, snapshot_name: str):
        return self.client.RestoreTableSnapshot(RestoreTableSnapshotRequest(se...
```

[↑ Back to docs](client_py_docs.md)

### `RestoreTableSnapshotRequest`

```
    def restore_table_snapshot(self, db_name: str, snapshot_name: str):
        return self.client.RestoreTableSnapshot(RestoreTableSnapshotRequest(se...
```

[↑ Back to docs](client_py_docs.md)

### `raise`

```
        if res.error_code != 0:
            raise InfinityException(res.error_code, res.error_msg)
        self.session_id = res.session_id
```

[↑ Back to docs](client_py_docs.md)

### `range`

```
        def wrapper(self, *args, **kwargs):
            for i in range(self.try_times):
                try:
```

[↑ Back to docs](client_py_docs.md)

### `readerwriterlock`

```
from functools import wraps
from readerwriterlock import rwlock

```

[↑ Back to docs](client_py_docs.md)

### `remote_thrift`

```
from infinity import URI
from infinity.remote_thrift.infinity_thrift_rpc import *
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
```

[↑ Back to docs](client_py_docs.md)

### `rename_table`

```
    @retry_wrapper
    def rename_table(self, db_name: str, table_name: str, new_table_name: str):
        return self.client.RenameTable(RenameTableR...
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
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](client_py_docs.md)

### `reserved`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](client_py_docs.md)

### `restore_snapshot`

```
    @retry_wrapper
    def restore_snapshot(self, snapshot_name: str, scope: str):
        return self.client.RestoreSnapshot(RestoreSnapshotRequest(s...
```

[↑ Back to docs](client_py_docs.md)

### `restore_table_snapshot`

```
    @retry_wrapper
    def restore_table_snapshot(self, db_name: str, snapshot_name: str):
        return self.client.RestoreTableSnapshot(RestoreTabl...
```

[↑ Back to docs](client_py_docs.md)

### `ret`

```
            self.logger = logger
            return
        self.logger = logging.getLogger("ThriftInfinityClient")
```

[↑ Back to docs](client_py_docs.md)

### `retry_wrapper`

```

    def retry_wrapper(func):
        @wraps(func)
```

[↑ Back to docs](client_py_docs.md)

### `return`

```
            self.logger = logger
            return
        self.logger = logging.getLogger("ThriftInfinityClient")
```

[↑ Back to docs](client_py_docs.md)

### `rights`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](client_py_docs.md)

### `rwlock`

```
from functools import wraps
from readerwriterlock import rwlock

```

[↑ Back to docs](client_py_docs.md)


## S

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](client_py_docs.md)

### `Select`

```
               where_expr, group_by_list, having_expr, limit_expr, offset_expr, order_by_list, total_hits_count):
        return self.client.Select(Se...
```

[↑ Back to docs](client_py_docs.md)

### `SelectRequest`

```
               where_expr, group_by_list, having_expr, limit_expr, offset_expr, order_by_list, total_hits_count):
        return self.client.Select(Se...
```

[↑ Back to docs](client_py_docs.md)

### `SetConfig`

```

        return self.client.SetConfig(SetConfigRequest(session_id=self.session_id,
                                                      config_name=c...
```

[↑ Back to docs](client_py_docs.md)

### `SetConfigRequest`

```

        return self.client.SetConfig(SetConfigRequest(session_id=self.session_id,
                                                      config_name=c...
```

[↑ Back to docs](client_py_docs.md)

### `ShowBlock`

```
    def show_blocks(self, db_name: str, table_name: str, segment_id: int):
        return self.client.ShowBlocks(
            ShowBlocksRequest(sessio...
```

[↑ Back to docs](client_py_docs.md)

### `ShowBlockColumn`

```
    def show_block_column(self, db_name: str, table_name: str, segment_id: int, block_id: int, column_id: int):
        return self.client.ShowBlockCo...
```

[↑ Back to docs](client_py_docs.md)

### `ShowBlockColumnRequest`

```
        return self.client.ShowBlockColumn(
            ShowBlockColumnRequest(session_id=self.session_id, db_name=db_name, table_name=table_name,
   ...
```

[↑ Back to docs](client_py_docs.md)

### `ShowBlockRequest`

```
        return self.client.ShowBlock(
            ShowBlockRequest(session_id=self.session_id, db_name=db_name, table_name=table_name,
               ...
```

[↑ Back to docs](client_py_docs.md)

### `ShowBlocks`

```
    def show_blocks(self, db_name: str, table_name: str, segment_id: int):
        return self.client.ShowBlocks(
            ShowBlocksRequest(sessio...
```

[↑ Back to docs](client_py_docs.md)

### `ShowBlocksRequest`

```
        return self.client.ShowBlocks(
            ShowBlocksRequest(session_id=self.session_id, db_name=db_name, table_name=table_name,
             ...
```

[↑ Back to docs](client_py_docs.md)

### `ShowColumns`

```
    def show_columns(self, db_name: str, table_name: str):
        return self.client.ShowColumns(ShowColumnsRequest(session_id=self.session_id,
     ...
```

[↑ Back to docs](client_py_docs.md)

### `ShowColumnsRequest`

```
    def show_columns(self, db_name: str, table_name: str):
        return self.client.ShowColumns(ShowColumnsRequest(session_id=self.session_id,
     ...
```

[↑ Back to docs](client_py_docs.md)

### `ShowConfig`

```
    def show_config(self, config_name: str):
        return self.client.ShowConfig(ShowConfigRequest(session_id=self.session_id,
                     ...
```

[↑ Back to docs](client_py_docs.md)

### `ShowConfigRequest`

```
    def show_config(self, config_name: str):
        return self.client.ShowConfig(ShowConfigRequest(session_id=self.session_id,
                     ...
```

[↑ Back to docs](client_py_docs.md)

### `ShowCurrentNode`

```
    def show_current_node(self):
        return self.client.ShowCurrentNode(ShowCurrentNodeRequest(session_id=self.session_id))

```

[↑ Back to docs](client_py_docs.md)

### `ShowCurrentNodeRequest`

```
    def show_current_node(self):
        return self.client.ShowCurrentNode(ShowCurrentNodeRequest(session_id=self.session_id))

```

[↑ Back to docs](client_py_docs.md)

### `ShowDatabase`

```
    def show_database(self, db_name: str):
        return self.client.ShowDatabase(ShowDatabaseRequest(session_id=self.session_id,
                   ...
```

[↑ Back to docs](client_py_docs.md)

### `ShowDatabaseRequest`

```
    def show_database(self, db_name: str):
        return self.client.ShowDatabase(ShowDatabaseRequest(session_id=self.session_id,
                   ...
```

[↑ Back to docs](client_py_docs.md)

### `ShowIndex`

```
    def show_index(self, db_name: str, table_name: str, index_name: str):
        return self.client.ShowIndex(ShowIndexRequest(session_id=self.sessio...
```

[↑ Back to docs](client_py_docs.md)

### `ShowIndexRequest`

```
    def show_index(self, db_name: str, table_name: str, index_name: str):
        return self.client.ShowIndex(ShowIndexRequest(session_id=self.sessio...
```

[↑ Back to docs](client_py_docs.md)

### `ShowSegment`

```
    def show_segments(self, db_name: str, table_name: str):
        return self.client.ShowSegments(
            ShowSegmentsRequest(session_id=self.s...
```

[↑ Back to docs](client_py_docs.md)

### `ShowSegmentRequest`

```
        return self.client.ShowSegment(
            ShowSegmentRequest(session_id=self.session_id, db_name=db_name, table_name=table_name,
           ...
```

[↑ Back to docs](client_py_docs.md)

### `ShowSegments`

```
    def show_segments(self, db_name: str, table_name: str):
        return self.client.ShowSegments(
            ShowSegmentsRequest(session_id=self.s...
```

[↑ Back to docs](client_py_docs.md)

### `ShowSegmentsRequest`

```
        return self.client.ShowSegments(
            ShowSegmentsRequest(session_id=self.session_id, db_name=db_name, table_name=table_name))

```

[↑ Back to docs](client_py_docs.md)

### `ShowSnapshot`

```
    def show_snapshot(self, snapshot_name: str):
        return self.client.ShowSnapshot(ShowSnapshotRequest(session_id=self.session_id,
             ...
```

[↑ Back to docs](client_py_docs.md)

### `ShowSnapshotRequest`

```
    def show_snapshot(self, snapshot_name: str):
        return self.client.ShowSnapshot(ShowSnapshotRequest(session_id=self.session_id,
             ...
```

[↑ Back to docs](client_py_docs.md)

### `ShowTable`

```
    def show_table(self, db_name: str, table_name: str):
        return self.client.ShowTable(ShowTableRequest(session_id=self.session_id,
           ...
```

[↑ Back to docs](client_py_docs.md)

### `ShowTableRequest`

```
    def show_table(self, db_name: str, table_name: str):
        return self.client.ShowTable(ShowTableRequest(session_id=self.session_id,
           ...
```

[↑ Back to docs](client_py_docs.md)

### `StreamHandler`

```
            formatter = logging.Formatter('%(asctime)s - %(threadName)s - %(levelname)s - %(message)s')
            ch = logging.StreamHandler()
     ...
```

[↑ Back to docs](client_py_docs.md)

### `scope`

```
    @retry_wrapper
    def restore_snapshot(self, snapshot_name: str, scope: str):
        return self.client.RestoreSnapshot(RestoreSnapshotRequest(s...
```

[↑ Back to docs](client_py_docs.md)

### `search_expr`

```
    @retry_wrapper
    def select(self, db_name: str, table_name: str, select_list, highlight_list, search_expr,
               where_expr, group_by_l...
```

[↑ Back to docs](client_py_docs.md)

### `segment_id`

```
    @retry_wrapper
    def show_segment(self, db_name: str, table_name: str, segment_id: int):
        return self.client.ShowSegment(
```

[↑ Back to docs](client_py_docs.md)

### `select`

```
    @retry_wrapper
    def select(self, db_name: str, table_name: str, select_list, highlight_list, search_expr,
               where_expr, group_by_l...
```

[↑ Back to docs](client_py_docs.md)

### `select_list`

```
    @retry_wrapper
    def select(self, db_name: str, table_name: str, select_list, highlight_list, search_expr,
               where_expr, group_by_l...
```

[↑ Back to docs](client_py_docs.md)

### `self`

```
class ThriftInfinityClient:
    def __init__(self, uri: URI, *, try_times: int = TRY_TIMES, logger: logging.Logger = None):
        self.lock = rwlock...
```

[↑ Back to docs](client_py_docs.md)

### `session_i`

```

        self.session_id = -1
        self.uri = uri
```

[↑ Back to docs](client_py_docs.md)

### `session_id`

```

        self.session_id = -1
        self.uri = uri
```

[↑ Back to docs](client_py_docs.md)

### `set_config`

```
    @retry_wrapper
    def set_config(self, config_name: str, config_value: any):
        if isinstance(config_value, str):
```

[↑ Back to docs](client_py_docs.md)

### `show_block`

```
    @retry_wrapper
    def show_blocks(self, db_name: str, table_name: str, segment_id: int):
        return self.client.ShowBlocks(
```

[↑ Back to docs](client_py_docs.md)

### `show_block_column`

```
    @retry_wrapper
    def show_block_column(self, db_name: str, table_name: str, segment_id: int, block_id: int, column_id: int):
        return self...
```

[↑ Back to docs](client_py_docs.md)

### `show_blocks`

```
    @retry_wrapper
    def show_blocks(self, db_name: str, table_name: str, segment_id: int):
        return self.client.ShowBlocks(
```

[↑ Back to docs](client_py_docs.md)

### `show_columns`

```
    @retry_wrapper
    def show_columns(self, db_name: str, table_name: str):
        return self.client.ShowColumns(ShowColumnsRequest(session_id=sel...
```

[↑ Back to docs](client_py_docs.md)

### `show_config`

```
    @retry_wrapper
    def show_config(self, config_name: str):
        return self.client.ShowConfig(ShowConfigRequest(session_id=self.session_id,
```

[↑ Back to docs](client_py_docs.md)

### `show_current_node`

```
    @retry_wrapper
    def show_current_node(self):
        return self.client.ShowCurrentNode(ShowCurrentNodeRequest(session_id=self.session_id))
```

[↑ Back to docs](client_py_docs.md)

### `show_database`

```
    @retry_wrapper
    def show_database(self, db_name: str):
        return self.client.ShowDatabase(ShowDatabaseRequest(session_id=self.session_id,
```

[↑ Back to docs](client_py_docs.md)

### `show_index`

```
    @retry_wrapper
    def show_index(self, db_name: str, table_name: str, index_name: str):
        return self.client.ShowIndex(ShowIndexRequest(ses...
```

[↑ Back to docs](client_py_docs.md)

### `show_segment`

```
    @retry_wrapper
    def show_segments(self, db_name: str, table_name: str):
        return self.client.ShowSegments(
```

[↑ Back to docs](client_py_docs.md)

### `show_segments`

```
    @retry_wrapper
    def show_segments(self, db_name: str, table_name: str):
        return self.client.ShowSegments(
```

[↑ Back to docs](client_py_docs.md)

### `show_snapshot`

```
    @retry_wrapper
    def show_snapshot(self, snapshot_name: str):
        return self.client.ShowSnapshot(ShowSnapshotRequest(session_id=self.sessio...
```

[↑ Back to docs](client_py_docs.md)

### `show_table`

```
    @retry_wrapper
    def show_table(self, db_name: str, table_name: str):
        return self.client.ShowTable(ShowTableRequest(session_id=self.sess...
```

[↑ Back to docs](client_py_docs.md)

### `snapshot_name`

```
    @retry_wrapper
    def restore_table_snapshot(self, db_name: str, snapshot_name: str):
        return self.client.RestoreTableSnapshot(RestoreTabl...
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

### `still`

```
            else:
                return CommonResponse(ErrorCode.TOO_MANY_CONNECTIONS, f"Try {self.try_times} times, but still failed")
            r...
```

[↑ Back to docs](client_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](client_py_docs.md)

### `string_value`

```
        if isinstance(config_value, str):
            value = ConfigValue(string_value=config_value)
        elif isinstance(config_value, int):
```

[↑ Back to docs](client_py_docs.md)

### `sync`

```
            self.transport = None
        # self.transport = TTransport.TFramedTransport(TSocket.TSocket(self.uri.ip, self.uri.port))  # async
       ...
```

[↑ Back to docs](client_py_docs.md)


## T

### `TBinaryProtocol`

```

from thrift.protocol import TBinaryProtocol
from thrift.transport import TSocket
```

[↑ Back to docs](client_py_docs.md)

### `TBufferedTransport`

```
        # self.transport = TTransport.TFramedTransport(TSocket.TSocket(self.uri.ip, self.uri.port))  # async
        self.transport = TTransport.TBuff...
```

[↑ Back to docs](client_py_docs.md)

### `TCompactProtocol`

```
        self.protocol = TBinaryProtocol.TBinaryProtocol(self.transport)
        # self.protocol = TCompactProtocol.TCompactProtocol(self.transport)
  ...
```

[↑ Back to docs](client_py_docs.md)

### `TFramedTransport`

```
            self.transport = None
        # self.transport = TTransport.TFramedTransport(TSocket.TSocket(self.uri.ip, self.uri.port))  # async
       ...
```

[↑ Back to docs](client_py_docs.md)

### `TOO_MANY_CONNECTIONS`

```
            else:
                return CommonResponse(ErrorCode.TOO_MANY_CONNECTIONS, f"Try {self.try_times} times, but still failed")
            r...
```

[↑ Back to docs](client_py_docs.md)

### `TRY_TIMES`

```

TRY_TIMES = 10

```

[↑ Back to docs](client_py_docs.md)

### `TSocket`

```
from thrift.protocol import TBinaryProtocol
from thrift.transport import TSocket
from thrift.transport.TTransport import TTransportException
```

[↑ Back to docs](client_py_docs.md)

### `TTransport`

```
from thrift.transport import TSocket
from thrift.transport.TTransport import TTransportException

```

[↑ Back to docs](client_py_docs.md)

### `TTransportException`

```
from thrift.transport import TSocket
from thrift.transport.TTransport import TTransportException

```

[↑ Back to docs](client_py_docs.md)

### `ThriftInfinityClient`

```

class ThriftInfinityClient:
    def __init__(self, uri: URI, *, try_times: int = TRY_TIMES, logger: logging.Logger = None):
```

[↑ Back to docs](client_py_docs.md)

### `Tried`

```
                            self.logger.debug(
                                f"Tried {i} times, session_id: {self.session_id}, session_i: {self.sess...
```

[↑ Back to docs](client_py_docs.md)

### `True`

```
        self._reconnect()
        self._is_connected = True

```

[↑ Back to docs](client_py_docs.md)

### `Try`

```
            else:
                return CommonResponse(ErrorCode.TOO_MANY_CONNECTIONS, f"Try {self.try_times} times, but still failed")
            r...
```

[↑ Back to docs](client_py_docs.md)

### `table_name`

```
    @retry_wrapper
    def create_table(self, db_name: str, table_name: str, column_defs,
                     conflict_type: CreateConflict = CreateC...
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

### `thrift`

```

from thrift.protocol import TBinaryProtocol
from thrift.transport import TSocket
```

[↑ Back to docs](client_py_docs.md)

### `times`

```
class ThriftInfinityClient:
    def __init__(self, uri: URI, *, try_times: int = TRY_TIMES, logger: logging.Logger = None):
        self.lock = rwlock...
```

[↑ Back to docs](client_py_docs.md)

### `total_hits_count`

```
    def select(self, db_name: str, table_name: str, select_list, highlight_list, search_expr,
               where_expr, group_by_list, having_expr, l...
```

[↑ Back to docs](client_py_docs.md)

### `transport`

```
from thrift.protocol import TBinaryProtocol
from thrift.transport import TSocket
from thrift.transport.TTransport import TTransportException
```

[↑ Back to docs](client_py_docs.md)

### `try`

```
class ThriftInfinityClient:
    def __init__(self, uri: URI, *, try_times: int = TRY_TIMES, logger: logging.Logger = None):
        self.lock = rwlock...
```

[↑ Back to docs](client_py_docs.md)

### `try_times`

```
class ThriftInfinityClient:
    def __init__(self, uri: URI, *, try_times: int = TRY_TIMES, logger: logging.Logger = None):
        self.lock = rwlock...
```

[↑ Back to docs](client_py_docs.md)

### `ttypes`

```
from infinity.remote_thrift.infinity_thrift_rpc import *
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
from infinity.errors import E...
```

[↑ Back to docs](client_py_docs.md)

### `type`

```
from infinity.remote_thrift.infinity_thrift_rpc import *
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
from infinity.errors import E...
```

[↑ Back to docs](client_py_docs.md)

### `typing`

```
from infinity.common import InfinityException
from typing import Any

```

[↑ Back to docs](client_py_docs.md)


## U

### `URI`

```

from infinity import URI
from infinity.remote_thrift.infinity_thrift_rpc import *
```

[↑ Back to docs](client_py_docs.md)

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_py_docs.md)

### `Unsupported`

```
        else:
            raise ValueError(f"Unsupported type: {type(config_value)}")

```

[↑ Back to docs](client_py_docs.md)

### `Update`

```
    def update(self, db_name: str, table_name: str, where_expr, update_expr_array):
        return self.client.Update(UpdateRequest(session_id=self.se...
```

[↑ Back to docs](client_py_docs.md)

### `UpdateRequest`

```
    def update(self, db_name: str, table_name: str, where_expr, update_expr_array):
        return self.client.Update(UpdateRequest(session_id=self.se...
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
    @retry_wrapper
    def update(self, db_name: str, table_name: str, where_expr, update_expr_array):
        return self.client.Update(UpdateRequest...
```

[↑ Back to docs](client_py_docs.md)

### `update_expr_array`

```
    @retry_wrapper
    def update(self, db_name: str, table_name: str, where_expr, update_expr_array):
        return self.client.Update(UpdateRequest...
```

[↑ Back to docs](client_py_docs.md)

### `uri`

```
class ThriftInfinityClient:
    def __init__(self, uri: URI, *, try_times: int = TRY_TIMES, logger: logging.Logger = None):
        self.lock = rwlock...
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

### `ValueError`

```
        else:
            raise ValueError(f"Unsupported type: {type(config_value)}")

```

[↑ Back to docs](client_py_docs.md)

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](client_py_docs.md)

### `value`

```
    @retry_wrapper
    def set_config(self, config_name: str, config_value: any):
        if isinstance(config_value, str):
```

[↑ Back to docs](client_py_docs.md)

### `version`

```

        # version: 0.2.0.dev2, client_version: 1
        # version: 0.2.0.dev3, client_version: 2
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

### `where_expr`

```
    def select(self, db_name: str, table_name: str, select_list, highlight_list, search_expr,
               where_expr, group_by_list, having_expr, l...
```

[↑ Back to docs](client_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](client_py_docs.md)

### `wrapper`

```

    def retry_wrapper(func):
        @wraps(func)
```

[↑ Back to docs](client_py_docs.md)

### `wraps`

```
import logging
from functools import wraps
from readerwriterlock import rwlock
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
        if self._is_connected:
```

[↑ Back to docs](client_py_docs.md)

### `__init__`

```
class ThriftInfinityClient:
    def __init__(self, uri: URI, *, try_times: int = TRY_TIMES, logger: logging.Logger = None):
        self.lock = rwlock...
```

[↑ Back to docs](client_py_docs.md)

### `_init_logger`

```
        self.try_times = try_times
        self._init_logger(logger)

```

[↑ Back to docs](client_py_docs.md)

### `_is_connected`

```
        self._reconnect()
        self._is_connected = True

```

[↑ Back to docs](client_py_docs.md)

### `_reconnect`

```
        self.transport = None
        self._reconnect()
        self._is_connected = True
```

[↑ Back to docs](client_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
