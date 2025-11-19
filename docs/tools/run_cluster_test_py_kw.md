# Keywords Index: run_cluster_test.py

**Source:** `tools/run_cluster_test.py`
**Total Keywords:** 51

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Python cluster test for infinity")
    parser.add_argument(
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `action`

```
        "--use_sudo",
        action="store_true",
        default=False,
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `add_argument`

```
    parser = argparse.ArgumentParser(description="Python cluster test for infinity")
    parser.add_argument(
        "--infinity_path",
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `append`

```
    if use_sudo:
        cmd.append("--use_sudo")
    process = subprocess.Popen(cmd)
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `argparse`

```
import argparse
import os
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `args`

```

    args = parser.parse_args()
    infinity_path = args.infinity_path
```

[↑ Back to docs](run_cluster_test_py_docs.md)


## B

### `build`

```
        type=str,
        default="./build/Debug/src/infinity",
    )
```

[↑ Back to docs](run_cluster_test_py_docs.md)


## C

### `cluster`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Python cluster test for infinity")
    parser.add_argument(
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `cmd`

```

    cmd = [
        python_executable,
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `command`

```
        default=False,
        help="Use sudo to run command",
    )
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `current_path`

```

    current_path = os.getcwd()
    python_test_dir = current_path + "/python"
```

[↑ Back to docs](run_cluster_test_py_docs.md)


## D

### `Debug`

```
        type=str,
        default="./build/Debug/src/infinity",
    )
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `default`

```
        type=str,
        default="./build/Debug/src/infinity",
    )
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `description`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Python cluster test for infinity")
    parser.add_argument(
```

[↑ Back to docs](run_cluster_test_py_docs.md)


## E

### `else`

```
        test_case = f"{python_test_dir}/test_cluster/{args.test_case}"
    else:
        test_case = f"{python_test_dir}/test_cluster"
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `executable`

```

python_executable = sys.executable

```

[↑ Back to docs](run_cluster_test_py_docs.md)


## F

### `False`

```
        type=str,
        required=False,
    )
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `for`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Python cluster test for infinity")
    parser.add_argument(
```

[↑ Back to docs](run_cluster_test_py_docs.md)


## G

### `getcwd`

```

    current_path = os.getcwd()
    python_test_dir = current_path + "/python"
```

[↑ Back to docs](run_cluster_test_py_docs.md)


## H

### `help`

```
        default=False,
        help="Use sudo to run command",
    )
```

[↑ Back to docs](run_cluster_test_py_docs.md)


## I

### `import`

```
import argparse
import os
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `infinity`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Python cluster test for infinity")
    parser.add_argument(
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `infinity_path`

```
    parser.add_argument(
        "--infinity_path",
        type=str,
```

[↑ Back to docs](run_cluster_test_py_docs.md)


## N

### `None`

```

    test_case = None
    if args.test_case:
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `not`

```
        "-m",
        "not slow",
    ]
```

[↑ Back to docs](run_cluster_test_py_docs.md)


## P

### `Popen`

```
        cmd.append("--use_sudo")
    process = subprocess.Popen(cmd)
    process.wait()
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `Python`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Python cluster test for infinity")
    parser.add_argument(
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `parse_args`

```

    args = parser.parse_args()
    infinity_path = args.infinity_path
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Python cluster test for infinity")
    parser.add_argument(
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `process`

```
import os
import subprocess
import sys
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `pytest`

```
        "-m",
        "pytest",
        "-v",
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `python`

```

python_executable = sys.executable

```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `python_executable`

```

python_executable = sys.executable

```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `python_test_dir`

```
    current_path = os.getcwd()
    python_test_dir = current_path + "/python"

```

[↑ Back to docs](run_cluster_test_py_docs.md)


## R

### `required`

```
        type=str,
        required=False,
    )
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `run`

```
        default=False,
        help="Use sudo to run command",
    )
```

[↑ Back to docs](run_cluster_test_py_docs.md)


## S

### `short`

```
        "-v",
        "--tb=short",
        test_case,
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `slow`

```
        "-m",
        "not slow",
    ]
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `src`

```
        type=str,
        default="./build/Debug/src/infinity",
    )
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `store_true`

```
        "--use_sudo",
        action="store_true",
        default=False,
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `str`

```
        "--infinity_path",
        type=str,
        default="./build/Debug/src/infinity",
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `subprocess`

```
import os
import subprocess
import sys
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `sudo`

```
    parser.add_argument(
        "--use_sudo",
        action="store_true",
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `sys`

```
import subprocess
import sys

```

[↑ Back to docs](run_cluster_test_py_docs.md)


## T

### `test`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Python cluster test for infinity")
    parser.add_argument(
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `test_case`

```
    parser.add_argument(
        "--test_case",
        type=str,
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `test_cluster`

```
    if args.test_case:
        test_case = f"{python_test_dir}/test_cluster/{args.test_case}"
    else:
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `type`

```
        "--infinity_path",
        type=str,
        default="./build/Debug/src/infinity",
```

[↑ Back to docs](run_cluster_test_py_docs.md)


## U

### `Use`

```
        default=False,
        help="Use sudo to run command",
    )
```

[↑ Back to docs](run_cluster_test_py_docs.md)

### `use_sudo`

```
    parser.add_argument(
        "--use_sudo",
        action="store_true",
```

[↑ Back to docs](run_cluster_test_py_docs.md)


## W

### `wait`

```
    process = subprocess.Popen(cmd)
    process.wait()

```

[↑ Back to docs](run_cluster_test_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
