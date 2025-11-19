# Keywords Index: version_win32.c

**Source:** `third_party/curl/lib/version_win32.c`
**Total Keywords:** 239

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](version_win32_c_docs.md)

### `APIENTRY`

```

  typedef LONG (APIENTRY *RTLVERIFYVERSIONINFO_FN)
    (struct OUR_OSVERSIONINFOEXW *, ULONG, ULONGLONG);
```

[↑ Back to docs](version_win32_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](version_win32_c_docs.md)

### `always`

```
  if(matched && (platform == PLATFORM_WINDOWS)) {
    /* we are always running on PLATFORM_WINNT */
    matched = FALSE;
```

[↑ Back to docs](version_win32_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](version_win32_c_docs.md)

### `application`

```
  /* Later versions of Windows have version functions that may not return the
     real version of Windows unless the application is so manifested. We...
```

[↑ Back to docs](version_win32_c_docs.md)

### `apps`

```
#if defined(CURL_WINDOWS_APP)
  /* We have no way to determine the Windows version from Windows apps,
     so let's assume we are running on the targe...
```

[↑ Back to docs](version_win32_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](version_win32_c_docs.md)

### `assume`

```
  /* We have no way to determine the Windows version from Windows apps,
     so let's assume we are running on the target Windows version. */
  const ...
```

[↑ Back to docs](version_win32_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](version_win32_c_docs.md)


## B

### `BUILDING_LIBCURL`

```
/* The last 2 #include files should be in this order */
#ifdef BUILDING_LIBCURL
#include "curl_memory.h"
```

[↑ Back to docs](version_win32_c_docs.md)

### `BYTE`

```
  struct OUR_OSVERSIONINFOEXW osver;
  BYTE majorCondition;
  BYTE minorCondition;
```

[↑ Back to docs](version_win32_c_docs.md)

### `Build`

```
  ULONG  dwMinorVersion;
  ULONG  dwBuildNumber;
  ULONG  dwPlatformId;
```

[↑ Back to docs](version_win32_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](version_win32_c_docs.md)

### `because`

```
  static RTLVERIFYVERSIONINFO_FN pRtlVerifyVersionInfo;
  static bool onetime = true; /* safe because first call is during init */

```

[↑ Back to docs](version_win32_c_docs.md)

### `bool`

```
 */
bool curlx_verify_windows_version(const unsigned int majorVersion,
                                  const unsigned int minorVersion,
```

[↑ Back to docs](version_win32_c_docs.md)

### `break`

```
    matched = targetVersion < fullVersion;
    break;

```

[↑ Back to docs](version_win32_c_docs.md)

### `build`

```
 * minorVersion [in] - The minor version number.
 * buildVersion [in] - The build version number. If 0, this parameter is
 *                     ignor...
```

[↑ Back to docs](version_win32_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](version_win32_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](version_win32_c_docs.md)

### `CURLX_FUNCTION_CAST`

```
  if(onetime) {
    pRtlVerifyVersionInfo = CURLX_FUNCTION_CAST(RTLVERIFYVERSIONINFO_FN,
      (GetProcAddress(GetModuleHandleA("ntdll"), "RtlVerifyVe...
```

[↑ Back to docs](version_win32_c_docs.md)

### `CURL_WINDOWS_APP`

```

#if defined(CURL_WINDOWS_APP)
  /* We have no way to determine the Windows version from Windows apps,
```

[↑ Back to docs](version_win32_c_docs.md)

### `Compare`

```

  /* Compare the build number separately. VerifyVersionInfo normally compares
     major.minor in hierarchical order (eg 1.9 is less than 2.0) but do...
```

[↑ Back to docs](version_win32_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](version_win32_c_docs.md)

### `call`

```
  static RTLVERIFYVERSIONINFO_FN pRtlVerifyVersionInfo;
  static bool onetime = true; /* safe because first call is during init */

```

[↑ Back to docs](version_win32_c_docs.md)

### `case`

```
  switch(condition) {
  case VERSION_LESS_THAN:
    matched = targetVersion < fullVersion;
```

[↑ Back to docs](version_win32_c_docs.md)

### `checking`

```
 * condition    [in] - The test condition used to specifier whether we are
 *                     checking a version less than, equal to or greater th...
```

[↑ Back to docs](version_win32_c_docs.md)

### `com`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](version_win32_c_docs.md)

### `compares`

```

  /* Compare the build number separately. VerifyVersionInfo normally compares
     major.minor in hierarchical order (eg 1.9 is less than 2.0) but do...
```

[↑ Back to docs](version_win32_c_docs.md)

### `comparison`

```
     do the same for build (eg 1.9 build 222 is not less than 2.0 build 111).
     Build comparison is only needed when build numbers are equal (eg 1....
```

[↑ Back to docs](version_win32_c_docs.md)

### `condition`

