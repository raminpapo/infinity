# Keywords Index: config-os400.h

**Source:** `third_party/curl/lib/config-os400.h`
**Total Keywords:** 359

---


## A

### `ADDITIONAL`

```
/* ---------------------------------------------------------------- */
/*                       ADDITIONAL DEFINITIONS                     */
/* -----...
```

[↑ Back to docs](config-os400_h_docs.md)

### `AIX`

```

/* Define for large files, on AIX-style hosts. */
#define _LARGE_FILES
```

[↑ Back to docs](config-os400_h_docs.md)

### `ANSI`

```

/* Define if you have the ANSI C header files. */
#define STDC_HEADERS
```

[↑ Back to docs](config-os400_h_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](config-os400_h_docs.md)

### `API`

```

/* Define if you have GSS API. */
#define HAVE_GSSAPI
```

[↑ Back to docs](config-os400_h_docs.md)

### `ASCII`

```

/* OS400 supports a 3-argument ASCII version of gethostbyaddr_r(), but its
 *  prototype is incompatible with the "standard" one (1st argument is not
```

[↑ Back to docs](config-os400_h_docs.md)

### `Allows`

```
/* Define if you have the `strtoll' function. */
#undef HAVE_STRTOLL             /* Allows ASCII compile on V5R1. */

```

[↑ Back to docs](config-os400_h_docs.md)

### `alarm`

```

/* Define to 1 if you have the alarm function. */
#define HAVE_ALARM 1
```

[↑ Back to docs](config-os400_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](config-os400_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](config-os400_h_docs.md)

### `archive`

```

/* Version number of this archive. */
#undef VERSION
```

[↑ Back to docs](config-os400_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](config-os400_h_docs.md)

### `arg`

```

/* OS400 supports a 3-argument ASCII version of gethostbyaddr_r(), but its
 *  prototype is incompatible with the "standard" one (1st argument is not
```

[↑ Back to docs](config-os400_h_docs.md)

### `argument`

```

/* OS400 supports a 3-argument ASCII version of gethostbyaddr_r(), but its
 *  prototype is incompatible with the "standard" one (1st argument is not
```

[↑ Back to docs](config-os400_h_docs.md)

### `arpa`

```

/* Define if you have the <arpa/inet.h> header file. */
#define HAVE_ARPA_INET_H
```

[↑ Back to docs](config-os400_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](config-os400_h_docs.md)


## B

### `BEFORE`

```

/* The following must be defined BEFORE system header files inclusion. */

```

[↑ Back to docs](config-os400_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](config-os400_h_docs.md)

### `because`

```
/* Define if you have the ldap_url_parse procedure. */
/* #define HAVE_LDAP_URL_PARSE */    /* Disabled because of an IBM bug. */

```

[↑ Back to docs](config-os400_h_docs.md)

### `bits`

```

/* Number of bits in a file offset, on hosts where this is settable. */
#undef _FILE_OFFSET_BITS
```

[↑ Back to docs](config-os400_h_docs.md)

### `bug`

```
/* Define if you have the ldap_url_parse procedure. */
/* #define HAVE_LDAP_URL_PARSE */    /* Disabled because of an IBM bug. */

```

[↑ Back to docs](config-os400_h_docs.md)

### `bundle`

```

/* Use the system keyring as the default CA bundle. */
#define CURL_CA_BUNDLE  "/QIBM/UserData/ICSS/Cert/Server/DEFAULT.KDB"
```

[↑ Back to docs](config-os400_h_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](config-os400_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](config-os400_h_docs.md)

### `CURL_CA_BUNDLE`

```
/* Use the system keyring as the default CA bundle. */
#define CURL_CA_BUNDLE  "/QIBM/UserData/ICSS/Cert/Server/DEFAULT.KDB"

```

[↑ Back to docs](config-os400_h_docs.md)

### `CURL_DISABLE_LDAP`

```
/* To disable LDAP */
#undef CURL_DISABLE_LDAP

```

[↑ Back to docs](config-os400_h_docs.md)

### `CURL_EXTERN_SYMBOL`

```
/* Definition to make a library symbol externally visible. */
#define CURL_EXTERN_SYMBOL

```

[↑ Back to docs](config-os400_h_docs.md)

### `Cert`

```
/* Use the system keyring as the default CA bundle. */
#define CURL_CA_BUNDLE  "/QIBM/UserData/ICSS/Cert/Server/DEFAULT.KDB"

```

[↑ Back to docs](config-os400_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](config-os400_h_docs.md)

### `can`

```
 *  const). However, getaddrinfo() is supported (ASCII version defined as
 *  a local wrapper in setup-os400.h) in a threadsafe way: we can then
 *  c...
```

[↑ Back to docs](config-os400_h_docs.md)

### `char`

```
/* Define to the type of arg 2 for recv. */
#define RECV_TYPE_ARG2 char *

```

[↑ Back to docs](config-os400_h_docs.md)

### `closesocket`

```

/* Define if you have the `closesocket' function. */
#undef HAVE_CLOSESOCKET
```

[↑ Back to docs](config-os400_h_docs.md)

### `compile`

```
/* Define if you have the `strtoll' function. */
#undef HAVE_STRTOLL             /* Allows ASCII compile on V5R1. */

```

[↑ Back to docs](config-os400_h_docs.md)

### `compiler`

```

/* Define if the compiler supports the 'long long' data type. */
#define HAVE_LONGLONG
```

[↑ Back to docs](config-os400_h_docs.md)

### `computed`

```

