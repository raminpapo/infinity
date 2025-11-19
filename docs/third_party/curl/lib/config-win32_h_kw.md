# Keywords Index: config-win32.h

**Source:** `third_party/curl/lib/config-win32.h`
**Total Keywords:** 383

---


## A

### `ADDITIONAL`

```
/* ---------------------------------------------------------------- */
/*                       ADDITIONAL DEFINITIONS                     */
/* -----...
```

[↑ Back to docs](config-win32_h_docs.md)

### `ANSI`

```

/* Define if you have the ANSI C header files. */
#define STDC_HEADERS 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](config-win32_h_docs.md)

### `ARM64`

```
#define OS "thumbv7a-pc-win32"
#elif defined(_M_ARM64) || defined(__aarch64__) /* ARM64 (Windows 10) */
#define OS "aarch64-pc-win32"
```

[↑ Back to docs](config-win32_h_docs.md)

### `ARMv7`

```
#define OS "ia64-pc-win32"
#elif defined(_M_ARM_NT) || defined(__arm__) /* ARMv7-Thumb2 (Windows RT) */
#define OS "thumbv7a-pc-win32"
```

[↑ Back to docs](config-win32_h_docs.md)

### `aarch64`

```
#define OS "thumbv7a-pc-win32"
#elif defined(_M_ARM64) || defined(__aarch64__) /* ARM64 (Windows 10) */
#define OS "aarch64-pc-win32"
```

[↑ Back to docs](config-win32_h_docs.md)

### `about`

```

/* Define to avoid VS2005 complaining about portable C functions. */
#if defined(_MSC_VER) && (_MSC_VER >= 1400)
```

[↑ Back to docs](config-win32_h_docs.md)

### `all`

```

/* Define if you need <malloc.h> header even with <stdlib.h> header file. */
#define NEED_MALLOC_H 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `along`

```
      2000 as a supported build target. VS2008 default installations provides
      an embedded Windows SDK v6.0A along with the claim that Windows 20...
```

[↑ Back to docs](config-win32_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](config-win32_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](config-win32_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](config-win32_h_docs.md)

### `ares`

```

/* Define to enable c-ares asynchronous DNS lookups. */
/* #define USE_ARES 1 */
```

[↑ Back to docs](config-win32_h_docs.md)

### `arg`

```

/* Define to the type of arg 1 for recv. */
#define RECV_TYPE_ARG1 SOCKET
```

[↑ Back to docs](config-win32_h_docs.md)

### `arpa`

```

/* Define if you have the <arpa/inet.h> header file. */
/* #define HAVE_ARPA_INET_H 1 */
```

[↑ Back to docs](config-win32_h_docs.md)

### `asynchronous`

```

/* Define to enable c-ares asynchronous DNS lookups. */
/* #define USE_ARES 1 */
```

[↑ Back to docs](config-win32_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](config-win32_h_docs.md)

### `avoid`

```

/* Define to avoid VS2005 complaining about portable C functions. */
#if defined(_MSC_VER) && (_MSC_VER >= 1400)
```

[↑ Back to docs](config-win32_h_docs.md)


## B

### `basename`

```

/* Define to 1 if you have the `basename' function. */
#if defined(__MINGW32__)
```

[↑ Back to docs](config-win32_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](config-win32_h_docs.md)

### `belief`

```
      an embedded Windows SDK v6.0A along with the claim that Windows 2000 is a
      valid build target for VS2008. Popular belief is that binaries b...
```

[↑ Back to docs](config-win32_h_docs.md)

### `binaries`

```
      an embedded Windows SDK v6.0A along with the claim that Windows 2000 is a
      valid build target for VS2008. Popular belief is that binaries b...
```

[↑ Back to docs](config-win32_h_docs.md)

### `bit`

```
/* mingw-w64 and visual studio >= 2005 (MSVCR80)
   all default to 64-bit time_t unless _USE_32BIT_TIME_T is defined */
#if (defined(_MSC_VER) && (_MS...
```

[↑ Back to docs](config-win32_h_docs.md)

### `bits`

```

/* Number of bits in a file offset, on hosts where this is settable. */
#if defined(USE_WIN32_LARGE_FILES) && defined(__MINGW32__)
```

[↑ Back to docs](config-win32_h_docs.md)

### `bool`

```

/* Define to 1 if you have the <stdbool.h> header file. */
#if (defined(_MSC_VER) && (_MSC_VER >= 1800)) || defined(__MINGW32__)
```

[↑ Back to docs](config-win32_h_docs.md)

### `both`

```
/*
 * Undefine both USE_ARES and USE_THREADS_WIN32 for synchronous DNS.
 */
```

[↑ Back to docs](config-win32_h_docs.md)

### `build`

```

/* Define some minimum and default build targets for Visual Studio */
#if defined(_MSC_VER)
```

[↑ Back to docs](config-win32_h_docs.md)

### `built`

```
      an embedded Windows SDK v6.0A along with the claim that Windows 2000 is a
      valid build target for VS2008. Popular belief is that binaries b...
```

[↑ Back to docs](config-win32_h_docs.md)


## C

### `COMPILER`

```
/* ---------------------------------------------------------------- */
/*                        COMPILER SPECIFIC                         */
/* -----...
```

[↑ Back to docs](config-win32_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](config-win32_h_docs.md)

### `CURL_HAS_NOVELL_LDAPSDK`

```

#if defined(CURL_HAS_NOVELL_LDAPSDK)
#undef USE_WIN32_LDAP
```

[↑ Back to docs](config-win32_h_docs.md)

### `CURL_HAS_OPENLDAP_LDAPSDK`

```
#define HAVE_LDAP_URL_PARSE 1
#elif defined(CURL_HAS_OPENLDAP_LDAPSDK)
#undef USE_WIN32_LDAP
```

[↑ Back to docs](config-win32_h_docs.md)

### `CURL_WINDOWS_APP`

```
/* Define to use the Windows crypto library. */
#if !defined(CURL_WINDOWS_APP)
#define USE_WIN32_CRYPTO
```

[↑ Back to docs](config-win32_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](config-win32_h_docs.md)

### `capable`

```
#if defined(_WIN32_WINNT) && _WIN32_WINNT >= 0x600  /* Vista */
/* Define to 1 if you have a IPv6 capable working inet_ntop function. */
#define HAVE_...
```

[↑ Back to docs](config-win32_h_docs.md)

### `char`

```
/* Define to the type of arg 2 for recv. */
#define RECV_TYPE_ARG2 char *

```

[↑ Back to docs](config-win32_h_docs.md)

### `check`

```

/* VS2008 default target settings and minimum build target check. */
#if defined(_MSC_VER) && (_MSC_VER >= 1500) && (_MSC_VER <= 1600)
```

[↑ Back to docs](config-win32_h_docs.md)

### `chosen`

```
   /* The minimum build target for VS2012 is Vista unless Update 1 is installed
      and the v110_xp toolset is chosen. */
#  if defined(_USING_V110_...
```

[↑ Back to docs](config-win32_h_docs.md)

### `claim`

```
      2000 as a supported build target. VS2008 default installations provides
      an embedded Windows SDK v6.0A along with the claim that Windows 20...
```

[↑ Back to docs](config-win32_h_docs.md)

### `closesocket`

```

/* Define if you have the closesocket function. */
#define HAVE_CLOSESOCKET 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `compiler`

```

/* Define to nothing if compiler does not support 'const' qualifier. */
/* #define const */
```

[↑ Back to docs](config-win32_h_docs.md)

### `complaining`

```

/* Define to avoid VS2005 complaining about portable C functions. */
#if defined(_MSC_VER) && (_MSC_VER >= 1400)
```

[↑ Back to docs](config-win32_h_docs.md)

### `computed`

