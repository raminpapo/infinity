# Keywords Index: common_values.py

**Source:** `python/test_pysdk/common/common_values.py`
**Total Keywords:** 87

---


## A

### `array`

```

types_array = [
    # int
```

[↑ Back to docs](common_values_py_docs.md)


## B

### `bigint`

```
types = [
    "integer", "tinyint", "smallint", "bigint", "float",
    "double", "varchar", "boolean"
```

[↑ Back to docs](common_values_py_docs.md)

### `blankspace`

```

check_file_data = [{"file_name": "pysdk_test_blankspace.csv"},
                   {"file_name": "pysdk_test_commas.csv"},
```

[↑ Back to docs](common_values_py_docs.md)

### `bool`

```
    "varchar",
    # bool
    "bool",
```

[↑ Back to docs](common_values_py_docs.md)

### `boolean`

```
    "integer", "tinyint", "smallint", "bigint", "float",
    "double", "varchar", "boolean"
]
```

[↑ Back to docs](common_values_py_docs.md)


## C

### `ConflictType`

```
from infinity import NetworkAddress
from infinity.common import ConflictType
import numpy as np
```

[↑ Back to docs](common_values_py_docs.md)

### `check_file_data`

```

check_file_data = [{"file_name": "pysdk_test_blankspace.csv"},
                   {"file_name": "pysdk_test_commas.csv"},
```

[↑ Back to docs](common_values_py_docs.md)

### `column_name`

```

# db_name, table_name, index_name, column_name
valid_name_array = [
```

[↑ Back to docs](common_values_py_docs.md)

### `commas`

```
check_file_data = [{"file_name": "pysdk_test_blankspace.csv"},
                   {"file_name": "pysdk_test_commas.csv"},
                   {"file_na...
```

[↑ Back to docs](common_values_py_docs.md)

### `common`

```
from infinity import NetworkAddress
from infinity.common import ConflictType
import numpy as np
```

[↑ Back to docs](common_values_py_docs.md)

### `create_invalid_option`

```
]
create_invalid_option = [
    "ConflictType.Replace", 1.1, "#@$@!%string", [], {}, ()
```

[↑ Back to docs](common_values_py_docs.md)

### `create_valid_option`

```

create_valid_option = [
    ConflictType.Error, ConflictType.Ignore, 0, 1
```

[↑ Back to docs](common_values_py_docs.md)

### `csv`

```

check_file_data = [{"file_name": "pysdk_test_blankspace.csv"},
                   {"file_name": "pysdk_test_commas.csv"},
```

[↑ Back to docs](common_values_py_docs.md)


## D

### `data`

```
identifier_limit = 65536
database_count_limit = 65536
table_count_limit = 65536
```

[↑ Back to docs](common_values_py_docs.md)

### `database_count_limit`

```
identifier_limit = 65536
database_count_limit = 65536
table_count_limit = 65536
```

[↑ Back to docs](common_values_py_docs.md)

### `db_name`

```

# db_name, table_name, index_name, column_name
valid_name_array = [
```

[↑ Back to docs](common_values_py_docs.md)

### `delimiter`

```
                   {"file_name": "pysdk_test_tabular.csv"}]
delimiter = [["blankspace", " "], ["commas", ","],
             ["semicolons", ";"], ["tab...
```

[↑ Back to docs](common_values_py_docs.md)

### `double`

```
    # float
    "float", "float32", "double", "float64",
    # string
```

[↑ Back to docs](common_values_py_docs.md)

### `drop_invalid_option`

```
]
drop_invalid_option = [
    "ConflictType.Replace", 1.1, "#@$@!%string", [], {}, ()
```

[↑ Back to docs](common_values_py_docs.md)

### `drop_valid_option`

```
]
drop_valid_option = [
    ConflictType.Error, ConflictType.Ignore, 0, 1
```

[↑ Back to docs](common_values_py_docs.md)


## E

### `Error`

