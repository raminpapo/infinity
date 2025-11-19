# Keywords Index: README.md

**Source:** `python/README.md`
**Total Keywords:** 151

---


## A

### `ASAN_OPTIONS`

```
```
Note: When running with the debug version infinity_embedded-sdk, you may find some memory leaks caused by arrow. You can use `ASAN_OPTIONS=detect_...
```

[↑ Back to docs](README_md_docs.md)

### `Algal`

```
table.insert([{"num": 1, "body": "undesirable, unnecessary, and harmful", "vec": [1.0] * 5}])
table.insert([{"num": 2, "body": "publisher=US National ...
```

[↑ Back to docs](README_md_docs.md)

### `and`

```

- Update "version" field of [project] chapter and client_version field of ConnectRequest message.
- build new python SDK
```

[↑ Back to docs](README_md_docs.md)

### `arrow`

```
```
Note: When running with the debug version infinity_embedded-sdk, you may find some memory leaks caused by arrow. You can use `ASAN_OPTIONS=detect_...
```

[↑ Back to docs](README_md_docs.md)

### `asan`

```
```
Note: If you run with the debug version, you must set the **libasan** environment variable, for example
```shell
```

[↑ Back to docs](README_md_docs.md)

### `awk`

```
```shell
LD_PRELOAD=$(ldconfig -p | grep 'libjemalloc.so ' | awk '{print $4}') python3 example/simple_example.py
```
```

[↑ Back to docs](README_md_docs.md)


## B

### `Blooms`

```
table.insert([{"num": 1, "body": "undesirable, unnecessary, and harmful", "vec": [1.0] * 5}])
table.insert([{"num": 2, "body": "publisher=US National ...
```

[↑ Back to docs](README_md_docs.md)

### `Build`

```
```
Build infinity-sdk 
```shell
```

[↑ Back to docs](README_md_docs.md)

### `blob`

```

Please see [releases.yml](https://github.com/infiniflow/infinity/blob/main/.github/workflows/release.yml) for details.

```

[↑ Back to docs](README_md_docs.md)

### `body`

```
db.drop_table("my_table", ConflictType.Ignore)
table = db.create_table("my_table", {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"...
```

[↑ Back to docs](README_md_docs.md)

### `build`

```
- Update "version" field of [project] chapter and client_version field of ConnectRequest message.
- build new python SDK
- upload to pypi.org
```

[↑ Back to docs](README_md_docs.md)


## C

### `ConflictType`

```
from infinity.common import LOCAL_HOST
from infinity.common import ConflictType

```

[↑ Back to docs](README_md_docs.md)

### `ConnectRequest`

```

- Update "version" field of [project] chapter and client_version field of ConnectRequest message.
- build new python SDK
```

[↑ Back to docs](README_md_docs.md)

### `can`

```
```
Note: When running with the debug version infinity_embedded-sdk, you may find some memory leaks caused by arrow. You can use `ASAN_OPTIONS=detect_...
```

[↑ Back to docs](README_md_docs.md)

### `case`

```
table.insert([{"num": 2, "body": "publisher=US National Office for Harmful Algal Blooms", "vec": [4.0] * 5}])
table.insert([{"num": 3, "body": "in the...
```

[↑ Back to docs](README_md_docs.md)

### `cases`

```
```shell
pytest --local-infinity python/test/cases/test_basic.py::TestInfinity::test_basic
```
```

[↑ Back to docs](README_md_docs.md)

### `caused`

```
```
Note: When running with the debug version infinity_embedded-sdk, you may find some memory leaks caused by arrow. You can use `ASAN_OPTIONS=detect_...
```

[↑ Back to docs](README_md_docs.md)

### `chapter`

```

- Update "version" field of [project] chapter and client_version field of ConnectRequest message.
- build new python SDK
```

[↑ Back to docs](README_md_docs.md)

### `chemical`

```
table.insert([{"num": 2, "body": "publisher=US National Office for Harmful Algal Blooms", "vec": [4.0] * 5}])
table.insert([{"num": 3, "body": "in the...
```

[↑ Back to docs](README_md_docs.md)

### `clang`

