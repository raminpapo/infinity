# Keywords Index: base_client.py

**Source:** `python/benchmark/clients/base_client.py`
**Total Keywords:** 297

---


## A

### `Any`

```
from abc import abstractmethod
from typing import Any
import subprocess
```

[↑ Back to docs](base_client_py_docs.md)

### `Ask`

```
        """
        #Ask for downloading data in taeget path
        print(f"Dataset doesn't exist: {target_path},\n"
```

[↑ Back to docs](base_client_py_docs.md)

### `abc`

```
import sys
from abc import abstractmethod
from typing import Any
```

[↑ Back to docs](base_client_py_docs.md)

### `abstractmethod`

```
import sys
from abc import abstractmethod
from typing import Any
```

[↑ Back to docs](base_client_py_docs.md)

### `active_workers`

```
        self.mt_done_queries = 0
        self.mt_active_workers = 0
        self.mt_results = []
```

[↑ Back to docs](base_client_py_docs.md)

### `address`

```
    Base class for all clients(Qdrant, ES, infinity).
    mode is a string that corresponds to a JSON file's address in the configurations.
    Each c...
```

[↑ Back to docs](base_client_py_docs.md)

### `all`

```

from .utils import csr_read_all, gt_read_all, calculate_recall

```

[↑ Back to docs](base_client_py_docs.md)

### `among`

```
    def search_process_mainloop(self, is_express: bool):
        self.setup_clients(1)  # socket is unsafe to share among workers
        num_queries ...
```

[↑ Back to docs](base_client_py_docs.md)

### `and`

```
import logging
import random
import json
```

[↑ Back to docs](base_client_py_docs.md)

### `app`

```
                line = line.strip()
                self.queries.append(line)
        elif self.data["mode"] == "vector":
```

[↑ Back to docs](base_client_py_docs.md)

### `append`

```
                line = line.strip()
                self.queries.append(line)
        elif self.data["mode"] == "vector":
```

[↑ Back to docs](base_client_py_docs.md)

### `are`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](base_client_py_docs.md)

### `args`

```
                    target=self.search_thread_mainloop,
                    args=[is_express, i],
                    daemon=True,
```

[↑ Back to docs](base_client_py_docs.md)

### `assert`

```
        if self.data["mode"] == "fulltext":
            assert ext == ".txt"
            for line in open(query_path, "r"):
```

[↑ Back to docs](base_client_py_docs.md)

### `average`

```
                logging.info(
                    f"average QPS since {start_str}: {avg_start}, average QPS of last interval: {avg_interval}"
        ...
```

[↑ Back to docs](base_client_py_docs.md)

### `avg_interval`

```
                avg_start = done_queries_curr / (now - start)
                avg_interval = (done_queries_curr - done_queries_prev) / (
             ...
```

[↑ Back to docs](base_client_py_docs.md)

### `avg_start`

```
                    done_queries_curr = self.mt_done_queries
                avg_start = done_queries_curr / (now - start)
                avg_interva...
```

[↑ Back to docs](base_client_py_docs.md)


## B

### `Base`

```

class BaseClient:
    """
```

[↑ Back to docs](base_client_py_docs.md)

### `BaseClient`

```

class BaseClient:
    """
```

[↑ Back to docs](base_client_py_docs.md)

### `begin`

```
        self.mt_query_batch = 10
        self.mt_next_begin = 0
        self.mt_done_queries = 0
```

[↑ Back to docs](base_client_py_docs.md)

### `bool`

```

    def search_thread_mainloop(self, is_express: bool, client_id: int):
        num_queries = len(self.queries)
```

[↑ Back to docs](base_client_py_docs.md)

### `break`

```
                print("Downloading...")
                break
            elif user_input == 'N' or user_input == 'n':
```

[↑ Back to docs](base_client_py_docs.md)

### `build`

```
        """
        Upload data and build indexes (parameters are parsed by __init__).
        """
```

[↑ Back to docs](base_client_py_docs.md)

### `bunzip2`

```
            subprocess.run(["wget", "-O", bz2_path, url], check=True)
            subprocess.run(["bunzip2", bz2_path], check=True)
            extrac...
```

[↑ Back to docs](base_client_py_docs.md)

### `bz2`

```
        _, ext = os.path.splitext(url)
        if ext == ".bz2":
            bz2_path = target_path + ".bz2"
```

[↑ Back to docs](base_client_py_docs.md)

### `bz2_path`

```
        if ext == ".bz2":
            bz2_path = target_path + ".bz2"
            subprocess.run(["wget", "-O", bz2_path, url], check=True)
```

[↑ Back to docs](base_client_py_docs.md)


## C

### `Collecting`

```
                logging.info(
                    f"Collecting statistics for 30 minutes and print QPS so far every minute. Workers will report every ...
```

[↑ Back to docs](base_client_py_docs.md)

### `Compare`

```
        """
        Compare the search results with ground truth to calculate recall.
        """
```

[↑ Back to docs](base_client_py_docs.md)

### `Ctrl`

```
                logging.info(
                    f"Collecting statistics for 30 minutes and print QPS so far every minute. Workers will report every ...
```

[↑ Back to docs](base_client_py_docs.md)

### `calculate`

```

from .utils import csr_read_all, gt_read_all, calculate_recall

```

[↑ Back to docs](base_client_py_docs.md)

### `calculate_recall`

```

from .utils import csr_read_all, gt_read_all, calculate_recall

```

[↑ Back to docs](base_client_py_docs.md)

### `can`

```
                with self.mt_lock:
                    # how many queries a single worker can do in 10ms
                    query_batch = int(
```

[↑ Back to docs](base_client_py_docs.md)

### `check`

```
            bz2_path = target_path + ".bz2"
            subprocess.run(["wget", "-O", bz2_path, url], check=True)
            subprocess.run(["bunzip2...
```

[↑ Back to docs](base_client_py_docs.md)

### `class`

```

class BaseClient:
    """
```

[↑ Back to docs](base_client_py_docs.md)

### `client`

```
    """
    Base class for all clients(Qdrant, ES, infinity).
    mode is a string that corresponds to a JSON file's address in the configurations.
```

[↑ Back to docs](base_client_py_docs.md)

### `client_id`

```
    @abstractmethod
    def do_single_query(self, query_id, client_id) -> list[Any]:
        pass
```

[↑ Back to docs](base_client_py_docs.md)

### `clients`

```
    """
    Base class for all clients(Qdrant, ES, infinity).
    mode is a string that corresponds to a JSON file's address in the configurations.
```

[↑ Back to docs](base_client_py_docs.md)

