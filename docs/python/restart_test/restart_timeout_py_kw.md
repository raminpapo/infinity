# Keywords Index: restart_timeout.py

**Source:** `python/restart_test/restart_timeout.py`
**Total Keywords:** 47

---


## A

### `and`

```

# wrap timeout_decorator with time and exception
def my_timeout(timeout_name):
```

[↑ Back to docs](restart_timeout_py_docs.md)

### `args`

```
    def wrapper(func):
        def inner(*args, **kwargs):
            try:
```

[↑ Back to docs](restart_timeout_py_docs.md)


## B

### `backup`

```

# Description: use timeout_decorator as backup solution if a test not finish in time

```

[↑ Back to docs](restart_timeout_py_docs.md)


## C

### `class`

```

class TimeoutException(Exception):
    def __init__(self, name):
```

[↑ Back to docs](restart_timeout_py_docs.md)


## D

### `Description`

```

# Description: use timeout_decorator as backup solution if a test not finish in time

```

[↑ Back to docs](restart_timeout_py_docs.md)

### `decorator`

```
import timeout_decorator

```

[↑ Back to docs](restart_timeout_py_docs.md)

### `def`

```
class TimeoutException(Exception):
    def __init__(self, name):
        super().__init__(name)
```

[↑ Back to docs](restart_timeout_py_docs.md)


## E

### `Exception`

```

class TimeoutException(Exception):
    def __init__(self, name):
```

[↑ Back to docs](restart_timeout_py_docs.md)

### `exceed`

```
    def __str__(self):
        return f"Timeout: run {self.timeout_name} exceed {ONE_TEST_TIMEOUT} seconds"

```

[↑ Back to docs](restart_timeout_py_docs.md)

### `except`

```

# wrap timeout_decorator with time and exception
def my_timeout(timeout_name):
```

[↑ Back to docs](restart_timeout_py_docs.md)

### `exception`

```

# wrap timeout_decorator with time and exception
def my_timeout(timeout_name):
```

[↑ Back to docs](restart_timeout_py_docs.md)


## F

### `False`

```
            try:
                return timeout_decorator.timeout(ONE_TEST_TIMEOUT, use_signals=False)(
                    func
```

[↑ Back to docs](restart_timeout_py_docs.md)

### `finish`

```

# Description: use timeout_decorator as backup solution if a test not finish in time

```

[↑ Back to docs](restart_timeout_py_docs.md)

### `for`

```
        super().__init__(name)
        print(f"Timeout decorator for {name}")
        self.timeout_name = name
```

[↑ Back to docs](restart_timeout_py_docs.md)

### `func`

```
def my_timeout(timeout_name):
    def wrapper(func):
        def inner(*args, **kwargs):
```

[↑ Back to docs](restart_timeout_py_docs.md)


## H

### `hour`

```

ONE_TEST_TIMEOUT = 60 * 60  # 1 hour

```

[↑ Back to docs](restart_timeout_py_docs.md)


## I

### `import`

```
import timeout_decorator

```

[↑ Back to docs](restart_timeout_py_docs.md)

### `inner`

```
    def wrapper(func):
        def inner(*args, **kwargs):
            try:
```

[↑ Back to docs](restart_timeout_py_docs.md)


## K

### `kwargs`

```
    def wrapper(func):
        def inner(*args, **kwargs):
            try:
```

[↑ Back to docs](restart_timeout_py_docs.md)


## M

### `my_timeout`

```
# wrap timeout_decorator with time and exception
def my_timeout(timeout_name):
    def wrapper(func):
```

[↑ Back to docs](restart_timeout_py_docs.md)


## N

### `name`

```
class TimeoutException(Exception):
    def __init__(self, name):
        super().__init__(name)
```

[↑ Back to docs](restart_timeout_py_docs.md)

### `not`

```

# Description: use timeout_decorator as backup solution if a test not finish in time

```

[↑ Back to docs](restart_timeout_py_docs.md)


## O

### `ONE_TEST_TIMEOUT`

```

ONE_TEST_TIMEOUT = 60 * 60  # 1 hour

```

[↑ Back to docs](restart_timeout_py_docs.md)


## P

### `print`

```
        super().__init__(name)
        print(f"Timeout decorator for {name}")
        self.timeout_name = name
```

