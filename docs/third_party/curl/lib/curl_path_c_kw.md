# Keywords Index: curl_path.c

**Source:** `third_party/curl/lib/curl_path.c`
**Total Keywords:** 262

---


## A

### `ACTION`

```
 * WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
 * ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
 *...
```

[↑ Back to docs](curl_path_c_docs.md)

### `ALL`

```
 *
 * THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
 * WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
```

[↑ Back to docs](curl_path_c_docs.md)

### `AND`

```
 *
 * SPDX-License-Identifier: curl AND ISC
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_path_c_docs.md)

### `ARISING`

```
 * WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
 * ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
 *...
```

[↑ Back to docs](curl_path_c_docs.md)

### `AUTHOR`

```
 *
 * THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
 * WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
```

[↑ Back to docs](curl_path_c_docs.md)

### `above`

```
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
 * ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `all`

```
                             char *homedir,  /* when SFTP is used */
                             char **path) /* returns the  allocated
             ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `allocated`

```
                             char *homedir,  /* when SFTP is used */
                             char **path) /* returns the  allocated
             ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_path_c_docs.md)

### `any`

```
 *
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
```

[↑ Back to docs](curl_path_c_docs.md)

### `appear`

```
 * purpose with or without fee is hereby granted, provided that the above
 * copyright notice and this permission notice appear in all copies.
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `arbitrary`

```

#define MAX_SSHPATH_LEN 100000 /* arbitrary */

```

[↑ Back to docs](curl_path_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_path_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_path_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_path_c_docs.md)

### `break`

```
        i++;
        break;
      }
```

[↑ Back to docs](curl_path_c_docs.md)


## C

### `CONNECTION`

```
 * ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
 * OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.
 */
```

[↑ Back to docs](curl_path_c_docs.md)

### `CONSEQUENTIAL`

```
 * MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
 * ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
 ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `CONTRACT`

```
 * WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
 * ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
 *...
```

[↑ Back to docs](curl_path_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_path_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](curl_path_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
      free(working_path);
      return CURLE_OUT_OF_MEMORY;
    }
```

[↑ Back to docs](curl_path_c_docs.md)

### `CURLE_QUOTE_ERROR`

```
  if(!*cp || !homedir)
    return CURLE_QUOTE_ERROR;

