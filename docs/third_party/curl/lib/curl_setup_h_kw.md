# Keywords Index: curl_setup.h

**Source:** `third_party/curl/lib/curl_setup.h`
**Total Keywords:** 500

---


## A

### `ADDRESS_FAMILY`

```
#    define CURL_SA_FAMILY_T sa_family_t
#  elif defined(HAVE_ADDRESS_FAMILY)
#    define CURL_SA_FAMILY_T ADDRESS_FAMILY
```

[↑ Back to docs](curl_setup_h_docs.md)

### `AIX`

```
/*
 * AIX 4.3 and newer needs _THREAD_SAFE defined to build
 * proper reentrant code. Others may also need it.
```

[↑ Back to docs](curl_setup_h_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_setup_h_docs.md)

### `APIs`

```
/* Detect Windows App environment which has a restricted access
 * to the Win32 APIs. */
# if (defined(_WIN32_WINNT) && (_WIN32_WINNT >= 0x0602)) || \
```

[↑ Back to docs](curl_setup_h_docs.md)

### `ASCII`

```
   so always use the local one on this platform. E.g. the mingw-w64
   implementation can return wrong results for non-ASCII inputs. */
#if defined(HA...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Android`

```

/* Some versions of the Android SDK is missing the declaration */
#if defined(HAVE_GETPWUID_R) && defined(HAVE_DECL_GETPWUID_R_MISSING)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `App`

```
   that started advertising the `availability` attribute, which then gets used
   by Apple SDK, but, in a way incompatible with gcc, resulting in a mi...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Apple`

```
   that started advertising the `availability` attribute, which then gets used
   by Apple SDK, but, in a way incompatible with gcc, resulting in a mi...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `AppleIDN`

```
#if defined(USE_LIBIDN2) && (defined(USE_WIN32_IDN) || defined(USE_APPLE_IDN))
#error "libidn2 cannot be enabled with WinIDN or AppleIDN, choose one."...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Arg`

```
/*
 * Arg 2 type for gethostname in case it has not been defined in config file.
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `access`

```
#  endif
/* Detect Windows App environment which has a restricted access
 * to the Win32 APIs. */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `address`

```
/*
 * Use getaddrinfo to resolve the IPv4 address literal. If the current network
 * interface does not support IPv4, but supports IPv6, NAT64, and DN...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `advertising`

```
/* Workaround for Homebrew gcc 12.4.0, 13.3.0, 14.1.0 and newer (as of 14.1.0)
   that started advertising the `availability` attribute, which then ge...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `affected`

```
   Later versions fixed it by predefining these target macros, avoiding the
   faulty dynamic detection. gcc is not affected (for now) because it lack...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `afunix`

```
#  if !defined(UNIX_PATH_MAX)
     /* Replicating logic present in afunix.h
        (distributed with newer Windows 10 SDK versions only) */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `aligned`

```

/* Certain Windows implementations are not aligned with what curl expects,
   so always use the local one on this platform. E.g. the mingw-w64
```

[↑ Back to docs](curl_setup_h_docs.md)

### `all`

```
   faulty dynamic detection. gcc is not affected (for now) because it lacks
   the necessary dynamic detection features, so the SDK falls back to
   a...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `allowing`

```
 * format. Use this format, so that is matches the GNU format attribute we
 * use with the mingw compiler, allowing it to verify them at compile-time....
```

[↑ Back to docs](curl_setup_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_setup_h_docs.md)

### `always`

```
/* Certain Windows implementations are not aligned with what curl expects,
   so always use the local one on this platform. E.g. the mingw-w64
   impl...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `amigaos`

```
#ifdef __AMIGA__
#  include "config-amigaos.h"
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_setup_h_docs.md)

### `any`

```
 * warnings and macro clashes.
 * Make sure to define this macro before including any Windows headers.
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `appear`

```
 * Tru64 needs _REENTRANT set for a few function prototypes and
 * things to appear in the system header files. Unixware needs it
 * to build proper r...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `application`

```

/* In Windows the default file mode is text but an application can override it.
Therefore we specify it explicitly. https://github.com/curl/curl/pull...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `appropriate`

```
/* behavior or generated code characteristics must be done here,   */
/* as appropriate, before any system header file is included. It is */
/* also p...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_setup_h_docs.md)

### `arg`

```
#include <sys/types.h>
#include <TargetConditionals.h>
/* Fixup faulty target macro initialization in macOS SDK since v14.4 (as of
```

[↑ Back to docs](curl_setup_h_docs.md)

### `argument`

```
   the string literal in one go, useful for functions that take "string,len"
   as their argument */
#define STRCONST(x) x,sizeof(x)-1
```

[↑ Back to docs](curl_setup_h_docs.md)

### `arpa`

```
/*
 * In clib2 arpa/inet.h warns that some prototypes may clash
 * with bsdsocket.library. This avoids the definition of those.
```

[↑ Back to docs](curl_setup_h_docs.md)

### `assert`

```
#include <stdio.h>
#include <assert.h>

```

[↑ Back to docs](curl_setup_h_docs.md)

### `assume`

```
#ifndef SIZEOF_TIME_T
/* assume default size of time_t to be 32 bits */
#define SIZEOF_TIME_T 4
```

[↑ Back to docs](curl_setup_h_docs.md)

### `assumed`

```
#if defined(inline)
  /* 'inline' is defined as macro and assumed to be correct */
  /* No need for 'inline' replacement */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `attribute`

```
/* Workaround for Homebrew gcc 12.4.0, 13.3.0, 14.1.0 and newer (as of 14.1.0)
   that started advertising the `availability` attribute, which then ge...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `attributes`

```
   errors inside SDK headers, e.g.:
     error: attributes should be specified before the declarator in a function
            definition
```

[↑ Back to docs](curl_setup_h_docs.md)

### `availability`

```
/* Workaround for Homebrew gcc 12.4.0, 13.3.0, 14.1.0 and newer (as of 14.1.0)
   that started advertising the `availability` attribute, which then ge...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_setup_h_docs.md)

### `avoid`

```
   missing declarations. It happens when using mainline llvm older than v18.
   Later versions fixed it by predefining these target macros, avoiding t...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `avoiding`

```
   missing declarations. It happens when using mainline llvm older than v18.
   Later versions fixed it by predefining these target macros, avoiding t...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `avoids`

```
 * In clib2 arpa/inet.h warns that some prototypes may clash
 * with bsdsocket.library. This avoids the definition of those.
 */
```

[↑ Back to docs](curl_setup_h_docs.md)


## B

### `BUILDING_LIBCURL`

```

#if defined(BUILDING_LIBCURL) && !defined(CURL_NO_OLDIES)
#define CURL_NO_OLDIES
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Below`

```

/* Below we define some functions. They should

```

[↑ Back to docs](curl_setup_h_docs.md)

### `back`

```
   faulty dynamic detection. gcc is not affected (for now) because it lacks
   the necessary dynamic detection features, so the SDK falls back to
   a...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `based`

```

/* based on logic in "curl/mprintf.h" */

```

[↑ Back to docs](curl_setup_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_setup_h_docs.md)

### `because`

```
   Later versions fixed it by predefining these target macros, avoiding the
   faulty dynamic detection. gcc is not affected (for now) because it lack...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `been`

```

/* FIXME: Delete this once the warnings have been fixed. */
#if !defined(CURL_WARN_SIGN_CONVERSION)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `before`

```
   errors inside SDK headers, e.g.:
     error: attributes should be specified before the declarator in a function
            definition
```

[↑ Back to docs](curl_setup_h_docs.md)

### `behavior`

```
/* Definition of preprocessor macros/symbols which modify compiler  */
/* behavior or generated code characteristics must be done here,   */
/* as app...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `being`

```
#  define CURLRES_ARES
/* now undef the stock libc functions just to avoid them being used */
#  undef HAVE_GETADDRINFO
```

[↑ Back to docs](curl_setup_h_docs.md)

### `beta`

```
/* Fixup faulty target macro initialization in macOS SDK since v14.4 (as of
   15.0 beta). The SDK target detection in `TargetConditionals.h` correctl...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `beyond`

```
/*  If you need to include a system header file for your platform,  */
/*  please, do it beyond the point further indicated in this file.  */
/* =====...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `bit`

```
# if ! defined __LP64
#  include <floss.h> /* FLOSS is only used for 32-bit builds. */
# endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `bits`

```
#ifndef SIZEOF_TIME_T
/* assume default size of time_t to be 32 bits */
#define SIZEOF_TIME_T 4
```

[↑ Back to docs](curl_setup_h_docs.md)

### `both`

```
   the necessary dynamic detection features, so the SDK falls back to
   a codepath that sets both the old and new macro to 1. */
#if defined(TARGET_O...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `broken`

```
#elif defined(USE_IPV6) && (defined(_WIN32) || defined(__CYGWIN__))
/* assume on Windows that IPv6 without getaddrinfo is a broken build */
#  error "...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `bsdsocket`

```
#    define CURLRES_AMIGA
     /* getaddrinfo() currently crashes bsdsocket.library, so disable */
#    undef HAVE_GETADDRINFO
```

[↑ Back to docs](curl_setup_h_docs.md)

### `buf`

```
   int curlx_win32_open(const char *filename, int oflag, ...);
   int curlx_win32_stat(const char *path, struct_stat *buffer);
   FILE *curlx_win32_fo...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `buffer`

```
   int curlx_win32_open(const char *filename, int oflag, ...);
   int curlx_win32_stat(const char *path, struct_stat *buffer);
   FILE *curlx_win32_fo...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `buflen`

```
int getpwuid_r(uid_t uid, struct passwd *pwd, char *buf,
               size_t buflen, struct passwd **result);
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `build`

```
   continues to set it to a default value of 0. Other parts of the SDK still
   rely on the old name, and with this inconsistency our builds fail due ...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `builds`

```
   continues to set it to a default value of 0. Other parts of the SDK still
   rely on the old name, and with this inconsistency our builds fail due ...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `built`

```
   Followed by missing declarations.
   Fix it by overriding the built-in feature-check macro used by the headers
   to enable the problematic attribu...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `byte`

```
#    endif
#    ifdef byte
#      undef byte
```

[↑ Back to docs](curl_setup_h_docs.md)


## C

### `C99`

```
#elif defined(__STDC_VERSION__) && __STDC_VERSION__ >= 199901
  /* C99 (and later) supports 'inline' keyword */
  /* No need for 'inline' replacement ...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CRLF`

```
other Cygwin utilities. For read we want to handle input that may have line
endings either CRLF or LF so 't' is appropriate.
*/
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL`

