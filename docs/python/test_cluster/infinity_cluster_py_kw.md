# Keywords Index: infinity_cluster.py

**Source:** `python/test_cluster/infinity_cluster.py`
**Total Keywords:** 224

---


## A

### `AF_INET`

```
def is_port_in_use(port: int) -> bool:
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        return s.connect_ex(("localhost", port...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `ASAN_OPTIONS`

```
        my_env["LD_PRELOAD"] = ""
        my_env["ASAN_OPTIONS"] = ""
        self.process = subprocess.Popen(cmd, shell=False, env=my_env)
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `abc`

```
from abc import abstractmethod
import json
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `abspath`

```

sys.path.insert(0, os.path.abspath(os.path.join(os.path.dirname(__file__), "..", "..")))
from scripts import timeout_kill
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `abstractmethod`

```
from abc import abstractmethod
import json
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `add_client`

```
        http_ip, http_port = self.http_uri()
        self.add_client(f"http://{http_ip}:{http_port}/")
        if init:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `add_node`

```

    def add_node(self, node_name: str, config_path: str, init=True):
        runner = InfinityRunner(
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `admin`

```

    def set_admin(self, node_name: str):
        if self.leader_runner is not None and self.leader_name == node_name:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `after`

```
                raise Exception(
                    f"Node {node_name} is still alive after {wait_timeout_sec} seconds."
                )
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `alive`

```

                if node_info.node_status != "alive":
                    break
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `already`

```
        if self.process is not None:
            raise ValueError("Process is already initialized.")
        if config_path:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `and`

```
        logger = logging.getLogger(logger_name)
        logger.handlers.clear()
        logger.setLevel(logging.DEBUG)
```

[↑ Back to docs](infinity_cluster_py_docs.md)


## B

### `BaseInfinityRunner`

```

class BaseInfinityRunner:

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `because`

```
            self.logger.debug(
                f"Remove node {node_name} from the cluster because status is {node_info.node_status}."
            )
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `been`

```
            raise ValueError(
                f"Leader {self.leader_runner.node_name} has already been initialized."
            )
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `bool`

