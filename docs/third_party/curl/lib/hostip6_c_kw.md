# Keywords Index: hostip6.c

**Source:** `third_party/curl/lib/hostip6.c`
**Total Keywords:** 217

---


## A

### `AF_INET`

```
   */
  if((1 == Curl_inet_pton(AF_INET, hostname, addrbuf)) ||
     (1 == Curl_inet_pton(AF_INET6, hostname, addrbuf))) {
```

[↑ Back to docs](hostip6_c_docs.md)

### `AF_INET6`

```
  if((1 == Curl_inet_pton(AF_INET, hostname, addrbuf)) ||
     (1 == Curl_inet_pton(AF_INET6, hostname, addrbuf))) {
    /* the given address is numer...
```

[↑ Back to docs](hostip6_c_docs.md)

### `AI_NUMERICHOST`

```
  /*
   * The AI_NUMERICHOST must not be set to get synthesized IPv6 address from
   * an IPv4 address on iOS and Mac OS X.
```

[↑ Back to docs](hostip6_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostip6_c_docs.md)

### `about`

```
 *
 * Returns name information about the given hostname and port number. If
 * successful, the 'addrinfo' is returned and the fourth argument will poi...
```

[↑ Back to docs](hostip6_c_docs.md)

### `addrbuf`

```
#ifndef USE_RESOLVE_ON_IPS
  char addrbuf[128];
#endif
```

[↑ Back to docs](hostip6_c_docs.md)

### `address`

```
           ai->ai_family, ai->ai_canonname ? ai->ai_canonname : "<none>");
    Curl_printable_address(ai, buf, sizeof(buf));
    printf("%s\n", buf);
```

[↑ Back to docs](hostip6_c_docs.md)

### `addrinfo`

```
#ifdef DEBUG_ADDRINFO
static void dump_addrinfo(const struct Curl_addrinfo *ai)
{
```

[↑ Back to docs](hostip6_c_docs.md)

### `after`

```
 * successful, the 'addrinfo' is returned and the fourth argument will point
 * to memory we need to free after use. That memory *MUST* be freed with
...
```

[↑ Back to docs](hostip6_c_docs.md)

### `ai_canonname`

```
    printf("    fam %2d, CNAME %s, ",
           ai->ai_family, ai->ai_canonname ? ai->ai_canonname : "<none>");
    Curl_printable_address(ai, buf, s...
```

[↑ Back to docs](hostip6_c_docs.md)

### `ai_family`

```
    printf("    fam %2d, CNAME %s, ",
           ai->ai_family, ai->ai_canonname ? ai->ai_canonname : "<none>");
    Curl_printable_address(ai, buf, s...
```

[↑ Back to docs](hostip6_c_docs.md)

### `ai_flags`

```
    /* the given address is numerical only, prevent a reverse lookup */
    hints.ai_flags = AI_NUMERICHOST;
  }
```

[↑ Back to docs](hostip6_c_docs.md)

### `ai_next`

```
  printf("dump_addrinfo:\n");
  for(; ai; ai = ai->ai_next) {
    char buf[INET6_ADDRSTRLEN];
```

[↑ Back to docs](hostip6_c_docs.md)

### `ai_socktype`

```
  hints.ai_family = pf;
  hints.ai_socktype = (data->conn->transport == TRNSPRT_TCP) ?
    SOCK_STREAM : SOCK_DGRAM;
```

[↑ Back to docs](hostip6_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip6_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip6_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip6_c_docs.md)

### `ares`

```
 * Curl_getaddrinfo() when built IPv6-enabled (non-threading and
 * non-ares version).
 *
```

[↑ Back to docs](hostip6_c_docs.md)

### `argument`

```
 * Returns name information about the given hostname and port number. If
 * successful, the 'addrinfo' is returned and the fourth argument will point
...
```

[↑ Back to docs](hostip6_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](hostip6_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip6_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostip6_c_docs.md)

### `been`

```
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
 */
```

[↑ Back to docs](hostip6_c_docs.md)

### `bool`

```
 */
bool Curl_ipvalid(struct Curl_easy *data, struct connectdata *conn)
{
```