/* The size of `int', as computed by sizeof. */
#define SIZEOF_INT              4
```

[↑ Back to docs](config-os400_h_docs.md)

### `config`

```
/* ================================================================ */
/*                Hand crafted config file for OS/400               */
/* =====...
```

[↑ Back to docs](config-os400_h_docs.md)

### `configure`

```
 *  a local wrapper in setup-os400.h) in a threadsafe way: we can then
 *  configure getaddrinfo() as such and get rid of gethostbyname_r() without
 *...
```

[↑ Back to docs](config-os400_h_docs.md)

### `conform`

```

/* Define to empty if `const' does not conform to ANSI C. */
#undef const
```

[↑ Back to docs](config-os400_h_docs.md)

### `const`

```
 *  prototype is incompatible with the "standard" one (1st argument is not
 *  const). However, getaddrinfo() is supported (ASCII version defined as
 ...
```

[↑ Back to docs](config-os400_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](config-os400_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](config-os400_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](config-os400_h_docs.md)

### `cpu`

```

/* Define cpu-machine-OS */
#ifndef OS
```

[↑ Back to docs](config-os400_h_docs.md)

### `crafted`

```
/* ================================================================ */
/*                Hand crafted config file for OS/400               */
/* =====...
```

[↑ Back to docs](config-os400_h_docs.md)

### `crypto`

```

/* Define to use the OS/400 crypto library. */
#define USE_OS400CRYPTO
```

[↑ Back to docs](config-os400_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](config-os400_h_docs.md)

### `curl_off_t`

```

/* The size of `curl_off_t', as computed by sizeof. */
#define SIZEOF_CURL_OFF_T       8
```

[↑ Back to docs](config-os400_h_docs.md)


## D

### `DEFAULT`

```
/* Use the system keyring as the default CA bundle. */
#define CURL_CA_BUNDLE  "/QIBM/UserData/ICSS/Cert/Server/DEFAULT.KDB"

```

[↑ Back to docs](config-os400_h_docs.md)

### `DEFINITIONS`

```
/* ---------------------------------------------------------------- */
/*                       ADDITIONAL DEFINITIONS                     */
/* -----...
```

[↑ Back to docs](config-os400_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](config-os400_h_docs.md)

### `Define`

```

/* Define cpu-machine-OS */
#ifndef OS
```

[↑ Back to docs](config-os400_h_docs.md)

### `Definition`

```

/* Definition to make a library symbol externally visible. */
#define CURL_EXTERN_SYMBOL
```

[↑ Back to docs](config-os400_h_docs.md)

### `Disabled`

```
/* Define if you have the ldap_url_parse procedure. */
/* #define HAVE_LDAP_URL_PARSE */    /* Disabled because of an IBM bug. */

```

[↑ Back to docs](config-os400_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](config-os400_h_docs.md)

### `data`

```

/* Define this as a suitable file to read random data from */
#undef RANDOM_FILE
```

[↑ Back to docs](config-os400_h_docs.md)

### `default`

```

/* Use the system keyring as the default CA bundle. */
#define CURL_CA_BUNDLE  "/QIBM/UserData/ICSS/Cert/Server/DEFAULT.KDB"
```

[↑ Back to docs](config-os400_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_CONFIG_OS400_H
#define HEADER_CURL_CONFIG_OS400_H
/***************************************************************************
```

[↑ Back to docs](config-os400_h_docs.md)

### `defined`

```
 *  prototype is incompatible with the "standard" one (1st argument is not
 *  const). However, getaddrinfo() is supported (ASCII version defined as
 ...
```

[↑ Back to docs](config-os400_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](config-os400_h_docs.md)

### `disable`

```

/* To disable LDAP */
#undef CURL_DISABLE_LDAP
```

[↑ Back to docs](config-os400_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](config-os400_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](config-os400_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](config-os400_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](config-os400_h_docs.md)

### `does`

```

/* Define to empty if `const' does not conform to ANSI C. */
#undef const
```

[↑ Back to docs](config-os400_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](config-os400_h_docs.md)

### `empty`

```

/* Define to empty if `const' does not conform to ANSI C. */
#undef const
```

[↑ Back to docs](config-os400_h_docs.md)

### `enable`

```

/* Define if you want to enable IPv6 support */
#define USE_IPV6
```

[↑ Back to docs](config-os400_h_docs.md)

### `endif`

```
#define OS "OS/400"
#endif

```

[↑ Back to docs](config-os400_h_docs.md)

### `enum`

```

#pragma enum(int)

```

[↑ Back to docs](config-os400_h_docs.md)

### `even`

```

/* Define if you need the malloc.h header file even with stdlib.h  */
/* #define NEED_MALLOC_H 1 */
```

[↑ Back to docs](config-os400_h_docs.md)

### `experimental`

```

/* Define to enable HTTP3 support (experimental, requires NGTCP2, QUICHE or
   MSH3) */
```

[↑ Back to docs](config-os400_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](config-os400_h_docs.md)

### `externally`

```

/* Definition to make a library symbol externally visible. */
#define CURL_EXTERN_SYMBOL
```

[↑ Back to docs](config-os400_h_docs.md)


## F

### `FIONBIO`

```

/* Define if you have a working ioctl FIONBIO function. */
#define HAVE_IOCTL_FIONBIO
```

[↑ Back to docs](config-os400_h_docs.md)

### `fcntl`

```

/* Define if you have the <fcntl.h> header file. */
#define HAVE_FCNTL_H
```

[↑ Back to docs](config-os400_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](config-os400_h_docs.md)

### `files`

```

/* Define if you have the ANSI C header files. */
#define STDC_HEADERS
```

[↑ Back to docs](config-os400_h_docs.md)

### `following`

```

/* The following define is needed on OS400 to enable strcmpi(), stricmp() and
   strdup(). */
```

[↑ Back to docs](config-os400_h_docs.md)

### `for`

```
/* ================================================================ */
/*                Hand crafted config file for OS/400               */
/* =====...
```

[↑ Back to docs](config-os400_h_docs.md)

### `fputc`

```
#define __ptr128                       /* No teraspace. */
#define qadrt_use_fputc_inline         /* Generate fputc() wrapper inline. */
#define qadrt...
```

[↑ Back to docs](config-os400_h_docs.md)

### `fread`

```
#define qadrt_use_fputc_inline         /* Generate fputc() wrapper inline. */
#define qadrt_use_fread_inline         /* Generate fread() wrapper inlin...
```

[↑ Back to docs](config-os400_h_docs.md)

### `from`

```

/* Define this as a suitable file to read random data from */
#undef RANDOM_FILE
```

[↑ Back to docs](config-os400_h_docs.md)

### `function`

```

/* Define if you need the _REENTRANT define for some functions */
#undef NEED_REENTRANT
```

[↑ Back to docs](config-os400_h_docs.md)

### `functions`

```

/* Define if you need the _REENTRANT define for some functions */
#undef NEED_REENTRANT
```

[↑ Back to docs](config-os400_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](config-os400_h_docs.md)

### `fwrite`

```
#define qadrt_use_fread_inline         /* Generate fread() wrapper inline. */
#define qadrt_use_fwrite_inline        /* Generate fwrite() wrapper inli...
```

[↑ Back to docs](config-os400_h_docs.md)


## G

### `GNU`

```

/* Define if you have the GNU gssapi libraries */
#undef HAVE_GSSGNU
```

[↑ Back to docs](config-os400_h_docs.md)

### `GSS`

```

/* Define if you have GSS API. */
#define HAVE_GSSAPI
```

[↑ Back to docs](config-os400_h_docs.md)

### `Generate`

```
#define __ptr128                       /* No teraspace. */
#define qadrt_use_fputc_inline         /* Generate fputc() wrapper inline. */
#define qadrt...
```

[↑ Back to docs](config-os400_h_docs.md)

### `get`

```

/* OS400 supports a 3-argument ASCII version of gethostbyaddr_r(), but its
 *  prototype is incompatible with the "standard" one (1st argument is not
```

[↑ Back to docs](config-os400_h_docs.md)

### `getaddrinfo`

```
 *  prototype is incompatible with the "standard" one (1st argument is not
 *  const). However, getaddrinfo() is supported (ASCII version defined as
 ...
```

[↑ Back to docs](config-os400_h_docs.md)

### `geteuid`

```

/* Define if you have the `geteuid' function. */
#define HAVE_GETEUID
```

[↑ Back to docs](config-os400_h_docs.md)

### `gethostbyaddr_r`

```

/* OS400 supports a 3-argument ASCII version of gethostbyaddr_r(), but its
 *  prototype is incompatible with the "standard" one (1st argument is not
```

[↑ Back to docs](config-os400_h_docs.md)

### `gethostbyname_r`

```
 *  a local wrapper in setup-os400.h) in a threadsafe way: we can then
 *  configure getaddrinfo() as such and get rid of gethostbyname_r() without
 *...
```

[↑ Back to docs](config-os400_h_docs.md)

### `gethostname`

```

/* Define if you have the `gethostname' function. */
#define HAVE_GETHOSTNAME
```

[↑ Back to docs](config-os400_h_docs.md)

### `getpass_r`

```

/* Define if you have the `getpass_r' function. */
#undef HAVE_GETPASS_R
```

[↑ Back to docs](config-os400_h_docs.md)

### `getpeername`

```

/* Define to 1 if you have the getpeername function. */
#define HAVE_GETPEERNAME 1
```

[↑ Back to docs](config-os400_h_docs.md)

### `getpwuid`

```

/* Define if you have the `getpwuid' function. */
#define HAVE_GETPWUID
```

[↑ Back to docs](config-os400_h_docs.md)

### `getsockname`

```

/* Define to 1 if you have the getsockname function. */
#define HAVE_GETSOCKNAME 1
```

[↑ Back to docs](config-os400_h_docs.md)

### `gettimeofday`

```

/* Define if you have the `gettimeofday' function. */
#define HAVE_GETTIMEOFDAY
```

[↑ Back to docs](config-os400_h_docs.md)

### `gssapi`

```

/* Define if you have the GNU gssapi libraries */
#undef HAVE_GSSGNU
```

[↑ Back to docs](config-os400_h_docs.md)


## H

### `HAVE_ALARM`

```
/* Define to 1 if you have the alarm function. */
#define HAVE_ALARM 1

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_ARPA_INET_H`

```
/* Define if you have the <arpa/inet.h> header file. */
#define HAVE_ARPA_INET_H

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_CLOSESOCKET`

```
/* Define if you have the `closesocket' function. */
#undef HAVE_CLOSESOCKET

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_FCNTL_H`

```
/* Define if you have the <fcntl.h> header file. */
#define HAVE_FCNTL_H

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_GETADDRINFO`

```
#undef HAVE_GETHOSTBYNAME_R_6
#define HAVE_GETADDRINFO
#define HAVE_GETADDRINFO_THREADSAFE
```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_GETADDRINFO_THREADSAFE`

```
#define HAVE_GETADDRINFO
#define HAVE_GETADDRINFO_THREADSAFE

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_GETEUID`

```
/* Define if you have the `geteuid' function. */
#define HAVE_GETEUID

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_GETHOSTBYNAME_R`

```
 *  loss of threadsafeness. */
#undef HAVE_GETHOSTBYNAME_R
#undef HAVE_GETHOSTBYNAME_R_3
```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_GETHOSTBYNAME_R_3`

```
#undef HAVE_GETHOSTBYNAME_R
#undef HAVE_GETHOSTBYNAME_R_3
#undef HAVE_GETHOSTBYNAME_R_5
```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_GETHOSTBYNAME_R_5`

```
#undef HAVE_GETHOSTBYNAME_R_3
#undef HAVE_GETHOSTBYNAME_R_5
#undef HAVE_GETHOSTBYNAME_R_6
```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_GETHOSTBYNAME_R_6`

```
#undef HAVE_GETHOSTBYNAME_R_5
#undef HAVE_GETHOSTBYNAME_R_6
#define HAVE_GETADDRINFO
```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_GETHOSTNAME`

```
/* Define if you have the `gethostname' function. */
#define HAVE_GETHOSTNAME

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_GETPASS_R`

```
/* Define if you have the `getpass_r' function. */
#undef HAVE_GETPASS_R

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_GETPEERNAME`

```
/* Define to 1 if you have the getpeername function. */
#define HAVE_GETPEERNAME 1

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_GETPWUID`

```
/* Define if you have the `getpwuid' function. */
#define HAVE_GETPWUID

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_GETSOCKNAME`

```
/* Define to 1 if you have the getsockname function. */
#define HAVE_GETSOCKNAME 1

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_GETTIMEOFDAY`

```
/* Define if you have the `gettimeofday' function. */
#define HAVE_GETTIMEOFDAY

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_GSSAPI`

```
/* Define if you have GSS API. */
#define HAVE_GSSAPI

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_GSSGNU`

```
/* Define if you have the GNU gssapi libraries */
#undef HAVE_GSSGNU

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_IOCTL_FIONBIO`

```
/* Define if you have a working ioctl FIONBIO function. */
#define HAVE_IOCTL_FIONBIO

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_IOCTL_SIOCGIFADDR`

```
/* Define if you have a working ioctl SIOCGIFADDR function. */
#define HAVE_IOCTL_SIOCGIFADDR

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_IO_H`

```
/* Define if you have the <io.h> header file. */
#undef HAVE_IO_H

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_LDAP_URL_PARSE`

```
/* Define if you have the ldap_url_parse procedure. */
/* #define HAVE_LDAP_URL_PARSE */    /* Disabled because of an IBM bug. */

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_LONGLONG`

```
/* Define if the compiler supports the 'long long' data type. */
#define HAVE_LONGLONG

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_NETDB_H`

```
/* Define if you have the <netdb.h> header file. */
#define HAVE_NETDB_H

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_NETINET_IN_H`

```
/* Define if you have the <netinet/in.h> header file. */
#define HAVE_NETINET_IN_H

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_NET_IF_H`

```
/* Define if you have the <net/if.h> header file. */
#define HAVE_NET_IF_H

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_PWD_H`

```
/* Define if you have the <pwd.h> header file. */
#define HAVE_PWD_H

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_RECV`

```
/* Define if you have the recv function. */
#define HAVE_RECV

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_SELECT`

```
/* Define if you have the `select' function. */
#define HAVE_SELECT

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_SEND`

```
/* Define if you have the send function. */
#define HAVE_SEND

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_SIGACTION`

```
/* Define if you have the `sigaction' function. */
#define HAVE_SIGACTION

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_SIGNAL`

```
/* Define if you have the `signal' function. */
#undef HAVE_SIGNAL

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_SOCKADDR_IN6_SIN6_SCOPE_ID`

```
/* Define if struct sockaddr_in6 has the sin6_scope_id member */
#define HAVE_SOCKADDR_IN6_SIN6_SCOPE_ID 1

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_SOCKET`

```
/* Define if you have the `socket' function. */
#define HAVE_SOCKET

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_STRCASECMP`

```
/* Define if you have the `strcasecmp' function. */
#undef HAVE_STRCASECMP

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_STRCMPI`

```
/* Define if you have the `strcmpi' function. */
#define HAVE_STRCMPI

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_STRDUP`

```
/* Define if you have the `strdup' function. */
#define HAVE_STRDUP

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_STRICMP`

```
/* Define if you have the `stricmp' function. */
#define HAVE_STRICMP

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_STRINGS_H`

```
/* Define if you have the <strings.h> header file. */
#define HAVE_STRINGS_H

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_STROPTS_H`

```
/* Define if you have the <stropts.h> header file. */
#undef HAVE_STROPTS_H

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_STRTOK_R`

```
/* Define if you have the `strtok_r' function. */
#define HAVE_STRTOK_R

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_STRTOLL`

```
/* Define if you have the `strtoll' function. */
#undef HAVE_STRTOLL             /* Allows ASCII compile on V5R1. */

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_STRUCT_SOCKADDR_STORAGE`

```
/* Define this if you have struct sockaddr_storage */
#define HAVE_STRUCT_SOCKADDR_STORAGE

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_STRUCT_TIMEVAL`

```
/* Define if you have the `timeval' struct. */
#define HAVE_STRUCT_TIMEVAL

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_SYS_IOCTL_H`

```
/* Define if you have the <sys/ioctl.h> header file. */
#define HAVE_SYS_IOCTL_H

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_SYS_PARAM_H`

```
/* Define if you have the <sys/param.h> header file. */
#define HAVE_SYS_PARAM_H

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_SYS_SELECT_H`

```
/* Define if you have the <sys/select.h> header file. */
#undef HAVE_SYS_SELECT_H

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_SYS_SOCKET_H`

```
/* Define if you have the <sys/socket.h> header file. */
#define HAVE_SYS_SOCKET_H

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_SYS_SOCKIO_H`

```
/* Define if you have the <sys/sockio.h> header file. */
#undef HAVE_SYS_SOCKIO_H

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_SYS_STAT_H`

```
/* Define if you have the <sys/stat.h> header file. */
#define HAVE_SYS_STAT_H

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_SYS_TIME_H`

```
/* Define if you have the <sys/time.h> header file. */
#define HAVE_SYS_TIME_H

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_SYS_TYPES_H`

```
/* Define if you have the <sys/types.h> header file. */
#define HAVE_SYS_TYPES_H

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_SYS_UN_H`

```
/* Define if you have the <sys/un.h> header file. */
#define HAVE_SYS_UN_H

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_TERMIOS_H`

```
/* Define if you have the <termios.h> header file. */
#undef HAVE_TERMIOS_H

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_TERMIO_H`

```
/* Define if you have the <termio.h> header file. */
#undef HAVE_TERMIO_H

```

[↑ Back to docs](config-os400_h_docs.md)

### `HAVE_UNISTD_H`

```
/* Define if you have the <unistd.h> header file. */
#define HAVE_UNISTD_H

```

[↑ Back to docs](config-os400_h_docs.md)

### `HEADER_CURL_CONFIG_OS400_H`

```
#ifndef HEADER_CURL_CONFIG_OS400_H
#define HEADER_CURL_CONFIG_OS400_H
```

[↑ Back to docs](config-os400_h_docs.md)

### `HTTP3`

```

/* Define to enable HTTP3 support (experimental, requires NGTCP2, QUICHE or
   MSH3) */
```

[↑ Back to docs](config-os400_h_docs.md)

### `Hand`

```
/* ================================================================ */
/*                Hand crafted config file for OS/400               */
/* =====...
```

[↑ Back to docs](config-os400_h_docs.md)

### `However`

```
 *  prototype is incompatible with the "standard" one (1st argument is not
 *  const). However, getaddrinfo() is supported (ASCII version defined as
 ...
```

[↑ Back to docs](config-os400_h_docs.md)

### `has`

```

/* Define if struct sockaddr_in6 has the sin6_scope_id member */
#define HAVE_SOCKADDR_IN6_SIN6_SCOPE_ID 1
```

[↑ Back to docs](config-os400_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](config-os400_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](config-os400_h_docs.md)

### `header`

```

/* Define if you have the <arpa/inet.h> header file. */
#define HAVE_ARPA_INET_H
```

[↑ Back to docs](config-os400_h_docs.md)

### `hosts`

```

/* Number of bits in a file offset, on hosts where this is settable. */
#undef _FILE_OFFSET_BITS
```

[↑ Back to docs](config-os400_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](config-os400_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](config-os400_h_docs.md)


## I

### `IBM`

```
/* Define if you have the ldap_url_parse procedure. */
/* #define HAVE_LDAP_URL_PARSE */    /* Disabled because of an IBM bug. */

```

[↑ Back to docs](config-os400_h_docs.md)

### `ICSS`

```
/* Use the system keyring as the default CA bundle. */
#define CURL_CA_BUNDLE  "/QIBM/UserData/ICSS/Cert/Server/DEFAULT.KDB"

```

[↑ Back to docs](config-os400_h_docs.md)

### `IPv6`

```

/* Define if you want to enable IPv6 support */
#define USE_IPV6
```

[↑ Back to docs](config-os400_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](config-os400_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_CONFIG_OS400_H
#define HEADER_CURL_CONFIG_OS400_H
```

[↑ Back to docs](config-os400_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](config-os400_h_docs.md)

### `in_addr_t`

```

/* type to use in place of in_addr_t if not defined */
#define in_addr_t       unsigned long
```

[↑ Back to docs](config-os400_h_docs.md)

### `inclusion`

```

/* The following must be defined BEFORE system header files inclusion. */

```

[↑ Back to docs](config-os400_h_docs.md)

### `incompatible`

```
/* OS400 supports a 3-argument ASCII version of gethostbyaddr_r(), but its
 *  prototype is incompatible with the "standard" one (1st argument is not
...
```

[↑ Back to docs](config-os400_h_docs.md)

### `inet`

```

/* Define if you have the <arpa/inet.h> header file. */
#define HAVE_ARPA_INET_H
```

[↑ Back to docs](config-os400_h_docs.md)

### `inline`

```
#define __ptr128                       /* No teraspace. */
#define qadrt_use_fputc_inline         /* Generate fputc() wrapper inline. */
#define qadrt...
```

[↑ Back to docs](config-os400_h_docs.md)

### `int`

```

#pragma enum(int)

```

[↑ Back to docs](config-os400_h_docs.md)

### `ioctl`

```

/* Define if you have the <sys/ioctl.h> header file. */
#define HAVE_SYS_IOCTL_H
```

[↑ Back to docs](config-os400_h_docs.md)

### `its`

```

/* OS400 supports a 3-argument ASCII version of gethostbyaddr_r(), but its
 *  prototype is incompatible with the "standard" one (1st argument is not
```

[↑ Back to docs](config-os400_h_docs.md)


## K

### `KDB`

```
/* Use the system keyring as the default CA bundle. */
#define CURL_CA_BUNDLE  "/QIBM/UserData/ICSS/Cert/Server/DEFAULT.KDB"

```

[↑ Back to docs](config-os400_h_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](config-os400_h_docs.md)

### `keyring`

```

/* Use the system keyring as the default CA bundle. */
#define CURL_CA_BUNDLE  "/QIBM/UserData/ICSS/Cert/Server/DEFAULT.KDB"
```

[↑ Back to docs](config-os400_h_docs.md)


## L

### `LDAP`

```

/* To disable LDAP */
#undef CURL_DISABLE_LDAP
```

[↑ Back to docs](config-os400_h_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](config-os400_h_docs.md)

### `large`

```

/* Define for large files, on AIX-style hosts. */
#define _LARGE_FILES
```

[↑ Back to docs](config-os400_h_docs.md)

### `ldap_url_parse`

```

/* Define if you have the ldap_url_parse procedure. */
/* #define HAVE_LDAP_URL_PARSE */    /* Disabled because of an IBM bug. */
```

[↑ Back to docs](config-os400_h_docs.md)

### `libraries`

```

/* Define if you have the GNU gssapi libraries */
#undef HAVE_GSSGNU
```

[↑ Back to docs](config-os400_h_docs.md)

### `library`

```

/* Definition to make a library symbol externally visible. */
#define CURL_EXTERN_SYMBOL
```

[↑ Back to docs](config-os400_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](config-os400_h_docs.md)

### `local`

```
 *  const). However, getaddrinfo() is supported (ASCII version defined as
 *  a local wrapper in setup-os400.h) in a threadsafe way: we can then
 *  c...
```

[↑ Back to docs](config-os400_h_docs.md)

### `long`

```

/* Define if the compiler supports the 'long long' data type. */
#define HAVE_LONGLONG
```

[↑ Back to docs](config-os400_h_docs.md)

### `loss`

```
 *  configure getaddrinfo() as such and get rid of gethostbyname_r() without
 *  loss of threadsafeness. */
#undef HAVE_GETHOSTBYNAME_R
```

[↑ Back to docs](config-os400_h_docs.md)


## M

### `MSH3`

```
/* Define to enable HTTP3 support (experimental, requires NGTCP2, QUICHE or
   MSH3) */
#undef USE_HTTP3
```

[↑ Back to docs](config-os400_h_docs.md)

### `machine`

```

/* Define cpu-machine-OS */
#ifndef OS
```

[↑ Back to docs](config-os400_h_docs.md)

### `make`

```

/* Definition to make a library symbol externally visible. */
#define CURL_EXTERN_SYMBOL
```

[↑ Back to docs](config-os400_h_docs.md)

### `malloc`

```

/* Define if you need the malloc.h header file even with stdlib.h  */
/* #define NEED_MALLOC_H 1 */
```

[↑ Back to docs](config-os400_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](config-os400_h_docs.md)

### `member`

```

/* Define if struct sockaddr_in6 has the sin6_scope_id member */
#define HAVE_SOCKADDR_IN6_SIN6_SCOPE_ID 1
```

[↑ Back to docs](config-os400_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](config-os400_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](config-os400_h_docs.md)

### `must`

```

/* The following must be defined BEFORE system header files inclusion. */

```

[↑ Back to docs](config-os400_h_docs.md)


## N

### `NEED_MALLOC_H`

```
/* Define if you need the malloc.h header file even with stdlib.h  */
/* #define NEED_MALLOC_H 1 */

```

[↑ Back to docs](config-os400_h_docs.md)

### `NEED_REENTRANT`

```
/* Define if you need the _REENTRANT define for some functions */
#undef NEED_REENTRANT

```

[↑ Back to docs](config-os400_h_docs.md)

### `NGTCP2`

```

/* Define to enable HTTP3 support (experimental, requires NGTCP2, QUICHE or
   MSH3) */
```

[↑ Back to docs](config-os400_h_docs.md)

### `Name`

```

/* Name of package */
#undef PACKAGE
```

[↑ Back to docs](config-os400_h_docs.md)

### `Number`

```

/* Number of bits in a file offset, on hosts where this is settable. */
#undef _FILE_OFFSET_BITS
```

[↑ Back to docs](config-os400_h_docs.md)

### `need`

```

/* Define if you need the _REENTRANT define for some functions */
#undef NEED_REENTRANT
```

[↑ Back to docs](config-os400_h_docs.md)

### `needed`

```

/* The following define is needed on OS400 to enable strcmpi(), stricmp() and
   strdup(). */
```

[↑ Back to docs](config-os400_h_docs.md)

### `net`

```

/* Define if you have the <arpa/inet.h> header file. */
#define HAVE_ARPA_INET_H
```

[↑ Back to docs](config-os400_h_docs.md)

### `netdb`

```

/* Define if you have the <netdb.h> header file. */
#define HAVE_NETDB_H
```

[↑ Back to docs](config-os400_h_docs.md)

### `netinet`

```

/* Define if you have the <netinet/in.h> header file. */
#define HAVE_NETINET_IN_H
```

[↑ Back to docs](config-os400_h_docs.md)

### `not`

```
/* OS400 supports a 3-argument ASCII version of gethostbyaddr_r(), but its
 *  prototype is incompatible with the "standard" one (1st argument is not
...
```

[↑ Back to docs](config-os400_h_docs.md)

### `number`

```

/* Version number of this archive. */
#undef VERSION
```

[↑ Back to docs](config-os400_h_docs.md)


## O

### `OS400`

```
#ifndef HEADER_CURL_CONFIG_OS400_H
#define HEADER_CURL_CONFIG_OS400_H
```

[↑ Back to docs](config-os400_h_docs.md)

### `offset`

```

/* Number of bits in a file offset, on hosts where this is settable. */
#undef _FILE_OFFSET_BITS
```

[↑ Back to docs](config-os400_h_docs.md)

### `one`

```
/* OS400 supports a 3-argument ASCII version of gethostbyaddr_r(), but its
 *  prototype is incompatible with the "standard" one (1st argument is not
...
```

[↑ Back to docs](config-os400_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](config-os400_h_docs.md)

### `os400`

```
 *  const). However, getaddrinfo() is supported (ASCII version defined as
 *  a local wrapper in setup-os400.h) in a threadsafe way: we can then
 *  c...
```

[↑ Back to docs](config-os400_h_docs.md)


## P

### `PACKAGE`

```

#undef PACKAGE

```

[↑ Back to docs](config-os400_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](config-os400_h_docs.md)

### `package`

```

/* Name of package */
#undef PACKAGE
```

[↑ Back to docs](config-os400_h_docs.md)

### `param`

```

/* Define if you have the <sys/param.h> header file. */
#define HAVE_SYS_PARAM_H
```

[↑ Back to docs](config-os400_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](config-os400_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](config-os400_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](config-os400_h_docs.md)

### `place`

```

/* type to use in place of in_addr_t if not defined */
#define in_addr_t       unsigned long
```

[↑ Back to docs](config-os400_h_docs.md)

### `pragma`

```

#pragma enum(int)

```

[↑ Back to docs](config-os400_h_docs.md)

### `procedure`

```

/* Define if you have the ldap_url_parse procedure. */
/* #define HAVE_LDAP_URL_PARSE */    /* Disabled because of an IBM bug. */
```

[↑ Back to docs](config-os400_h_docs.md)

### `prototype`

```
/* OS400 supports a 3-argument ASCII version of gethostbyaddr_r(), but its
 *  prototype is incompatible with the "standard" one (1st argument is not
...
```

[↑ Back to docs](config-os400_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](config-os400_h_docs.md)

### `pwd`

```

/* Define if you have the <pwd.h> header file. */
#define HAVE_PWD_H
```

[↑ Back to docs](config-os400_h_docs.md)


## Q

### `QIBM`

```
/* Use the system keyring as the default CA bundle. */
#define CURL_CA_BUNDLE  "/QIBM/UserData/ICSS/Cert/Server/DEFAULT.KDB"

```

[↑ Back to docs](config-os400_h_docs.md)

### `QUICHE`

```

/* Define to enable HTTP3 support (experimental, requires NGTCP2, QUICHE or
   MSH3) */
```

[↑ Back to docs](config-os400_h_docs.md)

### `qadrt_use_fputc_inline`

```
#define __ptr128                       /* No teraspace. */
#define qadrt_use_fputc_inline         /* Generate fputc() wrapper inline. */
#define qadrt...
```

[↑ Back to docs](config-os400_h_docs.md)

### `qadrt_use_fread_inline`

```
#define qadrt_use_fputc_inline         /* Generate fputc() wrapper inline. */
#define qadrt_use_fread_inline         /* Generate fread() wrapper inlin...
```

[↑ Back to docs](config-os400_h_docs.md)

### `qadrt_use_fwrite_inline`

```
#define qadrt_use_fread_inline         /* Generate fread() wrapper inline. */
#define qadrt_use_fwrite_inline        /* Generate fwrite() wrapper inli...
```

[↑ Back to docs](config-os400_h_docs.md)

### `qualifier`

```

/* Define to the type qualifier of arg 2 for send. */
#define SEND_QUAL_ARG2
```

[↑ Back to docs](config-os400_h_docs.md)


## R

### `RANDOM_FILE`

```
/* Define this as a suitable file to read random data from */
#undef RANDOM_FILE

```

[↑ Back to docs](config-os400_h_docs.md)

### `RECV_TYPE_ARG1`

```
/* Define to the type of arg 1 for recv. */
#define RECV_TYPE_ARG1 int

```

[↑ Back to docs](config-os400_h_docs.md)

### `RECV_TYPE_ARG2`

```
/* Define to the type of arg 2 for recv. */
#define RECV_TYPE_ARG2 char *

```

[↑ Back to docs](config-os400_h_docs.md)

### `RECV_TYPE_ARG3`

```
/* Define to the type of arg 3 for recv. */
#define RECV_TYPE_ARG3 int

```

[↑ Back to docs](config-os400_h_docs.md)

### `RECV_TYPE_ARG4`

```
/* Define to the type of arg 4 for recv. */
#define RECV_TYPE_ARG4 int

```

[↑ Back to docs](config-os400_h_docs.md)

### `RECV_TYPE_RETV`

```
/* Define to the function return type for recv. */
#define RECV_TYPE_RETV int

```

[↑ Back to docs](config-os400_h_docs.md)

### `random`

```

/* Define this as a suitable file to read random data from */
#undef RANDOM_FILE
```

[↑ Back to docs](config-os400_h_docs.md)

### `read`

```
 *  const). However, getaddrinfo() is supported (ASCII version defined as
 *  a local wrapper in setup-os400.h) in a threadsafe way: we can then
 *  c...
```

[↑ Back to docs](config-os400_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](config-os400_h_docs.md)

### `recv`

```

/* Define if you have the recv function. */
#define HAVE_RECV
```

[↑ Back to docs](config-os400_h_docs.md)

### `requires`

```

/* Define to enable HTTP3 support (experimental, requires NGTCP2, QUICHE or
   MSH3) */
```

[↑ Back to docs](config-os400_h_docs.md)

### `return`

```

/* Define to the function return type for recv. */
#define RECV_TYPE_RETV int
```

[↑ Back to docs](config-os400_h_docs.md)

### `rid`

```
 *  a local wrapper in setup-os400.h) in a threadsafe way: we can then
 *  configure getaddrinfo() as such and get rid of gethostbyname_r() without
 *...
```

[↑ Back to docs](config-os400_h_docs.md)


## S

### `SEND_QUAL_ARG2`

```
/* Define to the type qualifier of arg 2 for send. */
#define SEND_QUAL_ARG2

```

[↑ Back to docs](config-os400_h_docs.md)

### `SEND_TYPE_ARG1`

```
/* Define to the type of arg 1 for send. */
#define SEND_TYPE_ARG1 int

```

[↑ Back to docs](config-os400_h_docs.md)

### `SEND_TYPE_ARG2`

```
/* Define to the type of arg 2 for send. */
#define SEND_TYPE_ARG2 char *

```

[↑ Back to docs](config-os400_h_docs.md)

### `SEND_TYPE_ARG3`

```
/* Define to the type of arg 3 for send. */
#define SEND_TYPE_ARG3 int

```

[↑ Back to docs](config-os400_h_docs.md)

### `SEND_TYPE_ARG4`

```
/* Define to the type of arg 4 for send. */
#define SEND_TYPE_ARG4 int

```

[↑ Back to docs](config-os400_h_docs.md)

### `SEND_TYPE_RETV`

```
/* Define to the function return type for send. */
#define SEND_TYPE_RETV int

```

[↑ Back to docs](config-os400_h_docs.md)

### `SIOCGIFADDR`

```

/* Define if you have a working ioctl SIOCGIFADDR function. */
#define HAVE_IOCTL_SIOCGIFADDR
```

[↑ Back to docs](config-os400_h_docs.md)

### `SIZEOF_CURL_OFF_T`

```
/* The size of `curl_off_t', as computed by sizeof. */
#define SIZEOF_CURL_OFF_T       8

```

[↑ Back to docs](config-os400_h_docs.md)

### `SIZEOF_INT`

```
/* The size of `int', as computed by sizeof. */
#define SIZEOF_INT              4

```

[↑ Back to docs](config-os400_h_docs.md)

### `SIZEOF_LONG`

```
/* The size of a `long long', as computed by sizeof. */
#define SIZEOF_LONG_LONG        8

```

[↑ Back to docs](config-os400_h_docs.md)

### `SIZEOF_LONG_LONG`

```
/* The size of a `long long', as computed by sizeof. */
#define SIZEOF_LONG_LONG        8

```

[↑ Back to docs](config-os400_h_docs.md)

### `SIZEOF_SIZE_T`

```
/* The size of `size_t', as computed by sizeof. */
#define SIZEOF_SIZE_T           4

```

[↑ Back to docs](config-os400_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](config-os400_h_docs.md)

### `STDC_HEADERS`

```
/* Define if you have the ANSI C header files. */
#define STDC_HEADERS

```

[↑ Back to docs](config-os400_h_docs.md)

### `Server`

```
/* Use the system keyring as the default CA bundle. */
#define CURL_CA_BUNDLE  "/QIBM/UserData/ICSS/Cert/Server/DEFAULT.KDB"

```

[↑ Back to docs](config-os400_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](config-os400_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](config-os400_h_docs.md)

### `select`

```

/* Define if you have the `select' function. */
#define HAVE_SELECT
```

[↑ Back to docs](config-os400_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](config-os400_h_docs.md)

### `send`

```

/* Define if you have the send function. */
#define HAVE_SEND
```

[↑ Back to docs](config-os400_h_docs.md)

### `settable`

```

/* Number of bits in a file offset, on hosts where this is settable. */
#undef _FILE_OFFSET_BITS
```

[↑ Back to docs](config-os400_h_docs.md)

### `setup`

```
 *  const). However, getaddrinfo() is supported (ASCII version defined as
 *  a local wrapper in setup-os400.h) in a threadsafe way: we can then
 *  c...
