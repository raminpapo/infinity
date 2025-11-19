# Keywords Index: run_restart_test.py

**Source:** `tools/run_restart_test.py`
**Total Keywords:** 54

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Python restart test for infinity")
    parser.add_argument(
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `add_argument`

```
    parser = argparse.ArgumentParser(description="Python restart test for infinity")
    parser.add_argument(
        "--infinity_path",
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `argparse`

```
import subprocess
import argparse
import sys
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `args`

```

    args = parser.parse_args()
    infinity_path = args.infinity_path
```

[↑ Back to docs](run_restart_test_py_docs.md)


## B

### `bool`

```
        "--slow",
        type=bool,
        default=False,
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `build`

```
        type=str,
        default="./build/Debug/src/infinity",
    )
```

[↑ Back to docs](run_restart_test_py_docs.md)


## C

### `case`

```
    parser.add_argument(
        "--test_case",
        type=str,
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `current_path`

```

    current_path = os.getcwd()
    python_test_dir = current_path + "/python"
```

[↑ Back to docs](run_restart_test_py_docs.md)


## D

### `Debug`

```
        type=str,
        default="./build/Debug/src/infinity",
    )
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `default`

```
        type=str,
        default="./build/Debug/src/infinity",
    )
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Python restart test for infinity")
    parser.add_argument(
```

[↑ Back to docs](run_restart_test_py_docs.md)


## E

### `else`

```
        test_case = f"{python_test_dir}/restart_test/{args.test_case}"
    else:
        test_case = f"{python_test_dir}/restart_test"
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `error`

```
                    # "-W",
                    # "error",
                    # "-k",
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `executable`

```

python_executable = sys.executable

```

[↑ Back to docs](run_restart_test_py_docs.md)

### `exit`

```
            print(f"An error occurred: {process.stderr}")
            sys.exit(-1)

```

[↑ Back to docs](run_restart_test_py_docs.md)


## F

### `False`

```
        type=bool,
        default=False,
    )
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `for`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Python restart test for infinity")
    parser.add_argument(
```

[↑ Back to docs](run_restart_test_py_docs.md)


## G

### `getcwd`

```

    current_path = os.getcwd()
    python_test_dir = current_path + "/python"
```

[↑ Back to docs](run_restart_test_py_docs.md)


## I

### `idx`

```

    for idx in range(loop):
        print(f"Running test case: {test_case}, loop: {idx + 1}/{loop}")
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `import`

```
import subprocess
import argparse
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `infinity`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Python restart test for infinity")
    parser.add_argument(
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `infinity_path`

```
    parser.add_argument(
        "--infinity_path",
        type=str,
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `int`

```
        "--loop",
        type=int,
        required=False,
```

[↑ Back to docs](run_restart_test_py_docs.md)


## L

### `loop`

```
    parser.add_argument(
        "--loop",
        type=int,
```

[↑ Back to docs](run_restart_test_py_docs.md)


## N

### `not`

```
        print(f"Running test case: {test_case}, loop: {idx + 1}/{loop}")
        if not slow:
            process = subprocess.Popen(
```

[↑ Back to docs](run_restart_test_py_docs.md)


## O

### `occurred`

```
        if process.returncode != 0:
            print(f"An error occurred: {process.stderr}")
            sys.exit(-1)
```

[↑ Back to docs](run_restart_test_py_docs.md)


## P

### `Popen`

```
        if not slow:
            process = subprocess.Popen(
                [
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `Python`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Python restart test for infinity")
    parser.add_argument(
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `parse_args`

```

    args = parser.parse_args()
    infinity_path = args.infinity_path
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Python restart test for infinity")
    parser.add_argument(
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `print`

```
    for idx in range(loop):
        print(f"Running test case: {test_case}, loop: {idx + 1}/{loop}")
        if not slow:
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `process`

```
import subprocess
import argparse
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `pytest`

```
                    "-m",
                    "pytest",
                    "-v",
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `python`

```

python_executable = sys.executable

```

[↑ Back to docs](run_restart_test_py_docs.md)

### `python_executable`

```

python_executable = sys.executable

```

[↑ Back to docs](run_restart_test_py_docs.md)

### `python_test_dir`

```
    current_path = os.getcwd()
    python_test_dir = current_path + "/python"

```

[↑ Back to docs](run_restart_test_py_docs.md)


## R

### `Running`

```
    for idx in range(loop):
        print(f"Running test case: {test_case}, loop: {idx + 1}/{loop}")
        if not slow:
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `range`

```

    for idx in range(loop):
        print(f"Running test case: {test_case}, loop: {idx + 1}/{loop}")
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `required`

```
        type=str,
        required=False,
    )
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `restart`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Python restart test for infinity")
    parser.add_argument(
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `restart_test`

```
    if args.test_case:
        test_case = f"{python_test_dir}/restart_test/{args.test_case}"
    else:
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `returncode`

```
        process.wait()
        if process.returncode != 0:
            print(f"An error occurred: {process.stderr}")
```

[↑ Back to docs](run_restart_test_py_docs.md)


## S

### `short`

```
                    "-v",
                    "--tb=short",
                    test_case,
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `slow`

```
    parser.add_argument(
        "--slow",
        type=bool,
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `src`

```
        type=str,
        default="./build/Debug/src/infinity",
    )
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `stderr`

```
        if process.returncode != 0:
            print(f"An error occurred: {process.stderr}")
            sys.exit(-1)
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `str`

```
        "--infinity_path",
        type=str,
        default="./build/Debug/src/infinity",
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `subprocess`

```
import subprocess
import argparse
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `sys`

```
import argparse
import sys
import os
```

[↑ Back to docs](run_restart_test_py_docs.md)


## T

### `test`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Python restart test for infinity")
    parser.add_argument(
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `test_case`

```
    parser.add_argument(
        "--test_case",
        type=str,
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `test_optimize_from_different_database`

```
                    # "-k",
                    # "test_optimize_from_different_database"
                ]
```

[↑ Back to docs](run_restart_test_py_docs.md)

### `type`

```
        "--infinity_path",
        type=str,
        default="./build/Debug/src/infinity",
```

[↑ Back to docs](run_restart_test_py_docs.md)


## W

### `wait`

```
            )
        process.wait()
        if process.returncode != 0:
```

[↑ Back to docs](run_restart_test_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
