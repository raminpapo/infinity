# Keywords Index: generate_rpc_code.py

**Source:** `tools/generate_rpc_code.py`
**Total Keywords:** 82

---


## A

### `actual`

```
    # to    from . import infinity_brpc_pb2 as infinity__brpc__pb2
    # replace with your actual file path
    # Read the file
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `alias`

```
        if len(words) == 4 and words[0] == "import":
            import_module, infinity_brpc_pb2, alias, infinity__brpc__pb2 = words
            # Co...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `and`

```
        words = line.split()
        if len(words) == 4 and words[0] == "import":
            import_module, infinity_brpc_pb2, alias, infinity__brpc_...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)


## B

### `back`

```

        # Write back to the file
    with open(filename, "w") as file:
```

[↑ Back to docs](generate_rpc_code_py_docs.md)


## C

### `CalledProcessError`

```
        return complete_path.decode("utf-8").strip()
    except subprocess.CalledProcessError:
        return None
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `Construct`

```
            import_module, infinity_brpc_pb2, alias, infinity__brpc__pb2 = words
            # Construct the new import line.
            new_line = f...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `check_output`

```
    try:
        complete_path = subprocess.check_output(["which", executable])
        return complete_path.decode("utf-8").strip()
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `cmd`

```
    peer_server_file = infinity_proj_dir + "/thrift/peer_server.thrift"
    cmds = [
        "thrift --version",
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `cmds`

```
    peer_server_file = infinity_proj_dir + "/thrift/peer_server.thrift"
    cmds = [
        "thrift --version",
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `complete_path`

```
    try:
        complete_path = subprocess.check_output(["which", executable])
        return complete_path.decode("utf-8").strip()
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `cpp`

```
    python_dir = infinity_proj_dir + "/python/infinity_sdk/infinity/remote_thrift"
    cpp_dir = infinity_proj_dir + "/src/network/infinity_thrift"
  ...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `cpp_dir`

```
    python_dir = infinity_proj_dir + "/python/infinity_sdk/infinity/remote_thrift"
    cpp_dir = infinity_proj_dir + "/src/network/infinity_thrift"
  ...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `create_dir`

```

def create_dir(paths: list):
    for path in paths:
```

[↑ Back to docs](generate_rpc_code_py_docs.md)


## D

### `decode`

```
        complete_path = subprocess.check_output(["which", executable])
        return complete_path.decode("utf-8").strip()
    except subprocess.Call...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `def`

```

def get_path(executable):
    try:
```

[↑ Back to docs](generate_rpc_code_py_docs.md)


## E

### `else`

```

    for i in range(7 if len(lines) >= 7 else len(lines)):
        line = lines[i]
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `except`

```
        return complete_path.decode("utf-8").strip()
    except subprocess.CalledProcessError:
        return None
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `executable`

```

def get_path(executable):
    try:
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `exists`

```
    for path in paths:
        if not os.path.exists(path):
            os.makedirs(path)
```

[↑ Back to docs](generate_rpc_code_py_docs.md)


## F

### `file`

```

def fix_python_import_path(filename: str):
    # from  import infinity_brpc_pb2 as infinity__brpc__pb2
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `filename`

```

def fix_python_import_path(filename: str):
    # from  import infinity_brpc_pb2 as infinity__brpc__pb2
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `fix_python_import_path`

```

def fix_python_import_path(filename: str):
    # from  import infinity_brpc_pb2 as infinity__brpc__pb2
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `for`

```
def create_dir(paths: list):
    for path in paths:
        if not os.path.exists(path):
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `from`

```
def fix_python_import_path(filename: str):
    # from  import infinity_brpc_pb2 as infinity__brpc__pb2
    # to    from . import infinity_brpc_pb2 as ...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)


## G

### `gen`

```

def generate_thrift():
    infinity_proj_dir = os.getcwd()
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `generate_thrift`

```

def generate_thrift():
    infinity_proj_dir = os.getcwd()
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `get_path`

```

def get_path(executable):
    try:
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `getcwd`

```
def generate_thrift():
    infinity_proj_dir = os.getcwd()
    python_dir = infinity_proj_dir + "/python/infinity_sdk/infinity/remote_thrift"
```

[↑ Back to docs](generate_rpc_code_py_docs.md)


## I

### `import`

```
import os
import subprocess
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `import_module`

```
        if len(words) == 4 and words[0] == "import":
            import_module, infinity_brpc_pb2, alias, infinity__brpc__pb2 = words
            # Co...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `infinity`

```
def fix_python_import_path(filename: str):
    # from  import infinity_brpc_pb2 as infinity__brpc__pb2
    # to    from . import infinity_brpc_pb2 as ...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `infinity__brpc__pb2`

```
def fix_python_import_path(filename: str):
    # from  import infinity_brpc_pb2 as infinity__brpc__pb2
    # to    from . import infinity_brpc_pb2 as ...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `infinity_brpc_pb2`

```
def fix_python_import_path(filename: str):
    # from  import infinity_brpc_pb2 as infinity__brpc__pb2
    # to    from . import infinity_brpc_pb2 as ...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `infinity_proj_dir`

```
def generate_thrift():
    infinity_proj_dir = os.getcwd()
    python_dir = infinity_proj_dir + "/python/infinity_sdk/infinity/remote_thrift"
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `infinity_sdk`

```
    infinity_proj_dir = os.getcwd()
    python_dir = infinity_proj_dir + "/python/infinity_sdk/infinity/remote_thrift"
    cpp_dir = infinity_proj_dir...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `infinity_thrift`

```
    python_dir = infinity_proj_dir + "/python/infinity_sdk/infinity/remote_thrift"
    cpp_dir = infinity_proj_dir + "/src/network/infinity_thrift"
  ...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `infinity_thrift_file`

```
    create_dir([python_dir, cpp_dir, peer_server_cpp_dir])
    infinity_thrift_file = infinity_proj_dir + "/thrift/infinity.thrift"
    peer_server_fi...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)


