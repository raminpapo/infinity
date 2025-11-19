# Keywords Index: infinity.py

**Source:** `python/infinity_embedded/local_infinity/infinity.py`
**Total Keywords:** 147

---


## A

### `ABC`

```
from infinity_embedded import InfinityConnection
from abc import ABC
from infinity_embedded.common import ConflictType, LOCAL_INFINITY_PATH, InfinityE...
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
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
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
from infinity_embedded import InfinityConnection
from abc import ABC
from infinity_embedded.common import ConflictType, LOCAL_INFINITY_PATH, InfinityE...
```

[↑ Back to docs](infinity_py_docs.md)

### `access`

```
        if os.path.isdir(uri):
            if os.access(uri, os.R_OK | os.W_OK):
                self._client = LocalInfinityClient(uri, config_path)
```

[↑ Back to docs](infinity_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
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


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](infinity_py_docs.md)

### `ConflictType`

```
from abc import ABC
from infinity_embedded.common import ConflictType, LOCAL_INFINITY_PATH, InfinityException, LOCAL_INFINITY_CONFIG_PATH
from infinit...
```

[↑ Back to docs](infinity_py_docs.md)

### `Copyright`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](infinity_py_docs.md)

### `check_connect`

```

    def check_connect(self):
        if (self._is_connected is False):
```

[↑ Back to docs](infinity_py_docs.md)

### `class`

```

class LocalInfinityConnection(InfinityConnection, ABC):
    def __init__(self, uri=LOCAL_INFINITY_PATH, config_path=LOCAL_INFINITY_CONFIG_PATH):
```

[↑ Back to docs](infinity_py_docs.md)

### `client`

```
from infinity_embedded.common import ConflictType, LOCAL_INFINITY_PATH, InfinityException, LOCAL_INFINITY_CONFIG_PATH
from infinity_embedded.local_inf...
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
from abc import ABC
from infinity_embedded.common import ConflictType, LOCAL_INFINITY_PATH, InfinityException, LOCAL_INFINITY_CONFIG_PATH
from infinit...
```

[↑ Back to docs](infinity_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](infinity_py_docs.md)

### `config_path`

```
class LocalInfinityConnection(InfinityConnection, ABC):
    def __init__(self, uri=LOCAL_INFINITY_PATH, config_path=LOCAL_INFINITY_CONFIG_PATH):
     ...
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

### `connected`

```
                self._client = LocalInfinityClient(uri, config_path)
                self._is_connected = True
            else:
```

[↑ Back to docs](infinity_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](infinity_py_docs.md)

### `create`

```
            try:
                logging.warning(f"Directory {uri} not found, try to create it")
                os.makedirs(uri)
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
        self.check_connect()
        create_database_conflict: LocalConflictType
        if conflict_type == ConflictType.Error:
```

[↑ Back to docs](infinity_py_docs.md)


## D

### `DIR_NOT_FOUND`

```
            except OSError as e:
                raise InfinityException(ErrorCode.DIR_NOT_FOUND, f"Directory {uri} not found and create failed: {e}")...
```

[↑ Back to docs](infinity_py_docs.md)

### `Directory`

```
            try:
                logging.warning(f"Directory {uri} not found, try to create it")
                os.makedirs(uri)
```

[↑ Back to docs](infinity_py_docs.md)

### `db_name`

```

        self.db_name = "default_db"

```

[↑ Back to docs](infinity_py_docs.md)

### `def`

```
class LocalInfinityConnection(InfinityConnection, ABC):
    def __init__(self, uri=LOCAL_INFINITY_PATH, config_path=LOCAL_INFINITY_CONFIG_PATH):
     ...
```

[↑ Back to docs](infinity_py_docs.md)

### `default_db`

```

        self.db_name = "default_db"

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

### `does`

```
                raise InfinityException(ErrorCode.UNEXPECTED_ERROR,
                                        f"Directory {uri} does not have read or wr...
```

[↑ Back to docs](infinity_py_docs.md)

### `drop_database`

```
    @name_validity_check("db_name", "DB")
    def drop_database(self, db_name, conflict_type: ConflictType = ConflictType.Error):
        self.check_c...
```

[↑ Back to docs](infinity_py_docs.md)

### `drop_database_conflict`

```
        self.check_connect()
        drop_database_conflict: LocalConflictType
        if conflict_type == ConflictType.Error:
```