```

/* Define to the size of `int', as computed by sizeof. */
#define SIZEOF_INT 4
```

[↑ Back to docs](config-win32_h_docs.md)

### `config`

```
/* ================================================================ */
/*               Hand crafted config file for Windows               */
/* =====...
```

[↑ Back to docs](config-win32_h_docs.md)

### `const`

```
/* Define to the type qualifier of arg 2 for send. */
#define SEND_QUAL_ARG2 const

```

[↑ Back to docs](config-win32_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](config-win32_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](config-win32_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](config-win32_h_docs.md)

### `cpu`

```

/* Define cpu-machine-OS */
#ifndef OS
```

[↑ Back to docs](config-win32_h_docs.md)

### `crafted`

```
/* ================================================================ */
/*               Hand crafted config file for Windows               */
/* =====...
```

[↑ Back to docs](config-win32_h_docs.md)

### `crypto`

```

/* Define to use the Windows crypto library. */
#if !defined(CURL_WINDOWS_APP)
```

[↑ Back to docs](config-win32_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](config-win32_h_docs.md)

### `curl_off_t`

```

/* Define to the size of `curl_off_t', as computed by sizeof. */
#define SIZEOF_CURL_OFF_T 8
```

[↑ Back to docs](config-win32_h_docs.md)


## D

### `DEFINITIONS`

```
/* ---------------------------------------------------------------- */
/*                       ADDITIONAL DEFINITIONS                     */
/* -----...
```

[↑ Back to docs](config-win32_h_docs.md)

### `DNS`

```
/* ---------------------------------------------------------------- */
/*                       DNS RESOLVER SPECIALTY                     */
/* -----...
```

[↑ Back to docs](config-win32_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](config-win32_h_docs.md)

### `Default`

```

/* Default define to enable threaded asynchronous DNS lookups. */
#if !defined(USE_SYNC_DNS) && !defined(USE_ARES) && \
```

[↑ Back to docs](config-win32_h_docs.md)

### `Define`

```

/* Define if you have the <arpa/inet.h> header file. */
/* #define HAVE_ARPA_INET_H 1 */
```

[↑ Back to docs](config-win32_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](config-win32_h_docs.md)

### `data`

```

/* Define if the compiler supports the 'long long' data type. */
#if (defined(_MSC_VER) && (_MSC_VER >= 1310)) || defined(__MINGW32__)
```

[↑ Back to docs](config-win32_h_docs.md)

### `default`

```
/* mingw-w64 and visual studio >= 2005 (MSVCR80)
   all default to 64-bit time_t unless _USE_32BIT_TIME_T is defined */
#if (defined(_MSC_VER) && (_MS...
```

[↑ Back to docs](config-win32_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_CONFIG_WIN32_H
#define HEADER_CURL_CONFIG_WIN32_H
/***************************************************************************
```

[↑ Back to docs](config-win32_h_docs.md)

### `defined`

```
/* Define to 1 if you have the <stdbool.h> header file. */
#if (defined(_MSC_VER) && (_MSC_VER >= 1800)) || defined(__MINGW32__)
#define HAVE_STDBOOL_...
```

[↑ Back to docs](config-win32_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](config-win32_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](config-win32_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](config-win32_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](config-win32_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](config-win32_h_docs.md)

### `does`

```

/* Define to nothing if compiler does not support 'const' qualifier. */
/* #define const */
```

[↑ Back to docs](config-win32_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](config-win32_h_docs.md)

### `elif`

```
#  if defined(__MINGW32__)
#  elif defined(_WIN64)
#    define _SSIZE_T_DEFINED
```

[↑ Back to docs](config-win32_h_docs.md)

### `else`

```
#    define ssize_t __int64
#  else
#    define _SSIZE_T_DEFINED
```

[↑ Back to docs](config-win32_h_docs.md)

### `embedded`

```
      2000 as a supported build target. VS2008 default installations provides
      an embedded Windows SDK v6.0A along with the claim that Windows 20...
```

[↑ Back to docs](config-win32_h_docs.md)

### `enable`

```

/* Define to enable c-ares asynchronous DNS lookups. */
/* #define USE_ARES 1 */
```

[↑ Back to docs](config-win32_h_docs.md)

### `endif`

```
#define HAVE_STDBOOL_H 1
#endif

```

[↑ Back to docs](config-win32_h_docs.md)

### `error`

```
#  if (_WIN32_WINNT < VS2008_MIN_TARGET) || (WINVER < VS2008_MIN_TARGET)
#    error VS2008 does not support Windows build targets prior to Windows 200...
```

[↑ Back to docs](config-win32_h_docs.md)

### `even`

```

/* Define if you need <malloc.h> header even with <stdlib.h> header file. */
#define NEED_MALLOC_H 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](config-win32_h_docs.md)


## F

### `FILE`

```
/* ---------------------------------------------------------------- */
/*                          HEADER FILES                            */
/* -----...
```

[↑ Back to docs](config-win32_h_docs.md)

### `FILES`

```
/* ---------------------------------------------------------------- */
/*                          HEADER FILES                            */
/* -----...
```

[↑ Back to docs](config-win32_h_docs.md)

### `FIONBIO`

```

/* Define if you have a working ioctlsocket FIONBIO function. */
#define HAVE_IOCTLSOCKET_FIONBIO 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `FUNCTIONS`

```
/* ---------------------------------------------------------------- */
/*                             FUNCTIONS                            */
/* -----...
```

[↑ Back to docs](config-win32_h_docs.md)

### `fcntl`

```

/* Define if you have the <fcntl.h> header file. */
#define HAVE_FCNTL_H 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](config-win32_h_docs.md)

### `files`

```

/* Define if you have the ANSI C header files. */
#define STDC_HEADERS 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `for`

```
/* ================================================================ */
/*               Hand crafted config file for Windows               */
/* =====...
```

[↑ Back to docs](config-win32_h_docs.md)

### `freeaddrinfo`

```

/* Windows XP is required for freeaddrinfo, getaddrinfo */
#define HAVE_FREEADDRINFO           1
```

[↑ Back to docs](config-win32_h_docs.md)

### `ftruncate`

```

/* Define if you have the ftruncate function. */
#if defined(__MINGW32__)
```

[↑ Back to docs](config-win32_h_docs.md)

### `function`

```

/* Define if you have the closesocket function. */
#define HAVE_CLOSESOCKET 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `functional`

```
      VS2008 using Windows SDK versions v6.X and Windows 2000 as a build target
      are functional. */
#  define VS2008_MIN_TARGET 0x0500
```

[↑ Back to docs](config-win32_h_docs.md)

### `functions`

```

/* Define to avoid VS2005 complaining about portable C functions. */
#if defined(_MSC_VER) && (_MSC_VER >= 1400)
```

[↑ Back to docs](config-win32_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](config-win32_h_docs.md)


## G

### `gcc`

```
#ifndef OS
#if defined(_M_IX86) || defined(__i386__) /* x86 (MSVC or gcc) */
#define OS "i386-pc-win32"
```

[↑ Back to docs](config-win32_h_docs.md)

### `getaddrinfo`

```

/* Windows XP is required for freeaddrinfo, getaddrinfo */
#define HAVE_FREEADDRINFO           1
```

[↑ Back to docs](config-win32_h_docs.md)

### `gethostname`

```

/* Define if you have the gethostname function. */
#define HAVE_GETHOSTNAME 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `getpeername`

```

/* Define to 1 if you have the `getpeername' function. */
#define HAVE_GETPEERNAME 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `getsockname`

```

/* Define to 1 if you have the getsockname function. */
#define HAVE_GETSOCKNAME 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `gettimeofday`

```