```
# https://stackoverflow.com/questions/2470971/fast-way-to-test-if-a-port-is-in-use-using-python
def is_port_in_use(port: int) -> bool:
    with socket...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `break`

```
            if self.process.poll() is None:
                break
            self.logger.debug(
```

[↑ Back to docs](infinity_cluster_py_docs.md)


## C

### `check_start`

```
        self.process = subprocess.Popen(cmd, shell=False, env=my_env)
        self.check_start()

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `class`

```

class BaseInfinityRunner:

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `clear`

```
        logger = logging.getLogger(logger_name)
        logger.handlers.clear()
        logger.setLevel(logging.DEBUG)
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `clear_log`

```
        else:
            self.clear_log()

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `client`

```
        http_ip, http_port = self.http_uri()
        self.add_client(f"http://{http_ip}:{http_port}/")
        if init:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `cluster`

```
        if self.logger_name is None:
            return "cluster.log"
        return f"{self.logger_name}.log"
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `cmd`

```
def convert_request_to_curl(method: str, header: dict, data: dict, url: str):
    cmd = "curl -sS --request {method} --url {url} {headers} --data '{da...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `code`

```
            raise RuntimeError(
                f"Failed to start process for node {self.node_name}, return code: {self.process.returncode}"
         ...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `com`

```

# https://stackoverflow.com/questions/2470971/fast-way-to-test-if-a-port-is-in-use-using-python
def is_port_in_use(port: int) -> bool:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `config`

```
        executable_path: str,
        config_path: str,
        init: bool = True,
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `config_path`

```
        executable_path: str,
        config_path: str,
        init: bool = True,
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `connect_ex`

```
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        return s.connect_ex(("localhost", port)) == 0

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `convert_request_to_curl`

```

def convert_request_to_curl(method: str, header: dict, data: dict, url: str):
    cmd = "curl -sS --request {method} --url {url} {headers} --data '{d...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `copy`

```
        self.logger.debug(f"Start process for node {self.node_name}: {cmd}")
        my_env = os.environ.copy()
        my_env["LD_PRELOAD"] = ""
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `curl`

```

def convert_request_to_curl(method: str, header: dict, data: dict, url: str):
    cmd = "curl -sS --request {method} --url {url} {headers} --data '{d...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `current_dir`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](infinity_cluster_py_docs.md)


## D

### `DEBUG`

```
        logger.handlers.clear()
        logger.setLevel(logging.DEBUG)
        stream_handler = logging.StreamHandler()
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `data`

```

def convert_request_to_curl(method: str, header: dict, data: dict, url: str):
    cmd = "curl -sS --request {method} --url {url} {headers} --data '{d...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `debug`

```
        cmd = [self.executable_path, f"--config={self.config_path}"]
        self.logger.debug(f"Start process for node {self.node_name}: {cmd}")
    ...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `def`

```

def convert_request_to_curl(method: str, header: dict, data: dict, url: str):
    cmd = "curl -sS --request {method} --url {url} {headers} --data '{d...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `del`

```

        file_handler = logging.FileHandler(self._log_filename(), mode="w", delay=True)
        file_handler.setLevel(logging.DEBUG)
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `delay`

```

        file_handler = logging.FileHandler(self._log_filename(), mode="w", delay=True)
        file_handler.setLevel(logging.DEBUG)
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `dict`

```

def convert_request_to_curl(method: str, header: dict, data: dict, url: str):
    cmd = "curl -sS --request {method} --url {url} {headers} --data '{d...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `dirname`

```

sys.path.insert(0, os.path.abspath(os.path.join(os.path.dirname(__file__), "..", "..")))
from scripts import timeout_kill
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `dumps`

```
    headers = " ".join([f"--header '{key}:{value}'" for key, value in header.items()])
    data = json.dumps(data)
    return cmd.format(method=method...
```

[↑ Back to docs](infinity_cluster_py_docs.md)


## E

### `Exception`

```
        if exc_type is not None:
            self.logger.error(f"Exception: {exc_val}")
        else:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `else`

```
            self.logger = logging.root
        else:
            self.logger = logger
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `env`

```
        self.logger.debug(f"Start process for node {self.node_name}: {cmd}")
        my_env = os.environ.copy()
        my_env["LD_PRELOAD"] = ""
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `environ`

```
        self.logger.debug(f"Start process for node {self.node_name}: {cmd}")
        my_env = os.environ.copy()
        my_env["LD_PRELOAD"] = ""
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `error`

```
        if exc_type is not None:
            self.logger.error(f"Exception: {exc_val}")
        else:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `exc_tb`

```

    def __exit__(self, exc_type, exc_val, exc_tb):
        self.clear()
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `exc_type`

```

    def __exit__(self, exc_type, exc_val, exc_tb):
        self.clear()
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `exc_val`

```

    def __exit__(self, exc_type, exc_val, exc_tb):
        self.clear()
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `executable_path`

```
        node_name: str,
        executable_path: str,
        config_path: str,
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `exists`

```
        log_file = self._log_filename()
        if os.path.exists(log_file):
            os.remove(log_file)
```

[↑ Back to docs](infinity_cluster_py_docs.md)


## F

### `Failed`

```
            raise RuntimeError(
                f"Failed to start process for node {self.node_name}, return code: {self.process.returncode}"
         ...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `False`

```
        my_env["ASAN_OPTIONS"] = ""
        self.process = subprocess.Popen(cmd, shell=False, env=my_env)
        self.check_start()
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `FileHandler`

```

        file_handler = logging.FileHandler(self._log_filename(), mode="w", delay=True)
        file_handler.setLevel(logging.DEBUG)
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `fast`

```

# https://stackoverflow.com/questions/2470971/fast-way-to-test-if-a-port-is-in-use-using-python
def is_port_in_use(port: int) -> bool:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `file_handler`

```

        file_handler = logging.FileHandler(self._log_filename(), mode="w", delay=True)
        file_handler.setLevel(logging.DEBUG)
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `first`

```
    def clear(self):
        # shutdown follower and learner first
        if self.leader_runner is not None:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `follower`

```
    def clear(self):
        # shutdown follower and learner first
        if self.leader_runner is not None:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `follower_name`

```

    def set_follower(self, follower_name: str):
        if self.leader_runner is None:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `follower_runner`

```
            raise ValueError("Leader has not been initialized.")
        follower_runner = self._get_runner(follower_name)
        leader_ip, leader_p...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `for`

```
    method = method.upper()
    headers = " ".join([f"--header '{key}:{value}'" for key, value in header.items()])
    data = json.dumps(data)
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `format`

```
    data = json.dumps(data)
    return cmd.format(method=method, headers=headers, data=data, url=url)

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `found`

```
        if node_name not in self.runners:
            raise ValueError(f"Node {node_name} not found in the cluster.")
        return self.runners[node...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `from`

```
from abc import abstractmethod
import json
```

[↑ Back to docs](infinity_cluster_py_docs.md)


## G

### `Give`

```
    def check_start(self):
        timeout = 10  # Give the process a moment to start
        start_time = time.time()
```

[↑ Back to docs](infinity_cluster_py_docs.md)


## H

### `handlers`

```
        logger = logging.getLogger(logger_name)
        logger.handlers.clear()
        logger.setLevel(logging.DEBUG)
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `has`

```
            raise ValueError(
                f"Leader {self.leader_runner.node_name} has already been initialized."
            )
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `header`

```

def convert_request_to_curl(method: str, header: dict, data: dict, url: str):
    cmd = "curl -sS --request {method} --url {url} {headers} --data '{d...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `headers`

```
def convert_request_to_curl(method: str, header: dict, data: dict, url: str):
    cmd = "curl -sS --request {method} --url {url} {headers} --data '{da...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http, http_network_util

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `http_addr`

```
    @abstractmethod
    def add_client(self, http_addr: str):
        pass
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `http_ip`

```
        self.load_config()
        http_ip, http_port = self.http_uri()
        self.add_client(f"http://{http_ip}:{http_port}/")
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `http_network_util`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http, http_network_util

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `http_port`

```
        self.load_config()
        http_ip, http_port = self.http_uri()
        self.add_client(f"http://{http_ip}:{http_port}/")
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `http_uri`

```
        self.load_config()
        http_ip, http_port = self.http_uri()
        self.add_client(f"http://{http_ip}:{http_port}/")
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `https`

```

# https://stackoverflow.com/questions/2470971/fast-way-to-test-if-a-port-is-in-use-using-python
def is_port_in_use(port: int) -> bool:
```

[↑ Back to docs](infinity_cluster_py_docs.md)


## I

### `INFO`

```
        stream_handler = logging.StreamHandler()
        stream_handler.setLevel(logging.INFO)
        logger.addHandler(stream_handler)
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `InfinityCluster`

```

class InfinityCluster:
    def __init__(
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `InfinityRunner`

```

class BaseInfinityRunner:

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `import`

```
from abc import abstractmethod
import json
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http, http_network_util

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `infinity_leader`

```
        if kill and self.leader_runner is not None:
            infinity_leader = self.leader_runner.client
            wait_timeout_sec = 10
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `info`

```
            )
        self.logger.info(
            f"Launch {self.node_name} successfully. pid: {self.process.pid}"
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `init`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http, http_network_util

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `init_logger`

```

    def init_logger(self, logger_name: str):
        logger = logging.getLogger(logger_name)
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `initialized`

```
        if self.process is not None:
            raise ValueError("Process is already initialized.")
        if config_path:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `insert`

```

sys.path.insert(0, os.path.abspath(os.path.join(os.path.dirname(__file__), "..", "..")))
from scripts import timeout_kill
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `int`

```
# https://stackoverflow.com/questions/2470971/fast-way-to-test-if-a-port-is-in-use-using-python
def is_port_in_use(port: int) -> bool:
    with socket...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `is_port_in_use`

```
# https://stackoverflow.com/questions/2470971/fast-way-to-test-if-a-port-is-in-use-using-python
def is_port_in_use(port: int) -> bool:
    with socket...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `items`

```
    method = method.upper()
    headers = " ".join([f"--header '{key}:{value}'" for key, value in header.items()])
    data = json.dumps(data)
```

[↑ Back to docs](infinity_cluster_py_docs.md)


## J

### `join`

```

sys.path.insert(0, os.path.abspath(os.path.join(os.path.dirname(__file__), "..", "..")))
from scripts import timeout_kill
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `json`

```
from abc import abstractmethod
import json
import logging
```

[↑ Back to docs](infinity_cluster_py_docs.md)


## K

### `Kill`

```
    def kill(self):
        self.logger.info(f"Kill node {self.node_name}")
        if self.process is None:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `key`

```
    method = method.upper()
    headers = " ".join([f"--header '{key}:{value}'" for key, value in header.items()])
    data = json.dumps(data)
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `keys`

```
        if self.leader_runner is not None:
            for runner_name in self.runners.keys():
                if runner_name != self.leader_name:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `kill`

```
sys.path.insert(0, os.path.abspath(os.path.join(os.path.dirname(__file__), "..", "..")))
from scripts import timeout_kill

```

[↑ Back to docs](infinity_cluster_py_docs.md)


## L

### `LD_PRELOAD`

```
        my_env = os.environ.copy()
        my_env["LD_PRELOAD"] = ""
        my_env["ASAN_OPTIONS"] = ""
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `Launch`

```
        self.logger.info(
            f"Launch {self.node_name} successfully. pid: {self.process.pid}"
        )
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `Leader`

```
            raise ValueError(
                f"Leader {self.leader_runner.node_name} has already been initialized."
            )
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `Learner`

```
        if self.leader_runner is None:
            raise ValueError("Learner has not been initialized.")
        learner_runner = self._get_runner(lea...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `Logger`

```
        init: bool = True,
        logger: logging.Logger = None,
    ):
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `leader`

```
        self.runners: dict[str, InfinityRunner] = {}
        self.leader_runner: InfinityRunner | None = None
        self.leader_name = None
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `leader_addr`

```
        follower_runner = self._get_runner(follower_name)
        leader_ip, leader_port = self.leader_addr()
        follower_runner.client.set_role_...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `leader_ip`

```
        follower_runner = self._get_runner(follower_name)
        leader_ip, leader_port = self.leader_addr()
        follower_runner.client.set_role_...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `leader_name`

```
        self.leader_runner: InfinityRunner | None = None
        self.leader_name = None
        self.logger_name = test_name
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `leader_port`

```
        follower_runner = self._get_runner(follower_name)
        leader_ip, leader_port = self.leader_addr()
        follower_runner.client.set_role_...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `leader_runner`

```
        self.runners: dict[str, InfinityRunner] = {}
        self.leader_runner: InfinityRunner | None = None
        self.leader_name = None
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `learner`

```
    def clear(self):
        # shutdown follower and learner first
        if self.leader_runner is not None:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `learner_name`

```

    def set_learner(self, learner_name: str):
        if self.leader_runner is None:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `learner_runner`

```
            raise ValueError("Learner has not been initialized.")
        learner_runner = self._get_runner(learner_name)
        leader_ip, leader_po...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `load`

```
            self.logger = logger
        self.load_config()
        http_ip, http_port = self.http_uri()
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `load_config`

```
            self.logger = logger
        self.load_config()
        http_ip, http_port = self.http_uri()
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `localhost`

```
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        return s.connect_ex(("localhost", port)) == 0

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `log`

```
import json
import logging
import subprocess
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `log_file`

```

    def _log_filename(self):
        if self.logger_name is None:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `logger`

```
        init: bool = True,
        logger: logging.Logger = None,
    ):
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `logger_name`

```
        self.leader_name = None
        self.logger_name = test_name

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `logging`

```
import json
import logging
import subprocess
```

[↑ Back to docs](infinity_cluster_py_docs.md)


## M

### `method`

```
from abc import abstractmethod
import json
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `mode`

```

        file_handler = logging.FileHandler(self._log_filename(), mode="w", delay=True)
        file_handler.setLevel(logging.DEBUG)
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `moment`

```
    def check_start(self):
        timeout = 10  # Give the process a moment to start
        start_time = time.time()
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `my_env`

```
        self.logger.debug(f"Start process for node {self.node_name}: {cmd}")
        my_env = os.environ.copy()
        my_env["LD_PRELOAD"] = ""
```

[↑ Back to docs](infinity_cluster_py_docs.md)


## N

### `Node`

```
        if node_name in self.runners:
            raise ValueError(f"Node {node_name} already exists in the cluster.")
        self.runners[node_name]...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `None`

```
        init: bool = True,
        logger: logging.Logger = None,
    ):
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `net`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http, http_network_util

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `network`

```
    sys.path.insert(0, parent_dir)
from infinity_http import infinity_http, http_network_util

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `network_config`

```
    def http_uri(self):
        http_ip = self.network_config["server_address"]
        http_port = self.network_config["http_port"]
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `node`

```
        self,
        node_name: str,
        executable_path: str,
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `node_info`

```
                time.sleep(0.5)
                node_info = infinity_leader.show_node(node_name)

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `node_name`

```
        self,
        node_name: str,
        executable_path: str,
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `node_status`

```

                if node_info.node_status != "alive":
                    break
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](infinity_cluster_py_docs.md)


