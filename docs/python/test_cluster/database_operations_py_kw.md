# Keywords Index: database_operations.py

**Source:** `python/test_cluster/database_operations.py`
**Total Keywords:** 158

---


## A

### `add`

```
            for db_name in databases:
                self.add_database(db_name, ConflictType.Ignore)
                db_object = client.get_database(...
```

[↑ Back to docs](database_operations_py_docs.md)

### `add_database`

```
            for db_name in databases:
                self.add_database(db_name, ConflictType.Ignore)
                db_object = client.get_database(...
```

[↑ Back to docs](database_operations_py_docs.md)

### `add_index`

```
                    for index in indexes:
                        self.add_index(db_name, table_name, index["index_name"], ConflictType.Ignore)

```

[↑ Back to docs](database_operations_py_docs.md)

### `add_table`

```
                    # print(res)
                    self.add_table(db_name, table_name, ConflictType.Ignore)
                    self.set_table_df(db...
```

[↑ Back to docs](database_operations_py_docs.md)

### `already`

```
        if db_name in self.db2tables:
            raise InfinityException(ErrorCode.DUPLICATE_DATABASE_NAME, f"database {db_name} already exists!")

```

[↑ Back to docs](database_operations_py_docs.md)

### `assert`

```
    # print(expected)
    pd.testing.assert_frame_equal(res, expected)

```

[↑ Back to docs](database_operations_py_docs.md)

### `assert_frame_equal`

```
    # print(expected)
    pd.testing.assert_frame_equal(res, expected)

```

[↑ Back to docs](database_operations_py_docs.md)

### `astype`

```
            }
        ).astype({"c1": dtype("int32"), "c2": dtype("object")})
        table_df = pd.concat([table_df, df_to_insert])
```

[↑ Back to docs](database_operations_py_docs.md)


## C

### `ConflictType`

```
import time
from infinity.common import ConflictType
from dataclasses import dataclass
```

[↑ Back to docs](database_operations_py_docs.md)

### `call`

```

    # remember to call this every time you modified a table
    leader_state.set_table_df("default_db", "test_data", table_df)
```

[↑ Back to docs](database_operations_py_docs.md)

### `check_database_exist`

```
        if conflit_type == ConflictType.Ignore:
            self.check_database_exist(db_name)
            if table_name not in self.db2tables:
```

[↑ Back to docs](database_operations_py_docs.md)

### `check_db_exist`

```

    def check_db_exist(self, db_name: str):
        if db_name not in self.db2tables:
```

[↑ Back to docs](database_operations_py_docs.md)

### `check_db_not_exist`

```

    def check_db_not_exist(self, db_name: str):
        if db_name in self.db2tables:
```

[↑ Back to docs](database_operations_py_docs.md)

### `check_index_exist`

```

    def check_index_exist(self, db_name: str, table_name: str, index_name: str):
        self.check_table_exist(db_name, table_name)
```

[↑ Back to docs](database_operations_py_docs.md)

### `check_index_not_exist`

```

    def check_index_not_exist(self, db_name: str, table_name: str, index_name: str):
        self.check_table_exist(db_name, table_name)
```

[↑ Back to docs](database_operations_py_docs.md)

### `check_instance_equal`

```

def check_instance_equal(state: instance_state, client: infinity_http.infinity_http):
    client_state = instance_state(client)
```

[↑ Back to docs](database_operations_py_docs.md)

### `check_instance_table_equal`

```

def check_instance_table_equal(state: instance_state, client: infinity_http.infinity_http, db_name: str,
                               table_name: s...
```

[↑ Back to docs](database_operations_py_docs.md)

### `check_table_exist`

```

    def check_table_exist(self, db_name: str, table_name: str):
        self.check_db_exist(db_name)
```

[↑ Back to docs](database_operations_py_docs.md)

### `check_table_not_exist`

```

    def check_table_not_exist(self, db_name: str, table_name: str):
        self.check_db_exist(db_name)
```

[↑ Back to docs](database_operations_py_docs.md)

### `class`

