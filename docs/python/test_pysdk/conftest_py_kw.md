# Keywords Index: conftest.py

**Source:** `python/test_pysdk/conftest.py`
**Total Keywords:** 170

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](conftest_py_docs.md)

### `All`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](conftest_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](conftest_py_docs.md)

### `abspath`

```

current_path = os.path.abspath(os.path.dirname(__file__))
parent = os.path.join(os.getcwd(), os.pardir)
```

[↑ Back to docs](conftest_py_docs.md)

### `access`

```
        default=False,
        help="Run integration tests (requires S3 buckets to be setup with access)",
    )
```

[↑ Back to docs](conftest_py_docs.md)

### `action`

```
        "--run-integration",
        action="store_true",
        default=False,
```

[↑ Back to docs](conftest_py_docs.md)

### `add_marker`

```
        if mark in item.keywords:
            item.add_marker(skipper)

```

[↑ Back to docs](conftest_py_docs.md)

### `addoption`

```

def pytest_addoption(parser):
    parser.addoption(
```

[↑ Back to docs](conftest_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](conftest_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](conftest_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](conftest_py_docs.md)

### `api`

```
        default=False,
        help="Run http api infinity tests (default is remote)",
    )
```

[↑ Back to docs](conftest_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](conftest_py_docs.md)

### `asctime`

```
        level=logging.INFO,
        format="%(asctime)s %(levelname)s %(process)d-%(thread)d %(name)s %(message)s",
        datefmt="%Y-%m-%d %H:%M:%S...
```

[↑ Back to docs](conftest_py_docs.md)

### `assert`

```
    res = ThriftInfinityClient(common_values.TEST_LOCAL_HOST).disconnect()
    assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](conftest_py_docs.md)

### `autouse`

```

@pytest.fixture(scope="function", autouse=False)
def get_infinity_connection_pool():
```

[↑ Back to docs](conftest_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](conftest_py_docs.md)

### `buckets`

```
        default=False,
        help="Run integration tests (requires S3 buckets to be setup with access)",
    )
```

[↑ Back to docs](conftest_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](conftest_py_docs.md)

### `ConnectionPool`

```
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.connection_pool import ConnectionPool

```

[↑ Back to docs](conftest_py_docs.md)

### `Copyright`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](conftest_py_docs.md)

### `check_data`

```
@pytest.fixture(scope="class")
def check_data(request):
    file_name = request.param["file_name"]
```

[↑ Back to docs](conftest_py_docs.md)

### `class`

```

@pytest.fixture(scope="class")
def check_data(request):
```

[↑ Back to docs](conftest_py_docs.md)

### `client`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.connection_pool import ConnectionPo...
```

[↑ Back to docs](conftest_py_docs.md)

### `common`

```

from common import common_values

```

[↑ Back to docs](conftest_py_docs.md)

### `common_values`

```

from common import common_values

```

[↑ Back to docs](conftest_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](conftest_py_docs.md)

### `config`

```

def pytest_configure():
    logging.basicConfig(
```

[↑ Back to docs](conftest_py_docs.md)

### `connect`

```
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.connection_pool import ConnectionPool

```

[↑ Back to docs](conftest_py_docs.md)

### `connect_infinity`

```
@pytest.fixture(scope="function")
def connect_infinity():
    return infinity.connect(common_values.TEST_LOCAL_HOST)
```

[↑ Back to docs](conftest_py_docs.md)

### `connection_pool`

```
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.connection_pool import ConnectionPool

```

[↑ Back to docs](conftest_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](conftest_py_docs.md)

### `current_path`

```

current_path = os.path.abspath(os.path.dirname(__file__))
parent = os.path.join(os.getcwd(), os.pardir)
```

[↑ Back to docs](conftest_py_docs.md)

### `current_python_path`

```
local_infinity_path = os.path.abspath(pparent)
current_python_path = os.path.abspath(pparent) + '/python'

```

[↑ Back to docs](conftest_py_docs.md)


## D

### `data_dir`

```
    file_name = request.param["file_name"]
    data_dir = request.param["data_dir"]
    # path not exists
```

[↑ Back to docs](conftest_py_docs.md)

### `datefmt`

```
        format="%(asctime)s %(levelname)s %(process)d-%(thread)d %(name)s %(message)s",
        datefmt="%Y-%m-%d %H:%M:%S",
    )
```

[↑ Back to docs](conftest_py_docs.md)

### `def`

```

def pytest_configure():
    logging.basicConfig(
```

