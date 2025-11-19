# Keywords Index: system_win32.c

**Source:** `third_party/curl/lib/system_win32.c`
**Total Keywords:** 322

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](system_win32_c_docs.md)

### `API`

```
/* We use our own typedef here since some headers might lack these */
typedef HMODULE (APIENTRY *LOADLIBRARYEX_FN)(LPCTSTR, HANDLE, DWORD);

```

[↑ Back to docs](system_win32_c_docs.md)

### `APIENTRY`

```
/* We use our own typedef here since some headers might lack these */
typedef HMODULE (APIENTRY *LOADLIBRARYEX_FN)(LPCTSTR, HANDLE, DWORD);

```

[↑ Back to docs](system_win32_c_docs.md)

### `AddDllDirectory`

```
     Server 2008 R2 with this patch or natively on Windows 8 and above */
  else if(pLoadLibraryEx && GetProcAddress(hKernel32, "AddDllDirectory")) {
...
```

[↑ Back to docs](system_win32_c_docs.md)

### `Allocate`

```
    if(systemdirlen) {
      /* Allocate space for the full DLL path (Room for the null terminator
         is included in systemdirlen) */
```

[↑ Back to docs](system_win32_c_docs.md)

### `Any`

```
  /* CURL_GLOBAL_WIN32 controls the *optional* part of the initialization which
     is just for Winsock at the moment. Any required win32 initializat...
```

[↑ Back to docs](system_win32_c_docs.md)

### `Attempt`

```

  /* Attempt to find LoadLibraryEx() which is only available on Windows 2000
     and above */
```

[↑ Back to docs](system_win32_c_docs.md)

### `above`

```
  /* Attempt to find LoadLibraryEx() which is only available on Windows 2000
     and above */
  pLoadLibraryEx =
```

[↑ Back to docs](system_win32_c_docs.md)

### `acceptable`

```
    }
    /* The Windows Sockets DLL is acceptable. Proceed. */
#elif defined(USE_LWIPSOCK)
```

[↑ Back to docs](system_win32_c_docs.md)

### `access`

```

  /* Get a handle to kernel32 so we can access it is functions at runtime */
  HMODULE hKernel32 = GetModuleHandle(TEXT("kernel32"));
```

[↑ Back to docs](system_win32_c_docs.md)

### `address`

```
  if(s_hIpHlpApiDll) {
    /* Get the address of the if_nametoindex function */
    IF_NAMETOINDEX_FN pIfNameToIndex =
```

[↑ Back to docs](system_win32_c_docs.md)

### `after`

```
     is just for Winsock at the moment. Any required win32 initialization
     should take place after this block. */
  if(flags & CURL_GLOBAL_WIN32) ...
```

[↑ Back to docs](system_win32_c_docs.md)

### `already`

```

  /* Detect if there is already a path in the filename and load the library if
     there is. Note: Both back slashes and forward slashes have been s...
```

[↑ Back to docs](system_win32_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_win32_c_docs.md)

### `although`

```
     there is. Note: Both back slashes and forward slashes have been supported
     since the earlier days of DOS at an API level although they are no...
```

[↑ Back to docs](system_win32_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_win32_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_win32_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_win32_c_docs.md)


## B

### `BANNEDFUNC`

```
  if(_tcspbrk(filename, TEXT("\\/"))) {
    /** !checksrc! disable BANNEDFUNC 1 **/
    hModule = pLoadLibraryEx ?
```

[↑ Back to docs](system_win32_c_docs.md)

### `Both`

```
  /* Detect if there is already a path in the filename and load the library if
     there is. Note: Both back slashes and forward slashes have been su...
```

[↑ Back to docs](system_win32_c_docs.md)

### `back`

```
  /* Detect if there is already a path in the filename and load the library if
     there is. Note: Both back slashes and forward slashes have been su...
```

[↑ Back to docs](system_win32_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](system_win32_c_docs.md)

### `because`

```
  /* curlx_verify_windows_version must be called during init at least once
     because it has its own initialization routine. */
  if(curlx_verify_wi...
```

[↑ Back to docs](system_win32_c_docs.md)

### `been`

```
  /* Detect if there is already a path in the filename and load the library if
     there is. Note: Both back slashes and forward slashes have been su...
```

[↑ Back to docs](system_win32_c_docs.md)

### `block`

```
     is just for Winsock at the moment. Any required win32 initialization
     should take place after this block. */
  if(flags & CURL_GLOBAL_WIN32) ...
```

[↑ Back to docs](system_win32_c_docs.md)

### `bool`

```
LARGE_INTEGER Curl_freq;
bool Curl_isVistaOrGreater;
bool Curl_isWindows8OrGreater;
```

[↑ Back to docs](system_win32_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_win32_c_docs.md)

### `CURLE_FAILED_INIT`

```
      /* winsock.dll.     */
      return CURLE_FAILED_INIT;

```

[↑ Back to docs](system_win32_c_docs.md)

### `CURLE_OK`

```
  QueryPerformanceFrequency(&Curl_freq);
  return CURLE_OK;
}
```

[↑ Back to docs](system_win32_c_docs.md)

### `CURLX_FUNCTION_CAST`

```
    IF_NAMETOINDEX_FN pIfNameToIndex =
      CURLX_FUNCTION_CAST(IF_NAMETOINDEX_FN,
                          (GetProcAddress(s_hIpHlpApiDll, "if_name...
```

[↑ Back to docs](system_win32_c_docs.md)

### `CURL_GLOBAL_WIN32`

```
#endif
  /* CURL_GLOBAL_WIN32 controls the *optional* part of the initialization which
     is just for Winsock at the moment. Any required win32 init...
```

[↑ Back to docs](system_win32_c_docs.md)

### `CURL_WINDOWS_APP`

```
#ifdef USE_WINSOCK
#ifdef CURL_WINDOWS_APP
  ws2_32Dll = Curl_load_library(TEXT("ws2_32.dll"));
```

[↑ Back to docs](system_win32_c_docs.md)

### `CURLcode`

```
/* Curl_win32_init() performs win32 global initialization */
CURLcode Curl_win32_init(long flags)
{
```

[↑ Back to docs](system_win32_c_docs.md)

### `Calculate`

```
      if(path && GetSystemDirectory(path, systemdirlen)) {
        /* Calculate the full DLL path */
        _tcscpy(path + _tcslen(path), TEXT("\\"))...
```

[↑ Back to docs](system_win32_c_docs.md)

### `CloseHandle`

```
  if(OpenThreadToken(GetCurrentThread(), TOKEN_QUERY, TRUE, &token)) {
    CloseHandle(token);
    return TRUE;
```

[↑ Back to docs](system_win32_c_docs.md)

### `Confirm`

```

    /* Confirm that the Windows Sockets DLL supports what we need.*/
    /* Note that if the DLL supports versions greater */
```

[↑ Back to docs](system_win32_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](system_win32_c_docs.md)

### `Curl_FreeAddrInfoExW`

```
IF_NAMETOINDEX_FN Curl_if_nametoindex = NULL;
FREEADDRINFOEXW_FN Curl_FreeAddrInfoExW = NULL;
GETADDRINFOEXCANCEL_FN Curl_GetAddrInfoExCancel = NULL;
```

