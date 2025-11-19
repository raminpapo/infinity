# Keywords Index: test_shutdown_pytest.py

**Source:** `python/restart_test/test_shutdown_pytest.py`
**Total Keywords:** 129

---


## A

### `after`

```
            )
            cmd = f"pytest {test_dir} -k {test_name} -x"  # exit after first failure
            print(f"Test cmd: {cmd}")
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `and`

```
import time
import random
import re
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)


## B

### `bool`

```
        @decorator
        def part1(infinity_obj) -> bool:
            TRY_TIMES = 100
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `break`

```
                        self.finish_one = True
                        break
                    yield test_name
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)


## C

### `Cannot`

```
                raise Exception(
                    f"Cannot connect to infinity after {TRY_TIMES} retries."
                )
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `class`

```
@pytest.mark.skip(reason="skip ")
class TestShutDownPytest:
    test_i = 0
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `clear`

```
        uri = common_values.TEST_LOCAL_HOST
        infinity_runner.clear()
        test_name = "test_pysdk"
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `cmd`

```

        cmd = f'pytest {test_dir} --collect-only -q -m "{pytest_mark}"'
        output = os.popen(cmd).read()
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `collect`

```

        cmd = f'pytest {test_dir} --collect-only -q -m "{pytest_mark}"'
        output = os.popen(cmd).read()
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `common`

```
import subprocess
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `common_values`

```
import subprocess
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `complex`

```
    def run_pytest_seperately(
        self, test_dir: str, pytest_mark="not complex and not slow"
    ):
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `conf`

```
        test_name = "test_pysdk"
        config = "conf/pytest_parallel_infinity_conf.toml"

```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `config`

```
        test_name = "test_pysdk"
        config = "conf/pytest_parallel_infinity_conf.toml"

```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `connect`

```
                except Exception as e:
                    infinity_runner.logger.debug(f"retry connect {i}")
                    time.sleep(0.5)
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `continue`

```
            if not match:
                continue
            test_file, test_class, test_name = match.groups()
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `current_path`

```

        current_path = os.getcwd()
        test_dir = current_path + "/python/" + test_name
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)


## D

### `debug`

```
                except Exception as e:
                    infinity_runner.logger.debug(f"retry connect {i}")
                    time.sleep(0.5)
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `decorator`

```
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
import pytest
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `def`

```

    def run_pytest_seperately(
        self, test_dir: str, pytest_mark="not complex and not slow"
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `default_db`

```
                try:
                    infinity_obj.get_database("default_db")
                    break
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)


## E

### `Exception`

```
                    break
                except Exception as e:
                    infinity_runner.logger.debug(f"retry connect {i}")
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `else`

```
                    time.sleep(0.5)
            else:
                raise Exception(
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `except`

```
                    break
                except Exception as e:
                    infinity_runner.logger.debug(f"retry connect {i}")
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `exit`

```
            )
            cmd = f"pytest {test_dir} -k {test_name} -x"  # exit after first failure
            print(f"Test cmd: {cmd}")
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `expression`

```

        # use regular expression to find "{filename}::{}::{testname}[{param}]"
        for line in lines:
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)


## F

### `False`

```
    log_prefix = "restart_test.log."
    finish_one = False

```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `failure`

```
            )
            cmd = f"pytest {test_dir} -k {test_name} -x"  # exit after first failure
            print(f"Test cmd: {cmd}")
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `file`

```

        # use regular expression to find "{filename}::{}::{testname}[{param}]"
        for line in lines:
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `filename`

```

        # use regular expression to find "{filename}::{}::{testname}[{param}]"
        for line in lines:
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `find`

```

        # use regular expression to find "{filename}::{}::{testname}[{param}]"
        for line in lines:
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `finish_one`

```
    log_prefix = "restart_test.log."
    finish_one = False

```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `first`

```
            )
            cmd = f"pytest {test_dir} -k {test_name} -x"  # exit after first failure
            print(f"Test cmd: {cmd}")
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `for`

```
        # use regular expression to find "{filename}::{}::{testname}[{param}]"
        for line in lines:
            match = re.match(r"(.+?)::(.+?):...
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `from`

```
import subprocess
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)


## G

### `gen`

```

        gen = self.run_pytest_seperately(test_dir, pytest_mark=pytest_mark)

```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `get_database`

```
                try:
                    infinity_obj.get_database("default_db")
                    break
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `getcwd`

```

        current_path = os.getcwd()
        test_dir = current_path + "/python/" + test_name
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `groups`

```
                continue
            test_file, test_class, test_name = match.groups()
            print(
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)


## I

### `InfinityRunner`

```
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
import pytest
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `import`

```
import subprocess
from common import common_values
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `infinity`

```
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
import pytest
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `infinity_obj`

```
        @decorator
        def part1(infinity_obj) -> bool:
            TRY_TIMES = 100
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `infinity_runner`

```
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
import pytest
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `infinity_runner_decorator_factory`

```
from common import common_values
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
import pytest
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)


