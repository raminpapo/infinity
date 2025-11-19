# Keywords Index: if2ip.c

**Source:** `third_party/curl/lib/if2ip.c`
**Total Keywords:** 212

---


## A

### `AF_INET`

```
{
  if(sa->sa_family == AF_INET6) {
    const struct sockaddr_in6 * sa6 = (const struct sockaddr_in6 *)(void *) sa;
```

[↑ Back to docs](if2ip_c_docs.md)

### `AF_INET6`

```
{
  if(sa->sa_family == AF_INET6) {
    const struct sockaddr_in6 * sa6 = (const struct sockaddr_in6 *)(void *) sa;
```

[↑ Back to docs](if2ip_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](if2ip_c_docs.md)

### `Assume`

```
       that does not exist and an interface that has no address of the
       correct family. Assume the interface does not exist */
    return IF2IP_...
```

[↑ Back to docs](if2ip_c_docs.md)

### `addr`

```
#ifdef HAVE_IFADDRS_H
#  include <ifaddrs.h>
#endif
```

[↑ Back to docs](if2ip_c_docs.md)

### `address`

```
#ifdef USE_IPV6
/* Return the scope of the given address. */
unsigned int Curl_ipv6_scope(const struct sockaddr *sa)
```

[↑ Back to docs](if2ip_c_docs.md)

### `addresses`

```
              if(ifscope != remote_scope) {
                /* We are interested only in interface addresses whose scope
                   matches th...
```