[↑ Back to docs](system_win32_c_docs.md)

### `Curl_GetAddrInfoExCancel`

```
FREEADDRINFOEXW_FN Curl_FreeAddrInfoExW = NULL;
GETADDRINFOEXCANCEL_FN Curl_GetAddrInfoExCancel = NULL;
GETADDRINFOEXW_FN Curl_GetAddrInfoExW = NULL;
```

[↑ Back to docs](system_win32_c_docs.md)

### `Curl_GetAddrInfoExW`

```
GETADDRINFOEXCANCEL_FN Curl_GetAddrInfoExCancel = NULL;
GETADDRINFOEXW_FN Curl_GetAddrInfoExW = NULL;

```

[↑ Back to docs](system_win32_c_docs.md)

### `Curl_freq`

```

LARGE_INTEGER Curl_freq;
bool Curl_isVistaOrGreater;
```

[↑ Back to docs](system_win32_c_docs.md)

### `Curl_if_nametoindex`

```
/* Function pointers */
IF_NAMETOINDEX_FN Curl_if_nametoindex = NULL;
FREEADDRINFOEXW_FN Curl_FreeAddrInfoExW = NULL;
```

[↑ Back to docs](system_win32_c_docs.md)

### `Curl_isVistaOrGreater`

```
LARGE_INTEGER Curl_freq;
bool Curl_isVistaOrGreater;
bool Curl_isWindows8OrGreater;
```

[↑ Back to docs](system_win32_c_docs.md)

### `Curl_isWindows8OrGreater`

```
bool Curl_isVistaOrGreater;
bool Curl_isWindows8OrGreater;

```

[↑ Back to docs](system_win32_c_docs.md)

### `Curl_load_library`

```

  s_hIpHlpApiDll = Curl_load_library(TEXT("iphlpapi.dll"));
  if(s_hIpHlpApiDll) {
```

[↑ Back to docs](system_win32_c_docs.md)

### `Curl_sspi_global_cleanup`

```
#ifdef USE_WINDOWS_SSPI
  Curl_sspi_global_cleanup();
#endif
```

[↑ Back to docs](system_win32_c_docs.md)

### `Curl_sspi_global_init`

```
  {
    CURLcode result = Curl_sspi_global_init();
    if(result)
```

[↑ Back to docs](system_win32_c_docs.md)

### `Curl_win32_cleanup`

```

/* Curl_win32_cleanup() is the opposite of Curl_win32_init() */
void Curl_win32_cleanup(long init_flags)
```

[↑ Back to docs](system_win32_c_docs.md)

### `Curl_win32_impersonating`

```

bool Curl_win32_impersonating(void)
{
```

[↑ Back to docs](system_win32_c_docs.md)

### `Curl_win32_init`

```

/* Curl_win32_init() performs win32 global initialization */
CURLcode Curl_win32_init(long flags)
```

[↑ Back to docs](system_win32_c_docs.md)

### `called`

```

  /* curlx_verify_windows_version must be called during init at least once
     because it has its own initialization routine. */
```

[↑ Back to docs](system_win32_c_docs.md)

### `can`

```

  /* Get a handle to kernel32 so we can access it is functions at runtime */
  HMODULE hKernel32 = GetModuleHandle(TEXT("kernel32"));
```

[↑ Back to docs](system_win32_c_docs.md)

### `cannot`

```
#else
  /* the Universal Windows Platform (UWP) cannot do this */
  (void)filename;
```

[↑ Back to docs](system_win32_c_docs.md)

### `checksrc`

```
  if(_tcspbrk(filename, TEXT("\\/"))) {
    /** !checksrc! disable BANNEDFUNC 1 **/
    hModule = pLoadLibraryEx ?
```

[↑ Back to docs](system_win32_c_docs.md)

### `com`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](system_win32_c_docs.md)

### `command`

```
     since the earlier days of DOS at an API level although they are not
     supported by command prompt */
  if(_tcspbrk(filename, TEXT("\\/"))) {
```

[↑ Back to docs](system_win32_c_docs.md)

### `contains`

```
    /* than wVersionRequested, it will still return */
    /* wVersionRequested in wVersion. wHighVersion contains the */
    /* highest supported ver...
```

[↑ Back to docs](system_win32_c_docs.md)

### `controls`

```
#endif
  /* CURL_GLOBAL_WIN32 controls the *optional* part of the initialization which
     is just for Winsock at the moment. Any required win32 init...
```

[↑ Back to docs](system_win32_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](system_win32_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_win32_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_win32_c_docs.md)

### `could`

```
    if(res)
      /* Tell the user that we could not find a usable */
      /* winsock.dll.     */
```

[↑ Back to docs](system_win32_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_win32_c_docs.md)

### `curl_memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](system_win32_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](system_win32_c_docs.md)

### `curl_sspi`

```
#include "version_win32.h"
#include "curl_sspi.h"
#include "warnless.h"
```

[↑ Back to docs](system_win32_c_docs.md)

### `curlx_verify_windows_version`

```

  /* curlx_verify_windows_version must be called during init at least once
     because it has its own initialization routine. */
```

[↑ Back to docs](system_win32_c_docs.md)


## D

### `DLL`

```

    /* Confirm that the Windows Sockets DLL supports what we need.*/
    /* Note that if the DLL supports versions greater */
```

[↑ Back to docs](system_win32_c_docs.md)

### `DLLs`

```
 *
 * This is used to dynamically load DLLs using the most secure method available
 * for the version of Windows that we are running on.
```

[↑ Back to docs](system_win32_c_docs.md)

### `DOS`

```
     there is. Note: Both back slashes and forward slashes have been supported
     since the earlier days of DOS at an API level although they are no...
```

[↑ Back to docs](system_win32_c_docs.md)

### `DWORD`

```
/* We use our own typedef here since some headers might lack these */
typedef HMODULE (APIENTRY *LOADLIBRARYEX_FN)(LPCTSTR, HANDLE, DWORD);

```

[↑ Back to docs](system_win32_c_docs.md)

### `Detect`

```

  /* Detect if there is already a path in the filename and load the library if
     there is. Note: Both back slashes and forward slashes have been s...
```

[↑ Back to docs](system_win32_c_docs.md)

### `days`

```
     there is. Note: Both back slashes and forward slashes have been supported
     since the earlier days of DOS at an API level although they are no...
```

[↑ Back to docs](system_win32_c_docs.md)

### `define`

```

#if defined(_WIN32)

```

[↑ Back to docs](system_win32_c_docs.md)

### `defined`

```

#if defined(_WIN32)

```

[↑ Back to docs](system_win32_c_docs.md)

### `definitions`

```

/* See function definitions in winbase.h */
#ifdef UNICODE
```

[↑ Back to docs](system_win32_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_win32_c_docs.md)

### `directory`

```
 *                  filename is passed then the DLL will be loaded from the
 *                  Windows system directory.
 *
```

[↑ Back to docs](system_win32_c_docs.md)

### `disable`

