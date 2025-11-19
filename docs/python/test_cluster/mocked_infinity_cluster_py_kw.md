# Keywords Index: mocked_infinity_cluster.py

**Source:** `python/test_cluster/mocked_infinity_cluster.py`
**Total Keywords:** 206

---


## A

### `ACCEPT`

```
        self._run_cmd(f"ip link set {self.bridge_name} up")
        self._run_cmd(f"iptables -A FORWARD -i {self.bridge_name} -j ACCEPT")
        # se...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `abspath`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `add`

```

    def add_client(self, http_addr: str):
        net = mocked_http_network(self.ns_name, self.logger, self.use_sudo, http_addr)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `add_client`

```

    def add_client(self, http_addr: str):
        net = mocked_http_network(self.ns_name, self.logger, self.use_sudo, http_addr)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `add_node`

```

    def add_node(self, node_name: str, config_path: str):
        if node_name in self.runners:
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `addr`

```

    def add_client(self, http_addr: str):
        net = mocked_http_network(self.ns_name, self.logger, self.use_sudo, http_addr)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `already`

```
        if self.process is not None:
            raise ValueError("Process is already initialized.")
        if config_path:
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `are`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `args`

```
    def __init__(
        self, ns_name: str, logger: logging.Logger, use_sudo: bool, *args, **kwargs
    ):
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)


## B

### `basename`

```
    def load_config(self):
        if not os.path.basename(self.config_path).startswith("mock_"):
            config_dir, config_filename = os.path.sp...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `block_peer_net`

```

    def block_peer_net(self, node_name: str):
        cur_runner: MockedInfinityRunner = self._get_runner(node_name)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `bool`

```
    def __init__(
        self, ns_name: str, logger: logging.Logger, use_sudo: bool, *args, **kwargs
    ):
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `br0`

```
        self.ns_prefix = "ns"
        self.bridge_name = "br0"
        self.mock_ip_prefix = "17.0.0."
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `bridge`

```
        self.ns_prefix = "ns"
        self.bridge_name = "br0"
        self.mock_ip_prefix = "17.0.0."
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `bridge_name`

```
        self.ns_prefix = "ns"
        self.bridge_name = "br0"
        self.mock_ip_prefix = "17.0.0."
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)


## C

### `CalledProcessError`

```
            )
        except subprocess.CalledProcessError as e:
            raise InfinityException(
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `capture_output`

```
            result = subprocess.run(
                cmd, shell=True, capture_output=True, text=True, check=True
            )
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `check`

```
            result = subprocess.run(
                cmd, shell=True, capture_output=True, text=True, check=True
            )
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `check_start`

```
        self.process = subprocess.Popen(run_cmd, shell=True)
        self.check_start()

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `class`

```

class http_result:
    def __init__(self, error_code: int, json: json):
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `clear`

```

    def _clear_node_ns(self, node_name: str):
        cur_runner: MockedInfinityRunner = self.runners[node_name]
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `client`

```

    def add_client(self, http_addr: str):
        net = mocked_http_network(self.ns_name, self.logger, self.use_sudo, http_addr)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `cluster`

```
import tomli_w
from infinity_cluster import (
    InfinityRunner,
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `cmd`

```

        cmd = convert_request_to_curl(method, header, data, url)
        cmd = f"ip netns exec {self.ns_name} {cmd}"
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `common`

```
from infinity.errors import ErrorCode
from infinity.common import InfinityException

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `config`

```
        executable_path: str,
        config_path: str,
        logger: logging.Logger,
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `config_dir`

```
        if not os.path.basename(self.config_path).startswith("mock_"):
            config_dir, config_filename = os.path.split(self.config_path)
     ...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `config_filename`

```
        if not os.path.basename(self.config_path).startswith("mock_"):
            config_dir, config_filename = os.path.split(self.config_path)
     ...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `config_path`

```
        executable_path: str,
        config_path: str,
        logger: logging.Logger,
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `convert_request_to_curl`

```
    InfinityCluster,
    convert_request_to_curl,
)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `copyfile`

