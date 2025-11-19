# Keywords Index: curl_addrinfo.h

**Source:** `third_party/curl/lib/curl_addrinfo.h`
**Total Keywords:** 148

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `abstract`

```
struct Curl_addrinfo *Curl_unix2addr(const char *path, bool *longpath,
                                     bool abstract);
#endif
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `addrinfo`

```
/*
 * Curl_addrinfo is our internal struct definition that we use to allow
 * consistent internal handling of this data. We use this even when the sys...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `ai_addr`

```
  int                   ai_protocol;
  curl_socklen_t        ai_addrlen;   /* Follow rfc3493 struct addrinfo */
  char                 *ai_canonname;
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `ai_addrlen`

```
  int                   ai_protocol;
  curl_socklen_t        ai_addrlen;   /* Follow rfc3493 struct addrinfo */
  char                 *ai_canonname;
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `ai_canonname`

```
  curl_socklen_t        ai_addrlen;   /* Follow rfc3493 struct addrinfo */
  char                 *ai_canonname;
  struct sockaddr      *ai_addr;
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `ai_family`

```
  int                   ai_flags;
  int                   ai_family;
  int                   ai_socktype;
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `ai_flags`

```
struct Curl_addrinfo {
  int                   ai_flags;
  int                   ai_family;
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `ai_next`

```
  struct sockaddr      *ai_addr;
  struct Curl_addrinfo *ai_next;
};
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `ai_protocol`

```
  int                   ai_socktype;
  int                   ai_protocol;
  curl_socklen_t        ai_addrlen;   /* Follow rfc3493 struct addrinfo */
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `ai_socktype`

```
  int                   ai_family;
  int                   ai_socktype;
  int                   ai_protocol;
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `all`

```
/*
 * Curl_addrinfo is our internal struct definition that we use to allow
 * consistent internal handling of this data. We use this even when the sys...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `allow`

```
/*
 * Curl_addrinfo is our internal struct definition that we use to allow
 * consistent internal handling of this data. We use this even when the sys...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#  include <arpa/inet.h>
#endif
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_addrinfo_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `bool`

```
#ifdef USE_UNIX_SOCKETS
struct Curl_addrinfo *Curl_unix2addr(const char *path, bool *longpath,
                                     bool abstract);
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `builds`

```
 * provides an addrinfo structure definition. We use this for all sorts of
 * IPv4 and IPV6 builds.
 */
```

[↑ Back to docs](curl_addrinfo_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `CURLDEBUG`

```

#if defined(CURLDEBUG) && defined(HAVE_GETADDRINFO) && \
    defined(HAVE_FREEADDRINFO)
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `Curl_addrinfo`

```
/*
 * Curl_addrinfo is our internal struct definition that we use to allow
 * consistent internal handling of this data. We use this even when the sys...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `Curl_addrinfo_set_port`

```
#ifdef USE_RESOLVE_ON_IPS
void Curl_addrinfo_set_port(struct Curl_addrinfo *addrinfo, int port);
#else
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `Curl_freeaddrinfo`

```
void
Curl_freeaddrinfo(struct Curl_addrinfo *cahead);

```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `Curl_getaddrinfo_ex`

```
int
Curl_getaddrinfo_ex(const char *nodename,
                    const char *servname,
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `Curl_he2ai`

```
struct Curl_addrinfo *
Curl_he2ai(const struct hostent *he, int port);

```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `Curl_ip2addr`

```
struct Curl_addrinfo *
Curl_ip2addr(int af, const void *inaddr, const char *hostname, int port);

```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `Curl_str2addr`

```

struct Curl_addrinfo *Curl_str2addr(char *dotted, int port);

```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `Curl_unix2addr`

```
#ifdef USE_UNIX_SOCKETS
struct Curl_addrinfo *Curl_unix2addr(const char *path, bool *longpath,
                                     bool abstract);
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `cahead`

```
void
Curl_freeaddrinfo(struct Curl_addrinfo *cahead);

```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `char`

```
  curl_socklen_t        ai_addrlen;   /* Follow rfc3493 struct addrinfo */
  char                 *ai_canonname;
  struct sockaddr      *ai_addr;
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `consistent`

```
 * Curl_addrinfo is our internal struct definition that we use to allow
 * consistent internal handling of this data. We use this even when the system...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `const`

```
int
Curl_getaddrinfo_ex(const char *nodename,
                    const char *servname,
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `curl_dbg_freeaddrinfo`

```
void
curl_dbg_freeaddrinfo(struct addrinfo *freethis, int line, const char *source);
#endif
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `curl_dbg_getaddrinfo`

```
int
curl_dbg_getaddrinfo(const char *hostname, const char *service,
                     const struct addrinfo *hints, struct addrinfo **result,
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `curl_socklen_t`

```
  int                   ai_protocol;
  curl_socklen_t        ai_addrlen;   /* Follow rfc3493 struct addrinfo */
  char                 *ai_canonname;
```

[↑ Back to docs](curl_addrinfo_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `data`

```
 * Curl_addrinfo is our internal struct definition that we use to allow
 * consistent internal handling of this data. We use this even when the system...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_ADDRINFO_H
#define HEADER_CURL_ADDRINFO_H
/***************************************************************************
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `defined`

```

#if defined(CURLDEBUG) && defined(HAVE_GETADDRINFO) && \
    defined(HAVE_FREEADDRINFO)
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `definition`

```
/*
 * Curl_addrinfo is our internal struct definition that we use to allow
 * consistent internal handling of this data. We use this even when the sys...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `dotted`

```

struct Curl_addrinfo *Curl_str2addr(char *dotted, int port);

```

[↑ Back to docs](curl_addrinfo_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `else`

```
void Curl_addrinfo_set_port(struct Curl_addrinfo *addrinfo, int port);
#else
#define Curl_addrinfo_set_port(x,y)
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `endif`

```
#  include <netinet/in.h>
#endif
#ifdef HAVE_NETDB_H
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `even`

```
 * Curl_addrinfo is our internal struct definition that we use to allow
 * consistent internal handling of this data. We use this even when the system...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_addrinfo_h_docs.md)


## F

### `Follow`

```
  int                   ai_protocol;
  curl_socklen_t        ai_addrlen;   /* Follow rfc3493 struct addrinfo */
  char                 *ai_canonname;
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `for`

```
 * consistent internal handling of this data. We use this even when the system
 * provides an addrinfo structure definition. We use this for all sorts...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `freethis`

```
void
curl_dbg_freeaddrinfo(struct addrinfo *freethis, int line, const char *source);
#endif
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_addrinfo_h_docs.md)


