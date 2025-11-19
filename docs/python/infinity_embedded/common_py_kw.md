# Keywords Index: common.py

**Source:** `python/infinity_embedded/common.py`
**Total Keywords:** 147

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](common_py_docs.md)

### `All`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](common_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_py_docs.md)

### `Array`

```
@dataclass
class Array:
    elements: list = field(default_factory=list)
```

[↑ Back to docs](common_py_docs.md)

### `Asc`

```
class SortType(object):
    Asc = 0
    Desc = 1
```

[↑ Back to docs](common_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](common_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](common_py_docs.md)

### `append`

```

    def append(self, element):
        self.elements.append(element)
```

[↑ Back to docs](common_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_py_docs.md)

### `args`

```

    def __init__(self, *args):
        self.elements = list(args)
```

[↑ Back to docs](common_py_docs.md)

### `array`

```
    """Fixed Dimensional Encoding function call for insert operations."""
    tensor_data: list  # 2D array of numbers
    target_dimension: int  # Ta...
```

[↑ Back to docs](common_py_docs.md)

### `assert`

```
    def __post_init__(self):
        assert (self.values is None) or (len(self.indices) == len(self.values))

```

[↑ Back to docs](common_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](common_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](common_py_docs.md)

### `ConflictType`

```

class ConflictType(object):
    Ignore = 0
```

[↑ Back to docs](common_py_docs.md)

### `Copyright`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](common_py_docs.md)

### `call`

```
class FDE:
    """Fixed Dimensional Encoding function call for insert operations."""
    tensor_data: list  # 2D array of numbers
```

[↑ Back to docs](common_py_docs.md)

### `class`

```
from typing import Union
from dataclasses import dataclass, field
import numpy as np
```

[↑ Back to docs](common_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](common_py_docs.md)

### `conf`

```
LOCAL_INFINITY_PATH = "/var/infinity"
LOCAL_INFINITY_CONFIG_PATH = "conf/pytest_embedded_infinity_conf.toml"

```

[↑ Back to docs](common_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](common_py_docs.md)


## D

### `DEFAULT_MATCH_SPARSE_TOPN`

```
DEFAULT_MATCH_VECTOR_TOPN = 10
DEFAULT_MATCH_SPARSE_TOPN = 10

```

[↑ Back to docs](common_py_docs.md)

### `DEFAULT_MATCH_VECTOR_TOPN`

```

DEFAULT_MATCH_VECTOR_TOPN = 10
DEFAULT_MATCH_SPARSE_TOPN = 10
```

[↑ Back to docs](common_py_docs.md)

### `Desc`

```
    Asc = 0
    Desc = 1

```

[↑ Back to docs](common_py_docs.md)

### `Dimensional`

```
class FDE:
    """Fixed Dimensional Encoding function call for insert operations."""
    tensor_data: list  # 2D array of numbers
```

[↑ Back to docs](common_py_docs.md)

### `dataclass`

```
from typing import Union
from dataclasses import dataclass, field
import numpy as np
```

[↑ Back to docs](common_py_docs.md)

### `dataclasses`

```
from typing import Union
from dataclasses import dataclass, field
import numpy as np
```

[↑ Back to docs](common_py_docs.md)

### `def`

```
class NetworkAddress:
    def __init__(self, ip, port):
        self.ip = ip
```

[↑ Back to docs](common_py_docs.md)

### `default_factory`

```
class Array:
    elements: list = field(default_factory=list)

```

[↑ Back to docs](common_py_docs.md)

### `dict`

```

    def to_dict_old(self):
        d = {"indices": self.indices}
```

[↑ Back to docs](common_py_docs.md)

### `dimension`

```
    tensor_data: list  # 2D array of numbers
    target_dimension: int  # Target embedding dimension

```

[↑ Back to docs](common_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](common_py_docs.md)


## E

### `Encoding`

```
class FDE:
    """Fixed Dimensional Encoding function call for insert operations."""
    tensor_data: list  # 2D array of numbers
```

[↑ Back to docs](common_py_docs.md)

### `Error`

```
        if self.values is None:
            raise ValueError("SparseVector.values is None")
        result = {}
```

[↑ Back to docs](common_py_docs.md)

### `Exception`