/* Define if you have the gettimeofday function. */
#if defined(__MINGW32__)
```

[↑ Back to docs](config-win32_h_docs.md)


## H

### `HAVE_ARPA_INET_H`

```
/* Define if you have the <arpa/inet.h> header file. */
/* #define HAVE_ARPA_INET_H 1 */

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_BASENAME`

```
#if defined(__MINGW32__)
#define HAVE_BASENAME 1
#endif
```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_BOOL_T`

```
#if (defined(_MSC_VER) && (_MSC_VER >= 1800)) || defined(__MINGW32__)
#define HAVE_BOOL_T 1
#endif
```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_CLOSESOCKET`

```
/* Define if you have the closesocket function. */
#define HAVE_CLOSESOCKET 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_FCNTL_H`

```
/* Define if you have the <fcntl.h> header file. */
#define HAVE_FCNTL_H 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_FREEADDRINFO`

```
/* Windows XP is required for freeaddrinfo, getaddrinfo */
#define HAVE_FREEADDRINFO           1
#define HAVE_GETADDRINFO            1
```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_FTRUNCATE`

```
#if defined(__MINGW32__)
#define HAVE_FTRUNCATE 1
#endif
```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_GETADDRINFO`

```
#define HAVE_FREEADDRINFO           1
#define HAVE_GETADDRINFO            1
#define HAVE_GETADDRINFO_THREADSAFE 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_GETADDRINFO_THREADSAFE`

```
#define HAVE_GETADDRINFO            1
#define HAVE_GETADDRINFO_THREADSAFE 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_GETHOSTNAME`

```
/* Define if you have the gethostname function. */
#define HAVE_GETHOSTNAME 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_GETPEERNAME`

```
/* Define to 1 if you have the `getpeername' function. */
#define HAVE_GETPEERNAME 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_GETSOCKNAME`

```
/* Define to 1 if you have the getsockname function. */
#define HAVE_GETSOCKNAME 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_GETTIMEOFDAY`

```
#if defined(__MINGW32__)
#define HAVE_GETTIMEOFDAY 1
#endif
```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_GMTIME_R`

```

/* Windows should not have HAVE_GMTIME_R defined */
/* #undef HAVE_GMTIME_R */
```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_INET_NTOP`

```
/* Define to 1 if you have a IPv6 capable working inet_ntop function. */
#define HAVE_INET_NTOP 1
/* Define to 1 if you have a IPv6 capable working in...
```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_INET_PTON`

```
/* Define to 1 if you have a IPv6 capable working inet_pton function. */
#define HAVE_INET_PTON 1
#endif
```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_IOCTLSOCKET`

```
/* Define if you have the ioctlsocket function. */
#define HAVE_IOCTLSOCKET 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_IOCTLSOCKET_FIONBIO`

```
/* Define if you have a working ioctlsocket FIONBIO function. */
#define HAVE_IOCTLSOCKET_FIONBIO 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_IO_H`

```
/* Define if you have the <io.h> header file. */
#define HAVE_IO_H 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_LDAP_SSL`

```
#undef USE_WIN32_LDAP
#define HAVE_LDAP_SSL_H 1
#define HAVE_LDAP_URL_PARSE 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_LDAP_SSL_H`

```
#undef USE_WIN32_LDAP
#define HAVE_LDAP_SSL_H 1
#define HAVE_LDAP_URL_PARSE 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_LDAP_URL_PARSE`

```
#define HAVE_LDAP_SSL_H 1
#define HAVE_LDAP_URL_PARSE 1
#elif defined(CURL_HAS_OPENLDAP_LDAPSDK)
```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_LIBGEN_H`

```
#if defined(__MINGW32__)
#define HAVE_LIBGEN_H 1
#endif
```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_LOCALE_H`

```
/* Define if you have the <locale.h> header file. */
#define HAVE_LOCALE_H 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_LONGLONG`

```
#if (defined(_MSC_VER) && (_MSC_VER >= 1310)) || defined(__MINGW32__)
#define HAVE_LONGLONG 1
#endif
```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_NETDB_H`

```
/* Define if you have the <netdb.h> header file. */
/* #define HAVE_NETDB_H 1 */

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_NETINET_IN_H`

```
/* Define if you have the <netinet/in.h> header file. */
/* #define HAVE_NETINET_IN_H 1 */

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_RECV`

```
/* Define if you have the recv function. */
#define HAVE_RECV 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_SELECT`

```
/* Define if you have the select function. */
#define HAVE_SELECT 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_SEND`

```
/* Define if you have the send function. */
#define HAVE_SEND 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_SETLOCALE`

```
/* Define if you have the setlocale function. */
#define HAVE_SETLOCALE 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_SETMODE`

```
/* Define if you have the setmode function. */
#define HAVE_SETMODE 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_SIGNAL`

```
/* Define to 1 if you have the signal function. */
#define HAVE_SIGNAL 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_SNPRINTF`

```
#if (defined(_MSC_VER) && (_MSC_VER >= 1900)) || defined(__MINGW32__)
#define HAVE_SNPRINTF 1
#endif
```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_SOCKADDR_IN6_SIN6_SCOPE_ID`

```
/* Define if struct sockaddr_in6 has the sin6_scope_id member. */
#define HAVE_SOCKADDR_IN6_SIN6_SCOPE_ID 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_SOCKET`

```
/* Define if you have the socket function. */
#define HAVE_SOCKET 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_STDBOOL_H`

```
#if (defined(_MSC_VER) && (_MSC_VER >= 1800)) || defined(__MINGW32__)
#define HAVE_STDBOOL_H 1
#endif
```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_STRCASECMP`

```
#if defined(__MINGW32__)
#define HAVE_STRCASECMP 1
#endif
```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_STRDUP`

```
/* Define if you have the strdup function. */
#define HAVE_STRDUP 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_STRICMP`

```
/* Define if you have the stricmp function. */
#define HAVE_STRICMP 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_STRTOK_R`

```
#if defined(__MINGW32__)
#define HAVE_STRTOK_R 1
#endif
```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_STRTOLL`

```
#if (defined(_MSC_VER) && (_MSC_VER >= 1800)) || defined(__MINGW32__)
#define HAVE_STRTOLL 1
#endif
```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_STRUCT_SOCKADDR_STORAGE`

```
/* Define if you have struct sockaddr_storage. */
#define HAVE_STRUCT_SOCKADDR_STORAGE 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_STRUCT_TIMEVAL`

```
/* Define if you have struct timeval. */
#define HAVE_STRUCT_TIMEVAL 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_SYS_PARAM_H`

```
#if defined(__MINGW32__)
#define HAVE_SYS_PARAM_H 1
#endif
```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_SYS_SELECT_H`

```
/* Define if you have the <sys/select.h> header file. */
/* #define HAVE_SYS_SELECT_H 1 */

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_SYS_SOCKET_H`

```
/* Define if you have the <sys/socket.h> header file. */
/* #define HAVE_SYS_SOCKET_H 1 */

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_SYS_SOCKIO_H`

```
/* Define if you have the <sys/sockio.h> header file. */
/* #define HAVE_SYS_SOCKIO_H 1 */

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_SYS_STAT_H`

```
/* Define if you have the <sys/stat.h> header file. */
#define HAVE_SYS_STAT_H 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_SYS_TIME_H`

```
#if defined(__MINGW32__)
#define HAVE_SYS_TIME_H 1
#endif
```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_SYS_TYPES_H`

```
/* Define if you have the <sys/types.h> header file. */
#define HAVE_SYS_TYPES_H 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_SYS_UTIME_H`

```
/* Define if you have the <sys/utime.h> header file. */
#define HAVE_SYS_UTIME_H 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_TERMIOS_H`

```
/* Define if you have the <termios.h> header file. */
/* #define HAVE_TERMIOS_H 1 */

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_TERMIO_H`

