# Keywords Index: oauth2.c

**Source:** `third_party/curl/lib/vauth/oauth2.c`
**Total Keywords:** 128

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](oauth2_c_docs.md)

### `Authorization`

```
 *
 * RFC6749 OAuth 2.0 Authorization Framework
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](oauth2_c_docs.md)

### `aprintf`

```
  if(port == 0 || port == 80)
    oauth = aprintf("n,a=%s,\1host=%s\1auth=Bearer %s\1\1", user, host,
                    bearer);
```

[↑ Back to docs](oauth2_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](oauth2_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](oauth2_c_docs.md)


## B

### `Bearer`

```
  if(port == 0 || port == 80)
    oauth = aprintf("n,a=%s,\1host=%s\1auth=Bearer %s\1\1", user, host,
                    bearer);
```

[↑ Back to docs](oauth2_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](oauth2_c_docs.md)

### `bearer`

```
/*
 * Curl_auth_create_oauth_bearer_message()
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `bufref`

```
                                               const char *bearer,
                                               struct bufref *out)
{
```

[↑ Back to docs](oauth2_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](oauth2_c_docs.md)

### `CURLE_OK`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](oauth2_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!oauth)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](oauth2_c_docs.md)

### `CURL_DISABLE_IMAP`

```

#if !defined(CURL_DISABLE_IMAP) || !defined(CURL_DISABLE_SMTP) || \
  !defined(CURL_DISABLE_POP3) || \
```

[↑ Back to docs](oauth2_c_docs.md)

### `CURL_DISABLE_LDAP`

```
  !defined(CURL_DISABLE_POP3) || \
  (!defined(CURL_DISABLE_LDAP) && defined(USE_OPENLDAP))

```

[↑ Back to docs](oauth2_c_docs.md)

### `CURL_DISABLE_POP3`

```
#if !defined(CURL_DISABLE_IMAP) || !defined(CURL_DISABLE_SMTP) || \
  !defined(CURL_DISABLE_POP3) || \
  (!defined(CURL_DISABLE_LDAP) && defined(USE_O...
```

[↑ Back to docs](oauth2_c_docs.md)

### `CURL_DISABLE_SMTP`

```

#if !defined(CURL_DISABLE_IMAP) || !defined(CURL_DISABLE_SMTP) || \
  !defined(CURL_DISABLE_POP3) || \
```

[↑ Back to docs](oauth2_c_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_auth_create_oauth_bearer_message(const char *user,
                                               const char *host,
```

[↑ Back to docs](oauth2_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `Curl_auth_create_oauth_bearer_message`

```
/*
 * Curl_auth_create_oauth_bearer_message()
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `Curl_auth_create_xoauth_bearer_message`

```
/*
 * Curl_auth_create_xoauth_bearer_message()
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `Curl_bufref_set`

```

  Curl_bufref_set(out, oauth, strlen(oauth), curl_free);
  return CURLE_OK;
```

[↑ Back to docs](oauth2_c_docs.md)

### `char`

```
 */
CURLcode Curl_auth_create_oauth_bearer_message(const char *user,
                                               const char *host,
```

[↑ Back to docs](oauth2_c_docs.md)

### `const`

```
 */
CURLcode Curl_auth_create_oauth_bearer_message(const char *user,
                                               const char *host,
```

[↑ Back to docs](oauth2_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](oauth2_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `curl_free`

```

  Curl_bufref_set(out, oauth, strlen(oauth), curl_free);
  return CURLE_OK;
```

[↑ Back to docs](oauth2_c_docs.md)

### `curl_memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](oauth2_c_docs.md)

### `curl_printf`

```
#include "warnless.h"
#include "curl_printf.h"

```

[↑ Back to docs](oauth2_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](oauth2_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_IMAP) || !defined(CURL_DISABLE_SMTP) || \
  !defined(CURL_DISABLE_POP3) || \
```

[↑ Back to docs](oauth2_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](oauth2_c_docs.md)

### `disabled`

```
}
#endif /* disabled, no users */

```

[↑ Back to docs](oauth2_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](oauth2_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](oauth2_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](oauth2_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](oauth2_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `else`

```
                    bearer);
  else
    oauth = aprintf("n,a=%s,\1host=%s\1port=%ld\1auth=Bearer %s\1\1", user,
```

[↑ Back to docs](oauth2_c_docs.md)

### `endif`

```
}
#endif /* disabled, no users */

```

[↑ Back to docs](oauth2_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](oauth2_c_docs.md)


## F

### `Framework`

```
 *
 * RFC6749 OAuth 2.0 Authorization Framework
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](oauth2_c_docs.md)

### `files`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](oauth2_c_docs.md)

### `for`

```
 *
 * This is used to generate an OAuth 2.0 message ready for sending to the
 * recipient.
```

[↑ Back to docs](oauth2_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](oauth2_c_docs.md)


## G

### `Generate`

```

  /* Generate the message */
  if(port == 0 || port == 80)
```

[↑ Back to docs](oauth2_c_docs.md)

### `generate`

```
 *
 * This is used to generate an OAuth 2.0 message ready for sending to the
 * recipient.
```

