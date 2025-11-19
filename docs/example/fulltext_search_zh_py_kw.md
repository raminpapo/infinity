# Keywords Index: fulltext_search_zh.py

**Source:** `example/fulltext_search_zh.py`
**Total Keywords:** 205

---


## A

### `ANALYZER`

```
        "my_index",
        infinity.index.IndexInfo("body", infinity.index.IndexType.FullText, {"ANALYZER": "chinese"}), infinity.common.ConflictType...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `ARP`

```
                "num": 6,
                "body": r"便携式计算机  Model Name型号：ThinkBook 16 G5+ ARP  输入电压/电流：20V=5A  CMIT ID：2023AP123456  MO: DS-K3AJ303/Dm...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `All`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `adjacent`

```
        r"羽毛球",  # single term
        r'"羽毛球锦标赛"',  # phrase: adjacent multiple terms
        r"2018年世界羽毛球锦标赛在哪个城市举办？",  # OR multiple terms
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `already`

```

    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `awesome`

```
                "num": 5,
                "body": r"周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `Bloom`

```
                "num": 7,
                "body": r"Office for Harmful Blooms",
                "vec": [4.0, 4.2, 4.3, 4.5],
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `Blooms`

```
                "num": 7,
                "body": r"Office for Harmful Blooms",
                "vec": [4.0, 4.2, 4.3, 4.5],
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `Burton`

```
                "num": 8,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `body`

```
        "num": {"type": "integer"},
        "body": {"type": "varchar"},
        "vec": {"type": "vector, 4, float"},
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## C

### `CMIT`

```
                "num": 6,
                "body": r"便携式计算机  Model Name型号：ThinkBook 16 G5+ ARP  输入电压/电流：20V=5A  CMIT ID：2023AP123456  MO: DS-K3AJ303/Dm...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `Checkout`

```
"""
Checkout https://github.com/infiniflow/resource.git under /var/infinity (defined by 'resource_dir' of config file). The jieba dict is
/var/infinit...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `Chinese`

```
"""
This example is to connect local infinity instance, create table, insert data, search the data which Chinese words
"""
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `ConflictType`

```
    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)

```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `Copyright`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `Create`

```

    # Create a table named "my_table"
    table_instance = db_instance.create_table("my_table", {
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `card`

```
                "num": 5,
                "body": r"周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `character`

```
        r"2018年世界羽毛球锦标赛在哪个城市举办？",  # OR multiple terms
        r"high\:tech",  # Escape reserved character ':'
        r'"high tech"',  # phrase: adja...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `chinese`

```
        "my_index",
        infinity.index.IndexInfo("body", infinity.index.IndexType.FullText, {"ANALYZER": "chinese"}), infinity.common.ConflictType...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `column`

```

    # Create index on varchar column for full-text search and multiple way fusion.
    res = table_instance.create_index(
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `com`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `common`

```
    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))

```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `conceived`

```
                "num": 8,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `config`

```
"""
Checkout https://github.com/infiniflow/resource.git under /var/infinity (defined by 'resource_dir' of config file). The jieba dict is
/var/infinit...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `connect`

```
"""
This example is to connect local infinity instance, create table, insert data, search the data which Chinese words
"""
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `create`

```
"""
This example is to connect local infinity instance, create table, insert data, search the data which Chinese words
"""
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `create_index`

```
    # Create index on varchar column for full-text search and multiple way fusion.
    res = table_instance.create_index(
        "my_index",
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `create_table`

```
    # Create a table named "my_table"
    table_instance = db_instance.create_table("my_table", {
        "num": {"type": "integer"},
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## D

### `Dm140`

```
                "num": 6,
                "body": r"便携式计算机  Model Name型号：ThinkBook 16 G5+ ARP  输入电压/电流：20V=5A  CMIT ID：2023AP123456  MO: DS-K3AJ303/Dm...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `Drop`

```

    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `data`

```
"""
This example is to connect local infinity instance, create table, insert data, search the data which Chinese words
"""
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `database`

```

    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `db_instance`

```
    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")

```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `default`

```

    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `default_db`

```

    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `defined`

```
"""
Checkout https://github.com/infiniflow/resource.git under /var/infinity (defined by 'resource_dir' of config file). The jieba dict is
/var/infinit...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `devices`

```
                "num": 5,
                "body": r"周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `dict`

```
"""
Checkout https://github.com/infiniflow/resource.git under /var/infinity (defined by 'resource_dir' of config file). The jieba dict is
/var/infinit...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `directory`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `disconnect`

```

    infinity_instance.disconnect()

```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `done`

```

    print('test done')
    sys.exit(0)
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `drop_table`

```
    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)