```
from infinity.common import ConflictType
from dataclasses import dataclass
from typing import Dict, Set, Tuple
```

[↑ Back to docs](database_operations_py_docs.md)

### `clear`

```

# this will clear a instance to its initial state:
# only a default_db is remained
```

[↑ Back to docs](database_operations_py_docs.md)

### `clear_instance`

```
# only a default_db is remained
def clear_instance(state: instance_state, client: infinity_http.infinity_http):
    for db_name, tables in state.db2ta...
```

[↑ Back to docs](database_operations_py_docs.md)

### `client`

```
class instance_state:
    def __init__(self, client: infinity_http.infinity_http = None):
        self.db2tables: Dict[str, Set[str]] = {"default_db":...
```

[↑ Back to docs](database_operations_py_docs.md)

### `client_state`

```
def check_instance_equal(state: instance_state, client: infinity_http.infinity_http):
    client_state = instance_state(client)
    assert state.db2ta...
```

[↑ Back to docs](database_operations_py_docs.md)

### `cluster`

```

# do operations on a cluster of nodes
def do_some_operations_cluster(leader_client: infinity_http.infinity_http, other_clients: [infinity_http.infini...
```

[↑ Back to docs](database_operations_py_docs.md)

### `common`

```
import time
from infinity.common import ConflictType
from dataclasses import dataclass
```

[↑ Back to docs](database_operations_py_docs.md)

### `concat`

```
        ).astype({"c1": dtype("int32"), "c2": dtype("object")})
        table_df = pd.concat([table_df, df_to_insert])

```

[↑ Back to docs](database_operations_py_docs.md)

### `conflict_type`

```

    def add_database(self, db_name: str, conflict_type: ConflictType):
        if conflict_type == ConflictType.Ignore:
```

[↑ Back to docs](database_operations_py_docs.md)

### `conflit_type`

```

    def drop_table(self, db_name: str, table_name: str, conflit_type: ConflictType):
        if conflit_type == ConflictType.Ignore:
```

[↑ Back to docs](database_operations_py_docs.md)

### `create_table`

```
    db = client.get_database("default_db")
    table = db.create_table("test_data", {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}, Conflic...
```

[↑ Back to docs](database_operations_py_docs.md)


## D

### `DB_NOT_EXIST`

```
        if db_name not in self.db2tables:
            raise InfinityException(ErrorCode.DB_NOT_EXIST, f"database {db_name} does not exist!")

```

[↑ Back to docs](database_operations_py_docs.md)

### `DUPLICATE_DATABASE_NAME`

```
        if db_name in self.db2tables:
            raise InfinityException(ErrorCode.DUPLICATE_DATABASE_NAME, f"database {db_name} already exists!")

```

[↑ Back to docs](database_operations_py_docs.md)

### `DUPLICATE_INDEX_NAME`

```
        if index_name in self.dbtable2index:
            raise InfinityException(ErrorCode.DUPLICATE_INDEX_NAME,
                                    f...
```

[↑ Back to docs](database_operations_py_docs.md)

### `DUPLICATE_TABLE_NAME`

```
        if table_name in self.db2tables[db_name]:
            raise InfinityException(ErrorCode.DUPLICATE_TABLE_NAME, f"table {db_name}.{table_name} a...
```

[↑ Back to docs](database_operations_py_docs.md)

### `DataFrame`

```
        self.dbtable2index: Dict[Tuple[str, str], Set[str]] = {}
        self.dbtable2df: Dict[Tuple[str, str], pd.DataFrame] = {}

```

[↑ Back to docs](database_operations_py_docs.md)

### `Dict`

```
from dataclasses import dataclass
from typing import Dict, Set, Tuple

```

[↑ Back to docs](database_operations_py_docs.md)

### `database`

```
        if client is not None:
            databases = client.list_databases().db_names
            for db_name in databases:
```

[↑ Back to docs](database_operations_py_docs.md)

### `databases`

```
        if client is not None:
            databases = client.list_databases().db_names
            for db_name in databases:
```

[↑ Back to docs](database_operations_py_docs.md)

