# Keywords Index: easy.h

**Source:** `third_party/curl/include/curl/easy.h`
**Total Keywords:** 208

---


## A

### `AFTER`

```
 * will be filled in accordingly and can be relied upon only if the function
 * returns CURLE_OK. This function is intended to get used *AFTER* a perf...
```

[↑ Back to docs](easy_h_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](easy_h_docs.md)

### `accordingly`

```
 * which is documented in each manpage of the option. The data pointed to
 * will be filled in accordingly and can be relied upon only if the function...
```

[↑ Back to docs](easy_h_docs.md)

### `after`

```
 *
 * Receives data from the connected socket. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
```

[↑ Back to docs](easy_h_docs.md)

### `all`

```
 * returns CURLE_OK. This function is intended to get used *AFTER* a performed
 * transfer, all results from this function are undefined until the tra...
```

[↑ Back to docs](easy_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easy_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easy_h_docs.md)

### `applications`

```
 * options, internal state info and things like persistent connections cannot
 * be transferred. It is useful in multithreaded applications when you c...
```

[↑ Back to docs](easy_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_h_docs.md)

### `argument`

```
 * Request internal information from the curl session with this function.
 * The third argument MUST be pointing to the specific type of the used opti...
```

[↑ Back to docs](easy_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easy_h_docs.md)

### `avoid`

```
 * be transferred. It is useful in multithreaded applications when you can run
 * curl_easy_duphandle() for each new thread to avoid a series of ident...
```

[↑ Back to docs](easy_h_docs.md)


## B

### `back`

```
 *
 * Re-initializes a CURL handle to the default values. This puts back the
 * handle to the same state as it was in when it was just created.
```

[↑ Back to docs](easy_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](easy_h_docs.md)

### `bit`

```

/* Flag bits in the curl_blob struct: */
#define CURL_BLOB_COPY   1 /* tell libcurl to copy the data */
```

[↑ Back to docs](easy_h_docs.md)

### `bits`

```

/* Flag bits in the curl_blob struct: */
#define CURL_BLOB_COPY   1 /* tell libcurl to copy the data */
```

[↑ Back to docs](easy_h_docs.md)

### `buffer`

```
 */
CURL_EXTERN CURLcode curl_easy_recv(CURL *curl, void *buffer, size_t buflen,
                                    size_t *n);
```

[↑ Back to docs](easy_h_docs.md)

### `buflen`

```
 */
CURL_EXTERN CURLcode curl_easy_recv(CURL *curl, void *buffer, size_t buflen,
                                    size_t *n);
```

[↑ Back to docs](easy_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_h_docs.md)

### `CURL`

```
#ifndef CURLINC_EASY_H
#define CURLINC_EASY_H
```

[↑ Back to docs](easy_h_docs.md)

### `CURLE_OK`

```
 * will be filled in accordingly and can be relied upon only if the function
 * returns CURLE_OK. This function is intended to get used *AFTER* a perf...
```

[↑ Back to docs](easy_h_docs.md)

### `CURLINC_EASY_H`

```
#ifndef CURLINC_EASY_H
#define CURLINC_EASY_H
```

[↑ Back to docs](easy_h_docs.md)

### `CURLINFO`

```
 */
CURL_EXTERN CURLcode curl_easy_getinfo(CURL *curl, CURLINFO info, ...);

```

[↑ Back to docs](easy_h_docs.md)

### `CURLOPT_CONNECT_ONLY`

```
 * Receives data from the connected socket. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
 */
```

[↑ Back to docs](easy_h_docs.md)

### `CURL_BLOB_COPY`

```
/* Flag bits in the curl_blob struct: */
#define CURL_BLOB_COPY   1 /* tell libcurl to copy the data */
#define CURL_BLOB_NOCOPY 0 /* tell libcurl to ...
```

[↑ Back to docs](easy_h_docs.md)

### `CURL_BLOB_NOCOPY`

```
#define CURL_BLOB_COPY   1 /* tell libcurl to copy the data */
#define CURL_BLOB_NOCOPY 0 /* tell libcurl to NOT copy the data */

```

[↑ Back to docs](easy_h_docs.md)

### `CURL_EXTERN`

