# Keywords Index: dllmain.c

**Source:** `third_party/curl/lib/dllmain.c`
**Total Keywords:** 122

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dllmain_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dllmain_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dllmain_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dllmain_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dllmain_c_docs.md)


## B

### `BOOL`

```
#ifdef PREVENT_OPENSSL_MEMLEAK
BOOL WINAPI DllMain(HINSTANCE hinstDLL, DWORD fdwReason, LPVOID lpvReserved);
BOOL WINAPI DllMain(HINSTANCE hinstDLL, D...
```

[↑ Back to docs](dllmain_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dllmain_c_docs.md)

### `break`

```
  case DLL_PROCESS_ATTACH:
    break;
  case DLL_PROCESS_DETACH:
```

[↑ Back to docs](dllmain_c_docs.md)

### `build`

```

/* DllMain() must only be defined for Windows and Cygwin DLL builds. */
#if (defined(_WIN32) || defined(__CYGWIN__)) && !defined(CURL_STATICLIB)
```

[↑ Back to docs](dllmain_c_docs.md)

### `builds`

```

/* DllMain() must only be defined for Windows and Cygwin DLL builds. */
#if (defined(_WIN32) || defined(__CYGWIN__)) && !defined(CURL_STATICLIB)
```

[↑ Back to docs](dllmain_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dllmain_c_docs.md)

### `CURL_STATICLIB`

```
/* DllMain() must only be defined for Windows and Cygwin DLL builds. */
#if (defined(_WIN32) || defined(__CYGWIN__)) && !defined(CURL_STATICLIB)

```

[↑ Back to docs](dllmain_c_docs.md)

### `Call`

```
  case DLL_THREAD_DETACH:
    /* Call OPENSSL_thread_stop to prevent a memory leak in case OpenSSL is
       linked statically.
```

[↑ Back to docs](dllmain_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dllmain_c_docs.md)

### `Cygwin`

```

/* DllMain() must only be defined for Windows and Cygwin DLL builds. */
#if (defined(_WIN32) || defined(__CYGWIN__)) && !defined(CURL_STATICLIB)
```

[↑ Back to docs](dllmain_c_docs.md)

### `case`

```
  switch(fdwReason) {
  case DLL_PROCESS_ATTACH:
    break;
```

[↑ Back to docs](dllmain_c_docs.md)

### `com`

```
       linked statically.
       https://github.com/curl/curl/issues/12327#issuecomment-1826405944 */
    OPENSSL_thread_stop();
```

[↑ Back to docs](dllmain_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dllmain_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dllmain_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dllmain_c_docs.md)

### `crypto`

```
#ifdef USE_OPENSSL
#include <openssl/crypto.h>
#endif
```

[↑ Back to docs](dllmain_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dllmain_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](dllmain_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](dllmain_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](dllmain_c_docs.md)


## D

### `DLL`

```

/* DllMain() must only be defined for Windows and Cygwin DLL builds. */
#if (defined(_WIN32) || defined(__CYGWIN__)) && !defined(CURL_STATICLIB)
```

[↑ Back to docs](dllmain_c_docs.md)

### `DLL_PROCESS_ATTACH`

```
  switch(fdwReason) {
  case DLL_PROCESS_ATTACH:
    break;
```

[↑ Back to docs](dllmain_c_docs.md)

### `DLL_PROCESS_DETACH`

```
    break;
  case DLL_PROCESS_DETACH:
    break;
```

[↑ Back to docs](dllmain_c_docs.md)

### `DLL_THREAD_ATTACH`

```
    break;
  case DLL_THREAD_ATTACH:
    break;
```

[↑ Back to docs](dllmain_c_docs.md)

### `DLL_THREAD_DETACH`

```
    break;
  case DLL_THREAD_DETACH:
    /* Call OPENSSL_thread_stop to prevent a memory leak in case OpenSSL is
```

[↑ Back to docs](dllmain_c_docs.md)

### `DWORD`

```
#ifdef PREVENT_OPENSSL_MEMLEAK
BOOL WINAPI DllMain(HINSTANCE hinstDLL, DWORD fdwReason, LPVOID lpvReserved);
BOOL WINAPI DllMain(HINSTANCE hinstDLL, D...
```

[↑ Back to docs](dllmain_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dllmain_c_docs.md)

### `DllMain`

```

/* DllMain() must only be defined for Windows and Cygwin DLL builds. */
#if (defined(_WIN32) || defined(__CYGWIN__)) && !defined(CURL_STATICLIB)
```