```
/* Define if you have the <termio.h> header file. */
/* #define HAVE_TERMIO_H 1 */

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_UNISTD_H`

```
#if defined(__MINGW32__)
#define HAVE_UNISTD_H 1
#endif
```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE_UTIME`

```
/* Define if you have the utime function. */
#define HAVE_UTIME 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `HAVE__FSEEKI64`

```
#ifdef USE_WIN32_LARGE_FILES
#define HAVE__FSEEKI64
#endif
```

[↑ Back to docs](config-win32_h_docs.md)

### `HEADER`

```
#ifndef HEADER_CURL_CONFIG_WIN32_H
#define HEADER_CURL_CONFIG_WIN32_H
```

[↑ Back to docs](config-win32_h_docs.md)

### `HEADER_CURL_CONFIG_WIN32_H`

```
#ifndef HEADER_CURL_CONFIG_WIN32_H
#define HEADER_CURL_CONFIG_WIN32_H
```

[↑ Back to docs](config-win32_h_docs.md)

### `Hand`

```
/* ================================================================ */
/*               Hand crafted config file for Windows               */
/* =====...
```

[↑ Back to docs](config-win32_h_docs.md)

### `has`

```

/* Define if struct sockaddr_in6 has the sin6_scope_id member. */
#define HAVE_SOCKADDR_IN6_SIN6_SCOPE_ID 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](config-win32_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](config-win32_h_docs.md)

### `header`

```

/* Define if you have the <arpa/inet.h> header file. */
/* #define HAVE_ARPA_INET_H 1 */
```

[↑ Back to docs](config-win32_h_docs.md)

### `hosts`

```

/* Number of bits in a file offset, on hosts where this is settable. */
#if defined(USE_WIN32_LARGE_FILES) && defined(__MINGW32__)
```

[↑ Back to docs](config-win32_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](config-win32_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](config-win32_h_docs.md)


## I

### `INFO`

```
/* ---------------------------------------------------------------- */
/*                        OTHER HEADER INFO                         */
/* -----...
```

[↑ Back to docs](config-win32_h_docs.md)

### `IPv6`

```
#if defined(_WIN32_WINNT) && _WIN32_WINNT >= 0x600  /* Vista */
/* Define to 1 if you have a IPv6 capable working inet_ntop function. */
#define HAVE_...
```

[↑ Back to docs](config-win32_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](config-win32_h_docs.md)

### `Itanium`

```
#define OS "x86_64-pc-win32"
#elif defined(_M_IA64) || defined(__ia64__) /* Itanium */
#define OS "ia64-pc-win32"
```

[↑ Back to docs](config-win32_h_docs.md)

### `i386`

```
#ifndef OS
#if defined(_M_IX86) || defined(__i386__) /* x86 (MSVC or gcc) */
#define OS "i386-pc-win32"
```

[↑ Back to docs](config-win32_h_docs.md)

### `ia64`

```
#define OS "x86_64-pc-win32"
#elif defined(_M_IA64) || defined(__ia64__) /* Itanium */
#define OS "ia64-pc-win32"
```

[↑ Back to docs](config-win32_h_docs.md)

### `ifdef`

```

#ifdef USE_WIN32_LARGE_FILES
#define HAVE__FSEEKI64
```

[↑ Back to docs](config-win32_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_CONFIG_WIN32_H
#define HEADER_CURL_CONFIG_WIN32_H
```

[↑ Back to docs](config-win32_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](config-win32_h_docs.md)

### `in_addr_t`

```

/* Define if in_addr_t is not an available 'typedefed' type. */
#define in_addr_t unsigned long
```

[↑ Back to docs](config-win32_h_docs.md)

### `inet`

```

/* Define if you have the <arpa/inet.h> header file. */
/* #define HAVE_ARPA_INET_H 1 */
```

[↑ Back to docs](config-win32_h_docs.md)

### `inet_ntop`

```
#if defined(_WIN32_WINNT) && _WIN32_WINNT >= 0x600  /* Vista */
/* Define to 1 if you have a IPv6 capable working inet_ntop function. */
#define HAVE_...
```

[↑ Back to docs](config-win32_h_docs.md)

### `inet_pton`

```
#define HAVE_INET_NTOP 1
/* Define to 1 if you have a IPv6 capable working inet_pton function. */
#define HAVE_INET_PTON 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `installations`

```
   /* Officially, Microsoft's Windows SDK versions 6.X does not support Windows
      2000 as a supported build target. VS2008 default installations p...
```

[↑ Back to docs](config-win32_h_docs.md)

### `installed`

```

   /* The minimum build target for VS2012 is Vista unless Update 1 is installed
      and the v110_xp toolset is chosen. */
```

[↑ Back to docs](config-win32_h_docs.md)

### `int`

```
/* Define to the type of arg 3 for recv. */
#define RECV_TYPE_ARG3 int

```

[↑ Back to docs](config-win32_h_docs.md)

### `ioctlsocket`

```

/* Define if you have the ioctlsocket function. */
#define HAVE_IOCTLSOCKET 1
```

[↑ Back to docs](config-win32_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](config-win32_h_docs.md)


## L

### `LARGE`

```
/* ---------------------------------------------------------------- */
/*                        LARGE FILE SUPPORT                        */
/* -----...
```

[↑ Back to docs](config-win32_h_docs.md)

### `LDAP`

```
/* ---------------------------------------------------------------- */
/*                           LDAP SUPPORT                           */
/* -----...
```

[↑ Back to docs](config-win32_h_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](config-win32_h_docs.md)

### `libgen`

```

/* Define to 1 if you have the <libgen.h> header file. */
#if defined(__MINGW32__)
```

[↑ Back to docs](config-win32_h_docs.md)

### `library`

```

/* Define to use the Windows crypto library. */
#if !defined(CURL_WINDOWS_APP)
```

[↑ Back to docs](config-win32_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](config-win32_h_docs.md)

### `locale`

```

/* Define if you have the <locale.h> header file. */
#define HAVE_LOCALE_H 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `long`

```
/* Define if in_addr_t is not an available 'typedefed' type. */
#define in_addr_t unsigned long

```

[↑ Back to docs](config-win32_h_docs.md)

### `lookup`

```

/* Define to enable c-ares asynchronous DNS lookups. */
/* #define USE_ARES 1 */
```

[↑ Back to docs](config-win32_h_docs.md)

### `lookups`

```

/* Define to enable c-ares asynchronous DNS lookups. */
/* #define USE_ARES 1 */
```

[↑ Back to docs](config-win32_h_docs.md)


## M

### `MSVC`

```

/* mingw-w64 and visual studio >= 2005 (MSVCR80)
   all default to 64-bit time_t unless _USE_32BIT_TIME_T is defined */
```

[↑ Back to docs](config-win32_h_docs.md)

### `MSVCR80`

```

/* mingw-w64 and visual studio >= 2005 (MSVCR80)
   all default to 64-bit time_t unless _USE_32BIT_TIME_T is defined */
```

[↑ Back to docs](config-win32_h_docs.md)

### `Microsoft`

```
#if defined(_MSC_VER)
   /* Officially, Microsoft's Windows SDK versions 6.X does not support Windows
      2000 as a supported build target. VS2008 d...
```

[↑ Back to docs](config-win32_h_docs.md)

### `machine`

```

/* Define cpu-machine-OS */
#ifndef OS
```

[↑ Back to docs](config-win32_h_docs.md)

### `malloc`

```

/* Define if you need <malloc.h> header even with <stdlib.h> header file. */
#define NEED_MALLOC_H 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `manual`

```

/* If you want to build curl with the built-in manual */
#define USE_MANUAL 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](config-win32_h_docs.md)

### `member`

