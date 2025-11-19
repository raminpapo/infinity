# Keywords Index: common_data.py

**Source:** `python/restart_test/common/common_data.py`
**Total Keywords:** 108

---


## A

### `accept`

```
baseHeader = {
    'accept': 'application/json',
    'content-type': 'application/json',
```

[↑ Back to docs](common_data_py_docs.md)

### `age`

```
                },
            "age":
                {
```

[↑ Back to docs](common_data_py_docs.md)

### `application`

```
baseHeader = {
    'accept': 'application/json',
    'content-type': 'application/json',
```

[↑ Back to docs](common_data_py_docs.md)

### `ast`

```
from numpy import dtype
import ast
from enum import Enum
```

[↑ Back to docs](common_data_py_docs.md)


## B

### `BMP`

```
    index.IndexType.Secondary:"Secondary",
    index.IndexType.BMP:"BMP",
    index.IndexType.EMVB:"EMVB",
```

[↑ Back to docs](common_data_py_docs.md)

### `bfloat16`

```
    "float16":"float16",
    "bfloat16":"bfloat16",
    "float":"float",
```

[↑ Back to docs](common_data_py_docs.md)

### `bigint`

```
types = [
    "integer", "tinyint", "smallint", "bigint", "hugeint", "float",
    "double", "varchar", "boolean"
```

[↑ Back to docs](common_data_py_docs.md)

### `bloomfilter_columns`

```
        {
            "bloomfilter_columns":
                {
```

[↑ Back to docs](common_data_py_docs.md)

### `bool`

```
    "integer", "tinyint", "smallint", "bigint", "hugeint", "float",
    "double", "varchar", "boolean"
]
```

[↑ Back to docs](common_data_py_docs.md)

### `boolean`

```
    "integer", "tinyint", "smallint", "bigint", "hugeint", "float",
    "double", "varchar", "boolean"
]
```

[↑ Back to docs](common_data_py_docs.md)


## C

### `ConflictType`

```
from infinity.common import ConflictType, InfinityException
from infinity import index
```

[↑ Back to docs](common_data_py_docs.md)

### `case`

```
    match type.lower():
        case "bool":
            return dtype('bool')
```

[↑ Back to docs](common_data_py_docs.md)

### `class`

```
'''
enum class LiteralType : int32_t {
    kBoolean,
```

[↑ Back to docs](common_data_py_docs.md)

### `common`

```
from infinity.common import ConflictType, InfinityException
from infinity import index
```

[↑ Back to docs](common_data_py_docs.md)

### `constraints`

```
                    "type": "varchar",
                    "constraints": ["not null"]
                },
```

[↑ Back to docs](common_data_py_docs.md)

### `content`

```
    'accept': 'application/json',
    'content-type': 'application/json',
}
```

[↑ Back to docs](common_data_py_docs.md)

### `create_option`

```
baseData = {
    "create_option": "ignore_if_exists",
    "drop_option": "ignore_if_not_exists",
```

[↑ Back to docs](common_data_py_docs.md)


## D

### `def`

```

default_url = "http://localhost:23820/"

```

[↑ Back to docs](common_data_py_docs.md)

### `default_url`

```

default_url = "http://localhost:23820/"

```

[↑ Back to docs](common_data_py_docs.md)

### `double`

```
    "integer", "tinyint", "smallint", "bigint", "hugeint", "float",
    "double", "varchar", "boolean"
]
```

[↑ Back to docs](common_data_py_docs.md)

### `drop_option`

```
    "create_option": "ignore_if_exists",
    "drop_option": "ignore_if_not_exists",
    "fields": {},
```

[↑ Back to docs](common_data_py_docs.md)

### `dtype`

```
from infinity import index
from numpy import dtype
import ast
```

[↑ Back to docs](common_data_py_docs.md)


## E

### `EMVB`

```
    index.IndexType.BMP:"BMP",
    index.IndexType.EMVB:"EMVB",
}
```

[↑ Back to docs](common_data_py_docs.md)

### `Enum`

```
import ast
from enum import Enum

```

[↑ Back to docs](common_data_py_docs.md)

### `Error`

```
    ConflictType.Ignore: "ignore_if_exists",
    ConflictType.Error: 'error',
    ConflictType.Replace: "replace_if_exists"
```

[↑ Back to docs](common_data_py_docs.md)

### `enum`

```
import ast
from enum import Enum

```

[↑ Back to docs](common_data_py_docs.md)

### `error`

```
baseResponse = {
    "error_code": 0,
}
```

