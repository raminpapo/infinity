# Keywords Index: sqllogictest.py

**Source:** `tools/sqllogictest.py`
**Total Keywords:** 225

---


## A

### `ArgumentParser`

```

    parser = argparse.ArgumentParser(description="SQL Logic Test For Infinity")

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `add_argument`

```

    parser.add_argument("-g", "--generate", type=bool, default=False, dest="generate_if_exists")
    parser.add_argument("-p", "--path", help="path o...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `all`

```
# Flatten files under data_dir into copy_dir, ignoring symlinks
def copy_all(data_dir, copy_dir):
    if not os.path.exists(copy_dir):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `and`

```

                if test_file_name is not None and filename != test_file_name:
                    continue
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `argparse`

```
import argparse
import itertools
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `args`

```

    args = parser.parse_args()

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `avoid`

```
            src_path = os.path.join(dirpath, filename)
            # Skip symbolic links to avoid copying link targets or broken links
            if ...
```

[↑ Back to docs](sqllogictest_py_docs.md)


## B

### `basename`

```

                filename = os.path.basename(file)
                if filename in skipped_files:
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `bin`

```

def process_test(sqllogictest_bin: str, slt_dir: str, data_dir: str, copy_dir: str, test_file_name: str = None,
                 loop: int = 1):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `bool`

```

    parser.add_argument("-g", "--generate", type=bool, default=False, dest="generate_if_exists")
    parser.add_argument("-p", "--path", help="path o...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `broken`

```
            src_path = os.path.join(dirpath, filename)
            # Skip symbolic links to avoid copying link targets or broken links
            if ...
```

[↑ Back to docs](sqllogictest_py_docs.md)


## C

### `class`

```

class SpinnerThread(threading.Thread):
    def __init__(self):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `continue`

```
                if filename in skipped_files:
                    continue

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `copy`

```
import time
from shutil import copyfile
import subprocess
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `copy_all`

```
# Flatten files under data_dir into copy_dir, ignoring symlinks
def copy_all(data_dir, copy_dir):
    if not os.path.exists(copy_dir):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `copy_dir`

```

def process_test(sqllogictest_bin: str, slt_dir: str, data_dir: str, copy_dir: str, test_file_name: str = None,
                 loop: int = 1):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `copyfile`

```
import time
from shutil import copyfile
import subprocess
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `copying`

```
            src_path = os.path.join(dirpath, filename)
            # Skip symbolic links to avoid copying link targets or broken links
            if ...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `cost`

```
        print("Test finished.")
        print("Time cost: {}s".format(end - start))

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `create`

```

    # remove all file in tmp directory and create an empty tmp
    if os.path.exists("/var/infinity/test_data/tmp"):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `current_path`

```

    current_path = os.getcwd()

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `cycle`

```
    def run(self):
        spinner = itertools.cycle(["-", "/", "|", "\\"])
        while not self.stop:
```

[↑ Back to docs](sqllogictest_py_docs.md)


## D

### `data`

```
from generate_bvecs import generate as generate17
from generate_emvb_test_data import generate as generate18
from generate_test_parquet import generat...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `data_dir`

```

def process_test(sqllogictest_bin: str, slt_dir: str, data_dir: str, copy_dir: str, test_file_name: str = None,
                 loop: int = 1):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `decode`

```
                output, error = process.stdout, process.stderr
                print(f"Output: {output.decode()}")  # Prints the output.
             ...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `def`

```
class SpinnerThread(threading.Thread):
    def __init__(self):
        super(SpinnerThread, self).__init__()
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `default`

```

    parser.add_argument("-g", "--generate", type=bool, default=False, dest="generate_if_exists")
    parser.add_argument("-p", "--path", help="path o...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `description`

```

    parser = argparse.ArgumentParser(description="SQL Logic Test For Infinity")

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `dest`

```
                continue
            dest_path = os.path.join(copy_dir, filename)
            copyfile(src_path, dest_path)
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `dest_path`

```
                continue
            dest_path = os.path.join(copy_dir, filename)
            copyfile(src_path, dest_path)
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `directories`

```
    for dirpath, dirnames, filenames in os.walk(data_dir):
        # Filter out symlink directories so os.walk will not recurse into them
        dirn...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `directory`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `dirnames`

```
        print("Start running test loop: {}".format(i + 1))
        for dirpath, dirnames, filenames in os.walk(slt_dir):
            for filename in f...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `dirpath`

```
        print("Start running test loop: {}".format(i + 1))
        for dirpath, dirnames, filenames in os.walk(slt_dir):
            for filename in f...
```

[↑ Back to docs](sqllogictest_py_docs.md)


## E

### `Exception`

```
                if process.returncode != 0:
                    raise Exception(
                        f"An error occurred: {error.decode()}"
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `else`

```
        copy_all(args.data, args.copy)
    else:
        copy_all(args.data, args.copy)
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `empty`

```

    # remove all file in tmp directory and create an empty tmp
    if os.path.exists("/var/infinity/test_data/tmp"):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `end`

```
        while not self.stop:
            print(next(spinner), end="\r")
            time.sleep(0.1)
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `error`

```
                )
                output, error = process.stdout, process.stderr
                print(f"Output: {output.decode()}")  # Prints the out...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `except`

```
            process_test(args.path, args.test, args.data, args.copy, args.test_case, args.loop)
        except Exception as e:
            print(e)
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `exists`

```
def copy_all(data_dir, copy_dir):
    if not os.path.exists(copy_dir):
        os.makedirs(copy_dir)
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `exit`

```
            print(e)
            sys.exit(-1)
        end = time.time()
```

[↑ Back to docs](sqllogictest_py_docs.md)


## F

### `False`

```
        super(SpinnerThread, self).__init__()
        self.stop = False

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `Filter`

```
    for dirpath, dirnames, filenames in os.walk(data_dir):
        # Filter out symlink directories so os.walk will not recurse into them
        dirn...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `Finish`

```
                test_cnt += 1
        print("Finish running test loop: {}".format(i + 1))

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `Finished`

```

    print("Finished {} tests.".format(test_cnt))

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `Flatten`

```

# Flatten files under data_dir into copy_dir, ignoring symlinks
def copy_all(data_dir, copy_dir):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `For`

```

    parser = argparse.ArgumentParser(description="SQL Logic Test For Infinity")

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `file`

```
import time
from shutil import copyfile
import subprocess
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `filename`

```
        print("Start running test loop: {}".format(i + 1))
        for dirpath, dirnames, filenames in os.walk(slt_dir):
            for filename in f...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `filenames`

```
        print("Start running test loop: {}".format(i + 1))
        for dirpath, dirnames, filenames in os.walk(slt_dir):
            for filename in f...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `files`

```
    test_cnt = 0
    skipped_files = {}
    for i in range(loop):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `finished`

```
        end = time.time()
        print("Test finished.")
        print("Time cost: {}s".format(end - start))
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `finshed`

```

    print("Generate file finshed.")

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `for`

```
                 loop: int = 1):
    print("sqlllogictest-bin path is {}".format(sqllogictest_bin))
    print("slt_dir path is {}".format(slt_dir))
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `format`

```
                 loop: int = 1):
    print("sqlllogictest-bin path is {}".format(sqllogictest_bin))
    print("slt_dir path is {}".format(slt_dir))
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `from`

```
import time
from shutil import copyfile
import subprocess
```

[↑ Back to docs](sqllogictest_py_docs.md)


## G

### `Generate`

```

    print("Generate file finshed.")

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `Generating`

```

    print("Generating file...")
    generate1(args.generate_if_exists, args.copy)
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate`

```

from generate_big import generate as generate1
from generate_fvecs import generate as generate2
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate1`

```

from generate_big import generate as generate1
from generate_fvecs import generate as generate2
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate10`

```
from generate_hnsw_with_delete import generate as generate9
from generate_index_scan import generate as generate10
from generate_many_import import ge...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate11`

```
from generate_index_scan import generate as generate10
from generate_many_import import generate as generate11
from generate_big_point_query_test_fast...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate12`

```
from generate_many_import import generate as generate11
from generate_big_point_query_test_fastroughfilter import generate as generate12
from generate...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate13`

```
from generate_big_point_query_test_fastroughfilter import generate as generate12
from generate_many_import_drop import generate as generate13
from gen...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate14`

```
from generate_many_import_drop import generate as generate13
from generate_mem_hnsw import generate as generate14
from generate_big_sparse import gene...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate15`

```
from generate_mem_hnsw import generate as generate14
from generate_big_sparse import generate as generate15
from generate_csr import generate as gener...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate16`

```
from generate_big_sparse import generate as generate15
from generate_csr import generate as generate16
from generate_bvecs import generate as generate...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate17`

```
from generate_csr import generate as generate16
from generate_bvecs import generate as generate17
from generate_emvb_test_data import generate as gene...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate18`

```
from generate_bvecs import generate as generate17
from generate_emvb_test_data import generate as generate18
from generate_test_parquet import generat...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate19`

```
    generate18(args.generate_if_exists, args.copy)
    # generate19(args.generate_if_exists, args.copy)
    # generate_wiki_embedding.generate()
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate2`

```
from generate_big import generate as generate1
from generate_fvecs import generate as generate2
from generate_sort import generate as generate3
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate20`

```
from generate_emvb_test_data import generate as generate18
from generate_test_parquet import generate as generate20
from generate_sparse_parquet impor...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate21`

```
from generate_test_parquet import generate as generate20
from generate_sparse_parquet import generate as generate21
from generate_embedding_parquet im...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate22`

```
from generate_sparse_parquet import generate as generate21
from generate_embedding_parquet import generate as generate22
from generate_varchar_parquet...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate23`

```
from generate_embedding_parquet import generate as generate22
from generate_varchar_parquet import generate as generate23
from generate_test_parquet i...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate24`

```
from generate_varchar_parquet import generate as generate23
from generate_test_parquet import generate as generate24
from generate_tensor_parquet impo...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate25`

```
from generate_test_parquet import generate as generate24
from generate_tensor_parquet import generate as generate25
from generate_tensor_array_parquet...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate26`

```
from generate_tensor_parquet import generate as generate25
from generate_tensor_array_parquet import generate as generate26
from generate_multivector_...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate27`

```
from generate_tensor_array_parquet import generate as generate26
from generate_multivector_parquet import generate as generate27
from generate_multive...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate28`

```
from generate_multivector_parquet import generate as generate27
from generate_multivector_knn_scan import generate as generate28
from generate_groupby...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate29`

```
from generate_multivector_knn_scan import generate as generate28
from generate_groupby1 import generate as generate29
from generate_unnest import gene...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate3`

```
from generate_fvecs import generate as generate2
from generate_sort import generate as generate3
from generate_limit import generate as generate4
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate30`

```
from generate_groupby1 import generate as generate29
from generate_unnest import generate as generate30
from generate_large_import import generate as ...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate31`

```
from generate_unnest import generate as generate30
from generate_large_import import generate as generate31

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate4`

```
from generate_sort import generate as generate3
from generate_limit import generate as generate4
from generate_aggregate import generate as generate5
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate5`

```
from generate_limit import generate as generate4
from generate_aggregate import generate as generate5
from generate_top import generate as generate6
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate6`

```
from generate_aggregate import generate as generate5
from generate_top import generate as generate6
from generate_top_varchar import generate as gener...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate7`

```
from generate_top import generate as generate6
from generate_top_varchar import generate as generate7
from generate_compact import generate as generat...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate8`

```
from generate_top_varchar import generate as generate7
from generate_compact import generate as generate8
from generate_hnsw_with_delete import genera...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate9`

```
from generate_compact import generate as generate8
from generate_hnsw_with_delete import generate as generate9
from generate_index_scan import generat...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_aggregate`

```
from generate_limit import generate as generate4
from generate_aggregate import generate as generate5
from generate_top import generate as generate6
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_big`

```

from generate_big import generate as generate1
from generate_fvecs import generate as generate2
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_big_point_query_test_fastroughfilter`

```
from generate_many_import import generate as generate11
from generate_big_point_query_test_fastroughfilter import generate as generate12
from generate...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_big_sparse`

```
from generate_mem_hnsw import generate as generate14
from generate_big_sparse import generate as generate15
from generate_csr import generate as gener...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_bvecs`

```
from generate_csr import generate as generate16
from generate_bvecs import generate as generate17
from generate_emvb_test_data import generate as gene...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_compact`

```
from generate_top_varchar import generate as generate7
from generate_compact import generate as generate8
from generate_hnsw_with_delete import genera...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_csr`

```
from generate_big_sparse import generate as generate15
from generate_csr import generate as generate16
from generate_bvecs import generate as generate...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_embedding_parquet`

```
from generate_sparse_parquet import generate as generate21
from generate_embedding_parquet import generate as generate22
from generate_varchar_parquet...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_emvb_test_data`

```
from generate_bvecs import generate as generate17
from generate_emvb_test_data import generate as generate18
from generate_test_parquet import generat...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_fvecs`

```
from generate_big import generate as generate1
from generate_fvecs import generate as generate2
from generate_sort import generate as generate3
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_groupby1`

```
from generate_multivector_knn_scan import generate as generate28
from generate_groupby1 import generate as generate29
from generate_unnest import gene...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_hnsw_with_delete`

```
from generate_compact import generate as generate8
from generate_hnsw_with_delete import generate as generate9
from generate_index_scan import generat...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_if_exists`

```

    parser.add_argument("-g", "--generate", type=bool, default=False, dest="generate_if_exists")
    parser.add_argument("-p", "--path", help="path o...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_index_scan`

```
from generate_hnsw_with_delete import generate as generate9
from generate_index_scan import generate as generate10
from generate_many_import import ge...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_large_import`

```
from generate_unnest import generate as generate30
from generate_large_import import generate as generate31

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_limit`

```
from generate_sort import generate as generate3
from generate_limit import generate as generate4
from generate_aggregate import generate as generate5
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_many_import`

```
from generate_index_scan import generate as generate10
from generate_many_import import generate as generate11
from generate_big_point_query_test_fast...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_many_import_drop`

```
from generate_big_point_query_test_fastroughfilter import generate as generate12
from generate_many_import_drop import generate as generate13
from gen...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_mem_hnsw`

```
from generate_many_import_drop import generate as generate13
from generate_mem_hnsw import generate as generate14
from generate_big_sparse import gene...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_multivector_knn_scan`

```
from generate_multivector_parquet import generate as generate27
from generate_multivector_knn_scan import generate as generate28
from generate_groupby...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_multivector_parquet`

```
from generate_tensor_array_parquet import generate as generate26
from generate_multivector_parquet import generate as generate27
from generate_multive...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_sort`

```
from generate_fvecs import generate as generate2
from generate_sort import generate as generate3
from generate_limit import generate as generate4
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_sparse_parquet`

```
from generate_test_parquet import generate as generate20
from generate_sparse_parquet import generate as generate21
from generate_embedding_parquet im...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_tensor_array_parquet`

```
from generate_tensor_parquet import generate as generate25
from generate_tensor_array_parquet import generate as generate26
from generate_multivector_...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_tensor_parquet`

```
from generate_test_parquet import generate as generate24
from generate_tensor_parquet import generate as generate25
from generate_tensor_array_parquet...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_test_parquet`

```
from generate_emvb_test_data import generate as generate18
from generate_test_parquet import generate as generate20
from generate_sparse_parquet impor...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_top`

```
from generate_aggregate import generate as generate5
from generate_top import generate as generate6
from generate_top_varchar import generate as gener...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_top_varchar`

```
from generate_top import generate as generate6
from generate_top_varchar import generate as generate7
from generate_compact import generate as generat...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_unnest`

```
from generate_groupby1 import generate as generate29
from generate_unnest import generate as generate30
from generate_large_import import generate as ...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_varchar_parquet`

```
from generate_embedding_parquet import generate as generate22
from generate_varchar_parquet import generate as generate23
from generate_test_parquet i...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `generate_wiki_embedding`

```
    # generate19(args.generate_if_exists, args.copy)
    # generate_wiki_embedding.generate()
    generate20(args.generate_if_exists, args.copy)
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `getcwd`

```

    current_path = os.getcwd()

```

[↑ Back to docs](sqllogictest_py_docs.md)


## H

### `help`

```
    parser.add_argument("-g", "--generate", type=bool, default=False, dest="generate_if_exists")
    parser.add_argument("-p", "--path", help="path of...
```

[↑ Back to docs](sqllogictest_py_docs.md)


## I

### `Infinity`

```

    parser = argparse.ArgumentParser(description="SQL Logic Test For Infinity")

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `ignoring`

```

# Flatten files under data_dir into copy_dir, ignoring symlinks
def copy_all(data_dir, copy_dir):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `import`

```
import argparse
import itertools
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `infinity`

```
    data_dir = current_path + "/test/data"
    copy_dir = "/var/infinity/test_data"

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `int`

```
from generate_many_import import generate as generate11
from generate_big_point_query_test_fastroughfilter import generate as generate12
from generate...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `into`

```

# Flatten files under data_dir into copy_dir, ignoring symlinks
def copy_all(data_dir, copy_dir):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `islink`

```
        # Filter out symlink directories so os.walk will not recurse into them
        dirnames[:] = [d for d in dirnames if not os.path.islink(os.pat...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `itertools`

```
import argparse
import itertools
import os
```

[↑ Back to docs](sqllogictest_py_docs.md)


## J

### `join`

```
            for filename in filenames:
                file = os.path.join(dirpath, filename)

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `just_copy`

```
    parser.add_argument("-c", "--copy", type=str, default=copy_dir, dest="copy")
    parser.add_argument("-jc", "--just_copy", type=bool, default=Fals...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `just_copy_all_data`

```
    parser.add_argument("-c", "--copy", type=str, default=copy_dir, dest="copy")
    parser.add_argument("-jc", "--just_copy", type=bool, default=Fals...
```

[↑ Back to docs](sqllogictest_py_docs.md)


## L

### `Logic`

```

    parser = argparse.ArgumentParser(description="SQL Logic Test For Infinity")

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `link`

```

# Flatten files under data_dir into copy_dir, ignoring symlinks
def copy_all(data_dir, copy_dir):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `links`

```

# Flatten files under data_dir into copy_dir, ignoring symlinks
def copy_all(data_dir, copy_dir):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `loop`

```
def process_test(sqllogictest_bin: str, slt_dir: str, data_dir: str, copy_dir: str, test_file_name: str = None,
                 loop: int = 1):
    p...
```

[↑ Back to docs](sqllogictest_py_docs.md)


## M

### `main`

```

# main
if __name__ == "__main__":
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `makedirs`

```
    if not os.path.exists(copy_dir):
        os.makedirs(copy_dir)
    for dirpath, dirnames, filenames in os.walk(data_dir):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `message`

```
                        f"An error occurred: {error.decode()}"
                    )  # Prints the error message.
                print("=" * 99)
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `must`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")

```

[↑ Back to docs](sqllogictest_py_docs.md)


## N

### `None`

```

def process_test(sqllogictest_bin: str, slt_dir: str, data_dir: str, copy_dir: str, test_file_name: str = None,
                 loop: int = 1):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `Note`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `next`

```
        while not self.stop:
            print(next(spinner), end="\r")
            time.sleep(0.1)
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `not`

```
        spinner = itertools.cycle(["-", "/", "|", "\\"])
        while not self.stop:
            print(next(spinner), end="\r")
```

[↑ Back to docs](sqllogictest_py_docs.md)


## O

### `Output`

```
                output, error = process.stdout, process.stderr
                print(f"Output: {output.decode()}")  # Prints the output.
             ...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `occurred`

```
                    raise Exception(
                        f"An error occurred: {error.decode()}"
                    )  # Prints the error message.
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `out`

```
                process = subprocess.run(
                    [sqllogictest_bin, file], stdout=subprocess.PIPE, stderr=subprocess.PIPE
               ...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `output`

```
                )
                output, error = process.stdout, process.stderr
                print(f"Output: {output.decode()}")  # Prints the out...
```

[↑ Back to docs](sqllogictest_py_docs.md)


## P

### `PIPE`

```
                process = subprocess.run(
                    [sqllogictest_bin, file], stdout=subprocess.PIPE, stderr=subprocess.PIPE
               ...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `Prints`

```
                output, error = process.stdout, process.stderr
                print(f"Output: {output.decode()}")  # Prints the output.
             ...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `parse_args`

```

    args = parser.parse_args()

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `parser`

```

    parser = argparse.ArgumentParser(description="SQL Logic Test For Infinity")

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `path`

```
                 loop: int = 1):
    print("sqlllogictest-bin path is {}".format(sqllogictest_bin))
    print("slt_dir path is {}".format(slt_dir))
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `print`

```
        while not self.stop:
            print(next(spinner), end="\r")
            time.sleep(0.1)
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `process`

```
from shutil import copyfile
import subprocess

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `process_test`

```

def process_test(sqllogictest_bin: str, slt_dir: str, data_dir: str, copy_dir: str, test_file_name: str = None,
                 loop: int = 1):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `project`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")

```

[↑ Back to docs](sqllogictest_py_docs.md)


## R

### `raise`

```
                if process.returncode != 0:
                    raise Exception(
                        f"An error occurred: {error.decode()}"
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `range`

```
    skipped_files = {}
    for i in range(loop):
        print("Start running test loop: {}".format(i + 1))
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `recurse`

```
    for dirpath, dirnames, filenames in os.walk(data_dir):
        # Filter out symlink directories so os.walk will not recurse into them
        dirn...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `remove`

```

    # remove all file in tmp directory and create an empty tmp
    if os.path.exists("/var/infinity/test_data/tmp"):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `required`

```
    parser.add_argument("--test_case", help="test_case", type=str, default=None)
    parser.add_argument("--loop", type=int, required=False, default=1...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `returncode`

```
                print(f"Output: {output.decode()}")  # Prints the output.
                if process.returncode != 0:
                    raise Except...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `root`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `run`

```

    def run(self):
        spinner = itertools.cycle(["-", "/", "|", "\\"])
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `running`

```
    for i in range(loop):
        print("Start running test loop: {}".format(i + 1))
        for dirpath, dirnames, filenames in os.walk(slt_dir):
```

[↑ Back to docs](sqllogictest_py_docs.md)


## S

### `SQL`

```

    parser = argparse.ArgumentParser(description="SQL Logic Test For Infinity")

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `Skip`

```
            src_path = os.path.join(dirpath, filename)
            # Skip symbolic links to avoid copying link targets or broken links
            if ...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `SpinnerThread`

```

class SpinnerThread(threading.Thread):
    def __init__(self):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `Start`

```
    for i in range(loop):
        print("Start running test loop: {}".format(i + 1))
        for dirpath, dirnames, filenames in os.walk(slt_dir):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `script`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `self`

```
class SpinnerThread(threading.Thread):
    def __init__(self):
        super(SpinnerThread, self).__init__()
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `shutil`

```
import time
from shutil import copyfile
import subprocess
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `skipped_files`

```
    test_cnt = 0
    skipped_files = {}
    for i in range(loop):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `sleep`

```
            print(next(spinner), end="\r")
            time.sleep(0.1)

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `slt_dir`

```

def process_test(sqllogictest_bin: str, slt_dir: str, data_dir: str, copy_dir: str, test_file_name: str = None,
                 loop: int = 1):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `spinner`

```
    def run(self):
        spinner = itertools.cycle(["-", "/", "|", "\\"])
        while not self.stop:
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `sql`

```

def process_test(sqllogictest_bin: str, slt_dir: str, data_dir: str, copy_dir: str, test_file_name: str = None,
                 loop: int = 1):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `sqlllogictest`

```
                 loop: int = 1):
    print("sqlllogictest-bin path is {}".format(sqllogictest_bin))
    print("slt_dir path is {}".format(slt_dir))
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `sqllogictest`

```

def process_test(sqllogictest_bin: str, slt_dir: str, data_dir: str, copy_dir: str, test_file_name: str = None,
                 loop: int = 1):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `sqllogictest_bin`

```

def process_test(sqllogictest_bin: str, slt_dir: str, data_dir: str, copy_dir: str, test_file_name: str = None,
                 loop: int = 1):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `src_path`

```
        for filename in filenames:
            src_path = os.path.join(dirpath, filename)
            # Skip symbolic links to avoid copying link targ...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `start`

```
        print("Start testing...")
        start = time.time()
        try:
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `stderr`

```
                process = subprocess.run(
                    [sqllogictest_bin, file], stdout=subprocess.PIPE, stderr=subprocess.PIPE
               ...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `stdout`

```
                process = subprocess.run(
                    [sqllogictest_bin, file], stdout=subprocess.PIPE, stderr=subprocess.PIPE
               ...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `stop`

```
        super(SpinnerThread, self).__init__()
        self.stop = False

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `stop_spinner`

```

    def stop_spinner(self):
        self.stop = True
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `str`

```
from generate_many_import import generate as generate11
from generate_big_point_query_test_fastroughfilter import generate as generate12
from generate...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `subprocess`

```
from shutil import copyfile
import subprocess

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `super`

```
    def __init__(self):
        super(SpinnerThread, self).__init__()
        self.stop = False
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `symbolic`

```
            src_path = os.path.join(dirpath, filename)
            # Skip symbolic links to avoid copying link targets or broken links
            if ...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `symlink`

```

# Flatten files under data_dir into copy_dir, ignoring symlinks
def copy_all(data_dir, copy_dir):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `symlinks`

```

# Flatten files under data_dir into copy_dir, ignoring symlinks
def copy_all(data_dir, copy_dir):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `sys`

```
import os
import sys
import threading
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `system`

```
    if os.path.exists("/var/infinity/test_data/tmp"):
        os.system("rm -rf /var/infinity/test_data/tmp")
    os.makedirs("/var/infinity/test_data...
```

[↑ Back to docs](sqllogictest_py_docs.md)


## T

### `Test`

```

    parser = argparse.ArgumentParser(description="SQL Logic Test For Infinity")

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `Thread`

```

class SpinnerThread(threading.Thread):
    def __init__(self):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `Time`

```
        print("Test finished.")
        print("Time cost: {}s".format(end - start))

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `True`

```
    def stop_spinner(self):
        self.stop = True

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `targets`

```
            src_path = os.path.join(dirpath, filename)
            # Skip symbolic links to avoid copying link targets or broken links
            if ...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `test`

```
from generate_many_import import generate as generate11
from generate_big_point_query_test_fastroughfilter import generate as generate12
from generate...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `test_case`

```
    parser.add_argument("-t", "--test", help="path of test directory", type=str, default=test_dir, dest="test")
    parser.add_argument("--test_case",...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `test_cnt`

```

    test_cnt = 0
    skipped_files = {}
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `test_data`

```
from generate_bvecs import generate as generate17
from generate_emvb_test_data import generate as generate18
from generate_test_parquet import generat...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `test_dir`

```

    test_dir = current_path + "/test/sql"
    data_dir = current_path + "/test/data"
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `test_file_name`

```

def process_test(sqllogictest_bin: str, slt_dir: str, data_dir: str, copy_dir: str, test_file_name: str = None,
                 loop: int = 1):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `testing`

```
        copy_all(args.data, args.copy)
        print("Start testing...")
        start = time.time()
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `tests`

```

    print("Finished {} tests.".format(test_cnt))

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `the`

```
                output, error = process.stdout, process.stderr
                print(f"Output: {output.decode()}")  # Prints the output.
             ...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `them`

```
    for dirpath, dirnames, filenames in os.walk(data_dir):
        # Filter out symlink directories so os.walk will not recurse into them
        dirn...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `this`

```
if __name__ == "__main__":
    print("Note: this script must be run under root directory of the project.")

```

[↑ Back to docs](sqllogictest_py_docs.md)

### `threading`

```
import sys
import threading
import time
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `time`

```
import threading
import time
from shutil import copyfile
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `tmp`

```

    # remove all file in tmp directory and create an empty tmp
    if os.path.exists("/var/infinity/test_data/tmp"):
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `try`

```
        start = time.time()
        try:
            process_test(args.path, args.test, args.data, args.copy, args.test_case, args.loop)
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `type`

```

    parser.add_argument("-g", "--generate", type=bool, default=False, dest="generate_if_exists")
    parser.add_argument("-p", "--path", help="path o...
```

[↑ Back to docs](sqllogictest_py_docs.md)


## U

### `under`

```

# Flatten files under data_dir into copy_dir, ignoring symlinks
def copy_all(data_dir, copy_dir):
```

[↑ Back to docs](sqllogictest_py_docs.md)


## V

### `var`

```
from generate_top import generate as generate6
from generate_top_varchar import generate as generate7
from generate_compact import generate as generat...
```

[↑ Back to docs](sqllogictest_py_docs.md)


## W

### `walk`

```
        print("Start running test loop: {}".format(i + 1))
        for dirpath, dirnames, filenames in os.walk(slt_dir):
            for filename in f...
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `while`

```
        spinner = itertools.cycle(["-", "/", "|", "\\"])
        while not self.stop:
            print(next(spinner), end="\r")
```

[↑ Back to docs](sqllogictest_py_docs.md)

### `will`

```
    for dirpath, dirnames, filenames in os.walk(data_dir):
        # Filter out symlink directories so os.walk will not recurse into them
        dirn...
```

[↑ Back to docs](sqllogictest_py_docs.md)


## _

### `__init__`

```
class SpinnerThread(threading.Thread):
    def __init__(self):
        super(SpinnerThread, self).__init__()
```

[↑ Back to docs](sqllogictest_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
