# Keywords Index: vtls.c

**Source:** `third_party/curl/lib/vtls/vtls.c`
**Total Keywords:** 500

---


## A

### `AF_INET`

```
#endif
    if(Curl_inet_pton(AF_INET, hostname, &addr))
      return CURL_SSL_PEER_IPV4;
```

[↑ Back to docs](vtls_c_docs.md)

### `AF_INET6`

```
#ifdef USE_IPV6
    else if(Curl_inet_pton(AF_INET6, hostname, &addr)) {
      return CURL_SSL_PEER_IPV6;
```

[↑ Back to docs](vtls_c_docs.md)

### `ALPN`

```
#ifdef USE_SSL
static const struct alpn_spec ALPN_SPEC_H11 = {
  { ALPN_HTTP_1_1 }, 1
```

[↑ Back to docs](vtls_c_docs.md)

### `ALPN_H2`

```
static const struct alpn_spec ALPN_SPEC_H2_H11 = {
  { ALPN_H2, ALPN_HTTP_1_1 }, 2
};
```

[↑ Back to docs](vtls_c_docs.md)

### `ALPN_H2_LENGTH`

```
#ifdef USE_HTTP2
    else if(proto_len == ALPN_H2_LENGTH &&
            !memcmp(ALPN_H2, proto, ALPN_H2_LENGTH)) {
```

[↑ Back to docs](vtls_c_docs.md)

### `ALPN_H3`

```
#ifdef USE_HTTP3
    else if(proto_len == ALPN_H3_LENGTH &&
            !memcmp(ALPN_H3, proto, ALPN_H3_LENGTH)) {
```

[↑ Back to docs](vtls_c_docs.md)

### `ALPN_H3_LENGTH`

```
#ifdef USE_HTTP3
    else if(proto_len == ALPN_H3_LENGTH &&
            !memcmp(ALPN_H3, proto, ALPN_H3_LENGTH)) {
```

[↑ Back to docs](vtls_c_docs.md)

### `ALPN_HTTP_1_1`

```
static const struct alpn_spec ALPN_SPEC_H11 = {
  { ALPN_HTTP_1_1 }, 1
};
```

[↑ Back to docs](vtls_c_docs.md)

### `ALPN_HTTP_1_1_LENGTH`

```
  if(proto && proto_len) {
    if(proto_len == ALPN_HTTP_1_1_LENGTH &&
       !memcmp(ALPN_HTTP_1_1, proto, ALPN_HTTP_1_1_LENGTH)) {
```

[↑ Back to docs](vtls_c_docs.md)

### `ALPN_NAME_MAX`

```
    len = strlen(spec->entries[i]);
    if(len >= ALPN_NAME_MAX)
      return CURLE_FAILED_INIT;
```

[↑ Back to docs](vtls_c_docs.md)

### `ALPN_SPEC_H11`

```
#ifdef USE_SSL
static const struct alpn_spec ALPN_SPEC_H11 = {
  { ALPN_HTTP_1_1 }, 1
```

[↑ Back to docs](vtls_c_docs.md)

### `ALPN_SPEC_H2_H11`

```
#ifdef USE_HTTP2
static const struct alpn_spec ALPN_SPEC_H2_H11 = {
  { ALPN_H2, ALPN_HTTP_1_1 }, 2
```

[↑ Back to docs](vtls_c_docs.md)

### `AND`

```
  pem_count = begin_pos - pem;
  /* Invalid if not at beginning AND not directly following \n */
  if(0 != pem_count && '\n' != pem[pem_count - 1])
```

[↑ Back to docs](vtls_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vtls_c_docs.md)

### `Added`

```
  }
  CURL_TRC_CF(data, cf, "Added Session ID to cache for %s://%s:%d [%s]",
              store->scheme, store->name, store->remote_port,
```

[↑ Back to docs](vtls_c_docs.md)

### `Allocate`

```

  /* Allocate the required certificate information structures */
  table = calloc((size_t) num, sizeof(struct curl_slist *));
```

[↑ Back to docs](vtls_c_docs.md)

### `Always`

```
    d->len = src->len;
    /* Always duplicate because the connection may survive longer than the
       handle that passed in the blob. */
```

[↑ Back to docs](vtls_c_docs.md)

### `Avoid`

```
  /* Use the ALPN protocol "http/1.1" for HTTP/1.x.
     Avoid "http/1.0" because some servers do not support it. */
  return &ALPN_SPEC_H11;
```

[↑ Back to docs](vtls_c_docs.md)

### `absence`

```
    cf->next->cft->is_alive(cf->next, data, input_pending) :
    FALSE; /* pessimistic in absence of data */
}
```

[↑ Back to docs](vtls_c_docs.md)

### `according`

```
    if(peer->type == CURL_SSL_PEER_DNS && peer->hostname[0]) {
      /* not an IP address, normalize according to RCC 6066 ch. 3,
       * max len of ...
```

[↑ Back to docs](vtls_c_docs.md)

### `actual`

```

    free(ci->certinfo); /* free the actual array too */
    ci->certinfo = NULL;
```

[↑ Back to docs](vtls_c_docs.md)

### `add`

```

  /* Now we should add the session ID and the hostname to the cache, (remove
     the oldest if necessary) */
```

[↑ Back to docs](vtls_c_docs.md)

### `additional`

```
     * Allocate buffer for the pinned key
     * With 1 additional byte for null terminator in case of PEM key
     */
```

[↑ Back to docs](vtls_c_docs.md)

### `addr`

```
#ifdef USE_IPV6
    struct in6_addr addr;
#else
```

[↑ Back to docs](vtls_c_docs.md)

### `address`

```
    if(peer->type == CURL_SSL_PEER_DNS && peer->hostname[0]) {
      /* not an IP address, normalize according to RCC 6066 ch. 3,
       * max len of ...
```

[↑ Back to docs](vtls_c_docs.md)

### `adjust_pollset`

```

void Curl_ssl_adjust_pollset(struct Curl_cfilter *cf, struct Curl_easy *data,
                              struct easy_pollset *ps)
```

[↑ Back to docs](vtls_c_docs.md)

### `after`

```
     * Otherwise we will assume it is PEM and try to decode it
     * after placing null terminator
     */
```

[↑ Back to docs](vtls_c_docs.md)

### `again`

```
    return 1;
  init_ssl = TRUE; /* never again */

```

[↑ Back to docs](vtls_c_docs.md)

### `age`

```
  size_t i;
  long *general_age;
  bool no_match = TRUE;
```

[↑ Back to docs](vtls_c_docs.md)

### `agnostic`

```
 * This sets up a session ID cache to the specified size. Make sure this code
 * is agnostic to what underlying SSL technology we use.
 */
```

[↑ Back to docs](vtls_c_docs.md)

### `all`

```

/* This file is for implementing all "generic" SSL functions that all libcurl
   internals should use. It is then responsible for calling the proper
```

[↑ Back to docs](vtls_c_docs.md)

### `alpn`

```
#ifdef USE_SSL
static const struct alpn_spec ALPN_SPEC_H11 = {
  { ALPN_HTTP_1_1 }, 1
```

[↑ Back to docs](vtls_c_docs.md)

### `alpn_get_spec`

```

static const struct alpn_spec *alpn_get_spec(int httpwant, bool use_alpn)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `alpn_proto_buf`

```

CURLcode Curl_alpn_to_proto_buf(struct alpn_proto_buf *buf,
                                const struct alpn_spec *spec)
```

[↑ Back to docs](vtls_c_docs.md)

### `alpn_spec`

```
#ifdef USE_SSL
static const struct alpn_spec ALPN_SPEC_H11 = {
  { ALPN_HTTP_1_1 }, 1
```

[↑ Back to docs](vtls_c_docs.md)

### `already`

```
  store->age = *general_age;    /* set current age */
  /* free it if there is one already present */
  free(store->name);
```

[↑ Back to docs](vtls_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_c_docs.md)

### `amount`

```
 */
CURLcode Curl_ssl_initsessions(struct Curl_easy *data, size_t amount)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vtls_c_docs.md)

### `any`

```
   SSL-functions in libcurl should call functions in this source file, and not
   to any specific SSL-layer.

```

[↑ Back to docs](vtls_c_docs.md)

### `apache`

```
   "SSL/TLS Strong Encryption: An Introduction"
   https://httpd.apache.org/docs/2.0/ssl/ssl_intro.html
*/
```

[↑ Back to docs](vtls_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vtls_c_docs.md)

### `arg1`

```
                             struct Curl_easy *data,
                             int event, int arg1, void *arg2)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `arg2`

```
                             struct Curl_easy *data,
                             int event, int arg1, void *arg2)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `array`

```

    free(ci->certinfo); /* free the actual array too */
    ci->certinfo = NULL;
```

[↑ Back to docs](vtls_c_docs.md)

### `associate_connection`

```
  NULL,                              /* sha256sum */
  NULL,                              /* associate_connection */
  NULL,                          ...
```

[↑ Back to docs](vtls_c_docs.md)

### `assume`

```
    /*
     * Otherwise we will assume it is PEM and try to decode it
     * after placing null terminator
```

[↑ Back to docs](vtls_c_docs.md)

### `attach_data`

```
  case CF_CTRL_DATA_ATTACH:
    if(Curl_ssl->attach_data) {
      CF_DATA_SAVE(save, cf, data);
```

[↑ Back to docs](vtls_c_docs.md)

### `avail`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_c_docs.md)

### `available_backends`

```

static const struct Curl_ssl *available_backends[] = {
#if defined(USE_WOLFSSL)
```

[↑ Back to docs](vtls_c_docs.md)


## B

### `BEGIN`

```

  begin_pos = strstr(pem, "-----BEGIN PUBLIC KEY-----");
  if(!begin_pos)
```

[↑ Back to docs](vtls_c_docs.md)

### `BLOB_CAINFO`

```
  data->set.ssl.primary.cert_blob = data->set.blobs[BLOB_CERT];
  data->set.ssl.primary.ca_info_blob = data->set.blobs[BLOB_CAINFO];
  data->set.ssl.p...
```

[↑ Back to docs](vtls_c_docs.md)

### `BLOB_CAINFO_PROXY`

```
  data->set.proxy_ssl.primary.ca_info_blob =
    data->set.blobs[BLOB_CAINFO_PROXY];
  data->set.proxy_ssl.primary.issuercert =
```

[↑ Back to docs](vtls_c_docs.md)

### `BLOB_CERT`

```
    data->set.str[STRING_SSL_PINNEDPUBLICKEY];
  data->set.ssl.primary.cert_blob = data->set.blobs[BLOB_CERT];
  data->set.ssl.primary.ca_info_blob = ...
```

[↑ Back to docs](vtls_c_docs.md)

### `BLOB_CERT_PROXY`

```
    data->set.str[STRING_SSL_PINNEDPUBLICKEY_PROXY];
  data->set.proxy_ssl.primary.cert_blob = data->set.blobs[BLOB_CERT_PROXY];
  data->set.proxy_ssl...
```

[↑ Back to docs](vtls_c_docs.md)

### `BLOB_KEY`

```
  data->set.ssl.primary.clientcert = data->set.str[STRING_CERT];
  data->set.ssl.key_blob = data->set.blobs[BLOB_KEY];

```

[↑ Back to docs](vtls_c_docs.md)

