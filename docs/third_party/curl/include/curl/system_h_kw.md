# Keywords Index: system.h

**Source:** `third_party/curl/include/curl/system.h`
**Total Keywords:** 280

---


## A

### `AIX`

```

#ifdef _AIX
/* AIX needs <sys/poll.h> */
```

[↑ Back to docs](system_h_docs.md)

### `ANSI`

```
 * Figure out if we can use the ## preprocessor operator, which is supported
 * by ISO/ANSI C and C++. Some compilers support it without setting __STD...
```

[↑ Back to docs](system_h_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](system_h_docs.md)

### `API`

```
 * CURL_ISOCPP and CURL_OFF_T_C definitions are done here in order to allow
 * these to be visible and exported by the external libcurl interface API,...
```

[↑ Back to docs](system_h_docs.md)

### `above`

```
 *
 * As an exception to the above, curl_off_t shall be typedef'ed to a 32-bit
 * wide signed integral data type if there is no 64-bit type.
```

[↑ Back to docs](system_h_docs.md)

### `actually`

```
 * while also making them visible to the library internals, simply including
 * curl_setup.h, without actually needing to include curl.h internally.
 ...
```

[↑ Back to docs](system_h_docs.md)

### `adjusted`

```
 * if an existing section is reused for a different one and later on the
 * original is adjusted, probably the piggybacking one can be adversely
 * ch...
```

[↑ Back to docs](system_h_docs.md)

### `adversely`

```
 * if an existing section is reused for a different one and later on the
 * original is adjusted, probably the piggybacking one can be adversely
 * ch...
```

[↑ Back to docs](system_h_docs.md)

### `all`

```
 *
 * As an exception to the above, curl_off_t shall be typedef'ed to a 32-bit
 * wide signed integral data type if there is no 64-bit type.
```

[↑ Back to docs](system_h_docs.md)

### `allow`

```
/*
 * CURL_ISOCPP and CURL_OFF_T_C definitions are done here in order to allow
 * these to be visible and exported by the external libcurl interface A...
```

[↑ Back to docs](system_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_h_docs.md)

### `another`

```
 * build on the safe side avoiding an off_t gating. If you have a 64-bit
 * off_t then take for sure that another 64-bit data type exists, dig deeper
...
```

[↑ Back to docs](system_h_docs.md)

### `any`

```
 *
 * For any given platform/compiler curl_off_t must be typedef'ed to a 64-bit
 * wide signed integral data type. The width of this data type must re...
```

[↑ Back to docs](system_h_docs.md)

### `architecture`

```
/*
 * Try to keep one section per platform, compiler and architecture, otherwise,
 * if an existing section is reused for a different one and later on...
```

[↑ Back to docs](system_h_docs.md)

### `architectures`

```
 *
 * In order to differentiate between platforms/compilers/architectures use
 * only compiler built in predefined preprocessor symbols.
```

[↑ Back to docs](system_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_h_docs.md)

### `avoiding`

```
 * size of off_t is independent of large file support settings. Keep your
 * build on the safe side avoiding an off_t gating. If you have a 64-bit
 * ...
```

[↑ Back to docs](system_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](system_h_docs.md)

### `believed`

```
  defined(__ILEC400__)
  /* This compiler is believed to have an ISO compatible preprocessor */
#define CURL_ISOCPP
```

[↑ Back to docs](system_h_docs.md)

### `below`

```
/* CURL_PULL_SYS_TYPES_H is defined above when inclusion of header file  */
/* sys/types.h is required here to properly make type definitions below. *...
```

[↑ Back to docs](system_h_docs.md)

### `between`

```
 *
 * In order to differentiate between platforms/compilers/architectures use
 * only compiler built in predefined preprocessor symbols.
```

[↑ Back to docs](system_h_docs.md)

### `big`

```
 * curl_setup.h, without actually needing to include curl.h internally.
 * If some day this section would grow big enough, all this should be moved
 *...
```

[↑ Back to docs](system_h_docs.md)

### `bit`

```
 *
 * For any given platform/compiler curl_off_t must be typedef'ed to a 64-bit
 * wide signed integral data type. The width of this data type must re...
```

[↑ Back to docs](system_h_docs.md)

### `build`

```
 * size of off_t is independent of large file support settings. Keep your
 * build on the safe side avoiding an off_t gating. If you have a 64-bit
 * ...
```

[↑ Back to docs](system_h_docs.md)

### `builds`

```
# if ! defined(__LP64)
   /* Required for 32-bit NonStop builds only. */
#  define CURL_TYPEOF_CURL_OFF_T     long long
```

[↑ Back to docs](system_h_docs.md)

### `built`

```
 * In order to differentiate between platforms/compilers/architectures use
 * only compiler built in predefined preprocessor symbols.
 *
```

[↑ Back to docs](system_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_h_docs.md)

### `CURLINC_OFF_T_C_HLPR1`

```
#  define CURLINC_OFF_T_C_HLPR2(x) x
#  define CURLINC_OFF_T_C_HLPR1(x) CURLINC_OFF_T_C_HLPR2(x)
#  define CURL_OFF_T_C(Val)  CURLINC_OFF_T_C_HLPR1(Va...
```

[↑ Back to docs](system_h_docs.md)

### `CURLINC_OFF_T_C_HLPR2`

```
#if defined(__BORLANDC__) && (__BORLANDC__ == 0x0551)
#  define CURLINC_OFF_T_C_HLPR2(x) x
#  define CURLINC_OFF_T_C_HLPR1(x) CURLINC_OFF_T_C_HLPR2(x)
```

[↑ Back to docs](system_h_docs.md)

### `CURLINC_SYSTEM_H`

```
#ifndef CURLINC_SYSTEM_H
#define CURLINC_SYSTEM_H
```

