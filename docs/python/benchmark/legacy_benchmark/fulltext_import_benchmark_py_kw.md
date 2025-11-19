# Keywords Index: fulltext_import_benchmark.py

**Source:** `python/benchmark/legacy_benchmark/fulltext_import_benchmark.py`
**Total Keywords:** 99

---


## A

### `ArgumentParser`

```
    print(f"Current Path: {current_path}")
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `add_argument`

```
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
        "-d",
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `and`

```
        insert_num_this_round = 0
        while insert_num_this_round < 500 and insert_num_this_round + inserted_records_num < len(data):
            ...
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `append`

```
            del data_line["metadata"]
            data.append(data_line)
    print("import data complete")
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `argparse`

```
import argparse
import os
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `assert`

```
    res = table_obj.create_index("text_index", index.IndexInfo("text", index.IndexType.FullText))
    assert res.error_code == ErrorCode.OK
    insert...
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)


## B

### `Benchmark`

```
    print(f"Current Path: {current_path}")
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `been`

```
        table_obj.insert(value)
        print(f"insert {inserted_records_num} has been blocked {time.time() - begin_time} s")
    print(inserted_recor...
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `begin_time`

```
        inserted_records_num += insert_num_this_round
        begin_time = time.time()
        table_obj.insert(value)
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `benchmark`

```
def insert_data(db_obj, data):
    db_obj.drop_table("insert_benchmark")
    table_obj = db_obj.create_table("insert_benchmark",
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `blocked`

```
        table_obj.insert(value)
        print(f"insert {inserted_records_num} has been blocked {time.time() - begin_time} s")
    print(inserted_recor...
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)


## C

### `ConflictType`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType

```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `Current`

```
    parent_path = os.path.dirname(parent_path)
    print(f"Current Path: {current_path}")
    parser = argparse.ArgumentParser(description="Benchmark ...
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `common`

```
from infinity import index
from infinity.common import LOCAL_HOST
from infinity.errors import ErrorCode
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `complete`

```
            data.append(data_line)
    print("import data complete")
    return data[:10000]
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `connect`

```

    infinity_obj = infinity.connect(LOCAL_HOST)
    assert infinity_obj
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `corpus`

```
        type=str,
        default='corpus.jsonl',
        dest="data_set",
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `cost`

```
    # import_file(db_obj, data_dir)
    # print("import time cost: %.2f " % (time.time() - start_time))
    start_time = time.time()
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `create_index`

```
                                     "text": {"type": "varchar"}}, ConflictType.Error)
    res = table_obj.create_index("text_index", index.IndexInfo(...
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `create_table`

```
    db_obj.drop_table("insert_benchmark")
    table_obj = db_obj.create_table("insert_benchmark",
                                    {"id": {"type": ...
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `current_path`

```
if __name__ == '__main__':
    current_path = os.getcwd()
    parent_path = os.path.dirname(current_path)
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)


## D

### `Data`

```
    data_dir = parent_path + "/test/data/benchmark/" + parser.parse_args().data_set
    print(f"Data Dir: {data_dir}")

```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `Dir`

```
    data_dir = parent_path + "/test/data/benchmark/" + parser.parse_args().data_set
    print(f"Data Dir: {data_dir}")

```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `data`

```

def import_data(path):
    if not os.path.exists(path):
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `data_dir`

```
    )
    data_dir = parent_path + "/test/data/benchmark/" + parser.parse_args().data_set
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `data_line`

```
        for line in f:
            data_line = json.loads(line)
            del data_line["metadata"]
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `data_set`

```
        default='corpus.jsonl',
        dest="data_set",
    )
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `db_obj`

```

def insert_data(db_obj, data):
    db_obj.drop_table("insert_benchmark")
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `def`

```

def import_data(path):
    if not os.path.exists(path):
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `default`

```
        type=str,
        default='corpus.jsonl',
        dest="data_set",
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `default_db`

```
    assert infinity_obj
    db_obj = infinity_obj.get_database("default_db")
    assert db_obj
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `del`

```
            data_line = json.loads(line)
            del data_line["metadata"]
            data.append(data_line)
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `description`

```
    print(f"Current Path: {current_path}")
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `dest`

```
        default='corpus.jsonl',
        dest="data_set",
    )
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `dirname`

```
    current_path = os.getcwd()
    parent_path = os.path.dirname(current_path)
    parent_path = os.path.dirname(parent_path)
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `drop_table`

```
def insert_data(db_obj, data):
    db_obj.drop_table("insert_benchmark")
    table_obj = db_obj.create_table("insert_benchmark",
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)


## E

### `Error`

```
from infinity.common import LOCAL_HOST
from infinity.errors import ErrorCode
from infinity.common import ConflictType
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `ErrorCode`

```
from infinity.common import LOCAL_HOST
from infinity.errors import ErrorCode
from infinity.common import ConflictType
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `Exception`

```
    if not os.path.exists(path):
        raise Exception("Invalid data set")
    data = []
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `encoding`

```
    data = []
    with open(path, 'r', encoding="utf-8") as f:
        for line in f:
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `error_code`

```
    res = table_obj.create_index("text_index", index.IndexInfo("text", index.IndexType.FullText))
    assert res.error_code == ErrorCode.OK
    insert...
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `errors`

```
from infinity.common import LOCAL_HOST
from infinity.errors import ErrorCode
from infinity.common import ConflictType
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `exists`

```
def import_data(path):
    if not os.path.exists(path):
        raise Exception("Invalid data set")
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)


## F

### `FullText`

```
                                     "text": {"type": "varchar"}}, ConflictType.Error)
    res = table_obj.create_index("text_index", index.IndexInfo(...
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `file_type`

```
    assert res.error_code == ErrorCode.OK
    table_obj.import_data(path, {'file_type': 'jsonl'})

```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `for`

```
    with open(path, 'r', encoding="utf-8") as f:
        for line in f:
            data_line = json.loads(line)
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `from`

```
import infinity
from infinity import index
from infinity.common import LOCAL_HOST
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)


## G

### `get_database`

```
    assert infinity_obj
    db_obj = infinity_obj.get_database("default_db")
    assert db_obj
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `getcwd`

```
if __name__ == '__main__':
    current_path = os.getcwd()
    parent_path = os.path.dirname(current_path)
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)


## H

### `has`

```
        table_obj.insert(value)
        print(f"insert {inserted_records_num} has been blocked {time.time() - begin_time} s")
    print(inserted_recor...
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)


## I

### `IndexInfo`

```
                                     "text": {"type": "varchar"}}, ConflictType.Error)
    res = table_obj.create_index("text_index", index.IndexInfo(...
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `IndexType`

```
                                     "text": {"type": "varchar"}}, ConflictType.Error)
    res = table_obj.create_index("text_index", index.IndexInfo(...
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `Infinity`

```
    print(f"Current Path: {current_path}")
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `Invalid`

```
    if not os.path.exists(path):
        raise Exception("Invalid data set")
    data = []
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `import`

```
import argparse
import os
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `import_data`

```

def import_data(path):
    if not os.path.exists(path):
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `import_file`

```

def import_file(db_obj, path):
    db_obj.drop_table("import_file_benchmark")
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `import_file_benchmark`

```
def import_file(db_obj, path):
    db_obj.drop_table("import_file_benchmark")
    table_obj = db_obj.create_table("import_file_benchmark",
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `index`

```
import infinity
from infinity import index
from infinity.common import LOCAL_HOST
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `infinity`

```

import infinity
from infinity import index
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `infinity_obj`

```

    infinity_obj = infinity.connect(LOCAL_HOST)
    assert infinity_obj
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `insert`

```

def insert_data(db_obj, data):
    db_obj.drop_table("insert_benchmark")
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `insert_benchmark`

```
def insert_data(db_obj, data):
    db_obj.drop_table("insert_benchmark")
    table_obj = db_obj.create_table("insert_benchmark",
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `insert_data`

```

def insert_data(db_obj, data):
    db_obj.drop_table("insert_benchmark")
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `insert_num_this_round`

```
        value = []
        insert_num_this_round = 0
        while insert_num_this_round < 500 and insert_num_this_round + inserted_records_num < len(...
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `inserted_records_num`

```
    assert res.error_code == ErrorCode.OK
    inserted_records_num = 0
    while inserted_records_num < len(data):
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)


## J

### `json`

```
import time
import json

```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `jsonl`

```
    assert res.error_code == ErrorCode.OK
    table_obj.import_data(path, {'file_type': 'jsonl'})

```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)


## L

### `LOCAL_HOST`

```
from infinity import index
from infinity.common import LOCAL_HOST
from infinity.errors import ErrorCode
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `len`

```
    inserted_records_num = 0
    while inserted_records_num < len(data):
        value = []
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `line`

```
    with open(path, 'r', encoding="utf-8") as f:
        for line in f:
            data_line = json.loads(line)
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `loads`

```
        for line in f:
            data_line = json.loads(line)
            del data_line["metadata"]
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)


## M

### `metadata`

```
            data_line = json.loads(line)
            del data_line["metadata"]
            data.append(data_line)
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)


## N

### `not`

```
def import_data(path):
    if not os.path.exists(path):
        raise Exception("Invalid data set")
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)


## O

### `open`

```
    data = []
    with open(path, 'r', encoding="utf-8") as f:
        for line in f:
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)


## P

### `Path`

```
    parent_path = os.path.dirname(parent_path)
    print(f"Current Path: {current_path}")
    parser = argparse.ArgumentParser(description="Benchmark ...
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `parent_path`

```
    current_path = os.getcwd()
    parent_path = os.path.dirname(current_path)
    parent_path = os.path.dirname(parent_path)
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `parse_args`

```
    )
    data_dir = parent_path + "/test/data/benchmark/" + parser.parse_args().data_set
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `parser`

```
    print(f"Current Path: {current_path}")
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument(
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `path`

```

def import_data(path):
    if not os.path.exists(path):
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `print`

```
            data.append(data_line)
    print("import data complete")
    return data[:10000]
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)


## R

### `raise`

```
    if not os.path.exists(path):
        raise Exception("Invalid data set")
    data = []
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `res`

```
                                     "text": {"type": "varchar"}}, ConflictType.Error)
    res = table_obj.create_index("text_index", index.IndexInfo(...
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `return`

```
    print("import data complete")
    return data[:10000]

```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)


## S

### `set`

```
    if not os.path.exists(path):
        raise Exception("Invalid data set")
    data = []
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `start_time`

```

    start_time = time.time()
    # import_file(db_obj, data_dir)
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `str`

```
        "--data",
        type=str,
        default='corpus.jsonl',
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)


## T

### `table_obj`

```
    db_obj.drop_table("insert_benchmark")
    table_obj = db_obj.create_table("insert_benchmark",
                                    {"id": {"type": ...
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `test`

```
    )
    data_dir = parent_path + "/test/data/benchmark/" + parser.parse_args().data_set
    print(f"Data Dir: {data_dir}")
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `text`

```
                                    {"id": {"type": "varchar"}, "title": {"type": "varchar"},
                                     "text": {"type": "v...
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `text_index`

```
                                     "text": {"type": "varchar"}}, ConflictType.Error)
    res = table_obj.create_index("text_index", index.IndexInfo(...
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `time`

```
import os
import time
import json
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `title`

```
    table_obj = db_obj.create_table("insert_benchmark",
                                    {"id": {"type": "varchar"}, "title": {"type": "varchar"},
...
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `type`

```
    table_obj = db_obj.create_table("insert_benchmark",
                                    {"id": {"type": "varchar"}, "title": {"type": "varchar"},
...
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)


## U

### `utf`

```
    data = []
    with open(path, 'r', encoding="utf-8") as f:
        for line in f:
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)


## V

### `value`

```
    while inserted_records_num < len(data):
        value = []
        insert_num_this_round = 0
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `varchar`

```
    table_obj = db_obj.create_table("insert_benchmark",
                                    {"id": {"type": "varchar"}, "title": {"type": "varchar"},
...
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)


## W

### `while`

```
    inserted_records_num = 0
    while inserted_records_num < len(data):
        value = []
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)

### `with`

```
    data = []
    with open(path, 'r', encoding="utf-8") as f:
        for line in f:
```

[↑ Back to docs](fulltext_import_benchmark_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
