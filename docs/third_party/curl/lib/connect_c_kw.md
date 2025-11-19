# Keywords Index: connect.c

**Source:** `third_party/curl/lib/connect.c`
**Total Keywords:** 500

---


## A

### `AF_INET`

```
  switch(sa->sa_family) {
    case AF_INET:
      si = (struct sockaddr_in *)(void *) sa;
```

[↑ Back to docs](connect_c_docs.md)

### `AF_INET6`

```
#ifdef USE_IPV6
    case AF_INET6:
      si6 = (struct sockaddr_in6 *)(void *) sa;
```

[↑ Back to docs](connect_c_docs.md)

### `AF_UNIX`

```
#endif
#if (defined(HAVE_SYS_UN_H) || defined(WIN32_SOCKADDR_UN)) && defined(AF_UNIX)
  struct sockaddr_un *su = NULL;
```

[↑ Back to docs](connect_c_docs.md)

### `AF_UNSPEC`

```
#else
    ai_family1 = AF_UNSPEC;
#endif
```

[↑ Back to docs](connect_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](connect_c_docs.md)

### `ARRAYSIZE`

```

#ifndef ARRAYSIZE
#define ARRAYSIZE(A) (sizeof(A)/sizeof((A)[0]))
```

[↑ Back to docs](connect_c_docs.md)

### `account`

```
 * @param nowp timestamp to use for calculation, NULL to use Curl_now()
 * @param duringconnect TRUE iff connect timeout is also taken into account.
 ...
```

[↑ Back to docs](connect_c_docs.md)

### `acknowledge`

```
     different time-stamps. It can end up with the total timeout being reached
     before the connect timeout expires and we must acknowledge whichev...
```

[↑ Back to docs](connect_c_docs.md)

### `activate`

```
        DEBUGASSERT(ctx->winner->cf->connected);
        /* we have a winner. Install and activate it.
         * close/free all others. */
```

[↑ Back to docs](connect_c_docs.md)

### `actual`

```
 * @param cf_create  method to create the sub-filters performing the
 *                   actual connects.
 */
```

[↑ Back to docs](connect_c_docs.md)

### `add`

```
#ifdef HAVE_SYS_UN_H
#include <sys/un.h> /* for sockaddr_un */
#endif
```

[↑ Back to docs](connect_c_docs.md)

### `added`

```
  if(not_started > 0) {
    int added = 0;

```

[↑ Back to docs](connect_c_docs.md)

### `addr`

```
#ifdef HAVE_SYS_UN_H
#include <sys/un.h> /* for sockaddr_un */
#endif
```

[↑ Back to docs](connect_c_docs.md)

### `addr0`

```
  timediff_t timeout_ms = Curl_timeleft(data, NULL, TRUE);
  const struct Curl_addrinfo *addr0, *addr1;

```

[↑ Back to docs](connect_c_docs.md)

### `addr1`

```
  timediff_t timeout_ms = Curl_timeleft(data, NULL, TRUE);
  const struct Curl_addrinfo *addr0, *addr1;

```

[↑ Back to docs](connect_c_docs.md)

### `addr_first_match`

```
static const struct Curl_addrinfo *
addr_first_match(const struct Curl_addrinfo *addr, int family)
{
```

[↑ Back to docs](connect_c_docs.md)

### `addr_next_match`

```
static const struct Curl_addrinfo *
addr_next_match(const struct Curl_addrinfo *addr, int family)
{
```

[↑ Back to docs](connect_c_docs.md)

### `address`

```

/* retrieves ip address and port from a sockaddr structure.
   note it calls Curl_inet_ntop which sets errno on fail, not SOCKERRNO. */
```

[↑ Back to docs](connect_c_docs.md)

### `addresses`

```
  const struct Curl_addrinfo *first; /* complete address list, not owned */
  const struct Curl_addrinfo *addr;  /* List of addresses to try, not owne...
```

[↑ Back to docs](connect_c_docs.md)

### `adjust_pollset`

```

static void cf_he_adjust_pollset(struct Curl_cfilter *cf,
                                  struct Curl_easy *data,
```

[↑ Back to docs](connect_c_docs.md)

### `affects`

```
  if((ctrl == CONNCTRL_STREAM) && is_multiplex)
    ;  /* stream signal on multiplex conn never affects close state */
  else if((bit)closeit != conn-...
```

[↑ Back to docs](connect_c_docs.md)

### `after`

```
  /* close if a connection, or a stream that is not multiplexed. */
  /* This function will be called both before and after this connection is
     as...
```

[↑ Back to docs](connect_c_docs.md)

### `again`

```
  if(!baller->result &&  !*connected) {
    /* evaluate again */
    baller->result = Curl_conn_cf_connect(baller->cf, data, 0, connected);
```

[↑ Back to docs](connect_c_docs.md)

### `ai_family`

```
  while(addr) {
    if(addr->ai_family == family)
      return addr;
```

[↑ Back to docs](connect_c_docs.md)

### `ai_family0`

```
  CURLcode result = CURLE_COULDNT_CONNECT;
  int ai_family0, ai_family1;
  timediff_t timeout_ms = Curl_timeleft(data, NULL, TRUE);
```

[↑ Back to docs](connect_c_docs.md)

### `ai_family1`

```
  CURLcode result = CURLE_COULDNT_CONNECT;
  int ai_family0, ai_family1;
  timediff_t timeout_ms = Curl_timeleft(data, NULL, TRUE);
```

[↑ Back to docs](connect_c_docs.md)

### `ai_next`

```
      return addr;
    addr = addr->ai_next;
  }
```

[↑ Back to docs](connect_c_docs.md)

### `all`

```
/*
 * Curl_timeleft() returns the amount of milliseconds left allowed for the
 * transfer/connection. If the value is 0, there is no timeout (ie there...
```

[↑ Back to docs](connect_c_docs.md)

### `allowed`

```
/*
 * Curl_timeleft() returns the amount of milliseconds left allowed for the
 * transfer/connection. If the value is 0, there is no timeout (ie there...
```

[↑ Back to docs](connect_c_docs.md)

### `already`

```
 * transfer/connection. If the value is 0, there is no timeout (ie there is
 * infinite time left). If the value is negative, the timeout time has alr...
```

[↑ Back to docs](connect_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](connect_c_docs.md)

### `always`

```
  if(!addr0 && addr1) {
    /* switch around, so a single baller always uses addr0 */
    addr0 = addr1;
```

[↑ Back to docs](connect_c_docs.md)

### `amount`

```
/*
 * Curl_timeleft() returns the amount of milliseconds left allowed for the
 * transfer/connection. If the value is 0, there is no timeout (ie there...
```

[↑ Back to docs](connect_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](connect_c_docs.md)

### `answers`

```
    baller_next_addr(baller);
    /* If we get inconclusive answers from the server(s), we make
     * a second iteration over the address list */
```

[↑ Back to docs](connect_c_docs.md)

### `any`

```

  /* Check if any of the conn->tempsock we use for establishing connections
   * succeeded and, if so, close any ongoing other ones.
```

[↑ Back to docs](connect_c_docs.md)

### `apply`

```

  /* Still no cfilter set, apply default. */
  if(!conn->cfilter[sockindex]) {
```

[↑ Back to docs](connect_c_docs.md)

### `appropriate`

```
   * If transport is QUIC, we need to shutdown the ongoing 'other'
   * cot ballers in a QUIC appropriate way. */
evaluate:
```

[↑ Back to docs](connect_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](connect_c_docs.md)

### `around`

```
  if(!addr0 && addr1) {
    /* switch around, so a single baller always uses addr0 */
    addr0 = addr1;
```

[↑ Back to docs](connect_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](connect_c_docs.md)

### `assess`

```
      continue;
    CURL_TRC_CF(data, cf, "%s assess started=%d, result=%d",
                baller->name, baller->has_started, baller->result);
```

[↑ Back to docs](connect_c_docs.md)

### `assign`

```
    conn->bits.close = closeit; /* the only place in the source code that
                                   should assign this bit */
  }
```

[↑ Back to docs](connect_c_docs.md)

### `associated`

```
/* Copies connection info into the transfer handle to make it available when
   the transfer handle is no longer associated with the connection. */
vo...
```

[↑ Back to docs](connect_c_docs.md)

### `attempt`

```
  timediff_t delay_ms;               /* delay until start */
  struct curltime started;           /* start of current attempt */
  timediff_t timeoutm...
```

[↑ Back to docs](connect_c_docs.md)

### `attempts`

```
  BIT(rewinded);                     /* if we rewinded the addr list */
  BIT(has_started);                  /* attempts have started */
  BIT(is_done...
```

[↑ Back to docs](connect_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](connect_c_docs.md)


## B

### `BIT`

```
  int error;
  BIT(rewinded);                     /* if we rewinded the addr list */
  BIT(has_started);                  /* attempts have started */
```

[↑ Back to docs](connect_c_docs.md)

### `backup`

```
  struct Curl_cfilter *cf;           /* current sub-cfilter connecting */
  struct eyeballer *primary;         /* eyeballer this one is backup for */
...
```

[↑ Back to docs](connect_c_docs.md)

### `baller`

```
 */
struct eyeballer {
  const char *name;
```

[↑ Back to docs](connect_c_docs.md)

### `baller_close`

```

static void baller_close(struct eyeballer *baller,
                          struct Curl_easy *data)
```

[↑ Back to docs](connect_c_docs.md)

### `baller_connect`

```

static CURLcode baller_connect(struct Curl_cfilter *cf,
                               struct Curl_easy *data,
```

[↑ Back to docs](connect_c_docs.md)

### `baller_free`

```

static void baller_free(struct eyeballer *baller,
                         struct Curl_easy *data)
```

[↑ Back to docs](connect_c_docs.md)

### `baller_initiate`

```
 */
static void baller_initiate(struct Curl_cfilter *cf,
                            struct Curl_easy *data,
```

[↑ Back to docs](connect_c_docs.md)

### `baller_next_addr`

```

static void baller_next_addr(struct eyeballer *baller)
{
```

[↑ Back to docs](connect_c_docs.md)

### `baller_rewind`

```

static void baller_rewind(struct eyeballer *baller)
{
```

[↑ Back to docs](connect_c_docs.md)

### `baller_start`

```
 */
static CURLcode baller_start(struct Curl_cfilter *cf,
                             struct Curl_easy *data,
```

[↑ Back to docs](connect_c_docs.md)

### `baller_start_next`

```
   more address exists or error */
static CURLcode baller_start_next(struct Curl_cfilter *cf,
                                  struct Curl_easy *data...
```

[↑ Back to docs](connect_c_docs.md)

### `ballers`

```
   * If transport is QUIC, we need to shutdown the ongoing 'other'
   * cot ballers in a QUIC appropriate way. */
evaluate:
```

[↑ Back to docs](connect_c_docs.md)

### `based`

```
 * Create a happy eyeball connection filter that uses the, once resolved,
 * address information to connect on ip families based on connection
 * conf...
```

[↑ Back to docs](connect_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](connect_c_docs.md)

### `bdone`

