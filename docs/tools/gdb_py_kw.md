# Keywords Index: gdb.py

**Source:** `tools/gdb.py`
**Total Keywords:** 59

---


## A

### `about`

```
        try:
            # Use gdb to get information about the address
            result = gdb.execute(f"info line *{addr}", to_string=True)
```

[↑ Back to docs](gdb_py_docs.md)

### `addr`

```

addr_list = []

```

[↑ Back to docs](gdb_py_docs.md)

### `addr_list`

```

addr_list = []

```

[↑ Back to docs](gdb_py_docs.md)

### `address`

```
        try:
            # Use gdb to get information about the address
            result = gdb.execute(f"info line *{addr}", to_string=True)
```

[↑ Back to docs](gdb_py_docs.md)

### `and`

```
    for line in lines:
        # use regex to find such format [critical] number, path(addr), extract number, path and addr

```

[↑ Back to docs](gdb_py_docs.md)

### `append`

```

            addr_list.append(addr)

```

[↑ Back to docs](gdb_py_docs.md)


## B

### `build`

```

# executable_path = "build/Debug/infinity"
executable_path = "/home/huikong/Code/work/infinity2/build/Debug/src/infinity"
```

[↑ Back to docs](gdb_py_docs.md)


## C

### `Code`

```
# gdb -ex "source /home/huikong/Code/work/infinity2/tmp/gdb.py"

```

[↑ Back to docs](gdb_py_docs.md)

### `critical`

```
    for line in lines:
        # use regex to find such format [critical] number, path(addr), extract number, path and addr

```

[↑ Back to docs](gdb_py_docs.md)


## D

### `Debug`

```

# executable_path = "build/Debug/infinity"
executable_path = "/home/huikong/Code/work/infinity2/build/Debug/src/infinity"
```

[↑ Back to docs](gdb_py_docs.md)


## E

### `Error`

```
        except gdb.error as e:
            print(f"Error processing address {addr}: {e}")

```

[↑ Back to docs](gdb_py_docs.md)

### `error`

```
            print(result)
        except gdb.error as e:
            print(f"Error processing address {addr}: {e}")
```

[↑ Back to docs](gdb_py_docs.md)

### `except`

```
            print(result)
        except gdb.error as e:
            print(f"Error processing address {addr}: {e}")
```

[↑ Back to docs](gdb_py_docs.md)

### `executable_path`

```

# executable_path = "build/Debug/infinity"
executable_path = "/home/huikong/Code/work/infinity2/build/Debug/src/infinity"
```

[↑ Back to docs](gdb_py_docs.md)

### `execute`

```
    # use gdb info line
    gdb.execute(f"file {executable_path}")

```

[↑ Back to docs](gdb_py_docs.md)

### `extract`

```
    for line in lines:
        # use regex to find such format [critical] number, path(addr), extract number, path and addr

```

[↑ Back to docs](gdb_py_docs.md)


## F

### `file`

```
    # use gdb info line
    gdb.execute(f"file {executable_path}")

```

[↑ Back to docs](gdb_py_docs.md)

### `find`

```
    for line in lines:
        # use regex to find such format [critical] number, path(addr), extract number, path and addr

```

[↑ Back to docs](gdb_py_docs.md)

### `for`

```
    lines = f.readlines()
    for line in lines:
        # use regex to find such format [critical] number, path(addr), extract number, path and addr
```

[↑ Back to docs](gdb_py_docs.md)

### `format`

```
    for line in lines:
        # use regex to find such format [critical] number, path(addr), extract number, path and addr

```

[↑ Back to docs](gdb_py_docs.md)


## G

### `gdb`

```
# gdb -ex "source /home/huikong/Code/work/infinity2/tmp/gdb.py"

```

[↑ Back to docs](gdb_py_docs.md)

### `get`

```
        try:
            # Use gdb to get information about the address
            result = gdb.execute(f"info line *{addr}", to_string=True)
```

[↑ Back to docs](gdb_py_docs.md)

### `group`

```
        if match:
            number = match.group(1)
            path = match.group(2)
```

[↑ Back to docs](gdb_py_docs.md)


## H

### `home`

```
# gdb -ex "source /home/huikong/Code/work/infinity2/tmp/gdb.py"

```

[↑ Back to docs](gdb_py_docs.md)

### `huikong`

```
# gdb -ex "source /home/huikong/Code/work/infinity2/tmp/gdb.py"

```

[↑ Back to docs](gdb_py_docs.md)


## I

### `ignore`

```
import re
import gdb # type: ignore

```

[↑ Back to docs](gdb_py_docs.md)

### `import`

```

import re
import gdb # type: ignore
```

[↑ Back to docs](gdb_py_docs.md)

### `infinity`

```
# gdb -ex "source /home/huikong/Code/work/infinity2/tmp/gdb.py"

```

[↑ Back to docs](gdb_py_docs.md)

### `infinity2`

```
# gdb -ex "source /home/huikong/Code/work/infinity2/tmp/gdb.py"

```

[↑ Back to docs](gdb_py_docs.md)

### `info`

```

    # use gdb info line
    gdb.execute(f"file {executable_path}")
```

