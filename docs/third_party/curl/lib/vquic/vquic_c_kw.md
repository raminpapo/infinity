# Keywords Index: vquic.c

**Source:** `third_party/curl/lib/vquic/vquic.c`
**Total Keywords:** 424

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic_c_docs.md)

### `align`

```
#pragma clang diagnostic ignored "-Wsign-compare"
#pragma clang diagnostic ignored "-Wcast-align"
#endif
```

[↑ Back to docs](vquic_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_c_docs.md)

### `assert`

```
    msg.msg_control = msg_ctrl;
    assert(sizeof(msg_ctrl) >= CMSG_SPACE(sizeof(uint16_t)));
    msg.msg_controllen = CMSG_SPACE(sizeof(uint16_t));
```

[↑ Back to docs](vquic_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_c_docs.md)


## B

### `BUFQ_OPT_SOFT_LIMIT`

```
  Curl_bufq_init2(&qctx->sendbuf, NW_CHUNK_SIZE, NW_SEND_CHUNKS,
                  BUFQ_OPT_SOFT_LIMIT);
#if defined(__linux__) && defined(UDP_SEGMENT...
```

[↑ Back to docs](vquic_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic_c_docs.md)

### `bits`

```
#ifndef CURL_DISABLE_PROXY
  if(conn->bits.socksproxy) {
    failf(data, "HTTP/3 is not supported over a SOCKS proxy");
```

[↑ Back to docs](vquic_c_docs.md)

### `blen`

```
  const unsigned char *buf;
  size_t blen, sent;
  CURLcode result;
```

[↑ Back to docs](vquic_c_docs.md)

### `blocking`

```
#ifdef DEBUGBUILD
  /* simulate network blocking/partial writes */
  if(qctx->wblock_percent > 0) {
```

[↑ Back to docs](vquic_c_docs.md)

### `bool`

```

bool Curl_conn_is_http3(const struct Curl_easy *data,
                        const struct connectdata *conn,
```

[↑ Back to docs](vquic_c_docs.md)

### `break`

```
      /* UDP datagram is too large; caused by PMTUD. Just let it be lost. */
      break;
    case EIO:
```

[↑ Back to docs](vquic_c_docs.md)

### `buf`

```
#include "urldata.h"
#include "bufq.h"
#include "dynbuf.h"
```

[↑ Back to docs](vquic_c_docs.md)

### `bufq`

```
#include "urldata.h"
#include "bufq.h"
#include "dynbuf.h"
```

[↑ Back to docs](vquic_c_docs.md)

### `bufs`

```
  uint8_t msg_ctrl[MMSG_NUM * CMSG_SPACE(sizeof(uint16_t))];
  uint8_t bufs[MMSG_NUM][2*1024];
  struct sockaddr_storage remote_addr[MMSG_NUM];
```

[↑ Back to docs](vquic_c_docs.md)

### `bufsize`

```
  uint8_t buf[64*1024];
  int bufsize = (int)sizeof(buf);
  struct sockaddr_storage remote_addr;
```

[↑ Back to docs](vquic_c_docs.md)

### `build`

```
  (void)data;
  DEBUGF(infof(data, "QUIC is not supported in this build"));
  return CURLE_NOT_BUILT_IN;
```

[↑ Back to docs](vquic_c_docs.md)

### `bytes`

```
  if(total_nread || result)
    CURL_TRC_CF(data, cf, "recvd %zu packets with %zu bytes -> %d",
                pkts, total_nread, result);
```

[↑ Back to docs](vquic_c_docs.md)


## C

### `CMSG_DATA`

```
    cm->cmsg_len = CMSG_LEN(sizeof(uint16_t));
    *(uint16_t *)(void *)CMSG_DATA(cm) = gsolen & 0xffff;
  }
```

[↑ Back to docs](vquic_c_docs.md)

### `CMSG_FIRSTHDR`

```
    msg.msg_controllen = CMSG_SPACE(sizeof(uint16_t));
    cm = CMSG_FIRSTHDR(&msg);
    cm->cmsg_level = SOL_UDP;
```

[↑ Back to docs](vquic_c_docs.md)

### `CMSG_LEN`

```
    cm->cmsg_type = UDP_SEGMENT;
    cm->cmsg_len = CMSG_LEN(sizeof(uint16_t));
    *(uint16_t *)(void *)CMSG_DATA(cm) = gsolen & 0xffff;
```

[↑ Back to docs](vquic_c_docs.md)

### `CMSG_NXTHDR`

```

  /* Workaround musl CMSG_NXTHDR issue */
#ifndef __GLIBC__
```

[↑ Back to docs](vquic_c_docs.md)

### `CMSG_SPACE`

```
    msg.msg_control = msg_ctrl;
    assert(sizeof(msg_ctrl) >= CMSG_SPACE(sizeof(uint16_t)));
    msg.msg_controllen = CMSG_SPACE(sizeof(uint16_t));
```

[↑ Back to docs](vquic_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_c_docs.md)

### `CURLE_AGAIN`

```
#endif
      return CURLE_AGAIN;
    case EMSGSIZE:
```

[↑ Back to docs](vquic_c_docs.md)

### `CURLE_COULDNT_CONNECT`

```
              ip.remote_ip, ip.remote_port);
        result = CURLE_COULDNT_CONNECT;
        goto out;
```

[↑ Back to docs](vquic_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
  (void)ai;
  return CURLE_NOT_BUILT_IN;
#endif
```

[↑ Back to docs](vquic_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](vquic_c_docs.md)

### `CURLE_QUIC_CONNECT_ERROR`

```
    /* cannot do QUIC over a unix domain socket */
    return CURLE_QUIC_CONNECT_ERROR;
  }
```

[↑ Back to docs](vquic_c_docs.md)

### `CURLE_RECV_ERROR`

```
                  mcount, SOCKERRNO, errstr);
      result = CURLE_RECV_ERROR;
      goto out;
```

[↑ Back to docs](vquic_c_docs.md)

### `CURLE_SEND_ERROR`

```
      failf(data, "sendmsg() returned %zd (errno %d)", sent, SOCKERRNO);
      return CURLE_SEND_ERROR;
    }
```

[↑ Back to docs](vquic_c_docs.md)

### `CURLE_URL_MALFORMAT`

```
    failf(data, "HTTP/3 requested for non-HTTPS URL");
    return CURLE_URL_MALFORMAT;
  }
