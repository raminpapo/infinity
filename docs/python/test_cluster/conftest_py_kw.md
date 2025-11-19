# Keywords Index: conftest.py

**Source:** `python/test_cluster/conftest.py`
**Total Keywords:** 51

---


## A

### `action`

```
        "--infinity_path",
        action="store",
        default="cmake-build-debug/src/infinity",
```

[↑ Back to docs](conftest_py_docs.md)

### `addoption`

```

def pytest_addoption(parser):
    parser.addoption(
```

[↑ Back to docs](conftest_py_docs.md)

### `asctime`

```
        level=logging.INFO,
        format="%(asctime)s %(levelname)s %(process)d-%(thread)d %(name)s %(message)s",
        datefmt="%Y-%m-%d %H:%M:%S...
```

[↑ Back to docs](conftest_py_docs.md)


## B

### `build`

```
        action="store",
        default="cmake-build-debug/src/infinity",
    )
```

[↑ Back to docs](conftest_py_docs.md)


## C

### `cluster`

```
from infinity_cluster import InfinityCluster
from mocked_infinity_cluster import MockInfinityCluster
```

[↑ Back to docs](conftest_py_docs.md)

### `cmake`

```
        action="store",
        default="cmake-build-debug/src/infinity",
    )
```

[↑ Back to docs](conftest_py_docs.md)

### `command`

```
        default=False,
        help="Use sudo to run command",
    )
```

[↑ Back to docs](conftest_py_docs.md)

### `config`

```

def pytest_configure():
    logging.basicConfig(
```

[↑ Back to docs](conftest_py_docs.md)


## D

### `datefmt`

```
        format="%(asctime)s %(levelname)s %(process)d-%(thread)d %(name)s %(message)s",
        datefmt="%Y-%m-%d %H:%M:%S",
    )
```

[↑ Back to docs](conftest_py_docs.md)

### `debug`

```
        action="store",
        default="cmake-build-debug/src/infinity",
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
        action="store",
        default="cmake-build-debug/src/infinity",
    )
```

[↑ Back to docs](conftest_py_docs.md)


## E

### `elif`

```
        metafunc.parametrize("cluster", [infinity_cluster])
    elif "mock_cluster" in metafunc.fixturenames:
        mock_infinity_cluster = MockInfi...
```

[↑ Back to docs](conftest_py_docs.md)


## F

### `False`

```
        action="store_true",
        default=False,
        help="Use sudo to run command",
```

[↑ Back to docs](conftest_py_docs.md)

### `fixturenames`

```

    if "cluster" in metafunc.fixturenames:
        infinity_cluster = InfinityCluster(infinity_path, test_name=test_name)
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
from infinity_cluster import InfinityCluster
from mocked_infinity_cluster import MockInfinityCluster
```

[↑ Back to docs](conftest_py_docs.md)

### `function`

```

    test_name = metafunc.function.__name__

```

[↑ Back to docs](conftest_py_docs.md)


## G

### `getoption`

```
def pytest_generate_tests(metafunc):
    infinity_path = metafunc.config.getoption("infinity_path")

```

[↑ Back to docs](conftest_py_docs.md)


## H

### `help`

```
        default=False,
        help="Use sudo to run command",
    )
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

### `InfinityCluster`

```
from infinity_cluster import InfinityCluster
from mocked_infinity_cluster import MockInfinityCluster
```

[↑ Back to docs](conftest_py_docs.md)

### `import`

```
from infinity_cluster import InfinityCluster
from mocked_infinity_cluster import MockInfinityCluster
```

[↑ Back to docs](conftest_py_docs.md)

### `infinity`

```
from infinity_cluster import InfinityCluster
from mocked_infinity_cluster import MockInfinityCluster
```

[↑ Back to docs](conftest_py_docs.md)

### `infinity_cluster`

```
from infinity_cluster import InfinityCluster
from mocked_infinity_cluster import MockInfinityCluster
```

[↑ Back to docs](conftest_py_docs.md)

### `infinity_path`

```
    parser.addoption(
        "--infinity_path",
        action="store",
```

[↑ Back to docs](conftest_py_docs.md)


## L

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

### `logging`

```

import logging

```

[↑ Back to docs](conftest_py_docs.md)


## M

### `MockInfinityCluster`

```
from infinity_cluster import InfinityCluster
from mocked_infinity_cluster import MockInfinityCluster

```

[↑ Back to docs](conftest_py_docs.md)

### `message`

```
        level=logging.INFO,
        format="%(asctime)s %(levelname)s %(process)d-%(thread)d %(name)s %(message)s",
        datefmt="%Y-%m-%d %H:%M:%S...
```

[↑ Back to docs](conftest_py_docs.md)

### `metafunc`

```

def pytest_generate_tests(metafunc):
    infinity_path = metafunc.config.getoption("infinity_path")
```

[↑ Back to docs](conftest_py_docs.md)

### `mock_cluster`

```
        metafunc.parametrize("cluster", [infinity_cluster])
    elif "mock_cluster" in metafunc.fixturenames:
        mock_infinity_cluster = MockInfi...
```

[↑ Back to docs](conftest_py_docs.md)

### `mock_infinity_cluster`

```
    elif "mock_cluster" in metafunc.fixturenames:
        mock_infinity_cluster = MockInfinityCluster(
            infinity_path,
```

[↑ Back to docs](conftest_py_docs.md)

### `mocked_infinity_cluster`

```
from infinity_cluster import InfinityCluster
from mocked_infinity_cluster import MockInfinityCluster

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


## P

### `parametrize`

```
        infinity_cluster = InfinityCluster(infinity_path, test_name=test_name)
        metafunc.parametrize("cluster", [infinity_cluster])
    elif "m...
```

[↑ Back to docs](conftest_py_docs.md)

### `parser`

```

def pytest_addoption(parser):
    parser.addoption(
```

[↑ Back to docs](conftest_py_docs.md)

### `process`

```
        level=logging.INFO,
        format="%(asctime)s %(levelname)s %(process)d-%(thread)d %(name)s %(message)s",
        datefmt="%Y-%m-%d %H:%M:%S...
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

### `pytest_generate_tests`

```

def pytest_generate_tests(metafunc):
    infinity_path = metafunc.config.getoption("infinity_path")
```

[↑ Back to docs](conftest_py_docs.md)


## R

### `run`

```
        default=False,
        help="Use sudo to run command",
    )
```

[↑ Back to docs](conftest_py_docs.md)


## S

### `src`

```
        action="store",
        default="cmake-build-debug/src/infinity",
    )
```

[↑ Back to docs](conftest_py_docs.md)

### `store`

```
        "--infinity_path",
        action="store",
        default="cmake-build-debug/src/infinity",
```

[↑ Back to docs](conftest_py_docs.md)

### `store_true`

```
        "--use_sudo",
        action="store_true",
        default=False,
```

[↑ Back to docs](conftest_py_docs.md)

### `sudo`

```
    parser.addoption(
        "--use_sudo",
        action="store_true",
```

[↑ Back to docs](conftest_py_docs.md)


## T

### `test_name`

```

    test_name = metafunc.function.__name__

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

### `Use`

```
        default=False,
        help="Use sudo to run command",
    )
```

[↑ Back to docs](conftest_py_docs.md)

### `use_sudo`

```
    parser.addoption(
        "--use_sudo",
        action="store_true",
```

[↑ Back to docs](conftest_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
