# Keywords Index: generate_sparse_data.py

**Source:** `tools/generate_util/generate_sparse_data.py`
**Total Keywords:** 48

---


## A

### `all`

```

        if all(indptr[i + 1] - indptr[i] <= max_col for i in range(row_n)):
            break
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `and`

```
import random
import numpy as np
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `append`

```
                ip += d * qdata[j]
        dist.append((row_id, ip))
    dist.sort(key=lambda x: x[1], reverse=True)
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `astype`

```
    nnz = int(row_n * max_dim * sparsity)
    indptr = np.zeros(row_n + 1).astype(np.int64)
    while True:
```

[↑ Back to docs](generate_sparse_data_py_docs.md)


## B

### `break`

```
        if all(indptr[i + 1] - indptr[i] <= max_col for i in range(row_n)):
            break

```

[↑ Back to docs](generate_sparse_data_py_docs.md)


## D

### `data`

```

def generate_sparse_data(row_n: int, max_dim: int, sparsity: float, max_col: int = 4096):
    nnz = int(row_n * max_dim * sparsity)
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `def`

```

def generate_sparse_data(row_n: int, max_dim: int, sparsity: float, max_col: int = 4096):
    nnz = int(row_n * max_dim * sparsity)
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `dist`

```
    row_n = len(indptr) - 1
    dist = []
    qnnz = len(qindices)