```
create_valid_option = [
    ConflictType.Error, ConflictType.Ignore, 0, 1
]
```

[↑ Back to docs](common_values_py_docs.md)


## F

### `file_name`

```

check_file_data = [{"file_name": "pysdk_test_blankspace.csv"},
                   {"file_name": "pysdk_test_commas.csv"},
```

[↑ Back to docs](common_values_py_docs.md)

### `float`

```
    "int", "int8", "int16", "int32", "int64", "integer",
    # float
    "float", "float32", "double", "float64",
```

[↑ Back to docs](common_values_py_docs.md)

### `float32`

```
    # float
    "float", "float32", "double", "float64",
    # string
```

[↑ Back to docs](common_values_py_docs.md)

### `float64`

```
    # float
    "float", "float32", "double", "float64",
    # string
```

[↑ Back to docs](common_values_py_docs.md)

### `for`

```
    'my_table!@#'
    # ''.join('x' for i in range(identifier_limit + 1)),
    # None,
```

[↑ Back to docs](common_values_py_docs.md)

### `from`

```
from infinity import NetworkAddress
from infinity.common import ConflictType
```

[↑ Back to docs](common_values_py_docs.md)


## I

### `Ignore`

```
create_valid_option = [
    ConflictType.Error, ConflictType.Ignore, 0, 1
]
```

[↑ Back to docs](common_values_py_docs.md)

### `identifier_limit`

```

identifier_limit = 65536
database_count_limit = 65536
```

[↑ Back to docs](common_values_py_docs.md)

### `import`

```
from infinity import NetworkAddress
from infinity.common import ConflictType
```

[↑ Back to docs](common_values_py_docs.md)

### `index_name`

```

# db_name, table_name, index_name, column_name
valid_name_array = [
```

[↑ Back to docs](common_values_py_docs.md)

### `infinity`

```
from infinity import NetworkAddress
from infinity.common import ConflictType
```

[↑ Back to docs](common_values_py_docs.md)

### `infinity_server_port`

```
# infinity thrift server port
infinity_server_port = 23817

```

[↑ Back to docs](common_values_py_docs.md)

### `insert`

```
    # string
    "^789$ test insert varchar",
    # bool
```

[↑ Back to docs](common_values_py_docs.md)

### `int`

```
types_array = [
    # int
    "int", "int8", "int16", "int32", "int64", "integer",
```

[↑ Back to docs](common_values_py_docs.md)

### `int16`

```
    # int
    "int", "int8", "int16", "int32", "int64", "integer",
    # float
```

[↑ Back to docs](common_values_py_docs.md)

### `int32`

```
    # int
    "int", "int8", "int16", "int32", "int64", "integer",
    # float
```

[↑ Back to docs](common_values_py_docs.md)

### `int64`

```
    # int
    "int", "int8", "int16", "int32", "int64", "integer",
    # float
```

[↑ Back to docs](common_values_py_docs.md)

### `int8`

```
    # int
    "int", "int8", "int16", "int32", "int64", "integer",
    # float
```

[↑ Back to docs](common_values_py_docs.md)

### `integer`

```
    # int
    "int", "int8", "int16", "int32", "int64", "integer",
    # float
```

[↑ Back to docs](common_values_py_docs.md)

### `invalid_float_array`

```
invalid_int_array = []
invalid_float_array = []

```

[↑ Back to docs](common_values_py_docs.md)

### `invalid_int_array`

```
invalid_vector_array = []
invalid_int_array = []
invalid_float_array = []
```

[↑ Back to docs](common_values_py_docs.md)

### `invalid_name_array`

```
# db_name, table_name, index_name, column_name
invalid_name_array = [
    '[]',
```

[↑ Back to docs](common_values_py_docs.md)

### `invalid_vector_array`

```

invalid_vector_array = []
invalid_int_array = []
```

[↑ Back to docs](common_values_py_docs.md)


## J

### `join`

