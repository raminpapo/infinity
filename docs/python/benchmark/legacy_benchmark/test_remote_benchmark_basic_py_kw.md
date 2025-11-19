# Keywords Index: test_remote_benchmark_basic.py

**Source:** `python/benchmark/legacy_benchmark/test_remote_benchmark_basic.py`
**Total Keywords:** 196

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `All`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `AsyncThrift`

```
        thread_pool_thrift = ("Thread Pool Thrift", ip, 23817)
        async_thrift = ("AsyncThrift", ip, 23817)
        num_threads = 1
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `all`

```
        print(f"Exception: {e}")
    finally:
        infinity_obj.disconnect()
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `append`

```
            j, num_iterations, some_function, ip, port))
        threads.append(thread)
        thread.start()
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `args`

```
    @functools.wraps(func)
    def wrapped_func(*args, **kwargs):
        try:
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `async_thrift`

```
        thread_pool_thrift = ("Thread Pool Thrift", ip, 23817)
        async_thrift = ("AsyncThrift", ip, 23817)
        num_threads = 1
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `average_latency`

```
    results = pd.DataFrame(
        columns=['rpc name', 'function', 'qps', 'elapsed_time', 'average_latency', 'num_threads',
                 'num_ti...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `avg_latency`

```
            qps = num_times / elapsed_time  # queries per second
            avg_latency = (elapsed_time / num_times) * 1000  # in ms

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `Calculate`

```
def measure_time_internal(num_threads, num_times, some_function, ip=None, port=None):
    # Calculate how many iterations each thread should do
    nu...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `Copyright`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `class`

```

class TestBenchmark:

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `columns`

```
    results = pd.DataFrame(
        columns=['rpc name', 'function', 'qps', 'elapsed_time', 'average_latency', 'num_threads',
                 'num_ti...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `concat`

```

        df = pd.concat([db_df, tbl_df])
        print(df)
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `connect`

```
def worker_thread(thread_id, num_iterations, some_function, ip='127.0.0.1', port=9090):
    infinity_obj = infinity.connect(NetworkAddress(ip, port))
...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `constraints`

```
                f"table_{port}_{thread_id}_{num_iteration}",
                {"c1": {"type": "int", "constraints": ["primary key"]}, "c2": {"type": "f...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `create_database`

```
        @trace_unhandled_exceptions
        def create_database(infinity_obj, port, thread_id, num_iteration):
            res = infinity_obj.create_d...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `create_index`

```
        @trace_unhandled_exceptions
        def create_index(infinity_obj, port, thread_id, num_iteration):
            res = (infinity_obj
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `create_table`

```
        @trace_unhandled_exceptions
        def create_table(infinity_obj, port, thread_id, num_iteration):
            res = infinity_obj.get_databas...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## D

### `DataFrame`

```

def execute(some_functions: list, protocols: list, num_threads, num_times) -> pd.DataFrame:
    results = pd.DataFrame(
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `database_functions`

```

        database_functions = [create_database]

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `datetime`

```
import traceback
from datetime import datetime

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `db_df`

```

        db_df = execute(database_functions, protocols,
                        num_threads, num_times)
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `db_obj`

```
        def get_database(infinity_obj, port, thread_id, num_iteration):
            db_obj = infinity_obj.get_database(f"default_db")
            if d...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `def`

```

def trace_unhandled_exceptions(func):
    @functools.wraps(func)
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `default_db`

```
        def get_database(infinity_obj, port, thread_id, num_iteration):
            db_obj = infinity_obj.get_database(f"default_db")
            if d...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `disconnect`

```
    finally:
        infinity_obj.disconnect()

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `display`

```

    pd.set_option('display.max_columns', None)
    pd.set_option('display.width', None)
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `drop_database`

```
        @trace_unhandled_exceptions
        def drop_database(infinity_obj, port, thread_id, num_iteration):
            res = infinity_obj.drop_datab...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `drop_index`

```
        @trace_unhandled_exceptions
        def drop_index(infinity_obj, port, thread_id, num_iteration):
            res = (infinity_obj
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `drop_table`

```
        @trace_unhandled_exceptions
        def drop_table(infinity_obj, port, thread_id, num_iteration):
            res = (infinity_obj
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## E

### `ErrorCode`

```
from infinity import NetworkAddress
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `Exception`

```
        except:
            print('Exception in ' + func.__name__)
            traceback.print_exc()
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `each`

```
def measure_time_internal(num_threads, num_times, some_function, ip=None, port=None):
    # Calculate how many iterations each thread should do
    nu...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `elapsed_time`

```

    elapsed_time = end_time - start_time
    return elapsed_time
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `end_time`

```
        num_threads, num_iterations, some_function, ip, port)
    end_time = time.perf_counter()

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `error_code`

```
                f"my_database_{port}_{thread_id}_{num_iteration}")
            if res.error_code != ErrorCode.OK:
                raise Exception(f"cr...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `error_msg`

```
            if res.error_code != ErrorCode.OK:
                raise Exception(f"create_database failed: {res.error_msg}")

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `errors`

```
from infinity import NetworkAddress
from infinity.errors import ErrorCode

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `execute`

```

def execute(some_functions: list, protocols: list, num_threads, num_times) -> pd.DataFrame:
    results = pd.DataFrame(
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## F

### `failed`

```
            if res.error_code != ErrorCode.OK:
                raise Exception(f"create_database failed: {res.error_msg}")

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `filter`

```
                   .output(["*"])
                   .filter("c1 > 1").to_df())
            if res is None:
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `finally`

```
        print(f"Exception: {e}")
    finally:
        infinity_obj.disconnect()
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `finish`

```

    # Wait for all threads to finish
    for thread in threads:
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `float`

```
                f"table_{port}_{thread_id}_{num_iteration}",
                {"c1": {"type": "int", "constraints": ["primary key"]}, "c2": {"type": "f...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `from`

```
import traceback
from datetime import datetime

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `func`

```
# limitations under the License.
import functools
import threading
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `function`

```

def worker_thread(thread_id, num_iterations, some_function, ip='127.0.0.1', port=9090):
    infinity_obj = infinity.connect(NetworkAddress(ip, port))
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `functools`

```
# limitations under the License.
import functools
import threading
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## G

### `get_database`

```
        @trace_unhandled_exceptions
        def get_database(infinity_obj, port, thread_id, num_iteration):
            db_obj = infinity_obj.get_data...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `get_table`

```
                   .get_database(f"default_db")
                   .get_table(f"table_{port}_{thread_id}_{num_iteration}")
                   .insert(...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## H

### `how`

```
def measure_time_internal(num_threads, num_times, some_function, ip=None, port=None):
    # Calculate how many iterations each thread should do
    nu...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## I

### `IVF_FLAT`

```
                   .get_table(f"table_{port}_{thread_id}_{num_iteration}")
                   .create_index("my_index", ["c1"], "IVF_FLAT", None))
   ...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `Inc`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `idx_df`

```
        # index_functions = []
        # idx_df = execute(index_functions, protocols, num_threads, num_times)

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `import`

```
# limitations under the License.
import functools
import threading
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `index_functions`

```

        # index_functions = []
        # idx_df = execute(index_functions, protocols, num_threads, num_times)
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `infinity`

```

import infinity
from infinity import NetworkAddress
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `infinity_obj`

```
def worker_thread(thread_id, num_iterations, some_function, ip='127.0.0.1', port=9090):
    infinity_obj = infinity.connect(NetworkAddress(ip, port))
...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `insert`

```
        @trace_unhandled_exceptions
        def insert_table(infinity_obj, port, thread_id, num_iteration):
            res = (infinity_obj
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `insert_table`

```
        @trace_unhandled_exceptions
        def insert_table(infinity_obj, port, thread_id, num_iteration):
            res = (infinity_obj
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `int`

```
        except:
            print('Exception in ' + func.__name__)
            traceback.print_exc()
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `iterations`

```

def worker_thread(thread_id, num_iterations, some_function, ip='127.0.0.1', port=9090):
    infinity_obj = infinity.connect(NetworkAddress(ip, port))
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## J

### `join`

```
    for thread in threads:
        thread.join()

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `key`

```
                f"table_{port}_{thread_id}_{num_iteration}",
                {"c1": {"type": "int", "constraints": ["primary key"]}, "c2": {"type": "f...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `kwargs`

```
    @functools.wraps(func)
    def wrapped_func(*args, **kwargs):
        try:
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `len`

```

            results.loc[len(results)] = [protocol,
                                         some_function.__name__,
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.
import functools
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `list`

```

def execute(some_functions: list, protocols: list, num_threads, num_times) -> pd.DataFrame:
    results = pd.DataFrame(
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `list_databases`

```
        @trace_unhandled_exceptions
        def list_databases(infinity_obj, port, thread_id, num_iteration):
            res = infinity_obj.list_data...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `list_tables`

```
        @trace_unhandled_exceptions
        def list_tables(infinity_obj, port, thread_id, num_iteration):
            (infinity_obj
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `loc`

```

            results.loc[len(results)] = [protocol,
                                         some_function.__name__,
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## M

### `many`

```
def measure_time_internal(num_threads, num_times, some_function, ip=None, port=None):
    # Calculate how many iterations each thread should do
    nu...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `max_columns`

```

    pd.set_option('display.max_columns', None)
    pd.set_option('display.width', None)
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `measure_time_internal`

```

def measure_time_internal(num_threads, num_times, some_function, ip=None, port=None):
    # Calculate how many iterations each thread should do
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `my_database_`

```
            res = infinity_obj.create_database(
                f"my_database_{port}_{thread_id}_{num_iteration}")
            if res.error_code != Er...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `my_index`

```
                   .get_table(f"table_{port}_{thread_id}_{num_iteration}")
                   .create_index("my_index", ["c1"], "IVF_FLAT", None))
   ...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## N

### `NetworkAddress`

```
import infinity
from infinity import NetworkAddress
from infinity.errors import ErrorCode
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `None`

```

def worker_internal_connection(num_threads, num_iterations, some_function, ip=None, port=None):
    threads = []
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `name`

```
        except:
            print('Exception in ' + func.__name__)
            traceback.print_exc()
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `now`

```
        print(df)
        df.to_excel(f"{datetime.now()}_benchmark.xlsx")

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `num_iteration`

```

def worker_thread(thread_id, num_iterations, some_function, ip='127.0.0.1', port=9090):
    infinity_obj = infinity.connect(NetworkAddress(ip, port))
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `num_iterations`

```

def worker_thread(thread_id, num_iterations, some_function, ip='127.0.0.1', port=9090):
    infinity_obj = infinity.connect(NetworkAddress(ip, port))
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `num_threads`

```

def worker_internal_connection(num_threads, num_iterations, some_function, ip=None, port=None):
    threads = []
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `num_times`

```

def measure_time_internal(num_threads, num_times, some_function, ip=None, port=None):
    # Calculate how many iterations each thread should do
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## O

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `output`

```
                   .query_builder()
                   .output(["*"])
                   .filter("c1 > 1").to_df())
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## P

### `Pool`

```
        thrift = ("Thrift", ip, 23817)
        thread_pool_thrift = ("Thread Pool Thrift", ip, 23817)
        async_thrift = ("AsyncThrift", ip, 23817...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `pandas`

```

import pandas as pd

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `per`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `perf_counter`

```

    start_time = time.perf_counter()
    worker_internal_connection(
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `port`

```
# limitations under the License.
import functools
import threading
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `primary`

```
                f"table_{port}_{thread_id}_{num_iteration}",
                {"c1": {"type": "int", "constraints": ["primary key"]}, "c2": {"type": "f...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `print`

```
        except:
            print('Exception in ' + func.__name__)
            traceback.print_exc()
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `print_exc`

```
            print('Exception in ' + func.__name__)
            traceback.print_exc()

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `protocol`

```

def execute(some_functions: list, protocols: list, num_threads, num_times) -> pd.DataFrame:
    results = pd.DataFrame(
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `protocols`

```

def execute(some_functions: list, protocols: list, num_threads, num_times) -> pd.DataFrame:
    results = pd.DataFrame(
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## Q

### `qps`

```
    results = pd.DataFrame(
        columns=['rpc name', 'function', 'qps', 'elapsed_time', 'average_latency', 'num_threads',
                 'num_ti...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `queries`

```
                num_threads, num_times, some_function, ip, port)
            qps = num_times / elapsed_time  # queries per second
            avg_late...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `query_builder`

```
                   .get_table(f"table_{port}_{thread_id}_{num_iteration}")
                   .query_builder()
                   .output(["*"])
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## R

### `raise`

```
            if res.error_code != ErrorCode.OK:
                raise Exception(f"create_database failed: {res.error_msg}")

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `range`

```
    try:
        for j in range(num_iterations):
            some_function(infinity_obj, port, thread_id, j)
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `res`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `reserved`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `results`

```
def execute(some_functions: list, protocols: list, num_threads, num_times) -> pd.DataFrame:
    results = pd.DataFrame(
        columns=['rpc name', '...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `return`

```

    return wrapped_func

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `rights`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `rpc`

```
    results = pd.DataFrame(
        columns=['rpc name', 'function', 'qps', 'elapsed_time', 'average_latency', 'num_threads',
                 'num_ti...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## S

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `second`

```
                num_threads, num_times, some_function, ip, port)
            qps = num_times / elapsed_time  # queries per second
            avg_late...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `select_table`

```
        @trace_unhandled_exceptions
        def select_table(infinity_obj, port, thread_id, num_iteration):
            res = (infinity_obj
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `self`

```

    def test_measure_time(self):
        @trace_unhandled_exceptions
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `set_option`

```

    pd.set_option('display.max_columns', None)
    pd.set_option('display.width', None)
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `should`

```
def measure_time_internal(num_threads, num_times, some_function, ip=None, port=None):
    # Calculate how many iterations each thread should do
    nu...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `some_function`

```

def worker_thread(thread_id, num_iterations, some_function, ip='127.0.0.1', port=9090):
    infinity_obj = infinity.connect(NetworkAddress(ip, port))
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `some_functions`

```

def execute(some_functions: list, protocols: list, num_threads, num_times) -> pd.DataFrame:
    results = pd.DataFrame(
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `start`

```
        threads.append(thread)
        thread.start()

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `start_time`

```

    start_time = time.perf_counter()
    worker_internal_connection(
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## T

### `TestBenchmark`

```

class TestBenchmark:

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `Thread`

```
    for j in range(num_threads):
        thread = threading.Thread(target=worker_thread, args=(
            j, num_iterations, some_function, ip, port...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `Thrift`

```
        ip: str = '127.0.0.1'
        thrift = ("Thrift", ip, 23817)
        thread_pool_thrift = ("Thread Pool Thrift", ip, 23817)
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `table_`

```
            res = infinity_obj.get_database(f"default_db").create_table(
                f"table_{port}_{thread_id}_{num_iteration}",
                ...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `table_functions`

```

        table_functions = []
        tbl_df = execute(table_functions, protocols,
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `target`

```
    for j in range(num_threads):
        thread = threading.Thread(target=worker_thread, args=(
            j, num_iterations, some_function, ip, port...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `tbl_df`

```
        table_functions = []
        tbl_df = execute(table_functions, protocols,
                         num_threads, num_times)
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `test_measure_time`

```

    def test_measure_time(self):
        @trace_unhandled_exceptions
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `thread`

```
import functools
import threading
import time
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `thread_id`

```

def worker_thread(thread_id, num_iterations, some_function, ip='127.0.0.1', port=9090):
    infinity_obj = infinity.connect(NetworkAddress(ip, port))
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `thread_pool_thrift`

```
        thrift = ("Thrift", ip, 23817)
        thread_pool_thrift = ("Thread Pool Thrift", ip, 23817)
        async_thrift = ("AsyncThrift", ip, 23817...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `threading`

```
import functools
import threading
import time
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `threads`

```

def worker_internal_connection(num_threads, num_iterations, some_function, ip=None, port=None):
    threads = []
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `thrift`

```
        ip: str = '127.0.0.1'
        thrift = ("Thrift", ip, 23817)
        thread_pool_thrift = ("Thread Pool Thrift", ip, 23817)
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `time`

```
import threading
import time
import traceback
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `to_df`

```
                   .output(["*"])
                   .filter("c1 > 1").to_df())
            if res is None:
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `to_excel`

```
        print(df)
        df.to_excel(f"{datetime.now()}_benchmark.xlsx")

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `trace_unhandled_exceptions`

```

def trace_unhandled_exceptions(func):
    @functools.wraps(func)
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `traceback`

```
import time
import traceback
from datetime import datetime
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `try`

```
    def wrapped_func(*args, **kwargs):
        try:
            func(*args, **kwargs)
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `tune`

```
        ############################################
        # Using the tune

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `type`

```
                f"table_{port}_{thread_id}_{num_iteration}",
                {"c1": {"type": "int", "constraints": ["primary key"]}, "c2": {"type": "f...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `Using`

```
        ############################################
        # Using the tune

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## V

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `Wait`

```

    # Wait for all threads to finish
    for thread in threads:
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `width`

```
    pd.set_option('display.max_columns', None)
    pd.set_option('display.width', None)
    return results
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `worker_internal_connection`

```

def worker_internal_connection(num_threads, num_iterations, some_function, ip=None, port=None):
    threads = []
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `worker_thread`

```

def worker_thread(thread_id, num_iterations, some_function, ip='127.0.0.1', port=9090):
    infinity_obj = infinity.connect(NetworkAddress(ip, port))
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `wrapped_func`

```
    @functools.wraps(func)
    def wrapped_func(*args, **kwargs):
        try:
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `wraps`

```
def trace_unhandled_exceptions(func):
    @functools.wraps(func)
    def wrapped_func(*args, **kwargs):
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## X

### `xlsx`

```
        print(df)
        df.to_excel(f"{datetime.now()}_benchmark.xlsx")

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


## _

### `_benchmark`

```
        print(df)
        df.to_excel(f"{datetime.now()}_benchmark.xlsx")

```

[↑ Back to docs](test_remote_benchmark_basic_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