## O

### `open`

```
        my_env["ASAN_OPTIONS"] = ""
        self.process = subprocess.Popen(cmd, shell=False, env=my_env)
        self.check_start()
```

[↑ Back to docs](infinity_cluster_py_docs.md)


## P

### `Popen`

```
        my_env["ASAN_OPTIONS"] = ""
        self.process = subprocess.Popen(cmd, shell=False, env=my_env)
        self.check_start()
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `Process`

```
        if self.process is not None:
            raise ValueError("Process is already initialized.")
        if config_path:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `pass`

```
    def init(self, config_path: str | None):
        pass

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `path`

```

sys.path.insert(0, os.path.abspath(os.path.join(os.path.dirname(__file__), "..", "..")))
from scripts import timeout_kill
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `peer_ip`

```
    def peer_uri(self):
        peer_ip = self.network_config["peer_ip"]
        peer_port = self.network_config["peer_port"]
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `peer_port`

```
        peer_ip = self.network_config["peer_ip"]
        peer_port = self.network_config["peer_port"]
        return peer_ip, peer_port
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `peer_uri`

```

    def peer_uri(self):
        peer_ip = self.network_config["peer_ip"]
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `pid`

```
        self.logger.info(
            f"Launch {self.node_name} successfully. pid: {self.process.pid}"
        )
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `poll`