```
#ifndef HEADER_CURL_SETUP_H
#define HEADER_CURL_SETUP_H
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURLMAX`

```
   We prefix with CURL to prevent name collisions. */
#define CURLMAX(x,y) ((x)>(y)?(x):(y))
#define CURLMIN(x,y) ((x)<(y)?(x):(y))
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURLMIN`

```
#define CURLMAX(x,y) ((x)>(y)?(x):(y))
#define CURLMIN(x,y) ((x)<(y)?(x):(y))

```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURLOPT_CAINFO`

```
#ifdef CURL_WANTS_CA_BUNDLE_ENV
#error "No longer supported. Set CURLOPT_CAINFO at runtime instead."
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURLRES_`

```
     /* use our own resolver which uses runtime feature detection */
#    define CURLRES_AMIGA
     /* getaddrinfo() currently crashes bsdsocket.libra...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURLRES_AMIGA`

```
     /* use our own resolver which uses runtime feature detection */
#    define CURLRES_AMIGA
     /* getaddrinfo() currently crashes bsdsocket.libra...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURLRES_ARES`

```
#  define CURLRES_ASYNCH
#  define CURLRES_ARES
/* now undef the stock libc functions just to avoid them being used */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURLRES_ASYNCH`

```
#ifdef USE_ARES
#  define CURLRES_ASYNCH
#  define CURLRES_ARES
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURLRES_IPV4`

```
#else
#  define CURLRES_IPV4
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURLRES_IPV6`

```
#if defined(USE_IPV6) && defined(HAVE_GETADDRINFO)
#  define CURLRES_IPV6
#elif defined(USE_IPV6) && (defined(_WIN32) || defined(__CYGWIN__))
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURLRES_SYNCH`

```
#else
#  define CURLRES_SYNCH
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURLRES_THREADED`

```
#  define CURLRES_ASYNCH
#  define CURLRES_THREADED
#else
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_CONC_MACROS`

```
 */
#define CURL_CONC_MACROS_(A,B) A ## B
#define CURL_CONC_MACROS(A,B) CURL_CONC_MACROS_(A,B)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_CONC_MACROS_`

```
 */
#define CURL_CONC_MACROS_(A,B) A ## B
#define CURL_CONC_MACROS(A,B) CURL_CONC_MACROS_(A,B)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_ALTSVC`

```
#if defined(CURL_DISABLE_HTTP)
#  define CURL_DISABLE_ALTSVC 1
#  define CURL_DISABLE_COOKIES 1
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_AWS`

```
#  define CURL_DISABLE_BEARER_AUTH 1
#  define CURL_DISABLE_AWS 1
#  define CURL_DISABLE_DOH 1
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_BASIC_AUTH`

```
#  define CURL_DISABLE_COOKIES 1
#  define CURL_DISABLE_BASIC_AUTH 1
#  define CURL_DISABLE_BEARER_AUTH 1
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_BEARER_AUTH`

```
#  define CURL_DISABLE_BASIC_AUTH 1
#  define CURL_DISABLE_BEARER_AUTH 1
#  define CURL_DISABLE_AWS 1
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_COOKIES`

```
#  define CURL_DISABLE_ALTSVC 1
#  define CURL_DISABLE_COOKIES 1
#  define CURL_DISABLE_BASIC_AUTH 1
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_DICT`

```
#ifdef HTTP_ONLY
#  ifndef CURL_DISABLE_DICT
#    define CURL_DISABLE_DICT
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_DOH`

```
#  define CURL_DISABLE_AWS 1
#  define CURL_DISABLE_DOH 1
#  define CURL_DISABLE_FORM_API 1
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_FILE`

```
#  endif
#  ifndef CURL_DISABLE_FILE
#    define CURL_DISABLE_FILE
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_FORM_API`

```
#  define CURL_DISABLE_DOH 1
#  define CURL_DISABLE_FORM_API 1
#  define CURL_DISABLE_HEADERS_API 1
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_FTP`

```
#  endif
#  ifndef CURL_DISABLE_FTP
#    define CURL_DISABLE_FTP
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_GOPHER`

```
#  endif
#  ifndef CURL_DISABLE_GOPHER
#    define CURL_DISABLE_GOPHER
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_HEADERS_API`

```
#  define CURL_DISABLE_FORM_API 1
#  define CURL_DISABLE_HEADERS_API 1
#  define CURL_DISABLE_HSTS 1
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_HSTS`

```
#  define CURL_DISABLE_HEADERS_API 1
#  define CURL_DISABLE_HSTS 1
#  define CURL_DISABLE_HTTP_AUTH 1
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_HTTP`

```

#if defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_RTSP)
#  define CURL_DISABLE_RTSP
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_HTTP_AUTH`

```
#  define CURL_DISABLE_HSTS 1
#  define CURL_DISABLE_HTTP_AUTH 1
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_IMAP`

```
#  endif
#  ifndef CURL_DISABLE_IMAP
#    define CURL_DISABLE_IMAP
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_KERBEROS_AUTH`

```
/* Single point where USE_KERBEROS5 definition might be defined */
#if !defined(CURL_DISABLE_KERBEROS_AUTH) && \
    (defined(HAVE_GSSAPI) || defined(...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_LDAP`

```
#  endif
#  ifndef CURL_DISABLE_LDAP
#    define CURL_DISABLE_LDAP
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_LDAPS`

```
#  endif
#  ifndef CURL_DISABLE_LDAPS
#    define CURL_DISABLE_LDAPS
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_MQTT`

```
#  endif
#  ifndef CURL_DISABLE_MQTT
#    define CURL_DISABLE_MQTT
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_NEGOTIATE_AUTH`

```
/* Single point where USE_SPNEGO definition might be defined */
#if !defined(CURL_DISABLE_NEGOTIATE_AUTH) && \
    (defined(HAVE_GSSAPI) || defined(US...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_NTLM`

```
/* Single point where USE_NTLM definition might be defined */
#if !defined(CURL_DISABLE_NTLM)
#  if defined(USE_OPENSSL) || defined(USE_MBEDTLS) ||   ...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_POP3`

```
#  endif
#  ifndef CURL_DISABLE_POP3
#    define CURL_DISABLE_POP3
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_RTSP`

```
#  endif
#  ifndef CURL_DISABLE_RTSP
#    define CURL_DISABLE_RTSP
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_SMB`

```
#  endif
#  ifndef CURL_DISABLE_SMB
#    define CURL_DISABLE_SMB
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_SMTP`

```
#  endif
#  ifndef CURL_DISABLE_SMTP
#    define CURL_DISABLE_SMTP
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_TELNET`

```
#  endif
#  ifndef CURL_DISABLE_TELNET
#    define CURL_DISABLE_TELNET
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_DISABLE_TFTP`

```
#  endif
#  ifndef CURL_DISABLE_TFTP
#    define CURL_DISABLE_TFTP
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
#ifdef  __MINGW32__
#  undef CURL_FORMAT_CURL_OFF_T
#  undef CURL_FORMAT_CURL_OFF_TU
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_FORMAT_CURL_OFF_TU`

```
#  undef CURL_FORMAT_CURL_OFF_T
#  undef CURL_FORMAT_CURL_OFF_TU
#  define CURL_FORMAT_CURL_OFF_T   "lld"
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_FORMAT_SOCKET_T`

```
#if SIZEOF_CURL_SOCKET_T < 8
#  define CURL_FORMAT_SOCKET_T "d"
#elif defined(__MINGW32__)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_MACOS_CALL_COPYPROXIES`

```
     defined(USE_IPV6)
#    define CURL_MACOS_CALL_COPYPROXIES 1
#  endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_NORETURN`

```

#if !defined(CURL_NORETURN)
#if (defined(__GNUC__) && (__GNUC__ >= 3)) || defined(__clang__) || \
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_NO_FMT_CHECKS`

```
  defined(__STDC_VERSION__) && (__STDC_VERSION__ >= 199901L) &&         \
  !defined(CURL_NO_FMT_CHECKS)
#if defined(__MINGW32__) && !defined(__clang_...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_NO_OLDIES`

```

#if defined(BUILDING_LIBCURL) && !defined(CURL_NO_OLDIES)
#define CURL_NO_OLDIES
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_OFF_T_C`

```
   /* assume SIZEOF_CURL_OFF_T == 8 */
#  define CURL_OFF_T_MAX CURL_OFF_T_C(0x7FFFFFFFFFFFFFFF)
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_OFF_T_MAX`

```
   /* assume SIZEOF_CURL_OFF_T == 8 */
#  define CURL_OFF_T_MAX CURL_OFF_T_C(0x7FFFFFFFFFFFFFFF)
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_OFF_T_MIN`

```
#endif
#define CURL_OFF_T_MIN (-CURL_OFF_T_MAX - CURL_OFF_T_C(1))

```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_PRINTF`

```
#if defined(__MINGW32__) && !defined(__clang__)
#define CURL_PRINTF(fmt, arg) \
  __attribute__((format(gnu_printf, fmt, arg)))
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_PRId64`

```
#  define CURL_UINT64_C(val)  CURL_CONC_MACROS(val,CURL_UINT64_SUFFIX)
# define CURL_PRId64  CURL_FORMAT_CURL_OFF_T
# define CURL_PRIu64  CURL_FORMAT_...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_PRIu64`

```
# define CURL_PRId64  CURL_FORMAT_CURL_OFF_T
# define CURL_PRIu64  CURL_FORMAT_CURL_OFF_TU
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_SA_FAMILY_T`

```
/* for systems that do not detect this in configure */
#ifndef CURL_SA_FAMILY_T
#  if defined(HAVE_SA_FAMILY_T)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_SUFFIX_CURL_OFF_TU`

```
  typedef CURL_TYPEOF_CURL_OFF_T  curl_int64_t;
#  ifndef CURL_SUFFIX_CURL_OFF_TU
#    error "CURL_SUFFIX_CURL_OFF_TU must be defined"
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_TYPEOF_CURL_OFF_T`

```
#else
  typedef unsigned CURL_TYPEOF_CURL_OFF_T curl_uint64_t;
  typedef CURL_TYPEOF_CURL_OFF_T  curl_int64_t;
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_UINT64_C`

```
#  define CURL_UINT64_SUFFIX  CURL_SUFFIX_CURL_OFF_TU
#  define CURL_UINT64_C(val)  CURL_CONC_MACROS(val,CURL_UINT64_SUFFIX)
# define CURL_PRId64  CUR...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_UINT64_SUFFIX`

