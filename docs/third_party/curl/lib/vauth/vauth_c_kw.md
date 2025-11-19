# Keywords Index: vauth.c

**Source:** `third_party/curl/lib/vauth/vauth.c`
**Total Keywords:** 231

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vauth_c_docs.md)

### `API`

```
 * service/host@realm (Not currently used)
 * service/host       (Not used by GSS-API)
 * service@realm      (Not used by Windows SSPI)
```

[↑ Back to docs](vauth_c_docs.md)

### `Active`

```
     and Windows Server 2003 and the latter is only available in Windows 2000
     but not Windows95/98/ME or Windows NT4.0 unless the Active Director...
```

[↑ Back to docs](vauth_c_docs.md)

### `Allocate`

```

  /* Allocate and return a TCHAR based SPN. Since curlx_convert_UTF8_to_tchar
     must be freed by curlx_unicodefree we will dupe the result so that...
```

[↑ Back to docs](vauth_c_docs.md)

### `allocated`

```
 *
 * Returns a pointer to the newly allocated SPN.
 */
```

[↑ Back to docs](vauth_c_docs.md)

### `allow_auth_to_other_hosts`

```
  return (!data->state.this_is_a_follow ||
          data->set.allow_auth_to_other_hosts ||
          (data->state.first_host &&
```

[↑ Back to docs](vauth_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vauth_c_docs.md)

### `aprintf`

```
  if(host && realm)
    spn = aprintf("%s/%s@%s", service, host, realm);
  else if(host)
```

[↑ Back to docs](vauth_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vauth_c_docs.md)

### `authentication`

```
/*
 * Curl_auth_ollowed_to_host() tells if authentication, cookies or other
 * "sensitive data" can (still) be sent to this host.
```

[↑ Back to docs](vauth_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vauth_c_docs.md)


## B

### `based`

```

  /* Generate our UTF8 based SPN */
  utf8_spn = aprintf("%s/%s", service, host);
```

[↑ Back to docs](vauth_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vauth_c_docs.md)

### `bool`

```
 */
bool Curl_auth_user_contains_domain(const char *user)
{
```

[↑ Back to docs](vauth_c_docs.md)

### `build`

