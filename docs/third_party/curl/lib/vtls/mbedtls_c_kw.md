# Keywords Index: mbedtls.c

**Source:** `third_party/curl/lib/vtls/mbedtls.c`
**Total Keywords:** 500

---


## A

### `ALPN`

```

/* ALPN for http2 */
#ifdef USE_HTTP2
```

[↑ Back to docs](mbedtls_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mbedtls_c_docs.md)

### `ARMmbed`

```
       needs a non-const key, for now.
       https://github.com/ARMmbed/mbedtls/issues/396 */
#if MBEDTLS_VERSION_NUMBER == 0x03000000
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Any`

```
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_SHA512),
  0xFFFFFFF, /* Any PK alg    */
  0xFFFFFFF, /* Any curve     */
```

[↑ Back to docs](mbedtls_c_docs.md)

### `abort`

```
     * execute again. This permits the owner of a multi handle to
     * abort a connection attempt before step2 has completed while
     * ensuring t...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `above`

```
{
  /* Hashes from SHA-1 and above */
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_SHA1) |
```

[↑ Back to docs](mbedtls_c_docs.md)

### `address`

```
       the name to set in the SNI extension. So even if curl connects to a
       host specified as an IP address, this function must be used. */
    ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `adjust_pollset`

```
  mbedtls_connect_nonblocking,      /* connect_nonblocking */
  Curl_ssl_adjust_pollset,          /* adjust_pollset */
  mbedtls_get_internals,       ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `again`

```
     * this connection is part of a multi handle and this loop would
     * execute again. This permits the owner of a multi handle to
     * abort a ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `alert`

```
  else if(ret == 0 || (ret == MBEDTLS_ERR_SSL_PEER_CLOSE_NOTIFY)) {
    /* We got the close notify alert and are done. */
    CURL_TRC_CF(data, cf, "m...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `alg`

```
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_SHA512),
  0xFFFFFFF, /* Any PK alg    */
  0xFFFFFFF, /* Any curve     */
```

[↑ Back to docs](mbedtls_c_docs.md)

### `all`

```
/*
 * Source file for all mbedTLS-specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
```

[↑ Back to docs](mbedtls_c_docs.md)

### `allowed`

```

    /* No duplicates allowed (so selected cannot overflow) */
    for(i = 0; i < count && selected[i] != id; i++);