```

CURL_EXTERN CURL *curl_easy_init(void);
CURL_EXTERN CURLcode curl_easy_setopt(CURL *curl, CURLoption option, ...);
```

[↑ Back to docs](easy_h_docs.md)

### `CURLcode`

```
CURL_EXTERN CURL *curl_easy_init(void);
CURL_EXTERN CURLcode curl_easy_setopt(CURL *curl, CURLoption option, ...);
CURL_EXTERN CURLcode curl_easy_perf...
```

[↑ Back to docs](easy_h_docs.md)

### `CURLoption`

```
CURL_EXTERN CURL *curl_easy_init(void);
CURL_EXTERN CURLcode curl_easy_setopt(CURL *curl, CURLoption option, ...);
CURL_EXTERN CURLcode curl_easy_perf...
```

[↑ Back to docs](easy_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](easy_h_docs.md)

### `Creates`

```
 *
 * Creates a new curl session handle with the same options set for the handle
 * passed in. Duplicating a handle could only be a matter of cloning ...
```

[↑ Back to docs](easy_h_docs.md)

### `cache`

```
 *
 * It does keep: live connections, the Session ID cache, the DNS cache and the
 * cookies.
```

[↑ Back to docs](easy_h_docs.md)

### `can`

```
 * which is documented in each manpage of the option. The data pointed to
 * will be filled in accordingly and can be relied upon only if the function...
```

[↑ Back to docs](easy_h_docs.md)

### `cannot`

```
 * passed in. Duplicating a handle could only be a matter of cloning data and
 * options, internal state info and things like persistent connections c...
```

[↑ Back to docs](easy_h_docs.md)

### `cloning`

```
 * Creates a new curl session handle with the same options set for the handle
 * passed in. Duplicating a handle could only be a matter of cloning dat...
```

[↑ Back to docs](easy_h_docs.md)

### `completed`

```
 * transfer, all results from this function are undefined until the transfer
 * is completed.
 */
```

[↑ Back to docs](easy_h_docs.md)

### `connected`

```
 *
 * Receives data from the connected socket. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
```

[↑ Back to docs](easy_h_docs.md)

### `connection`

```
 * passed in. Duplicating a handle could only be a matter of cloning data and
 * options, internal state info and things like persistent connections c...
```

[↑ Back to docs](easy_h_docs.md)

### `connections`

```
 * passed in. Duplicating a handle could only be a matter of cloning data and
 * options, internal state info and things like persistent connections c...
```

[↑ Back to docs](easy_h_docs.md)

### `const`

```
 */
CURL_EXTERN CURLcode curl_easy_send(CURL *curl, const void *buffer,
                                    size_t buflen, size_t *n);
```

[↑ Back to docs](easy_h_docs.md)

### `cookies`

```
 * It does keep: live connections, the Session ID cache, the DNS cache and the
 * cookies.
 */
```

[↑ Back to docs](easy_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](easy_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easy_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easy_h_docs.md)

### `could`

```
 * Creates a new curl session handle with the same options set for the handle
 * passed in. Duplicating a handle could only be a matter of cloning dat...
```

[↑ Back to docs](easy_h_docs.md)

### `created`

```
 * Re-initializes a CURL handle to the default values. This puts back the
 * handle to the same state as it was in when it was just created.
 *
```

[↑ Back to docs](easy_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easy_h_docs.md)

### `curl_blob`

```

/* Flag bits in the curl_blob struct: */
#define CURL_BLOB_COPY   1 /* tell libcurl to copy the data */
```

[↑ Back to docs](easy_h_docs.md)

### `curl_easy_cleanup`

```
CURL_EXTERN CURLcode curl_easy_perform(CURL *curl);
CURL_EXTERN void curl_easy_cleanup(CURL *curl);

```

[↑ Back to docs](easy_h_docs.md)

### `curl_easy_duphandle`

```
/*
 * NAME curl_easy_duphandle()
 *
```

[↑ Back to docs](easy_h_docs.md)

### `curl_easy_getinfo`

```
/*
 * NAME curl_easy_getinfo()
 *
```

[↑ Back to docs](easy_h_docs.md)

### `curl_easy_init`

