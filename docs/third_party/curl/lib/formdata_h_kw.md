# Keywords Index: formdata.h

**Source:** `third_party/curl/lib/formdata.h`
**Total Keywords:** 117

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](formdata_h_docs.md)

### `actual`

```
  size_t bufferlength;
  char *showfilename; /* The filename to show. If not set, the actual
                         filename will be used */
```

[↑ Back to docs](formdata_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](formdata_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](formdata_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](formdata_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](formdata_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](formdata_h_docs.md)

### `bool`

```
  struct FormInfo *more;
  bool name_alloc;
  bool value_alloc;
```

[↑ Back to docs](formdata_h_docs.md)

### `buffer`

```
  long flags;
  char *buffer;      /* pointer to existing buffer used for file upload */
  size_t bufferlength;
```

[↑ Back to docs](formdata_h_docs.md)

### `bufferlength`

```
  char *buffer;      /* pointer to existing buffer used for file upload */
  size_t bufferlength;
  char *showfilename; /* The filename to show. If no...
```

[↑ Back to docs](formdata_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](formdata_h_docs.md)

### `CURL_DISABLE_FORM_API`

```

#ifndef CURL_DISABLE_FORM_API

```

[↑ Back to docs](formdata_h_docs.md)

### `CURLcode`

```

CURLcode Curl_getformdata(struct Curl_easy *data,
                          curl_mimepart *,
```

[↑ Back to docs](formdata_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](formdata_h_docs.md)

### `Curl_easy`

```

CURLcode Curl_getformdata(struct Curl_easy *data,
                          curl_mimepart *,
```

[↑ Back to docs](formdata_h_docs.md)

### `Curl_getformdata`

```

CURLcode Curl_getformdata(struct Curl_easy *data,
                          curl_mimepart *,
```

[↑ Back to docs](formdata_h_docs.md)

### `callback`

```
                         filename will be used */
  char *userp;        /* pointer for the read callback */
  struct curl_slist *contentheader;
```

[↑ Back to docs](formdata_h_docs.md)

### `char`

```
struct FormInfo {
  char *name;
  size_t namelength;
```

[↑ Back to docs](formdata_h_docs.md)

### `contentheader`

```
  char *userp;        /* pointer for the read callback */
  struct curl_slist *contentheader;
  struct FormInfo *more;
```

[↑ Back to docs](formdata_h_docs.md)

### `contentslength`

```
  char *value;
  curl_off_t contentslength;
  char *contenttype;
```

[↑ Back to docs](formdata_h_docs.md)

### `contenttype`

```
  curl_off_t contentslength;
  char *contenttype;
  long flags;
```

[↑ Back to docs](formdata_h_docs.md)

### `contenttype_alloc`

```
  bool value_alloc;
  bool contenttype_alloc;
  bool showfilename_alloc;
```

[↑ Back to docs](formdata_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](formdata_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](formdata_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](formdata_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](formdata_h_docs.md)

### `curl_httppost`

```
                          curl_mimepart *,
                          struct curl_httppost *post,
                          curl_read_callback fread_fu...
```

[↑ Back to docs](formdata_h_docs.md)

### `curl_mimepart`

```
CURLcode Curl_getformdata(struct Curl_easy *data,
                          curl_mimepart *,
                          struct curl_httppost *post,
```

[↑ Back to docs](formdata_h_docs.md)

### `curl_off_t`

```
  char *value;
  curl_off_t contentslength;
  char *contenttype;
```

[↑ Back to docs](formdata_h_docs.md)

### `curl_read_callback`

```
                          struct curl_httppost *post,
                          curl_read_callback fread_func);
#endif /* CURL_DISABLE_FORM_API */
```

[↑ Back to docs](formdata_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](formdata_h_docs.md)

### `curl_slist`

```
  char *userp;        /* pointer for the read callback */
  struct curl_slist *contentheader;
  struct FormInfo *more;
```

[↑ Back to docs](formdata_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](formdata_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](formdata_h_docs.md)

### `data`

```

CURLcode Curl_getformdata(struct Curl_easy *data,
                          curl_mimepart *,
```