[↑ Back to docs](common_data_py_docs.md)

### `error_code`

```
baseResponse = {
    "error_code": 0,
}
```

[↑ Back to docs](common_data_py_docs.md)

### `except`

```
        return True
    except:
        return False
```

[↑ Back to docs](common_data_py_docs.md)


## F

### `FLOAT`

```
    "INT":"INTEGER",
    "FLOAT":"FLOAT",
}
```

[↑ Back to docs](common_data_py_docs.md)

### `FULLTEXT`

```
    index.IndexType.Hnsw:"HNSW",
    index.IndexType.FullText:"FULLTEXT",
    index.IndexType.Secondary:"Secondary",
```

[↑ Back to docs](common_data_py_docs.md)

### `False`

```
    except:
        return False

```

[↑ Back to docs](common_data_py_docs.md)

### `FullText`

```
    index.IndexType.Hnsw:"HNSW",
    index.IndexType.FullText:"FULLTEXT",
    index.IndexType.Secondary:"Secondary",
```

[↑ Back to docs](common_data_py_docs.md)

### `false`

```
def is_bool(str):
    return str.lower() == "true" or str.lower() == "false"

```

[↑ Back to docs](common_data_py_docs.md)

### `fields`

```
    "drop_option": "ignore_if_not_exists",
    "fields": {},
    "properties": {}
```

[↑ Back to docs](common_data_py_docs.md)

### `float`

```
types = [
    "integer", "tinyint", "smallint", "bigint", "hugeint", "float",
    "double", "varchar", "boolean"
```

[↑ Back to docs](common_data_py_docs.md)

### `float16`

```
    "int64":"bigint", # hugeint unsupport
    "float16":"float16",
    "bfloat16":"bfloat16",
```

[↑ Back to docs](common_data_py_docs.md)

### `float32`

```
    "float":"float",
    "float32":"float",
    "float64":"double",
```

[↑ Back to docs](common_data_py_docs.md)

### `float64`

```
    "float32":"float",
    "float64":"double",
    "double":"double",
```

[↑ Back to docs](common_data_py_docs.md)

### `from`

```
from infinity.common import ConflictType, InfinityException
from infinity import index
```

[↑ Back to docs](common_data_py_docs.md)


## H

### `HNSW`

```
    index.IndexType.IVF:"IVF",
    index.IndexType.Hnsw:"HNSW",
    index.IndexType.FullText:"FULLTEXT",
```

[↑ Back to docs](common_data_py_docs.md)

### `Hnsw`

```
    index.IndexType.IVF:"IVF",
    index.IndexType.Hnsw:"HNSW",
    index.IndexType.FullText:"FULLTEXT",
```

[↑ Back to docs](common_data_py_docs.md)

### `http`

```

default_url = "http://localhost:23820/"

```

[↑ Back to docs](common_data_py_docs.md)

### `hugeint`

```
types = [
    "integer", "tinyint", "smallint", "bigint", "hugeint", "float",
    "double", "varchar", "boolean"
```

[↑ Back to docs](common_data_py_docs.md)


## I

### `INT`

```

    "INT":"INTEGER",
    "FLOAT":"FLOAT",
```

[↑ Back to docs](common_data_py_docs.md)

### `INTEGER`

```

    "INT":"INTEGER",
    "FLOAT":"FLOAT",
```

[↑ Back to docs](common_data_py_docs.md)

### `IVF`

```
index_type_transfrom = {
    index.IndexType.IVF:"IVF",
    index.IndexType.Hnsw:"HNSW",
```

[↑ Back to docs](common_data_py_docs.md)

### `Ignore`

```
baseCreateOptions = {
    ConflictType.Ignore: "ignore_if_exists",
    ConflictType.Error: 'error',
```

[↑ Back to docs](common_data_py_docs.md)

### `IndexType`

```
index_type_transfrom = {
    index.IndexType.IVF:"IVF",
    index.IndexType.Hnsw:"HNSW",
```

[↑ Back to docs](common_data_py_docs.md)

### `InfinityException`

```
from infinity.common import ConflictType, InfinityException
from infinity import index
```

[↑ Back to docs](common_data_py_docs.md)

### `ignore_if_exists`

```
baseData = {
    "create_option": "ignore_if_exists",
    "drop_option": "ignore_if_not_exists",
```

[↑ Back to docs](common_data_py_docs.md)

### `ignore_if_not_exists`

```
    "create_option": "ignore_if_exists",
    "drop_option": "ignore_if_not_exists",
    "fields": {},
```