```
```shell
LD_PRELOAD=$(find $(clang-18 -print-resource-dir) -name "libclang_rt.asan-x86_64.so") python3 example/simple_example.py
```
```

[↑ Back to docs](README_md_docs.md)

### `client`

```

# update python client

```

[↑ Back to docs](README_md_docs.md)

### `client_version`

```

- Update "version" field of [project] chapter and client_version field of ConnectRequest message.
- build new python SDK
```

[↑ Back to docs](README_md_docs.md)

### `cmake`

```
```
Build the release version of infinity-embedded-sdk in the target location `cmake-build-release`
```shell
```

[↑ Back to docs](README_md_docs.md)

### `com`

```

Please see [releases.yml](https://github.com/infiniflow/infinity/blob/main/.github/workflows/release.yml) for details.

```

[↑ Back to docs](README_md_docs.md)

### `common`

```
import infinity
from infinity.common import LOCAL_HOST
from infinity.common import ConflictType
```

[↑ Back to docs](README_md_docs.md)

### `compile`

```
```
Note: If you run with the release version and turn jemalloc compile flag on, you must set environment variable, for example
```shell
```

[↑ Back to docs](README_md_docs.md)

### `config`

```
```shell
pip install . -v --config-settings=cmake.build-type="Release"  --config-settings=build-dir="cmake-build-release"
```
```

[↑ Back to docs](README_md_docs.md)

### `connect`

```

infinity_obj = infinity.connect(LOCAL_HOST)
db = infinity_obj.get_database("default_db")
```

[↑ Back to docs](README_md_docs.md)

### `create_table`

```
db.drop_table("my_table", ConflictType.Ignore)
table = db.create_table("my_table", {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"...
```

[↑ Back to docs](README_md_docs.md)


## D

### `Debug`

```
```shell
pip install . -v --config-settings=cmake.build-type="Debug"  --config-settings=build-dir="cmake-build-debug"
```
```

[↑ Back to docs](README_md_docs.md)

### `debug`

```
```
Build the debug version of infinity-embedded-sdk in the target location `cmake-build-debug`
```shell
```

[↑ Back to docs](README_md_docs.md)

### `default_db`

```
infinity_obj = infinity.connect(LOCAL_HOST)
db = infinity_obj.get_database("default_db")
db.drop_table("my_table", ConflictType.Ignore)
```

[↑ Back to docs](README_md_docs.md)

### `details`

```

Please see [releases.yml](https://github.com/infiniflow/infinity/blob/main/.github/workflows/release.yml) for details.

```

[↑ Back to docs](README_md_docs.md)

### `detect_leaks`

```
```
Note: When running with the debug version infinity_embedded-sdk, you may find some memory leaks caused by arrow. You can use `ASAN_OPTIONS=detect_...
```

[↑ Back to docs](README_md_docs.md)

### `detection`

```
```
Note: When running with the debug version infinity_embedded-sdk, you may find some memory leaks caused by arrow. You can use `ASAN_OPTIONS=detect_...
```

[↑ Back to docs](README_md_docs.md)

### `developer`

```

# For developer
```shell
```

[↑ Back to docs](README_md_docs.md)

### `dir`

```
```shell
pip install . -v --config-settings=cmake.build-type="Release"  --config-settings=build-dir="cmake-build-release"
```
```

[↑ Back to docs](README_md_docs.md)

### `directory`

```
# run pysdk test
Run a local infinity test in project root directory
```shell
```

[↑ Back to docs](README_md_docs.md)

### `disable`

```
```
Note: When running with the debug version infinity_embedded-sdk, you may find some memory leaks caused by arrow. You can use `ASAN_OPTIONS=detect_...
```

[↑ Back to docs](README_md_docs.md)

### `drop_table`

```
db = infinity_obj.get_database("default_db")
db.drop_table("my_table", ConflictType.Ignore)
table = db.create_table("my_table", {"num": {"type": "inte...
```

[↑ Back to docs](README_md_docs.md)


## E

### `Error`

```
db.drop_table("my_table", ConflictType.Ignore)
table = db.create_table("my_table", {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"...
```

[↑ Back to docs](README_md_docs.md)

### `embedded`

```
```
Build the release version of infinity-embedded-sdk in the target location `cmake-build-release`
```shell
```

