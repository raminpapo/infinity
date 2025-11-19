# Keywords Index: search_with_limit_offset.py

**Source:** `example/search_with_limit_offset.py`
**Total Keywords:** 147

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `All`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `already`

```

    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `Bloom`

```
                "num": 2,
                "body": r"Office for Harmful Blooms",
                "vec": [4.0, 4.2, 4.3, 4.5],
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `Blooms`

```
                "num": 2,
                "body": r"Office for Harmful Blooms",
                "vec": [4.0, 4.2, 4.3, 4.5],
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `Burton`

```
                "num": 3,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `body`

```
        "num": {"type": "integer"},
        "body": {"type": "varchar"},
        "vec": {"type": "vector, 4, float"},
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `ConflictType`

```
    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)

```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `Copyright`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `Create`

```

    # Create a table named "my_table"
    table_instance = db_instance.create_table("my_table", {
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `common`

```
    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))

```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `conceived`

```
                "num": 3,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `connect`

```
'''
This example is to connect local infinity instance, create table, insert data, search the data
'''
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `cosine`

```

    result, extra_result = table_instance.output(["num", "vec", "_similarity"]).match_dense("vec", [3.0, 2.8, 2.7, 3.1], "float", "cosine", 3).limit(...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `create`

```
'''
This example is to connect local infinity instance, create table, insert data, search the data
'''
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `create_table`

```
    # Create a table named "my_table"
    table_instance = db_instance.create_table("my_table", {
        "num": {"type": "integer"},
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)


## D

### `Drop`

```

    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `data`

```
'''
This example is to connect local infinity instance, create table, insert data, search the data
'''
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `database`

```

    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `db_instance`

```
    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")

```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `default`

```

    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `default_db`

```

    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `directory`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `disconnect`

```

    infinity_instance.disconnect()

```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `done`

```

    print('test done')
    sys.exit(0)
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `drop_table`

```
    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)

```

[↑ Back to docs](search_with_limit_offset_py_docs.md)


## E

### `Exception`

```
    sys.exit(0)
except Exception as e:
    print(str(e))
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `efficient`

```
                "num": 3,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `element`

```
                "num": 3,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `example`

```
'''
This example is to connect local infinity instance, create table, insert data, search the data
'''
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `exists`

```

    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `exit`

```
    print('test done')
    sys.exit(0)
except Exception as e:
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `extra_result`

```

    result, extra_result = table_instance.output(["num", "vec", "_similarity"]).match_dense("vec", [3.0, 2.8, 2.7, 3.1], "float", "cosine", 3).limit(...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)


## F

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `filter`

```
                "num": 3,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `float`

```
        "body": {"type": "varchar"},
        "vec": {"type": "vector, 4, float"},
    })
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)


## G

### `get_database`

```
    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")

```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)


## H

### `Harmful`

```
                "num": 2,
                "body": r"Office for Harmful Blooms",
                "vec": [4.0, 4.2, 4.3, 4.5],
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `Howard`

```
                "num": 3,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `harmful`

```
                "num": 1,
                "body": r"unnecessary and harmful",
                "vec": [1.0, 1.2, 0.8, 0.9],
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)


## I

### `Ignore`

```
    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)