```

[↑ Back to docs](generate_sparse_data_py_docs.md)


## E

### `end`

```
    for row_id in range(row_n):
        start, end = indptr[row_id], indptr[row_id + 1]
        for i, r in zip(range(start, end), random.sample(range...
```

[↑ Back to docs](generate_sparse_data_py_docs.md)


## F

### `find_topk`

```

def find_topk(indptr: list[int], indices: list[int], data: list[float], topk: int, qindices: list[int], qdata: list[float]):
    row_n = len(indptr) ...
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `float`

```

def generate_sparse_data(row_n: int, max_dim: int, sparsity: float, max_col: int = 4096):
    nnz = int(row_n * max_dim * sparsity)
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `float32`

```
    indices = np.zeros(nnz).astype(np.int32)
    data = np.random.random(nnz).astype(np.float32)
    for row_id in range(row_n):
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `for`

```
        indptr[0] = 0
        for i, r in zip(range(1, row_n), random.sample(range(nnz - 1), row_n - 1)):
            indptr[i] = r + 1
```

[↑ Back to docs](generate_sparse_data_py_docs.md)


## G

### `generate_sparse_data`

```

def generate_sparse_data(row_n: int, max_dim: int, sparsity: float, max_col: int = 4096):
    nnz = int(row_n * max_dim * sparsity)
```

[↑ Back to docs](generate_sparse_data_py_docs.md)


## I

### `import`

```
import random
import numpy as np
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `indices`

```

    indices = np.zeros(nnz).astype(np.int32)
    data = np.random.random(nnz).astype(np.float32)
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `indptr`

```
    nnz = int(row_n * max_dim * sparsity)
    indptr = np.zeros(row_n + 1).astype(np.int64)
    while True:
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `int`

```

def generate_sparse_data(row_n: int, max_dim: int, sparsity: float, max_col: int = 4096):
    nnz = int(row_n * max_dim * sparsity)
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `int32`

```

    indices = np.zeros(nnz).astype(np.int32)
    data = np.random.random(nnz).astype(np.float32)
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `int64`

```
    nnz = int(row_n * max_dim * sparsity)
    indptr = np.zeros(row_n + 1).astype(np.int64)
    while True:
```

[↑ Back to docs](generate_sparse_data_py_docs.md)


## K

### `key`

```
        dist.append((row_id, ip))
    dist.sort(key=lambda x: x[1], reverse=True)
    return [i for i, _ in dist[:topk]]
```

[↑ Back to docs](generate_sparse_data_py_docs.md)


## L

### `lambda`

```
        dist.append((row_id, ip))
    dist.sort(key=lambda x: x[1], reverse=True)
    return [i for i, _ in dist[:topk]]
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `len`

```
def find_topk(indptr: list[int], indices: list[int], data: list[float], topk: int, qindices: list[int], qdata: list[float]):
    row_n = len(indptr) -...
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `list`

```

def find_topk(indptr: list[int], indices: list[int], data: list[float], topk: int, qindices: list[int], qdata: list[float]):
    row_n = len(indptr) ...
```

[↑ Back to docs](generate_sparse_data_py_docs.md)


## M

### `max_col`

```

def generate_sparse_data(row_n: int, max_dim: int, sparsity: float, max_col: int = 4096):
    nnz = int(row_n * max_dim * sparsity)
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `max_dim`

```

def generate_sparse_data(row_n: int, max_dim: int, sparsity: float, max_col: int = 4096):
    nnz = int(row_n * max_dim * sparsity)
```

[↑ Back to docs](generate_sparse_data_py_docs.md)


## N

### `nnz`

```
def generate_sparse_data(row_n: int, max_dim: int, sparsity: float, max_col: int = 4096):
    nnz = int(row_n * max_dim * sparsity)
    indptr = np.ze...
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `numpy`

```
import random
import numpy as np

```

[↑ Back to docs](generate_sparse_data_py_docs.md)


## Q

### `qdata`

```

def find_topk(indptr: list[int], indices: list[int], data: list[float], topk: int, qindices: list[int], qdata: list[float]):
    row_n = len(indptr) ...
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `qindices`

```

def find_topk(indptr: list[int], indices: list[int], data: list[float], topk: int, qindices: list[int], qdata: list[float]):
    row_n = len(indptr) ...
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `qnnz`

```
    dist = []
    qnnz = len(qindices)
    for row_id in range(row_n):
```

[↑ Back to docs](generate_sparse_data_py_docs.md)


## R

### `random`

```
import random
import numpy as np
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `range`

```
        indptr[0] = 0
        for i, r in zip(range(1, row_n), random.sample(range(nnz - 1), row_n - 1)):
            indptr[i] = r + 1
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `return`

```
        indices[start:end] = np.sort(indices[start:end])
    return indptr, indices, data

```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `reverse`

```
        dist.append((row_id, ip))
    dist.sort(key=lambda x: x[1], reverse=True)
    return [i for i, _ in dist[:topk]]
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `row_id`

```
    data = np.random.random(nnz).astype(np.float32)
    for row_id in range(row_n):
        start, end = indptr[row_id], indptr[row_id + 1]
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `row_n`

```

def generate_sparse_data(row_n: int, max_dim: int, sparsity: float, max_col: int = 4096):
    nnz = int(row_n * max_dim * sparsity)
```

[↑ Back to docs](generate_sparse_data_py_docs.md)


## S

### `sample`

```
        indptr[0] = 0
        for i, r in zip(range(1, row_n), random.sample(range(nnz - 1), row_n - 1)):
            indptr[i] = r + 1
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `sort`

```
        indptr[row_n] = nnz
        indptr.sort()

```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `sparsity`

```

def generate_sparse_data(row_n: int, max_dim: int, sparsity: float, max_col: int = 4096):
    nnz = int(row_n * max_dim * sparsity)
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `start`

```
    for row_id in range(row_n):
        start, end = indptr[row_id], indptr[row_id + 1]
        for i, r in zip(range(start, end), random.sample(range...
```

[↑ Back to docs](generate_sparse_data_py_docs.md)


## T

### `True`

```
    indptr = np.zeros(row_n + 1).astype(np.int64)
    while True:
        indptr[0] = 0
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `topk`

```

def find_topk(indptr: list[int], indices: list[int], data: list[float], topk: int, qindices: list[int], qdata: list[float]):
    row_n = len(indptr) ...
```

[↑ Back to docs](generate_sparse_data_py_docs.md)


## V

### `vdata`

```
        vindices = indices[start:end]
        vdata = data[start:end]

```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `vindices`

```
        start, end = indptr[row_id], indptr[row_id + 1]
        vindices = indices[start:end]
        vdata = data[start:end]
```

[↑ Back to docs](generate_sparse_data_py_docs.md)


## W

### `while`

```
    indptr = np.zeros(row_n + 1).astype(np.int64)
    while True:
        indptr[0] = 0
```

[↑ Back to docs](generate_sparse_data_py_docs.md)


## Z

### `zeros`

```
    nnz = int(row_n * max_dim * sparsity)
    indptr = np.zeros(row_n + 1).astype(np.int64)
    while True:
```

[↑ Back to docs](generate_sparse_data_py_docs.md)

### `zip`

```
        indptr[0] = 0
        for i, r in zip(range(1, row_n), random.sample(range(nnz - 1), row_n - 1)):
            indptr[i] = r + 1
```

[↑ Back to docs](generate_sparse_data_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