[↑ Back to docs](infinity_py_docs.md)


## E

### `Error`

```
from infinity_embedded.embedded_infinity_ext import ConflictType as LocalConflictType
from infinity_embedded.errors import ErrorCode
from infinity_emb...
```

[↑ Back to docs](infinity_py_docs.md)

### `ErrorCode`

```
from infinity_embedded.embedded_infinity_ext import ConflictType as LocalConflictType
from infinity_embedded.errors import ErrorCode
from infinity_emb...
```

[↑ Back to docs](infinity_py_docs.md)

### `Exception`

```
from abc import ABC
from infinity_embedded.common import ConflictType, LOCAL_INFINITY_PATH, InfinityException, LOCAL_INFINITY_CONFIG_PATH
from infinit...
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
            create_database_conflict = LocalConflictType.kError
        elif conflict_type == ConflictType.Ignore:
            create_database_conflic...
```

[↑ Back to docs](infinity_py_docs.md)

### `else`

```
                self._is_connected = True
            else:
                raise InfinityException(ErrorCode.UNEXPECTED_ERROR,
```

[↑ Back to docs](infinity_py_docs.md)

### `embedded_infinity_ext`

```
from infinity_embedded.local_infinity.client import LocalInfinityClient
from infinity_embedded.embedded_infinity_ext import ConflictType as LocalConfl...
```

[↑ Back to docs](infinity_py_docs.md)

### `error_code`

```

        if res.error_code == ErrorCode.OK:
            return LocalDatabase(self._client, db_name)
```

[↑ Back to docs](infinity_py_docs.md)

### `error_msg`

```
        else:
            raise InfinityException(res.error_code, res.error_msg)

```

[↑ Back to docs](infinity_py_docs.md)

### `errors`

```
from infinity_embedded.embedded_infinity_ext import ConflictType as LocalConflictType
from infinity_embedded.errors import ErrorCode
from infinity_emb...
```

[↑ Back to docs](infinity_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](infinity_py_docs.md)

### `exists`

```
    def __init__(self, uri=LOCAL_INFINITY_PATH, config_path=LOCAL_INFINITY_CONFIG_PATH):
        if not os.path.exists(uri):
            try:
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
    def check_connect(self):
        if (self._is_connected is False):
            raise Exception("Local infinity is not connected")
```

[↑ Back to docs](infinity_py_docs.md)

### `failed`

```
            except OSError as e:
                raise InfinityException(ErrorCode.DIR_NOT_FOUND, f"Directory {uri} not found and create failed: {e}")...
```

[↑ Back to docs](infinity_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](infinity_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](infinity_py_docs.md)

### `found`

```
            try:
                logging.warning(f"Directory {uri} not found, try to create it")
                os.makedirs(uri)
```

[↑ Back to docs](infinity_py_docs.md)

### `from`

```
import os
from infinity_embedded import InfinityConnection
from abc import ABC
```

[↑ Back to docs](infinity_py_docs.md)


## G

### `get_database`