[↑ Back to docs](gdb_py_docs.md)

### `information`

```
        try:
            # Use gdb to get information about the address
            result = gdb.execute(f"info line *{addr}", to_string=True)
```

[↑ Back to docs](gdb_py_docs.md)


## L

### `line`

```
with open(log_path, "r") as f:
    lines = f.readlines()
    for line in lines:
```

[↑ Back to docs](gdb_py_docs.md)

### `lines`

```
with open(log_path, "r") as f:
    lines = f.readlines()
    for line in lines:
```

[↑ Back to docs](gdb_py_docs.md)

### `log`

```

log_path = "restart_test.log.1"

```

[↑ Back to docs](gdb_py_docs.md)

### `log_path`

```

log_path = "restart_test.log.1"

```

[↑ Back to docs](gdb_py_docs.md)


## M

### `match`

```

        match = re.search(r"\[critical\] (\d+), (.+)\(\+(0x[0-9a-fA-F]+)\)", line)
        if match:
```

[↑ Back to docs](gdb_py_docs.md)


## N

### `number`

```
    for line in lines:
        # use regex to find such format [critical] number, path(addr), extract number, path and addr

```

[↑ Back to docs](gdb_py_docs.md)


## O

### `open`

```

with open(log_path, "r") as f:
    lines = f.readlines()
```

[↑ Back to docs](gdb_py_docs.md)


## P

### `path`

```

# executable_path = "build/Debug/infinity"
executable_path = "/home/huikong/Code/work/infinity2/build/Debug/src/infinity"
```

[↑ Back to docs](gdb_py_docs.md)

### `print`

```
            addr = match.group(3)
            print(f"number: {number}, path: {path}, addr: {addr}")

```

[↑ Back to docs](gdb_py_docs.md)

### `processing`

```
        except gdb.error as e:
            print(f"Error processing address {addr}: {e}")

```

[↑ Back to docs](gdb_py_docs.md)


## R

### `readlines`

```
with open(log_path, "r") as f:
    lines = f.readlines()
    for line in lines:
```

[↑ Back to docs](gdb_py_docs.md)

### `regex`

```
    for line in lines:
        # use regex to find such format [critical] number, path(addr), extract number, path and addr

```

[↑ Back to docs](gdb_py_docs.md)

### `restart_test`

```

log_path = "restart_test.log.1"

```

[↑ Back to docs](gdb_py_docs.md)

### `result`

```
            # Use gdb to get information about the address
            result = gdb.execute(f"info line *{addr}", to_string=True)
            print(re...
```

[↑ Back to docs](gdb_py_docs.md)


## S

### `search`

```

        match = re.search(r"\[critical\] (\d+), (.+)\(\+(0x[0-9a-fA-F]+)\)", line)
        if match:
```

[↑ Back to docs](gdb_py_docs.md)

### `source`

```
# gdb -ex "source /home/huikong/Code/work/infinity2/tmp/gdb.py"

```

[↑ Back to docs](gdb_py_docs.md)

### `src`

```
# executable_path = "build/Debug/infinity"
executable_path = "/home/huikong/Code/work/infinity2/build/Debug/src/infinity"

```

[↑ Back to docs](gdb_py_docs.md)

### `such`

```
    for line in lines:
        # use regex to find such format [critical] number, path(addr), extract number, path and addr

```

[↑ Back to docs](gdb_py_docs.md)


## T

### `True`

```
            # Use gdb to get information about the address
            result = gdb.execute(f"info line *{addr}", to_string=True)
            print(re...
```

[↑ Back to docs](gdb_py_docs.md)

### `the`

```
        try:
            # Use gdb to get information about the address
            result = gdb.execute(f"info line *{addr}", to_string=True)
```

[↑ Back to docs](gdb_py_docs.md)

### `tmp`

```
# gdb -ex "source /home/huikong/Code/work/infinity2/tmp/gdb.py"

```

[↑ Back to docs](gdb_py_docs.md)

### `to_string`

```
            # Use gdb to get information about the address
            result = gdb.execute(f"info line *{addr}", to_string=True)
            print(re...
```

[↑ Back to docs](gdb_py_docs.md)

### `try`

```
    for addr in addr_list:
        try:
            # Use gdb to get information about the address
```

[↑ Back to docs](gdb_py_docs.md)

### `type`

```
import re
import gdb # type: ignore

```

[↑ Back to docs](gdb_py_docs.md)


## U

### `Use`

```
        try:
            # Use gdb to get information about the address
            result = gdb.execute(f"info line *{addr}", to_string=True)
```

[↑ Back to docs](gdb_py_docs.md)

### `use`

```
    for line in lines:
        # use regex to find such format [critical] number, path(addr), extract number, path and addr

```

[↑ Back to docs](gdb_py_docs.md)


## W

### `with`

```

with open(log_path, "r") as f:
    lines = f.readlines()
```

[↑ Back to docs](gdb_py_docs.md)

### `work`

```
# gdb -ex "source /home/huikong/Code/work/infinity2/tmp/gdb.py"

```

[↑ Back to docs](gdb_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
