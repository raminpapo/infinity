# Keywords Index: page.tsx

**Source:** `gui/app/(dashboard)/page.tsx`
**Total Keywords:** 84

---


## A

### `actions`

```
} from '@/components/ui/card';
import { showConfigs, showVariables } from './actions';
// import { getProducts } from '@/lib/db';
```

[↑ Back to docs](page_tsx_docs.md)

### `active_txn_count`

```
        <CardContent>
          <p> active_txn_count: {variables['active_txn_count:']} </p>
          <p> active_wal_filename: {variables['active_wal_...
```

[↑ Back to docs](page_tsx_docs.md)

### `active_wal_filename`

```
          <p> active_txn_count: {variables['active_txn_count:']} </p>
          <p> active_wal_filename: {variables['active_wal_filename']} </p>
     ...
```

[↑ Back to docs](page_tsx_docs.md)

### `async`

```

export default async function ProductsPage() {
  const configs = await showConfigs();
```

[↑ Back to docs](page_tsx_docs.md)

### `await`

```
export default async function ProductsPage() {
  const configs = await showConfigs();
  const variables = await showVariables();
```

[↑ Back to docs](page_tsx_docs.md)


## B

### `Briefs`

```
        <CardHeader>
          <CardTitle>Briefs</CardTitle>
          <CardDescription>Node briefs.</CardDescription>
```

[↑ Back to docs](page_tsx_docs.md)

### `bg_task_count`

```
          <p> active_wal_filename: {variables['active_wal_filename']} </p>
          <p> bg_task_count: {variables['bg_task_count']} </p>
          <p...
```

[↑ Back to docs](page_tsx_docs.md)

### `briefs`

```
          <CardTitle>Briefs</CardTitle>
          <CardDescription>Node briefs.</CardDescription>
        </CardHeader>
```

[↑ Back to docs](page_tsx_docs.md)

### `buffer_manager_size`

```
        <CardContent>
          <p> buffer_manager_size: {configs['buffer_manager_size']} </p>
          <p> cleanup_interval: {configs['cleanup_inter...
```

[↑ Back to docs](page_tsx_docs.md)

### `buffer_object_count`

```
          <p> bg_task_count: {variables['bg_task_count']} </p>
          <p> buffer_object_count: {variables['buffer_object_count']} </p>
          <p...
```

[↑ Back to docs](page_tsx_docs.md)

### `buffer_usage`

```
          <p> buffer_object_count: {variables['buffer_object_count']} </p>
          <p> buffer_usage: {variables['buffer_usage']} </p>
          <p> ...
```

[↑ Back to docs](page_tsx_docs.md)


## C

### `Card`

```
import {
  Card,
  CardContent,
```

[↑ Back to docs](page_tsx_docs.md)

### `CardContent`

```
  Card,
  CardContent,
  CardDescription,
```

[↑ Back to docs](page_tsx_docs.md)

### `CardDescription`

```
  CardContent,
  CardDescription,
  CardHeader,
```

[↑ Back to docs](page_tsx_docs.md)

### `CardHeader`

```
  CardDescription,
  CardHeader,
  CardTitle
```

[↑ Back to docs](page_tsx_docs.md)

### `CardTitle`

```
  CardHeader,
  CardTitle
} from '@/components/ui/card';
```

[↑ Back to docs](page_tsx_docs.md)

### `Configures`

```
        <CardHeader>
          <CardTitle>Configures</CardTitle>
          <CardDescription>System configures.</CardDescription>
```

[↑ Back to docs](page_tsx_docs.md)

### `card`

```
  CardTitle
} from '@/components/ui/card';
import { showConfigs, showVariables } from './actions';
```

[↑ Back to docs](page_tsx_docs.md)

### `checkpoint_interval`

```
            {' '}
            checkpoint_interval: {configs['checkpoint_interval']}{' '}
          </p>
```

[↑ Back to docs](page_tsx_docs.md)

### `cleanup_interval`

```
          <p> buffer_manager_size: {configs['buffer_manager_size']} </p>
          <p> cleanup_interval: {configs['cleanup_interval']} </p>
          ...
```

[↑ Back to docs](page_tsx_docs.md)

### `client_port`

```
          <p> cleanup_interval: {configs['cleanup_interval']} </p>
          <p> client_port: {configs['client_port']} </p>
          <p> compact_inte...
```

[↑ Back to docs](page_tsx_docs.md)

### `col`

```
  return (
    <div className="flex flex-col space-y-4">
      <Card>
```

[↑ Back to docs](page_tsx_docs.md)

