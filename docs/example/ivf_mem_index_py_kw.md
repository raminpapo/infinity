# Keywords Index: ivf_mem_index.py

**Source:** `example/ivf_mem_index.py`
**Total Keywords:** 148

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `All`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `about`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating ivf index, and searching data
'''
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `already`

```
    except infinity.common.InfinityException as e:
        # # Drop my_table if it already exists
        # db_instance.drop_table("test_mem_ivf", inf...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `assert`

```
    print(data_dict)
    assert data_dict["count(star)"] == [56]

```

[↑ Back to docs](ivf_mem_index_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `CREATE`

```
        # Create a table named "test_mem_ivf"
        # "CREATE TABLE test_mem_ivf (c1 INT, c2 EMBEDDING(FLOAT, 4))"
        table_obj = db_instance.c...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `ConflictType`

```
        # # Drop my_table if it already exists
        # db_instance.drop_table("test_mem_ivf", infinity.common.ConflictType.Ignore)

```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `Copyright`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `Create`

```

        # Create a table named "test_mem_ivf"
        # "CREATE TABLE test_mem_ivf (c1 INT, c2 EMBEDDING(FLOAT, 4))"
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `common`

```
    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))

```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `connect`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating ivf index, and searching data
'''
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `connecting`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating ivf index, and searching data
'''
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `count`

```

    data_dict, data_type_dict, _ = table_obj.output(["count(*)"]).to_result()
    print(data_dict)
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `create_index`

```
        )
        res = table_obj.create_index(
            "idx1",
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `create_table`

```
        # "CREATE TABLE test_mem_ivf (c1 INT, c2 EMBEDDING(FLOAT, 4))"
        table_obj = db_instance.create_table(
            "test_mem_ivf",
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `creating`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating ivf index, and searching data
'''
```

[↑ Back to docs](ivf_mem_index_py_docs.md)


## D

### `Drop`

```
    except infinity.common.InfinityException as e:
        # # Drop my_table if it already exists
        # db_instance.drop_table("test_mem_ivf", inf...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `data`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating ivf index, and searching data
'''
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `data_dict`

```

    data_dict, data_type_dict, _ = table_obj.output(["count(*)"]).to_result()
    print(data_dict)
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `data_type_dict`

```

    data_dict, data_type_dict, _ = table_obj.output(["count(*)"]).to_result()
    print(data_dict)
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `database`

```

    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `db_instance`

```
    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")

```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `default`

```

    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `default_db`

```

    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `directory`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `disconnect`

```

    infinity_instance.disconnect()

```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `done`

```

    print('test done')
    sys.exit(0)
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `drop_table`

```
        # # Drop my_table if it already exists
        # db_instance.drop_table("test_mem_ivf", infinity.common.ConflictType.Ignore)

```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `dump`

```
        table_obj.insert([{"c1": 2, "c2": [0.1, 0.2, 0.3, -0.2]} for i in range(51)])
        # trigger the dump by 52th record
        table_obj.inse...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)


## E

### `EMBEDDING`

```
        # Create a table named "test_mem_ivf"
        # "CREATE TABLE test_mem_ivf (c1 INT, c2 EMBEDDING(FLOAT, 4))"
        table_obj = db_instance.c...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `Exception`

```
        table_obj = db_instance.get_table("test_mem_ivf")
    except infinity.common.InfinityException as e:
        # # Drop my_table if it already e...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `example`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating ivf index, and searching data
'''
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `exists`

```
    except infinity.common.InfinityException as e:
        # # Drop my_table if it already exists
        # db_instance.drop_table("test_mem_ivf", inf...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `exit`

```
    print('test done')
    sys.exit(0)
except Exception as e:
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)


## F

### `FLOAT`

```
        # Create a table named "test_mem_ivf"
        # "CREATE TABLE test_mem_ivf (c1 INT, c2 EMBEDDING(FLOAT, 4))"
        table_obj = db_instance.c...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `FROM`

```
    # Search with ivf index
    # SELECT c1 FROM my_table SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3)
    data_dict, data_type_di...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `float`

```
            "test_mem_ivf",
            {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}},
        )
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)


## G

### `get_database`

```
    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")

```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `get_table`

```
    try:
        table_obj = db_instance.get_table("test_mem_ivf")
    except infinity.common.InfinityException as e:
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)


## H

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](ivf_mem_index_py_docs.md)


## I

### `INT`