## J

### `join`

```

            t1.join()

```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)


## L

### `line`

```
        output = os.popen(cmd).read()
        lines = output.splitlines()
        random.shuffle(lines)
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `lines`

```
        output = os.popen(cmd).read()
        lines = output.splitlines()
        random.shuffle(lines)
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `log`

```
    test_i = 0
    log_prefix = "restart_test.log."
    finish_one = False
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `log_prefix`

```
    test_i = 0
    log_prefix = "restart_test.log."
    finish_one = False
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `logger`

```
                except Exception as e:
                    infinity_runner.logger.debug(f"retry connect {i}")
                    time.sleep(0.5)
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)


## M

### `mark`

```

@pytest.mark.slow
@pytest.mark.skip(reason="skip ")
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `match`

```
        for line in lines:
            match = re.match(r"(.+?)::(.+?)::(.+?)\[.*\]", line)
            if not match:
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)


## N

### `None`

```

            test_name = next(gen, None)
            if test_name is None:
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `name`

```

        # use regular expression to find "{filename}::{}::{testname}[{param}]"
        for line in lines:
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `next`

```

            test_name = next(gen, None)
            if test_name is None:
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `not`

```
    def run_pytest_seperately(
        self, test_dir: str, pytest_mark="not complex and not slow"
    ):
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)


## O

### `only`

```

        cmd = f'pytest {test_dir} --collect-only -q -m "{pytest_mark}"'
        output = os.popen(cmd).read()
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `open`

```
        cmd = f'pytest {test_dir} --collect-only -q -m "{pytest_mark}"'
        output = os.popen(cmd).read()
        lines = output.splitlines()
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `outfile`

```

            outfile = f"{self.log_prefix}{self.test_i}.log"
            with open(outfile, "w") as f:
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `output`

```
        cmd = f'pytest {test_dir} --collect-only -q -m "{pytest_mark}"'
        output = os.popen(cmd).read()
        lines = output.splitlines()
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)


## P

### `Popen`

```
                while True:
                    process = subprocess.Popen(cmd, shell=True, stdout=f, stderr=f)
                    process.wait()
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `param`

```

        # use regular expression to find "{filename}::{}::{testname}[{param}]"
        for line in lines:
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `parametrize`

```

    @pytest.mark.parametrize(
        "pytest_mark",
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `part1`

```
        @decorator
        def part1(infinity_obj) -> bool:
            TRY_TIMES = 100
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `pass`

```
        while part1():
            pass

```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `popen`

```
        cmd = f'pytest {test_dir} --collect-only -q -m "{pytest_mark}"'
        output = os.popen(cmd).read()
        lines = output.splitlines()
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `print`

```
            test_file, test_class, test_name = match.groups()
            print(
                f"Test file: {test_file}, test class: {test_class}, t...
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `process`

```
import subprocess
from common import common_values
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `pytest`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
import pytest
import os
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `pytest_mark`

```
    def run_pytest_seperately(
        self, test_dir: str, pytest_mark="not complex and not slow"
    ):
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `pytest_parallel_infinity_conf`

```
        test_name = "test_pysdk"
        config = "conf/pytest_parallel_infinity_conf.toml"

```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `python`

```
        current_path = os.getcwd()
        test_dir = current_path + "/python/" + test_name

```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)


## R

### `raise`

```
            else:
                raise Exception(
                    f"Cannot connect to infinity after {TRY_TIMES} retries."
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `random`

```
import time
import random
import re
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `range`

```
            TRY_TIMES = 100
            for i in range(TRY_TIMES):
                try:
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `read`

```
import os
import threading
import time
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `reason`

```
@pytest.mark.slow
@pytest.mark.skip(reason="skip ")
class TestShutDownPytest:
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `regular`

```

        # use regular expression to find "{filename}::{}::{testname}[{param}]"
        for line in lines:
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `restart_test`

```
    test_i = 0
    log_prefix = "restart_test.log."
    finish_one = False
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `retries`

```
                raise Exception(
                    f"Cannot connect to infinity after {TRY_TIMES} retries."
                )
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `retry`

```
                except Exception as e:
                    infinity_runner.logger.debug(f"retry connect {i}")
                    time.sleep(0.5)
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `return`

```
                    process.wait()
                    if process.returncode == 0:
                        self.finish_one = True
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `returncode`

```
                    process.wait()
                    if process.returncode == 0:
                        self.finish_one = True
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `run_pytest_seperately`

```

    def run_pytest_seperately(
        self, test_dir: str, pytest_mark="not complex and not slow"
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)


## S

### `Stop`

```
                return False
            print(f"Stop at {test_name}")

```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `self`

```
    def run_pytest_seperately(
        self, test_dir: str, pytest_mark="not complex and not slow"
    ):
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `shell`

```
                while True:
                    process = subprocess.Popen(cmd, shell=True, stdout=f, stderr=f)
                    process.wait()
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `shuffle`

```
        lines = output.splitlines()
        random.shuffle(lines)

```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `shutdown`

```
    )
    def test_shutdown_pytest(self, infinity_runner: InfinityRunner, pytest_mark: str):
        stop_interval = 10
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `shutdown_func`

```

        def shutdown_func():
            time.sleep(stop_interval)
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `shutdown_out`

```
        decorator = infinity_runner_decorator_factory(
            config, uri, infinity_runner, shutdown_out=True
        )
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `skip`

```
@pytest.mark.slow
@pytest.mark.skip(reason="skip ")
class TestShutDownPytest:
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `sleep`

```
        def shutdown_func():
            time.sleep(stop_interval)
            while True:
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `slow`

```

@pytest.mark.slow
@pytest.mark.skip(reason="skip ")
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `splitlines`

```
        output = os.popen(cmd).read()
        lines = output.splitlines()
        random.shuffle(lines)
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `start`

```
    test_i = 0
    log_prefix = "restart_test.log."
    finish_one = False
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `stderr`

```
                while True:
                    process = subprocess.Popen(cmd, shell=True, stdout=f, stderr=f)
                    process.wait()
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `stdout`

```
                while True:
                    process = subprocess.Popen(cmd, shell=True, stdout=f, stderr=f)
                    process.wait()
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `stop_interval`

```
    def test_shutdown_pytest(self, infinity_runner: InfinityRunner, pytest_mark: str):
        stop_interval = 10
        uri = common_values.TEST_LOC...
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `str`

```
    def run_pytest_seperately(
        self, test_dir: str, pytest_mark="not complex and not slow"
    ):
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `subprocess`

```
import subprocess
from common import common_values
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)


