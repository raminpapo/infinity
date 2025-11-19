# Keywords Index: utils.py

**Source:** `python/test_pysdk/common/utils.py`
**Total Keywords:** 110

---


## A

### `args`

```
    @functools.wraps(func)
    def wrapped_func(*args, **kwargs):
        try:
```

[↑ Back to docs](utils_py_docs.md)

### `asd`

```
        for i in range(num):
            f.write(str(i) + ",asdasdlk中fjio@!#!@asd #$%$23\n")
    f.close()
```

[↑ Back to docs](utils_py_docs.md)

### `astype`

```
            fvecs_file.write((dim).to_bytes(4, byteorder="little"))
            fvec = np.random.random(dim).astype(np.float32)
            fvec.tofil...
```

[↑ Back to docs](utils_py_docs.md)


## B

### `bin`

```
#! /usr/bin/env python3
import csv
```

[↑ Back to docs](utils_py_docs.md)

### `build`

```
def start_infinity_service_in_subporcess():
    shell = os.getcwd() + "/build/src/infinity"
    with open("./tmp.txt", "w") as f:
```

[↑ Back to docs](utils_py_docs.md)

### `byteorder`

```
        for _ in range(num):
            fvecs_file.write((dim).to_bytes(4, byteorder="little"))
            fvec = np.random.random(dim).astype(np.fl...
```

[↑ Back to docs](utils_py_docs.md)


## C

### `catch`

```

# catch the expected exception
def trace_expected_exceptions(func):
```

[↑ Back to docs](utils_py_docs.md)

### `close`

```
            f.write(str(i) + "," + str(i) + "\n")
    f.close()

```

[↑ Back to docs](utils_py_docs.md)

### `common`

```

from common import common_values

```

[↑ Back to docs](utils_py_docs.md)

### `common_values`

```

from common import common_values

```

[↑ Back to docs](utils_py_docs.md)

### `copy`

```
import traceback
from shutil import copyfile
import numpy as np
```

[↑ Back to docs](utils_py_docs.md)

### `copy_data`

```

def copy_data(file_name):
    data_dir = os.getcwd() + common_values.TEST_DATA_DIR
```

[↑ Back to docs](utils_py_docs.md)

### `copy_dir`

```
data_dir = current_path + common_values.TEST_DATA_DIR
copy_dir = common_values.TEST_TMP_DIR

```

[↑ Back to docs](utils_py_docs.md)

### `copyfile`

```
import traceback
from shutil import copyfile
import numpy as np
```

[↑ Back to docs](utils_py_docs.md)

### `csv`

```
#! /usr/bin/env python3
import csv
import functools
```

[↑ Back to docs](utils_py_docs.md)

### `current_path`

```

current_path = os.getcwd()
data_dir = current_path + common_values.TEST_DATA_DIR
```

[↑ Back to docs](utils_py_docs.md)


## D

### `data`

```
current_path = os.getcwd()
data_dir = current_path + common_values.TEST_DATA_DIR
copy_dir = common_values.TEST_TMP_DIR
```

[↑ Back to docs](utils_py_docs.md)

### `data_dir`

```
current_path = os.getcwd()
data_dir = current_path + common_values.TEST_DATA_DIR
copy_dir = common_values.TEST_TMP_DIR
```

[↑ Back to docs](utils_py_docs.md)

### `def`

```
# catch the expected exception
def trace_expected_exceptions(func):
    @functools.wraps(func)
```

[↑ Back to docs](utils_py_docs.md)

### `delimiter`

```
    ) as outfile:
        reader = csv.reader(infile, delimiter="\t")
        writer = csv.writer(outfile, delimiter=",")
```

[↑ Back to docs](utils_py_docs.md)

### `dest_path`

```
                src_path = os.path.join(dirpath, filename)
                dest_path = os.path.join(common_values.TEST_TMP_DIR, filename)
            ...
```

[↑ Back to docs](utils_py_docs.md)

### `dim`

```

def generate_fvecs(num, dim, filename):
    with open(
```

[↑ Back to docs](utils_py_docs.md)

### `dirnames`