```
        while time.time() - start_time < timeout:
            if self.process.poll() is None:
                break
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `port`

```
from abc import abstractmethod
import json
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `process`

```
import logging
import subprocess
import time
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `python`

```

# https://stackoverflow.com/questions/2470971/fast-way-to-test-if-a-port-is-in-use-using-python
def is_port_in_use(port: int) -> bool:
```

[↑ Back to docs](infinity_cluster_py_docs.md)


## Q

### `questions`

```

# https://stackoverflow.com/questions/2470971/fast-way-to-test-if-a-port-is-in-use-using-python
def is_port_in_use(port: int) -> bool:
```

[↑ Back to docs](infinity_cluster_py_docs.md)


## R

### `Remove`

```
            self.logger.debug(
                f"Remove node {node_name} from the cluster because status is {node_info.node_status}."
            )
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `RuntimeError`

```
        else:
            raise RuntimeError(
                f"Failed to start process for node {self.node_name}, return code: {self.process.returnco...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `raise`

```
        if self.process is not None:
            raise ValueError("Process is already initialized.")
        if config_path:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `remove`

```
        if os.path.exists(log_file):
            os.remove(log_file)

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `remove_node`

```

    def remove_node(self, node_name: str, kill: bool = False):
        runner = self._get_runner(node_name)
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `request`