### `concurrency`

```
            is_express = True if args.query_express >= 1 else False
            search_func = self.search_mp if args.concurrency == "mp" else self.sea...
```

[↑ Back to docs](base_client_py_docs.md)

### `conf_path`

```

    def __init__(self, conf_path: str) -> None:
        """
```

[↑ Back to docs](base_client_py_docs.md)

### `configuration`

```
    Base class for all clients(Qdrant, ES, infinity).
    mode is a string that corresponds to a JSON file's address in the configurations.
    Each c...
```

[↑ Back to docs](base_client_py_docs.md)

### `configurations`

```
    Base class for all clients(Qdrant, ES, infinity).
    mode is a string that corresponds to a JSON file's address in the configurations.
    Each c...
```

[↑ Back to docs](base_client_py_docs.md)

### `continue`

```
            if sleep_cnt < report_qps_sec / sleep_sec:
                continue
            sleep_cnt = 0
```

[↑ Back to docs](base_client_py_docs.md)

### `corresponds`

```
    Base class for all clients(Qdrant, ES, infinity).
    mode is a string that corresponds to a JSON file's address in the configurations.
    Each c...
```

[↑ Back to docs](base_client_py_docs.md)

### `cost`

```
            finish_time = time.time()
            logging.info(f"upload finish, cost time = {finish_time - start_time}")
        elif args.query >= 1 ...
```

[↑ Back to docs](base_client_py_docs.md)

### `csr`

```

from .utils import csr_read_all, gt_read_all, calculate_recall

```

[↑ Back to docs](base_client_py_docs.md)

### `csr_read_all`

```

from .utils import csr_read_all, gt_read_all, calculate_recall

```

[↑ Back to docs](base_client_py_docs.md)


## D

### `Dataset`

```
        #Ask for downloading data in taeget path
        print(f"Dataset doesn't exist: {target_path},\n"
              f"downloading dataset in {targ...
```

[↑ Back to docs](base_client_py_docs.md)

### `Download`

```
        """
        Download dataset and extract it into path.
        """
```

[↑ Back to docs](base_client_py_docs.md)

### `Downloading`

```
            if user_input == 'Y' or user_input == 'y' :
                print("Downloading...")
                break
```

[↑ Back to docs](base_client_py_docs.md)

### `daemon`

```
                    args=[is_express, i],
                    daemon=True,
                )
```

[↑ Back to docs](base_client_py_docs.md)

### `data`

```
        """
        self.data = None
        self.queries = list()
```

[↑ Back to docs](base_client_py_docs.md)

### `database`

```
        if is_express:
            logging.info(f"Let database warm-up for {report_qps_sec} seconds")
            done_warm_up = False
```

[↑ Back to docs](base_client_py_docs.md)

### `dataset`

```
        """
        Download dataset and extract it into path.
        """
```

[↑ Back to docs](base_client_py_docs.md)

### `deadline`

```
            local_rng = random.Random()  # random number generator per thread
            deadline = time.time() + 30 * 60  # 30 minutes
            w...
```

[↑ Back to docs](base_client_py_docs.md)

### `def`

```

    def __init__(self, conf_path: str) -> None:
        """
```

[↑ Back to docs](base_client_py_docs.md)

### `do_single_query`

```
    @abstractmethod
    def do_single_query(self, query_id, client_id) -> list[Any]:
        pass
```

[↑ Back to docs](base_client_py_docs.md)

### `doesn`

```
        #Ask for downloading data in taeget path
        print(f"Dataset doesn't exist: {target_path},\n"
              f"downloading dataset in {targ...
```

[↑ Back to docs](base_client_py_docs.md)

### `done_queries_curr`

```
        done_queries_prev = 0
        done_queries_curr = 0

```

[↑ Back to docs](base_client_py_docs.md)

### `done_queries_prev`

```
        report_prev = start
        done_queries_prev = 0
        done_queries_curr = 0
```

[↑ Back to docs](base_client_py_docs.md)

### `done_warm_up`

```
        sleep_cnt = 0
        done_warm_up = True
        if is_express:
```

[↑ Back to docs](base_client_py_docs.md)

### `download_data`

```

    def download_data(self, url, target_path):
        """
```

[↑ Back to docs](base_client_py_docs.md)

### `downloading`

```
        """
        #Ask for downloading data in taeget path
        print(f"Dataset doesn't exist: {target_path},\n"
```

[↑ Back to docs](base_client_py_docs.md)

### `dumps`

```
                for result in results:
                    line = json.dumps(result)
                    f.write(line + "\n")
```

[↑ Back to docs](base_client_py_docs.md)


## E

### `Each`

```
    mode is a string that corresponds to a JSON file's address in the configurations.
    Each client reads the required parameters from the JSON conf...
```

[↑ Back to docs](base_client_py_docs.md)

### `Exit`

```
            elif user_input == 'N' or user_input == 'n':
                print("Exit")
                sys.exit(0)
```

[↑ Back to docs](base_client_py_docs.md)

### `elasticsearch`

```
                                ids.append(((ScoredPoint.id >> 32) << 23) + (ScoredPoint.id & 0xFFFFFFFF))
                        else :#elasticsearc...
```

[↑ Back to docs](base_client_py_docs.md)

### `elif`

```
                break
            elif user_input == 'N' or user_input == 'n':
                print("Exit")
```

[↑ Back to docs](base_client_py_docs.md)

### `else`

```
                sys.exit(0)
            else :
                print("Invalid input!")
```

[↑ Back to docs](base_client_py_docs.md)

### `end`

```
                line = line.strip()
                self.queries.append(line)
        elif self.data["mode"] == "vector":
```

[↑ Back to docs](base_client_py_docs.md)

### `engine`

```
                else:
                    raise TypeError("Unsupport engine!")

```

[↑ Back to docs](base_client_py_docs.md)

### `enumerate`

```
                    expected_result = f["neighbors"]
                    for i, result in enumerate(results):
                        ids = []
```

[↑ Back to docs](base_client_py_docs.md)

### `every`

```
                logging.info(
                    f"Collecting statistics for 30 minutes and print QPS so far every minute. Workers will report every ...
```

[↑ Back to docs](base_client_py_docs.md)

### `exist`

```
        #Ask for downloading data in taeget path
        print(f"Dataset doesn't exist: {target_path},\n"
              f"downloading dataset in {targ...
```

[↑ Back to docs](base_client_py_docs.md)

### `exit`

```
                print("Exit")
                sys.exit(0)
            else :
```

[↑ Back to docs](base_client_py_docs.md)

### `exp_ids`

