# Keywords Index: tool_helpers.c

**Source:** `third_party/curl/src/tool_helpers.c`
**Total Keywords:** 218

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `already`

```
  else if(curl_strequal(method, dflt[req])) {
    notef(config->global, "Unnecessary use of -X or --request, %s is already "
          "inferred.", df...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `ambiguous`

```
  case PARAM_OPTION_AMBIGUOUS:
    return "is ambiguous";
  case PARAM_REQUIRES_PARAMETER:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `argument`

```
  case PARAM_BLANK_STRING:
    return "blank argument where content is expected";
  default:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `asked`

```
  warnf(config->global, "You can only select one HTTP request method! "
        "You asked for both %s and %s.",
        reqname[req], reqname[*store]...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_helpers_c_docs.md)


## B

### `badly`

```
  case PARAM_BAD_USE:
    return "is badly used here";
  case PARAM_BAD_NUMERIC:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `blank`

```
  case PARAM_BLANK_STRING:
    return "blank argument where content is expected";
  default:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `boolean`

```
  case PARAM_NO_NOT_BOOLEAN:
    return "used '--no-' for option that is not a boolean";
  case PARAM_CONTDISP_SHOW_HEADER:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `both`

```
  warnf(config->global, "You can only select one HTTP request method! "
        "You asked for both %s and %s.",
        reqname[req], reqname[*store]...
```

[↑ Back to docs](tool_helpers_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `Consider`

```
          "Setting custom HTTP method to HEAD with -X/--request may not work "
          "the way you want. Consider using -I/--head instead.");
  }
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `can`

```
  case PARAM_NO_PREFIX:
    return "the given option cannot be reversed with a --no- prefix";
  case PARAM_NUMBER_TOO_LARGE:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `cannot`

```
  case PARAM_NO_PREFIX:
    return "the given option cannot be reversed with a --no- prefix";
  case PARAM_NUMBER_TOO_LARGE:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `case`

```

#include "strcase.h"

```

[↑ Back to docs](tool_helpers_c_docs.md)

### `char`

```

const char *param2text(ParameterError error)
{
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `combined`

```
  case PARAM_CONTDISP_SHOW_HEADER:
    return "showing headers and --remote-header-name cannot be combined";
  case PARAM_CONTDISP_RESUME_FROM:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `config`

```

int SetHTTPrequest(struct OperationConfig *config, HttpReq req, HttpReq *store)
{
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `const`

```

