# Keywords Index: multihandle.h

**Source:** `third_party/curl/lib/multihandle.h`
**Total Keywords:** 380

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](multihandle_h_docs.md)

### `API`

```

  /* callback function and user data pointer for the *socket() API */
  curl_socket_callback socket_cb;
```

[↑ Back to docs](multihandle_h_docs.md)

### `above`

```

  unsigned int num_easy; /* amount of entries in the linked list above. */
  unsigned int num_alive; /* amount of easy handles that are added but hav...
```

[↑ Back to docs](multihandle_h_docs.md)

### `action`

```
/* we support N sockets per easy handle. Set the corresponding bit to what
   action we should wait for */
#define MAX_SOCKSPEREASYHANDLE 5
```

[↑ Back to docs](multihandle_h_docs.md)

### `actual`

```
  /* buffer used for transfer data, lazy initialized */
  char *xfer_buf; /* the actual buffer */
  size_t xfer_buf_len;      /* the allocated length ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `add`

```

/* NOTE: if you add a state here, add the name to the statename[] array as
   well!
```

[↑ Back to docs](multihandle_h_docs.md)

### `added`

```
  unsigned int num_easy; /* amount of entries in the linked list above. */
  unsigned int num_alive; /* amount of easy handles that are added but have...
```

[↑ Back to docs](multihandle_h_docs.md)

### `after`

```
#ifdef DEBUGBUILD
  BIT(warned);                 /* true after user warned of DEBUGBUILD */
#endif
```

[↑ Back to docs](multihandle_h_docs.md)

### `all`

```

  /* callback function and user data pointer for the *socket() API */
  curl_socket_callback socket_cb;
```

[↑ Back to docs](multihandle_h_docs.md)

### `allocated`

```
  char *xfer_buf; /* the actual buffer */
  size_t xfer_buf_len;      /* the allocated length */
  /* buffer used for upload data, lazy initialized */
```

[↑ Back to docs](multihandle_h_docs.md)

### `allowed`

```
  unsigned int maxconnects; /* if >0, a fixed limit of the maximum number of
                               entries we are allowed to grow the connect...
```

[↑ Back to docs](multihandle_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multihandle_h_docs.md)

### `amount`

```

  unsigned int num_easy; /* amount of entries in the linked list above. */
  unsigned int num_alive; /* amount of easy handles that are added but hav...
```

[↑ Back to docs](multihandle_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multihandle_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multihandle_h_docs.md)

### `array`

```

/* NOTE: if you add a state here, add the name to the statename[] array as
   well!
```

[↑ Back to docs](multihandle_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multihandle_h_docs.md)

### `awaiting`

```
  MSTATE_CONNECT,      /* 3 - resolve/connect has been sent off */
  MSTATE_RESOLVING,    /* 4 - awaiting the resolve to finalize */
  MSTATE_CONNECTI...
```

[↑ Back to docs](multihandle_h_docs.md)


## B

### `BIT`

```
  unsigned char ipv6_up;       /* IPV6_* defined */
  BIT(multiplexing);           /* multiplexing wanted */
  BIT(recheckstate);           /* see Cur...
```

[↑ Back to docs](multihandle_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](multihandle_h_docs.md)

### `because`

```
  MSTATE_PERFORMING,   /* 13 - transfer data */
  MSTATE_RATELIMITING, /* 14 - wait because limit-rate exceeded */
  MSTATE_DONE,         /* 15 - post...
```

[↑ Back to docs](multihandle_h_docs.md)

### `been`

```
  MSTATE_SETUP,        /* 2 - start a new transfer */
  MSTATE_CONNECT,      /* 3 - resolve/connect has been sent off */
  MSTATE_RESOLVING,    /* 4 -...
```

[↑ Back to docs](multihandle_h_docs.md)

### `being`

```
                burn */
  BIT(xfer_buf_borrowed);      /* xfer_buf is currently being borrowed */
  BIT(xfer_ulbuf_borrowed);    /* xfer_ulbuf is curr...
```

[↑ Back to docs](multihandle_h_docs.md)

### `bit`

```

/* we support N sockets per easy handle. Set the corresponding bit to what
   action we should wait for */
```

[↑ Back to docs](multihandle_h_docs.md)

### `borrowed`

```
                burn */
  BIT(xfer_buf_borrowed);      /* xfer_buf is currently being borrowed */
  BIT(xfer_ulbuf_borrowed);    /* xfer_ulbuf is curr...
```

[↑ Back to docs](multihandle_h_docs.md)

### `buffer`

```

  /* buffer used for transfer data, lazy initialized */
  char *xfer_buf; /* the actual buffer */
```

[↑ Back to docs](multihandle_h_docs.md)

### `bundles`

```

  /* Shared connection cache (bundles)*/
  struct conncache conn_cache;
```

[↑ Back to docs](multihandle_h_docs.md)

### `burn`

```
  BIT(dead); /* a callback returned error, everything needs to crash and
                burn */
  BIT(xfer_buf_borrowed);      /* xfer_buf is current...
```

[↑ Back to docs](multihandle_h_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multihandle_h_docs.md)


## C

### `COMPLETE`

```
  MSTATE_DONE,         /* 15 - post data transfer operation */
  MSTATE_COMPLETED,    /* 16 - operation complete */
  MSTATE_MSGSENT,      /* 17 - the...
```

[↑ Back to docs](multihandle_h_docs.md)

### `CONCURRENT`

```

/* value for MAXIMUM CONCURRENT STREAMS upper limit */
#define INITIAL_MAX_CONCURRENT_STREAMS ((1U << 31) - 1)
```

[↑ Back to docs](multihandle_h_docs.md)

### `CONNECT`

```
  MSTATE_SETUP,        /* 2 - start a new transfer */
  MSTATE_CONNECT,      /* 3 - resolve/connect has been sent off */
  MSTATE_RESOLVING,    /* 4 -...
```

[↑ Back to docs](multihandle_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multihandle_h_docs.md)

### `CURLM`

```
  struct Curl_llist_element list;
  /* the 'CURLMsg' is the part that is visible to the external user */
  struct CURLMsg extmsg;
```

[↑ Back to docs](multihandle_h_docs.md)

### `CURLMsg`

```
  struct Curl_llist_element list;
  /* the 'CURLMsg' is the part that is visible to the external user */
  struct CURLMsg extmsg;
```

[↑ Back to docs](multihandle_h_docs.md)

### `CURLMstate`

```
  MSTATE_LAST          /* 18 - not a true state, never use this */
} CURLMstate;

```

[↑ Back to docs](multihandle_h_docs.md)

### `CURLPIPE_ANY`

```

#define CURLPIPE_ANY (CURLPIPE_MULTIPLEX)

```

[↑ Back to docs](multihandle_h_docs.md)

### `CURLPIPE_MULTIPLEX`

```

#define CURLPIPE_ANY (CURLPIPE_MULTIPLEX)

```

[↑ Back to docs](multihandle_h_docs.md)

### `CURL_DISABLE_SOCKETPAIR`

```

#if !defined(CURL_DISABLE_SOCKETPAIR)
#define ENABLE_WAKEUP
```

[↑ Back to docs](multihandle_h_docs.md)

### `CURL_MULTI_HANDLE`

```
  /* First a simple identifier to easier detect if a user mix up
     this multi handle with an easy handle. Set this to CURL_MULTI_HANDLE. */
  unsig...
```

[↑ Back to docs](multihandle_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](multihandle_h_docs.md)

### `Curl_easy`

```
  /* We have a doubly-linked list with easy handles */
  struct Curl_easy *easyp;
  struct Curl_easy *easylp; /* last node */
```

[↑ Back to docs](multihandle_h_docs.md)

### `Curl_easys`

```

  struct Curl_llist pending; /* Curl_easys that are in the
                                MSTATE_PENDING state */
```

[↑ Back to docs](multihandle_h_docs.md)

### `Curl_hash`

```
  /* Hostname cache */
  struct Curl_hash hostcache;

```

[↑ Back to docs](multihandle_h_docs.md)

### `Curl_hash_add2`

```
   * Elements need to be added with their own destructor to be invoked when
   * the multi handle is cleaned up (see Curl_hash_add2()).*/
  struct Cur...