[↑ Back to docs](formdata_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_FORMDATA_H
#define HEADER_CURL_FORMDATA_H
/***************************************************************************
```

[↑ Back to docs](formdata_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](formdata_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](formdata_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](formdata_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](formdata_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](formdata_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](formdata_h_docs.md)

### `endif`

```
                          curl_read_callback fread_func);
#endif /* CURL_DISABLE_FORM_API */

```

[↑ Back to docs](formdata_h_docs.md)

### `existing`

```
  long flags;
  char *buffer;      /* pointer to existing buffer used for file upload */
  size_t bufferlength;
```

[↑ Back to docs](formdata_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](formdata_h_docs.md)


## F

### `FormAdd`

```

/* used by FormAdd for temporary storage */
struct FormInfo {
```

[↑ Back to docs](formdata_h_docs.md)

### `FormInfo`

```
/* used by FormAdd for temporary storage */
struct FormInfo {
  char *name;
```

[↑ Back to docs](formdata_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](formdata_h_docs.md)

### `filename`

```
  size_t bufferlength;
  char *showfilename; /* The filename to show. If not set, the actual
                         filename will be used */
```

[↑ Back to docs](formdata_h_docs.md)

### `flags`

```
  char *contenttype;
  long flags;
  char *buffer;      /* pointer to existing buffer used for file upload */
```

[↑ Back to docs](formdata_h_docs.md)

### `for`

```

/* used by FormAdd for temporary storage */
struct FormInfo {
```

[↑ Back to docs](formdata_h_docs.md)

### `fread_func`

```
                          struct curl_httppost *post,
                          curl_read_callback fread_func);
#endif /* CURL_DISABLE_FORM_API */
```

[↑ Back to docs](formdata_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](formdata_h_docs.md)


## H

### `HEADER_CURL_FORMDATA_H`

```
#ifndef HEADER_CURL_FORMDATA_H
#define HEADER_CURL_FORMDATA_H
```

[↑ Back to docs](formdata_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](formdata_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](formdata_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](formdata_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](formdata_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](formdata_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_FORMDATA_H
#define HEADER_CURL_FORMDATA_H
```

[↑ Back to docs](formdata_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](formdata_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](formdata_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](formdata_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](formdata_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](formdata_h_docs.md)

### `long`

```
  char *contenttype;
  long flags;
  char *buffer;      /* pointer to existing buffer used for file upload */
```

[↑ Back to docs](formdata_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](formdata_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](formdata_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](formdata_h_docs.md)

### `more`

```
  struct curl_slist *contentheader;
  struct FormInfo *more;
  bool name_alloc;
```

[↑ Back to docs](formdata_h_docs.md)


## N

### `name`

```
struct FormInfo {
  char *name;
  size_t namelength;
```

[↑ Back to docs](formdata_h_docs.md)

### `name_alloc`

```
  struct FormInfo *more;
  bool name_alloc;
  bool value_alloc;
```

[↑ Back to docs](formdata_h_docs.md)

### `namelength`

```
  char *name;
  size_t namelength;
  char *value;
```

[↑ Back to docs](formdata_h_docs.md)

### `not`

```
  size_t bufferlength;
  char *showfilename; /* The filename to show. If not set, the actual
                         filename will be used */
```

[↑ Back to docs](formdata_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](formdata_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](formdata_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](formdata_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](formdata_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](formdata_h_docs.md)

### `pointer`

```
  long flags;
  char *buffer;      /* pointer to existing buffer used for file upload */
  size_t bufferlength;
```

[↑ Back to docs](formdata_h_docs.md)

### `post`

```
                          curl_mimepart *,
                          struct curl_httppost *post,
                          curl_read_callback fread_fu...
```

[↑ Back to docs](formdata_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](formdata_h_docs.md)


## R

### `read`

```
                         filename will be used */
  char *userp;        /* pointer for the read callback */
  struct curl_slist *contentheader;
```

[↑ Back to docs](formdata_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](formdata_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](formdata_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](formdata_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](formdata_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](formdata_h_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](formdata_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](formdata_h_docs.md)

### `show`

```
  size_t bufferlength;
  char *showfilename; /* The filename to show. If not set, the actual
                         filename will be used */
```

[↑ Back to docs](formdata_h_docs.md)

### `showfilename`

```
  size_t bufferlength;
  char *showfilename; /* The filename to show. If not set, the actual
                         filename will be used */
```

[↑ Back to docs](formdata_h_docs.md)

### `showfilename_alloc`

```
  bool contenttype_alloc;
  bool showfilename_alloc;
};
```

[↑ Back to docs](formdata_h_docs.md)

### `size_t`

```
  char *name;
  size_t namelength;
  char *value;
```

[↑ Back to docs](formdata_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](formdata_h_docs.md)

### `storage`

```

/* used by FormAdd for temporary storage */
struct FormInfo {
```

[↑ Back to docs](formdata_h_docs.md)

### `struct`

```
/* used by FormAdd for temporary storage */
struct FormInfo {
  char *name;
```

[↑ Back to docs](formdata_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](formdata_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](formdata_h_docs.md)

### `temporary`

```

/* used by FormAdd for temporary storage */
struct FormInfo {
```

[↑ Back to docs](formdata_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](formdata_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](formdata_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](formdata_h_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](formdata_h_docs.md)

### `upload`

```
  long flags;
  char *buffer;      /* pointer to existing buffer used for file upload */
  size_t bufferlength;
```

[↑ Back to docs](formdata_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](formdata_h_docs.md)

### `used`

```

/* used by FormAdd for temporary storage */
struct FormInfo {
```

[↑ Back to docs](formdata_h_docs.md)

### `userp`

```
                         filename will be used */
  char *userp;        /* pointer for the read callback */
  struct curl_slist *contentheader;
```

[↑ Back to docs](formdata_h_docs.md)


## V

### `value`

```
  size_t namelength;
  char *value;
  curl_off_t contentslength;
```

[↑ Back to docs](formdata_h_docs.md)

### `value_alloc`

```
  bool name_alloc;
  bool value_alloc;
  bool contenttype_alloc;
```

[↑ Back to docs](formdata_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](formdata_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](formdata_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](formdata_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](formdata_h_docs.md)

### `will`

```
  char *showfilename; /* The filename to show. If not set, the actual
                         filename will be used */
  char *userp;        /* point...
```

[↑ Back to docs](formdata_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](formdata_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](formdata_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