```

CURL_EXTERN CURL *curl_easy_init(void);
CURL_EXTERN CURLcode curl_easy_setopt(CURL *curl, CURLoption option, ...);
```

[↑ Back to docs](easy_h_docs.md)

### `curl_easy_perform`

```
CURL_EXTERN CURLcode curl_easy_setopt(CURL *curl, CURLoption option, ...);
CURL_EXTERN CURLcode curl_easy_perform(CURL *curl);
CURL_EXTERN void curl_e...
```

[↑ Back to docs](easy_h_docs.md)

### `curl_easy_recv`

```
/*
 * NAME curl_easy_recv()
 *
```

[↑ Back to docs](easy_h_docs.md)

### `curl_easy_reset`

```
/*
 * NAME curl_easy_reset()
 *
```

[↑ Back to docs](easy_h_docs.md)

### `curl_easy_send`

```
/*
 * NAME curl_easy_send()
 *
```

[↑ Back to docs](easy_h_docs.md)

### `curl_easy_setopt`

```
CURL_EXTERN CURL *curl_easy_init(void);
CURL_EXTERN CURLcode curl_easy_setopt(CURL *curl, CURLoption option, ...);
CURL_EXTERN CURLcode curl_easy_perf...
```

[↑ Back to docs](easy_h_docs.md)

### `curl_easy_upkeep`

```
/*
 * NAME curl_easy_upkeep()
 *
```

[↑ Back to docs](easy_h_docs.md)


## D

### `DESCRIPTION`

```
 *
 * DESCRIPTION
 *
```

[↑ Back to docs](easy_h_docs.md)

### `DNS`

```
 *
 * It does keep: live connections, the Session ID cache, the DNS cache and the
 * cookies.
```

[↑ Back to docs](easy_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](easy_h_docs.md)

### `Duplicating`

```
 * Creates a new curl session handle with the same options set for the handle
 * passed in. Duplicating a handle could only be a matter of cloning dat...
```

[↑ Back to docs](easy_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](easy_h_docs.md)

### `data`

```
/* Flag bits in the curl_blob struct: */
#define CURL_BLOB_COPY   1 /* tell libcurl to copy the data */
#define CURL_BLOB_NOCOPY 0 /* tell libcurl to ...
```

[↑ Back to docs](easy_h_docs.md)

### `default`

```
 *
 * Re-initializes a CURL handle to the default values. This puts back the
 * handle to the same state as it was in when it was just created.
```

[↑ Back to docs](easy_h_docs.md)

### `define`

```
#ifndef CURLINC_EASY_H
#define CURLINC_EASY_H
/***************************************************************************
```

[↑ Back to docs](easy_h_docs.md)

### `defined`

```
  size_t len;
  unsigned int flags; /* bit 0 is defined, the rest are reserved and should be
                         left zeroes */
```

[↑ Back to docs](easy_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easy_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](easy_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easy_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easy_h_docs.md)

### `documented`

```
 * The third argument MUST be pointing to the specific type of the used option
 * which is documented in each manpage of the option. The data pointed ...
```

[↑ Back to docs](easy_h_docs.md)

### `does`

```
 *
 * It does keep: live connections, the Session ID cache, the DNS cache and the
 * cookies.
```

[↑ Back to docs](easy_h_docs.md)


## E

### `each`

```
 * The third argument MUST be pointing to the specific type of the used option
 * which is documented in each manpage of the option. The data pointed ...
```

[↑ Back to docs](easy_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](easy_h_docs.md)

### `end`

```
extern "C" {
#endif

```

[↑ Back to docs](easy_h_docs.md)

### `endif`

```
extern "C" {
#endif

```

[↑ Back to docs](easy_h_docs.md)

### `every`

```
 * curl_easy_duphandle() for each new thread to avoid a series of identical
 * curl_easy_setopt() invokes in every thread.
 */
```

[↑ Back to docs](easy_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](easy_h_docs.md)

### `extern`

```
#ifdef  __cplusplus
extern "C" {
#endif
```

[↑ Back to docs](easy_h_docs.md)


## F

### `Flag`

```

/* Flag bits in the curl_blob struct: */
#define CURL_BLOB_COPY   1 /* tell libcurl to copy the data */
```

