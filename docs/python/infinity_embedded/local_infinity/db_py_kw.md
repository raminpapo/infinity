# Keywords Index: db.py

**Source:** `python/infinity_embedded/local_infinity/db.py`
**Total Keywords:** 139

---


## A

### `ABC`

```

from abc import ABC

```

[↑ Back to docs](db_py_docs.md)

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](db_py_docs.md)

### `All`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](db_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](db_py_docs.md)

### `abc`

```

from abc import ABC

```

[↑ Back to docs](db_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](db_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](db_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](db_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](db_py_docs.md)

### `asdf`

```
                    "constraints":["primary key", ...],
                    "default"(optional): 1/"asdf"/[1,2]/...
                },
```

[↑ Back to docs](db_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](db_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](db_py_docs.md)

### `Column`

```
        for index, (column_name, column_info) in enumerate(columns_definition.items()):
            check_valid_name(column_name, "Column")
          ...
```

[↑ Back to docs](db_py_docs.md)

### `ConflictType`

```
from infinity_embedded.local_infinity.utils import check_valid_name, name_validity_check
from infinity_embedded.common import ConflictType, InfinityEx...
```

[↑ Back to docs](db_py_docs.md)

### `Copyright`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](db_py_docs.md)

### `check_valid_name`

```
from infinity_embedded.local_infinity.table import LocalTable
from infinity_embedded.local_infinity.utils import check_valid_name, name_validity_check...
```

[↑ Back to docs](db_py_docs.md)

### `class`

```

class LocalDatabase(Database, ABC):
    def __init__(self, conn, name: str, comment: str = None):
```

[↑ Back to docs](db_py_docs.md)

### `column`

```

    def create_table(self, table_name: str, columns_definition,
                     conflict_type: ConflictType = ConflictType.Error):
```

[↑ Back to docs](db_py_docs.md)

### `column_defs`

```
        """
        # to column_defs
        column_defs = []
```

[↑ Back to docs](db_py_docs.md)

### `column_info`

```
        column_defs = []
        for index, (column_name, column_info) in enumerate(columns_definition.items()):
            check_valid_name(column_n...
```

[↑ Back to docs](db_py_docs.md)

### `column_name`

```
        column_defs = []
        for index, (column_name, column_info) in enumerate(columns_definition.items()):
            check_valid_name(column_n...
```

[↑ Back to docs](db_py_docs.md)

### `columns_definition`

```

    def create_table(self, table_name: str, columns_definition,
                     conflict_type: ConflictType = ConflictType.Error):
```

[↑ Back to docs](db_py_docs.md)

### `comment`

```
class LocalDatabase(Database, ABC):
    def __init__(self, conn, name: str, comment: str = None):
        self._conn = conn
```

[↑ Back to docs](db_py_docs.md)

### `common`

```
from infinity_embedded.local_infinity.utils import check_valid_name, name_validity_check
from infinity_embedded.common import ConflictType, InfinityEx...
```

[↑ Back to docs](db_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](db_py_docs.md)

### `conflict`

```
    def create_table(self, table_name: str, columns_definition,
                     conflict_type: ConflictType = ConflictType.Error):
        # proc...
```

[↑ Back to docs](db_py_docs.md)

### `conflict_type`

```
    def create_table(self, table_name: str, columns_definition,
                     conflict_type: ConflictType = ConflictType.Error):
        # proc...
```

[↑ Back to docs](db_py_docs.md)

### `conn`

```
class LocalDatabase(Database, ABC):
    def __init__(self, conn, name: str, comment: str = None):
        self._conn = conn
```

[↑ Back to docs](db_py_docs.md)

### `constraints`

```
                    "type": "int",
                    "constraints":["primary key", ...],
                    "default"(optional): 1/"asdf"/[1,2]/...
```

[↑ Back to docs](db_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](db_py_docs.md)

### `create_table`

```

    def create_table(self, table_name: str, columns_definition,
                     conflict_type: ConflictType = ConflictType.Error):
```

[↑ Back to docs](db_py_docs.md)

### `create_table_conflict`

```

        create_table_conflict: LocalConflictType
        if conflict_type == ConflictType.Error:
```

[↑ Back to docs](db_py_docs.md)


## D

### `Database`

```

from infinity_embedded.db import Database
from infinity_embedded.errors import ErrorCode
```