```

def convert_request_to_curl(method: str, header: dict, data: dict, url: str):
    cmd = "curl -sS --request {method} --url {url} {headers} --data '{d...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `return`

```
    data = json.dumps(data)
    return cmd.format(method=method, headers=headers, data=data, url=url)

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `returncode`

```
            raise RuntimeError(
                f"Failed to start process for node {self.node_name}, return code: {self.process.returncode}"
         ...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `root`

```
        if logger is None:
            self.logger = logging.root
        else:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `runner`

```
        self.executable_path = executable_path
        self.runners: dict[str, InfinityRunner] = {}
        self.leader_runner: InfinityRunner | None ...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `runner_name`

```
        if self.leader_runner is not None:
            for runner_name in self.runners.keys():
                if runner_name != self.leader_name:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `runners`

```
        self.executable_path = executable_path
        self.runners: dict[str, InfinityRunner] = {}
        self.leader_runner: InfinityRunner | None ...
```

[↑ Back to docs](infinity_cluster_py_docs.md)


## S

### `SOCK_STREAM`

```
def is_port_in_use(port: int) -> bool:
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        return s.connect_ex(("localhost", port...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `Set`

```
        runner.client.set_role_standalone(node_name)
        self.logger.info(f"Set node {node_name} as standalone.")

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `Start`

