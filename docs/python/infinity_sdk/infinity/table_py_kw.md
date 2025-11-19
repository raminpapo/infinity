# Keywords Index: table.py

**Source:** `python/infinity_sdk/infinity/table.py`
**Total Keywords:** 97

---


## A

### `ABC`

```

from abc import ABC, abstractmethod
from enum import Enum
```

[↑ Back to docs](table_py_docs.md)

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](table_py_docs.md)

### `All`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](table_py_docs.md)

### `Analyze`

```
class ExplainType(Enum):
    Analyze = 1
    Ast = 2
```

[↑ Back to docs](table_py_docs.md)

### `Any`

```
from enum import Enum
from typing import Optional, Union, Any

```

[↑ Back to docs](table_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_py_docs.md)

### `Ast`

```
    Analyze = 1
    Ast = 2
    UnOpt = 3
```

[↑ Back to docs](table_py_docs.md)

### `abc`

```

from abc import ABC, abstractmethod
from enum import Enum
```

[↑ Back to docs](table_py_docs.md)

### `abstractmethod`

```

from abc import ABC, abstractmethod
from enum import Enum
```

[↑ Back to docs](table_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](table_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](table_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](table_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](table_py_docs.md)

### `Copyright`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](table_py_docs.md)

### `class`

```

class ExplainType(Enum):
    Analyze = 1
```

[↑ Back to docs](table_py_docs.md)

### `common`

```
from infinity.index import IndexInfo
from infinity.common import InfinityException, INSERT_DATA
from infinity.errors import ErrorCode
```

[↑ Back to docs](table_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](table_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](table_py_docs.md)


## D

### `def`

```

    def to_ttype(self):
        if self is ExplainType.Ast:
```

[↑ Back to docs](table_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](table_py_docs.md)


## E

### `Enum`

```
from abc import ABC, abstractmethod
from enum import Enum
from typing import Optional, Union, Any
```

[↑ Back to docs](table_py_docs.md)

### `ErrorCode`

```
from infinity.common import InfinityException, INSERT_DATA
from infinity.errors import ErrorCode

```

[↑ Back to docs](table_py_docs.md)

### `ExplainType`

```

class ExplainType(Enum):
    Analyze = 1
```

[↑ Back to docs](table_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](table_py_docs.md)

### `elif`

```
            return ttypes.ExplainType.Ast
        elif self is ExplainType.Analyze:
            return ttypes.ExplainType.Analyze
```

[↑ Back to docs](table_py_docs.md)

### `else`

```
            return ttypes.ExplainType.Fragment
        else:
            raise InfinityException(ErrorCode.INVALID_EXPLAIN_TYPE, "Unknown explain type...
```

[↑ Back to docs](table_py_docs.md)

### `enum`

```
from abc import ABC, abstractmethod
from enum import Enum
from typing import Optional, Union, Any
```

[↑ Back to docs](table_py_docs.md)

### `errors`

```
from infinity.common import InfinityException, INSERT_DATA
from infinity.errors import ErrorCode

```

[↑ Back to docs](table_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](table_py_docs.md)

### `explain`

```
        else:
            raise InfinityException(ErrorCode.INVALID_EXPLAIN_TYPE, "Unknown explain type")

```

[↑ Back to docs](table_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](table_py_docs.md)


## F

### `Fragment`

```
    Pipeline = 6
    Fragment = 7

```

[↑ Back to docs](table_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](table_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](table_py_docs.md)

### `from`

```

from abc import ABC, abstractmethod
from enum import Enum
```

[↑ Back to docs](table_py_docs.md)


## G

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](table_py_docs.md)


## H

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](table_py_docs.md)


## I

### `INSERT_DATA`

```
from infinity.index import IndexInfo
from infinity.common import InfinityException, INSERT_DATA
from infinity.errors import ErrorCode
```

[↑ Back to docs](table_py_docs.md)

### `INVALID_EXPLAIN_TYPE`

```
        else:
            raise InfinityException(ErrorCode.INVALID_EXPLAIN_TYPE, "Unknown explain type")

```

[↑ Back to docs](table_py_docs.md)

### `Inc`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](table_py_docs.md)

### `IndexInfo`

```
import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.index import IndexInfo
from infinity.common import InfinityException,...
```

[↑ Back to docs](table_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](table_py_docs.md)

### `InfinityException`

```
from infinity.index import IndexInfo
from infinity.common import InfinityException, INSERT_DATA
from infinity.errors import ErrorCode
```

[↑ Back to docs](table_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](table_py_docs.md)

### `import`

```

from abc import ABC, abstractmethod
from enum import Enum
```

[↑ Back to docs](table_py_docs.md)

### `index`

```
import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.index import IndexInfo
from infinity.common import InfinityException,...
```

[↑ Back to docs](table_py_docs.md)

### `infinity`

```

import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.index import IndexInfo
```

[↑ Back to docs](table_py_docs.md)

### `infinity_thrift_rpc`

```

import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.index import IndexInfo
```

[↑ Back to docs](table_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](table_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](table_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](table_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](table_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](table_py_docs.md)


## M

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](table_py_docs.md)


## N

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](table_py_docs.md)


## O

### `Opt`

```
from enum import Enum
from typing import Optional, Union, Any

```

[↑ Back to docs](table_py_docs.md)

### `Optional`

```
from enum import Enum
from typing import Optional, Union, Any

```

[↑ Back to docs](table_py_docs.md)

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](table_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](table_py_docs.md)


## P

### `Physical`

```
    Opt = 4
    Physical = 5
    Pipeline = 6
```

[↑ Back to docs](table_py_docs.md)

### `Pipeline`

```
    Physical = 5
    Pipeline = 6
    Fragment = 7
```

[↑ Back to docs](table_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](table_py_docs.md)


## R

### `raise`

```
        else:
            raise InfinityException(ErrorCode.INVALID_EXPLAIN_TYPE, "Unknown explain type")

```

[↑ Back to docs](table_py_docs.md)

### `remote_thrift`

```

import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.index import IndexInfo
```

[↑ Back to docs](table_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_py_docs.md)

### `reserved`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](table_py_docs.md)

### `return`

```
        if self is ExplainType.Ast:
            return ttypes.ExplainType.Ast
        elif self is ExplainType.Analyze:
```

[↑ Back to docs](table_py_docs.md)

### `rights`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](table_py_docs.md)


## S

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](table_py_docs.md)

### `self`

```

    def to_ttype(self):
        if self is ExplainType.Ast:
```

[↑ Back to docs](table_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](table_py_docs.md)


## T

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](table_py_docs.md)

### `to_ttype`

```

    def to_ttype(self):
        if self is ExplainType.Ast:
```

[↑ Back to docs](table_py_docs.md)

### `ttypes`

```

import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.index import IndexInfo
```

[↑ Back to docs](table_py_docs.md)

### `type`

```

import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.index import IndexInfo
```

[↑ Back to docs](table_py_docs.md)

### `typing`

```
from enum import Enum
from typing import Optional, Union, Any

```

[↑ Back to docs](table_py_docs.md)


## U

### `UnOpt`

```
    Ast = 2
    UnOpt = 3
    Opt = 4
```

[↑ Back to docs](table_py_docs.md)

### `Union`

```
from enum import Enum
from typing import Optional, Union, Any

```

[↑ Back to docs](table_py_docs.md)

### `Unknown`

```
        else:
            raise InfinityException(ErrorCode.INVALID_EXPLAIN_TYPE, "Unknown explain type")

```

[↑ Back to docs](table_py_docs.md)

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](table_py_docs.md)


## V

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](table_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](table_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](table_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](table_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](table_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](table_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