```
    struct eyeballer *baller = ctx->baller[i];
    bool bdone = FALSE;
    if(!baller || !baller->cf || baller->shutdown)
```

[↑ Back to docs](connect_c_docs.md)

### `been`

```
  /* this works for an easy handle:
   * - that has been used for curl_easy_perform()
   * - that is associated with a multi handle, and whose connect...
```

[↑ Back to docs](connect_c_docs.md)

### `before`

```
     different time-stamps. It can end up with the total timeout being reached
     before the connect timeout expires and we must acknowledge whichev...
```

[↑ Back to docs](connect_c_docs.md)

### `being`

```
  /* The duration of a connect and the total transfer are calculated from two
     different time-stamps. It can end up with the total timeout being r...
```

[↑ Back to docs](connect_c_docs.md)

### `best`

```
evaluate:
  *connected = FALSE; /* a very negative world view is best */
  now = Curl_now();
```

[↑ Back to docs](connect_c_docs.md)

### `bit`

```
#else
    conn->bits.proxy
#endif
```

[↑ Back to docs](connect_c_docs.md)

### `bits`

```
#else
    conn->bits.proxy
#endif
```

[↑ Back to docs](connect_c_docs.md)

### `blocking`

```
 * Will return CURLE_OK on the first address where a socket
 * could be created and the non-blocking connect started.
 * Returns error when all remain...
```

[↑ Back to docs](connect_c_docs.md)

### `bool`

```
                         struct curltime *nowp,
                         bool duringconnect)
{
```

[↑ Back to docs](connect_c_docs.md)

### `both`

```
  /* close if a connection, or a stream that is not multiplexed. */
  /* This function will be called both before and after this connection is
     as...
```

[↑ Back to docs](connect_c_docs.md)

### `break`

```
      }
      break;
#ifdef USE_IPV6
```

[↑ Back to docs](connect_c_docs.md)

### `breply_ms`

```
        struct eyeballer *baller = ctx->baller[i];
        int breply_ms;

```

[↑ Back to docs](connect_c_docs.md)

### `bugs`

```
  /* Do not close a previous cfilter yet to ensure that the next IP's
     socket gets a different file descriptor, which can prevent bugs when
     t...
```

[↑ Back to docs](connect_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](connect_c_docs.md)


## C

### `CF_CTRL_CONN_INFO_UPDATE`

```
        Curl_conn_cf_cntrl(cf->next, data, TRUE,
                           CF_CTRL_CONN_INFO_UPDATE, 0, NULL);

```

[↑ Back to docs](connect_c_docs.md)

### `CF_QUERY_CONNECT_REPLY_MS`

```
    switch(query) {
    case CF_QUERY_CONNECT_REPLY_MS: {
      int reply_ms = -1;
```

[↑ Back to docs](connect_c_docs.md)

### `CF_QUERY_TIMER_APPCONNECT`

```
    }
    case CF_QUERY_TIMER_APPCONNECT: {
      struct curltime *when = pres2;
```

[↑ Back to docs](connect_c_docs.md)

### `CF_QUERY_TIMER_CONNECT`

```
    }
    case CF_QUERY_TIMER_CONNECT: {
      struct curltime *when = pres2;
```

[↑ Back to docs](connect_c_docs.md)

### `CF_SETUP_CNNCT_EYEBALLS`

```
  CF_SETUP_INIT,
  CF_SETUP_CNNCT_EYEBALLS,
  CF_SETUP_CNNCT_SOCKS,
```

[↑ Back to docs](connect_c_docs.md)

### `CF_SETUP_CNNCT_HAPROXY`

```
  CF_SETUP_CNNCT_HTTP_PROXY,
  CF_SETUP_CNNCT_HAPROXY,
  CF_SETUP_CNNCT_SSL,
```

[↑ Back to docs](connect_c_docs.md)

### `CF_SETUP_CNNCT_HTTP_PROXY`

```
  CF_SETUP_CNNCT_SOCKS,
  CF_SETUP_CNNCT_HTTP_PROXY,
  CF_SETUP_CNNCT_HAPROXY,
```

[↑ Back to docs](connect_c_docs.md)

### `CF_SETUP_CNNCT_SOCKS`

```
  CF_SETUP_CNNCT_EYEBALLS,
  CF_SETUP_CNNCT_SOCKS,
  CF_SETUP_CNNCT_HTTP_PROXY,
```

[↑ Back to docs](connect_c_docs.md)

### `CF_SETUP_CNNCT_SSL`

```
  CF_SETUP_CNNCT_HAPROXY,
  CF_SETUP_CNNCT_SSL,
  CF_SETUP_DONE
```

[↑ Back to docs](connect_c_docs.md)

### `CF_SETUP_DONE`

```
  CF_SETUP_CNNCT_SSL,
  CF_SETUP_DONE
} cf_setup_state;
```

[↑ Back to docs](connect_c_docs.md)

### `CF_SETUP_INIT`

```
typedef enum {
  CF_SETUP_INIT,
  CF_SETUP_CNNCT_EYEBALLS,
```

[↑ Back to docs](connect_c_docs.md)

### `CONNCTRL_CONNECTION`

```
  is_multiplex = Curl_conn_is_multiplex(conn, FIRSTSOCKET);
  closeit = (ctrl == CONNCTRL_CONNECTION) ||
    ((ctrl == CONNCTRL_STREAM) && !is_multipl...
```

[↑ Back to docs](connect_c_docs.md)

### `CONNCTRL_STREAM`

```
  closeit = (ctrl == CONNCTRL_CONNECTION) ||
    ((ctrl == CONNCTRL_STREAM) && !is_multiplex);
  if((ctrl == CONNCTRL_STREAM) && is_multiplex)
```

[↑ Back to docs](connect_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](connect_c_docs.md)

### `CURLE_COULDNT_CONNECT`

```
  baller->timeout_id = timeout_id;
  baller->result = CURLE_COULDNT_CONNECT;

```

[↑ Back to docs](connect_c_docs.md)

### `CURLE_OK`

```
  *pballer = baller;
  return CURLE_OK;
}
```

[↑ Back to docs](connect_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
#endif
        baller->result = CURLE_OPERATION_TIMEDOUT;
      }
```

[↑ Back to docs](connect_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!baller)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](connect_c_docs.md)

### `CURLE_UNKNOWN_OPTION`

```
    cf->next->cft->query(cf->next, data, query, pres1, pres2) :
    CURLE_UNKNOWN_OPTION;
}
```

[↑ Back to docs](connect_c_docs.md)

### `CURLE_UNSUPPORTED_PROTOCOL`

```
    CURL_TRC_CF(data, cf_at, "unsupported transport type %d", transport);
    return CURLE_UNSUPPORTED_PROTOCOL;
  }
```

[↑ Back to docs](connect_c_docs.md)

### `CURLE_WEIRD_SERVER_REPLY`

```
    }
    else if(baller->result == CURLE_WEIRD_SERVER_REPLY)
      baller->inconclusive = TRUE;
```

[↑ Back to docs](connect_c_docs.md)

### `CURLOPT_CONNECT_ONLY`

```
   * - that is associated with a multi handle, and whose connection
   *   was detached with CURLOPT_CONNECT_ONLY
   */