```

/* Define if struct sockaddr_in6 has the sin6_scope_id member. */
#define HAVE_SOCKADDR_IN6_SIN6_SCOPE_ID 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](config-win32_h_docs.md)

### `mingw`

```

/* mingw-w64 and visual studio >= 2005 (MSVCR80)
   all default to 64-bit time_t unless _USE_32BIT_TIME_T is defined */
```

[↑ Back to docs](config-win32_h_docs.md)

### `minimum`

```

/* Define some minimum and default build targets for Visual Studio */
#if defined(_MSC_VER)
```

[↑ Back to docs](config-win32_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](config-win32_h_docs.md)

### `most`

```
#if defined(USE_ARES) && defined(USE_THREADS_WIN32)
#  error "Only one DNS lookup specialty may be defined at most"
#endif
```

[↑ Back to docs](config-win32_h_docs.md)


## N

### `NEED_MALLOC_H`

```
/* Define if you need <malloc.h> header even with <stdlib.h> header file. */
#define NEED_MALLOC_H 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `Name`

```

/* Name of package */
#define PACKAGE "curl"
```

[↑ Back to docs](config-win32_h_docs.md)

### `Number`

```

/* Number of bits in a file offset, on hosts where this is settable. */
#if defined(USE_WIN32_LARGE_FILES) && defined(__MINGW32__)
```

[↑ Back to docs](config-win32_h_docs.md)

### `need`

```

/* Define if you need <malloc.h> header even with <stdlib.h> header file. */
#define NEED_MALLOC_H 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `netdb`

```

/* Define if you have the <netdb.h> header file. */
/* #define HAVE_NETDB_H 1 */
```

[↑ Back to docs](config-win32_h_docs.md)

### `netinet`

```

/* Define if you have the <netinet/in.h> header file. */
/* #define HAVE_NETINET_IN_H 1 */
```

[↑ Back to docs](config-win32_h_docs.md)

### `not`

```

/* Define if in_addr_t is not an available 'typedefed' type. */
#define in_addr_t unsigned long
```

[↑ Back to docs](config-win32_h_docs.md)

### `nothing`

```

/* Define to nothing if compiler does not support 'const' qualifier. */
/* #define const */
```

[↑ Back to docs](config-win32_h_docs.md)


## O

### `OTHER`

```
/* ---------------------------------------------------------------- */
/*                        OTHER HEADER INFO                         */
/* -----...
```

[↑ Back to docs](config-win32_h_docs.md)

### `Officially`

```
#if defined(_MSC_VER)
   /* Officially, Microsoft's Windows SDK versions 6.X does not support Windows
      2000 as a supported build target. VS2008 d...
```

[↑ Back to docs](config-win32_h_docs.md)

### `Only`

```
#if defined(USE_ARES) && defined(USE_THREADS_WIN32)
#  error "Only one DNS lookup specialty may be defined at most"
#endif
```

[↑ Back to docs](config-win32_h_docs.md)

### `off_t`

```

/* Define to the size of `curl_off_t', as computed by sizeof. */
#define SIZEOF_CURL_OFF_T 8
```

[↑ Back to docs](config-win32_h_docs.md)

### `offset`

```

/* Number of bits in a file offset, on hosts where this is settable. */
#if defined(USE_WIN32_LARGE_FILES) && defined(__MINGW32__)
```

[↑ Back to docs](config-win32_h_docs.md)

### `one`

```
#if defined(USE_ARES) && defined(USE_THREADS_WIN32)
#  error "Only one DNS lookup specialty may be defined at most"
#endif
```

[↑ Back to docs](config-win32_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](config-win32_h_docs.md)

### `override`

```

   /* VS2008 default build target is Windows Vista. We override default target
      to be Windows XP. */
```

[↑ Back to docs](config-win32_h_docs.md)


## P

### `PACKAGE`

```
/* Name of package */
#define PACKAGE "curl"

```

[↑ Back to docs](config-win32_h_docs.md)

### `Popular`

```
      an embedded Windows SDK v6.0A along with the claim that Windows 2000 is a
      valid build target for VS2008. Popular belief is that binaries b...
```

[↑ Back to docs](config-win32_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](config-win32_h_docs.md)

### `package`

```

/* Name of package */
#define PACKAGE "curl"
```

[↑ Back to docs](config-win32_h_docs.md)

### `param`

```

/* Define if you have the <sys/param.h> header file. */
#if defined(__MINGW32__)
```

[↑ Back to docs](config-win32_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](config-win32_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](config-win32_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](config-win32_h_docs.md)

### `portable`

```

/* Define to avoid VS2005 complaining about portable C functions. */
#if defined(_MSC_VER) && (_MSC_VER >= 1400)
```

[↑ Back to docs](config-win32_h_docs.md)

### `prior`

```
#  if (_WIN32_WINNT < VS2008_MIN_TARGET) || (WINVER < VS2008_MIN_TARGET)
#    error VS2008 does not support Windows build targets prior to Windows 200...
```

[↑ Back to docs](config-win32_h_docs.md)

### `provides`

```
   /* Officially, Microsoft's Windows SDK versions 6.X does not support Windows
      2000 as a supported build target. VS2008 default installations p...
```

[↑ Back to docs](config-win32_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](config-win32_h_docs.md)


## Q

### `qualifier`

```

/* Define to the type qualifier of arg 2 for send. */
#define SEND_QUAL_ARG2 const
```

[↑ Back to docs](config-win32_h_docs.md)


## R

### `RECV_TYPE_ARG1`

```
/* Define to the type of arg 1 for recv. */
#define RECV_TYPE_ARG1 SOCKET

```

[↑ Back to docs](config-win32_h_docs.md)

### `RECV_TYPE_ARG2`

```
/* Define to the type of arg 2 for recv. */
#define RECV_TYPE_ARG2 char *

```

[↑ Back to docs](config-win32_h_docs.md)

### `RECV_TYPE_ARG3`

```
/* Define to the type of arg 3 for recv. */
#define RECV_TYPE_ARG3 int

```

[↑ Back to docs](config-win32_h_docs.md)

### `RECV_TYPE_ARG4`

```
/* Define to the type of arg 4 for recv. */
#define RECV_TYPE_ARG4 int

```

[↑ Back to docs](config-win32_h_docs.md)

### `RECV_TYPE_RETV`

```
/* Define to the function return type for recv. */
#define RECV_TYPE_RETV int

```

[↑ Back to docs](config-win32_h_docs.md)

### `RELATED`

```
/* ---------------------------------------------------------------- */
/*                          STRUCT RELATED                          */
/* -----...
```

[↑ Back to docs](config-win32_h_docs.md)

### `REPLACEMENTS`

```
/* ---------------------------------------------------------------- */
/*                       TYPEDEF REPLACEMENTS                       */
/* -----...
```

[↑ Back to docs](config-win32_h_docs.md)

### `RESOLVER`

```
/* ---------------------------------------------------------------- */
/*                       DNS RESOLVER SPECIALTY                     */
/* -----...
```

[↑ Back to docs](config-win32_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](config-win32_h_docs.md)

### `recv`

```

/* Define if you have the recv function. */
#define HAVE_RECV 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `required`

```

/* Windows XP is required for freeaddrinfo, getaddrinfo */
#define HAVE_FREEADDRINFO           1
```

[↑ Back to docs](config-win32_h_docs.md)

### `return`

```

/* Define to the function return type for recv. */
#define RECV_TYPE_RETV int
```

[↑ Back to docs](config-win32_h_docs.md)


## S

### `SDK`

```
#if defined(_MSC_VER)
   /* Officially, Microsoft's Windows SDK versions 6.X does not support Windows
      2000 as a supported build target. VS2008 d...
```

[↑ Back to docs](config-win32_h_docs.md)

