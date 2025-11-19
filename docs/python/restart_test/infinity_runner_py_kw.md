# Keywords Index: infinity_runner.py

**Source:** `python/restart_test/infinity_runner.py`
**Total Keywords:** 166

---


## A

### `ASAN_OPTIONS`

```

        # unset env LD_PRELOAD, ASAN_OPTIONS
        my_env = os.environ.copy()
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `about`

```
        # ret = os.system(f"{self.script_path} {timeout} {' '.join(map(str, pids))}")
        self.logger.info(f"about to kill infinity processes: {pi...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `access`

```

        if not os.access(self.infinity_path, os.X_OK):
            raise Exception(f"{self.infinity_path} is not executable.")
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `after`

```
                self.logger.info(
                    f"Connection: retrying connection attempt {count + 1} after {sleep_time} seconds, at {current_ti...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `any`

```
        #     time.sleep(1)
        #     while any(psutil.pid_exists(pid) for pid in pids):
        #         time.sleep(1)
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `append`

```
        for child in psutil.Process(self.process.pid).children(recursive=True):
            pids.append(child.pid)
        if len(pids) == 0:
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `args`

```
    def decorator(f):
        def wrapper(*args, **kwargs):
            infinity_runner.init(config_path)
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `asctime`

```
            formatter = logging.Formatter(
                "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
            )
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `attempt`

```
                self.logger.info(
                    f"Connection: retrying connection attempt {count + 1} after {sleep_time} seconds, at {current_ti...
```

[↑ Back to docs](infinity_runner_py_docs.md)


## B

### `bool`

```

    def uninit(self, kill: bool = False, timeout: int = 60):
        if self.process is None:
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `break`

```
                _ = infinity_obj.get_database("default_db")
                break
            except Exception as e:
```

[↑ Back to docs](infinity_runner_py_docs.md)


## C

### `Cannot`

```
            return
            # raise Exception("Cannot find infinity process.")
        #
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `Connection`

```
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool

```

[↑ Back to docs](infinity_runner_py_docs.md)

### `ConnectionPool`

```
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool

```

[↑ Back to docs](infinity_runner_py_docs.md)

### `cannot`

```
                if count > try_n:
                    raise Exception(f"Connection: cannot connect to infinity after {try_n} retries.")

```

[↑ Back to docs](infinity_runner_py_docs.md)

### `catalog`

```
        os.system(
            f"rm -rf {self.data_dir}/catalog {self.data_dir}/data {self.data_dir}/log {self.data_dir}/persistence {self.data_dir}/t...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `check_kill`

```
        terminate_timeout: int = 60,
        check_kill: bool = True,
):
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `child`

```
        pids = []
        for child in psutil.Process(self.process.pid).children(recursive=True):
            pids.append(child.pid)
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `children`

```
        pids = []
        for child in psutil.Process(self.process.pid).children(recursive=True):
            pids.append(child.pid)
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `class`

```

class InfinityRunner:
    def __init__(self, infinity_path: str, config_path: str, logger=None):
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `clear`

```

    def clear(self):
        os.system(
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `cmd`

```

        cmd = f"{self.infinity_path} --config={config_path} > restart_test_infinity.log.{self.i} 2>&1"

```

[↑ Back to docs](infinity_runner_py_docs.md)

### `code`

```

        return_code = self.process.wait()
        self.logger.info(f"return code: {return_code}")
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `common`

```
import infinity
from infinity.common import InfinityException
from infinity.errors import ErrorCode
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `config`

```
class InfinityRunner:
    def __init__(self, infinity_path: str, config_path: str, logger=None):
        self.data_dir = "/var/infinity"
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `config_path`

```
class InfinityRunner:
    def __init__(self, infinity_path: str, config_path: str, logger=None):
        self.data_dir = "/var/infinity"
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `connect`

```
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool

```

[↑ Back to docs](infinity_runner_py_docs.md)

### `connect_pool`

```

    def connect_pool(self, uri: str):
        try_n = 15
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `connected`

```

    def connected(self):
        return self.process is not None
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `connection`

```
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool

```

[↑ Back to docs](infinity_runner_py_docs.md)

### `connection_pool`

```
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool

```

[↑ Back to docs](infinity_runner_py_docs.md)

### `continue`

```
            if error == ErrorCode.INFINITY_IS_INITING:
                continue
            else:
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `copy`

```
        # unset env LD_PRELOAD, ASAN_OPTIONS
        my_env = os.environ.copy()
        my_env["LD_PRELOAD"] = ""
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `count`

```
        infinity_obj = None
        count = 0
        while True:
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `current_time`

```
                time.sleep(sleep_time)
                current_time = time.strftime("%Y-%m-%d %H:%M:%S", time.localtime())
                self.logger...
```

[↑ Back to docs](infinity_runner_py_docs.md)


## D

### `DEBUG`

```
        if not self.logger.handlers:
            self.logger.setLevel(logging.DEBUG)
            handler = logging.StreamHandler()
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `data`

```
    def __init__(self, infinity_path: str, config_path: str, logger=None):
        self.data_dir = "/var/infinity"
        self.default_config_path = ...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `data_dir`

```
    def __init__(self, infinity_path: str, config_path: str, logger=None):
        self.data_dir = "/var/infinity"
        self.default_config_path = ...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `decorator`

```
'''
This decorator is used to run a test function with an infinity connection object.
'''
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `def`

```
class InfinityRunner:
    def __init__(self, infinity_path: str, config_path: str, logger=None):
        self.data_dir = "/var/infinity"
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `default_config_path`

```
        self.data_dir = "/var/infinity"
        self.default_config_path = config_path

```

[↑ Back to docs](infinity_runner_py_docs.md)

### `default_db`

```
                    infinity_obj = infinity.connect(uri, self.logger)
                _ = infinity_obj.get_database("default_db")
                brea...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `delay`

```

            handler = logging.FileHandler(self.pytest_log_path, delay=True)
            handler.setLevel(logging.DEBUG)
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `destroy`

```
                try:
                    infinity_pool.destroy()
                except Exception:
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `dir`

```
    def __init__(self, infinity_path: str, config_path: str, logger=None):
        self.data_dir = "/var/infinity"
        self.default_config_path = ...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `disconnect`

```
                try:
                    infinity_obj.disconnect()
                except Exception:
```

[↑ Back to docs](infinity_runner_py_docs.md)


## E

### `ErrorCode`

```
from infinity.common import InfinityException
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `Exception`

```
import infinity
from infinity.common import InfinityException
from infinity.errors import ErrorCode
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `else`

```
                            error = ErrorCode.INFINITY_IS_INITING
                        else:
                            raise e
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `env`

```

        # unset env LD_PRELOAD, ASAN_OPTIONS
        my_env = os.environ.copy()
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `environ`

```
        # unset env LD_PRELOAD, ASAN_OPTIONS
        my_env = os.environ.copy()
        my_env["LD_PRELOAD"] = ""
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `error`

```
from infinity.common import InfinityException
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `error_code`

```
                    if isinstance(e, InfinityException):
                        if e.error_code == ErrorCode.INFINITY_IS_INITING:
                   ...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `errors`

```
from infinity.common import InfinityException
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `except`

```
                break
            except Exception as e:
                if infinity_obj is not None:
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `executable`

```
        if not os.access(self.infinity_path, os.X_OK):
            raise Exception(f"{self.infinity_path} is not executable.")

```

[↑ Back to docs](infinity_runner_py_docs.md)


## F

### `False`

```

    def uninit(self, kill: bool = False, timeout: int = 60):
        if self.process is None:
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `FileHandler`

```

            handler = logging.FileHandler(self.pytest_log_path, delay=True)
            handler.setLevel(logging.DEBUG)
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `Formatter`

```
            handler.setLevel(logging.INFO)
            formatter = logging.Formatter(
                "%(asctime)s - %(name)s - %(levelname)s - %(mess...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `finally`

```
                return f(infinity_obj, *args, **kwargs)
            finally:
                try:
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `find`

```
            return
            # raise Exception("Cannot find infinity process.")
        #
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `for`

```
            handler.setLevel(logging.INFO)
            formatter = logging.Formatter(
                "%(asctime)s - %(name)s - %(levelname)s - %(mess...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `formatter`

```
            handler.setLevel(logging.INFO)
            formatter = logging.Formatter(
                "%(asctime)s - %(name)s - %(levelname)s - %(mess...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `from`

```
import infinity
from infinity.common import InfinityException
from infinity.errors import ErrorCode
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `function`

```
'''
This decorator is used to run a test function with an infinity connection object.
'''
```

[↑ Back to docs](infinity_runner_py_docs.md)


## G

### `get_conn`

```
                    infinity_pool = ConnectionPool(uri)
                infinity_obj = infinity_pool.get_conn()
                _ = infinity_obj.get_d...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `get_database`

```
                    infinity_obj = infinity.connect(uri, self.logger)
                _ = infinity_obj.get_database("default_db")
                brea...
```

[↑ Back to docs](infinity_runner_py_docs.md)


## H

### `handler`

```
        self.logger = logging.getLogger("infinity_runner")
        if not self.logger.handlers:
            self.logger.setLevel(logging.DEBUG)
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `handlers`

```
        self.logger = logging.getLogger("infinity_runner")
        if not self.logger.handlers:
            self.logger.setLevel(logging.DEBUG)
```

[↑ Back to docs](infinity_runner_py_docs.md)


## I

### `INFINITY_IS_INITING`

```
                    if isinstance(e, InfinityException):
                        if e.error_code == ErrorCode.INFINITY_IS_INITING:
                   ...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `INFO`

```
            handler = logging.StreamHandler()
            handler.setLevel(logging.INFO)
            formatter = logging.Formatter(
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `InfinityException`

```
import infinity
from infinity.common import InfinityException
from infinity.errors import ErrorCode
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `InfinityRunner`

```

class InfinityRunner:
    def __init__(self, infinity_path: str, config_path: str, logger=None):
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `import`

```
import logging
import os
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `infinity`

```
import time
import infinity
from infinity.common import InfinityException
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `infinity_obj`

```
        try_n = 15
        infinity_obj = None
        count = 0
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `infinity_path`

```
class InfinityRunner:
    def __init__(self, infinity_path: str, config_path: str, logger=None):
        self.data_dir = "/var/infinity"
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `infinity_pool`

```
        try_n = 15
        infinity_pool = None
        for i in range(try_n):
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `infinity_runner`

```
            return
        self.logger = logging.getLogger("infinity_runner")
        if not self.logger.handlers:
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `infinity_runner_decorator_factory`

```

def infinity_runner_decorator_factory(
        config_path: str | None,
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `infinity_runner_decorator_factory2`

```

def infinity_runner_decorator_factory2(
        config_path: str | None,
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `info`

```
        os.system(f"rm -rf {self.pytest_log_path}")
        self.logger.info(f"clear infinity data dir {self.data_dir}")
        self.i = 0
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `init`

```
import time
import infinity
from infinity.common import InfinityException
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `init_timeout`

```
    def init(self, config_path: str | None = None):
        # init_timeout = 60
        if config_path is None:
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `int`

```

    def uninit(self, kill: bool = False, timeout: int = 60):
        if self.process is None:
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `isinstance`

```
                if infinity_obj is not None:
                    if isinstance(e, InfinityException):
                        if e.error_code == Error...
```

[↑ Back to docs](infinity_runner_py_docs.md)


## J

### `join`

```
            ret = os.system(
                # f"{self.script_path} {init_timeout} {' '.join(map(str, pids))}"
                f"kill -9 {' '.join(map...
```

[↑ Back to docs](infinity_runner_py_docs.md)


## K

### `kill`

```

        self.script_path = "./scripts/timeout_kill.sh"
        self.infinity_path = infinity_path
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `kwargs`

```
    def decorator(f):
        def wrapper(*args, **kwargs):
            infinity_runner.init(config_path)
```

[↑ Back to docs](infinity_runner_py_docs.md)


## L

### `LD_PRELOAD`

```

        # unset env LD_PRELOAD, ASAN_OPTIONS
        my_env = os.environ.copy()
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `len`

```
        ]
        if len(pids) > 0:
            ret = os.system(
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `levelname`

```
            formatter = logging.Formatter(
                "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
            )
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `localtime`

```
                time.sleep(sleep_time)
                current_time = time.strftime("%Y-%m-%d %H:%M:%S", time.localtime())
                self.logger...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `log`

```
import logging
import os
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `logger`

```
class InfinityRunner:
    def __init__(self, infinity_path: str, config_path: str, logger=None):
        self.data_dir = "/var/infinity"
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `logging`

```
import logging
import os
```

[↑ Back to docs](infinity_runner_py_docs.md)


## M

### `map`

```
            ret = os.system(
                # f"{self.script_path} {init_timeout} {' '.join(map(str, pids))}"
                f"kill -9 {' '.join(map...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `message`

```
            formatter = logging.Formatter(
                "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
            )
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `my_env`

```
        # unset env LD_PRELOAD, ASAN_OPTIONS
        my_env = os.environ.copy()
        my_env["LD_PRELOAD"] = ""
```

[↑ Back to docs](infinity_runner_py_docs.md)


## N

### `None`

```
class InfinityRunner:
    def __init__(self, infinity_path: str, config_path: str, logger=None):
        self.data_dir = "/var/infinity"
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `name`

```
            formatter = logging.Formatter(
                "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
            )
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `not`

```

        if not os.access(self.infinity_path, os.X_OK):
            raise Exception(f"{self.infinity_path} is not executable.")
```

[↑ Back to docs](infinity_runner_py_docs.md)


## O

### `object`

```
'''
This decorator is used to run a test function with an infinity connection object.
'''
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `occurred`

```
            if ret != 0:
                raise Exception("An error occurred.")

```

[↑ Back to docs](infinity_runner_py_docs.md)


## P

### `Popen`

```
        my_env["ASAN_OPTIONS"] = ""
        self.process = subprocess.Popen(cmd, shell=True, env=my_env)
        self.i += 1
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `Process`

```
        pids = []
        for child in psutil.Process(self.process.pid).children(recursive=True):
            pids.append(child.pid)
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `persistence`

```
        os.system(
            f"rm -rf {self.data_dir}/catalog {self.data_dir}/data {self.data_dir}/log {self.data_dir}/persistence {self.data_dir}/t...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `pid`

```

        pids = [
            proc.pid
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `pid_exists`

```
        #     time.sleep(1)
        #     while any(psutil.pid_exists(pid) for pid in pids):
        #         time.sleep(1)
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `pids`

```

        pids = [
            proc.pid
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `pool`

```
from infinity.errors import ErrorCode
from infinity.connection_pool import ConnectionPool

```

[↑ Back to docs](infinity_runner_py_docs.md)

### `proc`

```
import os
import subprocess
import psutil
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `process`

```
import os
import subprocess
import psutil
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `process_iter`

```
            proc.pid
            for proc in psutil.process_iter(["pid", "name"])
            if "infinity" in proc.info["name"]
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `processes`

```
        # ret = os.system(f"{self.script_path} {timeout} {' '.join(map(str, pids))}")
        self.logger.info(f"about to kill infinity processes: {pi...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `psutil`

```
import subprocess
import psutil
import time
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `pytest_log_path`

```
        self.infinity_path = infinity_path
        self.pytest_log_path = "restart_test_pytest.log"

```

[↑ Back to docs](infinity_runner_py_docs.md)


## R

### `raise`

```
        if not os.access(self.infinity_path, os.X_OK):
            raise Exception(f"{self.infinity_path} is not executable.")

```

[↑ Back to docs](infinity_runner_py_docs.md)

### `range`

```
        infinity_pool = None
        for i in range(try_n):
            try:
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `recursive`

```
        pids = []
        for child in psutil.Process(self.process.pid).children(recursive=True):
            pids.append(child.pid)
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `release_conn`

```
                _ = infinity_obj.get_database("default_db")
                infinity_pool.release_conn(infinity_obj)
                break
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `restart_test_infinity`

```
        )
        os.system("rm -rf restart_test_infinity.log.*")
        os.system(f"rm -rf {self.pytest_log_path}")
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `restart_test_pytest`

```
        self.infinity_path = infinity_path
        self.pytest_log_path = "restart_test_pytest.log"

```

[↑ Back to docs](infinity_runner_py_docs.md)

### `ret`

```
            self.logger = logger
            return
        self.logger = logging.getLogger("infinity_runner")
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `retries`

```
                if count > try_n:
                    raise Exception(f"Connection: cannot connect to infinity after {try_n} retries.")

```

[↑ Back to docs](infinity_runner_py_docs.md)

### `retrying`

```
                self.logger.info(
                    f"Connection: retrying connection attempt {count + 1} after {sleep_time} seconds, at {current_ti...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `return`

```
            self.logger = logger
            return
        self.logger = logging.getLogger("infinity_runner")
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `return_code`

```

        return_code = self.process.wait()
        self.logger.info(f"return code: {return_code}")
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `run`

```
            return
        self.logger = logging.getLogger("infinity_runner")
        if not self.logger.handlers:
```

[↑ Back to docs](infinity_runner_py_docs.md)


## S

### `StreamHandler`

```
            self.logger.setLevel(logging.DEBUG)
            handler = logging.StreamHandler()
            handler.setLevel(logging.INFO)
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `script_path`

```

        self.script_path = "./scripts/timeout_kill.sh"
        self.infinity_path = infinity_path
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `scripts`

```

        self.script_path = "./scripts/timeout_kill.sh"
        self.infinity_path = infinity_path
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `seconds`

```
                self.logger.info(
                    f"Connection: retrying connection attempt {count + 1} after {sleep_time} seconds, at {current_ti...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `self`

```
class InfinityRunner:
    def __init__(self, infinity_path: str, config_path: str, logger=None):
        self.data_dir = "/var/infinity"
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `shell`

```
        my_env["ASAN_OPTIONS"] = ""
        self.process = subprocess.Popen(cmd, shell=True, env=my_env)
        self.i += 1
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `shutdown_out`

```
        *,
        shutdown_out: bool = False,
        kill: bool = False,
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `sleep`

```
        #     os.system(f"kill -9 {' '.join(map(str, pids))}")
        #     time.sleep(1)
        #     while any(psutil.pid_exists(pid) for pid in p...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `sleep_time`

```
                    self.logger.warn(str(e))
                sleep_time = 1 * (count + 1)
                time.sleep(sleep_time)
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `starting`

```
                        if e.error_code == ErrorCode.INFINITY_IS_INITING:
                            self.logger.info("Connection: wait infinity star...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `str`

```
class InfinityRunner:
    def __init__(self, infinity_path: str, config_path: str, logger=None):
        self.data_dir = "/var/infinity"
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `strftime`

```
                time.sleep(sleep_time)
                current_time = time.strftime("%Y-%m-%d %H:%M:%S", time.localtime())
                self.logger...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `subprocess`

```
import os
import subprocess
import psutil
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `system`

```
    def clear(self):
        os.system(
            f"rm -rf {self.data_dir}/catalog {self.data_dir}/data {self.data_dir}/log {self.data_dir}/persiste...
```

[↑ Back to docs](infinity_runner_py_docs.md)


## T

### `This`

```
'''
This decorator is used to run a test function with an infinity connection object.
'''
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `True`

```

            handler = logging.FileHandler(self.pytest_log_path, delay=True)
            handler.setLevel(logging.DEBUG)
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `terminate_timeout`

```
        kill: bool = False,
        terminate_timeout: int = 60,
        check_kill: bool = True,
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `test`

```
        self.infinity_path = infinity_path
        self.pytest_log_path = "restart_test_pytest.log"

```

[↑ Back to docs](infinity_runner_py_docs.md)

### `time`

```
import psutil
import time
import infinity
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `timeout`

```

        self.script_path = "./scripts/timeout_kill.sh"
        self.infinity_path = infinity_path
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `timeout_kill`

```

        self.script_path = "./scripts/timeout_kill.sh"
        self.infinity_path = infinity_path
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `tmp`

```
        os.system(
            f"rm -rf {self.data_dir}/catalog {self.data_dir}/data {self.data_dir}/log {self.data_dir}/persistence {self.data_dir}/t...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `try`

```
    def connect(self, uri: str):
        try_n = 15
        infinity_obj = None
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `try_n`

```
    def connect(self, uri: str):
        try_n = 15
        infinity_obj = None
```

[↑ Back to docs](infinity_runner_py_docs.md)


## U

### `uninit`

```

    def uninit(self, kill: bool = False, timeout: int = 60):
        if self.process is None:
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `unset`

```

        # unset env LD_PRELOAD, ASAN_OPTIONS
        my_env = os.environ.copy()
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `uri`

```

    def connect(self, uri: str):
        try_n = 15
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `used`

```
'''
This decorator is used to run a test function with an infinity connection object.
'''
```

[↑ Back to docs](infinity_runner_py_docs.md)


## V

### `var`

```
    def __init__(self, infinity_path: str, config_path: str, logger=None):
        self.data_dir = "/var/infinity"
        self.default_config_path = ...
```

[↑ Back to docs](infinity_runner_py_docs.md)


## W

### `wait`

```

        return_code = self.process.wait()
        self.logger.info(f"return code: {return_code}")
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `wal`

```
        os.system(
            f"rm -rf {self.data_dir}/catalog {self.data_dir}/data {self.data_dir}/log {self.data_dir}/persistence {self.data_dir}/t...
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `warn`

```
                else:
                    self.logger.warn(str(e))
                sleep_time = 1 * (count + 1)
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `while`

```
        #     time.sleep(1)
        #     while any(psutil.pid_exists(pid) for pid in pids):
        #         time.sleep(1)
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `with`

```
'''
This decorator is used to run a test function with an infinity connection object.
'''
```

[↑ Back to docs](infinity_runner_py_docs.md)

### `wrapper`

```
    def decorator(f):
        def wrapper(*args, **kwargs):
            infinity_runner.init(config_path)
```

[↑ Back to docs](infinity_runner_py_docs.md)


## X

### `X_OK`

```

        if not os.access(self.infinity_path, os.X_OK):
            raise Exception(f"{self.infinity_path} is not executable.")
```

[↑ Back to docs](infinity_runner_py_docs.md)


## _

### `__init__`

```
class InfinityRunner:
    def __init__(self, infinity_path: str, config_path: str, logger=None):
        self.data_dir = "/var/infinity"
```

[↑ Back to docs](infinity_runner_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
