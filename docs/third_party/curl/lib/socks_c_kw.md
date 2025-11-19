# Keywords Index: socks.c

**Source:** `third_party/curl/lib/socks.c`
**Total Keywords:** 500

---


## A

### `ADDR`

```
        +----+-----+-------+------+----------+----------+
        |VER | REP |  RSV  | ATYP | BND.ADDR | BND.PORT |
        +----+-----+-------+------...
```

[↑ Back to docs](socks_c_docs.md)

### `AF_INET`

```
      /* scan for the first IPv4 address */
      while(hp && (hp->ai_family != AF_INET))
        hp = hp->ai_next;
```

[↑ Back to docs](socks_c_docs.md)

### `AF_INET6`

```
      int wanted_family = data->set.ipver == CURL_IPRESOLVE_V4 ?
        AF_INET : AF_INET6;
      /* scan for the first proper address */
```

[↑ Back to docs](socks_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socks_c_docs.md)

### `API`

```
  CONNECT_SOCKS_READ, /* 4 read server response */
  CONNECT_GSSAPI_INIT, /* 5 */
  CONNECT_AUTH_INIT, /* 6 setup outgoing auth buffer */
```

[↑ Back to docs](socks_c_docs.md)

### `ATYP`

```
        +----+-----+-------+------+----------+----------+
        |VER | REP |  RSV  | ATYP | BND.ADDR | BND.PORT |
        +----+-----+-------+------...
```

[↑ Back to docs](socks_c_docs.md)

### `AUTH_INIT`

```
  CONNECT_GSSAPI_INIT, /* 5 */
  CONNECT_AUTH_INIT, /* 6 setup outgoing auth buffer */
  CONNECT_AUTH_SEND, /* 7 send auth */
```

[↑ Back to docs](socks_c_docs.md)

### `AUTH_READ`

```
  CONNECT_AUTH_SEND, /* 7 send auth */
  CONNECT_AUTH_READ, /* 8 read auth response */
  CONNECT_REQ_INIT,  /* 9 init SOCKS "request" */
```

[↑ Back to docs](socks_c_docs.md)

### `AUTH_SEND`

```
  CONNECT_AUTH_INIT, /* 6 setup outgoing auth buffer */
  CONNECT_AUTH_SEND, /* 7 send auth */
  CONNECT_AUTH_READ, /* 8 read auth response */
```

[↑ Back to docs](socks_c_docs.md)

### `According`

```
  /*
    According to the RFC1928, section "6. Replies". This is what a SOCK5
    replies:
```

[↑ Back to docs](socks_c_docs.md)

### `After`

```

/* After a TCP connection to the proxy has been verified, this function does
   the next magic steps. If 'done' is not set TRUE, it is not done yet a...
```

[↑ Back to docs](socks_c_docs.md)

### `Anything`

```
    }
    else if(socksreq[1]) { /* Anything besides 0 is an error */
      CURLproxycode rc = CURLPX_REPLY_UNASSIGNED;
```

[↑ Back to docs](socks_c_docs.md)

### `Authentication`

```
  case CONNECT_RESOLVE_REMOTE:
    /* Authentication is complete, now specify destination to the proxy */
    len = 0;
```

[↑ Back to docs](socks_c_docs.md)

### `acceptable`

```
      else if(socksreq[1] == 255) {
        failf(data, "No authentication method was acceptable.");
        return CURLPX_NO_AUTH;
```

[↑ Back to docs](socks_c_docs.md)

### `ack`

```
    {
      size_t packetsize = 9 +
        strlen((char *)socksreq + 8); /* size including NUL */
```

[↑ Back to docs](socks_c_docs.md)

### `addr`

```
    /* check if we have the name resolved by now */
    dns = Curl_fetch_addr(data, sx->hostname, conn->primary.remote_port);

```

[↑ Back to docs](socks_c_docs.md)

### `address`

```

      /* scan for the first IPv4 address */
      while(hp && (hp->ai_family != AF_INET))
```

[↑ Back to docs](socks_c_docs.md)

### `addrlen`

```
      /* domain name */
      int addrlen = (int) socksreq[4];
      len = 5 + addrlen + 2;
```

[↑ Back to docs](socks_c_docs.md)

### `again`

```
   the next magic steps. If 'done' is not set TRUE, it is not done yet and
   must be called again.

```

[↑ Back to docs](socks_c_docs.md)

### `ai_addr`

```

        saddr_in = (struct sockaddr_in *)(void *)hp->ai_addr;
        socksreq[4] = ((unsigned char *)&saddr_in->sin_addr.s_addr)[0];
```

[↑ Back to docs](socks_c_docs.md)

### `ai_family`

```
      /* scan for the first IPv4 address */
      while(hp && (hp->ai_family != AF_INET))
        hp = hp->ai_next;
```

[↑ Back to docs](socks_c_docs.md)

### `ai_next`

```
      while(hp && (hp->ai_family != AF_INET))
        hp = hp->ai_next;

```

[↑ Back to docs](socks_c_docs.md)

### `all`

```
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no les...
```

[↑ Back to docs](socks_c_docs.md)

### `allow_gssapi`

```
  const unsigned char auth = data->set.socks5auth;
  bool allow_gssapi = FALSE;
  struct Curl_dns_entry *dns = NULL;
```

[↑ Back to docs](socks_c_docs.md)

### `allread`

```
  ssize_t nread = 0;
  ssize_t allread = 0;
  int result;
```

[↑ Back to docs](socks_c_docs.md)

### `already`

```
    if(timeout_ms < 0) {
      /* we already got the timeout */
      result = CURLE_OPERATION_TIMEDOUT;
```

[↑ Back to docs](socks_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_c_docs.md)

### `always`

```

/* always use this function to change state, to make debugging easier */
static void socksstate(struct socks_state *sx, struct Curl_easy *data,
```

[↑ Back to docs](socks_c_docs.md)

### `amount`

```
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no les...
```

[↑ Back to docs](socks_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_c_docs.md)

### `anymore`

```

        Curl_resolv_unlock(data, dns); /* not used anymore from now on */
      }
```

[↑ Back to docs](socks_c_docs.md)

### `anything`

```

    /* socks4a does not resolve anything locally */
    sxstate(sx, data, CONNECT_REQ_INIT);
```

[↑ Back to docs](socks_c_docs.md)

### `append`

```
        socksreq[7] = 1;
        /* append hostname */
        hostnamelen = strlen(sx->hostname) + 1; /* length including NUL */
```

[↑ Back to docs](socks_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](socks_c_docs.md)

### `async`

```
#ifdef CURLRES_ASYNCH
      data->state.async.dns = dns;
      data->state.async.done = TRUE;
```

[↑ Back to docs](socks_c_docs.md)

### `attempted`

```
    failf(data,
          "Undocumented SOCKS5 mode attempted to be used by server.");
    return CURLPX_UNKNOWN_MODE;
```

[↑ Back to docs](socks_c_docs.md)

### `auth`

```
  CONNECT_GSSAPI_INIT, /* 5 */
  CONNECT_AUTH_INIT, /* 6 setup outgoing auth buffer */
  CONNECT_AUTH_SEND, /* 7 send auth */
```

[↑ Back to docs](socks_c_docs.md)

### `authenticated`

```

    /* Everything is good so far, user was authenticated! */
    sxstate(sx, data, CONNECT_REQ_INIT);
```

[↑ Back to docs](socks_c_docs.md)

### `authentication`

```
    socksreq[idx++] = 5;   /* version */
    idx++;                 /* number of authentication methods */
    socksreq[idx++] = 0;   /* no authentica...
```

[↑ Back to docs](socks_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_c_docs.md)

### `avoid`

```
    /* Fix: in general, returned BND.ADDR is variable length parameter by RFC
       1928, so the reply packet should be read until the end to avoid e...
```

[↑ Back to docs](socks_c_docs.md)


## B

### `BLOCKING`

```
 *
 * This is STUPID BLOCKING behavior. Only used by the SOCKS GSSAPI functions.
 */
```

[↑ Back to docs](socks_c_docs.md)

### `BND`

```
        +----+-----+-------+------+----------+----------+
        |VER | REP |  RSV  | ATYP | BND.ADDR | BND.PORT |
        +----+-----+-------+------...
```

[↑ Back to docs](socks_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socks_c_docs.md)

### `because`

```
   * 91: request rejected or failed
   * 92: request rejected because SOCKS server cannot connect to
   *     identd on the client
```

[↑ Back to docs](socks_c_docs.md)

### `been`

```

/* After a TCP connection to the proxy has been verified, this function does
   the next magic steps. If 'done' is not set TRUE, it is not done yet a...
```

[↑ Back to docs](socks_c_docs.md)

### `behavior`

```
 *
 * This is STUPID BLOCKING behavior. Only used by the SOCKS GSSAPI functions.
 */
```

[↑ Back to docs](socks_c_docs.md)

### `below`

```
  if(!cf->connected && sx) {
    /* If we are not connected, the filter below is and has nothing
     * to wait on, we determine what to wait for. */
```

[↑ Back to docs](socks_c_docs.md)

### `besides`

```
    }
    else if(socksreq[1]) { /* Anything besides 0 is an error */
      CURLproxycode rc = CURLPX_REPLY_UNASSIGNED;
```

[↑ Back to docs](socks_c_docs.md)

### `bits`

```
    conn->ip_version = CURL_IPRESOLVE_V4;
    if(conn->bits.httpproxy)
      infof(data, "SOCKS4%s: connecting to HTTP proxy %s port %d",
```

[↑ Back to docs](socks_c_docs.md)

### `blocking`

```
        sxstate(sx, data, CONNECT_RESOLVING);
        infof(data, "SOCKS4 non-blocking resolve of %s", sx->hostname);
        return CURLPX_OK;
```

[↑ Back to docs](socks_c_docs.md)

### `blocks`

```
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no les...
```

[↑ Back to docs](socks_c_docs.md)

### `bool`

```
  struct connectdata *conn = cf->conn;
  const bool protocol4a =
    (conn->socks_proxy.proxytype == CURLPROXY_SOCKS4A) ? TRUE : FALSE;
```

[↑ Back to docs](socks_c_docs.md)

### `bother`

```
  if(oldstate == state)
    /* do not bother when the new state is the same as the old state */
    return;
```

[↑ Back to docs](socks_c_docs.md)

### `break`

```
      result = CURLE_OPERATION_TIMEDOUT;
      break;
    }
```

[↑ Back to docs](socks_c_docs.md)

### `buf`

```
  CONNECT_GSSAPI_INIT, /* 5 */
  CONNECT_AUTH_INIT, /* 6 setup outgoing auth buffer */
  CONNECT_AUTH_SEND, /* 7 send auth */
```

[↑ Back to docs](socks_c_docs.md)

### `buffer`

```
  CONNECT_GSSAPI_INIT, /* 5 */
  CONNECT_AUTH_INIT, /* 6 setup outgoing auth buffer */
  CONNECT_AUTH_SEND, /* 7 send auth */
```

[↑ Back to docs](socks_c_docs.md)

### `buffersize`

```
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no les...
```

[↑ Back to docs](socks_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_c_docs.md)

### `byte`

