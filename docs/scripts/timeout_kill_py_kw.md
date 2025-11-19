# Keywords Index: timeout_kill.py

**Source:** `scripts/timeout_kill.py`
**Total Keywords:** 75

---


## A

### `All`

```
        if all_dead:
            print("All processes have terminated successfully.")
            sys.exit(0)
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `all`

```
def timeout_kill(duration: int, pids: list[int]):
    # Send SIGTERM to all specified processes
    for pid in pids:
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `all_dead`

```
    while True:
        all_dead = True
        for pid in pids:
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `argv`

```
if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Usage: {} <duration_in_seconds> [pids]".format(sys.argv[0]))
```

[↑ Back to docs](timeout_kill_py_docs.md)


## B

### `break`

```
                all_dead = False
                break

```

[↑ Back to docs](timeout_kill_py_docs.md)

### `bytes`

```

def timeout_kill(timeout: int, process: Popen[bytes], logger:logging.Logger = None):
    if logger is None:
```

[↑ Back to docs](timeout_kill_py_docs.md)


## C

### `code`

```
        ret = process.wait(timeout)
        logger.debug(f"process {process.pid} exited with code {ret}")
    except TimeoutExpired:
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `continue`

```
                print(f"Process {pid} has terminated.")
                continue
            else:
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `current_time`

```

        current_time = time.time()
        if current_time >= end_time:
```

[↑ Back to docs](timeout_kill_py_docs.md)


## D

### `debug`

```
        ret = process.wait(timeout)
        logger.debug(f"process {process.pid} exited with code {ret}")
    except TimeoutExpired:
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `def`

```

def timeout_kill(duration: int, pids: list[int]):
    # Send SIGTERM to all specified processes
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `did`

```
        if current_time >= end_time:
            print("Some processes did not terminate in time. Sending SIGKILL.")
            for pid in pids:
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `duration`

```

def timeout_kill(duration: int, pids: list[int]):
    # Send SIGTERM to all specified processes
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `duration_in_seconds`

```
    if len(sys.argv) < 2:
        print("Usage: {} <duration_in_seconds> [pids]".format(sys.argv[0]))
        sys.exit(1)
```

[↑ Back to docs](timeout_kill_py_docs.md)


## E

### `else`

```
                continue
            else:
                print(f"Process {pid} is still running.")
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `end_time`

```
    start_time = time.time()
    end_time = start_time + duration

```

[↑ Back to docs](timeout_kill_py_docs.md)

### `error`

```
    except TimeoutExpired:
        logger.error(f"process {process.pid} timeout, killed.")
        ret = process.kill()
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `except`

```
            os.kill(pid, signal.SIGTERM)
        except ProcessLookupError:
            pass
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `exit`

```
            print("All processes have terminated successfully.")
            sys.exit(0)

```

[↑ Back to docs](timeout_kill_py_docs.md)

### `exited`

```
        ret = process.wait(timeout)
        logger.debug(f"process {process.pid} exited with code {ret}")
    except TimeoutExpired:
```

[↑ Back to docs](timeout_kill_py_docs.md)


## F

### `False`

```
                print(f"Process {pid} is still running.")
                all_dead = False
                break
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `for`

```
    # Send SIGTERM to all specified processes
    for pid in pids:
        try:
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `format`

```
    if len(sys.argv) < 2:
        print("Usage: {} <duration_in_seconds> [pids]".format(sys.argv[0]))
        sys.exit(1)
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `from`

```
import logging
from subprocess import Popen, TimeoutExpired
import sys
```

[↑ Back to docs](timeout_kill_py_docs.md)


## H

### `has`

```
            except ProcessLookupError:
                print(f"Process {pid} has terminated.")
                continue
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `have`

```
        if all_dead:
            print("All processes have terminated successfully.")
            sys.exit(0)
```

[↑ Back to docs](timeout_kill_py_docs.md)


## I

### `import`

```
import logging
from subprocess import Popen, TimeoutExpired
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `int`

```

def timeout_kill(duration: int, pids: list[int]):
    # Send SIGTERM to all specified processes
```

[↑ Back to docs](timeout_kill_py_docs.md)


## K

### `kill`

```

def timeout_kill(duration: int, pids: list[int]):
    # Send SIGTERM to all specified processes
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `killed`

```
    except TimeoutExpired:
        logger.error(f"process {process.pid} timeout, killed.")
        ret = process.kill()
```

[↑ Back to docs](timeout_kill_py_docs.md)


## L

### `Logger`

```

def timeout_kill(timeout: int, process: Popen[bytes], logger:logging.Logger = None):
    if logger is None:
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `len`

```
if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Usage: {} <duration_in_seconds> [pids]".format(sys.argv[0]))
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `list`

```

def timeout_kill(duration: int, pids: list[int]):
    # Send SIGTERM to all specified processes
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `logger`

```

def timeout_kill(timeout: int, process: Popen[bytes], logger:logging.Logger = None):
    if logger is None:
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `logging`

```
import logging
from subprocess import Popen, TimeoutExpired
```

[↑ Back to docs](timeout_kill_py_docs.md)


## N