```

[↑ Back to docs](multihandle_h_docs.md)

### `Curl_llist`

```
struct Curl_message {
  struct Curl_llist_element list;
  /* the 'CURLMsg' is the part that is visible to the external user */
```

[↑ Back to docs](multihandle_h_docs.md)

### `Curl_llist_element`

```
struct Curl_message {
  struct Curl_llist_element list;
  /* the 'CURLMsg' is the part that is visible to the external user */
```

[↑ Back to docs](multihandle_h_docs.md)

### `Curl_message`

```

struct Curl_message {
  struct Curl_llist_element list;
```

[↑ Back to docs](multihandle_h_docs.md)

### `Curl_multi`

```
/* This is the struct known as CURLM on the outside */
struct Curl_multi {
  /* First a simple identifier to easier detect if a user mix up
```

[↑ Back to docs](multihandle_h_docs.md)

### `Curl_multi_connchanged`

```
  BIT(multiplexing);           /* multiplexing wanted */
  BIT(recheckstate);           /* see Curl_multi_connchanged */
  BIT(in_callback);          ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `Curl_tree`

```
     times of all currently set timers */
  struct Curl_tree *timetree;

```

[↑ Back to docs](multihandle_h_docs.md)

### `cache`

```
#include "hash.h"
#include "conncache.h"
#include "psl.h"
```

[↑ Back to docs](multihandle_h_docs.md)

### `callback`

```

  /* callback function and user data pointer for the *socket() API */
  curl_socket_callback socket_cb;
```

[↑ Back to docs](multihandle_h_docs.md)

### `can`

```
  /* 'sockhash' is the lookup hash for socket descriptor => easy handles (note
     the pluralis form, there can be more than one easy handle waiting ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `char`

```
  /* buffer used for transfer data, lazy initialized */
  char *xfer_buf; /* the actual buffer */
  size_t xfer_buf_len;      /* the allocated length ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `cleaned`

```
   * Elements need to be added with their own destructor to be invoked when
   * the multi handle is cleaned up (see Curl_hash_add2()).*/
  struct Cur...
```

[↑ Back to docs](multihandle_h_docs.md)

### `complete`

```
  MSTATE_TUNNELING,    /* 6 - awaiting HTTPS proxy SSL initialization to
                          complete and/or proxy CONNECT to finalize */
  MSTA...
```

[↑ Back to docs](multihandle_h_docs.md)

### `completed`

```

  struct Curl_llist msglist; /* a list of messages from completed transfers */

```

[↑ Back to docs](multihandle_h_docs.md)

### `completing`

```
  MSTATE_PROTOCONNECT, /* 7 - initiate protocol connect procedure */
  MSTATE_PROTOCONNECTING, /* 8 - completing the protocol-specific connect
       ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `conn_cache`

```
  /* Shared connection cache (bundles)*/
  struct conncache conn_cache;

```

[↑ Back to docs](multihandle_h_docs.md)

### `conncache`

```
#include "hash.h"
#include "conncache.h"
#include "psl.h"
```

[↑ Back to docs](multihandle_h_docs.md)

### `connect`

```

struct connectdata;

```

[↑ Back to docs](multihandle_h_docs.md)

### `connectdata`

```

struct connectdata;

```

[↑ Back to docs](multihandle_h_docs.md)

### `connection`

```
  MSTATE_INIT,         /* 0 - start in this state */
  MSTATE_PENDING,      /* 1 - no connections, waiting for one */
  MSTATE_SETUP,        /* 2 - st...
```

[↑ Back to docs](multihandle_h_docs.md)

### `connections`

```
  MSTATE_INIT,         /* 0 - start in this state */
  MSTATE_PENDING,      /* 1 - no connections, waiting for one */
  MSTATE_SETUP,        /* 2 - st...
```

[↑ Back to docs](multihandle_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](multihandle_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multihandle_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multihandle_h_docs.md)

### `corresponding`

```

/* we support N sockets per easy handle. Set the corresponding bit to what
   action we should wait for */
```

[↑ Back to docs](multihandle_h_docs.md)

### `crash`

```
#endif
  BIT(dead); /* a callback returned error, everything needs to crash and
                burn */
```

[↑ Back to docs](multihandle_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multihandle_h_docs.md)

### `curl_multi_timer_callback`

```
  /* timer callback and user data pointer for the *socket() API */
  curl_multi_timer_callback timer_cb;
  void *timer_userp;
```

[↑ Back to docs](multihandle_h_docs.md)

### `curl_push_callback`

```
  /* callback function and user data pointer for server push */
  curl_push_callback push_cb;
  void *push_userp;
```

[↑ Back to docs](multihandle_h_docs.md)

### `curl_socket_callback`

```
  /* callback function and user data pointer for the *socket() API */
  curl_socket_callback socket_cb;
  void *socket_userp;
```

[↑ Back to docs](multihandle_h_docs.md)

### `curl_socket_t`

```
#ifdef ENABLE_WAKEUP
  curl_socket_t wakeup_pair[2]; /* eventfd()/pipe()/socketpair() used for
                                   wakeup 0 is used for...
```

[↑ Back to docs](multihandle_h_docs.md)

### `curltime`

```
  void *timer_userp;
  struct curltime timer_lastcall; /* the fixed time for the timeout for the
                                    previous callback...
```

[↑ Back to docs](multihandle_h_docs.md)

### `current`

```
  /* timetree points to the splay-tree of time nodes to figure out expire
     times of all currently set timers */
  struct Curl_tree *timetree;
```

[↑ Back to docs](multihandle_h_docs.md)

### `currently`

```
  /* timetree points to the splay-tree of time nodes to figure out expire
     times of all currently set timers */
  struct Curl_tree *timetree;
```

[↑ Back to docs](multihandle_h_docs.md)


## D

### `DEBUGBUILD`

```
  BIT(xfer_ulbuf_borrowed);    /* xfer_ulbuf is currently being borrowed */
#ifdef DEBUGBUILD
  BIT(warned);                 /* true after user warned...
```

[↑ Back to docs](multihandle_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](multihandle_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](multihandle_h_docs.md)

### `data`

```

struct connectdata;

```

[↑ Back to docs](multihandle_h_docs.md)

### `dead`

```
#endif
  BIT(dead); /* a callback returned error, everything needs to crash and
                burn */
```

[↑ Back to docs](multihandle_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_MULTIHANDLE_H
#define HEADER_CURL_MULTIHANDLE_H
/***************************************************************************
```

[↑ Back to docs](multihandle_h_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_SOCKETPAIR)
#define ENABLE_WAKEUP
```

[↑ Back to docs](multihandle_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multihandle_h_docs.md)

### `descriptor`

```

  /* 'sockhash' is the lookup hash for socket descriptor => easy handles (note
     the pluralis form, there can be more than one easy handle waiting...
```

[↑ Back to docs](multihandle_h_docs.md)

### `destructor`

```
   * TLS), *not* in the order of connections or current transfers!
   * Elements need to be added with their own destructor to be invoked when
   * th...
```

[↑ Back to docs](multihandle_h_docs.md)

### `detect`

```
struct Curl_multi {
  /* First a simple identifier to easier detect if a user mix up
     this multi handle with an easy handle. Set this to CURL_MULT...
```

[↑ Back to docs](multihandle_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multihandle_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](multihandle_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multihandle_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multihandle_h_docs.md)

### `done`

```
  MSTATE_DOING_MORE,   /* 11 - send off the request (part 2) */
  MSTATE_DID,          /* 12 - done sending off request */
  MSTATE_PERFORMING,   /* 1...
```

[↑ Back to docs](multihandle_h_docs.md)

### `doubly`

```

  /* We have a doubly-linked list with easy handles */
  struct Curl_easy *easyp;
```

[↑ Back to docs](multihandle_h_docs.md)


## E

### `ENABLE_WAKEUP`

```
#if !defined(CURL_DISABLE_SOCKETPAIR)
#define ENABLE_WAKEUP
#endif
```

[↑ Back to docs](multihandle_h_docs.md)

### `Elements`

```
   * TLS), *not* in the order of connections or current transfers!
   * Elements need to be added with their own destructor to be invoked when
   * th...
```

[↑ Back to docs](multihandle_h_docs.md)

### `easier`

```
struct Curl_multi {
  /* First a simple identifier to easier detect if a user mix up
     this multi handle with an easy handle. Set this to CURL_MULT...
```

[↑ Back to docs](multihandle_h_docs.md)

### `easy`

```

/* we support N sockets per easy handle. Set the corresponding bit to what
   action we should wait for */
```

[↑ Back to docs](multihandle_h_docs.md)

### `easylp`

```
  struct Curl_easy *easyp;
  struct Curl_easy *easylp; /* last node */

```

[↑ Back to docs](multihandle_h_docs.md)

### `easyp`

```
  /* We have a doubly-linked list with easy handles */
  struct Curl_easy *easyp;
  struct Curl_easy *easylp; /* last node */
```

[↑ Back to docs](multihandle_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](multihandle_h_docs.md)

### `elements`

```
  /* `proto_hash` is a general key-value store for protocol implementations
   * with the lifetime of the multi handle. The number of elements kept he...
```

[↑ Back to docs](multihandle_h_docs.md)

### `else`

```
  WSAEVENT wsa_event; /* winsock event used for waits */
#else
#ifdef ENABLE_WAKEUP
```

[↑ Back to docs](multihandle_h_docs.md)

### `endif`

```
#define ENABLE_WAKEUP
#endif

```

[↑ Back to docs](multihandle_h_docs.md)

### `entries`

```

