# Keywords Index: system_win32.h

**Source:** `third_party/curl/lib/system_win32.h`
**Total Keywords:** 147

---


## A

### `ADDRINFOEXW`

```

/* Identical copy of addrinfoexW/ADDRINFOEXW */
typedef struct addrinfoexW_
```

[↑ Back to docs](system_win32_h_docs.md)

### `ADDRINFOEXW_`

```
  struct addrinfoexW_ *ai_next;
} ADDRINFOEXW_;

```

[↑ Back to docs](system_win32_h_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](system_win32_h_docs.md)

### `addrinfoexW_`

```
/* Identical copy of addrinfoexW/ADDRINFOEXW */
typedef struct addrinfoexW_
{
```

[↑ Back to docs](system_win32_h_docs.md)

### `ai_addr`

```
  int                  ai_protocol;
  size_t               ai_addrlen;
  PWSTR                ai_canonname;
```

[↑ Back to docs](system_win32_h_docs.md)

### `ai_addrlen`

```
  int                  ai_protocol;
  size_t               ai_addrlen;
  PWSTR                ai_canonname;
```

[↑ Back to docs](system_win32_h_docs.md)

### `ai_blob`

```
  struct sockaddr     *ai_addr;
  void                *ai_blob;
  size_t               ai_bloblen;
```

[↑ Back to docs](system_win32_h_docs.md)

### `ai_bloblen`

```
  void                *ai_blob;
  size_t               ai_bloblen;
  LPGUID               ai_provider;
```

[↑ Back to docs](system_win32_h_docs.md)

### `ai_canonname`

```
  size_t               ai_addrlen;
  PWSTR                ai_canonname;
  struct sockaddr     *ai_addr;
```

[↑ Back to docs](system_win32_h_docs.md)

### `ai_family`

```
  int                  ai_flags;
  int                  ai_family;
  int                  ai_socktype;
```

[↑ Back to docs](system_win32_h_docs.md)

### `ai_flags`

```
{
  int                  ai_flags;
  int                  ai_family;
```

[↑ Back to docs](system_win32_h_docs.md)

### `ai_next`

```
  LPGUID               ai_provider;
  struct addrinfoexW_ *ai_next;
} ADDRINFOEXW_;
```

[↑ Back to docs](system_win32_h_docs.md)

### `ai_protocol`

```
  int                  ai_socktype;
  int                  ai_protocol;
  size_t               ai_addrlen;
```

[↑ Back to docs](system_win32_h_docs.md)

### `ai_provider`

```
  size_t               ai_bloblen;
  LPGUID               ai_provider;
  struct addrinfoexW_ *ai_next;
```

[↑ Back to docs](system_win32_h_docs.md)

### `ai_socktype`

```
  int                  ai_family;
  int                  ai_socktype;
  int                  ai_protocol;
```

[↑ Back to docs](system_win32_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_win32_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_win32_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_win32_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_win32_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](system_win32_h_docs.md)

### `bool`

```
extern LARGE_INTEGER Curl_freq;
extern bool Curl_isVistaOrGreater;
extern bool Curl_isWindows8OrGreater;
```

[↑ Back to docs](system_win32_h_docs.md)


## C

### `CALLBACK`

```

typedef void (CALLBACK *LOOKUP_COMPLETION_FN)(DWORD, DWORD, LPWSAOVERLAPPED);
typedef void (WSAAPI *FREEADDRINFOEXW_FN)(ADDRINFOEXW_*);
```

[↑ Back to docs](system_win32_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_win32_h_docs.md)

### `CURLE_OK`

```
#else  /* _WIN32 */
#define Curl_win32_init(x) CURLE_OK
#endif /* !_WIN32 */
```

[↑ Back to docs](system_win32_h_docs.md)

### `CURLcode`

```

CURLcode Curl_win32_init(long flags);
void Curl_win32_cleanup(long init_flags);
```

[↑ Back to docs](system_win32_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](system_win32_h_docs.md)

### `Curl_FreeAddrInfoExW`

```

extern FREEADDRINFOEXW_FN Curl_FreeAddrInfoExW;
extern GETADDRINFOEXCANCEL_FN Curl_GetAddrInfoExCancel;
```

