# Keywords Index: sparse_json_data_transform.py

**Source:** `python/benchmark/mldr_benchmark/sparse_json_data_transform.py`
**Total Keywords:** 51

---


## A

### `ArgumentParser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--sparse_json_file", type=str, required=False, default=None...
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `add_argument`

```
    parser = argparse.ArgumentParser()
    parser.add_argument("--sparse_json_file", type=str, required=False, default=None)
    parser.add_argument("...
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `append`

```
                    one_dict[str(p)] = v
                result.append(one_dict)
            json.dump(result, g)
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `argparse`

```
import struct
import argparse

```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `args`

```
    parser.add_argument("--sparse_data_file", type=str, required=False, default=None)
    args = parser.parse_args()
    if args.sparse_json_file is n...
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)


## B

### `base_name`

```
    dir_name = os.path.dirname(sparse_json_file)
    base_name = os.path.basename(sparse_json_file)
    base_suffix = base_name.split('.')[-1]
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `base_suffix`

```
    base_name = os.path.basename(sparse_json_file)
    base_suffix = base_name.split('.')[-1]
    without_suffix = base_name[:-(len(base_suffix) + 1)]
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `basename`

```
    dir_name = os.path.dirname(sparse_json_file)
    base_name = os.path.basename(sparse_json_file)
    base_suffix = base_name.split('.')[-1]
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)


## D

### `data`

```

def transform_sparse_json_to_data(sparse_json_file: str):
    dir_name = os.path.dirname(sparse_json_file)
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `def`

```

def transform_sparse_json_to_data(sparse_json_file: str):
    dir_name = os.path.dirname(sparse_json_file)
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `default`

```
    parser = argparse.ArgumentParser()
    parser.add_argument("--sparse_json_file", type=str, required=False, default=None)
    parser.add_argument("...
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `dir_name`

```
def transform_sparse_json_to_data(sparse_json_file: str):
    dir_name = os.path.dirname(sparse_json_file)
    base_name = os.path.basename(sparse_jso...
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `dirname`

```
def transform_sparse_json_to_data(sparse_json_file: str):
    dir_name = os.path.dirname(sparse_json_file)
    base_name = os.path.basename(sparse_jso...
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `dump`

```
                result.append(one_dict)
            json.dump(result, g)
    return
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)


## F

### `False`

```
    parser = argparse.ArgumentParser()
    parser.add_argument("--sparse_json_file", type=str, required=False, default=None)
    parser.add_argument("...
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `for`

```

def transform_sparse_json_to_data(sparse_json_file: str):
    dir_name = os.path.dirname(sparse_json_file)
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)


## I

### `import`

```
import os
import json
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `int`

```
                for p, v in one_dict.items():
                    intp = int(p)
                    g.write(struct.pack('<i', intp))
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `intp`

```
                for p, v in one_dict.items():
                    intp = int(p)
                    g.write(struct.pack('<i', intp))
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `items`

```
                g.write(struct.pack('<i', ll))
                for p, v in one_dict.items():
                    intp = int(p)
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)


## J

### `join`

```
    without_suffix = base_name[:-(len(base_suffix) + 1)]
    sparse_data_file = os.path.join(dir_name, f'{without_suffix}.data')
    with open(sparse_...
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `json`

```
import os
import json
import struct
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)


## L

### `len`

```
    base_suffix = base_name.split('.')[-1]
    without_suffix = base_name[:-(len(base_suffix) + 1)]
    sparse_data_file = os.path.join(dir_name, f'{w...
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `load`

```
        with open(sparse_data_file, 'wb') as g:
            sparse_json = json.load(f)
            total_num = len(sparse_json)
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)


## N

### `None`

```
    parser = argparse.ArgumentParser()
    parser.add_argument("--sparse_json_file", type=str, required=False, default=None)
    parser.add_argument("...
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `not`

```
    args = parser.parse_args()
    if args.sparse_json_file is not None:
        transform_sparse_json_to_data(args.sparse_json_file)
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)


