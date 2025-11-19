# Keywords Index: test_index_parallel.py

**Source:** `python/parallel_test/test_index_parallel.py`
**Total Keywords:** 170

---


## A

### `append`

```
                    for i in range(len(data["doctitle"])):
                        value.append({"doctitle": data["doctitle"][i],
                    ...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `args`

```
        for i in range(kInsertThreadNum):
            threads.append(Thread(target=write_worker, args=[
                connection_pool, data, file_pa...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `assert`

```
            "test_fulltext_index_parallel", ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK
        table_obj = db_obj.create_table...
```

[↑ Back to docs](test_index_parallel_py_docs.md)


## B

### `begin`

```
                if operation == 1:
                    print(f"thread {thread_id}: begin import")
                    table_obj.import_data(file_path,...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `body`

```
                        value.append({"doctitle": data["doctitle"][i],
                                      "docdate": data["docdate"][i], "body": da...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `body_index`

```
        table_obj.import_data(file_path, {"delimiter": "\t"})
        res = table_obj.create_index("body_index",
                                     ...
```

[↑ Back to docs](test_index_parallel_py_docs.md)


## C

### `ConflictType`

```
import pytest
from infinity.common import ConflictType
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `ConnectionPool`

```
from infinity.common import ConflictType
from infinity.connection_pool import ConnectionPool
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `category_vector`

```
            "color_vector": {"type": "vector,4,float"},
            "category_vector": {"type": "vector,4,float"},
            "tag_vector": {"type": ...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `check`

```
                        "body^5", "harmful chemical", 3).to_pl()
                    # print(f"thread {thread_id}: check result:\n{res}")
            ...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `chemical`

```
                res, extra_result = table_obj.output(["doctitle", "docdate", "_row_id", "_score"]).match_text(
                    "body^5", "harmful ...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `class`

```

class TestIndexParallel(TestSdk):

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `color_vector`

```
            "gender_vector": {"type": "vector,4,float"},
            "color_vector": {"type": "vector,4,float"},
            "category_vector": {"type...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `column_name`

```
        # prepare data for insert
        column_names = ["doctitle", "docdate", "body"]
        file_path = os.getcwd() + TEST_DATA_DIR + file_format...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `column_names`

```
        # prepare data for insert
        column_names = ["doctitle", "docdate", "body"]
        file_path = os.getcwd() + TEST_DATA_DIR + file_format...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `common`

```
import pytest
from infinity.common import ConflictType
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `complete`

```
                    table_obj.insert(value)
                    print(f"thread {thread_id}: insert complete")
                if operation == 1:
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `connection_pool`

```
from infinity.common import ConflictType
from infinity.connection_pool import ConnectionPool
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `create`

```

        # create index
        connection_pool = get_infinity_connection_pool
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `create_index`

```
        table_obj.import_data(file_path, {"delimiter": "\t"})
        res = table_obj.create_index("body_index",
                                     ...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `create_table`

```
        assert res.error_code == ErrorCode.OK
        table_obj = db_obj.create_table("test_fulltext_index_parallel", {
            "doctitle": {"type...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `create_table_worker`

```

        def create_table_worker(connection_pool: ConnectionPool, table_name_prefix, end_time, thread_id):
            infinity_obj = connection_pool....
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `created`

```
                if res.error_code == ErrorCode.OK:
                    # print(f"thread {thread_id}: index {index_name} created")
                    ...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `csv`

```

    @pytest.mark.parametrize("file_format", ["csv"])
    def test_fulltext_index_rw_parallel(self, get_infinity_connection_pool, file_format):
```

[↑ Back to docs](test_index_parallel_py_docs.md)


## D

### `data`

```

TEST_DATA_DIR = "/test/data/"
kInsertThreadNum = 4
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `db_obj`

```
            infinity_obj = connection_pool.get_conn()
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.get_...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `def`

```
    @pytest.mark.parametrize("file_format", ["csv"])
    def test_fulltext_index_rw_parallel(self, get_infinity_connection_pool, file_format):

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `default_db`

```
            infinity_obj = connection_pool.get_conn()
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.get_...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `delete`

```
                if res.error_code == ErrorCode.OK:
                    # print(f"thread {thread_id}: index {index_name} deleted")
                    ...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `delete_index`

```
                else:
                    # print(f"thread {thread_id}: delete_index {index_name} failed: {res.error_msg}")
                    self.l...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `deleted`

```
                if res.error_code == ErrorCode.OK:
                    # print(f"thread {thread_id}: index {index_name} deleted")
                    ...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `delimiter`

```
                    print(f"thread {thread_id}: begin import")
                    table_obj.import_data(file_path, {"delimiter": "\t"})
             ...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `docdate`

```
                        value.append({"doctitle": data["doctitle"][i],
                                      "docdate": data["docdate"][i], "body": da...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `doctitle`

```
                    value = []
                    for i in range(len(data["doctitle"])):
                        value.append({"doctitle": data["doct...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `drop_index`

```
                time.sleep(0.5)
                res = table_obj.drop_index(index_name, ConflictType.Ignore)
                if res.error_code == Error...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `drop_table`

```
        db_obj = infinity_obj.get_database("default_db")
        res = db_obj.drop_table(
            "test_fulltext_index_parallel", ConflictType.Ign...
```

[↑ Back to docs](test_index_parallel_py_docs.md)


## E

### `Error`

```
from infinity.connection_pool import ConnectionPool
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `ErrorCode`

```
from infinity.connection_pool import ConnectionPool
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `Exception`

```
                    self.logger.info(f"thread {thread_id}: check result:\n{res}")
                except Exception as e:
                    # print(f...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `ef_construction`

```
                                                         "M": "16",
                                                         "ef_construction": "50",
...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `else`

```
                    self.logger.info(f"thread {thread_id}: index {index_name} created")
                else:
                    # print(f"thread {th...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `end`

```

        def write_worker(connection_pool: ConnectionPool, data, file_path, end_time, thread_id):
            infinity_obj = connection_pool.get_conn(...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `end_time`

```

        def write_worker(connection_pool: ConnectionPool, data, file_path, end_time, thread_id):
            infinity_obj = connection_pool.get_conn(...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `enwiki_99`

```
        file_path = os.getcwd() + TEST_DATA_DIR + file_format + \
                    "/enwiki_99." + file_format
        df = pandas.read_csv(file_pa...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `error`

```
from infinity.connection_pool import ConnectionPool
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `error_code`

```
            "test_fulltext_index_parallel", ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK
        table_obj = db_obj.create_table...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `error_msg`

```
                else:
                    # print(f"thread {thread_id}: create_index {index_name} failed: {res.error_msg}")
                    self.l...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `errors`

```
from infinity.connection_pool import ConnectionPool
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `except`

```
                    self.logger.info(f"thread {thread_id}: check result:\n{res}")
                except Exception as e:
                    # print(f...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `extra_result`

```
            while time.time() < end_time:
                res, extra_result = table_obj.output(["doctitle", "docdate", "_row_id", "_score"]).match_tex...
```

[↑ Back to docs](test_index_parallel_py_docs.md)


## F

### `FullText`

```
                                     index.IndexInfo("body",
                                                     index.IndexType.FullText))
        a...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `failed`

```
                else:
                    # print(f"thread {thread_id}: create_index {index_name} failed: {res.error_msg}")
                    self.l...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `file_format`

```

    @pytest.mark.parametrize("file_format", ["csv"])
    def test_fulltext_index_rw_parallel(self, get_infinity_connection_pool, file_format):
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `file_path`

```

        def write_worker(connection_pool: ConnectionPool, data, file_path, end_time, thread_id):
            infinity_obj = connection_pool.get_conn(...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `float`

```
            "variant_id": {"type": "varchar"},
            "gender_vector": {"type": "vector,4,float"},
            "color_vector": {"type": "vector,4...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `for`

```

    @pytest.mark.parametrize("file_format", ["csv"])
    def test_fulltext_index_rw_parallel(self, get_infinity_connection_pool, file_format):
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `from`

```
import time
from threading import Thread

```

[↑ Back to docs](test_index_parallel_py_docs.md)


## G

### `gender_vector`

```
    @pytest.mark.parametrize("index_type", [index.IndexType.Hnsw])
    @pytest.mark.parametrize("index_column_name", ["gender_vector"])
    @pytest.ma...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `get_conn`

```
        def write_worker(connection_pool: ConnectionPool, data, file_path, end_time, thread_id):
            infinity_obj = connection_pool.get_conn()...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `get_database`

```
            infinity_obj = connection_pool.get_conn()
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.get_...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `get_infinity_connection_pool`

```
    @pytest.mark.parametrize("file_format", ["csv"])
    def test_fulltext_index_rw_parallel(self, get_infinity_connection_pool, file_format):

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `get_table`

```
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.get_table("test_fulltext_index_parallel")

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `getcwd`

```
        column_names = ["doctitle", "docdate", "body"]
        file_path = os.getcwd() + TEST_DATA_DIR + file_format + \
                    "/enwiki_...
```

[↑ Back to docs](test_index_parallel_py_docs.md)


## H

### `Hnsw`

```

    @pytest.mark.parametrize("index_type", [index.IndexType.Hnsw])
    @pytest.mark.parametrize("index_column_name", ["gender_vector"])
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `harmful`

```
                res, extra_result = table_obj.output(["doctitle", "docdate", "_row_id", "_score"]).match_text(
                    "body^5", "harmful ...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `header`

```
                             delimiter="\t",
                             header=None,
                             names=column_names)
```

[↑ Back to docs](test_index_parallel_py_docs.md)


## I

### `Ignore`

```
        res = db_obj.drop_table(
            "test_fulltext_index_parallel", ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `IndexInfo`

```
        res = table_obj.create_index("body_index",
                                     index.IndexInfo("body",
                                      ...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `IndexType`

```
                                     index.IndexInfo("body",
                                                     index.IndexType.FullText))
        a...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `import`

```
import logging
import os
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `import_data`

```
                    print(f"thread {thread_id}: begin import")
                    table_obj.import_data(file_path, {"delimiter": "\t"})
             ...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `index`

```

import infinity.index as index
import pandas
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `index_column_name`

```
    @pytest.mark.parametrize("index_type", [index.IndexType.Hnsw])
    @pytest.mark.parametrize("index_column_name", ["gender_vector"])
    @pytest.ma...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `index_distance_type`

```
    @pytest.mark.parametrize("knn_column_name", ["gender_vector"])
    @pytest.mark.parametrize("index_distance_type", ["l2"])
    @pytest.mark.parame...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `index_name`

```

        def index_worker(connection_pool: ConnectionPool, table_name, column_name, index_name, end_time, thread_id):
            infinity_obj = conne...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `index_type`

```

    @pytest.mark.parametrize("index_type", [index.IndexType.Hnsw])
    @pytest.mark.parametrize("index_column_name", ["gender_vector"])
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `index_worker`

```

        def index_worker(connection_pool: ConnectionPool, table_name, column_name, index_name, end_time, thread_id):
            infinity_obj = conne...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `infinity`

```

import infinity.index as index
import pandas
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `infinity_obj`

```
        def write_worker(connection_pool: ConnectionPool, data, file_path, end_time, thread_id):
            infinity_obj = connection_pool.get_conn()...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `info`

```
                    # print(f"thread {thread_id}: index {index_name} created")
                    self.logger.info(f"thread {thread_id}: index {index...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `insert`

```
                                      "docdate": data["docdate"][i], "body": data["body"][i]})
                    table_obj.insert(value)
           ...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `insert_worker`

```

        def insert_worker(connection_pool: ConnectionPool, table_name, data, end_time, thread_id):
            infinity_obj = connection_pool.get_con...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `int`

```
            while time.time() < end_time:
                operation = random.randint(0, 1)
                if operation == 0:
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `items`

```
        data = {key: list(value.values())
                for key, value in df.to_dict().items()}

```

[↑ Back to docs](test_index_parallel_py_docs.md)


## J

### `join`

```
        for i in range(len(threads)):
            threads[i].join()

```

[↑ Back to docs](test_index_parallel_py_docs.md)


## K

### `key`

```
                             names=column_names)
        data = {key: list(value.values())
                for key, value in df.to_dict().items()}
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `knn_column_name`

```
    @pytest.mark.parametrize("index_column_name", ["gender_vector"])
    @pytest.mark.parametrize("knn_column_name", ["gender_vector"])
    @pytest.ma...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `knn_distance_type`

```
    @pytest.mark.parametrize("index_distance_type", ["l2"])
    @pytest.mark.parametrize("knn_distance_type", ["l2"])
    @pytest.mark.parametrize("fi...
```

[↑ Back to docs](test_index_parallel_py_docs.md)


## L

### `len`

```
                    value = []
                    for i in range(len(data["doctitle"])):
                        value.append({"doctitle": data["doct...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `list`

```
                             names=column_names)
        data = {key: list(value.values())
                for key, value in df.to_dict().items()}
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `logger`

```
    def test_index_creation_deletion_parallel(self, get_infinity_connection_pool):
        self.logger = logging.getLogger("run_parallel_test")

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `logging`

```
import logging
import os
```

[↑ Back to docs](test_index_parallel_py_docs.md)


## M

### `mark`

```

    @pytest.mark.parametrize("file_format", ["csv"])
    def test_fulltext_index_rw_parallel(self, get_infinity_connection_pool, file_format):
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `match_dense`

```
            print("import complete")
        res, extra_result = table_obj.output(["variant_id"]).match_dense(
            knn_column_name, [1] * 4, "...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `match_text`

```
            while time.time() < end_time:
                res, extra_result = table_obj.output(["doctitle", "docdate", "_row_id", "_score"]).match_tex...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `metric`

```
                                                         "ef_construction": "50",
                                                         "metric": i...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `my_index`

```
        }, ConflictType.Error)
        res = table_obj.create_index("my_index",
                                     index.IndexInfo(index_column_name...
```

[↑ Back to docs](test_index_parallel_py_docs.md)


## N

### `None`

```
                             delimiter="\t",
                             header=None,
                             names=column_names)
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `names`

```
        # prepare data for insert
        column_names = ["doctitle", "docdate", "body"]
        file_path = os.getcwd() + TEST_DATA_DIR + file_format...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `not`

```
            "body": {"type": "varchar"}}, ConflictType.Error)
        assert table_obj is not None

```

[↑ Back to docs](test_index_parallel_py_docs.md)


## O

### `operation`

```
            while time.time() < end_time:
                operation = random.randint(0, 1)
                if operation == 0:
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `other_vector`

```
            "tag_vector": {"type": "vector,4,float"},
            "other_vector": {"type": "vector,4,float"},
            "query_is_recommend": {"type...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `output`

```
            while time.time() < end_time:
                res, extra_result = table_obj.output(["doctitle", "docdate", "_row_id", "_score"]).match_tex...
```

[↑ Back to docs](test_index_parallel_py_docs.md)


## P

### `pandas`

```
import infinity.index as index
import pandas
import pytest
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `parametrize`

```

    @pytest.mark.parametrize("file_format", ["csv"])
    def test_fulltext_index_rw_parallel(self, get_infinity_connection_pool, file_format):
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `prepare`

```

        # prepare data for insert
        column_names = ["doctitle", "docdate", "body"]
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `print`

```
                    table_obj.insert(value)
                    print(f"thread {thread_id}: insert complete")
                if operation == 1:
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `put`

```
            while time.time() < end_time:
                res, extra_result = table_obj.output(["doctitle", "docdate", "_row_id", "_score"]).match_tex...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `pysdk_test_knn`

```
        file_path = os.getcwd() + TEST_DATA_DIR + file_format + \
                    "/pysdk_test_knn." + file_format

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `pytest`

```
import pandas
import pytest
from infinity.common import ConflictType
```

[↑ Back to docs](test_index_parallel_py_docs.md)


## Q

### `query_color`

```
            "query_gender": {"type": "varchar"},
            "query_color": {"type": "varchar"},
            "query_price": {"type": "float"}
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `query_gender`

```
            "query_is_recommend": {"type": "varchar"},
            "query_gender": {"type": "varchar"},
            "query_color": {"type": "varchar"}...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `query_is_recommend`

```
            "other_vector": {"type": "vector,4,float"},
            "query_is_recommend": {"type": "varchar"},
            "query_gender": {"type": "v...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `query_price`

```
            "query_color": {"type": "varchar"},
            "query_price": {"type": "float"}
        }, ConflictType.Error)
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `query_worker`

```

        def query_worker(connection_pool: ConnectionPool, table_name, end_time, thread_id):
            infinity_obj = connection_pool.get_conn()
```

[↑ Back to docs](test_index_parallel_py_docs.md)


## R

### `RtnThread`

```
from test_sdkbase import TestSdk
from util import RtnThread

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `raise`

```
            self.logger.error(f"test_index_creation_deletion_parallel failed: {e}")
            raise e
        else:
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `randint`

```
            while time.time() < end_time:
                operation = random.randint(0, 1)
                if operation == 0:
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `random`

```
import os
import random
import time
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `range`

```
                    value = []
                    for i in range(len(data["doctitle"])):
                        value.append({"doctitle": data["doct...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `read_csv`

```
                    "/enwiki_99." + file_format
        df = pandas.read_csv(file_path,
                             delimiter="\t",
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `read_worker`

```

        def read_worker(connection_pool: ConnectionPool, end_time):
            infinity_obj = connection_pool.get_conn()
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `release_conn`

```

            connection_pool.release_conn(infinity_obj)

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `res`

```
            while time.time() < end_time:
                res, extra_result = table_obj.output(["doctitle", "docdate", "_row_id", "_score"]).match_tex...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `result`

```
            while time.time() < end_time:
                res, extra_result = table_obj.output(["doctitle", "docdate", "_row_id", "_score"]).match_tex...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `run_parallel_test`

```
    def test_index_creation_deletion_parallel(self, get_infinity_connection_pool):
        self.logger = logging.getLogger("run_parallel_test")

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `running_time`

```
    @pytest.mark.parametrize("file_format", ["csv"])
    @pytest.mark.parametrize("running_time", [30])
    def test_vector_index_single_thread(self, ...
```

[↑ Back to docs](test_index_parallel_py_docs.md)


## S

### `self`

```
    @pytest.mark.parametrize("file_format", ["csv"])
    def test_fulltext_index_rw_parallel(self, get_infinity_connection_pool, file_format):

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `sleep`

```
                print(res)
                time.sleep(0.1)

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `start`

```
        for i in range(len(threads)):
            threads[i].start()
        for i in range(len(threads)):
```

[↑ Back to docs](test_index_parallel_py_docs.md)


## T

### `TEST_DATA_DIR`

```

TEST_DATA_DIR = "/test/data/"
kInsertThreadNum = 4
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `TestIndexParallel`

```

class TestIndexParallel(TestSdk):

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `TestSdk`

```

from test_sdkbase import TestSdk
from util import RtnThread
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `Thread`

```
import time
from threading import Thread

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `table`

```
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.get_table("test_fulltext_index_parallel")

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `table_counter`

```
            db_obj = infinity_obj.get_database("default_db")
            table_counter = 0
            while time.time() < end_time:
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `table_name`

```

        def index_worker(connection_pool: ConnectionPool, table_name, column_name, index_name, end_time, thread_id):
            infinity_obj = conne...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `table_name_prefix`

```

        def create_table_worker(connection_pool: ConnectionPool, table_name_prefix, end_time, thread_id):
            infinity_obj = connection_pool....
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `table_obj`

```
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.get_table("test_fulltext_index_parallel")

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `tag_vector`

```
            "category_vector": {"type": "vector,4,float"},
            "tag_vector": {"type": "vector,4,float"},
            "other_vector": {"type": ...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `target`

```
        for i in range(kInsertThreadNum):
            threads.append(Thread(target=write_worker, args=[
                connection_pool, data, file_pa...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `test`

```
import pandas
import pytest
from infinity.common import ConflictType
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `test_fulltext_index_parallel`

```
            db_obj = infinity_obj.get_database("default_db")
            table_obj = db_obj.get_table("test_fulltext_index_parallel")

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `test_fulltext_index_rw_parallel`

```
    @pytest.mark.parametrize("file_format", ["csv"])
    def test_fulltext_index_rw_parallel(self, get_infinity_connection_pool, file_format):

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `test_index_creation_deletion_parallel`

```

    def test_index_creation_deletion_parallel(self, get_infinity_connection_pool):
        self.logger = logging.getLogger("run_parallel_test")
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `test_sdkbase`

```

from test_sdkbase import TestSdk
from util import RtnThread
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `test_table_creation_deletion`

```

    def test_table_creation_deletion_parallel(self, get_infinity_connection_pool):

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `test_table_creation_deletion_parallel`

```

    def test_table_creation_deletion_parallel(self, get_infinity_connection_pool):

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `test_vector_index_parallel`

```
        res = db_obj.drop_table(
            "test_vector_index_parallel", ConflictType.Ignore)
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `test_vector_index_rw_parallel`

```
    @pytest.mark.parametrize("file_format", ["csv"])
    def test_vector_index_rw_parallel(self, get_infinity_connection_pool, index_type, index_colum...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `test_vector_index_single_thread`

```
    @pytest.mark.parametrize("running_time", [30])
    def test_vector_index_single_thread(self, get_infinity_connection_pool, index_type, index_colum...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `thread`

```
import time
from threading import Thread

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `thread_id`

```

        def write_worker(connection_pool: ConnectionPool, data, file_path, end_time, thread_id):
            infinity_obj = connection_pool.get_conn(...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `threading`

```
import time
from threading import Thread

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `threads`

```

        threads = []
        end_time = time.time() + kRuningTime
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `time`

```
import random
import time
from threading import Thread
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `to_dict`

```
        data = {key: list(value.values())
                for key, value in df.to_dict().items()}

```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `to_pl`

```
                res, extra_result = table_obj.output(["doctitle", "docdate", "_row_id", "_score"]).match_text(
                    "body^5", "harmful ...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `try`

```
            while time.time() < end_time:
                try:
                    res, extra_result = table_obj.output(["doctitle", "docdate", "_row_...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `type`

```
        table_obj = db_obj.create_table("test_fulltext_index_parallel", {
            "doctitle": {"type": "varchar"},
            "docdate": {"type":...
```

[↑ Back to docs](test_index_parallel_py_docs.md)


## U

### `util`

```
from test_sdkbase import TestSdk
from util import RtnThread

```

[↑ Back to docs](test_index_parallel_py_docs.md)


## V

### `value`

```
                if operation == 0:
                    value = []
                    for i in range(len(data["doctitle"])):
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `values`

```
                             names=column_names)
        data = {key: list(value.values())
                for key, value in df.to_dict().items()}
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `varchar`

```
        table_obj = db_obj.create_table("test_fulltext_index_parallel", {
            "doctitle": {"type": "varchar"},
            "docdate": {"type":...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `variant_id`

```
        table_obj = db_obj.create_table("test_vector_index_parallel", {
            "variant_id": {"type": "varchar"},
            "gender_vector": {"...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `vector`

```
    @pytest.mark.parametrize("index_type", [index.IndexType.Hnsw])
    @pytest.mark.parametrize("index_column_name", ["gender_vector"])
    @pytest.ma...
```

[↑ Back to docs](test_index_parallel_py_docs.md)


## W

### `while`

```

            while time.time() < end_time:
                operation = random.randint(0, 1)
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `write_worker`

```

        def write_worker(connection_pool: ConnectionPool, data, file_path, end_time, thread_id):
            infinity_obj = connection_pool.get_conn(...
```

[↑ Back to docs](test_index_parallel_py_docs.md)


## _

### `_row_id`

```
            while time.time() < end_time:
                res, extra_result = table_obj.output(["doctitle", "docdate", "_row_id", "_score"]).match_tex...
```

[↑ Back to docs](test_index_parallel_py_docs.md)

### `_score`

```
            while time.time() < end_time:
                res, extra_result = table_obj.output(["doctitle", "docdate", "_row_id", "_score"]).match_tex...
```

[↑ Back to docs](test_index_parallel_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