```
  if(_tcspbrk(filename, TEXT("\\/"))) {
    /** !checksrc! disable BANNEDFUNC 1 **/
    hModule = pLoadLibraryEx ?
```

[↑ Back to docs](system_win32_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_win32_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](system_win32_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_win32_c_docs.md)

### `dll`

```

/* Handle of iphlpapp.dll */
static HMODULE s_hIpHlpApiDll = NULL;
```

[↑ Back to docs](system_win32_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_win32_c_docs.md)

### `during`

```

  /* curlx_verify_windows_version must be called during init at least once
     because it has its own initialization routine. */
```

[↑ Back to docs](system_win32_c_docs.md)

### `dynamically`

```
 *
 * This is used to dynamically load DLLs using the most secure method available
 * for the version of Windows that we are running on.
```

[↑ Back to docs](system_win32_c_docs.md)


## E

### `earlier`

```
     there is. Note: Both back slashes and forward slashes have been supported
     since the earlier days of DOS at an API level although they are no...
```

[↑ Back to docs](system_win32_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](system_win32_c_docs.md)

### `elif`

```
    /* The Windows Sockets DLL is acceptable. Proceed. */
#elif defined(USE_LWIPSOCK)
    lwip_init();
```

[↑ Back to docs](system_win32_c_docs.md)

### `else`

```
  ws2_32Dll = Curl_load_library(TEXT("ws2_32.dll"));
#else
  ws2_32Dll = GetModuleHandleA("ws2_32");
```

[↑ Back to docs](system_win32_c_docs.md)

### `endif`

```
  HMODULE ws2_32Dll;
#endif
  /* CURL_GLOBAL_WIN32 controls the *optional* part of the initialization which
```

[↑ Back to docs](system_win32_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](system_win32_c_docs.md)


## F

### `FALSE`

```
  else
    Curl_isVistaOrGreater = FALSE;

```

[↑ Back to docs](system_win32_c_docs.md)

### `FREEADDRINFOEXW_FN`

```
IF_NAMETOINDEX_FN Curl_if_nametoindex = NULL;
FREEADDRINFOEXW_FN Curl_FreeAddrInfoExW = NULL;
GETADDRINFOEXCANCEL_FN Curl_GetAddrInfoExCancel = NULL;
```

[↑ Back to docs](system_win32_c_docs.md)

### `FreeAddrInfoExW`

```
IF_NAMETOINDEX_FN Curl_if_nametoindex = NULL;
FREEADDRINFOEXW_FN Curl_FreeAddrInfoExW = NULL;
GETADDRINFOEXCANCEL_FN Curl_GetAddrInfoExCancel = NULL;
```

[↑ Back to docs](system_win32_c_docs.md)

### `FreeLibrary`

```
  if(s_hIpHlpApiDll) {
    FreeLibrary(s_hIpHlpApiDll);
    s_hIpHlpApiDll = NULL;
```

[↑ Back to docs](system_win32_c_docs.md)

### `Function`

```

/* Function pointers */
IF_NAMETOINDEX_FN Curl_if_nametoindex = NULL;
```

[↑ Back to docs](system_win32_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_win32_c_docs.md)

### `filename`

```
 *
 * filename  [in] - The filename or full path of the DLL to load. If only the
 *                  filename is passed then the DLL will be loaded fr...
```

[↑ Back to docs](system_win32_c_docs.md)

### `filenamelen`

```
         is included in systemdirlen) */
      size_t filenamelen = _tcslen(filename);
      TCHAR *path = malloc(sizeof(TCHAR) * (systemdirlen + 1 + ...
```

[↑ Back to docs](system_win32_c_docs.md)

### `files`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](system_win32_c_docs.md)

### `find`

```
    if(res)
      /* Tell the user that we could not find a usable */
      /* winsock.dll.     */
```

[↑ Back to docs](system_win32_c_docs.md)

### `flags`

```
/* Curl_win32_init() performs win32 global initialization */
CURLcode Curl_win32_init(long flags)
{
```

[↑ Back to docs](system_win32_c_docs.md)

### `for`

```

/* Curl_win32_init() performs win32 global initialization */
CURLcode Curl_win32_init(long flags)
```

[↑ Back to docs](system_win32_c_docs.md)

### `forward`

```
  /* Detect if there is already a path in the filename and load the library if
     there is. Note: Both back slashes and forward slashes have been su...
```

[↑ Back to docs](system_win32_c_docs.md)

### `free`

```
      }
      free(path);
    }
```

[↑ Back to docs](system_win32_c_docs.md)

### `from`

```
 * filename  [in] - The filename or full path of the DLL to load. If only the
 *                  filename is passed then the DLL will be loaded from ...
```

[↑ Back to docs](system_win32_c_docs.md)

### `full`

```
 *
 * filename  [in] - The filename or full path of the DLL to load. If only the
 *                  filename is passed then the DLL will be loaded fr...
```

[↑ Back to docs](system_win32_c_docs.md)

### `function`

```
  if(s_hIpHlpApiDll) {
    /* Get the address of the if_nametoindex function */
    IF_NAMETOINDEX_FN pIfNameToIndex =
```

[↑ Back to docs](system_win32_c_docs.md)

### `functions`

```

  /* Get a handle to kernel32 so we can access it is functions at runtime */
  HMODULE hKernel32 = GetModuleHandle(TEXT("kernel32"));
```

[↑ Back to docs](system_win32_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](system_win32_c_docs.md)


## G

### `GETADDRINFOEXCANCEL_FN`

```
FREEADDRINFOEXW_FN Curl_FreeAddrInfoExW = NULL;
GETADDRINFOEXCANCEL_FN Curl_GetAddrInfoExCancel = NULL;
GETADDRINFOEXW_FN Curl_GetAddrInfoExW = NULL;
```

[↑ Back to docs](system_win32_c_docs.md)

### `GETADDRINFOEXW_FN`

```
GETADDRINFOEXCANCEL_FN Curl_GetAddrInfoExCancel = NULL;
GETADDRINFOEXW_FN Curl_GetAddrInfoExW = NULL;

```

[↑ Back to docs](system_win32_c_docs.md)

### `Get`

```
FREEADDRINFOEXW_FN Curl_FreeAddrInfoExW = NULL;
GETADDRINFOEXCANCEL_FN Curl_GetAddrInfoExCancel = NULL;
GETADDRINFOEXW_FN Curl_GetAddrInfoExW = NULL;
```

[↑ Back to docs](system_win32_c_docs.md)

### `GetAddrInfoExCancel`

```
FREEADDRINFOEXW_FN Curl_FreeAddrInfoExW = NULL;
GETADDRINFOEXCANCEL_FN Curl_GetAddrInfoExCancel = NULL;
GETADDRINFOEXW_FN Curl_GetAddrInfoExW = NULL;
```

[↑ Back to docs](system_win32_c_docs.md)

### `GetAddrInfoExW`

```
GETADDRINFOEXCANCEL_FN Curl_GetAddrInfoExCancel = NULL;
GETADDRINFOEXW_FN Curl_GetAddrInfoExW = NULL;

```

