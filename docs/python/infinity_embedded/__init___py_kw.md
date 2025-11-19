# Keywords Index: __init__.py

**Source:** `python/infinity_embedded/__init__.py`
**Total Keywords:** 89

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](__init___py_docs.md)

### `All`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](__init___py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](__init___py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](__init___py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](__init___py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](__init___py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](__init___py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](__init___py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](__init___py_docs.md)

### `Copyright`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](__init___py_docs.md)

### `common`

```

from infinity_embedded.common import URI, NetworkAddress, LOCAL_HOST, LOCAL_INFINITY_PATH, InfinityException, \
    LOCAL_INFINITY_CONFIG_PATH
```

[↑ Back to docs](__init___py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](__init___py_docs.md)

### `config_path`

```

def connect(uri=LOCAL_INFINITY_PATH, config_path=LOCAL_INFINITY_CONFIG_PATH) -> InfinityConnection:
    if isinstance(uri, str) and len(uri) != 0:
```

[↑ Back to docs](__init___py_docs.md)

### `connect`

```

def connect(uri=LOCAL_INFINITY_PATH, config_path=LOCAL_INFINITY_CONFIG_PATH) -> InfinityConnection:
    if isinstance(uri, str) and len(uri) != 0:
```

[↑ Back to docs](__init___py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](__init___py_docs.md)


## D

### `def`

```

def connect(uri=LOCAL_INFINITY_PATH, config_path=LOCAL_INFINITY_CONFIG_PATH) -> InfinityConnection:
    if isinstance(uri, str) and len(uri) != 0:
```

[↑ Back to docs](__init___py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](__init___py_docs.md)


## E

### `ErrorCode`

```
from infinity_embedded.local_infinity.infinity import LocalInfinityConnection
from infinity_embedded.errors import ErrorCode

```

[↑ Back to docs](__init___py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](__init___py_docs.md)

### `else`

```
        return LocalInfinityConnection(uri, config_path)
    else:
        raise InfinityException(ErrorCode.INVALID_SERVER_ADDRESS, f"Unknown uri: {u...
```

[↑ Back to docs](__init___py_docs.md)

### `errors`

```
from infinity_embedded.local_infinity.infinity import LocalInfinityConnection
from infinity_embedded.errors import ErrorCode

```

[↑ Back to docs](__init___py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](__init___py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](__init___py_docs.md)


## F

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](__init___py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](__init___py_docs.md)

### `from`

```

from infinity_embedded.common import URI, NetworkAddress, LOCAL_HOST, LOCAL_INFINITY_PATH, InfinityException, \
    LOCAL_INFINITY_CONFIG_PATH
```

[↑ Back to docs](__init___py_docs.md)


## G

### `get_distribution`

```
# import pkg_resources
# __version__ = pkg_resources.get_distribution("infinity_sdk").version

```

[↑ Back to docs](__init___py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](__init___py_docs.md)


## H

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](__init___py_docs.md)


## I

### `INVALID_SERVER_ADDRESS`

```
    else:
        raise InfinityException(ErrorCode.INVALID_SERVER_ADDRESS, f"Unknown uri: {uri}")

```

[↑ Back to docs](__init___py_docs.md)

### `Inc`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](__init___py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](__init___py_docs.md)

### `InfinityConnection`

```
    LOCAL_INFINITY_CONFIG_PATH
from infinity_embedded.infinity import InfinityConnection
from infinity_embedded.local_infinity.infinity import LocalIn...
```

[↑ Back to docs](__init___py_docs.md)

### `InfinityException`

```

from infinity_embedded.common import URI, NetworkAddress, LOCAL_HOST, LOCAL_INFINITY_PATH, InfinityException, \
    LOCAL_INFINITY_CONFIG_PATH
```

[↑ Back to docs](__init___py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](__init___py_docs.md)

### `import`

```

# import importlib.metadata
#
```

[↑ Back to docs](__init___py_docs.md)

### `importlib`

```

# import importlib.metadata
#
```

[↑ Back to docs](__init___py_docs.md)

### `infinity`

```
#
# __version__ = importlib.metadata.version("infinity_sdk")

```

[↑ Back to docs](__init___py_docs.md)

### `infinity_embedded`

```

from infinity_embedded.common import URI, NetworkAddress, LOCAL_HOST, LOCAL_INFINITY_PATH, InfinityException, \
    LOCAL_INFINITY_CONFIG_PATH
```

[↑ Back to docs](__init___py_docs.md)

### `infinity_sdk`

```
#
# __version__ = importlib.metadata.version("infinity_sdk")

```

[↑ Back to docs](__init___py_docs.md)

### `isinstance`

