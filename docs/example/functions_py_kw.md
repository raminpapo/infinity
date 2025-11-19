# Keywords Index: functions.py

**Source:** `example/functions.py`
**Total Keywords:** 81

---


## A

### `ABC`

```

res, extra_result = table_obj.output(["*"]).filter("lower('ABC') = c1").to_df()
print(res)
```

[↑ Back to docs](functions_py_docs.md)

### `abc`

```
    [{"c1": 'a', "c2": 'a'}, {"c1": 'b', "c2": 'b'}, {"c1": 'c', "c2": 'c'}, {"c1": 'd', "c2": 'd'},
        {"c1": 'abc', "c2": 'abc'}, {"c1": 'bbc',...
```

[↑ Back to docs](functions_py_docs.md)

### `abcd`

```
        {"c1": 'abc', "c2": 'abc'}, {"c1": 'bbc', "c2": 'bbc'}, {"c1": 'cbc', "c2": 'cbc'}, {"c1": 'dbc', "c2": 'dbc'},
        {"c1": 'abcd', "c2": '...
```

[↑ Back to docs](functions_py_docs.md)

### `abspath`

```
from infinity.common import ConflictType, SortType
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](functions_py_docs.md)

### `and`

```
import os
import pandas as pd
import infinity
```

[↑ Back to docs](functions_py_docs.md)


## B

### `bbc`

```
    [{"c1": 'a', "c2": 'a'}, {"c1": 'b', "c2": 'b'}, {"c1": 'c', "c2": 'c'}, {"c1": 'd', "c2": 'd'},
        {"c1": 'abc', "c2": 'abc'}, {"c1": 'bbc',...
```

[↑ Back to docs](functions_py_docs.md)


## C

### `COM`

```
#function upper and lower
res, extra_result = table_obj.output(["*", "upper(c1)"]).filter("upper(c1) = 'TEST@GMAIL.COM'").to_df()
print(res)
```

[↑ Back to docs](functions_py_docs.md)

### `ConflictType`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType
current_dir = os.path.dirname(os.path.abspath(__file__))
```

[↑ Back to docs](functions_py_docs.md)

### `cbc`

```
    [{"c1": 'a', "c2": 'a'}, {"c1": 'b', "c2": 'b'}, {"c1": 'c', "c2": 'c'}, {"c1": 'd', "c2": 'd'},
        {"c1": 'abc', "c2": 'abc'}, {"c1": 'bbc',...
```

[↑ Back to docs](functions_py_docs.md)

### `ceil`

```

#function ceiling
res, extra_result = table_obj.output(["*", "ceil(c1)", "ceil(c2)"]).to_df()
```

[↑ Back to docs](functions_py_docs.md)

### `ceiling`

```

#function ceiling
res, extra_result = table_obj.output(["*", "ceil(c1)", "ceil(c2)"]).to_df()
```

[↑ Back to docs](functions_py_docs.md)

### `char_length`

```

#function char_length
res, extra_result = table_obj.output(["*", "char_length(c1)"]).filter("char_length(c1) = 1").to_df()
```

[↑ Back to docs](functions_py_docs.md)

### `char_position`

```

#function char_position
res, extra_result = table_obj.output(["*", "char_position(c1, 'bc')"]).filter("char_position(c1, c1) <> 0").to_df()
```

[↑ Back to docs](functions_py_docs.md)

### `com`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType
current_dir = os.path.dirname(os.path.abspath(__file__))
```

[↑ Back to docs](functions_py_docs.md)

### `common`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType
current_dir = os.path.dirname(os.path.abspath(__file__))
```

[↑ Back to docs](functions_py_docs.md)

### `connect`

```

infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](functions_py_docs.md)

### `constraints`

```
db_obj.create_table("function_example",
                    {"c1": {"type": "varchar", "constraints": ["primary key", "not null"]},
                  ...
```

[↑ Back to docs](functions_py_docs.md)

### `create_table`

```
db_obj.drop_table("function_example", ConflictType.Ignore)
db_obj.create_table("function_example",
                    {"c1": {"type": "varchar", "con...
```

[↑ Back to docs](functions_py_docs.md)

### `current_dir`

```
from infinity.common import ConflictType, SortType
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](functions_py_docs.md)


## D

### `db_obj`

```
infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
db_obj = infinity_obj.get_database("default_db")
db_obj.drop_table...
```

[↑ Back to docs](functions_py_docs.md)

### `dbc`

```
    [{"c1": 'a', "c2": 'a'}, {"c1": 'b', "c2": 'b'}, {"c1": 'c', "c2": 'c'}, {"c1": 'd', "c2": 'd'},
        {"c1": 'abc', "c2": 'abc'}, {"c1": 'bbc',...
```

[↑ Back to docs](functions_py_docs.md)

### `default_db`

```
infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
db_obj = infinity_obj.get_database("default_db")
db_obj.drop_table...
```

[↑ Back to docs](functions_py_docs.md)

### `dirname`

```
from infinity.common import ConflictType, SortType
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](functions_py_docs.md)

### `disconnect`

```

infinity_obj.disconnect()
```

[↑ Back to docs](functions_py_docs.md)

### `double`

```
                    {"c1": {"type": "integer"},
                        "c2": {"type": "double"}}, ConflictType.Error)
table_obj = db_obj.get_table("f...
```

[↑ Back to docs](functions_py_docs.md)

### `drop_table`

```
db_obj = infinity_obj.get_database("default_db")
db_obj.drop_table("function_example", ConflictType.Ignore)
db_obj.create_table("function_example",
```

[↑ Back to docs](functions_py_docs.md)

### `dtype`

```
import infinity.index as index
from numpy import dtype
from infinity.errors import ErrorCode
```

[↑ Back to docs](functions_py_docs.md)


## E

### `Error`

```
from numpy import dtype
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType
```

[↑ Back to docs](functions_py_docs.md)

### `ErrorCode`

```
from numpy import dtype
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType
```

[↑ Back to docs](functions_py_docs.md)

### `email`

```
        {"c1": 'abcd', "c2": 'abc'}, 
        {"c1": 'test@gmail.com', "c2": 'email'}, {"c1": 'test@hotmail.com', "c2": 'email'},
        {"c1": ' abc...
```

[↑ Back to docs](functions_py_docs.md)

### `errors`

```
from numpy import dtype
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType
```

[↑ Back to docs](functions_py_docs.md)

### `extra_result`

```
#function char_length
res, extra_result = table_obj.output(["*", "char_length(c1)"]).filter("char_length(c1) = 1").to_df()
print(res)
```

[↑ Back to docs](functions_py_docs.md)


## F

### `filter`

```
#function char_length
res, extra_result = table_obj.output(["*", "char_length(c1)"]).filter("char_length(c1) = 1").to_df()
print(res)
```

[↑ Back to docs](functions_py_docs.md)

### `floor`

```

#function floor
res, extra_result = table_obj.output(["*", "floor(c1)", "floor(c2)"]).to_df()
```

[↑ Back to docs](functions_py_docs.md)

### `from`

```
import infinity.index as index
from numpy import dtype
from infinity.errors import ErrorCode
```

[↑ Back to docs](functions_py_docs.md)

### `function`

```
db_obj = infinity_obj.get_database("default_db")
db_obj.drop_table("function_example", ConflictType.Ignore)
db_obj.create_table("function_example",
```

[↑ Back to docs](functions_py_docs.md)

### `function_example`

```
db_obj = infinity_obj.get_database("default_db")
db_obj.drop_table("function_example", ConflictType.Ignore)
db_obj.create_table("function_example",
```

[↑ Back to docs](functions_py_docs.md)

### `functions`

```

# varchar functions

```

[↑ Back to docs](functions_py_docs.md)


## G

### `GMAIL`

```
#function upper and lower
res, extra_result = table_obj.output(["*", "upper(c1)"]).filter("upper(c1) = 'TEST@GMAIL.COM'").to_df()
print(res)
```

[↑ Back to docs](functions_py_docs.md)

### `get_database`

```
infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
db_obj = infinity_obj.get_database("default_db")
db_obj.drop_table...
```

[↑ Back to docs](functions_py_docs.md)

### `get_table`

```
                        "c2": {"type": "varchar", "constraints": ["not null"]}}, ConflictType.Error)
table_obj = db_obj.get_table("function_example")
...
```

[↑ Back to docs](functions_py_docs.md)

### `gmail`

```
        {"c1": 'abcd', "c2": 'abc'}, 
        {"c1": 'test@gmail.com', "c2": 'email'}, {"c1": 'test@hotmail.com', "c2": 'email'},
        {"c1": ' abc...
```

[↑ Back to docs](functions_py_docs.md)


## H

### `hotmail`

```
        {"c1": 'abcd', "c2": 'abc'}, 
        {"c1": 'test@gmail.com', "c2": 'email'}, {"c1": 'test@hotmail.com', "c2": 'email'},
        {"c1": ' abc...
```

[↑ Back to docs](functions_py_docs.md)


## I

### `Ignore`

```
db_obj = infinity_obj.get_database("default_db")
db_obj.drop_table("function_example", ConflictType.Ignore)
db_obj.create_table("function_example",
```

[↑ Back to docs](functions_py_docs.md)

### `import`

```
import os
import pandas as pd
```

[↑ Back to docs](functions_py_docs.md)

### `index`

```
import infinity
import infinity.index as index
from numpy import dtype
```

[↑ Back to docs](functions_py_docs.md)

### `infinity`

```
import pandas as pd
import infinity
import infinity.index as index
```

[↑ Back to docs](functions_py_docs.md)

### `infinity_obj`

```

infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](functions_py_docs.md)

### `insert`

```
table_obj = db_obj.get_table("function_example")
table_obj.insert(
    [{"c1": 'a', "c2": 'a'}, {"c1": 'b', "c2": 'b'}, {"c1": 'c', "c2": 'c'}, {"c1":...
```

[↑ Back to docs](functions_py_docs.md)

### `integer`

```
db_obj.create_table("function_example",
                    {"c1": {"type": "integer"},
                        "c2": {"type": "double"}}, ConflictTyp...
```

[↑ Back to docs](functions_py_docs.md)


## K

### `key`

```
db_obj.create_table("function_example",
                    {"c1": {"type": "varchar", "constraints": ["primary key", "not null"]},
                  ...
```

[↑ Back to docs](functions_py_docs.md)


## L

### `ln`

```

#function ln
res, extra_result = table_obj.output(["*", "ln(c1)", "ln(c2)"]).to_df()
```

[↑ Back to docs](functions_py_docs.md)

### `lower`

```

#function upper and lower
res, extra_result = table_obj.output(["*", "upper(c1)"]).filter("upper(c1) = 'TEST@GMAIL.COM'").to_df()
```

[↑ Back to docs](functions_py_docs.md)

### `ltrim`

```

#function ltrim, rtrim, trim
res, extra_result = table_obj.output(["*", "ltrim(c1)"]).filter("ltrim(c1) = 'abc'").to_df()
```

[↑ Back to docs](functions_py_docs.md)


## M

### `math`

```

# math functions
db_obj.drop_table("function_example", ConflictType.Ignore)
```

[↑ Back to docs](functions_py_docs.md)


## N

### `NetworkAddress`

```

infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](functions_py_docs.md)

### `None`

```
print(res)
if extra_result is not None:
    print(extra_result)
```

[↑ Back to docs](functions_py_docs.md)

### `not`

```
db_obj.create_table("function_example",
                    {"c1": {"type": "varchar", "constraints": ["primary key", "not null"]},
                  ...
```

[↑ Back to docs](functions_py_docs.md)

### `null`

```
db_obj.create_table("function_example",
                    {"c1": {"type": "varchar", "constraints": ["primary key", "not null"]},
                  ...
```

[↑ Back to docs](functions_py_docs.md)

### `numpy`

```
import infinity.index as index
from numpy import dtype
from infinity.errors import ErrorCode
```

[↑ Back to docs](functions_py_docs.md)


## O

### `output`

```
#function char_length
res, extra_result = table_obj.output(["*", "char_length(c1)"]).filter("char_length(c1) = 1").to_df()
print(res)
```

[↑ Back to docs](functions_py_docs.md)


## P

### `pandas`

```
import os
import pandas as pd
import infinity
```

[↑ Back to docs](functions_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)

```

[↑ Back to docs](functions_py_docs.md)

### `path`

```
from infinity.common import ConflictType, SortType
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](functions_py_docs.md)

### `primary`

```
db_obj.create_table("function_example",
                    {"c1": {"type": "varchar", "constraints": ["primary key", "not null"]},
                  ...
```

[↑ Back to docs](functions_py_docs.md)

### `print`

```
res, extra_result = table_obj.output(["*", "char_length(c1)"]).filter("char_length(c1) = 1").to_df()
print(res)
if extra_result is not None:
```

[↑ Back to docs](functions_py_docs.md)


## R

### `regex`

```

#function regex
res, extra_result = table_obj.output(["*", "regex(c1, 'bc')"]).filter("regex(c1, 'bc')").to_df()
```

[↑ Back to docs](functions_py_docs.md)

### `res`

```

infinity_obj = infinity.connect(infinity.common.NetworkAddress("127.0.0.1", 23817))
db_obj = infinity_obj.get_database("default_db")
```

[↑ Back to docs](functions_py_docs.md)

### `round`

```

#function round
res, extra_result = table_obj.output(["*", "round(c1)", "round(c2)"]).to_df()
```

[↑ Back to docs](functions_py_docs.md)

### `rtrim`

```

#function ltrim, rtrim, trim
res, extra_result = table_obj.output(["*", "ltrim(c1)"]).filter("ltrim(c1) = 'abc'").to_df()
```

[↑ Back to docs](functions_py_docs.md)


## S

### `SortType`

```
from infinity.errors import ErrorCode
from infinity.common import ConflictType, SortType
current_dir = os.path.dirname(os.path.abspath(__file__))
```

[↑ Back to docs](functions_py_docs.md)

### `sqrt`

```

#function sqrt
res, extra_result = table_obj.output(["*", "sqrt(c1)", "sqrt(c2)"]).to_df()
```

[↑ Back to docs](functions_py_docs.md)

### `substring`

```

#function substring
res, extra_result = table_obj.output(["*", "substring(c1, 0, 2)"]).filter("substring(c1, 0, 2) = 'ab'").to_df()
```

[↑ Back to docs](functions_py_docs.md)


## T

### `TEST`

```
#function upper and lower
res, extra_result = table_obj.output(["*", "upper(c1)"]).filter("upper(c1) = 'TEST@GMAIL.COM'").to_df()
print(res)
```

[↑ Back to docs](functions_py_docs.md)

### `table_obj`

```
                        "c2": {"type": "varchar", "constraints": ["not null"]}}, ConflictType.Error)
table_obj = db_obj.get_table("function_example")
...
```

[↑ Back to docs](functions_py_docs.md)

### `test`

```
        {"c1": 'abcd', "c2": 'abc'}, 
        {"c1": 'test@gmail.com', "c2": 'email'}, {"c1": 'test@hotmail.com', "c2": 'email'},
        {"c1": ' abc...
```

[↑ Back to docs](functions_py_docs.md)

### `to_df`

```
#function char_length
res, extra_result = table_obj.output(["*", "char_length(c1)"]).filter("char_length(c1) = 1").to_df()
print(res)
```

[↑ Back to docs](functions_py_docs.md)

### `trim`

```

#function ltrim, rtrim, trim
res, extra_result = table_obj.output(["*", "ltrim(c1)"]).filter("ltrim(c1) = 'abc'").to_df()
```

[↑ Back to docs](functions_py_docs.md)

### `type`

```
import infinity.index as index
from numpy import dtype
from infinity.errors import ErrorCode
```

[↑ Back to docs](functions_py_docs.md)


## U

### `upper`

```

#function upper and lower
res, extra_result = table_obj.output(["*", "upper(c1)"]).filter("upper(c1) = 'TEST@GMAIL.COM'").to_df()
```

[↑ Back to docs](functions_py_docs.md)


## V

### `varchar`

```
db_obj.create_table("function_example",
                    {"c1": {"type": "varchar", "constraints": ["primary key", "not null"]},
                  ...
```

[↑ Back to docs](functions_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
