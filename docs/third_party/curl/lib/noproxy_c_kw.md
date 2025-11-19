# Keywords Index: noproxy.c

**Source:** `third_party/curl/lib/noproxy.c`
**Total Keywords:** 224

---


## A

### `AF_INET`

```

  if(1 != Curl_inet_pton(AF_INET, ipv4, &address))
    return FALSE;
```

[↑ Back to docs](noproxy_c_docs.md)

### `AF_INET6`

```
    return FALSE;
  if(1 != Curl_inet_pton(AF_INET6, ipv6, address))
    return FALSE;
```

[↑ Back to docs](noproxy_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](noproxy_c_docs.md)

### `address`

```
/*
 * Curl_cidr4_match() returns TRUE if the given IPv4 address is within the
 * specified CIDR address range.
```

[↑ Back to docs](noproxy_c_docs.md)

### `after`

```
      } /* if(tokenlen) */
      /* pass blanks after pattern */
      while(ISBLANK(*p))
```

[↑ Back to docs](noproxy_c_docs.md)

### `all`

```
  /*
   * If we do not have a hostname at all, like for example with a FILE
   * transfer, we have nothing to interrogate the noproxy list with.
```

[↑ Back to docs](noproxy_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](noproxy_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](noproxy_c_docs.md)

### `any`

```
        break;
      /* pass any number of commas */
      while(*p == ',')
```

[↑ Back to docs](noproxy_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](noproxy_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](noproxy_c_docs.md)

### `asterisk`

```
   *   (a comma-separated list of hosts which should
   *   not be proxied, or an asterisk to override
   *   all proxy variables)
```

[↑ Back to docs](noproxy_c_docs.md)

### `atoi`

```
               the value will then be rejected in the cidr function */
            bits = (unsigned int)atoi(slash + 1);
            *slash = 0; /* nu...
```

[↑ Back to docs](noproxy_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](noproxy_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](noproxy_c_docs.md)

### `bits`

```
                               const char *network, /* 1.2.3.4 address */
                               unsigned int bits)
{
```

[↑ Back to docs](noproxy_c_docs.md)

### `blanks`

```

      /* pass blanks */
      while(*p && ISBLANK(*p))
```

[↑ Back to docs](noproxy_c_docs.md)

### `bool`

```
 */
UNITTEST bool Curl_cidr4_match(const char *ipv4,    /* 1.2.3.4 address */
                               const char *network, /* 1.2.3.4 address *...
```

[↑ Back to docs](noproxy_c_docs.md)

### `break`

```
          /* case C passes through, not a match */
          break;
        case TYPE_IPV4:
```

[↑ Back to docs](noproxy_c_docs.md)

### `buffer`

```
            break;
          /* copy the check name to a temp buffer */
          memcpy(checkip, check, tokenlen);
```

[↑ Back to docs](noproxy_c_docs.md)

### `bytes`

```
#ifdef USE_IPV6
  unsigned int bytes;
  unsigned int rest;
```

[↑ Back to docs](noproxy_c_docs.md)


## C

### `CIDR`

```
 * Curl_cidr4_match() returns TRUE if the given IPv4 address is within the
 * specified CIDR address range.
 */
```

[↑ Back to docs](noproxy_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](noproxy_c_docs.md)

### `CURL_DISABLE_PROXY`

```

#ifndef CURL_DISABLE_PROXY

```

[↑ Back to docs](noproxy_c_docs.md)

### `Checks`

```
/****************************************************************
* Checks if the host is in the noproxy list. returns TRUE if it matches and
* theref...
```

[↑ Back to docs](noproxy_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](noproxy_c_docs.md)

### `Curl_check_noproxy`

```
****************************************************************/
bool Curl_check_noproxy(const char *name, const char *no_proxy)
{
```

[↑ Back to docs](noproxy_c_docs.md)

### `Curl_cidr4_match`

```
/*
 * Curl_cidr4_match() returns TRUE if the given IPv4 address is within the
 * specified CIDR address range.
```

[↑ Back to docs](noproxy_c_docs.md)

### `Curl_cidr6_match`

```

UNITTEST bool Curl_cidr6_match(const char *ipv6,
                               const char *network,
```

[↑ Back to docs](noproxy_c_docs.md)

### `Curl_inet_pton`

```

  if(1 != Curl_inet_pton(AF_INET, ipv4, &address))
    return FALSE;
```

