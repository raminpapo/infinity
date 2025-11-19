# Keywords Index: dict.c

**Source:** `third_party/curl/lib/dict.c`
**Total Keywords:** 256

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dict_c_docs.md)

### `According`

```

  /* According to RFC2229 section 2.2, these letters need to be escaped with
     \[letter] */
```

[↑ Back to docs](dict_c_docs.md)

### `advance`

```
    if((size_t)bytes_written != write_len) {
      /* if not all was written at once, we must advance the pointer, decrease
         the size left and...
```

[↑ Back to docs](dict_c_docs.md)

### `again`

```
      /* if not all was written at once, we must advance the pointer, decrease
         the size left and try again! */
      write_len -= bytes_writt...
```

[↑ Back to docs](dict_c_docs.md)

### `all`

```
  va_start(ap, fmt);
  s = vaprintf(fmt, ap); /* returns an allocated string */
  va_end(ap);
```

[↑ Back to docs](dict_c_docs.md)

### `allocated`

```
  va_start(ap, fmt);
  s = vaprintf(fmt, ap); /* returns an allocated string */
  va_end(ap);
```

[↑ Back to docs](dict_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dict_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dict_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dict_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](dict_c_docs.md)

### `attach`

```
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,                            /* attach connection */
  PORT_DICT,           ...
```

[↑ Back to docs](dict_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dict_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dict_c_docs.md)

### `before`

```

  /* url-decode path before further evaluation */
  result = Curl_urldecode(data->state.up.path, 0, &path, NULL, REJECT_CTRL);
```

[↑ Back to docs](dict_c_docs.md)

### `bool`

```

static CURLcode dict_do(struct Curl_easy *data, bool *done);

```

[↑ Back to docs](dict_c_docs.md)

### `break`

```
    if(result)
      break;

```

[↑ Back to docs](dict_c_docs.md)

### `buffer`

```
  for(;;) {
    /* Write the buffer to the socket */
    result = Curl_xfer_send(data, sptr, write_len, &bytes_written);
```

[↑ Back to docs](dict_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dict_c_docs.md)

### `bytes_written`

```
{
  size_t bytes_written;
  size_t write_len;
```

[↑ Back to docs](dict_c_docs.md)


## C

### `CLIENT`

```
    result = sendf(data,
                   "CLIENT " LIBCURL_NAME " " LIBCURL_VERSION "\r\n"
                   "MATCH "
```

[↑ Back to docs](dict_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dict_c_docs.md)

### `CURLE_OK`

```
  const char *ptr;
  CURLcode result = CURLE_OK;
  Curl_dyn_init(&out, DYN_DICT_WORD);
```

[↑ Back to docs](dict_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!s)
    return CURLE_OUT_OF_MEMORY; /* failure */

```

[↑ Back to docs](dict_c_docs.md)

### `CURLINFO_DATA_OUT`

```

    Curl_debug(data, CURLINFO_DATA_OUT, sptr, (size_t)bytes_written);

```

[↑ Back to docs](dict_c_docs.md)

### `CURLPROTO_DICT`

```
  PORT_DICT,                            /* defport */
  CURLPROTO_DICT,                       /* protocol */
  CURLPROTO_DICT,                       /...
```

[↑ Back to docs](dict_c_docs.md)

### `CURL_DISABLE_DICT`

```

#ifndef CURL_DISABLE_DICT

```

[↑ Back to docs](dict_c_docs.md)

### `CURL_PRINTF`

```
static CURLcode sendf(struct Curl_easy *data,
                      const char *fmt, ...) CURL_PRINTF(2, 3);

```

[↑ Back to docs](dict_c_docs.md)

### `CURL_XFER_RECV`

```
    }
    Curl_xfer_setup1(data, CURL_XFER_RECV, -1, FALSE); /* no upload */
  }
```

[↑ Back to docs](dict_c_docs.md)

### `CURLcode`

```

static CURLcode dict_do(struct Curl_easy *data, bool *done);

```

[↑ Back to docs](dict_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dict_c_docs.md)

### `Curl_debug`

```

    Curl_debug(data, CURLINFO_DATA_OUT, sptr, (size_t)bytes_written);

```

[↑ Back to docs](dict_c_docs.md)

### `Curl_dyn_addn`

```
       (ch == '\'') || (ch == '\"') || (ch == '\\'))
      result = Curl_dyn_addn(&out, "\\", 1);
    if(!result)