```

[↑ Back to docs](config-os400_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](config-os400_h_docs.md)

### `sigaction`

```

/* Define if you have the `sigaction' function. */
#define HAVE_SIGACTION
```

[↑ Back to docs](config-os400_h_docs.md)

### `signal`

```

/* Define if you have the `signal' function. */
#undef HAVE_SIGNAL
```

[↑ Back to docs](config-os400_h_docs.md)

### `sin6_scope_id`

```

/* Define if struct sockaddr_in6 has the sin6_scope_id member */
#define HAVE_SOCKADDR_IN6_SIN6_SCOPE_ID 1
```

[↑ Back to docs](config-os400_h_docs.md)

### `size`

```

/* Define this to 'int' if ssize_t is not an available typedefed type */
#undef ssize_t
```

[↑ Back to docs](config-os400_h_docs.md)

### `size_t`

```

/* Define this to 'int' if ssize_t is not an available typedefed type */
#undef ssize_t
```

[↑ Back to docs](config-os400_h_docs.md)

### `sizeof`

```

/* The size of `int', as computed by sizeof. */
#define SIZEOF_INT              4
```

[↑ Back to docs](config-os400_h_docs.md)

### `sockaddr_in6`

```

/* Define if struct sockaddr_in6 has the sin6_scope_id member */
#define HAVE_SOCKADDR_IN6_SIN6_SCOPE_ID 1
```

[↑ Back to docs](config-os400_h_docs.md)

### `sockaddr_storage`

```