### `SEND_QUAL_ARG2`

```
/* Define to the type qualifier of arg 2 for send. */
#define SEND_QUAL_ARG2 const

```

[↑ Back to docs](config-win32_h_docs.md)

### `SEND_TYPE_ARG1`

```
/* Define to the type of arg 1 for send. */
#define SEND_TYPE_ARG1 SOCKET

```

[↑ Back to docs](config-win32_h_docs.md)

### `SEND_TYPE_ARG2`

```
/* Define to the type of arg 2 for send. */
#define SEND_TYPE_ARG2 char *

```

[↑ Back to docs](config-win32_h_docs.md)

### `SEND_TYPE_ARG3`

```
/* Define to the type of arg 3 for send. */
#define SEND_TYPE_ARG3 int

```

[↑ Back to docs](config-win32_h_docs.md)

### `SEND_TYPE_ARG4`

```
/* Define to the type of arg 4 for send. */
#define SEND_TYPE_ARG4 int

```

[↑ Back to docs](config-win32_h_docs.md)

### `SEND_TYPE_RETV`

```
/* Define to the function return type for send. */
#define SEND_TYPE_RETV int

```

[↑ Back to docs](config-win32_h_docs.md)

### `SIZEOF_CURL_OFF_T`

```
/* Define to the size of `curl_off_t', as computed by sizeof. */
#define SIZEOF_CURL_OFF_T 8

```

[↑ Back to docs](config-win32_h_docs.md)

### `SIZEOF_INT`

```
/* Define to the size of `int', as computed by sizeof. */
#define SIZEOF_INT 4

```

[↑ Back to docs](config-win32_h_docs.md)

### `SIZEOF_LONG`

```
/* Define to the size of `long long', as computed by sizeof. */
/* #define SIZEOF_LONG_LONG 8 */

```

[↑ Back to docs](config-win32_h_docs.md)

### `SIZEOF_LONG_LONG`

```
/* Define to the size of `long long', as computed by sizeof. */
/* #define SIZEOF_LONG_LONG 8 */

```

[↑ Back to docs](config-win32_h_docs.md)

### `SIZEOF_OFF_T`

```
  defined(_FILE_OFFSET_BITS) && (_FILE_OFFSET_BITS == 64)
#  define SIZEOF_OFF_T 8
#else
```

[↑ Back to docs](config-win32_h_docs.md)

### `SIZEOF_SIZE_T`

```
#if defined(_WIN64)
#  define SIZEOF_SIZE_T 8
#else
```

[↑ Back to docs](config-win32_h_docs.md)

### `SIZEOF_TIME_T`

```
#  ifndef _USE_32BIT_TIME_T
#    define SIZEOF_TIME_T 8
#  else
```

[↑ Back to docs](config-win32_h_docs.md)

### `SIZES`

```
/* ---------------------------------------------------------------- */
/*                            TYPE SIZES                            */
/* -----...
```

[↑ Back to docs](config-win32_h_docs.md)

### `SOCKET`

```
/* Define if you have the <sys/socket.h> header file. */
/* #define HAVE_SYS_SOCKET_H 1 */

```

[↑ Back to docs](config-win32_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](config-win32_h_docs.md)

### `SPECIALTY`

```
/* ---------------------------------------------------------------- */
/*                       DNS RESOLVER SPECIALTY                     */
/* -----...
```

[↑ Back to docs](config-win32_h_docs.md)

### `SPECIFIC`

```
/* ---------------------------------------------------------------- */
/*                        COMPILER SPECIFIC                         */
/* -----...
```

[↑ Back to docs](config-win32_h_docs.md)

### `STDC_HEADERS`

```
/* Define if you have the ANSI C header files. */
#define STDC_HEADERS 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `STRUCT`

```
/* ---------------------------------------------------------------- */
/*                          STRUCT RELATED                          */
/* -----...
```

[↑ Back to docs](config-win32_h_docs.md)

### `SUPPORT`

```
/* ---------------------------------------------------------------- */
/*                        LARGE FILE SUPPORT                        */
/* -----...
```

[↑ Back to docs](config-win32_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](config-win32_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](config-win32_h_docs.md)

### `Studio`

```

/* Define some minimum and default build targets for Visual Studio */
#if defined(_MSC_VER)
```

[↑ Back to docs](config-win32_h_docs.md)

### `select`

```

/* Define if you have the <sys/select.h> header file. */
/* #define HAVE_SYS_SELECT_H 1 */
```

[↑ Back to docs](config-win32_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](config-win32_h_docs.md)

### `send`

```

/* Define if you have the send function. */
#define HAVE_SEND 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `setlocale`

```

/* Define if you have the setlocale function. */
#define HAVE_SETLOCALE 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `setmode`

```

/* Define if you have the setmode function. */
#define HAVE_SETMODE 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `settable`

```

/* Number of bits in a file offset, on hosts where this is settable. */
#if defined(USE_WIN32_LARGE_FILES) && defined(__MINGW32__)
```

[↑ Back to docs](config-win32_h_docs.md)

### `settings`

```

/* VS2008 default target settings and minimum build target check. */
#if defined(_MSC_VER) && (_MSC_VER >= 1500) && (_MSC_VER <= 1600)
```

[↑ Back to docs](config-win32_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](config-win32_h_docs.md)

### `signal`

```

/* Define to 1 if you have the signal function. */
#define HAVE_SIGNAL 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `sin6_scope_id`

```

/* Define if struct sockaddr_in6 has the sin6_scope_id member. */
#define HAVE_SOCKADDR_IN6_SIN6_SCOPE_ID 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `size`

```

/* Define if ssize_t is not an available 'typedefed' type. */
#ifndef _SSIZE_T_DEFINED
```

[↑ Back to docs](config-win32_h_docs.md)

### `size_t`

```

/* Define if ssize_t is not an available 'typedefed' type. */
#ifndef _SSIZE_T_DEFINED
```

[↑ Back to docs](config-win32_h_docs.md)

### `sizeof`

```

/* Define to the size of `int', as computed by sizeof. */
#define SIZEOF_INT 4
```

[↑ Back to docs](config-win32_h_docs.md)

### `snprintf`

```

/* Define to 1 if you have the snprintf function. */
#if (defined(_MSC_VER) && (_MSC_VER >= 1900)) || defined(__MINGW32__)
```

[↑ Back to docs](config-win32_h_docs.md)

### `sockaddr_in6`

```

/* Define if struct sockaddr_in6 has the sin6_scope_id member. */
#define HAVE_SOCKADDR_IN6_SIN6_SCOPE_ID 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `sockaddr_storage`

```

/* Define if you have struct sockaddr_storage. */
#define HAVE_STRUCT_SOCKADDR_STORAGE 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `socket`

```

/* Define if you have the <sys/socket.h> header file. */
/* #define HAVE_SYS_SOCKET_H 1 */
```

[↑ Back to docs](config-win32_h_docs.md)

### `sockets`

```

/* Define to use Unix sockets. */
#define USE_UNIX_SOCKETS
```

[↑ Back to docs](config-win32_h_docs.md)

### `sockio`

```

/* Define if you have the <sys/sockio.h> header file. */
/* #define HAVE_SYS_SOCKIO_H 1 */
```

[↑ Back to docs](config-win32_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](config-win32_h_docs.md)

### `some`

```

/* Define some minimum and default build targets for Visual Studio */
#if defined(_MSC_VER)
```

[↑ Back to docs](config-win32_h_docs.md)

### `specialty`

```
#if defined(USE_ARES) && defined(USE_THREADS_WIN32)
#  error "Only one DNS lookup specialty may be defined at most"
#endif
```

[↑ Back to docs](config-win32_h_docs.md)

### `ssize_t`

```