```

[↑ Back to docs](vquic_c_docs.md)

### `CURLMIN`

```
  for(p = pkt; p < end; p += gsolen) {
    size_t len = CURLMIN(gsolen, (size_t)(end - p));
    CURLcode curlcode = do_sendmsg(cf, data, qctx, p, len,...
```

[↑ Back to docs](vquic_c_docs.md)

### `CURL_DBG_QUIC_WBLOCK`

```
  {
    char *p = getenv("CURL_DBG_QUIC_WBLOCK");
    if(p) {
```

[↑ Back to docs](vquic_c_docs.md)

### `CURL_DISABLE_PROXY`

```
  }
#ifndef CURL_DISABLE_PROXY
  if(conn->bits.socksproxy) {
```

[↑ Back to docs](vquic_c_docs.md)

### `CURL_TRC_CF`

```
    if(c >= ((100-qctx->wblock_percent)*256/100)) {
      CURL_TRC_CF(data, cf, "vquic_flush() simulate EWOULDBLOCK");
      return CURLE_AGAIN;
```

[↑ Back to docs](vquic_c_docs.md)

### `CURLcode`

```

CURLcode vquic_ctx_init(struct cf_quic_ctx *qctx)
{
```

[↑ Back to docs](vquic_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_addrinfo`

```
                             struct connectdata *conn,
                             const struct Curl_addrinfo *ai,
                             int t...
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_bufq_free`

```
{
  Curl_bufq_free(&qctx->sendbuf);
}
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_bufq_init2`

```
{
  Curl_bufq_init2(&qctx->sendbuf, NW_CHUNK_SIZE, NW_SEND_CHUNKS,
                  BUFQ_OPT_SOFT_LIMIT);
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_bufq_len`

```
{
  DEBUGASSERT(Curl_bufq_len(&qctx->sendbuf) > tail_len);
  qctx->split_len = Curl_bufq_len(&qctx->sendbuf) - tail_len;
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_bufq_peek`

```

  while(Curl_bufq_peek(&qctx->sendbuf, &buf, &blen)) {
    gsolen = qctx->gsolen;
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_bufq_skip`

```
      if(result == CURLE_AGAIN) {
        Curl_bufq_skip(&qctx->sendbuf, sent);
        if(qctx->split_len)
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_cf_msh3_create`

```
#elif defined(USE_MSH3)
  return Curl_cf_msh3_create(pcf, data, conn, ai);
#else
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_cf_ngtcp2_create`

```
#if defined(USE_NGTCP2) && defined(USE_NGHTTP3)
  return Curl_cf_ngtcp2_create(pcf, data, conn, ai);
#elif defined(USE_OPENSSL_QUIC) && defined(USE_NG...
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_cf_osslq_create`

```
#elif defined(USE_OPENSSL_QUIC) && defined(USE_NGHTTP3)
  return Curl_cf_osslq_create(pcf, data, conn, ai);
#elif defined(USE_QUICHE)
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_cf_quic_create`

```

CURLcode Curl_cf_quic_create(struct Curl_cfilter **pcf,
                             struct Curl_easy *data,
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_cf_quiche_create`

```
#elif defined(USE_QUICHE)
  return Curl_cf_quiche_create(pcf, data, conn, ai);
#elif defined(USE_MSH3)
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_cf_socket_peek`

```
        struct ip_quadruple ip;
        Curl_cf_socket_peek(cf->next, data, NULL, NULL, &ip);
        failf(data, "QUIC: connection to %s port %u refu...
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_cfilter`

```

static CURLcode send_packet_no_gso(struct Curl_cfilter *cf,
                                   struct Curl_easy *data,
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_conn_is_http3`

```

bool Curl_conn_is_http3(const struct Curl_easy *data,
                        const struct connectdata *conn,
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_conn_is_msh3`

```
#elif defined(USE_MSH3)
  return Curl_conn_is_msh3(data, conn, sockindex);
#else
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_conn_is_ngtcp2`

```
#if defined(USE_NGTCP2) && defined(USE_NGHTTP3)
  return Curl_conn_is_ngtcp2(data, conn, sockindex);
#elif defined(USE_OPENSSL_QUIC) && defined(USE_NG...
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_conn_is_osslq`

```
#elif defined(USE_OPENSSL_QUIC) && defined(USE_NGHTTP3)
  return Curl_conn_is_osslq(data, conn, sockindex);
#elif defined(USE_QUICHE)
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_conn_is_quiche`

```
#elif defined(USE_QUICHE)
  return Curl_conn_is_quiche(data, conn, sockindex);
#elif defined(USE_MSH3)
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_conn_may_http3`

```

CURLcode Curl_conn_may_http3(struct Curl_easy *data,
                             const struct connectdata *conn)
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_dyn_add`

```
    Curl_dyn_init(&fname, DYN_QLOG_NAME);
    result = Curl_dyn_add(&fname, qlog_dir);
    if(!result)
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_dyn_free`

```
    }
    Curl_dyn_free(&fname);
    if(result)
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_dyn_init`

```
    unsigned int i;
    Curl_dyn_init(&fname, DYN_QLOG_NAME);
    result = Curl_dyn_add(&fname, qlog_dir);
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_dyn_ptr`

```
    if(!result) {
      int qlogfd = open(Curl_dyn_ptr(&fname), QLOGMODE,
                        data->set.new_file_perms);
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_easy`

```
static CURLcode send_packet_no_gso(struct Curl_cfilter *cf,
                                   struct Curl_easy *data,
                               ...
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_msh3_ver`

```
#elif defined(USE_MSH3)
  Curl_msh3_ver(p, len);
#endif
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_ngtcp2_ver`

```
#if defined(USE_NGTCP2) && defined(USE_NGHTTP3)
  Curl_ngtcp2_ver(p, len);
#elif defined(USE_OPENSSL_QUIC) && defined(USE_NGHTTP3)
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_now`

```
{
  qctx->last_op = Curl_now();
}
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_osslq_ver`

```
#elif defined(USE_OPENSSL_QUIC) && defined(USE_NGHTTP3)
  Curl_osslq_ver(p, len);
#elif defined(USE_QUICHE)
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_qlogdir`

```
 */
CURLcode Curl_qlogdir(struct Curl_easy *data,
                      unsigned char *scid,
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_quic_ver`

```

void Curl_quic_ver(char *p, size_t len)
{
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_quiche_ver`

```
#elif defined(USE_QUICHE)
  Curl_quiche_ver(p, len);
#elif defined(USE_MSH3)
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_rand`

```
    unsigned char c;
    Curl_rand(data, &c, 1);
    if(c >= ((100-qctx->wblock_percent)*256/100)) {
```

[↑ Back to docs](vquic_c_docs.md)

### `Curl_strerror`

```
      }
      Curl_strerror(SOCKERRNO, errstr, sizeof(errstr));
      failf(data, "QUIC: recvmsg() unexpectedly returned %d (errno=%d; %s)",
```

[↑ Back to docs](vquic_c_docs.md)

### `cannot`

```
  if(conn->transport == TRNSPRT_UNIX) {
    /* cannot do QUIC over a unix domain socket */
    return CURLE_QUIC_CONNECT_ERROR;
```

[↑ Back to docs](vquic_c_docs.md)

### `case`

```
    switch(SOCKERRNO) {
    case EAGAIN:
#if EAGAIN != EWOULDBLOCK
```

[↑ Back to docs](vquic_c_docs.md)

### `caused`

```
    case EMSGSIZE:
      /* UDP datagram is too large; caused by PMTUD. Just let it be lost. */
      break;
```

[↑ Back to docs](vquic_c_docs.md)

### `cf_quic_ctx`

```

CURLcode vquic_ctx_init(struct cf_quic_ctx *qctx)
{
```

[↑ Back to docs](vquic_c_docs.md)

### `cfilters`

```
#include "dynbuf.h"
#include "cfilters.h"
#include "curl_trc.h"
```

[↑ Back to docs](vquic_c_docs.md)

### `char`

```

void Curl_quic_ver(char *p, size_t len)
{
```

[↑ Back to docs](vquic_c_docs.md)

### `check`

```
/* WIP, experimental: use recvmmsg() on linux
 * we have no configure check, yet
 * and also it is only available for _GNU_SOURCE, which
```

[↑ Back to docs](vquic_c_docs.md)

### `clang`

```
#ifndef __GLIBC__
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wsign-compare"
```

[↑ Back to docs](vquic_c_docs.md)

### `cmsg`

```
  uint8_t msg_ctrl[32];
  struct cmsghdr *cm;
#endif
```

[↑ Back to docs](vquic_c_docs.md)

### `cmsg_len`

```
    cm->cmsg_type = UDP_SEGMENT;
    cm->cmsg_len = CMSG_LEN(sizeof(uint16_t));
    *(uint16_t *)(void *)CMSG_DATA(cm) = gsolen & 0xffff;
```

[↑ Back to docs](vquic_c_docs.md)

### `cmsg_level`

```
    cm = CMSG_FIRSTHDR(&msg);
    cm->cmsg_level = SOL_UDP;
    cm->cmsg_type = UDP_SEGMENT;
```

[↑ Back to docs](vquic_c_docs.md)

### `cmsg_type`

```
    cm->cmsg_level = SOL_UDP;
    cm->cmsg_type = UDP_SEGMENT;
    cm->cmsg_len = CMSG_LEN(sizeof(uint16_t));
```

[↑ Back to docs](vquic_c_docs.md)

### `cmsghdr`

```
  uint8_t msg_ctrl[32];
  struct cmsghdr *cm;
#endif
```

[↑ Back to docs](vquic_c_docs.md)

### `compare`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wsign-compare"
#pragma clang diagnostic ignored "-Wcast-align"
```

[↑ Back to docs](vquic_c_docs.md)

### `configure`

```
/* WIP, experimental: use recvmmsg() on linux
 * we have no configure check, yet
 * and also it is only available for _GNU_SOURCE, which
```

[↑ Back to docs](vquic_c_docs.md)

### `conn`

```
      }
      if(!cf->connected && SOCKERRNO == ECONNREFUSED) {
        struct ip_quadruple ip;
```

[↑ Back to docs](vquic_c_docs.md)

### `connectdata`

```
                             struct Curl_easy *data,
                             struct connectdata *conn,
                             const struct ...
```

[↑ Back to docs](vquic_c_docs.md)

### `connected`

```
      }
      if(!cf->connected && SOCKERRNO == ECONNREFUSED) {
        struct ip_quadruple ip;
```

[↑ Back to docs](vquic_c_docs.md)

### `connection`

```
        Curl_cf_socket_peek(cf->next, data, NULL, NULL, &ip);
        failf(data, "QUIC: connection to %s port %u refused",
              ip.remote_ip...
```

[↑ Back to docs](vquic_c_docs.md)

### `const`

```
                                   struct cf_quic_ctx *qctx,
                                   const uint8_t *pkt, size_t pktlen,
                   ...
```

[↑ Back to docs](vquic_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_c_docs.md)

### `create`

```
 * This function returns error if something failed outside of failing to
 * create the file. Open file success is deemed by seeing if the returned fd
...
```

[↑ Back to docs](vquic_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](vquic_c_docs.md)

### `curl_msh3`

```
#include "curl_trc.h"
#include "curl_msh3.h"
#include "curl_ngtcp2.h"
```

[↑ Back to docs](vquic_c_docs.md)

### `curl_ngtcp2`

```
#include "curl_msh3.h"
#include "curl_ngtcp2.h"
#include "curl_osslq.h"
```

[↑ Back to docs](vquic_c_docs.md)

### `curl_osslq`

```
#include "curl_ngtcp2.h"
#include "curl_osslq.h"
#include "curl_quiche.h"
```

[↑ Back to docs](vquic_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](vquic_c_docs.md)

### `curl_quiche`

```
#include "curl_osslq.h"
#include "curl_quiche.h"
#include "rand.h"
```

[↑ Back to docs](vquic_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](vquic_c_docs.md)

### `curl_trc`

```
#include "cfilters.h"
#include "curl_trc.h"
#include "curl_msh3.h"
```

[↑ Back to docs](vquic_c_docs.md)

### `curlcode`

```
    size_t len = CURLMIN(gsolen, (size_t)(end - p));
    CURLcode curlcode = do_sendmsg(cf, data, qctx, p, len, len, &sent);
    if(curlcode != CURLE_...
```

[↑ Back to docs](vquic_c_docs.md)


## D

### `DEBUGASSERT`

```
{
  DEBUGASSERT(Curl_bufq_len(&qctx->sendbuf) > tail_len);
  qctx->split_len = Curl_bufq_len(&qctx->sendbuf) - tail_len;
```

[↑ Back to docs](vquic_c_docs.md)

### `DEBUGBUILD`

```
#endif
#ifdef DEBUGBUILD
  {
```

[↑ Back to docs](vquic_c_docs.md)

### `DEBUGF`

```
  (void)data;
  DEBUGF(infof(data, "QUIC is not supported in this build"));
  return CURLE_NOT_BUILT_IN;
```

[↑ Back to docs](vquic_c_docs.md)

### `DYN_QLOG_NAME`

```
    unsigned int i;
    Curl_dyn_init(&fname, DYN_QLOG_NAME);
    result = Curl_dyn_add(&fname, qlog_dir);
```

[↑ Back to docs](vquic_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic_c_docs.md)

### `data`

```
#endif
#include "urldata.h"
#include "bufq.h"
```

[↑ Back to docs](vquic_c_docs.md)

### `datagram`

```
    case EMSGSIZE:
      /* UDP datagram is too large; caused by PMTUD. Just let it be lost. */
      break;
```

[↑ Back to docs](vquic_c_docs.md)

### `deemed`

```
 * This function returns error if something failed outside of failing to
 * create the file. Open file success is deemed by seeing if the returned fd
...
```

[↑ Back to docs](vquic_c_docs.md)

### `default`

```
      FALLTHROUGH();
    default:
      failf(data, "sendmsg() returned %zd (errno %d)", sent, SOCKERRNO);
```

[↑ Back to docs](vquic_c_docs.md)

### `define`

```
 * we do not use otherwise.
#define HAVE_SENDMMSG
 */
```

[↑ Back to docs](vquic_c_docs.md)

### `defined`

```
 */
#if defined(HAVE_SENDMMSG)
#define _GNU_SOURCE
```

[↑ Back to docs](vquic_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_c_docs.md)

### `descriptor`

```
 * If the QLOGDIR environment variable is set, open and return a file
 * descriptor to write the log to.
 *
```

[↑ Back to docs](vquic_c_docs.md)

### `diagnostic`

```
#ifndef __GLIBC__
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wsign-compare"
```

[↑ Back to docs](vquic_c_docs.md)

### `disable`

```
        /* GSO failure */
        failf(data, "sendmsg() returned %zd (errno %d); disable GSO", sent,
              SOCKERRNO);
```

[↑ Back to docs](vquic_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_c_docs.md)

### `do_sendmsg`

```

static CURLcode do_sendmsg(struct Curl_cfilter *cf,
                           struct Curl_easy *data,
```

[↑ Back to docs](vquic_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_c_docs.md)

### `does`

```
    /* Only set this, when we need it. macOS, for example,
     * does not seem to like a msg_control of length 0. */
    msg.msg_control = msg_ctrl;
```

[↑ Back to docs](vquic_c_docs.md)

### `domain`

```
  if(conn->transport == TRNSPRT_UNIX) {
    /* cannot do QUIC over a unix domain socket */
    return CURLE_QUIC_CONNECT_ERROR;
```

[↑ Back to docs](vquic_c_docs.md)

### `dynbuf`

```
#include "bufq.h"
#include "dynbuf.h"
#include "cfilters.h"
```

[↑ Back to docs](vquic_c_docs.md)


## E

### `EAGAIN`

```
    switch(SOCKERRNO) {
    case EAGAIN:
#if EAGAIN != EWOULDBLOCK
```

[↑ Back to docs](vquic_c_docs.md)

### `ECONNREFUSED`

```
      }
      if(!cf->connected && SOCKERRNO == ECONNREFUSED) {
        struct ip_quadruple ip;
```

[↑ Back to docs](vquic_c_docs.md)

### `EINTR`

```

  while((sent = sendmsg(qctx->sockfd, &msg, 0)) == -1 && SOCKERRNO == EINTR)
    ;
```

[↑ Back to docs](vquic_c_docs.md)

### `EIO`

```
      break;
    case EIO:
      if(pktlen > gsolen) {
```

[↑ Back to docs](vquic_c_docs.md)

### `EMSGSIZE`

```
      return CURLE_AGAIN;
    case EMSGSIZE:
      /* UDP datagram is too large; caused by PMTUD. Just let it be lost. */
```

[↑ Back to docs](vquic_c_docs.md)

### `EWOULDBLOCK`

```
    case EAGAIN:
#if EAGAIN != EWOULDBLOCK
    case EWOULDBLOCK:
```

[↑ Back to docs](vquic_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vquic_c_docs.md)

### `elif`

```
  Curl_ngtcp2_ver(p, len);
#elif defined(USE_OPENSSL_QUIC) && defined(USE_NGHTTP3)
  Curl_osslq_ver(p, len);
```

[↑ Back to docs](vquic_c_docs.md)

### `else`

```
#define QLOGMODE O_WRONLY|O_CREAT|O_BINARY
#else
#define QLOGMODE O_WRONLY|O_CREAT
```

[↑ Back to docs](vquic_c_docs.md)

### `end`

```
#undef _GNU_SOURCE
#endif

```

[↑ Back to docs](vquic_c_docs.md)

### `endif`

```
#undef _GNU_SOURCE
#endif

```

[↑ Back to docs](vquic_c_docs.md)

### `environment`

```
/*
 * If the QLOGDIR environment variable is set, open and return a file
 * descriptor to write the log to.
```

[↑ Back to docs](vquic_c_docs.md)

### `errno`

```
        /* GSO failure */
        failf(data, "sendmsg() returned %zd (errno %d); disable GSO", sent,
              SOCKERRNO);
```

[↑ Back to docs](vquic_c_docs.md)

### `error`

```
#include "vquic_int.h"
#include "strerror.h"

```

[↑ Back to docs](vquic_c_docs.md)

### `errstr`

```
  int mcount, i, n;
  char errstr[STRERROR_LEN];
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](vquic_c_docs.md)

### `example`

```
  if(pktlen > gsolen) {
    /* Only set this, when we need it. macOS, for example,
     * does not seem to like a msg_control of length 0. */
```

[↑ Back to docs](vquic_c_docs.md)

### `experimental`

```

/* WIP, experimental: use recvmmsg() on linux
 * we have no configure check, yet
```

[↑ Back to docs](vquic_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vquic_c_docs.md)


## F

### `FALLTHROUGH`

```
      }
      FALLTHROUGH();
    default:
```

[↑ Back to docs](vquic_c_docs.md)

### `FALSE`

```
#if defined(__linux__) && defined(UDP_SEGMENT) && defined(HAVE_SENDMSG)
  qctx->no_gso = FALSE;
#else
```

[↑ Back to docs](vquic_c_docs.md)

### `failed`

```
 *
 * This function returns error if something failed outside of failing to
 * create the file. Open file success is deemed by seeing if the returned ...
```

[↑ Back to docs](vquic_c_docs.md)

### `failf`

```
        /* GSO failure */
        failf(data, "sendmsg() returned %zd (errno %d); disable GSO", sent,
              SOCKERRNO);
```

[↑ Back to docs](vquic_c_docs.md)

### `failing`

```
 *
 * This function returns error if something failed outside of failing to
 * create the file. Open file success is deemed by seeing if the returned ...
```

[↑ Back to docs](vquic_c_docs.md)

### `failure`

```
      if(pktlen > gsolen) {
        /* GSO failure */
        failf(data, "sendmsg() returned %zd (errno %d); disable GSO", sent,
```

[↑ Back to docs](vquic_c_docs.md)

### `fcntl`

```
#ifdef HAVE_FCNTL_H
#include <fcntl.h>
#endif
```

[↑ Back to docs](vquic_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](vquic_c_docs.md)

### `first_byte_at`

```
      qctx->got_first_byte = TRUE;
      qctx->first_byte_at = qctx->last_op;
    }
```

[↑ Back to docs](vquic_c_docs.md)

### `flags`

```
  }
  if(!(conn->handler->flags & PROTOPT_SSL)) {
    failf(data, "HTTP/3 requested for non-HTTPS URL");
```

[↑ Back to docs](vquic_c_docs.md)

### `fname`

```
  if(qlog_dir) {
    struct dynbuf fname;
    CURLcode result;
```

[↑ Back to docs](vquic_c_docs.md)

### `for`

```
 * we have no configure check, yet
 * and also it is only available for _GNU_SOURCE, which
 * we do not use otherwise.
```

[↑ Back to docs](vquic_c_docs.md)

### `function`

```
 *
 * This function returns error if something failed outside of failing to
 * create the file. Open file success is deemed by seeing if the returned ...
```

[↑ Back to docs](vquic_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](vquic_c_docs.md)


## G

### `GSO`

```
      if(pktlen > gsolen) {
        /* GSO failure */
        failf(data, "sendmsg() returned %zd (errno %d); disable GSO", sent,
```

[↑ Back to docs](vquic_c_docs.md)

### `getenv`

```
  {
    char *p = getenv("CURL_DBG_QUIC_WBLOCK");
    if(p) {
```

[↑ Back to docs](vquic_c_docs.md)

### `got_first_byte`

```
  if(!result) {
    if(!qctx->got_first_byte) {
      qctx->got_first_byte = TRUE;
```

[↑ Back to docs](vquic_c_docs.md)

### `goto`

```
        CURL_TRC_CF(data, cf, "ingress, recvmmsg -> EAGAIN");
        goto out;
      }
```

[↑ Back to docs](vquic_c_docs.md)

### `gso`

```
#if defined(__linux__) && defined(UDP_SEGMENT) && defined(HAVE_SENDMSG)
  qctx->no_gso = FALSE;
#else
```

[↑ Back to docs](vquic_c_docs.md)

### `gso_size`

```
{
  int gso_size = 0;
#if defined(__linux__) && defined(UDP_GRO)
```

[↑ Back to docs](vquic_c_docs.md)

### `gsolen`

```
                                   const uint8_t *pkt, size_t pktlen,
                                   size_t gsolen, size_t *psent);

```

[↑ Back to docs](vquic_c_docs.md)


## H

### `HAVE_FCNTL_H`

```
#endif
#ifdef HAVE_FCNTL_H
#include <fcntl.h>
```

[↑ Back to docs](vquic_c_docs.md)

### `HAVE_NETINET_UDP_H`

```

#ifdef HAVE_NETINET_UDP_H
#include <netinet/udp.h>
```

[↑ Back to docs](vquic_c_docs.md)

### `HAVE_SENDMMSG`

```
 * we do not use otherwise.
#define HAVE_SENDMMSG
 */
```

[↑ Back to docs](vquic_c_docs.md)

### `HAVE_SENDMSG`

```
                  BUFQ_OPT_SOFT_LIMIT);
#if defined(__linux__) && defined(UDP_SEGMENT) && defined(HAVE_SENDMSG)
  qctx->no_gso = FALSE;
```

[↑ Back to docs](vquic_c_docs.md)

### `HTTP`

```

#ifdef USE_HTTP3

```

[↑ Back to docs](vquic_c_docs.md)

### `HTTPS`

```
  if(!(conn->handler->flags & PROTOPT_SSL)) {
    failf(data, "HTTP/3 requested for non-HTTPS URL");
    return CURLE_URL_MALFORMAT;
```

[↑ Back to docs](vquic_c_docs.md)

### `handler`

```
#else
  return ((conn->handler->protocol & PROTO_FAMILY_HTTP) &&
          (conn->httpversion == 30));
```

[↑ Back to docs](vquic_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic_c_docs.md)

### `hex`

```
    for(i = 0; (i < scidlen) && !result; i++) {
      char hex[3];
      msnprintf(hex, 3, "%02x", scid[i]);
```

[↑ Back to docs](vquic_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_c_docs.md)

### `httpproxy`

```
  }
  if(conn->bits.httpproxy && conn->bits.tunnel_proxy) {
    failf(data, "HTTP/3 is not supported over an HTTP proxy");
```

[↑ Back to docs](vquic_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_c_docs.md)

### `httpversion`

```
  return ((conn->handler->protocol & PROTO_FAMILY_HTTP) &&
          (conn->httpversion == 30));
#endif
```

[↑ Back to docs](vquic_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vquic_c_docs.md)

### `ifdef`

```

#ifdef HAVE_NETINET_UDP_H
#include <netinet/udp.h>
```

[↑ Back to docs](vquic_c_docs.md)

### `ifndef`

```
  /* Workaround musl CMSG_NXTHDR issue */
#ifndef __GLIBC__
#pragma clang diagnostic push
```

[↑ Back to docs](vquic_c_docs.md)

### `ignored`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wsign-compare"
#pragma clang diagnostic ignored "-Wcast-align"
```

[↑ Back to docs](vquic_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vquic_c_docs.md)

### `include`

```
#define _GNU_SOURCE
#include <sys/socket.h>
#undef _GNU_SOURCE
```

[↑ Back to docs](vquic_c_docs.md)

### `infof`

```
  (void)data;
  DEBUGF(infof(data, "QUIC is not supported in this build"));
  return CURLE_NOT_BUILT_IN;
```

[↑ Back to docs](vquic_c_docs.md)

### `ingress`

```
      if(SOCKERRNO == EAGAIN || SOCKERRNO == EWOULDBLOCK) {
        CURL_TRC_CF(data, cf, "ingress, recvmmsg -> EAGAIN");
        goto out;
```

[↑ Back to docs](vquic_c_docs.md)

### `int`

```
#include "vquic.h"
#include "vquic_int.h"
#include "strerror.h"
```

[↑ Back to docs](vquic_c_docs.md)

### `iov_base`

```
  *psent = 0;
  msg_iov.iov_base = (uint8_t *)pkt;
  msg_iov.iov_len = pktlen;
```

[↑ Back to docs](vquic_c_docs.md)

### `iov_len`

```
  msg_iov.iov_base = (uint8_t *)pkt;
  msg_iov.iov_len = pktlen;
  msg.msg_iov = &msg_iov;
```

[↑ Back to docs](vquic_c_docs.md)

### `iovec`

```
#ifdef HAVE_SENDMSG
  struct iovec msg_iov;
  struct msghdr msg = {0};
```

[↑ Back to docs](vquic_c_docs.md)

### `ip_quadruple`

```
      if(!cf->connected && SOCKERRNO == ECONNREFUSED) {
        struct ip_quadruple ip;
        Curl_cf_socket_peek(cf->next, data, NULL, NULL, &ip);
```

[↑ Back to docs](vquic_c_docs.md)

### `issue`

```

  /* Workaround musl CMSG_NXTHDR issue */
#ifndef __GLIBC__
```

[↑ Back to docs](vquic_c_docs.md)

### `it`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic_c_docs.md)


## J

### `Just`

```
    case EMSGSIZE:
      /* UDP datagram is too large; caused by PMTUD. Just let it be lost. */
      break;
```

[↑ Back to docs](vquic_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vquic_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vquic_c_docs.md)

### `large`

```
    case EMSGSIZE:
      /* UDP datagram is too large; caused by PMTUD. Just let it be lost. */
      break;
```

[↑ Back to docs](vquic_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](vquic_c_docs.md)

### `last_io`

```
  if(!result)
    qctx->last_io = qctx->last_op;
  return result;
```

[↑ Back to docs](vquic_c_docs.md)

### `last_op`

```
{
  qctx->last_op = Curl_now();
}
```

[↑ Back to docs](vquic_c_docs.md)

### `len`

```

void Curl_quic_ver(char *p, size_t len)
{
```

[↑ Back to docs](vquic_c_docs.md)

### `length`

```
    /* Only set this, when we need it. macOS, for example,
     * does not seem to like a msg_control of length 0. */
    msg.msg_control = msg_ctrl;
```

[↑ Back to docs](vquic_c_docs.md)

### `let`

```
    case EMSGSIZE:
      /* UDP datagram is too large; caused by PMTUD. Just let it be lost. */
      break;
```

[↑ Back to docs](vquic_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_c_docs.md)

### `like`

```
    /* Only set this, when we need it. macOS, for example,
     * does not seem to like a msg_control of length 0. */
    msg.msg_control = msg_ctrl;
```

[↑ Back to docs](vquic_c_docs.md)

### `linux`

```

/* WIP, experimental: use recvmmsg() on linux
 * we have no configure check, yet
```

[↑ Back to docs](vquic_c_docs.md)

### `log`

```
 * If the QLOGDIR environment variable is set, open and return a file
 * descriptor to write the log to.
 *
```

[↑ Back to docs](vquic_c_docs.md)

### `long`

```
    if(p) {
      long l = strtol(p, NULL, 10);
      if(l >= 0 && l <= 100)
```

[↑ Back to docs](vquic_c_docs.md)

### `lost`

```
    case EMSGSIZE:
      /* UDP datagram is too large; caused by PMTUD. Just let it be lost. */
      break;
```

[↑ Back to docs](vquic_c_docs.md)


## M

### `MMSG_NUM`

```
{
#define MMSG_NUM  64
  struct iovec msg_iov[MMSG_NUM];
```

[↑ Back to docs](vquic_c_docs.md)

### `max_pkts`

```
                                 struct cf_quic_ctx *qctx,
                                 size_t max_pkts,
                                 vquic_re...
```

[↑ Back to docs](vquic_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_c_docs.md)

### `mcount`

```
  size_t total_nread, pkts;
  int mcount, i, n;
  char errstr[STRERROR_LEN];
```

[↑ Back to docs](vquic_c_docs.md)

### `memcpy`

```
    if(cmsg->cmsg_level == SOL_UDP && cmsg->cmsg_type == UDP_GRO) {
      memcpy(&gso_size, CMSG_DATA(cmsg), sizeof(gso_size));

```

[↑ Back to docs](vquic_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](vquic_c_docs.md)

### `memset`

```
    n = (int)CURLMIN(MMSG_NUM, max_pkts);
    memset(&mmsg, 0, sizeof(mmsg));
    for(i = 0; i < n; ++i) {
```

[↑ Back to docs](vquic_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_c_docs.md)

### `mmsg`

```

/* WIP, experimental: use recvmmsg() on linux
 * we have no configure check, yet
```

[↑ Back to docs](vquic_c_docs.md)

### `mmsghdr`

```
  struct iovec msg_iov[MMSG_NUM];
  struct mmsghdr mmsg[MMSG_NUM];
  uint8_t msg_ctrl[MMSG_NUM * CMSG_SPACE(sizeof(uint16_t))];
```

[↑ Back to docs](vquic_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_c_docs.md)

### `msg`

```

/* WIP, experimental: use recvmmsg() on linux
 * we have no configure check, yet
```

[↑ Back to docs](vquic_c_docs.md)

### `msg_control`

```
    /* Only set this, when we need it. macOS, for example,
     * does not seem to like a msg_control of length 0. */
    msg.msg_control = msg_ctrl;
```

[↑ Back to docs](vquic_c_docs.md)

### `msg_controllen`

```
    assert(sizeof(msg_ctrl) >= CMSG_SPACE(sizeof(uint16_t)));
    msg.msg_controllen = CMSG_SPACE(sizeof(uint16_t));
    cm = CMSG_FIRSTHDR(&msg);
```

[↑ Back to docs](vquic_c_docs.md)

### `msg_ctrl`

```
#if defined(__linux__) && defined(UDP_SEGMENT)
  uint8_t msg_ctrl[32];
  struct cmsghdr *cm;
```

[↑ Back to docs](vquic_c_docs.md)

### `msg_hdr`

```
      msg_iov[i].iov_len = (int)sizeof(bufs[i]);
      mmsg[i].msg_hdr.msg_iov = &msg_iov[i];
      mmsg[i].msg_hdr.msg_iovlen = 1;
```

[↑ Back to docs](vquic_c_docs.md)

### `msg_iov`

```
#ifdef HAVE_SENDMSG
  struct iovec msg_iov;
  struct msghdr msg = {0};
```

[↑ Back to docs](vquic_c_docs.md)

### `msg_iovlen`

```
  msg.msg_iov = &msg_iov;
  msg.msg_iovlen = 1;

```

[↑ Back to docs](vquic_c_docs.md)

### `msg_len`

```
    cm->cmsg_type = UDP_SEGMENT;
    cm->cmsg_len = CMSG_LEN(sizeof(uint16_t));
    *(uint16_t *)(void *)CMSG_DATA(cm) = gsolen & 0xffff;
```

[↑ Back to docs](vquic_c_docs.md)

### `msg_name`

```
      mmsg[i].msg_hdr.msg_iovlen = 1;
      mmsg[i].msg_hdr.msg_name = &remote_addr[i];
      mmsg[i].msg_hdr.msg_namelen = sizeof(remote_addr[i]);
```

[↑ Back to docs](vquic_c_docs.md)

### `msg_namelen`

```
      mmsg[i].msg_hdr.msg_name = &remote_addr[i];
      mmsg[i].msg_hdr.msg_namelen = sizeof(remote_addr[i]);
      mmsg[i].msg_hdr.msg_control = &msg...
```

[↑ Back to docs](vquic_c_docs.md)

### `msghdr`

```
  struct iovec msg_iov;
  struct msghdr msg = {0};
  ssize_t sent;
```

[↑ Back to docs](vquic_c_docs.md)

### `msghdr_get_udp_gro`

```
#if defined(HAVE_SENDMMSG) || defined(HAVE_SENDMSG)
static size_t msghdr_get_udp_gro(struct msghdr *msg)
{
```

[↑ Back to docs](vquic_c_docs.md)

### `msnprintf`

```
      char hex[3];
      msnprintf(hex, 3, "%02x", scid[i]);
      result = Curl_dyn_add(&fname, hex);
```

[↑ Back to docs](vquic_c_docs.md)

### `musl`

```

  /* Workaround musl CMSG_NXTHDR issue */
#ifndef __GLIBC__
```

[↑ Back to docs](vquic_c_docs.md)


## N

### `NULL`

```
    if(p) {
      long l = strtol(p, NULL, 10);
      if(l >= 0 && l <= 100)
```

[↑ Back to docs](vquic_c_docs.md)

### `NW_CHUNK_SIZE`

```

#define NW_CHUNK_SIZE     (64 * 1024)
#define NW_SEND_CHUNKS    2
```

[↑ Back to docs](vquic_c_docs.md)

### `NW_SEND_CHUNKS`

```
#define NW_CHUNK_SIZE     (64 * 1024)
#define NW_SEND_CHUNKS    2

```

[↑ Back to docs](vquic_c_docs.md)

### `need`

```
  if(pktlen > gsolen) {
    /* Only set this, when we need it. macOS, for example,
     * does not seem to like a msg_control of length 0. */
```

[↑ Back to docs](vquic_c_docs.md)

### `netinet`

```
#ifdef HAVE_NETINET_UDP_H
#include <netinet/udp.h>
#endif
```

[↑ Back to docs](vquic_c_docs.md)

### `network`

```
#ifdef DEBUGBUILD
  /* simulate network blocking/partial writes */
  if(qctx->wblock_percent > 0) {
```

[↑ Back to docs](vquic_c_docs.md)

### `new_file_perms`

```
      int qlogfd = open(Curl_dyn_ptr(&fname), QLOGMODE,
                        data->set.new_file_perms);
      if(qlogfd != -1)
```

[↑ Back to docs](vquic_c_docs.md)

### `next`

```
        struct ip_quadruple ip;
        Curl_cf_socket_peek(cf->next, data, NULL, NULL, &ip);
        failf(data, "QUIC: connection to %s port %u refu...
```

[↑ Back to docs](vquic_c_docs.md)

### `no_gso`

```
#if defined(__linux__) && defined(UDP_SEGMENT) && defined(HAVE_SENDMSG)
  qctx->no_gso = FALSE;
#else
```

[↑ Back to docs](vquic_c_docs.md)

### `non`

```
  if(!(conn->handler->flags & PROTOPT_SSL)) {
    failf(data, "HTTP/3 requested for non-HTTPS URL");
    return CURLE_URL_MALFORMAT;
```

[↑ Back to docs](vquic_c_docs.md)

### `not`

```
 * and also it is only available for _GNU_SOURCE, which
 * we do not use otherwise.
#define HAVE_SENDMMSG
```

[↑ Back to docs](vquic_c_docs.md)

### `nread`

```
  struct sockaddr_storage remote_addr[MMSG_NUM];
  size_t total_nread, pkts;
  int mcount, i, n;
```

[↑ Back to docs](vquic_c_docs.md)


## O

### `O_BINARY`

```

#ifdef O_BINARY
#define QLOGMODE O_WRONLY|O_CREAT|O_BINARY
```

[↑ Back to docs](vquic_c_docs.md)

### `O_CREAT`

```
#ifdef O_BINARY
#define QLOGMODE O_WRONLY|O_CREAT|O_BINARY
#else
```

[↑ Back to docs](vquic_c_docs.md)

### `O_WRONLY`

```
#ifdef O_BINARY
#define QLOGMODE O_WRONLY|O_CREAT|O_BINARY
#else
```

[↑ Back to docs](vquic_c_docs.md)

### `Only`

```
  if(pktlen > gsolen) {
    /* Only set this, when we need it. macOS, for example,
     * does not seem to like a msg_control of length 0. */
```

[↑ Back to docs](vquic_c_docs.md)

### `Open`

```
 * This function returns error if something failed outside of failing to
 * create the file. Open file success is deemed by seeing if the returned fd
...
```

[↑ Back to docs](vquic_c_docs.md)

### `offset`

```
  size_t pktlen;
  size_t offset, to;

```

[↑ Back to docs](vquic_c_docs.md)

### `only`

```
 * we have no configure check, yet
 * and also it is only available for _GNU_SOURCE, which
 * we do not use otherwise.
```

[↑ Back to docs](vquic_c_docs.md)

### `open`

```
/*
 * If the QLOGDIR environment variable is set, open and return a file
 * descriptor to write the log to.
```

[↑ Back to docs](vquic_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](vquic_c_docs.md)

### `otherwise`

```
 * and also it is only available for _GNU_SOURCE, which
 * we do not use otherwise.
#define HAVE_SENDMMSG
```

[↑ Back to docs](vquic_c_docs.md)

### `out`

```
        CURL_TRC_CF(data, cf, "ingress, recvmmsg -> EAGAIN");
        goto out;
      }
```

[↑ Back to docs](vquic_c_docs.md)

### `outside`

```
 *
 * This function returns error if something failed outside of failing to
 * create the file. Open file success is deemed by seeing if the returned ...
```

[↑ Back to docs](vquic_c_docs.md)

### `over`

```
  if(conn->transport == TRNSPRT_UNIX) {
    /* cannot do QUIC over a unix domain socket */
    return CURLE_QUIC_CONNECT_ERROR;
```

[↑ Back to docs](vquic_c_docs.md)


## P

### `PMTUD`

```
    case EMSGSIZE:
      /* UDP datagram is too large; caused by PMTUD. Just let it be lost. */
      break;
```

[↑ Back to docs](vquic_c_docs.md)

### `PROTOPT_SSL`

```
  }
  if(!(conn->handler->flags & PROTOPT_SSL)) {
    failf(data, "HTTP/3 requested for non-HTTPS URL");
```

[↑ Back to docs](vquic_c_docs.md)

### `PROTO_FAMILY_HTTP`

```
#else
  return ((conn->handler->protocol & PROTO_FAMILY_HTTP) &&
          (conn->httpversion == 30));
```

[↑ Back to docs](vquic_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](vquic_c_docs.md)

### `packets`

```

static CURLcode vquic_send_packets(struct Curl_cfilter *cf,
                                   struct Curl_easy *data,
```

[↑ Back to docs](vquic_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_c_docs.md)

### `partial`

```
#ifdef DEBUGBUILD
  /* simulate network blocking/partial writes */
  if(qctx->wblock_percent > 0) {
```

[↑ Back to docs](vquic_c_docs.md)

### `pcf`

```

CURLcode Curl_cf_quic_create(struct Curl_cfilter **pcf,
                             struct Curl_easy *data,
```

[↑ Back to docs](vquic_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic_c_docs.md)

### `pkt`

```
                                   struct cf_quic_ctx *qctx,
                                   const uint8_t *pkt, size_t pktlen,
                   ...
```

[↑ Back to docs](vquic_c_docs.md)

### `pktlen`

```
                                   struct cf_quic_ctx *qctx,
                                   const uint8_t *pkt, size_t pktlen,
                   ...
```

[↑ Back to docs](vquic_c_docs.md)

### `pkts`

```
                                 struct cf_quic_ctx *qctx,
                                 size_t max_pkts,
                                 vquic_re...
```

[↑ Back to docs](vquic_c_docs.md)

### `pop`

```
#ifndef __GLIBC__
#pragma clang diagnostic pop
#endif
```

[↑ Back to docs](vquic_c_docs.md)

### `port`

```
        Curl_cf_socket_peek(cf->next, data, NULL, NULL, &ip);
        failf(data, "QUIC: connection to %s port %u refused",
              ip.remote_ip...
```

[↑ Back to docs](vquic_c_docs.md)

### `pragma`

```
#ifndef __GLIBC__
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wsign-compare"
```

[↑ Back to docs](vquic_c_docs.md)

### `protocol`

```
#else
  return ((conn->handler->protocol & PROTO_FAMILY_HTTP) &&
          (conn->httpversion == 30));
```

[↑ Back to docs](vquic_c_docs.md)

### `proxy`

```
#ifndef CURL_DISABLE_PROXY
  if(conn->bits.socksproxy) {
    failf(data, "HTTP/3 is not supported over a SOCKS proxy");
```

[↑ Back to docs](vquic_c_docs.md)

### `psent`

```
                                   const uint8_t *pkt, size_t pktlen,
                                   size_t gsolen, size_t *psent);

```

[↑ Back to docs](vquic_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_c_docs.md)

### `push`

```
#ifndef __GLIBC__
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wsign-compare"
```

[↑ Back to docs](vquic_c_docs.md)


## Q

### `QLOGDIR`

```
/*
 * If the QLOGDIR environment variable is set, open and return a file
 * descriptor to write the log to.
```

[↑ Back to docs](vquic_c_docs.md)

### `QLOGMODE`

```
#ifdef O_BINARY
#define QLOGMODE O_WRONLY|O_CREAT|O_BINARY
#else
```

[↑ Back to docs](vquic_c_docs.md)

### `QUIC`

```
  Curl_ngtcp2_ver(p, len);
#elif defined(USE_OPENSSL_QUIC) && defined(USE_NGHTTP3)
  Curl_osslq_ver(p, len);
```

[↑ Back to docs](vquic_c_docs.md)

### `qctx`

```

CURLcode vquic_ctx_init(struct cf_quic_ctx *qctx)
{
```

[↑ Back to docs](vquic_c_docs.md)

### `qlog_dir`

```
{
  const char *qlog_dir = getenv("QLOGDIR");
  *qlogfdp = -1;
```

[↑ Back to docs](vquic_c_docs.md)

### `qlogfd`

```
                      size_t scidlen,
                      int *qlogfdp)
{
```

[↑ Back to docs](vquic_c_docs.md)

### `qlogfdp`

```
                      size_t scidlen,
                      int *qlogfdp)
{
```

[↑ Back to docs](vquic_c_docs.md)


## R

### `rand`

```
#include "curl_quiche.h"
#include "rand.h"
#include "vquic.h"
```

[↑ Back to docs](vquic_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_c_docs.md)

### `recv_cb`

```
                                 size_t max_pkts,
                                 vquic_recv_pkt_cb *recv_cb, void *userp)
{
```

[↑ Back to docs](vquic_c_docs.md)

### `recvd`

```
  if(total_nread || result)
    CURL_TRC_CF(data, cf, "recvd %zu packets with %zu bytes -> %d",
                pkts, total_nread, result);
```

[↑ Back to docs](vquic_c_docs.md)

### `recvfrom`

```
#else /* HAVE_SENDMMSG || HAVE_SENDMSG */
static CURLcode recvfrom_packets(struct Curl_cfilter *cf,
                                 struct Curl_easy ...
```

[↑ Back to docs](vquic_c_docs.md)

### `recvfrom_packets`

```
#else /* HAVE_SENDMMSG || HAVE_SENDMSG */
static CURLcode recvfrom_packets(struct Curl_cfilter *cf,
                                 struct Curl_easy ...
```

[↑ Back to docs](vquic_c_docs.md)

### `recvmmsg`

```

/* WIP, experimental: use recvmmsg() on linux
 * we have no configure check, yet
```

[↑ Back to docs](vquic_c_docs.md)

### `recvmmsg_packets`

```
#ifdef HAVE_SENDMMSG
static CURLcode recvmmsg_packets(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](vquic_c_docs.md)

### `recvmsg`

```
      Curl_strerror(SOCKERRNO, errstr, sizeof(errstr));
      failf(data, "QUIC: recvmsg() unexpectedly returned %d (errno=%d; %s)",
                 ...
```

[↑ Back to docs](vquic_c_docs.md)

### `recvmsg_packets`

```
#elif defined(HAVE_SENDMSG)
static CURLcode recvmsg_packets(struct Curl_cfilter *cf,
                                struct Curl_easy *data,
```

[↑ Back to docs](vquic_c_docs.md)

### `refused`

```
        Curl_cf_socket_peek(cf->next, data, NULL, NULL, &ip);
        failf(data, "QUIC: connection to %s port %u refused",
              ip.remote_ip...
```

[↑ Back to docs](vquic_c_docs.md)

### `remote_addr`

```
  uint8_t bufs[MMSG_NUM][2*1024];
  struct sockaddr_storage remote_addr[MMSG_NUM];
  size_t total_nread, pkts;
```

[↑ Back to docs](vquic_c_docs.md)

### `remote_addrlen`

```
  struct sockaddr_storage remote_addr;
  socklen_t remote_addrlen = sizeof(remote_addr);
  size_t total_nread, pkts;
```

[↑ Back to docs](vquic_c_docs.md)

### `remote_ip`

```
        failf(data, "QUIC: connection to %s port %u refused",
              ip.remote_ip, ip.remote_port);
        result = CURLE_COULDNT_CONNECT;
```

[↑ Back to docs](vquic_c_docs.md)

### `remote_port`

```
        failf(data, "QUIC: connection to %s port %u refused",
              ip.remote_ip, ip.remote_port);
        result = CURLE_COULDNT_CONNECT;
```

[↑ Back to docs](vquic_c_docs.md)

### `requested`

```
  if(!(conn->handler->flags & PROTOPT_SSL)) {
    failf(data, "HTTP/3 requested for non-HTTPS URL");
    return CURLE_URL_MALFORMAT;
```

[↑ Back to docs](vquic_c_docs.md)

### `result`

```
{
  CURLcode result;
#ifdef DEBUGBUILD
```

[↑ Back to docs](vquic_c_docs.md)

### `return`

```

  return CURLE_OK;
}
```

[↑ Back to docs](vquic_c_docs.md)

### `returned`

```
        /* GSO failure */
        failf(data, "sendmsg() returned %zd (errno %d); disable GSO", sent,
              SOCKERRNO);
```

[↑ Back to docs](vquic_c_docs.md)

### `returns`

```
 *
 * This function returns error if something failed outside of failing to
 * create the file. Open file success is deemed by seeing if the returned ...
```

[↑ Back to docs](vquic_c_docs.md)


## S

### `SEND_TYPE_ARG3`

```
  while((sent = send(qctx->sockfd,
                     (const char *)pkt, (SEND_TYPE_ARG3)pktlen, 0)) == -1 &&
        SOCKERRNO == EINTR)
```

[↑ Back to docs](vquic_c_docs.md)

### `SOCKERRNO`

```

  while((sent = sendmsg(qctx->sockfd, &msg, 0)) == -1 && SOCKERRNO == EINTR)
    ;
```

[↑ Back to docs](vquic_c_docs.md)

### `SOCKS`

```
  if(conn->bits.socksproxy) {
    failf(data, "HTTP/3 is not supported over a SOCKS proxy");
    return CURLE_URL_MALFORMAT;
```

[↑ Back to docs](vquic_c_docs.md)

### `SOL_UDP`

```
    cm = CMSG_FIRSTHDR(&msg);
    cm->cmsg_level = SOL_UDP;
    cm->cmsg_type = UDP_SEGMENT;
```

[↑ Back to docs](vquic_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vquic_c_docs.md)

### `STRERROR_LEN`

```
  int mcount, i, n;
  char errstr[STRERROR_LEN];
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](vquic_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic_c_docs.md)

### `scid`

```
CURLcode Curl_qlogdir(struct Curl_easy *data,
                      unsigned char *scid,
                      size_t scidlen,
```

[↑ Back to docs](vquic_c_docs.md)

### `scidlen`

```
                      unsigned char *scid,
                      size_t scidlen,
                      int *qlogfdp)
```

[↑ Back to docs](vquic_c_docs.md)

### `seeing`

```
 * This function returns error if something failed outside of failing to
 * create the file. Open file success is deemed by seeing if the returned fd
...
```

[↑ Back to docs](vquic_c_docs.md)

### `seem`

```
    /* Only set this, when we need it. macOS, for example,
     * does not seem to like a msg_control of length 0. */
    msg.msg_control = msg_ctrl;
```

[↑ Back to docs](vquic_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_c_docs.md)

### `send`

```
{
  Curl_bufq_init2(&qctx->sendbuf, NW_CHUNK_SIZE, NW_SEND_CHUNKS,
                  BUFQ_OPT_SOFT_LIMIT);
```

[↑ Back to docs](vquic_c_docs.md)

### `send_packet_no_gso`

```

static CURLcode send_packet_no_gso(struct Curl_cfilter *cf,
                                   struct Curl_easy *data,
```

[↑ Back to docs](vquic_c_docs.md)

### `sendbuf`

```
{
  Curl_bufq_init2(&qctx->sendbuf, NW_CHUNK_SIZE, NW_SEND_CHUNKS,
                  BUFQ_OPT_SOFT_LIMIT);
```

[↑ Back to docs](vquic_c_docs.md)

### `sendmsg`

```

static CURLcode do_sendmsg(struct Curl_cfilter *cf,
                           struct Curl_easy *data,
```

[↑ Back to docs](vquic_c_docs.md)

### `sent`

```
                                   const uint8_t *pkt, size_t pktlen,
                                   size_t gsolen, size_t *psent);

```

[↑ Back to docs](vquic_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](vquic_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_c_docs.md)

### `simulate`

```
#ifdef DEBUGBUILD
  /* simulate network blocking/partial writes */
  if(qctx->wblock_percent > 0) {
```

[↑ Back to docs](vquic_c_docs.md)

### `size_t`

```

void Curl_quic_ver(char *p, size_t len)
{
```

[↑ Back to docs](vquic_c_docs.md)

### `sizeof`

```
    msg.msg_control = msg_ctrl;
    assert(sizeof(msg_ctrl) >= CMSG_SPACE(sizeof(uint16_t)));
    msg.msg_controllen = CMSG_SPACE(sizeof(uint16_t));
```

[↑ Back to docs](vquic_c_docs.md)

### `sockaddr`

```
  uint8_t bufs[MMSG_NUM][2*1024];
  struct sockaddr_storage remote_addr[MMSG_NUM];
  size_t total_nread, pkts;
```

[↑ Back to docs](vquic_c_docs.md)

### `sockaddr_storage`

```
  uint8_t bufs[MMSG_NUM][2*1024];
  struct sockaddr_storage remote_addr[MMSG_NUM];
  size_t total_nread, pkts;
```

[↑ Back to docs](vquic_c_docs.md)

### `socket`

```
#define _GNU_SOURCE
#include <sys/socket.h>
#undef _GNU_SOURCE
```

[↑ Back to docs](vquic_c_docs.md)

### `sockfd`

```

  while((sent = sendmsg(qctx->sockfd, &msg, 0)) == -1 && SOCKERRNO == EINTR)
    ;
```

[↑ Back to docs](vquic_c_docs.md)

### `sockindex`

```
                        const struct connectdata *conn,
                        int sockindex)
{
```

[↑ Back to docs](vquic_c_docs.md)

### `socklen_t`

```
  struct sockaddr_storage remote_addr;
  socklen_t remote_addrlen = sizeof(remote_addr);
  size_t total_nread, pkts;
```

[↑ Back to docs](vquic_c_docs.md)

### `socksproxy`

```
#ifndef CURL_DISABLE_PROXY
  if(conn->bits.socksproxy) {
    failf(data, "HTTP/3 is not supported over a SOCKS proxy");
```

[↑ Back to docs](vquic_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_c_docs.md)

### `something`

```
 *
 * This function returns error if something failed outside of failing to
 * create the file. Open file success is deemed by seeing if the returned ...
```

[↑ Back to docs](vquic_c_docs.md)

### `split_gsolen`

```
    if(qctx->split_len) {
      gsolen = qctx->split_gsolen;
      if(blen > qctx->split_len)
```

[↑ Back to docs](vquic_c_docs.md)

### `split_len`

```
    gsolen = qctx->gsolen;
    if(qctx->split_len) {
      gsolen = qctx->split_gsolen;
```

[↑ Back to docs](vquic_c_docs.md)

### `sqlog`

```
    if(!result)
      result = Curl_dyn_add(&fname, ".sqlog");

```

[↑ Back to docs](vquic_c_docs.md)

### `ssize_t`

```
  struct msghdr msg = {0};
  ssize_t sent;
#if defined(__linux__) && defined(UDP_SEGMENT)
```

[↑ Back to docs](vquic_c_docs.md)

### `static`

```

static CURLcode send_packet_no_gso(struct Curl_cfilter *cf,
                                   struct Curl_easy *data,
```

[↑ Back to docs](vquic_c_docs.md)

### `strerror`

```
#include "vquic_int.h"
#include "strerror.h"

```

[↑ Back to docs](vquic_c_docs.md)

### `strtol`

```
    if(p) {
      long l = strtol(p, NULL, 10);
      if(l >= 0 && l <= 100)
```

[↑ Back to docs](vquic_c_docs.md)

### `struct`

```

CURLcode vquic_ctx_init(struct cf_quic_ctx *qctx)
{
```

[↑ Back to docs](vquic_c_docs.md)

### `success`

```
 * This function returns error if something failed outside of failing to
 * create the file. Open file success is deemed by seeing if the returned fd
...
```

[↑ Back to docs](vquic_c_docs.md)

### `supported`

```
  if(conn->bits.socksproxy) {
    failf(data, "HTTP/3 is not supported over a SOCKS proxy");
    return CURLE_URL_MALFORMAT;
```

[↑ Back to docs](vquic_c_docs.md)

### `switch`

```
  if(sent == -1) {
    switch(SOCKERRNO) {
    case EAGAIN:
```

[↑ Back to docs](vquic_c_docs.md)

### `sys`

```
#define _GNU_SOURCE
#include <sys/socket.h>
#undef _GNU_SOURCE
```

[↑ Back to docs](vquic_c_docs.md)


## T

### `TRNSPRT_QUIC`

```
  (void)transport;
  DEBUGASSERT(transport == TRNSPRT_QUIC);
#if defined(USE_NGTCP2) && defined(USE_NGHTTP3)
```

[↑ Back to docs](vquic_c_docs.md)

### `TRNSPRT_UNIX`

```
{
  if(conn->transport == TRNSPRT_UNIX) {
    /* cannot do QUIC over a unix domain socket */
```

[↑ Back to docs](vquic_c_docs.md)

### `TRUE`

```
#else
  qctx->no_gso = TRUE;
#endif
```

[↑ Back to docs](vquic_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_c_docs.md)

### `tail_gsolen`

```
                               struct cf_quic_ctx *qctx, size_t gsolen,
                               size_t tail_len, size_t tail_gsolen)
{
```

[↑ Back to docs](vquic_c_docs.md)

### `tail_len`

```
                               struct cf_quic_ctx *qctx, size_t gsolen,
                               size_t tail_len, size_t tail_gsolen)
{
```

[↑ Back to docs](vquic_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_c_docs.md)

### `too`

```
    case EMSGSIZE:
      /* UDP datagram is too large; caused by PMTUD. Just let it be lost. */
      break;
```

[↑ Back to docs](vquic_c_docs.md)

### `total_nread`

```
  struct sockaddr_storage remote_addr[MMSG_NUM];
  size_t total_nread, pkts;
  int mcount, i, n;
```

[↑ Back to docs](vquic_c_docs.md)

### `transport`

```
                             const struct Curl_addrinfo *ai,
                             int transport)
{
```

[↑ Back to docs](vquic_c_docs.md)

### `tunnel_proxy`

```
  }
  if(conn->bits.httpproxy && conn->bits.tunnel_proxy) {
    failf(data, "HTTP/3 is not supported over an HTTP proxy");
```

[↑ Back to docs](vquic_c_docs.md)


## U

### `UDP`

```

#ifdef HAVE_NETINET_UDP_H
#include <netinet/udp.h>
```

[↑ Back to docs](vquic_c_docs.md)

### `UDP_GRO`

```
  int gso_size = 0;
#if defined(__linux__) && defined(UDP_GRO)
  struct cmsghdr *cmsg;
```

[↑ Back to docs](vquic_c_docs.md)

### `UDP_SEGMENT`

```
                  BUFQ_OPT_SOFT_LIMIT);
#if defined(__linux__) && defined(UDP_SEGMENT) && defined(HAVE_SENDMSG)
  qctx->no_gso = FALSE;
```

[↑ Back to docs](vquic_c_docs.md)

### `URL`

```

CURLcode vquic_ctx_init(struct cf_quic_ctx *qctx)
{
```

[↑ Back to docs](vquic_c_docs.md)

### `USE_HTTP3`

```

#ifdef USE_HTTP3

```

[↑ Back to docs](vquic_c_docs.md)

### `USE_MSH3`

```
  Curl_quiche_ver(p, len);
#elif defined(USE_MSH3)
  Curl_msh3_ver(p, len);
```

[↑ Back to docs](vquic_c_docs.md)

### `USE_NGHTTP3`

```
{
#if defined(USE_NGTCP2) && defined(USE_NGHTTP3)
  Curl_ngtcp2_ver(p, len);
```

[↑ Back to docs](vquic_c_docs.md)

### `USE_NGTCP2`

```
{
#if defined(USE_NGTCP2) && defined(USE_NGHTTP3)
  Curl_ngtcp2_ver(p, len);
```

[↑ Back to docs](vquic_c_docs.md)

### `USE_OPENSSL_QUIC`

```
  Curl_ngtcp2_ver(p, len);
#elif defined(USE_OPENSSL_QUIC) && defined(USE_NGHTTP3)
  Curl_osslq_ver(p, len);
```

[↑ Back to docs](vquic_c_docs.md)

### `USE_QUICHE`

```
  Curl_osslq_ver(p, len);
#elif defined(USE_QUICHE)
  Curl_quiche_ver(p, len);
```

[↑ Back to docs](vquic_c_docs.md)

### `udp`

```
#ifdef HAVE_NETINET_UDP_H
#include <netinet/udp.h>
#endif
```

[↑ Back to docs](vquic_c_docs.md)

### `uint16_t`

```
    msg.msg_control = msg_ctrl;
    assert(sizeof(msg_ctrl) >= CMSG_SPACE(sizeof(uint16_t)));
    msg.msg_controllen = CMSG_SPACE(sizeof(uint16_t));
```

[↑ Back to docs](vquic_c_docs.md)

### `uint8_t`

```
                                   struct cf_quic_ctx *qctx,
                                   const uint8_t *pkt, size_t pktlen,
                   ...
```

[↑ Back to docs](vquic_c_docs.md)

### `undef`

```
#include <sys/socket.h>
#undef _GNU_SOURCE
#endif
```

[↑ Back to docs](vquic_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](vquic_c_docs.md)

### `unexpectedly`

```
      Curl_strerror(SOCKERRNO, errstr, sizeof(errstr));
      failf(data, "QUIC: recvmsg() unexpectedly returned %d (errno=%d; %s)",
                 ...
```

[↑ Back to docs](vquic_c_docs.md)

### `unix`

```
  if(conn->transport == TRNSPRT_UNIX) {
    /* cannot do QUIC over a unix domain socket */
    return CURLE_QUIC_CONNECT_ERROR;
```

[↑ Back to docs](vquic_c_docs.md)

### `unsigned`

```
  if(qctx->wblock_percent > 0) {
    unsigned char c;
    Curl_rand(data, &c, 1);
```

[↑ Back to docs](vquic_c_docs.md)

### `urldata`

```
#endif
#include "urldata.h"
#include "bufq.h"
```

[↑ Back to docs](vquic_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_c_docs.md)

### `userp`

```
                                 size_t max_pkts,
                                 vquic_recv_pkt_cb *recv_cb, void *userp)
{
```

[↑ Back to docs](vquic_c_docs.md)


## V

### `variable`

```
/*
 * If the QLOGDIR environment variable is set, open and return a file
 * descriptor to write the log to.
```

[↑ Back to docs](vquic_c_docs.md)

### `void`

```

void Curl_quic_ver(char *p, size_t len)
{
```

[↑ Back to docs](vquic_c_docs.md)

### `vquic`

```
#include "rand.h"
#include "vquic.h"
#include "vquic_int.h"
```

[↑ Back to docs](vquic_c_docs.md)

### `vquic_ctx_free`

```

void vquic_ctx_free(struct cf_quic_ctx *qctx)
{
```

[↑ Back to docs](vquic_c_docs.md)

### `vquic_ctx_init`

```

CURLcode vquic_ctx_init(struct cf_quic_ctx *qctx)
{
```

[↑ Back to docs](vquic_c_docs.md)

### `vquic_ctx_update_time`

```
#endif
  vquic_ctx_update_time(qctx);

```

[↑ Back to docs](vquic_c_docs.md)

### `vquic_flush`

```
    if(c >= ((100-qctx->wblock_percent)*256/100)) {
      CURL_TRC_CF(data, cf, "vquic_flush() simulate EWOULDBLOCK");
      return CURLE_AGAIN;
```

[↑ Back to docs](vquic_c_docs.md)

### `vquic_int`

```
#include "vquic.h"
#include "vquic_int.h"
#include "strerror.h"
```

[↑ Back to docs](vquic_c_docs.md)

### `vquic_recv_packets`

```

CURLcode vquic_recv_packets(struct Curl_cfilter *cf,
                            struct Curl_easy *data,
```

[↑ Back to docs](vquic_c_docs.md)

### `vquic_recv_pkt_cb`

```
                                 size_t max_pkts,
                                 vquic_recv_pkt_cb *recv_cb, void *userp)
{
```

[↑ Back to docs](vquic_c_docs.md)

### `vquic_send`

```

static CURLcode vquic_send_packets(struct Curl_cfilter *cf,
                                   struct Curl_easy *data,
```

[↑ Back to docs](vquic_c_docs.md)

### `vquic_send_packets`

```

static CURLcode vquic_send_packets(struct Curl_cfilter *cf,
                                   struct Curl_easy *data,
```

[↑ Back to docs](vquic_c_docs.md)

### `vquic_send_tail_split`

```

CURLcode vquic_send_tail_split(struct Curl_cfilter *cf, struct Curl_easy *data,
                               struct cf_quic_ctx *qctx, size_t gsole...
```

[↑ Back to docs](vquic_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic_c_docs.md)

### `WIP`

```

/* WIP, experimental: use recvmmsg() on linux
 * we have no configure check, yet
```

[↑ Back to docs](vquic_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic_c_docs.md)

### `Wcast`

```
#pragma clang diagnostic ignored "-Wsign-compare"
#pragma clang diagnostic ignored "-Wcast-align"
#endif
```

[↑ Back to docs](vquic_c_docs.md)

### `Workaround`

```

  /* Workaround musl CMSG_NXTHDR issue */
#ifndef __GLIBC__
```

[↑ Back to docs](vquic_c_docs.md)

### `Wsign`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wsign-compare"
#pragma clang diagnostic ignored "-Wcast-align"
```

[↑ Back to docs](vquic_c_docs.md)

### `wblock_percent`

```
      if(l >= 0 && l <= 100)
        qctx->wblock_percent = (int)l;
    }
```

[↑ Back to docs](vquic_c_docs.md)

### `when`

```
  if(pktlen > gsolen) {
    /* Only set this, when we need it. macOS, for example,
     * does not seem to like a msg_control of length 0. */
```

[↑ Back to docs](vquic_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_c_docs.md)

### `while`

```

  while((sent = sendmsg(qctx->sockfd, &msg, 0)) == -1 && SOCKERRNO == EINTR)
    ;
```

[↑ Back to docs](vquic_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic_c_docs.md)

### `with`

```
  if(total_nread || result)
    CURL_TRC_CF(data, cf, "recvd %zu packets with %zu bytes -> %d",
                pkts, total_nread, result);
```

[↑ Back to docs](vquic_c_docs.md)

### `write`

```
#ifdef DEBUGBUILD
  /* simulate network blocking/partial writes */
  if(qctx->wblock_percent > 0) {
```

[↑ Back to docs](vquic_c_docs.md)

### `writes`

```
#ifdef DEBUGBUILD
  /* simulate network blocking/partial writes */
  if(qctx->wblock_percent > 0) {
```

[↑ Back to docs](vquic_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_c_docs.md)

### `yet`

```
/* WIP, experimental: use recvmmsg() on linux
 * we have no configure check, yet
 * and also it is only available for _GNU_SOURCE, which
```

[↑ Back to docs](vquic_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