[↑ Back to docs](hostip6_c_docs.md)

### `buf`

```
  for(; ai; ai = ai->ai_next) {
    char buf[INET6_ADDRSTRLEN];
    printf("    fam %2d, CNAME %s, ",
```

[↑ Back to docs](hostip6_c_docs.md)

### `builds`

```
/***********************************************************************
 * Only for IPv6-enabled builds
 ********************************************...
```

[↑ Back to docs](hostip6_c_docs.md)

### `built`

```
/*
 * Curl_getaddrinfo() when built IPv6-enabled (non-threading and
 * non-ares version).
```

[↑ Back to docs](hostip6_c_docs.md)


## C

### `CNAME`

```
    char buf[INET6_ADDRSTRLEN];
    printf("    fam %2d, CNAME %s, ",
           ai->ai_family, ai->ai_canonname ? ai->ai_canonname : "<none>");
```

[↑ Back to docs](hostip6_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip6_c_docs.md)

### `CURLRES_IPV6`

```
 **********************************************************************/
#ifdef CURLRES_IPV6

```

[↑ Back to docs](hostip6_c_docs.md)

### `CURLRES_SYNCH`

```

#if defined(CURLRES_SYNCH)

```

[↑ Back to docs](hostip6_c_docs.md)

### `CURL_IPRESOLVE_`

```
/*
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
```

[↑ Back to docs](hostip6_c_docs.md)

### `CURL_IPRESOLVE_V4`

```

  if((data->conn->ip_version != CURL_IPRESOLVE_V4) && Curl_ipv6works(data))
    /* The stack seems to be IPv6-enabled */
```

[↑ Back to docs](hostip6_c_docs.md)

### `CURL_IPRESOLVE_V6`

```
{
  if(conn->ip_version == CURL_IPRESOLVE_V6)
    return Curl_ipv6works(data);
```

[↑ Back to docs](hostip6_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostip6_c_docs.md)

### `Curl_addrinfo`

```
#ifdef DEBUG_ADDRINFO
static void dump_addrinfo(const struct Curl_addrinfo *ai)
{
```

[↑ Back to docs](hostip6_c_docs.md)

### `Curl_addrinfo_set_port`

```
  if(port) {
    Curl_addrinfo_set_port(res, port);
  }
```

[↑ Back to docs](hostip6_c_docs.md)

### `Curl_easy`

```
 */
bool Curl_ipvalid(struct Curl_easy *data, struct connectdata *conn)
{
```

[↑ Back to docs](hostip6_c_docs.md)

### `Curl_freeaddrinfo`

```
 * to memory we need to free after use. That memory *MUST* be freed with
 * Curl_freeaddrinfo(), nothing else.
 */
```

[↑ Back to docs](hostip6_c_docs.md)

### `Curl_getaddrinfo`

```
/*
 * Curl_getaddrinfo() when built IPv6-enabled (non-threading and
 * non-ares version).
```

[↑ Back to docs](hostip6_c_docs.md)

### `Curl_getaddrinfo_ex`

```

  error = Curl_getaddrinfo_ex(hostname, sbufptr, &hints, &res);
  if(error) {
```

[↑ Back to docs](hostip6_c_docs.md)

### `Curl_inet_pton`

```
   */
  if((1 == Curl_inet_pton(AF_INET, hostname, addrbuf)) ||
     (1 == Curl_inet_pton(AF_INET6, hostname, addrbuf))) {
```

[↑ Back to docs](hostip6_c_docs.md)

### `Curl_ipv6works`

```
  if(conn->ip_version == CURL_IPRESOLVE_V6)
    return Curl_ipv6works(data);

```

[↑ Back to docs](hostip6_c_docs.md)

### `Curl_ipvalid`

```
/*
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
```

[↑ Back to docs](hostip6_c_docs.md)

### `Curl_nop_stmt`

```
#else
#define dump_addrinfo(x) Curl_nop_stmt
#endif
```

[↑ Back to docs](hostip6_c_docs.md)

### `Curl_printable_address`

