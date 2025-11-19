# Keywords Index: benchmark_conf.toml

**Source:** `conf/benchmark_conf.toml`
**Total Keywords:** 104

---


## A

### `access_key`

```
# bucket_name              = "infinity"
# access_key               = "minioadmin"
# secret_key               = "minioadmin"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `activates`

```
catalog_dir             = "/var/infinity/catalog"
# periodically activates garbage collection:
# 0 means real-time,
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `after`

```
# only_write: write log, OS control when to flush the log, default
# flush_per_second: logs are written after each commit and flushed to disk per seco...
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `and`

```

# flush_at_once: write and flush log each commit
# only_write: write log, OS control when to flush the log, default
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `are`

```
# only_write: write log, OS control when to flush the log, default
# flush_per_second: logs are written after each commit and flushed to disk per seco...
```

[↑ Back to docs](benchmark_conf_toml_docs.md)


## B

### `bucket_name`

```
# url                      = "127.0.0.1:9005"
# bucket_name              = "infinity"
# access_key               = "minioadmin"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `buffer`

```

[buffer]
buffer_manager_size      = "4GB"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `buffer_manager_size`

```
[buffer]
buffer_manager_size      = "4GB"
lru_num                  = 7
```

[↑ Back to docs](benchmark_conf_toml_docs.md)


## C

### `capacity`

```

# dump memory index entry when it reachs the capacity
mem_index_capacity       = 65536
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `catalog`

```
data_dir                = "/var/infinity/data"
catalog_dir             = "/var/infinity/catalog"
# periodically activates garbage collection:
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `catalog_dir`

```
data_dir                = "/var/infinity/data"
catalog_dir             = "/var/infinity/catalog"
# periodically activates garbage collection:
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `checkpoint_interval`

```
wal_dir                       = "/var/infinity/wal"
checkpoint_interval           = "86400s"
wal_compact_threshold         = "1GB"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `cleanup_interval`

```
optimize_interval        = "240s"
cleanup_interval         = "240s"
compact_interval         = "240s"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `client_port`

```
http_port                = 23820
client_port              = 23817
connection_pool_size     = 128
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `collection`

```
catalog_dir             = "/var/infinity/catalog"
# periodically activates garbage collection:
# 0 means real-time,
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `commit`

```

# flush_at_once: write and flush log each commit
# only_write: write log, OS control when to flush the log, default
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `compact_interval`

```
cleanup_interval         = "240s"
compact_interval         = "240s"
storage_type             = "local"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `config`

```

# S3 storage config example:
# [storage.object_storage]
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `connection_pool_size`

```
client_port              = 23817
connection_pool_size     = 128

```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `control`

```
# flush_at_once: write and flush log each commit
# only_write: write log, OS control when to flush the log, default
# flush_per_second: logs are writt...
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `critical`

```

# trace/debug/info/warning/error/critical 6 log levels, default: info
log_level               = "info"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)


## D

### `data`

```
persistence_dir         = "/var/infinity/persistence"
data_dir                = "/var/infinity/data"
catalog_dir             = "/var/infinity/catalog"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `data_dir`

```
persistence_dir         = "/var/infinity/persistence"
data_dir                = "/var/infinity/data"
catalog_dir             = "/var/infinity/catalog"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `debug`

```

# trace/debug/info/warning/error/critical 6 log levels, default: info
log_level               = "info"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `default`

```

# trace/debug/info/warning/error/critical 6 log levels, default: info
log_level               = "info"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `disk`

```
# only_write: write log, OS control when to flush the log, default
# flush_per_second: logs are written after each commit and flushed to disk per seco...
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `dump`

```

# dump memory index entry when it reachs the capacity
mem_index_capacity       = 65536
```

[↑ Back to docs](benchmark_conf_toml_docs.md)


## E

### `each`

```

# dump memory index entry when it reachs the capacity
mem_index_capacity       = 65536
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `enable_https`

```
# secret_key               = "minioadmin"
# enable_https             = false

```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `entry`

```

# dump memory index entry when it reachs the capacity
mem_index_capacity       = 65536
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `error`

```

# trace/debug/info/warning/error/critical 6 log levels, default: info
log_level               = "info"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `example`

```
# 0 means real-time,
# s means seconds, for example "60s", 60 seconds
# m means minutes, for example "60m", 60 minutes
```

[↑ Back to docs](benchmark_conf_toml_docs.md)


## F

### `false`

```
log_dir                  = "/var/infinity/log"
log_to_stdout            = false
log_file_max_size        = "10GB"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `flush`

```