[↑ Back to docs](dllmain_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dllmain_c_docs.md)

### `define`

```
#ifdef __CYGWIN__
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
```

[↑ Back to docs](dllmain_c_docs.md)

### `defined`

```

/* DllMain() must only be defined for Windows and Cygwin DLL builds. */
#if (defined(_WIN32) || defined(__CYGWIN__)) && !defined(CURL_STATICLIB)
```

[↑ Back to docs](dllmain_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dllmain_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dllmain_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dllmain_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dllmain_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dllmain_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dllmain_c_docs.md)

### `endif`

```
#include <openssl/crypto.h>
#endif

```

[↑ Back to docs](dllmain_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dllmain_c_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dllmain_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](dllmain_c_docs.md)

### `for`

```

/* DllMain() must only be defined for Windows and Cygwin DLL builds. */
#if (defined(_WIN32) || defined(__CYGWIN__)) && !defined(CURL_STATICLIB)
```

[↑ Back to docs](dllmain_c_docs.md)

### `fourth`

```

/* The fourth-to-last include */
#ifdef __CYGWIN__
```

[↑ Back to docs](dllmain_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](dllmain_c_docs.md)


## G

### `github`

```
       linked statically.
       https://github.com/curl/curl/issues/12327#issuecomment-1826405944 */
    OPENSSL_thread_stop();
```

[↑ Back to docs](dllmain_c_docs.md)


## H

### `HINSTANCE`

```
#ifdef PREVENT_OPENSSL_MEMLEAK
BOOL WINAPI DllMain(HINSTANCE hinstDLL, DWORD fdwReason, LPVOID lpvReserved);
BOOL WINAPI DllMain(HINSTANCE hinstDLL, D...
```

[↑ Back to docs](dllmain_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dllmain_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dllmain_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dllmain_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dllmain_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](dllmain_c_docs.md)

### `ifdef`

```

#ifdef USE_OPENSSL
#include <openssl/crypto.h>
```

[↑ Back to docs](dllmain_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dllmain_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](dllmain_c_docs.md)

### `issuecomment`

```
       linked statically.
       https://github.com/curl/curl/issues/12327#issuecomment-1826405944 */
    OPENSSL_thread_stop();
```

[↑ Back to docs](dllmain_c_docs.md)

### `issues`

```
       linked statically.
       https://github.com/curl/curl/issues/12327#issuecomment-1826405944 */
    OPENSSL_thread_stop();
```

[↑ Back to docs](dllmain_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dllmain_c_docs.md)


## L

### `LIBRESSL_VERSION_NUMBER`

```
    !defined(OPENSSL_IS_BORINGSSL) && \
    !defined(LIBRESSL_VERSION_NUMBER) && \
    (OPENSSL_VERSION_NUMBER >= 0x10100000L)
```

[↑ Back to docs](dllmain_c_docs.md)

### `LPVOID`

```
#ifdef PREVENT_OPENSSL_MEMLEAK
BOOL WINAPI DllMain(HINSTANCE hinstDLL, DWORD fdwReason, LPVOID lpvReserved);
BOOL WINAPI DllMain(HINSTANCE hinstDLL, D...
```

[↑ Back to docs](dllmain_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](dllmain_c_docs.md)

### `last`

```

/* The fourth-to-last include */
#ifdef __CYGWIN__
```

[↑ Back to docs](dllmain_c_docs.md)

### `leak`

```
  case DLL_THREAD_DETACH:
    /* Call OPENSSL_thread_stop to prevent a memory leak in case OpenSSL is
       linked statically.
```

[↑ Back to docs](dllmain_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dllmain_c_docs.md)

### `linked`

```
    /* Call OPENSSL_thread_stop to prevent a memory leak in case OpenSSL is
       linked statically.
       https://github.com/curl/curl/issues/12327...
```

[↑ Back to docs](dllmain_c_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dllmain_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](dllmain_c_docs.md)

### `memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](dllmain_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dllmain_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dllmain_c_docs.md)

### `must`

```

/* DllMain() must only be defined for Windows and Cygwin DLL builds. */
#if (defined(_WIN32) || defined(__CYGWIN__)) && !defined(CURL_STATICLIB)
```

[↑ Back to docs](dllmain_c_docs.md)


## O

### `OPENSSL_IS_AWSLC`

```
#if defined(USE_OPENSSL) && \
    !defined(OPENSSL_IS_AWSLC) && \
    !defined(OPENSSL_IS_BORINGSSL) && \
```

[↑ Back to docs](dllmain_c_docs.md)