```

[↑ Back to docs](dict_c_docs.md)

### `Curl_dyn_init`

```
  CURLcode result = CURLE_OK;
  Curl_dyn_init(&out, DYN_DICT_WORD);

```

[↑ Back to docs](dict_c_docs.md)

### `Curl_dyn_ptr`

```
  }
  return Curl_dyn_ptr(&out);
}
```

[↑ Back to docs](dict_c_docs.md)

### `Curl_easy`

```

static CURLcode dict_do(struct Curl_easy *data, bool *done);

```

[↑ Back to docs](dict_c_docs.md)

### `Curl_handler`

```

const struct Curl_handler Curl_handler_dict = {
  "dict",                               /* scheme */
```

[↑ Back to docs](dict_c_docs.md)

### `Curl_handler_dict`

```

const struct Curl_handler Curl_handler_dict = {
  "dict",                               /* scheme */
```

[↑ Back to docs](dict_c_docs.md)

### `Curl_urldecode`

```
  /* url-decode path before further evaluation */
  result = Curl_urldecode(data->state.up.path, 0, &path, NULL, REJECT_CTRL);
  if(result)
```

[↑ Back to docs](dict_c_docs.md)

### `Curl_xfer_send`

```
    /* Write the buffer to the socket */
    result = Curl_xfer_send(data, sptr, write_len, &bytes_written);

```

[↑ Back to docs](dict_c_docs.md)

### `Curl_xfer_setup1`

```
    }
    Curl_xfer_setup1(data, CURL_XFER_RECV, -1, FALSE); /* no upload */
  }