```
#  endif
#  define CURL_UINT64_SUFFIX  CURL_SUFFIX_CURL_OFF_TU
#  define CURL_UINT64_C(val)  CURL_CONC_MACROS(val,CURL_UINT64_SUFFIX)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_WANTS_CA_BUNDLE_ENV`

```

#ifdef CURL_WANTS_CA_BUNDLE_ENV
#error "No longer supported. Set CURLOPT_CAINFO at runtime instead."
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_WARN_SIGN_CONVERSION`

```
/* FIXME: Delete this once the warnings have been fixed. */
#if !defined(CURL_WARN_SIGN_CONVERSION)
#ifdef __GNUC__
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_WINDOWS_APP`

```
     !WINAPI_FAMILY_PARTITION(WINAPI_PARTITION_DESKTOP)
#    define CURL_WINDOWS_APP
#  endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `CURL_WITH_MULTI_SSL`

```

#ifdef CURL_WITH_MULTI_SSL
#error "Multi-SSL combined with QUIC is not supported"
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Certain`

```

/* Certain Windows implementations are not aligned with what curl expects,
   so always use the local one on this platform. E.g. the mingw-w64
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Compatibility`

```

/* Compatibility */
#if defined(ENABLE_IPV6)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Curl`

```
#    ifdef __amigaos4__
       int Curl_amiga_select(int nfds, fd_set *readfds, fd_set *writefds,
                             fd_set *errorfds, struc...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Curl_amiga_select`

```
#    ifdef __amigaos4__
       int Curl_amiga_select(int nfds, fd_set *readfds, fd_set *writefds,
                             fd_set *errorfds, struc...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Curl_nop_stmt`

```

#ifndef Curl_nop_stmt
#  define Curl_nop_stmt do { } while(0)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Cygwin`

```
#elif defined(__CYGWIN__)
/* Cygwin has specific behavior we need to address when WIN32 is not defined.
https://cygwin.com/cygwin-ug-net/using-textbin...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `can`

```
#if defined(USE_LIBIDN2) && (defined(USE_WIN32_IDN) || defined(USE_APPLE_IDN))
#error "libidn2 cannot be enabled with WinIDN or AppleIDN, choose one."...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `cannot`

```
#if defined(USE_LIBIDN2) && (defined(USE_WIN32_IDN) || defined(USE_APPLE_IDN))
#error "libidn2 cannot be enabled with WinIDN or AppleIDN, choose one."...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `case`

```
/*
 * Default sizeof(off_t) in case it has not been defined in config file.
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `char`

```
/* Definition of preprocessor macros/symbols which modify compiler  */
/* behavior or generated code characteristics must be done here,   */
/* as app...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `characteristics`

```
/* Definition of preprocessor macros/symbols which modify compiler  */
/* behavior or generated code characteristics must be done here,   */
/* as app...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `check`

```
   Followed by missing declarations.
   Fix it by overriding the built-in feature-check macro used by the headers
   to enable the problematic attribu...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `checksrc`

```
#    define UNIX_PATH_MAX 108
     /* !checksrc! disable TYPEDEFSTRUCT 1 */
     typedef struct sockaddr_un {
```

[↑ Back to docs](curl_setup_h_docs.md)

### `choose`

```
#if defined(USE_LIBIDN2) && (defined(USE_WIN32_IDN) || defined(USE_APPLE_IDN))
#error "libidn2 cannot be enabled with WinIDN or AppleIDN, choose one."...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `clash`

```
 * Do not include unneeded stuff in Windows headers to avoid compiler
 * warnings and macro clashes.
 * Make sure to define this macro before includin...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `clashes`

```
 * Do not include unneeded stuff in Windows headers to avoid compiler
 * warnings and macro clashes.
 * Make sure to define this macro before includin...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `clib`

```
          (defined(__CLIB2__) && defined(__THREAD_SAFE)))
       /* disable threaded resolver with clib2 - requires newlib or clib-ts */
#      undef ...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `clib2`

```
          (defined(__CLIB2__) && defined(__THREAD_SAFE)))
       /* disable threaded resolver with clib2 - requires newlib or clib-ts */
#      undef ...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `close`

```
#  else
     /* use libc networking and hence close() and fnctl() */
#    undef HAVE_CLOSESOCKET_CAMEL
```

[↑ Back to docs](curl_setup_h_docs.md)

### `cmake`

```
#ifndef SIZEOF_CURL_SOCKET_T
/* configure and cmake check and set the define */
#  ifdef _WIN64
```

[↑ Back to docs](curl_setup_h_docs.md)

### `code`

```
   the necessary dynamic detection features, so the SDK falls back to
   a codepath that sets both the old and new macro to 1. */
#if defined(TARGET_O...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `codepath`

```
   the necessary dynamic detection features, so the SDK falls back to
   a codepath that sets both the old and new macro to 1. */
#if defined(TARGET_O...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `coexist`

```
#  if defined(SOCKET) || defined(USE_WINSOCK)
#    error "WinSock and lwIP TCP/IP stack definitions shall not coexist!"
#  endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `collisions`

```
/* Some convenience macros to get the larger/smaller value out of two given.
   We prefix with CURL to prevent name collisions. */
#define CURLMAX(x,y...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `com`

```
   that started advertising the `availability` attribute, which then gets used
   by Apple SDK, but, in a way incompatible with gcc, resulting in a mi...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `combined`

```
#ifdef CURL_WITH_MULTI_SSL
#error "Multi-SSL combined with QUIC is not supported"
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `compatible`

```
   that started advertising the `availability` attribute, which then gets used
   by Apple SDK, but, in a way incompatible with gcc, resulting in a mi...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `compile`

```
/*
 * Do not include unneeded stuff in Windows headers to avoid compiler
 * warnings and macro clashes.
```

[↑ Back to docs](curl_setup_h_docs.md)

### `compiled`

```
#elif defined(__cplusplus)
  /* The code is compiled with C++ compiler.
     C++ always supports 'inline'. */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `compiler`

```
/*
 * Do not include unneeded stuff in Windows headers to avoid compiler
 * warnings and macro clashes.
```

[↑ Back to docs](curl_setup_h_docs.md)

### `compilers`

```
/*
 * Provide a mechanism to silence picky compilers, such as gcc 4.6+.
 * Parameters should of course normally not be unused, but for example when
```

[↑ Back to docs](curl_setup_h_docs.md)

### `concatenate`

```

/* Helper macro to expand and concatenate two macros.
 * Direct macros concatenation does not work because macros
```

[↑ Back to docs](curl_setup_h_docs.md)

### `concatenation`

```
/* Helper macro to expand and concatenate two macros.
 * Direct macros concatenation does not work because macros
 * are not expanded before direct co...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `conditional`

```
 * Disable Visual Studio warnings:
 * 4127 "conditional expression is constant"
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `config`

```
/*
 * Include configuration script results or hand-crafted
 * configuration file for platforms which lack config tool.
```

[↑ Back to docs](curl_setup_h_docs.md)

### `configuration`

```
/*
 * Include configuration script results or hand-crafted
 * configuration file for platforms which lack config tool.
```

[↑ Back to docs](curl_setup_h_docs.md)

### `configure`

```
#ifndef SIZEOF_CURL_SOCKET_T
/* configure and cmake check and set the define */
#  ifdef _WIN64
```

[↑ Back to docs](curl_setup_h_docs.md)

### `conformant`

```

/* Solaris needs this to get a POSIX-conformant getpwuid_r */
#if defined(sun) || defined(__sun)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `const`

```
 * Disable Visual Studio warnings:
 * 4127 "conditional expression is constant"
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `constant`

```
 * Disable Visual Studio warnings:
 * 4127 "conditional expression is constant"
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `continues`

```
   detects macOS, but fails to set the macro's old name `TARGET_OS_OSX`, then
   continues to set it to a default value of 0. Other parts of the SDK s...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `convenience`

```

/* Some convenience macros to get the larger/smaller value out of two given.
   We prefix with CURL to prevent name collisions. */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `conversion`

```
#ifdef __GNUC__
#pragma GCC diagnostic ignored "-Wsign-conversion"
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_setup_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_setup_h_docs.md)

### `correct`

```
/* Fixup faulty target macro initialization in macOS SDK since v14.4 (as of
   15.0 beta). The SDK target detection in `TargetConditionals.h` correctl...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `correctly`

```
/* Fixup faulty target macro initialization in macOS SDK since v14.4 (as of
   15.0 beta). The SDK target detection in `TargetConditionals.h` correctl...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `cost`

```
/* before this point. As a result of all this we frown inclusion of */
/* system header files in our config files, avoid this at any cost. */
/* =====...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `course`

```
 * Provide a mechanism to silence picky compilers, such as gcc 4.6+.
 * Parameters should of course normally not be unused, but for example when
 * we...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `crafted`

```
/*
 * Include configuration script results or hand-crafted
 * configuration file for platforms which lack config tool.
```

[↑ Back to docs](curl_setup_h_docs.md)

### `crashes`

```
#    define CURLRES_AMIGA
     /* getaddrinfo() currently crashes bsdsocket.library, so disable */
#    undef HAVE_GETADDRINFO
```

[↑ Back to docs](curl_setup_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_setup_h_docs.md)

### `curl_config`

```

#include "curl_config.h"

```

[↑ Back to docs](curl_setup_h_docs.md)

### `curl_int64_t`

```
  typedef unsigned CURL_TYPEOF_CURL_OFF_T curl_uint64_t;
  typedef CURL_TYPEOF_CURL_OFF_T  curl_int64_t;
#  ifndef CURL_SUFFIX_CURL_OFF_TU
```

[↑ Back to docs](curl_setup_h_docs.md)

### `curl_off_t`

```
#if (SIZEOF_CURL_OFF_T < 8)
#error "too small curl_off_t"
#else
```

[↑ Back to docs](curl_setup_h_docs.md)

### `curl_pp_attribute_disabled`

```
  defined(__has_attribute)
#define availability curl_pp_attribute_disabled
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `curl_setup_once`

```
#ifndef HEADER_CURL_SETUP_ONCE_H
#include "curl_setup_once.h"
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `curl_uint64_t`

```
#else
  typedef unsigned CURL_TYPEOF_CURL_OFF_T curl_uint64_t;
  typedef CURL_TYPEOF_CURL_OFF_T  curl_int64_t;