```
           ai->ai_family, ai->ai_canonname ? ai->ai_canonname : "<none>");
    Curl_printable_address(ai, buf, sizeof(buf));
    printf("%s\n", buf);
```

[↑ Back to docs](hostip6_c_docs.md)

### `char`

```
  for(; ai; ai = ai->ai_next) {
    char buf[INET6_ADDRSTRLEN];
    printf("    fam %2d, CNAME %s, ",
```

[↑ Back to docs](hostip6_c_docs.md)

### `checks`

```
/*
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
```

[↑ Back to docs](hostip6_c_docs.md)

### `conn`

```
#include "inet_pton.h"
#include "connect.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](hostip6_c_docs.md)

### `connect`

```
#include "inet_pton.h"
#include "connect.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](hostip6_c_docs.md)

### `connectdata`

```
 */
bool Curl_ipvalid(struct Curl_easy *data, struct connectdata *conn)
{
```

[↑ Back to docs](hostip6_c_docs.md)

### `const`

```
#ifdef DEBUG_ADDRINFO
static void dump_addrinfo(const struct Curl_addrinfo *ai)
{
```

[↑ Back to docs](hostip6_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostip6_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip6_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip6_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip6_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](hostip6_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](hostip6_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](hostip6_c_docs.md)


## D

### `DEBUG_ADDRINFO`

```

#ifdef DEBUG_ADDRINFO
static void dump_addrinfo(const struct Curl_addrinfo *ai)
```

[↑ Back to docs](hostip6_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostip6_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostip6_c_docs.md)

### `data`

```

#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](hostip6_c_docs.md)

### `define`

```

#if defined(CURLRES_SYNCH)

```

[↑ Back to docs](hostip6_c_docs.md)

### `defined`

```

#if defined(CURLRES_SYNCH)

```

[↑ Back to docs](hostip6_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip6_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip6_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostip6_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip6_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip6_c_docs.md)

### `dump_addrinfo`

```
#ifdef DEBUG_ADDRINFO
static void dump_addrinfo(const struct Curl_addrinfo *ai)
{
```

[↑ Back to docs](hostip6_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostip6_c_docs.md)

### `else`

```
}
#else
#define dump_addrinfo(x) Curl_nop_stmt
```

[↑ Back to docs](hostip6_c_docs.md)

### `enabled`

```
/***********************************************************************
 * Only for IPv6-enabled builds
 ********************************************...
```

[↑ Back to docs](hostip6_c_docs.md)

### `endif`

```
#include <netinet/in.h>
#endif
#ifdef HAVE_NETDB_H
```

[↑ Back to docs](hostip6_c_docs.md)

### `error`

```
  struct Curl_addrinfo *res;
  int error;
  char sbuf[12];
```

[↑ Back to docs](hostip6_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostip6_c_docs.md)


## F

### `failed`

```
  if(error) {
    infof(data, "getaddrinfo(3) failed for %s:%d", hostname, port);
    return NULL;
```

[↑ Back to docs](hostip6_c_docs.md)

### `fam`

```
    char buf[INET6_ADDRSTRLEN];
    printf("    fam %2d, CNAME %s, ",
           ai->ai_family, ai->ai_canonname ? ai->ai_canonname : "<none>");
```

[↑ Back to docs](hostip6_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip6_c_docs.md)

### `files`

```
#include "connect.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](hostip6_c_docs.md)

### `for`

```
/***********************************************************************
 * Only for IPv6-enabled builds
 ********************************************...
```

[↑ Back to docs](hostip6_c_docs.md)

### `fourth`

```
 * Returns name information about the given hostname and port number. If
 * successful, the 'addrinfo' is returned and the fourth argument will point
...
```

[↑ Back to docs](hostip6_c_docs.md)

### `free`

```
 * successful, the 'addrinfo' is returned and the fourth argument will point
 * to memory we need to free after use. That memory *MUST* be freed with
...
```

[↑ Back to docs](hostip6_c_docs.md)

### `freed`

```
 * successful, the 'addrinfo' is returned and the fourth argument will point
 * to memory we need to free after use. That memory *MUST* be freed with
...
```

[↑ Back to docs](hostip6_c_docs.md)

### `from`

```
  /*
   * The AI_NUMERICHOST must not be set to get synthesized IPv6 address from
   * an IPv4 address on iOS and Mac OS X.
```

[↑ Back to docs](hostip6_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](hostip6_c_docs.md)


## G

### `get`

```
/*
 * Curl_getaddrinfo() when built IPv6-enabled (non-threading and
 * non-ares version).
```

[↑ Back to docs](hostip6_c_docs.md)

### `getaddrinfo`

```
/*
 * Curl_getaddrinfo() when built IPv6-enabled (non-threading and
 * non-ares version).
```

[↑ Back to docs](hostip6_c_docs.md)

### `given`

```
 *
 * Returns name information about the given hostname and port number. If
 * successful, the 'addrinfo' is returned and the fourth argument will poi...
```

[↑ Back to docs](hostip6_c_docs.md)


## H

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](hostip6_c_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](hostip6_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](hostip6_c_docs.md)

### `hash`

```
#include "hostip.h"
#include "hash.h"
#include "share.h"
```

[↑ Back to docs](hostip6_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip6_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostip6_c_docs.md)

### `hints`

```
{
  struct addrinfo hints;
  struct Curl_addrinfo *res;
```

[↑ Back to docs](hostip6_c_docs.md)

### `hostip`

```
#include "sendf.h"
#include "hostip.h"
#include "hash.h"
```

[↑ Back to docs](hostip6_c_docs.md)

### `hostname`

```
 *
 * Returns name information about the given hostname and port number. If
 * successful, the 'addrinfo' is returned and the fourth argument will poi...
```

[↑ Back to docs](hostip6_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip6_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip6_c_docs.md)


## I

### `INET6_ADDRSTRLEN`

```
  for(; ai; ai = ai->ai_next) {
    char buf[INET6_ADDRSTRLEN];
    printf("    fam %2d, CNAME %s, ",
```

[↑ Back to docs](hostip6_c_docs.md)

### `IPv4`

```
   * The AI_NUMERICHOST must not be set to get synthesized IPv6 address from
   * an IPv4 address on iOS and Mac OS X.
   */