## L

### `len`

```

def fix_python_import_path(filename: str):
    # from  import infinity_brpc_pb2 as infinity__brpc__pb2
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `line`

```
    with open(filename, "r") as file:
        lines = file.readlines()

```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `lines`

```
    with open(filename, "r") as file:
        lines = file.readlines()

```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `list`

```

def create_dir(paths: list):
    for path in paths:
```

[↑ Back to docs](generate_rpc_code_py_docs.md)


## M

### `makedirs`

```
        if not os.path.exists(path):
            os.makedirs(path)

```

[↑ Back to docs](generate_rpc_code_py_docs.md)


## N

### `None`

```
    except subprocess.CalledProcessError:
        return None

```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `network`

```
    python_dir = infinity_proj_dir + "/python/infinity_sdk/infinity/remote_thrift"
    cpp_dir = infinity_proj_dir + "/src/network/infinity_thrift"
  ...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `new`

```
            import_module, infinity_brpc_pb2, alias, infinity__brpc__pb2 = words
            # Construct the new import line.
            new_line = f...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `new_line`

```
            # Construct the new import line.
            new_line = f"from . {import_module} {infinity_brpc_pb2} {alias} {infinity__brpc__pb2}\n"
    ...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `no_skeleton`

```
        f"thrift --out {python_dir} --gen py {infinity_thrift_file}",
        f"thrift -r --out {cpp_dir} --gen cpp:no_skeleton {infinity_thrift_file}...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `not`

```
    for path in paths:
        if not os.path.exists(path):
            os.makedirs(path)
```

[↑ Back to docs](generate_rpc_code_py_docs.md)


## O

### `open`

```
    # Read the file
    with open(filename, "r") as file:
        lines = file.readlines()
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `out`

```
    try:
        complete_path = subprocess.check_output(["which", executable])
        return complete_path.decode("utf-8").strip()
```

[↑ Back to docs](generate_rpc_code_py_docs.md)


## P

### `path`

```

def get_path(executable):
    try:
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `paths`

```

def create_dir(paths: list):
    for path in paths:
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `peer_server`

```
    cpp_dir = infinity_proj_dir + "/src/network/infinity_thrift"
    peer_server_cpp_dir = infinity_proj_dir + "/src/network/peer_server_thrift"
    c...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `peer_server_cpp_dir`

```
    cpp_dir = infinity_proj_dir + "/src/network/infinity_thrift"
    peer_server_cpp_dir = infinity_proj_dir + "/src/network/peer_server_thrift"
    c...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `peer_server_file`