```

class InfinityException(Exception):
    def __init__(self, error_code=0, error_msg=None):
```

[↑ Back to docs](common_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](common_py_docs.md)

### `element`

```
class Array:
    elements: list = field(default_factory=list)

```

[↑ Back to docs](common_py_docs.md)

### `elements`

```
class Array:
    elements: list = field(default_factory=list)

```

[↑ Back to docs](common_py_docs.md)

### `else`

```
    def __str__(self):
        return f"SparseVector(indices={self.indices}{'' if self.values is None else f', values={self.values}'})"

```

[↑ Back to docs](common_py_docs.md)

### `embedded_infinity`

```

# test embedded_infinity
LOCAL_INFINITY_PATH = "/var/infinity"
```

[↑ Back to docs](common_py_docs.md)

### `embedding`

```
    tensor_data: list  # 2D array of numbers
    target_dimension: int  # Target embedding dimension

```

[↑ Back to docs](common_py_docs.md)

### `error_code`

```
class InfinityException(Exception):
    def __init__(self, error_code=0, error_msg=None):
        self.error_code = error_code
```

[↑ Back to docs](common_py_docs.md)

### `error_msg`

```
class InfinityException(Exception):
    def __init__(self, error_code=0, error_msg=None):
        self.error_code = error_code
```

[↑ Back to docs](common_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](common_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](common_py_docs.md)


## F

### `FDE`

```
@dataclass
class FDE:
    """Fixed Dimensional Encoding function call for insert operations."""
```

[↑ Back to docs](common_py_docs.md)

### `Fixed`

```
class FDE:
    """Fixed Dimensional Encoding function call for insert operations."""
    tensor_data: list  # 2D array of numbers
```

[↑ Back to docs](common_py_docs.md)

### `field`

```
from typing import Union
from dataclasses import dataclass, field
import numpy as np
```

[↑ Back to docs](common_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](common_py_docs.md)

### `float`

```
    indices: list[int]
    values: Union[list[float], list[int], None] = None

```

[↑ Back to docs](common_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](common_py_docs.md)

### `from`

```

from pathlib import Path
from typing import Union
```

[↑ Back to docs](common_py_docs.md)

### `from_dict`

```
    @staticmethod
    def from_dict(d):
        return SparseVector(d["indices"], d.get("values"))
```

[↑ Back to docs](common_py_docs.md)

### `function`

```
class FDE:
    """Fixed Dimensional Encoding function call for insert operations."""
    tensor_data: list  # 2D array of numbers
```

[↑ Back to docs](common_py_docs.md)


## G

### `get`

```
    def from_dict(d):
        return SparseVector(d["indices"], d.get("values"))

```

[↑ Back to docs](common_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](common_py_docs.md)


## H

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](common_py_docs.md)


## I

### `INSERT_DATA`

```
VEC = Union[list, np.ndarray]
INSERT_DATA = dict[str, Union[str, int, float, list[Union[int, float]]], SparseVector, dict, Array, FDE]

```

[↑ Back to docs](common_py_docs.md)

### `Ignore`

```
class ConflictType(object):
    Ignore = 0
    Error = 1
```

[↑ Back to docs](common_py_docs.md)

### `Inc`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](common_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](common_py_docs.md)

### `InfinityException`

```

class InfinityException(Exception):
    def __init__(self, error_code=0, error_msg=None):
```

[↑ Back to docs](common_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](common_py_docs.md)

### `import`

```

from pathlib import Path
from typing import Union
```

[↑ Back to docs](common_py_docs.md)

### `indices`

```
class SparseVector:
    indices: list[int]
    values: Union[list[float], list[int], None] = None
```

[↑ Back to docs](common_py_docs.md)

### `infinity`

```

# test embedded_infinity
LOCAL_INFINITY_PATH = "/var/infinity"
```

[↑ Back to docs](common_py_docs.md)

### `insert`

```
class FDE:
    """Fixed Dimensional Encoding function call for insert operations."""
    tensor_data: list  # 2D array of numbers
```

[↑ Back to docs](common_py_docs.md)

### `int`

```
class SparseVector:
    indices: list[int]
    values: Union[list[float], list[int], None] = None
```

[↑ Back to docs](common_py_docs.md)