[↑ Back to docs](common_data_py_docs.md)

### `import`

```
from infinity.common import ConflictType, InfinityException
from infinity import index
```

[↑ Back to docs](common_data_py_docs.md)

### `index`

```
from infinity.common import ConflictType, InfinityException
from infinity import index
from numpy import dtype
```

[↑ Back to docs](common_data_py_docs.md)

### `index_type_transfrom`

```

index_type_transfrom = {
    index.IndexType.IVF:"IVF",
```

[↑ Back to docs](common_data_py_docs.md)

### `infinity`

```
from infinity.common import ConflictType, InfinityException
from infinity import index
```

[↑ Back to docs](common_data_py_docs.md)

### `int`

```
types = [
    "integer", "tinyint", "smallint", "bigint", "hugeint", "float",
    "double", "varchar", "boolean"
```

[↑ Back to docs](common_data_py_docs.md)

### `int16`

```
    "int8":"tinyint",
    "int16":"smallint",
    "int32":"integer",
```

[↑ Back to docs](common_data_py_docs.md)

### `int32`

```
    "int16":"smallint",
    "int32":"integer",
    "integer":"integer",
```

[↑ Back to docs](common_data_py_docs.md)

### `int32_t`

```
'''
enum class LiteralType : int32_t {
    kBoolean,
```

[↑ Back to docs](common_data_py_docs.md)

### `int64`

```
    "integer":"integer",
    "int64":"bigint", # hugeint unsupport
    "float16":"float16",
```

[↑ Back to docs](common_data_py_docs.md)

### `int8`

```
    "int":"integer",
    "uint8":"uint8",
    "int8":"tinyint",
```

[↑ Back to docs](common_data_py_docs.md)

### `integer`

```
types = [
    "integer", "tinyint", "smallint", "bigint", "hugeint", "float",
    "double", "varchar", "boolean"
```

[↑ Back to docs](common_data_py_docs.md)

### `is_bool`

```

def is_bool(str):
    return str.lower() == "true" or str.lower() == "false"
```

[↑ Back to docs](common_data_py_docs.md)

### `is_float`

```

def is_float(str):
    try:
```

[↑ Back to docs](common_data_py_docs.md)

### `is_list`

```

def is_list(str):
    try:
```

[↑ Back to docs](common_data_py_docs.md)

### `isinstance`

```
        result = ast.literal_eval(str)
        return isinstance(result, list)
    except:
```

[↑ Back to docs](common_data_py_docs.md)


## J

### `json`

```
baseHeader = {
    'accept': 'application/json',
    'content-type': 'application/json',
```

[↑ Back to docs](common_data_py_docs.md)


## L

### `LiteralType`

```
'''
enum class LiteralType : int32_t {
    kBoolean,
```

[↑ Back to docs](common_data_py_docs.md)

### `list`

```

def is_list(str):
    try:
```

[↑ Back to docs](common_data_py_docs.md)

### `literal_eval`

```
    try:
        result = ast.literal_eval(str)
        return isinstance(result, list)
```

[↑ Back to docs](common_data_py_docs.md)

### `literaltype`

```
'''
class literaltype(Enum):
    kBoolean = 0
```

[↑ Back to docs](common_data_py_docs.md)

### `localhost`

```

default_url = "http://localhost:23820/"

```

[↑ Back to docs](common_data_py_docs.md)

### `lower`

```
def type_to_dtype(type):
    match type.lower():
        case "bool":
```

[↑ Back to docs](common_data_py_docs.md)


## M

### `match`

```
def type_to_dtype(type):
    match type.lower():
        case "bool":
```

[↑ Back to docs](common_data_py_docs.md)


## N

### `name`

```
        {
            "name":
                {
```

[↑ Back to docs](common_data_py_docs.md)

### `not`

```
    "create_option": "ignore_if_exists",
    "drop_option": "ignore_if_not_exists",
    "fields": {},
```

[↑ Back to docs](common_data_py_docs.md)

### `null`

```
                    "type": "varchar",
                    "constraints": ["not null"]
                },
```

[↑ Back to docs](common_data_py_docs.md)

### `numpy`

```
from infinity import index
from numpy import dtype
import ast
```

[↑ Back to docs](common_data_py_docs.md)


## O

### `object`

```
        case _:
            return object

```

[↑ Back to docs](common_data_py_docs.md)


## P

### `properties`

```
    "fields": {},
    "properties": {}
}
```

[↑ Back to docs](common_data_py_docs.md)


## R

### `Replace`

