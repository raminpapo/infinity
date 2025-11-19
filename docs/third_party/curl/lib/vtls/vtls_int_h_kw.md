# Keywords Index: vtls_int.h

**Source:** `third_party/curl/lib/vtls/vtls_int.h`
**Total Keywords:** 351

---


## A

### `ALPN`

```
/* see https://www.iana.org/assignments/tls-extensiontype-values/ */
#define ALPN_HTTP_1_1_LENGTH 8
#define ALPN_HTTP_1_1 "http/1.1"
```

[↑ Back to docs](vtls_int_h_docs.md)

### `ALPN_ENTRIES_MAX`

```
#define ALPN_NAME_MAX     10
#define ALPN_ENTRIES_MAX  3
#define ALPN_PROTO_BUF_MAX   (ALPN_ENTRIES_MAX * (ALPN_NAME_MAX + 1))
```

[↑ Back to docs](vtls_int_h_docs.md)

### `ALPN_H2`

```
#define ALPN_HTTP_1_1 "http/1.1"
#define ALPN_H2_LENGTH 2
#define ALPN_H2 "h2"
```

[↑ Back to docs](vtls_int_h_docs.md)

### `ALPN_H2_LENGTH`

```
#define ALPN_HTTP_1_1 "http/1.1"
#define ALPN_H2_LENGTH 2
#define ALPN_H2 "h2"
```

[↑ Back to docs](vtls_int_h_docs.md)

### `ALPN_H3`

```
#define ALPN_H2 "h2"
#define ALPN_H3_LENGTH 2
#define ALPN_H3 "h3"
```

[↑ Back to docs](vtls_int_h_docs.md)

### `ALPN_H3_LENGTH`

```
#define ALPN_H2 "h2"
#define ALPN_H3_LENGTH 2
#define ALPN_H3 "h3"
```

[↑ Back to docs](vtls_int_h_docs.md)

### `ALPN_HTTP_1_1`

```
/* see https://www.iana.org/assignments/tls-extensiontype-values/ */
#define ALPN_HTTP_1_1_LENGTH 8
#define ALPN_HTTP_1_1 "http/1.1"
```

[↑ Back to docs](vtls_int_h_docs.md)

### `ALPN_HTTP_1_1_LENGTH`

```
/* see https://www.iana.org/assignments/tls-extensiontype-values/ */
#define ALPN_HTTP_1_1_LENGTH 8
#define ALPN_HTTP_1_1 "http/1.1"
```

[↑ Back to docs](vtls_int_h_docs.md)

### `ALPN_NAME_MAX`

```
 * ALPN strings from the "outside". */
#define ALPN_NAME_MAX     10
#define ALPN_ENTRIES_MAX  3
```

[↑ Back to docs](vtls_int_h_docs.md)

### `ALPN_PROTO_BUF_MAX`

```
#define ALPN_ENTRIES_MAX  3
#define ALPN_PROTO_BUF_MAX   (ALPN_ENTRIES_MAX * (ALPN_NAME_MAX + 1))

```

[↑ Back to docs](vtls_int_h_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vtls_int_h_docs.md)

### `above`

```
  curl_ssl_backend info;
  unsigned int supports; /* bitfield, see above */
  size_t sizeof_ssl_backend_data;
```

[↑ Back to docs](vtls_int_h_docs.md)

### `accommodate`

```
/* conservative sizes on the ALPN entries and count we are handling,
 * we can increase these if we ever feel the need or have to accommodate
 * ALPN ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `adjust`

```

  /* During handshake/shutdown, adjust the pollset to include the socket
   * for POLLOUT or POLLIN as needed. Mandatory. */
