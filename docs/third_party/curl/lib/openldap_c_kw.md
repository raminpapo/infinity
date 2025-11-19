# Keywords Index: openldap.c

**Source:** `third_party/curl/lib/openldap.c`
**Total Keywords:** 500

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](openldap_c_docs.md)

### `AUTH`

```
  LDAP_SUCCESS,               /* Code to receive upon authentication success */
  SASL_AUTH_NONE,             /* Default mechanisms */
  0            ...
```

[↑ Back to docs](openldap_c_docs.md)

### `abandon`

```
    default:
      li->msgid = 0;                      /* Nothing to abandon upon error. */
      if(rc < 0) {
```

[↑ Back to docs](openldap_c_docs.md)

### `according`

```

  /* Handle response message according to current state. */
  switch(li->state) {
```

[↑ Back to docs](openldap_c_docs.md)

### `all`

```
 * might be required for compilation and runtime. In order to use ancient
 * OpenLDAP library versions, USE_OPENLDAP shall not be defined.
 */
```

[↑ Back to docs](openldap_c_docs.md)

### `already`

```

/* We do not need to do anything because libcurl does it already */
static int
```

[↑ Back to docs](openldap_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `ancient`

```
 * When USE_OPENLDAP is defined a recent version of the OpenLDAP library
 * might be required for compilation and runtime. In order to use ancient
 * ...
```

[↑ Back to docs](openldap_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](openldap_c_docs.md)

### `anonymous`

```

  /* Force bind even if anonymous bind is not needed in protocol version 3
     to detect missing version 3 support. */
```

[↑ Back to docs](openldap_c_docs.md)

### `anything`

```

/* We do not need to do anything because libcurl does it already */
static int
```

[↑ Back to docs](openldap_c_docs.md)

### `aprintf`

```

  hosturl = aprintf("%s://%s%s%s:%d",
                    conn->handler->scheme,
```

[↑ Back to docs](openldap_c_docs.md)

### `aptr`

```

  if(data->state.aptr.user) {
    binddn = conn->user;
```

[↑ Back to docs](openldap_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](openldap_c_docs.md)

### `arg`

```
static int
ldapsb_tls_setup(Sockbuf_IO_Desc *sbiod, void *arg)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `attach`

```
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,                            /* attach connection */
  PORT_LDAP,           ...
```

[↑ Back to docs](openldap_c_docs.md)

### `attributes`

```
    "bad host or port",
    "bad or missing attributes",
    "bad or missing scope",
```

[↑ Back to docs](openldap_c_docs.md)

### `authentication`

```
  OLDAP_TLS,            /* Performing TLS handshake. */
  OLDAP_MECHS,          /* Get SASL authentication mechanisms. */
  OLDAP_SASL,           /* S...
```

[↑ Back to docs](openldap_c_docs.md)

### `authmechs`

```
          if(bvals[i].bv_len == llen)
            li->sasl.authmechs |= mech;
        }
```

[↑ Back to docs](openldap_c_docs.md)

### `authused`

```
    }
    Curl_sasl_cleanup(conn, li->sasl.authused);
    conn->proto.ldapc = NULL;
```

[↑ Back to docs](openldap_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](openldap_c_docs.md)


## B

### `BIND`

```
  OLDAP_SASL,           /* SASL binding reply. */
  OLDAP_BIND,           /* Simple bind reply. */
  OLDAP_BINDV2,         /* Simple bind reply in pro...
```

[↑ Back to docs](openldap_c_docs.md)

### `BINDV2`

```
  OLDAP_BIND,           /* Simple bind reply. */
  OLDAP_BINDV2,         /* Simple bind reply in protocol version 2. */
  OLDAP_LAST            /* Nev...
```

[↑ Back to docs](openldap_c_docs.md)

### `BerElement`

```
  int rc;
  BerElement *ber = NULL;
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](openldap_c_docs.md)

### `Binary`

```

          /* Binary value, encode to base64. */
          if(bvals[i].bv_len)
```

[↑ Back to docs](openldap_c_docs.md)

### `bad`

```
    "out of memory",
    "bad parameter",
    "unrecognized scheme",
```

[↑ Back to docs](openldap_c_docs.md)

### `base64`

```
#include "curl_ldap.h"
#include "curl_base64.h"
#include "cfilters.h"
```

[↑ Back to docs](openldap_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](openldap_c_docs.md)

### `because`

```

/* We do not need to do anything because libcurl does it already */
static int
```

[↑ Back to docs](openldap_c_docs.md)

### `ber`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Howard Chu, <hyc@openldap.org>
```

[↑ Back to docs](openldap_c_docs.md)

### `ber_bvfree`

```
  if(li->servercred)
    ber_bvfree(li->servercred);
  return result;
```

[↑ Back to docs](openldap_c_docs.md)

### `ber_free`

```
    }
    ber_free(ber, 0);
    break;
```

[↑ Back to docs](openldap_c_docs.md)

### `ber_len_t`

```
static ber_slen_t
ldapsb_tls_read(Sockbuf_IO_Desc *sbiod, void *buf, ber_len_t len)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `ber_memfree`

```
        }
        ber_memfree(bvals);
      }
```

[↑ Back to docs](openldap_c_docs.md)

### `ber_slen_t`

```

static ber_slen_t
ldapsb_tls_read(Sockbuf_IO_Desc *sbiod, void *buf, ber_len_t len)
```

[↑ Back to docs](openldap_c_docs.md)

### `ber_sockbuf_add_io`

```
      ldap_get_option(li->ld, LDAP_OPT_SOCKBUF, &sb);
      ber_sockbuf_add_io(sb, &ldapsb_tls, LBER_SBIOD_LEVEL_TRANSPORT, data);
      li->recv = co...
```

[↑ Back to docs](openldap_c_docs.md)

### `ber_socket_t`

```
extern int ldap_pvt_url_scheme2proto(const char *);
extern int ldap_init_fd(ber_socket_t fd, int proto, const char *url,
                        LDAP ...
```

[↑ Back to docs](openldap_c_docs.md)

### `berval`

```
  Curl_send *send;
  struct berval *servercred; /* SASL data from server. */
  ldapstate state;           /* Current machine state. */
```

[↑ Back to docs](openldap_c_docs.md)

### `binary`

```
  struct berval bv, *bvals;
  int binary = 0;
  CURLcode result = CURLE_AGAIN;
```

[↑ Back to docs](openldap_c_docs.md)

### `bind`

```
  OLDAP_MECHS,          /* Get SASL authentication mechanisms. */
  OLDAP_SASL,           /* SASL binding reply. */
  OLDAP_BIND,           /* Simple ...
```

[↑ Back to docs](openldap_c_docs.md)

### `binddn`

```
  struct ldapconninfo *li = conn->proto.ldapc;
  char *binddn = NULL;
  struct berval passwd;
```

[↑ Back to docs](openldap_c_docs.md)

### `binding`

```
  OLDAP_MECHS,          /* Get SASL authentication mechanisms. */
  OLDAP_SASL,           /* SASL binding reply. */
  OLDAP_BIND,           /* Simple ...
```

[↑ Back to docs](openldap_c_docs.md)

### `binval`

```
      for(i = 0; bvals[i].bv_val != NULL; i++) {
        int binval = 0;

```

[↑ Back to docs](openldap_c_docs.md)

### `bits`

```
    /* Clear the TLS upgraded flag */
    conn->bits.tls_upgraded = FALSE;

```

[↑ Back to docs](openldap_c_docs.md)

### `bool`

```
                                       struct connectdata *conn);
static CURLcode oldap_do(struct Curl_easy *data, bool *done);
static CURLcode oldap_...
```

[↑ Back to docs](openldap_c_docs.md)

### `break`

```
    result = CURLE_OUT_OF_MEMORY;
    break;
  case LDAP_INVALID_CREDENTIALS:
```

[↑ Back to docs](openldap_c_docs.md)

### `buf`

```
static CURLcode oldap_perform_auth(struct Curl_easy *data, const char *mech,
                                   const struct bufref *initresp);
static...
```

[↑ Back to docs](openldap_c_docs.md)

### `buffer`

```
/*
 * Get the SASL authentication challenge from the server credential buffer.
 */
```

[↑ Back to docs](openldap_c_docs.md)

### `bufref`

```
static CURLcode oldap_perform_auth(struct Curl_easy *data, const char *mech,
                                   const struct bufref *initresp);
static...
```

[↑ Back to docs](openldap_c_docs.md)

### `built`

```
 * Notice that USE_OPENLDAP is only a source code selection switch. When
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
 *...
```

[↑ Back to docs](openldap_c_docs.md)

### `bv_len`

```
    return CURLE_WEIRD_SERVER_REPLY;
  Curl_bufref_set(out, servercred->bv_val, servercred->bv_len, NULL);
  return CURLE_OK;
```

[↑ Back to docs](openldap_c_docs.md)

### `bv_val`

```

  if(!servercred || !servercred->bv_val)
    return CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](openldap_c_docs.md)

### `bvals`

```
  CURLcode result = CURLE_OK;
  struct berval bv, *bvals;

```

[↑ Back to docs](openldap_c_docs.md)

### `bytecount`

```
    case LDAP_SUCCESS:
      data->req.size = data->req.bytecount;
      break;
```

[↑ Back to docs](openldap_c_docs.md)


## C

### `CLIENTWRITE_BODY`

```
      plen--;
    result = Curl_client_write(data, CLIENTWRITE_BODY, (char *) prefix, plen);
  }
```

[↑ Back to docs](openldap_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](openldap_c_docs.md)

### `CURLE_AGAIN`

```
  int binary = 0;
  CURLcode result = CURLE_AGAIN;
  int code;
```

[↑ Back to docs](openldap_c_docs.md)

### `CURLE_BAD_CONTENT_ENCODING`

```
    if(rc < 0)
      return oldap_map_error(rc, CURLE_BAD_CONTENT_ENCODING);
    for(rc = ldap_get_attribute_ber(li->ld, msg, ber, &bv, &bvals);
```

[↑ Back to docs](openldap_c_docs.md)

### `CURLE_COULDNT_CONNECT`

```
    free(hosturl);
    return CURLE_COULDNT_CONNECT;
  }
```

[↑ Back to docs](openldap_c_docs.md)

### `CURLE_LDAP_CANNOT_BIND`

```
  if(rc != LDAP_SUCCESS)
    result = oldap_map_error(rc, CURLE_LDAP_CANNOT_BIND);
  return result;
```

[↑ Back to docs](openldap_c_docs.md)

### `CURLE_LDAP_SEARCH_FAILED`

```
      failf(data, "LDAP local: ldap_search_ext %s", ldap_err2string(rc));
      result = CURLE_LDAP_SEARCH_FAILED;
    }
```

[↑ Back to docs](openldap_c_docs.md)

### `CURLE_LOGIN_DENIED`

```
  case LDAP_INVALID_CREDENTIALS:
    result = CURLE_LOGIN_DENIED;
    break;
```

[↑ Back to docs](openldap_c_docs.md)

### `CURLE_OK`

```
{
  CURLcode result = CURLE_OK;
  int rc = LDAP_URL_ERR_BADURL;
```

