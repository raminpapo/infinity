# Keywords Index: test_explain.py

**Source:** `python/test_pysdk/test_explain.py`
**Total Keywords:** 74

---


## A

### `Analyze`

```
        """
            # Analyze = 1
            # Ast = 2
```

[↑ Back to docs](test_explain_py_docs.md)

### `Ast`

```
            # Analyze = 1
            # Ast = 2
            # UnOpt = 3
```

[↑ Back to docs](test_explain_py_docs.md)

### `abspath`

```
import pytest
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_explain_py_docs.md)

### `assert`

```
            self.infinity_obj = infinity.connect(self.uri)
        assert self.infinity_obj

```

[↑ Back to docs](test_explain_py_docs.md)

### `autouse`

```
class TestInfinity:
    @pytest.fixture(autouse=True)
    def setup(self, http):
```

[↑ Back to docs](test_explain_py_docs.md)


## C

### `Config`

```

        with pl.Config(fmt_str_lengths=1000):
            res = table.output(["*"]).explain()
```

[↑ Back to docs](test_explain_py_docs.md)

### `ConflictType`

```
from infinity.table import ExplainType
from infinity.common import ConflictType
import polars as pl
```

[↑ Back to docs](test_explain_py_docs.md)

### `class`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    @pytest.fixture(autouse=True)
```

[↑ Back to docs](test_explain_py_docs.md)

### `common`

```
import os
from common import common_values
import infinity
```

[↑ Back to docs](test_explain_py_docs.md)

### `common_values`

```
import os
from common import common_values
import infinity
```

[↑ Back to docs](test_explain_py_docs.md)

### `connect`

```
            self.uri = common_values.TEST_LOCAL_HOST
            self.infinity_obj = infinity.connect(self.uri)
        assert self.infinity_obj
```

[↑ Back to docs](test_explain_py_docs.md)

### `constraints`

```
        table = db_obj.create_table("test_explain_default"+suffix, {
            "c1": {"type": "varchar", "constraints": ["primary key"]}, "c2": {"ty...
```

[↑ Back to docs](test_explain_py_docs.md)

### `create_table`

```
        db_obj.drop_table("test_explain_default"+suffix, ConflictType.Ignore)
        table = db_obj.create_table("test_explain_default"+suffix, {
   ...
```

[↑ Back to docs](test_explain_py_docs.md)

### `current_dir`

```
import pytest
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_explain_py_docs.md)


## D

### `db_obj`

```
        """
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_explain_default"+suffix, ConflictType.Ignore...
```

[↑ Back to docs](test_explain_py_docs.md)

### `def`

```
    @pytest.fixture(autouse=True)
    def setup(self, http):
        if http:
```

[↑ Back to docs](test_explain_py_docs.md)

### `default_db`

```
        """
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_explain_default"+suffix, ConflictType.Ignore...
```

[↑ Back to docs](test_explain_py_docs.md)

### `dirname`

```
import pytest
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_explain_py_docs.md)

### `disconnect`

```
    def teardown(self):
        res = self.infinity_obj.disconnect()
        assert res.error_code == ErrorCode.OK
```

[↑ Back to docs](test_explain_py_docs.md)

### `drop_table`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_explain_default"+suffix, ConflictType.Ignore)
        ta...
```

[↑ Back to docs](test_explain_py_docs.md)


## E

### `Error`

```
import infinity
from infinity.errors import ErrorCode
from infinity.table import ExplainType
```

[↑ Back to docs](test_explain_py_docs.md)

### `ErrorCode`

```
import infinity
from infinity.errors import ErrorCode
from infinity.table import ExplainType
```

[↑ Back to docs](test_explain_py_docs.md)

### `ExplainType`

```
from infinity.errors import ErrorCode
from infinity.table import ExplainType
from infinity.common import ConflictType
```

[↑ Back to docs](test_explain_py_docs.md)

### `else`

```
           self.infinity_obj = infinity_http()
        else:
            self.uri = common_values.TEST_LOCAL_HOST
```

[↑ Back to docs](test_explain_py_docs.md)

### `error_code`

```
        res = self.infinity_obj.disconnect()
        assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](test_explain_py_docs.md)

### `errors`

```
import infinity
from infinity.errors import ErrorCode
from infinity.table import ExplainType
```

[↑ Back to docs](test_explain_py_docs.md)

### `explain`

```

    def test_explain(self, suffix):
        """
```

[↑ Back to docs](test_explain_py_docs.md)


## F

### `Fragment`

```
            # Pipeline = 6
            # Fragment = 7
        """
```

[↑ Back to docs](test_explain_py_docs.md)

### `fixture`