```
                        expected_result = json.loads(line)
                        exp_ids = [
                            ((x[0] >> 32) << 23) + (x[0...
```

[↑ Back to docs](base_client_py_docs.md)

### `expected_result`

```
                with h5py.File(ground_truth_path, "r") as f:
                    expected_result = f["neighbors"]
                    for i, result in...
```

[↑ Back to docs](base_client_py_docs.md)

### `experiment`

```

    def run_experiment(self, args):
        """
```

[↑ Back to docs](base_client_py_docs.md)

### `ext`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](base_client_py_docs.md)

### `extract`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](base_client_py_docs.md)

### `extracted_path`

```
            subprocess.run(["bunzip2", bz2_path], check=True)
            extracted_path = os.path.splitext(bz2_path)[0]
            os.rename(extract...
```

[↑ Back to docs](base_client_py_docs.md)


## F

### `False`

```
        self.mp_lock = multiprocessing.Lock()
        self.mp_query_batch = multiprocessing.Value("i", 10, lock=False)
        self.mp_next_begin = mu...
```

[↑ Back to docs](base_client_py_docs.md)

### `File`

```
            if ext == ".hdf5":
                with h5py.File(query_path, "r") as f:
                    self.queries = list(f["test"])
```

[↑ Back to docs](base_client_py_docs.md)

### `Following`

```
        self.clients = list()
        # Following are for multithreading
        self.mt_lock = threading.Lock()
```

[↑ Back to docs](base_client_py_docs.md)

### `far`

```
                logging.info(
                    f"Collecting statistics for 30 minutes and print QPS so far every minute. Workers will report every ...
```

[↑ Back to docs](base_client_py_docs.md)

### `file`

```
    Base class for all clients(Qdrant, ES, infinity).
    mode is a string that corresponds to a JSON file's address in the configurations.
    Each c...
```

[↑ Back to docs](base_client_py_docs.md)

### `finish`

```
            self.upload()
            finish_time = time.time()
            logging.info(f"upload finish, cost time = {finish_time - start_time}")
```

[↑ Back to docs](base_client_py_docs.md)

### `finish_time`

```
            self.upload()
            finish_time = time.time()
            logging.info(f"upload finish, cost time = {finish_time - start_time}")
```

[↑ Back to docs](base_client_py_docs.md)

### `for`

```
    """
    Base class for all clients(Qdrant, ES, infinity).
    mode is a string that corresponds to a JSON file's address in the configurations.
```

[↑ Back to docs](base_client_py_docs.md)

### `format`

```
                    f.write(line + "\n")
            logging.info("query_result_path: {0}".format(result_path))
        latencies = []
```

[↑ Back to docs](base_client_py_docs.md)

### `from`

```
import sys
from abc import abstractmethod
from typing import Any
```

[↑ Back to docs](base_client_py_docs.md)

### `fulltext`

```
        _, ext = os.path.splitext(query_path)
        if self.data["mode"] == "fulltext":
            assert ext == ".txt"
```

[↑ Back to docs](base_client_py_docs.md)

### `functions`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](base_client_py_docs.md)


## G

### `generator`

```
                query_batch = self.mt_query_batch
            local_rng = random.Random()  # random number generator per thread
            deadline =...
```

[↑ Back to docs](base_client_py_docs.md)

### `ground`

```
        """
        Compare the search results with ground truth to calculate recall.
        """
```

[↑ Back to docs](base_client_py_docs.md)

### `ground_truth_path`

```
        )
        if "ground_truth_path" in self.data:
            ground_truth_path = self.data["ground_truth_path"]
```

[↑ Back to docs](base_client_py_docs.md)

### `gt_read_all`

```

from .utils import csr_read_all, gt_read_all, calculate_recall

```

[↑ Back to docs](base_client_py_docs.md)


## H

### `h5py`

```
import json
import h5py
import numpy as np
```

[↑ Back to docs](base_client_py_docs.md)

### `hdf5`

```
        elif self.data["mode"] == "vector":
            if ext == ".hdf5":
                with h5py.File(query_path, "r") as f:
```

[↑ Back to docs](base_client_py_docs.md)

### `how`

```
                with self.mt_lock:
                    # how many queries a single worker can do in 10ms
                    query_batch = int(
```

[↑ Back to docs](base_client_py_docs.md)


## I

### `Invalid`

```
            else :
                print("Invalid input!")

```

[↑ Back to docs](base_client_py_docs.md)

### `ids`

```
                    for i, result in enumerate(results):
                        ids = []
                        if self.data["app"] == "qdrant" :
```

[↑ Back to docs](base_client_py_docs.md)

### `import`

```
import sys
from abc import abstractmethod
```

[↑ Back to docs](base_client_py_docs.md)

### `import_data`

```
        """
        if args.import_data:
            start_time = time.time()
```

[↑ Back to docs](base_client_py_docs.md)

### `indexes`

```
        """
        Upload data and build indexes (parameters are parsed by __init__).
        """
```

[↑ Back to docs](base_client_py_docs.md)

### `indices`

```
            for query_id in range(query_mat.nrow):
                indices, values = query_mat.at(query_id)
                self.queries.append((indic...
```

[↑ Back to docs](base_client_py_docs.md)

### `infinity`

```
    """
    Base class for all clients(Qdrant, ES, infinity).
    mode is a string that corresponds to a JSON file's address in the configurations.
```

[↑ Back to docs](base_client_py_docs.md)

### `info`

```
        if is_express:
            logging.info(f"Let database warm-up for {report_qps_sec} seconds")
            done_warm_up = False
```

[↑ Back to docs](base_client_py_docs.md)

### `input`

```
        while(True):
            user_input = input()
            if user_input == 'Y' or user_input == 'y' :
```

[↑ Back to docs](base_client_py_docs.md)

### `int`

```
        """
        Download dataset and extract it into path.
        """
```

[↑ Back to docs](base_client_py_docs.md)

### `intersection`

```
                        precision = (
                            len(set(ids).intersection(expected_result[i][1:]))
                            / sel...
```

[↑ Back to docs](base_client_py_docs.md)

### `interval`

```
                avg_start = done_queries_curr / (now - start)
                avg_interval = (done_queries_curr - done_queries_prev) / (
             ...
```

[↑ Back to docs](base_client_py_docs.md)

### `into`

```
        """
        Download dataset and extract it into path.
        """
```

[↑ Back to docs](base_client_py_docs.md)

### `is_express`

```

    def search_mt(self, is_express=False, num_workers=1):
        self.setup_clients(num_workers)
```