```
 * platform     [in] - The optional platform identifier.
 * condition    [in] - The test condition used to specifier whether we are
 *                ...
```

[↑ Back to docs](version_win32_c_docs.md)

### `const`

```
 */
bool curlx_verify_windows_version(const unsigned int majorVersion,
                                  const unsigned int minorVersion,
```

[↑ Back to docs](version_win32_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](version_win32_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](version_win32_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](version_win32_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](version_win32_c_docs.md)

### `curl_memory`

```
#ifdef BUILDING_LIBCURL
#include "curl_memory.h"
#endif
```

[↑ Back to docs](version_win32_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](version_win32_c_docs.md)

### `curlx_verify_windows_version`

```
/*
 * curlx_verify_windows_version()
 *
```

[↑ Back to docs](version_win32_c_docs.md)


## D

### `DWORD`

```
  BYTE spMinorCondition;
  DWORD dwTypeMask = VER_MAJORVERSION | VER_MINORVERSION |
                     VER_SERVICEPACKMAJOR | VER_SERVICEPACKMINOR;
```

[↑ Back to docs](version_win32_c_docs.md)

### `default`

```

      default: /* like platform == PLATFORM_DONT_CARE */
        break;
```

[↑ Back to docs](version_win32_c_docs.md)

### `defined`

```

#if defined(_WIN32)

```

[↑ Back to docs](version_win32_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](version_win32_c_docs.md)

### `determine`

```
#if defined(CURL_WINDOWS_APP)
  /* We have no way to determine the Windows version from Windows apps,
     so let's assume we are running on the targe...
```

[↑ Back to docs](version_win32_c_docs.md)

### `different`

```
     possible. Note though the function signatures have underlying fundamental
     types that are the same, the return values are different. */
  if(...
```

[↑ Back to docs](version_win32_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](version_win32_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](version_win32_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](version_win32_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](version_win32_c_docs.md)

### `does`

```
  /* Compare the build number separately. VerifyVersionInfo normally compares
     major.minor in hierarchical order (eg 1.9 is less than 2.0) but doe...
```

[↑ Back to docs](version_win32_c_docs.md)

### `during`

```
  static RTLVERIFYVERSIONINFO_FN pRtlVerifyVersionInfo;
  static bool onetime = true; /* safe because first call is during init */

```

[↑ Back to docs](version_win32_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](version_win32_c_docs.md)

### `elif`

```
  }
#elif !defined(_WIN32_WINNT) || !defined(_WIN32_WINNT_WIN2K) || \
    (_WIN32_WINNT < _WIN32_WINNT_WIN2K)
```

[↑ Back to docs](version_win32_c_docs.md)

### `else`

```
  }
#else
  ULONGLONG cm = 0;
```

[↑ Back to docs](version_win32_c_docs.md)

### `endif`

```
#include "curl_memory.h"
#endif
#include "memdebug.h"
```

[↑ Back to docs](version_win32_c_docs.md)

### `equal`

```
 * condition    [in] - The test condition used to specifier whether we are
 *                     checking a version less than, equal to or greater th...
```

[↑ Back to docs](version_win32_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](version_win32_c_docs.md)


## F

### `FALSE`

```
 *
 * Returns TRUE if matched; otherwise FALSE.
 */
```

[↑ Back to docs](version_win32_c_docs.md)

### `Find`

```

  /* Find out Windows version */
  if(GetVersionEx(&osver)) {
```

[↑ Back to docs](version_win32_c_docs.md)

### `false`

```
      (GetProcAddress(GetModuleHandleA("ntdll"), "RtlVerifyVersionInfo")));
    onetime = false;
  }
```

[↑ Back to docs](version_win32_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](version_win32_c_docs.md)

### `files`

```

/* The last 2 #include files should be in this order */
#ifdef BUILDING_LIBCURL
```

[↑ Back to docs](version_win32_c_docs.md)

### `first`

```
  static RTLVERIFYVERSIONINFO_FN pRtlVerifyVersionInfo;
  static bool onetime = true; /* safe because first call is during init */

```

[↑ Back to docs](version_win32_c_docs.md)

### `for`

```

/* This Unicode version struct works for VerifyVersionInfoW (OSVERSIONINFOEXW)
   and RtlVerifyVersionInfo (RTLOSVERSIONINFOEXW) */
```

[↑ Back to docs](version_win32_c_docs.md)

### `from`

```
#if defined(CURL_WINDOWS_APP)
  /* We have no way to determine the Windows version from Windows apps,
     so let's assume we are running on the targe...
```

[↑ Back to docs](version_win32_c_docs.md)

### `function`

```

  /* Later versions of Windows have version functions that may not return the
     real version of Windows unless the application is so manifested. W...
```

[↑ Back to docs](version_win32_c_docs.md)

### `functions`

```

  /* Later versions of Windows have version functions that may not return the
     real version of Windows unless the application is so manifested. W...
```