## H

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#  include <arpa/inet.h>
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `HAVE_FREEADDRINFO`

```
#if defined(CURLDEBUG) && defined(HAVE_GETADDRINFO) && \
    defined(HAVE_FREEADDRINFO)
void
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `HAVE_GETADDRINFO`

```

#ifdef HAVE_GETADDRINFO
int
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#  include <netdb.h>
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#  include <netinet/in.h>
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `HEADER_CURL_ADDRINFO_H`

```
#ifndef HEADER_CURL_ADDRINFO_H
#define HEADER_CURL_ADDRINFO_H
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `handling`

```
 * Curl_addrinfo is our internal struct definition that we use to allow
 * consistent internal handling of this data. We use this even when the system...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `hints`

```
                    const char *servname,
                    const struct addrinfo *hints,
                    struct Curl_addrinfo **result);
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `hostent`

```
struct Curl_addrinfo *
Curl_he2ai(const struct hostent *he, int port);

```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `hostname`

```
struct Curl_addrinfo *
Curl_ip2addr(int af, const void *inaddr, const char *hostname, int port);

```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_addrinfo_h_docs.md)


## I

### `IPV6`

```
 * provides an addrinfo structure definition. We use this for all sorts of
 * IPv4 and IPV6 builds.
 */
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `IPv4`

```
 * provides an addrinfo structure definition. We use this for all sorts of
 * IPv4 and IPV6 builds.
 */
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `ifdef`

```

#ifdef HAVE_NETINET_IN_H
#  include <netinet/in.h>
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_ADDRINFO_H
#define HEADER_CURL_ADDRINFO_H
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `inaddr`

```
struct Curl_addrinfo *
Curl_ip2addr(int af, const void *inaddr, const char *hostname, int port);

```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `inet`