```
/*
 * Curl_auth_build_spn()
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vauth_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vauth_c_docs.md)

### `Check`

```
  if(user && *user) {
    /* Check we have a domain name or UPN present */
    char *p = strpbrk(user, "\\/@");
```

[↑ Back to docs](vauth_c_docs.md)

### `Client`

```

  /* Note: We could use DsMakeSPN() or DsClientMakeSpnForTargetServer() rather
     than doing this ourselves but the first is only available in Wind...
```

[↑ Back to docs](vauth_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `Curl_auth_allowed_to_host`

```
 */
bool Curl_auth_allowed_to_host(struct Curl_easy *data)
{
```

[↑ Back to docs](vauth_c_docs.md)

### `Curl_auth_build_spn`

```
/*
 * Curl_auth_build_spn()
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `Curl_auth_ollowed_to_host`

```
/*
 * Curl_auth_ollowed_to_host() tells if authentication, cookies or other
 * "sensitive data" can (still) be sent to this host.
```

[↑ Back to docs](vauth_c_docs.md)

### `Curl_auth_user_contains_domain`

```
/*
 * Curl_auth_user_contains_domain()
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `Curl_easy`

```
 */
bool Curl_auth_allowed_to_host(struct Curl_easy *data)
{
```

[↑ Back to docs](vauth_c_docs.md)

### `cache`

```
 * Note: The username may be empty when using a GSS-API library or Windows
 * SSPI as the user and domain are either obtained from the credentials cac...
```

[↑ Back to docs](vauth_c_docs.md)

### `can`

```
     must be freed by curlx_unicodefree we will dupe the result so that the
     pointer this function returns can be normally free'd. */
  tchar_spn ...
```

[↑ Back to docs](vauth_c_docs.md)

### `char`

```
#if !defined(USE_WINDOWS_SSPI)
char *Curl_auth_build_spn(const char *service, const char *host,
                          const char *realm)
```

[↑ Back to docs](vauth_c_docs.md)

### `code`

```
  /* Allocate and return a TCHAR based SPN. Since curlx_convert_UTF8_to_tchar
     must be freed by curlx_unicodefree we will dupe the result so that ...
```

[↑ Back to docs](vauth_c_docs.md)

### `com`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `compatibility`

```
 * Domain\User (Down-level Logon Name)
 * Domain/User (curl Down-level format - for compatibility with existing code)
 * User@Domain (User Principal N...
```

[↑ Back to docs](vauth_c_docs.md)

### `conn`

```
{
  struct connectdata *conn = data->conn;
  return (!data->state.this_is_a_follow ||
```

[↑ Back to docs](vauth_c_docs.md)

### `connectdata`

```
{
  struct connectdata *conn = data->conn;
  return (!data->state.this_is_a_follow ||
```

[↑ Back to docs](vauth_c_docs.md)

### `const`

```
#if !defined(USE_WINDOWS_SSPI)
char *Curl_auth_build_spn(const char *service, const char *host,
                          const char *realm)
```

[↑ Back to docs](vauth_c_docs.md)

### `contains`

```
/*
 * Curl_auth_user_contains_domain()
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `cookies`

```
/*
 * Curl_auth_ollowed_to_host() tells if authentication, cookies or other
 * "sensitive data" can (still) be sent to this host.
```

[↑ Back to docs](vauth_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vauth_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `could`

```

  /* Note: We could use DsMakeSPN() or DsClientMakeSpnForTargetServer() rather
     than doing this ourselves but the first is only available in Wind...
```

[↑ Back to docs](vauth_c_docs.md)

### `credentials`

```
 * Note: The username may be empty when using a GSS-API library or Windows
 * SSPI as the user and domain are either obtained from the credentials cac...
```

[↑ Back to docs](vauth_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `curl_memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](vauth_c_docs.md)

### `curl_multibyte`

```
#include "strcase.h"
#include "curl_multibyte.h"
#include "curl_printf.h"
```

[↑ Back to docs](vauth_c_docs.md)

### `curl_printf`

```
#include "curl_multibyte.h"
#include "curl_printf.h"

```

[↑ Back to docs](vauth_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](vauth_c_docs.md)

### `curlx_unicodefree`

```
  /* Allocate and return a TCHAR based SPN. Since curlx_convert_UTF8_to_tchar
     must be freed by curlx_unicodefree we will dupe the result so that ...
```

[↑ Back to docs](vauth_c_docs.md)

### `currently`

```
 *
 * service/host@realm (Not currently used)
 * service/host       (Not used by GSS-API)
```

[↑ Back to docs](vauth_c_docs.md)


## D

### `Directory`

```
     and Windows Server 2003 and the latter is only available in Windows 2000
     but not Windows95/98/ME or Windows NT4.0 unless the Active Director...
```

[↑ Back to docs](vauth_c_docs.md)

### `Domain`

```
 *
 * Domain\User (Down-level Logon Name)
 * Domain/User (curl Down-level format - for compatibility with existing code)
```

[↑ Back to docs](vauth_c_docs.md)

### `Down`

```
 *
 * Domain\User (Down-level Logon Name)
 * Domain/User (curl Down-level format - for compatibility with existing code)
```

[↑ Back to docs](vauth_c_docs.md)

### `DsClientMakeSpnForTargetServer`

```

  /* Note: We could use DsMakeSPN() or DsClientMakeSpnForTargetServer() rather
     than doing this ourselves but the first is only available in Wind...
```

[↑ Back to docs](vauth_c_docs.md)

### `DsMakeSPN`

```

  /* Note: We could use DsMakeSPN() or DsClientMakeSpnForTargetServer() rather
     than doing this ourselves but the first is only available in Wind...
```

[↑ Back to docs](vauth_c_docs.md)

### `data`

```
#include "vauth.h"
#include "urldata.h"
#include "strcase.h"
```

[↑ Back to docs](vauth_c_docs.md)

### `defined`

```
 */
#if !defined(USE_WINDOWS_SSPI)
char *Curl_auth_build_spn(const char *service, const char *host,
```

[↑ Back to docs](vauth_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vauth_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vauth_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vauth_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vauth_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `doing`

```
  /* Note: We could use DsMakeSPN() or DsClientMakeSpnForTargetServer() rather
     than doing this ourselves but the first is only available in Windo...
```

[↑ Back to docs](vauth_c_docs.md)

### `domain`

```
/*
 * Curl_auth_user_contains_domain()
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `dupe`

```
  TCHAR *tchar_spn = NULL;
  TCHAR *dupe_tchar_spn = NULL;

```

[↑ Back to docs](vauth_c_docs.md)

### `dupe_tchar_spn`

```
  TCHAR *tchar_spn = NULL;
  TCHAR *dupe_tchar_spn = NULL;

```

[↑ Back to docs](vauth_c_docs.md)


## E

### `Extensions`

```
     but not Windows95/98/ME or Windows NT4.0 unless the Active Directory
     Client Extensions are installed. As such it is far simpler for us to
  ...
```

[↑ Back to docs](vauth_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `else`

```
    spn = aprintf("%s/%s@%s", service, host, realm);
  else if(host)
    spn = aprintf("%s/%s", service, host);
```

[↑ Back to docs](vauth_c_docs.md)

### `empty`

```
 *
 * Note: The username may be empty when using a GSS-API library or Windows
 * SSPI as the user and domain are either obtained from the credentials ...
```

[↑ Back to docs](vauth_c_docs.md)

### `endif`

```
}
#endif /* USE_WINDOWS_SSPI */

```

[↑ Back to docs](vauth_c_docs.md)

### `existing`

```
 * Domain\User (Down-level Logon Name)
 * Domain/User (curl Down-level format - for compatibility with existing code)
 * User@Domain (User Principal N...
```

[↑ Back to docs](vauth_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vauth_c_docs.md)


## F

### `FALSE`

```
 *
 * Returns TRUE on success; otherwise FALSE.
 */
```

[↑ Back to docs](vauth_c_docs.md)

### `far`

```
     but not Windows95/98/ME or Windows NT4.0 unless the Active Directory
     Client Extensions are installed. As such it is far simpler for us to
  ...
```

[↑ Back to docs](vauth_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vauth_c_docs.md)

### `files`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](vauth_c_docs.md)

### `first`

```
  /* Note: We could use DsMakeSPN() or DsClientMakeSpnForTargetServer() rather
     than doing this ourselves but the first is only available in Windo...
```

[↑ Back to docs](vauth_c_docs.md)

### `first_host`

```
          data->set.allow_auth_to_other_hosts ||
          (data->state.first_host &&
           strcasecompare(data->state.first_host, conn->host.nam...
```

[↑ Back to docs](vauth_c_docs.md)

### `first_remote_port`

```
           strcasecompare(data->state.first_host, conn->host.name) &&
           (data->state.first_remote_port == conn->remote_port) &&
           (d...
```

[↑ Back to docs](vauth_c_docs.md)

### `first_remote_protocol`

```
           (data->state.first_remote_port == conn->remote_port) &&
           (data->state.first_remote_protocol == conn->handler->protocol)));
}
```

[↑ Back to docs](vauth_c_docs.md)

### `following`

```
 *
 * This is used to build a SPN string in the following formats:
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `follows`

```
 * This is used to test if the specified user contains a Windows domain name as
 * follows:
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `for`

```
 *
 * This is used to build a SPN string in the following formats:
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `format`

```
 *
 * This is used to build a SPN string in the following formats:
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `formats`

```
 *
 * This is used to build a SPN string in the following formats:
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `formulate`

```
     Client Extensions are installed. As such it is far simpler for us to
     formulate the SPN instead. */

```

[↑ Back to docs](vauth_c_docs.md)

### `free`

```
  /* Allocate and return a TCHAR based SPN. Since curlx_convert_UTF8_to_tchar
     must be freed by curlx_unicodefree we will dupe the result so that ...
```

[↑ Back to docs](vauth_c_docs.md)

### `freed`

```
  /* Allocate and return a TCHAR based SPN. Since curlx_convert_UTF8_to_tchar
     must be freed by curlx_unicodefree we will dupe the result so that ...
```

[↑ Back to docs](vauth_c_docs.md)

### `from`

```
 * Note: The username may be empty when using a GSS-API library or Windows
 * SSPI as the user and domain are either obtained from the credentials cac...
```

[↑ Back to docs](vauth_c_docs.md)

### `function`

```
     must be freed by curlx_unicodefree we will dupe the result so that the
     pointer this function returns can be normally free'd. */
  tchar_spn ...
```

[↑ Back to docs](vauth_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](vauth_c_docs.md)


## G

### `GSS`

```
 * service/host@realm (Not currently used)
 * service/host       (Not used by GSS-API)
 * service@realm      (Not used by Windows SSPI)
```

[↑ Back to docs](vauth_c_docs.md)

### `Generate`

```

  /* Generate our SPN */
  if(host && realm)
```

[↑ Back to docs](vauth_c_docs.md)


## H

### `HAVE_GSSAPI`

```
  }
#if defined(HAVE_GSSAPI) || defined(USE_WINDOWS_SSPI)
  else
```

[↑ Back to docs](vauth_c_docs.md)

### `Holme`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `handler`

```
           (data->state.first_remote_port == conn->remote_port) &&
           (data->state.first_remote_protocol == conn->handler->protocol)));
}
```

[↑ Back to docs](vauth_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vauth_c_docs.md)

### `host`

```
 *
 * service/host@realm (Not currently used)
 * service/host       (Not used by GSS-API)
```

[↑ Back to docs](vauth_c_docs.md)

### `hostname`

```
 * service  [in] - The service type such as http, smtp, pop or imap.
 * host     [in] - The hostname.
 * realm    [in] - The realm.
```

[↑ Back to docs](vauth_c_docs.md)

### `hotmail`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vauth_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `imap`

```
 *
 * service  [in] - The service type such as http, smtp, pop or imap.
 * host     [in] - The hostname.
```

[↑ Back to docs](vauth_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](vauth_c_docs.md)

### `installed`

```
     but not Windows95/98/ME or Windows NT4.0 unless the Active Directory
     Client Extensions are installed. As such it is far simpler for us to
  ...
```

[↑ Back to docs](vauth_c_docs.md)

### `instead`

```
     Client Extensions are installed. As such it is far simpler for us to
     formulate the SPN instead. */

```

[↑ Back to docs](vauth_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vauth_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `Logon`

```
 *
 * Domain\User (Down-level Logon Name)
 * Domain/User (curl Down-level format - for compatibility with existing code)
```

[↑ Back to docs](vauth_c_docs.md)

### `last`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](vauth_c_docs.md)

### `latter`

```
     than doing this ourselves but the first is only available in Windows XP
     and Windows Server 2003 and the latter is only available in Windows ...
```

[↑ Back to docs](vauth_c_docs.md)

### `level`

```
 *
 * Domain\User (Down-level Logon Name)
 * Domain/User (curl Down-level format - for compatibility with existing code)
```

[↑ Back to docs](vauth_c_docs.md)

### `library`

```
 *
 * Note: The username may be empty when using a GSS-API library or Windows
 * SSPI as the user and domain are either obtained from the credentials ...
```

[↑ Back to docs](vauth_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vauth_c_docs.md)

### `logged`

```
 * SSPI as the user and domain are either obtained from the credentials cache
 * when using GSS-API or via the currently logged in user's credentials ...
```

[↑ Back to docs](vauth_c_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vauth_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](vauth_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vauth_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vauth_c_docs.md)

### `must`

```
  /* Allocate and return a TCHAR based SPN. Since curlx_convert_UTF8_to_tchar
     must be freed by curlx_unicodefree we will dupe the result so that ...
```

[↑ Back to docs](vauth_c_docs.md)


## N

### `NT4`

```
     and Windows Server 2003 and the latter is only available in Windows 2000
     but not Windows95/98/ME or Windows NT4.0 unless the Active Director...
```

[↑ Back to docs](vauth_c_docs.md)

### `NULL`

```
{
  char *spn = NULL;

```

[↑ Back to docs](vauth_c_docs.md)

### `Name`

```
 *
 * Domain\User (Down-level Logon Name)
 * Domain/User (curl Down-level format - for compatibility with existing code)
```

[↑ Back to docs](vauth_c_docs.md)

### `Not`

```
 *
 * service/host@realm (Not currently used)
 * service/host       (Not used by GSS-API)
```

[↑ Back to docs](vauth_c_docs.md)

### `Note`

```

  /* Note: We could use DsMakeSPN() or DsClientMakeSpnForTargetServer() rather
     than doing this ourselves but the first is only available in Wind...
```

[↑ Back to docs](vauth_c_docs.md)

### `name`

```
 * service  [in] - The service type such as http, smtp, pop or imap.
 * host     [in] - The hostname.
 * realm    [in] - The realm.
```

[↑ Back to docs](vauth_c_docs.md)

### `newly`

```
 *
 * Returns a pointer to the newly allocated SPN.
 */
```

[↑ Back to docs](vauth_c_docs.md)

### `normally`

```
     must be freed by curlx_unicodefree we will dupe the result so that the
     pointer this function returns can be normally free'd. */
  tchar_spn ...
```

[↑ Back to docs](vauth_c_docs.md)

### `not`

```
     and Windows Server 2003 and the latter is only available in Windows 2000
     but not Windows95/98/ME or Windows NT4.0 unless the Active Director...
```

[↑ Back to docs](vauth_c_docs.md)


## O

### `obtained`

```
 * Note: The username may be empty when using a GSS-API library or Windows
 * SSPI as the user and domain are either obtained from the credentials cac...
```

[↑ Back to docs](vauth_c_docs.md)

### `only`

```
  /* Note: We could use DsMakeSPN() or DsClientMakeSpnForTargetServer() rather
     than doing this ourselves but the first is only available in Windo...
```

[↑ Back to docs](vauth_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vauth_c_docs.md)

### `other`

```
 *
 * Returns TRUE on success; otherwise FALSE.
 */
```

[↑ Back to docs](vauth_c_docs.md)

### `otherwise`

```
 *
 * Returns TRUE on success; otherwise FALSE.
 */
```

[↑ Back to docs](vauth_c_docs.md)

### `our`

```

  /* Generate our SPN */
  if(host && realm)
```

[↑ Back to docs](vauth_c_docs.md)

### `ourselves`

```
  /* Note: We could use DsMakeSPN() or DsClientMakeSpnForTargetServer() rather
     than doing this ourselves but the first is only available in Windo...
```

[↑ Back to docs](vauth_c_docs.md)


## P

### `Parameters`

```
 *
 * Parameters:
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `Principal`

```
 * Domain/User (curl Down-level format - for compatibility with existing code)
 * User@Domain (User Principal Name)
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](vauth_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vauth_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vauth_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vauth_c_docs.md)

### `pointer`

```
 *
 * Returns a pointer to the newly allocated SPN.
 */
```

[↑ Back to docs](vauth_c_docs.md)

### `pop`

```
 *
 * service  [in] - The service type such as http, smtp, pop or imap.
 * host     [in] - The hostname.
```

[↑ Back to docs](vauth_c_docs.md)

### `present`

```
  if(user && *user) {
    /* Check we have a domain name or UPN present */
    char *p = strpbrk(user, "\\/@");
```

[↑ Back to docs](vauth_c_docs.md)

### `protocol`

```
           (data->state.first_remote_port == conn->remote_port) &&
           (data->state.first_remote_protocol == conn->handler->protocol)));
}
```

[↑ Back to docs](vauth_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vauth_c_docs.md)


## R

### `Return`

```
 *
 * Returns a pointer to the newly allocated SPN.
 */