```
def connect(uri=LOCAL_INFINITY_PATH, config_path=LOCAL_INFINITY_CONFIG_PATH) -> InfinityConnection:
    if isinstance(uri, str) and len(uri) != 0:
   ...
```

[↑ Back to docs](__init___py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](__init___py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](__init___py_docs.md)

### `LOCAL_HOST`

```

from infinity_embedded.common import URI, NetworkAddress, LOCAL_HOST, LOCAL_INFINITY_PATH, InfinityException, \
    LOCAL_INFINITY_CONFIG_PATH
```

[↑ Back to docs](__init___py_docs.md)

### `LOCAL_INFINITY_CONFIG_PATH`

```
from infinity_embedded.common import URI, NetworkAddress, LOCAL_HOST, LOCAL_INFINITY_PATH, InfinityException, \
    LOCAL_INFINITY_CONFIG_PATH
from in...
```

[↑ Back to docs](__init___py_docs.md)

### `LOCAL_INFINITY_PATH`

```

from infinity_embedded.common import URI, NetworkAddress, LOCAL_HOST, LOCAL_INFINITY_PATH, InfinityException, \
    LOCAL_INFINITY_CONFIG_PATH
```

[↑ Back to docs](__init___py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](__init___py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](__init___py_docs.md)

### `LocalInfinityConnection`

```
from infinity_embedded.infinity import InfinityConnection
from infinity_embedded.local_infinity.infinity import LocalInfinityConnection
from infinity_...
```

[↑ Back to docs](__init___py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](__init___py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](__init___py_docs.md)

### `len`

```
def connect(uri=LOCAL_INFINITY_PATH, config_path=LOCAL_INFINITY_CONFIG_PATH) -> InfinityConnection:
    if isinstance(uri, str) and len(uri) != 0:
   ...
```

[↑ Back to docs](__init___py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](__init___py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](__init___py_docs.md)

### `local_infinity`

```
from infinity_embedded.infinity import InfinityConnection
from infinity_embedded.local_infinity.infinity import LocalInfinityConnection
from infinity_...
```

[↑ Back to docs](__init___py_docs.md)


## M

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](__init___py_docs.md)

### `metadata`

```

# import importlib.metadata
#
```

[↑ Back to docs](__init___py_docs.md)


## N

### `NetworkAddress`

```

from infinity_embedded.common import URI, NetworkAddress, LOCAL_HOST, LOCAL_INFINITY_PATH, InfinityException, \
    LOCAL_INFINITY_CONFIG_PATH
```

[↑ Back to docs](__init___py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](__init___py_docs.md)


## O

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](__init___py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](__init___py_docs.md)


## P

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](__init___py_docs.md)

### `pkg_resources`

```
import os
# import pkg_resources
# __version__ = pkg_resources.get_distribution("infinity_sdk").version
```

[↑ Back to docs](__init___py_docs.md)


## R

### `raise`

```
    else:
        raise InfinityException(ErrorCode.INVALID_SERVER_ADDRESS, f"Unknown uri: {uri}")

```

[↑ Back to docs](__init___py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](__init___py_docs.md)

### `reserved`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](__init___py_docs.md)

### `return`

```
    if isinstance(uri, str) and len(uri) != 0:
        return LocalInfinityConnection(uri, config_path)
    else:
```

[↑ Back to docs](__init___py_docs.md)

### `rights`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](__init___py_docs.md)


## S

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](__init___py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](__init___py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](__init___py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](__init___py_docs.md)


## T

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](__init___py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](__init___py_docs.md)


## U

### `URI`

```

from infinity_embedded.common import URI, NetworkAddress, LOCAL_HOST, LOCAL_INFINITY_PATH, InfinityException, \
    LOCAL_INFINITY_CONFIG_PATH
```

[↑ Back to docs](__init___py_docs.md)

### `Unknown`

```
    else:
        raise InfinityException(ErrorCode.INVALID_SERVER_ADDRESS, f"Unknown uri: {uri}")

```

[↑ Back to docs](__init___py_docs.md)

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](__init___py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](__init___py_docs.md)

### `uri`

```

def connect(uri=LOCAL_INFINITY_PATH, config_path=LOCAL_INFINITY_CONFIG_PATH) -> InfinityConnection:
    if isinstance(uri, str) and len(uri) != 0:
```

[↑ Back to docs](__init___py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](__init___py_docs.md)


## V

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](__init___py_docs.md)

### `version`

```
#
# __version__ = importlib.metadata.version("infinity_sdk")

```

[↑ Back to docs](__init___py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](__init___py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](__init___py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](__init___py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](__init___py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](__init___py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](__init___py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](__init___py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