/* Define this if you have struct sockaddr_storage */
#define HAVE_STRUCT_SOCKADDR_STORAGE
```

[↑ Back to docs](config-os400_h_docs.md)

### `socket`

```

/* Define if you have the `closesocket' function. */
#undef HAVE_CLOSESOCKET
```

[↑ Back to docs](config-os400_h_docs.md)

### `sockets`

```

/* Define to use Unix sockets. */
#define USE_UNIX_SOCKETS
```

[↑ Back to docs](config-os400_h_docs.md)

### `sockio`

```

/* Define if you have the <sys/sockio.h> header file. */
#undef HAVE_SYS_SOCKIO_H
```

[↑ Back to docs](config-os400_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](config-os400_h_docs.md)

### `some`

```

/* Define if you need the _REENTRANT define for some functions */
#undef NEED_REENTRANT
```

[↑ Back to docs](config-os400_h_docs.md)

### `ssize_t`

```

/* Define this to 'int' if ssize_t is not an available typedefed type */
#undef ssize_t
```

[↑ Back to docs](config-os400_h_docs.md)

### `standard`

```
/* OS400 supports a 3-argument ASCII version of gethostbyaddr_r(), but its
 *  prototype is incompatible with the "standard" one (1st argument is not
...
```

[↑ Back to docs](config-os400_h_docs.md)

### `stat`

```

/* Define if you have the <sys/stat.h> header file. */
#define HAVE_SYS_STAT_H
```

[↑ Back to docs](config-os400_h_docs.md)

### `stdlib`

```

