# Keywords Index: hostasyn.c

**Source:** `third_party/curl/lib/hostasyn.c`
**Total Keywords:** 185

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostasyn_c_docs.md)

### `API`

```
/*
 * Curl_getaddrinfo() is the generic low-level name resolve API within this
 * source file. There are several versions of this function - for diffe...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `all`

```
/*
 * Curl_addrinfo_callback() gets called by ares, gethostbyname_thread()
 * or getaddrinfo_thread() when we got the name resolved (or not!).
```

[↑ Back to docs](hostasyn_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostasyn_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostasyn_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostasyn_c_docs.md)

### `ares`

```
/*
 * Curl_addrinfo_callback() gets called by ares, gethostbyname_thread()
 * or getaddrinfo_thread() when we got the name resolved (or not!).
```

[↑ Back to docs](hostasyn_c_docs.md)

### `argument`

```
 *
 * If the status argument is CURL_ASYNC_SUCCESS, this function takes
 * ownership of the Curl_addrinfo passed, storing the resolved data
```

[↑ Back to docs](hostasyn_c_docs.md)

### `arguments`

```
 * name resolve layers (selected at build-time). They all take this same set
 * of arguments
 */
```

[↑ Back to docs](hostasyn_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](hostasyn_c_docs.md)

### `async`

```
/***********************************************************************
 * Only for builds using asynchronous name resolves
 ************************...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `asynchronous`

```
/***********************************************************************
 * Only for builds using asynchronous name resolves
 ************************...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostasyn_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostasyn_c_docs.md)

### `build`

```
/***********************************************************************
 * Only for builds using asynchronous name resolves
 ************************...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `builds`

```
/***********************************************************************
 * Only for builds using asynchronous name resolves
 ************************...
```

[↑ Back to docs](hostasyn_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostasyn_c_docs.md)

### `CURLE_OK`

```
  struct Curl_dns_entry *dns = NULL;
  CURLcode result = CURLE_OK;

```

[↑ Back to docs](hostasyn_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
        Curl_freeaddrinfo(ai);
        result = CURLE_OUT_OF_MEMORY;
      }
```

[↑ Back to docs](hostasyn_c_docs.md)

### `CURLRES_ASYNCH`

```
 **********************************************************************/
#ifdef CURLRES_ASYNCH

```

[↑ Back to docs](hostasyn_c_docs.md)

### `CURL_ASYNC_SUCCESS`

```
 *
 * If the status argument is CURL_ASYNC_SUCCESS, this function takes
 * ownership of the Curl_addrinfo passed, storing the resolved data
```

[↑ Back to docs](hostasyn_c_docs.md)

### `CURL_LOCK_ACCESS_SINGLE`

```
      if(data->share)
        Curl_share_lock(data, CURL_LOCK_DATA_DNS, CURL_LOCK_ACCESS_SINGLE);

```

[↑ Back to docs](hostasyn_c_docs.md)

### `CURL_LOCK_DATA_DNS`

```
      if(data->share)
        Curl_share_lock(data, CURL_LOCK_DATA_DNS, CURL_LOCK_ACCESS_SINGLE);

```

[↑ Back to docs](hostasyn_c_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_addrinfo_callback(struct Curl_easy *data,
                                int status,
```

[↑ Back to docs](hostasyn_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostasyn_c_docs.md)

### `Curl_addrinfo`

```
/*
 * Curl_addrinfo_callback() gets called by ares, gethostbyname_thread()
 * or getaddrinfo_thread() when we got the name resolved (or not!).
```

[↑ Back to docs](hostasyn_c_docs.md)

### `Curl_addrinfo_callback`

```
/*
 * Curl_addrinfo_callback() gets called by ares, gethostbyname_thread()
 * or getaddrinfo_thread() when we got the name resolved (or not!).
```

[↑ Back to docs](hostasyn_c_docs.md)

### `Curl_cache_addr`

```

      dns = Curl_cache_addr(data, ai,
                            data->state.async.hostname, 0,
```

[↑ Back to docs](hostasyn_c_docs.md)

### `Curl_dns_entry`

```
{
  struct Curl_dns_entry *dns = NULL;
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](hostasyn_c_docs.md)

### `Curl_easy`

```
 */
