# Keywords Index: http_digest.c

**Source:** `third_party/curl/lib/http_digest.c`
**Total Keywords:** 232

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_digest_c_docs.md)

### `Apache`

```

     Apache servers can be set to do the Digest IE-style automatically using
     the BrowserMatch feature:
```

[↑ Back to docs](http_digest_c_docs.md)

### `Authenticate`

```

WWW-Authenticate: Digest realm="testrealm", nonce="1053604598"
Proxy-Authenticate: Digest realm="testrealm", nonce="1053604598"
```

[↑ Back to docs](http_digest_c_docs.md)

### `address`

```

  /* Point to the address of the pointer that holds the string to send to the
     server, which is for a plain host or for an HTTP proxy */
```

[↑ Back to docs](http_digest_c_docs.md)

### `allocuserpwd`

```
     server, which is for a plain host or for an HTTP proxy */
  char **allocuserpwd;

```

[↑ Back to docs](http_digest_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_digest_c_docs.md)

### `always`

```
      size_t urilen = tmp - (char *)uripath;
      /* typecast is fine here since the value is always less than 32 bits */
      path = (unsigned char...
```

[↑ Back to docs](http_digest_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_digest_c_docs.md)

### `apache`

```
     the BrowserMatch feature:
     https://httpd.apache.org/docs/2.2/mod/mod_auth_digest.html#msie

```

[↑ Back to docs](http_digest_c_docs.md)

### `aprintf`

```
      /* typecast is fine here since the value is always less than 32 bits */
      path = (unsigned char *) aprintf("%.*s", (int)urilen, uripath);
  ...
```

[↑ Back to docs](http_digest_c_docs.md)

### `aptr`

```
    digest = &data->state.proxydigest;
    allocuserpwd = &data->state.aptr.proxyuserpwd;
    userp = data->state.aptr.proxyuser;
```

[↑ Back to docs](http_digest_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_digest_c_docs.md)

### `auth`

```
#include "strcase.h"
#include "vauth/vauth.h"
#include "http_digest.h"
```

[↑ Back to docs](http_digest_c_docs.md)

### `authenticate`

```
                           bool proxy,
                           const char *header) /* rest of the *-authenticate:
                                 ...
```

[↑ Back to docs](http_digest_c_docs.md)

### `authentication`

```
     Further details on Digest implementation differences:
     http://www.fngtps.com/2006/09/http-authentication
  */
```

[↑ Back to docs](http_digest_c_docs.md)

### `authhost`

```
    passwdp = data->state.aptr.passwd;
    authp = &data->state.authhost;
  }
```

[↑ Back to docs](http_digest_c_docs.md)

### `authp`

```
  struct digestdata *digest;
  struct auth *authp;

```

[↑ Back to docs](http_digest_c_docs.md)

### `authproxy`

```
    passwdp = data->state.aptr.proxypasswd;
    authp = &data->state.authproxy;
#endif
```

[↑ Back to docs](http_digest_c_docs.md)

### `automatically`

```

     Apache servers can be set to do the Digest IE-style automatically using
     the BrowserMatch feature:
```

[↑ Back to docs](http_digest_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_digest_c_docs.md)


## B

### `BrowserMatch`

```
     Apache servers can be set to do the Digest IE-style automatically using
     the BrowserMatch feature:
     https://httpd.apache.org/docs/2.2/mod...
```

[↑ Back to docs](http_digest_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_digest_c_docs.md)

### `bits`

```
      size_t urilen = tmp - (char *)uripath;
      /* typecast is fine here since the value is always less than 32 bits */
      path = (unsigned char...
```

[↑ Back to docs](http_digest_c_docs.md)

### `bool`

```
CURLcode Curl_input_digest(struct Curl_easy *data,
                           bool proxy,
                           const char *header) /* rest of th...
```

[↑ Back to docs](http_digest_c_docs.md)

### `browsers`

```

  /* So IE browsers < v7 cut off the URI part at the query part when they
     evaluate the MD5 and some (IIS?) servers work with them so we may need...
```

[↑ Back to docs](http_digest_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_digest_c_docs.md)

### `CURLE_BAD_CONTENT_ENCODING`

```
  if(!checkprefix("Digest", header) || !ISBLANK(header[6]))
    return CURLE_BAD_CONTENT_ENCODING;

```

