# Keywords Index: hsts.h

**Source:** `third_party/curl/lib/hsts.h`
**Total Keywords:** 119

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hsts_h_docs.md)

### `able`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hsts_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hsts_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hsts_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hsts_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hsts_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hsts_h_docs.md)

### `bool`

```
  const char *host;
  bool includeSubDomains;
  curl_off_t expires; /* the timestamp of this entry's expiry */
```

[↑ Back to docs](hsts_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hsts_h_docs.md)

### `CURLE_OK`

```
#define Curl_hsts_cleanup(x)
#define Curl_hsts_loadcb(x,y) CURLE_OK
#define Curl_hsts_save(x,y,z)
```

[↑ Back to docs](hsts_h_docs.md)

### `CURL_DISABLE_HSTS`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_HSTS)
#include <curl/curl.h>
```

[↑ Back to docs](hsts_h_docs.md)

### `CURL_DISABLE_HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_HSTS)
#include <curl/curl.h>
```

[↑ Back to docs](hsts_h_docs.md)

### `CURLcode`

```
void Curl_hsts_cleanup(struct hsts **hp);
CURLcode Curl_hsts_parse(struct hsts *h, const char *hostname,
                         const char *sts);
```

[↑ Back to docs](hsts_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hsts_h_docs.md)

### `Curl_easy`

```
                           bool subdomain);
CURLcode Curl_hsts_save(struct Curl_easy *data, struct hsts *h,
                        const char *file);
```

[↑ Back to docs](hsts_h_docs.md)

### `Curl_hsts`

```

struct hsts *Curl_hsts_init(void);
void Curl_hsts_cleanup(struct hsts **hp);
```

[↑ Back to docs](hsts_h_docs.md)

### `Curl_hsts_cleanup`

```
struct hsts *Curl_hsts_init(void);
void Curl_hsts_cleanup(struct hsts **hp);
CURLcode Curl_hsts_parse(struct hsts *h, const char *hostname,
```

[↑ Back to docs](hsts_h_docs.md)

### `Curl_hsts_init`

```

struct hsts *Curl_hsts_init(void);
void Curl_hsts_cleanup(struct hsts **hp);
```

[↑ Back to docs](hsts_h_docs.md)

### `Curl_hsts_loadcb`

```
                            struct hsts *h, const char *file);
CURLcode Curl_hsts_loadcb(struct Curl_easy *data,
                          struct hsts...
```

[↑ Back to docs](hsts_h_docs.md)

### `Curl_hsts_loadfile`

```
                        const char *file);
CURLcode Curl_hsts_loadfile(struct Curl_easy *data,
                            struct hsts *h, const char ...
```

[↑ Back to docs](hsts_h_docs.md)

### `Curl_hsts_loadfiles`

```
                          struct hsts *h);
void Curl_hsts_loadfiles(struct Curl_easy *data);
#else
```

[↑ Back to docs](hsts_h_docs.md)

### `Curl_hsts_parse`

```
void Curl_hsts_cleanup(struct hsts **hp);
CURLcode Curl_hsts_parse(struct hsts *h, const char *hostname,
                         const char *sts);
```

[↑ Back to docs](hsts_h_docs.md)

### `Curl_hsts_save`

```
                           bool subdomain);
CURLcode Curl_hsts_save(struct Curl_easy *data, struct hsts *h,
                        const char *file);
```

[↑ Back to docs](hsts_h_docs.md)

### `Curl_llist`

```
struct stsentry {
  struct Curl_llist_element node;
  const char *host;
```

[↑ Back to docs](hsts_h_docs.md)

### `Curl_llist_element`

```
struct stsentry {
  struct Curl_llist_element node;
  const char *host;
```

[↑ Back to docs](hsts_h_docs.md)

### `cache`

```

/* The HSTS cache. Needs to be able to tailmatch hostnames. */
struct hsts {
```

[↑ Back to docs](hsts_h_docs.md)

### `char`

```
  struct Curl_llist_element node;
  const char *host;
  bool includeSubDomains;
```

[↑ Back to docs](hsts_h_docs.md)

### `const`

```
  struct Curl_llist_element node;
  const char *host;
  bool includeSubDomains;
```

[↑ Back to docs](hsts_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hsts_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hsts_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hsts_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hsts_h_docs.md)

### `curl_off_t`

```
  bool includeSubDomains;
  curl_off_t expires; /* the timestamp of this entry's expiry */
};
```

[↑ Back to docs](hsts_h_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](hsts_h_docs.md)


## D

### `DEBUGBUILD`

```

#if defined(DEBUGBUILD) || defined(UNITTESTS)
extern time_t deltatime;
```

[↑ Back to docs](hsts_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hsts_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hsts_h_docs.md)

### `data`

```
                           bool subdomain);
CURLcode Curl_hsts_save(struct Curl_easy *data, struct hsts *h,
                        const char *file);
```

[↑ Back to docs](hsts_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_HSTS_H
#define HEADER_CURL_HSTS_H
/***************************************************************************
```

[↑ Back to docs](hsts_h_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_HSTS)
#include <curl/curl.h>
```

[↑ Back to docs](hsts_h_docs.md)

### `deltatime`

```
#if defined(DEBUGBUILD) || defined(UNITTESTS)
extern time_t deltatime;
#endif
```

[↑ Back to docs](hsts_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hsts_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hsts_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hsts_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hsts_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hsts_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hsts_h_docs.md)

### `else`

```
void Curl_hsts_loadfiles(struct Curl_easy *data);
#else
#define Curl_hsts_cleanup(x)
```

[↑ Back to docs](hsts_h_docs.md)

### `endif`

```
extern time_t deltatime;
#endif

```

[↑ Back to docs](hsts_h_docs.md)

### `entry`

```

struct stsentry {
  struct Curl_llist_element node;
```

[↑ Back to docs](hsts_h_docs.md)

### `expires`

```
  bool includeSubDomains;
  curl_off_t expires; /* the timestamp of this entry's expiry */
};
```

[↑ Back to docs](hsts_h_docs.md)

### `expiry`

```
  bool includeSubDomains;
  curl_off_t expires; /* the timestamp of this entry's expiry */
};
```

[↑ Back to docs](hsts_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hsts_h_docs.md)

### `extern`

```
#if defined(DEBUGBUILD) || defined(UNITTESTS)
extern time_t deltatime;
#endif
```

[↑ Back to docs](hsts_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hsts_h_docs.md)

### `filename`

```
  struct Curl_llist list;
  char *filename;
  unsigned int flags;