  unsigned int num_easy; /* amount of entries in the linked list above. */
  unsigned int num_alive; /* amount of easy handles that are added but hav...
```

[↑ Back to docs](multihandle_h_docs.md)

### `enum`

```
*/
typedef enum {
  MSTATE_INIT,         /* 0 - start in this state */
```

[↑ Back to docs](multihandle_h_docs.md)

### `error`

```
#endif
  BIT(dead); /* a callback returned error, everything needs to crash and
                burn */
```

[↑ Back to docs](multihandle_h_docs.md)

### `event`

```
#ifdef USE_WINSOCK
  WSAEVENT wsa_event; /* winsock event used for waits */
#else
```

[↑ Back to docs](multihandle_h_docs.md)

### `eventfd`

```
#ifdef ENABLE_WAKEUP
  curl_socket_t wakeup_pair[2]; /* eventfd()/pipe()/socketpair() used for
                                   wakeup 0 is used for...
```

[↑ Back to docs](multihandle_h_docs.md)

### `everything`

```
#endif
  BIT(dead); /* a callback returned error, everything needs to crash and
                burn */
```

[↑ Back to docs](multihandle_h_docs.md)

### `exceeded`

```
  MSTATE_PERFORMING,   /* 13 - transfer data */
  MSTATE_RATELIMITING, /* 14 - wait because limit-rate exceeded */
  MSTATE_DONE,         /* 15 - post...
```

[↑ Back to docs](multihandle_h_docs.md)

### `executing`

```
  BIT(recheckstate);           /* see Curl_multi_connchanged */
  BIT(in_callback);            /* true while executing a callback */
#ifdef USE_OPENSS...
```

[↑ Back to docs](multihandle_h_docs.md)

### `expire`

```

  /* timetree points to the splay-tree of time nodes to figure out expire
     times of all currently set timers */
```

[↑ Back to docs](multihandle_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](multihandle_h_docs.md)

### `external`

```
  struct Curl_llist_element list;
  /* the 'CURLMsg' is the part that is visible to the external user */
  struct CURLMsg extmsg;
```

[↑ Back to docs](multihandle_h_docs.md)

### `extmsg`

```
  /* the 'CURLMsg' is the part that is visible to the external user */
  struct CURLMsg extmsg;
};
```

[↑ Back to docs](multihandle_h_docs.md)


## F

### `First`

```
struct Curl_multi {
  /* First a simple identifier to easier detect if a user mix up
     this multi handle with an easy handle. Set this to CURL_MULT...
```

[↑ Back to docs](multihandle_h_docs.md)

### `figure`

```

  /* timetree points to the splay-tree of time nodes to figure out expire
     times of all currently set timers */
```

[↑ Back to docs](multihandle_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multihandle_h_docs.md)

### `finalize`

```
  MSTATE_CONNECT,      /* 3 - resolve/connect has been sent off */
  MSTATE_RESOLVING,    /* 4 - awaiting the resolve to finalize */
  MSTATE_CONNECTI...
```

[↑ Back to docs](multihandle_h_docs.md)

### `fixed`

```

  long max_host_connections; /* if >0, a fixed limit of the maximum number
                                of connections per host */
```

[↑ Back to docs](multihandle_h_docs.md)

### `for`

```
  MSTATE_INIT,         /* 0 - start in this state */
  MSTATE_PENDING,      /* 1 - no connections, waiting for one */
  MSTATE_SETUP,        /* 2 - st...
```

[↑ Back to docs](multihandle_h_docs.md)

### `form`

```
  /* 'sockhash' is the lookup hash for socket descriptor => easy handles (note
     the pluralis form, there can be more than one easy handle waiting ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `from`

```

  struct Curl_llist msglist; /* a list of messages from completed transfers */

```

[↑ Back to docs](multihandle_h_docs.md)

### `function`

```

  /* callback function and user data pointer for the *socket() API */
  curl_socket_callback socket_cb;
```

[↑ Back to docs](multihandle_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](multihandle_h_docs.md)


## G

### `GETSOCK_READABLE`

```
#define MAX_SOCKSPEREASYHANDLE 5
#define GETSOCK_READABLE (0x00ff)
#define GETSOCK_WRITABLE (0xff00)
```

[↑ Back to docs](multihandle_h_docs.md)

### `GETSOCK_WRITABLE`

```
#define GETSOCK_READABLE (0x00ff)
#define GETSOCK_WRITABLE (0xff00)

```

[↑ Back to docs](multihandle_h_docs.md)

### `general`

```
  struct Curl_hash sockhash;
  /* `proto_hash` is a general key-value store for protocol implementations
   * with the lifetime of the multi handle. T...
```

[↑ Back to docs](multihandle_h_docs.md)

### `grow`

```
  unsigned int maxconnects; /* if >0, a fixed limit of the maximum number of
                               entries we are allowed to grow the connect...
```

[↑ Back to docs](multihandle_h_docs.md)


## H

### `HEADER_CURL_MULTIHANDLE_H`

```
#ifndef HEADER_CURL_MULTIHANDLE_H
#define HEADER_CURL_MULTIHANDLE_H
```

[↑ Back to docs](multihandle_h_docs.md)

### `HTTPS`

```
  MSTATE_CONNECTING,   /* 5 - awaiting the TCP connect to finalize */
  MSTATE_TUNNELING,    /* 6 - awaiting HTTPS proxy SSL initialization to
       ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `Hostname`

```

  /* Hostname cache */
  struct Curl_hash hostcache;
```

[↑ Back to docs](multihandle_h_docs.md)

### `handle`

```

/* we support N sockets per easy handle. Set the corresponding bit to what
   action we should wait for */
```

[↑ Back to docs](multihandle_h_docs.md)

### `handles`

```