```
    data_dir = os.getcwd() + common_values.TEST_DATA_DIR
    for dirpath, dirnames, filenames in os.walk(data_dir):
        for filename in filenames:
```

[↑ Back to docs](utils_py_docs.md)

### `dirpath`

```
    data_dir = os.getcwd() + common_values.TEST_DATA_DIR
    for dirpath, dirnames, filenames in os.walk(data_dir):
        for filename in filenames:
```

[↑ Back to docs](utils_py_docs.md)

### `dtype`

```
def read_fvecs_file(filename):
    file_int32 = np.fromfile(filename, dtype="int32")
    d = file_int32[0]
```

[↑ Back to docs](utils_py_docs.md)


## E

### `Expected`

```
        except:
            print("Expected exception in " + func.__name__)
            traceback.print_exc()
```

[↑ Back to docs](utils_py_docs.md)

### `else`

```
                i += 1
        else:
            for row in reader:
```

[↑ Back to docs](utils_py_docs.md)

### `env`

```
#! /usr/bin/env python3
import csv
```

[↑ Back to docs](utils_py_docs.md)

### `except`

```

# catch the expected exception
def trace_expected_exceptions(func):
```

[↑ Back to docs](utils_py_docs.md)

### `exception`

```

# catch the expected exception
def trace_expected_exceptions(func):
```

[↑ Back to docs](utils_py_docs.md)

### `expected`

```

# catch the expected exception
def trace_expected_exceptions(func):
```

[↑ Back to docs](utils_py_docs.md)


## F

### `file`

```
import traceback
from shutil import copyfile
import numpy as np
```

[↑ Back to docs](utils_py_docs.md)

### `file_int32`

```
def read_fvecs_file(filename):
    file_int32 = np.fromfile(filename, dtype="int32")
    d = file_int32[0]
```

[↑ Back to docs](utils_py_docs.md)

### `file_name`

```

def copy_data(file_name):
    data_dir = os.getcwd() + common_values.TEST_DATA_DIR
```

[↑ Back to docs](utils_py_docs.md)

### `filename`

```
# read fvecs file
def read_fvecs_file(filename):
    file_int32 = np.fromfile(filename, dtype="int32")
```

[↑ Back to docs](utils_py_docs.md)

### `filenames`

```
    data_dir = os.getcwd() + common_values.TEST_DATA_DIR
    for dirpath, dirnames, filenames in os.walk(data_dir):
        for filename in filenames:
```

[↑ Back to docs](utils_py_docs.md)

### `float32`

```
    ivecs = file_int32.reshape(-1, d + 1)[:, 1:].copy()
    fvecs = ivecs.view("float32")
    return fvecs
```

[↑ Back to docs](utils_py_docs.md)

### `for`

```
    data_dir = os.getcwd() + common_values.TEST_DATA_DIR
    for dirpath, dirnames, filenames in os.walk(data_dir):
        for filename in filenames:
```

[↑ Back to docs](utils_py_docs.md)

### `format`

```
            for row in reader:
                suffix = [i, "[{},{},{},{}]".format(i, i, i, i)]
                writer.writerow(row + suffix)
```

[↑ Back to docs](utils_py_docs.md)

### `from`

```
import traceback
from shutil import copyfile
import numpy as np
```

[↑ Back to docs](utils_py_docs.md)

### `fromfile`

```
def read_fvecs_file(filename):
    file_int32 = np.fromfile(filename, dtype="int32")
    d = file_int32[0]
```

[↑ Back to docs](utils_py_docs.md)

### `func`

```
import csv
import functools
import os
```

[↑ Back to docs](utils_py_docs.md)

### `functools`

```
import csv
import functools
import os
```

[↑ Back to docs](utils_py_docs.md)

### `fvec`

```

# read fvecs file
def read_fvecs_file(filename):
```

[↑ Back to docs](utils_py_docs.md)

### `fvecs`

```

# read fvecs file
def read_fvecs_file(filename):
```

[↑ Back to docs](utils_py_docs.md)

### `fvecs_file`

```
# read fvecs file
def read_fvecs_file(filename):
    file_int32 = np.fromfile(filename, dtype="int32")
```

[↑ Back to docs](utils_py_docs.md)


## G

