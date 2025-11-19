# Keywords Index: utils.py

**Source:** `python/infinity_embedded/utils.py`
**Total Keywords:** 89

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](utils_py_docs.md)

### `All`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](utils_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_py_docs.md)

### `add`

```
        return "or"
    elif binary_expr_key == "add":
        return "+"
```

[↑ Back to docs](utils_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](utils_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](utils_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](utils_py_docs.md)

### `binary`

```

def binary_exp_to_paser_exp(binary_expr_key) -> str:
    if binary_expr_key == "eq":
```

[↑ Back to docs](utils_py_docs.md)

### `binary_exp_to_paser_exp`

```

def binary_exp_to_paser_exp(binary_expr_key) -> str:
    if binary_expr_key == "eq":
```

[↑ Back to docs](utils_py_docs.md)

### `binary_expr_key`

```

def binary_exp_to_paser_exp(binary_expr_key) -> str:
    if binary_expr_key == "eq":
```

[↑ Back to docs](utils_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](utils_py_docs.md)

### `Copyright`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](utils_py_docs.md)

### `common`

```
import warnings
from infinity_embedded.common import InfinityException
from infinity_embedded.errors import ErrorCode
```

[↑ Back to docs](utils_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](utils_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](utils_py_docs.md)


## D

### `DeprecationWarning`

```
def deprecated_api(message):
    warnings.warn(message, DeprecationWarning, stacklevel=2)

```

[↑ Back to docs](utils_py_docs.md)

### `def`

```

def binary_exp_to_paser_exp(binary_expr_key) -> str:
    if binary_expr_key == "eq":
```

[↑ Back to docs](utils_py_docs.md)

### `deprecated_api`

```

def deprecated_api(message):
    warnings.warn(message, DeprecationWarning, stacklevel=2)
```

[↑ Back to docs](utils_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](utils_py_docs.md)

### `div`

```
        return "*"
    elif binary_expr_key == "div":
        return "/"
```

[↑ Back to docs](utils_py_docs.md)


## E

### `ErrorCode`

```
from infinity_embedded.common import InfinityException
from infinity_embedded.errors import ErrorCode

```

[↑ Back to docs](utils_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](utils_py_docs.md)

### `elif`

```
        return "="
    elif binary_expr_key == "gt":
        return ">"
```

[↑ Back to docs](utils_py_docs.md)

### `else`

```
        return binary_expr_key
    else:
        raise InfinityException(ErrorCode.INVALID_EXPRESSION, f"unknown binary expression: {binary_expr_key}"...
```

[↑ Back to docs](utils_py_docs.md)

### `errors`

```
from infinity_embedded.common import InfinityException
from infinity_embedded.errors import ErrorCode

```

[↑ Back to docs](utils_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](utils_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](utils_py_docs.md)

### `expression`

```
    else:
        raise InfinityException(ErrorCode.INVALID_EXPRESSION, f"unknown binary expression: {binary_expr_key}")

```

[↑ Back to docs](utils_py_docs.md)


## F

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](utils_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](utils_py_docs.md)

### `from`

```
import warnings
from infinity_embedded.common import InfinityException
from infinity_embedded.errors import ErrorCode
```

[↑ Back to docs](utils_py_docs.md)


## G

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](utils_py_docs.md)

### `gte`

```
        return "<"
    elif binary_expr_key == "gte":
        return ">="
```

[↑ Back to docs](utils_py_docs.md)


## H

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](utils_py_docs.md)


## I

### `INVALID_EXPRESSION`

```
    else:
        raise InfinityException(ErrorCode.INVALID_EXPRESSION, f"unknown binary expression: {binary_expr_key}")

```

[↑ Back to docs](utils_py_docs.md)

### `Inc`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](utils_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](utils_py_docs.md)

### `InfinityException`

```
import warnings
from infinity_embedded.common import InfinityException
from infinity_embedded.errors import ErrorCode
```

[↑ Back to docs](utils_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](utils_py_docs.md)

### `import`

```

import warnings
from infinity_embedded.common import InfinityException
```

[↑ Back to docs](utils_py_docs.md)

### `infinity_embedded`

```
import warnings
from infinity_embedded.common import InfinityException
from infinity_embedded.errors import ErrorCode
```

[↑ Back to docs](utils_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](utils_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](utils_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](utils_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](utils_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](utils_py_docs.md)

### `lte`

```
        return ">="
    elif binary_expr_key == "lte":
        return "<="
```

[↑ Back to docs](utils_py_docs.md)


## M

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](utils_py_docs.md)

### `message`

```

def deprecated_api(message):
    warnings.warn(message, DeprecationWarning, stacklevel=2)
```

[↑ Back to docs](utils_py_docs.md)

### `mod`

```
        return "/"
    elif binary_expr_key == "mod":
        return "%"
```

[↑ Back to docs](utils_py_docs.md)

### `mul`

```
        return "-"
    elif binary_expr_key == "mul":
        return "*"
```

[↑ Back to docs](utils_py_docs.md)


## N

### `neq`

```
        return "<="
    elif binary_expr_key == "neq":
        return "!="
```

[↑ Back to docs](utils_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](utils_py_docs.md)


## O

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](utils_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](utils_py_docs.md)


## P

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](utils_py_docs.md)


## R

### `raise`

```
    else:
        raise InfinityException(ErrorCode.INVALID_EXPRESSION, f"unknown binary expression: {binary_expr_key}")

```

[↑ Back to docs](utils_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_py_docs.md)

### `reserved`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](utils_py_docs.md)

### `return`

```
    if binary_expr_key == "eq":
        return "="
    elif binary_expr_key == "gt":
```

[↑ Back to docs](utils_py_docs.md)

### `rights`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](utils_py_docs.md)


## S

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](utils_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](utils_py_docs.md)

### `stacklevel`

```
def deprecated_api(message):
    warnings.warn(message, DeprecationWarning, stacklevel=2)

```

[↑ Back to docs](utils_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](utils_py_docs.md)

### `sub`

```
        return "+"
    elif binary_expr_key == "sub":
        return "-"
```

[↑ Back to docs](utils_py_docs.md)


## T

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](utils_py_docs.md)

### `trunc`

```
        return "%"
    elif binary_expr_key == "trunc":
        return binary_expr_key
```

[↑ Back to docs](utils_py_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_py_docs.md)

### `unknown`

```
    else:
        raise InfinityException(ErrorCode.INVALID_EXPRESSION, f"unknown binary expression: {binary_expr_key}")

```

[↑ Back to docs](utils_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](utils_py_docs.md)


## V

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](utils_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](utils_py_docs.md)

### `warn`

```

import warnings
from infinity_embedded.common import InfinityException
```

[↑ Back to docs](utils_py_docs.md)

### `warnings`

```

import warnings
from infinity_embedded.common import InfinityException
```

[↑ Back to docs](utils_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](utils_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](utils_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](utils_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](utils_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
