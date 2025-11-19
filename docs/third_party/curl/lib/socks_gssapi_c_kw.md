# Keywords Index: socks_gssapi.c

**Source:** `third_party/curl/lib/socks_gssapi.c`
**Total Keywords:** 328

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `API`

```

#if defined(HAVE_GSSAPI) && !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `access`

```

  infof(data, "SOCKS5 access with%s protection granted.",
        (socksreq[0] == 0)?"out GSS-API data":
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `actualread`

```
  CURLcode code;
  ssize_t actualread;
  ssize_t nwritten;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `allocate`

```

  gss_release_buffer(&gss_status, &service); /* clear allocated memory */

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `allocated`

```

  gss_release_buffer(&gss_status, &service); /* clear allocated memory */

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `analyse`

```

    /* analyse response */

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `authenticated`

```

  /* Everything is good so far, user was authenticated! */
  gss_major_status = gss_inquire_context(&gss_minor_status, gss_context,
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `authentication`

```
      socksreq[0] = 1;    /* GSS-API subnegotiation version */
      socksreq[1] = 1;    /* authentication message type */
      us_length = htons((un...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)


## B

### `based`

```
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
   * The NEC reference implementations on which this is based is
   * therefore a...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `below`

```
   * Sending the encryption type in clear seems wrong. It should be
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
   * The NEC ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `break`

```
        gss_release_buffer(&min_stat, &status_string);
        break;
      }
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `buf`

```
    OM_uint32 msg_ctx = 0;
    gss_buffer_desc status_string = GSS_C_EMPTY_BUFFER;
    char buf[1024];
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `byte`

```

    /* ignore the first (VER) byte */
    if(socksreq[1] == 255) { /* status / message type */
```

[↑ Back to docs](socks_gssapi_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `CURLE_COULDNT_CONNECT`

```
    gss_release_name(&gss_status, &server);
    return CURLE_COULDNT_CONNECT;
  }
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    if(!service.value)
      return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `CURL_DISABLE_PROXY`

```

#if defined(HAVE_GSSAPI) && !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `CURLcode`

```

CURLcode Curl_SOCKS5_gssapi_negotiate(struct Curl_cfilter *cf,
                                      struct Curl_easy *data)
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `Could`

```
      failf(data,
            "Could not allocate memory for GSS-API authentication "
            "response token.");
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `Curl_SOCKS5_gssapi_negotiate`

```

CURLcode Curl_SOCKS5_gssapi_negotiate(struct Curl_cfilter *cf,
                                      struct Curl_easy *data)
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `Curl_blockread_all`

```

    result = Curl_blockread_all(cf, data, (char *)socksreq, 4, &actualread);
    if(result || (actualread != 4)) {
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `Curl_cfilter`

```

CURLcode Curl_SOCKS5_gssapi_negotiate(struct Curl_cfilter *cf,
                                      struct Curl_easy *data)
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `Curl_conn_cf_send`

```

      nwritten = Curl_conn_cf_send(cf->next, data, (char *)socksreq, 4, &code);
      if(code || (4 != nwritten)) {
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `Curl_easy`

```
 */
static int check_gss_err(struct Curl_easy *data,
                         OM_uint32 major_status,
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `Curl_gss_init_sec_context`

```
  for(;;) {
    gss_major_status = Curl_gss_init_sec_context(data,
                                                 &gss_minor_status,
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `Curl_krb5_mech_oid`

```
                                                 server,
                                                 &Curl_krb5_mech_oid,
                       ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `Curl_memdup`

```
    service.length = serviceptr_length;
    service.value = Curl_memdup(serviceptr, service.length);
    if(!service.value)
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `cfilters`

```
#include "sendf.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `char`

```
                         OM_uint32 minor_status,
                         const char *function)
{
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `check_gss_err`

```
 */
static int check_gss_err(struct Curl_easy *data,
                         OM_uint32 major_status,
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `clear`

```

  gss_release_buffer(&gss_status, &service); /* clear allocated memory */

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `code`

```
    while(!msg_ctx) {
      /* convert major status code (GSS-API error) to text */
      maj_stat = gss_display_status(&min_stat, major_status,
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `com`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `compuserve`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `conf_req`

```
   * The token is produced by encapsulating an octet containing the
   * required protection level using gss_seal()/gss_wrap() with conf_req
   * set ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `confidentiality`

```
  gss_enc = 0; /* no data protection */
  /* do confidentiality protection if supported */
  if(gss_ret_flags & GSS_C_CONF_FLAG)
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `conn`

```
#include "cfilters.h"
#include "connect.h"
#include "timeval.h"
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `connect`

```
#include "cfilters.h"
#include "connect.h"
#include "timeval.h"
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `connectdata`

```
{
  struct connectdata *conn = cf->conn;
  curl_socket_t sock = conn->sock[cf->sockindex];
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `const`

```
                         OM_uint32 minor_status,
                         const char *function)
{
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `containing`

```
   *
   * The token is produced by encapsulating an octet containing the
   * required protection level using gss_seal()/gss_wrap() with conf_req
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `context`

```

static gss_ctx_id_t gss_context = GSS_C_NO_CONTEXT;

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `convert`

```
    while(!msg_ctx) {
      /* convert major status code (GSS-API error) to text */
      maj_stat = gss_display_status(&min_stat, major_status,
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `create`

```
                   gss_minor_status, "gss_import_name()")) {
    failf(data, "Failed to create service name.");
    gss_release_name(&gss_status, &ser...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `curl_gssapi`

```

#include "curl_gssapi.h"
#include "urldata.h"
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `curl_socket_t`

```
  struct connectdata *conn = cf->conn;
  curl_socket_t sock = conn->sock[cf->sockindex];
  CURLcode code;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `curlx_nonblock`

```

  (void)curlx_nonblock(sock, FALSE);

```

[↑ Back to docs](socks_gssapi_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `data`

```
#include "curl_gssapi.h"
#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `defined`

```

#if defined(HAVE_GSSAPI) && !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `determine`

```
    gss_release_name(&gss_status, &gss_client_name);
    failf(data, "Failed to determine username.");
    return CURLE_COULDNT_CONNECT;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)


## E

### `Everything`

```

  /* Everything is good so far, user was authenticated! */
  gss_major_status = gss_inquire_context(&gss_minor_status, gss_context,
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `else`

```
  }
  else {
    service.value = malloc(serviceptr_length +
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `encapsulated`

```
   *
   *  - "token" is the GSS-API encapsulated protection level
   *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `encapsulating`

```
   *
   * The token is produced by encapsulating an octet containing the
   * required protection level using gss_seal()/gss_wrap() with conf_req
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `encryption`

```

  /* Do encryption */
  socksreq[0] = 1;    /* GSS-API subnegotiation version */
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `endif`

```

#endif /* HAVE_GSSAPI && !CURL_DISABLE_PROXY */

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `error`

```
/*
 * Helper GSS-API error functions.
 */
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `errors`

```
  /* As long as we need to keep sending some context info, and there is no  */
  /* errors, keep sending it...                                        ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `exchange`

```
  char             *user = NULL;
  unsigned char socksreq[4]; /* room for GSS-API exchange header only */
  const char *serviceptr = data->set.str[STR...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `extract`

```
   * Sending the encryption type in clear seems wrong. It should be
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
   * The NEC ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)


## F

### `FALSE`

```

  (void)curlx_nonblock(sock, FALSE);

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `Failed`

```
                   gss_minor_status, "gss_import_name()")) {
    failf(data, "Failed to create service name.");
    gss_release_name(&gss_status, &ser...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `failed`

```
    }
    failf(data, "GSS-API error: %s failed: %s", function, buf);
    return 1;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `failf`

```
    }
    failf(data, "GSS-API error: %s failed: %s", function, buf);
    return 1;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `far`

```

  /* Everything is good so far, user was authenticated! */
  gss_major_status = gss_inquire_context(&gss_minor_status, gss_context,
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `fault`

```
   * The NEC reference implementations on which this is based is
   * therefore at fault
   *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `field`

```
   *
   *  - "len" is the length of the "token" field in octets
   *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `first`

```

    /* ignore the first (VER) byte */
    if(socksreq[1] == 255) { /* status / message type */
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `for`

```
  char             *user = NULL;
  unsigned char socksreq[4]; /* room for GSS-API exchange header only */
  const char *serviceptr = data->set.str[STR...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `force`

```
        (gss_enc == 0)?"no":((gss_enc==1)?"integrity":"confidentiality"));
  /* force for the moment to no data protection */
  gss_enc = 0;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `free`

```
  infof(data, "SOCKS5 server authenticated user %s with GSS-API.",user);
  free(user);
  user = NULL;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `function`

```
/*
 * Helper GSS-API error functions.
 */
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `functions`

```
/*
 * Helper GSS-API error functions.
 */
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)


## G

### `GSS`

```

#if defined(HAVE_GSSAPI) && !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `GSS_C_CONF_FLAG`

```
  /* do confidentiality protection if supported */
  if(gss_ret_flags & GSS_C_CONF_FLAG)
    gss_enc = 2;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `GSS_C_EMPTY_BUFFER`

```
    OM_uint32 msg_ctx = 0;
    gss_buffer_desc status_string = GSS_C_EMPTY_BUFFER;
    char buf[1024];
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `GSS_C_GSS_CODE`

```
      maj_stat = gss_display_status(&min_stat, major_status,
                                    GSS_C_GSS_CODE,
                                    G...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `GSS_C_INTEG_FLAG`

```
  /* else do integrity protection */
  else if(gss_ret_flags & GSS_C_INTEG_FLAG)
    gss_enc = 1;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `GSS_C_MECH_CODE`

```
      maj_stat = gss_display_status(&min_stat, minor_status,
                                    GSS_C_MECH_CODE,
                                    ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `GSS_C_NO_BUFFER`

```
  gss_buffer_desc  gss_w_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc *gss_token = GSS_C_NO_BUFFER;
  gss_name_t       server = GSS_C_NO_NAME;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `GSS_C_NO_CONTEXT`

```

static gss_ctx_id_t gss_context = GSS_C_NO_CONTEXT;

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `GSS_C_NO_NAME`

```
  gss_buffer_desc *gss_token = GSS_C_NO_BUFFER;
  gss_name_t       server = GSS_C_NO_NAME;
  gss_name_t       gss_client_name = GSS_C_NO_NAME;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `GSS_C_NT_HOSTBASED_SERVICE`

```
    gss_major_status = gss_import_name(&gss_minor_status, &service,
                                       GSS_C_NT_HOSTBASED_SERVICE, &server);
  }
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `GSS_C_NULL_OID`

```
                                    GSS_C_GSS_CODE,
                                    GSS_C_NULL_OID,
                                    &msg_ctx, ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `GSS_C_QOP_DEFAULT`

```
    gss_major_status = gss_wrap(&gss_minor_status, gss_context, 0,
                                GSS_C_QOP_DEFAULT, &gss_send_token,
               ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `GSS_ERROR`

```
{
  if(GSS_ERROR(major_status)) {
    OM_uint32 maj_stat, min_stat;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `GSS_S_COMPLETE`

```
                                    &msg_ctx, &status_string);
      if(maj_stat == GSS_S_COMPLETE) {
        if(sizeof(buf) > len + status_string.len...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `GSS_S_CONTINUE_NEEDED`

```
    gss_release_buffer(&gss_status, &gss_recv_token);
    if(gss_major_status != GSS_S_CONTINUE_NEEDED)
      break;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `good`

```

  /* Everything is good so far, user was authenticated! */
  gss_major_status = gss_inquire_context(&gss_minor_status, gss_context,
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `granted`

```

  infof(data, "SOCKS5 access with%s protection granted.",
        (socksreq[0] == 0)?"out GSS-API data":
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_buffer_desc`

```
    OM_uint32 msg_ctx = 0;
    gss_buffer_desc status_string = GSS_C_EMPTY_BUFFER;
    char buf[1024];
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_client_name`

```
  gss_name_t       server = GSS_C_NO_NAME;
  gss_name_t       gss_client_name = GSS_C_NO_NAME;
  unsigned short   us_length;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_conf_state`

```
  OM_uint32 gss_ret_flags;
  int gss_conf_state, gss_enc;
  gss_buffer_desc  service = GSS_C_EMPTY_BUFFER;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_context`

```

static gss_ctx_id_t gss_context = GSS_C_NO_CONTEXT;

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_ctx_id_t`

```

static gss_ctx_id_t gss_context = GSS_C_NO_CONTEXT;

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_delete_sec_context`

```
      gss_release_buffer(&gss_status, &gss_send_token);
      gss_delete_sec_context(&gss_status, &gss_context, NULL);
      failf(data, "Failed to in...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_display_name`

```
  }
  gss_major_status = gss_display_name(&gss_minor_status, gss_client_name,
                                      &gss_send_token, NULL);
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_display_status`

```
      /* convert major status code (GSS-API error) to text */
      maj_stat = gss_display_status(&min_stat, major_status,
                           ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_enc`

```
  OM_uint32 gss_ret_flags;
  int gss_conf_state, gss_enc;
  gss_buffer_desc  service = GSS_C_EMPTY_BUFFER;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_import_name`

```

    gss_major_status = gss_import_name(&gss_minor_status, &service,
                                       (gss_OID) GSS_C_NULL_OID, &server);
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_init_sec_context`

```
  for(;;) {
    gss_major_status = Curl_gss_init_sec_context(data,
                                                 &gss_minor_status,
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_inquire_context`

```
  /* Everything is good so far, user was authenticated! */
  gss_major_status = gss_inquire_context(&gss_minor_status, gss_context,
                  ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_major_status`

```
  int result;
  OM_uint32 gss_major_status, gss_minor_status, gss_status;
  OM_uint32 gss_ret_flags;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_minor_status`

```
  int result;
  OM_uint32 gss_major_status, gss_minor_status, gss_status;
  OM_uint32 gss_ret_flags;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_name_t`

```
  gss_buffer_desc *gss_token = GSS_C_NO_BUFFER;
  gss_name_t       server = GSS_C_NO_NAME;
  gss_name_t       gss_client_name = GSS_C_NO_NAME;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_recv_token`

```
  gss_buffer_desc  gss_send_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc  gss_recv_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc  gss_w_token = GSS_C...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_release_buffer`

```
        }
        gss_release_buffer(&min_stat, &status_string);
        break;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_release_name`

```
    failf(data, "Failed to create service name.");
    gss_release_name(&gss_status, &server);
    return CURLE_COULDNT_CONNECT;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_ret_flags`

```
  OM_uint32 gss_major_status, gss_minor_status, gss_status;
  OM_uint32 gss_ret_flags;
  int gss_conf_state, gss_enc;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_seal`

```
   * Sending the encryption type in clear seems wrong. It should be
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
   * The NEC ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_send_token`

```
  gss_buffer_desc  service = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc  gss_send_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc  gss_recv_token = GSS_C_EMP...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_status`

```
  int result;
  OM_uint32 gss_major_status, gss_minor_status, gss_status;
  OM_uint32 gss_ret_flags;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_token`

```
  gss_buffer_desc  gss_w_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc *gss_token = GSS_C_NO_BUFFER;
  gss_name_t       server = GSS_C_NO_NAME;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_unseal`

```
   * required protection level using gss_seal()/gss_wrap() with conf_req
   * set to FALSE. The token is verified using gss_unseal()/
   * gss_unwrap(...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_unwrap`

```
   * set to FALSE. The token is verified using gss_unseal()/
   * gss_unwrap().
   *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_w_token`

```
  gss_buffer_desc  gss_recv_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc  gss_w_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc *gss_token = GSS_C_NO_B...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `gss_wrap`

```
   * Sending the encryption type in clear seems wrong. It should be
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
   * The NEC ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)


## H

### `HAVE_GSSAPI`

```

#if defined(HAVE_GSSAPI) && !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `Helper`

```
/*
 * Helper GSS-API error functions.
 */
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `header`

```
  char             *user = NULL;
  unsigned char socksreq[4]; /* room for GSS-API exchange header only */
  const char *serviceptr = data->set.str[STR...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `here`

```

  /* As long as we need to keep sending some context info, and there is no  */
  /* errors, keep sending it...                                       ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `host`

```
    service.value = malloc(serviceptr_length +
                           strlen(conn->socks_proxy.host.name) + 2);
    if(!service.value)
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `htons`

```
      socksreq[1] = 1;    /* authentication message type */
      us_length = htons((unsigned short)gss_send_token.length);
      memcpy(socksreq + 2,...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `Invalid`

```
    if(socksreq[1] != 1) { /* status / message type */
      failf(data, "Invalid GSS-API authentication response type (%d %d).",
            socksreq...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `ignore`

```

    /* ignore the first (VER) byte */
    if(socksreq[1] == 255) { /* status / message type */
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `implementations`

```
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
   * The NEC reference implementations on which this is based is
   * therefore a...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `info`

```

  /* As long as we need to keep sending some context info, and there is no  */
  /* errors, keep sending it...                                       ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `infof`

```
  gss_release_buffer(&gss_status, &gss_send_token);
  infof(data, "SOCKS5 server authenticated user %s with GSS-API.",user);
  free(user);
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `initial`

```
      gss_delete_sec_context(&gss_status, &gss_context, NULL);
      failf(data, "Failed to initial GSS-API token.");
      return CURLE_COULDNT_CONNE...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `integrity`

```
    gss_enc = 2;
  /* else do integrity protection */
  else if(gss_ret_flags & GSS_C_INTEG_FLAG)
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `into`

```
      gss_delete_sec_context(&gss_status, &gss_context, NULL);
      failf(data, "Failed to wrap GSS-API encryption value into token.");
      return ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `keep`

```

  /* As long as we need to keep sending some context info, and there is no  */
  /* errors, keep sending it...                                       ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)


## L

### `LEN`

```
   * +----+------+-----+----------------+
   * |VER | MTYP | LEN |     TOKEN      |
   * +----+------+----------------------+
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `len`

```
    char buf[1024];
    size_t len;

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `length`

```
      if(maj_stat == GSS_S_COMPLETE) {
        if(sizeof(buf) > len + status_string.length + 1) {
          strcpy(buf + len, (char *) status_string.v...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `level`

```
   *  - "mtyp" is the message type, here 2 to represent a protection
   *    -level negotiation message
   *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `like`

```

  /*   GSS-API request looks like
   * +----+------+-----+----------------+
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `long`

```

  /* As long as we need to keep sending some context info, and there is no  */
  /* errors, keep sending it...                                       ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `looks`

```

  /*   GSS-API request looks like
   * +----+------+-----+----------------+
```

[↑ Back to docs](socks_gssapi_c_docs.md)


## M

### `MTYP`

```
   * +----+------+-----+----------------+
   * |VER | MTYP | LEN |     TOKEN      |
   * +----+------+----------------------+
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `Markus`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `Moeller`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `maj_stat`

```
  if(GSS_ERROR(major_status)) {
    OM_uint32 maj_stat, min_stat;
    OM_uint32 msg_ctx = 0;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `major`

```
static int check_gss_err(struct Curl_easy *data,
                         OM_uint32 major_status,
                         OM_uint32 minor_status,
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `major_status`

```
static int check_gss_err(struct Curl_easy *data,
                         OM_uint32 major_status,
                         OM_uint32 minor_status,
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `malloc`

```
  else {
    service.value = malloc(serviceptr_length +
                           strlen(conn->socks_proxy.host.name) + 2);
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `markus_moeller`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `memcpy`

```
      us_length = htons((unsigned short)gss_send_token.length);
      memcpy(socksreq + 2, &us_length, sizeof(short));

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `message`

```
      socksreq[0] = 1;    /* GSS-API subnegotiation version */
      socksreq[1] = 1;    /* authentication message type */
      us_length = htons((un...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `min_stat`

```
  if(GSS_ERROR(major_status)) {
    OM_uint32 maj_stat, min_stat;
    OM_uint32 msg_ctx = 0;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `minor`

```
                         OM_uint32 major_status,
                         OM_uint32 minor_status,
                         const char *function)
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `minor_status`

```
                         OM_uint32 major_status,
                         OM_uint32 minor_status,
                         const char *function)
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `moment`

```
        (gss_enc == 0)?"no":((gss_enc==1)?"integrity":"confidentiality"));
  /* force for the moment to no data protection */
  gss_enc = 0;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `msg_ctx`

```
    OM_uint32 maj_stat, min_stat;
    OM_uint32 msg_ctx = 0;
    gss_buffer_desc status_string = GSS_C_EMPTY_BUFFER;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `msnprintf`

```
      strlen(conn->socks_proxy.host.name) + 1;
    msnprintf(service.value, service.length + 1, "%s@%s",
              serviceptr, conn->socks_proxy.h...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `mtyp`

```
   *  +------+------+------+.......................+
   *  + ver  | mtyp | len  |   token               |
   *  +------+------+------+...................
```

[↑ Back to docs](socks_gssapi_c_docs.md)


## N

### `NEC`

```
    gss_release_name(&gss_status, &server);
    return CURLE_COULDNT_CONNECT;
  }
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `NULL`

```
                                    GSS_C_GSS_CODE,
                                    GSS_C_NULL_OID,
                                    &msg_ctx, ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `name`

```
  gss_buffer_desc *gss_token = GSS_C_NO_BUFFER;
  gss_name_t       server = GSS_C_NO_NAME;
  gss_name_t       gss_client_name = GSS_C_NO_NAME;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `need`

```

  /* As long as we need to keep sending some context info, and there is no  */
  /* errors, keep sending it...                                       ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `negotiation`

```
    if(gss_send_token.length) {
      socksreq[0] = 1;    /* GSS-API subnegotiation version */
      socksreq[1] = 1;    /* authentication message typ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `next`

```

      nwritten = Curl_conn_cf_send(cf->next, data, (char *)socksreq, 4, &code);
      if(code || (4 != nwritten)) {
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `not`

```
      failf(data,
            "Could not allocate memory for GSS-API authentication "
            "response token.");
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `ntohs`

```
    memcpy(&us_length, socksreq + 2, sizeof(short));
    us_length = ntohs(us_length);

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `number`

```
   *
   *  - "ver" is the protocol version number, here 1 to represent the
   *    first version of the SOCKS/GSS-API protocol
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `nwritten`

```
  ssize_t actualread;
  ssize_t nwritten;
  int result;
```

[↑ Back to docs](socks_gssapi_c_docs.md)


## O

### `OM_uint32`

```
static int check_gss_err(struct Curl_easy *data,
                         OM_uint32 major_status,
                         OM_uint32 minor_status,
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `octet`

```
   *  +------+------+------+.......................+
   *  + 0x01 | 0x02 | 0x02 | up to 2^16 - 1 octets |
   *  +------+------+------+...................
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `octets`

```
   *  +------+------+------+.......................+
   *  + 0x01 | 0x02 | 0x02 | up to 2^16 - 1 octets |
   *  +------+------+------+...................
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `only`

```
  char             *user = NULL;
  unsigned char socksreq[4]; /* room for GSS-API exchange header only */
  const char *serviceptr = data->set.str[STR...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `out`

```
    while(!msg_ctx) {
      /* convert minor status code (underlying routine error) to text */
      maj_stat = gss_display_status(&min_stat, minor_st...
```

[↑ Back to docs](socks_gssapi_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `prepare`

```

  /* prepare service name */
  if(strchr(serviceptr, '/')) {
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `produced`

```
   *
   * The token is produced by encapsulating an octet containing the
   * required protection level using gss_seal()/gss_wrap() with conf_req
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `protected`

```
   * Sending the encryption type in clear seems wrong. It should be
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
   * The NEC ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `protection`

```

  gss_enc = 0; /* no data protection */
  /* do confidentiality protection if supported */
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `protocol`

```
   *
   *  - "ver" is the protocol version number, here 1 to represent the
   *    first version of the SOCKS/GSS-API protocol
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_gssapi_c_docs.md)


## R

### `RFC1961`

```
   * Sending the encryption type in clear seems wrong. It should be
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
   * The NEC ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `rcmd`

```
  const char *serviceptr = data->set.str[STRING_PROXY_SERVICE_NAME] ?
                           data->set.str[STRING_PROXY_SERVICE_NAME] : "rcmd";
  ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `receive`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `reference`

```
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
   * The NEC reference implementations on which this is based is
   * therefore a...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `rejected`

```
    if(socksreq[1] == 255) { /* status / message type */
      failf(data, "User was rejected by the SOCKS5 server (%d %d).",
            socksreq[0],...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `represent`

```
   *
   *  - "ver" is the protocol version number, here 1 to represent the
   *    first version of the SOCKS/GSS-API protocol
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `request`

```

  /*   GSS-API request looks like
   * +----+------+-----+----------------+
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `required`

```
   * The token is produced by encapsulating an octet containing the
   * required protection level using gss_seal()/gss_wrap() with conf_req
   * set ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `response`

```

    /* analyse response */

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `result`

```
  ssize_t nwritten;
  int result;
  OM_uint32 gss_major_status, gss_minor_status, gss_status;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `return`

```
    failf(data, "GSS-API error: %s failed: %s", function, buf);
    return 1;
  }
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `room`

```
  char             *user = NULL;
  unsigned char socksreq[4]; /* room for GSS-API exchange header only */
  const char *serviceptr = data->set.str[STR...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `routine`

```
    while(!msg_ctx) {
      /* convert minor status code (underlying routine error) to text */
      maj_stat = gss_display_status(&min_stat, minor_st...
```

[↑ Back to docs](socks_gssapi_c_docs.md)


## S

### `SOCKS`

```

CURLcode Curl_SOCKS5_gssapi_negotiate(struct Curl_cfilter *cf,
                                      struct Curl_easy *data)
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `SOCKS5`

```

CURLcode Curl_SOCKS5_gssapi_negotiate(struct Curl_cfilter *cf,
                                      struct Curl_easy *data)
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `STRING_PROXY_SERVICE_NAME`

```
  unsigned char socksreq[4]; /* room for GSS-API exchange header only */
  const char *serviceptr = data->set.str[STRING_PROXY_SERVICE_NAME] ?
       ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `See`

```
   * Sending the encryption type in clear seems wrong. It should be
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
   * The NEC ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `Sending`

```
  /*
   * Sending the encryption type in clear seems wrong. It should be
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `seems`

```
  /*
   * Sending the encryption type in clear seems wrong. It should be
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `send`

```
#include "urldata.h"
#include "sendf.h"
#include "cfilters.h"
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `sendf`

```
#include "urldata.h"
#include "sendf.h"
#include "cfilters.h"
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `sending`

```

  /* As long as we need to keep sending some context info, and there is no  */
  /* errors, keep sending it...                                       ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `server`

```
  gss_buffer_desc *gss_token = GSS_C_NO_BUFFER;
  gss_name_t       server = GSS_C_NO_NAME;
  gss_name_t       gss_client_name = GSS_C_NO_NAME;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `service`

```
  int gss_conf_state, gss_enc;
  gss_buffer_desc  service = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc  gss_send_token = GSS_C_EMPTY_BUFFER;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `serviceptr`

```
  unsigned char socksreq[4]; /* room for GSS-API exchange header only */
  const char *serviceptr = data->set.str[STRING_PROXY_SERVICE_NAME] ?
       ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `serviceptr_length`

```
                           data->set.str[STRING_PROXY_SERVICE_NAME] : "rcmd";
  const size_t serviceptr_length = strlen(serviceptr);

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `short`

```
  gss_name_t       gss_client_name = GSS_C_NO_NAME;
  unsigned short   us_length;
  char             *user = NULL;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `size_t`

```
    char buf[1024];
    size_t len;

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `sizeof`

```
      if(maj_stat == GSS_S_COMPLETE) {
        if(sizeof(buf) > len + status_string.length + 1) {
          strcpy(buf + len, (char *) status_string.v...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `sock`

```
#include "timeval.h"
#include "socks.h"
#include "warnless.h"
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `sockindex`

```
  struct connectdata *conn = cf->conn;
  curl_socket_t sock = conn->sock[cf->sockindex];
  CURLcode code;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `socks`

```
#include "timeval.h"
#include "socks.h"
#include "warnless.h"
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `socks5_gssapi_enctype`

```

  conn->socks5_gssapi_enctype = socksreq[0];
  if(socksreq[0] == 0)
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `socks5_gssapi_nec`

```
   */
  if(data->set.socks5_gssapi_nec) {
    us_length = htons((short)1);
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `socks_proxy`

```
    service.value = malloc(serviceptr_length +
                           strlen(conn->socks_proxy.host.name) + 2);
    if(!service.value)
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `socksreq`

```
  char             *user = NULL;
  unsigned char socksreq[4]; /* room for GSS-API exchange header only */
  const char *serviceptr = data->set.str[STR...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `some`

```

  /* As long as we need to keep sending some context info, and there is no  */
  /* errors, keep sending it...                                       ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `ssize_t`

```
  CURLcode code;
  ssize_t actualread;
  ssize_t nwritten;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `static`

```

static gss_ctx_id_t gss_context = GSS_C_NO_CONTEXT;

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `status`

```
static int check_gss_err(struct Curl_easy *data,
                         OM_uint32 major_status,
                         OM_uint32 minor_status,
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `status_string`

```
    OM_uint32 msg_ctx = 0;
    gss_buffer_desc status_string = GSS_C_EMPTY_BUFFER;
    char buf[1024];
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `strchr`

```
  /* prepare service name */
  if(strchr(serviceptr, '/')) {
    service.length = serviceptr_length;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `strcpy`

```
        if(sizeof(buf) > len + status_string.length + 1) {
          strcpy(buf + len, (char *) status_string.value);
          len += status_string.l...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `strdup`

```
#include "warnless.h"
#include "strdup.h"

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `strlen`

```
                           data->set.str[STRING_PROXY_SERVICE_NAME] : "rcmd";
  const size_t serviceptr_length = strlen(serviceptr);

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `struct`

```
 */
static int check_gss_err(struct Curl_easy *data,
                         OM_uint32 major_status,
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `subnegotiation`

```
    if(gss_send_token.length) {
      socksreq[0] = 1;    /* GSS-API subnegotiation version */
      socksreq[1] = 1;    /* authentication message typ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `supported`

```
  gss_enc = 0; /* no data protection */
  /* do confidentiality protection if supported */
  if(gss_ret_flags & GSS_C_CONF_FLAG)
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `supports`

```

  infof(data, "SOCKS5 server supports GSS-API %s data protection.",
        (gss_enc == 0)?"no":((gss_enc==1)?"integrity":"confidentiality"));
```

[↑ Back to docs](socks_gssapi_c_docs.md)


## T

### `TOKEN`

```
   * +----+------+-----+----------------+
   * |VER | MTYP | LEN |     TOKEN      |
   * +----+------+----------------------+
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `TRUE`

```
                                                 &gss_send_token,
                                                 TRUE,
                             ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `text`

```

static gss_ctx_id_t gss_context = GSS_C_NO_CONTEXT;

```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `there`

```

  /* As long as we need to keep sending some context info, and there is no  */
  /* errors, keep sending it...                                       ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `therefore`

```
   * The NEC reference implementations on which this is based is
   * therefore at fault
   *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `timeval`

```
#include "connect.h"
#include "timeval.h"
#include "socks.h"
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `token`

```
  gss_buffer_desc  service = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc  gss_send_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc  gss_recv_token = GSS_C_EMP...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `type`

```
      socksreq[0] = 1;    /* GSS-API subnegotiation version */
      socksreq[1] = 1;    /* authentication message type */
      us_length = htons((un...
```

[↑ Back to docs](socks_gssapi_c_docs.md)


## U

### `User`

```
    if(socksreq[1] == 255) { /* status / message type */
      failf(data, "User was rejected by the SOCKS5 server (%d %d).",
            socksreq[0],...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `underlying`

```
    while(!msg_ctx) {
      /* convert minor status code (underlying routine error) to text */
      maj_stat = gss_display_status(&min_stat, minor_st...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `unsigned`

```
  gss_name_t       gss_client_name = GSS_C_NO_NAME;
  unsigned short   us_length;
  char             *user = NULL;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `unwrap`

```
   * set to FALSE. The token is verified using gss_unseal()/
   * gss_unwrap().
   *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `urldata`

```
#include "curl_gssapi.h"
#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `us_length`

```
  gss_name_t       gss_client_name = GSS_C_NO_NAME;
  unsigned short   us_length;
  char             *user = NULL;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `use`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `user`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
 *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `username`

```
    gss_release_name(&gss_status, &gss_client_name);
    failf(data, "Failed to determine username.");
    return CURLE_COULDNT_CONNECT;
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `using`

```
   * The token is produced by encapsulating an octet containing the
   * required protection level using gss_seal()/gss_wrap() with conf_req
   * set ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)


## V

### `VER`

```
   * +----+------+-----+----------------+
   * |VER | MTYP | LEN |     TOKEN      |
   * +----+------+----------------------+
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `value`

```
        if(sizeof(buf) > len + status_string.length + 1) {
          strcpy(buf + len, (char *) status_string.value);
          len += status_string.l...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `ver`

```
    while(!msg_ctx) {
      /* convert major status code (GSS-API error) to text */
      maj_stat = gss_display_status(&min_stat, major_status,
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `verified`

```
   * required protection level using gss_seal()/gss_wrap() with conf_req
   * set to FALSE. The token is verified using gss_unseal()/
   * gss_unwrap(...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `version`

```
    if(gss_send_token.length) {
      socksreq[0] = 1;    /* GSS-API subnegotiation version */
      socksreq[1] = 1;    /* authentication message typ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `void`

```

  (void)curlx_nonblock(sock, FALSE);

```

[↑ Back to docs](socks_gssapi_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `Where`

```
   *
   *   Where:
   *
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `warnless`

```
#include "socks.h"
#include "warnless.h"
#include "strdup.h"
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `was`

```
    if(socksreq[1] == 255) { /* status / message type */
      failf(data, "User was rejected by the SOCKS5 server (%d %d).",
            socksreq[0],...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `while`

```
    msg_ctx = 0;
    while(!msg_ctx) {
      /* convert major status code (GSS-API error) to text */
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `with`

```
  gss_release_buffer(&gss_status, &gss_send_token);
  infof(data, "SOCKS5 server authenticated user %s with GSS-API.",user);
  free(user);
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `wrap`

```
   * Sending the encryption type in clear seems wrong. It should be
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
   * The NEC ...
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `wrong`

```
  /*
   * Sending the encryption type in clear seems wrong. It should be
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
```

[↑ Back to docs](socks_gssapi_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_gssapi_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_gssapi_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