```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## E

### `Error`

```
        "my_index",
        infinity.index.IndexInfo("body", infinity.index.IndexType.FullText, {"ANALYZER": "chinese"}), infinity.common.ConflictType...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `Escape`

```
        r"2018年世界羽毛球锦标赛在哪个城市举办？",  # OR multiple terms
        r"high\:tech",  # Escape reserved character ':'
        r'"high tech"',  # phrase: adja...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `Exception`

```
    sys.exit(0)
except Exception as e:
    print(str(e))
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `efficient`

```
                "num": 8,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `element`

```
                "num": 8,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `example`

```
"""
This example is to connect local infinity instance, create table, insert data, search the data which Chinese words
"""
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `exists`

```

    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `exit`

```
    print('test done')
    sys.exit(0)
except Exception as e:
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `extra_result`

```
    for question in questions:
        qb_result, extra_result = table_instance.output(["num", "body", "_score"]).highlight(["body"]).match_text("body...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## F

### `FullText`

```
        "my_index",
        infinity.index.IndexInfo("body", infinity.index.IndexType.FullText, {"ANALYZER": "chinese"}), infinity.common.ConflictType...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `filter`

```
                "num": 8,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `float`

```
        "body": {"type": "varchar"},
        "vec": {"type": "vector, 4, float"},
    })
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `full`

```

    # Create index on varchar column for full-text search and multiple way fusion.
    res = table_instance.create_index(
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `fusion`

```

    # Create index on varchar column for full-text search and multiple way fusion.
    res = table_instance.create_index(
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## G

### `get_database`

```
    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")

```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `git`

```
"""
Checkout https://github.com/infiniflow/resource.git under /var/infinity (defined by 'resource_dir' of config file). The jieba dict is
/var/infinit...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `github`

```
"""
Checkout https://github.com/infiniflow/resource.git under /var/infinity (defined by 'resource_dir' of config file). The jieba dict is
/var/infinit...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `graphics`

```
                "num": 5,
                "body": r"周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## H

### `Harmful`

```
                "num": 7,
                "body": r"Office for Harmful Blooms",
                "vec": [4.0, 4.2, 4.3, 4.5],
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `Howard`

```
                "num": 8,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `happily`

```
                "num": 5,
                "body": r"周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `hardware`

```
                "num": 5,
                "body": r"周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `high`

```
                "num": 5,
                "body": r"周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `highlight`

```
    for question in questions:
        qb_result, extra_result = table_instance.output(["num", "body", "_score"]).highlight(["body"]).match_text("body...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## I

### `Ignore`

```
    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)

```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `Inc`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `IndexInfo`

```
        "my_index",
        infinity.index.IndexInfo("body", infinity.index.IndexType.FullText, {"ANALYZER": "chinese"}), infinity.common.ConflictType...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `IndexType`

```
        "my_index",
        infinity.index.IndexInfo("body", infinity.index.IndexType.FullText, {"ANALYZER": "chinese"}), infinity.common.ConflictType...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `Insert`

```

    # Insert 3 rows of data into the 'my_table'
    table_instance.insert(
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `import`

```

import infinity
import sys
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `index`

```

    # Create index on varchar column for full-text search and multiple way fusion.
    res = table_instance.create_index(
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `infiniflow`

```
"""
Checkout https://github.com/infiniflow/resource.git under /var/infinity (defined by 'resource_dir' of config file). The jieba dict is
/var/infinit...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `infinity`

```
"""
This example is to connect local infinity instance, create table, insert data, search the data which Chinese words
"""
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `infinity_embedded`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `infinity_instance`

```
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")

```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `insert`

```
"""
This example is to connect local infinity instance, create table, insert data, search the data which Chinese words
"""
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `instance`

```
"""
This example is to connect local infinity instance, create table, insert data, search the data which Chinese words
"""
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `integer`

```
    table_instance = db_instance.create_table("my_table", {
        "num": {"type": "integer"},
        "body": {"type": "varchar"},
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `into`

```

    # Insert 3 rows of data into the 'my_table'
    table_instance.insert(
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## J

### `jieba`

```
"""
Checkout https://github.com/infiniflow/resource.git under /var/infinity (defined by 'resource_dir' of config file). The jieba dict is
/var/infinit...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## K

### `K3AJ303`

```
                "num": 6,
                "body": r"便携式计算机  Model Name型号：ThinkBook 16 G5+ ARP  输入电压/电流：20V=5A  CMIT ID：2023AP123456  MO: DS-K3AJ303/Dm...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `keyboard`

```
                "num": 5,
                "body": r"周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `local`

```
"""
This example is to connect local infinity instance, create table, insert data, search the data which Chinese words
"""
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## M

### `Model`

```
                "num": 6,
                "body": r"便携式计算机  Model Name型号：ThinkBook 16 G5+ ARP  输入电压/电流：20V=5A  CMIT ID：2023AP123456  MO: DS-K3AJ303/Dm...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `match_text`

```
    for question in questions:
        qb_result, extra_result = table_instance.output(["num", "body", "_score"]).highlight(["body"]).match_text("body...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `member`

```
                "num": 8,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `module`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `motherboard`

```
                "num": 5,
                "body": r"周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `mouse`

```
                "num": 5,
                "body": r"周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `multiple`

```

    # Create index on varchar column for full-text search and multiple way fusion.
    res = table_instance.create_index(
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `my_index`

```
    res = table_instance.create_index(
        "my_index",
        infinity.index.IndexInfo("body", infinity.index.IndexType.FullText, {"ANALYZER": "c...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `my_table`

```

    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## N

### `NetworkAddress`

```
    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))

```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `None`

```
        print(qb_result)
        if extra_result is not None:
            print(extra_result)
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `named`

```

    # Create a table named "my_table"
    table_instance = db_instance.create_table("my_table", {
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `num`

```
    table_instance = db_instance.create_table("my_table", {
        "num": {"type": "integer"},
        "body": {"type": "varchar"},
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## O

### `Office`

```
                "num": 7,
                "body": r"Office for Harmful Blooms",
                "vec": [4.0, 4.2, 4.3, 4.5],
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `open`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `output`

```
    for question in questions:
        qb_result, extra_result = table_instance.output(["num", "body", "_score"]).highlight(["body"]).match_text("body...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## P

### `Project`

```
                "num": 2,
                "body": r"两个月前有报道称，苹果已正式放弃了努力超过十年、投下海量资金的“泰坦计划（Project Titan）”电动车项目。苹果随后解散了大约2000人的开发团队，各人会被分配到其他地方，其中一个很重要的...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `peripheral`

```
                "num": 5,
                "body": r"周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `phrase`

```
        r"羽毛球",  # single term
        r'"羽毛球锦标赛"',  # phrase: adjacent multiple terms
        r"2018年世界羽毛球锦标赛在哪个城市举办？",  # OR multiple terms
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `power`

```
                "num": 5,
                "body": r"周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `print`

```
        qb_result, extra_result = table_instance.output(["num", "body", "_score"]).highlight(["body"]).match_text("body", question, 10).to_pl()
      ...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `probabilistic`

```
                "num": 8,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## Q

### `qb_result`

```
    for question in questions:
        qb_result, extra_result = table_instance.output(["num", "body", "_score"]).highlight(["body"]).match_text("body...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `question`

```

    questions = [
        r"芯片",  # single term
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `questions`

```

    questions = [
        r"芯片",  # single term
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## R

### `remote`

```

    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `res`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `reserved`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `resource`

```
"""
Checkout https://github.com/infiniflow/resource.git under /var/infinity (defined by 'resource_dir' of config file). The jieba dict is
/var/infinit...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `resource_dir`

```
"""
Checkout https://github.com/infiniflow/resource.git under /var/infinity (defined by 'resource_dir' of config file). The jieba dict is
/var/infinit...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `rights`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `rows`

```

    # Insert 3 rows of data into the 'my_table'
    table_instance.insert(
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## S

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `search`

```
"""
This example is to connect local infinity instance, create table, insert data, search the data which Chinese words
"""
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `server`

```

    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `set`

```
                "num": 8,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `single`

```
    questions = [
        r"芯片",  # single term
        r"苹果",  # single term
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `space`

```
                "num": 8,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `storage`

```
                "num": 5,
                "body": r"周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `structure`

```
                "num": 8,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `supply`

```
                "num": 5,
                "body": r"周末我和朋友一起去“电子城”，想挑选一些新的“电脑配件”。那里有各种各样的“hardware”，如“motherboard”、“graphics card”等。我们还看到了一些很“awesome”...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `sys`

```
import infinity
import sys

```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## T

### `TSMC`

```
                "num": 1,
                "body": r"据Wccftech报道，苹果正在开发一种定制芯片，旨在为人工智能（AI）服务器提供动力。暂时还不清楚这款芯片的具体规格，以及具体的实现目标。传闻苹果已选择台积电（TSMC）的3nm制程节点来制造这...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `The`

```
"""
Checkout https://github.com/infiniflow/resource.git under /var/infinity (defined by 'resource_dir' of config file). The jieba dict is
/var/infinit...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `ThinkBook`

```
                "num": 6,
                "body": r"便携式计算机  Model Name型号：ThinkBook 16 G5+ ARP  输入电压/电流：20V=5A  CMIT ID：2023AP123456  MO: DS-K3AJ303/Dm...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `This`

```
"""
This example is to connect local infinity instance, create table, insert data, search the data which Chinese words
"""
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `Titan`

```
                "num": 2,
                "body": r"两个月前有报道称，苹果已正式放弃了努力超过十年、投下海量资金的“泰坦计划（Project Titan）”电动车项目。苹果随后解散了大约2000人的开发团队，各人会被分配到其他地方，其中一个很重要的...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `table`

```
"""
This example is to connect local infinity instance, create table, insert data, search the data which Chinese words
"""
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `table_instance`

```
    # Create a table named "my_table"
    table_instance = db_instance.create_table("my_table", {
        "num": {"type": "integer"},
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `tech`

```
                "num": 1,
                "body": r"据Wccftech报道，苹果正在开发一种定制芯片，旨在为人工智能（AI）服务器提供动力。暂时还不清楚这款芯片的具体规格，以及具体的实现目标。传闻苹果已选择台积电（TSMC）的3nm制程节点来制造这...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `term`

```
    questions = [
        r"芯片",  # single term
        r"苹果",  # single term
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `terms`

```
        r"羽毛球",  # single term
        r'"羽毛球锦标赛"',  # phrase: adjacent multiple terms
        r"2018年世界羽毛球锦标赛在哪个城市举办？",  # OR multiple terms
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `test`

```
                "num": 8,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `text`

```

    # Create index on varchar column for full-text search and multiple way fusion.
    res = table_instance.create_index(
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `that`

```
                "num": 8,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `to_pl`

```
    for question in questions:
        qb_result, extra_result = table_instance.output(["num", "body", "_score"]).highlight(["body"]).match_text("body...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `try`

```

try:
    # Use infinity_embedded module to open a local directory
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `type`

```
    table_instance = db_instance.create_table("my_table", {
        "num": {"type": "integer"},
        "body": {"type": "varchar"},
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `Use`

```
try:
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `used`

```
                "num": 8,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `utf8`

```
Checkout https://github.com/infiniflow/resource.git under /var/infinity (defined by 'resource_dir' of config file). The jieba dict is
/var/infinity/re...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## V

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `var`

```
"""
Checkout https://github.com/infiniflow/resource.git under /var/infinity (defined by 'resource_dir' of config file). The jieba dict is
/var/infinit...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `varchar`

```
        "num": {"type": "integer"},
        "body": {"type": "varchar"},
        "vec": {"type": "vector, 4, float"},
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `vec`

```
        "body": {"type": "varchar"},
        "vec": {"type": "vector, 4, float"},
    })
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `vector`

```
        "body": {"type": "varchar"},
        "vec": {"type": "vector, 4, float"},
    })
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `way`

```

    # Create index on varchar column for full-text search and multiple way fusion.
    res = table_instance.create_index(
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `whether`

```
                "num": 8,
                "body": r"A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `which`

```
"""
This example is to connect local infinity instance, create table, insert data, search the data which Chinese words
"""
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `words`

```
"""
This example is to connect local infinity instance, create table, insert data, search the data which Chinese words
"""
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


## _

### `_score`

```
    for question in questions:
        qb_result, extra_result = table_instance.output(["num", "body", "_score"]).highlight(["body"]).match_text("body...
```

[↑ Back to docs](fulltext_search_zh_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
