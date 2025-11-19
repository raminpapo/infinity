# Keywords Index: check_benchmark_result.py

**Source:** `tools/ci_tools/check_benchmark_result.py`
**Total Keywords:** 59

---


## A

### `acceptable`

```
    if difference_percentage < 7:
        print("benchmark result is acceptable")
        sys.exit(0)
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `actions`

```
#!/usr/bin/env python3
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `and`

```
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is better than the standard, return 0, else return 1

```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `argv`

```
def main():
    golden_fp, latest_fp = sys.argv[1], sys.argv[2]
    golden_avg = get_average_time(golden_fp)
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `average`

```

def get_average_time(file_path):
    tot_time = 0
```

[↑ Back to docs](check_benchmark_result_py_docs.md)


## B

### `benchmark`

```
#!/usr/bin/env python3
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `better`

```
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is better than the standard, return 0, else return 1

```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `bin`

```
#!/usr/bin/env python3
# script to check benchmark result in GitHub actions
```

[↑ Back to docs](check_benchmark_result_py_docs.md)


## C

### `check`

```
#!/usr/bin/env python3
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `cost`

```
                and x[0] == "Total"
                and x[1] == "cost"
                and x[2] == ":"
```

[↑ Back to docs](check_benchmark_result_py_docs.md)


## D

### `def`

```

def get_average_time(file_path):
    tot_time = 0
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `difference`

```
        sys.exit(1)
    difference_percentage = 100 * (latest_avg - golden_avg) / golden_avg
    print(
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `difference_percentage`

```
        sys.exit(1)
    difference_percentage = 100 * (latest_avg - golden_avg) / golden_avg
    print(
```

[↑ Back to docs](check_benchmark_result_py_docs.md)


## E

### `else`

```
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is better than the standard, return 0, else return 1

```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `env`

```
#!/usr/bin/env python3
# script to check benchmark result in GitHub actions
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `exit`

```
        print("Golden benchmark average time: INVALID")
        sys.exit(1)
    latest_avg = get_average_time(latest_fp)
```

[↑ Back to docs](check_benchmark_result_py_docs.md)


## F

### `file`

```
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is bet...
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `file_path`

```

def get_average_time(file_path):
    tot_time = 0
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `float`

```
            ):
                tot_time += float(x[3])
                tot_count += 1
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `for`

```
    with open(file_path, "r") as f:
        for line in f:
            x = line.split()
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `format`

```
    print(
        "golden_avg: {}s, latest_avg: {}s, difference percentage: {:.2f}%".format(
            golden_avg, latest_avg, difference_percentag...
```

[↑ Back to docs](check_benchmark_result_py_docs.md)


## G

### `GitHub`

```
#!/usr/bin/env python3
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `Golden`

```
    if golden_avg < 0:
        print("Golden benchmark average time: INVALID")
        sys.exit(1)
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `get_average_time`

```

def get_average_time(file_path):
    tot_time = 0
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `golden_avg`

```
    golden_fp, latest_fp = sys.argv[1], sys.argv[2]
    golden_avg = get_average_time(golden_fp)
    if golden_avg < 0:
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `golden_fp`

```
def main():
    golden_fp, latest_fp = sys.argv[1], sys.argv[2]
    golden_avg = get_average_time(golden_fp)
```

[↑ Back to docs](check_benchmark_result_py_docs.md)


## I

### `INVALID`

```
    if golden_avg < 0:
        print("Golden benchmark average time: INVALID")
        sys.exit(1)
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `import`

```

import sys

```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `input`

```
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is bet...
```

[↑ Back to docs](check_benchmark_result_py_docs.md)


## L

### `Latest`

```
    if latest_avg < 0:
        print("Latest benchmark average time: INVALID")
        sys.exit(1)
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `latest_avg`

```
        sys.exit(1)
    latest_avg = get_average_time(latest_fp)
    if latest_avg < 0:
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `latest_fp`

```
def main():
    golden_fp, latest_fp = sys.argv[1], sys.argv[2]
    golden_avg = get_average_time(golden_fp)
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `len`

```
            if (
                len(x) == 5
                and x[0] == "Total"
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `line`

```
    with open(file_path, "r") as f:
        for line in f:
            x = line.split()
```

[↑ Back to docs](check_benchmark_result_py_docs.md)


## M

### `main`

```

def main():
    golden_fp, latest_fp = sys.argv[1], sys.argv[2]
```

[↑ Back to docs](check_benchmark_result_py_docs.md)


## O

### `open`

```
    tot_count = 0
    with open(file_path, "r") as f:
        for line in f:
```

[↑ Back to docs](check_benchmark_result_py_docs.md)


## P

### `parameter`

```
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is bet...
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `path`

```
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is bet...
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `percentage`

```
        sys.exit(1)
    difference_percentage = 100 * (latest_avg - golden_avg) / golden_avg
    print(
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `print`

```
    if golden_avg < 0:
        print("Golden benchmark average time: INVALID")
        sys.exit(1)
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `python3`

```
#!/usr/bin/env python3
# script to check benchmark result in GitHub actions
```

[↑ Back to docs](check_benchmark_result_py_docs.md)


## R

### `result`

```
#!/usr/bin/env python3
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `return`

```
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is better than the standard, return 0, else return 1

```

[↑ Back to docs](check_benchmark_result_py_docs.md)


## S

### `script`

```
#!/usr/bin/env python3
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `set`

```
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is bet...
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `split`

```
        for line in f:
            x = line.split()
            if (
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `standard`

```
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is better than the standard, return 0, else return 1

```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `sys`

```

import sys

```

[↑ Back to docs](check_benchmark_result_py_docs.md)


## T

### `Total`

```
                len(x) == 5
                and x[0] == "Total"
                and x[1] == "cost"
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `test`

```
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is bet...
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `than`

```
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is better than the standard, return 0, else return 1

```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `the`

```
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is better than the standard, return 0, else return 1

```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `time`

```

def get_average_time(file_path):
    tot_time = 0
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `tot_count`

```
    tot_time = 0
    tot_count = 0
    with open(file_path, "r") as f:
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `tot_time`

```
def get_average_time(file_path):
    tot_time = 0
    tot_count = 0
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `type`

```
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is bet...
```

[↑ Back to docs](check_benchmark_result_py_docs.md)


## U

### `unacceptable`

```
    else:
        print("benchmark result is unacceptable")
        sys.exit(1)
```

[↑ Back to docs](check_benchmark_result_py_docs.md)

### `usr`

```
#!/usr/bin/env python3
# script to check benchmark result in GitHub actions
```

[↑ Back to docs](check_benchmark_result_py_docs.md)


## W

### `with`

```
    tot_count = 0
    with open(file_path, "r") as f:
        for line in f:
```

[↑ Back to docs](check_benchmark_result_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