/* Define if ssize_t is not an available 'typedefed' type. */
#ifndef _SSIZE_T_DEFINED
```

[↑ Back to docs](config-win32_h_docs.md)

### `stat`

```

/* Define if you have the <sys/stat.h> header file. */
#define HAVE_SYS_STAT_H 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `stdbool`

```

/* Define to 1 if you have the <stdbool.h> header file. */
#if (defined(_MSC_VER) && (_MSC_VER >= 1800)) || defined(__MINGW32__)
```

[↑ Back to docs](config-win32_h_docs.md)

### `stdlib`

```

/* Define if you need <malloc.h> header even with <stdlib.h> header file. */
#define NEED_MALLOC_H 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `strcasecmp`

```

/* Define if you have the strcasecmp function. */
#if defined(__MINGW32__)
```

[↑ Back to docs](config-win32_h_docs.md)

### `strdup`

```

/* Define if you have the strdup function. */
#define HAVE_STRDUP 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `stricmp`

```

/* Define if you have the stricmp function. */
#define HAVE_STRICMP 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `strtok_r`

```

/* Define to 1 if you have the strtok_r function. */
#if defined(__MINGW32__)
```

[↑ Back to docs](config-win32_h_docs.md)

### `strtoll`

```

/* Define if you have the strtoll function. */
#if (defined(_MSC_VER) && (_MSC_VER >= 1800)) || defined(__MINGW32__)
```

[↑ Back to docs](config-win32_h_docs.md)

### `struct`

```

/* Define if you have struct sockaddr_storage. */
#define HAVE_STRUCT_SOCKADDR_STORAGE 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `studio`

```

/* mingw-w64 and visual studio >= 2005 (MSVCR80)
   all default to 64-bit time_t unless _USE_32BIT_TIME_T is defined */
```

[↑ Back to docs](config-win32_h_docs.md)

### `support`

```

/* Define to nothing if compiler does not support 'const' qualifier. */
/* #define const */
```

[↑ Back to docs](config-win32_h_docs.md)

### `supported`

```
   /* Officially, Microsoft's Windows SDK versions 6.X does not support Windows
      2000 as a supported build target. VS2008 default installations p...
```

[↑ Back to docs](config-win32_h_docs.md)

### `supports`

```

/* Define if the compiler supports the 'long long' data type. */
#if (defined(_MSC_VER) && (_MSC_VER >= 1310)) || defined(__MINGW32__)
```

[↑ Back to docs](config-win32_h_docs.md)

### `synchronous`

```
/*
 * Undefine both USE_ARES and USE_THREADS_WIN32 for synchronous DNS.
 */
```

[↑ Back to docs](config-win32_h_docs.md)

### `sys`

```

/* Define if you have the <sys/param.h> header file. */
#if defined(__MINGW32__)
```

[↑ Back to docs](config-win32_h_docs.md)


## T

### `TYPE`

```
/* Define if you have the <sys/types.h> header file. */
#define HAVE_SYS_TYPES_H 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `TYPEDEF`

```
/* ---------------------------------------------------------------- */
/*                       TYPEDEF REPLACEMENTS                       */
/* -----...
```

[↑ Back to docs](config-win32_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](config-win32_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](config-win32_h_docs.md)

### `Thumb2`

```
#define OS "ia64-pc-win32"
#elif defined(_M_ARM_NT) || defined(__arm__) /* ARMv7-Thumb2 (Windows RT) */
#define OS "thumbv7a-pc-win32"
```

[↑ Back to docs](config-win32_h_docs.md)

### `target`

```

/* Define some minimum and default build targets for Visual Studio */
#if defined(_MSC_VER)
```

[↑ Back to docs](config-win32_h_docs.md)

### `targets`

```

/* Define some minimum and default build targets for Visual Studio */
#if defined(_MSC_VER)
```

[↑ Back to docs](config-win32_h_docs.md)

### `termio`

```

/* Define if you have the <termio.h> header file. */
/* #define HAVE_TERMIO_H 1 */
```

[↑ Back to docs](config-win32_h_docs.md)

### `termios`

```

/* Define if you have the <termios.h> header file. */
/* #define HAVE_TERMIOS_H 1 */
```

[↑ Back to docs](config-win32_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](config-win32_h_docs.md)

### `that`

```
      2000 as a supported build target. VS2008 default installations provides
      an embedded Windows SDK v6.0A along with the claim that Windows 20...
```

[↑ Back to docs](config-win32_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](config-win32_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](config-win32_h_docs.md)

### `threaded`

```

/* Default define to enable threaded asynchronous DNS lookups. */
#if !defined(USE_SYNC_DNS) && !defined(USE_ARES) && \
```

[↑ Back to docs](config-win32_h_docs.md)

### `thumbv7a`

```
#elif defined(_M_ARM_NT) || defined(__arm__) /* ARMv7-Thumb2 (Windows RT) */
#define OS "thumbv7a-pc-win32"
#elif defined(_M_ARM64) || defined(__aarch...
```

[↑ Back to docs](config-win32_h_docs.md)

### `time`

```

/* Define if you have the <sys/time.h> header file. */
#if defined(__MINGW32__)
```

[↑ Back to docs](config-win32_h_docs.md)

### `time_t`

```
/* mingw-w64 and visual studio >= 2005 (MSVCR80)
   all default to 64-bit time_t unless _USE_32BIT_TIME_T is defined */
#if (defined(_MSC_VER) && (_MS...
```

[↑ Back to docs](config-win32_h_docs.md)

### `timeval`

```

/* Define if you have struct timeval. */
#define HAVE_STRUCT_TIMEVAL 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `toolset`

```
   /* The minimum build target for VS2012 is Vista unless Update 1 is installed
      and the v110_xp toolset is chosen. */
#  if defined(_USING_V110_...
```

[↑ Back to docs](config-win32_h_docs.md)

### `type`

```

/* Define if you have the <sys/types.h> header file. */
#define HAVE_SYS_TYPES_H 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `typedefed`

```

/* Define if in_addr_t is not an available 'typedefed' type. */
#define in_addr_t unsigned long
```

[↑ Back to docs](config-win32_h_docs.md)

### `types`

```

/* Define if you have the <sys/types.h> header file. */
#define HAVE_SYS_TYPES_H 1
```

[↑ Back to docs](config-win32_h_docs.md)


## U

### `USE_ARES`

```
/*
 * Undefine both USE_ARES and USE_THREADS_WIN32 for synchronous DNS.
 */
```

[↑ Back to docs](config-win32_h_docs.md)

### `USE_MANUAL`

```
/* If you want to build curl with the built-in manual */
#define USE_MANUAL 1

