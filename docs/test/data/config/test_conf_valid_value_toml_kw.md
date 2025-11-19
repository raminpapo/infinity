# Keywords Index: test_conf_valid_value.toml

**Source:** `test/data/config/test_conf_valid_value.toml`
**Total Keywords:** 50

---


## B

### `buffer`

```

[buffer]
buffer_manager_size      = "4GB"
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `buffer_manager_size`

```
[buffer]
buffer_manager_size      = "4GB"
lru_num                  = 7
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)


## C

### `checkpoint_interval`

```
wal_dir                       = "/var/infinity/wal"
checkpoint_interval      = "86400s"
wal_compact_threshold         = "1GB"
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `cleanup_interval`

```
optimize_interval        = "10s"
cleanup_interval         = "60s"
compact_interval         = "120s"
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `client_port`

```
http_port                = 23820
client_port              = 23817
connection_pool_size     = 128
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `compact_interval`

```
cleanup_interval         = "60s"
compact_interval         = "120s"

```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `connection_pool_size`

```
client_port              = 23817
connection_pool_size     = 128

```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `cpu_limit`

```
time_zone                = "utc-8"
cpu_limit                = 2

```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)


## D

### `data`

```
[storage]
data_dir                 = "/var/infinity/data"
persistence_dir          = "/var/infinity/persistence"
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `data_dir`

```
[storage]
data_dir                 = "/var/infinity/data"
persistence_dir          = "/var/infinity/persistence"
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)


## F

### `false`

```
log_dir                  = "/var/infinity/log"
log_to_stdout            = false
log_file_max_size        = "1GB"
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)


## G

### `general`

```
[general]
version                  = "0.6.5"
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)


## H

### `http_port`

```
postgres_port            = 5432
http_port                = 23820
client_port              = 23817
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)


## I

### `infinity`

```
[log]
log_filename             = "infinity.log"
log_dir                  = "/var/infinity/log"
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `info`

```

log_level               = "info"

```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)


## L

### `log`

```

[log]
log_filename             = "infinity.log"
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `log_dir`

```
log_filename             = "infinity.log"
log_dir                  = "/var/infinity/log"
log_to_stdout            = false
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `log_file_max_size`

```
log_to_stdout            = false
log_file_max_size        = "1GB"
log_file_rotate_count    = 10
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `log_file_rotate_count`

```
log_file_max_size        = "1GB"
log_file_rotate_count    = 10

```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `log_filename`

```
[log]
log_filename             = "infinity.log"
log_dir                  = "/var/infinity/log"
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `log_level`

```

log_level               = "info"

```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `log_to_stdout`

```
log_dir                  = "/var/infinity/log"
log_to_stdout            = false
log_file_max_size        = "1GB"
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `lru_num`

```
buffer_manager_size      = "4GB"
lru_num                  = 7
temp_dir                 = "/var/infinity/tmp"
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)


## M

### `mem_index_capacity`

```

mem_index_capacity       = 1048576

```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `memindex_memory_quota`

```
temp_dir                 = "/var/infinity/tmp"
memindex_memory_quota   = "1GB"

```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)


## N

### `network`

```

[network]
server_address           = "0.0.0.0"
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)


## O

### `only_write`

```

wal_flush                     = "only_write"

```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `optimize_interval`

```

optimize_interval        = "10s"
cleanup_interval         = "60s"
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)


## P

### `peer_connect_timeout`

```
peer_retry_count           = 1
peer_connect_timeout     = 200
peer_recv_timeout        = 200
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `peer_recv_timeout`

```
peer_connect_timeout     = 200
peer_recv_timeout        = 200
peer_send_timeout        = 200
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `peer_retry_count`

```
peer_retry_delay         = 100
peer_retry_count           = 1
peer_connect_timeout     = 200
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `peer_retry_delay`

```

peer_retry_delay         = 100
peer_retry_count           = 1
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `peer_send_timeout`

```
peer_recv_timeout        = 200
peer_send_timeout        = 200

```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `persistence`

```
data_dir                 = "/var/infinity/data"
persistence_dir          = "/var/infinity/persistence"

```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `persistence_dir`

```
data_dir                 = "/var/infinity/data"
persistence_dir          = "/var/infinity/persistence"

```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `postgres_port`

```
server_address           = "0.0.0.0"
postgres_port            = 5432
http_port                = 23820
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)


## R

### `resource`

```

[resource]
resource_dir                  = "/var/infinity/resource"
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `resource_dir`

```
[resource]
resource_dir                  = "/var/infinity/resource"

```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)


## S

### `server_address`

```
[network]
server_address           = "0.0.0.0"
postgres_port            = 5432
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `storage`

```

[storage]
data_dir                 = "/var/infinity/data"
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)


## T

### `temp_dir`

```
lru_num                  = 7
temp_dir                 = "/var/infinity/tmp"
memindex_memory_quota   = "1GB"
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `time_zone`

```
version                  = "0.6.5"
time_zone                = "utc-8"
cpu_limit                = 2
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `tmp`

```
lru_num                  = 7
temp_dir                 = "/var/infinity/tmp"
memindex_memory_quota   = "1GB"
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)


## U

### `utc`

```
version                  = "0.6.5"
time_zone                = "utc-8"
cpu_limit                = 2
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)


## V

### `var`

```
log_filename             = "infinity.log"
log_dir                  = "/var/infinity/log"
log_to_stdout            = false
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `version`

```
[general]
version                  = "0.6.5"
time_zone                = "utc-8"
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)


## W

### `wal`

```

[wal]
wal_dir                       = "/var/infinity/wal"
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `wal_compact_threshold`

```
checkpoint_interval      = "86400s"
wal_compact_threshold         = "1GB"

```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `wal_dir`

```
[wal]
wal_dir                       = "/var/infinity/wal"
checkpoint_interval      = "86400s"
```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)

### `wal_flush`

```

wal_flush                     = "only_write"

```

[↑ Back to docs](test_conf_valid_value_toml_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
