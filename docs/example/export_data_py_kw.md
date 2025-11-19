# Keywords Index: export_data.py

**Source:** `example/export_data.py`
**Total Keywords:** 146

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](export_data_py_docs.md)

### `All`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](export_data_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](export_data_py_docs.md)

### `about`

```
'''
This example is about connecting local infinity instance, creating table, ing data, importing file into a table, and exporting table's data
'''
```

[↑ Back to docs](export_data_py_docs.md)

### `abspath`

```
import os
current_path = os.path.abspath(__file__)
project_directory = os.path.dirname(current_path)
```

[↑ Back to docs](export_data_py_docs.md)

### `age`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](export_data_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](export_data_py_docs.md)

### `already`

```

    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](export_data_py_docs.md)

### `also`

```

    # TODO also show how to export other type of file
    table_instance.export_data(os.getcwd() + "/export_data.jsonl",
```

[↑ Back to docs](export_data_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](export_data_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](export_data_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](export_data_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](export_data_py_docs.md)

### `Bill`

```
                "num": 8,
                "name": "Bill",
                "age": 21,
```

[↑ Back to docs](export_data_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](export_data_py_docs.md)

### `Charlie`

```
                "num": 6,
                "name": "Charlie",
                "age": 20,
```

[↑ Back to docs](export_data_py_docs.md)

### `Chris`

```
                "num": 7,
                "name": "Chris",
                "age": 21,
```

[↑ Back to docs](export_data_py_docs.md)

### `ConflictType`

```
    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)

```

[↑ Back to docs](export_data_py_docs.md)

### `Copyright`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](export_data_py_docs.md)

### `Create`

```

    # Create a table named "my_table"
    table_instance = db_instance.create_table("my_table", {
```

[↑ Back to docs](export_data_py_docs.md)

### `common`

```
    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))