```
    @name_validity_check("db_name", "DB")
    def get_database(self, db_name):
        self.check_connect()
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

### `have`

```
                raise InfinityException(ErrorCode.UNEXPECTED_ERROR,
                                        f"Directory {uri} does not have read or wr...
```

[↑ Back to docs](infinity_py_docs.md)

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
        res = self._client.create_database...
```

[↑ Back to docs](infinity_py_docs.md)

### `Ignore`

```
            create_database_conflict = LocalConflictType.kError
        elif conflict_type == ConflictType.Ignore:
            create_database_conflic...
```

[↑ Back to docs](infinity_py_docs.md)

### `Inc`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](infinity_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](infinity_py_docs.md)

### `InfinityConnection`

```
import os
from infinity_embedded import InfinityConnection
from abc import ABC
```

[↑ Back to docs](infinity_py_docs.md)

### `InfinityException`

```
from abc import ABC
from infinity_embedded.common import ConflictType, LOCAL_INFINITY_PATH, InfinityException, LOCAL_INFINITY_CONFIG_PATH
from infinit...
```

[↑ Back to docs](infinity_py_docs.md)

### `Invalid`

```
        else:
            raise InfinityException(ErrorCode.INVALID_CONFLICT_TYPE, "Invalid conflict type")
        res = self._client.create_database...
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

import os
from infinity_embedded import InfinityConnection
```

[↑ Back to docs](infinity_py_docs.md)

### `infinity`

```
import os
from infinity_embedded import InfinityConnection
from abc import ABC
```

[↑ Back to docs](infinity_py_docs.md)

### `infinity_embedded`

```
import os
from infinity_embedded import InfinityConnection
from abc import ABC
```

[↑ Back to docs](infinity_py_docs.md)

### `info_name`

```

    def show_info(self, info_name):
        self.check_connect()
```

[↑ Back to docs](infinity_py_docs.md)

### `isdir`

```
                raise InfinityException(ErrorCode.DIR_NOT_FOUND, f"Directory {uri} not found and create failed: {e}")
        if os.path.isdir(uri):
 ...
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

### `LOCAL_INFINITY_CONFIG_PATH`

```
from abc import ABC
from infinity_embedded.common import ConflictType, LOCAL_INFINITY_PATH, InfinityException, LOCAL_INFINITY_CONFIG_PATH
from infinit...
```

[↑ Back to docs](infinity_py_docs.md)

### `LOCAL_INFINITY_PATH`

```
from abc import ABC
from infinity_embedded.common import ConflictType, LOCAL_INFINITY_PATH, InfinityException, LOCAL_INFINITY_CONFIG_PATH
from infinit...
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

### `Local`

```
from infinity_embedded.common import ConflictType, LOCAL_INFINITY_PATH, InfinityException, LOCAL_INFINITY_CONFIG_PATH
from infinity_embedded.local_inf...
```

[↑ Back to docs](infinity_py_docs.md)

### `LocalConflictType`

```
from infinity_embedded.local_infinity.client import LocalInfinityClient
from infinity_embedded.embedded_infinity_ext import ConflictType as LocalConfl...
```

[↑ Back to docs](infinity_py_docs.md)

### `LocalDatabase`

```
from infinity_embedded.errors import ErrorCode
from infinity_embedded.local_infinity.db import LocalDatabase
from infinity_embedded.local_infinity.uti...
```

[↑ Back to docs](infinity_py_docs.md)

### `LocalInfinityClient`

```
from infinity_embedded.common import ConflictType, LOCAL_INFINITY_PATH, InfinityException, LOCAL_INFINITY_CONFIG_PATH
from infinity_embedded.local_inf...
```

[↑ Back to docs](infinity_py_docs.md)

### `LocalInfinityConnection`

```

class LocalInfinityConnection(InfinityConnection, ABC):
    def __init__(self, uri=LOCAL_INFINITY_PATH, config_path=LOCAL_INFINITY_CONFIG_PATH):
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
        self.check_connect()
```

[↑ Back to docs](infinity_py_docs.md)

### `local_infinity`

```
from infinity_embedded.common import ConflictType, LOCAL_INFINITY_PATH, InfinityException, LOCAL_INFINITY_CONFIG_PATH
from infinity_embedded.local_inf...
```

[↑ Back to docs](infinity_py_docs.md)

### `logging`

```
from infinity_embedded.local_infinity.utils import name_validity_check
import logging

```

[↑ Back to docs](infinity_py_docs.md)


## M

### `makedirs`

```
                logging.warning(f"Directory {uri} not found, try to create it")
                os.makedirs(uri)
            except OSError as e:
```

[↑ Back to docs](infinity_py_docs.md)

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
    @name_validity_check("db_name", "DB")
    def create_database(self, db_name: str, conflict_type: ConflictType = ConflictType.Error, comment: str =...
```

[↑ Back to docs](infinity_py_docs.md)

### `name_validity_check`

```
from infinity_embedded.local_infinity.db import LocalDatabase
from infinity_embedded.local_infinity.utils import name_validity_check
import logging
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

### `OSError`

```
                os.makedirs(uri)
            except OSError as e:
                raise InfinityException(ErrorCode.DIR_NOT_FOUND, f"Directory {uri} n...
```

[↑ Back to docs](infinity_py_docs.md)

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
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

### `path`

```
class LocalInfinityConnection(InfinityConnection, ABC):
    def __init__(self, uri=LOCAL_INFINITY_PATH, config_path=LOCAL_INFINITY_CONFIG_PATH):
     ...
```

[↑ Back to docs](infinity_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](infinity_py_docs.md)


## R

### `R_OK`

```
        if os.path.isdir(uri):
            if os.access(uri, os.R_OK | os.W_OK):
                self._client = LocalInfinityClient(uri, config_path)
```

[↑ Back to docs](infinity_py_docs.md)

### `Replace`

```
            create_database_conflict = LocalConflictType.kIgnore
        elif conflict_type == ConflictType.Replace:
            create_database_confl...
```

[↑ Back to docs](infinity_py_docs.md)

### `raise`

```
            except OSError as e:
                raise InfinityException(ErrorCode.DIR_NOT_FOUND, f"Directory {uri} not found and create failed: {e}")...
```

[↑ Back to docs](infinity_py_docs.md)

### `read`

```
                raise InfinityException(ErrorCode.UNEXPECTED_ERROR,
                                        f"Directory {uri} does not have read or wr...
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
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](infinity_py_docs.md)

### `reserved`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](infinity_py_docs.md)

### `return`

```
        if res.error_code == ErrorCode.OK:
            return LocalDatabase(self._client, db_name)
        else:
```

[↑ Back to docs](infinity_py_docs.md)

### `rights`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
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

### `search`

```

    def search(self, db_name, table_name):
        self.check_connect()
```

[↑ Back to docs](infinity_py_docs.md)

### `self`

```
class LocalInfinityConnection(InfinityConnection, ABC):
    def __init__(self, uri=LOCAL_INFINITY_PATH, config_path=LOCAL_INFINITY_CONFIG_PATH):
     ...
```

[↑ Back to docs](infinity_py_docs.md)

### `show_current_node`

```

    def show_current_node(self):
        self.check_connect()
```

[↑ Back to docs](infinity_py_docs.md)

### `show_database`

```
    @name_validity_check("db_name", "DB")
    def show_database(self, db_name):
        self.check_connect()
```

[↑ Back to docs](infinity_py_docs.md)

### `show_info`

```

    def show_info(self, info_name):
        self.check_connect()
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


## T

### `True`

```
                self._client = LocalInfinityClient(uri, config_path)
                self._is_connected = True
            else:
```

[↑ Back to docs](infinity_py_docs.md)

### `table_name`

```

    def search(self, db_name, table_name):
        self.check_connect()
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

### `try`

```
        if not os.path.exists(uri):
            try:
                logging.warning(f"Directory {uri} not found, try to create it")
```

[↑ Back to docs](infinity_py_docs.md)

### `type`

```
    @name_validity_check("db_name", "DB")
    def create_database(self, db_name: str, conflict_type: ConflictType = ConflictType.Error, comment: str =...
```

[↑ Back to docs](infinity_py_docs.md)


## U

### `UNEXPECTED_ERROR`

```
            else:
                raise InfinityException(ErrorCode.UNEXPECTED_ERROR,
                                        f"Directory {uri} does n...
```

[↑ Back to docs](infinity_py_docs.md)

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
class LocalInfinityConnection(InfinityConnection, ABC):
    def __init__(self, uri=LOCAL_INFINITY_PATH, config_path=LOCAL_INFINITY_CONFIG_PATH):
     ...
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
from infinity_embedded.local_infinity.db import LocalDatabase
from infinity_embedded.local_infinity.utils import name_validity_check
import logging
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

### `W_OK`

```
        if os.path.isdir(uri):
            if os.access(uri, os.R_OK | os.W_OK):
                self._client = LocalInfinityClient(uri, config_path)
```

[↑ Back to docs](infinity_py_docs.md)

### `warning`

```
            try:
                logging.warning(f"Directory {uri} not found, try to create it")
                os.makedirs(uri)
```

[↑ Back to docs](infinity_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](infinity_py_docs.md)

### `write`

```
                raise InfinityException(ErrorCode.UNEXPECTED_ERROR,
                                        f"Directory {uri} does not have read or wr...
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
class LocalInfinityConnection(InfinityConnection, ABC):
    def __init__(self, uri=LOCAL_INFINITY_PATH, config_path=LOCAL_INFINITY_CONFIG_PATH):
     ...
```

[↑ Back to docs](infinity_py_docs.md)

### `_client`

```
            if os.access(uri, os.R_OK | os.W_OK):
                self._client = LocalInfinityClient(uri, config_path)
                self._is_connec...
```

[↑ Back to docs](infinity_py_docs.md)

### `_is_connected`

```
                self._client = LocalInfinityClient(uri, config_path)
                self._is_connected = True
            else:
```

[↑ Back to docs](infinity_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
