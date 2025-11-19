# Keywords Index: generate_multivector_knn_scan.py

**Source:** `tools/generate_multivector_knn_scan.py`
**Total Keywords:** 201

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate data for multivector test")
    parser.add_argument("-g", "--gen...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `acos`

```
import random
from math import sin, cos, acos, pi
import numpy as np
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `add_argument`

```
    parser = argparse.ArgumentParser(description="Generate data for multivector test")
    parser.add_argument("-g", "--generate", type=bool, default=...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `all`

```
        rand_1 = np.random.rand(row_n, 2)
        all_multivector_centers = np.zeros((row_n, 3), dtype=np.float32)
        for i in range(row_n):
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `all_multivector_centers`

```
        rand_1 = np.random.rand(row_n, 2)
        all_multivector_centers = np.zeros((row_n, 3), dtype=np.float32)
        for i in range(row_n):
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `all_multivectors`

```
            all_multivector_centers[i, :] = get_sphere_point(radius, rand_1[i][0], rand_1[i][1])
        all_multivectors = np.repeat(all_multivector_...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `already`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and os.path.exists(slt_path_hnsw) and not generate_if_exists:
        print("File {}, {} ...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `and`

```
import argparse
import random
from math import sin, cos, acos, pi
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `append`

```
                l2_d = np.sum(diff ** 2, axis=1)
                distance_pair.append((j, np.min(l2_d)))
            # sort by distance
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `are`

```
        # generate random vectors at several positions
        # prepare row_n multivectors on sphere, with radius
        rand_1 = np.random.rand(row...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `argparse`

```
import os
import argparse
import random
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `args`

```
    parser.add_argument("-c", "--copy", type=str, default="/var/infinity/test_data", dest="copy_dir", )
    args = parser.parse_args()
    generate(ar...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `array`

```
    z = r * cos(theta)
    return np.array([x, y, z], dtype=np.float32)

```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `array2string`

```
            write_twice("\nquery I\n")
            query_v = np.array2string(all_multivector_centers[q_id], separator=',',
                           ...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `assert`

```
                np.random.rand(row_n, num_in_row, 3).astype(np.float32) - 0.5)
        assert all_multivectors.shape == (row_n, num_in_row, 3)
       ...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `astype`

```
        all_multivectors = np.repeat(all_multivector_centers[:, np.newaxis, :], num_in_row, axis=1) + (
                np.random.rand(row_n, num_in_r...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `axis`

```
            all_multivector_centers[i, :] = get_sphere_point(radius, rand_1[i][0], rand_1[i][1])
        all_multivectors = np.repeat(all_multivector_...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


## B

### `big_multivector_hnsw`

```
    slt_name = "/big_multivector_scan.slt"
    slt_name_hnsw = "/big_multivector_hnsw.slt"
    table_name = "test_big_multivector_scan"
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `big_multivector_scan`

```
    slt_dir = "./test/sql/dql/knn/multivector"
    csv_name = "/test_big_multivector_scan.csv"
    slt_name = "/big_multivector_scan.slt"
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `bool`

```

def generate(generate_if_exists: bool, copy_dir: str):
    csv_dir = "./test/data/csv"
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `break`

```
                    good_diff = False
                    break
            if not good_diff:
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


## C

### `COPY`

```
        write_twice("\nstatement ok\n")
        write_twice(f"COPY \u007b\u007d FROM '{copy_path}' WITH ( DELIMITER ',', FORMAT CSV );\n", True)
     ...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `CREATE`

```
        write_twice("\nstatement ok\n")
        write_twice("CREATE TABLE {} (c1 integer, c2 multivector(float,3));\n", True)
        # create hnsw in...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `CSV`

```
        write_twice("\nstatement ok\n")
        write_twice(f"COPY \u007b\u007d FROM '{copy_path}' WITH ( DELIMITER ',', FORMAT CSV );\n", True)
     ...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `check`

```
        assert all_multivector_centers.dtype == np.float32
        # check query result for query_data, return if all query distances are different
  ...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `class`

```

class MyFormatter(string.Formatter):
    def format_field(self, value, format_spec):
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `copy`

```

def generate(generate_if_exists: bool, copy_dir: str):
    csv_dir = "./test/data/csv"
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `copy_dir`

```

def generate(generate_if_exists: bool, copy_dir: str):
    csv_dir = "./test/data/csv"
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `copy_path`

```
    slt_path_hnsw = slt_dir + slt_name_hnsw
    copy_path = copy_dir + csv_name

```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `cos`

```
import random
from math import sin, cos, acos, pi
import numpy as np
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `create`

```
        write_twice("CREATE TABLE {} (c1 integer, c2 multivector(float,3));\n", True)
        # create hnsw index for table_name_hnsw
        multivec...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `csv`

```
def generate(generate_if_exists: bool, copy_dir: str):
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/knn/multivector"
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `csv_dir`

```
def generate(generate_if_exists: bool, copy_dir: str):
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/knn/multivector"
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `csv_name`

```
    slt_dir = "./test/sql/dql/knn/multivector"
    csv_name = "/test_big_multivector_scan.csv"
    slt_name = "/big_multivector_scan.slt"
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `csv_path`

```

    csv_path = csv_dir + csv_name
    slt_path = slt_dir + slt_name
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


## D

### `DELIMITER`

```
        write_twice("\nstatement ok\n")
        write_twice(f"COPY \u007b\u007d FROM '{copy_path}' WITH ( DELIMITER ',', FORMAT CSV );\n", True)
     ...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `DROP`

```
        write_twice("statement ok\n")
        write_twice("DROP TABLE IF EXISTS {};\n", True)
        write_twice("\nstatement ok\n")
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `data`

```
row_n = 1000
query_data = [random.randint(0, row_n - 1), 3, 500, 990]
top_n = [row_n, 5, 255, 256]
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `def`

```
class MyFormatter(string.Formatter):
    def format_field(self, value, format_spec):
        if format_spec == 'm':
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `default`

```
    parser = argparse.ArgumentParser(description="Generate data for multivector test")
    parser.add_argument("-g", "--generate", type=bool, default=...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `dense`

```
    insert_val_3 = ",".join([f"({i},{get_multivector_str_not_quoted(all_multivectors[i])})" for i in range(980, 1000)])
    # 4. dense scan for row in...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate data for multivector test")
    parser.add_argument("-g", "--gen...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `dest`

```
    parser = argparse.ArgumentParser(description="Generate data for multivector test")
    parser.add_argument("-g", "--generate", type=bool, default=...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `diff`

```
radius = 10000.0
require_min_diff = 1e-5

```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `different`

```
        assert all_multivector_centers.dtype == np.float32
        # check query result for query_data, return if all query distances are different
  ...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `distance`

```
        assert all_multivector_centers.dtype == np.float32
        # check query result for query_data, return if all query distances are different
  ...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `distance_pair`

```
            query_v = all_multivector_centers[i]
            distance_pair = []
            for j in range(row_n):
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `distance_result`

```
        # check query result for query_data, return if all query distances are different
        distance_results = []
        good_diff = True
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `distance_results`

```
        # check query result for query_data, return if all query distances are different
        distance_results = []
        good_diff = True
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `distances`

```
        assert all_multivector_centers.dtype == np.float32
        # check query result for query_data, return if all query distances are different
  ...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `dot`

```
    diff = v1 - v2
    return np.dot(diff, diff)

```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `dql`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/knn/multivector"
    csv_name = "/test_big_multivector_scan.csv"
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `drop`

```
                write_twice(f"{distance_result[j][0]}\n")
        # drop table
        write_twice("\nstatement ok\n")
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `dtype`

```
    z = r * cos(theta)
    return np.array([x, y, z], dtype=np.float32)

```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


## E

### `EXISTS`

```
        write_twice("statement ok\n")
        write_twice("DROP TABLE IF EXISTS {};\n", True)
        write_twice("\nstatement ok\n")
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `ef_construction`

```
        multivector_hnsw_slt_file.write(
            f'CREATE INDEX idx ON {table_name_hnsw} (c2) USING HNSW WITH (M = 16, ef_construction = 200, metr...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `else`

```
            return super().format_field(value, 'e').replace('e+', 'e')
        else:
            return super().format_field(value, format_spec)
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `enumerate`

```
        good_diff = True
        for pos, i in enumerate(query_data):
            query_v = all_multivector_centers[i]
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `exist_ok`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `existed`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and os.path.exists(slt_path_hnsw) and not generate_if_exists:
        print("File {}, {} ...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    csv_dir = "./test/data/csv"
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


## F

### `FORMAT`

```
        write_twice("\nstatement ok\n")
        write_twice(f"COPY \u007b\u007d FROM '{copy_path}' WITH ( DELIMITER ',', FORMAT CSV );\n", True)
     ...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `FROM`

```
        write_twice("\nstatement ok\n")
        write_twice(f"COPY \u007b\u007d FROM '{copy_path}' WITH ( DELIMITER ',', FORMAT CSV );\n", True)
     ...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `False`

```
                if (distance_pair[j + 1][1] - distance_pair[j][1]) / distance_pair[j + 1][1] < require_min_diff:
                    good_diff = False...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `File`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and os.path.exists(slt_path_hnsw) and not generate_if_exists:
        print("File {}, {} ...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `Formatter`

```

class MyFormatter(string.Formatter):
    def format_field(self, value, format_spec):
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `float`

```
    z = r * cos(theta)
    return np.array([x, y, z], dtype=np.float32)

```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `float32`

```
    z = r * cos(theta)
    return np.array([x, y, z], dtype=np.float32)

```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `fmt`

```

fmt = MyFormatter()

```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `for`

```
class MyFormatter(string.Formatter):
    def format_field(self, value, format_spec):
        if format_spec == 'm':
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `format`

```
class MyFormatter(string.Formatter):
    def format_field(self, value, format_spec):
        if format_spec == 'm':
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `format_field`

```
class MyFormatter(string.Formatter):
    def format_field(self, value, format_spec):
        if format_spec == 'm':
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `format_spec`

```
class MyFormatter(string.Formatter):
    def format_field(self, value, format_spec):
        if format_spec == 'm':
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `formatter`

```
            query_v = np.array2string(all_multivector_centers[q_id], separator=',',
                                      formatter={'float': lambda x...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `from`

```
import random
from math import sin, cos, acos, pi
import numpy as np
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


## G

### `Generate`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate data for multivector test")
    parser.add_argument("-g", "--gen...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `Generating`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and os.path.exists(slt_path_hnsw) and not generate_if_exists:
        print("File {}, {} ...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `generate`

```
    while True:
        # generate random vectors at several positions
        # prepare row_n multivectors on sphere, with radius
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `generate_if_exists`

```

def generate(generate_if_exists: bool, copy_dir: str):
    csv_dir = "./test/data/csv"
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `get_multivector_str_not_quoted`

```

def get_multivector_str_not_quoted(mv: np.ndarray):
    assert mv.ndim == 2
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `get_numpy_l2_norm`

```

def get_numpy_l2_norm(v1: np.ndarray, v2: np.ndarray):
    diff = v1 - v2
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `get_random_data`

```

def get_random_data():
    while True:
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `get_sphere_point`

```

def get_sphere_point(r, rand1, rand2):
    phi = rand1 * 2.0 * pi
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `good_diff`

```
        distance_results = []
        good_diff = True
        for pos, i in enumerate(query_data):
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


## H

### `HNSW`

```
        multivector_hnsw_slt_file.write(
            f'CREATE INDEX idx ON {table_name_hnsw} (c2) USING HNSW WITH (M = 16, ef_construction = 200, metr...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `hnsw`

```
    slt_name = "/big_multivector_scan.slt"
    slt_name_hnsw = "/big_multivector_hnsw.slt"
    table_name = "test_big_multivector_scan"
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


## I

### `INDEX`

```
        multivector_hnsw_slt_file.write(
            f'CREATE INDEX idx ON {table_name_hnsw} (c2) USING HNSW WITH (M = 16, ef_construction = 200, metr...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `INSERT`

```
        write_twice("\nstatement ok\n")
        write_twice(f"INSERT INTO \u007b\u007d VALUES {insert_val_1};\n", True)
        # 2. import row [20, 9...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `INTO`

```
        write_twice("\nstatement ok\n")
        write_twice(f"INSERT INTO \u007b\u007d VALUES {insert_val_1};\n", True)
        # 2. import row [20, 9...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `idx`

```
        multivector_hnsw_slt_file.write(
            f'CREATE INDEX idx ON {table_name_hnsw} (c2) USING HNSW WITH (M = 16, ef_construction = 200, metr...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `import`

```
import os
import argparse
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `index`

```
        write_twice("CREATE TABLE {} (c1 integer, c2 multivector(float,3));\n", True)
        # create hnsw index for table_name_hnsw
        multivec...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `infinity`

```
    parser.add_argument("-g", "--generate", type=bool, default=False, dest="generate_if_exists", )
    parser.add_argument("-c", "--copy", type=str, d...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `insert`

```
    # test method:
    # 1. insert row [0, 20)
    insert_val_1 = ",".join([f"({i},{get_multivector_str_not_quoted(all_multivectors[i])})" for i in ra...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `insert_val_1`

```
    # 1. insert row [0, 20)
    insert_val_1 = ",".join([f"({i},{get_multivector_str_not_quoted(all_multivectors[i])})" for i in range(20)])
    # 2. ...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `insert_val_3`

```
    # 3. insert row [980, 1000)
    insert_val_3 = ",".join([f"({i},{get_multivector_str_not_quoted(all_multivectors[i])})" for i in range(980, 1000)]...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `integer`

```
        write_twice("\nstatement ok\n")
        write_twice("CREATE TABLE {} (c1 integer, c2 multivector(float,3));\n", True)
        # create hnsw in...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


## J

### `join`

```
    assert mv.shape[1] == 3
    return '[' + (",".join([f"[{v[0]},{v[1]},{v[2]}]" for v in mv])) + ']'

```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


## K

### `key`

```
            # sort by distance
            distance_pair.sort(key=lambda x: x[1])
            for j in range(min(row_n - 1, top_n[pos])):
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `knn`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/knn/multivector"
    csv_name = "/test_big_multivector_scan.csv"
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


## L

### `l2_d`

```
                diff = all_multivectors[j] - query_v
                l2_d = np.sum(diff ** 2, axis=1)
                distance_pair.append((j, np.min(...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `lambda`

```
            # sort by distance
            distance_pair.sort(key=lambda x: x[1])
            for j in range(min(row_n - 1, top_n[pos])):
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


## M

### `MATCH`

```
                                      formatter={'float': lambda x: fmt.format_field(x, 'm')})
            query_str = f"SELECT c1 FROM \u007b\u007d S...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `MyFormatter`

```

class MyFormatter(string.Formatter):
    def format_field(self, value, format_spec):
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `makedirs`

```

    os.makedirs(csv_dir, exist_ok=True)
    os.makedirs(slt_dir, exist_ok=True)
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `math`

```
import random
from math import sin, cos, acos, pi
import numpy as np
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `method`

```
    all_multivector_centers, all_multivectors, distance_results = get_random_data()
    # test method:
    # 1. insert row [0, 20)
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `metric`

```
        multivector_hnsw_slt_file.write(
            f'CREATE INDEX idx ON {table_name_hnsw} (c2) USING HNSW WITH (M = 16, ef_construction = 200, metr...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `min`

```
radius = 10000.0
require_min_diff = 1e-5

```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `multivector`

```
        # generate random vectors at several positions
        # prepare row_n multivectors on sphere, with radius
        rand_1 = np.random.rand(row...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `multivector_hnsw_slt_file`

```
    # 4. dense scan for row in query_data
    with open(slt_path, "w") as multivector_scan_slt_file, open(slt_path_hnsw, "w") as multivector_hnsw_slt_...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `multivector_scan_csv_file`

```
    # 2. import row [20, 980)
    with open(csv_path, "w") as multivector_scan_csv_file:
        for i in range(20, 980):
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `multivector_scan_slt_file`

```
    # 4. dense scan for row in query_data
    with open(slt_path, "w") as multivector_scan_slt_file, open(slt_path_hnsw, "w") as multivector_hnsw_slt_...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `multivectors`

```
        # generate random vectors at several positions
        # prepare row_n multivectors on sphere, with radius
        rand_1 = np.random.rand(row...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


## N

### `ndarray`

```

def get_numpy_l2_norm(v1: np.ndarray, v2: np.ndarray):
    diff = v1 - v2
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `ndim`

```
def get_multivector_str_not_quoted(mv: np.ndarray):
    assert mv.ndim == 2
    assert mv.shape[1] == 3
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `newaxis`

```
            all_multivector_centers[i, :] = get_sphere_point(radius, rand_1[i][0], rand_1[i][1])
        all_multivectors = np.repeat(all_multivector_...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `not`

```
                    break
            if not good_diff:
                break
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `nquery`

```
        for i, q_id in enumerate(query_data):
            write_twice("\nquery I\n")
            query_v = np.array2string(all_multivector_centers[q_i...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `nstatement`

```
        write_twice("DROP TABLE IF EXISTS {};\n", True)
        write_twice("\nstatement ok\n")
        write_twice("CREATE TABLE {} (c1 integer, c2 m...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `num_in_row`

```
top_n = [row_n, 5, 255, 256]
num_in_row = 10
radius = 10000.0
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `numpy`

```
from math import sin, cos, acos, pi
import numpy as np
import string
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


## O

### `open`

```
    # 2. import row [20, 980)
    with open(csv_path, "w") as multivector_scan_csv_file:
        for i in range(20, 980):
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `output_table_name`

```
    with open(slt_path, "w") as multivector_scan_slt_file, open(slt_path_hnsw, "w") as multivector_hnsw_slt_file:
        def write_twice(statement: s...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


## P

### `parse_args`

```
    parser.add_argument("-c", "--copy", type=str, default="/var/infinity/test_data", dest="copy_dir", )
    args = parser.parse_args()
    generate(ar...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate data for multivector test")
    parser.add_argument("-g", "--gen...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `path`

```

    csv_path = csv_dir + csv_name
    slt_path = slt_dir + slt_name
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `phi`

```
def get_sphere_point(r, rand1, rand2):
    phi = rand1 * 2.0 * pi
    theta = acos(rand2 * 2.0 - 1.0)
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `pos`

```
    while True:
        # generate random vectors at several positions
        # prepare row_n multivectors on sphere, with radius
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `positions`

```
    while True:
        # generate random vectors at several positions
        # prepare row_n multivectors on sphere, with radius
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `prepare`

```
        # generate random vectors at several positions
        # prepare row_n multivectors on sphere, with radius
        rand_1 = np.random.rand(row...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `print`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and os.path.exists(slt_path_hnsw) and not generate_if_exists:
        print("File {}, {} ...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


## Q

### `q_id`

```
        write_twice("\n# multivector scan\n")
        for i, q_id in enumerate(query_data):
            write_twice("\nquery I\n")
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `query`

```
row_n = 1000
query_data = [random.randint(0, row_n - 1), 3, 500, 990]
top_n = [row_n, 5, 255, 256]
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `query_data`

```
row_n = 1000
query_data = [random.randint(0, row_n - 1), 3, 500, 990]
top_n = [row_n, 5, 255, 256]
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `query_str`

```
                                      formatter={'float': lambda x: fmt.format_field(x, 'm')})
            query_str = f"SELECT c1 FROM \u007b\u007d S...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `query_v`

```
        for pos, i in enumerate(query_data):
            query_v = all_multivector_centers[i]
            distance_pair = []
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


## R

### `radius`

```
num_in_row = 10
radius = 10000.0
require_min_diff = 1e-5
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `rand`

```
import argparse
import random
from math import sin, cos, acos, pi
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `rand1`

```

def get_sphere_point(r, rand1, rand2):
    phi = rand1 * 2.0 * pi
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `rand2`

```

def get_sphere_point(r, rand1, rand2):
    phi = rand1 * 2.0 * pi
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `rand_1`

```
        # prepare row_n multivectors on sphere, with radius
        rand_1 = np.random.rand(row_n, 2)
        all_multivector_centers = np.zeros((row_...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `randint`

```
row_n = 1000
query_data = [random.randint(0, row_n - 1), 3, 500, 990]
top_n = [row_n, 5, 255, 256]
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `random`

```
import argparse
import random
from math import sin, cos, acos, pi
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `range`

```
        all_multivector_centers = np.zeros((row_n, 3), dtype=np.float32)
        for i in range(row_n):
            all_multivector_centers[i, :] = ge...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `repeat`

```
            all_multivector_centers[i, :] = get_sphere_point(radius, rand_1[i][0], rand_1[i][1])
        all_multivectors = np.repeat(all_multivector_...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `replace`

```
        if format_spec == 'm':
            return super().format_field(value, 'e').replace('e+', 'e')
        else:
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `require_min_diff`

```
radius = 10000.0
require_min_diff = 1e-5

```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `result`

```
        assert all_multivector_centers.dtype == np.float32
        # check query result for query_data, return if all query distances are different
  ...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `return`

```
        if format_spec == 'm':
            return super().format_field(value, 'e').replace('e+', 'e')
        else:
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `row`

```

row_n = 1000
query_data = [random.randint(0, row_n - 1), 3, 500, 990]
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `row_n`

```

row_n = 1000
query_data = [random.randint(0, row_n - 1), 3, 500, 990]
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


## S

### `SEARCH`

```
                                      formatter={'float': lambda x: fmt.format_field(x, 'm')})
            query_str = f"SELECT c1 FROM \u007b\u007d S...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `SELECT`

```
                                      formatter={'float': lambda x: fmt.format_field(x, 'm')})
            query_str = f"SELECT c1 FROM \u007b\u007d S...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `Skip`

```
    if os.path.exists(csv_path) and os.path.exists(slt_path) and os.path.exists(slt_path_hnsw) and not generate_if_exists:
        print("File {}, {} ...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `scan`

```
    slt_dir = "./test/sql/dql/knn/multivector"
    csv_name = "/test_big_multivector_scan.csv"
    slt_name = "/big_multivector_scan.slt"
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `self`

```
class MyFormatter(string.Formatter):
    def format_field(self, value, format_spec):
        if format_spec == 'm':
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `separator`

```
            write_twice("\nquery I\n")
            query_v = np.array2string(all_multivector_centers[q_id], separator=',',
                           ...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `several`

```
    while True:
        # generate random vectors at several positions
        # prepare row_n multivectors on sphere, with radius
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `shape`

```
                np.random.rand(row_n, num_in_row, 3).astype(np.float32) - 0.5)
        assert all_multivectors.shape == (row_n, num_in_row, 3)
       ...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `sin`

```
import random
from math import sin, cos, acos, pi
import numpy as np
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `slt`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/knn/multivector"
    csv_name = "/test_big_multivector_scan.csv"
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `slt_dir`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/knn/multivector"
    csv_name = "/test_big_multivector_scan.csv"
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `slt_name`

```
    csv_name = "/test_big_multivector_scan.csv"
    slt_name = "/big_multivector_scan.slt"
    slt_name_hnsw = "/big_multivector_hnsw.slt"
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `slt_name_hnsw`

```
    slt_name = "/big_multivector_scan.slt"
    slt_name_hnsw = "/big_multivector_hnsw.slt"
    table_name = "test_big_multivector_scan"
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `slt_path`

```
    csv_path = csv_dir + csv_name
    slt_path = slt_dir + slt_name
    slt_path_hnsw = slt_dir + slt_name_hnsw
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `slt_path_hnsw`

```
    slt_path = slt_dir + slt_name
    slt_path_hnsw = slt_dir + slt_name_hnsw
    copy_path = copy_dir + csv_name
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `sort`

```
                distance_pair.append((j, np.min(l2_d)))
            # sort by distance
            distance_pair.sort(key=lambda x: x[1])
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `sphere`

```

def get_sphere_point(r, rand1, rand2):
    phi = rand1 * 2.0 * pi
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `sql`

```
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/knn/multivector"
    csv_name = "/test_big_multivector_scan.csv"
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `statement`

```
    with open(slt_path, "w") as multivector_scan_slt_file, open(slt_path_hnsw, "w") as multivector_hnsw_slt_file:
        def write_twice(statement: s...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `str`

```
import numpy as np
import string

```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `string`

```
import numpy as np
import string

```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `sum`

```
                diff = all_multivectors[j] - query_v
                l2_d = np.sum(diff ** 2, axis=1)
                distance_pair.append((j, np.min(...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `super`

```
        if format_spec == 'm':
            return super().format_field(value, 'e').replace('e+', 'e')
        else:
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


## T

### `TABLE`

```
        write_twice("statement ok\n")
        write_twice("DROP TABLE IF EXISTS {};\n", True)
        write_twice("\nstatement ok\n")
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `True`

```
def get_random_data():
    while True:
        # generate random vectors at several positions
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `table`

```
    slt_name_hnsw = "/big_multivector_hnsw.slt"
    table_name = "test_big_multivector_scan"
    table_name_hnsw = "test_big_multivector_hnsw"
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `table_name`

```
    slt_name_hnsw = "/big_multivector_hnsw.slt"
    table_name = "test_big_multivector_scan"
    table_name_hnsw = "test_big_multivector_hnsw"
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `table_name_hnsw`

```
    table_name = "test_big_multivector_scan"
    table_name_hnsw = "test_big_multivector_hnsw"

```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `test`

```
def generate(generate_if_exists: bool, copy_dir: str):
    csv_dir = "./test/data/csv"
    slt_dir = "./test/sql/dql/knn/multivector"
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `test_big_multivector_hnsw`

```
    table_name = "test_big_multivector_scan"
    table_name_hnsw = "test_big_multivector_hnsw"

```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `test_big_multivector_scan`

```
    slt_dir = "./test/sql/dql/knn/multivector"
    csv_name = "/test_big_multivector_scan.csv"
    slt_name = "/big_multivector_scan.slt"
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `test_data`

```
    parser.add_argument("-g", "--generate", type=bool, default=False, dest="generate_if_exists", )
    parser.add_argument("-c", "--copy", type=str, d...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `theta`

```
    phi = rand1 * 2.0 * pi
    theta = acos(rand2 * 2.0 - 1.0)
    x = r * sin(theta) * cos(phi)
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `top_n`

```
query_data = [random.randint(0, row_n - 1), 3, 500, 990]
top_n = [row_n, 5, 255, 256]
num_in_row = 10
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `type`

```
    z = r * cos(theta)
    return np.array([x, y, z], dtype=np.float32)

```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


## U

### `USING`

```
        multivector_hnsw_slt_file.write(
            f'CREATE INDEX idx ON {table_name_hnsw} (c2) USING HNSW WITH (M = 16, ef_construction = 200, metr...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `u007b`

```
        write_twice("\nstatement ok\n")
        write_twice(f"INSERT INTO \u007b\u007d VALUES {insert_val_1};\n", True)
        # 2. import row [20, 9...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `u007d`

```
        write_twice("\nstatement ok\n")
        write_twice(f"INSERT INTO \u007b\u007d VALUES {insert_val_1};\n", True)
        # 2. import row [20, 9...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


## V

### `VALUES`

```
        write_twice("\nstatement ok\n")
        write_twice(f"INSERT INTO \u007b\u007d VALUES {insert_val_1};\n", True)
        # 2. import row [20, 9...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `VECTOR`

```
                                      formatter={'float': lambda x: fmt.format_field(x, 'm')})
            query_str = f"SELECT c1 FROM \u007b\u007d S...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `value`

```
class MyFormatter(string.Formatter):
    def format_field(self, value, format_spec):
        if format_spec == 'm':
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `var`

```
    parser.add_argument("-g", "--generate", type=bool, default=False, dest="generate_if_exists", )
    parser.add_argument("-c", "--copy", type=str, d...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `vectors`

```
    while True:
        # generate random vectors at several positions
        # prepare row_n multivectors on sphere, with radius
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


## W

### `WITH`

```
        multivector_hnsw_slt_file.write(
            f'CREATE INDEX idx ON {table_name_hnsw} (c2) USING HNSW WITH (M = 16, ef_construction = 200, metr...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `while`

```
def get_random_data():
    while True:
        # generate random vectors at several positions
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `with`

```
        # generate random vectors at several positions
        # prepare row_n multivectors on sphere, with radius
        rand_1 = np.random.rand(row...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `write`

```
        for i in range(20, 980):
            multivector_scan_csv_file.write(f'{i},"{get_multivector_str_not_quoted(all_multivectors[i])}"\n')
    # 3...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)

### `write_twice`

```
    with open(slt_path, "w") as multivector_scan_slt_file, open(slt_path_hnsw, "w") as multivector_hnsw_slt_file:
        def write_twice(statement: s...
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


## Z

### `zeros`

```
        rand_1 = np.random.rand(row_n, 2)
        all_multivector_centers = np.zeros((row_n, 3), dtype=np.float32)
        for i in range(row_n):
```

[↑ Back to docs](generate_multivector_knn_scan_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