[↑ Back to docs](base_client_py_docs.md)


## J

### `JSON`

```
    Base class for all clients(Qdrant, ES, infinity).
    mode is a string that corresponds to a JSON file's address in the configurations.
    Each c...
```

[↑ Back to docs](base_client_py_docs.md)

### `join`

```

        query_path = os.path.join(self.path_prefix, self.data["query_path"])
        _, ext = os.path.splitext(query_path)
```

[↑ Back to docs](base_client_py_docs.md)

### `json`

```
import random
import json
import h5py
```

[↑ Back to docs](base_client_py_docs.md)

### `jsonl`

```
            else:
                assert ext == "jsonl"
                for line in open(query_path, "r"):
```

[↑ Back to docs](base_client_py_docs.md)


## K

### `key`

```
        """
        results = sorted(results, key=lambda x: x[0][0])
        if "result_path" in self.data:
```

[↑ Back to docs](base_client_py_docs.md)


## L

### `Let`

```
        if is_express:
            logging.info(f"Let database warm-up for {report_qps_sec} seconds")
            done_warm_up = False
```

[↑ Back to docs](base_client_py_docs.md)

### `Lock`

```
        # Following are for multithreading
        self.mt_lock = threading.Lock()
        self.mt_query_batch = 10
```

[↑ Back to docs](base_client_py_docs.md)

### `lambda`

```
        """
        results = sorted(results, key=lambda x: x[0][0])
        if "result_path" in self.data:
```

[↑ Back to docs](base_client_py_docs.md)

### `last`

```
                logging.info(
                    f"average QPS since {start_str}: {avg_start}, average QPS of last interval: {avg_interval}"
        ...
```

[↑ Back to docs](base_client_py_docs.md)

### `latencies`

```
            logging.info("query_result_path: {0}".format(result_path))
        latencies = []
        for result in results:
```

[↑ Back to docs](base_client_py_docs.md)

### `latency`

```
                    result = self.do_single_query(query_id, client_id)
                    latency = (time.time() - start) * 1000
                    ...
```

[↑ Back to docs](base_client_py_docs.md)

### `len`

```
    def search_thread_mainloop(self, is_express: bool, client_id: int):
        num_queries = len(self.queries)
        if is_express:
```

[↑ Back to docs](base_client_py_docs.md)

### `line`

```
            assert ext == ".txt"
            for line in open(query_path, "r"):
                line = line.strip()
```

[↑ Back to docs](base_client_py_docs.md)

### `list`

```
        self.data = None
        self.queries = list()
        self.clients = list()
```

[↑ Back to docs](base_client_py_docs.md)

### `loads`

```
                for line in open(query_path, "r"):
                    query = json.loads(line)["vector"]
                    self.queries.append(quer...
```

[↑ Back to docs](base_client_py_docs.md)

### `local_results`

```
            end = 0
            local_results = list()
            while end < num_queries:
```

[↑ Back to docs](base_client_py_docs.md)

### `local_rng`

```
                query_batch = self.mt_query_batch
            local_rng = random.Random()  # random number generator per thread
            deadline =...
```

[↑ Back to docs](base_client_py_docs.md)

### `localtime`

```
        start = time.time()
        start_str = time.strftime("%Y-%m-%d %H:%M:%S", time.localtime(start))
        report_prev = start
```

[↑ Back to docs](base_client_py_docs.md)

### `lock`

```
        # Following are for multithreading
        self.mt_lock = threading.Lock()
        self.mt_query_batch = 10
```

[↑ Back to docs](base_client_py_docs.md)

### `logging`

```
import time
import logging
import random
```

[↑ Back to docs](base_client_py_docs.md)


## M

### `Manager`

```
        # Following are for multiprocessing
        self.mp_manager = multiprocessing.Manager()
        self.mp_lock = multiprocessing.Lock()
```

[↑ Back to docs](base_client_py_docs.md)

### `many`

```
                with self.mt_lock:
                    # how many queries a single worker can do in 10ms
                    query_batch = int(
```

[↑ Back to docs](base_client_py_docs.md)

### `max`

```
                    query_batch = min(100, query_batch)
                    query_batch = max(query_batch, 10)
                    self.mt_query_batch...
```

[↑ Back to docs](base_client_py_docs.md)

### `max_time`

```
            f"""mean_time: {np.mean(latencies)}, std_time: {np.std(latencies)},
                max_time: {np.max(latencies)}, min_time: {np.min(laten...
```

[↑ Back to docs](base_client_py_docs.md)

### `mean`

```
        logging.info(
            f"""mean_time: {np.mean(latencies)}, std_time: {np.std(latencies)},
                max_time: {np.max(latencies)}, m...
```

[↑ Back to docs](base_client_py_docs.md)

### `mean_precisions`

```
                        precisions.append(precision)
            logging.info(f"""mean_precisions: {np.mean(precisions)}""")

```

[↑ Back to docs](base_client_py_docs.md)

### `mean_time`

```
        logging.info(
            f"""mean_time: {np.mean(latencies)}, std_time: {np.std(latencies)},
                max_time: {np.max(latencies)}, m...
```

[↑ Back to docs](base_client_py_docs.md)

### `min`

```
                    )
                    query_batch = min(100, query_batch)
                    query_batch = max(query_batch, 10)
```

[↑ Back to docs](base_client_py_docs.md)

### `min_time`

```
            f"""mean_time: {np.mean(latencies)}, std_time: {np.std(latencies)},
                max_time: {np.max(latencies)}, min_time: {np.min(laten...
```

[↑ Back to docs](base_client_py_docs.md)

### `minute`

```
                logging.info(
                    f"Collecting statistics for 30 minutes and print QPS so far every minute. Workers will report every ...
```

[↑ Back to docs](base_client_py_docs.md)

### `minutes`

```
                logging.info(
                    f"Collecting statistics for 30 minutes and print QPS so far every minute. Workers will report every ...
```

[↑ Back to docs](base_client_py_docs.md)

### `mode`

```
    Base class for all clients(Qdrant, ES, infinity).
    mode is a string that corresponds to a JSON file's address in the configurations.
    Each c...
```

[↑ Back to docs](base_client_py_docs.md)

### `mp_active_workers`

```
        self.mp_done_queries = multiprocessing.Value("i", 0, lock=False)
        self.mp_active_workers = multiprocessing.Value("i", 0, lock=False)
  ...
```

[↑ Back to docs](base_client_py_docs.md)

### `mp_done_queries`

```
        self.mp_next_begin = multiprocessing.Value("i", 0, lock=False)
        self.mp_done_queries = multiprocessing.Value("i", 0, lock=False)
      ...
```

