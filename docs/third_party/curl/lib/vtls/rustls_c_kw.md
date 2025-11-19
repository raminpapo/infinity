# Keywords Index: rustls.c

**Source:** `third_party/curl/lib/vtls/rustls.c`
**Total Keywords:** 500

---


## A

### `AF_INET`

```
  struct in6_addr in6;
  if(Curl_inet_pton(AF_INET6, hostname, &in6) > 0) {
    return true;
```

[↑ Back to docs](rustls_c_docs.md)

### `AF_INET6`

```
  struct in6_addr in6;
  if(Curl_inet_pton(AF_INET6, hostname, &in6) > 0) {
    return true;
```

[↑ Back to docs](rustls_c_docs.md)

### `ALPN_ENTRIES_MAX`

```
    struct alpn_proto_buf proto;
    rustls_slice_bytes alpn[ALPN_ENTRIES_MAX];
    size_t i;
```

[↑ Back to docs](rustls_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](rustls_c_docs.md)

### `Andrews`

```
 *
 * Copyright (C) Jacob Hoffman-Andrews,
 * <github@hoffman-andrews.com>
```

[↑ Back to docs](rustls_c_docs.md)

### `according`

```
    /*
    * Connection has been established according to rustls. Set send/recv
    * handlers, and update the state machine.
```

[↑ Back to docs](rustls_c_docs.md)

### `added`

```

  /* If a previous send blocked, we already added its plain bytes
   * to rustsls and must not do that again. Flush the TLS bytes and,
```

[↑ Back to docs](rustls_c_docs.md)

### `adding`

```
  if(blen > 0) {
    CURL_TRC_CF(data, cf, "cf_send: adding %zu plain bytes to rustls", blen);
    rresult = rustls_connection_write(rconn, buf, blen,...
```

[↑ Back to docs](rustls_c_docs.md)

### `address`

```
      config_builder, cr_verify_none);
    /* rustls does not support IP addresses (as of 0.19.0), and will reject
     * connections created with an ...
```

[↑ Back to docs](rustls_c_docs.md)

### `addresses`

```
      config_builder, cr_verify_none);
    /* rustls does not support IP addresses (as of 0.19.0), and will reject
     * connections created with an ...
```

[↑ Back to docs](rustls_c_docs.md)

### `adjust_pollset`

```
  cr_connect_nonblocking,          /* connect_nonblocking */
  Curl_ssl_adjust_pollset,         /* adjust_pollset */
  cr_get_internals,              ...
```

[↑ Back to docs](rustls_c_docs.md)

### `after`

```
    if(io_error == EAGAIN || io_error == EWOULDBLOCK) {
      CURL_TRC_CF(data, cf, "cf_send: EAGAIN after %zu bytes",
                  tlswritten_to...
```

[↑ Back to docs](rustls_c_docs.md)

### `again`

```
  /* If a previous send blocked, we already added its plain bytes
   * to rustsls and must not do that again. Flush the TLS bytes and,
   * if success...
```

[↑ Back to docs](rustls_c_docs.md)

### `alert`

```
  else if(nread == 0) {
    /* We got the close notify alert and are done. */
    *done = TRUE;
```

[↑ Back to docs](rustls_c_docs.md)

### `allowed`

```

    /* check allowed time left */
    timeout_ms = Curl_timeleft(data, NULL, TRUE);
```

[↑ Back to docs](rustls_c_docs.md)

### `alpn`

```
  config_builder = rustls_client_config_builder_new();
  if(connssl->alpn) {
    struct alpn_proto_buf proto;
```

[↑ Back to docs](rustls_c_docs.md)

### `alpn_proto_buf`

```
  if(connssl->alpn) {
    struct alpn_proto_buf proto;
    rustls_slice_bytes alpn[ALPN_ENTRIES_MAX];
```

[↑ Back to docs](rustls_c_docs.md)

### `already`

```

  /* If a previous send blocked, we already added its plain bytes
   * to rustsls and must not do that again. Flush the TLS bytes and,
```

[↑ Back to docs](rustls_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rustls_c_docs.md)

### `always`

```
    else if(rresult != RUSTLS_RESULT_OK) {
      /* n always equals 0 in this case, do not need to check it */
      char errorbuf[255];
```

[↑ Back to docs](rustls_c_docs.md)

### `and`

```
 * Copyright (C) Jacob Hoffman-Andrews,
 * <github@hoffman-andrews.com>
 * Copyright (C) kpcyrd, <kpcyrd@archlinux.org>
```

[↑ Back to docs](rustls_c_docs.md)

### `andrews`

```
 * Copyright (C) Jacob Hoffman-Andrews,
 * <github@hoffman-andrews.com>
 * Copyright (C) kpcyrd, <kpcyrd@archlinux.org>
```

[↑ Back to docs](rustls_c_docs.md)

### `any`

```
 *  - Read a chunk of bytes from the socket into rustls' TLS input buffer.
 *  - Tell rustls to process any new packets.
 *  - Read out as many plaint...
```

[↑ Back to docs](rustls_c_docs.md)

### `anything`

```
 * it is okay to call this function with plainbuf == NULL and plainlen == 0.
 * In that case, it will not read anything into rustls' plaintext input b...
```

[↑ Back to docs](rustls_c_docs.md)

### `archlinux`

```
 * <github@hoffman-andrews.com>
 * Copyright (C) kpcyrd, <kpcyrd@archlinux.org>
 *
```

[↑ Back to docs](rustls_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rustls_c_docs.md)

### `associate_connection`

```
  NULL,                            /* sha256sum */
  NULL,                            /* associate_connection */
  NULL,                            /*...
```

[↑ Back to docs](rustls_c_docs.md)

### `attempt`

```
      /* rustls claims it is no longer handshaking *before* it has
       * send its FINISHED message off. We attempt to let it write
       * one mor...
```

[↑ Back to docs](rustls_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rustls_c_docs.md)


## B

### `BIT`

```
  size_t plain_out_buffered;
  BIT(data_in_pending);
  BIT(sent_shutdown);
```

[↑ Back to docs](rustls_c_docs.md)

### `Break`

```
      /* n == 0 indicates clean EOF, but we may have read some other
         plaintext bytes before we reached this. Break out of the loop
         s...
```

[↑ Back to docs](rustls_c_docs.md)

### `backend`

```

struct rustls_ssl_backend_data
{
```

[↑ Back to docs](rustls_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](rustls_c_docs.md)

### `because`

```

  /* We should never fall through the loop. We should return either because
     the handshake is done or because we cannot read/write without blocki...
```

[↑ Back to docs](rustls_c_docs.md)

### `been`

```
    if(CURLE_AGAIN == *err) {
      /* The TLS bytes may have been partially written, but we fail the
       * complete send() and remember how much w...
```

[↑ Back to docs](rustls_c_docs.md)

### `before`

```
      /* n == 0 indicates clean EOF, but we may have read some other
         plaintext bytes before we reached this. Break out of the loop
         s...
```

[↑ Back to docs](rustls_c_docs.md)

### `best`

```

/* For a given rustls_result error code, return the best-matching CURLcode. */
static CURLcode map_error(rustls_result r)
```

[↑ Back to docs](rustls_c_docs.md)

### `blen`

```
  const unsigned char *buf = plainbuf;
  size_t blen = plainlen;
  ssize_t nwritten = 0;
```

[↑ Back to docs](rustls_c_docs.md)

### `blob`

```
  struct rustls_server_cert_verifier *server_cert_verifier = NULL;
  const struct curl_blob *ca_info_blob = conn_config->ca_info_blob;
  const char * ...
```

[↑ Back to docs](rustls_c_docs.md)

### `block`

```

  /* If a previous send blocked, we already added its plain bytes
   * to rustsls and must not do that again. Flush the TLS bytes and,
```

[↑ Back to docs](rustls_c_docs.md)

### `blocked`

```

  /* If a previous send blocked, we already added its plain bytes
   * to rustsls and must not do that again. Flush the TLS bytes and,
```

[↑ Back to docs](rustls_c_docs.md)

### `blocking`

```
 *
 * If `blocking` is true, this function will block until the handshake is
 * complete. Otherwise it will return as soon as I/O would block.
```

[↑ Back to docs](rustls_c_docs.md)

### `bool`

```

static bool
cr_data_pending(struct Curl_cfilter *cf, const struct Curl_easy *data)
```

[↑ Back to docs](rustls_c_docs.md)

### `break`

```
        }
        break;
      }
```

[↑ Back to docs](rustls_c_docs.md)

### `buf`

```
  struct rustls_connection *conn;
  size_t plain_out_buffered;
  BIT(data_in_pending);
```

[↑ Back to docs](rustls_c_docs.md)

### `buffer`

```
  struct rustls_connection *conn;
  size_t plain_out_buffered;
  BIT(data_in_pending);
```

[↑ Back to docs](rustls_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rustls_c_docs.md)

### `bytes`

```
  struct io_ctx io_ctx;
  size_t tls_bytes_read = 0;
  rustls_io_result io_error;
```

[↑ Back to docs](rustls_c_docs.md)


## C

### `CAfile`

```
    /* CURLOPT_CAINFO_BLOB overrides CURLOPT_CAINFO */
    (ca_info_blob ? NULL : conn_config->CAfile);
  const bool verifypeer = conn_config->verifyp...
```

[↑ Back to docs](rustls_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rustls_c_docs.md)

### `CURLE_AGAIN`

```
    nread = 0;
    if(CURLE_AGAIN == result)
      ret = EAGAIN;
```

[↑ Back to docs](rustls_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
    case RUSTLS_RESULT_NULL_PARAMETER:
      return CURLE_BAD_FUNCTION_ARGUMENT;
    default:
```

[↑ Back to docs](rustls_c_docs.md)

### `CURLE_COULDNT_CONNECT`

```
    failf(data, "rustls_client_connection_new: %.*s", (int)errorlen, errorbuf);
    return CURLE_COULDNT_CONNECT;
  }
```

[↑ Back to docs](rustls_c_docs.md)

### `CURLE_OK`

```
    case RUSTLS_RESULT_OK:
      return CURLE_OK;
    case RUSTLS_RESULT_NULL_PARAMETER:
```

[↑ Back to docs](rustls_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
      failf(data, "rustls: operation timed out before socket check");
      return CURLE_OPERATION_TIMEDOUT;
    }
```

[↑ Back to docs](rustls_c_docs.md)

### `CURLE_PEER_FAILED_VERIFICATION`

```
  if(rustls_result_is_cert_error(r)) {
    return CURLE_PEER_FAILED_VERIFICATION;
  }
```

[↑ Back to docs](rustls_c_docs.md)

### `CURLE_RECV_ERROR`

```
    default:
      return CURLE_RECV_ERROR;
  }
```

[↑ Back to docs](rustls_c_docs.md)

### `CURLE_SEND_ERROR`

```
            Curl_strerror(io_error, buffer, sizeof(buffer)));
      return CURLE_SEND_ERROR;
    }
```

[↑ Back to docs](rustls_c_docs.md)

### `CURLE_SSL_CACERT_BADFILE`

```
          rustls_client_config_builder_build(config_builder));
        return CURLE_SSL_CACERT_BADFILE;
      }
```

[↑ Back to docs](rustls_c_docs.md)

### `CURLE_SSL_CONNECT_ERROR`