```
    ConflictType.Error: 'error',
    ConflictType.Replace: "replace_if_exists"
}
```

[↑ Back to docs](common_data_py_docs.md)

### `replace_if_exists`

```
    ConflictType.Error: 'error',
    ConflictType.Replace: "replace_if_exists"
}
```

[↑ Back to docs](common_data_py_docs.md)

### `result`

```
    try:
        result = ast.literal_eval(str)
        return isinstance(result, list)
```

[↑ Back to docs](common_data_py_docs.md)

### `return`

```
        case "bool":
            return dtype('bool')
        case "boolean":
```

[↑ Back to docs](common_data_py_docs.md)


## S

### `Secondary`

```
    index.IndexType.FullText:"FULLTEXT",
    index.IndexType.Secondary:"Secondary",
    index.IndexType.BMP:"BMP",
```

[↑ Back to docs](common_data_py_docs.md)

### `score`

```

unsupport_output = ["_similarity", "_row_id", "_score", "_distance"]

```

[↑ Back to docs](common_data_py_docs.md)

### `smallint`

```
types = [
    "integer", "tinyint", "smallint", "bigint", "hugeint", "float",
    "double", "varchar", "boolean"
```

[↑ Back to docs](common_data_py_docs.md)

### `str`

```
        case "varchar":
            return dtype('str')
        case _:
```

[↑ Back to docs](common_data_py_docs.md)


## T

### `True`

```
        float(str)
        return True
    except:
```

[↑ Back to docs](common_data_py_docs.md)

### `tinyint`

```
types = [
    "integer", "tinyint", "smallint", "bigint", "hugeint", "float",
    "double", "varchar", "boolean"
```

[↑ Back to docs](common_data_py_docs.md)

### `true`

```
def is_bool(str):
    return str.lower() == "true" or str.lower() == "false"

```

[↑ Back to docs](common_data_py_docs.md)

### `try`

```
def is_float(str):
    try:
        float(str)
```

[↑ Back to docs](common_data_py_docs.md)

### `type`

```
from infinity import index
from numpy import dtype
import ast
```

[↑ Back to docs](common_data_py_docs.md)

### `type_to_dtype`

```

def type_to_dtype(type):
    match type.lower():
```

[↑ Back to docs](common_data_py_docs.md)

### `type_to_literaltype`

```

type_to_literaltype = {
    "boolean" : literaltype.kBoolean.value,
```

[↑ Back to docs](common_data_py_docs.md)

### `type_to_vector_literaltype`

```

type_to_vector_literaltype = {
    "integer": literaltype.kIntegerArray.value,
```

[↑ Back to docs](common_data_py_docs.md)

### `type_transfrom`

```

type_transfrom = {
    "int":"integer",
```

[↑ Back to docs](common_data_py_docs.md)

### `types`

```

types = [
    "integer", "tinyint", "smallint", "bigint", "hugeint", "float",
```

[↑ Back to docs](common_data_py_docs.md)


## U

### `uint8`

```
    "int":"integer",
    "uint8":"uint8",
    "int8":"tinyint",
```

[↑ Back to docs](common_data_py_docs.md)

### `unsupport`

```

unsupport_output = ["_similarity", "_row_id", "_score", "_distance"]

```

[↑ Back to docs](common_data_py_docs.md)

### `unsupport_output`

```

unsupport_output = ["_similarity", "_row_id", "_score", "_distance"]

```

[↑ Back to docs](common_data_py_docs.md)


## V

### `value`

```
type_to_literaltype = {
    "boolean" : literaltype.kBoolean.value,
    "tinyint" : literaltype.kInteger.value,
```

[↑ Back to docs](common_data_py_docs.md)

### `varchar`

```
    "integer", "tinyint", "smallint", "bigint", "hugeint", "float",
    "double", "varchar", "boolean"
]
```

[↑ Back to docs](common_data_py_docs.md)


## _

### `_distance`

```

unsupport_output = ["_similarity", "_row_id", "_score", "_distance"]

```

[↑ Back to docs](common_data_py_docs.md)

### `_row_id`

```

unsupport_output = ["_similarity", "_row_id", "_score", "_distance"]

```

[↑ Back to docs](common_data_py_docs.md)

### `_score`

```

unsupport_output = ["_similarity", "_row_id", "_score", "_distance"]

```

[↑ Back to docs](common_data_py_docs.md)

### `_similarity`

```

unsupport_output = ["_similarity", "_row_id", "_score", "_distance"]

```

[↑ Back to docs](common_data_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