[↑ Back to docs](version_win32_c_docs.md)

### `fundamental`

```
     the real version always, so we use the Rtl variant of the function when
     possible. Note though the function signatures have underlying fundam...
```

[↑ Back to docs](version_win32_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](version_win32_c_docs.md)


## G

### `GetModuleHandleA`

```
    pRtlVerifyVersionInfo = CURLX_FUNCTION_CAST(RTLVERIFYVERSIONINFO_FN,
      (GetProcAddress(GetModuleHandleA("ntdll"), "RtlVerifyVersionInfo")));
 ...
```

[↑ Back to docs](version_win32_c_docs.md)

### `GetProcAddress`

```
    pRtlVerifyVersionInfo = CURLX_FUNCTION_CAST(RTLVERIFYVERSIONINFO_FN,
      (GetProcAddress(GetModuleHandleA("ntdll"), "RtlVerifyVersionInfo")));
 ...
```

[↑ Back to docs](version_win32_c_docs.md)

### `GetVersionEx`

```
  /* Find out Windows version */
  if(GetVersionEx(&osver)) {
    /* Verify the Operating System version number */
```

[↑ Back to docs](version_win32_c_docs.md)

### `greater`

```
 * condition    [in] - The test condition used to specifier whether we are
 *                     checking a version less than, equal to or greater th...
```

[↑ Back to docs](version_win32_c_docs.md)


## H

### `Holme`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](version_win32_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](version_win32_c_docs.md)

### `hierarchical`

```
  /* Compare the build number separately. VerifyVersionInfo normally compares
     major.minor in hierarchical order (eg 1.9 is less than 2.0) but doe...
```

[↑ Back to docs](version_win32_c_docs.md)

### `hotmail`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](version_win32_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](version_win32_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](version_win32_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](version_win32_c_docs.md)

### `identifier`

```
 *                     ignored.
 * platform     [in] - The optional platform identifier.
 * condition    [in] - The test condition used to specifier w...
```

[↑ Back to docs](version_win32_c_docs.md)

### `ifdef`

```
/* The last 2 #include files should be in this order */
#ifdef BUILDING_LIBCURL
#include "curl_memory.h"
```

[↑ Back to docs](version_win32_c_docs.md)

### `ignored`

```
 * buildVersion [in] - The build version number. If 0, this parameter is
 *                     ignored.
 * platform     [in] - The optional platform ...
```

[↑ Back to docs](version_win32_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](version_win32_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](version_win32_c_docs.md)

### `init`

```
  static RTLVERIFYVERSIONINFO_FN pRtlVerifyVersionInfo;
  static bool onetime = true; /* safe because first call is during init */

```

[↑ Back to docs](version_win32_c_docs.md)

### `int`

```
 */
bool curlx_verify_windows_version(const unsigned int majorVersion,
                                  const unsigned int minorVersion,
```

[↑ Back to docs](version_win32_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](version_win32_c_docs.md)


## L

### `LONG`

```
struct OUR_OSVERSIONINFOEXW {
  ULONG  dwOSVersionInfoSize;
  ULONG  dwMajorVersion;
```

[↑ Back to docs](version_win32_c_docs.md)

### `Later`

```

  /* Later versions of Windows have version functions that may not return the
     real version of Windows unless the application is so manifested. W...
```

[↑ Back to docs](version_win32_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](version_win32_c_docs.md)

### `last`

```

/* The last 2 #include files should be in this order */
#ifdef BUILDING_LIBCURL
```

[↑ Back to docs](version_win32_c_docs.md)

### `less`

```
#include "version_win32.h"
#include "warnless.h"

```

[↑ Back to docs](version_win32_c_docs.md)

### `let`

```
  /* We have no way to determine the Windows version from Windows apps,
     so let's assume we are running on the target Windows version. */
  const ...
```

[↑ Back to docs](version_win32_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](version_win32_c_docs.md)

### `like`

```

      default: /* like platform == PLATFORM_DONT_CARE */
        break;
```

[↑ Back to docs](version_win32_c_docs.md)


## M

### `MAKEWORD`

```
     so let's assume we are running on the target Windows version. */
  const WORD fullVersion = MAKEWORD(minorVersion, majorVersion);
  const WORD ta...
```

[↑ Back to docs](version_win32_c_docs.md)

### `major`

```
 *
 * majorVersion [in] - The major version number.
 * minorVersion [in] - The minor version number.
```

[↑ Back to docs](version_win32_c_docs.md)

### `manifested`

```
  /* Later versions of Windows have version functions that may not return the
     real version of Windows unless the application is so manifested. We...
```

[↑ Back to docs](version_win32_c_docs.md)

### `matched`

```
 *
 * Returns TRUE if matched; otherwise FALSE.
 */
```

[↑ Back to docs](version_win32_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](version_win32_c_docs.md)