```

[↑ Back to docs](curl_setup_h_docs.md)

### `curlx_win32_fopen`

```
#  define open                       curlx_win32_open
#  define fopen(fname,mode)          curlx_win32_fopen(fname, mode)
   int curlx_win32_open(cons...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `curlx_win32_open`

```
#  define LSEEK_ERROR                (__int64)-1
#  define open                       curlx_win32_open
#  define fopen(fname,mode)          curlx_win3...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `curlx_win32_stat`

```
#  undef  stat
#  define stat(fname,stp)            curlx_win32_stat(fname, stp)
#  define struct_stat                struct _stati64
```

[↑ Back to docs](curl_setup_h_docs.md)

### `current`

```
/*
 * Use getaddrinfo to resolve the IPv4 address literal. If the current network
 * interface does not support IPv4, but supports IPv6, NAT64, and DN...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `currently`

```
#    define CURLRES_AMIGA
     /* getaddrinfo() currently crashes bsdsocket.library, so disable */
#    undef HAVE_GETADDRINFO
```

[↑ Back to docs](curl_setup_h_docs.md)

### `cygwin`

```
/* Cygwin has specific behavior we need to address when WIN32 is not defined.
https://cygwin.com/cygwin-ug-net/using-textbinary.html
For write we want...
```

[↑ Back to docs](curl_setup_h_docs.md)


## D

### `DES`

```
#  if WINAPI_FAMILY_PARTITION(WINAPI_PARTITION_APP) &&  \
     !WINAPI_FAMILY_PARTITION(WINAPI_PARTITION_DESKTOP)
#    define CURL_WINDOWS_APP
```

[↑ Back to docs](curl_setup_h_docs.md)

### `DIR_CHAR`

```

#  define DIR_CHAR      "\\"

```

[↑ Back to docs](curl_setup_h_docs.md)

### `DNS64`

```
 * Use getaddrinfo to resolve the IPv4 address literal. If the current network
 * interface does not support IPv4, but supports IPv6, NAT64, and DNS64...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Default`

```
/*
 * Default sizeof(off_t) in case it has not been defined in config file.
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Define`

```

/* Define S_ISREG if not defined by system headers, e.g. MSVC */
#if !defined(S_ISREG) && defined(S_IFMT) && defined(S_IFREG)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Definition`

```
/* ================================================================ */
/* Definition of preprocessor macros/symbols which modify compiler  */
/* behav...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Delete`

```

/* FIXME: Delete this once the warnings have been fixed. */
#if !defined(CURL_WARN_SIGN_CONVERSION)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Detect`

```
#  endif
/* Detect Windows App environment which has a restricted access
 * to the Win32 APIs. */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Direct`

```
/* Helper macro to expand and concatenate two macros.
 * Direct macros concatenation does not work because macros
 * are not expanded before direct co...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Disable`

```
/*
 * Disable Visual Studio warnings:
 * 4127 "conditional expression is constant"
```

[↑ Back to docs](curl_setup_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_setup_h_docs.md)

### `declaration`

```
     error: expected ',' or '}' before
   Followed by missing declarations.
   Fix it by overriding the built-in feature-check macro used by the heade...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `declarations`

```
     error: expected ',' or '}' before
   Followed by missing declarations.
   Fix it by overriding the built-in feature-check macro used by the heade...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `declarator`

```
   errors inside SDK headers, e.g.:
     error: attributes should be specified before the declarator in a function
            definition
```

[↑ Back to docs](curl_setup_h_docs.md)

### `default`

```

/* Set default _WIN32_WINNT */
#ifdef __MINGW32__
```

[↑ Back to docs](curl_setup_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_SETUP_H
#define HEADER_CURL_SETUP_H
/***************************************************************************
```

[↑ Back to docs](curl_setup_h_docs.md)

### `defined`

```

#if defined(BUILDING_LIBCURL) && !defined(CURL_NO_OLDIES)
#define CURL_NO_OLDIES
```

[↑ Back to docs](curl_setup_h_docs.md)

### `defines`

```
   4. set the SIGALRM signal timeout
   5. set dir/file naming defines
   */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `definition`

```
     error: attributes should be specified before the declarator in a function
            definition
     error: expected ',' or '}' before
```

[↑ Back to docs](curl_setup_h_docs.md)

### `definitions`

```
/*
 * Mutually exclusive CURLRES_* definitions.
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `delim`

```
     /* Minix 3 versions up to at least 3.1.3 are missing these prototypes */
     extern char *strtok_r(char *s, const char *delim, char **last);
   ...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `deprecated`

```

/* OpenSSLv3 marks DES, MD5 and ENGINE functions deprecated but we have no
   replacements (yet) so tell the compiler to not warn for them. */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_setup_h_docs.md)

### `desired`

```
/*
 * Disable other protocols when http is the only one desired.
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `detect`

```
/* Fixup faulty target macro initialization in macOS SDK since v14.4 (as of
   15.0 beta). The SDK target detection in `TargetConditionals.h` correctl...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `detection`

```
/* Fixup faulty target macro initialization in macOS SDK since v14.4 (as of
   15.0 beta). The SDK target detection in `TargetConditionals.h` correctl...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `detects`

```
   15.0 beta). The SDK target detection in `TargetConditionals.h` correctly
   detects macOS, but fails to set the macro's old name `TARGET_OS_OSX`, t...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `diagnostic`

```
#ifdef __GNUC__
#pragma GCC diagnostic ignored "-Wsign-conversion"
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `dir`

```
 * Direct macros concatenation does not work because macros
 * are not expanded before direct concatenation.
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `direct`

```
 * Direct macros concatenation does not work because macros
 * are not expanded before direct concatenation.
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `directly`

```
    (!defined(__amigaos4__) || defined(USE_AMISSL))
     /* use bsdsocket.library directly, instead of libc networking functions */
#    define _SYS_M...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `disable`

```
  defined(__has_attribute)
#define availability curl_pp_attribute_disabled
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `disabled`

```
  defined(__has_attribute)
#define availability curl_pp_attribute_disabled
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_setup_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_setup_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_setup_h_docs.md)

### `does`

```
/* Helper macro to expand and concatenate two macros.
 * Direct macros concatenation does not work because macros
 * are not expanded before direct co...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `done`

```
/* Definition of preprocessor macros/symbols which modify compiler  */
/* behavior or generated code characteristics must be done here,   */
/* as app...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `dos`

```
#ifdef MSDOS
#  include "config-dos.h"
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `due`

```
   continues to set it to a default value of 0. Other parts of the SDK still
   rely on the old name, and with this inconsistency our builds fail due ...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `dynamic`

```
   Later versions fixed it by predefining these target macros, avoiding the
   faulty dynamic detection. gcc is not affected (for now) because it lack...
```

[↑ Back to docs](curl_setup_h_docs.md)


## E

### `ENABLE_IPV6`

```
/* Compatibility */
#if defined(ENABLE_IPV6)
#  define USE_IPV6 1
```

[↑ Back to docs](curl_setup_h_docs.md)

### `ENGINE`

```

/* OpenSSLv3 marks DES, MD5 and ENGINE functions deprecated but we have no
   replacements (yet) so tell the compiler to not warn for them. */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Ensure`

```
/*
 * Ensure that Winsock and lwIP TCP/IP stacks are not mixed.
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `earlier`

```

/* Workaround for mainline llvm v16 and earlier missing a built-in macro
   expected by macOS SDK v14 / Xcode v15 (2023) and newer.
```

[↑ Back to docs](curl_setup_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_setup_h_docs.md)

### `elif`

```
#  define CURL_FORMAT_SOCKET_T "d"
#elif defined(__MINGW32__)
#  define CURL_FORMAT_SOCKET_T "zd"
```

[↑ Back to docs](curl_setup_h_docs.md)

### `else`

```

#else /* HAVE_CONFIG_H */

```

[↑ Back to docs](curl_setup_h_docs.md)

### `empty`

```
  /* Probably 'inline' is not supported by compiler.
     Define to the empty string to be on the safe side. */
#  define inline /* empty */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `enable`

```
   Fix it by overriding the built-in feature-check macro used by the headers
   to enable the problematic attributes. This makes the feature check fai...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `enabled`

```
/* assume on Windows that IPv6 without getaddrinfo is a broken build */
#  error "Unexpected build: IPv6 is enabled but getaddrinfo was not found."
#e...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `endif`

```
#define CURL_NO_OLDIES
#endif

```

[↑ Back to docs](curl_setup_h_docs.md)

### `endings`

```
https://cygwin.com/cygwin-ug-net/using-textbinary.html
For write we want our output to have line endings of LF and be compatible with
other Cygwin uti...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `environment`

```
#  endif
/* Detect Windows App environment which has a restricted access
 * to the Win32 APIs. */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `error`

```
   by Apple SDK, but, in a way incompatible with gcc, resulting in a misc
   errors inside SDK headers, e.g.:
     error: attributes should be specifi...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `errorfds`

```
       int Curl_amiga_select(int nfds, fd_set *readfds, fd_set *writefds,
                             fd_set *errorfds, struct timeval *timeout);
#  ...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `errors`

```
   by Apple SDK, but, in a way incompatible with gcc, resulting in a misc
   errors inside SDK headers, e.g.:
     error: attributes should be specifi...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `even`

```
/* Some convenience macros to get the larger/smaller value out of two given.
   We prefix with CURL to prevent name collisions. */
#define CURLMAX(x,y...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `exactly`

```
#if (SIZEOF_CURL_OFF_T != 8)
#  error "curl_off_t must be exactly 64 bits"
#else
```

[↑ Back to docs](curl_setup_h_docs.md)

### `example`

```
 * Provide a mechanism to silence picky compilers, such as gcc 4.6+.
 * Parameters should of course normally not be unused, but for example when
 * we...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `exclusive`

```
/*
 * Mutually exclusive CURLRES_* definitions.
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `exec`

```
#  endif
#  include <exec/types.h>
#  include <exec/execbase.h>
```

[↑ Back to docs](curl_setup_h_docs.md)

### `execbase`

```
#  include <exec/types.h>
#  include <exec/execbase.h>
#  include <proto/exec.h>
```

[↑ Back to docs](curl_setup_h_docs.md)

### `expand`

```

/* Helper macro to expand and concatenate two macros.
 * Direct macros concatenation does not work because macros
```

[↑ Back to docs](curl_setup_h_docs.md)

### `expanded`

```
 * Direct macros concatenation does not work because macros
 * are not expanded before direct concatenation.
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `expected`

```
            definition
     error: expected ',' or '}' before
   Followed by missing declarations.
```

[↑ Back to docs](curl_setup_h_docs.md)

### `expects`

```

/* Certain Windows implementations are not aligned with what curl expects,
   so always use the local one on this platform. E.g. the mingw-w64
```

[↑ Back to docs](curl_setup_h_docs.md)

### `explicitly`

```
/* In Windows the default file mode is text but an application can override it.
Therefore we specify it explicitly. https://github.com/curl/curl/pull/...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_setup_h_docs.md)

### `expression`

```
 * Disable Visual Studio warnings:
 * 4127 "conditional expression is constant"
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `extension`

```
#elif defined(__GNUC__) && __GNUC__ >= 3
  /* GCC supports '__inline__' as an extension */
#  define inline __inline__
```

[↑ Back to docs](curl_setup_h_docs.md)

### `extern`

```
     /* Minix 3 versions up to at least 3.1.3 are missing these prototypes */
     extern char *strtok_r(char *s, const char *delim, char **last);
   ...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `extra`

```
#ifdef HAVE_EXTRA_STRICMP_H
#  include <extra/stricmp.h>
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)


## F

### `FALLTHROUGH`

```

#if !defined(FALLTHROUGH)
#if (defined(__GNUC__) && __GNUC__ >= 7) || \
```

[↑ Back to docs](curl_setup_h_docs.md)

### `FILE`

```
#  endif
#  ifndef CURL_DISABLE_FILE
#    define CURL_DISABLE_FILE
```

[↑ Back to docs](curl_setup_h_docs.md)

### `FIXME`

```

/* FIXME: Delete this once the warnings have been fixed. */
#if !defined(CURL_WARN_SIGN_CONVERSION)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `FLOSS`

```
# if ! defined __LP64
#  include <floss.h> /* FLOSS is only used for 32-bit builds. */
# endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `FOPEN_APPENDTEXT`

```
#define FOPEN_WRITETEXT "wt"
#define FOPEN_APPENDTEXT "at"
#elif defined(__CYGWIN__)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `FOPEN_READTEXT`

```
#if defined(_WIN32) || defined(MSDOS)
#define FOPEN_READTEXT "rt"
#define FOPEN_WRITETEXT "wt"
```

[↑ Back to docs](curl_setup_h_docs.md)

### `FOPEN_WRITETEXT`

```
#define FOPEN_READTEXT "rt"
#define FOPEN_WRITETEXT "wt"
#define FOPEN_APPENDTEXT "at"
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Fix`

```
   Followed by missing declarations.
   Fix it by overriding the built-in feature-check macro used by the headers
   to enable the problematic attribu...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Fixup`

```
#include <TargetConditionals.h>
/* Fixup faulty target macro initialization in macOS SDK since v14.4 (as of
   15.0 beta). The SDK target detection in...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Followed`

```
     error: expected ',' or '}' before
   Followed by missing declarations.
   Fix it by overriding the built-in feature-check macro used by the heade...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `For`

```
https://cygwin.com/cygwin-ug-net/using-textbinary.html
For write we want our output to have line endings of LF and be compatible with
other Cygwin uti...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `fail`

```
   Fix it by overriding the built-in feature-check macro used by the headers
   to enable the problematic attributes. This makes the feature check fai...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `fails`

```
   15.0 beta). The SDK target detection in `TargetConditionals.h` correctly
   detects macOS, but fails to set the macro's old name `TARGET_OS_OSX`, t...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `falls`