```
    infinity_thrift_file = infinity_proj_dir + "/thrift/infinity.thrift"
    peer_server_file = infinity_proj_dir + "/thrift/peer_server.thrift"
    c...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `peer_server_thrift`

```
    cpp_dir = infinity_proj_dir + "/src/network/infinity_thrift"
    peer_server_cpp_dir = infinity_proj_dir + "/src/network/peer_server_thrift"
    c...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `print`

```
    for cmd in cmds:
        print(cmd)
        os.system(cmd)
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `python`

```

def fix_python_import_path(filename: str):
    # from  import infinity_brpc_pb2 as infinity__brpc__pb2
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `python_dir`

```
    infinity_proj_dir = os.getcwd()
    python_dir = infinity_proj_dir + "/python/infinity_sdk/infinity/remote_thrift"
    cpp_dir = infinity_proj_dir...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)


## R

### `Read`

```
    # replace with your actual file path
    # Read the file
    with open(filename, "r") as file:
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `range`

```

    for i in range(7 if len(lines) >= 7 else len(lines)):
        line = lines[i]
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `readlines`

```
    with open(filename, "r") as file:
        lines = file.readlines()

```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `remote_thrift`

```
    infinity_proj_dir = os.getcwd()
    python_dir = infinity_proj_dir + "/python/infinity_sdk/infinity/remote_thrift"
    cpp_dir = infinity_proj_dir...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `replace`

```
    # to    from . import infinity_brpc_pb2 as infinity__brpc__pb2
    # replace with your actual file path
    # Read the file
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `return`

```
        complete_path = subprocess.check_output(["which", executable])
        return complete_path.decode("utf-8").strip()
    except subprocess.Call...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)


## S

### `split`

```
        line = lines[i]
        words = line.split()
        if len(words) == 4 and words[0] == "import":
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `src`

```
    python_dir = infinity_proj_dir + "/python/infinity_sdk/infinity/remote_thrift"
    cpp_dir = infinity_proj_dir + "/src/network/infinity_thrift"
  ...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `str`

```
        complete_path = subprocess.check_output(["which", executable])
        return complete_path.decode("utf-8").strip()
    except subprocess.Call...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `strip`

```
        complete_path = subprocess.check_output(["which", executable])
        return complete_path.decode("utf-8").strip()
    except subprocess.Call...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `subprocess`

```
import os
import subprocess

```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `system`

```
        print(cmd)
        os.system(cmd)

```

[↑ Back to docs](generate_rpc_code_py_docs.md)


## T

### `the`

```
    # replace with your actual file path
    # Read the file
    with open(filename, "r") as file:
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `thrift`

```

def generate_thrift():
    infinity_proj_dir = os.getcwd()
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `try`

```
def get_path(executable):
    try:
        complete_path = subprocess.check_output(["which", executable])
```

[↑ Back to docs](generate_rpc_code_py_docs.md)


## U

### `utf`

```
        complete_path = subprocess.check_output(["which", executable])
        return complete_path.decode("utf-8").strip()
    except subprocess.Call...
```

[↑ Back to docs](generate_rpc_code_py_docs.md)


## V

### `version`

```
    cmds = [
        "thrift --version",
        f"thrift --out {python_dir} --gen py {infinity_thrift_file}",
```

[↑ Back to docs](generate_rpc_code_py_docs.md)


## W

### `Write`

```

        # Write back to the file
    with open(filename, "w") as file:
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `which`

```
    try:
        complete_path = subprocess.check_output(["which", executable])
        return complete_path.decode("utf-8").strip()
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `with`

```
    # to    from . import infinity_brpc_pb2 as infinity__brpc__pb2
    # replace with your actual file path
    # Read the file
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `words`

```
        line = lines[i]
        words = line.split()
        if len(words) == 4 and words[0] == "import":
```

[↑ Back to docs](generate_rpc_code_py_docs.md)

### `writelines`

```
    with open(filename, "w") as file:
        file.writelines(lines)

```

[↑ Back to docs](generate_rpc_code_py_docs.md)


## Y

### `your`

```
    # to    from . import infinity_brpc_pb2 as infinity__brpc__pb2
    # replace with your actual file path
    # Read the file
```

[↑ Back to docs](generate_rpc_code_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
