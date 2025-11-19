# Keywords Index: curl_sspi.c

**Source:** `third_party/curl/lib/curl_sspi.c`
**Total Keywords:** 242

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `APIENTRY`

```
/* We use our own typedef here since some headers might lack these */
typedef PSecurityFunctionTable (APIENTRY *INITSECURITYINTERFACE_FN)(VOID);

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `across`

```
 * This is used to load the Security Service Provider Interface (SSPI)
 * dynamic link library portably across all Windows versions, without
 * the ne...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `address`

```

    /* Load SSPI dll into the address space of the calling process */
    if(curlx_verify_windows_version(4, 0, 0, PLATFORM_WINNT, VERSION_EQUAL))
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `all`

```
 * This is used to load the Security Service Provider Interface (SSPI)
 * dynamic link library portably across all Windows versions, without
 * the ne...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `application`

```
 * dynamic link library portably across all Windows versions, without
 * the need to directly link libcurl, nor the application using it, at
 * build ...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)


## B

### `based`

```
 *
 * This is used to populate a SSPI identity structure based on the supplied
 * username and password.
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `been`

```
 *
 * Once this function has been executed, Windows SSPI functions can be
 * called through the Security Service Provider Interface dispatch table.
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `both`

```
     * security.dll on WinNT 4.0 and in secur32.dll on Win9x. Win2K and XP
     * have both these DLLs (security.dll forwards calls to secur32.dll) */...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `build`

```
 * the need to directly link libcurl, nor the application using it, at
 * build time.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `CURLE_FAILED_INIT`

```
    if(!s_hSecDll)
      return CURLE_FAILED_INIT;

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `CURLE_OK`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!useranddomain.tchar_ptr)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `CURLX_FUNCTION_CAST`

```
    pInitSecurityInterface =
      CURLX_FUNCTION_CAST(INITSECURITYINTERFACE_FN,
                          (GetProcAddress(s_hSecDll, SECURITYENTRYPOI...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_sspi_global_init(void)
{
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Curl_create_sspi_identity`

```
/*
 * Curl_create_sspi_identity()
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Curl_load_library`

```
    if(curlx_verify_windows_version(4, 0, 0, PLATFORM_WINNT, VERSION_EQUAL))
      s_hSecDll = Curl_load_library(TEXT("security.dll"));
    else
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Curl_safefree`

```
  if(identity) {
    Curl_safefree(identity->User);
    Curl_safefree(identity->Password);
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Curl_sspi_free_identity`

```
/*
 * Curl_sspi_free_identity()
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Curl_sspi_global_cleanup`

```
/*
 * Curl_sspi_global_cleanup()
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Curl_sspi_global_init`

```
/*
 * Curl_sspi_global_init()
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `called`

```
 * Once this function has been executed, Windows SSPI functions can be
 * called through the Security Service Provider Interface dispatch table.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `calling`

```

    /* Load SSPI dll into the address space of the calling process */
    if(curlx_verify_windows_version(4, 0, 0, PLATFORM_WINNT, VERSION_EQUAL))
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `calls`

```
     * security.dll on WinNT 4.0 and in secur32.dll on Win9x. Win2K and XP
     * have both these DLLs (security.dll forwards calls to secur32.dll) */...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `can`

```
 *
 * Once this function has been executed, Windows SSPI functions can be
 * called through the Security Service Provider Interface dispatch table.
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `char`

```
 */
CURLcode Curl_create_sspi_identity(const char *userp, const char *passwdp,
                                   SEC_WINNT_AUTH_IDENTITY *identity)
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `const`

```
 */
CURLcode Curl_create_sspi_identity(const char *userp, const char *passwdp,
                                   SEC_WINNT_AUTH_IDENTITY *identity)
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `const_tchar_ptr`

```

  domain.const_tchar_ptr = TEXT("");

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `contents`

```
 *
 * This is used to free the contents of a SSPI identifier structure.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `curl_memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `curl_multibyte`

```
#include "curl_sspi.h"
#include "curl_multibyte.h"
#include "system_win32.h"
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `curl_sspi`

```
#include <curl/curl.h>
#include "curl_sspi.h"
#include "curl_multibyte.h"
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `curlx_unicodefree`

```
  if(!dup_user.tchar_ptr) {
    curlx_unicodefree(useranddomain.tchar_ptr);
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `curlx_uztoul`

```
  identity->User = dup_user.tbyte_ptr;
  identity->UserLength = curlx_uztoul(_tcslen(dup_user.tchar_ptr));
  dup_user.tchar_ptr = NULL;
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `curlx_verify_windows_version`