```

[↑ Back to docs](dict_c_docs.md)

### `char`

```
#define DYN_DICT_WORD 10000
static char *unescape_word(const char *input)
{
```

[↑ Back to docs](dict_c_docs.md)

### `connect_it`

```
  ZERO_NULL,                            /* do_more */
  ZERO_NULL,                            /* connect_it */
  ZERO_NULL,                           ...
```

[↑ Back to docs](dict_c_docs.md)

### `connecting`

```
  ZERO_NULL,                            /* connect_it */
  ZERO_NULL,                            /* connecting */
  ZERO_NULL,                        ...
```

[↑ Back to docs](dict_c_docs.md)

### `connection`

```
  "dict",                               /* scheme */
  ZERO_NULL,                            /* setup_connection */
  dict_do,                        ...
```

[↑ Back to docs](dict_c_docs.md)

### `connection_check`

```
  ZERO_NULL,                            /* write_resp_hd */
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,               ...
```

[↑ Back to docs](dict_c_docs.md)

### `const`

```

const struct Curl_handler Curl_handler_dict = {
  "dict",                               /* scheme */
```

[↑ Back to docs](dict_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dict_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dict_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dict_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dict_c_docs.md)

### `curl_memory`

```
#include "strcase.h"
#include "curl_memory.h"
/* The last #include file should be: */
```

[↑ Back to docs](dict_c_docs.md)

### `curl_printf`

```
#include "dict.h"
#include "curl_printf.h"
#include "strcase.h"
```

[↑ Back to docs](dict_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](dict_c_docs.md)


## D

### `DEFINE`

```
  }
  else if(strncasecompare(path, DICT_DEFINE, sizeof(DICT_DEFINE)-1) ||
          strncasecompare(path, DICT_DEFINE2, sizeof(DICT_DEFINE2)-1) ||
```

[↑ Back to docs](dict_c_docs.md)

### `DICT`

```

#ifndef CURL_DISABLE_DICT

```

[↑ Back to docs](dict_c_docs.md)

### `DICT_DEFINE`

```
  }
  else if(strncasecompare(path, DICT_DEFINE, sizeof(DICT_DEFINE)-1) ||
          strncasecompare(path, DICT_DEFINE2, sizeof(DICT_DEFINE2)-1) ||
```

[↑ Back to docs](dict_c_docs.md)

### `DICT_DEFINE2`

```
  else if(strncasecompare(path, DICT_DEFINE, sizeof(DICT_DEFINE)-1) ||
          strncasecompare(path, DICT_DEFINE2, sizeof(DICT_DEFINE2)-1) ||
      ...
```

[↑ Back to docs](dict_c_docs.md)

### `DICT_DEFINE3`

```
          strncasecompare(path, DICT_DEFINE2, sizeof(DICT_DEFINE2)-1) ||
          strncasecompare(path, DICT_DEFINE3, sizeof(DICT_DEFINE3)-1)) {

```

[↑ Back to docs](dict_c_docs.md)

### `DICT_MATCH`

```

  if(strncasecompare(path, DICT_MATCH, sizeof(DICT_MATCH)-1) ||
     strncasecompare(path, DICT_MATCH2, sizeof(DICT_MATCH2)-1) ||
```

[↑ Back to docs](dict_c_docs.md)

### `DICT_MATCH2`

```
  if(strncasecompare(path, DICT_MATCH, sizeof(DICT_MATCH)-1) ||
     strncasecompare(path, DICT_MATCH2, sizeof(DICT_MATCH2)-1) ||
     strncasecompare...
```

[↑ Back to docs](dict_c_docs.md)

### `DICT_MATCH3`

```
     strncasecompare(path, DICT_MATCH2, sizeof(DICT_MATCH2)-1) ||
     strncasecompare(path, DICT_MATCH3, sizeof(DICT_MATCH3)-1)) {

```

[↑ Back to docs](dict_c_docs.md)

### `DYN_DICT_WORD`

```

#define DYN_DICT_WORD 10000
static char *unescape_word(const char *input)
```

[↑ Back to docs](dict_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dict_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dict_c_docs.md)

### `data`

```

#include "urldata.h"
#include <curl/curl.h>
```

[↑ Back to docs](dict_c_docs.md)

### `database`

```
  char *ppath;
  char *database = NULL;
  char *strategy = NULL;
```

[↑ Back to docs](dict_c_docs.md)

### `declarations`

```
/*
 * Forward declarations.
 */
```

[↑ Back to docs](dict_c_docs.md)

### `decode`

```

  /* url-decode path before further evaluation */
  result = Curl_urldecode(data->state.up.path, 0, &path, NULL, REJECT_CTRL);
```

[↑ Back to docs](dict_c_docs.md)

### `decrease`

```
    if((size_t)bytes_written != write_len) {
      /* if not all was written at once, we must advance the pointer, decrease
         the size left and...
```

[↑ Back to docs](dict_c_docs.md)

### `default`

```
      infof(data, "lookup word is missing");
      word = (char *)"default";
    }
```

[↑ Back to docs](dict_c_docs.md)

### `define`

```
#include <sys/select.h>
#elif defined(HAVE_UNISTD_H)
#include <unistd.h>
```

[↑ Back to docs](dict_c_docs.md)

### `defined`

```
#include <sys/select.h>
#elif defined(HAVE_UNISTD_H)
#include <unistd.h>
```

[↑ Back to docs](dict_c_docs.md)

### `defport`

```
  ZERO_NULL,                            /* attach connection */
  PORT_DICT,                            /* defport */
  CURLPROTO_DICT,               ...
```

[↑ Back to docs](dict_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dict_c_docs.md)

### `dict`

```
#include "progress.h"
#include "dict.h"
#include "curl_printf.h"
```

[↑ Back to docs](dict_c_docs.md)

### `dict_do`

```

static CURLcode dict_do(struct Curl_easy *data, bool *done);

```

[↑ Back to docs](dict_c_docs.md)

### `disconnect`

```
  ZERO_NULL,                            /* perform_getsock */
  ZERO_NULL,                            /* disconnect */
  ZERO_NULL,                   ...
```

[↑ Back to docs](dict_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dict_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dict_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dict_c_docs.md)

### `do_it`

```
  ZERO_NULL,                            /* setup_connection */
  dict_do,                              /* do_it */
  ZERO_NULL,                       ...
```

[↑ Back to docs](dict_c_docs.md)

### `do_more`

```
  ZERO_NULL,                            /* done */
  ZERO_NULL,                            /* do_more */
  ZERO_NULL,                            /* co...
```

[↑ Back to docs](dict_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dict_c_docs.md)

### `doing`

```
  ZERO_NULL,                            /* connecting */
  ZERO_NULL,                            /* doing */
  ZERO_NULL,                            /...
```

[↑ Back to docs](dict_c_docs.md)

### `doing_getsock`

```
  ZERO_NULL,                            /* proto_getsock */
  ZERO_NULL,                            /* doing_getsock */
  ZERO_NULL,                  ...
```

[↑ Back to docs](dict_c_docs.md)

### `domore_getsock`

```
  ZERO_NULL,                            /* doing_getsock */
  ZERO_NULL,                            /* domore_getsock */
  ZERO_NULL,                 ...
```

[↑ Back to docs](dict_c_docs.md)

### `done`

```

static CURLcode dict_do(struct Curl_easy *data, bool *done);

```

[↑ Back to docs](dict_c_docs.md)

### `dynbuf`

```
{
  struct dynbuf out;
  const char *ptr;
```

[↑ Back to docs](dict_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dict_c_docs.md)

### `elif`

```
#include <sys/select.h>
#elif defined(HAVE_UNISTD_H)
#include <unistd.h>
```

[↑ Back to docs](dict_c_docs.md)

### `else`

```
    }
    else
      break;
```

[↑ Back to docs](dict_c_docs.md)

### `endif`

```
#include <netinet/in.h>
#endif
#ifdef HAVE_NETDB_H
```

[↑ Back to docs](dict_c_docs.md)

### `error`

```
      result = CURLE_OUT_OF_MEMORY;
      goto error;
    }
```

[↑ Back to docs](dict_c_docs.md)

### `escape`

```
#include "sendf.h"
#include "escape.h"
#include "progress.h"
```

[↑ Back to docs](dict_c_docs.md)

### `escaped`

```

  /* According to RFC2229 section 2.2, these letters need to be escaped with
     \[letter] */
```

[↑ Back to docs](dict_c_docs.md)

### `evaluation`

```

  /* url-decode path before further evaluation */
  result = Curl_urldecode(data->state.up.path, 0, &path, NULL, REJECT_CTRL);
```

[↑ Back to docs](dict_c_docs.md)

### `eword`

```
  char *word;
  char *eword = NULL;
  char *ppath;
```

[↑ Back to docs](dict_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dict_c_docs.md)


## F

### `FALSE`

```
    }
    Curl_xfer_setup1(data, CURL_XFER_RECV, -1, FALSE); /* no upload */
  }
```

[↑ Back to docs](dict_c_docs.md)

### `Failed`

```
    if(result) {
      failf(data, "Failed sending DICT request");
      goto error;
```

[↑ Back to docs](dict_c_docs.md)

### `Forward`

```
/*
 * Forward declarations.
 */
```

[↑ Back to docs](dict_c_docs.md)

### `failf`

```
    if(result) {
      failf(data, "Failed sending DICT request");
      goto error;
```

[↑ Back to docs](dict_c_docs.md)

### `failure`

```
  if(!s)
    return CURLE_OUT_OF_MEMORY; /* failure */

```

[↑ Back to docs](dict_c_docs.md)

### `family`

```
  CURLPROTO_DICT,                       /* protocol */
  CURLPROTO_DICT,                       /* family */
  PROTOPT_NONE | PROTOPT_NOURLQUERY     /*...
```

[↑ Back to docs](dict_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dict_c_docs.md)

### `flags`

```
  CURLPROTO_DICT,                       /* family */
  PROTOPT_NONE | PROTOPT_NOURLQUERY     /* flags */
};
```

[↑ Back to docs](dict_c_docs.md)

### `fmt`

```
static CURLcode sendf(struct Curl_easy *data,
                      const char *fmt, ...) CURL_PRINTF(2, 3);

```

[↑ Back to docs](dict_c_docs.md)

### `for`

```
  ZERO_NULL,                            /* domore_getsock */
  ZERO_NULL,                            /* perform_getsock */
  ZERO_NULL,               ...
```

[↑ Back to docs](dict_c_docs.md)

### `formatted`

```

/* sendf() sends formatted data to the server */
static CURLcode sendf(struct Curl_easy *data,
```

[↑ Back to docs](dict_c_docs.md)

### `free`

```

  free(s); /* free the output string */

```

[↑ Back to docs](dict_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](dict_c_docs.md)

### `further`

```

  /* url-decode path before further evaluation */
  result = Curl_urldecode(data->state.up.path, 0, &path, NULL, REJECT_CTRL);
```

[↑ Back to docs](dict_c_docs.md)


## G

### `goto`

```
      result = CURLE_OUT_OF_MEMORY;
      goto error;
    }
```

[↑ Back to docs](dict_c_docs.md)


## H

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](dict_c_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](dict_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](dict_c_docs.md)

### `HAVE_NET_IF_H`

```
#endif
#ifdef HAVE_NET_IF_H
#include <net/if.h>
```

[↑ Back to docs](dict_c_docs.md)

### `HAVE_SYS_IOCTL_H`

```
#endif
#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
```

[↑ Back to docs](dict_c_docs.md)

### `HAVE_SYS_PARAM_H`

```

#ifdef HAVE_SYS_PARAM_H
#include <sys/param.h>
```

[↑ Back to docs](dict_c_docs.md)

### `HAVE_SYS_SELECT_H`

```

#ifdef HAVE_SYS_SELECT_H
#include <sys/select.h>
```

[↑ Back to docs](dict_c_docs.md)

### `HAVE_UNISTD_H`

```
#include <sys/select.h>
#elif defined(HAVE_UNISTD_H)
#include <unistd.h>
```

[↑ Back to docs](dict_c_docs.md)

### `handler`

```
/*
 * DICT protocol handler.
 */
```

[↑ Back to docs](dict_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dict_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dict_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dict_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dict_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](dict_c_docs.md)

### `ifdef`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](dict_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_DICT

```

[↑ Back to docs](dict_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dict_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](dict_c_docs.md)

### `inet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](dict_c_docs.md)

### `infof`

```
    if(!word || (*word == (char)0)) {
      infof(data, "lookup word is missing");
      word = (char *)"default";
```

[↑ Back to docs](dict_c_docs.md)

### `input`

```
#define DYN_DICT_WORD 10000
static char *unescape_word(const char *input)
{
```

[↑ Back to docs](dict_c_docs.md)

### `int`

```
#include "dict.h"
#include "curl_printf.h"
#include "strcase.h"
```

[↑ Back to docs](dict_c_docs.md)

### `ioctl`

```
#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
#endif
```

[↑ Back to docs](dict_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dict_c_docs.md)


## L

### `LIBCURL_NAME`

```
    result = sendf(data,
                   "CLIENT " LIBCURL_NAME " " LIBCURL_VERSION "\r\n"
                   "MATCH "
```

[↑ Back to docs](dict_c_docs.md)

### `LIBCURL_VERSION`

```
    result = sendf(data,
                   "CLIENT " LIBCURL_NAME " " LIBCURL_VERSION "\r\n"
                   "MATCH "
```

[↑ Back to docs](dict_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](dict_c_docs.md)

### `last`

```
#include "curl_memory.h"
/* The last #include file should be: */
#include "memdebug.h"
```

[↑ Back to docs](dict_c_docs.md)

### `left`

```
      /* if not all was written at once, we must advance the pointer, decrease
         the size left and try again! */
      write_len -= bytes_writt...
```

[↑ Back to docs](dict_c_docs.md)

### `letter`

```

  /* According to RFC2229 section 2.2, these letters need to be escaped with
     \[letter] */
```

[↑ Back to docs](dict_c_docs.md)

### `letters`

```

  /* According to RFC2229 section 2.2, these letters need to be escaped with
     \[letter] */
```

[↑ Back to docs](dict_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dict_c_docs.md)

### `lookup`

```
    if(!word || (*word == (char)0)) {
      infof(data, "lookup word is missing");
      word = (char *)"default";
```

[↑ Back to docs](dict_c_docs.md)


## M

### `MATCH`

```

  if(strncasecompare(path, DICT_MATCH, sizeof(DICT_MATCH)-1) ||
     strncasecompare(path, DICT_MATCH2, sizeof(DICT_MATCH2)-1) ||
```

[↑ Back to docs](dict_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dict_c_docs.md)

### `memdebug`

```
/* The last #include file should be: */
#include "memdebug.h"

```

[↑ Back to docs](dict_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dict_c_docs.md)

### `missing`

```
    if(!word || (*word == (char)0)) {
      infof(data, "lookup word is missing");
      word = (char *)"default";
```

[↑ Back to docs](dict_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dict_c_docs.md)

### `must`

```
    if((size_t)bytes_written != write_len) {
      /* if not all was written at once, we must advance the pointer, decrease
         the size left and...
```

[↑ Back to docs](dict_c_docs.md)


## N

### `NULL`

```
  "dict",                               /* scheme */
  ZERO_NULL,                            /* setup_connection */
  dict_do,                        ...
```

[↑ Back to docs](dict_c_docs.md)

### `need`

```

  /* According to RFC2229 section 2.2, these letters need to be escaped with
     \[letter] */
```

[↑ Back to docs](dict_c_docs.md)

### `net`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](dict_c_docs.md)

### `netdb`

```
#ifdef HAVE_NETDB_H
#include <netdb.h>
#endif
```

[↑ Back to docs](dict_c_docs.md)

### `netinet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](dict_c_docs.md)

### `not`

```
    if((size_t)bytes_written != write_len) {
      /* if not all was written at once, we must advance the pointer, decrease
         the size left and...
```

[↑ Back to docs](dict_c_docs.md)

### `nthdef`

```
  char *strategy = NULL;
  char *nthdef = NULL; /* This is not part of the protocol, but required
                          by RFC 2229 */
```

[↑ Back to docs](dict_c_docs.md)


## O

### `once`

```
    if((size_t)bytes_written != write_len) {
      /* if not all was written at once, we must advance the pointer, decrease
         the size left and...
```

[↑ Back to docs](dict_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dict_c_docs.md)

### `out`

```
{
  struct dynbuf out;
  const char *ptr;
```

[↑ Back to docs](dict_c_docs.md)

### `output`

```

  free(s); /* free the output string */

```

[↑ Back to docs](dict_c_docs.md)


## P

### `PORT_DICT`

```
  ZERO_NULL,                            /* attach connection */
  PORT_DICT,                            /* defport */
  CURLPROTO_DICT,               ...
```

[↑ Back to docs](dict_c_docs.md)

### `PROTOPT_NONE`

```
  CURLPROTO_DICT,                       /* family */
  PROTOPT_NONE | PROTOPT_NOURLQUERY     /* flags */
};
```

[↑ Back to docs](dict_c_docs.md)

### `PROTOPT_NOURLQUERY`

```
  CURLPROTO_DICT,                       /* family */
  PROTOPT_NONE | PROTOPT_NOURLQUERY     /* flags */
};
```

[↑ Back to docs](dict_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](dict_c_docs.md)

### `param`

```
#ifdef HAVE_SYS_PARAM_H
#include <sys/param.h>
#endif
```

[↑ Back to docs](dict_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dict_c_docs.md)

### `path`

```
  char *eword = NULL;
  char *ppath;
  char *database = NULL;
```

[↑ Back to docs](dict_c_docs.md)

### `perform_getsock`

```
  ZERO_NULL,                            /* domore_getsock */
  ZERO_NULL,                            /* perform_getsock */
  ZERO_NULL,               ...
```

[↑ Back to docs](dict_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dict_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dict_c_docs.md)

### `pointer`

```
    if((size_t)bytes_written != write_len) {
      /* if not all was written at once, we must advance the pointer, decrease
         the size left and...
```

[↑ Back to docs](dict_c_docs.md)

### `ppath`

```
  char *eword = NULL;
  char *ppath;
  char *database = NULL;
```

[↑ Back to docs](dict_c_docs.md)

### `progress`

```
#include "escape.h"
#include "progress.h"
#include "dict.h"
```

[↑ Back to docs](dict_c_docs.md)

### `proto_getsock`

```
  ZERO_NULL,                            /* doing */
  ZERO_NULL,                            /* proto_getsock */
  ZERO_NULL,                          ...
```

[↑ Back to docs](dict_c_docs.md)

### `protocol`

```
/*
 * DICT protocol handler.
 */
```

[↑ Back to docs](dict_c_docs.md)

### `ptr`

```
  struct dynbuf out;
  const char *ptr;
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](dict_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dict_c_docs.md)


## Q

### `QUIT`

```
                   "%s\r\n" /* word */
                   "QUIT\r\n",
                   database,
```

[↑ Back to docs](dict_c_docs.md)


## R

### `REJECT_CTRL`

```
  /* url-decode path before further evaluation */
  result = Curl_urldecode(data->state.up.path, 0, &path, NULL, REJECT_CTRL);
  if(result)
```

[↑ Back to docs](dict_c_docs.md)

### `RFC`

```

  /* According to RFC2229 section 2.2, these letters need to be escaped with
     \[letter] */
```

[↑ Back to docs](dict_c_docs.md)

### `RFC2229`

```

  /* According to RFC2229 section 2.2, these letters need to be escaped with
     \[letter] */
```

[↑ Back to docs](dict_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dict_c_docs.md)

### `request`

```
    if(result) {
      failf(data, "Failed sending DICT request");
      goto error;
```

[↑ Back to docs](dict_c_docs.md)

### `required`

```
  char *strategy = NULL;
  char *nthdef = NULL; /* This is not part of the protocol, but required
                          by RFC 2229 */
```

[↑ Back to docs](dict_c_docs.md)

### `result`

```
  const char *ptr;
  CURLcode result = CURLE_OK;
  Curl_dyn_init(&out, DYN_DICT_WORD);
```

[↑ Back to docs](dict_c_docs.md)

### `return`

```
    if(result)
      return NULL;
  }
```

[↑ Back to docs](dict_c_docs.md)

### `returns`

```
  va_start(ap, fmt);
  s = vaprintf(fmt, ap); /* returns an allocated string */
  va_end(ap);
```

[↑ Back to docs](dict_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](dict_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dict_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dict_c_docs.md)

### `scheme`

```
const struct Curl_handler Curl_handler_dict = {
  "dict",                               /* scheme */
  ZERO_NULL,                            /* setup_...
```

[↑ Back to docs](dict_c_docs.md)

### `section`

```

  /* According to RFC2229 section 2.2, these letters need to be escaped with
     \[letter] */
```

[↑ Back to docs](dict_c_docs.md)

### `select`

```
#ifdef HAVE_SYS_SELECT_H
#include <sys/select.h>
#elif defined(HAVE_UNISTD_H)
```

[↑ Back to docs](dict_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dict_c_docs.md)

### `sendf`

```
#include "transfer.h"
#include "sendf.h"
#include "escape.h"
```

[↑ Back to docs](dict_c_docs.md)

### `sending`

```
    if(result) {
      failf(data, "Failed sending DICT request");
      goto error;
```

[↑ Back to docs](dict_c_docs.md)

### `sends`

```

/* sendf() sends formatted data to the server */
static CURLcode sendf(struct Curl_easy *data,
```

[↑ Back to docs](dict_c_docs.md)

### `server`

```

/* sendf() sends formatted data to the server */
static CURLcode sendf(struct Curl_easy *data,
```

[↑ Back to docs](dict_c_docs.md)

### `setup_connection`

```
  "dict",                               /* scheme */
  ZERO_NULL,                            /* setup_connection */
  dict_do,                        ...
```

[↑ Back to docs](dict_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dict_c_docs.md)

### `size`

```
{
  size_t bytes_written;
  size_t write_len;
```

[↑ Back to docs](dict_c_docs.md)

### `size_t`

```
{
  size_t bytes_written;
  size_t write_len;
```

[↑ Back to docs](dict_c_docs.md)

### `sizeof`

```

  if(strncasecompare(path, DICT_MATCH, sizeof(DICT_MATCH)-1) ||
     strncasecompare(path, DICT_MATCH2, sizeof(DICT_MATCH2)-1) ||
```

[↑ Back to docs](dict_c_docs.md)

### `socket`

```
  for(;;) {
    /* Write the buffer to the socket */
    result = Curl_xfer_send(data, sptr, write_len, &bytes_written);
```

[↑ Back to docs](dict_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dict_c_docs.md)

### `sptr`

```
  char *s;
  char *sptr;
  va_list ap;
```

[↑ Back to docs](dict_c_docs.md)

### `state`

```
  /* url-decode path before further evaluation */
  result = Curl_urldecode(data->state.up.path, 0, &path, NULL, REJECT_CTRL);
  if(result)
```

[↑ Back to docs](dict_c_docs.md)

### `static`

```

static CURLcode dict_do(struct Curl_easy *data, bool *done);

```

[↑ Back to docs](dict_c_docs.md)

### `strategy`

```
  char *database = NULL;
  char *strategy = NULL;
  char *nthdef = NULL; /* This is not part of the protocol, but required
```

[↑ Back to docs](dict_c_docs.md)

### `strcase`

```
#include "curl_printf.h"
#include "strcase.h"
#include "curl_memory.h"
```

[↑ Back to docs](dict_c_docs.md)

### `strchr`

```

    word = strchr(path, ':');
    if(word) {
```

[↑ Back to docs](dict_c_docs.md)

### `string`

```
  va_start(ap, fmt);
  s = vaprintf(fmt, ap); /* returns an allocated string */
  va_end(ap);
```

[↑ Back to docs](dict_c_docs.md)

### `strlen`

```
  bytes_written = 0;
  write_len = strlen(s);
  sptr = s;
```

[↑ Back to docs](dict_c_docs.md)

### `strncasecompare`

```

  if(strncasecompare(path, DICT_MATCH, sizeof(DICT_MATCH)-1) ||
     strncasecompare(path, DICT_MATCH2, sizeof(DICT_MATCH2)-1) ||
```

[↑ Back to docs](dict_c_docs.md)

### `struct`

```

static CURLcode dict_do(struct Curl_easy *data, bool *done);

```

[↑ Back to docs](dict_c_docs.md)

### `sys`

```
#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
#endif
```

[↑ Back to docs](dict_c_docs.md)


## T

### `TRUE`

```

  *done = TRUE; /* unconditionally */

```

[↑ Back to docs](dict_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dict_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dict_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dict_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dict_c_docs.md)

### `these`

```

  /* According to RFC2229 section 2.2, these letters need to be escaped with
     \[letter] */
```

[↑ Back to docs](dict_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dict_c_docs.md)

### `transfer`

```
#include <curl/curl.h>
#include "transfer.h"
#include "sendf.h"
```

[↑ Back to docs](dict_c_docs.md)

### `try`

```
      /* if not all was written at once, we must advance the pointer, decrease
         the size left and try again! */
      write_len -= bytes_writt...
```

[↑ Back to docs](dict_c_docs.md)


## U

### `unconditionally`

```

  *done = TRUE; /* unconditionally */

```

[↑ Back to docs](dict_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](dict_c_docs.md)

### `unescape_word`

```
#define DYN_DICT_WORD 10000
static char *unescape_word(const char *input)
{
```

[↑ Back to docs](dict_c_docs.md)

### `unistd`

```
#elif defined(HAVE_UNISTD_H)
#include <unistd.h>
#endif
```

[↑ Back to docs](dict_c_docs.md)

### `upload`

```
    }
    Curl_xfer_setup1(data, CURL_XFER_RECV, -1, FALSE); /* no upload */
  }
```

[↑ Back to docs](dict_c_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dict_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include <curl/curl.h>
```

[↑ Back to docs](dict_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dict_c_docs.md)


## V

### `va_end`

```
  s = vaprintf(fmt, ap); /* returns an allocated string */
  va_end(ap);
  if(!s)
```

[↑ Back to docs](dict_c_docs.md)

### `va_list`

```
  char *sptr;
  va_list ap;
  va_start(ap, fmt);
```

[↑ Back to docs](dict_c_docs.md)

### `va_start`

```
  va_list ap;
  va_start(ap, fmt);
  s = vaprintf(fmt, ap); /* returns an allocated string */
```

[↑ Back to docs](dict_c_docs.md)

### `vaprintf`

```
  va_start(ap, fmt);
  s = vaprintf(fmt, ap); /* returns an allocated string */
  va_end(ap);
```

[↑ Back to docs](dict_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dict_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dict_c_docs.md)

### `Write`

```
  for(;;) {
    /* Write the buffer to the socket */
    result = Curl_xfer_send(data, sptr, write_len, &bytes_written);
```

[↑ Back to docs](dict_c_docs.md)

### `was`

```
    if((size_t)bytes_written != write_len) {
      /* if not all was written at once, we must advance the pointer, decrease
         the size left and...
```

[↑ Back to docs](dict_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dict_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dict_c_docs.md)

### `with`

```

  /* According to RFC2229 section 2.2, these letters need to be escaped with
     \[letter] */
```

[↑ Back to docs](dict_c_docs.md)

### `word`

```
#define DYN_DICT_WORD 10000
static char *unescape_word(const char *input)
{
```

[↑ Back to docs](dict_c_docs.md)

### `write_len`

```
  size_t bytes_written;
  size_t write_len;
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](dict_c_docs.md)

### `write_resp`

```
  ZERO_NULL,                            /* disconnect */
  ZERO_NULL,                            /* write_resp */
  ZERO_NULL,                        ...
```

[↑ Back to docs](dict_c_docs.md)

### `write_resp_hd`

```
  ZERO_NULL,                            /* write_resp */
  ZERO_NULL,                            /* write_resp_hd */
  ZERO_NULL,                     ...
```

[↑ Back to docs](dict_c_docs.md)

### `written`

```
{
  size_t bytes_written;
  size_t write_len;
```

[↑ Back to docs](dict_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dict_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dict_c_docs.md)


## Z

### `ZERO_NULL`

```
  "dict",                               /* scheme */
  ZERO_NULL,                            /* setup_connection */
  dict_do,                        ...
```

[↑ Back to docs](dict_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
