# Keywords Index: collect_multiple_benchmark_result.py

**Source:** `tools/ci_tools/collect_multiple_benchmark_result.py`
**Total Keywords:** 53

---


## A

### `Average`

```
        value = {}
        k, v = re.search(r'(Average cost) : ([\d.]+) s', line).groups()
        value[k] = float(v)
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `append`

```
        if os.path.exists(fname):
            infos.append(get_result(fname))

```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `args`

```
def main():
    args = sys.argv[1:]

```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `argv`

```
def main():
    args = sys.argv[1:]

```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)


## B

### `Build`

```
        content = file.read()
    dic['Build time'] = float(re.search(r'Create Index cost: ([\d.]+)s', content).group(1))

```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `bin`

```
#!/usr/bin/env python3
import os
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)


## C

### `Create`

```
        content = file.read()
    dic['Build time'] = float(re.search(r'Create Index cost: ([\d.]+)s', content).group(1))

```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `content`

```
    with open(fname, 'r', encoding='utf-8') as file:
        content = file.read()
    dic['Build time'] = float(re.search(r'Create Index cost: ([\d.]...
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `cost`

```
        content = file.read()
    dic['Build time'] = float(re.search(r'Create Index cost: ([\d.]+)s', content).group(1))

```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)


## D

### `def`

```

def get_result(fname):
    dic = {}
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `dic`

```
def get_result(fname):
    dic = {}
    dic["file"] = fname
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)


## E

### `encoding`

```

    with open(fname, 'r', encoding='utf-8') as file:
        content = file.read()
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `env`

```
#!/usr/bin/env python3
import os
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `exists`

```
    for fname in args:
        if os.path.exists(fname):
            infos.append(get_result(fname))
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)


## F

### `file`

```
    dic = {}
    dic["file"] = fname

```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `findall`

```

    lines = re.findall(r'thread :.*\n', content)

```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `float`

```
        content = file.read()
    dic['Build time'] = float(re.search(r'Create Index cost: ([\d.]+)s', content).group(1))

```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `fname`

```

def get_result(fname):
    dic = {}
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `for`

```

    for line in lines:
        k, v = re.search(r'(thread) : (\d+)', line).groups()
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)


## G

### `get_result`

```

def get_result(fname):
    dic = {}
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `group`

```
        content = file.read()
    dic['Build time'] = float(re.search(r'Create Index cost: ([\d.]+)s', content).group(1))

```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `groups`

```
    for line in lines:
        k, v = re.search(r'(thread) : (\d+)', line).groups()
        key = f'{k}_{v}'
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)


## I

### `Index`

```
        content = file.read()
    dic['Build time'] = float(re.search(r'Create Index cost: ([\d.]+)s', content).group(1))

```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `import`

```
#!/usr/bin/env python3
import os
import re
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `info`

```

    infos = []
    for fname in args:
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `infos`

```

    infos = []
    for fname in args:
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `int`

```
        k, v = re.search(r'(QPS) : (\d+)', line).groups()
        value[k] = int(v)
        k, v = re.search(r'(Recall@10) : ([\d.]+)', line).groups()
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `items`

```
        print('=' * 32)
        for k, v in info.items():
            print(f'{k}: {v}')
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)


## K

### `key`

```
        k, v = re.search(r'(thread) : (\d+)', line).groups()
        key = f'{k}_{v}'
        value = {}
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)


## L

### `lambda`

```

    infos = sorted(infos, key=lambda x: x['thread_1']['QPS'], reverse=True)

```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `line`

```

    lines = re.findall(r'thread :.*\n', content)

```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `lines`

```

    lines = re.findall(r'thread :.*\n', content)

```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)


## M

### `main`

```

def main():
    args = sys.argv[1:]
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)


## O

### `open`

```

    with open(fname, 'r', encoding='utf-8') as file:
        content = file.read()
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)


## P

### `path`

```
    for fname in args:
        if os.path.exists(fname):
            infos.append(get_result(fname))
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `print`

```
    for info in infos:
        print('=' * 32)
        for k, v in info.items():
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `python3`

```
#!/usr/bin/env python3
import os
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)


## Q

### `QPS`

```
        value[k] = float(v)
        k, v = re.search(r'(QPS) : (\d+)', line).groups()
        value[k] = int(v)
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)


## R

### `Recall`

```
        value[k] = int(v)
        k, v = re.search(r'(Recall@10) : ([\d.]+)', line).groups()
        value[k] = float(v)
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `read`

```
    with open(fname, 'r', encoding='utf-8') as file:
        content = file.read()
    dic['Build time'] = float(re.search(r'Create Index cost: ([\d.]...
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `return`

```

    return dic

```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `reverse`

```

    infos = sorted(infos, key=lambda x: x['thread_1']['QPS'], reverse=True)

```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)


## S

### `search`

```
        content = file.read()
    dic['Build time'] = float(re.search(r'Create Index cost: ([\d.]+)s', content).group(1))

```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `sorted`

```

    infos = sorted(infos, key=lambda x: x['thread_1']['QPS'], reverse=True)

```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `sys`

```
import re
import sys

```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)


## T

### `True`

```

    infos = sorted(infos, key=lambda x: x['thread_1']['QPS'], reverse=True)

```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `thread`

```

    lines = re.findall(r'thread :.*\n', content)

```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `thread_1`

```

    infos = sorted(infos, key=lambda x: x['thread_1']['QPS'], reverse=True)

```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `time`

```
        content = file.read()
    dic['Build time'] = float(re.search(r'Create Index cost: ([\d.]+)s', content).group(1))

```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)


## U

### `usr`

```
#!/usr/bin/env python3
import os
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)

### `utf`

```

    with open(fname, 'r', encoding='utf-8') as file:
        content = file.read()
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)


## V

### `value`

```
        key = f'{k}_{v}'
        value = {}
        k, v = re.search(r'(Average cost) : ([\d.]+) s', line).groups()
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)


## W

### `with`

```

    with open(fname, 'r', encoding='utf-8') as file:
        content = file.read()
```

[↑ Back to docs](collect_multiple_benchmark_result_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