### `memdebug`

```
#endif
#include "memdebug.h"

```

[↑ Back to docs](version_win32_c_docs.md)

### `memset`

```

  memset(&osver, 0, sizeof(osver));
  osver.dwOSVersionInfoSize = sizeof(osver);
```

[↑ Back to docs](version_win32_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](version_win32_c_docs.md)

### `minor`

```
 * majorVersion [in] - The major version number.
 * minorVersion [in] - The minor version number.
 * buildVersion [in] - The build version number. If ...
```

[↑ Back to docs](version_win32_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](version_win32_c_docs.md)


## N

### `Note`

```
     the real version always, so we use the Rtl variant of the function when
     possible. Note though the function signatures have underlying fundam...
```

[↑ Back to docs](version_win32_c_docs.md)

### `necessary`

```

    /* Verify the platform identifier (if necessary) */
    if(matched) {
```

[↑ Back to docs](version_win32_c_docs.md)

### `needed`

```
     do the same for build (eg 1.9 build 222 is not less than 2.0 build 111).
     Build comparison is only needed when build numbers are equal (eg 1....
```

[↑ Back to docs](version_win32_c_docs.md)

### `normally`

```

  /* Compare the build number separately. VerifyVersionInfo normally compares
     major.minor in hierarchical order (eg 1.9 is less than 2.0) but do...
```

[↑ Back to docs](version_win32_c_docs.md)

### `not`

```

  /* Later versions of Windows have version functions that may not return the
     real version of Windows unless the application is so manifested. W...
```

[↑ Back to docs](version_win32_c_docs.md)

### `ntdll`

```
    pRtlVerifyVersionInfo = CURLX_FUNCTION_CAST(RTLVERIFYVERSIONINFO_FN,
      (GetProcAddress(GetModuleHandleA("ntdll"), "RtlVerifyVersionInfo")));
 ...
```

[↑ Back to docs](version_win32_c_docs.md)

### `number`

```
 *
 * majorVersion [in] - The major version number.
 * minorVersion [in] - The minor version number.
```

[↑ Back to docs](version_win32_c_docs.md)

### `numbers`

```
 *                     what is specified in the major and minor version
 *                     numbers.
 *
```

[↑ Back to docs](version_win32_c_docs.md)


## O

### `OSVERSIONINFO`

```

/* This Unicode version struct works for VerifyVersionInfoW (OSVERSIONINFOEXW)
   and RtlVerifyVersionInfo (RTLOSVERSIONINFOEXW) */
```

[↑ Back to docs](version_win32_c_docs.md)

### `OSVERSIONINFOEXW`

```

/* This Unicode version struct works for VerifyVersionInfoW (OSVERSIONINFOEXW)
   and RtlVerifyVersionInfo (RTLOSVERSIONINFOEXW) */
```

[↑ Back to docs](version_win32_c_docs.md)

### `OUR_OSVERSIONINFOEXW`

```
   and RtlVerifyVersionInfo (RTLOSVERSIONINFOEXW) */
struct OUR_OSVERSIONINFOEXW {
  ULONG  dwOSVersionInfoSize;
```

[↑ Back to docs](version_win32_c_docs.md)

### `Operating`

```
  if(GetVersionEx(&osver)) {
    /* Verify the Operating System version number */
    switch(condition) {
```

[↑ Back to docs](version_win32_c_docs.md)

### `onetime`

```
  static RTLVERIFYVERSIONINFO_FN pRtlVerifyVersionInfo;
  static bool onetime = true; /* safe because first call is during init */

```

[↑ Back to docs](version_win32_c_docs.md)

### `only`

```
     do the same for build (eg 1.9 build 222 is not less than 2.0 build 111).
     Build comparison is only needed when build numbers are equal (eg 1....
```

[↑ Back to docs](version_win32_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](version_win32_c_docs.md)

### `optional`

```
 *                     ignored.
 * platform     [in] - The optional platform identifier.
 * condition    [in] - The test condition used to specifier w...
```

[↑ Back to docs](version_win32_c_docs.md)

### `order`

```

/* The last 2 #include files should be in this order */
#ifdef BUILDING_LIBCURL
```

[↑ Back to docs](version_win32_c_docs.md)

### `osver`

```
    (_WIN32_WINNT < _WIN32_WINNT_WIN2K)
  OSVERSIONINFO osver;

```

[↑ Back to docs](version_win32_c_docs.md)

### `otherwise`

```
 *
 * Returns TRUE if matched; otherwise FALSE.
 */
```

[↑ Back to docs](version_win32_c_docs.md)

### `out`

```

  /* Find out Windows version */
  if(GetVersionEx(&osver)) {
```

[↑ Back to docs](version_win32_c_docs.md)


## P

### `PLATFORM_DONT_CARE`

```

      default: /* like platform == PLATFORM_DONT_CARE */
        break;
```