### `None`

```

def timeout_kill(timeout: int, process: Popen[bytes], logger:logging.Logger = None):
    if logger is None:
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `not`

```
        if current_time >= end_time:
            print("Some processes did not terminate in time. Sending SIGKILL.")
            for pid in pids:
```

[↑ Back to docs](timeout_kill_py_docs.md)


## P

### `Popen`

```
import logging
from subprocess import Popen, TimeoutExpired
import sys
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `Process`

```
            os.kill(pid, signal.SIGTERM)
        except ProcessLookupError:
            pass
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `ProcessLookupError`

```
            os.kill(pid, signal.SIGTERM)
        except ProcessLookupError:
            pass
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `pass`

```
        except ProcessLookupError:
            pass

```

[↑ Back to docs](timeout_kill_py_docs.md)

### `pid`

```

def timeout_kill(duration: int, pids: list[int]):
    # Send SIGTERM to all specified processes
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `pids`

```

def timeout_kill(duration: int, pids: list[int]):
    # Send SIGTERM to all specified processes
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `print`

```
            except ProcessLookupError:
                print(f"Process {pid} has terminated.")
                continue
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `process`

```
import logging
from subprocess import Popen, TimeoutExpired
import sys
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `processes`

```
def timeout_kill(duration: int, pids: list[int]):
    # Send SIGTERM to all specified processes
    for pid in pids:
```

[↑ Back to docs](timeout_kill_py_docs.md)


## R

### `raise`

```
        ret = process.kill()
        raise

```

[↑ Back to docs](timeout_kill_py_docs.md)

### `ret`

```
    try:
        ret = process.wait(timeout)
        logger.debug(f"process {process.pid} exited with code {ret}")
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `root`

```
    if logger is None:
        logger = logging.root
    process.terminate()
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `running`

```
            else:
                print(f"Process {pid} is still running.")
                all_dead = False
```

[↑ Back to docs](timeout_kill_py_docs.md)


## S

### `SIGKILL`

```
        if current_time >= end_time:
            print("Some processes did not terminate in time. Sending SIGKILL.")
            for pid in pids:
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `SIGTERM`

```
def timeout_kill(duration: int, pids: list[int]):
    # Send SIGTERM to all specified processes
    for pid in pids:
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `Send`

```
def timeout_kill(duration: int, pids: list[int]):
    # Send SIGTERM to all specified processes
    for pid in pids:
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `Sending`

```
        if current_time >= end_time:
            print("Some processes did not terminate in time. Sending SIGKILL.")
            for pid in pids:
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `Some`

```
        if current_time >= end_time:
            print("Some processes did not terminate in time. Sending SIGKILL.")
            for pid in pids:
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `signal`

```
import os
import signal

```

[↑ Back to docs](timeout_kill_py_docs.md)

### `sleep`

```

        time.sleep(1)

```

[↑ Back to docs](timeout_kill_py_docs.md)

### `specified`

```
def timeout_kill(duration: int, pids: list[int]):
    # Send SIGTERM to all specified processes
    for pid in pids:
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `start_time`

```

    start_time = time.time()
    end_time = start_time + duration
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `still`

```
            else:
                print(f"Process {pid} is still running.")
                all_dead = False
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `subprocess`

```
import logging
from subprocess import Popen, TimeoutExpired
import sys
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `successfully`

```
        if all_dead:
            print("All processes have terminated successfully.")
            sys.exit(0)
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `sys`

```
from subprocess import Popen, TimeoutExpired
import sys
import time
```

[↑ Back to docs](timeout_kill_py_docs.md)


## T

### `TimeoutExpired`

```
import logging
from subprocess import Popen, TimeoutExpired
import sys
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `True`

```

    while True:
        all_dead = True
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `terminate`

```
            except ProcessLookupError:
                print(f"Process {pid} has terminated.")
                continue
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `terminated`

```
            except ProcessLookupError:
                print(f"Process {pid} has terminated.")
                continue
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `time`

```
import sys
import time
import os
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `timeout`

```

def timeout_kill(duration: int, pids: list[int]):
    # Send SIGTERM to all specified processes
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `timeout_kill`

```

def timeout_kill(duration: int, pids: list[int]):
    # Send SIGTERM to all specified processes
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `try`

```
    for pid in pids:
        try:
            os.kill(pid, signal.SIGTERM)
```

[↑ Back to docs](timeout_kill_py_docs.md)


## U

### `Usage`

```
    if len(sys.argv) < 2:
        print("Usage: {} <duration_in_seconds> [pids]".format(sys.argv[0]))
        sys.exit(1)
```

[↑ Back to docs](timeout_kill_py_docs.md)


## W

### `wait`

```
    try:
        ret = process.wait(timeout)
        logger.debug(f"process {process.pid} exited with code {ret}")
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `while`

```

    while True:
        all_dead = True
```

[↑ Back to docs](timeout_kill_py_docs.md)

### `with`

```
        ret = process.wait(timeout)
        logger.debug(f"process {process.pid} exited with code {ret}")
    except TimeoutExpired:
```

[↑ Back to docs](timeout_kill_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