```

[↑ Back to docs](hostip6_c_docs.md)

### `IPv6`

```
/***********************************************************************
 * Only for IPv6-enabled builds
 ********************************************...
```

[↑ Back to docs](hostip6_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hostip6_c_docs.md)

### `ifdef`

```
 **********************************************************************/
#ifdef CURLRES_IPV6

```

[↑ Back to docs](hostip6_c_docs.md)

### `ifndef`

```
  char *sbufptr = NULL;
#ifndef USE_RESOLVE_ON_IPS
  char addrbuf[128];
```

[↑ Back to docs](hostip6_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostip6_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](hostip6_c_docs.md)

### `inet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](hostip6_c_docs.md)

### `inet_pton`

```
#include "url.h"
#include "inet_pton.h"
#include "connect.h"
```

[↑ Back to docs](hostip6_c_docs.md)

### `infof`

```
  if(error) {
    infof(data, "getaddrinfo(3) failed for %s:%d", hostname, port);
    return NULL;
```

[↑ Back to docs](hostip6_c_docs.md)

### `information`

```
 *
 * Returns name information about the given hostname and port number. If
 * successful, the 'addrinfo' is returned and the fourth argument will poi...
```

[↑ Back to docs](hostip6_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](hostip6_c_docs.md)

### `ip_version`

```
{
  if(conn->ip_version == CURL_IPRESOLVE_V6)
    return Curl_ipv6works(data);
```

[↑ Back to docs](hostip6_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostip6_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hostip6_c_docs.md)

### `last`