[↑ Back to docs](system_h_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
#    define CURL_TYPEOF_CURL_OFF_T     long long
#    define CURL_FORMAT_CURL_OFF_T     "lld"
#    define CURL_FORMAT_CURL_OFF_TU    "llu"
```

[↑ Back to docs](system_h_docs.md)

### `CURL_FORMAT_CURL_OFF_TU`

```
#    define CURL_FORMAT_CURL_OFF_T     "lld"
#    define CURL_FORMAT_CURL_OFF_TU    "llu"
#    define CURL_SUFFIX_CURL_OFF_T     LL
```

[↑ Back to docs](system_h_docs.md)

### `CURL_ISOCPP`

```
/*
 * CURL_ISOCPP and CURL_OFF_T_C definitions are done here in order to allow
 * these to be visible and exported by the external libcurl interface A...
```

[↑ Back to docs](system_h_docs.md)

### `CURL_OFF_TU_C`

```
                             CURLINC_OFF_T_C_HLPR1(CURL_SUFFIX_CURL_OFF_T)
#  define CURL_OFF_TU_C(Val) CURLINC_OFF_T_C_HLPR1(Val) ## \
              ...
```

[↑ Back to docs](system_h_docs.md)

### `CURL_OFF_T_C`

```
/*
 * CURL_ISOCPP and CURL_OFF_T_C definitions are done here in order to allow
 * these to be visible and exported by the external libcurl interface A...
```

[↑ Back to docs](system_h_docs.md)

### `CURL_PULL_SYS_POLL_H`

```
/* AIX needs <sys/poll.h> */
#define CURL_PULL_SYS_POLL_H
#endif
```

[↑ Back to docs](system_h_docs.md)

### `CURL_PULL_SYS_SOCKET_H`

```
#    define CURL_PULL_SYS_TYPES_H      1
#    define CURL_PULL_SYS_SOCKET_H     1
#  else                /* Local (or Little) C Compiler */
```

[↑ Back to docs](system_h_docs.md)

### `CURL_PULL_SYS_TYPES_H`

```
#    define CURL_TYPEOF_CURL_SOCKLEN_T socklen_t
#    define CURL_PULL_SYS_TYPES_H      1
#    define CURL_PULL_SYS_SOCKET_H     1
```

[↑ Back to docs](system_h_docs.md)

### `CURL_SUFFIX_CURL_OFF_T`

```
#    define CURL_FORMAT_CURL_OFF_TU    "llu"
#    define CURL_SUFFIX_CURL_OFF_T     LL
#    define CURL_SUFFIX_CURL_OFF_TU    ULL
```

[↑ Back to docs](system_h_docs.md)

### `CURL_SUFFIX_CURL_OFF_TU`

```
#    define CURL_SUFFIX_CURL_OFF_T     LL
#    define CURL_SUFFIX_CURL_OFF_TU    ULL
#  else
```

[↑ Back to docs](system_h_docs.md)

### `CURL_TYPEOF_CURL_OFF_T`

```
#  if defined(__DJGPP__) && (__DJGPP__ > 1)
#    define CURL_TYPEOF_CURL_OFF_T     long long
#    define CURL_FORMAT_CURL_OFF_T     "lld"
```

[↑ Back to docs](system_h_docs.md)

### `CURL_TYPEOF_CURL_SOCKLEN_T`

```
#  endif
#  define CURL_TYPEOF_CURL_SOCKLEN_T int

```

[↑ Back to docs](system_h_docs.md)

### `Collection`

```
#elif defined(__LCC__)
#  if defined(__MCST__) /* MCST eLbrus Compiler Collection */
#    define CURL_TYPEOF_CURL_OFF_T     long
```

[↑ Back to docs](system_h_docs.md)

### `Compiler`

```
#elif defined(__LCC__)
#  if defined(__MCST__) /* MCST eLbrus Compiler Collection */
#    define CURL_TYPEOF_CURL_OFF_T     long
```

[↑ Back to docs](system_h_docs.md)

### `ConditionalMacros`

```
#elif defined(macintosh)
#  include <ConditionalMacros.h>
#  if TYPE_LONGLONG
```

[↑ Back to docs](system_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](system_h_docs.md)

### `can`

```
 * if an existing section is reused for a different one and later on the
 * original is adjusted, probably the piggybacking one can be adversely
 * ch...
```

[↑ Back to docs](system_h_docs.md)

### `carefully`

```
 * by ISO/ANSI C and C++. Some compilers support it without setting __STDC__
 * or  __cplusplus so we need to carefully check for them too.
 */
```

[↑ Back to docs](system_h_docs.md)

### `changed`

```
 * original is adjusted, probably the piggybacking one can be adversely
 * changed.
 *
```

[↑ Back to docs](system_h_docs.md)

### `check`

```
 * by ISO/ANSI C and C++. Some compilers support it without setting __STDC__
 * or  __cplusplus so we need to carefully check for them too.
 */
```

[↑ Back to docs](system_h_docs.md)

### `compatible`

```
  defined(__ILEC400__)
  /* This compiler is believed to have an ISO compatible preprocessor */
#define CURL_ISOCPP
```

[↑ Back to docs](system_h_docs.md)

### `compiler`

```
/*
 * Try to keep one section per platform, compiler and architecture, otherwise,
 * if an existing section is reused for a different one and later on...
```

[↑ Back to docs](system_h_docs.md)

### `compilers`

```
 *
 * In order to differentiate between platforms/compilers/architectures use
 * only compiler built in predefined preprocessor symbols.
```

[↑ Back to docs](system_h_docs.md)

### `constant`

```
 * wide signed integral data type. The width of this data type must remain
 * constant and independent of any possible large file support settings.
 *
```

[↑ Back to docs](system_h_docs.md)

### `constants`

```
/*
 * Macros for minimum-width signed and unsigned curl_off_t integer constants.
 */
```

[↑ Back to docs](system_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](system_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_h_docs.md)

### `curl_off_t`

```
 *
 * curl_off_t
 * ----------
```

[↑ Back to docs](system_h_docs.md)

### `curl_setup`

```
 * while also making them visible to the library internals, simply including
 * curl_setup.h, without actually needing to include curl.h internally.
 ...
```

[↑ Back to docs](system_h_docs.md)

### `curl_socklen_t`

```

/* Data type definition of curl_socklen_t. */
#ifdef CURL_TYPEOF_CURL_SOCKLEN_T
```

[↑ Back to docs](system_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](system_h_docs.md)

### `Data`

```

/* Data type definition of curl_socklen_t. */
#ifdef CURL_TYPEOF_CURL_SOCKLEN_T
```

[↑ Back to docs](system_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](system_h_docs.md)

### `data`

```
 * For any given platform/compiler curl_off_t must be typedef'ed to a 64-bit
 * wide signed integral data type. The width of this data type must remai...
```

[↑ Back to docs](system_h_docs.md)

### `day`

```
 * curl_setup.h, without actually needing to include curl.h internally.
 * If some day this section would grow big enough, all this should be moved
 *...
```

[↑ Back to docs](system_h_docs.md)

### `deeper`

```
 * build on the safe side avoiding an off_t gating. If you have a 64-bit
 * off_t then take for sure that another 64-bit data type exists, dig deeper
...
```

[↑ Back to docs](system_h_docs.md)

### `define`

```
#ifndef CURLINC_SYSTEM_H
#define CURLINC_SYSTEM_H
/***************************************************************************
```

[↑ Back to docs](system_h_docs.md)

### `defined`

```
 * In order to differentiate between platforms/compilers/architectures use
 * only compiler built in predefined preprocessor symbols.
 *
```

[↑ Back to docs](system_h_docs.md)

### `definition`

```
/* CURL_PULL_SYS_TYPES_H is defined above when inclusion of header file  */
/* sys/types.h is required here to properly make type definitions below. *...
```

[↑ Back to docs](system_h_docs.md)

### `definitions`

```
/* CURL_PULL_SYS_TYPES_H is defined above when inclusion of header file  */
/* sys/types.h is required here to properly make type definitions below. *...
```

[↑ Back to docs](system_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_h_docs.md)

### `different`

```
 * Try to keep one section per platform, compiler and architecture, otherwise,
 * if an existing section is reused for a different one and later on th...
```

[↑ Back to docs](system_h_docs.md)

### `differentiate`

```
 *
 * In order to differentiate between platforms/compilers/architectures use
 * only compiler built in predefined preprocessor symbols.
```

[↑ Back to docs](system_h_docs.md)

### `dig`

```
 * build on the safe side avoiding an off_t gating. If you have a 64-bit
 * off_t then take for sure that another 64-bit data type exists, dig deeper
...
```

[↑ Back to docs](system_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](system_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_h_docs.md)

### `done`

```
/*
 * CURL_ISOCPP and CURL_OFF_T_C definitions are done here in order to allow
 * these to be visible and exported by the external libcurl interface A...
```

[↑ Back to docs](system_h_docs.md)


## E

### `ENTRY`

```
/* ===================================== */
/*    KEEP MSVC THE PENULTIMATE ENTRY    */
/* ===================================== */
```

[↑ Back to docs](system_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](system_h_docs.md)

### `elif`

```

#elif defined(__SALFORDC__)
#  define CURL_TYPEOF_CURL_OFF_T     long
```

[↑ Back to docs](system_h_docs.md)

### `else`

```
#    define CURL_SUFFIX_CURL_OFF_TU    ULL
#  else
#    define CURL_TYPEOF_CURL_OFF_T     long
```

[↑ Back to docs](system_h_docs.md)

### `endif`

```
#    define CURL_SUFFIX_CURL_OFF_TU    UL
#  endif
#  define CURL_TYPEOF_CURL_SOCKLEN_T int
```

[↑ Back to docs](system_h_docs.md)

### `enough`

```
 * curl_setup.h, without actually needing to include curl.h internally.
 * If some day this section would grow big enough, all this should be moved
 *...
```

[↑ Back to docs](system_h_docs.md)

### `exception`

```
 *
 * As an exception to the above, curl_off_t shall be typedef'ed to a 32-bit
 * wide signed integral data type if there is no 64-bit type.
```

[↑ Back to docs](system_h_docs.md)

### `existing`

```
 * Try to keep one section per platform, compiler and architecture, otherwise,
 * if an existing section is reused for a different one and later on th...
```

[↑ Back to docs](system_h_docs.md)

### `exists`

```
 * build on the safe side avoiding an off_t gating. If you have a 64-bit
 * off_t then take for sure that another 64-bit data type exists, dig deeper
...
```

[↑ Back to docs](system_h_docs.md)

### `exported`

```
 * CURL_ISOCPP and CURL_OFF_T_C definitions are done here in order to allow
 * these to be visible and exported by the external libcurl interface API,...
```

[↑ Back to docs](system_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](system_h_docs.md)

### `external`

```
 * CURL_ISOCPP and CURL_OFF_T_C definitions are done here in order to allow
 * these to be visible and exported by the external libcurl interface API,...
```

[↑ Back to docs](system_h_docs.md)


## F

### `Figure`

```
/*
 * Figure out if we can use the ## preprocessor operator, which is supported
 * by ISO/ANSI C and C++. Some compilers support it without setting __...
```

[↑ Back to docs](system_h_docs.md)

### `For`

```
 *
 * For any given platform/compiler curl_off_t must be typedef'ed to a 64-bit
 * wide signed integral data type. The width of this data type must re...
```

[↑ Back to docs](system_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_h_docs.md)

### `find`

```
 * off_t then take for sure that another 64-bit data type exists, dig deeper
 * and you will find it.
 *
```

[↑ Back to docs](system_h_docs.md)

### `for`

```
/*
 * Try to keep one section per platform, compiler and architecture, otherwise,
 * if an existing section is reused for a different one and later on...
```

[↑ Back to docs](system_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](system_h_docs.md)


## G

### `GCC`

```
/* ===================================== */
/*    KEEP GENERIC GCC THE LAST ENTRY    */
/* ===================================== */
```

[↑ Back to docs](system_h_docs.md)

### `GENERIC`

```
/* ===================================== */
/*    KEEP GENERIC GCC THE LAST ENTRY    */
/* ===================================== */
```

[↑ Back to docs](system_h_docs.md)

### `gating`

```
 * size of off_t is independent of large file support settings. Keep your
 * build on the safe side avoiding an off_t gating. If you have a 64-bit
 * ...
```

[↑ Back to docs](system_h_docs.md)

### `general`

```
 *
 * As a general rule, curl_off_t shall not be mapped to off_t. This rule shall
 * only be violated if off_t is the only 64-bit data type available ...
```

[↑ Back to docs](system_h_docs.md)

### `generic`

```
#else
/* generic "safe guess" on old 32-bit style */
# define CURL_TYPEOF_CURL_OFF_T     long
```

[↑ Back to docs](system_h_docs.md)

### `given`

```
 *
 * For any given platform/compiler curl_off_t must be typedef'ed to a 64-bit
 * wide signed integral data type. The width of this data type must re...
```

[↑ Back to docs](system_h_docs.md)

### `grow`

```
 * curl_setup.h, without actually needing to include curl.h internally.
 * If some day this section would grow big enough, all this should be moved
 *...
```

[↑ Back to docs](system_h_docs.md)

### `guess`

```
#else
/* generic "safe guess" on old 32-bit style */
# define CURL_TYPEOF_CURL_OFF_T     long
```

[↑ Back to docs](system_h_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](system_h_docs.md)

### `header`

```

/* CURL_PULL_SYS_TYPES_H is defined above when inclusion of header file  */
/* sys/types.h is required here to properly make type definitions below. ...
```

[↑ Back to docs](system_h_docs.md)

### `here`

```
 * As an exception to the above, curl_off_t shall be typedef'ed to a 32-bit
 * wide signed integral data type if there is no 64-bit type.
 *
```

[↑ Back to docs](system_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](system_h_docs.md)


## I

### `I64d`

```
#    define CURL_TYPEOF_CURL_OFF_T     __int64
#    define CURL_FORMAT_CURL_OFF_T     "I64d"
#    define CURL_FORMAT_CURL_OFF_TU    "I64u"
```

[↑ Back to docs](system_h_docs.md)

### `I64u`

```
#    define CURL_FORMAT_CURL_OFF_T     "I64d"
#    define CURL_FORMAT_CURL_OFF_TU    "I64u"
#    define CURL_SUFFIX_CURL_OFF_T     i64
```

[↑ Back to docs](system_h_docs.md)

### `IBM`

```
#elif defined(__370__)
#  if defined(__IBMC__) || defined(__IBMCPP__)
#    if defined(_ILP32)
```

[↑ Back to docs](system_h_docs.md)

### `ISO`

```
/*
 * CURL_ISOCPP and CURL_OFF_T_C definitions are done here in order to allow
 * these to be visible and exported by the external libcurl interface A...
```

[↑ Back to docs](system_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](system_h_docs.md)

### `i64`

```
#    define CURL_FORMAT_CURL_OFF_TU    "I64u"
#    define CURL_SUFFIX_CURL_OFF_T     i64
#    define CURL_SUFFIX_CURL_OFF_TU    ui64
```

[↑ Back to docs](system_h_docs.md)

### `ifdef`

```

#ifdef _AIX
/* AIX needs <sys/poll.h> */
```

[↑ Back to docs](system_h_docs.md)

### `ifndef`

```
#ifndef CURLINC_SYSTEM_H
#define CURLINC_SYSTEM_H
```

[↑ Back to docs](system_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](system_h_docs.md)

### `include`

```
#elif defined(macintosh)
#  include <ConditionalMacros.h>
#  if TYPE_LONGLONG
```

[↑ Back to docs](system_h_docs.md)

### `including`

```
 * these to be visible and exported by the external libcurl interface API,
 * while also making them visible to the library internals, simply includin...
```

[↑ Back to docs](system_h_docs.md)

### `inclusion`

```

/* CURL_PULL_SYS_TYPES_H is defined above when inclusion of header file  */
/* sys/types.h is required here to properly make type definitions below. ...
```

[↑ Back to docs](system_h_docs.md)

### `independent`

```
 * wide signed integral data type. The width of this data type must remain
 * constant and independent of any possible large file support settings.
 *
```

[↑ Back to docs](system_h_docs.md)

### `int`

```
 * For any given platform/compiler curl_off_t must be typedef'ed to a 64-bit
 * wide signed integral data type. The width of this data type must remai...
```

[↑ Back to docs](system_h_docs.md)

### `integer`

```
/*
 * Macros for minimum-width signed and unsigned curl_off_t integer constants.
 */
```

[↑ Back to docs](system_h_docs.md)

### `integral`

```
 * For any given platform/compiler curl_off_t must be typedef'ed to a 64-bit
 * wide signed integral data type. The width of this data type must remai...
```

[↑ Back to docs](system_h_docs.md)

### `interface`

```
 * CURL_ISOCPP and CURL_OFF_T_C definitions are done here in order to allow
 * these to be visible and exported by the external libcurl interface API,...
```

[↑ Back to docs](system_h_docs.md)

### `internally`

```
 * while also making them visible to the library internals, simply including
 * curl_setup.h, without actually needing to include curl.h internally.
 ...
```

[↑ Back to docs](system_h_docs.md)

### `internals`

```
 * these to be visible and exported by the external libcurl interface API,
 * while also making them visible to the library internals, simply includin...
```

[↑ Back to docs](system_h_docs.md)

### `inttypes`

```
#elif defined(__MINGW32__)
#  include <inttypes.h>
#  define CURL_TYPEOF_CURL_OFF_T     long long
```

[↑ Back to docs](system_h_docs.md)

### `its`

```
 * If some day this section would grow big enough, all this should be moved
 * to its own header file.
 */
```

[↑ Back to docs](system_h_docs.md)


## K

### `KEEP`

```
/* ===================================== */
/*    KEEP MSVC THE PENULTIMATE ENTRY    */
/* ===================================== */
```

[↑ Back to docs](system_h_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](system_h_docs.md)

### `Keep`

```
 * only be violated if off_t is the only 64-bit data type available and the
 * size of off_t is independent of large file support settings. Keep your
...
```

[↑ Back to docs](system_h_docs.md)

### `keep`

```
/*
 * Try to keep one section per platform, compiler and architecture, otherwise,
 * if an existing section is reused for a different one and later on...
```

[↑ Back to docs](system_h_docs.md)

### `known`

```

#elif defined(__TINYC__) /* also known as tcc */
#  define CURL_TYPEOF_CURL_OFF_T     long long
```

[↑ Back to docs](system_h_docs.md)


## L

### `LAST`

```
/* ===================================== */
/*    KEEP GENERIC GCC THE LAST ENTRY    */
/* ===================================== */
```

[↑ Back to docs](system_h_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](system_h_docs.md)

### `Little`

```
#    define CURL_PULL_SYS_SOCKET_H     1
#  else                /* Local (or Little) C Compiler */
#    define CURL_TYPEOF_CURL_OFF_T     long
```

[↑ Back to docs](system_h_docs.md)

### `Local`

```
#    define CURL_PULL_SYS_SOCKET_H     1
#  else                /* Local (or Little) C Compiler */
#    define CURL_TYPEOF_CURL_OFF_T     long
```

[↑ Back to docs](system_h_docs.md)

### `large`

```
 * wide signed integral data type. The width of this data type must remain
 * constant and independent of any possible large file support settings.
 *
```

[↑ Back to docs](system_h_docs.md)

### `later`

```
 * Try to keep one section per platform, compiler and architecture, otherwise,
 * if an existing section is reused for a different one and later on th...
```

[↑ Back to docs](system_h_docs.md)

### `libcurl`

```
 * CURL_ISOCPP and CURL_OFF_T_C definitions are done here in order to allow
 * these to be visible and exported by the external libcurl interface API,...
```

[↑ Back to docs](system_h_docs.md)

### `library`

```
 * these to be visible and exported by the external libcurl interface API,
 * while also making them visible to the library internals, simply includin...
```

[↑ Back to docs](system_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_h_docs.md)

### `lld`

```
#    define CURL_TYPEOF_CURL_OFF_T     long long
#    define CURL_FORMAT_CURL_OFF_T     "lld"
#    define CURL_FORMAT_CURL_OFF_TU    "llu"
```

[↑ Back to docs](system_h_docs.md)

### `llu`

```
#    define CURL_FORMAT_CURL_OFF_T     "lld"
#    define CURL_FORMAT_CURL_OFF_TU    "llu"
#    define CURL_SUFFIX_CURL_OFF_T     LL
```

[↑ Back to docs](system_h_docs.md)

### `long`

```
#  if defined(__DJGPP__) && (__DJGPP__ > 1)
#    define CURL_TYPEOF_CURL_OFF_T     long long
#    define CURL_FORMAT_CURL_OFF_T     "lld"
```

[↑ Back to docs](system_h_docs.md)


## M

### `MCST`

```
#elif defined(__LCC__)
#  if defined(__MCST__) /* MCST eLbrus Compiler Collection */
#    define CURL_TYPEOF_CURL_OFF_T     long
```

[↑ Back to docs](system_h_docs.md)

### `MSVC`

```
/* ===================================== */
/*    KEEP MSVC THE PENULTIMATE ENTRY    */
/* ===================================== */
```

[↑ Back to docs](system_h_docs.md)

### `Macros`

```
#elif defined(macintosh)
#  include <ConditionalMacros.h>
#  if TYPE_LONGLONG
```

[↑ Back to docs](system_h_docs.md)

### `macintosh`

```

#elif defined(macintosh)
#  include <ConditionalMacros.h>
```

[↑ Back to docs](system_h_docs.md)

### `make`

```
/* CURL_PULL_SYS_TYPES_H is defined above when inclusion of header file  */
/* sys/types.h is required here to properly make type definitions below. *...
```

[↑ Back to docs](system_h_docs.md)

### `making`

```
 * these to be visible and exported by the external libcurl interface API,
 * while also making them visible to the library internals, simply includin...
```

[↑ Back to docs](system_h_docs.md)

### `mapped`

```
 *
 * As a general rule, curl_off_t shall not be mapped to off_t. This rule shall
 * only be violated if off_t is the only 64-bit data type available ...
```

[↑ Back to docs](system_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_h_docs.md)

### `minimum`

```
/*
 * Macros for minimum-width signed and unsigned curl_off_t integer constants.
 */
```

[↑ Back to docs](system_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_h_docs.md)

### `moved`

```
 * curl_setup.h, without actually needing to include curl.h internally.
 * If some day this section would grow big enough, all this should be moved
 *...
```

[↑ Back to docs](system_h_docs.md)

### `must`

```
 *
 * For any given platform/compiler curl_off_t must be typedef'ed to a 64-bit
 * wide signed integral data type. The width of this data type must re...
```

[↑ Back to docs](system_h_docs.md)


## N

### `NOT`

```
#else
  /* This compiler is believed NOT to have an ISO compatible preprocessor */
#undef CURL_ISOCPP
```

[↑ Back to docs](system_h_docs.md)

### `NonStop`

```
# if ! defined(__LP64)
   /* Required for 32-bit NonStop builds only. */
#  define CURL_TYPEOF_CURL_OFF_T     long long
```

[↑ Back to docs](system_h_docs.md)

### `need`

```
#ifdef _AIX
/* AIX needs <sys/poll.h> */
#define CURL_PULL_SYS_POLL_H
```

[↑ Back to docs](system_h_docs.md)

### `needing`

```
 * while also making them visible to the library internals, simply including
 * curl_setup.h, without actually needing to include curl.h internally.
 ...
```

[↑ Back to docs](system_h_docs.md)

### `needs`

```
#ifdef _AIX
/* AIX needs <sys/poll.h> */
#define CURL_PULL_SYS_POLL_H
```

[↑ Back to docs](system_h_docs.md)

### `not`

```
 *
 * As a general rule, curl_off_t shall not be mapped to off_t. This rule shall
 * only be violated if off_t is the only 64-bit data type available ...
```

[↑ Back to docs](system_h_docs.md)


## O

### `Oracle`

```

#elif defined(__SUNPRO_C) || defined(__SUNPRO_CC) /* Oracle Solaris Studio */
#  if !defined(__LP64) && (defined(__ILP32) ||                         ...
```

[↑ Back to docs](system_h_docs.md)

### `off_t`

```
 *
 * curl_off_t
 * ----------
```

[↑ Back to docs](system_h_docs.md)

### `old`

```
#else
/* generic "safe guess" on old 32-bit style */
# define CURL_TYPEOF_CURL_OFF_T     long
```

[↑ Back to docs](system_h_docs.md)

### `one`

```
/*
 * Try to keep one section per platform, compiler and architecture, otherwise,
 * if an existing section is reused for a different one and later on...
```

[↑ Back to docs](system_h_docs.md)

### `only`

```
 * In order to differentiate between platforms/compilers/architectures use
 * only compiler built in predefined preprocessor symbols.
 *
```

[↑ Back to docs](system_h_docs.md)

### `operator`

```
/*
 * Figure out if we can use the ## preprocessor operator, which is supported
 * by ISO/ANSI C and C++. Some compilers support it without setting __...
```

[↑ Back to docs](system_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_h_docs.md)

### `order`

```
 *
 * In order to differentiate between platforms/compilers/architectures use
 * only compiler built in predefined preprocessor symbols.
```

[↑ Back to docs](system_h_docs.md)

### `original`

```
 * if an existing section is reused for a different one and later on the
 * original is adjusted, probably the piggybacking one can be adversely
 * ch...
```

[↑ Back to docs](system_h_docs.md)

### `otherwise`

```
/*
 * Try to keep one section per platform, compiler and architecture, otherwise,
 * if an existing section is reused for a different one and later on...
```

[↑ Back to docs](system_h_docs.md)

### `out`

```
 * while also making them visible to the library internals, simply including
 * curl_setup.h, without actually needing to include curl.h internally.
 ...
```

[↑ Back to docs](system_h_docs.md)

### `own`

```

#elif defined(__TINYC__) /* also known as tcc */
#  define CURL_TYPEOF_CURL_OFF_T     long long
```

[↑ Back to docs](system_h_docs.md)


## P

### `PENULTIMATE`

```
/* ===================================== */
/*    KEEP MSVC THE PENULTIMATE ENTRY    */
/* ===================================== */
```

[↑ Back to docs](system_h_docs.md)

### `PRId64`

```
#  define CURL_TYPEOF_CURL_OFF_T     long long
#  define CURL_FORMAT_CURL_OFF_T     PRId64
#  define CURL_FORMAT_CURL_OFF_TU    PRIu64
```

[↑ Back to docs](system_h_docs.md)

### `PRIu64`

```
#  define CURL_FORMAT_CURL_OFF_T     PRId64
#  define CURL_FORMAT_CURL_OFF_TU    PRIu64
#  define CURL_SUFFIX_CURL_OFF_T     LL
```

[↑ Back to docs](system_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](system_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_h_docs.md)

### `per`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](system_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](system_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](system_h_docs.md)

### `piggybacking`

```
 * if an existing section is reused for a different one and later on the
 * original is adjusted, probably the piggybacking one can be adversely
 * ch...
```

[↑ Back to docs](system_h_docs.md)

### `platform`

```
/*
 * Try to keep one section per platform, compiler and architecture, otherwise,
 * if an existing section is reused for a different one and later on...
```

[↑ Back to docs](system_h_docs.md)

### `platforms`

```
 *
 * In order to differentiate between platforms/compilers/architectures use
 * only compiler built in predefined preprocessor symbols.
```

[↑ Back to docs](system_h_docs.md)

### `poll`

```
#ifdef _AIX
/* AIX needs <sys/poll.h> */
#define CURL_PULL_SYS_POLL_H
```

[↑ Back to docs](system_h_docs.md)

### `possible`

```
 * wide signed integral data type. The width of this data type must remain
 * constant and independent of any possible large file support settings.
 *
```

[↑ Back to docs](system_h_docs.md)

### `predefined`

```
 * In order to differentiate between platforms/compilers/architectures use
 * only compiler built in predefined preprocessor symbols.
 *
```

[↑ Back to docs](system_h_docs.md)

### `preprocessor`

```
 * In order to differentiate between platforms/compilers/architectures use
 * only compiler built in predefined preprocessor symbols.
 *
```

[↑ Back to docs](system_h_docs.md)

### `probably`

```
 * if an existing section is reused for a different one and later on the
 * original is adjusted, probably the piggybacking one can be adversely
 * ch...
```

[↑ Back to docs](system_h_docs.md)

### `properly`

```
/* CURL_PULL_SYS_TYPES_H is defined above when inclusion of header file  */
/* sys/types.h is required here to properly make type definitions below. *...
```

[↑ Back to docs](system_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_h_docs.md)


## R

### `Required`

```
# if ! defined(__LP64)
   /* Required for 32-bit NonStop builds only. */
#  define CURL_TYPEOF_CURL_OFF_T     long long
```

[↑ Back to docs](system_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_h_docs.md)

### `remain`

```
 * For any given platform/compiler curl_off_t must be typedef'ed to a 64-bit
 * wide signed integral data type. The width of this data type must remai...
```

[↑ Back to docs](system_h_docs.md)

### `required`

```
/* CURL_PULL_SYS_TYPES_H is defined above when inclusion of header file  */
/* sys/types.h is required here to properly make type definitions below. *...
```

[↑ Back to docs](system_h_docs.md)

### `reused`

```
 * Try to keep one section per platform, compiler and architecture, otherwise,
 * if an existing section is reused for a different one and later on th...
```

[↑ Back to docs](system_h_docs.md)

### `rule`

```
 *
 * As a general rule, curl_off_t shall not be mapped to off_t. This rule shall
 * only be violated if off_t is the only 64-bit data type available ...
```

[↑ Back to docs](system_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](system_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](system_h_docs.md)

### `Solaris`

```

#elif defined(__SUNPRO_C) || defined(__SUNPRO_CC) /* Oracle Solaris Studio */
#  if !defined(__LP64) && (defined(__ILP32) ||                         ...
```

[↑ Back to docs](system_h_docs.md)

### `Some`

```
 * Figure out if we can use the ## preprocessor operator, which is supported
 * by ISO/ANSI C and C++. Some compilers support it without setting __STD...
```

[↑ Back to docs](system_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](system_h_docs.md)

### `Studio`

```

#elif defined(__SUNPRO_C) || defined(__SUNPRO_CC) /* Oracle Solaris Studio */
#  if !defined(__LP64) && (defined(__ILP32) ||                         ...
```

[↑ Back to docs](system_h_docs.md)

### `Suffix`

```
#  ifdef CURL_ISOCPP
#    define CURLINC_OFF_T_C_HLPR2(Val,Suffix) Val ## Suffix
#  else
```

[↑ Back to docs](system_h_docs.md)

### `safe`

```
 * size of off_t is independent of large file support settings. Keep your
 * build on the safe side avoiding an off_t gating. If you have a 64-bit
 * ...
```

[↑ Back to docs](system_h_docs.md)

### `section`

```
/*
 * Try to keep one section per platform, compiler and architecture, otherwise,
 * if an existing section is reused for a different one and later on...
```

[↑ Back to docs](system_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_h_docs.md)

### `setting`

```
 * wide signed integral data type. The width of this data type must remain
 * constant and independent of any possible large file support settings.
 *
```

[↑ Back to docs](system_h_docs.md)

### `settings`

```
 * wide signed integral data type. The width of this data type must remain
 * constant and independent of any possible large file support settings.
 *
```

[↑ Back to docs](system_h_docs.md)

### `shall`

```
 *
 * As an exception to the above, curl_off_t shall be typedef'ed to a 32-bit
 * wide signed integral data type if there is no 64-bit type.
```

[↑ Back to docs](system_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_h_docs.md)

### `side`

```
 * size of off_t is independent of large file support settings. Keep your
 * build on the safe side avoiding an off_t gating. If you have a 64-bit
 * ...
```

[↑ Back to docs](system_h_docs.md)

### `signed`

```
 * For any given platform/compiler curl_off_t must be typedef'ed to a 64-bit
 * wide signed integral data type. The width of this data type must remai...
```

[↑ Back to docs](system_h_docs.md)

### `simply`

```
 * these to be visible and exported by the external libcurl interface API,
 * while also making them visible to the library internals, simply includin...
```

[↑ Back to docs](system_h_docs.md)

### `size`

```
 * only be violated if off_t is the only 64-bit data type available and the
 * size of off_t is independent of large file support settings. Keep your
...
```

[↑ Back to docs](system_h_docs.md)

### `socket`

```
/* CURL_PULL_SYS_SOCKET_H is defined above when inclusion of header file  */
/* sys/socket.h is required here to properly make type definitions below....
```

[↑ Back to docs](system_h_docs.md)

### `socklen_t`

```
#    define CURL_SUFFIX_CURL_OFF_TU    UL
#    define CURL_TYPEOF_CURL_SOCKLEN_T socklen_t
#    define CURL_PULL_SYS_TYPES_H      1
```

[↑ Back to docs](system_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_h_docs.md)

### `some`

```
 * curl_setup.h, without actually needing to include curl.h internally.
 * If some day this section would grow big enough, all this should be moved
 *...
```

[↑ Back to docs](system_h_docs.md)

### `style`

```
#else
/* generic "safe guess" on old 32-bit style */
# define CURL_TYPEOF_CURL_OFF_T     long
```

[↑ Back to docs](system_h_docs.md)

### `support`

```
 * wide signed integral data type. The width of this data type must remain
 * constant and independent of any possible large file support settings.
 *
```

[↑ Back to docs](system_h_docs.md)

### `supported`

```
/*
 * Figure out if we can use the ## preprocessor operator, which is supported
 * by ISO/ANSI C and C++. Some compilers support it without setting __...
```

[↑ Back to docs](system_h_docs.md)

### `sure`

```
 * build on the safe side avoiding an off_t gating. If you have a 64-bit
 * off_t then take for sure that another 64-bit data type exists, dig deeper
...
```

[↑ Back to docs](system_h_docs.md)

### `symbols`

```
 * In order to differentiate between platforms/compilers/architectures use
 * only compiler built in predefined preprocessor symbols.
 *
```

[↑ Back to docs](system_h_docs.md)

### `sys`

```
#ifdef _AIX
/* AIX needs <sys/poll.h> */
#define CURL_PULL_SYS_POLL_H
```

[↑ Back to docs](system_h_docs.md)


## T

### `THE`

```
/* ===================================== */
/*    KEEP MSVC THE PENULTIMATE ENTRY    */
/* ===================================== */
```

[↑ Back to docs](system_h_docs.md)

### `TPF`

```

#elif defined(TPF)
#  define CURL_TYPEOF_CURL_OFF_T     long
```

[↑ Back to docs](system_h_docs.md)

### `TYPE_LONGLONG`

```
#  include <ConditionalMacros.h>
#  if TYPE_LONGLONG
#    define CURL_TYPEOF_CURL_OFF_T     long long
```

[↑ Back to docs](system_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_h_docs.md)

### `Try`

```
/*
 * Try to keep one section per platform, compiler and architecture, otherwise,
 * if an existing section is reused for a different one and later on...
```

[↑ Back to docs](system_h_docs.md)

### `take`

```
 * build on the safe side avoiding an off_t gating. If you have a 64-bit
 * off_t then take for sure that another 64-bit data type exists, dig deeper
...
```

[↑ Back to docs](system_h_docs.md)

### `tcc`

```

#elif defined(__TINYC__) /* also known as tcc */
#  define CURL_TYPEOF_CURL_OFF_T     long long
```

[↑ Back to docs](system_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_h_docs.md)

### `that`

```
 * build on the safe side avoiding an off_t gating. If you have a 64-bit
 * off_t then take for sure that another 64-bit data type exists, dig deeper
...
```

[↑ Back to docs](system_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_h_docs.md)

### `them`

```
 * these to be visible and exported by the external libcurl interface API,
 * while also making them visible to the library internals, simply includin...
```

[↑ Back to docs](system_h_docs.md)

### `then`

```
 * build on the safe side avoiding an off_t gating. If you have a 64-bit
 * off_t then take for sure that another 64-bit data type exists, dig deeper
...
```

[↑ Back to docs](system_h_docs.md)

### `there`

```
 * As an exception to the above, curl_off_t shall be typedef'ed to a 32-bit
 * wide signed integral data type if there is no 64-bit type.
 *
```

[↑ Back to docs](system_h_docs.md)

### `these`

```
 * CURL_ISOCPP and CURL_OFF_T_C definitions are done here in order to allow
 * these to be visible and exported by the external libcurl interface API,...
```

[↑ Back to docs](system_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_h_docs.md)

### `too`

```
 * by ISO/ANSI C and C++. Some compilers support it without setting __STDC__
 * or  __cplusplus so we need to carefully check for them too.
 */
```

[↑ Back to docs](system_h_docs.md)

### `type`

```
 *
 * For any given platform/compiler curl_off_t must be typedef'ed to a 64-bit
 * wide signed integral data type. The width of this data type must re...
```

[↑ Back to docs](system_h_docs.md)

### `typedef`

```
 *
 * For any given platform/compiler curl_off_t must be typedef'ed to a 64-bit
 * wide signed integral data type. The width of this data type must re...
```

[↑ Back to docs](system_h_docs.md)

### `types`

```
#elif defined(__MINGW32__)
#  include <inttypes.h>
#  define CURL_TYPEOF_CURL_OFF_T     long long
```

[↑ Back to docs](system_h_docs.md)


## U

### `ULL`

```
#    define CURL_SUFFIX_CURL_OFF_T     LL
#    define CURL_SUFFIX_CURL_OFF_TU    ULL
#  else
```

[↑ Back to docs](system_h_docs.md)

### `ui64`

```
#    define CURL_SUFFIX_CURL_OFF_T     i64
#    define CURL_SUFFIX_CURL_OFF_TU    ui64
#  endif
```

[↑ Back to docs](system_h_docs.md)

### `undef`

```
  /* This compiler is believed NOT to have an ISO compatible preprocessor */
#undef CURL_ISOCPP
#endif
```

[↑ Back to docs](system_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](system_h_docs.md)

### `unsigned`

```
#  endif
#  define CURL_TYPEOF_CURL_SOCKLEN_T unsigned int

```

[↑ Back to docs](system_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_h_docs.md)


## V

### `Val`

```
#  define CURLINC_OFF_T_C_HLPR1(x) CURLINC_OFF_T_C_HLPR2(x)
#  define CURL_OFF_T_C(Val)  CURLINC_OFF_T_C_HLPR1(Val) ## \
                             ...
```

[↑ Back to docs](system_h_docs.md)

### `violated`

```
 * As a general rule, curl_off_t shall not be mapped to off_t. This rule shall
 * only be violated if off_t is the only 64-bit data type available and...
```

[↑ Back to docs](system_h_docs.md)

### `visible`

```
 * CURL_ISOCPP and CURL_OFF_T_C definitions are done here in order to allow
 * these to be visible and exported by the external libcurl interface API,...
```

[↑ Back to docs](system_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](system_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](system_h_docs.md)

### `when`

```

/* CURL_PULL_SYS_TYPES_H is defined above when inclusion of header file  */
/* sys/types.h is required here to properly make type definitions below. ...
```

[↑ Back to docs](system_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](system_h_docs.md)

### `while`

```
 * these to be visible and exported by the external libcurl interface API,
 * while also making them visible to the library internals, simply includin...
```

[↑ Back to docs](system_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](system_h_docs.md)

### `wide`

```
 * For any given platform/compiler curl_off_t must be typedef'ed to a 64-bit
 * wide signed integral data type. The width of this data type must remai...
```

[↑ Back to docs](system_h_docs.md)

### `width`

```
 * For any given platform/compiler curl_off_t must be typedef'ed to a 64-bit
 * wide signed integral data type. The width of this data type must remai...
```

[↑ Back to docs](system_h_docs.md)

### `will`

```
 * off_t then take for sure that another 64-bit data type exists, dig deeper
 * and you will find it.
 *
```

[↑ Back to docs](system_h_docs.md)

### `without`

```
 * while also making them visible to the library internals, simply including
 * curl_setup.h, without actually needing to include curl.h internally.
 ...
```

[↑ Back to docs](system_h_docs.md)

### `would`

```
 * curl_setup.h, without actually needing to include curl.h internally.
 * If some day this section would grow big enough, all this should be moved
 *...
```

[↑ Back to docs](system_h_docs.md)


## X

### `xlc`

```

#elif defined(__xlc__) /* IBM xlc compiler */
#  if !defined(_LP64)
```

[↑ Back to docs](system_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](system_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](system_h_docs.md)

### `your`

```
 * only be violated if off_t is the only 64-bit data type available and the
 * size of off_t is independent of large file support settings. Keep your
...
```

[↑ Back to docs](system_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
