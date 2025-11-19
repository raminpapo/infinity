# Keywords Index: multivector_hnsw_index.py

**Source:** `example/multivector_hnsw_index.py`
**Total Keywords:** 230

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `All`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `ArgumentParser`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument('--crabitq', action='store_true', default=False)
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `about`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and s...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `action`

```
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument('--crabitq', action='store_true', default=False)
    ar...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `add_argument`

```
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument('--crabitq', action='store_true', default=False)
    ar...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `already`

```

    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `argparse`

```
import infinity
import argparse
import sys
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `args`

```
    parser.add_argument('--crabitq', action='store_true', default=False)
    args = parser.parse_args()

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `assert_frame_equal`

```
import polars as pl
from polars.testing import assert_frame_equal as pl_assert_frame_equal

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `astype`

```
    def generate_normalized_vectors(shape, dtype=np.float32):
        x = np.random.randn(*shape).astype(dtype)
        x /= np.linalg.norm(x, axis=1,...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `axis`

```
        x = np.random.randn(*shape).astype(dtype)
        x /= np.linalg.norm(x, axis=1, keepdims=True)  # L2 normalize
        return x
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `Benchmark`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument('--crabitq', action='store_true', default=False)
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `Brute`

```

    # Brute force search
    brute_force_res, extra_result = table_instance.output(["c1", "SIMILARITY()"]).match_dense(
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `between`

```

    # calculate maxsim between two multivectors
    def maxsim(query_multivec: np.ndarray, data_multivec: np.ndarray) -> float:
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `both`

```
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and searc...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `brute`

```
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and searc...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `brute_force_res`