[↑ Back to docs](system_win32_h_docs.md)

### `Curl_GetAddrInfoExCancel`

```
extern FREEADDRINFOEXW_FN Curl_FreeAddrInfoExW;
extern GETADDRINFOEXCANCEL_FN Curl_GetAddrInfoExCancel;
extern GETADDRINFOEXW_FN Curl_GetAddrInfoExW;
```

[↑ Back to docs](system_win32_h_docs.md)

### `Curl_GetAddrInfoExW`

```
extern GETADDRINFOEXCANCEL_FN Curl_GetAddrInfoExCancel;
extern GETADDRINFOEXW_FN Curl_GetAddrInfoExW;

```

[↑ Back to docs](system_win32_h_docs.md)

### `Curl_freq`

```

extern LARGE_INTEGER Curl_freq;
extern bool Curl_isVistaOrGreater;
```

[↑ Back to docs](system_win32_h_docs.md)

### `Curl_if_nametoindex`

```
/* This is used instead of if_nametoindex if available on Windows */
extern IF_NAMETOINDEX_FN Curl_if_nametoindex;

```

[↑ Back to docs](system_win32_h_docs.md)

### `Curl_isVistaOrGreater`

```
extern LARGE_INTEGER Curl_freq;
extern bool Curl_isVistaOrGreater;
extern bool Curl_isWindows8OrGreater;
```

[↑ Back to docs](system_win32_h_docs.md)

### `Curl_isWindows8OrGreater`

```
extern bool Curl_isVistaOrGreater;
extern bool Curl_isWindows8OrGreater;

```

[↑ Back to docs](system_win32_h_docs.md)

### `Curl_load_library`

```
/* This is used to dynamically load DLLs */
HMODULE Curl_load_library(LPCTSTR filename);
#else  /* _WIN32 */
```

[↑ Back to docs](system_win32_h_docs.md)

### `Curl_win32_cleanup`

```
CURLcode Curl_win32_init(long flags);
void Curl_win32_cleanup(long init_flags);

```

[↑ Back to docs](system_win32_h_docs.md)

### `Curl_win32_impersonating`

```

bool Curl_win32_impersonating(void);

```

[↑ Back to docs](system_win32_h_docs.md)

### `Curl_win32_init`

```

CURLcode Curl_win32_init(long flags);
void Curl_win32_cleanup(long init_flags);
```

[↑ Back to docs](system_win32_h_docs.md)

### `char`

```
/* We use our own typedef here since some headers might lack this */
typedef unsigned int(WINAPI *IF_NAMETOINDEX_FN)(const char *);

```

[↑ Back to docs](system_win32_h_docs.md)

### `com`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](system_win32_h_docs.md)

### `const`

```
/* We use our own typedef here since some headers might lack this */
typedef unsigned int(WINAPI *IF_NAMETOINDEX_FN)(const char *);

```

[↑ Back to docs](system_win32_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](system_win32_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_win32_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_win32_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_win32_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](system_win32_h_docs.md)


## D

### `DLLs`

```

/* This is used to dynamically load DLLs */
HMODULE Curl_load_library(LPCTSTR filename);
```

[↑ Back to docs](system_win32_h_docs.md)

### `DWORD`

```

typedef void (CALLBACK *LOOKUP_COMPLETION_FN)(DWORD, DWORD, LPWSAOVERLAPPED);
typedef void (WSAAPI *FREEADDRINFOEXW_FN)(ADDRINFOEXW_*);
```

