# Keywords Index: wolfssl.c

**Source:** `third_party/curl/lib/vtls/wolfssl.c`
**Total Keywords:** 500

---


## A

### `AGAIN`

```
  wolfSSL_BIO_clear_retry_flags(bio);
  if(nwritten < 0 && CURLE_AGAIN == result)
    BIO_set_retry_write(bio);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `ALPN`

```

/* HAVE_ALPN is wolfSSL's build time symbol for enabling ALPN in options.h. */
#ifndef HAVE_ALPN
```

[↑ Back to docs](wolfssl_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](wolfssl_c_docs.md)

### `ASN`

```
  if(strcasecompare(type, "DER"))
    return SSL_FILETYPE_ASN1;
  return -1;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `ASN_NO_SIGNER_E`

```
#if LIBWOLFSSL_VERSION_HEX >= 0x02007000 /* 2.7.0 */
    else if(ASN_NO_SIGNER_E == detail) {
      if(conn_config->verifypeer) {
```

[↑ Back to docs](wolfssl_c_docs.md)

### `After`

```
  if(!backend->x509_store_setup) {
    /* After having send off the ClientHello, we prepare the x509
     * store to verify the coming certificate fro...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Availability`

```
/*
 * Availability note:
 * The TLS 1.3 secret callback (wolfSSL_set_tls13_secret_cb) was added in
```

[↑ Back to docs](wolfssl_c_docs.md)

### `abort`

```
  /* Check for a missing master secret and skip logging. That can happen if
   * curl rejects the server certificate and aborts the handshake.
   */
```

[↑ Back to docs](wolfssl_c_docs.md)

### `aborts`

```
  /* Check for a missing master secret and skip logging. That can happen if
   * curl rejects the server certificate and aborts the handshake.
   */
```

[↑ Back to docs](wolfssl_c_docs.md)

### `access`

```
    else if(-1 == detail) {
      /* try access a retry_config ECHConfigList for tracing */
      byte echConfigs[1000];
```

[↑ Back to docs](wolfssl_c_docs.md)

### `actually`

```
   * --enable-all). Failing to perform this check could result in an unusable
   * key log line when TLS 1.3 is actually negotiated. */
  switch(wolfS...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `added`

```
 * Availability note:
 * The TLS 1.3 secret callback (wolfSSL_set_tls13_secret_cb) was added in
 * wolfSSL 4.4.0, but requires the -DHAVE_SECRET_CALLB...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `adding`

```
    /* wolfSSL's initial store in CTX is not shareable by default.
     * Make a new one, suitable for adding to the cache. See #14278 */
    X509_STO...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `adjust_pollset`

```
  wolfssl_connect_nonblocking,     /* connect_nonblocking */
  Curl_ssl_adjust_pollset,         /* adjust_pollset */
  wolfssl_get_internals,         ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `after`

```
#if LIBWOLFSSL_VERSION_HEX >= 0x03003000 /* >= 3.3.0 */
    /* minimum protocol version is set later after the CTX object is created */
    req_method...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `again`

```
     * this connection is part of a multi handle and this loop would
     * execute again. This permits the owner of a multi handle to
     * abort a ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `all`

```
/*
 * Source file for all wolfSSL specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
```

[↑ Back to docs](wolfssl_c_docs.md)

### `allocates`