[↑ Back to docs](openldap_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  case LDAP_NO_MEMORY:
    result = CURLE_OUT_OF_MEMORY;
    break;
```

[↑ Back to docs](openldap_c_docs.md)

### `CURLE_RECV_ERROR`

```
    failf(data, "LDAP local: search ldap_result %s", ldap_err2string(rc));
    result = CURLE_RECV_ERROR;
  }
```

[↑ Back to docs](openldap_c_docs.md)

### `CURLE_REMOTE_ACCESS_DENIED`

```
  case LDAP_INSUFFICIENT_ACCESS:
    result = CURLE_REMOTE_ACCESS_DENIED;
    break;
```

[↑ Back to docs](openldap_c_docs.md)

### `CURLE_SEND_ERROR`

```
      struct ldapconninfo *li = conn->proto.ldapc;
      CURLcode err = CURLE_SEND_ERROR;
      ret = (li->send)(data, FIRSTSOCKET, buf, len, &err);
```

[↑ Back to docs](openldap_c_docs.md)

### `CURLE_SETOPT_OPTION_SYNTAX`

```
    else
      result = CURLE_SETOPT_OPTION_SYNTAX;

```

[↑ Back to docs](openldap_c_docs.md)

### `CURLE_UNSUPPORTED_PROTOCOL`

```
  case LDAP_PROTOCOL_ERROR:
    result = CURLE_UNSUPPORTED_PROTOCOL;
    break;
```

[↑ Back to docs](openldap_c_docs.md)

### `CURLE_URL_MALFORMAT`

```

    result = rc == LDAP_URL_ERR_MEM? CURLE_OUT_OF_MEMORY: CURLE_URL_MALFORMAT;
    rc -= LDAP_URL_SUCCESS;
```

[↑ Back to docs](openldap_c_docs.md)

### `CURLE_USE_SSL_FAILED`

```
  else
    result = oldap_map_error(rc, CURLE_USE_SSL_FAILED);
  return result;
```

[↑ Back to docs](openldap_c_docs.md)

### `CURLE_WEIRD_SERVER_REPLY`

```
  if(!servercred || !servercred->bv_val)
    return CURLE_WEIRD_SERVER_REPLY;
  Curl_bufref_set(out, servercred->bv_val, servercred->bv_len, NULL);
```

[↑ Back to docs](openldap_c_docs.md)

### `CURLPROTO_LDAP`

```
  PORT_LDAP,                            /* defport */
  CURLPROTO_LDAP,                       /* protocol */
  CURLPROTO_LDAP,                       /...
```

[↑ Back to docs](openldap_c_docs.md)

### `CURLPROTO_LDAPS`

```
  PORT_LDAPS,                           /* defport */
  CURLPROTO_LDAPS,                      /* protocol */
  CURLPROTO_LDAP,                       /...
```

[↑ Back to docs](openldap_c_docs.md)

### `CURLUSESSL_TRY`

```

    if(!result || data->set.use_ssl != CURLUSESSL_TRY)
      return result;
```

[↑ Back to docs](openldap_c_docs.md)

### `CURL_DISABLE_LDAP`

```

#if !defined(CURL_DISABLE_LDAP) && defined(USE_OPENLDAP)

```

[↑ Back to docs](openldap_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```

#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* for debug purposes */
```

[↑ Back to docs](openldap_c_docs.md)

### `CURL_OPENLDAP_DEBUG`

```
 */
/* #define CURL_OPENLDAP_DEBUG */

```

[↑ Back to docs](openldap_c_docs.md)

### `CURL_OPENLDAP_TRACE`

```
 * Uncommenting this will enable the built-in debug logging of the openldap
 * library. The debug log level can be set using the CURL_OPENLDAP_TRACE
 ...
```

[↑ Back to docs](openldap_c_docs.md)

### `CURL_XFER_RECV`

```
        data->req.p.ldap = lr;
        Curl_xfer_setup1(data, CURL_XFER_RECV, -1, FALSE);
        *done = TRUE;
```

[↑ Back to docs](openldap_c_docs.md)

### `CURLcode`

```

static CURLcode oldap_setup_connection(struct Curl_easy *data,
                                       struct connectdata *conn);
```

[↑ Back to docs](openldap_c_docs.md)

### `Cannot`

```
  if(rc) {
    failf(data, "LDAP local: Cannot connect to %s, %s",
          hosturl, ldap_err2string(rc));
```

[↑ Back to docs](openldap_c_docs.md)

### `Chu`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Howard Chu, <hyc@openldap.org>
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `Clear`

```

    /* Clear the TLS upgraded flag */
    conn->bits.tls_upgraded = FALSE;
```

[↑ Back to docs](openldap_c_docs.md)

### `Code`

```
  0,                          /* Maximum initial response length (no max) */
  LDAP_SASL_BIND_IN_PROGRESS, /* Code received when continuation is expec...
```

[↑ Back to docs](openldap_c_docs.md)

### `Configuration`

```
  SASL_AUTH_NONE,             /* Default mechanisms */
  0                           /* Configuration flags */
};
```

[↑ Back to docs](openldap_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Howard Chu, <hyc@openldap.org>
```

[↑ Back to docs](openldap_c_docs.md)

### `Curl_base64_encode`

```
          if(bvals[i].bv_len)
            result = Curl_base64_encode(bvals[i].bv_val, bvals[i].bv_len,
                                        &val_b...
```

[↑ Back to docs](openldap_c_docs.md)

### `Curl_bufref_len`

```
  cred.bv_val = (char *) Curl_bufref_ptr(initresp);
  cred.bv_len = Curl_bufref_len(initresp);
  if(!cred.bv_val)
```

[↑ Back to docs](openldap_c_docs.md)

### `Curl_bufref_ptr`

```

  cred.bv_val = (char *) Curl_bufref_ptr(initresp);
  cred.bv_len = Curl_bufref_len(initresp);
```

[↑ Back to docs](openldap_c_docs.md)

### `Curl_bufref_set`

```
    return CURLE_WEIRD_SERVER_REPLY;
  Curl_bufref_set(out, servercred->bv_val, servercred->bv_len, NULL);
  return CURLE_OK;
```

[↑ Back to docs](openldap_c_docs.md)

### `Curl_client_write`

```
      plen--;
    result = Curl_client_write(data, CLIENTWRITE_BODY, (char *) prefix, plen);
  }
```

[↑ Back to docs](openldap_c_docs.md)

### `Curl_conn_connect`

```

  result = Curl_conn_connect(data, FIRSTSOCKET, FALSE, &ssldone);
  if(!result) {
```

[↑ Back to docs](openldap_c_docs.md)

### `Curl_conn_data_pending`

```
    struct Curl_easy *data = sbiod->sbiod_pvt;
    return Curl_conn_data_pending(data, FIRSTSOCKET);
  }
```

[↑ Back to docs](openldap_c_docs.md)

### `Curl_easy`

```

static CURLcode oldap_setup_connection(struct Curl_easy *data,
                                       struct connectdata *conn);
```

[↑ Back to docs](openldap_c_docs.md)

### `Curl_handler`

```

const struct Curl_handler Curl_handler_ldap = {
  "ldap",                               /* scheme */
```

[↑ Back to docs](openldap_c_docs.md)

### `Curl_handler_ldap`

```

const struct Curl_handler Curl_handler_ldap = {
  "ldap",                               /* scheme */
```

[↑ Back to docs](openldap_c_docs.md)

### `Curl_handler_ldaps`

```

const struct Curl_handler Curl_handler_ldaps = {
  "ldaps",                              /* scheme */
```

[↑ Back to docs](openldap_c_docs.md)

### `Curl_recv`

```

static Curl_recv oldap_recv;

```

[↑ Back to docs](openldap_c_docs.md)

### `Curl_sasl_can_authenticate`

```
    case LDAP_NO_RESULTS_RETURNED:
      if(Curl_sasl_can_authenticate(&li->sasl, data))
        result = oldap_perform_sasl(data);
```

[↑ Back to docs](openldap_c_docs.md)

### `Curl_sasl_cleanup`

```
    }
    Curl_sasl_cleanup(conn, li->sasl.authused);
    conn->proto.ldapc = NULL;
```

[↑ Back to docs](openldap_c_docs.md)

### `Curl_sasl_continue`

```
  else {
    result = Curl_sasl_continue(&li->sasl, data, code, &progress);
    if(!result && progress != SASL_INPROGRESS)
```

[↑ Back to docs](openldap_c_docs.md)

### `Curl_sasl_decode_mech`

```
          size_t llen;
          unsigned short mech = Curl_sasl_decode_mech((char *) bvals[i].bv_val,
                                               ...
```

[↑ Back to docs](openldap_c_docs.md)

### `Curl_sasl_init`

```
    /* Initialize the SASL storage */
    Curl_sasl_init(&li->sasl, data, &saslldap);

```

[↑ Back to docs](openldap_c_docs.md)

### `Curl_sasl_parse_url_auth_option`

```
    if(checkprefix("AUTH=", key))
      result = Curl_sasl_parse_url_auth_option(&li->sasl, value, ptr - value);
    else
```

[↑ Back to docs](openldap_c_docs.md)

### `Curl_sasl_start`

```
  struct ldapconninfo *li = data->conn->proto.ldapc;
  CURLcode result = Curl_sasl_start(&li->sasl, data, TRUE, &progress);

```

[↑ Back to docs](openldap_c_docs.md)

### `Curl_send`

```
  Curl_recv *recv;           /* For stacking SSL handler */
  Curl_send *send;
  struct berval *servercred; /* SASL data from server. */
```

[↑ Back to docs](openldap_c_docs.md)

### `Curl_ssl_cfilter_add`

```
    }
    result = Curl_ssl_cfilter_add(data, conn, FIRSTSOCKET);
    if(result)
```

[↑ Back to docs](openldap_c_docs.md)

### `Curl_xfer_setup1`

```
        data->req.p.ldap = lr;
        Curl_xfer_setup1(data, CURL_XFER_RECV, -1, FALSE);
        *done = TRUE;
```

[↑ Back to docs](openldap_c_docs.md)

### `Current`

```
  struct berval *servercred; /* SASL data from server. */
  ldapstate state;           /* Current machine state. */
  int proto;                 /* LD...
```

[↑ Back to docs](openldap_c_docs.md)

### `calloc`

```
  DEBUGASSERT(!conn->proto.ldapc);
  li = calloc(1, sizeof(struct ldapconninfo));
  if(!li)
```

[↑ Back to docs](openldap_c_docs.md)

### `can`

```
 * Uncommenting this will enable the built-in debug logging of the openldap
 * library. The debug log level can be set using the CURL_OPENLDAP_TRACE
 ...
```

[↑ Back to docs](openldap_c_docs.md)

### `cancellation`

```
  oldap_continue_auth,        /* Send authentication continuation */
  oldap_cancel_auth,          /* Send authentication cancellation */
  oldap_get_...
```

[↑ Back to docs](openldap_c_docs.md)

### `case`

```
#include "curl_sasl.h"
#include "strcase.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](openldap_c_docs.md)

### `cfilters`

```
#include "curl_base64.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](openldap_c_docs.md)

### `challenge`

```
/*
 * Get the SASL authentication challenge from the server credential buffer.
 */
```

[↑ Back to docs](openldap_c_docs.md)

### `change`

```
 *
 * This is the ONLY way to change LDAP state!
 */
```