[↑ Back to docs](version_win32_c_docs.md)

### `PLATFORM_WINDOWS`

```

  if(matched && (platform == PLATFORM_WINDOWS)) {
    /* we are always running on PLATFORM_WINNT */
```

[↑ Back to docs](version_win32_c_docs.md)

### `PLATFORM_WINNT`

```
  if(matched && (platform == PLATFORM_WINDOWS)) {
    /* we are always running on PLATFORM_WINNT */
    matched = FALSE;
```

[↑ Back to docs](version_win32_c_docs.md)

### `Parameters`

```
 *
 * Parameters:
 *
```

[↑ Back to docs](version_win32_c_docs.md)

### `PlatformIdentifier`

```
                                  const unsigned int buildVersion,
                                  const PlatformIdentifier platform,
              ...
```

[↑ Back to docs](version_win32_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](version_win32_c_docs.md)

### `parameter`

```
 * minorVersion [in] - The minor version number.
 * buildVersion [in] - The build version number. If 0, this parameter is
 *                     ignor...
```

[↑ Back to docs](version_win32_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](version_win32_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](version_win32_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](version_win32_c_docs.md)

### `platform`

```
 *                     ignored.
 * platform     [in] - The optional platform identifier.
 * condition    [in] - The test condition used to specifier w...
```

[↑ Back to docs](version_win32_c_docs.md)

### `possible`

```
     the real version always, so we use the Rtl variant of the function when
     possible. Note though the function signatures have underlying fundam...
```

[↑ Back to docs](version_win32_c_docs.md)

### `prefer`

```
  /* Later versions of Windows have version functions that may not return the
     real version of Windows unless the application is so manifested. We...
```

[↑ Back to docs](version_win32_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](version_win32_c_docs.md)


## R

### `RTLOSVERSIONINFOEXW`

```
/* This Unicode version struct works for VerifyVersionInfoW (OSVERSIONINFOEXW)
   and RtlVerifyVersionInfo (RTLOSVERSIONINFOEXW) */
struct OUR_OSVERSI...
```

[↑ Back to docs](version_win32_c_docs.md)

### `RTLVERIFYVERSIONINFO_FN`

```

  typedef LONG (APIENTRY *RTLVERIFYVERSIONINFO_FN)
    (struct OUR_OSVERSIONINFOEXW *, ULONG, ULONGLONG);
```

[↑ Back to docs](version_win32_c_docs.md)

### `Returns`

```
 *
 * Returns TRUE if matched; otherwise FALSE.
 */
```

[↑ Back to docs](version_win32_c_docs.md)

### `Rtl`

```
/* This Unicode version struct works for VerifyVersionInfoW (OSVERSIONINFOEXW)
   and RtlVerifyVersionInfo (RTLOSVERSIONINFOEXW) */
struct OUR_OSVERSI...
```

[↑ Back to docs](version_win32_c_docs.md)

### `RtlVerifyVersionInfo`

```
/* This Unicode version struct works for VerifyVersionInfoW (OSVERSIONINFOEXW)
   and RtlVerifyVersionInfo (RTLOSVERSIONINFOEXW) */
struct OUR_OSVERSI...
```

[↑ Back to docs](version_win32_c_docs.md)

### `real`

```
  /* Later versions of Windows have version functions that may not return the
     real version of Windows unless the application is so manifested. We...
```

[↑ Back to docs](version_win32_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](version_win32_c_docs.md)

### `return`

```
  default:
    return FALSE;
  }
```

[↑ Back to docs](version_win32_c_docs.md)

### `running`

```
 *
 * This is used to verify if we are running on a specific windows version.
 *
```

[↑ Back to docs](version_win32_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](version_win32_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](version_win32_c_docs.md)

### `Steve`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](version_win32_c_docs.md)

### `System`

```
  if(GetVersionEx(&osver)) {
    /* Verify the Operating System version number */
    switch(condition) {
```

[↑ Back to docs](version_win32_c_docs.md)

### `safe`

```
  static RTLVERIFYVERSIONINFO_FN pRtlVerifyVersionInfo;
  static bool onetime = true; /* safe because first call is during init */

```

[↑ Back to docs](version_win32_c_docs.md)

### `same`

```
     possible. Note though the function signatures have underlying fundamental
     types that are the same, the return values are different. */
  if(...
```

[↑ Back to docs](version_win32_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](version_win32_c_docs.md)

### `separately`

```

  /* Compare the build number separately. VerifyVersionInfo normally compares
     major.minor in hierarchical order (eg 1.9 is less than 2.0) but do...
```

[↑ Back to docs](version_win32_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](version_win32_c_docs.md)

### `signatures`

```
     the real version always, so we use the Rtl variant of the function when
     possible. Note though the function signatures have underlying fundam...
```

[↑ Back to docs](version_win32_c_docs.md)