```
  if(ssl_config->primary.cache_session) {
    /* wolfSSL_get1_session allocates memory that has to be freed. */
    WOLFSSL_SESSION *our_ssl_sessionid...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `allowed`

```
  if(ssl_connect_1 == connssl->connecting_state) {
    /* Find out how much more time we are allowed */
    const timediff_t timeout_ms = Curl_timelef...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `alpn`

```
#ifdef HAVE_ALPN
  if(connssl->alpn) {
    struct alpn_proto_buf proto;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `alpn_proto_buf`

```
  if(connssl->alpn) {
    struct alpn_proto_buf proto;
    CURLcode result;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `already`

```
    /* We have not started the shutdown from our side yet. Check
     * if the server already sent us one. */
    ERR_clear_error();
```

[↑ Back to docs](wolfssl_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](wolfssl_c_docs.md)

### `alt`

```
#if 1
      failf(data, " subject alt name(s) or common name do not match \"%s\"",
            connssl->peer.dispname);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `always`

```

  /* SSL always tries to verify the peer, this only says whether it should
   * fail to connect if the verification fails, or if it should continue
```

[↑ Back to docs](wolfssl_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](wolfssl_c_docs.md)

### `another`

```
   - the symbols detected by curl's configure
   Since they are markedly different from one another, and one or the other may
   not be available, we ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `anything`

```
      break;
    case SSL_ERROR_NONE: /* just did not get anything */
    case SSL_ERROR_WANT_READ:
```

[↑ Back to docs](wolfssl_c_docs.md)

### `anyway`

```
    if(wolfSSL_CTX_load_system_CA_certs(wssl->ctx) != WOLFSSL_SUCCESS) {
      infof(data, "error importing native CA store, continuing anyway");
    ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `application`

```

  /* give application a chance to interfere with SSL set up. */
  if(data->set.ssl.fsslctx) {
```

[↑ Back to docs](wolfssl_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](wolfssl_c_docs.md)

### `associate_connection`

```
  wolfssl_sha256sum,               /* sha256sum */
  NULL,                            /* associate_connection */
  NULL,                            /*...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `attempt`

```
     * execute again. This permits the owner of a multi handle to
     * abort a connection attempt before step2 has completed while
     * ensuring t...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](wolfssl_c_docs.md)


## B

### `BIO`

```

#if defined(HAVE_WOLFSSL_FULL_BIO) && HAVE_WOLFSSL_FULL_BIO
#define USE_BIO_CHAIN
```

[↑ Back to docs](wolfssl_c_docs.md)

### `BIO_CTRL_DUP`

```
    break;
  case BIO_CTRL_DUP:
    ret = 1;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `BIO_CTRL_EOF`

```
    break;
#ifdef BIO_CTRL_EOF
  case BIO_CTRL_EOF:
```

[↑ Back to docs](wolfssl_c_docs.md)

### `BIO_CTRL_FLUSH`

```
    break;
  case BIO_CTRL_FLUSH:
    /* we do no delayed writes, but if we ever would, this
```

[↑ Back to docs](wolfssl_c_docs.md)

### `BIO_CTRL_GET_CLOSE`

```
  switch(cmd) {
  case BIO_CTRL_GET_CLOSE:
    ret = (long)wolfSSL_BIO_get_shutdown(bio);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `BIO_CTRL_SET_CLOSE`

```
    break;
  case BIO_CTRL_SET_CLOSE:
    wolfSSL_BIO_set_shutdown(bio, (int)num);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `BIO_TYPE_MEM`

```
{
  wolfssl_bio_cf_method = wolfSSL_BIO_meth_new(BIO_TYPE_MEM, "wolfSSL CF BIO");
  wolfSSL_BIO_meth_set_write(wolfssl_bio_cf_method, &wolfssl_bio_cf_...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `BIO_get_data`

```
{
  struct Curl_cfilter *cf = BIO_get_data(bio);
  long ret = 1;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `BIO_new`

```

    bio = BIO_new(wolfssl_bio_cf_method);
    if(!bio)
```

[↑ Back to docs](wolfssl_c_docs.md)

### `BIO_set_retry_read`

```
  if(nread < 0 && CURLE_AGAIN == result)
    BIO_set_retry_read(bio);
  else if(nread == 0)
```

[↑ Back to docs](wolfssl_c_docs.md)

### `BIO_set_retry_write`

```
  if(nwritten < 0 && CURLE_AGAIN == result)
    BIO_set_retry_write(bio);
  return (int)nwritten;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `b64len`

```
      char *b64val = data->set.str[STRING_ECH_CONFIG];
      word32 b64len = 0;

```

[↑ Back to docs](wolfssl_c_docs.md)

### `b64str`

```
      else {
        char *b64str = NULL;
        size_t blen = 0;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `b64val`

```
       && data->set.str[STRING_ECH_CONFIG]) {
      char *b64val = data->set.str[STRING_ECH_CONFIG];
      word32 b64len = 0;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `back`

```
 * Availability note:
 * The TLS 1.3 secret callback (wolfSSL_set_tls13_secret_cb) was added in
 * wolfSSL 4.4.0, but requires the -DHAVE_SECRET_CALLB...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `backend`

```
  struct ssl_connect_data *connssl = cf->ctx;
  struct wolfssl_ctx *backend =
    (struct wolfssl_ctx *)connssl->backend;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `based`

```
       * error. The only way to do this is currently to switch the
       * Wolfssl_check_domain_name() in and out based on the
       * 'ssl_config.v...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](wolfssl_c_docs.md)

### `because`

```
  else if(conn_config->verifypeer) {
    failf(data, "SSL: Certificates cannot be loaded because wolfSSL was built"
          " with \"no filesystem\"...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `been`

```
  case BIO_CTRL_EOF:
    /* EOF has been reached on input? */
    return (!cf->next || !cf->next->connected);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `before`

```
 * option is not set, then TLS 1.3 will not be logged.
 * For TLS 1.2 and before, we use wolfSSL_get_keys().
 * SSL_get_client_random and wolfSSL_get_...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `below`

```
   Since they are markedly different from one another, and one or the other may
   not be available, we do some checking below to bring things in sync...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `bio`

```

static int wolfssl_bio_cf_create(WOLFSSL_BIO *bio)
{
```

[↑ Back to docs](wolfssl_c_docs.md)

### `bio_read`

```
  backend->io_result = result;
  CURL_TRC_CF(data, cf, "bio_read(len=%d) -> %zd, %d", blen, nread, result);
  wolfSSL_BIO_clear_retry_flags(bio);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `bio_write`

```
  backend->io_result = result;
  CURL_TRC_CF(data, cf, "bio_write(len=%d) -> %zd, %d",
              blen, nwritten, result);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `blen`

```
static int wolfssl_bio_cf_out_write(WOLFSSL_BIO *bio,
                                    const char *buf, int blen)
{
```

[↑ Back to docs](wolfssl_c_docs.md)

### `blob`

```
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  const struct curl_blob *ca_info_blob = conn_config->ca_info_blob;
  c...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `blocked`

```
    case SSL_ERROR_WANT_WRITE:
      CURL_TRC_CF(data, cf, "SSL shutdown send blocked");
      connssl->io_need = CURL_SSL_IO_NEED_SEND;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `bool`

```
  struct ssl_config_data *ssl_config = Curl_ssl_cf_get_config(cf, data);
  bool imported_native_ca = false;

```

[↑ Back to docs](wolfssl_c_docs.md)

### `both`

```

/* To determine what functions are available we rely on one or both of:
   - the user's options.h generated by wolfSSL
```

[↑ Back to docs](wolfssl_c_docs.md)

### `break`

```
    label = "CLIENT_EARLY_TRAFFIC_SECRET";
    break;
  case CLIENT_HANDSHAKE_TRAFFIC_SECRET:
```

[↑ Back to docs](wolfssl_c_docs.md)

### `bring`

```
   Since they are markedly different from one another, and one or the other may
   not be available, we do some checking below to bring things in sync...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `buf`

```
static int wolfssl_bio_cf_out_write(WOLFSSL_BIO *bio,
                                    const char *buf, int blen)
{
```

[↑ Back to docs](wolfssl_c_docs.md)

### `buffer`

```
  if(ca_info_blob) {
    if(wolfSSL_CTX_load_verify_buffer(wssl->ctx, ca_info_blob->data,
                                      (long)ca_info_blob->le...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `buffsize`

```
    (struct wolfssl_ctx *)connssl->backend;
  int buffsize = (blen > (size_t)INT_MAX) ? INT_MAX : (int)blen;
  int nread;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `build`

```

/* HAVE_ALPN is wolfSSL's build time symbol for enabling ALPN in options.h. */
#ifndef HAVE_ALPN
```

[↑ Back to docs](wolfssl_c_docs.md)

### `building`

```
          " with \"no filesystem\". Either disable peer verification"
          " (insecure) or if you are building an application with libcurl you"
 ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `built`

```
  /* Consider the X509 store cacheable if it comes exclusively from a CAfile,
     or no source is provided and we are falling back to wolfSSL's built...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `byte`

```
      /* try access a retry_config ECHConfigList for tracing */
      byte echConfigs[1000];
      word32 echConfigsLen = 1000;
```

[↑ Back to docs](wolfssl_c_docs.md)


## C

### `CAfile`

```
    /* CURLOPT_CAINFO_BLOB overrides CURLOPT_CAINFO */
    (ca_info_blob ? NULL : conn_config->CAfile);
  const char * const ssl_capath = conn_config-...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CApath`

```
    (ca_info_blob ? NULL : conn_config->CAfile);
  const char * const ssl_capath = conn_config->CApath;
  struct ssl_config_data *ssl_config = Curl_ss...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CF_DATA_CURRENT`

```
    (struct wolfssl_ctx *)connssl->backend;
  struct Curl_easy *data = CF_DATA_CURRENT(cf);
  ssize_t nwritten;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CLIENT_EARLY_TRAFFIC_SECRET`

```
  switch(id) {
  case CLIENT_EARLY_TRAFFIC_SECRET:
    label = "CLIENT_EARLY_TRAFFIC_SECRET";
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CLIENT_HANDSHAKE_TRAFFIC_SECRET`

```
    break;
  case CLIENT_HANDSHAKE_TRAFFIC_SECRET:
    label = "CLIENT_HANDSHAKE_TRAFFIC_SECRET";
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CLIENT_RANDOM`

```

  Curl_tls_keylog_write("CLIENT_RANDOM", cr, ms, msLen);
}
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CLIENT_TRAFFIC_SECRET`

```
    break;
  case CLIENT_TRAFFIC_SECRET:
    label = "CLIENT_TRAFFIC_SECRET_0";
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CLIENT_TRAFFIC_SECRET_0`

```
  case CLIENT_TRAFFIC_SECRET:
    label = "CLIENT_TRAFFIC_SECRET_0";
    break;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CLOSED`

```
    case SSL_ERROR_ZERO_RETURN: /* no more data */
      CURL_TRC_CF(data, cf, "wolfssl_recv(len=%zu) -> CLOSED", blen);
      *curlcode = CURLE_OK;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CRLfile`

```
    !conn_config->ca_info_blob &&
    !ssl_config->primary.CRLfile &&
    !ssl_config->native_ca_store;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CRLs`

```
/*
 * This function loads all the client/CA certificates and CRLs. Setup the TLS
 * layer and do all necessary magic.
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CTX`

```
  if(ssl_config->native_ca_store) {
    if(wolfSSL_CTX_load_system_CA_certs(wssl->ctx) != WOLFSSL_SUCCESS) {
      infof(data, "error importing native...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLECH_CLA_CFG`

```
    }
    if(data->set.tls_ech & CURLECH_CLA_CFG
       && data->set.str[STRING_ECH_CONFIG]) {
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLECH_DISABLE`

```
    (__data__->set.tls_ech && \
     !(__data__->set.tls_ech & CURLECH_DISABLE)\
    )
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLECH_GREASE`

```
    }
    if(data->set.tls_ech == CURLECH_GREASE) {
      infof(data, "ECH: GREASE'd ECH not yet supported for wolfSSL");
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLECH_HARD`

```
              != WOLFSSL_SUCCESS) {
        if(data->set.tls_ech & CURLECH_HARD)
          return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLE_AGAIN`

```
  wolfSSL_BIO_clear_retry_flags(bio);
  if(nwritten < 0 && CURLE_AGAIN == result)
    BIO_set_retry_write(bio);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
      failf(data, "unknown cert type");
      return CURLE_BAD_FUNCTION_ARGUMENT;
    }
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLE_FAILED_INIT`

```
  if(wc_InitRng(&rng))
    return CURLE_FAILED_INIT;
  if(length > UINT_MAX)
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
    failf(data, "wolfSSL does not support TLS 1.0");
    return CURLE_NOT_BUILT_IN;
#endif
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLE_OK`

```
  ssize_t nwritten;
  CURLcode result = CURLE_OK;

```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
      failf(data, "SSL connection timeout");
      return CURLE_OPERATION_TIMEDOUT;
    }
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!store)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLE_PEER_FAILED_VERIFICATION`

```
            connssl->peer.dispname);
      return CURLE_PEER_FAILED_VERIFICATION;
#else
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLE_RECV_ERROR`

```
                  detail);
      result = CURLE_RECV_ERROR;
      break;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLE_SEND_ERROR`

```
      }
      *curlcode = CURLE_SEND_ERROR;
      return -1;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLE_SSL_CACERT_BADFILE`

```
        failf(data, "error importing CA certificate blob");
        return CURLE_SSL_CACERT_BADFILE;
      }
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLE_SSL_CIPHER`

```
      failf(data, "failed setting cipher list: %s", ciphers);
      return CURLE_SSL_CIPHER;
    }
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLE_SSL_CONNECT_ERROR`

```
    failf(data, "wolfSSL does not support to set maximum SSL/TLS version");
    return CURLE_SSL_CONNECT_ERROR;
  }
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLE_SSL_PINNEDPUBKEYNOTMATCH`

```
      failf(data, "SSL: failed retrieving server certificate");
      return CURLE_SSL_PINNEDPUBKEYNOTMATCH;
    }
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLINFO`

```
static void *wolfssl_get_internals(struct ssl_connect_data *connssl,
                                   CURLINFO info UNUSED_PARAM)
{
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLOPT_CAINFO`

```
  const char * const ssl_cafile =
    /* CURLOPT_CAINFO_BLOB overrides CURLOPT_CAINFO */
    (ca_info_blob ? NULL : conn_config->CAfile);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLOPT_CAINFO_BLOB`

```
  const char * const ssl_cafile =
    /* CURLOPT_CAINFO_BLOB overrides CURLOPT_CAINFO */
    (ca_info_blob ? NULL : conn_config->CAfile);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLOPT_SSLVERSION`

```
  default:
    failf(data, "Unrecognized parameter passed via CURLOPT_SSLVERSION");
    return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLOPT_SSL_CTX_FUNCTION`

```
          " (insecure) or if you are building an application with libcurl you"
          " can load certificates via CURLOPT_SSL_CTX_FUNCTION.");
    ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLSSLBACKEND_WOLFSSL`

```
const struct Curl_ssl Curl_ssl_wolfssl = {
  { CURLSSLBACKEND_WOLFSSL, "wolfssl" }, /* info */

```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURL_DISABLE_PROXY`

```
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
#ifndef CURL_DISABLE_PROXY
  const char * const pinnedpubkey = Curl_ssl...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURL_SOCKET_BAD`

```
      curl_socket_t writefd = (connssl->io_need & CURL_SSL_IO_NEED_SEND)?
                              sockfd:CURL_SOCKET_BAD;
      curl_socket_t re...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURL_SSLVERSION_DEFAULT`

```
  switch(conn_config->version) {
  case CURL_SSLVERSION_DEFAULT:
  case CURL_SSLVERSION_TLSv1:
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURL_SSLVERSION_MAX_NONE`

```

  if(conn_config->version_max != CURL_SSLVERSION_MAX_NONE) {
    failf(data, "wolfSSL does not support to set maximum SSL/TLS version");
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURL_SSLVERSION_TLSv1`

```
  case CURL_SSLVERSION_DEFAULT:
  case CURL_SSLVERSION_TLSv1:
#if LIBWOLFSSL_VERSION_HEX >= 0x03003000 /* >= 3.3.0 */
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURL_SSLVERSION_TLSv1_0`

```
    break;
  case CURL_SSLVERSION_TLSv1_0:
#if defined(WOLFSSL_ALLOW_TLSV10) && !defined(NO_OLD_TLS)
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURL_SSLVERSION_TLSv1_1`

```
#endif
  case CURL_SSLVERSION_TLSv1_1:
#ifndef NO_OLD_TLS
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURL_SSLVERSION_TLSv1_2`

```
#endif
  case CURL_SSLVERSION_TLSv1_2:
#ifndef WOLFSSL_NO_TLS12
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURL_SSLVERSION_TLSv1_3`

```
    break;
  case CURL_SSLVERSION_TLSv1_3:
#ifdef WOLFSSL_TLS13
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURL_SSL_IO_NEED_NONE`

```

  connssl->io_need = CURL_SSL_IO_NEED_NONE;
  ret = wolfSSL_connect(backend->handle);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURL_SSL_IO_NEED_RECV`

```
    if(SSL_ERROR_WANT_READ == detail) {
      connssl->io_need = CURL_SSL_IO_NEED_RECV;
      return CURLE_OK;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURL_SSL_IO_NEED_SEND`

```
    else if(SSL_ERROR_WANT_WRITE == detail) {
      connssl->io_need = CURL_SSL_IO_NEED_SEND;
      return CURLE_OK;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURL_TRC_CF`

```
  backend->io_result = result;
  CURL_TRC_CF(data, cf, "bio_write(len=%d) -> %zd, %d",
              blen, nwritten, result);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CURLcode`

```
  ssize_t nwritten;
  CURLcode result = CURLE_OK;

```

[↑ Back to docs](wolfssl_c_docs.md)

### `Certificates`

```
  else if(conn_config->verifypeer) {
    failf(data, "SSL: Certificates cannot be loaded because wolfSSL was built"
          " with \"no filesystem\"...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Check`

```

  /* Check for a missing master secret and skip logging. That can happen if
   * curl rejects the server certificate and aborts the handshake.
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Cipher`

```
    }
    infof(data, "Cipher selection: %s", ciphers);
  }
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Client`

```
  if(Curl_tls_keylog_enabled()) {
    /* Ensure the Client Random is preserved. */
    wolfSSL_KeepArrays(backend->handle);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `ClientHello`

```
  if(!backend->x509_store_setup) {
    /* After having send off the ClientHello, we prepare the x509
     * store to verify the coming certificate fro...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Consider`

```

  /* Consider the X509 store cacheable if it comes exclusively from a CAfile,
     or no source is provided and we are falling back to wolfSSL's buil...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_X509certificate`

```
    int x509_der_len;
    struct Curl_X509certificate x509_parsed;
    struct Curl_asn1Element *pubkey;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_alpn_set_negotiated`

```
    if(rc == SSL_SUCCESS) {
      Curl_alpn_set_negotiated(cf, data, (const unsigned char *)protocol,
                               protocol_len);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_alpn_to_proto_str`

```

    result = Curl_alpn_to_proto_str(&proto, connssl->alpn);
    if(result ||
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_asn1Element`

```
    struct Curl_X509certificate x509_parsed;
    struct Curl_asn1Element *pubkey;
    CURLcode result;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_base64_encode`

```

        rv = Curl_base64_encode((const char *)echConfigs, echConfigsLen,
                                &b64str, &blen);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_cfilter`

```
{
  struct Curl_cfilter *cf = BIO_get_data(bio);
  long ret = 1;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_conn_cf_get_socket`

```
  if(!wolfSSL_set_fd(backend->handle,
                     (int)Curl_conn_cf_get_socket(cf, data))) {
    failf(data, "SSL: SSL_set_fd failed");
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_conn_cf_recv`

```

  nread = Curl_conn_cf_recv(cf->next, data, buf, blen, &result);
  backend->io_result = result;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_conn_cf_send`

```
  DEBUGASSERT(data);
  nwritten = Curl_conn_cf_send(cf->next, data, buf, blen, &result);
  backend->io_result = result;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_dns_entry`

```
    else {
      struct Curl_dns_entry *dns = NULL;

```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_easy`

```
    (struct wolfssl_ctx *)connssl->backend;
  struct Curl_easy *data = CF_DATA_CURRENT(cf);
  ssize_t nwritten;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_fetch_addr`

```

      dns = Curl_fetch_addr(data, connssl->peer.hostname, connssl->peer.port);
      if(!dns) {
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_hash_add2`

```
      return;
    if(!Curl_hash_add2(&multi->proto_hash,
                       (void *)MPROTO_WSSL_X509_KEY,
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_hash_pick`

```
  DEBUGASSERT(multi);
  share = multi? Curl_hash_pick(&multi->proto_hash,
                                (void *)MPROTO_WSSL_X509_KEY,
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_https_rrinfo`

```
      else {
        struct Curl_https_rrinfo *rinfo = NULL;

```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_multi`

```
{
  struct Curl_multi *multi = data->multi;
  struct wssl_x509_share *share;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_none_cert_status_request`

```
  wolfssl_random,                  /* random */
  Curl_none_cert_status_request,   /* cert_status_request */
  wolfssl_connect,                 /* con...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_none_check_cxn`

```
  wolfssl_version,                 /* version */
  Curl_none_check_cxn,             /* check_cxn */
  wolfssl_shutdown,                /* shutdown */
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_none_close_all`

```
  wolfssl_close,                   /* close_one */
  Curl_none_close_all,             /* close_all */
  Curl_none_set_engine,            /* set_engine...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_none_engines_list`

```
  Curl_none_set_engine_default,    /* set_engine_default */
  Curl_none_engines_list,          /* engines_list */
  Curl_none_false_start,           /...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_none_false_start`

```
  Curl_none_engines_list,          /* engines_list */
  Curl_none_false_start,           /* false_start */
  wolfssl_sha256sum,               /* sha25...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_none_set_engine`

```
  Curl_none_close_all,             /* close_all */
  Curl_none_set_engine,            /* set_engine */
  Curl_none_set_engine_default,    /* set_engin...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_none_set_engine_default`

```
  Curl_none_set_engine,            /* set_engine */
  Curl_none_set_engine_default,    /* set_engine_default */
  Curl_none_engines_list,          /* ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_nop_stmt`

```

#define wolfssl_bio_cf_init_methods() Curl_nop_stmt
#define wolfssl_bio_cf_free_methods() Curl_nop_stmt
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_now`

```
  const struct ssl_general_config *cfg = &data->set.general_ssl;
  struct curltime now = Curl_now();
  timediff_t elapsed_ms = Curl_timediff(now, mb->...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_parseX509`

```
    memset(&x509_parsed, 0, sizeof(x509_parsed));
    if(Curl_parseX509(&x509_parsed, x509_der, x509_der + x509_der_len))
      return CURLE_SSL_PINNE...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_pin_peer_pubkey`

```

    result = Curl_pin_peer_pubkey(data,
                                  pinnedpubkey,
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_resolv_unlock`

```
        }
        Curl_resolv_unlock(data, dns);
      }
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_socket_check`

```

      what = Curl_socket_check(readfd, CURL_SOCKET_BAD, writefd,
                               nonblocking?0:timeout_ms);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_ssl`

```
{
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  const struct curl_blob *ca_info_blob = conn_config->ca_info_blob;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_ssl_adjust_pollset`

```
  wolfssl_connect_nonblocking,     /* connect_nonblocking */
  Curl_ssl_adjust_pollset,         /* adjust_pollset */
  wolfssl_get_internals,         ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_ssl_cf_get_config`

```
  const char * const ssl_capath = conn_config->CApath;
  struct ssl_config_data *ssl_config = Curl_ssl_cf_get_config(cf, data);
  bool imported_native...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_ssl_cf_get_primary_config`

```
{
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  const struct curl_blob *ca_info_blob = conn_config->ca_info_blob;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_ssl_cf_is_proxy`

```
#ifndef CURL_DISABLE_PROXY
  const char * const pinnedpubkey = Curl_ssl_cf_is_proxy(cf)?
    data->set.str[STRING_SSL_PINNEDPUBLICKEY_PROXY]:
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_ssl_delsessionid`

```
      if(!SSL_set_session(backend->handle, ssl_sessionid)) {
        Curl_ssl_delsessionid(data, ssl_sessionid);
        infof(data, "cannot use sessi...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_ssl_getsessionid`

```
    Curl_ssl_sessionid_lock(data);
    if(!Curl_ssl_getsessionid(cf, data, &connssl->peer,
                              &ssl_sessionid, NULL)) {
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_ssl_sessionid_lock`

```

    Curl_ssl_sessionid_lock(data);
    if(!Curl_ssl_getsessionid(cf, data, &connssl->peer,
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_ssl_sessionid_unlock`

```
    }
    Curl_ssl_sessionid_unlock(data);
  }
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_ssl_set_sessionid`

```
      /* call takes ownership of `our_ssl_sessionid` */
      result = Curl_ssl_set_sessionid(cf, data, &connssl->peer,
                              ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_ssl_wolfssl`

```

const struct Curl_ssl Curl_ssl_wolfssl = {
  { CURLSSLBACKEND_WOLFSSL, "wolfssl" }, /* info */
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_timediff`

```
  struct curltime now = Curl_now();
  timediff_t elapsed_ms = Curl_timediff(now, mb->time);
  timediff_t timeout_ms = cfg->ca_cache_timeout * (timedif...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_timeleft`

```
    /* Find out how much more time we are allowed */
    const timediff_t timeout_ms = Curl_timeleft(data, NULL, TRUE);

```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_tls_keylog_close`

```
#ifdef OPENSSL_EXTRA
  Curl_tls_keylog_close();
#endif
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_tls_keylog_enabled`

```

  if(!ssl || !Curl_tls_keylog_enabled()) {
    return 0;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_tls_keylog_open`

```
#ifdef OPENSSL_EXTRA
  Curl_tls_keylog_open();
#endif
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_tls_keylog_write`

```

  Curl_tls_keylog_write(label, client_random, secret, secretSz);
  return 0;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Curl_wssl_setup_x509_store`

```

CURLcode Curl_wssl_setup_x509_store(struct Curl_cfilter *cf,
                                    struct Curl_easy *data,
```

[↑ Back to docs](wolfssl_c_docs.md)

### `CyaSSL`

```
       * continue on a DOMAIN_NAME_MISMATCH, i.e. 'ssl_config.verifyhost
       * == 0', CyaSSL version 2.4.0 will fail with an INCOMPLETE_DATA
      ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `ca_cache_timeout`

```
  timediff_t elapsed_ms = Curl_timediff(now, mb->time);
  timediff_t timeout_ms = cfg->ca_cache_timeout * (timediff_t)1000;

```

[↑ Back to docs](wolfssl_c_docs.md)

### `ca_info_blob`

```
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  const struct curl_blob *ca_info_blob = conn_config->ca_info_blob;
  c...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `cacert`

```
#ifndef NO_FILESYSTEM
  /* load trusted cacert from file if not blob */

```

[↑ Back to docs](wolfssl_c_docs.md)

### `cache`

```
  char *CAfile;         /* CAfile path used to generate X509 store */
  WOLFSSL_X509_STORE *store; /* cached X509 store or NULL if none */
  struct cu...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `cache_criteria_met`

```
  WOLFSSL_X509_STORE *cached_store;
  bool cache_criteria_met;

```

[↑ Back to docs](wolfssl_c_docs.md)

### `cache_session`

```
  /* Check if there is a cached ID we can/should use here! */
  if(ssl_config->primary.cache_session) {
    void *ssl_sessionid = NULL;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `cacheable`

```

  /* Consider the X509 store cacheable if it comes exclusively from a CAfile,
     or no source is provided and we are falling back to wolfSSL's buil...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `cached`

```
  char *CAfile;         /* CAfile path used to generate X509 store */
  WOLFSSL_X509_STORE *store; /* cached X509 store or NULL if none */
  struct cu...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `cached_store`

```
  CURLcode result = CURLE_OK;
  WOLFSSL_X509_STORE *cached_store;
  bool cache_criteria_met;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `cached_x509_store_different`

```
static bool
cached_x509_store_different(struct Curl_cfilter *cf,
                            const struct wssl_x509_share *mb)
```

[↑ Back to docs](wolfssl_c_docs.md)

### `cached_x509_store_expired`

```
static bool
cached_x509_store_expired(const struct Curl_easy *data,
                          const struct wssl_x509_share *mb)
```

[↑ Back to docs](wolfssl_c_docs.md)

### `call`

```
 * Source file for all wolfSSL specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
 *
```

[↑ Back to docs](wolfssl_c_docs.md)

### `callback`

```
 * Availability note:
 * The TLS 1.3 secret callback (wolfSSL_set_tls13_secret_cb) was added in
 * wolfSSL 4.4.0, but requires the -DHAVE_SECRET_CALLB...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `called`

```
  if(SSL_get_client_random(ssl, client_random, SSL3_RANDOM_SIZE) == 0) {
    /* Should never happen as wolfSSL_KeepArrays() was called before. */
    ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `caller`

```

    /* Run transaction, and return to the caller if it failed or if
     * this connection is part of a multi handle and this loop would
```

[↑ Back to docs](wolfssl_c_docs.md)

### `calloc`

```
  if(!share) {
    share = calloc(1, sizeof(*share));
    if(!share)
```

[↑ Back to docs](wolfssl_c_docs.md)

### `can`

```

  /* Check for a missing master secret and skip logging. That can happen if
   * curl rejects the server certificate and aborts the handshake.
```

[↑ Back to docs](wolfssl_c_docs.md)

### `cannot`

```
#else
    infof(data, "wolfSSL <3.3.0 cannot be configured to use TLS 1.0-1.2, "
          "TLS 1.0 is used exclusively");
```

[↑ Back to docs](wolfssl_c_docs.md)

### `case`

```
#include "select.h"
#include "strcase.h"
#include "x509asn1.h"
```

[↑ Back to docs](wolfssl_c_docs.md)

### `catches`

```
  DEBUGASSERT(data);
  /* OpenSSL catches this case, so should we. */
  if(!buf)
```

[↑ Back to docs](wolfssl_c_docs.md)

### `cert`

```
  /* Check for a missing master secret and skip logging. That can happen if
   * curl rejects the server certificate and aborts the handshake.
   */
```

[↑ Back to docs](wolfssl_c_docs.md)

### `cert_status_request`

```
  wolfssl_random,                  /* random */
  Curl_none_cert_status_request,   /* cert_status_request */
  wolfssl_connect,                 /* con...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `cert_type`

```
    char *key_file = ssl_config->key;
    int file_type = do_file_type(ssl_config->cert_type);

```

[↑ Back to docs](wolfssl_c_docs.md)

### `certificate`

```
  /* Check for a missing master secret and skip logging. That can happen if
   * curl rejects the server certificate and aborts the handshake.
   */
```

[↑ Back to docs](wolfssl_c_docs.md)

### `certificates`

```
#if !defined(NO_FILESYSTEM) && defined(WOLFSSL_SYS_CA_CERTS)
  /* load native CA certificates */
  if(ssl_config->native_ca_store) {
```

[↑ Back to docs](wolfssl_c_docs.md)

### `cfg`

```
{
  const struct ssl_general_config *cfg = &data->set.general_ssl;
  struct curltime now = Curl_now();
```

[↑ Back to docs](wolfssl_c_docs.md)

### `cft`

```
      }
      else if(!cf->next->cft->is_alive(cf->next, data, &input_pending)) {
        /* Server closed the connection after its closy notify. It
```

[↑ Back to docs](wolfssl_c_docs.md)

### `chance`

```

  /* give application a chance to interfere with SSL set up. */
  if(data->set.ssl.fsslctx) {
```

[↑ Back to docs](wolfssl_c_docs.md)

### `change`

```
     * whatever minimum version of TLS was built in and at least TLS 1.0. For
     * later library versions that could change (eg TLS 1.0 built in but...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `changes`

```
     * Note that OpenSSL SSL_want_read() is always true here. If wolfSSL ever
     * changes, the worst case is that no key is logged on error.
     *...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `char`

```
static int
wolfssl_tls13_secret_callback(SSL *ssl, int id, const unsigned char *secret,
                              int secretSz, void *ctx)
```

[↑ Back to docs](wolfssl_c_docs.md)

### `check`

```
   Since they are markedly different from one another, and one or the other may
   not be available, we do some checking below to bring things in sync...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `check_cxn`

```
  wolfssl_version,                 /* version */
  Curl_none_check_cxn,             /* check_cxn */
  wolfssl_shutdown,                /* shutdown */
```

[↑ Back to docs](wolfssl_c_docs.md)

### `checked`

```
   * fail to connect if the verification fails, or if it should continue
   * anyway. In the latter case the result of the verification is checked wit...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `checking`

```
   Since they are markedly different from one another, and one or the other may
   not be available, we do some checking below to bring things in sync...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `checks`

```

  /* Enable RFC2818 checks */
  if(conn_config->verifyhost) {
```

[↑ Back to docs](wolfssl_c_docs.md)

### `cipher`

```
{
  char *ciphers, *curves;
  struct ssl_connect_data *connssl = cf->ctx;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `cipher_list`

```

  ciphers = conn_config->cipher_list;
  if(ciphers) {
```

[↑ Back to docs](wolfssl_c_docs.md)

### `ciphers`

```
{
  char *ciphers, *curves;
  struct ssl_connect_data *connssl = cf->ctx;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `circuit`

```
     * later library versions that could change (eg TLS 1.0 built in but
     * defaults to TLS 1.1) so we have this short circuit evaluation to find
...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `cleanup`

```

static void wolfssl_cleanup(void)
{
```

[↑ Back to docs](wolfssl_c_docs.md)

### `client`

```
 * For TLS 1.2 and before, we use wolfSSL_get_keys().
 * SSL_get_client_random and wolfSSL_get_keys require OPENSSL_EXTRA
 * (--enable-opensslextra or...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `client_random`

```
 * For TLS 1.2 and before, we use wolfSSL_get_keys().
 * SSL_get_client_random and wolfSSL_get_keys require OPENSSL_EXTRA
 * (--enable-opensslextra or...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `clientcert`

```
  /* Load the client certificate, and private key */
  if(ssl_config->primary.clientcert) {
    char *key_file = ssl_config->key;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `close`

```
  else if(nread == 0)
    connssl->peer_closed = TRUE;
  return (int)nread;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `close_all`

```
  wolfssl_close,                   /* close_one */
  Curl_none_close_all,             /* close_all */
  Curl_none_set_engine,            /* set_engine...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `close_one`

```
  wolfssl_get_internals,           /* get_internals */
  wolfssl_close,                   /* close_one */
  Curl_none_close_all,             /* close_...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `closed`

```
  else if(nread == 0)
    connssl->peer_closed = TRUE;
  return (int)nread;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `closy`

```
      else if(!cf->next->cft->is_alive(cf->next, data, &input_pending)) {
        /* Server closed the connection after its closy notify. It
         ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `cmd`

```

static long wolfssl_bio_cf_ctrl(WOLFSSL_BIO *bio, int cmd, long num, void *ptr)
{
```

[↑ Back to docs](wolfssl_c_docs.md)

### `code`

```
/*
 * Source file for all wolfSSL specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
```

[↑ Back to docs](wolfssl_c_docs.md)

### `comes`

```

  /* Consider the X509 store cacheable if it comes exclusively from a CAfile,
     or no source is provided and we are falling back to wolfSSL's buil...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `coming`

```
    /* After having send off the ClientHello, we prepare the x509
     * store to verify the coming certificate from the server */
    CURLcode result...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `command`

```
       trying_ech_now = 1;
       infof(data, "ECH: ECHConfig from command line");
      }
```

[↑ Back to docs](wolfssl_c_docs.md)

### `common`

```
#if 1
      failf(data, " subject alt name(s) or common name do not match \"%s\"",
            connssl->peer.dispname);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `complete`

```

  if(connssl->state == ssl_connection_complete)
    return CURLE_OK;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `completed`

```
     * execute again. This permits the owner of a multi handle to
     * abort a connection attempt before step2 has completed while
     * ensuring t...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `completion`

```
     * available, so we must not try to read it.
     * To log the secret on completion with a handshake failure, detect
     * completion via the obs...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `configure`

```
   - the user's options.h generated by wolfSSL
   - the symbols detected by curl's configure
   Since they are markedly different from one another, an...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `configured`

```
#else
    infof(data, "wolfSSL <3.3.0 cannot be configured to use TLS 1.0-1.2, "
          "TLS 1.0 is used exclusively");
```

[↑ Back to docs](wolfssl_c_docs.md)

### `conn_config`

```
{
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  const struct curl_blob *ca_info_blob = conn_config->ca_info_blob;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `connect`

```
#include "parsedate.h"
#include "connect.h" /* for the connect timeout */
#include "select.h"
```

[↑ Back to docs](wolfssl_c_docs.md)

### `connect_nonblocking`

```

static CURLcode wolfssl_connect_nonblocking(struct Curl_cfilter *cf,
                                            struct Curl_easy *data,
```

[↑ Back to docs](wolfssl_c_docs.md)

### `connected`

```
    /* EOF has been reached on input? */
    return (!cf->next || !cf->next->connected);
#endif
```

[↑ Back to docs](wolfssl_c_docs.md)

### `connecting_state`

```

  connssl->connecting_state = ssl_connect_2;
  return CURLE_OK;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `connection`

```

  if(connssl->state == ssl_connection_complete)
    return CURLE_OK;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `connssl`

```
  struct Curl_cfilter *cf = wolfSSL_BIO_get_data(bio);
  struct ssl_connect_data *connssl = cf->ctx;
  struct wolfssl_ctx *backend =
```

[↑ Back to docs](wolfssl_c_docs.md)

### `const`

```
static int
wolfssl_tls13_secret_callback(SSL *ssl, int id, const unsigned char *secret,
                              int secretSz, void *ctx)
```

[↑ Back to docs](wolfssl_c_docs.md)

### `context`

```
  if(!backend->ctx) {
    failf(data, "SSL: could not create a context");
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `continue`

```
      else {
        /* Just continue with a warning if no strict certificate
           verification is required. */
```

[↑ Back to docs](wolfssl_c_docs.md)

### `continuing`

```
    if(wolfSSL_CTX_load_system_CA_certs(wssl->ctx) != WOLFSSL_SUCCESS) {
      infof(data, "error importing native CA store, continuing anyway");
    ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](wolfssl_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](wolfssl_c_docs.md)

### `could`

```
   * SSL_version since the latter relies on OPENSSL_ALL (--enable-opensslall or
   * --enable-all). Failing to perform this check could result in an u...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `create`

```

static int wolfssl_bio_cf_create(WOLFSSL_BIO *bio)
{
```

[↑ Back to docs](wolfssl_c_docs.md)

### `created`

```
  WOLFSSL_X509_STORE *store; /* cached X509 store or NULL if none */
  struct curltime time; /* when the cached store was created */
};
```

[↑ Back to docs](wolfssl_c_docs.md)

### `ctx`

```
wolfssl_tls13_secret_callback(SSL *ssl, int id, const unsigned char *secret,
                              int secretSz, void *ctx)
{
```

[↑ Back to docs](wolfssl_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](wolfssl_c_docs.md)

### `curl_base64`

```
#ifdef USE_ECH
# include "curl_base64.h"
# define ECH_ENABLED(__data__) \
```

[↑ Back to docs](wolfssl_c_docs.md)

### `curl_blob`

```
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  const struct curl_blob *ca_info_blob = conn_config->ca_info_blob;
  c...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `curl_memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](wolfssl_c_docs.md)

### `curl_printf`

```
#include "x509asn1.h"
#include "curl_printf.h"
#include "multiif.h"
```

[↑ Back to docs](wolfssl_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](wolfssl_c_docs.md)

### `curl_socket_t`

```
  struct ssl_connect_data *connssl = cf->ctx;
  curl_socket_t sockfd = Curl_conn_cf_get_socket(cf, data);
  int what;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `curlcode`

```
                            size_t len,
                            CURLcode *curlcode)
{
```

[↑ Back to docs](wolfssl_c_docs.md)

### `curltime`

```
  WOLFSSL_X509_STORE *store; /* cached X509 store or NULL if none */
  struct curltime time; /* when the cached store was created */
};
```

[↑ Back to docs](wolfssl_c_docs.md)

### `currently`

```
       * == 0', CyaSSL version 2.4.0 will fail with an INCOMPLETE_DATA
       * error. The only way to do this is currently to switch the
       * Wol...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `curves`

```
{
  char *ciphers, *curves;
  struct ssl_connect_data *connssl = cf->ctx;
```

[↑ Back to docs](wolfssl_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(data);
  nwritten = Curl_conn_cf_send(cf->next, data, buf, blen, &result);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `DER`

```
    return SSL_FILETYPE_PEM;
  if(strcasecompare(type, "DER"))
    return SSL_FILETYPE_ASN1;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `DHAVE_SECRET_CALLBACK`

```
 * The TLS 1.3 secret callback (wolfSSL_set_tls13_secret_cb) was added in
 * wolfSSL 4.4.0, but requires the -DHAVE_SECRET_CALLBACK build option. If t...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `DNS`

```
      if(!dns) {
        infof(data, "ECH: requested but no DNS info available");
        if(data->set.tls_ech & CURLECH_HARD)
```

[↑ Back to docs](wolfssl_c_docs.md)

### `DOMAIN_NAME_MISMATCH`

```
     * as also mismatching CN fields */
    else if(DOMAIN_NAME_MISMATCH == detail) {
#if 1
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](wolfssl_c_docs.md)

### `DoH`

```

          infof(data, "ECH: ECHConfig from DoH HTTPS RR");
          if(wolfSSL_SetEchConfigs(backend->handle, ecl, (word32) elen) !=
```

[↑ Back to docs](wolfssl_c_docs.md)

### `During`

```
     *
     * During the handshake (ret==-1), wolfSSL_want_read() is true as it waits
     * for the server response. At that point the master secret ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](wolfssl_c_docs.md)

### `data`

```

#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](wolfssl_c_docs.md)

### `data_pending`

```

static bool wolfssl_data_pending(struct Curl_cfilter *cf,
                                 const struct Curl_easy *data)
```

[↑ Back to docs](wolfssl_c_docs.md)

### `decrypted`

```
  NULL,                            /* disassociate_connection */
  wolfssl_recv,                    /* recv decrypted data */
  wolfssl_send,         ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `default`

```
    break;
  default:
    return 0;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `defaults`

```
     * later library versions that could change (eg TLS 1.0 built in but
     * defaults to TLS 1.1) so we have this short circuit evaluation to find
...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `define`

```

#define WOLFSSL_OPTIONS_IGNORE_SYS
#include <wolfssl/version.h>
```

[↑ Back to docs](wolfssl_c_docs.md)

### `defined`

```
#ifndef KEEP_PEER_CERT
#if defined(HAVE_WOLFSSL_GET_PEER_CERTIFICATE) || \
    (defined(OPENSSL_EXTRA) && !defined(NO_CERTS))
```

[↑ Back to docs](wolfssl_c_docs.md)

### `delayed`

```
  case BIO_CTRL_FLUSH:
    /* we do no delayed writes, but if we ever would, this
     * needs to trigger it. */
```

[↑ Back to docs](wolfssl_c_docs.md)

### `depending`

```
/* KEEP_PEER_CERT is a product of the presence of build time symbol
   OPENSSL_EXTRA without NO_CERTS, depending on the version. KEEP_PEER_CERT is
   ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](wolfssl_c_docs.md)

### `desire`

```
#else
      /* When the wolfssl_check_domain_name() is used and you desire to
       * continue on a DOMAIN_NAME_MISMATCH, i.e. 'ssl_config.verifyhost
```

[↑ Back to docs](wolfssl_c_docs.md)

### `detail`

```
  if(ret != 1) {
    int detail = wolfSSL_get_error(backend->handle, ret);

```

[↑ Back to docs](wolfssl_c_docs.md)

### `detect`

```
   - the user's options.h generated by wolfSSL
   - the symbols detected by curl's configure
   Since they are markedly different from one another, an...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `detected`

```
   - the user's options.h generated by wolfSSL
   - the symbols detected by curl's configure
   Since they are markedly different from one another, an...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `determine`

```

/* To determine what functions are available we rely on one or both of:
   - the user's options.h generated by wolfSSL
```

[↑ Back to docs](wolfssl_c_docs.md)

### `did`

```
      bool input_pending;
      /* Yes, it did. */
      if(!send_shutdown) {
```

[↑ Back to docs](wolfssl_c_docs.md)

### `different`

```
   - the symbols detected by curl's configure
   Since they are markedly different from one another, and one or the other may
   not be available, we ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `directly`

```
    /* TLS 1.3 does not use this mechanism, the "master secret" returned below
     * is not directly usable. */
    return;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `disable`

```
    failf(data, "SSL: Certificates cannot be loaded because wolfSSL was built"
          " with \"no filesystem\". Either disable peer verification"
 ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `disassociate_connection`

```
  NULL,                            /* associate_connection */
  NULL,                            /* disassociate_connection */
  wolfssl_recv,        ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `dispname`

```
      failf(data, " subject alt name(s) or common name do not match \"%s\"",
            connssl->peer.dispname);
      return CURLE_PEER_FAILED_VERIF...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](wolfssl_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](wolfssl_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `dns`

```
    else {
      struct Curl_dns_entry *dns = NULL;

```

[↑ Back to docs](wolfssl_c_docs.md)

### `do_file_type`

```

static int do_file_type(const char *type)
{
```

[↑ Back to docs](wolfssl_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](wolfssl_c_docs.md)

### `does`

```
  default:
    /* TLS 1.3 does not use this mechanism, the "master secret" returned below
     * is not directly usable. */
```

[↑ Back to docs](wolfssl_c_docs.md)

### `done`

```

  connssl->connecting_state = ssl_connect_done;

```

[↑ Back to docs](wolfssl_c_docs.md)


## E

### `EARLY_EXPORTER_SECRET`

```
    break;
  case EARLY_EXPORTER_SECRET:
    label = "EARLY_EXPORTER_SECRET";
```

[↑ Back to docs](wolfssl_c_docs.md)

### `ECH`

```

#ifdef USE_ECH
# include "curl_base64.h"
```

[↑ Back to docs](wolfssl_c_docs.md)

### `ECHConfig`

```
       trying_ech_now = 1;
       infof(data, "ECH: ECHConfig from command line");
      }
```

[↑ Back to docs](wolfssl_c_docs.md)

### `ECHConfigList`

```
            trying_ech_now = 1;
            infof(data, "ECH: imported ECHConfigList of length %ld", elen);
          }
```

[↑ Back to docs](wolfssl_c_docs.md)

### `ECHConfigs`

```
      if(rv != WOLFSSL_SUCCESS) {
        infof(data, "Failed to get ECHConfigs");
      }
```

[↑ Back to docs](wolfssl_c_docs.md)

### `ECH_ENABLED`

```
# include "curl_base64.h"
# define ECH_ENABLED(__data__) \
    (__data__->set.tls_ech && \
```

[↑ Back to docs](wolfssl_c_docs.md)

### `EOF`

```
    break;
#ifdef BIO_CTRL_EOF
  case BIO_CTRL_EOF:
```

[↑ Back to docs](wolfssl_c_docs.md)

### `ERROR`

```
    failf(data, "wolfSSL does not support to set maximum SSL/TLS version");
    return CURLE_SSL_CONNECT_ERROR;
  }
```

[↑ Back to docs](wolfssl_c_docs.md)

### `ERR_clear_error`

```

  wolfSSL_ERR_clear_error();

```

[↑ Back to docs](wolfssl_c_docs.md)

### `EXPORTER_SECRET`

```
    break;
  case EARLY_EXPORTER_SECRET:
    label = "EARLY_EXPORTER_SECRET";
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Either`

```
    failf(data, "SSL: Certificates cannot be loaded because wolfSSL was built"
          " with \"no filesystem\". Either disable peer verification"
 ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Enable`

```

  /* Enable RFC2818 checks */
  if(conn_config->verifyhost) {
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Ensure`

```
  if(Curl_tls_keylog_enabled()) {
    /* Ensure the Client Random is preserved. */
    wolfSSL_KeepArrays(backend->handle);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Everything`

```
    else {
      /* Everything is fine. */
      infof(data, "successfully set certificate verify locations:");
```

[↑ Back to docs](wolfssl_c_docs.md)

### `easy`

```
    (struct wolfssl_ctx *)connssl->backend;
  struct Curl_easy *data = CF_DATA_CURRENT(cf);
  ssize_t nwritten;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `echconfiglist`

```
        rinfo = dns->hinfo;
        if(rinfo && rinfo->echconfiglist) {
          unsigned char *ecl = rinfo->echconfiglist;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `echconfiglist_len`

```
          unsigned char *ecl = rinfo->echconfiglist;
          size_t elen = rinfo->echconfiglist_len;

```

[↑ Back to docs](wolfssl_c_docs.md)

### `ecl`

```
        if(rinfo && rinfo->echconfiglist) {
          unsigned char *ecl = rinfo->echconfiglist;
          size_t elen = rinfo->echconfiglist_len;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](wolfssl_c_docs.md)

### `elapsed_ms`

```
  struct curltime now = Curl_now();
  timediff_t elapsed_ms = Curl_timediff(now, mb->time);
  timediff_t timeout_ms = cfg->ca_cache_timeout * (timedif...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `elen`

```
          unsigned char *ecl = rinfo->echconfiglist;
          size_t elen = rinfo->echconfiglist_len;

```

[↑ Back to docs](wolfssl_c_docs.md)

### `elif`

```
  return msnprintf(buffer, size, "wolfSSL/%s", wolfSSL_lib_version());
#elif defined(WOLFSSL_VERSION)
  return msnprintf(buffer, size, "wolfSSL/%s", W...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `else`

```
#define USE_BIO_CHAIN
#else
#undef USE_BIO_CHAIN
```

[↑ Back to docs](wolfssl_c_docs.md)

### `enable`

```
 * SSL_get_client_random and wolfSSL_get_keys require OPENSSL_EXTRA
 * (--enable-opensslextra or --enable-all).
 */
```

[↑ Back to docs](wolfssl_c_docs.md)

### `enabled`

```

  if(!ssl || !Curl_tls_keylog_enabled()) {
    return 0;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `enabling`

```

/* HAVE_ALPN is wolfSSL's build time symbol for enabling ALPN in options.h. */
#ifndef HAVE_ALPN
```

[↑ Back to docs](wolfssl_c_docs.md)

### `encrypt`

```
  wolfssl_recv,                    /* recv decrypted data */
  wolfssl_send,                    /* send data to encrypt */
};
```

[↑ Back to docs](wolfssl_c_docs.md)

### `end`

```
#define HAVE_ALPN
#endif
#endif
```

[↑ Back to docs](wolfssl_c_docs.md)

### `endif`

```
#define HAVE_ALPN
#endif
#endif
```

[↑ Back to docs](wolfssl_c_docs.md)


## F

### `FALLTHROUGH`

```
#endif
    FALLTHROUGH();
  default:
```

[↑ Back to docs](wolfssl_c_docs.md)

### `FALSE`

```
#ifdef HAVE_SNI
  bool sni = FALSE;
#define use_sni(x)  sni = (x)
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Fail`

```
   * SSL_version since the latter relies on OPENSSL_ALL (--enable-opensslall or
   * --enable-all). Failing to perform this check could result in an u...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Failed`

```
                            (unsigned short)sni_len) != 1) {
        failf(data, "Failed to set SNI");
        return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Failing`

```
   * SSL_version since the latter relies on OPENSSL_ALL (--enable-opensslall or
   * --enable-all). Failing to perform this check could result in an u...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Find`

```
  if(ssl_connect_1 == connssl->connecting_state) {
    /* Find out how much more time we are allowed */
    const timediff_t timeout_ms = Curl_timelef...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `For`

```
 * option is not set, then TLS 1.3 will not be logged.
 * For TLS 1.2 and before, we use wolfSSL_get_keys().
 * SSL_get_client_random and wolfSSL_get_...
```

[↑ Back to docs](wolfssl_c_docs.md)


## G

### `GREASE`

```
    }
    if(data->set.tls_ech == CURLECH_GREASE) {
      infof(data, "ECH: GREASE'd ECH not yet supported for wolfSSL");
```

[↑ Back to docs](wolfssl_c_docs.md)


## H

### `HAVE_ALPN`

```

/* HAVE_ALPN is wolfSSL's build time symbol for enabling ALPN in options.h. */
#ifndef HAVE_ALPN
```

[↑ Back to docs](wolfssl_c_docs.md)

### `HAVE_SECRET_CALLBACK`

```
 * The TLS 1.3 secret callback (wolfSSL_set_tls13_secret_cb) was added in
 * wolfSSL 4.4.0, but requires the -DHAVE_SECRET_CALLBACK build option. If t...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `HAVE_SECURE_RENEGOTIATION`

```

#ifdef HAVE_SECURE_RENEGOTIATION
  if(wolfSSL_UseSecureRenegotiation(backend->handle) != SSL_SUCCESS) {
```

[↑ Back to docs](wolfssl_c_docs.md)

### `HAVE_SNI`

```
#endif
#ifdef HAVE_SNI
  bool sni = FALSE;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `HAVE_WOLFSSL_FULL_BIO`

```

#if defined(HAVE_WOLFSSL_FULL_BIO) && HAVE_WOLFSSL_FULL_BIO
#define USE_BIO_CHAIN
```

[↑ Back to docs](wolfssl_c_docs.md)

### `HAVE_WOLFSSL_GET_PEER_CERTIFICATE`

```
#ifndef KEEP_PEER_CERT
#if defined(HAVE_WOLFSSL_GET_PEER_CERTIFICATE) || \
    (defined(OPENSSL_EXTRA) && !defined(NO_CERTS))
```

[↑ Back to docs](wolfssl_c_docs.md)

### `HAVE_WOLFSSL_USEALPN`

```
#ifndef HAVE_ALPN
#ifdef HAVE_WOLFSSL_USEALPN
#define HAVE_ALPN
```

[↑ Back to docs](wolfssl_c_docs.md)

### `HTTPS`

```

          infof(data, "ECH: ECHConfig from DoH HTTPS RR");
          if(wolfSSL_SetEchConfigs(backend->handle, ecl, (word32) elen) !=
```

[↑ Back to docs](wolfssl_c_docs.md)


## I

### `INCOMPLETE_DATA`

```
       * continue on a DOMAIN_NAME_MISMATCH, i.e. 'ssl_config.verifyhost
       * == 0', CyaSSL version 2.4.0 will fail with an INCOMPLETE_DATA
      ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `INT_MAX`

```
    (struct wolfssl_ctx *)connssl->backend;
  int memlen = (len > (size_t)INT_MAX) ? INT_MAX : (int)len;
  int rc;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Ignored`

```
      /* Client Random and master secrets are no longer needed, erase these.
       * Ignored while the handshake is still in progress. */
      wolfS...
```

[↑ Back to docs](wolfssl_c_docs.md)


## J

### `Just`

```
      else {
        /* Just continue with a warning if no strict certificate
           verification is required. */
```

[↑ Back to docs](wolfssl_c_docs.md)


## K

### `KEEP_PEER_CERT`

```

/* KEEP_PEER_CERT is a product of the presence of build time symbol
   OPENSSL_EXTRA without NO_CERTS, depending on the version. KEEP_PEER_CERT is
```

[↑ Back to docs](wolfssl_c_docs.md)

### `KEM`

```
    if(wolfSSL_UseKeyShare(backend->handle, pqkem) != WOLFSSL_SUCCESS) {
      failf(data, "unable to use PQ KEM");
    }
```

[↑ Back to docs](wolfssl_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](wolfssl_c_docs.md)

### `KYBER_LEVEL1`

```
static const struct group_name_map gnm[] = {
  { WOLFSSL_KYBER_LEVEL1, "KYBER_LEVEL1" },
  { WOLFSSL_KYBER_LEVEL3, "KYBER_LEVEL3" },
```

[↑ Back to docs](wolfssl_c_docs.md)

### `KYBER_LEVEL3`

```
  { WOLFSSL_KYBER_LEVEL1, "KYBER_LEVEL1" },
  { WOLFSSL_KYBER_LEVEL3, "KYBER_LEVEL3" },
  { WOLFSSL_KYBER_LEVEL5, "KYBER_LEVEL5" },
```

[↑ Back to docs](wolfssl_c_docs.md)

### `KYBER_LEVEL5`

```
  { WOLFSSL_KYBER_LEVEL3, "KYBER_LEVEL3" },
  { WOLFSSL_KYBER_LEVEL5, "KYBER_LEVEL5" },
  { WOLFSSL_P256_KYBER_LEVEL1, "P256_KYBER_LEVEL1" },
```

[↑ Back to docs](wolfssl_c_docs.md)


## L

### `LIBWOLFSSL_VERSION_HEX`

```

#if LIBWOLFSSL_VERSION_HEX >= 0x0300d000 /* >= 3.13.0 */
  /* wolfSSL_GetVersion is available since 3.13, we use it instead of
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Let`

```

  /* Let's make an SSL structure */
  if(backend->handle)
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Library`

```
#else
    failf(data, "Library lacks pinning support built-in");
    return CURLE_NOT_BUILT_IN;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Load`

```
#ifndef NO_FILESYSTEM
  /* Load the client certificate, and private key */
  if(ssl_config->primary.clientcert) {
```

[↑ Back to docs](wolfssl_c_docs.md)


## M

### `MPROTO_WSSL_X509_KEY`

```
/* key to use at `multi->proto_hash` */
#define MPROTO_WSSL_X509_KEY   "tls:wssl:x509:share"

```

[↑ Back to docs](wolfssl_c_docs.md)

### `Make`

```
    /* wolfSSL's initial store in CTX is not shareable by default.
     * Make a new one, suitable for adding to the cache. See #14278 */
    X509_STO...
```

[↑ Back to docs](wolfssl_c_docs.md)


## N

### `NO_CERTS`

```
/* KEEP_PEER_CERT is a product of the presence of build time symbol
   OPENSSL_EXTRA without NO_CERTS, depending on the version. KEEP_PEER_CERT is
   ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `NO_FILESYSTEM`

```

#if !defined(NO_FILESYSTEM) && defined(WOLFSSL_SYS_CA_CERTS)
  /* load native CA certificates */
```

[↑ Back to docs](wolfssl_c_docs.md)

### `NO_OLD_TLS`

```
  case CURL_SSLVERSION_TLSv1_0:
#if defined(WOLFSSL_ALLOW_TLSV10) && !defined(NO_OLD_TLS)
    req_method = TLSv1_client_method();
```

[↑ Back to docs](wolfssl_c_docs.md)

### `NULL`

```
  { WOLFSSL_P521_KYBER_LEVEL5, "P521_KYBER_LEVEL5" },
  { 0, NULL }
};
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Note`

```
     * completion via the observation that there is nothing to read or write.
     * Note that OpenSSL SSL_want_read() is always true here. If wolfSSL...
```

[↑ Back to docs](wolfssl_c_docs.md)


## O

### `OPENSSL_ALL`

```
  /* wolfSSL_GetVersion is available since 3.13, we use it instead of
   * SSL_version since the latter relies on OPENSSL_ALL (--enable-opensslall or
...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `OPENSSL_EXTRA`

```
/* KEEP_PEER_CERT is a product of the presence of build time symbol
   OPENSSL_EXTRA without NO_CERTS, depending on the version. KEEP_PEER_CERT is
   ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `OpenSSL`

```
  DEBUGASSERT(data);
  /* OpenSSL catches this case, so should we. */
  if(!buf)
```

[↑ Back to docs](wolfssl_c_docs.md)


## P

### `P256_KYBER_LEVEL1`

```
  { WOLFSSL_KYBER_LEVEL5, "KYBER_LEVEL5" },
  { WOLFSSL_P256_KYBER_LEVEL1, "P256_KYBER_LEVEL1" },
  { WOLFSSL_P384_KYBER_LEVEL3, "P384_KYBER_LEVEL3" }...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `P384_KYBER_LEVEL3`

```
  { WOLFSSL_P256_KYBER_LEVEL1, "P256_KYBER_LEVEL1" },
  { WOLFSSL_P384_KYBER_LEVEL3, "P384_KYBER_LEVEL3" },
  { WOLFSSL_P521_KYBER_LEVEL5, "P521_KYBER...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `P521_KYBER_LEVEL5`

```
  { WOLFSSL_P384_KYBER_LEVEL3, "P384_KYBER_LEVEL3" },
  { WOLFSSL_P521_KYBER_LEVEL5, "P521_KYBER_LEVEL5" },
  { 0, NULL }
```

[↑ Back to docs](wolfssl_c_docs.md)

### `PEM`

```
  if(!type || !type[0])
    return SSL_FILETYPE_PEM;
  if(strcasecompare(type, "PEM"))
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](wolfssl_c_docs.md)


## R

### `RFC2818`

```

  /* Enable RFC2818 checks */
  if(conn_config->verifyhost) {
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Random`

```
  if(Curl_tls_keylog_enabled()) {
    /* Ensure the Client Random is preserved. */
    wolfSSL_KeepArrays(backend->handle);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Reset`

```

  /* Reset our connect state machine */
  connssl->connecting_state = ssl_connect_1;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Run`

```

    /* Run transaction, and return to the caller if it failed or if
     * this connection is part of a multi handle and this loop would
```

[↑ Back to docs](wolfssl_c_docs.md)


## S

### `SERVER_HANDSHAKE_TRAFFIC_SECRET`

```
    break;
  case SERVER_HANDSHAKE_TRAFFIC_SECRET:
    label = "SERVER_HANDSHAKE_TRAFFIC_SECRET";
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SERVER_TRAFFIC_SECRET`

```
    break;
  case SERVER_TRAFFIC_SECRET:
    label = "SERVER_TRAFFIC_SECRET_0";
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SERVER_TRAFFIC_SECRET_0`

```
  case SERVER_TRAFFIC_SECRET:
    label = "SERVER_TRAFFIC_SECRET_0";
    break;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SHA256pw`

```
{
  wc_Sha256 SHA256pw;
  (void)unused;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SNI`

```
#endif
#ifdef HAVE_SNI
  bool sni = FALSE;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SOCKERRNO`

```
                               sizeof(error_buffer)),
              SOCKERRNO);
      }
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL`

```
/*
 * Source file for all wolfSSL specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL3_RANDOM_SIZE`

```
  const char *label;
  unsigned char client_random[SSL3_RANDOM_SIZE];
  (void)ctx;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSLSUPP_CAINFO_BLOB`

```
  SSLSUPP_CA_PATH |
  SSLSUPP_CAINFO_BLOB |
#ifdef USE_ECH
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSLSUPP_CA_CACHE`

```
  SSLSUPP_SSL_CTX |
  SSLSUPP_CA_CACHE,

```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSLSUPP_CA_PATH`

```
#endif
  SSLSUPP_CA_PATH |
  SSLSUPP_CAINFO_BLOB |
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSLSUPP_ECH`

```
#ifdef USE_ECH
  SSLSUPP_ECH |
#endif
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSLSUPP_HTTPS_PROXY`

```
#ifdef USE_BIO_CHAIN
  SSLSUPP_HTTPS_PROXY |
#endif
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSLSUPP_PINNEDPUBKEY`

```
#ifdef KEEP_PEER_CERT
  SSLSUPP_PINNEDPUBKEY |
#endif
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSLSUPP_SSL_CTX`

```
#endif
  SSLSUPP_SSL_CTX |
  SSLSUPP_CA_CACHE,
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL_ALPN_NOT_FOUND`

```
    }
    else if(rc == SSL_ALPN_NOT_FOUND)
      Curl_alpn_set_negotiated(cf, data, NULL, 0);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL_CTX_set1_curves_list`

```
    {
      if(!SSL_CTX_set1_curves_list(backend->ctx, curves)) {
        failf(data, "failed setting curves list: '%s'", curves);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL_CTX_set_cipher_list`

```
  if(ciphers) {
    if(!SSL_CTX_set_cipher_list(backend->ctx, ciphers)) {
      failf(data, "failed setting cipher list: %s", ciphers);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL_ERROR_NONE`

```
      break;
    case SSL_ERROR_NONE: /* just did not get anything */
    case SSL_ERROR_WANT_READ:
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL_ERROR_WANT_READ`

```

    if(SSL_ERROR_WANT_READ == detail) {
      connssl->io_need = CURL_SSL_IO_NEED_RECV;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL_ERROR_WANT_WRITE`

```
    }
    else if(SSL_ERROR_WANT_WRITE == detail) {
      connssl->io_need = CURL_SSL_IO_NEED_SEND;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL_ERROR_ZERO_RETURN`

```
    err = wolfSSL_get_error(wctx->handle, nread);
    if(!nread && err == SSL_ERROR_ZERO_RETURN) {
      bool input_pending;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL_FAILURE`

```
                    connssl->peer.sni : connssl->peer.hostname;
    if(wolfSSL_check_domain_name(backend->handle, snihost) == SSL_FAILURE)
      retur...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL_FILETYPE_ASN1`

```
  if(strcasecompare(type, "DER"))
    return SSL_FILETYPE_ASN1;
  return -1;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL_FILETYPE_PEM`

```
  if(!type || !type[0])
    return SSL_FILETYPE_PEM;
  if(strcasecompare(type, "PEM"))
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL_SENT_SHUTDOWN`

```
  *done = FALSE;
  if(!(wolfSSL_get_shutdown(wctx->handle) & SSL_SENT_SHUTDOWN)) {
    /* We have not started the shutdown from our side yet. Check
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL_SUCCESS`

```
  if(wolfSSL_get_keys(ssl, &ms, &msLen, &sr, &srLen, &cr, &crLen) !=
     SSL_SUCCESS) {
    return;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL_VERIFY_NONE`

```
                         conn_config->verifypeer?SSL_VERIFY_PEER:
                         SSL_VERIFY_NONE, NULL);

```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL_VERIFY_PEER`

```
  wolfSSL_CTX_set_verify(backend->ctx,
                         conn_config->verifypeer?SSL_VERIFY_PEER:
                         SSL_VERIFY_NONE, NUL...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL_connect`

```
  connssl->io_need = CURL_SSL_IO_NEED_NONE;
  ret = wolfSSL_connect(backend->handle);

```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL_get_client_random`

```
 * For TLS 1.2 and before, we use wolfSSL_get_keys().
 * SSL_get_client_random and wolfSSL_get_keys require OPENSSL_EXTRA
 * (--enable-opensslextra or...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL_get_verify_result`

```
   * anyway. In the latter case the result of the verification is checked with
   * SSL_get_verify_result() below. */
  wolfSSL_CTX_set_verify(backend...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL_set_fd`

```
  /* pass the raw socket into the SSL layer */
  if(!wolfSSL_set_fd(backend->handle,
                     (int)Curl_conn_cf_get_socket(cf, data))) {
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL_set_min_proto_version`

```
    if(trying_ech_now
       && SSL_set_min_proto_version(backend->handle, TLS1_3_VERSION) != 1) {
      infof(data, "ECH: cannot force TLSv1.3 [ERROR...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL_set_session`

```
      /* we got a session id, use it! */
      if(!SSL_set_session(backend->handle, ssl_sessionid)) {
        Curl_ssl_delsessionid(data, ssl_sessioni...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL_version`

```
  /* wolfSSL_GetVersion is available since 3.13, we use it instead of
   * SSL_version since the latter relies on OPENSSL_ALL (--enable-opensslall or
...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL_want_read`

```
     *
     * During the handshake (ret==-1), wolfSSL_want_read() is true as it waits
     * for the server response. At that point the master secret ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSL_write`

```

  rc = wolfSSL_write(backend->handle, mem, memlen);
  if(rc <= 0) {
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SSLv23_client_method`

```
    /* minimum protocol version is set later after the CTX object is created */
    req_method = SSLv23_client_method();
#else
```

[↑ Back to docs](wolfssl_c_docs.md)

### `STRING_ECH_CONFIG`

```
    if(data->set.tls_ech & CURLECH_CLA_CFG
       && data->set.str[STRING_ECH_CONFIG]) {
      char *b64val = data->set.str[STRING_ECH_CONFIG];
```

[↑ Back to docs](wolfssl_c_docs.md)

### `STRING_ECH_PUBLIC`

```

    if(data->set.str[STRING_ECH_PUBLIC]) {
      infof(data, "ECH: outername not (yet) supported with wolfSSL");
```

[↑ Back to docs](wolfssl_c_docs.md)

### `STRING_SSL_PINNEDPUBLICKEY`

```
  const char * const pinnedpubkey = Curl_ssl_cf_is_proxy(cf)?
    data->set.str[STRING_SSL_PINNEDPUBLICKEY_PROXY]:
    data->set.str[STRING_SSL_PINNED...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `STRING_SSL_PINNEDPUBLICKEY_PROXY`

```
  const char * const pinnedpubkey = Curl_ssl_cf_is_proxy(cf)?
    data->set.str[STRING_SSL_PINNEDPUBLICKEY_PROXY]:
    data->set.str[STRING_SSL_PINNED...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `See`

```
    /* wolfSSL's initial store in CTX is not shareable by default.
     * Make a new one, suitable for adding to the cache. See #14278 */
    X509_STO...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Server`

```
      else if(!cf->next->cft->is_alive(cf->next, data, &input_pending)) {
        /* Server closed the connection after its closy notify. It
         ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Setup`

```
/*
 * This function loads all the client/CA certificates and CRLs. Setup the TLS
 * layer and do all necessary magic.
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Should`

```
  if(SSL_get_client_random(ssl, client_random, SSL3_RANDOM_SIZE) == 0) {
    /* Should never happen as wolfSSL_KeepArrays() was called before. */
    ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Since`

```
   - the symbols detected by curl's configure
   Since they are markedly different from one another, and one or the other may
   not be available, we ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Source`

```
/*
 * Source file for all wolfSSL specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](wolfssl_c_docs.md)

### `SubjectAltNames`

```
    /* There is no easy way to override only the CN matching.
     * This will enable the override of both mismatching SubjectAltNames
     * as also ...
```

[↑ Back to docs](wolfssl_c_docs.md)


## T

### `TLS`

```
/*
 * Source file for all wolfSSL specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
```

[↑ Back to docs](wolfssl_c_docs.md)

### `TLS1_3_VERSION`

```
    if(trying_ech_now
       && SSL_set_min_proto_version(backend->handle, TLS1_3_VERSION) != 1) {
      infof(data, "ECH: cannot force TLSv1.3 [ERROR...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `TLSv1`

```
  case CURL_SSLVERSION_DEFAULT:
  case CURL_SSLVERSION_TLSv1:
#if LIBWOLFSSL_VERSION_HEX >= 0x03003000 /* >= 3.3.0 */
```

[↑ Back to docs](wolfssl_c_docs.md)

### `TLSv1_1_client_method`

```
#ifndef NO_OLD_TLS
    req_method = TLSv1_1_client_method();
    use_sni(TRUE);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `TLSv1_2_client_method`

```
#ifndef WOLFSSL_NO_TLS12
    req_method = TLSv1_2_client_method();
    use_sni(TRUE);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `TLSv1_client_method`

```
          "TLS 1.0 is used exclusively");
    req_method = TLSv1_client_method();
#endif
```

[↑ Back to docs](wolfssl_c_docs.md)

### `TRUE`

```
  else if(nread == 0)
    connssl->peer_closed = TRUE;
  return (int)nread;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `That`

```

  /* Check for a missing master secret and skip logging. That can happen if
   * curl rejects the server certificate and aborts the handshake.
```

[↑ Back to docs](wolfssl_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `There`

```
    }
    /* There is no easy way to override only the CN matching.
     * This will enable the override of both mismatching SubjectAltNames
```

[↑ Back to docs](wolfssl_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](wolfssl_c_docs.md)


## U

### `UINT_MAX`

```
    return CURLE_FAILED_INIT;
  if(length > UINT_MAX)
    return CURLE_FAILED_INIT;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `UNUSED_PARAM`

```
static void *wolfssl_get_internals(struct ssl_connect_data *connssl,
                                   CURLINFO info UNUSED_PARAM)
{
```

[↑ Back to docs](wolfssl_c_docs.md)

### `USE_BIO_CHAIN`

```
#if defined(HAVE_WOLFSSL_FULL_BIO) && HAVE_WOLFSSL_FULL_BIO
#define USE_BIO_CHAIN
#else
```

[↑ Back to docs](wolfssl_c_docs.md)

### `USE_ECH`

```

#ifdef USE_ECH
# include "curl_base64.h"
```

[↑ Back to docs](wolfssl_c_docs.md)

### `USE_WOLFSSL`

```

#ifdef USE_WOLFSSL

```

[↑ Back to docs](wolfssl_c_docs.md)

### `USHRT_MAX`

```
    size_t sni_len = strlen(connssl->peer.sni);
    if((sni_len < USHRT_MAX)) {
      if(wolfSSL_CTX_UseSNI(backend->ctx, WOLFSSL_SNI_HOST_NAME,
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Unknown`

```
  if(!*buf) {
    const char *msg = error ? "Unknown error" : "No error";
    strncpy(buf, msg, size - 1);
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Unrecognized`

```
  default:
    failf(data, "Unrecognized parameter passed via CURLOPT_SSLVERSION");
    return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](wolfssl_c_docs.md)


## V

### `VTLS_INFOF_ALPN_OFFER_1STR`

```
    }
    infof(data, VTLS_INFOF_ALPN_OFFER_1STR, proto.data);
  }
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Versions`

```
#if LIBWOLFSSL_VERSION_HEX > 0x03004006 /* > 3.4.6 */
    /* Versions 3.3.0 to 3.4.6 we know the minimum protocol version is
     * whatever minimum v...
```

[↑ Back to docs](wolfssl_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WC_RNG`

```
{
  WC_RNG rng;
  (void)data;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_ALLOW_TLSV10`

```
  case CURL_SSLVERSION_TLSv1_0:
#if defined(WOLFSSL_ALLOW_TLSV10) && !defined(NO_OLD_TLS)
    req_method = TLSv1_client_method();
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_ALPN_CONTINUE_ON_MISMATCH`

```
                       (char *)proto.data, (unsigned int)proto.len,
                       WOLFSSL_ALPN_CONTINUE_ON_MISMATCH) != SSL_SUCCESS) {
      ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_BIO`

```

static int wolfssl_bio_cf_create(WOLFSSL_BIO *bio)
{
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_BIO_METHOD`

```

static WOLFSSL_BIO_METHOD *wolfssl_bio_cf_method = NULL;

```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_FILETYPE_ASN1`

```
    }
    else if(file_type == WOLFSSL_FILETYPE_ASN1) {
      if(wolfSSL_CTX_use_certificate_file(backend->ctx,
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_FILETYPE_PEM`

```

    if(file_type == WOLFSSL_FILETYPE_PEM) {
      if(wolfSSL_CTX_use_certificate_chain_file(backend->ctx,
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_HAVE_KYBER`

```

#ifdef WOLFSSL_HAVE_KYBER
struct group_name_map {
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_KYBER_LEVEL1`

```
static const struct group_name_map gnm[] = {
  { WOLFSSL_KYBER_LEVEL1, "KYBER_LEVEL1" },
  { WOLFSSL_KYBER_LEVEL3, "KYBER_LEVEL3" },
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_KYBER_LEVEL3`

```
  { WOLFSSL_KYBER_LEVEL1, "KYBER_LEVEL1" },
  { WOLFSSL_KYBER_LEVEL3, "KYBER_LEVEL3" },
  { WOLFSSL_KYBER_LEVEL5, "KYBER_LEVEL5" },
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_KYBER_LEVEL5`

```
  { WOLFSSL_KYBER_LEVEL3, "KYBER_LEVEL3" },
  { WOLFSSL_KYBER_LEVEL5, "KYBER_LEVEL5" },
  { WOLFSSL_P256_KYBER_LEVEL1, "P256_KYBER_LEVEL1" },
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_LOAD_FLAG_IGNORE_ERR`

```
                                           ssl_capath,
                                           WOLFSSL_LOAD_FLAG_IGNORE_ERR);
    if(SSL_SUCCESS !=...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_METHOD`

```
  const struct ssl_config_data *ssl_config = Curl_ssl_cf_get_config(cf, data);
  WOLFSSL_METHOD* req_method = NULL;
#ifdef WOLFSSL_HAVE_KYBER
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_NO_TLS12`

```
  case CURL_SSLVERSION_TLSv1_2:
#ifndef WOLFSSL_NO_TLS12
    req_method = TLSv1_2_client_method();
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_OPTIONS_IGNORE_SYS`

```

#define WOLFSSL_OPTIONS_IGNORE_SYS
#include <wolfssl/version.h>
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_P256_KYBER_LEVEL1`

```
  { WOLFSSL_KYBER_LEVEL5, "KYBER_LEVEL5" },
  { WOLFSSL_P256_KYBER_LEVEL1, "P256_KYBER_LEVEL1" },
  { WOLFSSL_P384_KYBER_LEVEL3, "P384_KYBER_LEVEL3" }...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_P384_KYBER_LEVEL3`

```
  { WOLFSSL_P256_KYBER_LEVEL1, "P256_KYBER_LEVEL1" },
  { WOLFSSL_P384_KYBER_LEVEL3, "P384_KYBER_LEVEL3" },
  { WOLFSSL_P521_KYBER_LEVEL5, "P521_KYBER...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_P521_KYBER_LEVEL5`

```
  { WOLFSSL_P384_KYBER_LEVEL3, "P384_KYBER_LEVEL3" },
  { WOLFSSL_P521_KYBER_LEVEL5, "P521_KYBER_LEVEL5" },
  { 0, NULL }
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_SESSION`

```
    /* wolfSSL_get1_session allocates memory that has to be freed. */
    WOLFSSL_SESSION *our_ssl_sessionid = wolfSSL_get1_session(backend->handle);

```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_SNI_HOST_NAME`

```
    if((sni_len < USHRT_MAX)) {
      if(wolfSSL_CTX_UseSNI(backend->ctx, WOLFSSL_SNI_HOST_NAME,
                            connssl->peer.sni,
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_SSLV3`

```
  switch(wolfSSL_GetVersion(ssl)) {
  case WOLFSSL_SSLV3:
  case WOLFSSL_TLSV1:
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_SUCCESS`

```
  if(ssl_config->native_ca_store) {
    if(wolfSSL_CTX_load_system_CA_certs(wssl->ctx) != WOLFSSL_SUCCESS) {
      infof(data, "error importing native...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_SYS_CA_CERTS`

```

#if !defined(NO_FILESYSTEM) && defined(WOLFSSL_SYS_CA_CERTS)
  /* load native CA certificates */
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_TLS13`

```
 */
#if defined(HAVE_SECRET_CALLBACK) && defined(WOLFSSL_TLS13)
static int
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_TLSV1`

```
  case WOLFSSL_SSLV3:
  case WOLFSSL_TLSV1:
  case WOLFSSL_TLSV1_1:
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_TLSV1_1`

```
  case WOLFSSL_TLSV1:
  case WOLFSSL_TLSV1_1:
  case WOLFSSL_TLSV1_2:
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_TLSV1_2`

```
  case WOLFSSL_TLSV1_1:
  case WOLFSSL_TLSV1_2:
    break;
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_TLSV1_3`

```
#ifdef WOLFSSL_TLS13
       && (wolfSSL_CTX_SetMinVersion(backend->ctx, WOLFSSL_TLSV1_3) != 1)
#endif
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_VERSION`

```

#if LIBWOLFSSL_VERSION_HEX >= 0x0300d000 /* >= 3.13.0 */
  /* wolfSSL_GetVersion is available since 3.13, we use it instead of
```

[↑ Back to docs](wolfssl_c_docs.md)

### `WOLFSSL_X509_STORE`

```
  char *CAfile;         /* CAfile path used to generate X509 store */
  WOLFSSL_X509_STORE *store; /* cached X509 store or NULL if none */
  struct cu...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `When`

```
#else
      /* When the wolfssl_check_domain_name() is used and you desire to
       * continue on a DOMAIN_NAME_MISMATCH, i.e. 'ssl_config.verifyhost
```

[↑ Back to docs](wolfssl_c_docs.md)

### `Wolfssl_check_domain_name`

```
       * error. The only way to do this is currently to switch the
       * Wolfssl_check_domain_name() in and out based on the
       * 'ssl_config.v...
```

[↑ Back to docs](wolfssl_c_docs.md)


## X

### `X509`

```
                                    struct Curl_easy *data,
                                    X509_STORE *store,
                                   ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `X509_STORE`

```
                                    struct Curl_easy *data,
                                    X509_STORE *store,
                                   ...
```

[↑ Back to docs](wolfssl_c_docs.md)

### `X509_STORE_free`

```
  if(share->store) {
    wolfSSL_X509_STORE_free(share->store);
  }
```

[↑ Back to docs](wolfssl_c_docs.md)


## Y

### `Yes`

```
      bool input_pending;
      /* Yes, it did. */
      if(!send_shutdown) {
```

[↑ Back to docs](wolfssl_c_docs.md)

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](wolfssl_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