CURLcode Curl_addrinfo_callback(struct Curl_easy *data,
                                int status,
```

[↑ Back to docs](hostasyn_c_docs.md)

### `Curl_freeaddrinfo`

```
        /* failed to store, cleanup and return error */
        Curl_freeaddrinfo(ai);
        result = CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](hostasyn_c_docs.md)

### `Curl_getaddrinfo`

```
/*
 * Curl_getaddrinfo() is the generic low-level name resolve API within this
 * source file. There are several versions of this function - for diffe...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `Curl_resolver_getaddrinfo`

```
{
  return Curl_resolver_getaddrinfo(data, hostname, port, waitp);
}
```

[↑ Back to docs](hostasyn_c_docs.md)

### `Curl_share_lock`

```
      if(data->share)
        Curl_share_lock(data, CURL_LOCK_DATA_DNS, CURL_LOCK_ACCESS_SINGLE);

```

[↑ Back to docs](hostasyn_c_docs.md)

### `Curl_share_unlock`

```
      if(data->share)
        Curl_share_unlock(data, CURL_LOCK_DATA_DNS);

```

[↑ Back to docs](hostasyn_c_docs.md)

### `cache`

```
 * ownership of the Curl_addrinfo passed, storing the resolved data
 * in the DNS cache.
 *
```

[↑ Back to docs](hostasyn_c_docs.md)

### `called`

```
/*
 * Curl_addrinfo_callback() gets called by ares, gethostbyname_thread()
 * or getaddrinfo_thread() when we got the name resolved (or not!).
```

[↑ Back to docs](hostasyn_c_docs.md)

### `char`

```
struct Curl_addrinfo *Curl_getaddrinfo(struct Curl_easy *data,
                                       const char *hostname,
                          ...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `cleanup`

```
      if(!dns) {
        /* failed to store, cleanup and return error */
        Curl_freeaddrinfo(ai);
```

[↑ Back to docs](hostasyn_c_docs.md)

### `const`

```
struct Curl_addrinfo *Curl_getaddrinfo(struct Curl_easy *data,
                                       const char *hostname,
                          ...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostasyn_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostasyn_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostasyn_c_docs.md)

### `curl_memory`

```
#include "url.h"
#include "curl_memory.h"
/* The last #include file should be: */
```

[↑ Back to docs](hostasyn_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](hostasyn_c_docs.md)


## D

### `DNS`

```
 * ownership of the Curl_addrinfo passed, storing the resolved data
 * in the DNS cache.
 *
```

[↑ Back to docs](hostasyn_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostasyn_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostasyn_c_docs.md)

### `data`

```

#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](hostasyn_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostasyn_c_docs.md)

### `different`

```
 * Curl_getaddrinfo() is the generic low-level name resolve API within this
 * source file. There are several versions of this function - for differen...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostasyn_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostasyn_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `dns`

```
{
  struct Curl_dns_entry *dns = NULL;
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](hostasyn_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostasyn_c_docs.md)

### `done`

```

 /* Set async.done TRUE last in this function since it may be used multi-
    threaded and once this is TRUE the other thread may read fields from th...
```

[↑ Back to docs](hostasyn_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostasyn_c_docs.md)

### `else`

```
    }
    else {
      result = CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](hostasyn_c_docs.md)

### `endif`

```
#include <netinet/in.h>
#endif
#ifdef HAVE_NETDB_H
```

[↑ Back to docs](hostasyn_c_docs.md)

### `error`

```
      if(!dns) {
        /* failed to store, cleanup and return error */
        Curl_freeaddrinfo(ai);
