# Keywords Index: mock_follower.toml

**Source:** `conf/mock_follower.toml`
**Total Keywords:** 63

---


## A

### `access_key`

```
bucket_name = "infinity"
access_key = "minioadmin"
secret_key = "minioadmin"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `admin`

```
time_zone = "utc-8"
server_mode = "admin"

```

[↑ Back to docs](mock_follower_toml_docs.md)


## B

### `bucket_name`

```
url = "17.0.0.1:9005"
bucket_name = "infinity"
access_key = "minioadmin"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `buffer`

```

[buffer]
buffer_manager_size = "4GB"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `buffer_manager_size`

```
[buffer]
buffer_manager_size = "4GB"
lru_num = 7
```

[↑ Back to docs](mock_follower_toml_docs.md)


## C

### `checkpoint_interval`

```
wal_dir = "/var/infinity/follower/wal"
checkpoint_interval = "86400s"
wal_compact_threshold = "1GB"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `cleanup_interval`

```
optimize_interval = "10s"
cleanup_interval = "60s"
compact_interval = "120s"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `client_port`

```
http_port = 23822
client_port = 23819
connection_pool_size = 128
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `compact_interval`

```
cleanup_interval = "60s"
compact_interval = "120s"
mem_index_capacity = 65536
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `connection_pool_size`

```
client_port = 23819
connection_pool_size = 128
peer_ip = "17.0.0.3"
```

[↑ Back to docs](mock_follower_toml_docs.md)


## D

### `data`

```
persistence_dir = "/var/infinity/follower/persistence"
data_dir = "/var/infinity/follower/data"
optimize_interval = "10s"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `data_dir`

```
persistence_dir = "/var/infinity/follower/persistence"
data_dir = "/var/infinity/follower/data"
optimize_interval = "10s"
```

[↑ Back to docs](mock_follower_toml_docs.md)


## E

### `enable_https`

```
secret_key = "minioadmin"
enable_https = false

```

[↑ Back to docs](mock_follower_toml_docs.md)


## F

### `false`

```
log_dir = "/var/infinity/follower/log"
log_to_stdout = false
log_file_max_size = "10GB"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `follower`

```
log_filename = "infinity.log"
log_dir = "/var/infinity/follower/log"
log_to_stdout = false
```

[↑ Back to docs](mock_follower_toml_docs.md)


## G

### `general`

```
[general]
version = "0.6.5"
```

[↑ Back to docs](mock_follower_toml_docs.md)


## H

### `http_port`

```
postgres_port = 5434
http_port = 23822
client_port = 23819
```

[↑ Back to docs](mock_follower_toml_docs.md)


## I

### `infinity`

```
[log]
log_filename = "infinity.log"
log_dir = "/var/infinity/follower/log"
```

[↑ Back to docs](mock_follower_toml_docs.md)


## L

### `log`

```

[log]
log_filename = "infinity.log"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `log_dir`

```
log_filename = "infinity.log"
log_dir = "/var/infinity/follower/log"
log_to_stdout = false
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `log_file_max_size`

```
log_to_stdout = false
log_file_max_size = "10GB"
log_file_rotate_count = 10
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `log_file_rotate_count`

```
log_file_max_size = "10GB"
log_file_rotate_count = 10
log_level = "trace"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `log_filename`

```
[log]
log_filename = "infinity.log"
log_dir = "/var/infinity/follower/log"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `log_level`

```
log_file_rotate_count = 10
log_level = "trace"

```

[↑ Back to docs](mock_follower_toml_docs.md)

### `log_to_stdout`

```
log_dir = "/var/infinity/follower/log"
log_to_stdout = false
log_file_max_size = "10GB"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `lru_num`

```
buffer_manager_size = "4GB"
lru_num = 7
temp_dir = "/var/infinity/follower/tmp"
```

[↑ Back to docs](mock_follower_toml_docs.md)


## M

### `mem_index_capacity`

```
compact_interval = "120s"
mem_index_capacity = 65536
storage_type = "minio"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `memindex_memory_quota`

```
temp_dir = "/var/infinity/follower/tmp"
memindex_memory_quota = "1GB"

```

[↑ Back to docs](mock_follower_toml_docs.md)

### `minio`

```
mem_index_capacity = 65536
storage_type = "minio"

```

[↑ Back to docs](mock_follower_toml_docs.md)

### `minioadmin`

```
bucket_name = "infinity"
access_key = "minioadmin"
secret_key = "minioadmin"
```

[↑ Back to docs](mock_follower_toml_docs.md)


