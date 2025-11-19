# Keywords Index: common_data.py

**Source:** `python/test_pysdk/common/common_data.py`
**Total Keywords:** 171

---


## A

### `Analyze`

```
        return "fragment"
    elif ExplainType == ExplainType.Analyze:
        return "analyze"
```

[↑ Back to docs](common_data_py_docs.md)

### `Ast`

```
def  ExplainType_transfrom(ExplainType):
    if ExplainType == ExplainType.Ast:
        return "ast"
```

[↑ Back to docs](common_data_py_docs.md)

### `abspath`

```
import sys
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](common_data_py_docs.md)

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

### `analyze`

```
    elif ExplainType == ExplainType.Analyze:
        return "analyze"
    else:
```

[↑ Back to docs](common_data_py_docs.md)

### `and`

```
parent_dir = os.path.dirname(current_dir)
grandparent_dir = os.path.dirname(parent_dir)
python_dir = grandparent_dir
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

### `avg`

```
    "sqrt", "round", "ceil", "floor", "filter_text", "filter_fulltext", "or", "and", "not", "char_length",
    "sum", "min", "max", "count", "avg"
]
```

[↑ Back to docs](common_data_py_docs.md)


## B

### `BMP`

```
    5:"EMVB",
    6:"BMP",
}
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

### `bool_functions`

```