```
        # Create a table named "test_mem_ivf"
        # "CREATE TABLE test_mem_ivf (c1 INT, c2 EMBEDDING(FLOAT, 4))"
        table_obj = db_instance.c...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `IVF`

```
                "c2",
                infinity.index.IndexType.IVF,
                {
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `Ignore`

```
        # # Drop my_table if it already exists
        # db_instance.drop_table("test_mem_ivf", infinity.common.ConflictType.Ignore)

```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `Inc`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `IndexInfo`

```
            "idx1",
            infinity.index.IndexInfo(
                "c2",
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `IndexType`

```
                "c2",
                infinity.index.IndexType.IVF,
                {
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `InfinityException`

```
        table_obj = db_instance.get_table("test_mem_ivf")
    except infinity.common.InfinityException as e:
        # # Drop my_table if it already e...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `idx1`

```
        res = table_obj.create_index(
            "idx1",
            infinity.index.IndexInfo(
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `import`

```

import infinity
import sys
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `index`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating ivf index, and searching data
'''
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `infinity`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating ivf index, and searching data
'''
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `infinity_embedded`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `infinity_instance`

```
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")

```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `insert`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating ivf index, and searching data
'''
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `inserting`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating ivf index, and searching data
'''
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `instance`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating ivf index, and searching data
'''
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `int`

```
            "test_mem_ivf",
            {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}},
        )
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `ivf`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating ivf index, and searching data
'''
```

[↑ Back to docs](ivf_mem_index_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `local`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating ivf index, and searching data
'''
```

[↑ Back to docs](ivf_mem_index_py_docs.md)


## M

### `MATCH`

```
    # Search with ivf index
    # SELECT c1 FROM my_table SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3)
    data_dict, data_type_di...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `match_dense`

```
        table_obj.output(["c1"])
        .match_dense("c2", [0.3, 0.3, 0.2, 0.2], "float", "l2", 6, {"nprobe" : "100"})
        .to_result()
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `metric`

```
                {
                    "metric": "l2",
                },
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `module`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `my_table`

```
    except infinity.common.InfinityException as e:
        # # Drop my_table if it already exists
        # db_instance.drop_table("test_mem_ivf", inf...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)


## N

### `NetworkAddress`

```
    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))

```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `named`

```

        # Create a table named "test_mem_ivf"
        # "CREATE TABLE test_mem_ivf (c1 INT, c2 EMBEDDING(FLOAT, 4))"
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `nprobe`

```
        table_obj.output(["c1"])
        .match_dense("c2", [0.3, 0.3, 0.2, 0.2], "float", "l2", 6, {"nprobe" : "100"})
        .to_result()
```

[↑ Back to docs](ivf_mem_index_py_docs.md)


## O

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `open`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `output`

```

    data_dict, data_type_dict, _ = table_obj.output(["count(*)"]).to_result()
    print(data_dict)
```

[↑ Back to docs](ivf_mem_index_py_docs.md)


## P

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `print`

```
    data_dict, data_type_dict, _ = table_obj.output(["count(*)"]).to_result()
    print(data_dict)
    assert data_dict["count(star)"] == [56]
```

[↑ Back to docs](ivf_mem_index_py_docs.md)


## R

### `range`

```

        table_obj.insert([{"c1": 2, "c2": [0.1, 0.2, 0.3, -0.2]} for i in range(51)])
        # trigger the dump by 52th record
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `record`

```
        table_obj.insert([{"c1": 2, "c2": [0.1, 0.2, 0.3, -0.2]} for i in range(51)])
        # trigger the dump by 52th record
        table_obj.inse...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `remote`

```

    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `res`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `reserved`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `rights`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](ivf_mem_index_py_docs.md)


## S

### `SEARCH`

```
    # Search with ivf index
    # SELECT c1 FROM my_table SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3)
    data_dict, data_type_di...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `SELECT`

```
    # Search with ivf index
    # SELECT c1 FROM my_table SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3)
    data_dict, data_type_di...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `Search`

```

    # Search with ivf index
    # SELECT c1 FROM my_table SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3)
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `searching`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating ivf index, and searching data
'''
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `server`

```

    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `sleep`

```
        # table_obj.insert([{"c1": 2, "c2": [0.1, 0.2, 0.3, -0.2]} for i in range(2)])
        time.sleep(5)
        table_obj.insert([{"c1": 4, "c2":...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `star`

```
    print(data_dict)
    assert data_dict["count(star)"] == [56]

```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `sys`

```
import infinity
import sys
import time
```

[↑ Back to docs](ivf_mem_index_py_docs.md)


## T

### `TABLE`

```
        # Create a table named "test_mem_ivf"
        # "CREATE TABLE test_mem_ivf (c1 INT, c2 EMBEDDING(FLOAT, 4))"
        table_obj = db_instance.c...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `This`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating ivf index, and searching data
'''
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `table`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, creating ivf index, and searching data
'''
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `table_obj`

```
    try:
        table_obj = db_instance.get_table("test_mem_ivf")
    except infinity.common.InfinityException as e:
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `test`

```
    try:
        table_obj = db_instance.get_table("test_mem_ivf")
    except infinity.common.InfinityException as e:
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `test_mem_ivf`

```
    try:
        table_obj = db_instance.get_table("test_mem_ivf")
    except infinity.common.InfinityException as e:
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `time`

```
import sys
import time

```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `to_result`

```

    data_dict, data_type_dict, _ = table_obj.output(["count(*)"]).to_result()
    print(data_dict)
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `trigger`

```
        table_obj.insert([{"c1": 2, "c2": [0.1, 0.2, 0.3, -0.2]} for i in range(51)])
        # trigger the dump by 52th record
        table_obj.inse...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `try`

```

try:
    # Use infinity_embedded module to open a local directory
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `type`

```
            "test_mem_ivf",
            {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}},
        )
```

[↑ Back to docs](ivf_mem_index_py_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `Use`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)


## V

### `VECTOR`

```
    # Search with ivf index
    # SELECT c1 FROM my_table SEARCH MATCH VECTOR (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 3)
    data_dict, data_type_di...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `var`

```
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")

```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `vector`

```
            "test_mem_ivf",
            {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}},
        )
```

[↑ Back to docs](ivf_mem_index_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](ivf_mem_index_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](ivf_mem_index_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](ivf_mem_index_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