```
    /* Load SSPI dll into the address space of the calling process */
    if(curlx_verify_windows_version(4, 0, 0, PLATFORM_WINNT, VERSION_EQUAL))
   ...
```

[↑ Back to docs](curl_sspi_c_docs.md)


## D

### `DLLs`

```
     * security.dll on WinNT 4.0 and in secur32.dll on Win9x. Win2K and XP
     * have both these DLLs (security.dll forwards calls to secur32.dll) */...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Domain`

```
 *
 * userp    [in]     - The username in the format User or Domain\User.
 * passwdp  [in]     - The user's password.
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `DomainLength`

```
  identity->Domain = dup_domain.tbyte_ptr;
  identity->DomainLength = curlx_uztoul(domlen);
  dup_domain.tchar_ptr = NULL;
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `define`

```
#  ifdef _WIN32_WCE
#    define SECURITYENTRYPOINT L"InitSecurityInterfaceW"
#  else
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `definition`

```

/* See definition of SECURITY_ENTRYPOINT in sspi.h */
#ifdef UNICODE
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `deinitializes`

```
 *
 * This deinitializes the Security Service Provider Interface from libcurl.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `depending`

```

/* Handle of security.dll or secur32.dll, depending on Windows version */
HMODULE s_hSecDll = NULL;
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `directly`

```
 * dynamic link library portably across all Windows versions, without
 * the need to directly link libcurl, nor the application using it, at
 * build ...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `dispatch`

```

/* Pointer to SSPI dispatch table */
PSecurityFunctionTable s_pSecFn = NULL;
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `dll`

