# Keywords Index: check_multiple_benchmark_result.py

**Source:** `tools/ci_tools/check_multiple_benchmark_result.py`
**Total Keywords:** 73

---


## A

### `actions`

```
#!/usr/bin/env python3
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `argv`

```
def main():
    if len(sys.argv) != 3:
        print("Num of input para must equal 3")
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)


## B

### `benchmark`

```
#!/usr/bin/env python3
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `better`

```
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is better than the standard, return 0, else return 1

```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `bin`

```
#!/usr/bin/env python3
# script to check benchmark result in GitHub actions
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)


## C

### `check`

```
#!/usr/bin/env python3
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `content`

```
    with open(fname, 'r', encoding='utf-8') as file:
        content = file.read()

```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)


## D

### `def`

```

def get_results(fname):
    dic = {}
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `dic`

```
def get_results(fname):
    dic = {}

```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `diff`

```
            value_latest = latest_qps[key]
            diff = 100 * (value_latest - value) / value

```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `difference`

```

            print(f"{key}, golden qps: {value}, latest qps: {value_latest}, difference percentage: {diff:.2f}%")
            if diff < -7:
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)


## E

### `else`

```
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is better than the standard, return 0, else return 1

```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `encoding`

```

    with open(fname, 'r', encoding='utf-8') as file:
        content = file.read()
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `env`

```
#!/usr/bin/env python3
# script to check benchmark result in GitHub actions
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `equal`

```
    if len(sys.argv) != 3:
        print("Num of input para must equal 3")
        sys.exit(1)
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `exit`

```
        print("Num of input para must equal 3")
        sys.exit(1)
    golden_fname, latest_fname = sys.argv[1], sys.argv[2]
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)


## F

### `False`

```
            if diff < -7:
                ok = False
    
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `file`

```
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is bet...
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `findall`

```

    lines = re.findall(r'thread :.*\n', content)
    for line in lines:
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `fname`

```

def get_results(fname):
    dic = {}
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `for`

```
    lines = re.findall(r'thread :.*\n', content)
    for line in lines:
        k, v = re.search(r'(thread) : (\d+)', line).groups()
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)


## G

### `GitHub`

```
#!/usr/bin/env python3
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `get_results`

```

def get_results(fname):
    dic = {}
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `golden`

```
        sys.exit(1)
    golden_fname, latest_fname = sys.argv[1], sys.argv[2]
    golden_qps = get_results(golden_fname)
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `golden_fname`

```
        sys.exit(1)
    golden_fname, latest_fname = sys.argv[1], sys.argv[2]
    golden_qps = get_results(golden_fname)
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `golden_qps`

```
    golden_fname, latest_fname = sys.argv[1], sys.argv[2]
    golden_qps = get_results(golden_fname)
    latest_qps = get_results(latest_fname)
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `group`

```
    for line in lines:
        k, v = re.search(r'(thread) : (\d+)', line).groups()
        key = f'{k}_{v}'
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `groups`

```
    for line in lines:
        k, v = re.search(r'(thread) : (\d+)', line).groups()
        key = f'{k}_{v}'
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)


## I

### `import`

```

import sys
import re
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `input`

```
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is bet...
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `int`

```
        key = f'{k}_{v}'
        dic[key] = int(re.search(r'QPS : (\d+)', line).group(1))

```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `items`

```
    print(f"[{golden_fname}] to [{latest_fname}]")
    for key, value in golden_qps.items():
        if key in latest_qps:
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)


## K

### `key`

```
        k, v = re.search(r'(thread) : (\d+)', line).groups()
        key = f'{k}_{v}'
        dic[key] = int(re.search(r'QPS : (\d+)', line).group(1))
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)


## L

### `latest`

```
        sys.exit(1)
    golden_fname, latest_fname = sys.argv[1], sys.argv[2]
    golden_qps = get_results(golden_fname)
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `latest_fname`

