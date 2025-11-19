# Keywords Index: cf-socket.c

**Source:** `third_party/curl/lib/cf-socket.c`
**Total Keywords:** 500

---


## A

### `ACCEPT`

```
struct Curl_cftype Curl_cft_tcp_accept = {
  "TCP-ACCEPT",
  CF_TYPE_IP_CONNECT,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `AF_INET`

```
#if defined(USE_IPV6) && defined(HAVE_SOCKADDR_IN6_SIN6_SCOPE_ID)
  if(data->conn->scope_id && (addr->family == AF_INET6)) {
    struct sockaddr_in6 *...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `AF_INET6`

```
#if defined(USE_IPV6) && defined(HAVE_SOCKADDR_IN6_SIN6_SCOPE_ID)
  if(data->conn->scope_id && (addr->family == AF_INET6)) {
    struct sockaddr_in6 *...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-socket_c_docs.md)

### `API`

```
  /*
   * The Curl_sockaddr_ex structure is basically libcurl's external API
   * curl_sockaddr structure with enough space available to directly hold
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Assign`

```
/**
 * Assign the address `ai` to the Curl_sockaddr_ex `dest` and
 * set the transport used.
```

[↑ Back to docs](cf-socket_c_docs.md)

### `abort`

```
    * information is passed to the callback. Depending on this information the
    * callback may opt to abort the connection, this is indicated retur...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `about`

```
  if(conn)
    /* tell the multi-socket code about this */
    Curl_multi_closed(data, sock);
```

[↑ Back to docs](cf-socket_c_docs.md)

### `above`

```
   Windows. Following function trying to detect OS version and skips
   SO_SNDBUF adjustment for Windows Vista and above.
*/
```

[↑ Back to docs](cf-socket_c_docs.md)

### `accepted`

```
  BIT(got_first_byte);               /* if first byte was received */
  BIT(accepted);                     /* socket was accepted, not connected */
  ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `accepted_set`

```

CURLcode Curl_conn_tcp_accepted_set(struct Curl_easy *data,
                                    struct connectdata *conn,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `accurate`

```
  cf_socket_shutdown,
  cf_socket_get_host,              /* TODO: not accurate */
  cf_socket_adjust_pollset,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `activate`

```
  if(data->set.fsockopt) {
    /* activate callback for setting socket options */
    Curl_set_in_callback(data, true);
```

[↑ Back to docs](cf-socket_c_docs.md)

### `active`

```
  BIT(sock_connected);               /* socket is "connected", e.g. in UDP */
  BIT(active);
};
```

[↑ Back to docs](cf-socket_c_docs.md)

### `acts`

```
 * Windows Vista and later: default is on;
 * DragonFly BSD: acts like off, and dummy setting;
 * OpenBSD and earlier Windows: unsupported.
```

[↑ Back to docs](cf-socket_c_docs.md)

### `actually`

```
    * the callback returns a valid socket the destination address information
    * might have been changed and this 'new' address will actually be us...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `adding`

```
   * Gisle Vanem could reproduce the former problems with this function, but
   * could avoid them by adding this SleepEx() call below:
   *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `addr`

```
#ifdef HAVE_SYS_UN_H
#include <sys/un.h> /* for sockaddr_un */
#endif
```

[↑ Back to docs](cf-socket_c_docs.md)

### `address`

```
#if defined(USE_IPV6) && defined(IPV6_V6ONLY) && defined(_WIN32)
/* It makes support for IPv4-mapped IPv6 addresses.
 * Linux kernel, NetBSD, FreeBSD ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `addresses`

```
#if defined(USE_IPV6) && defined(IPV6_V6ONLY) && defined(_WIN32)
/* It makes support for IPv4-mapped IPv6 addresses.
 * Linux kernel, NetBSD, FreeBSD ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `addrlen`

```
  }
  dest->addrlen = (unsigned int)ai->ai_addrlen;

```

[↑ Back to docs](cf-socket_c_docs.md)

### `adjust_pollset`

```

static void cf_socket_adjust_pollset(struct Curl_cfilter *cf,
                                      struct Curl_easy *data,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `adjustment`

```
   Windows. Following function trying to detect OS version and skips
   SO_SNDBUF adjustment for Windows Vista and above.
*/
```

[↑ Back to docs](cf-socket_c_docs.md)

### `after`

```
#ifdef SOCK_NONBLOCK
  /* Restore the socktype after the socket is created. */
  if(!data->set.fopensocket)
```

[↑ Back to docs](cf-socket_c_docs.md)

### `ai_addr`

```
  }
  dest->addrlen = (unsigned int)ai->ai_addrlen;

```

[↑ Back to docs](cf-socket_c_docs.md)

### `ai_addrlen`

```
  }
  dest->addrlen = (unsigned int)ai->ai_addrlen;

