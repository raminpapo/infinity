# Keywords Index: gtls.c

**Source:** `third_party/curl/lib/vtls/gtls.c`
**Total Keywords:** 500

---


## A

### `AES`

```
#define QUIC_PRIORITY \
  "NORMAL:-VERS-ALL:+VERS-TLS1.3:-CIPHER-ALL:+AES-128-GCM:+AES-256-GCM:" \
  "+CHACHA20-POLY1305:+AES-128-CCM:-GROUP-ALL:+GROU...
```

[↑ Back to docs](gtls_c_docs.md)

### `AF_INET`

```

    if(Curl_inet_pton(AF_INET, peer->hostname, addrbuf) > 0)
      addrlen = 4;
```

[↑ Back to docs](gtls_c_docs.md)

### `AF_INET6`

```
#ifdef USE_IPV6
    else if(Curl_inet_pton(AF_INET6, peer->hostname, addrbuf) > 0)
      addrlen = 16;
```

[↑ Back to docs](gtls_c_docs.md)

### `ALL`

```
#define QUIC_PRIORITY \
  "NORMAL:-VERS-ALL:+VERS-TLS1.3:-CIPHER-ALL:+AES-128-GCM:+AES-256-GCM:" \
  "+CHACHA20-POLY1305:+AES-128-CCM:-GROUP-ALL:+GROU...
```

[↑ Back to docs](gtls_c_docs.md)

### `ALPN`

```

  /* convert the ALPN string from our arguments to a list of strings
   * that gnutls wants and will convert internally back to this very
```

[↑ Back to docs](gtls_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](gtls_c_docs.md)

### `ARCFOUR`

```

#define GNUTLS_CIPHERS "NORMAL:-ARCFOUR-128:-CTYPE-ALL:+CTYPE-X509"
/* If GnuTLS was compiled without support for SRP it will error out if SRP is
```

[↑ Back to docs](gtls_c_docs.md)

### `ARRAYSIZE`

```

#ifndef ARRAYSIZE
#define ARRAYSIZE(A) (sizeof(A)/sizeof((A)[0]))
```

[↑ Back to docs](gtls_c_docs.md)

### `ASN`

```
  gnutls_datum_t certfields;
  char certname[65] = ""; /* limited to 64 chars by ASN.1 */
  size_t size;
```

[↑ Back to docs](gtls_c_docs.md)

### `After`

```
    if(!backend->gtls.shared_creds->trust_setup) {
      /* After having send off the ClientHello, we prepare the trust
       * store to verify the c...
```

[↑ Back to docs](gtls_c_docs.md)

### `abstract`

```

#include <gnutls/abstract.h>
#include <gnutls/gnutls.h>
```

[↑ Back to docs](gtls_c_docs.md)

### `account`

```
     given hostname. This is a basic implementation of the matching described
     in RFC2818 (HTTPS), which takes into account wildcards, and the sub...
```

[↑ Back to docs](gtls_c_docs.md)

### `activated`

```
      if(config->verifypeer) {
        failf(data, "server certificate not activated yet.");
        *certverifyresult = GNUTLS_CERT_NOT_ACTIVATED;
```

[↑ Back to docs](gtls_c_docs.md)

### `activation`

```

  certclock = gnutls_x509_crt_get_activation_time(x509_cert);

```

[↑ Back to docs](gtls_c_docs.md)

### `add`

```

  if(!Curl_hash_add2(&data->multi->proto_hash,
                    (void *)MPROTO_GTLS_X509_KEY,
```

[↑ Back to docs](gtls_c_docs.md)

### `addrbuf`

```
#endif
    unsigned char addrbuf[sizeof(struct use_addr)];
    size_t addrlen = 0;
```

[↑ Back to docs](gtls_c_docs.md)

### `address`

```
     use that and fallback to the hostname only if there is no SNI (like for
     IP addresses) */
  rc = (int)gnutls_x509_crt_check_hostname(x509_cer...
```

[↑ Back to docs](gtls_c_docs.md)

### `addresses`

```
     use that and fallback to the hostname only if there is no SNI (like for
     IP addresses) */
  rc = (int)gnutls_x509_crt_check_hostname(x509_cer...
```

[↑ Back to docs](gtls_c_docs.md)

### `addrlen`

```
    unsigned char addrbuf[sizeof(struct use_addr)];
    size_t addrlen = 0;

```

[↑ Back to docs](gtls_c_docs.md)

### `adds`

```
    !ssl_config->native_ca_store &&
    !conn_config->clientcert; /* GnuTLS adds client cert to its credentials! */

```

[↑ Back to docs](gtls_c_docs.md)

### `adjust_pollset`

```
  gtls_connect_nonblocking,      /* connect_nonblocking */
  Curl_ssl_adjust_pollset,       /* adjust_pollset */
  gtls_get_internals,            /* g...
```

[↑ Back to docs](gtls_c_docs.md)

### `affiliation`

```
          case GNUTLS_X509_CRLREASON_AFFILIATIONCHANGED:
            crl_reason = "affiliation has changed";
            break;
```

[↑ Back to docs](gtls_c_docs.md)

### `after`

```
  (void)incoming;
  if(when) { /* after message has been processed */
    struct Curl_easy *data = CF_DATA_CURRENT(cf);
```

[↑ Back to docs](gtls_c_docs.md)

### `again`

```
                    sc, gtls_shared_creds_hash_free)) {
    Curl_gtls_shared_creds_free(&sc); /* down reference again */
    return;
```

[↑ Back to docs](gtls_c_docs.md)

### `against`

```
  if(connssl->state == ssl_connection_complete)
    /* to make us tolerant against being called more than once for the
       same connection */
```

[↑ Back to docs](gtls_c_docs.md)

### `alen`

```
    gnutls_datum_t alpns[5];
    size_t i, alen = alpn_len;
    unsigned char *s = (unsigned char *)alpn;
```

[↑ Back to docs](gtls_c_docs.md)

### `alert`

```
      if(rc == GNUTLS_E_WARNING_ALERT_RECEIVED) {
        gnutls_alert_description_t alert = gnutls_alert_get(session);
        strerr = gnutls_alert_...
```

[↑ Back to docs](gtls_c_docs.md)

### `algo`

```
    if(ssl_config->key_passwd) {
      const unsigned int supported_key_encryption_algorithms =
        GNUTLS_PKCS_USE_PKCS12_3DES | GNUTLS_PKCS_USE_...
```

[↑ Back to docs](gtls_c_docs.md)

### `algorithm`

```
    if(ssl_config->key_passwd) {
      const unsigned int supported_key_encryption_algorithms =
        GNUTLS_PKCS_USE_PKCS12_3DES | GNUTLS_PKCS_USE_...
```

[↑ Back to docs](gtls_c_docs.md)

### `all`

```
/*
 * Source file for all GnuTLS-specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
```

[↑ Back to docs](gtls_c_docs.md)

### `allocate`

```

  rc = gnutls_certificate_allocate_credentials(&shared->creds);
  if(rc != GNUTLS_E_SUCCESS) {
```

[↑ Back to docs](gtls_c_docs.md)

### `allocated`

```
    else {
      /* extract session ID to the allocated buffer */
      gnutls_session_get_data(session, connect_sessionid, &connect_idsize);
```

[↑ Back to docs](gtls_c_docs.md)

### `allowed`

```

    /* check allowed time left */
    timeout_ms = Curl_timeleft(data, NULL, duringconnect);
```

[↑ Back to docs](gtls_c_docs.md)

### `alpn`

```
                            struct ssl_peer *peer,
                            const unsigned char *alpn, size_t alpn_len,
                           ...
```

[↑ Back to docs](gtls_c_docs.md)

### `alpn_len`

```
                            struct ssl_peer *peer,
                            const unsigned char *alpn, size_t alpn_len,
                           ...
```

[↑ Back to docs](gtls_c_docs.md)

### `alpn_proto_buf`

```
    (struct gtls_ssl_backend_data *)connssl->backend;
  struct alpn_proto_buf proto;
  CURLcode result;
```

[↑ Back to docs](gtls_c_docs.md)

### `alpns`

```
  if(alpn && alpn_len) {
    gnutls_datum_t alpns[5];
    size_t i, alen = alpn_len;
```

[↑ Back to docs](gtls_c_docs.md)

### `already`

```
    if(timeout_ms < 0) {
      /* no need to continue if time already is up */
      failf(data, "SSL connection timeout");
```

[↑ Back to docs](gtls_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gtls_c_docs.md)

### `alternative`

```
     in RFC2818 (HTTPS), which takes into account wildcards, and the subject
     alternative name PKIX extension. Returns non zero on success, and ze...
```

[↑ Back to docs](gtls_c_docs.md)

### `always`

```
  if(ssl_config->primary.cache_session) {
    /* we always unconditionally get the session id here, as even if we
       already got it from the cache...
```

[↑ Back to docs](gtls_c_docs.md)

### `anchors`

```
  if(cached_creds && !Curl_gtls_shared_creds_up_ref(cached_creds)) {
    CURL_TRC_CF(data, cf, "using shared trust anchors and CRLs");
    Curl_gtls_s...
```

[↑ Back to docs](gtls_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gtls_c_docs.md)

### `anyway`

```
      if(rc < 0)
        infof(data, "error reading native ca store (%s), continuing anyway",
              gnutls_strerror(rc));
```

[↑ Back to docs](gtls_c_docs.md)

### `aprintf`

```
  if(config->username) {
    char *prioritysrp = aprintf("%s:" GNUTLS_SRP, prioritylist);
    if(!prioritysrp)
```

[↑ Back to docs](gtls_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gtls_c_docs.md)

### `arguments`

```

  /* convert the ALPN string from our arguments to a list of strings
   * that gnutls wants and will convert internally back to this very
```

[↑ Back to docs](gtls_c_docs.md)

### `around`

```
  if(ret == GNUTLS_E_REHANDSHAKE) {
    /* BLOCKING call, this is bad but a work-around for now. Fixing this "the
       proper way" takes a whole lot...
```

[↑ Back to docs](gtls_c_docs.md)

### `arrives`

```
  /* Only on TLSv1.2 or lower do we have the session id now. For
   * TLSv1.3 we get it via a SESSION_TICKET message that arrives later. */
  if(gnutl...
```

[↑ Back to docs](gtls_c_docs.md)

### `asked`

```
    /* we always unconditionally get the session id here, as even if we
       already got it from the cache and asked to use it in the connection, it...
```

[↑ Back to docs](gtls_c_docs.md)

### `associate_connection`

```
  gtls_sha256sum,                /* sha256sum */
  NULL,                          /* associate_connection */
  NULL,                          /* disas...
```

[↑ Back to docs](gtls_c_docs.md)

### `attacks`

```
       more of the gnutls_certificate_status_t enumerated elements bitwise
       or'd. To avoid denial of service attacks some default upper limits
 ...
```

[↑ Back to docs](gtls_c_docs.md)

### `auth`

```
#include "vtls_int.h"
#include "vauth/vauth.h"
#include "parsedate.h"
```

[↑ Back to docs](gtls_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gtls_c_docs.md)

### `avoid`

```
       more of the gnutls_certificate_status_t enumerated elements bitwise
       or'd. To avoid denial of service attacks some default upper limits
 ...
```

[↑ Back to docs](gtls_c_docs.md)


## B

### `BLOCKING`

```
  if(ret == GNUTLS_E_REHANDSHAKE) {
    /* BLOCKING call, this is bad but a work-around for now. Fixing this "the
       proper way" takes a whole lot...
```

[↑ Back to docs](gtls_c_docs.md)

### `Before`

```
#if GNUTLS_VERSION_NUMBER < 0x030306
  /* Before 3.3.6, gnutls_x509_crt_check_hostname() did not check IP
     addresses. */
```

[↑ Back to docs](gtls_c_docs.md)

### `Begin`

```

    /* Begin Gyrations to get the public key     */
    gnutls_pubkey_init(&key);
```

[↑ Back to docs](gtls_c_docs.md)

### `back`

```

struct gtls_ssl_backend_data {
  struct gtls_ctx gtls;
```

[↑ Back to docs](gtls_c_docs.md)

### `backend`

```

struct gtls_ssl_backend_data {
  struct gtls_ctx gtls;
```

[↑ Back to docs](gtls_c_docs.md)

### `bad`

```
  if(ret == GNUTLS_E_REHANDSHAKE) {
    /* BLOCKING call, this is bad but a work-around for now. Fixing this "the
       proper way" takes a whole lot...
```

