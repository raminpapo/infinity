# Keywords Index: altsvc.h

**Source:** `third_party/curl/lib/altsvc.h`
**Total Keywords:** 134

---


## A

### `ALPN_h1`

```
  ALPN_none = 0,
  ALPN_h1 = CURLALTSVC_H1,
  ALPN_h2 = CURLALTSVC_H2,
```

[↑ Back to docs](altsvc_h_docs.md)

### `ALPN_h2`

```
  ALPN_h1 = CURLALTSVC_H1,
  ALPN_h2 = CURLALTSVC_H2,
  ALPN_h3 = CURLALTSVC_H3
```

[↑ Back to docs](altsvc_h_docs.md)

### `ALPN_h3`

```
  ALPN_h2 = CURLALTSVC_H2,
  ALPN_h3 = CURLALTSVC_H3
};
```

[↑ Back to docs](altsvc_h_docs.md)

### `ALPN_none`

```
enum alpnid {
  ALPN_none = 0,
  ALPN_h1 = CURLALTSVC_H1,
```

[↑ Back to docs](altsvc_h_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](altsvc_h_docs.md)

### `alpnid`

```

enum alpnid {
  ALPN_none = 0,
```

[↑ Back to docs](altsvc_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](altsvc_h_docs.md)

### `althost`

```

struct althost {
  char *host;
```

[↑ Back to docs](altsvc_h_docs.md)

### `altsvc`

```

struct altsvc {
  struct althost src;
```

[↑ Back to docs](altsvc_h_docs.md)

### `altsvcinfo`

```

struct altsvcinfo {
  char *filename;
```

[↑ Back to docs](altsvc_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](altsvc_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](altsvc_h_docs.md)

### `asi`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](altsvc_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](altsvc_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](altsvc_h_docs.md)

### `bitmask`

```
  struct Curl_llist list; /* list of entries */
  long flags; /* the publicly set bitmask */
};
```

[↑ Back to docs](altsvc_h_docs.md)

### `bits`

```
                        struct altsvc **dstentry,
                        const int versions); /* CURLALTSVC_H* bits */
#else
```

[↑ Back to docs](altsvc_h_docs.md)

### `bool`

```
  time_t expires;
  bool persist;
  unsigned int prio;
```

[↑ Back to docs](altsvc_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](altsvc_h_docs.md)

### `CURLALTSVC_H`

```
  ALPN_none = 0,
  ALPN_h1 = CURLALTSVC_H1,
  ALPN_h2 = CURLALTSVC_H2,
```

[↑ Back to docs](altsvc_h_docs.md)

### `CURLALTSVC_H1`

```
  ALPN_none = 0,
  ALPN_h1 = CURLALTSVC_H1,
  ALPN_h2 = CURLALTSVC_H2,
```

[↑ Back to docs](altsvc_h_docs.md)

### `CURLALTSVC_H2`

```
  ALPN_h1 = CURLALTSVC_H1,
  ALPN_h2 = CURLALTSVC_H2,
  ALPN_h3 = CURLALTSVC_H3
```

[↑ Back to docs](altsvc_h_docs.md)

### `CURLALTSVC_H3`

```
  ALPN_h2 = CURLALTSVC_H2,
  ALPN_h3 = CURLALTSVC_H3
};
```

[↑ Back to docs](altsvc_h_docs.md)

