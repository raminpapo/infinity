# Keywords Index: infinity_conf.toml

**Source:** `test/data/config/infinity_conf.toml`
**Total Keywords:** 58

---


## A

### `access_key`

```
bucket_name             = "infinity"
access_key              = "minioadmin"
secret_key              = "minioadmin"
```

[↑ Back to docs](infinity_conf_toml_docs.md)


## B

### `bucket_name`

```
url                     = "0.0.0.0:9000"
bucket_name             = "infinity"
access_key              = "minioadmin"
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `buffer`

```

[buffer]
buffer_manager_size     = "3GB"
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `buffer_manager_size`

```
[buffer]
buffer_manager_size     = "3GB"
lru_num                 = 8
```

[↑ Back to docs](infinity_conf_toml_docs.md)


## C

### `cache_result_capacity`

```
result_cache            = "on"
cache_result_capacity   = 100

```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `client_port`

```
http_port               = 24821
client_port             = 24817
connection_pool_size    = 128
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `connection_pool_size`

```
client_port             = 24817
connection_pool_size    = 128

```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `cpu_limit`

```
time_zone               = "utc-8"
cpu_limit               = 2

```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `critical`

```

# trace/debug/info/warning/error/critical 6 log levels, default: info
log_level               = "trace"
```

[↑ Back to docs](infinity_conf_toml_docs.md)


## D

### `debug`

```

# trace/debug/info/warning/error/critical 6 log levels, default: info
log_level               = "trace"
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `default`

```

# trace/debug/info/warning/error/critical 6 log levels, default: info
log_level               = "trace"
```

[↑ Back to docs](infinity_conf_toml_docs.md)


## E

### `enable_https`

```
secret_key              = "minioadmin"
enable_https            = false

```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `error`

```

# trace/debug/info/warning/error/critical 6 log levels, default: info
log_level               = "trace"
```

[↑ Back to docs](infinity_conf_toml_docs.md)


## F

### `false`

```
log_dir                 = "/var/infinity/log"
log_to_stdout           = false
log_file_max_size       = "2GB"
```

[↑ Back to docs](infinity_conf_toml_docs.md)


## G

### `general`

```
[general]
version                 = "0.6.5"
```

[↑ Back to docs](infinity_conf_toml_docs.md)


## H

### `http_port`

```
postgres_port           = 25432
http_port               = 24821
client_port             = 24817
```

[↑ Back to docs](infinity_conf_toml_docs.md)


## I

### `infinity`

```
[log]
log_filename            = "infinity.log"
log_dir                 = "/var/infinity/log"
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `info`

```

# trace/debug/info/warning/error/critical 6 log levels, default: info
log_level               = "trace"
```

[↑ Back to docs](infinity_conf_toml_docs.md)


## L

### `levels`

```

# trace/debug/info/warning/error/critical 6 log levels, default: info
log_level               = "trace"
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `local`

```
persistence_dir         = "/var/infinity/persistence"
storage_type            = "local"

```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `log`

```

[log]
log_filename            = "infinity.log"
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `log_dir`

```
log_filename            = "infinity.log"
log_dir                 = "/var/infinity/log"
log_to_stdout           = false
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `log_file_max_size`

```
log_to_stdout           = false
log_file_max_size       = "2GB"
log_file_rotate_count   = 3
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `log_file_rotate_count`

```
log_file_max_size       = "2GB"
log_file_rotate_count   = 3

```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `log_filename`

```
[log]
log_filename            = "infinity.log"
log_dir                 = "/var/infinity/log"
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `log_level`

```
# trace/debug/info/warning/error/critical 6 log levels, default: info
log_level               = "trace"

```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `log_to_stdout`

```
log_dir                 = "/var/infinity/log"
log_to_stdout           = false
log_file_max_size       = "2GB"
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `lru_num`

```
buffer_manager_size     = "3GB"
lru_num                 = 8
temp_dir                = "/var/infinity/tmp"
```

[↑ Back to docs](infinity_conf_toml_docs.md)


## M

### `memindex_memory_quota`

```
temp_dir                = "/var/infinity/tmp"
memindex_memory_quota   = "2GB"

