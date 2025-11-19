# Keywords Index: if2ip.h

**Source:** `third_party/curl/lib/if2ip.h`
**Total Keywords:** 163

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](if2ip_h_docs.md)

### `added`

```

/* This define was added by Daniel to avoid an extra #ifdef INTERIX in the
   C code. */
```

[↑ Back to docs](if2ip_h_docs.md)

### `addr`

```

/* IPv6 address scopes. */
#define IPV6_SCOPE_GLOBAL       0       /* Global scope. */
```

[↑ Back to docs](if2ip_h_docs.md)

### `address`

```

/* IPv6 address scopes. */
#define IPV6_SCOPE_GLOBAL       0       /* Global scope. */
```

[↑ Back to docs](if2ip_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](if2ip_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](if2ip_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](if2ip_h_docs.md)

### `around`

```

/* Nedelcho Stanev's work-around for SFU 3.0 */
struct ifreq {
```

[↑ Back to docs](if2ip_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](if2ip_h_docs.md)

### `avoid`

```

/* This define was added by Daniel to avoid an extra #ifdef INTERIX in the
   C code. */
```

[↑ Back to docs](if2ip_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](if2ip_h_docs.md)

### `been`

```
  IF2IP_AF_NOT_SUPPORTED = 1, /* Int. exists but has no address for this af */
  IF2IP_FOUND = 2 /* The address has been stored in "buf" */
} if2ip_re...
```

[↑ Back to docs](if2ip_h_docs.md)

### `broadcast`

```
#define ifr_addr ifr_ifru.ifru_addr /* address */
#define ifr_broadaddr ifr_ifru.ifru_broadaddr /* broadcast address */
#define ifr_netmask ifr_ifru.i...
```

[↑ Back to docs](if2ip_h_docs.md)

### `buf`

```
  IF2IP_AF_NOT_SUPPORTED = 1, /* Int. exists but has no address for this af */
  IF2IP_FOUND = 2 /* The address has been stored in "buf" */
} if2ip_re...
```

[↑ Back to docs](if2ip_h_docs.md)

### `buf_size`

```
                          const char *interf,
                          char *buf, size_t buf_size);

```

[↑ Back to docs](if2ip_h_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](if2ip_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](if2ip_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](if2ip_h_docs.md)

### `Curl_if2ip`

```

if2ip_result_t Curl_if2ip(int af,
#ifdef USE_IPV6
```

[↑ Back to docs](if2ip_h_docs.md)

### `Curl_ipv6_scope`

```
#ifdef USE_IPV6
unsigned int Curl_ipv6_scope(const struct sockaddr *sa);
#else
```

[↑ Back to docs](if2ip_h_docs.md)

### `char`

```
#endif
                          const char *interf,
                          char *buf, size_t buf_size);
```

[↑ Back to docs](if2ip_h_docs.md)

### `code`

```
/* This define was added by Daniel to avoid an extra #ifdef INTERIX in the
   C code. */

```

[↑ Back to docs](if2ip_h_docs.md)

### `const`

```
#ifdef USE_IPV6
unsigned int Curl_ipv6_scope(const struct sockaddr *sa);
#else
```