[↑ Back to docs](easy_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_h_docs.md)

### `filled`

```
 * which is documented in each manpage of the option. The data pointed to
 * will be filled in accordingly and can be relied upon only if the function...
```

[↑ Back to docs](easy_h_docs.md)

### `flags`

```
  size_t len;
  unsigned int flags; /* bit 0 is defined, the rest are reserved and should be
                         left zeroes */
```

[↑ Back to docs](easy_h_docs.md)

### `for`

```
CURL_EXTERN CURLcode curl_easy_setopt(CURL *curl, CURLoption option, ...);
CURL_EXTERN CURLcode curl_easy_perform(CURL *curl);
CURL_EXTERN void curl_e...
```

[↑ Back to docs](easy_h_docs.md)

### `from`

```
 *
 * Request internal information from the curl session with this function.
 * The third argument MUST be pointing to the specific type of the used o...
```

[↑ Back to docs](easy_h_docs.md)

### `function`

```
 *
 * Request internal information from the curl session with this function.
 * The third argument MUST be pointing to the specific type of the used o...
```

[↑ Back to docs](easy_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](easy_h_docs.md)


## G

### `get`

```
/*
 * NAME curl_easy_getinfo()
 *
```

[↑ Back to docs](easy_h_docs.md)

### `given`

```
 *
 * Performs connection upkeep for the given session handle.
 */
```

[↑ Back to docs](easy_h_docs.md)


## H

### `handle`

```
/*
 * NAME curl_easy_duphandle()
 *
```

[↑ Back to docs](easy_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easy_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](easy_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easy_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easy_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](easy_h_docs.md)

### `identical`

```
 * be transferred. It is useful in multithreaded applications when you can run
 * curl_easy_duphandle() for each new thread to avoid a series of ident...
```

[↑ Back to docs](easy_h_docs.md)

### `ifdef`

```
 ***************************************************************************/
#ifdef  __cplusplus
extern "C" {
```

[↑ Back to docs](easy_h_docs.md)

### `ifndef`

```
#ifndef CURLINC_EASY_H
#define CURLINC_EASY_H
```

[↑ Back to docs](easy_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](easy_h_docs.md)

### `info`

```
/*
 * NAME curl_easy_getinfo()
 *
```

[↑ Back to docs](easy_h_docs.md)

### `information`

```
 *
 * Request internal information from the curl session with this function.
 * The third argument MUST be pointing to the specific type of the used o...
```

[↑ Back to docs](easy_h_docs.md)

### `initializes`

```
 *
 * Re-initializes a CURL handle to the default values. This puts back the
 * handle to the same state as it was in when it was just created.
```

[↑ Back to docs](easy_h_docs.md)

### `int`

```
  size_t len;
  unsigned int flags; /* bit 0 is defined, the rest are reserved and should be
                         left zeroes */
```

[↑ Back to docs](easy_h_docs.md)

### `intended`

```
 * will be filled in accordingly and can be relied upon only if the function
 * returns CURLE_OK. This function is intended to get used *AFTER* a perf...
```

[↑ Back to docs](easy_h_docs.md)

### `internal`

```
 *
 * Request internal information from the curl session with this function.
 * The third argument MUST be pointing to the specific type of the used o...
```

[↑ Back to docs](easy_h_docs.md)

### `invokes`

```
 * curl_easy_duphandle() for each new thread to avoid a series of identical
 * curl_easy_setopt() invokes in every thread.
 */
```

[↑ Back to docs](easy_h_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_h_docs.md)


## J

### `just`

```
 * Re-initializes a CURL handle to the default values. This puts back the
 * handle to the same state as it was in when it was just created.
 *
```

[↑ Back to docs](easy_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](easy_h_docs.md)

### `keep`

```
 *
 * It does keep: live connections, the Session ID cache, the DNS cache and the
 * cookies.
```

[↑ Back to docs](easy_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](easy_h_docs.md)

### `left`

```
  unsigned int flags; /* bit 0 is defined, the rest are reserved and should be
                         left zeroes */
};
```

[↑ Back to docs](easy_h_docs.md)

### `len`

```
  void *data;
  size_t len;
  unsigned int flags; /* bit 0 is defined, the rest are reserved and should be
```