```

[↑ Back to docs](config-win32_h_docs.md)

### `USE_SYNC_DNS`

```
/* Default define to enable threaded asynchronous DNS lookups. */
#if !defined(USE_SYNC_DNS) && !defined(USE_ARES) && \
    !defined(USE_THREADS_WIN32...
```

[↑ Back to docs](config-win32_h_docs.md)

### `USE_THREADS_WIN32`

```
/*
 * Undefine both USE_ARES and USE_THREADS_WIN32 for synchronous DNS.
 */
```

[↑ Back to docs](config-win32_h_docs.md)

### `USE_UNIX_SOCKETS`

```
/* Define to use Unix sockets. */
#define USE_UNIX_SOCKETS

```

[↑ Back to docs](config-win32_h_docs.md)

### `USE_WIN32_CRYPTO`

```
#if !defined(CURL_WINDOWS_APP)
#define USE_WIN32_CRYPTO
#endif
```

[↑ Back to docs](config-win32_h_docs.md)

### `USE_WIN32_LARGE_FILES`

```
#  if (_MSC_VER >= 900) && (_INTEGRAL_MAX_BITS >= 64)
#    define USE_WIN32_LARGE_FILES
#  else
```

[↑ Back to docs](config-win32_h_docs.md)

### `USE_WIN32_LDAP`

```
#if defined(CURL_HAS_NOVELL_LDAPSDK)
#undef USE_WIN32_LDAP
#define HAVE_LDAP_SSL_H 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `USE_WIN32_SMALL_FILES`

```
#  else
#    define USE_WIN32_SMALL_FILES
#  endif
```

[↑ Back to docs](config-win32_h_docs.md)

### `Undefine`

```
/*
 * Undefine both USE_ARES and USE_THREADS_WIN32 for synchronous DNS.
 */
```

[↑ Back to docs](config-win32_h_docs.md)

### `Unix`

```

/* Define to use Unix sockets. */
#define USE_UNIX_SOCKETS
```

[↑ Back to docs](config-win32_h_docs.md)

### `Update`

```

   /* The minimum build target for VS2012 is Vista unless Update 1 is installed
      and the v110_xp toolset is chosen. */
```

[↑ Back to docs](config-win32_h_docs.md)

### `undef`

```
/* Windows should not have HAVE_GMTIME_R defined */
/* #undef HAVE_GMTIME_R */

```

[↑ Back to docs](config-win32_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](config-win32_h_docs.md)

### `unistd`

```

/* Define if you have the <unistd.h> header file. */
#if defined(__MINGW32__)
```

[↑ Back to docs](config-win32_h_docs.md)

### `unknown`

```
#else
#define OS "unknown-pc-win32"
#endif
```

[↑ Back to docs](config-win32_h_docs.md)

### `unless`

```
/* mingw-w64 and visual studio >= 2005 (MSVCR80)
   all default to 64-bit time_t unless _USE_32BIT_TIME_T is defined */
#if (defined(_MSC_VER) && (_MS...
```

[↑ Back to docs](config-win32_h_docs.md)

### `unsigned`

```
/* Define if in_addr_t is not an available 'typedefed' type. */
#define in_addr_t unsigned long

```

[↑ Back to docs](config-win32_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](config-win32_h_docs.md)

### `using`

```
      valid build target for VS2008. Popular belief is that binaries built with
      VS2008 using Windows SDK versions v6.X and Windows 2000 as a bui...
```

[↑ Back to docs](config-win32_h_docs.md)

### `utime`

```

/* Define if you have the <sys/utime.h> header file. */
#define HAVE_SYS_UTIME_H 1
```

[↑ Back to docs](config-win32_h_docs.md)


## V

### `VS2005`

```

/* Define to avoid VS2005 complaining about portable C functions. */
#if defined(_MSC_VER) && (_MSC_VER >= 1400)
```

[↑ Back to docs](config-win32_h_docs.md)

### `VS2008`

```
   /* Officially, Microsoft's Windows SDK versions 6.X does not support Windows
      2000 as a supported build target. VS2008 default installations p...
```

[↑ Back to docs](config-win32_h_docs.md)

### `VS2008_DEF_TARGET`

```
      to be Windows XP. */
#  define VS2008_DEF_TARGET 0x0501

```

[↑ Back to docs](config-win32_h_docs.md)

### `VS2008_MIN_TARGET`

```
      are functional. */
#  define VS2008_MIN_TARGET 0x0500

```

[↑ Back to docs](config-win32_h_docs.md)

### `VS2012`

```

   /* The minimum build target for VS2012 is Vista unless Update 1 is installed
      and the v110_xp toolset is chosen. */
```

[↑ Back to docs](config-win32_h_docs.md)

### `VS2012_DEF_TARGET`

```
#  if defined(_USING_V110_SDK71_)
#    define VS2012_DEF_TARGET 0x0501
#  else
```

[↑ Back to docs](config-win32_h_docs.md)

### `VS2012_MIN_TARGET`

```
#  if defined(_USING_V110_SDK71_)
#    define VS2012_MIN_TARGET 0x0501
#  else
```

[↑ Back to docs](config-win32_h_docs.md)

### `Vista`

```

#if defined(_WIN32_WINNT) && _WIN32_WINNT >= 0x600  /* Vista */
/* Define to 1 if you have a IPv6 capable working inet_ntop function. */
```

[↑ Back to docs](config-win32_h_docs.md)

### `Visual`

```

/* Define some minimum and default build targets for Visual Studio */
#if defined(_MSC_VER)
```

[↑ Back to docs](config-win32_h_docs.md)

### `v110_xp`

```
   /* The minimum build target for VS2012 is Vista unless Update 1 is installed
      and the v110_xp toolset is chosen. */
#  if defined(_USING_V110_...
```

[↑ Back to docs](config-win32_h_docs.md)

### `valid`

```
      an embedded Windows SDK v6.0A along with the claim that Windows 2000 is a
      valid build target for VS2008. Popular belief is that binaries b...
```

[↑ Back to docs](config-win32_h_docs.md)

### `versions`

```
#if defined(_MSC_VER)
   /* Officially, Microsoft's Windows SDK versions 6.X does not support Windows
      2000 as a supported build target. VS2008 d...
```

[↑ Back to docs](config-win32_h_docs.md)

### `visual`

```

/* mingw-w64 and visual studio >= 2005 (MSVCR80)
   all default to 64-bit time_t unless _USE_32BIT_TIME_T is defined */
```

[↑ Back to docs](config-win32_h_docs.md)

### `volatile`

```

/* Define to nothing if compiler does not support 'volatile' qualifier. */
/* #define volatile */
```

[↑ Back to docs](config-win32_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](config-win32_h_docs.md)

### `WINVER`

```
#  endif
#  ifndef WINVER
#    define WINVER VS2008_DEF_TARGET
```

[↑ Back to docs](config-win32_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](config-win32_h_docs.md)

### `Windows`

```
/* ================================================================ */
/*               Hand crafted config file for Windows               */
/* =====...
```

[↑ Back to docs](config-win32_h_docs.md)

### `w64`

```

/* mingw-w64 and visual studio >= 2005 (MSVCR80)
   all default to 64-bit time_t unless _USE_32BIT_TIME_T is defined */
```

[↑ Back to docs](config-win32_h_docs.md)

### `want`

```

/* If you want to build curl with the built-in manual */
#define USE_MANUAL 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `where`

```

/* Number of bits in a file offset, on hosts where this is settable. */
#if defined(USE_WIN32_LARGE_FILES) && defined(__MINGW32__)
```

[↑ Back to docs](config-win32_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](config-win32_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](config-win32_h_docs.md)

### `win32`

```
#if defined(_M_IX86) || defined(__i386__) /* x86 (MSVC or gcc) */
#define OS "i386-pc-win32"
#elif defined(_M_X64) || defined(__x86_64__) /* x86_64 (M...
```

[↑ Back to docs](config-win32_h_docs.md)

### `with`

```

/* Define if you need <malloc.h> header even with <stdlib.h> header file. */
#define NEED_MALLOC_H 1
```

[↑ Back to docs](config-win32_h_docs.md)

### `working`

```

/* Define if you have a working ioctlsocket FIONBIO function. */
#define HAVE_IOCTLSOCKET_FIONBIO 1
```

[↑ Back to docs](config-win32_h_docs.md)


## X

### `x86`

```
#ifndef OS
#if defined(_M_IX86) || defined(__i386__) /* x86 (MSVC or gcc) */
#define OS "i386-pc-win32"
```

[↑ Back to docs](config-win32_h_docs.md)

### `x86_64`

```
#define OS "i386-pc-win32"
#elif defined(_M_X64) || defined(__x86_64__) /* x86_64 (MSVC >=2005 or gcc) */
#define OS "x86_64-pc-win32"
```

[↑ Back to docs](config-win32_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](config-win32_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](config-win32_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