```
      failf(data, "select/poll on SSL socket, errno: %d", SOCKERRNO);
      return CURLE_SSL_CONNECT_ERROR;
    }
```

[↑ Back to docs](rustls_c_docs.md)

### `CURLE_WRITE_ERROR`

```
      failf(data, "rustls_connection_write: %.*s", (int)errorlen, errorbuf);
      *err = CURLE_WRITE_ERROR;
      return -1;
```

[↑ Back to docs](rustls_c_docs.md)

### `CURLINFO`

```
cr_get_internals(struct ssl_connect_data *connssl,
                 CURLINFO info UNUSED_PARAM)
{
```

[↑ Back to docs](rustls_c_docs.md)

### `CURLOPT_CAINFO`

```
  const char * const ssl_cafile =
    /* CURLOPT_CAINFO_BLOB overrides CURLOPT_CAINFO */
    (ca_info_blob ? NULL : conn_config->CAfile);
```

[↑ Back to docs](rustls_c_docs.md)

### `CURLOPT_CAINFO_BLOB`

```
  const char * const ssl_cafile =
    /* CURLOPT_CAINFO_BLOB overrides CURLOPT_CAINFO */
    (ca_info_blob ? NULL : conn_config->CAfile);
```

[↑ Back to docs](rustls_c_docs.md)

### `CURLSSLBACKEND_RUSTLS`

```
const struct Curl_ssl Curl_ssl_rustls = {
  { CURLSSLBACKEND_RUSTLS, "rustls" },
  SSLSUPP_CAINFO_BLOB |            /* supports */
```

[↑ Back to docs](rustls_c_docs.md)

### `CURL_FORMAT_TIMEDIFF_T`

```
      failf(data, "rustls connection timeout after %"
        CURL_FORMAT_TIMEDIFF_T " ms", socket_check_timeout);
      return CURLE_OPERATION_TIMEDO...
```

[↑ Back to docs](rustls_c_docs.md)

### `CURL_SOCKET_BAD`

```
    DEBUGASSERT(wants_read || wants_write);
    writefd = wants_write?sockfd:CURL_SOCKET_BAD;
    readfd = wants_read?sockfd:CURL_SOCKET_BAD;
```

[↑ Back to docs](rustls_c_docs.md)

### `CURL_SSL_IO_NEED_NONE`

```
    */
    connssl->io_need = CURL_SSL_IO_NEED_NONE;
    if(!rustls_connection_is_handshaking(rconn)) {
```

[↑ Back to docs](rustls_c_docs.md)

### `CURL_SSL_IO_NEED_RECV`

```
      if(wants_read)
        connssl->io_need |= CURL_SSL_IO_NEED_RECV;
      return CURLE_OK;
```

[↑ Back to docs](rustls_c_docs.md)

### `CURL_SSL_IO_NEED_SEND`

```
      if(tmperr == CURLE_AGAIN) {
        connssl->io_need = CURL_SSL_IO_NEED_SEND;
        return CURLE_OK;
```

[↑ Back to docs](rustls_c_docs.md)

### `CURL_TRC_CF`

```
  *out_n = (uintptr_t)nread;
  CURL_TRC_CF(io_ctx->data, io_ctx->cf, "cf->next recv(len=%zu) -> %zd, %d",
              len, nread, result);
```

[↑ Back to docs](rustls_c_docs.md)

### `CURLcode`

```

/* For a given rustls_result error code, return the best-matching CURLcode. */
static CURLcode map_error(rustls_result r)
```

[↑ Back to docs](rustls_c_docs.md)

### `Connection`

```
    /*
    * Connection has been established according to rustls. Set send/recv
    * handlers, and update the state machine.
```

[↑ Back to docs](rustls_c_docs.md)

### `Copy`

```
 *
 * Copyright (C) Jacob Hoffman-Andrews,
 * <github@hoffman-andrews.com>
```