## J

### `join`

```
    def __str__(self):
        return f"Array({', '.join(str(e) for e in self.elements)})"

```

[↑ Back to docs](common_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](common_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](common_py_docs.md)

### `LOCAL_HOST`

```

LOCAL_HOST = NetworkAddress("127.0.0.1", 23817)

```

[↑ Back to docs](common_py_docs.md)

### `LOCAL_INFINITY_CONFIG_PATH`

```
LOCAL_INFINITY_PATH = "/var/infinity"
LOCAL_INFINITY_CONFIG_PATH = "conf/pytest_embedded_infinity_conf.toml"

```

[↑ Back to docs](common_py_docs.md)

### `LOCAL_INFINITY_PATH`

```
# test embedded_infinity
LOCAL_INFINITY_PATH = "/var/infinity"
LOCAL_INFINITY_CONFIG_PATH = "conf/pytest_embedded_infinity_conf.toml"
```

[↑ Back to docs](common_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](common_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_py_docs.md)

### `len`

```
    def __post_init__(self):
        assert (self.values is None) or (len(self.indices) == len(self.values))

```

[↑ Back to docs](common_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](common_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](common_py_docs.md)

### `list`

```
class SparseVector:
    indices: list[int]
    values: Union[list[float], list[int], None] = None
```

[↑ Back to docs](common_py_docs.md)


## M

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](common_py_docs.md)


## N

### `NetworkAddress`

```

class NetworkAddress:
    def __init__(self, ip, port):
```

[↑ Back to docs](common_py_docs.md)

### `None`

```
    indices: list[int]
    values: Union[list[float], list[int], None] = None

```

[↑ Back to docs](common_py_docs.md)

### `ndarray`

```
URI = Union[NetworkAddress, Path]
VEC = Union[list, np.ndarray]
INSERT_DATA = dict[str, Union[str, int, float, list[Union[int, float]]], SparseVector,...
```

[↑ Back to docs](common_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](common_py_docs.md)

### `numbers`

```
    """Fixed Dimensional Encoding function call for insert operations."""
    tensor_data: list  # 2D array of numbers
    target_dimension: int  # Ta...
```

[↑ Back to docs](common_py_docs.md)

### `numpy`

```
from dataclasses import dataclass, field
import numpy as np

```

[↑ Back to docs](common_py_docs.md)


## O

### `object`

```

class ConflictType(object):
    Ignore = 0
```

[↑ Back to docs](common_py_docs.md)

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](common_py_docs.md)

### `operations`

```
class FDE:
    """Fixed Dimensional Encoding function call for insert operations."""
    tensor_data: list  # 2D array of numbers
```

[↑ Back to docs](common_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](common_py_docs.md)


## P

### `Path`

```

from pathlib import Path
from typing import Union
```

[↑ Back to docs](common_py_docs.md)

### `Port`

```
    def __str__(self):
        return f'IP: {self.ip}, Port: {self.port}'

```

[↑ Back to docs](common_py_docs.md)

### `pathlib`

```

from pathlib import Path
from typing import Union
```

[↑ Back to docs](common_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](common_py_docs.md)

### `port`

```

from pathlib import Path
from typing import Union
```

[↑ Back to docs](common_py_docs.md)

### `pytest_embedded_infinity_conf`

```
LOCAL_INFINITY_PATH = "/var/infinity"
LOCAL_INFINITY_CONFIG_PATH = "conf/pytest_embedded_infinity_conf.toml"

```

[↑ Back to docs](common_py_docs.md)


## R

### `Replace`

```
    Error = 1
    Replace = 2

```

[↑ Back to docs](common_py_docs.md)

### `raise`

```
        if self.values is None:
            raise ValueError("SparseVector.values is None")
        result = {}
```

[↑ Back to docs](common_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_py_docs.md)

### `reserved`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](common_py_docs.md)

### `result`

```
            raise ValueError("SparseVector.values is None")
        result = {}
        for i, v in zip(self.indices, self.values):
```

[↑ Back to docs](common_py_docs.md)

### `return`

```
    def __str__(self):
        return f'IP: {self.ip}, Port: {self.port}'

```

[↑ Back to docs](common_py_docs.md)

