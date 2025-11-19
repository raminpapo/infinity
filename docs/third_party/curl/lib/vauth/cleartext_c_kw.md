# Keywords Index: cleartext.c

**Source:** `third_party/curl/lib/vauth/cleartext.c`
**Total Keywords:** 153

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cleartext_c_docs.md)

### `already`

```
 *
 * This is used to generate an already encoded PLAIN message ready
 * for sending to the recipient.
```

[↑ Back to docs](cleartext_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cleartext_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cleartext_c_docs.md)

### `authcid`

```
 * authzid [in]     - The authorization identity.
 * authcid [in]     - The authentication identity.
 * passwd  [in]     - The password.
```

[↑ Back to docs](cleartext_c_docs.md)

### `authentication`

```
 *
 * RFC4616 PLAIN authentication
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
```

[↑ Back to docs](cleartext_c_docs.md)

### `authorization`

```
 *
 * authzid [in]     - The authorization identity.
 * authcid [in]     - The authentication identity.
```

[↑ Back to docs](cleartext_c_docs.md)

### `authzid`

```
 *
 * authzid [in]     - The authorization identity.
 * authcid [in]     - The authentication identity.
```

[↑ Back to docs](cleartext_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cleartext_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cleartext_c_docs.md)

### `binary`

```

  /* Compute binary message length. Check for overflows. */
  if((zlen > SIZE_T_MAX/4) || (clen > SIZE_T_MAX/4) ||
```

[↑ Back to docs](cleartext_c_docs.md)

### `bufref`

```
                                        const char *passwd,
                                        struct bufref *out)
{
```

[↑ Back to docs](cleartext_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cleartext_c_docs.md)

### `CURLE_OK`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](cleartext_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
     (plen > (SIZE_T_MAX/2 - 2)))
    return CURLE_OUT_OF_MEMORY;
  plainlen = zlen + clen + plen + 2;
```

[↑ Back to docs](cleartext_c_docs.md)

### `CURL_DISABLE_IMAP`

```

#if !defined(CURL_DISABLE_IMAP) || !defined(CURL_DISABLE_SMTP) ||       \
  !defined(CURL_DISABLE_POP3) || \
```

[↑ Back to docs](cleartext_c_docs.md)

### `CURL_DISABLE_LDAP`

```
  !defined(CURL_DISABLE_POP3) || \
  (!defined(CURL_DISABLE_LDAP) && defined(USE_OPENLDAP))