### `CURL_DISABLE_ALTSVC`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_ALTSVC)
#include <curl/curl.h>
```

[↑ Back to docs](altsvc_h_docs.md)

### `CURL_DISABLE_HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_ALTSVC)
#include <curl/curl.h>
```

[↑ Back to docs](altsvc_h_docs.md)

### `CURLcode`

```
struct altsvcinfo *Curl_altsvc_init(void);
CURLcode Curl_altsvc_load(struct altsvcinfo *asi, const char *file);
CURLcode Curl_altsvc_save(struct Curl_...
```

[↑ Back to docs](altsvc_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](altsvc_h_docs.md)

### `Curl_alpnid2str`

```

const char *Curl_alpnid2str(enum alpnid id);
struct altsvcinfo *Curl_altsvc_init(void);
```

[↑ Back to docs](altsvc_h_docs.md)

### `Curl_altsvc_cleanup`

```
CURLcode Curl_altsvc_ctrl(struct altsvcinfo *asi, const long ctrl);
void Curl_altsvc_cleanup(struct altsvcinfo **altsvc);
CURLcode Curl_altsvc_parse(s...
```

[↑ Back to docs](altsvc_h_docs.md)

### `Curl_altsvc_ctrl`

```
                          struct altsvcinfo *asi, const char *file);
CURLcode Curl_altsvc_ctrl(struct altsvcinfo *asi, const long ctrl);
void Curl_alt...
```

[↑ Back to docs](altsvc_h_docs.md)

### `Curl_altsvc_init`

```
const char *Curl_alpnid2str(enum alpnid id);
struct altsvcinfo *Curl_altsvc_init(void);
CURLcode Curl_altsvc_load(struct altsvcinfo *asi, const char *...
```

[↑ Back to docs](altsvc_h_docs.md)

### `Curl_altsvc_load`

```
struct altsvcinfo *Curl_altsvc_init(void);
CURLcode Curl_altsvc_load(struct altsvcinfo *asi, const char *file);
CURLcode Curl_altsvc_save(struct Curl_...
```

[↑ Back to docs](altsvc_h_docs.md)

### `Curl_altsvc_lookup`

```
                           unsigned short srcport);
bool Curl_altsvc_lookup(struct altsvcinfo *asi,
                        enum alpnid srcalpnid, con...
```

[↑ Back to docs](altsvc_h_docs.md)

### `Curl_altsvc_parse`

```
void Curl_altsvc_cleanup(struct altsvcinfo **altsvc);
CURLcode Curl_altsvc_parse(struct Curl_easy *data,
                           struct altsvcinfo ...
```

[↑ Back to docs](altsvc_h_docs.md)

### `Curl_altsvc_save`

```
CURLcode Curl_altsvc_load(struct altsvcinfo *asi, const char *file);
CURLcode Curl_altsvc_save(struct Curl_easy *data,
                          struc...
```

[↑ Back to docs](altsvc_h_docs.md)

### `Curl_easy`

```
CURLcode Curl_altsvc_load(struct altsvcinfo *asi, const char *file);
CURLcode Curl_altsvc_save(struct Curl_easy *data,
                          struc...
```

[↑ Back to docs](altsvc_h_docs.md)

### `Curl_llist`

```
  unsigned int prio;
  struct Curl_llist_element node;
};
```

[↑ Back to docs](altsvc_h_docs.md)

### `Curl_llist_element`

```
  unsigned int prio;
  struct Curl_llist_element node;
};
```

[↑ Back to docs](altsvc_h_docs.md)

### `char`

```
struct althost {
  char *host;
  unsigned short port;
```

[↑ Back to docs](altsvc_h_docs.md)

### `const`

```

const char *Curl_alpnid2str(enum alpnid id);
struct altsvcinfo *Curl_altsvc_init(void);
```

[↑ Back to docs](altsvc_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](altsvc_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](altsvc_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](altsvc_h_docs.md)

### `ctrl`

```
                          struct altsvcinfo *asi, const char *file);
CURLcode Curl_altsvc_ctrl(struct altsvcinfo *asi, const long ctrl);
void Curl_alt...
```

[↑ Back to docs](altsvc_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](altsvc_h_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](altsvc_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](altsvc_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](altsvc_h_docs.md)

### `data`

```
CURLcode Curl_altsvc_load(struct altsvcinfo *asi, const char *file);
CURLcode Curl_altsvc_save(struct Curl_easy *data,
                          struc...
```

[↑ Back to docs](altsvc_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_ALTSVC_H
#define HEADER_CURL_ALTSVC_H
/***************************************************************************
```

[↑ Back to docs](altsvc_h_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_ALTSVC)
#include <curl/curl.h>
```

[↑ Back to docs](altsvc_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](altsvc_h_docs.md)

### `disabled`

```
#else
/* disabled */
#define Curl_altsvc_save(a,b,c)
```

[↑ Back to docs](altsvc_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](altsvc_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](altsvc_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](altsvc_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](altsvc_h_docs.md)

### `dst`

```
  struct althost src;
  struct althost dst;
  time_t expires;
```

[↑ Back to docs](altsvc_h_docs.md)

### `dstentry`

```
                        int srcport,
                        struct altsvc **dstentry,
                        const int versions); /* CURLALTSVC_H* b...
```

[↑ Back to docs](altsvc_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](altsvc_h_docs.md)

### `else`

```
                        const int versions); /* CURLALTSVC_H* bits */
#else
/* disabled */
```

[↑ Back to docs](altsvc_h_docs.md)

### `endif`

```
#define Curl_altsvc_cleanup(x)
#endif /* !CURL_DISABLE_HTTP && !CURL_DISABLE_ALTSVC */
#endif /* HEADER_CURL_ALTSVC_H */
```

[↑ Back to docs](altsvc_h_docs.md)

### `entries`

```
  char *filename;
  struct Curl_llist list; /* list of entries */
  long flags; /* the publicly set bitmask */
```

[↑ Back to docs](altsvc_h_docs.md)

### `enum`

```

enum alpnid {
  ALPN_none = 0,
```

[↑ Back to docs](altsvc_h_docs.md)

### `expires`

```
  struct althost dst;
  time_t expires;
  bool persist;
```

[↑ Back to docs](altsvc_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](altsvc_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](altsvc_h_docs.md)

### `filename`

```
struct altsvcinfo {
  char *filename;
  struct Curl_llist list; /* list of entries */
```

[↑ Back to docs](altsvc_h_docs.md)

### `flags`

```
  struct Curl_llist list; /* list of entries */
  long flags; /* the publicly set bitmask */
};
```

[↑ Back to docs](altsvc_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](altsvc_h_docs.md)


## H

### `HEADER_CURL_ALTSVC_H`

```
#ifndef HEADER_CURL_ALTSVC_H
#define HEADER_CURL_ALTSVC_H
```

[↑ Back to docs](altsvc_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](altsvc_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](altsvc_h_docs.md)

### `host`

```

struct althost {
  char *host;
```

[↑ Back to docs](altsvc_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](altsvc_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](altsvc_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](altsvc_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_ALTSVC_H
#define HEADER_CURL_ALTSVC_H
```

[↑ Back to docs](altsvc_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](altsvc_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](altsvc_h_docs.md)

### `int`

```
  bool persist;
  unsigned int prio;
  struct Curl_llist_element node;
```

[↑ Back to docs](altsvc_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](altsvc_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](altsvc_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](altsvc_h_docs.md)

### `list`

```
#include <curl/curl.h>
#include "llist.h"

```

[↑ Back to docs](altsvc_h_docs.md)

### `llist`

```
#include <curl/curl.h>
#include "llist.h"

```

[↑ Back to docs](altsvc_h_docs.md)

### `long`

```
  struct Curl_llist list; /* list of entries */
  long flags; /* the publicly set bitmask */
};
```

[↑ Back to docs](altsvc_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](altsvc_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](altsvc_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](altsvc_h_docs.md)


## N

### `node`

```
  unsigned int prio;
  struct Curl_llist_element node;
};
```

[↑ Back to docs](altsvc_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](altsvc_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](altsvc_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](altsvc_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](altsvc_h_docs.md)

### `persist`

```
  time_t expires;
  bool persist;
  unsigned int prio;
```

[↑ Back to docs](altsvc_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](altsvc_h_docs.md)

### `port`

```
  char *host;
  unsigned short port;
  enum alpnid alpnid;
```

[↑ Back to docs](altsvc_h_docs.md)

### `prio`

```
  bool persist;
  unsigned int prio;
  struct Curl_llist_element node;
```

[↑ Back to docs](altsvc_h_docs.md)

### `publicly`

```
  struct Curl_llist list; /* list of entries */
  long flags; /* the publicly set bitmask */
};
```

[↑ Back to docs](altsvc_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](altsvc_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](altsvc_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](altsvc_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](altsvc_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](altsvc_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](altsvc_h_docs.md)

### `set`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](altsvc_h_docs.md)

### `short`

```
  char *host;
  unsigned short port;
  enum alpnid alpnid;
```

[↑ Back to docs](altsvc_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](altsvc_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](altsvc_h_docs.md)

### `src`

```
struct altsvc {
  struct althost src;
  struct althost dst;
```

[↑ Back to docs](altsvc_h_docs.md)

### `srcalpn`

```
                           struct altsvcinfo *altsvc, const char *value,
                           enum alpnid srcalpn, const char *srchost,
        ...
```

[↑ Back to docs](altsvc_h_docs.md)

### `srcalpnid`

```
bool Curl_altsvc_lookup(struct altsvcinfo *asi,
                        enum alpnid srcalpnid, const char *srchost,
                        int srcpor...
```

[↑ Back to docs](altsvc_h_docs.md)

### `srchost`

```
                           struct altsvcinfo *altsvc, const char *value,
                           enum alpnid srcalpn, const char *srchost,
        ...
```

[↑ Back to docs](altsvc_h_docs.md)

### `srcport`

```
                           enum alpnid srcalpn, const char *srchost,
                           unsigned short srcport);
bool Curl_altsvc_lookup(struc...
```

[↑ Back to docs](altsvc_h_docs.md)

### `struct`

```

struct althost {
  char *host;
```

[↑ Back to docs](altsvc_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](altsvc_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](altsvc_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](altsvc_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](altsvc_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](altsvc_h_docs.md)

### `time_t`

```
  struct althost dst;
  time_t expires;
  bool persist;
```

[↑ Back to docs](altsvc_h_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](altsvc_h_docs.md)

### `unsigned`

```
  char *host;
  unsigned short port;
  enum alpnid alpnid;
```

[↑ Back to docs](altsvc_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](altsvc_h_docs.md)


## V

### `value`

```
CURLcode Curl_altsvc_parse(struct Curl_easy *data,
                           struct altsvcinfo *altsvc, const char *value,
                          ...
```

[↑ Back to docs](altsvc_h_docs.md)

### `versions`

```
                        struct altsvc **dstentry,
                        const int versions); /* CURLALTSVC_H* bits */
#else
```

[↑ Back to docs](altsvc_h_docs.md)

### `void`

```
const char *Curl_alpnid2str(enum alpnid id);
struct altsvcinfo *Curl_altsvc_init(void);
CURLcode Curl_altsvc_load(struct altsvcinfo *asi, const char *...
```

[↑ Back to docs](altsvc_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](altsvc_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](altsvc_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](altsvc_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](altsvc_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](altsvc_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](altsvc_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
