# Keywords Index: curl_setup_once.h

**Source:** `third_party/curl/lib/curl_setup_once.h`
**Total Keywords:** 394

---


## A

### `AIX`

```
 * 'bool found = TRUE' will not. Change tested on IRIX/MIPSPro,
 * AIX 5.1/Xlc, Tru64 5.1/cc, w/make test too.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `another`

```
/* Must set this before <schannel.h> is included directly or indirectly by
   another Windows header. */
#  define SCHANNEL_USE_BLACKLISTS 1
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `any`

```
 * of functions recv() and send() belong and come from the
 * configuration file. Do not define them in any other place.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `argument`

```
 * If we have the MSG_NOSIGNAL define, make sure we use
 * it as the fourth argument of function send()
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `arguments`

```
/*
 * The definitions for the return type and arguments types
 * of functions recv() and send() belong and come from the
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `argv_item_t`

```
/*
 * Macro argv_item_t hides platform details to code using it.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `assert`

```
/*
 * Macro used to include assertion code only in debug builds.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `assertion`

```
/*
 * Macro used to include assertion code only in debug builds.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `assigning`

```
 * We use this ZERO_NULL to avoid picky compiler warnings,
 * when assigning a NULL pointer to a function pointer var.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `avoid`

```
/*
 * We use this ZERO_NULL to avoid picky compiler warnings,
 * when assigning a NULL pointer to a function pointer var.
```

[↑ Back to docs](curl_setup_once_h_docs.md)


## B

### `BIT`

```
#  if !defined(_XOPEN_SOURCE_EXTENDED) || defined(_KERNEL)
#    ifdef _APP32_64BIT_OFF_T
#      define OLD_APP32_64BIT_OFF_T _APP32_64BIT_OFF_T
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `before`

```
#ifdef USE_SCHANNEL
/* Must set this before <schannel.h> is included directly or indirectly by
   another Windows header. */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `belong`

```
 * The definitions for the return type and arguments types
 * of functions recv() and send() belong and come from the
 * configuration file. Do not de...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `bit`

```

/* the type we use for storing a single boolean bit */
#ifdef _MSC_VER
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `bool`

```
#if defined(HAVE_STDBOOL_H) && defined(HAVE_BOOL_T)
#include <stdbool.h>
#endif
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `bool_false`

```
 * On C99 platforms 'false' and 'true' also exist. Enum uses a
 * global namespace though, so use bool_false and bool_true.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `bool_true`

```
 * On C99 platforms 'false' and 'true' also exist. Enum uses a
 * global namespace though, so use bool_false and bool_true.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `boolean`

```

/* the type we use for storing a single boolean bit */
#ifdef _MSC_VER
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `builds`

```
/*
 * Macro used to include code only in debug builds.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_setup_once_h_docs.md)


## C

### `C99`

```
/*
 * 'bool' exists on platforms with <stdbool.h>, i.e. C99 platforms.
 * On non-C99 platforms there is no bool, so define an enum for that.
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `Change`

```
 * change, 'bool found = 1' will give a warning on MIPSPro, but
 * 'bool found = TRUE' will not. Change tested on IRIX/MIPSPro,
 * AIX 5.1/Xlc, Tru64 ...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `CloseSocket`

```
#elif defined(HAVE_CLOSESOCKET_CAMEL)
#  define sclose(x)  CloseSocket((x))
#elif defined(HAVE_CLOSE_S)
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `catch`

```
/*
 * Redefine TRUE and FALSE too, to catch current use. With this
 * change, 'bool found = 1' will give a warning on MIPSPro, but
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `cater`

```
 * are currently no use of true and false in libcurl proper, but
 * there are some in the examples. This will cater for any later
 * code happening to...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `change`

```
 * Redefine TRUE and FALSE too, to catch current use. With this
 * change, 'bool found = 1' will give a warning on MIPSPro, but
 * 'bool found = TRUE'...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `char`

```
#ifdef __VMS
#define argv_item_t  __char_ptr32
#elif defined(_UNICODE)
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `close`

```
/*
 * Function-like macro definition used to close a socket.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `close_s`

```
#elif defined(HAVE_CLOSE_S)
#  define sclose(x)  close_s((x))
#elif defined(USE_LWIPSOCK)
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `closesocket`

```
#if defined(HAVE_CLOSESOCKET)
#  define sclose(x)  closesocket((x))
#elif defined(HAVE_CLOSESOCKET_CAMEL)
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `code`

```
 * there are some in the examples. This will cater for any later
 * code happening to use true and false.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `codes`

```
/*
 * Portable error number symbolic names defined to Winsock error codes.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `come`

```
 * The definitions for the return type and arguments types
 * of functions recv() and send() belong and come from the
 * configuration file. Do not de...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `common`

```
/*
 * Inclusion of common header files.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `compatible`

```
/*
 * 'bool' stuff compatible with HP-UX headers.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `compiler`

```
/*
 * We use this ZERO_NULL to avoid picky compiler warnings,
 * when assigning a NULL pointer to a function pointer var.
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `configuration`

```
 * of functions recv() and send() belong and come from the
 * configuration file. Do not define them in any other place.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `connected`

```
 * HAVE_SEND is defined if you have a function named send()
 * which is used to write outgoing data on a connected socket.
 * If yours has another nam...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `curl_ctype`

```

#include "curl_ctype.h"

```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `current`

```
 * Use a define to let 'true' and 'false' use those enums. There
 * are currently no use of true and false in libcurl proper, but
 * there are some in...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `currently`

```
 * Use a define to let 'true' and 'false' use those enums. There
 * are currently no use of true and false in libcurl proper, but
 * there are some in...
```

[↑ Back to docs](curl_setup_once_h_docs.md)


## D

### `DEBUGASSERT`

```

#undef DEBUGASSERT
#if defined(DEBUGBUILD)
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `DEBUGBUILD`

```

#ifdef DEBUGBUILD
#define DEBUGF(x) x
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `DEBUGF`

```
#ifdef DEBUGBUILD
#define DEBUGF(x) x
#else
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `Definition`

```
/*
 * Definition of timeval struct for platforms that do not have it.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `data`

```
 * HAVE_RECV is defined if you have a function named recv()
 * which is used to read incoming data from sockets. If your
 * function has another name ...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `debug`

```
/*
 * Macro used to include code only in debug builds.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_SETUP_ONCE_H
#define HEADER_CURL_SETUP_ONCE_H
/***************************************************************************
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `defined`

```

#if defined(HAVE_STDBOOL_H) && defined(HAVE_BOOL_T)
#include <stdbool.h>
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `definition`

```
/*
 * The definitions for the return type and arguments types
 * of functions recv() and send() belong and come from the
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `definitions`

```
/*
 * The definitions for the return type and arguments types
 * of functions recv() and send() belong and come from the
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `details`

```
 * Macro SOCKERRNO / SET_SOCKERRNO() returns / sets the *socket-related* errno
 * (or equivalent) on this platform to hide platform details to code us...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `directly`

```
#ifdef USE_SCHANNEL
/* Must set this before <schannel.h> is included directly or indirectly by
   another Windows header. */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `does`

