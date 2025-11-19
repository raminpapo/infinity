# Keywords Index: vtls.h

**Source:** `third_party/curl/lib/vtls/vtls.h`
**Total Keywords:** 370

---


## A

### `ALPN`

```

#define ALPN_ACCEPTED "ALPN: server accepted "

```

[↑ Back to docs](vtls_h_docs.md)

### `ALPN_ACCEPTED`

```

#define ALPN_ACCEPTED "ALPN: server accepted "

```

[↑ Back to docs](vtls_h_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vtls_h_docs.md)

### `accepted`

```

#define ALPN_ACCEPTED "ALPN: server accepted "

```

[↑ Back to docs](vtls_h_docs.md)

### `access`

```
#define SSLSUPP_SSL_CTX      (1<<3) /* supports CURLOPT_SSL_CTX */
#define SSLSUPP_HTTPS_PROXY  (1<<4) /* supports access via HTTPS proxies */
#define...
```

[↑ Back to docs](vtls_h_docs.md)

### `active`

```
 * chain at `sockindex` of type specified by `info`.
 * For `n` == 0, the first active (top down) instance is returned.
 * 1 gives the second active, ...
```

[↑ Back to docs](vtls_h_docs.md)

### `adaptation`

```

/* Functions to be used by SSL library adaptation functions */

```

[↑ Back to docs](vtls_h_docs.md)

### `after`

```

/* Update certain connection SSL config flags after they have
 * been changed on the easy handle. Will work for `verifypeer`,
```

[↑ Back to docs](vtls_h_docs.md)

### `agree`

```
#define VTLS_INFOF_NO_ALPN                                      \
  "ALPN: server did not agree on a protocol. Uses default."
#define VTLS_INFOF_ALPN_...
```

[↑ Back to docs](vtls_h_docs.md)

### `all`

```
/**
 * Free allocated resources in SSL configs (main + proxy) for
 * the given connection.
```

[↑ Back to docs](vtls_h_docs.md)

### `allocated`

```
/**
 * Free allocated resources in SSL configs (main + proxy) for
 * the given connection.
```

[↑ Back to docs](vtls_h_docs.md)

### `allow`

```
 * other SSL connection from making progress.
 * The purpose of explicitly locking SSL session cache data is to allow
 * individual SSL engines to man...
```

[↑ Back to docs](vtls_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vtls_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vtls_h_docs.md)

### `avail`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_h_docs.md)

### `away`

```

/* When SSL support is not present, just define away these function calls */
#define Curl_ssl_init() 1
```

[↑ Back to docs](vtls_h_docs.md)


## B

### `backend`

```

/* Curl_multi SSL backend-specific data; declared differently by each SSL
   backend */
```

[↑ Back to docs](vtls_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vtls_h_docs.md)

### `been`

```
/* Update certain connection SSL config flags after they have
 * been changed on the easy handle. Will work for `verifypeer`,
 * `verifyhost` and `ver...
```

[↑ Back to docs](vtls_h_docs.md)

### `before`

```
/* Lock session cache mutex.
 * Call this before calling other Curl_ssl_*session* functions
 * Caller should unlock this mutex as soon as possible, as...
```

[↑ Back to docs](vtls_h_docs.md)

### `block`

```
 * Call this before calling other Curl_ssl_*session* functions
 * Caller should unlock this mutex as soon as possible, as it may block
 * other SSL co...
```

[↑ Back to docs](vtls_h_docs.md)

### `bool`

```
 */
