# Keywords Index: conncache.h

**Source:** `third_party/curl/lib/conncache.h`
**Total Keywords:** 233

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](conncache_h_docs.md)

### `Add`

```
/**
 * Add sockets and POLLIN/OUT flags for connections handled by the cache.
 */
```

[↑ Back to docs](conncache_h_docs.md)

### `All`

```
/*
 * All accesses to struct fields and changing of data in the connection cache
 * and connectbundles must be done with the conncache LOCKED. The cac...
```

[↑ Back to docs](conncache_h_docs.md)

### `aborted`

```
/**
 * Tear down the connection. If `aborted` is FALSE, the connection
 * will be shut down first before discarding. If the shutdown
```

[↑ Back to docs](conncache_h_docs.md)

### `accesses`

```
/*
 * All accesses to struct fields and changing of data in the connection cache
 * and connectbundles must be done with the conncache LOCKED. The cac...
```

[↑ Back to docs](conncache_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](conncache_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](conncache_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](conncache_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](conncache_h_docs.md)


## B

### `BIT`

```
  struct Curl_llist conn_list;  /* The connectdata to shut down */
  BIT(iter_locked);  /* TRUE while iterating the list */
};
```

[↑ Back to docs](conncache_h_docs.md)

### `BUNDLE_MULTIPLEX`

```
#define BUNDLE_UNKNOWN     0  /* initial value */
#define BUNDLE_MULTIPLEX   2

```

[↑ Back to docs](conncache_h_docs.md)

### `BUNDLE_NO_MULTIUSE`

```

#define BUNDLE_NO_MULTIUSE -1
#define BUNDLE_UNKNOWN     0  /* initial value */
```

[↑ Back to docs](conncache_h_docs.md)

### `BUNDLE_UNKNOWN`

```
#define BUNDLE_NO_MULTIUSE -1
#define BUNDLE_UNKNOWN     0  /* initial value */
#define BUNDLE_MULTIPLEX   2
```

[↑ Back to docs](conncache_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](conncache_h_docs.md)

### `before`

```
 * Tear down the connection. If `aborted` is FALSE, the connection
 * will be shut down first before discarding. If the shutdown
 * is not immediately...
```

[↑ Back to docs](conncache_h_docs.md)

### `belongs`

```
  struct Curl_easy *closure_handle;
  struct Curl_multi *multi; /* Optional, set if cache belongs to multi */
};
```

[↑ Back to docs](conncache_h_docs.md)

### `bool`

```

bool Curl_conncache_return_conn(struct Curl_easy *data,
                                struct connectdata *conn);
```

[↑ Back to docs](conncache_h_docs.md)

### `bundle`

```
 * All accesses to struct fields and changing of data in the connection cache
 * and connectbundles must be done with the conncache LOCKED. The cache ...
```

[↑ Back to docs](conncache_h_docs.md)


## C

### `CONNCACHE_LOCK`

```
   never doubly locked or unlocked */
#define CONNCACHE_LOCK(x)                                               \
  do {                                ...
```

[↑ Back to docs](conncache_h_docs.md)

### `CONNCACHE_UNLOCK`

```

#define CONNCACHE_UNLOCK(x)                                             \
  do {                                                                  \
```

[↑ Back to docs](conncache_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](conncache_h_docs.md)

### `CURL_LOCK_ACCESS_SINGLE`

```
      Curl_share_lock((x), CURL_LOCK_DATA_CONNECT,                      \
                      CURL_LOCK_ACCESS_SINGLE);                         \
  ...
```

[↑ Back to docs](conncache_h_docs.md)

### `CURL_LOCK_DATA_CONNECT`

```
    if((x)->share) {                                                    \
      Curl_share_lock((x), CURL_LOCK_DATA_CONNECT,                      \
  ...
```

[↑ Back to docs](conncache_h_docs.md)

### `CURLcode`

```
                                struct connectdata *conn);
CURLcode Curl_conncache_add_conn(struct Curl_easy *data) WARN_UNUSED_RESULT;
void Curl_conn...
```