[↑ Back to docs](db_py_docs.md)

### `db_name`

```
        self._conn = conn
        self._db_name = name
        self._db_comment = comment
```

[↑ Back to docs](db_py_docs.md)

### `db_obj`

```
        """
        db_obj.create_table("my_table",
            {
```

[↑ Back to docs](db_py_docs.md)

### `def`

```
class LocalDatabase(Database, ABC):
    def __init__(self, conn, name: str, comment: str = None):
        self._conn = conn
```

[↑ Back to docs](db_py_docs.md)

### `default`

```
                    "constraints":["primary key", ...],
                    "default"(optional): 1/"asdf"/[1,2]/...
                },
```

[↑ Back to docs](db_py_docs.md)

### `definitions`

```
                     conflict_type: ConflictType = ConflictType.Error):
        # process column definitions
        """
```

[↑ Back to docs](db_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](db_py_docs.md)

### `drop_table`

```
    @name_validity_check("table_name", "Table")
    def drop_table(self, table_name, conflict_type: ConflictType = ConflictType.Error):
        drop_t...
```

[↑ Back to docs](db_py_docs.md)

### `drop_table_conflict`

```
    def drop_table(self, table_name, conflict_type: ConflictType = ConflictType.Error):
        drop_table_conflict: LocalConflictType
        if conf...
```

[↑ Back to docs](db_py_docs.md)


## E

### `Error`

```
from infinity_embedded.db import Database
from infinity_embedded.errors import ErrorCode
from infinity_embedded.local_infinity.table import LocalTable
```

[↑ Back to docs](db_py_docs.md)

### `ErrorCode`

```
from infinity_embedded.db import Database
from infinity_embedded.errors import ErrorCode
from infinity_embedded.local_infinity.table import LocalTable
```

[↑ Back to docs](db_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](db_py_docs.md)

### `elif`

```
            create_table_conflict = LocalConflictType.kError
        elif conflict_type == ConflictType.Ignore:
            create_table_conflict = Lo...
```

[↑ Back to docs](db_py_docs.md)

### `else`

```
            create_table_conflict = LocalConflictType.kReplace
        else:
            raise InfinityException(ErrorCode.INVALID_CONFLICT_TYPE, f"In...
```

[↑ Back to docs](db_py_docs.md)

### `embedded_infinity_ext`

```
from infinity_embedded.local_infinity.utils import select_res_to_polars, get_ordinary_info
from infinity_embedded.embedded_infinity_ext import Conflic...
```

[↑ Back to docs](db_py_docs.md)

### `enumerate`

```
        column_defs = []
        for index, (column_name, column_info) in enumerate(columns_definition.items()):
            check_valid_name(column_n...
```

[↑ Back to docs](db_py_docs.md)

### `error_code`

```

        if res.error_code == ErrorCode.OK:
            return LocalTable(self._conn, self._db_name, table_name)
```

[↑ Back to docs](db_py_docs.md)

### `error_msg`

```
        else:
            raise InfinityException(res.error_code, res.error_msg)

```

[↑ Back to docs](db_py_docs.md)

### `errors`

```
from infinity_embedded.db import Database
from infinity_embedded.errors import ErrorCode
from infinity_embedded.local_infinity.table import LocalTable
```

[↑ Back to docs](db_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](db_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](db_py_docs.md)


## F

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](db_py_docs.md)

### `float32`

```
                "c2": {
                    "type":"vector,1024,float32",
                }
```

[↑ Back to docs](db_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](db_py_docs.md)

### `from`

```

from abc import ABC

```

[↑ Back to docs](db_py_docs.md)


## G

### `get_ordinary_info`

```
from infinity_embedded.common import ConflictType, InfinityException
from infinity_embedded.local_infinity.utils import select_res_to_polars, get_ordi...
```

[↑ Back to docs](db_py_docs.md)

### `get_table`

```
    @name_validity_check("table_name", "Table")
    def get_table(self, table_name):
        res = self._conn.get_table(db_name=self._db_name, table_n...
```

[↑ Back to docs](db_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](db_py_docs.md)


## H

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](db_py_docs.md)


## I

### `INVALID_CONFLICT_TYPE`

```
        else:
            raise InfinityException(ErrorCode.INVALID_CONFLICT_TYPE, f"Invalid conflict type")
        res = self._conn.create_table(db_...
```