```
            mock_config_path = os.path.join(config_dir, f"mock_{config_filename}")
            shutil.copyfile(self.config_path, mock_config_path)
   ...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `cur_ip_suffix`

```
        self.mock_ip_mask = 24
        self.cur_ip_suffix = 1

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `cur_runner`

```
    def _clear_node_ns(self, node_name: str):
        cur_runner: MockedInfinityRunner = self.runners[node_name]
        ns_name = cur_runner.ns_name
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `current_dir`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)


## D

### `DROP`

```
        self._run_cmd(
            f"ip netns exec {ns} iptables -A INPUT -s {peer_ip} -p tcp --dport {peer_port} -j DROP",
            check=True,
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `data`

```

    def request_inner(self, url, method, header={}, data={}) -> http_result:
        logging.debug("url: " + url)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `debug`

```
    def request_inner(self, url, method, header={}, data={}) -> http_result:
        logging.debug("url: " + url)

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `def`

```
class http_result:
    def __init__(self, error_code: int, json: json):
        self.error_code = error_code
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `delete`

```
        self._run_cmd(f"ip link set {veth_br_name} down")
        self._run_cmd(f"ip link delete {veth_br_name}")
        self._run_cmd(f"ip netns del...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `dev`

```
        mock_ip = self._next_mock_ip()
        self._run_cmd(f"ip addr add {mock_ip} dev {self.bridge_name}")
        self.host_ip, mask = mock_ip.spl...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `dirname`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `disconnect`

```

    def disconnect(self, node_name: str):
        cur_runner: MockedInfinityRunner = self._get_runner(node_name)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `down`

```

        self._run_cmd(f"ip netns exec {ns_name} ip link set {veth_name} down")
        self._run_cmd(f"ip link set {veth_br_name} down")
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `dport`

```
        self._run_cmd(
            f"ip netns exec {ns} iptables -A INPUT -s {peer_ip} -p tcp --dport {peer_port} -j DROP",
            check=True,
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `dump`

```
            with open(self.config_path, "wb") as f:
                tomli_w.dump(config, f)
        super().load_config()
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)


## E

### `ErrorCode`

```
import os
from infinity.errors import ErrorCode
from infinity.common import InfinityException
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `Exception`

```
from infinity.errors import ErrorCode
from infinity.common import InfinityException

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `error`

```
import os
from infinity.errors import ErrorCode
from infinity.common import InfinityException
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `error_code`

```
class http_result:
    def __init__(self, error_code: int, json: json):
        self.error_code = error_code
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `error_msg`

```
            raise InfinityException(
                error_code=ErrorCode.INFINITY_IS_INITING, error_msg=str(e)
            )
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `errors`

```
import os
from infinity.errors import ErrorCode
from infinity.common import InfinityException
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `except`

```
            )
        except subprocess.CalledProcessError as e:
            raise InfinityException(
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `exec`

```
        cmd = convert_request_to_curl(method, header, data, url)
        cmd = f"ip netns exec {self.ns_name} {cmd}"
        if self.use_sudo:
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `executable_path`

```
        node_name: str,
        executable_path: str,
        config_path: str,
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `exists`

```
        if node_name in self.runners:
            raise ValueError(f"Node {node_name} already exists in the cluster.")
        ns_name = f"{self.ns_pr...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `exit`

```
            self.logger.error("Network namespaces are only supported on Linux.")
            exit()

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)


## F

### `FORWARD`

```
        self._run_cmd(f"ip link set {self.bridge_name} up")
        self._run_cmd(f"iptables -A FORWARD -i {self.bridge_name} -j ACCEPT")
        # se...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `Failed`

```
        except json.JSONDecodeError as e:
            raise Exception(f"Failed to parse response: {e}")
        error_code = result["error_code"]
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `False`

```
        *,
        use_sudo: bool = False,
    ):
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `for`

```
import logging
import platform
import shutil
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `from`

```
import tomli_w
from infinity_cluster import (
    InfinityRunner,
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)


## H

### `header`

```

    def request_inner(self, url, method, header={}, data={}) -> http_result:
        logging.debug("url: " + url)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `host_ip`

```
        mock_ip: str,
        host_ip: str,
        ns_name: str,
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `http_addr`

```

    def add_client(self, http_addr: str):
        net = mocked_http_network(self.ns_name, self.logger, self.use_sudo, http_addr)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `http_network_util`

```
    sys.path.insert(0, parent_dir)
from infinity_http import http_network_util, infinity_http

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `http_result`

```

class http_result:
    def __init__(self, error_code: int, json: json):
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)


## I

### `INFINITY_IS_INITING`

```
            raise InfinityException(
                error_code=ErrorCode.INFINITY_IS_INITING, error_msg=str(e)
            )
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `INPUT`

```
        self._run_cmd(
            f"ip netns exec {ns} iptables -A INPUT -s {peer_ip} -p tcp --dport {peer_port} -j DROP",
            check=True,
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `InfinityCluster`

```
    InfinityRunner,
    InfinityCluster,
    convert_request_to_curl,
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `InfinityException`

```
from infinity.errors import ErrorCode
from infinity.common import InfinityException

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `InfinityRunner`

```
from infinity_cluster import (
    InfinityRunner,
    InfinityCluster,
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `import`

```
import json
import logging
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `infinity`

```
import tomli_w
from infinity_cluster import (
    InfinityRunner,
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `infinity_cluster`

```
import tomli_w
from infinity_cluster import (
    InfinityRunner,
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `infinity_http`

```
    sys.path.insert(0, parent_dir)
from infinity_http import http_network_util, infinity_http

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `info`

```
        mock_ip = self._next_mock_ip()
        self.logger.info(f"ns_name: {ns_name}, mock_ip: {mock_ip}")
        self._run_cmd(
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `init`

```
import tomli_w
from infinity_cluster import (
    InfinityRunner,
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `initialized`

```
        if self.process is not None:
            raise ValueError("Process is already initialized.")
        if config_path:
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `insert`

```
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
from infinity_http import http_network_util, infinity_http
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `int`

```
class http_result:
    def __init__(self, error_code: int, json: json):
        self.error_code = error_code
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `ip_forward`

```
        self._run_cmd(f"iptables -A FORWARD -i {self.bridge_name} -j ACCEPT")
        # self._run_cmd(f"sysctl -w net.ipv4.ip_forward=1")

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `iptables`

```
        self._run_cmd(
            f"ip netns exec {ns} iptables -A INPUT -s {peer_ip} -p tcp --dport {peer_port} -j DROP",
            check=True,
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `ipv4`

```
        self._run_cmd(f"iptables -A FORWARD -i {self.bridge_name} -j ACCEPT")
        # self._run_cmd(f"sysctl -w net.ipv4.ip_forward=1")

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)


## J

### `JSONDecodeError`

```
            result = json.loads(result.stdout)
        except json.JSONDecodeError as e:
            raise Exception(f"Failed to parse response: {e}")
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `join`

```
            config_dir, config_filename = os.path.split(self.config_path)
            mock_config_path = os.path.join(config_dir, f"mock_{config_filen...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `json`

```
import json
import logging
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `json_`

```
        self.error_code = error_code
        self.json_ = json

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)


## K

### `keys`

```
        self._run_cmd(f"ip link delete {self.bridge_name}")
        for node_name in self.runners.keys():
            self._clear_node_ns(node_name)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `kwargs`

```
    def __init__(
        self, ns_name: str, logger: logging.Logger, use_sudo: bool, *args, **kwargs
    ):
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)


## L

### `Linux`

```
    def _check_prerequisites(self):
        if platform.system() != "Linux":
            self.logger.error("Network namespaces are only supported on L...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `Logger`

```
    def __init__(
        self, ns_name: str, logger: logging.Logger, use_sudo: bool, *args, **kwargs
    ):
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `len`

```
            )
        if len(result.stdout) == 0:
            return http_result(0, None)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `link`

```

        self._run_cmd(f"ip netns exec {ns_name} ip link set {veth_name} down")
        self._run_cmd(f"ip link set {veth_br_name} down")
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `load`

```
        try:
            result = json.loads(result.stdout)
        except json.JSONDecodeError as e:
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `load_config`

```
            self.config_path = config_path
            self.load_config()

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `loads`

```
        try:
            result = json.loads(result.stdout)
        except json.JSONDecodeError as e:
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `logger`

```
    def __init__(
        self, ns_name: str, logger: logging.Logger, use_sudo: bool, *args, **kwargs
    ):
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `logging`

```
import json
import logging
import platform
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `long`

```
        if len(veth_name) > 15 or len(veth_br_name) > 15:
            raise ValueError(f"veth name too long: {veth_name}, {veth_br_name}")
        ret...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)


## M

### `MockInfinityCluster`

```

class MockInfinityCluster(InfinityCluster):
    def __init__(
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `MockedInfinityRunner`

```

class MockedInfinityRunner(InfinityRunner):
    def __init__(
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `mask`

```
        self.mock_ip_prefix = "17.0.0."
        self.mock_ip_mask = 24
        self.cur_ip_suffix = 1
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `master`

```
        self._run_cmd(f"ip link set {veth_br_name} down")
        self._run_cmd(f"ip link set {veth_br_name} nomaster")

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `method`

```

    def request_inner(self, url, method, header={}, data={}) -> http_result:
        logging.debug("url: " + url)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `minio_ip`

```
            minio_url = obj_storage_config["url"]
            minio_ip, minio_port = minio_url.split(":")
            new_minio_url = f"{self.host_ip}...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `minio_port`

```
            minio_url = obj_storage_config["url"]
            minio_ip, minio_port = minio_url.split(":")
            new_minio_url = f"{self.host_ip}...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `minio_url`

```
            obj_storage_config = config["storage"]["object_storage"]
            minio_url = obj_storage_config["url"]
            minio_ip, minio_por...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `mock_`

```
        self,
        mock_ip: str,
        host_ip: str,
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `mock_config_path`

```
            config_dir, config_filename = os.path.split(self.config_path)
            mock_config_path = os.path.join(config_dir, f"mock_{config_filen...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `mock_ip`

```
        self,
        mock_ip: str,
        host_ip: str,
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `mock_ip_mask`

```
        self.mock_ip_prefix = "17.0.0."
        self.mock_ip_mask = 24
        self.cur_ip_suffix = 1
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `mock_ip_prefix`

```
        self.bridge_name = "br0"
        self.mock_ip_prefix = "17.0.0."
        self.mock_ip_mask = 24
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `mocked_http_network`

```

class mocked_http_network(http_network_util):
    def __init__(
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)


## N

### `Network`

```
        if platform.system() != "Linux":
            self.logger.error("Network namespaces are only supported on Linux.")
            exit()
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `Node`

```
        if node_name in self.runners:
            raise ValueError(f"Node {node_name} already exists in the cluster.")
        ns_name = f"{self.ns_pr...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `None`

```
        if len(result.stdout) == 0:
            return http_result(0, None)
        try:
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `name`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `namespaces`

```
        if platform.system() != "Linux":
            self.logger.error("Network namespaces are only supported on Linux.")
            exit()
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `net`

```
    sys.path.insert(0, parent_dir)
from infinity_http import http_network_util, infinity_http

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `netns`

```
        cmd = convert_request_to_curl(method, header, data, url)
        cmd = f"ip netns exec {self.ns_name} {cmd}"
        if self.use_sudo:
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `network`

```
    sys.path.insert(0, parent_dir)
from infinity_http import http_network_util, infinity_http

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `network_config`

```
    def peer_uri(self):
        peer_port = self.network_config["peer_port"]
        return self.mock_ip, peer_port
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `new_minio_url`

```
            minio_ip, minio_port = minio_url.split(":")
            new_minio_url = f"{self.host_ip}:{minio_port}"
            obj_storage_config["url...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `node_name`

```
        ns_name: str,
        node_name: str,
        executable_path: str,
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `nomaster`

```
        self._run_cmd(f"ip link set {veth_br_name} down")
        self._run_cmd(f"ip link set {veth_br_name} nomaster")

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `not`

```
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
    sys.path.insert(0, parent_dir)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `ns_name`

```
    def __init__(
        self, ns_name: str, logger: logging.Logger, use_sudo: bool, *args, **kwargs
    ):
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `ns_prefix`

```
        super().__init__(executable_path, test_name=test_name)
        self.ns_prefix = "ns"
        self.bridge_name = "br0"
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)


## O

### `obj_storage_config`

```
            config = tomli.load(f)
            obj_storage_config = config["storage"]["object_storage"]
            minio_url = obj_storage_config["ur...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `object_storage`

```
            config = tomli.load(f)
            obj_storage_config = config["storage"]["object_storage"]
            minio_url = obj_storage_config["ur...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `only`

```
        if platform.system() != "Linux":
            self.logger.error("Network namespaces are only supported on Linux.")
            exit()
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `open`

```
            run_cmd = f"sudo {run_cmd}"
        self.process = subprocess.Popen(run_cmd, shell=True)
        self.check_start()
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)


## P

### `Popen`

```
            run_cmd = f"sudo {run_cmd}"
        self.process = subprocess.Popen(run_cmd, shell=True)
        self.check_start()
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `Process`

```
            )
        except subprocess.CalledProcessError as e:
            raise InfinityException(
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `parent_dir`

```
current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
if parent_dir not in sys.path:
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `parse`

```
        except json.JSONDecodeError as e:
            raise Exception(f"Failed to parse response: {e}")
        error_code = result["error_code"]
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `pass`

```
if __name__ == "__main__":
    pass

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `path`

```

current_dir = os.path.dirname(os.path.abspath(__file__))
parent_dir = os.path.dirname(current_dir)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `peer`

```

    def peer_uri(self):
        peer_port = self.network_config["peer_port"]
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `peer_ip`

```
            network_config["server_address"] = self.mock_ip
            network_config["peer_ip"] = self.mock_ip

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `peer_port`

```
    def peer_uri(self):
        peer_port = self.network_config["peer_port"]
        return self.mock_ip, peer_port
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `peer_uri`

```

    def peer_uri(self):
        peer_port = self.network_config["peer_port"]
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `ping`

```
        ns_name = f"{self.ns_prefix}_{node_name}"
        mock_ip = self._connect_to_bridge(ns_name, ping=True)
        runner = MockedInfinityRunner(
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `platform`

```
import logging
import platform
import shutil
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `pop`

```
        error_code = result["error_code"]
        result.pop("error_code")
        return http_result(error_code, result)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `process`

```
import shutil
import subprocess
import sys
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)


## R

### `raise`

```
        except subprocess.CalledProcessError as e:
            raise InfinityException(
                error_code=ErrorCode.INFINITY_IS_INITING, erro...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `raise_exception`

```

    def raise_exception(self, resp):
        if resp.error_code != 0:
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `reconnect`

```

    def reconnect(self, node_name: str):
        cur_runner: MockedInfinityRunner = self._get_runner(node_name)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `remove_node`

```

    def remove_node(self, node_name: str):
        self._clear_node_ns(node_name)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `request_inner`

```

    def request_inner(self, url, method, header={}, data={}) -> http_result:
        logging.debug("url: " + url)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `resp`

```
        except json.JSONDecodeError as e:
            raise Exception(f"Failed to parse response: {e}")
        error_code = result["error_code"]
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `response`

```
        except json.JSONDecodeError as e:
            raise Exception(f"Failed to parse response: {e}")
        error_code = result["error_code"]
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `restore_peer_net`

```

    def restore_peer_net(self, node_name: str):
        cur_runner: MockedInfinityRunner = self._get_runner(node_name)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `result`

```

class http_result:
    def __init__(self, error_code: int, json: json):
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `return`

```
    def json(self):
        return self.json_

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `run`

```
        try:
            result = subprocess.run(
                cmd, shell=True, capture_output=True, text=True, check=True
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `run_cmd`

```

        run_cmd = f"{self.executable_path} --config={self.config_path} 2>&1"
        run_cmd = f"ip netns exec {self.ns_name} {run_cmd}"
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `runner`

```
    def _clear_node_ns(self, node_name: str):
        cur_runner: MockedInfinityRunner = self.runners[node_name]
        ns_name = cur_runner.ns_name
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `runners`

```
    def _clear_node_ns(self, node_name: str):
        cur_runner: MockedInfinityRunner = self.runners[node_name]
        ns_name = cur_runner.ns_name
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)


## S

### `self`

```
class http_result:
    def __init__(self, error_code: int, json: json):
        self.error_code = error_code
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `server_address`

```
            network_config = config["network"]
            network_config["server_address"] = self.mock_ip
            network_config["peer_ip"] = sel...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `set`

```
        net = mocked_http_network(self.ns_name, self.logger, self.use_sudo, http_addr)
        net.set_retry()
        self.client = infinity_http(net...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `set_retry`

```
        net = mocked_http_network(self.ns_name, self.logger, self.use_sudo, http_addr)
        net.set_retry()
        self.client = infinity_http(net...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `shell`

```
            result = subprocess.run(
                cmd, shell=True, capture_output=True, text=True, check=True
            )
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `shutil`

```
import platform
import shutil
import subprocess
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `split`

```
        if not os.path.basename(self.config_path).startswith("mock_"):
            config_dir, config_filename = os.path.split(self.config_path)
     ...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `startswith`

```
    def load_config(self):
        if not os.path.basename(self.config_path).startswith("mock_"):
            config_dir, config_filename = os.path.sp...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `stdout`

```
            )
        if len(result.stdout) == 0:
            return http_result(0, None)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `storage`

```
            config = tomli.load(f)
            obj_storage_config = config["storage"]["object_storage"]
            minio_url = obj_storage_config["ur...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `str`

```
    def __init__(
        self, ns_name: str, logger: logging.Logger, use_sudo: bool, *args, **kwargs
    ):
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `subprocess`

```
import shutil
import subprocess
import sys
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `sudo`

```
    def __init__(
        self, ns_name: str, logger: logging.Logger, use_sudo: bool, *args, **kwargs
    ):
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `super`

```
    ):
        super().__init__(*args, **kwargs)
        self.ns_name = ns_name
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `supported`

```
        if platform.system() != "Linux":
            self.logger.error("Network namespaces are only supported on Linux.")
            exit()
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `sys`

```
import subprocess
import sys

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `sysctl`

```
        self._run_cmd(f"iptables -A FORWARD -i {self.bridge_name} -j ACCEPT")
        # self._run_cmd(f"sysctl -w net.ipv4.ip_forward=1")

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `system`

```
    def _check_prerequisites(self):
        if platform.system() != "Linux":
            self.logger.error("Network namespaces are only supported on L...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)


## T

### `True`

```
            result = subprocess.run(
                cmd, shell=True, capture_output=True, text=True, check=True
            )
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `tcp`

```
        self._run_cmd(
            f"ip netns exec {ns} iptables -A INPUT -s {peer_ip} -p tcp --dport {peer_port} -j DROP",
            check=True,
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `test_name`

```
        *,
        test_name: str = None,
        use_sudo: bool = False,
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `text`

```
            result = subprocess.run(
                cmd, shell=True, capture_output=True, text=True, check=True
            )
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `the`

```
        if node_name in self.runners:
            raise ValueError(f"Node {node_name} already exists in the cluster.")
        ns_name = f"{self.ns_pr...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `tomli`

```

import tomli
import tomli_w
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `tomli_w`

```
import tomli
import tomli_w
from infinity_cluster import (
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `too`

```
        if len(veth_name) > 15 or len(veth_br_name) > 15:
            raise ValueError(f"veth name too long: {veth_name}, {veth_br_name}")
        ret...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `try`

```
        self.logger.debug(f"cmd: {cmd}")
        try:
            result = subprocess.run(
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `type`

```
        self._run_cmd(f"ip link delete {self.bridge_name}", check=False)
        self._run_cmd(f"ip link add {self.bridge_name} type bridge")
        ...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)


## U

### `url`

```
    InfinityCluster,
    convert_request_to_curl,
)
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `use_sudo`

```
    def __init__(
        self, ns_name: str, logger: logging.Logger, use_sudo: bool, *args, **kwargs
    ):
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)


## V

### `ValueError`

```
        if self.process is not None:
            raise ValueError("Process is already initialized.")
        if config_path:
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `veth`

```
        ns_name = cur_runner.ns_name
        veth_name, veth_br_name = self.__veth_name_pair(ns_name)

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `veth_br_name`

```
        ns_name = cur_runner.ns_name
        veth_name, veth_br_name = self.__veth_name_pair(ns_name)

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `veth_name`

```
        ns_name = cur_runner.ns_name
        veth_name, veth_br_name = self.__veth_name_pair(ns_name)

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)


## W

### `with`

```
    def load_config(self):
        if not os.path.basename(self.config_path).startswith("mock_"):
            config_dir, config_filename = os.path.sp...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)


## _

### `__enter__`

```

    def __enter__(self):
        super().__enter__()
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `__init__`

```
class http_result:
    def __init__(self, error_code: int, json: json):
        self.error_code = error_code
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `__veth_name_pair`

```
        ns_name = cur_runner.ns_name
        veth_name, veth_br_name = self.__veth_name_pair(ns_name)

```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `_check_prerequisites`

```
        super().__enter__()
        self._check_prerequisites()
        self._prepare_bridge()
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `_clear_node_ns`

```

    def _clear_node_ns(self, node_name: str):
        cur_runner: MockedInfinityRunner = self.runners[node_name]
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `_connect_to_bridge`

```
        ns_name = f"{self.ns_prefix}_{node_name}"
        mock_ip = self._connect_to_bridge(ns_name, ping=True)
        runner = MockedInfinityRunner(
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `_get_runner`

```
    def disconnect(self, node_name: str):
        cur_runner: MockedInfinityRunner = self._get_runner(node_name)
        veth_name, veth_br_name = sel...
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `_next_mock_ip`

```

    def _next_mock_ip(self):
        mock_ip = f"{self.mock_ip_prefix}{self.cur_ip_suffix}/{self.mock_ip_mask}"
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `_prepare_bridge`

```
        self._check_prerequisites()
        self._prepare_bridge()
        return self
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `_run_cmd`

```

        self._run_cmd(f"ip netns exec {ns_name} ip link set {veth_name} down")
        self._run_cmd(f"ip link set {veth_br_name} down")
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)

### `_vbr`

```
        veth_name = f"{ns_name}_v"
        veth_br_name = f"{ns_name}_vbr"
        if len(veth_name) > 15 or len(veth_br_name) > 15:
```

[↑ Back to docs](mocked_infinity_cluster_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