[↑ Back to docs](conftest_py_docs.md)

### `default`

```

    yield infinity_obj.get_database("default_db")

```

[↑ Back to docs](conftest_py_docs.md)

### `default_db`

```

    yield infinity_obj.get_database("default_db")

```

[↑ Back to docs](conftest_py_docs.md)

### `destroy`

```
    yield connection_pool
    connection_pool.destroy()

```

[↑ Back to docs](conftest_py_docs.md)

### `dirname`

```

current_path = os.path.abspath(os.path.dirname(__file__))
parent = os.path.join(os.getcwd(), os.pardir)
```

[↑ Back to docs](conftest_py_docs.md)

### `disable_items_with_mark`

```

def disable_items_with_mark(items, mark, reason):
    skipper = pytest.mark.skip(reason=reason)
```

[↑ Back to docs](conftest_py_docs.md)

### `disconnect`

```
@pytest.fixture(scope="function")
def disconnect_infinity():
    res = ThriftInfinityClient(common_values.TEST_LOCAL_HOST).disconnect()
```

[↑ Back to docs](conftest_py_docs.md)

### `disconnect_infinity`

```
@pytest.fixture(scope="function")
def disconnect_infinity():
    res = ThriftInfinityClient(common_values.TEST_LOCAL_HOST).disconnect()
```

[↑ Back to docs](conftest_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](conftest_py_docs.md)


## E

### `ErrorCode`

```
import pytest
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
```

[↑ Back to docs](conftest_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](conftest_py_docs.md)

### `else`

```
def get_infinity_db_param(request):
    uri = request.param if hasattr(request, 'param') else common_values.TEST_LOCAL_HOST
    # connect
```

[↑ Back to docs](conftest_py_docs.md)

### `error_code`

```
    res = ThriftInfinityClient(common_values.TEST_LOCAL_HOST).disconnect()
    assert res.error_code == ErrorCode.OK

```

[↑ Back to docs](conftest_py_docs.md)

### `errors`

```
import pytest
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
```

[↑ Back to docs](conftest_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](conftest_py_docs.md)

### `exist_ok`

```
    if not os.path.exists(data_dir):
        os.makedirs(data_dir, exist_ok=True)
        return False
```

[↑ Back to docs](conftest_py_docs.md)

### `exists`

```
    data_dir = request.param["data_dir"]
    # path not exists
    if not os.path.exists(data_dir):
```

[↑ Back to docs](conftest_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](conftest_py_docs.md)


## F

### `False`

```

@pytest.fixture(scope="function", autouse=False)
def get_infinity_connection_pool():
```

[↑ Back to docs](conftest_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](conftest_py_docs.md)

### `file_name`

```
def check_data(request):
    file_name = request.param["file_name"]
    data_dir = request.param["data_dir"]
```

[↑ Back to docs](conftest_py_docs.md)

### `fixture`

```

@pytest.fixture(scope="function")
def connect_infinity():
```

[↑ Back to docs](conftest_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](conftest_py_docs.md)

### `format`

```
        level=logging.INFO,
        format="%(asctime)s %(levelname)s %(process)d-%(thread)d %(name)s %(message)s",
        datefmt="%Y-%m-%d %H:%M:%S...
```

[↑ Back to docs](conftest_py_docs.md)

### `from`

```
import pytest
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
```

[↑ Back to docs](conftest_py_docs.md)

### `function`

```

@pytest.fixture(scope="function")
def connect_infinity():
```

[↑ Back to docs](conftest_py_docs.md)


## G

### `get_database`

```

    yield infinity_obj.get_database("default_db")

```

[↑ Back to docs](conftest_py_docs.md)

### `get_infinity_connection_pool`

```
@pytest.fixture(scope="function", autouse=False)
def get_infinity_connection_pool():
    connection_pool = ConnectionPool(common_values.TEST_LOCAL_HOS...
```

[↑ Back to docs](conftest_py_docs.md)

### `get_infinity_db`

```
@pytest.fixture(scope="function")
def get_infinity_db_param(request):
    uri = request.param if hasattr(request, 'param') else common_values.TEST_LOC...
```

[↑ Back to docs](conftest_py_docs.md)

### `get_infinity_db_param`

```
@pytest.fixture(scope="function")
def get_infinity_db_param(request):
    uri = request.param if hasattr(request, 'param') else common_values.TEST_LOC...
```

[↑ Back to docs](conftest_py_docs.md)

### `getcwd`