[↑ Back to docs](system_win32_c_docs.md)

### `GetCurrentThread`

```
  HANDLE token = NULL;
  if(OpenThreadToken(GetCurrentThread(), TOKEN_QUERY, TRUE, &token)) {
    CloseHandle(token);
```

[↑ Back to docs](system_win32_c_docs.md)

### `GetModuleHandle`

```
#else
  ws2_32Dll = GetModuleHandleA("ws2_32");
#endif
```

[↑ Back to docs](system_win32_c_docs.md)

### `GetModuleHandleA`

```
#else
  ws2_32Dll = GetModuleHandleA("ws2_32");
#endif
```

[↑ Back to docs](system_win32_c_docs.md)

### `GetProcAddress`

```
      CURLX_FUNCTION_CAST(IF_NAMETOINDEX_FN,
                          (GetProcAddress(s_hIpHlpApiDll, "if_nametoindex")));

```

[↑ Back to docs](system_win32_c_docs.md)

### `GetSystemDirectory`

```
    /* Attempt to get the Windows system path */
    UINT systemdirlen = GetSystemDirectory(NULL, 0);
    if(systemdirlen) {
```

[↑ Back to docs](system_win32_c_docs.md)

### `get`

```
  else {
    /* Attempt to get the Windows system path */
    UINT systemdirlen = GetSystemDirectory(NULL, 0);
```

[↑ Back to docs](system_win32_c_docs.md)

### `global`

```

/* Curl_win32_init() performs win32 global initialization */
CURLcode Curl_win32_init(long flags)
```

[↑ Back to docs](system_win32_c_docs.md)

### `greater`

```
    /* Confirm that the Windows Sockets DLL supports what we need.*/
    /* Note that if the DLL supports versions greater */
    /* than wVersionRequ...
```

[↑ Back to docs](system_win32_c_docs.md)


## H

### `HANDLE`

```
/* We use our own typedef here since some headers might lack these */
typedef HMODULE (APIENTRY *LOADLIBRARYEX_FN)(LPCTSTR, HANDLE, DWORD);

```

[↑ Back to docs](system_win32_c_docs.md)

### `HIBYTE`

```
    if(LOBYTE(wsaData.wVersion) != LOBYTE(wVersionRequested) ||
       HIBYTE(wsaData.wVersion) != HIBYTE(wVersionRequested) ) {
      /* Tell the use...
```

[↑ Back to docs](system_win32_c_docs.md)

### `HMODULE`

```
/* Handle of iphlpapp.dll */
static HMODULE s_hIpHlpApiDll = NULL;

```

[↑ Back to docs](system_win32_c_docs.md)

### `Handle`

```

/* Handle of iphlpapp.dll */
static HMODULE s_hIpHlpApiDll = NULL;
```

[↑ Back to docs](system_win32_c_docs.md)

### `Holme`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](system_win32_c_docs.md)

### `handle`

```
 *
 * Returns the handle of the module on success; otherwise NULL.
 */
```

[↑ Back to docs](system_win32_c_docs.md)

### `has`

```
  /* curlx_verify_windows_version must be called during init at least once
     because it has its own initialization routine. */
  if(curlx_verify_wi...
```

[↑ Back to docs](system_win32_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_win32_c_docs.md)

### `headers`

```

/* We use our own typedef here since some headers might lack these */
typedef HMODULE (APIENTRY *LOADLIBRARYEX_FN)(LPCTSTR, HANDLE, DWORD);
```

[↑ Back to docs](system_win32_c_docs.md)

### `here`

```

/* We use our own typedef here since some headers might lack these */
typedef HMODULE (APIENTRY *LOADLIBRARYEX_FN)(LPCTSTR, HANDLE, DWORD);
```

[↑ Back to docs](system_win32_c_docs.md)

### `highest`

```
    /* wVersionRequested in wVersion. wHighVersion contains the */
    /* highest supported version. */

```

[↑ Back to docs](system_win32_c_docs.md)

### `hotmail`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](system_win32_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_win32_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_win32_c_docs.md)


## I

### `IF_NAMETOINDEX_FN`

```
/* Function pointers */
IF_NAMETOINDEX_FN Curl_if_nametoindex = NULL;
FREEADDRINFOEXW_FN Curl_FreeAddrInfoExW = NULL;
```

[↑ Back to docs](system_win32_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](system_win32_c_docs.md)

### `if_nametoindex`

```
/* Function pointers */
IF_NAMETOINDEX_FN Curl_if_nametoindex = NULL;
FREEADDRINFOEXW_FN Curl_FreeAddrInfoExW = NULL;
```

[↑ Back to docs](system_win32_c_docs.md)

### `ifdef`

```
{
#ifdef USE_WINSOCK
  HMODULE ws2_32Dll;
```

[↑ Back to docs](system_win32_c_docs.md)

### `ifndef`

```
{
#ifndef CURL_WINDOWS_APP
  HMODULE hModule = NULL;
```

[↑ Back to docs](system_win32_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](system_win32_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](system_win32_c_docs.md)

### `included`

```
      /* Allocate space for the full DLL path (Room for the null terminator
         is included in systemdirlen) */
      size_t filenamelen = _tcsle...
```

[↑ Back to docs](system_win32_c_docs.md)

### `init`

```

/* Curl_win32_init() performs win32 global initialization */
CURLcode Curl_win32_init(long flags)
```

[↑ Back to docs](system_win32_c_docs.md)

### `init_flags`

```
/* Curl_win32_cleanup() is the opposite of Curl_win32_init() */
void Curl_win32_cleanup(long init_flags)
{
```

[↑ Back to docs](system_win32_c_docs.md)

### `initialization`

```

/* Curl_win32_init() performs win32 global initialization */
CURLcode Curl_win32_init(long flags)
```

[↑ Back to docs](system_win32_c_docs.md)

### `installed`

```
  }
  /* Detect if KB2533623 is installed, as LOAD_LIBRARY_SEARCH_SYSTEM32 is only
     supported on Windows Vista, Windows Server 2008, Windows 7 and...
```

[↑ Back to docs](system_win32_c_docs.md)

### `int`

```

/* Function pointers */
IF_NAMETOINDEX_FN Curl_if_nametoindex = NULL;
```

[↑ Back to docs](system_win32_c_docs.md)

### `iphlpapi`

```

  s_hIpHlpApiDll = Curl_load_library(TEXT("iphlpapi.dll"));
  if(s_hIpHlpApiDll) {
```

[↑ Back to docs](system_win32_c_docs.md)

### `iphlpapp`

```

/* Handle of iphlpapp.dll */
static HMODULE s_hIpHlpApiDll = NULL;
```

[↑ Back to docs](system_win32_c_docs.md)

### `its`

```
  /* curlx_verify_windows_version must be called during init at least once
     because it has its own initialization routine. */
  if(curlx_verify_wi...
```

[↑ Back to docs](system_win32_c_docs.md)


## J

### `just`

```
  /* CURL_GLOBAL_WIN32 controls the *optional* part of the initialization which
     is just for Winsock at the moment. Any required win32 initializat...
```

[↑ Back to docs](system_win32_c_docs.md)