```

[↑ Back to docs](vauth_c_docs.md)

### `Returns`

```
 *
 * Returns a pointer to the newly allocated SPN.
 */
```

[↑ Back to docs](vauth_c_docs.md)

### `rather`

```

  /* Note: We could use DsMakeSPN() or DsClientMakeSpnForTargetServer() rather
     than doing this ourselves but the first is only available in Wind...
```

[↑ Back to docs](vauth_c_docs.md)

### `realm`

```
 *
 * service/host@realm (Not currently used)
 * service/host       (Not used by GSS-API)
```

[↑ Back to docs](vauth_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vauth_c_docs.md)

### `remote_port`

```
           strcasecompare(data->state.first_host, conn->host.name) &&
           (data->state.first_remote_port == conn->remote_port) &&
           (d...
```

[↑ Back to docs](vauth_c_docs.md)

### `result`

```
  /* Allocate and return a TCHAR based SPN. Since curlx_convert_UTF8_to_tchar
     must be freed by curlx_unicodefree we will dupe the result so that ...
```

[↑ Back to docs](vauth_c_docs.md)

### `return`

```
  /* Return our newly allocated SPN */
  return spn;
}
```

[↑ Back to docs](vauth_c_docs.md)

### `returns`

```
     must be freed by curlx_unicodefree we will dupe the result so that the
     pointer this function returns can be normally free'd. */
  tchar_spn ...
