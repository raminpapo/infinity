# Keywords Index: infinity.py

**Source:** `python/infinity_sdk/infinity/remote_thrift/infinity.py`
**Total Keywords:** 168

---


## A

### `ABC`

```

from abc import ABC
import logging
```

[↑ Back to docs](infinity_py_docs.md)

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](infinity_py_docs.md)

### `All`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](infinity_py_docs.md)

### `AlterIndexOptions`

```

    def alter_index(self, db_name: str, table_name: str, alter_index_opt: ttypes.AlterIndexOptions):
        res = self._client.alter_index(db_name, ...
```

[↑ Back to docs](infinity_py_docs.md)

### `Any`

```
from infinity.common import ConflictType, InfinityException
from typing import Any
from dataclasses import dataclass
```

[↑ Back to docs](infinity_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_py_docs.md)

### `abc`

```

from abc import ABC
import logging
```

[↑ Back to docs](infinity_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_py_docs.md)

### `alter_index`

```

    def alter_index(self, db_name: str, table_name: str, alter_index_opt: ttypes.AlterIndexOptions):
        res = self._client.alter_index(db_name, ...
```

[↑ Back to docs](infinity_py_docs.md)

### `alter_index_opt`

```

    def alter_index(self, db_name: str, table_name: str, alter_index_opt: ttypes.AlterIndexOptions):
        res = self._client.alter_index(db_name, ...
```

[↑ Back to docs](infinity_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](infinity_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](infinity_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](infinity_py_docs.md)

### `bool_value`

```
                config_value = res.config_value.int_value
            elif res.config_value.bool_value is not None:
                config_value = res...
```

[↑ Back to docs](infinity_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](infinity_py_docs.md)

### `CommandRequest`

```
    def test_command(self, command_content: str):
        command = ttypes.CommandRequest()
        command.command_type = "test_command"
```

[↑ Back to docs](infinity_py_docs.md)

### `ConfigResponse`

```
@dataclass
class ConfigResponse:
    error_code: int
```

[↑ Back to docs](infinity_py_docs.md)

### `ConflictType`

```
from infinity.remote_thrift.utils import name_validity_check, select_res_to_polars
from infinity.common import ConflictType, InfinityException
from ty...
```

[↑ Back to docs](infinity_py_docs.md)

### `Copyright`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](infinity_py_docs.md)

### `CreateConflict`

```
    def create_database(self, db_name: str, conflict_type: ConflictType = ConflictType.Error, comment: str = None):
        create_database_conflict: ...
```

[↑ Back to docs](infinity_py_docs.md)

### `catalog`

```

    def flush_catalog(self):
        flush_request = ttypes.FlushRequest()
```

[↑ Back to docs](infinity_py_docs.md)

### `class`

```
from typing import Any
from dataclasses import dataclass

```

[↑ Back to docs](infinity_py_docs.md)

### `cleanup`

```

    def cleanup(self):
        res = self._client.cleanup()
```

[↑ Back to docs](infinity_py_docs.md)

### `client`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.remote_thrift.db import RemoteDatab...
```

[↑ Back to docs](infinity_py_docs.md)

### `command`

```

    def test_command(self, command_content: str):
        command = ttypes.CommandRequest()
```

[↑ Back to docs](infinity_py_docs.md)

### `command_content`

```

    def test_command(self, command_content: str):
        command = ttypes.CommandRequest()
```

[↑ Back to docs](infinity_py_docs.md)

### `command_type`

```
        command = ttypes.CommandRequest()
        command.command_type = "test_command"
        command.test_command_content = command_content