### `compact_interval`

```
          <p> client_port: {configs['client_port']} </p>
          <p> compact_interval: {configs['compact_interval']} </p>
          <p> connection_p...
```

[↑ Back to docs](page_tsx_docs.md)

### `components`

```
  CardTitle
} from '@/components/ui/card';
import { showConfigs, showVariables } from './actions';
```

[↑ Back to docs](page_tsx_docs.md)

### `configs`

```
export default async function ProductsPage() {
  const configs = await showConfigs();
  const variables = await showVariables();
```

[↑ Back to docs](page_tsx_docs.md)

### `configures`

```
          <CardTitle>Configures</CardTitle>
          <CardDescription>System configures.</CardDescription>
        </CardHeader>
```

[↑ Back to docs](page_tsx_docs.md)

### `connection_pool_size`

```
          <p> compact_interval: {configs['compact_interval']} </p>
          <p> connection_pool_size: {configs['connection_pool_size']} </p>
        ...
```

[↑ Back to docs](page_tsx_docs.md)

### `const`

```
export default async function ProductsPage() {
  const configs = await showConfigs();
  const variables = await showVariables();
```

[↑ Back to docs](page_tsx_docs.md)

### `cpu_limit`

```
          <p> connection_pool_size: {configs['connection_pool_size']} </p>
          <p> cpu_limit: {configs['cpu_limit']} </p>
          <p> data_dir...
```

[↑ Back to docs](page_tsx_docs.md)

### `cpu_usage`

```
          <p> buffer_usage: {variables['buffer_usage']} </p>
          <p> cpu_usage: {variables['cpu_usage']} </p>
          <p> current_timestamp: {...
```

[↑ Back to docs](page_tsx_docs.md)

### `current_timestamp`

```
          <p> cpu_usage: {variables['cpu_usage']} </p>
          <p> current_timestamp: {variables['current_timestamp']} </p>
          <p> delta_log_...
```

[↑ Back to docs](page_tsx_docs.md)


## D

### `data_dir`

```
          <p> cpu_limit: {configs['cpu_limit']} </p>
          <p> data_dir: {configs['data_dir']} </p>
          <p>
```

[↑ Back to docs](page_tsx_docs.md)

### `default`

```

export default async function ProductsPage() {
  const configs = await showConfigs();
```

[↑ Back to docs](page_tsx_docs.md)

### `delta_log_count`

```
          <p> current_timestamp: {variables['current_timestamp']} </p>
          <p> delta_log_count: {variables['delta_log_count']} </p>
          <p...
```

[↑ Back to docs](page_tsx_docs.md)

### `div`

```
  return (
    <div className="flex flex-col space-y-4">
      <Card>
```

[↑ Back to docs](page_tsx_docs.md)


## E

### `export`

```

export default async function ProductsPage() {
  const configs = await showConfigs();
```

[↑ Back to docs](page_tsx_docs.md)


## F

### `flex`

```
  return (
    <div className="flex flex-col space-y-4">
      <Card>
```

[↑ Back to docs](page_tsx_docs.md)

### `from`

```
  CardTitle
} from '@/components/ui/card';
import { showConfigs, showVariables } from './actions';
```

[↑ Back to docs](page_tsx_docs.md)

### `function`

```

export default async function ProductsPage() {
  const configs = await showConfigs();
```

[↑ Back to docs](page_tsx_docs.md)


## G

### `global`

```
          <CardTitle>Variables</CardTitle>
          <CardDescription>System global variables.</CardDescription>
        </CardHeader>
```

[↑ Back to docs](page_tsx_docs.md)


## H

### `http_port`

```
          </p>
          <p> http_port: {configs['http_port']} </p>
          <p> log_dir: {configs['log_dir']} </p>
```

[↑ Back to docs](page_tsx_docs.md)


## I

### `import`

```
import {
  Card,
```

[↑ Back to docs](page_tsx_docs.md)


## J

### `jeprof`

```
          <p> delta_log_count: {variables['delta_log_count']} </p>
          <p> jeprof: {variables['jeprof']} </p>
          <p> next_transaction_id:...
```

[↑ Back to docs](page_tsx_docs.md)


## L

### `lib`

```
import { showConfigs, showVariables } from './actions';
// import { getProducts } from '@/lib/db';

```

[↑ Back to docs](page_tsx_docs.md)

### `log_dir`

```
          <p> http_port: {configs['http_port']} </p>
          <p> log_dir: {configs['log_dir']} </p>
          <p> log_file_max_size: {configs['log_f...
```