```
#include "connect.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](hostip6_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip6_c_docs.md)

### `lookup`

```
     (1 == Curl_inet_pton(AF_INET6, hostname, addrbuf))) {
    /* the given address is numerical only, prevent a reverse lookup */
    hints.ai_flags ...
```

[↑ Back to docs](hostip6_c_docs.md)


## M

### `MUST`

```
 * successful, the 'addrinfo' is returned and the fourth argument will point
 * to memory we need to free after use. That memory *MUST* be freed with
...
```

[↑ Back to docs](hostip6_c_docs.md)

### `Mac`

```
   * The AI_NUMERICHOST must not be set to get synthesized IPv6 address from
   * an IPv4 address on iOS and Mac OS X.
   */
```

[↑ Back to docs](hostip6_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip6_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](hostip6_c_docs.md)

### `memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](hostip6_c_docs.md)

### `memset`

```

  memset(&hints, 0, sizeof(hints));
  hints.ai_family = pf;
```

[↑ Back to docs](hostip6_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip6_c_docs.md)

### `might`

```
/*
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
```

[↑ Back to docs](hostip6_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip6_c_docs.md)

### `msnprintf`

```
  if(port) {
    msnprintf(sbuf, sizeof(sbuf), "%d", port);
    sbufptr = sbuf;
```

[↑ Back to docs](hostip6_c_docs.md)

### `must`

```
  /*
   * The AI_NUMERICHOST must not be set to get synthesized IPv6 address from
   * an IPv4 address on iOS and Mac OS X.
```

[↑ Back to docs](hostip6_c_docs.md)


## N

### `NULL`

```
  char sbuf[12];
  char *sbufptr = NULL;
#ifndef USE_RESOLVE_ON_IPS
```

[↑ Back to docs](hostip6_c_docs.md)

### `name`

```
    printf("    fam %2d, CNAME %s, ",
           ai->ai_family, ai->ai_canonname ? ai->ai_canonname : "<none>");
    Curl_printable_address(ai, buf, s...
```

[↑ Back to docs](hostip6_c_docs.md)

### `need`

```
 * successful, the 'addrinfo' is returned and the fourth argument will point
 * to memory we need to free after use. That memory *MUST* be freed with
...
```

[↑ Back to docs](hostip6_c_docs.md)

### `netdb`

```
#ifdef HAVE_NETDB_H
#include <netdb.h>
#endif
```

[↑ Back to docs](hostip6_c_docs.md)

### `netinet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](hostip6_c_docs.md)

### `non`

```
    printf("    fam %2d, CNAME %s, ",
           ai->ai_family, ai->ai_canonname ? ai->ai_canonname : "<none>");
    Curl_printable_address(ai, buf, s...
```

[↑ Back to docs](hostip6_c_docs.md)

### `none`

```
    printf("    fam %2d, CNAME %s, ",
           ai->ai_family, ai->ai_canonname ? ai->ai_canonname : "<none>");
    Curl_printable_address(ai, buf, s...
```

[↑ Back to docs](hostip6_c_docs.md)

### `not`

```
 * to memory we need to free after use. That memory *MUST* be freed with
 * Curl_freeaddrinfo(), nothing else.
 */
```

[↑ Back to docs](hostip6_c_docs.md)

### `nothing`

```
 * to memory we need to free after use. That memory *MUST* be freed with
 * Curl_freeaddrinfo(), nothing else.
 */
```

[↑ Back to docs](hostip6_c_docs.md)

### `number`

```
 *
 * Returns name information about the given hostname and port number. If
 * successful, the 'addrinfo' is returned and the fourth argument will poi...
```

[↑ Back to docs](hostip6_c_docs.md)

### `numerical`

```
     (1 == Curl_inet_pton(AF_INET6, hostname, addrbuf))) {
    /* the given address is numerical only, prevent a reverse lookup */
    hints.ai_flags ...
```

[↑ Back to docs](hostip6_c_docs.md)


## O

### `Only`

```
/***********************************************************************
 * Only for IPv6-enabled builds
 ********************************************...
```

[↑ Back to docs](hostip6_c_docs.md)

### `only`

```

  *waitp = 0; /* synchronous response only */

```

[↑ Back to docs](hostip6_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip6_c_docs.md)

### `order`

```
#include "connect.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](hostip6_c_docs.md)


## P

### `PF_INET`

```
#endif
  int pf = PF_INET;