```
current_path = os.path.abspath(os.path.dirname(__file__))
parent = os.path.join(os.getcwd(), os.pardir)
pparent = os.path.join(parent, os.pardir)
```

[↑ Back to docs](conftest_py_docs.md)

### `getoption`

```
def get_infinity_db(request):
    if request.config.getoption("--local-infinity"):
        uri = common_values.TEST_LOCAL_PATH
```

[↑ Back to docs](conftest_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](conftest_py_docs.md)


## H

### `hasattr`

```
def get_infinity_db_param(request):
    uri = request.param if hasattr(request, 'param') else common_values.TEST_LOCAL_HOST
    # connect
```

[↑ Back to docs](conftest_py_docs.md)

### `help`

```
        default=False,
        help="Run integration tests (requires S3 buckets to be setup with access)",
    )
```

[↑ Back to docs](conftest_py_docs.md)

### `http`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](conftest_py_docs.md)

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](conftest_py_docs.md)


## I

### `INFO`

```
    logging.basicConfig(
        level=logging.INFO,
        format="%(asctime)s %(levelname)s %(process)d-%(thread)d %(name)s %(message)s",
```

[↑ Back to docs](conftest_py_docs.md)

### `Inc`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](conftest_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](conftest_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](conftest_py_docs.md)

### `import`

```
# limitations under the License.
import os
import sys
```

[↑ Back to docs](conftest_py_docs.md)

### `infinity`

```
pparent = os.path.join(parent, os.pardir)
local_infinity_path = os.path.abspath(pparent)
current_python_path = os.path.abspath(pparent) + '/python'
```

[↑ Back to docs](conftest_py_docs.md)

### `infinity_obj`

```
    # connect
    infinity_obj = infinity.connect(uri)

```

[↑ Back to docs](conftest_py_docs.md)

### `integration`

```
    parser.addoption(
        "--run-integration",
        action="store_true",
```

[↑ Back to docs](conftest_py_docs.md)

### `item`

```

def disable_items_with_mark(items, mark, reason):
    skipper = pytest.mark.skip(reason=reason)
```

[↑ Back to docs](conftest_py_docs.md)

### `items`

```

def disable_items_with_mark(items, mark, reason):
    skipper = pytest.mark.skip(reason=reason)
```

[↑ Back to docs](conftest_py_docs.md)


## J

### `join`

```
current_path = os.path.abspath(os.path.dirname(__file__))
parent = os.path.join(os.getcwd(), os.pardir)
pparent = os.path.join(parent, os.pardir)
```

[↑ Back to docs](conftest_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](conftest_py_docs.md)

### `keywords`

```
    for item in items:
        if mark in item.keywords:
            item.add_marker(skipper)
```

[↑ Back to docs](conftest_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](conftest_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](conftest_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](conftest_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](conftest_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](conftest_py_docs.md)

### `level`

```
    logging.basicConfig(
        level=logging.INFO,
        format="%(asctime)s %(levelname)s %(process)d-%(thread)d %(name)s %(message)s",
```

[↑ Back to docs](conftest_py_docs.md)

### `levelname`

```
        level=logging.INFO,
        format="%(asctime)s %(levelname)s %(process)d-%(thread)d %(name)s %(message)s",
        datefmt="%Y-%m-%d %H:%M:%S...
```