### `sizeof`

```

  memset(&osver, 0, sizeof(osver));
  osver.dwOSVersionInfoSize = sizeof(osver);
```

[↑ Back to docs](version_win32_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](version_win32_c_docs.md)

### `specific`

```
 *
 * This is used to verify if we are running on a specific windows version.
 *
```

[↑ Back to docs](version_win32_c_docs.md)

### `specified`

```
 *                     checking a version less than, equal to or greater than
 *                     what is specified in the major and minor version
...
```

[↑ Back to docs](version_win32_c_docs.md)

### `specifier`

```
 * platform     [in] - The optional platform identifier.
 * condition    [in] - The test condition used to specifier whether we are
 *                ...
```

[↑ Back to docs](version_win32_c_docs.md)

### `static`

```
    (struct OUR_OSVERSIONINFOEXW *, ULONG, ULONGLONG);
  static RTLVERIFYVERSIONINFO_FN pRtlVerifyVersionInfo;
  static bool onetime = true; /* safe b...
```

[↑ Back to docs](version_win32_c_docs.md)

### `steve_holme`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](version_win32_c_docs.md)

### `struct`

```

/* This Unicode version struct works for VerifyVersionInfoW (OSVERSIONINFOEXW)
   and RtlVerifyVersionInfo (RTLOSVERSIONINFOEXW) */
```

[↑ Back to docs](version_win32_c_docs.md)

### `switch`

```

  switch(condition) {
  case VERSION_LESS_THAN:
```

[↑ Back to docs](version_win32_c_docs.md)


## T

### `TRUE`

```
 *
 * Returns TRUE if matched; otherwise FALSE.
 */
```

[↑ Back to docs](version_win32_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](version_win32_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](version_win32_c_docs.md)

### `target`

```
  /* We have no way to determine the Windows version from Windows apps,
     so let's assume we are running on the target Windows version. */
  const ...
```

[↑ Back to docs](version_win32_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](version_win32_c_docs.md)

### `test`

```
 * platform     [in] - The optional platform identifier.
 * condition    [in] - The test condition used to specifier whether we are
 *                ...
```

[↑ Back to docs](version_win32_c_docs.md)

### `than`

```
 * condition    [in] - The test condition used to specifier whether we are
 *                     checking a version less than, equal to or greater th...
```

[↑ Back to docs](version_win32_c_docs.md)

### `that`

```

  /* Later versions of Windows have version functions that may not return the
     real version of Windows unless the application is so manifested. W...
```

[↑ Back to docs](version_win32_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](version_win32_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](version_win32_c_docs.md)

### `though`

```
     the real version always, so we use the Rtl variant of the function when
     possible. Note though the function signatures have underlying fundam...
```

[↑ Back to docs](version_win32_c_docs.md)

### `true`

```
  static RTLVERIFYVERSIONINFO_FN pRtlVerifyVersionInfo;
  static bool onetime = true; /* safe because first call is during init */

```

[↑ Back to docs](version_win32_c_docs.md)

### `typedef`

```

  typedef LONG (APIENTRY *RTLVERIFYVERSIONINFO_FN)
    (struct OUR_OSVERSIONINFOEXW *, ULONG, ULONGLONG);
```

[↑ Back to docs](version_win32_c_docs.md)

### `types`

```
     possible. Note though the function signatures have underlying fundamental
     types that are the same, the return values are different. */
  if(...
```

[↑ Back to docs](version_win32_c_docs.md)


## U

### `UCHAR`

```
  USHORT wSuiteMask;
  UCHAR  wProductType;
  UCHAR  wReserved;
```

[↑ Back to docs](version_win32_c_docs.md)

### `ULONG`

```
struct OUR_OSVERSIONINFOEXW {
  ULONG  dwOSVersionInfoSize;
  ULONG  dwMajorVersion;
```

[↑ Back to docs](version_win32_c_docs.md)

### `ULONGLONG`

```
#else
  ULONGLONG cm = 0;
  struct OUR_OSVERSIONINFOEXW osver;
```

[↑ Back to docs](version_win32_c_docs.md)

### `USHORT`

```
  WCHAR  szCSDVersion[128];
  USHORT wServicePackMajor;
  USHORT wServicePackMinor;
```

[↑ Back to docs](version_win32_c_docs.md)

### `Unicode`

```

/* This Unicode version struct works for VerifyVersionInfoW (OSVERSIONINFOEXW)
   and RtlVerifyVersionInfo (RTLOSVERSIONINFOEXW) */
```

[↑ Back to docs](version_win32_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](version_win32_c_docs.md)

### `underlying`

```
     the real version always, so we use the Rtl variant of the function when
     possible. Note though the function signatures have underlying fundam...
```

[↑ Back to docs](version_win32_c_docs.md)

### `unless`

```
  /* Later versions of Windows have version functions that may not return the
     real version of Windows unless the application is so manifested. We...
```