```

[↑ Back to docs](connect_c_docs.md)

### `CURLPROTO_HTTPS`

```
  if(!conn->cfilter[sockindex] &&
     conn->handler->protocol == CURLPROTO_HTTPS) {
    DEBUGASSERT(ssl_mode != CURL_CF_SSL_DISABLE);
```

[↑ Back to docs](connect_c_docs.md)

### `CURLPROTO_MASK`

```
  /* conn_protocol can only provide "old" protocols */
  data->info.conn_protocol = (conn->handler->protocol) & CURLPROTO_MASK;
  data->info.conn_remo...
```

[↑ Back to docs](connect_c_docs.md)

### `CURL_CF_SSL_DISABLE`

```
    if((ctx->ssl_mode == CURL_CF_SSL_ENABLE
        || (ctx->ssl_mode != CURL_CF_SSL_DISABLE
           && cf->conn->handler->flags & PROTOPT_SSL)) /*...
```

[↑ Back to docs](connect_c_docs.md)

### `CURL_CF_SSL_ENABLE`

```
#ifdef USE_SSL
    if((ctx->ssl_mode == CURL_CF_SSL_ENABLE
        || (ctx->ssl_mode != CURL_CF_SSL_DISABLE
```

[↑ Back to docs](connect_c_docs.md)

### `CURL_DISABLE_HTTP`

```

#if !defined(CURL_DISABLE_HTTP)
    if(cf->conn->bits.tunnel_proxy) {
```

[↑ Back to docs](connect_c_docs.md)

### `CURL_DISABLE_PROXY`

```
  data->info.used_proxy =
#ifdef CURL_DISABLE_PROXY
    0
```

[↑ Back to docs](connect_c_docs.md)

### `CURL_DISABLE_TFTP`

```
#endif
#ifndef CURL_DISABLE_TFTP
  { TRNSPRT_UDP, Curl_cf_udp_create },
```

[↑ Back to docs](connect_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
                      int ctrl /* see defines in header */
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
                      , c...
```

[↑ Back to docs](connect_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
  if((ongoing || not_started) && Curl_timeleft(data, &now, TRUE) < 0) {
    failf(data, "Connection timeout after %" CURL_FORMAT_CURL_OFF_T " ms",
   ...
```

[↑ Back to docs](connect_c_docs.md)

### `CURL_FORMAT_TIMEDIFF_T`

```
      else if(Curl_timediff(*now, baller->started) >= baller->timeoutms) {
        infof(data, "%s connect timeout after %" CURL_FORMAT_TIMEDIFF_T
   ...
```

[↑ Back to docs](connect_c_docs.md)

### `CURL_IPRESOLVE_V4`

```
    /* only one IP version is allowed */
    ai_family0 = (conn->ip_version == CURL_IPRESOLVE_V4) ?
      AF_INET :
```

[↑ Back to docs](connect_c_docs.md)

### `CURL_IPRESOLVE_WHATEVER`

```
   */
  if(conn->ip_version == CURL_IPRESOLVE_WHATEVER) {
    /* any IP version is allowed */
```

[↑ Back to docs](connect_c_docs.md)

### `CURL_LOCK_DATA_CONNECT`

```
                           data->share && (data->share->specifier
                           & (1<< CURL_LOCK_DATA_CONNECT))?
                        ...
```

[↑ Back to docs](connect_c_docs.md)

### `CURL_LOG_LVL_NONE`

```
  0,
  CURL_LOG_LVL_NONE,
  cf_he_destroy,
```

[↑ Back to docs](connect_c_docs.md)

### `CURL_SA_FAMILY_T`

```
    case AF_UNIX:
      if(salen > (curl_socklen_t)sizeof(CURL_SA_FAMILY_T)) {
        su = (struct sockaddr_un*)sa;
```

[↑ Back to docs](connect_c_docs.md)

### `CURL_SOCKET_BAD`

```
 *
 * The returned socket will be CURL_SOCKET_BAD in case of failure!
 */
```

[↑ Back to docs](connect_c_docs.md)

### `CURL_TRC_CF`

```
  if(result) {
    CURL_TRC_CF(data, cf, "%s failed", baller->name);
    baller_close(baller, data);
```

[↑ Back to docs](connect_c_docs.md)

### `CURLcode`

```
  expire_id timeout_id;              /* ID for Curl_expire() */
  CURLcode result;
  int error;
```

[↑ Back to docs](connect_c_docs.md)

### `Check`

```

  /* Check if any of the conn->tempsock we use for establishing connections
   * succeeded and, if so, close any ongoing other ones.
```

[↑ Back to docs](connect_c_docs.md)

### `Connect`

```
  if((ongoing || not_started) && Curl_timeleft(data, &now, TRUE) < 0) {
    failf(data, "Connection timeout after %" CURL_FORMAT_CURL_OFF_T " ms",
   ...
```

[↑ Back to docs](connect_c_docs.md)

### `Connection`

```
  if((ongoing || not_started) && Curl_timeleft(data, &now, TRUE) < 0) {
    failf(data, "Connection timeout after %" CURL_FORMAT_CURL_OFF_T " ms",
   ...
```

[↑ Back to docs](connect_c_docs.md)

### `Copies`

```

/* Copies connection info into the transfer handle to make it available when
   the transfer handle is no longer associated with the connection. */
```

[↑ Back to docs](connect_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](connect_c_docs.md)

### `Create`

```
/**
 * Create a happy eyeball connection filter that uses the, once resolved,
 * address information to connect on ip families based on connection
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_addr2string`

```
   note it calls Curl_inet_ntop which sets errno on fail, not SOCKERRNO. */
bool Curl_addr2string(struct sockaddr *sa, curl_socklen_t salen,
         ...
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_addrinfo`

```

static const struct Curl_addrinfo *
addr_first_match(const struct Curl_addrinfo *addr, int family)
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cf_create`

```

  result = Curl_cf_create(pcf, &Curl_cft_happy_eyeballs, ctx);

```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cf_def_adjust_pollset`

```
  Curl_cf_def_get_host,
  Curl_cf_def_adjust_pollset,
  Curl_cf_def_data_pending,
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cf_def_cntrl`

```
  Curl_cf_def_recv,
  Curl_cf_def_cntrl,
  Curl_cf_def_conn_is_alive,
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cf_def_conn_is_alive`

```
  Curl_cf_def_cntrl,
  Curl_cf_def_conn_is_alive,
  Curl_cf_def_conn_keep_alive,
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cf_def_conn_keep_alive`

```
  Curl_cf_def_conn_is_alive,
  Curl_cf_def_conn_keep_alive,
  cf_he_query,
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cf_def_data_pending`

```
  Curl_cf_def_adjust_pollset,
  Curl_cf_def_data_pending,
  Curl_cf_def_send,
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cf_def_get_host`

```
  cf_he_shutdown,
  Curl_cf_def_get_host,
  cf_he_adjust_pollset,
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cf_def_query`

```
  Curl_cf_def_conn_keep_alive,
  Curl_cf_def_query,
};
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cf_def_recv`

```
  Curl_cf_def_send,
  Curl_cf_def_recv,
  Curl_cf_def_cntrl,
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cf_def_send`

```
  cf_he_data_pending,
  Curl_cf_def_send,
  Curl_cf_def_recv,
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cf_def_shutdown`

```
  cf_setup_close,
  Curl_cf_def_shutdown,
  Curl_cf_def_get_host,
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cf_haproxy_insert_after`

```
      }
      result = Curl_cf_haproxy_insert_after(cf, data);
      if(result)
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cf_http_proxy_insert_after`

```
    if(cf->conn->bits.tunnel_proxy) {
      result = Curl_cf_http_proxy_insert_after(cf, data);
      if(result)
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cf_https_setup`

```
    DEBUGASSERT(ssl_mode != CURL_CF_SSL_DISABLE);
    result = Curl_cf_https_setup(data, conn, sockindex, remotehost);
    if(result)
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cf_quic_create`

```
#ifdef USE_HTTP3
  { TRNSPRT_QUIC, Curl_cf_quic_create },
#endif
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cf_setup_insert_after`

```

CURLcode Curl_cf_setup_insert_after(struct Curl_cfilter *cf_at,
                                    struct Curl_easy *data,
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cf_socks_proxy_insert_after`

```
  if(ctx->state < CF_SETUP_CNNCT_SOCKS && cf->conn->bits.socksproxy) {
    result = Curl_cf_socks_proxy_insert_after(cf, data);
    if(result)
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cf_ssl_insert_after`

```
       && !Curl_conn_is_ssl(cf->conn, cf->sockindex)) { /* it is missing */
      result = Curl_cf_ssl_insert_after(cf, data);
      if(result)
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cf_ssl_proxy_insert_after`

```
       && !Curl_conn_is_ssl(cf->conn, cf->sockindex)) {
      result = Curl_cf_ssl_proxy_insert_after(cf, data);
      if(result)
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cf_tcp_create`

```
struct transport_provider transport_providers[] = {
  { TRNSPRT_TCP, Curl_cf_tcp_create },
#ifdef USE_HTTP3
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cf_udp_create`

```
#ifndef CURL_DISABLE_TFTP
  { TRNSPRT_UDP, Curl_cf_udp_create },
#endif
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cf_unix_create`

```
#ifdef USE_UNIX_SOCKETS
  { TRNSPRT_UNIX, Curl_cf_unix_create },
#endif
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cfilter`

```
  cf_ip_connect_create *cf_create;   /* for creating cf */
  struct Curl_cfilter *cf;           /* current sub-cfilter connecting */
  struct eyeballe...
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cft_happy_eyeballs`

```

struct Curl_cftype Curl_cft_happy_eyeballs = {
  "HAPPY-EYEBALLS",
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cft_setup`

```

struct Curl_cftype Curl_cft_setup = {
  "SETUP",
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_cftype`

```

struct Curl_cftype Curl_cft_happy_eyeballs = {
  "HAPPY-EYEBALLS",
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_conn_cf_add`

```
    goto out;
  Curl_conn_cf_add(data, conn, sockindex, cf);
out:
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_conn_cf_adjust_pollset`

```
        continue;
      Curl_conn_cf_adjust_pollset(baller->cf, data, ps);
    }
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_conn_cf_cntrl`

```
        cf_he_ctx_clear(cf, data);
        Curl_conn_cf_cntrl(cf->next, data, TRUE,
                           CF_CTRL_CONN_INFO_UPDATE, 0, NULL);
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_conn_cf_connect`

```
    /* evaluate again */
    baller->result = Curl_conn_cf_connect(baller->cf, data, 0, connected);

```

[↑ Back to docs](connect_c_docs.md)

### `Curl_conn_cf_discard_chain`

```
  if(baller && baller->cf) {
    Curl_conn_cf_discard_chain(&baller->cf, data);
  }
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_conn_cf_get_socket`

```
    case SCFST_INIT:
      DEBUGASSERT(CURL_SOCKET_BAD == Curl_conn_cf_get_socket(cf, data));
      DEBUGASSERT(!cf->connected);
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_conn_cf_insert_after`

```

  Curl_conn_cf_insert_after(cf_at, cf);
  return CURLE_OK;
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_conn_is_multiplex`

```
#endif
  is_multiplex = Curl_conn_is_multiplex(conn, FIRSTSOCKET);
  closeit = (ctrl == CONNCTRL_CONNECTION) ||
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_conn_is_ssl`

```
    if(IS_HTTPS_PROXY(cf->conn->http_proxy.proxytype)
       && !Curl_conn_is_ssl(cf->conn, cf->sockindex)) {
      result = Curl_cf_ssl_proxy_insert_...
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_conn_setup`

```

CURLcode Curl_conn_setup(struct Curl_easy *data,
                         struct connectdata *conn,
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_conn_shutdown_timeleft`

```

timediff_t Curl_conn_shutdown_timeleft(struct connectdata *conn,
                                       struct curltime *nowp)
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_conncache_foreach`

```

    Curl_conncache_foreach(data,
                           data->share && (data->share->specifier
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_conncontrol`

```
/*
 * Curl_conncontrol() marks streams or connection for closure.
 */
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_debug_set_transport_provider`

```
/* used by unit2600.c */
void Curl_debug_set_transport_provider(int transport,
                                       cf_ip_connect_create *cf_create)
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_dns_entry`

```
  cf_ip_connect_create *cf_create;
  const struct Curl_dns_entry *remotehost;
  cf_connect_state state;
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_easy`

```
 */
timediff_t Curl_timeleft(struct Curl_easy *data,
                         struct curltime *nowp,
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_expire`

```
  timediff_t timeoutms;              /* timeout for current attempt */
  expire_id timeout_id;              /* ID for Curl_expire() */
  CURLcode resu...
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_getconnectinfo`

```
 */
curl_socket_t Curl_getconnectinfo(struct Curl_easy *data,
                                  struct connectdata **connp)
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_inet_ntop`

```
/* retrieves ip address and port from a sockaddr structure.
   note it calls Curl_inet_ntop which sets errno on fail, not SOCKERRNO. */
bool Curl_addr...
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_now`

```
 * @param data the transfer to check on
 * @param nowp timestamp to use for calculation, NULL to use Curl_now()
 * @param duringconnect TRUE iff conne...
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_persistconninfo`

```
   the transfer handle is no longer associated with the connection. */
void Curl_persistconninfo(struct Curl_easy *data, struct connectdata *conn,
   ...
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_pgrsTime`

```
        if(cf->conn->handler->protocol & PROTO_FAMILY_SSH)
          Curl_pgrsTime(data, TIMER_APPCONNECT); /* we are connected already */
        Cur...
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_safefree`

```
#include "select.h"
#include "url.h" /* for Curl_safefree() */
#include "multiif.h"
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_shutdown_clear`

```

void Curl_shutdown_clear(struct Curl_easy *data, int sockindex)
{
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_shutdown_start`

```

void Curl_shutdown_start(struct Curl_easy *data, int sockindex,
                         struct curltime *nowp)
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_shutdown_started`

```

bool Curl_shutdown_started(struct Curl_easy *data, int sockindex)
{
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_shutdown_timeleft`

```

timediff_t Curl_shutdown_timeleft(struct connectdata *conn, int sockindex,
                                  struct curltime *nowp)
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_sockaddr_storage`

```
#include "multiif.h"
#include "sockaddr.h" /* required for Curl_sockaddr_storage */
#include "inet_ntop.h"
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_timediff`

```
    timeleft_ms = data->set.timeout -
                  Curl_timediff(*nowp, data->progress.t_startop);
    if(!timeleft_ms)
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_timediff_us`

```
       !baller->cf->cft->query(baller->cf, data, query, NULL, &t)) {
      if((t.tv_sec || t.tv_usec) && Curl_timediff_us(t, tmax) > 0)
        tmax =...
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_timeleft`

```
/*
 * Curl_timeleft() returns the amount of milliseconds left allowed for the
 * transfer/connection. If the value is 0, there is no timeout (ie there...
```

[↑ Back to docs](connect_c_docs.md)

### `Curl_verboseconnect`

```
          Curl_pgrsTime(data, TIMER_APPCONNECT); /* we are connected already */
        Curl_verboseconnect(data, cf->conn, cf->sockindex);
        da...
```

[↑ Back to docs](connect_c_docs.md)

### `calculated`

```

  /* The duration of a connect and the total transfer are calculated from two
     different time-stamps. It can end up with the total timeout being ...
```

[↑ Back to docs](connect_c_docs.md)

### `calculation`

```
 * @param data the transfer to check on
 * @param nowp timestamp to use for calculation, NULL to use Curl_now()
 * @param duringconnect TRUE iff conne...
```

[↑ Back to docs](connect_c_docs.md)

### `called`

```
  /* close if a connection, or a stream that is not multiplexed. */
  /* This function will be called both before and after this connection is
     as...
```

[↑ Back to docs](connect_c_docs.md)

### `caller`

```
    if(connp)
      /* only store this if the caller cares for it */
      *connp = c;
```

[↑ Back to docs](connect_c_docs.md)

### `calloc`

```
  *pballer = NULL;
  baller = calloc(1, sizeof(*baller));
  if(!baller)
```

[↑ Back to docs](connect_c_docs.md)

### `calls`

```
/* retrieves ip address and port from a sockaddr structure.
   note it calls Curl_inet_ntop which sets errno on fail, not SOCKERRNO. */
bool Curl_addr...
```

[↑ Back to docs](connect_c_docs.md)

### `can`

```
  /* The duration of a connect and the total transfer are calculated from two
     different time-stamps. It can end up with the total timeout being r...
```

[↑ Back to docs](connect_c_docs.md)

### `cannot`

```

  /* We found no address that matches our criteria, we cannot connect */
  if(!addr0) {
```

[↑ Back to docs](connect_c_docs.md)

### `cares`

```
    if(connp)
      /* only store this if the caller cares for it */
      *connp = c;
```

[↑ Back to docs](connect_c_docs.md)

### `case`

```
  switch(sa->sa_family) {
    case AF_INET:
      si = (struct sockaddr_in *)(void *) sa;
```

[↑ Back to docs](connect_c_docs.md)

### `certain`

```
     socket gets a different file descriptor, which can prevent bugs when
     the curl_multi_socket_action interface is used with certain select()
  ...
```

[↑ Back to docs](connect_c_docs.md)

### `cf_at`

```

static CURLcode cf_he_insert_after(struct Curl_cfilter *cf_at,
                                   struct Curl_easy *data,
```

[↑ Back to docs](connect_c_docs.md)

### `cf_connect_state`

```
  SCFST_DONE
} cf_connect_state;

```

[↑ Back to docs](connect_c_docs.md)

### `cf_create`

```
 * job walking the matching addr infos, creating a sub-cfilter with the
 * provided method `cf_create` and running setup/connect on it.
 */
```

[↑ Back to docs](connect_c_docs.md)

### `cf_happy_eyeballs_create`

```
static CURLcode
cf_happy_eyeballs_create(struct Curl_cfilter **pcf,
                         struct Curl_easy *data,
```

[↑ Back to docs](connect_c_docs.md)

### `cf_he_adjust_pollset`

```

static void cf_he_adjust_pollset(struct Curl_cfilter *cf,
                                  struct Curl_easy *data,
```

[↑ Back to docs](connect_c_docs.md)

### `cf_he_close`

```

static void cf_he_close(struct Curl_cfilter *cf,
                        struct Curl_easy *data)
```

[↑ Back to docs](connect_c_docs.md)

### `cf_he_connect`

```

static CURLcode cf_he_connect(struct Curl_cfilter *cf,
                              struct Curl_easy *data,
```

[↑ Back to docs](connect_c_docs.md)

### `cf_he_ctx`

```

struct cf_he_ctx {
  int transport;
```

[↑ Back to docs](connect_c_docs.md)

### `cf_he_ctx_clear`

```

static void cf_he_ctx_clear(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](connect_c_docs.md)

### `cf_he_data_pending`

```

static bool cf_he_data_pending(struct Curl_cfilter *cf,
                               const struct Curl_easy *data)
```

[↑ Back to docs](connect_c_docs.md)

### `cf_he_destroy`

```

static void cf_he_destroy(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](connect_c_docs.md)

### `cf_he_insert_after`

```

static CURLcode cf_he_insert_after(struct Curl_cfilter *cf_at,
                                   struct Curl_easy *data,
```

[↑ Back to docs](connect_c_docs.md)

### `cf_he_query`

```

static CURLcode cf_he_query(struct Curl_cfilter *cf,
                            struct Curl_easy *data,
```

[↑ Back to docs](connect_c_docs.md)

### `cf_he_shutdown`

```

static CURLcode cf_he_shutdown(struct Curl_cfilter *cf,
                               struct Curl_easy *data, bool *done)
```

[↑ Back to docs](connect_c_docs.md)

### `cf_ip_connect_create`

```
  int ai_family;                     /* matching address family only */
  cf_ip_connect_create *cf_create;   /* for creating cf */
  struct Curl_cfilt...
```

[↑ Back to docs](connect_c_docs.md)

### `cf_prev`

```
  struct cf_he_ctx *ctx = cf->ctx;
  struct Curl_cfilter *cf_prev = baller->cf;
  struct Curl_cfilter *wcf;
```

[↑ Back to docs](connect_c_docs.md)

### `cf_setup_add`

```

static CURLcode cf_setup_add(struct Curl_easy *data,
                             struct connectdata *conn,
```

[↑ Back to docs](connect_c_docs.md)

### `cf_setup_close`

```

static void cf_setup_close(struct Curl_cfilter *cf,
                           struct Curl_easy *data)
```

[↑ Back to docs](connect_c_docs.md)

### `cf_setup_connect`

```

static CURLcode cf_setup_connect(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](connect_c_docs.md)

### `cf_setup_create`

```

static CURLcode cf_setup_create(struct Curl_cfilter **pcf,
                                struct Curl_easy *data,
```

[↑ Back to docs](connect_c_docs.md)

### `cf_setup_ctx`

```

struct cf_setup_ctx {
  cf_setup_state state;
```

[↑ Back to docs](connect_c_docs.md)

### `cf_setup_destroy`

```

static void cf_setup_destroy(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](connect_c_docs.md)

### `cf_setup_state`

```
  CF_SETUP_DONE
} cf_setup_state;

```

[↑ Back to docs](connect_c_docs.md)

### `cfilter`

```
#include "strerror.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](connect_c_docs.md)

### `cfilters`

```
#include "strerror.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](connect_c_docs.md)

### `cft`

```
      continue;
    baller->result = baller->cf->cft->do_shutdown(baller->cf, data, &bdone);
    if(baller->result || bdone)
```

[↑ Back to docs](connect_c_docs.md)

### `chain`

```
  if(baller && baller->cf) {
    Curl_conn_cf_discard_chain(&baller->cf, data);
  }
```

[↑ Back to docs](connect_c_docs.md)

### `char`

```
bool Curl_addr2string(struct sockaddr *sa, curl_socklen_t salen,
                      char *addr, int *port)
{
```

[↑ Back to docs](connect_c_docs.md)

### `check`

```
 * elapsed.
 * @param data the transfer to check on
 * @param nowp timestamp to use for calculation, NULL to use Curl_now()
```

[↑ Back to docs](connect_c_docs.md)

### `checked`

```
  if(data->set.timeout <= 0 && !duringconnect)
    return 0; /* no timeout in place or checked, return "no limit" */

```

[↑ Back to docs](connect_c_docs.md)

### `checks`

```
/*
 * is_connected() checks if the socket has connected.
 */
```

[↑ Back to docs](connect_c_docs.md)

### `close`

```
{
  /* close if a connection, or a stream that is not multiplexed. */
  /* This function will be called both before and after this connection is
```

[↑ Back to docs](connect_c_docs.md)

### `closeit`

```
     associated with a transfer. */
  bool closeit, is_multiplex;
  DEBUGASSERT(conn);
```

[↑ Back to docs](connect_c_docs.md)

### `closure`

```
/*
 * Curl_conncontrol() marks streams or connection for closure.
 */
```

[↑ Back to docs](connect_c_docs.md)

### `code`

```
  else if((bit)closeit != conn->bits.close) {
    conn->bits.close = closeit; /* the only place in the source code that
                              ...
```

[↑ Back to docs](connect_c_docs.md)

### `complete`

```
  const char *name;
  const struct Curl_addrinfo *first; /* complete address list, not owned */
  const struct Curl_addrinfo *addr;  /* List of addres...
```

[↑ Back to docs](connect_c_docs.md)

### `configuration`

```
 * address information to connect on ip families based on connection
 * configuration.
 * @param pcf        output, the created cfilter
```

[↑ Back to docs](connect_c_docs.md)

### `conn`

```
#include "cfilters.h"
#include "connect.h"
#include "cf-haproxy.h"
```

[↑ Back to docs](connect_c_docs.md)

### `conn_cache`

```
                           & (1<< CURL_LOCK_DATA_CONNECT))?
                           &data->share->conn_cache:
                           data->mult...
```

[↑ Back to docs](connect_c_docs.md)

### `conn_is_conn`

```

static int conn_is_conn(struct Curl_easy *data,
                        struct connectdata *conn, void *param)
```

[↑ Back to docs](connect_c_docs.md)

### `conn_protocol`

```
  data->info.conn_scheme = conn->handler->scheme;
  /* conn_protocol can only provide "old" protocols */
  data->info.conn_protocol = (conn->handler->...
```

[↑ Back to docs](connect_c_docs.md)

### `conn_remote_port`

```
  data->info.conn_protocol = (conn->handler->protocol) & CURLPROTO_MASK;
  data->info.conn_remote_port = conn->remote_port;
  data->info.used_proxy =
```

[↑ Back to docs](connect_c_docs.md)

### `conn_scheme`

```
  }
  data->info.conn_scheme = conn->handler->scheme;
  /* conn_protocol can only provide "old" protocols */
```

[↑ Back to docs](connect_c_docs.md)

### `conn_to_host`

```
#endif
    if(conn->bits.conn_to_host)
      hostname = conn->conn_to_host.name;
```

[↑ Back to docs](connect_c_docs.md)

### `conncache`

```
#include "warnless.h"
#include "conncache.h"
#include "multihandle.h"
```

[↑ Back to docs](connect_c_docs.md)

### `connect`

```
#include "cfilters.h"
#include "connect.h"
#include "cf-haproxy.h"
```

[↑ Back to docs](connect_c_docs.md)

### `connect_sub_chain`

```
  /* connect current sub-chain */
connect_sub_chain:
  if(cf->next && !cf->next->connected) {
```

[↑ Back to docs](connect_c_docs.md)

### `connectdata`

```

timediff_t Curl_shutdown_timeleft(struct connectdata *conn, int sockindex,
                                  struct curltime *nowp)
```

[↑ Back to docs](connect_c_docs.md)

### `connected`

```
  BIT(is_done);                      /* out of addresses/time */
  BIT(connected);                    /* cf has connected */
  BIT(shutdown);         ...
```

[↑ Back to docs](connect_c_docs.md)

### `connecting`

```
  cf_ip_connect_create *cf_create;   /* for creating cf */
  struct Curl_cfilter *cf;           /* current sub-cfilter connecting */
  struct eyeballe...
```

[↑ Back to docs](connect_c_docs.md)

### `connection`

```
 * Curl_timeleft() returns the amount of milliseconds left allowed for the
 * transfer/connection. If the value is 0, there is no timeout (ie there is...
```

[↑ Back to docs](connect_c_docs.md)

### `connection_id`

```
  (void)data;
  if(conn->connection_id == f->id_tofind) {
    f->found = conn;
```

[↑ Back to docs](connect_c_docs.md)

### `connections`

```

  /* Check if any of the conn->tempsock we use for establishing connections
   * succeeded and, if so, close any ongoing other ones.
```

[↑ Back to docs](connect_c_docs.md)

### `connects`

```
        Curl_verboseconnect(data, cf->conn, cf->sockindex);
        data->info.numconnects++; /* to track the # of connections made */
      }
```

[↑ Back to docs](connect_c_docs.md)

### `connecttimeout`

```
  if(duringconnect) {
    timediff_t ctimeout_ms = (data->set.connecttimeout > 0) ?
      data->set.connecttimeout : DEFAULT_CONNECT_TIMEOUT;
```

[↑ Back to docs](connect_c_docs.md)

### `connfind`

```

struct connfind {
  curl_off_t id_tofind;
```

[↑ Back to docs](connect_c_docs.md)

### `connp`

```
curl_socket_t Curl_getconnectinfo(struct Curl_easy *data,
                                  struct connectdata **connp)
{
```

[↑ Back to docs](connect_c_docs.md)

### `const`

```

static const struct Curl_addrinfo *
addr_first_match(const struct Curl_addrinfo *addr, int family)
```

[↑ Back to docs](connect_c_docs.md)

### `continue`

```
    if(!conn->shutdown.start[i].tv_sec)
      continue;
    if(!nowp) {
```

[↑ Back to docs](connect_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](connect_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](connect_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](connect_c_docs.md)

### `cot`

```
   * If transport is QUIC, we need to shutdown the ongoing 'other'
   * cot ballers in a QUIC appropriate way. */
evaluate:
```

[↑ Back to docs](connect_c_docs.md)

### `could`

```
 * Will return CURLE_OK on the first address where a socket
 * could be created and the non-blocking connect started.
 * Returns error when all remain...
```

[↑ Back to docs](connect_c_docs.md)

### `create`

```
 * job walking the matching addr infos, creating a sub-cfilter with the
 * provided method `cf_create` and running setup/connect on it.
 */
```

[↑ Back to docs](connect_c_docs.md)

### `created`

```
 * Will return CURLE_OK on the first address where a socket
 * could be created and the non-blocking connect started.
 * Returns error when all remain...
```

[↑ Back to docs](connect_c_docs.md)

### `creating`

```
/**
 * job walking the matching addr infos, creating a sub-cfilter with the
 * provided method `cf_create` and running setup/connect on it.
```

[↑ Back to docs](connect_c_docs.md)

### `creation`

```
 * @param pcf        output, the created cfilter
 * @param data       easy handle used in creation
 * @param conn       connection the filter is creat...
```

[↑ Back to docs](connect_c_docs.md)

### `criteria`

```

  /* We found no address that matches our criteria, we cannot connect */
  if(!addr0) {
```

[↑ Back to docs](connect_c_docs.md)

### `ctimeleft_ms`

```
  timediff_t timeleft_ms = 0;
  timediff_t ctimeleft_ms = 0;
  struct curltime now;
```

[↑ Back to docs](connect_c_docs.md)

### `ctimeout_ms`

```
  if(duringconnect) {
    timediff_t ctimeout_ms = (data->set.connecttimeout > 0) ?
      data->set.connecttimeout : DEFAULT_CONNECT_TIMEOUT;
```

[↑ Back to docs](connect_c_docs.md)

### `ctrl`

```
void Curl_conncontrol(struct connectdata *conn,
                      int ctrl /* see defines in header */
#if defined(DEBUGBUILD) && !defined(CURL_DI...
```

[↑ Back to docs](connect_c_docs.md)

### `ctx`

```

struct cf_he_ctx {
  int transport;
```

[↑ Back to docs](connect_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](connect_c_docs.md)

### `curl_easy_perform`

```
  /* this works for an easy handle:
   * - that has been used for curl_easy_perform()
   * - that is associated with a multi handle, and whose connect...
```

[↑ Back to docs](connect_c_docs.md)

### `curl_easy_strerror`

```
        Curl_timediff(now, data->progress.t_startsingle),
        curl_easy_strerror(result));

```

[↑ Back to docs](connect_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](connect_c_docs.md)

### `curl_multi_socket_action`

```
     socket gets a different file descriptor, which can prevent bugs when
     the curl_multi_socket_action interface is used with certain select()
  ...
```

[↑ Back to docs](connect_c_docs.md)

### `curl_off_t`

```
struct connfind {
  curl_off_t id_tofind;
  struct connectdata *found;
```

[↑ Back to docs](connect_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](connect_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](connect_c_docs.md)

### `curl_socket_t`

```
 */
curl_socket_t Curl_getconnectinfo(struct Curl_easy *data,
                                  struct connectdata **connp)
```

[↑ Back to docs](connect_c_docs.md)

### `curl_socklen_t`

```
   note it calls Curl_inet_ntop which sets errno on fail, not SOCKERRNO. */
bool Curl_addr2string(struct sockaddr *sa, curl_socklen_t salen,
         ...
```

[↑ Back to docs](connect_c_docs.md)

### `curltime`

```
timediff_t Curl_timeleft(struct Curl_easy *data,
                         struct curltime *nowp,
                         bool duringconnect)
```

[↑ Back to docs](connect_c_docs.md)

### `current`

```
  cf_ip_connect_create *cf_create;   /* for creating cf */
  struct Curl_cfilter *cf;           /* current sub-cfilter connecting */
  struct eyeballe...
```

[↑ Back to docs](connect_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(data->conn);
  if(!nowp) {
```

[↑ Back to docs](connect_c_docs.md)

### `DEBUGBUILD`

```
                      int ctrl /* see defines in header */
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
                      , c...
```

[↑ Back to docs](connect_c_docs.md)

### `DEFAULT_CONNECT_TIMEOUT`

```
    timediff_t ctimeout_ms = (data->set.connecttimeout > 0) ?
      data->set.connecttimeout : DEFAULT_CONNECT_TIMEOUT;
    ctimeleft_ms = ctimeout_ms...
```

[↑ Back to docs](connect_c_docs.md)

### `DEFAULT_SHUTDOWN_TIMEOUT_MS`

```
  data->conn->shutdown.timeout_ms = (data->set.shutdowntimeout > 0) ?
    data->set.shutdowntimeout : DEFAULT_SHUTDOWN_TIMEOUT_MS;
}
```

[↑ Back to docs](connect_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](connect_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](connect_c_docs.md)

### `data`

```

#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](connect_c_docs.md)

### `debugging`

```
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  (void)reason; /* useful for debugging */
#endif
```

[↑ Back to docs](connect_c_docs.md)

### `declare`

```
      if(*connected) {
        /* connected, declare the winner */
        ctx->winner = baller;
```

[↑ Back to docs](connect_c_docs.md)

### `default`

```
#endif
    default:
      break;
```

[↑ Back to docs](connect_c_docs.md)

### `define`

```
#include <linux/tcp.h>
#elif defined(HAVE_NETINET_TCP_H)
#include <netinet/tcp.h>
```

[↑ Back to docs](connect_c_docs.md)

### `defined`

```
#include <linux/tcp.h>
#elif defined(HAVE_NETINET_TCP_H)
#include <netinet/tcp.h>
```

[↑ Back to docs](connect_c_docs.md)

### `defines`

```
void Curl_conncontrol(struct connectdata *conn,
                      int ctrl /* see defines in header */
#if defined(DEBUGBUILD) && !defined(CURL_DI...
```

[↑ Back to docs](connect_c_docs.md)

### `delay`

```
  struct eyeballer *primary;         /* eyeballer this one is backup for */
  timediff_t delay_ms;               /* delay until start */
  struct curl...
```

[↑ Back to docs](connect_c_docs.md)

### `delay_ms`

```
  struct eyeballer *primary;         /* eyeballer this one is backup for */
  timediff_t delay_ms;               /* delay until start */
  struct curl...
```

[↑ Back to docs](connect_c_docs.md)

### `delayed`

```
  if(addr1) {
    /* second one gets a delayed start */
    result = eyeballer_new(&ctx->baller[1], ctx->cf_create, addr1, ai_family1,
```

[↑ Back to docs](connect_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](connect_c_docs.md)

### `descriptor`

```
  /* Do not close a previous cfilter yet to ensure that the next IP's
     socket gets a different file descriptor, which can prevent bugs when
     t...
```

[↑ Back to docs](connect_c_docs.md)

### `destroy`

```

static void cf_he_destroy(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](connect_c_docs.md)

### `detached`

```
   * - that is associated with a multi handle, and whose connection
   *   was detached with CURLOPT_CONNECT_ONLY
   */
```

[↑ Back to docs](connect_c_docs.md)

### `different`

```
  /* The duration of a connect and the total transfer are calculated from two
     different time-stamps. It can end up with the total timeout being r...
```

[↑ Back to docs](connect_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](connect_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](connect_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](connect_c_docs.md)

### `dms`

```
      *pres1 = reply_ms;
      CURL_TRC_CF(data, cf, "query connect reply: %dms", *pres1);
      return CURLE_OK;
```

[↑ Back to docs](connect_c_docs.md)

### `do_close`

```
  if(cf->next) {
    cf->next->cft->do_close(cf->next, data);
    Curl_conn_cf_discard_chain(&cf->next, data);
```

[↑ Back to docs](connect_c_docs.md)

### `do_shutdown`

```
      continue;
    baller->result = baller->cf->cft->do_shutdown(baller->cf, data, &bdone);
    if(baller->result || bdone)
```

[↑ Back to docs](connect_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](connect_c_docs.md)

### `does`

```
/*
 * Connect to the given host with timeout, proxy or remote does not matter.
 * There might be more than one IP address to try out.
```

[↑ Back to docs](connect_c_docs.md)

### `done`

```
  BIT(has_started);                  /* attempts have started */
  BIT(is_done);                      /* out of addresses/time */
  BIT(connected);   ...
```

[↑ Back to docs](connect_c_docs.md)

### `down`

```

void Curl_shutdown_start(struct Curl_easy *data, int sockindex,
                         struct curltime *nowp)
```

[↑ Back to docs](connect_c_docs.md)

### `duration`

```

  /* The duration of a connect and the total transfer are calculated from two
     different time-stamps. It can end up with the total timeout being ...
```

[↑ Back to docs](connect_c_docs.md)

### `duringconnect`

```
 * @param nowp timestamp to use for calculation, NULL to use Curl_now()
 * @param duringconnect TRUE iff connect timeout is also taken into account.
 ...
```

[↑ Back to docs](connect_c_docs.md)


## E

### `EAFNOSUPPORT`

```
  *port = 0;
  errno = EAFNOSUPPORT;
  return FALSE;
```

[↑ Back to docs](connect_c_docs.md)

### `ETIMEDOUT`

```
              "ms, move on!", baller->name, baller->timeoutms);
#if defined(ETIMEDOUT)
        baller->error = ETIMEDOUT;
```

[↑ Back to docs](connect_c_docs.md)

### `EXPIRE_DNS_PER_NAME`

```
                          NULL, 0, /* no primary/delay, start now */
                          timeout_ms,  EXPIRE_DNS_PER_NAME);
  if(result)
```

[↑ Back to docs](connect_c_docs.md)

### `EXPIRE_DNS_PER_NAME2`

```
                            data->set.happy_eyeballs_timeout,
                            timeout_ms,  EXPIRE_DNS_PER_NAME2);
    if(result)
```

[↑ Back to docs](connect_c_docs.md)

### `EXPIRE_HAPPY_EYEBALLS`

```
    Curl_expire(data, data->set.happy_eyeballs_timeout,
                EXPIRE_HAPPY_EYEBALLS);
  }
```

[↑ Back to docs](connect_c_docs.md)

### `EXPIRE_RUN_NOW`

```
        ++ongoing;
        Curl_expire(data, 0, EXPIRE_RUN_NOW);
      }
```

[↑ Back to docs](connect_c_docs.md)

### `EYEBALLS`

```
    Curl_expire(data, data->set.happy_eyeballs_timeout,
                EXPIRE_HAPPY_EYEBALLS);
  }
```

[↑ Back to docs](connect_c_docs.md)

### `each`

```
  /* The duration of a connect and the total transfer are calculated from two
     different time-stamps. It can end up with the total timeout being r...
```

[↑ Back to docs](connect_c_docs.md)

### `easy`

```
 */
timediff_t Curl_timeleft(struct Curl_easy *data,
                         struct curltime *nowp,
```

[↑ Back to docs](connect_c_docs.md)

### `easy_pollset`

```
                                  struct Curl_easy *data,
                                  struct easy_pollset *ps)
{
```

[↑ Back to docs](connect_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](connect_c_docs.md)

### `elapsed`

```
 * infinite time left). If the value is negative, the timeout time has already
 * elapsed.
 * @param data the transfer to check on
```

[↑ Back to docs](connect_c_docs.md)

### `elif`

```
#include <linux/tcp.h>
#elif defined(HAVE_NETINET_TCP_H)
#include <netinet/tcp.h>
```

[↑ Back to docs](connect_c_docs.md)

### `else`

```
    data->info.primary = *ip;
  else {
    memset(&data->info.primary, 0, sizeof(data->info.primary));
```

[↑ Back to docs](connect_c_docs.md)

### `encryption`

```
        failf(data, "haproxy protocol not support with SSL "
              "encryption in place (QUIC?)");
        return CURLE_UNSUPPORTED_PROTOCOL;
```

[↑ Back to docs](connect_c_docs.md)

### `end`

```
#include <netinet/in.h> /* <netinet/tcp.h> may need it */
#endif
#ifdef HAVE_SYS_UN_H
```

[↑ Back to docs](connect_c_docs.md)

### `endif`

```
#include <netinet/in.h> /* <netinet/tcp.h> may need it */
#endif
#ifdef HAVE_SYS_UN_H
```

[↑ Back to docs](connect_c_docs.md)

### `ensure`

```

  /* Do not close a previous cfilter yet to ensure that the next IP's
     socket gets a different file descriptor, which can prevent bugs when
```

[↑ Back to docs](connect_c_docs.md)

### `entire`

```
     before the connect timeout expires and we must acknowledge whichever
     timeout that is reached first. The total timeout is set per entire
    ...
```

[↑ Back to docs](connect_c_docs.md)

### `entry`

```
  cf_ip_connect_create *cf_create;
  const struct Curl_dns_entry *remotehost;
  cf_connect_state state;
```

[↑ Back to docs](connect_c_docs.md)

### `enum`

```

typedef enum {
  SCFST_INIT,
```

[↑ Back to docs](connect_c_docs.md)

### `errno`

```
/* retrieves ip address and port from a sockaddr structure.
   note it calls Curl_inet_ntop which sets errno on fail, not SOCKERRNO. */
bool Curl_addr...
```

[↑ Back to docs](connect_c_docs.md)

### `error`

```
#include "if2ip.h"
#include "strerror.h"
#include "cfilters.h"
```

[↑ Back to docs](connect_c_docs.md)

### `errors`

```
 * Note that even on connect fail it returns CURLE_OK, but with 'sock' set to
 * CURL_SOCKET_BAD. Other errors will however return proper errors.
 */
```

[↑ Back to docs](connect_c_docs.md)

### `establishing`

```

  /* Check if any of the conn->tempsock we use for establishing connections
   * succeeded and, if so, close any ongoing other ones.
```

[↑ Back to docs](connect_c_docs.md)

### `evaluate`

```
  if(!baller->result &&  !*connected) {
    /* evaluate again */
    baller->result = Curl_conn_cf_connect(baller->cf, data, 0, connected);
```

[↑ Back to docs](connect_c_docs.md)

### `even`

```
 *
 * Note that even on connect fail it returns CURLE_OK, but with 'sock' set to
 * CURL_SOCKET_BAD. Other errors will however return proper errors.
```

[↑ Back to docs](connect_c_docs.md)

### `exists`

```
/* Used within the multi interface. Try next IP address, returns error if no
   more address exists or error */
static CURLcode baller_start_next(stru...
```

[↑ Back to docs](connect_c_docs.md)

### `expire_id`

```
  timediff_t timeoutms;              /* timeout for current attempt */
  expire_id timeout_id;              /* ID for Curl_expire() */
  CURLcode resu...
```

[↑ Back to docs](connect_c_docs.md)

### `expired`

```
  }
  /* return minimal time left or max amount already expired */
  return (ctimeleft_ms < timeleft_ms)? ctimeleft_ms : timeleft_ms;
```

[↑ Back to docs](connect_c_docs.md)

### `expires`

```
     different time-stamps. It can end up with the total timeout being reached
     before the connect timeout expires and we must acknowledge whichev...
```

[↑ Back to docs](connect_c_docs.md)

### `expiry`

```
    if(!timeleft_ms)
      timeleft_ms = -1; /* 0 is "no limit", fake 1 ms expiry */
    if(!duringconnect)
```

[↑ Back to docs](connect_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](connect_c_docs.md)

### `extract`

```
/*
 * Used to extract socket and connectdata struct for the most recent
 * transfer on the given Curl_easy.
```

[↑ Back to docs](connect_c_docs.md)

### `eyeball`

```
 */
struct eyeballer {
  const char *name;
```

[↑ Back to docs](connect_c_docs.md)

### `eyeballer`

```
 */
struct eyeballer {
  const char *name;
```

[↑ Back to docs](connect_c_docs.md)

### `eyeballer_new`

```

static CURLcode eyeballer_new(struct eyeballer **pballer,
                              cf_ip_connect_create *cf_create,
```

[↑ Back to docs](connect_c_docs.md)

### `eyeballers`

```
  /* all ballers have failed to connect. */
  CURL_TRC_CF(data, cf, "all eyeballers failed");
  result = CURLE_COULDNT_CONNECT;
```

[↑ Back to docs](connect_c_docs.md)


## F

### `FALLTHROUGH`

```
      ctx->state = SCFST_WAITING;
      FALLTHROUGH();
    case SCFST_WAITING:
```

[↑ Back to docs](connect_c_docs.md)

### `FALSE`

```
  errno = EAFNOSUPPORT;
  return FALSE;
}
```

[↑ Back to docs](connect_c_docs.md)

### `FIRSTSOCKET`

```
      *connp = c;
    return c->sock[FIRSTSOCKET];
  }
```

[↑ Back to docs](connect_c_docs.md)

### `Failed`

```

  failf(data, "Failed to connect to %s port %u after "
        "%" CURL_FORMAT_TIMEDIFF_T " ms: %s",
```

[↑ Back to docs](connect_c_docs.md)

### `fail`

```
/* retrieves ip address and port from a sockaddr structure.
   note it calls Curl_inet_ntop which sets errno on fail, not SOCKERRNO. */
bool Curl_addr...
```

[↑ Back to docs](connect_c_docs.md)

### `failed`

```
  if(result) {
    CURL_TRC_CF(data, cf, "%s failed", baller->name);
    baller_close(baller, data);
```

[↑ Back to docs](connect_c_docs.md)

### `failf`

```
  if((ongoing || not_started) && Curl_timeleft(data, &now, TRUE) < 0) {
    failf(data, "Connection timeout after %" CURL_FORMAT_CURL_OFF_T " ms",
   ...
```

[↑ Back to docs](connect_c_docs.md)

### `fails`

```

  /* shutdown all ballers that have not done so already. If one fails,
   * continue shutting down others until all are shutdown. */
```

[↑ Back to docs](connect_c_docs.md)

### `failure`

```
 *
 * The returned socket will be CURL_SOCKET_BAD in case of failure!
 */
```

[↑ Back to docs](connect_c_docs.md)

### `fake`

```
    if(!timeleft_ms)
      timeleft_ms = -1; /* 0 is "no limit", fake 1 ms expiry */
    if(!duringconnect)
```

[↑ Back to docs](connect_c_docs.md)

### `families`

```
   * to the address family (e.g. IPV6 might not work at all ), we want
   * the 2 connect attempt ballers to try different families, if possible.
   *
```

[↑ Back to docs](connect_c_docs.md)

### `family`

```
static const struct Curl_addrinfo *
addr_first_match(const struct Curl_addrinfo *addr, int family)
{
```

[↑ Back to docs](connect_c_docs.md)

### `fcntl`

```
#ifdef HAVE_FCNTL_H
#include <fcntl.h>
#endif
```

[↑ Back to docs](connect_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](connect_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](connect_c_docs.md)

### `filter`

```
#include "strerror.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](connect_c_docs.md)

### `filters`

```
#include "strerror.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](connect_c_docs.md)

### `find`

```

struct connfind {
  curl_off_t id_tofind;
```

[↑ Back to docs](connect_c_docs.md)

### `first`

```
     before the connect timeout expires and we must acknowledge whichever
     timeout that is reached first. The total timeout is set per entire
    ...
```

[↑ Back to docs](connect_c_docs.md)

### `flags`

```
        || (ctx->ssl_mode != CURL_CF_SSL_DISABLE
           && cf->conn->handler->flags & PROTOPT_SSL)) /* we want SSL */
       && !Curl_conn_is_ssl(...
```

[↑ Back to docs](connect_c_docs.md)

### `for`

```
#ifdef HAVE_SYS_UN_H
#include <sys/un.h> /* for sockaddr_un */
#endif
```

[↑ Back to docs](connect_c_docs.md)

### `found`

```
  curl_off_t id_tofind;
  struct connectdata *found;
};
```

[↑ Back to docs](connect_c_docs.md)

### `free`

```
#include "select.h"
#include "url.h" /* for Curl_safefree() */
#include "multiif.h"
```

[↑ Back to docs](connect_c_docs.md)

### `from`

```

  /* The duration of a connect and the total transfer are calculated from two
     different time-stamps. It can end up with the total timeout being ...
```

[↑ Back to docs](connect_c_docs.md)

### `function`

```
  /* close if a connection, or a stream that is not multiplexed. */
  /* This function will be called both before and after this connection is
     as...
```

[↑ Back to docs](connect_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](connect_c_docs.md)


## G

### `Get`

```

  /* Get the first address in the list that matches the family,
   * this might give NULL, if we do not have any matches. */
```

[↑ Back to docs](connect_c_docs.md)

### `general`

```
    if(!timeleft_ms)
      return ctimeleft_ms; /* no general timeout, this is it */
  }
```

[↑ Back to docs](connect_c_docs.md)

### `get`

```
 */
curl_socket_t Curl_getconnectinfo(struct Curl_easy *data,
                                  struct connectdata **connp)
```

[↑ Back to docs](connect_c_docs.md)

### `get_cf_create`

```

static cf_ip_connect_create *get_cf_create(int transport)
{
```

[↑ Back to docs](connect_c_docs.md)

### `get_max_baller_time`

```

static struct curltime get_max_baller_time(struct Curl_cfilter *cf,
                                          struct Curl_easy *data,
```

[↑ Back to docs](connect_c_docs.md)

### `gets`

```
  /* Do not close a previous cfilter yet to ensure that the next IP's
     socket gets a different file descriptor, which can prevent bugs when
     t...
```

[↑ Back to docs](connect_c_docs.md)

### `give`

```
 * Used to extract socket and connectdata struct for the most recent
 * transfer on the given Curl_easy.
 *
```

[↑ Back to docs](connect_c_docs.md)

### `given`

```
 * Used to extract socket and connectdata struct for the most recent
 * transfer on the given Curl_easy.
 *
```

[↑ Back to docs](connect_c_docs.md)

### `goto`

```
  if(result)
    goto out;

```

[↑ Back to docs](connect_c_docs.md)


## H

### `HAPPY`

```
    Curl_expire(data, data->set.happy_eyeballs_timeout,
                EXPIRE_HAPPY_EYEBALLS);
  }
```

[↑ Back to docs](connect_c_docs.md)

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](connect_c_docs.md)

### `HAVE_FCNTL_H`

```
#endif
#ifdef HAVE_FCNTL_H
#include <fcntl.h>
```

[↑ Back to docs](connect_c_docs.md)

### `HAVE_LINUX_TCP_H`

```
#endif
#ifdef HAVE_LINUX_TCP_H
#include <linux/tcp.h>
```

[↑ Back to docs](connect_c_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](connect_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h> /* <netinet/tcp.h> may need it */
```

[↑ Back to docs](connect_c_docs.md)

### `HAVE_NETINET_TCP_H`

```
#include <linux/tcp.h>
#elif defined(HAVE_NETINET_TCP_H)
#include <netinet/tcp.h>
```

[↑ Back to docs](connect_c_docs.md)

### `HAVE_SYS_IOCTL_H`

```
#endif
#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
```

[↑ Back to docs](connect_c_docs.md)

### `HAVE_SYS_UN_H`

```
#endif
#ifdef HAVE_SYS_UN_H
#include <sys/un.h> /* for sockaddr_un */
```

[↑ Back to docs](connect_c_docs.md)

### `handle`

```
#include "conncache.h"
#include "multihandle.h"
#include "share.h"
```

[↑ Back to docs](connect_c_docs.md)

### `handler`

```
  }
  data->info.conn_scheme = conn->handler->scheme;
  /* conn_protocol can only provide "old" protocols */
```

[↑ Back to docs](connect_c_docs.md)

### `happy`

```
                            /* or start this delayed */
                            data->set.happy_eyeballs_timeout,
                            time...
```

[↑ Back to docs](connect_c_docs.md)

### `happy_eyeballs_timeout`

```
                            /* or start this delayed */
                            data->set.happy_eyeballs_timeout,
                            time...
```

[↑ Back to docs](connect_c_docs.md)

### `haproxy`

```
#include "connect.h"
#include "cf-haproxy.h"
#include "cf-https-connect.h"
```

[↑ Back to docs](connect_c_docs.md)

### `haproxyprotocol`

```
#if !defined(CURL_DISABLE_PROXY)
    if(data->set.haproxyprotocol) {
      if(Curl_conn_is_ssl(cf->conn, cf->sockindex)) {
```

[↑ Back to docs](connect_c_docs.md)

### `hard`

```
  BIT(shutdown);                     /* cf has shutdown */
  BIT(inconclusive);                 /* connect was not a hard failure, we
                ...
```

[↑ Back to docs](connect_c_docs.md)

### `has`

```
 * transfer/connection. If the value is 0, there is no timeout (ie there is
 * infinite time left). If the value is negative, the timeout time has alr...
```

[↑ Back to docs](connect_c_docs.md)

### `has_data_pending`

```
  if(cf->connected)
    return cf->next->cft->has_data_pending(cf->next, data);

```

[↑ Back to docs](connect_c_docs.md)

### `has_started`

```
  BIT(rewinded);                     /* if we rewinded the addr list */
  BIT(has_started);                  /* attempts have started */
  BIT(is_done...
```

[↑ Back to docs](connect_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](connect_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](connect_c_docs.md)

### `header`

```
void Curl_conncontrol(struct connectdata *conn,
                      int ctrl /* see defines in header */
#if defined(DEBUGBUILD) && !defined(CURL_DI...
```

[↑ Back to docs](connect_c_docs.md)

### `held`

```
  }
  /* release any resources held in state */
  Curl_safefree(ctx);
```

[↑ Back to docs](connect_c_docs.md)

### `host`

```
  cf_ip_connect_create *cf_create;
  const struct Curl_dns_entry *remotehost;
  cf_connect_state state;
```

[↑ Back to docs](connect_c_docs.md)

### `hostname`

```
  int ongoing, not_started;
  const char *hostname;

```

[↑ Back to docs](connect_c_docs.md)

### `how`

```

/* when there are more than one IP address left to use, this macro returns how
   much of the given timeout to spend on *this* attempt */
```

[↑ Back to docs](connect_c_docs.md)

### `however`

```
 * Note that even on connect fail it returns CURLE_OK, but with 'sock' set to
 * CURL_SOCKET_BAD. Other errors will however return proper errors.
 */
```

[↑ Back to docs](connect_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](connect_c_docs.md)

### `http_proxy`

```
#include "vquic/vquic.h" /* for quic cfilters */
#include "http_proxy.h"
#include "socks.h"
```

[↑ Back to docs](connect_c_docs.md)

### `httpproxy`

```
    hostname = conn->socks_proxy.host.name;
  else if(conn->bits.httpproxy)
    hostname = conn->http_proxy.host.name;
```

[↑ Back to docs](connect_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](connect_c_docs.md)


## I

### `IPV6`

```
  struct sockaddr_in *si = NULL;
#ifdef USE_IPV6
  struct sockaddr_in6 *si6 = NULL;
```

[↑ Back to docs](connect_c_docs.md)

### `IS_HTTPS_PROXY`

```
#ifdef USE_SSL
    if(IS_HTTPS_PROXY(cf->conn->http_proxy.proxytype)
       && !Curl_conn_is_ssl(cf->conn, cf->sockindex)) {
```

[↑ Back to docs](connect_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](connect_c_docs.md)

### `Initiate`

```
/*
 * Initiate a connect attempt walk.
 *
```

[↑ Back to docs](connect_c_docs.md)

### `Install`

```
        DEBUGASSERT(ctx->winner->cf->connected);
        /* we have a winner. Install and activate it.
         * close/free all others. */
```

[↑ Back to docs](connect_c_docs.md)

### `id_tofind`

```
struct connfind {
  curl_off_t id_tofind;
  struct connectdata *found;
```

[↑ Back to docs](connect_c_docs.md)

### `if2ip`

```
#include "sendf.h"
#include "if2ip.h"
#include "strerror.h"
```

[↑ Back to docs](connect_c_docs.md)

### `ifdef`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h> /* <netinet/tcp.h> may need it */
```

[↑ Back to docs](connect_c_docs.md)

### `iff`

```
 * @param nowp timestamp to use for calculation, NULL to use Curl_now()
 * @param duringconnect TRUE iff connect timeout is also taken into account.
 ...
```

[↑ Back to docs](connect_c_docs.md)

### `ifndef`

```

#ifndef ARRAYSIZE
#define ARRAYSIZE(A) (sizeof(A)/sizeof((A)[0]))
```

[↑ Back to docs](connect_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](connect_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](connect_c_docs.md)

### `inconclusive`

```
  BIT(shutdown);                     /* cf has shutdown */
  BIT(inconclusive);                 /* connect was not a hard failure, we
                ...
```

[↑ Back to docs](connect_c_docs.md)

### `inet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h> /* <netinet/tcp.h> may need it */
#endif
```

[↑ Back to docs](connect_c_docs.md)

### `inet_ntop`

```
#include "sockaddr.h" /* required for Curl_sockaddr_storage */
#include "inet_ntop.h"
#include "inet_pton.h"
```

[↑ Back to docs](connect_c_docs.md)

### `inet_pton`

```
#include "inet_ntop.h"
#include "inet_pton.h"
#include "vtls/vtls.h" /* for vtsl cfilters */
```

[↑ Back to docs](connect_c_docs.md)

### `infinite`

```
 * transfer/connection. If the value is 0, there is no timeout (ie there is
 * infinite time left). If the value is negative, the timeout time has alr...
```

[↑ Back to docs](connect_c_docs.md)

### `info`

```

/* Copies connection info into the transfer handle to make it available when
   the transfer handle is no longer associated with the connection. */
```

[↑ Back to docs](connect_c_docs.md)

### `infof`

```
      else if(Curl_timediff(*now, baller->started) >= baller->timeoutms) {
        infof(data, "%s connect timeout after %" CURL_FORMAT_TIMEDIFF_T
   ...
```

[↑ Back to docs](connect_c_docs.md)

### `information`

```
 * Create a happy eyeball connection filter that uses the, once resolved,
 * address information to connect on ip families based on connection
 * conf...
```

[↑ Back to docs](connect_c_docs.md)

### `infos`

```
/**
 * job walking the matching addr infos, creating a sub-cfilter with the
 * provided method `cf_create` and running setup/connect on it.
```

[↑ Back to docs](connect_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](connect_c_docs.md)

### `interface`

```
     socket gets a different file descriptor, which can prevent bugs when
     the curl_multi_socket_action interface is used with certain select()
  ...
```

[↑ Back to docs](connect_c_docs.md)

### `into`

```
 * @param nowp timestamp to use for calculation, NULL to use Curl_now()
 * @param duringconnect TRUE iff connect timeout is also taken into account.
 ...
```

[↑ Back to docs](connect_c_docs.md)

### `ioctl`

```
#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
#endif
```

[↑ Back to docs](connect_c_docs.md)

### `ip_quadruple`

```
void Curl_persistconninfo(struct Curl_easy *data, struct connectdata *conn,
                          struct ip_quadruple *ip)
{
```

[↑ Back to docs](connect_c_docs.md)

### `ip_version`

```
   */
  if(conn->ip_version == CURL_IPRESOLVE_WHATEVER) {
    /* any IP version is allowed */
```

[↑ Back to docs](connect_c_docs.md)

### `ipv4`

```

  baller->name = ((ai_family == AF_INET)? "ipv4" : (
#ifdef USE_IPV6
```

[↑ Back to docs](connect_c_docs.md)

### `ipv6`

```
#ifdef USE_IPV6
                  (ai_family == AF_INET6)? "ipv6" :
#endif
```

[↑ Back to docs](connect_c_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](connect_c_docs.md)

### `is_connected`

```
/*
 * is_connected() checks if the socket has connected.
 */
```

[↑ Back to docs](connect_c_docs.md)

### `is_done`

```
  BIT(has_started);                  /* attempts have started */
  BIT(is_done);                      /* out of addresses/time */
  BIT(connected);   ...
```

[↑ Back to docs](connect_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](connect_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](connect_c_docs.md)

### `List`

```
  const struct Curl_addrinfo *first; /* complete address list, not owned */
  const struct Curl_addrinfo *addr;  /* List of addresses to try, not owne...
```

[↑ Back to docs](connect_c_docs.md)


## M

### `MAX_IPADR_LEN`

```
      if(Curl_inet_ntop(sa->sa_family, &si->sin_addr,
                        addr, MAX_IPADR_LEN)) {
        unsigned short us_port = ntohs(si->sin_p...
```

[↑ Back to docs](connect_c_docs.md)


## N

### `NULL`

```
 * @param data the transfer to check on
 * @param nowp timestamp to use for calculation, NULL to use Curl_now()
 * @param duringconnect TRUE iff conne...
```

[↑ Back to docs](connect_c_docs.md)

### `Need`

```

  /* Need to be first */
  DEBUGASSERT(cf_at);
```

[↑ Back to docs](connect_c_docs.md)

### `Note`

```
 *
 * Note that even on connect fail it returns CURLE_OK, but with 'sock' set to
 * CURL_SOCKET_BAD. Other errors will however return proper errors.
```

[↑ Back to docs](connect_c_docs.md)

### `Nothing`

```

  /* Nothing connected, check the time before we might
   * start new ballers or return ok. */
```

[↑ Back to docs](connect_c_docs.md)


## O

### `Other`

```
 * Note that even on connect fail it returns CURLE_OK, but with 'sock' set to
 * CURL_SOCKET_BAD. Other errors will however return proper errors.
 */
```

[↑ Back to docs](connect_c_docs.md)


## P

### `PROTOPT_SSL`

```
        || (ctx->ssl_mode != CURL_CF_SSL_DISABLE
           && cf->conn->handler->flags & PROTOPT_SSL)) /* we want SSL */
       && !Curl_conn_is_ssl(...
```

[↑ Back to docs](connect_c_docs.md)

### `PROTO_FAMILY_SSH`

```

        if(cf->conn->handler->protocol & PROTO_FAMILY_SSH)
          Curl_pgrsTime(data, TIMER_APPCONNECT); /* we are connected already */
```

[↑ Back to docs](connect_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](connect_c_docs.md)


## Q

### `QUIC`

```
   * and set conn->tempsock to CURL_SOCKET_BAD.
   * If transport is QUIC, we need to shutdown the ongoing 'other'
   * cot ballers in a QUIC appropri...
```

[↑ Back to docs](connect_c_docs.md)


## R

### `Returns`

```
 * could be created and the non-blocking connect started.
 * Returns error when all remaining addresses have been tried.
 */
```

[↑ Back to docs](connect_c_docs.md)


## S

### `SCFST_DONE`

```
  SCFST_WAITING,
  SCFST_DONE
} cf_connect_state;
```

[↑ Back to docs](connect_c_docs.md)

### `SCFST_INIT`

```
typedef enum {
  SCFST_INIT,
  SCFST_WAITING,
```

[↑ Back to docs](connect_c_docs.md)

### `SCFST_WAITING`

```
  SCFST_INIT,
  SCFST_WAITING,
  SCFST_DONE
```

[↑ Back to docs](connect_c_docs.md)

### `SETUP`

```
typedef enum {
  CF_SETUP_INIT,
  CF_SETUP_CNNCT_EYEBALLS,
```

[↑ Back to docs](connect_c_docs.md)

### `SET_SOCKERRNO`

```
        data->state.os_errno = baller->error;
        SET_SOCKERRNO(baller->error);
      }
```

[↑ Back to docs](connect_c_docs.md)

### `SOCKERRNO`

```
/* retrieves ip address and port from a sockaddr structure.
   note it calls Curl_inet_ntop which sets errno on fail, not SOCKERRNO. */
bool Curl_addr...
```

[↑ Back to docs](connect_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](connect_c_docs.md)

### `SSL`

```
  CF_SETUP_CNNCT_HAPROXY,
  CF_SETUP_CNNCT_SSL,
  CF_SETUP_DONE
```

[↑ Back to docs](connect_c_docs.md)

### `Since`

```
   * We try at most 2 at a time, until we either get a connection or
   * run out of addresses to try. Since likelihood of success is tied
   * to the...
```

[↑ Back to docs](connect_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](connect_c_docs.md)

### `Start`

```
/**
 * Start a connection attempt on the current baller address.
 * Will return CURLE_OK on the first address where a socket
```

[↑ Back to docs](connect_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](connect_c_docs.md)

### `Still`

```

  /* Still no cfilter set, apply default. */
  if(!conn->cfilter[sockindex]) {
```

[↑ Back to docs](connect_c_docs.md)


## T

### `TIMEOUT_LARGE`

```
   much of the given timeout to spend on *this* attempt */
#define TIMEOUT_LARGE 600
#define USETIME(ms) ((ms > TIMEOUT_LARGE) ? (ms / 2) : ms)
```

[↑ Back to docs](connect_c_docs.md)

### `TIMER_APPCONNECT`

```
        if(cf->conn->handler->protocol & PROTO_FAMILY_SSH)
          Curl_pgrsTime(data, TIMER_APPCONNECT); /* we are connected already */
        Cur...
```

[↑ Back to docs](connect_c_docs.md)

### `TODO`

```

  (void)blocking; /* TODO: do we want to support this? */
  DEBUGASSERT(ctx);
```

[↑ Back to docs](connect_c_docs.md)

### `TRNSPRT_QUIC`

```
#ifdef USE_HTTP3
  { TRNSPRT_QUIC, Curl_cf_quic_create },
#endif
```

[↑ Back to docs](connect_c_docs.md)

### `TRNSPRT_TCP`

```
struct transport_provider transport_providers[] = {
  { TRNSPRT_TCP, Curl_cf_tcp_create },
#ifdef USE_HTTP3
```

[↑ Back to docs](connect_c_docs.md)

### `TRNSPRT_UDP`

```
#ifndef CURL_DISABLE_TFTP
  { TRNSPRT_UDP, Curl_cf_udp_create },
#endif
```

[↑ Back to docs](connect_c_docs.md)

### `TRNSPRT_UNIX`

```
#ifdef USE_UNIX_SOCKETS
  { TRNSPRT_UNIX, Curl_cf_unix_create },
#endif
```

[↑ Back to docs](connect_c_docs.md)

### `TRUE`

```
 * @param nowp timestamp to use for calculation, NULL to use Curl_now()
 * @param duringconnect TRUE iff connect timeout is also taken into account.
 ...
```

[↑ Back to docs](connect_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](connect_c_docs.md)

### `There`

```
 * Connect to the given host with timeout, proxy or remote does not matter.
 * There might be more than one IP address to try out.
 */
```

[↑ Back to docs](connect_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](connect_c_docs.md)

### `Transfer`

```
   * succeeded and, if so, close any ongoing other ones.
   * Transfer the successful conn->tempsock to conn->sock[sockindex]
   * and set conn->temps...
```

[↑ Back to docs](connect_c_docs.md)

### `Try`

```

/* Used within the multi interface. Try next IP address, returns error if no
   more address exists or error */
```

[↑ Back to docs](connect_c_docs.md)


## U

### `UNITTESTS`

```
static
#ifndef UNITTESTS
const
```

[↑ Back to docs](connect_c_docs.md)

### `USETIME`

```
#define TIMEOUT_LARGE 600
#define USETIME(ms) ((ms > TIMEOUT_LARGE) ? (ms / 2) : ms)

```

[↑ Back to docs](connect_c_docs.md)

### `USE_HTTP3`

```
  { TRNSPRT_TCP, Curl_cf_tcp_create },
#ifdef USE_HTTP3
  { TRNSPRT_QUIC, Curl_cf_quic_create },
```

[↑ Back to docs](connect_c_docs.md)

### `USE_HYPER`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(USE_HYPER)
  if(!conn->cfilter[sockindex] &&
```

[↑ Back to docs](connect_c_docs.md)

### `USE_IPV6`

```
  struct sockaddr_in *si = NULL;
#ifdef USE_IPV6
  struct sockaddr_in6 *si6 = NULL;
```

[↑ Back to docs](connect_c_docs.md)

### `USE_SSL`

```
  if(ctx->state < CF_SETUP_CNNCT_HTTP_PROXY && cf->conn->bits.httpproxy) {
#ifdef USE_SSL
    if(IS_HTTPS_PROXY(cf->conn->http_proxy.proxytype)
```

[↑ Back to docs](connect_c_docs.md)

### `USE_UNIX_SOCKETS`

```
#endif
#ifdef USE_UNIX_SOCKETS
  { TRNSPRT_UNIX, Curl_cf_unix_create },
```

[↑ Back to docs](connect_c_docs.md)

### `Used`

```
/*
 * Used to extract socket and connectdata struct for the most recent
 * transfer on the given Curl_easy.
```

[↑ Back to docs](connect_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](connect_c_docs.md)

### `WIN32_SOCKADDR_UN`

```
#endif
#if (defined(HAVE_SYS_UN_H) || defined(WIN32_SOCKADDR_UN)) && defined(AF_UNIX)
  struct sockaddr_un *su = NULL;
```

[↑ Back to docs](connect_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](connect_c_docs.md)

### `WSAETIMEDOUT`

```

#ifdef WSAETIMEDOUT
  if(WSAETIMEDOUT == data->state.os_errno)
```

[↑ Back to docs](connect_c_docs.md)

### `Will`

```
 * Start a connection attempt on the current baller address.
 * Will return CURLE_OK on the first address where a socket
 * could be created and the n...
```

[↑ Back to docs](connect_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](connect_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