[↑ Back to docs](system_win32_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_SYSTEM_WIN32_H
#define HEADER_CURL_SYSTEM_WIN32_H
/***************************************************************************
```

[↑ Back to docs](system_win32_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_win32_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_win32_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](system_win32_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_win32_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_win32_h_docs.md)

### `dynamically`

```

/* This is used to dynamically load DLLs */
HMODULE Curl_load_library(LPCTSTR filename);
```

[↑ Back to docs](system_win32_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](system_win32_h_docs.md)

### `else`

```
HMODULE Curl_load_library(LPCTSTR filename);
#else  /* _WIN32 */
#define Curl_win32_init(x) CURLE_OK
```

[↑ Back to docs](system_win32_h_docs.md)

### `endif`

```
#define Curl_win32_init(x) CURLE_OK
#endif /* !_WIN32 */

```

[↑ Back to docs](system_win32_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](system_win32_h_docs.md)

### `extern`

```

extern LARGE_INTEGER Curl_freq;
extern bool Curl_isVistaOrGreater;
```

[↑ Back to docs](system_win32_h_docs.md)


## F

### `FREEADDRINFOEXW_FN`

```
typedef void (CALLBACK *LOOKUP_COMPLETION_FN)(DWORD, DWORD, LPWSAOVERLAPPED);
typedef void (WSAAPI *FREEADDRINFOEXW_FN)(ADDRINFOEXW_*);
typedef int (W...
```

[↑ Back to docs](system_win32_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_win32_h_docs.md)

### `filename`

```
/* This is used to dynamically load DLLs */
HMODULE Curl_load_library(LPCTSTR filename);
#else  /* _WIN32 */
```

[↑ Back to docs](system_win32_h_docs.md)

### `flags`

```

CURLcode Curl_win32_init(long flags);
void Curl_win32_cleanup(long init_flags);
```

[↑ Back to docs](system_win32_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](system_win32_h_docs.md)


## G

### `GETADDRINFOEXCANCEL_FN`

```
typedef void (WSAAPI *FREEADDRINFOEXW_FN)(ADDRINFOEXW_*);
typedef int (WSAAPI *GETADDRINFOEXCANCEL_FN)(LPHANDLE);
typedef int (WSAAPI *GETADDRINFOEXW_...
```

[↑ Back to docs](system_win32_h_docs.md)

### `GETADDRINFOEXW_FN`

```
typedef int (WSAAPI *GETADDRINFOEXCANCEL_FN)(LPHANDLE);
typedef int (WSAAPI *GETADDRINFOEXW_FN)(PCWSTR, PCWSTR, DWORD, LPGUID,
  const ADDRINFOEXW_*, ...
```

[↑ Back to docs](system_win32_h_docs.md)


## H

### `HEADER_CURL_SYSTEM_WIN32_H`

```
#ifndef HEADER_CURL_SYSTEM_WIN32_H
#define HEADER_CURL_SYSTEM_WIN32_H
```

[↑ Back to docs](system_win32_h_docs.md)

### `HMODULE`

```
/* This is used to dynamically load DLLs */
HMODULE Curl_load_library(LPCTSTR filename);
#else  /* _WIN32 */
```

[↑ Back to docs](system_win32_h_docs.md)

### `Holme`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](system_win32_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_win32_h_docs.md)

### `headers`

```

/* We use our own typedef here since some headers might lack this */
typedef unsigned int(WINAPI *IF_NAMETOINDEX_FN)(const char *);
```

[↑ Back to docs](system_win32_h_docs.md)

### `here`

```

/* We use our own typedef here since some headers might lack this */
typedef unsigned int(WINAPI *IF_NAMETOINDEX_FN)(const char *);
```

[↑ Back to docs](system_win32_h_docs.md)

### `hotmail`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](system_win32_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_win32_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_win32_h_docs.md)


## I

### `IF_NAMETOINDEX_FN`

```
/* We use our own typedef here since some headers might lack this */
typedef unsigned int(WINAPI *IF_NAMETOINDEX_FN)(const char *);

```

[↑ Back to docs](system_win32_h_docs.md)

### `Identical`

```

/* Identical copy of addrinfoexW/ADDRINFOEXW */
typedef struct addrinfoexW_
```

[↑ Back to docs](system_win32_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](system_win32_h_docs.md)

### `if_nametoindex`

```

/* This is used instead of if_nametoindex if available on Windows */
extern IF_NAMETOINDEX_FN Curl_if_nametoindex;
```

[↑ Back to docs](system_win32_h_docs.md)

### `ifdef`

```

#ifdef _WIN32

```

[↑ Back to docs](system_win32_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_SYSTEM_WIN32_H
#define HEADER_CURL_SYSTEM_WIN32_H
```

[↑ Back to docs](system_win32_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](system_win32_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](system_win32_h_docs.md)

### `init_flags`

```
CURLcode Curl_win32_init(long flags);
void Curl_win32_cleanup(long init_flags);

```

[↑ Back to docs](system_win32_h_docs.md)

### `instead`

```

/* This is used instead of if_nametoindex if available on Windows */
extern IF_NAMETOINDEX_FN Curl_if_nametoindex;
```

[↑ Back to docs](system_win32_h_docs.md)

### `int`

```
/* We use our own typedef here since some headers might lack this */
typedef unsigned int(WINAPI *IF_NAMETOINDEX_FN)(const char *);

```

[↑ Back to docs](system_win32_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](system_win32_h_docs.md)


## L

### `LARGE_INTEGER`

```

extern LARGE_INTEGER Curl_freq;
extern bool Curl_isVistaOrGreater;
```

[↑ Back to docs](system_win32_h_docs.md)

### `LOOKUP_COMPLETION_FN`

```

typedef void (CALLBACK *LOOKUP_COMPLETION_FN)(DWORD, DWORD, LPWSAOVERLAPPED);
typedef void (WSAAPI *FREEADDRINFOEXW_FN)(ADDRINFOEXW_*);
```

[↑ Back to docs](system_win32_h_docs.md)

### `LPCTSTR`

```
/* This is used to dynamically load DLLs */
HMODULE Curl_load_library(LPCTSTR filename);
#else  /* _WIN32 */
```

[↑ Back to docs](system_win32_h_docs.md)

### `LPGUID`

```
  size_t               ai_bloblen;
  LPGUID               ai_provider;
  struct addrinfoexW_ *ai_next;
```

[↑ Back to docs](system_win32_h_docs.md)

### `LPHANDLE`

```
typedef void (WSAAPI *FREEADDRINFOEXW_FN)(ADDRINFOEXW_*);
typedef int (WSAAPI *GETADDRINFOEXCANCEL_FN)(LPHANDLE);
typedef int (WSAAPI *GETADDRINFOEXW_...
```

[↑ Back to docs](system_win32_h_docs.md)

### `LPOVERLAPPED`

```
typedef int (WSAAPI *GETADDRINFOEXW_FN)(PCWSTR, PCWSTR, DWORD, LPGUID,
  const ADDRINFOEXW_*, ADDRINFOEXW_**, struct timeval*, LPOVERLAPPED,
  LOOKUP_...
```

[↑ Back to docs](system_win32_h_docs.md)

### `LPWSAOVERLAPPED`

```

typedef void (CALLBACK *LOOKUP_COMPLETION_FN)(DWORD, DWORD, LPWSAOVERLAPPED);
typedef void (WSAAPI *FREEADDRINFOEXW_FN)(ADDRINFOEXW_*);
```

[↑ Back to docs](system_win32_h_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](system_win32_h_docs.md)

### `lack`

```

/* We use our own typedef here since some headers might lack this */
typedef unsigned int(WINAPI *IF_NAMETOINDEX_FN)(const char *);
```

[↑ Back to docs](system_win32_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_win32_h_docs.md)

### `load`

```

/* This is used to dynamically load DLLs */
HMODULE Curl_load_library(LPCTSTR filename);
```

[↑ Back to docs](system_win32_h_docs.md)

### `long`

```

CURLcode Curl_win32_init(long flags);
void Curl_win32_cleanup(long init_flags);
```

[↑ Back to docs](system_win32_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_win32_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_win32_h_docs.md)

### `might`

```

/* We use our own typedef here since some headers might lack this */
typedef unsigned int(WINAPI *IF_NAMETOINDEX_FN)(const char *);
```

[↑ Back to docs](system_win32_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_win32_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_win32_h_docs.md)

### `our`

```

/* We use our own typedef here since some headers might lack this */
typedef unsigned int(WINAPI *IF_NAMETOINDEX_FN)(const char *);
```

[↑ Back to docs](system_win32_h_docs.md)

### `own`

```

/* We use our own typedef here since some headers might lack this */
typedef unsigned int(WINAPI *IF_NAMETOINDEX_FN)(const char *);
```

[↑ Back to docs](system_win32_h_docs.md)


## P

### `PCWSTR`

```
typedef int (WSAAPI *GETADDRINFOEXCANCEL_FN)(LPHANDLE);
typedef int (WSAAPI *GETADDRINFOEXW_FN)(PCWSTR, PCWSTR, DWORD, LPGUID,
  const ADDRINFOEXW_*, ...
```

[↑ Back to docs](system_win32_h_docs.md)

### `PWSTR`

```
  size_t               ai_addrlen;
  PWSTR                ai_canonname;
  struct sockaddr     *ai_addr;
```

[↑ Back to docs](system_win32_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](system_win32_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_win32_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](system_win32_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](system_win32_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_win32_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_win32_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](system_win32_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](system_win32_h_docs.md)

### `Steve`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](system_win32_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_win32_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_win32_h_docs.md)

### `since`

```

/* We use our own typedef here since some headers might lack this */
typedef unsigned int(WINAPI *IF_NAMETOINDEX_FN)(const char *);
```

[↑ Back to docs](system_win32_h_docs.md)

### `size_t`

```
  int                  ai_protocol;
  size_t               ai_addrlen;
  PWSTR                ai_canonname;
```

[↑ Back to docs](system_win32_h_docs.md)

### `sockaddr`

```
  PWSTR                ai_canonname;
  struct sockaddr     *ai_addr;
  void                *ai_blob;
```

[↑ Back to docs](system_win32_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_win32_h_docs.md)

### `some`

```

/* We use our own typedef here since some headers might lack this */
typedef unsigned int(WINAPI *IF_NAMETOINDEX_FN)(const char *);
```

[↑ Back to docs](system_win32_h_docs.md)

### `steve_holme`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](system_win32_h_docs.md)

### `struct`

```
/* Identical copy of addrinfoexW/ADDRINFOEXW */
typedef struct addrinfoexW_
{
```

[↑ Back to docs](system_win32_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_win32_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_win32_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_win32_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_win32_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_win32_h_docs.md)

### `timeval`

```
typedef int (WSAAPI *GETADDRINFOEXW_FN)(PCWSTR, PCWSTR, DWORD, LPGUID,
  const ADDRINFOEXW_*, ADDRINFOEXW_**, struct timeval*, LPOVERLAPPED,
  LOOKUP_...
```

[↑ Back to docs](system_win32_h_docs.md)

### `typedef`

```

/* We use our own typedef here since some headers might lack this */
typedef unsigned int(WINAPI *IF_NAMETOINDEX_FN)(const char *);
```

[↑ Back to docs](system_win32_h_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](system_win32_h_docs.md)

### `unsigned`

```
/* We use our own typedef here since some headers might lack this */
typedef unsigned int(WINAPI *IF_NAMETOINDEX_FN)(const char *);

```

[↑ Back to docs](system_win32_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_win32_h_docs.md)

### `used`

```

/* This is used instead of if_nametoindex if available on Windows */
extern IF_NAMETOINDEX_FN Curl_if_nametoindex;
```

[↑ Back to docs](system_win32_h_docs.md)


## V

### `void`

```
CURLcode Curl_win32_init(long flags);
void Curl_win32_cleanup(long init_flags);

```

[↑ Back to docs](system_win32_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](system_win32_h_docs.md)

### `WINAPI`

```
/* We use our own typedef here since some headers might lack this */
typedef unsigned int(WINAPI *IF_NAMETOINDEX_FN)(const char *);

```

[↑ Back to docs](system_win32_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](system_win32_h_docs.md)

### `WSAAPI`

```
typedef void (CALLBACK *LOOKUP_COMPLETION_FN)(DWORD, DWORD, LPWSAOVERLAPPED);
typedef void (WSAAPI *FREEADDRINFOEXW_FN)(ADDRINFOEXW_*);
typedef int (W...
```

[↑ Back to docs](system_win32_h_docs.md)

### `Windows`

```
extern bool Curl_isVistaOrGreater;
extern bool Curl_isWindows8OrGreater;

```

[↑ Back to docs](system_win32_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_win32_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](system_win32_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_win32_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_win32_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