[↑ Back to docs](gtls_c_docs.md)

### `based`

```

  /* Check for time-based validity */
  certclock = gnutls_x509_crt_get_expiration_time(x509_cert);
```

[↑ Back to docs](gtls_c_docs.md)

### `basic`

```
  /* This function will check if the given certificate's subject matches the
     given hostname. This is a basic implementation of the matching descr...
```

[↑ Back to docs](gtls_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](gtls_c_docs.md)

### `been`

```
       already got it from the cache and asked to use it in the connection, it
       might've been rejected and then a new one is in use now and we n...
```

[↑ Back to docs](gtls_c_docs.md)

### `before`

```

  /* Open the file if a TLS or QUIC backend has not done this before. */
  Curl_tls_keylog_open();
```

[↑ Back to docs](gtls_c_docs.md)

### `beg`

```
    for(i = 0; i < cert_list_size; i++) {
      const char *beg = (const char *) chainp[i].data;
      const char *end = beg + chainp[i].size;
```

[↑ Back to docs](gtls_c_docs.md)

### `being`

```
  if(connssl->state == ssl_connection_complete)
    /* to make us tolerant against being called more than once for the
       same connection */
```

[↑ Back to docs](gtls_c_docs.md)

### `bitmask`

```

    /* verify_status is a bitmask of gnutls_certificate_status bits */
    if(verify_status & GNUTLS_CERT_INVALID) {
```

[↑ Back to docs](gtls_c_docs.md)

### `bits`

```
  int algo;
  unsigned int bits;
  gnutls_protocol_t version = gnutls_protocol_get_version(session);
```

[↑ Back to docs](gtls_c_docs.md)

### `bitwise`

```
       status (trusted, invalid etc.). The value of status should be one or
       more of the gnutls_certificate_status_t enumerated elements bitwise...
```

[↑ Back to docs](gtls_c_docs.md)

### `blen`

```

static ssize_t gtls_push(void *s, const void *buf, size_t blen)
{
```

[↑ Back to docs](gtls_c_docs.md)

### `bool`

```
#endif
static bool gtls_inited = FALSE;

```

[↑ Back to docs](gtls_c_docs.md)

### `break`

```
        gtls_update_session_id(cf, data, session);
        break;
      }
```

[↑ Back to docs](gtls_c_docs.md)

### `buf`

```

static ssize_t gtls_push(void *s, const void *buf, size_t blen)
{
```

[↑ Back to docs](gtls_c_docs.md)

### `buff1`

```
  size_t len1 = 0, len2 = 0;
  unsigned char *buff1 = NULL;

```

[↑ Back to docs](gtls_c_docs.md)

### `buffer`

```
{
  struct tm buffer;
  const struct tm *tm = &buffer;
```

[↑ Back to docs](gtls_c_docs.md)

### `buffersize`

```
                         char *buf,
                         size_t buffersize,
                         CURLcode *curlcode)
```

[↑ Back to docs](gtls_c_docs.md)

### `built`

```
  /* Consider the X509 store cacheable if it comes exclusively from a CAfile,
     or no source is provided and we are falling back to OpenSSL's built...
```

[↑ Back to docs](gtls_c_docs.md)

### `bundle`

```
    if(config->CAfile) {
      /* set the trusted CA cert bundle file */
      gnutls_certificate_set_verify_flags(creds,
```

[↑ Back to docs](gtls_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gtls_c_docs.md)


## C

### `CAfile`

```
      gnutls_certificate_free_credentials(shared->creds);
      free(shared->CAfile);
      free(shared);
```

[↑ Back to docs](gtls_c_docs.md)

### `CApath`

```

    if(config->CApath) {
      /* set the trusted CA cert directory */
```

[↑ Back to docs](gtls_c_docs.md)

### `CCC`

```
 * This function is called to shut down the SSL layer but keep the
 * socket open (CCC - Clear Command Channel)
 */
```

[↑ Back to docs](gtls_c_docs.md)

### `CCM`

```
  "NORMAL:-VERS-ALL:+VERS-TLS1.3:-CIPHER-ALL:+AES-128-GCM:+AES-256-GCM:" \
  "+CHACHA20-POLY1305:+AES-128-CCM:-GROUP-ALL:+GROUP-SECP256R1:" \
  "+GROU...
```

[↑ Back to docs](gtls_c_docs.md)

### `CF_DATA_CURRENT`

```
    (struct gtls_ssl_backend_data *)connssl->backend;
  struct Curl_easy *data = CF_DATA_CURRENT(cf);
  ssize_t nwritten;
```

[↑ Back to docs](gtls_c_docs.md)

### `CHACHA20`

```
  "NORMAL:-VERS-ALL:+VERS-TLS1.3:-CIPHER-ALL:+AES-128-GCM:+AES-256-GCM:" \
  "+CHACHA20-POLY1305:+AES-128-CCM:-GROUP-ALL:+GROUP-SECP256R1:" \
  "+GROU...
```

[↑ Back to docs](gtls_c_docs.md)

### `CIPHER`

```
#define QUIC_PRIORITY \
  "NORMAL:-VERS-ALL:+VERS-TLS1.3:-CIPHER-ALL:+AES-128-GCM:+AES-256-GCM:" \
  "+CHACHA20-POLY1305:+AES-128-CCM:-GROUP-ALL:+GROU...
```

[↑ Back to docs](gtls_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gtls_c_docs.md)

### `CRL`

```

  if(config->CRLfile) {
    /* set the CRL list file */
```

[↑ Back to docs](gtls_c_docs.md)

### `CRLfile`

```

  if(config->CRLfile) {
    /* set the CRL list file */
```

[↑ Back to docs](gtls_c_docs.md)

### `CRLs`

```
  if(cached_creds && !Curl_gtls_shared_creds_up_ref(cached_creds)) {
    CURL_TRC_CF(data, cf, "using shared trust anchors and CRLs");
    Curl_gtls_s...
```

[↑ Back to docs](gtls_c_docs.md)

### `CTYPE`

```

#define GNUTLS_CIPHERS "NORMAL:-ARCFOUR-128:-CTYPE-ALL:+CTYPE-X509"
/* If GnuTLS was compiled without support for SRP it will error out if SRP is
```

[↑ Back to docs](gtls_c_docs.md)

### `CURLE_AGAIN`

```
    gnutls_transport_set_errno(backend->gtls.session,
                               (CURLE_AGAIN == result)? EAGAIN : EINVAL);
    nwritten = -1;
```

[↑ Back to docs](gtls_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
  }
  return CURLE_BAD_FUNCTION_ARGUMENT;
}
```

[↑ Back to docs](gtls_c_docs.md)

### `CURLE_FAILED_INIT`

```
      if(slen >= alen)
        return CURLE_FAILED_INIT;
      alpns[i].data = s + 1;
```

[↑ Back to docs](gtls_c_docs.md)

### `CURLE_OK`

```
        if(nonblocking)
          return CURLE_OK;
        else if(timeout_ms) {
```

[↑ Back to docs](gtls_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
      failf(data, "SSL connection timeout");
      return CURLE_OPERATION_TIMEDOUT;
    }
```

[↑ Back to docs](gtls_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!shared)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](gtls_c_docs.md)

### `CURLE_PEER_FAILED_VERIFICATION`

```
        *certverifyresult = GNUTLS_E_NO_CERTIFICATE_FOUND;
        return CURLE_PEER_FAILED_VERIFICATION;
#ifdef USE_GNUTLS_SRP
```

[↑ Back to docs](gtls_c_docs.md)

### `CURLE_RECV_ERROR`

```
                    gnutls_strerror((int)ret), (int)ret);
        result = CURLE_RECV_ERROR;
        goto out;
```

[↑ Back to docs](gtls_c_docs.md)

### `CURLE_SEND_ERROR`

```
      CURLE_AGAIN :
      (backend->gtls.io_result? backend->gtls.io_result : CURLE_SEND_ERROR);

```

[↑ Back to docs](gtls_c_docs.md)

### `CURLE_SSL_CACERT_BADFILE`

```
          ssl_config->certverifyresult = rc;
          return CURLE_SSL_CACERT_BADFILE;
        }
```

[↑ Back to docs](gtls_c_docs.md)

### `CURLE_SSL_CONNECT_ERROR`

```
        failf(data, "select/poll on SSL socket, errno: %d", SOCKERRNO);
        return CURLE_SSL_CONNECT_ERROR;
      }
```

[↑ Back to docs](gtls_c_docs.md)

### `CURLE_SSL_CRL_BADFILE`

```
            config->CRLfile, gnutls_strerror(rc));
      return CURLE_SSL_CRL_BADFILE;
    }
```

[↑ Back to docs](gtls_c_docs.md)

### `CURLE_SSL_INVALIDCERTSTATUS`

```
        failf(data, "No OCSP response received");
        return CURLE_SSL_INVALIDCERTSTATUS;
      }
```

[↑ Back to docs](gtls_c_docs.md)

### `CURLE_SSL_ISSUER_ERROR`

```
      gnutls_x509_crt_deinit(x509_cert);
      return CURLE_SSL_ISSUER_ERROR;
    }
```

[↑ Back to docs](gtls_c_docs.md)

### `CURLE_SSL_PINNEDPUBKEYNOTMATCH`

```
  /* Result is returned to caller */
  CURLcode result = CURLE_SSL_PINNEDPUBKEYNOTMATCH;

```

[↑ Back to docs](gtls_c_docs.md)

### `CURLINFO`

```
static void *gtls_get_internals(struct ssl_connect_data *connssl,
                                CURLINFO info UNUSED_PARAM)
{
```

[↑ Back to docs](gtls_c_docs.md)

### `CURLSSLBACKEND_GNUTLS`

```
const struct Curl_ssl Curl_ssl_gnutls = {
  { CURLSSLBACKEND_GNUTLS, "gnutls" }, /* info */

```

[↑ Back to docs](gtls_c_docs.md)

### `CURL_DISABLE_PROXY`

```
  struct ssl_config_data *ssl_config = Curl_ssl_cf_get_config(cf, data);
#ifndef CURL_DISABLE_PROXY
  const char *pinned_key = Curl_ssl_cf_is_proxy(cf...
```