### `BLOB_KEY_PROXY`

```
  data->set.proxy_ssl.primary.clientcert = data->set.str[STRING_CERT_PROXY];
  data->set.proxy_ssl.key_blob = data->set.blobs[BLOB_KEY_PROXY];
#ifdef ...
```

[↑ Back to docs](vtls_c_docs.md)

### `BLOB_SSL_ISSUERCERT`

```
  data->set.ssl.primary.issuercert = data->set.str[STRING_SSL_ISSUERCERT];
  data->set.ssl.primary.issuercert_blob = data->set.blobs[BLOB_SSL_ISSUERCE...
```

[↑ Back to docs](vtls_c_docs.md)

### `BLOB_SSL_ISSUERCERT_PROXY`

```
  data->set.proxy_ssl.primary.issuercert_blob =
    data->set.blobs[BLOB_SSL_ISSUERCERT_PROXY];
  data->set.proxy_ssl.primary.CRLfile =
```

[↑ Back to docs](vtls_c_docs.md)

### `BUNDLE_MULTIPLEX`

```
    Curl_multiuse_state(data, can_multi?
                        BUNDLE_MULTIPLEX : BUNDLE_NO_MULTIUSE);
  return CURLE_OK;
```

[↑ Back to docs](vtls_c_docs.md)

### `BUNDLE_NO_MULTIUSE`

```
    Curl_multiuse_state(data, can_multi?
                        BUNDLE_MULTIPLEX : BUNDLE_NO_MULTIUSE);
  return CURLE_OK;
```

[↑ Back to docs](vtls_c_docs.md)

### `back`

```
   internals should use. It is then responsible for calling the proper
   "backend" function.

```

[↑ Back to docs](vtls_c_docs.md)

### `backend`

```
   internals should use. It is then responsible for calling the proper
   "backend" function.

```

[↑ Back to docs](vtls_c_docs.md)

### `backends`

```

static const struct Curl_ssl *available_backends[] = {
#if defined(USE_WOLFSSL)
```

[↑ Back to docs](vtls_c_docs.md)

### `backends_len`

```
  static char backends[200];
  static size_t backends_len;
  const struct Curl_ssl *current;
```

[↑ Back to docs](vtls_c_docs.md)

### `base64`

```
#include "warnless.h"
#include "curl_base64.h"
#include "curl_printf.h"
```

[↑ Back to docs](vtls_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vtls_c_docs.md)

### `because`

```
    d->len = src->len;
    /* Always duplicate because the connection may survive longer than the
       handle that passed in the blob. */
```

[↑ Back to docs](vtls_c_docs.md)

### `been`

```
  if(!ssl_config->primary.cache_session || !data->state.session)
    /* session ID reuse is disabled or the session cache has not been
       setup */
```

[↑ Back to docs](vtls_c_docs.md)

### `begin`

```
{
  char *stripped_pem, *begin_pos, *end_pos;
  size_t pem_count, stripped_pem_count = 0, pem_len;
```

[↑ Back to docs](vtls_c_docs.md)

### `begin_pos`

```
{
  char *stripped_pem, *begin_pos, *end_pos;
  size_t pem_count, stripped_pem_count = 0, pem_len;
```

[↑ Back to docs](vtls_c_docs.md)

### `beginning`

```
  pem_count = begin_pos - pem;
  /* Invalid if not at beginning AND not directly following \n */
  if(0 != pem_count && '\n' != pem[pem_count - 1])
```

[↑ Back to docs](vtls_c_docs.md)

### `being`

```

  /* mark this is being ssl-enabled from here on. */
  connssl->state = ssl_connection_negotiating;
```

[↑ Back to docs](vtls_c_docs.md)

### `between`

```
  /*
   * Here we loop through the pem array one character at a time between the
   * correct indices, and place each character that is not '\n' or '\...
```

[↑ Back to docs](vtls_c_docs.md)

### `bigger`

```
    /*
     * if the size of our certificate is bigger than the file
     * size then it cannot match
```

[↑ Back to docs](vtls_c_docs.md)

### `bits`

```
    if(strcasecompare(peer->hostname, check->name) &&
       ((!cf->conn->bits.conn_to_host && !check->conn_to_host) ||
        (cf->conn->bits.conn_t...
```

[↑ Back to docs](vtls_c_docs.md)

### `blank`

```
    if(!check->sessionid)
      /* not session ID means blank entry */
      continue;
```

[↑ Back to docs](vtls_c_docs.md)

### `blen`

```
  int off = 0;
  unsigned char blen;

```

[↑ Back to docs](vtls_c_docs.md)

### `blob`

```
  do {                                         \
    if(blobdup(&dest->var, source->var))       \
      return FALSE;                            \
```

[↑ Back to docs](vtls_c_docs.md)

### `blobcmp`

```
/* returns TRUE if the blobs are identical */
static bool blobcmp(struct curl_blob *first, struct curl_blob *second)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `blobdup`

```
  do {                                         \
    if(blobdup(&dest->var, source->var))       \
      return FALSE;                            \
```

[↑ Back to docs](vtls_c_docs.md)

### `blobs`

```

/* returns TRUE if the blobs are identical */
static bool blobcmp(struct curl_blob *first, struct curl_blob *second)
```

[↑ Back to docs](vtls_c_docs.md)

### `blocking`

```

  result = Curl_ssl->connect_blocking(cf, data);

```

[↑ Back to docs](vtls_c_docs.md)

### `bool`

```
/* returns TRUE if the blobs are identical */
static bool blobcmp(struct curl_blob *first, struct curl_blob *second)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `both`

```
{
  if(!first && !second) /* both are NULL */
    return TRUE;
```

[↑ Back to docs](vtls_c_docs.md)

### `brand`

```
  data->state.session = session;
  data->state.sessionage = 1; /* this is brand new */
  return CURLE_OK;
```

[↑ Back to docs](vtls_c_docs.md)

### `break`

```
  case CURL_SSLVERSION_MAX_DEFAULT:
    break;

```

[↑ Back to docs](vtls_c_docs.md)

### `buf`

```

static size_t multissl_version(char *buffer, size_t size);

```

[↑ Back to docs](vtls_c_docs.md)

### `buffer`

```

static size_t multissl_version(char *buffer, size_t size);

```

[↑ Back to docs](vtls_c_docs.md)

### `build`

```
  CURLcode result = CURLE_OK;
  struct dynbuf build;

```

[↑ Back to docs](vtls_c_docs.md)

### `byte`

```
     * Allocate buffer for the pinned key
     * With 1 additional byte for null terminator in case of PEM key
     */
```

[↑ Back to docs](vtls_c_docs.md)


## C

### `CAfile`

```
     Curl_safecmp(c1->CApath, c2->CApath) &&
     Curl_safecmp(c1->CAfile, c2->CAfile) &&
     Curl_safecmp(c1->issuercert, c2->issuercert) &&
```

[↑ Back to docs](vtls_c_docs.md)

### `CApath`

```
     blobcmp(c1->issuercert_blob, c2->issuercert_blob) &&
     Curl_safecmp(c1->CApath, c2->CApath) &&
     Curl_safecmp(c1->CAfile, c2->CAfile) &&
```

[↑ Back to docs](vtls_c_docs.md)

### `CF_CTRL_DATA_ATTACH`

```
  switch(event) {
  case CF_CTRL_DATA_ATTACH:
    if(Curl_ssl->attach_data) {
```

[↑ Back to docs](vtls_c_docs.md)

### `CF_CTRL_DATA_DETACH`

```
    break;
  case CF_CTRL_DATA_DETACH:
    if(Curl_ssl->detach_data) {
```

[↑ Back to docs](vtls_c_docs.md)

### `CF_DATA_RESTORE`

```
  cf_close(cf, data);
  CF_DATA_RESTORE(cf, save);
  cf_ctx_free(cf->ctx);
```

[↑ Back to docs](vtls_c_docs.md)

### `CF_DATA_SAVE`

```

  CF_DATA_SAVE(save, cf, data);
  cf_close(cf, data);
```

[↑ Back to docs](vtls_c_docs.md)

### `CF_QUERY_TIMER_APPCONNECT`

```
  switch(query) {
  case CF_QUERY_TIMER_APPCONNECT: {
    struct curltime *when = pres2;
```

[↑ Back to docs](vtls_c_docs.md)

### `CF_TYPE_PROXY`

```
  "SSL-PROXY",
  CF_TYPE_SSL|CF_TYPE_PROXY,
  CURL_LOG_LVL_NONE,
```

[↑ Back to docs](vtls_c_docs.md)

### `CF_TYPE_SSL`

```
  "SSL",
  CF_TYPE_SSL,
  CURL_LOG_LVL_NONE,
```

[↑ Back to docs](vtls_c_docs.md)

### `CLONE_BLOB`

```

#define CLONE_BLOB(var)                        \
  do {                                         \
```

[↑ Back to docs](vtls_c_docs.md)

### `CLONE_STRING`

```

#define CLONE_STRING(var)                    \
  do {                                       \
```

[↑ Back to docs](vtls_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vtls_c_docs.md)

### `CRLfile`

```
     strcasecompare(c1->curves, c2->curves) &&
     strcasecompare(c1->CRLfile, c2->CRLfile) &&
     strcasecompare(c1->pinned_key, c2->pinned_key))
```

[↑ Back to docs](vtls_c_docs.md)

### `CURLE_BAD_CONTENT_ENCODING`

```
  if(!pem)
    return CURLE_BAD_CONTENT_ENCODING;

```

[↑ Back to docs](vtls_c_docs.md)

### `CURLE_FAILED_INIT`

```
  if(multissl_setup(NULL))
    return CURLE_FAILED_INIT;
  return Curl_ssl->connect_blocking(cf, data);
```

[↑ Back to docs](vtls_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
  (void)length;
  return CURLE_NOT_BUILT_IN;
}
```

[↑ Back to docs](vtls_c_docs.md)

### `CURLE_OK`

```
  }
  return CURLE_OK;
}
```

[↑ Back to docs](vtls_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
      failf(data, "SSL shutdown timeout");
      return CURLE_OPERATION_TIMEDOUT;
    }
```

[↑ Back to docs](vtls_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    if(!d)
      return CURLE_OUT_OF_MEMORY;
    d->len = src->len;
```

[↑ Back to docs](vtls_c_docs.md)

### `CURLE_RECV_ERROR`

```
        failf(data, "select/poll on SSL socket, errno: %d", SOCKERRNO);
        result = CURLE_RECV_ERROR;
        goto out;
```

[↑ Back to docs](vtls_c_docs.md)

### `CURLE_SSL_CONNECT_ERROR`

```
  if(!ssl_prefs_check(data))
    return CURLE_SSL_CONNECT_ERROR;

```

[↑ Back to docs](vtls_c_docs.md)

### `CURLE_SSL_PINNEDPUBKEYNOTMATCH`

```
  unsigned char *buf = NULL, *pem_ptr = NULL;
  CURLcode result = CURLE_SSL_PINNEDPUBKEYNOTMATCH;
#ifdef CURL_DISABLE_VERBOSE_STRINGS
```

[↑ Back to docs](vtls_c_docs.md)

### `CURLE_SSL_SHUTDOWN_FAILED`

```
      if(!result && !done) /* blocking failed? */
        result = CURLE_SSL_SHUTDOWN_FAILED;
      Curl_conn_cf_discard_sub(head, cf, data, FALSE);
```

[↑ Back to docs](vtls_c_docs.md)

### `CURLE_UNKNOWN_OPTION`

```
    cf->next->cft->query(cf->next, data, query, pres1, pres2) :
    CURLE_UNKNOWN_OPTION;
}
```

[↑ Back to docs](vtls_c_docs.md)

### `CURLINFO`

```
static void *multissl_get_internals(struct ssl_connect_data *connssl,
                                    CURLINFO info)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `CURLOPT_SSLVERSION`