### `OPENSSL_IS_BORINGSSL`

```
    !defined(OPENSSL_IS_AWSLC) && \
    !defined(OPENSSL_IS_BORINGSSL) && \
    !defined(LIBRESSL_VERSION_NUMBER) && \
```

[↑ Back to docs](dllmain_c_docs.md)

### `OPENSSL_VERSION_NUMBER`

```
    !defined(LIBRESSL_VERSION_NUMBER) && \
    (OPENSSL_VERSION_NUMBER >= 0x10100000L)
#define PREVENT_OPENSSL_MEMLEAK
```

[↑ Back to docs](dllmain_c_docs.md)

### `OPENSSL_thread_stop`

```
  case DLL_THREAD_DETACH:
    /* Call OPENSSL_thread_stop to prevent a memory leak in case OpenSSL is
       linked statically.
```

[↑ Back to docs](dllmain_c_docs.md)

### `OpenSSL`

```
  case DLL_THREAD_DETACH:
    /* Call OPENSSL_thread_stop to prevent a memory leak in case OpenSSL is
       linked statically.
```

[↑ Back to docs](dllmain_c_docs.md)

### `only`

```

/* DllMain() must only be defined for Windows and Cygwin DLL builds. */
#if (defined(_WIN32) || defined(__CYGWIN__)) && !defined(CURL_STATICLIB)
```

[↑ Back to docs](dllmain_c_docs.md)

### `openssl`

```
#ifdef USE_OPENSSL
#include <openssl/crypto.h>
#endif
```

[↑ Back to docs](dllmain_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dllmain_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](dllmain_c_docs.md)


## P

### `PREVENT_OPENSSL_MEMLEAK`

```
    (OPENSSL_VERSION_NUMBER >= 0x10100000L)
#define PREVENT_OPENSSL_MEMLEAK
#endif
```

[↑ Back to docs](dllmain_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](dllmain_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dllmain_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dllmain_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dllmain_c_docs.md)

### `prevent`

```
  case DLL_THREAD_DETACH:
    /* Call OPENSSL_thread_stop to prevent a memory leak in case OpenSSL is
       linked statically.
```

[↑ Back to docs](dllmain_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dllmain_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dllmain_c_docs.md)

### `return`

```
  }
  return TRUE;
}
```

[↑ Back to docs](dllmain_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](dllmain_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dllmain_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dllmain_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dllmain_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dllmain_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dllmain_c_docs.md)

### `statically`

```
    /* Call OPENSSL_thread_stop to prevent a memory leak in case OpenSSL is
       linked statically.
       https://github.com/curl/curl/issues/12327...
```

[↑ Back to docs](dllmain_c_docs.md)

### `switch`

```

  switch(fdwReason) {
  case DLL_PROCESS_ATTACH:
```

[↑ Back to docs](dllmain_c_docs.md)


## T

### `TRUE`

```
  }
  return TRUE;
}
```

[↑ Back to docs](dllmain_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dllmain_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dllmain_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dllmain_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dllmain_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dllmain_c_docs.md)


## U

### `USE_OPENSSL`

```

#ifdef USE_OPENSSL
#include <openssl/crypto.h>
```

[↑ Back to docs](dllmain_c_docs.md)

### `undef`

```
#ifdef _WIN32
#undef _WIN32
#endif
```

[↑ Back to docs](dllmain_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](dllmain_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dllmain_c_docs.md)


## V

### `void`

```
{
  (void)hinstDLL;
  (void)lpvReserved;
```

[↑ Back to docs](dllmain_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dllmain_c_docs.md)

### `WIN32_LEAN_AND_MEAN`

```
#ifdef __CYGWIN__
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
```

[↑ Back to docs](dllmain_c_docs.md)

### `WINAPI`

```
#ifdef PREVENT_OPENSSL_MEMLEAK
BOOL WINAPI DllMain(HINSTANCE hinstDLL, DWORD fdwReason, LPVOID lpvReserved);
BOOL WINAPI DllMain(HINSTANCE hinstDLL, D...
```

[↑ Back to docs](dllmain_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dllmain_c_docs.md)

### `Windows`

```

/* DllMain() must only be defined for Windows and Cygwin DLL builds. */
#if (defined(_WIN32) || defined(__CYGWIN__)) && !defined(CURL_STATICLIB)
```

[↑ Back to docs](dllmain_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dllmain_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dllmain_c_docs.md)

### `windows`

```
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#ifdef _WIN32
```

[↑ Back to docs](dllmain_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dllmain_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dllmain_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