## N

### `network`

```

[network]
server_address = "17.0.0.3"
```

[↑ Back to docs](mock_follower_toml_docs.md)


## O

### `object_storage`

```

[storage.object_storage]
url = "17.0.0.1:9005"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `only_write`

```
wal_compact_threshold = "1GB"
wal_flush = "only_write"

```

[↑ Back to docs](mock_follower_toml_docs.md)

### `optimize_interval`

```
data_dir = "/var/infinity/follower/data"
optimize_interval = "10s"
cleanup_interval = "60s"
```

[↑ Back to docs](mock_follower_toml_docs.md)


## P

### `peer_connect_timeout`

```
peer_retry_count = 0
peer_connect_timeout = 2000
peer_recv_timeout = 0
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `peer_ip`

```
connection_pool_size = 128
peer_ip = "17.0.0.3"
peer_port = 23852
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `peer_port`

```
peer_ip = "17.0.0.3"
peer_port = 23852
peer_retry_delay = 0
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `peer_recv_timeout`

```
peer_connect_timeout = 2000
peer_recv_timeout = 0
peer_send_timeout = 0
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `peer_retry_count`

```
peer_retry_delay = 0
peer_retry_count = 0
peer_connect_timeout = 2000
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `peer_retry_delay`

```
peer_port = 23852
peer_retry_delay = 0
peer_retry_count = 0
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `peer_send_timeout`

```
peer_recv_timeout = 0
peer_send_timeout = 0

```

[↑ Back to docs](mock_follower_toml_docs.md)

### `persistence`

```
[storage]
persistence_dir = "/var/infinity/follower/persistence"
data_dir = "/var/infinity/follower/data"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `persistence_dir`

```
[storage]
persistence_dir = "/var/infinity/follower/persistence"
data_dir = "/var/infinity/follower/data"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `postgres_port`

```
server_address = "17.0.0.3"
postgres_port = 5434
http_port = 23822
```

[↑ Back to docs](mock_follower_toml_docs.md)


## R

### `resource`

```

[resource]
resource_dir = "/var/infinity/follower/resource"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `resource_dir`

```
[resource]
resource_dir = "/var/infinity/follower/resource"

```

[↑ Back to docs](mock_follower_toml_docs.md)


## S

### `secret_key`

```
access_key = "minioadmin"
secret_key = "minioadmin"
enable_https = false
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `server_address`

```
[network]
server_address = "17.0.0.3"
postgres_port = 5434
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `server_mode`

```
time_zone = "utc-8"
server_mode = "admin"

```

[↑ Back to docs](mock_follower_toml_docs.md)

### `storage`

```

[storage]
persistence_dir = "/var/infinity/follower/persistence"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `storage_type`

```
mem_index_capacity = 65536
storage_type = "minio"

```

[↑ Back to docs](mock_follower_toml_docs.md)


## T

### `temp_dir`

```
lru_num = 7
temp_dir = "/var/infinity/follower/tmp"
memindex_memory_quota = "1GB"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `time_zone`

```
version = "0.6.5"
time_zone = "utc-8"
server_mode = "admin"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `tmp`

```
lru_num = 7
temp_dir = "/var/infinity/follower/tmp"
memindex_memory_quota = "1GB"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `trace`

```
log_file_rotate_count = 10
log_level = "trace"

```

[↑ Back to docs](mock_follower_toml_docs.md)


## U

### `url`

```
[storage.object_storage]
url = "17.0.0.1:9005"
bucket_name = "infinity"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `utc`

```
version = "0.6.5"
time_zone = "utc-8"
server_mode = "admin"
```

[↑ Back to docs](mock_follower_toml_docs.md)


## V

### `var`

```
log_filename = "infinity.log"
log_dir = "/var/infinity/follower/log"
log_to_stdout = false
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `version`

```
[general]
version = "0.6.5"
time_zone = "utc-8"
```

[↑ Back to docs](mock_follower_toml_docs.md)


## W

### `wal`

```

[wal]
wal_dir = "/var/infinity/follower/wal"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `wal_compact_threshold`

```
checkpoint_interval = "86400s"
wal_compact_threshold = "1GB"
wal_flush = "only_write"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `wal_dir`

```
[wal]
wal_dir = "/var/infinity/follower/wal"
checkpoint_interval = "86400s"
```

[↑ Back to docs](mock_follower_toml_docs.md)

### `wal_flush`

```
wal_compact_threshold = "1GB"
wal_flush = "only_write"

```

[↑ Back to docs](mock_follower_toml_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