  /* We have a doubly-linked list with easy handles */
  struct Curl_easy *easyp;
```

[↑ Back to docs](multihandle_h_docs.md)

### `handling`

```
  long max_shutdown_connections; /* if >0, a fixed limit of the maximum number
                                 of connections in shutdown handling */...
```

[↑ Back to docs](multihandle_h_docs.md)

### `has`

```
#include "llist.h"
#include "hash.h"
#include "conncache.h"
```

[↑ Back to docs](multihandle_h_docs.md)

### `hash`

```
#include "llist.h"
#include "hash.h"
#include "conncache.h"
```

[↑ Back to docs](multihandle_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multihandle_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](multihandle_h_docs.md)

### `here`

```

/* NOTE: if you add a state here, add the name to the statename[] array as
   well!
```

[↑ Back to docs](multihandle_h_docs.md)

### `host`

```
  /* Hostname cache */
  struct Curl_hash hostcache;

```

[↑ Back to docs](multihandle_h_docs.md)

### `hostcache`

```
  /* Hostname cache */
  struct Curl_hash hostcache;

```

[↑ Back to docs](multihandle_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multihandle_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multihandle_h_docs.md)


## I

### `INITIAL_MAX_CONCURRENT_STREAMS`

```
/* value for MAXIMUM CONCURRENT STREAMS upper limit */
#define INITIAL_MAX_CONCURRENT_STREAMS ((1U << 31) - 1)

```

[↑ Back to docs](multihandle_h_docs.md)

### `IPV6_`

```
                               cache to */
#define IPV6_UNKNOWN 0
#define IPV6_DEAD    1
```

[↑ Back to docs](multihandle_h_docs.md)

### `IPV6_DEAD`

```
#define IPV6_UNKNOWN 0
#define IPV6_DEAD    1
#define IPV6_WORKS   2
```

[↑ Back to docs](multihandle_h_docs.md)

### `IPV6_UNKNOWN`

```
                               cache to */
#define IPV6_UNKNOWN 0
#define IPV6_DEAD    1
```

[↑ Back to docs](multihandle_h_docs.md)

### `IPV6_WORKS`

```
#define IPV6_DEAD    1
#define IPV6_WORKS   2
  unsigned char ipv6_up;       /* IPV6_* defined */
```

[↑ Back to docs](multihandle_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](multihandle_h_docs.md)

### `identifier`

```
struct Curl_multi {
  /* First a simple identifier to easier detect if a user mix up
     this multi handle with an easy handle. Set this to CURL_MULT...
```

[↑ Back to docs](multihandle_h_docs.md)

### `ifdef`

```

#ifdef USE_LIBPSL
  /* PSL cache. */
```

[↑ Back to docs](multihandle_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_MULTIHANDLE_H
#define HEADER_CURL_MULTIHANDLE_H
```

[↑ Back to docs](multihandle_h_docs.md)

### `implementations`

```
  struct Curl_hash sockhash;
  /* `proto_hash` is a general key-value store for protocol implementations
   * with the lifetime of the multi handle. T...
```

[↑ Back to docs](multihandle_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](multihandle_h_docs.md)

### `in_callback`

```
  BIT(recheckstate);           /* see Curl_multi_connchanged */
  BIT(in_callback);            /* true while executing a callback */
#ifdef USE_OPENSS...
```

[↑ Back to docs](multihandle_h_docs.md)

### `include`

```

#include "llist.h"
#include "hash.h"
```

[↑ Back to docs](multihandle_h_docs.md)

### `initialization`

```
  MSTATE_CONNECTING,   /* 5 - awaiting the TCP connect to finalize */
  MSTATE_TUNNELING,    /* 6 - awaiting HTTPS proxy SSL initialization to
       ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `initialized`

```

  /* buffer used for transfer data, lazy initialized */
  char *xfer_buf; /* the actual buffer */
```

[↑ Back to docs](multihandle_h_docs.md)

### `initiate`

```
                          complete and/or proxy CONNECT to finalize */
  MSTATE_PROTOCONNECT, /* 7 - initiate protocol connect procedure */
  MSTATE_P...
```

[↑ Back to docs](multihandle_h_docs.md)

### `int`

```
     this multi handle with an easy handle. Set this to CURL_MULTI_HANDLE. */
  unsigned int magic;

```

[↑ Back to docs](multihandle_h_docs.md)

### `invoked`

```
   * TLS), *not* in the order of connections or current transfers!
   * Elements need to be added with their own destructor to be invoked when
   * th...
```

[↑ Back to docs](multihandle_h_docs.md)

### `ipv6_up`

```
#define IPV6_WORKS   2
  unsigned char ipv6_up;       /* IPV6_* defined */
  BIT(multiplexing);           /* multiplexing wanted */
```

[↑ Back to docs](multihandle_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](multihandle_h_docs.md)

### `kept`

```
  /* `proto_hash` is a general key-value store for protocol implementations
   * with the lifetime of the multi handle. The number of elements kept he...
```

[↑ Back to docs](multihandle_h_docs.md)

### `key`

```
  struct Curl_hash sockhash;
  /* `proto_hash` is a general key-value store for protocol implementations
   * with the lifetime of the multi handle. T...
```

[↑ Back to docs](multihandle_h_docs.md)

### `known`

```

/* This is the struct known as CURLM on the outside */
struct Curl_multi {
```

[↑ Back to docs](multihandle_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](multihandle_h_docs.md)

### `last`

```
  struct Curl_easy *easyp;
  struct Curl_easy *easylp; /* last node */

```

[↑ Back to docs](multihandle_h_docs.md)

### `lazy`

```

  /* buffer used for transfer data, lazy initialized */
  char *xfer_buf; /* the actual buffer */
```

[↑ Back to docs](multihandle_h_docs.md)

### `length`

```
  char *xfer_buf; /* the actual buffer */
  size_t xfer_buf_len;      /* the allocated length */
  /* buffer used for upload data, lazy initialized */
```

[↑ Back to docs](multihandle_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multihandle_h_docs.md)

### `lifetime`

```
  /* `proto_hash` is a general key-value store for protocol implementations
   * with the lifetime of the multi handle. The number of elements kept he...
```

[↑ Back to docs](multihandle_h_docs.md)

### `like`

```
   * with the lifetime of the multi handle. The number of elements kept here
   * should be in the order of supported protocols (and sub-protocols lik...
```

[↑ Back to docs](multihandle_h_docs.md)

### `limit`

```
  MSTATE_PERFORMING,   /* 13 - transfer data */
  MSTATE_RATELIMITING, /* 14 - wait because limit-rate exceeded */
  MSTATE_DONE,         /* 15 - post...
```

[↑ Back to docs](multihandle_h_docs.md)

### `linked`

```

  /* We have a doubly-linked list with easy handles */
  struct Curl_easy *easyp;
```

[↑ Back to docs](multihandle_h_docs.md)

### `list`

```

#include "llist.h"
#include "hash.h"
```

[↑ Back to docs](multihandle_h_docs.md)

### `llist`

```

#include "llist.h"
#include "hash.h"
```

[↑ Back to docs](multihandle_h_docs.md)

### `long`

```

  long max_host_connections; /* if >0, a fixed limit of the maximum number
                                of connections per host */
```

[↑ Back to docs](multihandle_h_docs.md)

### `lookup`

```