[↑ Back to docs](conncache_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Linus Nielsen Feltzing, <linus@haxx.se>
```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_conncache_add_conn`

```
                                struct connectdata *conn);
CURLcode Curl_conncache_add_conn(struct Curl_easy *data) WARN_UNUSED_RESULT;
void Curl_conn...
```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_conncache_add_pollfds`

```
 */
CURLcode Curl_conncache_add_pollfds(struct conncache *connc,
                                    struct curl_pollfds *cpfds);
```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_conncache_add_waitfds`

```
                                    struct curl_pollfds *cpfds);
CURLcode Curl_conncache_add_waitfds(struct conncache *connc,
                        ...
```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_conncache_close_all_connections`

```
Curl_conncache_extract_oldest(struct Curl_easy *data);
void Curl_conncache_close_all_connections(struct conncache *connc);
void Curl_conncache_print(s...
```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_conncache_destroy`

```
                        size_t size);
void Curl_conncache_destroy(struct conncache *connc);

```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_conncache_disconnect`

```
 */
void Curl_conncache_disconnect(struct Curl_easy *data,
                               struct connectdata *conn,
```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_conncache_extract_bundle`

```
struct connectdata *
Curl_conncache_extract_bundle(struct Curl_easy *data,
                              struct connectbundle *bundle);
```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_conncache_extract_oldest`

```
struct connectdata *
Curl_conncache_extract_oldest(struct Curl_easy *data);
void Curl_conncache_close_all_connections(struct conncache *connc);
```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_conncache_find_bundle`

```
/* return the correct bundle, to a host or a proxy */
struct connectbundle *Curl_conncache_find_bundle(struct Curl_easy *data,
                       ...
```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_conncache_find_first_connection`

```
struct connectdata *
Curl_conncache_find_first_connection(struct conncache *connc);

```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_conncache_foreach`

```
                                bool lock);
bool Curl_conncache_foreach(struct Curl_easy *data,
                            struct conncache *connc,
```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_conncache_init`

```
 */
int Curl_conncache_init(struct conncache *,
                        struct Curl_multi *multi,
```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_conncache_multi_close_all`

```
                                 curl_socket_t s, int ev_bitmask);
void Curl_conncache_multi_close_all(struct Curl_multi *multi);

```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_conncache_multi_perform`

```
 */
void Curl_conncache_multi_perform(struct Curl_multi *multi);

```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_conncache_multi_socket`

```

void Curl_conncache_multi_socket(struct Curl_multi *multi,
                                 curl_socket_t s, int ev_bitmask);
```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_conncache_print`

```
void Curl_conncache_close_all_connections(struct conncache *connc);
void Curl_conncache_print(struct conncache *connc);

```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_conncache_remove_conn`

```
CURLcode Curl_conncache_add_conn(struct Curl_easy *data) WARN_UNUSED_RESULT;
void Curl_conncache_remove_conn(struct Curl_easy *data,
                 ...
```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_conncache_return_conn`

```

bool Curl_conncache_return_conn(struct Curl_easy *data,
                                struct connectdata *conn);
```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_conncache_size`

```
/* returns number of connections currently held in the connection cache */
size_t Curl_conncache_size(struct Curl_easy *data);

```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_easy`

```
  /* handle used for closing cached connections */
  struct Curl_easy *closure_handle;
  struct Curl_multi *multi; /* Optional, set if cache belongs t...
```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_hash`

```
struct conncache {
  struct Curl_hash hash;
  size_t num_conn;
```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_llist`

```
struct connshutdowns {
  struct Curl_llist conn_list;  /* The connectdata to shut down */
  BIT(iter_locked);  /* TRUE while iterating the list */
```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_multi`

```
struct curl_waitfds;
struct Curl_multi;

```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_share_lock`

```
    if((x)->share) {                                                    \
      Curl_share_lock((x), CURL_LOCK_DATA_CONNECT,                      \
  ...
```

[↑ Back to docs](conncache_h_docs.md)

### `Curl_share_unlock`

```
      (x)->state.conncache_lock = FALSE;                                \
      Curl_share_unlock((x), CURL_LOCK_DATA_CONNECT);                   \
  ...
```

[↑ Back to docs](conncache_h_docs.md)

### `cache`

```
/*
 * All accesses to struct fields and changing of data in the connection cache
 * and connectbundles must be done with the conncache LOCKED. The cac...
```

[↑ Back to docs](conncache_h_docs.md)

### `cached`

```
  struct connshutdowns shutdowns;
  /* handle used for closing cached connections */
  struct Curl_easy *closure_handle;
```

[↑ Back to docs](conncache_h_docs.md)

### `certain`

```
#ifdef DEBUGBUILD
/* the debug versions of these macros make extra certain that the lock is
   never doubly locked or unlocked */
```

[↑ Back to docs](conncache_h_docs.md)

### `changing`

```
/*
 * All accesses to struct fields and changing of data in the connection cache
 * and connectbundles must be done with the conncache LOCKED. The cac...
```

[↑ Back to docs](conncache_h_docs.md)

### `closing`

```
  struct connshutdowns shutdowns;
  /* handle used for closing cached connections */
  struct Curl_easy *closure_handle;
```

[↑ Back to docs](conncache_h_docs.md)

### `closure_handle`

```
  /* handle used for closing cached connections */
  struct Curl_easy *closure_handle;
  struct Curl_multi *multi; /* Optional, set if cache belongs t...
```

[↑ Back to docs](conncache_h_docs.md)

### `complete`

```
 * will be shut down first before discarding. If the shutdown
 * is not immediately complete, the connection
 * will be placed into the cache is shutd...
```

[↑ Back to docs](conncache_h_docs.md)

### `conn`

```
/*
 * All accesses to struct fields and changing of data in the connection cache
 * and connectbundles must be done with the conncache LOCKED. The cac...
```

[↑ Back to docs](conncache_h_docs.md)

### `conn_list`

```
struct connshutdowns {
  struct Curl_llist conn_list;  /* The connectdata to shut down */
  BIT(iter_locked);  /* TRUE while iterating the list */
```

[↑ Back to docs](conncache_h_docs.md)

### `connc`

```
 * All accesses to struct fields and changing of data in the connection cache
 * and connectbundles must be done with the conncache LOCKED. The cache ...
```

[↑ Back to docs](conncache_h_docs.md)

### `conncache`

```
 * All accesses to struct fields and changing of data in the connection cache
 * and connectbundles must be done with the conncache LOCKED. The cache ...
```

[↑ Back to docs](conncache_h_docs.md)

### `conncache_lock`

```
                      CURL_LOCK_ACCESS_SINGLE);                         \
      DEBUGASSERT(!(x)->state.conncache_lock);                          \
  ...
```

[↑ Back to docs](conncache_h_docs.md)

### `connectbundle`

```
 * All accesses to struct fields and changing of data in the connection cache
 * and connectbundles must be done with the conncache LOCKED. The cache ...
```

[↑ Back to docs](conncache_h_docs.md)

### `connectbundles`

```
 * All accesses to struct fields and changing of data in the connection cache
 * and connectbundles must be done with the conncache LOCKED. The cache ...
```

[↑ Back to docs](conncache_h_docs.md)

### `connectdata`

```

struct connectdata;
struct curl_pollfds;
```

[↑ Back to docs](conncache_h_docs.md)

### `connection`

```
/*
 * All accesses to struct fields and changing of data in the connection cache
 * and connectbundles must be done with the conncache LOCKED. The cac...
```

[↑ Back to docs](conncache_h_docs.md)

### `connections`

```
  struct connshutdowns shutdowns;
  /* handle used for closing cached connections */
  struct Curl_easy *closure_handle;
```

[↑ Back to docs](conncache_h_docs.md)

### `connshutdowns`

```

struct connshutdowns {
  struct Curl_llist conn_list;  /* The connectdata to shut down */
```

[↑ Back to docs](conncache_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](conncache_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](conncache_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](conncache_h_docs.md)

### `correct`

```

/* return the correct bundle, to a host or a proxy */
struct connectbundle *Curl_conncache_find_bundle(struct Curl_easy *data,
```

[↑ Back to docs](conncache_h_docs.md)

### `cpfds`

```
CURLcode Curl_conncache_add_pollfds(struct conncache *connc,
                                    struct curl_pollfds *cpfds);
CURLcode Curl_conncache_...
```

[↑ Back to docs](conncache_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](conncache_h_docs.md)

### `curl_off_t`

```
  size_t num_conn;
  curl_off_t next_connection_id;
  curl_off_t next_easy_id;
```

[↑ Back to docs](conncache_h_docs.md)

### `curl_pollfds`

```
struct connectdata;
struct curl_pollfds;
struct curl_waitfds;
```

[↑ Back to docs](conncache_h_docs.md)

### `curl_socket_t`

```
void Curl_conncache_multi_socket(struct Curl_multi *multi,
                                 curl_socket_t s, int ev_bitmask);
void Curl_conncache_mult...
```

[↑ Back to docs](conncache_h_docs.md)

### `curl_waitfds`

```
struct curl_pollfds;
struct curl_waitfds;
struct Curl_multi;
```

[↑ Back to docs](conncache_h_docs.md)

### `curltime`

```
  curl_off_t next_easy_id;
  struct curltime last_cleanup;
  struct connshutdowns shutdowns;
```

[↑ Back to docs](conncache_h_docs.md)

### `currently`

```
                                                 struct conncache *connc);
/* returns number of connections currently held in the connection cache */
...
```

[↑ Back to docs](conncache_h_docs.md)

### `cwfds`

```
CURLcode Curl_conncache_add_waitfds(struct conncache *connc,
                                    struct curl_waitfds *cwfds);

```

[↑ Back to docs](conncache_h_docs.md)


## D

### `DEBUGASSERT`

```
                      CURL_LOCK_ACCESS_SINGLE);                         \
      DEBUGASSERT(!(x)->state.conncache_lock);                          \
  ...
```

[↑ Back to docs](conncache_h_docs.md)

### `DEBUGBUILD`

```

#ifdef DEBUGBUILD
/* the debug versions of these macros make extra certain that the lock is
```

[↑ Back to docs](conncache_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Linus Nielsen Feltzing, <linus@haxx.se>
```

[↑ Back to docs](conncache_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Linus Nielsen Feltzing, <linus@haxx.se>
```

[↑ Back to docs](conncache_h_docs.md)

### `data`

```
/*
 * All accesses to struct fields and changing of data in the connection cache
 * and connectbundles must be done with the conncache LOCKED. The cac...
```

[↑ Back to docs](conncache_h_docs.md)

### `debug`

```
#ifdef DEBUGBUILD
/* the debug versions of these macros make extra certain that the lock is
   never doubly locked or unlocked */
```

[↑ Back to docs](conncache_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_CONNCACHE_H
#define HEADER_CURL_CONNCACHE_H
/***************************************************************************
```

[↑ Back to docs](conncache_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](conncache_h_docs.md)

### `discarding`

```
 * Tear down the connection. If `aborted` is FALSE, the connection
 * will be shut down first before discarding. If the shutdown
 * is not immediately...
```

[↑ Back to docs](conncache_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](conncache_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](conncache_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](conncache_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](conncache_h_docs.md)

### `done`

```
 * All accesses to struct fields and changing of data in the connection cache
 * and connectbundles must be done with the conncache LOCKED. The cache ...
```

[↑ Back to docs](conncache_h_docs.md)

### `doubly`

```
/* the debug versions of these macros make extra certain that the lock is
   never doubly locked or unlocked */
#define CONNCACHE_LOCK(x)             ...
```

[↑ Back to docs](conncache_h_docs.md)

### `down`

```

struct connshutdowns {
  struct Curl_llist conn_list;  /* The connectdata to shut down */
```

[↑ Back to docs](conncache_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](conncache_h_docs.md)

### `else`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Linus Nielsen Feltzing, <linus@haxx.se>
 *
```

[↑ Back to docs](conncache_h_docs.md)

### `endif`

```
    Curl_share_unlock((x), CURL_LOCK_DATA_CONNECT)
#endif

```

[↑ Back to docs](conncache_h_docs.md)

### `error`

```
/* Init the cache, pass multi only if cache is owned by it.
 * returns 1 on error, 0 is fine.
 */
```

[↑ Back to docs](conncache_h_docs.md)

### `ev_bitmask`

```
void Curl_conncache_multi_socket(struct Curl_multi *multi,
                                 curl_socket_t s, int ev_bitmask);
void Curl_conncache_mult...
```

[↑ Back to docs](conncache_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](conncache_h_docs.md)

### `extra`

```
#ifdef DEBUGBUILD
/* the debug versions of these macros make extra certain that the lock is
   never doubly locked or unlocked */
```

[↑ Back to docs](conncache_h_docs.md)


## F

### `FALSE`

```
      DEBUGASSERT((x)->state.conncache_lock);                           \
      (x)->state.conncache_lock = FALSE;                                \
  ...
```

[↑ Back to docs](conncache_h_docs.md)

### `Feltzing`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Linus Nielsen Feltzing, <linus@haxx.se>
 *
```

[↑ Back to docs](conncache_h_docs.md)

### `fields`

```
/*
 * All accesses to struct fields and changing of data in the connection cache
 * and connectbundles must be done with the conncache LOCKED. The cac...
```

[↑ Back to docs](conncache_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](conncache_h_docs.md)

### `fine`

```
#ifndef HEADER_CURL_CONNCACHE_H
#define HEADER_CURL_CONNCACHE_H
/***************************************************************************
```

[↑ Back to docs](conncache_h_docs.md)

### `first`

```
struct connectdata *
Curl_conncache_find_first_connection(struct conncache *connc);

```

[↑ Back to docs](conncache_h_docs.md)

### `flags`

```
/**
 * Add sockets and POLLIN/OUT flags for connections handled by the cache.
 */
```

[↑ Back to docs](conncache_h_docs.md)

### `for`

```
  struct connshutdowns shutdowns;
  /* handle used for closing cached connections */
  struct Curl_easy *closure_handle;
```

[↑ Back to docs](conncache_h_docs.md)

### `func`

```
                            void *param,
                            int (*func)(struct Curl_easy *data,
                                        struc...
```

[↑ Back to docs](conncache_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](conncache_h_docs.md)


## H

### `HEADER_CURL_CONNCACHE_H`

```
#ifndef HEADER_CURL_CONNCACHE_H
#define HEADER_CURL_CONNCACHE_H
```

[↑ Back to docs](conncache_h_docs.md)

### `handle`

```
  struct connshutdowns shutdowns;
  /* handle used for closing cached connections */
  struct Curl_easy *closure_handle;
```

[↑ Back to docs](conncache_h_docs.md)

### `handled`

```
/**
 * Add sockets and POLLIN/OUT flags for connections handled by the cache.
 */
```

[↑ Back to docs](conncache_h_docs.md)

### `hash`

```
struct conncache {
  struct Curl_hash hash;
  size_t num_conn;
```

[↑ Back to docs](conncache_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](conncache_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Linus Nielsen Feltzing, <linus@haxx.se>
```

[↑ Back to docs](conncache_h_docs.md)

### `held`

```
                                                 struct conncache *connc);
/* returns number of connections currently held in the connection cache */
...
```

[↑ Back to docs](conncache_h_docs.md)

### `host`

```

/* return the correct bundle, to a host or a proxy */
struct connectbundle *Curl_conncache_find_bundle(struct Curl_easy *data,
```

[↑ Back to docs](conncache_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](conncache_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](conncache_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](conncache_h_docs.md)

### `Init`

```

/* Init the cache, pass multi only if cache is owned by it.
 * returns 1 on error, 0 is fine.
```

[↑ Back to docs](conncache_h_docs.md)

### `ifdef`

```

#ifdef DEBUGBUILD
/* the debug versions of these macros make extra certain that the lock is
```

[↑ Back to docs](conncache_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_CONNCACHE_H
#define HEADER_CURL_CONNCACHE_H
```

[↑ Back to docs](conncache_h_docs.md)

### `immediately`

```
 * will be shut down first before discarding. If the shutdown
 * is not immediately complete, the connection
 * will be placed into the cache is shutd...
```

[↑ Back to docs](conncache_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](conncache_h_docs.md)

### `include`

```

#include <curl/curl.h>
#include "timeval.h"
```

[↑ Back to docs](conncache_h_docs.md)

### `initial`

```
#define BUNDLE_NO_MULTIUSE -1
#define BUNDLE_UNKNOWN     0  /* initial value */
#define BUNDLE_MULTIPLEX   2
```

[↑ Back to docs](conncache_h_docs.md)

### `int`

```
struct connectbundle {
  int multiuse;                 /* supports multi-use */
  size_t num_connections;       /* Number of connections in the bundle...
```

[↑ Back to docs](conncache_h_docs.md)

### `into`

```
 * is not immediately complete, the connection
 * will be placed into the cache is shutdown queue.
 */
```

[↑ Back to docs](conncache_h_docs.md)

### `iter_locked`

```
  struct Curl_llist conn_list;  /* The connectdata to shut down */
  BIT(iter_locked);  /* TRUE while iterating the list */
};
```

[↑ Back to docs](conncache_h_docs.md)

### `iterating`

```
  struct Curl_llist conn_list;  /* The connectdata to shut down */
  BIT(iter_locked);  /* TRUE while iterating the list */
};
```

[↑ Back to docs](conncache_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](conncache_h_docs.md)


## L

### `LOCKED`

```
 * All accesses to struct fields and changing of data in the connection cache
 * and connectbundles must be done with the conncache LOCKED. The cache ...
```

[↑ Back to docs](conncache_h_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](conncache_h_docs.md)

### `Linus`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Linus Nielsen Feltzing, <linus@haxx.se>
 *
```

[↑ Back to docs](conncache_h_docs.md)

### `last_cleanup`

```
  curl_off_t next_easy_id;
  struct curltime last_cleanup;
  struct connshutdowns shutdowns;
```

[↑ Back to docs](conncache_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](conncache_h_docs.md)

### `linus`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Linus Nielsen Feltzing, <linus@haxx.se>
 *
```

[↑ Back to docs](conncache_h_docs.md)

### `list`

```
struct connshutdowns {
  struct Curl_llist conn_list;  /* The connectdata to shut down */
  BIT(iter_locked);  /* TRUE while iterating the list */
```

[↑ Back to docs](conncache_h_docs.md)

### `lock`

```
  struct Curl_llist conn_list;  /* The connectdata to shut down */
  BIT(iter_locked);  /* TRUE while iterating the list */
};
```

[↑ Back to docs](conncache_h_docs.md)

### `locked`

```
  struct Curl_llist conn_list;  /* The connectdata to shut down */
  BIT(iter_locked);  /* TRUE while iterating the list */
};
```

[↑ Back to docs](conncache_h_docs.md)


## M

### `macros`

```
#ifdef DEBUGBUILD
/* the debug versions of these macros make extra certain that the lock is
   never doubly locked or unlocked */
```

[↑ Back to docs](conncache_h_docs.md)

### `maintenance`

```
/**
 * Perform maintenance on connections in the cache. Specifically,
 * progress the shutdown of connections in the queue.
```

[↑ Back to docs](conncache_h_docs.md)

### `make`

```
#ifdef DEBUGBUILD
/* the debug versions of these macros make extra certain that the lock is
   never doubly locked or unlocked */
```

[↑ Back to docs](conncache_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](conncache_h_docs.md)

### `members`

```
  size_t num_connections;       /* Number of connections in the bundle */
  struct Curl_llist conn_list;  /* The connectdata members of the bundle */
...
```

[↑ Back to docs](conncache_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](conncache_h_docs.md)

### `might`

```
 * All accesses to struct fields and changing of data in the connection cache
 * and connectbundles must be done with the conncache LOCKED. The cache ...
```

[↑ Back to docs](conncache_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](conncache_h_docs.md)

### `multi`

```
struct curl_waitfds;
struct Curl_multi;

```

[↑ Back to docs](conncache_h_docs.md)

### `multiuse`

```
struct connectbundle {
  int multiuse;                 /* supports multi-use */
  size_t num_connections;       /* Number of connections in the bundle...
```

[↑ Back to docs](conncache_h_docs.md)

### `must`

```
 * All accesses to struct fields and changing of data in the connection cache
 * and connectbundles must be done with the conncache LOCKED. The cache ...
```

[↑ Back to docs](conncache_h_docs.md)


## N

### `Nielsen`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Linus Nielsen Feltzing, <linus@haxx.se>
 *
```

[↑ Back to docs](conncache_h_docs.md)

### `Number`

```
  int multiuse;                 /* supports multi-use */
  size_t num_connections;       /* Number of connections in the bundle */
  struct Curl_llist...
```

[↑ Back to docs](conncache_h_docs.md)

### `never`

```
/* the debug versions of these macros make extra certain that the lock is
   never doubly locked or unlocked */
#define CONNCACHE_LOCK(x)             ...
```

[↑ Back to docs](conncache_h_docs.md)

### `next_connection_id`

```
  size_t num_conn;
  curl_off_t next_connection_id;
  curl_off_t next_easy_id;
```

[↑ Back to docs](conncache_h_docs.md)

### `next_easy_id`

```
  curl_off_t next_connection_id;
  curl_off_t next_easy_id;
  struct curltime last_cleanup;
```

[↑ Back to docs](conncache_h_docs.md)

### `not`

```
 * will be shut down first before discarding. If the shutdown
 * is not immediately complete, the connection
 * will be placed into the cache is shutd...
```

[↑ Back to docs](conncache_h_docs.md)

### `num_conn`

```
  struct Curl_hash hash;
  size_t num_conn;
  curl_off_t next_connection_id;
```

[↑ Back to docs](conncache_h_docs.md)

### `num_connections`

```
  int multiuse;                 /* supports multi-use */
  size_t num_connections;       /* Number of connections in the bundle */
  struct Curl_llist...
```

[↑ Back to docs](conncache_h_docs.md)

### `number`

```
                                                 struct conncache *connc);
/* returns number of connections currently held in the connection cache */
...
```

[↑ Back to docs](conncache_h_docs.md)


## O

### `OUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](conncache_h_docs.md)

### `Optional`

```
  struct Curl_easy *closure_handle;
  struct Curl_multi *multi; /* Optional, set if cache belongs to multi */
};
```

[↑ Back to docs](conncache_h_docs.md)

### `only`

```

/* Init the cache, pass multi only if cache is owned by it.
 * returns 1 on error, 0 is fine.
```

[↑ Back to docs](conncache_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](conncache_h_docs.md)

### `owned`

```

/* Init the cache, pass multi only if cache is owned by it.
 * returns 1 on error, 0 is fine.
```

[↑ Back to docs](conncache_h_docs.md)


## P

### `POLLIN`

```
/**
 * Add sockets and POLLIN/OUT flags for connections handled by the cache.
 */
```

[↑ Back to docs](conncache_h_docs.md)

### `Perform`

```
/**
 * Perform maintenance on connections in the cache. Specifically,
 * progress the shutdown of connections in the queue.
```

[↑ Back to docs](conncache_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](conncache_h_docs.md)

### `param`

```
                            struct conncache *connc,
                            void *param,
                            int (*func)(struct Curl_easy...
```

[↑ Back to docs](conncache_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](conncache_h_docs.md)

### `pass`

```

/* Init the cache, pass multi only if cache is owned by it.
 * returns 1 on error, 0 is fine.
```

[↑ Back to docs](conncache_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](conncache_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](conncache_h_docs.md)

### `placed`

```
 * is not immediately complete, the connection
 * will be placed into the cache is shutdown queue.
 */
```

[↑ Back to docs](conncache_h_docs.md)

### `progress`

```
 * Perform maintenance on connections in the cache. Specifically,
 * progress the shutdown of connections in the queue.
 */
```

[↑ Back to docs](conncache_h_docs.md)

### `proxy`

```

/* return the correct bundle, to a host or a proxy */
struct connectbundle *Curl_conncache_find_bundle(struct Curl_easy *data,
```

[↑ Back to docs](conncache_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](conncache_h_docs.md)


## Q

### `queue`

```
 * is not immediately complete, the connection
 * will be placed into the cache is shutdown queue.
 */
```

[↑ Back to docs](conncache_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](conncache_h_docs.md)

### `return`

```
/* Init the cache, pass multi only if cache is owned by it.
 * returns 1 on error, 0 is fine.
 */
```

[↑ Back to docs](conncache_h_docs.md)

### `returns`

```
/* Init the cache, pass multi only if cache is owned by it.
 * returns 1 on error, 0 is fine.
 */
```

[↑ Back to docs](conncache_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](conncache_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](conncache_h_docs.md)

### `Specifically`

```
/**
 * Perform maintenance on connections in the cache. Specifically,
 * progress the shutdown of connections in the queue.
```

[↑ Back to docs](conncache_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Linus Nielsen Feltzing, <linus@haxx.se>
```

[↑ Back to docs](conncache_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](conncache_h_docs.md)

### `set`

```
  struct Curl_easy *closure_handle;
  struct Curl_multi *multi; /* Optional, set if cache belongs to multi */
};
```

[↑ Back to docs](conncache_h_docs.md)

### `share`

```
 * and connectbundles must be done with the conncache LOCKED. The cache might
 * be shared.
 */
```

[↑ Back to docs](conncache_h_docs.md)

### `shared`

```
 * and connectbundles must be done with the conncache LOCKED. The cache might
 * be shared.
 */
```

[↑ Back to docs](conncache_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](conncache_h_docs.md)

### `shut`

```

struct connshutdowns {
  struct Curl_llist conn_list;  /* The connectdata to shut down */
```

[↑ Back to docs](conncache_h_docs.md)

### `shutdown`

```

struct connshutdowns {
  struct Curl_llist conn_list;  /* The connectdata to shut down */
```

[↑ Back to docs](conncache_h_docs.md)

### `shutdowns`

```

struct connshutdowns {
  struct Curl_llist conn_list;  /* The connectdata to shut down */
```

[↑ Back to docs](conncache_h_docs.md)

### `size`

```
  struct Curl_hash hash;
  size_t num_conn;
  curl_off_t next_connection_id;
```

[↑ Back to docs](conncache_h_docs.md)

### `size_t`

```
  struct Curl_hash hash;
  size_t num_conn;
  curl_off_t next_connection_id;
```

[↑ Back to docs](conncache_h_docs.md)

### `sockets`

```
/**
 * Add sockets and POLLIN/OUT flags for connections handled by the cache.
 */
```

[↑ Back to docs](conncache_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](conncache_h_docs.md)

### `state`

```
                      CURL_LOCK_ACCESS_SINGLE);                         \
      DEBUGASSERT(!(x)->state.conncache_lock);                          \
  ...
```

[↑ Back to docs](conncache_h_docs.md)

### `struct`

```
/*
 * All accesses to struct fields and changing of data in the connection cache
 * and connectbundles must be done with the conncache LOCKED. The cac...
```

[↑ Back to docs](conncache_h_docs.md)

### `supports`

```
struct connectbundle {
  int multiuse;                 /* supports multi-use */
  size_t num_connections;       /* Number of connections in the bundle...
```

[↑ Back to docs](conncache_h_docs.md)


## T

### `TRUE`

```
  struct Curl_llist conn_list;  /* The connectdata to shut down */
  BIT(iter_locked);  /* TRUE while iterating the list */
};
```

[↑ Back to docs](conncache_h_docs.md)

### `Tear`

```
/**
 * Tear down the connection. If `aborted` is FALSE, the connection
 * will be shut down first before discarding. If the shutdown
```

[↑ Back to docs](conncache_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](conncache_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](conncache_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](conncache_h_docs.md)

### `that`

```
#ifdef DEBUGBUILD
/* the debug versions of these macros make extra certain that the lock is
   never doubly locked or unlocked */
```

[↑ Back to docs](conncache_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](conncache_h_docs.md)

### `these`

```
#ifdef DEBUGBUILD
/* the debug versions of these macros make extra certain that the lock is
   never doubly locked or unlocked */
```

[↑ Back to docs](conncache_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](conncache_h_docs.md)

### `timeval`

```
#include <curl/curl.h>
#include "timeval.h"

```

[↑ Back to docs](conncache_h_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](conncache_h_docs.md)

### `unlocked`

```
/* the debug versions of these macros make extra certain that the lock is
   never doubly locked or unlocked */
#define CONNCACHE_LOCK(x)             ...
```

[↑ Back to docs](conncache_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](conncache_h_docs.md)

### `used`

```
  struct connshutdowns shutdowns;
  /* handle used for closing cached connections */
  struct Curl_easy *closure_handle;
```

[↑ Back to docs](conncache_h_docs.md)


## V

### `value`

```
#define BUNDLE_NO_MULTIUSE -1
#define BUNDLE_UNKNOWN     0  /* initial value */
#define BUNDLE_MULTIPLEX   2
```

[↑ Back to docs](conncache_h_docs.md)

### `versions`

```
#ifdef DEBUGBUILD
/* the debug versions of these macros make extra certain that the lock is
   never doubly locked or unlocked */
```

[↑ Back to docs](conncache_h_docs.md)

### `void`

```
                        size_t size);
void Curl_conncache_destroy(struct conncache *connc);

```

[↑ Back to docs](conncache_h_docs.md)


## W

### `WARN_UNUSED_RESULT`

```
                                struct connectdata *conn);
CURLcode Curl_conncache_add_conn(struct Curl_easy *data) WARN_UNUSED_RESULT;
void Curl_conn...
```

[↑ Back to docs](conncache_h_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](conncache_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](conncache_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](conncache_h_docs.md)

### `while`

```
  struct Curl_llist conn_list;  /* The connectdata to shut down */
  BIT(iter_locked);  /* TRUE while iterating the list */
};
```

[↑ Back to docs](conncache_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](conncache_h_docs.md)

### `will`

```
 * Tear down the connection. If `aborted` is FALSE, the connection
 * will be shut down first before discarding. If the shutdown
 * is not immediately...
```

[↑ Back to docs](conncache_h_docs.md)

### `with`

```
 * All accesses to struct fields and changing of data in the connection cache
 * and connectbundles must be done with the conncache LOCKED. The cache ...
```

[↑ Back to docs](conncache_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](conncache_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](conncache_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
