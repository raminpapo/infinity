# Keywords Index: tool_setopt.h

**Source:** `third_party/curl/src/tool_setopt.h`
**Total Keywords:** 136

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `Associate`

```

/* Associate symbolic names with option values */
struct NameValue {
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_setopt_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `bool`

```
                           struct curl_slist *list);
CURLcode tool_setopt(CURL *curl, bool str, struct GlobalConfig *global,
                     stru...
```

[↑ Back to docs](tool_setopt_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `CURL`

```
#ifndef HEADER_CURL_TOOL_SETOPT_H
#define HEADER_CURL_TOOL_SETOPT_H
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `CURL_DISABLE_LIBCURL_OPTION`

```

#ifndef CURL_DISABLE_LIBCURL_OPTION

```

[↑ Back to docs](tool_setopt_h_docs.md)

### `CURLcode`

```

CURLcode tool_setopt_enum(CURL *curl, struct GlobalConfig *config,
                          const char *name, CURLoption tag,
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `CURLoption`

```
CURLcode tool_setopt_enum(CURL *curl, struct GlobalConfig *config,
                          const char *name, CURLoption tag,
                       ...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `calls`

```

/* Intercept setopt calls for --libcurl */

```

[↑ Back to docs](tool_setopt_h_docs.md)

### `char`

```
struct NameValue {
  const char *name;
  long value;
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `config`

```

CURLcode tool_setopt_enum(CURL *curl, struct GlobalConfig *config,
                          const char *name, CURLoption tag,
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `const`

```
struct NameValue {
  const char *name;
  long value;
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `curl_easy_setopt`

```
#define my_setopt(x,y,z) \
  SETOPT_CHECK(curl_easy_setopt(x, y, z), y)

```

[↑ Back to docs](tool_setopt_h_docs.md)

### `curl_mime`

```
                              const char *name, CURLoption tag,
                              curl_mime *mimepost);
CURLcode tool_setopt_slist(CURL *c...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `curl_slist`

```
                           const char *name, CURLoption tag,
                           struct curl_slist *list);
CURLcode tool_setopt(CURL *curl, boo...
```

[↑ Back to docs](tool_setopt_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_TOOL_SETOPT_H
#define HEADER_CURL_TOOL_SETOPT_H
/***************************************************************************
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `directly`

```

/* No --libcurl, so pass options directly to library */

```

[↑ Back to docs](tool_setopt_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_setopt_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `else`

```

#else /* CURL_DISABLE_LIBCURL_OPTION */

```

[↑ Back to docs](tool_setopt_h_docs.md)

### `endif`

```

#endif /* CURL_DISABLE_LIBCURL_OPTION */

```

[↑ Back to docs](tool_setopt_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `extern`

```

extern const struct NameValue setopt_nv_CURLPROXY[];
extern const struct NameValue setopt_nv_CURL_SOCKS_PROXY[];
```

[↑ Back to docs](tool_setopt_h_docs.md)


## F

### `FALSE`

```
#define my_setopt(x,y,z) \
  SETOPT_CHECK(tool_setopt(x, FALSE, global, config, #y, y, z), y)

```

[↑ Back to docs](tool_setopt_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `for`

```

#include "tool_formparse.h"

```

[↑ Back to docs](tool_setopt_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_setopt_h_docs.md)


## G

### `GlobalConfig`

```

CURLcode tool_setopt_enum(CURL *curl, struct GlobalConfig *config,
                          const char *name, CURLoption tag,
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `global`

```
                           struct curl_slist *list);
CURLcode tool_setopt(CURL *curl, bool str, struct GlobalConfig *global,
                     stru...
```

[↑ Back to docs](tool_setopt_h_docs.md)


## H

### `HEADER_CURL_TOOL_SETOPT_H`

```
#ifndef HEADER_CURL_TOOL_SETOPT_H
#define HEADER_CURL_TOOL_SETOPT_H
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_setopt_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `Intercept`

```

/* Intercept setopt calls for --libcurl */

```

[↑ Back to docs](tool_setopt_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_TOOL_SETOPT_H
#define HEADER_CURL_TOOL_SETOPT_H
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_setopt_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_setopt_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `libcurl`

```

/* Intercept setopt calls for --libcurl */

```

[↑ Back to docs](tool_setopt_h_docs.md)

### `library`

```

/* No --libcurl, so pass options directly to library */

```

[↑ Back to docs](tool_setopt_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `list`

```
                              curl_mime *mimepost);
CURLcode tool_setopt_slist(CURL *curl, struct GlobalConfig *config,
                           con...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `long`

```
  const char *name;
  long value;
};
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `lval`

```
                          const char *name, CURLoption tag,
                          const struct NameValue *nv, long lval);
CURLcode tool_setopt_SSL...
```

[↑ Back to docs](tool_setopt_h_docs.md)


## M

### `Macros`

```
/*
 * Macros used in operate()
 */
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `Map`

```

/* Map options to NameValue sets */
#define setopt_nv_CURLOPT_HSTS_CTRL setopt_nv_CURLHSTS
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `mimepost`

```
                             const struct NameValueUnsigned *nv, long lval);
CURLcode tool_setopt_mimepost(CURL *curl, struct GlobalConfig *config,
  ...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `my_setopt`

```

#define my_setopt(x,y,z) \
  SETOPT_CHECK(tool_setopt(x, FALSE, global, config, #y, y, z), y)
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `my_setopt_bitmask`

```

#define my_setopt_bitmask(x,y,z) \
  SETOPT_CHECK(tool_setopt_bitmask(x, global, #y, y, setopt_nv_ ## y, z), y)
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `my_setopt_enum`

```

#define my_setopt_enum(x,y,z) \
  SETOPT_CHECK(tool_setopt_enum(x, global, #y, y, setopt_nv_ ## y, z), y)
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `my_setopt_mimepost`

```

#define my_setopt_mimepost(x,y,z) \
  SETOPT_CHECK(tool_setopt_mimepost(x, global, #y, y, z), y)
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `my_setopt_slist`

```

#define my_setopt_slist(x,y,z) \
  SETOPT_CHECK(tool_setopt_slist(x, global, #y, y, z), y)
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `my_setopt_str`

```

#define my_setopt_str(x,y,z) \
  SETOPT_CHECK(tool_setopt(x, TRUE, global, config, #y, y, z), y)
```

[↑ Back to docs](tool_setopt_h_docs.md)


## N

### `NameValue`

```
/* Associate symbolic names with option values */
struct NameValue {
  const char *name;
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `NameValueUnsigned`

```

struct NameValueUnsigned {
  const char *name;
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `name`

```

/* Associate symbolic names with option values */
struct NameValue {
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `names`

```

/* Associate symbolic names with option values */
struct NameValue {
```

[↑ Back to docs](tool_setopt_h_docs.md)


## O

### `OperationConfig`

```
CURLcode tool_setopt(CURL *curl, bool str, struct GlobalConfig *global,
                     struct OperationConfig *config,
                     cons...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `operate`

```
/*
 * Macros used in operate()
 */
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `option`

```

/* Associate symbolic names with option values */
struct NameValue {
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `options`

```

/* Map options to NameValue sets */
#define setopt_nv_CURLOPT_HSTS_CTRL setopt_nv_CURLHSTS
```

[↑ Back to docs](tool_setopt_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `pass`

```

/* No --libcurl, so pass options directly to library */

```

[↑ Back to docs](tool_setopt_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_setopt_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `res_setopt`

```

#define res_setopt(x,y,z) tool_setopt(x, FALSE, global, config, #y, y, z)

```

[↑ Back to docs](tool_setopt_h_docs.md)

### `res_setopt_str`

```

#define res_setopt_str(x,y,z) tool_setopt(x, TRUE, global, config, #y, y, z)

```

[↑ Back to docs](tool_setopt_h_docs.md)

### `result`

```
#define SETOPT_CHECK(v,opt) do {              \
    result = (v);                             \
  } while(0)
```

[↑ Back to docs](tool_setopt_h_docs.md)


## S

### `SETOPT_CHECK`

```

#define SETOPT_CHECK(v,opt) do {              \
    result = (v);                             \
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `setopt`

```

extern const struct NameValue setopt_nv_CURLPROXY[];
extern const struct NameValue setopt_nv_CURL_SOCKS_PROXY[];
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `setopt_nv_`

```

extern const struct NameValue setopt_nv_CURLPROXY[];
extern const struct NameValue setopt_nv_CURL_SOCKS_PROXY[];
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `sets`

```

/* Map options to NameValue sets */
#define setopt_nv_CURLOPT_HSTS_CTRL setopt_nv_CURLHSTS
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `struct`

```
/* Associate symbolic names with option values */
struct NameValue {
  const char *name;
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `symbolic`

```

/* Associate symbolic names with option values */
struct NameValue {
```

[↑ Back to docs](tool_setopt_h_docs.md)


## T

### `TRUE`

```
#define my_setopt_str(x,y,z) \
  SETOPT_CHECK(tool_setopt(x, TRUE, global, config, #y, y, z), y)

```

[↑ Back to docs](tool_setopt_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `tag`

```
CURLcode tool_setopt_enum(CURL *curl, struct GlobalConfig *config,
                          const char *name, CURLoption tag,
                       ...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `tool_formparse`

```

#include "tool_formparse.h"

```

[↑ Back to docs](tool_setopt_h_docs.md)

### `tool_setopt`

```

CURLcode tool_setopt_enum(CURL *curl, struct GlobalConfig *config,
                          const char *name, CURLoption tag,
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `tool_setopt_bitmask`

```
                           const struct NameValue *nv, long lval);
CURLcode tool_setopt_bitmask(CURL *curl, struct GlobalConfig *config,
             ...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `tool_setopt_enum`

```

CURLcode tool_setopt_enum(CURL *curl, struct GlobalConfig *config,
                          const char *name, CURLoption tag,
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `tool_setopt_flags`

```
                                long lval);
CURLcode tool_setopt_flags(CURL *curl, struct GlobalConfig *config,
                           const char ...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `tool_setopt_mimepost`

```
                             const struct NameValueUnsigned *nv, long lval);
CURLcode tool_setopt_mimepost(CURL *curl, struct GlobalConfig *config,
  ...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `tool_setopt_slist`

```
                              curl_mime *mimepost);
CURLcode tool_setopt_slist(CURL *curl, struct GlobalConfig *config,
                           con...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_setopt_h_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `unsigned`

```
  const char *name;
  unsigned long value;
};
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `used`

```
/*
 * Macros used in operate()
 */
```

[↑ Back to docs](tool_setopt_h_docs.md)


## V

### `value`

```

/* Associate symbolic names with option values */
struct NameValue {
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `values`

```

/* Associate symbolic names with option values */
struct NameValue {
```

[↑ Back to docs](tool_setopt_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `while`

```
    result = (v);                             \
  } while(0)

```

[↑ Back to docs](tool_setopt_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `with`

```

/* Associate symbolic names with option values */
struct NameValue {
```

[↑ Back to docs](tool_setopt_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_setopt_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_setopt_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