[↑ Back to docs](noproxy_c_docs.md)

### `cannot`

```
          if(tokenlen >= sizeof(checkip))
            /* this cannot match */
            break;
```

[↑ Back to docs](noproxy_c_docs.md)

### `case`

```
#include "inet_pton.h"
#include "strcase.h"
#include "noproxy.h"
```

[↑ Back to docs](noproxy_c_docs.md)

### `char`

```
 */
UNITTEST bool Curl_cidr4_match(const char *ipv4,    /* 1.2.3.4 address */
                               const char *network, /* 1.2.3.4 address *...
```

[↑ Back to docs](noproxy_c_docs.md)

### `check`

```
  unsigned int address = 0;
  unsigned int check = 0;

```

[↑ Back to docs](noproxy_c_docs.md)

### `checkip`

```
          unsigned int bits = 0;
          char checkip[128];
          if(tokenlen >= sizeof(checkip))
```

[↑ Back to docs](noproxy_c_docs.md)

### `cidr`

```
/*
 * Curl_cidr4_match() returns TRUE if the given IPv4 address is within the
 * specified CIDR address range.
```

[↑ Back to docs](noproxy_c_docs.md)

### `com`

```
  /* no_proxy=domain1.dom,host.domain2.dom
   *   (a comma-separated list of hosts which should
   *   not be proxied, or an asterisk to override
```

[↑ Back to docs](noproxy_c_docs.md)

### `comma`

```
  /* no_proxy=domain1.dom,host.domain2.dom
   *   (a comma-separated list of hosts which should
   *   not be proxied, or an asterisk to override
```

[↑ Back to docs](noproxy_c_docs.md)

### `commas`

```
        break;
      /* pass any number of commas */
      while(*p == ',')
```

[↑ Back to docs](noproxy_c_docs.md)

### `const`

```
 */
UNITTEST bool Curl_cidr4_match(const char *ipv4,    /* 1.2.3.4 address */
                               const char *network, /* 1.2.3.4 address *...
```

[↑ Back to docs](noproxy_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](noproxy_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](noproxy_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](noproxy_c_docs.md)

### `crazy`

```
          if(slash) {
            /* if the bits variable gets a crazy value here, that is fine as
               the value will then be rejected in t...
```

[↑ Back to docs](noproxy_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](noproxy_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](noproxy_c_docs.md)


## D

### `DOES`

```
             B: www.example.com matches 'example.com'
             C: nonexample.com DOES NOT match 'example.com'
          */
```

[↑ Back to docs](noproxy_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](noproxy_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](noproxy_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](noproxy_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](noproxy_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](noproxy_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](noproxy_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](noproxy_c_docs.md)

### `dom`

```

  /* no_proxy=domain1.dom,host.domain2.dom
   *   (a comma-separated list of hosts which should
```

[↑ Back to docs](noproxy_c_docs.md)

### `domain`

```

  /* no_proxy=domain1.dom,host.domain2.dom
   *   (a comma-separated list of hosts which should
```

[↑ Back to docs](noproxy_c_docs.md)

### `domain1`

```

  /* no_proxy=domain1.dom,host.domain2.dom
   *   (a comma-separated list of hosts which should
```

[↑ Back to docs](noproxy_c_docs.md)

### `domain2`

```

  /* no_proxy=domain1.dom,host.domain2.dom
   *   (a comma-separated list of hosts which should
```

[↑ Back to docs](noproxy_c_docs.md)

### `dot`

```
      else {
        /* ignore trailing dots in the hostname */
        if(name[namelen - 1] == '.')
```

[↑ Back to docs](noproxy_c_docs.md)

### `dots`

```
      else {
        /* ignore trailing dots in the hostname */
        if(name[namelen - 1] == '.')
```

[↑ Back to docs](noproxy_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](noproxy_c_docs.md)

### `else`

```
  return TRUE;
#else
  (void)ipv6;
```

[↑ Back to docs](noproxy_c_docs.md)

### `endif`

```
#include <netinet/in.h>
#endif

```

[↑ Back to docs](noproxy_c_docs.md)

### `endptr`

```
    if(name[0] == '[') {
      char *endptr;
      /* IPv6 numerical address */
```

[↑ Back to docs](noproxy_c_docs.md)

### `ends`

```
        p++;
      /* if not a comma, this ends the loop */
      if(*p != ',')
```

[↑ Back to docs](noproxy_c_docs.md)

### `enum`