[↑ Back to docs](base_client_py_docs.md)

### `mp_lock`

```
        self.mp_manager = multiprocessing.Manager()
        self.mp_lock = multiprocessing.Lock()
        self.mp_query_batch = multiprocessing.Value(...
```

[↑ Back to docs](base_client_py_docs.md)

### `mp_manager`

```
        # Following are for multiprocessing
        self.mp_manager = multiprocessing.Manager()
        self.mp_lock = multiprocessing.Lock()
```

[↑ Back to docs](base_client_py_docs.md)

### `mp_next_begin`

```
        self.mp_query_batch = multiprocessing.Value("i", 10, lock=False)
        self.mp_next_begin = multiprocessing.Value("i", 0, lock=False)
      ...
```

[↑ Back to docs](base_client_py_docs.md)

### `mp_query_batch`

```
        self.mp_lock = multiprocessing.Lock()
        self.mp_query_batch = multiprocessing.Value("i", 10, lock=False)
        self.mp_next_begin = mu...
```

[↑ Back to docs](base_client_py_docs.md)

### `mp_results`

```
        self.mp_active_workers = multiprocessing.Value("i", 0, lock=False)
        self.mp_results = self.mp_manager.list()

```

[↑ Back to docs](base_client_py_docs.md)

### `mt_active_workers`

```
        self.mt_done_queries = 0
        self.mt_active_workers = 0
        self.mt_results = []
```

[↑ Back to docs](base_client_py_docs.md)

### `mt_done_queries`

```
        self.mt_next_begin = 0
        self.mt_done_queries = 0
        self.mt_active_workers = 0
```

[↑ Back to docs](base_client_py_docs.md)

### `mt_lock`

```
        # Following are for multithreading
        self.mt_lock = threading.Lock()
        self.mt_query_batch = 10
```

[↑ Back to docs](base_client_py_docs.md)

### `mt_next_begin`

```
        self.mt_query_batch = 10
        self.mt_next_begin = 0
        self.mt_done_queries = 0
```

[↑ Back to docs](base_client_py_docs.md)

### `mt_query_batch`

```
        self.mt_lock = threading.Lock()
        self.mt_query_batch = 10
        self.mt_next_begin = 0
```

[↑ Back to docs](base_client_py_docs.md)

### `mt_results`

```
        self.mt_active_workers = 0
        self.mt_results = []
        # Following are for multiprocessing
```

[↑ Back to docs](base_client_py_docs.md)

### `multiprocessing`

```
import threading
import multiprocessing

```

[↑ Back to docs](base_client_py_docs.md)

### `multithreading`

```
        self.clients = list()
        # Following are for multithreading
        self.mt_lock = threading.Lock()
```

[↑ Back to docs](base_client_py_docs.md)


## N

### `None`

```

    def __init__(self, conf_path: str) -> None:
        """
```

[↑ Back to docs](base_client_py_docs.md)

### `needed`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](base_client_py_docs.md)

### `neighbors`

```
                with h5py.File(ground_truth_path, "r") as f:
                    expected_result = f["neighbors"]
                    for i, result in...
```

[↑ Back to docs](base_client_py_docs.md)

### `not`

```
            threads[i].join()
        if not is_express:
            self.save_and_check_results(self.mt_results)
```

[↑ Back to docs](base_client_py_docs.md)

### `now`

```
            sleep_cnt = 0
            now = time.time()
            if done_warm_up:
```

[↑ Back to docs](base_client_py_docs.md)

### `nrow`

```
            query_mat = csr_read_all(query_path)
            for query_id in range(query_mat.nrow):
                indices, values = query_mat.at(que...
```

[↑ Back to docs](base_client_py_docs.md)

### `num_queries`

```
    def search_thread_mainloop(self, is_express: bool, client_id: int):
        num_queries = len(self.queries)
        if is_express:
```

[↑ Back to docs](base_client_py_docs.md)

### `num_workers`

```
    @abstractmethod
    def setup_clients(self, num_workers=1):
        pass
```

[↑ Back to docs](base_client_py_docs.md)

### `number`

```
                query_batch = self.mt_query_batch
            local_rng = random.Random()  # random number generator per thread
            deadline =...
```

[↑ Back to docs](base_client_py_docs.md)

### `numpy`

```
import h5py
import numpy as np
import threading
```

[↑ Back to docs](base_client_py_docs.md)


## O

### `open`

```
            assert ext == ".txt"
            for line in open(query_path, "r"):
                line = line.strip()
```

[↑ Back to docs](base_client_py_docs.md)

### `other`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](base_client_py_docs.md)


## P

### `Process`

```
            workers.append(
                multiprocessing.Process(
                    target=self.search_process_mainloop,
```

[↑ Back to docs](base_client_py_docs.md)

### `p95_time`

```
                max_time: {np.max(latencies)}, min_time: {np.min(latencies)},
                p95_time: {np.percentile(latencies, 95)}, p99_time: {np....
```

[↑ Back to docs](base_client_py_docs.md)

### `p99_time`

```
                max_time: {np.max(latencies)}, min_time: {np.min(latencies)},
                p95_time: {np.percentile(latencies, 95)}, p99_time: {np....
```

[↑ Back to docs](base_client_py_docs.md)

### `parameters`

```
    mode is a string that corresponds to a JSON file's address in the configurations.
    Each client reads the required parameters from the JSON conf...
```

[↑ Back to docs](base_client_py_docs.md)

### `parsed`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](base_client_py_docs.md)

### `pass`

```
        """
        pass

```

[↑ Back to docs](base_client_py_docs.md)

### `path`

```

    def __init__(self, conf_path: str) -> None:
        """
```

[↑ Back to docs](base_client_py_docs.md)

### `path_prefix`

```

        query_path = os.path.join(self.path_prefix, self.data["query_path"])
        _, ext = os.path.splitext(query_path)
```

[↑ Back to docs](base_client_py_docs.md)

### `per`

```
                query_batch = self.mt_query_batch
            local_rng = random.Random()  # random number generator per thread
            deadline =...
```

[↑ Back to docs](base_client_py_docs.md)

### `percentile`

```
                max_time: {np.max(latencies)}, min_time: {np.min(latencies)},
                p95_time: {np.percentile(latencies, 95)}, p99_time: {np....
```

[↑ Back to docs](base_client_py_docs.md)

### `precision`

```
            _, ext = os.path.splitext(ground_truth_path)
            precisions = []
            if self.data["mode"] == "vector":
```

[↑ Back to docs](base_client_py_docs.md)