  /* 'sockhash' is the lookup hash for socket descriptor => easy handles (note
     the pluralis form, there can be more than one easy handle waiting...
```

[↑ Back to docs](multihandle_h_docs.md)


## M

### `MAXIMUM`

```

/* value for MAXIMUM CONCURRENT STREAMS upper limit */
#define INITIAL_MAX_CONCURRENT_STREAMS ((1U << 31) - 1)
```

[↑ Back to docs](multihandle_h_docs.md)

### `MAX_SOCKSPEREASYHANDLE`

```
   action we should wait for */
#define MAX_SOCKSPEREASYHANDLE 5
#define GETSOCK_READABLE (0x00ff)
```

[↑ Back to docs](multihandle_h_docs.md)

### `MSTATE_COMPLETED`

```
  MSTATE_DONE,         /* 15 - post data transfer operation */
  MSTATE_COMPLETED,    /* 16 - operation complete */
  MSTATE_MSGSENT,      /* 17 - the...
```

[↑ Back to docs](multihandle_h_docs.md)

### `MSTATE_CONNECT`

```
  MSTATE_SETUP,        /* 2 - start a new transfer */
  MSTATE_CONNECT,      /* 3 - resolve/connect has been sent off */
  MSTATE_RESOLVING,    /* 4 -...
```

[↑ Back to docs](multihandle_h_docs.md)

### `MSTATE_CONNECTING`

```
  MSTATE_RESOLVING,    /* 4 - awaiting the resolve to finalize */
  MSTATE_CONNECTING,   /* 5 - awaiting the TCP connect to finalize */
  MSTATE_TUNNE...
```

[↑ Back to docs](multihandle_h_docs.md)

### `MSTATE_DID`

```
  MSTATE_DOING_MORE,   /* 11 - send off the request (part 2) */
  MSTATE_DID,          /* 12 - done sending off request */
  MSTATE_PERFORMING,   /* 1...
```

[↑ Back to docs](multihandle_h_docs.md)

### `MSTATE_DO`

```
                             phase */
  MSTATE_DO,           /* 9 - start send off the request (part 1) */
  MSTATE_DOING,        /* 10 - sending off ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `MSTATE_DOING`

```
  MSTATE_DO,           /* 9 - start send off the request (part 1) */
  MSTATE_DOING,        /* 10 - sending off the request (part 1) */
  MSTATE_DOING...
```

[↑ Back to docs](multihandle_h_docs.md)

### `MSTATE_DOING_MORE`

```
  MSTATE_DOING,        /* 10 - sending off the request (part 1) */
  MSTATE_DOING_MORE,   /* 11 - send off the request (part 2) */
  MSTATE_DID,      ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `MSTATE_DONE`

```
  MSTATE_RATELIMITING, /* 14 - wait because limit-rate exceeded */
  MSTATE_DONE,         /* 15 - post data transfer operation */
  MSTATE_COMPLETED, ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `MSTATE_INIT`

```
typedef enum {
  MSTATE_INIT,         /* 0 - start in this state */
  MSTATE_PENDING,      /* 1 - no connections, waiting for one */
```

[↑ Back to docs](multihandle_h_docs.md)

### `MSTATE_LAST`

```
  MSTATE_MSGSENT,      /* 17 - the operation complete message is sent */
  MSTATE_LAST          /* 18 - not a true state, never use this */
} CURLMsta...
```

[↑ Back to docs](multihandle_h_docs.md)

### `MSTATE_MSGSENT`

```
  MSTATE_COMPLETED,    /* 16 - operation complete */
  MSTATE_MSGSENT,      /* 17 - the operation complete message is sent */
  MSTATE_LAST          /...
```

[↑ Back to docs](multihandle_h_docs.md)

### `MSTATE_PENDING`

```
  MSTATE_INIT,         /* 0 - start in this state */
  MSTATE_PENDING,      /* 1 - no connections, waiting for one */
  MSTATE_SETUP,        /* 2 - st...
```

[↑ Back to docs](multihandle_h_docs.md)

### `MSTATE_PERFORMING`

```
  MSTATE_DID,          /* 12 - done sending off request */
  MSTATE_PERFORMING,   /* 13 - transfer data */
  MSTATE_RATELIMITING, /* 14 - wait because...
```

[↑ Back to docs](multihandle_h_docs.md)

### `MSTATE_PROTOCONNECT`

```
                          complete and/or proxy CONNECT to finalize */
  MSTATE_PROTOCONNECT, /* 7 - initiate protocol connect procedure */
  MSTATE_P...
```

[↑ Back to docs](multihandle_h_docs.md)

### `MSTATE_PROTOCONNECTING`

```
  MSTATE_PROTOCONNECT, /* 7 - initiate protocol connect procedure */
  MSTATE_PROTOCONNECTING, /* 8 - completing the protocol-specific connect
       ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `MSTATE_RATELIMITING`

```
  MSTATE_PERFORMING,   /* 13 - transfer data */
  MSTATE_RATELIMITING, /* 14 - wait because limit-rate exceeded */
  MSTATE_DONE,         /* 15 - post...
```

[↑ Back to docs](multihandle_h_docs.md)

### `MSTATE_RESOLVING`

```
  MSTATE_CONNECT,      /* 3 - resolve/connect has been sent off */
  MSTATE_RESOLVING,    /* 4 - awaiting the resolve to finalize */
  MSTATE_CONNECTI...
```

[↑ Back to docs](multihandle_h_docs.md)

### `MSTATE_SETUP`

```
  MSTATE_PENDING,      /* 1 - no connections, waiting for one */
  MSTATE_SETUP,        /* 2 - start a new transfer */
  MSTATE_CONNECT,      /* 3 - r...
```

[↑ Back to docs](multihandle_h_docs.md)

### `MSTATE_TUNNELING`

```
  MSTATE_CONNECTING,   /* 5 - awaiting the TCP connect to finalize */
  MSTATE_TUNNELING,    /* 6 - awaiting HTTPS proxy SSL initialization to
       ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `magic`

```
     this multi handle with an easy handle. Set this to CURL_MULTI_HANDLE. */
  unsigned int magic;

```

[↑ Back to docs](multihandle_h_docs.md)

### `max_concurrent_streams`

```
#endif
  unsigned int max_concurrent_streams;
  unsigned int maxconnects; /* if >0, a fixed limit of the maximum number of
```

[↑ Back to docs](multihandle_h_docs.md)

### `max_host_connections`

```

  long max_host_connections; /* if >0, a fixed limit of the maximum number
                                of connections per host */
```

[↑ Back to docs](multihandle_h_docs.md)

### `max_shutdown_connections`

```
                                 of connections in total */
  long max_shutdown_connections; /* if >0, a fixed limit of the maximum number
           ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `max_total_connections`

```

  long max_total_connections; /* if >0, a fixed limit of the maximum number
                                 of connections in total */
```

[↑ Back to docs](multihandle_h_docs.md)

### `maxconnects`

```
  unsigned int max_concurrent_streams;
  unsigned int maxconnects; /* if >0, a fixed limit of the maximum number of
                               ent...
```

[↑ Back to docs](multihandle_h_docs.md)

### `maximum`

```

  long max_host_connections; /* if >0, a fixed limit of the maximum number
                                of connections per host */
```

[↑ Back to docs](multihandle_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multihandle_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multihandle_h_docs.md)

### `message`

```

struct Curl_message {
  struct Curl_llist_element list;
```

[↑ Back to docs](multihandle_h_docs.md)

### `messages`

```

  struct Curl_llist msglist; /* a list of messages from completed transfers */

```

[↑ Back to docs](multihandle_h_docs.md)

### `mix`

```
struct Curl_multi {
  /* First a simple identifier to easier detect if a user mix up
     this multi handle with an easy handle. Set this to CURL_MULT...
```

[↑ Back to docs](multihandle_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multihandle_h_docs.md)

### `more`

```
  /* 'sockhash' is the lookup hash for socket descriptor => easy handles (note
     the pluralis form, there can be more than one easy handle waiting ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `msglist`

```

  struct Curl_llist msglist; /* a list of messages from completed transfers */

```

[↑ Back to docs](multihandle_h_docs.md)

### `msgsent`

```
                                MSTATE_PENDING state */
  struct Curl_llist msgsent; /* Curl_easys that are in the
                                MST...
```

[↑ Back to docs](multihandle_h_docs.md)

### `multi`

```
/* This is the struct known as CURLM on the outside */
struct Curl_multi {
  /* First a simple identifier to easier detect if a user mix up
```

[↑ Back to docs](multihandle_h_docs.md)

### `multiplexing`

```
  unsigned char ipv6_up;       /* IPV6_* defined */
  BIT(multiplexing);           /* multiplexing wanted */
  BIT(recheckstate);           /* see Cur...
```

[↑ Back to docs](multihandle_h_docs.md)


## N

### `NOTE`

```

/* NOTE: if you add a state here, add the name to the statename[] array as
   well!
```

[↑ Back to docs](multihandle_h_docs.md)

### `name`

```

/* NOTE: if you add a state here, add the name to the statename[] array as
   well!
```

[↑ Back to docs](multihandle_h_docs.md)

### `need`

```
   * TLS), *not* in the order of connections or current transfers!
   * Elements need to be added with their own destructor to be invoked when
   * th...
```

[↑ Back to docs](multihandle_h_docs.md)

### `needs`

```
#endif
  BIT(dead); /* a callback returned error, everything needs to crash and
                burn */
```

[↑ Back to docs](multihandle_h_docs.md)

### `never`

```
  MSTATE_MSGSENT,      /* 17 - the operation complete message is sent */
  MSTATE_LAST          /* 18 - not a true state, never use this */
} CURLMsta...
```

[↑ Back to docs](multihandle_h_docs.md)

### `new`

```
  MSTATE_PENDING,      /* 1 - no connections, waiting for one */
  MSTATE_SETUP,        /* 2 - start a new transfer */
  MSTATE_CONNECT,      /* 3 - r...
```

[↑ Back to docs](multihandle_h_docs.md)

### `node`

```
  struct Curl_easy *easyp;
  struct Curl_easy *easylp; /* last node */

```

[↑ Back to docs](multihandle_h_docs.md)

### `nodes`

```

  /* timetree points to the splay-tree of time nodes to figure out expire
     times of all currently set timers */
```

[↑ Back to docs](multihandle_h_docs.md)

### `not`

```
  MSTATE_MSGSENT,      /* 17 - the operation complete message is sent */
  MSTATE_LAST          /* 18 - not a true state, never use this */
} CURLMsta...
```

[↑ Back to docs](multihandle_h_docs.md)

### `note`

```