[↑ Back to docs](easy_h_docs.md)

### `libcurl`

```
/* Flag bits in the curl_blob struct: */
#define CURL_BLOB_COPY   1 /* tell libcurl to copy the data */
#define CURL_BLOB_NOCOPY 0 /* tell libcurl to ...
```

[↑ Back to docs](easy_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_h_docs.md)

### `like`

```
 * passed in. Duplicating a handle could only be a matter of cloning data and
 * options, internal state info and things like persistent connections c...
```

[↑ Back to docs](easy_h_docs.md)

### `live`

```
 *
 * It does keep: live connections, the Session ID cache, the DNS cache and the
 * cookies.
```

[↑ Back to docs](easy_h_docs.md)


## M

### `MUST`

```
 * Request internal information from the curl session with this function.
 * The third argument MUST be pointing to the specific type of the used opti...
```

[↑ Back to docs](easy_h_docs.md)

### `manpage`

```
 * The third argument MUST be pointing to the specific type of the used option
 * which is documented in each manpage of the option. The data pointed ...
```

[↑ Back to docs](easy_h_docs.md)

### `matter`

```
 * Creates a new curl session handle with the same options set for the handle
 * passed in. Duplicating a handle could only be a matter of cloning dat...
```

[↑ Back to docs](easy_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easy_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easy_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easy_h_docs.md)

### `multithreaded`

```
 * options, internal state info and things like persistent connections cannot
 * be transferred. It is useful in multithreaded applications when you c...
```

[↑ Back to docs](easy_h_docs.md)


## N

### `NAME`

```
/*
 * NAME curl_easy_getinfo()
 *
```

[↑ Back to docs](easy_h_docs.md)

### `NOT`

```
#define CURL_BLOB_COPY   1 /* tell libcurl to copy the data */
#define CURL_BLOB_NOCOPY 0 /* tell libcurl to NOT copy the data */

```

[↑ Back to docs](easy_h_docs.md)

### `new`

```
 *
 * Creates a new curl session handle with the same options set for the handle
 * passed in. Duplicating a handle could only be a matter of cloning ...
```

[↑ Back to docs](easy_h_docs.md)


## O

### `only`

```
 * which is documented in each manpage of the option. The data pointed to
 * will be filled in accordingly and can be relied upon only if the function...
```

[↑ Back to docs](easy_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easy_h_docs.md)

### `option`

```
CURL_EXTERN CURL *curl_easy_init(void);
CURL_EXTERN CURLcode curl_easy_setopt(CURL *curl, CURLoption option, ...);
CURL_EXTERN CURLcode curl_easy_perf...
```

[↑ Back to docs](easy_h_docs.md)

### `options`

```
 *
 * Creates a new curl session handle with the same options set for the handle
 * passed in. Duplicating a handle could only be a matter of cloning ...
```

[↑ Back to docs](easy_h_docs.md)

### `over`

```
 *
 * Sends data over the connected socket. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
```

[↑ Back to docs](easy_h_docs.md)


## P

### `Performs`

```
 *
 * Performs connection upkeep for the given session handle.
 */
```

[↑ Back to docs](easy_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](easy_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easy_h_docs.md)

### `passed`

```
 * Creates a new curl session handle with the same options set for the handle
 * passed in. Duplicating a handle could only be a matter of cloning dat...
```

[↑ Back to docs](easy_h_docs.md)

### `performed`

```
 * will be filled in accordingly and can be relied upon only if the function
 * returns CURLE_OK. This function is intended to get used *AFTER* a perf...
```

[↑ Back to docs](easy_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](easy_h_docs.md)

### `persistent`

```
 * passed in. Duplicating a handle could only be a matter of cloning data and
 * options, internal state info and things like persistent connections c...
```

[↑ Back to docs](easy_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](easy_h_docs.md)

### `pointed`

```
 * The third argument MUST be pointing to the specific type of the used option
 * which is documented in each manpage of the option. The data pointed ...
```

[↑ Back to docs](easy_h_docs.md)

### `pointing`

```
 * Request internal information from the curl session with this function.
 * The third argument MUST be pointing to the specific type of the used opti...
```