### `precisions`

```
            _, ext = os.path.splitext(ground_truth_path)
            precisions = []
            if self.data["mode"] == "vector":
```

[↑ Back to docs](base_client_py_docs.md)

### `print`

```
        #Ask for downloading data in taeget path
        print(f"Dataset doesn't exist: {target_path},\n"
              f"downloading dataset in {targ...
```

[↑ Back to docs](base_client_py_docs.md)


## Q

### `QPS`

```
                logging.info(
                    f"average QPS since {start_str}: {avg_start}, average QPS of last interval: {avg_interval}"
        ...
```

[↑ Back to docs](base_client_py_docs.md)

### `Qdrant`

```
    """
    Base class for all clients(Qdrant, ES, infinity).
    mode is a string that corresponds to a JSON file's address in the configurations.
```

[↑ Back to docs](base_client_py_docs.md)

### `qdrant`

```
                        ids = []
                        if self.data["app"] == "qdrant" :
                            for ScoredPoint in result[1:]:
```

[↑ Back to docs](base_client_py_docs.md)

### `queries`

```
        self.data = None
        self.queries = list()
        self.clients = list()
```

[↑ Back to docs](base_client_py_docs.md)

### `query`

```
        self.mt_lock = threading.Lock()
        self.mt_query_batch = 10
        self.mt_next_begin = 0
```

[↑ Back to docs](base_client_py_docs.md)

### `query_batch`

```
        self.mt_lock = threading.Lock()
        self.mt_query_batch = 10
        self.mt_next_begin = 0
```

[↑ Back to docs](base_client_py_docs.md)

### `query_express`

```
            logging.info(f"upload finish, cost time = {finish_time - start_time}")
        elif args.query >= 1 or args.query_express >= 1:
          ...
```

[↑ Back to docs](base_client_py_docs.md)

### `query_id`

```
    @abstractmethod
    def do_single_query(self, query_id, client_id) -> list[Any]:
        pass
```

[↑ Back to docs](base_client_py_docs.md)

### `query_mat`

```
            assert ext == ".csr"
            query_mat = csr_read_all(query_path)
            for query_id in range(query_mat.nrow):
```

[↑ Back to docs](base_client_py_docs.md)

### `query_path`

```

        query_path = os.path.join(self.path_prefix, self.data["query_path"])
        _, ext = os.path.splitext(query_path)
```

[↑ Back to docs](base_client_py_docs.md)

### `query_result_path`

```
                    f.write(line + "\n")
            logging.info("query_result_path: {0}".format(result_path))
        latencies = []
```

[↑ Back to docs](base_client_py_docs.md)

### `query_results`

```
                assert topk == self.data["topK"]
                query_results = [[] for _ in range(len(self.queries))]
                if self.data["...
```

[↑ Back to docs](base_client_py_docs.md)

### `quit`

```
                logging.info(
                    f"Collecting statistics for 30 minutes and print QPS so far every minute. Workers will report every ...
```

[↑ Back to docs](base_client_py_docs.md)


## R

### `Random`

```
                query_batch = self.mt_query_batch
            local_rng = random.Random()  # random number generator per thread
            deadline =...
```

[↑ Back to docs](base_client_py_docs.md)

### `raise`

```
        else:
            raise TypeError("Unsupported type")

```

[↑ Back to docs](base_client_py_docs.md)

### `random`

```
import logging
import random
import json
```

[↑ Back to docs](base_client_py_docs.md)

### `randrange`

```
                for i in range(query_batch):
                    query_id = local_rng.randrange(0, num_queries)
                    _ = self.do_single...
```

[↑ Back to docs](base_client_py_docs.md)

### `range`

```
            query_mat = csr_read_all(query_path)
            for query_id in range(query_mat.nrow):
                indices, values = query_mat.at(que...
```

[↑ Back to docs](base_client_py_docs.md)

### `reads`

```
    mode is a string that corresponds to a JSON file's address in the configurations.
    Each client reads the required parameters from the JSON conf...
```

[↑ Back to docs](base_client_py_docs.md)

### `recall`

```

from .utils import csr_read_all, gt_read_all, calculate_recall

```

[↑ Back to docs](base_client_py_docs.md)

### `rename`

```
            extracted_path = os.path.splitext(bz2_path)[0]
            os.rename(extracted_path, target_path)
        else:
```

[↑ Back to docs](base_client_py_docs.md)

### `report`

```

        report_qps_sec = 60
        sleep_sec = 10
```

[↑ Back to docs](base_client_py_docs.md)

### `report_prev`

```
        start_str = time.strftime("%Y-%m-%d %H:%M:%S", time.localtime(start))
        report_prev = start
        done_queries_prev = 0
```

[↑ Back to docs](base_client_py_docs.md)

### `report_qps_sec`

```

        report_qps_sec = 60
        sleep_sec = 10
```

[↑ Back to docs](base_client_py_docs.md)

### `required`

```
    mode is a string that corresponds to a JSON file's address in the configurations.
    Each client reads the required parameters from the JSON conf...
```

[↑ Back to docs](base_client_py_docs.md)

### `res`

```
    Base class for all clients(Qdrant, ES, infinity).
    mode is a string that corresponds to a JSON file's address in the configurations.
    Each c...
```

[↑ Back to docs](base_client_py_docs.md)

### `result`

```
        self.mt_active_workers = 0
        self.mt_results = []
        # Following are for multiprocessing
```

[↑ Back to docs](base_client_py_docs.md)

### `result_path`

```
        results = sorted(results, key=lambda x: x[0][0])
        if "result_path" in self.data:
            result_path = self.data["result_path"]
```

[↑ Back to docs](base_client_py_docs.md)

### `results`

```
        self.mt_active_workers = 0
        self.mt_results = []
        # Following are for multiprocessing
```

[↑ Back to docs](base_client_py_docs.md)

### `run`

```
            bz2_path = target_path + ".bz2"
            subprocess.run(["wget", "-O", bz2_path, url], check=True)
            subprocess.run(["bunzip2...
```

[↑ Back to docs](base_client_py_docs.md)

### `run_experiment`

```

    def run_experiment(self, args):
        """
```

[↑ Back to docs](base_client_py_docs.md)


## S

### `ScoredPoint`

```
                        if self.data["app"] == "qdrant" :
                            for ScoredPoint in result[1:]:
                                i...
```

[↑ Back to docs](base_client_py_docs.md)

### `save`

```
        if not is_express:
            self.save_and_check_results(self.mt_results)

```

[↑ Back to docs](base_client_py_docs.md)

### `save_and_check_results`