bool Curl_ssl_conn_config_match(struct Curl_easy *data,
                                struct connectdata *candidate,
```

[↑ Back to docs](vtls_h_docs.md)

### `buffer`

```
CURLcode Curl_ssl_initsessions(struct Curl_easy *, size_t);
void Curl_ssl_version(char *buffer, size_t size);

```

[↑ Back to docs](vtls_h_docs.md)

### `bytes`

```

/* get N random bytes into the buffer */
CURLcode Curl_ssl_random(struct Curl_easy *data, unsigned char *buffer,
```

[↑ Back to docs](vtls_h_docs.md)


## C

### `CAPATH`

```

#define SSLSUPP_CA_PATH      (1<<0) /* supports CAPATH */
#define SSLSUPP_CERTINFO     (1<<1) /* supports CURLOPT_CERTINFO */
```

[↑ Back to docs](vtls_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vtls_h_docs.md)

### `CURLE_NOT_BUILT_IN`

```
#define Curl_ssl_close_all(x) Curl_nop_stmt
#define Curl_ssl_set_engine(x,y) CURLE_NOT_BUILT_IN
#define Curl_ssl_set_engine_default(x) CURLE_NOT_BUILT...
```

[↑ Back to docs](vtls_h_docs.md)

### `CURLE_OK`

```
#define Curl_ssl_engines_list(x) NULL
#define Curl_ssl_initsessions(x,y) CURLE_OK
#define Curl_ssl_free_certinfo(x) Curl_nop_stmt
```

[↑ Back to docs](vtls_h_docs.md)

### `CURLINFO`

```
void *Curl_ssl_get_internals(struct Curl_easy *data, int sockindex,
                             CURLINFO info, int n);

```

[↑ Back to docs](vtls_h_docs.md)

### `CURLOPT_CERTINFO`

```
#define SSLSUPP_CA_PATH      (1<<0) /* supports CAPATH */
#define SSLSUPP_CERTINFO     (1<<1) /* supports CURLOPT_CERTINFO */
#define SSLSUPP_PINNEDPU...
```

[↑ Back to docs](vtls_h_docs.md)

### `CURLOPT_PINNEDPUBLICKEY`

```
#define SSLSUPP_CERTINFO     (1<<1) /* supports CURLOPT_CERTINFO */
#define SSLSUPP_PINNEDPUBKEY (1<<2) /* supports CURLOPT_PINNEDPUBLICKEY */
#define...
```

[↑ Back to docs](vtls_h_docs.md)

### `CURLOPT_SSL_CTX`

```
#define SSLSUPP_PINNEDPUBKEY (1<<2) /* supports CURLOPT_PINNEDPUBLICKEY */
#define SSLSUPP_SSL_CTX      (1<<3) /* supports CURLOPT_SSL_CTX */
#define ...
```

[↑ Back to docs](vtls_h_docs.md)

### `CURL_DISABLE_PROXY`

```

#ifndef CURL_DISABLE_PROXY
CURLcode Curl_cf_ssl_proxy_insert_after(struct Curl_cfilter *cf_at,
```

[↑ Back to docs](vtls_h_docs.md)

### `CURL_SHA256_DIGEST_LENGTH`

```

#ifndef CURL_SHA256_DIGEST_LENGTH
#define CURL_SHA256_DIGEST_LENGTH 32 /* fixed size */
```

[↑ Back to docs](vtls_h_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_ssl_easy_config_complete(struct Curl_easy *data);

```

[↑ Back to docs](vtls_h_docs.md)

### `CURLsslset`

```

CURLsslset Curl_init_sslset_nolock(curl_sslbackend id, const char *name,
                                   const curl_ssl_backend ***avail);
```

[↑ Back to docs](vtls_h_docs.md)

### `Call`

```
/* Lock session cache mutex.
 * Call this before calling other Curl_ssl_*session* functions
 * Caller should unlock this mutex as soon as possible, as...
```

[↑ Back to docs](vtls_h_docs.md)

### `Caller`

```
 * Call this before calling other Curl_ssl_*session* functions
 * Caller should unlock this mutex as soon as possible, as it may block
 * other SSL co...
```

[↑ Back to docs](vtls_h_docs.md)

### `Can`

```
/**
 * Init SSL peer information for filter. Can be called repeatedly.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `Certificate`

```

/* Certificate information list handling. */

```

[↑ Back to docs](vtls_h_docs.md)

### `Check`

```
                         size_t length);
/* Check pinned public key. */
CURLcode Curl_pin_peer_pubkey(struct Curl_easy *data,
```

[↑ Back to docs](vtls_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_cf_ssl_insert_after`

```

CURLcode Curl_cf_ssl_insert_after(struct Curl_cfilter *cf_at,
                                  struct Curl_easy *data);
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_cf_ssl_proxy_insert_after`

```
#ifndef CURL_DISABLE_PROXY
CURLcode Curl_cf_ssl_proxy_insert_after(struct Curl_cfilter *cf_at,
                                        struct Curl_eas...
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_cfilter`

```
   backend */
struct Curl_cfilter;

```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_cft_ssl`

```

extern struct Curl_cftype Curl_cft_ssl;
#ifndef CURL_DISABLE_PROXY
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_cft_ssl_proxy`

```
#ifndef CURL_DISABLE_PROXY
extern struct Curl_cftype Curl_cft_ssl_proxy;
#endif
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_cftype`

```

extern struct Curl_cftype Curl_cft_ssl;
#ifndef CURL_DISABLE_PROXY
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_easy`

```
 */
void Curl_ssl_easy_config_init(struct Curl_easy *data);

```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_init_sslset_nolock`

```

CURLsslset Curl_init_sslset_nolock(curl_sslbackend id, const char *name,
                                   const curl_ssl_backend ***avail);
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_multi`

```

/* Curl_multi SSL backend-specific data; declared differently by each SSL
   backend */
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_nop_stmt`

```
#define Curl_ssl_init() 1
#define Curl_ssl_cleanup() Curl_nop_stmt
#define Curl_ssl_close_all(x) Curl_nop_stmt
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_pin_peer_pubkey`

```
/* Check pinned public key. */
CURLcode Curl_pin_peer_pubkey(struct Curl_easy *data,
                              const char *pinnedpubkey,
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_`

```
struct ssl_primary_config;
struct Curl_ssl_session;

```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_backend`

```

curl_sslbackend Curl_ssl_backend(void);

```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_cert_status_request`

```

bool Curl_ssl_cert_status_request(void);

```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_cf_get_config`

```
 */
struct ssl_config_data *Curl_ssl_cf_get_config(struct Curl_cfilter *cf,
                                               struct Curl_easy *data);
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_cf_get_primary_config`

```
struct ssl_primary_config *
  Curl_ssl_cf_get_primary_config(struct Curl_cfilter *cf);

```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_cfilter_add`

```

CURLcode Curl_ssl_cfilter_add(struct Curl_easy *data,
                              struct connectdata *conn,
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_cfilter_remove`

```

CURLcode Curl_ssl_cfilter_remove(struct Curl_easy *data,
                                 int sockindex, bool send_shutdown);
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_cleanup`

```
int Curl_ssl_init(void);
void Curl_ssl_cleanup(void);
/* tell the SSL stuff to close down all open information regarding
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_close_all`

```
   connections (and thus session ID caching etc) */
void Curl_ssl_close_all(struct Curl_easy *data);
CURLcode Curl_ssl_set_engine(struct Curl_easy *da...
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_conn_config_cleanup`

```
 */
void Curl_ssl_conn_config_cleanup(struct connectdata *conn);

```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_conn_config_init`

```
 */
CURLcode Curl_ssl_conn_config_init(struct Curl_easy *data,
                                   struct connectdata *conn);
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_conn_config_match`

```
 */
bool Curl_ssl_conn_config_match(struct Curl_easy *data,
                                struct connectdata *candidate,
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_conn_config_update`

```
 * `verifyhost` and `verifystatus`. */
void Curl_ssl_conn_config_update(struct Curl_easy *data, bool for_proxy);

```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_delsessionid`

```
 */
void Curl_ssl_delsessionid(struct Curl_easy *data, void *ssl_sessionid);

```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_easy_config_complete`

```
 */
CURLcode Curl_ssl_easy_config_complete(struct Curl_easy *data);

```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_easy_config_init`

```
 */
void Curl_ssl_easy_config_init(struct Curl_easy *data);

```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_engines_list`

```
CURLcode Curl_ssl_set_engine_default(struct Curl_easy *data);
struct curl_slist *Curl_ssl_engines_list(struct Curl_easy *data);

```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_false_start`

```

bool Curl_ssl_false_start(struct Curl_easy *data);

```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_free_certinfo`

```

void Curl_ssl_free_certinfo(struct Curl_easy *data);
CURLcode Curl_ssl_init_certinfo(struct Curl_easy *data, int num);
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_get_internals`

```
 */
void *Curl_ssl_get_internals(struct Curl_easy *data, int sockindex,
                             CURLINFO info, int n);
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_init`

```
#ifdef USE_SSL
int Curl_ssl_init(void);
void Curl_ssl_cleanup(void);
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_init_certinfo`

```
void Curl_ssl_free_certinfo(struct Curl_easy *data);
CURLcode Curl_ssl_init_certinfo(struct Curl_easy *data, int num);
CURLcode Curl_ssl_push_certinfo...
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_initsessions`

```
/* init the SSL session ID cache */
CURLcode Curl_ssl_initsessions(struct Curl_easy *, size_t);
void Curl_ssl_version(char *buffer, size_t size);
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_kill_session`

```
 */
void Curl_ssl_kill_session(struct Curl_ssl_session *session);
/* delete a session from the cache
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_peer_cleanup`

```
 */
void Curl_ssl_peer_cleanup(struct ssl_peer *peer);

```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_peer_init`

```
 */
CURLcode Curl_ssl_peer_init(struct ssl_peer *peer,
                            struct Curl_cfilter *cf, int transport);
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_push_certinfo`

```
CURLcode Curl_ssl_init_certinfo(struct Curl_easy *data, int num);
CURLcode Curl_ssl_push_certinfo_len(struct Curl_easy *data, int certnum,
           ...
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_push_certinfo_len`

```
CURLcode Curl_ssl_init_certinfo(struct Curl_easy *data, int num);
CURLcode Curl_ssl_push_certinfo_len(struct Curl_easy *data, int certnum,
           ...
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_random`

```
/* get N random bytes into the buffer */
CURLcode Curl_ssl_random(struct Curl_easy *data, unsigned char *buffer,
                         size_t lengt...
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_session`

```
struct ssl_primary_config;
struct Curl_ssl_session;

```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_sessionid_lock`

```
 */
void Curl_ssl_sessionid_lock(struct Curl_easy *data);

```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_sessionid_unlock`

```
/* Unlock session cache mutex */
void Curl_ssl_sessionid_unlock(struct Curl_easy *data);

```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_set_engine`

```
void Curl_ssl_close_all(struct Curl_easy *data);
CURLcode Curl_ssl_set_engine(struct Curl_easy *data, const char *engine);
/* Sets engine as default f...
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_set_engine_default`

```
/* Sets engine as default for all SSL operations */
CURLcode Curl_ssl_set_engine_default(struct Curl_easy *data);
struct curl_slist *Curl_ssl_engines_...
```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_supports`

```
 */
bool Curl_ssl_supports(struct Curl_easy *data, unsigned int ssl_option);

```

[↑ Back to docs](vtls_h_docs.md)

### `Curl_ssl_version`

```
CURLcode Curl_ssl_initsessions(struct Curl_easy *, size_t);
void Curl_ssl_version(char *buffer, size_t size);

```

[↑ Back to docs](vtls_h_docs.md)

### `cache`

```

/* init the SSL session ID cache */
CURLcode Curl_ssl_initsessions(struct Curl_easy *, size_t);
```

[↑ Back to docs](vtls_h_docs.md)

### `caching`

```
/* tell the SSL stuff to close down all open information regarding
   connections (and thus session ID caching etc) */
void Curl_ssl_close_all(struct ...
```

[↑ Back to docs](vtls_h_docs.md)

### `call`

```
/**
 * Init SSL peer information for filter. Can be called repeatedly.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `called`

```
/**
 * Init SSL peer information for filter. Can be called repeatedly.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `calling`

```
/* Lock session cache mutex.
 * Call this before calling other Curl_ssl_*session* functions
 * Caller should unlock this mutex as soon as possible, as...
```

[↑ Back to docs](vtls_h_docs.md)

### `calls`

```

/* When SSL support is not present, just define away these function calls */
#define Curl_ssl_init() 1
```

[↑ Back to docs](vtls_h_docs.md)

### `candidate`

```
 * Return TRUE iff SSL configuration from `conn` is functionally the
 * same as the one on `candidate`.
 * @param proxy   match the proxy SSL config o...
```

[↑ Back to docs](vtls_h_docs.md)

### `certain`

```

/* Update certain connection SSL config flags after they have
 * been changed on the easy handle. Will work for `verifypeer`,
```

[↑ Back to docs](vtls_h_docs.md)

### `certnum`

```
CURLcode Curl_ssl_init_certinfo(struct Curl_easy *data, int num);
CURLcode Curl_ssl_push_certinfo_len(struct Curl_easy *data, int certnum,
           ...
```

[↑ Back to docs](vtls_h_docs.md)

### `cf_at`

```

CURLcode Curl_cf_ssl_insert_after(struct Curl_cfilter *cf_at,
                                  struct Curl_easy *data);
```

[↑ Back to docs](vtls_h_docs.md)

### `cfilter`

```
   backend */
struct Curl_cfilter;

```

[↑ Back to docs](vtls_h_docs.md)

### `chain`

```
 * Get the internal ssl instance (like OpenSSL's SSL*) from the filter
 * chain at `sockindex` of type specified by `info`.
 * For `n` == 0, the first...
```

[↑ Back to docs](vtls_h_docs.md)

### `changed`

```
/* Update certain connection SSL config flags after they have
 * been changed on the easy handle. Will work for `verifypeer`,
 * `verifyhost` and `ver...
```

[↑ Back to docs](vtls_h_docs.md)

### `char`

```

CURLsslset Curl_init_sslset_nolock(curl_sslbackend id, const char *name,
                                   const curl_ssl_backend ***avail);
```

[↑ Back to docs](vtls_h_docs.md)

### `ciphersuites`

```
#define SSLSUPP_HTTPS_PROXY  (1<<4) /* supports access via HTTPS proxies */
#define SSLSUPP_TLS13_CIPHERSUITES (1<<5) /* supports TLS 1.3 ciphersuites...
```

[↑ Back to docs](vtls_h_docs.md)

### `close`

```
void Curl_ssl_cleanup(void);
/* tell the SSL stuff to close down all open information regarding
   connections (and thus session ID caching etc) */
```

[↑ Back to docs](vtls_h_docs.md)

### `config`

```
struct connectdata;
struct ssl_config_data;
struct ssl_primary_config;
```

[↑ Back to docs](vtls_h_docs.md)

### `configs`

```
/**
 * Init SSL configs (main + proxy) for a new connection from the easy handle.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `configuration`

```
/**
 * Return TRUE iff SSL configuration from `conn` is functionally the
 * same as the one on `candidate`.
```

[↑ Back to docs](vtls_h_docs.md)

### `conn`

```

struct connectdata;
struct ssl_config_data;
```

[↑ Back to docs](vtls_h_docs.md)

### `connectdata`

```

struct connectdata;
struct ssl_config_data;
```

[↑ Back to docs](vtls_h_docs.md)

### `connection`

```
 * Init the `data->set.ssl` and `data->set.proxy_ssl` for
 * connection matching use.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `connections`

```
/* tell the SSL stuff to close down all open information regarding
   connections (and thus session ID caching etc) */
void Curl_ssl_close_all(struct ...
```

[↑ Back to docs](vtls_h_docs.md)

### `const`

```

CURLsslset Curl_init_sslset_nolock(curl_sslbackend id, const char *name,
                                   const curl_ssl_backend ***avail);
```

[↑ Back to docs](vtls_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vtls_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_h_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](vtls_h_docs.md)

### `curl_slist`

```
CURLcode Curl_ssl_set_engine_default(struct Curl_easy *data);
struct curl_slist *Curl_ssl_engines_list(struct Curl_easy *data);

```

[↑ Back to docs](vtls_h_docs.md)

### `curl_ssl_backend`

```
CURLsslset Curl_init_sslset_nolock(curl_sslbackend id, const char *name,
                                   const curl_ssl_backend ***avail);

```

[↑ Back to docs](vtls_h_docs.md)

### `curl_sslbackend`

```

CURLsslset Curl_init_sslset_nolock(curl_sslbackend id, const char *name,
                                   const curl_ssl_backend ***avail);
```

[↑ Back to docs](vtls_h_docs.md)

### `curlssl_session_free`

```
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
 * This will call engine-specific curlssl_session_free function, which must
 * take s...
```

[↑ Back to docs](vtls_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vtls_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vtls_h_docs.md)

### `data`

```

struct connectdata;
struct ssl_config_data;
```

[↑ Back to docs](vtls_h_docs.md)

### `declared`

```

/* Curl_multi SSL backend-specific data; declared differently by each SSL
   backend */
```

[↑ Back to docs](vtls_h_docs.md)

### `decrement`

```
 * take sessionid object ownership from sessionid cache
 * (e.g. decrement refcount).
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `default`

```
#define VTLS_INFOF_NO_ALPN                                      \
  "ALPN: server did not agree on a protocol. Uses default."
#define VTLS_INFOF_ALPN_...
```

[↑ Back to docs](vtls_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_VTLS_H
#define HEADER_CURL_VTLS_H
/***************************************************************************
```

[↑ Back to docs](vtls_h_docs.md)

### `defined`

```
 * True iff the underlying SSL implementation supports the option.
 * Option is one of the defined SSLSUPP_* values.
 * `data` maybe NULL for the feat...
```

[↑ Back to docs](vtls_h_docs.md)

### `delete`

```
void Curl_ssl_kill_session(struct Curl_ssl_session *session);
/* delete a session from the cache
 * Sessionid mutex must be locked (see Curl_ssl_sessi...
```

[↑ Back to docs](vtls_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vtls_h_docs.md)

### `did`

```
#define VTLS_INFOF_NO_ALPN                                      \
  "ALPN: server did not agree on a protocol. Uses default."
#define VTLS_INFOF_ALPN_...
```

[↑ Back to docs](vtls_h_docs.md)

### `differently`

```

/* Curl_multi SSL backend-specific data; declared differently by each SSL
   backend */
```

[↑ Back to docs](vtls_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vtls_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vtls_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vtls_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_h_docs.md)

### `down`

```
void Curl_ssl_cleanup(void);
/* tell the SSL stuff to close down all open information regarding
   connections (and thus session ID caching etc) */
```

[↑ Back to docs](vtls_h_docs.md)


## E

### `each`

```

/* Curl_multi SSL backend-specific data; declared differently by each SSL
   backend */
```

[↑ Back to docs](vtls_h_docs.md)

### `easy`

```
/**
 * Init ssl config for a new easy handle.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vtls_h_docs.md)

### `else`

```
 */
void Curl_ssl_delsessionid(struct Curl_easy *data, void *ssl_sessionid);

```

[↑ Back to docs](vtls_h_docs.md)

### `endif`

```
#define MAX_PINNED_PUBKEY_SIZE 1048576 /* 1MB */
#endif

```

[↑ Back to docs](vtls_h_docs.md)

### `engine`

```
void Curl_ssl_close_all(struct Curl_easy *data);
CURLcode Curl_ssl_set_engine(struct Curl_easy *data, const char *engine);
/* Sets engine as default f...
```

[↑ Back to docs](vtls_h_docs.md)

### `engines`

```
CURLcode Curl_ssl_set_engine_default(struct Curl_easy *data);
struct curl_slist *Curl_ssl_engines_list(struct Curl_easy *data);

```

[↑ Back to docs](vtls_h_docs.md)

### `entry`

```

/* Kill a single session ID entry in the cache
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
```

[↑ Back to docs](vtls_h_docs.md)

### `etc`

```
/* tell the SSL stuff to close down all open information regarding
   connections (and thus session ID caching etc) */
void Curl_ssl_close_all(struct ...
```

[↑ Back to docs](vtls_h_docs.md)

### `explicitly`

```
 * other SSL connection from making progress.
 * The purpose of explicitly locking SSL session cache data is to allow
 * individual SSL engines to man...
```

[↑ Back to docs](vtls_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vtls_h_docs.md)

### `extern`

```

extern struct Curl_cftype Curl_cft_ssl;
#ifndef CURL_DISABLE_PROXY
```

[↑ Back to docs](vtls_h_docs.md)


## F

### `FALSE`

```
#define Curl_ssl_random(x,y,z) ((void)x, CURLE_NOT_BUILT_IN)
#define Curl_ssl_cert_status_request() FALSE
#define Curl_ssl_false_start(a) FALSE
```

[↑ Back to docs](vtls_h_docs.md)

### `For`

```
 * chain at `sockindex` of type specified by `info`.
 * For `n` == 0, the first active (top down) instance is returned.
 * 1 gives the second active, ...
```

[↑ Back to docs](vtls_h_docs.md)

### `Free`

```
/**
 * Free allocated resources in SSL configs (main + proxy) for
 * the given connection.
```

[↑ Back to docs](vtls_h_docs.md)

### `Functions`

```

/* Functions to be used by SSL library adaptation functions */

```

[↑ Back to docs](vtls_h_docs.md)

### `features`

```
 * Option is one of the defined SSLSUPP_* values.
 * `data` maybe NULL for the features of the default implementation.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vtls_h_docs.md)

### `filter`

```
   backend */
struct Curl_cfilter;

```

[↑ Back to docs](vtls_h_docs.md)

### `first`

```
 * chain at `sockindex` of type specified by `info`.
 * For `n` == 0, the first active (top down) instance is returned.
 * 1 gives the second active, ...
```

[↑ Back to docs](vtls_h_docs.md)

### `fixed`

```
#ifndef CURL_SHA256_DIGEST_LENGTH
#define CURL_SHA256_DIGEST_LENGTH 32 /* fixed size */
#endif
```

[↑ Back to docs](vtls_h_docs.md)

### `flags`

```

/* Update certain connection SSL config flags after they have
 * been changed on the easy handle. Will work for `verifypeer`,
```

[↑ Back to docs](vtls_h_docs.md)

### `for`

```
/**
 * Init ssl config for a new easy handle.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `for_proxy`

```
 * `verifyhost` and `verifystatus`. */
void Curl_ssl_conn_config_update(struct Curl_easy *data, bool for_proxy);

```

[↑ Back to docs](vtls_h_docs.md)

### `from`

```
/**
 * Init SSL configs (main + proxy) for a new connection from the easy handle.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `function`

```
/**
 * Return TRUE iff SSL configuration from `conn` is functionally the
 * same as the one on `candidate`.
```

[↑ Back to docs](vtls_h_docs.md)

### `functionally`

```
/**
 * Return TRUE iff SSL configuration from `conn` is functionally the
 * same as the one on `candidate`.
```

[↑ Back to docs](vtls_h_docs.md)

### `functions`

```

/* Functions to be used by SSL library adaptation functions */

```

[↑ Back to docs](vtls_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](vtls_h_docs.md)


## G

### `Get`

```
/**
 * Get the internal ssl instance (like OpenSSL's SSL*) from the filter
 * chain at `sockindex` of type specified by `info`.
```

[↑ Back to docs](vtls_h_docs.md)

### `get`

```

/* get N random bytes into the buffer */
CURLcode Curl_ssl_random(struct Curl_easy *data, unsigned char *buffer,
```

[↑ Back to docs](vtls_h_docs.md)

### `given`

```
 * Free allocated resources in SSL configs (main + proxy) for
 * the given connection.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `gives`

```
 * For `n` == 0, the first active (top down) instance is returned.
 * 1 gives the second active, etc.
 * NULL is returned when no active SSL filter is...
```

[↑ Back to docs](vtls_h_docs.md)


## H

### `HEADER_CURL_VTLS_H`

```
#ifndef HEADER_CURL_VTLS_H
#define HEADER_CURL_VTLS_H
```

[↑ Back to docs](vtls_h_docs.md)

### `HTTPS`

```
#define SSLSUPP_SSL_CTX      (1<<3) /* supports CURLOPT_SSL_CTX */
#define SSLSUPP_HTTPS_PROXY  (1<<4) /* supports access via HTTPS proxies */
#define...
```

[↑ Back to docs](vtls_h_docs.md)

### `handle`

```
/**
 * Init ssl config for a new easy handle.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `handling`

```

/* Certificate information list handling. */

```

[↑ Back to docs](vtls_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vtls_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vtls_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vtls_h_docs.md)

### `Init`

```
/**
 * Init ssl config for a new easy handle.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `ifdef`

```

#ifdef USE_SSL
int Curl_ssl_init(void);
```

[↑ Back to docs](vtls_h_docs.md)

### `iff`

```

/* Curl_multi SSL backend-specific data; declared differently by each SSL
   backend */
```

[↑ Back to docs](vtls_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_VTLS_H
#define HEADER_CURL_VTLS_H
```

[↑ Back to docs](vtls_h_docs.md)

### `implementation`

```
/**
 * True iff the underlying SSL implementation supports the option.
 * Option is one of the defined SSLSUPP_* values.
```

[↑ Back to docs](vtls_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vtls_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](vtls_h_docs.md)

### `individual`

```
 * The purpose of explicitly locking SSL session cache data is to allow
 * individual SSL engines to manage session lifetime in their specific way.
 *...
```

[↑ Back to docs](vtls_h_docs.md)

### `info`

```
/**
 * Init SSL peer information for filter. Can be called repeatedly.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `information`

```
/**
 * Init SSL peer information for filter. Can be called repeatedly.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `init`

```

CURLsslset Curl_init_sslset_nolock(curl_sslbackend id, const char *name,
                                   const curl_ssl_backend ***avail);
```

[↑ Back to docs](vtls_h_docs.md)

### `instance`

```
/**
 * Get the internal ssl instance (like OpenSSL's SSL*) from the filter
 * chain at `sockindex` of type specified by `info`.
```

[↑ Back to docs](vtls_h_docs.md)

### `int`

```
CURLcode Curl_ssl_peer_init(struct ssl_peer *peer,
                            struct Curl_cfilter *cf, int transport);
/**
```

[↑ Back to docs](vtls_h_docs.md)

### `internal`

```
/**
 * Get the internal ssl instance (like OpenSSL's SSL*) from the filter
 * chain at `sockindex` of type specified by `info`.
```

[↑ Back to docs](vtls_h_docs.md)

### `into`

```

/* get N random bytes into the buffer */
CURLcode Curl_ssl_random(struct Curl_easy *data, unsigned char *buffer,
```

[↑ Back to docs](vtls_h_docs.md)

### `its`

```
/* init the SSL session ID cache */
CURLcode Curl_ssl_initsessions(struct Curl_easy *, size_t);
void Curl_ssl_version(char *buffer, size_t size);
```

[↑ Back to docs](vtls_h_docs.md)


## J

### `just`

```

/* When SSL support is not present, just define away these function calls */
#define Curl_ssl_init() 1
```

[↑ Back to docs](vtls_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vtls_h_docs.md)

### `Kill`

```

/* Kill a single session ID entry in the cache
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
```

[↑ Back to docs](vtls_h_docs.md)

### `key`

```
                         size_t length);
/* Check pinned public key. */
CURLcode Curl_pin_peer_pubkey(struct Curl_easy *data,
```

[↑ Back to docs](vtls_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vtls_h_docs.md)

### `Lock`

```

/* Lock session cache mutex.
 * Call this before calling other Curl_ssl_*session* functions
```

[↑ Back to docs](vtls_h_docs.md)

### `label`

```
CURLcode Curl_ssl_push_certinfo_len(struct Curl_easy *data, int certnum,
                                    const char *label, const char *value,
   ...
```

[↑ Back to docs](vtls_h_docs.md)

### `length`

```
CURLcode Curl_ssl_random(struct Curl_easy *data, unsigned char *buffer,
                         size_t length);
/* Check pinned public key. */
```

[↑ Back to docs](vtls_h_docs.md)

### `library`

```

/* Functions to be used by SSL library adaptation functions */

```

[↑ Back to docs](vtls_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vtls_h_docs.md)

### `lifetime`

```
 * The purpose of explicitly locking SSL session cache data is to allow
 * individual SSL engines to manage session lifetime in their specific way.
 *...
```

[↑ Back to docs](vtls_h_docs.md)

### `like`

```
/**
 * Get the internal ssl instance (like OpenSSL's SSL*) from the filter
 * chain at `sockindex` of type specified by `info`.
```

[↑ Back to docs](vtls_h_docs.md)

### `list`

```
CURLcode Curl_ssl_set_engine_default(struct Curl_easy *data);
struct curl_slist *Curl_ssl_engines_list(struct Curl_easy *data);

```

[↑ Back to docs](vtls_h_docs.md)

### `locked`

```
/* Kill a single session ID entry in the cache
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
 * This will call engine-specific curl...
```

[↑ Back to docs](vtls_h_docs.md)

### `locking`

```
 * other SSL connection from making progress.
 * The purpose of explicitly locking SSL session cache data is to allow
 * individual SSL engines to man...
```

[↑ Back to docs](vtls_h_docs.md)


## M

### `MAX_PINNED_PUBKEY_SIZE`

```

#ifndef MAX_PINNED_PUBKEY_SIZE
#define MAX_PINNED_PUBKEY_SIZE 1048576 /* 1MB */
```

[↑ Back to docs](vtls_h_docs.md)

### `main`

```
/**
 * Init SSL configs (main + proxy) for a new connection from the easy handle.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `making`

```
 * Caller should unlock this mutex as soon as possible, as it may block
 * other SSL connection from making progress.
 * The purpose of explicitly loc...
```

[↑ Back to docs](vtls_h_docs.md)

### `manage`

```
 * The purpose of explicitly locking SSL session cache data is to allow
 * individual SSL engines to manage session lifetime in their specific way.
 *...
```

[↑ Back to docs](vtls_h_docs.md)

### `match`

```
 * Init the `data->set.ssl` and `data->set.proxy_ssl` for
 * connection matching use.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `matching`

```
 * Init the `data->set.ssl` and `data->set.proxy_ssl` for
 * connection matching use.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vtls_h_docs.md)

### `maybe`

```
 * Option is one of the defined SSLSUPP_* values.
 * `data` maybe NULL for the features of the default implementation.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vtls_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vtls_h_docs.md)

### `must`

```
/* Kill a single session ID entry in the cache
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
 * This will call engine-specific curl...
```

[↑ Back to docs](vtls_h_docs.md)

### `mutex`

```

/* Lock session cache mutex.
 * Call this before calling other Curl_ssl_*session* functions
```

[↑ Back to docs](vtls_h_docs.md)


## N

### `NULL`

```
 * Option is one of the defined SSLSUPP_* values.
 * `data` maybe NULL for the features of the default implementation.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `name`

```

CURLsslset Curl_init_sslset_nolock(curl_sslbackend id, const char *name,
                                   const curl_ssl_backend ***avail);
```

[↑ Back to docs](vtls_h_docs.md)

### `new`

```
/**
 * Init ssl config for a new easy handle.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `not`

```
#define VTLS_INFOF_NO_ALPN                                      \
  "ALPN: server did not agree on a protocol. Uses default."
#define VTLS_INFOF_ALPN_...
```

[↑ Back to docs](vtls_h_docs.md)

### `num`

```
void Curl_ssl_free_certinfo(struct Curl_easy *data);
CURLcode Curl_ssl_init_certinfo(struct Curl_easy *data, int num);
CURLcode Curl_ssl_push_certinfo...
```

[↑ Back to docs](vtls_h_docs.md)


## O

### `OpenSSL`

```
/**
 * Get the internal ssl instance (like OpenSSL's SSL*) from the filter
 * chain at `sockindex` of type specified by `info`.
```

[↑ Back to docs](vtls_h_docs.md)

### `Option`

```
 * True iff the underlying SSL implementation supports the option.
 * Option is one of the defined SSLSUPP_* values.
 * `data` maybe NULL for the feat...
```

[↑ Back to docs](vtls_h_docs.md)

### `object`

```
 * This will call engine-specific curlssl_session_free function, which must
 * take sessionid object ownership from sessionid cache
 * (e.g. decrement...
```

[↑ Back to docs](vtls_h_docs.md)

### `offers`

```
#define VTLS_INFOF_ALPN_OFFER_1STR              \
  "ALPN: curl offers %s"
#define VTLS_INFOF_ALPN_ACCEPTED_1STR           \
```

[↑ Back to docs](vtls_h_docs.md)

### `one`

```
 * Return TRUE iff SSL configuration from `conn` is functionally the
 * same as the one on `candidate`.
 * @param proxy   match the proxy SSL config o...
```

[↑ Back to docs](vtls_h_docs.md)

### `open`

```
void Curl_ssl_cleanup(void);
/* tell the SSL stuff to close down all open information regarding
   connections (and thus session ID caching etc) */
```

[↑ Back to docs](vtls_h_docs.md)

### `operations`

```
CURLcode Curl_ssl_set_engine(struct Curl_easy *data, const char *engine);
/* Sets engine as default for all SSL operations */
CURLcode Curl_ssl_set_en...
```

[↑ Back to docs](vtls_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vtls_h_docs.md)

### `option`

```
/**
 * True iff the underlying SSL implementation supports the option.
 * Option is one of the defined SSLSUPP_* values.
```

[↑ Back to docs](vtls_h_docs.md)

### `other`

```
/* Lock session cache mutex.
 * Call this before calling other Curl_ssl_*session* functions
 * Caller should unlock this mutex as soon as possible, as...
```

[↑ Back to docs](vtls_h_docs.md)

### `ownership`

```
 * This will call engine-specific curlssl_session_free function, which must
 * take sessionid object ownership from sessionid cache
 * (e.g. decrement...
```

[↑ Back to docs](vtls_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](vtls_h_docs.md)

### `param`

```
 * same as the one on `candidate`.
 * @param proxy   match the proxy SSL config or the main one
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vtls_h_docs.md)

### `peer`

```
/* Update certain connection SSL config flags after they have
 * been changed on the easy handle. Will work for `verifypeer`,
 * `verifyhost` and `ver...
```

[↑ Back to docs](vtls_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vtls_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vtls_h_docs.md)

### `pinned`

```
                         size_t length);
/* Check pinned public key. */
CURLcode Curl_pin_peer_pubkey(struct Curl_easy *data,
```

[↑ Back to docs](vtls_h_docs.md)

### `pinnedpubkey`

```
CURLcode Curl_pin_peer_pubkey(struct Curl_easy *data,
                              const char *pinnedpubkey,
                              const unsi...
```

[↑ Back to docs](vtls_h_docs.md)

### `possible`

```
 * Call this before calling other Curl_ssl_*session* functions
 * Caller should unlock this mutex as soon as possible, as it may block
 * other SSL co...
```

[↑ Back to docs](vtls_h_docs.md)

### `present`

```
 * 1 gives the second active, etc.
 * NULL is returned when no active SSL filter is present.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `primary`

```
struct ssl_config_data;
struct ssl_primary_config;
struct Curl_ssl_session;
```

[↑ Back to docs](vtls_h_docs.md)

### `progress`

```
 * Caller should unlock this mutex as soon as possible, as it may block
 * other SSL connection from making progress.
 * The purpose of explicitly loc...
```

[↑ Back to docs](vtls_h_docs.md)

### `protocol`

```
#define VTLS_INFOF_NO_ALPN                                      \
  "ALPN: server did not agree on a protocol. Uses default."
#define VTLS_INFOF_ALPN_...
```

[↑ Back to docs](vtls_h_docs.md)

### `proxies`

```
#define SSLSUPP_SSL_CTX      (1<<3) /* supports CURLOPT_SSL_CTX */
#define SSLSUPP_HTTPS_PROXY  (1<<4) /* supports access via HTTPS proxies */
#define...
```

[↑ Back to docs](vtls_h_docs.md)

### `proxy`

```
/**
 * Init the `data->set.ssl` and `data->set.proxy_ssl` for
 * connection matching use.
```

[↑ Back to docs](vtls_h_docs.md)

### `proxy_ssl`

```
/**
 * Init the `data->set.ssl` and `data->set.proxy_ssl` for
 * connection matching use.
```

[↑ Back to docs](vtls_h_docs.md)

### `pubkey`

```
/* Check pinned public key. */
CURLcode Curl_pin_peer_pubkey(struct Curl_easy *data,
                              const char *pinnedpubkey,
```

[↑ Back to docs](vtls_h_docs.md)

### `pubkeylen`

```
                              const char *pinnedpubkey,
                              const unsigned char *pubkey, size_t pubkeylen);

```

[↑ Back to docs](vtls_h_docs.md)

### `public`

```
                         size_t length);
/* Check pinned public key. */
CURLcode Curl_pin_peer_pubkey(struct Curl_easy *data,
```

[↑ Back to docs](vtls_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vtls_h_docs.md)

### `purpose`

```
 * other SSL connection from making progress.
 * The purpose of explicitly locking SSL session cache data is to allow
 * individual SSL engines to man...
```

[↑ Back to docs](vtls_h_docs.md)


## R

### `Return`

```
/**
 * Return TRUE iff SSL configuration from `conn` is functionally the
 * same as the one on `candidate`.
```

[↑ Back to docs](vtls_h_docs.md)

### `random`

```

/* get N random bytes into the buffer */
CURLcode Curl_ssl_random(struct Curl_easy *data, unsigned char *buffer,
```

[↑ Back to docs](vtls_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vtls_h_docs.md)

### `refcount`

```
 * take sessionid object ownership from sessionid cache
 * (e.g. decrement refcount).
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `regarding`

```
void Curl_ssl_cleanup(void);
/* tell the SSL stuff to close down all open information regarding
   connections (and thus session ID caching etc) */
```

[↑ Back to docs](vtls_h_docs.md)

### `relevant`

```
/**
 * Get the ssl_config_data in `data` that is relevant for cfilter `cf`.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `repeatedly`

```
/**
 * Init SSL peer information for filter. Can be called repeatedly.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `reset`

```
/**
 * Free all allocated data and reset peer information.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `resources`

```
/**
 * Free allocated resources in SSL configs (main + proxy) for
 * the given connection.
```

[↑ Back to docs](vtls_h_docs.md)

### `returned`

```
 * chain at `sockindex` of type specified by `info`.
 * For `n` == 0, the first active (top down) instance is returned.
 * 1 gives the second active, ...
```

[↑ Back to docs](vtls_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vtls_h_docs.md)

### `SSL`

```

#define SSLSUPP_CA_PATH      (1<<0) /* supports CAPATH */
#define SSLSUPP_CERTINFO     (1<<1) /* supports CURLOPT_CERTINFO */
```

[↑ Back to docs](vtls_h_docs.md)

### `SSLSUPP_`

```

#define SSLSUPP_CA_PATH      (1<<0) /* supports CAPATH */
#define SSLSUPP_CERTINFO     (1<<1) /* supports CURLOPT_CERTINFO */
```

[↑ Back to docs](vtls_h_docs.md)

### `SSLSUPP_CAINFO_BLOB`

```
#define SSLSUPP_TLS13_CIPHERSUITES (1<<5) /* supports TLS 1.3 ciphersuites */
#define SSLSUPP_CAINFO_BLOB  (1<<6)
#define SSLSUPP_ECH          (1<<7)
```

[↑ Back to docs](vtls_h_docs.md)

### `SSLSUPP_CA_CACHE`

```
#define SSLSUPP_ECH          (1<<7)
#define SSLSUPP_CA_CACHE     (1<<8)

```

[↑ Back to docs](vtls_h_docs.md)

### `SSLSUPP_CA_PATH`

```

#define SSLSUPP_CA_PATH      (1<<0) /* supports CAPATH */
#define SSLSUPP_CERTINFO     (1<<1) /* supports CURLOPT_CERTINFO */
```

[↑ Back to docs](vtls_h_docs.md)

### `SSLSUPP_CERTINFO`

```
#define SSLSUPP_CA_PATH      (1<<0) /* supports CAPATH */
#define SSLSUPP_CERTINFO     (1<<1) /* supports CURLOPT_CERTINFO */
#define SSLSUPP_PINNEDPU...
```

[↑ Back to docs](vtls_h_docs.md)

### `SSLSUPP_ECH`

```
#define SSLSUPP_CAINFO_BLOB  (1<<6)
#define SSLSUPP_ECH          (1<<7)
#define SSLSUPP_CA_CACHE     (1<<8)
```

[↑ Back to docs](vtls_h_docs.md)

### `SSLSUPP_HTTPS_PROXY`

```
#define SSLSUPP_SSL_CTX      (1<<3) /* supports CURLOPT_SSL_CTX */
#define SSLSUPP_HTTPS_PROXY  (1<<4) /* supports access via HTTPS proxies */
#define...
```

[↑ Back to docs](vtls_h_docs.md)

### `SSLSUPP_PINNEDPUBKEY`

```
#define SSLSUPP_CERTINFO     (1<<1) /* supports CURLOPT_CERTINFO */
#define SSLSUPP_PINNEDPUBKEY (1<<2) /* supports CURLOPT_PINNEDPUBLICKEY */
#define...
```

[↑ Back to docs](vtls_h_docs.md)

### `SSLSUPP_SSL_CTX`

```
#define SSLSUPP_PINNEDPUBKEY (1<<2) /* supports CURLOPT_PINNEDPUBLICKEY */
#define SSLSUPP_SSL_CTX      (1<<3) /* supports CURLOPT_SSL_CTX */
#define ...
```

[↑ Back to docs](vtls_h_docs.md)

### `SSLSUPP_TLS13_CIPHERSUITES`

```
#define SSLSUPP_HTTPS_PROXY  (1<<4) /* supports access via HTTPS proxies */
#define SSLSUPP_TLS13_CIPHERSUITES (1<<5) /* supports TLS 1.3 ciphersuites...
```

[↑ Back to docs](vtls_h_docs.md)

### `SSL_SHUTDOWN_TIMEOUT`

```

#define SSL_SHUTDOWN_TIMEOUT 10000 /* ms */

```

[↑ Back to docs](vtls_h_docs.md)

### `Sessionid`

```
/* Kill a single session ID entry in the cache
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
 * This will call engine-specific curl...
```

[↑ Back to docs](vtls_h_docs.md)

### `Sets`

```
CURLcode Curl_ssl_set_engine(struct Curl_easy *data, const char *engine);
/* Sets engine as default for all SSL operations */
CURLcode Curl_ssl_set_en...
```

[↑ Back to docs](vtls_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vtls_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vtls_h_docs.md)

### `same`

```
 * Return TRUE iff SSL configuration from `conn` is functionally the
 * same as the one on `candidate`.
 * @param proxy   match the proxy SSL config o...
```

[↑ Back to docs](vtls_h_docs.md)

### `second`

```
 * For `n` == 0, the first active (top down) instance is returned.
 * 1 gives the second active, etc.
 * NULL is returned when no active SSL filter is...
```

[↑ Back to docs](vtls_h_docs.md)

### `see`

```
/* Kill a single session ID entry in the cache
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
 * This will call engine-specific curl...
```

[↑ Back to docs](vtls_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vtls_h_docs.md)

### `send_shutdown`

```
CURLcode Curl_ssl_cfilter_remove(struct Curl_easy *data,
                                 int sockindex, bool send_shutdown);

```

[↑ Back to docs](vtls_h_docs.md)

### `server`

```

#define ALPN_ACCEPTED "ALPN: server accepted "

```

[↑ Back to docs](vtls_h_docs.md)

### `session`

```
struct ssl_primary_config;
struct Curl_ssl_session;

```

[↑ Back to docs](vtls_h_docs.md)

### `sessionid`

```
 */
void Curl_ssl_sessionid_lock(struct Curl_easy *data);

```

[↑ Back to docs](vtls_h_docs.md)

### `set`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](vtls_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vtls_h_docs.md)

### `single`

```

/* Kill a single session ID entry in the cache
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
```

[↑ Back to docs](vtls_h_docs.md)

### `size`

```
#ifndef CURL_SHA256_DIGEST_LENGTH
#define CURL_SHA256_DIGEST_LENGTH 32 /* fixed size */
#endif
```

[↑ Back to docs](vtls_h_docs.md)

### `size_t`

```
/* init the SSL session ID cache */
CURLcode Curl_ssl_initsessions(struct Curl_easy *, size_t);
void Curl_ssl_version(char *buffer, size_t size);
```

[↑ Back to docs](vtls_h_docs.md)

### `sockindex`

```
                              struct connectdata *conn,
                              int sockindex);

```

[↑ Back to docs](vtls_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vtls_h_docs.md)

### `soon`

```
 * Call this before calling other Curl_ssl_*session* functions
 * Caller should unlock this mutex as soon as possible, as it may block
 * other SSL co...
```

[↑ Back to docs](vtls_h_docs.md)

### `specific`

```

/* Curl_multi SSL backend-specific data; declared differently by each SSL
   backend */
```

[↑ Back to docs](vtls_h_docs.md)

### `specified`

```
 * Get the internal ssl instance (like OpenSSL's SSL*) from the filter
 * chain at `sockindex` of type specified by `info`.
 * For `n` == 0, the first...
```

[↑ Back to docs](vtls_h_docs.md)

### `ssl`

```
struct connectdata;
struct ssl_config_data;
struct ssl_primary_config;
```

[↑ Back to docs](vtls_h_docs.md)

### `ssl_config_data`

```
struct connectdata;
struct ssl_config_data;
struct ssl_primary_config;
```

[↑ Back to docs](vtls_h_docs.md)

### `ssl_option`

```
 */
bool Curl_ssl_supports(struct Curl_easy *data, unsigned int ssl_option);

```

[↑ Back to docs](vtls_h_docs.md)

### `ssl_peer`

```
 */
CURLcode Curl_ssl_peer_init(struct ssl_peer *peer,
                            struct Curl_cfilter *cf, int transport);
```

[↑ Back to docs](vtls_h_docs.md)

### `ssl_primary_config`

```
struct ssl_config_data;
struct ssl_primary_config;
struct Curl_ssl_session;
```

[↑ Back to docs](vtls_h_docs.md)

### `ssl_sessionid`

```
 */
void Curl_ssl_sessionid_lock(struct Curl_easy *data);

```

[↑ Back to docs](vtls_h_docs.md)

### `struct`

```

struct connectdata;
struct ssl_config_data;
```

[↑ Back to docs](vtls_h_docs.md)

### `stuff`

```
void Curl_ssl_cleanup(void);
/* tell the SSL stuff to close down all open information regarding
   connections (and thus session ID caching etc) */
```

[↑ Back to docs](vtls_h_docs.md)

### `support`

```

#define SSLSUPP_CA_PATH      (1<<0) /* supports CAPATH */
#define SSLSUPP_CERTINFO     (1<<1) /* supports CURLOPT_CERTINFO */
```

[↑ Back to docs](vtls_h_docs.md)

### `supports`

```

#define SSLSUPP_CA_PATH      (1<<0) /* supports CAPATH */
#define SSLSUPP_CERTINFO     (1<<1) /* supports CURLOPT_CERTINFO */
```

[↑ Back to docs](vtls_h_docs.md)


## T

### `TLS`

```
#ifndef HEADER_CURL_VTLS_H
#define HEADER_CURL_VTLS_H
```

[↑ Back to docs](vtls_h_docs.md)

### `TRUE`

```
/**
 * Return TRUE iff SSL configuration from `conn` is functionally the
 * same as the one on `candidate`.
```

[↑ Back to docs](vtls_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vtls_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vtls_h_docs.md)

### `True`

```
/**
 * True iff the underlying SSL implementation supports the option.
 * Option is one of the defined SSLSUPP_* values.
```

[↑ Back to docs](vtls_h_docs.md)

### `take`

```
 * This will call engine-specific curlssl_session_free function, which must
 * take sessionid object ownership from sessionid cache
 * (e.g. decrement...
```

[↑ Back to docs](vtls_h_docs.md)

### `tell`

```
void Curl_ssl_cleanup(void);
/* tell the SSL stuff to close down all open information regarding
   connections (and thus session ID caching etc) */
```

[↑ Back to docs](vtls_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vtls_h_docs.md)

### `that`

```
/**
 * Get the ssl_config_data in `data` that is relevant for cfilter `cf`.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vtls_h_docs.md)

### `their`

```
 * The purpose of explicitly locking SSL session cache data is to allow
 * individual SSL engines to manage session lifetime in their specific way.
 *...
```

[↑ Back to docs](vtls_h_docs.md)

### `these`

```

/* When SSL support is not present, just define away these function calls */
#define Curl_ssl_init() 1
```

[↑ Back to docs](vtls_h_docs.md)

### `they`

```

/* Update certain connection SSL config flags after they have
 * been changed on the easy handle. Will work for `verifypeer`,
```

[↑ Back to docs](vtls_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vtls_h_docs.md)

### `thus`

```
/* tell the SSL stuff to close down all open information regarding
   connections (and thus session ID caching etc) */
void Curl_ssl_close_all(struct ...
```

[↑ Back to docs](vtls_h_docs.md)

### `top`

```
 * chain at `sockindex` of type specified by `info`.
 * For `n` == 0, the first active (top down) instance is returned.
 * 1 gives the second active, ...
```

[↑ Back to docs](vtls_h_docs.md)

### `transport`

```
CURLcode Curl_ssl_peer_init(struct ssl_peer *peer,
                            struct Curl_cfilter *cf, int transport);
/**
```

[↑ Back to docs](vtls_h_docs.md)

### `type`

```
 * Get the internal ssl instance (like OpenSSL's SSL*) from the filter
 * chain at `sockindex` of type specified by `info`.
 * For `n` == 0, the first...
```

[↑ Back to docs](vtls_h_docs.md)


## U

### `USE_SSL`

```

#ifdef USE_SSL
int Curl_ssl_init(void);
```

[↑ Back to docs](vtls_h_docs.md)

### `Unlock`

```

/* Unlock session cache mutex */
void Curl_ssl_sessionid_unlock(struct Curl_easy *data);
```

[↑ Back to docs](vtls_h_docs.md)

### `Update`

```

/* Update certain connection SSL config flags after they have
 * been changed on the easy handle. Will work for `verifypeer`,
```

[↑ Back to docs](vtls_h_docs.md)

### `Uses`

```
#define VTLS_INFOF_NO_ALPN                                      \
  "ALPN: server did not agree on a protocol. Uses default."
#define VTLS_INFOF_ALPN_...
```

[↑ Back to docs](vtls_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](vtls_h_docs.md)

### `underlying`

```
/**
 * True iff the underlying SSL implementation supports the option.
 * Option is one of the defined SSLSUPP_* values.
```

[↑ Back to docs](vtls_h_docs.md)

### `unlock`

```
 * Call this before calling other Curl_ssl_*session* functions
 * Caller should unlock this mutex as soon as possible, as it may block
 * other SSL co...
```

[↑ Back to docs](vtls_h_docs.md)

### `unsigned`

```
/* get N random bytes into the buffer */
CURLcode Curl_ssl_random(struct Curl_easy *data, unsigned char *buffer,
                         size_t lengt...
```

[↑ Back to docs](vtls_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vtls_h_docs.md)

### `used`

```

/* Functions to be used by SSL library adaptation functions */

```

[↑ Back to docs](vtls_h_docs.md)


## V

### `VTLS_INFOF_ALPN_ACCEPTED_1STR`

```
  "ALPN: curl offers %s"
#define VTLS_INFOF_ALPN_ACCEPTED_1STR           \
  ALPN_ACCEPTED "%s"
```

[↑ Back to docs](vtls_h_docs.md)

### `VTLS_INFOF_ALPN_ACCEPTED_LEN_1STR`

```
  ALPN_ACCEPTED "%s"
#define VTLS_INFOF_ALPN_ACCEPTED_LEN_1STR       \
  ALPN_ACCEPTED "%.*s"
```

[↑ Back to docs](vtls_h_docs.md)

### `VTLS_INFOF_ALPN_OFFER_1STR`

```
  "ALPN: server did not agree on a protocol. Uses default."
#define VTLS_INFOF_ALPN_OFFER_1STR              \
  "ALPN: curl offers %s"
```

[↑ Back to docs](vtls_h_docs.md)

### `VTLS_INFOF_NO_ALPN`

```

#define VTLS_INFOF_NO_ALPN                                      \
  "ALPN: server did not agree on a protocol. Uses default."
```

[↑ Back to docs](vtls_h_docs.md)

### `value`

```
CURLcode Curl_ssl_push_certinfo_len(struct Curl_easy *data, int certnum,
                                    const char *label, const char *value,
   ...
```

[↑ Back to docs](vtls_h_docs.md)

### `valuelen`

```
                                    const char *label, const char *value,
                                    size_t valuelen);
CURLcode Curl_ssl_push...
```

[↑ Back to docs](vtls_h_docs.md)

### `values`

```
 * True iff the underlying SSL implementation supports the option.
 * Option is one of the defined SSLSUPP_* values.
 * `data` maybe NULL for the feat...
```

[↑ Back to docs](vtls_h_docs.md)

### `verifyhost`

```
 * been changed on the easy handle. Will work for `verifypeer`,
 * `verifyhost` and `verifystatus`. */
void Curl_ssl_conn_config_update(struct Curl_ea...
```

[↑ Back to docs](vtls_h_docs.md)

### `verifypeer`

```
/* Update certain connection SSL config flags after they have
 * been changed on the easy handle. Will work for `verifypeer`,
 * `verifyhost` and `ver...
```

[↑ Back to docs](vtls_h_docs.md)

### `verifystatus`

```
 * been changed on the easy handle. Will work for `verifypeer`,
 * `verifyhost` and `verifystatus`. */
void Curl_ssl_conn_config_update(struct Curl_ea...
```

[↑ Back to docs](vtls_h_docs.md)

### `via`

```
#define SSLSUPP_SSL_CTX      (1<<3) /* supports CURLOPT_SSL_CTX */
#define SSLSUPP_HTTPS_PROXY  (1<<4) /* supports access via HTTPS proxies */
#define...
```

[↑ Back to docs](vtls_h_docs.md)

### `void`

```

curl_sslbackend Curl_ssl_backend(void);

```

[↑ Back to docs](vtls_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vtls_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vtls_h_docs.md)

### `When`

```

/* When SSL support is not present, just define away these function calls */
#define Curl_ssl_init() 1
```

[↑ Back to docs](vtls_h_docs.md)

### `Will`

```
/* Update certain connection SSL config flags after they have
 * been changed on the easy handle. Will work for `verifypeer`,
 * `verifyhost` and `ver...
```

[↑ Back to docs](vtls_h_docs.md)

### `way`

```
 * The purpose of explicitly locking SSL session cache data is to allow
 * individual SSL engines to manage session lifetime in their specific way.
 *...
```

[↑ Back to docs](vtls_h_docs.md)

### `when`

```
 * 1 gives the second active, etc.
 * NULL is returned when no active SSL filter is present.
 */
```

[↑ Back to docs](vtls_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vtls_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vtls_h_docs.md)

### `will`

```
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
 * This will call engine-specific curlssl_session_free function, which must
 * take s...
```

[↑ Back to docs](vtls_h_docs.md)

### `work`

```
/* Update certain connection SSL config flags after they have
 * been changed on the easy handle. Will work for `verifypeer`,
 * `verifyhost` and `ver...
```

[↑ Back to docs](vtls_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vtls_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vtls_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