### `rights`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](common_py_docs.md)


## S

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](common_py_docs.md)

### `SortType`

```

class SortType(object):
    Asc = 0
```

[↑ Back to docs](common_py_docs.md)

### `SparseVector`

```
@dataclass
class SparseVector:
    indices: list[int]
```

[↑ Back to docs](common_py_docs.md)

### `self`

```
class NetworkAddress:
    def __init__(self, ip, port):
        self.ip = ip
```

[↑ Back to docs](common_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](common_py_docs.md)

### `staticmethod`

```

    @staticmethod
    def from_dict(d):
```

[↑ Back to docs](common_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](common_py_docs.md)


## T

### `Target`

```
    tensor_data: list  # 2D array of numbers
    target_dimension: int  # Target embedding dimension

```

[↑ Back to docs](common_py_docs.md)

### `target_dimension`

```
    tensor_data: list  # 2D array of numbers
    target_dimension: int  # Target embedding dimension

```

[↑ Back to docs](common_py_docs.md)

### `tensor_data`

```
    """Fixed Dimensional Encoding function call for insert operations."""
    tensor_data: list  # 2D array of numbers
    target_dimension: int  # Ta...
```

[↑ Back to docs](common_py_docs.md)

### `test`

```

# test embedded_infinity
LOCAL_INFINITY_PATH = "/var/infinity"
```

[↑ Back to docs](common_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](common_py_docs.md)

### `to_dict`

```

    def to_dict_old(self):
        d = {"indices": self.indices}
```

[↑ Back to docs](common_py_docs.md)

### `to_dict_old`

```

    def to_dict_old(self):
        d = {"indices": self.indices}
```

[↑ Back to docs](common_py_docs.md)

### `toml`

```
LOCAL_INFINITY_PATH = "/var/infinity"
LOCAL_INFINITY_CONFIG_PATH = "conf/pytest_embedded_infinity_conf.toml"

```

[↑ Back to docs](common_py_docs.md)

### `typing`

```
from pathlib import Path
from typing import Union
from dataclasses import dataclass, field
```

[↑ Back to docs](common_py_docs.md)


## U

### `URI`

```

URI = Union[NetworkAddress, Path]
VEC = Union[list, np.ndarray]
```

[↑ Back to docs](common_py_docs.md)

### `Union`

```
from pathlib import Path
from typing import Union
from dataclasses import dataclass, field
```

[↑ Back to docs](common_py_docs.md)

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](common_py_docs.md)


## V

### `VEC`

```
URI = Union[NetworkAddress, Path]
VEC = Union[list, np.ndarray]
INSERT_DATA = dict[str, Union[str, int, float, list[Union[int, float]]], SparseVector,...
```

[↑ Back to docs](common_py_docs.md)

### `ValueError`

```
        if self.values is None:
            raise ValueError("SparseVector.values is None")
        result = {}
```

[↑ Back to docs](common_py_docs.md)

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_py_docs.md)

### `values`

```
    indices: list[int]
    values: Union[list[float], list[int], None] = None

```

[↑ Back to docs](common_py_docs.md)

### `var`

```
# test embedded_infinity
LOCAL_INFINITY_PATH = "/var/infinity"
LOCAL_INFINITY_CONFIG_PATH = "conf/pytest_embedded_infinity_conf.toml"
```

[↑ Back to docs](common_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](common_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](common_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](common_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](common_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](common_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](common_py_docs.md)


## Z

### `zip`

```
        result = {}
        for i, v in zip(self.indices, self.values):
            result[str(i)] = v
```

[↑ Back to docs](common_py_docs.md)


## _

### `__init__`

```
class NetworkAddress:
    def __init__(self, ip, port):
        self.ip = ip
```

[↑ Back to docs](common_py_docs.md)

### `__post_init__`

```

    def __post_init__(self):
        assert (self.values is None) or (len(self.indices) == len(self.values))
```

[↑ Back to docs](common_py_docs.md)

### `__repr__`

```

    def __repr__(self):
        return str(self)
```

[↑ Back to docs](common_py_docs.md)

### `__str__`

```

    def __str__(self):
        return f'IP: {self.ip}, Port: {self.port}'
```

[↑ Back to docs](common_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