```

[↑ Back to docs](hostip6_c_docs.md)

### `PF_UNSPEC`

```
    /* The stack seems to be IPv6-enabled */
    pf = PF_UNSPEC;

```

[↑ Back to docs](hostip6_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](hostip6_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip6_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostip6_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostip6_c_docs.md)

### `point`

```
 * Returns name information about the given hostname and port number. If
 * successful, the 'addrinfo' is returned and the fourth argument will point
...
```

[↑ Back to docs](hostip6_c_docs.md)

### `port`

```
 *
 * Returns name information about the given hostname and port number. If
 * successful, the 'addrinfo' is returned and the fourth argument will poi...
```

[↑ Back to docs](hostip6_c_docs.md)

### `prevent`

```
     (1 == Curl_inet_pton(AF_INET6, hostname, addrbuf))) {
    /* the given address is numerical only, prevent a reverse lookup */
    hints.ai_flags ...
```

[↑ Back to docs](hostip6_c_docs.md)

### `printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](hostip6_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip6_c_docs.md)


## R

### `Returns`

```
 *
 * Returns name information about the given hostname and port number. If
 * successful, the 'addrinfo' is returned and the fourth argument will poi...
```

[↑ Back to docs](hostip6_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip6_c_docs.md)

### `requirements`

```
/*
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
```

[↑ Back to docs](hostip6_c_docs.md)

### `res`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostip6_c_docs.md)

### `response`

```

  *waitp = 0; /* synchronous response only */

```

[↑ Back to docs](hostip6_c_docs.md)

### `return`

```
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
 */
```

[↑ Back to docs](hostip6_c_docs.md)

### `returned`

```
 * Returns name information about the given hostname and port number. If
 * successful, the 'addrinfo' is returned and the fourth argument will point
...
```

[↑ Back to docs](hostip6_c_docs.md)

### `returns`

```
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
 */
```

[↑ Back to docs](hostip6_c_docs.md)

### `reverse`

```
     (1 == Curl_inet_pton(AF_INET6, hostname, addrbuf))) {
    /* the given address is numerical only, prevent a reverse lookup */
    hints.ai_flags ...
```

[↑ Back to docs](hostip6_c_docs.md)


## S

### `SOCK_DGRAM`

```
  hints.ai_socktype = (data->conn->transport == TRNSPRT_TCP) ?
    SOCK_STREAM : SOCK_DGRAM;

```

[↑ Back to docs](hostip6_c_docs.md)

### `SOCK_STREAM`

```
  hints.ai_socktype = (data->conn->transport == TRNSPRT_TCP) ?
    SOCK_STREAM : SOCK_DGRAM;

```

[↑ Back to docs](hostip6_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hostip6_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostip6_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostip6_c_docs.md)

### `sbuf`

```
  int error;
  char sbuf[12];
  char *sbufptr = NULL;
```

[↑ Back to docs](hostip6_c_docs.md)

### `sbufptr`

```
  char sbuf[12];
  char *sbufptr = NULL;
#ifndef USE_RESOLVE_ON_IPS
```

[↑ Back to docs](hostip6_c_docs.md)

### `seems`

```
  if((data->conn->ip_version != CURL_IPRESOLVE_V4) && Curl_ipv6works(data))
    /* The stack seems to be IPv6-enabled */
    pf = PF_UNSPEC;
```

[↑ Back to docs](hostip6_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip6_c_docs.md)

### `sendf`

```
#include "urldata.h"
#include "sendf.h"
#include "hostip.h"
```

[↑ Back to docs](hostip6_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](hostip6_c_docs.md)

### `share`

```
#include "hash.h"
#include "share.h"
#include "url.h"
```

[↑ Back to docs](hostip6_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip6_c_docs.md)

### `sizeof`

```
           ai->ai_family, ai->ai_canonname ? ai->ai_canonname : "<none>");
    Curl_printable_address(ai, buf, sizeof(buf));
    printf("%s\n", buf);
```

[↑ Back to docs](hostip6_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip6_c_docs.md)

### `stack`