### `generate_big_columns_csv`

```

def generate_big_columns_csv(num, filename):
    with open(os.getcwd() + common_values.TEST_DATA_DIR + "csv/" + filename, "w") as f:
```

[↑ Back to docs](utils_py_docs.md)

### `generate_big_int_csv`

```

def generate_big_int_csv(num, filename):
    with open(os.getcwd() + common_values.TEST_DATA_DIR + "csv/" + filename, "w") as f:
```

[↑ Back to docs](utils_py_docs.md)

### `generate_big_rows_csv`

```

def generate_big_rows_csv(num, filename):
    with open(os.getcwd() + common_values.TEST_DATA_DIR + "csv/" + filename, "w") as f:
```

[↑ Back to docs](utils_py_docs.md)

### `generate_commas_enwiki`

```

def generate_commas_enwiki(in_filename, out_filename, is_embedding):
    with open(
```

[↑ Back to docs](utils_py_docs.md)

### `generate_fvecs`

```

def generate_fvecs(num, dim, filename):
    with open(
```

[↑ Back to docs](utils_py_docs.md)

### `getcwd`

```

current_path = os.getcwd()
data_dir = current_path + common_values.TEST_DATA_DIR
```

[↑ Back to docs](utils_py_docs.md)


## I

### `import`

```
#! /usr/bin/env python3
import csv
import functools
```

[↑ Back to docs](utils_py_docs.md)

### `in_filename`

```

def generate_commas_enwiki(in_filename, out_filename, is_embedding):
    with open(
```

[↑ Back to docs](utils_py_docs.md)

### `infile`

```
            os.getcwd() + common_values.TEST_DATA_DIR + "csv/" + in_filename, "r"
    ) as infile, open(
        os.getcwd() + common_values.TEST_DATA...
```

[↑ Back to docs](utils_py_docs.md)

### `infinity`

```

def start_infinity_service_in_subporcess():
    shell = os.getcwd() + "/build/src/infinity"
```

[↑ Back to docs](utils_py_docs.md)

### `int32`

```
def read_fvecs_file(filename):
    file_int32 = np.fromfile(filename, dtype="int32")
    d = file_int32[0]
```

[↑ Back to docs](utils_py_docs.md)

### `is_embedding`

```

def generate_commas_enwiki(in_filename, out_filename, is_embedding):
    with open(
```

[↑ Back to docs](utils_py_docs.md)

### `ivecs`

```
    d = file_int32[0]
    ivecs = file_int32.reshape(-1, d + 1)[:, 1:].copy()
    fvecs = ivecs.view("float32")
```

[↑ Back to docs](utils_py_docs.md)


## J

### `join`

```
            if filename == file_name:
                src_path = os.path.join(dirpath, filename)
                dest_path = os.path.join(common_value...
```

[↑ Back to docs](utils_py_docs.md)


## K

### `kwargs`

```
    @functools.wraps(func)
    def wrapped_func(*args, **kwargs):
        try:
```

[↑ Back to docs](utils_py_docs.md)


## L

### `little`

```
        for _ in range(num):
            fvecs_file.write((dim).to_bytes(4, byteorder="little"))
            fvec = np.random.random(dim).astype(np.fl...
```

[↑ Back to docs](utils_py_docs.md)


## N

### `num`

```
from shutil import copyfile
import numpy as np

```

[↑ Back to docs](utils_py_docs.md)

### `numpy`

```
from shutil import copyfile
import numpy as np

```

[↑ Back to docs](utils_py_docs.md)


## O

### `open`

```
    shell = os.getcwd() + "/build/src/infinity"
    with open("./tmp.txt", "w") as f:
        infinity = subprocess.Popen(shell, stdout=f)
```

[↑ Back to docs](utils_py_docs.md)

### `out_filename`

```

def generate_commas_enwiki(in_filename, out_filename, is_embedding):
    with open(
```

[↑ Back to docs](utils_py_docs.md)

### `outfile`

```
        os.getcwd() + common_values.TEST_DATA_DIR + "csv/" + out_filename, "w"
    ) as outfile:
        reader = csv.reader(infile, delimiter="\t")
```

[↑ Back to docs](utils_py_docs.md)