```

[↑ Back to docs](vtls_int_h_docs.md)

### `adjust_pollset`

```
   * for POLLOUT or POLLIN as needed. Mandatory. */
  void (*adjust_pollset)(struct Curl_cfilter *cf, struct Curl_easy *data,
                        ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `all`

```
  void *backend;                    /* vtls backend specific props */
  struct cf_call_data call_data;    /* data handle used in current call */
  str...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `allow`

```
  /*
   * This *must* be the first entry to allow returning the list of available
   * backends in curl_global_sslset().
```

[↑ Back to docs](vtls_int_h_docs.md)

### `alpn`

```

struct alpn_spec {
  const char entries[ALPN_ENTRIES_MAX][ALPN_NAME_MAX];
```

[↑ Back to docs](vtls_int_h_docs.md)

### `alpn_proto_buf`

```

struct alpn_proto_buf {
  unsigned char data[ALPN_PROTO_BUF_MAX];
```

[↑ Back to docs](vtls_int_h_docs.md)

### `alpn_spec`

```

struct alpn_spec {
  const char entries[ALPN_ENTRIES_MAX][ALPN_NAME_MAX];
```

[↑ Back to docs](vtls_int_h_docs.md)

### `already`

```
/* Set a TLS session ID for `peer`. Replaces an existing session ID if
 * not already the very same.
 * Sessionid mutex must be locked (see Curl_ssl_s...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_int_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vtls_int_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vtls_int_h_docs.md)

### `assignments`

```

/* see https://www.iana.org/assignments/tls-extensiontype-values/ */
#define ALPN_HTTP_1_1_LENGTH 8
```

[↑ Back to docs](vtls_int_h_docs.md)

### `attach_data`

```

  bool (*attach_data)(struct Curl_cfilter *cf, struct Curl_easy *data);
  void (*detach_data)(struct Curl_cfilter *cf, struct Curl_easy *data);
```

[↑ Back to docs](vtls_int_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_int_h_docs.md)

### `away`

```
 * Call takes ownership of `ssl_sessionid`, using `sessionid_free_cb`
 * to deallocate it. Is called in all outcomes, either right away or
 * later wh...
```

[↑ Back to docs](vtls_int_h_docs.md)


## B

### `BIT`

```
  int io_need;                      /* TLS signals special SEND/RECV needs */
  BIT(use_alpn);                    /* if ALPN shall be used in handshak...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `BearSSL`

```
#include "mbedtls.h"        /* mbedTLS versions */
#include "bearssl.h"        /* BearSSL versions */
#include "rustls.h"         /* rustls versions *...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `backend`

```
  const struct alpn_spec *alpn;     /* ALPN to use or NULL for none */
  void *backend;                    /* vtls backend specific props */
  struct ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `backends`

```
   * This *must* be the first entry to allow returning the list of available
   * backends in curl_global_sslset().
   */
```

[↑ Back to docs](vtls_int_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vtls_int_h_docs.md)

### `bearssl`

```
#include "mbedtls.h"        /* mbedTLS versions */
#include "bearssl.h"        /* BearSSL versions */
#include "rustls.h"         /* rustls versions *...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `below`

```
/**
 * Get the SSL filter below the given one or NULL if there is none.
 */
```

[↑ Back to docs](vtls_int_h_docs.md)

### `bitfield`

```
  curl_ssl_backend info;
  unsigned int supports; /* bitfield, see above */
  size_t sizeof_ssl_backend_data;
```

[↑ Back to docs](vtls_int_h_docs.md)

### `bool`

```
  CURLcode (*shut_down)(struct Curl_cfilter *cf, struct Curl_easy *data,
                        bool send_shutdown, bool *done);
  bool (*data_pendin...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `buf`

```

struct alpn_proto_buf {
  unsigned char data[ALPN_PROTO_BUF_MAX];
```

[↑ Back to docs](vtls_int_h_docs.md)

### `buffer`

```

  size_t (*version)(char *buffer, size_t size);
  int (*check_cxn)(struct Curl_cfilter *cf, struct Curl_easy *data);
```

[↑ Back to docs](vtls_int_h_docs.md)


## C

### `CF_CTX_CALL_DATA`

```

#undef CF_CTX_CALL_DATA
#define CF_CTX_CALL_DATA(cf)  \
```

[↑ Back to docs](vtls_int_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vtls_int_h_docs.md)

### `CURLINFO`

```
                          struct easy_pollset *ps);
  void *(*get_internals)(struct ssl_connect_data *connssl, CURLINFO info);
  void (*close)(struct ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `CURL_SSL_IO_NEED_NONE`

```

#define CURL_SSL_IO_NEED_NONE   (0)
#define CURL_SSL_IO_NEED_RECV   (1<<0)
```

[↑ Back to docs](vtls_int_h_docs.md)

### `CURL_SSL_IO_NEED_RECV`

```
#define CURL_SSL_IO_NEED_NONE   (0)
#define CURL_SSL_IO_NEED_RECV   (1<<0)
#define CURL_SSL_IO_NEED_SEND   (1<<1)
```

[↑ Back to docs](vtls_int_h_docs.md)

### `CURL_SSL_IO_NEED_SEND`

```
#define CURL_SSL_IO_NEED_RECV   (1<<0)
#define CURL_SSL_IO_NEED_SEND   (1<<1)

```

[↑ Back to docs](vtls_int_h_docs.md)

### `CURLcode`

```

CURLcode Curl_alpn_to_proto_buf(struct alpn_proto_buf *buf,
                                const struct alpn_spec *spec);
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Call`

```
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
 * Caller must make sure that the ownership of returned sessionid object
 * is proper...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Caller`

```
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
 * Caller must make sure that the ownership of returned sessionid object
 * is proper...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_alpn_set_negotiated`

```

CURLcode Curl_alpn_set_negotiated(struct Curl_cfilter *cf,
                                  struct Curl_easy *data,
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_alpn_to_proto_buf`

```

CURLcode Curl_alpn_to_proto_buf(struct alpn_proto_buf *buf,
                                const struct alpn_spec *spec);
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_alpn_to_proto_str`

```
                                const struct alpn_spec *spec);
CURLcode Curl_alpn_to_proto_str(struct alpn_proto_buf *buf,
                           ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_cfilter`

```

CURLcode Curl_alpn_set_negotiated(struct Curl_cfilter *cf,
                                  struct Curl_easy *data,
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_easy`

```
CURLcode Curl_alpn_set_negotiated(struct Curl_cfilter *cf,
                                  struct Curl_easy *data,
                                 ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_none_cert_status_request`

```
                            const struct Curl_easy *data);
bool Curl_none_cert_status_request(void);
CURLcode Curl_none_set_engine(struct Curl_easy *d...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_none_check_cxn`

```
                            bool send_shutdown, bool *done);
int Curl_none_check_cxn(struct Curl_cfilter *cf, struct Curl_easy *data);
CURLcode Curl_n...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_none_cleanup`

```
int Curl_none_init(void);
void Curl_none_cleanup(void);
CURLcode Curl_none_shutdown(struct Curl_cfilter *cf, struct Curl_easy *data,
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_none_close_all`

```
                          size_t length);
void Curl_none_close_all(struct Curl_easy *data);
void Curl_none_session_free(void *ptr);
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_none_data_pending`

```
void Curl_none_session_free(void *ptr);
bool Curl_none_data_pending(struct Curl_cfilter *cf,
                            const struct Curl_easy *data)...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_none_engines_list`

```
CURLcode Curl_none_set_engine_default(struct Curl_easy *data);
struct curl_slist *Curl_none_engines_list(struct Curl_easy *data);
bool Curl_none_false...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_none_false_start`

```
struct curl_slist *Curl_none_engines_list(struct Curl_easy *data);
bool Curl_none_false_start(void);
void Curl_ssl_adjust_pollset(struct Curl_cfilter ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_none_init`

```

int Curl_none_init(void);
void Curl_none_cleanup(void);
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_none_random`

```
int Curl_none_check_cxn(struct Curl_cfilter *cf, struct Curl_easy *data);
CURLcode Curl_none_random(struct Curl_easy *data, unsigned char *entropy,
  ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_none_session_free`

```
void Curl_none_close_all(struct Curl_easy *data);
void Curl_none_session_free(void *ptr);
bool Curl_none_data_pending(struct Curl_cfilter *cf,
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_none_set_engine`

```
bool Curl_none_cert_status_request(void);
CURLcode Curl_none_set_engine(struct Curl_easy *data, const char *engine);
CURLcode Curl_none_set_engine_def...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_none_set_engine_default`

```
CURLcode Curl_none_set_engine(struct Curl_easy *data, const char *engine);
CURLcode Curl_none_set_engine_default(struct Curl_easy *data);
struct curl_...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_none_shutdown`

```
void Curl_none_cleanup(void);
CURLcode Curl_none_shutdown(struct Curl_cfilter *cf, struct Curl_easy *data,
                            bool send_shutd...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_ssl`

```

struct Curl_ssl {
  /*
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_ssl_adjust_pollset`

```
bool Curl_none_false_start(void);
void Curl_ssl_adjust_pollset(struct Curl_cfilter *cf, struct Curl_easy *data,
                              struct e...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_ssl_cf_is_proxy`

```
 */
bool Curl_ssl_cf_is_proxy(struct Curl_cfilter *cf);

```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_ssl_getsessionid`

```
 */
bool Curl_ssl_getsessionid(struct Curl_cfilter *cf,
                           struct Curl_easy *data,
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_ssl_sessionid_dtor`

```
                                size_t sessionid_size,
                                Curl_ssl_sessionid_dtor *sessionid_free_cb);

```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_ssl_sessionid_lock`

```
/* extract a session ID
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
 * Caller must make sure that the ownership of returned sessi...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Curl_ssl_set_sessionid`

```
 */
CURLcode Curl_ssl_set_sessionid(struct Curl_cfilter *cf,
                                struct Curl_easy *data,
```

[↑ Back to docs](vtls_int_h_docs.md)

### `cache`

```
 * to deallocate it. Is called in all outcomes, either right away or
 * later when the session cache is cleaned up.
 * Caller must ensure that it has ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `call`

```
  void *backend;                    /* vtls backend specific props */
  struct cf_call_data call_data;    /* data handle used in current call */
  str...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `call_data`

```
  void *backend;                    /* vtls backend specific props */
  struct cf_call_data call_data;    /* data handle used in current call */
  str...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `called`

```
 * Call takes ownership of `ssl_sessionid`, using `sessionid_free_cb`
 * to deallocate it. Is called in all outcomes, either right away or
 * later wh...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `can`

```
/* conservative sizes on the ALPN entries and count we are handling,
 * we can increase these if we ever feel the need or have to accommodate
 * ALPN ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `cert_status_request`

```
                     size_t length);
  bool (*cert_status_request)(void);

```

[↑ Back to docs](vtls_int_h_docs.md)

### `cf_call_data`

```
  void *backend;                    /* vtls backend specific props */
  struct cf_call_data call_data;    /* data handle used in current call */
  str...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `cfilter`

```
#include "curl_setup.h"
#include "cfilters.h"
#include "urldata.h"
```

[↑ Back to docs](vtls_int_h_docs.md)

### `cfilters`

```
#include "curl_setup.h"
#include "cfilters.h"
#include "urldata.h"
```

[↑ Back to docs](vtls_int_h_docs.md)

### `char`

```
struct alpn_spec {
  const char entries[ALPN_ENTRIES_MAX][ALPN_NAME_MAX];
  size_t count; /* number of entries */
```

[↑ Back to docs](vtls_int_h_docs.md)

### `check_cxn`

```
  size_t (*version)(char *buffer, size_t size);
  int (*check_cxn)(struct Curl_cfilter *cf, struct Curl_easy *data);
  CURLcode (*shut_down)(struct Cu...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `cleaned`

```
 * to deallocate it. Is called in all outcomes, either right away or
 * later when the session cache is cleaned up.
 * Caller must ensure that it has ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `cleanup`

```
  int (*init)(void);
  void (*cleanup)(void);

```

[↑ Back to docs](vtls_int_h_docs.md)

### `close`

```
  BIT(use_alpn);                    /* if ALPN shall be used in handshake */
  BIT(peer_closed);                 /* peer has closed connection */
};
```

[↑ Back to docs](vtls_int_h_docs.md)

### `close_all`

```
  void (*close)(struct Curl_cfilter *cf, struct Curl_easy *data);
  void (*close_all)(struct Curl_easy *data);

```

[↑ Back to docs](vtls_int_h_docs.md)

### `closed`

```
  BIT(use_alpn);                    /* if ALPN shall be used in handshake */
  BIT(peer_closed);                 /* peer has closed connection */
};
```

[↑ Back to docs](vtls_int_h_docs.md)

### `code`

```

CURLcode Curl_alpn_to_proto_buf(struct alpn_proto_buf *buf,
                                const struct alpn_spec *spec);
```

[↑ Back to docs](vtls_int_h_docs.md)

### `connect_blocking`

```

  CURLcode (*connect_blocking)(struct Curl_cfilter *cf,
                               struct Curl_easy *data);
```

[↑ Back to docs](vtls_int_h_docs.md)

### `connect_nonblocking`

```
                               struct Curl_easy *data);
  CURLcode (*connect_nonblocking)(struct Curl_cfilter *cf,
                                  s...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `connecting_state`

```
  ssl_connection_state state;
  ssl_connect_state connecting_state;
  int io_need;                      /* TLS signals special SEND/RECV needs */
```

[↑ Back to docs](vtls_int_h_docs.md)

### `connection`

```

/* enum for the nonblocking SSL connection state machine */
typedef enum {
```

[↑ Back to docs](vtls_int_h_docs.md)

### `connssl`

```
                          struct easy_pollset *ps);
  void *(*get_internals)(struct ssl_connect_data *connssl, CURLINFO info);
  void (*close)(struct ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `conservative`

```

/* conservative sizes on the ALPN entries and count we are handling,
 * we can increase these if we ever feel the need or have to accommodate
```

[↑ Back to docs](vtls_int_h_docs.md)

### `const`

```
struct alpn_spec {
  const char entries[ALPN_ENTRIES_MAX][ALPN_NAME_MAX];
  size_t count; /* number of entries */
```

[↑ Back to docs](vtls_int_h_docs.md)

### `context`

```

/* Information in each SSL cfilter context: cf->ctx */
struct ssl_connect_data {
```

[↑ Back to docs](vtls_int_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_int_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_int_h_docs.md)

### `count`

```

/* conservative sizes on the ALPN entries and count we are handling,
 * we can increase these if we ever feel the need or have to accommodate
```

[↑ Back to docs](vtls_int_h_docs.md)

### `ctx`

```

/* Information in each SSL cfilter context: cf->ctx */
struct ssl_connect_data {
```

[↑ Back to docs](vtls_int_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_int_h_docs.md)

### `curl_global_sslset`

```
   * This *must* be the first entry to allow returning the list of available
   * backends in curl_global_sslset().
   */
```

[↑ Back to docs](vtls_int_h_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"
#include "cfilters.h"
```

[↑ Back to docs](vtls_int_h_docs.md)

### `curl_slist`

```
  CURLcode (*set_engine_default)(struct Curl_easy *data);
  struct curl_slist *(*engines_list)(struct Curl_easy *data);

```

[↑ Back to docs](vtls_int_h_docs.md)

### `curl_ssl_backend`

```
   */
  curl_ssl_backend info;
  unsigned int supports; /* bitfield, see above */
```

[↑ Back to docs](vtls_int_h_docs.md)

### `curltime`

```
  struct cf_call_data call_data;    /* data handle used in current call */
  struct curltime handshake_done;   /* time when handshake finished */
  ss...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `current`

```
  void *backend;                    /* vtls backend specific props */
  struct cf_call_data call_data;    /* data handle used in current call */
  str...
```

[↑ Back to docs](vtls_int_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Darwin`

```
#include "schannel.h"       /* Schannel SSPI version */
#include "sectransp.h"      /* SecureTransport (Darwin) version */
#include "mbedtls.h"       ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Definitions`

```

/* Definitions for SSL Implementations */

```

[↑ Back to docs](vtls_int_h_docs.md)

### `During`

```

  /* During handshake/shutdown, adjust the pollset to include the socket
   * for POLLOUT or POLLIN as needed. Mandatory. */
```

[↑ Back to docs](vtls_int_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vtls_int_h_docs.md)

### `data`

```
#include "cfilters.h"
#include "urldata.h"

```

[↑ Back to docs](vtls_int_h_docs.md)

### `data_pending`

```
                        bool send_shutdown, bool *done);
  bool (*data_pending)(struct Curl_cfilter *cf,
                       const struct Curl_easy...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `deallocate`

```
 * Call takes ownership of `ssl_sessionid`, using `sessionid_free_cb`
 * to deallocate it. Is called in all outcomes, either right away or
 * later wh...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_VTLS_INT_H
#define HEADER_CURL_VTLS_INT_H
/***************************************************************************
```

[↑ Back to docs](vtls_int_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vtls_int_h_docs.md)

### `detach_data`

```
  bool (*attach_data)(struct Curl_cfilter *cf, struct Curl_easy *data);
  void (*detach_data)(struct Curl_cfilter *cf, struct Curl_easy *data);

```

[↑ Back to docs](vtls_int_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vtls_int_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vtls_int_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_int_h_docs.md)

### `done`

```
  ssl_connect_3,
  ssl_connect_done
} ssl_connect_state;
```

[↑ Back to docs](vtls_int_h_docs.md)


## E

### `each`

```

/* Information in each SSL cfilter context: cf->ctx */
struct ssl_connect_data {
```

[↑ Back to docs](vtls_int_h_docs.md)

### `easy_pollset`

```
  void (*adjust_pollset)(struct Curl_cfilter *cf, struct Curl_easy *data,
                          struct easy_pollset *ps);
  void *(*get_internals)...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vtls_int_h_docs.md)

### `endif`

```

#endif /* USE_SSL */

```

[↑ Back to docs](vtls_int_h_docs.md)

### `engine`

```

  CURLcode (*set_engine)(struct Curl_easy *data, const char *engine);
  CURLcode (*set_engine_default)(struct Curl_easy *data);
```

[↑ Back to docs](vtls_int_h_docs.md)

### `engines_list`

```
  CURLcode (*set_engine_default)(struct Curl_easy *data);
  struct curl_slist *(*engines_list)(struct Curl_easy *data);

```

[↑ Back to docs](vtls_int_h_docs.md)

### `ensure`

```
 * later when the session cache is cleaned up.
 * Caller must ensure that it has properly shared ownership of this sessionid
 * object with cache (e.g...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `entries`

```

/* conservative sizes on the ALPN entries and count we are handling,
 * we can increase these if we ever feel the need or have to accommodate
```

[↑ Back to docs](vtls_int_h_docs.md)

### `entropy`

```
  /* return 0 if a find random is filled in */
  CURLcode (*random)(struct Curl_easy *data, unsigned char *entropy,
                     size_t length...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `entry`

```
  /*
   * This *must* be the first entry to allow returning the list of available
   * backends in curl_global_sslset().
```

[↑ Back to docs](vtls_int_h_docs.md)

### `enum`

```

/* enum for the nonblocking SSL connection state machine */
typedef enum {
```

[↑ Back to docs](vtls_int_h_docs.md)

### `ever`

```
/* conservative sizes on the ALPN entries and count we are handling,
 * we can increase these if we ever feel the need or have to accommodate
 * ALPN ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `existing`

```

/* Set a TLS session ID for `peer`. Replaces an existing session ID if
 * not already the very same.
```

[↑ Back to docs](vtls_int_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vtls_int_h_docs.md)

### `extensiontype`

```

/* see https://www.iana.org/assignments/tls-extensiontype-values/ */
#define ALPN_HTTP_1_1_LENGTH 8
```

[↑ Back to docs](vtls_int_h_docs.md)

### `extern`

```

extern const struct Curl_ssl *Curl_ssl;

```

[↑ Back to docs](vtls_int_h_docs.md)

### `extract`

```

/* extract a session ID
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
```

[↑ Back to docs](vtls_int_h_docs.md)


## F

### `false_start`

```

  bool (*false_start)(void);
  CURLcode (*sha256sum)(const unsigned char *input, size_t inputlen,
```

[↑ Back to docs](vtls_int_h_docs.md)

### `feel`

```
/* conservative sizes on the ALPN entries and count we are handling,
 * we can increase these if we ever feel the need or have to accommodate
 * ALPN ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vtls_int_h_docs.md)

### `filled`

```

  /* return 0 if a find random is filled in */
  CURLcode (*random)(struct Curl_easy *data, unsigned char *entropy,
```

[↑ Back to docs](vtls_int_h_docs.md)

### `filter`

```
#include "curl_setup.h"
#include "cfilters.h"
#include "urldata.h"
```

[↑ Back to docs](vtls_int_h_docs.md)

### `find`

```

  /* return 0 if a find random is filled in */
  CURLcode (*random)(struct Curl_easy *data, unsigned char *entropy,
```

[↑ Back to docs](vtls_int_h_docs.md)

### `finished`

```
  struct cf_call_data call_data;    /* data handle used in current call */
  struct curltime handshake_done;   /* time when handshake finished */
  ss...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `first`

```
  /*
   * This *must* be the first entry to allow returning the list of available
   * backends in curl_global_sslset().
```

[↑ Back to docs](vtls_int_h_docs.md)

### `for`

```

/* enum for the nonblocking SSL connection state machine */
typedef enum {
```

[↑ Back to docs](vtls_int_h_docs.md)

### `from`

```
 * we can increase these if we ever feel the need or have to accommodate
 * ALPN strings from the "outside". */
#define ALPN_NAME_MAX     10
```

[↑ Back to docs](vtls_int_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](vtls_int_h_docs.md)


## G

### `Get`

```
/**
 * Get the SSL filter below the given one or NULL if there is none.
 */
```

[↑ Back to docs](vtls_int_h_docs.md)

### `GnuTLS`

```
#include "openssl.h"        /* OpenSSL versions */
#include "gtls.h"           /* GnuTLS versions */
#include "wolfssl.h"        /* wolfSSL versions *...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `get_internals`

```
                          struct easy_pollset *ps);
  void *(*get_internals)(struct ssl_connect_data *connssl, CURLINFO info);
  void (*close)(struct ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `given`

```
/**
 * Get the SSL filter below the given one or NULL if there is none.
 */
```

[↑ Back to docs](vtls_int_h_docs.md)

### `gtls`

```
#include "openssl.h"        /* OpenSSL versions */
#include "gtls.h"           /* GnuTLS versions */
#include "wolfssl.h"        /* wolfSSL versions *...
```

[↑ Back to docs](vtls_int_h_docs.md)


## H

### `HEADER_CURL_VTLS_INT_H`

```
#ifndef HEADER_CURL_VTLS_INT_H
#define HEADER_CURL_VTLS_INT_H
```

[↑ Back to docs](vtls_int_h_docs.md)

### `handle`

```
  void *backend;                    /* vtls backend specific props */
  struct cf_call_data call_data;    /* data handle used in current call */
  str...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `handling`

```

/* conservative sizes on the ALPN entries and count we are handling,
 * we can increase these if we ever feel the need or have to accommodate
```

[↑ Back to docs](vtls_int_h_docs.md)

### `handshake`

```
  struct cf_call_data call_data;    /* data handle used in current call */
  struct curltime handshake_done;   /* time when handshake finished */
  ss...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `handshake_done`

```
  struct cf_call_data call_data;    /* data handle used in current call */
  struct curltime handshake_done;   /* time when handshake finished */
  ss...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `has`

```
  BIT(use_alpn);                    /* if ALPN shall be used in handshake */
  BIT(peer_closed);                 /* peer has closed connection */
};
```

[↑ Back to docs](vtls_int_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vtls_int_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_int_h_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_int_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vtls_int_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Implementations`

```

/* Definitions for SSL Implementations */

```

[↑ Back to docs](vtls_int_h_docs.md)

### `Information`

```

/* Information in each SSL cfilter context: cf->ctx */
struct ssl_connect_data {
```

[↑ Back to docs](vtls_int_h_docs.md)

### `iana`

```

/* see https://www.iana.org/assignments/tls-extensiontype-values/ */
#define ALPN_HTTP_1_1_LENGTH 8
```

[↑ Back to docs](vtls_int_h_docs.md)

### `idsize`

```
                           void **ssl_sessionid,
                           size_t *idsize); /* set 0 if unknown */

```

[↑ Back to docs](vtls_int_h_docs.md)

### `ifdef`

```

#ifdef USE_SSL

```

[↑ Back to docs](vtls_int_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_VTLS_INT_H
#define HEADER_CURL_VTLS_INT_H
```

[↑ Back to docs](vtls_int_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vtls_int_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"
#include "cfilters.h"
```

[↑ Back to docs](vtls_int_h_docs.md)

### `increase`

```
/* conservative sizes on the ALPN entries and count we are handling,
 * we can increase these if we ever feel the need or have to accommodate
 * ALPN ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `incremented`

```
 * Caller must make sure that the ownership of returned sessionid object
 * is properly taken (e.g. its refcount is incremented
 * under sessionid mut...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `incrementing`

```
 * Caller must ensure that it has properly shared ownership of this sessionid
 * object with cache (e.g. incrementing refcount on success)
 */
```

[↑ Back to docs](vtls_int_h_docs.md)

### `info`

```
   */
  curl_ssl_backend info;
  unsigned int supports; /* bitfield, see above */
```

[↑ Back to docs](vtls_int_h_docs.md)

### `init`

```

/* Definitions for SSL Implementations */

```

[↑ Back to docs](vtls_int_h_docs.md)

### `input`

```
  bool (*false_start)(void);
  CURLcode (*sha256sum)(const unsigned char *input, size_t inputlen,
                    unsigned char *sha256sum, size_t...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `inputlen`

```
  bool (*false_start)(void);
  CURLcode (*sha256sum)(const unsigned char *input, size_t inputlen,
                    unsigned char *sha256sum, size_t...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `int`

```
  unsigned char data[ALPN_PROTO_BUF_MAX];
  int len;
};
```

[↑ Back to docs](vtls_int_h_docs.md)

### `io_need`

```
  ssl_connect_state connecting_state;
  int io_need;                      /* TLS signals special SEND/RECV needs */
  BIT(use_alpn);                  ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `its`

```
 * Caller must make sure that the ownership of returned sessionid object
 * is properly taken (e.g. its refcount is incremented
 * under sessionid mut...
```

[↑ Back to docs](vtls_int_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vtls_int_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vtls_int_h_docs.md)

### `later`

```
 * to deallocate it. Is called in all outcomes, either right away or
 * later when the session cache is cleaned up.
 * Caller must ensure that it has ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `len`

```
  unsigned char data[ALPN_PROTO_BUF_MAX];
  int len;
};
```

[↑ Back to docs](vtls_int_h_docs.md)

### `length`

```
  CURLcode (*random)(struct Curl_easy *data, unsigned char *entropy,
                     size_t length);
  bool (*cert_status_request)(void);
```

[↑ Back to docs](vtls_int_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vtls_int_h_docs.md)

### `list`

```
  /*
   * This *must* be the first entry to allow returning the list of available
   * backends in curl_global_sslset().
```

[↑ Back to docs](vtls_int_h_docs.md)

### `locked`

```
/* extract a session ID
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
 * Caller must make sure that the ownership of returned sessi...
```

[↑ Back to docs](vtls_int_h_docs.md)


## M

### `Mandatory`

```
  /* During handshake/shutdown, adjust the pollset to include the socket
   * for POLLOUT or POLLIN as needed. Mandatory. */
  void (*adjust_pollset)(...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `machine`

```

/* enum for the nonblocking SSL connection state machine */
typedef enum {
```

[↑ Back to docs](vtls_int_h_docs.md)

### `make`

```
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
 * Caller must make sure that the ownership of returned sessionid object
 * is proper...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vtls_int_h_docs.md)

### `mbedtls`

```
#include "sectransp.h"      /* SecureTransport (Darwin) version */
#include "mbedtls.h"        /* mbedTLS versions */
#include "bearssl.h"        /* B...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `mem`

```
  ssize_t (*send_plain)(struct Curl_cfilter *cf, struct Curl_easy *data,
                        const void *mem, size_t len, CURLcode *code);

```

[↑ Back to docs](vtls_int_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vtls_int_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vtls_int_h_docs.md)

### `must`

```
  /*
   * This *must* be the first entry to allow returning the list of available
   * backends in curl_global_sslset().
```

[↑ Back to docs](vtls_int_h_docs.md)

### `mutex`

```
/* extract a session ID
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
 * Caller must make sure that the ownership of returned sessi...
```

[↑ Back to docs](vtls_int_h_docs.md)


## N

### `NULL`

```
  struct ssl_peer peer;
  const struct alpn_spec *alpn;     /* ALPN to use or NULL for none */
  void *backend;                    /* vtls backend spe...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `need`

```
/* conservative sizes on the ALPN entries and count we are handling,
 * we can increase these if we ever feel the need or have to accommodate
 * ALPN ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `needed`

```
  /* During handshake/shutdown, adjust the pollset to include the socket
   * for POLLOUT or POLLIN as needed. Mandatory. */
  void (*adjust_pollset)(...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `needs`

```
  ssl_connect_state connecting_state;
  int io_need;                      /* TLS signals special SEND/RECV needs */
  BIT(use_alpn);                  ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `nonblocking`

```

/* enum for the nonblocking SSL connection state machine */
typedef enum {
```

[↑ Back to docs](vtls_int_h_docs.md)

### `none`

```
typedef enum {
  ssl_connection_none,
  ssl_connection_negotiating,
```

[↑ Back to docs](vtls_int_h_docs.md)

### `not`

```
/* Set a TLS session ID for `peer`. Replaces an existing session ID if
 * not already the very same.
 * Sessionid mutex must be locked (see Curl_ssl_s...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `number`

```
  const char entries[ALPN_ENTRIES_MAX][ALPN_NAME_MAX];
  size_t count; /* number of entries */
};
```

[↑ Back to docs](vtls_int_h_docs.md)


## O

### `OpenSSL`

```

#include "openssl.h"        /* OpenSSL versions */
#include "gtls.h"           /* GnuTLS versions */
```

[↑ Back to docs](vtls_int_h_docs.md)

### `object`

```
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
 * Caller must make sure that the ownership of returned sessionid object
 * is proper...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `one`

```
  ssl_connect_3,
  ssl_connect_done
} ssl_connect_state;
```

[↑ Back to docs](vtls_int_h_docs.md)

### `openssl`

```

#include "openssl.h"        /* OpenSSL versions */
#include "gtls.h"           /* GnuTLS versions */
```

[↑ Back to docs](vtls_int_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vtls_int_h_docs.md)

### `org`

```

/* see https://www.iana.org/assignments/tls-extensiontype-values/ */
#define ALPN_HTTP_1_1_LENGTH 8
```

[↑ Back to docs](vtls_int_h_docs.md)

### `outcomes`

```
 * Call takes ownership of `ssl_sessionid`, using `sessionid_free_cb`
 * to deallocate it. Is called in all outcomes, either right away or
 * later wh...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `outside`

```
 * we can increase these if we ever feel the need or have to accommodate
 * ALPN strings from the "outside". */
#define ALPN_NAME_MAX     10
```

[↑ Back to docs](vtls_int_h_docs.md)

### `ownership`

```
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
 * Caller must make sure that the ownership of returned sessionid object
 * is proper...
```

[↑ Back to docs](vtls_int_h_docs.md)


## P

### `POLLIN`

```
  /* During handshake/shutdown, adjust the pollset to include the socket
   * for POLLOUT or POLLIN as needed. Mandatory. */
  void (*adjust_pollset)(...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `POLLOUT`

```
  /* During handshake/shutdown, adjust the pollset to include the socket
   * for POLLOUT or POLLIN as needed. Mandatory. */
  void (*adjust_pollset)(...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `peer`

```
struct ssl_connect_data {
  struct ssl_peer peer;
  const struct alpn_spec *alpn;     /* ALPN to use or NULL for none */
```

[↑ Back to docs](vtls_int_h_docs.md)

### `peer_closed`

```
  BIT(use_alpn);                    /* if ALPN shall be used in handshake */
  BIT(peer_closed);                 /* peer has closed connection */
};
```

[↑ Back to docs](vtls_int_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `pollset`

```

  /* During handshake/shutdown, adjust the pollset to include the socket
   * for POLLOUT or POLLIN as needed. Mandatory. */
```

[↑ Back to docs](vtls_int_h_docs.md)

### `properly`

```
 * Caller must make sure that the ownership of returned sessionid object
 * is properly taken (e.g. its refcount is incremented
 * under sessionid mut...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `props`

```
  const struct alpn_spec *alpn;     /* ALPN to use or NULL for none */
  void *backend;                    /* vtls backend specific props */
  struct ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `proto`

```

struct alpn_proto_buf {
  unsigned char data[ALPN_PROTO_BUF_MAX];
```

[↑ Back to docs](vtls_int_h_docs.md)

### `proto_len`

```
                                  const unsigned char *proto,
                                  size_t proto_len);

```

[↑ Back to docs](vtls_int_h_docs.md)

### `ptr`

```
void Curl_none_close_all(struct Curl_easy *data);
void Curl_none_session_free(void *ptr);
bool Curl_none_data_pending(struct Curl_cfilter *cf,
```

[↑ Back to docs](vtls_int_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vtls_int_h_docs.md)


## R

### `RECV`

```
#define CURL_SSL_IO_NEED_NONE   (0)
#define CURL_SSL_IO_NEED_RECV   (1<<0)
#define CURL_SSL_IO_NEED_SEND   (1<<1)
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Replaces`

```

/* Set a TLS session ID for `peer`. Replaces an existing session ID if
 * not already the very same.
```

[↑ Back to docs](vtls_int_h_docs.md)

### `random`

```

  /* return 0 if a find random is filled in */
  CURLcode (*random)(struct Curl_easy *data, unsigned char *entropy,
```

[↑ Back to docs](vtls_int_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `recv_plain`

```

  ssize_t (*recv_plain)(struct Curl_cfilter *cf, struct Curl_easy *data,
                        char *buf, size_t len, CURLcode *code);
```

[↑ Back to docs](vtls_int_h_docs.md)

### `refcount`

```
 * Caller must make sure that the ownership of returned sessionid object
 * is properly taken (e.g. its refcount is incremented
 * under sessionid mut...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `return`

```
  /*
   * This *must* be the first entry to allow returning the list of available
   * backends in curl_global_sslset().
```

[↑ Back to docs](vtls_int_h_docs.md)

### `returned`

```
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
 * Caller must make sure that the ownership of returned sessionid object
 * is proper...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `returning`

```
  /*
   * This *must* be the first entry to allow returning the list of available
   * backends in curl_global_sslset().
```

[↑ Back to docs](vtls_int_h_docs.md)

### `right`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vtls_int_h_docs.md)

### `rustls`

```
#include "bearssl.h"        /* BearSSL versions */
#include "rustls.h"         /* rustls versions */

```

[↑ Back to docs](vtls_int_h_docs.md)


## S

### `SEND`

```
#define CURL_SSL_IO_NEED_RECV   (1<<0)
#define CURL_SSL_IO_NEED_SEND   (1<<1)

```

[↑ Back to docs](vtls_int_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vtls_int_h_docs.md)

### `SSL`

```

#ifdef USE_SSL

```

[↑ Back to docs](vtls_int_h_docs.md)

### `SSPI`

```
#include "wolfssl.h"        /* wolfSSL versions */
#include "schannel.h"       /* Schannel SSPI version */
#include "sectransp.h"      /* SecureTransp...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Schannel`

```
#include "wolfssl.h"        /* wolfSSL versions */
#include "schannel.h"       /* Schannel SSPI version */
#include "sectransp.h"      /* SecureTransp...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `SecureTransport`

```
#include "schannel.h"       /* Schannel SSPI version */
#include "sectransp.h"      /* SecureTransport (Darwin) version */
#include "mbedtls.h"       ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Sessionid`

```
/* extract a session ID
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
 * Caller must make sure that the ownership of returned sessi...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Set`

```

/* Set a TLS session ID for `peer`. Replaces an existing session ID if
 * not already the very same.
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vtls_int_h_docs.md)

### `same`

```
/* Set a TLS session ID for `peer`. Replaces an existing session ID if
 * not already the very same.
 * Sessionid mutex must be locked (see Curl_ssl_s...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `schannel`

```
#include "wolfssl.h"        /* wolfSSL versions */
#include "schannel.h"       /* Schannel SSPI version */
#include "sectransp.h"      /* SecureTransp...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `sectransp`

```
#include "schannel.h"       /* Schannel SSPI version */
#include "sectransp.h"      /* SecureTransport (Darwin) version */
#include "mbedtls.h"       ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `see`

```

/* see https://www.iana.org/assignments/tls-extensiontype-values/ */
#define ALPN_HTTP_1_1_LENGTH 8
```

[↑ Back to docs](vtls_int_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vtls_int_h_docs.md)

### `send_plain`

```
                        char *buf, size_t len, CURLcode *code);
  ssize_t (*send_plain)(struct Curl_cfilter *cf, struct Curl_easy *data,
             ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `send_shutdown`

```
  CURLcode (*shut_down)(struct Curl_cfilter *cf, struct Curl_easy *data,
                        bool send_shutdown, bool *done);
  bool (*data_pendin...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `session`

```
void Curl_none_close_all(struct Curl_easy *data);
void Curl_none_session_free(void *ptr);
bool Curl_none_data_pending(struct Curl_cfilter *cf,
```

[↑ Back to docs](vtls_int_h_docs.md)

### `sessionid`

```
/* extract a session ID
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
 * Caller must make sure that the ownership of returned sessi...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `sessionid_free_cb`

```
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
 * Call takes ownership of `ssl_sessionid`, using `sessionid_free_cb`
 * to deallocat...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `sessionid_size`

```
                                void *sessionid,
                                size_t sessionid_size,
                                Curl_ssl_sessi...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `set`

```
 ***************************************************************************/
#include "curl_setup.h"
#include "cfilters.h"
```

[↑ Back to docs](vtls_int_h_docs.md)

### `set_engine`

```

  CURLcode (*set_engine)(struct Curl_easy *data, const char *engine);
  CURLcode (*set_engine_default)(struct Curl_easy *data);
```

[↑ Back to docs](vtls_int_h_docs.md)

### `set_engine_default`

```
  CURLcode (*set_engine)(struct Curl_easy *data, const char *engine);
  CURLcode (*set_engine_default)(struct Curl_easy *data);
  struct curl_slist *(...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `sha256sum`

```
  bool (*false_start)(void);
  CURLcode (*sha256sum)(const unsigned char *input, size_t inputlen,
                    unsigned char *sha256sum, size_t...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `sha256sumlen`

```
  CURLcode (*sha256sum)(const unsigned char *input, size_t inputlen,
                    unsigned char *sha256sum, size_t sha256sumlen);

```

[↑ Back to docs](vtls_int_h_docs.md)

### `shall`

```
  int io_need;                      /* TLS signals special SEND/RECV needs */
  BIT(use_alpn);                    /* if ALPN shall be used in handshak...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `shared`

```
 * later when the session cache is cleaned up.
 * Caller must ensure that it has properly shared ownership of this sessionid
 * object with cache (e.g...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `shut_down`

```
  int (*check_cxn)(struct Curl_cfilter *cf, struct Curl_easy *data);
  CURLcode (*shut_down)(struct Curl_cfilter *cf, struct Curl_easy *data,
        ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `shutdown`

```
  CURLcode (*shut_down)(struct Curl_cfilter *cf, struct Curl_easy *data,
                        bool send_shutdown, bool *done);
  bool (*data_pendin...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `signals`

```
  ssl_connect_state connecting_state;
  int io_need;                      /* TLS signals special SEND/RECV needs */
  BIT(use_alpn);                  ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `size`

```

/* conservative sizes on the ALPN entries and count we are handling,
 * we can increase these if we ever feel the need or have to accommodate
```

[↑ Back to docs](vtls_int_h_docs.md)

### `size_t`

```
  const char entries[ALPN_ENTRIES_MAX][ALPN_NAME_MAX];
  size_t count; /* number of entries */
};
```

[↑ Back to docs](vtls_int_h_docs.md)

### `sizeof_ssl_backend_data`

```
  unsigned int supports; /* bitfield, see above */
  size_t sizeof_ssl_backend_data;

```

[↑ Back to docs](vtls_int_h_docs.md)

### `sizes`

```

/* conservative sizes on the ALPN entries and count we are handling,
 * we can increase these if we ever feel the need or have to accommodate
```

[↑ Back to docs](vtls_int_h_docs.md)

### `socket`

```

  /* During handshake/shutdown, adjust the pollset to include the socket
   * for POLLOUT or POLLIN as needed. Mandatory. */
```

[↑ Back to docs](vtls_int_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vtls_int_h_docs.md)

### `spec`

```

struct alpn_spec {
  const char entries[ALPN_ENTRIES_MAX][ALPN_NAME_MAX];
```

[↑ Back to docs](vtls_int_h_docs.md)

### `special`

```
  ssl_connect_state connecting_state;
  int io_need;                      /* TLS signals special SEND/RECV needs */
  BIT(use_alpn);                  ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `specific`

```
  const struct alpn_spec *alpn;     /* ALPN to use or NULL for none */
  void *backend;                    /* vtls backend specific props */
  struct ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `ssize_t`

```

  ssize_t (*recv_plain)(struct Curl_cfilter *cf, struct Curl_easy *data,
                        char *buf, size_t len, CURLcode *code);
```

[↑ Back to docs](vtls_int_h_docs.md)

### `ssl_connect_1`

```
typedef enum {
  ssl_connect_1,
  ssl_connect_2,
```

[↑ Back to docs](vtls_int_h_docs.md)

### `ssl_connect_2`

```
  ssl_connect_1,
  ssl_connect_2,
  ssl_connect_3,
```

[↑ Back to docs](vtls_int_h_docs.md)

### `ssl_connect_3`

```
  ssl_connect_2,
  ssl_connect_3,
  ssl_connect_done
```

[↑ Back to docs](vtls_int_h_docs.md)

### `ssl_connect_data`

```
/* Information in each SSL cfilter context: cf->ctx */
struct ssl_connect_data {
  struct ssl_peer peer;
```

[↑ Back to docs](vtls_int_h_docs.md)

### `ssl_connect_done`

```
  ssl_connect_3,
  ssl_connect_done
} ssl_connect_state;
```

[↑ Back to docs](vtls_int_h_docs.md)

### `ssl_connect_state`

```
  ssl_connect_done
} ssl_connect_state;

```

[↑ Back to docs](vtls_int_h_docs.md)

### `ssl_connection_complete`

```
  ssl_connection_negotiating,
  ssl_connection_complete
} ssl_connection_state;
```

[↑ Back to docs](vtls_int_h_docs.md)

### `ssl_connection_negotiating`

```
  ssl_connection_none,
  ssl_connection_negotiating,
  ssl_connection_complete
```

[↑ Back to docs](vtls_int_h_docs.md)

### `ssl_connection_none`

```
typedef enum {
  ssl_connection_none,
  ssl_connection_negotiating,
```

[↑ Back to docs](vtls_int_h_docs.md)

### `ssl_connection_state`

```
  ssl_connection_complete
} ssl_connection_state;

```

[↑ Back to docs](vtls_int_h_docs.md)

### `ssl_peer`

```
struct ssl_connect_data {
  struct ssl_peer peer;
  const struct alpn_spec *alpn;     /* ALPN to use or NULL for none */
```

[↑ Back to docs](vtls_int_h_docs.md)

### `ssl_sessionid`

```
/* extract a session ID
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
 * Caller must make sure that the ownership of returned sessi...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `state`

```

/* enum for the nonblocking SSL connection state machine */
typedef enum {
```

[↑ Back to docs](vtls_int_h_docs.md)

### `strings`

```
 * we can increase these if we ever feel the need or have to accommodate
 * ALPN strings from the "outside". */
#define ALPN_NAME_MAX     10
```

[↑ Back to docs](vtls_int_h_docs.md)

### `struct`

```

struct alpn_spec {
  const char entries[ALPN_ENTRIES_MAX][ALPN_NAME_MAX];
```

[↑ Back to docs](vtls_int_h_docs.md)

### `success`

```
 * Caller must ensure that it has properly shared ownership of this sessionid
 * object with cache (e.g. incrementing refcount on success)
 */
```

[↑ Back to docs](vtls_int_h_docs.md)

### `supports`

```
  curl_ssl_backend info;
  unsigned int supports; /* bitfield, see above */
  size_t sizeof_ssl_backend_data;
```

[↑ Back to docs](vtls_int_h_docs.md)

### `sure`

```
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
 * Caller must make sure that the ownership of returned sessionid object
 * is proper...
```

[↑ Back to docs](vtls_int_h_docs.md)


## T

### `TLS`

```
#ifndef HEADER_CURL_VTLS_INT_H
#define HEADER_CURL_VTLS_INT_H
```

[↑ Back to docs](vtls_int_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vtls_int_h_docs.md)

### `taken`

```
 * Caller must make sure that the ownership of returned sessionid object
 * is properly taken (e.g. its refcount is incremented
 * under sessionid mut...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `takes`

```
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
 * Call takes ownership of `ssl_sessionid`, using `sessionid_free_cb`
 * to deallocat...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `that`

```
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
 * Caller must make sure that the ownership of returned sessionid object
 * is proper...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vtls_int_h_docs.md)

### `there`

```
/**
 * Get the SSL filter below the given one or NULL if there is none.
 */
```

[↑ Back to docs](vtls_int_h_docs.md)

### `these`

```
/* conservative sizes on the ALPN entries and count we are handling,
 * we can increase these if we ever feel the need or have to accommodate
 * ALPN ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `time`

```
  struct cf_call_data call_data;    /* data handle used in current call */
  struct curltime handshake_done;   /* time when handshake finished */
  ss...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `tls`

```

/* see https://www.iana.org/assignments/tls-extensiontype-values/ */
#define ALPN_HTTP_1_1_LENGTH 8
```

[↑ Back to docs](vtls_int_h_docs.md)

### `typedef`

```
/* enum for the nonblocking SSL connection state machine */
typedef enum {
  ssl_connect_1,
```

[↑ Back to docs](vtls_int_h_docs.md)


## U

### `USE_SSL`

```

#ifdef USE_SSL

```

[↑ Back to docs](vtls_int_h_docs.md)

### `undef`

```

#undef CF_CTX_CALL_DATA
#define CF_CTX_CALL_DATA(cf)  \
```

[↑ Back to docs](vtls_int_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](vtls_int_h_docs.md)

### `unknown`

```
                           void **ssl_sessionid,
                           size_t *idsize); /* set 0 if unknown */

```

[↑ Back to docs](vtls_int_h_docs.md)

### `unsigned`

```
struct alpn_proto_buf {
  unsigned char data[ALPN_PROTO_BUF_MAX];
  int len;
```

[↑ Back to docs](vtls_int_h_docs.md)

### `urldata`

```
#include "cfilters.h"
#include "urldata.h"

```

[↑ Back to docs](vtls_int_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vtls_int_h_docs.md)

### `use_alpn`

```
  int io_need;                      /* TLS signals special SEND/RECV needs */
  BIT(use_alpn);                    /* if ALPN shall be used in handshak...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `used`

```
  void *backend;                    /* vtls backend specific props */
  struct cf_call_data call_data;    /* data handle used in current call */
  str...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `using`

```
 * Sessionid mutex must be locked (see Curl_ssl_sessionid_lock).
 * Call takes ownership of `ssl_sessionid`, using `sessionid_free_cb`
 * to deallocat...
```

[↑ Back to docs](vtls_int_h_docs.md)


## V

### `values`

```

/* see https://www.iana.org/assignments/tls-extensiontype-values/ */
#define ALPN_HTTP_1_1_LENGTH 8
```

[↑ Back to docs](vtls_int_h_docs.md)

### `version`

```

  size_t (*version)(char *buffer, size_t size);
  int (*check_cxn)(struct Curl_cfilter *cf, struct Curl_easy *data);
```

[↑ Back to docs](vtls_int_h_docs.md)

### `versions`

```

#include "openssl.h"        /* OpenSSL versions */
#include "gtls.h"           /* GnuTLS versions */
```

[↑ Back to docs](vtls_int_h_docs.md)

### `very`

```
/* Set a TLS session ID for `peer`. Replaces an existing session ID if
 * not already the very same.
 * Sessionid mutex must be locked (see Curl_ssl_s...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `void`

```
  const struct alpn_spec *alpn;     /* ALPN to use or NULL for none */
  void *backend;                    /* vtls backend specific props */
  struct ...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `vtls`

```
  const struct alpn_spec *alpn;     /* ALPN to use or NULL for none */
  void *backend;                    /* vtls backend specific props */
  struct ...
```

[↑ Back to docs](vtls_int_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vtls_int_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vtls_int_h_docs.md)

### `when`

```
  struct cf_call_data call_data;    /* data handle used in current call */
  struct curltime handshake_done;   /* time when handshake finished */
  ss...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vtls_int_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `with`

```
 * Caller must ensure that it has properly shared ownership of this sessionid
 * object with cache (e.g. incrementing refcount on success)
 */
```

[↑ Back to docs](vtls_int_h_docs.md)

### `wolfssl`

```
#include "gtls.h"           /* GnuTLS versions */
#include "wolfssl.h"        /* wolfSSL versions */
#include "schannel.h"       /* Schannel SSPI vers...
```

[↑ Back to docs](vtls_int_h_docs.md)

### `www`

```

/* see https://www.iana.org/assignments/tls-extensiontype-values/ */
#define ALPN_HTTP_1_1_LENGTH 8
```

[↑ Back to docs](vtls_int_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vtls_int_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vtls_int_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