[↑ Back to docs](db_py_docs.md)

### `Ignore`

```
            create_table_conflict = LocalConflictType.kError
        elif conflict_type == ConflictType.Ignore:
            create_table_conflict = Lo...
```

[↑ Back to docs](db_py_docs.md)

### `Inc`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](db_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](db_py_docs.md)

### `InfinityException`

```
from infinity_embedded.local_infinity.utils import check_valid_name, name_validity_check
from infinity_embedded.common import ConflictType, InfinityEx...
```

[↑ Back to docs](db_py_docs.md)

### `Invalid`

```
        else:
            raise InfinityException(ErrorCode.INVALID_CONFLICT_TYPE, f"Invalid conflict type")
        res = self._conn.create_table(db_...
```

[↑ Back to docs](db_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](db_py_docs.md)

### `import`

```

from abc import ABC

```

[↑ Back to docs](db_py_docs.md)

### `index`

```
        column_defs = []
        for index, (column_name, column_info) in enumerate(columns_definition.items()):
            check_valid_name(column_n...
```

[↑ Back to docs](db_py_docs.md)

### `infinity_embedded`

```

from infinity_embedded.db import Database
from infinity_embedded.errors import ErrorCode
```

[↑ Back to docs](db_py_docs.md)

### `int`

```
                "c1": {
                    "type": "int",
                    "constraints":["primary key", ...],
```

[↑ Back to docs](db_py_docs.md)

### `items`

```
        column_defs = []
        for index, (column_name, column_info) in enumerate(columns_definition.items()):
            check_valid_name(column_n...
```

[↑ Back to docs](db_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](db_py_docs.md)

### `key`

```
                    "type": "int",
                    "constraints":["primary key", ...],
                    "default"(optional): 1/"asdf"/[1,2]/...
```

[↑ Back to docs](db_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](db_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](db_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](db_py_docs.md)

### `LocalConflictType`

```
from infinity_embedded.local_infinity.utils import select_res_to_polars, get_ordinary_info
from infinity_embedded.embedded_infinity_ext import Conflic...
```

[↑ Back to docs](db_py_docs.md)

### `LocalDatabase`

```

class LocalDatabase(Database, ABC):
    def __init__(self, conn, name: str, comment: str = None):
```

[↑ Back to docs](db_py_docs.md)

### `LocalTable`

```
from infinity_embedded.errors import ErrorCode
from infinity_embedded.local_infinity.table import LocalTable
from infinity_embedded.local_infinity.uti...
```

[↑ Back to docs](db_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](db_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](db_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](db_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](db_py_docs.md)

### `list_tables`

```

    def list_tables(self):
        res = self._conn.list_tables(self._db_name)
```

[↑ Back to docs](db_py_docs.md)

### `local_infinity`

```
from infinity_embedded.errors import ErrorCode
from infinity_embedded.local_infinity.table import LocalTable
from infinity_embedded.local_infinity.uti...
```

[↑ Back to docs](db_py_docs.md)


## M

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](db_py_docs.md)

### `my_table`

```
        """
        db_obj.create_table("my_table",
            {
```

[↑ Back to docs](db_py_docs.md)


## N

### `None`

```
class LocalDatabase(Database, ABC):
    def __init__(self, conn, name: str, comment: str = None):
        self._conn = conn
```

[↑ Back to docs](db_py_docs.md)

### `name`

```
from infinity_embedded.local_infinity.table import LocalTable
from infinity_embedded.local_infinity.utils import check_valid_name, name_validity_check...
```

[↑ Back to docs](db_py_docs.md)

### `name_validity_check`

```
from infinity_embedded.local_infinity.table import LocalTable
from infinity_embedded.local_infinity.utils import check_valid_name, name_validity_check...
```

[↑ Back to docs](db_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](db_py_docs.md)

### `nvalid`

```
        else:
            raise InfinityException(ErrorCode.INVALID_CONFLICT_TYPE, f"Invalid conflict type")
        res = self._conn.create_table(db_...
```

[↑ Back to docs](db_py_docs.md)


## O

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](db_py_docs.md)

### `optional`

```
                    "constraints":["primary key", ...],
                    "default"(optional): 1/"asdf"/[1,2]/...
                },
```

[↑ Back to docs](db_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](db_py_docs.md)


## P

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](db_py_docs.md)