```
{
  /* check for CURLOPT_SSLVERSION invalid parameter value */
  const unsigned char sslver = data->set.ssl.primary.version;
```

[↑ Back to docs](vtls_c_docs.md)

### `CURLPROXY_HTTPS2`

```
#ifdef USE_HTTP2
  if(conn->http_proxy.proxytype == CURLPROXY_HTTPS2) {
    use_alpn = TRUE;
```

[↑ Back to docs](vtls_c_docs.md)

### `CURLSSLBACKEND_NONE`

```
#else
  return CURLSSLBACKEND_NONE;
#endif
```

[↑ Back to docs](vtls_c_docs.md)

### `CURLSSLSET_NO_BACKENDS`

```
  (void)avail;
  return CURLSSLSET_NO_BACKENDS;
}
```

[↑ Back to docs](vtls_c_docs.md)

### `CURLSSLSET_OK`

```
           (name && strcasecompare(name, Curl_ssl->info.name)) ?
           CURLSSLSET_OK :
#if defined(CURL_WITH_MULTI_SSL)
```

[↑ Back to docs](vtls_c_docs.md)

### `CURLSSLSET_TOO_LATE`

```
#if defined(CURL_WITH_MULTI_SSL)
           CURLSSLSET_TOO_LATE;
#else
```

[↑ Back to docs](vtls_c_docs.md)

### `CURLSSLSET_UNKNOWN_BACKEND`

```
#else
           CURLSSLSET_UNKNOWN_BACKEND;
#endif
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_BLOB_COPY`

```
       handle that passed in the blob. */
    d->flags = CURL_BLOB_COPY;
    d->data = (void *)((char *)d + sizeof(struct curl_blob));
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_DEFAULT_SSL_BACKEND`

```
  env = env_tmp = curl_getenv("CURL_SSL_BACKEND");
#ifdef CURL_DEFAULT_SSL_BACKEND
  if(!env)
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_DISABLE_PROXY`

```
  data->set.ssl.primary.cache_session = TRUE; /* caching by default */
#ifndef CURL_DISABLE_PROXY
  data->set.proxy_ssl = data->set.ssl;
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
  CURLcode result = CURLE_SSL_PINNEDPUBKEYNOTMATCH;
#ifdef CURL_DISABLE_VERBOSE_STRINGS
  (void)data;
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_FORMAT_SOCKET_T`

```
        CURL_TRC_CF(data, cf, "adjust_pollset, POLLOUT fd=%"
                    CURL_FORMAT_SOCKET_T, sock);
      }
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_HTTP_VERSION_1_1`

```
  bool use_alpn = conn->bits.tls_enable_alpn;
  int httpwant = CURL_HTTP_VERSION_1_1;

```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_HTTP_VERSION_2`

```
#ifdef USE_HTTP2
  if(httpwant >= CURL_HTTP_VERSION_2)
    return &ALPN_SPEC_H2_H11;
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_HTTP_VERSION_3`

```
            !memcmp(ALPN_H3, proto, ALPN_H3_LENGTH)) {
      *palpn = CURL_HTTP_VERSION_3;
      can_multi = 1;
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_HTTP_VERSION_NONE`

```
    else {
      *palpn = CURL_HTTP_VERSION_NONE;
      failf(data, "unsupported ALPN protocol: '%.*s'", (int)proto_len, proto);
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_LOCK_ACCESS_SINGLE`

```
  if(SSLSESSION_SHARED(data))
    Curl_share_lock(data, CURL_LOCK_DATA_SSL_SESSION, CURL_LOCK_ACCESS_SINGLE);
}
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_LOCK_DATA_SSL_SESSION`

```
                                 (data->share->specifier &             \
                                  (1<<CURL_LOCK_DATA_SSL_SESSION)))

```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_LOG_LVL_NONE`

```
  CF_TYPE_SSL,
  CURL_LOG_LVL_NONE,
  ssl_cf_destroy,
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_SHA256_DIGEST_LENGTH`

```
    /* compute sha256sum of public key */
    sha256sumdigest = malloc(CURL_SHA256_DIGEST_LENGTH);
    if(!sha256sumdigest)
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_SOCKET_BAD`

```
    curl_socket_t sock = Curl_conn_cf_get_socket(cf->next, data);
    if(sock != CURL_SOCKET_BAD) {
      if(connssl->io_need & CURL_SSL_IO_NEED_SEND)...
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_SSLVERSION`

```
  const unsigned char sslver = data->set.ssl.primary.version;
  if(sslver >= CURL_SSLVERSION_LAST) {
    failf(data, "Unrecognized parameter value pas...
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_SSLVERSION_LAST`

```
  const unsigned char sslver = data->set.ssl.primary.version;
  if(sslver >= CURL_SSLVERSION_LAST) {
    failf(data, "Unrecognized parameter value pas...
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_SSLVERSION_MAX`

```
  switch(data->set.ssl.primary.version_max) {
  case CURL_SSLVERSION_MAX_NONE:
  case CURL_SSLVERSION_MAX_DEFAULT:
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_SSLVERSION_MAX_DEFAULT`

```
  case CURL_SSLVERSION_MAX_NONE:
  case CURL_SSLVERSION_MAX_DEFAULT:
    break;
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_SSLVERSION_MAX_NONE`

```
  switch(data->set.ssl.primary.version_max) {
  case CURL_SSLVERSION_MAX_NONE:
  case CURL_SSLVERSION_MAX_DEFAULT:
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_SSL_BACKEND`

```

  env = env_tmp = curl_getenv("CURL_SSL_BACKEND");
#ifdef CURL_DEFAULT_SSL_BACKEND
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_SSL_IO_NEED_SEND`

```
    if(sock != CURL_SOCKET_BAD) {
      if(connssl->io_need & CURL_SSL_IO_NEED_SEND) {
        Curl_pollset_set_out_only(data, ps, sock);
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_SSL_PEER_DNS`

```
  peer->hostname = peer->sni = peer->dispname = NULL;
  peer->type = CURL_SSL_PEER_DNS;
}
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_SSL_PEER_IPV4`

```
    if(Curl_inet_pton(AF_INET, hostname, &addr))
      return CURL_SSL_PEER_IPV4;
#ifdef USE_IPV6
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_SSL_PEER_IPV6`

```
    else if(Curl_inet_pton(AF_INET6, hostname, &addr)) {
      return CURL_SSL_PEER_IPV6;
    }
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_TRC_CF`

```
  }
  CURL_TRC_CF(data, cf, "Added Session ID to cache for %s://%s:%d [%s]",
              store->scheme, store->name, store->remote_port,
```

[↑ Back to docs](vtls_c_docs.md)

### `CURL_WITH_MULTI_SSL`

```
{
#ifdef CURL_WITH_MULTI_SSL
  (void)multissl_version(buffer, size);
```

[↑ Back to docs](vtls_c_docs.md)

### `CURLcode`

```

static CURLcode blobdup(struct curl_blob **dest,
                        struct curl_blob *src)
```

[↑ Back to docs](vtls_c_docs.md)

### `CURLsslset`

```
   curl_global_sslset (easy.c) which uses the global init lock. */
CURLsslset Curl_init_sslset_nolock(curl_sslbackend id, const char *name,
          ...
```

[↑ Back to docs](vtls_c_docs.md)

### `Check`

```
/*
 * Check if there is a session ID for the given connection in the cache, and if
 * there is one suitable, it is provided. Returns TRUE when no entr...
```

[↑ Back to docs](vtls_c_docs.md)

### `Clone`

```
{
  /* Clone "primary" SSL configurations from the esay handle to
   * the connection. They are used for connection cache matching and
```