## K

### `KB2533623`

```
  }
  /* Detect if KB2533623 is installed, as LOAD_LIBRARY_SEARCH_SYSTEM32 is only
     supported on Windows Vista, Windows Server 2008, Windows 7 and...
```

[↑ Back to docs](system_win32_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](system_win32_c_docs.md)

### `kernel32`

```

  /* Get a handle to kernel32 so we can access it is functions at runtime */
  HMODULE hKernel32 = GetModuleHandle(TEXT("kernel32"));
```

[↑ Back to docs](system_win32_c_docs.md)


## L

### `LARGE_INTEGER`

```

LARGE_INTEGER Curl_freq;
bool Curl_isVistaOrGreater;
```

[↑ Back to docs](system_win32_c_docs.md)

### `LOADLIBARYEX`

```
#  ifdef _WIN32_WCE
#    define LOADLIBARYEX  L"LoadLibraryExW"
#  else
```

[↑ Back to docs](system_win32_c_docs.md)

### `LOADLIBRARYEX_FN`

```
/* We use our own typedef here since some headers might lack these */
typedef HMODULE (APIENTRY *LOADLIBRARYEX_FN)(LPCTSTR, HANDLE, DWORD);

```

[↑ Back to docs](system_win32_c_docs.md)

### `LOAD_LIBRARY_SEARCH_SYSTEM32`

```

#if !defined(LOAD_LIBRARY_SEARCH_SYSTEM32)
#define LOAD_LIBRARY_SEARCH_SYSTEM32   0x00000800
```

[↑ Back to docs](system_win32_c_docs.md)

### `LOAD_WITH_ALTERED_SEARCH_PATH`

```

#if !defined(LOAD_WITH_ALTERED_SEARCH_PATH)
#define LOAD_WITH_ALTERED_SEARCH_PATH  0x00000008
```

[↑ Back to docs](system_win32_c_docs.md)

### `LOBYTE`

```

    if(LOBYTE(wsaData.wVersion) != LOBYTE(wVersionRequested) ||
       HIBYTE(wsaData.wVersion) != HIBYTE(wVersionRequested) ) {
```

[↑ Back to docs](system_win32_c_docs.md)

### `LPCTSTR`

```
/* We use our own typedef here since some headers might lack these */
typedef HMODULE (APIENTRY *LOADLIBRARYEX_FN)(LPCTSTR, HANDLE, DWORD);

```

[↑ Back to docs](system_win32_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](system_win32_c_docs.md)

### `Load`

```
#  ifdef _WIN32_WCE
#    define LOADLIBARYEX  L"LoadLibraryExW"
#  else
```

[↑ Back to docs](system_win32_c_docs.md)

### `LoadLibrary`

```
#  ifdef _WIN32_WCE
#    define LOADLIBARYEX  L"LoadLibraryExW"
#  else
```

[↑ Back to docs](system_win32_c_docs.md)

### `LoadLibraryEx`

```
#  ifdef _WIN32_WCE
#    define LOADLIBARYEX  L"LoadLibraryExW"
#  else
```

[↑ Back to docs](system_win32_c_docs.md)

### `LoadLibraryExA`

```
#else
#  define LOADLIBARYEX    "LoadLibraryExA"
#endif
```

[↑ Back to docs](system_win32_c_docs.md)

### `LoadLibraryExW`

```
#  ifdef _WIN32_WCE
#    define LOADLIBARYEX  L"LoadLibraryExW"
#  else
```

[↑ Back to docs](system_win32_c_docs.md)

### `lack`

```

/* We use our own typedef here since some headers might lack these */
typedef HMODULE (APIENTRY *LOADLIBRARYEX_FN)(LPCTSTR, HANDLE, DWORD);
```

[↑ Back to docs](system_win32_c_docs.md)

### `last`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](system_win32_c_docs.md)

### `least`

```

  /* curlx_verify_windows_version must be called during init at least once
     because it has its own initialization routine. */
```

[↑ Back to docs](system_win32_c_docs.md)

### `level`

```
     there is. Note: Both back slashes and forward slashes have been supported
     since the earlier days of DOS at an API level although they are no...
```

[↑ Back to docs](system_win32_c_docs.md)

### `library`

```

  s_hIpHlpApiDll = Curl_load_library(TEXT("iphlpapi.dll"));
  if(s_hIpHlpApiDll) {
```

[↑ Back to docs](system_win32_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_win32_c_docs.md)

### `load`

```

  s_hIpHlpApiDll = Curl_load_library(TEXT("iphlpapi.dll"));
  if(s_hIpHlpApiDll) {
```

[↑ Back to docs](system_win32_c_docs.md)

### `loaded`

```
 * filename  [in] - The filename or full path of the DLL to load. If only the
 *                  filename is passed then the DLL will be loaded from ...
```

[↑ Back to docs](system_win32_c_docs.md)

### `long`

```
/* Curl_win32_init() performs win32 global initialization */
CURLcode Curl_win32_init(long flags)
{
```

[↑ Back to docs](system_win32_c_docs.md)

### `lwip_init`

```
#elif defined(USE_LWIPSOCK)
    lwip_init();
#endif
```

[↑ Back to docs](system_win32_c_docs.md)


## M

### `MAKEWORD`

```

    wVersionRequested = MAKEWORD(2, 2);
    res = WSAStartup(wVersionRequested, &wsaData);
```

[↑ Back to docs](system_win32_c_docs.md)

### `malloc`

```
      size_t filenamelen = _tcslen(filename);
      TCHAR *path = malloc(sizeof(TCHAR) * (systemdirlen + 1 + filenamelen));
      if(path && GetSystem...
```

[↑ Back to docs](system_win32_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_win32_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](system_win32_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_win32_c_docs.md)

### `method`

```
 *
 * This is used to dynamically load DLLs using the most secure method available
 * for the version of Windows that we are running on.
```

[↑ Back to docs](system_win32_c_docs.md)

### `might`

```

/* We use our own typedef here since some headers might lack these */
typedef HMODULE (APIENTRY *LOADLIBRARYEX_FN)(LPCTSTR, HANDLE, DWORD);
```

[↑ Back to docs](system_win32_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_win32_c_docs.md)

### `module`

```
 *
 * Returns the handle of the module on success; otherwise NULL.
 */
```

[↑ Back to docs](system_win32_c_docs.md)

### `moment`

```
  /* CURL_GLOBAL_WIN32 controls the *optional* part of the initialization which
     is just for Winsock at the moment. Any required win32 initializat...
```

[↑ Back to docs](system_win32_c_docs.md)

### `most`

```
 *
 * This is used to dynamically load DLLs using the most secure method available
 * for the version of Windows that we are running on.
```

[↑ Back to docs](system_win32_c_docs.md)

### `must`

```

  /* curlx_verify_windows_version must be called during init at least once
     because it has its own initialization routine. */
```

[↑ Back to docs](system_win32_c_docs.md)


## N

### `NULL`

```
/* Handle of iphlpapp.dll */
static HMODULE s_hIpHlpApiDll = NULL;

```

[↑ Back to docs](system_win32_c_docs.md)