[↑ Back to docs](rustls_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Jacob Hoffman-Andrews,
 * <github@hoffman-andrews.com>
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_alpn_set_negotiated`

```
  rustls_connection_get_alpn_protocol(rconn, &protocol, &len);
  Curl_alpn_set_negotiated(cf, data, protocol, len);
}
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_alpn_to_proto_str`

```
                                                    connssl->alpn->count);
    Curl_alpn_to_proto_str(&proto, connssl->alpn);
    infof(data, VTLS_INF...
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_cfilter`

```
static bool
cr_data_pending(struct Curl_cfilter *cf, const struct Curl_easy *data)
{
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_conn_cf_get_socket`

```
  struct ssl_connect_data *const connssl = cf->ctx;
  curl_socket_t sockfd = Curl_conn_cf_get_socket(cf, data);
  struct rustls_ssl_backend_data *cons...
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_conn_cf_recv`

```
  int ret = 0;
  ssize_t nread = Curl_conn_cf_recv(io_ctx->cf->next, io_ctx->data,
                                    (char *)buf, len, &result);
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_conn_cf_send`

```
  int ret = 0;
  ssize_t nwritten = Curl_conn_cf_send(io_ctx->cf->next, io_ctx->data,
                                       (const char *)buf, len, &...
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_easy`

```
static bool
cr_data_pending(struct Curl_cfilter *cf, const struct Curl_easy *data)
{
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_inet_pton`

```
  struct in6_addr in6;
  if(Curl_inet_pton(AF_INET6, hostname, &in6) > 0) {
    return true;
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_none_cert_status_request`

```
  Curl_none_random,                /* random */
  Curl_none_cert_status_request,   /* cert_status_request */
  cr_connect_blocking,             /* con...
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_none_check_cxn`

```
  cr_version,                      /* version */
  Curl_none_check_cxn,             /* check_cxn */
  cr_shutdown,                     /* shutdown */
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_none_cleanup`

```
  Curl_none_init,                  /* init */
  Curl_none_cleanup,               /* cleanup */
  cr_version,                      /* version */
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_none_close_all`

```
  cr_close,                        /* close_one */
  Curl_none_close_all,             /* close_all */
  Curl_none_set_engine,            /* set_engine...
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_none_engines_list`

```
  Curl_none_set_engine_default,    /* set_engine_default */
  Curl_none_engines_list,          /* engines_list */
  Curl_none_false_start,           /...
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_none_false_start`

```
  Curl_none_engines_list,          /* engines_list */
  Curl_none_false_start,           /* false_start */
  NULL,                            /* sha25...
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_none_init`

```

  Curl_none_init,                  /* init */
  Curl_none_cleanup,               /* cleanup */
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_none_random`

```
  cr_data_pending,                 /* data_pending */
  Curl_none_random,                /* random */
  Curl_none_cert_status_request,   /* cert_statu...
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_none_set_engine`

```
  Curl_none_close_all,             /* close_all */
  Curl_none_set_engine,            /* set_engine */
  Curl_none_set_engine_default,    /* set_engin...
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_none_set_engine_default`

```
  Curl_none_set_engine,            /* set_engine */
  Curl_none_set_engine_default,    /* set_engine_default */
  Curl_none_engines_list,          /* ...
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_socket_check`

```

    what = Curl_socket_check(readfd, CURL_SOCKET_BAD, writefd,
                             socket_check_timeout);
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_ssl`

```
  struct ssl_connect_data *connssl = cf->ctx;
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  struct rustls_connectio...
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_ssl_adjust_pollset`

```
  cr_connect_nonblocking,          /* connect_nonblocking */
  Curl_ssl_adjust_pollset,         /* adjust_pollset */
  cr_get_internals,              ...
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_ssl_cf_get_primary_config`

```
  struct ssl_connect_data *connssl = cf->ctx;
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  struct rustls_connectio...
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_ssl_rustls`

```

const struct Curl_ssl Curl_ssl_rustls = {
  { CURLSSLBACKEND_RUSTLS, "rustls" },
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_strerror`

```
    failf(data, "reading from socket: %s",
          Curl_strerror(io_error, buffer, sizeof(buffer)));
    *err = CURLE_RECV_ERROR;
```

[↑ Back to docs](rustls_c_docs.md)

### `Curl_timeleft`

```
    /* check allowed time left */
    timeout_ms = Curl_timeleft(data, NULL, TRUE);

```

[↑ Back to docs](rustls_c_docs.md)

### `ca_info_blob`

```
  struct rustls_server_cert_verifier *server_cert_verifier = NULL;
  const struct curl_blob *ca_info_blob = conn_config->ca_info_blob;
  const char * ...
```

[↑ Back to docs](rustls_c_docs.md)

### `call`

```
 *
 * it is okay to call this function with plainbuf == NULL and plainlen == 0. In
 * that case, it will copy bytes from the socket into rustls' TLS i...
```

[↑ Back to docs](rustls_c_docs.md)

### `callback`

```

/* A server certificate verify callback for rustls that always returns
   RUSTLS_RESULT_OK, or in other words disable certificate verification. */
```

[↑ Back to docs](rustls_c_docs.md)

### `can`

```
         plaintext bytes before we reached this. Break out of the loop
         so we can figure out whether to return success or EOF. */
      eof = ...
```

[↑ Back to docs](rustls_c_docs.md)

### `cannot`

```
  /* We should never fall through the loop. We should return either because
     the handshake is done or because we cannot read/write without blockin...
```

[↑ Back to docs](rustls_c_docs.md)

### `case`

```
  switch(r) {
    case RUSTLS_RESULT_OK:
      return CURLE_OK;
```

[↑ Back to docs](rustls_c_docs.md)

### `cert_status_request`

```
  Curl_none_random,                /* random */
  Curl_none_cert_status_request,   /* cert_status_request */
  cr_connect_blocking,             /* con...
```

[↑ Back to docs](rustls_c_docs.md)

### `certificate`

```

/* A server certificate verify callback for rustls that always returns
   RUSTLS_RESULT_OK, or in other words disable certificate verification. */
```

[↑ Back to docs](rustls_c_docs.md)

### `certificates`

```
      if(result != RUSTLS_RESULT_OK) {
        failf(data, "rustls: failed to parse trusted certificates from blob");
        rustls_root_cert_store_b...
```

[↑ Back to docs](rustls_c_docs.md)

### `cf_recv`

```
  int ret = 0;
  ssize_t nread = Curl_conn_cf_recv(io_ctx->cf->next, io_ctx->data,
                                    (char *)buf, len, &result);
```

[↑ Back to docs](rustls_c_docs.md)

### `cf_send`

```
  int ret = 0;
  ssize_t nwritten = Curl_conn_cf_send(io_ctx->cf->next, io_ctx->data,
                                       (const char *)buf, len, &...
```

[↑ Back to docs](rustls_c_docs.md)

### `char`

```
  ssize_t nread = Curl_conn_cf_recv(io_ctx->cf->next, io_ctx->data,
                                    (char *)buf, len, &result);
  if(nread < 0) {
```

[↑ Back to docs](rustls_c_docs.md)

### `check`

```
    else if(rresult != RUSTLS_RESULT_OK) {
      /* n always equals 0 in this case, do not need to check it */
      char errorbuf[255];
```

[↑ Back to docs](rustls_c_docs.md)

### `check_cxn`

```
  cr_version,                      /* version */
  Curl_none_check_cxn,             /* check_cxn */
  cr_shutdown,                     /* shutdown */
```

[↑ Back to docs](rustls_c_docs.md)

### `chunk`

```
 * On each run:
 *  - Read a chunk of bytes from the socket into rustls' TLS input buffer.
 *  - Tell rustls to process any new packets.
```

[↑ Back to docs](rustls_c_docs.md)

### `claims`

```
      infof(data, "Done handshaking");
      /* rustls claims it is no longer handshaking *before* it has
       * send its FINISHED message off. We a...
```

[↑ Back to docs](rustls_c_docs.md)

### `clean`

```
    else if(n == 0) {
      /* n == 0 indicates clean EOF, but we may have read some other
         plaintext bytes before we reached this. Break out ...
```

[↑ Back to docs](rustls_c_docs.md)

### `cleanup`

```
  Curl_none_init,                  /* init */
  Curl_none_cleanup,               /* cleanup */
  cr_version,                      /* version */
```

[↑ Back to docs](rustls_c_docs.md)

### `close`

```
  else if(nread == 0)
    connssl->peer_closed = TRUE;
  *out_n = (uintptr_t)nread;
```

[↑ Back to docs](rustls_c_docs.md)

### `close_all`

```
  cr_close,                        /* close_one */
  Curl_none_close_all,             /* close_all */
  Curl_none_set_engine,            /* set_engine...
```

[↑ Back to docs](rustls_c_docs.md)

### `close_one`

```
  cr_get_internals,                /* get_internals */
  cr_close,                        /* close_one */
  Curl_none_close_all,             /* close_...
```

[↑ Back to docs](rustls_c_docs.md)

### `closed`

```
  else if(nread == 0)
    connssl->peer_closed = TRUE;
  *out_n = (uintptr_t)nread;
```

[↑ Back to docs](rustls_c_docs.md)

### `closing`

```
      failf(data, "rustls: peer closed TCP connection "
        "without first closing TLS connection");
      *err = CURLE_RECV_ERROR;
```

[↑ Back to docs](rustls_c_docs.md)

### `code`

```

/* For a given rustls_result error code, return the best-matching CURLcode. */
static CURLcode map_error(rustls_result r)
```

[↑ Back to docs](rustls_c_docs.md)

### `com`

```
 * Copyright (C) Jacob Hoffman-Andrews,
 * <github@hoffman-andrews.com>
 * Copyright (C) kpcyrd, <kpcyrd@archlinux.org>
```

[↑ Back to docs](rustls_c_docs.md)

### `coming`

```
  if(nread > 0) {
    /* still data coming in? */
  }
```

[↑ Back to docs](rustls_c_docs.md)

### `complete`

```
      /* The TLS bytes may have been partially written, but we fail the
       * complete send() and remember how much we already added to rustls. */
...
```

[↑ Back to docs](rustls_c_docs.md)

### `config`

```
{
  const struct rustls_client_config *config;
  struct rustls_connection *conn;
```

[↑ Back to docs](rustls_c_docs.md)

### `config_builder`

```
  struct rustls_connection *rconn = NULL;
  struct rustls_client_config_builder *config_builder = NULL;
  const struct rustls_root_cert_store *roots =...
```

[↑ Back to docs](rustls_c_docs.md)

### `conn`

```
#include "multiif.h"
#include "connect.h" /* for the connect timeout */

```

[↑ Back to docs](rustls_c_docs.md)

### `conn_config`

```
  struct ssl_connect_data *connssl = cf->ctx;
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  struct rustls_connectio...
```

[↑ Back to docs](rustls_c_docs.md)

### `connect`

```
#include "multiif.h"
#include "connect.h" /* for the connect timeout */

```

[↑ Back to docs](rustls_c_docs.md)

### `connect_nonblocking`

```
static CURLcode
cr_connect_nonblocking(struct Curl_cfilter *cf,
                       struct Curl_easy *data, bool *done)
```

[↑ Back to docs](rustls_c_docs.md)

### `connecting_state`

```

    connssl->connecting_state = ssl_connect_2;
    wants_read = rustls_connection_wants_read(rconn);
```

[↑ Back to docs](rustls_c_docs.md)

### `connection`

```
  const struct rustls_client_config *config;
  struct rustls_connection *conn;
  size_t plain_out_buffered;
```

[↑ Back to docs](rustls_c_docs.md)

### `connections`

```
    /* rustls does not support IP addresses (as of 0.19.0), and will reject
     * connections created with an IP address, even when certificate
     ...
```

[↑ Back to docs](rustls_c_docs.md)

### `connssl`

```
  struct io_ctx *io_ctx = userdata;
  struct ssl_connect_data *const connssl = io_ctx->cf->ctx;
  CURLcode result;
```

[↑ Back to docs](rustls_c_docs.md)

### `const`

```
{
  const struct rustls_client_config *config;
  struct rustls_connection *conn;
```

[↑ Back to docs](rustls_c_docs.md)

### `consume`

```
 * that case, it will copy bytes from the socket into rustls' TLS input
 * buffer, and process packets, but will not consume bytes from rustls'
 * pla...
```

[↑ Back to docs](rustls_c_docs.md)

### `continue`

```
    if(timeout_ms < 0) {
      /* no need to continue if time already is up */
      failf(data, "rustls: operation timed out before socket check");
```

[↑ Back to docs](rustls_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](rustls_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rustls_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rustls_c_docs.md)

### `count`

```

    for(i = 0; i < connssl->alpn->count; ++i) {
      alpn[i].data = (const uint8_t *)connssl->alpn->entries[i];
```

[↑ Back to docs](rustls_c_docs.md)

### `cr_close`

```
static void
cr_close(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](rustls_c_docs.md)

### `cr_connect_blocking`

```
static CURLcode
cr_connect_blocking(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](rustls_c_docs.md)

### `cr_connect_common`

```
static CURLcode
cr_connect_common(struct Curl_cfilter *cf,
                  struct Curl_easy *data,
```

[↑ Back to docs](rustls_c_docs.md)

### `cr_connect_nonblocking`

```
static CURLcode
cr_connect_nonblocking(struct Curl_cfilter *cf,
                       struct Curl_easy *data, bool *done)
```

[↑ Back to docs](rustls_c_docs.md)

### `cr_data_pending`

```
static bool
cr_data_pending(struct Curl_cfilter *cf, const struct Curl_easy *data)
{
```

[↑ Back to docs](rustls_c_docs.md)

### `cr_flush_out`

```

static CURLcode cr_flush_out(struct Curl_cfilter *cf, struct Curl_easy *data,
                             struct rustls_connection *rconn)
```

[↑ Back to docs](rustls_c_docs.md)

### `cr_get_internals`

```
static void *
cr_get_internals(struct ssl_connect_data *connssl,
                 CURLINFO info UNUSED_PARAM)
```

[↑ Back to docs](rustls_c_docs.md)

### `cr_hostname_is_ip`

```
static bool
cr_hostname_is_ip(const char *hostname)
{
```

[↑ Back to docs](rustls_c_docs.md)

### `cr_init_backend`

```
static CURLcode
cr_init_backend(struct Curl_cfilter *cf, struct Curl_easy *data,
                struct rustls_ssl_backend_data *const backend)
```

[↑ Back to docs](rustls_c_docs.md)

### `cr_recv`

```
static ssize_t
cr_recv(struct Curl_cfilter *cf, struct Curl_easy *data,
            char *plainbuf, size_t plainlen, CURLcode *err)
```

[↑ Back to docs](rustls_c_docs.md)

### `cr_send`

```
static ssize_t
cr_send(struct Curl_cfilter *cf, struct Curl_easy *data,
        const void *plainbuf, size_t plainlen, CURLcode *err)
```

[↑ Back to docs](rustls_c_docs.md)

### `cr_set_negotiated_alpn`

```
static void
cr_set_negotiated_alpn(struct Curl_cfilter *cf, struct Curl_easy *data,
  const struct rustls_connection *rconn)
```

[↑ Back to docs](rustls_c_docs.md)

### `cr_shutdown`

```
static CURLcode
cr_shutdown(struct Curl_cfilter *cf,
            struct Curl_easy *data,
```

[↑ Back to docs](rustls_c_docs.md)

### `cr_verify_none`

```
static uint32_t
cr_verify_none(void *userdata UNUSED_PARAM,
               const rustls_verify_server_cert_params *params UNUSED_PARAM)
```

[↑ Back to docs](rustls_c_docs.md)

### `cr_version`

```

static size_t cr_version(char *buffer, size_t size)
{
```

[↑ Back to docs](rustls_c_docs.md)

### `created`

```
    /* rustls does not support IP addresses (as of 0.19.0), and will reject
     * connections created with an IP address, even when certificate
     ...
```

[↑ Back to docs](rustls_c_docs.md)

### `ctx`

```
{
  struct ssl_connect_data *ctx = cf->ctx;
  struct rustls_ssl_backend_data *backend;
```

[↑ Back to docs](rustls_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rustls_c_docs.md)

### `curl_blob`

```
  struct rustls_server_cert_verifier *server_cert_verifier = NULL;
  const struct curl_blob *ca_info_blob = conn_config->ca_info_blob;
  const char * ...
```

[↑ Back to docs](rustls_c_docs.md)

### `curl_printf`

```

#include "curl_printf.h"

```

[↑ Back to docs](rustls_c_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](rustls_c_docs.md)

### `curl_socket_t`

```
  struct ssl_connect_data *const connssl = cf->ctx;
  curl_socket_t sockfd = Curl_conn_cf_get_socket(cf, data);
  struct rustls_ssl_backend_data *cons...
```

[↑ Back to docs](rustls_c_docs.md)

### `current`

```
   * to rustsls and must not do that again. Flush the TLS bytes and,
   * if successful, deduct the previous plain bytes from the current
   * send. *...
```

[↑ Back to docs](rustls_c_docs.md)


## D

### `DEBUGASSERT`

```
  (void)data;
  DEBUGASSERT(ctx && ctx->backend);
  backend = (struct rustls_ssl_backend_data *)ctx->backend;
```

[↑ Back to docs](rustls_c_docs.md)

### `Done`

```
    if(!rustls_connection_is_handshaking(rconn)) {
      infof(data, "Done handshaking");
      /* rustls claims it is no longer handshaking *before* ...
```

[↑ Back to docs](rustls_c_docs.md)

### `data`

```
#include "inet_pton.h"
#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](rustls_c_docs.md)

### `data_in_pending`

```
  size_t plain_out_buffered;
  BIT(data_in_pending);
  BIT(sent_shutdown);
```

[↑ Back to docs](rustls_c_docs.md)

### `data_pending`

```
static bool
cr_data_pending(struct Curl_cfilter *cf, const struct Curl_easy *data)
{
```

[↑ Back to docs](rustls_c_docs.md)

### `decrypted`

```
  NULL,                            /* disassociate_connection */
  cr_recv,                         /* recv decrypted data */
  cr_send,              ...
```

[↑ Back to docs](rustls_c_docs.md)

### `deduct`

```
   * to rustsls and must not do that again. Flush the TLS bytes and,
   * if successful, deduct the previous plain bytes from the current
   * send. *...
```

[↑ Back to docs](rustls_c_docs.md)

### `default`

```
      return CURLE_BAD_FUNCTION_ARGUMENT;
    default:
      return CURLE_RECV_ERROR;
```

[↑ Back to docs](rustls_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rustls_c_docs.md)

### `disable`

```
/* A server certificate verify callback for rustls that always returns
   RUSTLS_RESULT_OK, or in other words disable certificate verification. */
sta...
```

[↑ Back to docs](rustls_c_docs.md)

### `disabled`

```
    if(ca_info_blob) {
      /* Enable strict parsing only if verification is not disabled. */
      result = rustls_root_cert_store_builder_add_pem(r...
```

[↑ Back to docs](rustls_c_docs.md)

### `disassociate_connection`

```
  NULL,                            /* associate_connection */
  NULL,                            /* disassociate_connection */
  cr_recv,             ...
```

[↑ Back to docs](rustls_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rustls_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](rustls_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rustls_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rustls_c_docs.md)

### `does`

```
      config_builder, cr_verify_none);
    /* rustls does not support IP addresses (as of 0.19.0), and will reject
     * connections created with an ...
```

[↑ Back to docs](rustls_c_docs.md)

### `done`

```
 *
 * For the non-blocking I/O case, this function will set `*done` to true
 * once the handshake is complete. This function never reads the value of
```

[↑ Back to docs](rustls_c_docs.md)

### `drain`

```
 *  - Copy `plainlen` bytes into rustls' plaintext input buffer (if > 0).
 *  - Fully drain rustls' plaintext output buffer into the socket until
 *  ...
```

[↑ Back to docs](rustls_c_docs.md)


## E

### `EAGAIN`

```
    if(CURLE_AGAIN == result)
      ret = EAGAIN;
    else
```

[↑ Back to docs](rustls_c_docs.md)

### `EINVAL`

```
    else
      ret = EINVAL;
  }
```

[↑ Back to docs](rustls_c_docs.md)

### `EOF`

```
 *  - Read out as many plaintext bytes from rustls as possible, until hitting
 *    error, EOF, or EAGAIN/EWOULDBLOCK, or plainbuf/plainlen is filled ...
```

[↑ Back to docs](rustls_c_docs.md)

### `EWOULDBLOCK`

```
                                        &tls_bytes_read);
  if(io_error == EAGAIN || io_error == EWOULDBLOCK) {
    *err = CURLE_AGAIN;
```

[↑ Back to docs](rustls_c_docs.md)

### `Enable`

```
    if(ca_info_blob) {
      /* Enable strict parsing only if verification is not disabled. */
      result = rustls_root_cert_store_builder_add_pem(r...
```

[↑ Back to docs](rustls_c_docs.md)

### `each`

```
/*
 * On each run:
 *  - Read a chunk of bytes from the socket into rustls' TLS input buffer.
```

[↑ Back to docs](rustls_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](rustls_c_docs.md)

### `else`

```
      ret = EAGAIN;
    else
      ret = EINVAL;
```

[↑ Back to docs](rustls_c_docs.md)

### `encrypt`

```
  cr_recv,                         /* recv decrypted data */
  cr_send,                         /* send data to encrypt */
};
```

[↑ Back to docs](rustls_c_docs.md)

### `endif`

```
  }
#endif /* USE_IPV6 */
  if(Curl_inet_pton(AF_INET, hostname, &in) > 0) {
```

[↑ Back to docs](rustls_c_docs.md)

### `engines_list`

```
  Curl_none_set_engine_default,    /* set_engine_default */
  Curl_none_engines_list,          /* engines_list */
  Curl_none_false_start,           /...
```

[↑ Back to docs](rustls_c_docs.md)

### `entries`

```
    for(i = 0; i < connssl->alpn->count; ++i) {
      alpn[i].data = (const uint8_t *)connssl->alpn->entries[i];
      alpn[i].len = strlen(connssl->a...
```

[↑ Back to docs](rustls_c_docs.md)

### `eof`

```
    failf(data, "reading from socket: %s",
          Curl_strerror(io_error, buffer, sizeof(buffer)));
    *err = CURLE_RECV_ERROR;
```

[↑ Back to docs](rustls_c_docs.md)

### `equals`

```
    else if(rresult != RUSTLS_RESULT_OK) {
      /* n always equals 0 in this case, do not need to check it */
      char errorbuf[255];
```

[↑ Back to docs](rustls_c_docs.md)

### `err`

```

#include <errno.h>
#include <rustls.h>
```

[↑ Back to docs](rustls_c_docs.md)

### `errno`

```

#include <errno.h>
#include <rustls.h>
```

[↑ Back to docs](rustls_c_docs.md)

### `error`

```
#include "select.h"
#include "strerror.h"
#include "multiif.h"
```

[↑ Back to docs](rustls_c_docs.md)

### `errorbuf`

```
  if(rresult != RUSTLS_RESULT_OK) {
    char errorbuf[255];
    size_t errorlen;
```

[↑ Back to docs](rustls_c_docs.md)

### `errorlen`

```
    char errorbuf[255];
    size_t errorlen;
    rustls_error(rresult, errorbuf, sizeof(errorbuf), &errorlen);
```

[↑ Back to docs](rustls_c_docs.md)

### `established`

```

/* Given an established network connection, do a TLS handshake.
 *
```

[↑ Back to docs](rustls_c_docs.md)

### `even`

```
    /* rustls does not support IP addresses (as of 0.19.0), and will reject
     * connections created with an IP address, even when certificate
     ...
```

[↑ Back to docs](rustls_c_docs.md)

### `example`

```
      rustls_client_config_builder_set_enable_sni(config_builder, false);
      hostname = "example.invalid";
    }
```

[↑ Back to docs](rustls_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](rustls_c_docs.md)


## F

### `FALSE`

```
  ssize_t nread;
  bool eof = FALSE;

```

[↑ Back to docs](rustls_c_docs.md)

### `FINISHED`

```
      /* rustls claims it is no longer handshaking *before* it has
       * send its FINISHED message off. We attempt to let it write
       * one mor...
```

[↑ Back to docs](rustls_c_docs.md)

### `Flush`

```
  /* If a previous send blocked, we already added its plain bytes
   * to rustsls and must not do that again. Flush the TLS bytes and,
   * if success...
```

[↑ Back to docs](rustls_c_docs.md)

### `For`

```

/* For a given rustls_result error code, return the best-matching CURLcode. */
static CURLcode map_error(rustls_result r)
```

[↑ Back to docs](rustls_c_docs.md)

### `Fully`

```
 *  - Copy `plainlen` bytes into rustls' plaintext input buffer (if > 0).
 *  - Fully drain rustls' plaintext output buffer into the socket until
 *  ...
```

[↑ Back to docs](rustls_c_docs.md)

### `fail`

```
    char buffer[STRERROR_LEN];
    failf(data, "reading from socket: %s",
          Curl_strerror(io_error, buffer, sizeof(buffer)));
```

[↑ Back to docs](rustls_c_docs.md)

### `failed`

```
      if(result != RUSTLS_RESULT_OK) {
        failf(data, "rustls: failed to parse trusted certificates from blob");
        rustls_root_cert_store_b...
```

[↑ Back to docs](rustls_c_docs.md)

### `failf`

```
    char buffer[STRERROR_LEN];
    failf(data, "reading from socket: %s",
          Curl_strerror(io_error, buffer, sizeof(buffer)));
```

[↑ Back to docs](rustls_c_docs.md)

### `fall`

```
        CURL_TRC_CF(data, cf, "writing would block");
        /* fall through */
      }
```

[↑ Back to docs](rustls_c_docs.md)

### `false`

```
  }
  return false;
}
```

[↑ Back to docs](rustls_c_docs.md)

### `false_start`

```
  Curl_none_engines_list,          /* engines_list */
  Curl_none_false_start,           /* false_start */
  NULL,                            /* sha25...
```

[↑ Back to docs](rustls_c_docs.md)

### `fatal`

```
    if(what < 0) {
      /* fatal error */
      failf(data, "select/poll on SSL socket, errno: %d", SOCKERRNO);
```

[↑ Back to docs](rustls_c_docs.md)

### `figure`

```
         plaintext bytes before we reached this. Break out of the loop
         so we can figure out whether to return success or EOF. */
      eof = ...
```

[↑ Back to docs](rustls_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rustls_c_docs.md)

### `filled`

```
 *  - Read out as many plaintext bytes from rustls as possible, until hitting
 *    error, EOF, or EAGAIN/EWOULDBLOCK, or plainbuf/plainlen is filled ...
```

[↑ Back to docs](rustls_c_docs.md)

### `first`

```
      failf(data, "rustls: peer closed TCP connection "
        "without first closing TLS connection");
      *err = CURLE_RECV_ERROR;
```

[↑ Back to docs](rustls_c_docs.md)

### `flushing`

```
    *err = cr_flush_out(cf, data, rconn);
    CURL_TRC_CF(data, cf, "cf_send: flushing %zu previously added bytes -> %d",
                backend->pla...
```

[↑ Back to docs](rustls_c_docs.md)

### `for`

```
#include "multiif.h"
#include "connect.h" /* for the connect timeout */

```

[↑ Back to docs](rustls_c_docs.md)

### `from`

```
    char buffer[STRERROR_LEN];
    failf(data, "reading from socket: %s",
          Curl_strerror(io_error, buffer, sizeof(buffer)));
```

[↑ Back to docs](rustls_c_docs.md)

### `function`

```
 *
 * it is okay to call this function with plainbuf == NULL and plainlen == 0. In
 * that case, it will copy bytes from the socket into rustls' TLS i...
```

[↑ Back to docs](rustls_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](rustls_c_docs.md)


## G

### `Given`

```

/* Given an established network connection, do a TLS handshake.
 *
```

[↑ Back to docs](rustls_c_docs.md)

### `get`

```
 *  - Fully drain rustls' plaintext output buffer into the socket until
 *    we get either an error or EAGAIN/EWOULDBLOCK.
 *
```

[↑ Back to docs](rustls_c_docs.md)

### `get_internals`

```
static void *
cr_get_internals(struct ssl_connect_data *connssl,
                 CURLINFO info UNUSED_PARAM)
```

[↑ Back to docs](rustls_c_docs.md)

### `github`

```
 * Copyright (C) Jacob Hoffman-Andrews,
 * <github@hoffman-andrews.com>
 * Copyright (C) kpcyrd, <kpcyrd@archlinux.org>
```

[↑ Back to docs](rustls_c_docs.md)

### `given`

```

/* For a given rustls_result error code, return the best-matching CURLcode. */
static CURLcode map_error(rustls_result r)
```

[↑ Back to docs](rustls_c_docs.md)

### `got`

```
          nread = -1;
          goto out;
        }
```

[↑ Back to docs](rustls_c_docs.md)

### `goto`

```
          nread = -1;
          goto out;
        }
```

[↑ Back to docs](rustls_c_docs.md)


## H

### `Hoffman`

```
 *
 * Copyright (C) Jacob Hoffman-Andrews,
 * <github@hoffman-andrews.com>
```

[↑ Back to docs](rustls_c_docs.md)

### `handlers`

```
    * Connection has been established according to rustls. Set send/recv
    * handlers, and update the state machine.
    */
```

[↑ Back to docs](rustls_c_docs.md)

### `handshake`

```

/* Given an established network connection, do a TLS handshake.
 *
```

[↑ Back to docs](rustls_c_docs.md)

### `handshaking`

```
    connssl->io_need = CURL_SSL_IO_NEED_NONE;
    if(!rustls_connection_is_handshaking(rconn)) {
      infof(data, "Done handshaking");
```

[↑ Back to docs](rustls_c_docs.md)

### `has`

```
    /*
    * Connection has been established according to rustls. Set send/recv
    * handlers, and update the state machine.
```

[↑ Back to docs](rustls_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rustls_c_docs.md)

### `hitting`

```
 *  - Tell rustls to process any new packets.
 *  - Read out as many plaintext bytes from rustls as possible, until hitting
 *    error, EOF, or EAGAI...
```

[↑ Back to docs](rustls_c_docs.md)

### `hoffman`

```
 * Copyright (C) Jacob Hoffman-Andrews,
 * <github@hoffman-andrews.com>
 * Copyright (C) kpcyrd, <kpcyrd@archlinux.org>
```

[↑ Back to docs](rustls_c_docs.md)

### `hostname`

```
static bool
cr_hostname_is_ip(const char *hostname)
{
```

[↑ Back to docs](rustls_c_docs.md)

### `how`

```
      /* The TLS bytes may have been partially written, but we fail the
       * complete send() and remember how much we already added to rustls. */
...
```

[↑ Back to docs](rustls_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rustls_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rustls_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](rustls_c_docs.md)

### `ifdef`

```

#ifdef USE_RUSTLS

```

[↑ Back to docs](rustls_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](rustls_c_docs.md)

### `in6`

```
#ifdef USE_IPV6
  struct in6_addr in6;
  if(Curl_inet_pton(AF_INET6, hostname, &in6) > 0) {
```

[↑ Back to docs](rustls_c_docs.md)

### `in6_addr`

```
#ifdef USE_IPV6
  struct in6_addr in6;
  if(Curl_inet_pton(AF_INET6, hostname, &in6) > 0) {
```

[↑ Back to docs](rustls_c_docs.md)

### `in_addr`

```
{
  struct in_addr in;
#ifdef USE_IPV6
```

[↑ Back to docs](rustls_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](rustls_c_docs.md)

### `indicates`

```
    else if(n == 0) {
      /* n == 0 indicates clean EOF, but we may have read some other
         plaintext bytes before we reached this. Break out ...
```

[↑ Back to docs](rustls_c_docs.md)

### `inet_pton`

```

#include "inet_pton.h"
#include "urldata.h"
```

[↑ Back to docs](rustls_c_docs.md)

### `info`

```
  struct rustls_server_cert_verifier *server_cert_verifier = NULL;
  const struct curl_blob *ca_info_blob = conn_config->ca_info_blob;
  const char * ...
```

[↑ Back to docs](rustls_c_docs.md)

### `infof`

```
    Curl_alpn_to_proto_str(&proto, connssl->alpn);
    infof(data, VTLS_INFOF_ALPN_OFFER_1STR, proto.data);
  }
```

[↑ Back to docs](rustls_c_docs.md)

### `init`

```
static CURLcode
cr_init_backend(struct Curl_cfilter *cf, struct Curl_easy *data,
                struct rustls_ssl_backend_data *const backend)
```

[↑ Back to docs](rustls_c_docs.md)

### `input`

```
 * On each run:
 *  - Read a chunk of bytes from the socket into rustls' TLS input buffer.
 *  - Tell rustls to process any new packets.
```

[↑ Back to docs](rustls_c_docs.md)

### `int`

```

#include "curl_printf.h"

```

[↑ Back to docs](rustls_c_docs.md)

### `into`

```
 * On each run:
 *  - Read a chunk of bytes from the socket into rustls' TLS input buffer.
 *  - Tell rustls to process any new packets.
```

[↑ Back to docs](rustls_c_docs.md)

### `invalid`

```
      rustls_client_config_builder_set_enable_sni(config_builder, false);
      hostname = "example.invalid";
    }
```

[↑ Back to docs](rustls_c_docs.md)

### `io_ctx`

```

struct io_ctx {
  struct Curl_cfilter *cf;
```

[↑ Back to docs](rustls_c_docs.md)

### `io_error`

```
  size_t tls_bytes_read = 0;
  rustls_io_result io_error;
  rustls_result rresult = 0;
```

[↑ Back to docs](rustls_c_docs.md)

### `io_need`

```
    */
    connssl->io_need = CURL_SSL_IO_NEED_NONE;
    if(!rustls_connection_is_handshaking(rconn)) {
```

[↑ Back to docs](rustls_c_docs.md)

### `it`

```
 * Copyright (C) Jacob Hoffman-Andrews,
 * <github@hoffman-andrews.com>
 * Copyright (C) kpcyrd, <kpcyrd@archlinux.org>
```

[↑ Back to docs](rustls_c_docs.md)

### `its`

```

  /* If a previous send blocked, we already added its plain bytes
   * to rustsls and must not do that again. Flush the TLS bytes and,
```

[↑ Back to docs](rustls_c_docs.md)


## J

### `Jacob`

```
 *
 * Copyright (C) Jacob Hoffman-Andrews,
 * <github@hoffman-andrews.com>
```

[↑ Back to docs](rustls_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](rustls_c_docs.md)

### `kpcyrd`

```
 * <github@hoffman-andrews.com>
 * Copyright (C) kpcyrd, <kpcyrd@archlinux.org>
 *
```

[↑ Back to docs](rustls_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](rustls_c_docs.md)

### `left`

```

    /* check allowed time left */
    timeout_ms = Curl_timeleft(data, NULL, TRUE);
```

[↑ Back to docs](rustls_c_docs.md)

### `len`

```
static int
read_cb(void *userdata, uint8_t *buf, uintptr_t len, uintptr_t *out_n)
{
```

[↑ Back to docs](rustls_c_docs.md)

### `let`

```
      /* The TLS bytes may have been partially written, but we fail the
       * complete send() and remember how much we already added to rustls. */
...
```

[↑ Back to docs](rustls_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rustls_c_docs.md)

### `load`

```
      /* Enable strict parsing only if verification is not disabled. */
      result = rustls_root_cert_store_builder_load_roots_from_file(
        ro...
```

[↑ Back to docs](rustls_c_docs.md)

### `longer`

```
      infof(data, "Done handshaking");
      /* rustls claims it is no longer handshaking *before* it has
       * send its FINISHED message off. We a...
```

[↑ Back to docs](rustls_c_docs.md)

### `loop`

```
      /* n == 0 indicates clean EOF, but we may have read some other
         plaintext bytes before we reached this. Break out of the loop
         s...
```

[↑ Back to docs](rustls_c_docs.md)


## M

### `machine`

```
    * Connection has been established according to rustls. Set send/recv
    * handlers, and update the state machine.
    */
```

[↑ Back to docs](rustls_c_docs.md)

### `many`

```
 *  - Tell rustls to process any new packets.
 *  - Read out as many plaintext bytes from rustls as possible, until hitting
 *    error, EOF, or EAGAI...
```

[↑ Back to docs](rustls_c_docs.md)

### `map_error`

```
/* For a given rustls_result error code, return the best-matching CURLcode. */
static CURLcode map_error(rustls_result r)
{
```

[↑ Back to docs](rustls_c_docs.md)

### `matching`

```

/* For a given rustls_result error code, return the best-matching CURLcode. */
static CURLcode map_error(rustls_result r)
```

[↑ Back to docs](rustls_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rustls_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rustls_c_docs.md)

### `message`

```
      /* rustls claims it is no longer handshaking *before* it has
       * send its FINISHED message off. We attempt to let it write
       * one mor...
```

[↑ Back to docs](rustls_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rustls_c_docs.md)

### `more`

```

static ssize_t tls_recv_more(struct Curl_cfilter *cf,
                             struct Curl_easy *data, CURLcode *err)
```

[↑ Back to docs](rustls_c_docs.md)

### `msnprintf`

```
  struct rustls_str ver = rustls_version();
  return msnprintf(buffer, size, "%.*s", (int)ver.len, ver.data);
}
```

[↑ Back to docs](rustls_c_docs.md)

### `much`

```
      /* The TLS bytes may have been partially written, but we fail the
       * complete send() and remember how much we already added to rustls. */
...
```

[↑ Back to docs](rustls_c_docs.md)

### `multiif`

```
#include "strerror.h"
#include "multiif.h"
#include "connect.h" /* for the connect timeout */
```

[↑ Back to docs](rustls_c_docs.md)

### `must`

```
  /* If a previous send blocked, we already added its plain bytes
   * to rustsls and must not do that again. Flush the TLS bytes and,
   * if success...
```

[↑ Back to docs](rustls_c_docs.md)


## N

### `NULL`

```
      return CURLE_OK;
    case RUSTLS_RESULT_NULL_PARAMETER:
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](rustls_c_docs.md)

### `need`

```
    else if(rresult != RUSTLS_RESULT_OK) {
      /* n always equals 0 in this case, do not need to check it */
      char errorbuf[255];
```

[↑ Back to docs](rustls_c_docs.md)

### `network`

```

/* Given an established network connection, do a TLS handshake.
 *
```

[↑ Back to docs](rustls_c_docs.md)

### `never`

```
 * For the non-blocking I/O case, this function will set `*done` to true
 * once the handshake is complete. This function never reads the value of
 * ...
```

[↑ Back to docs](rustls_c_docs.md)

### `new`

```

  rresult = rustls_connection_process_new_packets(backend->conn);
  if(rresult != RUSTLS_RESULT_OK) {
```

[↑ Back to docs](rustls_c_docs.md)

### `next`

```
  int ret = 0;
  ssize_t nread = Curl_conn_cf_recv(io_ctx->cf->next, io_ctx->data,
                                    (char *)buf, len, &result);
```

[↑ Back to docs](rustls_c_docs.md)

### `non`

```
static uint32_t
cr_verify_none(void *userdata UNUSED_PARAM,
               const rustls_verify_server_cert_params *params UNUSED_PARAM)
```

[↑ Back to docs](rustls_c_docs.md)

### `not`

```
 * that case, it will copy bytes from the socket into rustls' TLS input
 * buffer, and process packets, but will not consume bytes from rustls'
 * pla...
```

[↑ Back to docs](rustls_c_docs.md)

### `notify`

```
    if(send_shutdown) {
      rustls_connection_send_close_notify(backend->conn);
    }
```

[↑ Back to docs](rustls_c_docs.md)

### `nread`

```
  int ret = 0;
  ssize_t nread = Curl_conn_cf_recv(io_ctx->cf->next, io_ctx->data,
                                    (char *)buf, len, &result);
```

[↑ Back to docs](rustls_c_docs.md)

### `nwritten`

```
  int ret = 0;
  ssize_t nwritten = Curl_conn_cf_send(io_ctx->cf->next, io_ctx->data,
                                       (const char *)buf, len, &...
```

[↑ Back to docs](rustls_c_docs.md)


## O

### `Otherwise`

```
 * If `blocking` is true, this function will block until the handshake is
 * complete. Otherwise it will return as soon as I/O would block.
 *
```

[↑ Back to docs](rustls_c_docs.md)

### `off`

```
 *
 * Copyright (C) Jacob Hoffman-Andrews,
 * <github@hoffman-andrews.com>
```

[↑ Back to docs](rustls_c_docs.md)

### `okay`

```
 *
 * it is okay to call this function with plainbuf == NULL and plainlen == 0. In
 * that case, it will copy bytes from the socket into rustls' TLS i...
```

[↑ Back to docs](rustls_c_docs.md)

### `once`

```
 * For the non-blocking I/O case, this function will set `*done` to true
 * once the handshake is complete. This function never reads the value of
 * ...
```

[↑ Back to docs](rustls_c_docs.md)

### `one`

```
static uint32_t
cr_verify_none(void *userdata UNUSED_PARAM,
               const rustls_verify_server_cert_params *params UNUSED_PARAM)
```

[↑ Back to docs](rustls_c_docs.md)

### `only`

```
 * In that case, it will not read anything into rustls' plaintext input buffer.
 * It will only drain rustls' plaintext output buffer into the socket....
```

[↑ Back to docs](rustls_c_docs.md)

### `operation`

```
      /* no need to continue if time already is up */
      failf(data, "rustls: operation timed out before socket check");
      return CURLE_OPERATI...
```

[↑ Back to docs](rustls_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rustls_c_docs.md)

### `org`

```
 * <github@hoffman-andrews.com>
 * Copyright (C) kpcyrd, <kpcyrd@archlinux.org>
 *
```

[↑ Back to docs](rustls_c_docs.md)

### `other`

```
    else if(n == 0) {
      /* n == 0 indicates clean EOF, but we may have read some other
         plaintext bytes before we reached this. Break out ...
```

[↑ Back to docs](rustls_c_docs.md)

### `out`

```
#include "multiif.h"
#include "connect.h" /* for the connect timeout */

```

[↑ Back to docs](rustls_c_docs.md)

### `out_n`

```
static int
read_cb(void *userdata, uint8_t *buf, uintptr_t len, uintptr_t *out_n)
{
```

[↑ Back to docs](rustls_c_docs.md)

### `output`

```
 * buffer, and process packets, but will not consume bytes from rustls'
 * plaintext output buffer.
 */
```

[↑ Back to docs](rustls_c_docs.md)

### `overrides`

```
  const char * const ssl_cafile =
    /* CURLOPT_CAINFO_BLOB overrides CURLOPT_CAINFO */
    (ca_info_blob ? NULL : conn_config->CAfile);
```

[↑ Back to docs](rustls_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](rustls_c_docs.md)

### `packets`

```

  rresult = rustls_connection_process_new_packets(backend->conn);
  if(rresult != RUSTLS_RESULT_OK) {
```

[↑ Back to docs](rustls_c_docs.md)

### `params`

```
cr_verify_none(void *userdata UNUSED_PARAM,
               const rustls_verify_server_cert_params *params UNUSED_PARAM)
{
```

[↑ Back to docs](rustls_c_docs.md)

### `parse`

```
      if(result != RUSTLS_RESULT_OK) {
        failf(data, "rustls: failed to parse trusted certificates from blob");
        rustls_root_cert_store_b...
```

[↑ Back to docs](rustls_c_docs.md)

### `parsing`

```
    if(ca_info_blob) {
      /* Enable strict parsing only if verification is not disabled. */
      result = rustls_root_cert_store_builder_add_pem(r...
```

[↑ Back to docs](rustls_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rustls_c_docs.md)

### `partially`

```
    if(CURLE_AGAIN == *err) {
      /* The TLS bytes may have been partially written, but we fail the
       * complete send() and remember how much w...
```

[↑ Back to docs](rustls_c_docs.md)

### `peer`

```
  else if(nread == 0)
    connssl->peer_closed = TRUE;
  *out_n = (uintptr_t)nread;
```

[↑ Back to docs](rustls_c_docs.md)

### `peer_closed`

```
  else if(nread == 0)
    connssl->peer_closed = TRUE;
  *out_n = (uintptr_t)nread;
```

[↑ Back to docs](rustls_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](rustls_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](rustls_c_docs.md)

### `placeholder`

```
     * connections created with an IP address, even when certificate
     * verification is turned off. Set a placeholder hostname and disable
     * ...
```

[↑ Back to docs](rustls_c_docs.md)

### `plain`

```
  struct rustls_connection *conn;
  size_t plain_out_buffered;
  BIT(data_in_pending);
```

[↑ Back to docs](rustls_c_docs.md)

### `plain_bytes_copied`

```
  size_t n = 0;
  size_t plain_bytes_copied = 0;
  rustls_result rresult = 0;
```

[↑ Back to docs](rustls_c_docs.md)

### `plain_out_buffered`

```
  struct rustls_connection *conn;
  size_t plain_out_buffered;
  BIT(data_in_pending);
```

[↑ Back to docs](rustls_c_docs.md)

### `plainbuf`

```
 *  - Read out as many plaintext bytes from rustls as possible, until hitting
 *    error, EOF, or EAGAIN/EWOULDBLOCK, or plainbuf/plainlen is filled ...
```

[↑ Back to docs](rustls_c_docs.md)

### `plainlen`

```
 *  - Read out as many plaintext bytes from rustls as possible, until hitting
 *    error, EOF, or EAGAIN/EWOULDBLOCK, or plainbuf/plainlen is filled ...
```

[↑ Back to docs](rustls_c_docs.md)

### `plaintext`

```
 *  - Tell rustls to process any new packets.
 *  - Read out as many plaintext bytes from rustls as possible, until hitting
 *    error, EOF, or EAGAI...
```

[↑ Back to docs](rustls_c_docs.md)

### `plainwritten`

```
  struct rustls_connection *rconn = NULL;
  size_t plainwritten = 0;
  rustls_result rresult;
```

[↑ Back to docs](rustls_c_docs.md)

### `poll`

```
      /* fatal error */
      failf(data, "select/poll on SSL socket, errno: %d", SOCKERRNO);
      return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](rustls_c_docs.md)

### `possible`

```
 *  - Tell rustls to process any new packets.
 *  - Read out as many plaintext bytes from rustls as possible, until hitting
 *    error, EOF, or EAGAI...
```

[↑ Back to docs](rustls_c_docs.md)

### `previous`

```

  /* If a previous send blocked, we already added its plain bytes
   * to rustsls and must not do that again. Flush the TLS bytes and,
```

[↑ Back to docs](rustls_c_docs.md)

### `previously`

```
    *err = cr_flush_out(cf, data, rconn);
    CURL_TRC_CF(data, cf, "cf_send: flushing %zu previously added bytes -> %d",
                backend->pla...
```

[↑ Back to docs](rustls_c_docs.md)

### `process`

```

  rresult = rustls_connection_process_new_packets(backend->conn);
  if(rresult != RUSTLS_RESULT_OK) {
```

[↑ Back to docs](rustls_c_docs.md)

### `proto`

```
  if(connssl->alpn) {
    struct alpn_proto_buf proto;
    rustls_slice_bytes alpn[ALPN_ENTRIES_MAX];
```

[↑ Back to docs](rustls_c_docs.md)

### `protocol`

```
    }
    rustls_client_config_builder_set_alpn_protocols(config_builder, alpn,
                                                    connssl->alpn->cou...
```

[↑ Back to docs](rustls_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rustls_c_docs.md)


## R

### `REALLY`

```
      }
      /* REALLY Done with the handshake. */
      connssl->state = ssl_connection_complete;
```

[↑ Back to docs](rustls_c_docs.md)

### `RUSTLS_RESULT_NULL_PARAMETER`

```
      return CURLE_OK;
    case RUSTLS_RESULT_NULL_PARAMETER:
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](rustls_c_docs.md)

### `RUSTLS_RESULT_OK`

```
  switch(r) {
    case RUSTLS_RESULT_OK:
      return CURLE_OK;
```

[↑ Back to docs](rustls_c_docs.md)

### `RUSTLS_RESULT_PLAINTEXT_EMPTY`

```
      &n);
    if(rresult == RUSTLS_RESULT_PLAINTEXT_EMPTY) {
      backend->data_in_pending = FALSE;
```

[↑ Back to docs](rustls_c_docs.md)

### `RUSTLS_RESULT_UNEXPECTED_EOF`

```
    }
    else if(rresult == RUSTLS_RESULT_UNEXPECTED_EOF) {
      failf(data, "rustls: peer closed TCP connection "
```

[↑ Back to docs](rustls_c_docs.md)

### `Read`

```
 * On each run:
 *  - Read a chunk of bytes from the socket into rustls' TLS input buffer.
 *  - Tell rustls to process any new packets.
```

[↑ Back to docs](rustls_c_docs.md)

### `random`

```
  cr_data_pending,                 /* data_pending */
  Curl_none_random,                /* random */
  Curl_none_cert_status_request,   /* cert_statu...
```

[↑ Back to docs](rustls_c_docs.md)

### `rconn`

```
    (struct rustls_ssl_backend_data *)connssl->backend;
  struct rustls_connection *rconn = NULL;
  size_t n = 0;
```

[↑ Back to docs](rustls_c_docs.md)

### `reached`

```
      /* n == 0 indicates clean EOF, but we may have read some other
         plaintext bytes before we reached this. Break out of the loop
         s...
```

[↑ Back to docs](rustls_c_docs.md)

### `read`

```
static int
read_cb(void *userdata, uint8_t *buf, uintptr_t len, uintptr_t *out_n)
{
```

[↑ Back to docs](rustls_c_docs.md)

### `read_cb`

```
static int
read_cb(void *userdata, uint8_t *buf, uintptr_t len, uintptr_t *out_n)
{
```

[↑ Back to docs](rustls_c_docs.md)

### `read_tls`

```
  io_ctx.data = data;
  io_error = rustls_connection_read_tls(backend->conn, read_cb, &io_ctx,
                                        &tls_bytes_read...
```

[↑ Back to docs](rustls_c_docs.md)

### `readable`

```
    }
    /* socket is readable or writable */

```

[↑ Back to docs](rustls_c_docs.md)

### `readfd`

```
  curl_socket_t writefd;
  curl_socket_t readfd;
  timediff_t timeout_ms;
```

[↑ Back to docs](rustls_c_docs.md)

### `reading`

```
    char buffer[STRERROR_LEN];
    failf(data, "reading from socket: %s",
          Curl_strerror(io_error, buffer, sizeof(buffer)));
```

[↑ Back to docs](rustls_c_docs.md)

### `reads`

```
 * For the non-blocking I/O case, this function will set `*done` to true
 * once the handshake is complete. This function never reads the value of
 * ...
```

[↑ Back to docs](rustls_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rustls_c_docs.md)

### `recv`

```
  int ret = 0;
  ssize_t nread = Curl_conn_cf_recv(io_ctx->cf->next, io_ctx->data,
                                    (char *)buf, len, &result);
```

[↑ Back to docs](rustls_c_docs.md)

### `reject`

```
      config_builder, cr_verify_none);
    /* rustls does not support IP addresses (as of 0.19.0), and will reject
     * connections created with an ...
```

[↑ Back to docs](rustls_c_docs.md)

### `remember`

```
      /* The TLS bytes may have been partially written, but we fail the
       * complete send() and remember how much we already added to rustls. */
...
```

[↑ Back to docs](rustls_c_docs.md)

### `result`

```

/* For a given rustls_result error code, return the best-matching CURLcode. */
static CURLcode map_error(rustls_result r)
```

[↑ Back to docs](rustls_c_docs.md)

### `ret`

```

/* For a given rustls_result error code, return the best-matching CURLcode. */
static CURLcode map_error(rustls_result r)
```

[↑ Back to docs](rustls_c_docs.md)

### `return`

```

/* For a given rustls_result error code, return the best-matching CURLcode. */
static CURLcode map_error(rustls_result r)
```

[↑ Back to docs](rustls_c_docs.md)

### `returns`

```

/* A server certificate verify callback for rustls that always returns
   RUSTLS_RESULT_OK, or in other words disable certificate verification. */
```

[↑ Back to docs](rustls_c_docs.md)

### `roots`

```
  struct rustls_client_config_builder *config_builder = NULL;
  const struct rustls_root_cert_store *roots = NULL;
  struct rustls_root_cert_store_bui...
```

[↑ Back to docs](rustls_c_docs.md)

### `roots_builder`

```
  const struct rustls_root_cert_store *roots = NULL;
  struct rustls_root_cert_store_builder *roots_builder = NULL;
  struct rustls_web_pki_server_cer...
```

[↑ Back to docs](rustls_c_docs.md)

### `rresult`

```
  rustls_io_result io_error;
  rustls_result rresult = 0;

```

[↑ Back to docs](rustls_c_docs.md)

### `run`

```
/*
 * On each run:
 *  - Read a chunk of bytes from the socket into rustls' TLS input buffer.
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls`

```
#include <errno.h>
#include <rustls.h>

```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_client_config`

```
{
  const struct rustls_client_config *config;
  struct rustls_connection *conn;
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_client_config_builder`

```
  struct rustls_connection *rconn = NULL;
  struct rustls_client_config_builder *config_builder = NULL;
  const struct rustls_root_cert_store *roots =...
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_client_config_builder_build`

```
        rustls_client_config_free(
          rustls_client_config_builder_build(config_builder));
        return CURLE_SSL_CACERT_BADFILE;
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_client_config_builder_dangerous_set_certificate_verifier`

```
  if(!verifypeer) {
    rustls_client_config_builder_dangerous_set_certificate_verifier(
      config_builder, cr_verify_none);
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_client_config_builder_new`

```

  config_builder = rustls_client_config_builder_new();
  if(connssl->alpn) {
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_client_config_builder_set_alpn_protocols`

```
    }
    rustls_client_config_builder_set_alpn_protocols(config_builder, alpn,
                                                    connssl->alpn->cou...
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_client_config_builder_set_enable_sni`

```
    if(cr_hostname_is_ip(hostname)) {
      rustls_client_config_builder_set_enable_sni(config_builder, false);
      hostname = "example.invalid";
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_client_config_builder_set_server_verifier`

```

    rustls_client_config_builder_set_server_verifier(config_builder,
                                                     server_cert_verifier);
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_client_config_free`

```
        rustls_root_cert_store_builder_free(roots_builder);
        rustls_client_config_free(
          rustls_client_config_builder_build(config_bui...
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_client_connection_new`

```
  DEBUGASSERT(rconn == NULL);
  result = rustls_client_connection_new(backend->config,
                                        connssl->peer.hostname,...
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_connection`

```
  const struct rustls_client_config *config;
  struct rustls_connection *conn;
  size_t plain_out_buffered;
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_connection_free`

```
  if(backend->conn) {
    rustls_connection_free(backend->conn);
    backend->conn = NULL;
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_connection_get_alpn_protocol`

```

  rustls_connection_get_alpn_protocol(rconn, &protocol, &len);
  Curl_alpn_set_negotiated(cf, data, protocol, len);
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_connection_is_handshaking`

```
    connssl->io_need = CURL_SSL_IO_NEED_NONE;
    if(!rustls_connection_is_handshaking(rconn)) {
      infof(data, "Done handshaking");
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_connection_process_new_packets`

```

  rresult = rustls_connection_process_new_packets(backend->conn);
  if(rresult != RUSTLS_RESULT_OK) {
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_connection_read`

```
  io_ctx.data = data;
  io_error = rustls_connection_read_tls(backend->conn, read_cb, &io_ctx,
                                        &tls_bytes_read...
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_connection_read_tls`

```
  io_ctx.data = data;
  io_error = rustls_connection_read_tls(backend->conn, read_cb, &io_ctx,
                                        &tls_bytes_read...
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_connection_send_close_notify`

```
    if(send_shutdown) {
      rustls_connection_send_close_notify(backend->conn);
    }
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_connection_set_userdata`

```
  DEBUGASSERT(rconn);
  rustls_connection_set_userdata(rconn, backend);
  backend->conn = rconn;
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_connection_wants_read`

```
    connssl->connecting_state = ssl_connect_2;
    wants_read = rustls_connection_wants_read(rconn);
    wants_write = rustls_connection_wants_write(r...
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_connection_wants_write`

```

  while(rustls_connection_wants_write(rconn)) {
    io_error = rustls_connection_write_tls(rconn, write_cb, &io_ctx,
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_connection_write`

```
  while(rustls_connection_wants_write(rconn)) {
    io_error = rustls_connection_write_tls(rconn, write_cb, &io_ctx,
                                 ...
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_connection_write_tls`

```
  while(rustls_connection_wants_write(rconn)) {
    io_error = rustls_connection_write_tls(rconn, write_cb, &io_ctx,
                                 ...
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_error`

```
    size_t errorlen;
    rustls_error(rresult, errorbuf, sizeof(errorbuf), &errorlen);
    failf(data, "rustls_connection_process_new_packets: %.*s",
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_io_result`

```
  size_t tls_bytes_read = 0;
  rustls_io_result io_error;
  rustls_result rresult = 0;
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_result`

```

/* For a given rustls_result error code, return the best-matching CURLcode. */
static CURLcode map_error(rustls_result r)
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_result_is_cert_error`

```
{
  if(rustls_result_is_cert_error(r)) {
    return CURLE_PEER_FAILED_VERIFICATION;
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_root_cert_store`

```
  struct rustls_client_config_builder *config_builder = NULL;
  const struct rustls_root_cert_store *roots = NULL;
  struct rustls_root_cert_store_bui...
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_root_cert_store_builder`

```
  const struct rustls_root_cert_store *roots = NULL;
  struct rustls_root_cert_store_builder *roots_builder = NULL;
  struct rustls_web_pki_server_cer...
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_root_cert_store_builder_add_pem`

```
      /* Enable strict parsing only if verification is not disabled. */
      result = rustls_root_cert_store_builder_add_pem(roots_builder,
         ...
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_root_cert_store_builder_build`

```

    result = rustls_root_cert_store_builder_build(roots_builder, &roots);
    rustls_root_cert_store_builder_free(roots_builder);
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_root_cert_store_builder_free`

```
        failf(data, "rustls: failed to parse trusted certificates from blob");
        rustls_root_cert_store_builder_free(roots_builder);
        rus...
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_root_cert_store_builder_load_roots_from_file`

```
      /* Enable strict parsing only if verification is not disabled. */
      result = rustls_root_cert_store_builder_load_roots_from_file(
        ro...
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_root_cert_store_builder_new`

```
  else if(ca_info_blob || ssl_cafile) {
    roots_builder = rustls_root_cert_store_builder_new();

```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_server_cert_verifier`

```
  struct rustls_web_pki_server_cert_verifier_builder *verifier_builder = NULL;
  struct rustls_server_cert_verifier *server_cert_verifier = NULL;
  co...
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_server_cert_verifier_free`

```
      failf(data, "rustls: failed to load trusted certificates");
      rustls_server_cert_verifier_free(server_cert_verifier);
      rustls_client_co...
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_slice_bytes`

```
    struct alpn_proto_buf proto;
    rustls_slice_bytes alpn[ALPN_ENTRIES_MAX];
    size_t i;
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_ssl_backend_data`

```

struct rustls_ssl_backend_data
{
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_str`

```
{
  struct rustls_str ver = rustls_version();
  return msnprintf(buffer, size, "%.*s", (int)ver.len, ver.data);
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_verify_server_cert_params`

```
cr_verify_none(void *userdata UNUSED_PARAM,
               const rustls_verify_server_cert_params *params UNUSED_PARAM)
{
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_version`

```
{
  struct rustls_str ver = rustls_version();
  return msnprintf(buffer, size, "%.*s", (int)ver.len, ver.data);
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_web_pki_server_cert_verifier_builder`

```
  struct rustls_root_cert_store_builder *roots_builder = NULL;
  struct rustls_web_pki_server_cert_verifier_builder *verifier_builder = NULL;
  struct...
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_web_pki_server_cert_verifier_builder_build`

```

    result = rustls_web_pki_server_cert_verifier_builder_build(
      verifier_builder, &server_cert_verifier);
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_web_pki_server_cert_verifier_builder_free`

```
      verifier_builder, &server_cert_verifier);
    rustls_web_pki_server_cert_verifier_builder_free(verifier_builder);
    if(result != RUSTLS_RESULT...
```

[↑ Back to docs](rustls_c_docs.md)

### `rustls_web_pki_server_cert_verifier_builder_new`

```

    verifier_builder = rustls_web_pki_server_cert_verifier_builder_new(roots);

```

[↑ Back to docs](rustls_c_docs.md)

### `rustsls`

```
  /* If a previous send blocked, we already added its plain bytes
   * to rustsls and must not do that again. Flush the TLS bytes and,
   * if success...
```

[↑ Back to docs](rustls_c_docs.md)


## S

### `SNI`

```
     * verification is turned off. Set a placeholder hostname and disable
     * SNI. */
    if(cr_hostname_is_ip(hostname)) {
```

[↑ Back to docs](rustls_c_docs.md)

### `SOCKERRNO`

```
      /* fatal error */
      failf(data, "select/poll on SSL socket, errno: %d", SOCKERRNO);
      return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](rustls_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](rustls_c_docs.md)

### `SSL`

```
          rustls_client_config_builder_build(config_builder));
        return CURLE_SSL_CACERT_BADFILE;
      }
```

[↑ Back to docs](rustls_c_docs.md)

### `SSLSUPP_CAINFO_BLOB`

```
  { CURLSSLBACKEND_RUSTLS, "rustls" },
  SSLSUPP_CAINFO_BLOB |            /* supports */
  SSLSUPP_HTTPS_PROXY,
```

[↑ Back to docs](rustls_c_docs.md)

### `SSLSUPP_HTTPS_PROXY`

```
  SSLSUPP_CAINFO_BLOB |            /* supports */
  SSLSUPP_HTTPS_PROXY,
  sizeof(struct rustls_ssl_backend_data),
```

[↑ Back to docs](rustls_c_docs.md)

### `STRERROR_LEN`

```
  else if(io_error) {
    char buffer[STRERROR_LEN];
    failf(data, "reading from socket: %s",
```

[↑ Back to docs](rustls_c_docs.md)

### `Set`

```
     * connections created with an IP address, even when certificate
     * verification is turned off. Set a placeholder hostname and disable
     * ...
```

[↑ Back to docs](rustls_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](rustls_c_docs.md)

### `select`

```
#include "vtls_int.h"
#include "select.h"
#include "strerror.h"
```

[↑ Back to docs](rustls_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rustls_c_docs.md)

### `send`

```
#include "urldata.h"
#include "sendf.h"
#include "vtls.h"
```

[↑ Back to docs](rustls_c_docs.md)

### `send_shutdown`

```
            struct Curl_easy *data,
            bool send_shutdown, bool *done)
{
```

[↑ Back to docs](rustls_c_docs.md)

### `sendf`

```
#include "urldata.h"
#include "sendf.h"
#include "vtls.h"
```

[↑ Back to docs](rustls_c_docs.md)

### `sent_shutdown`

```
  BIT(data_in_pending);
  BIT(sent_shutdown);
};
```

[↑ Back to docs](rustls_c_docs.md)

### `server`

```

/* A server certificate verify callback for rustls that always returns
   RUSTLS_RESULT_OK, or in other words disable certificate verification. */
```

[↑ Back to docs](rustls_c_docs.md)

### `server_cert_verifier`

```
  struct rustls_root_cert_store_builder *roots_builder = NULL;
  struct rustls_web_pki_server_cert_verifier_builder *verifier_builder = NULL;
  struct...
```

[↑ Back to docs](rustls_c_docs.md)

### `set`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](rustls_c_docs.md)

### `set_engine`

```
  Curl_none_close_all,             /* close_all */
  Curl_none_set_engine,            /* set_engine */
  Curl_none_set_engine_default,    /* set_engin...
```

[↑ Back to docs](rustls_c_docs.md)

### `set_engine_default`

```
  Curl_none_set_engine,            /* set_engine */
  Curl_none_set_engine_default,    /* set_engine_default */
  Curl_none_engines_list,          /* ...
```

[↑ Back to docs](rustls_c_docs.md)

### `sha256sum`

```
  Curl_none_false_start,           /* false_start */
  NULL,                            /* sha256sum */
  NULL,                            /* associat...
```

[↑ Back to docs](rustls_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rustls_c_docs.md)

### `shutdown`

```
  BIT(data_in_pending);
  BIT(sent_shutdown);
};
```

[↑ Back to docs](rustls_c_docs.md)

### `size`

```
  struct rustls_connection *conn;
  size_t plain_out_buffered;
  BIT(data_in_pending);
```

[↑ Back to docs](rustls_c_docs.md)

### `size_t`

```
  struct rustls_connection *conn;
  size_t plain_out_buffered;
  BIT(data_in_pending);
```

[↑ Back to docs](rustls_c_docs.md)

### `sizeof`

```
    failf(data, "reading from socket: %s",
          Curl_strerror(io_error, buffer, sizeof(buffer)));
    *err = CURLE_RECV_ERROR;
```

[↑ Back to docs](rustls_c_docs.md)

### `socket`

```
    char buffer[STRERROR_LEN];
    failf(data, "reading from socket: %s",
          Curl_strerror(io_error, buffer, sizeof(buffer)));
```

[↑ Back to docs](rustls_c_docs.md)

### `socket_check_timeout`

```
  timediff_t timeout_ms;
  timediff_t socket_check_timeout;

```

[↑ Back to docs](rustls_c_docs.md)

### `sockfd`

```
  struct ssl_connect_data *const connssl = cf->ctx;
  curl_socket_t sockfd = Curl_conn_cf_get_socket(cf, data);
  struct rustls_ssl_backend_data *cons...
```

[↑ Back to docs](rustls_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rustls_c_docs.md)

### `some`

```
    else if(n == 0) {
      /* n == 0 indicates clean EOF, but we may have read some other
         plaintext bytes before we reached this. Break out ...
```

[↑ Back to docs](rustls_c_docs.md)

### `soon`

```
 * If `blocking` is true, this function will block until the handshake is
 * complete. Otherwise it will return as soon as I/O would block.
 *
```

[↑ Back to docs](rustls_c_docs.md)

### `ssize_t`

```
  int ret = 0;
  ssize_t nread = Curl_conn_cf_recv(io_ctx->cf->next, io_ctx->data,
                                    (char *)buf, len, &result);
```

[↑ Back to docs](rustls_c_docs.md)

### `ssl_cafile`

```
  const struct curl_blob *ca_info_blob = conn_config->ca_info_blob;
  const char * const ssl_cafile =
    /* CURLOPT_CAINFO_BLOB overrides CURLOPT_CAI...
```

[↑ Back to docs](rustls_c_docs.md)

### `ssl_connect_2`

```

    connssl->connecting_state = ssl_connect_2;
    wants_read = rustls_connection_wants_read(rconn);
```

[↑ Back to docs](rustls_c_docs.md)

### `ssl_connect_data`

```
{
  struct ssl_connect_data *ctx = cf->ctx;
  struct rustls_ssl_backend_data *backend;
```

[↑ Back to docs](rustls_c_docs.md)

### `ssl_connection_complete`

```
      /* REALLY Done with the handshake. */
      connssl->state = ssl_connection_complete;
      *done = TRUE;
```

[↑ Back to docs](rustls_c_docs.md)

### `ssl_connection_negotiating`

```
    }
    connssl->state = ssl_connection_negotiating;
  }
```

[↑ Back to docs](rustls_c_docs.md)

### `ssl_primary_config`

```
  struct ssl_connect_data *connssl = cf->ctx;
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  struct rustls_connectio...
```

[↑ Back to docs](rustls_c_docs.md)

### `state`

```

  CURL_TRC_CF(data, cf, "cr_connect_common, state=%d", connssl->state);
  *done = FALSE;
```

[↑ Back to docs](rustls_c_docs.md)

### `static`

```
/* For a given rustls_result error code, return the best-matching CURLcode. */
static CURLcode map_error(rustls_result r)
{
```

[↑ Back to docs](rustls_c_docs.md)

### `still`

```
  if(nread > 0) {
    /* still data coming in? */
  }
```

[↑ Back to docs](rustls_c_docs.md)

### `strerror`

```
#include "select.h"
#include "strerror.h"
#include "multiif.h"
```

[↑ Back to docs](rustls_c_docs.md)

### `strict`

```
    if(ca_info_blob) {
      /* Enable strict parsing only if verification is not disabled. */
      result = rustls_root_cert_store_builder_add_pem(r...
```

[↑ Back to docs](rustls_c_docs.md)

### `strlen`

```
      alpn[i].data = (const uint8_t *)connssl->alpn->entries[i];
      alpn[i].len = strlen(connssl->alpn->entries[i]);
    }
```

[↑ Back to docs](rustls_c_docs.md)

### `struct`

```

struct rustls_ssl_backend_data
{
```

[↑ Back to docs](rustls_c_docs.md)

### `success`

```
         plaintext bytes before we reached this. Break out of the loop
         so we can figure out whether to return success or EOF. */
      eof = ...
```

[↑ Back to docs](rustls_c_docs.md)

### `successful`

```
   * to rustsls and must not do that again. Flush the TLS bytes and,
   * if successful, deduct the previous plain bytes from the current
   * send. *...
```

[↑ Back to docs](rustls_c_docs.md)

### `support`

```
      config_builder, cr_verify_none);
    /* rustls does not support IP addresses (as of 0.19.0), and will reject
     * connections created with an ...
```

[↑ Back to docs](rustls_c_docs.md)

### `supports`

```
  { CURLSSLBACKEND_RUSTLS, "rustls" },
  SSLSUPP_CAINFO_BLOB |            /* supports */
  SSLSUPP_HTTPS_PROXY,
```

[↑ Back to docs](rustls_c_docs.md)

### `switch`

```
  }
  switch(r) {
    case RUSTLS_RESULT_OK:
```

[↑ Back to docs](rustls_c_docs.md)

### `swrite`

```
    if(tlswritten == 0) {
      failf(data, "EOF in swrite");
      return CURLE_SEND_ERROR;
```

[↑ Back to docs](rustls_c_docs.md)


## T

### `TCP`

```
    else if(rresult == RUSTLS_RESULT_UNEXPECTED_EOF) {
      failf(data, "rustls: peer closed TCP connection "
        "without first closing TLS conn...
```

[↑ Back to docs](rustls_c_docs.md)

### `TLS`

```

#ifdef USE_RUSTLS

```

[↑ Back to docs](rustls_c_docs.md)

### `TRUE`

```
  else if(nread == 0)
    connssl->peer_closed = TRUE;
  *out_n = (uintptr_t)nread;
```

[↑ Back to docs](rustls_c_docs.md)

### `Tell`

```
 *  - Read a chunk of bytes from the socket into rustls' TLS input buffer.
 *  - Tell rustls to process any new packets.
 *  - Read out as many plaint...
```

[↑ Back to docs](rustls_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rustls_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rustls_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rustls_c_docs.md)

### `that`

```
 * it is okay to call this function with plainbuf == NULL and plainlen == 0. In
 * that case, it will copy bytes from the socket into rustls' TLS inpu...
```

[↑ Back to docs](rustls_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rustls_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rustls_c_docs.md)

### `through`

```
        CURL_TRC_CF(data, cf, "writing would block");
        /* fall through */
      }
```

[↑ Back to docs](rustls_c_docs.md)

### `time`

```
#include "multiif.h"
#include "connect.h" /* for the connect timeout */

```

[↑ Back to docs](rustls_c_docs.md)

### `timed`

```
  curl_socket_t readfd;
  timediff_t timeout_ms;
  timediff_t socket_check_timeout;
```

[↑ Back to docs](rustls_c_docs.md)

### `timediff_t`

```
  curl_socket_t readfd;
  timediff_t timeout_ms;
  timediff_t socket_check_timeout;
```

[↑ Back to docs](rustls_c_docs.md)

### `timeout`

```
#include "multiif.h"
#include "connect.h" /* for the connect timeout */

```

[↑ Back to docs](rustls_c_docs.md)

### `timeout_ms`

```
  curl_socket_t readfd;
  timediff_t timeout_ms;
  timediff_t socket_check_timeout;
```

[↑ Back to docs](rustls_c_docs.md)

### `tls_bytes_read`

```
  struct io_ctx io_ctx;
  size_t tls_bytes_read = 0;
  rustls_io_result io_error;
```

[↑ Back to docs](rustls_c_docs.md)

### `tls_recv_more`

```

static ssize_t tls_recv_more(struct Curl_cfilter *cf,
                             struct Curl_easy *data, CURLcode *err)
```

[↑ Back to docs](rustls_c_docs.md)

### `tlswritten`

```
  rustls_io_result io_error;
  size_t tlswritten = 0;
  size_t tlswritten_total = 0;
```

[↑ Back to docs](rustls_c_docs.md)

### `tlswritten_total`

```
  size_t tlswritten = 0;
  size_t tlswritten_total = 0;
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](rustls_c_docs.md)


## U

### `UNUSED_PARAM`

```
static uint32_t
cr_verify_none(void *userdata UNUSED_PARAM,
               const rustls_verify_server_cert_params *params UNUSED_PARAM)
```

[↑ Back to docs](rustls_c_docs.md)

### `USE_IPV6`

```
  struct in_addr in;
#ifdef USE_IPV6
  struct in6_addr in6;
```

[↑ Back to docs](rustls_c_docs.md)

### `USE_RUSTLS`

```

#ifdef USE_RUSTLS

```

[↑ Back to docs](rustls_c_docs.md)


## V

### `VTLS_INFOF_ALPN_OFFER_1STR`

```
    Curl_alpn_to_proto_str(&proto, connssl->alpn);
    infof(data, VTLS_INFOF_ALPN_OFFER_1STR, proto.data);
  }
```

[↑ Back to docs](rustls_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](rustls_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](rustls_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rustls_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