```
    'my_table!@#'
    # ''.join('x' for i in range(identifier_limit + 1)),
    # None,
```

[↑ Back to docs](common_values_py_docs.md)


## M

### `my_table`

```
    '数据库名',
    'my_table!@#'
    # ''.join('x' for i in range(identifier_limit + 1)),
```

[↑ Back to docs](common_values_py_docs.md)


## N

### `NetworkAddress`

```
from infinity import NetworkAddress
from infinity.common import ConflictType
```

[↑ Back to docs](common_values_py_docs.md)

### `None`

```
    # ''.join('x' for i in range(identifier_limit + 1)),
    # None,
]
```

[↑ Back to docs](common_values_py_docs.md)

### `name`

```

# db_name, table_name, index_name, column_name
valid_name_array = [
```

[↑ Back to docs](common_values_py_docs.md)

### `name12`

```
    'name',
    'name12',
    'name_',
```

[↑ Back to docs](common_values_py_docs.md)

### `name12__`

```
    'name_12',
    'name12__',
]
```

[↑ Back to docs](common_values_py_docs.md)

### `name_`

```
# db_name, table_name, index_name, column_name
valid_name_array = [
    'name',
```

[↑ Back to docs](common_values_py_docs.md)

### `name_12`

```
    'name_',
    'name_12',
    'name12__',
```

[↑ Back to docs](common_values_py_docs.md)

### `numpy`

```
from infinity.common import ConflictType
import numpy as np

```

[↑ Back to docs](common_values_py_docs.md)


## P

### `port`

```
from infinity import NetworkAddress
from infinity.common import ConflictType
```

[↑ Back to docs](common_values_py_docs.md)

### `pow`

```
    # int
    1, 127, 32767, 2147483647, pow(2, 63) - 1, 10,
    # pow(2, 127) - 1,
```

[↑ Back to docs](common_values_py_docs.md)

### `pysdk_test_blankspace`

```

check_file_data = [{"file_name": "pysdk_test_blankspace.csv"},
                   {"file_name": "pysdk_test_commas.csv"},
```

[↑ Back to docs](common_values_py_docs.md)

### `pysdk_test_commas`

```
check_file_data = [{"file_name": "pysdk_test_blankspace.csv"},
                   {"file_name": "pysdk_test_commas.csv"},
                   {"file_na...
```

[↑ Back to docs](common_values_py_docs.md)

### `pysdk_test_semicolons`

```
                   {"file_name": "pysdk_test_commas.csv"},
                   {"file_name": "pysdk_test_semicolons.csv"},
                   {"file_na...
```

[↑ Back to docs](common_values_py_docs.md)

### `pysdk_test_tabular`

```
                   {"file_name": "pysdk_test_semicolons.csv"},
                   {"file_name": "pysdk_test_tabular.csv"}]
delimiter = [["blankspace",...
```

[↑ Back to docs](common_values_py_docs.md)


## R

### `Replace`

```
create_invalid_option = [
    "ConflictType.Replace", 1.1, "#@$@!%string", [], {}, ()
]
```

[↑ Back to docs](common_values_py_docs.md)

### `range`

```
    'my_table!@#'
    # ''.join('x' for i in range(identifier_limit + 1)),
    # None,
```

[↑ Back to docs](common_values_py_docs.md)


## S

### `semicolons`

```
                   {"file_name": "pysdk_test_commas.csv"},
                   {"file_name": "pysdk_test_semicolons.csv"},
                   {"file_na...
```

[↑ Back to docs](common_values_py_docs.md)

### `server`

```
TEST_LOCAL_PATH = "/var/infinity"
# infinity thrift server port
infinity_server_port = 23817
```

[↑ Back to docs](common_values_py_docs.md)

### `smallint`

```
types = [
    "integer", "tinyint", "smallint", "bigint", "float",
    "double", "varchar", "boolean"
```

[↑ Back to docs](common_values_py_docs.md)