bool_functions = [
    "filter_text", "filter_fulltext", "or", "and", "not"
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
import infinity.index as index
```

[↑ Back to docs](common_data_py_docs.md)

### `case`

```
    match type.lower():
        case "bool":
            return dtype('bool')
```

[↑ Back to docs](common_data_py_docs.md)

### `ceil`

```
functions = [
    "sqrt", "round", "ceil", "floor", "filter_text", "filter_fulltext", "or", "and", "not", "char_length",
    "sum", "min", "max", "cou...
```

[↑ Back to docs](common_data_py_docs.md)

### `char_length`

```
functions = [
    "sqrt", "round", "ceil", "floor", "filter_text", "filter_fulltext", "or", "and", "not", "char_length",
    "sum", "min", "max", "cou...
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
import infinity.index as index
```

[↑ Back to docs](common_data_py_docs.md)

### `common_index`

```
from infinity.table import ExplainType
from . import common_index
import re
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

### `count`

```
    "sqrt", "round", "ceil", "floor", "filter_text", "filter_fulltext", "or", "and", "not", "char_length",
    "sum", "min", "max", "count", "avg"
]
```

[↑ Back to docs](common_data_py_docs.md)

### `create_option`

```
baseData = {
    "create_option": "ignore_if_exists",
    "drop_option": "ignore_if_not_exists",
```

[↑ Back to docs](common_data_py_docs.md)

### `current_dir`

```
import sys
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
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

### `dirname`

```
import sys
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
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
import infinity.index as index
from numpy import dtype
import ast
```

[↑ Back to docs](common_data_py_docs.md)


## E

### `EMVB`

```
    4:"SECONDARY",
    5:"EMVB",
    6:"BMP",
```

[↑ Back to docs](common_data_py_docs.md)

### `Enum`

```
import ast
from enum import Enum
from infinity.table import ExplainType
```

[↑ Back to docs](common_data_py_docs.md)

### `Error`

```
    ConflictType.Ignore: "ignore_if_exists",
    ConflictType.Error: 'error',
    ConflictType.Replace: "replace_if_exists"
```

[↑ Back to docs](common_data_py_docs.md)

### `ExplainType`

```
from enum import Enum
from infinity.table import ExplainType
from . import common_index
```

[↑ Back to docs](common_data_py_docs.md)

### `ExplainType_transfrom`

```

def  ExplainType_transfrom(ExplainType):
    if ExplainType == ExplainType.Ast:
```

[↑ Back to docs](common_data_py_docs.md)

### `elif`

```
        return dtype('float64')
    elif function_name == "round" or function_name == "ceil" or function_name == "floor":
        if(param_type == dty...
```

[↑ Back to docs](common_data_py_docs.md)

### `else`

```
            return param_type
        else:
            return dtype('float64')
```

[↑ Back to docs](common_data_py_docs.md)

### `enum`

```
import ast
from enum import Enum
from infinity.table import ExplainType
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

### `eval`

```
    try:
        result = ast.literal_eval(str)
        return isinstance(result, list)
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
    2:"HNSW",
    3:"FULLTEXT",
    4:"SECONDARY",
```

[↑ Back to docs](common_data_py_docs.md)

### `False`

```
    except:
        return False

```

[↑ Back to docs](common_data_py_docs.md)

### `Fragment`

```
        return "pipeline"
    elif ExplainType == ExplainType.Fragment:
        return "fragment"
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

### `filter_fulltext`

```
functions = [
    "sqrt", "round", "ceil", "floor", "filter_text", "filter_fulltext", "or", "and", "not", "char_length",
    "sum", "min", "max", "cou...
```

[↑ Back to docs](common_data_py_docs.md)

### `filter_text`

```
functions = [
    "sqrt", "round", "ceil", "floor", "filter_text", "filter_fulltext", "or", "and", "not", "char_length",
    "sum", "min", "max", "cou...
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
    if function_name == "sqrt":
        return dtype('float64')
    elif function_name == "round" or function_name == "ceil" or function_name == "floo...
```

[↑ Back to docs](common_data_py_docs.md)

### `floor`

```
functions = [
    "sqrt", "round", "ceil", "floor", "filter_text", "filter_fulltext", "or", "and", "not", "char_length",
    "sum", "min", "max", "cou...
```

[↑ Back to docs](common_data_py_docs.md)

### `for`

```
    pairs = tmp.split(",")
    for pair in pairs:
        t = pair.split(":")
```

[↑ Back to docs](common_data_py_docs.md)

### `fragment`

```
    elif ExplainType == ExplainType.Fragment:
        return "fragment"
    elif ExplainType == ExplainType.Analyze:
```

[↑ Back to docs](common_data_py_docs.md)

### `from`

```

from infinity.common import ConflictType, InfinityException
import infinity.index as index
```

[↑ Back to docs](common_data_py_docs.md)

### `function_name`

```

def function_return_type(function_name, param_type) :
    if function_name == "sqrt":
```

[↑ Back to docs](common_data_py_docs.md)

### `function_return_type`

```

def function_return_type(function_name, param_type) :
    if function_name == "sqrt":
```

[↑ Back to docs](common_data_py_docs.md)

### `functions`

```

functions = [
    "sqrt", "round", "ceil", "floor", "filter_text", "filter_fulltext", "or", "and", "not", "char_length",
```

[↑ Back to docs](common_data_py_docs.md)


## G

### `grandparent_dir`

```
parent_dir = os.path.dirname(current_dir)
grandparent_dir = os.path.dirname(parent_dir)
python_dir = grandparent_dir
```

[↑ Back to docs](common_data_py_docs.md)


## H

### `HNSW`

```
    1:"IVF",
    2:"HNSW",
    3:"FULLTEXT",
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
    1:"IVF",
    2:"HNSW",
```

[↑ Back to docs](common_data_py_docs.md)

### `Ignore`

```
baseCreateOptions = {
    ConflictType.Ignore: "ignore_if_exists",
    ConflictType.Error: 'error',
```

[↑ Back to docs](common_data_py_docs.md)

### `InfinityException`

```

from infinity.common import ConflictType, InfinityException
import infinity.index as index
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
import os
import sys
```

[↑ Back to docs](common_data_py_docs.md)

### `index`

```
from infinity.common import ConflictType, InfinityException
import infinity.index as index
from numpy import dtype
```

[↑ Back to docs](common_data_py_docs.md)

### `index_type_transfrom`

```

index_type_transfrom = {
    1:"IVF",
```

[↑ Back to docs](common_data_py_docs.md)

### `infinity`

```

from infinity.common import ConflictType, InfinityException
import infinity.index as index
```

[↑ Back to docs](common_data_py_docs.md)

### `int`

```
python_dir = grandparent_dir
print(python_dir)
if python_dir in sys.path:
```

[↑ Back to docs](common_data_py_docs.md)

### `int16`

```
    elif function_name == "round" or function_name == "ceil" or function_name == "floor":
        if(param_type == dtype('int8') or param_type == dtyp...
```

[↑ Back to docs](common_data_py_docs.md)

### `int32`

```
    elif function_name == "round" or function_name == "ceil" or function_name == "floor":
        if(param_type == dtype('int8') or param_type == dtyp...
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
    elif function_name == "round" or function_name == "ceil" or function_name == "floor":
        if(param_type == dtype('int8') or param_type == dtyp...
```

[↑ Back to docs](common_data_py_docs.md)

### `int8`

```
    elif function_name == "round" or function_name == "ceil" or function_name == "floor":
        if(param_type == dtype('int8') or param_type == dtyp...
```

[↑ Back to docs](common_data_py_docs.md)

### `integer`

```
types = [
    "integer", "tinyint", "smallint", "bigint", "hugeint", "float",
    "double", "varchar", "boolean"
```

[↑ Back to docs](common_data_py_docs.md)

### `invalid`

```
    else:
        return "invalid"

```

[↑ Back to docs](common_data_py_docs.md)

### `is_bool`

```

def is_bool(str):
    return str.lower() == "true" or str.lower() == "false"
```

[↑ Back to docs](common_data_py_docs.md)

### `is_date`

```

def is_date(str_input):
    if re.match(r"^\b\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])\b$", str_input):
```

[↑ Back to docs](common_data_py_docs.md)

### `is_datetime`

```

def is_datetime(str_input):
    if re.match(r"^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01]) ([01]\d|2[0-3]):[0-5]\d:[0-5]\d$", str_input):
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

### `is_sparse`

```

def is_sparse(str_input):
    tmp = str_input.replace("[", "")
```

[↑ Back to docs](common_data_py_docs.md)

### `is_time`

```

def is_time(str_input):
    if re.match(r"^([01]\d|2[0-3]):[0-5]\d:[0-5]\d$", str_input):
```

[↑ Back to docs](common_data_py_docs.md)

### `isdigit`

```
            return False
        if not (t[0].isdigit() or is_float(t[0])):
            return False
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

### `len`

```
functions = [
    "sqrt", "round", "ceil", "floor", "filter_text", "filter_fulltext", "or", "and", "not", "char_length",
    "sum", "min", "max", "cou...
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

### `max`

```
    "sqrt", "round", "ceil", "floor", "filter_text", "filter_fulltext", "or", "and", "not", "char_length",
    "sum", "min", "max", "count", "avg"
]
```

[↑ Back to docs](common_data_py_docs.md)

### `min`

```
    "sqrt", "round", "ceil", "floor", "filter_text", "filter_fulltext", "or", "and", "not", "char_length",
    "sum", "min", "max", "count", "avg"
]
```

[↑ Back to docs](common_data_py_docs.md)


## N

### `name`

```
import sys
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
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
import infinity.index as index
from numpy import dtype
import ast
```

[↑ Back to docs](common_data_py_docs.md)


## O

### `Opt`

```
        return "ast"
    elif ExplainType == ExplainType.UnOpt:
        return "unopt"
```

[↑ Back to docs](common_data_py_docs.md)

### `object`

```
        case _:
            return object

```

[↑ Back to docs](common_data_py_docs.md)

### `opt`

```
baseData = {
    "create_option": "ignore_if_exists",
    "drop_option": "ignore_if_not_exists",
```

[↑ Back to docs](common_data_py_docs.md)


## P

### `Physical`

```
        return "opt"
    elif ExplainType == ExplainType.Physical:
        return "physical"
```

[↑ Back to docs](common_data_py_docs.md)

### `Pipeline`

```
        return "physical"
    elif ExplainType == ExplainType.Pipeline:
        return "pipeline"
```

[↑ Back to docs](common_data_py_docs.md)

### `pair`

```
    tmp = tmp.replace("]", "")
    pairs = tmp.split(",")
    for pair in pairs:
```

[↑ Back to docs](common_data_py_docs.md)

### `pairs`

```
    tmp = tmp.replace("]", "")
    pairs = tmp.split(",")
    for pair in pairs:
```

[↑ Back to docs](common_data_py_docs.md)

### `param_type`

```

def function_return_type(function_name, param_type) :
    if function_name == "sqrt":
```

[↑ Back to docs](common_data_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
grandparent_dir = os.path.dirname(parent_dir)
```

[↑ Back to docs](common_data_py_docs.md)

### `path`

```
import sys
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](common_data_py_docs.md)

### `physical`

```
    elif ExplainType == ExplainType.Physical:
        return "physical"
    elif ExplainType == ExplainType.Pipeline:
```

[↑ Back to docs](common_data_py_docs.md)

### `pipeline`

```
    elif ExplainType == ExplainType.Pipeline:
        return "pipeline"
    elif ExplainType == ExplainType.Fragment:
```

[↑ Back to docs](common_data_py_docs.md)

### `print`

```
python_dir = grandparent_dir
print(python_dir)
if python_dir in sys.path:
```

[↑ Back to docs](common_data_py_docs.md)

### `properties`

```
    "fields": {},
    "properties": {}
}
```

[↑ Back to docs](common_data_py_docs.md)

### `python_dir`

```
grandparent_dir = os.path.dirname(parent_dir)
python_dir = grandparent_dir
print(python_dir)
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

### `remove`

```
if python_dir in sys.path:
    sys.path.remove(python_dir)
print(sys.path)
```

[↑ Back to docs](common_data_py_docs.md)

### `replace`

```
def is_sparse(str_input):
    tmp = str_input.replace("[", "")
    tmp = tmp.replace("]", "")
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

def function_return_type(function_name, param_type) :
    if function_name == "sqrt":
```

[↑ Back to docs](common_data_py_docs.md)

### `round`

```
functions = [
    "sqrt", "round", "ceil", "floor", "filter_text", "filter_fulltext", "or", "and", "not", "char_length",
    "sum", "min", "max", "cou...
```

[↑ Back to docs](common_data_py_docs.md)


## S

### `SECONDARY`

```
    3:"FULLTEXT",
    4:"SECONDARY",
    5:"EMVB",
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

### `sparce_vec`

```
def str2sparse(str_input):
    sparce_vec = {}
    tmp = str_input.replace("[", "")
```

[↑ Back to docs](common_data_py_docs.md)

### `split`

```
    tmp = tmp.replace("]", "")
    pairs = tmp.split(",")
    for pair in pairs:
```

[↑ Back to docs](common_data_py_docs.md)

### `sqrt`

```
functions = [
    "sqrt", "round", "ceil", "floor", "filter_text", "filter_fulltext", "or", "and", "not", "char_length",
    "sum", "min", "max", "cou...
```

[↑ Back to docs](common_data_py_docs.md)

### `str`

```
    elif function_name == "trunc":
        return dtype('str_')
    elif function_name == "char_length":
```

[↑ Back to docs](common_data_py_docs.md)

### `str2sparse`

```

def str2sparse(str_input):
    sparce_vec = {}
```

[↑ Back to docs](common_data_py_docs.md)

### `str_`

```
    elif function_name == "trunc":
        return dtype('str_')
    elif function_name == "char_length":
```

[↑ Back to docs](common_data_py_docs.md)

### `str_input`

```

def is_sparse(str_input):
    tmp = str_input.replace("[", "")
```

[↑ Back to docs](common_data_py_docs.md)

### `sum`

```
    "sqrt", "round", "ceil", "floor", "filter_text", "filter_fulltext", "or", "and", "not", "char_length",
    "sum", "min", "max", "count", "avg"
]
```

[↑ Back to docs](common_data_py_docs.md)

### `sys`

```
import os
import sys
current_dir = os.path.dirname(os.path.abspath(__file__))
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

### `table`

```
from enum import Enum
from infinity.table import ExplainType
from . import common_index
```

[↑ Back to docs](common_data_py_docs.md)

### `tinyint`

```
types = [
    "integer", "tinyint", "smallint", "bigint", "hugeint", "float",
    "double", "varchar", "boolean"
```

[↑ Back to docs](common_data_py_docs.md)

### `tmp`

```
def is_sparse(str_input):
    tmp = str_input.replace("[", "")
    tmp = tmp.replace("]", "")
```

[↑ Back to docs](common_data_py_docs.md)

### `true`

```
def is_bool(str):
    return str.lower() == "true" or str.lower() == "false"

```

[↑ Back to docs](common_data_py_docs.md)

### `trunc`

```
        return dtype('bool')
    elif function_name == "trunc":
        return dtype('str_')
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
import infinity.index as index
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

### `UnOpt`

```
        return "ast"
    elif ExplainType == ExplainType.UnOpt:
        return "unopt"
```

[↑ Back to docs](common_data_py_docs.md)

### `uint8`

```
    "int":"integer",
    "uint8":"uint8",
    "int8":"tinyint",
```

[↑ Back to docs](common_data_py_docs.md)

### `unopt`

```
    elif ExplainType == ExplainType.UnOpt:
        return "unopt"
    elif ExplainType == ExplainType.UnOpt:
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
    "bool" : literaltype.kBoolean.value,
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