[↑ Back to docs](openldap_c_docs.md)

### `char`

```
#ifndef _LDAP_PVT_H
extern int ldap_pvt_url_scheme2proto(const char *);
extern int ldap_init_fd(ber_socket_t fd, int proto, const char *url,
```

[↑ Back to docs](openldap_c_docs.md)

### `characters`

```
          else {
            /* check for unprintable characters */
            unsigned int j;
```

[↑ Back to docs](openldap_c_docs.md)

### `chase`

```

  /* Do not chase referrals. */
  ldap_set_option(li->ld, LDAP_OPT_REFERRALS, LDAP_OPT_OFF);
```

[↑ Back to docs](openldap_c_docs.md)

### `check`

```
  ZERO_NULL,                            /* write_resp_hd */
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,               ...
```

[↑ Back to docs](openldap_c_docs.md)

### `checkprefix`

```

    if(checkprefix("AUTH=", key))
      result = Curl_sasl_parse_url_auth_option(&li->sasl, value, ptr - value);
```

[↑ Back to docs](openldap_c_docs.md)

### `client_write`

```

static CURLcode client_write(struct Curl_easy *data,
                             const char *prefix, size_t plen,
```

[↑ Back to docs](openldap_c_docs.md)

### `code`

```
/*
 * Notice that USE_OPENLDAP is only a source code selection switch. When
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
```

[↑ Back to docs](openldap_c_docs.md)

### `codes`

```

/* Map some particular LDAP error codes to CURLcode values. */
static CURLcode oldap_map_error(int rc, CURLcode result)
```

[↑ Back to docs](openldap_c_docs.md)

### `command`

```
  "ldap",                     /* The service name */
  oldap_perform_auth,         /* Send authentication command */
  oldap_continue_auth,        /* ...
```

[↑ Back to docs](openldap_c_docs.md)

### `compilation`

```
 * When USE_OPENLDAP is defined a recent version of the OpenLDAP library
 * might be required for compilation and runtime. In order to use ancient
 * ...
```

[↑ Back to docs](openldap_c_docs.md)

### `compiled`

```
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
 * gets compiled is the code from openldap.c, otherwise the code that gets
...
```

[↑ Back to docs](openldap_c_docs.md)

### `conn`

```
#include "cfilters.h"
#include "connect.h"
#include "curl_sasl.h"
```

[↑ Back to docs](openldap_c_docs.md)

### `connect`

```
#include "cfilters.h"
#include "connect.h"
#include "curl_sasl.h"
```

[↑ Back to docs](openldap_c_docs.md)

### `connect_it`

```
  ZERO_NULL,                            /* do_more */
  oldap_connect,                        /* connect_it */
  oldap_connecting,                    ...
```

[↑ Back to docs](openldap_c_docs.md)

### `connectdata`

```
static CURLcode oldap_setup_connection(struct Curl_easy *data,
                                       struct connectdata *conn);
static CURLcode oldap...
```

[↑ Back to docs](openldap_c_docs.md)

### `connecting`

```
static CURLcode oldap_connect(struct Curl_easy *data, bool *done);
static CURLcode oldap_connecting(struct Curl_easy *data, bool *done);
static CURLco...
```

[↑ Back to docs](openldap_c_docs.md)

### `connection`

```

static CURLcode oldap_setup_connection(struct Curl_easy *data,
                                       struct connectdata *conn);
```

[↑ Back to docs](openldap_c_docs.md)

### `connection_check`

```
  ZERO_NULL,                            /* write_resp_hd */
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,               ...
```

[↑ Back to docs](openldap_c_docs.md)

### `connkeep`

```

  connkeep(conn, "OpenLDAP do");

```

[↑ Back to docs](openldap_c_docs.md)

### `const`

```
#ifndef _LDAP_PVT_H
extern int ldap_pvt_url_scheme2proto(const char *);
extern int ldap_init_fd(ber_socket_t fd, int proto, const char *url,
```

[↑ Back to docs](openldap_c_docs.md)

### `continuation`

```
  oldap_perform_auth,         /* Send authentication command */
  oldap_continue_auth,        /* Send authentication continuation */
  oldap_cancel_au...
```

[↑ Back to docs](openldap_c_docs.md)

### `continue`

```
                                   const struct bufref *initresp);
static CURLcode oldap_continue_auth(struct Curl_easy *data, const char *mech,
     ...
```

