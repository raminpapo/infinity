# Keywords Index: run_benchmark.py

**Source:** `tools/run_benchmark.py`
**Total Keywords:** 74

---


## A

### `all_benchmark_cmds`

```
    # run test
    all_benchmark_cmds = [
        [f"{benchmark_dir}blocking_scheduler/blocking_scheduler_benchmark"],
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `ann_ivfflat_benchmark`

```
            "|",
            f"{benchmark_dir}embedding/ann_ivfflat_benchmark",
        ],
```

[↑ Back to docs](run_benchmark_py_docs.md)


## B

### `benchmark`

```

def benchmark_test(benchmark_dir: str):
    print("benchmark path is {}".format(benchmark_dir))
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `benchmark_dir`

```

def benchmark_test(benchmark_dir: str):
    print("benchmark path is {}".format(benchmark_dir))
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `benchmark_test`

```

def benchmark_test(benchmark_dir: str):
    print("benchmark path is {}".format(benchmark_dir))
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `bin`

```
#! /usr/bin/env python3
import os
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `blocking_scheduler`

```
    all_benchmark_cmds = [
        [f"{benchmark_dir}blocking_scheduler/blocking_scheduler_benchmark"],
        [f"{benchmark_dir}csv/csv_benchmark"],
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `blocking_scheduler_benchmark`

```
    all_benchmark_cmds = [
        [f"{benchmark_dir}blocking_scheduler/blocking_scheduler_benchmark"],
        [f"{benchmark_dir}csv/csv_benchmark"],
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `build`

```
    current_path = os.getcwd()
    benchmark_dir = current_path + "/cmake-build-release/benchmark/"

```

[↑ Back to docs](run_benchmark_py_docs.md)


## C

### `centroids`

```
            "echo",
            "'1 1 centroids'",
            "|",
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `cmake`

```
    current_path = os.getcwd()
    benchmark_dir = current_path + "/cmake-build-release/benchmark/"

```

[↑ Back to docs](run_benchmark_py_docs.md)

### `cost`

```
    print("Test finished.")
    print("Time cost: {}s".format(end - start))

```

[↑ Back to docs](run_benchmark_py_docs.md)

### `cpp`

```

    print("Start cpp benchmark...")
    start = time.time()
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `csv`

```
        [f"{benchmark_dir}blocking_scheduler/blocking_scheduler_benchmark"],
        [f"{benchmark_dir}csv/csv_benchmark"],
        [f"{benchmark_dir}...
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `csv_benchmark`

```
        [f"{benchmark_dir}blocking_scheduler/blocking_scheduler_benchmark"],
        [f"{benchmark_dir}csv/csv_benchmark"],
        [f"{benchmark_dir}...
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `current_path`

```
    print("Note: this script must be run under root directory of the project.")
    current_path = os.getcwd()
    benchmark_dir = current_path + "/cm...
```

[↑ Back to docs](run_benchmark_py_docs.md)


## D

### `def`

```

def benchmark_test(benchmark_dir: str):
    print("benchmark path is {}".format(benchmark_dir))
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `directory`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    current_path = os.getcwd()
```

[↑ Back to docs](run_benchmark_py_docs.md)


## E

### `Exception`

```
        if process.returncode != 0:
            raise Exception(f"An error occurred: {process.stderr}")

```

[↑ Back to docs](run_benchmark_py_docs.md)

### `echo`

```
        [
            "echo",
            "'1 1 centroids'",
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `embedding`

```
            "|",
            f"{benchmark_dir}embedding/ann_ivfflat_benchmark",
        ],
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `end`

```
        sys.exit(-1)
    end = time.time()
    print("Test finished.")
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `env`

```
#! /usr/bin/env python3
import os
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `error`

```
        if process.returncode != 0:
            raise Exception(f"An error occurred: {process.stderr}")

```

[↑ Back to docs](run_benchmark_py_docs.md)

### `except`

```
        benchmark_test(benchmark_dir)
    except Exception as e:
        print(e)
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `exit`

```
        print(e)
        sys.exit(-1)
    end = time.time()
```

[↑ Back to docs](run_benchmark_py_docs.md)


## F

### `finished`

```

    print("benchmark test finished.")

```

[↑ Back to docs](run_benchmark_py_docs.md)

### `for`

```
def benchmark_test(benchmark_dir: str):
    print("benchmark path is {}".format(benchmark_dir))
    # run test
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `format`

```
def benchmark_test(benchmark_dir: str):
    print("benchmark path is {}".format(benchmark_dir))
    # run test
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `fulltext_benchmark`

```
        [f"{benchmark_dir}local_infinity/infinity_benchmark"],
        [f"{benchmark_dir}local_infinity/fulltext_benchmark"],
    ]
```

[↑ Back to docs](run_benchmark_py_docs.md)


## G

### `getcwd`

```
    print("Note: this script must be run under root directory of the project.")
    current_path = os.getcwd()
    benchmark_dir = current_path + "/cm...
```

[↑ Back to docs](run_benchmark_py_docs.md)


## H

### `hnsw_benchmark2`

```
        ],
        [f"{benchmark_dir}embedding/hnsw_benchmark2"],
        [f"{benchmark_dir}local_infinity/infinity_benchmark"],
```

[↑ Back to docs](run_benchmark_py_docs.md)


## I

### `import`

```
#! /usr/bin/env python3
import os
import subprocess
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `infinity_benchmark`

```
        [f"{benchmark_dir}embedding/hnsw_benchmark2"],
        [f"{benchmark_dir}local_infinity/infinity_benchmark"],
        [f"{benchmark_dir}local_...
```

[↑ Back to docs](run_benchmark_py_docs.md)


## L

### `len`

```

    for i in range(len(run_benchmark_cmds)):
        process = subprocess.Popen(
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `local_infinity`

```
        [f"{benchmark_dir}embedding/hnsw_benchmark2"],
        [f"{benchmark_dir}local_infinity/infinity_benchmark"],
        [f"{benchmark_dir}local_...
```

[↑ Back to docs](run_benchmark_py_docs.md)


## M

### `must`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    current_path = os.getcwd()
```

[↑ Back to docs](run_benchmark_py_docs.md)


## N

### `Note`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    current_path = os.getcwd()
```

[↑ Back to docs](run_benchmark_py_docs.md)


## O

### `occurred`

```
        if process.returncode != 0:
            raise Exception(f"An error occurred: {process.stderr}")

```

[↑ Back to docs](run_benchmark_py_docs.md)


## P

### `Popen`

```
    for i in range(len(run_benchmark_cmds)):
        process = subprocess.Popen(
            run_benchmark_cmds[i],
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `path`

```
def benchmark_test(benchmark_dir: str):
    print("benchmark path is {}".format(benchmark_dir))
    # run test
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `polling_scheduler`

```
        [f"{benchmark_dir}csv/csv_benchmark"],
        [f"{benchmark_dir}polling_scheduler/polling_scheduler_benchmark"],
        [
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `polling_scheduler_benchmark`

```
        [f"{benchmark_dir}csv/csv_benchmark"],
        [f"{benchmark_dir}polling_scheduler/polling_scheduler_benchmark"],
        [
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `print`

```
def benchmark_test(benchmark_dir: str):
    print("benchmark path is {}".format(benchmark_dir))
    # run test
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `process`

```
import os
import subprocess
import sys
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `project`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    current_path = os.getcwd()
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `python3`

```
#! /usr/bin/env python3
import os
```

[↑ Back to docs](run_benchmark_py_docs.md)


## R

### `raise`

```
        if process.returncode != 0:
            raise Exception(f"An error occurred: {process.stderr}")

```

[↑ Back to docs](run_benchmark_py_docs.md)

### `range`

```

    for i in range(len(run_benchmark_cmds)):
        process = subprocess.Popen(
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `release`

```
    current_path = os.getcwd()
    benchmark_dir = current_path + "/cmake-build-release/benchmark/"

```

[↑ Back to docs](run_benchmark_py_docs.md)

### `returncode`

```
        process.wait()
        if process.returncode != 0:
            raise Exception(f"An error occurred: {process.stderr}")
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `root`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    current_path = os.getcwd()
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `run`

```
    print("benchmark path is {}".format(benchmark_dir))
    # run test
    all_benchmark_cmds = [
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `run_benchmark_cmds`

```

    run_benchmark_cmds = [
        [f"{benchmark_dir}blocking_scheduler/blocking_scheduler_benchmark"],
```

[↑ Back to docs](run_benchmark_py_docs.md)


## S

### `Start`

```

    print("Start cpp benchmark...")
    start = time.time()
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `script`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    current_path = os.getcwd()
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `start`

```
    print("Start cpp benchmark...")
    start = time.time()
    try:
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `stderr`

```
            stdout=sys.stdout,
            stderr=sys.stderr,
            universal_newlines=True,
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `stdout`

```
            run_benchmark_cmds[i],
            stdout=sys.stdout,
            stderr=sys.stderr,
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `str`

```

def benchmark_test(benchmark_dir: str):
    print("benchmark path is {}".format(benchmark_dir))
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `subprocess`

```
import os
import subprocess
import sys
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `sys`

```
import subprocess
import sys
import time
```

[↑ Back to docs](run_benchmark_py_docs.md)


## T

### `Test`

```
    end = time.time()
    print("Test finished.")
    print("Time cost: {}s".format(end - start))
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `Time`

```
    print("Test finished.")
    print("Time cost: {}s".format(end - start))

```

[↑ Back to docs](run_benchmark_py_docs.md)

### `True`

```
            stderr=sys.stderr,
            universal_newlines=True,
        )
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `test`

```

def benchmark_test(benchmark_dir: str):
    print("benchmark path is {}".format(benchmark_dir))
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `the`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    current_path = os.getcwd()
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `this`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    current_path = os.getcwd()
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `time`

```
import sys
import time

```

[↑ Back to docs](run_benchmark_py_docs.md)

### `try`

```
    start = time.time()
    try:
        benchmark_test(benchmark_dir)
```

[↑ Back to docs](run_benchmark_py_docs.md)


## U

### `under`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")
    current_path = os.getcwd()
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `universal_newlines`

```
            stderr=sys.stderr,
            universal_newlines=True,
        )
```

[↑ Back to docs](run_benchmark_py_docs.md)

### `usr`

```
#! /usr/bin/env python3
import os
```

[↑ Back to docs](run_benchmark_py_docs.md)


## W

### `wait`

```
        )
        process.wait()
        if process.returncode != 0:
```

[↑ Back to docs](run_benchmark_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
