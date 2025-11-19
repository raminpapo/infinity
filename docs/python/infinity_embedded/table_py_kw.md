# Keywords Index: table.py

**Source:** `python/infinity_embedded/table.py`
**Total Keywords:** 87

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](table_py_docs.md)

### `All`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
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
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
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

from infinity_embedded.common import InfinityException, INSERT_DATA
from infinity_embedded.embedded_infinity_ext import ExplainType as LocalExplainTy...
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

    def to_local_ttype(self):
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

from enum import Enum

```

[↑ Back to docs](table_py_docs.md)

### `ErrorCode`

```
from infinity_embedded.embedded_infinity_ext import ExplainType as LocalExplainType
from infinity_embedded.errors import ErrorCode

```

[↑ Back to docs](table_py_docs.md)

### `ExplainType`

```
from infinity_embedded.common import InfinityException, INSERT_DATA
from infinity_embedded.embedded_infinity_ext import ExplainType as LocalExplainTyp...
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
            return LocalExplainType.kAst
        elif self is ExplainType.Analyze:
            return LocalExplainType.kAnalyze
```

[↑ Back to docs](table_py_docs.md)

### `else`

```
            return LocalExplainType.kFragment
        else:
            raise InfinityException(ErrorCode.INVALID_EXPLAIN_TYPE, "Unknown explain type"...
```

[↑ Back to docs](table_py_docs.md)

### `embedded_infinity_ext`

```
from infinity_embedded.common import InfinityException, INSERT_DATA
from infinity_embedded.embedded_infinity_ext import ExplainType as LocalExplainTyp...
```

[↑ Back to docs](table_py_docs.md)

### `enum`

```

from enum import Enum

```

[↑ Back to docs](table_py_docs.md)

### `errors`

```
from infinity_embedded.embedded_infinity_ext import ExplainType as LocalExplainType
from infinity_embedded.errors import ErrorCode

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

from infinity_embedded.common import InfinityException, INSERT_DATA
from infinity_embedded.embedded_infinity_ext import ExplainType as LocalExplainTy...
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
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](table_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](table_py_docs.md)

### `InfinityException`

```

from infinity_embedded.common import InfinityException, INSERT_DATA
from infinity_embedded.embedded_infinity_ext import ExplainType as LocalExplainTy...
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

from enum import Enum

```

[↑ Back to docs](table_py_docs.md)

### `infinity_embedded`

```

from infinity_embedded.common import InfinityException, INSERT_DATA
from infinity_embedded.embedded_infinity_ext import ExplainType as LocalExplainTy...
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

### `LocalExplainType`

```
from infinity_embedded.common import InfinityException, INSERT_DATA
from infinity_embedded.embedded_infinity_ext import ExplainType as LocalExplainTyp...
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
    Ast = 2
    UnOpt = 3
    Opt = 4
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

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_py_docs.md)

### `reserved`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](table_py_docs.md)

### `return`

```
        if self is ExplainType.Ast:
            return LocalExplainType.kAst
        elif self is ExplainType.Analyze:
```

[↑ Back to docs](table_py_docs.md)

### `rights`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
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

    def to_local_ttype(self):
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

### `to_local_ttype`

```

    def to_local_ttype(self):
        if self is ExplainType.Ast:
```

[↑ Back to docs](table_py_docs.md)

### `type`

```

    def to_local_ttype(self):
        if self is ExplainType.Ast:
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
