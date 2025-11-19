# Keywords Index: run_restart_test_continuously.py

**Source:** `tools/run_restart_test_continuously.py`
**Total Keywords:** 46

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Restart Test Continuously")
    parser.add_argument(
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `add_argument`

```
    parser = argparse.ArgumentParser(description="Restart Test Continuously")
    parser.add_argument(
        "-t",
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `and`

```
    test_fail = False
    while (time.time() - begin_time) < test_sec and not test_fail:
        print(f"Test {test_i}")
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `argparse`

```

import argparse
import os
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `args`

```
    )
    args = parser.parse_args()
    test_sec = args.test_sec
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)


## B

### `begin_time`

```

    begin_time = time.time()
    test_i = 0
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `build`

```
        type=str,
        default="./build/Debug/src/infinity",
        dest="infinity_path",
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)


## C

### `Continuously`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Restart Test Continuously")
    parser.add_argument(
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)


## D

### `Debug`

```
        type=str,
        default="./build/Debug/src/infinity",
        dest="infinity_path",
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `default`

```
        type=int,
        default=TEST_SEC,
        dest="test_sec",
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Restart Test Continuously")
    parser.add_argument(
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `dest`

```
        default=TEST_SEC,
        dest="test_sec",
    )
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)


## E

### `exit`

```
            print(f"Test {test_i} failed")
            sys.exit(1)
        test_i += 1
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)


## F

### `False`

```

    test_fail = False
    while (time.time() - begin_time) < test_sec and not test_fail:
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `failed`

```
            test_fail = True
            print(f"Test {test_i} failed")
            sys.exit(1)
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)


## H

### `hour`

```

# TEST_SEC = 3600 # 1 hour
TEST_SEC = 10 # run once
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)


## I

### `import`

```

import argparse
import os
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `infinity`

```
    parser.add_argument(
        "--infinity_path",
        type=str,
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `infinity_path`

```
    parser.add_argument(
        "--infinity_path",
        type=str,
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `int`

```
        "--test_sec",
        type=int,
        default=TEST_SEC,
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)


## N

### `not`

```
    test_fail = False
    while (time.time() - begin_time) < test_sec and not test_fail:
        print(f"Test {test_i}")
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)


## O

### `once`

```
# TEST_SEC = 3600 # 1 hour
TEST_SEC = 10 # run once

```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)


## P

### `parse_args`

```
    )
    args = parser.parse_args()
    test_sec = args.test_sec
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Restart Test Continuously")
    parser.add_argument(
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `print`

```
    while (time.time() - begin_time) < test_sec and not test_fail:
        print(f"Test {test_i}")
        ret = os.system(f"python3 tools/run_restart...
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `python3`

```
        print(f"Test {test_i}")
        ret = os.system(f"python3 tools/run_restart_test.py --infinity_path={infinity_path} --slow=true")
        if r...
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)


## R

### `Restart`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Restart Test Continuously")
    parser.add_argument(
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `ret`

```
        print(f"Test {test_i}")
        ret = os.system(f"python3 tools/run_restart_test.py --infinity_path={infinity_path} --slow=true")
        if r...
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `run`

```
# TEST_SEC = 3600 # 1 hour
TEST_SEC = 10 # run once

```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `run_restart_test`

```
        print(f"Test {test_i}")
        ret = os.system(f"python3 tools/run_restart_test.py --infinity_path={infinity_path} --slow=true")
        if r...
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)


## S

### `slow`

```
        print(f"Test {test_i}")
        ret = os.system(f"python3 tools/run_restart_test.py --infinity_path={infinity_path} --slow=true")
        if r...
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `src`

```
        type=str,
        default="./build/Debug/src/infinity",
        dest="infinity_path",
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `str`

```
        "--infinity_path",
        type=str,
        default="./build/Debug/src/infinity",
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `sys`

```
import os
import sys
import time
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `system`

```
        print(f"Test {test_i}")
        ret = os.system(f"python3 tools/run_restart_test.py --infinity_path={infinity_path} --slow=true")
        if r...
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)


## T

### `TEST_SEC`

```

# TEST_SEC = 3600 # 1 hour
TEST_SEC = 10 # run once
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `Test`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Restart Test Continuously")
    parser.add_argument(
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `True`

```
        if ret != 0:
            test_fail = True
            print(f"Test {test_i} failed")
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `test_fail`

```

    test_fail = False
    while (time.time() - begin_time) < test_sec and not test_fail:
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `test_i`

```
    begin_time = time.time()
    test_i = 0

```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `test_sec`

```
        "-t",
        "--test_sec",
        type=int,
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `time`

```
import sys
import time

```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `tools`

```
        print(f"Test {test_i}")
        ret = os.system(f"python3 tools/run_restart_test.py --infinity_path={infinity_path} --slow=true")
        if r...
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `true`

```
        print(f"Test {test_i}")
        ret = os.system(f"python3 tools/run_restart_test.py --infinity_path={infinity_path} --slow=true")
        if r...
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)

### `type`

```
        "--test_sec",
        type=int,
        default=TEST_SEC,
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)


## W

### `while`

```
    test_fail = False
    while (time.time() - begin_time) < test_sec and not test_fail:
        print(f"Test {test_i}")
```

[↑ Back to docs](run_restart_test_continuously_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
