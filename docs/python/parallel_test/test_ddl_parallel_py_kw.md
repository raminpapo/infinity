# Keywords Index: test_ddl_parallel.py

**Source:** `python/parallel_test/test_ddl_parallel.py`
**Total Keywords:** 132

---


## A

### `and`

```
import pytest
import random
from threading import Thread
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `append`

```
        for i in range(kNumThread):
            threads.append(Thread(target=self.random_exec, args=[connection_pool, end_time, i]))

```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `args`

```
        for i in range(kNumThread):
            threads.append(Thread(target=self.random_exec, args=[connection_pool, end_time, i]))

```

[↑ Back to docs](test_ddl_parallel_py_docs.md)


## B

### `body`

```
               {"c1": {"type": "vector,512,float"}, "c2": {"type": "vector,1024,int"}, "c3": {"type": "float"}}]
fulltext_columns = [{"doctitle": {"ty...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)


## C

### `ConflictType`

```
from threading import Thread
from infinity.common import ConflictType
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `ConnectionPool`

```
from infinity.common import ConflictType
from infinity.connection_pool import ConnectionPool
from infinity.remote_thrift.infinity import RemoteThriftI...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `centroids_count`

```
vector_index_type = [index.IndexType.IVF, index.IndexType.Hnsw]
vector_index_option = [[index.InitParameter("centroids_count", "128"), index.InitParam...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `class`

```

class TestDDLParallel:
    def test_dll_parallel(self, get_infinity_connection_pool):
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `column`

```
table_names = ["vec1", "vec2", "vec3", "fulltext1", "fulltext2", "fulltext3"]
vec_columns = [{"c1": {"type": "vector,1024,float"}, "c2": {"type": "vec...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `common`

```
from threading import Thread
from infinity.common import ConflictType
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `conflict_type`

```
            if db_name != "default_db" and db_name.startswith('dll_parallel'):
                infinity_obj.drop_database(db_name, conflict_type=Confl...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `connection_pool`

```
from infinity.common import ConflictType
from infinity.connection_pool import ConnectionPool
from infinity.remote_thrift.infinity import RemoteThriftI...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `create`

```
            if 0 <= rand_v < 1:
                self.create_database(infinity_obj)
            elif 1 <= rand_v < 2:
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `create_database`

```
            if 0 <= rand_v < 1:
                self.create_database(infinity_obj)
            elif 1 <= rand_v < 2:
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `create_index`

```
            elif 10 <= rand_v < 55:
                self.create_index(infinity_obj)
            else:
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `create_table`

```
            elif 2 <= rand_v < 6:
                self.create_table(infinity_obj)
            elif 6 <= rand_v < 10:
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)


## D

### `database`

```
        infinity_obj = connection_pool.get_conn()
        infinity_obj.get_database("default_db")
        databases = infinity_obj.list_databases().db...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `databases`

```
        infinity_obj.get_database("default_db")
        databases = infinity_obj.list_databases().db_names
        print(databases)
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `db_name`

```

db_names = ["dll_parallel_a", "dll_parallel_b", "dll_parallel_c", "dll_parallel_d", "dll_parallel_e"]
table_names = ["vec1", "vec2", "vec3", "fulltex...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `db_names`

```

db_names = ["dll_parallel_a", "dll_parallel_b", "dll_parallel_c", "dll_parallel_d", "dll_parallel_e"]
table_names = ["vec1", "vec2", "vec3", "fulltex...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `db_obj`

```
            table_name = table_names[random.randint(0, len(table_names) - 1)]
            db_obj = infinity_obj.get_database(db_name)
            if (...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `def`

```
class TestDDLParallel:
    def test_dll_parallel(self, get_infinity_connection_pool):
        self.logger = logging.getLogger("run_parallel_test")
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `default_db`

```
        infinity_obj = connection_pool.get_conn()
        infinity_obj.get_database("default_db")
        databases = infinity_obj.list_databases().db...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `dll_parallel`

```

db_names = ["dll_parallel_a", "dll_parallel_b", "dll_parallel_c", "dll_parallel_d", "dll_parallel_e"]
table_names = ["vec1", "vec2", "vec3", "fulltex...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `dll_parallel_a`

```

db_names = ["dll_parallel_a", "dll_parallel_b", "dll_parallel_c", "dll_parallel_d", "dll_parallel_e"]
table_names = ["vec1", "vec2", "vec3", "fulltex...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `dll_parallel_b`

```

db_names = ["dll_parallel_a", "dll_parallel_b", "dll_parallel_c", "dll_parallel_d", "dll_parallel_e"]
table_names = ["vec1", "vec2", "vec3", "fulltex...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `dll_parallel_c`

```

db_names = ["dll_parallel_a", "dll_parallel_b", "dll_parallel_c", "dll_parallel_d", "dll_parallel_e"]
table_names = ["vec1", "vec2", "vec3", "fulltex...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `dll_parallel_d`

```

db_names = ["dll_parallel_a", "dll_parallel_b", "dll_parallel_c", "dll_parallel_d", "dll_parallel_e"]
table_names = ["vec1", "vec2", "vec3", "fulltex...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `dll_parallel_e`

```

db_names = ["dll_parallel_a", "dll_parallel_b", "dll_parallel_c", "dll_parallel_d", "dll_parallel_e"]
table_names = ["vec1", "vec2", "vec3", "fulltex...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `docdate`

```
               {"c1": {"type": "vector,512,float"}, "c2": {"type": "vector,1024,int"}, "c3": {"type": "float"}}]
fulltext_columns = [{"doctitle": {"ty...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `doctitle`

```
               {"c1": {"type": "vector,512,float"}, "c2": {"type": "vector,1024,int"}, "c3": {"type": "float"}}]
fulltext_columns = [{"doctitle": {"ty...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `drop`

```
            if db_name != "default_db" and db_name.startswith('dll_parallel'):
                infinity_obj.drop_database(db_name, conflict_type=Confl...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `drop_database`

```
            if db_name != "default_db" and db_name.startswith('dll_parallel'):
                infinity_obj.drop_database(db_name, conflict_type=Confl...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `drop_index`

```
            else:
                self.drop_index(infinity_obj)
            time.sleep(0.2)
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `drop_table`

```
            elif 6 <= rand_v < 10:
                self.drop_table(infinity_obj)
            elif 10 <= rand_v < 55:
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)


## E

### `Exception`

```
                threads[i].join()
        except Exception as e:
            self.logger.error(f"test_ddl_parallel failed: {e}")
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `ef_construction`

```
                           index.InitParameter("M", "16"),
                           index.InitParameter("ef_construction", "50"),
                  ...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `elif`

```
                self.create_database(infinity_obj)
            elif 1 <= rand_v < 2:
                self.drop_database(infinity_obj)
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `else`

```
            self.logger.error(f"test_ddl_parallel failed: {e}")
        else:
            self.logger.info("test_ddl_parallel end")
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `end`

```
        threads = []
        end_time = time.time() + kRunningTime
        for i in range(kNumThread):
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `end_time`

```
        threads = []
        end_time = time.time() + kRunningTime
        for i in range(kNumThread):
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `error`

```
        except Exception as e:
            self.logger.error(f"test_ddl_parallel failed: {e}")
        else:
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `except`

```
                threads[i].join()
        except Exception as e:
            self.logger.error(f"test_ddl_parallel failed: {e}")
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `exist_indexes`

```
                table_obj = db_obj.get_table(table_name)
                exist_indexes = table_obj.list_indexes().index_names
                if (len(...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `exist_tables`

```
            db_obj = infinity_obj.get_database(db_name)
            exist_tables = db_obj.list_tables().table_names
        except Exception as e:
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)


## F

### `FullText`

```
                    index_on = fulltext_indexes_on[random.randint(0, len(fulltext_indexes_on) - 1)]
                    index_type = index.IndexType.F...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `failed`

```
        except Exception as e:
            self.logger.error(f"test_ddl_parallel failed: {e}")
        else:
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `float`

```
table_names = ["vec1", "vec2", "vec3", "fulltext1", "fulltext2", "fulltext3"]
vec_columns = [{"c1": {"type": "vector,1024,float"}, "c2": {"type": "vec...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `for`

```
        end_time = time.time() + kRunningTime
        for i in range(kNumThread):
            threads.append(Thread(target=self.random_exec, args=[con...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `from`

```
import random
from threading import Thread
from infinity.common import ConflictType
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `fulltext1`

```
db_names = ["dll_parallel_a", "dll_parallel_b", "dll_parallel_c", "dll_parallel_d", "dll_parallel_e"]
table_names = ["vec1", "vec2", "vec3", "fulltext...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `fulltext2`

```
db_names = ["dll_parallel_a", "dll_parallel_b", "dll_parallel_c", "dll_parallel_d", "dll_parallel_e"]
table_names = ["vec1", "vec2", "vec3", "fulltext...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `fulltext3`

```
db_names = ["dll_parallel_a", "dll_parallel_b", "dll_parallel_c", "dll_parallel_d", "dll_parallel_e"]
table_names = ["vec1", "vec2", "vec3", "fulltext...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `fulltext_columns`

```
               {"c1": {"type": "vector,512,float"}, "c2": {"type": "vector,1024,int"}, "c3": {"type": "float"}}]
fulltext_columns = [{"doctitle": {"ty...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `fulltext_indexes_on`

```
vec_indexes_on = ["c1", "c2"]
fulltext_indexes_on = ["doctitle", "docdate"]
vector_index_type = [index.IndexType.IVF, index.IndexType.Hnsw]
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)


## G

### `get_conn`

```

        infinity_obj = connection_pool.get_conn()
        infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `get_database`

```
        infinity_obj = connection_pool.get_conn()
        infinity_obj.get_database("default_db")
        databases = infinity_obj.list_databases().db...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `get_infinity_connection_pool`

```
class TestDDLParallel:
    def test_dll_parallel(self, get_infinity_connection_pool):
        self.logger = logging.getLogger("run_parallel_test")
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `get_table`

```
                index_on = "untitled_index_name"
                table_obj = db_obj.get_table(table_name)
                if table_name[0:3] == "vec":
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)


## H

### `Hnsw`

```
fulltext_indexes_on = ["doctitle", "docdate"]
vector_index_type = [index.IndexType.IVF, index.IndexType.Hnsw]
vector_index_option = [[index.InitParame...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)


## I

### `IVF`

```
fulltext_indexes_on = ["doctitle", "docdate"]
vector_index_type = [index.IndexType.IVF, index.IndexType.Hnsw]
vector_index_option = [[index.InitParame...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `Ignore`

```
            if db_name != "default_db" and db_name.startswith('dll_parallel'):
                infinity_obj.drop_database(db_name, conflict_type=Confl...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `IndexInfo`

```
                    index_option = None
                table_obj.create_index(index_on, index.IndexInfo(index_on, index_type, index_option),
        ...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `IndexType`

```
fulltext_indexes_on = ["doctitle", "docdate"]
vector_index_type = [index.IndexType.IVF, index.IndexType.Hnsw]
vector_index_option = [[index.InitParame...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `InitParameter`

```
vector_index_type = [index.IndexType.IVF, index.IndexType.Hnsw]
vector_index_option = [[index.InitParameter("centroids_count", "128"), index.InitParam...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `import`

```
import logging
import time
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `index`

```

import infinity.index as index
import pytest
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `index_name`

```
            try:
                index_on = "untitled_index_name"
                table_obj = db_obj.get_table(table_name)
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `index_names`

```
                table_obj = db_obj.get_table(table_name)
                exist_indexes = table_obj.list_indexes().index_names
                if (len(...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `index_on`

```
            try:
                index_on = "untitled_index_name"
                table_obj = db_obj.get_table(table_name)
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `index_option`

```
vector_index_type = [index.IndexType.IVF, index.IndexType.Hnsw]
vector_index_option = [[index.InitParameter("centroids_count", "128"), index.InitParam...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `index_type`

```
fulltext_indexes_on = ["doctitle", "docdate"]
vector_index_type = [index.IndexType.IVF, index.IndexType.Hnsw]
vector_index_option = [[index.InitParame...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `index_type_choice`

```
                    index_on = vec_indexes_on[random.randint(0, len(vec_indexes_on) - 1)]
                    index_type_choice = random.randint(0, le...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `infinity`

```

import infinity.index as index
import pytest
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `infinity_obj`

```

        infinity_obj = connection_pool.get_conn()
        infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `info`

```
        try:
            self.logger.info("test_ddl_parallel start")
            for i in range(len(threads)):
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `int`

```
table_names = ["vec1", "vec2", "vec3", "fulltext1", "fulltext2", "fulltext3"]
vec_columns = [{"c1": {"type": "vector,1024,float"}, "c2": {"type": "vec...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)


## J

### `join`

```
            for i in range(len(threads)):
                threads[i].join()
        except Exception as e:
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)


## L

### `len`

```
            self.logger.info("test_ddl_parallel start")
            for i in range(len(threads)):
                threads[i].start()
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `list_databases`

```
        infinity_obj.get_database("default_db")
        databases = infinity_obj.list_databases().db_names
        print(databases)
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `list_indexes`

```
                                       conflict_type=ConflictType.Ignore)
                res = table_obj.list_indexes()
                print(res)
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `list_tables`

```
            db_obj.create_table(table_name, column, conflict_type=ConflictType.Ignore)
            # res = db_obj.list_tables()
            # print(re...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `logger`

```
    def test_dll_parallel(self, get_infinity_connection_pool):
        self.logger = logging.getLogger("run_parallel_test")

```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `logging`

```
import logging
import time
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)


## M

### `metric`

```
vector_index_type = [index.IndexType.IVF, index.IndexType.Hnsw]
vector_index_option = [[index.InitParameter("centroids_count", "128"), index.InitParam...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)


## N

### `None`

```
                    index_type = index.IndexType.FullText
                    index_option = None
                table_obj.create_index(index_on, ind...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)


## P

### `print`

```
        databases = infinity_obj.list_databases().db_names
        print(databases)
        for db_name in databases:
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `pytest`

```
import infinity.index as index
import pytest
import random
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)


## R

### `RemoteThriftInfinityConnection`

```
from infinity.connection_pool import ConnectionPool
from infinity.remote_thrift.infinity import RemoteThriftInfinityConnection

```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `rand_v`

```
        while time.time() < end_time:
            rand_v = random.randint(0, 99)
            if 0 <= rand_v < 1:
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `randint`

```
        while time.time() < end_time:
            rand_v = random.randint(0, 99)
            if 0 <= rand_v < 1:
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `random`

```
import pytest
import random
from threading import Thread
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `random_exec`

```
        for i in range(kNumThread):
            threads.append(Thread(target=self.random_exec, args=[connection_pool, end_time, i]))

```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `range`

```
        end_time = time.time() + kRunningTime
        for i in range(kNumThread):
            threads.append(Thread(target=self.random_exec, args=[con...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `release_conn`

```
            time.sleep(0.2)
        connection_pool.release_conn(infinity_obj)

```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `remote_thrift`

```
from infinity.connection_pool import ConnectionPool
from infinity.remote_thrift.infinity import RemoteThriftInfinityConnection

```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `res`

```
            try:
                res = infinity_obj.show_database()
            except Exception:
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `return`

```
            self.logger.info(f"drop table in database {db_name} failed")
            return
        if (len(exist_tables) > 0):
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `run_parallel_test`

```
    def test_dll_parallel(self, get_infinity_connection_pool):
        self.logger = logging.getLogger("run_parallel_test")

```

[↑ Back to docs](test_ddl_parallel_py_docs.md)


## S

### `self`

```
class TestDDLParallel:
    def test_dll_parallel(self, get_infinity_connection_pool):
        self.logger = logging.getLogger("run_parallel_test")
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `show`

```
            try:
                res = infinity_obj.show_database()
            except Exception:
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `show_database`

```
            try:
                res = infinity_obj.show_database()
            except Exception:
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `sleep`

```
                self.drop_index(infinity_obj)
            time.sleep(0.2)
        connection_pool.release_conn(infinity_obj)
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `start`

```
        try:
            self.logger.info("test_ddl_parallel start")
            for i in range(len(threads)):
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `startswith`

```
        for db_name in databases:
            if db_name != "default_db" and db_name.startswith('dll_parallel'):
                infinity_obj.drop_dat...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)


## T

### `TestDDLParallel`

```

class TestDDLParallel:
    def test_dll_parallel(self, get_infinity_connection_pool):
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `Thread`

```
import random
from threading import Thread
from infinity.common import ConflictType
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `table`

```
db_names = ["dll_parallel_a", "dll_parallel_b", "dll_parallel_c", "dll_parallel_d", "dll_parallel_e"]
table_names = ["vec1", "vec2", "vec3", "fulltext...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `table_name`

```
db_names = ["dll_parallel_a", "dll_parallel_b", "dll_parallel_c", "dll_parallel_d", "dll_parallel_e"]
table_names = ["vec1", "vec2", "vec3", "fulltext...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `table_names`

```
db_names = ["dll_parallel_a", "dll_parallel_b", "dll_parallel_c", "dll_parallel_d", "dll_parallel_e"]
table_names = ["vec1", "vec2", "vec3", "fulltext...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `table_obj`

```
                index_on = "untitled_index_name"
                table_obj = db_obj.get_table(table_name)
                if table_name[0:3] == "vec":
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `target`

```
        for i in range(kNumThread):
            threads.append(Thread(target=self.random_exec, args=[connection_pool, end_time, i]))

```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `test_ddl_parallel`

```
        try:
            self.logger.info("test_ddl_parallel start")
            for i in range(len(threads)):
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `test_dll_parallel`

```
class TestDDLParallel:
    def test_dll_parallel(self, get_infinity_connection_pool):
        self.logger = logging.getLogger("run_parallel_test")
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `thread_id`

```

    def random_exec(self, connection_pool: ConnectionPool, end_time, thread_id):
        infinity_obj = connection_pool.get_conn()
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `threading`

```
import random
from threading import Thread
from infinity.common import ConflictType
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `threads`

```
        connection_pool = get_infinity_connection_pool
        threads = []
        end_time = time.time() + kRunningTime
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `time`

```
import logging
import time

```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `try`

```

        try:
            self.logger.info("test_ddl_parallel start")
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `type`

```
table_names = ["vec1", "vec2", "vec3", "fulltext1", "fulltext2", "fulltext3"]
vec_columns = [{"c1": {"type": "vector,1024,float"}, "c2": {"type": "vec...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)


## U

### `untitled_index_name`

```
            try:
                index_on = "untitled_index_name"
                table_obj = db_obj.get_table(table_name)
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)


## V

### `varchar`

```
               {"c1": {"type": "vector,512,float"}, "c2": {"type": "vector,1024,int"}, "c3": {"type": "float"}}]
fulltext_columns = [{"doctitle": {"ty...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `vec`

```
db_names = ["dll_parallel_a", "dll_parallel_b", "dll_parallel_c", "dll_parallel_d", "dll_parallel_e"]
table_names = ["vec1", "vec2", "vec3", "fulltext...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `vec1`

```
db_names = ["dll_parallel_a", "dll_parallel_b", "dll_parallel_c", "dll_parallel_d", "dll_parallel_e"]
table_names = ["vec1", "vec2", "vec3", "fulltext...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `vec2`

```
db_names = ["dll_parallel_a", "dll_parallel_b", "dll_parallel_c", "dll_parallel_d", "dll_parallel_e"]
table_names = ["vec1", "vec2", "vec3", "fulltext...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `vec3`

```
db_names = ["dll_parallel_a", "dll_parallel_b", "dll_parallel_c", "dll_parallel_d", "dll_parallel_e"]
table_names = ["vec1", "vec2", "vec3", "fulltext...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `vec_columns`

```
table_names = ["vec1", "vec2", "vec3", "fulltext1", "fulltext2", "fulltext3"]
vec_columns = [{"c1": {"type": "vector,1024,float"}, "c2": {"type": "vec...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `vec_indexes_on`

```
                    {"doctitle": {"type": "varchar"}, "docdate": {"type": "varchar"}, "body": {"type": "int"}}]
vec_indexes_on = ["c1", "c2"]
fulltext...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `vector`

```
table_names = ["vec1", "vec2", "vec3", "fulltext1", "fulltext2", "fulltext3"]
vec_columns = [{"c1": {"type": "vector,1024,float"}, "c2": {"type": "vec...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `vector_index_option`

```
vector_index_type = [index.IndexType.IVF, index.IndexType.Hnsw]
vector_index_option = [[index.InitParameter("centroids_count", "128"), index.InitParam...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)

### `vector_index_type`

```
fulltext_indexes_on = ["doctitle", "docdate"]
vector_index_type = [index.IndexType.IVF, index.IndexType.Hnsw]
vector_index_option = [[index.InitParame...
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)


## W

### `while`

```
        infinity_obj = connection_pool.get_conn()
        while time.time() < end_time:
            rand_v = random.randint(0, 99)
```

[↑ Back to docs](test_ddl_parallel_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
