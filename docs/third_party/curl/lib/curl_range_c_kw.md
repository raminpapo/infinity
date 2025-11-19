# Keywords Index: curl_range.c

**Source:** `third_party/curl/lib/curl_range.c`
**Total Keywords:** 127

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_range_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_range_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_range_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_range_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_range_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_range_c_docs.md)

### `byte`

```
      data->state.resume_from = -to;
      DEBUGF(infof(data, "RANGE the last %" CURL_FORMAT_CURL_OFF_T " bytes",
                   to));
```

[↑ Back to docs](curl_range_c_docs.md)

### `bytes`

```
      data->state.resume_from = -to;
      DEBUGF(infof(data, "RANGE the last %" CURL_FORMAT_CURL_OFF_T " bytes",
                   to));
```

[↑ Back to docs](curl_range_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_range_c_docs.md)

### `CURLE_OK`

```
    data->req.maxdownload = -1;
  return CURLE_OK;
}
```

[↑ Back to docs](curl_range_c_docs.md)

### `CURLE_RANGE_ERROR`

```
    if(from_t == CURL_OFFT_FLOW)
      return CURLE_RANGE_ERROR;
    while(*ptr && (ISBLANK(*ptr) || (*ptr == '-')))
```

[↑ Back to docs](curl_range_c_docs.md)

### `CURL_DISABLE_FILE`

```
/* Only include this function if one or more of FTP, FILE are enabled. */
#if !defined(CURL_DISABLE_FTP) || !defined(CURL_DISABLE_FILE)

```

[↑ Back to docs](curl_range_c_docs.md)

### `CURL_DISABLE_FTP`

```
/* Only include this function if one or more of FTP, FILE are enabled. */
#if !defined(CURL_DISABLE_FTP) || !defined(CURL_DISABLE_FILE)

```