[↑ Back to docs](easy_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easy_h_docs.md)

### `puts`

```
 *
 * Re-initializes a CURL handle to the default values. This puts back the
 * handle to the same state as it was in when it was just created.
```

[↑ Back to docs](easy_h_docs.md)


## R

### `Receives`

```
 *
 * Receives data from the connected socket. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
```

[↑ Back to docs](easy_h_docs.md)

### `Request`

```
 *
 * Request internal information from the curl session with this function.
 * The third argument MUST be pointing to the specific type of the used o...
```

[↑ Back to docs](easy_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easy_h_docs.md)

### `relied`

```
 * which is documented in each manpage of the option. The data pointed to
 * will be filled in accordingly and can be relied upon only if the function...
```

[↑ Back to docs](easy_h_docs.md)

### `reserved`

```
  size_t len;
  unsigned int flags; /* bit 0 is defined, the rest are reserved and should be
                         left zeroes */
```

[↑ Back to docs](easy_h_docs.md)

### `rest`

```
  size_t len;
  unsigned int flags; /* bit 0 is defined, the rest are reserved and should be
                         left zeroes */
```

[↑ Back to docs](easy_h_docs.md)

### `results`

```
 * returns CURLE_OK. This function is intended to get used *AFTER* a performed
 * transfer, all results from this function are undefined until the tra...
```

[↑ Back to docs](easy_h_docs.md)

### `returns`

```
 * will be filled in accordingly and can be relied upon only if the function
 * returns CURLE_OK. This function is intended to get used *AFTER* a perf...
```

[↑ Back to docs](easy_h_docs.md)

### `run`

```
 * options, internal state info and things like persistent connections cannot
 * be transferred. It is useful in multithreaded applications when you c...
```

[↑ Back to docs](easy_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](easy_h_docs.md)

### `Sends`

```
 *
 * Sends data over the connected socket. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
```

[↑ Back to docs](easy_h_docs.md)

### `Session`

```
 *
 * It does keep: live connections, the Session ID cache, the DNS cache and the
 * cookies.
```

[↑ Back to docs](easy_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](easy_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](easy_h_docs.md)

### `same`

```
 *
 * Creates a new curl session handle with the same options set for the handle
 * passed in. Duplicating a handle could only be a matter of cloning ...
```

[↑ Back to docs](easy_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easy_h_docs.md)

### `series`

```
 * be transferred. It is useful in multithreaded applications when you can run
 * curl_easy_duphandle() for each new thread to avoid a series of ident...
```

[↑ Back to docs](easy_h_docs.md)

### `session`

```
 *
 * Request internal information from the curl session with this function.
 * The third argument MUST be pointing to the specific type of the used o...
```

[↑ Back to docs](easy_h_docs.md)

### `set`

```
CURL_EXTERN CURL *curl_easy_init(void);
CURL_EXTERN CURLcode curl_easy_setopt(CURL *curl, CURLoption option, ...);
CURL_EXTERN CURLcode curl_easy_perf...
```

[↑ Back to docs](easy_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easy_h_docs.md)

### `size_t`

```
  void *data;
  size_t len;
  unsigned int flags; /* bit 0 is defined, the rest are reserved and should be
```

[↑ Back to docs](easy_h_docs.md)

### `socket`

```
 *
 * Receives data from the connected socket. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
```

[↑ Back to docs](easy_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_h_docs.md)

### `specific`

```
 * Request internal information from the curl session with this function.
 * The third argument MUST be pointing to the specific type of the used opti...
```

[↑ Back to docs](easy_h_docs.md)

### `state`

```
 * passed in. Duplicating a handle could only be a matter of cloning data and
 * options, internal state info and things like persistent connections c...
```

[↑ Back to docs](easy_h_docs.md)

### `struct`

```

/* Flag bits in the curl_blob struct: */
#define CURL_BLOB_COPY   1 /* tell libcurl to copy the data */
```

[↑ Back to docs](easy_h_docs.md)

### `successful`

```
 *
 * Receives data from the connected socket. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
```

[↑ Back to docs](easy_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easy_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_h_docs.md)

### `tell`