```

[↑ Back to docs](hostasyn_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostasyn_c_docs.md)


## F

### `failed`

```
      if(!dns) {
        /* failed to store, cleanup and return error */
        Curl_freeaddrinfo(ai);
```

[↑ Back to docs](hostasyn_c_docs.md)

### `fields`

```
 /* Set async.done TRUE last in this function since it may be used multi-
    threaded and once this is TRUE the other thread may read fields from the...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostasyn_c_docs.md)

### `for`

```
/***********************************************************************
 * Only for builds using asynchronous name resolves
 ************************...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `freed`

```

  /* IPv4: The input hostent struct will be freed by ares when we return from
     this function */
```

[↑ Back to docs](hostasyn_c_docs.md)

### `from`

```
 /* Set async.done TRUE last in this function since it may be used multi-
    threaded and once this is TRUE the other thread may read fields from the...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `function`

```
 *
 * If the status argument is CURL_ASYNC_SUCCESS, this function takes
 * ownership of the Curl_addrinfo passed, storing the resolved data
```

[↑ Back to docs](hostasyn_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](hostasyn_c_docs.md)


## G

### `generic`

```
/*
 * Curl_getaddrinfo() is the generic low-level name resolve API within this
 * source file. There are several versions of this function - for diffe...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `getaddrinfo_thread`

```
 * Curl_addrinfo_callback() gets called by ares, gethostbyname_thread()
 * or getaddrinfo_thread() when we got the name resolved (or not!).
 *
```

[↑ Back to docs](hostasyn_c_docs.md)

### `gethostbyname_thread`

```
/*
 * Curl_addrinfo_callback() gets called by ares, gethostbyname_thread()
 * or getaddrinfo_thread() when we got the name resolved (or not!).
```

[↑ Back to docs](hostasyn_c_docs.md)

### `gets`

```
/*
 * Curl_addrinfo_callback() gets called by ares, gethostbyname_thread()
 * or getaddrinfo_thread() when we got the name resolved (or not!).
```

[↑ Back to docs](hostasyn_c_docs.md)

### `got`

```
 * Curl_addrinfo_callback() gets called by ares, gethostbyname_thread()
 * or getaddrinfo_thread() when we got the name resolved (or not!).
 *
```

[↑ Back to docs](hostasyn_c_docs.md)


## H

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](hostasyn_c_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](hostasyn_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](hostasyn_c_docs.md)

### `hash`

```
#include "hostip.h"
#include "hash.h"
#include "share.h"
```

[↑ Back to docs](hostasyn_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostasyn_c_docs.md)

### `hostent`

```

  /* IPv4: The input hostent struct will be freed by ares when we return from
     this function */
```

[↑ Back to docs](hostasyn_c_docs.md)

### `hostip`

```
#include "sendf.h"
#include "hostip.h"
#include "hash.h"
```

[↑ Back to docs](hostasyn_c_docs.md)

### `hostname`

```
      dns = Curl_cache_addr(data, ai,
                            data->state.async.hostname, 0,
                            data->state.async.port);
```

[↑ Back to docs](hostasyn_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostasyn_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostasyn_c_docs.md)


## I

### `IPv4`

```

  /* IPv4: The input hostent struct will be freed by ares when we return from
     this function */
```

[↑ Back to docs](hostasyn_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hostasyn_c_docs.md)

### `ifdef`

```
 **********************************************************************/
#ifdef CURLRES_ASYNCH

```

[↑ Back to docs](hostasyn_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostasyn_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](hostasyn_c_docs.md)

### `inet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](hostasyn_c_docs.md)

### `input`

```

  /* IPv4: The input hostent struct will be freed by ares when we return from
     this function */
```

[↑ Back to docs](hostasyn_c_docs.md)

### `int`

```
CURLcode Curl_addrinfo_callback(struct Curl_easy *data,
                                int status,
                                struct Curl_addrin...
```

[↑ Back to docs](hostasyn_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostasyn_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hostasyn_c_docs.md)

### `last`

```
#include "curl_memory.h"
/* The last #include file should be: */
#include "memdebug.h"
```

[↑ Back to docs](hostasyn_c_docs.md)

### `layers`

```
 * source file. There are several versions of this function - for different
 * name resolve layers (selected at build-time). They all take this same s...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `level`

```
/*
 * Curl_getaddrinfo() is the generic low-level name resolve API within this
 * source file. There are several versions of this function - for diffe...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostasyn_c_docs.md)

### `locks`

```
 *
 * The storage operation locks and unlocks the DNS cache.
 */
```

[↑ Back to docs](hostasyn_c_docs.md)

### `low`

```
/*
 * Curl_getaddrinfo() is the generic low-level name resolve API within this
 * source file. There are several versions of this function - for diffe...
```

[↑ Back to docs](hostasyn_c_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostasyn_c_docs.md)

### `memdebug`

```
/* The last #include file should be: */
#include "memdebug.h"