```

/* Handle of security.dll or secur32.dll, depending on Windows version */
HMODULE s_hSecDll = NULL;
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `domain`

```
{
  xcharp_u useranddomain;
  xcharp_u user, dup_user;
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `domlen`

```
  xcharp_u passwd, dup_passwd;
  size_t domlen = 0;

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `dup_domain`

```
  xcharp_u user, dup_user;
  xcharp_u domain, dup_domain;
  xcharp_u passwd, dup_passwd;
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `dup_passwd`

```
  xcharp_u domain, dup_domain;
  xcharp_u passwd, dup_passwd;
  size_t domlen = 0;
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `dup_user`

```
  xcharp_u useranddomain;
  xcharp_u user, dup_user;
  xcharp_u domain, dup_domain;
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `dynamic`

```
 * This is used to load the Security Service Provider Interface (SSPI)
 * dynamic link library portably across all Windows versions, without
 * the ne...
```

[↑ Back to docs](curl_sspi_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `else`

```
#    define SECURITYENTRYPOINT L"InitSecurityInterfaceW"
#  else
#    define SECURITYENTRYPOINT "InitSecurityInterfaceW"
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `endif`

```
#    define SECURITYENTRYPOINT "InitSecurityInterfaceW"
#  endif
#else
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `executed`

```
 *
 * Once this function has been executed, Windows SSPI functions can be
 * called through the Security Service Provider Interface dispatch table.
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)


## F

### `Flags`

```
  /* Setup the identity's flags */
  identity->Flags = SECFLAG_WINNT_AUTH_IDENTITY;

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `FreeLibrary`

```
  if(s_hSecDll) {
    FreeLibrary(s_hSecDll);
    s_hSecDll = NULL;
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `files`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `flags`

```

  /* Setup the identity's flags */
  identity->Flags = SECFLAG_WINNT_AUTH_IDENTITY;
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `format`

```
 *
 * userp    [in]     - The username in the format User or Domain\User.
 * passwdp  [in]     - The user's password.
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `forwards`

```
     * security.dll on WinNT 4.0 and in secur32.dll on Win9x. Win2K and XP
     * have both these DLLs (security.dll forwards calls to secur32.dll) */...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `free`

```
  if(!dup_user.tchar_ptr) {
    curlx_unicodefree(useranddomain.tchar_ptr);
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `from`

```

    /* Get address of the InitSecurityInterfaceA function from the SSPI dll */
    pInitSecurityInterface =
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `function`

```
 *
 * Once this function has been executed, Windows SSPI functions can be
 * called through the Security Service Provider Interface dispatch table.
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `functions`

```
 *
 * Once this function has been executed, Windows SSPI functions can be
 * called through the Security Service Provider Interface dispatch table.
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)


## G

### `Get`

```

    /* Get address of the InitSecurityInterfaceA function from the SSPI dll */
    pInitSecurityInterface =
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `GetProcAddress`

```
      CURLX_FUNCTION_CAST(INITSECURITYINTERFACE_FN,
                          (GetProcAddress(s_hSecDll, SECURITYENTRYPOINT)));
    if(!pInitSecurityI...
```

[↑ Back to docs](curl_sspi_c_docs.md)


## H

### `HMODULE`

```
/* Handle of security.dll or secur32.dll, depending on Windows version */
HMODULE s_hSecDll = NULL;

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Handle`

```

/* Handle of security.dll or secur32.dll, depending on Windows version */
HMODULE s_hSecDll = NULL;
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `has`

```
 *
 * Once this function has been executed, Windows SSPI functions can be
 * called through the Security Service Provider Interface dispatch table.
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `headers`

```

/* We use our own typedef here since some headers might lack these */
typedef PSecurityFunctionTable (APIENTRY *INITSECURITYINTERFACE_FN)(VOID);
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `here`

```

/* We use our own typedef here since some headers might lack these */
typedef PSecurityFunctionTable (APIENTRY *INITSECURITYINTERFACE_FN)(VOID);
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)


## I

### `INITSECURITYINTERFACE_FN`

```
/* We use our own typedef here since some headers might lack these */
typedef PSecurityFunctionTable (APIENTRY *INITSECURITYINTERFACE_FN)(VOID);

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `InitSecurityInterfaceA`

```
#else
#  define SECURITYENTRYPOINT "InitSecurityInterfaceA"
#endif
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `InitSecurityInterfaceW`

```
#  ifdef _WIN32_WCE
#    define SECURITYENTRYPOINT L"InitSecurityInterfaceW"
#  else
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Initialize`

```

  /* Initialize the identity */
  memset(identity, 0, sizeof(*identity));
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Interface`

```
#  ifdef _WIN32_WCE
#    define SECURITYENTRYPOINT L"InitSecurityInterfaceW"
#  else
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `identifier`

```
 *
 * This is used to free the contents of a SSPI identifier structure.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `identity`

```
/*
 * Curl_create_sspi_identity()
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `ifdef`

```

#ifdef USE_WINDOWS_SSPI

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `initialized`

```

  /* If security interface is not yet initialized try to do this */
  if(!s_hSecDll) {
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `interface`

```

  /* If security interface is not yet initialized try to do this */
  if(!s_hSecDll) {
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `into`

```

    /* Load SSPI dll into the address space of the calling process */
    if(curlx_verify_windows_version(4, 0, 0, PLATFORM_WINNT, VERSION_EQUAL))
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sspi_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Load`

```

    /* Load SSPI dll into the address space of the calling process */
    if(curlx_verify_windows_version(4, 0, 0, PLATFORM_WINNT, VERSION_EQUAL))
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `lack`

```

/* We use our own typedef here since some headers might lack these */
typedef PSecurityFunctionTable (APIENTRY *INITSECURITYINTERFACE_FN)(VOID);
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `last`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `length`

```

  /* Setup the identity's user and length */
  dup_user.tchar_ptr = _tcsdup(user.tchar_ptr);
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `libcurl`

```
 * dynamic link library portably across all Windows versions, without
 * the need to directly link libcurl, nor the application using it, at
 * build ...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `library`

```
 * This is used to load the Security Service Provider Interface (SSPI)
 * dynamic link library portably across all Windows versions, without
 * the ne...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `link`

```
 * This is used to load the Security Service Provider Interface (SSPI)
 * dynamic link library portably across all Windows versions, without
 * the ne...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `load`

```
 *
 * This is used to load the Security Service Provider Interface (SSPI)
 * dynamic link library portably across all Windows versions, without
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `located`

```
  if(!s_hSecDll) {
    /* Security Service Provider Interface (SSPI) functions are located in
     * security.dll on WinNT 4.0 and in secur32.dll on W...
```

[↑ Back to docs](curl_sspi_c_docs.md)


## M

### `malloc`

```
  /* Setup the identity's domain and length */
  dup_domain.tchar_ptr = malloc(sizeof(TCHAR) * (domlen + 1));
  if(!dup_domain.tchar_ptr) {
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `memset`

```
  /* Initialize the identity */
  memset(identity, 0, sizeof(*identity));

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `might`

```

/* We use our own typedef here since some headers might lack these */
typedef PSecurityFunctionTable (APIENTRY *INITSECURITYINTERFACE_FN)(VOID);
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sspi_c_docs.md)


## N

### `NULL`

```
/* Handle of security.dll or secur32.dll, depending on Windows version */
HMODULE s_hSecDll = NULL;

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `None`

```
 *
 * None.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `need`

```
 * dynamic link library portably across all Windows versions, without
 * the need to directly link libcurl, nor the application using it, at
 * build ...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `nor`

```
 * dynamic link library portably across all Windows versions, without
 * the need to directly link libcurl, nor the application using it, at
 * build ...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `not`

```

  /* If security interface is not yet initialized try to do this */
  if(!s_hSecDll) {
```

[↑ Back to docs](curl_sspi_c_docs.md)


## O

### `Once`

```
 *
 * Once this function has been executed, Windows SSPI functions can be
 * called through the Security Service Provider Interface dispatch table.
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `our`

```

/* We use our own typedef here since some headers might lack these */
typedef PSecurityFunctionTable (APIENTRY *INITSECURITYINTERFACE_FN)(VOID);
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `out`

```
 * This is used to load the Security Service Provider Interface (SSPI)
 * dynamic link library portably across all Windows versions, without
 * the ne...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `own`

```

/* We use our own typedef here since some headers might lack these */
typedef PSecurityFunctionTable (APIENTRY *INITSECURITYINTERFACE_FN)(VOID);
```

[↑ Back to docs](curl_sspi_c_docs.md)


## P

### `PLATFORM_WINNT`

```
    /* Load SSPI dll into the address space of the calling process */
    if(curlx_verify_windows_version(4, 0, 0, PLATFORM_WINNT, VERSION_EQUAL))
   ...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `PSecurityFunctionTable`

```
/* We use our own typedef here since some headers might lack these */
typedef PSecurityFunctionTable (APIENTRY *INITSECURITYINTERFACE_FN)(VOID);

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Parameters`

```
 *
 * Parameters:
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Password`

```
  }
  identity->Password = dup_passwd.tbyte_ptr;
  identity->PasswordLength = curlx_uztoul(_tcslen(dup_passwd.tchar_ptr));
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `PasswordLength`

```
  identity->Password = dup_passwd.tbyte_ptr;
  identity->PasswordLength = curlx_uztoul(_tcslen(dup_passwd.tchar_ptr));
  dup_passwd.tchar_ptr = NULL;
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Pointer`

```

/* Pointer to SSPI dispatch table */
PSecurityFunctionTable s_pSecFn = NULL;
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Provider`

```
 *
 * This is used to load the Security Service Provider Interface (SSPI)
 * dynamic link library portably across all Windows versions, without
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `passwd`

```
 * userp    [in]     - The username in the format User or Domain\User.
 * passwdp  [in]     - The user's password.
 * identity [in/out] - The identity...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `passwdp`

```
 * userp    [in]     - The username in the format User or Domain\User.
 * passwdp  [in]     - The user's password.
 * identity [in/out] - The identity...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `password`

```
 * This is used to populate a SSPI identity structure based on the supplied
 * username and password.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `pointer`

```

    /* Get pointer to Security Service Provider Interface dispatch table */
    s_pSecFn = pInitSecurityInterface();
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `populate`

```
 *
 * This is used to populate a SSPI identity structure based on the supplied
 * username and password.
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `portably`

```
 * This is used to load the Security Service Provider Interface (SSPI)
 * dynamic link library portably across all Windows versions, without
 * the ne...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `process`

```

    /* Load SSPI dll into the address space of the calling process */
    if(curlx_verify_windows_version(4, 0, 0, PLATFORM_WINNT, VERSION_EQUAL))
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sspi_c_docs.md)


## R

### `Returns`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `return`

```
    if(!s_hSecDll)
      return CURLE_FAILED_INIT;

```

[↑ Back to docs](curl_sspi_c_docs.md)


## S

### `SECFLAG_WINNT_AUTH_IDENTITY`

```
  /* Setup the identity's flags */
  identity->Flags = SECFLAG_WINNT_AUTH_IDENTITY;

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `SECURITYENTRYPOINT`

```
#  ifdef _WIN32_WCE
#    define SECURITYENTRYPOINT L"InitSecurityInterfaceW"
#  else
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `SECURITY_ENTRYPOINT`

```

/* See definition of SECURITY_ENTRYPOINT in sspi.h */
#ifdef UNICODE
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `SEC_WINNT_AUTH_IDENTITY`

```
CURLcode Curl_create_sspi_identity(const char *userp, const char *passwdp,
                                   SEC_WINNT_AUTH_IDENTITY *identity)
{
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `SSPI`

```

#ifdef USE_WINDOWS_SSPI

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Security`

```
/* We use our own typedef here since some headers might lack these */
typedef PSecurityFunctionTable (APIENTRY *INITSECURITYINTERFACE_FN)(VOID);

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `See`

```

/* See definition of SECURITY_ENTRYPOINT in sspi.h */
#ifdef UNICODE
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Service`

```
 *
 * This is used to load the Security Service Provider Interface (SSPI)
 * dynamic link library portably across all Windows versions, without
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Setup`

```

  /* Setup the identity's user and length */
  dup_user.tchar_ptr = _tcsdup(user.tchar_ptr);
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `secur32`

```

/* Handle of security.dll or secur32.dll, depending on Windows version */
HMODULE s_hSecDll = NULL;
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `security`

```

/* Handle of security.dll or secur32.dll, depending on Windows version */
HMODULE s_hSecDll = NULL;
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `since`

```

/* We use our own typedef here since some headers might lack these */
typedef PSecurityFunctionTable (APIENTRY *INITSECURITYINTERFACE_FN)(VOID);
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `size_t`

```
  xcharp_u passwd, dup_passwd;
  size_t domlen = 0;

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `sizeof`

```
  /* Initialize the identity */
  memset(identity, 0, sizeof(*identity));

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `some`

```

/* We use our own typedef here since some headers might lack these */
typedef PSecurityFunctionTable (APIENTRY *INITSECURITYINTERFACE_FN)(VOID);
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `space`

```

    /* Load SSPI dll into the address space of the calling process */
    if(curlx_verify_windows_version(4, 0, 0, PLATFORM_WINNT, VERSION_EQUAL))
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `sspi`

```
#include <curl/curl.h>
#include "curl_sspi.h"
#include "curl_multibyte.h"
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `structure`

```
 *
 * This is used to populate a SSPI identity structure based on the supplied
 * username and password.
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `success`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `supplied`

```
 *
 * This is used to populate a SSPI identity structure based on the supplied
 * username and password.
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `system_win32`

```
#include "curl_multibyte.h"
#include "system_win32.h"
#include "version_win32.h"
```

[↑ Back to docs](curl_sspi_c_docs.md)


## T

### `TCHAR`

```
  /* Setup the identity's domain and length */
  dup_domain.tchar_ptr = malloc(sizeof(TCHAR) * (domlen + 1));
  if(!dup_domain.tchar_ptr) {
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `TEXT`

```
    if(curlx_verify_windows_version(4, 0, 0, PLATFORM_WINNT, VERSION_EQUAL))
      s_hSecDll = Curl_load_library(TEXT("security.dll"));
    else
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `table`

```

/* Pointer to SSPI dispatch table */
PSecurityFunctionTable s_pSecFn = NULL;
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `tbyte_ptr`

```
  }
  identity->User = dup_user.tbyte_ptr;
  identity->UserLength = curlx_uztoul(_tcslen(dup_user.tchar_ptr));
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `tchar_ptr`

```

  domain.const_tchar_ptr = TEXT("");

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `these`

```

/* We use our own typedef here since some headers might lack these */
typedef PSecurityFunctionTable (APIENTRY *INITSECURITYINTERFACE_FN)(VOID);
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `through`

```
 * Once this function has been executed, Windows SSPI functions can be
 * called through the Security Service Provider Interface dispatch table.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `time`

```
 * the need to directly link libcurl, nor the application using it, at
 * build time.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `try`

```

  /* If security interface is not yet initialized try to do this */
  if(!s_hSecDll) {
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `typedef`

```

/* We use our own typedef here since some headers might lack these */
typedef PSecurityFunctionTable (APIENTRY *INITSECURITYINTERFACE_FN)(VOID);
```

[↑ Back to docs](curl_sspi_c_docs.md)


## U

### `UNICODE`

```
/* See definition of SECURITY_ENTRYPOINT in sspi.h */
#ifdef UNICODE
#  ifdef _WIN32_WCE
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `USE_WINDOWS_SSPI`

```

#ifdef USE_WINDOWS_SSPI

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `User`

```
 *
 * userp    [in]     - The username in the format User or Domain\User.
 * passwdp  [in]     - The user's password.
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `UserLength`

```
  identity->User = dup_user.tbyte_ptr;
  identity->UserLength = curlx_uztoul(_tcslen(dup_user.tchar_ptr));
  dup_user.tchar_ptr = NULL;
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `used`

```
 *
 * This is used to load the Security Service Provider Interface (SSPI)
 * dynamic link library portably across all Windows versions, without
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `user`

```
 * This is used to populate a SSPI identity structure based on the supplied
 * username and password.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `useranddomain`

```
{
  xcharp_u useranddomain;
  xcharp_u user, dup_user;
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `username`

```
 * This is used to populate a SSPI identity structure based on the supplied
 * username and password.
 *
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `userp`

```
 *
 * userp    [in]     - The username in the format User or Domain\User.
 * passwdp  [in]     - The user's password.
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `using`

```
 * dynamic link library portably across all Windows versions, without
 * the need to directly link libcurl, nor the application using it, at
 * build ...
```

[↑ Back to docs](curl_sspi_c_docs.md)


## V

### `VERSION_EQUAL`

```
    /* Load SSPI dll into the address space of the calling process */
    if(curlx_verify_windows_version(4, 0, 0, PLATFORM_WINNT, VERSION_EQUAL))
   ...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `VOID`

```
/* We use our own typedef here since some headers might lack these */
typedef PSecurityFunctionTable (APIENTRY *INITSECURITYINTERFACE_FN)(VOID);

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `version`

```
#include "system_win32.h"
#include "version_win32.h"
#include "warnless.h"
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `version_win32`

```
#include "system_win32.h"
#include "version_win32.h"
#include "warnless.h"
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `versions`

```
 * This is used to load the Security Service Provider Interface (SSPI)
 * dynamic link library portably across all Windows versions, without
 * the ne...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `void`

```
 */
CURLcode Curl_sspi_global_init(void)
{
```

[↑ Back to docs](curl_sspi_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Win2K`

```
    /* Security Service Provider Interface (SSPI) functions are located in
     * security.dll on WinNT 4.0 and in secur32.dll on Win9x. Win2K and XP
...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Win9x`

```
    /* Security Service Provider Interface (SSPI) functions are located in
     * security.dll on WinNT 4.0 and in secur32.dll on Win9x. Win2K and XP
...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `WinNT`

```
    /* Security Service Provider Interface (SSPI) functions are located in
     * security.dll on WinNT 4.0 and in secur32.dll on Win9x. Win2K and XP
...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `Windows`

```

/* Handle of security.dll or secur32.dll, depending on Windows version */
HMODULE s_hSecDll = NULL;
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `warnless`

```
#include "version_win32.h"
#include "warnless.h"

```

[↑ Back to docs](curl_sspi_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `without`

```
 * This is used to load the Security Service Provider Interface (SSPI)
 * dynamic link library portably across all Windows versions, without
 * the ne...
```

[↑ Back to docs](curl_sspi_c_docs.md)


## X

### `xcharp_u`

```
{
  xcharp_u useranddomain;
  xcharp_u user, dup_user;
```

[↑ Back to docs](curl_sspi_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `yet`

```

  /* If security interface is not yet initialized try to do this */
  if(!s_hSecDll) {
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sspi_c_docs.md)


## _

### `_tcschr`

```

  user.const_tchar_ptr = _tcschr(useranddomain.const_tchar_ptr, TEXT('\\'));
  if(!user.const_tchar_ptr)
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `_tcsdup`

```
  /* Setup the identity's user and length */
  dup_user.tchar_ptr = _tcsdup(user.tchar_ptr);
  if(!dup_user.tchar_ptr) {
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `_tcslen`

```
  identity->User = dup_user.tbyte_ptr;
  identity->UserLength = curlx_uztoul(_tcslen(dup_user.tchar_ptr));
  dup_user.tchar_ptr = NULL;
```

[↑ Back to docs](curl_sspi_c_docs.md)

### `_tcsncpy`

```
  }
  _tcsncpy(dup_domain.tchar_ptr, domain.tchar_ptr, domlen);
  *(dup_domain.tchar_ptr + domlen) = TEXT('\0');
```

[↑ Back to docs](curl_sspi_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