```
  enum connect_t state;
  ssize_t outstanding;  /* send this many bytes more */
  unsigned char buffer[CURL_SOCKS_BUF_SIZE];
```

[↑ Back to docs](socks_c_docs.md)

### `bytes`

```
  enum connect_t state;
  ssize_t outstanding;  /* send this many bytes more */
  unsigned char buffer[CURL_SOCKS_BUF_SIZE];
```

[↑ Back to docs](socks_c_docs.md)


## C

### `CF_TYPE_IP_CONNECT`

```
  "SOCKS-PROXYY",
  CF_TYPE_IP_CONNECT|CF_TYPE_PROXY,
  0,
```

[↑ Back to docs](socks_c_docs.md)

### `CF_TYPE_PROXY`

```
  "SOCKS-PROXYY",
  CF_TYPE_IP_CONNECT|CF_TYPE_PROXY,
  0,
```

[↑ Back to docs](socks_c_docs.md)

### `CONNECT_AUTH_INIT`

```
  CONNECT_GSSAPI_INIT, /* 5 */
  CONNECT_AUTH_INIT, /* 6 setup outgoing auth buffer */
  CONNECT_AUTH_SEND, /* 7 send auth */
```

[↑ Back to docs](socks_c_docs.md)

### `CONNECT_AUTH_READ`

```
  CONNECT_AUTH_SEND, /* 7 send auth */
  CONNECT_AUTH_READ, /* 8 read auth response */
  CONNECT_REQ_INIT,  /* 9 init SOCKS "request" */
```

[↑ Back to docs](socks_c_docs.md)

### `CONNECT_AUTH_SEND`

```
  CONNECT_AUTH_INIT, /* 6 setup outgoing auth buffer */
  CONNECT_AUTH_SEND, /* 7 send auth */
  CONNECT_AUTH_READ, /* 8 read auth response */
```

[↑ Back to docs](socks_c_docs.md)

### `CONNECT_DONE`

```
  CONNECT_REQ_READ_MORE, /* 16 */
  CONNECT_DONE /* 17 connected fine to the remote or the SOCKS proxy */
};
```

[↑ Back to docs](socks_c_docs.md)

### `CONNECT_GSSAPI_INIT`

```
  CONNECT_SOCKS_READ, /* 4 read server response */
  CONNECT_GSSAPI_INIT, /* 5 */
  CONNECT_AUTH_INIT, /* 6 setup outgoing auth buffer */
```

[↑ Back to docs](socks_c_docs.md)

### `CONNECT_INIT`

```
enum connect_t {
  CONNECT_INIT,
  CONNECT_SOCKS_INIT, /* 1 */
```

[↑ Back to docs](socks_c_docs.md)

### `CONNECT_REQ_INIT`

```
  CONNECT_AUTH_READ, /* 8 read auth response */
  CONNECT_REQ_INIT,  /* 9 init SOCKS "request" */
  CONNECT_RESOLVING, /* 10 */
```

[↑ Back to docs](socks_c_docs.md)

### `CONNECT_REQ_READ`

```
  CONNECT_REQ_SENDING, /* 14 */
  CONNECT_REQ_READ,  /* 15 */
  CONNECT_REQ_READ_MORE, /* 16 */
```

[↑ Back to docs](socks_c_docs.md)

### `CONNECT_REQ_READ_MORE`

```
  CONNECT_REQ_READ,  /* 15 */
  CONNECT_REQ_READ_MORE, /* 16 */
  CONNECT_DONE /* 17 connected fine to the remote or the SOCKS proxy */
```

[↑ Back to docs](socks_c_docs.md)

### `CONNECT_REQ_SEND`

```
  CONNECT_RESOLVE_REMOTE, /* 12 */
  CONNECT_REQ_SEND,  /* 13 */
  CONNECT_REQ_SENDING, /* 14 */
```

[↑ Back to docs](socks_c_docs.md)

### `CONNECT_REQ_SENDING`

```
  CONNECT_REQ_SEND,  /* 13 */
  CONNECT_REQ_SENDING, /* 14 */
  CONNECT_REQ_READ,  /* 15 */
```

[↑ Back to docs](socks_c_docs.md)

### `CONNECT_RESOLVED`

```
  CONNECT_RESOLVING, /* 10 */
  CONNECT_RESOLVED,  /* 11 */
  CONNECT_RESOLVE_REMOTE, /* 12 */
```

[↑ Back to docs](socks_c_docs.md)

### `CONNECT_RESOLVE_REMOTE`

```
  CONNECT_RESOLVED,  /* 11 */
  CONNECT_RESOLVE_REMOTE, /* 12 */
  CONNECT_REQ_SEND,  /* 13 */
```

[↑ Back to docs](socks_c_docs.md)

### `CONNECT_RESOLVING`

```
  CONNECT_REQ_INIT,  /* 9 init SOCKS "request" */
  CONNECT_RESOLVING, /* 10 */
  CONNECT_RESOLVED,  /* 11 */
```

[↑ Back to docs](socks_c_docs.md)

### `CONNECT_SOCKS_INIT`

```
  CONNECT_INIT,
  CONNECT_SOCKS_INIT, /* 1 */
  CONNECT_SOCKS_SEND, /* 2 waiting to send more first data */
```

[↑ Back to docs](socks_c_docs.md)

### `CONNECT_SOCKS_READ`

```
  CONNECT_SOCKS_SEND, /* 2 waiting to send more first data */
  CONNECT_SOCKS_READ_INIT, /* 3 set up read */
  CONNECT_SOCKS_READ, /* 4 read server re...
```

[↑ Back to docs](socks_c_docs.md)

### `CONNECT_SOCKS_READ_INIT`

```
  CONNECT_SOCKS_SEND, /* 2 waiting to send more first data */
  CONNECT_SOCKS_READ_INIT, /* 3 set up read */
  CONNECT_SOCKS_READ, /* 4 read server re...
```

[↑ Back to docs](socks_c_docs.md)

### `CONNECT_SOCKS_SEND`

```
  CONNECT_SOCKS_INIT, /* 1 */
  CONNECT_SOCKS_SEND, /* 2 waiting to send more first data */
  CONNECT_SOCKS_READ_INIT, /* 3 set up read */
```

[↑ Back to docs](socks_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_c_docs.md)

### `CURLAUTH_BASIC`

```

  DEBUGASSERT(auth & (CURLAUTH_BASIC | CURLAUTH_GSSAPI));
  switch(sx->state) {
```

[↑ Back to docs](socks_c_docs.md)

### `CURLAUTH_GSSAPI`

```

  DEBUGASSERT(auth & (CURLAUTH_BASIC | CURLAUTH_GSSAPI));
  switch(sx->state) {
```

[↑ Back to docs](socks_c_docs.md)

### `CURLE_AGAIN`

```
      result = (int)err;
      if(CURLE_AGAIN == err)
        continue;
```

[↑ Back to docs](socks_c_docs.md)

### `CURLE_COULDNT_CONNECT`

```
    failf(data, "unknown proxytype option given");
    result = CURLE_COULDNT_CONNECT;
  } /* switch proxytype */
```

[↑ Back to docs](socks_c_docs.md)

### `CURLE_OK`

```
  int result;
  CURLcode err = CURLE_OK;

```