[↑ Back to docs](oauth2_c_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](oauth2_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `host`

```
 * user[in]         - The username.
 * host[in]         - The hostname.
 * port[in]         - The port(when not Port 80).
```

[↑ Back to docs](oauth2_c_docs.md)

### `hostname`

```
 * user[in]         - The username.
 * host[in]         - The hostname.
 * port[in]         - The port(when not Port 80).
```

[↑ Back to docs](oauth2_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](oauth2_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](oauth2_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](oauth2_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `last`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](oauth2_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](oauth2_c_docs.md)

### `long`

```
                                               const char *host,
                                               const long port,
                     ...
```

[↑ Back to docs](oauth2_c_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](oauth2_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](oauth2_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](oauth2_c_docs.md)

### `message`

```
/*
 * Curl_auth_create_oauth_bearer_message()
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](oauth2_c_docs.md)


## N

### `not`

```
 * host[in]         - The hostname.
 * port[in]         - The port(when not Port 80).
 * bearer[in]       - The bearer token.
```

[↑ Back to docs](oauth2_c_docs.md)


## O

### `OAuth`

```
 *
 * RFC6749 OAuth 2.0 Authorization Framework
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `oauth`

```
/*
 * Curl_auth_create_oauth_bearer_message()
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](oauth2_c_docs.md)

### `out`

```
 * bearer[in]       - The bearer token.
 * out[out]         - The result storage.
 *
```

[↑ Back to docs](oauth2_c_docs.md)


## P

### `Parameters`

```
 *
 * Parameters:
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `Port`

```
 * host[in]         - The hostname.
 * port[in]         - The port(when not Port 80).
 * bearer[in]       - The bearer token.
```

[↑ Back to docs](oauth2_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](oauth2_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](oauth2_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](oauth2_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](oauth2_c_docs.md)

### `port`

```
 * host[in]         - The hostname.
 * port[in]         - The port(when not Port 80).
 * bearer[in]       - The bearer token.
```

[↑ Back to docs](oauth2_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](oauth2_c_docs.md)


## R

### `RFC6749`

```
 *
 * RFC6749 OAuth 2.0 Authorization Framework
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `Returns`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](oauth2_c_docs.md)

### `ready`

```
 *
 * This is used to generate an OAuth 2.0 message ready for sending to the
 * recipient.
```

[↑ Back to docs](oauth2_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](oauth2_c_docs.md)

### `recipient`

```
 * This is used to generate an OAuth 2.0 message ready for sending to the
 * recipient.
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `result`

```
 * bearer[in]       - The bearer token.
 * out[out]         - The result storage.
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `return`

```
  if(!oauth)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](oauth2_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](oauth2_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](oauth2_c_docs.md)

### `sending`

```
 *
 * This is used to generate an OAuth 2.0 message ready for sending to the
 * recipient.
```

[↑ Back to docs](oauth2_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](oauth2_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](oauth2_c_docs.md)

### `storage`

```
 * bearer[in]       - The bearer token.
 * out[out]         - The result storage.
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `strlen`

```

  Curl_bufref_set(out, oauth, strlen(oauth), curl_free);
  return CURLE_OK;
```

[↑ Back to docs](oauth2_c_docs.md)

### `struct`

```
                                               const char *bearer,
                                               struct bufref *out)
{
```

[↑ Back to docs](oauth2_c_docs.md)

### `success`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](oauth2_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](oauth2_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](oauth2_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](oauth2_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](oauth2_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](oauth2_c_docs.md)

### `token`

```
 * port[in]         - The port(when not Port 80).
 * bearer[in]       - The bearer token.
 * out[out]         - The result storage.
```

[↑ Back to docs](oauth2_c_docs.md)


## U

### `USE_OPENLDAP`

```
  !defined(CURL_DISABLE_POP3) || \
  (!defined(CURL_DISABLE_LDAP) && defined(USE_OPENLDAP))

```

[↑ Back to docs](oauth2_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](oauth2_c_docs.md)

### `urldata`

```
#include <curl/curl.h>
#include "urldata.h"

```

[↑ Back to docs](oauth2_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](oauth2_c_docs.md)

### `used`

```
 *
 * This is used to generate an OAuth 2.0 message ready for sending to the
 * recipient.
```

[↑ Back to docs](oauth2_c_docs.md)

### `user`

```
 *
 * user[in]         - The username.
 * host[in]         - The hostname.
```

[↑ Back to docs](oauth2_c_docs.md)

### `username`

```
 *
 * user[in]         - The username.
 * host[in]         - The hostname.
```

[↑ Back to docs](oauth2_c_docs.md)

### `users`

```
}
#endif /* disabled, no users */

```

[↑ Back to docs](oauth2_c_docs.md)


## V

### `vauth`

```

#include "vauth/vauth.h"
#include "warnless.h"
```

[↑ Back to docs](oauth2_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](oauth2_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](oauth2_c_docs.md)

### `warnless`

```
#include "vauth/vauth.h"
#include "warnless.h"
#include "curl_printf.h"
```

[↑ Back to docs](oauth2_c_docs.md)

### `when`

```
 * host[in]         - The hostname.
 * port[in]         - The port(when not Port 80).
 * bearer[in]       - The bearer token.
```

[↑ Back to docs](oauth2_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](oauth2_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](oauth2_c_docs.md)


## X

### `XOAuth`

```
 *
 * This is used to generate a XOAuth 2.0 message ready for * sending to the
 * recipient.
```

[↑ Back to docs](oauth2_c_docs.md)

### `xoauth`

```
/*
 * Curl_auth_create_xoauth_bearer_message()
 *
```

[↑ Back to docs](oauth2_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](oauth2_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](oauth2_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