### `string`

```
    "float", "float32", "double", "float64",
    # string
    "varchar",
```

[↑ Back to docs](common_values_py_docs.md)


## T

### `TEST_DATA_DIR`

```

TEST_DATA_DIR = "/test/data/"
TEST_TMP_DIR = "/var/infinity/test_data/"
```

[↑ Back to docs](common_values_py_docs.md)

### `TEST_LOCAL_HOST`

```

TEST_LOCAL_HOST = NetworkAddress("127.0.0.1", 23817)
# TEST_LOCAL_HOST = NetworkAddress("192.168.200.151", 23817)
```

[↑ Back to docs](common_values_py_docs.md)

### `TEST_LOCAL_PATH`

```
# TEST_LOCAL_HOST = NetworkAddress("192.168.200.151", 23817)
TEST_LOCAL_PATH = "/var/infinity"
# infinity thrift server port
```

[↑ Back to docs](common_values_py_docs.md)

### `TEST_TMP_DIR`

```
TEST_DATA_DIR = "/test/data/"
TEST_TMP_DIR = "/var/infinity/test_data/"

```

[↑ Back to docs](common_values_py_docs.md)

### `True`

```
    # bool
    True,
    # vector
```

[↑ Back to docs](common_values_py_docs.md)

### `table_column_count_limit`

```
table_count_limit = 65536
table_column_count_limit = 65536

```

[↑ Back to docs](common_values_py_docs.md)

### `table_count_limit`

```
database_count_limit = 65536
table_count_limit = 65536
table_column_count_limit = 65536
```

[↑ Back to docs](common_values_py_docs.md)

### `table_name`

```

# db_name, table_name, index_name, column_name
valid_name_array = [
```

[↑ Back to docs](common_values_py_docs.md)

### `tabular`

```
                   {"file_name": "pysdk_test_semicolons.csv"},
                   {"file_name": "pysdk_test_tabular.csv"}]
delimiter = [["blankspace",...
```

[↑ Back to docs](common_values_py_docs.md)

### `test`

```

TEST_DATA_DIR = "/test/data/"
TEST_TMP_DIR = "/var/infinity/test_data/"
```

[↑ Back to docs](common_values_py_docs.md)

### `test_data`

```
TEST_DATA_DIR = "/test/data/"
TEST_TMP_DIR = "/var/infinity/test_data/"

```

[↑ Back to docs](common_values_py_docs.md)

### `thrift`

```
TEST_LOCAL_PATH = "/var/infinity"
# infinity thrift server port
infinity_server_port = 23817
```

[↑ Back to docs](common_values_py_docs.md)

### `tinyint`

```
types = [
    "integer", "tinyint", "smallint", "bigint", "float",
    "double", "varchar", "boolean"
```

[↑ Back to docs](common_values_py_docs.md)

### `types`

```

types_array = [
    # int
```

[↑ Back to docs](common_values_py_docs.md)

### `types_array`

```

types_array = [
    # int
```

[↑ Back to docs](common_values_py_docs.md)

### `types_example`

```

types_example_array = [
    # int
```

[↑ Back to docs](common_values_py_docs.md)

### `types_example_array`

```

types_example_array = [
    # int
```

[↑ Back to docs](common_values_py_docs.md)


## V

### `valid_name_array`

```
# db_name, table_name, index_name, column_name
valid_name_array = [
    'name',
```

[↑ Back to docs](common_values_py_docs.md)

### `var`

```
# TEST_LOCAL_HOST = NetworkAddress("192.168.200.151", 23817)
TEST_LOCAL_PATH = "/var/infinity"
# infinity thrift server port
```

[↑ Back to docs](common_values_py_docs.md)

### `varchar`

```
    # string
    "varchar",
    # bool
```

[↑ Back to docs](common_values_py_docs.md)

### `vector`

```
    "bool",
    # vector
    "vector, 3, float"
```

[↑ Back to docs](common_values_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