```

[↑ Back to docs](hostasyn_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostasyn_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostasyn_c_docs.md)

### `multi`

```

 /* Set async.done TRUE last in this function since it may be used multi-
    threaded and once this is TRUE the other thread may read fields from th...
```

[↑ Back to docs](hostasyn_c_docs.md)


## N

### `NULL`

```
{
  struct Curl_dns_entry *dns = NULL;
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](hostasyn_c_docs.md)

### `name`

```
/***********************************************************************
 * Only for builds using asynchronous name resolves
 ************************...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `netdb`

```
#ifdef HAVE_NETDB_H
#include <netdb.h>
#endif
```

[↑ Back to docs](hostasyn_c_docs.md)

### `netinet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](hostasyn_c_docs.md)

### `not`

```
 * Curl_addrinfo_callback() gets called by ares, gethostbyname_thread()
 * or getaddrinfo_thread() when we got the name resolved (or not!).
 *
```

[↑ Back to docs](hostasyn_c_docs.md)


## O

### `Only`

```
/***********************************************************************
 * Only for builds using asynchronous name resolves
 ************************...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `once`

```
 /* Set async.done TRUE last in this function since it may be used multi-
    threaded and once this is TRUE the other thread may read fields from the...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `operation`

```
 *
 * The storage operation locks and unlocks the DNS cache.
 */
```

[↑ Back to docs](hostasyn_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostasyn_c_docs.md)

### `other`

```
 /* Set async.done TRUE last in this function since it may be used multi-
    threaded and once this is TRUE the other thread may read fields from the...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `ownership`

```
 * If the status argument is CURL_ASYNC_SUCCESS, this function takes
 * ownership of the Curl_addrinfo passed, storing the resolved data
 * in the DNS...
```

[↑ Back to docs](hostasyn_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `passed`

```
 * If the status argument is CURL_ASYNC_SUCCESS, this function takes
 * ownership of the Curl_addrinfo passed, storing the resolved data
 * in the DNS...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `port`

```
                            data->state.async.hostname, 0,
                            data->state.async.port);
      if(data->share)
```

[↑ Back to docs](hostasyn_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostasyn_c_docs.md)


## R

### `read`

```
/*
 * Curl_addrinfo_callback() gets called by ares, gethostbyname_thread()
 * or getaddrinfo_thread() when we got the name resolved (or not!).
```

[↑ Back to docs](hostasyn_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `resolve`

```
/***********************************************************************
 * Only for builds using asynchronous name resolves
 ************************...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `resolved`

```
 * Curl_addrinfo_callback() gets called by ares, gethostbyname_thread()
 * or getaddrinfo_thread() when we got the name resolved (or not!).
 *
```

[↑ Back to docs](hostasyn_c_docs.md)

### `resolves`

```
/***********************************************************************
 * Only for builds using asynchronous name resolves
 ************************...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `result`

```
  struct Curl_dns_entry *dns = NULL;
  CURLcode result = CURLE_OK;

```

[↑ Back to docs](hostasyn_c_docs.md)

### `return`

```
      if(!dns) {
        /* failed to store, cleanup and return error */
        Curl_freeaddrinfo(ai);
```

[↑ Back to docs](hostasyn_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hostasyn_c_docs.md)

### `Set`

```

 /* Set async.done TRUE last in this function since it may be used multi-
    threaded and once this is TRUE the other thread may read fields from th...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostasyn_c_docs.md)

### `same`

```
 * source file. There are several versions of this function - for different
 * name resolve layers (selected at build-time). They all take this same s...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `selected`

```
 * source file. There are several versions of this function - for different
 * name resolve layers (selected at build-time). They all take this same s...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostasyn_c_docs.md)

### `sendf`

```
#include "urldata.h"
#include "sendf.h"
#include "hostip.h"
```

[↑ Back to docs](hostasyn_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](hostasyn_c_docs.md)

### `several`

```
 * Curl_getaddrinfo() is the generic low-level name resolve API within this
 * source file. There are several versions of this function - for differen...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `share`

```
#include "hash.h"
#include "share.h"
#include "url.h"
```

[↑ Back to docs](hostasyn_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `since`

```

 /* Set async.done TRUE last in this function since it may be used multi-
    threaded and once this is TRUE the other thread may read fields from th...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostasyn_c_docs.md)

### `source`

```
 * Curl_getaddrinfo() is the generic low-level name resolve API within this
 * source file. There are several versions of this function - for differen...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `state`

```

  data->state.async.status = status;

```

[↑ Back to docs](hostasyn_c_docs.md)

### `status`

```
 *
 * If the status argument is CURL_ASYNC_SUCCESS, this function takes
 * ownership of the Curl_addrinfo passed, storing the resolved data
```

[↑ Back to docs](hostasyn_c_docs.md)

### `storage`

```
 *
 * The storage operation locks and unlocks the DNS cache.
 */