### `Note`

```
    /* Confirm that the Windows Sockets DLL supports what we need.*/
    /* Note that if the DLL supports versions greater */
    /* than wVersionRequ...
```

[↑ Back to docs](system_win32_c_docs.md)

### `natively`

```
     supported on Windows Vista, Windows Server 2008, Windows 7 and Windows
     Server 2008 R2 with this patch or natively on Windows 8 and above */
...
```

[↑ Back to docs](system_win32_c_docs.md)

### `need`

```

    /* Confirm that the Windows Sockets DLL supports what we need.*/
    /* Note that if the DLL supports versions greater */
```

[↑ Back to docs](system_win32_c_docs.md)

### `not`

```
    if(res)
      /* Tell the user that we could not find a usable */
      /* winsock.dll.     */
```

[↑ Back to docs](system_win32_c_docs.md)

### `null`

```
    if(systemdirlen) {
      /* Allocate space for the full DLL path (Room for the null terminator
         is included in systemdirlen) */
```

[↑ Back to docs](system_win32_c_docs.md)


## O

### `OpenThreadToken`

```
  HANDLE token = NULL;
  if(OpenThreadToken(GetCurrentThread(), TOKEN_QUERY, TRUE, &token)) {
    CloseHandle(token);
```

[↑ Back to docs](system_win32_c_docs.md)

### `once`

```

  /* curlx_verify_windows_version must be called during init at least once
     because it has its own initialization routine. */
```

[↑ Back to docs](system_win32_c_docs.md)

### `only`

```
 *
 * filename  [in] - The filename or full path of the DLL to load. If only the
 *                  filename is passed then the DLL will be loaded fr...
```

[↑ Back to docs](system_win32_c_docs.md)

### `opposite`

```

/* Curl_win32_cleanup() is the opposite of Curl_win32_init() */
void Curl_win32_cleanup(long init_flags)
```

[↑ Back to docs](system_win32_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_win32_c_docs.md)

### `optional`

```
#endif
  /* CURL_GLOBAL_WIN32 controls the *optional* part of the initialization which
     is just for Winsock at the moment. Any required win32 init...
```

[↑ Back to docs](system_win32_c_docs.md)

### `otherwise`

```
 *
 * Returns the handle of the module on success; otherwise NULL.
 */
```

[↑ Back to docs](system_win32_c_docs.md)

### `our`

```

/* We use our own typedef here since some headers might lack these */
typedef HMODULE (APIENTRY *LOADLIBRARYEX_FN)(LPCTSTR, HANDLE, DWORD);
```

[↑ Back to docs](system_win32_c_docs.md)

### `own`

```
  /* curlx_verify_windows_version must be called during init at least once
     because it has its own initialization routine. */
  if(curlx_verify_wi...
```

[↑ Back to docs](system_win32_c_docs.md)


## P

### `PLATFORM_WINNT`

```
     because it has its own initialization routine. */
  if(curlx_verify_windows_version(6, 0, 0, PLATFORM_WINNT,
                                  VE...
```

[↑ Back to docs](system_win32_c_docs.md)

### `Parameters`

```
 *
 * Parameters:
 *
```

[↑ Back to docs](system_win32_c_docs.md)

### `Platform`

```
#else
  /* the Universal Windows Platform (UWP) cannot do this */
  (void)filename;
```

[↑ Back to docs](system_win32_c_docs.md)

### `Proceed`

```
    }
    /* The Windows Sockets DLL is acceptable. Proceed. */
#elif defined(USE_LWIPSOCK)
```

[↑ Back to docs](system_win32_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](system_win32_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_win32_c_docs.md)

### `passed`

```
 * filename  [in] - The filename or full path of the DLL to load. If only the
 *                  filename is passed then the DLL will be loaded from ...
```

[↑ Back to docs](system_win32_c_docs.md)

### `patch`

```
     supported on Windows Vista, Windows Server 2008, Windows 7 and Windows
     Server 2008 R2 with this patch or natively on Windows 8 and above */
...
```

[↑ Back to docs](system_win32_c_docs.md)

### `path`

```
 *
 * filename  [in] - The filename or full path of the DLL to load. If only the
 *                  filename is passed then the DLL will be loaded fr...
```

[↑ Back to docs](system_win32_c_docs.md)

### `performs`

```

/* Curl_win32_init() performs win32 global initialization */
CURLcode Curl_win32_init(long flags)
```

[↑ Back to docs](system_win32_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](system_win32_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](system_win32_c_docs.md)

### `place`

```
     is just for Winsock at the moment. Any required win32 initialization
     should take place after this block. */
  if(flags & CURL_GLOBAL_WIN32) ...
```

[↑ Back to docs](system_win32_c_docs.md)

### `pointers`

```

/* Function pointers */
IF_NAMETOINDEX_FN Curl_if_nametoindex = NULL;
```

[↑ Back to docs](system_win32_c_docs.md)

### `prompt`

```
     since the earlier days of DOS at an API level although they are not
     supported by command prompt */
  if(_tcspbrk(filename, TEXT("\\/"))) {
```

[↑ Back to docs](system_win32_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_win32_c_docs.md)


## Q

### `QueryPerformanceFrequency`

```

  QueryPerformanceFrequency(&Curl_freq);
  return CURLE_OK;
```

[↑ Back to docs](system_win32_c_docs.md)


## R

### `Returns`

```
 *
 * Returns the handle of the module on success; otherwise NULL.
 */
```

[↑ Back to docs](system_win32_c_docs.md)

### `Room`

```
    if(systemdirlen) {
      /* Allocate space for the full DLL path (Room for the null terminator
         is included in systemdirlen) */
```

[↑ Back to docs](system_win32_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_win32_c_docs.md)

### `required`

```
  /* CURL_GLOBAL_WIN32 controls the *optional* part of the initialization which
     is just for Winsock at the moment. Any required win32 initializat...
```

[↑ Back to docs](system_win32_c_docs.md)

### `res`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](system_win32_c_docs.md)

### `result`

```
  {
    CURLcode result = Curl_sspi_global_init();
    if(result)
```

[↑ Back to docs](system_win32_c_docs.md)

### `return`

```
      /* winsock.dll.     */
      return CURLE_FAILED_INIT;

```

[↑ Back to docs](system_win32_c_docs.md)

### `routine`

```
  /* curlx_verify_windows_version must be called during init at least once
     because it has its own initialization routine. */
  if(curlx_verify_wi...
```

[↑ Back to docs](system_win32_c_docs.md)

### `running`

```
 * This is used to dynamically load DLLs using the most secure method available
 * for the version of Windows that we are running on.
 *
```

[↑ Back to docs](system_win32_c_docs.md)

### `runtime`

```

  /* Get a handle to kernel32 so we can access it is functions at runtime */
  HMODULE hKernel32 = GetModuleHandle(TEXT("kernel32"));
```

[↑ Back to docs](system_win32_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](system_win32_c_docs.md)

### `See`

```

/* See function definitions in winbase.h */
#ifdef UNICODE
```

[↑ Back to docs](system_win32_c_docs.md)

### `Server`