  /* 'sockhash' is the lookup hash for socket descriptor => easy handles (note
     the pluralis form, there can be more than one easy handle waiting...
```

[↑ Back to docs](multihandle_h_docs.md)

### `num_alive`

```
  unsigned int num_easy; /* amount of entries in the linked list above. */
  unsigned int num_alive; /* amount of easy handles that are added but have...
```

[↑ Back to docs](multihandle_h_docs.md)

### `num_easy`

```

  unsigned int num_easy; /* amount of entries in the linked list above. */
  unsigned int num_alive; /* amount of easy handles that are added but hav...
```

[↑ Back to docs](multihandle_h_docs.md)

### `number`

```
  /* `proto_hash` is a general key-value store for protocol implementations
   * with the lifetime of the multi handle. The number of elements kept he...
```

[↑ Back to docs](multihandle_h_docs.md)


## O

### `off`

```
  MSTATE_SETUP,        /* 2 - start a new transfer */
  MSTATE_CONNECT,      /* 3 - resolve/connect has been sent off */
  MSTATE_RESOLVING,    /* 4 -...
```

[↑ Back to docs](multihandle_h_docs.md)

### `one`

```
  MSTATE_INIT,         /* 0 - start in this state */
  MSTATE_PENDING,      /* 1 - no connections, waiting for one */
  MSTATE_SETUP,        /* 2 - st...
```

[↑ Back to docs](multihandle_h_docs.md)

### `operation`

```
  MSTATE_RATELIMITING, /* 14 - wait because limit-rate exceeded */
  MSTATE_DONE,         /* 15 - post data transfer operation */
  MSTATE_COMPLETED, ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multihandle_h_docs.md)

### `order`

```
   * with the lifetime of the multi handle. The number of elements kept here
   * should be in the order of supported protocols (and sub-protocols lik...
```

[↑ Back to docs](multihandle_h_docs.md)

### `out`

```

/* This is the struct known as CURLM on the outside */
struct Curl_multi {
```

[↑ Back to docs](multihandle_h_docs.md)

### `outside`

```

/* This is the struct known as CURLM on the outside */
struct Curl_multi {
```

[↑ Back to docs](multihandle_h_docs.md)

### `own`

```

/* This is the struct known as CURLM on the outside */
struct Curl_multi {
```

[↑ Back to docs](multihandle_h_docs.md)


## P

### `PSL`

```

#ifdef USE_LIBPSL
  /* PSL cache. */
```

[↑ Back to docs](multihandle_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `PslCache`

```
  /* PSL cache. */
  struct PslCache psl;
#endif
```

[↑ Back to docs](multihandle_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multihandle_h_docs.md)

### `pending`

```

  struct Curl_llist pending; /* Curl_easys that are in the
                                MSTATE_PENDING state */
```

[↑ Back to docs](multihandle_h_docs.md)

### `per`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](multihandle_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](multihandle_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](multihandle_h_docs.md)

### `phase`

```
  MSTATE_PROTOCONNECTING, /* 8 - completing the protocol-specific connect
                             phase */
  MSTATE_DO,           /* 9 - start se...
```

[↑ Back to docs](multihandle_h_docs.md)

### `pipe`

```
#ifdef ENABLE_WAKEUP
  curl_socket_t wakeup_pair[2]; /* eventfd()/pipe()/socketpair() used for
                                   wakeup 0 is used for...
```

[↑ Back to docs](multihandle_h_docs.md)

### `pluralis`

```
  /* 'sockhash' is the lookup hash for socket descriptor => easy handles (note
     the pluralis form, there can be more than one easy handle waiting ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `pointer`

```

  /* callback function and user data pointer for the *socket() API */
  curl_socket_callback socket_cb;
```

[↑ Back to docs](multihandle_h_docs.md)

### `points`

```

  /* timetree points to the splay-tree of time nodes to figure out expire
     times of all currently set timers */
```

[↑ Back to docs](multihandle_h_docs.md)

### `post`

```
  MSTATE_RATELIMITING, /* 14 - wait because limit-rate exceeded */
  MSTATE_DONE,         /* 15 - post data transfer operation */
  MSTATE_COMPLETED, ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `previous`

```
  struct curltime timer_lastcall; /* the fixed time for the timeout for the
                                    previous callback */
#ifdef USE_WINSOC...
```

[↑ Back to docs](multihandle_h_docs.md)

### `procedure`

```
                          complete and/or proxy CONNECT to finalize */
  MSTATE_PROTOCONNECT, /* 7 - initiate protocol connect procedure */
  MSTATE_P...
```

[↑ Back to docs](multihandle_h_docs.md)

### `proto_hash`

```
  struct Curl_hash sockhash;
  /* `proto_hash` is a general key-value store for protocol implementations
   * with the lifetime of the multi handle. T...
```

[↑ Back to docs](multihandle_h_docs.md)

### `protocol`

```
                          complete and/or proxy CONNECT to finalize */
  MSTATE_PROTOCONNECT, /* 7 - initiate protocol connect procedure */
  MSTATE_P...
```

[↑ Back to docs](multihandle_h_docs.md)

### `protocols`

```
   * with the lifetime of the multi handle. The number of elements kept here
   * should be in the order of supported protocols (and sub-protocols lik...
```

[↑ Back to docs](multihandle_h_docs.md)

### `proxy`

```
  MSTATE_CONNECTING,   /* 5 - awaiting the TCP connect to finalize */
  MSTATE_TUNNELING,    /* 6 - awaiting HTTPS proxy SSL initialization to
       ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `psl`

```
#include "conncache.h"
#include "psl.h"
#include "socketpair.h"
```

[↑ Back to docs](multihandle_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multihandle_h_docs.md)

### `push`

```

  /* callback function and user data pointer for server push */
  curl_push_callback push_cb;
```

[↑ Back to docs](multihandle_h_docs.md)

### `push_cb`

```
  /* callback function and user data pointer for server push */
  curl_push_callback push_cb;
  void *push_userp;
```

[↑ Back to docs](multihandle_h_docs.md)

### `push_userp`

```
  curl_push_callback push_cb;
  void *push_userp;

```

[↑ Back to docs](multihandle_h_docs.md)


## R

### `rate`

```
  MSTATE_PERFORMING,   /* 13 - transfer data */
  MSTATE_RATELIMITING, /* 14 - wait because limit-rate exceeded */
  MSTATE_DONE,         /* 15 - post...
```

[↑ Back to docs](multihandle_h_docs.md)

### `reached`

```
  unsigned int num_alive; /* amount of easy handles that are added but have
                             not yet reached COMPLETE state */

```

[↑ Back to docs](multihandle_h_docs.md)

### `read`

```
  curl_socket_t wakeup_pair[2]; /* eventfd()/pipe()/socketpair() used for
                                   wakeup 0 is used for read, 1 is used
    ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multihandle_h_docs.md)

### `recheckstate`

```
  BIT(multiplexing);           /* multiplexing wanted */
  BIT(recheckstate);           /* see Curl_multi_connchanged */
  BIT(in_callback);          ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `request`

```
                             phase */
  MSTATE_DO,           /* 9 - start send off the request (part 1) */
  MSTATE_DOING,        /* 10 - sending off ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `resolve`

```
  MSTATE_SETUP,        /* 2 - start a new transfer */
  MSTATE_CONNECT,      /* 3 - resolve/connect has been sent off */
  MSTATE_RESOLVING,    /* 4 -...
```

[↑ Back to docs](multihandle_h_docs.md)

### `returned`

```
#endif
  BIT(dead); /* a callback returned error, everything needs to crash and
                burn */
```

[↑ Back to docs](multihandle_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](multihandle_h_docs.md)

### `SSL`

```
  MSTATE_CONNECTING,   /* 5 - awaiting the TCP connect to finalize */
  MSTATE_TUNNELING,    /* 6 - awaiting HTTPS proxy SSL initialization to
       ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `STREAMS`

```

/* value for MAXIMUM CONCURRENT STREAMS upper limit */
#define INITIAL_MAX_CONCURRENT_STREAMS ((1U << 31) - 1)
```

[↑ Back to docs](multihandle_h_docs.md)

### `Set`

```

/* we support N sockets per easy handle. Set the corresponding bit to what
   action we should wait for */
```

[↑ Back to docs](multihandle_h_docs.md)

### `Shared`

```

  /* Shared connection cache (bundles)*/
  struct conncache conn_cache;
```

[↑ Back to docs](multihandle_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](multihandle_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](multihandle_h_docs.md)

### `same`

```
     the pluralis form, there can be more than one easy handle waiting on the
     same actual socket) */
  struct Curl_hash sockhash;
```

[↑ Back to docs](multihandle_h_docs.md)

### `see`

```
   * Elements need to be added with their own destructor to be invoked when
   * the multi handle is cleaned up (see Curl_hash_add2()).*/
  struct Cur...
```

[↑ Back to docs](multihandle_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multihandle_h_docs.md)

### `send`

```
                             phase */
  MSTATE_DO,           /* 9 - start send off the request (part 1) */
  MSTATE_DOING,        /* 10 - sending off ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `sending`

```
  MSTATE_DO,           /* 9 - start send off the request (part 1) */
  MSTATE_DOING,        /* 10 - sending off the request (part 1) */
  MSTATE_DOING...
```

[↑ Back to docs](multihandle_h_docs.md)

### `sent`

```
  MSTATE_SETUP,        /* 2 - start a new transfer */
  MSTATE_CONNECT,      /* 3 - resolve/connect has been sent off */
  MSTATE_RESOLVING,    /* 4 -...
```

[↑ Back to docs](multihandle_h_docs.md)

### `server`

```

  /* callback function and user data pointer for server push */
  curl_push_callback push_cb;
```

[↑ Back to docs](multihandle_h_docs.md)

### `set`

```
  /* timetree points to the splay-tree of time nodes to figure out expire
     times of all currently set timers */
  struct Curl_tree *timetree;
```

[↑ Back to docs](multihandle_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multihandle_h_docs.md)

### `shutdown`

```
                                 of connections in total */
  long max_shutdown_connections; /* if >0, a fixed limit of the maximum number
           ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `simple`

```
struct Curl_multi {
  /* First a simple identifier to easier detect if a user mix up
     this multi handle with an easy handle. Set this to CURL_MULT...
```

[↑ Back to docs](multihandle_h_docs.md)

### `size_t`

```
  char *xfer_buf; /* the actual buffer */
  size_t xfer_buf_len;      /* the allocated length */
  /* buffer used for upload data, lazy initialized */
```

[↑ Back to docs](multihandle_h_docs.md)

### `socket`

```
#include "psl.h"
#include "socketpair.h"

```

[↑ Back to docs](multihandle_h_docs.md)

### `socket_cb`

```
  /* callback function and user data pointer for the *socket() API */
  curl_socket_callback socket_cb;
  void *socket_userp;
```

[↑ Back to docs](multihandle_h_docs.md)

### `socket_userp`

```
  curl_socket_callback socket_cb;
  void *socket_userp;

```

[↑ Back to docs](multihandle_h_docs.md)

### `socketpair`

```
#include "psl.h"
#include "socketpair.h"

```

[↑ Back to docs](multihandle_h_docs.md)

### `sockets`

```

/* we support N sockets per easy handle. Set the corresponding bit to what
   action we should wait for */
```

[↑ Back to docs](multihandle_h_docs.md)

### `sockhash`

```