```

enum nametype {
  TYPE_HOST,
```

[↑ Back to docs](noproxy_c_docs.md)

### `exact`

```
          if(tokenlen == namelen)
            /* case A, exact match */
            match = strncasecompare(token, name, namelen);
```

[↑ Back to docs](noproxy_c_docs.md)

### `example`

```
  /*
   * If we do not have a hostname at all, like for example with a FILE
   * transfer, we have nothing to interrogate the noproxy list with.
```

[↑ Back to docs](noproxy_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](noproxy_c_docs.md)


## F

### `FALSE`

```
    /* strange input */
    return FALSE;

```

[↑ Back to docs](noproxy_c_docs.md)

### `FILE`

```
  /*
   * If we do not have a hostname at all, like for example with a FILE
   * transfer, we have nothing to interrogate the noproxy list with.
```

[↑ Back to docs](noproxy_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](noproxy_c_docs.md)

### `fine`

```
          if(slash) {
            /* if the bits variable gets a crazy value here, that is fine as
               the value will then be rejected in t...
```

[↑ Back to docs](noproxy_c_docs.md)

### `for`

```
* Checks if the host is in the noproxy list. returns TRUE if it matches and
* therefore the proxy should NOT be used.
********************************...
```

[↑ Back to docs](noproxy_c_docs.md)

### `fprintf`

```
#if 0
    fprintf(stderr, "Host %s (%x) network %s (%x) bits %u mask %x => %x\n",
            ipv4, haddr, network, hcheck, bits, mask,
```

[↑ Back to docs](noproxy_c_docs.md)

### `function`

```
            /* if the bits variable gets a crazy value here, that is fine as
               the value will then be rejected in the cidr function */
  ...
```

[↑ Back to docs](noproxy_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](noproxy_c_docs.md)


## G

### `gets`

```
          if(slash) {
            /* if the bits variable gets a crazy value here, that is fine as
               the value will then be rejected in t...
```

[↑ Back to docs](noproxy_c_docs.md)

### `given`

```
/*
 * Curl_cidr4_match() returns TRUE if the given IPv4 address is within the
 * specified CIDR address range.
```

[↑ Back to docs](noproxy_c_docs.md)


## H

### `HAVE_ARPA_INET_H`