```
  /* Detect if KB2533623 is installed, as LOAD_LIBRARY_SEARCH_SYSTEM32 is only
     supported on Windows Vista, Windows Server 2008, Windows 7 and Win...
```

[↑ Back to docs](system_win32_c_docs.md)

### `Sockets`

```

    /* Confirm that the Windows Sockets DLL supports what we need.*/
    /* Note that if the DLL supports versions greater */
```

[↑ Back to docs](system_win32_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](system_win32_c_docs.md)

### `Steve`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](system_win32_c_docs.md)

### `secure`

```
 *
 * This is used to dynamically load DLLs using the most secure method available
 * for the version of Windows that we are running on.
```

[↑ Back to docs](system_win32_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_win32_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_win32_c_docs.md)

### `since`

```

/* We use our own typedef here since some headers might lack these */
typedef HMODULE (APIENTRY *LOADLIBRARYEX_FN)(LPCTSTR, HANDLE, DWORD);
```

[↑ Back to docs](system_win32_c_docs.md)

### `size_t`

```
         is included in systemdirlen) */
      size_t filenamelen = _tcslen(filename);
      TCHAR *path = malloc(sizeof(TCHAR) * (systemdirlen + 1 + ...
```

[↑ Back to docs](system_win32_c_docs.md)

### `sizeof`

```
      size_t filenamelen = _tcslen(filename);
      TCHAR *path = malloc(sizeof(TCHAR) * (systemdirlen + 1 + filenamelen));
      if(path && GetSystem...
```

[↑ Back to docs](system_win32_c_docs.md)

### `slashes`

```
  /* Detect if there is already a path in the filename and load the library if
     there is. Note: Both back slashes and forward slashes have been su...
```

[↑ Back to docs](system_win32_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_win32_c_docs.md)

### `some`

```

/* We use our own typedef here since some headers might lack these */
typedef HMODULE (APIENTRY *LOADLIBRARYEX_FN)(LPCTSTR, HANDLE, DWORD);
```

[↑ Back to docs](system_win32_c_docs.md)

### `space`

```
    if(systemdirlen) {
      /* Allocate space for the full DLL path (Room for the null terminator
         is included in systemdirlen) */
```

[↑ Back to docs](system_win32_c_docs.md)

### `static`

```
/* Handle of iphlpapp.dll */
static HMODULE s_hIpHlpApiDll = NULL;

```

[↑ Back to docs](system_win32_c_docs.md)

### `steve_holme`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](system_win32_c_docs.md)

### `still`

```
    /* Note that if the DLL supports versions greater */
    /* than wVersionRequested, it will still return */
    /* wVersionRequested in wVersion. ...
```

[↑ Back to docs](system_win32_c_docs.md)

### `success`

```
 *
 * Returns the handle of the module on success; otherwise NULL.
 */
```

[↑ Back to docs](system_win32_c_docs.md)

### `supported`

```
    /* wVersionRequested in wVersion. wHighVersion contains the */
    /* highest supported version. */

```

[↑ Back to docs](system_win32_c_docs.md)

### `supports`

```

    /* Confirm that the Windows Sockets DLL supports what we need.*/
    /* Note that if the DLL supports versions greater */
```

[↑ Back to docs](system_win32_c_docs.md)

### `system`

```
#include <curl/curl.h>
#include "system_win32.h"
#include "version_win32.h"
```

[↑ Back to docs](system_win32_c_docs.md)

### `system_win32`

```
#include <curl/curl.h>
#include "system_win32.h"
#include "version_win32.h"
```

[↑ Back to docs](system_win32_c_docs.md)

### `systemdirlen`

```
    /* Attempt to get the Windows system path */
    UINT systemdirlen = GetSystemDirectory(NULL, 0);
    if(systemdirlen) {
```

[↑ Back to docs](system_win32_c_docs.md)


## T

### `TCHAR`

```
      size_t filenamelen = _tcslen(filename);
      TCHAR *path = malloc(sizeof(TCHAR) * (systemdirlen + 1 + filenamelen));
      if(path && GetSystem...
```

[↑ Back to docs](system_win32_c_docs.md)

### `TEXT`

```

  s_hIpHlpApiDll = Curl_load_library(TEXT("iphlpapi.dll"));
  if(s_hIpHlpApiDll) {
```

[↑ Back to docs](system_win32_c_docs.md)

### `TOKEN_QUERY`

```
  HANDLE token = NULL;
  if(OpenThreadToken(GetCurrentThread(), TOKEN_QUERY, TRUE, &token)) {
    CloseHandle(token);
```

[↑ Back to docs](system_win32_c_docs.md)

### `TRUE`

```
                                  VERSION_GREATER_THAN_EQUAL)) {
    Curl_isVistaOrGreater = TRUE;
  }
```

[↑ Back to docs](system_win32_c_docs.md)

### `Tell`

```
    if(res)
      /* Tell the user that we could not find a usable */
      /* winsock.dll.     */
```

[↑ Back to docs](system_win32_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_win32_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_win32_c_docs.md)

### `take`

```
     is just for Winsock at the moment. Any required win32 initialization
     should take place after this block. */
  if(flags & CURL_GLOBAL_WIN32) ...
```

[↑ Back to docs](system_win32_c_docs.md)

### `terminator`

```
    if(systemdirlen) {
      /* Allocate space for the full DLL path (Room for the null terminator
         is included in systemdirlen) */
```

[↑ Back to docs](system_win32_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_win32_c_docs.md)

### `than`

```
    /* Note that if the DLL supports versions greater */
    /* than wVersionRequested, it will still return */
    /* wVersionRequested in wVersion. ...
```

[↑ Back to docs](system_win32_c_docs.md)

### `that`

```
    if(res)
      /* Tell the user that we could not find a usable */
      /* winsock.dll.     */
```

[↑ Back to docs](system_win32_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_win32_c_docs.md)

### `then`

```
 * filename  [in] - The filename or full path of the DLL to load. If only the
 *                  filename is passed then the DLL will be loaded from ...
```

[↑ Back to docs](system_win32_c_docs.md)

### `there`

```

  /* Detect if there is already a path in the filename and load the library if
     there is. Note: Both back slashes and forward slashes have been s...
```

[↑ Back to docs](system_win32_c_docs.md)

### `these`

```

/* We use our own typedef here since some headers might lack these */
typedef HMODULE (APIENTRY *LOADLIBRARYEX_FN)(LPCTSTR, HANDLE, DWORD);
```

[↑ Back to docs](system_win32_c_docs.md)

### `they`

```
     there is. Note: Both back slashes and forward slashes have been supported
     since the earlier days of DOS at an API level although they are no...
```

[↑ Back to docs](system_win32_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_win32_c_docs.md)

### `token`

```
#ifndef CURL_WINDOWS_APP
  HANDLE token = NULL;
  if(OpenThreadToken(GetCurrentThread(), TOKEN_QUERY, TRUE, &token)) {
```

[↑ Back to docs](system_win32_c_docs.md)

### `typedef`

```

/* We use our own typedef here since some headers might lack these */
typedef HMODULE (APIENTRY *LOADLIBRARYEX_FN)(LPCTSTR, HANDLE, DWORD);
```