# flush_at_once: write and flush log each commit
# only_write: write log, OS control when to flush the log, default
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `flush_at_once`

```

# flush_at_once: write and flush log each commit
# only_write: write log, OS control when to flush the log, default
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `flush_per_second`

```
# only_write: write log, OS control when to flush the log, default
# flush_per_second: logs are written after each commit and flushed to disk per seco...
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `flushed`

```
# only_write: write log, OS control when to flush the log, default
# flush_per_second: logs are written after each commit and flushed to disk per seco...
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `for`

```
# 0 means real-time,
# s means seconds, for example "60s", 60 seconds
# m means minutes, for example "60m", 60 minutes
```

[↑ Back to docs](benchmark_conf_toml_docs.md)


## G

### `garbage`

```
catalog_dir             = "/var/infinity/catalog"
# periodically activates garbage collection:
# 0 means real-time,
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `general`

```
[general]
version                  = "0.6.5"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)


## H

### `hour`

```
# m means minutes, for example "60m", 60 minutes
# h means hours, for example "1h", 1 hour
optimize_interval        = "240s"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `hours`

```
# m means minutes, for example "60m", 60 minutes
# h means hours, for example "1h", 1 hour
optimize_interval        = "240s"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `http_port`

```
postgres_port            = 5432
http_port                = 23820
client_port              = 23817
```

[↑ Back to docs](benchmark_conf_toml_docs.md)


## I

### `index`

```

# dump memory index entry when it reachs the capacity
mem_index_capacity       = 65536
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `infinity`

```
[log]
log_filename             = "infinity.log"
log_dir                  = "/var/infinity/log"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `info`

```

# trace/debug/info/warning/error/critical 6 log levels, default: info
log_level               = "info"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)


## L

### `levels`

```

# trace/debug/info/warning/error/critical 6 log levels, default: info
log_level               = "info"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `local`

```
compact_interval         = "240s"
storage_type             = "local"

```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `log`

```

[log]
log_filename             = "infinity.log"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `log_dir`

```
log_filename             = "infinity.log"
log_dir                  = "/var/infinity/log"
log_to_stdout            = false
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `log_file_max_size`

```
log_to_stdout            = false
log_file_max_size        = "10GB"
log_file_rotate_count    = 10
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `log_file_rotate_count`

```
log_file_max_size        = "10GB"
log_file_rotate_count    = 10

```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `log_filename`

```
[log]
log_filename             = "infinity.log"
log_dir                  = "/var/infinity/log"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `log_level`

```
# trace/debug/info/warning/error/critical 6 log levels, default: info
log_level               = "info"

```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `log_to_stdout`

```
log_dir                  = "/var/infinity/log"
log_to_stdout            = false
log_file_max_size        = "10GB"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `logs`

```
# only_write: write log, OS control when to flush the log, default
# flush_per_second: logs are written after each commit and flushed to disk per seco...
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `lru_num`

```
buffer_manager_size      = "4GB"
lru_num                  = 7
temp_dir                 = "/var/infinity/tmp"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)


## M

### `means`

```
# periodically activates garbage collection:
# 0 means real-time,
# s means seconds, for example "60s", 60 seconds
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `mem_index_capacity`

```
# dump memory index entry when it reachs the capacity
mem_index_capacity       = 65536

```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `memindex_memory_quota`

```
result_cache             = "off"
memindex_memory_quota    = "1GB"

```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `memory`

```

# dump memory index entry when it reachs the capacity
mem_index_capacity       = 65536
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `minioadmin`

```
# bucket_name              = "infinity"
# access_key               = "minioadmin"
# secret_key               = "minioadmin"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `minutes`

```
# s means seconds, for example "60s", 60 seconds
# m means minutes, for example "60m", 60 minutes
# h means hours, for example "1h", 1 hour
```

[↑ Back to docs](benchmark_conf_toml_docs.md)


## N

### `network`

```

[network]
server_address           = "0.0.0.0"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)


## O

### `object_storage`

```
# S3 storage config example:
# [storage.object_storage]
# url                      = "127.0.0.1:9005"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `off`

```
temp_dir                 = "/var/infinity/tmp"
result_cache             = "off"
memindex_memory_quota    = "1GB"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `only_write`

```
# flush_at_once: write and flush log each commit
# only_write: write log, OS control when to flush the log, default
# flush_per_second: logs are writt...
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `optimize_interval`

```
# h means hours, for example "1h", 1 hour
optimize_interval        = "240s"
cleanup_interval         = "240s"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)