```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `Inc`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `Insert`

```

    # Insert 3 rows of data into the 'my_table'
    table_instance.insert(
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `import`

```

import infinity
import sys
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `infinity`

```
'''
This example is to connect local infinity instance, create table, insert data, search the data
'''
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `infinity_embedded`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `infinity_instance`

```
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")

```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `insert`

```
'''
This example is to connect local infinity instance, create table, insert data, search the data
'''
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `instance`

```
'''
This example is to connect local infinity instance, create table, insert data, search the data
'''
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `integer`

```
    table_instance = db_instance.create_table("my_table", {
        "num": {"type": "integer"},
        "body": {"type": "varchar"},
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `into`

```

    # Insert 3 rows of data into the 'my_table'
    table_instance.insert(
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `limit`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `local`

```
'''
This example is to connect local infinity instance, create table, insert data, search the data
'''
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)


## M

### `match_dense`

```

    result, extra_result = table_instance.output(["num", "vec", "_similarity"]).match_dense("vec", [3.0, 2.8, 2.7, 3.1], "float", "cosine", 3).limit(...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `member`

```
                "num": 3,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `module`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `my_table`

```

    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)


## N

### `NetworkAddress`

```
    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))

```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `None`

```
    print(result)
    if extra_result is not None:
        print(extra_result)
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `named`

```

    # Create a table named "my_table"
    table_instance = db_instance.create_table("my_table", {
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `num`

```
    table_instance = db_instance.create_table("my_table", {
        "num": {"type": "integer"},
        "body": {"type": "varchar"},
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)


## O

### `Office`

```
                "num": 2,
                "body": r"Office for Harmful Blooms",
                "vec": [4.0, 4.2, 4.3, 4.5],
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `offset`

```

    result, extra_result = table_instance.output(["num", "vec", "_similarity"]).match_dense("vec", [3.0, 2.8, 2.7, 3.1], "float", "cosine", 3).limit(...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `open`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `option`

```

    result, extra_result = table_instance.output(["num", "vec", "_similarity"]).match_dense("vec", [3.0, 2.8, 2.7, 3.1], "float", "cosine", 3).limit(...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `output`

```

    result, extra_result = table_instance.output(["num", "vec", "_similarity"]).match_dense("vec", [3.0, 2.8, 2.7, 3.1], "float", "cosine", 3).limit(...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)


## P

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `print`

```
    result, extra_result = table_instance.output(["num", "vec", "_similarity"]).match_dense("vec", [3.0, 2.8, 2.7, 3.1], "float", "cosine", 3).limit(2...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `probabilistic`

```
                "num": 3,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)


## R

### `remote`

```

    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `reserved`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `result`

```

    result, extra_result = table_instance.output(["num", "vec", "_similarity"]).match_dense("vec", [3.0, 2.8, 2.7, 3.1], "float", "cosine", 3).limit(...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `rights`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `rows`

```

    # Insert 3 rows of data into the 'my_table'
    table_instance.insert(
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)


## S

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `search`

```
'''
This example is to connect local infinity instance, create table, insert data, search the data
'''
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `server`

```

    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `set`

```
                "num": 3,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `space`

```
                "num": 3,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `structure`

```
                "num": 3,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `sys`

```
import infinity
import sys

```

[↑ Back to docs](search_with_limit_offset_py_docs.md)


## T

### `This`

```
'''
This example is to connect local infinity instance, create table, insert data, search the data
'''
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `True`

```

    result, extra_result = table_instance.output(["num", "vec", "_similarity"]).match_dense("vec", [3.0, 2.8, 2.7, 3.1], "float", "cosine", 3).limit(...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `table`

```
'''
This example is to connect local infinity instance, create table, insert data, search the data
'''
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `table_instance`

```
    # Create a table named "my_table"
    table_instance = db_instance.create_table("my_table", {
        "num": {"type": "integer"},
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `test`

```
                "num": 3,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `that`

```
                "num": 3,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `to_pl`

```

    result, extra_result = table_instance.output(["num", "vec", "_similarity"]).match_dense("vec", [3.0, 2.8, 2.7, 3.1], "float", "cosine", 3).limit(...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `total_hits_count`

```

    result, extra_result = table_instance.output(["num", "vec", "_similarity"]).match_dense("vec", [3.0, 2.8, 2.7, 3.1], "float", "cosine", 3).limit(...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `try`

```

try:
    # Use infinity_embedded module to open a local directory
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `type`

```
    table_instance = db_instance.create_table("my_table", {
        "num": {"type": "integer"},
        "body": {"type": "varchar"},
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `Use`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `unnecessary`

```
                "num": 1,
                "body": r"unnecessary and harmful",
                "vec": [1.0, 1.2, 0.8, 0.9],
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `used`

```
                "num": 3,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)


## V

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `var`

```
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")

```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `varchar`

```
        "num": {"type": "integer"},
        "body": {"type": "varchar"},
        "vec": {"type": "vector, 4, float"},
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `vec`

```
        "body": {"type": "varchar"},
        "vec": {"type": "vector, 4, float"},
    })
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `vector`

```
        "body": {"type": "varchar"},
        "vec": {"type": "vector, 4, float"},
    })
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `whether`

```
                "num": 3,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)


## _

### `_similarity`

```

    result, extra_result = table_instance.output(["num", "vec", "_similarity"]).match_dense("vec", [3.0, 2.8, 2.7, 3.1], "float", "cosine", 3).limit(...
```

[↑ Back to docs](search_with_limit_offset_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