[↑ Back to docs](socks_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
      /* we already got the timeout */
      result = CURLE_OPERATION_TIMEDOUT;
      break;
```

[↑ Back to docs](socks_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    if(!sx)
      return CURLE_OUT_OF_MEMORY;
    cf->ctx = sx;
```

[↑ Back to docs](socks_c_docs.md)

### `CURLE_PROXY`

```
  if(pxresult) {
    result = CURLE_PROXY;
    data->info.pxcode = pxresult;
```

[↑ Back to docs](socks_c_docs.md)

### `CURLOPT_SOCKS5_AUTH`

```
      infof(data,
            "warning: unsupported value passed to CURLOPT_SOCKS5_AUTH: %u",
            auth);
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPROXY_SOCKS4`

```
  const bool protocol4a =
    (conn->socks_proxy.proxytype == CURLPROXY_SOCKS4A) ? TRUE : FALSE;
  unsigned char *socksreq = sx->buffer;
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPROXY_SOCKS4A`

```
  const bool protocol4a =
    (conn->socks_proxy.proxytype == CURLPROXY_SOCKS4A) ? TRUE : FALSE;
  unsigned char *socksreq = sx->buffer;
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPROXY_SOCKS5`

```
  bool socks5_resolve_local =
    (conn->socks_proxy.proxytype == CURLPROXY_SOCKS5) ? TRUE : FALSE;
  const size_t hostname_len = strlen(sx->hostname)...
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPROXY_SOCKS5_HOSTNAME`

```
  case CURLPROXY_SOCKS5:
  case CURLPROXY_SOCKS5_HOSTNAME:
    pxresult = do_SOCKS5(cf, sxstate, data);
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_BAD_ADDRESS_TYPE`

```
        if(1 != Curl_inet_pton(AF_INET6, sx->hostname, ip6))
          return CURLPX_BAD_ADDRESS_TYPE;
        socksreq[len++] = 4;
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_BAD_VERSION`

```
          "SOCKS4 reply has wrong version, version should be 0.");
    return CURLPX_BAD_VERSION;
  }
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_CLOSED`

```
      failf(data, "connection to proxy closed");
      return CURLPX_CLOSED;
    }
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_GSSAPI`

```
        failf(data, "Unable to negotiate SOCKS5 GSS-API context.");
        return CURLPX_GSSAPI;
      }
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_GSSAPI_PERMSG`

```
              "SOCKS5 GSSAPI per-message authentication is not supported.");
        return CURLPX_GSSAPI_PERMSG;
      }
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_GSSAPI_PROTECTION`

```
      failf(data, "SOCKS5 GSS-API protection not yet implemented.");
      return CURLPX_GSSAPI_PROTECTION;
    }
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_IDENTD`

```
          (unsigned char)socksreq[1]);
    return CURLPX_IDENTD;
  case 93:
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_IDENTD_DIFFER`

```
          (unsigned char)socksreq[1]);
    return CURLPX_IDENTD_DIFFER;
  default:
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_LONG_HOSTNAME`

```
          failf(data, "SOCKS4: too long hostname");
          return CURLPX_LONG_HOSTNAME;
        }
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_LONG_PASSWD`

```
        failf(data, "Excessive password length for proxy auth");
        return CURLPX_LONG_PASSWD;
      }
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_LONG_USER`

```
        failf(data, "Too long SOCKS proxy username");
        return CURLPX_LONG_USER;
      }
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_NO_AUTH`

```
        failf(data, "No authentication method was acceptable.");
        return CURLPX_NO_AUTH;
      }
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_OK`

```
    if(CURLE_AGAIN == result) {
      return CURLPX_OK;
    }
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_RECV_ADDRESS`

```
  case CONNECT_REQ_READ_MORE:
    presult = socks_state_recv(cf, sx, data, CURLPX_RECV_ADDRESS,
                               "SOCKS5 connect request...
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_RECV_AUTH`

```
  case CONNECT_AUTH_READ:
    presult = socks_state_recv(cf, sx, data, CURLPX_RECV_AUTH,
                               "SOCKS5 sub-negotiation respon...
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_RECV_CONNECT`

```
    /* Receive response */
    presult = socks_state_recv(cf, sx, data, CURLPX_RECV_CONNECT,
                               "connect request ack");
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_RECV_REQACK`

```
  case CONNECT_REQ_READ:
    presult = socks_state_recv(cf, sx, data, CURLPX_RECV_REQACK,
                               "SOCKS5 connect request ack")...
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_REPLY_ADDRESS_TYPE_NOT_SUPPORTED`

```
          CURLPX_REPLY_COMMAND_NOT_SUPPORTED,
          CURLPX_REPLY_ADDRESS_TYPE_NOT_SUPPORTED,
        };
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_REPLY_COMMAND_NOT_SUPPORTED`

```
          CURLPX_REPLY_TTL_EXPIRED,
          CURLPX_REPLY_COMMAND_NOT_SUPPORTED,
          CURLPX_REPLY_ADDRESS_TYPE_NOT_SUPPORTED,
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_REPLY_CONNECTION_REFUSED`

```
          CURLPX_REPLY_HOST_UNREACHABLE,
          CURLPX_REPLY_CONNECTION_REFUSED,
          CURLPX_REPLY_TTL_EXPIRED,
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_REPLY_GENERAL_SERVER_FAILURE`

```
          CURLPX_OK,
          CURLPX_REPLY_GENERAL_SERVER_FAILURE,
          CURLPX_REPLY_NOT_ALLOWED,
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_REPLY_HOST_UNREACHABLE`

```
          CURLPX_REPLY_NETWORK_UNREACHABLE,
          CURLPX_REPLY_HOST_UNREACHABLE,
          CURLPX_REPLY_CONNECTION_REFUSED,
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_REPLY_NETWORK_UNREACHABLE`

```
          CURLPX_REPLY_NOT_ALLOWED,
          CURLPX_REPLY_NETWORK_UNREACHABLE,
          CURLPX_REPLY_HOST_UNREACHABLE,
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_REPLY_NOT_ALLOWED`

```
          CURLPX_REPLY_GENERAL_SERVER_FAILURE,
          CURLPX_REPLY_NOT_ALLOWED,
          CURLPX_REPLY_NETWORK_UNREACHABLE,
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_REPLY_TTL_EXPIRED`

```
          CURLPX_REPLY_CONNECTION_REFUSED,
          CURLPX_REPLY_TTL_EXPIRED,
          CURLPX_REPLY_COMMAND_NOT_SUPPORTED,
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_REPLY_UNASSIGNED`

```
    else if(socksreq[1]) { /* Anything besides 0 is an error */
      CURLproxycode rc = CURLPX_REPLY_UNASSIGNED;
      int code = socksreq[1];
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_REQUEST_FAILED`

```
          (unsigned char)socksreq[1]);
    return CURLPX_REQUEST_FAILED;
  case 92:
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_RESOLVE_HOST`

```
      if(rc == CURLRESOLV_ERROR)
        return CURLPX_RESOLVE_HOST;
      else if(rc == CURLRESOLV_PENDING) {
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_SEND_AUTH`

```
  case CONNECT_AUTH_SEND:
    presult = socks_state_send(cf, sx, data, CURLPX_SEND_AUTH,
                               "SOCKS5 sub-negotiation reques...
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_SEND_CONNECT`

```
    /* Send request */
    presult = socks_state_send(cf, sx, data, CURLPX_SEND_CONNECT,
                               "SOCKS4 connect request");
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_SEND_REQUEST`

```
  case CONNECT_REQ_SENDING:
    presult = socks_state_send(cf, sx, data, CURLPX_SEND_REQUEST,
                               "SOCKS5 connect request")...
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_UNKNOWN_FAIL`

```
          (unsigned char)socksreq[1]);
    return CURLPX_UNKNOWN_FAIL;
  }
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_UNKNOWN_MODE`

```
          "Undocumented SOCKS5 mode attempted to be used by server.");
    return CURLPX_UNKNOWN_MODE;
#if defined(HAVE_GSSAPI) || defined(USE_WINDOWS...
```

[↑ Back to docs](socks_c_docs.md)

### `CURLPX_USER_REJECTED`

```
            socksreq[0], socksreq[1]);
      return CURLPX_USER_REJECTED;
    }
```

[↑ Back to docs](socks_c_docs.md)

### `CURLRESOLV_ERROR`

```

      if(rc == CURLRESOLV_ERROR)
        return CURLPX_RESOLVE_HOST;
```

[↑ Back to docs](socks_c_docs.md)

### `CURLRESOLV_PENDING`

```
        return CURLPX_RESOLVE_HOST;
      else if(rc == CURLRESOLV_PENDING) {
        sxstate(sx, data, CONNECT_RESOLVING);
```

[↑ Back to docs](socks_c_docs.md)

### `CURLRES_ASYNCH`

```
    if(dns) {
#ifdef CURLRES_ASYNCH
      data->state.async.dns = dns;
```

[↑ Back to docs](socks_c_docs.md)

### `CURL_DISABLE_PROXY`

```

#if !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](socks_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```

#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
#define DEBUG_AND_VERBOSE
```

[↑ Back to docs](socks_c_docs.md)

### `CURL_IPRESOLVE_V4`

```
    /* SOCKS4 can only do IPv4, insist! */
    conn->ip_version = CURL_IPRESOLVE_V4;
    if(conn->bits.httpproxy)
```

[↑ Back to docs](socks_c_docs.md)

### `CURL_IPRESOLVE_WHATEVER`

```
#ifdef USE_IPV6
    if(data->set.ipver != CURL_IPRESOLVE_WHATEVER) {
      int wanted_family = data->set.ipver == CURL_IPRESOLVE_V4 ?
```

[↑ Back to docs](socks_c_docs.md)

### `CURL_SOCKS_BUF_SIZE`

```

#define CURL_SOCKS_BUF_SIZE 600

```

[↑ Back to docs](socks_c_docs.md)

### `CURLcode`

```
  int result;
  CURLcode err = CURLE_OK;

```

[↑ Back to docs](socks_c_docs.md)

### `CURLproxycode`

```

static CURLproxycode socks_state_send(struct Curl_cfilter *cf,
                                      struct socks_state *sx,
```

[↑ Back to docs](socks_c_docs.md)

### `Calculate`

```

    /* Calculate real packet size */
    if(socksreq[3] == 3) {
```

[↑ Back to docs](socks_c_docs.md)

### `Compose`

```
    /*
     * Compose socks4 request
     *
```

[↑ Back to docs](socks_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_SOCKS5_gssapi_negotiate`

```
      sxstate(sx, data, CONNECT_GSSAPI_INIT);
      result = Curl_SOCKS5_gssapi_negotiate(cf, data);
      if(result) {
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_addrinfo`

```
  {
    struct Curl_addrinfo *hp = NULL;
    /*
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_blockread_all`

```
 */
int Curl_blockread_all(struct Curl_cfilter *cf,
                       struct Curl_easy *data,   /* transfer */
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_cf_create`

```
  (void)data;
  result = Curl_cf_create(&cf, &Curl_cft_socks_proxy, NULL);
  if(!result)
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_cf_def_cntrl`

```
  Curl_cf_def_recv,
  Curl_cf_def_cntrl,
  Curl_cf_def_conn_is_alive,
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_cf_def_conn_is_alive`

```
  Curl_cf_def_cntrl,
  Curl_cf_def_conn_is_alive,
  Curl_cf_def_conn_keep_alive,
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_cf_def_conn_keep_alive`

```
  Curl_cf_def_conn_is_alive,
  Curl_cf_def_conn_keep_alive,
  Curl_cf_def_query,
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_cf_def_data_pending`

```
  socks_cf_adjust_pollset,
  Curl_cf_def_data_pending,
  Curl_cf_def_send,
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_cf_def_query`

```
  Curl_cf_def_conn_keep_alive,
  Curl_cf_def_query,
};
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_cf_def_recv`

```
  Curl_cf_def_send,
  Curl_cf_def_recv,
  Curl_cf_def_cntrl,
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_cf_def_send`

```
  Curl_cf_def_data_pending,
  Curl_cf_def_send,
  Curl_cf_def_recv,
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_cf_def_shutdown`

```
  socks_proxy_cf_close,
  Curl_cf_def_shutdown,
  socks_cf_get_host,
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_cf_socks_proxy_insert_after`

```

CURLcode Curl_cf_socks_proxy_insert_after(struct Curl_cfilter *cf_at,
                                          struct Curl_easy *data)
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_cfilter`

```
 */
int Curl_blockread_all(struct Curl_cfilter *cf,
                       struct Curl_easy *data,   /* transfer */
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_cft_socks_proxy`

```

struct Curl_cftype Curl_cft_socks_proxy = {
  "SOCKS-PROXYY",
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_cftype`

```

struct Curl_cftype Curl_cft_socks_proxy = {
  "SOCKS-PROXYY",
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_conn_cf_get_socket`

```
     * to wait on, we determine what to wait for. */
    curl_socket_t sock = Curl_conn_cf_get_socket(cf, data);
    switch(sx->state) {
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_conn_cf_insert_after`

```
  if(!result)
    Curl_conn_cf_insert_after(cf_at, cf);
  return result;
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_conn_cf_recv`

```
    }
    nread = Curl_conn_cf_recv(cf->next, data, buf, buffersize, &err);
    if(nread <= 0) {
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_conn_cf_send`

```

  nwritten = Curl_conn_cf_send(cf->next, data, (char *)sx->outp,
                               sx->outstanding, &result);
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_dns_entry`

```
  CURLproxycode presult;
  struct Curl_dns_entry *dns = NULL;

```

[↑ Back to docs](socks_c_docs.md)

### `Curl_easy`

```
int Curl_blockread_all(struct Curl_cfilter *cf,
                       struct Curl_easy *data,   /* transfer */
                       char *buf,     ...
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_fetch_addr`

```
    /* check if we have the name resolved by now */
    dns = Curl_fetch_addr(data, sx->hostname, conn->primary.remote_port);

```

[↑ Back to docs](socks_c_docs.md)

### `Curl_inet_pton`

```
        char ip6[16];
        if(1 != Curl_inet_pton(AF_INET6, sx->hostname, ip6))
          return CURLPX_BAD_ADDRESS_TYPE;
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_pollset_set_in_only`

```
    case CONNECT_REQ_READ_MORE:
      Curl_pollset_set_in_only(data, ps, sock);
      break;
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_pollset_set_out_only`

```
    default:
      Curl_pollset_set_out_only(data, ps, sock);
      break;
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_printable_address`

```
        char buf[64];
        Curl_printable_address(hp, buf, sizeof(buf));

```

[↑ Back to docs](socks_c_docs.md)

### `Curl_read`

```
/*
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no ...
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_resolv`

```
      enum resolve_t rc =
        Curl_resolv(data, sx->hostname, sx->remote_port, TRUE, &dns);

```

[↑ Back to docs](socks_c_docs.md)

### `Curl_resolv_check`

```
    else {
      result = Curl_resolv_check(data, &dns);
      if(!dns) {
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_resolv_unlock`

```

        Curl_resolv_unlock(data, dns); /* not used anymore from now on */
      }
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_timeleft`

```
  for(;;) {
    timediff_t timeout_ms = Curl_timeleft(data, NULL, TRUE);
    if(timeout_ms < 0) {
```

[↑ Back to docs](socks_c_docs.md)

### `Curl_verboseconnect`

```
    cf->connected = TRUE;
    Curl_verboseconnect(data, conn, cf->sockindex);
    socks_proxy_cf_free(cf);
```

[↑ Back to docs](socks_c_docs.md)

### `call`

```

    /* socks4a does not resolve anything locally */
    sxstate(sx, data, CONNECT_REQ_INIT);
```

[↑ Back to docs](socks_c_docs.md)

### `called`

```
   the next magic steps. If 'done' is not set TRUE, it is not done yet and
   must be called again.

```

[↑ Back to docs](socks_c_docs.md)

### `calloc`

```
  if(!sx) {
    sx = calloc(1, sizeof(*sx));
    if(!sx)
```

[↑ Back to docs](socks_c_docs.md)

### `can`

```
  case CONNECT_SOCKS_INIT:
    /* SOCKS4 can only do IPv4, insist! */
    conn->ip_version = CURL_IPRESOLVE_V4;
```

[↑ Back to docs](socks_c_docs.md)

### `cannot`

```
    /*
     * We cannot use 'hostent' as a struct that Curl_resolv() returns. It
     * returns a Curl_addrinfo pointer that may not always look the s...
```

[↑ Back to docs](socks_c_docs.md)

### `case`

```
  switch(sx->state) {
  case CONNECT_SOCKS_INIT:
    /* SOCKS4 can only do IPv4, insist! */
```

[↑ Back to docs](socks_c_docs.md)

### `cf_at`

```

CURLcode Curl_cf_socks_proxy_insert_after(struct Curl_cfilter *cf_at,
                                          struct Curl_easy *data)
```

[↑ Back to docs](socks_c_docs.md)

### `cfilters`

```
#include "select.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](socks_c_docs.md)

### `cft`

```

  result = cf->next->cft->do_connect(cf->next, data, blocking, done);
  if(result || !*done)
```

[↑ Back to docs](socks_c_docs.md)

### `change`

```

/* always use this function to change state, to make debugging easier */
static void socksstate(struct socks_state *sx, struct Curl_easy *data,
```

[↑ Back to docs](socks_c_docs.md)

### `chapter`

```

    /* RFC1928 chapter 5 specifies max 255 chars for domain name in packet */
    if(!socks5_resolve_local && hostname_len > 255) {
```

[↑ Back to docs](socks_c_docs.md)

### `char`

```
  ssize_t outstanding;  /* send this many bytes more */
  unsigned char buffer[CURL_SOCKS_BUF_SIZE];
  unsigned char *outp; /* send from this pointer ...
```

[↑ Back to docs](socks_c_docs.md)

### `chars`

```

    /* RFC1928 chapter 5 specifies max 255 chars for domain name in packet */
    if(!socks5_resolve_local && hostname_len > 255) {
```

[↑ Back to docs](socks_c_docs.md)

### `check`

```
  case CONNECT_RESOLVING:
    /* check if we have the name resolved by now */
    dns = Curl_fetch_addr(data, sx->hostname, conn->primary.remote_port)...
```

[↑ Back to docs](socks_c_docs.md)

### `client`

```
   * 92: request rejected because SOCKS server cannot connect to
   *     identd on the client
   * 93: request rejected because the client program an...
```

[↑ Back to docs](socks_c_docs.md)

### `closed`

```
    else if(CURLE_OK == result) {
      /* connection closed */
      failf(data, "connection to proxy closed");
```

[↑ Back to docs](socks_c_docs.md)

### `code`

```
  int result;
  CURLcode err = CURLE_OK;

```

[↑ Back to docs](socks_c_docs.md)

### `com`

```
* Reference :
*   https://www.openssh.com/txt/socks4.protocol
*
```

[↑ Back to docs](socks_c_docs.md)

### `communication`

```

    infof(data, "SOCKS4 communication to %s:%d",
          sx->hostname, sx->remote_port);
```

[↑ Back to docs](socks_c_docs.md)

### `complete`

```
    failf(data,
          "cannot complete SOCKS4 connection to %d.%d.%d.%d:%d. (%d)"
          ", request rejected or failed.",
```

[↑ Back to docs](socks_c_docs.md)

### `configure`

```

/* make sure we configure it not too low */
#if CURL_SOCKS_BUF_SIZE < 600
```

[↑ Back to docs](socks_c_docs.md)

### `conn`

```
#include "cfilters.h"
#include "connect.h"
#include "timeval.h"
```

[↑ Back to docs](socks_c_docs.md)

### `conn_to_host`

```
      conn->http_proxy.host.name :
      conn->bits.conn_to_host ?
      conn->conn_to_host.name :
```

[↑ Back to docs](socks_c_docs.md)

### `conn_to_port`

```
      sockindex == SECONDARYSOCKET ? conn->secondary_port :
      conn->bits.conn_to_port ? conn->conn_to_port :
      conn->remote_port;
```

[↑ Back to docs](socks_c_docs.md)

### `connect`

```
#include "cfilters.h"
#include "connect.h"
#include "timeval.h"
```

[↑ Back to docs](socks_c_docs.md)

### `connect_t`

```
/* for the (SOCKS) connect state machine */
enum connect_t {
  CONNECT_INIT,
```

[↑ Back to docs](socks_c_docs.md)

### `connectdata`

```
{
  struct connectdata *conn = cf->conn;
  const bool protocol4a =
```

[↑ Back to docs](socks_c_docs.md)

### `connected`

```
  CONNECT_REQ_READ_MORE, /* 16 */
  CONNECT_DONE /* 17 connected fine to the remote or the SOCKS proxy */
};
```

[↑ Back to docs](socks_c_docs.md)

### `connecting`

```
    if(conn->bits.httpproxy)
      infof(data, "SOCKS4%s: connecting to HTTP proxy %s port %d",
            protocol4a ? "a" : "", sx->hostname, sx->r...
```

[↑ Back to docs](socks_c_docs.md)

### `connection`

```
    else if(CURLE_OK == result) {
      /* connection closed */
      failf(data, "connection to proxy closed");
```

[↑ Back to docs](socks_c_docs.md)

### `const`

```

  const char *hostname;
  int remote_port;
```

[↑ Back to docs](socks_c_docs.md)

### `context`

```
      if(result) {
        failf(data, "Unable to negotiate SOCKS5 GSS-API context.");
        return CURLPX_GSSAPI;
```

[↑ Back to docs](socks_c_docs.md)

### `continue`

```
      if(CURLE_AGAIN == err)
        continue;
      if(err) {
```

[↑ Back to docs](socks_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socks_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_c_docs.md)

### `ctx`

```
{
  struct socks_state *sxstate = cf->ctx;
  if(sxstate) {
```

[↑ Back to docs](socks_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_c_docs.md)

### `curl_easy_strerror`

```
    failf(data, "Failed to send %s: %s", description,
          curl_easy_strerror(result));
    return failcode;
```

[↑ Back to docs](socks_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](socks_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](socks_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](socks_c_docs.md)

### `curl_socket_t`

```
     * to wait on, we determine what to wait for. */
    curl_socket_t sock = Curl_conn_cf_get_socket(cf, data);
    switch(sx->state) {
```

[↑ Back to docs](socks_c_docs.md)

### `currently`

```
    /*
     * This is currently not supporting "Identification Protocol (RFC1413)".
     */
```

[↑ Back to docs](socks_c_docs.md)


## D

### `DEBUGASSERT`

```
  }
  DEBUGASSERT(sx->outstanding >= nwritten);
  /* not done, remain in state */
```

[↑ Back to docs](socks_c_docs.md)

### `DEBUGBUILD`

```

#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
#define DEBUG_AND_VERBOSE
```

[↑ Back to docs](socks_c_docs.md)

### `DEBUG_AND_VERBOSE`

```
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
#define DEBUG_AND_VERBOSE
#define sxstate(x,d,y) socksstate(x,d,y, __LINE__)
```

[↑ Back to docs](socks_c_docs.md)

### `DNS`

```

    /* DNS resolve only for SOCKS4, not SOCKS4a */
    if(!protocol4a) {
```

[↑ Back to docs](socks_c_docs.md)

### `DONE`

```
  CONNECT_REQ_READ_MORE, /* 16 */
  CONNECT_DONE /* 17 connected fine to the remote or the SOCKS proxy */
};
```

[↑ Back to docs](socks_c_docs.md)

### `DSTIP`

```
     *     +----+----+----+----+----+----+----+----+----+----+....+----+
     *     | VN | CD | DSTPORT |      DSTIP        | USERID       |NULL|
    ...
```

[↑ Back to docs](socks_c_docs.md)

### `DSTPORT`

```
     *     +----+----+----+----+----+----+----+----+----+----+....+----+
     *     | VN | CD | DSTPORT |      DSTIP        | USERID       |NULL|
    ...
```

[↑ Back to docs](socks_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](socks_c_docs.md)

### `Does`

```
/*
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no ...
```

[↑ Back to docs](socks_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](socks_c_docs.md)

### `data`

```

#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](socks_c_docs.md)

### `debugging`

```

/* always use this function to change state, to make debugging easier */
static void socksstate(struct socks_state *sx, struct Curl_easy *data,
```

[↑ Back to docs](socks_c_docs.md)

### `decrypt_gssapi_blockread`

```
    if(!conn->socks5_gssapi_enctype) {
      /* decrypt_gssapi_blockread already read the whole packet */
#endif
```

[↑ Back to docs](socks_c_docs.md)

### `default`

```
    break;
  default: /* lots of unused states in SOCKS4 */
    break;
```

[↑ Back to docs](socks_c_docs.md)

### `define`

```

#if !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](socks_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](socks_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_c_docs.md)

### `description`

```
                                      CURLproxycode failcode,
                                      const char *description)
{
```

[↑ Back to docs](socks_c_docs.md)

### `dest`

```
* This function logs in to a SOCKS4 proxy and sends the specifics to the final
* destination server.
*
```

[↑ Back to docs](socks_c_docs.md)

### `destination`

```
* This function logs in to a SOCKS4 proxy and sends the specifics to the final
* destination server.
*
```

[↑ Back to docs](socks_c_docs.md)

### `determine`

```
    /* If we are not connected, the filter below is and has nothing
     * to wait on, we determine what to wait for. */
    curl_socket_t sock = Curl...
```

[↑ Back to docs](socks_c_docs.md)

### `different`

```
   * 93: request rejected because the client program and identd
   *     report different user-ids
   */
```

[↑ Back to docs](socks_c_docs.md)

### `disable`

```
    if(!(auth & CURLAUTH_BASIC))
      /* disable username/password auth */
      sx->proxy_user = NULL;
```

[↑ Back to docs](socks_c_docs.md)

### `dispname`

```
    *phost = cf->conn->socks_proxy.host.name;
    *pdisplay_host = cf->conn->http_proxy.host.dispname;
    *pport = (int)cf->conn->socks_proxy.port;
```

[↑ Back to docs](socks_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socks_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_c_docs.md)

### `dns`

```
  CURLproxycode presult;
  struct Curl_dns_entry *dns = NULL;

```

[↑ Back to docs](socks_c_docs.md)

### `do_close`

```
  socks_proxy_cf_free(cf);
  cf->next->cft->do_close(cf->next, data);
}
```

[↑ Back to docs](socks_c_docs.md)

### `do_connect`

```

  result = cf->next->cft->do_connect(cf->next, data, blocking, done);
  if(result || !*done)
```

[↑ Back to docs](socks_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_c_docs.md)

### `does`

```

    /* socks4a does not resolve anything locally */
    sxstate(sx, data, CONNECT_REQ_INIT);
```

[↑ Back to docs](socks_c_docs.md)

### `domain`

```

    /* RFC1928 chapter 5 specifies max 255 chars for domain name in packet */
    if(!socks5_resolve_local && hostname_len > 255) {
```

[↑ Back to docs](socks_c_docs.md)

### `done`

```
  DEBUGASSERT(sx->outstanding >= nwritten);
  /* not done, remain in state */
  sx->outstanding -= nwritten;
```

[↑ Back to docs](socks_c_docs.md)


## E

### `Everything`

```

    /* Everything is good so far, user was authenticated! */
    sxstate(sx, data, CONNECT_REQ_INIT);
```

[↑ Back to docs](socks_c_docs.md)

### `Excessive`

```
      if(proxy_user_len > 255) {
        failf(data, "Excessive username length for proxy auth");
        return CURLPX_LONG_USER;
```

[↑ Back to docs](socks_c_docs.md)

### `Extension`

```
* Note :
*   Set protocol4a=true for  "SOCKS 4A (Simple Extension to SOCKS 4 Protocol)"
*   Nonsupport "Identification Protocol (RFC1413)"
```

[↑ Back to docs](socks_c_docs.md)

### `easier`

```

/* always use this function to change state, to make debugging easier */
static void socksstate(struct socks_state *sx, struct Curl_easy *data,
```

[↑ Back to docs](socks_c_docs.md)

### `easy_pollset`

```
                                     struct Curl_easy *data,
                                     struct easy_pollset *ps)
{
```

[↑ Back to docs](socks_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socks_c_docs.md)

### `else`

```
#define sxstate(x,d,y) socksstate(x,d,y, __LINE__)
#else
#define sxstate(x,d,y) socksstate(x,d,y)
```

[↑ Back to docs](socks_c_docs.md)

### `empty`

```
     */
    socksreq[8] = 0; /* ensure empty userid is NUL-terminated */
    if(sx->proxy_user) {
```

[↑ Back to docs](socks_c_docs.md)

### `end`

```
#include <netinet/in.h>
#endif
#ifdef HAVE_ARPA_INET_H
```

[↑ Back to docs](socks_c_docs.md)

### `endif`

```
#include <netinet/in.h>
#endif
#ifdef HAVE_ARPA_INET_H
```

[↑ Back to docs](socks_c_docs.md)

### `ensure`

```
     */
    socksreq[8] = 0; /* ensure empty userid is NUL-terminated */
    if(sx->proxy_user) {
```

[↑ Back to docs](socks_c_docs.md)

### `enum`

```
/* for the (SOCKS) connect state machine */
enum connect_t {
  CONNECT_INIT,
```

[↑ Back to docs](socks_c_docs.md)

### `err`

```
#if CURL_SOCKS_BUF_SIZE < 600
#error CURL_SOCKS_BUF_SIZE must be at least 600
#endif
```

[↑ Back to docs](socks_c_docs.md)

### `error`

```
#if CURL_SOCKS_BUF_SIZE < 600
#error CURL_SOCKS_BUF_SIZE must be at least 600
#endif
```

[↑ Back to docs](socks_c_docs.md)

### `errors`

```
    /* Fix: in general, returned BND.ADDR is variable length parameter by RFC
       1928, so the reply packet should be read until the end to avoid e...
```

[↑ Back to docs](socks_c_docs.md)

### `expect`

```
CONNECT_SOCKS_READ_INIT:
    sx->outstanding = 2; /* expect two bytes */
    sx->outp = socksreq; /* store it here */
```

[↑ Back to docs](socks_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socks_c_docs.md)


## F

### `FALLTHROUGH`

```
    }
    FALLTHROUGH();
  case CONNECT_RESOLVED:
```

[↑ Back to docs](socks_c_docs.md)

### `FALSE`

```
  const bool protocol4a =
    (conn->socks_proxy.proxytype == CURLPROXY_SOCKS4A) ? TRUE : FALSE;
  unsigned char *socksreq = sx->buffer;
```

[↑ Back to docs](socks_c_docs.md)

### `FTP`

```
  if(sx->state == CONNECT_INIT) {
    /* for the secondary socket (FTP), use the "connect to host"
     * but ignore the "connect to port" (use the se...
```

[↑ Back to docs](socks_c_docs.md)

### `Failed`

```
    }
    failf(data, "Failed to send %s: %s", description,
          curl_easy_strerror(result));
```

[↑ Back to docs](socks_c_docs.md)

### `Fix`

```

    /* Fix: in general, returned BND.ADDR is variable length parameter by RFC
       1928, so the reply packet should be read until the end to avoid ...
```

[↑ Back to docs](socks_c_docs.md)

### `fail`

```
                                      struct Curl_easy *data,
                                      CURLproxycode failcode,
                          ...
```

[↑ Back to docs](socks_c_docs.md)

### `failcode`

```
                                      struct Curl_easy *data,
                                      CURLproxycode failcode,
                          ...
```

[↑ Back to docs](socks_c_docs.md)

### `failed`

```
   * 90: request granted
   * 91: request rejected or failed
   * 92: request rejected because SOCKS server cannot connect to
```

[↑ Back to docs](socks_c_docs.md)

### `failf`

```
      /* connection closed */
      failf(data, "connection to proxy closed");
      return CURLPX_CLOSED;
```

[↑ Back to docs](socks_c_docs.md)

### `far`

```

    /* Everything is good so far, user was authenticated! */
    sxstate(sx, data, CONNECT_REQ_INIT);
```

[↑ Back to docs](socks_c_docs.md)

### `field`

```
      if(plen > 255) {
        /* there is no real size limit to this field in the protocol, but
           SOCKS5 limits the proxy user field to 255 ...
```

[↑ Back to docs](socks_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](socks_c_docs.md)

### `filter`

```
#include "select.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](socks_c_docs.md)

### `final`

```
/*
* This function logs in to a SOCKS4 proxy and sends the specifics to the final
* destination server.
```

[↑ Back to docs](socks_c_docs.md)

### `fine`

```

#if !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](socks_c_docs.md)

### `first`

```
  CONNECT_SOCKS_INIT, /* 1 */
  CONNECT_SOCKS_SEND, /* 2 waiting to send more first data */
  CONNECT_SOCKS_READ_INIT, /* 3 set up read */
```

[↑ Back to docs](socks_c_docs.md)

### `fit`

```
    if(sx->proxy_user && proxy_user_len) {
      /* the length must fit in a single byte */
      if(proxy_user_len > 255) {
```

[↑ Back to docs](socks_c_docs.md)

### `following`

```
   * VN is the version of the reply code and should be 0. CD is the result
   * code with one of the following values:
   *
```

[↑ Back to docs](socks_c_docs.md)

### `for`

```
#include "socks.h"
#include "multiif.h" /* for getsock macros */
#include "inet_pton.h"
```

[↑ Back to docs](socks_c_docs.md)

### `format`

```
     *
     * Request format
     *
```

[↑ Back to docs](socks_c_docs.md)

### `found`

```
#endif
      infof(data, "Hostname '%s' was found", sx->hostname);
      sxstate(sx, data, CONNECT_RESOLVED);
```

[↑ Back to docs](socks_c_docs.md)

### `free`

```

static void socks_proxy_cf_free(struct Curl_cfilter *cf)
{
```

[↑ Back to docs](socks_c_docs.md)

### `from`

```
  unsigned char buffer[CURL_SOCKS_BUF_SIZE];
  unsigned char *outp; /* send from this pointer */

```

[↑ Back to docs](socks_c_docs.md)

### `function`

```
/*
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no ...
```

[↑ Back to docs](socks_c_docs.md)

### `functions`

```
/*
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no ...
```

[↑ Back to docs](socks_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](socks_c_docs.md)


## G

### `GSS`

```
  CONNECT_SOCKS_READ, /* 4 read server response */
  CONNECT_GSSAPI_INIT, /* 5 */
  CONNECT_AUTH_INIT, /* 6 setup outgoing auth buffer */
```

[↑ Back to docs](socks_c_docs.md)

### `GSSAPI`

```
  CONNECT_SOCKS_READ, /* 4 read server response */
  CONNECT_GSSAPI_INIT, /* 5 */
  CONNECT_AUTH_INIT, /* 6 setup outgoing auth buffer */
```

[↑ Back to docs](socks_c_docs.md)

### `GSSAPI_INIT`

```
  CONNECT_SOCKS_READ, /* 4 read server response */
  CONNECT_GSSAPI_INIT, /* 5 */
  CONNECT_AUTH_INIT, /* 6 setup outgoing auth buffer */
```

[↑ Back to docs](socks_c_docs.md)

### `general`

```

    /* Fix: in general, returned BND.ADDR is variable length parameter by RFC
       1928, so the reply packet should be read until the end to avoid ...
```

[↑ Back to docs](socks_c_docs.md)

### `get`

```
#include "socks.h"
#include "multiif.h" /* for getsock macros */
#include "inet_pton.h"
```

[↑ Back to docs](socks_c_docs.md)

### `get_host`

```

static void socks_cf_get_host(struct Curl_cfilter *cf,
                              struct Curl_easy *data,
```

[↑ Back to docs](socks_c_docs.md)

### `getsock`

```
#include "socks.h"
#include "multiif.h" /* for getsock macros */
#include "inet_pton.h"
```

[↑ Back to docs](socks_c_docs.md)

### `given`

```
  default:
    failf(data, "unknown proxytype option given");
    result = CURLE_COULDNT_CONNECT;
```

[↑ Back to docs](socks_c_docs.md)

### `good`

```

    /* Everything is good so far, user was authenticated! */
    sxstate(sx, data, CONNECT_REQ_INIT);
```

[↑ Back to docs](socks_c_docs.md)

### `got`

```
    if(timeout_ms < 0) {
      /* we already got the timeout */
      result = CURLE_OPERATION_TIMEDOUT;
```

[↑ Back to docs](socks_c_docs.md)

### `goto`

```
      sxstate(sx, data, CONNECT_RESOLVED);
      goto CONNECT_RESOLVED;
    }
```

[↑ Back to docs](socks_c_docs.md)

### `granted`

```
   *
   * 90: request granted
   * 91: request rejected or failed
```

[↑ Back to docs](socks_c_docs.md)


## H

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](socks_c_docs.md)

### `HAVE_GSSAPI`

```

#if defined(HAVE_GSSAPI) || defined(USE_WINDOWS_SSPI)
/*
```

[↑ Back to docs](socks_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](socks_c_docs.md)

### `HTTP`

```
    if(conn->bits.httpproxy)
      infof(data, "SOCKS4%s: connecting to HTTP proxy %s port %d",
            protocol4a ? "a" : "", sx->hostname, sx->r...
```

[↑ Back to docs](socks_c_docs.md)

### `Helper`

```
/*
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no ...
```

[↑ Back to docs](socks_c_docs.md)

### `Hostname`

```
#endif
      infof(data, "Hostname '%s' was found", sx->hostname);
      sxstate(sx, data, CONNECT_RESOLVED);
```

[↑ Back to docs](socks_c_docs.md)

### `has`

```
    failf(data,
          "SOCKS4 reply has wrong version, version should be 0.");
    return CURLPX_BAD_VERSION;
```

[↑ Back to docs](socks_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](socks_c_docs.md)

### `here`

```
                       struct Curl_easy *data,   /* transfer */
                       char *buf,                /* store read data here */
          ...
```

[↑ Back to docs](socks_c_docs.md)

### `host`

```

  const char *hostname;
  int remote_port;
```

[↑ Back to docs](socks_c_docs.md)

### `hostent`

```
    /*
     * We cannot use 'hostent' as a struct that Curl_resolv() returns. It
     * returns a Curl_addrinfo pointer that may not always look the s...
```

[↑ Back to docs](socks_c_docs.md)

### `hostname`

```

  const char *hostname;
  int remote_port;
```

[↑ Back to docs](socks_c_docs.md)

### `hostname_len`

```
    (conn->socks_proxy.proxytype == CURLPROXY_SOCKS5) ? TRUE : FALSE;
  const size_t hostname_len = strlen(sx->hostname);
  size_t len = 0;
```

[↑ Back to docs](socks_c_docs.md)

### `hostnamelen`

```
      if(protocol4a) {
        size_t hostnamelen = 0;
        socksreq[4] = 0;
```

[↑ Back to docs](socks_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_c_docs.md)

### `http_proxy`

```
      conn->bits.httpproxy ?
      conn->http_proxy.host.name :
      conn->bits.conn_to_host ?
```

[↑ Back to docs](socks_c_docs.md)

### `httpproxy`

```
    conn->ip_version = CURL_IPRESOLVE_V4;
    if(conn->bits.httpproxy)
      infof(data, "SOCKS4%s: connecting to HTTP proxy %s port %d",
```

[↑ Back to docs](socks_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_c_docs.md)


## I

### `INIT`

```
enum connect_t {
  CONNECT_INIT,
  CONNECT_SOCKS_INIT, /* 1 */
```

[↑ Back to docs](socks_c_docs.md)

### `IPv4`

```
  case CONNECT_SOCKS_INIT:
    /* SOCKS4 can only do IPv4, insist! */
    conn->ip_version = CURL_IPRESOLVE_V4;
```

[↑ Back to docs](socks_c_docs.md)

### `IPv6`

```
      struct sockaddr_in6 *saddr_in6;
      socksreq[len++] = 4; /* ATYP: IPv6 = 4 */

```

[↑ Back to docs](socks_c_docs.md)

### `Identification`

```
*   Set protocol4a=true for  "SOCKS 4A (Simple Extension to SOCKS 4 Protocol)"
*   Nonsupport "Identification Protocol (RFC1413)"
*/
```

[↑ Back to docs](socks_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](socks_c_docs.md)

### `identd`

```
   * 92: request rejected because SOCKS server cannot connect to
   *     identd on the client
   * 93: request rejected because the client program an...
```

[↑ Back to docs](socks_c_docs.md)

### `ids`

```
   * 93: request rejected because the client program and identd
   *     report different user-ids
   */
```

[↑ Back to docs](socks_c_docs.md)

### `idx`

```
  unsigned char *socksreq = sx->buffer;
  size_t idx;
  CURLcode result;
```

[↑ Back to docs](socks_c_docs.md)

### `ifdef`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](socks_c_docs.md)

### `ignore`

```
    }
    /* ignore the first (VER) byte */
    else if(socksreq[1]) { /* status */
```

[↑ Back to docs](socks_c_docs.md)

### `implemented`

```
    if(conn->socks5_gssapi_enctype) {
      failf(data, "SOCKS5 GSS-API protection not yet implemented.");
      return CURLPX_GSSAPI_PROTECTION;
```

[↑ Back to docs](socks_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socks_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](socks_c_docs.md)

### `including`

```
      size_t packetsize = 9 +
        strlen((char *)socksreq + 8); /* size including NUL */

```

[↑ Back to docs](socks_c_docs.md)

### `inet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](socks_c_docs.md)

### `inet_pton`

```
#include "multiif.h" /* for getsock macros */
#include "inet_pton.h"
#include "url.h"
```

[↑ Back to docs](socks_c_docs.md)

### `info`

```
#ifdef DEBUG_AND_VERBOSE
  infof(data,
        "SXSTATE: %s => %s; line %d",
```

[↑ Back to docs](socks_c_docs.md)

### `infof`

```
#ifdef DEBUG_AND_VERBOSE
  infof(data,
        "SXSTATE: %s => %s; line %d",
```

[↑ Back to docs](socks_c_docs.md)

### `init`

```
  CONNECT_AUTH_READ, /* 8 read auth response */
  CONNECT_REQ_INIT,  /* 9 init SOCKS "request" */
  CONNECT_RESOLVING, /* 10 */
```

[↑ Back to docs](socks_c_docs.md)

### `initial`

```
    presult = socks_state_send(cf, sx, data, CURLPX_SEND_CONNECT,
                               "initial SOCKS5 request");
    if(CURLPX_OK != presul...
```

[↑ Back to docs](socks_c_docs.md)

### `input`

```
           SOCKS5 limits the proxy user field to 255 bytes and it seems likely
           that a longer field is either a mistake or malicious input *...
```

[↑ Back to docs](socks_c_docs.md)

### `insist`

```
  case CONNECT_SOCKS_INIT:
    /* SOCKS4 can only do IPv4, insist! */
    conn->ip_version = CURL_IPRESOLVE_V4;
```

[↑ Back to docs](socks_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](socks_c_docs.md)

### `invalid`

```

      /* If SOCKS4a, set special invalid IP address 0.0.0.x */
      if(protocol4a) {
```

[↑ Back to docs](socks_c_docs.md)

### `ip4`

```
         IPv4 == 1 */
      unsigned char ip4[4];
#ifdef USE_IPV6
```

[↑ Back to docs](socks_c_docs.md)

### `ip6`

```
      if(conn->bits.ipv6_ip) {
        char ip6[16];
        if(1 != Curl_inet_pton(AF_INET6, sx->hostname, ip6))
```

[↑ Back to docs](socks_c_docs.md)

### `ip_version`

```
    /* SOCKS4 can only do IPv4, insist! */
    conn->ip_version = CURL_IPRESOLVE_V4;
    if(conn->bits.httpproxy)
```

[↑ Back to docs](socks_c_docs.md)

### `ipv6_ip`

```
#ifdef USE_IPV6
      if(conn->bits.ipv6_ip) {
        char ip6[16];
```

[↑ Back to docs](socks_c_docs.md)

### `ipver`

```
#ifdef USE_IPV6
    if(data->set.ipver != CURL_IPRESOLVE_WHATEVER) {
      int wanted_family = data->set.ipver == CURL_IPRESOLVE_V4 ?
```

[↑ Back to docs](socks_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socks_c_docs.md)


## L

### `LSB`

```
    socksreq[2] = (unsigned char)((sx->remote_port >> 8) & 0xff); /* MSB */
    socksreq[3] = (unsigned char)(sx->remote_port & 0xff);        /* LSB *...
```

[↑ Back to docs](socks_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](socks_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](socks_c_docs.md)

### `least`

```
#if CURL_SOCKS_BUF_SIZE < 600
#error CURL_SOCKS_BUF_SIZE must be at least 600
#endif
```

[↑ Back to docs](socks_c_docs.md)

### `len`

```
    if(sx->proxy_user) {
      size_t plen = strlen(sx->proxy_user);
      if(plen > 255) {
```

[↑ Back to docs](socks_c_docs.md)

### `length`

```
        /* append hostname */
        hostnamelen = strlen(sx->hostname) + 1; /* length including NUL */
        if((hostnamelen <= 255) &&
```

[↑ Back to docs](socks_c_docs.md)

### `less`

```
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no les...
```

[↑ Back to docs](socks_c_docs.md)

### `level`

```
       1928, so the reply packet should be read until the end to avoid errors
       at subsequent protocol level.

```

[↑ Back to docs](socks_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_c_docs.md)

### `like`

```
        /* there is no real size limit to this field in the protocol, but
           SOCKS5 limits the proxy user field to 255 bytes and it seems like...
```

[↑ Back to docs](socks_c_docs.md)

### `likely`

```
        /* there is no real size limit to this field in the protocol, but
           SOCKS5 limits the proxy user field to 255 bytes and it seems like...
```

[↑ Back to docs](socks_c_docs.md)

### `limit`

```
      if(plen > 255) {
        /* there is no real size limit to this field in the protocol, but
           SOCKS5 limits the proxy user field to 255 ...
```

[↑ Back to docs](socks_c_docs.md)

### `limits`

```
        /* there is no real size limit to this field in the protocol, but
           SOCKS5 limits the proxy user field to 255 bytes and it seems like...
```

[↑ Back to docs](socks_c_docs.md)

### `line`

```
#ifdef DEBUG_AND_VERBOSE
                       , int lineno
#endif
```

[↑ Back to docs](socks_c_docs.md)

### `lineno`

```
#ifdef DEBUG_AND_VERBOSE
                       , int lineno
#endif
```

[↑ Back to docs](socks_c_docs.md)

### `list`

```
#ifdef DEBUG_AND_VERBOSE
  /* synced with the state list in urldata.h */
  static const char * const socks_statename[] = {
```

[↑ Back to docs](socks_c_docs.md)

### `lists`

```
      if(code < 9) {
        /* RFC 1928 section 6 lists: */
        static const CURLproxycode lookup[] = {
```

[↑ Back to docs](socks_c_docs.md)

### `locally`

```

    /* socks4a does not resolve anything locally */
    sxstate(sx, data, CONNECT_REQ_INIT);
```

[↑ Back to docs](socks_c_docs.md)

### `logs`

```
/*
* This function logs in to a SOCKS4 proxy and sends the specifics to the final
* destination server.
```

[↑ Back to docs](socks_c_docs.md)

### `long`

```
           SOCKS5 limits the proxy user field to 255 bytes and it seems likely
           that a longer field is either a mistake or malicious input *...
```

[↑ Back to docs](socks_c_docs.md)

### `longer`

```
           SOCKS5 limits the proxy user field to 255 bytes and it seems likely
           that a longer field is either a mistake or malicious input *...
```

[↑ Back to docs](socks_c_docs.md)

### `look`

```
     * We cannot use 'hostent' as a struct that Curl_resolv() returns. It
     * returns a Curl_addrinfo pointer that may not always look the same.
  ...
```

[↑ Back to docs](socks_c_docs.md)

### `looks`

```

    /*   username/password request looks like
     * +----+------+----------+------+----------+
```

[↑ Back to docs](socks_c_docs.md)

### `lookup`

```
        /* RFC 1928 section 6 lists: */
        static const CURLproxycode lookup[] = {
          CURLPX_OK,
```

[↑ Back to docs](socks_c_docs.md)

### `lots`

```
    break;
  default: /* lots of unused states in SOCKS4 */
    break;
```

[↑ Back to docs](socks_c_docs.md)

### `low`

```

/* make sure we configure it not too low */
#if CURL_SOCKS_BUF_SIZE < 600
```

[↑ Back to docs](socks_c_docs.md)


## M

### `MAX_IPADR_LEN`

```
  {
    char dest[MAX_IPADR_LEN];  /* printable address */
    struct Curl_addrinfo *hp = NULL;
```

[↑ Back to docs](socks_c_docs.md)

### `MSB`

```
    socksreq[1] = 1; /* connect */
    socksreq[2] = (unsigned char)((sx->remote_port >> 8) & 0xff); /* MSB */
    socksreq[3] = (unsigned char)(sx->r...
```

[↑ Back to docs](socks_c_docs.md)

### `Make`

```
    /*
     * Make connection
     */
```

[↑ Back to docs](socks_c_docs.md)

### `machine`

```

/* for the (SOCKS) connect state machine */
enum connect_t {
```

[↑ Back to docs](socks_c_docs.md)

### `macros`

```
#include "socks.h"
#include "multiif.h" /* for getsock macros */
#include "inet_pton.h"
```

[↑ Back to docs](socks_c_docs.md)

### `magic`

```
/* After a TCP connection to the proxy has been verified, this function does
   the next magic steps. If 'done' is not set TRUE, it is not done yet an...
```

[↑ Back to docs](socks_c_docs.md)

### `make`

```

/* make sure we configure it not too low */
#if CURL_SOCKS_BUF_SIZE < 600
```

[↑ Back to docs](socks_c_docs.md)

### `malicious`

```
           SOCKS5 limits the proxy user field to 255 bytes and it seems likely
           that a longer field is either a mistake or malicious input *...
```

[↑ Back to docs](socks_c_docs.md)

### `many`

```
  enum connect_t state;
  ssize_t outstanding;  /* send this many bytes more */
  unsigned char buffer[CURL_SOCKS_BUF_SIZE];
```

[↑ Back to docs](socks_c_docs.md)

### `max`

```
                       char *buf,                /* store read data here */
                       ssize_t buffersize,       /* max amount to read */
...
```

[↑ Back to docs](socks_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_c_docs.md)

### `memcpy`

```
      /* copy the proxy name WITH trailing zero */
      memcpy(socksreq + 8, sx->proxy_user, plen + 1);
    }
```

[↑ Back to docs](socks_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](socks_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_c_docs.md)

### `message`

```
        failf(data,
              "SOCKS5 GSSAPI per-message authentication is not supported.");
        return CURLPX_GSSAPI_PERMSG;
```

[↑ Back to docs](socks_c_docs.md)

### `method`

```
    socksreq[idx++] = 5;   /* version */
    idx++;                 /* number of authentication methods */
    socksreq[idx++] = 0;   /* no authentica...
```

[↑ Back to docs](socks_c_docs.md)

### `methods`

```
    socksreq[idx++] = 5;   /* version */
    idx++;                 /* number of authentication methods */
    socksreq[idx++] = 0;   /* no authentica...
```

[↑ Back to docs](socks_c_docs.md)

### `minimum`

```
#endif
    sx->outstanding = 10; /* minimum packet size is 10 */
    sx->outp = socksreq;
```

[↑ Back to docs](socks_c_docs.md)

### `mistake`

```
           SOCKS5 limits the proxy user field to 255 bytes and it seems likely
           that a longer field is either a mistake or malicious input *...
```

[↑ Back to docs](socks_c_docs.md)

### `mode`

```
    failf(data,
          "Undocumented SOCKS5 mode attempted to be used by server.");
    return CURLPX_UNKNOWN_MODE;
```

[↑ Back to docs](socks_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_c_docs.md)

### `more`

```
  CONNECT_SOCKS_INIT, /* 1 */
  CONNECT_SOCKS_SEND, /* 2 waiting to send more first data */
  CONNECT_SOCKS_READ_INIT, /* 3 set up read */
```

[↑ Back to docs](socks_c_docs.md)

### `multiif`

```
#include "socks.h"
#include "multiif.h" /* for getsock macros */
#include "inet_pton.h"
```

[↑ Back to docs](socks_c_docs.md)

### `must`

```
#if CURL_SOCKS_BUF_SIZE < 600
#error CURL_SOCKS_BUF_SIZE must be at least 600
#endif
```

[↑ Back to docs](socks_c_docs.md)


## N

### `NUL`

```
  for(;;) {
    timediff_t timeout_ms = Curl_timeleft(data, NULL, TRUE);
    if(timeout_ms < 0) {
```

[↑ Back to docs](socks_c_docs.md)

### `NULL`

```
  for(;;) {
    timediff_t timeout_ms = Curl_timeleft(data, NULL, TRUE);
    if(timeout_ms < 0) {
```

[↑ Back to docs](socks_c_docs.md)

### `Needs`

```
  case CONNECT_AUTH_INIT: {
    /* Needs username and password */
    size_t proxy_user_len, proxy_password_len;
```

[↑ Back to docs](socks_c_docs.md)

### `Nonsupport`

```
*   Set protocol4a=true for  "SOCKS 4A (Simple Extension to SOCKS 4 Protocol)"
*   Nonsupport "Identification Protocol (RFC1413)"
*/
```

[↑ Back to docs](socks_c_docs.md)

### `Note`

```
*
* Note :
*   Set protocol4a=true for  "SOCKS 4A (Simple Extension to SOCKS 4 Protocol)"
```

[↑ Back to docs](socks_c_docs.md)

### `name`

```

  const char *hostname;
  int remote_port;
```

[↑ Back to docs](socks_c_docs.md)

### `needed`

```
    else if(socksreq[1] == 0) {
      /* DONE! No authentication needed. Send request. */
      sxstate(sx, data, CONNECT_REQ_INIT);
```

[↑ Back to docs](socks_c_docs.md)

### `negotiate`

```
      sxstate(sx, data, CONNECT_GSSAPI_INIT);
      result = Curl_SOCKS5_gssapi_negotiate(cf, data);
      if(result) {
```

[↑ Back to docs](socks_c_docs.md)

### `negotiation`

```
    len = 0;
    socksreq[len++] = 1;    /* username/pw subnegotiation version */
    socksreq[len++] = (unsigned char) proxy_user_len;
```

[↑ Back to docs](socks_c_docs.md)

### `netinet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](socks_c_docs.md)

### `new`

```
  if(oldstate == state)
    /* do not bother when the new state is the same as the old state */
    return;
```

[↑ Back to docs](socks_c_docs.md)

### `next`

```
    }
    nread = Curl_conn_cf_recv(cf->next, data, buf, buffersize, &err);
    if(nread <= 0) {
```

[↑ Back to docs](socks_c_docs.md)

### `non`

```
        sxstate(sx, data, CONNECT_RESOLVING);
        infof(data, "SOCKS4 non-blocking resolve of %s", sx->hostname);
        return CURLPX_OK;
```

[↑ Back to docs](socks_c_docs.md)

### `not`

```

/* make sure we configure it not too low */
#if CURL_SOCKS_BUF_SIZE < 600
```

[↑ Back to docs](socks_c_docs.md)

### `nothing`

```

  default: /* do nothing! */
    break;
```

[↑ Back to docs](socks_c_docs.md)

### `now`

```
  case CONNECT_RESOLVING:
    /* check if we have the name resolved by now */
    dns = Curl_fetch_addr(data, sx->hostname, conn->primary.remote_port)...
```

[↑ Back to docs](socks_c_docs.md)

### `nread`

```
{
  ssize_t nread = 0;
  ssize_t allread = 0;
```

[↑ Back to docs](socks_c_docs.md)

### `number`

```
    socksreq[idx++] = 5;   /* version */
    idx++;                 /* number of authentication methods */
    socksreq[idx++] = 0;   /* no authentica...
```

[↑ Back to docs](socks_c_docs.md)

### `nwritten`

```
{
  ssize_t nwritten;
  CURLcode result;
```

[↑ Back to docs](socks_c_docs.md)


## O

### `Only`

```
 *
 * This is STUPID BLOCKING behavior. Only used by the SOCKS GSSAPI functions.
 */
```

[↑ Back to docs](socks_c_docs.md)

### `old`

```
{
  enum connect_t oldstate = sx->state;
#ifdef DEBUG_AND_VERBOSE
```

[↑ Back to docs](socks_c_docs.md)

### `oldstate`

```
{
  enum connect_t oldstate = sx->state;
#ifdef DEBUG_AND_VERBOSE
```

[↑ Back to docs](socks_c_docs.md)


## P

### `PASSWD`

```
     * +----+------+----------+------+----------+
     * |VER | ULEN |  UNAME   | PLEN |  PASSWD  |
     * +----+------+----------+------+----------+
```

[↑ Back to docs](socks_c_docs.md)

### `PLEN`

```
     * +----+------+----------+------+----------+
     * |VER | ULEN |  UNAME   | PLEN |  PASSWD  |
     * +----+------+----------+------+----------+
```

[↑ Back to docs](socks_c_docs.md)

### `PORT`

```
     *     +----+----+----+----+----+----+----+----+----+----+....+----+
     *     | VN | CD | DSTPORT |      DSTIP        | USERID       |NULL|
    ...
```

[↑ Back to docs](socks_c_docs.md)

### `PROXYY`

```
struct Curl_cftype Curl_cft_socks_proxy = {
  "SOCKS-PROXYY",
  CF_TYPE_IP_CONNECT|CF_TYPE_PROXY,
```

[↑ Back to docs](socks_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](socks_c_docs.md)

### `Protocol`

```
* Note :
*   Set protocol4a=true for  "SOCKS 4A (Simple Extension to SOCKS 4 Protocol)"
*   Nonsupport "Identification Protocol (RFC1413)"
```

[↑ Back to docs](socks_c_docs.md)

### `Proxy`

```

  return CURLPX_OK; /* Proxy was successful! */
}
```

[↑ Back to docs](socks_c_docs.md)


## R

### `REP`

```
        +----+-----+-------+------+----------+----------+
        |VER | REP |  RSV  | ATYP | BND.ADDR | BND.PORT |
        +----+-----+-------+------...
```

[↑ Back to docs](socks_c_docs.md)

### `REQ_INIT`

```
  CONNECT_AUTH_READ, /* 8 read auth response */
  CONNECT_REQ_INIT,  /* 9 init SOCKS "request" */
  CONNECT_RESOLVING, /* 10 */
```

[↑ Back to docs](socks_c_docs.md)

### `REQ_READ`

```
  CONNECT_REQ_SENDING, /* 14 */
  CONNECT_REQ_READ,  /* 15 */
  CONNECT_REQ_READ_MORE, /* 16 */
```

[↑ Back to docs](socks_c_docs.md)

### `REQ_READ_MORE`

```
  CONNECT_REQ_READ,  /* 15 */
  CONNECT_REQ_READ_MORE, /* 16 */
  CONNECT_DONE /* 17 connected fine to the remote or the SOCKS proxy */
```

[↑ Back to docs](socks_c_docs.md)

### `REQ_SEND`

```
  CONNECT_RESOLVE_REMOTE, /* 12 */
  CONNECT_REQ_SEND,  /* 13 */
  CONNECT_REQ_SENDING, /* 14 */
```

[↑ Back to docs](socks_c_docs.md)

### `REQ_SENDING`

```
  CONNECT_REQ_SEND,  /* 13 */
  CONNECT_REQ_SENDING, /* 14 */
  CONNECT_REQ_READ,  /* 15 */
```

[↑ Back to docs](socks_c_docs.md)

### `RESOLVED`

```
  CONNECT_RESOLVING, /* 10 */
  CONNECT_RESOLVED,  /* 11 */
  CONNECT_RESOLVE_REMOTE, /* 12 */
```

[↑ Back to docs](socks_c_docs.md)

### `RESOLVE_REMOTE`

```
  CONNECT_RESOLVED,  /* 11 */
  CONNECT_RESOLVE_REMOTE, /* 12 */
  CONNECT_REQ_SEND,  /* 13 */
```

[↑ Back to docs](socks_c_docs.md)

### `RESOLVING`

```
  CONNECT_REQ_INIT,  /* 9 init SOCKS "request" */
  CONNECT_RESOLVING, /* 10 */
  CONNECT_RESOLVED,  /* 11 */
```

[↑ Back to docs](socks_c_docs.md)

### `RFC`

```
*   Set protocol4a=true for  "SOCKS 4A (Simple Extension to SOCKS 4 Protocol)"
*   Nonsupport "Identification Protocol (RFC1413)"
*/
```

[↑ Back to docs](socks_c_docs.md)

### `RFC1413`

```
*   Set protocol4a=true for  "SOCKS 4A (Simple Extension to SOCKS 4 Protocol)"
*   Nonsupport "Identification Protocol (RFC1413)"
*/
```

[↑ Back to docs](socks_c_docs.md)

### `RFC1928`

```
  /*
    According to the RFC1928, section "6. Replies". This is what a SOCK5
    replies:
```

[↑ Back to docs](socks_c_docs.md)

### `RSV`

```
        +----+-----+-------+------+----------+----------+
        |VER | REP |  RSV  | ATYP | BND.ADDR | BND.PORT |
        +----+-----+-------+------...
```

[↑ Back to docs](socks_c_docs.md)

### `Receive`

```
  case CONNECT_SOCKS_READ:
    /* Receive response */
    presult = socks_state_recv(cf, sx, data, CURLPX_RECV_CONNECT,
```

[↑ Back to docs](socks_c_docs.md)

### `Received`

```
    else if(socksreq[0] != 5) {
      failf(data, "Received invalid version in initial SOCKS5 response.");
      return CURLPX_BAD_VERSION;
```

[↑ Back to docs](socks_c_docs.md)

### `Reference`

```
*
* Reference :
*   https://www.openssh.com/txt/socks4.protocol
```

[↑ Back to docs](socks_c_docs.md)

### `Replies`

```
  /*
    According to the RFC1928, section "6. Replies". This is what a SOCK5
    replies:
```

[↑ Back to docs](socks_c_docs.md)

### `Reply`

```
    o  VER    protocol version: X'05'
    o  REP    Reply field:
    o  X'00' succeeded
```

[↑ Back to docs](socks_c_docs.md)

### `Request`

```
     *
     * Request format
     *
```

[↑ Back to docs](socks_c_docs.md)

### `Response`

```
  /*
   * Response format
   *
```

[↑ Back to docs](socks_c_docs.md)

### `Result`

```

  /* Result */
  switch(socksreq[1]) {
```

[↑ Back to docs](socks_c_docs.md)


## S

### `SECONDARYSOCKET`

```
      conn->conn_to_host.name :
      sockindex == SECONDARYSOCKET ?
      conn->secondaryhostname : conn->host.name;
```

[↑ Back to docs](socks_c_docs.md)

### `SOCK5`

```
  /*
    According to the RFC1928, section "6. Replies". This is what a SOCK5
    replies:
```

[↑ Back to docs](socks_c_docs.md)

### `SOCKET_READABLE`

```
      timeout_ms = TIMEDIFF_T_MAX;
    if(SOCKET_READABLE(cf->conn->sock[cf->sockindex], timeout_ms) <= 0) {
      result = ~CURLE_OK;
```

[↑ Back to docs](socks_c_docs.md)

### `SOCKS`

```

/* for the (SOCKS) connect state machine */
enum connect_t {
```

[↑ Back to docs](socks_c_docs.md)

### `SOCKS4`

```
/*
* This function logs in to a SOCKS4 proxy and sends the specifics to the final
* destination server.
```

[↑ Back to docs](socks_c_docs.md)

### `SOCKS4a`

```

    /* DNS resolve only for SOCKS4, not SOCKS4a */
    if(!protocol4a) {
```

[↑ Back to docs](socks_c_docs.md)

### `SOCKS5`

```
        /* there is no real size limit to this field in the protocol, but
           SOCKS5 limits the proxy user field to 255 bytes and it seems like...
```

[↑ Back to docs](socks_c_docs.md)

### `SOCKS_INIT`

```
  CONNECT_INIT,
  CONNECT_SOCKS_INIT, /* 1 */
  CONNECT_SOCKS_SEND, /* 2 waiting to send more first data */
```

[↑ Back to docs](socks_c_docs.md)

### `SOCKS_READ`

```
  CONNECT_SOCKS_SEND, /* 2 waiting to send more first data */
  CONNECT_SOCKS_READ_INIT, /* 3 set up read */
  CONNECT_SOCKS_READ, /* 4 read server re...
```

[↑ Back to docs](socks_c_docs.md)

### `SOCKS_READ_INIT`

```
  CONNECT_SOCKS_SEND, /* 2 waiting to send more first data */
  CONNECT_SOCKS_READ_INIT, /* 3 set up read */
  CONNECT_SOCKS_READ, /* 4 read server re...
```

[↑ Back to docs](socks_c_docs.md)

### `SOCKS_SEND`

```
  CONNECT_SOCKS_INIT, /* 1 */
  CONNECT_SOCKS_SEND, /* 2 waiting to send more first data */
  CONNECT_SOCKS_READ_INIT, /* 3 set up read */
```

[↑ Back to docs](socks_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](socks_c_docs.md)

### `STUPID`

```
 *
 * This is STUPID BLOCKING behavior. Only used by the SOCKS GSSAPI functions.
 */
```

[↑ Back to docs](socks_c_docs.md)

### `SXSTATE`

```
  infof(data,
        "SXSTATE: %s => %s; line %d",
        socks_statename[oldstate], socks_statename[sx->state],
```

[↑ Back to docs](socks_c_docs.md)

### `Send`

```
  case CONNECT_REQ_SENDING:
    /* Send request */
    presult = socks_state_send(cf, sx, data, CURLPX_SEND_CONNECT,
```

[↑ Back to docs](socks_c_docs.md)

### `Set`

```
* Note :
*   Set protocol4a=true for  "SOCKS 4A (Simple Extension to SOCKS 4 Protocol)"
*   Nonsupport "Identification Protocol (RFC1413)"
```

[↑ Back to docs](socks_c_docs.md)

### `Simple`

```
* Note :
*   Set protocol4a=true for  "SOCKS 4A (Simple Extension to SOCKS 4 Protocol)"
*   Nonsupport "Identification Protocol (RFC1413)"
```

[↑ Back to docs](socks_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socks_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](socks_c_docs.md)


## T

### `TCP`

```

/* After a TCP connection to the proxy has been verified, this function does
   the next magic steps. If 'done' is not set TRUE, it is not done yet a...
```

[↑ Back to docs](socks_c_docs.md)

### `TIMEDIFF_T_MAX`

```
    if(!timeout_ms)
      timeout_ms = TIMEDIFF_T_MAX;
    if(SOCKET_READABLE(cf->conn->sock[cf->sockindex], timeout_ms) <= 0) {
```

[↑ Back to docs](socks_c_docs.md)

### `TRUE`

```
  for(;;) {
    timediff_t timeout_ms = Curl_timeleft(data, NULL, TRUE);
    if(timeout_ms < 0) {
```

[↑ Back to docs](socks_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_c_docs.md)

### `Too`

```
           that a longer field is either a mistake or malicious input */
        failf(data, "Too long SOCKS proxy username");
        return CURLPX_L...
```

[↑ Back to docs](socks_c_docs.md)


## U

### `ULEN`

```
     * +----+------+----------+------+----------+
     * |VER | ULEN |  UNAME   | PLEN |  PASSWD  |
     * +----+------+----------+------+----------+
```

[↑ Back to docs](socks_c_docs.md)

### `UNAME`

```
     * +----+------+----------+------+----------+
     * |VER | ULEN |  UNAME   | PLEN |  PASSWD  |
     * +----+------+----------+------+----------+
```

[↑ Back to docs](socks_c_docs.md)

### `USERID`

```
     *     +----+----+----+----+----+----+----+----+----+----+....+----+
     *     | VN | CD | DSTPORT |      DSTIP        | USERID       |NULL|
    ...
```

[↑ Back to docs](socks_c_docs.md)

### `USE_IPV6`

```
      hp = dns->addr;
#ifdef USE_IPV6
    if(data->set.ipver != CURL_IPRESOLVE_WHATEVER) {
```

[↑ Back to docs](socks_c_docs.md)

### `USE_WINDOWS_SSPI`

```

#if defined(HAVE_GSSAPI) || defined(USE_WINDOWS_SSPI)
/*
```

[↑ Back to docs](socks_c_docs.md)

### `Unable`

```
      if(result) {
        failf(data, "Unable to negotiate SOCKS5 GSS-API context.");
        return CURLPX_GSSAPI;
```

[↑ Back to docs](socks_c_docs.md)

### `Undocumented`

```
    failf(data,
          "Undocumented SOCKS5 mode attempted to be used by server.");
    return CURLPX_UNKNOWN_MODE;
```

[↑ Back to docs](socks_c_docs.md)

### `Unknown`

```
          "cannot complete SOCKS4 connection to %d.%d.%d.%d:%d. (%d)"
          ", Unknown.",
          socksreq[4], socksreq[5], socksreq[6], socksre...
```

[↑ Back to docs](socks_c_docs.md)

### `User`

```
    else if(socksreq[1]) { /* status */
      failf(data, "User was rejected by the SOCKS5 server (%d %d).",
            socksreq[0], socksreq[1]);
```

[↑ Back to docs](socks_c_docs.md)


## V

### `VER`

```

#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
#define DEBUG_AND_VERBOSE
```

[↑ Back to docs](socks_c_docs.md)

### `Variable`

```
        +----+-----+-------+------+----------+----------+
        | 1  |  1  | X'00' |  1   | Variable |    2     |
        +----+-----+-------+------...
```

[↑ Back to docs](socks_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socks_c_docs.md)

### `WITH`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socks_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socks_c_docs.md)

### `Where`

```

    Where:

```

[↑ Back to docs](socks_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