[↑ Back to docs](version_win32_c_docs.md)

### `unsigned`

```
 */
bool curlx_verify_windows_version(const unsigned int majorVersion,
                                  const unsigned int minorVersion,
```

[↑ Back to docs](version_win32_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](version_win32_c_docs.md)

### `used`

```
 *
 * This is used to verify if we are running on a specific windows version.
 *
```

[↑ Back to docs](version_win32_c_docs.md)


## V

### `VERSION_EQUAL`

```

  case VERSION_EQUAL:
    matched = targetVersion == fullVersion;
```

[↑ Back to docs](version_win32_c_docs.md)

### `VERSION_GREATER_THAN`

```

  case VERSION_GREATER_THAN_EQUAL:
    matched = targetVersion >= fullVersion;
```

[↑ Back to docs](version_win32_c_docs.md)

### `VERSION_GREATER_THAN_EQUAL`

```

  case VERSION_GREATER_THAN_EQUAL:
    matched = targetVersion >= fullVersion;
```

[↑ Back to docs](version_win32_c_docs.md)

### `VERSION_LESS_THAN`

```
  switch(condition) {
  case VERSION_LESS_THAN:
    matched = targetVersion < fullVersion;
```

[↑ Back to docs](version_win32_c_docs.md)

### `VERSION_LESS_THAN_EQUAL`

```

  case VERSION_LESS_THAN_EQUAL:
    matched = targetVersion <= fullVersion;
```

[↑ Back to docs](version_win32_c_docs.md)

### `VER_BUILDNUMBER`

```

    cm = VerSetConditionMask(0, VER_BUILDNUMBER, buildCondition);
    dwTypeMask = VER_BUILDNUMBER;
```

[↑ Back to docs](version_win32_c_docs.md)

### `VER_EQUAL`

```
  case VERSION_EQUAL:
    majorCondition = VER_EQUAL;
    minorCondition = VER_EQUAL;
```

[↑ Back to docs](version_win32_c_docs.md)

### `VER_GREATER`

```
    buildCondition = VER_EQUAL;
    spMajorCondition = VER_GREATER_EQUAL;
    spMinorCondition = VER_GREATER_EQUAL;
```

[↑ Back to docs](version_win32_c_docs.md)

### `VER_GREATER_EQUAL`

```
    buildCondition = VER_EQUAL;
    spMajorCondition = VER_GREATER_EQUAL;
    spMinorCondition = VER_GREATER_EQUAL;
```

[↑ Back to docs](version_win32_c_docs.md)

### `VER_LESS`

```
  case VERSION_LESS_THAN:
    majorCondition = VER_LESS;
    minorCondition = VER_LESS;
```

[↑ Back to docs](version_win32_c_docs.md)

### `VER_LESS_EQUAL`

```
    buildCondition = VER_LESS;
    spMajorCondition = VER_LESS_EQUAL;
    spMinorCondition = VER_LESS_EQUAL;
```

[↑ Back to docs](version_win32_c_docs.md)

### `VER_MAJORVERSION`

```
  BYTE spMinorCondition;
  DWORD dwTypeMask = VER_MAJORVERSION | VER_MINORVERSION |
                     VER_SERVICEPACKMAJOR | VER_SERVICEPACKMINOR;
```

[↑ Back to docs](version_win32_c_docs.md)

### `VER_MINORVERSION`

```
  BYTE spMinorCondition;
  DWORD dwTypeMask = VER_MAJORVERSION | VER_MINORVERSION |
                     VER_SERVICEPACKMAJOR | VER_SERVICEPACKMINOR;
```

[↑ Back to docs](version_win32_c_docs.md)

### `VER_PLATFORMID`

```
  if(platform != PLATFORM_DONT_CARE) {
    cm = VerSetConditionMask(cm, VER_PLATFORMID, VER_EQUAL);
    dwTypeMask |= VER_PLATFORMID;
```

[↑ Back to docs](version_win32_c_docs.md)

### `VER_PLATFORM_WIN32_NT`

```
      case PLATFORM_WINNT:
        if(osver.dwPlatformId != VER_PLATFORM_WIN32_NT)
          matched = FALSE;
```

[↑ Back to docs](version_win32_c_docs.md)

### `VER_PLATFORM_WIN32_WINDOWS`

```
      case PLATFORM_WINDOWS:
        if(osver.dwPlatformId != VER_PLATFORM_WIN32_WINDOWS)
          matched = FALSE;
```

[↑ Back to docs](version_win32_c_docs.md)

### `VER_SERVICEPACKMAJOR`

```
  DWORD dwTypeMask = VER_MAJORVERSION | VER_MINORVERSION |
                     VER_SERVICEPACKMAJOR | VER_SERVICEPACKMINOR;

```

[↑ Back to docs](version_win32_c_docs.md)