```

[↑ Back to docs](curl_path_c_docs.md)

### `CURLPROTO_SCP`

```
  /* Check for /~/, indicating relative to the user's home directory */
  if((data->conn->handler->protocol & CURLPROTO_SCP) &&
     (working_path_len...
```

[↑ Back to docs](curl_path_c_docs.md)

### `CURLPROTO_SFTP`

```
  }
  else if((data->conn->handler->protocol & CURLPROTO_SFTP) &&
          (!strcmp("/~", working_path) ||
```

[↑ Back to docs](curl_path_c_docs.md)

### `CURLcode`

```
/* figure out the path to work with in this particular request */
CURLcode Curl_getworkingpath(struct Curl_easy *data,
                             ch...
```

[↑ Back to docs](curl_path_c_docs.md)

### `Check`

```

  /* Check for /~/, indicating relative to the user's home directory */
  if((data->conn->handler->protocol & CURLPROTO_SCP) &&
```

[↑ Back to docs](curl_path_c_docs.md)

### `Copy`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `Curl_dyn_add`

```
    /* It is referenced to the home directory, so strip the leading '/~/' */
    if(Curl_dyn_addn(&npath, &working_path[3], working_path_len - 3)) {
 ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `Curl_dyn_addn`

```
    /* It is referenced to the home directory, so strip the leading '/~/' */
    if(Curl_dyn_addn(&npath, &working_path[3], working_path_len - 3)) {
 ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `Curl_dyn_free`

```
fail:
  Curl_dyn_free(&out);
  return CURLE_QUOTE_ERROR;
```

[↑ Back to docs](curl_path_c_docs.md)

### `Curl_dyn_init`

```
  /* new path to switch to in case we need to */
  Curl_dyn_init(&npath, MAX_SSHPATH_LEN);

```

[↑ Back to docs](curl_path_c_docs.md)

### `Curl_dyn_len`

```
      /* Copy a separating '/' if homedir does not end with one */
      len = Curl_dyn_len(&npath);
      p = Curl_dyn_ptr(&npath);
```

[↑ Back to docs](curl_path_c_docs.md)

### `Curl_dyn_ptr`

```
      len = Curl_dyn_len(&npath);
      p = Curl_dyn_ptr(&npath);
      if(len && (p[len-1] != '/'))
```

[↑ Back to docs](curl_path_c_docs.md)

### `Curl_easy`

```
/* figure out the path to work with in this particular request */
CURLcode Curl_getworkingpath(struct Curl_easy *data,
                             ch...
```

[↑ Back to docs](curl_path_c_docs.md)

### `Curl_get_pathname`

```

CURLcode Curl_get_pathname(const char **cpp, char **path, const char *homedir)
{
```

[↑ Back to docs](curl_path_c_docs.md)

### `Curl_getworkingpath`

```
/* figure out the path to work with in this particular request */
CURLcode Curl_getworkingpath(struct Curl_easy *data,
                             ch...
```

[↑ Back to docs](curl_path_c_docs.md)

### `Curl_urldecode`

```
  CURLcode result =
    Curl_urldecode(data->state.up.path, 0, &working_path,
                   &working_path_len, REJECT_ZERO);
```

[↑ Back to docs](curl_path_c_docs.md)

### `caller`

```

    /* store the pointer for the caller to receive */
    *path = Curl_dyn_ptr(&npath);
```

[↑ Back to docs](curl_path_c_docs.md)

### `came`

```

/* The original get_pathname() function came from OpenSSH sftp.c version
   4.6p1. */
```

[↑ Back to docs](curl_path_c_docs.md)

### `case`

```

  /* new path to switch to in case we need to */
  Curl_dyn_init(&npath, MAX_SSHPATH_LEN);
```

[↑ Back to docs](curl_path_c_docs.md)

### `char`

```
CURLcode Curl_getworkingpath(struct Curl_easy *data,
                             char *homedir,  /* when SFTP is used */
                            ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `characters`

```
      }
      if(cp[i] == '\\') {  /* Escaped characters */
        i++;
```

[↑ Back to docs](curl_path_c_docs.md)

### `chars`

```

    /* Search for terminating quote, unescape some chars */
    for(i = 0; i <= strlen(cp); i++) {
```

[↑ Back to docs](curl_path_c_docs.md)

### `conn`

```
  /* Check for /~/, indicating relative to the user's home directory */
  if((data->conn->handler->protocol & CURLPROTO_SCP) &&
     (working_path_len...
```

[↑ Back to docs](curl_path_c_docs.md)

### `const`

```
      size_t len;
      const char *p;
      int copyfrom = 3;
```

[↑ Back to docs](curl_path_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_path_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `copyfrom`

```
      const char *p;
      int copyfrom = 3;
      /* Copy a separating '/' if homedir does not end with one */
```

[↑ Back to docs](curl_path_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `cpp`

```

CURLcode Curl_get_pathname(const char **cpp, char **path, const char *homedir)
{
```

[↑ Back to docs](curl_path_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `curl_memory`

```
#include <curl/curl.h>
#include "curl_memory.h"
#include "curl_path.h"
```

[↑ Back to docs](curl_path_c_docs.md)

### `curl_path`

```
#include "curl_memory.h"
#include "curl_path.h"
#include "escape.h"
```

[↑ Back to docs](curl_path_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_path_c_docs.md)


## D

### `DAMAGES`

```
 * MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
 * ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
 ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `DATA`

```
 * ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
 * WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
 * ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `DEBUGASSERT`

```

  DEBUGASSERT(homedir);
  *path = NULL;
```

[↑ Back to docs](curl_path_c_docs.md)

### `DIRECT`

```
 * MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
 * ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
 ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `DISCLAIMS`

```
 *
 * THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
 * WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
```

[↑ Back to docs](curl_path_c_docs.md)

### `Damien`

```
/*
 * Copyright (c) 2001-2004 Damien Miller <djm@openbsd.org>
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `data`

```
/* figure out the path to work with in this particular request */
CURLcode Curl_getworkingpath(struct Curl_easy *data,
                             ch...
```

[↑ Back to docs](curl_path_c_docs.md)

### `define`

```

#if defined(USE_SSH)

```

[↑ Back to docs](curl_path_c_docs.md)

### `defined`

```

#if defined(USE_SSH)

```

[↑ Back to docs](curl_path_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_path_c_docs.md)

### `directory`

```

  /* Check for /~/, indicating relative to the user's home directory */
  if((data->conn->handler->protocol & CURLPROTO_SCP) &&
```

[↑ Back to docs](curl_path_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_path_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_path_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_path_c_docs.md)

### `djm`

```
/*
 * Copyright (c) 2001-2004 Damien Miller <djm@openbsd.org>
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `does`

```
      int copyfrom = 3;
      /* Copy a separating '/' if homedir does not end with one */
      len = Curl_dyn_len(&npath);
```

[↑ Back to docs](curl_path_c_docs.md)

### `dynbuf`

```
  size_t working_path_len;
  struct dynbuf npath;
  CURLcode result =
```

[↑ Back to docs](curl_path_c_docs.md)


## E

### `EVENT`

```
 * WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
 * MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
 * ANY ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `End`

```
      }
      if(cp[i] == '\0') {  /* End of string */
        goto fail;
```

[↑ Back to docs](curl_path_c_docs.md)

### `Escaped`

```
      }
      if(cp[i] == '\\') {  /* Escaped characters */
        i++;
```

[↑ Back to docs](curl_path_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `else`

```
  }
  else if((data->conn->handler->protocol & CURLPROTO_SFTP) &&
          (!strcmp("/~", working_path) ||
```

[↑ Back to docs](curl_path_c_docs.md)

### `end`

```
      int copyfrom = 3;
      /* Copy a separating '/' if homedir does not end with one */
      len = Curl_dyn_len(&npath);
```

[↑ Back to docs](curl_path_c_docs.md)

### `endif`

```

#endif /* if SSH is used */

```

[↑ Back to docs](curl_path_c_docs.md)

### `escape`

```
#include "curl_path.h"
#include "escape.h"
#include "memdebug.h"
```

[↑ Back to docs](curl_path_c_docs.md)

### `exists`

```

    /* return pointer to second parameter if it exists */
    *cpp = &cp[i] + strspn(&cp[i], WHITESPACE);
```

[↑ Back to docs](curl_path_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_path_c_docs.md)


## F

### `FITNESS`

```
 * WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
 * MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
 * ANY ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `FOR`

```
 * WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
 * MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
 * ANY ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `FROM`

```
 * ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
 * WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
 * ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `Found`

```
    for(i = 0; i <= strlen(cp); i++) {
      if(cp[i] == quot) {  /* Found quote */
        i++;
```

[↑ Back to docs](curl_path_c_docs.md)

### `fail`

```
      if(cp[i] == '\0') {  /* End of string */
        goto fail;
      }
```

[↑ Back to docs](curl_path_c_docs.md)

### `fee`

```
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
 * ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `figure`

```

/* figure out the path to work with in this particular request */
CURLcode Curl_getworkingpath(struct Curl_easy *data,
```

[↑ Back to docs](curl_path_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_path_c_docs.md)

### `filename`

```

  /* Check for quoted filenames */
  if(*cp == '\"' || *cp == '\'') {
```

[↑ Back to docs](curl_path_c_docs.md)

### `filenames`

```

  /* Check for quoted filenames */
  if(*cp == '\"' || *cp == '\'') {
```

[↑ Back to docs](curl_path_c_docs.md)

### `first`

```
    }
    /* Copy path name up until first "whitespace" */
    result = Curl_dyn_addn(&out, cp, (end - cp));
```

[↑ Back to docs](curl_path_c_docs.md)

### `for`

```

  /* Check for /~/, indicating relative to the user's home directory */
  if((data->conn->handler->protocol & CURLPROTO_SCP) &&
```

[↑ Back to docs](curl_path_c_docs.md)

### `free`

```
    if(Curl_dyn_addn(&npath, &working_path[3], working_path_len - 3)) {
      free(working_path);
      return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](curl_path_c_docs.md)

### `from`

```
      const char *p;
      int copyfrom = 3;
      /* Copy a separating '/' if homedir does not end with one */
```

[↑ Back to docs](curl_path_c_docs.md)

### `function`

```

/* The original get_pathname() function came from OpenSSH sftp.c version
   4.6p1. */
```

[↑ Back to docs](curl_path_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_path_c_docs.md)


## G

### `get_pathname`

```

/* The original get_pathname() function came from OpenSSH sftp.c version
   4.6p1. */
```

[↑ Back to docs](curl_path_c_docs.md)

### `goto`

```
      if(cp[i] == '\0') {  /* End of string */
        goto fail;
      }
```

[↑ Back to docs](curl_path_c_docs.md)

### `granted`

```
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
 * ...
```

[↑ Back to docs](curl_path_c_docs.md)


## H

### `Handling`

```

    /* Handling for relative path - prepend home directory */
    if(cp[0] == '/' && cp[1] == '~' && cp[2] == '/') {
```

[↑ Back to docs](curl_path_c_docs.md)

### `handler`

```
  /* Check for /~/, indicating relative to the user's home directory */
  if((data->conn->handler->protocol & CURLPROTO_SCP) &&
     (working_path_len...
```

[↑ Back to docs](curl_path_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_path_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `hereby`

```
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
 * ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `home`

```
CURLcode Curl_getworkingpath(struct Curl_easy *data,
                             char *homedir,  /* when SFTP is used */
                            ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `homedir`

```
CURLcode Curl_getworkingpath(struct Curl_easy *data,
                             char *homedir,  /* when SFTP is used */
                            ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_path_c_docs.md)


## I

### `IMPLIED`

```
 * THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
 * WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
 * MER...
```

[↑ Back to docs](curl_path_c_docs.md)

### `INCLUDING`

```
 * THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
 * WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
 * MER...
```

[↑ Back to docs](curl_path_c_docs.md)

### `INDIRECT`

```
 * MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
 * ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
 ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `ISC`

```
 *
 * SPDX-License-Identifier: curl AND ISC
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl AND ISC
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `Ignore`

```

  /* Ignore leading whitespace */
  cp += strspn(cp, WHITESPACE);
```

[↑ Back to docs](curl_path_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_path_c_docs.md)

### `indicating`

```

  /* Check for /~/, indicating relative to the user's home directory */
  if((data->conn->handler->protocol & CURLPROTO_SCP) &&
```

[↑ Back to docs](curl_path_c_docs.md)

### `int`

```
      const char *p;
      int copyfrom = 3;
      /* Copy a separating '/' if homedir does not end with one */
```

[↑ Back to docs](curl_path_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_path_c_docs.md)


## L

### `LIABLE`

```
 * WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
 * MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
 * ANY ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `LOSS`

```
 * ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
 * WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
 * ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl AND ISC
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `leading`

```
     (working_path_len > 3) && (!memcmp(working_path, "/~/", 3))) {
    /* It is referenced to the home directory, so strip the leading '/~/' */
    i...
```

[↑ Back to docs](curl_path_c_docs.md)

### `len`

```
  char *working_path;
  size_t working_path_len;
  struct dynbuf npath;
```

[↑ Back to docs](curl_path_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_path_c_docs.md)

### `long`

```

#define MAX_PATHLENGTH 65535 /* arbitrary long */

```

[↑ Back to docs](curl_path_c_docs.md)


## M

### `MAX_PATHLENGTH`

```

#define MAX_PATHLENGTH 65535 /* arbitrary long */

```

[↑ Back to docs](curl_path_c_docs.md)

### `MAX_SSHPATH_LEN`

```

#define MAX_SSHPATH_LEN 100000 /* arbitrary */

```

[↑ Back to docs](curl_path_c_docs.md)

### `MERCHANTABILITY`

```
 * WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
 * MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
 * ANY ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `Miller`

```
/*
 * Copyright (c) 2001-2004 Damien Miller <djm@openbsd.org>
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_path_c_docs.md)

### `memcmp`

```
  if((data->conn->handler->protocol & CURLPROTO_SCP) &&
     (working_path_len > 3) && (!memcmp(working_path, "/~/", 3))) {
    /* It is referenced to...
```

[↑ Back to docs](curl_path_c_docs.md)

### `memdebug`

```
#include "escape.h"
#include "memdebug.h"

```

[↑ Back to docs](curl_path_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_path_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_path_c_docs.md)


## N

### `NEGLIGENCE`

```
 * WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
 * ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
 *...
```

[↑ Back to docs](curl_path_c_docs.md)

### `NULL`

```
  DEBUGASSERT(homedir);
  *path = NULL;
  *cpp = NULL;
```

[↑ Back to docs](curl_path_c_docs.md)

### `name`

```

/* The original get_pathname() function came from OpenSSH sftp.c version
   4.6p1. */
```

[↑ Back to docs](curl_path_c_docs.md)

### `need`

```

  /* new path to switch to in case we need to */
  Curl_dyn_init(&npath, MAX_SSHPATH_LEN);
```

[↑ Back to docs](curl_path_c_docs.md)

### `new`

```

  /* new path to switch to in case we need to */
  Curl_dyn_init(&npath, MAX_SSHPATH_LEN);
```

[↑ Back to docs](curl_path_c_docs.md)

### `not`

```
      int copyfrom = 3;
      /* Copy a separating '/' if homedir does not end with one */
      len = Curl_dyn_len(&npath);
```

[↑ Back to docs](curl_path_c_docs.md)

### `notice`

```
 * purpose with or without fee is hereby granted, provided that the above
 * copyright notice and this permission notice appear in all copies.
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `npath`

```
  size_t working_path_len;
  struct dynbuf npath;
  CURLcode result =
```

[↑ Back to docs](curl_path_c_docs.md)


## O

### `OTHER`

```
 * WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
 * ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
 *...
```

[↑ Back to docs](curl_path_c_docs.md)

### `OUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_path_c_docs.md)

### `OpenSSH`

```

/* The original get_pathname() function came from OpenSSH sftp.c version
   4.6p1. */
```

[↑ Back to docs](curl_path_c_docs.md)

### `one`

```
      int copyfrom = 3;
      /* Copy a separating '/' if homedir does not end with one */
      len = Curl_dyn_len(&npath);
```

[↑ Back to docs](curl_path_c_docs.md)

### `openbsd`

```
/*
 * Copyright (c) 2001-2004 Damien Miller <djm@openbsd.org>
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_path_c_docs.md)

### `org`

```
/*
 * Copyright (c) 2001-2004 Damien Miller <djm@openbsd.org>
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `original`

```

/* The original get_pathname() function came from OpenSSH sftp.c version
   4.6p1. */
```

[↑ Back to docs](curl_path_c_docs.md)

### `out`

```

/* figure out the path to work with in this particular request */
CURLcode Curl_getworkingpath(struct Curl_easy *data,
```

[↑ Back to docs](curl_path_c_docs.md)


## P

### `PERFORMANCE`

```
 * ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
 * OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.
 */
```

[↑ Back to docs](curl_path_c_docs.md)

### `PROFITS`

```
 * ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
 * WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
 * ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `PROVIDED`

```
 *
 * THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
 * WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
```

[↑ Back to docs](curl_path_c_docs.md)

### `Permission`

```
 *
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
```

[↑ Back to docs](curl_path_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `parameter`

```

    /* return pointer to second parameter if it exists */
    *cpp = &cp[i] + strspn(&cp[i], WHITESPACE);
```

[↑ Back to docs](curl_path_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_path_c_docs.md)

### `particular`

```

/* figure out the path to work with in this particular request */
CURLcode Curl_getworkingpath(struct Curl_easy *data,
```

[↑ Back to docs](curl_path_c_docs.md)

### `path`

```
#include "curl_memory.h"
#include "curl_path.h"
#include "escape.h"
```

[↑ Back to docs](curl_path_c_docs.md)

### `permission`

```
 * purpose with or without fee is hereby granted, provided that the above
 * copyright notice and this permission notice appear in all copies.
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_path_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_path_c_docs.md)

### `pointer`

```

    /* store the pointer for the caller to receive */
    *path = Curl_dyn_ptr(&npath);
```

[↑ Back to docs](curl_path_c_docs.md)

### `prepend`

```

    /* Handling for relative path - prepend home directory */
    if(cp[0] == '/' && cp[1] == '~' && cp[2] == '/') {
```

[↑ Back to docs](curl_path_c_docs.md)

### `protocol`

```
  /* Check for /~/, indicating relative to the user's home directory */
  if((data->conn->handler->protocol & CURLPROTO_SCP) &&
     (working_path_len...
```

[↑ Back to docs](curl_path_c_docs.md)

### `provided`

```
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
 * ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_path_c_docs.md)

### `purpose`

```
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
 * ...
```

[↑ Back to docs](curl_path_c_docs.md)


## Q

### `quot`

```
  const char *cp = *cpp, *end;
  char quot;
  unsigned int i;
```

[↑ Back to docs](curl_path_c_docs.md)

### `quote`

```

  /* Check for quoted filenames */
  if(*cp == '\"' || *cp == '\'') {
```

[↑ Back to docs](curl_path_c_docs.md)

### `quoted`

```

  /* Check for quoted filenames */
  if(*cp == '\"' || *cp == '\'') {
```

[↑ Back to docs](curl_path_c_docs.md)


## R

### `REGARD`

```
 * THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
 * WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
 * MER...
```

[↑ Back to docs](curl_path_c_docs.md)

### `REJECT_ZERO`

```
    Curl_urldecode(data->state.up.path, 0, &working_path,
                   &working_path_len, REJECT_ZERO);
  if(result)
```

[↑ Back to docs](curl_path_c_docs.md)

### `RESULTING`

```
 * ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
 * WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
 * ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `Read`

```
  else {
    /* Read to end of filename - either to whitespace or terminator */
    end = strpbrk(cp, WHITESPACE);
```

[↑ Back to docs](curl_path_c_docs.md)

### `real`

```
                             char **path) /* returns the  allocated
                                             real path to work with */
{
```

[↑ Back to docs](curl_path_c_docs.md)

### `receive`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_path_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_path_c_docs.md)

### `referenced`

```
     (working_path_len > 3) && (!memcmp(working_path, "/~/", 3))) {
    /* It is referenced to the home directory, so strip the leading '/~/' */
    i...
```

[↑ Back to docs](curl_path_c_docs.md)

### `relative`

```

  /* Check for /~/, indicating relative to the user's home directory */
  if((data->conn->handler->protocol & CURLPROTO_SCP) &&
```

[↑ Back to docs](curl_path_c_docs.md)

### `request`

```

/* figure out the path to work with in this particular request */
CURLcode Curl_getworkingpath(struct Curl_easy *data,
```

[↑ Back to docs](curl_path_c_docs.md)

### `result`

```
  struct dynbuf npath;
  CURLcode result =
    Curl_urldecode(data->state.up.path, 0, &working_path,
```

[↑ Back to docs](curl_path_c_docs.md)

### `return`

```
                             char *homedir,  /* when SFTP is used */
                             char **path) /* returns the  allocated
             ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `returns`

```
                             char *homedir,  /* when SFTP is used */
                             char **path) /* returns the  allocated
             ...
```

[↑ Back to docs](curl_path_c_docs.md)


## S

### `SFTP`

```
CURLcode Curl_getworkingpath(struct Curl_easy *data,
                             char *homedir,  /* when SFTP is used */
                            ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `SHALL`

```
 * WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
 * MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
 * ANY ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `SOFTWARE`

```
 *
 * THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
 * WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
```

[↑ Back to docs](curl_path_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl AND ISC
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `SPECIAL`

```
 * MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
 * ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
 ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `SSH`

```

#if defined(USE_SSH)

```

[↑ Back to docs](curl_path_c_docs.md)

### `Search`

```

    /* Search for terminating quote, unescape some chars */
    for(i = 0; i <= strlen(cp); i++) {
```

[↑ Back to docs](curl_path_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_path_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `second`

```

    /* return pointer to second parameter if it exists */
    *cpp = &cp[i] + strspn(&cp[i], WHITESPACE);
```

[↑ Back to docs](curl_path_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_path_c_docs.md)

### `separating`

```
      int copyfrom = 3;
      /* Copy a separating '/' if homedir does not end with one */
      len = Curl_dyn_len(&npath);
```

[↑ Back to docs](curl_path_c_docs.md)

### `sftp`

```

/* The original get_pathname() function came from OpenSSH sftp.c version
   4.6p1. */
```

[↑ Back to docs](curl_path_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_path_c_docs.md)

### `size_t`

```
  char *working_path;
  size_t working_path_len;
  struct dynbuf npath;
```

[↑ Back to docs](curl_path_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_path_c_docs.md)

### `some`

```

    /* Search for terminating quote, unescape some chars */
    for(i = 0; i <= strlen(cp); i++) {
```

[↑ Back to docs](curl_path_c_docs.md)

### `state`

```
  CURLcode result =
    Curl_urldecode(data->state.up.path, 0, &working_path,
                   &working_path_len, REJECT_ZERO);
```

[↑ Back to docs](curl_path_c_docs.md)

### `static`

```
  unsigned int i;
  static const char WHITESPACE[] = " \t\r\n";
  struct dynbuf out;
```

[↑ Back to docs](curl_path_c_docs.md)

### `store`

```

    /* store the pointer for the caller to receive */
    *path = Curl_dyn_ptr(&npath);
```

[↑ Back to docs](curl_path_c_docs.md)

### `strchr`

```
    if(!end)
      end = strchr(cp, '\0');

```

[↑ Back to docs](curl_path_c_docs.md)

### `strcmp`

```
  else if((data->conn->handler->protocol & CURLPROTO_SFTP) &&
          (!strcmp("/~", working_path) ||
           ((working_path_len > 2) && !memcmp(...
```

[↑ Back to docs](curl_path_c_docs.md)

### `string`

```
      }
      if(cp[i] == '\0') {  /* End of string */
        goto fail;
```

[↑ Back to docs](curl_path_c_docs.md)

### `strip`

```
     (working_path_len > 3) && (!memcmp(working_path, "/~/", 3))) {
    /* It is referenced to the home directory, so strip the leading '/~/' */
    i...
```

[↑ Back to docs](curl_path_c_docs.md)

### `strlen`

```
    /* Search for terminating quote, unescape some chars */
    for(i = 0; i <= strlen(cp); i++) {
      if(cp[i] == quot) {  /* Found quote */
```

[↑ Back to docs](curl_path_c_docs.md)

### `strpbrk`

```
    /* Read to end of filename - either to whitespace or terminator */
    end = strpbrk(cp, WHITESPACE);
    if(!end)
```

[↑ Back to docs](curl_path_c_docs.md)

### `strspn`

```
  /* Ignore leading whitespace */
  cp += strspn(cp, WHITESPACE);

```

[↑ Back to docs](curl_path_c_docs.md)

### `struct`

```
/* figure out the path to work with in this particular request */
CURLcode Curl_getworkingpath(struct Curl_easy *data,
                             ch...
```

[↑ Back to docs](curl_path_c_docs.md)

### `switch`

```

  /* new path to switch to in case we need to */
  Curl_dyn_init(&npath, MAX_SSHPATH_LEN);
```

[↑ Back to docs](curl_path_c_docs.md)


## T

### `THE`

```
 *
 * THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
 * WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
```

[↑ Back to docs](curl_path_c_docs.md)

### `THIS`

```
 * THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
 * WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
 * MER...
```

[↑ Back to docs](curl_path_c_docs.md)

### `TORTIOUS`

```
 * WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
 * ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
 *...
```

[↑ Back to docs](curl_path_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_path_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_path_c_docs.md)

### `terminating`

```

    /* Search for terminating quote, unescape some chars */
    for(i = 0; i <= strlen(cp); i++) {
```

[↑ Back to docs](curl_path_c_docs.md)

### `terminator`

```
  else {
    /* Read to end of filename - either to whitespace or terminator */
    end = strpbrk(cp, WHITESPACE);
```

[↑ Back to docs](curl_path_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_path_c_docs.md)

### `that`

```
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
 * ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_path_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_path_c_docs.md)


## U

### `USE`

```

#if defined(USE_SSH)

```

[↑ Back to docs](curl_path_c_docs.md)

### `USE_SSH`

```

#if defined(USE_SSH)

```

[↑ Back to docs](curl_path_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_path_c_docs.md)

### `unescape`

```

    /* Search for terminating quote, unescape some chars */
    for(i = 0; i <= strlen(cp); i++) {
```

[↑ Back to docs](curl_path_c_docs.md)

### `unsigned`

```
  char quot;
  unsigned int i;
  static const char WHITESPACE[] = " \t\r\n";
```

[↑ Back to docs](curl_path_c_docs.md)

### `until`

```
    }
    /* Copy path name up until first "whitespace" */
    result = Curl_dyn_addn(&out, cp, (end - cp));
```

[↑ Back to docs](curl_path_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_path_c_docs.md)

### `used`

```
CURLcode Curl_getworkingpath(struct Curl_easy *data,
                             char *homedir,  /* when SFTP is used */
                            ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `user`

```

  /* Check for /~/, indicating relative to the user's home directory */
  if((data->conn->handler->protocol & CURLPROTO_SCP) &&
```

[↑ Back to docs](curl_path_c_docs.md)


## V

### `version`

```

/* The original get_pathname() function came from OpenSSH sftp.c version
   4.6p1. */
```

[↑ Back to docs](curl_path_c_docs.md)


## W

### `WARRANTIES`

```
 *
 * THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
 * WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
```

[↑ Back to docs](curl_path_c_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_path_c_docs.md)

### `WHATSOEVER`

```
 * ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
 * WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
 * ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `WHETHER`

```
 * ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
 * WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
 * ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `WHITESPACE`

```
  unsigned int i;
  static const char WHITESPACE[] = " \t\r\n";
  struct dynbuf out;
```

[↑ Back to docs](curl_path_c_docs.md)

### `WITH`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_path_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_path_c_docs.md)

### `when`

```
CURLcode Curl_getworkingpath(struct Curl_easy *data,
                             char *homedir,  /* when SFTP is used */
                            ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_path_c_docs.md)

### `whitespace`

```

  /* Ignore leading whitespace */
  cp += strspn(cp, WHITESPACE);
```

[↑ Back to docs](curl_path_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_path_c_docs.md)

### `with`

```

/* figure out the path to work with in this particular request */
CURLcode Curl_getworkingpath(struct Curl_easy *data,
```

[↑ Back to docs](curl_path_c_docs.md)

### `without`

```
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
 * ...
```

[↑ Back to docs](curl_path_c_docs.md)

### `work`

```

/* figure out the path to work with in this particular request */
CURLcode Curl_getworkingpath(struct Curl_easy *data,
```

[↑ Back to docs](curl_path_c_docs.md)

### `working_path`

```
{
  char *working_path;
  size_t working_path_len;
```

[↑ Back to docs](curl_path_c_docs.md)

### `working_path_len`

```
  char *working_path;
  size_t working_path_len;
  struct dynbuf npath;
```

[↑ Back to docs](curl_path_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_path_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_path_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