```
  if((data->conn->ip_version != CURL_IPRESOLVE_V4) && Curl_ipv6works(data))
    /* The stack seems to be IPv6-enabled */
    pf = PF_UNSPEC;
```

[↑ Back to docs](hostip6_c_docs.md)

### `static`

```
#ifdef DEBUG_ADDRINFO
static void dump_addrinfo(const struct Curl_addrinfo *ai)
{
```

[↑ Back to docs](hostip6_c_docs.md)

### `struct`

```
 */
bool Curl_ipvalid(struct Curl_easy *data, struct connectdata *conn)
{
```

[↑ Back to docs](hostip6_c_docs.md)

### `successful`

```
 * Returns name information about the given hostname and port number. If
 * successful, the 'addrinfo' is returned and the fourth argument will point
...
```

[↑ Back to docs](hostip6_c_docs.md)

### `synchronous`

```

  *waitp = 0; /* synchronous response only */

```

[↑ Back to docs](hostip6_c_docs.md)

### `synthesized`

```
  /*
   * The AI_NUMERICHOST must not be set to get synthesized IPv6 address from
   * an IPv4 address on iOS and Mac OS X.
```

[↑ Back to docs](hostip6_c_docs.md)


## T

### `TRNSPRT_TCP`

```
  hints.ai_family = pf;
  hints.ai_socktype = (data->conn->transport == TRNSPRT_TCP) ?
    SOCK_STREAM : SOCK_DGRAM;
```

[↑ Back to docs](hostip6_c_docs.md)

### `TRUE`

```
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
 */
```

[↑ Back to docs](hostip6_c_docs.md)

### `That`

```
 * successful, the 'addrinfo' is returned and the fourth argument will point
 * to memory we need to free after use. That memory *MUST* be freed with
...
```

[↑ Back to docs](hostip6_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip6_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip6_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip6_c_docs.md)

### `that`

```
/*
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
```

[↑ Back to docs](hostip6_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip6_c_docs.md)

### `they`

```
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
 */
```

[↑ Back to docs](hostip6_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip6_c_docs.md)

### `threading`

```
/*
 * Curl_getaddrinfo() when built IPv6-enabled (non-threading and
 * non-ares version).
```

[↑ Back to docs](hostip6_c_docs.md)

### `transport`

```
  hints.ai_family = pf;
  hints.ai_socktype = (data->conn->transport == TRNSPRT_TCP) ?
    SOCK_STREAM : SOCK_DGRAM;
```

[↑ Back to docs](hostip6_c_docs.md)


## U

### `USE_RESOLVE_ON_IPS`

```
  char *sbufptr = NULL;
#ifndef USE_RESOLVE_ON_IPS
  char addrbuf[128];
```

[↑ Back to docs](hostip6_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](hostip6_c_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip6_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](hostip6_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip6_c_docs.md)


## V

### `version`

```
{
  if(conn->ip_version == CURL_IPRESOLVE_V6)
    return Curl_ipv6works(data);
```

[↑ Back to docs](hostip6_c_docs.md)

### `void`

```
#ifdef DEBUG_ADDRINFO
static void dump_addrinfo(const struct Curl_addrinfo *ai)
{
```

[↑ Back to docs](hostip6_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostip6_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostip6_c_docs.md)

### `waitp`

```
                                       int port,
                                       int *waitp)
{
```

[↑ Back to docs](hostip6_c_docs.md)

### `what`

```
/*
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
```

[↑ Back to docs](hostip6_c_docs.md)

### `when`

```
/*
 * Curl_getaddrinfo() when built IPv6-enabled (non-threading and
 * non-ares version).
```

[↑ Back to docs](hostip6_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip6_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostip6_c_docs.md)

### `will`

```
 * Returns name information about the given hostname and port number. If
 * successful, the 'addrinfo' is returned and the fourth argument will point
...
```

[↑ Back to docs](hostip6_c_docs.md)

### `with`

```
 * successful, the 'addrinfo' is returned and the fourth argument will point
 * to memory we need to free after use. That memory *MUST* be freed with
...
```

[↑ Back to docs](hostip6_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip6_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip6_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