### `VER_SERVICEPACKMINOR`

```
  DWORD dwTypeMask = VER_MAJORVERSION | VER_MINORVERSION |
                     VER_SERVICEPACKMAJOR | VER_SERVICEPACKMINOR;

```

[↑ Back to docs](version_win32_c_docs.md)

### `VerSetConditionMask`

```

  cm = VerSetConditionMask(cm, VER_MAJORVERSION, majorCondition);
  cm = VerSetConditionMask(cm, VER_MINORVERSION, minorCondition);
```

[↑ Back to docs](version_win32_c_docs.md)

### `Verify`

```

/* This Unicode version struct works for VerifyVersionInfoW (OSVERSIONINFOEXW)
   and RtlVerifyVersionInfo (RTLOSVERSIONINFOEXW) */
```

[↑ Back to docs](version_win32_c_docs.md)

### `VerifyVersionInfo`

```

/* This Unicode version struct works for VerifyVersionInfoW (OSVERSIONINFOEXW)
   and RtlVerifyVersionInfo (RTLOSVERSIONINFOEXW) */
```

[↑ Back to docs](version_win32_c_docs.md)

### `VerifyVersionInfoW`

```

/* This Unicode version struct works for VerifyVersionInfoW (OSVERSIONINFOEXW)
   and RtlVerifyVersionInfo (RTLOSVERSIONINFOEXW) */
```

[↑ Back to docs](version_win32_c_docs.md)

### `VersionCondition`

```
                                  const PlatformIdentifier platform,
                                  const VersionCondition condition)
{
```

[↑ Back to docs](version_win32_c_docs.md)

### `values`

```
     possible. Note though the function signatures have underlying fundamental
     types that are the same, the return values are different. */
  if(...
```

[↑ Back to docs](version_win32_c_docs.md)

### `variant`

```
     real version of Windows unless the application is so manifested. We prefer
     the real version always, so we use the Rtl variant of the functio...
```

[↑ Back to docs](version_win32_c_docs.md)

### `verify`

```
/*
 * curlx_verify_windows_version()
 *
```

[↑ Back to docs](version_win32_c_docs.md)

### `version`

```
#include <curl/curl.h>
#include "version_win32.h"
#include "warnless.h"
```

[↑ Back to docs](version_win32_c_docs.md)

### `version_win32`

```
#include <curl/curl.h>
#include "version_win32.h"
#include "warnless.h"
```

[↑ Back to docs](version_win32_c_docs.md)

### `versions`

```

  /* Later versions of Windows have version functions that may not return the
     real version of Windows unless the application is so manifested. W...
```

[↑ Back to docs](version_win32_c_docs.md)

### `void`

```

  (void)buildVersion;

```

[↑ Back to docs](version_win32_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](version_win32_c_docs.md)

### `WCHAR`

```
  ULONG  dwPlatformId;
  WCHAR  szCSDVersion[128];
  USHORT wServicePackMajor;
```

[↑ Back to docs](version_win32_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](version_win32_c_docs.md)

### `WORD`

```
     so let's assume we are running on the target Windows version. */
  const WORD fullVersion = MAKEWORD(minorVersion, majorVersion);
  const WORD ta...
```

[↑ Back to docs](version_win32_c_docs.md)

### `Windows`

```
#if defined(CURL_WINDOWS_APP)
  /* We have no way to determine the Windows version from Windows apps,
     so let's assume we are running on the targe...
```

[↑ Back to docs](version_win32_c_docs.md)

### `warnless`

```
#include "version_win32.h"
#include "warnless.h"

```

[↑ Back to docs](version_win32_c_docs.md)

### `way`

```
#if defined(CURL_WINDOWS_APP)
  /* We have no way to determine the Windows version from Windows apps,
     so let's assume we are running on the targe...
```

[↑ Back to docs](version_win32_c_docs.md)

### `what`

```
 *                     checking a version less than, equal to or greater than
 *                     what is specified in the major and minor version
...
```

[↑ Back to docs](version_win32_c_docs.md)

### `when`

```
     real version of Windows unless the application is so manifested. We prefer
     the real version always, so we use the Rtl variant of the functio...
```

[↑ Back to docs](version_win32_c_docs.md)

### `whether`

```
 * platform     [in] - The optional platform identifier.
 * condition    [in] - The test condition used to specifier whether we are
 *                ...
```

[↑ Back to docs](version_win32_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](version_win32_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](version_win32_c_docs.md)

### `windows`

```
/*
 * curlx_verify_windows_version()
 *
```

[↑ Back to docs](version_win32_c_docs.md)

### `works`

```

/* This Unicode version struct works for VerifyVersionInfoW (OSVERSIONINFOEXW)
   and RtlVerifyVersionInfo (RTLOSVERSIONINFOEXW) */
```

[↑ Back to docs](version_win32_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](version_win32_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](version_win32_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