```

#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](noproxy_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](noproxy_c_docs.md)

### `Host`

```
#if 0
    fprintf(stderr, "Host %s (%x) network %s (%x) bits %u mask %x => %x\n",
            ipv4, haddr, network, hcheck, bits, mask,
```

[↑ Back to docs](noproxy_c_docs.md)

### `haddr`

```
    unsigned int mask = 0xffffffff << (32 - bits);
    unsigned int haddr = htonl(address);
    unsigned int hcheck = htonl(check);
```

[↑ Back to docs](noproxy_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](noproxy_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](noproxy_c_docs.md)

### `hcheck`

```
    unsigned int haddr = htonl(address);
    unsigned int hcheck = htonl(check);
#if 0
```

[↑ Back to docs](noproxy_c_docs.md)

### `here`

```
* Checks if the host is in the noproxy list. returns TRUE if it matches and
* therefore the proxy should NOT be used.
********************************...
```

[↑ Back to docs](noproxy_c_docs.md)

### `host`

```
/****************************************************************
* Checks if the host is in the noproxy list. returns TRUE if it matches and
* theref...
```

[↑ Back to docs](noproxy_c_docs.md)

### `hostip`

```
{
  char hostip[128];

```

[↑ Back to docs](noproxy_c_docs.md)

### `hostname`

```
  /*
   * If we do not have a hostname at all, like for example with a FILE
   * transfer, we have nothing to interrogate the noproxy list with.
```

[↑ Back to docs](noproxy_c_docs.md)

### `hosts`

```
  /* no_proxy=domain1.dom,host.domain2.dom
   *   (a comma-separated list of hosts which should
   *   not be proxied, or an asterisk to override
```

[↑ Back to docs](noproxy_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](noproxy_c_docs.md)

### `htonl`

```
    unsigned int mask = 0xffffffff << (32 - bits);
    unsigned int haddr = htonl(address);
    unsigned int hcheck = htonl(check);
```

[↑ Back to docs](noproxy_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](noproxy_c_docs.md)


## I

### `IPv4`

```
/*
 * Curl_cidr4_match() returns TRUE if the given IPv4 address is within the
 * specified CIDR address range.
```

[↑ Back to docs](noproxy_c_docs.md)

### `IPv6`

```
      char *endptr;
      /* IPv6 numerical address */
      endptr = strchr(name, ']');
```

[↑ Back to docs](noproxy_c_docs.md)

### `ISBLANK`

```
      /* pass blanks */
      while(*p && ISBLANK(*p))
        p++;
```

[↑ Back to docs](noproxy_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](noproxy_c_docs.md)

### `ifdef`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](noproxy_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_PROXY

```

[↑ Back to docs](noproxy_c_docs.md)

### `ignore`

```
      else {
        /* ignore trailing dots in the hostname */
        if(name[namelen - 1] == '.')
```

[↑ Back to docs](noproxy_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](noproxy_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](noproxy_c_docs.md)

### `inet`

```

#include "inet_pton.h"
#include "strcase.h"
```

[↑ Back to docs](noproxy_c_docs.md)

### `inet_pton`

```

#include "inet_pton.h"
#include "strcase.h"
```

[↑ Back to docs](noproxy_c_docs.md)

### `input`

```
  if(bits > 32)
    /* strange input */
    return FALSE;
```

[↑ Back to docs](noproxy_c_docs.md)

### `int`

```
                               const char *network, /* 1.2.3.4 address */
                               unsigned int bits)
{
```

[↑ Back to docs](noproxy_c_docs.md)

### `interrogate`

```
   * If we do not have a hostname at all, like for example with a FILE
   * transfer, we have nothing to interrogate the noproxy list with.
   */
```

[↑ Back to docs](noproxy_c_docs.md)

### `ipv4`

```
 */
UNITTEST bool Curl_cidr4_match(const char *ipv4,    /* 1.2.3.4 address */
                               const char *network, /* 1.2.3.4 address *...
```

[↑ Back to docs](noproxy_c_docs.md)

### `ipv6`

```

UNITTEST bool Curl_cidr6_match(const char *ipv6,
                               const char *network,
```

[↑ Back to docs](noproxy_c_docs.md)


## J

### `just`

```

    /* NO_PROXY was specified and it was not just an asterisk */

```

[↑ Back to docs](noproxy_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](noproxy_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](noproxy_c_docs.md)

### `leading`

```
          if(tokenlen && (*token == '.')) {
            /* ignore leading token dot as well */
            token++;
```

[↑ Back to docs](noproxy_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](noproxy_c_docs.md)

### `like`

```
  /*
   * If we do not have a hostname at all, like for example with a FILE
   * transfer, we have nothing to interrogate the noproxy list with.
```

[↑ Back to docs](noproxy_c_docs.md)

### `list`

```
/****************************************************************
* Checks if the host is in the noproxy list. returns TRUE if it matches and
* theref...
```

[↑ Back to docs](noproxy_c_docs.md)

### `loop`

```
        p++;
      /* if not a comma, this ends the loop */
      if(*p != ',')
```

[↑ Back to docs](noproxy_c_docs.md)


## M

### `mask`

```
  if(bits && (bits != 32)) {
    unsigned int mask = 0xffffffff << (32 - bits);
    unsigned int haddr = htonl(address);
```

[↑ Back to docs](noproxy_c_docs.md)

### `match`

```
/*
 * Curl_cidr4_match() returns TRUE if the given IPv4 address is within the
 * specified CIDR address range.
```

[↑ Back to docs](noproxy_c_docs.md)

### `matches`

```
/****************************************************************
* Checks if the host is in the noproxy list. returns TRUE if it matches and
* theref...
```

[↑ Back to docs](noproxy_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](noproxy_c_docs.md)

### `memcmp`

```
    return FALSE;
  if(bytes && memcmp(address, check, bytes))
    return FALSE;
```

[↑ Back to docs](noproxy_c_docs.md)

### `memcpy`

```
        return FALSE;
      memcpy(hostip, name, namelen);
      hostip[namelen] = 0;
```

[↑ Back to docs](noproxy_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](noproxy_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](noproxy_c_docs.md)


## N

### `NOT`

```
* Checks if the host is in the noproxy list. returns TRUE if it matches and
* therefore the proxy should NOT be used.
********************************...
```

[↑ Back to docs](noproxy_c_docs.md)

### `NO_PROXY`

```

    /* NO_PROXY was specified and it was not just an asterisk */

```

[↑ Back to docs](noproxy_c_docs.md)

### `name`

```

enum nametype {
  TYPE_HOST,
```

[↑ Back to docs](noproxy_c_docs.md)

### `namelen`

```
    const char *p = no_proxy;
    size_t namelen;
    enum nametype type = TYPE_HOST;
```

[↑ Back to docs](noproxy_c_docs.md)

### `nametype`

```

enum nametype {
  TYPE_HOST,
```

[↑ Back to docs](noproxy_c_docs.md)

### `netinet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](noproxy_c_docs.md)

### `network`

```
UNITTEST bool Curl_cidr4_match(const char *ipv4,    /* 1.2.3.4 address */
                               const char *network, /* 1.2.3.4 address */
  ...
```

[↑ Back to docs](noproxy_c_docs.md)

### `no_proxy`

```
****************************************************************/
bool Curl_check_noproxy(const char *name, const char *no_proxy)
{
```

[↑ Back to docs](noproxy_c_docs.md)

### `nonexample`

```
             B: www.example.com matches 'example.com'
             C: nonexample.com DOES NOT match 'example.com'
          */
```

[↑ Back to docs](noproxy_c_docs.md)

### `noproxy`

```
#include "strcase.h"
#include "noproxy.h"

```

[↑ Back to docs](noproxy_c_docs.md)

### `not`

```
  /*
   * If we do not have a hostname at all, like for example with a FILE
   * transfer, we have nothing to interrogate the noproxy list with.
```

[↑ Back to docs](noproxy_c_docs.md)

### `nothing`

```
   * If we do not have a hostname at all, like for example with a FILE
   * transfer, we have nothing to interrogate the noproxy list with.
   */
```

[↑ Back to docs](noproxy_c_docs.md)

### `null`

```
            bits = (unsigned int)atoi(slash + 1);
            *slash = 0; /* null terminate there */
          }
```

[↑ Back to docs](noproxy_c_docs.md)

### `number`

```
        break;
      /* pass any number of commas */
      while(*p == ',')
```

[↑ Back to docs](noproxy_c_docs.md)

### `numerical`

```
      char *endptr;
      /* IPv6 numerical address */
      endptr = strchr(name, ']');
```

[↑ Back to docs](noproxy_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](noproxy_c_docs.md)

### `over`

```
   *   (a comma-separated list of hosts which should
   *   not be proxied, or an asterisk to override
   *   all proxy variables)
```

[↑ Back to docs](noproxy_c_docs.md)

### `override`

```
   *   (a comma-separated list of hosts which should
   *   not be proxied, or an asterisk to override
   *   all proxy variables)
```

[↑ Back to docs](noproxy_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](noproxy_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](noproxy_c_docs.md)

### `pass`

```

      /* pass blanks */
      while(*p && ISBLANK(*p))
```

[↑ Back to docs](noproxy_c_docs.md)

### `passes`

```
          }
          /* case C passes through, not a match */
          break;
```

[↑ Back to docs](noproxy_c_docs.md)

### `pattern`

```
      token = p;
      /* pass over the pattern */
      while(*p && !ISBLANK(*p) && (*p != ',')) {
```

[↑ Back to docs](noproxy_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](noproxy_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](noproxy_c_docs.md)

### `proxied`

```
   *   (a comma-separated list of hosts which should
   *   not be proxied, or an asterisk to override
   *   all proxy variables)
```

[↑ Back to docs](noproxy_c_docs.md)

### `proxy`

```
#include "strcase.h"
#include "noproxy.h"

```

[↑ Back to docs](noproxy_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](noproxy_c_docs.md)


## R

### `range`

```
 * Curl_cidr4_match() returns TRUE if the given IPv4 address is within the
 * specified CIDR address range.
 */
```

[↑ Back to docs](noproxy_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](noproxy_c_docs.md)

### `rejected`

```
            /* if the bits variable gets a crazy value here, that is fine as
               the value will then be rejected in the cidr function */
  ...
```

[↑ Back to docs](noproxy_c_docs.md)

### `rest`

```
  unsigned int bytes;
  unsigned int rest;
  unsigned char address[16];
```

[↑ Back to docs](noproxy_c_docs.md)

### `return`

```
/*
 * Curl_cidr4_match() returns TRUE if the given IPv4 address is within the
 * specified CIDR address range.
```

[↑ Back to docs](noproxy_c_docs.md)

### `returns`

```
/*
 * Curl_cidr4_match() returns TRUE if the given IPv4 address is within the
 * specified CIDR address range.
```

[↑ Back to docs](noproxy_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](noproxy_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](noproxy_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](noproxy_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](noproxy_c_docs.md)

### `separated`

```
  /* no_proxy=domain1.dom,host.domain2.dom
   *   (a comma-separated list of hosts which should
   *   not be proxied, or an asterisk to override
```

[↑ Back to docs](noproxy_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](noproxy_c_docs.md)

### `size_t`

```
    const char *p = no_proxy;
    size_t namelen;
    enum nametype type = TYPE_HOST;
```

[↑ Back to docs](noproxy_c_docs.md)

### `sizeof`

```
      namelen = endptr - name;
      if(namelen >= sizeof(hostip))
        return FALSE;
```

[↑ Back to docs](noproxy_c_docs.md)

### `slash`

```
          const char *check = token;
          char *slash;
          unsigned int bits = 0;
```

[↑ Back to docs](noproxy_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](noproxy_c_docs.md)

### `specified`

```
 * Curl_cidr4_match() returns TRUE if the given IPv4 address is within the
 * specified CIDR address range.
 */
```

[↑ Back to docs](noproxy_c_docs.md)

### `stderr`

```
#if 0
    fprintf(stderr, "Host %s (%x) network %s (%x) bits %u mask %x => %x\n",
            ipv4, haddr, network, hcheck, bits, mask,
```

[↑ Back to docs](noproxy_c_docs.md)

### `strange`

```
  if(bits > 32)
    /* strange input */
    return FALSE;
```

[↑ Back to docs](noproxy_c_docs.md)

### `strcase`

```
#include "inet_pton.h"
#include "strcase.h"
#include "noproxy.h"
```

[↑ Back to docs](noproxy_c_docs.md)

### `strchr`

```
      /* IPv6 numerical address */
      endptr = strchr(name, ']');
      if(!endptr)
```

[↑ Back to docs](noproxy_c_docs.md)

### `strcmp`

```
    enum nametype type = TYPE_HOST;
    if(!strcmp("*", no_proxy))
      return TRUE;
```

[↑ Back to docs](noproxy_c_docs.md)

### `strlen`

```
      unsigned int address;
      namelen = strlen(name);
      if(1 == Curl_inet_pton(AF_INET, name, &address))
```

[↑ Back to docs](noproxy_c_docs.md)

### `strncasecompare`

```
            /* case A, exact match */
            match = strncasecompare(token, name, namelen);
          else if(tokenlen < namelen) {
```

[↑ Back to docs](noproxy_c_docs.md)

### `switch`

```
      if(tokenlen) {
        switch(type) {
        case TYPE_HOST:
```

[↑ Back to docs](noproxy_c_docs.md)


## T

### `TRUE`

```
/*
 * Curl_cidr4_match() returns TRUE if the given IPv4 address is within the
 * specified CIDR address range.
```

[↑ Back to docs](noproxy_c_docs.md)

### `TYPE_HOST`

```
enum nametype {
  TYPE_HOST,
  TYPE_IPV4,
```

[↑ Back to docs](noproxy_c_docs.md)

### `TYPE_IPV4`

```
  TYPE_HOST,
  TYPE_IPV4,
  TYPE_IPV6
```

[↑ Back to docs](noproxy_c_docs.md)

### `TYPE_IPV6`

```
  TYPE_IPV4,
  TYPE_IPV6
};
```

[↑ Back to docs](noproxy_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](noproxy_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](noproxy_c_docs.md)

### `tailmatch`

```
          else if(tokenlen < namelen) {
            /* case B, tailmatch domain */
            match = (name[namelen - tokenlen - 1] == '.') &&
```

[↑ Back to docs](noproxy_c_docs.md)

### `temp`

```
            break;
          /* copy the check name to a temp buffer */
          memcpy(checkip, check, tokenlen);
```

[↑ Back to docs](noproxy_c_docs.md)

### `terminate`

```
            bits = (unsigned int)atoi(slash + 1);
            *slash = 0; /* null terminate there */
          }
```

[↑ Back to docs](noproxy_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](noproxy_c_docs.md)

### `that`

```
          if(slash) {
            /* if the bits variable gets a crazy value here, that is fine as
               the value will then be rejected in t...
```

[↑ Back to docs](noproxy_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](noproxy_c_docs.md)

### `then`

```
            /* if the bits variable gets a crazy value here, that is fine as
               the value will then be rejected in the cidr function */
  ...
```

[↑ Back to docs](noproxy_c_docs.md)

### `there`

```
* Checks if the host is in the noproxy list. returns TRUE if it matches and
* therefore the proxy should NOT be used.
********************************...
```

[↑ Back to docs](noproxy_c_docs.md)

### `therefore`

```
* Checks if the host is in the noproxy list. returns TRUE if it matches and
* therefore the proxy should NOT be used.
********************************...
```

[↑ Back to docs](noproxy_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](noproxy_c_docs.md)

### `through`

```
          }
          /* case C passes through, not a match */
          break;
```

[↑ Back to docs](noproxy_c_docs.md)

### `token`

```
    while(*p) {
      const char *token;
      size_t tokenlen = 0;
```

[↑ Back to docs](noproxy_c_docs.md)

### `tokenlen`

```
      const char *token;
      size_t tokenlen = 0;
      bool match = FALSE;
```

[↑ Back to docs](noproxy_c_docs.md)

### `trailing`

```
      else {
        /* ignore trailing dots in the hostname */
        if(name[namelen - 1] == '.')
```

[↑ Back to docs](noproxy_c_docs.md)

### `transfer`

```
   * If we do not have a hostname at all, like for example with a FILE
   * transfer, we have nothing to interrogate the noproxy list with.
   */
```

[↑ Back to docs](noproxy_c_docs.md)

### `type`

```

enum nametype {
  TYPE_HOST,
```

[↑ Back to docs](noproxy_c_docs.md)


## U

### `UNITTEST`

```
 */
UNITTEST bool Curl_cidr4_match(const char *ipv4,    /* 1.2.3.4 address */
                               const char *network, /* 1.2.3.4 address *...
```

[↑ Back to docs](noproxy_c_docs.md)

### `USE_IPV6`

```
{
#ifdef USE_IPV6
  unsigned int bytes;
```

[↑ Back to docs](noproxy_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](noproxy_c_docs.md)

### `unsigned`

```
                               const char *network, /* 1.2.3.4 address */
                               unsigned int bits)
{
```

[↑ Back to docs](noproxy_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](noproxy_c_docs.md)

### `used`

```
* Checks if the host is in the noproxy list. returns TRUE if it matches and
* therefore the proxy should NOT be used.
********************************...
```

[↑ Back to docs](noproxy_c_docs.md)


## V

### `value`

```
          if(slash) {
            /* if the bits variable gets a crazy value here, that is fine as
               the value will then be rejected in t...
```

[↑ Back to docs](noproxy_c_docs.md)

### `variable`

```
   *   not be proxied, or an asterisk to override
   *   all proxy variables)
   */
```

[↑ Back to docs](noproxy_c_docs.md)

### `variables`

```
   *   not be proxied, or an asterisk to override
   *   all proxy variables)
   */
```

[↑ Back to docs](noproxy_c_docs.md)

### `void`

```
#else
  (void)ipv6;
  (void)network;
```

[↑ Back to docs](noproxy_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](noproxy_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](noproxy_c_docs.md)

### `was`

```

    /* NO_PROXY was specified and it was not just an asterisk */

```

[↑ Back to docs](noproxy_c_docs.md)

### `well`

```
          if(tokenlen && (*token == '.')) {
            /* ignore leading token dot as well */
            token++;
```

[↑ Back to docs](noproxy_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](noproxy_c_docs.md)

### `while`

```

    while(*p) {
      const char *token;
```

[↑ Back to docs](noproxy_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](noproxy_c_docs.md)

### `will`

```
            /* if the bits variable gets a crazy value here, that is fine as
               the value will then be rejected in the cidr function */
  ...
```

[↑ Back to docs](noproxy_c_docs.md)

### `with`

```
/*
 * Curl_cidr4_match() returns TRUE if the given IPv4 address is within the
 * specified CIDR address range.
```

[↑ Back to docs](noproxy_c_docs.md)

### `within`

```
/*
 * Curl_cidr4_match() returns TRUE if the given IPv4 address is within the
 * specified CIDR address range.
```

[↑ Back to docs](noproxy_c_docs.md)

### `www`

```
          /* A: example.com matches 'example.com'
             B: www.example.com matches 'example.com'
             C: nonexample.com DOES NOT match ...
```

[↑ Back to docs](noproxy_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](noproxy_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](noproxy_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