```

[↑ Back to docs](export_data_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](export_data_py_docs.md)

### `connect`

```
'''
This example is about connecting local infinity instance, creating table, ing data, importing file into a table, and exporting table's data
'''
```

[↑ Back to docs](export_data_py_docs.md)

### `connecting`

```
'''
This example is about connecting local infinity instance, creating table, ing data, importing file into a table, and exporting table's data
'''
```

[↑ Back to docs](export_data_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](export_data_py_docs.md)

### `create_table`

```
    # Create a table named "my_table"
    table_instance = db_instance.create_table("my_table", {
        "num": {"type": "integer"},
```

[↑ Back to docs](export_data_py_docs.md)

### `creating`

```
'''
This example is about connecting local infinity instance, creating table, ing data, importing file into a table, and exporting table's data
'''
```

[↑ Back to docs](export_data_py_docs.md)

### `current_path`

```
import os
current_path = os.path.abspath(__file__)
project_directory = os.path.dirname(current_path)
```

[↑ Back to docs](export_data_py_docs.md)


## D

### `Drop`

```

    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](export_data_py_docs.md)

### `data`

```
'''
This example is about connecting local infinity instance, creating table, ing data, importing file into a table, and exporting table's data
'''
```

[↑ Back to docs](export_data_py_docs.md)

### `database`

```

    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")
```

[↑ Back to docs](export_data_py_docs.md)

### `db_instance`

```
    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")

```

[↑ Back to docs](export_data_py_docs.md)

### `default`

```

    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")
```

[↑ Back to docs](export_data_py_docs.md)

### `default_db`

```

    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")
```

[↑ Back to docs](export_data_py_docs.md)

### `directory`

```
current_path = os.path.abspath(__file__)
project_directory = os.path.dirname(current_path)

```

[↑ Back to docs](export_data_py_docs.md)

### `dirname`

```
current_path = os.path.abspath(__file__)
project_directory = os.path.dirname(current_path)

```

[↑ Back to docs](export_data_py_docs.md)

### `disconnect`

```

    infinity_instance.disconnect()
    print('test done')
```

[↑ Back to docs](export_data_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](export_data_py_docs.md)

### `done`

```
    infinity_instance.disconnect()
    print('test done')
    sys.exit(0)
```

[↑ Back to docs](export_data_py_docs.md)

### `drop_table`

```
    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)

```

[↑ Back to docs](export_data_py_docs.md)


## E

### `Exception`

```

except Exception as e:
    print(str(e))
```

[↑ Back to docs](export_data_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](export_data_py_docs.md)

### `example`

```
'''
This example is about connecting local infinity instance, creating table, ing data, importing file into a table, and exporting table's data
'''
```

[↑ Back to docs](export_data_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](export_data_py_docs.md)

### `exists`

```

    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](export_data_py_docs.md)

### `exit`

```
    print('test done')
    sys.exit(0)

```

[↑ Back to docs](export_data_py_docs.md)

### `export`

```
'''
This example is about connecting local infinity instance, creating table, ing data, importing file into a table, and exporting table's data
'''
```

[↑ Back to docs](export_data_py_docs.md)

### `export_data`

```
    # TODO also show how to export other type of file
    table_instance.export_data(os.getcwd() + "/export_data.jsonl",
                             ...
```

[↑ Back to docs](export_data_py_docs.md)

### `exporting`

```
'''
This example is about connecting local infinity instance, creating table, ing data, importing file into a table, and exporting table's data
'''
```

[↑ Back to docs](export_data_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](export_data_py_docs.md)


## F

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](export_data_py_docs.md)

### `file_type`

```
    table_instance.export_data(os.getcwd() + "/export_data.jsonl",
                               {"file_type": "jsonl", "offset": 2, "limit": 7, "row...
```

[↑ Back to docs](export_data_py_docs.md)

### `float`

```
        "age": {"type": "integer"},
        "score": {"type": "float"},
    })
```

[↑ Back to docs](export_data_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](export_data_py_docs.md)


## G

### `get_database`

```
    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")

```

[↑ Back to docs](export_data_py_docs.md)

### `getcwd`

```
    # TODO also show how to export other type of file
    table_instance.export_data(os.getcwd() + "/export_data.jsonl",
                             ...
```

[↑ Back to docs](export_data_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](export_data_py_docs.md)


## H

### `Henry`

```
                "num": 2,
                "name": "Henry",
                "age": 20, 
```

[↑ Back to docs](export_data_py_docs.md)

### `how`

```

    # TODO also show how to export other type of file
    table_instance.export_data(os.getcwd() + "/export_data.jsonl",
```

[↑ Back to docs](export_data_py_docs.md)

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](export_data_py_docs.md)


## I

### `Ignore`

```
    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)

```

[↑ Back to docs](export_data_py_docs.md)

### `Inc`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](export_data_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](export_data_py_docs.md)

### `Insert`

```

    # Insert 10 rows of data into the 'my_table'
    table_instance.insert(
```

[↑ Back to docs](export_data_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](export_data_py_docs.md)

### `import`

```
'''
This example is about connecting local infinity instance, creating table, ing data, importing file into a table, and exporting table's data
'''
```

[↑ Back to docs](export_data_py_docs.md)

### `importing`

```
'''
This example is about connecting local infinity instance, creating table, ing data, importing file into a table, and exporting table's data
'''
```

[↑ Back to docs](export_data_py_docs.md)

### `infinity`

```
'''
This example is about connecting local infinity instance, creating table, ing data, importing file into a table, and exporting table's data
'''
```

[↑ Back to docs](export_data_py_docs.md)

### `infinity_embedded`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](export_data_py_docs.md)

### `infinity_instance`

```
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")

```

[↑ Back to docs](export_data_py_docs.md)

### `ing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](export_data_py_docs.md)

### `insert`

```
    # Insert 10 rows of data into the 'my_table'
    table_instance.insert(
        [
```

[↑ Back to docs](export_data_py_docs.md)

### `instance`

```
'''
This example is about connecting local infinity instance, creating table, ing data, importing file into a table, and exporting table's data
'''
```

[↑ Back to docs](export_data_py_docs.md)

### `integer`

```
    table_instance = db_instance.create_table("my_table", {
        "num": {"type": "integer"},
        "name": {"type": "varchar"},
```

[↑ Back to docs](export_data_py_docs.md)

### `into`

```
'''
This example is about connecting local infinity instance, creating table, ing data, importing file into a table, and exporting table's data
'''
```

[↑ Back to docs](export_data_py_docs.md)


## J

### `James`

```
                "num": 3,
                "name": "James",
                "age": 20,
```

[↑ Back to docs](export_data_py_docs.md)

### `jsonl`

```
    # TODO also show how to export other type of file
    table_instance.export_data(os.getcwd() + "/export_data.jsonl",
                             ...
```

[↑ Back to docs](export_data_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](export_data_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](export_data_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](export_data_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](export_data_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](export_data_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](export_data_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](export_data_py_docs.md)

### `limit`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](export_data_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](export_data_py_docs.md)

### `local`

```
'''
This example is about connecting local infinity instance, creating table, ing data, importing file into a table, and exporting table's data
'''
```

[↑ Back to docs](export_data_py_docs.md)


## M

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](export_data_py_docs.md)

### `module`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](export_data_py_docs.md)

### `my_table`

```

    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](export_data_py_docs.md)


## N

### `NetworkAddress`

```
    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))

```

[↑ Back to docs](export_data_py_docs.md)

### `name`

```
current_path = os.path.abspath(__file__)
project_directory = os.path.dirname(current_path)

