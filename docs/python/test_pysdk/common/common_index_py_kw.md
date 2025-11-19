# Keywords Index: common_index.py

**Source:** `python/test_pysdk/common/common_index.py`
**Total Keywords:** 45

---


## B

### `BMP`

```
    EMVB = 5
    BMP = 6
    DiskAnn = 7
```

[↑ Back to docs](common_index_py_docs.md)


## C

### `case`

```
        match self:
            case IndexType.IVF:
                return ttypes.IndexType.IVF
```

[↑ Back to docs](common_index_py_docs.md)

### `class`

```

class IndexType(Enum):
    IVF = 1
```

[↑ Back to docs](common_index_py_docs.md)

### `common`

```
    def to_ttype(self):
        from infinity.common import InfinityException
        match self:
```

[↑ Back to docs](common_index_py_docs.md)


## D

### `DiskAnn`

```
    BMP = 6
    DiskAnn = 7

```

[↑ Back to docs](common_index_py_docs.md)

### `def`

```

    def to_ttype(self):
        from infinity.common import InfinityException
```

[↑ Back to docs](common_index_py_docs.md)


## E

### `EMVB`

```
    Secondary = 4
    EMVB = 5
    BMP = 6
```

[↑ Back to docs](common_index_py_docs.md)

### `Enum`

```
from enum import Enum

```

[↑ Back to docs](common_index_py_docs.md)

### `ErrorCode`

```

from infinity.errors import ErrorCode

```

[↑ Back to docs](common_index_py_docs.md)

### `embedded_infinity_ext`

```
    def to_local_type(self):
        from infinity_embedded.embedded_infinity_ext import IndexType as LocalIndexType
        from infinity_embedded.co...
```

[↑ Back to docs](common_index_py_docs.md)

### `enum`

```
from enum import Enum

```

[↑ Back to docs](common_index_py_docs.md)

### `errors`

```

from infinity.errors import ErrorCode

```

[↑ Back to docs](common_index_py_docs.md)


## F

### `FullText`

```
    Hnsw = 2
    FullText = 3
    Secondary = 4
```

[↑ Back to docs](common_index_py_docs.md)

### `from`

```
from enum import Enum

```

[↑ Back to docs](common_index_py_docs.md)


## H

### `Hnsw`

```
    IVF = 1
    Hnsw = 2
    FullText = 3
```

[↑ Back to docs](common_index_py_docs.md)


## I

### `INVALID_INDEX_TYPE`

```
            case _:
                raise InfinityException(ErrorCode.INVALID_INDEX_TYPE, "Unknown index type")

```

[↑ Back to docs](common_index_py_docs.md)

### `IVF`

```
class IndexType(Enum):
    IVF = 1
    Hnsw = 2
```

[↑ Back to docs](common_index_py_docs.md)

### `IndexType`

```

class IndexType(Enum):
    IVF = 1
```

[↑ Back to docs](common_index_py_docs.md)

### `InfinityException`

```
    def to_ttype(self):
        from infinity.common import InfinityException
        match self:
```

[↑ Back to docs](common_index_py_docs.md)

### `InitParameter`

```

class InitParameter:
    def __init__(self, param_name: str, param_value: str):
```

[↑ Back to docs](common_index_py_docs.md)

### `import`

```
from enum import Enum

```

[↑ Back to docs](common_index_py_docs.md)

### `index`

```
            case _:
                raise InfinityException(ErrorCode.INVALID_INDEX_TYPE, "Unknown index type")

```

[↑ Back to docs](common_index_py_docs.md)

### `infinity`

```

import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes

```

[↑ Back to docs](common_index_py_docs.md)

### `infinity_embedded`

```
    def to_local_type(self):
        from infinity_embedded.embedded_infinity_ext import IndexType as LocalIndexType
        from infinity_embedded.co...
```

[↑ Back to docs](common_index_py_docs.md)

### `infinity_thrift_rpc`

```

import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes

```

[↑ Back to docs](common_index_py_docs.md)


## L

### `LocalIndexType`

```
    def to_local_type(self):
        from infinity_embedded.embedded_infinity_ext import IndexType as LocalIndexType
        from infinity_embedded.co...
```

[↑ Back to docs](common_index_py_docs.md)

### `LocalInitParameter`

```
    def to_local_type(self):
        from infinity_embedded.embedded_infinity_ext import InitParameter as LocalInitParameter

```

[↑ Back to docs](common_index_py_docs.md)

### `local_init_parameter`

```

        local_init_parameter = LocalInitParameter()
        local_init_parameter.param_name = self.param_name
```

[↑ Back to docs](common_index_py_docs.md)


## M

### `match`

```
        from infinity.common import InfinityException
        match self:
            case IndexType.IVF:
```

[↑ Back to docs](common_index_py_docs.md)


## P

### `param_name`

```
class InitParameter:
    def __init__(self, param_name: str, param_value: str):
        self.param_name = param_name
```

[↑ Back to docs](common_index_py_docs.md)

### `param_value`

```
class InitParameter:
    def __init__(self, param_name: str, param_value: str):
        self.param_name = param_name
```

[↑ Back to docs](common_index_py_docs.md)


## R

### `raise`

```
            case _:
                raise InfinityException(ErrorCode.INVALID_INDEX_TYPE, "Unknown index type")

```

[↑ Back to docs](common_index_py_docs.md)

### `remote_thrift`

```

import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes

```

[↑ Back to docs](common_index_py_docs.md)

### `return`

```
            case IndexType.IVF:
                return ttypes.IndexType.IVF
            case IndexType.Hnsw:
```

[↑ Back to docs](common_index_py_docs.md)


## S

### `Secondary`

```
    FullText = 3
    Secondary = 4
    EMVB = 5
```

[↑ Back to docs](common_index_py_docs.md)

### `self`

```

    def to_ttype(self):
        from infinity.common import InfinityException
```

[↑ Back to docs](common_index_py_docs.md)

### `str`

```
class InitParameter:
    def __init__(self, param_name: str, param_value: str):
        self.param_name = param_name
```

[↑ Back to docs](common_index_py_docs.md)


## T

### `to_local_type`

```

    def to_local_type(self):
        from infinity_embedded.embedded_infinity_ext import IndexType as LocalIndexType
```

[↑ Back to docs](common_index_py_docs.md)

### `to_ttype`

```

    def to_ttype(self):
        from infinity.common import InfinityException
```

[↑ Back to docs](common_index_py_docs.md)

### `ttypes`

```

import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes

```

[↑ Back to docs](common_index_py_docs.md)

### `type`

```

import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes

```

[↑ Back to docs](common_index_py_docs.md)


## U

### `Unknown`

```
            case _:
                raise InfinityException(ErrorCode.INVALID_INDEX_TYPE, "Unknown index type")

```

[↑ Back to docs](common_index_py_docs.md)


## _

### `__init__`

```
class InitParameter:
    def __init__(self, param_name: str, param_value: str):
        self.param_name = param_name
```

[↑ Back to docs](common_index_py_docs.md)

### `__repr__`

```

    def __repr__(self):
        return self.__str__()
```

[↑ Back to docs](common_index_py_docs.md)

### `__str__`

```

    def __str__(self):
        return f"InitParameter({self.param_name}, {self.param_value})"
```

[↑ Back to docs](common_index_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
