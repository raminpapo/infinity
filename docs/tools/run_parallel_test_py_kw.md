# Keywords Index: run_parallel_test.py

**Source:** `tools/run_parallel_test.py`
**Total Keywords:** 84

---


## A

### `ArgumentParser`

```
    python_test_dir = current_path + "/python/"
    parser = argparse.ArgumentParser(description="Python SDK Test For Infinity")
    parser.add_argume...
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `add_argument`

```
    parser = argparse.ArgumentParser(description="Python SDK Test For Infinity")
    parser.add_argument(
        "-m",
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `and`

```
        type=str,
        default="not complex and not slow",
        dest="pytest_mark",
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `arg`

```
import argparse
import os
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `argparse`

```
import argparse
import os
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `args`

```
    print(f"start pysdk test with {pytest_mark}")
    args = [
        python_executable,
```

[↑ Back to docs](run_parallel_test_py_docs.md)


## C

### `capture`

```
        "error",
        # "--capture=tee-sys",
        "--tb=short",
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `complex`

```
        type=str,
        default="not complex and not slow",
        dest="pytest_mark",
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `cost`

```
    print("Test finished.")
    print("Time cost: {}s".format(end - start))

```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `current_path`

```
    print("Note: this script must be run under root directory of the project.")
    current_path = os.getcwd()
    python_test_dir = current_path + "/...
```

[↑ Back to docs](run_parallel_test_py_docs.md)


## D

### `def`

```

def python_sdk_test(python_test_dir: str, pytest_mark: str, test_case: str = ""):
    print("python test path is {}".format(python_test_dir))
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `default`

```
        type=str,
        default="not complex and not slow",
        dest="pytest_mark",
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `description`

```
    python_test_dir = current_path + "/python/"
    parser = argparse.ArgumentParser(description="Python SDK Test For Infinity")
    parser.add_argume...
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `dest`

```
        default="not complex and not slow",
        dest="pytest_mark",
    )
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `directory`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    current_path = os.getcwd()
```

[↑ Back to docs](run_parallel_test_py_docs.md)


## E

### `Exception`

```
    if process.returncode != 0:
        raise Exception(f"An error occurred: {process.stderr}")

```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `else`

```
    ]
    quoted_args = ['"' + arg + '"' if " " in arg else arg for arg in args]
    print(" ".join(quoted_args))
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `end`

```
        sys.exit(-1)
    end = time.time()
    print("Test finished.")
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `error`

```
        "-W",
        "error",
        # "--capture=tee-sys",
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `except`

```
        python_sdk_test(python_test_dir, args.pytest_mark, test_case)
    except Exception as e:
        print(e)
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `executable`

```

python_executable = sys.executable

```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `exit`

```
        print(e)
        sys.exit(-1)
    end = time.time()
```

[↑ Back to docs](run_parallel_test_py_docs.md)


## F

### `False`

```
        type=str,
        required=False,
    )
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `For`

```
    python_test_dir = current_path + "/python/"
    parser = argparse.ArgumentParser(description="Python SDK Test For Infinity")
    parser.add_argume...
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `finished`

```

    print("pysdk test finished.")

```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `for`

```
def python_sdk_test(python_test_dir: str, pytest_mark: str, test_case: str = ""):
    print("python test path is {}".format(python_test_dir))
    # ru...
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `format`

```
def python_sdk_test(python_test_dir: str, pytest_mark: str, test_case: str = ""):
    print("python test path is {}".format(python_test_dir))
    # ru...
```

[↑ Back to docs](run_parallel_test_py_docs.md)


## G

### `getcwd`

```
    print("Note: this script must be run under root directory of the project.")
    current_path = os.getcwd()
    python_test_dir = current_path + "/...
```

[↑ Back to docs](run_parallel_test_py_docs.md)


## I

### `Infinity`

```
    python_test_dir = current_path + "/python/"
    parser = argparse.ArgumentParser(description="Python SDK Test For Infinity")
    parser.add_argume...
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `import`

```
import argparse
import os
```

[↑ Back to docs](run_parallel_test_py_docs.md)


## J

### `join`

```
    quoted_args = ['"' + arg + '"' if " " in arg else arg for arg in args]
    print(" ".join(quoted_args))

```

[↑ Back to docs](run_parallel_test_py_docs.md)


## M

### `must`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    current_path = os.getcwd()
```

[↑ Back to docs](run_parallel_test_py_docs.md)


## N

### `Note`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    current_path = os.getcwd()
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `not`

```
        type=str,
        default="not complex and not slow",
        dest="pytest_mark",
```

[↑ Back to docs](run_parallel_test_py_docs.md)


## O

### `occurred`

```
    if process.returncode != 0:
        raise Exception(f"An error occurred: {process.stderr}")

```

[↑ Back to docs](run_parallel_test_py_docs.md)


## P

### `Popen`

```

    process = subprocess.Popen(
        args,
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `Python`

```
    python_test_dir = current_path + "/python/"
    parser = argparse.ArgumentParser(description="Python SDK Test For Infinity")
    parser.add_argume...
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `parallel_test`

```
    if args.test_case:
        test_case = f"{python_test_dir}/parallel_test/{args.test_case}"
    else:
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `parse_args`

```
    )
    args = parser.parse_args()

```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `parser`

```
    python_test_dir = current_path + "/python/"
    parser = argparse.ArgumentParser(description="Python SDK Test For Infinity")
    parser.add_argume...
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `path`

```
def python_sdk_test(python_test_dir: str, pytest_mark: str, test_case: str = ""):
    print("python test path is {}".format(python_test_dir))
    # ru...
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `print`

```
def python_sdk_test(python_test_dir: str, pytest_mark: str, test_case: str = ""):
    print("python test path is {}".format(python_test_dir))
    # ru...
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `process`

```
import os
import subprocess
import sys
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `project`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    current_path = os.getcwd()
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `pysdk`

```
    # run test
    print(f"start pysdk test with {pytest_mark}")
    args = [
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `pytest`

```

def python_sdk_test(python_test_dir: str, pytest_mark: str, test_case: str = ""):
    print("python test path is {}".format(python_test_dir))
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `pytest_mark`

```

def python_sdk_test(python_test_dir: str, pytest_mark: str, test_case: str = ""):
    print("python test path is {}".format(python_test_dir))
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `python`

```

python_executable = sys.executable

```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `python_executable`

```

python_executable = sys.executable

```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `python_sdk_test`

```

def python_sdk_test(python_test_dir: str, pytest_mark: str, test_case: str = ""):
    print("python test path is {}".format(python_test_dir))
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `python_test_dir`

```

def python_sdk_test(python_test_dir: str, pytest_mark: str, test_case: str = ""):
    print("python test path is {}".format(python_test_dir))
```

[↑ Back to docs](run_parallel_test_py_docs.md)


## Q

### `quoted_args`

```
    ]
    quoted_args = ['"' + arg + '"' if " " in arg else arg for arg in args]
    print(" ".join(quoted_args))
```

[↑ Back to docs](run_parallel_test_py_docs.md)


## R

### `raise`

```
    if process.returncode != 0:
        raise Exception(f"An error occurred: {process.stderr}")

```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `required`

```
        type=str,
        required=False,
    )
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `returncode`

```
    process.wait()
    if process.returncode != 0:
        raise Exception(f"An error occurred: {process.stderr}")
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `root`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    current_path = os.getcwd()
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `run`

```
    print("python test path is {}".format(python_test_dir))
    # run test
    print(f"start pysdk test with {pytest_mark}")
```

[↑ Back to docs](run_parallel_test_py_docs.md)


## S

### `SDK`

```
    python_test_dir = current_path + "/python/"
    parser = argparse.ArgumentParser(description="Python SDK Test For Infinity")
    parser.add_argume...
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `Start`

```
        test_case = f"{python_test_dir}/parallel_test"
    print("Start Python SDK testing...")
    start = time.time()
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `script`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    current_path = os.getcwd()
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `short`

```
        # "--capture=tee-sys",
        "--tb=short",
        "-x",
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `slow`

```
        type=str,
        default="not complex and not slow",
        dest="pytest_mark",
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `start`

```
    # run test
    print(f"start pysdk test with {pytest_mark}")
    args = [
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `stderr`

```
        stdout=sys.stdout,
        stderr=sys.stderr,
        universal_newlines=True,
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `stdout`

```
        args,
        stdout=sys.stdout,
        stderr=sys.stderr,
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `str`

```

def python_sdk_test(python_test_dir: str, pytest_mark: str, test_case: str = ""):
    print("python test path is {}".format(python_test_dir))
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `subprocess`

```
import os
import subprocess
import sys
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `sys`

```
import subprocess
import sys
import time
```

[↑ Back to docs](run_parallel_test_py_docs.md)


## T

### `Test`

```
    python_test_dir = current_path + "/python/"
    parser = argparse.ArgumentParser(description="Python SDK Test For Infinity")
    parser.add_argume...
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `Time`

```
    print("Test finished.")
    print("Time cost: {}s".format(end - start))

```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `True`

```
        stderr=sys.stderr,
        universal_newlines=True,
    )
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `tee`

```
        "error",
        # "--capture=tee-sys",
        "--tb=short",
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `test`

```

def python_sdk_test(python_test_dir: str, pytest_mark: str, test_case: str = ""):
    print("python test path is {}".format(python_test_dir))
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `test_case`

```

def python_sdk_test(python_test_dir: str, pytest_mark: str, test_case: str = ""):
    print("python test path is {}".format(python_test_dir))
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `testing`

```
        test_case = f"{python_test_dir}/parallel_test"
    print("Start Python SDK testing...")
    start = time.time()
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `the`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    current_path = os.getcwd()
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `this`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    current_path = os.getcwd()
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `time`

```
import sys
import time

```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `try`

```
    start = time.time()
    try:
        python_sdk_test(python_test_dir, args.pytest_mark, test_case)
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `type`

```
        "--pytest_mark",
        type=str,
        default="not complex and not slow",
```

[↑ Back to docs](run_parallel_test_py_docs.md)


## U

### `under`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    current_path = os.getcwd()
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `universal_newlines`

```
        stderr=sys.stderr,
        universal_newlines=True,
    )
```

[↑ Back to docs](run_parallel_test_py_docs.md)


## W

### `wait`

```
    )
    process.wait()
    if process.returncode != 0:
```

[↑ Back to docs](run_parallel_test_py_docs.md)

### `with`

```
    # run test
    print(f"start pysdk test with {pytest_mark}")
    args = [
```

[↑ Back to docs](run_parallel_test_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