```
        if not is_express:
            self.save_and_check_results(self.mt_results)

```

[↑ Back to docs](base_client_py_docs.md)

### `search`

```

    def search_mt(self, is_express=False, num_workers=1):
        self.setup_clients(num_workers)
```

[↑ Back to docs](base_client_py_docs.md)

### `search_func`

```
            is_express = True if args.query_express >= 1 else False
            search_func = self.search_mp if args.concurrency == "mp" else self.sea...
```

[↑ Back to docs](base_client_py_docs.md)

### `search_mp`

```

    def search_mp(self, is_express=False, num_workers=1):
        query_path = os.path.join(self.path_prefix, self.data["query_path"])
```

[↑ Back to docs](base_client_py_docs.md)

### `search_mt`

```

    def search_mt(self, is_express=False, num_workers=1):
        self.setup_clients(num_workers)
```

[↑ Back to docs](base_client_py_docs.md)

### `search_process_mainloop`

```
                multiprocessing.Process(
                    target=self.search_process_mainloop,
                    args=[is_express],
```

[↑ Back to docs](base_client_py_docs.md)

### `search_thread_mainloop`

```
                threading.Thread(
                    target=self.search_thread_mainloop,
                    args=[is_express, i],
```

[↑ Back to docs](base_client_py_docs.md)

### `seconds`

```
        if is_express:
            logging.info(f"Let database warm-up for {report_qps_sec} seconds")
            done_warm_up = False
```

[↑ Back to docs](base_client_py_docs.md)

### `self`

```

    def __init__(self, conf_path: str) -> None:
        """
```

[↑ Back to docs](base_client_py_docs.md)

### `set`

```
    @abstractmethod
    def setup_clients(self, num_workers=1):
        pass
```

[↑ Back to docs](base_client_py_docs.md)

### `setup_clients`

```
    @abstractmethod
    def setup_clients(self, num_workers=1):
        pass
```

[↑ Back to docs](base_client_py_docs.md)

### `share`

```
    def search_process_mainloop(self, is_express: bool):
        self.setup_clients(1)  # socket is unsafe to share among workers
        num_queries ...
```

[↑ Back to docs](base_client_py_docs.md)

### `since`

```
                logging.info(
                    f"average QPS since {start_str}: {avg_start}, average QPS of last interval: {avg_interval}"
        ...
```

[↑ Back to docs](base_client_py_docs.md)

### `single`

```
    @abstractmethod
    def do_single_query(self, query_id, client_id) -> list[Any]:
        pass
```

[↑ Back to docs](base_client_py_docs.md)

### `sleep`

```
        report_qps_sec = 60
        sleep_sec = 10
        sleep_cnt = 0
```

[↑ Back to docs](base_client_py_docs.md)

### `sleep_cnt`

```
        sleep_sec = 10
        sleep_cnt = 0
        done_warm_up = True
```

[↑ Back to docs](base_client_py_docs.md)

### `sleep_sec`

```
        report_qps_sec = 60
        sleep_sec = 10
        sleep_cnt = 0
```

[↑ Back to docs](base_client_py_docs.md)

### `socket`

```
    def search_process_mainloop(self, is_express: bool):
        self.setup_clients(1)  # socket is unsafe to share among workers
        num_queries ...
```

[↑ Back to docs](base_client_py_docs.md)

### `sorted`

```
        """
        results = sorted(results, key=lambda x: x[0][0])
        if "result_path" in self.data:
```

[↑ Back to docs](base_client_py_docs.md)

### `sparse_vector`

```
                    self.queries.append(query)
        elif self.data["mode"] == "sparse_vector":
            assert ext == ".csr"
```

[↑ Back to docs](base_client_py_docs.md)

### `splitext`

```

        _, ext = os.path.splitext(url)
        if ext == ".bz2":
```

[↑ Back to docs](base_client_py_docs.md)

### `start`

```
        for i in range(num_workers):
            threads[i].start()

```

[↑ Back to docs](base_client_py_docs.md)

### `start_str`

```
        start = time.time()
        start_str = time.strftime("%Y-%m-%d %H:%M:%S", time.localtime(start))
        report_prev = start
```

[↑ Back to docs](base_client_py_docs.md)

### `start_time`

```
        if args.import_data:
            start_time = time.time()
            self.upload()
```

[↑ Back to docs](base_client_py_docs.md)

### `statistics`

```
                logging.info(
                    f"Collecting statistics for 30 minutes and print QPS so far every minute. Workers will report every ...
```

[↑ Back to docs](base_client_py_docs.md)

### `std`

```
        logging.info(
            f"""mean_time: {np.mean(latencies)}, std_time: {np.std(latencies)},
                max_time: {np.max(latencies)}, m...
```

[↑ Back to docs](base_client_py_docs.md)

### `std_time`

```
        logging.info(
            f"""mean_time: {np.mean(latencies)}, std_time: {np.std(latencies)},
                max_time: {np.max(latencies)}, m...
```

[↑ Back to docs](base_client_py_docs.md)

### `stored`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](base_client_py_docs.md)

### `str`

```
import sys
from abc import abstractmethod
from typing import Any
```

[↑ Back to docs](base_client_py_docs.md)

### `strftime`

```
        start = time.time()
        start_str = time.strftime("%Y-%m-%d %H:%M:%S", time.localtime(start))
        report_prev = start
```

[↑ Back to docs](base_client_py_docs.md)

### `string`

```
    Base class for all clients(Qdrant, ES, infinity).
    mode is a string that corresponds to a JSON file's address in the configurations.
    Each c...
```

[↑ Back to docs](base_client_py_docs.md)

### `strip`

```
            for line in open(query_path, "r"):
                line = line.strip()
                self.queries.append(line)
```

[↑ Back to docs](base_client_py_docs.md)

### `subprocess`

```
from typing import Any
import subprocess
import os
```

[↑ Back to docs](base_client_py_docs.md)

### `sys`

```
import sys
from abc import abstractmethod
```

[↑ Back to docs](base_client_py_docs.md)


## T

### `The`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](base_client_py_docs.md)

### `Thread`

```
            threads.append(
                threading.Thread(
                    target=self.search_thread_mainloop,
```

[↑ Back to docs](base_client_py_docs.md)

### `True`

```
              f"[Y/n]")
        while(True):
            user_input = input()
```

[↑ Back to docs](base_client_py_docs.md)

### `Type`

```
        else:
            raise TypeError("Unsupported type")

```

[↑ Back to docs](base_client_py_docs.md)

### `TypeError`

```
        else:
            raise TypeError("Unsupported type")

```