```
   faulty dynamic detection. gcc is not affected (for now) because it lacks
   the necessary dynamic detection features, so the SDK falls back to
   a...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `fallthrough`

```

/* fallthrough attribute */

```

[↑ Back to docs](curl_setup_h_docs.md)

### `faulty`

```
#include <TargetConditionals.h>
/* Fixup faulty target macro initialization in macOS SDK since v14.4 (as of
   15.0 beta). The SDK target detection in...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `fcntl`

```
#    endif
     /* must not use libc's fcntl() on bsdsocket.library sockfds! */
#    undef HAVE_FCNTL
```

[↑ Back to docs](curl_setup_h_docs.md)

### `fd_set`

```
#    ifdef __amigaos4__
       int Curl_amiga_select(int nfds, fd_set *readfds, fd_set *writefds,
                             fd_set *errorfds, struc...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `fdes`

```
#  undef  lseek
#  define lseek(fdes,offset,whence)  _lseeki64(fdes, offset, whence)
#  undef  fstat
```

[↑ Back to docs](curl_setup_h_docs.md)

### `feature`

```
   Followed by missing declarations.
   Fix it by overriding the built-in feature-check macro used by the headers
   to enable the problematic attribu...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `features`

```
   faulty dynamic detection. gcc is not affected (for now) because it lacks
   the necessary dynamic detection features, so the SDK falls back to
   a...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `few`

```
/*
 * Tru64 needs _REENTRANT set for a few function prototypes and
 * things to appear in the system header files. Unixware needs it
```

[↑ Back to docs](curl_setup_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_setup_h_docs.md)

### `filename`

```
#  define fopen(fname,mode)          curlx_win32_fopen(fname, mode)
   int curlx_win32_open(const char *filename, int oflag, ...);
   int curlx_win32_...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `files`

```
/* before this point. As a result of all this we frown inclusion of */
/* system header files in our config files, avoid this at any cost. */
/* =====...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `fixed`

```

/* FIXME: Delete this once the warnings have been fixed. */
#if !defined(CURL_WARN_SIGN_CONVERSION)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `flags`

```
/*
 * shutdown() flags for systems that do not define them
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `floss`

```
# if ! defined __LP64
#  include <floss.h> /* FLOSS is only used for 32-bit builds. */
# endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `fmt`

```
#if defined(__MINGW32__) && !defined(__clang__)
#define CURL_PRINTF(fmt, arg) \
  __attribute__((format(gnu_printf, fmt, arg)))
```

[↑ Back to docs](curl_setup_h_docs.md)


## G

### `GCC`

```
#ifdef __GNUC__
#pragma GCC diagnostic ignored "-Wsign-conversion"
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `GETHOSTNAME_TYPE_ARG2`

```

#ifndef GETHOSTNAME_TYPE_ARG2
#  ifdef USE_WINSOCK
```

[↑ Back to docs](curl_setup_h_docs.md)

### `GNU`

```
#if !defined(CURL_WARN_SIGN_CONVERSION)
#ifdef __GNUC__
#pragma GCC diagnostic ignored "-Wsign-conversion"
```

[↑ Back to docs](curl_setup_h_docs.md)


## H

### `HAVE_ADDRESS_FAMILY`

```
#    define CURL_SA_FAMILY_T sa_family_t
#  elif defined(HAVE_ADDRESS_FAMILY)
#    define CURL_SA_FAMILY_T ADDRESS_FAMILY
```

[↑ Back to docs](curl_setup_h_docs.md)

### `HAVE_BASENAME`

```
   implementation can return wrong results for non-ASCII inputs. */
#if defined(HAVE_BASENAME) && defined(_WIN32)
#undef HAVE_BASENAME
```

[↑ Back to docs](curl_setup_h_docs.md)

### `HAVE_CLOSESOCKET_CAMEL`

```
     /* use libc networking and hence close() and fnctl() */
#    undef HAVE_CLOSESOCKET_CAMEL
#    undef HAVE_IOCTLSOCKET_CAMEL
```

[↑ Back to docs](curl_setup_h_docs.md)

### `HAVE_CONFIG_H`

```

#ifdef HAVE_CONFIG_H

```

[↑ Back to docs](curl_setup_h_docs.md)

### `HAVE_DECL_GETPWUID_R_MISSING`

```
/* Some versions of the Android SDK is missing the declaration */
#if defined(HAVE_GETPWUID_R) && defined(HAVE_DECL_GETPWUID_R_MISSING)
struct passwd;
```

[↑ Back to docs](curl_setup_h_docs.md)

### `HAVE_EXTRA_STRDUP_H`

```

#ifdef HAVE_EXTRA_STRDUP_H
#  include <extra/strdup.h>
```

[↑ Back to docs](curl_setup_h_docs.md)

### `HAVE_EXTRA_STRICMP_H`

```

#ifdef HAVE_EXTRA_STRICMP_H
#  include <extra/stricmp.h>
```

[↑ Back to docs](curl_setup_h_docs.md)

### `HAVE_FCNTL`

```
     /* must not use libc's fcntl() on bsdsocket.library sockfds! */
#    undef HAVE_FCNTL
#    undef HAVE_FCNTL_O_NONBLOCK
```

[↑ Back to docs](curl_setup_h_docs.md)

### `HAVE_FCNTL_O_NONBLOCK`

```
#    undef HAVE_FCNTL
#    undef HAVE_FCNTL_O_NONBLOCK
#  else
```

[↑ Back to docs](curl_setup_h_docs.md)

### `HAVE_FREEADDRINFO`

```
#  undef HAVE_GETADDRINFO
#  undef HAVE_FREEADDRINFO
#elif defined(USE_THREADS_POSIX) || defined(USE_THREADS_WIN32)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `HAVE_GETADDRINFO`

```
     /* getaddrinfo() currently crashes bsdsocket.library, so disable */
#    undef HAVE_GETADDRINFO
#    if !(defined(__NEWLIB__) || \
```

[↑ Back to docs](curl_setup_h_docs.md)

### `HAVE_GETPWUID_R`

```
/* Some versions of the Android SDK is missing the declaration */
#if defined(HAVE_GETPWUID_R) && defined(HAVE_DECL_GETPWUID_R_MISSING)
struct passwd;
```

[↑ Back to docs](curl_setup_h_docs.md)

### `HAVE_GSSAPI`

```
#if !defined(CURL_DISABLE_NEGOTIATE_AUTH) && \
    (defined(HAVE_GSSAPI) || defined(USE_WINDOWS_SSPI))
#define USE_SPNEGO
```

[↑ Back to docs](curl_setup_h_docs.md)

### `HAVE_IDN2_H`

```

#if defined(HAVE_LIBIDN2) && defined(HAVE_IDN2_H) && \
  !defined(USE_WIN32_IDN) && !defined(USE_APPLE_IDN)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `HAVE_IOCTLSOCKET_CAMEL`

```
#    undef HAVE_CLOSESOCKET_CAMEL
#    undef HAVE_IOCTLSOCKET_CAMEL
#  endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `HAVE_LIBIDN2`

```

#if defined(HAVE_LIBIDN2) && defined(HAVE_IDN2_H) && \
  !defined(USE_WIN32_IDN) && !defined(USE_APPLE_IDN)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `HAVE_PROTO_BSDSOCKET_H`

```
#  include <unistd.h>
#  if defined(HAVE_PROTO_BSDSOCKET_H) && \
    (!defined(__amigaos4__) || defined(USE_AMISSL))
```

[↑ Back to docs](curl_setup_h_docs.md)

### `HAVE_SA_FAMILY_T`

```
#ifndef CURL_SA_FAMILY_T
#  if defined(HAVE_SA_FAMILY_T)
#    define CURL_SA_FAMILY_T sa_family_t
```

[↑ Back to docs](curl_setup_h_docs.md)

### `HAVE_TIME_T_UNSIGNED`

```
#if (SIZEOF_TIME_T == 4)
#  ifdef HAVE_TIME_T_UNSIGNED
#  define TIME_T_MAX UINT_MAX
```

[↑ Back to docs](curl_setup_h_docs.md)

### `HAVE_WOLFSSL_DES_ECB_ENCRYPT`

```
  defined(USE_OS400CRYPTO) || defined(USE_WIN32_CRYPTO) ||              \
  (defined(USE_WOLFSSL) && defined(HAVE_WOLFSSL_DES_ECB_ENCRYPT))
#    defin...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `HEADER_CURL_SETUP_H`

```
#ifndef HEADER_CURL_SETUP_H
#define HEADER_CURL_SETUP_H
```

[↑ Back to docs](curl_setup_h_docs.md)

### `HEADER_CURL_SETUP_ONCE_H`

```

#ifndef HEADER_CURL_SETUP_ONCE_H
#include "curl_setup_once.h"
```

[↑ Back to docs](curl_setup_h_docs.md)

### `HTTP`

```

#ifdef HTTP_ONLY
#  ifndef CURL_DISABLE_DICT
```

[↑ Back to docs](curl_setup_h_docs.md)

### `HTTP2`

```

/* Hyper supports HTTP2 also, but Curl's integration with Hyper does not */
#if defined(USE_NGHTTP2)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `HTTP_ONLY`

```

#ifdef HTTP_ONLY
#  ifndef CURL_DISABLE_DICT
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Helper`

```

/* Helper macro to expand and concatenate two macros.
 * Direct macros concatenation does not work because macros
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Homebrew`

```

/* Workaround for Homebrew gcc 12.4.0, 13.3.0, 14.1.0 and newer (as of 14.1.0)
   that started advertising the `availability` attribute, which then g...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Hyper`

```

/* Hyper supports HTTP2 also, but Curl's integration with Hyper does not */
#if defined(USE_NGHTTP2)
```

[↑ Back to docs](curl_setup_h_docs.md)


## I

### `INT_MAX`

```
#  ifdef HAVE_TIME_T_UNSIGNED
#  define TIME_T_MAX UINT_MAX
#  define TIME_T_MIN 0
```

[↑ Back to docs](curl_setup_h_docs.md)

### `INT_MIN`

```
#  define TIME_T_MAX INT_MAX
#  define TIME_T_MIN INT_MIN
#  endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `IPv4`

```
/*
 * Use getaddrinfo to resolve the IPv4 address literal. If the current network
 * interface does not support IPv4, but supports IPv6, NAT64, and DN...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `IPv6`

```
 * Use getaddrinfo to resolve the IPv4 address literal. If the current network
 * interface does not support IPv4, but supports IPv6, NAT64, and DNS64...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Include`

```
/*
 * Include configuration script results or hand-crafted
 * configuration file for platforms which lack config tool.
```

[↑ Back to docs](curl_setup_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_setup_h_docs.md)


## L

### `LIBIDN_REQUIRED_VERSION`

```

#define LIBIDN_REQUIRED_VERSION "0.4.1"

```

[↑ Back to docs](curl_setup_h_docs.md)

### `LSEEK_ERROR`

```
#  define struct_stat                struct _stati64
#  define LSEEK_ERROR                (__int64)-1
#  define open                       curlx_win32...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `LWIP_HDR_OPT_H`

```

#if defined(__LWIP_OPT_H__) || defined(LWIP_HDR_OPT_H)
#  if defined(SOCKET) || defined(USE_WINSOCK)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Large`

```
/*
 * Large file (>2Gb) support using WIN32 functions.
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Later`

```
   missing declarations. It happens when using mainline llvm older than v18.
   Later versions fixed it by predefining these target macros, avoiding t...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_setup_h_docs.md)


## M

### `MD5`

```

/* OpenSSLv3 marks DES, MD5 and ENGINE functions deprecated but we have no
   replacements (yet) so tell the compiler to not warn for them. */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `MSC`

```
 */
#ifdef _MSC_VER
#pragma warning(disable:4127)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `MSDOS`

```

#ifdef MSDOS
#  include "config-dos.h"
```

[↑ Back to docs](curl_setup_h_docs.md)

### `MSVC`

```
/*
 * MSVC threads support requires a multi-threaded runtime library.
 * _beginthreadex() is not available in single-threaded ones.
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Make`

```
 * warnings and macro clashes.
 * Make sure to define this macro before including any Windows headers.
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Minix`

```
#  ifdef __minix
     /* Minix 3 versions up to at least 3.1.3 are missing these prototypes */
     extern char *strtok_r(char *s, const char *delim, ...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Multi`

```
#ifdef CURL_WITH_MULTI_SSL
#error "Multi-SSL combined with QUIC is not supported"
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Mutually`

```
/*
 * Mutually exclusive CURLRES_* definitions.
 */
```

[↑ Back to docs](curl_setup_h_docs.md)


## N

### `NAT64`

```
 * Use getaddrinfo to resolve the IPv4 address literal. If the current network
 * interface does not support IPv4, but supports IPv6, NAT64, and DNS64...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `NEED_REENTRANT`

```

#ifdef NEED_REENTRANT
#  ifndef _REENTRANT
```

[↑ Back to docs](curl_setup_h_docs.md)

### `NEED_THREAD_SAFE`

```

#ifdef NEED_THREAD_SAFE
#  ifndef _THREAD_SAFE
```

[↑ Back to docs](curl_setup_h_docs.md)

### `NOGDI`

```
#  endif
#  ifndef NOGDI
#    define NOGDI
```

[↑ Back to docs](curl_setup_h_docs.md)

### `NOP`

```
/*
 * Definition of our NOP statement Object-like macro
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `NOTHING`

```
#else
#  define UNUSED_PARAM /* NOTHING */
#  define WARN_UNUSED_RESULT
```

[↑ Back to docs](curl_setup_h_docs.md)


## O

### `OPENSSL_SUPPRESS_DEPRECATED`

```
#ifdef USE_OPENSSL
#define OPENSSL_SUPPRESS_DEPRECATED
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Object`

```
/*
 * Definition of our NOP statement Object-like macro
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `OpenSSLv3`

```

/* OpenSSLv3 marks DES, MD5 and ENGINE functions deprecated but we have no
   replacements (yet) so tell the compiler to not warn for them. */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Other`

```
   detects macOS, but fails to set the macro's old name `TARGET_OS_OSX`, then
   continues to set it to a default value of 0. Other parts of the SDK s...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Others`

```
 * AIX 4.3 and newer needs _THREAD_SAFE defined to build
 * proper reentrant code. Others may also need it.
 */
```

[↑ Back to docs](curl_setup_h_docs.md)


## P

### `POSIX`

```

/* Solaris needs this to get a POSIX-conformant getpwuid_r */
#if defined(sun) || defined(__sun)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `PSOCKADDR_UN`

```
       char sun_path[UNIX_PATH_MAX];
     } SOCKADDR_UN, *PSOCKADDR_UN;
#    define WIN32_SOCKADDR_UN
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Parameters`

```
 * Provide a mechanism to silence picky compilers, such as gcc 4.6+.
 * Parameters should of course normally not be unused, but for example when
 * we...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Probably`

```
#else
  /* Probably 'inline' is not supported by compiler.
     Define to the empty string to be on the safe side. */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Provide`

```
/*
 * Provide a mechanism to silence picky compilers, such as gcc 4.6+.
 * Parameters should of course normally not be unused, but for example when
```

[↑ Back to docs](curl_setup_h_docs.md)


## Q

### `QUIC`

```
#if (defined(USE_NGTCP2) && defined(USE_NGHTTP3)) || \
    (defined(USE_OPENSSL_QUIC) && defined(USE_NGHTTP3)) || \
    defined(USE_QUICHE) || defined...
```

[↑ Back to docs](curl_setup_h_docs.md)


## R

### `Replicating`

```
#  if !defined(UNIX_PATH_MAX)
     /* Replicating logic present in afunix.h
        (distributed with newer Windows 10 SDK versions only) */
```

[↑ Back to docs](curl_setup_h_docs.md)


## S

### `SDK`

```
   that started advertising the `availability` attribute, which then gets used
   by Apple SDK, but, in a way incompatible with gcc, resulting in a mi...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `SHUT_RD`

```

#ifndef SHUT_RD
#define SHUT_RD 0x00
```

[↑ Back to docs](curl_setup_h_docs.md)

### `SHUT_RDWR`

```

#ifndef SHUT_RDWR
#define SHUT_RDWR 0x02
```

[↑ Back to docs](curl_setup_h_docs.md)

### `SHUT_WR`

```

#ifndef SHUT_WR
#define SHUT_WR 0x01
```

[↑ Back to docs](curl_setup_h_docs.md)

### `SIGALRM`

```

   4. set the SIGALRM signal timeout
   5. set dir/file naming defines
```

[↑ Back to docs](curl_setup_h_docs.md)

### `SIZEOF_CURL_OFF_T`

```

#if (SIZEOF_CURL_OFF_T < 8)
#error "too small curl_off_t"
```

[↑ Back to docs](curl_setup_h_docs.md)

### `SIZEOF_CURL_SOCKET_T`

```

#ifndef SIZEOF_CURL_SOCKET_T
/* configure and cmake check and set the define */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `SIZEOF_OFF_T`

```

#ifndef SIZEOF_OFF_T
#  if defined(__VMS) && !defined(__VAX)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `SIZEOF_SIZE_T`

```
/* some limits.h headers have this defined, some do not */
#if defined(SIZEOF_SIZE_T) && (SIZEOF_SIZE_T > 4)
#define SIZE_T_MAX 18446744073709551615U
```

[↑ Back to docs](curl_setup_h_docs.md)

### `SIZEOF_TIME_T`

```

#ifndef SIZEOF_TIME_T
/* assume default size of time_t to be 32 bits */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `SIZE_T_MAX`

```

#ifndef SIZE_T_MAX
/* some limits.h headers have this defined, some do not */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `SOCKADDR_UN`

```
       char sun_path[UNIX_PATH_MAX];
     } SOCKADDR_UN, *PSOCKADDR_UN;
#    define WIN32_SOCKADDR_UN
```

[↑ Back to docs](curl_setup_h_docs.md)

### `SOCKET`

```
#  include <unistd.h>
#  if defined(HAVE_PROTO_BSDSOCKET_H) && \
    (!defined(__amigaos4__) || defined(USE_AMISSL))
```

[↑ Back to docs](curl_setup_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_setup_h_docs.md)

### `SSIZE_T_MAX`

```

#ifndef SSIZE_T_MAX
/* some limits.h headers have this defined, some do not */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `SSL`

```
#  if defined(HAVE_PROTO_BSDSOCKET_H) && \
    (!defined(__amigaos4__) || defined(USE_AMISSL))
     /* use bsdsocket.library directly, instead of libc...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `STDC_HEADERS`

```

#ifndef STDC_HEADERS /* no standard C headers! */
#include <curl/stdcheaders.h>
```

[↑ Back to docs](curl_setup_h_docs.md)

### `STRCONST`

```
   as their argument */
#define STRCONST(x) x,sizeof(x)-1

```

[↑ Back to docs](curl_setup_h_docs.md)

### `S_IFDIR`

```
/* Define S_ISDIR if not defined by system headers, e.g. MSVC */
#if !defined(S_ISDIR) && defined(S_IFMT) && defined(S_IFDIR)
#define S_ISDIR(m) (((m)...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `S_IFMT`

```
/* Define S_ISREG if not defined by system headers, e.g. MSVC */
#if !defined(S_ISREG) && defined(S_IFMT) && defined(S_IFREG)
#define S_ISREG(m) (((m)...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `S_IFREG`

```
/* Define S_ISREG if not defined by system headers, e.g. MSVC */
#if !defined(S_ISREG) && defined(S_IFMT) && defined(S_IFREG)
#define S_ISREG(m) (((m)...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `S_ISDIR`

```

/* Define S_ISDIR if not defined by system headers, e.g. MSVC */
#if !defined(S_ISDIR) && defined(S_IFMT) && defined(S_IFDIR)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `S_ISREG`

```

/* Define S_ISREG if not defined by system headers, e.g. MSVC */
#if !defined(S_ISREG) && defined(S_IFMT) && defined(S_IFREG)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Set`

```

/* Set default _WIN32_WINNT */
#ifdef __MINGW32__
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Single`

```

/* Single point where USE_SPNEGO definition might be defined */
#if !defined(CURL_DISABLE_NEGOTIATE_AUTH) && \
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Small`

```
/*
 * Small file (<2Gb) support using WIN32 functions.
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Solaris`

```

/* Solaris needs this to get a POSIX-conformant getpwuid_r */
#if defined(sun) || defined(__sun)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Some`

```

/* Some convenience macros to get the larger/smaller value out of two given.
   We prefix with CURL to prevent name collisions. */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Studio`

```
/*
 * Disable Visual Studio warnings:
 * 4127 "conditional expression is constant"
```

[↑ Back to docs](curl_setup_h_docs.md)


## T

### `TARGET_OS_IPHONE`

```
  defined(TARGET_OS_OSX) && !TARGET_OS_OSX && \
  (!defined(TARGET_OS_IPHONE) || !TARGET_OS_IPHONE) && \
  (!defined(TARGET_OS_SIMULATOR) || !TARGET_O...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `TARGET_OS_MAC`

```
   a codepath that sets both the old and new macro to 1. */
#if defined(TARGET_OS_MAC) && TARGET_OS_MAC && \
  defined(TARGET_OS_OSX) && !TARGET_OS_OS...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `TARGET_OS_OSX`

```
   15.0 beta). The SDK target detection in `TargetConditionals.h` correctly
   detects macOS, but fails to set the macro's old name `TARGET_OS_OSX`, t...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `TARGET_OS_SIMULATOR`

```
  (!defined(TARGET_OS_IPHONE) || !TARGET_OS_IPHONE) && \
  (!defined(TARGET_OS_SIMULATOR) || !TARGET_OS_SIMULATOR)
#undef TARGET_OS_OSX
```

[↑ Back to docs](curl_setup_h_docs.md)

### `TCP`

```
/*
 * Ensure that Winsock and lwIP TCP/IP stacks are not mixed.
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `TIME_T_MAX`

```
#  ifdef HAVE_TIME_T_UNSIGNED
#  define TIME_T_MAX UINT_MAX
#  define TIME_T_MIN 0
```

[↑ Back to docs](curl_setup_h_docs.md)

### `TIME_T_MIN`

```
#  define TIME_T_MAX UINT_MAX
#  define TIME_T_MIN 0
#  else
```

[↑ Back to docs](curl_setup_h_docs.md)

### `TYPEDEFSTRUCT`

```
#    define UNIX_PATH_MAX 108
     /* !checksrc! disable TYPEDEFSTRUCT 1 */
     typedef struct sockaddr_un {
```

[↑ Back to docs](curl_setup_h_docs.md)

### `TargetConditionals`

```
#include <sys/types.h>
#include <TargetConditionals.h>
/* Fixup faulty target macro initialization in macOS SDK since v14.4 (as of
```

[↑ Back to docs](curl_setup_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Therefore`

```
/* In Windows the default file mode is text but an application can override it.
Therefore we specify it explicitly. https://github.com/curl/curl/pull/...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `They`

```

/* Below we define some functions. They should

```

[↑ Back to docs](curl_setup_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Tru64`

```
/*
 * Tru64 needs _REENTRANT set for a few function prototypes and
 * things to appear in the system header files. Unixware needs it
```

[↑ Back to docs](curl_setup_h_docs.md)


## U

### `UINT_MAX`

```
#  ifdef HAVE_TIME_T_UNSIGNED
#  define TIME_T_MAX UINT_MAX
#  define TIME_T_MIN 0
```

[↑ Back to docs](curl_setup_h_docs.md)

### `UNITTEST`

```

#ifdef UNITTESTS
#define UNITTEST
```

[↑ Back to docs](curl_setup_h_docs.md)

### `UNITTESTS`

```

#ifdef UNITTESTS
#define UNITTEST
```

[↑ Back to docs](curl_setup_h_docs.md)

### `UNIX_PATH_MAX`

```
#if defined(USE_UNIX_SOCKETS) && defined(_WIN32)
#  if !defined(UNIX_PATH_MAX)
     /* Replicating logic present in afunix.h
```

[↑ Back to docs](curl_setup_h_docs.md)

### `UNUSED_PARAM`

```
  ((__GNUC__ == 2) && defined(__GNUC_MINOR__) && (__GNUC_MINOR__ >= 7)))
#  define UNUSED_PARAM __attribute__((__unused__))
#  define WARN_UNUSED_RESU...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_AMISSL`

```
#  if defined(HAVE_PROTO_BSDSOCKET_H) && \
    (!defined(__amigaos4__) || defined(USE_AMISSL))
     /* use bsdsocket.library directly, instead of libc...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_APPLE_IDN`

```
#if defined(HAVE_LIBIDN2) && defined(HAVE_IDN2_H) && \
  !defined(USE_WIN32_IDN) && !defined(USE_APPLE_IDN)
/* The lib and header are present */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_ARES`

```
 */
#if defined(__APPLE__) && !defined(USE_ARES)
#define USE_RESOLVE_ON_IPS 1
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_BEARSSL`

```
  defined(USE_WOLFSSL) || defined(USE_SCHANNEL) || defined(USE_SECTRANSP) || \
  defined(USE_BEARSSL) || defined(USE_RUSTLS)
#define USE_SSL    /* SSL...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_CURL_NTLM_CORE`

```
  (defined(USE_WOLFSSL) && defined(HAVE_WOLFSSL_DES_ECB_ENCRYPT))
#    define USE_CURL_NTLM_CORE
#  endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_GNUTLS`

```

#if defined(USE_GNUTLS) || defined(USE_OPENSSL) || defined(USE_MBEDTLS) || \
  defined(USE_WOLFSSL) || defined(USE_SCHANNEL) || defined(USE_SECTRANSP...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_HTTP2`

```
#if defined(USE_NGHTTP2)
#define USE_HTTP2
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_HTTP3`

```

#define USE_HTTP3
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_IPV6`

```
#if defined(ENABLE_IPV6)
#  define USE_IPV6 1
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_KERBEROS5`

```

/* Single point where USE_KERBEROS5 definition might be defined */
#if !defined(CURL_DISABLE_KERBEROS_AUTH) && \
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_LIBIDN2`

```
/* The lib and header are present */
#define USE_LIBIDN2
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_LIBSSH`

```

#if defined(USE_LIBSSH2) || defined(USE_LIBSSH) || defined(USE_WOLFSSH)
#define USE_SSH
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_LIBSSH2`

```

#if defined(USE_LIBSSH2) || defined(USE_LIBSSH) || defined(USE_WOLFSSH)
#define USE_SSH
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_LWIPSOCK`

```

#ifdef USE_LWIPSOCK
#  include <lwip/init.h>
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_MBEDTLS`

```

#if defined(USE_GNUTLS) || defined(USE_OPENSSL) || defined(USE_MBEDTLS) || \
  defined(USE_WOLFSSL) || defined(USE_SCHANNEL) || defined(USE_SECTRANSP...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_MSH3`

```
    (defined(USE_OPENSSL_QUIC) && defined(USE_NGHTTP3)) || \
    defined(USE_QUICHE) || defined(USE_MSH3)

```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_NGHTTP2`

```
/* Hyper supports HTTP2 also, but Curl's integration with Hyper does not */
#if defined(USE_NGHTTP2)
#define USE_HTTP2
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_NGHTTP3`

```

#if (defined(USE_NGTCP2) && defined(USE_NGHTTP3)) || \
    (defined(USE_OPENSSL_QUIC) && defined(USE_NGHTTP3)) || \
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_NGTCP2`

```

#if (defined(USE_NGTCP2) && defined(USE_NGHTTP3)) || \
    (defined(USE_OPENSSL_QUIC) && defined(USE_NGHTTP3)) || \
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_NTLM`

```

/* Single point where USE_NTLM definition might be defined */
#if !defined(CURL_DISABLE_NTLM)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_OPENSSL`

```

#if defined(USE_GNUTLS) || defined(USE_OPENSSL) || defined(USE_MBEDTLS) || \
  defined(USE_WOLFSSL) || defined(USE_SCHANNEL) || defined(USE_SECTRANSP...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_OPENSSL_QUIC`

```
#if (defined(USE_NGTCP2) && defined(USE_NGHTTP3)) || \
    (defined(USE_OPENSSL_QUIC) && defined(USE_NGHTTP3)) || \
    defined(USE_QUICHE) || defined...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_OS400CRYPTO`

```
  defined(USE_GNUTLS) || defined(USE_SECTRANSP) ||                      \
  defined(USE_OS400CRYPTO) || defined(USE_WIN32_CRYPTO) ||              \
  ...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_QUICHE`

```
    (defined(USE_OPENSSL_QUIC) && defined(USE_NGHTTP3)) || \
    defined(USE_QUICHE) || defined(USE_MSH3)

```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_RESOLVE_ON_IPS`

```
#if defined(__APPLE__) && !defined(USE_ARES)
#define USE_RESOLVE_ON_IPS 1
#  if TARGET_OS_MAC && !(defined(TARGET_OS_IPHONE) && TARGET_OS_IPHONE) && \
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_RUSTLS`

```
  defined(USE_WOLFSSL) || defined(USE_SCHANNEL) || defined(USE_SECTRANSP) || \
  defined(USE_BEARSSL) || defined(USE_RUSTLS)
#define USE_SSL    /* SSL...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_SCHANNEL`

```
#if defined(USE_GNUTLS) || defined(USE_OPENSSL) || defined(USE_MBEDTLS) || \
  defined(USE_WOLFSSL) || defined(USE_SCHANNEL) || defined(USE_SECTRANSP)...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_SECTRANSP`

```
#if defined(USE_GNUTLS) || defined(USE_OPENSSL) || defined(USE_MBEDTLS) || \
  defined(USE_WOLFSSL) || defined(USE_SCHANNEL) || defined(USE_SECTRANSP)...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_SPNEGO`

```

/* Single point where USE_SPNEGO definition might be defined */
#if !defined(CURL_DISABLE_NEGOTIATE_AUTH) && \
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_SSH`

```
#if defined(USE_LIBSSH2) || defined(USE_LIBSSH) || defined(USE_WOLFSSH)
#define USE_SSH
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_SSL`

```
  defined(USE_BEARSSL) || defined(USE_RUSTLS)
#define USE_SSL    /* SSL support has been enabled */
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_THREADS_POSIX`

```
       /* disable threaded resolver with clib2 - requires newlib or clib-ts */
#      undef USE_THREADS_POSIX
#    endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_THREADS_WIN32`

```
#  undef USE_THREADS_POSIX
#  undef USE_THREADS_WIN32
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_UNIX_SOCKETS`

```

#if defined(USE_UNIX_SOCKETS) && defined(_WIN32)
#  if !defined(UNIX_PATH_MAX)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_WIN32_CRYPTO`

```
  defined(USE_GNUTLS) || defined(USE_SECTRANSP) ||                      \
  defined(USE_OS400CRYPTO) || defined(USE_WIN32_CRYPTO) ||              \
  ...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_WIN32_IDN`

```
#if defined(HAVE_LIBIDN2) && defined(HAVE_IDN2_H) && \
  !defined(USE_WIN32_IDN) && !defined(USE_APPLE_IDN)
/* The lib and header are present */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_WIN32_LARGE_FILES`

```

#ifdef USE_WIN32_LARGE_FILES
#  include <io.h>
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_WIN32_SMALL_FILES`

```

#ifdef USE_WIN32_SMALL_FILES
#  include <io.h>
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_WINDOWS_SSPI`

```
#if !defined(CURL_DISABLE_NEGOTIATE_AUTH) && \
    (defined(HAVE_GSSAPI) || defined(USE_WINDOWS_SSPI))
#define USE_SPNEGO
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_WINSOCK`

```
#ifndef GETHOSTNAME_TYPE_ARG2
#  ifdef USE_WINSOCK
#    define GETHOSTNAME_TYPE_ARG2 int
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_WOLFSSH`

```

#if defined(USE_LIBSSH2) || defined(USE_LIBSSH) || defined(USE_WOLFSSH)
#define USE_SSH
```

[↑ Back to docs](curl_setup_h_docs.md)

### `USE_WOLFSSL`

```
#if defined(USE_GNUTLS) || defined(USE_OPENSSL) || defined(USE_MBEDTLS) || \
  defined(USE_WOLFSSL) || defined(USE_SCHANNEL) || defined(USE_SECTRANSP)...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Unexpected`

```
/* assume on Windows that IPv6 without getaddrinfo is a broken build */
#  error "Unexpected build: IPv6 is enabled but getaddrinfo was not found."
#e...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Unixware`

```
 * Tru64 needs _REENTRANT set for a few function prototypes and
 * things to appear in the system header files. Unixware needs it
 * to build proper r...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Use`

```
/* curl uses its own printf() function internally. It understands the GNU
 * format. Use this format, so that is matches the GNU format attribute we
 ...
```

[↑ Back to docs](curl_setup_h_docs.md)


## V

### `VMS`

```
/*
 * VMS setup file includes some system headers.
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Visual`

```
/*
 * Disable Visual Studio warnings:
 * 4127 "conditional expression is constant"
```

[↑ Back to docs](curl_setup_h_docs.md)


## W

### `WARN_UNUSED_RESULT`

```
#  define UNUSED_PARAM __attribute__((__unused__))
#  define WARN_UNUSED_RESULT __attribute__((warn_unused_result))
#elif defined(__IAR_SYSTEMS_ICC__)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_setup_h_docs.md)

### `WIN32`

```

/* Set default _WIN32_WINNT */
#ifdef __MINGW32__
```

[↑ Back to docs](curl_setup_h_docs.md)

### `WIN32_LEAN_AND_MEAN`

```
 */
#  ifndef WIN32_LEAN_AND_MEAN
#    define WIN32_LEAN_AND_MEAN
```

[↑ Back to docs](curl_setup_h_docs.md)

### `WIN32_SOCKADDR_UN`

```
     } SOCKADDR_UN, *PSOCKADDR_UN;
#    define WIN32_SOCKADDR_UN
#  endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `WINAPI_FAMILY`

```
# if (defined(_WIN32_WINNT) && (_WIN32_WINNT >= 0x0602)) || \
  defined(WINAPI_FAMILY)
#  include <winapifamily.h>
```

[↑ Back to docs](curl_setup_h_docs.md)

### `WINAPI_FAMILY_PARTITION`

```
#  include <winapifamily.h>
#  if WINAPI_FAMILY_PARTITION(WINAPI_PARTITION_APP) &&  \
     !WINAPI_FAMILY_PARTITION(WINAPI_PARTITION_DESKTOP)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `WINAPI_PARTITION_APP`

```
#  include <winapifamily.h>
#  if WINAPI_FAMILY_PARTITION(WINAPI_PARTITION_APP) &&  \
     !WINAPI_FAMILY_PARTITION(WINAPI_PARTITION_DESKTOP)
```

[↑ Back to docs](curl_setup_h_docs.md)

### `WINAPI_PARTITION_DESKTOP`

```
#  if WINAPI_FAMILY_PARTITION(WINAPI_PARTITION_APP) &&  \
     !WINAPI_FAMILY_PARTITION(WINAPI_PARTITION_DESKTOP)
#    define CURL_WINDOWS_APP
```

[↑ Back to docs](curl_setup_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_setup_h_docs.md)

### `WaitSelect`

```
#    else
#      define select(a,b,c,d,e) WaitSelect(a,b,c,d,e,0)
#    endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Watt`

```

#  ifdef MSDOS  /* Watt-32 */

```

[↑ Back to docs](curl_setup_h_docs.md)

### `When`

```
/*
 * When http is disabled rtsp is not supported.
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Win32`

```
/* Detect Windows App environment which has a restricted access
 * to the Win32 APIs. */
# if (defined(_WIN32_WINNT) && (_WIN32_WINNT >= 0x0602)) || \
```

[↑ Back to docs](curl_setup_h_docs.md)

### `WinIDN`

```
#if defined(USE_LIBIDN2) && (defined(USE_WIN32_IDN) || defined(USE_APPLE_IDN))
#error "libidn2 cannot be enabled with WinIDN or AppleIDN, choose one."...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `WinSock`

```
#  if defined(SOCKET) || defined(USE_WINSOCK)
#    error "WinSock and lwIP TCP/IP stack definitions shall not coexist!"
#  endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Windows`

```
/*
 * Do not include unneeded stuff in Windows headers to avoid compiler
 * warnings and macro clashes.
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Winsock`

```
/*
 * Ensure that Winsock and lwIP TCP/IP stacks are not mixed.
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Workaround`

```

/* Workaround for Homebrew gcc 12.4.0, 13.3.0, 14.1.0 and newer (as of 14.1.0)
   that started advertising the `availability` attribute, which then g...
```

[↑ Back to docs](curl_setup_h_docs.md)

### `Wsign`

```
#ifdef __GNUC__
#pragma GCC diagnostic ignored "-Wsign-conversion"
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)


## X

### `Xcode`

```
/* Workaround for mainline llvm v16 and earlier missing a built-in macro
   expected by macOS SDK v14 / Xcode v15 (2023) and newer.
   gcc (as of v14)...
```

[↑ Back to docs](curl_setup_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_setup_h_docs.md)


## _

### `_beginthreadex`

```
 * MSVC threads support requires a multi-threaded runtime library.
 * _beginthreadex() is not available in single-threaded ones.
 */
```

[↑ Back to docs](curl_setup_h_docs.md)

### `_fstat`

```
#  undef  fstat
#  define fstat(fdes,stp)            _fstati64(fdes, stp)
#  undef  stat
```

[↑ Back to docs](curl_setup_h_docs.md)

### `_fstati64`

```
#  undef  fstat
#  define fstat(fdes,stp)            _fstati64(fdes, stp)
#  undef  stat
```

[↑ Back to docs](curl_setup_h_docs.md)

### `_lseek`

```
#  undef  lseek
#  define lseek(fdes,offset,whence)  _lseeki64(fdes, offset, whence)
#  undef  fstat
```

[↑ Back to docs](curl_setup_h_docs.md)

### `_lseeki64`

```
#  undef  lseek
#  define lseek(fdes,offset,whence)  _lseeki64(fdes, offset, whence)
#  undef  fstat
```

[↑ Back to docs](curl_setup_h_docs.md)

### `_mingw`

```
#ifdef __MINGW32__
#include <_mingw.h>
#endif
```

[↑ Back to docs](curl_setup_h_docs.md)

### `_stat`

```
#  undef  stat
#  define stat(fname,stp)            curlx_win32_stat(fname, stp)
#  define struct_stat                struct _stati64
```

[↑ Back to docs](curl_setup_h_docs.md)

### `_stati64`

```
#  define stat(fname,stp)            curlx_win32_stat(fname, stp)
#  define struct_stat                struct _stati64
#  define LSEEK_ERROR          ...
```

[↑ Back to docs](curl_setup_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
