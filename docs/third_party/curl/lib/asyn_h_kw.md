# Keywords Index: asyn.h

**Source:** `third_party/curl/lib/asyn.h`
**Total Keywords:** 292

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](asyn_h_docs.md)

### `All`

```
 * This header defines all functions in the internal asynch resolver interface.
 * All asynch resolvers need to provide these functions.
 * asyn-ares....
```

[↑ Back to docs](asyn_h_docs.md)

### `about`

```
 * that do not use threads. This is intended to be the "last chance" function
 * that cleans up an in-progress resolver completely (before its owner i...
```

[↑ Back to docs](asyn_h_docs.md)

### `acts`

```
 *
 * This acts like Curl_resolver_cancel() except it will block until any threads
 * associated with the resolver are complete. This never blocks for...
```

[↑ Back to docs](asyn_h_docs.md)

### `addrinfo`

```
#include "curl_setup.h"
#include "curl_addrinfo.h"

```

[↑ Back to docs](asyn_h_docs.md)

### `after`

```
 * successful, the 'hostent' is returned and the fourth argument will point to
 * memory we need to free after use. That memory *MUST* be freed with
 ...
```

[↑ Back to docs](asyn_h_docs.md)

### `all`

```
/*
 * This header defines all functions in the internal asynch resolver interface.
 * All asynch resolvers need to provide these functions.
```

[↑ Back to docs](asyn_h_docs.md)

### `allocated`

```
 * It is called from inside other functions to cancel currently performing
 * resolver request. Should also free any temporary resources allocated to
...
```

[↑ Back to docs](asyn_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](asyn_h_docs.md)

### `any`

```
 * Called from curl_global_init() to initialize global resolver environment.
 * Returning anything else than CURLE_OK fails curl_global_init().
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `anything`

```
 * Called from curl_global_init() to initialize global resolver environment.
 * Returning anything else than CURLE_OK fails curl_global_init().
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn_h_docs.md)

### `ares`

```
 * All asynch resolvers need to provide these functions.
 * asyn-ares.c and asyn-thread.c are the current implementations of asynch
 * resolver backen...
```

[↑ Back to docs](asyn_h_docs.md)

### `argument`

```
 * Returns name information about the given hostname and port number. If
 * successful, the 'hostent' is returned and the fourth argument will point t...
```

[↑ Back to docs](asyn_h_docs.md)

### `array`

```
 * This function is called from the multi_getsock() function.  'sock' is a
 * pointer to an array to hold the file descriptors, with 'numsock' being t...
```

[↑ Back to docs](asyn_h_docs.md)

### `associated`

```
 * This acts like Curl_resolver_cancel() except it will block until any threads
 * associated with the resolver are complete. This never blocks for re...
```

[↑ Back to docs](asyn_h_docs.md)

### `asyn`

```
/*
 * This header defines all functions in the internal asynch resolver interface.
 * All asynch resolvers need to provide these functions.
```

[↑ Back to docs](asyn_h_docs.md)

### `asynch`

```
/*
 * This header defines all functions in the internal asynch resolver interface.
 * All asynch resolvers need to provide these functions.
```

[↑ Back to docs](asyn_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `avoided`

```
 *
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
```

[↑ Back to docs](asyn_h_docs.md)


## B

### `backend`

```
 * asyn-ares.c and asyn-thread.c are the current implementations of asynch
 * resolver backends.
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `backends`

```
 * asyn-ares.c and asyn-thread.c are the current implementations of asynch
 * resolver backends.
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](asyn_h_docs.md)

### `before`

```
 * that do not use threads. This is intended to be the "last chance" function
 * that cleans up an in-progress resolver completely (before its owner i...
```

[↑ Back to docs](asyn_h_docs.md)

### `being`

```
 * This function is called from the multi_getsock() function.  'sock' is a
 * pointer to an array to hold the file descriptors, with 'numsock' being t...
```

[↑ Back to docs](asyn_h_docs.md)

### `bitmask`

```
 * size of that array (in number of entries). This function is supposed to
 * return bitmask indicating what file descriptors (referring to array inde...
```

[↑ Back to docs](asyn_h_docs.md)

### `block`

```
 *
 * This acts like Curl_resolver_cancel() except it will block until any threads
 * associated with the resolver are complete. This never blocks for...
```

[↑ Back to docs](asyn_h_docs.md)

### `blocks`

```
 * This acts like Curl_resolver_cancel() except it will block until any threads
 * associated with the resolver are complete. This never blocks for re...
```

[↑ Back to docs](asyn_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn_h_docs.md)

### `CURLE_COULDNT_RESOLVE_HOST`

```
 *
 * Returns CURLE_COULDNT_RESOLVE_HOST if the host was not resolved,
 * CURLE_OPERATION_TIMEDOUT if a time-out occurred, or other errors.
```

[↑ Back to docs](asyn_h_docs.md)

### `CURLE_OK`

```
 * Called from curl_global_init() to initialize global resolver environment.
 * Returning anything else than CURLE_OK fails curl_global_init().
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
 * Returns CURLE_COULDNT_RESOLVE_HOST if the host was not resolved,
 * CURLE_OPERATION_TIMEDOUT if a time-out occurred, or other errors.
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `CURLRES_ASYNCH`

```