```

[↑ Back to docs](export_data_py_docs.md)

### `named`

```

    # Create a table named "my_table"
    table_instance = db_instance.create_table("my_table", {
```

[↑ Back to docs](export_data_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](export_data_py_docs.md)

### `num`

```
    table_instance = db_instance.create_table("my_table", {
        "num": {"type": "integer"},
        "name": {"type": "varchar"},
```

[↑ Back to docs](export_data_py_docs.md)


## O

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](export_data_py_docs.md)

### `offset`

```
    table_instance.export_data(os.getcwd() + "/export_data.jsonl",
                               {"file_type": "jsonl", "offset": 2, "limit": 7, "row...
```

[↑ Back to docs](export_data_py_docs.md)

### `open`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](export_data_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](export_data_py_docs.md)

### `other`

```

    # TODO also show how to export other type of file
    table_instance.export_data(os.getcwd() + "/export_data.jsonl",
```

[↑ Back to docs](export_data_py_docs.md)


## P

### `path`

```
import os
current_path = os.path.abspath(__file__)
project_directory = os.path.dirname(current_path)
```

[↑ Back to docs](export_data_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](export_data_py_docs.md)

### `print`

```
    infinity_instance.disconnect()
    print('test done')
    sys.exit(0)
```

[↑ Back to docs](export_data_py_docs.md)

### `project_directory`

```
current_path = os.path.abspath(__file__)
project_directory = os.path.dirname(current_path)

```

[↑ Back to docs](export_data_py_docs.md)


## R

### `remote`

```

    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
```

[↑ Back to docs](export_data_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](export_data_py_docs.md)

### `reserved`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](export_data_py_docs.md)

### `rights`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](export_data_py_docs.md)

### `row_limit`

```
    table_instance.export_data(os.getcwd() + "/export_data.jsonl",
                               {"file_type": "jsonl", "offset": 2, "limit": 7, "row...
```

[↑ Back to docs](export_data_py_docs.md)

### `rows`

```

    # Insert 10 rows of data into the 'my_table'
    table_instance.insert(
```

[↑ Back to docs](export_data_py_docs.md)


## S

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](export_data_py_docs.md)

### `Stefan`

```
                "num": 9,
                "name": "Stefan",
                "age": 25,
```

[↑ Back to docs](export_data_py_docs.md)

### `Steve`

```
                "num": 10,
                "name": "Steve",
                "age": 20,
```

[↑ Back to docs](export_data_py_docs.md)

### `score`

```
        "age": {"type": "integer"},
        "score": {"type": "float"},
    })
```

[↑ Back to docs](export_data_py_docs.md)

### `server`

```

    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
```

[↑ Back to docs](export_data_py_docs.md)

### `show`

```

    # TODO also show how to export other type of file
    table_instance.export_data(os.getcwd() + "/export_data.jsonl",
```

[↑ Back to docs](export_data_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](export_data_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](export_data_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](export_data_py_docs.md)

### `sys`

```
import infinity
import sys

```

[↑ Back to docs](export_data_py_docs.md)


## T

### `TODO`

```

    # TODO also show how to export other type of file
    table_instance.export_data(os.getcwd() + "/export_data.jsonl",
```

[↑ Back to docs](export_data_py_docs.md)

### `This`

```
'''
This example is about connecting local infinity instance, creating table, ing data, importing file into a table, and exporting table's data
'''
```

[↑ Back to docs](export_data_py_docs.md)

### `Thomas`

```
                "num": 5,
                "name": "Thomas",
                "age": 20,
```

[↑ Back to docs](export_data_py_docs.md)

### `Toby`

```
                "num": 4,
                "name": "Toby",
                "age": 24,
```

[↑ Back to docs](export_data_py_docs.md)

### `Tom`

```
                "num": 1,
                "name": "Tom",
                "age": 19, 
```

[↑ Back to docs](export_data_py_docs.md)

### `table`

```
'''
This example is about connecting local infinity instance, creating table, ing data, importing file into a table, and exporting table's data
'''
```

[↑ Back to docs](export_data_py_docs.md)

### `table_instance`

```
    # Create a table named "my_table"
    table_instance = db_instance.create_table("my_table", {
        "num": {"type": "integer"},
```

[↑ Back to docs](export_data_py_docs.md)

### `test`

```
    infinity_instance.disconnect()
    print('test done')
    sys.exit(0)
```

[↑ Back to docs](export_data_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](export_data_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](export_data_py_docs.md)

### `try`

```

try:
    # Use infinity_embedded module to open a local directory
```

[↑ Back to docs](export_data_py_docs.md)

### `type`

```
    table_instance = db_instance.create_table("my_table", {
        "num": {"type": "integer"},
        "name": {"type": "varchar"},
```

[↑ Back to docs](export_data_py_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](export_data_py_docs.md)

### `Use`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](export_data_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](export_data_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](export_data_py_docs.md)


## V

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](export_data_py_docs.md)

### `var`

```
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")

```

[↑ Back to docs](export_data_py_docs.md)

### `varchar`

```
        "num": {"type": "integer"},
        "name": {"type": "varchar"},
        "age": {"type": "integer"},
```

[↑ Back to docs](export_data_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](export_data_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](export_data_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](export_data_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](export_data_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](export_data_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](export_data_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](export_data_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