```

@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_explain_py_docs.md)

### `float`

```
        table = db_obj.create_table("test_explain_default"+suffix, {
            "c1": {"type": "varchar", "constraints": ["primary key"]}, "c2": {"ty...
```

[↑ Back to docs](test_explain_py_docs.md)

### `fmt_str_lengths`

```

        with pl.Config(fmt_str_lengths=1000):
            res = table.output(["*"]).explain()
```

[↑ Back to docs](test_explain_py_docs.md)

### `from`

```
import os
from common import common_values
import infinity
```

[↑ Back to docs](test_explain_py_docs.md)


## G

### `get_database`

```
        """
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_explain_default"+suffix, ConflictType.Ignore...
```

[↑ Back to docs](test_explain_py_docs.md)


## H

### `hello`

```

        table.insert({"c1": "hello", "c2": 1.0})
        table.insert({"c1": "world", "c2": 2.0})
```

[↑ Back to docs](test_explain_py_docs.md)

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_explain_py_docs.md)


## I

### `Ignore`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_explain_default"+suffix, ConflictType.Ignore)
        ta...
```

[↑ Back to docs](test_explain_py_docs.md)

### `import`

```
import importlib
import sys
```

[↑ Back to docs](test_explain_py_docs.md)

### `importlib`

```
import importlib
import sys
```

[↑ Back to docs](test_explain_py_docs.md)

### `infinity`

```
from common import common_values
import infinity
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_explain_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http

```

[↑ Back to docs](test_explain_py_docs.md)

### `infinity_obj`

```
           self.uri = common_values.TEST_LOCAL_HOST
           self.infinity_obj = infinity_http()
        else:
```

[↑ Back to docs](test_explain_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http
```

[↑ Back to docs](test_explain_py_docs.md)


## K

### `key`

```
        table = db_obj.create_table("test_explain_default"+suffix, {
            "c1": {"type": "varchar", "constraints": ["primary key"]}, "c2": {"ty...
```

[↑ Back to docs](test_explain_py_docs.md)


## M

### `mark`

```

@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_explain_py_docs.md)


## N

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](test_explain_py_docs.md)


## O

### `Opt`

```
            # Ast = 2
            # UnOpt = 3
            # Opt = 4
```

[↑ Back to docs](test_explain_py_docs.md)

### `output`

```
        with pl.Config(fmt_str_lengths=1000):
            res = table.output(["*"]).explain()
            print(res)
```

[↑ Back to docs](test_explain_py_docs.md)


## P

### `Physical`

```
            # Opt = 4
            # Physical = 5
            # Pipeline = 6
```

[↑ Back to docs](test_explain_py_docs.md)

### `Pipeline`

```
            # Physical = 5
            # Pipeline = 6
            # Fragment = 7
```

[↑ Back to docs](test_explain_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](test_explain_py_docs.md)

### `path`

```
import pytest
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](test_explain_py_docs.md)

### `polars`

```
from infinity.common import ConflictType
import polars as pl
import pytest
```

[↑ Back to docs](test_explain_py_docs.md)

### `primary`

```
        table = db_obj.create_table("test_explain_default"+suffix, {
            "c1": {"type": "varchar", "constraints": ["primary key"]}, "c2": {"ty...
```

[↑ Back to docs](test_explain_py_docs.md)

### `print`

```
            res = table.output(["*"]).explain()
            print(res)

```

[↑ Back to docs](test_explain_py_docs.md)

### `pytest`

```
import polars as pl
import pytest
current_dir = os.path.dirname(os.path.abspath(__file__))
```

[↑ Back to docs](test_explain_py_docs.md)


## R

### `res`

```

@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_explain_py_docs.md)


## S

### `self`

```
    @pytest.fixture(autouse=True)
    def setup(self, http):
        if http:
```

[↑ Back to docs](test_explain_py_docs.md)

### `setup`

```
    @pytest.fixture(autouse=True)
    def setup(self, http):
        if http:
```

[↑ Back to docs](test_explain_py_docs.md)

### `suffix`

```
@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
class TestInfinity:
```

[↑ Back to docs](test_explain_py_docs.md)

### `sys`

```
import importlib
import sys
import os
```

[↑ Back to docs](test_explain_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
        if http:
           self.uri = common_values.TEST_LOCAL_HOST
           self.infinity_obj = infinity_http()
```

[↑ Back to docs](test_explain_py_docs.md)

### `TestInfinity`

```
@pytest.mark.usefixtures("suffix")
class TestInfinity:
    @pytest.fixture(autouse=True)
```

[↑ Back to docs](test_explain_py_docs.md)

### `True`

```
class TestInfinity:
    @pytest.fixture(autouse=True)
    def setup(self, http):
```

[↑ Back to docs](test_explain_py_docs.md)

### `table`

```
from infinity.errors import ErrorCode
from infinity.table import ExplainType
from infinity.common import ConflictType
```

[↑ Back to docs](test_explain_py_docs.md)

### `teardown`

```

    def teardown(self):
        res = self.infinity_obj.disconnect()
```

[↑ Back to docs](test_explain_py_docs.md)

### `test_explain`

```

    def test_explain(self, suffix):
        """
```

[↑ Back to docs](test_explain_py_docs.md)

### `test_explain_default`

```
        db_obj = self.infinity_obj.get_database("default_db")
        db_obj.drop_table("test_explain_default"+suffix, ConflictType.Ignore)
        ta...
```

[↑ Back to docs](test_explain_py_docs.md)

### `type`

```
        table = db_obj.create_table("test_explain_default"+suffix, {
            "c1": {"type": "varchar", "constraints": ["primary key"]}, "c2": {"ty...
```

[↑ Back to docs](test_explain_py_docs.md)


## U

### `UnOpt`

```
            # Ast = 2
            # UnOpt = 3
            # Opt = 4
```

[↑ Back to docs](test_explain_py_docs.md)

### `uri`

```
        if http:
           self.uri = common_values.TEST_LOCAL_HOST
           self.infinity_obj = infinity_http()
```

[↑ Back to docs](test_explain_py_docs.md)

### `usefixtures`

```

@pytest.mark.usefixtures("http")
@pytest.mark.usefixtures("suffix")
```

[↑ Back to docs](test_explain_py_docs.md)


## V

### `varchar`

```
        table = db_obj.create_table("test_explain_default"+suffix, {
            "c1": {"type": "varchar", "constraints": ["primary key"]}, "c2": {"ty...
```

[↑ Back to docs](test_explain_py_docs.md)


## W

### `with`

```

        with pl.Config(fmt_str_lengths=1000):
            res = table.output(["*"]).explain()
```

[↑ Back to docs](test_explain_py_docs.md)

### `world`

```
        table.insert({"c1": "hello", "c2": 1.0})
        table.insert({"c1": "world", "c2": 2.0})
        table.insert({"c1": "hello", "c2": 3.0})
```

[↑ Back to docs](test_explain_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
