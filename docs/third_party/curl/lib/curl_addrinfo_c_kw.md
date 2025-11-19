# Keywords Index: curl_addrinfo.c

**Source:** `third_party/curl/lib/curl_addrinfo.c`
**Total Keywords:** 423

---


## A

### `ADDR`

```

#ifdef HAVE_GETADDRINFO
/*
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `AF_INET`

```
    /* settle family-specific sockaddr structure size.  */
    if(ai->ai_family == AF_INET)
      ss_size = sizeof(struct sockaddr_in);
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `AF_INET6`

```
#ifdef USE_IPV6
    else if(ai->ai_family == AF_INET6)
      ss_size = sizeof(struct sockaddr_in6);
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `AF_UNIX`

```
  sa_un = (void *) ai->ai_addr;
  sa_un->sun_family = AF_UNIX;

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `Abstract`

```

  /* Abstract Unix domain socket have NULL prefix instead of suffix */
  if(abstract)
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `able`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `abstract`

```
struct Curl_addrinfo *Curl_unix2addr(const char *path, bool *longpath,
                                     bool abstract)
{
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `actually`

```
 * called once for each successful call to Curl_getaddrinfo_ex() or to
 * any function call which actually allocates a Curl_addrinfo struct.
 */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `add`

```

#include "curl_addrinfo.h"
#include "inet_pton.h"
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `addr`

```

#include "curl_addrinfo.h"
#include "inet_pton.h"
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `addr6`

```
#ifdef USE_IPV6
  struct sockaddr_in6 *addr6;
#endif
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `addrentry`

```
#endif
  } addrentry;
  char *h_addr_list[2];
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `address`

```
    size_t namelen = ai->ai_canonname ? strlen(ai->ai_canonname) + 1 : 0;
    /* ignore elements with unsupported address family, */
    /* settle fam...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `addrinfo`

```

#include "curl_addrinfo.h"
#include "inet_pton.h"
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `addrsize`

```
  char  *hoststr;
  size_t addrsize;

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `after`

```
    }
    /* put the address after the struct */
    ai->ai_addr = (void *)((char *)ai + sizeof(struct Curl_addrinfo));
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `ai_addr`

```
    /* ignore elements without required address info */
    if(!ai->ai_addr || !(ai->ai_addrlen > 0))
      continue;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `ai_addrlen`

```
    /* ignore elements without required address info */
    if(!ai->ai_addr || !(ai->ai_addrlen > 0))
      continue;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `ai_canonname`

```
  for(ai = aihead; ai != NULL; ai = ai->ai_next) {
    size_t namelen = ai->ai_canonname ? strlen(ai->ai_canonname) + 1 : 0;
    /* ignore elements wi...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `ai_family`

```
    /* settle family-specific sockaddr structure size.  */
    if(ai->ai_family == AF_INET)
      ss_size = sizeof(struct sockaddr_in);
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `ai_flags`

```

    ca->ai_flags     = ai->ai_flags;
    ca->ai_family    = ai->ai_family;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `ai_next`

```
  for(ca = cahead; ca; ca = canext) {
    canext = ca->ai_next;
    free(ca);
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `ai_protocol`

```
    ca->ai_socktype  = ai->ai_socktype;
    ca->ai_protocol  = ai->ai_protocol;
    ca->ai_addrlen   = (curl_socklen_t)ss_size;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `ai_socktype`

```
    ca->ai_family    = ai->ai_family;
    ca->ai_socktype  = ai->ai_socktype;
    ca->ai_protocol  = ai->ai_protocol;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `aihead`

```
  const struct addrinfo *ai;
  struct addrinfo *aihead;
  struct Curl_addrinfo *cafirst = NULL;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `all`

```
 * This is used to free a linked list of Curl_addrinfo structs along
 * with all its associated allocated storage. This function should be
 * called o...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `allocate`

```
 * This is used to free a linked list of Curl_addrinfo structs along
 * with all its associated allocated storage. This function should be
 * called o...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `allocated`

```
 * This is used to free a linked list of Curl_addrinfo structs along
 * with all its associated allocated storage. This function should be
 * called o...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `allocates`

```
 * called once for each successful call to Curl_getaddrinfo_ex() or to
 * any function call which actually allocates a Curl_addrinfo struct.
 */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `along`

```
 *
 * This is used to free a linked list of Curl_addrinfo structs along
 * with all its associated allocated storage. This function should be
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `always`

```
/*
 * Work-arounds the sin6_port is always zero bug on iOS 9.3.2 and Mac OS X
 * 10.11.5.
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `any`

```
 * called once for each successful call to Curl_getaddrinfo_ex() or to
 * any function call which actually allocates a Curl_addrinfo struct.
 */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `area`

```
    case AF_INET:
      addr = (void *)ai->ai_addr; /* storage area for this info */

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `around`

```
    defined(__OPTIMIZE__) && defined(__unix__) &&  defined(__i386__)
  /* workaround icc 9.1 optimizer issue */
# define vqualifier volatile
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `arounds`

```
/*
 * Work-arounds the sin6_port is always zero bug on iOS 9.3.2 and Mac OS X
 * 10.11.5.
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#  include <arpa/inet.h>
#endif
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `associated`

```
 * This is used to free a linked list of Curl_addrinfo structs along
 * with all its associated allocated storage. This function should be
 * called o...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `assume`

```

  *result = NULL; /* assume failure */

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)


## B

### `backward`

```
 *
 *   for backward compatibility:
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `bad`

```
#endif
  return NULL; /* bad input format */
}
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `becomes`

```

    /* if the return list is empty, this becomes the first element */
    if(!cafirst)
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `binary`

```
 *
 * This function takes an Internet address, in binary form, as input parameter
 * along with its address family and the string version of the addre...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `bogus`

```

    /* ignore elements with bogus address size */
    if((size_t)ai->ai_addrlen < ss_size)
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `bool`

```
 */
struct Curl_addrinfo *Curl_unix2addr(const char *path, bool *longpath,
                                     bool abstract)
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `break`

```
      error = EAI_MEMORY;
      break;
    }
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `buf`

```

struct namebuff {
  struct hostent hostentry;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `bug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `bunch`

```
 * family otherwise present in memdebug.c. I put these ones here since they
 * require a bunch of structs I did not want to include in memdebug.c
 */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `byte`

```
  else
    memcpy(sa_un->sun_path, path, path_len); /* copy NUL byte */

```

[↑ Back to docs](curl_addrinfo_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `CURLDEBUG`

```

#if defined(CURLDEBUG) && defined(HAVE_GETADDRINFO) &&  \
  defined(HAVE_FREEADDRINFO)
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `CURLE_OK`

```
#endif
  CURLcode result = CURLE_OK;
  int i;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    if(!ai) {
      result = CURLE_OUT_OF_MEMORY;
      break;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `CURL_SA_FAMILY_T`

```
#else
      addr->sin_family = (CURL_SA_FAMILY_T)(he->h_addrtype);
#endif
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `CURLcode`

```

  /* This is not a CURLcode */
  return error;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `Curl_addrinfo`

```
 *
 * This is used to free a linked list of Curl_addrinfo structs along
 * with all its associated allocated storage. This function should be
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `Curl_addrinfo_set_port`

```
 */
void Curl_addrinfo_set_port(struct Curl_addrinfo *addrinfo, int port)
{
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `Curl_freeaddrinfo`

```
/*
 * Curl_freeaddrinfo()
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `Curl_getaddrinfo_ex`

```
 * with all its associated allocated storage. This function should be
 * called once for each successful call to Curl_getaddrinfo_ex() or to
 * any fu...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `Curl_he2ai`

```
/*
 * Curl_he2ai()
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `Curl_inet_pton`

```
  struct in_addr in;
  if(Curl_inet_pton(AF_INET, address, &in) > 0)
    /* This is a dotted IP address 123.123.123.123-style */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `Curl_ip2addr`

```
/*
 * Curl_ip2addr()
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `Curl_str2addr`

```
 */
struct Curl_addrinfo *Curl_str2addr(char *address, int port)
{
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `Curl_unix2addr`

```
 */
struct Curl_addrinfo *Curl_unix2addr(const char *path, bool *longpath,
                                     bool abstract)
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `cafirst`

```
  struct addrinfo *aihead;
  struct Curl_addrinfo *cafirst = NULL;
  struct Curl_addrinfo *calast = NULL;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `cahead`

```
void
Curl_freeaddrinfo(struct Curl_addrinfo *cahead)
{
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `calast`

```
  struct Curl_addrinfo *cafirst = NULL;
  struct Curl_addrinfo *calast = NULL;
  struct Curl_addrinfo *ca;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `call`

```
 * with all its associated allocated storage. This function should be
 * called once for each successful call to Curl_getaddrinfo_ex() or to
 * any fu...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `called`

```
 * with all its associated allocated storage. This function should be
 * called once for each successful call to Curl_getaddrinfo_ex() or to
 * any fu...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `calling`

```
 *
 * The memory allocated by this function *MUST* be free'd later on calling
 * Curl_freeaddrinfo(). For each successful call to this function there
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `calloc`

```
    /* allocate memory to hold the struct, the address and the name */
    ai = calloc(1, sizeof(struct Curl_addrinfo) + ss_size + namelen);
    if(!a...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `canext`

```
{
  struct Curl_addrinfo *vqualifier canext;
  struct Curl_addrinfo *ca;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `case`

```
    switch(ai->ai_family) {
    case AF_INET:
      addr = (void *)ai->ai_addr; /* storage area for this info */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `chain`

```
 * along with its address family and the string version of the address, and it
 * returns a Curl_addrinfo chain filled in correctly with information f...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `char`

```
int
Curl_getaddrinfo_ex(const char *nodename,
                    const char *servname,
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `compatibility`

```
 *
 *   for backward compatibility:
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `conformant`

```
#ifdef EAI_NONAME
    /* rfc3493 conformant */
    error = EAI_NONAME;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `conn`

```
    /* we return all names as STREAM, so when using this address for TFTP
       the type must be ignored and conn->socktype be used instead! */
    a...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `const`

```
int
Curl_getaddrinfo_ex(const char *nodename,
                    const char *servname,
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `continue`

```
    else
      continue;

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `converts`

```
/*
 * Given an IPv4 or IPv6 dotted string address, this converts it to a proper
 * allocated Curl_addrinfo struct and returns it.
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `correctly`

```
 * along with its address family and the string version of the address, and it
 * returns a Curl_addrinfo chain filled in correctly with information f...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `curl_addrinfo`

```

#include "curl_addrinfo.h"
#include "inet_pton.h"
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `curl_dbg_freeaddrinfo`

```
/*
 * curl_dbg_freeaddrinfo()
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `curl_dbg_getaddrinfo`

```
/*
 * curl_dbg_getaddrinfo()
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `curl_dbg_log`

```
{
  curl_dbg_log("ADDR %s:%d freeaddrinfo(%p)\n",
               source, line, (void *)freethis);
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `curl_socklen_t`

```
    ca->ai_protocol  = ai->ai_protocol;
    ca->ai_addrlen   = (curl_socklen_t)ss_size;
    ca->ai_addr      = NULL;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `curr`

```
  int i;
  char *curr;

```

[↑ Back to docs](curl_addrinfo_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT((he->h_name != NULL) && (he->h_addr_list != NULL));

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `data`

```
 * This function returns a pointer to the first element of a newly allocated
 * Curl_addrinfo struct linked list filled with the data of a given hoste...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `default`

```
#endif
  default:
    free(hoststr);
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `define`

```

#if defined(__INTEL_COMPILER) && (__INTEL_COMPILER == 910) && \
    defined(__OPTIMIZE__) && defined(__unix__) &&  defined(__i386__)
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `defined`

```

#if defined(__INTEL_COMPILER) && (__INTEL_COMPILER == 910) && \
    defined(__OPTIMIZE__) && defined(__unix__) &&  defined(__i386__)
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `destroy`

```

  /* destroy the addrinfo list */
  if(aihead)
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `did`

```
 * family otherwise present in memdebug.c. I put these ones here since they
 * require a bunch of structs I did not want to include in memdebug.c
 */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `difference`

```
 * This is a wrapper function around system's getaddrinfo(), with
 * the only difference that instead of returning a linked list of
 * addrinfo struct...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `different`

```
    /* copy each structure member individually, member ordering, */
    /* size, or padding might be different for each platform.    */

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `disable`

```
#pragma pointer_size short
#pragma message disable PTRMISMATCH
#endif
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `does`

```
 * Curl_addrinfo struct linked list filled with the data of a given hostent.
 * Curl_addrinfo is meant to work like the addrinfo struct does for a IPv...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `domain`

```
/**
 * Given a path to a Unix domain socket, return a newly allocated Curl_addrinfo
 * struct initialized with this path.
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `dotted`

```
/*
 * Given an IPv4 or IPv6 dotted string address, this converts it to a proper
 * allocated Curl_addrinfo struct and returns it.
```

[↑ Back to docs](curl_addrinfo_c_docs.md)


## E

### `EAI_MEMORY`

```
    if(!ca) {
      error = EAI_MEMORY;
      break;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `EAI_NODATA`

```
    /* rfc3493 obsoleted */
    error = EAI_NODATA;
#endif
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `EAI_NONAME`

```
  else if(!cafirst) {
#ifdef EAI_NONAME
    /* rfc3493 conformant */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `each`

```
 * with all its associated allocated storage. This function should be
 * called once for each successful call to Curl_getaddrinfo_ex() or to
 * any fu...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `element`

```
    size_t namelen = ai->ai_canonname ? strlen(ai->ai_canonname) + 1 : 0;
    /* ignore elements with unsupported address family, */
    /* settle fam...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `elements`

```
    size_t namelen = ai->ai_canonname ? strlen(ai->ai_canonname) + 1 : 0;
    /* ignore elements with unsupported address family, */
    /* settle fam...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `else`

```
# define vqualifier volatile
#else
# define vqualifier
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `empty`

```

    /* if the return list is empty, this becomes the first element */
    if(!cafirst)
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `enable`

```
#pragma pointer_size restore
#pragma message enable PTRMISMATCH
#endif
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `endif`

```
#  include <netinet/in.h>
#endif
#ifdef HAVE_NETINET_IN6_H
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `entries`

```
  h->h_addr_list[0] = addrentry;
  h->h_addr_list[1] = NULL; /* terminate list of entries */

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `entry`

```
    if(prevai)
      /* make the previous entry point to this */
      prevai->ai_next = ai;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `environments`

```
 * Curl_addrinfo is meant to work like the addrinfo struct does for a IPv6
 * stack, but usable also for IPv4, all hosts and environments.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `error`

```
  size_t ss_size;
  int error;

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)


## F

### `FALSE`

```

  *longpath = FALSE;

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `Follow`

```
 *       int                   ai_protocol;
 *       curl_socklen_t        ai_addrlen;   * Follow rfc3493 struct addrinfo *
 *       char             ...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `For`

```
 * ones. The memory allocated by this function *MUST* be free'd with
 * Curl_freeaddrinfo(). For each successful call to this function
 * there must b...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `failed`

```

  /* if we failed, also destroy the Curl_addrinfo list */
  if(error) {
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `failure`

```

  *result = NULL; /* assume failure */

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `family`

```
    size_t namelen = ai->ai_canonname ? strlen(ai->ai_canonname) + 1 : 0;
    /* ignore elements with unsupported address family, */
    /* settle fam...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `files`

```
#include "warnless.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `filled`

```
 * This function returns a pointer to the first element of a newly allocated
 * Curl_addrinfo struct linked list filled with the data of a given hoste...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `first`

```
  struct addrinfo *aihead;
  struct Curl_addrinfo *cafirst = NULL;
  struct Curl_addrinfo *calast = NULL;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `firstai`

```
  struct Curl_addrinfo *prevai = NULL;
  struct Curl_addrinfo *firstai = NULL;
  struct sockaddr_in *addr;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `for`

```
 * with all its associated allocated storage. This function should be
 * called once for each successful call to Curl_getaddrinfo_ex() or to
 * any fu...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `form`

```
    /* copy each structure member individually, member ordering, */
    /* size, or padding might be different for each platform.    */

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `format`

```
 * along with its address family and the string version of the address, and it
 * returns a Curl_addrinfo chain filled in correctly with information f...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `free`

```
/*
 * Curl_freeaddrinfo()
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `freeaddrinfo`

```
/*
 * Curl_freeaddrinfo()
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `freethis`

```
void
curl_dbg_freeaddrinfo(struct addrinfo *freethis,
                      int line, const char *source)
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `from`

```
    if(!firstai)
      /* store the pointer we want to return from this function */
      firstai = ai;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `function`

```
 * This is used to free a linked list of Curl_addrinfo structs along
 * with all its associated allocated storage. This function should be
 * called o...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)


## G

### `Given`

```
/*
 * Given an IPv4 or IPv6 dotted string address, this converts it to a proper
 * allocated Curl_addrinfo struct and returns it.
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `getaddrinfo`

```
 * with all its associated allocated storage. This function should be
 * called once for each successful call to Curl_getaddrinfo_ex() or to
 * any fu...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `given`

```
 * This function returns a pointer to the first element of a newly allocated
 * Curl_addrinfo struct linked list filled with the data of a given hoste...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)


## H

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#  include <arpa/inet.h>
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `HAVE_FREEADDRINFO`

```
#if defined(CURLDEBUG) && defined(HAVE_GETADDRINFO) &&  \
  defined(HAVE_FREEADDRINFO)
/*
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `HAVE_GETADDRINFO`

```

#ifdef HAVE_GETADDRINFO
/*
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#  include <netdb.h>
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `HAVE_NETINET_IN6_H`

```
#endif
#ifdef HAVE_NETINET_IN6_H
#  include <netinet/in6.h>
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#  include <netinet/in.h>
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `HAVE_SYS_UN_H`

```
#endif
#ifdef HAVE_SYS_UN_H
#  include <sys/un.h>
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `HTTP`

```
  ai->ai_family = AF_UNIX;
  ai->ai_socktype = SOCK_STREAM; /* assume reliable transport for HTTP */
  ai->ai_addrlen = (curl_socklen_t)
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `h_addr`

```
 *       char    **h_aliases;
 *       int     h_addrtype;
 *       int     h_length;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `h_addr_list`

```
 *       int     h_length;
 *       char    **h_addr_list;
 *     };
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `h_addrtype`

```
 *       char    **h_aliases;
 *       int     h_addrtype;
 *       int     h_length;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `h_aliases`

```
 *       char    *h_name;
 *       char    **h_aliases;
 *       int     h_addrtype;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `h_length`

```
 *       int     h_addrtype;
 *       int     h_length;
 *       char    **h_addr_list;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `h_name`

```
 *     struct hostent {
 *       char    *h_name;
 *       char    **h_aliases;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `here`

```
 * Curl_freeaddrinfo(). For each successful call to this function
 * there must be an associated call later to Curl_freeaddrinfo().
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `hints`

```
                    const char *servname,
                    const struct addrinfo *hints,
                    struct Curl_addrinfo **result)
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `hold`

```

    /* allocate memory to hold the struct, the address and the name */
    ai = calloc(1, sizeof(struct Curl_addrinfo) + ss_size + namelen);
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `host`

```
 * This function returns a pointer to the first element of a newly allocated
 * Curl_addrinfo struct linked list filled with the data of a given hoste...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `hostent`

```
 * This function returns a pointer to the first element of a newly allocated
 * Curl_addrinfo struct linked list filled with the data of a given hoste...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `hostentry`

```
struct namebuff {
  struct hostent hostentry;
  union {
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `hostname`

```
struct Curl_addrinfo *
Curl_ip2addr(int af, const void *inaddr, const char *hostname, int port)
{
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `hosts`

```
 * Curl_addrinfo is meant to work like the addrinfo struct does for a IPv6
 * stack, but usable also for IPv4, all hosts and environments.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `hoststr`

```
  char  *addrentry;
  char  *hoststr;
  size_t addrsize;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `htons`

```
#endif
      addr->sin_port = htons((unsigned short)port);
      break;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)


## I

### `IPv4`

```
 * Curl_addrinfo is meant to work like the addrinfo struct does for a IPv6
 * stack, but usable also for IPv4, all hosts and environments.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `IPv6`

```
 * Curl_addrinfo struct linked list filled with the data of a given hostent.
 * Curl_addrinfo is meant to work like the addrinfo struct does for a IPv...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `Internet`

```
 *
 * This function takes an Internet address, in binary form, as input parameter
 * along with its address family and the string version of the addre...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `icc`

```
    defined(__OPTIMIZE__) && defined(__unix__) &&  defined(__i386__)
  /* workaround icc 9.1 optimizer issue */
# define vqualifier volatile
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `ifdef`

```

#ifdef HAVE_NETINET_IN_H
#  include <netinet/in.h>
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `ignore`

```
    size_t namelen = ai->ai_canonname ? strlen(ai->ai_canonname) + 1 : 0;
    /* ignore elements with unsupported address family, */
    /* settle fam...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `ignored`

```
    /* we return all names as STREAM, so when using this address for TFTP
       the type must be ignored and conn->socktype be used instead! */
    a...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `in6`

```
#ifdef HAVE_NETINET_IN6_H
#  include <netinet/in6.h>
#endif
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `in6_addr`

```

      memcpy(&addr6->sin6_addr, curr, sizeof(struct in6_addr));
#ifdef __MINGW32__
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `in_addr`

```

      memcpy(&addr->sin_addr, curr, sizeof(struct in_addr));
#ifdef __MINGW32__
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `ina4`

```
  union {
    struct in_addr  ina4;
#ifdef USE_IPV6
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `ina6`

```
#ifdef USE_IPV6
    struct in6_addr ina6;
#endif
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `inaddr`

```
struct Curl_addrinfo *
Curl_ip2addr(int af, const void *inaddr, const char *hostname, int port)
{
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `individually`

```

    /* copy each structure member individually, member ordering, */
    /* size, or padding might be different for each platform.    */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `inet`

```
#ifdef HAVE_NETINET_IN_H
#  include <netinet/in.h>
#endif
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `inet_pton`

```
#include "curl_addrinfo.h"
#include "inet_pton.h"
#include "warnless.h"
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `info`

```

#include "curl_addrinfo.h"
#include "inet_pton.h"
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `information`

```
 * along with its address family and the string version of the address, and it
 * returns a Curl_addrinfo chain filled in correctly with information f...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `initialized`

```
 * Given a path to a Unix domain socket, return a newly allocated Curl_addrinfo
 * struct initialized with this path.
 * Set '*longpath' to TRUE if th...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `input`

```
  if(!he)
    /* no input == no output! */
    return NULL;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `instead`

```
 * This is a wrapper function around system's getaddrinfo(), with
 * the only difference that instead of returning a linked list of
 * addrinfo struct...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `issue`

```
    defined(__OPTIMIZE__) && defined(__unix__) &&  defined(__i386__)
  /* workaround icc 9.1 optimizer issue */
# define vqualifier volatile
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `its`

```
 * This is used to free a linked list of Curl_addrinfo structs along
 * with all its associated allocated storage. This function should be
 * called o...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `last`

```
#include "warnless.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `later`

```
 * Curl_freeaddrinfo(). For each successful call to this function
 * there must be an associated call later to Curl_freeaddrinfo().
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `leave`

```

    /* leave the rest of the struct filled with zero */

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `lib`

```
 * There should be no single call to system's getaddrinfo() in the
 * whole library, any such call should be 'routed' through this one.
 */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `library`

```
 * There should be no single call to system's getaddrinfo() in the
 * whole library, any such call should be 'routed' through this one.
 */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `like`

```
 * Curl_addrinfo struct linked list filled with the data of a given hostent.
 * Curl_addrinfo is meant to work like the addrinfo struct does for a IPv...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `line`

```
curl_dbg_freeaddrinfo(struct addrinfo *freethis,
                      int line, const char *source)
{
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `linked`

```
 *
 * This is used to free a linked list of Curl_addrinfo structs along
 * with all its associated allocated storage. This function should be
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `list`

```
 *
 * This is used to free a linked list of Curl_addrinfo structs along
 * with all its associated allocated storage. This function should be
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `long`

```
 *
 * This is used to free a linked list of Curl_addrinfo structs along
 * with all its associated allocated storage. This function should be
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `longpath`

```
 * struct initialized with this path.
 * Set '*longpath' to TRUE if the error is a too long path.
 */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `lwip_freeaddrinfo`

```
#ifdef USE_LWIPSOCK
  lwip_freeaddrinfo(freethis);
#else
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `lwip_getaddrinfo`

```
#ifdef USE_LWIPSOCK
  int res = lwip_getaddrinfo(hostname, service, hints, result);
#else
```

[↑ Back to docs](curl_addrinfo_c_docs.md)


## M

### `MUST`

```
 * addrinfo structs this one returns a linked list of Curl_addrinfo
 * ones. The memory allocated by this function *MUST* be free'd with
 * Curl_freea...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `Mac`

```
/*
 * Work-arounds the sin6_port is always zero bug on iOS 9.3.2 and Mac OS X
 * 10.11.5.
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `make`

```
    if(prevai)
      /* make the previous entry point to this */
      prevai->ai_next = ai;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `malloc`

```

    ca = malloc(sizeof(struct Curl_addrinfo) + ss_size + namelen);
    if(!ca) {
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `meant`

```
 * Curl_addrinfo struct linked list filled with the data of a given hostent.
 * Curl_addrinfo is meant to work like the addrinfo struct does for a IPv...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `member`

```

    /* copy each structure member individually, member ordering, */
    /* size, or padding might be different for each platform.    */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `memcpy`

```
    ca->ai_addr = (void *)((char *)ca + sizeof(struct Curl_addrinfo));
    memcpy(ca->ai_addr, ai->ai_addr, ss_size);

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `message`

```
#pragma pointer_size short
#pragma message disable PTRMISMATCH
#endif
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `might`

```
    /* copy each structure member individually, member ordering, */
    /* size, or padding might be different for each platform.    */

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `must`

```
 * Curl_freeaddrinfo(). For each successful call to this function
 * there must be an associated call later to Curl_freeaddrinfo().
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)


## N

### `NUL`

```
  struct addrinfo *aihead;
  struct Curl_addrinfo *cafirst = NULL;
  struct Curl_addrinfo *calast = NULL;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `NULL`

```
  struct addrinfo *aihead;
  struct Curl_addrinfo *cafirst = NULL;
  struct Curl_addrinfo *calast = NULL;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `name`

```
int
Curl_getaddrinfo_ex(const char *nodename,
                    const char *servname,
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `namebuff`

```

struct namebuff {
  struct hostent hostentry;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `namelen`

```
  for(ai = aihead; ai != NULL; ai = ai->ai_next) {
    size_t namelen = ai->ai_canonname ? strlen(ai->ai_canonname) + 1 : 0;
    /* ignore elements wi...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `names`

```

    /* we return all names as STREAM, so when using this address for TFTP
       the type must be ignored and conn->socktype be used instead! */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `netdb`

```
#ifdef HAVE_NETDB_H
#  include <netdb.h>
#endif
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `netinet`

```
#ifdef HAVE_NETINET_IN_H
#  include <netinet/in.h>
#endif
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `newly`

```
 *
 * This function returns a pointer to the first element of a newly allocated
 * Curl_addrinfo struct linked list filled with the data of a given ho...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `nodename`

```
int
Curl_getaddrinfo_ex(const char *nodename,
                    const char *servname,
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `not`

```

  /* This is not a CURLcode */
  return error;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `null`

```
    size_t ss_size;
    size_t namelen = strlen(he->h_name) + 1; /* include null-terminator */
#ifdef USE_IPV6
```

[↑ Back to docs](curl_addrinfo_c_docs.md)


## O

### `obsoleted`

```
#else
    /* rfc3493 obsoleted */
    error = EAI_NODATA;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `offsetof`

```
  ai->ai_addrlen = (curl_socklen_t)
    ((offsetof(struct sockaddr_un, sun_path) + path_len) & 0x7FFFFFFF);

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `once`

```
 * with all its associated allocated storage. This function should be
 * called once for each successful call to Curl_getaddrinfo_ex() or to
 * any fu...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `one`

```
 * the only difference that instead of returning a linked list of
 * addrinfo structs this one returns a linked list of Curl_addrinfo
 * ones. The mem...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `ones`

```
 * addrinfo structs this one returns a linked list of Curl_addrinfo
 * ones. The memory allocated by this function *MUST* be free'd with
 * Curl_freea...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `only`

```
 * This is a wrapper function around system's getaddrinfo(), with
 * the only difference that instead of returning a linked list of
 * addrinfo struct...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `optimizer`

```
    defined(__OPTIMIZE__) && defined(__unix__) &&  defined(__i386__)
  /* workaround icc 9.1 optimizer issue */
# define vqualifier volatile
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `order`

```
#include "warnless.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `ordering`

```

    /* copy each structure member individually, member ordering, */
    /* size, or padding might be different for each platform.    */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `otherwise`

```
 * This is strictly for memory tracing and are using the same style as the
 * family otherwise present in memdebug.c. I put these ones here since they...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `output`

```
  if(!he)
    /* no input == no output! */
    return NULL;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)


## P

### `PTRMISMATCH`

```
#pragma pointer_size short
#pragma message disable PTRMISMATCH
#endif
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `padding`

```
    /* copy each structure member individually, member ordering, */
    /* size, or padding might be different for each platform.    */

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `parameter`

```
 *
 * This function takes an Internet address, in binary form, as input parameter
 * along with its address family and the string version of the addre...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `path`

```
/**
 * Given a path to a Unix domain socket, return a newly allocated Curl_addrinfo
 * struct initialized with this path.
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `path_len`

```
  struct sockaddr_un *sa_un;
  size_t path_len;

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `platform`

```
    /* copy each structure member individually, member ordering, */
    /* size, or padding might be different for each platform.    */

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `point`

```
 *
 * This function returns a pointer to the first element of a newly allocated
 * Curl_addrinfo struct linked list filled with the data of a given ho...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `pointer`

```
 *
 * This function returns a pointer to the first element of a newly allocated
 * Curl_addrinfo struct linked list filled with the data of a given ho...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `pointer_size`

```
    defined(__INITIAL_POINTER_SIZE) && (__INITIAL_POINTER_SIZE == 64)
#pragma pointer_size save
#pragma pointer_size short
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `port`

```
    size_t namelen = ai->ai_canonname ? strlen(ai->ai_canonname) + 1 : 0;
    /* ignore elements with unsupported address family, */
    /* settle fam...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `pragma`

```
    defined(__INITIAL_POINTER_SIZE) && (__INITIAL_POINTER_SIZE == 64)
#pragma pointer_size save
#pragma pointer_size short
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `prefix`

```

  /* Abstract Unix domain socket have NULL prefix instead of suffix */
  if(abstract)
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `present`

```
 * This is strictly for memory tracing and are using the same style as the
 * family otherwise present in memdebug.c. I put these ones here since they...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `prevai`

```
  struct Curl_addrinfo *ai;
  struct Curl_addrinfo *prevai = NULL;
  struct Curl_addrinfo *firstai = NULL;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `previous`

```
    if(prevai)
      /* make the previous entry point to this */
      prevai->ai_next = ai;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `proper`

```
/*
 * Given an IPv4 or IPv6 dotted string address, this converts it to a proper
 * allocated Curl_addrinfo struct and returns it.
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `put`

```
  if(!he)
    /* no input == no output! */
    return NULL;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `reliable`

```
  ai->ai_family = AF_UNIX;
  ai->ai_socktype = SOCK_STREAM; /* assume reliable transport for HTTP */
  ai->ai_addrlen = (curl_socklen_t)
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `require`

```

    /* ignore elements without required address info */
    if(!ai->ai_addr || !(ai->ai_addrlen > 0))
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `required`

```

    /* ignore elements without required address info */
    if(!ai->ai_addr || !(ai->ai_addrlen > 0))
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `res`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `rest`

```

    /* leave the rest of the struct filled with zero */

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `restore`

```
    defined(__INITIAL_POINTER_SIZE) && (__INITIAL_POINTER_SIZE == 64)
#pragma pointer_size restore
#pragma message enable PTRMISMATCH
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `result`

```
                    const struct addrinfo *hints,
                    struct Curl_addrinfo **result)
{
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `return`

```
 * This is a wrapper function around system's getaddrinfo(), with
 * the only difference that instead of returning a linked list of
 * addrinfo struct...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `returning`

```
 * This is a wrapper function around system's getaddrinfo(), with
 * the only difference that instead of returning a linked list of
 * addrinfo struct...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `returns`

```
 * the only difference that instead of returning a linked list of
 * addrinfo structs this one returns a linked list of Curl_addrinfo
 * ones. The mem...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `rfc3493`

```
#ifdef EAI_NONAME
    /* rfc3493 conformant */
    error = EAI_NONAME;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `routed`

```
 * There should be no single call to system's getaddrinfo() in the
 * whole library, any such call should be 'routed' through this one.
 */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)


## S

### `SET_SOCKERRNO`

```
#ifdef USE_WINSOCK
    SET_SOCKERRNO(error);
#endif
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `SOCK_STREAM`

```
       the type must be ignored and conn->socktype be used instead! */
    ai->ai_socktype = SOCK_STREAM;

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `STREAM`

```

    /* we return all names as STREAM, so when using this address for TFTP
       the type must be ignored and conn->socktype be used instead! */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `Set`

```
 * struct initialized with this path.
 * Set '*longpath' to TRUE if the error is a too long path.
 */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `sa_un`

```
  struct Curl_addrinfo *ai;
  struct sockaddr_un *sa_un;
  size_t path_len;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `same`

```
 *
 * This is strictly for memory tracing and are using the same style as the
 * family otherwise present in memdebug.c. I put these ones here since t...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `save`

```
    defined(__INITIAL_POINTER_SIZE) && (__INITIAL_POINTER_SIZE == 64)
#pragma pointer_size save
#pragma pointer_size short
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `service`

```
curl_dbg_getaddrinfo(const char *hostname,
                    const char *service,
                    const struct addrinfo *hints,
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `servname`

```
Curl_getaddrinfo_ex(const char *nodename,
                    const char *servname,
                    const struct addrinfo *hints,
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `settle`

```
    /* ignore elements with unsupported address family, */
    /* settle family-specific sockaddr structure size.  */
    if(ai->ai_family == AF_INET)
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `short`

```
#ifdef __MINGW32__
      addr->sin_family = (short)(he->h_addrtype);
#else
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `sin6_addr`

```

      memcpy(&addr6->sin6_addr, curr, sizeof(struct in6_addr));
#ifdef __MINGW32__
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `sin6_family`

```
#ifdef __MINGW32__
      addr6->sin6_family = (short)(he->h_addrtype);
#else
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `sin6_port`

```
#endif
      addr6->sin6_port = htons((unsigned short)port);
      break;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `sin_addr`

```

      memcpy(&addr->sin_addr, curr, sizeof(struct in_addr));
#ifdef __MINGW32__
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `sin_family`

```
#ifdef __MINGW32__
      addr->sin_family = (short)(he->h_addrtype);
#else
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `sin_port`

```
#endif
      addr->sin_port = htons((unsigned short)port);
      break;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `since`

```
 * This is strictly for memory tracing and are using the same style as the
 * family otherwise present in memdebug.c. I put these ones here since they...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `single`

```
 *
 * There should be no single call to system's getaddrinfo() in the
 * whole library, any such call should be 'routed' through this one.
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `size`

```
  struct Curl_addrinfo *ca;
  size_t ss_size;
  int error;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `size_t`

```
  struct Curl_addrinfo *ca;
  size_t ss_size;
  int error;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `sizeof`

```
    if(ai->ai_family == AF_INET)
      ss_size = sizeof(struct sockaddr_in);
#ifdef USE_IPV6
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `sockaddr`

```
    /* ignore elements with unsupported address family, */
    /* settle family-specific sockaddr structure size.  */
    if(ai->ai_family == AF_INET)
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `sockaddr_in`

```
    if(ai->ai_family == AF_INET)
      ss_size = sizeof(struct sockaddr_in);
#ifdef USE_IPV6
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `sockaddr_in6`

```
    else if(ai->ai_family == AF_INET6)
      ss_size = sizeof(struct sockaddr_in6);
#endif
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `sockaddr_un`

```
  struct Curl_addrinfo *ai;
  struct sockaddr_un *sa_un;
  size_t path_len;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `socket`

```
/**
 * Given a path to a Unix domain socket, return a newly allocated Curl_addrinfo
 * struct initialized with this path.
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `socktype`

```
    ca->ai_family    = ai->ai_family;
    ca->ai_socktype  = ai->ai_socktype;
    ca->ai_protocol  = ai->ai_protocol;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `source`

```
curl_dbg_freeaddrinfo(struct addrinfo *freethis,
                      int line, const char *source)
{
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `specific`

```
    /* ignore elements with unsupported address family, */
    /* settle family-specific sockaddr structure size.  */
    if(ai->ai_family == AF_INET)
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `ss_size`

```
  struct Curl_addrinfo *ca;
  size_t ss_size;
  int error;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `stack`

```
 * Curl_addrinfo is meant to work like the addrinfo struct does for a IPv6
 * stack, but usable also for IPv4, all hosts and environments.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `stddef`

```

#include <stddef.h>

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `storage`

```
 * This is used to free a linked list of Curl_addrinfo structs along
 * with all its associated allocated storage. This function should be
 * called o...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `store`

```
    if(!firstai)
      /* store the pointer we want to return from this function */
      firstai = ai;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `strdup`

```

  hoststr = strdup(hostname);
  if(!hoststr) {
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `strictly`

```
 *
 * This is strictly for memory tracing and are using the same style as the
 * family otherwise present in memdebug.c. I put these ones here since t...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `string`

```
 * This function takes an Internet address, in binary form, as input parameter
 * along with its address family and the string version of the address,...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `strlen`

```
  for(ai = aihead; ai != NULL; ai = ai->ai_next) {
    size_t namelen = ai->ai_canonname ? strlen(ai->ai_canonname) + 1 : 0;
    /* ignore elements wi...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `struct`

```
 *
 * This is used to free a linked list of Curl_addrinfo structs along
 * with all its associated allocated storage. This function should be
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `structs`

```
 *
 * This is used to free a linked list of Curl_addrinfo structs along
 * with all its associated allocated storage. This function should be
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `structure`

```
    /* ignore elements with unsupported address family, */
    /* settle family-specific sockaddr structure size.  */
    if(ai->ai_family == AF_INET)
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `style`

```
  if(Curl_inet_pton(AF_INET, address, &in) > 0)
    /* This is a dotted IP address 123.123.123.123-style */
    return Curl_ip2addr(AF_INET, &in, addr...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `success`

```
 * with all its associated allocated storage. This function should be
 * called once for each successful call to Curl_getaddrinfo_ex() or to
 * any fu...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `successful`

```
 * with all its associated allocated storage. This function should be
 * called once for each successful call to Curl_getaddrinfo_ex() or to
 * any fu...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `such`

```
 * There should be no single call to system's getaddrinfo() in the
 * whole library, any such call should be 'routed' through this one.
 */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `suffix`

```

  /* Abstract Unix domain socket have NULL prefix instead of suffix */
  if(abstract)
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `sun_family`

```
  sa_un = (void *) ai->ai_addr;
  sa_un->sun_family = AF_UNIX;

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `sun_path`

```

  /* sun_path must be able to store the NUL-terminated path */
  path_len = strlen(path) + 1;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `switch`

```

    switch(ai->ai_family) {
    case AF_INET:
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `sys`

```
#ifdef HAVE_SYS_UN_H
#  include <sys/un.h>
#endif
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `system`

```
 *
 * This is a wrapper function around system's getaddrinfo(), with
 * the only difference that instead of returning a linked list of
```

[↑ Back to docs](curl_addrinfo_c_docs.md)


## T

### `TFTP`

```

    /* we return all names as STREAM, so when using this address for TFTP
       the type must be ignored and conn->socktype be used instead! */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `TRUE`

```
 * struct initialized with this path.
 * Set '*longpath' to TRUE if the error is a too long path.
 */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `There`

```
 *
 * There should be no single call to system's getaddrinfo() in the
 * whole library, any such call should be 'routed' through this one.
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `takes`

```
 *
 * This function takes an Internet address, in binary form, as input parameter
 * along with its address family and the string version of the addre...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `terminate`

```
  h->h_addr_list[0] = addrentry;
  h->h_addr_list[1] = NULL; /* terminate list of entries */

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `terminated`

```

  /* sun_path must be able to store the NUL-terminated path */
  path_len = strlen(path) + 1;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `terminator`

```
    size_t ss_size;
    size_t namelen = strlen(he->h_name) + 1; /* include null-terminator */
#ifdef USE_IPV6
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `that`

```
 * This is a wrapper function around system's getaddrinfo(), with
 * the only difference that instead of returning a linked list of
 * addrinfo struct...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `then`

```
    ai->ai_addr = (void *)((char *)ai + sizeof(struct Curl_addrinfo));
    /* then put the name after the address */
    ai->ai_canonname = (char *)ai...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `there`

```
 * Curl_freeaddrinfo(). For each successful call to this function
 * there must be an associated call later to Curl_freeaddrinfo().
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `these`

```
 * This is strictly for memory tracing and are using the same style as the
 * family otherwise present in memdebug.c. I put these ones here since they...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `they`

```
 * This is strictly for memory tracing and are using the same style as the
 * family otherwise present in memdebug.c. I put these ones here since they...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `through`

```
 * There should be no single call to system's getaddrinfo() in the
 * whole library, any such call should be 'routed' through this one.
 */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `too`

```
 * struct initialized with this path.
 * Set '*longpath' to TRUE if the error is a too long path.
 */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `tracing`

```
 *
 * This is strictly for memory tracing and are using the same style as the
 * family otherwise present in memdebug.c. I put these ones here since t...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `transport`

```
  ai->ai_family = AF_UNIX;
  ai->ai_socktype = SOCK_STREAM; /* assume reliable transport for HTTP */
  ai->ai_addrlen = (curl_socklen_t)
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `traverse`

```

  /* traverse the addrinfo list */

```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `type`

```
    ca->ai_family    = ai->ai_family;
    ca->ai_socktype  = ai->ai_socktype;
    ca->ai_protocol  = ai->ai_protocol;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)


## U

### `USE_IPV6`

```
      ss_size = sizeof(struct sockaddr_in);
#ifdef USE_IPV6
    else if(ai->ai_family == AF_INET6)
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `USE_LWIPSOCK`

```
               source, line, (void *)freethis);
#ifdef USE_LWIPSOCK
  lwip_freeaddrinfo(freethis);
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `USE_RESOLVE_ON_IPS`

```

#if defined(HAVE_GETADDRINFO) && defined(USE_RESOLVE_ON_IPS)
/*
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `USE_UNIX_SOCKETS`

```

#ifdef USE_UNIX_SOCKETS
/**
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `USE_WINSOCK`

```
#endif
#ifdef USE_WINSOCK
    SET_SOCKERRNO(error);
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `Unix`

```
/**
 * Given a path to a Unix domain socket, return a newly allocated Curl_addrinfo
 * struct initialized with this path.
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `union`

```
  struct hostent hostentry;
  union {
    struct in_addr  ina4;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `unsigned`

```
#endif
      addr->sin_port = htons((unsigned short)port);
      break;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `unsupported`

```
    size_t namelen = ai->ai_canonname ? strlen(ai->ai_canonname) + 1 : 0;
    /* ignore elements with unsupported address family, */
    /* settle fam...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `usable`

```
 * Curl_addrinfo is meant to work like the addrinfo struct does for a IPv6
 * stack, but usable also for IPv4, all hosts and environments.
 *
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `used`

```
 *
 * This is used to free a linked list of Curl_addrinfo structs along
 * with all its associated allocated storage. This function should be
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `using`

```

    /* we return all names as STREAM, so when using this address for TFTP
       the type must be ignored and conn->socktype be used instead! */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)


## V

### `version`

```
 * This function takes an Internet address, in binary form, as input parameter
 * along with its address family and the string version of the address,...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `void`

```

void
Curl_freeaddrinfo(struct Curl_addrinfo *cahead)
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `volatile`

```
  /* workaround icc 9.1 optimizer issue */
# define vqualifier volatile
#else
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `vqualifier`

```
  /* workaround icc 9.1 optimizer issue */
# define vqualifier volatile
#else
```

[↑ Back to docs](curl_addrinfo_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `Work`

```
/*
 * Work-arounds the sin6_port is always zero bug on iOS 9.3.2 and Mac OS X
 * 10.11.5.
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `want`

```
    if(!firstai)
      /* store the pointer we want to return from this function */
      firstai = ai;
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `warnless`

```
#include "inet_pton.h"
#include "warnless.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `when`

```

    /* we return all names as STREAM, so when using this address for TFTP
       the type must be ignored and conn->socktype be used instead! */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `whole`

```
 * There should be no single call to system's getaddrinfo() in the
 * whole library, any such call should be 'routed' through this one.
 */
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `with`

```
 * This is used to free a linked list of Curl_addrinfo structs along
 * with all its associated allocated storage. This function should be
 * called o...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `without`

```

    /* ignore elements without required address info */
    if(!ai->ai_addr || !(ai->ai_addrlen > 0))
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `work`

```
    defined(__OPTIMIZE__) && defined(__unix__) &&  defined(__i386__)
  /* workaround icc 9.1 optimizer issue */
# define vqualifier volatile
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `workaround`

```
    defined(__OPTIMIZE__) && defined(__unix__) &&  defined(__i386__)
  /* workaround icc 9.1 optimizer issue */
# define vqualifier volatile
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `wrapper`

```
 *
 * This is a wrapper function around system's getaddrinfo(), with
 * the only difference that instead of returning a linked list of
```

[↑ Back to docs](curl_addrinfo_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_addrinfo_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_addrinfo_c_docs.md)


## Z

### `zero`

```

    /* leave the rest of the struct filled with zero */

```

[↑ Back to docs](curl_addrinfo_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