```
#ifdef HAVE_NETINET_IN_H
#  include <netinet/in.h>
#endif
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `int`

```
/*
 * Curl_addrinfo is our internal struct definition that we use to allow
 * consistent internal handling of this data. We use this even when the sys...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `internal`

```
/*
 * Curl_addrinfo is our internal struct definition that we use to allow
 * consistent internal handling of this data. We use this even when the sys...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_addrinfo_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `line`

```
void
curl_dbg_freeaddrinfo(struct addrinfo *freethis, int line, const char *source);
#endif
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `longpath`

```
#ifdef USE_UNIX_SOCKETS
struct Curl_addrinfo *Curl_unix2addr(const char *path, bool *longpath,
                                     bool abstract);
```

[↑ Back to docs](curl_addrinfo_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_addrinfo_h_docs.md)


## N

### `netdb`

```
#ifdef HAVE_NETDB_H
#  include <netdb.h>
#endif
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `netinet`

```
#ifdef HAVE_NETINET_IN_H
#  include <netinet/in.h>
#endif
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `nodename`

```
int
Curl_getaddrinfo_ex(const char *nodename,
                    const char *servname,
```

[↑ Back to docs](curl_addrinfo_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `our`

```
/*
 * Curl_addrinfo is our internal struct definition that we use to allow
 * consistent internal handling of this data. We use this even when the sys...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `path`

```
#ifdef USE_UNIX_SOCKETS
struct Curl_addrinfo *Curl_unix2addr(const char *path, bool *longpath,
                                     bool abstract);
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `port`

```
struct Curl_addrinfo *
Curl_he2ai(const struct hostent *he, int port);

```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `provides`

```
 * consistent internal handling of this data. We use this even when the system
 * provides an addrinfo structure definition. We use this for all sorts...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_addrinfo_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `result`

```
                    const struct addrinfo *hints,
                    struct Curl_addrinfo **result);
#endif
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `rfc3493`

```
  int                   ai_protocol;
  curl_socklen_t        ai_addrlen;   /* Follow rfc3493 struct addrinfo */
  char                 *ai_canonname;
```

[↑ Back to docs](curl_addrinfo_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `service`

```
int
curl_dbg_getaddrinfo(const char *hostname, const char *service,
                     const struct addrinfo *hints, struct addrinfo **result,
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `servname`

```
Curl_getaddrinfo_ex(const char *nodename,
                    const char *servname,
                    const struct addrinfo *hints,
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `sockaddr`

```
  char                 *ai_canonname;
  struct sockaddr      *ai_addr;
  struct Curl_addrinfo *ai_next;
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `sorts`

```
 * consistent internal handling of this data. We use this even when the system
 * provides an addrinfo structure definition. We use this for all sorts...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `source`

```
void
curl_dbg_freeaddrinfo(struct addrinfo *freethis, int line, const char *source);
#endif
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `stdlib`

```
#  include <inet.h>
#  include <stdlib.h>
#endif
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `struct`

```
/*
 * Curl_addrinfo is our internal struct definition that we use to allow
 * consistent internal handling of this data. We use this even when the sys...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `structure`

```
 * consistent internal handling of this data. We use this even when the system
 * provides an addrinfo structure definition. We use this for all sorts...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `system`

```
 * Curl_addrinfo is our internal struct definition that we use to allow
 * consistent internal handling of this data. We use this even when the system...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `that`

```
/*
 * Curl_addrinfo is our internal struct definition that we use to allow
 * consistent internal handling of this data. We use this even when the sys...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)


## U

### `USE_RESOLVE_ON_IPS`

```
#ifdef HAVE_GETADDRINFO
#ifdef USE_RESOLVE_ON_IPS
void Curl_addrinfo_set_port(struct Curl_addrinfo *addrinfo, int port);
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `USE_UNIX_SOCKETS`

```

#ifdef USE_UNIX_SOCKETS
struct Curl_addrinfo *Curl_unix2addr(const char *path, bool *longpath,
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_addrinfo_h_docs.md)


## V

### `void`

```

void
Curl_freeaddrinfo(struct Curl_addrinfo *cahead);
```

[↑ Back to docs](curl_addrinfo_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `when`

```
 * Curl_addrinfo is our internal struct definition that we use to allow
 * consistent internal handling of this data. We use this even when the system...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_addrinfo_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_addrinfo_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
