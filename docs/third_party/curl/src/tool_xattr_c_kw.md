# Keywords Index: tool_xattr.c

**Source:** `third_party/curl/src/tool_xattr.c`
**Total Keywords:** 168

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `abort`

```
  { "user.mime_type",        CURLINFO_CONTENT_TYPE },
  { NULL,                    CURLINFO_NONE } /* last element, abort here */
};
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `all`

```

  /* loop through all xattr-curlinfo pairs and abort on a set error */
  while(!err && mappings[i].attr) {
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `alongside`

```
}
/* store metadata from the curl request alongside the downloaded
 * file using extended attributes
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `attr`

```
#include "tool_setup.h"
#include "tool_xattr.h"

```

[↑ Back to docs](tool_xattr_c_docs.md)

### `attribute`

```

/* mapping table of curl metadata to extended attribute names */
static const struct xattr_mapping {
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `attributes`

```
/* store metadata from the curl request alongside the downloaded
 * file using extended attributes
 */
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_xattr_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_xattr_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `CURL`

```
  const char *attr; /* name of the xattr */
  CURLINFO info;
} mappings[] = {
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `CURLINFO`

```
  const char *attr; /* name of the xattr */
  CURLINFO info;
} mappings[] = {
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `CURLINFO_CONTENT_TYPE`

```
  { "user.xdg.referrer.url", CURLINFO_REFERER },
  { "user.mime_type",        CURLINFO_CONTENT_TYPE },
  { NULL,                    CURLINFO_NONE } /*...
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `CURLINFO_NONE`

```
  { "user.mime_type",        CURLINFO_CONTENT_TYPE },
  { NULL,                    CURLINFO_NONE } /* last element, abort here */
};
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `CURLINFO_REFERER`

```
   */
  { "user.xdg.referrer.url", CURLINFO_REFERER },
  { "user.mime_type",        CURLINFO_CONTENT_TYPE },
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `CURLU`

```
{
  CURLU *u;
  CURLUcode uc;
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `CURLUPART_PASSWORD`

```

    uc = curl_url_set(u, CURLUPART_PASSWORD, NULL, 0);
    if(uc)
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `CURLUPART_URL`

```
  if(u) {
    uc = curl_url_set(u, CURLUPART_URL, url, CURLU_GUESS_SCHEME);
    if(uc)
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `CURLUPART_USER`

```

    uc = curl_url_set(u, CURLUPART_USER, NULL, 0);
    if(uc)
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `CURLU_GUESS_SCHEME`

```
  if(u) {
    uc = curl_url_set(u, CURLUPART_URL, url, CURLU_GUESS_SCHEME);
    if(uc)
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `CURLUcode`

```
  CURLU *u;
  CURLUcode uc;
  char *nurl;
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `CURL_FAKE_XATTR`

```
#ifdef DEBUGBUILD
    if(getenv("CURL_FAKE_XATTR")) {
      printf("%s => %s\n", attr, value);
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `CURLcode`

```
    char *value = NULL;
    CURLcode result = curl_easy_getinfo(curl, mappings[i].info, &value);
    if(!result && value)
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `CommonExtendedAttributes`

```
  /* mappings proposed by
   * https://freedesktop.org/wiki/CommonExtendedAttributes/
   */
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `char`

```
static const struct xattr_mapping {
  const char *attr; /* name of the xattr */
  CURLINFO info;
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `const`

```
/* mapping table of curl metadata to extended attribute names */
static const struct xattr_mapping {
  const char *attr; /* name of the xattr */
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `curl_easy_getinfo`

```
    char *value = NULL;
    CURLcode result = curl_easy_getinfo(curl, mappings[i].info, &value);
    if(!result && value)
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `curl_free`

```
    err = xattr(fd, "user.xdg.origin.url", nurl);
    curl_free(nurl);
  }
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `curl_url`

```
  char *nurl;
  u = curl_url();
  if(u) {
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `curl_url_cleanup`

```

    curl_url_cleanup(u);

```

[↑ Back to docs](tool_xattr_c_docs.md)

### `curl_url_get`

```

    uc = curl_url_get(u, CURLUPART_URL, &nurl, 0);
    if(uc)
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `curl_url_set`

```
  if(u) {
    uc = curl_url_set(u, CURLUPART_URL, url, CURLU_GUESS_SCHEME);
    if(uc)
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `curlinfo`

```

  /* loop through all xattr-curlinfo pairs and abort on a set error */
  while(!err && mappings[i].attr) {
```

[↑ Back to docs](tool_xattr_c_docs.md)


## D

### `DEBUGBUILD`

```
  if(value) {
#ifdef DEBUGBUILD
    if(getenv("CURL_FAKE_XATTR")) {
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `defined`

```
    err = fsetxattr(fd, attr, value, strlen(value), 0, 0);
#elif defined(HAVE_FSETXATTR_5)
    err = fsetxattr(fd, attr, value, strlen(value), 0);
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `downloaded`

```
}
/* store metadata from the curl request alongside the downloaded
 * file using extended attributes
```

[↑ Back to docs](tool_xattr_c_docs.md)


## E

### `EXTATTR_NAMESPACE_USER`

```
    {
      ssize_t rc = extattr_set_fd(fd, EXTATTR_NAMESPACE_USER,
                                  attr, value, strlen(value));
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `element`

```
  { "user.mime_type",        CURLINFO_CONTENT_TYPE },
  { NULL,                    CURLINFO_NONE } /* last element, abort here */
};
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `elif`

```
    err = fsetxattr(fd, attr, value, strlen(value), 0, 0);
#elif defined(HAVE_FSETXATTR_5)
    err = fsetxattr(fd, attr, value, strlen(value), 0);
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `else`

```
char *stripcredentials(const char *url);
#else
static
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `endif`

```
static
#endif
char *stripcredentials(const char *url)
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `err`

```
   */
  { "user.xdg.referrer.url", CURLINFO_REFERER },
  { "user.mime_type",        CURLINFO_CONTENT_TYPE },
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `error`

```
    if(uc)
      goto error;

```

[↑ Back to docs](tool_xattr_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `extattr_set_fd`

```
    {
      ssize_t rc = extattr_set_fd(fd, EXTATTR_NAMESPACE_USER,
                                  attr, value, strlen(value));
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `extended`

```

/* mapping table of curl metadata to extended attribute names */
static const struct xattr_mapping {
```

[↑ Back to docs](tool_xattr_c_docs.md)


## F

### `FreeBSD`

```
    err = fsetxattr(fd, attr, value, strlen(value), 0);
#elif defined(__FreeBSD_version) || defined(__MidnightBSD_version)
    {
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `freed`

```
  /* mappings proposed by
   * https://freedesktop.org/wiki/CommonExtendedAttributes/
   */
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `freedesktop`

```
  /* mappings proposed by
   * https://freedesktop.org/wiki/CommonExtendedAttributes/
   */
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `from`

```
}
/* store metadata from the curl request alongside the downloaded
 * file using extended attributes
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `fsetxattr`

```
#ifdef HAVE_FSETXATTR_6
    err = fsetxattr(fd, attr, value, strlen(value), 0, 0);
#elif defined(HAVE_FSETXATTR_5)
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `fwrite_xattr`

```
 */
int fwrite_xattr(CURL *curl, const char *url, int fd)
{
```

[↑ Back to docs](tool_xattr_c_docs.md)


## G

### `getenv`

```
#ifdef DEBUGBUILD
    if(getenv("CURL_FAKE_XATTR")) {
      printf("%s => %s\n", attr, value);
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `goto`

```
    if(uc)
      goto error;

```

[↑ Back to docs](tool_xattr_c_docs.md)


## H

### `HAVE_FSETXATTR_5`

```
    err = fsetxattr(fd, attr, value, strlen(value), 0, 0);
#elif defined(HAVE_FSETXATTR_5)
    err = fsetxattr(fd, attr, value, strlen(value), 0);
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `HAVE_FSETXATTR_6`

```
#endif
#ifdef HAVE_FSETXATTR_6
    err = fsetxattr(fd, attr, value, strlen(value), 0, 0);
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `here`

```
  { "user.mime_type",        CURLINFO_CONTENT_TYPE },
  { NULL,                    CURLINFO_NONE } /* last element, abort here */
};
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_xattr_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `ifdef`

```

#ifdef USE_XATTR

```

[↑ Back to docs](tool_xattr_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"
#include "tool_xattr.h"
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `info`

```
  const char *attr; /* name of the xattr */
  CURLINFO info;
} mappings[] = {
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `int`

```

static int xattr(int fd,
                 const char *attr, /* name of the xattr */
```

[↑ Back to docs](tool_xattr_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_xattr_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_xattr_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `last`

```
  { "user.mime_type",        CURLINFO_CONTENT_TYPE },
  { NULL,                    CURLINFO_NONE } /* last element, abort here */
};
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `length`

```
                                  attr, value, strlen(value));
      /* FreeBSD's extattr_set_fd returns the length of the extended
         attribute...
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `loop`

```

  /* loop through all xattr-curlinfo pairs and abort on a set error */
  while(!err && mappings[i].attr) {
```

[↑ Back to docs](tool_xattr_c_docs.md)


## M

### `mapping`

```

/* mapping table of curl metadata to extended attribute names */
static const struct xattr_mapping {
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `mappings`

```
  CURLINFO info;
} mappings[] = {
  /* mappings proposed by
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_xattr_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `metadata`

```

/* mapping table of curl metadata to extended attribute names */
static const struct xattr_mapping {
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `mime_type`

```
  { "user.xdg.referrer.url", CURLINFO_REFERER },
  { "user.mime_type",        CURLINFO_CONTENT_TYPE },
  { NULL,                    CURLINFO_NONE } /*...
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_xattr_c_docs.md)


## N

### `NULL`

```
  { "user.mime_type",        CURLINFO_CONTENT_TYPE },
  { NULL,                    CURLINFO_NONE } /* last element, abort here */
};
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `name`

```

/* mapping table of curl metadata to extended attribute names */
static const struct xattr_mapping {
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `names`

```

/* mapping table of curl metadata to extended attribute names */
static const struct xattr_mapping {
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `needs`

```

/* returns a new URL that needs to be freed */
/* @unittest: 1621 */
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `new`

```

/* returns a new URL that needs to be freed */
/* @unittest: 1621 */
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `nurl`

```
  CURLUcode uc;
  char *nurl;
  u = curl_url();
```

[↑ Back to docs](tool_xattr_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `org`

```
  /* mappings proposed by
   * https://freedesktop.org/wiki/CommonExtendedAttributes/
   */
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `origin`

```
      return 1;
    err = xattr(fd, "user.xdg.origin.url", nurl);
    curl_free(nurl);
```

[↑ Back to docs](tool_xattr_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `pairs`

```

  /* loop through all xattr-curlinfo pairs and abort on a set error */
  while(!err && mappings[i].attr) {
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `printf`

```
    if(getenv("CURL_FAKE_XATTR")) {
      printf("%s => %s\n", attr, value);
      return 0;
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `proposed`

```
} mappings[] = {
  /* mappings proposed by
   * https://freedesktop.org/wiki/CommonExtendedAttributes/
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_xattr_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `referrer`

```
   */
  { "user.xdg.referrer.url", CURLINFO_REFERER },
  { "user.mime_type",        CURLINFO_CONTENT_TYPE },
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `request`

```
}
/* store metadata from the curl request alongside the downloaded
 * file using extended attributes
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `result`

```
    char *value = NULL;
    CURLcode result = curl_easy_getinfo(curl, mappings[i].info, &value);
    if(!result && value)
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `return`

```

/* returns a new URL that needs to be freed */
/* @unittest: 1621 */
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `returns`

```

/* returns a new URL that needs to be freed */
/* @unittest: 1621 */
```

[↑ Back to docs](tool_xattr_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `set`

```
 ***************************************************************************/
#include "tool_setup.h"
#include "tool_xattr.h"
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `ssize_t`

```
    {
      ssize_t rc = extattr_set_fd(fd, EXTATTR_NAMESPACE_USER,
                                  attr, value, strlen(value));
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `static`

```
/* mapping table of curl metadata to extended attribute names */
static const struct xattr_mapping {
  const char *attr; /* name of the xattr */
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `store`

```
}
/* store metadata from the curl request alongside the downloaded
 * file using extended attributes
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `stripcredentials`

```
#ifdef UNITTESTS
char *stripcredentials(const char *url);
#else
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `strlen`

```
#ifdef HAVE_FSETXATTR_6
    err = fsetxattr(fd, attr, value, strlen(value), 0, 0);
#elif defined(HAVE_FSETXATTR_5)
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `struct`

```
/* mapping table of curl metadata to extended attribute names */
static const struct xattr_mapping {
  const char *attr; /* name of the xattr */
```

[↑ Back to docs](tool_xattr_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `table`

```

/* mapping table of curl metadata to extended attribute names */
static const struct xattr_mapping {
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `that`

```

/* returns a new URL that needs to be freed */
/* @unittest: 1621 */
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `through`

```

  /* loop through all xattr-curlinfo pairs and abort on a set error */
  while(!err && mappings[i].attr) {
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"
#include "tool_xattr.h"
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `tool_xattr`

```
#include "tool_setup.h"
#include "tool_xattr.h"

```

[↑ Back to docs](tool_xattr_c_docs.md)


## U

### `UNITTESTS`

```
/* @unittest: 1621 */
#ifdef UNITTESTS
char *stripcredentials(const char *url);
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `URL`

```
  const char *attr; /* name of the xattr */
  CURLINFO info;
} mappings[] = {
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `USE_XATTR`

```

#ifdef USE_XATTR

```

[↑ Back to docs](tool_xattr_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `unittest`

```
/* returns a new URL that needs to be freed */
/* @unittest: 1621 */
#ifdef UNITTESTS
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `user`

```
   */
  { "user.xdg.referrer.url", CURLINFO_REFERER },
  { "user.mime_type",        CURLINFO_CONTENT_TYPE },
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `using`

```
/* store metadata from the curl request alongside the downloaded
 * file using extended attributes
 */
```

[↑ Back to docs](tool_xattr_c_docs.md)


## V

### `value`

```
                 const char *attr, /* name of the xattr */
                 const char *value)
{
```

[↑ Back to docs](tool_xattr_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `while`

```
  /* loop through all xattr-curlinfo pairs and abort on a set error */
  while(!err && mappings[i].attr) {
    char *value = NULL;
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `wiki`

```
  /* mappings proposed by
   * https://freedesktop.org/wiki/CommonExtendedAttributes/
   */
```

[↑ Back to docs](tool_xattr_c_docs.md)


## X

### `xattr`

```
#include "tool_setup.h"
#include "tool_xattr.h"

```

[↑ Back to docs](tool_xattr_c_docs.md)

### `xattr_mapping`

```
/* mapping table of curl metadata to extended attribute names */
static const struct xattr_mapping {
  const char *attr; /* name of the xattr */
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `xdg`

```
   */
  { "user.xdg.referrer.url", CURLINFO_REFERER },
  { "user.mime_type",        CURLINFO_CONTENT_TYPE },
```

[↑ Back to docs](tool_xattr_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_xattr_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_xattr_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