```

[↑ Back to docs](vauth_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `SPN`

```
 *
 * This is used to build a SPN string in the following formats:
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `SSPI`

```
 * service/host       (Not used by GSS-API)
 * service@realm      (Not used by Windows SSPI)
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `Server`

```

  /* Note: We could use DsMakeSPN() or DsClientMakeSpnForTargetServer() rather
     than doing this ourselves but the first is only available in Wind...
```

[↑ Back to docs](vauth_c_docs.md)

### `Since`

```

  /* Allocate and return a TCHAR based SPN. Since curlx_convert_UTF8_to_tchar
     must be freed by curlx_unicodefree we will dupe the result so that...
```

[↑ Back to docs](vauth_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vauth_c_docs.md)

### `Steve`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vauth_c_docs.md)

### `sensitive`

```
 * Curl_auth_ollowed_to_host() tells if authentication, cookies or other
 * "sensitive data" can (still) be sent to this host.
 */
```

[↑ Back to docs](vauth_c_docs.md)

### `sent`

```
  if(user && *user) {
    /* Check we have a domain name or UPN present */
    char *p = strpbrk(user, "\\/@");
```

[↑ Back to docs](vauth_c_docs.md)

### `service`

```
 *
 * service/host@realm (Not currently used)
 * service/host       (Not used by GSS-API)
```

[↑ Back to docs](vauth_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](vauth_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vauth_c_docs.md)

### `simpler`

```
     but not Windows95/98/ME or Windows NT4.0 unless the Active Directory
     Client Extensions are installed. As such it is far simpler for us to
  ...
```

[↑ Back to docs](vauth_c_docs.md)

### `smtp`

```
 *
 * service  [in] - The service type such as http, smtp, pop or imap.
 * host     [in] - The hostname.
```

[↑ Back to docs](vauth_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vauth_c_docs.md)

### `specified`

```
 *
 * This is used to test if the specified user contains a Windows domain name as
 * follows:
```

[↑ Back to docs](vauth_c_docs.md)

### `spn`

```
/*
 * Curl_auth_build_spn()
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `state`

```
  struct connectdata *conn = data->conn;
  return (!data->state.this_is_a_follow ||
          data->set.allow_auth_to_other_hosts ||
```

[↑ Back to docs](vauth_c_docs.md)

### `steve_holme`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `still`

```
 * Curl_auth_ollowed_to_host() tells if authentication, cookies or other
 * "sensitive data" can (still) be sent to this host.
 */
```

[↑ Back to docs](vauth_c_docs.md)

### `strcase`

```
#include "urldata.h"
#include "strcase.h"
#include "curl_multibyte.h"
```

[↑ Back to docs](vauth_c_docs.md)

### `strcasecompare`

```
          (data->state.first_host &&
           strcasecompare(data->state.first_host, conn->host.name) &&
           (data->state.first_remote_port =...
```

[↑ Back to docs](vauth_c_docs.md)

### `string`

```
 *
 * This is used to build a SPN string in the following formats:
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `strlen`

```

    valid = (p != NULL && p > user && p < user + strlen(user) - 1 ? TRUE :
                                                                    FALSE)...
```

[↑ Back to docs](vauth_c_docs.md)

### `strpbrk`

```
    /* Check we have a domain name or UPN present */
    char *p = strpbrk(user, "\\/@");

```

[↑ Back to docs](vauth_c_docs.md)

### `struct`

```
 */
bool Curl_auth_allowed_to_host(struct Curl_easy *data)
{
```

[↑ Back to docs](vauth_c_docs.md)

### `success`

```
 *
 * Returns TRUE on success; otherwise FALSE.
 */
```

[↑ Back to docs](vauth_c_docs.md)

### `such`

```
 *
 * service  [in] - The service type such as http, smtp, pop or imap.
 * host     [in] - The hostname.
```

[↑ Back to docs](vauth_c_docs.md)


## T

### `TCHAR`

```
#else
TCHAR *Curl_auth_build_spn(const char *service, const char *host,
                           const char *realm)
```

[↑ Back to docs](vauth_c_docs.md)

### `TRUE`

```
 *
 * Returns TRUE on success; otherwise FALSE.
 */
```

[↑ Back to docs](vauth_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vauth_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vauth_c_docs.md)

### `tchar_spn`

```
  char *utf8_spn = NULL;
  TCHAR *tchar_spn = NULL;
  TCHAR *dupe_tchar_spn = NULL;
```

[↑ Back to docs](vauth_c_docs.md)

### `tells`

```
/*
 * Curl_auth_ollowed_to_host() tells if authentication, cookies or other
 * "sensitive data" can (still) be sent to this host.
```

[↑ Back to docs](vauth_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vauth_c_docs.md)

### `test`

```
 *
 * This is used to test if the specified user contains a Windows domain name as
 * follows:
```

[↑ Back to docs](vauth_c_docs.md)

### `than`

```
  /* Note: We could use DsMakeSPN() or DsClientMakeSpnForTargetServer() rather
     than doing this ourselves but the first is only available in Windo...
```

[↑ Back to docs](vauth_c_docs.md)

### `that`

```
  /* Allocate and return a TCHAR based SPN. Since curlx_convert_UTF8_to_tchar
     must be freed by curlx_unicodefree we will dupe the result so that ...
```

[↑ Back to docs](vauth_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vauth_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vauth_c_docs.md)

### `this_is_a_follow`

```
  struct connectdata *conn = data->conn;
  return (!data->state.this_is_a_follow ||
          data->set.allow_auth_to_other_hosts ||
```

[↑ Back to docs](vauth_c_docs.md)

### `type`

```
 *
 * service  [in] - The service type such as http, smtp, pop or imap.
 * host     [in] - The hostname.
```

[↑ Back to docs](vauth_c_docs.md)


## U

### `UPN`

```
  if(user && *user) {
    /* Check we have a domain name or UPN present */
    char *p = strpbrk(user, "\\/@");
```

[↑ Back to docs](vauth_c_docs.md)

### `USE_WINDOWS_SSPI`

```
 */
#if !defined(USE_WINDOWS_SSPI)
char *Curl_auth_build_spn(const char *service, const char *host,
```

[↑ Back to docs](vauth_c_docs.md)

### `UTF8`

```

  /* Generate our UTF8 based SPN */
  utf8_spn = aprintf("%s/%s", service, host);
```

[↑ Back to docs](vauth_c_docs.md)

### `User`

```
 *
 * Domain\User (Down-level Logon Name)
 * Domain/User (curl Down-level format - for compatibility with existing code)
```

[↑ Back to docs](vauth_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `unless`

```
     and Windows Server 2003 and the latter is only available in Windows 2000
     but not Windows95/98/ME or Windows NT4.0 unless the Active Director...
```

[↑ Back to docs](vauth_c_docs.md)

### `urldata`

```
#include "vauth.h"
#include "urldata.h"
#include "strcase.h"
```

[↑ Back to docs](vauth_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vauth_c_docs.md)

### `used`

```
 *
 * This is used to build a SPN string in the following formats:
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `user`

```
/*
 * Curl_auth_user_contains_domain()
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `username`

```
 *
 * Note: The username may be empty when using a GSS-API library or Windows
 * SSPI as the user and domain are either obtained from the credentials ...
```

[↑ Back to docs](vauth_c_docs.md)

### `using`

```
 *
 * Note: The username may be empty when using a GSS-API library or Windows
 * SSPI as the user and domain are either obtained from the credentials ...
```

[↑ Back to docs](vauth_c_docs.md)

### `utf8_spn`

```
{
  char *utf8_spn = NULL;
  TCHAR *tchar_spn = NULL;
```

[↑ Back to docs](vauth_c_docs.md)


## V

### `valid`

```
{
  bool valid = FALSE;

```

[↑ Back to docs](vauth_c_docs.md)

### `vauth`

```

#include "vauth.h"
#include "urldata.h"
```

[↑ Back to docs](vauth_c_docs.md)

### `via`

```
 * SSPI as the user and domain are either obtained from the credentials cache
 * when using GSS-API or via the currently logged in user's credentials ...
```

[↑ Back to docs](vauth_c_docs.md)

### `void`

```

  (void) realm;

```

[↑ Back to docs](vauth_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vauth_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vauth_c_docs.md)

### `Windows`

```
 * service/host       (Not used by GSS-API)
 * service@realm      (Not used by Windows SSPI)
 *
```

[↑ Back to docs](vauth_c_docs.md)

### `Windows95`

```
     and Windows Server 2003 and the latter is only available in Windows 2000
     but not Windows95/98/ME or Windows NT4.0 unless the Active Director...
```

[↑ Back to docs](vauth_c_docs.md)

### `when`

```
 *
 * Note: The username may be empty when using a GSS-API library or Windows
 * SSPI as the user and domain are either obtained from the credentials ...
```

[↑ Back to docs](vauth_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vauth_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vauth_c_docs.md)

### `will`

```
  /* Allocate and return a TCHAR based SPN. Since curlx_convert_UTF8_to_tchar
     must be freed by curlx_unicodefree we will dupe the result so that ...
```

[↑ Back to docs](vauth_c_docs.md)

### `with`

```
 * Domain\User (Down-level Logon Name)
 * Domain/User (curl Down-level format - for compatibility with existing code)
 * User@Domain (User Principal N...
```

[↑ Back to docs](vauth_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vauth_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vauth_c_docs.md)


## _

### `_tcsdup`

```
    return NULL;
  dupe_tchar_spn = _tcsdup(tchar_spn);
  curlx_unicodefree(tchar_spn);
```

[↑ Back to docs](vauth_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
