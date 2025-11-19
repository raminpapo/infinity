# Keywords Index: run_pytest_parallel_continuous.py

**Source:** `tools/run_pytest_parallel_continuous.py`
**Total Keywords:** 76

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Pytest Parallel Continuous")
    parser.add_argument("-t", "--test_sec", ...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `add_argument`

```
    parser = argparse.ArgumentParser(description="Pytest Parallel Continuous")
    parser.add_argument("-t", "--test_sec", type=int, default=TEST_SEC,...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `and`

```
from concurrent import futures
from run_pytest_parallel import run_command
import time
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `argparse`

```
import time
import argparse

```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `args`

```
    parser.add_argument("-l", "--log_path", type=str, default=LOG_PATH, dest="log_path")
    args = parser.parse_args()
    test_sec = args.test_sec
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `as_completed`

```
                futs = [executor.submit(run_command, cmd) for cmd in commands]
                for fut in futures.as_completed(futs):
                ...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)


## B

### `begin_time`

```
    command_failed = False
    begin_time = time.time()
    try:
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `break`

```
                            command_failed = True
                            break
                    except RuntimeError as e:
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)


## C

### `Command`

```
                        command, elapsed_time, stdout, stderr = fut.result()
                        print(f"Command '{command}' executed in {elapsed_...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `Continuous`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Pytest Parallel Continuous")
    parser.add_argument("-t", "--test_sec", ...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `cmd`

```
            while not command_failed and time.time() - begin_time < test_sec:
                futs = [executor.submit(run_command, cmd) for cmd in com...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `command`

```
from concurrent import futures
from run_pytest_parallel import run_command
import time
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `command_failed`

```

    command_failed = False
    begin_time = time.time()
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `commands`

```

commands = [
    "python3 tools/run_pysdk_remote_infinity_test.py --pytest_mark='not complex'",
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `complex`

```
commands = [
    "python3 tools/run_pysdk_remote_infinity_test.py --pytest_mark='not complex'",
    "python3 tools/run_parallel_test.py --pytest_mark=...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `concurrent`

```
from concurrent import futures
from run_pytest_parallel import run_command
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)


## D

### `default`

```
    parser = argparse.ArgumentParser(description="Pytest Parallel Continuous")
    parser.add_argument("-t", "--test_sec", type=int, default=TEST_SEC,...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Pytest Parallel Continuous")
    parser.add_argument("-t", "--test_sec", ...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `dest`

```
    parser = argparse.ArgumentParser(description="Pytest Parallel Continuous")
    parser.add_argument("-t", "--test_sec", type=int, default=TEST_SEC,...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)


## E

### `Exception`

```

    except Exception as e:
        print(e)
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `elapsed_time`

```
                    try:
                        command, elapsed_time, stdout, stderr = fut.result()
                        print(f"Command '{comman...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `error`

```
                        if stderr:
                            print(f"Command '{command}' error:\n{stderr}")
                            command_fail...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `except`

```
                            break
                    except RuntimeError as e:
                        print(e)
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `executed`

```
                        command, elapsed_time, stdout, stderr = fut.result()
                        print(f"Command '{command}' executed in {elapsed_...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `executor`

```
    try:
        with futures.ProcessPoolExecutor(max_workers=1) as executor:
            while not command_failed and time.time() - begin_time < test...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `exit`

```
    if command_failed:
        exit(-1)

```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)


## F

### `False`

```

    command_failed = False
    begin_time = time.time()
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `for`

```
            while not command_failed and time.time() - begin_time < test_sec:
                futs = [executor.submit(run_command, cmd) for cmd in com...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `from`

```
from concurrent import futures
from run_pytest_parallel import run_command
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `fut`

```
from concurrent import futures
from run_pytest_parallel import run_command
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `futs`

```
            while not command_failed and time.time() - begin_time < test_sec:
                futs = [executor.submit(run_command, cmd) for cmd in com...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `futures`

```
from concurrent import futures
from run_pytest_parallel import run_command
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)


## H

### `hour`

```
LOG_PATH = "/var/infinity/log/infinity.log"
# TEST_SEC = 3600 # 1 hour
TEST_SEC = 10  # run once
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)


## I

### `import`

```
from concurrent import futures
from run_pytest_parallel import run_command
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `infinity`

```
commands = [
    "python3 tools/run_pysdk_remote_infinity_test.py --pytest_mark='not complex'",
    "python3 tools/run_parallel_test.py --pytest_mark=...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `infinity_log_path`

```
    test_sec = args.test_sec
    infinity_log_path = args.log_path

```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `int`

```
    parser = argparse.ArgumentParser(description="Pytest Parallel Continuous")
    parser.add_argument("-t", "--test_sec", type=int, default=TEST_SEC,...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)


## L

### `LOG_PATH`

```

LOG_PATH = "/var/infinity/log/infinity.log"
# TEST_SEC = 3600 # 1 hour
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `log`

```
    "python3 tools/run_http_api.py --pytest_mark='not complex'",
    "python3 tools/sqllogictest.py"
]
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `log_path`

```
    parser.add_argument("-t", "--test_sec", type=int, default=TEST_SEC, dest="test_sec")
    parser.add_argument("-l", "--log_path", type=str, default...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)


## M

### `max_workers`

```
    try:
        with futures.ProcessPoolExecutor(max_workers=1) as executor:
            while not command_failed and time.time() - begin_time < test...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)


## N

### `not`

```
commands = [
    "python3 tools/run_pysdk_remote_infinity_test.py --pytest_mark='not complex'",
    "python3 tools/run_parallel_test.py --pytest_mark=...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)


## O

### `once`

```
# TEST_SEC = 3600 # 1 hour
TEST_SEC = 10  # run once

```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `output`

```
                        print(f"Command '{command}' executed in {elapsed_time:.2f} seconds")
                        print(f"Command '{command}' outpu...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)


## P

### `Parallel`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Pytest Parallel Continuous")
    parser.add_argument("-t", "--test_sec", ...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `ProcessPoolExecutor`

```
    try:
        with futures.ProcessPoolExecutor(max_workers=1) as executor:
            while not command_failed and time.time() - begin_time < test...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `Pytest`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Pytest Parallel Continuous")
    parser.add_argument("-t", "--test_sec", ...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `parse_args`

```
    parser.add_argument("-l", "--log_path", type=str, default=LOG_PATH, dest="log_path")
    args = parser.parse_args()
    test_sec = args.test_sec
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Pytest Parallel Continuous")
    parser.add_argument("-t", "--test_sec", ...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `print`

```
                        command, elapsed_time, stdout, stderr = fut.result()
                        print(f"Command '{command}' executed in {elapsed_...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `pytest_mark`

```
commands = [
    "python3 tools/run_pysdk_remote_infinity_test.py --pytest_mark='not complex'",
    "python3 tools/run_parallel_test.py --pytest_mark=...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `python3`

```
commands = [
    "python3 tools/run_pysdk_remote_infinity_test.py --pytest_mark='not complex'",
    "python3 tools/run_parallel_test.py --pytest_mark=...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)


## R

### `RuntimeError`

```
                            break
                    except RuntimeError as e:
                        print(e)
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `result`

```
                    try:
                        command, elapsed_time, stdout, stderr = fut.result()
                        print(f"Command '{comman...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `run`

```
from concurrent import futures
from run_pytest_parallel import run_command
import time
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `run_command`

```
from concurrent import futures
from run_pytest_parallel import run_command
import time
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `run_http_api`

```
    "python3 tools/run_parallel_test.py --pytest_mark='not complex'",
    "python3 tools/run_http_api.py --pytest_mark='not complex'",
    "python3 to...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `run_parallel_test`

```
    "python3 tools/run_pysdk_remote_infinity_test.py --pytest_mark='not complex'",
    "python3 tools/run_parallel_test.py --pytest_mark='not complex'...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `run_pysdk_remote_infinity_test`

```
commands = [
    "python3 tools/run_pysdk_remote_infinity_test.py --pytest_mark='not complex'",
    "python3 tools/run_parallel_test.py --pytest_mark=...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `run_pytest_parallel`

```
from concurrent import futures
from run_pytest_parallel import run_command
import time
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)


## S

### `seconds`

```
                        command, elapsed_time, stdout, stderr = fut.result()
                        print(f"Command '{command}' executed in {elapsed_...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `sqllogictest`

```
    "python3 tools/run_http_api.py --pytest_mark='not complex'",
    "python3 tools/sqllogictest.py"
]
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `stderr`

```
                    try:
                        command, elapsed_time, stdout, stderr = fut.result()
                        print(f"Command '{comman...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `stdout`

```
                    try:
                        command, elapsed_time, stdout, stderr = fut.result()
                        print(f"Command '{comman...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `str`

```
    parser.add_argument("-t", "--test_sec", type=int, default=TEST_SEC, dest="test_sec")
    parser.add_argument("-l", "--log_path", type=str, default...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `submit`

```
            while not command_failed and time.time() - begin_time < test_sec:
                futs = [executor.submit(run_command, cmd) for cmd in com...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)


## T

### `TEST_SEC`

```
LOG_PATH = "/var/infinity/log/infinity.log"
# TEST_SEC = 3600 # 1 hour
TEST_SEC = 10  # run once
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `True`

```
                            print(f"Command '{command}' error:\n{stderr}")
                            command_failed = True
                         ...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `test_sec`

```
    parser = argparse.ArgumentParser(description="Pytest Parallel Continuous")
    parser.add_argument("-t", "--test_sec", type=int, default=TEST_SEC,...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `time`

```
from run_pytest_parallel import run_command
import time
import argparse
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `tools`

```
commands = [
    "python3 tools/run_pysdk_remote_infinity_test.py --pytest_mark='not complex'",
    "python3 tools/run_parallel_test.py --pytest_mark=...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `try`

```
    begin_time = time.time()
    try:
        with futures.ProcessPoolExecutor(max_workers=1) as executor:
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `type`

```
    parser = argparse.ArgumentParser(description="Pytest Parallel Continuous")
    parser.add_argument("-t", "--test_sec", type=int, default=TEST_SEC,...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)


## V

### `var`

```

LOG_PATH = "/var/infinity/log/infinity.log"
# TEST_SEC = 3600 # 1 hour
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)


## W

### `while`

```
        with futures.ProcessPoolExecutor(max_workers=1) as executor:
            while not command_failed and time.time() - begin_time < test_sec:
   ...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)

### `with`

```
    try:
        with futures.ProcessPoolExecutor(max_workers=1) as executor:
            while not command_failed and time.time() - begin_time < test...
```

[↑ Back to docs](run_pytest_parallel_continuous_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