[↑ Back to docs](page_tsx_docs.md)

### `log_file_max_size`

```
          <p> log_dir: {configs['log_dir']} </p>
          <p> log_file_max_size: {configs['log_file_max_size']} </p>
          <p> log_file_rotate_co...
```

[↑ Back to docs](page_tsx_docs.md)

### `log_file_rotate_count`

```
          <p> log_file_max_size: {configs['log_file_max_size']} </p>
          <p> log_file_rotate_count: {configs['log_file_rotate_count']} </p>
    ...
```

[↑ Back to docs](page_tsx_docs.md)

### `log_filename`

```
          <p> log_file_rotate_count: {configs['log_file_rotate_count']} </p>
          <p> log_filename: {configs['log_filename']} </p>
          <p> ...
```

[↑ Back to docs](page_tsx_docs.md)

### `log_level`

```
          <p> log_filename: {configs['log_filename']} </p>
          <p> log_level: {configs['log_level']} </p>
          <p> log_to_stdout: {configs[...
```

[↑ Back to docs](page_tsx_docs.md)

### `log_to_stdout`

```
          <p> log_level: {configs['log_level']} </p>
          <p> log_to_stdout: {configs['log_to_stdout']} </p>
          <p> mem_index_capacity: {c...
```

[↑ Back to docs](page_tsx_docs.md)


## M

### `mem_index_capacity`

```
          <p> log_to_stdout: {configs['log_to_stdout']} </p>
          <p> mem_index_capacity: {configs['mem_index_capacity']} </p>
          <p> opti...
```

[↑ Back to docs](page_tsx_docs.md)


## N

### `Node`

```
          <CardTitle>Briefs</CardTitle>
          <CardDescription>Node briefs.</CardDescription>
        </CardHeader>
```

[↑ Back to docs](page_tsx_docs.md)

### `next_transaction_id`

```
          <p> jeprof: {variables['jeprof']} </p>
          <p> next_transaction_id: {variables['next_transaction_id']} </p>
          <p> open_file_co...
```

[↑ Back to docs](page_tsx_docs.md)


## O

### `open_file_count`

```
          <p> next_transaction_id: {variables['next_transaction_id']} </p>
          <p> open_file_count: {variables['open_file_count']} </p>
        ...
```

[↑ Back to docs](page_tsx_docs.md)

### `optimize_interval`

```
          <p> mem_index_capacity: {configs['mem_index_capacity']} </p>
          <p> optimize_interval: {configs['optimize_interval']} </p>
          ...
```

[↑ Back to docs](page_tsx_docs.md)


## P

### `ProductsPage`

```

export default async function ProductsPage() {
  const configs = await showConfigs();
```

[↑ Back to docs](page_tsx_docs.md)

### `peer_ip`

```
          <p> optimize_interval: {configs['optimize_interval']} </p>
          <p> peer_ip: {configs['peer_ip']} </p>
          <p> peer_port: {config...
```

[↑ Back to docs](page_tsx_docs.md)

### `peer_port`

```
          <p> peer_ip: {configs['peer_ip']} </p>
          <p> peer_port: {configs['peer_port']} </p>
          <p>
```

[↑ Back to docs](page_tsx_docs.md)

### `peer_server_connection_pool_size`

```
            {' '}
            peer_server_connection_pool_size:{' '}
            {configs['peer_server_connection_pool_size']}{' '}
```

[↑ Back to docs](page_tsx_docs.md)

### `postgres_port`

```
          </p>
          <p> postgres_port: {configs['postgres_port']} </p>
          <p> record_running_query: {configs['record_running_query']} </p>
```

[↑ Back to docs](page_tsx_docs.md)

### `profile_record_capacity`

```
            {' '}
            profile_record_capacity: {variables['profile_record_capacity']}{' '}
          </p>
```

[↑ Back to docs](page_tsx_docs.md)


## Q

### `query_count`

```
          </p>
          <p> query_count: {variables['query_count']} </p>
          <p> running_bg_task: {variables['running_bg_task']} </p>
```

[↑ Back to docs](page_tsx_docs.md)


## R

### `record_running_query`

```
          <p> postgres_port: {configs['postgres_port']} </p>
          <p> record_running_query: {configs['record_running_query']} </p>
          <p> ...
```

[↑ Back to docs](page_tsx_docs.md)

### `resource_dir`

```
          <p> record_running_query: {configs['record_running_query']} </p>
          <p> resource_dir: {configs['resource_dir']} </p>
          <p> se...
```