const char *param2text(ParameterError error)
{
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `content`

```
  case PARAM_BLANK_STRING:
    return "blank argument where content is expected";
  default:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `continue`

```
  case PARAM_CONTDISP_RESUME_FROM:
    return "--continue-at and --remote-header-name cannot be combined";
  case PARAM_READ_ERROR:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `curl_strequal`

```
    ;
  else if(curl_strequal(method, dflt[req])) {
    notef(config->global, "Unnecessary use of -X or --request, %s is already "
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `curlx`

```
/* use our own printf() functions */
#include "curlx.h"

```

[↑ Back to docs](tool_helpers_c_docs.md)

### `custom`

```

void customrequest_helper(struct OperationConfig *config, HttpReq req,
                          char *method)
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `customrequest_helper`

```

void customrequest_helper(struct OperationConfig *config, HttpReq req,
                          char *method)
```

[↑ Back to docs](tool_helpers_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `data`

```
    "multipart formpost (-F, --form)",
    "POST (-d, --data)",
    "PUT (-T, --upload-file)"
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `default`

```
    return "blank argument where content is expected";
  default:
    return "unknown error";
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `define`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `dflt`

```
  /* this mirrors the HttpReq enum in tool_sdecls.h */
  const char *dflt[]= {
    "GET",
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `does`

```
  case PARAM_LIBCURL_DOESNT_SUPPORT:
    return "the installed libcurl version does not support this";
  case PARAM_LIBCURL_UNSUPPORTED_PROTOCOL:
```

[↑ Back to docs](tool_helpers_c_docs.md)


## E

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `else`

```
    ;
  else if(curl_strequal(method, dflt[req])) {
    notef(config->global, "Unnecessary use of -X or --request, %s is already "
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `encountered`

```
  case PARAM_READ_ERROR:
    return "error encountered when reading a file";
  case PARAM_EXPAND_ERROR:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `enum`

```
{
  /* this mirrors the HttpReq enum in tool_sdecls.h */
  const char *reqname[]= {
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `error`

```

const char *param2text(ParameterError error)
{
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `expansion`

```
  case PARAM_EXPAND_ERROR:
    return "variable expansion failure";
  case PARAM_BLANK_STRING:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `expected`

```
  case PARAM_BAD_NUMERIC:
    return "expected a proper numerical parameter";
  case PARAM_NEGATIVE_NUMERIC:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_helpers_c_docs.md)


## F

### `failure`

```
  case PARAM_EXPAND_ERROR:
    return "variable expansion failure";
  case PARAM_BLANK_STRING:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `for`

```
  case PARAM_NO_NOT_BOOLEAN:
    return "used '--no-' for option that is not a boolean";
  case PARAM_CONTDISP_SHOW_HEADER:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `form`

```
    "HEAD (-I, --head)",
    "multipart formpost (-F, --form)",
    "POST (-d, --data)",
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `formpost`

```
    "HEAD (-I, --head)",
    "multipart formpost (-F, --form)",
    "POST (-d, --data)",
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `from`

```
/*
** Helper functions that are used from more than one source file.
*/
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `functions`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_helpers_c_docs.md)


## G

### `GET`

```
    "", /* unspec */
    "GET (-G, --get)",
    "HEAD (-I, --head)",
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `garbage`

```
  case PARAM_GOT_EXTRA_PARAMETER:
    return "had unsupported trailing garbage";
  case PARAM_OPTION_UNKNOWN:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `get`

```
#include "tool_msgs.h"
#include "tool_getparam.h"
#include "tool_helpers.h"
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `given`

```
  case PARAM_NO_PREFIX:
    return "the given option cannot be reversed with a --no- prefix";
  case PARAM_NUMBER_TOO_LARGE:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `global`

```
  }
  warnf(config->global, "You can only select one HTTP request method! "
        "You asked for both %s and %s.",
```

[↑ Back to docs](tool_helpers_c_docs.md)


## H

### `HEAD`

```
    return "used '--no-' for option that is not a boolean";
  case PARAM_CONTDISP_SHOW_HEADER:
    return "showing headers and --remote-header-name ca...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `HTTP`

```

int SetHTTPrequest(struct OperationConfig *config, HttpReq req, HttpReq *store)
{
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `HTTPREQ_UNSPEC`

```

  if((*store == HTTPREQ_UNSPEC) ||
     (*store == req)) {
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `Helper`

```
/*
** Helper functions that are used from more than one source file.
*/
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `HttpReq`

```

int SetHTTPrequest(struct OperationConfig *config, HttpReq req, HttpReq *store)
{
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `had`

```
  case PARAM_GOT_EXTRA_PARAMETER:
    return "had unsupported trailing garbage";
  case PARAM_OPTION_UNKNOWN:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `head`

```
  case PARAM_CONTDISP_SHOW_HEADER:
    return "showing headers and --remote-header-name cannot be combined";
  case PARAM_CONTDISP_RESUME_FROM:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `header`

```
  case PARAM_CONTDISP_SHOW_HEADER:
    return "showing headers and --remote-header-name cannot be combined";
  case PARAM_CONTDISP_RESUME_FROM:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `headers`

```
  case PARAM_CONTDISP_SHOW_HEADER:
    return "showing headers and --remote-header-name cannot be combined";
  case PARAM_CONTDISP_RESUME_FROM:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `here`

```
  case PARAM_BAD_USE:
    return "is badly used here";
  case PARAM_BAD_NUMERIC:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_helpers_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `in`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_helpers_c_docs.md)

### `inferred`

```
    notef(config->global, "Unnecessary use of -X or --request, %s is already "
          "inferred.", dflt[req]);
  }
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `installed`

```
  case PARAM_LIBCURL_DOESNT_SUPPORT:
    return "the installed libcurl version does not support this";
  case PARAM_LIBCURL_UNSUPPORTED_PROTOCOL:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `instead`

```
          "Setting custom HTTP method to HEAD with -X/--request may not work "
          "the way you want. Consider using -I/--head instead.");
  }
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `int`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_helpers_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_helpers_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_helpers_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `large`

```
  case PARAM_NUMBER_TOO_LARGE:
    return "too large number";
  case PARAM_NO_NOT_BOOLEAN:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `libcurl`

```
  case PARAM_LIBCURL_DOESNT_SUPPORT:
    return "the installed libcurl version does not support this";
  case PARAM_LIBCURL_UNSUPPORTED_PROTOCOL:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_helpers_c_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_helpers_c_docs.md)

### `memory`

```
  case PARAM_NO_MEM:
    return "out of memory";
  case PARAM_NO_PREFIX:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `method`

```
  }
  warnf(config->global, "You can only select one HTTP request method! "
        "You asked for both %s and %s.",
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `mirrors`

```
{
  /* this mirrors the HttpReq enum in tool_sdecls.h */
  const char *reqname[]= {
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `more`

```
/*
** Helper functions that are used from more than one source file.
*/
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `multipart`

```
    "HEAD (-I, --head)",
    "multipart formpost (-F, --form)",
    "POST (-d, --data)",
```

[↑ Back to docs](tool_helpers_c_docs.md)


## N

### `name`

```
  case PARAM_CONTDISP_SHOW_HEADER:
    return "showing headers and --remote-header-name cannot be combined";
  case PARAM_CONTDISP_RESUME_FROM:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `not`

```
  case PARAM_LIBCURL_DOESNT_SUPPORT:
    return "the installed libcurl version does not support this";
  case PARAM_LIBCURL_UNSUPPORTED_PROTOCOL:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `notef`

```
  else if(curl_strequal(method, dflt[req])) {
    notef(config->global, "Unnecessary use of -X or --request, %s is already "
          "inferred.", df...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `number`

```
  case PARAM_NUMBER_TOO_LARGE:
    return "too large number";
  case PARAM_NO_NOT_BOOLEAN:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `numerical`

```
  case PARAM_BAD_NUMERIC:
    return "expected a proper numerical parameter";
  case PARAM_NEGATIVE_NUMERIC:
```

[↑ Back to docs](tool_helpers_c_docs.md)


## O

### `OperationConfig`

```

int SetHTTPrequest(struct OperationConfig *config, HttpReq req, HttpReq *store)
{
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `one`

```
/*
** Helper functions that are used from more than one source file.
*/
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `only`

```
  }
  warnf(config->global, "You can only select one HTTP request method! "
        "You asked for both %s and %s.",
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `option`

```
  case PARAM_NO_PREFIX:
    return "the given option cannot be reversed with a --no- prefix";
  case PARAM_NUMBER_TOO_LARGE:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `our`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `out`

```
  case PARAM_NO_MEM:
    return "out of memory";
  case PARAM_NO_PREFIX:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `own`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_helpers_c_docs.md)


## P

### `PARAM_BAD_NUMERIC`

```
    return "is badly used here";
  case PARAM_BAD_NUMERIC:
    return "expected a proper numerical parameter";
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `PARAM_BAD_USE`

```
    return "requires parameter";
  case PARAM_BAD_USE:
    return "is badly used here";
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `PARAM_BLANK_STRING`

```
    return "variable expansion failure";
  case PARAM_BLANK_STRING:
    return "blank argument where content is expected";
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `PARAM_CONTDISP_RESUME_FROM`

```
    return "showing headers and --remote-header-name cannot be combined";
  case PARAM_CONTDISP_RESUME_FROM:
    return "--continue-at and --remote-he...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `PARAM_CONTDISP_SHOW_HEADER`

```
    return "used '--no-' for option that is not a boolean";
  case PARAM_CONTDISP_SHOW_HEADER:
    return "showing headers and --remote-header-name ca...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `PARAM_EXPAND_ERROR`

```
    return "error encountered when reading a file";
  case PARAM_EXPAND_ERROR:
    return "variable expansion failure";
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `PARAM_GOT_EXTRA_PARAMETER`

```
  switch(error) {
  case PARAM_GOT_EXTRA_PARAMETER:
    return "had unsupported trailing garbage";
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `PARAM_LIBCURL_DOESNT_SUPPORT`

```
    return "expected a positive numerical parameter";
  case PARAM_LIBCURL_DOESNT_SUPPORT:
    return "the installed libcurl version does not support ...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `PARAM_LIBCURL_UNSUPPORTED_PROTOCOL`

```
    return "the installed libcurl version does not support this";
  case PARAM_LIBCURL_UNSUPPORTED_PROTOCOL:
    return "a specified protocol is unsup...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `PARAM_NEGATIVE_NUMERIC`

```
    return "expected a proper numerical parameter";
  case PARAM_NEGATIVE_NUMERIC:
    return "expected a positive numerical parameter";
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `PARAM_NO_MEM`

```
    return "a specified protocol is unsupported by libcurl";
  case PARAM_NO_MEM:
    return "out of memory";
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `PARAM_NO_NOT_BOOLEAN`

```
    return "too large number";
  case PARAM_NO_NOT_BOOLEAN:
    return "used '--no-' for option that is not a boolean";
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `PARAM_NO_PREFIX`

```
    return "out of memory";
  case PARAM_NO_PREFIX:
    return "the given option cannot be reversed with a --no- prefix";
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `PARAM_NUMBER_TOO_LARGE`

```
    return "the given option cannot be reversed with a --no- prefix";
  case PARAM_NUMBER_TOO_LARGE:
    return "too large number";
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `PARAM_OPTION_AMBIGUOUS`

```
    return "is unknown";
  case PARAM_OPTION_AMBIGUOUS:
    return "is ambiguous";
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `PARAM_OPTION_UNKNOWN`

```
    return "had unsupported trailing garbage";
  case PARAM_OPTION_UNKNOWN:
    return "is unknown";
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `PARAM_READ_ERROR`

```
    return "--continue-at and --remote-header-name cannot be combined";
  case PARAM_READ_ERROR:
    return "error encountered when reading a file";
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `PARAM_REQUIRES_PARAMETER`

```
    return "is ambiguous";
  case PARAM_REQUIRES_PARAMETER:
    return "requires parameter";
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `POST`

```
    "multipart formpost (-F, --form)",
    "POST (-d, --data)",
    "PUT (-T, --upload-file)"
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `PUT`

```
    "POST (-d, --data)",
    "PUT (-T, --upload-file)"
  };
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `ParameterError`

```

const char *param2text(ParameterError error)
{
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `param2text`

```

const char *param2text(ParameterError error)
{
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `parameter`

```
  case PARAM_REQUIRES_PARAMETER:
    return "requires parameter";
  case PARAM_BAD_USE:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `positive`

```
  case PARAM_NEGATIVE_NUMERIC:
    return "expected a positive numerical parameter";
  case PARAM_LIBCURL_DOESNT_SUPPORT:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `prefix`

```
  case PARAM_NO_PREFIX:
    return "the given option cannot be reversed with a --no- prefix";
  case PARAM_NUMBER_TOO_LARGE:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `printf`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `proper`

```
  case PARAM_BAD_NUMERIC:
    return "expected a proper numerical parameter";
  case PARAM_NEGATIVE_NUMERIC:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `protocol`

```
  case PARAM_LIBCURL_UNSUPPORTED_PROTOCOL:
    return "a specified protocol is unsupported by libcurl";
  case PARAM_NO_MEM:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_helpers_c_docs.md)


## R

### `reading`

```
  case PARAM_READ_ERROR:
    return "error encountered when reading a file";
  case PARAM_EXPAND_ERROR:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `remote`

```
  case PARAM_CONTDISP_SHOW_HEADER:
    return "showing headers and --remote-header-name cannot be combined";
  case PARAM_CONTDISP_RESUME_FROM:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `req`

```
  case PARAM_REQUIRES_PARAMETER:
    return "requires parameter";
  case PARAM_BAD_USE:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `reqname`

```
  /* this mirrors the HttpReq enum in tool_sdecls.h */
  const char *reqname[]= {
    "", /* unspec */
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `request`

```

int SetHTTPrequest(struct OperationConfig *config, HttpReq req, HttpReq *store)
{
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `requires`

```
  case PARAM_REQUIRES_PARAMETER:
    return "requires parameter";
  case PARAM_BAD_USE:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `return`

```
  case PARAM_GOT_EXTRA_PARAMETER:
    return "had unsupported trailing garbage";
  case PARAM_OPTION_UNKNOWN:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `reversed`

```
  case PARAM_NO_PREFIX:
    return "the given option cannot be reversed with a --no- prefix";
  case PARAM_NUMBER_TOO_LARGE:
```

[↑ Back to docs](tool_helpers_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `SetHTTPrequest`

```

int SetHTTPrequest(struct OperationConfig *config, HttpReq req, HttpReq *store)
{
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `Setting`

```
    warnf(config->global,
          "Setting custom HTTP method to HEAD with -X/--request may not work "
          "the way you want. Consider using -...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `select`

```
  }
  warnf(config->global, "You can only select one HTTP request method! "
        "You asked for both %s and %s.",
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `showing`

```
  case PARAM_CONTDISP_SHOW_HEADER:
    return "showing headers and --remote-header-name cannot be combined";
  case PARAM_CONTDISP_RESUME_FROM:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `source`

```
/*
** Helper functions that are used from more than one source file.
*/
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `specified`

```
  case PARAM_LIBCURL_UNSUPPORTED_PROTOCOL:
    return "a specified protocol is unsupported by libcurl";
  case PARAM_NO_MEM:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `store`

```

int SetHTTPrequest(struct OperationConfig *config, HttpReq req, HttpReq *store)
{
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `strcase`

```

#include "strcase.h"

```

[↑ Back to docs](tool_helpers_c_docs.md)

### `struct`

```

int SetHTTPrequest(struct OperationConfig *config, HttpReq req, HttpReq *store)
{
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `support`

```
  case PARAM_GOT_EXTRA_PARAMETER:
    return "had unsupported trailing garbage";
  case PARAM_OPTION_UNKNOWN:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `switch`

```
{
  switch(error) {
  case PARAM_GOT_EXTRA_PARAMETER:
```

[↑ Back to docs](tool_helpers_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `than`

```
/*
** Helper functions that are used from more than one source file.
*/
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `that`

```
/*
** Helper functions that are used from more than one source file.
*/
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `too`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_helpers_c_docs.md)

### `tool_cfgable`

```

#include "tool_cfgable.h"
#include "tool_msgs.h"
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `tool_getparam`

```
#include "tool_msgs.h"
#include "tool_getparam.h"
#include "tool_helpers.h"
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `tool_helpers`

```
#include "tool_getparam.h"
#include "tool_helpers.h"

```

[↑ Back to docs](tool_helpers_c_docs.md)

### `tool_msgs`

```
#include "tool_cfgable.h"
#include "tool_msgs.h"
#include "tool_getparam.h"
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `tool_sdecls`

```
{
  /* this mirrors the HttpReq enum in tool_sdecls.h */
  const char *reqname[]= {
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_helpers_c_docs.md)

### `trailing`

```
  case PARAM_GOT_EXTRA_PARAMETER:
    return "had unsupported trailing garbage";
  case PARAM_OPTION_UNKNOWN:
```

[↑ Back to docs](tool_helpers_c_docs.md)


## U

### `Unnecessary`

```
  else if(curl_strequal(method, dflt[req])) {
    notef(config->global, "Unnecessary use of -X or --request, %s is already "
          "inferred.", df...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `unknown`

```
  case PARAM_OPTION_UNKNOWN:
    return "is unknown";
  case PARAM_OPTION_AMBIGUOUS:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `unspec`

```
  const char *reqname[]= {
    "", /* unspec */
    "GET (-G, --get)",
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `unsupported`

```
  case PARAM_GOT_EXTRA_PARAMETER:
    return "had unsupported trailing garbage";
  case PARAM_OPTION_UNKNOWN:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `upload`

```
    "POST (-d, --data)",
    "PUT (-T, --upload-file)"
  };
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `used`

```
/*
** Helper functions that are used from more than one source file.
*/
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `using`

```
          "Setting custom HTTP method to HEAD with -X/--request may not work "
          "the way you want. Consider using -I/--head instead.");
  }
```

[↑ Back to docs](tool_helpers_c_docs.md)


## V

### `variable`

```
  case PARAM_EXPAND_ERROR:
    return "variable expansion failure";
  case PARAM_BLANK_STRING:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `version`

```
  case PARAM_LIBCURL_DOESNT_SUPPORT:
    return "the installed libcurl version does not support this";
  case PARAM_LIBCURL_UNSUPPORTED_PROTOCOL:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `void`

```

void customrequest_helper(struct OperationConfig *config, HttpReq req,
                          char *method)
```

[↑ Back to docs](tool_helpers_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `want`

```
          "Setting custom HTTP method to HEAD with -X/--request may not work "
          "the way you want. Consider using -I/--head instead.");
  }
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `warnf`

```
  }
  warnf(config->global, "You can only select one HTTP request method! "
        "You asked for both %s and %s.",
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `way`

```
          "Setting custom HTTP method to HEAD with -X/--request may not work "
          "the way you want. Consider using -I/--head instead.");
  }
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `when`

```
  case PARAM_READ_ERROR:
    return "error encountered when reading a file";
  case PARAM_EXPAND_ERROR:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `where`

```
  case PARAM_BLANK_STRING:
    return "blank argument where content is expected";
  default:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `with`

```
  case PARAM_NO_PREFIX:
    return "the given option cannot be reversed with a --no- prefix";
  case PARAM_NUMBER_TOO_LARGE:
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `work`

```
    warnf(config->global,
          "Setting custom HTTP method to HEAD with -X/--request may not work "
          "the way you want. Consider using -...
```

[↑ Back to docs](tool_helpers_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_helpers_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_helpers_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