```
        cmd = [self.executable_path, f"--config={self.config_path}"]
        self.logger.debug(f"Start process for node {self.node_name}: {cmd}")
    ...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `StreamHandler`

```
        logger.setLevel(logging.DEBUG)
        stream_handler = logging.StreamHandler()
        stream_handler.setLevel(logging.INFO)
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `scripts`

```
sys.path.insert(0, os.path.abspath(os.path.join(os.path.dirname(__file__), "..", "..")))
from scripts import timeout_kill

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `seconds`

```
                self.logger.debug(
                    f"Waiting for node {node_name} to open port {port} for {time.time() - start_time} seconds."
   ...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `self`

```
    def __init__(
        self,
        node_name: str,
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `server_address`

```
    def http_uri(self):
        http_ip = self.network_config["server_address"]
        http_port = self.network_config["http_port"]
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `set_admin`

```

    def set_admin(self, node_name: str):
        if self.leader_runner is not None and self.leader_name == node_name:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `set_follower`

```

    def set_follower(self, follower_name: str):
        if self.leader_runner is None:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `set_leader`

```

    def set_leader(self, leader_name: str):
        if self.leader_runner is not None:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `set_learner`

```

    def set_learner(self, learner_name: str):
        if self.leader_runner is None:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `set_retry`

```
        net = http_network_util(http_addr)
        net.set_retry()
        self.client = infinity_http(net=net)
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `set_role_admin`

```
        runner = self._get_runner(node_name)
        runner.client.set_role_admin()
        self.logger.info(f"Set node {node_name} as admin.")
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `set_role_follower`

```
        leader_ip, leader_port = self.leader_addr()
        follower_runner.client.set_role_follower(
            follower_name, f"{leader_ip}:{leader...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `set_role_leader`

```
        self.leader_runner = leader_runner
        leader_runner.client.set_role_leader(leader_name)
        self.logger.info(f"Set node {leader_name}...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `set_role_learner`

```
        leader_ip, leader_port = self.leader_addr()
        learner_runner.client.set_role_learner(
            learner_name, f"{leader_ip}:{leader_po...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `set_role_standalone`

```
        runner = self._get_runner(node_name)
        runner.client.set_role_standalone(node_name)
        self.logger.info(f"Set node {node_name} as s...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `set_standalone`

```

    def set_standalone(self, node_name: str):
        if self.leader_runner is not None and self.leader_name == node_name:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `shell`

```
        my_env["ASAN_OPTIONS"] = ""
        self.process = subprocess.Popen(cmd, shell=False, env=my_env)
        self.check_start()
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `show_node`

```
                time.sleep(0.5)
                node_info = infinity_leader.show_node(node_name)

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `shutdown`

```
    def clear(self):
        # shutdown follower and learner first
        if self.leader_runner is not None:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `sleep`

```
            )
            time.sleep(0.5)
        else:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `socket`

```
import os
import socket

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `stackoverflow`

```

# https://stackoverflow.com/questions/2470971/fast-way-to-test-if-a-port-is-in-use-using-python
def is_port_in_use(port: int) -> bool:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `standalone`

```

    def set_standalone(self, node_name: str):
        if self.leader_runner is not None and self.leader_name == node_name:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `start`

```
        self.process = subprocess.Popen(cmd, shell=False, env=my_env)
        self.check_start()

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `start_time`

```
        timeout = 10  # Give the process a moment to start
        start_time = time.time()
        while time.time() - start_time < timeout:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `status`

```

                if node_info.node_status != "alive":
                    break
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `still`

```
                raise Exception(
                    f"Node {node_name} is still alive after {wait_timeout_sec} seconds."
                )
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `str`

```
from abc import abstractmethod
import json
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `stream_handler`

```
        logger.setLevel(logging.DEBUG)
        stream_handler = logging.StreamHandler()
        stream_handler.setLevel(logging.INFO)
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `subprocess`

```
import logging
import subprocess
import time
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `successfully`

```
        self.logger.info(
            f"Launch {self.node_name} successfully. pid: {self.process.pid}"
        )
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `super`

```
        self.process = None
        super().__init__(node_name, executable_path, config_path, init, logger)

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `sys`

```
import tomli
import sys
import os
```

[↑ Back to docs](infinity_cluster_py_docs.md)


## T

### `True`

```
        config_path: str,
        init: bool = True,
        logger: logging.Logger = None,
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `test`

```

# https://stackoverflow.com/questions/2470971/fast-way-to-test-if-a-port-is-in-use-using-python
def is_port_in_use(port: int) -> bool:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `test_name`

```
    def __init__(
        self, executable_path: str, *, test_name: str = None
    ):
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `the`

```
    def check_start(self):
        timeout = 10  # Give the process a moment to start
        start_time = time.time()
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `time`

```
import subprocess
import time
import tomli
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `timeout`

```
sys.path.insert(0, os.path.abspath(os.path.join(os.path.dirname(__file__), "..", "..")))
from scripts import timeout_kill

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `timeout_kill`

```
sys.path.insert(0, os.path.abspath(os.path.join(os.path.dirname(__file__), "..", "..")))
from scripts import timeout_kill

```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `tomli`

```
import time
import tomli
import sys
```

[↑ Back to docs](infinity_cluster_py_docs.md)


## U

### `Uninit`

```
    def uninit(self):
        self.logger.info(f"Uninit node {self.node_name}")
        if self.process is None:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `uninit`

```
    @abstractmethod
    def uninit(self):
        pass
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `upper`

```
    cmd = "curl -sS --request {method} --url {url} {headers} --data '{data}'"
    method = method.upper()
    headers = " ".join([f"--header '{key}:{v...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `url`

```

def convert_request_to_curl(method: str, header: dict, data: dict, url: str):
    cmd = "curl -sS --request {method} --url {url} {headers} --data '{d...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `use`

```

# https://stackoverflow.com/questions/2470971/fast-way-to-test-if-a-port-is-in-use-using-python
def is_port_in_use(port: int) -> bool:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `using`

```

# https://stackoverflow.com/questions/2470971/fast-way-to-test-if-a-port-is-in-use-using-python
def is_port_in_use(port: int) -> bool:
```

[↑ Back to docs](infinity_cluster_py_docs.md)


## V

### `ValueError`

```
        if self.process is not None:
            raise ValueError("Process is already initialized.")
        if config_path:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `value`

```
    method = method.upper()
    headers = " ".join([f"--header '{key}:{value}'" for key, value in header.items()])
    data = json.dumps(data)
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `values`

```
        else:
            for runner in self.runners.values():
                runner.uninit()
```

[↑ Back to docs](infinity_cluster_py_docs.md)


## W

### `Waiting`

```
            self.logger.debug(
                f"Waiting for process to start for node {self.node_name}, wait time: {time.time() - start_time}"
      ...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `wait`

```
            self.logger.debug(
                f"Waiting for process to start for node {self.node_name}, wait time: {time.time() - start_time}"
      ...
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `wait_timeout_sec`

```
            infinity_leader = self.leader_runner.client
            wait_timeout_sec = 10
            start_time = time.time()
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `way`

```

# https://stackoverflow.com/questions/2470971/fast-way-to-test-if-a-port-is-in-use-using-python
def is_port_in_use(port: int) -> bool:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `while`

```
        start_time = time.time()
        while time.time() - start_time < timeout:
            if self.process.poll() is None:
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `with`

```
def is_port_in_use(port: int) -> bool:
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        return s.connect_ex(("localhost", port...
```

[↑ Back to docs](infinity_cluster_py_docs.md)


## _

### `__enter__`

```

    def __enter__(self):
        self.init_logger(self.logger_name)
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `__exit__`

```

    def __exit__(self, exc_type, exc_val, exc_tb):
        self.clear()
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `__init__`

```

    def __init__(
        self,
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `_get_runner`

```
            self.leader_runner = None
        runner = self._get_runner(node_name)
        runner.client.set_role_standalone(node_name)
```

[↑ Back to docs](infinity_cluster_py_docs.md)

### `_log_filename`

```

    def _log_filename(self):
        if self.logger_name is None:
```

[↑ Back to docs](infinity_cluster_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