[↑ Back to docs](conftest_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](conftest_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.
import os
```

[↑ Back to docs](conftest_py_docs.md)

### `local`

```
pparent = os.path.join(parent, os.pardir)
local_infinity_path = os.path.abspath(pparent)
current_python_path = os.path.abspath(pparent) + '/python'
```

[↑ Back to docs](conftest_py_docs.md)

### `local_infinity_path`

```
pparent = os.path.join(parent, os.pardir)
local_infinity_path = os.path.abspath(pparent)
current_python_path = os.path.abspath(pparent) + '/python'
```

[↑ Back to docs](conftest_py_docs.md)

### `logging`

```

import logging

```

[↑ Back to docs](conftest_py_docs.md)


## M

### `makedirs`

```
    if not os.path.exists(data_dir):
        os.makedirs(data_dir, exist_ok=True)
        return False
```

[↑ Back to docs](conftest_py_docs.md)

### `mark`

```

def disable_items_with_mark(items, mark, reason):
    skipper = pytest.mark.skip(reason=reason)
```

[↑ Back to docs](conftest_py_docs.md)

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](conftest_py_docs.md)

### `message`

```
        level=logging.INFO,
        format="%(asctime)s %(levelname)s %(process)d-%(thread)d %(name)s %(message)s",
        datefmt="%Y-%m-%d %H:%M:%S...
```

[↑ Back to docs](conftest_py_docs.md)


## N

### `name`

```
        level=logging.INFO,
        format="%(asctime)s %(levelname)s %(process)d-%(thread)d %(name)s %(message)s",
        datefmt="%Y-%m-%d %H:%M:%S...
```

[↑ Back to docs](conftest_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](conftest_py_docs.md)


## O

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](conftest_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](conftest_py_docs.md)


## P

### `param`

```
@pytest.fixture(scope="function")
def get_infinity_db_param(request):
    uri = request.param if hasattr(request, 'param') else common_values.TEST_LOC...
```

[↑ Back to docs](conftest_py_docs.md)

### `pardir`

```
current_path = os.path.abspath(os.path.dirname(__file__))
parent = os.path.join(os.getcwd(), os.pardir)
pparent = os.path.join(parent, os.pardir)
```

[↑ Back to docs](conftest_py_docs.md)

### `parent`

```
current_path = os.path.abspath(os.path.dirname(__file__))
parent = os.path.join(os.getcwd(), os.pardir)
pparent = os.path.join(parent, os.pardir)
```

[↑ Back to docs](conftest_py_docs.md)

### `parser`

```

def pytest_addoption(parser):
    parser.addoption(
```

[↑ Back to docs](conftest_py_docs.md)

### `path`

```

current_path = os.path.abspath(os.path.dirname(__file__))
parent = os.path.join(os.getcwd(), os.pardir)
```

[↑ Back to docs](conftest_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](conftest_py_docs.md)

### `pparent`

```
parent = os.path.join(os.getcwd(), os.pardir)
pparent = os.path.join(parent, os.pardir)
local_infinity_path = os.path.abspath(pparent)
```

[↑ Back to docs](conftest_py_docs.md)

### `print`

```

print(current_path, local_infinity_path)

```

[↑ Back to docs](conftest_py_docs.md)

### `process`

```
        level=logging.INFO,
        format="%(asctime)s %(levelname)s %(process)d-%(thread)d %(name)s %(message)s",
        datefmt="%Y-%m-%d %H:%M:%S...
```

[↑ Back to docs](conftest_py_docs.md)

### `pytest`

```

def pytest_configure():
    logging.basicConfig(
```

[↑ Back to docs](conftest_py_docs.md)

### `pytest_addoption`

```

def pytest_addoption(parser):
    parser.addoption(
```

[↑ Back to docs](conftest_py_docs.md)

### `pytest_configure`

```

def pytest_configure():
    logging.basicConfig(
```

[↑ Back to docs](conftest_py_docs.md)

### `python`

```
local_infinity_path = os.path.abspath(pparent)
current_python_path = os.path.abspath(pparent) + '/python'

```

[↑ Back to docs](conftest_py_docs.md)


## R

### `Run`

```
        default=False,
        help="Run integration tests (requires S3 buckets to be setup with access)",
    )
```

[↑ Back to docs](conftest_py_docs.md)

### `reason`

```

def disable_items_with_mark(items, mark, reason):
    skipper = pytest.mark.skip(reason=reason)
```

[↑ Back to docs](conftest_py_docs.md)

### `remote`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.connection_pool import ConnectionPo...
```

[↑ Back to docs](conftest_py_docs.md)

### `remote_thrift`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.connection_pool import ConnectionPo...
```

[↑ Back to docs](conftest_py_docs.md)

### `remove`

```
if local_infinity_path in sys.path:
    sys.path.remove(local_infinity_path)

```

[↑ Back to docs](conftest_py_docs.md)

### `request`

```
@pytest.fixture(scope="function")
def get_infinity_db_param(request):
    uri = request.param if hasattr(request, 'param') else common_values.TEST_LOC...
```

[↑ Back to docs](conftest_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](conftest_py_docs.md)

### `requires`

```
        default=False,
        help="Run integration tests (requires S3 buckets to be setup with access)",
    )
```

[↑ Back to docs](conftest_py_docs.md)

### `res`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](conftest_py_docs.md)

### `reserved`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](conftest_py_docs.md)

### `return`

```
def connect_infinity():
    return infinity.connect(common_values.TEST_LOCAL_HOST)

```

[↑ Back to docs](conftest_py_docs.md)

### `rights`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](conftest_py_docs.md)

### `run`

```
    parser.addoption(
        "--run-integration",
        action="store_true",
```

[↑ Back to docs](conftest_py_docs.md)


## S

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](conftest_py_docs.md)

### `Skipping`

```
    if request.config.getoption("--local-infinity"):
        pytest.skip("Skipping local-infinity test")
    
```

[↑ Back to docs](conftest_py_docs.md)

### `scope`

```

@pytest.fixture(scope="function")
def connect_infinity():
```

[↑ Back to docs](conftest_py_docs.md)

### `setup`

```
        default=False,
        help="Run integration tests (requires S3 buckets to be setup with access)",
    )
```

[↑ Back to docs](conftest_py_docs.md)

### `skip`

```
@pytest.fixture(scope="function")
def skip_if_local_infinity(request):
    if request.config.getoption("--local-infinity"):
```

[↑ Back to docs](conftest_py_docs.md)

### `skip_if_http`

```
@pytest.fixture(scope="function")
def skip_if_http(request):
    if request.config.getoption("--http"):
```

[↑ Back to docs](conftest_py_docs.md)

### `skip_if_local_infinity`

```
@pytest.fixture(scope="function")
def skip_if_local_infinity(request):
    if request.config.getoption("--local-infinity"):
```

[↑ Back to docs](conftest_py_docs.md)

### `skip_if_remote_infinity`

```
@pytest.fixture(scope="function")
def skip_if_remote_infinity(request):
    if not request.config.getoption("--local-infinity") and not request.config...
```

[↑ Back to docs](conftest_py_docs.md)

### `skipper`

```
def disable_items_with_mark(items, mark, reason):
    skipper = pytest.mark.skip(reason=reason)
    for item in items:
```

[↑ Back to docs](conftest_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](conftest_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](conftest_py_docs.md)

### `store_true`

```
        "--run-integration",
        action="store_true",
        default=False,
```

[↑ Back to docs](conftest_py_docs.md)

### `suffix`

```
@pytest.fixture
def suffix(request):
    if request.config.getoption("--http"):
```

[↑ Back to docs](conftest_py_docs.md)

### `sys`

```
import os
import sys

```

[↑ Back to docs](conftest_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
def connect_infinity():
    return infinity.connect(common_values.TEST_LOCAL_HOST)

```

[↑ Back to docs](conftest_py_docs.md)

### `TEST_LOCAL_PATH`

```
    if request.config.getoption("--local-infinity"):
        uri = common_values.TEST_LOCAL_PATH
    else:
```

[↑ Back to docs](conftest_py_docs.md)

### `ThriftInfinityClient`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.client import ThriftInfinityClient
from infinity.connection_pool import ConnectionPo...
```

[↑ Back to docs](conftest_py_docs.md)

### `True`

```
    if not os.path.exists(data_dir):
        os.makedirs(data_dir, exist_ok=True)
        return False
```

[↑ Back to docs](conftest_py_docs.md)

### `test`

```

def pytest_configure():
    logging.basicConfig(
```

[↑ Back to docs](conftest_py_docs.md)

### `tests`

```
        default=False,
        help="Run integration tests (requires S3 buckets to be setup with access)",
    )
```

[↑ Back to docs](conftest_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](conftest_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](conftest_py_docs.md)

### `thread`

```
        level=logging.INFO,
        format="%(asctime)s %(levelname)s %(process)d-%(thread)d %(name)s %(message)s",
        datefmt="%Y-%m-%d %H:%M:%S...
```

[↑ Back to docs](conftest_py_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](conftest_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](conftest_py_docs.md)

### `uri`

```
def get_infinity_db_param(request):
    uri = request.param if hasattr(request, 'param') else common_values.TEST_LOCAL_HOST
    # connect
```

[↑ Back to docs](conftest_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](conftest_py_docs.md)


## V

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](conftest_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](conftest_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](conftest_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](conftest_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](conftest_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](conftest_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](conftest_py_docs.md)

### `yield`

```

    yield infinity_obj.get_database("default_db")

```

[↑ Back to docs](conftest_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](conftest_py_docs.md)


## _

### `_http`

```
@pytest.fixture(scope="function")
def skip_if_http(request):
    if request.config.getoption("--http"):
```

[↑ Back to docs](conftest_py_docs.md)

### `_remote`

```
@pytest.fixture(scope="function")
def skip_if_remote_infinity(request):
    if not request.config.getoption("--local-infinity") and not request.config...
```

[↑ Back to docs](conftest_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