```

[↑ Back to docs](mbedtls_c_docs.md)

### `alpn`

```
#ifdef HAS_ALPN
  if(connssl->alpn) {
    struct alpn_proto_buf proto;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `alpn_proto_buf`

```
  if(connssl->alpn) {
    struct alpn_proto_buf proto;
    size_t i;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `already`

```

    /* If there is already a matching session in the cache, delete it */
    Curl_ssl_sessionid_lock(data);
```

[↑ Back to docs](mbedtls_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mbedtls_c_docs.md)

### `always`

```
     * abort a connection attempt before step2 has completed while
     * ensuring that a client using select() or epoll() will always
     * have a v...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `anchors`

```
     * On 1.3 connections, the handshake fails by default without trust
     * anchors. We override this questionable change by installing our
     * ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mbedtls_c_docs.md)

### `any`

```
    if(len && (line[len - 1] == '\n'))
      /* discount any trailing newline */
      len--;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `application`

```

  /* give application a chance to interfere with mbedTLS set up. */
  if(data->set.ssl.fsslctx) {
```

[↑ Back to docs](mbedtls_c_docs.md)

### `apply`

```

/* apply threading? */
#if (defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)) || \
```

[↑ Back to docs](mbedtls_c_docs.md)

### `archive`

```

/* See https://web.archive.org/web/20200921194007/tls.mbed.org/discussions/
   generic/howto-determine-exact-buffer-len-for-mbedtls_pk_write_pubkey_d...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mbedtls_c_docs.md)

### `around`

```
    /* this function does not clone the protocols array, which is why we need
       to keep it around */
    if(mbedtls_ssl_conf_alpn_protocols(&back...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `array`

```

  /* mbedtls_ssl_conf_ciphersuites(): The ciphersuites array is not copied.
     It must remain valid for the lifetime of the SSL configuration */
```

[↑ Back to docs](mbedtls_c_docs.md)

### `associate_connection`

```
  mbedtls_sha256sum,                /* sha256sum */
  NULL,                             /* associate_connection */
  NULL,                            ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `attempt`

```
     * execute again. This permits the owner of a multi handle to
     * abort a connection attempt before step2 has completed while
     * ensuring t...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mbedtls_c_docs.md)


## B

### `BADCERT_CN_MISMATCH`

```
    /* Ignore hostname errors if verifyhost is disabled */
    ret &= ~MBEDTLS_X509_BADCERT_CN_MISMATCH;

```

[↑ Back to docs](mbedtls_c_docs.md)

### `BADCERT_EXPIRED`

```
  if(ret && conn_config->verifypeer) {
    if(ret & MBEDTLS_X509_BADCERT_EXPIRED)
      failf(data, "Cert verify failed: BADCERT_EXPIRED");
```

[↑ Back to docs](mbedtls_c_docs.md)

### `BADCERT_FUTURE`

```

    else if(ret & MBEDTLS_X509_BADCERT_FUTURE)
      failf(data, "Cert verify failed: BADCERT_FUTURE");
```

[↑ Back to docs](mbedtls_c_docs.md)

### `BADCERT_NOT_TRUSTED`

```

    else if(ret & MBEDTLS_X509_BADCERT_NOT_TRUSTED)
      failf(data, "Cert verify failed: BADCERT_NOT_TRUSTED");
```

[↑ Back to docs](mbedtls_c_docs.md)

### `BADCERT_REVOKED`

```

    else if(ret & MBEDTLS_X509_BADCERT_REVOKED)
      failf(data, "Cert verify failed: BADCERT_REVOKED");
```

[↑ Back to docs](mbedtls_c_docs.md)

### `BIT`

```
  int *ciphersuites;
  BIT(initialized); /* mbedtls_ssl_context is initialized */
  BIT(sent_shutdown);
```

[↑ Back to docs](mbedtls_c_docs.md)

### `backend`

```

struct mbed_ssl_backend_data {
  mbedtls_ctr_drbg_context ctr_drbg;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mbedtls_c_docs.md)

### `because`

```

    /* Make a copy of our const peercert because mbedtls_pk_write_pubkey_der
       needs a non-const key, for now.
```

[↑ Back to docs](mbedtls_c_docs.md)

### `been`

```

  /* check if the connection has already been established */
  if(ssl_connection_complete == connssl->state) {
```

[↑ Back to docs](mbedtls_c_docs.md)

### `before`

```
     * execute again. This permits the owner of a multi handle to
     * abort a connection attempt before step2 has completed while
     * ensuring t...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `beg`

```
{
  const char *beg, *end;

```

[↑ Back to docs](mbedtls_c_docs.md)

### `behaviour`

```
  if(!verifypeer) {
    /* Default verify behaviour changed in mbedtls v3.6.0 with TLS v1.3.
     * On 1.3 connections, the handshake fails by default...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `better`

```
#ifdef MBEDTLS_VERSION_C
  /* if mbedtls_version_get_number() is available it is better */
  unsigned int version = mbedtls_version_get_number();
```

[↑ Back to docs](mbedtls_c_docs.md)

### `bio`

```

static int mbedtls_bio_cf_write(void *bio,
                                const unsigned char *buf, size_t blen)
```

[↑ Back to docs](mbedtls_c_docs.md)

### `blen`

```
static int mbedtls_bio_cf_write(void *bio,
                                const unsigned char *buf, size_t blen)
{
```

[↑ Back to docs](mbedtls_c_docs.md)

### `blob`

```
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  const struct curl_blob *ca_info_blob = conn_config->ca_info_blob;
  s...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `bool`

```
mbed_cipher_suite_get_str(uint16_t id, char *buf, size_t buf_size,
                          bool prefer_rfc)
{
```

[↑ Back to docs](mbedtls_c_docs.md)

### `break`

```
#else
    break;
#endif
```

[↑ Back to docs](mbedtls_c_docs.md)

### `buf`

```
static int mbedtls_bio_cf_write(void *bio,
                                const unsigned char *buf, size_t blen)
{
```

[↑ Back to docs](mbedtls_c_docs.md)

### `buf_size`

```
static int
mbed_cipher_suite_get_str(uint16_t id, char *buf, size_t buf_size,
                          bool prefer_rfc)
```

[↑ Back to docs](mbedtls_c_docs.md)

### `buffer`

```
/* See https://web.archive.org/web/20200921194007/tls.mbed.org/discussions/
   generic/howto-determine-exact-buffer-len-for-mbedtls_pk_write_pubkey_de...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `buffersize`

```
static ssize_t mbed_recv(struct Curl_cfilter *cf, struct Curl_easy *data,
                         char *buf, size_t buffersize,
                     ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `bufsize`

```
#ifndef MBEDTLS_X509_REMOVE_INFO
    const size_t bufsize = 16384;
    char *buffer = malloc(bufsize);
```

[↑ Back to docs](mbedtls_c_docs.md)

### `bug`

```

/* Define this to enable lots of debugging for mbedTLS */
/* #define MBEDTLS_DEBUG */
```

[↑ Back to docs](mbedtls_c_docs.md)

### `built`

```
#else
    failf(data, "mbedtls: functions that use the filesystem not built in");
    return CURLE_NOT_BUILT_IN;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mbedtls_c_docs.md)


## C

### `CAfile`

```
    /* CURLOPT_CAINFO_BLOB overrides CURLOPT_CAINFO */
    (ca_info_blob ? NULL : conn_config->CAfile);
  const bool verifypeer = conn_config->verifyp...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CApath`

```
  const bool verifypeer = conn_config->verifypeer;
  const char * const ssl_capath = conn_config->CApath;
  char * const ssl_cert = ssl_config->primar...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CF_DATA_CURRENT`

```
  struct Curl_cfilter *cf = bio;
  struct Curl_easy *data = CF_DATA_CURRENT(cf);
  ssize_t nwritten;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CRL`

```
  mbedtls_x509_crt clicert;
#ifdef MBEDTLS_X509_CRL_PARSE_C
  mbedtls_x509_crl crl;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CRLfile`

```
  const struct curl_blob *ssl_cert_blob = ssl_config->primary.cert_blob;
  const char * const ssl_crlfile = ssl_config->primary.CRLfile;
  const char ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURLE_AGAIN`

```
              blen, nwritten, result);
  if(nwritten < 0 && CURLE_AGAIN == result) {
    nwritten = MBEDTLS_ERR_SSL_WANT_WRITE;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
#endif
    return CURLE_BAD_FUNCTION_ARGUMENT;
#endif
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURLE_FAILED_INIT`

```
          -ret, errorbuf);
    return CURLE_FAILED_INIT;
  }
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
    failf(data, "Not supported SSL version");
    return CURLE_NOT_BUILT_IN;
  }
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURLE_OK`

```
    *mbedver = MBEDTLS_SSL_VERSION_TLS1_2;
    return CURLE_OK;
  case CURL_SSLVERSION_TLSv1_3:
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
      failf(data, "SSL connection timeout");
      return CURLE_OPERATION_TIMEDOUT;
    }
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!selected)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURLE_PEER_FAILED_VERIFICATION`

```
  struct ssl_config_data *ssl_config = Curl_ssl_cf_get_config(cf, data);
  CURLcode result = CURLE_PEER_FAILED_VERIFICATION;
  int i, count;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURLE_RECV_ERROR`

```
        CURL_TRC_CF(data, cf, "mbedtls_shutdown error -0x%04X", -ret);
        result = CURLE_RECV_ERROR;
        goto out;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURLE_SEND_ERROR`

```
#endif
      )? CURLE_AGAIN : CURLE_SEND_ERROR;
    ret = -1;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURLE_SSL_CACERT_BADFILE`

```
            ssl_cafile, -ret, errorbuf);
      return CURLE_SSL_CACERT_BADFILE;
    }
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURLE_SSL_CERTPROBLEM`

```
            -ret, errorbuf);
      return CURLE_SSL_CERTPROBLEM;
    }
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURLE_SSL_CIPHER`

```
    failf(data, "mbedTLS: no supported cipher in list");
    return CURLE_SSL_CIPHER;
  }
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURLE_SSL_CONNECT_ERROR`

```

  return CURLE_SSL_CONNECT_ERROR;
}
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURLE_SSL_CRL_BADFILE`

```

      return CURLE_SSL_CRL_BADFILE;
    }
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURLE_SSL_PINNEDPUBKEYNOTMATCH`

```
      failf(data, "Failed due to missing peer certificate");
      return CURLE_SSL_PINNEDPUBKEYNOTMATCH;
    }
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURLINFO`

```
static void *mbedtls_get_internals(struct ssl_connect_data *connssl,
                                   CURLINFO info UNUSED_PARAM)
{
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURLOPT_CAINFO`

```
  const char * const ssl_cafile =
    /* CURLOPT_CAINFO_BLOB overrides CURLOPT_CAINFO */
    (ca_info_blob ? NULL : conn_config->CAfile);
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURLOPT_CAINFO_BLOB`

```
  const char * const ssl_cafile =
    /* CURLOPT_CAINFO_BLOB overrides CURLOPT_CAINFO */
    (ca_info_blob ? NULL : conn_config->CAfile);
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURLOPT_SSLVERSION`

```
  if(result) {
    failf(data, "unsupported min version passed via CURLOPT_SSLVERSION");
    return result;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURLSSLBACKEND_MBEDTLS`

```
const struct Curl_ssl Curl_ssl_mbedtls = {
  { CURLSSLBACKEND_MBEDTLS, "mbedtls" }, /* info */

```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURL_DISABLE_PROXY`

```
  const mbedtls_x509_crt *peercert;
#ifndef CURL_DISABLE_PROXY
  const char * const pinnedpubkey = Curl_ssl_cf_is_proxy(cf)?
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
{
#ifndef CURL_DISABLE_VERBOSE_STRINGS
  const bool show_verbose_server_cert = data->set.verbose;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURL_SOCKET_BAD`

```
      curl_socket_t writefd = (connssl->io_need & CURL_SSL_IO_NEED_SEND)?
                              sockfd:CURL_SOCKET_BAD;
      curl_socket_t re...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURL_SSLVERSION_DEFAULT`

```
  switch(ssl_version) {
    case CURL_SSLVERSION_DEFAULT:
    case CURL_SSLVERSION_TLSv1:
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURL_SSLVERSION_MAX_DEFAULT`

```
    case CURL_SSLVERSION_MAX_NONE:
    case CURL_SSLVERSION_MAX_DEFAULT:
#ifdef TLS13_SUPPORT
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURL_SSLVERSION_MAX_NONE`

```
  switch(ssl_version_max) {
    case CURL_SSLVERSION_MAX_NONE:
    case CURL_SSLVERSION_MAX_DEFAULT:
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURL_SSLVERSION_MAX_TLSv1_2`

```
#else
      ssl_version_max = CURL_SSLVERSION_MAX_TLSv1_2;
#endif
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURL_SSLVERSION_MAX_TLSv1_3`

```
#ifdef TLS13_SUPPORT
      ssl_version_max = CURL_SSLVERSION_MAX_TLSv1_3;
#else
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURL_SSLVERSION_SSLv2`

```

  if((conn_config->version == CURL_SSLVERSION_SSLv2) ||
     (conn_config->version == CURL_SSLVERSION_SSLv3)) {
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURL_SSLVERSION_SSLv3`

```
  if((conn_config->version == CURL_SSLVERSION_SSLv2) ||
     (conn_config->version == CURL_SSLVERSION_SSLv3)) {
    failf(data, "Not supported SSL ver...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURL_SSLVERSION_TLSv1`

```
  switch(version) {
  case CURL_SSLVERSION_TLSv1_0:
  case CURL_SSLVERSION_TLSv1_1:
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURL_SSLVERSION_TLSv1_0`

```
  switch(version) {
  case CURL_SSLVERSION_TLSv1_0:
  case CURL_SSLVERSION_TLSv1_1:
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURL_SSLVERSION_TLSv1_1`

```
  case CURL_SSLVERSION_TLSv1_0:
  case CURL_SSLVERSION_TLSv1_1:
  case CURL_SSLVERSION_TLSv1_2:
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURL_SSLVERSION_TLSv1_2`

```
  case CURL_SSLVERSION_TLSv1_1:
  case CURL_SSLVERSION_TLSv1_2:
    *mbedver = MBEDTLS_SSL_VERSION_TLS1_2;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURL_SSLVERSION_TLSv1_3`

```
    return CURLE_OK;
  case CURL_SSLVERSION_TLSv1_3:
#ifdef TLS13_SUPPORT
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURL_SSL_IO_NEED_NONE`

```

  connssl->io_need = CURL_SSL_IO_NEED_NONE;
  *done = FALSE;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURL_SSL_IO_NEED_RECV`

```
  if(ret == MBEDTLS_ERR_SSL_WANT_READ) {
    connssl->io_need = CURL_SSL_IO_NEED_RECV;
    return CURLE_OK;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURL_SSL_IO_NEED_SEND`

```
  else if(ret == MBEDTLS_ERR_SSL_WANT_WRITE) {
    connssl->io_need = CURL_SSL_IO_NEED_SEND;
    return CURLE_OK;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURL_TRC_CF`

```
  nwritten = Curl_conn_cf_send(cf->next, data, (char *)buf, blen, &result);
  CURL_TRC_CF(data, cf, "mbedtls_bio_cf_out_write(len=%zu) -> %zd, err=%d"...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `CURLcode`

```
  ssize_t nwritten;
  CURLcode result;

```

[↑ Back to docs](mbedtls_c_docs.md)

### `Cert`

```
    if(ret & MBEDTLS_X509_BADCERT_EXPIRED)
      failf(data, "Cert verify failed: BADCERT_EXPIRED");

```

[↑ Back to docs](mbedtls_c_docs.md)

### `Chan`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Hoi-Ho Chan, <hoiho.chan@gmail.com>
 *
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Check`

```

    /* Check if cipher is supported */
    if(id) {
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Connecting`

```

  infof(data, "mbedTLS: Connecting to %s:%d", hostname, connssl->peer.port);

```

[↑ Back to docs](mbedtls_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Hoi-Ho Chan, <hoiho.chan@gmail.com>
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_alpn_set_negotiated`

```

    Curl_alpn_set_negotiated(cf, data, (const unsigned char *)proto,
                             proto? strlen(proto) : 0);
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_alpn_to_proto_str`

```
    }
    Curl_alpn_to_proto_str(&proto, connssl->alpn);
    infof(data, VTLS_INFOF_ALPN_OFFER_1STR, proto.data);
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_cfilter`

```
{
  struct Curl_cfilter *cf = bio;
  struct Curl_easy *data = CF_DATA_CURRENT(cf);
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_cipher_suite_get_str`

```
  else
    return Curl_cipher_suite_get_str(id, buf, buf_size, prefer_rfc);
  return 0;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_cipher_suite_walk_str`

```
{
  uint16_t id = Curl_cipher_suite_walk_str(str, end);
  size_t len = *end - *str;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_conn_cf_get_socket`

```
  struct ssl_connect_data *connssl = cf->ctx;
  curl_socket_t sockfd = Curl_conn_cf_get_socket(cf, data);
  timediff_t timeout_ms;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_conn_cf_recv`

```

  nread = Curl_conn_cf_recv(cf->next, data, (char *)buf, blen, &result);
  CURL_TRC_CF(data, cf, "mbedtls_bio_cf_in_read(len=%zu) -> %zd, err=%d",
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_conn_cf_send`

```

  nwritten = Curl_conn_cf_send(cf->next, data, (char *)buf, blen, &result);
  CURL_TRC_CF(data, cf, "mbedtls_bio_cf_out_write(len=%zu) -> %zd, err=%d...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_easy`

```
{
  struct Curl_easy *data = (struct Curl_easy *)context;
  (void) level;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_extract_certinfo`

```
  end = beg + server_cert->raw.len;
  return Curl_extract_certinfo(data, idx, beg, end);
}
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_mbedtlsthreadlock_lock_function`

```
  /* lock 0 = entropy_init_mutex() */
  Curl_mbedtlsthreadlock_lock_function(0);
  if(entropy_init_initialized == 0) {
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_mbedtlsthreadlock_thread_cleanup`

```
#endif
  (void)Curl_mbedtlsthreadlock_thread_cleanup();
}
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_mbedtlsthreadlock_thread_setup`

```
{
  if(!Curl_mbedtlsthreadlock_thread_setup())
    return 0;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_mbedtlsthreadlock_unlock_function`

```
  }
  Curl_mbedtlsthreadlock_unlock_function(0);
}
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_memdup0`

```
       extra memory here. */
    unsigned char *newblob = Curl_memdup0(ca_info_blob->data,
                                          ca_info_blob->len...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_none_cert_status_request`

```
  mbedtls_random,                   /* random */
  Curl_none_cert_status_request,    /* cert_status_request */
  mbedtls_connect,                  /* ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_none_check_cxn`

```
  mbedtls_version,                  /* version */
  Curl_none_check_cxn,              /* check_cxn */
  mbedtls_shutdown,                 /* shutdown ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_none_engines_list`

```
  Curl_none_set_engine_default,     /* set_engine_default */
  Curl_none_engines_list,           /* engines_list */
  Curl_none_false_start,          ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_none_false_start`

```
  Curl_none_engines_list,           /* engines_list */
  Curl_none_false_start,            /* false_start */
  mbedtls_sha256sum,                /* sh...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_none_set_engine`

```
  mbedtls_close_all,                /* close_all */
  Curl_none_set_engine,             /* set_engine */
  Curl_none_set_engine_default,     /* set_en...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_none_set_engine_default`

```
  Curl_none_set_engine,             /* set_engine */
  Curl_none_set_engine_default,     /* set_engine_default */
  Curl_none_engines_list,           ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_pin_peer_pubkey`

```
    /* mbedtls_pk_write_pubkey_der writes data at the end of the buffer. */
    result = Curl_pin_peer_pubkey(data,
                                  ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_safefree`

```
#endif
    Curl_safefree(backend->ciphersuites);
    mbedtls_ssl_config_free(&backend->config);
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_socket_check`

```

      what = Curl_socket_check(readfd, CURL_SOCKET_BAD, writefd,
                               nonblocking ? 0 : timeout_ms);
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_ssl`

```
    (struct mbed_ssl_backend_data *)connssl->backend;
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
#if MBEDTLS_VERSI...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_ssl_adjust_pollset`

```
  mbedtls_connect_nonblocking,      /* connect_nonblocking */
  Curl_ssl_adjust_pollset,          /* adjust_pollset */
  mbedtls_get_internals,       ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_ssl_cf_get_config`

```
  const struct curl_blob *ca_info_blob = conn_config->ca_info_blob;
  struct ssl_config_data *ssl_config = Curl_ssl_cf_get_config(cf, data);
  const c...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_ssl_cf_get_primary_config`

```
    (struct mbed_ssl_backend_data *)connssl->backend;
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
#if MBEDTLS_VERSI...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_ssl_cf_is_proxy`

```
#ifndef CURL_DISABLE_PROXY
  const char * const pinnedpubkey = Curl_ssl_cf_is_proxy(cf)?
    data->set.str[STRING_SSL_PINNEDPUBLICKEY_PROXY]:
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_ssl_getsessionid`

```
    Curl_ssl_sessionid_lock(data);
    if(!Curl_ssl_getsessionid(cf, data, &connssl->peer, &old_session, NULL)) {
      ret = mbedtls_ssl_set_session(...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_ssl_init_certinfo`

```
  count = count_server_cert(peercert);
  result = Curl_ssl_init_certinfo(data, count);
  for(i = 0 ; !result && peercert ; i++) {
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_ssl_mbedtls`

```

const struct Curl_ssl Curl_ssl_mbedtls = {
  { CURLSSLBACKEND_MBEDTLS, "mbedtls" }, /* info */
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_ssl_sessionid_lock`

```

    Curl_ssl_sessionid_lock(data);
    if(!Curl_ssl_getsessionid(cf, data, &connssl->peer, &old_session, NULL)) {
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_ssl_sessionid_unlock`

```
      if(ret) {
        Curl_ssl_sessionid_unlock(data);
        failf(data, "mbedtls_ssl_set_session returned -0x%x", -ret);
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_ssl_set_sessionid`

```
    Curl_ssl_sessionid_lock(data);
    retcode = Curl_ssl_set_sessionid(cf, data, &connssl->peer,
                                     our_ssl_session...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Curl_timeleft`

```
    /* Find out how much more time we are allowed */
    timeout_ms = Curl_timeleft(data, NULL, TRUE);

```

[↑ Back to docs](mbedtls_c_docs.md)

### `ca_info_blob`

```
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  const struct curl_blob *ca_info_blob = conn_config->ca_info_blob;
  s...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `cacert`

```
  mbedtls_ssl_context ssl;
  mbedtls_x509_crt cacert;
  mbedtls_x509_crt clicert;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `cache`

```

  /* Check if there is a cached ID we can/should use here! */
  if(ssl_config->primary.cache_session) {
```

[↑ Back to docs](mbedtls_c_docs.md)

### `cache_session`

```
  /* Check if there is a cached ID we can/should use here! */
  if(ssl_config->primary.cache_session) {
    void *old_session = NULL;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `cached`

```

  /* Check if there is a cached ID we can/should use here! */
  if(ssl_config->primary.cache_session) {
```

[↑ Back to docs](mbedtls_c_docs.md)

### `call`

```
 * Source file for all mbedTLS-specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
 *
```

[↑ Back to docs](mbedtls_c_docs.md)

### `callback`

```
     * anchors. We override this questionable change by installing our
     * own verify callback that clears all errors. */
    mbedtls_ssl_conf_veri...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `caller`

```

    /* Run transaction, and return to the caller if it failed or if
     * this connection is part of a multi handle and this loop would
```

[↑ Back to docs](mbedtls_c_docs.md)

### `calloc`

```

    p = calloc(1, sizeof(*p));

```

[↑ Back to docs](mbedtls_c_docs.md)

### `can`

```

    /* No duplicates allowed (so selected cannot overflow) */
    for(i = 0; i < count && selected[i] != id; i++);
```

[↑ Back to docs](mbedtls_c_docs.md)

### `cannot`

```

    /* No duplicates allowed (so selected cannot overflow) */
    for(i = 0; i < count && selected[i] != id; i++);
```

[↑ Back to docs](mbedtls_c_docs.md)

### `case`

```
#include "cipher_suite.h"
#include "strcase.h"
#include "urldata.h"
```

[↑ Back to docs](mbedtls_c_docs.md)

### `catches`

```
    return 0;
  /* OpenSSL catches this case, so should we. */
  if(!buf)
```

[↑ Back to docs](mbedtls_c_docs.md)

### `cert`

```
  mbedtls_ssl_context ssl;
  mbedtls_x509_crt cacert;
  mbedtls_x509_crt clicert;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `cert_blob`

```
  char * const ssl_cert = ssl_config->primary.clientcert;
  const struct curl_blob *ssl_cert_blob = ssl_config->primary.cert_blob;
  const char * cons...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `cert_status_request`

```
  mbedtls_random,                   /* random */
  Curl_none_cert_status_request,    /* cert_status_request */
  mbedtls_connect,                  /* ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `certificate`

```

  /* Load the client certificate */
  mbedtls_x509_crt_init(&backend->clicert);
```

[↑ Back to docs](mbedtls_c_docs.md)

### `certinfo`

```
  end = beg + server_cert->raw.len;
  return Curl_extract_certinfo(data, idx, beg, end);
}
```

[↑ Back to docs](mbedtls_c_docs.md)

### `chan`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Hoi-Ho Chan, <hoiho.chan@gmail.com>
 *
```

[↑ Back to docs](mbedtls_c_docs.md)

### `chance`

```

  /* give application a chance to interfere with mbedTLS set up. */
  if(data->set.ssl.fsslctx) {
```

[↑ Back to docs](mbedtls_c_docs.md)

### `change`

```
  if(!verifypeer) {
    /* Default verify behaviour changed in mbedtls v3.6.0 with TLS v1.3.
     * On 1.3 connections, the handshake fails by default...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `changed`

```
  if(!verifypeer) {
    /* Default verify behaviour changed in mbedtls v3.6.0 with TLS v1.3.
     * On 1.3 connections, the handshake fails by default...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `char`

```
#ifdef HAS_ALPN
  const char *protocols[3];
#endif
```

[↑ Back to docs](mbedtls_c_docs.md)

### `check`

```
                              connssl->peer.sni : connssl->peer.hostname)) {
    /* mbedtls_ssl_set_hostname() sets the name to use in CN/SAN checks a...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `check_cxn`

```
  mbedtls_version,                  /* version */
  Curl_none_check_cxn,              /* check_cxn */
  mbedtls_shutdown,                 /* shutdown ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `checks`

```
                              connssl->peer.sni : connssl->peer.hostname)) {
    /* mbedtls_ssl_set_hostname() sets the name to use in CN/SAN checks a...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `cipher`

```

#include "cipher_suite.h"
#include "strcase.h"
```

[↑ Back to docs](mbedtls_c_docs.md)

### `cipher_id`

```
    char cipher_str[64];
    uint16_t cipher_id;
    cipher_id = (uint16_t)
```

[↑ Back to docs](mbedtls_c_docs.md)

### `cipher_list`

```

  if(conn_config->cipher_list) {
    CURLcode result = mbed_set_selected_ciphers(data, backend,
```

[↑ Back to docs](mbedtls_c_docs.md)

### `cipher_str`

```
  {
    char cipher_str[64];
    uint16_t cipher_id;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `cipher_suite`

```

#include "cipher_suite.h"
#include "strcase.h"
```

[↑ Back to docs](mbedtls_c_docs.md)

### `ciphers`

```
#endif
  int *ciphersuites;
  BIT(initialized); /* mbedtls_ssl_context is initialized */
```

[↑ Back to docs](mbedtls_c_docs.md)

### `ciphersuites`

```
#endif
  int *ciphersuites;
  BIT(initialized); /* mbedtls_ssl_context is initialized */
```

[↑ Back to docs](mbedtls_c_docs.md)

### `cleanup`

```

static void entropy_cleanup_mutex(mbedtls_entropy_context *ctx)
{
```

[↑ Back to docs](mbedtls_c_docs.md)

### `clear`

```
  (void)depth;
  /* we clear any faults the mbedtls' own verification found.
   * See <https://github.com/Mbed-TLS/mbedtls/issues/9210> */
```

[↑ Back to docs](mbedtls_c_docs.md)

### `clears`

```
     * anchors. We override this questionable change by installing our
     * own verify callback that clears all errors. */
    mbedtls_ssl_conf_veri...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `clicert`

```
  mbedtls_x509_crt cacert;
  mbedtls_x509_crt clicert;
#ifdef MBEDTLS_X509_CRL_PARSE_C
```

[↑ Back to docs](mbedtls_c_docs.md)

### `client`

```
  const char * const ssl_capath = conn_config->CApath;
  char * const ssl_cert = ssl_config->primary.clientcert;
  const struct curl_blob *ssl_cert_bl...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `clientcert`

```
  const char * const ssl_capath = conn_config->CApath;
  char * const ssl_cert = ssl_config->primary.clientcert;
  const struct curl_blob *ssl_cert_bl...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `clone`

```
    }
    /* this function does not clone the protocols array, which is why we need
       to keep it around */
```

[↑ Back to docs](mbedtls_c_docs.md)

### `close`

```

static void mbedtls_close_all(struct Curl_easy *data)
{
```

[↑ Back to docs](mbedtls_c_docs.md)

### `close_all`

```

static void mbedtls_close_all(struct Curl_easy *data)
{
```

[↑ Back to docs](mbedtls_c_docs.md)

### `close_one`

```
  mbedtls_get_internals,            /* get_internals */
  mbedtls_close,                    /* close_one */
  mbedtls_close_all,                /* clo...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `closed`

```
        break;
      case MBEDTLS_ERR_SSL_PEER_CLOSE_NOTIFY: /* server also closed */
        *done = TRUE;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `code`

```
/*
 * Source file for all mbedTLS-specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
```

[↑ Back to docs](mbedtls_c_docs.md)

### `collect_server_cert`

```

static CURLcode collect_server_cert_single(struct Curl_easy *data,
                                           const mbedtls_x509_crt *server_cert,
```

[↑ Back to docs](mbedtls_c_docs.md)

### `collect_server_cert_single`

```

static CURLcode collect_server_cert_single(struct Curl_easy *data,
                                           const mbedtls_x509_crt *server_cert,
```

[↑ Back to docs](mbedtls_c_docs.md)

### `com`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Hoi-Ho Chan, <hoiho.chan@gmail.com>
 *
```

[↑ Back to docs](mbedtls_c_docs.md)

### `coming`

```
  if(ret > 0) {
    /* still data coming in? */
    CURL_TRC_CF(data, cf, "mbedtls_shutdown, still getting data");
```

[↑ Back to docs](mbedtls_c_docs.md)

### `complete`

```
    mbed_cipher_suite_get_str(cipher_id, cipher_str, sizeof(cipher_str), true);
    infof(data, "mbedTLS: Handshake complete, cipher is %s", cipher_st...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `completed`

```
     * execute again. This permits the owner of a multi handle to
     * abort a connection attempt before step2 has completed while
     * ensuring t...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `config`

```
  mbedtls_pk_context pk;
  mbedtls_ssl_config config;
#ifdef HAS_ALPN
```

[↑ Back to docs](mbedtls_c_docs.md)

### `configuration`

```
  /* mbedtls_ssl_conf_ciphersuites(): The ciphersuites array is not copied.
     It must remain valid for the lifetime of the SSL configuration */
  b...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `conn_config`

```
    (struct mbed_ssl_backend_data *)connssl->backend;
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
#if MBEDTLS_VERSI...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `connect`

```
#include "parsedate.h"
#include "connect.h" /* for the connect timeout */
#include "select.h"
```

[↑ Back to docs](mbedtls_c_docs.md)

### `connect_nonblocking`

```

static CURLcode mbedtls_connect_nonblocking(struct Curl_cfilter *cf,
                                            struct Curl_easy *data,
```

[↑ Back to docs](mbedtls_c_docs.md)

### `connected`

```
  connssl->connecting_state = ssl_connect_3;
  infof(data, "SSL connected");

```

[↑ Back to docs](mbedtls_c_docs.md)

### `connecting_state`

```

  connssl->connecting_state = ssl_connect_2;

```

[↑ Back to docs](mbedtls_c_docs.md)

### `connection`

```
    /* Default verify behaviour changed in mbedtls v3.6.0 with TLS v1.3.
     * On 1.3 connections, the handshake fails by default without trust
     ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `connections`

```
    /* Default verify behaviour changed in mbedtls v3.6.0 with TLS v1.3.
     * On 1.3 connections, the handshake fails by default without trust
     ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `connects`

```
    /* mbedtls_ssl_set_hostname() sets the name to use in CN/SAN checks and
       the name to set in the SNI extension. So even if curl connects to a...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `connssl`

```
{
  struct ssl_connect_data *connssl = cf->ctx;
  struct mbed_ssl_backend_data *backend =
```

[↑ Back to docs](mbedtls_c_docs.md)

### `const`

```
#ifdef HAS_ALPN
  const char *protocols[3];
#endif
```

[↑ Back to docs](mbedtls_c_docs.md)

### `context`

```
struct mbed_ssl_backend_data {
  mbedtls_ctr_drbg_context ctr_drbg;
  mbedtls_entropy_context entropy;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `continue`

```
              (int) (end - ptr), ptr);
      continue;
    }
```

[↑ Back to docs](mbedtls_c_docs.md)

### `copied`

```

  /* mbedtls_ssl_conf_ciphersuites(): The ciphersuites array is not copied.
     It must remain valid for the lifetime of the SSL configuration */
```

[↑ Back to docs](mbedtls_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mbedtls_c_docs.md)

### `copying`

```
#endif
      failf(data, "Failed copying peer certificate");
      result = CURLE_SSL_PINNEDPUBKEYNOTMATCH;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mbedtls_c_docs.md)

### `could`

```
  else if(ret == MBEDTLS_ERR_X509_CERT_VERIFY_FAILED) {
    failf(data, "peer certificate could not be verified");
    return CURLE_PEER_FAILED_VERIFI...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `count`

```
    if(len && (line[len - 1] == '\n'))
      /* discount any trailing newline */
      len--;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `count_server_cert`

```

static int count_server_cert(const mbedtls_x509_crt *peercert)
{
```

[↑ Back to docs](mbedtls_c_docs.md)

### `crl`

```
#ifdef MBEDTLS_X509_CRL_PARSE_C
  mbedtls_x509_crl crl;
#endif
```

[↑ Back to docs](mbedtls_c_docs.md)

### `crt`

```
  mbedtls_ssl_context ssl;
  mbedtls_x509_crt cacert;
  mbedtls_x509_crt clicert;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `ctr_drbg`

```
#include <mbedtls/entropy.h>
#include <mbedtls/ctr_drbg.h>
#include <mbedtls/sha256.h>
```

[↑ Back to docs](mbedtls_c_docs.md)

### `ctr_entropy`

```
  char errorbuf[128];
  mbedtls_entropy_context ctr_entropy;
  mbedtls_ctr_drbg_context ctr_drbg;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `ctx`

```

static void entropy_init_mutex(mbedtls_entropy_context *ctx)
{
```

[↑ Back to docs](mbedtls_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mbedtls_c_docs.md)

### `curl_blob`

```
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  const struct curl_blob *ca_info_blob = conn_config->ca_info_blob;
  s...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](mbedtls_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](mbedtls_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](mbedtls_c_docs.md)

### `curl_socket_t`

```
  struct ssl_connect_data *connssl = cf->ctx;
  curl_socket_t sockfd = Curl_conn_cf_get_socket(cf, data);
  timediff_t timeout_ms;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `curlcode`

```
                         const void *mem, size_t len,
                         CURLcode *curlcode)
{
```

[↑ Back to docs](mbedtls_c_docs.md)

### `curve`

```
  0xFFFFFFF, /* Any PK alg    */
  0xFFFFFFF, /* Any curve     */
  1024,      /* RSA min key len */
```

[↑ Back to docs](mbedtls_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(data);
  if(!data)
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Hoi-Ho Chan, <hoiho.chan@gmail.com>
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Default`

```
  if(!verifypeer) {
    /* Default verify behaviour changed in mbedtls v3.6.0 with TLS v1.3.
     * On 1.3 connections, the handshake fails by default...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Define`

```

/* Define this to enable lots of debugging for mbedTLS */
/* #define MBEDTLS_DEBUG */
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Disable`

```
/* mbedTLS (as of v3.5.1) has a duplicate function declaration
   in its public headers. Disable the warning that detects it. */
#pragma GCC diagnosti...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Dumping`

```
    if(mbedtls_x509_crt_info(buffer, bufsize, "* ", peercert) > 0)
      infof(data, "Dumping cert info: %s", buffer);
    else
```

[↑ Back to docs](mbedtls_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Hoi-Ho Chan, <hoiho.chan@gmail.com>
```

[↑ Back to docs](mbedtls_c_docs.md)

### `data`

```
#include "strcase.h"
#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](mbedtls_c_docs.md)

### `data_pending`

```

static bool mbedtls_data_pending(struct Curl_cfilter *cf,
                                 const struct Curl_easy *data)
```

[↑ Back to docs](mbedtls_c_docs.md)

### `debug`

```

/* Define this to enable lots of debugging for mbedTLS */
/* #define MBEDTLS_DEBUG */
```

[↑ Back to docs](mbedtls_c_docs.md)

### `debugging`

```

/* Define this to enable lots of debugging for mbedTLS */
/* #define MBEDTLS_DEBUG */
```

[↑ Back to docs](mbedtls_c_docs.md)

### `declaration`

```
#pragma GCC diagnostic push
/* mbedTLS (as of v3.5.1) has a duplicate function declaration
   in its public headers. Disable the warning that detects ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `decls`

```
   in its public headers. Disable the warning that detects it. */
#pragma GCC diagnostic ignored "-Wredundant-decls"
#endif
```

[↑ Back to docs](mbedtls_c_docs.md)

### `decrypted`

```
  NULL,                             /* disassociate_connection */
  mbed_recv,                        /* recv decrypted data */
  mbed_send,          ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `default`

```
  mbedtls_ssl_config_init(&backend->config);
  ret = mbedtls_ssl_config_defaults(&backend->config,
                                    MBEDTLS_SSL_IS_...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `define`

```
/* Define this to enable lots of debugging for mbedTLS */
/* #define MBEDTLS_DEBUG */

```

[↑ Back to docs](mbedtls_c_docs.md)

### `defined`

```
/* apply threading? */
#if (defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)) || \
    defined(_WIN32)
```

[↑ Back to docs](mbedtls_c_docs.md)

### `delete`

```

    /* If there is already a matching session in the cache, delete it */
    Curl_ssl_sessionid_lock(data);
```

[↑ Back to docs](mbedtls_c_docs.md)

### `depth`

```
static int mbed_no_verify(void *udata, mbedtls_x509_crt *crt,
                          int depth, uint32_t *flags)
{
```

[↑ Back to docs](mbedtls_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mbedtls_c_docs.md)

### `detects`

```
/* mbedTLS (as of v3.5.1) has a duplicate function declaration
   in its public headers. Disable the warning that detects it. */
#pragma GCC diagnosti...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `determine`

```
/* See https://web.archive.org/web/20200921194007/tls.mbed.org/discussions/
   generic/howto-determine-exact-buffer-len-for-mbedtls_pk_write_pubkey_de...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `diagnostic`

```
#ifdef __GNUC__
#pragma GCC diagnostic push
/* mbedTLS (as of v3.5.1) has a duplicate function declaration
```

[↑ Back to docs](mbedtls_c_docs.md)

### `different`

```
{
  /* TODO: explain this for different mbedtls 2.x vs 3 version */
  (void)sha256len;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `disabled`

```
  if(!conn_config->verifyhost)
    /* Ignore hostname errors if verifyhost is disabled */
    ret &= ~MBEDTLS_X509_BADCERT_CN_MISMATCH;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `disassociate_connection`

```
  NULL,                             /* associate_connection */
  NULL,                             /* disassociate_connection */
  mbed_recv,         ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `discount`

```
    if(len && (line[len - 1] == '\n'))
      /* discount any trailing newline */
      len--;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `discussions`

```

/* See https://web.archive.org/web/20200921194007/tls.mbed.org/discussions/
   generic/howto-determine-exact-buffer-len-for-mbedtls_pk_write_pubkey_d...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mbedtls_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mbedtls_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mbedtls_c_docs.md)

### `does`

```
    }
    /* this function does not clone the protocols array, which is why we need
       to keep it around */
```

[↑ Back to docs](mbedtls_c_docs.md)

### `done`

```

  connssl->connecting_state = ssl_connect_done;

```

[↑ Back to docs](mbedtls_c_docs.md)

### `due`

```
#endif
      failf(data, "Failed due to missing peer certificate");
      return CURLE_SSL_PINNEDPUBKEYNOTMATCH;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `dump`

```
    else
      infof(data, "Unable to dump certificate information");

```

[↑ Back to docs](mbedtls_c_docs.md)

### `duplicate`

```
#pragma GCC diagnostic push
/* mbedTLS (as of v3.5.1) has a duplicate function declaration
   in its public headers. Disable the warning that detects ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `duplicates`

```

    /* No duplicates allowed (so selected cannot overflow) */
    for(i = 0; i < count && selected[i] != id; i++);
```

[↑ Back to docs](mbedtls_c_docs.md)


## E

### `EAGAIN`

```
    /* This seems to be a bug in mbedTLS TLSv1.3 where it reports
     * WANT_READ, but has not encountered an EAGAIN. */
    if(ret == MBEDTLS_ERR_SS...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `ECP_PUB_DER_MAX_BYTES`

```
#define RSA_PUB_DER_MAX_BYTES   (38 + 2 * MBEDTLS_MPI_MAX_SIZE)
#define ECP_PUB_DER_MAX_BYTES   (30 + 2 * MBEDTLS_ECP_MAX_BYTES)

```

[↑ Back to docs](mbedtls_c_docs.md)

### `Error`

```
      mbedtls_strerror(ret, errorbuf, sizeof(errorbuf));
      failf(data, "Error importing ca cert blob - mbedTLS: (-0x%04X) %s",
            -ret, e...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mbedtls_c_docs.md)

### `elif`

```
#endif
#elif MBEDTLS_VERSION_NUMBER >= 0x03000000
  int mbedtls_ver_min = MBEDTLS_SSL_MINOR_VERSION_3;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `else`

```
#include <mbedtls/net_sockets.h>
#else
#include <mbedtls/net.h>
```

[↑ Back to docs](mbedtls_c_docs.md)

### `enable`

```

/* Define this to enable lots of debugging for mbedTLS */
/* #define MBEDTLS_DEBUG */
```

[↑ Back to docs](mbedtls_c_docs.md)

### `encountered`

```
    /* This seems to be a bug in mbedTLS TLSv1.3 where it reports
     * WANT_READ, but has not encountered an EAGAIN. */
    if(ret == MBEDTLS_ERR_SS...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `encrypt`

```
  mbed_recv,                        /* recv decrypted data */
  mbed_send,                        /* send data to encrypt */
};
```

[↑ Back to docs](mbedtls_c_docs.md)

### `end`

```
#pragma GCC diagnostic ignored "-Wredundant-decls"
#endif

```

[↑ Back to docs](mbedtls_c_docs.md)

### `endif`

```
#pragma GCC diagnostic ignored "-Wredundant-decls"
#endif

```

[↑ Back to docs](mbedtls_c_docs.md)

### `engines_list`

```
  Curl_none_set_engine_default,     /* set_engine_default */
  Curl_none_engines_list,           /* engines_list */
  Curl_none_false_start,          ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `ensuring`

```
     * abort a connection attempt before step2 has completed while
     * ensuring that a client using select() or epoll() will always
     * have a v...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `entries`

```
    for(i = 0; i < connssl->alpn->count; ++i) {
      backend->protocols[i] = connssl->alpn->entries[i];
    }
```

[↑ Back to docs](mbedtls_c_docs.md)

### `entropy`

```
#include <mbedtls/error.h>
#include <mbedtls/entropy.h>
#include <mbedtls/ctr_drbg.h>
```

[↑ Back to docs](mbedtls_c_docs.md)

### `entropy_cleanup_mutex`

```

static void entropy_cleanup_mutex(mbedtls_entropy_context *ctx)
{
```

[↑ Back to docs](mbedtls_c_docs.md)

### `entropy_func_mutex`

```

static int entropy_func_mutex(void *data, unsigned char *output, size_t len)
{
```

[↑ Back to docs](mbedtls_c_docs.md)

### `entropy_init_initialized`

```

static int entropy_init_initialized = 0;

```

[↑ Back to docs](mbedtls_c_docs.md)

### `entropy_init_mutex`

```

static void entropy_init_mutex(mbedtls_entropy_context *ctx)
{
```

[↑ Back to docs](mbedtls_c_docs.md)

### `epoll`

```
     * abort a connection attempt before step2 has completed while
     * ensuring that a client using select() or epoll() will always
     * have a v...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `err`

```

#include <mbedtls/error.h>
#include <mbedtls/entropy.h>
```

[↑ Back to docs](mbedtls_c_docs.md)

### `errno`

```
        /* fatal error */
        failf(data, "select/poll on SSL socket, errno: %d", SOCKERRNO);
        return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `error`

```

#include <mbedtls/error.h>
#include <mbedtls/entropy.h>
```

[↑ Back to docs](mbedtls_c_docs.md)

### `errorbuf`

```
  int ret = -1;
  char errorbuf[128];

```

[↑ Back to docs](mbedtls_c_docs.md)

### `errors`

```
     * anchors. We override this questionable change by installing our
     * own verify callback that clears all errors. */
    mbedtls_ssl_conf_veri...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `established`

```

  /* check if the connection has already been established */
  if(ssl_connection_complete == connssl->state) {
```

[↑ Back to docs](mbedtls_c_docs.md)

### `even`

```
    /* Unfortunately, mbedtls_x509_crt_parse() requires the data to be null
       terminated even when provided the exact length, forcing us to waste...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `ever`

```
 * Source file for all mbedTLS-specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
 *
```

[↑ Back to docs](mbedtls_c_docs.md)

### `exact`

```
/* See https://web.archive.org/web/20200921194007/tls.mbed.org/discussions/
   generic/howto-determine-exact-buffer-len-for-mbedtls_pk_write_pubkey_de...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `execute`

```
     * this connection is part of a multi handle and this loop would
     * execute again. This permits the owner of a multi handle to
     * abort a ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `expecting`

```

    /* if ssl is expecting something, check if it is available. */
    if(connssl->io_need) {
```

[↑ Back to docs](mbedtls_c_docs.md)

### `experimental`

```

/* TLS_ECJPAKE_WITH_AES_128_CCM_8 (0xC0FF) is marked experimental
   in mbedTLS. The number is not reserved by IANA nor is the
```

[↑ Back to docs](mbedtls_c_docs.md)

### `explain`

```
{
  /* TODO: explain this for different mbedtls 2.x vs 3 version */
  (void)sha256len;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mbedtls_c_docs.md)

### `extension`

```
    /* mbedtls_ssl_set_hostname() sets the name to use in CN/SAN checks and
       the name to set in the SNI extension. So even if curl connects to a...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `extra`

```
       terminated even when provided the exact length, forcing us to waste
       extra memory here. */
    unsigned char *newblob = Curl_memdup0(ca_i...
```

[↑ Back to docs](mbedtls_c_docs.md)


## F

### `FALSE`

```
  connssl->io_need = CURL_SSL_IO_NEED_NONE;
  *done = FALSE;

```

[↑ Back to docs](mbedtls_c_docs.md)

### `Failed`

```
       host specified as an IP address, this function must be used. */
    failf(data, "Failed to set SNI");
    return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Find`

```
  if(ssl_connect_1 == connssl->connecting_state) {
    /* Find out how much more time we are allowed */
    timeout_ms = Curl_timeleft(data, NULL, TRU...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `f_name`

```
#ifdef MBEDTLS_DEBUG
static void mbed_debug(void *context, int level, const char *f_name,
                       int line_nb, const char *line)
```

[↑ Back to docs](mbedtls_c_docs.md)

### `failed`

```
  if(ret) {
    failf(data, "mbedTLS: ssl_config failed");
    return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `failf`

```
  if(result) {
    failf(data, "unsupported min version passed via CURLOPT_SSLVERSION");
    return result;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `fails`

```
    /* Default verify behaviour changed in mbedtls v3.6.0 with TLS v1.3.
     * On 1.3 connections, the handshake fails by default without trust
     ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `failure`

```
#else
  /* returns 0 on success, otherwise failure */
#if MBEDTLS_VERSION_NUMBER >= 0x03000000
```

[↑ Back to docs](mbedtls_c_docs.md)

### `false`

```
#else
  const bool show_verbose_server_cert = false;
#endif
```

[↑ Back to docs](mbedtls_c_docs.md)

### `false_start`

```
  Curl_none_engines_list,           /* engines_list */
  Curl_none_false_start,            /* false_start */
  mbedtls_sha256sum,                /* sh...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `fatal`

```
      if(what < 0) {
        /* fatal error */
        failf(data, "select/poll on SSL socket, errno: %d", SOCKERRNO);
```

[↑ Back to docs](mbedtls_c_docs.md)

### `faults`

```
  (void)depth;
  /* we clear any faults the mbedtls' own verification found.
   * See <https://github.com/Mbed-TLS/mbedtls/issues/9210> */
```

[↑ Back to docs](mbedtls_c_docs.md)

### `fdset`

```
     * ensuring that a client using select() or epoll() will always
     * have a valid fdset to wait on.
     */
```

[↑ Back to docs](mbedtls_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mbedtls_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](mbedtls_c_docs.md)

### `filesystem`

```
#else
    failf(data, "mbedtls: functions that use the filesystem not built in");
    return CURLE_NOT_BUILT_IN;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `flags`

```
static int mbed_no_verify(void *udata, mbedtls_x509_crt *crt,
                          int depth, uint32_t *flags)
{
```

[↑ Back to docs](mbedtls_c_docs.md)

### `for`

```
/*
 * Source file for all mbedTLS-specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
```

[↑ Back to docs](mbedtls_c_docs.md)

### `forcing`

```
    /* Unfortunately, mbedtls_x509_crt_parse() requires the data to be null
       terminated even when provided the exact length, forcing us to waste...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `found`

```
  (void)depth;
  /* we clear any faults the mbedtls' own verification found.
   * See <https://github.com/Mbed-TLS/mbedtls/issues/9210> */
```

[↑ Back to docs](mbedtls_c_docs.md)

### `free`

```
  if(entropy_init_initialized == 1) {
    mbedtls_entropy_free(ctx);
    entropy_init_initialized = 0;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `from`

```
{
  /* Hashes from SHA-1 and above */
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_SHA1) |
```

[↑ Back to docs](mbedtls_c_docs.md)

### `fsslctx`

```
  /* give application a chance to interfere with mbedTLS set up. */
  if(data->set.ssl.fsslctx) {
    CURLcode result = (*data->set.ssl.fsslctx)(data,...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `fsslctxp`

```
    CURLcode result = (*data->set.ssl.fsslctx)(data, &backend->config,
                                               data->set.ssl.fsslctxp);
    if(...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `function`

```
 * Source file for all mbedTLS-specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
 *
```

[↑ Back to docs](mbedtls_c_docs.md)

### `functions`

```
 * Source file for all mbedTLS-specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
 *
```

[↑ Back to docs](mbedtls_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](mbedtls_c_docs.md)


## G

### `GCC`

```
#ifdef __GNUC__
#pragma GCC diagnostic push
/* mbedTLS (as of v3.5.1) has a duplicate function declaration
```

[↑ Back to docs](mbedtls_c_docs.md)

### `generic`

```
/* See https://web.archive.org/web/20200921194007/tls.mbed.org/discussions/
   generic/howto-determine-exact-buffer-len-for-mbedtls_pk_write_pubkey_de...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `get_internals`

```

static void *mbedtls_get_internals(struct ssl_connect_data *connssl,
                                   CURLINFO info UNUSED_PARAM)
```

[↑ Back to docs](mbedtls_c_docs.md)

### `getting`

```
    /* still data coming in? */
    CURL_TRC_CF(data, cf, "mbedtls_shutdown, still getting data");
  }
```

[↑ Back to docs](mbedtls_c_docs.md)

### `github`

```
  /* we clear any faults the mbedtls' own verification found.
   * See <https://github.com/Mbed-TLS/mbedtls/issues/9210> */
  *flags = 0;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `give`

```

  /* give application a chance to interfere with mbedTLS set up. */
  if(data->set.ssl.fsslctx) {
```

[↑ Back to docs](mbedtls_c_docs.md)

### `gmail`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Hoi-Ho Chan, <hoiho.chan@gmail.com>
 *
```

[↑ Back to docs](mbedtls_c_docs.md)

### `got`

```
#if defined(MBEDTLS_SSL_RENEGOTIATION)
  mbedtls_ssl_conf_renegotiation(&backend->config,
                                 MBEDTLS_SSL_RENEGOTIATION_E...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `goto`

```
      result = CURLE_OUT_OF_MEMORY;
      goto pinnedpubkey_error;
    }
```

[↑ Back to docs](mbedtls_c_docs.md)


## H

### `HAS_ALPN`

```
#ifdef USE_HTTP2
#  undef HAS_ALPN
#  ifdef MBEDTLS_SSL_ALPN
```

[↑ Back to docs](mbedtls_c_docs.md)

### `HAVE_PTHREAD_H`

```
/* apply threading? */
#if (defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)) || \
    defined(_WIN32)
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Handshake`

```
    mbed_cipher_suite_get_str(cipher_id, cipher_str, sizeof(cipher_str), true);
    infof(data, "mbedTLS: Handshake complete, cipher is %s", cipher_st...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Hashes`

```
{
  /* Hashes from SHA-1 and above */
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_SHA1) |
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Hoi`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Hoi-Ho Chan, <hoiho.chan@gmail.com>
 *
```

[↑ Back to docs](mbedtls_c_docs.md)

### `handle`

```
    /* Run transaction, and return to the caller if it failed or if
     * this connection is part of a multi handle and this loop would
     * execut...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `handshake`

```
    /* Default verify behaviour changed in mbedtls v3.6.0 with TLS v1.3.
     * On 1.3 connections, the handshake fails by default without trust
     ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `has`

```
#pragma GCC diagnostic push
/* mbedTLS (as of v3.5.1) has a duplicate function declaration
   in its public headers. Disable the warning that detects ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Hoi-Ho Chan, <hoiho.chan@gmail.com>
```

[↑ Back to docs](mbedtls_c_docs.md)

### `headers`

```
/* mbedTLS (as of v3.5.1) has a duplicate function declaration
   in its public headers. Disable the warning that detects it. */
#pragma GCC diagnosti...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `here`

```
   cipher suite present in other SSL implementations. Provide
   provisional support for specifying the cipher suite here. */
#ifdef MBEDTLS_TLS_ECJPA...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `hoiho`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Hoi-Ho Chan, <hoiho.chan@gmail.com>
 *
```

[↑ Back to docs](mbedtls_c_docs.md)

### `host`

```
  const char * const ssl_crlfile = ssl_config->primary.CRLfile;
  const char *hostname = connssl->peer.hostname;
  int ret = -1;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `hostname`

```
  const char * const ssl_crlfile = ssl_config->primary.CRLfile;
  const char *hostname = connssl->peer.hostname;
  int ret = -1;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `how`

```
/* See https://web.archive.org/web/20200921194007/tls.mbed.org/discussions/
   generic/howto-determine-exact-buffer-len-for-mbedtls_pk_write_pubkey_de...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `howto`

```
/* See https://web.archive.org/web/20200921194007/tls.mbed.org/discussions/
   generic/howto-determine-exact-buffer-len-for-mbedtls_pk_write_pubkey_de...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mbedtls_c_docs.md)

### `http2`

```

/* ALPN for http2 */
#ifdef USE_HTTP2
```

[↑ Back to docs](mbedtls_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mbedtls_c_docs.md)


## I

### `IANA`

```
/* TLS_ECJPAKE_WITH_AES_128_CCM_8 (0xC0FF) is marked experimental
   in mbedTLS. The number is not reserved by IANA nor is the
   cipher suite present...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Ignore`

```
  if(!conn_config->verifyhost)
    /* Ignore hostname errors if verifyhost is disabled */
    ret &= ~MBEDTLS_X509_BADCERT_CN_MISMATCH;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Informational`

```
   * - 2 State change
   * - 3 Informational
   * - 4 Verbose
```

[↑ Back to docs](mbedtls_c_docs.md)

### `idsize`

```

static void mbedtls_session_free(void *sessionid, size_t idsize)
{
```

[↑ Back to docs](mbedtls_c_docs.md)

### `idx`

```
                                           const mbedtls_x509_crt *server_cert,
                                           int idx)
{
```

[↑ Back to docs](mbedtls_c_docs.md)

### `ifdef`

```

#ifdef USE_MBEDTLS

```

[↑ Back to docs](mbedtls_c_docs.md)

### `ifndef`

```

#ifndef MBEDTLS_ERROR_C
#define mbedtls_strerror(a,b,c) b[0] = 0
```

[↑ Back to docs](mbedtls_c_docs.md)

### `ignored`

```
   in its public headers. Disable the warning that detects it. */
#pragma GCC diagnostic ignored "-Wredundant-decls"
#endif
```

[↑ Back to docs](mbedtls_c_docs.md)

### `implementations`

```
   in mbedTLS. The number is not reserved by IANA nor is the
   cipher suite present in other SSL implementations. Provide
   provisional support for ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mbedtls_c_docs.md)

### `importing`

```
      mbedtls_strerror(ret, errorbuf, sizeof(errorbuf));
      failf(data, "Error importing ca cert blob - mbedTLS: (-0x%04X) %s",
            -ret, e...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](mbedtls_c_docs.md)

### `inet_pton`

```
#include "sendf.h"
#include "inet_pton.h"
#include "mbedtls.h"
```

[↑ Back to docs](mbedtls_c_docs.md)

### `info`

```
      len--;
    infof(data, "%.*s", (int)len, line);
  }
```

[↑ Back to docs](mbedtls_c_docs.md)

### `infof`

```
      len--;
    infof(data, "%.*s", (int)len, line);
  }
```

[↑ Back to docs](mbedtls_c_docs.md)

### `information`

```
    else
      infof(data, "Unable to dump certificate information");

```

[↑ Back to docs](mbedtls_c_docs.md)

### `init`

```
  int *ciphersuites;
  BIT(initialized); /* mbedtls_ssl_context is initialized */
  BIT(sent_shutdown);
```

[↑ Back to docs](mbedtls_c_docs.md)

### `initialized`

```
  int *ciphersuites;
  BIT(initialized); /* mbedtls_ssl_context is initialized */
  BIT(sent_shutdown);
```

[↑ Back to docs](mbedtls_c_docs.md)

### `initializing`

```
/*
 * return 0 error initializing SSL
 * return 1 SSL initialized successfully
```

[↑ Back to docs](mbedtls_c_docs.md)

### `input`

```

static CURLcode mbedtls_sha256sum(const unsigned char *input,
                                  size_t inputlen,
```

[↑ Back to docs](mbedtls_c_docs.md)

### `inputlen`

```
static CURLcode mbedtls_sha256sum(const unsigned char *input,
                                  size_t inputlen,
                                  uns...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `installing`

```
     * On 1.3 connections, the handshake fails by default without trust
     * anchors. We override this questionable change by installing our
     * ...
```

[↑ Back to docs](mbedtls_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mbedtls_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Load`

```

  /* Load the trusted CA */
  mbedtls_x509_crt_init(&backend->cacert);
```

[↑ Back to docs](mbedtls_c_docs.md)


## M

### `MBEDTLS_CTR_DRBG_C`

```
{
#if defined(MBEDTLS_CTR_DRBG_C)
  int ret = -1;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_DEBUG`

```
/* Define this to enable lots of debugging for mbedTLS */
/* #define MBEDTLS_DEBUG */

```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_DEBUG_C`

```
#ifdef MBEDTLS_DEBUG
  /* In order to make that work in mbedtls MBEDTLS_DEBUG_C must be defined. */
  mbedtls_ssl_conf_dbg(&backend->config, mbed_debu...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_ECP_MAX_BYTES`

```
#define RSA_PUB_DER_MAX_BYTES   (38 + 2 * MBEDTLS_MPI_MAX_SIZE)
#define ECP_PUB_DER_MAX_BYTES   (30 + 2 * MBEDTLS_ECP_MAX_BYTES)

```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_ERROR_C`

```

#ifndef MBEDTLS_ERROR_C
#define mbedtls_strerror(a,b,c) b[0] = 0
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_ERR_PK_TYPE_MISMATCH`

```
                     mbedtls_pk_can_do(&backend->pk, MBEDTLS_PK_ECKEY)))
      ret = MBEDTLS_ERR_PK_TYPE_MISMATCH;
  }
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_ERR_SSL_ALLOC_FAILED`

```
    if(ret) {
      if(ret != MBEDTLS_ERR_SSL_ALLOC_FAILED)
        mbedtls_ssl_session_free(our_ssl_sessionid);
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_ERR_SSL_PEER_CLOSE_NOTIFY`

```
        break;
      case MBEDTLS_ERR_SSL_PEER_CLOSE_NOTIFY: /* server also closed */
        *done = TRUE;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_ERR_SSL_RECEIVED_NEW_SESSION_TICKET`

```
#ifdef TLS13_SUPPORT
      || (ret == MBEDTLS_ERR_SSL_RECEIVED_NEW_SESSION_TICKET)
#endif
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_ERR_SSL_WANT_READ`

```
  if(nread < 0 && CURLE_AGAIN == result) {
    nread = MBEDTLS_ERR_SSL_WANT_READ;
  }
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_ERR_SSL_WANT_WRITE`

```
  if(nwritten < 0 && CURLE_AGAIN == result) {
    nwritten = MBEDTLS_ERR_SSL_WANT_WRITE;
  }
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_ERR_X509_CERT_VERIFY_FAILED`

```
  }
  else if(ret == MBEDTLS_ERR_X509_CERT_VERIFY_FAILED) {
    failf(data, "peer certificate could not be verified");
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_FS_IO`

```
  if(ssl_cafile && verifypeer) {
#ifdef MBEDTLS_FS_IO
    ret = mbedtls_x509_crt_parse_file(&backend->cacert, ssl_cafile);
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_HAVEGE_C`

```
  return ret == 0 ? CURLE_OK : CURLE_FAILED_INIT;
#elif defined(MBEDTLS_HAVEGE_C)
  mbedtls_havege_state hs;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_MD_RIPEMD160`

```
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_SHA1) |
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_RIPEMD160) |
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_SHA224) |
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_MD_SHA1`

```
  /* Hashes from SHA-1 and above */
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_SHA1) |
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_RIPEMD160) |
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_MD_SHA224`

```
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_RIPEMD160) |
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_SHA224) |
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_SHA256) |
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_MD_SHA256`

```
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_SHA224) |
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_SHA256) |
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_SHA384) |
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_MD_SHA384`

```
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_SHA256) |
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_SHA384) |
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_SHA512),
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_MD_SHA512`

```
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_SHA384) |
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_SHA512),
  0xFFFFFFF, /* Any PK alg    */
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_MPI_MAX_SIZE`

```
*/
#define RSA_PUB_DER_MAX_BYTES   (38 + 2 * MBEDTLS_MPI_MAX_SIZE)
#define ECP_PUB_DER_MAX_BYTES   (30 + 2 * MBEDTLS_ECP_MAX_BYTES)
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_PK_ECKEY`

```
    if(ret == 0 && !(mbedtls_pk_can_do(&backend->pk, MBEDTLS_PK_RSA) ||
                     mbedtls_pk_can_do(&backend->pk, MBEDTLS_PK_ECKEY)))
     ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_PK_RSA`

```

    if(ret == 0 && !(mbedtls_pk_can_do(&backend->pk, MBEDTLS_PK_RSA) ||
                     mbedtls_pk_can_do(&backend->pk, MBEDTLS_PK_ECKEY)))
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_PRIVATE`

```
#if MBEDTLS_VERSION_NUMBER == 0x03000000
    if(!peercert || !peercert->MBEDTLS_PRIVATE(raw).MBEDTLS_PRIVATE(p) ||
       !peercert->MBEDTLS_PRIVATE(r...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_SSL_ALPN`

```
#  undef HAS_ALPN
#  ifdef MBEDTLS_SSL_ALPN
#    define HAS_ALPN
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_SSL_IS_CLIENT`

```
  ret = mbedtls_ssl_config_defaults(&backend->config,
                                    MBEDTLS_SSL_IS_CLIENT,
                                    M...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_SSL_MAJOR_VERSION_3`

```
#else
  mbedtls_ssl_conf_min_version(&backend->config, MBEDTLS_SSL_MAJOR_VERSION_3,
                               mbedtls_ver_min);
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_SSL_MINOR_VERSION_1`

```
    case CURL_SSLVERSION_TLSv1_0:
      *mbedver = MBEDTLS_SSL_MINOR_VERSION_1;
      return CURLE_OK;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_SSL_MINOR_VERSION_2`

```
    case CURL_SSLVERSION_TLSv1_1:
      *mbedver = MBEDTLS_SSL_MINOR_VERSION_2;
      return CURLE_OK;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_SSL_MINOR_VERSION_3`

```
    case CURL_SSLVERSION_TLSv1_2:
      *mbedver = MBEDTLS_SSL_MINOR_VERSION_3;
      return CURLE_OK;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_SSL_PRESET_DEFAULT`

```
                                    MBEDTLS_SSL_TRANSPORT_STREAM,
                                    MBEDTLS_SSL_PRESET_DEFAULT);
  if(ret) {
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_SSL_PROTO_TLS1_3`

```

#if defined(MBEDTLS_SSL_PROTO_TLS1_3) && MBEDTLS_VERSION_NUMBER >= 0x03060000
#define TLS13_SUPPORT
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_SSL_RENEGOTIATION`

```

#if defined(MBEDTLS_SSL_RENEGOTIATION)
  mbedtls_ssl_conf_renegotiation(&backend->config,
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_SSL_RENEGOTIATION_ENABLED`

```
  mbedtls_ssl_conf_renegotiation(&backend->config,
                                 MBEDTLS_SSL_RENEGOTIATION_ENABLED);
#endif
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_SSL_SESSION_TICKETS`

```

#if defined(MBEDTLS_SSL_SESSION_TICKETS)
  mbedtls_ssl_conf_session_tickets(&backend->config,
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_SSL_SESSION_TICKETS_DISABLED`

```
  mbedtls_ssl_conf_session_tickets(&backend->config,
                                   MBEDTLS_SSL_SESSION_TICKETS_DISABLED);
#endif
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_SSL_TRANSPORT_STREAM`

```
                                    MBEDTLS_SSL_IS_CLIENT,
                                    MBEDTLS_SSL_TRANSPORT_STREAM,
                         ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_SSL_VERIFY_OPTIONAL`

```
  else {
    mbedtls_ssl_conf_authmode(&backend->config, MBEDTLS_SSL_VERIFY_OPTIONAL);
  }
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_SSL_VERIFY_REQUIRED`

```
  if(mbedtls_ver_min == MBEDTLS_SSL_VERSION_TLS1_3) {
    mbedtls_ssl_conf_authmode(&backend->config, MBEDTLS_SSL_VERIFY_REQUIRED);
  }
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_SSL_VERSION_TLS1_2`

```
  case CURL_SSLVERSION_TLSv1_2:
    *mbedver = MBEDTLS_SSL_VERSION_TLS1_2;
    return CURLE_OK;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_SSL_VERSION_TLS1_3`

```
#ifdef TLS13_SUPPORT
    *mbedver = MBEDTLS_SSL_VERSION_TLS1_3;
    return CURLE_OK;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_TLS_ECJPAKE_WITH_AES_128_CCM_8`

```
   provisional support for specifying the cipher suite here. */
#ifdef MBEDTLS_TLS_ECJPAKE_WITH_AES_128_CCM_8
static int
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_VERSION_C`

```
{
#ifdef MBEDTLS_VERSION_C
  /* if mbedtls_version_get_number() is available it is better */
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_VERSION_MAJOR`

```

#if MBEDTLS_VERSION_MAJOR >= 2
#  ifdef MBEDTLS_DEBUG
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_VERSION_NUMBER`

```
#include <mbedtls/version.h>
#if MBEDTLS_VERSION_NUMBER >= 0x02040000
#include <mbedtls/net_sockets.h>
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_VERSION_STRING`

```
#else
  return msnprintf(buffer, size, "mbedTLS/%s", MBEDTLS_VERSION_STRING);
#endif
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_X509_BADCERT_CN_MISMATCH`

```
    /* Ignore hostname errors if verifyhost is disabled */
    ret &= ~MBEDTLS_X509_BADCERT_CN_MISMATCH;

```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_X509_BADCERT_EXPIRED`

```
  if(ret && conn_config->verifypeer) {
    if(ret & MBEDTLS_X509_BADCERT_EXPIRED)
      failf(data, "Cert verify failed: BADCERT_EXPIRED");
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_X509_BADCERT_FUTURE`

```

    else if(ret & MBEDTLS_X509_BADCERT_FUTURE)
      failf(data, "Cert verify failed: BADCERT_FUTURE");
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_X509_BADCERT_NOT_TRUSTED`

```

    else if(ret & MBEDTLS_X509_BADCERT_NOT_TRUSTED)
      failf(data, "Cert verify failed: BADCERT_NOT_TRUSTED");
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_X509_BADCERT_REVOKED`

```

    else if(ret & MBEDTLS_X509_BADCERT_REVOKED)
      failf(data, "Cert verify failed: BADCERT_REVOKED");
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_X509_CRL_PARSE_C`

```
  mbedtls_x509_crt clicert;
#ifdef MBEDTLS_X509_CRL_PARSE_C
  mbedtls_x509_crl crl;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_X509_ID_FLAG`

```
  /* Hashes from SHA-1 and above */
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_SHA1) |
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_RIPEMD160) |
```

[↑ Back to docs](mbedtls_c_docs.md)

### `MBEDTLS_X509_REMOVE_INFO`

```
  if(peercert && data->set.verbose) {
#ifndef MBEDTLS_X509_REMOVE_INFO
    const size_t bufsize = 16384;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Make`

```

    /* Make a copy of our const peercert because mbedtls_pk_write_pubkey_der
       needs a non-const key, for now.
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Mbed`

```
  /* we clear any faults the mbedtls' own verification found.
   * See <https://github.com/Mbed-TLS/mbedtls/issues/9210> */
  *flags = 0;
```

[↑ Back to docs](mbedtls_c_docs.md)


## N

### `NULL`

```
    /* CURLOPT_CAINFO_BLOB overrides CURLOPT_CAINFO */
    (ca_info_blob ? NULL : conn_config->CAfile);
  const bool verifypeer = conn_config->verifyp...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Not`

```
     (conn_config->version == CURL_SSLVERSION_SSLv3)) {
    failf(data, "Not supported SSL version");
    return CURLE_NOT_BUILT_IN;
```

[↑ Back to docs](mbedtls_c_docs.md)


## O

### `OpenSSL`

```
    return 0;
  /* OpenSSL catches this case, so should we. */
  if(!buf)
```

[↑ Back to docs](mbedtls_c_docs.md)


## P

### `PSA_SUCCESS`

```
  ret = psa_crypto_init();
  if(ret != PSA_SUCCESS) {
    mbedtls_strerror(ret, errorbuf, sizeof(errorbuf));
```

[↑ Back to docs](mbedtls_c_docs.md)

### `PUB_DER_MAX_BYTES`

```
*/
#define RSA_PUB_DER_MAX_BYTES   (38 + 2 * MBEDTLS_MPI_MAX_SIZE)
#define ECP_PUB_DER_MAX_BYTES   (30 + 2 * MBEDTLS_ECP_MAX_BYTES)
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Provide`

```
   in mbedTLS. The number is not reserved by IANA nor is the
   cipher suite present in other SSL implementations. Provide
   provisional support for ...
```

[↑ Back to docs](mbedtls_c_docs.md)


## R

### `RECV`

```
  if(ret == MBEDTLS_ERR_SSL_WANT_READ) {
    connssl->io_need = CURL_SSL_IO_NEED_RECV;
    return CURLE_OK;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `RSA`

```
  0xFFFFFFF, /* Any curve     */
  1024,      /* RSA min key len */
};
```

[↑ Back to docs](mbedtls_c_docs.md)

### `RSA_PUB_DER_MAX_BYTES`

```
*/
#define RSA_PUB_DER_MAX_BYTES   (38 + 2 * MBEDTLS_MPI_MAX_SIZE)
#define ECP_PUB_DER_MAX_BYTES   (30 + 2 * MBEDTLS_ECP_MAX_BYTES)
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Reset`

```

  /* Reset our connect state machine */
  connssl->connecting_state = ssl_connect_1;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Run`

```

    /* Run transaction, and return to the caller if it failed or if
     * this connection is part of a multi handle and this loop would
```

[↑ Back to docs](mbedtls_c_docs.md)


## S

### `SAN`

```
                              connssl->peer.sni : connssl->peer.hostname)) {
    /* mbedtls_ssl_set_hostname() sets the name to use in CN/SAN checks a...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `SEND`

```
  else if(ret == MBEDTLS_ERR_SSL_WANT_WRITE) {
    connssl->io_need = CURL_SSL_IO_NEED_SEND;
    return CURLE_OK;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `SHA`

```
{
  /* Hashes from SHA-1 and above */
  MBEDTLS_X509_ID_FLAG(MBEDTLS_MD_SHA1) |
```

[↑ Back to docs](mbedtls_c_docs.md)

### `SNI`

```
    /* mbedtls_ssl_set_hostname() sets the name to use in CN/SAN checks and
       the name to set in the SNI extension. So even if curl connects to a...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `SOCKERRNO`

```
        /* fatal error */
        failf(data, "select/poll on SSL socket, errno: %d", SOCKERRNO);
        return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](mbedtls_c_docs.md)

### `SSL`

```
/*
 * Source file for all mbedTLS-specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
```

[↑ Back to docs](mbedtls_c_docs.md)

### `SSLSUPP_CAINFO_BLOB`

```
  SSLSUPP_CA_PATH |
  SSLSUPP_CAINFO_BLOB |
  SSLSUPP_CERTINFO |
```

[↑ Back to docs](mbedtls_c_docs.md)

### `SSLSUPP_CA_PATH`

```

  SSLSUPP_CA_PATH |
  SSLSUPP_CAINFO_BLOB |
```

[↑ Back to docs](mbedtls_c_docs.md)

### `SSLSUPP_CERTINFO`

```
  SSLSUPP_CAINFO_BLOB |
  SSLSUPP_CERTINFO |
  SSLSUPP_PINNEDPUBKEY |
```

[↑ Back to docs](mbedtls_c_docs.md)

### `SSLSUPP_HTTPS_PROXY`

```
  SSLSUPP_SSL_CTX |
  SSLSUPP_HTTPS_PROXY,

```

[↑ Back to docs](mbedtls_c_docs.md)

### `SSLSUPP_PINNEDPUBKEY`

```
  SSLSUPP_CERTINFO |
  SSLSUPP_PINNEDPUBKEY |
  SSLSUPP_SSL_CTX |
```

[↑ Back to docs](mbedtls_c_docs.md)

### `SSLSUPP_SSL_CTX`

```
  SSLSUPP_PINNEDPUBKEY |
  SSLSUPP_SSL_CTX |
  SSLSUPP_HTTPS_PROXY,
```

[↑ Back to docs](mbedtls_c_docs.md)

### `STRING_SSL_PINNEDPUBLICKEY`

```
  const char * const pinnedpubkey = Curl_ssl_cf_is_proxy(cf)?
    data->set.str[STRING_SSL_PINNEDPUBLICKEY_PROXY]:
    data->set.str[STRING_SSL_PINNED...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `STRING_SSL_PINNEDPUBLICKEY_PROXY`

```
  const char * const pinnedpubkey = Curl_ssl_cf_is_proxy(cf)?
    data->set.str[STRING_SSL_PINNEDPUBLICKEY_PROXY]:
    data->set.str[STRING_SSL_PINNED...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `See`

```

/* See https://web.archive.org/web/20200921194007/tls.mbed.org/discussions/
   generic/howto-determine-exact-buffer-len-for-mbedtls_pk_write_pubkey_d...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Set`

```
                                 MBEDTLS_SSL_MINOR_VERSION_1);
    infof(data, "mbedTLS: Set min SSL version to TLS 1.0");
    break;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Since`

```

  /* SSL should now have started the shutdown from our side. Since it
   * was not complete, we are lacking the close notify from the server. */
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Source`

```
/*
 * Source file for all mbedTLS-specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
```

[↑ Back to docs](mbedtls_c_docs.md)

### `State`

```
   * - 1 Error
   * - 2 State change
   * - 3 Informational
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Hoi-Ho Chan, <hoiho.chan@gmail.com>
```

[↑ Back to docs](mbedtls_c_docs.md)


## T

### `THREADING_SUPPORT`

```
    defined(_WIN32)
#define THREADING_SUPPORT
#endif
```

[↑ Back to docs](mbedtls_c_docs.md)

### `TLS`

```
/*
 * Source file for all mbedTLS-specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
```

[↑ Back to docs](mbedtls_c_docs.md)

### `TLS13_SUPPORT`

```
#if defined(MBEDTLS_SSL_PROTO_TLS1_3) && MBEDTLS_VERSION_NUMBER >= 0x03060000
#define TLS13_SUPPORT
#endif
```

[↑ Back to docs](mbedtls_c_docs.md)

### `TLS_ECJPAKE_WITH_AES_128_CCM_8`

```

/* TLS_ECJPAKE_WITH_AES_128_CCM_8 (0xC0FF) is marked experimental
   in mbedTLS. The number is not reserved by IANA nor is the
```

[↑ Back to docs](mbedtls_c_docs.md)

### `TLSv1`

```
  switch(version) {
  case CURL_SSLVERSION_TLSv1_0:
  case CURL_SSLVERSION_TLSv1_1:
```

[↑ Back to docs](mbedtls_c_docs.md)

### `TODO`

```
{
  /* TODO: explain this for different mbedtls 2.x vs 3 version */
  (void)sha256len;
```

[↑ Back to docs](mbedtls_c_docs.md)

### `TRUE`

```
  mbedtls_ssl_init(&backend->ssl);
  backend->initialized = TRUE;

```

[↑ Back to docs](mbedtls_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mbedtls_c_docs.md)


## U

### `UNUSED_PARAM`

```
                                  unsigned char *sha256sum,
                                  size_t sha256len UNUSED_PARAM)
{
```

[↑ Back to docs](mbedtls_c_docs.md)

### `USE_HTTP2`

```
/* ALPN for http2 */
#ifdef USE_HTTP2
#  undef HAS_ALPN
```

[↑ Back to docs](mbedtls_c_docs.md)

### `USE_MBEDTLS`

```

#ifdef USE_MBEDTLS

```

[↑ Back to docs](mbedtls_c_docs.md)

### `USE_THREADS_POSIX`

```
/* apply threading? */
#if (defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)) || \
    defined(_WIN32)
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Unable`

```
    else
      infof(data, "Unable to dump certificate information");

```

[↑ Back to docs](mbedtls_c_docs.md)

### `Unfortunately`

```
  if(ca_info_blob && verifypeer) {
    /* Unfortunately, mbedtls_x509_crt_parse() requires the data to be null
       terminated even when provided th...
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Unrecognized`

```
  default:
    failf(data, "Unrecognized parameter passed via CURLOPT_SSLVERSION");
    return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](mbedtls_c_docs.md)


## V

### `VTLS_INFOF_ALPN_OFFER_1STR`

```
    Curl_alpn_to_proto_str(&proto, connssl->alpn);
    infof(data, VTLS_INFOF_ALPN_OFFER_1STR, proto.data);
  }
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Verbose`

```
   * - 3 Informational
   * - 4 Verbose
   */
```

[↑ Back to docs](mbedtls_c_docs.md)


## W

### `WANT_READ`

```
  if(nread < 0 && CURLE_AGAIN == result) {
    nread = MBEDTLS_ERR_SSL_WANT_READ;
  }
```

[↑ Back to docs](mbedtls_c_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mbedtls_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mbedtls_c_docs.md)

### `Wredundant`

```
   in its public headers. Disable the warning that detects it. */
#pragma GCC diagnostic ignored "-Wredundant-decls"
#endif
```

[↑ Back to docs](mbedtls_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mbedtls_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