```
#if defined(__minix)
/* Minix does not support recv on TCP sockets */
#define sread(x,y,z) (ssize_t)read((RECV_TYPE_ARG1)(x), \
```

[↑ Back to docs](curl_setup_once_h_docs.md)


## E

### `EADDRINUSE`

```
#define EAFNOSUPPORT     WSAEAFNOSUPPORT
#undef  EADDRINUSE       /* override definition in errno.h */
#define EADDRINUSE       WSAEADDRINUSE
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `EADDRNOTAVAIL`

```
#define EADDRINUSE       WSAEADDRINUSE
#undef  EADDRNOTAVAIL    /* override definition in errno.h */
#define EADDRNOTAVAIL    WSAEADDRNOTAVAIL
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `EAFNOSUPPORT`

```
#define EPFNOSUPPORT     WSAEPFNOSUPPORT
#undef  EAFNOSUPPORT     /* override definition in errno.h */
#define EAFNOSUPPORT     WSAEAFNOSUPPORT
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `EALREADY`

```
#define EINPROGRESS      WSAEINPROGRESS
#undef  EALREADY         /* override definition in errno.h */
#define EALREADY         WSAEALREADY
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `EBADF`

```
#ifdef USE_WINSOCK
#undef  EBADF            /* override definition in errno.h */
#define EBADF            WSAEBADF
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `ECONNABORTED`

```
#define ENETRESET        WSAENETRESET
#undef  ECONNABORTED     /* override definition in errno.h */
#define ECONNABORTED     WSAECONNABORTED
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `ECONNREFUSED`

```
#define ETIMEDOUT        WSAETIMEDOUT
#undef  ECONNREFUSED     /* override definition in errno.h */
#define ECONNREFUSED     WSAECONNREFUSED
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `ECONNRESET`

```
#define ECONNABORTED     WSAECONNABORTED
#undef  ECONNRESET       /* override definition in errno.h */
#define ECONNRESET       WSAECONNRESET
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `EDESTADDRREQ`

```
#define ENOTSOCK         WSAENOTSOCK
#undef  EDESTADDRREQ     /* override definition in errno.h */
#define EDESTADDRREQ     WSAEDESTADDRREQ
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `EDQUOT`

```
#define EUSERS           WSAEUSERS
#define EDQUOT           WSAEDQUOT
#define ESTALE           WSAESTALE
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `EHOSTDOWN`

```
#endif
#define EHOSTDOWN        WSAEHOSTDOWN
#undef  EHOSTUNREACH     /* override definition in errno.h */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `EHOSTUNREACH`

```
#define EHOSTDOWN        WSAEHOSTDOWN
#undef  EHOSTUNREACH     /* override definition in errno.h */
#define EHOSTUNREACH     WSAEHOSTUNREACH
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `EINPROGRESS`

```
#define EWOULDBLOCK      WSAEWOULDBLOCK
#undef  EINPROGRESS      /* override definition in errno.h */
#define EINPROGRESS      WSAEINPROGRESS
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `EINTR`

```
#define EBADF            WSAEBADF
#undef  EINTR            /* override definition in errno.h */
#define EINTR            WSAEINTR
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `EINVAL`

```
#define EINTR            WSAEINTR
#undef  EINVAL           /* override definition in errno.h */
#define EINVAL           WSAEINVAL
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `EISCONN`

```
#define ENOBUFS          WSAENOBUFS
#undef  EISCONN          /* override definition in errno.h */
#define EISCONN          WSAEISCONN
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `ELOOP`

```
#define ECONNREFUSED     WSAECONNREFUSED
#undef  ELOOP            /* override definition in errno.h */
#define ELOOP            WSAELOOP
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `EMSGSIZE`

```
#define EDESTADDRREQ     WSAEDESTADDRREQ
#undef  EMSGSIZE         /* override definition in errno.h */
#define EMSGSIZE         WSAEMSGSIZE
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `ENAMETOOLONG`

```
#define ELOOP            WSAELOOP
#ifndef ENAMETOOLONG     /* possible previous definition in errno.h */
#define ENAMETOOLONG     WSAENAMETOOLONG
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `ENETDOWN`

```
#define EADDRNOTAVAIL    WSAEADDRNOTAVAIL
#undef  ENETDOWN         /* override definition in errno.h */
#define ENETDOWN         WSAENETDOWN
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `ENETRESET`

```
#define ENETUNREACH      WSAENETUNREACH
#undef  ENETRESET        /* override definition in errno.h */
#define ENETRESET        WSAENETRESET
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `ENETUNREACH`

```
#define ENETDOWN         WSAENETDOWN
#undef  ENETUNREACH      /* override definition in errno.h */
#define ENETUNREACH      WSAENETUNREACH
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `ENOBUFS`

```
#define ECONNRESET       WSAECONNRESET
#undef  ENOBUFS          /* override definition in errno.h */
#define ENOBUFS          WSAENOBUFS
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `ENOPROTOOPT`

```
#define EPROTOTYPE       WSAEPROTOTYPE
#undef  ENOPROTOOPT      /* override definition in errno.h */
#define ENOPROTOOPT      WSAENOPROTOOPT
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `ENOTCONN`

```
#define EISCONN          WSAEISCONN
#undef  ENOTCONN         /* override definition in errno.h */
#define ENOTCONN         WSAENOTCONN
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `ENOTEMPTY`

```
#define EHOSTUNREACH     WSAEHOSTUNREACH
#ifndef ENOTEMPTY        /* possible previous definition in errno.h */
#define ENOTEMPTY        WSAENOTEMPTY
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `ENOTSOCK`

```
#define EALREADY         WSAEALREADY
#undef  ENOTSOCK         /* override definition in errno.h */
#define ENOTSOCK         WSAENOTSOCK
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `EOPNOTSUPP`

```
#define ESOCKTNOSUPPORT  WSAESOCKTNOSUPPORT
#undef  EOPNOTSUPP       /* override definition in errno.h */
#define EOPNOTSUPP       WSAEOPNOTSUPP
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `EPFNOSUPPORT`

