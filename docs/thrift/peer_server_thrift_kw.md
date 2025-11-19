# Keywords Index: peer_server.thrift

**Source:** `thrift/peer_server.thrift`
**Total Keywords:** 69

---


## A

### `apache`

```

// https://github.com/apache/thrift/blob/master/test/Recursive.thrift

```

[↑ Back to docs](peer_server_thrift_docs.md)


## B

### `binary`

```
1: string node_name,
2: list<binary> log_entries,
3: bool on_startup,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `blob`

```

// https://github.com/apache/thrift/blob/master/test/Recursive.thrift

```

[↑ Back to docs](peer_server_thrift_docs.md)

### `bool`

```
2: list<binary> log_entries,
3: bool on_startup,
}
```

[↑ Back to docs](peer_server_thrift_docs.md)


## C

### `ChangeRole`

```

struct ChangeRoleRequest {
1: string node_name,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `ChangeRoleRequest`

```

struct ChangeRoleRequest {
1: string node_name,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `ChangeRoleResponse`

```

struct ChangeRoleResponse {
1: i64 error_code,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `com`

```

// https://github.com/apache/thrift/blob/master/test/Recursive.thrift

```

[↑ Back to docs](peer_server_thrift_docs.md)

### `cpp`

```
namespace cpp infinity_peer_server

```

[↑ Back to docs](peer_server_thrift_docs.md)


## E

### `enum`

```

enum NodeType {
kAdmin,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `error_code`

```
struct RegisterResponse {
1: i64 error_code,
2: string error_msg,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `error_msg`

```
1: i64 error_code,
2: string error_msg,
3: string leader_name,
```

[↑ Back to docs](peer_server_thrift_docs.md)


## F

### `From`

```

// From follower/learner to leader.
RegisterResponse Register(1:RegisterRequest request),
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `follower`

```

// From follower/learner to leader.
RegisterResponse Register(1:RegisterRequest request),
```

[↑ Back to docs](peer_server_thrift_docs.md)


## G

### `github`

```

// https://github.com/apache/thrift/blob/master/test/Recursive.thrift

```

[↑ Back to docs](peer_server_thrift_docs.md)


## H

### `HeartBeat`

```

struct HeartBeatRequest {
1: string node_name,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `HeartBeatRequest`

```

struct HeartBeatRequest {
1: string node_name,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `HeartBeatResponse`

```

struct HeartBeatResponse {
1: i64 error_code,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `hb_count`

```
6: NodeStatus node_status,
7: i64 hb_count,
}
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `heart_beat_interval`

```
4: i64 leader_term,
5: i64 heart_beat_interval, // microseconds
}
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `https`

```

// https://github.com/apache/thrift/blob/master/test/Recursive.thrift

```

[↑ Back to docs](peer_server_thrift_docs.md)


## I

### `i64`

```
3: string node_ip,
4: i64 node_port,
5: i64 txn_timestamp,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `infinity_peer_server`

```
namespace cpp infinity_peer_server

```

[↑ Back to docs](peer_server_thrift_docs.md)


## L

### `leader`

```
2: string error_msg,
3: string leader_name,
4: i64 leader_term,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `leader_name`

```
2: string error_msg,
3: string leader_name,
4: i64 leader_term,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `leader_term`

```
3: string leader_name,
4: i64 leader_term,
5: i64 heart_beat_interval, // microseconds
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `learner`

```

// From follower/learner to leader.
RegisterResponse Register(1:RegisterRequest request),
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `list`

```
3: i64 leader_term,
4: list<NodeInfo> other_nodes,
5: NodeStatus sender_status
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `log_entries`

```
1: string node_name,
2: list<binary> log_entries,
3: bool on_startup,
```

[↑ Back to docs](peer_server_thrift_docs.md)


## M

### `master`

```

// https://github.com/apache/thrift/blob/master/test/Recursive.thrift

```

[↑ Back to docs](peer_server_thrift_docs.md)

### `microseconds`

```
4: i64 leader_term,
5: i64 heart_beat_interval, // microseconds
}
```

[↑ Back to docs](peer_server_thrift_docs.md)


## N

### `NewLeader`

```

struct NewLeaderRequest {
1: string node_name,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `NewLeaderRequest`

```

struct NewLeaderRequest {
1: string node_name,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `NewLeaderResponse`

```

struct NewLeaderResponse {
1: string node_name,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `NodeInfo`

```

struct NodeInfo {
1: string node_name,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `NodeStatus`

```

enum NodeStatus {
kInvalid,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `NodeType`

```

enum NodeType {
kAdmin,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `namespace`

```
namespace cpp infinity_peer_server

```

[↑ Back to docs](peer_server_thrift_docs.md)

### `new`

```
3: i64 node_port,
4: NodeType new_node_type,
5: i64 new_leader_term,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `new_leader_term`

```
4: NodeType new_node_type,
5: i64 new_leader_term,
}
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `new_node_type`

```
3: i64 node_port,
4: NodeType new_node_type,
5: i64 new_leader_term,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `node_ip`

```
2: NodeType node_type,
3: string node_ip,
4: i64 node_port,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `node_name`

```
struct NodeInfo {
1: string node_name,
2: NodeType node_type,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `node_port`

```
3: string node_ip,
4: i64 node_port,
5: i64 txn_timestamp,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `node_status`

```
5: i64 txn_timestamp,
6: NodeStatus node_status,
7: i64 hb_count,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `node_type`

```
1: string node_name,
2: NodeType node_type,
3: string node_ip,
```

[↑ Back to docs](peer_server_thrift_docs.md)


## O

### `on_startup`

```
2: list<binary> log_entries,
3: bool on_startup,
}
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `other_nodes`

```
3: i64 leader_term,
4: list<NodeInfo> other_nodes,
5: NodeStatus sender_status
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `others`

```

// From new leader to others
NewLeaderResponse NewLeader(1:NewLeaderRequest request),
```

[↑ Back to docs](peer_server_thrift_docs.md)


## P

### `PeerService`

```
// Service
service PeerService {

```

[↑ Back to docs](peer_server_thrift_docs.md)


## R

### `Recursive`

```

// https://github.com/apache/thrift/blob/master/test/Recursive.thrift

```

[↑ Back to docs](peer_server_thrift_docs.md)

### `Register`

```

struct RegisterRequest {
1: string node_name,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `RegisterRequest`

```

struct RegisterRequest {
1: string node_name,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `RegisterResponse`

```

struct RegisterResponse {
1: i64 error_code,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `request`

```
// From follower/learner to leader.
RegisterResponse Register(1:RegisterRequest request),
UnregisterResponse Unregister(1:UnregisterRequest request),
```

[↑ Back to docs](peer_server_thrift_docs.md)


## S

### `Service`

```

// Service
service PeerService {
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `SyncLog`

```

struct SyncLogRequest {
1: string node_name,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `SyncLogRequest`

```

struct SyncLogRequest {
1: string node_name,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `SyncLogResponse`

```

struct SyncLogResponse {
1: i64 error_code,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `sender_status`

```
4: list<NodeInfo> other_nodes,
5: NodeStatus sender_status
}
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `service`

```
// Service
service PeerService {

```

[↑ Back to docs](peer_server_thrift_docs.md)

### `string`

```
struct NodeInfo {
1: string node_name,
2: NodeType node_type,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `struct`

```

struct NodeInfo {
1: string node_name,
```

[↑ Back to docs](peer_server_thrift_docs.md)


## T

### `test`

```

// https://github.com/apache/thrift/blob/master/test/Recursive.thrift

```

[↑ Back to docs](peer_server_thrift_docs.md)

### `thrift`

```

// https://github.com/apache/thrift/blob/master/test/Recursive.thrift

```

[↑ Back to docs](peer_server_thrift_docs.md)

### `txn_timestamp`

```
4: i64 node_port,
5: i64 txn_timestamp,
6: NodeStatus node_status,
```

[↑ Back to docs](peer_server_thrift_docs.md)


## U

### `Unregister`

```

struct UnregisterRequest {
1: string node_name,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `UnregisterRequest`

```

struct UnregisterRequest {
1: string node_name,
```

[↑ Back to docs](peer_server_thrift_docs.md)

### `UnregisterResponse`

```

struct UnregisterResponse {
1: i64 error_code,
```

[↑ Back to docs](peer_server_thrift_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