### `dataclass`

```
from infinity.common import ConflictType
from dataclasses import dataclass
from typing import Dict, Set, Tuple
```

[↑ Back to docs](database_operations_py_docs.md)

### `dataclasses`

```
from infinity.common import ConflictType
from dataclasses import dataclass
from typing import Dict, Set, Tuple
```

[↑ Back to docs](database_operations_py_docs.md)

### `db2tables`

```
    def __init__(self, client: infinity_http.infinity_http = None):
        self.db2tables: Dict[str, Set[str]] = {"default_db": set()}
        self.d...
```

[↑ Back to docs](database_operations_py_docs.md)

### `db_name`

```
        if client is not None:
            databases = client.list_databases().db_names
            for db_name in databases:
```

[↑ Back to docs](database_operations_py_docs.md)

### `db_names`

```
        if client is not None:
            databases = client.list_databases().db_names
            for db_name in databases:
```

[↑ Back to docs](database_operations_py_docs.md)

### `db_obj`

```
                self.add_database(db_name, ConflictType.Ignore)
                db_object = client.get_database(db_name)
                tables = db_o...
```

[↑ Back to docs](database_operations_py_docs.md)

### `db_object`

```
                self.add_database(db_name, ConflictType.Ignore)
                db_object = client.get_database(db_name)
                tables = db_o...
```

[↑ Back to docs](database_operations_py_docs.md)

### `dbtable2df`

```
        self.dbtable2index: Dict[Tuple[str, str], Set[str]] = {}
        self.dbtable2df: Dict[Tuple[str, str], pd.DataFrame] = {}

```

[↑ Back to docs](database_operations_py_docs.md)

### `dbtable2index`

```
        self.db2tables: Dict[str, Set[str]] = {"default_db": set()}
        self.dbtable2index: Dict[Tuple[str, str], Set[str]] = {}
        self.dbta...
```

[↑ Back to docs](database_operations_py_docs.md)

### `def`

```
class instance_state:
    def __init__(self, client: infinity_http.infinity_http = None):
        self.db2tables: Dict[str, Set[str]] = {"default_db":...
```

[↑ Back to docs](database_operations_py_docs.md)

### `default_db`

```
    def __init__(self, client: infinity_http.infinity_http = None):
        self.db2tables: Dict[str, Set[str]] = {"default_db": set()}
        self.d...
```

[↑ Back to docs](database_operations_py_docs.md)

### `delete`

```
def do_some_operations(client: infinity_http.infinity_http, state: instance_state):
    table_create_insert_delete_modify(client, state)

```

[↑ Back to docs](database_operations_py_docs.md)

### `df_to_insert`

```
        table.insert([{"c1": i, "c2": [1.0, 2.0, 3.0, 4.0]}])
        df_to_insert = pd.DataFrame(
            {
```

[↑ Back to docs](database_operations_py_docs.md)

### `do_some_operations`

```
# do operations on a single node
def do_some_operations(client: infinity_http.infinity_http, state: instance_state):
    table_create_insert_delete_mo...
```

[↑ Back to docs](database_operations_py_docs.md)

### `do_some_operations_cluster`

```
# do operations on a cluster of nodes
def do_some_operations_cluster(leader_client: infinity_http.infinity_http, other_clients: [infinity_http.infinit...
```

[↑ Back to docs](database_operations_py_docs.md)

### `does`

```
        if db_name not in self.db2tables:
            raise InfinityException(ErrorCode.DB_NOT_EXIST, f"database {db_name} does not exist!")

```

[↑ Back to docs](database_operations_py_docs.md)

### `drop`

```
    # operations to a instance_state()
    # add drop : database, table, index

```

[↑ Back to docs](database_operations_py_docs.md)

### `drop_database`

```

    def drop_database(self, db_name: str, conflict_type: ConflictType):
        if conflict_type == ConflictType.Ignore:
```

[↑ Back to docs](database_operations_py_docs.md)

### `drop_index`

```

    def drop_index(self, db_name: str, table_name: str, index_name: str, conflit_type: ConflictType):
        if conflit_type == ConflictType.Ignore:
```

