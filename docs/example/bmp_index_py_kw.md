# Keywords Index: bmp_index.py

**Source:** `example/bmp_index.py`
**Total Keywords:** 151

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `All`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](bmp_index_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_index_py_docs.md)

### `about`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating bmp index and searching data
'''
```

[↑ Back to docs](bmp_index_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_index_py_docs.md)

### `already`

```

    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](bmp_index_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](bmp_index_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_index_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `BMP`

```
    # Create a bmp index on the table
    # "CREATE INDEX index1 ON my_table (c2) USING BMP WITH (block_size = 8, compress_type = compress)"
    table...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `block_size`

```
    # Create a bmp index on the table
    # "CREATE INDEX index1 ON my_table (c2) USING BMP WITH (block_size = 8, compress_type = compress)"
    table...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `bmp`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating bmp index and searching data
'''
```

[↑ Back to docs](bmp_index_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `CREATE`

```
    # Create a table named "my_table"
    # "CREATE TABLE my_table (c1 INT, c2 SPARSE(FLOAT, 100))"
    table_instance = db_instance.create_table("my_...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `ConflictType`

```
    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)

```

[↑ Back to docs](bmp_index_py_docs.md)

### `Copyright`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](bmp_index_py_docs.md)

### `Create`

```

    # Create a table named "my_table"
    # "CREATE TABLE my_table (c1 INT, c2 SPARSE(FLOAT, 100))"
```

[↑ Back to docs](bmp_index_py_docs.md)

### `common`

```
import time
from infinity.common import SparseVector

```

[↑ Back to docs](bmp_index_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `compress`

```
    # Create a bmp index on the table
    # "CREATE INDEX index1 ON my_table (c2) USING BMP WITH (block_size = 8, compress_type = compress)"
    table...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `compress_type`

```
    # Create a bmp index on the table
    # "CREATE INDEX index1 ON my_table (c2) USING BMP WITH (block_size = 8, compress_type = compress)"
    table...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `connect`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating bmp index and searching data
'''
```

[↑ Back to docs](bmp_index_py_docs.md)

### `connecting`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating bmp index and searching data
'''
```

[↑ Back to docs](bmp_index_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](bmp_index_py_docs.md)

### `create_index`

```
    # "CREATE INDEX index1 ON my_table (c2) USING BMP WITH (block_size = 8, compress_type = compress)"
    table_instance.create_index("index1",
     ...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `create_table`

```
    # "CREATE TABLE my_table (c1 INT, c2 SPARSE(FLOAT, 100))"
    table_instance = db_instance.create_table("my_table", {
        "c1": {"type": "inte...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `creating`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating bmp index and searching data
'''
```

[↑ Back to docs](bmp_index_py_docs.md)


## D

### `Drop`

```

    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](bmp_index_py_docs.md)

### `data`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating bmp index and searching data
'''
```

[↑ Back to docs](bmp_index_py_docs.md)

### `database`

```

    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")
```

[↑ Back to docs](bmp_index_py_docs.md)

### `db_instance`

```
    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")

```

[↑ Back to docs](bmp_index_py_docs.md)

### `default`

```

    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")
```

[↑ Back to docs](bmp_index_py_docs.md)

### `default_db`

```

    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")
```

[↑ Back to docs](bmp_index_py_docs.md)

### `directory`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](bmp_index_py_docs.md)

### `disconnect`

```

    infinity_instance.disconnect()

```

[↑ Back to docs](bmp_index_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `done`

```

    print('test done')
    sys.exit(0)
```

[↑ Back to docs](bmp_index_py_docs.md)

### `drop_table`

```
    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)

```

[↑ Back to docs](bmp_index_py_docs.md)


## E

### `Error`

```
                                                             "compress_type": "compress"
                                                         }), ...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `Exception`

```
    sys.exit(0)
except Exception as e:
    print(str(e))
```

[↑ Back to docs](bmp_index_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `example`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating bmp index and searching data
'''
```

[↑ Back to docs](bmp_index_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `exists`

```

    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](bmp_index_py_docs.md)

### `exit`

```
    print('test done')
    sys.exit(0)
except Exception as e:
```

[↑ Back to docs](bmp_index_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `extra_result`

```
    # "SELECT c1 FROM my_table SEARCH MATCH SPARSE (c2, [0:1.0,20:2.0,80:3.0], 'ip', 3)"
    res, extra_result = (table_instance.output(["c1"])
      ...
```

[↑ Back to docs](bmp_index_py_docs.md)


## F

### `FLOAT`

```
    # Create a table named "my_table"
    # "CREATE TABLE my_table (c1 INT, c2 SPARSE(FLOAT, 100))"
    table_instance = db_instance.create_table("my_...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `FROM`

```
    # Search with bmp index
    # "SELECT c1 FROM my_table SEARCH MATCH SPARSE (c2, [0:1.0,20:2.0,80:3.0], 'ip', 3)"
    res, extra_result = (table_in...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `float`

```
        "c1": {"type": "integer"},
        "c2": {"type": "sparse,100,float,int8"},
    })
```

[↑ Back to docs](bmp_index_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `from`

```
import time
from infinity.common import SparseVector

```

[↑ Back to docs](bmp_index_py_docs.md)


## G

### `get_database`

```
    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")

```

[↑ Back to docs](bmp_index_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](bmp_index_py_docs.md)


## H

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](bmp_index_py_docs.md)


## I

### `INDEX`

```
    # Create a bmp index on the table
    # "CREATE INDEX index1 ON my_table (c2) USING BMP WITH (block_size = 8, compress_type = compress)"
    table...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `INSERT`

```
    # Insert 4 rows
    # "INSERT INTO my_table VALUES (1,[0:1.0,10:1.0,20:1.0,30:1.0,40:1.0,50:1.0,60:1.0,70:1.0,80:1.0,90:1.0])"
    table_instance....
```

[↑ Back to docs](bmp_index_py_docs.md)

### `INT`

```
    # Create a table named "my_table"
    # "CREATE TABLE my_table (c1 INT, c2 SPARSE(FLOAT, 100))"
    table_instance = db_instance.create_table("my_...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `INTO`

```
    # Insert 4 rows
    # "INSERT INTO my_table VALUES (1,[0:1.0,10:1.0,20:1.0,30:1.0,40:1.0,50:1.0,60:1.0,70:1.0,80:1.0,90:1.0])"
    table_instance....
```

[↑ Back to docs](bmp_index_py_docs.md)

### `Ignore`

```
    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)

```

[↑ Back to docs](bmp_index_py_docs.md)

### `Inc`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](bmp_index_py_docs.md)

### `IndexInfo`

```
    table_instance.create_index("index1",
                                infinity.index.IndexInfo("c2",
                                             ...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `IndexType`

```
                                infinity.index.IndexInfo("c2",
                                                         infinity.index.IndexType.BMP,
...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](bmp_index_py_docs.md)

### `Insert`

```

    # Insert 4 rows
    # "INSERT INTO my_table VALUES (1,[0:1.0,10:1.0,20:1.0,30:1.0,40:1.0,50:1.0,60:1.0,70:1.0,80:1.0,90:1.0])"
```

[↑ Back to docs](bmp_index_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `import`

```

import infinity
import sys
```

[↑ Back to docs](bmp_index_py_docs.md)

### `index`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating bmp index and searching data
'''
```

[↑ Back to docs](bmp_index_py_docs.md)

### `index1`

```
    # Create a bmp index on the table
    # "CREATE INDEX index1 ON my_table (c2) USING BMP WITH (block_size = 8, compress_type = compress)"
    table...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `indices`

```
            "c1": 1,
            "c2": SparseVector(**{"indices": [0, 10, 20, 30, 40, 50, 60, 70, 80, 90],
                                  "values":...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `infinity`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating bmp index and searching data
'''
```

[↑ Back to docs](bmp_index_py_docs.md)

### `infinity_embedded`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](bmp_index_py_docs.md)

### `infinity_instance`

```
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")

```

[↑ Back to docs](bmp_index_py_docs.md)

### `insert`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating bmp index and searching data
'''
```

[↑ Back to docs](bmp_index_py_docs.md)

### `inserting`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating bmp index and searching data
'''
```

[↑ Back to docs](bmp_index_py_docs.md)

### `instance`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating bmp index and searching data
'''
```

[↑ Back to docs](bmp_index_py_docs.md)

### `int8`

```
        "c1": {"type": "integer"},
        "c2": {"type": "sparse,100,float,int8"},
    })
```

[↑ Back to docs](bmp_index_py_docs.md)

### `integer`

```
    table_instance = db_instance.create_table("my_table", {
        "c1": {"type": "integer"},
        "c2": {"type": "sparse,100,float,int8"},
```

[↑ Back to docs](bmp_index_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](bmp_index_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](bmp_index_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_index_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_index_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_index_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](bmp_index_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](bmp_index_py_docs.md)

### `local`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating bmp index and searching data
'''
```

[↑ Back to docs](bmp_index_py_docs.md)


## M

### `MATCH`

```
    # Search with bmp index
    # "SELECT c1 FROM my_table SEARCH MATCH SPARSE (c2, [0:1.0,20:2.0,80:3.0], 'ip', 3)"
    res, extra_result = (table_in...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `match_sparse`

```
    res, extra_result = (table_instance.output(["c1"])
                         .match_sparse("c2", SparseVector(**{"indices": [0, 20, 80], "values": ...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `module`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](bmp_index_py_docs.md)

### `my_table`

```

    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](bmp_index_py_docs.md)


## N

### `NetworkAddress`

```
    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))

```

[↑ Back to docs](bmp_index_py_docs.md)

### `None`

```
    print(res)
    if extra_result is not None:
        print(extra_result)
```

[↑ Back to docs](bmp_index_py_docs.md)

### `named`

```

    # Create a table named "my_table"
    # "CREATE TABLE my_table (c1 INT, c2 SPARSE(FLOAT, 100))"
```

[↑ Back to docs](bmp_index_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](bmp_index_py_docs.md)


## O

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](bmp_index_py_docs.md)

### `open`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](bmp_index_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](bmp_index_py_docs.md)

### `output`

```
    # "SELECT c1 FROM my_table SEARCH MATCH SPARSE (c2, [0:1.0,20:2.0,80:3.0], 'ip', 3)"
    res, extra_result = (table_instance.output(["c1"])
      ...
```

[↑ Back to docs](bmp_index_py_docs.md)


## P

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `print`

```
                         .to_pl())
    print(res)
    if extra_result is not None:
```

[↑ Back to docs](bmp_index_py_docs.md)


## R

### `remote`

```

    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
```

[↑ Back to docs](bmp_index_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_index_py_docs.md)

### `res`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](bmp_index_py_docs.md)

### `reserved`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](bmp_index_py_docs.md)

### `rights`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](bmp_index_py_docs.md)

### `rows`

```

    # Insert 4 rows
    # "INSERT INTO my_table VALUES (1,[0:1.0,10:1.0,20:1.0,30:1.0,40:1.0,50:1.0,60:1.0,70:1.0,80:1.0,90:1.0])"
```

[↑ Back to docs](bmp_index_py_docs.md)


## S

### `SEARCH`

```
    # Search with bmp index
    # "SELECT c1 FROM my_table SEARCH MATCH SPARSE (c2, [0:1.0,20:2.0,80:3.0], 'ip', 3)"
    res, extra_result = (table_in...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `SELECT`

```
    # Search with bmp index
    # "SELECT c1 FROM my_table SEARCH MATCH SPARSE (c2, [0:1.0,20:2.0,80:3.0], 'ip', 3)"
    res, extra_result = (table_in...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `SPARSE`

```
    # Create a table named "my_table"
    # "CREATE TABLE my_table (c1 INT, c2 SPARSE(FLOAT, 100))"
    table_instance = db_instance.create_table("my_...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `Search`

```

    # Search with bmp index
    # "SELECT c1 FROM my_table SEARCH MATCH SPARSE (c2, [0:1.0,20:2.0,80:3.0], 'ip', 3)"
```

[↑ Back to docs](bmp_index_py_docs.md)

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `SparseVector`

```
import time
from infinity.common import SparseVector

```

[↑ Back to docs](bmp_index_py_docs.md)

### `searching`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating bmp index and searching data
'''
```

[↑ Back to docs](bmp_index_py_docs.md)

### `server`

```

    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
```

[↑ Back to docs](bmp_index_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_index_py_docs.md)

### `sparse`

```
        "c1": {"type": "integer"},
        "c2": {"type": "sparse,100,float,int8"},
    })
```

[↑ Back to docs](bmp_index_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `sys`

```
import infinity
import sys
import time
```

[↑ Back to docs](bmp_index_py_docs.md)


## T

### `TABLE`

```
    # Create a table named "my_table"
    # "CREATE TABLE my_table (c1 INT, c2 SPARSE(FLOAT, 100))"
    table_instance = db_instance.create_table("my_...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `This`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating bmp index and searching data
'''
```

[↑ Back to docs](bmp_index_py_docs.md)

### `table`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating bmp index and searching data
'''
```

[↑ Back to docs](bmp_index_py_docs.md)

### `table_instance`

```
    # "CREATE TABLE my_table (c1 INT, c2 SPARSE(FLOAT, 100))"
    table_instance = db_instance.create_table("my_table", {
        "c1": {"type": "inte...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `test`

```

    print('test done')
    sys.exit(0)
```

[↑ Back to docs](bmp_index_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_index_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `time`

```
import sys
import time
from infinity.common import SparseVector
```

[↑ Back to docs](bmp_index_py_docs.md)

### `to_pl`

```
                                       3)
                         .to_pl())
    print(res)
```

[↑ Back to docs](bmp_index_py_docs.md)

### `try`

```

try:
    # Use infinity_embedded module to open a local directory
```

[↑ Back to docs](bmp_index_py_docs.md)

### `type`

```
    table_instance = db_instance.create_table("my_table", {
        "c1": {"type": "integer"},
        "c2": {"type": "sparse,100,float,int8"},
```

[↑ Back to docs](bmp_index_py_docs.md)


## U

### `USING`

```
    # Create a bmp index on the table
    # "CREATE INDEX index1 ON my_table (c2) USING BMP WITH (block_size = 8, compress_type = compress)"
    table...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_index_py_docs.md)

### `Use`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](bmp_index_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_index_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](bmp_index_py_docs.md)


## V

### `VALUES`

```
    # Insert 4 rows
    # "INSERT INTO my_table VALUES (1,[0:1.0,10:1.0,20:1.0,30:1.0,40:1.0,50:1.0,60:1.0,70:1.0,80:1.0,90:1.0])"
    table_instance....
```

[↑ Back to docs](bmp_index_py_docs.md)

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_index_py_docs.md)

### `values`

```
            "c2": SparseVector(**{"indices": [0, 10, 20, 30, 40, 50, 60, 70, 80, 90],
                                  "values": [1.0, 1.0, 1.0, 1.0,...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `var`

```
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")

```

[↑ Back to docs](bmp_index_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `WITH`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](bmp_index_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_index_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](bmp_index_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](bmp_index_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](bmp_index_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
