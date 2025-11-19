# Keywords Index: cfilters.h

**Source:** `third_party/curl/lib/cfilters.h`
**Total Keywords:** 500

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cfilters_h_docs.md)

### `Add`

```
/**
 * Add a filter instance to the `sockindex` filter chain at connection
 * `conn`. The filter must not already be attached. It is inserted at
```

[↑ Back to docs](cfilters_h_docs.md)

### `Adjust`

```
/**
 * Adjust the pollset for the filter chain startgin at `cf`.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `All`

```
 * The easy handle `data` is being detached (no longer served)
 * by connection `conn`. All filters are informed to release any resources
 * related t...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Attachment`

```
 * The easy handle `data` is being attached to `conn`. This does
 * not mean that data will actually do a transfer. Attachment is
 * also used for tem...
```

[↑ Back to docs](cfilters_h_docs.md)

### `able`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `abort`

```
 * "first fail" meaning that the first filter returning != CURLE_OK, will
 *              abort further event distribution and determine the result.
 ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `about`

```
 * @param cf     the filter to ask
 * @param data   the easy handle the pollset is about
 * @param ps     the pollset (inout) for the easy handle
```

[↑ Back to docs](cfilters_h_docs.md)

### `access`

```
 * `cf_call_data` is intended to be a member of the cfilter's `ctx` type.
 * A filter defines the macro `CF_CTX_CALL_DATA` to give access to that.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `actions`

```
/* Passing in an easy_pollset for monitoring of sockets, let
 * filters add or remove sockets actions (CURL_POLL_OUT, CURL_POLL_IN).
 * This may add a...
```

[↑ Back to docs](cfilters_h_docs.md)

### `active`

```
 * @param cf     the filter to ask
 * @param data   the easy handle currently active
 * @param phost  on return, points to the relevant, real hostname...
```

[↑ Back to docs](cfilters_h_docs.md)

### `actual`

```
 * `data->conn`. Copy at most `len` bytes into `buf`. Return the
 * actual number of bytes copied or a negative value on error.
 * The error code is p...
```

[↑ Back to docs](cfilters_h_docs.md)

### `actually`

```
 * The easy handle `data` is being attached to `conn`. This does
 * not mean that data will actually do a transfer. Attachment is
 * also used for tem...
```

[↑ Back to docs](cfilters_h_docs.md)

### `add`

```
/* Passing in an easy_pollset for monitoring of sockets, let
 * filters add or remove sockets actions (CURL_POLL_OUT, CURL_POLL_IN).
 * This may add a...
```

[↑ Back to docs](cfilters_h_docs.md)

### `add_flags`

```
                         struct easy_pollset *ps, curl_socket_t sock,
                         int add_flags, int remove_flags);

```

[↑ Back to docs](cfilters_h_docs.md)

### `added`

```
 * socket `sock`. If the socket is not already part of the poll set, it
 * will be added.
 * If the socket is present and all poll flags are cleared, ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `adjust`

```
 * Filter implementations need to call filters "below" *after* they have
 * made their adjustments. This allows lower filters to override "upper"
 * a...
```

[↑ Back to docs](cfilters_h_docs.md)

### `adjust_pollset`

```
 */