/* Define if you need the malloc.h header file even with stdlib.h  */
/* #define NEED_MALLOC_H 1 */
```

[↑ Back to docs](config-os400_h_docs.md)

### `strcasecmp`

```

/* Define if you have the `strcasecmp' function. */
#undef HAVE_STRCASECMP
```

[↑ Back to docs](config-os400_h_docs.md)

### `strcmpi`

```

/* The following define is needed on OS400 to enable strcmpi(), stricmp() and
   strdup(). */
```

[↑ Back to docs](config-os400_h_docs.md)

### `strdup`

```
/* The following define is needed on OS400 to enable strcmpi(), stricmp() and
   strdup(). */
#define __cplusplus__strings__
```

[↑ Back to docs](config-os400_h_docs.md)

### `stricmp`

```

/* The following define is needed on OS400 to enable strcmpi(), stricmp() and
   strdup(). */
```

[↑ Back to docs](config-os400_h_docs.md)

### `strings`

```
   strdup(). */
#define __cplusplus__strings__

```

[↑ Back to docs](config-os400_h_docs.md)

### `stropts`

```

/* Define if you have the <stropts.h> header file. */
#undef HAVE_STROPTS_H
```

[↑ Back to docs](config-os400_h_docs.md)

### `strtok_r`

```

/* Define if you have the `strtok_r' function. */
#define HAVE_STRTOK_R
```

[↑ Back to docs](config-os400_h_docs.md)

### `strtoll`

```