[↑ Back to docs](if2ip_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](if2ip_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](if2ip_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](if2ip_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#  include <arpa/inet.h>
#endif
```

[↑ Back to docs](if2ip_c_docs.md)

### `as`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](if2ip_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](if2ip_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](if2ip_c_docs.md)

### `between`

```
    sclose(dummy);
    /* With SIOCGIFADDR, we cannot tell the difference between an interface
       that does not exist and an interface that has no...
```

[↑ Back to docs](if2ip_c_docs.md)

### `break`

```
      if(w || b[15] != 0x01)
        break;
      return IPV6_SCOPE_NODELOCAL;
```

[↑ Back to docs](if2ip_c_docs.md)

### `buf`

```
                          const char *interf,
                          char *buf, size_t buf_size)
{
```

[↑ Back to docs](if2ip_c_docs.md)

### `buf_size`

```
                          const char *interf,
                          char *buf, size_t buf_size)
{
```

[↑ Back to docs](if2ip_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](if2ip_c_docs.md)

### `CURL_DISABLE_BINDLOCAL`

```

#ifndef CURL_DISABLE_BINDLOCAL

```

[↑ Back to docs](if2ip_c_docs.md)

### `CURL_SOCKET_BAD`

```
  dummy = socket(AF_INET, SOCK_STREAM, 0);
  if(CURL_SOCKET_BAD == dummy)
    return IF2IP_NOT_FOUND;
```

[↑ Back to docs](if2ip_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](if2ip_c_docs.md)

### `Curl_if2ip`

```

if2ip_result_t Curl_if2ip(int af,
#ifdef USE_IPV6
```

[↑ Back to docs](if2ip_c_docs.md)

### `Curl_inet_ntop`

```
            res = IF2IP_FOUND;
            ip = Curl_inet_ntop(af, addr, ipstr, sizeof(ipstr));
            msnprintf(buf, buf_size, "%s%s", ip, scope...
```

[↑ Back to docs](if2ip_c_docs.md)

### `Curl_ipv6_scope`

```
/* Return the scope of the given address. */
unsigned int Curl_ipv6_scope(const struct sockaddr *sa)
{
```

[↑ Back to docs](if2ip_c_docs.md)

### `cannot`

```
    sclose(dummy);
    /* With SIOCGIFADDR, we cannot tell the difference between an interface
       that does not exist and an interface that has no...
```

[↑ Back to docs](if2ip_c_docs.md)

### `case`

```
#include "inet_ntop.h"
#include "strcase.h"
#include "if2ip.h"
```

[↑ Back to docs](if2ip_c_docs.md)

### `char`

```
    const struct sockaddr_in6 * sa6 = (const struct sockaddr_in6 *)(void *) sa;
    const unsigned char *b = sa6->sin6_addr.s6_addr;
    unsigned shor...
```

[↑ Back to docs](if2ip_c_docs.md)

### `connect`

```
                /* We are interested only in interface addresses whose scope
                   matches the remote address we want to connect to: glob...
```

[↑ Back to docs](if2ip_c_docs.md)

### `const`

```
/* Return the scope of the given address. */
unsigned int Curl_ipv6_scope(const struct sockaddr *sa)
{
```

[↑ Back to docs](if2ip_c_docs.md)

### `continue`

```
                  res = IF2IP_AF_NOT_SUPPORTED;
                continue;
              }
```

[↑ Back to docs](if2ip_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](if2ip_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](if2ip_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](if2ip_c_docs.md)

### `correct`

```
       that does not exist and an interface that has no address of the
       correct family. Assume the interface does not exist */
    return IF2IP_...
```

[↑ Back to docs](if2ip_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](if2ip_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](if2ip_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](if2ip_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](if2ip_c_docs.md)

### `curl_socket_t`

```
  struct sockaddr_in *s;
  curl_socket_t dummy;
  size_t len;
```

[↑ Back to docs](if2ip_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](if2ip_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](if2ip_c_docs.md)

### `default`

```
      return IPV6_SCOPE_NODELOCAL;
    default:
      break;
```

[↑ Back to docs](if2ip_c_docs.md)

### `defined`

```

#if defined(HAVE_GETIFADDRS)

```

[↑ Back to docs](if2ip_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](if2ip_c_docs.md)

### `difference`

```
    sclose(dummy);
    /* With SIOCGIFADDR, we cannot tell the difference between an interface
       that does not exist and an interface that has no...
```

[↑ Back to docs](if2ip_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](if2ip_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](if2ip_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](if2ip_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](if2ip_c_docs.md)

### `does`

```
    /* With SIOCGIFADDR, we cannot tell the difference between an interface
       that does not exist and an interface that has no address of the
   ...
```

[↑ Back to docs](if2ip_c_docs.md)

### `dummy`

```
  struct sockaddr_in *s;
  curl_socket_t dummy;
  size_t len;
```

[↑ Back to docs](if2ip_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](if2ip_c_docs.md)

### `elif`

```

#elif defined(HAVE_IOCTL_SIOCGIFADDR)

```

[↑ Back to docs](if2ip_c_docs.md)

### `else`

```
            }
            else
#endif
```

[↑ Back to docs](if2ip_c_docs.md)

### `endif`

```
#  include <netinet/in.h>
#endif
#ifdef HAVE_ARPA_INET_H
```

[↑ Back to docs](if2ip_c_docs.md)

### `etc`

```
                   matches the remote address we want to connect to: global
                   for global, link-local for link-local, etc... */
      ...
```

[↑ Back to docs](if2ip_c_docs.md)

### `exist`

```
    /* With SIOCGIFADDR, we cannot tell the difference between an interface
       that does not exist and an interface that has no address of the
   ...
```

[↑ Back to docs](if2ip_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](if2ip_c_docs.md)


## F

### `family`

```
{
  if(sa->sa_family == AF_INET6) {
    const struct sockaddr_in6 * sa6 = (const struct sockaddr_in6 *)(void *) sa;
```

[↑ Back to docs](if2ip_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](if2ip_c_docs.md)

### `files`

```
#include "if2ip.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](if2ip_c_docs.md)

### `for`

```
  if(getifaddrs(&head) >= 0) {
    for(iface = head; iface != NULL; iface = iface->ifa_next) {
      if(iface->ifa_addr) {
```

[↑ Back to docs](if2ip_c_docs.md)

### `freeifaddrs`

```

    freeifaddrs(head);
  }
```

[↑ Back to docs](if2ip_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](if2ip_c_docs.md)


## G

### `getifaddrs`

```

  if(getifaddrs(&head) >= 0) {
    for(iface = head; iface != NULL; iface = iface->ifa_next) {
```

[↑ Back to docs](if2ip_c_docs.md)

### `given`

```
#ifdef USE_IPV6
/* Return the scope of the given address. */
unsigned int Curl_ipv6_scope(const struct sockaddr *sa)
```

[↑ Back to docs](if2ip_c_docs.md)

### `global`

```
                /* We are interested only in interface addresses whose scope
                   matches the remote address we want to connect to: glob...
```

[↑ Back to docs](if2ip_c_docs.md)


## H

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#  include <arpa/inet.h>
```

[↑ Back to docs](if2ip_c_docs.md)

### `HAVE_GETIFADDRS`

```

#if defined(HAVE_GETIFADDRS)

```

[↑ Back to docs](if2ip_c_docs.md)

### `HAVE_IFADDRS_H`

```
#endif
#ifdef HAVE_IFADDRS_H
#  include <ifaddrs.h>
```

[↑ Back to docs](if2ip_c_docs.md)

### `HAVE_IOCTL_SIOCGIFADDR`

```

#elif defined(HAVE_IOCTL_SIOCGIFADDR)

```

[↑ Back to docs](if2ip_c_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#  include <netdb.h>
```

[↑ Back to docs](if2ip_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#  include <netinet/in.h>
```

[↑ Back to docs](if2ip_c_docs.md)

### `HAVE_NET_IF_H`

```
#endif
#ifdef HAVE_NET_IF_H
#  include <net/if.h>
```

[↑ Back to docs](if2ip_c_docs.md)

### `HAVE_SOCKADDR_IN6_SIN6_SCOPE_ID`

```
#if defined(USE_IPV6) && \
    !defined(HAVE_SOCKADDR_IN6_SIN6_SCOPE_ID)
  (void) local_scope_id;
```

[↑ Back to docs](if2ip_c_docs.md)

### `HAVE_STROPTS_H`

```
#endif
#ifdef HAVE_STROPTS_H
#  include <stropts.h>
```

[↑ Back to docs](if2ip_c_docs.md)

### `HAVE_SYS_IOCTL_H`

```
#endif
#ifdef HAVE_SYS_IOCTL_H
#  include <sys/ioctl.h>
```

[↑ Back to docs](if2ip_c_docs.md)

### `HAVE_SYS_SOCKIO_H`

```
#endif
#ifdef HAVE_SYS_SOCKIO_H
#  include <sys/sockio.h>
```

[↑ Back to docs](if2ip_c_docs.md)

### `Handle`

```

    if((b[0] & 0xFE) == 0xFC) /* Handle ULAs */
      return IPV6_SCOPE_UNIQUELOCAL;
```

[↑ Back to docs](if2ip_c_docs.md)

### `has`

```
    /* With SIOCGIFADDR, we cannot tell the difference between an interface
       that does not exist and an interface that has no address of the
   ...
```

[↑ Back to docs](if2ip_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](if2ip_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](if2ip_c_docs.md)

### `head`

```
{
  struct ifaddrs *iface, *head;
  if2ip_result_t res = IF2IP_NOT_FOUND;
```

[↑ Back to docs](if2ip_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](if2ip_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](if2ip_c_docs.md)


## I

### `IF2IP_AF_NOT_SUPPORTED`

```
                if(res == IF2IP_NOT_FOUND)
                  res = IF2IP_AF_NOT_SUPPORTED;
                continue;
```

[↑ Back to docs](if2ip_c_docs.md)

### `IF2IP_FOUND`

```
                &((struct sockaddr_in *)(void *)iface->ifa_addr)->sin_addr;
            res = IF2IP_FOUND;
            ip = Curl_inet_ntop(af, addr, i...
```

[↑ Back to docs](if2ip_c_docs.md)

### `IF2IP_NOT_FOUND`

```
  struct ifaddrs *iface, *head;
  if2ip_result_t res = IF2IP_NOT_FOUND;

```

[↑ Back to docs](if2ip_c_docs.md)

### `IPV6_SCOPE_GLOBAL`

```
  }
  return IPV6_SCOPE_GLOBAL;
}
```

[↑ Back to docs](if2ip_c_docs.md)

### `IPV6_SCOPE_LINKLOCAL`

```
    case 0xFE80:
      return IPV6_SCOPE_LINKLOCAL;
    case 0xFEC0:
```

[↑ Back to docs](if2ip_c_docs.md)

### `IPV6_SCOPE_NODELOCAL`

```
        break;
      return IPV6_SCOPE_NODELOCAL;
    default:
```

[↑ Back to docs](if2ip_c_docs.md)

### `IPV6_SCOPE_SITELOCAL`

```
    case 0xFEC0:
      return IPV6_SCOPE_SITELOCAL;
    case 0x0000:
```

[↑ Back to docs](if2ip_c_docs.md)

### `IPV6_SCOPE_UNIQUELOCAL`

```
    if((b[0] & 0xFE) == 0xFC) /* Handle ULAs */
      return IPV6_SCOPE_UNIQUELOCAL;
    switch(w & 0xFFC0) {
```

[↑ Back to docs](if2ip_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](if2ip_c_docs.md)

### `Include`

```
#ifdef HAVE_SOCKADDR_IN6_SIN6_SCOPE_ID
              /* Include the scope of this interface as part of the address */
              scopeid = ((struct...
```

[↑ Back to docs](if2ip_c_docs.md)

### `if2ip`

```
#include "strcase.h"
#include "if2ip.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](if2ip_c_docs.md)

### `if2ip_result_t`

```

if2ip_result_t Curl_if2ip(int af,
#ifdef USE_IPV6
```

[↑ Back to docs](if2ip_c_docs.md)

### `ifa_addr`

```
    for(iface = head; iface != NULL; iface = iface->ifa_next) {
      if(iface->ifa_addr) {
        if(iface->ifa_addr->sa_family == af) {
```

[↑ Back to docs](if2ip_c_docs.md)

### `ifa_name`

```
        if(iface->ifa_addr->sa_family == af) {
          if(strcasecompare(iface->ifa_name, interf)) {
            void *addr;
```

[↑ Back to docs](if2ip_c_docs.md)

### `ifa_next`

```
  if(getifaddrs(&head) >= 0) {
    for(iface = head; iface != NULL; iface = iface->ifa_next) {
      if(iface->ifa_addr) {
```

[↑ Back to docs](if2ip_c_docs.md)

### `iface`

```
{
  struct ifaddrs *iface, *head;
  if2ip_result_t res = IF2IP_NOT_FOUND;
```

[↑ Back to docs](if2ip_c_docs.md)

### `ifaddrs`

```
#ifdef HAVE_IFADDRS_H
#  include <ifaddrs.h>
#endif
```

[↑ Back to docs](if2ip_c_docs.md)

### `ifdef`

```

#ifdef HAVE_NETINET_IN_H
#  include <netinet/in.h>
```

[↑ Back to docs](if2ip_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_BINDLOCAL

```

[↑ Back to docs](if2ip_c_docs.md)

### `ifr_addr`

```
  memcpy(req.ifr_name, interf, len + 1);
  req.ifr_addr.sa_family = AF_INET;

```

[↑ Back to docs](if2ip_c_docs.md)

### `ifr_name`

```
  len = strlen(interf);
  if(len >= sizeof(req.ifr_name))
    return IF2IP_NOT_FOUND;
```

[↑ Back to docs](if2ip_c_docs.md)

### `ifreq`

```
{
  struct ifreq req;
  struct in_addr in;
```

[↑ Back to docs](if2ip_c_docs.md)

### `ifscope`

```
#endif
              unsigned int ifscope = Curl_ipv6_scope(iface->ifa_addr);

```

[↑ Back to docs](if2ip_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](if2ip_c_docs.md)

### `in_addr`

```
              addr =
                &((struct sockaddr_in *)(void *)iface->ifa_addr)->sin_addr;
            res = IF2IP_FOUND;
```

[↑ Back to docs](if2ip_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](if2ip_c_docs.md)

### `inet`

```
#ifdef HAVE_NETINET_IN_H
#  include <netinet/in.h>
#endif
```

[↑ Back to docs](if2ip_c_docs.md)

### `inet_ntop`

```

#include "inet_ntop.h"
#include "strcase.h"
```

[↑ Back to docs](if2ip_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](if2ip_c_docs.md)

### `interested`

```
              if(ifscope != remote_scope) {
                /* We are interested only in interface addresses whose scope
                   matches th...
```

[↑ Back to docs](if2ip_c_docs.md)

### `interf`

```
#endif
                          const char *interf,
                          char *buf, size_t buf_size)
```

[↑ Back to docs](if2ip_c_docs.md)

### `interface`

```
              if(ifscope != remote_scope) {
                /* We are interested only in interface addresses whose scope
                   matches th...
```

[↑ Back to docs](if2ip_c_docs.md)

### `ioctl`

```
#ifdef HAVE_SYS_IOCTL_H
#  include <sys/ioctl.h>
#endif
```

[↑ Back to docs](if2ip_c_docs.md)

### `ipstr`

```
            char scope[12] = "";
            char ipstr[64];
#ifdef USE_IPV6
```

[↑ Back to docs](if2ip_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](if2ip_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](if2ip_c_docs.md)

### `last`

```
#include "if2ip.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](if2ip_c_docs.md)

### `len`

```
  curl_socket_t dummy;
  size_t len;
  const char *r;
```

[↑ Back to docs](if2ip_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](if2ip_c_docs.md)

### `link`

```
                   matches the remote address we want to connect to: global
                   for global, link-local for link-local, etc... */
      ...
```

[↑ Back to docs](if2ip_c_docs.md)

### `local`

```
                          unsigned int remote_scope,
                          unsigned int local_scope_id,
#endif
```

[↑ Back to docs](if2ip_c_docs.md)

### `local_scope_id`

```
                          unsigned int remote_scope,
                          unsigned int local_scope_id,
#endif
```

[↑ Back to docs](if2ip_c_docs.md)


## M

### `match`

```
                /* We are interested only in interface addresses whose scope
                   matches the remote address we want to connect to: glob...
```

[↑ Back to docs](if2ip_c_docs.md)

### `matches`

```
                /* We are interested only in interface addresses whose scope
                   matches the remote address we want to connect to: glob...
```

[↑ Back to docs](if2ip_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](if2ip_c_docs.md)

### `memcpy`

```
  memset(&req, 0, sizeof(req));
  memcpy(req.ifr_name, interf, len + 1);
  req.ifr_addr.sa_family = AF_INET;
```

[↑ Back to docs](if2ip_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](if2ip_c_docs.md)

### `memset`

```

  memset(&req, 0, sizeof(req));
  memcpy(req.ifr_name, interf, len + 1);
```

[↑ Back to docs](if2ip_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](if2ip_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](if2ip_c_docs.md)

### `msnprintf`

```
              if(scopeid)
                msnprintf(scope, sizeof(scope), "%%%u", scopeid);
#endif
```

[↑ Back to docs](if2ip_c_docs.md)


## N

### `NULL`

```
  if(getifaddrs(&head) >= 0) {
    for(iface = head; iface != NULL; iface = iface->ifa_next) {
      if(iface->ifa_addr) {
```

[↑ Back to docs](if2ip_c_docs.md)

### `net`

```
#ifdef HAVE_NETINET_IN_H
#  include <netinet/in.h>
#endif
```

[↑ Back to docs](if2ip_c_docs.md)

### `netdb`

```
#ifdef HAVE_NETDB_H
#  include <netdb.h>
#endif
```

[↑ Back to docs](if2ip_c_docs.md)

### `netinet`

```
#ifdef HAVE_NETINET_IN_H
#  include <netinet/in.h>
#endif
```

[↑ Back to docs](if2ip_c_docs.md)

### `not`

```
    sclose(dummy);
    /* With SIOCGIFADDR, we cannot tell the difference between an interface
       that does not exist and an interface that has no...
```

[↑ Back to docs](if2ip_c_docs.md)


## O

### `only`

```
              if(ifscope != remote_scope) {
                /* We are interested only in interface addresses whose scope
                   matches th...
```

[↑ Back to docs](if2ip_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](if2ip_c_docs.md)

### `order`

```
#include "if2ip.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](if2ip_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](if2ip_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](if2ip_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](if2ip_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](if2ip_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](if2ip_c_docs.md)


## R

### `Return`

```
#ifdef USE_IPV6
/* Return the scope of the given address. */
unsigned int Curl_ipv6_scope(const struct sockaddr *sa)
```

[↑ Back to docs](if2ip_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](if2ip_c_docs.md)

### `remote`

```
#ifdef USE_IPV6
                          unsigned int remote_scope,
                          unsigned int local_scope_id,
```

[↑ Back to docs](if2ip_c_docs.md)

### `remote_scope`

```
#ifdef USE_IPV6
                          unsigned int remote_scope,
                          unsigned int local_scope_id,
```

[↑ Back to docs](if2ip_c_docs.md)

### `req`

```
{
  struct ifreq req;
  struct in_addr in;
```

[↑ Back to docs](if2ip_c_docs.md)

### `res`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](if2ip_c_docs.md)

### `return`

```
    if((b[0] & 0xFE) == 0xFC) /* Handle ULAs */
      return IPV6_SCOPE_UNIQUELOCAL;
    switch(w & 0xFFC0) {
```

[↑ Back to docs](if2ip_c_docs.md)


## S

### `SIOCGIFADDR`

```

#elif defined(HAVE_IOCTL_SIOCGIFADDR)

```

[↑ Back to docs](if2ip_c_docs.md)

### `SOCK_STREAM`

```

  dummy = socket(AF_INET, SOCK_STREAM, 0);
  if(CURL_SOCKET_BAD == dummy)
```

[↑ Back to docs](if2ip_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](if2ip_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](if2ip_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](if2ip_c_docs.md)

### `s6_addr`

```
    const struct sockaddr_in6 * sa6 = (const struct sockaddr_in6 *)(void *) sa;
    const unsigned char *b = sa6->sin6_addr.s6_addr;
    unsigned shor...
```

[↑ Back to docs](if2ip_c_docs.md)

### `sa6`

```
  if(sa->sa_family == AF_INET6) {
    const struct sockaddr_in6 * sa6 = (const struct sockaddr_in6 *)(void *) sa;
    const unsigned char *b = sa6->si...
```

[↑ Back to docs](if2ip_c_docs.md)

### `sa_family`

```
{
  if(sa->sa_family == AF_INET6) {
    const struct sockaddr_in6 * sa6 = (const struct sockaddr_in6 *)(void *) sa;
```

[↑ Back to docs](if2ip_c_docs.md)

### `sclose`

```
  if(ioctl(dummy, SIOCGIFADDR, &req) < 0) {
    sclose(dummy);
    /* With SIOCGIFADDR, we cannot tell the difference between an interface
```

[↑ Back to docs](if2ip_c_docs.md)

### `scope`

```
#ifdef USE_IPV6
/* Return the scope of the given address. */
unsigned int Curl_ipv6_scope(const struct sockaddr *sa)
```

[↑ Back to docs](if2ip_c_docs.md)

### `scopeid`

```
#ifdef HAVE_SOCKADDR_IN6_SIN6_SCOPE_ID
              unsigned int scopeid = 0;
#endif
```

[↑ Back to docs](if2ip_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](if2ip_c_docs.md)

### `short`

```
    const unsigned char *b = sa6->sin6_addr.s6_addr;
    unsigned short w = (unsigned short) ((b[0] << 8) | b[1]);

```

[↑ Back to docs](if2ip_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](if2ip_c_docs.md)

### `sin6_addr`

```
    const struct sockaddr_in6 * sa6 = (const struct sockaddr_in6 *)(void *) sa;
    const unsigned char *b = sa6->sin6_addr.s6_addr;
    unsigned shor...
```

[↑ Back to docs](if2ip_c_docs.md)

### `sin6_scope_id`

```
              scopeid = ((struct sockaddr_in6 *)(void *)iface->ifa_addr)
                            ->sin6_scope_id;

```

[↑ Back to docs](if2ip_c_docs.md)

### `sin_addr`

```
              addr =
                &((struct sockaddr_in *)(void *)iface->ifa_addr)->sin_addr;
            res = IF2IP_FOUND;
```

[↑ Back to docs](if2ip_c_docs.md)

### `sin_family`

```
  memcpy(&in, &s->sin_addr, sizeof(in));
  r = Curl_inet_ntop(s->sin_family, &in, buf, buf_size);

```

[↑ Back to docs](if2ip_c_docs.md)

### `size_t`

```
                          const char *interf,
                          char *buf, size_t buf_size)
{
```

[↑ Back to docs](if2ip_c_docs.md)

### `sizeof`

```
              if(scopeid)
                msnprintf(scope, sizeof(scope), "%%%u", scopeid);
#endif
```

[↑ Back to docs](if2ip_c_docs.md)

### `sockaddr`

```
/* Return the scope of the given address. */
unsigned int Curl_ipv6_scope(const struct sockaddr *sa)
{
```

[↑ Back to docs](if2ip_c_docs.md)

### `sockaddr_in`

```
  if(sa->sa_family == AF_INET6) {
    const struct sockaddr_in6 * sa6 = (const struct sockaddr_in6 *)(void *) sa;
    const unsigned char *b = sa6->si...
```

[↑ Back to docs](if2ip_c_docs.md)

### `sockaddr_in6`

```
  if(sa->sa_family == AF_INET6) {
    const struct sockaddr_in6 * sa6 = (const struct sockaddr_in6 *)(void *) sa;
    const unsigned char *b = sa6->si...
```

[↑ Back to docs](if2ip_c_docs.md)

### `socket`

```
  struct sockaddr_in *s;
  curl_socket_t dummy;
  size_t len;
```

[↑ Back to docs](if2ip_c_docs.md)

### `sockio`

```
#ifdef HAVE_SYS_SOCKIO_H
#  include <sys/sockio.h>
#endif
```

[↑ Back to docs](if2ip_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](if2ip_c_docs.md)

### `strcase`

```
#include "inet_ntop.h"
#include "strcase.h"
#include "if2ip.h"
```

[↑ Back to docs](if2ip_c_docs.md)

### `strcasecompare`

```
        if(iface->ifa_addr->sa_family == af) {
          if(strcasecompare(iface->ifa_name, interf)) {
            void *addr;
```

[↑ Back to docs](if2ip_c_docs.md)

### `strlen`

```

  len = strlen(interf);
  if(len >= sizeof(req.ifr_name))
```

[↑ Back to docs](if2ip_c_docs.md)

### `stropts`

```
#ifdef HAVE_STROPTS_H
#  include <stropts.h>
#endif
```

[↑ Back to docs](if2ip_c_docs.md)

### `struct`

```
/* Return the scope of the given address. */
unsigned int Curl_ipv6_scope(const struct sockaddr *sa)
{
```

[↑ Back to docs](if2ip_c_docs.md)

### `switch`

```
      return IPV6_SCOPE_UNIQUELOCAL;
    switch(w & 0xFFC0) {
    case 0xFE80:
```

[↑ Back to docs](if2ip_c_docs.md)

### `sys`

```
#ifdef HAVE_SYS_IOCTL_H
#  include <sys/ioctl.h>
#endif
```

[↑ Back to docs](if2ip_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](if2ip_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](if2ip_c_docs.md)

### `tell`

```
    sclose(dummy);
    /* With SIOCGIFADDR, we cannot tell the difference between an interface
       that does not exist and an interface that has no...
```

[↑ Back to docs](if2ip_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](if2ip_c_docs.md)

### `that`

```
    /* With SIOCGIFADDR, we cannot tell the difference between an interface
       that does not exist and an interface that has no address of the
   ...
```

[↑ Back to docs](if2ip_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](if2ip_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](if2ip_c_docs.md)


## U

### `ULAs`

```

    if((b[0] & 0xFE) == 0xFC) /* Handle ULAs */
      return IPV6_SCOPE_UNIQUELOCAL;
```

[↑ Back to docs](if2ip_c_docs.md)

### `USE_IPV6`

```

#ifdef USE_IPV6
/* Return the scope of the given address. */
```

[↑ Back to docs](if2ip_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](if2ip_c_docs.md)

### `unsigned`

```
/* Return the scope of the given address. */
unsigned int Curl_ipv6_scope(const struct sockaddr *sa)
{
```

[↑ Back to docs](if2ip_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](if2ip_c_docs.md)


## V

### `void`

```
  if(sa->sa_family == AF_INET6) {
    const struct sockaddr_in6 * sa6 = (const struct sockaddr_in6 *)(void *) sa;
    const unsigned char *b = sa6->si...
```

[↑ Back to docs](if2ip_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](if2ip_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](if2ip_c_docs.md)

### `With`

```
    sclose(dummy);
    /* With SIOCGIFADDR, we cannot tell the difference between an interface
       that does not exist and an interface that has no...
```

[↑ Back to docs](if2ip_c_docs.md)

### `want`

```
                /* We are interested only in interface addresses whose scope
                   matches the remote address we want to connect to: glob...
```

[↑ Back to docs](if2ip_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](if2ip_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](if2ip_c_docs.md)

### `whose`

```
              if(ifscope != remote_scope) {
                /* We are interested only in interface addresses whose scope
                   matches th...
```

[↑ Back to docs](if2ip_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](if2ip_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](if2ip_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