[↑ Back to docs](database_operations_py_docs.md)

### `drop_table`

```

    def drop_table(self, db_name: str, table_name: str, conflit_type: ConflictType):
        if conflit_type == ConflictType.Ignore:
```

[↑ Back to docs](database_operations_py_docs.md)

### `dtype`

```
import infinity_http
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](database_operations_py_docs.md)


## E

### `Error`

```
        if db_name not in self.db2tables:
            raise InfinityException(ErrorCode.DB_NOT_EXIST, f"database {db_name} does not exist!")

```

[↑ Back to docs](database_operations_py_docs.md)

### `ErrorCode`

```
        if db_name not in self.db2tables:
            raise InfinityException(ErrorCode.DB_NOT_EXIST, f"database {db_name} does not exist!")

```

[↑ Back to docs](database_operations_py_docs.md)

### `elif`

```
                return
        elif conflict_type == ConflictType.Error:
            self.check_db_not_exist(db_name)
```

[↑ Back to docs](database_operations_py_docs.md)

### `else`

```
            return self.dbtable2df[(db_name, table_name)]
        else:
            return None
```

[↑ Back to docs](database_operations_py_docs.md)

### `every`

```

    # remember to call this every time you modified a table
    leader_state.set_table_df("default_db", "test_data", table_df)
```

[↑ Back to docs](database_operations_py_docs.md)

### `exist`

```

    def check_db_exist(self, db_name: str):
        if db_name not in self.db2tables:
```

[↑ Back to docs](database_operations_py_docs.md)

### `exists`

```
        if db_name in self.db2tables:
            raise InfinityException(ErrorCode.DUPLICATE_DATABASE_NAME, f"database {db_name} already exists!")

```

[↑ Back to docs](database_operations_py_docs.md)

### `expected`

```
    res, extra_result = table_obj.output(["*"]).to_df()
    expected = state.get_table_df(db_name, table_name)
    # print("res = ")
```

[↑ Back to docs](database_operations_py_docs.md)

### `exsiting`

```
    table_df = leader_state.get_table_df("default_db", "test_data")
    # print("got the exsiting table_df")
    # print(table_df)
```

[↑ Back to docs](database_operations_py_docs.md)

### `extra_result`

```
                    table_object = db_object.get_table(table_name)
                    df, extra_result = table_object.output(["*"]).to_df()
         ...
