# Keywords Index: hostip4.c

**Source:** `third_party/curl/lib/hostip4.c`
**Total Keywords:** 436

---


## A

### `AIX`

```
#elif defined(HAVE_GETHOSTBYNAME_R_3)
  /* AIX, Digital Unix/Tru64, HPUX 10, more? */

```

[↑ Back to docs](hostip4_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostip4_c_docs.md)

### `Alas`

```
   * This would not be such a big problem if older versions would not
   * sometimes return EAGAIN on a common failure case. Alas, we cannot
   * assu...
```

[↑ Back to docs](hostip4_c_docs.md)

### `Albert`

```

    /* August 22nd, 2000: Albert Chin-A-Young brought an updated version
     * that should work! September 20: Richard Prescott worked on the buffer
```

[↑ Back to docs](hostip4_c_docs.md)

### `August`

```

    /* August 22nd, 2000: Albert Chin-A-Young brought an updated version
     * that should work! September 20: Richard Prescott worked on the buffer
```

[↑ Back to docs](hostip4_c_docs.md)

### `accordingly`

```
 * the HAVE_GETHOSTBYNAME_R_3, HAVE_GETHOSTBYNAME_R_5 or
 * HAVE_GETHOSTBYNAME_R_6 defines accordingly. Note that HAVE_GETADDRBYNAME
 * has the corres...
```

[↑ Back to docs](hostip4_c_docs.md)

### `actual`

```
   * call, but instead several of the pointers in the hostent structs will
   * point to the same actual data! This have the unfortunate down-side tha...
```

[↑ Back to docs](hostip4_c_docs.md)

### `actually`

```
     * calling Curl_addrinfo_copy() that subsequent realloc()s down the new
     * memory area to the actually used amount.
     */
```

[↑ Back to docs](hostip4_c_docs.md)

### `address`

```
  if(conn->ip_version == CURL_IPRESOLVE_V6)
    /* An IPv6 address was requested and we cannot get/use one */
    return FALSE;
```

[↑ Back to docs](hostip4_c_docs.md)

### `addrinfo`

```
/*
 * Curl_getaddrinfo() - the IPv4 synchronous version.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `ai_family`

```
  memset(&hints, 0, sizeof(hints));
  hints.ai_family = PF_INET;
  hints.ai_socktype = SOCK_STREAM;