/* Define if you have the `strtoll' function. */
#undef HAVE_STRTOLL             /* Allows ASCII compile on V5R1. */
```

[↑ Back to docs](config-os400_h_docs.md)

### `struct`

```

/* Define if struct sockaddr_in6 has the sin6_scope_id member */
#define HAVE_SOCKADDR_IN6_SIN6_SCOPE_ID 1
```

[↑ Back to docs](config-os400_h_docs.md)

### `style`

```

/* Define for large files, on AIX-style hosts. */
#define _LARGE_FILES
```

[↑ Back to docs](config-os400_h_docs.md)

### `such`

```
 *  a local wrapper in setup-os400.h) in a threadsafe way: we can then
 *  configure getaddrinfo() as such and get rid of gethostbyname_r() without
 *...
```

[↑ Back to docs](config-os400_h_docs.md)

### `suitable`

```

/* Define this as a suitable file to read random data from */
#undef RANDOM_FILE
```

[↑ Back to docs](config-os400_h_docs.md)

### `support`

```

/* OS400 supports a 3-argument ASCII version of gethostbyaddr_r(), but its
 *  prototype is incompatible with the "standard" one (1st argument is not
```

[↑ Back to docs](config-os400_h_docs.md)

### `supported`

```
 *  prototype is incompatible with the "standard" one (1st argument is not
 *  const). However, getaddrinfo() is supported (ASCII version defined as
 ...
```

[↑ Back to docs](config-os400_h_docs.md)

### `supports`

```

/* OS400 supports a 3-argument ASCII version of gethostbyaddr_r(), but its
 *  prototype is incompatible with the "standard" one (1st argument is not
```

[↑ Back to docs](config-os400_h_docs.md)

### `symbol`

```

/* Definition to make a library symbol externally visible. */
#define CURL_EXTERN_SYMBOL
```

[↑ Back to docs](config-os400_h_docs.md)

### `sys`

```