```

[↑ Back to docs](cf-socket_c_docs.md)

### `ai_family`

```
   */
  dest->family = ai->ai_family;
  switch(transport) {
```

[↑ Back to docs](cf-socket_c_docs.md)

### `algorithm`

```
     * at equal intervals on Solaris, but will be sent
     * using the exponential backoff algorithm. */
    optval = curlx_sltosi(data->set.tcp_keep...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `alive`

```

struct tcp_keepalive {
  u_long onoff;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `all`

```
  /*
   * The Curl_sockaddr_ex structure is basically libcurl's external API
   * curl_sockaddr structure with enough space available to directly hold
```

[↑ Back to docs](cf-socket_c_docs.md)

### `allocated`

```
 * len    [in]     - length of the input string.
 * dev    [in/out] - address where a pointer to newly allocated memory
 *                   holding t...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `already`

```
    if(done < 1) {
      /* errorbuf is set false so failf will overwrite any message already in
         the error buffer, so the user receives this ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `always`

```

  /* Currently, cf->ctx->sock is always non-blocking because the only
   * caller to cf_udp_setup_quic() is cf_udp_connect() that passes the
```

[↑ Back to docs](cf-socket_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-socket_c_docs.md)

### `another`

```
      /* This is often "errno 1, error: Operation not permitted" if you are
        * not running as root or another suitable privileged user. If it
 ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `any`

```
   * curl_sockaddr structure with enough space available to directly hold
   * any protocol-specific address structures. The variable declared here
  ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `anymore`

```
   * non-blocking socket created by cf_socket_open() to it. Thus, we
   * do not need to call curlx_nonblock() in cf_udp_setup_quic() anymore.
   */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `applied`

```

   The problem described in this knowledge-base is applied only to pre-Vista
   Windows. Following function trying to detect OS version and skips
```

[↑ Back to docs](cf-socket_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-socket_c_docs.md)

### `arg1`

```
                                struct Curl_easy *data,
                                int event, int arg1, void *arg2)
{
```

[↑ Back to docs](cf-socket_c_docs.md)

### `arg2`

```
                                struct Curl_easy *data,
                                int event, int arg1, void *arg2)
{
```

[↑ Back to docs](cf-socket_c_docs.md)

### `argument`

```
/* The preferred method on Mac OS X (10.2 and later) to prevent SIGPIPEs when
   sending data to a dead peer (instead of relying on the 4th argument t...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `around`

```

   Work-around: Make the Socket Send Buffer Size Larger Than the Program Send
   Buffer Size
```

[↑ Back to docs](cf-socket_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](cf-socket_c_docs.md)

### `assume`

```
   *    "I do not have Rational Quantify, but the hint from his post was
   *    ntdll::NtRemoveIoCompletion(). I would assume the SleepEx (or maybe
 ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `attempt`

```
  struct Curl_sockaddr_ex addr;      /* address to connect to */
  curl_socket_t sock;                /* current attempt socket */
  struct ip_quadrup...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `avoid`

```
   * Gisle Vanem could reproduce the former problems with this function, but
   * could avoid them by adding this SleepEx() call below:
   *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `away`

```
      * converted to an IP address and would fail Curl_if2ip. Simply try to
      * use it straight away.
      */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `awesome`

```
  if((0 == err) || (EISCONN == err))
    /* we are connected, awesome! */
    rc = TRUE;
```

[↑ Back to docs](cf-socket_c_docs.md)


## B

### `BIT`

```
#endif
  BIT(got_first_byte);               /* if first byte was received */
  BIT(accepted);                     /* socket was accepted, not connecte...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `BSD`

```
/* It makes support for IPv4-mapped IPv6 addresses.
 * Linux kernel, NetBSD, FreeBSD and Darwin: default is off;
 * Windows Vista and later: default i...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Bind`

```
        break;
      infof(data, "Bind to local port %d failed, trying next", port - 1);
      /* We reuse/clobber the port variable here below */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Buffer`

```

   Work-around: Make the Socket Send Buffer Size Larger Than the Program Send
   Buffer Size
```

[↑ Back to docs](cf-socket_c_docs.md)

### `back`

```
     * at equal intervals on Solaris, but will be sent
     * using the exponential backoff algorithm. */
    optval = curlx_sltosi(data->set.tcp_keep...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `backoff`

```
     * at equal intervals on Solaris, but will be sent
     * using the exponential backoff algorithm. */
    optval = curlx_sltosi(data->set.tcp_keep...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `bad`

```
        if(af != h->addr->ai_family) {
          /* bad IP version combo, signal the caller to try another address
             family if available */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `base`

```
/*
 * Create a socket based on info from 'conn' and 'ai'.
 *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `based`

```
/*
 * Create a socket based on info from 'conn' and 'ai'.
 *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `basically`

```
  /*
   * The Curl_sockaddr_ex structure is basically libcurl's external API
   * curl_sockaddr structure with enough space available to directly hold
```

[↑ Back to docs](cf-socket_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-socket_c_docs.md)

### `because`

```
     * 8 on *BSD/macOS, 5 or 10 on Windows. We use the
     * default config for Solaris <11.4 because there is
     * no default value for TCP_KEEPCN...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `been`

```
   * will be used to pass / receive data to/from the fopensocket callback
   * if this has been set, before that, it is initialized from parameters.
 ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `before`

```
   * will be used to pass / receive data to/from the fopensocket callback
   * if this has been set, before that, it is initialized from parameters.
 ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `being`

```
   sending data to a dead peer (instead of relying on the 4th argument to send
   being MSG_NOSIGNAL). Possibly also existing and in use on other BSD
...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `below`

```
      infof(data, "Bind to local port %d failed, trying next", port - 1);
      /* We reuse/clobber the port variable here below */
      if(sock->sa_...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `best`

```

  *done = FALSE; /* a very negative world view is best */
  if(ctx->sock == CURL_SOCKET_BAD) {
```

[↑ Back to docs](cf-socket_c_docs.md)

### `beware`

```
 *
 * 'conn' can be NULL, beware!
 */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `bind`

```
 * OpenBSD and earlier Windows: unsupported.
 * Linux: controlled by /proc/sys/net/ipv6/bindv6only.
 */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `binding`

```
  if(!iface && !host && !port)
    /* no local kind of binding was requested */
    return CURLE_OK;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `bindlocal`

```
#ifndef CURL_DISABLE_BINDLOCAL
static CURLcode bindlocal(struct Curl_easy *data, struct connectdata *conn,
                          curl_socket_t soc...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `binds`

```
    /*
      * This binds the local socket to a particular interface. This will
      * force even requests to other local interfaces to go out the ex...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `bindv6only`

```
 * OpenBSD and earlier Windows: unsupported.
 * Linux: controlled by /proc/sys/net/ipv6/bindv6only.
 */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `bits`

```
      infof(data, "Local port: %hu", port);
      conn->bits.bound = TRUE;
      return CURLE_OK;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `blocking`

```
                ")", ctx->sock);
    /* On TCP, and when the socket looks well and non-blocking mode
     * can be enabled, receive dangling bytes bef...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `blue`

```
      *
      * The interface might be a VRF, eg: vrf-blue, which means it cannot be
      * converted to an IP address and would fail Curl_if2ip. Sim...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `bool`

```
 */
static bool verifyconnect(curl_socket_t sockfd, int *error)
{
```

[↑ Back to docs](cf-socket_c_docs.md)

### `both`

```
         due to its inability to send off data without blocking. We therefore
         treat both error codes the same here */
      (EWOULDBLOCK == s...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `bound`

```
      if(!host_input) {
        infof(data, "socket successfully bound to interface '%s'", iface);
        return CURLE_OK;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `break`

```
    dest->protocol = IPPROTO_TCP;
    break;
  case TRNSPRT_UNIX:
```

[↑ Back to docs](cf-socket_c_docs.md)

### `bring`

```
   *
   * In May 2004, we bring it back to offer more info back on connect failures.
   * Gisle Vanem could reproduce the former problems with this fu...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `buf`

```
#include "urldata.h"
#include "bufq.h"
#include "sendf.h"
```

[↑ Back to docs](cf-socket_c_docs.md)

### `buffer`

```
  int level = IPPROTO_TCP;
  char buffer[STRERROR_LEN];

```

[↑ Back to docs](cf-socket_c_docs.md)

### `bufq`

```
#include "urldata.h"
#include "bufq.h"
#include "sendf.h"
```

[↑ Back to docs](cf-socket_c_docs.md)

### `bug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](cf-socket_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `byte`

```
  struct curltime started_at;        /* when socket was created */
  struct curltime connected_at;      /* when socket connected/got first byte */
  s...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `bytes`

```
  int wblock_percent;                /* percent of writes doing EAGAIN */
  int wpartial_percent;              /* percent of bytes written in send */
...
```

[↑ Back to docs](cf-socket_c_docs.md)


## C

### `CF_CTRL_CONN_INFO_UPDATE`

```
  switch(event) {
  case CF_CTRL_CONN_INFO_UPDATE:
    cf_socket_active(cf, data);
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CF_CTRL_DATA_SETUP`

```
    break;
  case CF_CTRL_DATA_SETUP:
    Curl_persistconninfo(data, cf->conn, &ctx->ip);
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CF_CTRL_FORGET_SOCKET`

```
    break;
  case CF_CTRL_FORGET_SOCKET:
    ctx->sock = CURL_SOCKET_BAD;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CF_QUERY_CONNECT_REPLY_MS`

```
    return CURLE_OK;
  case CF_QUERY_CONNECT_REPLY_MS:
    if(ctx->got_first_byte) {
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CF_QUERY_SOCKET`

```
  switch(query) {
  case CF_QUERY_SOCKET:
    DEBUGASSERT(pres2);
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CF_QUERY_TIMER_CONNECT`

```
    return CURLE_OK;
  case CF_QUERY_TIMER_CONNECT: {
    struct curltime *when = pres2;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CF_TYPE_IP_CONNECT`

```
  "TCP",
  CF_TYPE_IP_CONNECT,
  CURL_LOG_LVL_NONE,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CONNECT_DATA_IDEMPOTENT`

```
  if(is_tcp_fastopen) {
#if defined(CONNECT_DATA_IDEMPOTENT) /* Darwin */
#  if defined(HAVE_BUILTIN_AVAILABLE)
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CONNECT_RESUME_ON_READ_WRITE`

```
      rc = connectx(ctx->sock, &endpoints, SAE_ASSOCID_ANY,
                    CONNECT_RESUME_ON_READ_WRITE | CONNECT_DATA_IDEMPOTENT,
              ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CPU`

```
   * In October 2003 we effectively nullified this function on Windows due to
   * problems with it using all CPU in multi-threaded cases.
   *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```
    else if(error) {
      result = CURLE_ABORTED_BY_CALLBACK;
      goto out;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURLE_AGAIN`

```
      CURL_TRC_CF(data, cf, "send(len=%zu) SIMULATE EWOULDBLOCK", orig_len);
      *err = CURLE_AGAIN;
      nwritten = -1;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
    if(!*input)
      return CURLE_BAD_FUNCTION_ARGUMENT;
    *iface = Curl_memdup0(input, len - strlen(if_prefix));
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURLE_COULDNT_CONNECT`

```
    /* no socket, no connection */
    return CURLE_COULDNT_CONNECT;

```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURLE_FAILED_INIT`

```
            error, Curl_strerror(error, buffer, sizeof(buffer)));
      return CURLE_FAILED_INIT;
    }
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURLE_INTERFACE_FAILED`

```
                iface, error, Curl_strerror(error, buffer, sizeof(buffer)));
          return CURLE_INTERFACE_FAILED;
        }
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURLE_OK`

```
#endif
  return CURLE_OK;
}
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    *iface = Curl_memdup0(input, len - strlen(if_prefix));
    return *iface ? CURLE_OK : CURLE_OUT_OF_MEMORY;
  }
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURLE_RECV_ERROR`

```
      data->state.os_errno = sockerr;
      *err = CURLE_RECV_ERROR;
    }
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURLE_SEND_ERROR`

```
      data->state.os_errno = sockerr;
      *err = CURLE_SEND_ERROR;
    }
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURLE_UNKNOWN_OPTION`

```
    cf->next->cft->query(cf->next, data, query, pres1, pres2) :
    CURLE_UNKNOWN_OPTION;
}
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURLE_UNSUPPORTED_PROTOCOL`

```
        /* Signal the caller to try another address family if available */
        return CURLE_UNSUPPORTED_PROTOCOL;
      case IF2IP_FOUND:
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURLPROTO_TFTP`

```
  if((ctx->sock != CURL_SOCKET_BAD) &&
     !(data->conn->handler->protocol & CURLPROTO_TFTP)) {
    /* TFTP does not connect, so it cannot get the IP...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURLRESOLV_PENDING`

```
      rc = Curl_resolv(data, host, 80, FALSE, &h);
      if(rc == CURLRESOLV_PENDING)
        (void)Curl_resolver_wait_resolv(data, &h);
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURLSOCKTYPE_IPCXN`

```
    *sockfd = data->set.fopensocket(data->set.opensocket_client,
                                    CURLSOCKTYPE_IPCXN,
                             ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURL_CSELECT_ERR`

```
  }
  else if(rc & CURL_CSELECT_ERR) {
    (void)verifyconnect(ctx->sock, &ctx->error);
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURL_CSELECT_IN`

```
  readable = SOCKET_READABLE(ctx->sock, 0);
  return (readable > 0 && (readable & CURL_CSELECT_IN));
}
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURL_CSELECT_OUT`

```
  }
  else if(rc == CURL_CSELECT_OUT || cf->conn->bits.tcp_fastopen) {
    if(verifyconnect(ctx->sock, &ctx->error)) {
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURL_DBG_SOCK_RBLOCK`

```
    }
    p = getenv("CURL_DBG_SOCK_RBLOCK");
    if(p) {
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURL_DBG_SOCK_RMAX`

```
    }
    p = getenv("CURL_DBG_SOCK_RMAX");
    if(p) {
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURL_DBG_SOCK_WBLOCK`

```
  {
    char *p = getenv("CURL_DBG_SOCK_WBLOCK");
    if(p) {
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURL_DBG_SOCK_WPARTIAL`

```
    }
    p = getenv("CURL_DBG_SOCK_WPARTIAL");
    if(p) {
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURL_DISABLE_BINDLOCAL`

```

#ifndef CURL_DISABLE_BINDLOCAL
static CURLcode bindlocal(struct Curl_easy *data, struct connectdata *conn,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
                sizeof(onoff)) < 0) {
#if !defined(CURL_DISABLE_VERBOSE_STRINGS)
    char buffer[STRERROR_LEN];
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURL_FORMAT_SOCKET_T`

```
    infof(data, "Failed to set SO_KEEPALIVE on fd "
          "%" CURL_FORMAT_SOCKET_T ": errno %d",
          sockfd, SOCKERRNO);
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURL_IPRESOLVE_V4`

```
      if(af == AF_INET)
        conn->ip_version = CURL_IPRESOLVE_V4;
#ifdef USE_IPV6
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURL_IPRESOLVE_V6`

```
      else if(af == AF_INET6)
        conn->ip_version = CURL_IPRESOLVE_V6;
#endif
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURL_LOG_LVL_NONE`

```
  CF_TYPE_IP_CONNECT,
  CURL_LOG_LVL_NONE,
  cf_socket_destroy,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURL_MAX_WRITE_SIZE`

```
{
  int val = CURL_MAX_WRITE_SIZE + 32;
  int curval = 0;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURL_SOCKET_BAD`

```
    * callback may opt to abort the connection, this is indicated returning
    * CURL_SOCKET_BAD; otherwise it will return a not-connected socket. Wh...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURL_SOCKOPT_ALREADY_CONNECTED`

```

    if(error == CURL_SOCKOPT_ALREADY_CONNECTED)
      isconnected = TRUE;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURL_TRC_CF`

```
  if(ctx && CURL_SOCKET_BAD != ctx->sock) {
    CURL_TRC_CF(data, cf, "cf_socket_close(%" CURL_FORMAT_SOCKET_T
                ")", ctx->sock);
```

[↑ Back to docs](cf-socket_c_docs.md)

### `CURLcode`

```

static CURLcode socket_open(struct Curl_easy *data,
                            struct Curl_sockaddr_ex *addr,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Call`

```
#ifdef mpeix
  /* Call this function once now, and ignore the results. We do this to
     "clear" the error state on the socket so that we can later r...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Check`

```

  /* Check with 0 timeout if there are any events pending on the socket */
  pfd[0].fd = ctx->sock;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Close`

```
/*
 * Close a socket.
 *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Connect`

```

    /* Connect TCP socket */
    rc = do_connect(cf, data, cf->conn->bits.tcp_fastopen);
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Could`

```
                sizeof(onoff)) < 0)
    infof(data, "Could not set TCP_NODELAY: %s",
          Curl_strerror(SOCKERRNO, buffer, sizeof(buffer)));
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Couldn`

```
          data->state.os_errno = error = SOCKERRNO;
          failf(data, "Couldn't bind to interface '%s' with errno %d: %s",
                iface, ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Create`

```
/*
 * Create a socket based on info from 'conn' and 'ai'.
 *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_addr2string`

```
    }
    if(!Curl_addr2string((struct sockaddr*)&ssloc, slen,
                         ctx->ip.local_ip, &ctx->ip.local_port)) {
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_addrinfo`

```
void Curl_sock_assign_addr(struct Curl_sockaddr_ex *dest,
                           const struct Curl_addrinfo *ai,
                           int tr...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_cf_create`

```

  result = Curl_cf_create(&cf, &Curl_cft_tcp, ctx);

```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_cf_def_conn_keep_alive`

```
  cf_socket_conn_is_alive,
  Curl_cf_def_conn_keep_alive,
  cf_socket_query,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_cf_socket_peek`

```

CURLcode Curl_cf_socket_peek(struct Curl_cfilter *cf,
                             struct Curl_easy *data,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_cf_tcp_create`

```

CURLcode Curl_cf_tcp_create(struct Curl_cfilter **pcf,
                            struct Curl_easy *data,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_cf_udp_create`

```

CURLcode Curl_cf_udp_create(struct Curl_cfilter **pcf,
                            struct Curl_easy *data,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_cf_unix_create`

```

CURLcode Curl_cf_unix_create(struct Curl_cfilter **pcf,
                             struct Curl_easy *data,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_cfilter`

```

static void cf_socket_close(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_cft_tcp`

```

struct Curl_cftype Curl_cft_tcp = {
  "TCP",
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_cft_tcp_accept`

```

struct Curl_cftype Curl_cft_tcp_accept = {
  "TCP-ACCEPT",
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_cft_udp`

```
  }
  if(cf->cft != &Curl_cft_udp && ctx->wpartial_percent > 0 && len > 8) {
    len = len * ctx->wpartial_percent / 100;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_cft_unix`

```
/* this is the TCP filter which can also handle this case */
struct Curl_cftype Curl_cft_unix = {
  "UNIX",
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_cftype`

```

struct Curl_cftype Curl_cft_tcp = {
  "TCP",
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_conn_cf_add`

```
    goto out;
  Curl_conn_cf_add(data, conn, sockindex, cf);

```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_conn_cf_discard_all`

```
  /* replace any existing */
  Curl_conn_cf_discard_all(data, conn, sockindex);
  DEBUGASSERT(conn->sock[sockindex] == CURL_SOCKET_BAD);
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_conn_tcp_accepted_set`

```

CURLcode Curl_conn_tcp_accepted_set(struct Curl_easy *data,
                                    struct connectdata *conn,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_conn_tcp_listen_set`

```

CURLcode Curl_conn_tcp_listen_set(struct Curl_easy *data,
                                  struct connectdata *conn,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_dns_entry`

```

  struct Curl_dns_entry *h = NULL;
  unsigned short port = data->set.localport; /* use this port number, 0 for
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_easy`

```

static void tcpnodelay(struct Curl_easy *data, curl_socket_t sockfd)
{
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_if2ip`

```
      * The interface might be a VRF, eg: vrf-blue, which means it cannot be
      * converted to an IP address and would fail Curl_if2ip. Simply try ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_inet_pton`

```
#endif
        if(Curl_inet_pton(AF_INET6, myhost, &si6->sin6_addr) > 0) {
          si6->sin6_family = AF_INET6;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_ipv6_scope`

```
    result = bindlocal(data, cf->conn, ctx->sock, ctx->addr.family,
                       Curl_ipv6_scope(&ctx->addr.sa_addr));
    if(result) {
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_memdup0`

```
      return CURLE_BAD_FUNCTION_ARGUMENT;
    *iface = Curl_memdup0(input, len - strlen(if_prefix));
    return *iface ? CURLE_OK : CURLE_OUT_OF_MEMOR...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_multi_closed`

```
    int rc;
    Curl_multi_closed(data, sock);
    Curl_set_in_callback(data, true);
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_nop_stmt`

```
#else
#define nosigpipe(x,y) Curl_nop_stmt
#endif
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_now`

```
  DEBUGASSERT(ctx->sock == CURL_SOCKET_BAD);
  ctx->started_at = Curl_now();
#ifdef SOCK_NONBLOCK
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_parse_interface`

```
/*
 * Curl_parse_interface()
 *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_persistconninfo`

```
  #endif
    Curl_persistconninfo(data, cf->conn, &ctx->ip);
  }
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_poll`

```
    if(!cf->connected) {
      Curl_pollset_set_out_only(data, ps, ctx->sock);
      CURL_TRC_CF(data, cf, "adjust_pollset, !connected, POLLOUT fd=%"
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_pollset_add_in`

```
    else if(!ctx->active) {
      Curl_pollset_add_in(data, ps, ctx->sock);
      CURL_TRC_CF(data, cf, "adjust_pollset, !active, POLLIN fd=%"
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_pollset_set_out_only`

```
    if(!cf->connected) {
      Curl_pollset_set_out_only(data, ps, ctx->sock);
      CURL_TRC_CF(data, cf, "adjust_pollset, !connected, POLLOUT fd=%"
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_printable_address`

```
        /* convert the resolved address, sizeof myhost >= INET_ADDRSTRLEN */
        Curl_printable_address(h->addr, myhost, sizeof(myhost));
        ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_rand`

```
    unsigned char c = 0;
    Curl_rand(data, &c, 1);
    if(c >= ((100-ctx->wblock_percent)*256/100)) {
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_resolv`

```

      rc = Curl_resolv(data, host, 80, FALSE, &h);
      if(rc == CURLRESOLV_PENDING)
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_resolv_unlock`

```
              host, af, myhost, h->addr->ai_family);
        Curl_resolv_unlock(data, h);
        if(af != h->addr->ai_family) {
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_resolver_wait_resolv`

```
      if(rc == CURLRESOLV_PENDING)
        (void)Curl_resolver_wait_resolv(data, &h);
      conn->ip_version = ipver;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_safefree`

```
#include "select.h"
#include "url.h" /* for Curl_safefree() */
#include "multiif.h"
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_set_in_callback`

```
    */
    Curl_set_in_callback(data, true);
    *sockfd = data->set.fopensocket(data->set.opensocket_client,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_sndbuf_init`

```

void Curl_sndbuf_init(curl_socket_t sockfd)
{
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_sock_assign_addr`

```
 */
void Curl_sock_assign_addr(struct Curl_sockaddr_ex *dest,
                           const struct Curl_addrinfo *ai,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_sockaddr_ex`

```
/**
 * Assign the address `ai` to the Curl_sockaddr_ex `dest` and
 * set the transport used.
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_sockaddr_storage`

```
#include "multiif.h"
#include "sockaddr.h" /* required for Curl_sockaddr_storage */
#include "inet_ntop.h"
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_socket_close`

```
 */
int Curl_socket_close(struct Curl_easy *data, struct connectdata *conn,
                      curl_socket_t sock)
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_socket_open`

```
 */
CURLcode Curl_socket_open(struct Curl_easy *data,
                            const struct Curl_addrinfo *ai,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_strerror`

```
    infof(data, "Could not set TCP_NODELAY: %s",
          Curl_strerror(SOCKERRNO, buffer, sizeof(buffer)));
#else
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Curl_timediff`

```

  if(Curl_timediff(n, ctx->last_sndbuf_query_at) > 1000) {
    if(!WSAIoctl(ctx->sock, SIO_IDEAL_SEND_BACKLOG_QUERY, 0, 0,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Currently`

```

  /* Currently, cf->ctx->sock is always non-blocking because the only
   * caller to cf_udp_setup_quic() is cf_udp_connect() that passes the
```

[↑ Back to docs](cf-socket_c_docs.md)

### `call`

```
  /*
   * The Curl_sockaddr_ex structure is basically libcurl's external API
   * curl_sockaddr structure with enough space available to directly hold
```

[↑ Back to docs](cf-socket_c_docs.md)

### `callback`

```
   * any protocol-specific address structures. The variable declared here
   * will be used to pass / receive data to/from the fopensocket callback
  ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `caller`

```
  if(!addr)
    /* if the caller does not want info back, use a local temp copy */
    addr = &dummy;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `calling`

```
   * because we would not know how socketype is about to be used in the
   * callback, SOCK_NONBLOCK might get factored out before calling socket().
 ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `calloc`

```
  DEBUGASSERT(transport == TRNSPRT_TCP);
  ctx = calloc(1, sizeof(*ctx));
  if(!ctx) {
```

[↑ Back to docs](cf-socket_c_docs.md)

### `can`

```
 *
 * 'conn' can be NULL, beware!
 */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cannot`

```
      *
      * The interface might be a VRF, eg: vrf-blue, which means it cannot be
      * converted to an IP address and would fail Curl_if2ip. Sim...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `case`

```
  switch(transport) {
  case TRNSPRT_TCP:
    dest->socktype = SOCK_STREAM;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cases`

```
   * In October 2003 we effectively nullified this function on Windows due to
   * problems with it using all CPU in multi-threaded cases.
   *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cf_is_socket`

```
 */
static bool cf_is_socket(struct Curl_cfilter *cf)
{
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cf_socket_active`

```

static void cf_socket_active(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cf_socket_adjust_pollset`

```

static void cf_socket_adjust_pollset(struct Curl_cfilter *cf,
                                      struct Curl_easy *data,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cf_socket_close`

```

static void cf_socket_close(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cf_socket_cntrl`

```

static CURLcode cf_socket_cntrl(struct Curl_cfilter *cf,
                                struct Curl_easy *data,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cf_socket_conn_is_alive`

```

static bool cf_socket_conn_is_alive(struct Curl_cfilter *cf,
                                    struct Curl_easy *data,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cf_socket_ctx`

```

struct cf_socket_ctx {
  int transport;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cf_socket_ctx_init`

```

static void cf_socket_ctx_init(struct cf_socket_ctx *ctx,
                               const struct Curl_addrinfo *ai,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cf_socket_data_pending`

```

static bool cf_socket_data_pending(struct Curl_cfilter *cf,
                                   const struct Curl_easy *data)
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cf_socket_destroy`

```

static void cf_socket_destroy(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cf_socket_get_host`

```

static void cf_socket_get_host(struct Curl_cfilter *cf,
                               struct Curl_easy *data,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cf_socket_open`

```

static CURLcode cf_socket_open(struct Curl_cfilter *cf,
                              struct Curl_easy *data)
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cf_socket_query`

```

static CURLcode cf_socket_query(struct Curl_cfilter *cf,
                                struct Curl_easy *data,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cf_socket_recv`

```

static ssize_t cf_socket_recv(struct Curl_cfilter *cf, struct Curl_easy *data,
                              char *buf, size_t len, CURLcode *err)
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cf_socket_send`

```

static ssize_t cf_socket_send(struct Curl_cfilter *cf, struct Curl_easy *data,
                              const void *buf, size_t len, CURLcode *e...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cf_socket_shutdown`

```

static CURLcode cf_socket_shutdown(struct Curl_cfilter *cf,
                                   struct Curl_easy *data,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cf_tcp_accept_connect`

```

static CURLcode cf_tcp_accept_connect(struct Curl_cfilter *cf,
                                      struct Curl_easy *data,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cf_tcp_connect`

```

static CURLcode cf_tcp_connect(struct Curl_cfilter *cf,
                               struct Curl_easy *data,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cf_udp_connect`

```
  /* Currently, cf->ctx->sock is always non-blocking because the only
   * caller to cf_udp_setup_quic() is cf_udp_connect() that passes the
   * non-...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cf_udp_setup_quic`

```

static CURLcode cf_udp_setup_quic(struct Curl_cfilter *cf,
                                  struct Curl_easy *data)
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cfilter`

```
#include "strerror.h"
#include "cfilters.h"
#include "cf-socket.h"
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cfilters`

```
#include "strerror.h"
#include "cfilters.h"
#include "cf-socket.h"
```

[↑ Back to docs](cf-socket_c_docs.md)

### `cft`

```
  }
  if(cf->cft != &Curl_cft_udp && ctx->wpartial_percent > 0 && len > 8) {
    len = len * ctx->wpartial_percent / 100;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `changed`

```
    * the callback returns a valid socket the destination address information
    * might have been changed and this 'new' address will actually be us...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `char`

```
  int level = IPPROTO_TCP;
  char buffer[STRERROR_LEN];

```

[↑ Back to docs](cf-socket_c_docs.md)

### `check`

```
#endif
  /* check socket for connect */
  rc = SOCKET_WRITABLE(ctx->sock, 0);
```

[↑ Back to docs](cf-socket_c_docs.md)

### `clear`

```
  /* Call this function once now, and ignore the results. We do this to
     "clear" the error state on the socket so that we can later read it
     r...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `clobber`

```
      infof(data, "Bind to local port %d failed, trying next", port - 1);
      /* We reuse/clobber the port variable here below */
      if(sock->sa_...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `close`

```

static int socket_close(struct Curl_easy *data, struct connectdata *conn,
                        int use_callback, curl_socket_t sock)
```

[↑ Back to docs](cf-socket_c_docs.md)

### `closesocket_client`

```
    Curl_set_in_callback(data, true);
    rc = conn->fclosesocket(conn->closesocket_client, sock);
    Curl_set_in_callback(data, false);
```

[↑ Back to docs](cf-socket_c_docs.md)

### `code`

```

static CURLcode socket_open(struct Curl_easy *data,
                            struct Curl_sockaddr_ex *addr,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `codes`

```
         due to its inability to send off data without blocking. We therefore
         treat both error codes the same here */
      (EWOULDBLOCK == s...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `com`

```

   https://support.microsoft.com/kb/823764

```

[↑ Back to docs](cf-socket_c_docs.md)

### `combo`

```
        if(af != h->addr->ai_family) {
          /* bad IP version combo, signal the caller to try another address
             family if available */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `comes`

```
          if(scope_ptr) {
            /* The "myhost" string either comes from Curl_if2ip or from
               Curl_printable_address. The latter re...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `completion`

```
 *                   holding the interface-or-host will be stored upon
 *                   completion.
 * iface  [in/out] - address where a pointer t...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `config`

```
     * 8 on *BSD/macOS, 5 or 10 on Windows. We use the
     * default config for Solaris <11.4 because there is
     * no default value for TCP_KEEPCN...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `conn`

```
#include "cf-socket.h"
#include "connect.h"
#include "select.h"
```

[↑ Back to docs](cf-socket_c_docs.md)

### `conncache`

```
#include "warnless.h"
#include "conncache.h"
#include "multihandle.h"
```

[↑ Back to docs](cf-socket_c_docs.md)

### `connect`

```
#include "cf-socket.h"
#include "connect.h"
#include "select.h"
```

[↑ Back to docs](cf-socket_c_docs.md)

### `connectdata`

```

static int socket_close(struct Curl_easy *data, struct connectdata *conn,
                        int use_callback, curl_socket_t sock)
```

[↑ Back to docs](cf-socket_c_docs.md)

### `connected`

```
    * callback may opt to abort the connection, this is indicated returning
    * CURL_SOCKET_BAD; otherwise it will return a not-connected socket. Wh...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `connected_at`

```
  struct curltime started_at;        /* when socket was created */
  struct curltime connected_at;      /* when socket connected/got first byte */
  s...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `connection`

```
    * information is passed to the callback. Depending on this information the
    * callback may opt to abort the connection, this is indicated retur...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `connections`

```
/* We have a recv buffer to enhance reads with len < NW_SMALL_READS.
 * This happens often on TLS connections where the TLS implementation
 * tries to...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `connectx`

```
#  if defined(HAVE_BUILTIN_AVAILABLE)
    /* while connectx function is available since macOS 10.11 / iOS 9,
       it did not have the interface decl...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `consequent`

```
     *
     * Note that the consequent probes will not be sent
     * at equal intervals on Solaris, but will be sent
```

[↑ Back to docs](cf-socket_c_docs.md)

### `const`

```
    if(setsockopt(sockfd, IPPROTO_TCP, TCP_KEEPIDLE,
                (const char *)&optval, sizeof(optval)) < 0) {
      infof(data, "Failed to set TC...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `continue`

```
        /* The address family is not supported on this interface.
           We can continue trying addresses */
        result = CURLE_COULDNT_CONNEC...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `controlled`

```
 * OpenBSD and earlier Windows: unsupported.
 * Linux: controlled by /proc/sys/net/ipv6/bindv6only.
 */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `convert`

```
      * The interface might be a VRF, eg: vrf-blue, which means it cannot be
      * converted to an IP address and would fail Curl_if2ip. Simply try ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `converted`

```
      * The interface might be a VRF, eg: vrf-blue, which means it cannot be
      * converted to an IP address and would fail Curl_if2ip. Simply try ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `correct`

```
 *
 * 'addr' should be a pointer to the correct struct to get data back, or NULL.
 * 'sockfd' must be a pointer to a socket descriptor.
```

[↑ Back to docs](cf-socket_c_docs.md)

### `correctly`

```
    /* while connectx function is available since macOS 10.11 / iOS 9,
       it did not have the interface declared correctly until
       Xcode 9 / ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `could`

```
   * In May 2004, we bring it back to offer more info back on connect failures.
   * Gisle Vanem could reproduce the former problems with this functio...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `create`

```
  else {
    /* opensocket callback not set, so simply create the socket now */
    *sockfd = socket(addr->family, addr->socktype, addr->protocol);
```

[↑ Back to docs](cf-socket_c_docs.md)

### `created`

```
  struct ip_quadruple ip;            /* The IP quadruple 2x(addr+port) */
  struct curltime started_at;        /* when socket was created */
  struct ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `critical`

```
   *    just Sleep(0) would be enough?) would release whatever
   *    mutex/critical-section the ntdll call is waiting on.
   *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `ctx`

```

struct cf_socket_ctx {
  int transport;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](cf-socket_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](cf-socket_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](cf-socket_c_docs.md)

### `curl_sockaddr`

```
   * The Curl_sockaddr_ex structure is basically libcurl's external API
   * curl_sockaddr structure with enough space available to directly hold
   *...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `curl_socket_t`

```
 */
static void set_ipv6_v6only(curl_socket_t sockfd, int on)
{
```

[↑ Back to docs](cf-socket_c_docs.md)

### `curl_socklen_t`

```
#if defined(TCP_NODELAY)
  curl_socklen_t onoff = (curl_socklen_t) 1;
  int level = IPPROTO_TCP;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `curlen`

```
  int curval = 0;
  int curlen = sizeof(curval);

```

[↑ Back to docs](cf-socket_c_docs.md)

### `curltime`

```
  struct ip_quadruple ip;            /* The IP quadruple 2x(addr+port) */
  struct curltime started_at;        /* when socket was created */
  struct ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `curlx_nonblock`

```
       ctx->transport == TRNSPRT_TCP &&
       (curlx_nonblock(ctx->sock, TRUE) >= 0)) {
      unsigned char buf[1024];
```

[↑ Back to docs](cf-socket_c_docs.md)

### `curlx_sltosi`

```
#if defined(TCP_KEEPIDLE) && defined(TCP_KEEPINTVL) && defined(TCP_KEEPCNT)
    optval = curlx_sltosi(data->set.tcp_keepidle);
    KEEPALIVE_FACTOR(op...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `curlx_verify_windows_version`

```
  if(detectOsState == DETECT_OS_NONE) {
    if(curlx_verify_windows_version(6, 0, 0, PLATFORM_WINNT,
                                    VERSION_GREAT...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `current`

```
  struct Curl_sockaddr_ex addr;      /* address to connect to */
  curl_socket_t sock;                /* current attempt socket */
  struct ip_quadrup...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `curval`

```
  int val = CURL_MAX_WRITE_SIZE + 32;
  int curval = 0;
  int curlen = sizeof(curval);
```

[↑ Back to docs](cf-socket_c_docs.md)


## D

### `DEBUGASSERT`

```
{
  DEBUGASSERT(data);
  DEBUGASSERT(data->conn);
```

[↑ Back to docs](cf-socket_c_docs.md)

### `DEBUGBUILD`

```
  int error;                         /* errno of last failure or 0 */
#ifdef DEBUGBUILD
  int wblock_percent;                /* percent of writes doin...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `DETECT_OS_NONE`

```
*/
#define DETECT_OS_NONE 0
#define DETECT_OS_PREVISTA 1
```

[↑ Back to docs](cf-socket_c_docs.md)

### `DETECT_OS_PREVISTA`

```
#define DETECT_OS_NONE 0
#define DETECT_OS_PREVISTA 1
#define DETECT_OS_VISTA_OR_LATER 2
```

[↑ Back to docs](cf-socket_c_docs.md)

### `DETECT_OS_VISTA_OR_LATER`

```
#define DETECT_OS_PREVISTA 1
#define DETECT_OS_VISTA_OR_LATER 2

```

[↑ Back to docs](cf-socket_c_docs.md)

### `DWORD`

```
    struct tcp_keepalive vals;
    DWORD dummy;
    vals.onoff = 1;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Darwin`

```
/* It makes support for IPv4-mapped IPv6 addresses.
 * Linux kernel, NetBSD, FreeBSD and Darwin: default is off;
 * Windows Vista and later: default i...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Depending`

```
    * If the opensocket callback is set, all the destination address
    * information is passed to the callback. Depending on this information the
  ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Determine`

```
/**
 * Determine the curl code for a socket connect() == -1 with errno.
 */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Discover`

```
    if(!host_input) {
      /* Discover IP from input device, then bind to it */
      if2ip_result = Curl_if2ip(af,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `DragonFly`

```

#ifdef __DragonFly__
/* Required for __DragonFly_version */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `DragonFlyBSD`

```
   (defined(_WIN32) && !defined(TCP_KEEPIDLE))
/* Solaris < 11.4, DragonFlyBSD < 500702 and Windows < 10.0.16299
 * use millisecond units. */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `dangling`

```
    /* On TCP, and when the socket looks well and non-blocking mode
     * can be enabled, receive dangling bytes before close to avoid
     * enterin...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `data`

```

#include "urldata.h"
#include "bufq.h"
```

[↑ Back to docs](cf-socket_c_docs.md)

### `dead`

```
/* The preferred method on Mac OS X (10.2 and later) to prevent SIGPIPEs when
   sending data to a dead peer (instead of relying on the 4th argument t...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `declared`

```
   * curl_sockaddr structure with enough space available to directly hold
   * any protocol-specific address structures. The variable declared here
  ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `default`

```
/* It makes support for IPv4-mapped IPv6 addresses.
 * Linux kernel, NetBSD, FreeBSD and Darwin: default is off;
 * Windows Vista and later: default i...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `define`

```
#include <linux/tcp.h>
#elif defined(HAVE_NETINET_TCP_H)
#include <netinet/tcp.h>
```

[↑ Back to docs](cf-socket_c_docs.md)

### `defined`

```
#include <linux/tcp.h>
#elif defined(HAVE_NETINET_TCP_H)
#include <netinet/tcp.h>
```

[↑ Back to docs](cf-socket_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-socket_c_docs.md)

### `descriptor`

```
 * 'addr' should be a pointer to the correct struct to get data back, or NULL.
 * 'sockfd' must be a pointer to a socket descriptor.
 *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `dest`

```
/**
 * Assign the address `ai` to the Curl_sockaddr_ex `dest` and
 * set the transport used.
```

[↑ Back to docs](cf-socket_c_docs.md)

### `destination`

```
   /*
    * If the opensocket callback is set, all the destination address
    * information is passed to the callback. Depending on this information ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `destroy`

```

static void cf_socket_destroy(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](cf-socket_c_docs.md)

### `detect`

```
   The problem described in this knowledge-base is applied only to pre-Vista
   Windows. Following function trying to detect OS version and skips
   S...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `determine`

```
 * This happens often on TLS connections where the TLS implementation
 * tries to read the head of a TLS record, determine the length of the
 * full r...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `dev`

```
 * len    [in]     - length of the input string.
 * dev    [in/out] - address where a pointer to newly allocated memory
 *                   holding t...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `device`

```
  /*************************************************************
   * Select device to bind socket to
   *********************************************...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `did`

```
    /* while connectx function is available since macOS 10.11 / iOS 9,
       it did not have the interface declared correctly until
       Xcode 9 / ...
```

[↑ Back to docs](cf-socket_c_docs.md)


## E

### `EAGAIN`

```
  case EWOULDBLOCK:
#if defined(EAGAIN)
#if (EAGAIN) != (EWOULDBLOCK)
```

[↑ Back to docs](cf-socket_c_docs.md)

### `EBADIOCTL`

```
#endif
#if defined(EBADIOCTL) && defined(__minix)
  /* Minix 3.1.x does not support getsockopt on UDP sockets */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `EINPROGRESS`

```
  switch(error) {
  case EINPROGRESS:
  case EWOULDBLOCK:
```

[↑ Back to docs](cf-socket_c_docs.md)

### `EINTR`

```
         treat both error codes the same here */
      (EWOULDBLOCK == sockerr) || (EAGAIN == sockerr) || (EINTR == sockerr) ||
      (EINPROGRESS == ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `EISCONN`

```
#endif
  if((0 == err) || (EISCONN == err))
    /* we are connected, awesome! */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `EWOULDBLOCK`

```
  case EINPROGRESS:
  case EWOULDBLOCK:
#if defined(EAGAIN)
```

[↑ Back to docs](cf-socket_c_docs.md)


## F

### `FALLTHROUGH`

```
      }
      FALLTHROUGH();
    default:
```

[↑ Back to docs](cf-socket_c_docs.md)

### `FALSE`

```
{
  return socket_close(data, conn, FALSE, sock);
}
```

[↑ Back to docs](cf-socket_c_docs.md)

### `FIRSTSOCKET`

```
    ctx->sock = CURL_SOCKET_BAD;
    if(ctx->active && cf->sockindex == FIRSTSOCKET)
      cf->conn->remote_addr = NULL;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Failed`

```
        (void *)&optval, sizeof(optval)) < 0) {
    infof(data, "Failed to set SO_KEEPALIVE on fd "
          "%" CURL_FORMAT_SOCKET_T ": errno %d",
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Fast`

```
                  (void *)&optval, sizeof(optval)) < 0)
      infof(data, "Failed to enable TCP Fast Open on fd %"
            CURL_FORMAT_SOCKET_T, c...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Following`

```
   The problem described in this knowledge-base is applied only to pre-Vista
   Windows. Following function trying to detect OS version and skips
   S...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `FreeBSD`

```
/* It makes support for IPv4-mapped IPv6 addresses.
 * Linux kernel, NetBSD, FreeBSD and Darwin: default is off;
 * Windows Vista and later: default i...
```

[↑ Back to docs](cf-socket_c_docs.md)


## G

### `Gisle`

```
   * In May 2004, we bring it back to offer more info back on connect failures.
   * Gisle Vanem could reproduce the former problems with this functio...
```

[↑ Back to docs](cf-socket_c_docs.md)


## H

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](cf-socket_c_docs.md)

### `HAVE_BUILTIN_AVAILABLE`

```
#if defined(CONNECT_DATA_IDEMPOTENT) /* Darwin */
#  if defined(HAVE_BUILTIN_AVAILABLE)
    /* while connectx function is available since macOS 10.11 ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `HAVE_FCNTL_H`

```
#endif
#ifdef HAVE_FCNTL_H
#include <fcntl.h>
```

[↑ Back to docs](cf-socket_c_docs.md)

### `HAVE_GETPEERNAME`

```
  struct cf_socket_ctx *ctx = cf->ctx;
#ifdef HAVE_GETPEERNAME
  char buffer[STRERROR_LEN];
```

[↑ Back to docs](cf-socket_c_docs.md)

### `HAVE_GETSOCKNAME`

```

#ifdef HAVE_GETSOCKNAME
  if((ctx->sock != CURL_SOCKET_BAD) &&
```

[↑ Back to docs](cf-socket_c_docs.md)

### `HAVE_LINUX_TCP_H`

```
#endif
#ifdef HAVE_LINUX_TCP_H
#include <linux/tcp.h>
```

[↑ Back to docs](cf-socket_c_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](cf-socket_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h> /* <netinet/tcp.h> may need it */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `HAVE_NETINET_TCP_H`

```
#include <linux/tcp.h>
#elif defined(HAVE_NETINET_TCP_H)
#include <netinet/tcp.h>
```

[↑ Back to docs](cf-socket_c_docs.md)

### `HAVE_NETINET_UDP_H`

```
#endif
#ifdef HAVE_NETINET_UDP_H
#include <netinet/udp.h>
```

[↑ Back to docs](cf-socket_c_docs.md)

### `HAVE_SENDMMSG`

```
#if defined(__linux__) && defined(UDP_GRO) &&                                 \
  (defined(HAVE_SENDMMSG) || defined(HAVE_SENDMSG)) &&                ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `HAVE_SENDMSG`

```
#if defined(__linux__) && defined(UDP_GRO) &&                                 \
  (defined(HAVE_SENDMMSG) || defined(HAVE_SENDMSG)) &&                ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `HAVE_SOCKADDR_IN6_SIN6_SCOPE_ID`

```

#if defined(USE_IPV6) && defined(HAVE_SOCKADDR_IN6_SIN6_SCOPE_ID)
  if(data->conn->scope_id && (addr->family == AF_INET6)) {
```

[↑ Back to docs](cf-socket_c_docs.md)

### `HAVE_SYS_IOCTL_H`

```
#endif
#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
```

[↑ Back to docs](cf-socket_c_docs.md)

### `HAVE_SYS_UN_H`

```
#endif
#ifdef HAVE_SYS_UN_H
#include <sys/un.h> /* for sockaddr_un */
```

[↑ Back to docs](cf-socket_c_docs.md)


## I

### `IDLE`

```
#if defined(USE_WINSOCK) || \
   (defined(__sun) && !defined(TCP_KEEPIDLE)) || \
   (defined(__DragonFly__) && __DragonFly_version < 500702) || \
```

[↑ Back to docs](cf-socket_c_docs.md)

### `IDs`

```
               Curl_printable_address. The latter returns only numeric scope
               IDs and the former returns none at all. So the scope ID, i...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `IF2IP_AF_NOT_SUPPORTED`

```
        break;
      case IF2IP_AF_NOT_SUPPORTED:
        /* Signal the caller to try another address family if available */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `IF2IP_FOUND`

```
        return CURLE_UNSUPPORTED_PROTOCOL;
      case IF2IP_FOUND:
        /*
```

[↑ Back to docs](cf-socket_c_docs.md)

### `IF2IP_NOT_FOUND`

```
    int done = 0; /* -1 for error, 1 for address found */
    if2ip_result_t if2ip_result = IF2IP_NOT_FOUND;

```

[↑ Back to docs](cf-socket_c_docs.md)

### `INET_ADDRSTRLEN`

```
      if(h) {
        /* convert the resolved address, sizeof myhost >= INET_ADDRSTRLEN */
        Curl_printable_address(h->addr, myhost, sizeof(myho...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `INTVL`

```

  /* only set IDLE and INTVL if setting KEEPALIVE is successful */
  if(setsockopt(sockfd, SOL_SOCKET, SO_KEEPALIVE,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `INT_MAX`

```
            unsigned long scope_id = strtoul(scope_ptr, NULL, 10);
            if(scope_id > UINT_MAX)
              return CURLE_UNSUPPORTED_PROTOCOL...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `IOC_VENDOR`

```
#if defined(USE_WINSOCK) && !defined(SIO_KEEPALIVE_VALS)
#define SIO_KEEPALIVE_VALS    _WSAIOW(IOC_VENDOR,4)

```

[↑ Back to docs](cf-socket_c_docs.md)

### `IPPROTO_IP`

```
{
  (void)setsockopt(sockfd, IPPROTO_IPV6, IPV6_V6ONLY, (void *)&on, sizeof(on));
}
```

[↑ Back to docs](cf-socket_c_docs.md)

### `IPPROTO_IPV6`

```
{
  (void)setsockopt(sockfd, IPPROTO_IPV6, IPV6_V6ONLY, (void *)&on, sizeof(on));
}
```

[↑ Back to docs](cf-socket_c_docs.md)

### `IPPROTO_TCP`

```
  curl_socklen_t onoff = (curl_socklen_t) 1;
  int level = IPPROTO_TCP;
  char buffer[STRERROR_LEN];
```

[↑ Back to docs](cf-socket_c_docs.md)

### `IPPROTO_UDP`

```
    dest->socktype = SOCK_DGRAM;
    dest->protocol = IPPROTO_UDP;
    break;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `IPV6_MTU_DISCOVER`

```
#endif
#if defined(__linux__) && defined(IPV6_MTU_DISCOVER)
  case AF_INET6: {
```

[↑ Back to docs](cf-socket_c_docs.md)

### `IPV6_PMTUDISC_DO`

```
  case AF_INET6: {
    int val = IPV6_PMTUDISC_DO;
    (void)setsockopt(ctx->sock, IPPROTO_IPV6, IPV6_MTU_DISCOVER, &val,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `IPV6_V6ONLY`

```

#if defined(USE_IPV6) && defined(IPV6_V6ONLY) && defined(_WIN32)
/* It makes support for IPv4-mapped IPv6 addresses.
```

[↑ Back to docs](cf-socket_c_docs.md)

### `IP_BIND_ADDRESS_NO_PORT`

```
  int error;
#ifdef IP_BIND_ADDRESS_NO_PORT
  int on = 1;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `IP_MTU_DISCOVER`

```
  switch(ctx->addr.family) {
#if defined(__linux__) && defined(IP_MTU_DISCOVER)
  case AF_INET: {
```

[↑ Back to docs](cf-socket_c_docs.md)

### `IP_PMTUDISC_DO`

```
  case AF_INET: {
    int val = IP_PMTUDISC_DO;
    (void)setsockopt(ctx->sock, IPPROTO_IP, IP_MTU_DISCOVER, &val,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `IPv4`

```
#if defined(USE_IPV6) && defined(IPV6_V6ONLY) && defined(_WIN32)
/* It makes support for IPv4-mapped IPv6 addresses.
 * Linux kernel, NetBSD, FreeBSD ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `IPv6`

```
#if defined(USE_IPV6) && defined(IPV6_V6ONLY) && defined(_WIN32)
/* It makes support for IPv4-mapped IPv6 addresses.
 * Linux kernel, NetBSD, FreeBSD ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Immediate`

```
      char buffer[STRERROR_LEN];
      infof(data, "Immediate connect fail for %s: %s",
            ipaddress, Curl_strerror(error, buffer, sizeof(buf...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Interface`

```
        host = myhost;
        infof(data, "Local Interface %s is ip %s using address family %i",
              iface, host, af);
```

[↑ Back to docs](cf-socket_c_docs.md)


## K

### `KEEPALIVE`

```
 * use millisecond units. */
#define KEEPALIVE_FACTOR(x) (x *= 1000)
#else
```

[↑ Back to docs](cf-socket_c_docs.md)

### `KEEPALIVE_FACTOR`

```
 * use millisecond units. */
#define KEEPALIVE_FACTOR(x) (x *= 1000)
#else
```

[↑ Back to docs](cf-socket_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-socket_c_docs.md)


## L

### `LPVOID`

```
    vals.keepaliveinterval = (u_long)optval;
    if(WSAIoctl(sockfd, SIO_KEEPALIVE_VALS, (LPVOID) &vals, sizeof(vals),
                NULL, 0, &dummy...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Larger`

```

   Work-around: Make the Socket Send Buffer Size Larger Than the Program Send
   Buffer Size
```

[↑ Back to docs](cf-socket_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Linux`

```
/* It makes support for IPv4-mapped IPv6 addresses.
 * Linux kernel, NetBSD, FreeBSD and Darwin: default is off;
 * Windows Vista and later: default i...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Local`

```
        host = myhost;
        infof(data, "Local Interface %s is ip %s using address family %i",
              iface, host, af);
```

[↑ Back to docs](cf-socket_c_docs.md)


## M

### `MPE`

```
     "clear" the error state on the socket so that we can later read it
     reliably. This is reported necessary on the MPE/iX operating
     system....
```

[↑ Back to docs](cf-socket_c_docs.md)

### `MSG_FASTOPEN`

```
    rc = connect(ctx->sock, &ctx->addr.sa_addr, ctx->addr.addrlen);
#elif defined(MSG_FASTOPEN) /* old Linux */
    if(cf->conn->given->flags & PROTOP...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `MSG_NOSIGNAL`

```
   sending data to a dead peer (instead of relying on the 4th argument to send
   being MSG_NOSIGNAL). Possibly also existing and in use on other BSD
...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Mac`

```
#ifdef SO_NOSIGPIPE
/* The preferred method on Mac OS X (10.2 and later) to prevent SIGPIPEs when
   sending data to a dead peer (instead of relying o...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Make`

```

   Work-around: Make the Socket Send Buffer Size Larger Than the Program Send
   Buffer Size
```

[↑ Back to docs](cf-socket_c_docs.md)

### `May`

```
   *
   * In May 2004, we bring it back to offer more info back on connect failures.
   * Gisle Vanem could reproduce the former problems with this fu...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Minix`

```
#if defined(EBADIOCTL) && defined(__minix)
  /* Minix 3.1.x does not support getsockopt on UDP sockets */
  if(EBADIOCTL == err) {
```

[↑ Back to docs](cf-socket_c_docs.md)


## N

### `NULL`

```
    if(WSAIoctl(sockfd, SIO_KEEPALIVE_VALS, (LPVOID) &vals, sizeof(vals),
                NULL, 0, &dummy, NULL, NULL) != 0) {
      infof(data, "Fail...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `NW_RECV_CHUNKS`

```
#define NW_RECV_CHUNK_SIZE    (64 * 1024)
#define NW_RECV_CHUNKS         1
#define NW_SMALL_READS        (1024)
```

[↑ Back to docs](cf-socket_c_docs.md)

### `NW_RECV_CHUNK_SIZE`

```
 * On large reads, we will not fill the buffer to avoid the double copy. */
#define NW_RECV_CHUNK_SIZE    (64 * 1024)
#define NW_RECV_CHUNKS         1
```

[↑ Back to docs](cf-socket_c_docs.md)

### `NW_SMALL_READS`

```

/* We have a recv buffer to enhance reads with len < NW_SMALL_READS.
 * This happens often on TLS connections where the TLS implementation
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Name`

```
        Curl_printable_address(h->addr, myhost, sizeof(myhost));
        infof(data, "Name '%s' family %i resolved to '%s' family %i",
              h...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `NetBSD`

```
/* It makes support for IPv4-mapped IPv6 addresses.
 * Linux kernel, NetBSD, FreeBSD and Darwin: default is off;
 * Windows Vista and later: default i...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Note`

```
     *
     * Note that the consequent probes will not be sent
     * at equal intervals on Solaris, but will be sent
```

[↑ Back to docs](cf-socket_c_docs.md)

### `NtRemoveIoCompletion`

```
   *    "I do not have Rational Quantify, but the hint from his post was
   *    ntdll::NtRemoveIoCompletion(). I would assume the SleepEx (or maybe
 ...
```

[↑ Back to docs](cf-socket_c_docs.md)


## O

### `October`

```
  /*
   * In October 2003 we effectively nullified this function on Windows due to
   * problems with it using all CPU in multi-threaded cases.
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Old`

```
#ifdef _WIN32_WCE
  /* Old WinCE versions do not support SO_ERROR */
  if(WSAENOPROTOOPT == err) {
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Only`

```
      * force even requests to other local interfaces to go out the external
      * interface. Only bind to the interface when specified as interface...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Open`

```
 * DragonFly BSD: acts like off, and dummy setting;
 * OpenBSD and earlier Windows: unsupported.
 * Linux: controlled by /proc/sys/net/ipv6/bindv6only...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `OpenBSD`

```
 * DragonFly BSD: acts like off, and dummy setting;
 * OpenBSD and earlier Windows: unsupported.
 * Linux: controlled by /proc/sys/net/ipv6/bindv6only...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Operation`

```
                  iface, (curl_socklen_t)strlen(iface) + 1) == 0) {
      /* This is often "errno 1, error: Operation not permitted" if you are
      ...
```

[↑ Back to docs](cf-socket_c_docs.md)


## P

### `PLATFORM_WINNT`

```
  if(detectOsState == DETECT_OS_NONE) {
    if(curlx_verify_windows_version(6, 0, 0, PLATFORM_WINNT,
                                    VERSION_GREAT...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `POLLERR`

```
  }
  else if(pfd[0].revents & (POLLERR|POLLHUP|POLLPRI|POLLNVAL)) {
    CURL_TRC_CF(data, cf, "is_alive: err/hup/etc events, assume dead");
```

[↑ Back to docs](cf-socket_c_docs.md)

### `POLLHUP`

```
  }
  else if(pfd[0].revents & (POLLERR|POLLHUP|POLLPRI|POLLNVAL)) {
    CURL_TRC_CF(data, cf, "is_alive: err/hup/etc events, assume dead");
```

[↑ Back to docs](cf-socket_c_docs.md)

### `POLLIN`

```
      Curl_pollset_add_in(data, ps, ctx->sock);
      CURL_TRC_CF(data, cf, "adjust_pollset, !active, POLLIN fd=%"
                  CURL_FORMAT_SOCKE...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `POLLNVAL`

```
  }
  else if(pfd[0].revents & (POLLERR|POLLHUP|POLLPRI|POLLNVAL)) {
    CURL_TRC_CF(data, cf, "is_alive: err/hup/etc events, assume dead");
```

[↑ Back to docs](cf-socket_c_docs.md)

### `POLLOUT`

```
      Curl_pollset_set_out_only(data, ps, ctx->sock);
      CURL_TRC_CF(data, cf, "adjust_pollset, !connected, POLLOUT fd=%"
                  CURL_FO...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `POLLPRI`

```
  pfd[0].fd = ctx->sock;
  pfd[0].events = POLLRDNORM|POLLIN|POLLRDBAND|POLLPRI;
  pfd[0].revents = 0;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `POLLRDBAND`

```
  pfd[0].fd = ctx->sock;
  pfd[0].events = POLLRDNORM|POLLIN|POLLRDBAND|POLLPRI;
  pfd[0].revents = 0;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `POLLRDNORM`

```
  pfd[0].fd = ctx->sock;
  pfd[0].events = POLLRDNORM|POLLIN|POLLRDBAND|POLLPRI;
  pfd[0].revents = 0;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `PROTOPT_SSL`

```
#elif defined(MSG_FASTOPEN) /* old Linux */
    if(cf->conn->given->flags & PROTOPT_SSL)
      rc = connect(ctx->sock, &ctx->addr.sa_addr, ctx->addr.a...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Parameters`

```
 *
 * Parameters:
 *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Possibly`

```
   sending data to a dead peer (instead of relying on the 4th argument to send
   being MSG_NOSIGNAL). Possibly also existing and in use on other BSD
...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Program`

```

   Work-around: Make the Socket Send Buffer Size Larger Than the Program Send
   Buffer Size
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](cf-socket_c_docs.md)


## Q

### `QUIC`

```
    break;
  default: /* UDP and QUIC */
    dest->socktype = SOCK_DGRAM;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Quantify`

```
   *
   *    "I do not have Rational Quantify, but the hint from his post was
   *    ntdll::NtRemoveIoCompletion(). I would assume the SleepEx (or ma...
```

[↑ Back to docs](cf-socket_c_docs.md)


## R

### `RST`

```
      if(h) {
        /* convert the resolved address, sizeof myhost >= INET_ADDRSTRLEN */
        Curl_printable_address(h->addr, myhost, sizeof(myho...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Rational`

```
   *
   *    "I do not have Rational Quantify, but the hint from his post was
   *    ntdll::NtRemoveIoCompletion(). I would assume the SleepEx (or ma...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Recv`

```

      failf(data, "Recv failure: %s",
            Curl_strerror(sockerr, buffer, sizeof(buffer)));
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Required`

```
#ifdef __DragonFly__
/* Required for __DragonFly_version */
#include <sys/param.h>
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Restore`

```
#ifdef SOCK_NONBLOCK
  /* Restore the socktype after the socket is created. */
  if(!data->set.fopensocket)
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Return`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Returns`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](cf-socket_c_docs.md)


## S

### `SAE_ASSOCID_ANY`

```

      rc = connectx(ctx->sock, &endpoints, SAE_ASSOCID_ANY,
                    CONNECT_RESUME_ON_READ_WRITE | CONNECT_DATA_IDEMPOTENT,
```

[↑ Back to docs](cf-socket_c_docs.md)

### `SDK`

```
       it did not have the interface declared correctly until
       Xcode 9 / macOS SDK 10.13 */
    if(__builtin_available(macOS 10.11, iOS 9.0, tvO...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `SECONDARYSOCKET`

```
  set_local_ip(cf, data);
  if(cf->sockindex == SECONDARYSOCKET)
    cf->conn->secondary = ctx->ip;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `SET_SOCKERRNO`

```
  if(WSAENOPROTOOPT == err) {
    SET_SOCKERRNO(0);
    err = 0;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `SIGPIPEs`

```
#ifdef SO_NOSIGPIPE
/* The preferred method on Mac OS X (10.2 and later) to prevent SIGPIPEs when
   sending data to a dead peer (instead of relying o...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `SIMULATE`

```
    if(c >= ((100-ctx->wblock_percent)*256/100)) {
      CURL_TRC_CF(data, cf, "send(len=%zu) SIMULATE EWOULDBLOCK", orig_len);
      *err = CURLE_AGA...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `SIO_IDEAL_SEND_BACKLOG_QUERY`

```

#ifndef SIO_IDEAL_SEND_BACKLOG_QUERY
#define SIO_IDEAL_SEND_BACKLOG_QUERY 0x4004747B
```

[↑ Back to docs](cf-socket_c_docs.md)

### `SIO_KEEPALIVE_VALS`

```

#if defined(USE_WINSOCK) && !defined(SIO_KEEPALIVE_VALS)
#define SIO_KEEPALIVE_VALS    _WSAIOW(IOC_VENDOR,4)
```

[↑ Back to docs](cf-socket_c_docs.md)

### `SOCKERRNO`

```
    infof(data, "Could not set TCP_NODELAY: %s",
          Curl_strerror(SOCKERRNO, buffer, sizeof(buffer)));
#else
```

[↑ Back to docs](cf-socket_c_docs.md)

### `SOCKET_READABLE`

```
  (void)data;
  readable = SOCKET_READABLE(ctx->sock, 0);
  return (readable > 0 && (readable & CURL_CSELECT_IN));
```

[↑ Back to docs](cf-socket_c_docs.md)

### `SOCKET_WRITABLE`

```
  /* check socket for connect */
  rc = SOCKET_WRITABLE(ctx->sock, 0);

```

[↑ Back to docs](cf-socket_c_docs.md)

### `SOCK_DGRAM`

```
  default: /* UDP and QUIC */
    dest->socktype = SOCK_DGRAM;
    dest->protocol = IPPROTO_UDP;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `SOCK_NONBLOCK`

```
  ctx->started_at = Curl_now();
#ifdef SOCK_NONBLOCK
  /* Do not tuck SOCK_NONBLOCK into socktype when opensocket callback is set
```

[↑ Back to docs](cf-socket_c_docs.md)

### `SOCK_STREAM`

```
  case TRNSPRT_TCP:
    dest->socktype = SOCK_STREAM;
    dest->protocol = IPPROTO_TCP;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `SOL_IP`

```
#ifdef IP_BIND_ADDRESS_NO_PORT
  (void)setsockopt(sockfd, SOL_IP, IP_BIND_ADDRESS_NO_PORT, &on, sizeof(on));
#endif
```

[↑ Back to docs](cf-socket_c_docs.md)

### `SOL_SOCKET`

```
  (void)data;
  if(setsockopt(sockfd, SOL_SOCKET, SO_NOSIGPIPE, (void *)&onoff,
                sizeof(onoff)) < 0) {
```

[↑ Back to docs](cf-socket_c_docs.md)

### `SO_BINDTODEVICE`

```
    /* interface */
#ifdef SO_BINDTODEVICE
    /*
```

[↑ Back to docs](cf-socket_c_docs.md)

### `SO_ERROR`

```
  bool rc = TRUE;
#ifdef SO_ERROR
  int err = 0;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `SO_KEEPALIVE`

```
  /* only set IDLE and INTVL if setting KEEPALIVE is successful */
  if(setsockopt(sockfd, SOL_SOCKET, SO_KEEPALIVE,
        (void *)&optval, sizeof(o...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `SO_NOSIGPIPE`

```

#ifdef SO_NOSIGPIPE
/* The preferred method on Mac OS X (10.2 and later) to prevent SIGPIPEs when
```

[↑ Back to docs](cf-socket_c_docs.md)

### `SO_SNDBUF`

```
   Windows. Following function trying to detect OS version and skips
   SO_SNDBUF adjustment for Windows Vista and above.
*/
```

[↑ Back to docs](cf-socket_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `STRERROR_LEN`

```
  int level = IPPROTO_TCP;
  char buffer[STRERROR_LEN];

```

[↑ Back to docs](cf-socket_c_docs.md)

### `STRING_BINDHOST`

```
  const char *iface_input = data->set.str[STRING_INTERFACE];
  const char *host_input = data->set.str[STRING_BINDHOST];
  const char *iface = iface_in...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `STRING_DEVICE`

```
  int portnum = data->set.localportrange;
  const char *dev = data->set.str[STRING_DEVICE];
  const char *iface_input = data->set.str[STRING_INTERFACE...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `STRING_INTERFACE`

```
  const char *dev = data->set.str[STRING_DEVICE];
  const char *iface_input = data->set.str[STRING_INTERFACE];
  const char *host_input = data->set.st...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Select`

```
  /*************************************************************
   * Select device to bind socket to
   *********************************************...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Send`

```

   Work-around: Make the Socket Send Buffer Size Larger Than the Program Send
   Buffer Size
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Set`

```
#ifndef SOCK_NONBLOCK
  /* Set socket non-blocking, must be a non-blocking socket for
   * a non-blocking connect. */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Signal`

```
      case IF2IP_AF_NOT_SUPPORTED:
        /* Signal the caller to try another address family if available */
        return CURLE_UNSUPPORTED_PROTOCO...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Simply`

```
      * The interface might be a VRF, eg: vrf-blue, which means it cannot be
      * converted to an IP address and would fail Curl_if2ip. Simply try ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Since`

```
    case TRNSPRT_QUIC:
      /* Since UDP connected sockets work different from TCP, we use the
       * time of the first byte from the peer as the "...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Size`

```

   Work-around: Make the Socket Send Buffer Size Larger Than the Program Send
   Buffer Size
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Sleep`

```
   * Gisle Vanem could reproduce the former problems with this function, but
   * could avoid them by adding this SleepEx() call below:
   *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `SleepEx`

```
   * Gisle Vanem could reproduce the former problems with this function, but
   * could avoid them by adding this SleepEx() call below:
   *
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Socket`

```
#ifdef USE_WINSOCK
/* When you run a program that uses the Windows Sockets API, you may
   experience slow performance when you copy data to a TCP ser...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Sockets`

```
#ifdef USE_WINSOCK
/* When you run a program that uses the Windows Sockets API, you may
   experience slow performance when you copy data to a TCP ser...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Solaris`

```
   (defined(_WIN32) && !defined(TCP_KEEPIDLE))
/* Solaris < 11.4, DragonFlyBSD < 500702 and Windows < 10.0.16299
 * use millisecond units. */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Someone`

```
   *
   *    Someone got to verify this on Win-NT 4.0, 2000."
   */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-socket_c_docs.md)


## T

### `TCP`

```
#endif
#ifdef HAVE_LINUX_TCP_H
#include <linux/tcp.h>
```

[↑ Back to docs](cf-socket_c_docs.md)

### `TCP_FASTOPEN_CONNECT`

```
  struct cf_socket_ctx *ctx = cf->ctx;
#ifdef TCP_FASTOPEN_CONNECT
  int optval = 1;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `TCP_KEEPALIVE`

```
    }
#elif defined(TCP_KEEPALIVE)
    /* Mac OS X style */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `TCP_KEEPALIVE_ABORT_THRESHOLD`

```
    }
#elif defined(TCP_KEEPALIVE_ABORT_THRESHOLD)
    /* Solaris <11.4 style */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `TCP_KEEPALIVE_THRESHOLD`

```
    }
#elif defined(TCP_KEEPALIVE_THRESHOLD)
    /* Solaris <11.4 style */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `TCP_KEEPCNT`

```
/* Windows 10, version 1709 (10.0.16299) and later versions */
#if defined(TCP_KEEPIDLE) && defined(TCP_KEEPINTVL) && defined(TCP_KEEPCNT)
    optval ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `TCP_KEEPIDLE`

```
#if defined(USE_WINSOCK) || \
   (defined(__sun) && !defined(TCP_KEEPIDLE)) || \
   (defined(__DragonFly__) && __DragonFly_version < 500702) || \
```

[↑ Back to docs](cf-socket_c_docs.md)

### `TCP_KEEPINTVL`

```
/* Windows 10, version 1709 (10.0.16299) and later versions */
#if defined(TCP_KEEPIDLE) && defined(TCP_KEEPINTVL) && defined(TCP_KEEPCNT)
    optval ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `TCP_NODELAY`

```
{
#if defined(TCP_NODELAY)
  curl_socklen_t onoff = (curl_socklen_t) 1;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `TFTP`

```
  if((ctx->sock != CURL_SOCKET_BAD) &&
     !(data->conn->handler->protocol & CURLPROTO_TFTP)) {
    /* TFTP does not connect, so it cannot get the IP...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `TLS`

```
/* We have a recv buffer to enhance reads with len < NW_SMALL_READS.
 * This happens often on TLS connections where the TLS implementation
 * tries to...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `TODO`

```

  /* TODO: need to support blocking connect? */
  if(blocking)
```

[↑ Back to docs](cf-socket_c_docs.md)

### `TRNSPRT_QUIC`

```
    case TRNSPRT_UDP:
    case TRNSPRT_QUIC:
      /* Since UDP connected sockets work different from TCP, we use the
```

[↑ Back to docs](cf-socket_c_docs.md)

### `TRNSPRT_TCP`

```
  switch(transport) {
  case TRNSPRT_TCP:
    dest->socktype = SOCK_STREAM;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `TRNSPRT_UDP`

```
    switch(ctx->transport) {
    case TRNSPRT_UDP:
    case TRNSPRT_QUIC:
```

[↑ Back to docs](cf-socket_c_docs.md)

### `TRNSPRT_UNIX`

```
    break;
  case TRNSPRT_UNIX:
    dest->socktype = SOCK_STREAM;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `TRUE`

```
      infof(data, "Local port: %hu", port);
      conn->bits.bound = TRUE;
      return CURLE_OK;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Temporarily`

```
       *
       * Temporarily force name resolution to use only the address type
       * of the connection. The resolve functions should really be ch...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Than`

```

   Work-around: Make the Socket Send Buffer Size Larger Than the Program Send
   Buffer Size
```

[↑ Back to docs](cf-socket_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Thus`

```
   * caller to cf_udp_setup_quic() is cf_udp_connect() that passes the
   * non-blocking socket created by cf_socket_open() to it. Thus, we
   * do no...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Trying`

```
    set_ipv6_v6only(ctx->sock, 0);
    infof(data, "  Trying [%s]:%d...", ctx->ip.remote_ip, ctx->ip.remote_port);
  }
```

[↑ Back to docs](cf-socket_c_docs.md)


## U

### `UDP`

```
#endif
#ifdef HAVE_NETINET_UDP_H
#include <netinet/udp.h>
```

[↑ Back to docs](cf-socket_c_docs.md)

### `UDP_GRO`

```

#if defined(__linux__) && defined(UDP_GRO) &&                                 \
  (defined(HAVE_SENDMMSG) || defined(HAVE_SENDMSG)) &&               ...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `UINT_MAX`

```
            unsigned long scope_id = strtoul(scope_ptr, NULL, 10);
            if(scope_id > UINT_MAX)
              return CURLE_UNSUPPORTED_PROTOCOL...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `ULONG`

```
  struct curltime last_sndbuf_query_at;  /* when SO_SNDBUF last queried */
  ULONG sndbuf_size;                     /* the last set SO_SNDBUF size */
...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `UNIX`

```
    break;
  case TRNSPRT_UNIX:
    dest->socktype = SOCK_STREAM;
```

[↑ Back to docs](cf-socket_c_docs.md)

### `USE_IPV6`

```

#if defined(USE_IPV6) && defined(IPV6_V6ONLY) && defined(_WIN32)
/* It makes support for IPv4-mapped IPv6 addresses.
```

[↑ Back to docs](cf-socket_c_docs.md)

### `USE_NGHTTP3`

```
  (defined(HAVE_SENDMMSG) || defined(HAVE_SENDMSG)) &&                        \
  ((defined(USE_NGTCP2) && defined(USE_NGHTTP3)) || defined(USE_QUICHE...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `USE_NGTCP2`

```
  (defined(HAVE_SENDMMSG) || defined(HAVE_SENDMSG)) &&                        \
  ((defined(USE_NGTCP2) && defined(USE_NGHTTP3)) || defined(USE_QUICHE...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `USE_QUICHE`

```
  (defined(HAVE_SENDMMSG) || defined(HAVE_SENDMSG)) &&                        \
  ((defined(USE_NGTCP2) && defined(USE_NGHTTP3)) || defined(USE_QUICHE...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `USE_WINSOCK`

```

#if defined(USE_WINSOCK) || \
   (defined(__sun) && !defined(TCP_KEEPIDLE)) || \
```

[↑ Back to docs](cf-socket_c_docs.md)


## V

### `VERSION_GREATER_THAN_EQUAL`

```
    if(curlx_verify_windows_version(6, 0, 0, PLATFORM_WINNT,
                                    VERSION_GREATER_THAN_EQUAL))
      detectOsState = DE...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `VRF`

```
      *
      * The interface might be a VRF, eg: vrf-blue, which means it cannot be
      * converted to an IP address and would fail Curl_if2ip. Sim...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Vanem`

```
   * In May 2004, we bring it back to offer more info back on connect failures.
   * Gisle Vanem could reproduce the former problems with this functio...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Vista`

```
 * Linux kernel, NetBSD, FreeBSD and Darwin: default is off;
 * Windows Vista and later: default is on;
 * DragonFly BSD: acts like off, and dummy set...
```

[↑ Back to docs](cf-socket_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-socket_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-socket_c_docs.md)

### `WSAENOPROTOOPT`

```
  /* Old WinCE versions do not support SO_ERROR */
  if(WSAENOPROTOOPT == err) {
    SET_SOCKERRNO(0);
```

[↑ Back to docs](cf-socket_c_docs.md)

### `WSAEWOULDBLOCK`

```
    if(
#ifdef WSAEWOULDBLOCK
      /* This is how Windows does it */
```

[↑ Back to docs](cf-socket_c_docs.md)

### `WSAIoctl`

```
    vals.keepaliveinterval = (u_long)optval;
    if(WSAIoctl(sockfd, SIO_KEEPALIVE_VALS, (LPVOID) &vals, sizeof(vals),
                NULL, 0, &dummy...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `When`

```
    * callback may opt to abort the connection, this is indicated returning
    * CURL_SOCKET_BAD; otherwise it will return a not-connected socket. Wh...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Win`

```
 * Linux kernel, NetBSD, FreeBSD and Darwin: default is off;
 * Windows Vista and later: default is on;
 * DragonFly BSD: acts like off, and dummy set...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `WinCE`

```
#ifdef _WIN32_WCE
  /* Old WinCE versions do not support SO_ERROR */
  if(WSAENOPROTOOPT == err) {
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Windows`

```
 * Linux kernel, NetBSD, FreeBSD and Darwin: default is off;
 * Windows Vista and later: default is on;
 * DragonFly BSD: acts like off, and dummy set...
```

[↑ Back to docs](cf-socket_c_docs.md)

### `Work`

```

   Work-around: Make the Socket Send Buffer Size Larger Than the Program Send
   Buffer Size
```

[↑ Back to docs](cf-socket_c_docs.md)


## X

### `Xcode`

```
       it did not have the interface declared correctly until
       Xcode 9 / macOS SDK 10.13 */
    if(__builtin_available(macOS 10.11, iOS 9.0, tvO...
```

[↑ Back to docs](cf-socket_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-socket_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