```

[↑ Back to docs](hostip4_c_docs.md)

### `ai_socktype`

```
  hints.ai_family = PF_INET;
  hints.ai_socktype = SOCK_STREAM;
  if(port) {
```

[↑ Back to docs](hostip4_c_docs.md)

### `all`

```
 * This is used for both synchronous and asynchronous resolver builds,
 * implying that only threadsafe code and function calls may be used.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `alloc`

```

  buf = calloc(1, CURL_HOSTENT_SIZE);
  if(!buf)
```

[↑ Back to docs](hostip4_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `always`

```
     * we cannot realloc down the huge alloc without doing closer analysis of
     * the returned data. Thus, we always use CURL_HOSTENT_SIZE for ever...
```

[↑ Back to docs](hostip4_c_docs.md)

### `amount`

```
     * calling Curl_addrinfo_copy() that subsequent realloc()s down the new
     * memory area to the actually used amount.
     */
```

[↑ Back to docs](hostip4_c_docs.md)

### `analysis`

```
     * Since we do not know how big buffer this particular lookup required,
     * we cannot realloc down the huge alloc without doing closer analysis...
```

[↑ Back to docs](hostip4_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip4_c_docs.md)

### `any`

```
  /*
   * gethostbyname_r() is the preferred resolve function for many platforms.
   * Since there are three different versions of it, the following c...
```

[↑ Back to docs](hostip4_c_docs.md)

### `anyone`

```
   *
   * If anyone has a better fix, please tell us!
   *
```

[↑ Back to docs](hostip4_c_docs.md)

### `anyway`

```
                                                  sizeof(struct hostent)));
    h_errnop = SOCKERRNO; /* we do not deal with this, but set it anyway *...
```

[↑ Back to docs](hostip4_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip4_c_docs.md)

### `area`

```
   * and more recent versions have a "completely thread-safe"[*] libc where
   * all the data is stored in thread-specific memory areas making calls t...
```

[↑ Back to docs](hostip4_c_docs.md)

### `areas`

```
   * and more recent versions have a "completely thread-safe"[*] libc where
   * all the data is stored in thread-specific memory areas making calls t...
```

[↑ Back to docs](hostip4_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](hostip4_c_docs.md)

### `assume`

```
   * sometimes return EAGAIN on a common failure case. Alas, we cannot
   * assume that EAGAIN *or* ERANGE means ERANGE for any given version of
   * ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `asynchronous`

```
 *
 * This is used for both synchronous and asynchronous resolver builds,
 * implying that only threadsafe code and function calls may be used.
```

[↑ Back to docs](hostip4_c_docs.md)

### `attempt`

```
 * gethostbyname_r() is the thread-safe version of the gethostbyname()
 * function. When we build for plain IPv4, we attempt to use this
 * function. ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip4_c_docs.md)


## B

### `BYNAME_R_3`

```
 * detect which one this platform supports in the configure script and set up
 * the HAVE_GETHOSTBYNAME_R_3, HAVE_GETHOSTBYNAME_R_5 or
 * HAVE_GETHOST...
```

[↑ Back to docs](hostip4_c_docs.md)

### `BYNAME_R_5`

```
 * detect which one this platform supports in the configure script and set up
 * the HAVE_GETHOSTBYNAME_R_3, HAVE_GETHOSTBYNAME_R_5 or
 * HAVE_GETHOST...
```

[↑ Back to docs](hostip4_c_docs.md)

### `BYNAME_R_6`

```
 * the HAVE_GETHOSTBYNAME_R_3, HAVE_GETHOSTBYNAME_R_5 or
 * HAVE_GETHOSTBYNAME_R_6 defines accordingly. Note that HAVE_GETADDRBYNAME
 * has the corres...
```

[↑ Back to docs](hostip4_c_docs.md)

### `Bjorn`

```
 * The original code to this function was from the Dancer source code, written
 * by Bjorn Reese, it has since been patched and modified considerably....
```

[↑ Back to docs](hostip4_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostip4_c_docs.md)

### `because`

```

  /* For AIX 4.3 or later, we do not use gethostbyname_r() at all, because of
   * the plain fact that it does not return unique full buffers on each
```

[↑ Back to docs](hostip4_c_docs.md)

### `been`

```
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
 */
```

[↑ Back to docs](hostip4_c_docs.md)

### `behavior`

```
                      &h_errnop);
  /* Redhat 8, using glibc 2.2.93 changed the behavior. Now all of a
   * sudden this function returns EAGAIN if the...
```

[↑ Back to docs](hostip4_c_docs.md)

### `better`

```
   *
   * If anyone has a better fix, please tell us!
   *
```

[↑ Back to docs](hostip4_c_docs.md)

### `beyond`

```
   * fail for older glibc versions that return EAGAIN, until we run out of
   * buffer size (step_size grows beyond CURL_HOSTENT_SIZE).
   *
```

[↑ Back to docs](hostip4_c_docs.md)

### `big`

```
   *
   * This would not be such a big problem if older versions would not
   * sometimes return EAGAIN on a common failure case. Alas, we cannot
```

[↑ Back to docs](hostip4_c_docs.md)

### `bool`

```
 */
bool Curl_ipvalid(struct Curl_easy *data, struct connectdata *conn)
{
```

[↑ Back to docs](hostip4_c_docs.md)

### `both`

```
 *
 * This is used for both synchronous and asynchronous resolver builds,
 * implying that only threadsafe code and function calls may be used.
```

[↑ Back to docs](hostip4_c_docs.md)

### `breaks`

```
   * point to the same actual data! This have the unfortunate down-side that
   * our caching system breaks down horribly. Luckily for us though, AIX ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `brought`

```

    /* August 22nd, 2000: Albert Chin-A-Young brought an updated version
     * that should work! September 20: Richard Prescott worked on the buffer
```

[↑ Back to docs](hostip4_c_docs.md)

### `buf`

```
  struct hostent *h = NULL;
  struct hostent *buf = NULL;

```

[↑ Back to docs](hostip4_c_docs.md)

### `buffer`

```
  /*
   * The clearing of the buffer is a workaround for a gethostbyname_r bug in
   * qnx nto and it is also _required_ for some of these functions o...
```

[↑ Back to docs](hostip4_c_docs.md)

### `buffers`

```
  /* For AIX 4.3 or later, we do not use gethostbyname_r() at all, because of
   * the plain fact that it does not return unique full buffers on each
...
```

[↑ Back to docs](hostip4_c_docs.md)

### `bug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](hostip4_c_docs.md)

### `buggy`

```
   *
   * In this "buggy" version, the return code is -1 on error and 'errno'
   * is set to the ERANGE or EAGAIN code. Note that 'errno' is not a
```

[↑ Back to docs](hostip4_c_docs.md)

### `build`

```
/***********************************************************************
 * Only for plain IPv4 builds
 **********************************************...
```

[↑ Back to docs](hostip4_c_docs.md)

### `builds`

```
/***********************************************************************
 * Only for plain IPv4 builds
 **********************************************...
```

[↑ Back to docs](hostip4_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip4_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip4_c_docs.md)

### `CURLRES_AMIGA`

```
#if defined(CURLRES_IPV4) && \
   !defined(CURLRES_ARES) && !defined(CURLRES_AMIGA)

```

[↑ Back to docs](hostip4_c_docs.md)

### `CURLRES_ARES`

```
#if defined(CURLRES_IPV4) && \
   !defined(CURLRES_ARES) && !defined(CURLRES_AMIGA)

```

[↑ Back to docs](hostip4_c_docs.md)

### `CURLRES_IPV4`

```
 **********************************************************************/
#ifdef CURLRES_IPV4 /* plain IPv4 code coming up */

```

[↑ Back to docs](hostip4_c_docs.md)

### `CURLRES_SYNCH`

```

#ifdef CURLRES_SYNCH

```

[↑ Back to docs](hostip4_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```

#ifdef CURL_DISABLE_VERBOSE_STRINGS
  (void)data;
```

[↑ Back to docs](hostip4_c_docs.md)

### `CURL_HOSTENT_SIZE`

```

  buf = calloc(1, CURL_HOSTENT_SIZE);
  if(!buf)
```

[↑ Back to docs](hostip4_c_docs.md)

### `CURL_IPRESOLVE_`

```
/*
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
```

[↑ Back to docs](hostip4_c_docs.md)

### `CURL_IPRESOLVE_V6`

```
  (void)data;
  if(conn->ip_version == CURL_IPRESOLVE_V6)
    /* An IPv6 address was requested and we cannot get/use one */
```

[↑ Back to docs](hostip4_c_docs.md)

### `Chin`

```

    /* August 22nd, 2000: Albert Chin-A-Young brought an updated version
     * that should work! September 20: Richard Prescott worked on the buffer
```

[↑ Back to docs](hostip4_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `Curl_addrinfo`

```
 */
struct Curl_addrinfo *Curl_getaddrinfo(struct Curl_easy *data,
                                       const char *hostname,
```

[↑ Back to docs](hostip4_c_docs.md)

### `Curl_addrinfo_copy`

```
     * name lookup. Fixing this would require an extra malloc() and then
     * calling Curl_addrinfo_copy() that subsequent realloc()s down the new
 ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `Curl_easy`

```
 */
bool Curl_ipvalid(struct Curl_easy *data, struct connectdata *conn)
{
```

[↑ Back to docs](hostip4_c_docs.md)

### `Curl_getaddrinfo`

```
/*
 * Curl_getaddrinfo() - the IPv4 synchronous version.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `Curl_getaddrinfo_ex`

```

  (void)Curl_getaddrinfo_ex(hostname, sbufptr, &hints, &ai);

```

[↑ Back to docs](hostip4_c_docs.md)

### `Curl_he2ai`

```
  if(h) {
    ai = Curl_he2ai(h, port);

```

[↑ Back to docs](hostip4_c_docs.md)

### `Curl_ipv4_resolve_r`

```

  ai = Curl_ipv4_resolve_r(hostname, port);
  if(!ai)
```

[↑ Back to docs](hostip4_c_docs.md)

### `Curl_ipvalid`

```
/*
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
```

[↑ Back to docs](hostip4_c_docs.md)

### `caching`

```
   * point to the same actual data! This have the unfortunate down-side that
   * our caching system breaks down horribly. Luckily for us though, AIX ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `call`

```
 * This is used for both synchronous and asynchronous resolver builds,
 * implying that only threadsafe code and function calls may be used.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `calling`

```
     * name lookup. Fixing this would require an extra malloc() and then
     * calling Curl_addrinfo_copy() that subsequent realloc()s down the new
 ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `calloc`

```

  buf = calloc(1, CURL_HOSTENT_SIZE);
  if(!buf)
```

[↑ Back to docs](hostip4_c_docs.md)

### `calls`

```
 * This is used for both synchronous and asynchronous resolver builds,
 * implying that only threadsafe code and function calls may be used.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `cannot`

```
  if(conn->ip_version == CURL_IPRESOLVE_V6)
    /* An IPv6 address was requested and we cannot get/use one */
    return FALSE;
```

[↑ Back to docs](hostip4_c_docs.md)

### `case`

```
   * This would not be such a big problem if older versions would not
   * sometimes return EAGAIN on a common failure case. Alas, we cannot
   * assu...
```

[↑ Back to docs](hostip4_c_docs.md)

### `changed`

```
                      &h_errnop);
  /* Redhat 8, using glibc 2.2.93 changed the behavior. Now all of a
   * sudden this function returns EAGAIN if the...
```

[↑ Back to docs](hostip4_c_docs.md)

### `char`

```
struct Curl_addrinfo *Curl_getaddrinfo(struct Curl_easy *data,
                                       const char *hostname,
                          ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `checks`

```
/*
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
```

[↑ Back to docs](hostip4_c_docs.md)

### `clearing`

```
  /*
   * The clearing of the buffer is a workaround for a gethostbyname_r bug in
   * qnx nto and it is also _required_ for some of these functions o...
```

[↑ Back to docs](hostip4_c_docs.md)

### `closer`

```
     * Since we do not know how big buffer this particular lookup required,
     * we cannot realloc down the huge alloc without doing closer analysis...
```

[↑ Back to docs](hostip4_c_docs.md)

### `code`

```
 **********************************************************************/
#ifdef CURLRES_IPV4 /* plain IPv4 code coming up */

```

[↑ Back to docs](hostip4_c_docs.md)

### `coming`

```
 **********************************************************************/
#ifdef CURLRES_IPV4 /* plain IPv4 code coming up */

```

[↑ Back to docs](hostip4_c_docs.md)

### `common`

```
   * This would not be such a big problem if older versions would not
   * sometimes return EAGAIN on a common failure case. Alas, we cannot
   * assu...
```

[↑ Back to docs](hostip4_c_docs.md)

### `compiled`

```
  /* If the buffer is too small, it returns NULL and sets errno to
   * ERANGE. The errno is thread safe if this is compiled with
   * -D_REENTRANT as...
```

[↑ Back to docs](hostip4_c_docs.md)

### `completely`

```
   * our caching system breaks down horribly. Luckily for us though, AIX 4.3
   * and more recent versions have a "completely thread-safe"[*] libc whe...
```

[↑ Back to docs](hostip4_c_docs.md)

### `configure`

```
 * function. There are _three_ different gethostbyname_r() versions, and we
 * detect which one this platform supports in the configure script and set...
```

[↑ Back to docs](hostip4_c_docs.md)

### `conn`

```
 */
bool Curl_ipvalid(struct Curl_easy *data, struct connectdata *conn)
{
```

[↑ Back to docs](hostip4_c_docs.md)

### `connectdata`

```
 */
bool Curl_ipvalid(struct Curl_easy *data, struct connectdata *conn)
{
```

[↑ Back to docs](hostip4_c_docs.md)

### `considerably`

```
 * The original code to this function was from the Dancer source code, written
 * by Bjorn Reese, it has since been patched and modified considerably....
```

[↑ Back to docs](hostip4_c_docs.md)

### `const`

```
struct Curl_addrinfo *Curl_getaddrinfo(struct Curl_easy *data,
                                       const char *hostname,
                          ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostip4_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `corresponding`

```
 * HAVE_GETHOSTBYNAME_R_6 defines accordingly. Note that HAVE_GETADDRBYNAME
 * has the corresponding rules. This is primarily on *nix. Note that some ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](hostip4_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](hostip4_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](hostip4_c_docs.md)


## D

### `DIFFERENCE`

```
                      CURL_HOSTENT_SIZE - sizeof(struct hostent),
                      &h, /* DIFFERENCE */
                      &h_errnop);
```

[↑ Back to docs](hostip4_c_docs.md)

### `D_REENTRANT`

```
   * ERANGE. The errno is thread safe if this is compiled with
   * -D_REENTRANT as then the 'errno' variable is a macro defined to get
   * used prop...
```

[↑ Back to docs](hostip4_c_docs.md)

### `Dan`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `Dancer`

```
 *
 * The original code to this function was from the Dancer source code, written
 * by Bjorn Reese, it has since been patched and modified considerab...
```

[↑ Back to docs](hostip4_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `Digital`

```
#elif defined(HAVE_GETHOSTBYNAME_R_3)
  /* AIX, Digital Unix/Tru64, HPUX 10, more? */

```

[↑ Back to docs](hostip4_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `data`

```

#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](hostip4_c_docs.md)

### `deal`

```
                                                  sizeof(struct hostent)));
    h_errnop = SOCKERRNO; /* we do not deal with this, but set it anyway *...
```

[↑ Back to docs](hostip4_c_docs.md)

### `defined`

```

#if defined(CURLRES_IPV4) && \
   !defined(CURLRES_ARES) && !defined(CURLRES_AMIGA)
```

[↑ Back to docs](hostip4_c_docs.md)

### `defines`

```
 * the HAVE_GETHOSTBYNAME_R_3, HAVE_GETHOSTBYNAME_R_5 or
 * HAVE_GETHOSTBYNAME_R_6 defines accordingly. Note that HAVE_GETADDRBYNAME
 * has the corres...
```

[↑ Back to docs](hostip4_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip4_c_docs.md)

### `details`

```
   *
   * On October 23rd 2003, Dan C dug up more details on the mysteries of
   * gethostbyname_r() in glibc:
```

[↑ Back to docs](hostip4_c_docs.md)

### `detect`

```
 * function. There are _three_ different gethostbyname_r() versions, and we
 * detect which one this platform supports in the configure script and set...
```

[↑ Back to docs](hostip4_c_docs.md)

### `detection`

```
   *
   * This AIX 4.3 or later detection is all made in the configure script.
   *
```

[↑ Back to docs](hostip4_c_docs.md)

### `different`

```
 * function. When we build for plain IPv4, we attempt to use this
 * function. There are _three_ different gethostbyname_r() versions, and we
 * detec...
```

[↑ Back to docs](hostip4_c_docs.md)

### `dilemma`

```
     * that should work! September 20: Richard Prescott worked on the buffer
     * size dilemma.
     */
```

[↑ Back to docs](hostip4_c_docs.md)

### `discovered`

```
   * In glibc 2.2.5 the interface is different (this has also been
   * discovered in glibc 2.1.1-6 as shipped by Redhat 6). What I cannot
   * explai...
```

[↑ Back to docs](hostip4_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip4_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostip4_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip4_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `does`

```
  /* For AIX 4.3 or later, we do not use gethostbyname_r() at all, because of
   * the plain fact that it does not return unique full buffers on each
...
```

[↑ Back to docs](hostip4_c_docs.md)

### `doing`

```
     * Since we do not know how big buffer this particular lookup required,
     * we cannot realloc down the huge alloc without doing closer analysis...
```

[↑ Back to docs](hostip4_c_docs.md)

### `down`

```
   * call, but instead several of the pointers in the hostent structs will
   * point to the same actual data! This have the unfortunate down-side tha...
```

[↑ Back to docs](hostip4_c_docs.md)

### `dug`

```
   *
   * On October 23rd 2003, Dan C dug up more details on the mysteries of
   * gethostbyname_r() in glibc:
```

[↑ Back to docs](hostip4_c_docs.md)


## E

### `EAGAIN`

```
  /* Redhat 8, using glibc 2.2.93 changed the behavior. Now all of a
   * sudden this function returns EAGAIN if the given buffer size is too
   * sma...
```

[↑ Back to docs](hostip4_c_docs.md)

### `ERANGE`

```
  /* If the buffer is too small, it returns NULL and sets errno to
   * ERANGE. The errno is thread safe if this is compiled with
   * -D_REENTRANT as...
```

[↑ Back to docs](hostip4_c_docs.md)

### `each`

```
  /* For AIX 4.3 or later, we do not use gethostbyname_r() at all, because of
   * the plain fact that it does not return unique full buffers on each
...
```

[↑ Back to docs](hostip4_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `elif`

```

#elif defined(HAVE_GETHOSTBYNAME_R)
  /*
```

[↑ Back to docs](hostip4_c_docs.md)

### `else`

```
  }
  else
#elif defined(HAVE_GETHOSTBYNAME_R_6)
```

[↑ Back to docs](hostip4_c_docs.md)

### `endif`

```
#include <netinet/in.h>
#endif
#ifdef HAVE_NETDB_H
```

[↑ Back to docs](hostip4_c_docs.md)

### `errno`

```
   */
  int h_errnop;

```

[↑ Back to docs](hostip4_c_docs.md)

### `error`

```
   *
   * In this "buggy" version, the return code is -1 on error and 'errno'
   * is set to the ERANGE or EAGAIN code. Note that 'errno' is not a
```

[↑ Back to docs](hostip4_c_docs.md)

### `etc`

```
 * has the corresponding rules. This is primarily on *nix. Note that some unix
 * flavours have thread-safe versions of the plain gethostbyname() etc....
```

[↑ Back to docs](hostip4_c_docs.md)

### `even`

```
   * all the data is stored in thread-specific memory areas making calls to
   * the plain old gethostbyname() work fine even for multi-threaded
   * ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `every`

```
     * we cannot realloc down the huge alloc without doing closer analysis of
     * the returned data. Thus, we always use CURL_HOSTENT_SIZE for ever...
```

[↑ Back to docs](hostip4_c_docs.md)

### `expected`

```

    h = buf; /* result expected in h */

```

[↑ Back to docs](hostip4_c_docs.md)

### `explain`

```
   * discovered in glibc 2.1.1-6 as shipped by Redhat 6). What I cannot
   * explain, is that tests performed on glibc 2.2.4-34 and 2.2.4-32
   * (shi...
```

[↑ Back to docs](hostip4_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `extra`

```
     * the returned data. Thus, we always use CURL_HOSTENT_SIZE for every
     * name lookup. Fixing this would require an extra malloc() and then
   ...
```

[↑ Back to docs](hostip4_c_docs.md)


## F

### `FALSE`

```
    /* An IPv6 address was requested and we cannot get/use one */
    return FALSE;

```

[↑ Back to docs](hostip4_c_docs.md)

### `Fixing`

```
     * the returned data. Thus, we always use CURL_HOSTENT_SIZE for every
     * name lookup. Fixing this would require an extra malloc() and then
   ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `For`

```
   *
   * For now, we do that and thus we may call the function repeatedly and
   * fail for older glibc versions that return EAGAIN, until we run out...
```

[↑ Back to docs](hostip4_c_docs.md)

### `fact`

```
  /* For AIX 4.3 or later, we do not use gethostbyname_r() at all, because of
   * the plain fact that it does not return unique full buffers on each
...
```

[↑ Back to docs](hostip4_c_docs.md)

### `fail`

```
  if(!ai)
    infof(data, "Curl_ipv4_resolve_r failed for %s", hostname);

```

[↑ Back to docs](hostip4_c_docs.md)

### `failed`

```
  if(!ai)
    infof(data, "Curl_ipv4_resolve_r failed for %s", hostname);

```

[↑ Back to docs](hostip4_c_docs.md)

### `failure`

```
  if(!buf)
    return NULL; /* major failure */
  /*
```

[↑ Back to docs](hostip4_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip4_c_docs.md)

### `files`

```
#include "url.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](hostip4_c_docs.md)

### `fine`

```
 * the HAVE_GETHOSTBYNAME_R_3, HAVE_GETHOSTBYNAME_R_5 or
 * HAVE_GETHOSTBYNAME_R_6 defines accordingly. Note that HAVE_GETADDRBYNAME
 * has the corres...
```

[↑ Back to docs](hostip4_c_docs.md)

### `fix`

```
   *
   * If anyone has a better fix, please tell us!
   *
```

[↑ Back to docs](hostip4_c_docs.md)

### `flavours`

```
 * has the corresponding rules. This is primarily on *nix. Note that some unix
 * flavours have thread-safe versions of the plain gethostbyname() etc....
```

[↑ Back to docs](hostip4_c_docs.md)

### `following`

```
   * gethostbyname_r() is the preferred resolve function for many platforms.
   * Since there are three different versions of it, the following code i...
```

[↑ Back to docs](hostip4_c_docs.md)

### `for`

```
/***********************************************************************
 * Only for plain IPv4 builds
 **********************************************...
```

[↑ Back to docs](hostip4_c_docs.md)

### `found`

```
   *
   * [*] = much later we have found out that it is not at all "completely
   * thread-safe", but at least the gethostbyname() function is.
```

[↑ Back to docs](hostip4_c_docs.md)

### `free`

```
    h = NULL; /* set return code to NULL */
    free(buf);
  }
```

[↑ Back to docs](hostip4_c_docs.md)

### `from`

```
 *
 * The original code to this function was from the Dancer source code, written
 * by Bjorn Reese, it has since been patched and modified considerab...
```

[↑ Back to docs](hostip4_c_docs.md)

### `full`

```
  /* For AIX 4.3 or later, we do not use gethostbyname_r() at all, because of
   * the plain fact that it does not return unique full buffers on each
...
```

[↑ Back to docs](hostip4_c_docs.md)

### `function`

```
 *
 * The original code to this function was from the Dancer source code, written
 * by Bjorn Reese, it has since been patched and modified considerab...
```

[↑ Back to docs](hostip4_c_docs.md)

### `functions`

```
   * The clearing of the buffer is a workaround for a gethostbyname_r bug in
   * qnx nto and it is also _required_ for some of these functions on som...
```

[↑ Back to docs](hostip4_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](hostip4_c_docs.md)


## G

### `get`

```
  if(conn->ip_version == CURL_IPRESOLVE_V6)
    /* An IPv6 address was requested and we cannot get/use one */
    return FALSE;
```

[↑ Back to docs](hostip4_c_docs.md)

### `getaddrinfo`

```
/*
 * Curl_getaddrinfo() - the IPv4 synchronous version.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `gethostbyname`

```
 *
 * gethostbyname_r() is the thread-safe version of the gethostbyname()
 * function. When we build for plain IPv4, we attempt to use this
```

[↑ Back to docs](hostip4_c_docs.md)

### `gethostbyname_r`

```
 *
 * gethostbyname_r() is the thread-safe version of the gethostbyname()
 * function. When we build for plain IPv4, we attempt to use this
```

[↑ Back to docs](hostip4_c_docs.md)

### `given`

```
  /* Redhat 8, using glibc 2.2.93 changed the behavior. Now all of a
   * sudden this function returns EAGAIN if the given buffer size is too
   * sma...
```

[↑ Back to docs](hostip4_c_docs.md)

### `glibc`

```
                      &h_errnop);
  /* Redhat 8, using glibc 2.2.93 changed the behavior. Now all of a
   * sudden this function returns EAGAIN if the...
```

[↑ Back to docs](hostip4_c_docs.md)

### `grows`

```
   * fail for older glibc versions that return EAGAIN, until we run out of
   * buffer size (step_size grows beyond CURL_HOSTENT_SIZE).
   *
```

[↑ Back to docs](hostip4_c_docs.md)


## H

### `HAVE_`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](hostip4_c_docs.md)

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](hostip4_c_docs.md)

### `HAVE_GETADDRBYNAME`

```
 * the HAVE_GETHOSTBYNAME_R_3, HAVE_GETHOSTBYNAME_R_5 or
 * HAVE_GETHOSTBYNAME_R_6 defines accordingly. Note that HAVE_GETADDRBYNAME
 * has the corres...
```

[↑ Back to docs](hostip4_c_docs.md)

### `HAVE_GETADDRINFO`

```
{
#if !(defined(HAVE_GETADDRINFO) && defined(HAVE_GETADDRINFO_THREADSAFE)) && \
   defined(HAVE_GETHOSTBYNAME_R_3)
```

[↑ Back to docs](hostip4_c_docs.md)

### `HAVE_GETADDRINFO_THREADSAFE`

```
{
#if !(defined(HAVE_GETADDRINFO) && defined(HAVE_GETADDRINFO_THREADSAFE)) && \
   defined(HAVE_GETHOSTBYNAME_R_3)
```

[↑ Back to docs](hostip4_c_docs.md)

### `HAVE_GETHOSTBYNAME_R`

```
 * detect which one this platform supports in the configure script and set up
 * the HAVE_GETHOSTBYNAME_R_3, HAVE_GETHOSTBYNAME_R_5 or
 * HAVE_GETHOST...
```

[↑ Back to docs](hostip4_c_docs.md)

### `HAVE_GETHOSTBYNAME_R_3`

```
 * detect which one this platform supports in the configure script and set up
 * the HAVE_GETHOSTBYNAME_R_3, HAVE_GETHOSTBYNAME_R_5 or
 * HAVE_GETHOST...
```

[↑ Back to docs](hostip4_c_docs.md)

### `HAVE_GETHOSTBYNAME_R_5`

```
 * detect which one this platform supports in the configure script and set up
 * the HAVE_GETHOSTBYNAME_R_3, HAVE_GETHOSTBYNAME_R_5 or
 * HAVE_GETHOST...
```

[↑ Back to docs](hostip4_c_docs.md)

### `HAVE_GETHOSTBYNAME_R_6`

```
 * the HAVE_GETHOSTBYNAME_R_3, HAVE_GETHOSTBYNAME_R_5 or
 * HAVE_GETHOSTBYNAME_R_6 defines accordingly. Note that HAVE_GETADDRBYNAME
 * has the corres...
```

[↑ Back to docs](hostip4_c_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](hostip4_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](hostip4_c_docs.md)

### `HPUX`

```
#elif defined(HAVE_GETHOSTBYNAME_R_3)
  /* AIX, Digital Unix/Tru64, HPUX 10, more? */

```

[↑ Back to docs](hostip4_c_docs.md)

### `Hansen`

```
   *
   * Troels Walsted Hansen helped us work this out on March 3rd, 2003.
   *
```

[↑ Back to docs](hostip4_c_docs.md)

### `Here`

```
  /*
   * Here is code for platforms that do not have a thread safe
   * getaddrinfo() nor gethostbyname_r() function or for which
```

[↑ Back to docs](hostip4_c_docs.md)

### `h_errnop`

```
   */
  int h_errnop;

```

[↑ Back to docs](hostip4_c_docs.md)

### `has`

```
#include "hostip.h"
#include "hash.h"
#include "share.h"
```

[↑ Back to docs](hostip4_c_docs.md)

### `hash`

```
#include "hostip.h"
#include "hash.h"
#include "share.h"
```

[↑ Back to docs](hostip4_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip4_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `helped`

```
   *
   * Troels Walsted Hansen helped us work this out on March 3rd, 2003.
   *
```

[↑ Back to docs](hostip4_c_docs.md)

### `hints`

```
#if defined(HAVE_GETADDRINFO) && defined(HAVE_GETADDRINFO_THREADSAFE)
  struct addrinfo hints;
  char sbuf[12];
```

[↑ Back to docs](hostip4_c_docs.md)

### `horribly`

```
   * point to the same actual data! This have the unfortunate down-side that
   * our caching system breaks down horribly. Luckily for us though, AIX ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `hostent`

```
  struct Curl_addrinfo *ai = NULL;
  struct hostent *h = NULL;
  struct hostent *buf = NULL;
```

[↑ Back to docs](hostip4_c_docs.md)

### `hostent_data`

```
  if(CURL_HOSTENT_SIZE >=
     (sizeof(struct hostent) + sizeof(struct hostent_data))) {

```

[↑ Back to docs](hostip4_c_docs.md)

### `hostip`

```
#include "sendf.h"
#include "hostip.h"
#include "hash.h"
```

[↑ Back to docs](hostip4_c_docs.md)

### `hostname`

```
struct Curl_addrinfo *Curl_getaddrinfo(struct Curl_easy *data,
                                       const char *hostname,
                          ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `how`

```
   * explain, is that tests performed on glibc 2.2.4-34 and 2.2.4-32
   * (shipped/upgraded by Redhat 7.2) do not show this behavior!
   *
```

[↑ Back to docs](hostip4_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `huge`

```
     * Since we do not know how big buffer this particular lookup required,
     * we cannot realloc down the huge alloc without doing closer analysis...
```

[↑ Back to docs](hostip4_c_docs.md)


## I

### `IPv4`

```
/***********************************************************************
 * Only for plain IPv4 builds
 **********************************************...
```

[↑ Back to docs](hostip4_c_docs.md)

### `IPv6`

```
  if(conn->ip_version == CURL_IPRESOLVE_V6)
    /* An IPv6 address was requested and we cannot get/use one */
    return FALSE;
```

[↑ Back to docs](hostip4_c_docs.md)

### `IRIX`

```
#if defined(HAVE_GETHOSTBYNAME_R_5)
  /* Solaris, IRIX and more */
  h = gethostbyname_r(hostname,
```

[↑ Back to docs](hostip4_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `ifdef`

```
 **********************************************************************/
#ifdef CURLRES_IPV4 /* plain IPv4 code coming up */

```

[↑ Back to docs](hostip4_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `implying`

```
 * This is used for both synchronous and asynchronous resolver builds,
 * implying that only threadsafe code and function calls may be used.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](hostip4_c_docs.md)

### `inet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](hostip4_c_docs.md)

### `infof`

```
  if(!ai)
    infof(data, "Curl_ipv4_resolve_r failed for %s", hostname);

```

[↑ Back to docs](hostip4_c_docs.md)

### `instead`

```
   * the plain fact that it does not return unique full buffers on each
   * call, but instead several of the pointers in the hostent structs will
   ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](hostip4_c_docs.md)

### `interface`

```
   *
   * In glibc 2.2.5 the interface is different (this has also been
   * discovered in glibc 2.1.1-6 as shipped by Redhat 6). What I cannot
```

[↑ Back to docs](hostip4_c_docs.md)

### `interfaces`

```

    /* This is the worst kind of the different gethostbyname_r() interfaces.
     * Since we do not know how big buffer this particular lookup requir...
```

[↑ Back to docs](hostip4_c_docs.md)

### `ip_version`

```
  (void)data;
  if(conn->ip_version == CURL_IPRESOLVE_V6)
    /* An IPv6 address was requested and we cannot get/use one */
```

[↑ Back to docs](hostip4_c_docs.md)

### `ipv4`

```

  ai = Curl_ipv4_resolve_r(hostname, port);
  if(!ai)
```

[↑ Back to docs](hostip4_c_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip4_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `kind`

```

    /* This is the worst kind of the different gethostbyname_r() interfaces.
     * Since we do not know how big buffer this particular lookup requir...
```

[↑ Back to docs](hostip4_c_docs.md)

### `know`

```
   * sudden this function returns EAGAIN if the given buffer size is too
   * small. Previous versions are known to return ERANGE for the same
   * pr...
```

[↑ Back to docs](hostip4_c_docs.md)

### `known`

```
   * sudden this function returns EAGAIN if the given buffer size is too
   * small. Previous versions are known to return ERANGE for the same
   * pr...
```

[↑ Back to docs](hostip4_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `Linux`

```
#elif defined(HAVE_GETHOSTBYNAME_R_6)
  /* Linux */

```

[↑ Back to docs](hostip4_c_docs.md)

### `Luckily`

```
   * point to the same actual data! This have the unfortunate down-side that
   * our caching system breaks down horribly. Luckily for us though, AIX ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `last`

```
#include "url.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](hostip4_c_docs.md)

### `later`

```

  /* For AIX 4.3 or later, we do not use gethostbyname_r() at all, because of
   * the plain fact that it does not return unique full buffers on each
```

[↑ Back to docs](hostip4_c_docs.md)

### `least`

```
   * [*] = much later we have found out that it is not at all "completely
   * thread-safe", but at least the gethostbyname() function is.
   */
```

[↑ Back to docs](hostip4_c_docs.md)

### `libc`

```
                      &h_errnop);
  /* Redhat 8, using glibc 2.2.93 changed the behavior. Now all of a
   * sudden this function returns EAGAIN if the...
```

[↑ Back to docs](hostip4_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip4_c_docs.md)

### `lookup`

```
    /* This is the worst kind of the different gethostbyname_r() interfaces.
     * Since we do not know how big buffer this particular lookup require...
```

[↑ Back to docs](hostip4_c_docs.md)


## M

### `March`

```
   *
   * Troels Walsted Hansen helped us work this out on March 3rd, 2003.
   *
```

[↑ Back to docs](hostip4_c_docs.md)

### `macro`

```
   * ERANGE. The errno is thread safe if this is compiled with
   * -D_REENTRANT as then the 'errno' variable is a macro defined to get
   * used prop...
```

[↑ Back to docs](hostip4_c_docs.md)

### `made`

```
   *
   * This AIX 4.3 or later detection is all made in the configure script.
   *
```

[↑ Back to docs](hostip4_c_docs.md)

### `major`

```
  if(!buf)
    return NULL; /* major failure */
  /*
```

[↑ Back to docs](hostip4_c_docs.md)

### `making`

```
   * and more recent versions have a "completely thread-safe"[*] libc where
   * all the data is stored in thread-specific memory areas making calls t...
```

[↑ Back to docs](hostip4_c_docs.md)

### `malloc`

```
     * the returned data. Thus, we always use CURL_HOSTENT_SIZE for every
     * name lookup. Fixing this would require an extra malloc() and then
   ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `many`

```
  /*
   * gethostbyname_r() is the preferred resolve function for many platforms.
   * Since there are three different versions of it, the following c...
```

[↑ Back to docs](hostip4_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip4_c_docs.md)

### `means`

```
   * sometimes return EAGAIN on a common failure case. Alas, we cannot
   * assume that EAGAIN *or* ERANGE means ERANGE for any given version of
   * ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](hostip4_c_docs.md)

### `memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](hostip4_c_docs.md)

### `memset`

```

  memset(&hints, 0, sizeof(hints));
  hints.ai_family = PF_INET;
```

[↑ Back to docs](hostip4_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip4_c_docs.md)

### `might`

```
/*
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
```

[↑ Back to docs](hostip4_c_docs.md)

### `modified`

```
 * The original code to this function was from the Dancer source code, written
 * by Bjorn Reese, it has since been patched and modified considerably....
```

[↑ Back to docs](hostip4_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip4_c_docs.md)

### `more`

```
#if defined(HAVE_GETHOSTBYNAME_R_5)
  /* Solaris, IRIX and more */
  h = gethostbyname_r(hostname,
```

[↑ Back to docs](hostip4_c_docs.md)

### `msnprintf`

```
  if(port) {
    msnprintf(sbuf, sizeof(sbuf), "%d", port);
    sbufptr = sbuf;
```

[↑ Back to docs](hostip4_c_docs.md)

### `much`

```
   *
   * [*] = much later we have found out that it is not at all "completely
   * thread-safe", but at least the gethostbyname() function is.
```

[↑ Back to docs](hostip4_c_docs.md)

### `multi`

```
   * all the data is stored in thread-specific memory areas making calls to
   * the plain old gethostbyname() work fine even for multi-threaded
   * ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `mysteries`

```
   *
   * On October 23rd 2003, Dan C dug up more details on the mysteries of
   * gethostbyname_r() in glibc:
```

[↑ Back to docs](hostip4_c_docs.md)


## N

### `NULL`

```
{
  struct Curl_addrinfo *ai = NULL;

```

[↑ Back to docs](hostip4_c_docs.md)

### `Note`

```
 * the HAVE_GETHOSTBYNAME_R_3, HAVE_GETHOSTBYNAME_R_5 or
 * HAVE_GETHOSTBYNAME_R_6 defines accordingly. Note that HAVE_GETADDRBYNAME
 * has the corres...
```

[↑ Back to docs](hostip4_c_docs.md)

### `Now`

```
                      &h_errnop);
  /* Redhat 8, using glibc 2.2.93 changed the behavior. Now all of a
   * sudden this function returns EAGAIN if the...
```

[↑ Back to docs](hostip4_c_docs.md)

### `name`

```
 *
 * gethostbyname_r() is the thread-safe version of the gethostbyname()
 * function. When we build for plain IPv4, we attempt to use this
```

[↑ Back to docs](hostip4_c_docs.md)

### `netdb`

```
#ifdef HAVE_NETDB_H
#include <netdb.h>
#endif
```

[↑ Back to docs](hostip4_c_docs.md)

### `netinet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](hostip4_c_docs.md)

### `new`

```
     * name lookup. Fixing this would require an extra malloc() and then
     * calling Curl_addrinfo_copy() that subsequent realloc()s down the new
 ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `nix`

```
 * HAVE_GETHOSTBYNAME_R_6 defines accordingly. Note that HAVE_GETADDRBYNAME
 * has the corresponding rules. This is primarily on *nix. Note that some ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `nor`

```
   * Here is code for platforms that do not have a thread safe
   * getaddrinfo() nor gethostbyname_r() function or for which
   * gethostbyname() is ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `not`

```
  if(conn->ip_version == CURL_IPRESOLVE_V6)
    /* An IPv6 address was requested and we cannot get/use one */
    return FALSE;
```

[↑ Back to docs](hostip4_c_docs.md)

### `now`

```
   * sudden this function returns EAGAIN if the given buffer size is too
   * small. Previous versions are known to return ERANGE for the same
   * pr...
```

[↑ Back to docs](hostip4_c_docs.md)

### `nto`

```
   * The clearing of the buffer is a workaround for a gethostbyname_r bug in
   * qnx nto and it is also _required_ for some of these functions on som...
```

[↑ Back to docs](hostip4_c_docs.md)


## O

### `October`

```
   *
   * On October 23rd 2003, Dan C dug up more details on the mysteries of
   * gethostbyname_r() in glibc:
```

[↑ Back to docs](hostip4_c_docs.md)

### `Only`

```
/***********************************************************************
 * Only for plain IPv4 builds
 **********************************************...
```

[↑ Back to docs](hostip4_c_docs.md)

### `old`

```
   *
   * This would not be such a big problem if older versions would not
   * sometimes return EAGAIN on a common failure case. Alas, we cannot
```

[↑ Back to docs](hostip4_c_docs.md)

### `older`

```
   *
   * This would not be such a big problem if older versions would not
   * sometimes return EAGAIN on a common failure case. Alas, we cannot
```

[↑ Back to docs](hostip4_c_docs.md)

### `one`

```
  if(conn->ip_version == CURL_IPRESOLVE_V6)
    /* An IPv6 address was requested and we cannot get/use one */
    return FALSE;
```

[↑ Back to docs](hostip4_c_docs.md)

### `only`

```

  *waitp = 0; /* synchronous response only */

```

[↑ Back to docs](hostip4_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip4_c_docs.md)

### `or`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip4_c_docs.md)

### `order`

```
#include "url.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](hostip4_c_docs.md)

### `original`

```
 *
 * The original code to this function was from the Dancer source code, written
 * by Bjorn Reese, it has since been patched and modified considerab...
```

[↑ Back to docs](hostip4_c_docs.md)

### `our`

```
 *
 * The original code to this function was from the Dancer source code, written
 * by Bjorn Reese, it has since been patched and modified considerab...
```

[↑ Back to docs](hostip4_c_docs.md)

### `out`

```
   * For now, we do that and thus we may call the function repeatedly and
   * fail for older glibc versions that return EAGAIN, until we run out of
 ...
```

[↑ Back to docs](hostip4_c_docs.md)


## P

### `PF_INET`

```
  memset(&hints, 0, sizeof(hints));
  hints.ai_family = PF_INET;
  hints.ai_socktype = SOCK_STREAM;
```

[↑ Back to docs](hostip4_c_docs.md)

### `Prescott`

```
    /* August 22nd, 2000: Albert Chin-A-Young brought an updated version
     * that should work! September 20: Richard Prescott worked on the buffer
...
```

[↑ Back to docs](hostip4_c_docs.md)

### `Previous`

```
   * sudden this function returns EAGAIN if the given buffer size is too
   * small. Previous versions are known to return ERANGE for the same
   * pr...
```

[↑ Back to docs](hostip4_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip4_c_docs.md)

### `particular`

```
    /* This is the worst kind of the different gethostbyname_r() interfaces.
     * Since we do not know how big buffer this particular lookup require...
```

[↑ Back to docs](hostip4_c_docs.md)

### `patched`

```
 * The original code to this function was from the Dancer source code, written
 * by Bjorn Reese, it has since been patched and modified considerably....
```

[↑ Back to docs](hostip4_c_docs.md)

### `performed`

```
   * discovered in glibc 2.1.1-6 as shipped by Redhat 6). What I cannot
   * explain, is that tests performed on glibc 2.2.4-34 and 2.2.4-32
   * (shi...
```

[↑ Back to docs](hostip4_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostip4_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostip4_c_docs.md)

### `plain`

```
/***********************************************************************
 * Only for plain IPv4 builds
 **********************************************...
```

[↑ Back to docs](hostip4_c_docs.md)

### `platform`

```
 * function. There are _three_ different gethostbyname_r() versions, and we
 * detect which one this platform supports in the configure script and set...
```

[↑ Back to docs](hostip4_c_docs.md)

### `platforms`

```
  /*
   * gethostbyname_r() is the preferred resolve function for many platforms.
   * Since there are three different versions of it, the following c...
```

[↑ Back to docs](hostip4_c_docs.md)

### `please`

```
   *
   * If anyone has a better fix, please tell us!
   *
```

[↑ Back to docs](hostip4_c_docs.md)

### `point`

```
   * the plain fact that it does not return unique full buffers on each
   * call, but instead several of the pointers in the hostent structs will
   ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `pointers`

```
   * the plain fact that it does not return unique full buffers on each
   * call, but instead several of the pointers in the hostent structs will
   ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `port`

```
 * function. There are _three_ different gethostbyname_r() versions, and we
 * detect which one this platform supports in the configure script and set...
```

[↑ Back to docs](hostip4_c_docs.md)

### `preferred`

```
  /*
   * gethostbyname_r() is the preferred resolve function for many platforms.
   * Since there are three different versions of it, the following c...
```

[↑ Back to docs](hostip4_c_docs.md)

### `primarily`

```
 * HAVE_GETHOSTBYNAME_R_6 defines accordingly. Note that HAVE_GETADDRBYNAME
 * has the corresponding rules. This is primarily on *nix. Note that some ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `problem`

```
   * small. Previous versions are known to return ERANGE for the same
   * problem.
   *
```

[↑ Back to docs](hostip4_c_docs.md)

### `proceed`

```

  return TRUE; /* OK, proceed */
}
```

[↑ Back to docs](hostip4_c_docs.md)

### `programs`

```
   * the plain old gethostbyname() work fine even for multi-threaded
   * programs.
   *
```

[↑ Back to docs](hostip4_c_docs.md)

### `properly`

```
   * -D_REENTRANT as then the 'errno' variable is a macro defined to get
   * used properly for threads.
   */
```

[↑ Back to docs](hostip4_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip4_c_docs.md)


## Q

### `qnx`

```
   * The clearing of the buffer is a workaround for a gethostbyname_r bug in
   * qnx nto and it is also _required_ for some of these functions on som...
```

[↑ Back to docs](hostip4_c_docs.md)


## R

### `Redhat`

```
                      &h_errnop);
  /* Redhat 8, using glibc 2.2.93 changed the behavior. Now all of a
   * sudden this function returns EAGAIN if the...
```

[↑ Back to docs](hostip4_c_docs.md)

### `Reese`

```
 * The original code to this function was from the Dancer source code, written
 * by Bjorn Reese, it has since been patched and modified considerably....
```

[↑ Back to docs](hostip4_c_docs.md)

### `Richard`

```
    /* August 22nd, 2000: Albert Chin-A-Young brought an updated version
     * that should work! September 20: Richard Prescott worked on the buffer
...
```

[↑ Back to docs](hostip4_c_docs.md)

### `realloc`

```
     * Since we do not know how big buffer this particular lookup required,
     * we cannot realloc down the huge alloc without doing closer analysis...
```

[↑ Back to docs](hostip4_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip4_c_docs.md)

### `recent`

```
   * our caching system breaks down horribly. Luckily for us though, AIX 4.3
   * and more recent versions have a "completely thread-safe"[*] libc whe...
```

[↑ Back to docs](hostip4_c_docs.md)

### `repeatedly`

```
   *
   * For now, we do that and thus we may call the function repeatedly and
   * fail for older glibc versions that return EAGAIN, until we run out...
```

[↑ Back to docs](hostip4_c_docs.md)

### `requested`

```
  if(conn->ip_version == CURL_IPRESOLVE_V6)
    /* An IPv6 address was requested and we cannot get/use one */
    return FALSE;
```

[↑ Back to docs](hostip4_c_docs.md)

### `require`

```
/*
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
```

[↑ Back to docs](hostip4_c_docs.md)

### `required`

```
   * The clearing of the buffer is a workaround for a gethostbyname_r bug in
   * qnx nto and it is also _required_ for some of these functions on som...
```

[↑ Back to docs](hostip4_c_docs.md)

### `requirements`

```
/*
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
```

[↑ Back to docs](hostip4_c_docs.md)

### `res`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `resolve`

```

  ai = Curl_ipv4_resolve_r(hostname, port);
  if(!ai)
```

[↑ Back to docs](hostip4_c_docs.md)

### `resolver`

```
/*
 * Curl_ipv4_resolve_r() - ipv4 threadsafe resolver function.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `response`

```

  *waitp = 0; /* synchronous response only */

```

[↑ Back to docs](hostip4_c_docs.md)

### `result`

```

    h = buf; /* result expected in h */

```

[↑ Back to docs](hostip4_c_docs.md)

### `return`

```
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
 */
```

[↑ Back to docs](hostip4_c_docs.md)

### `returned`

```
     * we cannot realloc down the huge alloc without doing closer analysis of
     * the returned data. Thus, we always use CURL_HOSTENT_SIZE for ever...
```

[↑ Back to docs](hostip4_c_docs.md)

### `returns`

```
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
 */
```

[↑ Back to docs](hostip4_c_docs.md)

### `ridden`

```
   * Since there are three different versions of it, the following code is
   * somewhat #ifdef-ridden.
   */
```

[↑ Back to docs](hostip4_c_docs.md)

### `rules`

```
 * HAVE_GETHOSTBYNAME_R_6 defines accordingly. Note that HAVE_GETADDRBYNAME
 * has the corresponding rules. This is primarily on *nix. Note that some ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `run`

```
   * For now, we do that and thus we may call the function repeatedly and
   * fail for older glibc versions that return EAGAIN, until we run out of
 ...
```

[↑ Back to docs](hostip4_c_docs.md)


## S

### `SOCKERRNO`

```
                                                  sizeof(struct hostent)));
    h_errnop = SOCKERRNO; /* we do not deal with this, but set it anyway *...
```

[↑ Back to docs](hostip4_c_docs.md)

### `SOCK_STREAM`

```
  hints.ai_family = PF_INET;
  hints.ai_socktype = SOCK_STREAM;
  if(port) {
```

[↑ Back to docs](hostip4_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `September`

```
    /* August 22nd, 2000: Albert Chin-A-Young brought an updated version
     * that should work! September 20: Richard Prescott worked on the buffer
...
```

[↑ Back to docs](hostip4_c_docs.md)

### `Since`

```
   * gethostbyname_r() is the preferred resolve function for many platforms.
   * Since there are three different versions of it, the following code i...
```

[↑ Back to docs](hostip4_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostip4_c_docs.md)

### `Solaris`

```
#if defined(HAVE_GETHOSTBYNAME_R_5)
  /* Solaris, IRIX and more */
  h = gethostbyname_r(hostname,
```

[↑ Back to docs](hostip4_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `safe`

```
 *
 * gethostbyname_r() is the thread-safe version of the gethostbyname()
 * function. When we build for plain IPv4, we attempt to use this
```

[↑ Back to docs](hostip4_c_docs.md)

### `same`

```
   * sudden this function returns EAGAIN if the given buffer size is too
   * small. Previous versions are known to return ERANGE for the same
   * pr...
```

[↑ Back to docs](hostip4_c_docs.md)

### `sbuf`

```
  struct addrinfo hints;
  char sbuf[12];
  char *sbufptr = NULL;
```

[↑ Back to docs](hostip4_c_docs.md)

### `sbufptr`

```
  char sbuf[12];
  char *sbufptr = NULL;

```

[↑ Back to docs](hostip4_c_docs.md)

### `script`

```
 * function. There are _three_ different gethostbyname_r() versions, and we
 * detect which one this platform supports in the configure script and set...
```

[↑ Back to docs](hostip4_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip4_c_docs.md)

### `sendf`

```
#include "urldata.h"
#include "sendf.h"
#include "hostip.h"
```

[↑ Back to docs](hostip4_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](hostip4_c_docs.md)

### `sets`

```

  /* If the buffer is too small, it returns NULL and sets errno to
   * ERANGE. The errno is thread safe if this is compiled with
```

[↑ Back to docs](hostip4_c_docs.md)

### `several`

```
   * the plain fact that it does not return unique full buffers on each
   * call, but instead several of the pointers in the hostent structs will
   ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `share`

```
#include "hash.h"
#include "share.h"
#include "url.h"
```

[↑ Back to docs](hostip4_c_docs.md)

### `shipped`

```
   * In glibc 2.2.5 the interface is different (this has also been
   * discovered in glibc 2.1.1-6 as shipped by Redhat 6). What I cannot
   * explai...
```

[↑ Back to docs](hostip4_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip4_c_docs.md)

### `show`

```
   * explain, is that tests performed on glibc 2.2.4-34 and 2.2.4-32
   * (shipped/upgraded by Redhat 7.2) do not show this behavior!
   *
```

[↑ Back to docs](hostip4_c_docs.md)

### `side`

```
 * The original code to this function was from the Dancer source code, written
 * by Bjorn Reese, it has since been patched and modified considerably....
```

[↑ Back to docs](hostip4_c_docs.md)

### `since`

```
 * The original code to this function was from the Dancer source code, written
 * by Bjorn Reese, it has since been patched and modified considerably....
```

[↑ Back to docs](hostip4_c_docs.md)

### `size`

```

  memset(&hints, 0, sizeof(hints));
  hints.ai_family = PF_INET;
```

[↑ Back to docs](hostip4_c_docs.md)

### `sizeof`

```

  memset(&hints, 0, sizeof(hints));
  hints.ai_family = PF_INET;
```

[↑ Back to docs](hostip4_c_docs.md)

### `small`

```

  /* If the buffer is too small, it returns NULL and sets errno to
   * ERANGE. The errno is thread safe if this is compiled with
```

[↑ Back to docs](hostip4_c_docs.md)

### `smallish`

```
  else
    res = -1; /* failure, too smallish buffer size */

```

[↑ Back to docs](hostip4_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip4_c_docs.md)

### `some`

```
 * HAVE_GETHOSTBYNAME_R_6 defines accordingly. Note that HAVE_GETADDRBYNAME
 * has the corresponding rules. This is primarily on *nix. Note that some ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `sometimes`

```
   * This would not be such a big problem if older versions would not
   * sometimes return EAGAIN on a common failure case. Alas, we cannot
   * assu...
```

[↑ Back to docs](hostip4_c_docs.md)

### `somewhat`

```
   * Since there are three different versions of it, the following code is
   * somewhat #ifdef-ridden.
   */
```

[↑ Back to docs](hostip4_c_docs.md)

### `source`

```
 *
 * The original code to this function was from the Dancer source code, written
 * by Bjorn Reese, it has since been patched and modified considerab...
```

[↑ Back to docs](hostip4_c_docs.md)

### `specific`

```
   * and more recent versions have a "completely thread-safe"[*] libc where
   * all the data is stored in thread-specific memory areas making calls t...
```

[↑ Back to docs](hostip4_c_docs.md)

### `step_size`

```
   * fail for older glibc versions that return EAGAIN, until we run out of
   * buffer size (step_size grows beyond CURL_HOSTENT_SIZE).
   *
```

[↑ Back to docs](hostip4_c_docs.md)

### `stored`

```
   * and more recent versions have a "completely thread-safe"[*] libc where
   * all the data is stored in thread-specific memory areas making calls t...
```

[↑ Back to docs](hostip4_c_docs.md)

### `struct`

```
 */
bool Curl_ipvalid(struct Curl_easy *data, struct connectdata *conn)
{
```

[↑ Back to docs](hostip4_c_docs.md)

### `structs`

```
   * the plain fact that it does not return unique full buffers on each
   * call, but instead several of the pointers in the hostent structs will
   ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `subsequent`

```
     * name lookup. Fixing this would require an extra malloc() and then
     * calling Curl_addrinfo_copy() that subsequent realloc()s down the new
 ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `success`

```

  if(!res) { /* success */

```

[↑ Back to docs](hostip4_c_docs.md)

### `such`

```
   *
   * This would not be such a big problem if older versions would not
   * sometimes return EAGAIN on a common failure case. Alas, we cannot
```

[↑ Back to docs](hostip4_c_docs.md)

### `sudden`

```
  /* Redhat 8, using glibc 2.2.93 changed the behavior. Now all of a
   * sudden this function returns EAGAIN if the given buffer size is too
   * sma...
```

[↑ Back to docs](hostip4_c_docs.md)

### `supports`

```
 * function. There are _three_ different gethostbyname_r() versions, and we
 * detect which one this platform supports in the configure script and set...
```

[↑ Back to docs](hostip4_c_docs.md)

### `synchronous`

```
/*
 * Curl_getaddrinfo() - the IPv4 synchronous version.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `system`

```
   * point to the same actual data! This have the unfortunate down-side that
   * our caching system breaks down horribly. Luckily for us though, AIX ...
```

[↑ Back to docs](hostip4_c_docs.md)


## T

### `TRUE`

```
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
 */
```

[↑ Back to docs](hostip4_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip4_c_docs.md)

### `There`

```
 * function. When we build for plain IPv4, we attempt to use this
 * function. There are _three_ different gethostbyname_r() versions, and we
 * detec...
```

[↑ Back to docs](hostip4_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip4_c_docs.md)

### `Thus`

```
     * we cannot realloc down the huge alloc without doing closer analysis of
     * the returned data. Thus, we always use CURL_HOSTENT_SIZE for ever...
```

[↑ Back to docs](hostip4_c_docs.md)

### `Troels`

```
   *
   * Troels Walsted Hansen helped us work this out on March 3rd, 2003.
   *
```

[↑ Back to docs](hostip4_c_docs.md)

### `Tru64`

```
#elif defined(HAVE_GETHOSTBYNAME_R_3)
  /* AIX, Digital Unix/Tru64, HPUX 10, more? */

```

[↑ Back to docs](hostip4_c_docs.md)

### `tell`

```
   *
   * If anyone has a better fix, please tell us!
   *
```

[↑ Back to docs](hostip4_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip4_c_docs.md)

### `tests`

```
   * discovered in glibc 2.1.1-6 as shipped by Redhat 6). What I cannot
   * explain, is that tests performed on glibc 2.2.4-34 and 2.2.4-32
   * (shi...
```

[↑ Back to docs](hostip4_c_docs.md)

### `that`

```
/*
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
```

[↑ Back to docs](hostip4_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip4_c_docs.md)

### `then`

```
   * ERANGE. The errno is thread safe if this is compiled with
   * -D_REENTRANT as then the 'errno' variable is a macro defined to get
   * used prop...
```

[↑ Back to docs](hostip4_c_docs.md)

### `there`

```
   * gethostbyname_r() is the preferred resolve function for many platforms.
   * Since there are three different versions of it, the following code i...
```

[↑ Back to docs](hostip4_c_docs.md)

### `these`

```
   * The clearing of the buffer is a workaround for a gethostbyname_r bug in
   * qnx nto and it is also _required_ for some of these functions on som...
```

[↑ Back to docs](hostip4_c_docs.md)

### `they`

```
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
 */
```

[↑ Back to docs](hostip4_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip4_c_docs.md)

### `though`

```
   * point to the same actual data! This have the unfortunate down-side that
   * our caching system breaks down horribly. Luckily for us though, AIX ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `thread`

```
 *
 * gethostbyname_r() is the thread-safe version of the gethostbyname()
 * function. When we build for plain IPv4, we attempt to use this
```

[↑ Back to docs](hostip4_c_docs.md)

### `threaded`

```
   * all the data is stored in thread-specific memory areas making calls to
   * the plain old gethostbyname() work fine even for multi-threaded
   * ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `threads`

```
/*
 * Curl_ipv4_resolve_r() - ipv4 threadsafe resolver function.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `threadsafe`

```
/*
 * Curl_ipv4_resolve_r() - ipv4 threadsafe resolver function.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `three`

```
 * function. When we build for plain IPv4, we attempt to use this
 * function. There are _three_ different gethostbyname_r() versions, and we
 * detec...
```

[↑ Back to docs](hostip4_c_docs.md)

### `thus`

```
   *
   * For now, we do that and thus we may call the function repeatedly and
   * fail for older glibc versions that return EAGAIN, until we run out...
```

[↑ Back to docs](hostip4_c_docs.md)

### `too`

```

  /* If the buffer is too small, it returns NULL and sets errno to
   * ERANGE. The errno is thread safe if this is compiled with
```

[↑ Back to docs](hostip4_c_docs.md)


## U

### `Unix`

```
#elif defined(HAVE_GETHOSTBYNAME_R_3)
  /* AIX, Digital Unix/Tru64, HPUX 10, more? */

```

[↑ Back to docs](hostip4_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `unfortunate`

```
   * call, but instead several of the pointers in the hostent structs will
   * point to the same actual data! This have the unfortunate down-side tha...
```

[↑ Back to docs](hostip4_c_docs.md)

### `unique`

```
  /* For AIX 4.3 or later, we do not use gethostbyname_r() at all, because of
   * the plain fact that it does not return unique full buffers on each
...
```

[↑ Back to docs](hostip4_c_docs.md)

### `unix`

```
 * HAVE_GETHOSTBYNAME_R_6 defines accordingly. Note that HAVE_GETADDRBYNAME
 * has the corresponding rules. This is primarily on *nix. Note that some ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `until`

```
   * For now, we do that and thus we may call the function repeatedly and
   * fail for older glibc versions that return EAGAIN, until we run out of
 ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `updated`

```

    /* August 22nd, 2000: Albert Chin-A-Young brought an updated version
     * that should work! September 20: Richard Prescott worked on the buffer
```

[↑ Back to docs](hostip4_c_docs.md)

### `upgraded`

```
   * explain, is that tests performed on glibc 2.2.4-34 and 2.2.4-32
   * (shipped/upgraded by Redhat 7.2) do not show this behavior!
   *
```

[↑ Back to docs](hostip4_c_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip4_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](hostip4_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip4_c_docs.md)

### `used`

```
 *
 * This is used for both synchronous and asynchronous resolver builds,
 * implying that only threadsafe code and function calls may be used.
```

[↑ Back to docs](hostip4_c_docs.md)

### `using`

```
                      &h_errnop);
  /* Redhat 8, using glibc 2.2.93 changed the behavior. Now all of a
   * sudden this function returns EAGAIN if the...
```

[↑ Back to docs](hostip4_c_docs.md)


## V

### `variable`

```
   * ERANGE. The errno is thread safe if this is compiled with
   * -D_REENTRANT as then the 'errno' variable is a macro defined to get
   * used prop...
```

[↑ Back to docs](hostip4_c_docs.md)

### `version`

```
  (void)data;
  if(conn->ip_version == CURL_IPRESOLVE_V6)
    /* An IPv6 address was requested and we cannot get/use one */
```

[↑ Back to docs](hostip4_c_docs.md)

### `versions`

```
 * function. When we build for plain IPv4, we attempt to use this
 * function. There are _three_ different gethostbyname_r() versions, and we
 * detec...
```

[↑ Back to docs](hostip4_c_docs.md)

### `void`

```
{
  (void)data;
  if(conn->ip_version == CURL_IPRESOLVE_V6)
```

[↑ Back to docs](hostip4_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostip4_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostip4_c_docs.md)

### `Walsted`

```
   *
   * Troels Walsted Hansen helped us work this out on March 3rd, 2003.
   *
```

[↑ Back to docs](hostip4_c_docs.md)

### `What`

```
   * In glibc 2.2.5 the interface is different (this has also been
   * discovered in glibc 2.1.1-6 as shipped by Redhat 6). What I cannot
   * explai...
```

[↑ Back to docs](hostip4_c_docs.md)

### `When`

```
 * gethostbyname_r() is the thread-safe version of the gethostbyname()
 * function. When we build for plain IPv4, we attempt to use this
 * function. ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `waitp`

```
                                       int port,
                                       int *waitp)
{
```

[↑ Back to docs](hostip4_c_docs.md)

### `was`

```
  if(conn->ip_version == CURL_IPRESOLVE_V6)
    /* An IPv6 address was requested and we cannot get/use one */
    return FALSE;
```

[↑ Back to docs](hostip4_c_docs.md)

### `what`

```
/*
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
```

[↑ Back to docs](hostip4_c_docs.md)

### `where`

```
   * our caching system breaks down horribly. Luckily for us though, AIX 4.3
   * and more recent versions have a "completely thread-safe"[*] libc whe...
```

[↑ Back to docs](hostip4_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip4_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostip4_c_docs.md)

### `will`

```
   * the plain fact that it does not return unique full buffers on each
   * call, but instead several of the pointers in the hostent structs will
   ...
```

[↑ Back to docs](hostip4_c_docs.md)

### `with`

```
  /* If the buffer is too small, it returns NULL and sets errno to
   * ERANGE. The errno is thread safe if this is compiled with
   * -D_REENTRANT as...
```

[↑ Back to docs](hostip4_c_docs.md)

### `without`

```
     * Since we do not know how big buffer this particular lookup required,
     * we cannot realloc down the huge alloc without doing closer analysis...
```

[↑ Back to docs](hostip4_c_docs.md)

### `work`

```
  /*
   * The clearing of the buffer is a workaround for a gethostbyname_r bug in
   * qnx nto and it is also _required_ for some of these functions o...
```

[↑ Back to docs](hostip4_c_docs.md)

### `workaround`

```
  /*
   * The clearing of the buffer is a workaround for a gethostbyname_r bug in
   * qnx nto and it is also _required_ for some of these functions o...
```

[↑ Back to docs](hostip4_c_docs.md)

### `worked`

```
    /* August 22nd, 2000: Albert Chin-A-Young brought an updated version
     * that should work! September 20: Richard Prescott worked on the buffer
...
```

[↑ Back to docs](hostip4_c_docs.md)

### `worst`

```

    /* This is the worst kind of the different gethostbyname_r() interfaces.
     * Since we do not know how big buffer this particular lookup requir...
```

[↑ Back to docs](hostip4_c_docs.md)

### `would`

```
   *
   * This would not be such a big problem if older versions would not
   * sometimes return EAGAIN on a common failure case. Alas, we cannot
```

[↑ Back to docs](hostip4_c_docs.md)

### `written`

```
 *
 * The original code to this function was from the Dancer source code, written
 * by Bjorn Reese, it has since been patched and modified considerab...
```

[↑ Back to docs](hostip4_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip4_c_docs.md)

### `Young`

```

    /* August 22nd, 2000: Albert Chin-A-Young brought an updated version
     * that should work! September 20: Richard Prescott worked on the buffer
```

[↑ Back to docs](hostip4_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip4_c_docs.md)


## _

### `_required_`

```
   * The clearing of the buffer is a workaround for a gethostbyname_r bug in
   * qnx nto and it is also _required_ for some of these functions on som...
```

[↑ Back to docs](hostip4_c_docs.md)

### `_three_`

```
 * function. When we build for plain IPv4, we attempt to use this
 * function. There are _three_ different gethostbyname_r() versions, and we
 * detec...
```

[↑ Back to docs](hostip4_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