```
/* Flag bits in the curl_blob struct: */
#define CURL_BLOB_COPY   1 /* tell libcurl to copy the data */
#define CURL_BLOB_NOCOPY 0 /* tell libcurl to ...
```

[↑ Back to docs](easy_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easy_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_h_docs.md)

### `things`

```
 * passed in. Duplicating a handle could only be a matter of cloning data and
 * options, internal state info and things like persistent connections c...
```

[↑ Back to docs](easy_h_docs.md)

### `third`

```
 * Request internal information from the curl session with this function.
 * The third argument MUST be pointing to the specific type of the used opti...
```

[↑ Back to docs](easy_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easy_h_docs.md)

### `thread`

```
 * options, internal state info and things like persistent connections cannot
 * be transferred. It is useful in multithreaded applications when you c...
```

[↑ Back to docs](easy_h_docs.md)

### `transfer`

```
 * returns CURLE_OK. This function is intended to get used *AFTER* a performed
 * transfer, all results from this function are undefined until the tra...
```

[↑ Back to docs](easy_h_docs.md)

### `transferred`

```
 * options, internal state info and things like persistent connections cannot
 * be transferred. It is useful in multithreaded applications when you c...
```

[↑ Back to docs](easy_h_docs.md)

### `type`

```
 * Request internal information from the curl session with this function.
 * The third argument MUST be pointing to the specific type of the used opti...
```

[↑ Back to docs](easy_h_docs.md)


## U

### `Use`

```
 *
 * Receives data from the connected socket. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
```

[↑ Back to docs](easy_h_docs.md)

### `undefined`

```
 * returns CURLE_OK. This function is intended to get used *AFTER* a performed
 * transfer, all results from this function are undefined until the tra...
```

[↑ Back to docs](easy_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](easy_h_docs.md)

### `unsigned`

```
  size_t len;
  unsigned int flags; /* bit 0 is defined, the rest are reserved and should be
                         left zeroes */
```

[↑ Back to docs](easy_h_docs.md)

### `until`

```
 * returns CURLE_OK. This function is intended to get used *AFTER* a performed
 * transfer, all results from this function are undefined until the tra...
```

[↑ Back to docs](easy_h_docs.md)

### `upkeep`

```
/*
 * NAME curl_easy_upkeep()
 *
```

[↑ Back to docs](easy_h_docs.md)

### `upon`

```
 * which is documented in each manpage of the option. The data pointed to
 * will be filled in accordingly and can be relied upon only if the function...
```

[↑ Back to docs](easy_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easy_h_docs.md)

### `used`

```
 * Request internal information from the curl session with this function.
 * The third argument MUST be pointing to the specific type of the used opti...
```

[↑ Back to docs](easy_h_docs.md)

### `useful`

```
 * options, internal state info and things like persistent connections cannot
 * be transferred. It is useful in multithreaded applications when you c...
```

[↑ Back to docs](easy_h_docs.md)


## V

### `values`

```
 *
 * Re-initializes a CURL handle to the default values. This puts back the
 * handle to the same state as it was in when it was just created.
```

[↑ Back to docs](easy_h_docs.md)

### `void`

```
struct curl_blob {
  void *data;
  size_t len;
```

[↑ Back to docs](easy_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](easy_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](easy_h_docs.md)

### `was`

```
 * Re-initializes a CURL handle to the default values. This puts back the
 * handle to the same state as it was in when it was just created.
 *
```

[↑ Back to docs](easy_h_docs.md)

### `when`

```
 * options, internal state info and things like persistent connections cannot
 * be transferred. It is useful in multithreaded applications when you c...
```

[↑ Back to docs](easy_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](easy_h_docs.md)

### `will`

```
 * which is documented in each manpage of the option. The data pointed to
 * will be filled in accordingly and can be relied upon only if the function...
```

[↑ Back to docs](easy_h_docs.md)

### `with`

```
 *
 * Request internal information from the curl session with this function.
 * The third argument MUST be pointing to the specific type of the used o...
```

[↑ Back to docs](easy_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easy_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easy_h_docs.md)


## Z

### `zeroes`

```
  unsigned int flags; /* bit 0 is defined, the rest are reserved and should be
                         left zeroes */
};
```

[↑ Back to docs](easy_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