[↑ Back to docs](if2ip_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](if2ip_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](if2ip_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](if2ip_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](if2ip_h_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](if2ip_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](if2ip_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](if2ip_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_IF2IP_H
#define HEADER_CURL_IF2IP_H
/***************************************************************************
```

[↑ Back to docs](if2ip_h_docs.md)

### `deprecated`

```
#define IPV6_SCOPE_LINKLOCAL    1       /* Link-local scope. */
#define IPV6_SCOPE_SITELOCAL    2       /* Site-local scope (deprecated). */
#define I...
```

[↑ Back to docs](if2ip_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](if2ip_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](if2ip_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](if2ip_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](if2ip_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](if2ip_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](if2ip_h_docs.md)

### `else`

```
unsigned int Curl_ipv6_scope(const struct sockaddr *sa);
#else
#define Curl_ipv6_scope(x) 0
```

[↑ Back to docs](if2ip_h_docs.md)

### `en0`

```
  union {
    char ifrn_name[IFNAMSIZ]; /* if name, e.g. "en0" */
  } ifr_ifrn;
```

[↑ Back to docs](if2ip_h_docs.md)

### `endif`

```
#define Curl_ipv6_scope(x) 0
#endif

```

[↑ Back to docs](if2ip_h_docs.md)

### `enum`

```

typedef enum {
  IF2IP_NOT_FOUND = 0, /* Interface not found */
```

[↑ Back to docs](if2ip_h_docs.md)

### `exists`

```
  IF2IP_NOT_FOUND = 0, /* Interface not found */
  IF2IP_AF_NOT_SUPPORTED = 1, /* Int. exists but has no address for this af */
  IF2IP_FOUND = 2 /* T...
```

[↑ Back to docs](if2ip_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](if2ip_h_docs.md)

### `extra`

```

/* This define was added by Daniel to avoid an extra #ifdef INTERIX in the
   C code. */
```

[↑ Back to docs](if2ip_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](if2ip_h_docs.md)

### `flags`

```
   struct sockaddr ifru_hwaddr;
   short ifru_flags;
   int ifru_metric;
```

[↑ Back to docs](if2ip_h_docs.md)

### `for`

```
  IF2IP_NOT_FOUND = 0, /* Interface not found */
  IF2IP_AF_NOT_SUPPORTED = 1, /* Int. exists but has no address for this af */
  IF2IP_FOUND = 2 /* T...
```

[↑ Back to docs](if2ip_h_docs.md)

### `found`

```
typedef enum {
  IF2IP_NOT_FOUND = 0, /* Interface not found */
  IF2IP_AF_NOT_SUPPORTED = 1, /* Int. exists but has no address for this af */
```

[↑ Back to docs](if2ip_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](if2ip_h_docs.md)


## G

### `Get`

```

#define SIOCGIFADDR _IOW('s', 102, struct ifreq) /* Get if addr */

```

[↑ Back to docs](if2ip_h_docs.md)

### `Global`

```
/* IPv6 address scopes. */
#define IPV6_SCOPE_GLOBAL       0       /* Global scope. */
#define IPV6_SCOPE_LINKLOCAL    1       /* Link-local scope. */
```

[↑ Back to docs](if2ip_h_docs.md)


## H

### `HEADER_CURL_IF2IP_H`

```
#ifndef HEADER_CURL_IF2IP_H
#define HEADER_CURL_IF2IP_H
```

[↑ Back to docs](if2ip_h_docs.md)

### `has`

```
  IF2IP_NOT_FOUND = 0, /* Interface not found */
  IF2IP_AF_NOT_SUPPORTED = 1, /* Int. exists but has no address for this af */
  IF2IP_FOUND = 2 /* T...
```

[↑ Back to docs](if2ip_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](if2ip_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](if2ip_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](if2ip_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](if2ip_h_docs.md)


## I

### `IF2IP_AF_NOT_SUPPORTED`

```
  IF2IP_NOT_FOUND = 0, /* Interface not found */
  IF2IP_AF_NOT_SUPPORTED = 1, /* Int. exists but has no address for this af */
  IF2IP_FOUND = 2 /* T...
```

[↑ Back to docs](if2ip_h_docs.md)

### `IF2IP_FOUND`

```
  IF2IP_AF_NOT_SUPPORTED = 1, /* Int. exists but has no address for this af */
  IF2IP_FOUND = 2 /* The address has been stored in "buf" */
} if2ip_re...
```

[↑ Back to docs](if2ip_h_docs.md)

### `IF2IP_NOT_FOUND`

```
typedef enum {
  IF2IP_NOT_FOUND = 0, /* Interface not found */
  IF2IP_AF_NOT_SUPPORTED = 1, /* Int. exists but has no address for this af */
```

[↑ Back to docs](if2ip_h_docs.md)

### `IFHWADDRLEN`

```
#define IFNAMSIZ 16
#define IFHWADDRLEN 6
  union {
```

[↑ Back to docs](if2ip_h_docs.md)

### `IFNAMSIZ`

```
struct ifreq {
#define IFNAMSIZ 16
#define IFHWADDRLEN 6
```

[↑ Back to docs](if2ip_h_docs.md)

### `INTERIX`

```

#ifdef __INTERIX

```

[↑ Back to docs](if2ip_h_docs.md)

### `IPV6_SCOPE_GLOBAL`

```
/* IPv6 address scopes. */
#define IPV6_SCOPE_GLOBAL       0       /* Global scope. */
#define IPV6_SCOPE_LINKLOCAL    1       /* Link-local scope. */
```

[↑ Back to docs](if2ip_h_docs.md)

### `IPV6_SCOPE_LINKLOCAL`

```
#define IPV6_SCOPE_GLOBAL       0       /* Global scope. */
#define IPV6_SCOPE_LINKLOCAL    1       /* Link-local scope. */
#define IPV6_SCOPE_SITELOC...
```

[↑ Back to docs](if2ip_h_docs.md)

### `IPV6_SCOPE_NODELOCAL`

```
#define IPV6_SCOPE_UNIQUELOCAL  3       /* Unique local */
#define IPV6_SCOPE_NODELOCAL    4       /* Loopback. */

```

[↑ Back to docs](if2ip_h_docs.md)

### `IPV6_SCOPE_SITELOCAL`

```
#define IPV6_SCOPE_LINKLOCAL    1       /* Link-local scope. */
#define IPV6_SCOPE_SITELOCAL    2       /* Site-local scope (deprecated). */
#define I...
```

[↑ Back to docs](if2ip_h_docs.md)

### `IPV6_SCOPE_UNIQUELOCAL`

```
#define IPV6_SCOPE_SITELOCAL    2       /* Site-local scope (deprecated). */
#define IPV6_SCOPE_UNIQUELOCAL  3       /* Unique local */
#define IPV6_S...
```

[↑ Back to docs](if2ip_h_docs.md)

### `IPv6`

```

/* IPv6 address scopes. */
#define IPV6_SCOPE_GLOBAL       0       /* Global scope. */
```

[↑ Back to docs](if2ip_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](if2ip_h_docs.md)

### `Int`

```
typedef enum {
  IF2IP_NOT_FOUND = 0, /* Interface not found */
  IF2IP_AF_NOT_SUPPORTED = 1, /* Int. exists but has no address for this af */
```

[↑ Back to docs](if2ip_h_docs.md)

### `Interface`

```
typedef enum {
  IF2IP_NOT_FOUND = 0, /* Interface not found */
  IF2IP_AF_NOT_SUPPORTED = 1, /* Int. exists but has no address for this af */
```

[↑ Back to docs](if2ip_h_docs.md)

### `if2ip_result_t`

```
  IF2IP_FOUND = 2 /* The address has been stored in "buf" */
} if2ip_result_t;

```

[↑ Back to docs](if2ip_h_docs.md)

### `ifdef`

```

#ifdef USE_IPV6
unsigned int Curl_ipv6_scope(const struct sockaddr *sa);
```

[↑ Back to docs](if2ip_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_IF2IP_H
#define HEADER_CURL_IF2IP_H
```

[↑ Back to docs](if2ip_h_docs.md)

### `ifr_addr`

```
#define ifr_name ifr_ifrn.ifrn_name /* interface name */
#define ifr_addr ifr_ifru.ifru_addr /* address */
#define ifr_broadaddr ifr_ifru.ifru_broadad...
```

[↑ Back to docs](if2ip_h_docs.md)

### `ifr_broadaddr`

```
#define ifr_addr ifr_ifru.ifru_addr /* address */
#define ifr_broadaddr ifr_ifru.ifru_broadaddr /* broadcast address */
#define ifr_netmask ifr_ifru.i...
```

[↑ Back to docs](if2ip_h_docs.md)

### `ifr_flags`

```
#define ifr_netmask ifr_ifru.ifru_netmask /* interface net mask */
#define ifr_flags ifr_ifru.ifru_flags /* flags */
#define ifr_hwaddr ifr_ifru.ifru_...
```

[↑ Back to docs](if2ip_h_docs.md)

### `ifr_hwaddr`

```
#define ifr_flags ifr_ifru.ifru_flags /* flags */
#define ifr_hwaddr ifr_ifru.ifru_hwaddr /* MAC address */
#define ifr_metric ifr_ifru.ifru_metric /*...
```

[↑ Back to docs](if2ip_h_docs.md)

### `ifr_ifrn`

```
    char ifrn_name[IFNAMSIZ]; /* if name, e.g. "en0" */
  } ifr_ifrn;

```

[↑ Back to docs](if2ip_h_docs.md)

### `ifr_ifru`

```
   int ifru_mtu;
 } ifr_ifru;
};
```

[↑ Back to docs](if2ip_h_docs.md)

### `ifr_metric`

```
#define ifr_hwaddr ifr_ifru.ifru_hwaddr /* MAC address */
#define ifr_metric ifr_ifru.ifru_metric /* metric */
#define ifr_mtu ifr_ifru.ifru_mtu /* mt...
```

[↑ Back to docs](if2ip_h_docs.md)

### `ifr_mtu`

```
#define ifr_metric ifr_ifru.ifru_metric /* metric */
#define ifr_mtu ifr_ifru.ifru_mtu /* mtu */

```

[↑ Back to docs](if2ip_h_docs.md)

### `ifr_name`

```

#define ifr_name ifr_ifrn.ifrn_name /* interface name */
#define ifr_addr ifr_ifru.ifru_addr /* address */
```

[↑ Back to docs](if2ip_h_docs.md)

### `ifr_netmask`

```
#define ifr_broadaddr ifr_ifru.ifru_broadaddr /* broadcast address */
#define ifr_netmask ifr_ifru.ifru_netmask /* interface net mask */
#define ifr_f...
```

[↑ Back to docs](if2ip_h_docs.md)

### `ifreq`

```
/* Nedelcho Stanev's work-around for SFU 3.0 */
struct ifreq {
#define IFNAMSIZ 16
```

[↑ Back to docs](if2ip_h_docs.md)

### `ifrn_name`

```
  union {
    char ifrn_name[IFNAMSIZ]; /* if name, e.g. "en0" */
  } ifr_ifrn;
```

[↑ Back to docs](if2ip_h_docs.md)

### `ifru_addr`

```
 union {
   struct sockaddr ifru_addr;
   struct sockaddr ifru_broadaddr;
```

[↑ Back to docs](if2ip_h_docs.md)

### `ifru_broadaddr`

```
   struct sockaddr ifru_addr;
   struct sockaddr ifru_broadaddr;
   struct sockaddr ifru_netmask;
```

[↑ Back to docs](if2ip_h_docs.md)

### `ifru_flags`

```
   struct sockaddr ifru_hwaddr;
   short ifru_flags;
   int ifru_metric;
```

[↑ Back to docs](if2ip_h_docs.md)

### `ifru_hwaddr`

```
   struct sockaddr ifru_netmask;
   struct sockaddr ifru_hwaddr;
   short ifru_flags;
```

[↑ Back to docs](if2ip_h_docs.md)

### `ifru_metric`

```
   short ifru_flags;
   int ifru_metric;
   int ifru_mtu;
```

[↑ Back to docs](if2ip_h_docs.md)

### `ifru_mtu`

```
   int ifru_metric;
   int ifru_mtu;
 } ifr_ifru;
```

[↑ Back to docs](if2ip_h_docs.md)

### `ifru_netmask`

```
   struct sockaddr ifru_broadaddr;
   struct sockaddr ifru_netmask;
   struct sockaddr ifru_hwaddr;
```

[↑ Back to docs](if2ip_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](if2ip_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](if2ip_h_docs.md)

### `int`

```
#ifdef USE_IPV6
unsigned int Curl_ipv6_scope(const struct sockaddr *sa);
#else
```

[↑ Back to docs](if2ip_h_docs.md)

### `interf`

```
#endif
                          const char *interf,
                          char *buf, size_t buf_size);
```

[↑ Back to docs](if2ip_h_docs.md)

### `interface`

```

#define ifr_name ifr_ifrn.ifrn_name /* interface name */
#define ifr_addr ifr_ifru.ifru_addr /* address */
```

[↑ Back to docs](if2ip_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](if2ip_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](if2ip_h_docs.md)

### `Link`

```
#define IPV6_SCOPE_GLOBAL       0       /* Global scope. */
#define IPV6_SCOPE_LINKLOCAL    1       /* Link-local scope. */
#define IPV6_SCOPE_SITELOC...
```

[↑ Back to docs](if2ip_h_docs.md)

### `Loopback`

```
#define IPV6_SCOPE_UNIQUELOCAL  3       /* Unique local */
#define IPV6_SCOPE_NODELOCAL    4       /* Loopback. */

```

[↑ Back to docs](if2ip_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](if2ip_h_docs.md)

### `local`

```
#define IPV6_SCOPE_GLOBAL       0       /* Global scope. */
#define IPV6_SCOPE_LINKLOCAL    1       /* Link-local scope. */
#define IPV6_SCOPE_SITELOC...
```

[↑ Back to docs](if2ip_h_docs.md)

### `local_scope_id`

```
                          unsigned int remote_scope,
                          unsigned int local_scope_id,
#endif
```

[↑ Back to docs](if2ip_h_docs.md)


## M

### `MAC`

```
#define ifr_flags ifr_ifru.ifru_flags /* flags */
#define ifr_hwaddr ifr_ifru.ifru_hwaddr /* MAC address */
#define ifr_metric ifr_ifru.ifru_metric /*...
```

[↑ Back to docs](if2ip_h_docs.md)

### `mask`

```
   struct sockaddr ifru_broadaddr;
   struct sockaddr ifru_netmask;
   struct sockaddr ifru_hwaddr;
```

[↑ Back to docs](if2ip_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](if2ip_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](if2ip_h_docs.md)

### `metric`

```
   short ifru_flags;
   int ifru_metric;
   int ifru_mtu;
```

[↑ Back to docs](if2ip_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](if2ip_h_docs.md)

### `mtu`

```
   int ifru_metric;
   int ifru_mtu;
 } ifr_ifru;
```

[↑ Back to docs](if2ip_h_docs.md)


## N

### `Nedelcho`

```

/* Nedelcho Stanev's work-around for SFU 3.0 */
struct ifreq {
```

[↑ Back to docs](if2ip_h_docs.md)

### `name`

```
  union {
    char ifrn_name[IFNAMSIZ]; /* if name, e.g. "en0" */
  } ifr_ifrn;
```

[↑ Back to docs](if2ip_h_docs.md)

### `net`

```
   struct sockaddr ifru_broadaddr;
   struct sockaddr ifru_netmask;
   struct sockaddr ifru_hwaddr;
```

[↑ Back to docs](if2ip_h_docs.md)

### `not`

```
typedef enum {
  IF2IP_NOT_FOUND = 0, /* Interface not found */
  IF2IP_AF_NOT_SUPPORTED = 1, /* Int. exists but has no address for this af */
```

[↑ Back to docs](if2ip_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](if2ip_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](if2ip_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](if2ip_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](if2ip_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](if2ip_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](if2ip_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](if2ip_h_docs.md)

### `remote_scope`

```
#ifdef USE_IPV6
                          unsigned int remote_scope,
                          unsigned int local_scope_id,
```

[↑ Back to docs](if2ip_h_docs.md)


## S

### `SFU`

```

/* Nedelcho Stanev's work-around for SFU 3.0 */
struct ifreq {
```

[↑ Back to docs](if2ip_h_docs.md)

### `SIOCGIFADDR`

```

#define SIOCGIFADDR _IOW('s', 102, struct ifreq) /* Get if addr */

```

[↑ Back to docs](if2ip_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](if2ip_h_docs.md)

### `Site`

```
#define IPV6_SCOPE_LINKLOCAL    1       /* Link-local scope. */
#define IPV6_SCOPE_SITELOCAL    2       /* Site-local scope (deprecated). */
#define I...
```

[↑ Back to docs](if2ip_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](if2ip_h_docs.md)

### `Stanev`

```

/* Nedelcho Stanev's work-around for SFU 3.0 */
struct ifreq {
```

[↑ Back to docs](if2ip_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](if2ip_h_docs.md)

### `scope`

```

/* IPv6 address scopes. */
#define IPV6_SCOPE_GLOBAL       0       /* Global scope. */
```

[↑ Back to docs](if2ip_h_docs.md)

### `scopes`

```

/* IPv6 address scopes. */
#define IPV6_SCOPE_GLOBAL       0       /* Global scope. */
```

[↑ Back to docs](if2ip_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](if2ip_h_docs.md)

### `short`

```
   struct sockaddr ifru_hwaddr;
   short ifru_flags;
   int ifru_metric;
```

[↑ Back to docs](if2ip_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](if2ip_h_docs.md)

### `size_t`

```
                          const char *interf,
                          char *buf, size_t buf_size);

```

[↑ Back to docs](if2ip_h_docs.md)

### `sockaddr`

```
#ifdef USE_IPV6
unsigned int Curl_ipv6_scope(const struct sockaddr *sa);
#else
```

[↑ Back to docs](if2ip_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](if2ip_h_docs.md)

### `stored`

```
  IF2IP_AF_NOT_SUPPORTED = 1, /* Int. exists but has no address for this af */
  IF2IP_FOUND = 2 /* The address has been stored in "buf" */
} if2ip_re...
```

[↑ Back to docs](if2ip_h_docs.md)

### `struct`

```
#ifdef USE_IPV6
unsigned int Curl_ipv6_scope(const struct sockaddr *sa);
#else
```

[↑ Back to docs](if2ip_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](if2ip_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](if2ip_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](if2ip_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](if2ip_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](if2ip_h_docs.md)

### `typedef`

```

typedef enum {
  IF2IP_NOT_FOUND = 0, /* Interface not found */
```

[↑ Back to docs](if2ip_h_docs.md)


## U

### `USE_IPV6`

```

#ifdef USE_IPV6
unsigned int Curl_ipv6_scope(const struct sockaddr *sa);
```

[↑ Back to docs](if2ip_h_docs.md)

### `Unique`

```
#define IPV6_SCOPE_SITELOCAL    2       /* Site-local scope (deprecated). */
#define IPV6_SCOPE_UNIQUELOCAL  3       /* Unique local */
#define IPV6_S...
```

[↑ Back to docs](if2ip_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](if2ip_h_docs.md)

### `union`

```
#define IFHWADDRLEN 6
  union {
    char ifrn_name[IFNAMSIZ]; /* if name, e.g. "en0" */
```

[↑ Back to docs](if2ip_h_docs.md)

### `unsigned`

```
#ifdef USE_IPV6
unsigned int Curl_ipv6_scope(const struct sockaddr *sa);
#else
```

[↑ Back to docs](if2ip_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](if2ip_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](if2ip_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](if2ip_h_docs.md)

### `was`

```

/* This define was added by Daniel to avoid an extra #ifdef INTERIX in the
   C code. */
```

[↑ Back to docs](if2ip_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](if2ip_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](if2ip_h_docs.md)

### `work`

```

/* Nedelcho Stanev's work-around for SFU 3.0 */
struct ifreq {
```

[↑ Back to docs](if2ip_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](if2ip_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](if2ip_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