```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `minioadmin`

```
bucket_name             = "infinity"
access_key              = "minioadmin"
secret_key              = "minioadmin"
```

[↑ Back to docs](infinity_conf_toml_docs.md)


## N

### `network`

```

[network]
server_address          = "127.0.0.1"
```

[↑ Back to docs](infinity_conf_toml_docs.md)


## O

### `object_storage`

```

[storage.object_storage]
url                     = "0.0.0.0:9000"
```

[↑ Back to docs](infinity_conf_toml_docs.md)


## P

### `peer_connect_timeout`

```
peer_retry_count           = 2
peer_connect_timeout     = 2000
peer_recv_timeout        = 2000
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `peer_recv_timeout`

```
peer_connect_timeout     = 2000
peer_recv_timeout        = 2000
peer_send_timeout        = 2000
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `peer_retry_count`

```
peer_retry_delay         = 1000
peer_retry_count           = 2
peer_connect_timeout     = 2000
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `peer_retry_delay`

```

peer_retry_delay         = 1000
peer_retry_count           = 2
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `peer_send_timeout`

```
peer_recv_timeout        = 2000
peer_send_timeout        = 2000

```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `persistence`

```
[storage]
persistence_dir         = "/var/infinity/persistence"
storage_type            = "local"
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `persistence_dir`

```
[storage]
persistence_dir         = "/var/infinity/persistence"
storage_type            = "local"
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `postgres_port`

```
server_address          = "127.0.0.1"
postgres_port           = 25432
http_port               = 24821
```

[↑ Back to docs](infinity_conf_toml_docs.md)


## R

### `resource`

```

[resource]
resource_dir          = "/var/infinity/resource"
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `resource_dir`

```
[resource]
resource_dir          = "/var/infinity/resource"

```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `result_cache`

```

result_cache            = "on"
cache_result_capacity   = 100
```

[↑ Back to docs](infinity_conf_toml_docs.md)


## S

### `secret_key`

```
access_key              = "minioadmin"
secret_key              = "minioadmin"
enable_https            = false
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `server_address`

```
[network]
server_address          = "127.0.0.1"
postgres_port           = 25432
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `storage`

```

[storage]
persistence_dir         = "/var/infinity/persistence"
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `storage_type`

```
persistence_dir         = "/var/infinity/persistence"
storage_type            = "local"

```

[↑ Back to docs](infinity_conf_toml_docs.md)


## T

### `temp_dir`

```
lru_num                 = 8
temp_dir                = "/var/infinity/tmp"
memindex_memory_quota   = "2GB"
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `time_zone`

```
version                 = "0.6.5"
time_zone               = "utc-8"
cpu_limit               = 2
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `tmp`

```
lru_num                 = 8
temp_dir                = "/var/infinity/tmp"
memindex_memory_quota   = "2GB"
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `trace`

```

# trace/debug/info/warning/error/critical 6 log levels, default: info
log_level               = "trace"
```

[↑ Back to docs](infinity_conf_toml_docs.md)


## U

### `url`

```
[storage.object_storage]
url                     = "0.0.0.0:9000"
bucket_name             = "infinity"
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `utc`

```
version                 = "0.6.5"
time_zone               = "utc-8"
cpu_limit               = 2
```

[↑ Back to docs](infinity_conf_toml_docs.md)


## V

### `var`

```
log_filename            = "infinity.log"
log_dir                 = "/var/infinity/log"
log_to_stdout           = false
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `version`

```
[general]
version                 = "0.6.5"
time_zone               = "utc-8"
```

[↑ Back to docs](infinity_conf_toml_docs.md)


## W

### `wal`

```

[wal]
wal_dir                 = "/var/infinity/wal"
```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `wal_dir`

```
[wal]
wal_dir                 = "/var/infinity/wal"

```

[↑ Back to docs](infinity_conf_toml_docs.md)

### `warning`

```

# trace/debug/info/warning/error/critical 6 log levels, default: info
log_level               = "trace"
```

[↑ Back to docs](infinity_conf_toml_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