[↑ Back to docs](vtls_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_alpn_set_negotiated`

```

CURLcode Curl_alpn_set_negotiated(struct Curl_cfilter *cf,
                                  struct Curl_easy *data,
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_alpn_to_proto_buf`

```

CURLcode Curl_alpn_to_proto_buf(struct alpn_proto_buf *buf,
                                const struct alpn_spec *spec)
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_alpn_to_proto_str`

```

CURLcode Curl_alpn_to_proto_str(struct alpn_proto_buf *buf,
                                const struct alpn_spec *spec)
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_base64_decode`

```

  result = Curl_base64_decode(stripped_pem, der, der_len);

```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_base64_encode`

```
    if(!encode)
      encode = Curl_base64_encode((char *)sha256sumdigest,
                                  CURL_SHA256_DIGEST_LENGTH, &encoded,
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_cf_create`

```

  result = Curl_cf_create(&cf, &Curl_cft_ssl, ctx);

```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_cf_def_conn_keep_alive`

```
  cf_ssl_is_alive,
  Curl_cf_def_conn_keep_alive,
  ssl_cf_query,
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_cf_def_get_host`

```
  ssl_cf_shutdown,
  Curl_cf_def_get_host,
  ssl_cf_adjust_pollset,
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_cf_def_query`

```
  Curl_cf_def_conn_keep_alive,
  Curl_cf_def_query,
};
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_cf_ssl_insert_after`

```

CURLcode Curl_cf_ssl_insert_after(struct Curl_cfilter *cf_at,
                                  struct Curl_easy *data)
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_cf_ssl_proxy_insert_after`

```

CURLcode Curl_cf_ssl_proxy_insert_after(struct Curl_cfilter *cf_at,
                                        struct Curl_easy *data)
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_cfilter`

```

static CURLcode ssl_connect(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_cft_ssl`

```

struct Curl_cftype Curl_cft_ssl = {
  "SSL",
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_cft_ssl_proxy`

```

struct Curl_cftype Curl_cft_ssl_proxy = {
  "SSL-PROXY",
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_cftype`

```

struct Curl_cftype Curl_cft_ssl = {
  "SSL",
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_conn_cf_add`

```
  if(!result)
    Curl_conn_cf_add(data, conn, sockindex, cf);
  return result;
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_conn_cf_discard_sub`

```
        result = CURLE_SSL_SHUTDOWN_FAILED;
      Curl_conn_cf_discard_sub(head, cf, data, FALSE);
      CURL_TRC_CF(data, cf, "shutdown and remove SS...
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_conn_cf_get_socket`

```
  if(connssl->io_need) {
    curl_socket_t sock = Curl_conn_cf_get_socket(cf->next, data);
    if(sock != CURL_SOCKET_BAD) {
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_conn_cf_insert_after`

```
  if(!result)
    Curl_conn_cf_insert_after(cf_at, cf);
  return result;
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_conn_cf_poll`

```
    if(connssl->io_need) {
      what = Curl_conn_cf_poll(cf, data, timeout_ms);
      if(what < 0) {
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_dyn_add`

```

  if(Curl_dyn_add(&build, label) ||
     Curl_dyn_addn(&build, ":", 1) ||
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_dyn_addn`

```
  if(Curl_dyn_add(&build, label) ||
     Curl_dyn_addn(&build, ":", 1) ||
     Curl_dyn_addn(&build, value, valuelen))
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_dyn_free`

```
  if(!nl) {
    Curl_dyn_free(&build);
    curl_slist_free_all(ci->certinfo[certnum]);
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_dyn_init`

```

  Curl_dyn_init(&build, 10000);

```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_dyn_ptr`

```
  nl = Curl_slist_append_nodup(ci->certinfo[certnum],
                               Curl_dyn_ptr(&build));
  if(!nl) {
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_easy`

```

void Curl_ssl_easy_config_init(struct Curl_easy *data)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_free_primary_ssl_config`

```

static void Curl_free_primary_ssl_config(struct ssl_primary_config *sslc)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_inet_pton`

```
#endif
    if(Curl_inet_pton(AF_INET, hostname, &addr))
      return CURL_SSL_PEER_IPV4;
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_init_sslset_nolock`

```
   curl_global_sslset (easy.c) which uses the global init lock. */
CURLsslset Curl_init_sslset_nolock(curl_sslbackend id, const char *name,
          ...
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_multiuse_state`

```
  if(!Curl_ssl_cf_is_proxy(cf))
    Curl_multiuse_state(data, can_multi?
                        BUNDLE_MULTIPLEX : BUNDLE_NO_MULTIUSE);
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_none_cert_status_request`

```

bool Curl_none_cert_status_request(void)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_none_check_cxn`

```

int Curl_none_check_cxn(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_none_cleanup`

```

void Curl_none_cleanup(void)
{ }
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_none_close_all`

```

void Curl_none_close_all(struct Curl_easy *data UNUSED_PARAM)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_none_data_pending`

```

bool Curl_none_data_pending(struct Curl_cfilter *cf UNUSED_PARAM,
                            const struct Curl_easy *data UNUSED_PARAM)
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_none_engines_list`

```

struct curl_slist *Curl_none_engines_list(struct Curl_easy *data UNUSED_PARAM)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_none_false_start`

```

bool Curl_none_false_start(void)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_none_init`

```

int Curl_none_init(void)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_none_random`

```

CURLcode Curl_none_random(struct Curl_easy *data UNUSED_PARAM,
                          unsigned char *entropy UNUSED_PARAM,
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_none_session_free`

```

void Curl_none_session_free(void *ptr UNUSED_PARAM)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_none_set_engine`

```

CURLcode Curl_none_set_engine(struct Curl_easy *data UNUSED_PARAM,
                              const char *engine UNUSED_PARAM)
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_none_set_engine_default`

```

CURLcode Curl_none_set_engine_default(struct Curl_easy *data UNUSED_PARAM)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_none_shutdown`

```

CURLcode Curl_none_shutdown(struct Curl_cfilter *cf UNUSED_PARAM,
                            struct Curl_easy *data UNUSED_PARAM,
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_now`

```
    cf->connected = TRUE;
    connssl->handshake_done = Curl_now();
    DEBUGASSERT(connssl->state == ssl_connection_complete);
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_pin_peer_pubkey`

```

CURLcode Curl_pin_peer_pubkey(struct Curl_easy *data,
                              const char *pinnedpubkey,
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_pollset_set_in_only`

```
      else {
        Curl_pollset_set_in_only(data, ps, sock);
        CURL_TRC_CF(data, cf, "adjust_pollset, POLLIN fd=%"
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_pollset_set_out_only`

```
      if(connssl->io_need & CURL_SSL_IO_NEED_SEND) {
        Curl_pollset_set_out_only(data, ps, sock);
        CURL_TRC_CF(data, cf, "adjust_pollset,...
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_safecmp`

```
     blobcmp(c1->issuercert_blob, c2->issuercert_blob) &&
     Curl_safecmp(c1->CApath, c2->CApath) &&
     Curl_safecmp(c1->CAfile, c2->CAfile) &&
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_safefree`

```
{
  Curl_safefree(sslc->CApath);
  Curl_safefree(sslc->CAfile);
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_share_lock`

```
  if(SSLSESSION_SHARED(data))
    Curl_share_lock(data, CURL_LOCK_DATA_SSL_SESSION, CURL_LOCK_ACCESS_SINGLE);
}
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_share_unlock`

```
  if(SSLSESSION_SHARED(data))
    Curl_share_unlock(data, CURL_LOCK_DATA_SSL_SESSION);
}
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_shutdown_clear`

```
      result = vtls_shutdown_blocking(cf, data, send_shutdown, &done);
      Curl_shutdown_clear(data, sockindex);
      if(!result && !done) /* block...
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_shutdown_start`

```
      CURL_TRC_CF(data, cf, "shutdown and remove SSL, start");
      Curl_shutdown_start(data, sockindex, NULL);
      result = vtls_shutdown_blocking...
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_shutdown_timeleft`

```
  while(!result && !*done && loop--) {
    timeout_ms = Curl_shutdown_timeleft(cf->conn, cf->sockindex, NULL);

```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_slist_append_nodup`

```

  nl = Curl_slist_append_nodup(ci->certinfo[certnum],
                               Curl_dyn_ptr(&build));
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl`

```

   Curl_ssl_ - prefix for generic ones

```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_`

```

   Curl_ssl_ - prefix for generic ones

```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_adjust_pollset`

```

void Curl_ssl_adjust_pollset(struct Curl_cfilter *cf, struct Curl_easy *data,
                              struct easy_pollset *ps)
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_backend`

```

curl_sslbackend Curl_ssl_backend(void)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_bearssl`

```
#elif defined(USE_BEARSSL)
  &Curl_ssl_bearssl;
#else
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_cert_status_request`

```
 */
bool Curl_ssl_cert_status_request(void)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_cf_get_config`

```
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  struct ssl_config_data *ssl_config = Curl_ssl_cf_get_config(cf, data)...
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_cf_get_primary_config`

```
{
  struct ssl_primary_config *conn_config = Curl_ssl_cf_get_primary_config(cf);
  struct ssl_config_data *ssl_config = Curl_ssl_cf_get_config(cf, dat...
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_cf_is_proxy`

```
               no_match? "Did not find": "Found",
               Curl_ssl_cf_is_proxy(cf) ? "proxy" : "host",
               cf->conn->handler->scheme...
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_cfilter_add`

```

CURLcode Curl_ssl_cfilter_add(struct Curl_easy *data,
                              struct connectdata *conn,
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_cfilter_remove`

```

CURLcode Curl_ssl_cfilter_remove(struct Curl_easy *data,
                                 int sockindex, bool send_shutdown)
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_cleanup`

```
/* Global cleanup */
void Curl_ssl_cleanup(void)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_close_all`

```

void Curl_ssl_close_all(struct Curl_easy *data)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_conn_config_cleanup`

```

void Curl_ssl_conn_config_cleanup(struct connectdata *conn)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_conn_config_init`

```

CURLcode Curl_ssl_conn_config_init(struct Curl_easy *data,
                                   struct connectdata *conn)
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_conn_config_match`

```

bool Curl_ssl_conn_config_match(struct Curl_easy *data,
                                struct connectdata *candidate,
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_conn_config_update`

```

void Curl_ssl_conn_config_update(struct Curl_easy *data, bool for_proxy)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_delsessionid`

```
 */
void Curl_ssl_delsessionid(struct Curl_easy *data, void *ssl_sessionid)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_easy_config_complete`

```

CURLcode Curl_ssl_easy_config_complete(struct Curl_easy *data)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_easy_config_init`

```

void Curl_ssl_easy_config_init(struct Curl_easy *data)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_engines_list`

```
/* Return list of OpenSSL crypto engine names. */
struct curl_slist *Curl_ssl_engines_list(struct Curl_easy *data)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_false_start`

```
 */
bool Curl_ssl_false_start(struct Curl_easy *data)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_free_certinfo`

```

void Curl_ssl_free_certinfo(struct Curl_easy *data)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_get_internals`

```

void *Curl_ssl_get_internals(struct Curl_easy *data, int sockindex,
                             CURLINFO info, int n)
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_getsessionid`

```
 */
bool Curl_ssl_getsessionid(struct Curl_cfilter *cf,
                           struct Curl_easy *data,
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_gnutls`

```
#elif defined(USE_GNUTLS)
  &Curl_ssl_gnutls;
#elif defined(USE_MBEDTLS)
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_init`

```
 */
int Curl_ssl_init(void)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_init_certinfo`

```

CURLcode Curl_ssl_init_certinfo(struct Curl_easy *data, int num)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_initsessions`

```
 */
CURLcode Curl_ssl_initsessions(struct Curl_easy *data, size_t amount)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_kill_session`

```
 */
void Curl_ssl_kill_session(struct Curl_ssl_session *session)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_mbedtls`

```
#elif defined(USE_MBEDTLS)
  &Curl_ssl_mbedtls;
#elif defined(USE_RUSTLS)
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_multi`

```

static const struct Curl_ssl Curl_ssl_multi = {
  { CURLSSLBACKEND_NONE, "multi" },  /* info */
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_openssl`

```
#elif defined(USE_OPENSSL)
  &Curl_ssl_openssl;
#elif defined(USE_SECTRANSP)
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_peer_cleanup`

```

void Curl_ssl_peer_cleanup(struct ssl_peer *peer)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_peer_init`

```

CURLcode Curl_ssl_peer_init(struct ssl_peer *peer, struct Curl_cfilter *cf,
                            int transport)
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_push_certinfo_len`

```
 */
CURLcode Curl_ssl_push_certinfo_len(struct Curl_easy *data,
                                    int certnum,
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_random`

```

CURLcode Curl_ssl_random(struct Curl_easy *data,
                         unsigned char *entropy,
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_rustls`

```
#elif defined(USE_RUSTLS)
  &Curl_ssl_rustls;
#elif defined(USE_OPENSSL)
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_schannel`

```
#elif defined(USE_SCHANNEL)
  &Curl_ssl_schannel;
#elif defined(USE_BEARSSL)
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_sectransp`

```
#elif defined(USE_SECTRANSP)
  &Curl_ssl_sectransp;
#elif defined(USE_SCHANNEL)
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_session`

```
 */
void Curl_ssl_sessionid_lock(struct Curl_easy *data)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_sessionid_dtor`

```
                                size_t idsize,
                                Curl_ssl_sessionid_dtor *sessionid_free_cb)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_sessionid_lock`

```
 */
void Curl_ssl_sessionid_lock(struct Curl_easy *data)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_sessionid_unlock`

```
 */
void Curl_ssl_sessionid_unlock(struct Curl_easy *data)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_set_engine`

```
 */
CURLcode Curl_ssl_set_engine(struct Curl_easy *data, const char *engine)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_set_engine_default`

```
 */
CURLcode Curl_ssl_set_engine_default(struct Curl_easy *data)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_set_sessionid`

```

CURLcode Curl_ssl_set_sessionid(struct Curl_cfilter *cf,
                                struct Curl_easy *data,
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_supports`

```

bool Curl_ssl_supports(struct Curl_easy *data, unsigned int ssl_option)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_version`

```

void Curl_ssl_version(char *buffer, size_t size)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_ssl_wolfssl`

```
#elif defined(USE_WOLFSSL)
  &Curl_ssl_wolfssl;
#elif defined(USE_GNUTLS)
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_strntolower`

```
        }
        Curl_strntolower(peer->sni, peer->hostname, len);
        peer->sni[len] = 0;
```

[↑ Back to docs](vtls_c_docs.md)

### `Curl_timestrcmp`

```
#ifdef USE_TLS_SRP
     !Curl_timestrcmp(c1->username, c2->username) &&
     !Curl_timestrcmp(c1->password, c2->password) &&
```

[↑ Back to docs](vtls_c_docs.md)

### `ca_info_blob`

```
     blobcmp(c1->cert_blob, c2->cert_blob) &&
     blobcmp(c1->ca_info_blob, c2->ca_info_blob) &&
     blobcmp(c1->issuercert_blob, c2->issuercert_blo...
```

[↑ Back to docs](vtls_c_docs.md)

### `cache`

```
  data->set.ssl.primary.verifyhost = TRUE;
  data->set.ssl.primary.cache_session = TRUE; /* caching by default */
#ifndef CURL_DISABLE_PROXY
```

[↑ Back to docs](vtls_c_docs.md)

### `cache_session`

```
  data->set.ssl.primary.verifyhost = TRUE;
  data->set.ssl.primary.cache_session = TRUE; /* caching by default */
#ifndef CURL_DISABLE_PROXY
```

[↑ Back to docs](vtls_c_docs.md)

### `caching`

```
  data->set.ssl.primary.verifyhost = TRUE;
  data->set.ssl.primary.cache_session = TRUE; /* caching by default */
#ifndef CURL_DISABLE_PROXY
```

[↑ Back to docs](vtls_c_docs.md)

### `call`

```
/* This file is for implementing all "generic" SSL functions that all libcurl
   internals should use. It is then responsible for calling the proper
 ...
```

[↑ Back to docs](vtls_c_docs.md)

### `called`

```
{
  /* May be called on an easy that has no connection yet */
  if(data->conn) {
```

[↑ Back to docs](vtls_c_docs.md)

### `caller`

```
    Curl_free_primary_ssl_config(&store->ssl_config);
    store->sessionid = NULL; /* let caller free sessionid */
    goto out;
```

[↑ Back to docs](vtls_c_docs.md)

### `calling`

```
/* This file is for implementing all "generic" SSL functions that all libcurl
   internals should use. It is then responsible for calling the proper
 ...
```

[↑ Back to docs](vtls_c_docs.md)

### `calloc`

```
  (void)data;
  ctx = calloc(1, sizeof(*ctx));
  if(!ctx)
```

[↑ Back to docs](vtls_c_docs.md)

### `can`

```
bool Curl_ssl_conn_config_match(struct Curl_easy *data,
                                struct connectdata *candidate,
                               ...
```

[↑ Back to docs](vtls_c_docs.md)

### `can_multi`

```
{
  int can_multi = 0;
  unsigned char *palpn =
```

[↑ Back to docs](vtls_c_docs.md)

### `candidate`

```
bool Curl_ssl_conn_config_match(struct Curl_easy *data,
                                struct connectdata *candidate,
                               ...
```

[↑ Back to docs](vtls_c_docs.md)

### `cannot`

```
    if(!Curl_ssl->sha256sum) {
      /* without sha256 support, this cannot match */
      return result;
```

[↑ Back to docs](vtls_c_docs.md)

### `case`

```
#include "sendf.h"
#include "strcase.h"
#include "url.h"
```

[↑ Back to docs](vtls_c_docs.md)

### `cert_blob`

```
     (c1->verifystatus == c2->verifystatus) &&
     blobcmp(c1->cert_blob, c2->cert_blob) &&
     blobcmp(c1->ca_info_blob, c2->ca_info_blob) &&
```

[↑ Back to docs](vtls_c_docs.md)

### `cert_status_request`

```
 */
bool Curl_ssl_cert_status_request(void)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `cert_type`

```
#endif
  data->set.ssl.cert_type = data->set.str[STRING_CERT_TYPE];
  data->set.ssl.key = data->set.str[STRING_KEY];
```

[↑ Back to docs](vtls_c_docs.md)

### `certificate`

```

  /* Free any previous certificate information structures */
  Curl_ssl_free_certinfo(data);
```

[↑ Back to docs](vtls_c_docs.md)

### `certinfo`

```

void Curl_ssl_free_certinfo(struct Curl_easy *data)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `certnum`

```
CURLcode Curl_ssl_push_certinfo_len(struct Curl_easy *data,
                                    int certnum,
                                    const...
```

[↑ Back to docs](vtls_c_docs.md)

### `certs`

```
{
  struct curl_certinfo *ci = &data->info.certs;

```

[↑ Back to docs](vtls_c_docs.md)

### `cf_at`

```

CURLcode Curl_cf_ssl_insert_after(struct Curl_cfilter *cf_at,
                                  struct Curl_easy *data)
```

[↑ Back to docs](vtls_c_docs.md)

### `cf_call_data`

```
{
  struct cf_call_data save;

```

[↑ Back to docs](vtls_c_docs.md)

### `cf_close`

```

static void cf_close(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `cf_connect`

```

static CURLcode ssl_cf_connect(struct Curl_cfilter *cf,
                               struct Curl_easy *data,
```

[↑ Back to docs](vtls_c_docs.md)

### `cf_ctx_free`

```

static void cf_ctx_free(struct ssl_connect_data *ctx)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `cf_ctx_new`

```

static struct ssl_connect_data *cf_ctx_new(struct Curl_easy *data,
                                           const struct alpn_spec *alpn)
```

[↑ Back to docs](vtls_c_docs.md)

### `cf_recv`

```

static ssize_t ssl_cf_recv(struct Curl_cfilter *cf,
                           struct Curl_easy *data, char *buf, size_t len,
```

[↑ Back to docs](vtls_c_docs.md)

### `cf_shutdown`

```

static CURLcode ssl_cf_shutdown(struct Curl_cfilter *cf,
                                struct Curl_easy *data,
```

[↑ Back to docs](vtls_c_docs.md)

### `cf_ssl_create`

```

static CURLcode cf_ssl_create(struct Curl_cfilter **pcf,
                              struct Curl_easy *data,
```

[↑ Back to docs](vtls_c_docs.md)

### `cf_ssl_is_alive`

```

static bool cf_ssl_is_alive(struct Curl_cfilter *cf, struct Curl_easy *data,
                            bool *input_pending)
```

[↑ Back to docs](vtls_c_docs.md)

### `cf_ssl_proxy_create`

```

static CURLcode cf_ssl_proxy_create(struct Curl_cfilter **pcf,
                                    struct Curl_easy *data,
```

[↑ Back to docs](vtls_c_docs.md)

### `cfilter`

```
#include "urldata.h"
#include "cfilters.h"

```

[↑ Back to docs](vtls_c_docs.md)

### `cfilters`

```
#include "urldata.h"
#include "cfilters.h"

```

[↑ Back to docs](vtls_c_docs.md)

### `cft`

```
  if(cf->next)
    cf->next->cft->do_close(cf->next, data);
  CF_DATA_RESTORE(cf, save);
```

[↑ Back to docs](vtls_c_docs.md)

### `chain`

```
    struct Curl_cfilter *cf;
    /* get first SSL filter in chain, if any is present */
    cf = get_ssl_filter(data->conn->cfilter[sockindex]);
```

[↑ Back to docs](vtls_c_docs.md)

### `change`

```
      /*
       * change back the null-terminator we changed earlier,
       * and look for next begin
```

[↑ Back to docs](vtls_c_docs.md)

### `changed`

```
      /*
       * change back the null-terminator we changed earlier,
       * and look for next begin
```

[↑ Back to docs](vtls_c_docs.md)

### `char`

```
    d->flags = CURL_BLOB_COPY;
    d->data = (void *)((char *)d + sizeof(struct curl_blob));
    memcpy(d->data, src->data, src->len);
```

[↑ Back to docs](vtls_c_docs.md)

### `character`

```
  /*
   * Here we loop through the pem array one character at a time between the
   * correct indices, and place each character that is not '\n' or '\...
```

[↑ Back to docs](vtls_c_docs.md)

### `check`

```

/* convenience macro to check if this handle is using a shared SSL session */
#define SSLSESSION_SHARED(data) (data->share &&                        ...
```

[↑ Back to docs](vtls_c_docs.md)

### `check_cxn`

```

int Curl_none_check_cxn(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `cipher_list`

```
#endif
     strcasecompare(c1->cipher_list, c2->cipher_list) &&
     strcasecompare(c1->cipher_list13, c2->cipher_list13) &&
```

[↑ Back to docs](vtls_c_docs.md)

### `cipher_list13`

```
     strcasecompare(c1->cipher_list, c2->cipher_list) &&
     strcasecompare(c1->cipher_list13, c2->cipher_list13) &&
     strcasecompare(c1->curves, ...
```

[↑ Back to docs](vtls_c_docs.md)

### `cleanup`

```

void Curl_ssl_conn_config_cleanup(struct connectdata *conn)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `clientcert`

```
     Curl_safecmp(c1->issuercert, c2->issuercert) &&
     Curl_safecmp(c1->clientcert, c2->clientcert) &&
#ifdef USE_TLS_SRP
```

[↑ Back to docs](vtls_c_docs.md)

### `clone`

```

static bool clone_ssl_primary_config(struct ssl_primary_config *source,
                                     struct ssl_primary_config *dest)
```

[↑ Back to docs](vtls_c_docs.md)

### `clone_conn_to_host`

```
  char *clone_host = NULL;
  char *clone_conn_to_host = NULL;
  int conn_to_port;
```

[↑ Back to docs](vtls_c_docs.md)

### `clone_host`

```
  long oldest_age;
  char *clone_host = NULL;
  char *clone_conn_to_host = NULL;
```

[↑ Back to docs](vtls_c_docs.md)

### `clone_ssl_primary_config`

```

static bool clone_ssl_primary_config(struct ssl_primary_config *source,
                                     struct ssl_primary_config *dest)
```

[↑ Back to docs](vtls_c_docs.md)

### `close`

```

void Curl_ssl_close_all(struct Curl_easy *data)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `close_all`

```

void Curl_ssl_close_all(struct Curl_easy *data)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `close_one`

```
  multissl_get_internals,            /* get_internals */
  multissl_close,                    /* close_one */
  Curl_none_close_all,               /* ...
```

[↑ Back to docs](vtls_c_docs.md)

### `closed`

```
   *     1 means the connection is still in place
   *     0 means the connection has been closed
   *    -1 means the connection status is unknown
```

[↑ Back to docs](vtls_c_docs.md)

### `code`

```

   Note that this source code uses the functions of the configured SSL
   backend via the global Curl_ssl instance.
```

[↑ Back to docs](vtls_c_docs.md)

### `codes`

```
   *
   * Return codes:
   *     1 means the connection is still in place
```

[↑ Back to docs](vtls_c_docs.md)

### `compare`

```
#endif
     strcasecompare(c1->cipher_list, c2->cipher_list) &&
     strcasecompare(c1->cipher_list13, c2->cipher_list13) &&
```

[↑ Back to docs](vtls_c_docs.md)

### `compute`

```

    /* compute sha256sum of public key */
    sha256sumdigest = malloc(CURL_SHA256_DIGEST_LENGTH);
```

[↑ Back to docs](vtls_c_docs.md)

### `configurations`

```
{
  /* Clone "primary" SSL configurations from the esay handle to
   * the connection. They are used for connection cache matching and
```

[↑ Back to docs](vtls_c_docs.md)

### `configured`

```

   Note that this source code uses the functions of the configured SSL
   backend via the global Curl_ssl instance.
```

[↑ Back to docs](vtls_c_docs.md)

### `conn`

```
#include "inet_pton.h"
#include "connect.h"
#include "select.h"
```

[↑ Back to docs](vtls_c_docs.md)

### `conn_config`

```

bool Curl_ssl_conn_config_match(struct Curl_easy *data,
                                struct connectdata *candidate,
```

[↑ Back to docs](vtls_c_docs.md)

### `conn_to_host`

```
    if(strcasecompare(peer->hostname, check->name) &&
       ((!cf->conn->bits.conn_to_host && !check->conn_to_host) ||
        (cf->conn->bits.conn_t...
```

[↑ Back to docs](vtls_c_docs.md)

### `conn_to_port`

```
         strcasecompare(cf->conn->conn_to_host.name, check->conn_to_host))) &&
       ((!cf->conn->bits.conn_to_port && check->conn_to_port == -1) ||
...
```

[↑ Back to docs](vtls_c_docs.md)

### `connect`

```
#include "inet_pton.h"
#include "connect.h"
#include "select.h"
```

[↑ Back to docs](vtls_c_docs.md)

### `connect_blocking`

```

  result = Curl_ssl->connect_blocking(cf, data);

```

[↑ Back to docs](vtls_c_docs.md)

### `connect_nonblocking`

```
static CURLcode
ssl_connect_nonblocking(struct Curl_cfilter *cf, struct Curl_easy *data,
                        bool *done)
```

[↑ Back to docs](vtls_c_docs.md)

### `connectdata`

```
bool Curl_ssl_conn_config_match(struct Curl_easy *data,
                                struct connectdata *candidate,
                               ...
```

[↑ Back to docs](vtls_c_docs.md)

### `connected`

```
  }
  cf->connected = FALSE;
}
```

[↑ Back to docs](vtls_c_docs.md)

### `connection`

```
    d->len = src->len;
    /* Always duplicate because the connection may survive longer than the
       handle that passed in the blob. */
```

[↑ Back to docs](vtls_c_docs.md)

### `connssl`

```
{
  struct ssl_connect_data *connssl = cf->ctx;
  CURLcode result;
```

[↑ Back to docs](vtls_c_docs.md)

### `const`

```
#ifdef USE_SSL
static const struct alpn_spec ALPN_SPEC_H11 = {
  { ALPN_HTTP_1_1 }, 1
```

[↑ Back to docs](vtls_c_docs.md)

### `continue`

```
      /* not session ID means blank entry */
      continue;
    if(strcasecompare(peer->hostname, check->name) &&
```

[↑ Back to docs](vtls_c_docs.md)

### `convenience`

```

/* convenience macro to check if this handle is using a shared SSL session */
#define SSLSESSION_SHARED(data) (data->share &&                        ...
```

[↑ Back to docs](vtls_c_docs.md)

### `conversion`

```
/*
 * Public key pem to der conversion
 */
```

[↑ Back to docs](vtls_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vtls_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_c_docs.md)

### `correct`

```
   * Here we loop through the pem array one character at a time between the
   * correct indices, and place each character that is not '\n' or '\r'
  ...
```

[↑ Back to docs](vtls_c_docs.md)

### `count`

```
  char *stripped_pem, *begin_pos, *end_pos;
  size_t pem_count, stripped_pem_count = 0, pem_len;
  CURLcode result;
```

[↑ Back to docs](vtls_c_docs.md)

### `crypto`

```

/* Selects an SSL crypto engine
 */
```

[↑ Back to docs](vtls_c_docs.md)

### `ctx`

```

static struct ssl_connect_data *cf_ctx_new(struct Curl_easy *data,
                                           const struct alpn_spec *alpn)
```

[↑ Back to docs](vtls_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_c_docs.md)

### `curl_base64`

```
#include "warnless.h"
#include "curl_base64.h"
#include "curl_printf.h"
```

[↑ Back to docs](vtls_c_docs.md)

### `curl_blob`

```

static CURLcode blobdup(struct curl_blob **dest,
                        struct curl_blob *src)
```

[↑ Back to docs](vtls_c_docs.md)

### `curl_certinfo`

```
{
  struct curl_certinfo *ci = &data->info.certs;

```

[↑ Back to docs](vtls_c_docs.md)

### `curl_getenv`

```

  env = env_tmp = curl_getenv("CURL_SSL_BACKEND");
#ifdef CURL_DEFAULT_SSL_BACKEND
```

[↑ Back to docs](vtls_c_docs.md)

### `curl_global_sslset`

```
/* This function is used to select the SSL backend to use. It is called by
   curl_global_sslset (easy.c) which uses the global init lock. */
CURLssls...
```

[↑ Back to docs](vtls_c_docs.md)

### `curl_md5`

```
#include "timeval.h"
#include "curl_md5.h"
#include "warnless.h"
```

[↑ Back to docs](vtls_c_docs.md)

### `curl_memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](vtls_c_docs.md)

### `curl_off_t`

```
     */
    size = curlx_sotouz((curl_off_t) filesize);
    if(pubkeylen > size)
```

[↑ Back to docs](vtls_c_docs.md)

### `curl_printf`

```
#include "curl_base64.h"
#include "curl_printf.h"
#include "inet_pton.h"
```

[↑ Back to docs](vtls_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](vtls_c_docs.md)

### `curl_slist`

```
/* Return list of OpenSSL crypto engine names. */
struct curl_slist *Curl_ssl_engines_list(struct Curl_easy *data)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `curl_slist_free_all`

```
    for(i = 0; i<ci->num_of_certs; i++) {
      curl_slist_free_all(ci->certinfo[i]);
      ci->certinfo[i] = NULL;
```

[↑ Back to docs](vtls_c_docs.md)

### `curl_socket_t`

```
  if(connssl->io_need) {
    curl_socket_t sock = Curl_conn_cf_get_socket(cf->next, data);
    if(sock != CURL_SOCKET_BAD) {
```

[↑ Back to docs](vtls_c_docs.md)

### `curl_ssl_backend`

```
CURLsslset Curl_init_sslset_nolock(curl_sslbackend id, const char *name,
                                   const curl_ssl_backend ***avail)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `curl_sslbackend`

```

curl_sslbackend Curl_ssl_backend(void)
{
```

[↑ Back to docs](vtls_c_docs.md)

### `curltime`

```
  case CF_QUERY_TIMER_APPCONNECT: {
    struct curltime *when = pres2;
    if(cf->connected && !Curl_ssl_cf_is_proxy(cf))
```

[↑ Back to docs](vtls_c_docs.md)

### `curlx_sotouz`

```
     */
    size = curlx_sotouz((curl_off_t) filesize);
    if(pubkeylen > size)
```

[↑ Back to docs](vtls_c_docs.md)

### `current`

```
  store->sessionid_free = sessionid_free_cb;
  store->age = *general_age;    /* set current age */
  /* free it if there is one already present */
```

[↑ Back to docs](vtls_c_docs.md)

### `curves`

```
     strcasecompare(c1->cipher_list13, c2->cipher_list13) &&
     strcasecompare(c1->curves, c2->curves) &&
     strcasecompare(c1->CRLfile, c2->CRLfi...
```

[↑ Back to docs](vtls_c_docs.md)


## D

### `DEBUGASSERT`

```
{
  DEBUGASSERT(dest);
  DEBUGASSERT(!*dest);
```

[↑ Back to docs](vtls_c_docs.md)

### `DEBUGF`

```

  DEBUGF(infof(data, "%s Session ID in cache for %s %s://%s:%d",
               no_match? "Did not find": "Found",
```

[↑ Back to docs](vtls_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vtls_c_docs.md)

### `Default`

```
/*
 * Default implementations for unsupported functions.
 */
```

[↑ Back to docs](vtls_c_docs.md)

### `Delete`

```
/*
 * Delete the given session ID from the cache.
 */
```

[↑ Back to docs](vtls_c_docs.md)

### `Determine`

```

    /* Determine the file's size */
    if(fseek(fp, 0, SEEK_END))
```

[↑ Back to docs](vtls_c_docs.md)

### `Did`

```
  DEBUGF(infof(data, "%s Session ID in cache for %s %s://%s:%d",
               no_match? "Did not find": "Found",
               Curl_ssl_cf_is_proxy...
```

[↑ Back to docs](vtls_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vtls_c_docs.md)

### `data`

```

#include "urldata.h"
#include "cfilters.h"
```

[↑ Back to docs](vtls_c_docs.md)

### `data_pending`

```

bool Curl_none_data_pending(struct Curl_cfilter *cf UNUSED_PARAM,
                            const struct Curl_easy *data UNUSED_PARAM)
```

[↑ Back to docs](vtls_c_docs.md)

### `decode`

```

  result = Curl_base64_decode(stripped_pem, der, der_len);

```

[↑ Back to docs](vtls_c_docs.md)

### `decoded`

```
     * if the size of our certificate does not match the size of
     * the decoded file, they cannot be the same, otherwise compare
     */
```

[↑ Back to docs](vtls_c_docs.md)

### `decrypted`

```
  NULL,                              /* disassociate_connection */
  multissl_recv_plain,               /* recv decrypted data */
  multissl_send_plai...
```

[↑ Back to docs](vtls_c_docs.md)

### `default`

```
  /*
   * libcurl 7.10 introduced SSL verification *by default*! This needs to be
   * switched off unless wanted.
```

[↑ Back to docs](vtls_c_docs.md)

### `defensive`

```
  if(session->sessionid) {
    /* defensive check */

```

[↑ Back to docs](vtls_c_docs.md)


## E

### `END`

```
#else
  return CURLSSLBACKEND_NONE;
#endif
```

[↑ Back to docs](vtls_c_docs.md)

### `Encryption`

```

   "SSL/TLS Strong Encryption: An Introduction"
   https://httpd.apache.org/docs/2.0/ssl/ssl_intro.html
```

[↑ Back to docs](vtls_c_docs.md)

### `Every`

```
  (void)send_shutdown;
  /* Every SSL backend should have a shutdown implementation. Until we
   * have implemented that, we put this fake in place. *...
```

[↑ Back to docs](vtls_c_docs.md)


## F

### `FALSE`

```
      if(!dest->var)                         \
        return FALSE;                        \
    }                                        \
```

[↑ Back to docs](vtls_c_docs.md)

### `FILE`

```
  data->set.ssl.primary.CApath = data->set.str[STRING_SSL_CAPATH];
  data->set.ssl.primary.CAfile = data->set.str[STRING_SSL_CAFILE];
  data->set.ssl....
```

[↑ Back to docs](vtls_c_docs.md)

### `Failed`

```
  if(result) {
    failf(data, "Failed to add Session ID to cache for %s://%s:%d [%s]",
          store->scheme, store->name, store->remote_port,
```

[↑ Back to docs](vtls_c_docs.md)

### `Fall`

```

  /* Fall back to first available backend */
  Curl_ssl = available_backends[0];
```

[↑ Back to docs](vtls_c_docs.md)

### `Found`

```
  DEBUGF(infof(data, "%s Session ID in cache for %s %s://%s:%d",
               no_match? "Did not find": "Found",
               Curl_ssl_cf_is_proxy...
```

[↑ Back to docs](vtls_c_docs.md)

### `Free`

```

  /* Free any previous certificate information structures */
  Curl_ssl_free_certinfo(data);
```

[↑ Back to docs](vtls_c_docs.md)


## G

### `Generic`

```
/*
 * Generic pinned public key check.
 */
```

[↑ Back to docs](vtls_c_docs.md)

### `Global`

```
/**
 * Global SSL init
 *
```

[↑ Back to docs](vtls_c_docs.md)


## H

### `HAVE_FCNTL_H`

```
#endif
#ifdef HAVE_FCNTL_H
#include <fcntl.h>
```

[↑ Back to docs](vtls_c_docs.md)

### `HAVE_SYS_STAT_H`

```
#endif
#ifdef HAVE_SYS_STAT_H
#include <sys/stat.h>
```

[↑ Back to docs](vtls_c_docs.md)

### `HAVE_SYS_TYPES_H`

```

#ifdef HAVE_SYS_TYPES_H
#include <sys/types.h>
```

[↑ Back to docs](vtls_c_docs.md)

### `HTTP`

```
static const struct alpn_spec ALPN_SPEC_H11 = {
  { ALPN_HTTP_1_1 }, 1
};
```

[↑ Back to docs](vtls_c_docs.md)

### `Here`

```
  /*
   * Here we loop through the pem array one character at a time between the
   * correct indices, and place each character that is not '\n' or '\...
```

[↑ Back to docs](vtls_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vtls_c_docs.md)

### `Introduction`

```

   "SSL/TLS Strong Encryption: An Introduction"
   https://httpd.apache.org/docs/2.0/ssl/ssl_intro.html
```

[↑ Back to docs](vtls_c_docs.md)

### `Invalid`

```
  pem_count = begin_pos - pem;
  /* Invalid if not at beginning AND not directly following \n */
  if(0 != pem_count && '\n' != pem[pem_count - 1])
```

[↑ Back to docs](vtls_c_docs.md)


## K

### `KEY`

```
  data->set.ssl.primary.pinned_key =
    data->set.str[STRING_SSL_PINNEDPUBLICKEY];
  data->set.ssl.primary.cert_blob = data->set.blobs[BLOB_CERT];
```

[↑ Back to docs](vtls_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vtls_c_docs.md)

### `Kill`

```
/*
 * Kill a single session ID entry in the cache.
 */
```

[↑ Back to docs](vtls_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vtls_c_docs.md)

### `Lock`

```
/*
 * Lock shared SSL session data
 */
```

[↑ Back to docs](vtls_c_docs.md)


## M

### `MAX_PINNED_PUBKEY_SIZE`

```
      break;
    if(filesize < 0 || filesize > MAX_PINNED_PUBKEY_SIZE)
      break;
```

[↑ Back to docs](vtls_c_docs.md)

### `Make`

```
/*
 * This sets up a session ID cache to the specified size. Make sure this code
 * is agnostic to what underlying SSL technology we use.
```

[↑ Back to docs](vtls_c_docs.md)

### `May`

```
{
  /* May be called on an easy that has no connection yet */
  if(data->conn) {
```

[↑ Back to docs](vtls_c_docs.md)

### `Missing`

```
#else
#error "Missing struct Curl_ssl for selected SSL backend"
#endif
```

[↑ Back to docs](vtls_c_docs.md)


## N

### `NOT`

```
/*
 * 'value' is NOT a null-terminated string
 */
```

[↑ Back to docs](vtls_c_docs.md)

### `NULL`

```
    else                                     \
      dest->var = NULL;                      \
  } while(0)
```

[↑ Back to docs](vtls_c_docs.md)

### `Note`

```

   Note that this source code uses the functions of the configured SSL
   backend via the global Curl_ssl instance.
```

[↑ Back to docs](vtls_c_docs.md)

### `Now`

```

  /* Now we should add the session ID and the hostname to the cache, (remove
     the oldest if necessary) */
```

[↑ Back to docs](vtls_c_docs.md)


## O

### `Once`

```

  /* We need the hostname for SNI negotiation. Once handshaked, this remains
   * the SNI hostname for the TLS connection. When the connection is reu...
```

[↑ Back to docs](vtls_c_docs.md)

### `OpenSSL`

```

/* Return list of OpenSSL crypto engine names. */
struct curl_slist *Curl_ssl_engines_list(struct Curl_easy *data)
```

[↑ Back to docs](vtls_c_docs.md)

### `Otherwise`

```
    /*
     * Otherwise we will assume it is PEM and try to decode it
     * after placing null terminator
```

[↑ Back to docs](vtls_c_docs.md)


## P

### `PEM`

```
     * Allocate buffer for the pinned key
     * With 1 additional byte for null terminator in case of PEM key
     */
```

[↑ Back to docs](vtls_c_docs.md)

### `POLLIN`

```
        Curl_pollset_set_in_only(data, ps, sock);
        CURL_TRC_CF(data, cf, "adjust_pollset, POLLIN fd=%"
                    CURL_FORMAT_SOCKET_T...
```

[↑ Back to docs](vtls_c_docs.md)

### `POLLOUT`

```
        Curl_pollset_set_out_only(data, ps, sock);
        CURL_TRC_CF(data, cf, "adjust_pollset, POLLOUT fd=%"
                    CURL_FORMAT_SOCKET...
```

[↑ Back to docs](vtls_c_docs.md)

### `PROXY`

```
  data->set.ssl.primary.cache_session = TRUE; /* caching by default */
#ifndef CURL_DISABLE_PROXY
  data->set.proxy_ssl = data->set.ssl;
```

[↑ Back to docs](vtls_c_docs.md)

### `PUBLIC`

```
  data->set.ssl.primary.pinned_key =
    data->set.str[STRING_SSL_PINNEDPUBLICKEY];
  data->set.ssl.primary.cert_blob = data->set.blobs[BLOB_CERT];
```

[↑ Back to docs](vtls_c_docs.md)

### `Place`

```
  }
  /* Place the null terminator in the correct place */
  stripped_pem[stripped_pem_count] = '\0';
```

[↑ Back to docs](vtls_c_docs.md)

### `Previous`

```
      failf(data, "unsupported ALPN protocol: '%.*s'", (int)proto_len, proto);
      /* TODO: do we want to fail this? Previous code just ignored it a...
```

[↑ Back to docs](vtls_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](vtls_c_docs.md)

### `Public`

```
/*
 * Public key pem to der conversion
 */
```

[↑ Back to docs](vtls_c_docs.md)


## R

### `RCC`

```
    if(peer->type == CURL_SSL_PEER_DNS && peer->hostname[0]) {
      /* not an IP address, normalize according to RCC 6066 ch. 3,
       * max len of ...
```

[↑ Back to docs](vtls_c_docs.md)

### `Return`

```
 * Check if there is a session ID for the given connection in the cache, and if
 * there is one suitable, it is provided. Returns TRUE when no entry m...
```

[↑ Back to docs](vtls_c_docs.md)

### `Returns`

```
 * Check if there is a session ID for the given connection in the cache, and if
 * there is one suitable, it is provided. Returns TRUE when no entry m...
```

[↑ Back to docs](vtls_c_docs.md)


## S

### `SEEK_END`

```
    /* Determine the file's size */
    if(fseek(fp, 0, SEEK_END))
      break;
```

[↑ Back to docs](vtls_c_docs.md)

### `SEEK_SET`

```
    filesize = ftell(fp);
    if(fseek(fp, 0, SEEK_SET))
      break;
```

[↑ Back to docs](vtls_c_docs.md)

### `SNI`

```

  /* We need the hostname for SNI negotiation. Once handshaked, this remains
   * the SNI hostname for the TLS connection. When the connection is reu...
```

[↑ Back to docs](vtls_c_docs.md)

### `SOCKERRNO`

```
        /* fatal error */
        failf(data, "select/poll on SSL socket, errno: %d", SOCKERRNO);
        result = CURLE_RECV_ERROR;
```

[↑ Back to docs](vtls_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vtls_c_docs.md)

### `SSL`

```

/* This file is for implementing all "generic" SSL functions that all libcurl
   internals should use. It is then responsible for calling the proper
```

[↑ Back to docs](vtls_c_docs.md)

### `SSLSESSION_SHARED`

```
/* convenience macro to check if this handle is using a shared SSL session */
#define SSLSESSION_SHARED(data) (data->share &&                        \...
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_CERT`

```
#endif
  data->set.ssl.cert_type = data->set.str[STRING_CERT_TYPE];
  data->set.ssl.key = data->set.str[STRING_KEY];
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_CERT_PROXY`

```
  data->set.proxy_ssl.key_passwd = data->set.str[STRING_KEY_PASSWD_PROXY];
  data->set.proxy_ssl.primary.clientcert = data->set.str[STRING_CERT_PROXY]...
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_CERT_TYPE`

```
#endif
  data->set.ssl.cert_type = data->set.str[STRING_CERT_TYPE];
  data->set.ssl.key = data->set.str[STRING_KEY];
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_CERT_TYPE_PROXY`

```
    data->set.str[STRING_SSL_CRLFILE_PROXY];
  data->set.proxy_ssl.cert_type = data->set.str[STRING_CERT_TYPE_PROXY];
  data->set.proxy_ssl.key = data...
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_KEY`

```
  data->set.ssl.cert_type = data->set.str[STRING_CERT_TYPE];
  data->set.ssl.key = data->set.str[STRING_KEY];
  data->set.ssl.key_type = data->set.str...
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_KEY_PASSWD`

```
  data->set.ssl.key_type = data->set.str[STRING_KEY_TYPE];
  data->set.ssl.key_passwd = data->set.str[STRING_KEY_PASSWD];
  data->set.ssl.primary.clie...
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_KEY_PASSWD_PROXY`

```
  data->set.proxy_ssl.key_type = data->set.str[STRING_KEY_TYPE_PROXY];
  data->set.proxy_ssl.key_passwd = data->set.str[STRING_KEY_PASSWD_PROXY];
  da...
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_KEY_PROXY`

```
  data->set.proxy_ssl.cert_type = data->set.str[STRING_CERT_TYPE_PROXY];
  data->set.proxy_ssl.key = data->set.str[STRING_KEY_PROXY];
  data->set.prox...
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_KEY_TYPE`

```
  data->set.ssl.key = data->set.str[STRING_KEY];
  data->set.ssl.key_type = data->set.str[STRING_KEY_TYPE];
  data->set.ssl.key_passwd = data->set.str...
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_KEY_TYPE_PROXY`

```
  data->set.proxy_ssl.key = data->set.str[STRING_KEY_PROXY];
  data->set.proxy_ssl.key_type = data->set.str[STRING_KEY_TYPE_PROXY];
  data->set.proxy_...
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_SSL_CAFILE`

```
  data->set.ssl.primary.CApath = data->set.str[STRING_SSL_CAPATH];
  data->set.ssl.primary.CAfile = data->set.str[STRING_SSL_CAFILE];
  data->set.ssl....
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_SSL_CAFILE_PROXY`

```
  data->set.proxy_ssl.primary.CApath = data->set.str[STRING_SSL_CAPATH_PROXY];
  data->set.proxy_ssl.primary.CAfile = data->set.str[STRING_SSL_CAFILE_...
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_SSL_CAPATH`

```
{
  data->set.ssl.primary.CApath = data->set.str[STRING_SSL_CAPATH];
  data->set.ssl.primary.CAfile = data->set.str[STRING_SSL_CAFILE];
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_SSL_CAPATH_PROXY`

```
#ifndef CURL_DISABLE_PROXY
  data->set.proxy_ssl.primary.CApath = data->set.str[STRING_SSL_CAPATH_PROXY];
  data->set.proxy_ssl.primary.CAfile = data-...
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_SSL_CIPHER13_LIST`

```
  data->set.ssl.primary.cipher_list13 =
    data->set.str[STRING_SSL_CIPHER13_LIST];
  data->set.ssl.primary.pinned_key =
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_SSL_CIPHER13_LIST_PROXY`

```
  data->set.proxy_ssl.primary.cipher_list13 =
    data->set.str[STRING_SSL_CIPHER13_LIST_PROXY];
  data->set.proxy_ssl.primary.pinned_key =
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_SSL_CIPHER_LIST`

```
  data->set.ssl.primary.cipher_list =
    data->set.str[STRING_SSL_CIPHER_LIST];
  data->set.ssl.primary.cipher_list13 =
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_SSL_CIPHER_LIST_PROXY`

```
  data->set.proxy_ssl.primary.cipher_list =
    data->set.str[STRING_SSL_CIPHER_LIST_PROXY];
  data->set.proxy_ssl.primary.cipher_list13 =
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_SSL_CRLFILE`

```
  data->set.ssl.primary.CAfile = data->set.str[STRING_SSL_CAFILE];
  data->set.ssl.primary.CRLfile = data->set.str[STRING_SSL_CRLFILE];
  data->set.ss...
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_SSL_CRLFILE_PROXY`

```
  data->set.proxy_ssl.primary.CRLfile =
    data->set.str[STRING_SSL_CRLFILE_PROXY];
  data->set.proxy_ssl.cert_type = data->set.str[STRING_CERT_TYPE_...
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_SSL_EC_CURVES`

```
  data->set.ssl.primary.ca_info_blob = data->set.blobs[BLOB_CAINFO];
  data->set.ssl.primary.curves = data->set.str[STRING_SSL_EC_CURVES];
#ifdef USE_...
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_SSL_ISSUERCERT`

```
  data->set.ssl.primary.CRLfile = data->set.str[STRING_SSL_CRLFILE];
  data->set.ssl.primary.issuercert = data->set.str[STRING_SSL_ISSUERCERT];
  data...
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_SSL_ISSUERCERT_PROXY`

```
  data->set.proxy_ssl.primary.issuercert =
    data->set.str[STRING_SSL_ISSUERCERT_PROXY];
  data->set.proxy_ssl.primary.issuercert_blob =
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_SSL_PINNEDPUBLICKEY`

```
  data->set.ssl.primary.pinned_key =
    data->set.str[STRING_SSL_PINNEDPUBLICKEY];
  data->set.ssl.primary.cert_blob = data->set.blobs[BLOB_CERT];
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_SSL_PINNEDPUBLICKEY_PROXY`

```
  data->set.proxy_ssl.primary.pinned_key =
    data->set.str[STRING_SSL_PINNEDPUBLICKEY_PROXY];
  data->set.proxy_ssl.primary.cert_blob = data->set.bl...
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_TLSAUTH_PASSWORD`

```
  data->set.ssl.primary.username = data->set.str[STRING_TLSAUTH_USERNAME];
  data->set.ssl.primary.password = data->set.str[STRING_TLSAUTH_PASSWORD];
...
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_TLSAUTH_PASSWORD_PROXY`

```
  data->set.proxy_ssl.primary.password =
    data->set.str[STRING_TLSAUTH_PASSWORD_PROXY];
#endif
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_TLSAUTH_USERNAME`

```
#ifdef USE_TLS_SRP
  data->set.ssl.primary.username = data->set.str[STRING_TLSAUTH_USERNAME];
  data->set.ssl.primary.password = data->set.str[STRING_...
```

[↑ Back to docs](vtls_c_docs.md)

### `STRING_TLSAUTH_USERNAME_PROXY`

```
  data->set.proxy_ssl.primary.username =
    data->set.str[STRING_TLSAUTH_USERNAME_PROXY];
  data->set.proxy_ssl.primary.password =
```

[↑ Back to docs](vtls_c_docs.md)

### `Selects`

```

/* Selects an SSL crypto engine
 */
```

[↑ Back to docs](vtls_c_docs.md)

### `Session`

```

  DEBUGF(infof(data, "%s Session ID in cache for %s %s://%s:%d",
               no_match? "Did not find": "Found",
```

[↑ Back to docs](vtls_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vtls_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vtls_c_docs.md)

### `Strong`

```

   "SSL/TLS Strong Encryption: An Introduction"
   https://httpd.apache.org/docs/2.0/ssl/ssl_intro.html
```

[↑ Back to docs](vtls_c_docs.md)


## T

### `TLS`

```

   "SSL/TLS Strong Encryption: An Introduction"
   https://httpd.apache.org/docs/2.0/ssl/ssl_intro.html
```

[↑ Back to docs](vtls_c_docs.md)

### `TODO`

```
      failf(data, "unsupported ALPN protocol: '%.*s'", (int)proto_len, proto);
      /* TODO: do we want to fail this? Previous code just ignored it a...
```

[↑ Back to docs](vtls_c_docs.md)

### `TRNSPRT_TCP`

```
  *done = FALSE;
  result = Curl_ssl_peer_init(&connssl->peer, cf, TRNSPRT_TCP);
  if(result)
```

[↑ Back to docs](vtls_c_docs.md)

### `TRUE`

```

/* returns TRUE if the blobs are identical */
static bool blobcmp(struct curl_blob *first, struct curl_blob *second)
```

[↑ Back to docs](vtls_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vtls_c_docs.md)

### `They`

```
  /* Clone "primary" SSL configurations from the esay handle to
   * the connection. They are used for connection cache matching and
   * probably out...
```

[↑ Back to docs](vtls_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vtls_c_docs.md)


## U

### `UNUSED_PARAM`

```

CURLcode Curl_none_shutdown(struct Curl_cfilter *cf UNUSED_PARAM,
                            struct Curl_easy *data UNUSED_PARAM,
```

[↑ Back to docs](vtls_c_docs.md)

### `USE_BEARSSL`

```
  &Curl_ssl_schannel;
#elif defined(USE_BEARSSL)
  &Curl_ssl_bearssl;
```

[↑ Back to docs](vtls_c_docs.md)

### `USE_GNUTLS`

```
  &Curl_ssl_wolfssl;
#elif defined(USE_GNUTLS)
  &Curl_ssl_gnutls;
```

[↑ Back to docs](vtls_c_docs.md)

### `USE_HTTP2`

```
};
#ifdef USE_HTTP2
static const struct alpn_spec ALPN_SPEC_H2_H11 = {
```

[↑ Back to docs](vtls_c_docs.md)

### `USE_HTTP3`

```
#endif
#ifdef USE_HTTP3
    else if(proto_len == ALPN_H3_LENGTH &&
```

[↑ Back to docs](vtls_c_docs.md)

### `USE_IPV6`

```
  if(hostname && hostname[0]) {
#ifdef USE_IPV6
    struct in6_addr addr;
```

[↑ Back to docs](vtls_c_docs.md)

### `USE_MBEDTLS`

```
  &Curl_ssl_gnutls;
#elif defined(USE_MBEDTLS)
  &Curl_ssl_mbedtls;
```

[↑ Back to docs](vtls_c_docs.md)

### `USE_OPENSSL`

```
  &Curl_ssl_rustls;
#elif defined(USE_OPENSSL)
  &Curl_ssl_openssl;
```

[↑ Back to docs](vtls_c_docs.md)

### `USE_RUSTLS`

```
  &Curl_ssl_mbedtls;
#elif defined(USE_RUSTLS)
  &Curl_ssl_rustls;
```

[↑ Back to docs](vtls_c_docs.md)

### `USE_SCHANNEL`

```
  &Curl_ssl_sectransp;
#elif defined(USE_SCHANNEL)
  &Curl_ssl_schannel;
```

[↑ Back to docs](vtls_c_docs.md)

### `USE_SECTRANSP`

```
  &Curl_ssl_openssl;
#elif defined(USE_SECTRANSP)
  &Curl_ssl_sectransp;
```

[↑ Back to docs](vtls_c_docs.md)

### `USE_SSL`

```

#ifdef USE_SSL
static const struct alpn_spec ALPN_SPEC_H11 = {
```

[↑ Back to docs](vtls_c_docs.md)

### `USE_TLS_SRP`

```
     Curl_safecmp(c1->clientcert, c2->clientcert) &&
#ifdef USE_TLS_SRP
     !Curl_timestrcmp(c1->username, c2->username) &&
```

[↑ Back to docs](vtls_c_docs.md)

### `USE_WOLFSSL`

```
  &Curl_ssl_multi;
#elif defined(USE_WOLFSSL)
  &Curl_ssl_wolfssl;
```

[↑ Back to docs](vtls_c_docs.md)

### `USHRT_MAX`

```
        len--;
      if(len < USHRT_MAX) {
        peer->sni = calloc(1, len + 1);
```

[↑ Back to docs](vtls_c_docs.md)

### `Unlock`

```
/*
 * Unlock shared SSL session data
 */
```

[↑ Back to docs](vtls_c_docs.md)

### `Unrecognized`

```
  if(sslver >= CURL_SSLVERSION_LAST) {
    failf(data, "Unrecognized parameter value passed via CURLOPT_SSLVERSION");
    return FALSE;
```

[↑ Back to docs](vtls_c_docs.md)

### `Until`

```
  (void)send_shutdown;
  /* Every SSL backend should have a shutdown implementation. Until we
   * have implemented that, we put this fake in place. *...
```

[↑ Back to docs](vtls_c_docs.md)

### `Use`

```
#endif
  /* Use the ALPN protocol "http/1.1" for HTTP/1.x.
     Avoid "http/1.0" because some servers do not support it. */
```

[↑ Back to docs](vtls_c_docs.md)


## V

### `VTLS_INFOF_ALPN_ACCEPTED_LEN_1STR`

```
    }
    infof(data, VTLS_INFOF_ALPN_ACCEPTED_LEN_1STR, (int)proto_len, proto);
  }
```

[↑ Back to docs](vtls_c_docs.md)

### `VTLS_INFOF_NO_ALPN`

```
    *palpn = CURL_HTTP_VERSION_NONE;
    infof(data, VTLS_INFOF_NO_ALPN);
  }
```

[↑ Back to docs](vtls_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vtls_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vtls_c_docs.md)

### `When`

```
  /* We need the hostname for SNI negotiation. Once handshaked, this remains
   * the SNI hostname for the TLS connection. When the connection is reus...
```

[↑ Back to docs](vtls_c_docs.md)

### `With`

```
     * Allocate buffer for the pinned key
     * With 1 additional byte for null terminator in case of PEM key
     */
```

[↑ Back to docs](vtls_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vtls_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
