# Keywords Index: http_ntlm.c

**Source:** `third_party/curl/lib/http_ntlm.c`
**Total Keywords:** 253

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `address`

```

  /* point to the address of the pointer that holds the string to send to the
     server, which is for a plain host or for an HTTP proxy */
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `allocuserpwd`

```
     server, which is for a plain host or for an HTTP proxy */
  char **allocuserpwd;

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `already`

```

  /* connection is already authenticated, do not send a header in future
   * requests so go directly to NTLMSTATE_LAST */
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `aprintf`

```
        free(*allocuserpwd);
        *allocuserpwd = aprintf("%sAuthorization: NTLM %s\r\n",
                                proxy ? "Proxy-" : "",
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `aptr`

```
#ifndef CURL_DISABLE_PROXY
    allocuserpwd = &data->state.aptr.proxyuserpwd;
    userp = data->state.aptr.proxyuser;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `auth`

```
#include "curl_base64.h"
#include "vauth/vauth.h"
#include "url.h"
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `authenticate`

```
                         bool proxy,         /* if proxy or not */
                         const char *header) /* rest of the www-authenticate:
     ...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `authenticated`

```

  /* connection is already authenticated, do not send a header in future
   * requests so go directly to NTLMSTATE_LAST */
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `authhost`

```
    state = &conn->http_ntlm_state;
    authp = &data->state.authhost;
  }
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `authp`

```
  curlntlm *state;
  struct auth *authp;
  struct connectdata *conn = data->conn;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `authproxy`

```
    state = &conn->proxy_ntlm_state;
    authp = &data->state.authproxy;
#else
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `avoid`

```
  if(!s_hSecDll) {
    /* not thread safe and leaks - use curl_global_init() to avoid */
    CURLcode err = Curl_sspi_global_init();
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `away`

```

      *state = NTLMSTATE_TYPE1; /* We should send away a type-1 */
    }
```

[↑ Back to docs](http_ntlm_c_docs.md)


## B

### `backend`

```

/* SSL backend-specific #if branches in this file must be kept in the order
   documented in curl_ntlm_core. */
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `base64`

```
#include "curl_ntlm_core.h"
#include "curl_base64.h"
#include "vauth/vauth.h"
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `bool`

```
CURLcode Curl_input_ntlm(struct Curl_easy *data,
                         bool proxy,         /* if proxy or not */
                         const cha...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `branches`

```

/* SSL backend-specific #if branches in this file must be kept in the order
   documented in curl_ntlm_core. */
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `break`

```
    }
    break;

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `bufref`

```
      if(!result) {
        struct bufref hdrbuf;

```

[↑ Back to docs](http_ntlm_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
#else
    return CURLE_NOT_BUILT_IN;
#endif
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `CURLE_OK`

```
  curlntlm *state;
  CURLcode result = CURLE_OK;
  struct connectdata *conn = data->conn;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
        if(!*allocuserpwd)
          result = CURLE_OUT_OF_MEMORY;
      }
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `CURLE_REMOTE_ACCESS_DENIED`

```
        *state = NTLMSTATE_NONE;
        return CURLE_REMOTE_ACCESS_DENIED;
      }
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `CURL_DISABLE_HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && defined(USE_NTLM)

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `CURL_DISABLE_PROXY`

```
  if(proxy) {
#ifndef CURL_DISABLE_PROXY
    allocuserpwd = &data->state.aptr.proxyuserpwd;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `CURLcode`

```

CURLcode Curl_input_ntlm(struct Curl_easy *data,
                         bool proxy,         /* if proxy or not */
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Create`

```
  default: /* for the weird cases we (re)start here */
    /* Create a type-1 message */
    result = Curl_auth_create_ntlm_type1_message(data, userp,...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Curl_auth_cleanup_ntlm`

```
{
  Curl_auth_cleanup_ntlm(&conn->ntlm);
  Curl_auth_cleanup_ntlm(&conn->proxyntlm);
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Curl_auth_create_ntlm_type1_message`

```
    /* Create a type-1 message */
    result = Curl_auth_create_ntlm_type1_message(data, userp, passwdp,
                                             ...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Curl_auth_create_ntlm_type3_message`

```
    /* We already received the type-2 message, create a type-3 message */
    result = Curl_auth_create_ntlm_type3_message(data, userp, passwdp,
     ...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Curl_auth_decode_ntlm_type2_message`

```
        Curl_bufref_set(&hdrbuf, hdr, hdrlen, curl_free);
        result = Curl_auth_decode_ntlm_type2_message(data, &hdrbuf, ntlm);
        Curl_bufr...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Curl_base64_decode`

```

      result = Curl_base64_decode(header, &hdr, &hdrlen);
      if(!result) {
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Curl_base64_encode`

```
      DEBUGASSERT(Curl_bufref_len(&ntlmmsg) != 0);
      result = Curl_base64_encode((const char *) Curl_bufref_ptr(&ntlmmsg),
                       ...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Curl_bufref_free`

```
        result = Curl_auth_decode_ntlm_type2_message(data, &hdrbuf, ntlm);
        Curl_bufref_free(&hdrbuf);
      }
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Curl_bufref_init`

```

        Curl_bufref_init(&hdrbuf);
        Curl_bufref_set(&hdrbuf, hdr, hdrlen, curl_free);
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Curl_bufref_len`

```
    if(!result) {
      DEBUGASSERT(Curl_bufref_len(&ntlmmsg) != 0);
      result = Curl_base64_encode((const char *) Curl_bufref_ptr(&ntlmmsg),
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Curl_bufref_ptr`

```
      DEBUGASSERT(Curl_bufref_len(&ntlmmsg) != 0);
      result = Curl_base64_encode((const char *) Curl_bufref_ptr(&ntlmmsg),
                       ...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Curl_bufref_set`

```
        Curl_bufref_init(&hdrbuf);
        Curl_bufref_set(&hdrbuf, hdr, hdrlen, curl_free);
        result = Curl_auth_decode_ntlm_type2_message(data...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Curl_easy`

```

CURLcode Curl_input_ntlm(struct Curl_easy *data,
                         bool proxy,         /* if proxy or not */
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Curl_http_auth_cleanup_ntlm`

```
        infof(data, "NTLM auth restarted");
        Curl_http_auth_cleanup_ntlm(conn);
      }
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Curl_input_ntlm`

```

CURLcode Curl_input_ntlm(struct Curl_easy *data,
                         bool proxy,         /* if proxy or not */
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Curl_nop_stmt`

```
#else
# define DEBUG_OUT(x) Curl_nop_stmt
#endif
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Curl_output_ntlm`

```
 */
CURLcode Curl_output_ntlm(struct Curl_easy *data, bool proxy)
{
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Curl_safefree`

```
  case NTLMSTATE_LAST:
    Curl_safefree(*allocuserpwd);
    authp->done = TRUE;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Curl_sspi_global_init`

```
    /* not thread safe and leaks - use curl_global_init() to avoid */
    CURLcode err = Curl_sspi_global_init();
    if(!s_hSecDll)
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `case`

```
#include "sendf.h"
#include "strcase.h"
#include "http_ntlm.h"
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `cases`

```
  case NTLMSTATE_TYPE1:
  default: /* for the weird cases we (re)start here */
    /* Create a type-1 message */
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `char`

```
                         bool proxy,         /* if proxy or not */
                         const char *header) /* rest of the www-authenticate:
     ...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `checkprefix`

```

  if(checkprefix("NTLM", header)) {
    header += strlen("NTLM");
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `conn`

```
  CURLcode result = CURLE_OK;
  struct connectdata *conn = data->conn;

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `connectdata`

```
  CURLcode result = CURLE_OK;
  struct connectdata *conn = data->conn;

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `connection`

```

  /* connection is already authenticated, do not send a header in future
   * requests so go directly to NTLMSTATE_LAST */
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `const`

```
                         bool proxy,         /* if proxy or not */
                         const char *header) /* rest of the www-authenticate:
     ...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `correct`

```
{
  /* point to the correct struct with this */
  struct ntlmdata *ntlm;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `create`

```
    /* Create a type-1 message */
    result = Curl_auth_create_ntlm_type1_message(data, userp, passwdp,
                                             ...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `creating`

```
/*
 * This is for creating ntlm header output
 */
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `curl_base64`

```
#include "curl_ntlm_core.h"
#include "curl_base64.h"
#include "vauth/vauth.h"
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `curl_free`

```
        Curl_bufref_init(&hdrbuf);
        Curl_bufref_set(&hdrbuf, hdr, hdrlen, curl_free);
        result = Curl_auth_decode_ntlm_type2_message(data...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `curl_global_init`

```
  if(!s_hSecDll) {
    /* not thread safe and leaks - use curl_global_init() to avoid */
    CURLcode err = Curl_sspi_global_init();
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `curl_ntlm_core`

```
#include "http_ntlm.h"
#include "curl_ntlm_core.h"
#include "curl_base64.h"
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `curl_sspi`

```
#if defined(USE_WINDOWS_SSPI)
#include "curl_sspi.h"
#endif
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `curlntlm`

```
  struct ntlmdata *ntlm;
  curlntlm *state;
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](http_ntlm_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(conn);
  DEBUGASSERT(data);
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `DEBUG_ME`

```

#define DEBUG_ME 0

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `DEBUG_OUT`

```
#if DEBUG_ME
# define DEBUG_OUT(x) x
#else
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `data`

```

#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `davenport`

```
 *
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `default`

```
  case NTLMSTATE_TYPE1:
  default: /* for the weird cases we (re)start here */
    /* Create a type-1 message */
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `define`

```

#if !defined(CURL_DISABLE_HTTP) && defined(USE_NTLM)

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_HTTP) && defined(USE_NTLM)

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `details`

```
/*
 * NTLM details:
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `directly`

```
  /* connection is already authenticated, do not send a header in future
   * requests so go directly to NTLMSTATE_LAST */
  if(*state == NTLMSTATE_TY...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `documented`

```
/* SSL backend-specific #if branches in this file must be kept in the order
   documented in curl_ntlm_core. */
#if defined(USE_WINDOWS_SSPI)
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `done`

```
  }
  authp->done = FALSE;

```

[↑ Back to docs](http_ntlm_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `else`

```
# define DEBUG_OUT(x) x
#else
# define DEBUG_OUT(x) Curl_nop_stmt
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `empty`

```

  /* not set means empty */
  if(!userp)
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `endif`

```
#include "curl_sspi.h"
#endif

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `err`

```
      else if(*state >= NTLMSTATE_TYPE1) {
        infof(data, "NTLM handshake failure (internal error)");
        return CURLE_REMOTE_ACCESS_DENIED;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `error`

```
      else if(*state >= NTLMSTATE_TYPE1) {
        infof(data, "NTLM handshake failure (internal error)");
        return CURLE_REMOTE_ACCESS_DENIED;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)


## F

### `FALSE`

```
  }
  authp->done = FALSE;

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `failure`

```
      else if(*state >= NTLMSTATE_TYPE1) {
        infof(data, "NTLM handshake failure (internal error)");
        return CURLE_REMOTE_ACCESS_DENIED;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `for`

```
 *
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `free`

```
        Curl_bufref_init(&hdrbuf);
        Curl_bufref_set(&hdrbuf, hdr, hdrlen, curl_free);
        result = Curl_auth_decode_ntlm_type2_message(data...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `future`

```

  /* connection is already authenticated, do not send a header in future
   * requests so go directly to NTLMSTATE_LAST */
```

[↑ Back to docs](http_ntlm_c_docs.md)


## G

### `got`

```

      *state = NTLMSTATE_TYPE2; /* We got a type-2 message */
    }
```

[↑ Back to docs](http_ntlm_c_docs.md)


## H

### `HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && defined(USE_NTLM)

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `handshake`

```
      else if(*state == NTLMSTATE_TYPE3) {
        infof(data, "NTLM handshake rejected");
        Curl_http_auth_cleanup_ntlm(conn);
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `hdr`

```
    if(*header) {
      unsigned char *hdr;
      size_t hdrlen;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `hdrbuf`

```
      if(!result) {
        struct bufref hdrbuf;

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `hdrlen`

```
      unsigned char *hdr;
      size_t hdrlen;

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `header`

```
                         bool proxy,         /* if proxy or not */
                         const char *header) /* rest of the www-authenticate:
     ...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `here`

```
  case NTLMSTATE_TYPE1:
  default: /* for the weird cases we (re)start here */
    /* Create a type-1 message */
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `holds`

```

  /* point to the address of the pointer that holds the string to send to the
     server, which is for a plain host or for an HTTP proxy */
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `host`

```
  /* point to the address of the pointer that holds the string to send to the
     server, which is for a plain host or for an HTTP proxy */
  char **...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `hostname`

```
  const char *service = NULL;
  const char *hostname = NULL;

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `http_ntlm`

```
#include "strcase.h"
#include "http_ntlm.h"
#include "curl_ntlm_core.h"
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `http_ntlm_state`

```
  ntlm = proxy ? &conn->proxyntlm : &conn->ntlm;
  state = proxy ? &conn->proxy_ntlm_state : &conn->http_ntlm_state;

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `http_proxy`

```
      data->set.str[STRING_PROXY_SERVICE_NAME] : "HTTP";
    hostname = conn->http_proxy.host.name;
    ntlm = &conn->proxyntlm;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)


## I

### `ISSPACE`

```

    while(*header && ISSPACE(*header))
      header++;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `ifdef`

```

#ifdef USE_WINDOWS_SSPI
  if(!s_hSecDll) {
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `ifndef`

```
  if(proxy) {
#ifndef CURL_DISABLE_PROXY
    allocuserpwd = &data->state.aptr.proxyuserpwd;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `infof`

```
      if(*state == NTLMSTATE_LAST) {
        infof(data, "NTLM auth restarted");
        Curl_http_auth_cleanup_ntlm(conn);
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `innovation`

```
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
 */
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `internal`

```
      else if(*state >= NTLMSTATE_TYPE1) {
        infof(data, "NTLM handshake failure (internal error)");
        return CURLE_REMOTE_ACCESS_DENIED;
```

[↑ Back to docs](http_ntlm_c_docs.md)


## J

### `java`

```
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
 */
```

[↑ Back to docs](http_ntlm_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `kept`

```

/* SSL backend-specific #if branches in this file must be kept in the order
   documented in curl_ntlm_core. */
```

[↑ Back to docs](http_ntlm_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `leaks`

```
  if(!s_hSecDll) {
    /* not thread safe and leaks - use curl_global_init() to avoid */
    CURLcode err = Curl_sspi_global_init();
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `len`

```
  if(checkprefix("NTLM", header)) {
    header += strlen("NTLM");

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_ntlm_c_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `means`

```

  /* not set means empty */
  if(!userp)
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `message`

```
        Curl_bufref_set(&hdrbuf, hdr, hdrlen, curl_free);
        result = Curl_auth_decode_ntlm_type2_message(data, &hdrbuf, ntlm);
        Curl_bufr...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `must`

```

/* SSL backend-specific #if branches in this file must be kept in the order
   documented in curl_ntlm_core. */
```

[↑ Back to docs](http_ntlm_c_docs.md)


## N

### `NTLM`

```

#if !defined(CURL_DISABLE_HTTP) && defined(USE_NTLM)

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `NTLMSTATE_LAST`

```
    else {
      if(*state == NTLMSTATE_LAST) {
        infof(data, "NTLM auth restarted");
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `NTLMSTATE_NONE`

```
        Curl_http_auth_cleanup_ntlm(conn);
        *state = NTLMSTATE_NONE;
        return CURLE_REMOTE_ACCESS_DENIED;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `NTLMSTATE_TYPE1`

```
      }
      else if(*state >= NTLMSTATE_TYPE1) {
        infof(data, "NTLM handshake failure (internal error)");
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `NTLMSTATE_TYPE2`

```

      *state = NTLMSTATE_TYPE2; /* We got a type-2 message */
    }
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `NTLMSTATE_TYPE3`

```
      }
      else if(*state == NTLMSTATE_TYPE3) {
        infof(data, "NTLM handshake rejected");
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `NULL`

```
{
  char *base64 = NULL;
  size_t len = 0;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `name`

```

  /* point to the username, password, service and host */
  const char *userp;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `net`

```
 *
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `not`

```
CURLcode Curl_input_ntlm(struct Curl_easy *data,
                         bool proxy,         /* if proxy or not */
                         const cha...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `ntlm`

```
 *
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `ntlmdata`

```
  /* point to the correct struct with this */
  struct ntlmdata *ntlm;
  curlntlm *state;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `ntlmmsg`

```
  CURLcode result = CURLE_OK;
  struct bufref ntlmmsg;

```

[↑ Back to docs](http_ntlm_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `order`

```

/* SSL backend-specific #if branches in this file must be kept in the order
   documented in curl_ntlm_core. */
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `output`

```
/*
 * This is for creating ntlm header output
 */
```

[↑ Back to docs](http_ntlm_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Proxy`

```
        *allocuserpwd = aprintf("%sAuthorization: NTLM %s\r\n",
                                proxy ? "Proxy-" : "",
                               ...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `passwd`

```
  const char *userp;
  const char *passwdp;
  const char *service = NULL;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `passwdp`

```
  const char *userp;
  const char *passwdp;
  const char *service = NULL;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `password`

```

  /* point to the username, password, service and host */
  const char *userp;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `plain`

```
  /* point to the address of the pointer that holds the string to send to the
     server, which is for a plain host or for an HTTP proxy */
  char **...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `point`

```
{
  /* point to the correct struct with this */
  struct ntlmdata *ntlm;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `pointer`

```

  /* point to the address of the pointer that holds the string to send to the
     server, which is for a plain host or for an HTTP proxy */
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `proxy`

```
CURLcode Curl_input_ntlm(struct Curl_easy *data,
                         bool proxy,         /* if proxy or not */
                         const cha...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `proxy_ntlm_state`

```
  ntlm = proxy ? &conn->proxyntlm : &conn->ntlm;
  state = proxy ? &conn->proxy_ntlm_state : &conn->http_ntlm_state;

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `proxyntlm`

```

  ntlm = proxy ? &conn->proxyntlm : &conn->ntlm;
  state = proxy ? &conn->proxy_ntlm_state : &conn->http_ntlm_state;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `proxypasswd`

```
    userp = data->state.aptr.proxyuser;
    passwdp = data->state.aptr.proxypasswd;
    service = data->set.str[STRING_PROXY_SERVICE_NAME] ?
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `proxyuser`

```
#ifndef CURL_DISABLE_PROXY
    allocuserpwd = &data->state.aptr.proxyuserpwd;
    userp = data->state.aptr.proxyuser;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `proxyuserpwd`

```
#ifndef CURL_DISABLE_PROXY
    allocuserpwd = &data->state.aptr.proxyuserpwd;
    userp = data->state.aptr.proxyuser;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_ntlm_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `rejected`

```
      else if(*state == NTLMSTATE_TYPE3) {
        infof(data, "NTLM handshake rejected");
        Curl_http_auth_cleanup_ntlm(conn);
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `requests`

```
  /* connection is already authenticated, do not send a header in future
   * requests so go directly to NTLMSTATE_LAST */
  if(*state == NTLMSTATE_TY...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `rest`

```
                         bool proxy,         /* if proxy or not */
                         const char *header) /* rest of the www-authenticate:
     ...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `restarted`

```
      if(*state == NTLMSTATE_LAST) {
        infof(data, "NTLM auth restarted");
        Curl_http_auth_cleanup_ntlm(conn);
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `result`

```
  curlntlm *state;
  CURLcode result = CURLE_OK;
  struct connectdata *conn = data->conn;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `return`

```
      if(result)
        return result;

```

[↑ Back to docs](http_ntlm_c_docs.md)


## S

### `SECPKG_ATTR_ENDPOINT_BINDINGS`

```
  }
#ifdef SECPKG_ATTR_ENDPOINT_BINDINGS
  ntlm->sslContext = conn->sslContext;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `SSL`

```

/* SSL backend-specific #if branches in this file must be kept in the order
   documented in curl_ntlm_core. */
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `STRING_PROXY_SERVICE_NAME`

```
    passwdp = data->state.aptr.proxypasswd;
    service = data->set.str[STRING_PROXY_SERVICE_NAME] ?
      data->set.str[STRING_PROXY_SERVICE_NAME] : ...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `STRING_SERVICE_NAME`

```
    passwdp = data->state.aptr.passwd;
    service = data->set.str[STRING_SERVICE_NAME] ?
      data->set.str[STRING_SERVICE_NAME] : "HTTP";
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `safe`

```
  if(!s_hSecDll) {
    /* not thread safe and leaks - use curl_global_init() to avoid */
    CURLcode err = Curl_sspi_global_init();
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `send`

```
#include "urldata.h"
#include "sendf.h"
#include "strcase.h"
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `sendf`

```
#include "urldata.h"
#include "sendf.h"
#include "strcase.h"
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `server`

```
  /* point to the address of the pointer that holds the string to send to the
     server, which is for a plain host or for an HTTP proxy */
  char **...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `service`

```

  /* point to the username, password, service and host */
  const char *userp;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `size_t`

```
      unsigned char *hdr;
      size_t hdrlen;

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `sourceforge`

```
 *
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `specific`

```

/* SSL backend-specific #if branches in this file must be kept in the order
   documented in curl_ntlm_core. */
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `start`

```
      if(*state == NTLMSTATE_LAST) {
        infof(data, "NTLM auth restarted");
        Curl_http_auth_cleanup_ntlm(conn);
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `state`

```
  struct ntlmdata *ntlm;
  curlntlm *state;
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `strcase`

```
#include "sendf.h"
#include "strcase.h"
#include "http_ntlm.h"
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `string`

```

  /* point to the address of the pointer that holds the string to send to the
     server, which is for a plain host or for an HTTP proxy */
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `strlen`

```
  if(checkprefix("NTLM", header)) {
    header += strlen("NTLM");

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `struct`

```

CURLcode Curl_input_ntlm(struct Curl_easy *data,
                         bool proxy,         /* if proxy or not */
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `switch`

```

  switch(*state) {
  case NTLMSTATE_TYPE1:
```

[↑ Back to docs](http_ntlm_c_docs.md)


## T

### `TRUE`

```
          *state = NTLMSTATE_TYPE3; /* we send a type-3 */
          authp->done = TRUE;
        }
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `that`

```

  /* point to the address of the pointer that holds the string to send to the
     server, which is for a plain host or for an HTTP proxy */
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `thread`

```
  if(!s_hSecDll) {
    /* not thread safe and leaks - use curl_global_init() to avoid */
    CURLcode err = Curl_sspi_global_init();
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `type`

```
        Curl_bufref_set(&hdrbuf, hdr, hdrlen, curl_free);
        result = Curl_auth_decode_ntlm_type2_message(data, &hdrbuf, ntlm);
        Curl_bufr...
```

[↑ Back to docs](http_ntlm_c_docs.md)


## U

### `USE_NTLM`

```

#if !defined(CURL_DISABLE_HTTP) && defined(USE_NTLM)

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `USE_WINDOWS_SSPI`

```
   documented in curl_ntlm_core. */
#if defined(USE_WINDOWS_SSPI)
#include "curl_sspi.h"
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `unsigned`

```
    if(*header) {
      unsigned char *hdr;
      size_t hdrlen;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `user`

```
     server, which is for a plain host or for an HTTP proxy */
  char **allocuserpwd;

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `username`

```

  /* point to the username, password, service and host */
  const char *userp;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `userp`

```
     server, which is for a plain host or for an HTTP proxy */
  char **allocuserpwd;

```

[↑ Back to docs](http_ntlm_c_docs.md)

### `userpwd`

```
     server, which is for a plain host or for an HTTP proxy */
  char **allocuserpwd;

```

[↑ Back to docs](http_ntlm_c_docs.md)


## V

### `vauth`

```
#include "curl_base64.h"
#include "vauth/vauth.h"
#include "url.h"
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `void`

```
  if(!s_hSecDll) {
    /* not thread safe and leaks - use curl_global_init() to avoid */
    CURLcode err = Curl_sspi_global_init();
```

[↑ Back to docs](http_ntlm_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `weird`

```
  case NTLMSTATE_TYPE1:
  default: /* for the weird cases we (re)start here */
    /* Create a type-1 message */
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `while`

```

    while(*header && ISSPACE(*header))
      header++;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `with`

```
{
  /* point to the correct struct with this */
  struct ntlmdata *ntlm;
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `www`

```
 * https://davenport.sourceforge.net/ntlm.html
 * https://www.innovation.ch/java/ntlm.html
 */
```

[↑ Back to docs](http_ntlm_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_ntlm_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_ntlm_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
