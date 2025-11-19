# Keywords Index: utils.py

**Source:** `python/benchmark/legacy_benchmark/utils.py`
**Total Keywords:** 41

---


## A

### `append`

```
        for _ in range(nrow + 1):
            indptr.append(struct.unpack("q", f.read(8))[0])
        indices = []
```

[↑ Back to docs](utils_py_docs.md)

### `at`

```
import struct
class SparseMatrix:
    nrow: int
```

[↑ Back to docs](utils_py_docs.md)


## C

### `class`

```
import struct
class SparseMatrix:
    nrow: int
```

[↑ Back to docs](utils_py_docs.md)

### `csr_read_all`

```

def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
```

[↑ Back to docs](utils_py_docs.md)


## D

### `data`

```
    indices: list[int]
    data: list[float]

```

[↑ Back to docs](utils_py_docs.md)

### `def`

```

    def __init__(self, nrow, ncol, nnz, indptr, indices, data):
        self.nrow = nrow
```

[↑ Back to docs](utils_py_docs.md)


## E

### `end`

```
    def at(self, i: int):
        start, end = self.indptr[i], self.indptr[i + 1]
        return self.indices[start:end], self.data[start:end]
```

[↑ Back to docs](utils_py_docs.md)

### `exists`

```
def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
        raise FileNotFoundError(f"{filename} not found")
```

[↑ Back to docs](utils_py_docs.md)


## F

### `FileNotFoundError`

```
    if not os.path.exists(filename):
        raise FileNotFoundError(f"{filename} not found")
    with open(filename, "rb") as f:
```

[↑ Back to docs](utils_py_docs.md)

### `filename`

```

def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
```

[↑ Back to docs](utils_py_docs.md)

### `float`

```
    indices: list[int]
    data: list[float]

```

[↑ Back to docs](utils_py_docs.md)

### `for`

```
        indptr = []
        for _ in range(nrow + 1):
            indptr.append(struct.unpack("q", f.read(8))[0])
```

[↑ Back to docs](utils_py_docs.md)

### `found`

```
    if not os.path.exists(filename):
        raise FileNotFoundError(f"{filename} not found")
    with open(filename, "rb") as f:
```

[↑ Back to docs](utils_py_docs.md)


## G

### `gt_read_all`

```

def gt_read_all(filename: str):
    if not os.path.exists(filename):
```

[↑ Back to docs](utils_py_docs.md)


## I

### `import`

```
import os
import struct
```

[↑ Back to docs](utils_py_docs.md)

### `indices`

```
    indptr: list[int]
    indices: list[int]
    data: list[float]
```

[↑ Back to docs](utils_py_docs.md)

### `indptr`

```
    nnz: int
    indptr: list[int]
    indices: list[int]
```

[↑ Back to docs](utils_py_docs.md)

### `int`

```
class SparseMatrix:
    nrow: int
    ncol: int
```

[↑ Back to docs](utils_py_docs.md)


## L

### `list`

```
    nnz: int
    indptr: list[int]
    indices: list[int]
```

[↑ Back to docs](utils_py_docs.md)


## N

### `ncol`

```
    nrow: int
    ncol: int
    nnz: int
```

[↑ Back to docs](utils_py_docs.md)

### `nnz`

```
    ncol: int
    nnz: int
    indptr: list[int]
```

[↑ Back to docs](utils_py_docs.md)

### `not`

```
def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
        raise FileNotFoundError(f"{filename} not found")
```

[↑ Back to docs](utils_py_docs.md)

### `nrow`

```
class SparseMatrix:
    nrow: int
    ncol: int
```

[↑ Back to docs](utils_py_docs.md)

### `num`

```
    with open(filename, "rb") as f:
        num = struct.unpack("i", f.read(4))[0]
        topk = struct.unpack("i", f.read(4))[0]
```

[↑ Back to docs](utils_py_docs.md)


## O

### `open`

```
        raise FileNotFoundError(f"{filename} not found")
    with open(filename, "rb") as f:
        nrow = struct.unpack("q", f.read(8))[0]
```

[↑ Back to docs](utils_py_docs.md)


## P

### `path`

```
def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
        raise FileNotFoundError(f"{filename} not found")
```

[↑ Back to docs](utils_py_docs.md)


## R

### `raise`

```
    if not os.path.exists(filename):
        raise FileNotFoundError(f"{filename} not found")
    with open(filename, "rb") as f:
```

[↑ Back to docs](utils_py_docs.md)

### `range`

```
        indptr = []
        for _ in range(nrow + 1):
            indptr.append(struct.unpack("q", f.read(8))[0])
```

[↑ Back to docs](utils_py_docs.md)

### `read`

```

def csr_read_all(filename: str) -> SparseMatrix:
    if not os.path.exists(filename):
```

[↑ Back to docs](utils_py_docs.md)

### `return`

```
        start, end = self.indptr[i], self.indptr[i + 1]
        return self.indices[start:end], self.data[start:end]

```

[↑ Back to docs](utils_py_docs.md)

### `row`

```
class SparseMatrix:
    nrow: int
    ncol: int
```

[↑ Back to docs](utils_py_docs.md)


## S

### `SparseMatrix`

```
import struct
class SparseMatrix:
    nrow: int
```

[↑ Back to docs](utils_py_docs.md)

### `score`

```
            gt.append(row)
        # score = []
        # for _ in range(num):
```

[↑ Back to docs](utils_py_docs.md)

### `self`

```

    def __init__(self, nrow, ncol, nnz, indptr, indices, data):
        self.nrow = nrow
```

[↑ Back to docs](utils_py_docs.md)

### `start`

```
    def at(self, i: int):
        start, end = self.indptr[i], self.indptr[i + 1]
        return self.indices[start:end], self.data[start:end]
```

[↑ Back to docs](utils_py_docs.md)

### `str`

```
import os
import struct
class SparseMatrix:
```

[↑ Back to docs](utils_py_docs.md)

### `struct`

```
import os
import struct
class SparseMatrix:
```

[↑ Back to docs](utils_py_docs.md)


## T

### `topk`

```
        num = struct.unpack("i", f.read(4))[0]
        topk = struct.unpack("i", f.read(4))[0]
        gt = []
```

[↑ Back to docs](utils_py_docs.md)


## U

### `unpack`

```
    with open(filename, "rb") as f:
        nrow = struct.unpack("q", f.read(8))[0]
        ncol = struct.unpack("q", f.read(8))[0]
```

[↑ Back to docs](utils_py_docs.md)


## W

### `with`

```
        raise FileNotFoundError(f"{filename} not found")
    with open(filename, "rb") as f:
        nrow = struct.unpack("q", f.read(8))[0]
```

[↑ Back to docs](utils_py_docs.md)


## _

### `__init__`

```

    def __init__(self, nrow, ncol, nnz, indptr, indices, data):
        self.nrow = nrow
```

[↑ Back to docs](utils_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