```
#define EOPNOTSUPP       WSAEOPNOTSUPP
#define EPFNOSUPPORT     WSAEPFNOSUPPORT
#undef  EAFNOSUPPORT     /* override definition in errno.h */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `EPROCLIM`

```
#endif
#define EPROCLIM         WSAEPROCLIM
#define EUSERS           WSAEUSERS
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `EPROTONOSUPPORT`

```
#define ENOPROTOOPT      WSAENOPROTOOPT
#undef  EPROTONOSUPPORT  /* override definition in errno.h */
#define EPROTONOSUPPORT  WSAEPROTONOSUPPORT
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `EPROTOTYPE`

```
#define EMSGSIZE         WSAEMSGSIZE
#undef  EPROTOTYPE       /* override definition in errno.h */
#define EPROTOTYPE       WSAEPROTOTYPE
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `EREMOTE`

```
#define ESTALE           WSAESTALE
#define EREMOTE          WSAEREMOTE
#endif
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `ESHUTDOWN`

```
#define ENOTCONN         WSAENOTCONN
#define ESHUTDOWN        WSAESHUTDOWN
#define ETOOMANYREFS     WSAETOOMANYREFS
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `ESOCKTNOSUPPORT`

```
#define EPROTONOSUPPORT  WSAEPROTONOSUPPORT
#define ESOCKTNOSUPPORT  WSAESOCKTNOSUPPORT
#undef  EOPNOTSUPP       /* override definition in errno.h */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `ESTALE`

```
#define EDQUOT           WSAEDQUOT
#define ESTALE           WSAESTALE
#define EREMOTE          WSAEREMOTE
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `ETIMEDOUT`

```
#define ETOOMANYREFS     WSAETOOMANYREFS
#undef  ETIMEDOUT        /* override definition in errno.h */
#define ETIMEDOUT        WSAETIMEDOUT
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `ETOOMANYREFS`

```
#define ESHUTDOWN        WSAESHUTDOWN
#define ETOOMANYREFS     WSAETOOMANYREFS
#undef  ETIMEDOUT        /* override definition in errno.h */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `EUSERS`

```
#define EPROCLIM         WSAEPROCLIM
#define EUSERS           WSAEUSERS
#define EDQUOT           WSAEDQUOT
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `EWOULDBLOCK`

```
#define EINVAL           WSAEINVAL
#undef  EWOULDBLOCK      /* override definition in errno.h */
#define EWOULDBLOCK      WSAEWOULDBLOCK
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `Enum`

```
 * On non-C99 platforms there is no bool, so define an enum for that.
 * On C99 platforms 'false' and 'true' also exist. Enum uses a
 * global namespa...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `elif`

```

#elif defined(HAVE_RECV)
/*
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `else`

```
#      undef _APP32_64BIT_OFF_T
#    else
#      undef OLD_APP32_64BIT_OFF_T
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `endif`

```
#include <sys/types.h>
#endif

```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `enum`

```
 * 'bool' exists on platforms with <stdbool.h>, i.e. C99 platforms.
 * On non-C99 platforms there is no bool, so define an enum for that.
 * On C99 pl...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `enums`

```
/*
 * Use a define to let 'true' and 'false' use those enums. There
 * are currently no use of true and false in libcurl proper, but
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `equivalent`

```
 * Macro SOCKERRNO / SET_SOCKERRNO() returns / sets the *socket-related* errno
 * (or equivalent) on this platform to hide platform details to code us...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `errno`

```
#include <time.h>
#include <errno.h>

```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `error`

```
#ifndef sread
#error "Missing definition of macro sread!"
#endif
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `examples`

```
 * are currently no use of true and false in libcurl proper, but
 * there are some in the examples. This will cater for any later
 * code happening to...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `exist`

```
/*
 * 'bool' exists on platforms with <stdbool.h>, i.e. C99 platforms.
 * On non-C99 platforms there is no bool, so define an enum for that.
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `exists`

```
/*
 * 'bool' exists on platforms with <stdbool.h>, i.e. C99 platforms.
 * On non-C99 platforms there is no bool, so define an enum for that.
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)


## F

### `FALSE`

```
/*
 * Redefine TRUE and FALSE too, to catch current use. With this
 * change, 'bool found = 1' will give a warning on MIPSPro, but
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `Function`

```
/*
 * Function-like macro definition used to close a socket.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `false`

```
   typedef int bool;
#  define false 0
#  define true 1
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `fcntl`

```
#include <io.h>
#include <fcntl.h>
#endif
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `files`

```
/*
 * Inclusion of common header files.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `for`

```
#ifdef USE_SCHANNEL
/* Must set this before <schannel.h> is included directly or indirectly by
   another Windows header. */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `found`

```
 * Redefine TRUE and FALSE too, to catch current use. With this
 * change, 'bool found = 1' will give a warning on MIPSPro, but
 * 'bool found = TRUE'...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `fourth`

```
 * If we have the MSG_NOSIGNAL define, make sure we use
 * it as the fourth argument of function send()
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `from`

```
 * The definitions for the return type and arguments types
 * of functions recv() and send() belong and come from the
 * configuration file. Do not de...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `function`

```
 * If we have the MSG_NOSIGNAL define, make sure we use
 * it as the fourth argument of function send()
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `functions`

```
 * The definitions for the return type and arguments types
 * of functions recv() and send() belong and come from the
 * configuration file. Do not de...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `functypes`

```

#include "functypes.h"

```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)


## G

### `give`

```
 * Redefine TRUE and FALSE too, to catch current use. With this
 * change, 'bool found = 1' will give a warning on MIPSPro, but
 * 'bool found = TRUE'...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `global`

```
 * On C99 platforms 'false' and 'true' also exist. Enum uses a
 * global namespace though, so use bool_false and bool_true.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)


## H

### `HAVE_BOOL_T`

```

#if defined(HAVE_STDBOOL_H) && defined(HAVE_BOOL_T)
#include <stdbool.h>
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `HAVE_CLOSESOCKET`

```

#if defined(HAVE_CLOSESOCKET)
#  define sclose(x)  closesocket((x))
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `HAVE_CLOSESOCKET_CAMEL`

```
#  define sclose(x)  closesocket((x))
#elif defined(HAVE_CLOSESOCKET_CAMEL)
#  define sclose(x)  CloseSocket((x))
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `HAVE_CLOSE_S`

```
#  define sclose(x)  CloseSocket((x))
#elif defined(HAVE_CLOSE_S)
#  define sclose(x)  close_s((x))
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `HAVE_MSG_NOSIGNAL`

```

#ifdef HAVE_MSG_NOSIGNAL
#define SEND_4TH_ARG MSG_NOSIGNAL
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `HAVE_RECV`

