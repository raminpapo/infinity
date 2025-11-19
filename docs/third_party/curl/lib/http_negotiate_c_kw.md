# Keywords Index: http_negotiate.c

**Source:** `third_party/curl/lib/http_negotiate.c`
**Total Keywords:** 222

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `already`

```
  if(*state == GSS_AUTHDONE || *state == GSS_AUTHSUCC) {
    /* connection is already authenticated,
     * do not send a header in future requests */
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `any`

```

  /* Obtain the input token, if any */
  header += strlen("Negotiate");
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `aprintf`

```

    userp = aprintf("%sAuthorization: Negotiate %s\r\n", proxy ? "Proxy-" : "",
                    base64);
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `aptr`

```
#ifndef CURL_DISABLE_PROXY
      Curl_safefree(data->state.aptr.proxyuserpwd);
      data->state.aptr.proxyuserpwd = userp;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `auth`

```
#include "http_negotiate.h"
#include "vauth/vauth.h"

```

[↑ Back to docs](http_negotiate_c_docs.md)

### `authenticated`

```
      if(result == CURLE_AUTH_ERROR) {
        /* negotiate auth failed, let's continue unauthenticated to stay
         * compatible with the behavio...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `authentication`

```
    else if(state != GSS_AUTHNONE) {
      /* The server rejected our authentication and has not supplied any more
      negotiation mechanisms */
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `authhost`

```
    neg_ctx = &conn->negotiate;
    authp = &data->state.authhost;
    state = &conn->http_negotiate_state;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `authp`

```
  struct negotiatedata *neg_ctx;
  struct auth *authp;
  curlnegotiate *state;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `authproxy`

```
    neg_ctx = &conn->proxyneg;
    authp = &data->state.authproxy;
    state = &conn->proxy_negotiate_state;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_negotiate_c_docs.md)


## B

### `base64`

```
  curlnegotiate *state;
  char *base64 = NULL;
  size_t len = 0;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `before`

```
        /* negotiate auth failed, let's continue unauthenticated to stay
         * compatible with the behavior before curl-7_64_0-158-g6c6035532 */
...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `behavior`

```
        /* negotiate auth failed, let's continue unauthenticated to stay
         * compatible with the behavior before curl-7_64_0-158-g6c6035532 */
...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `binding`

```

  /* Supports SSL channel binding for Windows ISS extended protection */
#if defined(USE_WINDOWS_SSPI) && defined(SECPKG_ATTR_ENDPOINT_BINDINGS)
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `bool`

```
CURLcode Curl_input_negotiate(struct Curl_easy *data, struct connectdata *conn,
                              bool proxy, const char *header)
{
```

[↑ Back to docs](http_negotiate_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `CURLE_AUTH_ERROR`

```
      result = Curl_input_negotiate(data, conn, proxy, "Negotiate");
      if(result == CURLE_AUTH_ERROR) {
        /* negotiate auth failed, let's co...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `CURLE_LOGIN_DENIED`

```
      Curl_http_auth_cleanup_negotiate(conn);
      return CURLE_LOGIN_DENIED;
    }
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
#else
    return CURLE_NOT_BUILT_IN;
#endif
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `CURLE_OK`

```
        authp->done = TRUE;
        return CURLE_OK;
      }
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    if(!userp) {
      return CURLE_OUT_OF_MEMORY;
    }
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `CURL_DISABLE_HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && defined(USE_SPNEGO)

```

[↑ Back to docs](http_negotiate_c_docs.md)

### `CURL_DISABLE_PROXY`

```
  if(proxy) {
#ifndef CURL_DISABLE_PROXY
    userp = conn->http_proxy.user;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `CURLcode`

```

CURLcode Curl_input_negotiate(struct Curl_easy *data, struct connectdata *conn,
                              bool proxy, const char *header)
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `Curl_auth_cleanup_spnego`

```

  Curl_auth_cleanup_spnego(&conn->negotiate);
  Curl_auth_cleanup_spnego(&conn->proxyneg);
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `Curl_auth_create_spnego_message`

```

    result = Curl_auth_create_spnego_message(neg_ctx, &base64, &len);
    if(result)
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `Curl_auth_decode_spnego_message`

```
  /* Initialize the security context and decode our challenge */
  result = Curl_auth_decode_spnego_message(data, userp, passwdp, service,
           ...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `Curl_easy`

```

CURLcode Curl_input_negotiate(struct Curl_easy *data, struct connectdata *conn,
                              bool proxy, const char *header)
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `Curl_http_auth_cleanup_negotiate`

```
      infof(data, "Negotiate auth restarted");
      Curl_http_auth_cleanup_negotiate(conn);
    }
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `Curl_input_negotiate`

```

CURLcode Curl_input_negotiate(struct Curl_easy *data, struct connectdata *conn,
                              bool proxy, const char *header)
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `Curl_output_negotiate`

```

CURLcode Curl_output_negotiate(struct Curl_easy *data,
                               struct connectdata *conn, bool proxy)
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `Curl_safefree`

```
#ifndef CURL_DISABLE_PROXY
      Curl_safefree(data->state.aptr.proxyuserpwd);
      data->state.aptr.proxyuserpwd = userp;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `challenge`

```

  /* Initialize the security context and decode our challenge */
  result = Curl_auth_decode_spnego_message(data, userp, passwdp, service,
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `channel`

```

  /* Supports SSL channel binding for Windows ISS extended protection */
#if defined(USE_WINDOWS_SSPI) && defined(SECPKG_ATTR_ENDPOINT_BINDINGS)
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `char`

```
CURLcode Curl_input_negotiate(struct Curl_easy *data, struct connectdata *conn,
                              bool proxy, const char *header)
{
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `cleanup`

```
      infof(data, "Negotiate auth restarted");
      Curl_http_auth_cleanup_negotiate(conn);
    }
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `compatible`

```
        /* negotiate auth failed, let's continue unauthenticated to stay
         * compatible with the behavior before curl-7_64_0-158-g6c6035532 */
...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `conn`

```

CURLcode Curl_input_negotiate(struct Curl_easy *data, struct connectdata *conn,
                              bool proxy, const char *header)
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `connectdata`

```

CURLcode Curl_input_negotiate(struct Curl_easy *data, struct connectdata *conn,
                              bool proxy, const char *header)
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `connection`

```
  if(*state == GSS_AUTHDONE || *state == GSS_AUTHSUCC) {
    /* connection is already authenticated,
     * do not send a header in future requests */
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `const`

```
CURLcode Curl_input_negotiate(struct Curl_easy *data, struct connectdata *conn,
                              bool proxy, const char *header)
{
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `context`

```

  /* Initialize the security context and decode our challenge */
  result = Curl_auth_decode_spnego_message(data, userp, passwdp, service,
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `continue`

```
      if(result == CURLE_AUTH_ERROR) {
        /* negotiate auth failed, let's continue unauthenticated to stay
         * compatible with the behavio...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `correct`

```

  /* Point to the correct struct with this */
  struct negotiatedata *neg_ctx;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](http_negotiate_c_docs.md)

### `curlnegotiate`

```
  struct negotiatedata *neg_ctx;
  curlnegotiate state;

```

[↑ Back to docs](http_negotiate_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `data`

```

#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `decode`

```

  /* Initialize the security context and decode our challenge */
  result = Curl_auth_decode_spnego_message(data, userp, passwdp, service,
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_HTTP) && defined(USE_SPNEGO)

```

[↑ Back to docs](http_negotiate_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `done`

```

  authp->done = FALSE;

```

[↑ Back to docs](http_negotiate_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `else`

```
    state = conn->proxy_negotiate_state;
#else
    return CURLE_NOT_BUILT_IN;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `empty`

```

  /* Not set means empty */
  if(!userp)
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `endif`

```
    return CURLE_NOT_BUILT_IN;
#endif
  }
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `existing`

```
      infof(data, "Curl_output_negotiate, "
            "no persistent authentication: cleanup existing context");
      Curl_http_auth_cleanup_negoti...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `extended`

```

  /* Supports SSL channel binding for Windows ISS extended protection */
#if defined(USE_WINDOWS_SSPI) && defined(SECPKG_ATTR_ENDPOINT_BINDINGS)
```

[↑ Back to docs](http_negotiate_c_docs.md)


## F

### `FALSE`

```

  authp->done = FALSE;

```

[↑ Back to docs](http_negotiate_c_docs.md)

### `failed`

```
      if(result == CURLE_AUTH_ERROR) {
        /* negotiate auth failed, let's continue unauthenticated to stay
         * compatible with the behavio...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `for`

```

  /* Supports SSL channel binding for Windows ISS extended protection */
#if defined(USE_WINDOWS_SSPI) && defined(SECPKG_ATTR_ENDPOINT_BINDINGS)
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `free`

```
#ifndef CURL_DISABLE_PROXY
      Curl_safefree(data->state.aptr.proxyuserpwd);
      data->state.aptr.proxyuserpwd = userp;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `future`

```
    /* connection is already authenticated,
     * do not send a header in future requests */
    authp->done = TRUE;
```

[↑ Back to docs](http_negotiate_c_docs.md)


## G

### `GSS_AUTHDONE`

```
  if(neg_ctx->noauthpersist ||
     (*state != GSS_AUTHDONE && *state != GSS_AUTHSUCC)) {

```

[↑ Back to docs](http_negotiate_c_docs.md)

### `GSS_AUTHNONE`

```
    }
    else if(state != GSS_AUTHNONE) {
      /* The server rejected our authentication and has not supplied any more
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `GSS_AUTHRECV`

```

  if(*state == GSS_AUTHRECV) {
    if(neg_ctx->havenegdata) {
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `GSS_AUTHSENT`

```

    *state = GSS_AUTHSENT;
  #ifdef HAVE_GSSAPI
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `GSS_AUTHSUCC`

```
  if(!len) {
    if(state == GSS_AUTHSUCC) {
      infof(data, "Negotiate auth restarted");
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `GSS_S_COMPLETE`

```
  #ifdef HAVE_GSSAPI
    if(neg_ctx->status == GSS_S_COMPLETE ||
       neg_ctx->status == GSS_S_CONTINUE_NEEDED) {
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `GSS_S_CONTINUE_NEEDED`

```
    if(neg_ctx->status == GSS_S_COMPLETE ||
       neg_ctx->status == GSS_S_CONTINUE_NEEDED) {
      *state = GSS_AUTHDONE;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `g6c6035532`

```
        /* negotiate auth failed, let's continue unauthenticated to stay
         * compatible with the behavior before curl-7_64_0-158-g6c6035532 */
...
```

[↑ Back to docs](http_negotiate_c_docs.md)


## H

### `HAVE_GSSAPI`

```
    *state = GSS_AUTHSENT;
  #ifdef HAVE_GSSAPI
    if(neg_ctx->status == GSS_S_COMPLETE ||
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && defined(USE_SPNEGO)

```

[↑ Back to docs](http_negotiate_c_docs.md)

### `has`

```
    else if(state != GSS_AUTHNONE) {
      /* The server rejected our authentication and has not supplied any more
      negotiation mechanisms */
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `havemultiplerequests`

```
    if(neg_ctx->havenegdata) {
      neg_ctx->havemultiplerequests = TRUE;
    }
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `havenegdata`

```
  len = strlen(header);
  neg_ctx->havenegdata = len != 0;
  if(!len) {
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `havenoauthpersist`

```
  else if(*state == GSS_AUTHSUCC) {
    if(!neg_ctx->havenoauthpersist) {
      neg_ctx->noauthpersist = !neg_ctx->havemultiplerequests;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `header`

```
CURLcode Curl_input_negotiate(struct Curl_easy *data, struct connectdata *conn,
                              bool proxy, const char *header)
{
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `host`

```

  /* Point to the username, password, service and host */
  const char *userp;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `http_negotiate`

```
#include "sendf.h"
#include "http_negotiate.h"
#include "vauth/vauth.h"
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `http_negotiate_state`

```
    neg_ctx = &conn->negotiate;
    state = conn->http_negotiate_state;
  }
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `http_proxy`

```
#ifndef CURL_DISABLE_PROXY
    userp = conn->http_proxy.user;
    passwdp = conn->http_proxy.passwd;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_negotiate_c_docs.md)


## I

### `ISBLANK`

```
  header += strlen("Negotiate");
  while(*header && ISBLANK(*header))
    header++;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `ISS`

```

  /* Supports SSL channel binding for Windows ISS extended protection */
#if defined(USE_WINDOWS_SSPI) && defined(SECPKG_ATTR_ENDPOINT_BINDINGS)
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `Initialize`

```

  /* Initialize the security context and decode our challenge */
  result = Curl_auth_decode_spnego_message(data, userp, passwdp, service,
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `ifdef`

```
    *state = GSS_AUTHSENT;
  #ifdef HAVE_GSSAPI
    if(neg_ctx->status == GSS_S_COMPLETE ||
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `ifndef`

```
  if(proxy) {
#ifndef CURL_DISABLE_PROXY
    userp = conn->http_proxy.user;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](http_negotiate_c_docs.md)

### `infof`

```
    if(state == GSS_AUTHSUCC) {
      infof(data, "Negotiate auth restarted");
      Curl_http_auth_cleanup_negotiate(conn);
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `input`

```

CURLcode Curl_input_negotiate(struct Curl_easy *data, struct connectdata *conn,
                              bool proxy, const char *header)
```

[↑ Back to docs](http_negotiate_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_negotiate_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `len`

```
  CURLcode result;
  size_t len;

```

[↑ Back to docs](http_negotiate_c_docs.md)

### `let`

```
      if(result == CURLE_AUTH_ERROR) {
        /* negotiate auth failed, let's continue unauthenticated to stay
         * compatible with the behavio...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_negotiate_c_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `means`

```

  /* Not set means empty */
  if(!userp)
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `mechanisms`

```
      /* The server rejected our authentication and has not supplied any more
      negotiation mechanisms */
      Curl_http_auth_cleanup_negotiate(c...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](http_negotiate_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `more`

```
    else if(state != GSS_AUTHNONE) {
      /* The server rejected our authentication and has not supplied any more
      negotiation mechanisms */
```

[↑ Back to docs](http_negotiate_c_docs.md)


## N

### `NULL`

```
  curlnegotiate *state;
  char *base64 = NULL;
  size_t len = 0;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `Negotiate`

```
  /* Obtain the input token, if any */
  header += strlen("Negotiate");
  while(*header && ISBLANK(*header))
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `Not`

```

  /* Not set means empty */
  if(!userp)
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `name`

```

  /* Point to the username, password, service and host */
  const char *userp;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `neg_ctx`

```
  /* Point to the correct struct with this */
  struct negotiatedata *neg_ctx;
  curlnegotiate state;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `negotiate`

```
#include "sendf.h"
#include "http_negotiate.h"
#include "vauth/vauth.h"
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `negotiatedata`

```
  /* Point to the correct struct with this */
  struct negotiatedata *neg_ctx;
  curlnegotiate state;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `negotiation`

```
      /* The server rejected our authentication and has not supplied any more
      negotiation mechanisms */
      Curl_http_auth_cleanup_negotiate(c...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `noauthpersist`

```
  else if(*state == GSS_AUTHSUCC) {
    if(!neg_ctx->havenoauthpersist) {
      neg_ctx->noauthpersist = !neg_ctx->havemultiplerequests;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `not`

```
    else if(state != GSS_AUTHNONE) {
      /* The server rejected our authentication and has not supplied any more
      negotiation mechanisms */
```

[↑ Back to docs](http_negotiate_c_docs.md)


## O

### `Obtain`

```

  /* Obtain the input token, if any */
  header += strlen("Negotiate");
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `our`

```
    else if(state != GSS_AUTHNONE) {
      /* The server rejected our authentication and has not supplied any more
      negotiation mechanisms */
```

[↑ Back to docs](http_negotiate_c_docs.md)


## P

### `Point`

```

  /* Point to the username, password, service and host */
  const char *userp;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `Proxy`

```

    userp = aprintf("%sAuthorization: Negotiate %s\r\n", proxy ? "Proxy-" : "",
                    base64);
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `passwd`

```
  const char *userp;
  const char *passwdp;
  const char *service;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `passwdp`

```
  const char *userp;
  const char *passwdp;
  const char *service;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `password`

```

  /* Point to the username, password, service and host */
  const char *userp;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `persistent`

```
      infof(data, "Curl_output_negotiate, "
            "no persistent authentication: cleanup existing context");
      Curl_http_auth_cleanup_negoti...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `protection`

```

  /* Supports SSL channel binding for Windows ISS extended protection */
#if defined(USE_WINDOWS_SSPI) && defined(SECPKG_ATTR_ENDPOINT_BINDINGS)
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `proxy`

```
CURLcode Curl_input_negotiate(struct Curl_easy *data, struct connectdata *conn,
                              bool proxy, const char *header)
{
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `proxy_negotiate_state`

```
    neg_ctx = &conn->proxyneg;
    state = conn->proxy_negotiate_state;
#else
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `proxyneg`

```
    host = conn->http_proxy.host.name;
    neg_ctx = &conn->proxyneg;
    state = conn->proxy_negotiate_state;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `proxyuserpwd`

```
#ifndef CURL_DISABLE_PROXY
      Curl_safefree(data->state.aptr.proxyuserpwd);
      data->state.aptr.proxyuserpwd = userp;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_negotiate_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `rejected`

```
    else if(state != GSS_AUTHNONE) {
      /* The server rejected our authentication and has not supplied any more
      negotiation mechanisms */
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `requests`

```
    if(neg_ctx->havenegdata) {
      neg_ctx->havemultiplerequests = TRUE;
    }
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `restarted`

```
    if(state == GSS_AUTHSUCC) {
      infof(data, "Negotiate auth restarted");
      Curl_http_auth_cleanup_negotiate(conn);
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `result`

```
{
  CURLcode result;
  size_t len;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `return`

```
#else
    return CURLE_NOT_BUILT_IN;
#endif
```

[↑ Back to docs](http_negotiate_c_docs.md)


## S

### `SECPKG_ATTR_ENDPOINT_BINDINGS`

```
  /* Supports SSL channel binding for Windows ISS extended protection */
#if defined(USE_WINDOWS_SSPI) && defined(SECPKG_ATTR_ENDPOINT_BINDINGS)
  neg...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `SEC_E_OK`

```
  #ifdef USE_WINDOWS_SSPI
    if(neg_ctx->status == SEC_E_OK ||
       neg_ctx->status == SEC_I_CONTINUE_NEEDED) {
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `SEC_I_CONTINUE_NEEDED`

```
    if(neg_ctx->status == SEC_E_OK ||
       neg_ctx->status == SEC_I_CONTINUE_NEEDED) {
      *state = GSS_AUTHDONE;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `SSL`

```

  /* Supports SSL channel binding for Windows ISS extended protection */
#if defined(USE_WINDOWS_SSPI) && defined(SECPKG_ATTR_ENDPOINT_BINDINGS)
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `STRING_PROXY_SERVICE_NAME`

```
    passwdp = conn->http_proxy.passwd;
    service = data->set.str[STRING_PROXY_SERVICE_NAME] ?
              data->set.str[STRING_PROXY_SERVICE_NAME]...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `STRING_SERVICE_NAME`

```
    passwdp = conn->passwd;
    service = data->set.str[STRING_SERVICE_NAME] ?
              data->set.str[STRING_SERVICE_NAME] : "HTTP";
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `Supports`

```

  /* Supports SSL channel binding for Windows ISS extended protection */
#if defined(USE_WINDOWS_SSPI) && defined(SECPKG_ATTR_ENDPOINT_BINDINGS)
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `security`

```

  /* Initialize the security context and decode our challenge */
  result = Curl_auth_decode_spnego_message(data, userp, passwdp, service,
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `send`

```
#include "urldata.h"
#include "sendf.h"
#include "http_negotiate.h"
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `sendf`

```
#include "urldata.h"
#include "sendf.h"
#include "http_negotiate.h"
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `server`

```
    else if(state != GSS_AUTHNONE) {
      /* The server rejected our authentication and has not supplied any more
      negotiation mechanisms */
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `service`

```

  /* Point to the username, password, service and host */
  const char *userp;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](http_negotiate_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `size_t`

```
  CURLcode result;
  size_t len;

```

[↑ Back to docs](http_negotiate_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `state`

```
  struct negotiatedata *neg_ctx;
  curlnegotiate state;

```

[↑ Back to docs](http_negotiate_c_docs.md)

### `status`

```
  #ifdef HAVE_GSSAPI
    if(neg_ctx->status == GSS_S_COMPLETE ||
       neg_ctx->status == GSS_S_CONTINUE_NEEDED) {
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `stay`

```
      if(result == CURLE_AUTH_ERROR) {
        /* negotiate auth failed, let's continue unauthenticated to stay
         * compatible with the behavio...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `strlen`

```
  /* Obtain the input token, if any */
  header += strlen("Negotiate");
  while(*header && ISBLANK(*header))
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `struct`

```

CURLcode Curl_input_negotiate(struct Curl_easy *data, struct connectdata *conn,
                              bool proxy, const char *header)
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `supplied`

```
    else if(state != GSS_AUTHNONE) {
      /* The server rejected our authentication and has not supplied any more
      negotiation mechanisms */
```

[↑ Back to docs](http_negotiate_c_docs.md)


## T

### `TRUE`

```
    if(neg_ctx->havenegdata) {
      neg_ctx->havemultiplerequests = TRUE;
    }
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `token`

```

  /* Obtain the input token, if any */
  header += strlen("Negotiate");
```

[↑ Back to docs](http_negotiate_c_docs.md)


## U

### `USE_SPNEGO`

```

#if !defined(CURL_DISABLE_HTTP) && defined(USE_SPNEGO)

```

[↑ Back to docs](http_negotiate_c_docs.md)

### `USE_WINDOWS_SSPI`

```
  /* Supports SSL channel binding for Windows ISS extended protection */
#if defined(USE_WINDOWS_SSPI) && defined(SECPKG_ATTR_ENDPOINT_BINDINGS)
  neg...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `unauthenticated`

```
      if(result == CURLE_AUTH_ERROR) {
        /* negotiate auth failed, let's continue unauthenticated to stay
         * compatible with the behavio...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `user`

```

  /* Point to the username, password, service and host */
  const char *userp;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `username`

```

  /* Point to the username, password, service and host */
  const char *userp;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `userp`

```
  /* Point to the username, password, service and host */
  const char *userp;
  const char *passwdp;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `userpwd`

```
#ifndef CURL_DISABLE_PROXY
      Curl_safefree(data->state.aptr.proxyuserpwd);
      data->state.aptr.proxyuserpwd = userp;
```

[↑ Back to docs](http_negotiate_c_docs.md)


## V

### `vauth`

```
#include "http_negotiate.h"
#include "vauth/vauth.h"

```

[↑ Back to docs](http_negotiate_c_docs.md)

### `void`

```

void Curl_http_auth_cleanup_negotiate(struct connectdata *conn)
{
```

[↑ Back to docs](http_negotiate_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `Windows`

```

  /* Supports SSL channel binding for Windows ISS extended protection */
#if defined(USE_WINDOWS_SSPI) && defined(SECPKG_ATTR_ENDPOINT_BINDINGS)
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `while`

```
  header += strlen("Negotiate");
  while(*header && ISBLANK(*header))
    header++;
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `with`

```

  /* Point to the correct struct with this */
  struct negotiatedata *neg_ctx;
```

[↑ Back to docs](http_negotiate_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_negotiate_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_negotiate_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