```

[↑ Back to docs](hsts_h_docs.md)

### `flags`

```
  char *filename;
  unsigned int flags;
};
```

[↑ Back to docs](hsts_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](hsts_h_docs.md)


## H

### `HEADER_CURL_HSTS_H`

```
#ifndef HEADER_CURL_HSTS_H
#define HEADER_CURL_HSTS_H
```

[↑ Back to docs](hsts_h_docs.md)

### `HSTS`

```
#ifndef HEADER_CURL_HSTS_H
#define HEADER_CURL_HSTS_H
```

[↑ Back to docs](hsts_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hsts_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hsts_h_docs.md)

### `host`

```
  struct Curl_llist_element node;
  const char *host;
  bool includeSubDomains;
```

[↑ Back to docs](hsts_h_docs.md)

### `hostname`

```

/* The HSTS cache. Needs to be able to tailmatch hostnames. */
struct hsts {
```

[↑ Back to docs](hsts_h_docs.md)

### `hostnames`

```

/* The HSTS cache. Needs to be able to tailmatch hostnames. */
struct hsts {
```

[↑ Back to docs](hsts_h_docs.md)

### `hsts`

```
/* The HSTS cache. Needs to be able to tailmatch hostnames. */
struct hsts {
  struct Curl_llist list;
```

[↑ Back to docs](hsts_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hsts_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hsts_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hsts_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_HSTS_H
#define HEADER_CURL_HSTS_H
```

[↑ Back to docs](hsts_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hsts_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](hsts_h_docs.md)

### `int`

```
  char *filename;
  unsigned int flags;
};
```

[↑ Back to docs](hsts_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hsts_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hsts_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hsts_h_docs.md)

### `list`

```
#include <curl/curl.h>
#include "llist.h"

```

[↑ Back to docs](hsts_h_docs.md)

### `llist`

```
#include <curl/curl.h>
#include "llist.h"

```

[↑ Back to docs](hsts_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hsts_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hsts_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hsts_h_docs.md)


## N

### `Needs`

```

/* The HSTS cache. Needs to be able to tailmatch hostnames. */
struct hsts {
```

[↑ Back to docs](hsts_h_docs.md)

### `node`

```
struct stsentry {
  struct Curl_llist_element node;
  const char *host;
```

[↑ Back to docs](hsts_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hsts_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](hsts_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hsts_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hsts_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hsts_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hsts_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hsts_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hsts_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hsts_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hsts_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hsts_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hsts_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hsts_h_docs.md)

### `struct`

```

struct stsentry {
  struct Curl_llist_element node;
```

[↑ Back to docs](hsts_h_docs.md)

### `sts`

```

struct stsentry {
  struct Curl_llist_element node;
```

[↑ Back to docs](hsts_h_docs.md)

### `stsentry`

```

struct stsentry {
  struct Curl_llist_element node;
```

[↑ Back to docs](hsts_h_docs.md)

### `subdomain`

```
struct stsentry *Curl_hsts(struct hsts *h, const char *hostname,
                           bool subdomain);
CURLcode Curl_hsts_save(struct Curl_easy ...
```

[↑ Back to docs](hsts_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hsts_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hsts_h_docs.md)

### `tailmatch`

```

/* The HSTS cache. Needs to be able to tailmatch hostnames. */
struct hsts {
```

[↑ Back to docs](hsts_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hsts_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hsts_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hsts_h_docs.md)

### `time_t`

```
#if defined(DEBUGBUILD) || defined(UNITTESTS)
extern time_t deltatime;
#endif
```

[↑ Back to docs](hsts_h_docs.md)

### `timestamp`

```
  bool includeSubDomains;
  curl_off_t expires; /* the timestamp of this entry's expiry */
};
```

[↑ Back to docs](hsts_h_docs.md)


## U

### `UNITTESTS`

```

#if defined(DEBUGBUILD) || defined(UNITTESTS)
extern time_t deltatime;
```

[↑ Back to docs](hsts_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](hsts_h_docs.md)

### `unsigned`

```
  char *filename;
  unsigned int flags;
};
```

[↑ Back to docs](hsts_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hsts_h_docs.md)


## V

### `void`

```

struct hsts *Curl_hsts_init(void);
void Curl_hsts_cleanup(struct hsts **hp);
```

[↑ Back to docs](hsts_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hsts_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hsts_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hsts_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hsts_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hsts_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hsts_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