[↑ Back to docs](gtls_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```

#ifndef CURL_DISABLE_VERBOSE_STRINGS
static void showtime(struct Curl_easy *data,
```

[↑ Back to docs](gtls_c_docs.md)

### `CURL_SOCKET_BAD`

```
      curl_socket_t writefd = (connssl->io_need & CURL_SSL_IO_NEED_SEND)?
                              sockfd:CURL_SOCKET_BAD;
      curl_socket_t re...
```

[↑ Back to docs](gtls_c_docs.md)

### `CURL_SSLVERSION_DEFAULT`

```

  if((ssl_version == CURL_SSLVERSION_DEFAULT) ||
     (ssl_version == CURL_SSLVERSION_TLSv1))
```

[↑ Back to docs](gtls_c_docs.md)

### `CURL_SSLVERSION_MAX_DEFAULT`

```
  if(ssl_version_max == CURL_SSLVERSION_MAX_NONE)
    ssl_version_max = CURL_SSLVERSION_MAX_DEFAULT;

```

[↑ Back to docs](gtls_c_docs.md)

### `CURL_SSLVERSION_MAX_NONE`

```
    ssl_version = CURL_SSLVERSION_TLSv1_0;
  if(ssl_version_max == CURL_SSLVERSION_MAX_NONE)
    ssl_version_max = CURL_SSLVERSION_MAX_DEFAULT;
```

[↑ Back to docs](gtls_c_docs.md)

### `CURL_SSLVERSION_MAX_TLSv1_0`

```
  switch(ssl_version | ssl_version_max) {
  case CURL_SSLVERSION_TLSv1_0 | CURL_SSLVERSION_MAX_TLSv1_0:
    *prioritylist = GNUTLS_CIPHERS ":-VERS-SSL...
```

[↑ Back to docs](gtls_c_docs.md)

### `CURL_SSLVERSION_MAX_TLSv1_1`

```
    return CURLE_OK;
  case CURL_SSLVERSION_TLSv1_0 | CURL_SSLVERSION_MAX_TLSv1_1:
    *prioritylist = GNUTLS_CIPHERS ":-VERS-SSL3.0:-VERS-TLS-ALL:"
```

[↑ Back to docs](gtls_c_docs.md)

### `CURL_SSLVERSION_MAX_TLSv1_2`

```
       (ssl_version_max == CURL_SSLVERSION_MAX_DEFAULT)) {
      ssl_version_max = CURL_SSLVERSION_MAX_TLSv1_2;
    }
```

[↑ Back to docs](gtls_c_docs.md)

### `CURL_SSLVERSION_MAX_TLSv1_3`

```
    if((ssl_version_max != CURL_SSLVERSION_MAX_DEFAULT) &&
       (ssl_version_max < CURL_SSLVERSION_MAX_TLSv1_3)) {
      failf(data, "QUIC needs at ...
```

[↑ Back to docs](gtls_c_docs.md)

### `CURL_SSLVERSION_SSLv2`

```

  if(config->version == CURL_SSLVERSION_SSLv2) {
    failf(data, "GnuTLS does not support SSLv2");
```

[↑ Back to docs](gtls_c_docs.md)

### `CURL_SSLVERSION_SSLv3`

```
  }
  else if(config->version == CURL_SSLVERSION_SSLv3)
    sni = FALSE; /* SSLv3 has no SNI */
```

[↑ Back to docs](gtls_c_docs.md)

### `CURL_SSLVERSION_TLSv1`

```
  if((ssl_version == CURL_SSLVERSION_DEFAULT) ||
     (ssl_version == CURL_SSLVERSION_TLSv1))
    ssl_version = CURL_SSLVERSION_TLSv1_0;
```

[↑ Back to docs](gtls_c_docs.md)

### `CURL_SSLVERSION_TLSv1_0`

```
     (ssl_version == CURL_SSLVERSION_TLSv1))
    ssl_version = CURL_SSLVERSION_TLSv1_0;
  if(ssl_version_max == CURL_SSLVERSION_MAX_NONE)
```

[↑ Back to docs](gtls_c_docs.md)

### `CURL_SSLVERSION_TLSv1_1`

```
    return CURLE_OK;
  case CURL_SSLVERSION_TLSv1_1 | CURL_SSLVERSION_MAX_TLSv1_1:
    *prioritylist = GNUTLS_CIPHERS ":-VERS-SSL3.0:-VERS-TLS-ALL:"
```

[↑ Back to docs](gtls_c_docs.md)

### `CURL_SSLVERSION_TLSv1_2`

```
    return CURLE_OK;
  case CURL_SSLVERSION_TLSv1_2 | CURL_SSLVERSION_MAX_TLSv1_2:
    *prioritylist = GNUTLS_CIPHERS ":-VERS-SSL3.0:-VERS-TLS-ALL:"
```

[↑ Back to docs](gtls_c_docs.md)

### `CURL_SSLVERSION_TLSv1_3`

```
    return CURLE_OK;
  case CURL_SSLVERSION_TLSv1_3 | CURL_SSLVERSION_MAX_TLSv1_3:
    *prioritylist = GNUTLS_CIPHERS ":-VERS-SSL3.0:-VERS-TLS-ALL:"
```

[↑ Back to docs](gtls_c_docs.md)

### `CURL_SSL_IO_NEED_NONE`

```

    connssl->io_need = CURL_SSL_IO_NEED_NONE;
    backend->gtls.io_result = CURLE_OK;
```

[↑ Back to docs](gtls_c_docs.md)

### `CURL_SSL_IO_NEED_RECV`

```
                              sockfd:CURL_SOCKET_BAD;
      curl_socket_t readfd = (connssl->io_need & CURL_SSL_IO_NEED_RECV)?
                       ...
```

[↑ Back to docs](gtls_c_docs.md)

### `CURL_SSL_IO_NEED_SEND`

```
      int what;
      curl_socket_t writefd = (connssl->io_need & CURL_SSL_IO_NEED_SEND)?
                              sockfd:CURL_SOCKET_BAD;
```

[↑ Back to docs](gtls_c_docs.md)

### `CURL_TRC_CF`

```
  nwritten = Curl_conn_cf_send(cf->next, data, buf, blen, &result);
  CURL_TRC_CF(data, cf, "gtls_push(len=%zu) -> %zd, err=%d",
              blen, n...
```

[↑ Back to docs](gtls_c_docs.md)

### `CURLcode`

```
  ssize_t nwritten;
  CURLcode result;

```

[↑ Back to docs](gtls_c_docs.md)

### `Cert`

```
  if(chainp)
    /* convert the given DER or PEM encoded Certificate to the native
       gnutls_x509_crt_t format */
```

[↑ Back to docs](gtls_c_docs.md)

### `Certificate`

```
  if(chainp)
    /* convert the given DER or PEM encoded Certificate to the native
       gnutls_x509_crt_t format */
```

[↑ Back to docs](gtls_c_docs.md)

### `Channel`

```
 * This function is called to shut down the SSL layer but keep the
 * socket open (CCC - Clear Command Channel)
 */
```

[↑ Back to docs](gtls_c_docs.md)

### `Check`

```

  /* Check for time-based validity */
  certclock = gnutls_x509_crt_get_expiration_time(x509_cert);
```

[↑ Back to docs](gtls_c_docs.md)

### `Clear`

```
 * This function is called to shut down the SSL layer but keep the
 * socket open (CCC - Clear Command Channel)
 */
```

[↑ Back to docs](gtls_c_docs.md)

### `ClientHello`

```
    if(!backend->gtls.shared_creds->trust_setup) {
      /* After having send off the ClientHello, we prepare the trust
       * store to verify the c...
```

[↑ Back to docs](gtls_c_docs.md)

### `Command`

```
 * This function is called to shut down the SSL layer but keep the
 * socket open (CCC - Clear Command Channel)
 */
```

[↑ Back to docs](gtls_c_docs.md)

### `Consider`

```

  /* Consider the X509 store cacheable if it comes exclusively from a CAfile,
     or no source is provided and we are falling back to OpenSSL's buil...
```

[↑ Back to docs](gtls_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_alpn_set_negotiated`

```
    if(rc == 0)
      Curl_alpn_set_negotiated(cf, data, proto.data, proto.size);
    else
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_alpn_to_proto_buf`

```
  if(connssl->alpn) {
    result = Curl_alpn_to_proto_buf(&proto, connssl->alpn);
    if(result) {
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_auth_allowed_to_host`

```
#ifdef USE_GNUTLS_SRP
  if(config->username && Curl_auth_allowed_to_host(data)) {
    infof(data, "Using TLS-SRP username: %s", config->username);
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_cfilter`

```
{
  struct Curl_cfilter *cf = s;
  struct ssl_connect_data *connssl = cf->ctx;
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_conn_cf_get_socket`

```
  gnutls_session_t session;
  curl_socket_t sockfd = Curl_conn_cf_get_socket(cf, data);

```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_conn_cf_recv`

```

  nread = Curl_conn_cf_recv(cf->next, data, buf, blen, &result);
  CURL_TRC_CF(data, cf, "glts_pull(len=%zu) -> %zd, err=%d",
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_conn_cf_send`

```
  DEBUGASSERT(data);
  nwritten = Curl_conn_cf_send(cf->next, data, buf, blen, &result);
  CURL_TRC_CF(data, cf, "gtls_push(len=%zu) -> %zd, err=%d",
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_easy`

```
    (struct gtls_ssl_backend_data *)connssl->backend;
  struct Curl_easy *data = CF_DATA_CURRENT(cf);
  ssize_t nwritten;
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_extract_certinfo`

```

      result = Curl_extract_certinfo(data, (int)i, beg, end);
      if(result)
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_gmtime`

```
  char str[96];
  CURLcode result = Curl_gmtime(stamp, &buffer);
  if(result)
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_gtls_client_trust_setup`

```
  if(!backend->gtls.shared_creds->trust_setup) {
    result = Curl_gtls_client_trust_setup(cf, data, &backend->gtls);
    if(result) {
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_gtls_ctx_init`

```

CURLcode Curl_gtls_ctx_init(struct gtls_ctx *gctx,
                            struct Curl_cfilter *cf,
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_gtls_ctx_setup_cb`

```
                            const unsigned char *alpn, size_t alpn_len,
                            Curl_gtls_ctx_setup_cb *cb_setup,
                ...
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_gtls_shared_creds_create`

```

CURLcode Curl_gtls_shared_creds_create(struct Curl_easy *data,
                                       struct gtls_shared_creds **pcreds)
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_gtls_shared_creds_free`

```

void Curl_gtls_shared_creds_free(struct gtls_shared_creds **pcreds)
{
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_gtls_shared_creds_up_ref`

```

CURLcode Curl_gtls_shared_creds_up_ref(struct gtls_shared_creds *creds)
{
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_gtls_verifyserver`

```
CURLcode
Curl_gtls_verifyserver(struct Curl_easy *data,
                       gnutls_session_t session,
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_hash_add2`

```

  if(!Curl_hash_add2(&data->multi->proto_hash,
                    (void *)MPROTO_GTLS_X509_KEY,
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_hash_pick`

```
  if(data->multi) {
    shared_creds = Curl_hash_pick(&data->multi->proto_hash,
                                  (void *)MPROTO_GTLS_X509_KEY,
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_inet_pton`

```

    if(Curl_inet_pton(AF_INET, peer->hostname, addrbuf) > 0)
      addrlen = 4;
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_month`

```
            tm->tm_mday,
            Curl_month[tm->tm_mon],
            tm->tm_year + 1900,
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_none_check_cxn`

```
  gtls_version,                  /* version */
  Curl_none_check_cxn,           /* check_cxn */
  gtls_shutdown,                 /* shutdown */
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_none_close_all`

```
  gtls_close,                    /* close_one */
  Curl_none_close_all,           /* close_all */
  Curl_none_set_engine,          /* set_engine */
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_none_engines_list`

```
  Curl_none_set_engine_default,  /* set_engine_default */
  Curl_none_engines_list,        /* engines_list */
  Curl_none_false_start,         /* fals...
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_none_false_start`

```
  Curl_none_engines_list,        /* engines_list */
  Curl_none_false_start,         /* false_start */
  gtls_sha256sum,                /* sha256sum *...
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_none_set_engine`

```
  Curl_none_close_all,           /* close_all */
  Curl_none_set_engine,          /* set_engine */
  Curl_none_set_engine_default,  /* set_engine_defa...
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_none_set_engine_default`

```
  Curl_none_set_engine,          /* set_engine */
  Curl_none_set_engine_default,  /* set_engine_default */
  Curl_none_engines_list,        /* engine...
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_now`

```
  shared->refcount = 1;
  shared->time = Curl_now();
  *pcreds = shared;
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_pin_peer_pubkey`

```
    /* The one good exit point */
    result = Curl_pin_peer_pubkey(data, pinnedpubkey, buff1, len1);
  } while(0);
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_safefree`

```

  Curl_safefree(buff1);

```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_socket_check`

```

      what = Curl_socket_check(readfd, CURL_SOCKET_BAD, writefd,
                               nonblocking?0:
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_ssl`

```
 *
 * Global GnuTLS init, called from Curl_ssl_init(). This calls functions that
 * are not thread-safe and thus this function itself is not thread-sa...
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_ssl_adjust_pollset`

```
  gtls_connect_nonblocking,      /* connect_nonblocking */
  Curl_ssl_adjust_pollset,       /* adjust_pollset */
  gtls_get_internals,            /* g...
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_ssl_cf_get_config`

```
  struct ssl_primary_config *config = Curl_ssl_cf_get_primary_config(cf);
  struct ssl_config_data *ssl_config = Curl_ssl_cf_get_config(cf, data);
  i...
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_ssl_cf_get_primary_config`

```
{
  struct ssl_primary_config *config = Curl_ssl_cf_get_primary_config(cf);
  struct ssl_config_data *ssl_config = Curl_ssl_cf_get_config(cf, data);
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_ssl_cf_is_proxy`

```
#ifndef CURL_DISABLE_PROXY
  const char *pinned_key = Curl_ssl_cf_is_proxy(cf)?
    data->set.str[STRING_SSL_PINNEDPUBLICKEY_PROXY]:
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_ssl_getsessionid`

```
    Curl_ssl_sessionid_lock(data);
    if(!Curl_ssl_getsessionid(cf, data, peer, &ssl_sessionid, &ssl_idsize)) {
      /* we got a session id, use it!...
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_ssl_gnutls`

```

const struct Curl_ssl Curl_ssl_gnutls = {
  { CURLSSLBACKEND_GNUTLS, "gnutls" }, /* info */
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_ssl_init`

```
 *
 * Global GnuTLS init, called from Curl_ssl_init(). This calls functions that
 * are not thread-safe and thus this function itself is not thread-sa...
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_ssl_init_certinfo`

```

    result = Curl_ssl_init_certinfo(data, (int)cert_list_size);
    if(result)
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_ssl_sessionid_lock`

```
                  connect_idsize);
      Curl_ssl_sessionid_lock(data);
      /* store this session id, takes ownership */
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_ssl_sessionid_unlock`

```
                                      gtls_sessionid_free);
      Curl_ssl_sessionid_unlock(data);
    }
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_ssl_set_sessionid`

```
      /* store this session id, takes ownership */
      result = Curl_ssl_set_sessionid(cf, data, &connssl->peer,
                                   ...
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_timediff`

```
  struct curltime now = Curl_now();
  timediff_t elapsed_ms = Curl_timediff(now, sc->time);
  timediff_t timeout_ms = cfg->ca_cache_timeout * (timedif...
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_timeleft`

```
    /* check allowed time left */
    timeout_ms = Curl_timeleft(data, NULL, duringconnect);

```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_tls_keylog_enabled`

```
  Curl_tls_keylog_open();
  if(Curl_tls_keylog_enabled()) {
    gnutls_session_set_keylog_function(gctx->session, keylog_callback);
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_tls_keylog_open`

```
  /* Open the file if a TLS or QUIC backend has not done this before. */
  Curl_tls_keylog_open();
  if(Curl_tls_keylog_enabled()) {
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_tls_keylog_write`

```

  Curl_tls_keylog_write(label, crandom.data, secret->data, secret->size);
  return 0;
```

[↑ Back to docs](gtls_c_docs.md)

### `Curl_wkday`

```
            text,
            Curl_wkday[tm->tm_wday?tm->tm_wday-1:6],
            tm->tm_mday,
```

[↑ Back to docs](gtls_c_docs.md)

### `ca_cache_timeout`

```
  timediff_t elapsed_ms = Curl_timediff(now, sc->time);
  timediff_t timeout_ms = cfg->ca_cache_timeout * (timediff_t)1000;

```

[↑ Back to docs](gtls_c_docs.md)

### `ca_info_blob`

```
    !conn_config->CApath &&
    !conn_config->ca_info_blob &&
    !ssl_config->primary.CRLfile &&
```

[↑ Back to docs](gtls_c_docs.md)

### `cache`

```
  timediff_t elapsed_ms = Curl_timediff(now, sc->time);
  timediff_t timeout_ms = cfg->ca_cache_timeout * (timediff_t)1000;

```

[↑ Back to docs](gtls_c_docs.md)

### `cache_criteria_met`

```
  struct gtls_shared_creds *cached_creds = NULL;
  bool cache_criteria_met;
  CURLcode result;
```

[↑ Back to docs](gtls_c_docs.md)

### `cache_session`

```

  if(ssl_config->primary.cache_session) {
    /* we always unconditionally get the session id here, as even if we
```

[↑ Back to docs](gtls_c_docs.md)

### `cacheable`

```

  /* Consider the X509 store cacheable if it comes exclusively from a CAfile,
     or no source is provided and we are falling back to OpenSSL's buil...
```

[↑ Back to docs](gtls_c_docs.md)

### `cached_creds`

```
static struct gtls_shared_creds*
gtls_get_cached_creds(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](gtls_c_docs.md)

### `call`

```
 * Source file for all GnuTLS-specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
 *
```

[↑ Back to docs](gtls_c_docs.md)

### `callback`

```

static int keylog_callback(gnutls_session_t session, const char *label,
                           const gnutls_datum_t *secret)
```

[↑ Back to docs](gtls_c_docs.md)

### `called`

```
 *
 * Global GnuTLS init, called from Curl_ssl_init(). This calls functions that
 * are not thread-safe and thus this function itself is not thread-sa...
```

[↑ Back to docs](gtls_c_docs.md)

### `caller`

```

  /* Result is returned to caller */
  CURLcode result = CURLE_SSL_PINNEDPUBKEYNOTMATCH;
```

[↑ Back to docs](gtls_c_docs.md)

### `calloc`

```
  *pcreds = NULL;
  shared = calloc(1, sizeof(*shared));
  if(!shared)
```

[↑ Back to docs](gtls_c_docs.md)

### `calls`

```
 *
 * Global GnuTLS init, called from Curl_ssl_init(). This calls functions that
 * are not thread-safe and thus this function itself is not thread-sa...
```

[↑ Back to docs](gtls_c_docs.md)

### `can`

```

  failf(data, "GnuTLS: cannot set ssl protocol");
  return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](gtls_c_docs.md)

### `cannot`

```

  failf(data, "GnuTLS: cannot set ssl protocol");
  return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](gtls_c_docs.md)

### `case`

```
#include "select.h"
#include "strcase.h"
#include "warnless.h"
```

[↑ Back to docs](gtls_c_docs.md)

### `cb_setup`

```
                            const unsigned char *alpn, size_t alpn_len,
                            Curl_gtls_ctx_setup_cb *cb_setup,
                ...
```

[↑ Back to docs](gtls_c_docs.md)

### `cb_user_data`

```
                            Curl_gtls_ctx_setup_cb *cb_setup,
                            void *cb_user_data,
                            void *ssl_us...
```

[↑ Back to docs](gtls_c_docs.md)

### `ceased`

```
          case GNUTLS_X509_CRLREASON_CESSATIONOFOPERATION:
            crl_reason = "operation has ceased";
            break;
```

[↑ Back to docs](gtls_c_docs.md)

### `cert`

```
      /* After having send off the ClientHello, we prepare the trust
       * store to verify the coming certificate from the server */
      CURLcode...
```

[↑ Back to docs](gtls_c_docs.md)

### `cert_list_size`

```
{
  unsigned int cert_list_size;
  const gnutls_datum_t *chainp;
```

[↑ Back to docs](gtls_c_docs.md)

### `cert_status_request`

```

static bool gtls_cert_status_request(void)
{
```

[↑ Back to docs](gtls_c_docs.md)

### `cert_type`

```
           ssl_config->key ? ssl_config->key : config->clientcert,
           do_file_type(ssl_config->cert_type),
           ssl_config->key_passwd,
```

[↑ Back to docs](gtls_c_docs.md)

### `certaddr`

```
    if(addrlen) {
      unsigned char certaddr[sizeof(struct use_addr)];
      int i;
```

[↑ Back to docs](gtls_c_docs.md)

### `certaddrlen`

```
      for(i = 0; ; i++) {
        size_t certaddrlen = sizeof(certaddr);
        int ret = gnutls_x509_crt_get_subject_alt_name(x509_cert, i, certaddr...
```

[↑ Back to docs](gtls_c_docs.md)

### `certclock`

```
  size_t size;
  time_t certclock;
  int rc;
```

[↑ Back to docs](gtls_c_docs.md)

### `certfields`

```
  gnutls_datum_t issuerp;
  gnutls_datum_t certfields;
  char certname[65] = ""; /* limited to 64 chars by ASN.1 */
```

[↑ Back to docs](gtls_c_docs.md)

### `certificate`

```
      /* After having send off the ClientHello, we prepare the trust
       * store to verify the coming certificate from the server */
      CURLcode...
```

[↑ Back to docs](gtls_c_docs.md)

### `certificates`

```
      else {
        infof(data, "found %d certificates in native ca store", rc);
        if(rc > 0)
```

[↑ Back to docs](gtls_c_docs.md)

### `certinfo`

```

  if(data->set.ssl.certinfo && chainp) {
    unsigned int i;
```

[↑ Back to docs](gtls_c_docs.md)

### `certname`

```
  gnutls_datum_t certfields;
  char certname[65] = ""; /* limited to 64 chars by ASN.1 */
  size_t size;
```

[↑ Back to docs](gtls_c_docs.md)

### `certverifyresult`

```
        if(!imported_native_ca) {
          ssl_config->certverifyresult = rc;
          return CURLE_SSL_CACERT_BADFILE;
```

[↑ Back to docs](gtls_c_docs.md)

### `cfg`

```
{
  const struct ssl_general_config *cfg = &data->set.general_ssl;
  struct curltime now = Curl_now();
```

[↑ Back to docs](gtls_c_docs.md)

### `chain`

```
  unsigned int cert_list_size;
  const gnutls_datum_t *chainp;
  unsigned int verify_status = 0;
```

[↑ Back to docs](gtls_c_docs.md)

### `chainp`

```
  unsigned int cert_list_size;
  const gnutls_datum_t *chainp;
  unsigned int verify_status = 0;
```

[↑ Back to docs](gtls_c_docs.md)

### `changed`

```
          case GNUTLS_X509_CRLREASON_AFFILIATIONCHANGED:
            crl_reason = "affiliation has changed";
            break;
```

[↑ Back to docs](gtls_c_docs.md)

### `char`

```
#ifdef GTLSDEBUG
static void tls_log_func(int level, const char *str)
{
```

[↑ Back to docs](gtls_c_docs.md)

### `chars`

```
    }
    if(alen) /* not all alpn chars used, wrong format or too many */
        return CURLE_FAILED_INIT;
```

[↑ Back to docs](gtls_c_docs.md)

### `check`

```

    /* check allowed time left */
    timeout_ms = Curl_timeleft(data, NULL, duringconnect);
```

[↑ Back to docs](gtls_c_docs.md)

### `check_cxn`

```
  gtls_version,                  /* version */
  Curl_none_check_cxn,           /* check_cxn */
  gtls_shutdown,                 /* shutdown */
```

[↑ Back to docs](gtls_c_docs.md)

### `cipher`

```
#ifdef USE_GNUTLS_SRP
  /* Only add SRP to the cipher list if SRP is requested. Otherwise
   * GnuTLS will disable TLS 1.3 support. */
```

[↑ Back to docs](gtls_c_docs.md)

### `ciphers`

```
#endif
    infof(data, "GnuTLS ciphers: %s", prioritylist);
    rc = gnutls_priority_set_direct(gtls->session, prioritylist, &err);
```

[↑ Back to docs](gtls_c_docs.md)

### `cleanup`

```

static void gtls_cleanup(void)
{
```

[↑ Back to docs](gtls_c_docs.md)

### `client`

```
  if(!backend->gtls.shared_creds->trust_setup) {
    result = Curl_gtls_client_trust_setup(cf, data, &backend->gtls);
    if(result) {
```

[↑ Back to docs](gtls_c_docs.md)

### `clientcert`

```
    !ssl_config->native_ca_store &&
    !conn_config->clientcert; /* GnuTLS adds client cert to its credentials! */

```

[↑ Back to docs](gtls_c_docs.md)

### `close`

```
  else if(nread == 0)
    connssl->peer_closed = TRUE;
  return nread;
```

[↑ Back to docs](gtls_c_docs.md)

### `close_all`

```
  gtls_close,                    /* close_one */
  Curl_none_close_all,           /* close_all */
  Curl_none_set_engine,          /* set_engine */
```

[↑ Back to docs](gtls_c_docs.md)

### `close_one`

```
  gtls_get_internals,            /* get_internals */
  gtls_close,                    /* close_one */
  Curl_none_close_all,           /* close_all */
```

[↑ Back to docs](gtls_c_docs.md)

### `code`

```
/*
 * Source file for all GnuTLS-specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
```

[↑ Back to docs](gtls_c_docs.md)

### `comes`

```

  /* Consider the X509 store cacheable if it comes exclusively from a CAfile,
     or no source is provided and we are falling back to OpenSSL's buil...
```

[↑ Back to docs](gtls_c_docs.md)

### `coming`

```
      /* After having send off the ClientHello, we prepare the trust
       * store to verify the coming certificate from the server */
      CURLcode...
```

[↑ Back to docs](gtls_c_docs.md)

### `common`

```
    }
    infof(data, " common name: WARNING could not obtain");
  }
```

[↑ Back to docs](gtls_c_docs.md)

### `compiled`

```
#define GNUTLS_CIPHERS "NORMAL:-ARCFOUR-128:-CTYPE-ALL:+CTYPE-X509"
/* If GnuTLS was compiled without support for SRP it will error out if SRP is
   r...
```

[↑ Back to docs](gtls_c_docs.md)

### `complete`

```

  if(connssl->state == ssl_connection_complete)
    /* to make us tolerant against being called more than once for the
```

[↑ Back to docs](gtls_c_docs.md)

### `completed`

```
/*
 * This function is called after the TCP connect has completed. Setup the TLS
 * layer and do all necessary magic.
```

[↑ Back to docs](gtls_c_docs.md)

### `compromised`

```
          case GNUTLS_X509_CRLREASON_KEYCOMPROMISE:
            crl_reason = "private key compromised";
            break;
```

[↑ Back to docs](gtls_c_docs.md)

### `config`

```
                        struct ssl_peer *peer,
                        struct ssl_primary_config *conn_config,
                        const char **pr...
```

[↑ Back to docs](gtls_c_docs.md)

### `conn_config`

```
                        struct ssl_peer *peer,
                        struct ssl_primary_config *conn_config,
                        const char **pr...
```

[↑ Back to docs](gtls_c_docs.md)

### `connect`

```
#include "parsedate.h"
#include "connect.h" /* for the connect timeout */
#include "select.h"
```

[↑ Back to docs](gtls_c_docs.md)

### `connect_idsize`

```
    void *connect_sessionid;
    size_t connect_idsize = 0;

```

[↑ Back to docs](gtls_c_docs.md)

### `connect_nonblocking`

```

static CURLcode gtls_connect_nonblocking(struct Curl_cfilter *cf,
                                         struct Curl_easy *data,
```

[↑ Back to docs](gtls_c_docs.md)

### `connect_sessionid`

```
       detect that. */
    void *connect_sessionid;
    size_t connect_idsize = 0;
```

[↑ Back to docs](gtls_c_docs.md)

### `connecting`

```
  session = backend->gtls.session;
  connssl->connecting_state = ssl_connect_2;

```

[↑ Back to docs](gtls_c_docs.md)

### `connecting_state`

```
  session = backend->gtls.session;
  connssl->connecting_state = ssl_connect_2;

```

[↑ Back to docs](gtls_c_docs.md)

### `connection`

```
      /* no need to continue if time already is up */
      failf(data, "SSL connection timeout");
      return CURLE_OPERATION_TIMEDOUT;
```

[↑ Back to docs](gtls_c_docs.md)

### `connssl`

```
  struct Curl_cfilter *cf = s;
  struct ssl_connect_data *connssl = cf->ctx;
  struct gtls_ssl_backend_data *backend =
```

[↑ Back to docs](gtls_c_docs.md)

### `const`

```
#ifdef GTLSDEBUG
static void tls_log_func(int level, const char *str)
{
```

[↑ Back to docs](gtls_c_docs.md)

### `continue`

```
    if(timeout_ms < 0) {
      /* no need to continue if time already is up */
      failf(data, "SSL connection timeout");
```

[↑ Back to docs](gtls_c_docs.md)

### `continuing`

```
      if(rc < 0)
        infof(data, "error reading native ca store (%s), continuing anyway",
              gnutls_strerror(rc));
```

[↑ Back to docs](gtls_c_docs.md)

### `control`

```
 * must only be called from within curl_global_init() to keep the thread
 * situation under control!
 */
```

[↑ Back to docs](gtls_c_docs.md)

### `convert`

```

  /* convert the ALPN string from our arguments to a list of strings
   * that gnutls wants and will convert internally back to this very
```

[↑ Back to docs](gtls_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](gtls_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gtls_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gtls_c_docs.md)

### `could`

```
    }
    infof(data, " common name: WARNING could not obtain");
  }
```

[↑ Back to docs](gtls_c_docs.md)

### `crandom`

```
{
  gnutls_datum_t crandom;
  gnutls_datum_t srandom;
```

[↑ Back to docs](gtls_c_docs.md)

### `credentials`

```

  rc = gnutls_certificate_allocate_credentials(&shared->creds);
  if(rc != GNUTLS_E_SUCCESS) {
```

[↑ Back to docs](gtls_c_docs.md)

### `creds`

```
  DEBUGASSERT(data);
  if(!backend->gtls.shared_creds->trust_setup) {
    result = Curl_gtls_client_trust_setup(cf, data, &backend->gtls);
```

[↑ Back to docs](gtls_c_docs.md)

### `crl`

```
    /* set the CRL list file */
    rc = gnutls_certificate_set_x509_crl_file(creds, config->CRLfile,
                                              GN...
```

[↑ Back to docs](gtls_c_docs.md)

### `crl_reason`

```
      gnutls_ocsp_cert_status_t status;
      gnutls_x509_crl_reason_t reason;

```

[↑ Back to docs](gtls_c_docs.md)

### `crypto`

```
#include <gnutls/x509.h>
#include <gnutls/crypto.h>
#include <nettle/sha2.h>
```

[↑ Back to docs](gtls_c_docs.md)

### `ctx`

```
struct gtls_ssl_backend_data {
  struct gtls_ctx gtls;
};
```

[↑ Back to docs](gtls_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gtls_c_docs.md)

### `curl_global_init`

```
 * are not thread-safe and thus this function itself is not thread-safe and
 * must only be called from within curl_global_init() to keep the thread
 ...
```

[↑ Back to docs](gtls_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
/* The last #include file should be: */
```

[↑ Back to docs](gtls_c_docs.md)

### `curl_printf`

```
#include "multiif.h"
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](gtls_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](gtls_c_docs.md)

### `curl_socket_t`

```
  gnutls_session_t session;
  curl_socket_t sockfd = Curl_conn_cf_get_socket(cf, data);

```

[↑ Back to docs](gtls_c_docs.md)

### `curlcode`

```
                         size_t len,
                         CURLcode *curlcode)
{
```

[↑ Back to docs](gtls_c_docs.md)

### `curltime`

```
  const struct ssl_general_config *cfg = &data->set.general_ssl;
  struct curltime now = Curl_now();
  timediff_t elapsed_ms = Curl_timediff(now, sc->...
```

[↑ Back to docs](gtls_c_docs.md)

### `current`

```
#ifdef USE_GNUTLS_SRP
  /* put the credentials to the current session */
  if(config->username) {
```

[↑ Back to docs](gtls_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(data);
  nwritten = Curl_conn_cf_send(cf->next, data, buf, blen, &result);
```

[↑ Back to docs](gtls_c_docs.md)

### `DER`

```
    return GNUTLS_X509_FMT_PEM;
  if(strcasecompare(type, "DER"))
    return GNUTLS_X509_FMT_DER;
```

[↑ Back to docs](gtls_c_docs.md)

### `DISABLE_TLS13_COMPAT_MODE`

```
  "+GROUP-X25519:+GROUP-SECP384R1:+GROUP-SECP521R1:" \
  "%DISABLE_TLS13_COMPAT_MODE"

```

[↑ Back to docs](gtls_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](gtls_c_docs.md)

### `Disable`

```
#if defined(GNUTLS_NO_TICKETS)
  /* Disable TLS session tickets */
  init_flags |= GNUTLS_NO_TICKETS;
```

[↑ Back to docs](gtls_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](gtls_c_docs.md)

### `data`

```

#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](gtls_c_docs.md)

### `data_pending`

```

static bool gtls_data_pending(struct Curl_cfilter *cf,
                              const struct Curl_easy *data)
```

[↑ Back to docs](gtls_c_docs.md)

### `date`

```
#include "vauth/vauth.h"
#include "parsedate.h"
#include "connect.h" /* for the connect timeout */
```

[↑ Back to docs](gtls_c_docs.md)

### `debugging`

```

/* Enable GnuTLS debugging by defining GTLSDEBUG */
/*#define GTLSDEBUG */
```

[↑ Back to docs](gtls_c_docs.md)

### `decrypted`

```
  NULL,                          /* disassociate_connection */
  gtls_recv,                     /* recv decrypted data */
  gtls_send,                ...
```

[↑ Back to docs](gtls_c_docs.md)

### `default`

```
    return GNUTLS_X509_FMT_DER;
  return GNUTLS_X509_FMT_PEM; /* default to PEM */
}
```

[↑ Back to docs](gtls_c_docs.md)

### `define`

```
#ifndef ARRAYSIZE
#define ARRAYSIZE(A) (sizeof(A)/sizeof((A)[0]))
#endif
```

[↑ Back to docs](gtls_c_docs.md)

### `defined`

```

#if !defined(GNUTLS_VERSION_NUMBER) || (GNUTLS_VERSION_NUMBER < 0x03010a)
#error "too old GnuTLS version"
```

[↑ Back to docs](gtls_c_docs.md)

### `defining`

```

/* Enable GnuTLS debugging by defining GTLSDEBUG */
/*#define GTLSDEBUG */
```

[↑ Back to docs](gtls_c_docs.md)

### `delta`

```
          case GNUTLS_X509_CRLREASON_REMOVEFROMCRL:
            crl_reason = "will be removed from delta CRL";
            break;
```

[↑ Back to docs](gtls_c_docs.md)

### `denial`

```
       more of the gnutls_certificate_status_t enumerated elements bitwise
       or'd. To avoid denial of service attacks some default upper limits
 ...
```

[↑ Back to docs](gtls_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gtls_c_docs.md)

### `detect`

```
       might've been rejected and then a new one is in use now and we need to
       detect that. */
    void *connect_sessionid;
```

[↑ Back to docs](gtls_c_docs.md)

### `determining`

```
    if(result) {
      failf(data, "Error determining ALPN");
      return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](gtls_c_docs.md)

### `did`

```
#if GNUTLS_VERSION_NUMBER < 0x030306
  /* Before 3.3.6, gnutls_x509_crt_check_hostname() did not check IP
     addresses. */
```

[↑ Back to docs](gtls_c_docs.md)

### `directory`

```
    if(config->CApath) {
      /* set the trusted CA cert directory */
      rc = gnutls_certificate_set_x509_trust_dir(creds, config->CApath,
```

[↑ Back to docs](gtls_c_docs.md)

### `disable`

```
  /* Only add SRP to the cipher list if SRP is requested. Otherwise
   * GnuTLS will disable TLS 1.3 support. */
  if(config->username) {
```

[↑ Back to docs](gtls_c_docs.md)

### `disassociate_connection`

```
  NULL,                          /* associate_connection */
  NULL,                          /* disassociate_connection */
  gtls_recv,               ...
```

[↑ Back to docs](gtls_c_docs.md)

### `dispname`

```
      failf(data, "SSL: certificate subject name (%s) does not match "
            "target hostname '%s'", certname, peer->dispname);
      gnutls_x50...
```

[↑ Back to docs](gtls_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gtls_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](gtls_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gtls_c_docs.md)

### `do_file_type`

```

static gnutls_x509_crt_fmt_t do_file_type(const char *type)
{
```

[↑ Back to docs](gtls_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gtls_c_docs.md)

### `does`

```

/* this function does a SSL/TLS (re-)handshake */
static CURLcode handshake(struct Curl_cfilter *cf,
```

[↑ Back to docs](gtls_c_docs.md)

### `doing`

```
   there are three states: 'ssl_connect_1' (not started yet or complete),
   'ssl_connect_2' (doing handshake with the server), and
   'ssl_connect_3'...
```

[↑ Back to docs](gtls_c_docs.md)

### `done`

```

  /* Open the file if a TLS or QUIC backend has not done this before. */
  Curl_tls_keylog_open();
```

[↑ Back to docs](gtls_c_docs.md)

### `dots`

```

  /* This function does not handle trailing dots, so if we have an SNI name
     use that and fallback to the hostname only if there is no SNI (like ...
```

[↑ Back to docs](gtls_c_docs.md)

### `down`

```
  (void)key_len;
  Curl_gtls_shared_creds_free(&sc); /* down reference */
}
```

[↑ Back to docs](gtls_c_docs.md)

### `duringconnect`

```
                          struct Curl_easy *data,
                          bool duringconnect,
                          bool nonblocking)
```

[↑ Back to docs](gtls_c_docs.md)


## E

### `EAGAIN`

```
    gnutls_transport_set_errno(backend->gtls.session,
                               (CURLE_AGAIN == result)? EAGAIN : EINVAL);
    nwritten = -1;
```

[↑ Back to docs](gtls_c_docs.md)

### `ECDHE_RSA_AES_256_GCM_SHA384`

```
#ifndef CURL_DISABLE_VERBOSE_STRINGS
  /* the name of the cipher suite used, e.g. ECDHE_RSA_AES_256_GCM_SHA384. */
  ptr = gnutls_cipher_suite_get_nam...
```

[↑ Back to docs](gtls_c_docs.md)

### `EINVAL`

```
    gnutls_transport_set_errno(backend->gtls.session,
                               (CURLE_AGAIN == result)? EAGAIN : EINVAL);
    nwritten = -1;
```

[↑ Back to docs](gtls_c_docs.md)

### `Enable`

```

/* Enable GnuTLS debugging by defining GTLSDEBUG */
/*#define GTLSDEBUG */
```

[↑ Back to docs](gtls_c_docs.md)

### `End`

```

    /* End Gyrations */

```

[↑ Back to docs](gtls_c_docs.md)

### `Ensure`

```

  /* Ensure +SRP comes at the *end* of all relevant strings so that it can be
   * removed if a runtime error indicates that SRP is not supported by ...
```

[↑ Back to docs](gtls_c_docs.md)

### `Error`

```
  if(rc != GNUTLS_E_SUCCESS) {
    failf(data, "Error %d setting GnuTLS cipher list starting with %s",
          rc, err);
```

[↑ Back to docs](gtls_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](gtls_c_docs.md)

### `elapsed_ms`

```
  struct curltime now = Curl_now();
  timediff_t elapsed_ms = Curl_timediff(now, sc->time);
  timediff_t timeout_ms = cfg->ca_cache_timeout * (timedif...
```

[↑ Back to docs](gtls_c_docs.md)

### `elements`

```
       status (trusted, invalid etc.). The value of status should be one or
       more of the gnutls_certificate_status_t enumerated elements bitwise...
```

[↑ Back to docs](gtls_c_docs.md)

### `else`

```
  }
  else if(nread == 0)
    connssl->peer_closed = TRUE;
```

[↑ Back to docs](gtls_c_docs.md)

### `enabled`

```
  int rc;
  bool sni = TRUE; /* default is SNI enabled */
  const char *prioritylist;
```

[↑ Back to docs](gtls_c_docs.md)

### `encoded`

```
  /* This function will return the peer's raw certificate (chain) as sent by
     the peer. These certificates are in raw format (DER encoded for
    ...
```

[↑ Back to docs](gtls_c_docs.md)

### `encrypt`

```
    if(ssl_config->key_passwd) {
      const unsigned int supported_key_encryption_algorithms =
        GNUTLS_PKCS_USE_PKCS12_3DES | GNUTLS_PKCS_USE_...
```

[↑ Back to docs](gtls_c_docs.md)

### `encrypted`

```
        failf(data,
              "error reading X.509 potentially-encrypted key file: %s",
              gnutls_strerror(rc));
```

[↑ Back to docs](gtls_c_docs.md)

### `end`

```
#include "urldata.h"
#include "sendf.h"
#include "inet_pton.h"
```

[↑ Back to docs](gtls_c_docs.md)

### `endif`

```
#define ARRAYSIZE(A) (sizeof(A)/sizeof((A)[0]))
#endif

```

[↑ Back to docs](gtls_c_docs.md)

### `engines_list`

```
  Curl_none_set_engine_default,  /* set_engine_default */
  Curl_none_engines_list,        /* engines_list */
  Curl_none_false_start,         /* fals...
```

[↑ Back to docs](gtls_c_docs.md)

### `entropy`

```
static CURLcode gtls_random(struct Curl_easy *data,
                            unsigned char *entropy, size_t length)
{
```

[↑ Back to docs](gtls_c_docs.md)

### `enumerated`

```
       status (trusted, invalid etc.). The value of status should be one or
       more of the gnutls_certificate_status_t enumerated elements bitwise...
```

[↑ Back to docs](gtls_c_docs.md)

### `err`

```
{
    fprintf(stderr, "|<%d>| %s", level, str);
}
```

[↑ Back to docs](gtls_c_docs.md)

### `errno`

```
  if(nwritten < 0) {
    gnutls_transport_set_errno(backend->gtls.session,
                               (CURLE_AGAIN == result)? EAGAIN : EINVAL);
```

[↑ Back to docs](gtls_c_docs.md)

### `error`

```
#if !defined(GNUTLS_VERSION_NUMBER) || (GNUTLS_VERSION_NUMBER < 0x03010a)
#error "too old GnuTLS version"
#endif
```

[↑ Back to docs](gtls_c_docs.md)

### `etc`

```
     first certificate in the list is the peer's certificate, following the
     issuer's certificate, then the issuer's issuer etc. */

```

[↑ Back to docs](gtls_c_docs.md)

### `even`

```
  if(ssl_config->primary.cache_session) {
    /* we always unconditionally get the session id here, as even if we
       already got it from the cache...
```

[↑ Back to docs](gtls_c_docs.md)

### `ever`

```
 * Source file for all GnuTLS-specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
 *
```

[↑ Back to docs](gtls_c_docs.md)

### `exclusively`

```

  /* Consider the X509 store cacheable if it comes exclusively from a CAfile,
     or no source is provided and we are falling back to OpenSSL's buil...
```

[↑ Back to docs](gtls_c_docs.md)

### `exit`

```

    /* The one good exit point */
    result = Curl_pin_peer_pubkey(data, pinnedpubkey, buff1, len1);
```

[↑ Back to docs](gtls_c_docs.md)

### `expecting`

```

    /* if ssl is expecting something, check if it is available. */
    if(connssl->io_need) {
```

[↑ Back to docs](gtls_c_docs.md)

### `expiration`

```
  /* Check for time-based validity */
  certclock = gnutls_x509_crt_get_expiration_time(x509_cert);

```

[↑ Back to docs](gtls_c_docs.md)

### `expire`

```

static bool gtls_shared_creds_expired(const struct Curl_easy *data,
                                      const struct gtls_shared_creds *sc)
```

[↑ Back to docs](gtls_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](gtls_c_docs.md)

### `extension`

```
     in RFC2818 (HTTPS), which takes into account wildcards, and the subject
     alternative name PKIX extension. Returns non zero on success, and ze...
```

[↑ Back to docs](gtls_c_docs.md)


## F

### `FAILED`

```
      if(slen >= alen)
        return CURLE_FAILED_INIT;
      alpns[i].data = s + 1;
```

[↑ Back to docs](gtls_c_docs.md)

### `FALSE`

```
#endif
static bool gtls_inited = FALSE;

```

[↑ Back to docs](gtls_c_docs.md)

### `FILE`

```
{
  FILE *f;
  gnutls_datum_t loaded_file = { NULL, 0 };
```

[↑ Back to docs](gtls_c_docs.md)

### `Failed`

```
                              peer->sni, strlen(peer->sni)) < 0) {
      failf(data, "Failed to set SNI");
      return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](gtls_c_docs.md)

### `Finish`

```

  /* Finish connecting once the handshake is done */
  if(ssl_connect_1 == connssl->connecting_state) {
```

[↑ Back to docs](gtls_c_docs.md)

### `Fixing`

```
  if(ret == GNUTLS_E_REHANDSHAKE) {
    /* BLOCKING call, this is bad but a work-around for now. Fixing this "the
       proper way" takes a whole lot...
```

[↑ Back to docs](gtls_c_docs.md)

### `For`

```

  /* Only on TLSv1.2 or lower do we have the session id now. For
   * TLSv1.3 we get it via a SESSION_TICKET message that arrives later. */
```

[↑ Back to docs](gtls_c_docs.md)


## G

### `GCM`

```
#define QUIC_PRIORITY \
  "NORMAL:-VERS-ALL:+VERS-TLS1.3:-CIPHER-ALL:+AES-128-GCM:+AES-256-GCM:" \
  "+CHACHA20-POLY1305:+AES-128-CCM:-GROUP-ALL:+GROU...
```

[↑ Back to docs](gtls_c_docs.md)

### `GMT`

```
            sizeof(str),
            "  %s: %s, %02d %s %4d %02d:%02d:%02d GMT",
            text,
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_ALPN_MANDATORY`

```
                                      alpns, (unsigned int)i,
                                      GNUTLS_ALPN_MANDATORY)) {
      failf(data, "faile...
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_CERT_EXPIRED`

```
      failf(data, "server cert expiration date verify failed");
      *certverifyresult = GNUTLS_CERT_EXPIRED;
      gnutls_x509_crt_deinit(x509_cert)...
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_CERT_INVALID`

```
    /* verify_status is a bitmask of gnutls_certificate_status bits */
    if(verify_status & GNUTLS_CERT_INVALID) {
      if(config->verifypeer) {
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_CERT_NOT_ACTIVATED`

```
      failf(data, "server cert activation date verify failed");
      *certverifyresult = GNUTLS_CERT_NOT_ACTIVATED;
      gnutls_x509_crt_deinit(x509...
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_CIPHERS`

```

#define GNUTLS_CIPHERS "NORMAL:-ARCFOUR-128:-CTYPE-ALL:+CTYPE-X509"
/* If GnuTLS was compiled without support for SRP it will error out if SRP is
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_CLIENT`

```
  /* Initialize TLS session as a client */
  init_flags = GNUTLS_CLIENT;

```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_CRD_CERTIFICATE`

```
    gtls->shared_creds = cached_creds;
    rc = gnutls_credentials_set(gtls->session, GNUTLS_CRD_CERTIFICATE,
                                gtls->sh...
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_CRD_SRP`

```
  if(config->username) {
    rc = gnutls_credentials_set(gtls->session, GNUTLS_CRD_SRP,
                                gtls->srp_client_cred);
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_E_AGAIN`

```

    if((rc == GNUTLS_E_AGAIN) || (rc == GNUTLS_E_INTERRUPTED)) {
      connssl->io_need =
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_E_FATAL_ALERT_RECEIVED`

```

      if(rc == GNUTLS_E_FATAL_ALERT_RECEIVED) {
        gnutls_alert_description_t alert = gnutls_alert_get(session);
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_E_INTERRUPTED`

```

    if((rc == GNUTLS_E_AGAIN) || (rc == GNUTLS_E_INTERRUPTED)) {
      connssl->io_need =
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_E_INVALID_REQUEST`

```

    if((rc == GNUTLS_E_INVALID_REQUEST) && err) {
      infof(data, "This GnuTLS does not support SRP");
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_E_NO_CERTIFICATE_FOUND`

```
        failf(data, "failed to get server cert");
        *certverifyresult = GNUTLS_E_NO_CERTIFICATE_FOUND;
        return CURLE_PEER_FAILED_VERIFICA...
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_E_REHANDSHAKE`

```

  if(ret == GNUTLS_E_REHANDSHAKE) {
    /* BLOCKING call, this is bad but a work-around for now. Fixing this "the
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_E_REQUESTED_DATA_NOT_AVAILABLE`

```

      if(rc == GNUTLS_E_REQUESTED_DATA_NOT_AVAILABLE) {
        failf(data, "No OCSP response received");
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_E_SHORT_MEMORY_BUFFER`

```
    ret = gnutls_pubkey_export(key, GNUTLS_X509_FMT_DER, NULL, &len1);
    if(ret != GNUTLS_E_SHORT_MEMORY_BUFFER || len1 == 0)
      break; /* failed...
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_E_SUCCESS`

```
  rc = gnutls_certificate_allocate_credentials(&shared->creds);
  if(rc != GNUTLS_E_SUCCESS) {
    failf(data, "gnutls_cert_all_cred() failed: %s", gn...
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_E_WARNING_ALERT_RECEIVED`

```

      if(rc == GNUTLS_E_WARNING_ALERT_RECEIVED) {
        gnutls_alert_description_t alert = gnutls_alert_get(session);
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_FORCE_CLIENT_CERT`

```

#if defined(GNUTLS_FORCE_CLIENT_CERT)
  init_flags |= GNUTLS_FORCE_CLIENT_CERT;
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_HANDSHAKE_ANY`

```
  gnutls_handshake_set_hook_function(backend->gtls.session,
                                     GNUTLS_HANDSHAKE_ANY, GNUTLS_HOOK_POST,
             ...
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_HANDSHAKE_NEW_SESSION_TICKET`

```
      switch(htype) {
      case GNUTLS_HANDSHAKE_NEW_SESSION_TICKET: {
        gtls_update_session_id(cf, data, session);
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_HOOK_POST`

```
  gnutls_handshake_set_hook_function(backend->gtls.session,
                                     GNUTLS_HANDSHAKE_ANY, GNUTLS_HOOK_POST,
             ...
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_NAME_DNS`

```
  if(sni && peer->sni) {
    if(gnutls_server_name_set(gtls->session, GNUTLS_NAME_DNS,
                              peer->sni, strlen(peer->sni)) < 0...
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_NO_TICKETS`

```

#if defined(GNUTLS_NO_TICKETS)
  /* Disable TLS session tickets */
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_OCSP_CERT_GOOD`

```
      switch(status) {
      case GNUTLS_OCSP_CERT_GOOD:
        break;
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_OCSP_CERT_REVOKED`

```

      case GNUTLS_OCSP_CERT_REVOKED: {
        const char *crl_reason;
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_OCSP_CERT_UNKNOWN`

```
      default:
      case GNUTLS_OCSP_CERT_UNKNOWN:
        failf(data, "Server certificate status is unknown");
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_OID_X520_COMMON_NAME`

```
  size = sizeof(certname);
  rc = gnutls_x509_crt_get_dn_by_oid(x509_cert, GNUTLS_OID_X520_COMMON_NAME,
                                     0, /* the...
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_PKCS_USE_PBES2_3DES`

```
        GNUTLS_PKCS_USE_PKCS12_3DES | GNUTLS_PKCS_USE_PKCS12_ARCFOUR |
        GNUTLS_PKCS_USE_PKCS12_RC2_40 | GNUTLS_PKCS_USE_PBES2_3DES |
        GN...
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_PKCS_USE_PBES2_AES_128`

```
        GNUTLS_PKCS_USE_PKCS12_RC2_40 | GNUTLS_PKCS_USE_PBES2_3DES |
        GNUTLS_PKCS_USE_PBES2_AES_128 | GNUTLS_PKCS_USE_PBES2_AES_192 |
        G...
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_PKCS_USE_PBES2_AES_192`

```
        GNUTLS_PKCS_USE_PKCS12_RC2_40 | GNUTLS_PKCS_USE_PBES2_3DES |
        GNUTLS_PKCS_USE_PBES2_AES_128 | GNUTLS_PKCS_USE_PBES2_AES_192 |
        G...
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_PKCS_USE_PBES2_AES_256`

```
        GNUTLS_PKCS_USE_PBES2_AES_128 | GNUTLS_PKCS_USE_PBES2_AES_192 |
        GNUTLS_PKCS_USE_PBES2_AES_256;
      rc = gnutls_certificate_set_x509_...
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_PKCS_USE_PKCS12_3DES`

```
      const unsigned int supported_key_encryption_algorithms =
        GNUTLS_PKCS_USE_PKCS12_3DES | GNUTLS_PKCS_USE_PKCS12_ARCFOUR |
        GNUTLS_P...
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_PKCS_USE_PKCS12_ARCFOUR`

```
      const unsigned int supported_key_encryption_algorithms =
        GNUTLS_PKCS_USE_PKCS12_3DES | GNUTLS_PKCS_USE_PKCS12_ARCFOUR |
        GNUTLS_P...
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_PKCS_USE_PKCS12_RC2_40`

```
        GNUTLS_PKCS_USE_PKCS12_3DES | GNUTLS_PKCS_USE_PKCS12_ARCFOUR |
        GNUTLS_PKCS_USE_PKCS12_RC2_40 | GNUTLS_PKCS_USE_PBES2_3DES |
        GN...
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_RND_RANDOM`

```
  (void)data;
  rc = gnutls_rnd(GNUTLS_RND_RANDOM, entropy, length);
  return rc?CURLE_FAILED_INIT:CURLE_OK;
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_SAN_IPADDRESS`

```
          break;
        if(ret != GNUTLS_SAN_IPADDRESS)
          continue;
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_SHUT_RDWR`

```
    if(send_shutdown) {
      int ret = gnutls_bye(backend->gtls.session, GNUTLS_SHUT_RDWR);
      if((ret == GNUTLS_E_AGAIN) || (ret == GNUTLS_E_INTE...
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_SRP`

```
 */
#define GNUTLS_SRP "+SRP"

```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_TLS1_3`

```
   * TLSv1.3 we get it via a SESSION_TICKET message that arrives later. */
  if(gnutls_protocol_get_version(session) < GNUTLS_TLS1_3)
    result = gtl...
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_VERIFY_ALLOW_X509_V1_CA_CRT`

```
      gnutls_certificate_set_verify_flags(creds,
                                          GNUTLS_VERIFY_ALLOW_X509_V1_CA_CRT);

```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_VERSION_NUMBER`

```

#if !defined(GNUTLS_VERSION_NUMBER) || (GNUTLS_VERSION_NUMBER < 0x03010a)
#error "too old GnuTLS version"
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_X509_CRLREASON_AACOMPROMISE`

```

          case GNUTLS_X509_CRLREASON_AACOMPROMISE:
            crl_reason = "AA compromised";
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_X509_CRLREASON_AFFILIATIONCHANGED`

```

          case GNUTLS_X509_CRLREASON_AFFILIATIONCHANGED:
            crl_reason = "affiliation has changed";
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_X509_CRLREASON_CACOMPROMISE`

```

          case GNUTLS_X509_CRLREASON_CACOMPROMISE:
            crl_reason = "CA compromised";
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_X509_CRLREASON_CERTIFICATEHOLD`

```

          case GNUTLS_X509_CRLREASON_CERTIFICATEHOLD:
            crl_reason = "certificate is on hold";
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_X509_CRLREASON_CESSATIONOFOPERATION`

```

          case GNUTLS_X509_CRLREASON_CESSATIONOFOPERATION:
            crl_reason = "operation has ceased";
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_X509_CRLREASON_KEYCOMPROMISE`

```

          case GNUTLS_X509_CRLREASON_KEYCOMPROMISE:
            crl_reason = "private key compromised";
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_X509_CRLREASON_PRIVILEGEWITHDRAWN`

```

          case GNUTLS_X509_CRLREASON_PRIVILEGEWITHDRAWN:
            crl_reason = "privilege withdrawn";
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_X509_CRLREASON_REMOVEFROMCRL`

```

          case GNUTLS_X509_CRLREASON_REMOVEFROMCRL:
            crl_reason = "will be removed from delta CRL";
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_X509_CRLREASON_SUPERSEDED`

```

          case GNUTLS_X509_CRLREASON_SUPERSEDED:
            crl_reason = "certificate superseded";
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_X509_CRLREASON_UNSPECIFIED`

```
          default:
          case GNUTLS_X509_CRLREASON_UNSPECIFIED:
            crl_reason = "unspecified reason";
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_X509_FMT_DER`

```
  if(strcasecompare(type, "DER"))
    return GNUTLS_X509_FMT_DER;
  return GNUTLS_X509_FMT_PEM; /* default to PEM */
```

[↑ Back to docs](gtls_c_docs.md)

### `GNUTLS_X509_FMT_PEM`

```
  if(!type || !type[0])
    return GNUTLS_X509_FMT_PEM;
  if(strcasecompare(type, "PEM"))
```

[↑ Back to docs](gtls_c_docs.md)

### `GROUP`

```
  "NORMAL:-VERS-ALL:+VERS-TLS1.3:-CIPHER-ALL:+AES-128-GCM:+AES-256-GCM:" \
  "+CHACHA20-POLY1305:+AES-128-CCM:-GROUP-ALL:+GROUP-SECP256R1:" \
  "+GROU...
```

[↑ Back to docs](gtls_c_docs.md)

### `GTLSDEBUG`

```

/* Enable GnuTLS debugging by defining GTLSDEBUG */
/*#define GTLSDEBUG */
```

[↑ Back to docs](gtls_c_docs.md)

### `Global`

```
 *
 * Global GnuTLS init, called from Curl_ssl_init(). This calls functions that
 * are not thread-safe and thus this function itself is not thread-sa...
```

[↑ Back to docs](gtls_c_docs.md)

### `GnuTLS`

```
/*
 * Source file for all GnuTLS-specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
```

[↑ Back to docs](gtls_c_docs.md)

### `Gyrations`

```

    /* Begin Gyrations to get the public key     */
    gnutls_pubkey_init(&key);
```

[↑ Back to docs](gtls_c_docs.md)


## H

### `HTTPS`

```
     given hostname. This is a basic implementation of the matching described
     in RFC2818 (HTTPS), which takes into account wildcards, and the sub...
```

[↑ Back to docs](gtls_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](gtls_c_docs.md)

### `Initialize`

```

  /* Initialize TLS session as a client */
  init_flags = GNUTLS_CLIENT;
```

[↑ Back to docs](gtls_c_docs.md)

### `Initiate`

```

  /* Initiate the connection, if not already done */
  if(ssl_connect_1 == connssl->connecting_state) {
```

[↑ Back to docs](gtls_c_docs.md)

### `Invalid`

```
      if(rc < 0) {
        failf(data, "Invalid OCSP response received");
        return CURLE_SSL_INVALIDCERTSTATUS;
```

[↑ Back to docs](gtls_c_docs.md)

### `Issuer`

```
    if(rc <= 0) {
      failf(data, "server certificate issuer check failed (IssuerCert: %s)",
            config->issuercert?config->issuercert:"none...
```

[↑ Back to docs](gtls_c_docs.md)

### `IssuerCert`

```
    if(rc <= 0) {
      failf(data, "server certificate issuer check failed (IssuerCert: %s)",
            config->issuercert?config->issuercert:"none...
```

[↑ Back to docs](gtls_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](gtls_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](gtls_c_docs.md)


## M

### `MPROTO_GTLS_X509_KEY`

```
/* key to use at `multi->proto_hash` */
#define MPROTO_GTLS_X509_KEY   "tls:gtls:x509:share"

```

[↑ Back to docs](gtls_c_docs.md)


## N

### `NORMAL`

```
#define QUIC_PRIORITY \
  "NORMAL:-VERS-ALL:+VERS-TLS1.3:-CIPHER-ALL:+AES-128-GCM:+AES-256-GCM:" \
  "+CHACHA20-POLY1305:+AES-128-CCM:-GROUP-ALL:+GROU...
```

[↑ Back to docs](gtls_c_docs.md)

### `NULL`

```
  FILE *f;
  gnutls_datum_t loaded_file = { NULL, 0 };
  long filelen;
```

[↑ Back to docs](gtls_c_docs.md)

### `Note`

```
 *
 * Note: do not use the GnuTLS' *_t variable type names in this source code,
 * since they were not present in 1.0.X.
```

[↑ Back to docs](gtls_c_docs.md)


## O

### `OCSP`

```
      if(rc == GNUTLS_E_REQUESTED_DATA_NOT_AVAILABLE) {
        failf(data, "No OCSP response received");
        return CURLE_SSL_INVALIDCERTSTATUS;
```

[↑ Back to docs](gtls_c_docs.md)

### `Only`

```
#ifdef USE_GNUTLS_SRP
  /* Only add SRP to the cipher list if SRP is requested. Otherwise
   * GnuTLS will disable TLS 1.3 support. */
```

[↑ Back to docs](gtls_c_docs.md)

### `Open`

```
  /* Consider the X509 store cacheable if it comes exclusively from a CAfile,
     or no source is provided and we are falling back to OpenSSL's built...
```

[↑ Back to docs](gtls_c_docs.md)

### `OpenSSL`

```
  /* Consider the X509 store cacheable if it comes exclusively from a CAfile,
     or no source is provided and we are falling back to OpenSSL's built...
```

[↑ Back to docs](gtls_c_docs.md)

### `Otherwise`

```
#ifdef USE_GNUTLS_SRP
  /* Only add SRP to the cipher list if SRP is requested. Otherwise
   * GnuTLS will disable TLS 1.3 support. */
```

[↑ Back to docs](gtls_c_docs.md)


## P

### `PEM`

```
  if(!type || !type[0])
    return GNUTLS_X509_FMT_PEM;
  if(strcasecompare(type, "PEM"))
```

[↑ Back to docs](gtls_c_docs.md)

### `PKIX`

```
     in RFC2818 (HTTPS), which takes into account wildcards, and the subject
     alternative name PKIX extension. Returns non zero on success, and ze...
```

[↑ Back to docs](gtls_c_docs.md)

### `POLY1305`

```
  "NORMAL:-VERS-ALL:+VERS-TLS1.3:-CIPHER-ALL:+AES-128-GCM:+AES-256-GCM:" \
  "+CHACHA20-POLY1305:+AES-128-CCM:-GROUP-ALL:+GROUP-SECP256R1:" \
  "+GROU...
```

[↑ Back to docs](gtls_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](gtls_c_docs.md)


## Q

### `QUIC`

```

#define QUIC_PRIORITY \
  "NORMAL:-VERS-ALL:+VERS-TLS1.3:-CIPHER-ALL:+AES-128-GCM:+AES-256-GCM:" \
```

[↑ Back to docs](gtls_c_docs.md)

### `QUIC_PRIORITY`

```

#define QUIC_PRIORITY \
  "NORMAL:-VERS-ALL:+VERS-TLS1.3:-CIPHER-ALL:+AES-128-GCM:+AES-256-GCM:" \
```

[↑ Back to docs](gtls_c_docs.md)


## R

### `RFC2818`

```
     given hostname. This is a basic implementation of the matching described
     in RFC2818 (HTTPS), which takes into account wildcards, and the sub...
```

[↑ Back to docs](gtls_c_docs.md)

### `Reset`

```

    /* Reset our connect state machine */
    connssl->connecting_state = ssl_connect_1;
```

[↑ Back to docs](gtls_c_docs.md)

### `Result`

```

  /* Result is returned to caller */
  CURLcode result = CURLE_SSL_PINNEDPUBKEYNOTMATCH;
```

[↑ Back to docs](gtls_c_docs.md)

### `Returns`

```
     in RFC2818 (HTTPS), which takes into account wildcards, and the subject
     alternative name PKIX extension. Returns non zero on success, and ze...
```

[↑ Back to docs](gtls_c_docs.md)


## S

### `SECP256R1`

```
  "NORMAL:-VERS-ALL:+VERS-TLS1.3:-CIPHER-ALL:+AES-128-GCM:+AES-256-GCM:" \
  "+CHACHA20-POLY1305:+AES-128-CCM:-GROUP-ALL:+GROUP-SECP256R1:" \
  "+GROU...
```

[↑ Back to docs](gtls_c_docs.md)

### `SECP384R1`

```
  "+CHACHA20-POLY1305:+AES-128-CCM:-GROUP-ALL:+GROUP-SECP256R1:" \
  "+GROUP-X25519:+GROUP-SECP384R1:+GROUP-SECP521R1:" \
  "%DISABLE_TLS13_COMPAT_MOD...
```

[↑ Back to docs](gtls_c_docs.md)

### `SECP521R1`

```
  "+CHACHA20-POLY1305:+AES-128-CCM:-GROUP-ALL:+GROUP-SECP256R1:" \
  "+GROUP-X25519:+GROUP-SECP384R1:+GROUP-SECP521R1:" \
  "%DISABLE_TLS13_COMPAT_MOD...
```

[↑ Back to docs](gtls_c_docs.md)

### `SEEK_END`

```
    return loaded_file;
  if(fseek(f, 0, SEEK_END) != 0
     || (filelen = ftell(f)) < 0
```

[↑ Back to docs](gtls_c_docs.md)

### `SEEK_SET`

```
     || (filelen = ftell(f)) < 0
     || fseek(f, 0, SEEK_SET) != 0
     || !(ptr = malloc((size_t)filelen)))
```

[↑ Back to docs](gtls_c_docs.md)

### `SESSION_TICKET`

```
      switch(htype) {
      case GNUTLS_HANDSHAKE_NEW_SESSION_TICKET: {
        gtls_update_session_id(cf, data, session);
```

[↑ Back to docs](gtls_c_docs.md)

### `SHA256pw`

```
{
  struct sha256_ctx SHA256pw;
  sha256_init(&SHA256pw);
```

[↑ Back to docs](gtls_c_docs.md)

### `SIZE_T_MAX`

```
  DEBUGASSERT(creds);
  if(creds->refcount < SIZE_T_MAX) {
    ++creds->refcount;
```

[↑ Back to docs](gtls_c_docs.md)

### `SKIPPED`

```
  else
    infof(data, "  server certificate verification SKIPPED");

```

[↑ Back to docs](gtls_c_docs.md)

### `SNI`

```
  int rc;
  bool sni = TRUE; /* default is SNI enabled */
  const char *prioritylist;
```

[↑ Back to docs](gtls_c_docs.md)

### `SOCKERRNO`

```
        /* fatal error */
        failf(data, "select/poll on SSL socket, errno: %d", SOCKERRNO);
        return CURLE_SSL_CONNECT_ERROR;
```

[↑ Back to docs](gtls_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](gtls_c_docs.md)

### `SRP`

```
#define GNUTLS_CIPHERS "NORMAL:-ARCFOUR-128:-CTYPE-ALL:+CTYPE-X509"
/* If GnuTLS was compiled without support for SRP it will error out if SRP is
   r...
```

[↑ Back to docs](gtls_c_docs.md)

### `SSL`

```
/*
 * Source file for all GnuTLS-specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
```

[↑ Back to docs](gtls_c_docs.md)

### `SSL3`

```
  case CURL_SSLVERSION_TLSv1_0 | CURL_SSLVERSION_MAX_TLSv1_0:
    *prioritylist = GNUTLS_CIPHERS ":-VERS-SSL3.0:-VERS-TLS-ALL:"
      "+VERS-TLS1.0";
```

[↑ Back to docs](gtls_c_docs.md)

### `SSLSUPP_CA_CACHE`

```
  SSLSUPP_HTTPS_PROXY |
  SSLSUPP_CA_CACHE,

```

[↑ Back to docs](gtls_c_docs.md)

### `SSLSUPP_CA_PATH`

```

  SSLSUPP_CA_PATH  |
  SSLSUPP_CERTINFO |
```

[↑ Back to docs](gtls_c_docs.md)

### `SSLSUPP_CERTINFO`

```
  SSLSUPP_CA_PATH  |
  SSLSUPP_CERTINFO |
  SSLSUPP_PINNEDPUBKEY |
```

[↑ Back to docs](gtls_c_docs.md)

### `SSLSUPP_HTTPS_PROXY`

```
  SSLSUPP_PINNEDPUBKEY |
  SSLSUPP_HTTPS_PROXY |
  SSLSUPP_CA_CACHE,
```

[↑ Back to docs](gtls_c_docs.md)

### `SSLSUPP_PINNEDPUBKEY`

```
  SSLSUPP_CERTINFO |
  SSLSUPP_PINNEDPUBKEY |
  SSLSUPP_HTTPS_PROXY |
```

[↑ Back to docs](gtls_c_docs.md)

### `SSLv2`

```

  if(config->version == CURL_SSLVERSION_SSLv2) {
    failf(data, "GnuTLS does not support SSLv2");
```

[↑ Back to docs](gtls_c_docs.md)

### `SSLv3`

```
  }
  else if(config->version == CURL_SSLVERSION_SSLv3)
    sni = FALSE; /* SSLv3 has no SNI */
```

[↑ Back to docs](gtls_c_docs.md)

### `STRING_SSL_PINNEDPUBLICKEY`

```
  const char *pinned_key = Curl_ssl_cf_is_proxy(cf)?
    data->set.str[STRING_SSL_PINNEDPUBLICKEY_PROXY]:
    data->set.str[STRING_SSL_PINNEDPUBLICKEY...
```

[↑ Back to docs](gtls_c_docs.md)

### `STRING_SSL_PINNEDPUBLICKEY_PROXY`

```
  const char *pinned_key = Curl_ssl_cf_is_proxy(cf)?
    data->set.str[STRING_SSL_PINNEDPUBLICKEY_PROXY]:
    data->set.str[STRING_SSL_PINNEDPUBLICKEY...
```

[↑ Back to docs](gtls_c_docs.md)

### `Scratch`

```
{
  /* Scratch */
  size_t len1 = 0, len2 = 0;
```

[↑ Back to docs](gtls_c_docs.md)

### `Server`

```

        failf(data, "Server certificate was revoked: %s", crl_reason);
        break;
```

[↑ Back to docs](gtls_c_docs.md)

### `Setup`

```
/*
 * This function is called after the TCP connect has completed. Setup the TLS
 * layer and do all necessary magic.
```

[↑ Back to docs](gtls_c_docs.md)

### `Show`

```

  /* Show:

```

[↑ Back to docs](gtls_c_docs.md)

### `Since`

```

  /* SSL should now have started the shutdown from our side. Since it
   * was not complete, we are lacking the close notify from the server. */
```

[↑ Back to docs](gtls_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](gtls_c_docs.md)

### `Source`

```
/*
 * Source file for all GnuTLS-specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
```

[↑ Back to docs](gtls_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](gtls_c_docs.md)


## T

### `TCP`

```
/*
 * This function is called after the TCP connect has completed. Setup the TLS
 * layer and do all necessary magic.
```

[↑ Back to docs](gtls_c_docs.md)

### `TLS`

```
/*
 * Source file for all GnuTLS-specific code for the TLS/SSL layer. No code
 * but vtls.c should ever call or use these functions.
```

[↑ Back to docs](gtls_c_docs.md)

### `TLS1`

```
#define QUIC_PRIORITY \
  "NORMAL:-VERS-ALL:+VERS-TLS1.3:-CIPHER-ALL:+AES-128-GCM:+AES-256-GCM:" \
  "+CHACHA20-POLY1305:+AES-128-CCM:-GROUP-ALL:+GROU...
```

[↑ Back to docs](gtls_c_docs.md)

### `TLSv1`

```
  if((ssl_version == CURL_SSLVERSION_DEFAULT) ||
     (ssl_version == CURL_SSLVERSION_TLSv1))
    ssl_version = CURL_SSLVERSION_TLSv1_0;
```

[↑ Back to docs](gtls_c_docs.md)

### `TRNSPRT_QUIC`

```

  if(peer->transport == TRNSPRT_QUIC) {
    if((ssl_version_max != CURL_SSLVERSION_MAX_DEFAULT) &&
```

[↑ Back to docs](gtls_c_docs.md)

### `TRUE`

```
  else if(nread == 0)
    connssl->peer_closed = TRUE;
  return nread;
```

[↑ Back to docs](gtls_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gtls_c_docs.md)

### `These`

```
  /* This function will return the peer's raw certificate (chain) as sent by
     the peer. These certificates are in raw format (DER encoded for
    ...
```

[↑ Back to docs](gtls_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gtls_c_docs.md)


## U

### `UNUSED_PARAM`

```
static void *gtls_get_internals(struct ssl_connect_data *connssl,
                                CURLINFO info UNUSED_PARAM)
{
```

[↑ Back to docs](gtls_c_docs.md)

### `USE_GNUTLS`

```

#ifdef USE_GNUTLS

```

[↑ Back to docs](gtls_c_docs.md)

### `USE_GNUTLS_SRP`

```

#ifdef USE_GNUTLS_SRP
  if(config->username && Curl_auth_allowed_to_host(data)) {
```

[↑ Back to docs](gtls_c_docs.md)

### `USE_IPV6`

```
  if(!rc) {
#ifdef USE_IPV6
    #define use_addr in6_addr
```

[↑ Back to docs](gtls_c_docs.md)

### `Use`

```

  /* Use default priorities */
  rc = gnutls_set_default_priority(gtls->session);
```

[↑ Back to docs](gtls_c_docs.md)

### `Using`

```
  if(config->username && Curl_auth_allowed_to_host(data)) {
    infof(data, "Using TLS-SRP username: %s", config->username);

```

[↑ Back to docs](gtls_c_docs.md)


## V

### `VERS`

```
#define QUIC_PRIORITY \
  "NORMAL:-VERS-ALL:+VERS-TLS1.3:-CIPHER-ALL:+AES-128-GCM:+AES-256-GCM:" \
  "+CHACHA20-POLY1305:+AES-128-CCM:-GROUP-ALL:+GROU...
```

[↑ Back to docs](gtls_c_docs.md)


## W

### `WARNING`

```

      if(rc == GNUTLS_E_WARNING_ALERT_RECEIVED) {
        gnutls_alert_description_t alert = gnutls_alert_get(session);
```

[↑ Back to docs](gtls_c_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](gtls_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](gtls_c_docs.md)


## X

### `X25519`

```
  "+CHACHA20-POLY1305:+AES-128-CCM:-GROUP-ALL:+GROUP-SECP256R1:" \
  "+GROUP-X25519:+GROUP-SECP384R1:+GROUP-SECP521R1:" \
  "%DISABLE_TLS13_COMPAT_MOD...
```

[↑ Back to docs](gtls_c_docs.md)

### `X509`

```
  if(!type || !type[0])
    return GNUTLS_X509_FMT_PEM;
  if(strcasecompare(type, "PEM"))
```

[↑ Back to docs](gtls_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gtls_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
