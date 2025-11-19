# Keywords Index: index.py

**Source:** `python/infinity_embedded/index.py`
**Total Keywords:** 120

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](index_py_docs.md)

### `All`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](index_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](index_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](index_py_docs.md)

### `append`

```
                    local_init_parameter.param_value = value
                    index_param_list.append(local_init_parameter)
                else:
```

[↑ Back to docs](index_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](index_py_docs.md)

### `BMP`

```
    EMVB = 5
    BMP = 6
    DiskAnn = 7
```

[↑ Back to docs](index_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](index_py_docs.md)

### `Copyright`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](index_py_docs.md)

### `case`

```
        match self:
            case IndexType.IVF:
                return LocalIndexType.kIVF
```

[↑ Back to docs](index_py_docs.md)

### `class`

```

class IndexType(Enum):
    IVF = 1
```

[↑ Back to docs](index_py_docs.md)

### `column_name`

```
class IndexInfo:
    def __init__(self, column_name: str, index_type: IndexType, params: dict = None):
        self.column_name = column_name
```

[↑ Back to docs](index_py_docs.md)

### `common`

```

from infinity_embedded.common import InfinityException

```

[↑ Back to docs](index_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](index_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](index_py_docs.md)


## D

### `DiskAnn`

```
    BMP = 6
    DiskAnn = 7

```

[↑ Back to docs](index_py_docs.md)

### `def`

```

    def to_local_type(self):
        match self:
```

[↑ Back to docs](index_py_docs.md)

### `dict`

```
class IndexInfo:
    def __init__(self, column_name: str, index_type: IndexType, params: dict = None):
        self.column_name = column_name
```

[↑ Back to docs](index_py_docs.md)

### `dictionary`

```
            else:
                raise InfinityException(ErrorCode.INVALID_INDEX_PARAM, f"{params} should be dictionary type")
        else:
```

[↑ Back to docs](index_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](index_py_docs.md)


## E

### `EMVB`

```
    Secondary = 4
    EMVB = 5
    BMP = 6
```

[↑ Back to docs](index_py_docs.md)

### `Enum`

```

from enum import Enum

```

[↑ Back to docs](index_py_docs.md)

### `ErrorCode`

```
from infinity_embedded.embedded_infinity_ext import InitParameter as LocalInitParameter
from infinity_embedded.errors import ErrorCode

```

[↑ Back to docs](index_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](index_py_docs.md)

### `else`

```
                self.params = params
            else:
                raise InfinityException(ErrorCode.INVALID_INDEX_PARAM, f"{params} should be dic...
```

[↑ Back to docs](index_py_docs.md)

### `embedded_infinity_ext`

```

from infinity_embedded.embedded_infinity_ext import IndexType as LocalIndexType, WrapIndexInfo
from infinity_embedded.embedded_infinity_ext import In...
```

[↑ Back to docs](index_py_docs.md)

### `enum`

```

from enum import Enum

```

[↑ Back to docs](index_py_docs.md)

### `errors`

```
from infinity_embedded.embedded_infinity_ext import InitParameter as LocalInitParameter
from infinity_embedded.errors import ErrorCode

```

[↑ Back to docs](index_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](index_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](index_py_docs.md)


## F

### `FullText`

```
    Hnsw = 2
    FullText = 3
    Secondary = 4
```

[↑ Back to docs](index_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](index_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](index_py_docs.md)

### `from`

```

from enum import Enum

```

[↑ Back to docs](index_py_docs.md)


## G

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](index_py_docs.md)


## H

### `Hnsw`

```
    IVF = 1
    Hnsw = 2
    FullText = 3
```

[↑ Back to docs](index_py_docs.md)

### `hash`

```

    def __hash__(self):
        return hash((self.column_name, self.index_type, self.params))
```

[↑ Back to docs](index_py_docs.md)

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](index_py_docs.md)


## I

### `INVALID_INDEX_PARAM`

```
            else:
                raise InfinityException(ErrorCode.INVALID_INDEX_PARAM, f"{params} should be dictionary type")
        else:
```

[↑ Back to docs](index_py_docs.md)