```

[↑ Back to docs](database_operations_py_docs.md)


## F

### `float`

```
    db = client.get_database("default_db")
    table = db.create_table("test_data", {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}, Conflic...
```

[↑ Back to docs](database_operations_py_docs.md)

### `for`

```
            databases = client.list_databases().db_names
            for db_name in databases:
                self.add_database(db_name, ConflictType...
```

[↑ Back to docs](database_operations_py_docs.md)

### `format`

```
    for i in range(0, 10, 2):
        table.delete(str.format("c1={}", i))
        table_df = table_df[table_df["c1"] != i]
```

[↑ Back to docs](database_operations_py_docs.md)

### `from`

```
import infinity_http
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](database_operations_py_docs.md)


## G

### `get_all_tables`

```
                db_object = client.get_database(db_name)
                tables = db_object.get_all_tables()
                for table_name in tables:
```

[↑ Back to docs](database_operations_py_docs.md)

### `get_database`

```
                self.add_database(db_name, ConflictType.Ignore)
                db_object = client.get_database(db_name)
                tables = db_o...
```

[↑ Back to docs](database_operations_py_docs.md)

### `get_table`

```
                for table_name in tables:
                    table_object = db_object.get_table(table_name)
                    df, extra_result = ta...
```

[↑ Back to docs](database_operations_py_docs.md)

### `get_table_df`

```

    def get_table_df(self, db_name: str, table_name: str) -> pd.DataFrame | None:
        self.check_table_exist(db_name, table_name)
```

[↑ Back to docs](database_operations_py_docs.md)

### `got`

```
    table_df = leader_state.get_table_df("default_db", "test_data")
    # print("got the exsiting table_df")
    # print(table_df)
```

[↑ Back to docs](database_operations_py_docs.md)


## I

### `INDEX_NOT_EXIST`

```
        if index_name not in self.dbtable2index:
            raise InfinityException(ErrorCode.INDEX_NOT_EXIST,
                                    f"...
```

[↑ Back to docs](database_operations_py_docs.md)

### `Ignore`

```
            for db_name in databases:
                self.add_database(db_name, ConflictType.Ignore)
                db_object = client.get_database(...
```

[↑ Back to docs](database_operations_py_docs.md)

### `InfinityException`

```
        if db_name not in self.db2tables:
            raise InfinityException(ErrorCode.DB_NOT_EXIST, f"database {db_name} does not exist!")

```

[↑ Back to docs](database_operations_py_docs.md)

### `import`

```
import time

```

[↑ Back to docs](database_operations_py_docs.md)

### `index`

```
        self.db2tables: Dict[str, Set[str]] = {"default_db": set()}
        self.dbtable2index: Dict[Tuple[str, str], Set[str]] = {}
        self.dbta...
```

[↑ Back to docs](database_operations_py_docs.md)

### `index_list`

```
                    self.set_table_df(db_name, table_name, df)
                    indexes = table_object.list_indexes().index_list
                  ...
```

[↑ Back to docs](database_operations_py_docs.md)

### `index_name`

```
                    for index in indexes:
                        self.add_index(db_name, table_name, index["index_name"], ConflictType.Ignore)

```

[↑ Back to docs](database_operations_py_docs.md)

### `indexes`

```
                    self.set_table_df(db_name, table_name, df)
                    indexes = table_object.list_indexes().index_list
                  ...
```

[↑ Back to docs](database_operations_py_docs.md)

### `infinity`

```

import infinity_http
from numpy import dtype
```

[↑ Back to docs](database_operations_py_docs.md)

### `infinity_http`

```

import infinity_http
from numpy import dtype
```

[↑ Back to docs](database_operations_py_docs.md)

### `initial`

```
                    res, _, _ = table_object.output(["*"]).to_result()
                    # print(f"instance_state initializing, table {db_name}.{tab...
```

[↑ Back to docs](database_operations_py_docs.md)

### `initializing`

```
                    res, _, _ = table_object.output(["*"]).to_result()
                    # print(f"instance_state initializing, table {db_name}.{tab...
```

[↑ Back to docs](database_operations_py_docs.md)

### `insert`

```
def do_some_operations(client: infinity_http.infinity_http, state: instance_state):
    table_create_insert_delete_modify(client, state)

```

[↑ Back to docs](database_operations_py_docs.md)

### `instance`

```

class instance_state:
    def __init__(self, client: infinity_http.infinity_http = None):
```

[↑ Back to docs](database_operations_py_docs.md)

### `instance_state`

```

class instance_state:
    def __init__(self, client: infinity_http.infinity_http = None):
```

[↑ Back to docs](database_operations_py_docs.md)

### `int`

```
                    res, _, _ = table_object.output(["*"]).to_result()
                    # print(f"instance_state initializing, table {db_name}.{tab...
```

[↑ Back to docs](database_operations_py_docs.md)

### `int32`

```
            }
        ).astype({"c1": dtype("int32"), "c2": dtype("object")})
        table_df = pd.concat([table_df, df_to_insert])
```

[↑ Back to docs](database_operations_py_docs.md)

### `items`

```
def clear_instance(state: instance_state, client: infinity_http.infinity_http):
    for db_name, tables in state.db2tables.items():
        if db_name...
```

[↑ Back to docs](database_operations_py_docs.md)

### `its`

```

# this will clear a instance to its initial state:
# only a default_db is remained
```

[↑ Back to docs](database_operations_py_docs.md)


## L

### `leader_client`

```
# do operations on a cluster of nodes
def do_some_operations_cluster(leader_client: infinity_http.infinity_http, other_clients: [infinity_http.infinit...
```

[↑ Back to docs](database_operations_py_docs.md)

### `leader_state`

```
def do_some_operations_cluster(leader_client: infinity_http.infinity_http, other_clients: [infinity_http.infinity_http],
                             ...
```

[↑ Back to docs](database_operations_py_docs.md)

### `list_databases`

```
        if client is not None:
            databases = client.list_databases().db_names
            for db_name in databases:
```

[↑ Back to docs](database_operations_py_docs.md)

### `list_indexes`

```
                    self.set_table_df(db_name, table_name, df)
                    indexes = table_object.list_indexes().index_list
                  ...
```

[↑ Back to docs](database_operations_py_docs.md)

### `loc`

```
    #     table.update(str.format("c1={}", i), {"c2" : [1.0, 1.0, 1.0, 1.0]})
    #     table_df.loc[table_df["c1"] == i, "c2"] = [1.0, 1.0, 1.0, 1.0]...
```

[↑ Back to docs](database_operations_py_docs.md)


## M

### `modified`

```

    # remember to call this every time you modified a table
    leader_state.set_table_df("default_db", "test_data", table_df)
```

[↑ Back to docs](database_operations_py_docs.md)


## N

### `None`

```
class instance_state:
    def __init__(self, client: infinity_http.infinity_http = None):
        self.db2tables: Dict[str, Set[str]] = {"default_db":...
```

[↑ Back to docs](database_operations_py_docs.md)

### `node`

```

# do operations on a single node
def do_some_operations(client: infinity_http.infinity_http, state: instance_state):
```

[↑ Back to docs](database_operations_py_docs.md)

### `nodes`

```

# do operations on a cluster of nodes
def do_some_operations_cluster(leader_client: infinity_http.infinity_http, other_clients: [infinity_http.infini...
```

[↑ Back to docs](database_operations_py_docs.md)

### `not`

```

        if client is not None:
            databases = client.list_databases().db_names
```

[↑ Back to docs](database_operations_py_docs.md)

### `numpy`

```
import infinity_http
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](database_operations_py_docs.md)


## O

### `object`

```
                self.add_database(db_name, ConflictType.Ignore)
                db_object = client.get_database(db_name)
                tables = db_o...
```

[↑ Back to docs](database_operations_py_docs.md)

### `only`

```
# this will clear a instance to its initial state:
# only a default_db is remained
def clear_instance(state: instance_state, client: infinity_http.inf...
```

[↑ Back to docs](database_operations_py_docs.md)

### `operations`

```

    # operations to a instance_state()
    # add drop : database, table, index
```

[↑ Back to docs](database_operations_py_docs.md)

### `other_clients`

```
# do operations on a cluster of nodes
def do_some_operations_cluster(leader_client: infinity_http.infinity_http, other_clients: [infinity_http.infinit...
```

[↑ Back to docs](database_operations_py_docs.md)

### `output`

```
                    table_object = db_object.get_table(table_name)
                    df, extra_result = table_object.output(["*"]).to_df()
         ...
```

[↑ Back to docs](database_operations_py_docs.md)


## P

### `pandas`

```
from numpy import dtype
import pandas as pd
import time
```

[↑ Back to docs](database_operations_py_docs.md)

### `pop`

```
        for table_name in self.db2tables[db_name]:
            self.dbtable2df.pop((db_name, table_name))
            self.dbtable2index.pop((db_name,...
```

[↑ Back to docs](database_operations_py_docs.md)

### `print`

```
                    res, _, _ = table_object.output(["*"]).to_result()
                    # print(f"instance_state initializing, table {db_name}.{tab...
```

[↑ Back to docs](database_operations_py_docs.md)


## R

### `raise`

```
        if db_name not in self.db2tables:
            raise InfinityException(ErrorCode.DB_NOT_EXIST, f"database {db_name} does not exist!")

```

[↑ Back to docs](database_operations_py_docs.md)

### `range`

```

    for i in range(0, 10):
        table.insert([{"c1": i, "c2": [1.0, 2.0, 3.0, 4.0]}])
```

[↑ Back to docs](database_operations_py_docs.md)

### `remained`

```
# this will clear a instance to its initial state:
# only a default_db is remained
def clear_instance(state: instance_state, client: infinity_http.inf...
```

[↑ Back to docs](database_operations_py_docs.md)

### `remember`

```

    # remember to call this every time you modified a table
    leader_state.set_table_df("default_db", "test_data", table_df)
```

[↑ Back to docs](database_operations_py_docs.md)

### `remove`

```

        self.db2tables[db_name].remove(table_name)
        self.dbtable2index.pop((db_name, table_name))
```

[↑ Back to docs](database_operations_py_docs.md)

### `res`

```
                    table_object = db_object.get_table(table_name)
                    df, extra_result = table_object.output(["*"]).to_df()
         ...
```

[↑ Back to docs](database_operations_py_docs.md)

### `reset_index`

```
    def set_table_df(self, db_name: str, table_name: str, df: pd.DataFrame):
        df = df.reset_index(drop=True)
        # print(f"setting {db_name...
```

[↑ Back to docs](database_operations_py_docs.md)

### `return`

```
            if db_name in self.db2tables:
                return
        elif conflict_type == ConflictType.Error:
```

[↑ Back to docs](database_operations_py_docs.md)


## S

### `Set`

```
from dataclasses import dataclass
from typing import Dict, Set, Tuple

```

[↑ Back to docs](database_operations_py_docs.md)

### `self`

```
class instance_state:
    def __init__(self, client: infinity_http.infinity_http = None):
        self.db2tables: Dict[str, Set[str]] = {"default_db":...
```

[↑ Back to docs](database_operations_py_docs.md)

### `set`

```
    def __init__(self, client: infinity_http.infinity_http = None):
        self.db2tables: Dict[str, Set[str]] = {"default_db": set()}
        self.d...
```

[↑ Back to docs](database_operations_py_docs.md)

### `set_table_df`

```
                    self.add_table(db_name, table_name, ConflictType.Ignore)
                    self.set_table_df(db_name, table_name, df)
          ...
```

[↑ Back to docs](database_operations_py_docs.md)

### `setting`

```
        df = df.reset_index(drop=True)
        # print(f"setting {db_name}.{table_name} = ")
        # print(df)
```

[↑ Back to docs](database_operations_py_docs.md)

### `single`

```

# do operations on a single node
def do_some_operations(client: infinity_http.infinity_http, state: instance_state):
```

[↑ Back to docs](database_operations_py_docs.md)

### `sleep`

```
    table_create_insert_delete_modify(leader_client, leader_state)
    time.sleep(1)
    for client in other_clients:
```

[↑ Back to docs](database_operations_py_docs.md)

### `state`

```

class instance_state:
    def __init__(self, client: infinity_http.infinity_http = None):
```

[↑ Back to docs](database_operations_py_docs.md)

### `str`

```
    def __init__(self, client: infinity_http.infinity_http = None):
        self.db2tables: Dict[str, Set[str]] = {"default_db": set()}
        self.d...
```

[↑ Back to docs](database_operations_py_docs.md)


## T

### `TABLE_NOT_EXIST`

```
        if table_name not in self.db2tables[db_name]:
            raise InfinityException(ErrorCode.TABLE_NOT_EXIST, f"table {db_name}.{table_name} do...
```

[↑ Back to docs](database_operations_py_docs.md)

### `True`

```
    def set_table_df(self, db_name: str, table_name: str, df: pd.DataFrame):
        df = df.reset_index(drop=True)
        # print(f"setting {db_name...
```

[↑ Back to docs](database_operations_py_docs.md)

### `Tuple`

```
from dataclasses import dataclass
from typing import Dict, Set, Tuple

```

[↑ Back to docs](database_operations_py_docs.md)

### `table`

```
    def __init__(self, client: infinity_http.infinity_http = None):
        self.db2tables: Dict[str, Set[str]] = {"default_db": set()}
        self.d...
```

[↑ Back to docs](database_operations_py_docs.md)

### `table_create_insert_delete_modify`

```
def do_some_operations(client: infinity_http.infinity_http, state: instance_state):
    table_create_insert_delete_modify(client, state)

```

[↑ Back to docs](database_operations_py_docs.md)

### `table_create_insert_delete_modify_verify`

```
    for client in other_clients:
        table_create_insert_delete_modify_verify(client, leader_state)
    return
```

[↑ Back to docs](database_operations_py_docs.md)

### `table_df`

```
                    self.add_table(db_name, table_name, ConflictType.Ignore)
                    self.set_table_df(db_name, table_name, df)
          ...
```

[↑ Back to docs](database_operations_py_docs.md)

### `table_name`

```
                tables = db_object.get_all_tables()
                for table_name in tables:
                    table_object = db_object.get_table(t...
```

[↑ Back to docs](database_operations_py_docs.md)

### `table_obj`

```
                for table_name in tables:
                    table_object = db_object.get_table(table_name)
                    df, extra_result = ta...
```

[↑ Back to docs](database_operations_py_docs.md)

### `table_object`

```
                for table_name in tables:
                    table_object = db_object.get_table(table_name)
                    df, extra_result = ta...
```

[↑ Back to docs](database_operations_py_docs.md)

### `tables`

```
    def __init__(self, client: infinity_http.infinity_http = None):
        self.db2tables: Dict[str, Set[str]] = {"default_db": set()}
        self.d...
```

[↑ Back to docs](database_operations_py_docs.md)

### `test_data`

```
    db = client.get_database("default_db")
    table = db.create_table("test_data", {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}, Conflic...
```

[↑ Back to docs](database_operations_py_docs.md)

### `testing`

```
    # print(expected)
    pd.testing.assert_frame_equal(res, expected)

```

[↑ Back to docs](database_operations_py_docs.md)

### `the`

```
# do operations on a cluster of nodes
def do_some_operations_cluster(leader_client: infinity_http.infinity_http, other_clients: [infinity_http.infinit...
```

[↑ Back to docs](database_operations_py_docs.md)

### `this`

```

# this will clear a instance to its initial state:
# only a default_db is remained
```

[↑ Back to docs](database_operations_py_docs.md)

### `time`

```
import time

```

[↑ Back to docs](database_operations_py_docs.md)

### `to_df`

```
                    table_object = db_object.get_table(table_name)
                    df, extra_result = table_object.output(["*"]).to_df()
         ...
```

[↑ Back to docs](database_operations_py_docs.md)

### `to_result`

```
                    df, extra_result = table_object.output(["*"]).to_df()
                    res, _, _ = table_object.output(["*"]).to_result()
     ...
```

[↑ Back to docs](database_operations_py_docs.md)

### `type`

```
import infinity_http
from numpy import dtype
import pandas as pd
```

[↑ Back to docs](database_operations_py_docs.md)

### `typing`

```
from dataclasses import dataclass
from typing import Dict, Set, Tuple

```

[↑ Back to docs](database_operations_py_docs.md)


## U

### `update`

```
    # for i in range(1, 10, 2):
    #     table.update(str.format("c1={}", i), {"c2" : [1.0, 1.0, 1.0, 1.0]})
    #     table_df.loc[table_df["c1"] ==...
```

[↑ Back to docs](database_operations_py_docs.md)


## V

### `vector`

```
    db = client.get_database("default_db")
    table = db.create_table("test_data", {"c1": {"type": "int"}, "c2": {"type": "vector,4,float"}}, Conflic...
```

[↑ Back to docs](database_operations_py_docs.md)


## W

### `will`

```

# this will clear a instance to its initial state:
# only a default_db is remained
```

[↑ Back to docs](database_operations_py_docs.md)


## Y

### `you`

```

    # remember to call this every time you modified a table
    leader_state.set_table_df("default_db", "test_data", table_df)
```

[↑ Back to docs](database_operations_py_docs.md)


## _

### `__init__`

```
class instance_state:
    def __init__(self, client: infinity_http.infinity_http = None):
        self.db2tables: Dict[str, Set[str]] = {"default_db":...
```

[↑ Back to docs](database_operations_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