#ifndef CURLRES_ASYNCH
/* convert these functions if an asynch resolver is not used */
```

[↑ Back to docs](asyn_h_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_resolver_init(struct Curl_easy *easy, void **resolver);

```

[↑ Back to docs](asyn_h_docs.md)

### `Called`

```
 *
 * Called from curl_global_init() to initialize global resolver environment.
 * Returning anything else than CURLE_OK fails curl_global_init().
```

[↑ Back to docs](asyn_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `Curl_addrinfo`

```
 */
struct Curl_addrinfo *Curl_resolver_getaddrinfo(struct Curl_easy *data,
                                                const char *hostname,
```

[↑ Back to docs](asyn_h_docs.md)

### `Curl_close`

```
 * Curl_resolver_cleanup()
 * Called from curl_easy_cleanup() -> Curl_close() to cleanup resolver
 * URL-state specific environment ('resolver' member...
```

[↑ Back to docs](asyn_h_docs.md)

### `Curl_dns_entry`

```
struct connectdata;
struct Curl_dns_entry;

```

[↑ Back to docs](asyn_h_docs.md)

### `Curl_easy`

```
struct hostent;
struct Curl_easy;
struct connectdata;
```

[↑ Back to docs](asyn_h_docs.md)

### `Curl_freeaddrinfo`

```
 * memory we need to free after use. That memory *MUST* be freed with
 * Curl_freeaddrinfo(), nothing else.
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `Curl_nop_stmt`

```
/* convert these functions if an asynch resolver is not used */
#define Curl_resolver_cancel(x) Curl_nop_stmt
#define Curl_resolver_kill(x) Curl_nop_s...
```

[↑ Back to docs](asyn_h_docs.md)

### `Curl_open`

```
 * Curl_resolver_init()
 * Called from curl_easy_init() -> Curl_open() to initialize resolver
 * URL-state specific environment ('resolver' member of ...
```

[↑ Back to docs](asyn_h_docs.md)

### `Curl_resolver_asynch`

```
#ifdef CURLRES_ASYNCH
#define Curl_resolver_asynch() 1
#else
```

[↑ Back to docs](asyn_h_docs.md)

### `Curl_resolver_cancel`

```
/*
 * Curl_resolver_cancel().
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `Curl_resolver_cleanup`

```
/*
 * Curl_resolver_cleanup()
 * Called from curl_easy_cleanup() -> Curl_close() to cleanup resolver
```

[↑ Back to docs](asyn_h_docs.md)

### `Curl_resolver_duphandle`

```
/*
 * Curl_resolver_duphandle()
 * Called from curl_easy_duphandle() to duplicate resolver URL-state specific
```

[↑ Back to docs](asyn_h_docs.md)

### `Curl_resolver_getaddrinfo`

```
/*
 * Curl_resolver_getaddrinfo() - when using this resolver
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `Curl_resolver_getsock`

```

/* Curl_resolver_getsock()
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `Curl_resolver_global_cleanup`

```
/*
 * Curl_resolver_global_cleanup()
 * Called from curl_global_cleanup() to destroy global resolver environment.
```

[↑ Back to docs](asyn_h_docs.md)

### `Curl_resolver_global_init`

```
/*
 * Curl_resolver_global_init()
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `Curl_resolver_init`

```
/*
 * Curl_resolver_init()
 * Called from curl_easy_init() -> Curl_open() to initialize resolver
```

[↑ Back to docs](asyn_h_docs.md)

### `Curl_resolver_is_resolved`

```
/*
 * Curl_resolver_is_resolved()
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `Curl_resolver_kill`

```
/*
 * Curl_resolver_kill().
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `Curl_resolver_wait_resolv`

```
/*
 * Curl_resolver_wait_resolv()
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `call`

```
 * pointer. Returning anything else than CURLE_OK causes failed
 * curl_easy_duphandle() call.
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `called`

```
 *
 * It is called from inside other functions to cancel currently performing
 * resolver request. Should also free any temporary resources allocated ...
```

[↑ Back to docs](asyn_h_docs.md)

### `cancel`

```
/*
 * Curl_resolver_cancel().
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `causes`

```
 * duplicate the 'from' handle and pass the resulting handle to the 'to'
 * pointer. Returning anything else than CURLE_OK causes failed
 * curl_easy_...
```

[↑ Back to docs](asyn_h_docs.md)

### `chance`

```
 * associated with the resolver are complete. This never blocks for resolvers
 * that do not use threads. This is intended to be the "last chance" fun...
```

[↑ Back to docs](asyn_h_docs.md)

### `char`

```
struct Curl_addrinfo *Curl_resolver_getaddrinfo(struct Curl_easy *data,
                                                const char *hostname,
        ...
```

[↑ Back to docs](asyn_h_docs.md)

### `check`

```
 *
 * Called repeatedly to check if a previous name resolve request has
 * completed. It should also make sure to time-out if the operation seems to
```

[↑ Back to docs](asyn_h_docs.md)

### `cleans`

```
 * that do not use threads. This is intended to be the "last chance" function
 * that cleans up an in-progress resolver completely (before its owner i...
```

[↑ Back to docs](asyn_h_docs.md)

### `cleanup`

```
/*
 * Curl_resolver_global_cleanup()
 * Called from curl_global_cleanup() to destroy global resolver environment.
```

[↑ Back to docs](asyn_h_docs.md)

### `code`

```
 * Returning anything else than CURLE_OK fails curl_easy_init() with the
 * correspondent code.
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `complete`

```
 * resolver request. Should also free any temporary resources allocated to
 * perform a request. This never waits for resolver threads to complete.
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `completed`

```
 * Called repeatedly to check if a previous name resolve request has
 * completed. It should also make sure to time-out if the operation seems to
 * t...
```

[↑ Back to docs](asyn_h_docs.md)

### `completely`

```
 * that do not use threads. This is intended to be the "last chance" function
 * that cleans up an in-progress resolver completely (before its owner i...
```

[↑ Back to docs](asyn_h_docs.md)

### `comply`

```
 * Each resolver backend must of course make sure to return data in the
 * correct format to comply with this.
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `conn`

```
struct Curl_easy;
struct connectdata;
struct Curl_dns_entry;
```

[↑ Back to docs](asyn_h_docs.md)

### `connectdata`

```
struct Curl_easy;
struct connectdata;
struct Curl_dns_entry;
```

[↑ Back to docs](asyn_h_docs.md)

### `connected`

```
 * URL-state specific environment ('resolver' member of the UrlState
 * structure). Should destroy the handler and free all resources connected to
 * ...
```

[↑ Back to docs](asyn_h_docs.md)

### `const`

```
struct Curl_addrinfo *Curl_resolver_getaddrinfo(struct Curl_easy *data,
                                                const char *hostname,
        ...
```

[↑ Back to docs](asyn_h_docs.md)

### `convert`

```
#ifndef CURLRES_ASYNCH
/* convert these functions if an asynch resolver is not used */
#define Curl_resolver_cancel(x) Curl_nop_stmt
```

[↑ Back to docs](asyn_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](asyn_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `correct`

```
 * Each resolver backend must of course make sure to return data in the
 * correct format to comply with this.
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `correspondent`

```
 * Returning anything else than CURLE_OK fails curl_easy_init() with the
 * correspondent code.
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `course`

```
 *
 * Each resolver backend must of course make sure to return data in the
 * correct format to comply with this.
```

[↑ Back to docs](asyn_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `curl_addrinfo`

```
#include "curl_setup.h"
#include "curl_addrinfo.h"

```

[↑ Back to docs](asyn_h_docs.md)

### `curl_easy_cleanup`

```
 * Curl_resolver_cleanup()
 * Called from curl_easy_cleanup() -> Curl_close() to cleanup resolver
 * URL-state specific environment ('resolver' member...
```

[↑ Back to docs](asyn_h_docs.md)

### `curl_easy_duphandle`

```
 * Curl_resolver_duphandle()
 * Called from curl_easy_duphandle() to duplicate resolver URL-state specific
 * environment ('resolver' member of the Ur...
```

[↑ Back to docs](asyn_h_docs.md)

### `curl_easy_init`

```
 * Curl_resolver_init()
 * Called from curl_easy_init() -> Curl_open() to initialize resolver
 * URL-state specific environment ('resolver' member of ...
```

[↑ Back to docs](asyn_h_docs.md)

### `curl_global_cleanup`

```
 * Curl_resolver_global_cleanup()
 * Called from curl_global_cleanup() to destroy global resolver environment.
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `curl_global_init`

```
 *
 * Called from curl_global_init() to initialize global resolver environment.
 * Returning anything else than CURLE_OK fails curl_global_init().
```

[↑ Back to docs](asyn_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"
#include "curl_addrinfo.h"
```

[↑ Back to docs](asyn_h_docs.md)

### `curl_socket_t`

```
 */
int Curl_resolver_getsock(struct Curl_easy *data, curl_socket_t *sock);

```

[↑ Back to docs](asyn_h_docs.md)

### `current`

```
 * All asynch resolvers need to provide these functions.
 * asyn-ares.c and asyn-thread.c are the current implementations of asynch
 * resolver backen...
```

[↑ Back to docs](asyn_h_docs.md)

### `currently`

```
 *
 * It is called from inside other functions to cancel currently performing
 * resolver request. Should also free any temporary resources allocated ...
```

[↑ Back to docs](asyn_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `data`

```
struct Curl_easy;
struct connectdata;
struct Curl_dns_entry;
```

[↑ Back to docs](asyn_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_ASYN_H
#define HEADER_CURL_ASYN_H
/***************************************************************************
```

[↑ Back to docs](asyn_h_docs.md)

### `defines`

```
/*
 * This header defines all functions in the internal asynch resolver interface.
 * All asynch resolvers need to provide these functions.
```

[↑ Back to docs](asyn_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn_h_docs.md)

### `descriptors`

```
 * This function is called from the multi_getsock() function.  'sock' is a
 * pointer to an array to hold the file descriptors, with 'numsock' being t...
```

[↑ Back to docs](asyn_h_docs.md)

### `destroy`

```
 * Curl_resolver_global_cleanup()
 * Called from curl_global_cleanup() to destroy global resolver environment.
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `die`

```
 * that cleans up an in-progress resolver completely (before its owner is about
 * to die).
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](asyn_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](asyn_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](asyn_h_docs.md)

### `dns`

```
struct connectdata;
struct Curl_dns_entry;

```

[↑ Back to docs](asyn_h_docs.md)

### `dnsentry`

```
CURLcode Curl_resolver_wait_resolv(struct Curl_easy *data,
                                   struct Curl_dns_entry **dnsentry);

```

[↑ Back to docs](asyn_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `duplicate`

```
 * Curl_resolver_duphandle()
 * Called from curl_easy_duphandle() to duplicate resolver URL-state specific
 * environment ('resolver' member of the Ur...
```

[↑ Back to docs](asyn_h_docs.md)


## E

### `Each`

```
 *
 * Each resolver backend must of course make sure to return data in the
 * correct format to comply with this.
```

[↑ Back to docs](asyn_h_docs.md)

### `easy`

```
struct hostent;
struct Curl_easy;
struct connectdata;
```

[↑ Back to docs](asyn_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `else`

```
 * Called from curl_global_init() to initialize global resolver environment.
 * Returning anything else than CURLE_OK fails curl_global_init().
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `end`

```
 * asyn-ares.c and asyn-thread.c are the current implementations of asynch
 * resolver backends.
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `endif`

```
#define Curl_resolver_cleanup(x) Curl_nop_stmt
#endif

```

[↑ Back to docs](asyn_h_docs.md)

### `entries`

```
 * pointer to an array to hold the file descriptors, with 'numsock' being the
 * size of that array (in number of entries). This function is supposed ...
```

[↑ Back to docs](asyn_h_docs.md)

### `entry`

```
struct connectdata;
struct Curl_dns_entry;

```

[↑ Back to docs](asyn_h_docs.md)

### `environment`

```
 *
 * Called from curl_global_init() to initialize global resolver environment.
 * Returning anything else than CURLE_OK fails curl_global_init().
```

[↑ Back to docs](asyn_h_docs.md)

### `errors`

```
 *
 * Returns normal CURLcode errors.
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `except`

```
 *
 * This acts like Curl_resolver_cancel() except it will block until any threads
 * associated with the resolver are complete. This never blocks for...
```

[↑ Back to docs](asyn_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](asyn_h_docs.md)


## F

### `failed`

```
 * duplicate the 'from' handle and pass the resulting handle to the 'to'
 * pointer. Returning anything else than CURLE_OK causes failed
 * curl_easy_...
```

[↑ Back to docs](asyn_h_docs.md)

### `fails`

```
 * Called from curl_global_init() to initialize global resolver environment.
 * Returning anything else than CURLE_OK fails curl_global_init().
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn_h_docs.md)

### `fill`

```
 * URL-state specific environment ('resolver' member of the UrlState
 * structure). Should fill the passed pointer by the initialized handler.
 * Retu...
```

[↑ Back to docs](asyn_h_docs.md)

### `finish`

```
 *
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
```

[↑ Back to docs](asyn_h_docs.md)

### `for`

```
 *
 * It is called from inside other functions to cancel currently performing
 * resolver request. Should also free any temporary resources allocated ...
```

[↑ Back to docs](asyn_h_docs.md)

### `format`

```
 *
 * Returns name information about the given hostname and port number. If
 * successful, the 'hostent' is returned and the fourth argument will poin...
```

[↑ Back to docs](asyn_h_docs.md)

### `fourth`

```
 * Returns name information about the given hostname and port number. If
 * successful, the 'hostent' is returned and the fourth argument will point t...
```

[↑ Back to docs](asyn_h_docs.md)

### `free`

```
 * URL-state specific environment ('resolver' member of the UrlState
 * structure). Should destroy the handler and free all resources connected to
 * ...
```

[↑ Back to docs](asyn_h_docs.md)

### `freed`

```
 * successful, the 'hostent' is returned and the fourth argument will point to
 * memory we need to free after use. That memory *MUST* be freed with
 ...
```

[↑ Back to docs](asyn_h_docs.md)

### `from`

```
 *
 * Called from curl_global_init() to initialize global resolver environment.
 * Returning anything else than CURLE_OK fails curl_global_init().
```

[↑ Back to docs](asyn_h_docs.md)

### `function`

```
/*
 * This header defines all functions in the internal asynch resolver interface.
 * All asynch resolvers need to provide these functions.
```

[↑ Back to docs](asyn_h_docs.md)

### `functions`

```
/*
 * This header defines all functions in the internal asynch resolver interface.
 * All asynch resolvers need to provide these functions.
```

[↑ Back to docs](asyn_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](asyn_h_docs.md)


## G

### `generic`

```

/********** end of generic resolver interface functions *****************/
#endif /* HEADER_CURL_ASYN_H */
```

[↑ Back to docs](asyn_h_docs.md)

### `getting`

```
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `given`

```
 *
 * Returns name information about the given hostname and port number. If
 * successful, the 'hostent' is returned and the fourth argument will poin...
```

[↑ Back to docs](asyn_h_docs.md)

### `global`

```
/*
 * Curl_resolver_global_init()
 *
```

[↑ Back to docs](asyn_h_docs.md)


## H

### `HEADER_CURL_ASYN_H`

```
#ifndef HEADER_CURL_ASYN_H
#define HEADER_CURL_ASYN_H
```

[↑ Back to docs](asyn_h_docs.md)

### `handle`

```
 * URL-state specific environment ('resolver' member of the UrlState
 * structure). Should fill the passed pointer by the initialized handler.
 * Retu...
```

[↑ Back to docs](asyn_h_docs.md)

### `handler`

```
 * URL-state specific environment ('resolver' member of the UrlState
 * structure). Should fill the passed pointer by the initialized handler.
 * Retu...
```

[↑ Back to docs](asyn_h_docs.md)

### `hang`

```
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `has`

```
 *
 * Called repeatedly to check if a previous name resolve request has
 * completed. It should also make sure to time-out if the operation seems to
```

[↑ Back to docs](asyn_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](asyn_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `header`

```
/*
 * This header defines all functions in the internal asynch resolver interface.
 * All asynch resolvers need to provide these functions.
```

[↑ Back to docs](asyn_h_docs.md)

### `hold`

```
 * This function is called from the multi_getsock() function.  'sock' is a
 * pointer to an array to hold the file descriptors, with 'numsock' being t...
```

[↑ Back to docs](asyn_h_docs.md)

### `host`

```
struct addrinfo;
struct hostent;
struct Curl_easy;
```

[↑ Back to docs](asyn_h_docs.md)

### `hostent`

```
struct addrinfo;
struct hostent;
struct Curl_easy;
```

[↑ Back to docs](asyn_h_docs.md)

### `hostname`

```
 *
 * Returns name information about the given hostname and port number. If
 * successful, the 'hostent' is returned and the fourth argument will poin...
```

[↑ Back to docs](asyn_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `ifdef`

```

#ifdef CURLRES_ASYNCH
#define Curl_resolver_asynch() 1
```

[↑ Back to docs](asyn_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_ASYN_H
#define HEADER_CURL_ASYN_H
```

[↑ Back to docs](asyn_h_docs.md)

### `implementations`

```
 * All asynch resolvers need to provide these functions.
 * asyn-ares.c and asyn-thread.c are the current implementations of asynch
 * resolver backen...
```

[↑ Back to docs](asyn_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `include`

```

#include "curl_setup.h"
#include "curl_addrinfo.h"
```

[↑ Back to docs](asyn_h_docs.md)

### `indexes`

```
 * size of that array (in number of entries). This function is supposed to
 * return bitmask indicating what file descriptors (referring to array inde...
```

[↑ Back to docs](asyn_h_docs.md)

### `indicating`

```
 * size of that array (in number of entries). This function is supposed to
 * return bitmask indicating what file descriptors (referring to array inde...
```

[↑ Back to docs](asyn_h_docs.md)

### `information`

```
 *
 * Returns name information about the given hostname and port number. If
 * successful, the 'hostent' is returned and the fourth argument will poin...
```

[↑ Back to docs](asyn_h_docs.md)

### `initialize`

```
 *
 * Called from curl_global_init() to initialize global resolver environment.
 * Returning anything else than CURLE_OK fails curl_global_init().
```

[↑ Back to docs](asyn_h_docs.md)

### `initialized`

```
 * URL-state specific environment ('resolver' member of the UrlState
 * structure). Should fill the passed pointer by the initialized handler.
 * Retu...
```

[↑ Back to docs](asyn_h_docs.md)

### `inside`

```
 *
 * It is called from inside other functions to cancel currently performing
 * resolver request. Should also free any temporary resources allocated ...
```

[↑ Back to docs](asyn_h_docs.md)

### `int`

```
/*
 * This header defines all functions in the internal asynch resolver interface.
 * All asynch resolvers need to provide these functions.
```

[↑ Back to docs](asyn_h_docs.md)

### `intended`

```
 * associated with the resolver are complete. This never blocks for resolvers
 * that do not use threads. This is intended to be the "last chance" fun...
```

[↑ Back to docs](asyn_h_docs.md)

### `interface`

```
/*
 * This header defines all functions in the internal asynch resolver interface.
 * All asynch resolvers need to provide these functions.
```

[↑ Back to docs](asyn_h_docs.md)

### `internal`

```
/*
 * This header defines all functions in the internal asynch resolver interface.
 * All asynch resolvers need to provide these functions.
```

[↑ Back to docs](asyn_h_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn_h_docs.md)

### `its`

```
 * resolver request. Should also free any temporary resources allocated to
 * perform a request. This never waits for resolver threads to complete.
 *
```

[↑ Back to docs](asyn_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](asyn_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `last`

```
 * associated with the resolver are complete. This never blocks for resolvers
 * that do not use threads. This is intended to be the "last chance" fun...
```

[↑ Back to docs](asyn_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn_h_docs.md)

### `like`

```
 *
 * This acts like Curl_resolver_cancel() except it will block until any threads
 * associated with the resolver are complete. This never blocks for...
```

[↑ Back to docs](asyn_h_docs.md)

### `long`

```
 * completed. It should also make sure to time-out if the operation seems to
 * take too long.
 *
```

[↑ Back to docs](asyn_h_docs.md)


## M

### `MUST`

```
 * successful, the 'hostent' is returned and the fourth argument will point to
 * memory we need to free after use. That memory *MUST* be freed with
 ...
```

[↑ Back to docs](asyn_h_docs.md)

### `make`

```
 * Called repeatedly to check if a previous name resolve request has
 * completed. It should also make sure to time-out if the operation seems to
 * t...
```

[↑ Back to docs](asyn_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](asyn_h_docs.md)

### `member`

```
 * Called from curl_easy_init() -> Curl_open() to initialize resolver
 * URL-state specific environment ('resolver' member of the UrlState
 * structur...
```

[↑ Back to docs](asyn_h_docs.md)

### `memory`

```
 * successful, the 'hostent' is returned and the fourth argument will point to
 * memory we need to free after use. That memory *MUST* be freed with
 ...
```

[↑ Back to docs](asyn_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](asyn_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](asyn_h_docs.md)

### `multi`

```
 *
 * This function is called from the multi_getsock() function.  'sock' is a
 * pointer to an array to hold the file descriptors, with 'numsock' bein...
```

[↑ Back to docs](asyn_h_docs.md)

### `multi_getsock`

```
 *
 * This function is called from the multi_getsock() function.  'sock' is a
 * pointer to an array to hold the file descriptors, with 'numsock' bein...
```

[↑ Back to docs](asyn_h_docs.md)

### `must`

```
 *
 * Each resolver backend must of course make sure to return data in the
 * correct format to comply with this.
```

[↑ Back to docs](asyn_h_docs.md)


## N

### `NULL`

```
 *
 * If 'entry' is non-NULL, make it point to the resolved dns entry
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `name`

```
 *
 * Called repeatedly to check if a previous name resolve request has
 * completed. It should also make sure to time-out if the operation seems to
```

[↑ Back to docs](asyn_h_docs.md)

### `need`

```
 * This header defines all functions in the internal asynch resolver interface.
 * All asynch resolvers need to provide these functions.
 * asyn-ares....
```

[↑ Back to docs](asyn_h_docs.md)

### `never`

```
 * resolver request. Should also free any temporary resources allocated to
 * perform a request. This never waits for resolver threads to complete.
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `non`

```
 *
 * If 'entry' is non-NULL, make it point to the resolved dns entry
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `normal`

```
 *
 * Returns normal CURLcode errors.
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `not`

```
 * associated with the resolver are complete. This never blocks for resolvers
 * that do not use threads. This is intended to be the "last chance" fun...
```

[↑ Back to docs](asyn_h_docs.md)

### `nothing`

```
 * memory we need to free after use. That memory *MUST* be freed with
 * Curl_freeaddrinfo(), nothing else.
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `number`

```
 * pointer to an array to hold the file descriptors, with 'numsock' being the
 * size of that array (in number of entries). This function is supposed ...
```

[↑ Back to docs](asyn_h_docs.md)

### `numsock`

```
 * This function is called from the multi_getsock() function.  'sock' is a
 * pointer to an array to hold the file descriptors, with 'numsock' being t...
```

[↑ Back to docs](asyn_h_docs.md)


## O

### `occurred`

```
 * Returns CURLE_COULDNT_RESOLVE_HOST if the host was not resolved,
 * CURLE_OPERATION_TIMEDOUT if a time-out occurred, or other errors.
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `operation`

```
 * Called repeatedly to check if a previous name resolve request has
 * completed. It should also make sure to time-out if the operation seems to
 * t...
```

[↑ Back to docs](asyn_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](asyn_h_docs.md)

### `other`

```
 *
 * It is called from inside other functions to cancel currently performing
 * resolver request. Should also free any temporary resources allocated ...
```

[↑ Back to docs](asyn_h_docs.md)

### `out`

```
 * that do not use threads. This is intended to be the "last chance" function
 * that cleans up an in-progress resolver completely (before its owner i...
```

[↑ Back to docs](asyn_h_docs.md)

### `owner`

```
 * that do not use threads. This is intended to be the "last chance" function
 * that cleans up an in-progress resolver completely (before its owner i...
```

[↑ Back to docs](asyn_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](asyn_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](asyn_h_docs.md)

### `pass`

```
 * URL-state specific environment ('resolver' member of the UrlState
 * structure). Should fill the passed pointer by the initialized handler.
 * Retu...
```

[↑ Back to docs](asyn_h_docs.md)

### `passed`

```
 * URL-state specific environment ('resolver' member of the UrlState
 * structure). Should fill the passed pointer by the initialized handler.
 * Retu...
```

[↑ Back to docs](asyn_h_docs.md)

### `perform`

```
 *
 * It is called from inside other functions to cancel currently performing
 * resolver request. Should also free any temporary resources allocated ...
```

[↑ Back to docs](asyn_h_docs.md)

### `performing`

```
 *
 * It is called from inside other functions to cancel currently performing
 * resolver request. Should also free any temporary resources allocated ...
```

[↑ Back to docs](asyn_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](asyn_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](asyn_h_docs.md)

### `point`

```
 * URL-state specific environment ('resolver' member of the UrlState
 * structure). Should fill the passed pointer by the initialized handler.
 * Retu...
```

[↑ Back to docs](asyn_h_docs.md)

### `pointer`

```
 * URL-state specific environment ('resolver' member of the UrlState
 * structure). Should fill the passed pointer by the initialized handler.
 * Retu...
```

[↑ Back to docs](asyn_h_docs.md)

### `port`

```
 *
 * Returns name information about the given hostname and port number. If
 * successful, the 'hostent' is returned and the fourth argument will poin...
```

[↑ Back to docs](asyn_h_docs.md)

### `previous`

```
 *
 * Called repeatedly to check if a previous name resolve request has
 * completed. It should also make sure to time-out if the operation seems to
```

[↑ Back to docs](asyn_h_docs.md)

### `progress`

```
 * that do not use threads. This is intended to be the "last chance" function
 * that cleans up an in-progress resolver completely (before its owner i...
```

[↑ Back to docs](asyn_h_docs.md)

### `provide`

```
 * This header defines all functions in the internal asynch resolver interface.
 * All asynch resolvers need to provide these functions.
 * asyn-ares....
```

[↑ Back to docs](asyn_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](asyn_h_docs.md)


## R

### `Returning`

```
 * Called from curl_global_init() to initialize global resolver environment.
 * Returning anything else than CURLE_OK fails curl_global_init().
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `Returns`

```
 *
 * Returns normal CURLcode errors.
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `read`

```
 * All asynch resolvers need to provide these functions.
 * asyn-ares.c and asyn-thread.c are the current implementations of asynch
 * resolver backen...
```

[↑ Back to docs](asyn_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](asyn_h_docs.md)

### `referring`

```
 * size of that array (in number of entries). This function is supposed to
 * return bitmask indicating what file descriptors (referring to array inde...
```

[↑ Back to docs](asyn_h_docs.md)

### `repeatedly`

```
 *
 * Called repeatedly to check if a previous name resolve request has
 * completed. It should also make sure to time-out if the operation seems to
```

[↑ Back to docs](asyn_h_docs.md)

### `request`

```
 * It is called from inside other functions to cancel currently performing
 * resolver request. Should also free any temporary resources allocated to
...
```

[↑ Back to docs](asyn_h_docs.md)

### `resolve`

```
/*
 * This header defines all functions in the internal asynch resolver interface.
 * All asynch resolvers need to provide these functions.
```

[↑ Back to docs](asyn_h_docs.md)

### `resolved`

```
/*
 * Curl_resolver_is_resolved()
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `resolver`

```
/*
 * This header defines all functions in the internal asynch resolver interface.
 * All asynch resolvers need to provide these functions.
```

[↑ Back to docs](asyn_h_docs.md)

### `resolvers`

```
 * This header defines all functions in the internal asynch resolver interface.
 * All asynch resolvers need to provide these functions.
 * asyn-ares....
```

[↑ Back to docs](asyn_h_docs.md)

### `resources`

```
 * URL-state specific environment ('resolver' member of the UrlState
 * structure). Should destroy the handler and free all resources connected to
 * ...
```

[↑ Back to docs](asyn_h_docs.md)

### `resulting`

```
 * environment ('resolver' member of the UrlState structure). Should
 * duplicate the 'from' handle and pass the resulting handle to the 'to'
 * point...
```

[↑ Back to docs](asyn_h_docs.md)

### `return`

```
 * size of that array (in number of entries). This function is supposed to
 * return bitmask indicating what file descriptors (referring to array inde...
```

[↑ Back to docs](asyn_h_docs.md)

### `returned`

```
 * Returns name information about the given hostname and port number. If
 * successful, the 'hostent' is returned and the fourth argument will point t...
```

[↑ Back to docs](asyn_h_docs.md)

### `risk`

```
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
 *
```

[↑ Back to docs](asyn_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `Should`

```
 * URL-state specific environment ('resolver' member of the UrlState
 * structure). Should fill the passed pointer by the initialized handler.
 * Retu...
```

[↑ Back to docs](asyn_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](asyn_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `safe`

```
 *
 * It is safe to call this when conn is in any state.
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `seems`

```
 * Called repeatedly to check if a previous name resolve request has
 * completed. It should also make sure to time-out if the operation seems to
 * t...
```

[↑ Back to docs](asyn_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](asyn_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](asyn_h_docs.md)

### `since`

```
 *
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
```

[↑ Back to docs](asyn_h_docs.md)

### `size`

```
 * pointer to an array to hold the file descriptors, with 'numsock' being the
 * size of that array (in number of entries). This function is supposed ...
```

[↑ Back to docs](asyn_h_docs.md)

### `sock`

```

/* Curl_resolver_getsock()
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn_h_docs.md)

### `specific`

```
 * Called from curl_easy_init() -> Curl_open() to initialize resolver
 * URL-state specific environment ('resolver' member of the UrlState
 * structur...
```

[↑ Back to docs](asyn_h_docs.md)

### `state`

```
 * Called from curl_easy_init() -> Curl_open() to initialize resolver
 * URL-state specific environment ('resolver' member of the UrlState
 * structur...
```

[↑ Back to docs](asyn_h_docs.md)

### `struct`

```

struct addrinfo;
struct hostent;
```

[↑ Back to docs](asyn_h_docs.md)

### `structure`

```
 * URL-state specific environment ('resolver' member of the UrlState
 * structure). Should fill the passed pointer by the initialized handler.
 * Retu...
```

[↑ Back to docs](asyn_h_docs.md)

### `successful`

```
 * Returns name information about the given hostname and port number. If
 * successful, the 'hostent' is returned and the fourth argument will point t...
```

[↑ Back to docs](asyn_h_docs.md)

### `supposed`

```
 * pointer to an array to hold the file descriptors, with 'numsock' being the
 * size of that array (in number of entries). This function is supposed ...
```

[↑ Back to docs](asyn_h_docs.md)

### `sure`

```
 * Called repeatedly to check if a previous name resolve request has
 * completed. It should also make sure to time-out if the operation seems to
 * t...
```

[↑ Back to docs](asyn_h_docs.md)


## T

### `That`

```
 * successful, the 'hostent' is returned and the fourth argument will point to
 * memory we need to free after use. That memory *MUST* be freed with
 ...
```

[↑ Back to docs](asyn_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](asyn_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn_h_docs.md)

### `take`

```
 * completed. It should also make sure to time-out if the operation seems to
 * take too long.
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `temporary`

```
 * It is called from inside other functions to cancel currently performing
 * resolver request. Should also free any temporary resources allocated to
...
```

[↑ Back to docs](asyn_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](asyn_h_docs.md)

### `than`

```
 * Called from curl_global_init() to initialize global resolver environment.
 * Returning anything else than CURLE_OK fails curl_global_init().
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `that`

```
 * associated with the resolver are complete. This never blocks for resolvers
 * that do not use threads. This is intended to be the "last chance" fun...
```

[↑ Back to docs](asyn_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn_h_docs.md)

### `these`

```
 * This header defines all functions in the internal asynch resolver interface.
 * All asynch resolvers need to provide these functions.
 * asyn-ares....
```

[↑ Back to docs](asyn_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](asyn_h_docs.md)

### `thread`

```
 * All asynch resolvers need to provide these functions.
 * asyn-ares.c and asyn-thread.c are the current implementations of asynch
 * resolver backen...
```

[↑ Back to docs](asyn_h_docs.md)

### `threads`

```
 * resolver request. Should also free any temporary resources allocated to
 * perform a request. This never waits for resolver threads to complete.
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `time`

```
 * Called repeatedly to check if a previous name resolve request has
 * completed. It should also make sure to time-out if the operation seems to
 * t...
```

[↑ Back to docs](asyn_h_docs.md)

### `to`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](asyn_h_docs.md)

### `too`

```
 * completed. It should also make sure to time-out if the operation seems to
 * take too long.
 *
```

[↑ Back to docs](asyn_h_docs.md)


## U

### `URL`

```
#ifndef HEADER_CURL_ASYN_H
#define HEADER_CURL_ASYN_H
```

[↑ Back to docs](asyn_h_docs.md)

### `UrlState`

```
 * Called from curl_easy_init() -> Curl_open() to initialize resolver
 * URL-state specific environment ('resolver' member of the UrlState
 * structur...
```

[↑ Back to docs](asyn_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `until`

```
 *
 * This acts like Curl_resolver_cancel() except it will block until any threads
 * associated with the resolver are complete. This never blocks for...
```

[↑ Back to docs](asyn_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](asyn_h_docs.md)

### `used`

```
#ifndef CURLRES_ASYNCH
/* convert these functions if an asynch resolver is not used */
#define Curl_resolver_cancel(x) Curl_nop_stmt
```

[↑ Back to docs](asyn_h_docs.md)

### `using`

```
 *
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
```

[↑ Back to docs](asyn_h_docs.md)


## V

### `void`

```
 */
int Curl_resolver_global_init(void);

```

[↑ Back to docs](asyn_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](asyn_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](asyn_h_docs.md)

### `Waits`

```
 *
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
```

[↑ Back to docs](asyn_h_docs.md)

### `wait`

```
 * resolver request. Should also free any temporary resources allocated to
 * perform a request. This never waits for resolver threads to complete.
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `waitp`

```
                                                int port,
                                                int *waitp);

```

[↑ Back to docs](asyn_h_docs.md)

### `waits`

```
 * resolver request. Should also free any temporary resources allocated to
 * perform a request. This never waits for resolver threads to complete.
 *
```

[↑ Back to docs](asyn_h_docs.md)

### `was`

```
 *
 * Returns CURLE_COULDNT_RESOLVE_HOST if the host was not resolved,
 * CURLE_OPERATION_TIMEDOUT if a time-out occurred, or other errors.
```

[↑ Back to docs](asyn_h_docs.md)

### `what`

```
 * size of that array (in number of entries). This function is supposed to
 * return bitmask indicating what file descriptors (referring to array inde...
```

[↑ Back to docs](asyn_h_docs.md)

### `when`

```
 *
 * It is safe to call this when conn is in any state.
 */
```

[↑ Back to docs](asyn_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](asyn_h_docs.md)

### `will`

```
 *
 * This acts like Curl_resolver_cancel() except it will block until any threads
 * associated with the resolver are complete. This never blocks for...
```

[↑ Back to docs](asyn_h_docs.md)

### `with`

```
 * structure). Should fill the passed pointer by the initialized handler.
 * Returning anything else than CURLE_OK fails curl_easy_init() with the
 * ...
```

[↑ Back to docs](asyn_h_docs.md)

### `write`

```
 * return bitmask indicating what file descriptors (referring to array indexes
 * in the 'sock' array) to wait for, read/write.
 */
```

[↑ Back to docs](asyn_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](asyn_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](asyn_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