```

#elif defined(HAVE_RECV)
/*
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `HAVE_SEND`

```
 *
 * HAVE_SEND is defined if you have a function named send()
 * which is used to write outgoing data on a connected socket.
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `HAVE_STDBOOL_H`

```

#if defined(HAVE_STDBOOL_H) && defined(HAVE_BOOL_T)
#include <stdbool.h>
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `HAVE_STRUCT_TIMEVAL`

```

#ifndef HAVE_STRUCT_TIMEVAL
struct timeval {
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `HAVE_SYS_SOCKET_H`

```

#ifdef HAVE_SYS_SOCKET_H
#include <sys/socket.h>
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `HAVE_SYS_STAT_H`

```

#ifdef HAVE_SYS_STAT_H
#include <sys/stat.h>
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `HAVE_SYS_TIME_H`

```

#ifdef HAVE_SYS_TIME_H
#include <sys/time.h>
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `HAVE_SYS_TYPES_H`

```

#ifdef HAVE_SYS_TYPES_H
#include <sys/types.h>
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `HAVE_UNISTD_H`

```

#ifdef HAVE_UNISTD_H
#include <unistd.h>
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `HEADER_CURL_SETUP_ONCE_H`

```
#ifndef HEADER_CURL_SETUP_ONCE_H
#define HEADER_CURL_SETUP_ONCE_H
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `happening`

```
 * there are some in the examples. This will cater for any later
 * code happening to use true and false.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `has`

```
 * which is used to read incoming data from sockets. If your
 * function has another name then do not define HAVE_RECV.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `header`

```
/*
 * Inclusion of common header files.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `headers`

```
/*
 * 'bool' stuff compatible with HP-UX headers.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `hide`

```
 * Macro SOCKERRNO / SET_SOCKERRNO() returns / sets the *socket-related* errno
 * (or equivalent) on this platform to hide platform details to code us...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `hides`

```
/*
 * Macro argv_item_t hides platform details to code using it.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)


## I

### `IRIX`

```
 * change, 'bool found = 1' will give a warning on MIPSPro, but
 * 'bool found = TRUE' will not. Change tested on IRIX/MIPSPro,
 * AIX 5.1/Xlc, Tru64 ...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `Inclusion`

```
/*
 * Inclusion of common header files.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `ifdef`

```

#ifdef HAVE_SYS_TYPES_H
#include <sys/types.h>
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_SETUP_ONCE_H
#define HEADER_CURL_SETUP_ONCE_H
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `include`

```

#include <stdio.h>
#include <stdlib.h>
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `included`

```
#ifdef USE_SCHANNEL
/* Must set this before <schannel.h> is included directly or indirectly by
   another Windows header. */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `incoming`

```
 * HAVE_RECV is defined if you have a function named recv()
 * which is used to read incoming data from sockets. If your
 * function has another name ...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `independent`

```
/*
 * Stack-independent version of fcntl() on sockets:
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `indirectly`

```
#ifdef USE_SCHANNEL
/* Must set this before <schannel.h> is included directly or indirectly by
   another Windows header. */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `int`

```
#ifdef USE_WOLFSSL
#include <stdint.h>
#endif
```

[↑ Back to docs](curl_setup_once_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `later`

```
 * are currently no use of true and false in libcurl proper, but
 * there are some in the examples. This will cater for any later
 * code happening to...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `let`

```
/*
 * Use a define to let 'true' and 'false' use those enums. There
 * are currently no use of true and false in libcurl proper, but
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `libcurl`

```
 * Use a define to let 'true' and 'false' use those enums. There
 * are currently no use of true and false in libcurl proper, but
 * there are some in...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `like`

```
/*
 * Function-like macro definition used to close a socket.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `long`

```
struct timeval {
 long tv_sec;
 long tv_usec;
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `lwip_close`

```
#elif defined(USE_LWIPSOCK)
#  define sclose(x)  lwip_close((x))
#else
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `lwip_fcntl`

```
#if defined(USE_LWIPSOCK)
#  define sfcntl  lwip_fcntl
#else
```

[↑ Back to docs](curl_setup_once_h_docs.md)


## M

### `MIPSPro`

```
 * Redefine TRUE and FALSE too, to catch current use. With this
 * change, 'bool found = 1' will give a warning on MIPSPro, but
 * 'bool found = TRUE'...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `MSG_NOSIGNAL`

```
/*
 * If we have the MSG_NOSIGNAL define, make sure we use
 * it as the fourth argument of function send()
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `Macro`

```
/*
 * Macro used to include code only in debug builds.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `Minix`

```
#if defined(__minix)
/* Minix does not support recv on TCP sockets */
#define sread(x,y,z) (ssize_t)read((RECV_TYPE_ARG1)(x), \
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `Missing`

```
#ifndef sread
#error "Missing definition of macro sread!"
#endif
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `Must`

```
#ifdef USE_SCHANNEL
/* Must set this before <schannel.h> is included directly or indirectly by
   another Windows header. */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `macro`

```
#ifndef sread
#error "Missing definition of macro sread!"
#endif
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `make`

```
/*
 * If we have the MSG_NOSIGNAL define, make sure we use
 * it as the fourth argument of function send()
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `malloc`

```
#ifdef NEED_MALLOC_H
#include <malloc.h>
#endif
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `memory`

```
#ifdef NEED_MEMORY_H
#include <memory.h>
#endif
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `must`

```
 * If HAVE_RECV is defined then RECV_TYPE_ARG1, RECV_TYPE_ARG2,
 * RECV_TYPE_ARG3, RECV_TYPE_ARG4 and RECV_TYPE_RETV must also
 * be defined.
```

[↑ Back to docs](curl_setup_once_h_docs.md)


## N

### `NEED_MALLOC_H`

```

#ifdef NEED_MALLOC_H
#include <malloc.h>
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `NEED_MEMORY_H`

```

#ifdef NEED_MEMORY_H
#include <memory.h>
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `NULL`

```
/*
 * We use this ZERO_NULL to avoid picky compiler warnings,
 * when assigning a NULL pointer to a function pointer var.
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `name`

```
 *
 * HAVE_RECV is defined if you have a function named recv()
 * which is used to read incoming data from sockets. If your
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `named`

```
 *
 * HAVE_RECV is defined if you have a function named recv()
 * which is used to read incoming data from sockets. If your
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `names`

```
 * On C99 platforms 'false' and 'true' also exist. Enum uses a
 * global namespace though, so use bool_false and bool_true.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `namespace`

```
 * On C99 platforms 'false' and 'true' also exist. Enum uses a
 * global namespace though, so use bool_false and bool_true.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `non`

```
 * 'bool' exists on platforms with <stdbool.h>, i.e. C99 platforms.
 * On non-C99 platforms there is no bool, so define an enum for that.
 * On C99 pl...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `not`

```
/* Must set this before <schannel.h> is included directly or indirectly by
   another Windows header. */
#  define SCHANNEL_USE_BLACKLISTS 1
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `number`

```
/*
 * Portable error number symbolic names defined to Winsock error codes.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)


## O

### `OLD_APP32_64BIT_OFF_T`

```
#    ifdef _APP32_64BIT_OFF_T
#      define OLD_APP32_64BIT_OFF_T _APP32_64BIT_OFF_T
#      undef _APP32_64BIT_OFF_T
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `only`

```
/*
 * Macro used to include code only in debug builds.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `other`

```
/* Must set this before <schannel.h> is included directly or indirectly by
   another Windows header. */
#  define SCHANNEL_USE_BLACKLISTS 1
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `outgoing`

```
 * HAVE_SEND is defined if you have a function named send()
 * which is used to write outgoing data on a connected socket.
 * If yours has another nam...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `override`

```
#ifdef USE_WINSOCK
#undef  EBADF            /* override definition in errno.h */
#define EBADF            WSAEBADF
```

[↑ Back to docs](curl_setup_once_h_docs.md)


## P

### `Portable`

```
/*
 * Portable error number symbolic names defined to Winsock error codes.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `picky`

```
/*
 * We use this ZERO_NULL to avoid picky compiler warnings,
 * when assigning a NULL pointer to a function pointer var.
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `place`

```
 * of functions recv() and send() belong and come from the
 * configuration file. Do not define them in any other place.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `platform`

```
/*
 * Definition of timeval struct for platforms that do not have it.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `platforms`

```
/*
 * Definition of timeval struct for platforms that do not have it.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `pointer`

```
 * We use this ZERO_NULL to avoid picky compiler warnings,
 * when assigning a NULL pointer to a function pointer var.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `possible`

```
#define ELOOP            WSAELOOP
#ifndef ENAMETOOLONG     /* possible previous definition in errno.h */
#define ENAMETOOLONG     WSAENAMETOOLONG
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `previous`

```
#define ELOOP            WSAELOOP
#ifndef ENAMETOOLONG     /* possible previous definition in errno.h */
#define ENAMETOOLONG     WSAENAMETOOLONG
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `proper`

```
 * Use a define to let 'true' and 'false' use those enums. There
 * are currently no use of true and false in libcurl proper, but
 * there are some in...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_setup_once_h_docs.md)


## R

### `RECV_TYPE_ARG1`

```
/* Minix does not support recv on TCP sockets */
#define sread(x,y,z) (ssize_t)read((RECV_TYPE_ARG1)(x), \
                                   (RECV_TY...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `RECV_TYPE_ARG2`

```
#define sread(x,y,z) (ssize_t)read((RECV_TYPE_ARG1)(x), \
                                   (RECV_TYPE_ARG2)(y), \
                                  ...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `RECV_TYPE_ARG3`

```
                                   (RECV_TYPE_ARG2)(y), \
                                   (RECV_TYPE_ARG3)(z))

```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `RECV_TYPE_ARG4`

```
 * If HAVE_RECV is defined then RECV_TYPE_ARG1, RECV_TYPE_ARG2,
 * RECV_TYPE_ARG3, RECV_TYPE_ARG4 and RECV_TYPE_RETV must also
 * be defined.
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `RECV_TYPE_RETV`

```
 * If HAVE_RECV is defined then RECV_TYPE_ARG1, RECV_TYPE_ARG2,
 * RECV_TYPE_ARG3, RECV_TYPE_ARG4 and RECV_TYPE_RETV must also
 * be defined.
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `Redefine`

```
/*
 * Redefine TRUE and FALSE too, to catch current use. With this
 * change, 'bool found = 1' will give a warning on MIPSPro, but
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `read`

```
/* Minix does not support recv on TCP sockets */
#define sread(x,y,z) (ssize_t)read((RECV_TYPE_ARG1)(x), \
                                   (RECV_TY...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `recv`

```
#if defined(__minix)
/* Minix does not support recv on TCP sockets */
#define sread(x,y,z) (ssize_t)read((RECV_TYPE_ARG1)(x), \
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `related`

```
/*
 * Macro SOCKERRNO / SET_SOCKERRNO() returns / sets the *socket-related* errno
 * (or equivalent) on this platform to hide platform details to code...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `return`

```
/*
 * The definitions for the return type and arguments types
 * of functions recv() and send() belong and come from the
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `returns`

```
/*
 * Macro SOCKERRNO / SET_SOCKERRNO() returns / sets the *socket-related* errno
 * (or equivalent) on this platform to hide platform details to code...
```

[↑ Back to docs](curl_setup_once_h_docs.md)


## S

### `SCHANNEL_USE_BLACKLISTS`

```
   another Windows header. */
#  define SCHANNEL_USE_BLACKLISTS 1
#endif
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `SEND_4TH_ARG`

```
#ifdef HAVE_MSG_NOSIGNAL
#define SEND_4TH_ARG MSG_NOSIGNAL
#else
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `SEND_QUAL_ARG2`

```
 *
 * If HAVE_SEND is defined then SEND_TYPE_ARG1, SEND_QUAL_ARG2,
 * SEND_TYPE_ARG2, SEND_TYPE_ARG3, SEND_TYPE_ARG4 and
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `SEND_TYPE_ARG1`

```
 *
 * If HAVE_SEND is defined then SEND_TYPE_ARG1, SEND_QUAL_ARG2,
 * SEND_TYPE_ARG2, SEND_TYPE_ARG3, SEND_TYPE_ARG4 and
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `SEND_TYPE_ARG2`

```
 * If HAVE_SEND is defined then SEND_TYPE_ARG1, SEND_QUAL_ARG2,
 * SEND_TYPE_ARG2, SEND_TYPE_ARG3, SEND_TYPE_ARG4 and
 * SEND_TYPE_RETV must also be d...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `SEND_TYPE_ARG3`

```
 * If HAVE_SEND is defined then SEND_TYPE_ARG1, SEND_QUAL_ARG2,
 * SEND_TYPE_ARG2, SEND_TYPE_ARG3, SEND_TYPE_ARG4 and
 * SEND_TYPE_RETV must also be d...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `SEND_TYPE_ARG4`

```
 * If HAVE_SEND is defined then SEND_TYPE_ARG1, SEND_QUAL_ARG2,
 * SEND_TYPE_ARG2, SEND_TYPE_ARG3, SEND_TYPE_ARG4 and
 * SEND_TYPE_RETV must also be d...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `SEND_TYPE_RETV`

```
 * SEND_TYPE_ARG2, SEND_TYPE_ARG3, SEND_TYPE_ARG4 and
 * SEND_TYPE_RETV must also be defined.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `SET_SOCKERRNO`

```
/*
 * Macro SOCKERRNO / SET_SOCKERRNO() returns / sets the *socket-related* errno
 * (or equivalent) on this platform to hide platform details to code...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `SOCKERRNO`

```
/*
 * Macro SOCKERRNO / SET_SOCKERRNO() returns / sets the *socket-related* errno
 * (or equivalent) on this platform to hide platform details to code...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `Stack`

```
/*
 * Stack-independent version of fcntl() on sockets:
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `schannel`

```
#ifdef USE_SCHANNEL
/* Must set this before <schannel.h> is included directly or indirectly by
   another Windows header. */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `sclose`

```
#if defined(HAVE_CLOSESOCKET)
#  define sclose(x)  closesocket((x))
#elif defined(HAVE_CLOSESOCKET_CAMEL)
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `send`

```
 * If we have the MSG_NOSIGNAL define, make sure we use
 * it as the fourth argument of function send()
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `set`

```
#ifdef USE_SCHANNEL
/* Must set this before <schannel.h> is included directly or indirectly by
   another Windows header. */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `sets`

```
/*
 * Macro SOCKERRNO / SET_SOCKERRNO() returns / sets the *socket-related* errno
 * (or equivalent) on this platform to hide platform details to code...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `sfcntl`

```
#if defined(USE_LWIPSOCK)
#  define sfcntl  lwip_fcntl
#else
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `single`

```

/* the type we use for storing a single boolean bit */
#ifdef _MSC_VER
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `socket`

```
#ifdef HAVE_SYS_SOCKET_H
#include <sys/socket.h>
#endif
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `sockets`

```
#if defined(__minix)
/* Minix does not support recv on TCP sockets */
#define sread(x,y,z) (ssize_t)read((RECV_TYPE_ARG1)(x), \
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `some`

```
 * are currently no use of true and false in libcurl proper, but
 * there are some in the examples. This will cater for any later
 * code happening to...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `sread`

```
/* Minix does not support recv on TCP sockets */
#define sread(x,y,z) (ssize_t)read((RECV_TYPE_ARG1)(x), \
                                   (RECV_TY...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `ssize_t`

```
/* Minix does not support recv on TCP sockets */
#define sread(x,y,z) (ssize_t)read((RECV_TYPE_ARG1)(x), \
                                   (RECV_TY...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `stat`

```
#ifdef HAVE_SYS_STAT_H
#include <sys/stat.h>
#endif
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `stdarg`

```
#include <string.h>
#include <stdarg.h>
#include <time.h>
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `stdbool`

```
#if defined(HAVE_STDBOOL_H) && defined(HAVE_BOOL_T)
#include <stdbool.h>
#endif
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `stdint`

```
#ifdef USE_WOLFSSL
#include <stdint.h>
#endif
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `stdio`

```

#include <stdio.h>
#include <stdlib.h>
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `stdlib`

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `storing`

```

/* the type we use for storing a single boolean bit */
#ifdef _MSC_VER
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `string`

```
#include <stdlib.h>
#include <string.h>
#include <stdarg.h>
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `struct`

```
/*
 * Definition of timeval struct for platforms that do not have it.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `stuff`

```
/*
 * 'bool' stuff compatible with HP-UX headers.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `support`

```
#if defined(__minix)
/* Minix does not support recv on TCP sockets */
#define sread(x,y,z) (ssize_t)read((RECV_TYPE_ARG1)(x), \
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `sure`

```
/*
 * If we have the MSG_NOSIGNAL define, make sure we use
 * it as the fourth argument of function send()
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `swrite`

```
/* Minix does not support send on TCP sockets */
#define swrite(x,y,z) (ssize_t)write((SEND_TYPE_ARG1)(x), \
                                    (SEND...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `symbolic`

```
/*
 * Portable error number symbolic names defined to Winsock error codes.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `sys`

```
#ifdef HAVE_SYS_TYPES_H
#include <sys/types.h>
#endif
```

[↑ Back to docs](curl_setup_once_h_docs.md)


## T

### `TCP`

```
#if defined(__minix)
/* Minix does not support recv on TCP sockets */
#define sread(x,y,z) (ssize_t)read((RECV_TYPE_ARG1)(x), \
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `TRUE`

```
/*
 * Redefine TRUE and FALSE too, to catch current use. With this
 * change, 'bool found = 1' will give a warning on MIPSPro, but
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `There`

```
/*
 * Use a define to let 'true' and 'false' use those enums. There
 * are currently no use of true and false in libcurl proper, but
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `Tru64`

```
 * 'bool found = TRUE' will not. Change tested on IRIX/MIPSPro,
 * AIX 5.1/Xlc, Tru64 5.1/cc, w/make test too.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `test`

```
 * change, 'bool found = 1' will give a warning on MIPSPro, but
 * 'bool found = TRUE' will not. Change tested on IRIX/MIPSPro,
 * AIX 5.1/Xlc, Tru64 ...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `tested`

```
 * change, 'bool found = 1' will give a warning on MIPSPro, but
 * 'bool found = TRUE' will not. Change tested on IRIX/MIPSPro,
 * AIX 5.1/Xlc, Tru64 ...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `that`

```
/*
 * Definition of timeval struct for platforms that do not have it.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `them`

```
 * of functions recv() and send() belong and come from the
 * configuration file. Do not define them in any other place.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `then`

```
 * which is used to read incoming data from sockets. If your
 * function has another name then do not define HAVE_RECV.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `there`

```
 * 'bool' exists on platforms with <stdbool.h>, i.e. C99 platforms.
 * On non-C99 platforms there is no bool, so define an enum for that.
 * On C99 pl...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `those`

```
/*
 * Use a define to let 'true' and 'false' use those enums. There
 * are currently no use of true and false in libcurl proper, but
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `though`

```
 * On C99 platforms 'false' and 'true' also exist. Enum uses a
 * global namespace though, so use bool_false and bool_true.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `time`

```
#include <stdarg.h>
#include <time.h>
#include <errno.h>
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `timeval`

```
/*
 * Definition of timeval struct for platforms that do not have it.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `too`

```
/*
 * Redefine TRUE and FALSE too, to catch current use. With this
 * change, 'bool found = 1' will give a warning on MIPSPro, but
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `true`

```
#  define false 0
#  define true 1
#  define HAVE_BOOL_T
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `tv_sec`

```
struct timeval {
 long tv_sec;
 long tv_usec;
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `tv_usec`

```
 long tv_sec;
 long tv_usec;
};
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `type`

```
#ifdef HAVE_SYS_TYPES_H
#include <sys/types.h>
#endif
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `typedef`

```
#if defined(__hpux) && !defined(HAVE_BOOL_T)
   typedef int bool;
#  define false 0
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `types`

```
#ifdef HAVE_SYS_TYPES_H
#include <sys/types.h>
#endif
```

[↑ Back to docs](curl_setup_once_h_docs.md)


## U

### `USE_LWIPSOCK`

```
#  define sclose(x)  close_s((x))
#elif defined(USE_LWIPSOCK)
#  define sclose(x)  lwip_close((x))
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `USE_SCHANNEL`

```

#ifdef USE_SCHANNEL
/* Must set this before <schannel.h> is included directly or indirectly by
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `USE_WINSOCK`

```

#ifdef USE_WINSOCK
#define SOCKERRNO         ((int)WSAGetLastError())
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `USE_WOLFSSL`

```

#ifdef USE_WOLFSSL
#include <stdint.h>
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `Use`

```
/*
 * Use a define to let 'true' and 'false' use those enums. There
 * are currently no use of true and false in libcurl proper, but
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `undef`

```
#      define OLD_APP32_64BIT_OFF_T _APP32_64BIT_OFF_T
#      undef _APP32_64BIT_OFF_T
#    else
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `unistd`

```
#ifdef HAVE_UNISTD_H
#include <unistd.h>
#endif
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `unsigned`

```
#else
typedef unsigned int bit;
#define BIT(x) bit x:1
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `used`

```
 * HAVE_RECV is defined if you have a function named recv()
 * which is used to read incoming data from sockets. If your
 * function has another name ...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `uses`

```
 * On non-C99 platforms there is no bool, so define an enum for that.
 * On C99 platforms 'false' and 'true' also exist. Enum uses a
 * global namespa...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `using`

```
 * Macro SOCKERRNO / SET_SOCKERRNO() returns / sets the *socket-related* errno
 * (or equivalent) on this platform to hide platform details to code us...
```

[↑ Back to docs](curl_setup_once_h_docs.md)


## V

### `var`

```
 * We use this ZERO_NULL to avoid picky compiler warnings,
 * when assigning a NULL pointer to a function pointer var.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `version`

```
/*
 * Stack-independent version of fcntl() on sockets:
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAEADDRINUSE`

```
#undef  EADDRINUSE       /* override definition in errno.h */
#define EADDRINUSE       WSAEADDRINUSE
#undef  EADDRNOTAVAIL    /* override definition i...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAEADDRNOTAVAIL`

```
#undef  EADDRNOTAVAIL    /* override definition in errno.h */
#define EADDRNOTAVAIL    WSAEADDRNOTAVAIL
#undef  ENETDOWN         /* override definitio...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAEAFNOSUPPORT`

```
#undef  EAFNOSUPPORT     /* override definition in errno.h */
#define EAFNOSUPPORT     WSAEAFNOSUPPORT
#undef  EADDRINUSE       /* override definition...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAEALREADY`

```
#undef  EALREADY         /* override definition in errno.h */
#define EALREADY         WSAEALREADY
#undef  ENOTSOCK         /* override definition in ...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAEBADF`

```
#undef  EBADF            /* override definition in errno.h */
#define EBADF            WSAEBADF
#undef  EINTR            /* override definition in err...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAECONNABORTED`

```
#undef  ECONNABORTED     /* override definition in errno.h */
#define ECONNABORTED     WSAECONNABORTED
#undef  ECONNRESET       /* override definition...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAECONNREFUSED`

```
#undef  ECONNREFUSED     /* override definition in errno.h */
#define ECONNREFUSED     WSAECONNREFUSED
#undef  ELOOP            /* override definition...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAECONNRESET`

```
#undef  ECONNRESET       /* override definition in errno.h */
#define ECONNRESET       WSAECONNRESET
#undef  ENOBUFS          /* override definition i...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAEDESTADDRREQ`

```
#undef  EDESTADDRREQ     /* override definition in errno.h */
#define EDESTADDRREQ     WSAEDESTADDRREQ
#undef  EMSGSIZE         /* override definition...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAEDQUOT`

```
#define EUSERS           WSAEUSERS
#define EDQUOT           WSAEDQUOT
#define ESTALE           WSAESTALE
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAEHOSTDOWN`

```
#endif
#define EHOSTDOWN        WSAEHOSTDOWN
#undef  EHOSTUNREACH     /* override definition in errno.h */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAEHOSTUNREACH`

```
#undef  EHOSTUNREACH     /* override definition in errno.h */
#define EHOSTUNREACH     WSAEHOSTUNREACH
#ifndef ENOTEMPTY        /* possible previous d...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAEINPROGRESS`

```
#undef  EINPROGRESS      /* override definition in errno.h */
#define EINPROGRESS      WSAEINPROGRESS
#undef  EALREADY         /* override definition ...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAEINTR`

```
#undef  EINTR            /* override definition in errno.h */
#define EINTR            WSAEINTR
#undef  EINVAL           /* override definition in err...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAEINVAL`

```
#undef  EINVAL           /* override definition in errno.h */
#define EINVAL           WSAEINVAL
#undef  EWOULDBLOCK      /* override definition in er...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAEISCONN`

```
#undef  EISCONN          /* override definition in errno.h */
#define EISCONN          WSAEISCONN
#undef  ENOTCONN         /* override definition in e...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAELOOP`

```
#undef  ELOOP            /* override definition in errno.h */
#define ELOOP            WSAELOOP
#ifndef ENAMETOOLONG     /* possible previous definiti...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAEMSGSIZE`

```
#undef  EMSGSIZE         /* override definition in errno.h */
#define EMSGSIZE         WSAEMSGSIZE
#undef  EPROTOTYPE       /* override definition in ...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAENAMETOOLONG`

```
#ifndef ENAMETOOLONG     /* possible previous definition in errno.h */
#define ENAMETOOLONG     WSAENAMETOOLONG
#endif
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAENETDOWN`

```
#undef  ENETDOWN         /* override definition in errno.h */
#define ENETDOWN         WSAENETDOWN
#undef  ENETUNREACH      /* override definition in ...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAENETRESET`

```
#undef  ENETRESET        /* override definition in errno.h */
#define ENETRESET        WSAENETRESET
#undef  ECONNABORTED     /* override definition in...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAENETUNREACH`

```
#undef  ENETUNREACH      /* override definition in errno.h */
#define ENETUNREACH      WSAENETUNREACH
#undef  ENETRESET        /* override definition ...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAENOBUFS`

```
#undef  ENOBUFS          /* override definition in errno.h */
#define ENOBUFS          WSAENOBUFS
#undef  EISCONN          /* override definition in e...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAENOPROTOOPT`

```
#undef  ENOPROTOOPT      /* override definition in errno.h */
#define ENOPROTOOPT      WSAENOPROTOOPT
#undef  EPROTONOSUPPORT  /* override definition ...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAENOTCONN`

```
#undef  ENOTCONN         /* override definition in errno.h */
#define ENOTCONN         WSAENOTCONN
#define ESHUTDOWN        WSAESHUTDOWN
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAENOTEMPTY`

```
#ifndef ENOTEMPTY        /* possible previous definition in errno.h */
#define ENOTEMPTY        WSAENOTEMPTY
#endif
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAENOTSOCK`

```
#undef  ENOTSOCK         /* override definition in errno.h */
#define ENOTSOCK         WSAENOTSOCK
#undef  EDESTADDRREQ     /* override definition in ...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAEOPNOTSUPP`

```
#undef  EOPNOTSUPP       /* override definition in errno.h */
#define EOPNOTSUPP       WSAEOPNOTSUPP
#define EPFNOSUPPORT     WSAEPFNOSUPPORT
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAEPFNOSUPPORT`

```
#define EOPNOTSUPP       WSAEOPNOTSUPP
#define EPFNOSUPPORT     WSAEPFNOSUPPORT
#undef  EAFNOSUPPORT     /* override definition in errno.h */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAEPROCLIM`

```
#endif
#define EPROCLIM         WSAEPROCLIM
#define EUSERS           WSAEUSERS
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAEPROTONOSUPPORT`

```
#undef  EPROTONOSUPPORT  /* override definition in errno.h */
#define EPROTONOSUPPORT  WSAEPROTONOSUPPORT
#define ESOCKTNOSUPPORT  WSAESOCKTNOSUPPORT
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAEPROTOTYPE`

```
#undef  EPROTOTYPE       /* override definition in errno.h */
#define EPROTOTYPE       WSAEPROTOTYPE
#undef  ENOPROTOOPT      /* override definition i...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAEREMOTE`

```
#define ESTALE           WSAESTALE
#define EREMOTE          WSAEREMOTE
#endif
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAESHUTDOWN`

```
#define ENOTCONN         WSAENOTCONN
#define ESHUTDOWN        WSAESHUTDOWN
#define ETOOMANYREFS     WSAETOOMANYREFS
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAESOCKTNOSUPPORT`

```
#define EPROTONOSUPPORT  WSAEPROTONOSUPPORT
#define ESOCKTNOSUPPORT  WSAESOCKTNOSUPPORT
#undef  EOPNOTSUPP       /* override definition in errno.h */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAESTALE`

```
#define EDQUOT           WSAEDQUOT
#define ESTALE           WSAESTALE
#define EREMOTE          WSAEREMOTE
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAETIMEDOUT`

```
#undef  ETIMEDOUT        /* override definition in errno.h */
#define ETIMEDOUT        WSAETIMEDOUT
#undef  ECONNREFUSED     /* override definition in...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAETOOMANYREFS`

```
#define ESHUTDOWN        WSAESHUTDOWN
#define ETOOMANYREFS     WSAETOOMANYREFS
#undef  ETIMEDOUT        /* override definition in errno.h */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAEUSERS`

```
#define EPROCLIM         WSAEPROCLIM
#define EUSERS           WSAEUSERS
#define EDQUOT           WSAEDQUOT
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAEWOULDBLOCK`

```
#undef  EWOULDBLOCK      /* override definition in errno.h */
#define EWOULDBLOCK      WSAEWOULDBLOCK
#undef  EINPROGRESS      /* override definition ...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSAGetLastError`

```
#ifdef USE_WINSOCK
#define SOCKERRNO         ((int)WSAGetLastError())
#define SET_SOCKERRNO(x)  (WSASetLastError((int)(x)))
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `WSASetLastError`

```
#define SOCKERRNO         ((int)WSAGetLastError())
#define SET_SOCKERRNO(x)  (WSASetLastError((int)(x)))
#else
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `Windows`

```
/* Must set this before <schannel.h> is included directly or indirectly by
   another Windows header. */
#  define SCHANNEL_USE_BLACKLISTS 1
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `Winsock`

```
/*
 * Portable error number symbolic names defined to Winsock error codes.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `With`

```
/*
 * Redefine TRUE and FALSE too, to catch current use. With this
 * change, 'bool found = 1' will give a warning on MIPSPro, but
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `warning`

```
 * Redefine TRUE and FALSE too, to catch current use. With this
 * change, 'bool found = 1' will give a warning on MIPSPro, but
 * 'bool found = TRUE'...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `warnings`

```
/*
 * We use this ZERO_NULL to avoid picky compiler warnings,
 * when assigning a NULL pointer to a function pointer var.
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `wchar_t`

```
#elif defined(_UNICODE)
#define argv_item_t wchar_t *
#else
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `when`

```
 * We use this ZERO_NULL to avoid picky compiler warnings,
 * when assigning a NULL pointer to a function pointer var.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `while`

```
#else
#define DEBUGF(x) do { } while(0)
#endif
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `will`

```
 * are currently no use of true and false in libcurl proper, but
 * there are some in the examples. This will cater for any later
 * code happening to...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `with`

```
/*
 * 'bool' stuff compatible with HP-UX headers.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `write`

```
 * HAVE_SEND is defined if you have a function named send()
 * which is used to write outgoing data on a connected socket.
 * If yours has another nam...
```

[↑ Back to docs](curl_setup_once_h_docs.md)


## X

### `Xlc`

```
 * 'bool found = TRUE' will not. Change tested on IRIX/MIPSPro,
 * AIX 5.1/Xlc, Tru64 5.1/cc, w/make test too.
 */
```

[↑ Back to docs](curl_setup_once_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `your`

```
 * HAVE_RECV is defined if you have a function named recv()
 * which is used to read incoming data from sockets. If your
 * function has another name ...
```

[↑ Back to docs](curl_setup_once_h_docs.md)

### `yours`

```
 * which is used to write outgoing data on a connected socket.
 * If yours has another name then do not define HAVE_SEND.
 *
```

[↑ Back to docs](curl_setup_once_h_docs.md)


## Z

### `ZERO_NULL`

```
/*
 * We use this ZERO_NULL to avoid picky compiler warnings,
 * when assigning a NULL pointer to a function pointer var.
```

[↑ Back to docs](curl_setup_once_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