/* Define if you have the <sys/param.h> header file. */
#define HAVE_SYS_PARAM_H
```

[↑ Back to docs](config-os400_h_docs.md)

### `system`

```

/* Use the system keyring as the default CA bundle. */
#define CURL_CA_BUNDLE  "/QIBM/UserData/ICSS/Cert/Server/DEFAULT.KDB"
```

[↑ Back to docs](config-os400_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](config-os400_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](config-os400_h_docs.md)

### `teraspace`

```

#define __ptr128                       /* No teraspace. */
#define qadrt_use_fputc_inline         /* Generate fputc() wrapper inline. */
```

[↑ Back to docs](config-os400_h_docs.md)

### `termio`

```

/* Define if you have the <termios.h> header file. */
#undef HAVE_TERMIOS_H
```

[↑ Back to docs](config-os400_h_docs.md)

### `termios`

```

/* Define if you have the <termios.h> header file. */
#undef HAVE_TERMIOS_H
```

[↑ Back to docs](config-os400_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](config-os400_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](config-os400_h_docs.md)

### `then`

```
 *  const). However, getaddrinfo() is supported (ASCII version defined as
 *  a local wrapper in setup-os400.h) in a threadsafe way: we can then
 *  c...
```

[↑ Back to docs](config-os400_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](config-os400_h_docs.md)

### `threadsafe`

```
 *  const). However, getaddrinfo() is supported (ASCII version defined as
 *  a local wrapper in setup-os400.h) in a threadsafe way: we can then
 *  c...