```
        sys.exit(1)
    golden_fname, latest_fname = sys.argv[1], sys.argv[2]
    golden_qps = get_results(golden_fname)
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `latest_qps`

```
    golden_qps = get_results(golden_fname)
    latest_qps = get_results(latest_fname)

```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `len`

```
def main():
    if len(sys.argv) != 3:
        print("Num of input para must equal 3")
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `line`

```

    lines = re.findall(r'thread :.*\n', content)
    for line in lines:
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `lines`

```

    lines = re.findall(r'thread :.*\n', content)
    for line in lines:
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)


## M

### `main`

```

def main():
    if len(sys.argv) != 3:
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `must`

```
    if len(sys.argv) != 3:
        print("Num of input para must equal 3")
        sys.exit(1)
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)


## N

### `Num`

```
    if len(sys.argv) != 3:
        print("Num of input para must equal 3")
        sys.exit(1)
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `not`

```
    
    if not ok:
        print("Warning: benchmark result is unacceptable")
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)


## O

### `open`

```

    with open(fname, 'r', encoding='utf-8') as file:
        content = file.read()
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)


## P

### `para`

```
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is bet...
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `parameter`

```
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is bet...
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `path`

```
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is bet...
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `percentage`

```

            print(f"{key}, golden qps: {value}, latest qps: {value_latest}, difference percentage: {diff:.2f}%")
            if diff < -7:
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `print`

```
    if len(sys.argv) != 3:
        print("Num of input para must equal 3")
        sys.exit(1)
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `python3`

```
#!/usr/bin/env python3
# script to check benchmark result in GitHub actions
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)


## Q

### `QPS`

```
        key = f'{k}_{v}'
        dic[key] = int(re.search(r'QPS : (\d+)', line).group(1))

```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `qps`

```
    golden_fname, latest_fname = sys.argv[1], sys.argv[2]
    golden_qps = get_results(golden_fname)
    latest_qps = get_results(latest_fname)
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)


## R

### `read`

```
    with open(fname, 'r', encoding='utf-8') as file:
        content = file.read()

```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `result`

```
#!/usr/bin/env python3
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `return`

```
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is better than the standard, return 0, else return 1

```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)


## S

### `script`

```
#!/usr/bin/env python3
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `search`

```
    for line in lines:
        k, v = re.search(r'(thread) : (\d+)', line).groups()
        key = f'{k}_{v}'
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `set`

```
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is bet...
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `standard`

```
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is better than the standard, return 0, else return 1

```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `sys`

```

import sys
import re
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)


## T

### `True`

```

    ok = True
    print('=' * 32)
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `test`

```
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is bet...
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `than`

```
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is better than the standard, return 0, else return 1

```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `the`

```
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is better than the standard, return 0, else return 1

```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `thread`

```

    lines = re.findall(r'thread :.*\n', content)
    for line in lines:
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `type`

```
# script to check benchmark result in GitHub actions
# set input parameter 1 as test type, 2 as test result file path
# if the benchmark result is bet...
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)


## U

### `unacceptable`

```
    if not ok:
        print("Warning: benchmark result is unacceptable")
        sys.exit(1)
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `usr`

```
#!/usr/bin/env python3
# script to check benchmark result in GitHub actions
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `utf`

```

    with open(fname, 'r', encoding='utf-8') as file:
        content = file.read()
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)


## V

### `value`

```
    print(f"[{golden_fname}] to [{latest_fname}]")
    for key, value in golden_qps.items():
        if key in latest_qps:
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `value_latest`

```
        if key in latest_qps:
            value_latest = latest_qps[key]
            diff = 100 * (value_latest - value) / value
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)


## W

### `Warning`

```
    if not ok:
        print("Warning: benchmark result is unacceptable")
        sys.exit(1)
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)

### `with`

```

    with open(fname, 'r', encoding='utf-8') as file:
        content = file.read()
```

[↑ Back to docs](check_multiple_benchmark_result_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