[↑ Back to docs](curl_range_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
      data->state.resume_from = from;
      DEBUGF(infof(data, "RANGE %" CURL_FORMAT_CURL_OFF_T " to end of file",
                   from));
```

[↑ Back to docs](curl_range_c_docs.md)

### `CURL_OFFT_FLOW`

```
    from_t = curlx_strtoofft(data->state.range, &ptr, 10, &from);
    if(from_t == CURL_OFFT_FLOW)
      return CURLE_RANGE_ERROR;
```

[↑ Back to docs](curl_range_c_docs.md)

### `CURL_OFFT_INVAL`

```
      return CURLE_RANGE_ERROR;
    if((to_t == CURL_OFFT_INVAL) && !from_t) {
      /* X - */
```

[↑ Back to docs](curl_range_c_docs.md)

### `CURL_OFF_T_MAX`

```
      totalsize = to - from;
      if(totalsize == CURL_OFF_T_MAX)
        return CURLE_RANGE_ERROR;
```

[↑ Back to docs](curl_range_c_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_range(struct Curl_easy *data)
{
```

[↑ Back to docs](curl_range_c_docs.md)

### `CURLofft`

```
  if(data->state.use_range && data->state.range) {
    CURLofft from_t;
    CURLofft to_t;
```

[↑ Back to docs](curl_range_c_docs.md)

### `Check`

```
 /*
  Check if this is a range download, and if so, set the internal variables
  properly.
```

[↑ Back to docs](curl_range_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_range_c_docs.md)

### `Curl_easy`

```
 */
CURLcode Curl_range(struct Curl_easy *data)
{
```

[↑ Back to docs](curl_range_c_docs.md)

### `Curl_range`

```
 */
CURLcode Curl_range(struct Curl_easy *data)
{
```

[↑ Back to docs](curl_range_c_docs.md)

### `char`

```
  curl_off_t from, to;
  char *ptr;
  char *ptr2;
```

[↑ Back to docs](curl_range_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_range_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_range_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_range_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_range_c_docs.md)

### `curl_off_t`

```
{
  curl_off_t from, to;
  char *ptr;
```

[↑ Back to docs](curl_range_c_docs.md)

### `curl_range`

```
#include <curl/curl.h>
#include "curl_range.h"
#include "sendf.h"
```

[↑ Back to docs](curl_range_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"
#include <curl/curl.h>
```

[↑ Back to docs](curl_range_c_docs.md)

### `curlx_strtoofft`

```
    CURLofft to_t;
    from_t = curlx_strtoofft(data->state.range, &ptr, 10, &from);
    if(from_t == CURL_OFFT_FLOW)
```

[↑ Back to docs](curl_range_c_docs.md)


## D

### `DEBUGF`

```
      data->state.resume_from = from;
      DEBUGF(infof(data, "RANGE %" CURL_FORMAT_CURL_OFF_T " to end of file",
                   from));
```

[↑ Back to docs](curl_range_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_range_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_range_c_docs.md)

### `data`

```
 */
CURLcode Curl_range(struct Curl_easy *data)
{
```

[↑ Back to docs](curl_range_c_docs.md)

### `defined`

```
/* Only include this function if one or more of FTP, FILE are enabled. */
#if !defined(CURL_DISABLE_FTP) || !defined(CURL_DISABLE_FILE)

```

[↑ Back to docs](curl_range_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_range_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_range_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_range_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_range_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_range_c_docs.md)

### `download`

```
 /*
  Check if this is a range download, and if so, set the internal variables
  properly.
```

[↑ Back to docs](curl_range_c_docs.md)


## E

### `Ensure`

```

      /* Ensure the range is sensible - to should follow from. */
      if(from > to)
```

[↑ Back to docs](curl_range_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_range_c_docs.md)

### `else`

```
    }
    else if((from_t == CURL_OFFT_INVAL) && !to_t) {
      /* -Y */
```

[↑ Back to docs](curl_range_c_docs.md)

### `enabled`

```

/* Only include this function if one or more of FTP, FILE are enabled. */
#if !defined(CURL_DISABLE_FTP) || !defined(CURL_DISABLE_FILE)
```

[↑ Back to docs](curl_range_c_docs.md)

### `end`

```
#include "curl_range.h"
#include "sendf.h"
#include "strtoofft.h"
```

[↑ Back to docs](curl_range_c_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](curl_range_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_range_c_docs.md)


## F

### `FILE`

```

/* Only include this function if one or more of FTP, FILE are enabled. */
#if !defined(CURL_DISABLE_FTP) || !defined(CURL_DISABLE_FILE)
```

[↑ Back to docs](curl_range_c_docs.md)

### `FTP`

```

/* Only include this function if one or more of FTP, FILE are enabled. */
#if !defined(CURL_DISABLE_FTP) || !defined(CURL_DISABLE_FILE)
```

[↑ Back to docs](curl_range_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_range_c_docs.md)

### `follow`

```

      /* Ensure the range is sensible - to should follow from. */
      if(from > to)
```

[↑ Back to docs](curl_range_c_docs.md)

### `from`

```
{
  curl_off_t from, to;
  char *ptr;
```

[↑ Back to docs](curl_range_c_docs.md)

### `from_t`

```
  if(data->state.use_range && data->state.range) {
    CURLofft from_t;
    CURLofft to_t;
```

[↑ Back to docs](curl_range_c_docs.md)

### `function`

```

/* Only include this function if one or more of FTP, FILE are enabled. */
#if !defined(CURL_DISABLE_FTP) || !defined(CURL_DISABLE_FILE)
```

[↑ Back to docs](curl_range_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_range_c_docs.md)


## G

### `getting`

```
      DEBUGF(infof(data, "RANGE from %" CURL_FORMAT_CURL_OFF_T
                   " getting %" CURL_FORMAT_CURL_OFF_T " bytes",
                   fro...
```

[↑ Back to docs](curl_range_c_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_range_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_range_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_range_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_range_c_docs.md)


## I

### `ISBLANK`

```
      return CURLE_RANGE_ERROR;
    while(*ptr && (ISBLANK(*ptr) || (*ptr == '-')))
      ptr++;
```

[↑ Back to docs](curl_range_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_range_c_docs.md)

### `if`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_range_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_range_c_docs.md)

### `include`

```

#include "curl_setup.h"
#include <curl/curl.h>
```

[↑ Back to docs](curl_range_c_docs.md)

### `infof`

```
      data->state.resume_from = from;
      DEBUGF(infof(data, "RANGE %" CURL_FORMAT_CURL_OFF_T " to end of file",
                   from));
```

[↑ Back to docs](curl_range_c_docs.md)

### `internal`

```
 /*
  Check if this is a range download, and if so, set the internal variables
  properly.
```

[↑ Back to docs](curl_range_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_range_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_range_c_docs.md)

### `last`

```
      data->state.resume_from = -to;
      DEBUGF(infof(data, "RANGE the last %" CURL_FORMAT_CURL_OFF_T " bytes",
                   to));
```

[↑ Back to docs](curl_range_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_range_c_docs.md)


## M

### `maxdownload`

```
      /* -Y */
      data->req.maxdownload = to;
      data->state.resume_from = -to;
```

[↑ Back to docs](curl_range_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_range_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_range_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_range_c_docs.md)

### `more`

```

/* Only include this function if one or more of FTP, FILE are enabled. */
#if !defined(CURL_DISABLE_FTP) || !defined(CURL_DISABLE_FILE)
```

[↑ Back to docs](curl_range_c_docs.md)


## O

### `Only`

```

/* Only include this function if one or more of FTP, FILE are enabled. */
#if !defined(CURL_DISABLE_FTP) || !defined(CURL_DISABLE_FILE)
```

[↑ Back to docs](curl_range_c_docs.md)

### `one`

```

/* Only include this function if one or more of FTP, FILE are enabled. */
#if !defined(CURL_DISABLE_FTP) || !defined(CURL_DISABLE_FILE)
```

[↑ Back to docs](curl_range_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_range_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_range_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_range_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_range_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_range_c_docs.md)

### `properly`

```
  Check if this is a range download, and if so, set the internal variables
  properly.
 */
```

[↑ Back to docs](curl_range_c_docs.md)

### `ptr`

```
  curl_off_t from, to;
  char *ptr;
  char *ptr2;
```

[↑ Back to docs](curl_range_c_docs.md)

### `ptr2`

```
  char *ptr;
  char *ptr2;

```

[↑ Back to docs](curl_range_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_range_c_docs.md)


## R

### `RANGE`

```
    if(from_t == CURL_OFFT_FLOW)
      return CURLE_RANGE_ERROR;
    while(*ptr && (ISBLANK(*ptr) || (*ptr == '-')))
```

[↑ Back to docs](curl_range_c_docs.md)

### `range`

```
#include <curl/curl.h>
#include "curl_range.h"
#include "sendf.h"
```

[↑ Back to docs](curl_range_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_range_c_docs.md)

### `req`

```
      /* -Y */
      data->req.maxdownload = to;
      data->state.resume_from = -to;
```

[↑ Back to docs](curl_range_c_docs.md)

### `resume_from`

```
      /* X - */
      data->state.resume_from = from;
      DEBUGF(infof(data, "RANGE %" CURL_FORMAT_CURL_OFF_T " to end of file",
```

[↑ Back to docs](curl_range_c_docs.md)

### `return`

```
    if(from_t == CURL_OFFT_FLOW)
      return CURLE_RANGE_ERROR;
    while(*ptr && (ISBLANK(*ptr) || (*ptr == '-')))
```

[↑ Back to docs](curl_range_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_range_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_range_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_range_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_range_c_docs.md)

### `sendf`

```
#include "curl_range.h"
#include "sendf.h"
#include "strtoofft.h"
```

[↑ Back to docs](curl_range_c_docs.md)

### `sensible`

```

      /* Ensure the range is sensible - to should follow from. */
      if(from > to)
```

[↑ Back to docs](curl_range_c_docs.md)

### `set`

```

#include "curl_setup.h"
#include <curl/curl.h>
```

[↑ Back to docs](curl_range_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_range_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_range_c_docs.md)

### `state`

```

  if(data->state.use_range && data->state.range) {
    CURLofft from_t;
```

[↑ Back to docs](curl_range_c_docs.md)

### `strtoofft`

```
#include "sendf.h"
#include "strtoofft.h"

```

[↑ Back to docs](curl_range_c_docs.md)

### `struct`

```
 */
CURLcode Curl_range(struct Curl_easy *data)
{
```

[↑ Back to docs](curl_range_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_range_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_range_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_range_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_range_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_range_c_docs.md)

### `to_t`

```
    CURLofft from_t;
    CURLofft to_t;
    from_t = curlx_strtoofft(data->state.range, &ptr, 10, &from);
```

[↑ Back to docs](curl_range_c_docs.md)

### `totally`

```
    DEBUGF(infof(data, "range-download from %" CURL_FORMAT_CURL_OFF_T
                 " to %" CURL_FORMAT_CURL_OFF_T ", totally %"
                 C...
```

[↑ Back to docs](curl_range_c_docs.md)

### `totalsize`

```
      /* X-Y */
      curl_off_t totalsize;

```

[↑ Back to docs](curl_range_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_range_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_range_c_docs.md)

### `use_range`

```

  if(data->state.use_range && data->state.range) {
    CURLofft from_t;
```

[↑ Back to docs](curl_range_c_docs.md)


## V

### `variables`

```
 /*
  Check if this is a range download, and if so, set the internal variables
  properly.
```

[↑ Back to docs](curl_range_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_range_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_range_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_range_c_docs.md)

### `while`

```
      return CURLE_RANGE_ERROR;
    while(*ptr && (ISBLANK(*ptr) || (*ptr == '-')))
      ptr++;
```

[↑ Back to docs](curl_range_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_range_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_range_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_range_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
