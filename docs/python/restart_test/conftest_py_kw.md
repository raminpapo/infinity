# Keywords Index: conftest.py

**Source:** `python/restart_test/conftest.py`
**Total Keywords:** 54

---


## A

### `Apply`

```
#     for item in items:
#         # Apply the decorator to each test function
#         test_name = item.name
```

[↑ Back to docs](conftest_py_docs.md)

### `action`

```
        "--infinity_path",
        action="store",
        default="./build/Debug/src/infinity",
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
        default="./build/Debug/src/infinity",
    )
```

[↑ Back to docs](conftest_py_docs.md)

### `builder_container`

```
    parser.addoption(
        "--builder_container",
        action="store",
```

[↑ Back to docs](conftest_py_docs.md)


## C

### `conf`

```

def pytest_configure():
    logging.basicConfig(
```

[↑ Back to docs](conftest_py_docs.md)

### `config`

```

def pytest_configure():
    logging.basicConfig(
```

[↑ Back to docs](conftest_py_docs.md)

### `config_path`

```
    parser.addoption(
        "--config_path",
        action="store",
```

[↑ Back to docs](conftest_py_docs.md)


## D

### `Debug`

```
        action="store",
        default="./build/Debug/src/infinity",
    )
```

[↑ Back to docs](conftest_py_docs.md)

### `datefmt`

```
        format="%(asctime)s %(levelname)s %(process)d-%(thread)d %(name)s %(message)s",
        datefmt="%Y-%m-%d %H:%M:%S",
    )
```

[↑ Back to docs](conftest_py_docs.md)

### `decorator`

```
#     for item in items:
#         # Apply the decorator to each test function
#         test_name = item.name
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
        default="./build/Debug/src/infinity",
    )
```

[↑ Back to docs](conftest_py_docs.md)


## E

### `each`

```
#     for item in items:
#         # Apply the decorator to each test function
#         test_name = item.name
```

[↑ Back to docs](conftest_py_docs.md)


## F

### `fixturenames`

```
def pytest_generate_tests(metafunc):
    if "infinity_runner" in metafunc.fixturenames:
        infinity_path = metafunc.config.getoption("infinity_pa...
```

[↑ Back to docs](conftest_py_docs.md)

### `for`

```
        level=logging.INFO,
        format="%(asctime)s %(levelname)s %(process)d-%(thread)d %(name)s %(message)s",
        datefmt="%Y-%m-%d %H:%M:%S...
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
from infinity_runner import InfinityRunner
from restart_timeout import *
```

[↑ Back to docs](conftest_py_docs.md)

### `function`

```
#     for item in items:
#         # Apply the decorator to each test function
#         test_name = item.name
```

[↑ Back to docs](conftest_py_docs.md)


## G

### `getoption`

```
    if "infinity_runner" in metafunc.fixturenames:
        infinity_path = metafunc.config.getoption("infinity_path")
        config_path = metafunc.c...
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

### `InfinityRunner`

```
from infinity_runner import InfinityRunner
from restart_timeout import *
```

[↑ Back to docs](conftest_py_docs.md)

### `import`

```
from infinity_runner import InfinityRunner
from restart_timeout import *
```

[↑ Back to docs](conftest_py_docs.md)

### `infinity`

```
from infinity_runner import InfinityRunner
from restart_timeout import *
```

[↑ Back to docs](conftest_py_docs.md)

### `infinity_conf`

```
        action="store",
        default="./conf/infinity_conf.toml",
    )
```

[↑ Back to docs](conftest_py_docs.md)

### `infinity_path`

```
    parser.addoption(
        "--infinity_path",
        action="store",
```

[↑ Back to docs](conftest_py_docs.md)

### `infinity_runner`

```
from infinity_runner import InfinityRunner
from restart_timeout import *
```

[↑ Back to docs](conftest_py_docs.md)

### `item`

```

# def pytest_collection_modifyitems(config, items):
#     for item in items:
```

[↑ Back to docs](conftest_py_docs.md)

### `items`

```

# def pytest_collection_modifyitems(config, items):
#     for item in items:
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
    if "infinity_runner" in metafunc.fixturenames:
```

[↑ Back to docs](conftest_py_docs.md)

### `my_timeout`

```
#         test_name = item.name
#         item.obj = my_timeout(test_name)(item.obj)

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


## O

### `obj`

```
#         test_name = item.name
#         item.obj = my_timeout(test_name)(item.obj)

```

[↑ Back to docs](conftest_py_docs.md)


## P

### `parametrize`

```
        runner = InfinityRunner(infinity_path, config_path)
        metafunc.parametrize("infinity_runner", [runner])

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

### `pytest_collection_modifyitems`

```

# def pytest_collection_modifyitems(config, items):
#     for item in items:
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
    if "infinity_runner" in metafunc.fixturenames:
```

[↑ Back to docs](conftest_py_docs.md)


## R

### `restart_timeout`

```
from infinity_runner import InfinityRunner
from restart_timeout import *

```

[↑ Back to docs](conftest_py_docs.md)

### `runner`

```
from infinity_runner import InfinityRunner
from restart_timeout import *
```

[↑ Back to docs](conftest_py_docs.md)


## S

### `src`

```
        action="store",
        default="./build/Debug/src/infinity",
    )
```

[↑ Back to docs](conftest_py_docs.md)

### `store`

```
        "--infinity_path",
        action="store",
        default="./build/Debug/src/infinity",
```

[↑ Back to docs](conftest_py_docs.md)


## T

### `test`

```

def pytest_configure():
    logging.basicConfig(
```

[↑ Back to docs](conftest_py_docs.md)

### `test_name`

```
#         # Apply the decorator to each test function
#         test_name = item.name
#         item.obj = my_timeout(test_name)(item.obj)
```

[↑ Back to docs](conftest_py_docs.md)

### `the`

```
#     for item in items:
#         # Apply the decorator to each test function
#         test_name = item.name
```

[↑ Back to docs](conftest_py_docs.md)

### `thread`

```
        level=logging.INFO,
        format="%(asctime)s %(levelname)s %(process)d-%(thread)d %(name)s %(message)s",
        datefmt="%Y-%m-%d %H:%M:%S...
```

[↑ Back to docs](conftest_py_docs.md)

### `toml`

```
        action="store",
        default="./conf/infinity_conf.toml",
    )
```

[↑ Back to docs](conftest_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