```
    # Brute force search
    brute_force_res, extra_result = table_instance.output(["c1", "SIMILARITY()"]).match_dense(
        "c2", query_multivecto...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `CREATE`

```
    # Create a table named "my_table"
    # "CREATE TABLE my_table (c1 INT, c2 MULTIVECTOR(FLOAT, 4))"
    table_instance = db_instance.create_table("...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `Calculate`

```
    
    # Calculate maxsims and create expected result
    maxsims = [(i, maxsim(query_multivector, data_multivec[i])) for i in range(row_count)]
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `Cast`

```
    topK_res = pl.DataFrame({"c1": [item[0] for item in topK_maxsims], "SIMILARITY": [item[1] for item in topK_maxsims]})
    # Cast SIMILARITY column...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `Compare`

```
    
    # Compare brute force result with expected result
    pl_assert_frame_equal(brute_force_res, topK_res)
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `ConflictType`

```
    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `Convert`

```
    
    # Convert list of tuples to dictionary format for Polars DataFrame
    topK_res = pl.DataFrame({"c1": [item[0] for item in topK_maxsims], "SI...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `Copyright`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `Create`

```

    # Create a table named "my_table"
    # "CREATE TABLE my_table (c1 INT, c2 MULTIVECTOR(FLOAT, 4))"
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `calculate`

```

    # calculate maxsim between two multivectors
    def maxsim(query_multivec: np.ndarray, data_multivec: np.ndarray) -> float:
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `cast`

```
    # Cast SIMILARITY column to float32
    topK_res = topK_res.with_columns([pl.col("c1").cast(pl.Int32), pl.col("SIMILARITY").cast(pl.Float32)])

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `col`

```
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and searc...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `column`

```
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and searc...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `common`

```
    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `compress_to_rabitq`

```
    if args.crabitq:
        table_instance.optimize("index1", {"compress_to_rabitq": "true"})

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `connect`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and s...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `connecting`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and s...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `crabitq`

```
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument('--crabitq', action='store_true', default=False)
    ar...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `create`

```
    
    # Calculate maxsims and create expected result
    maxsims = [(i, maxsim(query_multivector, data_multivec[i])) for i in range(row_count)]
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `create_index`

```
    # "CREATE INDEX index1 ON my_table (c2) USING HNSW WITH (M = 16, ef_construction = 200, metric = ip)"
    table_instance.create_index("index1",
  ...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `create_table`

```
    # "CREATE TABLE my_table (c1 INT, c2 MULTIVECTOR(FLOAT, 4))"
    table_instance = db_instance.create_table("my_table", {
        "c1": {"type": "i...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `creating`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and s...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)


## D

### `DataFrame`

```
    
    # Convert list of tuples to dictionary format for Polars DataFrame
    topK_res = pl.DataFrame({"c1": [item[0] for item in topK_maxsims], "SI...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `Drop`

```

    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `data`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and s...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `data_multivec`

```
    # calculate maxsim between two multivectors
    def maxsim(query_multivec: np.ndarray, data_multivec: np.ndarray) -> float:
        maxsim_sum = 0...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `database`

```

    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `db_instance`

```
    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `def`

```
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument('--crabitq', action='store_true', default=False)
    ar...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `default`

```
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument('--crabitq', action='store_true', default=False)
    ar...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `default_db`

```

    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `description`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument('--crabitq', action='store_true', default=False)
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `dictionary`

```
    
    # Convert list of tuples to dictionary format for Polars DataFrame
    topK_res = pl.DataFrame({"c1": [item[0] for item in topK_maxsims], "SI...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `directory`

```

    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `disconnect`

```

    infinity_instance.disconnect()

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `done`

```

    print('test done')
    sys.exit(0)
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `dot`

```
            for j in range(data_multivec.shape[0]):
                sim = float(np.dot(query_multivec[i], data_multivec[j]))
                if sim > ...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `drop_table`

```
    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `dtype`

```
    # generate normalized vectors
    def generate_normalized_vectors(shape, dtype=np.float32):
        x = np.random.randn(*shape).astype(dtype)
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)


## E

### `Error`

```
                                                             "metric": "ip"
                                                         }), infinity.comm...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `Exception`

```
    sys.exit(0)
except Exception as e:
    print(str(e))
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `ef_construction`

```
    # Create a hnsw index on the table
    # "CREATE INDEX index1 ON my_table (c2) USING HNSW WITH (M = 16, ef_construction = 200, metric = ip)"
    t...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `embedding_dimension`

```
    row_count = 32
    embedding_dimension = 4
    topK = 3
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `example`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and s...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `exists`

```

    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `exit`

```
    print('test done')
    sys.exit(0)
except Exception as e:
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `expected`

```
    
    # Calculate maxsims and create expected result
    maxsims = [(i, maxsim(query_multivector, data_multivec[i])) for i in range(row_count)]
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `extra_result`

```
    # Brute force search
    brute_force_res, extra_result = table_instance.output(["c1", "SIMILARITY()"]).match_dense(
        "c2", query_multivecto...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)


## F

### `FLOAT`

```
    # Create a table named "my_table"
    # "CREATE TABLE my_table (c1 INT, c2 MULTIVECTOR(FLOAT, 4))"
    table_instance = db_instance.create_table("...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `False`

```
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument('--crabitq', action='store_true', default=False)
    ar...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `Float32`

```
    # Cast SIMILARITY column to float32
    topK_res = topK_res.with_columns([pl.col("c1").cast(pl.Int32), pl.col("SIMILARITY").cast(pl.Float32)])

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `flatten`

```
    brute_force_res, extra_result = table_instance.output(["c1", "SIMILARITY()"]).match_dense(
        "c2", query_multivector.flatten(), "float", "ip...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `float`

```
    # generate normalized vectors
    def generate_normalized_vectors(shape, dtype=np.float32):
        x = np.random.randn(*shape).astype(dtype)
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `float32`

```
    # generate normalized vectors
    def generate_normalized_vectors(shape, dtype=np.float32):
        x = np.random.randn(*shape).astype(dtype)
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `force`

```
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and searc...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `format`

```
    
    # Convert list of tuples to dictionary format for Polars DataFrame
    topK_res = pl.DataFrame({"c1": [item[0] for item in topK_maxsims], "SI...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `from`

```
import polars as pl
from polars.testing import assert_frame_equal as pl_assert_frame_equal

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)


## G

### `Generate`

```

    # Generate test data
    row_count = 32
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `generate`

```

    # generate normalized vectors
    def generate_normalized_vectors(shape, dtype=np.float32):
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `generate_normalized_vectors`

```
    # generate normalized vectors
    def generate_normalized_vectors(shape, dtype=np.float32):
        x = np.random.randn(*shape).astype(dtype)
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `get_database`

```
    # 'default_db' is the default database
    db_instance = infinity_instance.get_database("default_db")

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)


## H

### `HNSW`

```
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and searc...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `Hnsw`

```
                                infinity.index.IndexInfo("c2",
                                                         infinity.index.IndexType.Hnsw,...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `hnsw`

```
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and searc...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `hnsw_res`

```
    # Search with hnsw index
    hnsw_res, extra_result = table_instance.output(["c1", "SIMILARITY()"]).match_dense(
        "c2", query_multivector.f...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)


## I

### `INDEX`

```
    # Create a hnsw index on the table
    # "CREATE INDEX index1 ON my_table (c2) USING HNSW WITH (M = 16, ef_construction = 200, metric = ip)"
    t...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `INT`

```
    # Create a table named "my_table"
    # "CREATE TABLE my_table (c1 INT, c2 MULTIVECTOR(FLOAT, 4))"
    table_instance = db_instance.create_table("...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `Ignore`

```
    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `Inc`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `IndexInfo`

```
    table_instance.create_index("index1",
                                infinity.index.IndexInfo("c2",
                                             ...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `IndexType`

```
                                infinity.index.IndexInfo("c2",
                                                         infinity.index.IndexType.Hnsw,...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `Infinity`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument('--crabitq', action='store_true', default=False)
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `Insert`

```

    # Insert data
    for i in range(row_count):
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `Int32`

```
    # Cast SIMILARITY column to float32
    topK_res = topK_res.with_columns([pl.col("c1").cast(pl.Int32), pl.col("SIMILARITY").cast(pl.Float32)])

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `import`

```

import infinity
import argparse
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `index`

```
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and searc...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `index1`

```
    # Create a hnsw index on the table
    # "CREATE INDEX index1 ON my_table (c2) USING HNSW WITH (M = 16, ef_construction = 200, metric = ip)"
    t...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `inf`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and s...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `infinity`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and s...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `infinity_embedded`

```

    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `infinity_instance`

```
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `insert`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and s...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `inserting`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and s...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `instance`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and s...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `integer`

```
    table_instance = db_instance.create_table("my_table", {
        "c1": {"type": "integer"},
        "c2": {"type": "multivector,4,float"},
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `item`

```
    # Convert list of tuples to dictionary format for Polars DataFrame
    topK_res = pl.DataFrame({"c1": [item[0] for item in topK_maxsims], "SIMILAR...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `keepdims`

```
        x = np.random.randn(*shape).astype(dtype)
        x /= np.linalg.norm(x, axis=1, keepdims=True)  # L2 normalize
        return x
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `key`

```
    maxsims = [(i, maxsim(query_multivector, data_multivec[i])) for i in range(row_count)]
    maxsims.sort(key=lambda x: x[1], reverse=True)
    prin...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `lambda`

```
    maxsims = [(i, maxsim(query_multivector, data_multivec[i])) for i in range(row_count)]
    maxsims.sort(key=lambda x: x[1], reverse=True)
    prin...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `linalg`

```
        x = np.random.randn(*shape).astype(dtype)
        x /= np.linalg.norm(x, axis=1, keepdims=True)  # L2 normalize
        return x
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `list`

```
    
    # Convert list of tuples to dictionary format for Polars DataFrame
    topK_res = pl.DataFrame({"c1": [item[0] for item in topK_maxsims], "SI...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `local`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and s...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)


## M

### `MULTIVECTOR`

```
    # Create a table named "my_table"
    # "CREATE TABLE my_table (c1 INT, c2 MULTIVECTOR(FLOAT, 4))"
    table_instance = db_instance.create_table("...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `Max`

```
    maxsims.sort(key=lambda x: x[1], reverse=True)
    print("Max similarities:", maxsims)
    topK_maxsims = maxsims[:topK]
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `match_dense`

```
    # Brute force search
    brute_force_res, extra_result = table_instance.output(["c1", "SIMILARITY()"]).match_dense(
        "c2", query_multivecto...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `maxsim`

```

    # calculate maxsim between two multivectors
    def maxsim(query_multivec: np.ndarray, data_multivec: np.ndarray) -> float:
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `maxsim_sum`

```
    def maxsim(query_multivec: np.ndarray, data_multivec: np.ndarray) -> float:
        maxsim_sum = 0.0
        for i in range(query_multivec.shape[0...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `maxsims`

```
    
    # Calculate maxsims and create expected result
    maxsims = [(i, maxsim(query_multivector, data_multivec[i])) for i in range(row_count)]
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `methods`

```
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and searc...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `metric`

```
    # Create a hnsw index on the table
    # "CREATE INDEX index1 ON my_table (c2) USING HNSW WITH (M = 16, ef_construction = 200, metric = ip)"
    t...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `module`

```

    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `multivector`

```
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and searc...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `multivectors`

```

    # calculate maxsim between two multivectors
    def maxsim(query_multivec: np.ndarray, data_multivec: np.ndarray) -> float:
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `my_table`

```

    # Drop my_table if it already exists
    db_instance.drop_table("my_table", infinity.common.ConflictType.Ignore)
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)


## N

### `NetworkAddress`

```
    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `named`

```

    # Create a table named "my_table"
    # "CREATE TABLE my_table (c1 INT, c2 MULTIVECTOR(FLOAT, 4))"
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `ndarray`

```
    # calculate maxsim between two multivectors
    def maxsim(query_multivec: np.ndarray, data_multivec: np.ndarray) -> float:
        maxsim_sum = 0...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `norm`

```

    # generate normalized vectors
    def generate_normalized_vectors(shape, dtype=np.float32):
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `normalize`

```

    # generate normalized vectors
    def generate_normalized_vectors(shape, dtype=np.float32):
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `normalized`

```

    # generate normalized vectors
    def generate_normalized_vectors(shape, dtype=np.float32):
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `numpy`

```
import sys
import numpy as np
import polars as pl
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)


## O

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `open`

```

    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `optimize`

```
    if args.crabitq:
        table_instance.optimize("index1", {"compress_to_rabitq": "true"})

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `output`

```
    # Brute force search
    brute_force_res, extra_result = table_instance.output(["c1", "SIMILARITY()"]).match_dense(
        "c2", query_multivecto...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)


## P

### `Polars`

```
    
    # Convert list of tuples to dictionary format for Polars DataFrame
    topK_res = pl.DataFrame({"c1": [item[0] for item in topK_maxsims], "SI...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `parse_args`

```
    parser.add_argument('--crabitq', action='store_true', default=False)
    args = parser.parse_args()

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `parser`

```

    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument('--crabitq', action='store_true', default=False)
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `pl_assert_frame_equal`

```
import polars as pl
from polars.testing import assert_frame_equal as pl_assert_frame_equal

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `polars`

```
import numpy as np
import polars as pl
from polars.testing import assert_frame_equal as pl_assert_frame_equal
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `print`

```
    maxsims.sort(key=lambda x: x[1], reverse=True)
    print("Max similarities:", maxsims)
    topK_maxsims = maxsims[:topK]
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)


## Q

### `query`

```
    # calculate maxsim between two multivectors
    def maxsim(query_multivec: np.ndarray, data_multivec: np.ndarray) -> float:
        maxsim_sum = 0...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `query_multivec`

```
    # calculate maxsim between two multivectors
    def maxsim(query_multivec: np.ndarray, data_multivec: np.ndarray) -> float:
        maxsim_sum = 0...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `query_multivector`

```
    # Generate query multivector
    query_multivector = generate_normalized_vectors((2, embedding_dimension))
    
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)


## R

### `randn`

```
    def generate_normalized_vectors(shape, dtype=np.float32):
        x = np.random.randn(*shape).astype(dtype)
        x /= np.linalg.norm(x, axis=1,...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `random`

```
    def generate_normalized_vectors(shape, dtype=np.float32):
        x = np.random.randn(*shape).astype(dtype)
        x /= np.linalg.norm(x, axis=1,...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `range`

```
        maxsim_sum = 0.0
        for i in range(query_multivec.shape[0]):
            maxsim = -float('inf')
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `remote`

```

    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `reserved`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `result`

```
    
    # Calculate maxsims and create expected result
    maxsims = [(i, maxsim(query_multivector, data_multivec[i])) for i in range(row_count)]
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `return`

```
        x /= np.linalg.norm(x, axis=1, keepdims=True)  # L2 normalize
        return x

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `reverse`

```
    maxsims = [(i, maxsim(query_multivector, data_multivec[i])) for i in range(row_count)]
    maxsims.sort(key=lambda x: x[1], reverse=True)
    prin...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `rights`

```
# Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `row_count`

```
    # Generate test data
    row_count = 32
    embedding_dimension = 4
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)


## S

### `SIMILARITY`

```
    # Convert list of tuples to dictionary format for Polars DataFrame
    topK_res = pl.DataFrame({"c1": [item[0] for item in topK_maxsims], "SIMILAR...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `Search`

```

    # Search with hnsw index
    hnsw_res, extra_result = table_instance.output(["c1", "SIMILARITY()"]).match_dense(
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `search`

```
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and searc...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `searching`

```
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and searc...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `server`

```

    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `shape`

```
    # generate normalized vectors
    def generate_normalized_vectors(shape, dtype=np.float32):
        x = np.random.randn(*shape).astype(dtype)
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `sim`

```

    # calculate maxsim between two multivectors
    def maxsim(query_multivec: np.ndarray, data_multivec: np.ndarray) -> float:
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `similarities`

```
    maxsims.sort(key=lambda x: x[1], reverse=True)
    print("Max similarities:", maxsims)
    topK_maxsims = maxsims[:topK]
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `sort`

```
    maxsims = [(i, maxsim(query_multivector, data_multivec[i])) for i in range(row_count)]
    maxsims.sort(key=lambda x: x[1], reverse=True)
    prin...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `store_true`

```
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument('--crabitq', action='store_true', default=False)
    ar...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `sys`

```
import argparse
import sys
import numpy as np
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)


## T

### `TABLE`

```
    # Create a table named "my_table"
    # "CREATE TABLE my_table (c1 INT, c2 MULTIVECTOR(FLOAT, 4))"
    table_instance = db_instance.create_table("...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `This`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and s...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `True`

```
        x = np.random.randn(*shape).astype(dtype)
        x /= np.linalg.norm(x, axis=1, keepdims=True)  # L2 normalize
        return x
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `table`

```
'''
This example is about connecting to the local infinity instance, creating table, inserting data, 
creating hnsw index on multivector column, and s...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `table_instance`

```
    # "CREATE TABLE my_table (c1 INT, c2 MULTIVECTOR(FLOAT, 4))"
    table_instance = db_instance.create_table("my_table", {
        "c1": {"type": "i...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `test`

```
import polars as pl
from polars.testing import assert_frame_equal as pl_assert_frame_equal

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `testing`

```
import polars as pl
from polars.testing import assert_frame_equal as pl_assert_frame_equal

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `to_pl`

```
    brute_force_res, extra_result = table_instance.output(["c1", "SIMILARITY()"]).match_dense(
        "c2", query_multivector.flatten(), "float", "ip...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `true`

```
    parser = argparse.ArgumentParser(description="Benchmark Infinity")
    parser.add_argument('--crabitq', action='store_true', default=False)
    ar...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `try`

```

try:

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `tuples`

```
    
    # Convert list of tuples to dictionary format for Polars DataFrame
    topK_res = pl.DataFrame({"c1": [item[0] for item in topK_maxsims], "SI...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `two`

```
    #  Use infinity module to connect a remote server
    infinity_instance = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `type`

```
    # generate normalized vectors
    def generate_normalized_vectors(shape, dtype=np.float32):
        x = np.random.randn(*shape).astype(dtype)
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)


## U

### `USING`

```
    # Create a hnsw index on the table
    # "CREATE INDEX index1 ON my_table (c2) USING HNSW WITH (M = 16, ef_construction = 200, metric = ip)"
    t...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `Use`

```

    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)


## V

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `var`

```
    # Use infinity_embedded module to open a local directory
    # infinity_instance = infinity.connect("/var/infinity")

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `vectors`

```

    # generate normalized vectors
    def generate_normalized_vectors(shape, dtype=np.float32):
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `WITH`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `with_columns`

```
    # Cast SIMILARITY column to float32
    topK_res = topK_res.with_columns([pl.col("c1").cast(pl.Int32), pl.col("SIMILARITY").cast(pl.Float32)])

```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](multivector_hnsw_index_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