[↑ Back to docs](restart_timeout_py_docs.md)


## R

### `raise`

```
            except timeout_decorator.timeout_decorator.TimeoutError:
                raise TimeoutException(timeout_name)

```

[↑ Back to docs](restart_timeout_py_docs.md)

### `return`

```
    def __str__(self):
        return f"Timeout: run {self.timeout_name} exceed {ONE_TEST_TIMEOUT} seconds"

```

[↑ Back to docs](restart_timeout_py_docs.md)

### `run`

```
    def __str__(self):
        return f"Timeout: run {self.timeout_name} exceed {ONE_TEST_TIMEOUT} seconds"

```

[↑ Back to docs](restart_timeout_py_docs.md)


## S

### `seconds`

```
    def __str__(self):
        return f"Timeout: run {self.timeout_name} exceed {ONE_TEST_TIMEOUT} seconds"

```

[↑ Back to docs](restart_timeout_py_docs.md)

### `self`

```
class TimeoutException(Exception):
    def __init__(self, name):
        super().__init__(name)
```

[↑ Back to docs](restart_timeout_py_docs.md)

### `solution`

```

# Description: use timeout_decorator as backup solution if a test not finish in time

```

[↑ Back to docs](restart_timeout_py_docs.md)

### `super`

```
    def __init__(self, name):
        super().__init__(name)
        print(f"Timeout decorator for {name}")
```

[↑ Back to docs](restart_timeout_py_docs.md)


## T

### `Timeout`

```

class TimeoutException(Exception):
    def __init__(self, name):
```

[↑ Back to docs](restart_timeout_py_docs.md)

### `TimeoutError`

```
                )(*args, **kwargs)
            except timeout_decorator.timeout_decorator.TimeoutError:
                raise TimeoutException(timeout...
```

[↑ Back to docs](restart_timeout_py_docs.md)

### `TimeoutException`

```

class TimeoutException(Exception):
    def __init__(self, name):
```

[↑ Back to docs](restart_timeout_py_docs.md)

### `test`

```

# Description: use timeout_decorator as backup solution if a test not finish in time

```

[↑ Back to docs](restart_timeout_py_docs.md)

### `time`

```
import timeout_decorator

```

[↑ Back to docs](restart_timeout_py_docs.md)

### `timeout`

```
import timeout_decorator

```

[↑ Back to docs](restart_timeout_py_docs.md)

### `timeout_decorator`

```
import timeout_decorator

```

[↑ Back to docs](restart_timeout_py_docs.md)

### `timeout_name`

```
        print(f"Timeout decorator for {name}")
        self.timeout_name = name

```

[↑ Back to docs](restart_timeout_py_docs.md)

### `try`

```
        def inner(*args, **kwargs):
            try:
                return timeout_decorator.timeout(ONE_TEST_TIMEOUT, use_signals=False)(
```

[↑ Back to docs](restart_timeout_py_docs.md)


## U

### `use`

```

# Description: use timeout_decorator as backup solution if a test not finish in time

```

[↑ Back to docs](restart_timeout_py_docs.md)

### `use_signals`

```
            try:
                return timeout_decorator.timeout(ONE_TEST_TIMEOUT, use_signals=False)(
                    func
```

[↑ Back to docs](restart_timeout_py_docs.md)


## W

### `with`

```

# wrap timeout_decorator with time and exception
def my_timeout(timeout_name):
```

[↑ Back to docs](restart_timeout_py_docs.md)

### `wrap`

```

# wrap timeout_decorator with time and exception
def my_timeout(timeout_name):
```

[↑ Back to docs](restart_timeout_py_docs.md)

### `wrapper`

```
def my_timeout(timeout_name):
    def wrapper(func):
        def inner(*args, **kwargs):
```

[↑ Back to docs](restart_timeout_py_docs.md)


## _

### `__init__`

```
class TimeoutException(Exception):
    def __init__(self, name):
        super().__init__(name)
```

[↑ Back to docs](restart_timeout_py_docs.md)

### `__str__`

```

    def __str__(self):
        return f"Timeout: run {self.timeout_name} exceed {ONE_TEST_TIMEOUT} seconds"
```

[↑ Back to docs](restart_timeout_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