## P

### `Popen`

```
    with open("./tmp.txt", "w") as f:
        infinity = subprocess.Popen(shell, stdout=f)
    time.sleep(1)
```

[↑ Back to docs](utils_py_docs.md)

### `path`

```

current_path = os.getcwd()
data_dir = current_path + common_values.TEST_DATA_DIR
```

[↑ Back to docs](utils_py_docs.md)

### `print`

```
        except:
            print("Expected exception in " + func.__name__)
            traceback.print_exc()
```

[↑ Back to docs](utils_py_docs.md)

### `print_exc`

```
            print("Expected exception in " + func.__name__)
            traceback.print_exc()

```

[↑ Back to docs](utils_py_docs.md)

### `python3`

```
#! /usr/bin/env python3
import csv
```

[↑ Back to docs](utils_py_docs.md)


## R

### `random`

```
            fvecs_file.write((dim).to_bytes(4, byteorder="little"))
            fvec = np.random.random(dim).astype(np.float32)
            fvec.tofil...
```

[↑ Back to docs](utils_py_docs.md)

### `range`

```
    with open(os.getcwd() + common_values.TEST_DATA_DIR + "csv/" + filename, "w") as f:
        for i in range(num):
            f.write(str(i) + "," ...
```

[↑ Back to docs](utils_py_docs.md)

### `read`

```

# read fvecs file
def read_fvecs_file(filename):
```

[↑ Back to docs](utils_py_docs.md)

### `read_fvecs_file`

```
# read fvecs file
def read_fvecs_file(filename):
    file_int32 = np.fromfile(filename, dtype="int32")
```

[↑ Back to docs](utils_py_docs.md)

### `reader`

```
    ) as outfile:
        reader = csv.reader(infile, delimiter="\t")
        writer = csv.writer(outfile, delimiter=",")
```

[↑ Back to docs](utils_py_docs.md)

### `reshape`

```
    d = file_int32[0]
    ivecs = file_int32.reshape(-1, d + 1)[:, 1:].copy()
    fvecs = ivecs.view("float32")
```

[↑ Back to docs](utils_py_docs.md)

### `return`

```

    return wrapped_func

```

[↑ Back to docs](utils_py_docs.md)

### `row`

```

def generate_big_rows_csv(num, filename):
    with open(os.getcwd() + common_values.TEST_DATA_DIR + "csv/" + filename, "w") as f:
```

[↑ Back to docs](utils_py_docs.md)


## S

### `shell`

```
def start_infinity_service_in_subporcess():
    shell = os.getcwd() + "/build/src/infinity"
    with open("./tmp.txt", "w") as f:
```

[↑ Back to docs](utils_py_docs.md)

### `shutil`

```
import traceback
from shutil import copyfile
import numpy as np
```

[↑ Back to docs](utils_py_docs.md)

### `sleep`

```
        infinity = subprocess.Popen(shell, stdout=f)
    time.sleep(1)
    return infinity
```

[↑ Back to docs](utils_py_docs.md)

### `src`

```
def start_infinity_service_in_subporcess():
    shell = os.getcwd() + "/build/src/infinity"
    with open("./tmp.txt", "w") as f:
```

[↑ Back to docs](utils_py_docs.md)

### `src_path`

```
            if filename == file_name:
                src_path = os.path.join(dirpath, filename)
                dest_path = os.path.join(common_value...
```

[↑ Back to docs](utils_py_docs.md)

### `start_infinity_service_in_subporcess`

```

def start_infinity_service_in_subporcess():
    shell = os.getcwd() + "/build/src/infinity"
```

[↑ Back to docs](utils_py_docs.md)

### `stdout`

```
    with open("./tmp.txt", "w") as f:
        infinity = subprocess.Popen(shell, stdout=f)
    time.sleep(1)
```

[↑ Back to docs](utils_py_docs.md)

### `str`

```
        for i in range(num):
            f.write(str(i) + "," + str(i) + "\n")
    f.close()
```

[↑ Back to docs](utils_py_docs.md)

### `subprocess`

```
import os
import subprocess
import time
```

[↑ Back to docs](utils_py_docs.md)