[↑ Back to docs](README_md_docs.md)

### `environment`

```
```
Note: If you run with the release version and turn jemalloc compile flag on, you must set environment variable, for example
```shell
```

[↑ Back to docs](README_md_docs.md)

### `example`

```
```
Note: If you run with the release version and turn jemalloc compile flag on, you must set environment variable, for example
```shell
```

[↑ Back to docs](README_md_docs.md)


## F

### `For`

```

# For developer
```shell
```

[↑ Back to docs](README_md_docs.md)

### `field`

```

- Update "version" field of [project] chapter and client_version field of ConnectRequest message.
- build new python SDK
```

[↑ Back to docs](README_md_docs.md)

### `find`

```
```shell
LD_PRELOAD=$(find $(clang-18 -print-resource-dir) -name "libclang_rt.asan-x86_64.so") python3 example/simple_example.py
```
```

[↑ Back to docs](README_md_docs.md)

### `flag`

```
```
Note: If you run with the release version and turn jemalloc compile flag on, you must set environment variable, for example
```shell
```

[↑ Back to docs](README_md_docs.md)

### `float`

```
db.drop_table("my_table", ConflictType.Ignore)
table = db.create_table("my_table", {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"...
```

[↑ Back to docs](README_md_docs.md)

### `for`

```

Please see [releases.yml](https://github.com/infiniflow/infinity/blob/main/.github/workflows/release.yml) for details.

```

[↑ Back to docs](README_md_docs.md)

### `from`

```
import infinity
from infinity.common import LOCAL_HOST
from infinity.common import ConflictType
```

[↑ Back to docs](README_md_docs.md)


## G

### `get_database`

```
infinity_obj = infinity.connect(LOCAL_HOST)
db = infinity_obj.get_database("default_db")
db.drop_table("my_table", ConflictType.Ignore)
```

[↑ Back to docs](README_md_docs.md)

### `github`

```

Please see [releases.yml](https://github.com/infiniflow/infinity/blob/main/.github/workflows/release.yml) for details.

```

[↑ Back to docs](README_md_docs.md)

### `grep`

```
```shell
LD_PRELOAD=$(ldconfig -p | grep 'libjemalloc.so ' | awk '{print $4}') python3 example/simple_example.py
```
```

[↑ Back to docs](README_md_docs.md)

### `growth`

```
table.insert([{"num": 2, "body": "publisher=US National Office for Harmful Algal Blooms", "vec": [4.0] * 5}])
table.insert([{"num": 3, "body": "in the...
```

[↑ Back to docs](README_md_docs.md)


## H

### `Harmful`

```
table.insert([{"num": 1, "body": "undesirable, unnecessary, and harmful", "vec": [1.0] * 5}])
table.insert([{"num": 2, "body": "publisher=US National ...
```

[↑ Back to docs](README_md_docs.md)

### `harmful`

```
table = db.create_table("my_table", {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"type": "vector,5,float"}}, ConflictType.Error)
...
```

[↑ Back to docs](README_md_docs.md)

### `https`

```

Please see [releases.yml](https://github.com/infiniflow/infinity/blob/main/.github/workflows/release.yml) for details.

```

[↑ Back to docs](README_md_docs.md)


## I

### `Ignore`

```
db = infinity_obj.get_database("default_db")
db.drop_table("my_table", ConflictType.Ignore)
table = db.create_table("my_table", {"num": {"type": "inte...
```

[↑ Back to docs](README_md_docs.md)

### `import`

```
```python
import infinity
from infinity.common import LOCAL_HOST
```

[↑ Back to docs](README_md_docs.md)

### `infiniflow`

```

Please see [releases.yml](https://github.com/infiniflow/infinity/blob/main/.github/workflows/release.yml) for details.

```

[↑ Back to docs](README_md_docs.md)

### `infinity`

```
# python-infinity

```

[↑ Back to docs](README_md_docs.md)

### `infinity_embedded`

```
```
Note: When running with the debug version infinity_embedded-sdk, you may find some memory leaks caused by arrow. You can use `ASAN_OPTIONS=detect_...
```

[↑ Back to docs](README_md_docs.md)

### `infinity_obj`

```

infinity_obj = infinity.connect(LOCAL_HOST)
db = infinity_obj.get_database("default_db")
```

[↑ Back to docs](README_md_docs.md)

### `infinity_sdk`

```
```shell
pip install ./python/infinity_sdk 
```
```

[↑ Back to docs](README_md_docs.md)

### `insert`

```
table = db.create_table("my_table", {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"type": "vector,5,float"}}, ConflictType.Error)
...
```

[↑ Back to docs](README_md_docs.md)

### `install`

```
- upload to pypi.org
- install new python SDK

```

[↑ Back to docs](README_md_docs.md)

### `integer`

```
db.drop_table("my_table", ConflictType.Ignore)
table = db.create_table("my_table", {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"...
```

[↑ Back to docs](README_md_docs.md)


## J

### `jemalloc`

```
```
Note: If you run with the release version and turn jemalloc compile flag on, you must set environment variable, for example
```shell
```

[↑ Back to docs](README_md_docs.md)


## L

### `LD_PRELOAD`

```
```shell
LD_PRELOAD=$(ldconfig -p | grep 'libjemalloc.so ' | awk '{print $4}') python3 example/simple_example.py
```
```

[↑ Back to docs](README_md_docs.md)

### `LOCAL_HOST`

```
import infinity
from infinity.common import LOCAL_HOST
from infinity.common import ConflictType
```

[↑ Back to docs](README_md_docs.md)

### `ldconfig`

```
```shell
LD_PRELOAD=$(ldconfig -p | grep 'libjemalloc.so ' | awk '{print $4}') python3 example/simple_example.py
```
```

[↑ Back to docs](README_md_docs.md)

### `leak`

```
```
Note: When running with the debug version infinity_embedded-sdk, you may find some memory leaks caused by arrow. You can use `ASAN_OPTIONS=detect_...
```

[↑ Back to docs](README_md_docs.md)

### `leaks`

```
```
Note: When running with the debug version infinity_embedded-sdk, you may find some memory leaks caused by arrow. You can use `ASAN_OPTIONS=detect_...
```

[↑ Back to docs](README_md_docs.md)

### `libasan`

```
```
Note: If you run with the debug version, you must set the **libasan** environment variable, for example
```shell
```

[↑ Back to docs](README_md_docs.md)

### `libclang_rt`

```
```shell
LD_PRELOAD=$(find $(clang-18 -print-resource-dir) -name "libclang_rt.asan-x86_64.so") python3 example/simple_example.py
```
```

[↑ Back to docs](README_md_docs.md)

### `libjemalloc`

```
```shell
LD_PRELOAD=$(ldconfig -p | grep 'libjemalloc.so ' | awk '{print $4}') python3 example/simple_example.py
```
```

[↑ Back to docs](README_md_docs.md)

### `local`

```
# run pysdk test
Run a local infinity test in project root directory
```shell
```

[↑ Back to docs](README_md_docs.md)

### `location`

```
```
Build the release version of infinity-embedded-sdk in the target location `cmake-build-release`
```shell
```

[↑ Back to docs](README_md_docs.md)


## M

### `main`

```

Please see [releases.yml](https://github.com/infiniflow/infinity/blob/main/.github/workflows/release.yml) for details.

```

[↑ Back to docs](README_md_docs.md)

### `match_dense`

```

res = table.output(["*"]).match_dense("vec", [3.0] * 5, "float", "ip", 2).to_pl()
print(res)
```

[↑ Back to docs](README_md_docs.md)

### `may`

```
```
Note: When running with the debug version infinity_embedded-sdk, you may find some memory leaks caused by arrow. You can use `ASAN_OPTIONS=detect_...
```

[↑ Back to docs](README_md_docs.md)

### `memory`

```
```
Note: When running with the debug version infinity_embedded-sdk, you may find some memory leaks caused by arrow. You can use `ASAN_OPTIONS=detect_...
```

[↑ Back to docs](README_md_docs.md)

### `message`

```

- Update "version" field of [project] chapter and client_version field of ConnectRequest message.
- build new python SDK
```

[↑ Back to docs](README_md_docs.md)

### `must`

```
```
Note: If you run with the release version and turn jemalloc compile flag on, you must set environment variable, for example
```shell
```

[↑ Back to docs](README_md_docs.md)

### `my_table`

```
db = infinity_obj.get_database("default_db")
db.drop_table("my_table", ConflictType.Ignore)
table = db.create_table("my_table", {"num": {"type": "inte...
```

[↑ Back to docs](README_md_docs.md)


## N

### `National`

```
table.insert([{"num": 1, "body": "undesirable, unnecessary, and harmful", "vec": [1.0] * 5}])
table.insert([{"num": 2, "body": "publisher=US National ...
```

[↑ Back to docs](README_md_docs.md)

### `Note`

```
```
Note: If you run with the release version and turn jemalloc compile flag on, you must set environment variable, for example
```shell
```

[↑ Back to docs](README_md_docs.md)

### `name`

```
```shell
LD_PRELOAD=$(find $(clang-18 -print-resource-dir) -name "libclang_rt.asan-x86_64.so") python3 example/simple_example.py
```
```

[↑ Back to docs](README_md_docs.md)

### `new`

```
- Update "version" field of [project] chapter and client_version field of ConnectRequest message.
- build new python SDK
- upload to pypi.org
```

[↑ Back to docs](README_md_docs.md)

### `num`

```
db.drop_table("my_table", ConflictType.Ignore)
table = db.create_table("my_table", {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"...
```

[↑ Back to docs](README_md_docs.md)


## O

### `Office`

```
table.insert([{"num": 1, "body": "undesirable, unnecessary, and harmful", "vec": [1.0] * 5}])
table.insert([{"num": 2, "body": "publisher=US National ...
```

[↑ Back to docs](README_md_docs.md)

### `org`

```
- build new python SDK
- upload to pypi.org
- install new python SDK
```

[↑ Back to docs](README_md_docs.md)

### `output`

```

res = table.output(["*"]).match_dense("vec", [3.0] * 5, "float", "ip", 2).to_pl()
print(res)
```

[↑ Back to docs](README_md_docs.md)


## P

### `Please`

```

Please see [releases.yml](https://github.com/infiniflow/infinity/blob/main/.github/workflows/release.yml) for details.

```

[↑ Back to docs](README_md_docs.md)

### `pip`

```
```shell
pip install -e .
```
```

[↑ Back to docs](README_md_docs.md)

### `plants`

```
table.insert([{"num": 2, "body": "publisher=US National Office for Harmful Algal Blooms", "vec": [4.0] * 5}])
table.insert([{"num": 3, "body": "in the...
```

[↑ Back to docs](README_md_docs.md)

### `print`

```
res = table.output(["*"]).match_dense("vec", [3.0] * 5, "float", "ip", 2).to_pl()
print(res)

```

[↑ Back to docs](README_md_docs.md)

### `project`

```

- Update "version" field of [project] chapter and client_version field of ConnectRequest message.
- build new python SDK
```

[↑ Back to docs](README_md_docs.md)

### `publisher`

```
table.insert([{"num": 1, "body": "undesirable, unnecessary, and harmful", "vec": [1.0] * 5}])
table.insert([{"num": 2, "body": "publisher=US National ...
```

[↑ Back to docs](README_md_docs.md)

### `pypi`

```
- build new python SDK
- upload to pypi.org
- install new python SDK
```

[↑ Back to docs](README_md_docs.md)

### `pysdk`

```

# run pysdk test
Run a local infinity test in project root directory
```

[↑ Back to docs](README_md_docs.md)

### `pytest`

```
```shell
pytest --local-infinity python/test/cases/test_basic.py::TestInfinity::test_basic
```
```

[↑ Back to docs](README_md_docs.md)

### `python`

```
# python-infinity

```

[↑ Back to docs](README_md_docs.md)

### `python3`

```
```shell
LD_PRELOAD=$(ldconfig -p | grep 'libjemalloc.so ' | awk '{print $4}') python3 example/simple_example.py
```
```

[↑ Back to docs](README_md_docs.md)


## R

### `Release`

```
```shell
pip install . -v --config-settings=cmake.build-type="Release"  --config-settings=build-dir="cmake-build-release"
```
```

[↑ Back to docs](README_md_docs.md)

### `Run`

```
# run pysdk test
Run a local infinity test in project root directory
```shell
```

[↑ Back to docs](README_md_docs.md)

### `release`

```

Please see [releases.yml](https://github.com/infiniflow/infinity/blob/main/.github/workflows/release.yml) for details.

```

[↑ Back to docs](README_md_docs.md)

### `releases`

```

Please see [releases.yml](https://github.com/infiniflow/infinity/blob/main/.github/workflows/release.yml) for details.

```

[↑ Back to docs](README_md_docs.md)

### `remote`

```
```
Run a remote infinity test in project root directory
```shell
```

[↑ Back to docs](README_md_docs.md)

### `res`

```

res = table.output(["*"]).match_dense("vec", [3.0] * 5, "float", "ip", 2).to_pl()
print(res)
```

[↑ Back to docs](README_md_docs.md)

### `resource`

```
```shell
LD_PRELOAD=$(find $(clang-18 -print-resource-dir) -name "libclang_rt.asan-x86_64.so") python3 example/simple_example.py
```
```

[↑ Back to docs](README_md_docs.md)

### `root`

```
# run pysdk test
Run a local infinity test in project root directory
```shell
```

[↑ Back to docs](README_md_docs.md)

### `run`

```
```
Note: If you run with the release version and turn jemalloc compile flag on, you must set environment variable, for example
```shell
```

[↑ Back to docs](README_md_docs.md)

### `running`

```
```
Note: When running with the debug version infinity_embedded-sdk, you may find some memory leaks caused by arrow. You can use `ASAN_OPTIONS=detect_...
```

[↑ Back to docs](README_md_docs.md)


## S

### `SDK`

```
- Update "version" field of [project] chapter and client_version field of ConnectRequest message.
- build new python SDK
- upload to pypi.org
```

[↑ Back to docs](README_md_docs.md)

### `sdk`

```
```
Build infinity-sdk 
```shell
```

[↑ Back to docs](README_md_docs.md)

### `see`

```

Please see [releases.yml](https://github.com/infiniflow/infinity/blob/main/.github/workflows/release.yml) for details.

```

[↑ Back to docs](README_md_docs.md)

### `set`

```
```shell
pip install . -v --config-settings=cmake.build-type="Release"  --config-settings=build-dir="cmake-build-release"
```
```

[↑ Back to docs](README_md_docs.md)

### `settings`

```
```shell
pip install . -v --config-settings=cmake.build-type="Release"  --config-settings=build-dir="cmake-build-release"
```
```

[↑ Back to docs](README_md_docs.md)

### `shell`

```
# For developer
```shell
pip install -e .
```

[↑ Back to docs](README_md_docs.md)

### `simple_example`

```
```shell
LD_PRELOAD=$(ldconfig -p | grep 'libjemalloc.so ' | awk '{print $4}') python3 example/simple_example.py
```
```

[↑ Back to docs](README_md_docs.md)

### `some`

```
```
Note: When running with the debug version infinity_embedded-sdk, you may find some memory leaks caused by arrow. You can use `ASAN_OPTIONS=detect_...
```

[↑ Back to docs](README_md_docs.md)


## T

### `TestInfinity`

```
```shell
pytest --local-infinity python/test/cases/test_basic.py::TestInfinity::test_basic
```
```

[↑ Back to docs](README_md_docs.md)

### `table`

```
db = infinity_obj.get_database("default_db")
db.drop_table("my_table", ConflictType.Ignore)
table = db.create_table("my_table", {"num": {"type": "inte...
```

[↑ Back to docs](README_md_docs.md)

### `target`

```
```
Build the release version of infinity-embedded-sdk in the target location `cmake-build-release`
```shell
```

[↑ Back to docs](README_md_docs.md)

### `test`

```

# run pysdk test
Run a local infinity test in project root directory
```

[↑ Back to docs](README_md_docs.md)

### `test_basic`

```
```shell
pytest --local-infinity python/test/cases/test_basic.py::TestInfinity::test_basic
```
```

[↑ Back to docs](README_md_docs.md)

### `the`

```
table.insert([{"num": 2, "body": "publisher=US National Office for Harmful Algal Blooms", "vec": [4.0] * 5}])
table.insert([{"num": 3, "body": "in the...
```

[↑ Back to docs](README_md_docs.md)

### `to_pl`

```

res = table.output(["*"]).match_dense("vec", [3.0] * 5, "float", "ip", 2).to_pl()
print(res)
```

[↑ Back to docs](README_md_docs.md)

### `turn`

```
```
Note: If you run with the release version and turn jemalloc compile flag on, you must set environment variable, for example
```shell
```

[↑ Back to docs](README_md_docs.md)

### `type`

```
db.drop_table("my_table", ConflictType.Ignore)
table = db.create_table("my_table", {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"...
```

[↑ Back to docs](README_md_docs.md)


## U

### `Update`

```

- Update "version" field of [project] chapter and client_version field of ConnectRequest message.
- build new python SDK
```

[↑ Back to docs](README_md_docs.md)

### `undesirable`

```
table = db.create_table("my_table", {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"type": "vector,5,float"}}, ConflictType.Error)
...
```

[↑ Back to docs](README_md_docs.md)

### `unnecessary`

```
table = db.create_table("my_table", {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"type": "vector,5,float"}}, ConflictType.Error)
...
```

[↑ Back to docs](README_md_docs.md)

### `update`

```

# update python client

```

[↑ Back to docs](README_md_docs.md)

### `upload`

```
- build new python SDK
- upload to pypi.org
- install new python SDK
```

[↑ Back to docs](README_md_docs.md)

### `use`

```
```
Note: When running with the debug version infinity_embedded-sdk, you may find some memory leaks caused by arrow. You can use `ASAN_OPTIONS=detect_...
```

[↑ Back to docs](README_md_docs.md)

### `using`

```

# using

```

[↑ Back to docs](README_md_docs.md)


## V

### `varchar`

```
db.drop_table("my_table", ConflictType.Ignore)
table = db.create_table("my_table", {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"...
```

[↑ Back to docs](README_md_docs.md)

### `variable`

```
```
Note: If you run with the release version and turn jemalloc compile flag on, you must set environment variable, for example
```shell
```

[↑ Back to docs](README_md_docs.md)

### `vec`

```
db.drop_table("my_table", ConflictType.Ignore)
table = db.create_table("my_table", {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"...
```

[↑ Back to docs](README_md_docs.md)

### `vector`

```
db.drop_table("my_table", ConflictType.Ignore)
table = db.create_table("my_table", {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"...
```

[↑ Back to docs](README_md_docs.md)

### `version`

```

- Update "version" field of [project] chapter and client_version field of ConnectRequest message.
- build new python SDK
```

[↑ Back to docs](README_md_docs.md)


## W

### `When`

```
```
Note: When running with the debug version infinity_embedded-sdk, you may find some memory leaks caused by arrow. You can use `ASAN_OPTIONS=detect_...
```

[↑ Back to docs](README_md_docs.md)

### `with`

```
```
Note: If you run with the release version and turn jemalloc compile flag on, you must set environment variable, for example
```shell
```

[↑ Back to docs](README_md_docs.md)

### `workflows`

```

Please see [releases.yml](https://github.com/infiniflow/infinity/blob/main/.github/workflows/release.yml) for details.

```

[↑ Back to docs](README_md_docs.md)


## X

### `x86_64`

```
```shell
LD_PRELOAD=$(find $(clang-18 -print-resource-dir) -name "libclang_rt.asan-x86_64.so") python3 example/simple_example.py
```
```

[↑ Back to docs](README_md_docs.md)


## Y

### `You`

```
```
Note: When running with the debug version infinity_embedded-sdk, you may find some memory leaks caused by arrow. You can use `ASAN_OPTIONS=detect_...
```

[↑ Back to docs](README_md_docs.md)

### `yml`

```

Please see [releases.yml](https://github.com/infiniflow/infinity/blob/main/.github/workflows/release.yml) for details.

```

[↑ Back to docs](README_md_docs.md)

### `you`

```
```
Note: If you run with the release version and turn jemalloc compile flag on, you must set environment variable, for example
```shell
```

[↑ Back to docs](README_md_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
