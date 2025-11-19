# Keywords Index: connection_pool.py

**Source:** `python/infinity_sdk/infinity/connection_pool.py`
**Total Keywords:** 110

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `All`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](connection_pool_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](connection_pool_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](connection_pool_py_docs.md)

### `allowed`

```
        """
        Note: User is allowed to release a connection not created by ConnectionPool, or not releasing(due to exception or some other reaso...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](connection_pool_py_docs.md)

### `append`

```
        infinity_coon = infinity.connect(self.uri_)
        self.free_pool_.append(infinity_coon)

```

[↑ Back to docs](connection_pool_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](connection_pool_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `been`

```
            if (self.free_pool_.count(conn)):
                raise Exception("the connection has been released")
            if (len(self.free_pool_)...
```

[↑ Back to docs](connection_pool_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `ConnectionPool`

```

class ConnectionPool(object):
    def __init__(self, uri=NetworkAddress("127.0.0.1", 23817), max_size=16):
```

[↑ Back to docs](connection_pool_py_docs.md)

### `Copyright`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](connection_pool_py_docs.md)

### `class`

```

class ConnectionPool(object):
    def __init__(self, uri=NetworkAddress("127.0.0.1", 23817), max_size=16):
```

[↑ Back to docs](connection_pool_py_docs.md)

### `clear`

```
            conn.disconnect()
        self.free_pool_.clear()

```

[↑ Back to docs](connection_pool_py_docs.md)

### `common`

```
import infinity
from infinity.common import NetworkAddress
import logging
```

[↑ Back to docs](connection_pool_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `conn`

```
        for i in range(max_size):
            self._create_conn()

```

[↑ Back to docs](connection_pool_py_docs.md)

### `connect`

```
    def _create_conn(self):
        infinity_coon = infinity.connect(self.uri_)
        self.free_pool_.append(infinity_coon)
```

[↑ Back to docs](connection_pool_py_docs.md)

### `connection`

```
        """
        Note: User is allowed to release a connection not created by ConnectionPool, or not releasing(due to exception or some other reaso...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](connection_pool_py_docs.md)

### `count`

```
        with self.lock_:
            if (self.free_pool_.count(conn)):
                raise Exception("the connection has been released")
```

[↑ Back to docs](connection_pool_py_docs.md)

### `created`

```
        """
        Note: User is allowed to release a connection not created by ConnectionPool, or not releasing(due to exception or some other reaso...
```

[↑ Back to docs](connection_pool_py_docs.md)


## D

### `debug`

```
            conn = self.free_pool_.pop()
            logging.debug("get_conn")
            return conn
```

[↑ Back to docs](connection_pool_py_docs.md)

### `def`

```
class ConnectionPool(object):
    def __init__(self, uri=NetworkAddress("127.0.0.1", 23817), max_size=16):
        self.uri_ = uri
```

[↑ Back to docs](connection_pool_py_docs.md)

### `destroy`

```
    def _del__(self):
        self.destroy()

```

[↑ Back to docs](connection_pool_py_docs.md)

### `disconnect`

```
        for conn in iter(self.free_pool_):
            conn.disconnect()
        self.free_pool_.clear()
```

[↑ Back to docs](connection_pool_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `due`

```
        """
        Note: User is allowed to release a connection not created by ConnectionPool, or not releasing(due to exception or some other reaso...
```

[↑ Back to docs](connection_pool_py_docs.md)


## E

### `Exception`

```
            if (self.free_pool_.count(conn)):
                raise Exception("the connection has been released")
            if (len(self.free_pool_)...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `exception`

```
        """
        Note: User is allowed to release a connection not created by ConnectionPool, or not releasing(due to exception or some other reaso...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](connection_pool_py_docs.md)


## F

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `free_pool_`

```
        self.max_size_ = max_size
        self.free_pool_ = []
        self.lock_ = Lock()
```

[↑ Back to docs](connection_pool_py_docs.md)

### `from`

```

from threading import Lock
import infinity
```

[↑ Back to docs](connection_pool_py_docs.md)


## G

### `get_conn`

```

    def get_conn(self):
        with self.lock_:
```

[↑ Back to docs](connection_pool_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](connection_pool_py_docs.md)


## H

### `has`

```
            if (self.free_pool_.count(conn)):
                raise Exception("the connection has been released")
            if (len(self.free_pool_)...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](connection_pool_py_docs.md)


## I

### `Inc`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](connection_pool_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](connection_pool_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `import`

```

from threading import Lock
import infinity
```

[↑ Back to docs](connection_pool_py_docs.md)

### `infinity`

```
from threading import Lock
import infinity
from infinity.common import NetworkAddress
```

[↑ Back to docs](connection_pool_py_docs.md)

### `infinity_coon`

```
    def _create_conn(self):
        infinity_coon = infinity.connect(self.uri_)
        self.free_pool_.append(infinity_coon)
```

[↑ Back to docs](connection_pool_py_docs.md)

### `iter`

```
    def destroy(self):
        for conn in iter(self.free_pool_):
            conn.disconnect()
```

[↑ Back to docs](connection_pool_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](connection_pool_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](connection_pool_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](connection_pool_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](connection_pool_py_docs.md)

### `Lock`

```

from threading import Lock
import infinity
```

[↑ Back to docs](connection_pool_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](connection_pool_py_docs.md)

### `len`

```
        with self.lock_:
            if (len(self.free_pool_) == 0):
                self._create_conn()
```

[↑ Back to docs](connection_pool_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](connection_pool_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](connection_pool_py_docs.md)

### `lock_`

```
        self.free_pool_ = []
        self.lock_ = Lock()
        for i in range(max_size):
```

[↑ Back to docs](connection_pool_py_docs.md)

### `logging`

```
from infinity.common import NetworkAddress
import logging

```

[↑ Back to docs](connection_pool_py_docs.md)


## M

### `max_size`

```
class ConnectionPool(object):
    def __init__(self, uri=NetworkAddress("127.0.0.1", 23817), max_size=16):
        self.uri_ = uri
```

[↑ Back to docs](connection_pool_py_docs.md)

### `max_size_`

```
        self.uri_ = uri
        self.max_size_ = max_size
        self.free_pool_ = []
```

[↑ Back to docs](connection_pool_py_docs.md)

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](connection_pool_py_docs.md)


## N

### `NetworkAddress`

```
import infinity
from infinity.common import NetworkAddress
import logging
```

[↑ Back to docs](connection_pool_py_docs.md)

### `Note`

```
        """
        Note: User is allowed to release a connection not created by ConnectionPool, or not releasing(due to exception or some other reaso...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](connection_pool_py_docs.md)


## O

### `object`

```

class ConnectionPool(object):
    def __init__(self, uri=NetworkAddress("127.0.0.1", 23817), max_size=16):
```

[↑ Back to docs](connection_pool_py_docs.md)

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](connection_pool_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](connection_pool_py_docs.md)

### `other`

```
        """
        Note: User is allowed to release a connection not created by ConnectionPool, or not releasing(due to exception or some other reaso...
```

[↑ Back to docs](connection_pool_py_docs.md)


## P

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `pop`

```
                self._create_conn()
            conn = self.free_pool_.pop()
            logging.debug("get_conn")
```

[↑ Back to docs](connection_pool_py_docs.md)


## R

### `raise`

```
            if (self.free_pool_.count(conn)):
                raise Exception("the connection has been released")
            if (len(self.free_pool_)...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `range`

```
        self.lock_ = Lock()
        for i in range(max_size):
            self._create_conn()
```

[↑ Back to docs](connection_pool_py_docs.md)

### `reasons`

```
        """
        Note: User is allowed to release a connection not created by ConnectionPool, or not releasing(due to exception or some other reaso...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `release`

```

    def release_conn(self, conn):
        """
```

[↑ Back to docs](connection_pool_py_docs.md)

### `release_conn`

```

    def release_conn(self, conn):
        """
```

[↑ Back to docs](connection_pool_py_docs.md)

### `released`

```
            if (self.free_pool_.count(conn)):
                raise Exception("the connection has been released")
            if (len(self.free_pool_)...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `releasing`

```
        """
        Note: User is allowed to release a connection not created by ConnectionPool, or not releasing(due to exception or some other reaso...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](connection_pool_py_docs.md)

### `reserved`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](connection_pool_py_docs.md)

### `return`

```
            logging.debug("get_conn")
            return conn

```

[↑ Back to docs](connection_pool_py_docs.md)

### `rights`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](connection_pool_py_docs.md)


## S

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `self`

```
class ConnectionPool(object):
    def __init__(self, uri=NetworkAddress("127.0.0.1", 23817), max_size=16):
        self.uri_ = uri
```

[↑ Back to docs](connection_pool_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](connection_pool_py_docs.md)

### `some`

```
        """
        Note: User is allowed to release a connection not created by ConnectionPool, or not releasing(due to exception or some other reaso...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](connection_pool_py_docs.md)


## T

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](connection_pool_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `threading`

```

from threading import Lock
import infinity
```

[↑ Back to docs](connection_pool_py_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](connection_pool_py_docs.md)

### `User`

```
        """
        Note: User is allowed to release a connection not created by ConnectionPool, or not releasing(due to exception or some other reaso...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](connection_pool_py_docs.md)

### `uri`

```
class ConnectionPool(object):
    def __init__(self, uri=NetworkAddress("127.0.0.1", 23817), max_size=16):
        self.uri_ = uri
```

[↑ Back to docs](connection_pool_py_docs.md)

### `uri_`

```
    def __init__(self, uri=NetworkAddress("127.0.0.1", 23817), max_size=16):
        self.uri_ = uri
        self.max_size_ = max_size
```

[↑ Back to docs](connection_pool_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](connection_pool_py_docs.md)


## V

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](connection_pool_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](connection_pool_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](connection_pool_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](connection_pool_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](connection_pool_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](connection_pool_py_docs.md)


## _

### `__init__`

```
class ConnectionPool(object):
    def __init__(self, uri=NetworkAddress("127.0.0.1", 23817), max_size=16):
        self.uri_ = uri
```

[↑ Back to docs](connection_pool_py_docs.md)

### `_create_conn`

```
        for i in range(max_size):
            self._create_conn()

```

[↑ Back to docs](connection_pool_py_docs.md)

### `_del__`

```

    def _del__(self):
        self.destroy()
```

[↑ Back to docs](connection_pool_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