## T

### `TEST_LOCAL_HOST`

```
        stop_interval = 10
        uri = common_values.TEST_LOCAL_HOST
        infinity_runner.clear()
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `TRY_TIMES`

```
        def part1(infinity_obj) -> bool:
            TRY_TIMES = 100
            for i in range(TRY_TIMES):
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `Test`

```
@pytest.mark.skip(reason="skip ")
class TestShutDownPytest:
    test_i = 0
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `TestShutDownPytest`

```
@pytest.mark.skip(reason="skip ")
class TestShutDownPytest:
    test_i = 0
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `Thread`

```

            t1 = threading.Thread(target=shutdown_func)
            t1.start()
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `True`

```
            with open(outfile, "w") as f:
                while True:
                    process = subprocess.Popen(cmd, shell=True, stdout=f, stderr...
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `target`

```

            t1 = threading.Thread(target=shutdown_func)
            t1.start()
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `test`

```
from infinity_runner import InfinityRunner, infinity_runner_decorator_factory
import pytest
import os
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `test_class`

```
                continue
            test_file, test_class, test_name = match.groups()
            print(
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `test_dir`

```
    def run_pytest_seperately(
        self, test_dir: str, pytest_mark="not complex and not slow"
    ):
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `test_file`

```
                continue
            test_file, test_class, test_name = match.groups()
            print(
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `test_i`

```
class TestShutDownPytest:
    test_i = 0
    log_prefix = "restart_test.log."
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `test_name`

```
                continue
            test_file, test_class, test_name = match.groups()
            print(
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `test_pysdk`

```
        infinity_runner.clear()
        test_name = "test_pysdk"
        config = "conf/pytest_parallel_infinity_conf.toml"
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `test_shutdown_pytest`

```
    )
    def test_shutdown_pytest(self, infinity_runner: InfinityRunner, pytest_mark: str):
        stop_interval = 10
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `testname`

```

        # use regular expression to find "{filename}::{}::{testname}[{param}]"
        for line in lines:
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `threading`

```
import os
import threading
import time
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `time`

```
import threading
import time
import random
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `toml`

```
        test_name = "test_pysdk"
        config = "conf/pytest_parallel_infinity_conf.toml"

```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `try`

```
            for i in range(TRY_TIMES):
                try:
                    infinity_obj.get_database("default_db")
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)


## U

### `uninit`

```
                if self.finish_one:
                    infinity_runner.uninit()
                    print("shutdown infinity")
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `uri`

```
        stop_interval = 10
        uri = common_values.TEST_LOCAL_HOST
        infinity_runner.clear()
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `use`

```

        # use regular expression to find "{filename}::{}::{testname}[{param}]"
        for line in lines:
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)


## W

### `wait`

```
                    process = subprocess.Popen(cmd, shell=True, stdout=f, stderr=f)
                    process.wait()
                    if process....
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `while`

```
            with open(outfile, "w") as f:
                while True:
                    process = subprocess.Popen(cmd, shell=True, stdout=f, stderr...
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)

### `with`

```
            outfile = f"{self.log_prefix}{self.test_i}.log"
            with open(outfile, "w") as f:
                while True:
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)


## Y

### `yield`

```
                        break
                    yield test_name
                    self.finish_one = False
```

[↑ Back to docs](test_shutdown_pytest_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