## P

### `per`

```
[storage]
persistence_dir         = "/var/infinity/persistence"
data_dir                = "/var/infinity/data"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `periodically`

```
catalog_dir             = "/var/infinity/catalog"
# periodically activates garbage collection:
# 0 means real-time,
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `persistence`

```
[storage]
persistence_dir         = "/var/infinity/persistence"
data_dir                = "/var/infinity/data"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `persistence_dir`

```
[storage]
persistence_dir         = "/var/infinity/persistence"
data_dir                = "/var/infinity/data"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `postgres_port`

```
server_address           = "0.0.0.0"
postgres_port            = 5432
http_port                = 23820
```

[↑ Back to docs](benchmark_conf_toml_docs.md)


## R

### `reachs`

```

# dump memory index entry when it reachs the capacity
mem_index_capacity       = 65536
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `real`

```
# periodically activates garbage collection:
# 0 means real-time,
# s means seconds, for example "60s", 60 seconds
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `resource`

```

[resource]
resource_dir                  = "/var/infinity/resource"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `resource_dir`

```
[resource]
resource_dir                  = "/var/infinity/resource"

```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `result_cache`

```
temp_dir                 = "/var/infinity/tmp"
result_cache             = "off"
memindex_memory_quota    = "1GB"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)


## S

### `second`

```
# 0 means real-time,
# s means seconds, for example "60s", 60 seconds
# m means minutes, for example "60m", 60 minutes
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `seconds`

```
# 0 means real-time,
# s means seconds, for example "60s", 60 seconds
# m means minutes, for example "60m", 60 minutes
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `secret_key`

```
# access_key               = "minioadmin"
# secret_key               = "minioadmin"
# enable_https             = false
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `server_address`

```
[network]
server_address           = "0.0.0.0"
postgres_port            = 5432
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `snapshot_dir`

```

snapshot_dir            = "/var/infinity/snapshots"

```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `snapshots`

```

snapshot_dir            = "/var/infinity/snapshots"

```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `storage`

```

[storage]
persistence_dir         = "/var/infinity/persistence"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `storage_type`

```
compact_interval         = "240s"
storage_type             = "local"

```

[↑ Back to docs](benchmark_conf_toml_docs.md)


## T

### `temp_dir`

```
lru_num                  = 7
temp_dir                 = "/var/infinity/tmp"
result_cache             = "off"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `the`

```

# dump memory index entry when it reachs the capacity
mem_index_capacity       = 65536
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `time`

```
version                  = "0.6.5"
time_zone                = "utc-8"

```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `time_zone`

```
version                  = "0.6.5"
time_zone                = "utc-8"

```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `tmp`

```
lru_num                  = 7
temp_dir                 = "/var/infinity/tmp"
result_cache             = "off"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `trace`

```

# trace/debug/info/warning/error/critical 6 log levels, default: info
log_level               = "info"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)


## U

### `url`

```
# [storage.object_storage]
# url                      = "127.0.0.1:9005"
# bucket_name              = "infinity"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `utc`

```
version                  = "0.6.5"
time_zone                = "utc-8"

```

[↑ Back to docs](benchmark_conf_toml_docs.md)


## V

### `var`

```
log_filename             = "infinity.log"
log_dir                  = "/var/infinity/log"
log_to_stdout            = false
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `version`

```
[general]
version                  = "0.6.5"
time_zone                = "utc-8"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)


## W

### `wal`

```

[wal]
wal_dir                       = "/var/infinity/wal"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `wal_compact_threshold`

```
checkpoint_interval           = "86400s"
wal_compact_threshold         = "1GB"

```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `wal_dir`

```
[wal]
wal_dir                       = "/var/infinity/wal"
checkpoint_interval           = "86400s"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `wal_flush`

```
# flush_per_second: logs are written after each commit and flushed to disk per second.
wal_flush                     = "only_write"

```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `warning`

```

# trace/debug/info/warning/error/critical 6 log levels, default: info
log_level               = "info"
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `when`

```

# dump memory index entry when it reachs the capacity
mem_index_capacity       = 65536
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `write`

```

# flush_at_once: write and flush log each commit
# only_write: write log, OS control when to flush the log, default
```

[↑ Back to docs](benchmark_conf_toml_docs.md)

### `written`

```
# only_write: write log, OS control when to flush the log, default
# flush_per_second: logs are written after each commit and flushed to disk per seco...
```

[↑ Back to docs](benchmark_conf_toml_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