[↑ Back to docs](http_digest_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
#ifdef CURL_DISABLE_PROXY
    return CURLE_NOT_BUILT_IN;
#else
```

[↑ Back to docs](http_digest_c_docs.md)

### `CURLE_OK`

```
    authp->done = FALSE;
    return CURLE_OK;
  }
```

[↑ Back to docs](http_digest_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!path)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](http_digest_c_docs.md)

### `CURL_DISABLE_DIGEST_AUTH`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_DIGEST_AUTH)

```

[↑ Back to docs](http_digest_c_docs.md)

### `CURL_DISABLE_HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_DIGEST_AUTH)

```

[↑ Back to docs](http_digest_c_docs.md)

### `CURL_DISABLE_PROXY`

```
  if(proxy) {
#ifdef CURL_DISABLE_PROXY
    return CURLE_NOT_BUILT_IN;
```

[↑ Back to docs](http_digest_c_docs.md)

### `CURLcode`

```

CURLcode Curl_input_digest(struct Curl_easy *data,
                           bool proxy,
```

[↑ Back to docs](http_digest_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_digest_c_docs.md)

### `Curl_auth_create_digest_http_message`

```

  result = Curl_auth_create_digest_http_message(data, userp, passwdp, request,
                                                path, digest, &respons...
```

[↑ Back to docs](http_digest_c_docs.md)

### `Curl_auth_decode_digest_http_message`

```

  return Curl_auth_decode_digest_http_message(header, digest);
}
```

[↑ Back to docs](http_digest_c_docs.md)

### `Curl_auth_digest_cleanup`

```
{
  Curl_auth_digest_cleanup(&data->state.digest);
  Curl_auth_digest_cleanup(&data->state.proxydigest);
```

[↑ Back to docs](http_digest_c_docs.md)

### `Curl_easy`

```

CURLcode Curl_input_digest(struct Curl_easy *data,
                           bool proxy,
```

[↑ Back to docs](http_digest_c_docs.md)

### `Curl_http_auth_cleanup_digest`

```

void Curl_http_auth_cleanup_digest(struct Curl_easy *data)
{
```

[↑ Back to docs](http_digest_c_docs.md)

### `Curl_input_digest`

```

CURLcode Curl_input_digest(struct Curl_easy *data,
                           bool proxy,
```

[↑ Back to docs](http_digest_c_docs.md)

### `Curl_output_digest`

```

CURLcode Curl_output_digest(struct Curl_easy *data,
                            bool proxy,
```

[↑ Back to docs](http_digest_c_docs.md)

### `Curl_safefree`

```

  Curl_safefree(*allocuserpwd);

```

[↑ Back to docs](http_digest_c_docs.md)

### `can`

```

     Apache servers can be set to do the Digest IE-style automatically using
     the BrowserMatch feature:
```

[↑ Back to docs](http_digest_c_docs.md)

### `cause`

```
     evaluate the MD5 and some (IIS?) servers work with them so we may need to
     do the Digest IE-style. Note that the different ways cause differe...
```

[↑ Back to docs](http_digest_c_docs.md)

### `char`

```
                           bool proxy,
                           const char *header) /* rest of the *-authenticate:
                                 ...
```

[↑ Back to docs](http_digest_c_docs.md)

### `checkprefix`

```

  if(!checkprefix("Digest", header) || !ISBLANK(header[6]))
    return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](http_digest_c_docs.md)

### `com`

```
     Further details on Digest implementation differences:
     http://www.fngtps.com/2006/09/http-authentication
  */
```

[↑ Back to docs](http_digest_c_docs.md)

### `const`

```
                           bool proxy,
                           const char *header) /* rest of the *-authenticate:
                                 ...
```

[↑ Back to docs](http_digest_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_digest_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_digest_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_digest_c_docs.md)

### `correct`

```
{
  /* Point to the correct struct with this */
  struct digestdata *digest;
```

[↑ Back to docs](http_digest_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_digest_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](http_digest_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](http_digest_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](http_digest_c_docs.md)

### `cut`

```

  /* So IE browsers < v7 cut off the URI part at the query part when they
     evaluate the MD5 and some (IIS?) servers work with them so we may need...
```

[↑ Back to docs](http_digest_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_digest_c_docs.md)

### `Digest`

```

WWW-Authenticate: Digest realm="testrealm", nonce="1053604598"
Proxy-Authenticate: Digest realm="testrealm", nonce="1053604598"
```

[↑ Back to docs](http_digest_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_digest_c_docs.md)

### `data`

```

#include "urldata.h"
#include "strcase.h"
```

[↑ Back to docs](http_digest_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_DIGEST_AUTH)

```

[↑ Back to docs](http_digest_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_digest_c_docs.md)

### `details`

```

     Further details on Digest implementation differences:
     http://www.fngtps.com/2006/09/http-authentication
```

[↑ Back to docs](http_digest_c_docs.md)

### `differences`

```

     Further details on Digest implementation differences:
     http://www.fngtps.com/2006/09/http-authentication
```

[↑ Back to docs](http_digest_c_docs.md)

### `different`

```
     evaluate the MD5 and some (IIS?) servers work with them so we may need to
     do the Digest IE-style. Note that the different ways cause differe...
```

[↑ Back to docs](http_digest_c_docs.md)

### `digest`

```
#include "vauth/vauth.h"
#include "http_digest.h"

```

[↑ Back to docs](http_digest_c_docs.md)

### `digestdata`

```
  /* Point to the correct struct with this */
  struct digestdata *digest;

```

[↑ Back to docs](http_digest_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_digest_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_digest_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_digest_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_digest_c_docs.md)

### `done`

```
  if(!have_chlg) {
    authp->done = FALSE;
    return CURLE_OK;
```

[↑ Back to docs](http_digest_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_digest_c_docs.md)

### `else`

```
  }
  else {
    digest = &data->state.digest;
```

[↑ Back to docs](http_digest_c_docs.md)

### `empty`

```

  /* not set means empty */
  if(!userp)
```

[↑ Back to docs](http_digest_c_docs.md)

### `endif`

```
    authp = &data->state.authproxy;
#endif
  }
```

[↑ Back to docs](http_digest_c_docs.md)

### `evaluate`

```
  /* So IE browsers < v7 cut off the URI part at the query part when they
     evaluate the MD5 and some (IIS?) servers work with them so we may need ...
```

[↑ Back to docs](http_digest_c_docs.md)

### `example`

```

/* Test example headers:

```

[↑ Back to docs](http_digest_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_digest_c_docs.md)


## F

### `FALSE`

```
#if defined(USE_WINDOWS_SSPI)
  have_chlg = digest->input_token ? TRUE : FALSE;
#else
```

[↑ Back to docs](http_digest_c_docs.md)

### `Further`

```

     Further details on Digest implementation differences:
     http://www.fngtps.com/2006/09/http-authentication
```

[↑ Back to docs](http_digest_c_docs.md)

### `feature`

```
     Apache servers can be set to do the Digest IE-style automatically using
     the BrowserMatch feature:
     https://httpd.apache.org/docs/2.2/mod...
```

[↑ Back to docs](http_digest_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_digest_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](http_digest_c_docs.md)

### `fine`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_DIGEST_AUTH)

```

[↑ Back to docs](http_digest_c_docs.md)

### `fngtps`

```
     Further details on Digest implementation differences:
     http://www.fngtps.com/2006/09/http-authentication
  */
```

[↑ Back to docs](http_digest_c_docs.md)

### `for`

```
  /* Point to the address of the pointer that holds the string to send to the
     server, which is for a plain host or for an HTTP proxy */
  char **...
```

[↑ Back to docs](http_digest_c_docs.md)

### `free`

```

  Curl_safefree(*allocuserpwd);

```

[↑ Back to docs](http_digest_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http_digest_c_docs.md)


## G

### `get`

```
     do the Digest IE-style. Note that the different ways cause different MD5
     sums to get sent.

```

[↑ Back to docs](http_digest_c_docs.md)


## H

### `HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_DIGEST_AUTH)

```

[↑ Back to docs](http_digest_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_digest_c_docs.md)

### `have_chlg`

```
  size_t len;
  bool have_chlg;

```

[↑ Back to docs](http_digest_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_digest_c_docs.md)

### `header`

```

/* Test example headers:

```

[↑ Back to docs](http_digest_c_docs.md)

### `headers`

```

/* Test example headers:

```

[↑ Back to docs](http_digest_c_docs.md)

### `here`

```
      size_t urilen = tmp - (char *)uripath;
      /* typecast is fine here since the value is always less than 32 bits */
      path = (unsigned char...
```

[↑ Back to docs](http_digest_c_docs.md)

### `holds`

```

  /* Point to the address of the pointer that holds the string to send to the
     server, which is for a plain host or for an HTTP proxy */
```

[↑ Back to docs](http_digest_c_docs.md)

### `host`

```
  /* Point to the address of the pointer that holds the string to send to the
     server, which is for a plain host or for an HTTP proxy */
  char **...
```

[↑ Back to docs](http_digest_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_digest_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_digest_c_docs.md)

### `http_digest`

```
#include "vauth/vauth.h"
#include "http_digest.h"

```

[↑ Back to docs](http_digest_c_docs.md)

### `httpd`

```
     the BrowserMatch feature:
     https://httpd.apache.org/docs/2.2/mod/mod_auth_digest.html#msie

```

[↑ Back to docs](http_digest_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_digest_c_docs.md)


## I

### `IIS`

```
  /* So IE browsers < v7 cut off the URI part at the query part when they
     evaluate the MD5 and some (IIS?) servers work with them so we may need ...
```

[↑ Back to docs](http_digest_c_docs.md)

### `ISBLANK`

```

  if(!checkprefix("Digest", header) || !ISBLANK(header[6]))
    return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](http_digest_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_digest_c_docs.md)

### `iestyle`

```

  if(authp->iestyle) {
    tmp = strchr((char *)uripath, '?');
```

[↑ Back to docs](http_digest_c_docs.md)

### `ifdef`

```
  if(proxy) {
#ifdef CURL_DISABLE_PROXY
    return CURLE_NOT_BUILT_IN;
```

[↑ Back to docs](http_digest_c_docs.md)

### `implementation`

```

     Further details on Digest implementation differences:
     http://www.fngtps.com/2006/09/http-authentication
```

[↑ Back to docs](http_digest_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_digest_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](http_digest_c_docs.md)

### `input_token`

```
#if defined(USE_WINDOWS_SSPI)
  have_chlg = digest->input_token ? TRUE : FALSE;
#else
```

[↑ Back to docs](http_digest_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](http_digest_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_digest_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_digest_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](http_digest_c_docs.md)

### `len`

```

  header += strlen("Digest");
  while(*header && ISBLANK(*header))
```

[↑ Back to docs](http_digest_c_docs.md)

### `less`

```
      size_t urilen = tmp - (char *)uripath;
      /* typecast is fine here since the value is always less than 32 bits */
      path = (unsigned char...
```

[↑ Back to docs](http_digest_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_digest_c_docs.md)


## M

### `MD5`

```
  /* So IE browsers < v7 cut off the URI part at the query part when they
     evaluate the MD5 and some (IIS?) servers work with them so we may need ...
```

[↑ Back to docs](http_digest_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_digest_c_docs.md)

### `means`

```

  /* not set means empty */
  if(!userp)
```

[↑ Back to docs](http_digest_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](http_digest_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_digest_c_docs.md)

### `mod`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_digest_c_docs.md)

### `mod_auth_digest`

```
     the BrowserMatch feature:
     https://httpd.apache.org/docs/2.2/mod/mod_auth_digest.html#msie

```

[↑ Back to docs](http_digest_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_digest_c_docs.md)

### `msie`

```
     the BrowserMatch feature:
     https://httpd.apache.org/docs/2.2/mod/mod_auth_digest.html#msie

```

[↑ Back to docs](http_digest_c_docs.md)


## N

### `NULL`

```
  CURLcode result;
  unsigned char *path = NULL;
  char *tmp = NULL;
```

[↑ Back to docs](http_digest_c_docs.md)

### `Note`

```
     evaluate the MD5 and some (IIS?) servers work with them so we may need to
     do the Digest IE-style. Note that the different ways cause differe...
```

[↑ Back to docs](http_digest_c_docs.md)

### `name`

```

  /* Point to the name and password for this */
  const char *userp;
```

[↑ Back to docs](http_digest_c_docs.md)

### `need`

```
  /* So IE browsers < v7 cut off the URI part at the query part when they
     evaluate the MD5 and some (IIS?) servers work with them so we may need ...
```

[↑ Back to docs](http_digest_c_docs.md)

### `nonce`

```

WWW-Authenticate: Digest realm="testrealm", nonce="1053604598"
Proxy-Authenticate: Digest realm="testrealm", nonce="1053604598"
```

[↑ Back to docs](http_digest_c_docs.md)

### `not`

```

  /* not set means empty */
  if(!userp)
```

[↑ Back to docs](http_digest_c_docs.md)


## O

### `off`

```

  /* So IE browsers < v7 cut off the URI part at the query part when they
     evaluate the MD5 and some (IIS?) servers work with them so we may need...
```

[↑ Back to docs](http_digest_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_digest_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](http_digest_c_docs.md)

### `org`

```
     the BrowserMatch feature:
     https://httpd.apache.org/docs/2.2/mod/mod_auth_digest.html#msie

```

[↑ Back to docs](http_digest_c_docs.md)


## P

### `Point`

```
{
  /* Point to the correct struct with this */
  struct digestdata *digest;
```

[↑ Back to docs](http_digest_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](http_digest_c_docs.md)

### `Proxy`

```
WWW-Authenticate: Digest realm="testrealm", nonce="1053604598"
Proxy-Authenticate: Digest realm="testrealm", nonce="1053604598"

```

[↑ Back to docs](http_digest_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_digest_c_docs.md)

### `passwd`

```
  const char *userp;
  const char *passwdp;

```

[↑ Back to docs](http_digest_c_docs.md)

### `passwdp`

```
  const char *userp;
  const char *passwdp;

```

[↑ Back to docs](http_digest_c_docs.md)

### `password`

```

  /* Point to the name and password for this */
  const char *userp;
```

[↑ Back to docs](http_digest_c_docs.md)

### `path`

```
                            const unsigned char *request,
                            const unsigned char *uripath)
{
```

[↑ Back to docs](http_digest_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_digest_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_digest_c_docs.md)

### `plain`

```
  /* Point to the address of the pointer that holds the string to send to the
     server, which is for a plain host or for an HTTP proxy */
  char **...
```

[↑ Back to docs](http_digest_c_docs.md)

### `pointer`

```

  /* Point to the address of the pointer that holds the string to send to the
     server, which is for a plain host or for an HTTP proxy */
```

[↑ Back to docs](http_digest_c_docs.md)

### `proxy`

```
CURLcode Curl_input_digest(struct Curl_easy *data,
                           bool proxy,
                           const char *header) /* rest of th...
```

[↑ Back to docs](http_digest_c_docs.md)

### `proxydigest`

```
  if(proxy) {
    digest = &data->state.proxydigest;
  }
```

[↑ Back to docs](http_digest_c_docs.md)

### `proxypasswd`

```
    userp = data->state.aptr.proxyuser;
    passwdp = data->state.aptr.proxypasswd;
    authp = &data->state.authproxy;
```

[↑ Back to docs](http_digest_c_docs.md)

### `proxyuser`

```
    digest = &data->state.proxydigest;
    allocuserpwd = &data->state.aptr.proxyuserpwd;
    userp = data->state.aptr.proxyuser;
```

[↑ Back to docs](http_digest_c_docs.md)

### `proxyuserpwd`

```
    digest = &data->state.proxydigest;
    allocuserpwd = &data->state.aptr.proxyuserpwd;
    userp = data->state.aptr.proxyuser;
```

[↑ Back to docs](http_digest_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_digest_c_docs.md)


## Q

### `query`

```

  /* So IE browsers < v7 cut off the URI part at the query part when they
     evaluate the MD5 and some (IIS?) servers work with them so we may need...
```

[↑ Back to docs](http_digest_c_docs.md)


## R

### `realm`

```

WWW-Authenticate: Digest realm="testrealm", nonce="1053604598"
Proxy-Authenticate: Digest realm="testrealm", nonce="1053604598"
```

[↑ Back to docs](http_digest_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_digest_c_docs.md)

### `request`

```
                            bool proxy,
                            const unsigned char *request,
                            const unsigned char *uri...
```

[↑ Back to docs](http_digest_c_docs.md)

### `response`

```
  char *tmp = NULL;
  char *response;
  size_t len;
```

[↑ Back to docs](http_digest_c_docs.md)

### `rest`

```
                           bool proxy,
                           const char *header) /* rest of the *-authenticate:
                                 ...
```

[↑ Back to docs](http_digest_c_docs.md)

### `result`

```
{
  CURLcode result;
  unsigned char *path = NULL;
```

[↑ Back to docs](http_digest_c_docs.md)

### `return`

```
  if(!checkprefix("Digest", header) || !ISBLANK(header[6]))
    return CURLE_BAD_CONTENT_ENCODING;

```

[↑ Back to docs](http_digest_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_digest_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_digest_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_digest_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_digest_c_docs.md)

### `send`

```

  /* Point to the address of the pointer that holds the string to send to the
     server, which is for a plain host or for an HTTP proxy */
```

[↑ Back to docs](http_digest_c_docs.md)

### `sent`

```
     do the Digest IE-style. Note that the different ways cause different MD5
     sums to get sent.

```

[↑ Back to docs](http_digest_c_docs.md)

### `server`

```
  /* Point to the address of the pointer that holds the string to send to the
     server, which is for a plain host or for an HTTP proxy */
  char **...
```

[↑ Back to docs](http_digest_c_docs.md)

### `servers`

```
  /* So IE browsers < v7 cut off the URI part at the query part when they
     evaluate the MD5 and some (IIS?) servers work with them so we may need ...
```

[↑ Back to docs](http_digest_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](http_digest_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_digest_c_docs.md)

### `since`

```
      size_t urilen = tmp - (char *)uripath;
      /* typecast is fine here since the value is always less than 32 bits */
      path = (unsigned char...
```

[↑ Back to docs](http_digest_c_docs.md)

### `size_t`

```
  char *response;
  size_t len;
  bool have_chlg;
```

[↑ Back to docs](http_digest_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_digest_c_docs.md)

### `some`

```
  /* So IE browsers < v7 cut off the URI part at the query part when they
     evaluate the MD5 and some (IIS?) servers work with them so we may need ...
```

[↑ Back to docs](http_digest_c_docs.md)

### `state`

```
  if(proxy) {
    digest = &data->state.proxydigest;
  }
```

[↑ Back to docs](http_digest_c_docs.md)

### `strcase`

```
#include "urldata.h"
#include "strcase.h"
#include "vauth/vauth.h"
```

[↑ Back to docs](http_digest_c_docs.md)

### `strchr`

```
  if(authp->iestyle) {
    tmp = strchr((char *)uripath, '?');
    if(tmp) {
```

[↑ Back to docs](http_digest_c_docs.md)

### `strdup`

```
  if(!tmp)
    path = (unsigned char *) strdup((char *) uripath);

```

[↑ Back to docs](http_digest_c_docs.md)

### `string`

```

  /* Point to the address of the pointer that holds the string to send to the
     server, which is for a plain host or for an HTTP proxy */
```

[↑ Back to docs](http_digest_c_docs.md)

### `strlen`

```

  header += strlen("Digest");
  while(*header && ISBLANK(*header))
```

[↑ Back to docs](http_digest_c_docs.md)

### `struct`

```

CURLcode Curl_input_digest(struct Curl_easy *data,
                           bool proxy,
```

[↑ Back to docs](http_digest_c_docs.md)

### `style`

```
     evaluate the MD5 and some (IIS?) servers work with them so we may need to
     do the Digest IE-style. Note that the different ways cause differe...
```

[↑ Back to docs](http_digest_c_docs.md)

### `sums`

```
     do the Digest IE-style. Note that the different ways cause different MD5
     sums to get sent.

```

[↑ Back to docs](http_digest_c_docs.md)


## T

### `TRUE`

```
#if defined(USE_WINDOWS_SSPI)
  have_chlg = digest->input_token ? TRUE : FALSE;
#else
```

[↑ Back to docs](http_digest_c_docs.md)

### `Test`

```

/* Test example headers:

```

[↑ Back to docs](http_digest_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_digest_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_digest_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_digest_c_docs.md)

### `testrealm`

```

WWW-Authenticate: Digest realm="testrealm", nonce="1053604598"
Proxy-Authenticate: Digest realm="testrealm", nonce="1053604598"
```

[↑ Back to docs](http_digest_c_docs.md)

### `than`

```
      size_t urilen = tmp - (char *)uripath;
      /* typecast is fine here since the value is always less than 32 bits */
      path = (unsigned char...
```

[↑ Back to docs](http_digest_c_docs.md)

### `that`

```

  /* Point to the address of the pointer that holds the string to send to the
     server, which is for a plain host or for an HTTP proxy */
```

[↑ Back to docs](http_digest_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_digest_c_docs.md)

### `them`

```
  /* So IE browsers < v7 cut off the URI part at the query part when they
     evaluate the MD5 and some (IIS?) servers work with them so we may need ...
```

[↑ Back to docs](http_digest_c_docs.md)

### `they`

```

  /* So IE browsers < v7 cut off the URI part at the query part when they
     evaluate the MD5 and some (IIS?) servers work with them so we may need...
```

[↑ Back to docs](http_digest_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_digest_c_docs.md)

### `tmp`

```
  unsigned char *path = NULL;
  char *tmp = NULL;
  char *response;
```

[↑ Back to docs](http_digest_c_docs.md)

### `typecast`

```
      size_t urilen = tmp - (char *)uripath;
      /* typecast is fine here since the value is always less than 32 bits */
      path = (unsigned char...
```

[↑ Back to docs](http_digest_c_docs.md)


## U

### `URI`

```

  /* So IE browsers < v7 cut off the URI part at the query part when they
     evaluate the MD5 and some (IIS?) servers work with them so we may need...
```

[↑ Back to docs](http_digest_c_docs.md)

### `USE_WINDOWS_SSPI`

```

#if defined(USE_WINDOWS_SSPI)
  have_chlg = digest->input_token ? TRUE : FALSE;
```

[↑ Back to docs](http_digest_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http_digest_c_docs.md)

### `unsigned`

```
                            bool proxy,
                            const unsigned char *request,
                            const unsigned char *uri...
```

[↑ Back to docs](http_digest_c_docs.md)

### `urilen`

```
    if(tmp) {
      size_t urilen = tmp - (char *)uripath;
      /* typecast is fine here since the value is always less than 32 bits */
```

[↑ Back to docs](http_digest_c_docs.md)

### `uripath`

```
                            const unsigned char *request,
                            const unsigned char *uripath)
{
```

[↑ Back to docs](http_digest_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include "strcase.h"
```

[↑ Back to docs](http_digest_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_digest_c_docs.md)

### `user`

```
     server, which is for a plain host or for an HTTP proxy */
  char **allocuserpwd;

```

[↑ Back to docs](http_digest_c_docs.md)

### `userp`

```
     server, which is for a plain host or for an HTTP proxy */
  char **allocuserpwd;

```

[↑ Back to docs](http_digest_c_docs.md)

### `userpwd`

```
     server, which is for a plain host or for an HTTP proxy */
  char **allocuserpwd;

```

[↑ Back to docs](http_digest_c_docs.md)

### `using`

```

     Apache servers can be set to do the Digest IE-style automatically using
     the BrowserMatch feature:
```

[↑ Back to docs](http_digest_c_docs.md)


## V

### `value`

```
      size_t urilen = tmp - (char *)uripath;
      /* typecast is fine here since the value is always less than 32 bits */
      path = (unsigned char...
```

[↑ Back to docs](http_digest_c_docs.md)

### `vauth`

```
#include "strcase.h"
#include "vauth/vauth.h"
#include "http_digest.h"
```

[↑ Back to docs](http_digest_c_docs.md)

### `void`

```

void Curl_http_auth_cleanup_digest(struct Curl_easy *data)
{
```

[↑ Back to docs](http_digest_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_digest_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_digest_c_docs.md)

### `WWW`

```

WWW-Authenticate: Digest realm="testrealm", nonce="1053604598"
Proxy-Authenticate: Digest realm="testrealm", nonce="1053604598"
```

[↑ Back to docs](http_digest_c_docs.md)

### `ways`

```
     evaluate the MD5 and some (IIS?) servers work with them so we may need to
     do the Digest IE-style. Note that the different ways cause differe...
```

[↑ Back to docs](http_digest_c_docs.md)

### `when`

```

  /* So IE browsers < v7 cut off the URI part at the query part when they
     evaluate the MD5 and some (IIS?) servers work with them so we may need...
```

[↑ Back to docs](http_digest_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_digest_c_docs.md)

### `while`

```
  header += strlen("Digest");
  while(*header && ISBLANK(*header))
    header++;
```

[↑ Back to docs](http_digest_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_digest_c_docs.md)

### `with`

```
{
  /* Point to the correct struct with this */
  struct digestdata *digest;
```

[↑ Back to docs](http_digest_c_docs.md)

### `work`

```
  /* So IE browsers < v7 cut off the URI part at the query part when they
     evaluate the MD5 and some (IIS?) servers work with them so we may need ...
```

[↑ Back to docs](http_digest_c_docs.md)

### `www`

```
     Further details on Digest implementation differences:
     http://www.fngtps.com/2006/09/http-authentication
  */
```

[↑ Back to docs](http_digest_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_digest_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_digest_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