  /* 'sockhash' is the lookup hash for socket descriptor => easy handles (note
     the pluralis form, there can be more than one easy handle waiting...
```

[↑ Back to docs](multihandle_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multihandle_h_docs.md)

### `specific`

```
  MSTATE_PROTOCONNECT, /* 7 - initiate protocol connect procedure */
  MSTATE_PROTOCONNECTING, /* 8 - completing the protocol-specific connect
       ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `splay`

```

  /* timetree points to the splay-tree of time nodes to figure out expire
     times of all currently set timers */
```

[↑ Back to docs](multihandle_h_docs.md)

### `ssl_seeded`

```
#ifdef USE_OPENSSL
  BIT(ssl_seeded);
#endif
```

[↑ Back to docs](multihandle_h_docs.md)

### `start`

```
typedef enum {
  MSTATE_INIT,         /* 0 - start in this state */
  MSTATE_PENDING,      /* 1 - no connections, waiting for one */
```

[↑ Back to docs](multihandle_h_docs.md)

### `state`

```

/* NOTE: if you add a state here, add the name to the statename[] array as
   well!
```

[↑ Back to docs](multihandle_h_docs.md)

### `statename`

```

/* NOTE: if you add a state here, add the name to the statename[] array as
   well!
```

[↑ Back to docs](multihandle_h_docs.md)

### `store`

```
  struct Curl_hash sockhash;
  /* `proto_hash` is a general key-value store for protocol implementations
   * with the lifetime of the multi handle. T...
```

[↑ Back to docs](multihandle_h_docs.md)

### `struct`

```

struct connectdata;

```

[↑ Back to docs](multihandle_h_docs.md)

### `sub`

```
   * with the lifetime of the multi handle. The number of elements kept here
   * should be in the order of supported protocols (and sub-protocols lik...
```

[↑ Back to docs](multihandle_h_docs.md)

### `support`

```

/* we support N sockets per easy handle. Set the corresponding bit to what
   action we should wait for */
```

[↑ Back to docs](multihandle_h_docs.md)

### `supported`

```
   * with the lifetime of the multi handle. The number of elements kept here
   * should be in the order of supported protocols (and sub-protocols lik...
```

[↑ Back to docs](multihandle_h_docs.md)


## T

### `TCP`

```
  MSTATE_RESOLVING,    /* 4 - awaiting the resolve to finalize */
  MSTATE_CONNECTING,   /* 5 - awaiting the TCP connect to finalize */
  MSTATE_TUNNE...
```

[↑ Back to docs](multihandle_h_docs.md)

### `TLS`

```
   * should be in the order of supported protocols (and sub-protocols like
   * TLS), *not* in the order of connections or current transfers!
   * Ele...
```

[↑ Back to docs](multihandle_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multihandle_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multihandle_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multihandle_h_docs.md)

### `than`

```
  /* 'sockhash' is the lookup hash for socket descriptor => easy handles (note
     the pluralis form, there can be more than one easy handle waiting ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `that`

```
  struct Curl_llist_element list;
  /* the 'CURLMsg' is the part that is visible to the external user */
  struct CURLMsg extmsg;
```

[↑ Back to docs](multihandle_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multihandle_h_docs.md)

### `their`

```
   * TLS), *not* in the order of connections or current transfers!
   * Elements need to be added with their own destructor to be invoked when
   * th...
```

[↑ Back to docs](multihandle_h_docs.md)

### `there`

```
  /* 'sockhash' is the lookup hash for socket descriptor => easy handles (note
     the pluralis form, there can be more than one easy handle waiting ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multihandle_h_docs.md)

### `time`

```

  /* timetree points to the splay-tree of time nodes to figure out expire
     times of all currently set timers */
```

[↑ Back to docs](multihandle_h_docs.md)

### `timeout`

```
  void *timer_userp;
  struct curltime timer_lastcall; /* the fixed time for the timeout for the
                                    previous callback...
```

[↑ Back to docs](multihandle_h_docs.md)

### `timer`

```
  /* timetree points to the splay-tree of time nodes to figure out expire
     times of all currently set timers */
  struct Curl_tree *timetree;
```

[↑ Back to docs](multihandle_h_docs.md)

### `timer_cb`

```
  /* timer callback and user data pointer for the *socket() API */
  curl_multi_timer_callback timer_cb;
  void *timer_userp;
```

[↑ Back to docs](multihandle_h_docs.md)

### `timer_lastcall`

```
  void *timer_userp;
  struct curltime timer_lastcall; /* the fixed time for the timeout for the
                                    previous callback...
```

[↑ Back to docs](multihandle_h_docs.md)

### `timer_userp`

```
  curl_multi_timer_callback timer_cb;
  void *timer_userp;
  struct curltime timer_lastcall; /* the fixed time for the timeout for the
```

[↑ Back to docs](multihandle_h_docs.md)

### `timers`

```
  /* timetree points to the splay-tree of time nodes to figure out expire
     times of all currently set timers */
  struct Curl_tree *timetree;
```

[↑ Back to docs](multihandle_h_docs.md)

### `times`

```
  /* timetree points to the splay-tree of time nodes to figure out expire
     times of all currently set timers */
  struct Curl_tree *timetree;
```

[↑ Back to docs](multihandle_h_docs.md)

### `timetree`

```

  /* timetree points to the splay-tree of time nodes to figure out expire
     times of all currently set timers */
```

[↑ Back to docs](multihandle_h_docs.md)

### `total`

```

  long max_total_connections; /* if >0, a fixed limit of the maximum number
                                 of connections in total */
```

[↑ Back to docs](multihandle_h_docs.md)

### `transfer`

```
  MSTATE_PENDING,      /* 1 - no connections, waiting for one */
  MSTATE_SETUP,        /* 2 - start a new transfer */
  MSTATE_CONNECT,      /* 3 - r...
```

[↑ Back to docs](multihandle_h_docs.md)

### `transfers`

```

  struct Curl_llist msglist; /* a list of messages from completed transfers */

```

[↑ Back to docs](multihandle_h_docs.md)

### `tree`

```

  /* timetree points to the splay-tree of time nodes to figure out expire
     times of all currently set timers */
```

[↑ Back to docs](multihandle_h_docs.md)

### `true`

```
  MSTATE_MSGSENT,      /* 17 - the operation complete message is sent */
  MSTATE_LAST          /* 18 - not a true state, never use this */
} CURLMsta...
```

[↑ Back to docs](multihandle_h_docs.md)

### `typedef`

```
*/
typedef enum {
  MSTATE_INIT,         /* 0 - start in this state */
```

[↑ Back to docs](multihandle_h_docs.md)


## U

### `USE_LIBPSL`

```

#ifdef USE_LIBPSL
  /* PSL cache. */
```

[↑ Back to docs](multihandle_h_docs.md)

### `USE_OPENSSL`

```
  BIT(in_callback);            /* true while executing a callback */
#ifdef USE_OPENSSL
  BIT(ssl_seeded);
```

[↑ Back to docs](multihandle_h_docs.md)

### `USE_WINSOCK`

```
                                    previous callback */
#ifdef USE_WINSOCK
  WSAEVENT wsa_event; /* winsock event used for waits */
```

[↑ Back to docs](multihandle_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](multihandle_h_docs.md)

### `unsigned`

```
     this multi handle with an easy handle. Set this to CURL_MULTI_HANDLE. */
  unsigned int magic;

```

[↑ Back to docs](multihandle_h_docs.md)

### `upload`

```
  size_t xfer_buf_len;      /* the allocated length */
  /* buffer used for upload data, lazy initialized */
  char *xfer_ulbuf; /* the actual buffer ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `upper`

```

/* value for MAXIMUM CONCURRENT STREAMS upper limit */
#define INITIAL_MAX_CONCURRENT_STREAMS ((1U << 31) - 1)
```

[↑ Back to docs](multihandle_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multihandle_h_docs.md)

### `used`

```

  /* buffer used for transfer data, lazy initialized */
  char *xfer_buf; /* the actual buffer */
```

[↑ Back to docs](multihandle_h_docs.md)

### `user`

```
  struct Curl_llist_element list;
  /* the 'CURLMsg' is the part that is visible to the external user */
  struct CURLMsg extmsg;
```

[↑ Back to docs](multihandle_h_docs.md)


## V

### `value`

```

/* value for MAXIMUM CONCURRENT STREAMS upper limit */
#define INITIAL_MAX_CONCURRENT_STREAMS ((1U << 31) - 1)
```

[↑ Back to docs](multihandle_h_docs.md)

### `visible`

```
  struct Curl_llist_element list;
  /* the 'CURLMsg' is the part that is visible to the external user */
  struct CURLMsg extmsg;
```

[↑ Back to docs](multihandle_h_docs.md)

### `void`

```
  curl_socket_callback socket_cb;
  void *socket_userp;

```

[↑ Back to docs](multihandle_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](multihandle_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](multihandle_h_docs.md)

### `WSAEVENT`

```
#ifdef USE_WINSOCK
  WSAEVENT wsa_event; /* winsock event used for waits */
#else
```

[↑ Back to docs](multihandle_h_docs.md)

### `wait`

```
  MSTATE_INIT,         /* 0 - start in this state */
  MSTATE_PENDING,      /* 1 - no connections, waiting for one */
  MSTATE_SETUP,        /* 2 - st...
```

[↑ Back to docs](multihandle_h_docs.md)

### `waiting`

```
  MSTATE_INIT,         /* 0 - start in this state */
  MSTATE_PENDING,      /* 1 - no connections, waiting for one */
  MSTATE_SETUP,        /* 2 - st...
```

[↑ Back to docs](multihandle_h_docs.md)

### `waits`

```
#ifdef USE_WINSOCK
  WSAEVENT wsa_event; /* winsock event used for waits */
#else
```

[↑ Back to docs](multihandle_h_docs.md)

### `wakeup`

```
#ifdef ENABLE_WAKEUP
  curl_socket_t wakeup_pair[2]; /* eventfd()/pipe()/socketpair() used for
                                   wakeup 0 is used for...
```

[↑ Back to docs](multihandle_h_docs.md)

### `wakeup_pair`

```
#ifdef ENABLE_WAKEUP
  curl_socket_t wakeup_pair[2]; /* eventfd()/pipe()/socketpair() used for
                                   wakeup 0 is used for...
```

[↑ Back to docs](multihandle_h_docs.md)

### `wanted`

```
  unsigned char ipv6_up;       /* IPV6_* defined */
  BIT(multiplexing);           /* multiplexing wanted */
  BIT(recheckstate);           /* see Cur...
```

[↑ Back to docs](multihandle_h_docs.md)

### `warned`

```
#ifdef DEBUGBUILD
  BIT(warned);                 /* true after user warned of DEBUGBUILD */
#endif
```

[↑ Back to docs](multihandle_h_docs.md)

### `well`

```
/* NOTE: if you add a state here, add the name to the statename[] array as
   well!
*/
```

[↑ Back to docs](multihandle_h_docs.md)

### `what`

```

/* we support N sockets per easy handle. Set the corresponding bit to what
   action we should wait for */
```

[↑ Back to docs](multihandle_h_docs.md)

### `when`

```
   * TLS), *not* in the order of connections or current transfers!
   * Elements need to be added with their own destructor to be invoked when
   * th...
```

[↑ Back to docs](multihandle_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multihandle_h_docs.md)

### `while`

```
  BIT(recheckstate);           /* see Curl_multi_connchanged */
  BIT(in_callback);            /* true while executing a callback */
#ifdef USE_OPENSS...
```

[↑ Back to docs](multihandle_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](multihandle_h_docs.md)

### `winsock`

```
#ifdef USE_WINSOCK
  WSAEVENT wsa_event; /* winsock event used for waits */
#else
```

[↑ Back to docs](multihandle_h_docs.md)

### `with`

```
  /* First a simple identifier to easier detect if a user mix up
     this multi handle with an easy handle. Set this to CURL_MULTI_HANDLE. */
  unsig...
```

[↑ Back to docs](multihandle_h_docs.md)

### `write`

```
                                   wakeup 0 is used for read, 1 is used
                                   for write */
#endif
```

[↑ Back to docs](multihandle_h_docs.md)

### `wsa_event`

```
#ifdef USE_WINSOCK
  WSAEVENT wsa_event; /* winsock event used for waits */
#else
```

[↑ Back to docs](multihandle_h_docs.md)


## X

### `xfer_buf`

```
  /* buffer used for transfer data, lazy initialized */
  char *xfer_buf; /* the actual buffer */
  size_t xfer_buf_len;      /* the allocated length ...
```

[↑ Back to docs](multihandle_h_docs.md)

### `xfer_buf_borrowed`

```
                burn */
  BIT(xfer_buf_borrowed);      /* xfer_buf is currently being borrowed */
  BIT(xfer_ulbuf_borrowed);    /* xfer_ulbuf is curr...
```

[↑ Back to docs](multihandle_h_docs.md)

### `xfer_buf_len`

```
  char *xfer_buf; /* the actual buffer */
  size_t xfer_buf_len;      /* the allocated length */
  /* buffer used for upload data, lazy initialized */
```

[↑ Back to docs](multihandle_h_docs.md)

### `xfer_ulbuf`

```
  /* buffer used for upload data, lazy initialized */
  char *xfer_ulbuf; /* the actual buffer */
  size_t xfer_ulbuf_len;      /* the allocated lengt...
```

[↑ Back to docs](multihandle_h_docs.md)

### `xfer_ulbuf_borrowed`

```
  BIT(xfer_buf_borrowed);      /* xfer_buf is currently being borrowed */
  BIT(xfer_ulbuf_borrowed);    /* xfer_ulbuf is currently being borrowed */
...
```

[↑ Back to docs](multihandle_h_docs.md)

### `xfer_ulbuf_len`

```
  char *xfer_ulbuf; /* the actual buffer */
  size_t xfer_ulbuf_len;      /* the allocated length */

```

[↑ Back to docs](multihandle_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multihandle_h_docs.md)

### `yet`

```
  unsigned int num_alive; /* amount of easy handles that are added but have
                             not yet reached COMPLETE state */

```

[↑ Back to docs](multihandle_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multihandle_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