### `primary`

```
                    "type": "int",
                    "constraints":["primary key", ...],
                    "default"(optional): 1/"asdf"/[1,2]/...
```

[↑ Back to docs](db_py_docs.md)

### `process`

```
                     conflict_type: ConflictType = ConflictType.Error):
        # process column definitions
        """
```

[↑ Back to docs](db_py_docs.md)


## R

### `Replace`

```
            create_table_conflict = LocalConflictType.kIgnore
        elif conflict_type == ConflictType.Replace:
            create_table_conflict = ...
```

[↑ Back to docs](db_py_docs.md)

### `raise`

```
        else:
            raise InfinityException(ErrorCode.INVALID_CONFLICT_TYPE, f"Invalid conflict type")
        res = self._conn.create_table(db_...
```

[↑ Back to docs](db_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](db_py_docs.md)

### `res`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](db_py_docs.md)

### `reserved`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](db_py_docs.md)

### `return`

```
        if res.error_code == ErrorCode.OK:
            return LocalTable(self._conn, self._db_name, table_name)
        else:
```

[↑ Back to docs](db_py_docs.md)

### `rights`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](db_py_docs.md)


## S

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](db_py_docs.md)

### `select_res_to_polars`

```
from infinity_embedded.common import ConflictType, InfinityException
from infinity_embedded.local_infinity.utils import select_res_to_polars, get_ordi...
```

[↑ Back to docs](db_py_docs.md)

### `self`

```
class LocalDatabase(Database, ABC):
    def __init__(self, conn, name: str, comment: str = None):
        self._conn = conn
```

[↑ Back to docs](db_py_docs.md)

### `show_table`

```
    @name_validity_check("table_name", "Table")
    def show_table(self, table_name):
        res = self._conn.show_table(db_name=self._db_name, table...
```

[↑ Back to docs](db_py_docs.md)

### `show_tables`

```

    def show_tables(self):
        res = self._conn.show_tables(self._db_name)
```

[↑ Back to docs](db_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](db_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](db_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](db_py_docs.md)


## T

### `TABLE_NOT_EXIST`

```
        res = self._conn.drop_table(db_name=self._db_name, table_name=table_name, conflict_type=drop_table_conflict)
        if res.error_code == Erro...
```

[↑ Back to docs](db_py_docs.md)

### `Table`

```
from infinity_embedded.errors import ErrorCode
from infinity_embedded.local_infinity.table import LocalTable
from infinity_embedded.local_infinity.uti...
```

[↑ Back to docs](db_py_docs.md)

### `table`

```
from infinity_embedded.errors import ErrorCode
from infinity_embedded.local_infinity.table import LocalTable
from infinity_embedded.local_infinity.uti...
```

[↑ Back to docs](db_py_docs.md)

### `table_name`

```

    def create_table(self, table_name: str, columns_definition,
                     conflict_type: ConflictType = ConflictType.Error):
```

[↑ Back to docs](db_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](db_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](db_py_docs.md)

### `type`

```
    def create_table(self, table_name: str, columns_definition,
                     conflict_type: ConflictType = ConflictType.Error):
        # proc...
```

[↑ Back to docs](db_py_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](db_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](db_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](db_py_docs.md)

### `utils`

```
from infinity_embedded.local_infinity.table import LocalTable
from infinity_embedded.local_infinity.utils import check_valid_name, name_validity_check...
```

[↑ Back to docs](db_py_docs.md)


## V

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](db_py_docs.md)

### `vector`

```
                "c2": {
                    "type":"vector,1024,float32",
                }
```

[↑ Back to docs](db_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](db_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](db_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](db_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](db_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](db_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](db_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](db_py_docs.md)


## _

### `__init__`

```
class LocalDatabase(Database, ABC):
    def __init__(self, conn, name: str, comment: str = None):
        self._conn = conn
```

[↑ Back to docs](db_py_docs.md)

### `_conn`

```
    def __init__(self, conn, name: str, comment: str = None):
        self._conn = conn
        self._db_name = name
```

[↑ Back to docs](db_py_docs.md)

### `_db_comment`

```
        self._db_name = name
        self._db_comment = comment

```

[↑ Back to docs](db_py_docs.md)

### `_db_name`

```
        self._conn = conn
        self._db_name = name
        self._db_comment = comment
```

[↑ Back to docs](db_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