## O

### `one_dict`

```
            g.write(struct.pack('<i', total_num))
            for one_dict in sparse_json:
                ll = len(one_dict)
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `open`

```
    sparse_data_file = os.path.join(dir_name, f'{without_suffix}.data')
    with open(sparse_json_file, 'r') as f:
        with open(sparse_data_file,...
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)


## P

### `pack`

```
            total_num = len(sparse_json)
            g.write(struct.pack('<i', total_num))
            for one_dict in sparse_json:
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `parse_args`

```
    parser.add_argument("--sparse_data_file", type=str, required=False, default=None)
    args = parser.parse_args()
    if args.sparse_json_file is n...
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--sparse_json_file", type=str, required=False, default=None...
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `path`

```
def transform_sparse_json_to_data(sparse_json_file: str):
    dir_name = os.path.dirname(sparse_json_file)
    base_name = os.path.basename(sparse_jso...
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)


## R

### `range`

```
            result = []
            for i in range(total_num):
                ll = struct.unpack('<i', f.read(4))[0]
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `read`

```
        with open(sparse_json_file, 'w') as g:
            total_num = struct.unpack('<i', f.read(4))[0]
            result = []
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `required`

```
    parser = argparse.ArgumentParser()
    parser.add_argument("--sparse_json_file", type=str, required=False, default=None)
    parser.add_argument("...
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `result`

```
            total_num = struct.unpack('<i', f.read(4))[0]
            result = []
            for i in range(total_num):
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `return`

```
                    g.write(struct.pack('<f', v))
    return

```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)


## S

### `sparse_data_file`

```
    without_suffix = base_name[:-(len(base_suffix) + 1)]
    sparse_data_file = os.path.join(dir_name, f'{without_suffix}.data')
    with open(sparse_...
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `sparse_json`

```

def transform_sparse_json_to_data(sparse_json_file: str):
    dir_name = os.path.dirname(sparse_json_file)
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `sparse_json_file`

```

def transform_sparse_json_to_data(sparse_json_file: str):
    dir_name = os.path.dirname(sparse_json_file)
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `split`

```
    base_name = os.path.basename(sparse_json_file)
    base_suffix = base_name.split('.')[-1]
    without_suffix = base_name[:-(len(base_suffix) + 1)]
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `str`

```
import json
import struct
import argparse
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `struct`

```
import json
import struct
import argparse
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)


## T

### `total_num`

```
            sparse_json = json.load(f)
            total_num = len(sparse_json)
            g.write(struct.pack('<i', total_num))
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `transform_data_to_sparse_json`

```

def transform_data_to_sparse_json(sparse_data_file: str):
    dir_name = os.path.dirname(sparse_data_file)
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `transform_sparse_json_to_data`

```

def transform_sparse_json_to_data(sparse_json_file: str):
    dir_name = os.path.dirname(sparse_json_file)
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `type`

```
    parser = argparse.ArgumentParser()
    parser.add_argument("--sparse_json_file", type=str, required=False, default=None)
    parser.add_argument("...
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)


## U

### `unpack`

```
        with open(sparse_json_file, 'w') as g:
            total_num = struct.unpack('<i', f.read(4))[0]
            result = []
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)


## W

### `with`

```
    base_suffix = base_name.split('.')[-1]
    without_suffix = base_name[:-(len(base_suffix) + 1)]
    sparse_data_file = os.path.join(dir_name, f'{w...
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `without_suffix`

```
    base_suffix = base_name.split('.')[-1]
    without_suffix = base_name[:-(len(base_suffix) + 1)]
    sparse_data_file = os.path.join(dir_name, f'{w...
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)

### `write`

```
            total_num = len(sparse_json)
            g.write(struct.pack('<i', total_num))
            for one_dict in sparse_json:
```

[↑ Back to docs](sparse_json_data_transform_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