[↑ Back to docs](system_win32_c_docs.md)


## U

### `UINT`

```
    /* Attempt to get the Windows system path */
    UINT systemdirlen = GetSystemDirectory(NULL, 0);
    if(systemdirlen) {
```

[↑ Back to docs](system_win32_c_docs.md)

### `UNICODE`

```
/* See function definitions in winbase.h */
#ifdef UNICODE
#  ifdef _WIN32_WCE
```

[↑ Back to docs](system_win32_c_docs.md)

### `USE_LWIPSOCK`

```
    /* The Windows Sockets DLL is acceptable. Proceed. */
#elif defined(USE_LWIPSOCK)
    lwip_init();
```

[↑ Back to docs](system_win32_c_docs.md)

### `USE_WINDOWS_SSPI`

```

#ifdef USE_WINDOWS_SSPI
  {
```

[↑ Back to docs](system_win32_c_docs.md)

### `USE_WINSOCK`

```
{
#ifdef USE_WINSOCK
  HMODULE ws2_32Dll;
```

[↑ Back to docs](system_win32_c_docs.md)

### `UWP`

```
#else
  /* the Universal Windows Platform (UWP) cannot do this */
  (void)filename;
```

[↑ Back to docs](system_win32_c_docs.md)

### `Universal`

```
#else
  /* the Universal Windows Platform (UWP) cannot do this */
  (void)filename;
```

[↑ Back to docs](system_win32_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](system_win32_c_docs.md)

### `usable`

```
    if(res)
      /* Tell the user that we could not find a usable */
      /* winsock.dll.     */
```

[↑ Back to docs](system_win32_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_win32_c_docs.md)

### `used`

```
 *
 * This is used to dynamically load DLLs using the most secure method available
 * for the version of Windows that we are running on.
```

[↑ Back to docs](system_win32_c_docs.md)

### `user`

```
    if(res)
      /* Tell the user that we could not find a usable */
      /* winsock.dll.     */
```

[↑ Back to docs](system_win32_c_docs.md)

### `using`

```
 *
 * This is used to dynamically load DLLs using the most secure method available
 * for the version of Windows that we are running on.
```

[↑ Back to docs](system_win32_c_docs.md)


## V

### `VERSION_GREATER_THAN_EQUAL`

```
  if(curlx_verify_windows_version(6, 0, 0, PLATFORM_WINNT,
                                  VERSION_GREATER_THAN_EQUAL)) {
    Curl_isVistaOrGreater ...
```

[↑ Back to docs](system_win32_c_docs.md)

### `Vista`

```
LARGE_INTEGER Curl_freq;
bool Curl_isVistaOrGreater;
bool Curl_isWindows8OrGreater;
```

[↑ Back to docs](system_win32_c_docs.md)

### `version`

```
#include "system_win32.h"
#include "version_win32.h"
#include "curl_sspi.h"
```

[↑ Back to docs](system_win32_c_docs.md)

### `version_win32`

```
#include "system_win32.h"
#include "version_win32.h"
#include "curl_sspi.h"
```

[↑ Back to docs](system_win32_c_docs.md)

### `versions`

```
    /* Confirm that the Windows Sockets DLL supports what we need.*/
    /* Note that if the DLL supports versions greater */
    /* than wVersionRequ...
```

[↑ Back to docs](system_win32_c_docs.md)

### `void`

```
/* Curl_win32_cleanup() is the opposite of Curl_win32_init() */
void Curl_win32_cleanup(long init_flags)
{
```

[↑ Back to docs](system_win32_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](system_win32_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](system_win32_c_docs.md)

### `WORD`

```
#ifdef USE_WINSOCK
    WORD wVersionRequested;
    WSADATA wsaData;
```

[↑ Back to docs](system_win32_c_docs.md)

### `WSACleanup`

```
      /* winsock.dll. */
      WSACleanup();
      return CURLE_FAILED_INIT;
```

[↑ Back to docs](system_win32_c_docs.md)

### `WSADATA`

```
    WORD wVersionRequested;
    WSADATA wsaData;
    int res;
```

[↑ Back to docs](system_win32_c_docs.md)

### `WSAStartup`

```
    wVersionRequested = MAKEWORD(2, 2);
    res = WSAStartup(wVersionRequested, &wsaData);

```

[↑ Back to docs](system_win32_c_docs.md)

### `Windows`

```
bool Curl_isVistaOrGreater;
bool Curl_isWindows8OrGreater;

```

[↑ Back to docs](system_win32_c_docs.md)

### `Winsock`

```
  /* CURL_GLOBAL_WIN32 controls the *optional* part of the initialization which
     is just for Winsock at the moment. Any required win32 initializat...
```

[↑ Back to docs](system_win32_c_docs.md)

### `warnless`

```
#include "curl_sspi.h"
#include "warnless.h"

```

[↑ Back to docs](system_win32_c_docs.md)

### `what`

```

    /* Confirm that the Windows Sockets DLL supports what we need.*/
    /* Note that if the DLL supports versions greater */
```

[↑ Back to docs](system_win32_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_win32_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](system_win32_c_docs.md)

### `will`

```
    /* Note that if the DLL supports versions greater */
    /* than wVersionRequested, it will still return */
    /* wVersionRequested in wVersion. ...
```

[↑ Back to docs](system_win32_c_docs.md)

### `win32`

```
#include <curl/curl.h>
#include "system_win32.h"
#include "version_win32.h"
```

[↑ Back to docs](system_win32_c_docs.md)

### `winbase`

```

/* See function definitions in winbase.h */
#ifdef UNICODE
```

[↑ Back to docs](system_win32_c_docs.md)

### `winsock`

```
      /* Tell the user that we could not find a usable */
      /* winsock.dll.     */
      return CURLE_FAILED_INIT;
```

[↑ Back to docs](system_win32_c_docs.md)

### `with`

```
     supported on Windows Vista, Windows Server 2008, Windows 7 and Windows
     Server 2008 R2 with this patch or natively on Windows 8 and above */
...
```

[↑ Back to docs](system_win32_c_docs.md)

### `ws2_32`

```
#ifdef USE_WINSOCK
  HMODULE ws2_32Dll;
#endif
```

[↑ Back to docs](system_win32_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_win32_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_win32_c_docs.md)


## _

### `_tcscpy`

```
        /* Calculate the full DLL path */
        _tcscpy(path + _tcslen(path), TEXT("\\"));
        _tcscpy(path + _tcslen(path), filename);
```

[↑ Back to docs](system_win32_c_docs.md)

### `_tcslen`

```
         is included in systemdirlen) */
      size_t filenamelen = _tcslen(filename);
      TCHAR *path = malloc(sizeof(TCHAR) * (systemdirlen + 1 + ...
```

[↑ Back to docs](system_win32_c_docs.md)

### `_tcspbrk`

```
     supported by command prompt */
  if(_tcspbrk(filename, TEXT("\\/"))) {
    /** !checksrc! disable BANNEDFUNC 1 **/
```

[↑ Back to docs](system_win32_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