[↑ Back to docs](base_client_py_docs.md)

### `taeget`

```
        """
        #Ask for downloading data in taeget path
        print(f"Dataset doesn't exist: {target_path},\n"
```

[↑ Back to docs](base_client_py_docs.md)

### `target`

```

    def download_data(self, url, target_path):
        """
```

[↑ Back to docs](base_client_py_docs.md)

### `target_path`

```

    def download_data(self, url, target_path):
        """
```

[↑ Back to docs](base_client_py_docs.md)

### `test`

```
                with h5py.File(query_path, "r") as f:
                    self.queries = list(f["test"])
            else:
```

[↑ Back to docs](base_client_py_docs.md)

### `that`

```
    Base class for all clients(Qdrant, ES, infinity).
    mode is a string that corresponds to a JSON file's address in the configurations.
    Each c...
```

[↑ Back to docs](base_client_py_docs.md)

### `the`

```
    Base class for all clients(Qdrant, ES, infinity).
    mode is a string that corresponds to a JSON file's address in the configurations.
    Each c...
```

[↑ Back to docs](base_client_py_docs.md)

### `then`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](base_client_py_docs.md)

### `thread`

```
import numpy as np
import threading
import multiprocessing
```

[↑ Back to docs](base_client_py_docs.md)

### `threading`

```
import numpy as np
import threading
import multiprocessing
```

[↑ Back to docs](base_client_py_docs.md)

### `threads`

```
        self.mt_active_workers = num_workers
        threads = []
        for i in range(num_workers):
```

[↑ Back to docs](base_client_py_docs.md)

### `time`

```
import os
import time
import logging
```

[↑ Back to docs](base_client_py_docs.md)

### `topk`

```
                assert ext == ".gt"
                topk, gt = gt_read_all(ground_truth_path)
                assert topk == self.data["topK"]
```

[↑ Back to docs](base_client_py_docs.md)

### `truth`

```
        """
        Compare the search results with ground truth to calculate recall.
        """
```

[↑ Back to docs](base_client_py_docs.md)

### `txt`

```
        if self.data["mode"] == "fulltext":
            assert ext == ".txt"
            for line in open(query_path, "r"):
```

[↑ Back to docs](base_client_py_docs.md)

### `type`

```
        else:
            raise TypeError("Unsupported type")

```

[↑ Back to docs](base_client_py_docs.md)

### `typing`

```
from abc import abstractmethod
from typing import Any
import subprocess
```

[↑ Back to docs](base_client_py_docs.md)


## U

### `Unsupport`

```
        else:
            raise TypeError("Unsupported type")

```

[↑ Back to docs](base_client_py_docs.md)

### `Unsupported`

```
        else:
            raise TypeError("Unsupported type")

```

[↑ Back to docs](base_client_py_docs.md)

### `Upload`

```
        """
        Upload data and build indexes (parameters are parsed by __init__).
        """
```

[↑ Back to docs](base_client_py_docs.md)

### `unsafe`

```
    def search_process_mainloop(self, is_express: bool):
        self.setup_clients(1)  # socket is unsafe to share among workers
        num_queries ...
```

[↑ Back to docs](base_client_py_docs.md)

### `upload`

```
    @abstractmethod
    def upload(self):
        """
```

[↑ Back to docs](base_client_py_docs.md)

### `url`

```

    def download_data(self, url, target_path):
        """
```

[↑ Back to docs](base_client_py_docs.md)

### `use`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](base_client_py_docs.md)

### `user_input`

```
        while(True):
            user_input = input()
            if user_input == 'Y' or user_input == 'y' :
```

[↑ Back to docs](base_client_py_docs.md)

### `utils`

```

from .utils import csr_read_all, gt_read_all, calculate_recall

```

[↑ Back to docs](base_client_py_docs.md)


## V

### `Value`

```
        self.mp_lock = multiprocessing.Lock()
        self.mp_query_batch = multiprocessing.Value("i", 10, lock=False)
        self.mp_next_begin = mu...
```

[↑ Back to docs](base_client_py_docs.md)

### `value`

```
            for query_id in range(query_mat.nrow):
                indices, values = query_mat.at(query_id)
                self.queries.append((indic...
```

[↑ Back to docs](base_client_py_docs.md)

### `values`

```
            for query_id in range(query_mat.nrow):
                indices, values = query_mat.at(query_id)
                self.queries.append((indic...
```

[↑ Back to docs](base_client_py_docs.md)

### `vector`

```
                self.queries.append(line)
        elif self.data["mode"] == "vector":
            if ext == ".hdf5":
```

[↑ Back to docs](base_client_py_docs.md)


## W

### `Workers`

```
                logging.info(
                    f"Collecting statistics for 30 minutes and print QPS so far every minute. Workers will report every ...
```

[↑ Back to docs](base_client_py_docs.md)

### `warm`

```
        sleep_cnt = 0
        done_warm_up = True
        if is_express:
```

[↑ Back to docs](base_client_py_docs.md)

### `wget`

```
            bz2_path = target_path + ".bz2"
            subprocess.run(["wget", "-O", bz2_path, url], check=True)
            subprocess.run(["bunzip2...
```

[↑ Back to docs](base_client_py_docs.md)

### `which`

```
        """
        The conf_path configuration file is parsed to extract the needed parameters, which are then all stored for use by other functions....
```

[↑ Back to docs](base_client_py_docs.md)

### `while`

```
              f"[Y/n]")
        while(True):
            user_input = input()
```

[↑ Back to docs](base_client_py_docs.md)

### `will`

```
                logging.info(
                    f"Collecting statistics for 30 minutes and print QPS so far every minute. Workers will report every ...
```

[↑ Back to docs](base_client_py_docs.md)

### `with`

```
            if ext == ".hdf5":
                with h5py.File(query_path, "r") as f:
                    self.queries = list(f["test"])
```

[↑ Back to docs](base_client_py_docs.md)

### `worker`

```
        self.mt_done_queries = 0
        self.mt_active_workers = 0
        self.mt_results = []
```

[↑ Back to docs](base_client_py_docs.md)

### `workers`

```
        self.mt_done_queries = 0
        self.mt_active_workers = 0
        self.mt_results = []
```

[↑ Back to docs](base_client_py_docs.md)

### `write`

```
                    line = json.dumps(result)
                    f.write(line + "\n")
            logging.info("query_result_path: {0}".format(result...
```

[↑ Back to docs](base_client_py_docs.md)


## _

### `__init__`

```

    def __init__(self, conf_path: str) -> None:
        """
```

[↑ Back to docs](base_client_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