typedef void     Curl_cft_adjust_pollset(struct Curl_cfilter *cf,
                                          struct Curl_easy *data,
```

[↑ Back to docs](cfilters_h_docs.md)

### `adjustments`

```
 * Filter implementations need to call filters "below" *after* they have
 * made their adjustments. This allows lower filters to override "upper"
 * a...
```

[↑ Back to docs](cfilters_h_docs.md)

### `after`

```
 *
 * Filter implementations need to call filters "below" *after* they have
 * made their adjustments. This allows lower filters to override "upper"
```

[↑ Back to docs](cfilters_h_docs.md)

### `afterwards`

```
/**
 * Discard all cfilters starting with `*pcf` and clearing it afterwards.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `again`

```
 * Close the filter chain at `sockindex` for connection `data->conn`.
  * Filters remain in place and may be connected again afterwards.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `alive`

```

typedef bool     Curl_cft_conn_is_alive(struct Curl_cfilter *cf,
                                        struct Curl_easy *data,
```

[↑ Back to docs](cfilters_h_docs.md)

### `all`

```

/* Callback to destroy resources held by this filter instance.
 * Implementations MUST NOT chain calls to cf->next.
```

[↑ Back to docs](cfilters_h_docs.md)

### `allowing`

```
 * Types and macros used to keep the current easy handle in filter calls,
 * allowing for nested invocations. See #10336.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `allows`

```
 * Filter implementations need to call filters "below" *after* they have
 * made their adjustments. This allows lower filters to override "upper"
 * a...
```

[↑ Back to docs](cfilters_h_docs.md)

### `already`

```
 * Add a filter instance to the `sockindex` filter chain at connection
 * `conn`. The filter must not already be attached. It is inserted at
 * the st...
```

[↑ Back to docs](cfilters_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `always`

```
 * "ignored" meaning return values are ignored and the event is distributed
 *           to all filters in the chain. Overall result is always CURLE_O...
```

[↑ Back to docs](cfilters_h_docs.md)

### `amount`

```
                               const void *buf,        /* data to write */
                               size_t len,             /* amount to write *...
```

[↑ Back to docs](cfilters_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cfilters_h_docs.md)

### `any`

```
 * Type flags for connection filters. A filter can have none, one or
 * many of those. Use to evaluate state/capabilities of a filter chain.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cfilters_h_docs.md)

### `arg1`

```
 */
/*      data event                          arg1       arg2     return */
#define CF_CTRL_DATA_ATTACH           1  /* 0          NULL     ignored ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `arg2`

```
 */
/*      data event                          arg1       arg2     return */
#define CF_CTRL_DATA_ATTACH           1  /* 0          NULL     ignored ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `arguments`

```
/**
 * Events/controls for connection filters, their arguments and
 * return code handling. Filter callbacks are invoked "top down".
```

[↑ Back to docs](cfilters_h_docs.md)

### `ask`

```
 * is involved.
 * @param cf     the filter to ask
 * @param data   the easy handle currently active
```

[↑ Back to docs](cfilters_h_docs.md)

### `attached`

```
/**
 * Create a new filter instance, unattached to the filter chain.
 * Use Curl_conn_cf_add() to add it to the chain.
```

[↑ Back to docs](cfilters_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cfilters_h_docs.md)


## B

### `BIT`

```
  int sockindex;                 /* the index the filter is installed at */
  BIT(connected);                /* != 0 iff this filter is connected */
 ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Bring`

```
/**
 * Bring the filter chain at `sockindex` for connection `data->conn` into
 * connected state. Which will set `*done` to TRUE.
```

[↑ Back to docs](cfilters_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cfilters_h_docs.md)

### `been`

```
 * have a TCP connection. This turns TRUE before a possible SSL
 * handshake has been started/done.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `before`

```
 * Determine if we have reached the remote host on IP level, e.g.
 * have a TCP connection. This turns TRUE before a possible SSL
 * handshake has bee...
```

[↑ Back to docs](cfilters_h_docs.md)

### `being`

```
/**
 * The easy handle `data` is being attached to `conn`. This does
 * not mean that data will actually do a transfer. Attachment is
```

[↑ Back to docs](cfilters_h_docs.md)

### `belongs`

```
  void *ctx;                     /* filter type specific settings */
  struct connectdata *conn;      /* the connection this filter belongs to */
  in...
```

[↑ Back to docs](cfilters_h_docs.md)

### `below`

```
 *
 * Filter implementations need to call filters "below" *after* they have
 * made their adjustments. This allows lower filters to override "upper"
```

[↑ Back to docs](cfilters_h_docs.md)

### `beneath`

```
 * it still is in the filter chain below `cf`. If `discard`
 * is no longer found beneath `cf` return FALSE.
 * if `destroy_always` is TRUE, will call...
```

[↑ Back to docs](cfilters_h_docs.md)

### `blen`

```
CURLcode Curl_conn_send(struct Curl_easy *data, int sockindex,
                        const void *buf, size_t blen,
                        size_t *p...
```

[↑ Back to docs](cfilters_h_docs.md)

### `blocked`

```
 * Receive data on the connection, using FIRSTSOCKET/SECONDARYSOCKET.
 * Will return CURLE_AGAIN iff blocked on receiving.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `blocking`

```

/* Callback to close the connection filter gracefully, non-blocking.
 * Implementations MUST NOT chain calls to cf->next.
```

[↑ Back to docs](cfilters_h_docs.md)

### `bool`

```
                                   struct Curl_easy *data,
                                   bool *done);

```

[↑ Back to docs](cfilters_h_docs.md)

### `buf`

```
                               struct Curl_easy *data, /* transfer */
                               const void *buf,        /* data to write */
     ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `buffersize`

```
CURLcode Curl_conn_recv(struct Curl_easy *data, int sockindex,
                        char *buf, size_t buffersize,
                        ssize_t *...
```

[↑ Back to docs](cfilters_h_docs.md)

### `build`

```
 * Macro `CF_DATA_RESTORE` restores the old values from the local variable,
 * while checking that `depth` values are as expected (debug build), catch...
```

[↑ Back to docs](cfilters_h_docs.md)

### `bytes`

```
 *                   reflects the time until the socket connected. On UDP
 *                   this gives the time the first bytes from the server
 * ...
```

[↑ Back to docs](cfilters_h_docs.md)


## C

### `CF_CTRL_CONN_INFO_UPDATE`

```
/* update conn info at connection and data */
#define CF_CTRL_CONN_INFO_UPDATE (256+0) /* 0          NULL     ignored */
#define CF_CTRL_FORGET_SOCKET...
```

[↑ Back to docs](cfilters_h_docs.md)

### `CF_CTRL_DATA_ATTACH`

```
/*      data event                          arg1       arg2     return */
#define CF_CTRL_DATA_ATTACH           1  /* 0          NULL     ignored */
#...
```

[↑ Back to docs](cfilters_h_docs.md)

### `CF_CTRL_DATA_DETACH`

```
#define CF_CTRL_DATA_ATTACH           1  /* 0          NULL     ignored */
#define CF_CTRL_DATA_DETACH           2  /* 0          NULL     ignored */
...
```

[↑ Back to docs](cfilters_h_docs.md)

### `CF_CTRL_DATA_DONE`

```
#define CF_CTRL_DATA_PAUSE            6  /* on/off     NULL     first fail */
#define CF_CTRL_DATA_DONE             7  /* premature  NULL     ignored ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `CF_CTRL_DATA_DONE_SEND`

```
#define CF_CTRL_DATA_DONE             7  /* premature  NULL     ignored */
#define CF_CTRL_DATA_DONE_SEND        8  /* 0          NULL     ignored */
...
```

[↑ Back to docs](cfilters_h_docs.md)

### `CF_CTRL_DATA_IDLE`

```
#define CF_CTRL_DATA_SETUP            4  /* 0          NULL     first fail */
#define CF_CTRL_DATA_IDLE             5  /* 0          NULL     first fa...
```

[↑ Back to docs](cfilters_h_docs.md)

### `CF_CTRL_DATA_PAUSE`

```
#define CF_CTRL_DATA_IDLE             5  /* 0          NULL     first fail */
#define CF_CTRL_DATA_PAUSE            6  /* on/off     NULL     first fa...
```

[↑ Back to docs](cfilters_h_docs.md)

### `CF_CTRL_DATA_SETUP`

```
#define CF_CTRL_DATA_DETACH           2  /* 0          NULL     ignored */
#define CF_CTRL_DATA_SETUP            4  /* 0          NULL     first fail ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `CF_CTRL_FORGET_SOCKET`

```
#define CF_CTRL_CONN_INFO_UPDATE (256+0) /* 0          NULL     ignored */
#define CF_CTRL_FORGET_SOCKET    (256+1) /* 0          NULL     ignored */

```

[↑ Back to docs](cfilters_h_docs.md)

### `CF_CTX_CALL_DATA`

```
 * `cf_call_data` is intended to be a member of the cfilter's `ctx` type.
 * A filter defines the macro `CF_CTX_CALL_DATA` to give access to that.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `CF_DATA_CURRENT`

```
 *
 * Finally, macro `CF_DATA_CURRENT` gives the easy handle of the current
 * invocation.
```

[↑ Back to docs](cfilters_h_docs.md)

### `CF_DATA_RESTORE`

```
 *
 * Macro `CF_DATA_RESTORE` restores the old values from the local variable,
 * while checking that `depth` values are as expected (debug build), ca...
```

[↑ Back to docs](cfilters_h_docs.md)

### `CF_DATA_SAVE`

```
 * call with `data` ongoing.
 * Macro `CF_DATA_SAVE` preserves the current `cf_call_data` in a local
 * variable and sets the `data` given, incrementi...
```

[↑ Back to docs](cfilters_h_docs.md)

### `CF_QUERY_CONNECT_REPLY_MS`

```
#define CF_QUERY_MAX_CONCURRENT     1  /* number     -        */
#define CF_QUERY_CONNECT_REPLY_MS   2  /* number     -        */
#define CF_QUERY_SOC...
```

[↑ Back to docs](cfilters_h_docs.md)

### `CF_QUERY_MAX_CONCURRENT`

```
/*      query                             res1       res2     */
#define CF_QUERY_MAX_CONCURRENT     1  /* number     -        */
#define CF_QUERY_CON...
```

[↑ Back to docs](cfilters_h_docs.md)

### `CF_QUERY_SOCKET`

```
 *                   -1 if not determined yet.
 * - CF_QUERY_SOCKET: the socket used by the filter chain
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `CF_QUERY_STREAM_ERROR`

```
#define CF_QUERY_TIMER_APPCONNECT   5  /* -          struct curltime */
#define CF_QUERY_STREAM_ERROR       6  /* error code - */

```

[↑ Back to docs](cfilters_h_docs.md)

### `CF_QUERY_TIMER_APPCONNECT`

```
#define CF_QUERY_TIMER_CONNECT      4  /* -          struct curltime */
#define CF_QUERY_TIMER_APPCONNECT   5  /* -          struct curltime */
#defin...
```

[↑ Back to docs](cfilters_h_docs.md)

### `CF_QUERY_TIMER_CONNECT`

```
#define CF_QUERY_SOCKET             3  /* -          curl_socket_t */
#define CF_QUERY_TIMER_CONNECT      4  /* -          struct curltime */
#define ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `CF_TYPE_IP_CONNECT`

```
 *
 * CF_TYPE_IP_CONNECT: provides an IP connection or sth equivalent, like
 *                     a CONNECT tunnel, a UNIX domain socket, a QUIC
```

[↑ Back to docs](cfilters_h_docs.md)

### `CF_TYPE_MULTIPLEX`

```
 * CF_TYPE_SSL:        provide SSL/TLS
 * CF_TYPE_MULTIPLEX:  provides multiplexing of easy handles
 * CF_TYPE_PROXY       provides proxying
```

[↑ Back to docs](cfilters_h_docs.md)

### `CF_TYPE_PROXY`

```
 * CF_TYPE_MULTIPLEX:  provides multiplexing of easy handles
 * CF_TYPE_PROXY       provides proxying
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `CF_TYPE_SSL`

```
 *                     connection, etc.
 * CF_TYPE_SSL:        provide SSL/TLS
 * CF_TYPE_MULTIPLEX:  provides multiplexing of easy handles
```

[↑ Back to docs](cfilters_h_docs.md)

### `CONNECT`

```
 *                   default: 1 if no filter overrides.
 * - CONNECT_REPLY_MS: milliseconds until the first indication of a server
 *                 ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `CONNECT_REPLY_MS`

```
 *                   default: 1 if no filter overrides.
 * - CONNECT_REPLY_MS: milliseconds until the first indication of a server
 *                 ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cfilters_h_docs.md)

### `CURLE_AGAIN`

```
 * Receive data on the connection, using FIRSTSOCKET/SECONDARYSOCKET.
 * Will return CURLE_AGAIN iff blocked on receiving.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `CURLE_OK`

```
 * Return code handling:
 * "first fail" meaning that the first filter returning != CURLE_OK, will
 *              abort further event distribution an...
```

[↑ Back to docs](cfilters_h_docs.md)

### `CURL_CF_SSL_DEFAULT`

```

#define CURL_CF_SSL_DEFAULT  -1
#define CURL_CF_SSL_DISABLE  0
```

[↑ Back to docs](cfilters_h_docs.md)

### `CURL_CF_SSL_DISABLE`

```
#define CURL_CF_SSL_DEFAULT  -1
#define CURL_CF_SSL_DISABLE  0
#define CURL_CF_SSL_ENABLE   1
```

[↑ Back to docs](cfilters_h_docs.md)

### `CURL_CF_SSL_ENABLE`

```
#define CURL_CF_SSL_DISABLE  0
#define CURL_CF_SSL_ENABLE   1

```

[↑ Back to docs](cfilters_h_docs.md)

### `CURL_POLL_IN`

```
/* Passing in an easy_pollset for monitoring of sockets, let
 * filters add or remove sockets actions (CURL_POLL_OUT, CURL_POLL_IN).
 * This may add a...
```

[↑ Back to docs](cfilters_h_docs.md)

### `CURL_POLL_OUT`

```
/* Passing in an easy_pollset for monitoring of sockets, let
 * filters add or remove sockets actions (CURL_POLL_OUT, CURL_POLL_IN).
 * This may add a...
```

[↑ Back to docs](cfilters_h_docs.md)

### `CURL_SOCKET_BAD`

```
 * Get the socket used by the filter chain starting at `cf`.
 * Returns CURL_SOCKET_BAD if not available.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `CURLcode`

```
 */
typedef CURLcode Curl_cft_shutdown(struct Curl_cfilter *cf,
                                   struct Curl_easy *data,
```

[↑ Back to docs](cfilters_h_docs.md)

### `Callback`

```

/* Callback to destroy resources held by this filter instance.
 * Implementations MUST NOT chain calls to cf->next.
```

[↑ Back to docs](cfilters_h_docs.md)

### `Change`

```

/* Change the poll flags (CURL_POLL_IN/CURL_POLL_OUT) to the poll set for
 * socket `sock`. If the socket is not already part of the poll set, it
```

[↑ Back to docs](cfilters_h_docs.md)

### `Check`

```
/**
 * Check if the filter chain at `sockindex` for connection `conn` is
 * completely connected.
```

[↑ Back to docs](cfilters_h_docs.md)

### `Close`

```
/**
 * Close the filter chain at `sockindex` for connection `data->conn`.
  * Filters remain in place and may be connected again afterwards.
```

[↑ Back to docs](cfilters_h_docs.md)

### `Connection`

```
/**
 * Connection provides multiplexing of easy handles at `socketindex`.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `Copy`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `Create`

```
/**
 * Create a new filter instance, unattached to the filter chain.
 * Use Curl_conn_cf_add() to add it to the chain.
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cf_create`

```
 */
CURLcode Curl_cf_create(struct Curl_cfilter **pcf,
                        const struct Curl_cftype *cft,
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cf_def_adjust_pollset`

```
                              int *pport);
void     Curl_cf_def_adjust_pollset(struct Curl_cfilter *cf,
                                     struct Cu...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cf_def_close`

```
#ifdef UNITTESTS
void Curl_cf_def_close(struct Curl_cfilter *cf, struct Curl_easy *data);
#endif
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cf_def_cntrl`

```
                          char *buf, size_t len, CURLcode *err);
CURLcode Curl_cf_def_cntrl(struct Curl_cfilter *cf,
                                s...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cf_def_conn_is_alive`

```
                                int event, int arg1, void *arg2);
bool     Curl_cf_def_conn_is_alive(struct Curl_cfilter *cf,
                        ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cf_def_conn_keep_alive`

```
                                   bool *input_pending);
CURLcode Curl_cf_def_conn_keep_alive(struct Curl_cfilter *cf,
                               ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cf_def_data_pending`

```
                                     struct easy_pollset *ps);
bool     Curl_cf_def_data_pending(struct Curl_cfilter *cf,
                            ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cf_def_destroy_this`

```
/* Default implementations for the type functions, implementing nop. */
void Curl_cf_def_destroy_this(struct Curl_cfilter *cf,
                       ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cf_def_get_host`

```
 * the filter chain. */
void     Curl_cf_def_get_host(struct Curl_cfilter *cf, struct Curl_easy *data,
                              const char **phos...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cf_def_query`

```
                                     struct Curl_easy *data);
CURLcode Curl_cf_def_query(struct Curl_cfilter *cf,
                           struct Cu...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cf_def_recv`

```
                          const void *buf, size_t len, CURLcode *err);
ssize_t  Curl_cf_def_recv(struct Curl_cfilter *cf, struct Curl_easy *data,
    ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cf_def_send`

```
                                  const struct Curl_easy *data);
ssize_t  Curl_cf_def_send(struct Curl_cfilter *cf, struct Curl_easy *data,
          ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cf_def_shutdown`

```
                           int query, int *pres1, void *pres2);
CURLcode Curl_cf_def_shutdown(struct Curl_cfilter *cf,
                              s...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cf_recv`

```
 */
ssize_t Curl_cf_recv(struct Curl_easy *data, int sockindex, char *buf,
                     size_t len, CURLcode *code);
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cf_send`

```
 */
ssize_t Curl_cf_send(struct Curl_easy *data, int sockindex,
                     const void *buf, size_t len, CURLcode *code);
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cfilter`

```

struct Curl_cfilter;
struct Curl_easy;
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cft_adjust_pollset`

```
 */
typedef void     Curl_cft_adjust_pollset(struct Curl_cfilter *cf,
                                          struct Curl_easy *data,
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cft_close`

```
/* Callback to close the connection immediately. */
typedef void     Curl_cft_close(struct Curl_cfilter *cf,
                                struct Cu...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cft_cntrl`

```
 */
typedef CURLcode Curl_cft_cntrl(struct Curl_cfilter *cf,
                                struct Curl_easy *data,
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cft_conn_is_alive`

```

typedef bool     Curl_cft_conn_is_alive(struct Curl_cfilter *cf,
                                        struct Curl_easy *data,
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cft_conn_keep_alive`

```

typedef CURLcode Curl_cft_conn_keep_alive(struct Curl_cfilter *cf,
                                          struct Curl_easy *data);
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cft_connect`

```

typedef CURLcode Curl_cft_connect(struct Curl_cfilter *cf,
                                  struct Curl_easy *data,
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cft_data_pending`

```

typedef bool     Curl_cft_data_pending(struct Curl_cfilter *cf,
                                       const struct Curl_easy *data);
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cft_destroy_this`

```
 */
typedef void     Curl_cft_destroy_this(struct Curl_cfilter *cf,
                                       struct Curl_easy *data);
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cft_get_host`

```
 */
typedef void     Curl_cft_get_host(struct Curl_cfilter *cf,
                                  struct Curl_easy *data,
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cft_query`

```
/**
 * Queries to ask via a `Curl_cft_query *query` method on a cfilter chain.
 * - MAX_CONCURRENT: the maximum number of parallel transfers the filte...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cft_recv`

```

typedef ssize_t  Curl_cft_recv(struct Curl_cfilter *cf,
                               struct Curl_easy *data, /* transfer */
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cft_send`

```

typedef ssize_t  Curl_cft_send(struct Curl_cfilter *cf,
                               struct Curl_easy *data, /* transfer */
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cft_shutdown`

```
 */
typedef CURLcode Curl_cft_shutdown(struct Curl_cfilter *cf,
                                   struct Curl_easy *data,
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_cftype`

```
/* A connection filter type, e.g. specific implementation. */
struct Curl_cftype {
  const char *name;                       /* name of the filter typ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_adjust_pollset`

```
 */
void Curl_conn_adjust_pollset(struct Curl_easy *data,
                               struct easy_pollset *ps);
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_cf_add`

```
 * Create a new filter instance, unattached to the filter chain.
 * Use Curl_conn_cf_add() to add it to the chain.
 * @param pcf  on success holds the...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_cf_adjust_pollset`

```
 */
void Curl_conn_cf_adjust_pollset(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_cf_close`

```
                              bool blocking, bool *done);
void Curl_conn_cf_close(struct Curl_cfilter *cf, struct Curl_easy *data);
ssize_t Curl_conn_...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_cf_cntrl`

```
                          char *buf, size_t len, CURLcode *err);
CURLcode Curl_conn_cf_cntrl(struct Curl_cfilter *cf,
                            stru...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_cf_connect`

```

CURLcode Curl_conn_cf_connect(struct Curl_cfilter *cf,
                              struct Curl_easy *data,
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_cf_discard_all`

```
 */
void Curl_conn_cf_discard_all(struct Curl_easy *data,
                              struct connectdata *conn,
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_cf_discard_chain`

```
 */
void Curl_conn_cf_discard_chain(struct Curl_cfilter **pcf,
                                struct Curl_easy *data);
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_cf_discard_sub`

```
 */
bool Curl_conn_cf_discard_sub(struct Curl_cfilter *cf,
                              struct Curl_cfilter *discard,
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_cf_get_socket`

```
 */
curl_socket_t Curl_conn_cf_get_socket(struct Curl_cfilter *cf,
                                      struct Curl_easy *data);
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_cf_insert_after`

```
 */
void Curl_conn_cf_insert_after(struct Curl_cfilter *cf_at,
                               struct Curl_cfilter *cf_new);
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_cf_is_ssl`

```
 */
bool Curl_conn_cf_is_ssl(struct Curl_cfilter *cf);

```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_cf_poll`

```
 */
int Curl_conn_cf_poll(struct Curl_cfilter *cf,
                      struct Curl_easy *data,
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_cf_recv`

```
                          const void *buf, size_t len, CURLcode *err);
ssize_t Curl_conn_cf_recv(struct Curl_cfilter *cf, struct Curl_easy *data,
    ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_cf_send`

```
void Curl_conn_cf_close(struct Curl_cfilter *cf, struct Curl_easy *data);
ssize_t Curl_conn_cf_send(struct Curl_cfilter *cf, struct Curl_easy *data,
 ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_close`

```
 */
void Curl_conn_close(struct Curl_easy *data, int sockindex);

```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_connect`

```
 */
CURLcode Curl_conn_connect(struct Curl_easy *data, int sockindex,
                           bool blocking, bool *done);
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_data_pending`

```
 */
bool Curl_conn_data_pending(struct Curl_easy *data,
                            int sockindex);
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_ev_data_attach`

```
 */
void Curl_conn_ev_data_attach(struct connectdata *conn,
                              struct Curl_easy *data);
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_ev_data_detach`

```
 */
void Curl_conn_ev_data_detach(struct connectdata *conn,
                              struct Curl_easy *data);
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_ev_data_done`

```
 */
void Curl_conn_ev_data_done_send(struct Curl_easy *data);

```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_ev_data_done_send`

```
 */
void Curl_conn_ev_data_done_send(struct Curl_easy *data);

```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_ev_data_idle`

```
 */
CURLcode Curl_conn_ev_data_idle(struct Curl_easy *data);

```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_ev_data_pause`

```
 */
CURLcode Curl_conn_ev_data_pause(struct Curl_easy *data, bool do_pause);

```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_ev_data_setup`

```
 */
CURLcode Curl_conn_ev_data_setup(struct Curl_easy *data);

```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_ev_update_info`

```
 */
void Curl_conn_ev_update_info(struct Curl_easy *data,
                              struct connectdata *conn);
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_forget_socket`

```
 */
void Curl_conn_forget_socket(struct Curl_easy *data, int sockindex);

```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_get_host`

```
#endif
void Curl_conn_get_host(struct Curl_easy *data, int sockindex,
                        const char **phost, const char **pdisplay_host,
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_get_max_concurrent`

```
 */
size_t Curl_conn_get_max_concurrent(struct Curl_easy *data,
                                    struct connectdata *conn,
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_get_socket`

```
 */
curl_socket_t Curl_conn_get_socket(struct Curl_easy *data, int sockindex);

```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_get_stream_error`

```
 */
int Curl_conn_get_stream_error(struct Curl_easy *data,
                               struct connectdata *conn,
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_is_alive`

```
 */
bool Curl_conn_is_alive(struct Curl_easy *data, struct connectdata *conn,
                        bool *input_pending);
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_is_connected`

```
 */
bool Curl_conn_is_connected(struct connectdata *conn, int sockindex);

```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_is_ip_connected`

```
 */
bool Curl_conn_is_ip_connected(struct Curl_easy *data, int sockindex);

```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_is_multiplex`

```
 */
bool Curl_conn_is_multiplex(struct connectdata *conn, int sockindex);

```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_is_ssl`

```
 */
bool Curl_conn_is_ssl(struct connectdata *conn, int sockindex);

```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_keep_alive`

```
 */
CURLcode Curl_conn_keep_alive(struct Curl_easy *data,
                              struct connectdata *conn,
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_recv`

```
 * Get the index of the given socket in the connection's sockets.
 * Useful in calling `Curl_conn_send()/Curl_conn_recv()` with the
 * correct socket ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_send`

```
 * Get the index of the given socket in the connection's sockets.
 * Useful in calling `Curl_conn_send()/Curl_conn_recv()` with the
 * correct socket ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_shutdown`

```
 */
CURLcode Curl_conn_shutdown(struct Curl_easy *data, int sockindex, bool *done);

```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_conn_sockindex`

```
 */
int Curl_conn_sockindex(struct Curl_easy *data, curl_socket_t sockfd);

```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_dns_entry`

```
struct Curl_easy;
struct Curl_dns_entry;
struct connectdata;
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_easy`

```
struct Curl_cfilter;
struct Curl_easy;
struct Curl_dns_entry;
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_poll`

```
/**
 * Curl_poll() the filter chain at `cf` with timeout `timeout_ms`.
 * Returns 0 on timeout, negative on error or number of sockets
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_pollset_add_in`

```

#define Curl_pollset_add_in(data, ps, sock) \
          Curl_pollset_change((data), (ps), (sock), CURL_POLL_IN, 0)
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_pollset_add_inout`

```
          Curl_pollset_change((data), (ps), (sock), CURL_POLL_OUT, 0)
#define Curl_pollset_add_inout(data, ps, sock) \
          Curl_pollset_change((...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_pollset_add_out`

```
          Curl_pollset_change((data), (ps), (sock), CURL_POLL_IN, 0)
#define Curl_pollset_add_out(data, ps, sock) \
          Curl_pollset_change((dat...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_pollset_add_socks`

```

void Curl_pollset_add_socks(struct Curl_easy *data,
                            struct easy_pollset *ps,
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_pollset_change`

```
 */
void Curl_pollset_change(struct Curl_easy *data,
                         struct easy_pollset *ps, curl_socket_t sock,
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_pollset_check`

```
 */
void Curl_pollset_check(struct Curl_easy *data,
                        struct easy_pollset *ps, curl_socket_t sock,
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_pollset_reset`

```

void Curl_pollset_reset(struct Curl_easy *data,
                        struct easy_pollset *ps);
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_pollset_set`

```

void Curl_pollset_set(struct Curl_easy *data,
                      struct easy_pollset *ps, curl_socket_t sock,
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_pollset_set_in_only`

```
                               CURL_POLL_IN|CURL_POLL_OUT, 0)
#define Curl_pollset_set_in_only(data, ps, sock) \
          Curl_pollset_change((data),...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Curl_pollset_set_out_only`

```
                               CURL_POLL_IN, CURL_POLL_OUT)
#define Curl_pollset_set_out_only(data, ps, sock) \
          Curl_pollset_change((data), ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `call`

```
/* Callback to destroy resources held by this filter instance.
 * Implementations MUST NOT chain calls to cf->next.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `callbacks`

```
 * Events/controls for connection filters, their arguments and
 * return code handling. Filter callbacks are invoked "top down".
 * Return code handli...
```

[↑ Back to docs](cfilters_h_docs.md)

### `called`

```
 * connected state. Which will set `*done` to TRUE.
 * This can be called on an already connected chain with no side effects.
 * When not `blocking`, ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `calling`

```
 * Get the index of the given socket in the connection's sockets.
 * Useful in calling `Curl_conn_send()/Curl_conn_recv()` with the
 * correct socket ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `calls`

```
/* Callback to destroy resources held by this filter instance.
 * Implementations MUST NOT chain calls to cf->next.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `can`

```
/**
 * Type flags for connection filters. A filter can have none, one or
 * many of those. Use to evaluate state/capabilities of a filter chain.
```

[↑ Back to docs](cfilters_h_docs.md)

### `capabilities`

```
 * Type flags for connection filters. A filter can have none, one or
 * many of those. Use to evaluate state/capabilities of a filter chain.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `case`

```
 * filters add or remove sockets actions (CURL_POLL_OUT, CURL_POLL_IN).
 * This may add a socket or, in case no actions remain, remove
 * a socket fro...
```

[↑ Back to docs](cfilters_h_docs.md)

### `cases`

```
 * while checking that `depth` values are as expected (debug build), catching
 * cases where a "lower" RESTORE was not called.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `catching`

```
 * Macro `CF_DATA_RESTORE` restores the old values from the local variable,
 * while checking that `depth` values are as expected (debug build), catch...
```

[↑ Back to docs](cfilters_h_docs.md)

### `cf_at`

```
/**
 * Insert a filter (chain) after `cf_at`.
 * `cf_new` must not already be attached.
```

[↑ Back to docs](cfilters_h_docs.md)

### `cf_call_data`

```
 *
 * `cf_call_data` is intended to be a member of the cfilter's `ctx` type.
 * A filter defines the macro `CF_CTX_CALL_DATA` to give access to that.
```

[↑ Back to docs](cfilters_h_docs.md)

### `cf_new`

```
 * Insert a filter (chain) after `cf_at`.
 * `cf_new` must not already be attached.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `cfilter`

```

struct Curl_cfilter;
struct Curl_easy;
```

[↑ Back to docs](cfilters_h_docs.md)

### `cfilters`

```
/**
 * Discard all cfilters starting with `*pcf` and clearing it afterwards.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `cft`

```
 */
typedef void     Curl_cft_destroy_this(struct Curl_cfilter *cf,
                                       struct Curl_easy *data);
```

[↑ Back to docs](cfilters_h_docs.md)

### `chain`

```
/* Callback to destroy resources held by this filter instance.
 * Implementations MUST NOT chain calls to cf->next.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `change`

```
/* Return the hostname and port the connection goes to.
 * This may change with the connection state of filters when tunneling
 * is involved.
```

[↑ Back to docs](cfilters_h_docs.md)

### `char`

```
                                  struct Curl_easy *data,
                                  const char **phost,
                                  cons...
```

[↑ Back to docs](cfilters_h_docs.md)

### `checking`

```
 * Macro `CF_DATA_RESTORE` restores the old values from the local variable,
 * while checking that `depth` values are as expected (debug build), catch...
```

[↑ Back to docs](cfilters_h_docs.md)

### `cleared`

```
 * will be added.
 * If the socket is present and all poll flags are cleared, it will be removed.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `clearing`

```
/**
 * Discard all cfilters starting with `*pcf` and clearing it afterwards.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `close`

```

/* Callback to close the connection immediately. */
typedef void     Curl_cft_close(struct Curl_cfilter *cf,
```

[↑ Back to docs](cfilters_h_docs.md)

### `cntrl`

```
 */
typedef CURLcode Curl_cft_cntrl(struct Curl_cfilter *cf,
                                struct Curl_easy *data,
```

[↑ Back to docs](cfilters_h_docs.md)

### `code`

```
 */
typedef CURLcode Curl_cft_shutdown(struct Curl_cfilter *cf,
                                   struct Curl_easy *data,
```

[↑ Back to docs](cfilters_h_docs.md)

### `complete`

```
 * Check if the filter chain at `sockindex` for connection `conn` is
 * completely connected.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `completely`

```
 * Check if the filter chain at `sockindex` for connection `conn` is
 * completely connected.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `conn`

```
struct Curl_dns_entry;
struct connectdata;

```

[↑ Back to docs](cfilters_h_docs.md)

### `connect`

```
struct Curl_dns_entry;
struct connectdata;

```

[↑ Back to docs](cfilters_h_docs.md)

### `connectdata`

```
struct Curl_dns_entry;
struct connectdata;

```

[↑ Back to docs](cfilters_h_docs.md)

### `connected`

```
 * A filter without own restrictions/preferences should not modify
 * the pollset. Filters, whose filter "below" is not connected, should
 * also do n...
```

[↑ Back to docs](cfilters_h_docs.md)

### `connection`

```

/* Callback to close the connection immediately. */
typedef void     Curl_cft_close(struct Curl_cfilter *cf,
```

[↑ Back to docs](cfilters_h_docs.md)

### `const`

```
                                  struct Curl_easy *data,
                                  const char **phost,
                                  cons...
```

[↑ Back to docs](cfilters_h_docs.md)

### `contains`

```
 *               this is owned by the connection.
 * @param pport  on return, contains the port number
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `context`

```
 * @param cft   the filter type
 * @param ctx  the type specific context to use
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `control`

```
/**
 * Events/controls for connection filters, their arguments and
 * return code handling. Filter callbacks are invoked "top down".
```

[↑ Back to docs](cfilters_h_docs.md)

### `controls`

```
/**
 * Events/controls for connection filters, their arguments and
 * return code handling. Filter callbacks are invoked "top down".
```

[↑ Back to docs](cfilters_h_docs.md)

### `copied`

```
 * `data->conn`. Copy at most `len` bytes into `buf`. Return the
 * actual number of bytes copied or a negative value on error.
 * The error code is p...
```

[↑ Back to docs](cfilters_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cfilters_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `correct`

```
 * Useful in calling `Curl_conn_send()/Curl_conn_recv()` with the
 * correct socket index.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `counter`

```
 * Macro `CF_DATA_SAVE` preserves the current `cf_call_data` in a local
 * variable and sets the `data` given, incrementing the `depth` counter.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `created`

```
 * Use Curl_conn_cf_add() to add it to the chain.
 * @param pcf  on success holds the created instance
 * @param cft   the filter type
```

[↑ Back to docs](cfilters_h_docs.md)

### `ctx`

```
  struct Curl_cfilter *next;     /* next filter in chain */
  void *ctx;                     /* filter type specific settings */
  struct connectdata ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `curl_socket_t`

```
#define CF_QUERY_CONNECT_REPLY_MS   2  /* number     -        */
#define CF_QUERY_SOCKET             3  /* -          curl_socket_t */
#define CF_QUER...
```

[↑ Back to docs](cfilters_h_docs.md)

### `curltime`

```
#define CF_QUERY_SOCKET             3  /* -          curl_socket_t */
#define CF_QUERY_TIMER_CONNECT      4  /* -          struct curltime */
#define ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `current`

```
 * @param cf     the filter to ask
 * @param data   the easy handle currently active
 * @param phost  on return, points to the relevant, real hostname...
```

[↑ Back to docs](cfilters_h_docs.md)

### `currently`

```
 * @param cf     the filter to ask
 * @param data   the easy handle currently active
 * @param phost  on return, points to the relevant, real hostname...
```

[↑ Back to docs](cfilters_h_docs.md)


## D

### `DEBUGASSERT`

```
    (save) = CF_CTX_CALL_DATA(cf); \
    DEBUGASSERT((save).data == NULL || (save).depth > 0); \
    CF_CTX_CALL_DATA(cf).depth++;  \
```

[↑ Back to docs](cfilters_h_docs.md)

### `DEBUGBUILD`

```
  struct Curl_easy *data;
#ifdef DEBUGBUILD
  int depth;
```

[↑ Back to docs](cfilters_h_docs.md)

### `DEFAULT_SHUTDOWN_TIMEOUT_MS`

```
 * Shutdown the connection at `sockindex` non-blocking, using timeout
 * from `data->set.shutdowntimeout`, default DEFAULT_SHUTDOWN_TIMEOUT_MS.
 * Wil...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `Default`

```

/* Default implementations for the type functions, implementing nop. */
void Curl_cf_def_destroy_this(struct Curl_cfilter *cf,
```

[↑ Back to docs](cfilters_h_docs.md)

### `Determine`

```
/**
 * Determine if the connection filter chain is using SSL to the remote host
 * (or will be once connected).
```

[↑ Back to docs](cfilters_h_docs.md)

### `Discard`

```
/**
 * Discard, e.g. remove and destroy `discard` iff
 * it still is in the filter chain below `cf`. If `discard`
```

[↑ Back to docs](cfilters_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `data`

```
struct Curl_dns_entry;
struct connectdata;

```

[↑ Back to docs](cfilters_h_docs.md)

### `dead`

```
  Curl_cft_cntrl *cntrl;                  /* events/control */
  Curl_cft_conn_is_alive *is_alive;       /* FALSE if conn is dead, Jim! */
  Curl_cft_...
```

[↑ Back to docs](cfilters_h_docs.md)

### `debug`

```
 * Macro `CF_DATA_RESTORE` restores the old values from the local variable,
 * while checking that `depth` values are as expected (debug build), catch...
```

[↑ Back to docs](cfilters_h_docs.md)

### `deems`

```
/**
 * Check if FIRSTSOCKET's cfilter chain deems connection alive.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `default`

```
 *                   chain expects to handle at the same time.
 *                   default: 1 if no filter overrides.
 * - CONNECT_REPLY_MS: millisec...
```

[↑ Back to docs](cfilters_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_CFILTERS_H
#define HEADER_CURL_CFILTERS_H
/***************************************************************************
```

[↑ Back to docs](cfilters_h_docs.md)

### `defines`

```
 * `cf_call_data` is intended to be a member of the cfilter's `ctx` type.
 * A filter defines the macro `CF_CTX_CALL_DATA` to give access to that.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `depth`

```
 * Macro `CF_DATA_SAVE` preserves the current `cf_call_data` in a local
 * variable and sets the `data` given, incrementing the `depth` counter.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cfilters_h_docs.md)

### `destroy`

```

/* Callback to destroy resources held by this filter instance.
 * Implementations MUST NOT chain calls to cf->next.
```

[↑ Back to docs](cfilters_h_docs.md)

### `destroy_always`

```
 * is no longer found beneath `cf` return FALSE.
 * if `destroy_always` is TRUE, will call `discard`s destroy
 * function and free it even if not foun...
```

[↑ Back to docs](cfilters_h_docs.md)

### `detached`

```
/**
 * The easy handle `data` is being detached (no longer served)
 * by connection `conn`. All filters are informed to release any resources
```

[↑ Back to docs](cfilters_h_docs.md)

### `determine`

```
 * "first fail" meaning that the first filter returning != CURLE_OK, will
 *              abort further event distribution and determine the result.
 ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `determined`

```
 *                   were received.
 *                   -1 if not determined yet.
 * - CF_QUERY_SOCKET: the socket used by the filter chain
```

[↑ Back to docs](cfilters_h_docs.md)

### `disallow`

```
 * actions. If a "lower" filter is unable to write, it needs to be able
 * to disallow POLL_OUT.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `discard`

```
/**
 * Discard, e.g. remove and destroy `discard` iff
 * it still is in the filter chain below `cf`. If `discard`
```

[↑ Back to docs](cfilters_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cfilters_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cfilters_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cfilters_h_docs.md)

### `do_close`

```
  Curl_cft_connect *do_connect;           /* establish connection */
  Curl_cft_close *do_close;               /* close conn */
  Curl_cft_shutdown *d...
```

[↑ Back to docs](cfilters_h_docs.md)

### `do_connect`

```
  Curl_cft_destroy_this *destroy;         /* destroy resources of this cf */
  Curl_cft_connect *do_connect;           /* establish connection */
  Cu...
```

[↑ Back to docs](cfilters_h_docs.md)

### `do_in`

```
                      struct easy_pollset *ps, curl_socket_t sock,
                      bool do_in, bool do_out);

```

[↑ Back to docs](cfilters_h_docs.md)

### `do_out`

```
                      struct easy_pollset *ps, curl_socket_t sock,
                      bool do_in, bool do_out);

```

[↑ Back to docs](cfilters_h_docs.md)

### `do_pause`

```
 */
CURLcode Curl_conn_ev_data_pause(struct Curl_easy *data, bool do_pause);

```

[↑ Back to docs](cfilters_h_docs.md)

### `do_recv`

```
  Curl_cft_send *do_send;                 /* send data */
  Curl_cft_recv *do_recv;                 /* receive data */
  Curl_cft_cntrl *cntrl;       ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `do_send`

```
  Curl_cft_data_pending *has_data_pending;/* conn has data pending */
  Curl_cft_send *do_send;                 /* send data */
  Curl_cft_recv *do_re...
```

[↑ Back to docs](cfilters_h_docs.md)

### `do_shutdown`

```
  Curl_cft_close *do_close;               /* close conn */
  Curl_cft_shutdown *do_shutdown;         /* shutdown conn */
  Curl_cft_get_host *get_host...
```

[↑ Back to docs](cfilters_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `does`

```
/**
 * The easy handle `data` is being attached to `conn`. This does
 * not mean that data will actually do a transfer. Attachment is
```

[↑ Back to docs](cfilters_h_docs.md)

### `domain`

```
 * CF_TYPE_IP_CONNECT: provides an IP connection or sth equivalent, like
 *                     a CONNECT tunnel, a UNIX domain socket, a QUIC
 *     ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `done`

```
                                   struct Curl_easy *data,
                                   bool *done);

```

[↑ Back to docs](cfilters_h_docs.md)

### `down`

```
 */
typedef CURLcode Curl_cft_shutdown(struct Curl_cfilter *cf,
                                   struct Curl_easy *data,
```

[↑ Back to docs](cfilters_h_docs.md)


## E

### `Events`

```
/**
 * Events/controls for connection filters, their arguments and
 * return code handling. Filter callbacks are invoked "top down".
```

[↑ Back to docs](cfilters_h_docs.md)

### `Examples`

```
 *
 * Examples: a TLS handshake, while ongoing, might remove POLL_IN when it
 * needs to write, or vice versa. An HTTP/2 filter might remove POLL_OUT ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `easy`

```
struct Curl_cfilter;
struct Curl_easy;
struct Curl_dns_entry;
```

[↑ Back to docs](cfilters_h_docs.md)

### `easy_pollset`

```

struct easy_pollset;

```

[↑ Back to docs](cfilters_h_docs.md)

### `effects`

```
 * connected state. Which will set `*done` to TRUE.
 * This can be called on an already connected chain with no side effects.
 * When not `blocking`, ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `else`

```

#else /* DEBUGBUILD */

```

[↑ Back to docs](cfilters_h_docs.md)

### `endif`

```
void Curl_cf_def_close(struct Curl_cfilter *cf, struct Curl_easy *data);
#endif
void Curl_conn_get_host(struct Curl_easy *data, int sockindex,
```

[↑ Back to docs](cfilters_h_docs.md)

### `equivalent`

```
 *
 * CF_TYPE_IP_CONNECT: provides an IP connection or sth equivalent, like
 *                     a CONNECT tunnel, a UNIX domain socket, a QUIC
```

[↑ Back to docs](cfilters_h_docs.md)

### `err`

```
 * Filter implementations need to call filters "below" *after* they have
 * made their adjustments. This allows lower filters to override "upper"
 * a...
```

[↑ Back to docs](cfilters_h_docs.md)

### `error`

```
                               size_t len,             /* amount to write */
                               CURLcode *err);         /* error to return...
```

[↑ Back to docs](cfilters_h_docs.md)

### `establish`

```
  Curl_cft_destroy_this *destroy;         /* destroy resources of this cf */
  Curl_cft_connect *do_connect;           /* establish connection */
  Cu...
```

[↑ Back to docs](cfilters_h_docs.md)

### `etc`

```
 *                     a CONNECT tunnel, a UNIX domain socket, a QUIC
 *                     connection, etc.
 * CF_TYPE_SSL:        provide SSL/TLS
```

[↑ Back to docs](cfilters_h_docs.md)

### `evaluate`

```
 * Type flags for connection filters. A filter can have none, one or
 * many of those. Use to evaluate state/capabilities of a filter chain.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `even`

```
 * "first fail" meaning that the first filter returning != CURLE_OK, will
 *              abort further event distribution and determine the result.
 ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `event`

```
 * "first fail" meaning that the first filter returning != CURLE_OK, will
 *              abort further event distribution and determine the result.
 ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `events`

```
  Curl_cft_recv *do_recv;                 /* receive data */
  Curl_cft_cntrl *cntrl;                  /* events/control */
  Curl_cft_conn_is_alive *...
```

[↑ Back to docs](cfilters_h_docs.md)

### `eventually`

```
 * Notify connection filters that the transfer represented by `data`
 * is finished - eventually premature, e.g. before being complete.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `everything`

```
 * Notify connection filters that the transfer represented by `data`
 * is done with sending data (e.g. has uploaded everything).
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `exhausted`

```
 * needs to write, or vice versa. An HTTP/2 filter might remove POLL_OUT when
 * a stream window is exhausted and a WINDOW_UPDATE needs to be received...
```

[↑ Back to docs](cfilters_h_docs.md)

### `expected`

```
 * Macro `CF_DATA_RESTORE` restores the old values from the local variable,
 * while checking that `depth` values are as expected (debug build), catch...
```

[↑ Back to docs](cfilters_h_docs.md)

### `expects`

```
 * - MAX_CONCURRENT: the maximum number of parallel transfers the filter
 *                   chain expects to handle at the same time.
 *            ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cfilters_h_docs.md)


## F

### `FALSE`

```
  Curl_cft_cntrl *cntrl;                  /* events/control */
  Curl_cft_conn_is_alive *is_alive;       /* FALSE if conn is dead, Jim! */
  Curl_cft_...
```

[↑ Back to docs](cfilters_h_docs.md)

### `FIRSTSOCKET`

```
/**
 * Check if FIRSTSOCKET's cfilter chain deems connection alive.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `Filter`

```
 *
 * Filter implementations need to call filters "below" *after* they have
 * made their adjustments. This allows lower filters to override "upper"
```

[↑ Back to docs](cfilters_h_docs.md)

### `Filters`

```
 * A filter without own restrictions/preferences should not modify
 * the pollset. Filters, whose filter "below" is not connected, should
 * also do n...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Finally`

```
 *
 * Finally, macro `CF_DATA_CURRENT` gives the easy handle of the current
 * invocation.
```

[↑ Back to docs](cfilters_h_docs.md)

### `For`

```
 * - CONNECT_REPLY_MS: milliseconds until the first indication of a server
 *                   response was received on a connect. For TCP, this
 *  ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `fail`

```
 * Return code handling:
 * "first fail" meaning that the first filter returning != CURLE_OK, will
 *              abort further event distribution an...
```

[↑ Back to docs](cfilters_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cfilters_h_docs.md)

### `filter`

```

struct Curl_cfilter;
struct Curl_easy;
```

[↑ Back to docs](cfilters_h_docs.md)

### `filters`

```
/* Return the hostname and port the connection goes to.
 * This may change with the connection state of filters when tunneling
 * is involved.
```

[↑ Back to docs](cfilters_h_docs.md)

### `finished`

```
 * from `data->set.shutdowntimeout`, default DEFAULT_SHUTDOWN_TIMEOUT_MS.
 * Will return CURLE_OK and *done == FALSE if not finished.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `first`

```
 * needs to write, or vice versa. An HTTP/2 filter might remove POLL_OUT when
 * a stream window is exhausted and a WINDOW_UPDATE needs to be received...
```

[↑ Back to docs](cfilters_h_docs.md)

### `flags`

```
/**
 * Type flags for connection filters. A filter can have none, one or
 * many of those. Use to evaluate state/capabilities of a filter chain.
```

[↑ Back to docs](cfilters_h_docs.md)

### `for`

```

/* Passing in an easy_pollset for monitoring of sockets, let
 * filters add or remove sockets actions (CURL_POLL_OUT, CURL_POLL_IN).
```

[↑ Back to docs](cfilters_h_docs.md)

### `forget`

```
/**
 * Tell filters to forget about the socket at sockindex.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `found`

```
 * it still is in the filter chain below `cf`. If `discard`
 * is no longer found beneath `cf` return FALSE.
 * if `destroy_always` is TRUE, will call...
```

[↑ Back to docs](cfilters_h_docs.md)

### `free`

```
 * if `destroy_always` is TRUE, will call `discard`s destroy
 * function and free it even if not found in the subchain.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `from`

```
 * This may add a socket or, in case no actions remain, remove
 * a socket from the set.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `function`

```

/* Default implementations for the type functions, implementing nop. */
void Curl_cf_def_destroy_this(struct Curl_cfilter *cf,
```

[↑ Back to docs](cfilters_h_docs.md)

### `functions`

```

/* Default implementations for the type functions, implementing nop. */
void Curl_cf_def_destroy_this(struct Curl_cfilter *cf,
```

[↑ Back to docs](cfilters_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `further`

```
 * "first fail" meaning that the first filter returning != CURLE_OK, will
 *              abort further event distribution and determine the result.
 ...
```

[↑ Back to docs](cfilters_h_docs.md)


## G

### `Get`

```
/**
 * Get the socket used by the filter chain starting at `cf`.
 * Returns CURL_SOCKET_BAD if not available.
```

[↑ Back to docs](cfilters_h_docs.md)

### `get_host`

```
 */
typedef void     Curl_cft_get_host(struct Curl_cfilter *cf,
                                  struct Curl_easy *data,
```

[↑ Back to docs](cfilters_h_docs.md)

### `get_socks_cb`

```
                            struct easy_pollset *ps,
                            int (*get_socks_cb)(struct Curl_easy *data,
                         ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `give`

```
 *                   reflects the time until the socket connected. On UDP
 *                   this gives the time the first bytes from the server
 * ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `given`

```
/**
 * Get the index of the given socket in the connection's sockets.
 * Useful in calling `Curl_conn_send()/Curl_conn_recv()` with the
```

[↑ Back to docs](cfilters_h_docs.md)

### `gives`

```
 *                   reflects the time until the socket connected. On UDP
 *                   this gives the time the first bytes from the server
 * ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `goes`

```

/* Return the hostname and port the connection goes to.
 * This may change with the connection state of filters when tunneling
```

[↑ Back to docs](cfilters_h_docs.md)

### `good`

```
/**
 * Notify connection filters that now would be a good time to
 * perform any idle, e.g. time related, actions.
```

[↑ Back to docs](cfilters_h_docs.md)

### `gracefully`

```

/* Callback to close the connection filter gracefully, non-blocking.
 * Implementations MUST NOT chain calls to cf->next.
```

[↑ Back to docs](cfilters_h_docs.md)


## H

### `HEADER_CURL_CFILTERS_H`

```
#ifndef HEADER_CURL_CFILTERS_H
#define HEADER_CURL_CFILTERS_H
```

[↑ Back to docs](cfilters_h_docs.md)

### `HTTP`

```
 * Examples: a TLS handshake, while ongoing, might remove POLL_IN when it
 * needs to write, or vice versa. An HTTP/2 filter might remove POLL_OUT whe...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Handle`

```
/**
 * Handle event/control for the filter.
 * Implementations MUST NOT chain calls to cf->next.
```

[↑ Back to docs](cfilters_h_docs.md)

### `handle`

```
 * @param cf     the filter to ask
 * @param data   the easy handle currently active
 * @param phost  on return, points to the relevant, real hostname...
```

[↑ Back to docs](cfilters_h_docs.md)

### `handles`

```
 * CF_TYPE_SSL:        provide SSL/TLS
 * CF_TYPE_MULTIPLEX:  provides multiplexing of easy handles
 * CF_TYPE_PROXY       provides proxying
```

[↑ Back to docs](cfilters_h_docs.md)

### `handling`

```
 * Events/controls for connection filters, their arguments and
 * return code handling. Filter callbacks are invoked "top down".
 * Return code handli...
```

[↑ Back to docs](cfilters_h_docs.md)

### `handshake`

```
 *
 * Examples: a TLS handshake, while ongoing, might remove POLL_IN when it
 * needs to write, or vice versa. An HTTP/2 filter might remove POLL_OUT ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `has`

```
  Curl_cft_adjust_pollset *adjust_pollset; /* adjust transfer poll set */
  Curl_cft_data_pending *has_data_pending;/* conn has data pending */
  Curl...
```

[↑ Back to docs](cfilters_h_docs.md)

### `has_data_pending`

```
  Curl_cft_adjust_pollset *adjust_pollset; /* adjust transfer poll set */
  Curl_cft_data_pending *has_data_pending;/* conn has data pending */
  Curl...
```

[↑ Back to docs](cfilters_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cfilters_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `held`

```

/* Callback to destroy resources held by this filter instance.
 * Implementations MUST NOT chain calls to cf->next.
```

[↑ Back to docs](cfilters_h_docs.md)

### `here`

```
                               struct Curl_easy *data, /* transfer */
                               char *buf,              /* store data here */
   ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `holds`

```
 * Use Curl_conn_cf_add() to add it to the chain.
 * @param pcf  on success holds the created instance
 * @param cft   the filter type
```

[↑ Back to docs](cfilters_h_docs.md)

### `host`

```

/* Return the hostname and port the connection goes to.
 * This may change with the connection state of filters when tunneling
```

[↑ Back to docs](cfilters_h_docs.md)

### `hostname`

```

/* Return the hostname and port the connection goes to.
 * This may change with the connection state of filters when tunneling
```

[↑ Back to docs](cfilters_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cfilters_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `Implementations`

```
/* Callback to destroy resources held by this filter instance.
 * Implementations MUST NOT chain calls to cf->next.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `Inform`

```
/**
 * Inform connection filters to update their info in `conn`.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `Insert`

```
/**
 * Insert a filter (chain) after `cf_at`.
 * `cf_new` must not already be attached.
```

[↑ Back to docs](cfilters_h_docs.md)

### `idle`

```
 * Notify connection filters that now would be a good time to
 * perform any idle, e.g. time related, actions.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `ifdef`

```

#ifdef UNITTESTS
void Curl_cf_def_close(struct Curl_cfilter *cf, struct Curl_easy *data);
```

[↑ Back to docs](cfilters_h_docs.md)

### `iff`

```

#include "timediff.h"

```

[↑ Back to docs](cfilters_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_CFILTERS_H
#define HEADER_CURL_CFILTERS_H
```

[↑ Back to docs](cfilters_h_docs.md)

### `ignorant`

```
/**
 * Query the cfilter for properties. Filters ignorant of a query will
 * pass it "down" the filter chain.
```

[↑ Back to docs](cfilters_h_docs.md)

### `ignore_result`

```
                            struct Curl_easy *data,
                            bool ignore_result,
                            int event, int arg1, v...
```

[↑ Back to docs](cfilters_h_docs.md)

### `ignored`

```
 *              abort further event distribution and determine the result.
 * "ignored" meaning return values are ignored and the event is distributed...
```

[↑ Back to docs](cfilters_h_docs.md)

### `immediately`

```

/* Callback to close the connection immediately. */
typedef void     Curl_cft_close(struct Curl_cfilter *cf,
```

[↑ Back to docs](cfilters_h_docs.md)

### `implementation`

```
 *
 * Filter implementations need to call filters "below" *after* they have
 * made their adjustments. This allows lower filters to override "upper"
```

[↑ Back to docs](cfilters_h_docs.md)

### `implementations`

```
 *
 * Filter implementations need to call filters "below" *after* they have
 * made their adjustments. This allows lower filters to override "upper"
```

[↑ Back to docs](cfilters_h_docs.md)

### `implementing`

```

/* Default implementations for the type functions, implementing nop. */
void Curl_cf_def_destroy_this(struct Curl_cfilter *cf,
```

[↑ Back to docs](cfilters_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `include`

```

#include "timediff.h"

```

[↑ Back to docs](cfilters_h_docs.md)

### `incrementing`

```
 * Macro `CF_DATA_SAVE` preserves the current `cf_call_data` in a local
 * variable and sets the `data` given, incrementing the `depth` counter.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `index`

```
  struct connectdata *conn;      /* the connection this filter belongs to */
  int sockindex;                 /* the index the filter is installed at ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `indicates`

```
 *
 * With all values 0, the default, this indicates that there is no cfilter
 * call with `data` ongoing.
```

[↑ Back to docs](cfilters_h_docs.md)

### `indication`

```
 *                   default: 1 if no filter overrides.
 * - CONNECT_REPLY_MS: milliseconds until the first indication of a server
 *                 ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `individual`

```
 * When not `blocking`, calls may return without error and `*done != TRUE`,
 * while the individual filters negotiated the connection.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `info`

```
#define CF_CTRL_DATA_DONE_SEND        8  /* 0          NULL     ignored */
/* update conn info at connection and data */
#define CF_CTRL_CONN_INFO_UPD...
```

[↑ Back to docs](cfilters_h_docs.md)

### `informed`

```
 * The easy handle `data` is being detached (no longer served)
 * by connection `conn`. All filters are informed to release any resources
 * related t...
```

[↑ Back to docs](cfilters_h_docs.md)

### `inout`

```
 * @param data   the easy handle the pollset is about
 * @param ps     the pollset (inout) for the easy handle
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `input_pending`

```
                                        struct Curl_easy *data,
                                        bool *input_pending);

```

[↑ Back to docs](cfilters_h_docs.md)

### `inserted`

```
 * Add a filter instance to the `sockindex` filter chain at connection
 * `conn`. The filter must not already be attached. It is inserted at
 * the st...
```

[↑ Back to docs](cfilters_h_docs.md)

### `installed`

```
  struct connectdata *conn;      /* the connection this filter belongs to */
  int sockindex;                 /* the index the filter is installed at ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `instance`

```

/* Callback to destroy resources held by this filter instance.
 * Implementations MUST NOT chain calls to cf->next.
```

[↑ Back to docs](cfilters_h_docs.md)

### `instead`

```
 * a stream window is exhausted and a WINDOW_UPDATE needs to be received first
 * and add instead POLL_IN.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `int`

```
 * @param data   the easy handle currently active
 * @param phost  on return, points to the relevant, real hostname.
 *               this is owned by...
```

[↑ Back to docs](cfilters_h_docs.md)

### `intended`

```
 *
 * `cf_call_data` is intended to be a member of the cfilter's `ctx` type.
 * A filter defines the macro `CF_CTX_CALL_DATA` to give access to that.
```

[↑ Back to docs](cfilters_h_docs.md)

### `into`

```
/**
 * Bring the filter chain at `sockindex` for connection `data->conn` into
 * connected state. Which will set `*done` to TRUE.
```

[↑ Back to docs](cfilters_h_docs.md)

### `invocation`

```
 * Types and macros used to keep the current easy handle in filter calls,
 * allowing for nested invocations. See #10336.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `invocations`

```
 * Types and macros used to keep the current easy handle in filter calls,
 * allowing for nested invocations. See #10336.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `invoked`

```
 * Events/controls for connection filters, their arguments and
 * return code handling. Filter callbacks are invoked "top down".
 * Return code handli...
```

[↑ Back to docs](cfilters_h_docs.md)

### `involved`

```
 * This may change with the connection state of filters when tunneling
 * is involved.
 * @param cf     the filter to ask
```

[↑ Back to docs](cfilters_h_docs.md)

### `is_alive`

```

typedef bool     Curl_cft_conn_is_alive(struct Curl_cfilter *cf,
                                        struct Curl_easy *data,
```

[↑ Back to docs](cfilters_h_docs.md)

### `itself`

```
 * (or will be once connected). This will return FALSE, if SSL
 * is only used in proxying and not for the tunnel itself.
 */
```

[↑ Back to docs](cfilters_h_docs.md)


## J

### `Jim`

```
  Curl_cft_cntrl *cntrl;                  /* events/control */
  Curl_cft_conn_is_alive *is_alive;       /* FALSE if conn is dead, Jim! */
  Curl_cft_...
```

[↑ Back to docs](cfilters_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `keep`

```

typedef CURLcode Curl_cft_conn_keep_alive(struct Curl_cfilter *cf,
                                          struct Curl_easy *data);
```

[↑ Back to docs](cfilters_h_docs.md)

### `keep_alive`

```

typedef CURLcode Curl_cft_conn_keep_alive(struct Curl_cfilter *cf,
                                          struct Curl_easy *data);
```

[↑ Back to docs](cfilters_h_docs.md)

### `known`

```
/**
 * Get the underlying error code for a transfer stream or 0 if not known.
 */
```

[↑ Back to docs](cfilters_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `len`

```
                               const void *buf,        /* data to write */
                               size_t len,             /* amount to write *...
```

[↑ Back to docs](cfilters_h_docs.md)

### `let`

```

/* Passing in an easy_pollset for monitoring of sockets, let
 * filters add or remove sockets actions (CURL_POLL_OUT, CURL_POLL_IN).
```

[↑ Back to docs](cfilters_h_docs.md)

### `level`

```
  int flags;                              /* flags of filter type */
  int log_level;                          /* log level for such filters */
  Curl...
```

[↑ Back to docs](cfilters_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cfilters_h_docs.md)

### `like`

```
 *
 * CF_TYPE_IP_CONNECT: provides an IP connection or sth equivalent, like
 *                     a CONNECT tunnel, a UNIX domain socket, a QUIC
```

[↑ Back to docs](cfilters_h_docs.md)

### `local`

```
 * call with `data` ongoing.
 * Macro `CF_DATA_SAVE` preserves the current `cf_call_data` in a local
 * variable and sets the `data` given, incrementi...
```

[↑ Back to docs](cfilters_h_docs.md)

### `log`

```
  int flags;                              /* flags of filter type */
  int log_level;                          /* log level for such filters */
  Curl...
```

[↑ Back to docs](cfilters_h_docs.md)

### `log_level`

```
  int flags;                              /* flags of filter type */
  int log_level;                          /* log level for such filters */
  Curl...
```

[↑ Back to docs](cfilters_h_docs.md)

### `longer`

```
 * it still is in the filter chain below `cf`. If `discard`
 * is no longer found beneath `cf` return FALSE.
 * if `destroy_always` is TRUE, will call...
```

[↑ Back to docs](cfilters_h_docs.md)

### `lower`

```
 * Filter implementations need to call filters "below" *after* they have
 * made their adjustments. This allows lower filters to override "upper"
 * a...
```

[↑ Back to docs](cfilters_h_docs.md)


## M

### `MAX_CONCURRENT`

```
 * Queries to ask via a `Curl_cft_query *query` method on a cfilter chain.
 * - MAX_CONCURRENT: the maximum number of parallel transfers the filter
 *...
```

[↑ Back to docs](cfilters_h_docs.md)

### `MUST`

```
/* Callback to destroy resources held by this filter instance.
 * Implementations MUST NOT chain calls to cf->next.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `Macro`

```
 * call with `data` ongoing.
 * Macro `CF_DATA_SAVE` preserves the current `cf_call_data` in a local
 * variable and sets the `data` given, incrementi...
```

[↑ Back to docs](cfilters_h_docs.md)

### `macro`

```
/**
 * Types and macros used to keep the current easy handle in filter calls,
 * allowing for nested invocations. See #10336.
```

[↑ Back to docs](cfilters_h_docs.md)

### `macros`

```
/**
 * Types and macros used to keep the current easy handle in filter calls,
 * allowing for nested invocations. See #10336.
```

[↑ Back to docs](cfilters_h_docs.md)

### `made`

```
 * Filter implementations need to call filters "below" *after* they have
 * made their adjustments. This allows lower filters to override "upper"
 * a...
```

[↑ Back to docs](cfilters_h_docs.md)

### `many`

```
 * Type flags for connection filters. A filter can have none, one or
 * many of those. Use to evaluate state/capabilities of a filter chain.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `maximum`

```
 * Queries to ask via a `Curl_cft_query *query` method on a cfilter chain.
 * - MAX_CONCURRENT: the maximum number of parallel transfers the filter
 *...
```

[↑ Back to docs](cfilters_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cfilters_h_docs.md)

### `mean`

```
 * Return code handling:
 * "first fail" meaning that the first filter returning != CURLE_OK, will
 *              abort further event distribution an...
```

[↑ Back to docs](cfilters_h_docs.md)

### `meaning`

```
 * Return code handling:
 * "first fail" meaning that the first filter returning != CURLE_OK, will
 *              abort further event distribution an...
```

[↑ Back to docs](cfilters_h_docs.md)

### `member`

```
 *
 * `cf_call_data` is intended to be a member of the cfilter's `ctx` type.
 * A filter defines the macro `CF_CTX_CALL_DATA` to give access to that.
```

[↑ Back to docs](cfilters_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cfilters_h_docs.md)

### `method`

```
/**
 * Queries to ask via a `Curl_cft_query *query` method on a cfilter chain.
 * - MAX_CONCURRENT: the maximum number of parallel transfers the filte...
```

[↑ Back to docs](cfilters_h_docs.md)

### `might`

```
 *
 * Examples: a TLS handshake, while ongoing, might remove POLL_IN when it
 * needs to write, or vice versa. An HTTP/2 filter might remove POLL_OUT ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `milliseconds`

```
 *                   default: 1 if no filter overrides.
 * - CONNECT_REPLY_MS: milliseconds until the first indication of a server
 *                 ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cfilters_h_docs.md)

### `monitoring`

```

/* Passing in an easy_pollset for monitoring of sockets, let
 * filters add or remove sockets actions (CURL_POLL_OUT, CURL_POLL_IN).
```

[↑ Back to docs](cfilters_h_docs.md)

### `most`

```
 * Receive data through the filter chain at `sockindex` for connection
 * `data->conn`. Copy at most `len` bytes into `buf`. Return the
 * actual numb...
```

[↑ Back to docs](cfilters_h_docs.md)

### `multiplexing`

```
 * CF_TYPE_SSL:        provide SSL/TLS
 * CF_TYPE_MULTIPLEX:  provides multiplexing of easy handles
 * CF_TYPE_PROXY       provides proxying
```

[↑ Back to docs](cfilters_h_docs.md)

### `must`

```
 * Add a filter instance to the `sockindex` filter chain at connection
 * `conn`. The filter must not already be attached. It is inserted at
 * the st...
```

[↑ Back to docs](cfilters_h_docs.md)


## N

### `NOT`

```
/* Callback to destroy resources held by this filter instance.
 * Implementations MUST NOT chain calls to cf->next.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `NULL`

```
/*      data event                          arg1       arg2     return */
#define CF_CTRL_DATA_ATTACH           1  /* 0          NULL     ignored */
#...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Normally`

```
/**
 * define to access the `struct cf_call_data for a cfilter. Normally
 * a member in the cfilter's `ctx`.
```

[↑ Back to docs](cfilters_h_docs.md)

### `Note`

```
 * related to `data`.
 * Note: there may be several `data` attached to a connection at the same
 * time.
```

[↑ Back to docs](cfilters_h_docs.md)

### `Notify`

```
/**
 * Notify connection filters that they need to setup data for
 * a transfer.
```

[↑ Back to docs](cfilters_h_docs.md)

### `name`

```

/* Return the hostname and port the connection goes to.
 * This may change with the connection state of filters when tunneling
```

[↑ Back to docs](cfilters_h_docs.md)

### `need`

```
 *
 * Filter implementations need to call filters "below" *after* they have
 * made their adjustments. This allows lower filters to override "upper"
```

[↑ Back to docs](cfilters_h_docs.md)

### `needs`

```
 * made their adjustments. This allows lower filters to override "upper"
 * actions. If a "lower" filter is unable to write, it needs to be able
 * to...
```

[↑ Back to docs](cfilters_h_docs.md)

### `negative`

```
 * Curl_poll() the filter chain at `cf` with timeout `timeout_ms`.
 * Returns 0 on timeout, negative on error or number of sockets
 * with requested p...
```

[↑ Back to docs](cfilters_h_docs.md)

### `negotiated`

```
 * When not `blocking`, calls may return without error and `*done != TRUE`,
 * while the individual filters negotiated the connection.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `nested`

```
 * Types and macros used to keep the current easy handle in filter calls,
 * allowing for nested invocations. See #10336.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `new`

```
/**
 * Create a new filter instance, unattached to the filter chain.
 * Use Curl_conn_cf_add() to add it to the chain.
```

[↑ Back to docs](cfilters_h_docs.md)

### `next`

```
/* Callback to destroy resources held by this filter instance.
 * Implementations MUST NOT chain calls to cf->next.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `non`

```

/* Callback to close the connection filter gracefully, non-blocking.
 * Implementations MUST NOT chain calls to cf->next.
```

[↑ Back to docs](cfilters_h_docs.md)

### `none`

```
/**
 * Type flags for connection filters. A filter can have none, one or
 * many of those. Use to evaluate state/capabilities of a filter chain.
```

[↑ Back to docs](cfilters_h_docs.md)

### `nop`

```

/* Default implementations for the type functions, implementing nop. */
void Curl_cf_def_destroy_this(struct Curl_cfilter *cf,
```

[↑ Back to docs](cfilters_h_docs.md)

### `not`

```
 *
 * A filter without own restrictions/preferences should not modify
 * the pollset. Filters, whose filter "below" is not connected, should
```

[↑ Back to docs](cfilters_h_docs.md)

### `now`

```
/**
 * Notify connection filters that now would be a good time to
 * perform any idle, e.g. time related, actions.
```

[↑ Back to docs](cfilters_h_docs.md)

### `number`

```
 *               this is owned by the connection.
 * @param pport  on return, contains the port number
 */
```

[↑ Back to docs](cfilters_h_docs.md)


## O

### `Overall`

```
 * "ignored" meaning return values are ignored and the event is distributed
 *           to all filters in the chain. Overall result is always CURLE_O...
```

[↑ Back to docs](cfilters_h_docs.md)

### `off`

```
#define CF_CTRL_DATA_IDLE             5  /* 0          NULL     first fail */
#define CF_CTRL_DATA_PAUSE            6  /* on/off     NULL     first fa...
```

[↑ Back to docs](cfilters_h_docs.md)

### `old`

```
 * Use Curl_conn_cf_add() to add it to the chain.
 * @param pcf  on success holds the created instance
 * @param cft   the filter type
```

[↑ Back to docs](cfilters_h_docs.md)

### `once`

```
 * Determine if the connection filter chain is using SSL to the remote host
 * (or will be once connected).
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `one`

```
                                   struct Curl_easy *data,
                                   bool *done);

```

[↑ Back to docs](cfilters_h_docs.md)

### `ongoing`

```
 *
 * Examples: a TLS handshake, while ongoing, might remove POLL_IN when it
 * needs to write, or vice versa. An HTTP/2 filter might remove POLL_OUT ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `only`

```
 * (or will be once connected). This will return FALSE, if SSL
 * is only used in proxying and not for the tunnel itself.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cfilters_h_docs.md)

### `override`

```
 * Filter implementations need to call filters "below" *after* they have
 * made their adjustments. This allows lower filters to override "upper"
 * a...
```

[↑ Back to docs](cfilters_h_docs.md)

### `overrides`

```
 *                   chain expects to handle at the same time.
 *                   default: 1 if no filter overrides.
 * - CONNECT_REPLY_MS: millisec...
```

[↑ Back to docs](cfilters_h_docs.md)

### `own`

```
 */
typedef CURLcode Curl_cft_shutdown(struct Curl_cfilter *cf,
                                   struct Curl_easy *data,
```

[↑ Back to docs](cfilters_h_docs.md)

### `owned`

```
 * @param phost  on return, points to the relevant, real hostname.
 *               this is owned by the connection.
 * @param pdisplay_host  on retur...
```

[↑ Back to docs](cfilters_h_docs.md)


## P

### `POLL_IN`

```
/* Passing in an easy_pollset for monitoring of sockets, let
 * filters add or remove sockets actions (CURL_POLL_OUT, CURL_POLL_IN).
 * This may add a...
```

[↑ Back to docs](cfilters_h_docs.md)

### `POLL_OUT`

```
/* Passing in an easy_pollset for monitoring of sockets, let
 * filters add or remove sockets actions (CURL_POLL_OUT, CURL_POLL_IN).
 * This may add a...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Passing`

```

/* Passing in an easy_pollset for monitoring of sockets, let
 * filters add or remove sockets actions (CURL_POLL_OUT, CURL_POLL_IN).
```

[↑ Back to docs](cfilters_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `parallel`

```
 * Queries to ask via a `Curl_cft_query *query` method on a cfilter chain.
 * - MAX_CONCURRENT: the maximum number of parallel transfers the filter
 *...
```

[↑ Back to docs](cfilters_h_docs.md)

### `param`

```
 * is involved.
 * @param cf     the filter to ask
 * @param data   the easy handle currently active
```

[↑ Back to docs](cfilters_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cfilters_h_docs.md)

### `pass`

```
 * Query the cfilter for properties. Filters ignorant of a query will
 * pass it "down" the filter chain.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `paused`

```
/**
 * Notify connection filters that the transfer of data is paused/unpaused.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `pcf`

```
 * Use Curl_conn_cf_add() to add it to the chain.
 * @param pcf  on success holds the created instance
 * @param cft   the filter type
```

[↑ Back to docs](cfilters_h_docs.md)


## Q

### `QUIC`

```
 * CF_TYPE_IP_CONNECT: provides an IP connection or sth equivalent, like
 *                     a CONNECT tunnel, a UNIX domain socket, a QUIC
 *     ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Queries`

```
/**
 * Queries to ask via a `Curl_cft_query *query` method on a cfilter chain.
 * - MAX_CONCURRENT: the maximum number of parallel transfers the filte...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Query`

```
/**
 * Query the cfilter for properties. Filters ignorant of a query will
 * pass it "down" the filter chain.
```

[↑ Back to docs](cfilters_h_docs.md)


## R

### `RESTORE`

```
 *
 * Macro `CF_DATA_RESTORE` restores the old values from the local variable,
 * while checking that `depth` values are as expected (debug build), ca...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Receive`

```
/**
 * Receive data through the filter chain at `sockindex` for connection
 * `data->conn`. Copy at most `len` bytes into `buf`. Return the
```

[↑ Back to docs](cfilters_h_docs.md)

### `Remove`

```
/**
 * Remove and destroy all filters at chain `sockindex` on connection `conn`.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `Return`

```

/* Return the hostname and port the connection goes to.
 * This may change with the connection state of filters when tunneling
```

[↑ Back to docs](cfilters_h_docs.md)

### `Returns`

```
 * Get the socket used by the filter chain starting at `cf`.
 * Returns CURL_SOCKET_BAD if not available.
 */
```

[↑ Back to docs](cfilters_h_docs.md)


## S

### `SECONDARYSOCKET`

```
/*
 * Receive data on the connection, using FIRSTSOCKET/SECONDARYSOCKET.
 * Will return CURLE_AGAIN iff blocked on receiving.
```

[↑ Back to docs](cfilters_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `SSL`

```
 *                     connection, etc.
 * CF_TYPE_SSL:        provide SSL/TLS
 * CF_TYPE_MULTIPLEX:  provides multiplexing of easy handles
```

[↑ Back to docs](cfilters_h_docs.md)

### `See`

```
 * Types and macros used to keep the current easy handle in filter calls,
 * allowing for nested invocations. See #10336.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `Send`

```
/**
 * Send `len` bytes of data from `buf` through the filter chain `sockindex`
 * at connection `data->conn`. Return the actual number of bytes writt...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Shutdown`

```
/**
 * Shutdown the connection at `sockindex` non-blocking, using timeout
 * from `data->set.shutdowntimeout`, default DEFAULT_SHUTDOWN_TIMEOUT_MS.
```

[↑ Back to docs](cfilters_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cfilters_h_docs.md)


## T

### `TCP`

```
 * - CONNECT_REPLY_MS: milliseconds until the first indication of a server
 *                   response was received on a connect. For TCP, this
 *  ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `TLS`

```
 *
 * Examples: a TLS handshake, while ongoing, might remove POLL_IN when it
 * needs to write, or vice versa. An HTTP/2 filter might remove POLL_OUT ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `TRUE`

```
 * is no longer found beneath `cf` return FALSE.
 * if `destroy_always` is TRUE, will call `discard`s destroy
 * function and free it even if not foun...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Tell`

```
/**
 * Tell filters to forget about the socket at sockindex.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cfilters_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cfilters_h_docs.md)

### `Try`

```
/**
 * Try to upkeep the connection filters at sockindex.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `Type`

```
/**
 * Type flags for connection filters. A filter can have none, one or
 * many of those. Use to evaluate state/capabilities of a filter chain.
```

[↑ Back to docs](cfilters_h_docs.md)

### `Types`

```
/**
 * Types and macros used to keep the current easy handle in filter calls,
 * allowing for nested invocations. See #10336.
```

[↑ Back to docs](cfilters_h_docs.md)


## U

### `UDP`

```
 *                   response was received on a connect. For TCP, this
 *                   reflects the time until the socket connected. On UDP
 *   ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `UNITTESTS`

```

#ifdef UNITTESTS
void Curl_cf_def_close(struct Curl_cfilter *cf, struct Curl_easy *data);
```

[↑ Back to docs](cfilters_h_docs.md)

### `UNIX`

```
 * CF_TYPE_IP_CONNECT: provides an IP connection or sth equivalent, like
 *                     a CONNECT tunnel, a UNIX domain socket, a QUIC
 *     ...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Use`

```
 * Type flags for connection filters. A filter can have none, one or
 * many of those. Use to evaluate state/capabilities of a filter chain.
 *
```

[↑ Back to docs](cfilters_h_docs.md)

### `Useful`

```
 * Get the index of the given socket in the connection's sockets.
 * Useful in calling `Curl_conn_send()/Curl_conn_recv()` with the
 * correct socket ...
```

[↑ Back to docs](cfilters_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cfilters_h_docs.md)

### `WINDOW_UPDATE`

```
 * needs to write, or vice versa. An HTTP/2 filter might remove POLL_OUT when
 * a stream window is exhausted and a WINDOW_UPDATE needs to be received...
```

[↑ Back to docs](cfilters_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cfilters_h_docs.md)

### `When`

```
 * This can be called on an already connected chain with no side effects.
 * When not `blocking`, calls may return without error and `*done != TRUE`,
...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Which`

```
 * Bring the filter chain at `sockindex` for connection `data->conn` into
 * connected state. Which will set `*done` to TRUE.
 * This can be called on...
```

[↑ Back to docs](cfilters_h_docs.md)

### `Will`

```
 * from `data->set.shutdowntimeout`, default DEFAULT_SHUTDOWN_TIMEOUT_MS.
 * Will return CURLE_OK and *done == FALSE if not finished.
 */
```

[↑ Back to docs](cfilters_h_docs.md)

### `With`

```
 *
 * With all values 0, the default, this indicates that there is no cfilter
 * call with `data` ongoing.
```

[↑ Back to docs](cfilters_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cfilters_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