```

[↑ Back to docs](hostasyn_c_docs.md)

### `store`

```
      if(!dns) {
        /* failed to store, cleanup and return error */
        Curl_freeaddrinfo(ai);
```

[↑ Back to docs](hostasyn_c_docs.md)

### `storing`

```
 * If the status argument is CURL_ASYNC_SUCCESS, this function takes
 * ownership of the Curl_addrinfo passed, storing the resolved data
 * in the DNS...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `struct`

```
 */
CURLcode Curl_addrinfo_callback(struct Curl_easy *data,
                                int status,
```

[↑ Back to docs](hostasyn_c_docs.md)


## T

### `TRUE`

```

 /* Set async.done TRUE last in this function since it may be used multi-
    threaded and once this is TRUE the other thread may read fields from th...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `There`

```
 * Curl_getaddrinfo() is the generic low-level name resolve API within this
 * source file. There are several versions of this function - for differen...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `They`

```
 * source file. There are several versions of this function - for different
 * name resolve layers (selected at build-time). They all take this same s...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostasyn_c_docs.md)

### `take`

```
 *
 * If the status argument is CURL_ASYNC_SUCCESS, this function takes
 * ownership of the Curl_addrinfo passed, storing the resolved data
```

[↑ Back to docs](hostasyn_c_docs.md)

### `takes`

```
 *
 * If the status argument is CURL_ASYNC_SUCCESS, this function takes
 * ownership of the Curl_addrinfo passed, storing the resolved data
```

[↑ Back to docs](hostasyn_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostasyn_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `thread`

```
/*
 * Curl_addrinfo_callback() gets called by ares, gethostbyname_thread()
 * or getaddrinfo_thread() when we got the name resolved (or not!).
```

[↑ Back to docs](hostasyn_c_docs.md)

### `threaded`

```
 /* Set async.done TRUE last in this function since it may be used multi-
    threaded and once this is TRUE the other thread may read fields from the...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `time`

```
 * source file. There are several versions of this function - for different
 * name resolve layers (selected at build-time). They all take this same s...
```

[↑ Back to docs](hostasyn_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](hostasyn_c_docs.md)

### `unlocks`

```
 *
 * The storage operation locks and unlocks the DNS cache.
 */
```

[↑ Back to docs](hostasyn_c_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostasyn_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](hostasyn_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostasyn_c_docs.md)

### `used`

```

 /* Set async.done TRUE last in this function since it may be used multi-
    threaded and once this is TRUE the other thread may read fields from th...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `using`

```
/***********************************************************************
 * Only for builds using asynchronous name resolves
 ************************...
```

[↑ Back to docs](hostasyn_c_docs.md)


## V

### `versions`

```
 * Curl_getaddrinfo() is the generic low-level name resolve API within this
 * source file. There are several versions of this function - for differen...
```

[↑ Back to docs](hostasyn_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostasyn_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostasyn_c_docs.md)

### `waitp`

```
                                       int port,
                                       int *waitp)
{
```

[↑ Back to docs](hostasyn_c_docs.md)

### `when`

```
 * Curl_addrinfo_callback() gets called by ares, gethostbyname_thread()
 * or getaddrinfo_thread() when we got the name resolved (or not!).
 *
```

[↑ Back to docs](hostasyn_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostasyn_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostasyn_c_docs.md)

### `will`

```

  /* IPv4: The input hostent struct will be freed by ares when we return from
     this function */
```

[↑ Back to docs](hostasyn_c_docs.md)

### `within`

```
/*
 * Curl_getaddrinfo() is the generic low-level name resolve API within this
 * source file. There are several versions of this function - for diffe...
```

[↑ Back to docs](hostasyn_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostasyn_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostasyn_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