[↑ Back to docs](openldap_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](openldap_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `cred`

```
  Curl_send *send;
  struct berval *servercred; /* SASL data from server. */
  ldapstate state;           /* Current machine state. */
```

[↑ Back to docs](openldap_c_docs.md)

### `credential`

```
/*
 * Get the SASL authentication challenge from the server credential buffer.
 */
```

[↑ Back to docs](openldap_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `curl_base64`

```
#include "curl_ldap.h"
#include "curl_base64.h"
#include "cfilters.h"
```

[↑ Back to docs](openldap_c_docs.md)

### `curl_ldap`

```
#include "transfer.h"
#include "curl_ldap.h"
#include "curl_base64.h"
```

[↑ Back to docs](openldap_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](openldap_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](openldap_c_docs.md)

### `curl_sasl`

```
#include "connect.h"
#include "curl_sasl.h"
#include "strcase.h"
```

[↑ Back to docs](openldap_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](openldap_c_docs.md)

### `current`

```

  /* Handle response message according to current state. */
  switch(li->state) {
```

[↑ Back to docs](openldap_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(!conn->proto.ldapc);
  li = calloc(1, sizeof(struct ldapconninfo));
```

[↑ Back to docs](openldap_c_docs.md)

### `DEBUGBUILD`

```

#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* for debug purposes */
```

[↑ Back to docs](openldap_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Howard Chu, <hyc@openldap.org>
```

[↑ Back to docs](openldap_c_docs.md)

### `Default`

```
  LDAP_SUCCESS,               /* Code to receive upon authentication success */
  SASL_AUTH_NONE,             /* Default mechanisms */
  0            ...
```

[↑ Back to docs](openldap_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Howard Chu, <hyc@openldap.org>
```

[↑ Back to docs](openldap_c_docs.md)

### `data`

```

#include "urldata.h"
#include <curl/curl.h>
```

[↑ Back to docs](openldap_c_docs.md)

### `dead`

```
static CURLcode oldap_disconnect(struct Curl_easy *data,
                                 struct connectdata *conn, bool dead);

```

[↑ Back to docs](openldap_c_docs.md)

### `dead_connection`

```
                                 struct connectdata *conn,
                                 bool dead_connection)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `debug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](openldap_c_docs.md)

### `default`

```
      break;
    default:
      result = oldap_map_error(code, CURLE_LOGIN_DENIED);
```

[↑ Back to docs](openldap_c_docs.md)

### `define`

```

#if !defined(CURL_DISABLE_LDAP) && defined(USE_OPENLDAP)

```

[↑ Back to docs](openldap_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_LDAP) && defined(USE_OPENLDAP)

```

[↑ Back to docs](openldap_c_docs.md)

### `defport`

```
  ZERO_NULL,                            /* attach connection */
  PORT_LDAP,                            /* defport */
  CURLPROTO_LDAP,               ...
```

[↑ Back to docs](openldap_c_docs.md)

### `delimiter`

```
    "unrecognized scheme",
    "unbalanced delimiter",
    "bad URL",
```

[↑ Back to docs](openldap_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](openldap_c_docs.md)

### `detect`

```
  /* Force bind even if anonymous bind is not needed in protocol version 3
     to detect missing version 3 support. */
  return oldap_perform_bind(da...
```

[↑ Back to docs](openldap_c_docs.md)

### `disconnect`

```
static CURLcode oldap_connecting(struct Curl_easy *data, bool *done);
static CURLcode oldap_disconnect(struct Curl_easy *data,
                       ...
```

[↑ Back to docs](openldap_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](openldap_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](openldap_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](openldap_c_docs.md)

### `do_it`

```
  oldap_setup_connection,               /* setup_connection */
  oldap_do,                             /* do_it */
  oldap_done,                      ...
```

[↑ Back to docs](openldap_c_docs.md)

### `do_more`

```
  oldap_done,                           /* done */
  ZERO_NULL,                            /* do_more */
  oldap_connect,                        /* co...
```

[↑ Back to docs](openldap_c_docs.md)

### `do_trace`

```
#ifdef CURL_OPENLDAP_DEBUG
  static int do_trace = -1;
#endif
```

[↑ Back to docs](openldap_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `does`

```

/* We do not need to do anything because libcurl does it already */
static int
```

[↑ Back to docs](openldap_c_docs.md)

### `doing`

```
  oldap_connecting,                     /* connecting */
  ZERO_NULL,                            /* doing */
  ZERO_NULL,                            /...
```

[↑ Back to docs](openldap_c_docs.md)

### `doing_getsock`

```
  ZERO_NULL,                            /* proto_getsock */
  ZERO_NULL,                            /* doing_getsock */
  ZERO_NULL,                  ...
```

[↑ Back to docs](openldap_c_docs.md)

### `domore_getsock`

```
  ZERO_NULL,                            /* doing_getsock */
  ZERO_NULL,                            /* domore_getsock */
  ZERO_NULL,                 ...
```

[↑ Back to docs](openldap_c_docs.md)

### `done`

```
                                       struct connectdata *conn);
static CURLcode oldap_do(struct Curl_easy *data, bool *done);
static CURLcode oldap_...
```

[↑ Back to docs](openldap_c_docs.md)

### `drop`

```
    /* If we have a zero-length value and the prefix ends with a space
       separator, drop the latter. */
    if(!len && plen && prefix[plen - 1] =...
```

[↑ Back to docs](openldap_c_docs.md)


## E

### `EWOULDBLOCK`

```
      if(ret < 0 && err == CURLE_AGAIN) {
        SET_SOCKERRNO(EWOULDBLOCK);
      }
```

[↑ Back to docs](openldap_c_docs.md)

### `Early`

```

  /* Early URL syntax check. */
  result = oldap_url_parse(data, &lud);
```

[↑ Back to docs](openldap_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `else`

```
      result = Curl_sasl_parse_url_auth_option(&li->sasl, value, ptr - value);
    else
      result = CURLE_SETOPT_OPTION_SYNTAX;
```

[↑ Back to docs](openldap_c_docs.md)

### `enable`

```
/*
 * Uncommenting this will enable the built-in debug logging of the openldap
 * library. The debug log level can be set using the CURL_OPENLDAP_TRAC...
```

[↑ Back to docs](openldap_c_docs.md)

### `encode`

```

          /* Binary value, encode to base64. */
          if(bvals[i].bv_len)
```

[↑ Back to docs](openldap_c_docs.md)

### `endif`

```
                        LDAP **ld);
#endif

```

[↑ Back to docs](openldap_c_docs.md)

### `ends`

```
/*
 * Sends an initial SASL bind request to the server.
 */
```

[↑ Back to docs](openldap_c_docs.md)

### `entries`

```
    case LDAP_SIZELIMIT_EXCEEDED:
      infof(data, "There are more than %d entries", lr->nument);
      FALLTHROUGH();
```

[↑ Back to docs](openldap_c_docs.md)

### `enum`

```
/* Machine states. */
typedef enum {
  OLDAP_STOP,           /* Do nothing state, stops the state machine */
```

[↑ Back to docs](openldap_c_docs.md)

### `env`

```
 * library. The debug log level can be set using the CURL_OPENLDAP_TRACE
 * environment variable. The debug output is written to stderr.
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `environment`

```
 * library. The debug log level can be set using the CURL_OPENLDAP_TRACE
 * environment variable. The debug output is written to stderr.
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `err`

```
 * library. The debug log level can be set using the CURL_OPENLDAP_TRACE
 * environment variable. The debug output is written to stderr.
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `error`

```

/* Map some particular LDAP error codes to CURLcode values. */
static CURLcode oldap_map_error(int rc, CURLcode result)
```

[↑ Back to docs](openldap_c_docs.md)

### `even`

```

  /* Force bind even if anonymous bind is not needed in protocol version 3
     to detect missing version 3 support. */
```

[↑ Back to docs](openldap_c_docs.md)

### `example`

```
 *
 * For example, use CURL_OPENLDAP_TRACE=0 for no debug,
 * CURL_OPENLDAP_TRACE=2 for LDAP_DEBUG_CONSTRUCT messages only,
```

[↑ Back to docs](openldap_c_docs.md)

### `expected`

```
  0,                          /* Maximum initial response length (no max) */
  LDAP_SASL_BIND_IN_PROGRESS, /* Code received when continuation is expec...
```

[↑ Back to docs](openldap_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `extensions`

```
    "bad or missing filter",
    "bad or missing extensions"
  };
```

[↑ Back to docs](openldap_c_docs.md)

### `extern`

```
#ifndef _LDAP_PVT_H
extern int ldap_pvt_url_scheme2proto(const char *);
extern int ldap_init_fd(ber_socket_t fd, int proto, const char *url,
```

[↑ Back to docs](openldap_c_docs.md)


## F

### `FALLTHROUGH`

```
      infof(data, "Too many authentication mechanisms\n");
      FALLTHROUGH();
    case LDAP_SUCCESS:
```

[↑ Back to docs](openldap_c_docs.md)

### `FALSE`

```

  result = Curl_conn_connect(data, FIRSTSOCKET, FALSE, &ssldone);
  if(!result) {
```

[↑ Back to docs](openldap_c_docs.md)

### `FIRSTSOCKET`

```

  result = Curl_conn_connect(data, FIRSTSOCKET, FALSE, &ssldone);
  if(!result) {
```

[↑ Back to docs](openldap_c_docs.md)

### `For`

```
 *
 * For example, use CURL_OPENLDAP_TRACE=0 for no debug,
 * CURL_OPENLDAP_TRACE=2 for LDAP_DEBUG_CONSTRUCT messages only,
```

[↑ Back to docs](openldap_c_docs.md)

### `Force`

```

  /* Force bind even if anonymous bind is not needed in protocol version 3
     to detect missing version 3 support. */
```

[↑ Back to docs](openldap_c_docs.md)

### `failed`

```
    default:
      failf(data, "LDAP remote: search failed %s %s", ldap_err2string(code),
            info ? info : "");
```

[↑ Back to docs](openldap_c_docs.md)

### `failf`

```
      msg = url_errs[rc];
    failf(data, "LDAP local: %s", msg);
  }
```

[↑ Back to docs](openldap_c_docs.md)

### `fallback`

```

    /* If protocol version 3 is not supported, fallback to version 2. */
    if(code == LDAP_PROTOCOL_ERROR && li->state != OLDAP_BINDV2 &&
```

[↑ Back to docs](openldap_c_docs.md)

### `family`

```
  CURLPROTO_LDAP,                       /* protocol */
  CURLPROTO_LDAP,                       /* family */
  PROTOPT_NONE                          /*...
```

[↑ Back to docs](openldap_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](openldap_c_docs.md)

### `files`

```
#include "strcase.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](openldap_c_docs.md)

### `filter`

```
#include "curl_base64.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](openldap_c_docs.md)

### `first`

```

  /* Try version 3 first. */
  ldap_set_option(li->ld, LDAP_OPT_PROTOCOL_VERSION, &version);
```

[↑ Back to docs](openldap_c_docs.md)

### `flag`

```
 *
 * The library supports the following debug flags:
 * LDAP_DEBUG_NONE         0x0000
```

[↑ Back to docs](openldap_c_docs.md)

### `flags`

```
 *
 * The library supports the following debug flags:
 * LDAP_DEBUG_NONE         0x0000
```

[↑ Back to docs](openldap_c_docs.md)

### `following`

```
 *
 * The library supports the following debug flags:
 * LDAP_DEBUG_NONE         0x0000
```

[↑ Back to docs](openldap_c_docs.md)

### `for`

```
 * When USE_OPENLDAP is defined a recent version of the OpenLDAP library
 * might be required for compilation and runtime. In order to use ancient
 * ...
```

[↑ Back to docs](openldap_c_docs.md)

### `free`

```
  result = oldap_url_parse(data, &lud);
  ldap_free_urldesc(lud);

```

[↑ Back to docs](openldap_c_docs.md)

### `from`

```
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
 * gets compiled is the code from openldap.c, otherwise the code that gets
...
```

[↑ Back to docs](openldap_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](openldap_c_docs.md)


## G

### `Get`

```
  OLDAP_TLS,            /* Performing TLS handshake. */
  OLDAP_MECHS,          /* Get SASL authentication mechanisms. */
  OLDAP_SASL,           /* S...
```

[↑ Back to docs](openldap_c_docs.md)

### `Got`

```
  case LDAP_RES_SEARCH_ENTRY:
    /* Got a list of supported SASL mechanisms. */
    if(code != LDAP_SUCCESS && code != LDAP_NO_RESULTS_RETURNED)
```

[↑ Back to docs](openldap_c_docs.md)

### `getenv`

```
  if(do_trace < 0) {
    const char *env = getenv("CURL_OPENLDAP_TRACE");
    do_trace = (env && strtol(env, NULL, 10) > 0);
```

[↑ Back to docs](openldap_c_docs.md)

### `gets`

```
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
 * gets compiled is the code from openldap.c, otherwise the code that gets
...
```

[↑ Back to docs](openldap_c_docs.md)


## H

### `Handle`

```

/* Handle the supported SASL mechanisms query response */
static CURLcode oldap_state_mechs_resp(struct Curl_easy *data,
```

[↑ Back to docs](openldap_c_docs.md)

### `Howard`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Howard Chu, <hyc@openldap.org>
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `handle`

```
/*
 * LDAP protocol handler.
 */
```

[↑ Back to docs](openldap_c_docs.md)

### `handler`

```
/*
 * LDAP protocol handler.
 */
```

[↑ Back to docs](openldap_c_docs.md)

### `handlers`

```

      /* Install the libcurl SSL handlers into the sockbuf. */
      ldap_get_option(li->ld, LDAP_OPT_SOCKBUF, &sb);
```

[↑ Back to docs](openldap_c_docs.md)

### `handshake`

```
  OLDAP_STOP,           /* Do nothing state, stops the state machine */
  OLDAP_SSL,            /* Performing SSL handshake. */
  OLDAP_STARTTLS,     ...
```

[↑ Back to docs](openldap_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](openldap_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Howard Chu, <hyc@openldap.org>
```

[↑ Back to docs](openldap_c_docs.md)

### `host`

```
    "bad URL",
    "bad host or port",
    "bad or missing attributes",
```

[↑ Back to docs](openldap_c_docs.md)

### `hosturl`

```
  int rc;
  char *hosturl;
#ifdef CURL_OPENLDAP_DEBUG
```

[↑ Back to docs](openldap_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `httpcode`

```
      /* store the latest code for later retrieval */
      data->info.httpcode = code;
    }
```

[↑ Back to docs](openldap_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `hyc`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Howard Chu, <hyc@openldap.org>
 *
```

[↑ Back to docs](openldap_c_docs.md)


## I

### `ISBLANK`

```
          /* check for leading or trailing whitespace */
          if(ISBLANK(bvals[i].bv_val[0]) ||
             ISBLANK(bvals[i].bv_val[bvals[i].bv_...
```

[↑ Back to docs](openldap_c_docs.md)

### `ISPRINT`

```
            for(j = 0; j < bvals[i].bv_len; j++)
              if(!ISPRINT(bvals[i].bv_val[j])) {
                binval = 1;
```

[↑ Back to docs](openldap_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `Initialize`

```

    /* Initialize the SASL storage */
    Curl_sasl_init(&li->sasl, data, &saslldap);
```

[↑ Back to docs](openldap_c_docs.md)

### `Install`

```

      /* Install the libcurl SSL handlers into the sockbuf. */
      ldap_get_option(li->ld, LDAP_OPT_SOCKBUF, &sb);
```

[↑ Back to docs](openldap_c_docs.md)

### `ifdef`

```

#ifdef USE_SSL
/*
```

[↑ Back to docs](openldap_c_docs.md)

### `ifndef`

```

#ifndef _LDAP_PVT_H
extern int ldap_pvt_url_scheme2proto(const char *);
```

[↑ Back to docs](openldap_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](openldap_c_docs.md)

### `info`

```

struct ldapconninfo {
  struct SASL sasl;          /* SASL-related parameters */
```

[↑ Back to docs](openldap_c_docs.md)

### `infof`

```
  if(ldapc->state != newstate)
    infof(data, "LDAP %p state change from %s to %s",
          (void *)ldapc, names[ldapc->state], names[newstate]);
```

[↑ Back to docs](openldap_c_docs.md)

### `initial`

```
  oldap_get_message,          /* Get SASL response message */
  0,                          /* Maximum initial response length (no max) */
  LDAP_SASL...
```

[↑ Back to docs](openldap_c_docs.md)

### `initresp`

```
static CURLcode oldap_perform_auth(struct Curl_easy *data, const char *mech,
                                   const struct bufref *initresp);
static...
```

[↑ Back to docs](openldap_c_docs.md)

### `install`

```

static bool ssl_installed(struct connectdata *conn)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](openldap_c_docs.md)

### `internal`

```
  default:
    /* internal error */
    result = CURLE_COULDNT_CONNECT;
```

[↑ Back to docs](openldap_c_docs.md)

### `into`

```

      /* Install the libcurl SSL handlers into the sockbuf. */
      ldap_get_option(li->ld, LDAP_OPT_SOCKBUF, &sb);
```

[↑ Back to docs](openldap_c_docs.md)

### `ipv6_ip`

```
                    conn->handler->scheme,
                    conn->bits.ipv6_ip? "[": "",
                    conn->host.name,
```

[↑ Back to docs](openldap_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `key`

```
  while(!result && ptr && *ptr) {
    const char *key = ptr;
    const char *value;
```

[↑ Back to docs](openldap_c_docs.md)


## L

### `LAST`

```
  OLDAP_BINDV2,         /* Simple bind reply in protocol version 2. */
  OLDAP_LAST            /* Never used */
} ldapstate;
```

[↑ Back to docs](openldap_c_docs.md)

### `LBER_SBIOD_LEVEL_TRANSPORT`

```
      ldap_get_option(li->ld, LDAP_OPT_SOCKBUF, &sb);
      ber_sockbuf_add_io(sb, &ldapsb_tls, LBER_SBIOD_LEVEL_TRANSPORT, data);
      li->recv = co...
```

[↑ Back to docs](openldap_c_docs.md)

### `LBER_SB_OPT_DATA_READY`

```
  (void)arg;
  if(opt == LBER_SB_OPT_DATA_READY) {
    struct Curl_easy *data = sbiod->sbiod_pvt;
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP`

```

#if !defined(CURL_DISABLE_LDAP) && defined(USE_OPENLDAP)

```

[↑ Back to docs](openldap_c_docs.md)

### `LDAPMessage`

```
static CURLcode oldap_state_mechs_resp(struct Curl_easy *data,
                                       LDAPMessage *msg, int code)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAPS`

```
/*
 * LDAPS protocol handler.
 */
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAPURLDesc`

```

static CURLcode oldap_url_parse(struct Curl_easy *data, LDAPURLDesc **ludp)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_DEBUG_ANY`

```
 * LDAP_DEBUG_PARAMETER    0x0008
 * LDAP_DEBUG_ANY          0xffff
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_DEBUG_CONSTRUCT`

```
 * LDAP_DEBUG_TRACE        0x0001
 * LDAP_DEBUG_CONSTRUCT    0x0002
 * LDAP_DEBUG_DESTROY      0x0004
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_DEBUG_DESTROY`

```
 * LDAP_DEBUG_CONSTRUCT    0x0002
 * LDAP_DEBUG_DESTROY      0x0004
 * LDAP_DEBUG_PARAMETER    0x0008
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_DEBUG_NONE`

```
 * The library supports the following debug flags:
 * LDAP_DEBUG_NONE         0x0000
 * LDAP_DEBUG_TRACE        0x0001
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_DEBUG_PARAMETER`

```
 * LDAP_DEBUG_DESTROY      0x0004
 * LDAP_DEBUG_PARAMETER    0x0008
 * LDAP_DEBUG_ANY          0xffff
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_DEBUG_TRACE`

```
 * LDAP_DEBUG_NONE         0x0000
 * LDAP_DEBUG_TRACE        0x0001
 * LDAP_DEBUG_CONSTRUCT    0x0002
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_INSUFFICIENT_ACCESS`

```
    break;
  case LDAP_INSUFFICIENT_ACCESS:
    result = CURLE_REMOTE_ACCESS_DENIED;
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_INVALID_CREDENTIALS`

```
    break;
  case LDAP_INVALID_CREDENTIALS:
    result = CURLE_LOGIN_DENIED;
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_MSG_ONE`

```
    /* Get response to last command. */
    rc = ldap_result(li->ld, li->msgid, LDAP_MSG_ONE, &tv, &msg);
    switch(rc) {
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_NO_MEMORY`

```
  switch(rc) {
  case LDAP_NO_MEMORY:
    result = CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_NO_RESULTS_RETURNED`

```
    /* Got a list of supported SASL mechanisms. */
    if(code != LDAP_SUCCESS && code != LDAP_NO_RESULTS_RETURNED)
      return CURLE_LOGIN_DENIED;
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_OPT_DEBUG_LEVEL`

```
  if(do_trace)
    ldap_set_option(li->ld, LDAP_OPT_DEBUG_LEVEL, &do_trace);
#endif
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_OPT_OFF`

```
  /* Do not chase referrals. */
  ldap_set_option(li->ld, LDAP_OPT_REFERRALS, LDAP_OPT_OFF);

```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_OPT_PROTOCOL_VERSION`

```
  /* Try version 3 first. */
  ldap_set_option(li->ld, LDAP_OPT_PROTOCOL_VERSION, &version);

```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_OPT_REFERRALS`

```
  /* Do not chase referrals. */
  ldap_set_option(li->ld, LDAP_OPT_REFERRALS, LDAP_OPT_OFF);

```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_OPT_SOCKBUF`

```
      /* Install the libcurl SSL handlers into the sockbuf. */
      ldap_get_option(li->ld, LDAP_OPT_SOCKBUF, &sb);
      ber_sockbuf_add_io(sb, &lda...
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_PROTOCOL_ERROR`

```
    break;
  case LDAP_PROTOCOL_ERROR:
    result = CURLE_UNSUPPORTED_PROTOCOL;
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_PROTO_IPC`

```
  ldapstate state;           /* Current machine state. */
  int proto;                 /* LDAP_PROTO_TCP/LDAP_PROTO_UDP/LDAP_PROTO_IPC */
  int msgid;...
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_PROTO_TCP`

```
  ldapstate state;           /* Current machine state. */
  int proto;                 /* LDAP_PROTO_TCP/LDAP_PROTO_UDP/LDAP_PROTO_IPC */
  int msgid;...
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_PROTO_UDP`

```
  ldapstate state;           /* Current machine state. */
  int proto;                 /* LDAP_PROTO_TCP/LDAP_PROTO_UDP/LDAP_PROTO_IPC */
  int msgid;...
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_RES_SEARCH_ENTRY`

```
  switch(ldap_msgtype(msg)) {
  case LDAP_RES_SEARCH_ENTRY:
    /* Got a list of supported SASL mechanisms. */
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_RES_SEARCH_REFERENCE`

```
    case LDAP_RES_SEARCH_ENTRY:
    case LDAP_RES_SEARCH_REFERENCE:
      break;
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_RES_SEARCH_RESULT`

```

  case LDAP_RES_SEARCH_RESULT:
    switch(code) {
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_SASL_BIND_IN_PROGRESS`

```
  0,                          /* Maximum initial response length (no max) */
  LDAP_SASL_BIND_IN_PROGRESS, /* Code received when continuation is expec...
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_SASL_NULL`

```
  CURLcode result = CURLE_OK;
  int rc = ldap_sasl_bind(li->ld, NULL, LDAP_SASL_NULL, NULL, NULL, NULL,
                          &li->msgid);
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_SASL_SIMPLE`

```

  rc = ldap_sasl_bind(li->ld, binddn, LDAP_SASL_SIMPLE, &passwd,
                      NULL, NULL, &li->msgid);
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_SCOPE_BASE`

```

  rc = ldap_search_ext(li->ld, "", LDAP_SCOPE_BASE, "(objectclass=*)",
                       (char **) supportedSASLMechanisms, 0,
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_SIZELIMIT_EXCEEDED`

```
    switch(code) {
    case LDAP_SIZELIMIT_EXCEEDED:
      infof(data, "Too many authentication mechanisms\n");
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_SUCCESS`

```
  LDAP_SASL_BIND_IN_PROGRESS, /* Code received when continuation is expected */
  LDAP_SUCCESS,               /* Code to receive upon authentication s...
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_URL_ERR_BADURL`

```
  CURLcode result = CURLE_OK;
  int rc = LDAP_URL_ERR_BADURL;
  static const char * const url_errs[] = {
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_URL_ERR_MEM`

```

    result = rc == LDAP_URL_ERR_MEM? CURLE_OUT_OF_MEMORY: CURLE_URL_MALFORMAT;
    rc -= LDAP_URL_SUCCESS;
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_URL_SUCCESS`

```
    rc = ldap_url_parse(data->state.url, ludp);
  if(rc != LDAP_URL_SUCCESS) {
    const char *msg = "url parsing problem";
```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_VERSION2`

```
       li->sasl.prefmech == SASL_AUTH_NONE) {
      static const int version = LDAP_VERSION2;

```

[↑ Back to docs](openldap_c_docs.md)

### `LDAP_VERSION3`

```
  struct ldapconninfo *li;
  static const int version = LDAP_VERSION3;
  int rc;
```

[↑ Back to docs](openldap_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `last`

```
#include "strcase.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](openldap_c_docs.md)

### `later`

```
    else {
      /* store the latest code for later retrieval */
      data->info.httpcode = code;
```

[↑ Back to docs](openldap_c_docs.md)

### `latest`

```
    else {
      /* store the latest code for later retrieval */
      data->info.httpcode = code;
```

[↑ Back to docs](openldap_c_docs.md)

### `latter`

```
    /* If we have a zero-length value and the prefix ends with a space
       separator, drop the latter. */
    if(!len && plen && prefix[plen - 1] =...
```

[↑ Back to docs](openldap_c_docs.md)

### `ldap`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Howard Chu, <hyc@openldap.org>
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `ldap_abandon_ext`

```
  if(result && li->msgid) {
    ldap_abandon_ext(li->ld, li->msgid, NULL, NULL);
    li->msgid = 0;
```

[↑ Back to docs](openldap_c_docs.md)

### `ldap_err2string`

```
    failf(data, "LDAP local: Cannot connect to %s, %s",
          hosturl, ldap_err2string(rc));
    free(hosturl);
```

[↑ Back to docs](openldap_c_docs.md)

### `ldap_free_urldesc`

```
  result = oldap_url_parse(data, &lud);
  ldap_free_urldesc(lud);

```

[↑ Back to docs](openldap_c_docs.md)

### `ldap_get_attribute_ber`

```
      return oldap_map_error(rc, CURLE_BAD_CONTENT_ENCODING);
    for(rc = ldap_get_attribute_ber(li->ld, msg, ber, &bv, &bvals);
        rc == LDAP_S...
```

[↑ Back to docs](openldap_c_docs.md)

### `ldap_get_dn_ber`

```

    rc = ldap_get_dn_ber(li->ld, msg, &ber, &bv);
    if(rc < 0)
```

[↑ Back to docs](openldap_c_docs.md)

### `ldap_get_option`

```
      /* Install the libcurl SSL handlers into the sockbuf. */
      ldap_get_option(li->ld, LDAP_OPT_SOCKBUF, &sb);
      ber_sockbuf_add_io(sb, &lda...
```

[↑ Back to docs](openldap_c_docs.md)

### `ldap_init_fd`

```
extern int ldap_pvt_url_scheme2proto(const char *);
extern int ldap_init_fd(ber_socket_t fd, int proto, const char *url,
                        LDAP ...
```

[↑ Back to docs](openldap_c_docs.md)

### `ldap_memfree`

```
    if(info)
      ldap_memfree(info);
    break;
```

[↑ Back to docs](openldap_c_docs.md)

### `ldap_msgfree`

```
      ldap_set_option(li->ld, LDAP_OPT_PROTOCOL_VERSION, &version);
      ldap_msgfree(msg);
      return oldap_perform_bind(data, OLDAP_BINDV2);
```

[↑ Back to docs](openldap_c_docs.md)

### `ldap_msgtype`

```

  switch(ldap_msgtype(msg)) {
  case LDAP_RES_SEARCH_ENTRY:
```

[↑ Back to docs](openldap_c_docs.md)

### `ldap_parse_result`

```
  if(rc != LDAP_SUCCESS) {
    failf(data, "LDAP local: sasl ldap_parse_result %s", ldap_err2string(rc));
    result = oldap_map_error(rc, CURLE_LOGIN...
```

[↑ Back to docs](openldap_c_docs.md)

### `ldap_parse_sasl_bind_result`

```
  li->servercred = NULL;
  rc = ldap_parse_sasl_bind_result(li->ld, msg, &li->servercred, 0);
  if(rc != LDAP_SUCCESS) {
```

[↑ Back to docs](openldap_c_docs.md)

### `ldap_pvt_url_scheme2proto`

```
#ifndef _LDAP_PVT_H
extern int ldap_pvt_url_scheme2proto(const char *);
extern int ldap_init_fd(ber_socket_t fd, int proto, const char *url,
```

[↑ Back to docs](openldap_c_docs.md)

### `ldap_result`

```
    /* Get response to last command. */
    rc = ldap_result(li->ld, li->msgid, LDAP_MSG_ONE, &tv, &msg);
    switch(rc) {
```

[↑ Back to docs](openldap_c_docs.md)

### `ldap_sasl_bind`

```
    pcred = NULL;
  rc = ldap_sasl_bind(li->ld, NULL, mech, pcred, NULL, NULL, &li->msgid);
  if(rc != LDAP_SUCCESS)
```

[↑ Back to docs](openldap_c_docs.md)

### `ldap_search_ext`

```

  rc = ldap_search_ext(li->ld, "", LDAP_SCOPE_BASE, "(objectclass=*)",
                       (char **) supportedSASLMechanisms, 0,
```

[↑ Back to docs](openldap_c_docs.md)

### `ldap_set_option`

```
  if(do_trace)
    ldap_set_option(li->ld, LDAP_OPT_DEBUG_LEVEL, &do_trace);
#endif
```

[↑ Back to docs](openldap_c_docs.md)

### `ldap_start_tls`

```
  struct ldapconninfo *li = data->conn->proto.ldapc;
  int rc = ldap_start_tls(li->ld, NULL, NULL, &li->msgid);

```

[↑ Back to docs](openldap_c_docs.md)

### `ldap_unbind_ext`

```
#endif
      ldap_unbind_ext(li->ld, NULL, NULL);
      li->ld = NULL;
```

[↑ Back to docs](openldap_c_docs.md)

### `ldap_url_parse`

```

static CURLcode oldap_url_parse(struct Curl_easy *data, LDAPURLDesc **ludp)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `ldapc`

```

struct ldapconninfo {
  struct SASL sasl;          /* SASL-related parameters */
```

[↑ Back to docs](openldap_c_docs.md)

### `ldapconninfo`

```

struct ldapconninfo {
  struct SASL sasl;          /* SASL-related parameters */
```

[↑ Back to docs](openldap_c_docs.md)

### `ldapreqinfo`

```

struct ldapreqinfo {
  int msgid;
```

[↑ Back to docs](openldap_c_docs.md)

### `ldaps`

```
  OLDAP_LAST            /* Never used */
} ldapstate;

```

[↑ Back to docs](openldap_c_docs.md)

### `ldapsb_tls`

```
#ifdef USE_SSL
static Sockbuf_IO ldapsb_tls;

```

[↑ Back to docs](openldap_c_docs.md)

### `ldapsb_tls_close`

```
static int
ldapsb_tls_close(Sockbuf_IO_Desc *sbiod)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `ldapsb_tls_ctrl`

```
static int
ldapsb_tls_ctrl(Sockbuf_IO_Desc *sbiod, int opt, void *arg)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `ldapsb_tls_read`

```
static ber_slen_t
ldapsb_tls_read(Sockbuf_IO_Desc *sbiod, void *buf, ber_len_t len)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `ldapsb_tls_remove`

```
static int
ldapsb_tls_remove(Sockbuf_IO_Desc *sbiod)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `ldapsb_tls_setup`

```
static int
ldapsb_tls_setup(Sockbuf_IO_Desc *sbiod, void *arg)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `ldapsb_tls_write`

```
static ber_slen_t
ldapsb_tls_write(Sockbuf_IO_Desc *sbiod, void *buf, ber_len_t len)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `ldapstate`

```
  OLDAP_LAST            /* Never used */
} ldapstate;

```

[↑ Back to docs](openldap_c_docs.md)

### `leading`

```
        if(!binary) {
          /* check for leading or trailing whitespace */
          if(ISBLANK(bvals[i].bv_val[0]) ||
```

[↑ Back to docs](openldap_c_docs.md)

### `len`

```
  oldap_get_message,          /* Get SASL response message */
  0,                          /* Maximum initial response length (no max) */
  LDAP_SASL...
```

[↑ Back to docs](openldap_c_docs.md)

### `length`

```
  oldap_get_message,          /* Get SASL response message */
  0,                          /* Maximum initial response length (no max) */
  LDAP_SASL...
```

[↑ Back to docs](openldap_c_docs.md)

### `level`

```
 * Uncommenting this will enable the built-in debug logging of the openldap
 * library. The debug log level can be set using the CURL_OPENLDAP_TRACE
 ...
```

[↑ Back to docs](openldap_c_docs.md)

### `levels`

```
 * CURL_OPENLDAP_TRACE=2 for LDAP_DEBUG_CONSTRUCT messages only,
 * CURL_OPENLDAP_TRACE=65535 for all debug message levels.
 */
```

[↑ Back to docs](openldap_c_docs.md)

### `libcurl`

```
 * Notice that USE_OPENLDAP is only a source code selection switch. When
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
 *...
```

[↑ Back to docs](openldap_c_docs.md)

### `library`

```
 *
 * When USE_OPENLDAP is defined a recent version of the OpenLDAP library
 * might be required for compilation and runtime. In order to use ancient
```

[↑ Back to docs](openldap_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](openldap_c_docs.md)

### `list`

```
  case LDAP_RES_SEARCH_ENTRY:
    /* Got a list of supported SASL mechanisms. */
    if(code != LDAP_SUCCESS && code != LDAP_NO_RESULTS_RETURNED)
```

[↑ Back to docs](openldap_c_docs.md)

### `llen`

```
/*
 * Get the SASL authentication challenge from the server credential buffer.
 */
```

[↑ Back to docs](openldap_c_docs.md)

### `local`

```
      msg = url_errs[rc];
    failf(data, "LDAP local: %s", msg);
  }
```

[↑ Back to docs](openldap_c_docs.md)

### `log`

```
/*
 * Uncommenting this will enable the built-in debug logging of the openldap
 * library. The debug log level can be set using the CURL_OPENLDAP_TRAC...
```

[↑ Back to docs](openldap_c_docs.md)

### `logging`

```
/*
 * Uncommenting this will enable the built-in debug logging of the openldap
 * library. The debug log level can be set using the CURL_OPENLDAP_TRAC...
```

[↑ Back to docs](openldap_c_docs.md)

### `login`

```

/* Parse the login options. */
static CURLcode oldap_parse_login_options(struct connectdata *conn)
```

[↑ Back to docs](openldap_c_docs.md)

### `lud`

```

#include "curl_setup.h"

```

[↑ Back to docs](openldap_c_docs.md)

### `lud_attrs`

```
    rc = ldap_search_ext(li->ld, lud->lud_dn, lud->lud_scope,
                         lud->lud_filter, lud->lud_attrs, 0,
                         NU...
```

[↑ Back to docs](openldap_c_docs.md)

### `lud_dn`

```

    rc = ldap_search_ext(li->ld, lud->lud_dn, lud->lud_scope,
                         lud->lud_filter, lud->lud_attrs, 0,
```

[↑ Back to docs](openldap_c_docs.md)

### `lud_filter`

```
    rc = ldap_search_ext(li->ld, lud->lud_dn, lud->lud_scope,
                         lud->lud_filter, lud->lud_attrs, 0,
                         NU...
```

[↑ Back to docs](openldap_c_docs.md)

### `lud_scope`

```

    rc = ldap_search_ext(li->ld, lud->lud_dn, lud->lud_scope,
                         lud->lud_filter, lud->lud_attrs, 0,
```

[↑ Back to docs](openldap_c_docs.md)

### `ludp`

```

static CURLcode oldap_url_parse(struct Curl_easy *data, LDAPURLDesc **ludp)
{
```

[↑ Back to docs](openldap_c_docs.md)


## M

### `MECHS`

```
  OLDAP_TLS,            /* Performing TLS handshake. */
  OLDAP_MECHS,          /* Get SASL authentication mechanisms. */
  OLDAP_SASL,           /* S...
```

[↑ Back to docs](openldap_c_docs.md)

### `Machine`

```

/* Machine states. */
typedef enum {
```

[↑ Back to docs](openldap_c_docs.md)

### `Map`

```

/* Map some particular LDAP error codes to CURLcode values. */
static CURLcode oldap_map_error(int rc, CURLcode result)
```

[↑ Back to docs](openldap_c_docs.md)

### `Maximum`

```
  oldap_get_message,          /* Get SASL response message */
  0,                          /* Maximum initial response length (no max) */
  LDAP_SASL...
```

[↑ Back to docs](openldap_c_docs.md)

### `machine`

```
typedef enum {
  OLDAP_STOP,           /* Do nothing state, stops the state machine */
  OLDAP_SSL,            /* Performing SSL handshake. */
```

[↑ Back to docs](openldap_c_docs.md)

### `many`

```
    case LDAP_SIZELIMIT_EXCEEDED:
      infof(data, "Too many authentication mechanisms\n");
      FALLTHROUGH();
```

[↑ Back to docs](openldap_c_docs.md)

### `max`

```
  oldap_get_message,          /* Get SASL response message */
  0,                          /* Maximum initial response length (no max) */
  LDAP_SASL...
```

[↑ Back to docs](openldap_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](openldap_c_docs.md)

### `mech`

```
  OLDAP_TLS,            /* Performing TLS handshake. */
  OLDAP_MECHS,          /* Get SASL authentication mechanisms. */
  OLDAP_SASL,           /* S...
```

[↑ Back to docs](openldap_c_docs.md)

### `mechanisms`

```
  OLDAP_TLS,            /* Performing TLS handshake. */
  OLDAP_MECHS,          /* Get SASL authentication mechanisms. */
  OLDAP_SASL,           /* S...
```

[↑ Back to docs](openldap_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](openldap_c_docs.md)

### `memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](openldap_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](openldap_c_docs.md)

### `message`

```
 * For example, use CURL_OPENLDAP_TRACE=0 for no debug,
 * CURL_OPENLDAP_TRACE=2 for LDAP_DEBUG_CONSTRUCT messages only,
 * CURL_OPENLDAP_TRACE=65535 ...
```

[↑ Back to docs](openldap_c_docs.md)

### `messages`

```
 * For example, use CURL_OPENLDAP_TRACE=0 for no debug,
 * CURL_OPENLDAP_TRACE=2 for LDAP_DEBUG_CONSTRUCT messages only,
 * CURL_OPENLDAP_TRACE=65535 ...
```

[↑ Back to docs](openldap_c_docs.md)

### `might`

```
 * When USE_OPENLDAP is defined a recent version of the OpenLDAP library
 * might be required for compilation and runtime. In order to use ancient
 * ...
```

[↑ Back to docs](openldap_c_docs.md)

### `missing`

```
    "bad host or port",
    "bad or missing attributes",
    "bad or missing scope",
```

[↑ Back to docs](openldap_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](openldap_c_docs.md)

### `more`

```
  oldap_done,                           /* done */
  ZERO_NULL,                            /* do_more */
  oldap_connect,                        /* co...
```

[↑ Back to docs](openldap_c_docs.md)

### `msg`

```
  int proto;                 /* LDAP_PROTO_TCP/LDAP_PROTO_UDP/LDAP_PROTO_IPC */
  int msgid;                 /* Current message id. */
};
```

[↑ Back to docs](openldap_c_docs.md)

### `msgid`

```
  int proto;                 /* LDAP_PROTO_TCP/LDAP_PROTO_UDP/LDAP_PROTO_IPC */
  int msgid;                 /* Current message id. */
};
```

[↑ Back to docs](openldap_c_docs.md)


## N

### `NULL`

```
  oldap_done,                           /* done */
  ZERO_NULL,                            /* do_more */
  oldap_connect,                        /* co...
```

[↑ Back to docs](openldap_c_docs.md)

### `Never`

```
  OLDAP_BINDV2,         /* Simple bind reply in protocol version 2. */
  OLDAP_LAST            /* Never used */
} ldapstate;
```

[↑ Back to docs](openldap_c_docs.md)

### `Nothing`

```
    default:
      li->msgid = 0;                      /* Nothing to abandon upon error. */
      if(rc < 0) {
```

[↑ Back to docs](openldap_c_docs.md)

### `Notice`

```
/*
 * Notice that USE_OPENLDAP is only a source code selection switch. When
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
```

[↑ Back to docs](openldap_c_docs.md)

### `name`

```
static const struct SASLproto saslldap = {
  "ldap",                     /* The service name */
  oldap_perform_auth,         /* Send authentication c...
```

[↑ Back to docs](openldap_c_docs.md)

### `names`

```
  /* for debug purposes */
  static const char * const names[] = {
    "STOP",
```

[↑ Back to docs](openldap_c_docs.md)

### `need`

```

  /* Force bind even if anonymous bind is not needed in protocol version 3
     to detect missing version 3 support. */
```

[↑ Back to docs](openldap_c_docs.md)

### `needed`

```

  /* Force bind even if anonymous bind is not needed in protocol version 3
     to detect missing version 3 support. */
```

[↑ Back to docs](openldap_c_docs.md)

### `newstate`

```
 */
static void oldap_state(struct Curl_easy *data, ldapstate newstate)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `not`

```
 * might be required for compilation and runtime. In order to use ancient
 * OpenLDAP library versions, USE_OPENLDAP shall not be defined.
 */
```

[↑ Back to docs](openldap_c_docs.md)

### `nothing`

```
typedef enum {
  OLDAP_STOP,           /* Do nothing state, stops the state machine */
  OLDAP_SSL,            /* Performing SSL handshake. */
```

[↑ Back to docs](openldap_c_docs.md)

### `nument`

```
  int msgid;
  int nument;
};
```

[↑ Back to docs](openldap_c_docs.md)


## O

### `OLDAP_BIND`

```
  OLDAP_SASL,           /* SASL binding reply. */
  OLDAP_BIND,           /* Simple bind reply. */
  OLDAP_BINDV2,         /* Simple bind reply in pro...
```

[↑ Back to docs](openldap_c_docs.md)

### `OLDAP_BINDV2`

```
  OLDAP_BIND,           /* Simple bind reply. */
  OLDAP_BINDV2,         /* Simple bind reply in protocol version 2. */
  OLDAP_LAST            /* Nev...
```

[↑ Back to docs](openldap_c_docs.md)

### `OLDAP_LAST`

```
  OLDAP_BINDV2,         /* Simple bind reply in protocol version 2. */
  OLDAP_LAST            /* Never used */
} ldapstate;
```

[↑ Back to docs](openldap_c_docs.md)

### `OLDAP_MECHS`

```
  OLDAP_TLS,            /* Performing TLS handshake. */
  OLDAP_MECHS,          /* Get SASL authentication mechanisms. */
  OLDAP_SASL,           /* S...
```

[↑ Back to docs](openldap_c_docs.md)

### `OLDAP_SASL`

```
  OLDAP_MECHS,          /* Get SASL authentication mechanisms. */
  OLDAP_SASL,           /* SASL binding reply. */
  OLDAP_BIND,           /* Simple ...
```

[↑ Back to docs](openldap_c_docs.md)

### `OLDAP_SSL`

```
  OLDAP_STOP,           /* Do nothing state, stops the state machine */
  OLDAP_SSL,            /* Performing SSL handshake. */
  OLDAP_STARTTLS,     ...
```

[↑ Back to docs](openldap_c_docs.md)

### `OLDAP_STARTTLS`

```
  OLDAP_SSL,            /* Performing SSL handshake. */
  OLDAP_STARTTLS,       /* STARTTLS request sent. */
  OLDAP_TLS,            /* Performing TLS...
```

[↑ Back to docs](openldap_c_docs.md)

### `OLDAP_STOP`

```
typedef enum {
  OLDAP_STOP,           /* Do nothing state, stops the state machine */
  OLDAP_SSL,            /* Performing SSL handshake. */
```

[↑ Back to docs](openldap_c_docs.md)

### `OLDAP_TLS`

```
  OLDAP_STARTTLS,       /* STARTTLS request sent. */
  OLDAP_TLS,            /* Performing TLS handshake. */
  OLDAP_MECHS,          /* Get SASL authe...
```

[↑ Back to docs](openldap_c_docs.md)

### `ONLY`

```
 *
 * This is the ONLY way to change LDAP state!
 */
```

[↑ Back to docs](openldap_c_docs.md)

### `OpenLDAP`

```
 *
 * When USE_OPENLDAP is defined a recent version of the OpenLDAP library
 * might be required for compilation and runtime. In order to use ancient
```

[↑ Back to docs](openldap_c_docs.md)

### `Openldap`

```
  struct SASL sasl;          /* SASL-related parameters */
  LDAP *ld;                  /* Openldap connection handle. */
  Curl_recv *recv;          ...
```

[↑ Back to docs](openldap_c_docs.md)

### `objectclass`

```

  rc = ldap_search_ext(li->ld, "", LDAP_SCOPE_BASE, "(objectclass=*)",
                       (char **) supportedSASLMechanisms, 0,
```

[↑ Back to docs](openldap_c_docs.md)

### `oldap_cancel_auth`

```
                                    const struct bufref *resp);
static CURLcode oldap_cancel_auth(struct Curl_easy *data, const char *mech);
static CU...
```

[↑ Back to docs](openldap_c_docs.md)

### `oldap_connect`

```
static CURLcode oldap_done(struct Curl_easy *data, CURLcode, bool);
static CURLcode oldap_connect(struct Curl_easy *data, bool *done);
static CURLcode...
```

[↑ Back to docs](openldap_c_docs.md)

### `oldap_connecting`

```
static CURLcode oldap_connect(struct Curl_easy *data, bool *done);
static CURLcode oldap_connecting(struct Curl_easy *data, bool *done);
static CURLco...
```

[↑ Back to docs](openldap_c_docs.md)

### `oldap_continue_auth`

```
                                   const struct bufref *initresp);
static CURLcode oldap_continue_auth(struct Curl_easy *data, const char *mech,
     ...
```

[↑ Back to docs](openldap_c_docs.md)

### `oldap_disconnect`

```
static CURLcode oldap_connecting(struct Curl_easy *data, bool *done);
static CURLcode oldap_disconnect(struct Curl_easy *data,
                       ...
```

[↑ Back to docs](openldap_c_docs.md)

### `oldap_do`

```
                                       struct connectdata *conn);
static CURLcode oldap_do(struct Curl_easy *data, bool *done);
static CURLcode oldap_...
```

[↑ Back to docs](openldap_c_docs.md)

### `oldap_done`

```
static CURLcode oldap_do(struct Curl_easy *data, bool *done);
static CURLcode oldap_done(struct Curl_easy *data, CURLcode, bool);
static CURLcode olda...
```

[↑ Back to docs](openldap_c_docs.md)

### `oldap_get_message`

```
static CURLcode oldap_cancel_auth(struct Curl_easy *data, const char *mech);
static CURLcode oldap_get_message(struct Curl_easy *data, struct bufref *...
```

[↑ Back to docs](openldap_c_docs.md)

### `oldap_map_error`

```
/* Map some particular LDAP error codes to CURLcode values. */
static CURLcode oldap_map_error(int rc, CURLcode result)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `oldap_parse_login_options`

```
/* Parse the login options. */
static CURLcode oldap_parse_login_options(struct connectdata *conn)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `oldap_perform_auth`

```

static CURLcode oldap_perform_auth(struct Curl_easy *data, const char *mech,
                                   const struct bufref *initresp);
```

[↑ Back to docs](openldap_c_docs.md)

### `oldap_perform_bind`

```
/* Starts LDAP simple bind. */
static CURLcode oldap_perform_bind(struct Curl_easy *data, ldapstate newstate)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `oldap_perform_mechs`

```
/* Query the supported SASL authentication mechanisms. */
static CURLcode oldap_perform_mechs(struct Curl_easy *data)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `oldap_perform_sasl`

```
/* Starts SASL bind. */
static CURLcode oldap_perform_sasl(struct Curl_easy *data)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `oldap_perform_starttls`

```
/* Send the STARTTLS request */
static CURLcode oldap_perform_starttls(struct Curl_easy *data)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `oldap_recv`

```

static Curl_recv oldap_recv;

```

[↑ Back to docs](openldap_c_docs.md)

### `oldap_setup_connection`

```

static CURLcode oldap_setup_connection(struct Curl_easy *data,
                                       struct connectdata *conn);
```

[↑ Back to docs](openldap_c_docs.md)

### `oldap_ssl_connect`

```

static CURLcode oldap_ssl_connect(struct Curl_easy *data, ldapstate newstate)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `oldap_state`

```
/*
 * oldap_state()
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `oldap_state_bind_resp`

```
/* Handle a simple bind response. */
static CURLcode oldap_state_bind_resp(struct Curl_easy *data, LDAPMessage *msg,
                                 ...
```

[↑ Back to docs](openldap_c_docs.md)

### `oldap_state_mechs_resp`

```
/* Handle the supported SASL mechanisms query response */
static CURLcode oldap_state_mechs_resp(struct Curl_easy *data,
                             ...
```

[↑ Back to docs](openldap_c_docs.md)

### `oldap_state_sasl_resp`

```
/* Handle a SASL bind response. */
static CURLcode oldap_state_sasl_resp(struct Curl_easy *data,
                                      LDAPMessage *ms...
```

[↑ Back to docs](openldap_c_docs.md)

### `oldap_url_parse`

```

static CURLcode oldap_url_parse(struct Curl_easy *data, LDAPURLDesc **ludp)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `only`

```
/*
 * Notice that USE_OPENLDAP is only a source code selection switch. When
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
```

[↑ Back to docs](openldap_c_docs.md)

### `openldap`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Howard Chu, <hyc@openldap.org>
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](openldap_c_docs.md)

### `options`

```
  if(!data->state.up.user && !data->state.up.password &&
     !data->state.up.options)
    rc = ldap_url_parse(data->state.url, ludp);
```

[↑ Back to docs](openldap_c_docs.md)

### `order`

```
 * When USE_OPENLDAP is defined a recent version of the OpenLDAP library
 * might be required for compilation and runtime. In order to use ancient
 * ...
```

[↑ Back to docs](openldap_c_docs.md)

### `org`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Howard Chu, <hyc@openldap.org>
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `otherwise`

```
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
 * gets compiled is the code from openldap.c, otherwise the code that gets
...
```

[↑ Back to docs](openldap_c_docs.md)

### `out`

```
 * library. The debug log level can be set using the CURL_OPENLDAP_TRACE
 * environment variable. The debug output is written to stderr.
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `output`

```
 * library. The debug log level can be set using the CURL_OPENLDAP_TRACE
 * environment variable. The debug output is written to stderr.
 *
```

[↑ Back to docs](openldap_c_docs.md)


## P

### `PORT_LDAP`

```
  ZERO_NULL,                            /* attach connection */
  PORT_LDAP,                            /* defport */
  CURLPROTO_LDAP,               ...
```

[↑ Back to docs](openldap_c_docs.md)

### `PORT_LDAPS`

```
  ZERO_NULL,                            /* attach connection */
  PORT_LDAPS,                           /* defport */
  CURLPROTO_LDAPS,              ...
```

[↑ Back to docs](openldap_c_docs.md)

### `PROTOPT_NONE`

```
  CURLPROTO_LDAP,                       /* family */
  PROTOPT_NONE                          /* flags */
};
```

[↑ Back to docs](openldap_c_docs.md)

### `PROTOPT_SSL`

```
  CURLPROTO_LDAP,                       /* family */
  PROTOPT_SSL                           /* flags */
};
```

[↑ Back to docs](openldap_c_docs.md)

### `Parse`

```

/* Parse the login options. */
static CURLcode oldap_parse_login_options(struct connectdata *conn)
```

[↑ Back to docs](openldap_c_docs.md)

### `Performing`

```
  OLDAP_STOP,           /* Do nothing state, stops the state machine */
  OLDAP_SSL,            /* Performing SSL handshake. */
  OLDAP_STARTTLS,     ...
```

[↑ Back to docs](openldap_c_docs.md)

### `Project`

```
 *                      _   _ ____  _
 *  Project         ___| | | |  _ \| |
 *                 / __| | | | |_) | |
```

[↑ Back to docs](openldap_c_docs.md)

### `parameter`

```

/* SASL parameters for the ldap protocol */
static const struct SASLproto saslldap = {
```

[↑ Back to docs](openldap_c_docs.md)

### `parameters`

```

/* SASL parameters for the ldap protocol */
static const struct SASLproto saslldap = {
```

[↑ Back to docs](openldap_c_docs.md)

### `parsing`

```
  if(rc != LDAP_URL_SUCCESS) {
    const char *msg = "url parsing problem";

```

[↑ Back to docs](openldap_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](openldap_c_docs.md)

### `particular`

```

/* Map some particular LDAP error codes to CURLcode values. */
static CURLcode oldap_map_error(int rc, CURLcode result)
```

[↑ Back to docs](openldap_c_docs.md)

### `passwd`

```
  char *binddn = NULL;
  struct berval passwd;
  int rc;
```

[↑ Back to docs](openldap_c_docs.md)

### `password`

```
  *ludp = NULL;
  if(!data->state.up.user && !data->state.up.password &&
     !data->state.up.options)
```

[↑ Back to docs](openldap_c_docs.md)

### `pcred`

```
  struct berval cred;
  struct berval *pcred = &cred;
  int rc;
```

[↑ Back to docs](openldap_c_docs.md)

### `perform_getsock`

```
  ZERO_NULL,                            /* domore_getsock */
  ZERO_NULL,                            /* perform_getsock */
  oldap_disconnect,        ...
```

[↑ Back to docs](openldap_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](openldap_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](openldap_c_docs.md)

### `plen`

```
static CURLcode client_write(struct Curl_easy *data,
                             const char *prefix, size_t plen,
                             const ...
```

[↑ Back to docs](openldap_c_docs.md)

### `port`

```
 *
 * The library supports the following debug flags:
 * LDAP_DEBUG_NONE         0x0000
```

[↑ Back to docs](openldap_c_docs.md)

### `prefix`

```

    if(checkprefix("AUTH=", key))
      result = Curl_sasl_parse_url_auth_option(&li->sasl, value, ptr - value);
```

[↑ Back to docs](openldap_c_docs.md)

### `prefmech`

```

  if(li->sasl.prefmech != SASL_AUTH_NONE)
    return oldap_perform_mechs(data);
```

[↑ Back to docs](openldap_c_docs.md)

### `premature`

```
static CURLcode oldap_done(struct Curl_easy *data, CURLcode res,
                           bool premature)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `problem`

```
  if(rc != LDAP_URL_SUCCESS) {
    const char *msg = "url parsing problem";

```

[↑ Back to docs](openldap_c_docs.md)


## Q

### `Query`

```

/* Query the supported SASL authentication mechanisms. */
static CURLcode oldap_perform_mechs(struct Curl_easy *data)
```

[↑ Back to docs](openldap_c_docs.md)


## S

### `SASL`

```
  OLDAP_TLS,            /* Performing TLS handshake. */
  OLDAP_MECHS,          /* Get SASL authentication mechanisms. */
  OLDAP_SASL,           /* S...
```

[↑ Back to docs](openldap_c_docs.md)

### `SASL_AUTH_NONE`

```
  LDAP_SUCCESS,               /* Code to receive upon authentication success */
  SASL_AUTH_NONE,             /* Default mechanisms */
  0            ...
```

[↑ Back to docs](openldap_c_docs.md)

### `SASL_IDLE`

```
{
  saslprogress progress = SASL_IDLE;
  struct ldapconninfo *li = data->conn->proto.ldapc;
```

[↑ Back to docs](openldap_c_docs.md)

### `SASL_INPROGRESS`

```
  oldap_state(data, OLDAP_SASL);
  if(!result && progress != SASL_INPROGRESS)
    result = CURLE_LOGIN_DENIED;
```

[↑ Back to docs](openldap_c_docs.md)

### `SASLproto`

```
/* SASL parameters for the ldap protocol */
static const struct SASLproto saslldap = {
  "ldap",                     /* The service name */
```

[↑ Back to docs](openldap_c_docs.md)

### `SET_SOCKERRNO`

```
      if(ret < 0 && err == CURLE_AGAIN) {
        SET_SOCKERRNO(EWOULDBLOCK);
      }
```

[↑ Back to docs](openldap_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](openldap_c_docs.md)

### `SSL`

```
  OLDAP_STOP,           /* Do nothing state, stops the state machine */
  OLDAP_SSL,            /* Performing SSL handshake. */
  OLDAP_STARTTLS,     ...
```

[↑ Back to docs](openldap_c_docs.md)

### `STARTTLS`

```
  OLDAP_SSL,            /* Performing SSL handshake. */
  OLDAP_STARTTLS,       /* STARTTLS request sent. */
  OLDAP_TLS,            /* Performing TLS...
```

[↑ Back to docs](openldap_c_docs.md)

### `STOP`

```
typedef enum {
  OLDAP_STOP,           /* Do nothing state, stops the state machine */
  OLDAP_SSL,            /* Performing SSL handshake. */
```

[↑ Back to docs](openldap_c_docs.md)

### `STRCONST`

```

    result = client_write(data, STRCONST("DN: "), bv.bv_val, bv.bv_len,
                          STRCONST("\n"));
```

[↑ Back to docs](openldap_c_docs.md)

### `Send`

```
  "ldap",                     /* The service name */
  oldap_perform_auth,         /* Send authentication command */
  oldap_continue_auth,        /* ...
```

[↑ Back to docs](openldap_c_docs.md)

### `Sends`

```
/*
 * Sends an initial SASL bind request to the server.
 */
```

[↑ Back to docs](openldap_c_docs.md)

### `Simple`

```
  OLDAP_SASL,           /* SASL binding reply. */
  OLDAP_BIND,           /* Simple bind reply. */
  OLDAP_BINDV2,         /* Simple bind reply in pro...
```

[↑ Back to docs](openldap_c_docs.md)

### `Sockbuf`

```
#ifdef USE_SSL
static Sockbuf_IO ldapsb_tls;

```

[↑ Back to docs](openldap_c_docs.md)

### `Sockbuf_IO`

```
#ifdef USE_SSL
static Sockbuf_IO ldapsb_tls;

```

[↑ Back to docs](openldap_c_docs.md)

### `Sockbuf_IO_Desc`

```
static int
ldapsb_tls_setup(Sockbuf_IO_Desc *sbiod, void *arg)
{
```

[↑ Back to docs](openldap_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](openldap_c_docs.md)

### `Starts`

```

/* Starts LDAP simple bind. */
static CURLcode oldap_perform_bind(struct Curl_easy *data, ldapstate newstate)
```

[↑ Back to docs](openldap_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Howard Chu, <hyc@openldap.org>
```

[↑ Back to docs](openldap_c_docs.md)


## T

### `TLS`

```
  OLDAP_SSL,            /* Performing SSL handshake. */
  OLDAP_STARTTLS,       /* STARTTLS request sent. */
  OLDAP_TLS,            /* Performing TLS...
```

[↑ Back to docs](openldap_c_docs.md)

### `TRUE`

```
  struct ldapconninfo *li = data->conn->proto.ldapc;
  CURLcode result = Curl_sasl_start(&li->sasl, data, TRUE, &progress);

```

[↑ Back to docs](openldap_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](openldap_c_docs.md)

### `There`

```
    case LDAP_SIZELIMIT_EXCEEDED:
      infof(data, "There are more than %d entries", lr->nument);
      FALLTHROUGH();
```

[↑ Back to docs](openldap_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](openldap_c_docs.md)

### `Timed`

```
    switch(rc) {
    case 0:                               /* Timed out. */
      return CURLE_OK;
```

[↑ Back to docs](openldap_c_docs.md)

### `Too`

```
    case LDAP_SIZELIMIT_EXCEEDED:
      infof(data, "Too many authentication mechanisms\n");
      FALLTHROUGH();
```

[↑ Back to docs](openldap_c_docs.md)

### `Try`

```

  /* Try version 3 first. */
  ldap_set_option(li->ld, LDAP_OPT_PROTOCOL_VERSION, &version);
```

[↑ Back to docs](openldap_c_docs.md)


## U

### `URL`

```

#if !defined(CURL_DISABLE_LDAP) && defined(USE_OPENLDAP)

```

[↑ Back to docs](openldap_c_docs.md)

### `USE_OPENLDAP`

```

#if !defined(CURL_DISABLE_LDAP) && defined(USE_OPENLDAP)

```

[↑ Back to docs](openldap_c_docs.md)

### `USE_SSL`

```

#ifdef USE_SSL
/*
```

[↑ Back to docs](openldap_c_docs.md)

### `Uncommenting`

```
/*
 * Uncommenting this will enable the built-in debug logging of the openldap
 * library. The debug log level can be set using the CURL_OPENLDAP_TRAC...
```

[↑ Back to docs](openldap_c_docs.md)


## V

### `Version`

```
      else {
        /* Version 3 supported: no bind required */
        oldap_state(data, OLDAP_STOP);
```

[↑ Back to docs](openldap_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](openldap_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](openldap_c_docs.md)

### `When`

```
/*
 * Notice that USE_OPENLDAP is only a source code selection switch. When
 * libcurl is built with USE_OPENLDAP defined the libcurl source code that
```

[↑ Back to docs](openldap_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](openldap_c_docs.md)


## Z

### `ZERO_NULL`

```
  oldap_done,                           /* done */
  ZERO_NULL,                            /* do_more */
  oldap_connect,                        /* co...
```

[↑ Back to docs](openldap_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