```

[↑ Back to docs](infinity_py_docs.md)

### `comment`

```
    @name_validity_check("db_name", "DB")
    def create_database(self, db_name: str, conflict_type: ConflictType = ConflictType.Error, comment: str =...
```

[↑ Back to docs](infinity_py_docs.md)

### `common`

```
from infinity.remote_thrift.utils import name_validity_check, select_res_to_polars
from infinity.common import ConflictType, InfinityException
from ty...
```

[↑ Back to docs](infinity_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](infinity_py_docs.md)

### `config_name`

```
    error_msg: str
    config_name: str
    config_value: Any
```

[↑ Back to docs](infinity_py_docs.md)

### `config_value`

```
    config_name: str
    config_value: Any

```

[↑ Back to docs](infinity_py_docs.md)

### `conflict`

```
    @name_validity_check("db_name", "DB")
    def create_database(self, db_name: str, conflict_type: ConflictType = ConflictType.Error, comment: str =...
```

[↑ Back to docs](infinity_py_docs.md)

### `conflict_type`

```
    @name_validity_check("db_name", "DB")
    def create_database(self, db_name: str, conflict_type: ConflictType = ConflictType.Error, comment: str =...
```

[↑ Back to docs](infinity_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](infinity_py_docs.md)

### `create_database`

```
    @name_validity_check("db_name", "DB")
    def create_database(self, db_name: str, conflict_type: ConflictType = ConflictType.Error, comment: str =...
```

[↑ Back to docs](infinity_py_docs.md)

### `create_database_conflict`

```
    def create_database(self, db_name: str, conflict_type: ConflictType = ConflictType.Error, comment: str = None):
        create_database_conflict: ...
```

[↑ Back to docs](infinity_py_docs.md)

### `create_database_snapshot`

```

    def create_database_snapshot(self, snapshot_name: str, db_name: str):
        res = self._client.create_database_snapshot(snapshot_name=snapshot_...
```

[↑ Back to docs](infinity_py_docs.md)

### `create_system_snapshot`

```

    def create_system_snapshot(self, snapshot_name: str):
        res = self._client.create_system_snapshot(snapshot_name=snapshot_name)
```

[↑ Back to docs](infinity_py_docs.md)


## D

### `DropConflict`

```
    def drop_database(self, db_name: str, conflict_type: ConflictType = ConflictType.Error):
        drop_database_conflict: ttypes.DropConflict
     ...
```

[↑ Back to docs](infinity_py_docs.md)

### `data`

```
from typing import Any
from dataclasses import dataclass

```

[↑ Back to docs](infinity_py_docs.md)

### `database`

```
    @name_validity_check("db_name", "DB")
    def create_database(self, db_name: str, conflict_type: ConflictType = ConflictType.Error, comment: str =...
```

[↑ Back to docs](infinity_py_docs.md)

### `dataclass`

```
from typing import Any
from dataclasses import dataclass

```

[↑ Back to docs](infinity_py_docs.md)

### `dataclasses`

```
from typing import Any
from dataclasses import dataclass

```

[↑ Back to docs](infinity_py_docs.md)

### `db_name`

```
        super().__init__(uri)
        self.db_name = "default_db"
        self._client = ThriftInfinityClient(uri, logger=logger)
```

[↑ Back to docs](infinity_py_docs.md)

### `def`

```
class RemoteThriftInfinityConnection(InfinityConnection, ABC):
    def __init__(self, uri, logger: logging.Logger = None):
        super().__init__(ur...
```

[↑ Back to docs](infinity_py_docs.md)

### `default_db`

```
        super().__init__(uri)
        self.db_name = "default_db"
        self._client = ThriftInfinityClient(uri, logger=logger)
```

[↑ Back to docs](infinity_py_docs.md)

### `disconnect`

```
        if self._is_connected is True:
            self.disconnect()

```

[↑ Back to docs](infinity_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](infinity_py_docs.md)

### `double_value`

```
                config_value = res.config_value.bool_value
            elif res.config_value.double_value is not None:
                config_value = ...
```

[↑ Back to docs](infinity_py_docs.md)

### `drop_database`

```
    @name_validity_check("db_name", "DB")
    def drop_database(self, db_name: str, conflict_type: ConflictType = ConflictType.Error):
        drop_da...
```

[↑ Back to docs](infinity_py_docs.md)

### `drop_database_conflict`

```
    def drop_database(self, db_name: str, conflict_type: ConflictType = ConflictType.Error):
        drop_database_conflict: ttypes.DropConflict
     ...
```

[↑ Back to docs](infinity_py_docs.md)

### `drop_snapshot`

```

    def drop_snapshot(self, snapshot_name: str):
        res = self._client.drop_snapshot(snapshot_name=snapshot_name)
```

[↑ Back to docs](infinity_py_docs.md)


## E

### `Error`

```
from infinity import InfinityConnection
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
```

[↑ Back to docs](infinity_py_docs.md)

### `ErrorCode`

```
from infinity import InfinityConnection
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
```

[↑ Back to docs](infinity_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](infinity_py_docs.md)

### `elif`

```
            create_database_conflict = ttypes.CreateConflict.Error
        elif conflict_type == ConflictType.Ignore:
            create_database_conf...
```

[↑ Back to docs](infinity_py_docs.md)

### `else`

```
            create_database_conflict = ttypes.CreateConflict.Replace
        else:
            raise InfinityException(ErrorCode.INVALID_CONFLICT_TYPE...
```

[↑ Back to docs](infinity_py_docs.md)

### `error_code`

```
class ConfigResponse:
    error_code: int
    error_msg: str
```

[↑ Back to docs](infinity_py_docs.md)

### `error_msg`

```
    error_code: int
    error_msg: str
    config_name: str
```

[↑ Back to docs](infinity_py_docs.md)

### `errors`

```
from infinity import InfinityConnection
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
```

[↑ Back to docs](infinity_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](infinity_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](infinity_py_docs.md)


## F

### `False`

```
        if res.error_code == ErrorCode.OK:
            self._is_connected = False
            return res
```

[↑ Back to docs](infinity_py_docs.md)

### `FlushRequest`

```
    def flush_data(self):
        flush_request = ttypes.FlushRequest()
        flush_request.flush_type = "data"
```

[↑ Back to docs](infinity_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](infinity_py_docs.md)

### `flush`

```

    def flush_data(self):
        flush_request = ttypes.FlushRequest()
```

[↑ Back to docs](infinity_py_docs.md)

### `flush_catalog`

```

    def flush_catalog(self):
        flush_request = ttypes.FlushRequest()
```

[↑ Back to docs](infinity_py_docs.md)

### `flush_data`

```

    def flush_data(self):
        flush_request = ttypes.FlushRequest()
```

[↑ Back to docs](infinity_py_docs.md)

### `flush_request`

```
    def flush_data(self):
        flush_request = ttypes.FlushRequest()
        flush_request.flush_type = "data"
```

[↑ Back to docs](infinity_py_docs.md)

### `flush_type`

```
        flush_request = ttypes.FlushRequest()
        flush_request.flush_type = "data"
        self._client.flush(flush_request)
```

[↑ Back to docs](infinity_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](infinity_py_docs.md)

### `from`

```

from abc import ABC
import logging
```

[↑ Back to docs](infinity_py_docs.md)


## G

### `get_database`

```
    @name_validity_check("db_name", "DB")
    def get_database(self, db_name: str):
        res = self._client.get_database(db_name)
```

[↑ Back to docs](infinity_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](infinity_py_docs.md)


## H

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](infinity_py_docs.md)


## I

### `INVALID_CONFLICT_TYPE`

```
        else:
            raise InfinityException(ErrorCode.INVALID_CONFLICT_TYPE, "Invalid conflict type")

```

[↑ Back to docs](infinity_py_docs.md)

### `Ignore`

```
            create_database_conflict = ttypes.CreateConflict.Error
        elif conflict_type == ConflictType.Ignore:
            create_database_conf...
```

[↑ Back to docs](infinity_py_docs.md)

### `Inc`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](infinity_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](infinity_py_docs.md)

### `InfinityConnection`

```
import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity import InfinityConnection
from infinity.errors import ErrorCode
```

[↑ Back to docs](infinity_py_docs.md)

### `InfinityException`

```
from infinity.remote_thrift.utils import name_validity_check, select_res_to_polars
from infinity.common import ConflictType, InfinityException
from ty...
```

[↑ Back to docs](infinity_py_docs.md)

### `Invalid`

```
        else:
            raise InfinityException(ErrorCode.INVALID_CONFLICT_TYPE, "Invalid conflict type")

```

[↑ Back to docs](infinity_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](infinity_py_docs.md)

### `import`

```

from abc import ABC
import logging
```

[↑ Back to docs](infinity_py_docs.md)

### `infinity`

```

import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity import InfinityConnection
```

[↑ Back to docs](infinity_py_docs.md)

### `infinity_thrift_rpc`

```

import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity import InfinityConnection
```

[↑ Back to docs](infinity_py_docs.md)

### `int`

```
class ConfigResponse:
    error_code: int
    error_msg: str
```

[↑ Back to docs](infinity_py_docs.md)

### `int_value`

```
                config_value = res.config_value.string_value
            elif res.config_value.int_value is not None:
                config_value = r...
```

[↑ Back to docs](infinity_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](infinity_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](infinity_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_py_docs.md)

### `Logger`

```
class RemoteThriftInfinityConnection(InfinityConnection, ABC):
    def __init__(self, uri, logger: logging.Logger = None):
        super().__init__(ur...
```

[↑ Back to docs](infinity_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](infinity_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](infinity_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](infinity_py_docs.md)

### `list_databases`

```

    def list_databases(self):
        res = self._client.list_databases()
```

[↑ Back to docs](infinity_py_docs.md)

### `list_snapshots`

```

    def list_snapshots(self):
        res = self._client.list_snapshots()
```

[↑ Back to docs](infinity_py_docs.md)

### `logger`

```
class RemoteThriftInfinityConnection(InfinityConnection, ABC):
    def __init__(self, uri, logger: logging.Logger = None):
        super().__init__(ur...
```

[↑ Back to docs](infinity_py_docs.md)

### `logging`

```
from abc import ABC
import logging

```

[↑ Back to docs](infinity_py_docs.md)


## M

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](infinity_py_docs.md)


## N

### `None`

```
class RemoteThriftInfinityConnection(InfinityConnection, ABC):
    def __init__(self, uri, logger: logging.Logger = None):
        super().__init__(ur...
```

[↑ Back to docs](infinity_py_docs.md)

### `name_validity_check`

```
from infinity.remote_thrift.db import RemoteDatabase
from infinity.remote_thrift.utils import name_validity_check, select_res_to_polars
from infinity....
```

[↑ Back to docs](infinity_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](infinity_py_docs.md)


## O

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](infinity_py_docs.md)

### `optimize`

```

    def optimize(self, db_name: str, table_name: str):
        res = self._client.optimize(db_name, table_name)
```

[↑ Back to docs](infinity_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](infinity_py_docs.md)


## P

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](infinity_py_docs.md)

### `property`

```

    @property
    def client(self):
```

[↑ Back to docs](infinity_py_docs.md)


## R

### `RemoteDatabase`

```
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.remote_thrift.db import RemoteDatabase
from infinity.remote_thrift.utils ...
```

[↑ Back to docs](infinity_py_docs.md)

### `RemoteThriftInfinityConnection`

```

class RemoteThriftInfinityConnection(InfinityConnection, ABC):
    def __init__(self, uri, logger: logging.Logger = None):
```

[↑ Back to docs](infinity_py_docs.md)

### `Replace`

```
            create_database_conflict = ttypes.CreateConflict.Ignore
        elif conflict_type == ConflictType.Replace:
            create_database_co...
```

[↑ Back to docs](infinity_py_docs.md)

### `raise`

```
        else:
            raise InfinityException(ErrorCode.INVALID_CONFLICT_TYPE, "Invalid conflict type")

```

[↑ Back to docs](infinity_py_docs.md)

### `remote_thrift`

```

import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity import InfinityConnection
```

[↑ Back to docs](infinity_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_py_docs.md)

### `res`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](infinity_py_docs.md)

### `reserved`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](infinity_py_docs.md)

### `restore_database_snapshot`

```

    def restore_database_snapshot(self, snapshot_name: str):
        res = self._client.restore_snapshot(snapshot_name=snapshot_name, scope="database...
```

[↑ Back to docs](infinity_py_docs.md)

### `restore_snapshot`

```
    def restore_database_snapshot(self, snapshot_name: str):
        res = self._client.restore_snapshot(snapshot_name=snapshot_name, scope="database"...
```

[↑ Back to docs](infinity_py_docs.md)

### `restore_system_snapshot`

```

    def restore_system_snapshot(self, snapshot_name: str):
        res = self._client.restore_snapshot(snapshot_name=snapshot_name, scope="system")
```

[↑ Back to docs](infinity_py_docs.md)

### `return`

```
        if res.error_code == ErrorCode.OK:
            return RemoteDatabase(self._client, db_name)
        else:
```

[↑ Back to docs](infinity_py_docs.md)

### `rights`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](infinity_py_docs.md)


## S

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](infinity_py_docs.md)

### `scope`

```
    def restore_database_snapshot(self, snapshot_name: str):
        res = self._client.restore_snapshot(snapshot_name=snapshot_name, scope="database"...
```

[↑ Back to docs](infinity_py_docs.md)

### `select_res_to_polars`

```
from infinity.remote_thrift.db import RemoteDatabase
from infinity.remote_thrift.utils import name_validity_check, select_res_to_polars
from infinity....
```

[↑ Back to docs](infinity_py_docs.md)

### `self`

```
class RemoteThriftInfinityConnection(InfinityConnection, ABC):
    def __init__(self, uri, logger: logging.Logger = None):
        super().__init__(ur...
```

[↑ Back to docs](infinity_py_docs.md)

### `set_config`

```

    def set_config(self, config_name: str, config_value: Any):
        res = self._client.set_config(config_name, config_value)
```

[↑ Back to docs](infinity_py_docs.md)

### `show_config`

```

    def show_config(self, config_name: str):
        res = self._client.show_config(config_name)
```

[↑ Back to docs](infinity_py_docs.md)

### `show_current_node`

```

    def show_current_node(self):
        res = self._client.show_current_node()
```

[↑ Back to docs](infinity_py_docs.md)

### `show_database`

```
    @name_validity_check("db_name", "DB")
    def show_database(self, db_name: str):
        res = self._client.show_database(db_name=db_name)
```

[↑ Back to docs](infinity_py_docs.md)

### `show_snapshot`

```

    def show_snapshot(self, snapshot_name: str):
        res = self._client.show_snapshot(snapshot_name=snapshot_name)
```

[↑ Back to docs](infinity_py_docs.md)

### `snapshot_name`

```

    def create_database_snapshot(self, snapshot_name: str, db_name: str):
        res = self._client.create_database_snapshot(snapshot_name=snapshot_...
```

[↑ Back to docs](infinity_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](infinity_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](infinity_py_docs.md)

### `string_value`

```
        if res.error_code == ErrorCode.OK:
            if res.config_value.string_value is not None:
                config_value = res.config_value.s...
```

[↑ Back to docs](infinity_py_docs.md)

### `super`

```
    def __init__(self, uri, logger: logging.Logger = None):
        super().__init__(uri)
        self.db_name = "default_db"
```

[↑ Back to docs](infinity_py_docs.md)

### `system`

```

    def create_system_snapshot(self, snapshot_name: str):
        res = self._client.create_system_snapshot(snapshot_name=snapshot_name)
```

[↑ Back to docs](infinity_py_docs.md)


## T

### `ThriftInfinityClient`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.remote_thrift.db import RemoteDatab...
```

[↑ Back to docs](infinity_py_docs.md)

### `True`

```
        self._client = ThriftInfinityClient(uri, logger=logger)
        self._is_connected = True

```

[↑ Back to docs](infinity_py_docs.md)

### `table_name`

```

    def optimize(self, db_name: str, table_name: str):
        res = self._client.optimize(db_name, table_name)
```

[↑ Back to docs](infinity_py_docs.md)

### `test_command`

```

    def test_command(self, command_content: str):
        command = ttypes.CommandRequest()
```

[↑ Back to docs](infinity_py_docs.md)

### `test_command_content`

```
        command.command_type = "test_command"
        command.test_command_content = command_content
        self._client.command(command)
```

[↑ Back to docs](infinity_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](infinity_py_docs.md)

### `ttypes`

```

import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity import InfinityConnection
```

[↑ Back to docs](infinity_py_docs.md)

### `type`

```

import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity import InfinityConnection
```

[↑ Back to docs](infinity_py_docs.md)

### `typing`

```
from infinity.common import ConflictType, InfinityException
from typing import Any
from dataclasses import dataclass
```

[↑ Back to docs](infinity_py_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_py_docs.md)

### `uri`

```
class RemoteThriftInfinityConnection(InfinityConnection, ABC):
    def __init__(self, uri, logger: logging.Logger = None):
        super().__init__(ur...
```

[↑ Back to docs](infinity_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](infinity_py_docs.md)

### `utils`

```
from infinity.remote_thrift.db import RemoteDatabase
from infinity.remote_thrift.utils import name_validity_check, select_res_to_polars
from infinity....
```

[↑ Back to docs](infinity_py_docs.md)


## V

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](infinity_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](infinity_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](infinity_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](infinity_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](infinity_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](infinity_py_docs.md)


## _

### `__del__`

```

    def __del__(self):
        if self._is_connected is True:
```

[↑ Back to docs](infinity_py_docs.md)

### `__init__`

```
class RemoteThriftInfinityConnection(InfinityConnection, ABC):
    def __init__(self, uri, logger: logging.Logger = None):
        super().__init__(ur...
```

[↑ Back to docs](infinity_py_docs.md)

### `_client`

```
        self.db_name = "default_db"
        self._client = ThriftInfinityClient(uri, logger=logger)
        self._is_connected = True
```

[↑ Back to docs](infinity_py_docs.md)

### `_is_connected`

```
        self._client = ThriftInfinityClient(uri, logger=logger)
        self._is_connected = True

```

[↑ Back to docs](infinity_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