```

[↑ Back to docs](cleartext_c_docs.md)

### `CURL_DISABLE_POP3`

```
#if !defined(CURL_DISABLE_IMAP) || !defined(CURL_DISABLE_SMTP) ||       \
  !defined(CURL_DISABLE_POP3) || \
  (!defined(CURL_DISABLE_LDAP) && defined...
```

[↑ Back to docs](cleartext_c_docs.md)

### `CURL_DISABLE_SMTP`

```

#if !defined(CURL_DISABLE_IMAP) || !defined(CURL_DISABLE_SMTP) ||       \
  !defined(CURL_DISABLE_POP3) || \
```

[↑ Back to docs](cleartext_c_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_auth_create_plain_message(const char *authzid,
                                        const char *authcid,
```

[↑ Back to docs](cleartext_c_docs.md)

### `Calculate`

```

  /* Calculate the reply */
  if(zlen)
```

[↑ Back to docs](cleartext_c_docs.md)

### `Check`

```

  /* Compute binary message length. Check for overflows. */
  if((zlen > SIZE_T_MAX/4) || (clen > SIZE_T_MAX/4) ||
```

[↑ Back to docs](cleartext_c_docs.md)

### `Compute`

```

  /* Compute binary message length. Check for overflows. */
  if((zlen > SIZE_T_MAX/4) || (clen > SIZE_T_MAX/4) ||
```

[↑ Back to docs](cleartext_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `Curl_auth_create_external_message`

```
/*
 * Curl_auth_create_external_message()
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `Curl_auth_create_login_message`

```
/*
 * Curl_auth_create_login_message()
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `Curl_auth_create_plain_message`

```
/*
 * Curl_auth_create_plain_message()
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `Curl_bufref_set`

```
  plainauth[plainlen] = '\0';
  Curl_bufref_set(out, plainauth, plainlen, curl_free);
  return CURLE_OK;
```

[↑ Back to docs](cleartext_c_docs.md)

### `char`

```
 */
CURLcode Curl_auth_create_plain_message(const char *authzid,
                                        const char *authcid,
```

[↑ Back to docs](cleartext_c_docs.md)

### `clen`

```
  size_t zlen;
  size_t clen;
  size_t plen;
```

[↑ Back to docs](cleartext_c_docs.md)

### `const`

```
 */
CURLcode Curl_auth_create_plain_message(const char *authzid,
                                        const char *authcid,
```

[↑ Back to docs](cleartext_c_docs.md)

### `containing`

```
 *
 * This is used to generate an already encoded LOGIN message containing the
 * username or password ready for sending to the recipient.
```

[↑ Back to docs](cleartext_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cleartext_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `curl_free`

```
  plainauth[plainlen] = '\0';
  Curl_bufref_set(out, plainauth, plainlen, curl_free);
  return CURLE_OK;
```

[↑ Back to docs](cleartext_c_docs.md)

### `curl_memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](cleartext_c_docs.md)

### `curl_printf`

```
#include "sendf.h"
#include "curl_printf.h"

```

[↑ Back to docs](cleartext_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](cleartext_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `Draft`

```
 * RFC4616 PLAIN authentication
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_IMAP) || !defined(CURL_DISABLE_SMTP) ||       \
  !defined(CURL_DISABLE_POP3) || \
```

[↑ Back to docs](cleartext_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cleartext_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cleartext_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cleartext_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cleartext_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `draft`

```
 * RFC4616 PLAIN authentication
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
 *
```

[↑ Back to docs](cleartext_c_docs.md)


## E

### `EXTERNAL`

```
 *
 * This is used to generate an already encoded EXTERNAL message containing
 * the username ready for sending to the recipient.
```

[↑ Back to docs](cleartext_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `encoded`

```
 *
 * This is used to generate an already encoded PLAIN message ready
 * for sending to the recipient.
```

[↑ Back to docs](cleartext_c_docs.md)

### `endif`

```

#endif /* if no users */

```

[↑ Back to docs](cleartext_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cleartext_c_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cleartext_c_docs.md)

### `files`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](cleartext_c_docs.md)

### `for`

```
 * This is used to generate an already encoded PLAIN message ready
 * for sending to the recipient.
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `formatting`

```
{
  /* This is the same formatting as the login message */
  Curl_auth_create_login_message(user, out);
```

[↑ Back to docs](cleartext_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cleartext_c_docs.md)


## G

### `generate`

```
 *
 * This is used to generate an already encoded PLAIN message ready
 * for sending to the recipient.
```

[↑ Back to docs](cleartext_c_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cleartext_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cleartext_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `identity`

```
 *
 * authzid [in]     - The authorization identity.
 * authcid [in]     - The authentication identity.
```

[↑ Back to docs](cleartext_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](cleartext_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cleartext_c_docs.md)


## L

### `LOGIN`

```
 * RFC4616 PLAIN authentication
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `last`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](cleartext_c_docs.md)

### `length`

```

  /* Compute binary message length. Check for overflows. */
  if((zlen > SIZE_T_MAX/4) || (clen > SIZE_T_MAX/4) ||
```

[↑ Back to docs](cleartext_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cleartext_c_docs.md)

### `login`

```
 * RFC4616 PLAIN authentication
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
 *
```

[↑ Back to docs](cleartext_c_docs.md)


## M

### `Mechanism`

```
 * RFC4616 PLAIN authentication
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `malloc`

```

  plainauth = malloc(plainlen + 1);
  if(!plainauth)
```

[↑ Back to docs](cleartext_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cleartext_c_docs.md)

### `memcpy`

```
  if(zlen)
    memcpy(plainauth, authzid, zlen);
  plainauth[zlen] = '\0';
```

[↑ Back to docs](cleartext_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](cleartext_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cleartext_c_docs.md)

### `message`

```
/*
 * Curl_auth_create_plain_message()
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cleartext_c_docs.md)

### `murchison`

```
 * RFC4616 PLAIN authentication
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
 *
```

[↑ Back to docs](cleartext_c_docs.md)


## N

### `NULL`

```

  zlen = (authzid == NULL ? 0 : strlen(authzid));
  clen = strlen(authcid);
```

[↑ Back to docs](cleartext_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cleartext_c_docs.md)

### `out`

```
 * passwd  [in]     - The password.
 * out     [out]    - The result storage.
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `overflows`

```

  /* Compute binary message length. Check for overflows. */
  if((zlen > SIZE_T_MAX/4) || (clen > SIZE_T_MAX/4) ||
```

[↑ Back to docs](cleartext_c_docs.md)


## P

### `PLAIN`

```
 *
 * RFC4616 PLAIN authentication
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
```

[↑ Back to docs](cleartext_c_docs.md)

### `Parameters`

```
 *
 * Parameters:
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](cleartext_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cleartext_c_docs.md)

### `passwd`

```
 * authcid [in]     - The authentication identity.
 * passwd  [in]     - The password.
 * out     [out]    - The result storage.
```

[↑ Back to docs](cleartext_c_docs.md)

### `password`

```
 * authcid [in]     - The authentication identity.
 * passwd  [in]     - The password.
 * out     [out]    - The result storage.
```

[↑ Back to docs](cleartext_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cleartext_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cleartext_c_docs.md)

### `plainauth`

```
{
  char *plainauth;
  size_t plainlen;
```

[↑ Back to docs](cleartext_c_docs.md)

### `plainlen`

```
  char *plainauth;
  size_t plainlen;
  size_t zlen;
```

[↑ Back to docs](cleartext_c_docs.md)

### `plen`

```
  size_t clen;
  size_t plen;

```

[↑ Back to docs](cleartext_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cleartext_c_docs.md)


## R

### `RFC4616`

```
 *
 * RFC4616 PLAIN authentication
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
```

[↑ Back to docs](cleartext_c_docs.md)

### `Returns`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](cleartext_c_docs.md)

### `ready`

```
 *
 * This is used to generate an already encoded PLAIN message ready
 * for sending to the recipient.
```

[↑ Back to docs](cleartext_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cleartext_c_docs.md)

### `recipient`

```
 * This is used to generate an already encoded PLAIN message ready
 * for sending to the recipient.
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `reply`

```

  /* Calculate the reply */
  if(zlen)
```

[↑ Back to docs](cleartext_c_docs.md)

### `result`

```
 * passwd  [in]     - The password.
 * out     [out]    - The result storage.
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `return`

```
     (plen > (SIZE_T_MAX/2 - 2)))
    return CURLE_OUT_OF_MEMORY;
  plainlen = zlen + clen + plen + 2;
```

[↑ Back to docs](cleartext_c_docs.md)


## S

### `SASL`

```
 * RFC4616 PLAIN authentication
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `SIZE_T_MAX`

```
  /* Compute binary message length. Check for overflows. */
  if((zlen > SIZE_T_MAX/4) || (clen > SIZE_T_MAX/4) ||
     (plen > (SIZE_T_MAX/2 - 2)))
```

[↑ Back to docs](cleartext_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cleartext_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `same`

```
{
  /* This is the same formatting as the login message */
  Curl_auth_create_login_message(user, out);
```

[↑ Back to docs](cleartext_c_docs.md)

### `sasl`

```
 * RFC4616 PLAIN authentication
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cleartext_c_docs.md)

### `sendf`

```
#include "strtok.h"
#include "sendf.h"
#include "curl_printf.h"
```

[↑ Back to docs](cleartext_c_docs.md)

### `sending`

```
 * This is used to generate an already encoded PLAIN message ready
 * for sending to the recipient.
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cleartext_c_docs.md)

### `size_t`

```
  char *plainauth;
  size_t plainlen;
  size_t zlen;
```

[↑ Back to docs](cleartext_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cleartext_c_docs.md)

### `storage`

```
 * passwd  [in]     - The password.
 * out     [out]    - The result storage.
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `strlen`

```

  zlen = (authzid == NULL ? 0 : strlen(authzid));
  clen = strlen(authcid);
```

[↑ Back to docs](cleartext_c_docs.md)

### `strtok`

```
#include "warnless.h"
#include "strtok.h"
#include "sendf.h"
```

[↑ Back to docs](cleartext_c_docs.md)

### `struct`

```
                                        const char *passwd,
                                        struct bufref *out)
{
```

[↑ Back to docs](cleartext_c_docs.md)

### `success`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](cleartext_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cleartext_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cleartext_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cleartext_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cleartext_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cleartext_c_docs.md)

### `txt`

```
 * RFC4616 PLAIN authentication
 * Draft   LOGIN SASL Mechanism <draft-murchison-sasl-login-00.txt>
 *
```

[↑ Back to docs](cleartext_c_docs.md)


## U

### `USE_OPENLDAP`

```
  !defined(CURL_DISABLE_POP3) || \
  (!defined(CURL_DISABLE_LDAP) && defined(USE_OPENLDAP))

```

[↑ Back to docs](cleartext_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `urldata`

```
#include <curl/curl.h>
#include "urldata.h"

```

[↑ Back to docs](cleartext_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cleartext_c_docs.md)

### `used`

```
 *
 * This is used to generate an already encoded PLAIN message ready
 * for sending to the recipient.
```

[↑ Back to docs](cleartext_c_docs.md)

### `user`

```
 * This is used to generate an already encoded LOGIN message containing the
 * username or password ready for sending to the recipient.
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `username`

```
 * This is used to generate an already encoded LOGIN message containing the
 * username or password ready for sending to the recipient.
 *
```

[↑ Back to docs](cleartext_c_docs.md)

### `users`

```

#endif /* if no users */

```

[↑ Back to docs](cleartext_c_docs.md)


## V

### `valuep`

```
 *
 * valuep  [in]     - The username or user's password.
 * out     [out]    - The result storage.
```

[↑ Back to docs](cleartext_c_docs.md)

### `vauth`

```

#include "vauth/vauth.h"
#include "warnless.h"
```

[↑ Back to docs](cleartext_c_docs.md)

### `void`

```
 *
 * Returns void.
 */
```

[↑ Back to docs](cleartext_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cleartext_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cleartext_c_docs.md)

### `warnless`

```
#include "vauth/vauth.h"
#include "warnless.h"
#include "strtok.h"
```

[↑ Back to docs](cleartext_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cleartext_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cleartext_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cleartext_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cleartext_c_docs.md)


## Z

### `zlen`

```
  size_t plainlen;
  size_t zlen;
  size_t clen;
```

[↑ Back to docs](cleartext_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