### `INVALID_INDEX_TYPE`

```
            case _:
                raise InfinityException(ErrorCode.INVALID_INDEX_TYPE, "Unknown index type")

```

[↑ Back to docs](index_py_docs.md)

### `IVF`

```
class IndexType(Enum):
    IVF = 1
    Hnsw = 2
```

[↑ Back to docs](index_py_docs.md)

### `Inc`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](index_py_docs.md)

### `IndexInfo`

```

from infinity_embedded.embedded_infinity_ext import IndexType as LocalIndexType, WrapIndexInfo
from infinity_embedded.embedded_infinity_ext import In...
```

[↑ Back to docs](index_py_docs.md)

### `IndexType`

```

from infinity_embedded.embedded_infinity_ext import IndexType as LocalIndexType, WrapIndexInfo
from infinity_embedded.embedded_infinity_ext import In...
```

[↑ Back to docs](index_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](index_py_docs.md)

### `InfinityException`

```

from infinity_embedded.common import InfinityException

```

[↑ Back to docs](index_py_docs.md)

### `InitParameter`

```
from infinity_embedded.embedded_infinity_ext import IndexType as LocalIndexType, WrapIndexInfo
from infinity_embedded.embedded_infinity_ext import Ini...
```

[↑ Back to docs](index_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](index_py_docs.md)

### `import`

```

from enum import Enum

```

[↑ Back to docs](index_py_docs.md)

### `index`

```
            case _:
                raise InfinityException(ErrorCode.INVALID_INDEX_TYPE, "Unknown index type")

```

[↑ Back to docs](index_py_docs.md)

### `index_info_to_use`

```
    def to_local_type(self):
        index_info_to_use = WrapIndexInfo()
        index_info_to_use.index_type = self.index_type.to_local_type()
```

[↑ Back to docs](index_py_docs.md)

### `index_name`

```
    def __eq__(self, other):
        return self.column_name == other.index_name and self.index_type == other.index_type and self.params == other.para...
```

[↑ Back to docs](index_py_docs.md)

### `index_param_list`

```

        index_param_list = []
        if self.params is not None:
```

[↑ Back to docs](index_py_docs.md)

### `index_type`

```
class IndexInfo:
    def __init__(self, column_name: str, index_type: IndexType, params: dict = None):
        self.column_name = column_name
```

[↑ Back to docs](index_py_docs.md)

### `infinity_embedded`

```

from infinity_embedded.common import InfinityException

```

[↑ Back to docs](index_py_docs.md)

### `isinstance`

```
        if params is not None:
            if isinstance(params, dict):
                self.params = params
```

[↑ Back to docs](index_py_docs.md)

### `items`

```
        if self.params is not None:
            for key, value in self.params.items():
                if isinstance(value, str):
```

[↑ Back to docs](index_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](index_py_docs.md)

### `key`

```
        if self.params is not None:
            for key, value in self.params.items():
                if isinstance(value, str):
```

[↑ Back to docs](index_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](index_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_py_docs.md)

### `LocalIndexType`

```

from infinity_embedded.embedded_infinity_ext import IndexType as LocalIndexType, WrapIndexInfo
from infinity_embedded.embedded_infinity_ext import In...
```

[↑ Back to docs](index_py_docs.md)

### `LocalInitParameter`

```
from infinity_embedded.embedded_infinity_ext import IndexType as LocalIndexType, WrapIndexInfo
from infinity_embedded.embedded_infinity_ext import Ini...
```

[↑ Back to docs](index_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](index_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](index_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](index_py_docs.md)

### `local_init_parameter`

```
    def to_local_type(self):
        local_init_parameter = LocalInitParameter()
        local_init_parameter.param_name = self.param_name
```

[↑ Back to docs](index_py_docs.md)


## M

### `match`

```
    def to_local_type(self):
        match self:
            case IndexType.IVF:
```

[↑ Back to docs](index_py_docs.md)

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](index_py_docs.md)


## N

### `None`

```
class IndexInfo:
    def __init__(self, column_name: str, index_type: IndexType, params: dict = None):
        self.column_name = column_name
```