[↑ Back to docs](page_tsx_docs.md)

### `return`

```

  return (
    <div className="flex flex-col space-y-4">
```

[↑ Back to docs](page_tsx_docs.md)

### `running_bg_task`

```
          <p> query_count: {variables['query_count']} </p>
          <p> running_bg_task: {variables['running_bg_task']} </p>
          <p> running_co...
```

[↑ Back to docs](page_tsx_docs.md)

### `running_compact_task`

```
          <p> running_bg_task: {variables['running_bg_task']} </p>
          <p> running_compact_task: {variables['running_compact_task']} </p>
      ...
```

[↑ Back to docs](page_tsx_docs.md)


## S

### `System`

```
          <CardTitle>Configures</CardTitle>
          <CardDescription>System configures.</CardDescription>
        </CardHeader>
```

[↑ Back to docs](page_tsx_docs.md)

### `schedule_policy`

```
          <p> running_compact_task: {variables['running_compact_task']} </p>
          <p> schedule_policy: {variables['schedule_policy']} </p>
      ...
```

[↑ Back to docs](page_tsx_docs.md)

### `server_address`

```
          <p> resource_dir: {configs['resource_dir']} </p>
          <p> server_address: {configs['server_address']} </p>
          <p> temp_dir: {con...
```

[↑ Back to docs](page_tsx_docs.md)

### `session_count`

```
          <p> schedule_policy: {variables['schedule_policy']} </p>
          <p> session_count: {variables['session_count']} </p>
          <p> system...
```

[↑ Back to docs](page_tsx_docs.md)

### `space`

```
  return (
    <div className="flex flex-col space-y-4">
      <Card>
```

[↑ Back to docs](page_tsx_docs.md)

### `system_memory_usage`

```
          <p> session_count: {variables['session_count']} </p>
          <p> system_memory_usage: {variables['system_memory_usage']} </p>
          <p...
```

[↑ Back to docs](page_tsx_docs.md)


## T

### `temp_dir`

```
          <p> server_address: {configs['server_address']} </p>
          <p> temp_dir: {configs['temp_dir']} </p>
          <p> time_zone: {configs['t...
```

[↑ Back to docs](page_tsx_docs.md)

### `time_zone`

```
          <p> temp_dir: {configs['temp_dir']} </p>
          <p> time_zone: {configs['time_zone']} </p>
          <p> version: {configs['version']} </...
```

[↑ Back to docs](page_tsx_docs.md)

### `total_commit_count`

```
          <p> system_memory_usage: {variables['system_memory_usage']} </p>
          <p> total_commit_count: {variables['total_commit_count']} </p>
  ...
```

[↑ Back to docs](page_tsx_docs.md)

### `total_rollback_count`

```
          <p> total_commit_count: {variables['total_commit_count']} </p>
          <p> total_rollback_count: {variables['total_rollback_count']} </p>
...
```

[↑ Back to docs](page_tsx_docs.md)


## U

### `unused_buffer_object`

```
          <p> total_rollback_count: {variables['total_rollback_count']} </p>
          <p> unused_buffer_object: {variables['unused_buffer_object']} <...
```

[↑ Back to docs](page_tsx_docs.md)


## V

### `Variables`

```
} from '@/components/ui/card';
import { showConfigs, showVariables } from './actions';
// import { getProducts } from '@/lib/db';
```

[↑ Back to docs](page_tsx_docs.md)

### `variables`

```
  const configs = await showConfigs();
  const variables = await showVariables();

```

[↑ Back to docs](page_tsx_docs.md)

### `version`

```
          <p> time_zone: {configs['time_zone']} </p>
          <p> version: {configs['version']} </p>
          <p> wal_compact_threshold: {configs['w...
```

[↑ Back to docs](page_tsx_docs.md)


## W

### `wal_compact_threshold`

```
          <p> version: {configs['version']} </p>
          <p> wal_compact_threshold: {configs['wal_compact_threshold']} </p>
          <p> wal_dir: {...
```

[↑ Back to docs](page_tsx_docs.md)

### `wal_dir`

```
          <p> wal_compact_threshold: {configs['wal_compact_threshold']} </p>
          <p> wal_dir: {configs['wal_dir']} </p>
          <p> wal_flush:...
```

[↑ Back to docs](page_tsx_docs.md)

### `wal_flush`

```
          <p> wal_dir: {configs['wal_dir']} </p>
          <p> wal_flush: {configs['wal_flush']} </p>
        </CardContent>
```

[↑ Back to docs](page_tsx_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
