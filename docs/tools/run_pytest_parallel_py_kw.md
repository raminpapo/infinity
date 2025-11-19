# Keywords Index: run_pytest_parallel.py

**Source:** `tools/run_pytest_parallel.py`
**Total Keywords:** 64

---


## A

### `as_completed`

```
import sys
from concurrent.futures import ProcessPoolExecutor, as_completed

```

[↑ Back to docs](run_pytest_parallel_py_docs.md)


## C

### `Command`

```
    if result.returncode != 0:
        raise RuntimeError(f"Command '{command}' failed with return code {result.returncode}\nOutput:\n{result.stdout}\...
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `cmd`

```
        with ProcessPoolExecutor(max_workers=1) as executor:
            futures = [executor.submit(run_command, cmd) for cmd in commands]
           ...
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `code`

```
    elapsed_time = end_time - start_time
    if result.returncode != 0:
        raise RuntimeError(f"Command '{command}' failed with return code {resu...
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `command`

```

commands = [
    "python3 tools/run_pysdk_remote_infinity_test.py",
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `command_failed`

```
    print("Note: this script must be run under root directory of the project.")
    command_failed = False
    try:
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `commands`

```

commands = [
    "python3 tools/run_pysdk_remote_infinity_test.py",
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `concurrent`

```
import sys
from concurrent.futures import ProcessPoolExecutor, as_completed

```

[↑ Back to docs](run_pytest_parallel_py_docs.md)


## D

### `def`

```

def run_command(command):
    start_time = time.time()
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `directory`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    command_failed = False
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)


## E

### `Exception`

```
                    command_failed = True
    except Exception as e:
        print(e)
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `elapsed_time`

```
    end_time = time.time()
    elapsed_time = end_time - start_time
    if result.returncode != 0:
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `end_time`

```
    result = subprocess.run(command, shell=True, stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True)
    end_time = time.time()
    elapsed_tim...
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `error`

```
                    if stderr:
                        print(f"Command '{command}' error:\n{stderr}")
                        command_failed = True
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `except`

```
                        command_failed = True
                except RuntimeError as e:
                    print(e)
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `executed`

```

                    print(f"Command '{command}' executed in {elapsed_time:.2f} seconds")
                    print(f"Command '{command}' output:\n{st...
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `executor`

```
    try:
        with ProcessPoolExecutor(max_workers=1) as executor:
            futures = [executor.submit(run_command, cmd) for cmd in commands]
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `exit`

```
    if command_failed:
        sys.exit(-1)

```

[↑ Back to docs](run_pytest_parallel_py_docs.md)


## F

### `False`

```
    print("Note: this script must be run under root directory of the project.")
    command_failed = False
    try:
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `failed`

```
    if result.returncode != 0:
        raise RuntimeError(f"Command '{command}' failed with return code {result.returncode}\nOutput:\n{result.stdout}\...
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `for`

```
        with ProcessPoolExecutor(max_workers=1) as executor:
            futures = [executor.submit(run_command, cmd) for cmd in commands]
           ...
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `from`

```
import sys
from concurrent.futures import ProcessPoolExecutor, as_completed

```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `future`

```
import sys
from concurrent.futures import ProcessPoolExecutor, as_completed

```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `futures`

```
import sys
from concurrent.futures import ProcessPoolExecutor, as_completed

```

[↑ Back to docs](run_pytest_parallel_py_docs.md)


## I

### `import`

```
import subprocess
import time
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)


## M

### `max_workers`

```
    try:
        with ProcessPoolExecutor(max_workers=1) as executor:
            futures = [executor.submit(run_command, cmd) for cmd in commands]
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `must`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    command_failed = False
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)


## N

### `Note`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    command_failed = False
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)


## O

### `output`

```
                    print(f"Command '{command}' executed in {elapsed_time:.2f} seconds")
                    print(f"Command '{command}' output:\n{std...
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)


## P

### `PIPE`

```
    start_time = time.time()
    result = subprocess.run(command, shell=True, stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True)
    end_time ...
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `ProcessPoolExecutor`

```
import sys
from concurrent.futures import ProcessPoolExecutor, as_completed

```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `print`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    command_failed = False
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `project`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    command_failed = False
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `python3`

```
commands = [
    "python3 tools/run_pysdk_remote_infinity_test.py",
    "python3 tools/run_parallel_test.py",
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)


## R

### `RuntimeError`

```
    if result.returncode != 0:
        raise RuntimeError(f"Command '{command}' failed with return code {result.returncode}\nOutput:\n{result.stdout}\...
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `raise`

```
    if result.returncode != 0:
        raise RuntimeError(f"Command '{command}' failed with return code {result.returncode}\nOutput:\n{result.stdout}\...
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `result`

```
    start_time = time.time()
    result = subprocess.run(command, shell=True, stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True)
    end_time ...
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `return`

```
    elapsed_time = end_time - start_time
    if result.returncode != 0:
        raise RuntimeError(f"Command '{command}' failed with return code {resu...
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `returncode`

```
    elapsed_time = end_time - start_time
    if result.returncode != 0:
        raise RuntimeError(f"Command '{command}' failed with return code {resu...
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `root`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    command_failed = False
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `run`

```
commands = [
    "python3 tools/run_pysdk_remote_infinity_test.py",
    "python3 tools/run_parallel_test.py",
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `run_command`

```

def run_command(command):
    start_time = time.time()
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `run_http_api`

```
    "python3 tools/run_parallel_test.py",
    "python3 tools/run_http_api.py",
    "python3 tools/sqllogictest.py"
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `run_parallel_test`

```
    "python3 tools/run_pysdk_remote_infinity_test.py",
    "python3 tools/run_parallel_test.py",
    "python3 tools/run_http_api.py",
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `run_pysdk_remote_infinity_test`

```
commands = [
    "python3 tools/run_pysdk_remote_infinity_test.py",
    "python3 tools/run_parallel_test.py",
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)


## S

### `script`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    command_failed = False
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `seconds`

```

                    print(f"Command '{command}' executed in {elapsed_time:.2f} seconds")
                    print(f"Command '{command}' output:\n{st...
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `shell`

```
    start_time = time.time()
    result = subprocess.run(command, shell=True, stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True)
    end_time ...
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `sqllogictest`

```
    "python3 tools/run_http_api.py",
    "python3 tools/sqllogictest.py"
]
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `start_time`

```
def run_command(command):
    start_time = time.time()
    result = subprocess.run(command, shell=True, stdout=subprocess.PIPE, stderr=subprocess.PIPE...
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `stderr`

```
    start_time = time.time()
    result = subprocess.run(command, shell=True, stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True)
    end_time ...
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `stdout`

```
    start_time = time.time()
    result = subprocess.run(command, shell=True, stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True)
    end_time ...
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `submit`

```
        with ProcessPoolExecutor(max_workers=1) as executor:
            futures = [executor.submit(run_command, cmd) for cmd in commands]
           ...
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `subprocess`

```
import subprocess
import time
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `sys`

```
import time
import sys
from concurrent.futures import ProcessPoolExecutor, as_completed
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)


## T

### `True`

```
    start_time = time.time()
    result = subprocess.run(command, shell=True, stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True)
    end_time ...
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `text`

```
    start_time = time.time()
    result = subprocess.run(command, shell=True, stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True)
    end_time ...
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `the`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    command_failed = False
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `this`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    command_failed = False
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `time`

```
import subprocess
import time
import sys
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `tools`

```
commands = [
    "python3 tools/run_pysdk_remote_infinity_test.py",
    "python3 tools/run_parallel_test.py",
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)

### `try`

```
    command_failed = False
    try:
        with ProcessPoolExecutor(max_workers=1) as executor:
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)


## U

### `under`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    command_failed = False
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)


## W

### `with`

```
    if result.returncode != 0:
        raise RuntimeError(f"Command '{command}' failed with return code {result.returncode}\nOutput:\n{result.stdout}\...
```

[↑ Back to docs](run_pytest_parallel_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