### `suffix`

```
            for row in reader:
                suffix = [i, "[{},{},{},{}]".format(i, i, i, i)]
                writer.writerow(row + suffix)
```

[↑ Back to docs](utils_py_docs.md)


## T

### `TEST_DATA_DIR`

```
current_path = os.getcwd()
data_dir = current_path + common_values.TEST_DATA_DIR
copy_dir = common_values.TEST_TMP_DIR
```

[↑ Back to docs](utils_py_docs.md)

### `TEST_TMP_DIR`

```
data_dir = current_path + common_values.TEST_DATA_DIR
copy_dir = common_values.TEST_TMP_DIR

```

[↑ Back to docs](utils_py_docs.md)

### `the`

```

# catch the expected exception
def trace_expected_exceptions(func):
```

[↑ Back to docs](utils_py_docs.md)

### `time`

```
import subprocess
import time
import traceback
```

[↑ Back to docs](utils_py_docs.md)

### `tmp`

```
    shell = os.getcwd() + "/build/src/infinity"
    with open("./tmp.txt", "w") as f:
        infinity = subprocess.Popen(shell, stdout=f)
```

[↑ Back to docs](utils_py_docs.md)

### `to_bytes`

```
        for _ in range(num):
            fvecs_file.write((dim).to_bytes(4, byteorder="little"))
            fvec = np.random.random(dim).astype(np.fl...
```

[↑ Back to docs](utils_py_docs.md)

### `tofile`

```
            fvec = np.random.random(dim).astype(np.float32)
            fvec.tofile(fvecs_file)
    fvecs_file.close()
```

[↑ Back to docs](utils_py_docs.md)

### `trace_expected_exceptions`

```
# catch the expected exception
def trace_expected_exceptions(func):
    @functools.wraps(func)
```

[↑ Back to docs](utils_py_docs.md)

### `traceback`

```
import time
import traceback
from shutil import copyfile
```

[↑ Back to docs](utils_py_docs.md)

### `try`

```
    def wrapped_func(*args, **kwargs):
        try:
            func(*args, **kwargs)
```

[↑ Back to docs](utils_py_docs.md)

### `txt`

```
    shell = os.getcwd() + "/build/src/infinity"
    with open("./tmp.txt", "w") as f:
        infinity = subprocess.Popen(shell, stdout=f)
```

[↑ Back to docs](utils_py_docs.md)


## U

### `usr`

```
#! /usr/bin/env python3
import csv
```

[↑ Back to docs](utils_py_docs.md)


## V

### `view`

```
    ivecs = file_int32.reshape(-1, d + 1)[:, 1:].copy()
    fvecs = ivecs.view("float32")
    return fvecs
```

[↑ Back to docs](utils_py_docs.md)


## W

### `walk`

```
    data_dir = os.getcwd() + common_values.TEST_DATA_DIR
    for dirpath, dirnames, filenames in os.walk(data_dir):
        for filename in filenames:
```

[↑ Back to docs](utils_py_docs.md)

### `with`

```
    shell = os.getcwd() + "/build/src/infinity"
    with open("./tmp.txt", "w") as f:
        infinity = subprocess.Popen(shell, stdout=f)
```

[↑ Back to docs](utils_py_docs.md)

### `wrapped_func`

```
    @functools.wraps(func)
    def wrapped_func(*args, **kwargs):
        try:
```

[↑ Back to docs](utils_py_docs.md)

### `wraps`

```
def trace_expected_exceptions(func):
    @functools.wraps(func)
    def wrapped_func(*args, **kwargs):
```

[↑ Back to docs](utils_py_docs.md)

### `write`

```
        for i in range(num):
            f.write(str(i) + "," + str(i) + "\n")
    f.close()
```

[↑ Back to docs](utils_py_docs.md)

### `writer`

```
        reader = csv.reader(infile, delimiter="\t")
        writer = csv.writer(outfile, delimiter=",")

```

[↑ Back to docs](utils_py_docs.md)

### `writerow`

```
                suffix = [i, "[{},{},{},{}]".format(i, i, i, i)]
                writer.writerow(row + suffix)
                i += 1
```

[↑ Back to docs](utils_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