```

[↑ Back to docs](config-os400_h_docs.md)

### `threadsafeness`

```
 *  configure getaddrinfo() as such and get rid of gethostbyname_r() without
 *  loss of threadsafeness. */
#undef HAVE_GETHOSTBYNAME_R
```

[↑ Back to docs](config-os400_h_docs.md)

### `time`

```

/* Define if you have the `gettimeofday' function. */
#define HAVE_GETTIMEOFDAY
```

[↑ Back to docs](config-os400_h_docs.md)

### `timeval`

```

/* Define if you have the `timeval' struct. */
#define HAVE_STRUCT_TIMEVAL
```

[↑ Back to docs](config-os400_h_docs.md)

### `type`

```
/* OS400 supports a 3-argument ASCII version of gethostbyaddr_r(), but its
 *  prototype is incompatible with the "standard" one (1st argument is not
...
```

[↑ Back to docs](config-os400_h_docs.md)

### `typedefed`

```

/* Define this to 'int' if ssize_t is not an available typedefed type */
#undef ssize_t
```

[↑ Back to docs](config-os400_h_docs.md)

### `types`

```

/* Define if you have the <sys/types.h> header file. */
#define HAVE_SYS_TYPES_H
```

[↑ Back to docs](config-os400_h_docs.md)


## U

### `USE_HTTP3`

```
   MSH3) */
#undef USE_HTTP3

```

[↑ Back to docs](config-os400_h_docs.md)

### `USE_IPV6`

```
/* Define if you want to enable IPv6 support */
#define USE_IPV6

```

[↑ Back to docs](config-os400_h_docs.md)

### `USE_OS400CRYPTO`

```
/* Define to use the OS/400 crypto library. */
#define USE_OS400CRYPTO

```

[↑ Back to docs](config-os400_h_docs.md)

### `USE_UNIX_SOCKETS`

```
/* Define to use Unix sockets. */
#define USE_UNIX_SOCKETS

```

[↑ Back to docs](config-os400_h_docs.md)

### `Unix`

```

/* Define to use Unix sockets. */
#define USE_UNIX_SOCKETS
```

[↑ Back to docs](config-os400_h_docs.md)

### `Use`

```

/* Use the system keyring as the default CA bundle. */
#define CURL_CA_BUNDLE  "/QIBM/UserData/ICSS/Cert/Server/DEFAULT.KDB"
```

[↑ Back to docs](config-os400_h_docs.md)

### `UserData`

```
/* Use the system keyring as the default CA bundle. */
#define CURL_CA_BUNDLE  "/QIBM/UserData/ICSS/Cert/Server/DEFAULT.KDB"

```

[↑ Back to docs](config-os400_h_docs.md)

### `undef`

```

#undef PACKAGE

```

[↑ Back to docs](config-os400_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](config-os400_h_docs.md)

### `unistd`

```

/* Define if you have the <unistd.h> header file. */
#define HAVE_UNISTD_H
```

[↑ Back to docs](config-os400_h_docs.md)

### `unsigned`

```
/* type to use in place of in_addr_t if not defined */
#define in_addr_t       unsigned long

```

[↑ Back to docs](config-os400_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](config-os400_h_docs.md)


## V

### `V5R1`

```
/* Define if you have the `strtoll' function. */
#undef HAVE_STRTOLL             /* Allows ASCII compile on V5R1. */

```

[↑ Back to docs](config-os400_h_docs.md)

### `VERSION`

```
/* Version number of this archive. */
#undef VERSION

```

[↑ Back to docs](config-os400_h_docs.md)

### `Version`

```

/* Version number of this archive. */
#undef VERSION
```

[↑ Back to docs](config-os400_h_docs.md)

### `version`

```

/* OS400 supports a 3-argument ASCII version of gethostbyaddr_r(), but its
 *  prototype is incompatible with the "standard" one (1st argument is not
```

[↑ Back to docs](config-os400_h_docs.md)

### `visible`

```

/* Definition to make a library symbol externally visible. */
#define CURL_EXTERN_SYMBOL
```

[↑ Back to docs](config-os400_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](config-os400_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](config-os400_h_docs.md)

### `want`

```

/* Define if you want to enable IPv6 support */
#define USE_IPV6
```

[↑ Back to docs](config-os400_h_docs.md)

### `way`

```
 *  const). However, getaddrinfo() is supported (ASCII version defined as
 *  a local wrapper in setup-os400.h) in a threadsafe way: we can then
 *  c...
```

[↑ Back to docs](config-os400_h_docs.md)

### `where`

```

/* Number of bits in a file offset, on hosts where this is settable. */
#undef _FILE_OFFSET_BITS
```

[↑ Back to docs](config-os400_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](config-os400_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](config-os400_h_docs.md)

### `with`

```
/* OS400 supports a 3-argument ASCII version of gethostbyaddr_r(), but its
 *  prototype is incompatible with the "standard" one (1st argument is not
...
```

[↑ Back to docs](config-os400_h_docs.md)

### `without`

```
 *  a local wrapper in setup-os400.h) in a threadsafe way: we can then
 *  configure getaddrinfo() as such and get rid of gethostbyname_r() without
 *...
```

[↑ Back to docs](config-os400_h_docs.md)

### `working`

```

/* Define if you have a working ioctl FIONBIO function. */
#define HAVE_IOCTL_FIONBIO
```

[↑ Back to docs](config-os400_h_docs.md)

### `wrapper`

```
 *  const). However, getaddrinfo() is supported (ASCII version defined as
 *  a local wrapper in setup-os400.h) in a threadsafe way: we can then
 *  c...
```

[↑ Back to docs](config-os400_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](config-os400_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](config-os400_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