[↑ Back to docs](index_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](index_py_docs.md)


## O

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](index_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](index_py_docs.md)

### `other`

```

    def __eq__(self, other):
        return self.column_name == other.index_name and self.index_type == other.index_type and self.params == other.par...
```

[↑ Back to docs](index_py_docs.md)


## P

### `param_name`

```
class InitParameter:
    def __init__(self, param_name: str, param_value: str):
        self.param_name = param_name
```

[↑ Back to docs](index_py_docs.md)

### `param_value`

```
class InitParameter:
    def __init__(self, param_name: str, param_value: str):
        self.param_name = param_name
```

[↑ Back to docs](index_py_docs.md)

### `params`

```
class IndexInfo:
    def __init__(self, column_name: str, index_type: IndexType, params: dict = None):
        self.column_name = column_name
```

[↑ Back to docs](index_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](index_py_docs.md)


## R

### `raise`

```
            case _:
                raise InfinityException(ErrorCode.INVALID_INDEX_TYPE, "Unknown index type")

```

[↑ Back to docs](index_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_py_docs.md)

### `reserved`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](index_py_docs.md)

### `return`

```
            case IndexType.IVF:
                return LocalIndexType.kIVF
            case IndexType.Hnsw:
```

[↑ Back to docs](index_py_docs.md)

### `rights`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](index_py_docs.md)


## S

### `Secondary`

```
    FullText = 3
    Secondary = 4
    EMVB = 5
```

[↑ Back to docs](index_py_docs.md)

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](index_py_docs.md)

### `self`

```

    def to_local_type(self):
        match self:
```

[↑ Back to docs](index_py_docs.md)

### `should`

```
            else:
                raise InfinityException(ErrorCode.INVALID_INDEX_PARAM, f"{params} should be dictionary type")
        else:
```

[↑ Back to docs](index_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](index_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](index_py_docs.md)

### `string`

```
                else:
                    raise InfinityException(ErrorCode.INVALID_INDEX_PARAM, f"{value} should be string type")

```

[↑ Back to docs](index_py_docs.md)

### `strip`

```
        index_info_to_use.index_type = self.index_type.to_local_type()
        index_info_to_use.column_name = self.column_name.strip()

```

[↑ Back to docs](index_py_docs.md)


## T

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](index_py_docs.md)

### `to_local_type`

```

    def to_local_type(self):
        match self:
```

[↑ Back to docs](index_py_docs.md)

### `type`

```

    def to_local_type(self):
        match self:
```

[↑ Back to docs](index_py_docs.md)


## U

### `Unknown`

```
            case _:
                raise InfinityException(ErrorCode.INVALID_INDEX_TYPE, "Unknown index type")

```

[↑ Back to docs](index_py_docs.md)

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](index_py_docs.md)


## V

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_py_docs.md)

### `value`

```
class InitParameter:
    def __init__(self, param_name: str, param_value: str):
        self.param_name = param_name
```

[↑ Back to docs](index_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](index_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](index_py_docs.md)

### `WrapIndexInfo`

```

from infinity_embedded.embedded_infinity_ext import IndexType as LocalIndexType, WrapIndexInfo
from infinity_embedded.embedded_infinity_ext import In...
```

[↑ Back to docs](index_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](index_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](index_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](index_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](index_py_docs.md)


## _

### `__eq__`

```

    def __eq__(self, other):
        return self.column_name == other.index_name and self.index_type == other.index_type and self.params == other.par...
```

[↑ Back to docs](index_py_docs.md)

### `__hash__`

```

    def __hash__(self):
        return hash((self.column_name, self.index_type, self.params))
```

[↑ Back to docs](index_py_docs.md)

### `__init__`

```
class InitParameter:
    def __init__(self, param_name: str, param_value: str):
        self.param_name = param_name
```

[↑ Back to docs](index_py_docs.md)

### `__repr__`

```

    def __repr__(self):
        return self.__str__()
```

[↑ Back to docs](index_py_docs.md)

### `__str__`

```

    def __str__(self):
        return f"InitParameter({self.param_name}, {self.param_value})"
```

[↑ Back to docs](index_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
