# Keywords Index: repeat_create_db.py

**Source:** `example/repeat_create_db.py`
**Total Keywords:** 108

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `All`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `about`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, and searching data
'''
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `append`

```
                assert db_name in ['test_pysdk_test_repeatedly_create_drop_show_databases', "default_db"]
                res_dbs.append(db_name)
    ...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `assert`

```
            if (db_name.startswith("test_pysdk")) or db_name == "default_db":
                assert db_name in ['test_pysdk_test_repeatedly_create_dr...
```

[↑ Back to docs](repeat_create_db_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](repeat_create_db_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `Copyright`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `common`

```
    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))

```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `connect`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, and searching data
'''
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `connecting`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, and searching data
'''
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `create`

```
        print(f"{i} / {loop_count}")
        # 2.1 create database:
        db = infinity_instance.create_database('test_pysdk_test_repeatedly_create_...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `create_database`

```
        # 2.1 create database:
        db = infinity_instance.create_database('test_pysdk_test_repeatedly_create_drop_show_databases')

```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `creating`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, and searching data
'''
```

[↑ Back to docs](repeat_create_db_py_docs.md)


## D

### `data`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, and searching data
'''
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `database`

```
        print(f"{i} / {loop_count}")
        # 2.1 create database:
        db = infinity_instance.create_database('test_pysdk_test_repeatedly_create_...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `db_name`

```
        res_dbs = []
        for db_name in dbs.db_names:
            if (db_name.startswith("test_pysdk")) or db_name == "default_db":
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `db_names`

```
        res_dbs = []
        for db_name in dbs.db_names:
            if (db_name.startswith("test_pysdk")) or db_name == "default_db":
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `dbs`

```
        # 2.2 show database
        dbs = infinity_instance.list_databases()
        res_dbs = []
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `default_db`

```
        for db_name in dbs.db_names:
            if (db_name.startswith("test_pysdk")) or db_name == "default_db":
                assert db_name in [...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `directory`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `disconnect`

```

    infinity_instance.disconnect()

```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `done`

```

    print('test done')
    sys.exit(0)
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `drop_database`

```

        infinity_instance.drop_database('test_pysdk_test_repeatedly_create_drop_show_databases')

```

[↑ Back to docs](repeat_create_db_py_docs.md)


## E

### `Exception`

```
    sys.exit(0)
except Exception as e:
    print(str(e))
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `example`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, and searching data
'''
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `exit`

```
    print('test done')
    sys.exit(0)
except Exception as e:
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](repeat_create_db_py_docs.md)


## F

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](repeat_create_db_py_docs.md)


## G

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](repeat_create_db_py_docs.md)


## H

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](repeat_create_db_py_docs.md)


## I

### `Inc`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `import`

```

import infinity
import sys
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `infinity`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, and searching data
'''
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `infinity_embedded`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `infinity_instance`

```
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")

```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `inserting`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, and searching data
'''
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `instance`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, and searching data
'''
```

[↑ Back to docs](repeat_create_db_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](repeat_create_db_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `len`

```
                res_dbs.append(db_name)
        assert len(res_dbs) == 2

```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `list_databases`

```
        # 2.2 show database
        dbs = infinity_instance.list_databases()
        res_dbs = []
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `local`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, and searching data
'''
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `loop_count`

```

    loop_count = 10000

```

[↑ Back to docs](repeat_create_db_py_docs.md)


## M

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `module`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](repeat_create_db_py_docs.md)


## N

### `NetworkAddress`

```
    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))

```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](repeat_create_db_py_docs.md)


## O

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `open`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](repeat_create_db_py_docs.md)


## P

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `print`

```
    for i in range(loop_count):
        print(f"{i} / {loop_count}")
        # 2.1 create database:
```

[↑ Back to docs](repeat_create_db_py_docs.md)


## R

### `range`

```

    for i in range(loop_count):
        print(f"{i} / {loop_count}")
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `remote`

```

    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `res_dbs`

```
        dbs = infinity_instance.list_databases()
        res_dbs = []
        for db_name in dbs.db_names:
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `reserved`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `rights`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](repeat_create_db_py_docs.md)


## S

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `searching`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, and searching data
'''
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `server`

```

    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `show`

```
        # 2.1 create database:
        db = infinity_instance.create_database('test_pysdk_test_repeatedly_create_drop_show_databases')

```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `startswith`

```
        for db_name in dbs.db_names:
            if (db_name.startswith("test_pysdk")) or db_name == "default_db":
                assert db_name in [...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `sys`

```
import infinity
import sys

```

[↑ Back to docs](repeat_create_db_py_docs.md)


## T

### `This`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, and searching data
'''
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `table`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, and searching data
'''
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `test`

```
        # 2.1 create database:
        db = infinity_instance.create_database('test_pysdk_test_repeatedly_create_drop_show_databases')

```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `test_pysdk`

```
        # 2.1 create database:
        db = infinity_instance.create_database('test_pysdk_test_repeatedly_create_drop_show_databases')

```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `test_pysdk_test_repeatedly_create_drop_show_databases`

```
        # 2.1 create database:
        db = infinity_instance.create_database('test_pysdk_test_repeatedly_create_drop_show_databases')

```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `try`

```

try:
    # Use infinity_embedded module to open a local directory
```

[↑ Back to docs](repeat_create_db_py_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `Use`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](repeat_create_db_py_docs.md)


## V

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `var`

```
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")

```

[↑ Back to docs](repeat_create_db_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](repeat_create_db_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](repeat_create_db_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](repeat_create_db_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
