# Keywords Index: inet_ntop.c

**Source:** `third_party/curl/lib/inet_ntop.c`
**Total Keywords:** 253

---


## A

### `ACTION`

```
 * INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING
 * FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT,
 * N...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `AF_INET`

```
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake value
...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `AF_INET6`

```
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake value
...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `ALL`

```
 * THE SOFTWARE IS PROVIDED "AS IS" AND INTERNET SOFTWARE CONSORTIUM
 * DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL
 * IMPLIED...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `AND`

```
 *
 * THE SOFTWARE IS PROVIDED "AS IS" AND INTERNET SOFTWARE CONSORTIUM
 * DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `ANY`

```
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL
 * INTERNET SOFTWARE CONSORTIUM BE LIABLE FOR ANY SPECIAL, DIRECT,
 * INDIRECT...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `ARISING`

```
 * FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT,
 * NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION
 * WIT...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `All`

```
   * Keep this in mind if you think this function should have been coded
   * to use pointer overlays. All the world's not a VAX.
   */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `Are`

```
  for(i = 0; i < (IN6ADDRSZ / INT16SZ); i++) {
    /* Are we inside the best run of 0x00's? */
    if(best.base != -1 && i >= best.base && i < (best.b...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `above`

```
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
 * ...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `actual`

```
 * On Windows we store the error in the thread errno, not in the winsock error
 * code. This is to avoid losing the actual last winsock error. When th...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `address`

```
/*
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake val...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `addresses`

```
/*
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake val...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `all`

```
 * purpose with or without fee is hereby granted, provided that the above
 * copyright notice and this permission notice appear in all copies.
 *
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `and`

```
 *
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `any`

```
 *
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `appear`

```
 * purpose with or without fee is hereby granted, provided that the above
 * copyright notice and this permission notice appear in all copies.
 *
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `are`

```
/*
 * Copyright (C) 1996-2022  Internet Software Consortium.
 *
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `array`

```
  /* Preprocess:
   *  Copy the input (bytewise) array into a wordwise array.
   *  Find the longest run of 0x00's in src[] for :: shorthanding.
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `avoid`

```
 * On Windows we store the error in the thread errno, not in the winsock error
 * code. This is to avoid losing the actual last winsock error. When th...
```

[↑ Back to docs](inet_ntop_c_docs.md)


## B

### `base`

```
  struct {
    int base;
    int len;
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `been`

```
   * Crays, there is no such thing as an integer variable with 16 bits.
   * Keep this in mind if you think this function should have been coded
   * ...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `best`

```
    int len;
  } best, cur;
  unsigned int words[IN6ADDRSZ / INT16SZ];
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `binary`

```
/*
 * Convert IPv6 binary address into presentation (printable) format.
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `bits`

```
   * to contain a value of the specified size. On some systems, like
   * Crays, there is no such thing as an integer variable with 16 bits.
   * Keep...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `break`

```
      tp += strlen(tp);
      break;
    }
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `buf`

```
 *
 * Returns pointer to presentation format address (`buf').
 * Returns NULL on error and errno set with the specific
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `bytewise`

```
  /* Preprocess:
   *  Copy the input (bytewise) array into a wordwise array.
   *  Find the longest run of 0x00's in src[] for :: shorthanding.
```

[↑ Back to docs](inet_ntop_c_docs.md)


## C

### `CONNECTION`

```
 * FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT,
 * NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION
 * WIT...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `CONSEQUENTIAL`

```
 * INTERNET SOFTWARE CONSORTIUM BE LIABLE FOR ANY SPECIAL, DIRECT,
 * INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING
 * FROM L...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `CONSORTIUM`

```
 *
 * THE SOFTWARE IS PROVIDED "AS IS" AND INTERNET SOFTWARE CONSORTIUM
 * DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `CONTRACT`

```
 * INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING
 * FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT,
 * N...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `Check`

```

  /* Check for overflow, copy, and we are done.
   */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `Consortium`

```
/*
 * Copyright (C) 1996-2022  Internet Software Consortium.
 *
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `Convert`

```
/*
 * Convert IPv6 binary address into presentation (printable) format.
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `Copy`

```
/*
 * Copyright (C) 1996-2022  Internet Software Consortium.
 *
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `Copyright`

```
/*
 * Copyright (C) 1996-2022  Internet Software Consortium.
 *
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `Crays`

```
   * to contain a value of the specified size. On some systems, like
   * Crays, there is no such thing as an integer variable with 16 bits.
   * Keep...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `Curl_inet_ntop`

```
 */
char *Curl_inet_ntop(int af, const void *src, char *buf, size_t size)
{
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `case`

```
  switch(af) {
  case AF_INET:
    return inet_ntop4((const unsigned char *)src, buf, size);
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `char`

```
 *  - uses no statics
 *  - takes a unsigned char* not an in_addr as input
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `check`

```
 * code. This is to avoid losing the actual last winsock error. When this
 * function returns NULL, check errno not SOCKERRNO.
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `code`

```
/*
 * Original code by Paul Vixie. "curlified" by Gisle Vanem.
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `coded`

```
   * Crays, there is no such thing as an integer variable with 16 bits.
   * Keep this in mind if you think this function should have been coded
   * ...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `const`

```
 *
 * Returns `dst' (as a const)
 * Note:
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `contain`

```
   * Note that int32_t and int16_t need only be "at least" large enough
   * to contain a value of the specified size. On some systems, like
   * Cray...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `continue`

```
        *tp++ = ':';
      continue;
    }
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `copies`

```
 * purpose with or without fee is hereby granted, provided that the above
 * copyright notice and this permission notice appear in all copies.
 *
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `copy`

```
 *
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `copyright`

```
 * purpose with or without fee is hereby granted, provided that the above
 * copyright notice and this permission notice appear in all copies.
 *
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `cur`

```
/*
 * Original code by Paul Vixie. "curlified" by Gisle Vanem.
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `curl_printf`

```
#include "inet_ntop.h"
#include "curl_printf.h"

```

[↑ Back to docs](inet_ntop_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](inet_ntop_c_docs.md)

### `curlified`

```
/*
 * Original code by Paul Vixie. "curlified" by Gisle Vanem.
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)


## D

### `DAMAGES`

```
 * INTERNET SOFTWARE CONSORTIUM BE LIABLE FOR ANY SPECIAL, DIRECT,
 * INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING
 * FROM L...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `DATA`

```
 * INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING
 * FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT,
 * N...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `DEBUGASSERT`

```

  DEBUGASSERT(size >= 16);

```

[↑ Back to docs](inet_ntop_c_docs.md)

### `DIRECT`

```
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL
 * INTERNET SOFTWARE CONSORTIUM BE LIABLE FOR ANY SPECIAL, DIRECT,
 * INDIRECT...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `DISCLAIMS`

```
 * THE SOFTWARE IS PROVIDED "AS IS" AND INTERNET SOFTWARE CONSORTIUM
 * DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL
 * IMPLIED...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `default`

```
    return inet_ntop6((const unsigned char *)src, buf, size);
  default:
    errno = EAFNOSUPPORT;
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `define`

```

#define IN6ADDRSZ       16
#define INADDRSZ         4
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `defined`

```
 */
#if !defined(USE_IPV6) && !defined(AF_INET6)
#define AF_INET6 (AF_INET + 1)
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `disabled`

```
/*
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake val...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `distribute`

```
 *
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `done`

```

  /* Check for overflow, copy, and we are done.
   */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `dst`

```
 *
 * Returns `dst' (as a const)
 * Note:
```

[↑ Back to docs](inet_ntop_c_docs.md)


## E

### `EAFNOSUPPORT`

```
 * Returns NULL on error and errno set with the specific
 * error, EAFNOSUPPORT or ENOSPC.
 *
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `ENOSPC`

```
  if(len == 0 || len >= size) {
    errno = ENOSPC;
    return (NULL);
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `EVENT`

```
 * DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL
 * INTE...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `else`

```
      }
      else
        cur.len++;
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `encapsulated`

```

    /* Is this address an encapsulated IPv4?
     */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `endif`

```
#include <sys/param.h>
#endif
#ifdef HAVE_NETINET_IN_H
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `enough`

```
  /*
   * Note that int32_t and int16_t need only be "at least" large enough
   * to contain a value of the specified size. On some systems, like
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `errno`

```
  if(len == 0 || len >= size) {
    errno = ENOSPC;
    return (NULL);
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `error`

```
 * Returns pointer to presentation format address (`buf').
 * Returns NULL on error and errno set with the specific
 * error, EAFNOSUPPORT or ENOSPC.
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `everywhere`

```
 * sure we have _some_ value for AF_INET6 without polluting our fake value
 * everywhere.
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)


## F

### `FITNESS`

```
 * DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL
 * INTE...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `FOR`

```
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL
 * INTERNET SOFTWARE CONSORTIUM BE LIABLE FOR ANY SPECIAL, DIRECT,
 * INDIRECT...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `FROM`

```
 * INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING
 * FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT,
 * N...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `Find`

```
   *  Copy the input (bytewise) array into a wordwise array.
   *  Find the longest run of 0x00's in src[] for :: shorthanding.
   */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `Format`

```
/*
 * Format an IPv4 address, more or less like inet_ntop().
 *
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `fake`

```
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake value
...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `fee`

```
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
 * ...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `ffff`

```
   */
  char tmp[sizeof("ffff:ffff:ffff:ffff:ffff:ffff:255.255.255.255")];
  char *tp;
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `following`

```

    /* Are we following an initial run of 0x00s or any real hex?
     */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `for`

```
 *
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `format`

```
/*
 * Convert IPv6 binary address into presentation (printable) format.
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `function`

```
   * Crays, there is no such thing as an integer variable with 16 bits.
   * Keep this in mind if you think this function should have been coded
   * ...
```

[↑ Back to docs](inet_ntop_c_docs.md)


## G

### `Gisle`

```
/*
 * Original code by Paul Vixie. "curlified" by Gisle Vanem.
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `granted`

```
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
 * ...
```

[↑ Back to docs](inet_ntop_c_docs.md)


## H

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `HAVE_INET_NTOP`

```

#ifndef HAVE_INET_NTOP

```

[↑ Back to docs](inet_ntop_c_docs.md)

### `HAVE_NETINET_IN_H`

```
#endif
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `HAVE_SYS_PARAM_H`

```

#ifdef HAVE_SYS_PARAM_H
#include <sys/param.h>
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `have`

```
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake value
...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `hereby`

```
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
 * ...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `hex`

```

    /* Are we following an initial run of 0x00s or any real hex?
     */
```

[↑ Back to docs](inet_ntop_c_docs.md)


## I

### `IMPLIED`

```
 * DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL
 * INTE...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `IN6ADDRSZ`

```

#define IN6ADDRSZ       16
#define INADDRSZ         4
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `INADDRSZ`

```
#define IN6ADDRSZ       16
#define INADDRSZ         4
#define INT16SZ          2
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `INCLUDING`

```
 * THE SOFTWARE IS PROVIDED "AS IS" AND INTERNET SOFTWARE CONSORTIUM
 * DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL
 * IMPLIED...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `INDIRECT`

```
 * INTERNET SOFTWARE CONSORTIUM BE LIABLE FOR ANY SPECIAL, DIRECT,
 * INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING
 * FROM L...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `INT16SZ`

```
#define INADDRSZ         4
#define INT16SZ          2

```

[↑ Back to docs](inet_ntop_c_docs.md)

### `INTERNET`

```
 *
 * THE SOFTWARE IS PROVIDED "AS IS" AND INTERNET SOFTWARE CONSORTIUM
 * DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `IPv4`

```
/*
 * Format an IPv4 address, more or less like inet_ntop().
 *
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `IPv6`

```
/*
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake val...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `ISC`

```
 * THE SOFTWARE IS PROVIDED "AS IS" AND INTERNET SOFTWARE CONSORTIUM
 * DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL
 * IMPLIED...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: ISC
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `Internet`

```
/*
 * Copyright (C) 1996-2022  Internet Software Consortium.
 *
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `ifdef`

```

#ifdef HAVE_SYS_PARAM_H
#include <sys/param.h>
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `ifndef`

```

#ifndef HAVE_INET_NTOP

```

[↑ Back to docs](inet_ntop_c_docs.md)

### `in_addr`

```
 *  - uses no statics
 *  - takes a unsigned char* not an in_addr as input
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](inet_ntop_c_docs.md)

### `inet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `inet_ntop`

```

#include "inet_ntop.h"
#include "curl_printf.h"
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `inet_ntop4`

```
 */
static char *inet_ntop4(const unsigned char *src, char *dst, size_t size)
{
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `inet_ntop6`

```
 */
static char *inet_ntop6(const unsigned char *src, char *dst, size_t size)
{
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `initial`

```

    /* Are we following an initial run of 0x00s or any real hex?
     */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `input`

```
 *  - uses no statics
 *  - takes a unsigned char* not an in_addr as input
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `inside`

```
  for(i = 0; i < (IN6ADDRSZ / INT16SZ); i++) {
    /* Are we inside the best run of 0x00's? */
    if(best.base != -1 && i >= best.base && i < (best.b...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `int`

```
#include "inet_ntop.h"
#include "curl_printf.h"

```

[↑ Back to docs](inet_ntop_c_docs.md)

### `int16_t`

```
  /*
   * Note that int32_t and int16_t need only be "at least" large enough
   * to contain a value of the specified size. On some systems, like
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `int32_t`

```
  /*
   * Note that int32_t and int16_t need only be "at least" large enough
   * to contain a value of the specified size. On some systems, like
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `integer`

```
   * to contain a value of the specified size. On some systems, like
   * Crays, there is no such thing as an integer variable with 16 bits.
   * Keep...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `into`

```
/*
 * Convert IPv6 binary address into presentation (printable) format.
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)


## K

### `Keep`

```
   * Crays, there is no such thing as an integer variable with 16 bits.
   * Keep this in mind if you think this function should have been coded
   * ...
```

[↑ Back to docs](inet_ntop_c_docs.md)


## L

### `LIABLE`

```
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL
 * INTERNET SOFTWARE CONSORTIUM BE LIABLE FOR ANY SPECIAL, DIRECT,
 * INDIRECT...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `LOSS`

```
 * INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING
 * FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT,
 * N...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: ISC
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `large`

```
  /*
   * Note that int32_t and int16_t need only be "at least" large enough
   * to contain a value of the specified size. On some systems, like
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `last`

```
 * On Windows we store the error in the thread errno, not in the winsock error
 * code. This is to avoid losing the actual last winsock error. When th...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `least`

```
  /*
   * Note that int32_t and int16_t need only be "at least" large enough
   * to contain a value of the specified size. On some systems, like
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `len`

```
  char tmp[sizeof("255.255.255.255")];
  size_t len;

```

[↑ Back to docs](inet_ntop_c_docs.md)

### `less`

```
/*
 * Format an IPv4 address, more or less like inet_ntop().
 *
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `like`

```
/*
 * Format an IPv4 address, more or less like inet_ntop().
 *
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `longest`

```
   *  Copy the input (bytewise) array into a wordwise array.
   *  Find the longest run of 0x00's in src[] for :: shorthanding.
   */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `losing`

```
 * On Windows we store the error in the thread errno, not in the winsock error
 * code. This is to avoid losing the actual last winsock error. When th...
```

[↑ Back to docs](inet_ntop_c_docs.md)


## M

### `MERCHANTABILITY`

```
 * DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL
 * INTE...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `make`

```
/*
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake val...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `memset`

```
   */
  memset(words, '\0', sizeof(words));
  for(i = 0; i < IN6ADDRSZ; i++)
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `mind`

```
   * Crays, there is no such thing as an integer variable with 16 bits.
   * Keep this in mind if you think this function should have been coded
   * ...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `modify`

```
 *
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `more`

```
/*
 * Format an IPv4 address, more or less like inet_ntop().
 *
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `msnprintf`

```
  tmp[0] = '\0';
  (void)msnprintf(tmp, sizeof(tmp), "%d.%d.%d.%d",
                  ((int)((unsigned char)src[0])) & 0xff,
```

[↑ Back to docs](inet_ntop_c_docs.md)


## N

### `NEGLIGENCE`

```
 * FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT,
 * NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION
 * WIT...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `NULL`

```
    errno = ENOSPC;
    return (NULL);
  }
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `Note`

```
 * Returns `dst' (as a const)
 * Note:
 *  - uses no statics
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `need`

```
  /*
   * Note that int32_t and int16_t need only be "at least" large enough
   * to contain a value of the specified size. On some systems, like
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `netinet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `network`

```
/*
 * Convert a network format address to presentation format.
 *
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `not`

```
 * purpose with or without fee is hereby granted, provided that the above
 * copyright notice and this permission notice appear in all copies.
 *
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `notice`

```
 * purpose with or without fee is hereby granted, provided that the above
 * copyright notice and this permission notice appear in all copies.
 *
```

[↑ Back to docs](inet_ntop_c_docs.md)


## O

### `OTHER`

```
 * FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT,
 * NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION
 * WIT...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `OUT`

```
 * FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT,
 * NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION
 * WIT...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `Original`

```
/*
 * Original code by Paul Vixie. "curlified" by Gisle Vanem.
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `only`

```
  /*
   * Note that int32_t and int16_t need only be "at least" large enough
   * to contain a value of the specified size. On some systems, like
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `our`

```
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake value
...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `overflow`

```

  /* Check for overflow, copy, and we are done.
   */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `overlays`

```
   * Keep this in mind if you think this function should have been coded
   * to use pointer overlays. All the world's not a VAX.
   */
```

[↑ Back to docs](inet_ntop_c_docs.md)


## P

### `PERFORMANCE`

```
 * NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION
 * WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.
 *
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `PROFITS`

```
 * INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING
 * FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT,
 * N...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `PROVIDED`

```
 *
 * THE SOFTWARE IS PROVIDED "AS IS" AND INTERNET SOFTWARE CONSORTIUM
 * DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `Paul`

```
/*
 * Original code by Paul Vixie. "curlified" by Gisle Vanem.
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `Permission`

```
 *
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `Preprocess`

```

  /* Preprocess:
   *  Copy the input (bytewise) array into a wordwise array.
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `param`

```
#ifdef HAVE_SYS_PARAM_H
#include <sys/param.h>
#endif
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `parse`

```
/*
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake val...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `permission`

```
 * purpose with or without fee is hereby granted, provided that the above
 * copyright notice and this permission notice appear in all copies.
 *
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `pointer`

```
   * Keep this in mind if you think this function should have been coded
   * to use pointer overlays. All the world's not a VAX.
   */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `polluting`

```
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake value
...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `presentation`

```
/*
 * Convert IPv6 binary address into presentation (printable) format.
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `printable`

```
/*
 * Convert IPv6 binary address into presentation (printable) format.
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `provided`

```
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
 * ...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `purpose`

```
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
 * ...
```

[↑ Back to docs](inet_ntop_c_docs.md)


## R

### `REGARD`

```
 * THE SOFTWARE IS PROVIDED "AS IS" AND INTERNET SOFTWARE CONSORTIUM
 * DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL
 * IMPLIED...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `RESULTING`

```
 * INTERNET SOFTWARE CONSORTIUM BE LIABLE FOR ANY SPECIAL, DIRECT,
 * INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING
 * FROM L...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `Returns`

```
 *
 * Returns `dst' (as a const)
 * Note:
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `real`

```

    /* Are we following an initial run of 0x00s or any real hex?
     */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `result`

```
    best.base = -1;
  /* Format the result. */
  tp = tmp;
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `return`

```
    errno = ENOSPC;
    return (NULL);
  }
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `returns`

```
 * code. This is to avoid losing the actual last winsock error. When this
 * function returns NULL, check errno not SOCKERRNO.
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `run`

```
   *  Copy the input (bytewise) array into a wordwise array.
   *  Find the longest run of 0x00's in src[] for :: shorthanding.
   */
```

[↑ Back to docs](inet_ntop_c_docs.md)


## S

### `SHALL`

```
 * DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL
 * INTE...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `SOCKERRNO`

```
 * code. This is to avoid losing the actual last winsock error. When this
 * function returns NULL, check errno not SOCKERRNO.
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `SOFTWARE`

```
 *
 * THE SOFTWARE IS PROVIDED "AS IS" AND INTERNET SOFTWARE CONSORTIUM
 * DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: ISC
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `SPECIAL`

```
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL
 * INTERNET SOFTWARE CONSORTIUM BE LIABLE FOR ANY SPECIAL, DIRECT,
 * INDIRECT...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `Software`

```
/*
 * Copyright (C) 1996-2022  Internet Software Consortium.
 *
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](inet_ntop_c_docs.md)

### `shorthanding`

```
   *  Copy the input (bytewise) array into a wordwise array.
   *  Find the longest run of 0x00's in src[] for :: shorthanding.
   */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `should`

```
   * Crays, there is no such thing as an integer variable with 16 bits.
   * Keep this in mind if you think this function should have been coded
   * ...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `size`

```
 */
static char *inet_ntop4(const unsigned char *src, char *dst, size_t size)
{
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `size_t`

```
 */
static char *inet_ntop4(const unsigned char *src, char *dst, size_t size)
{
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `sizeof`

```
{
  char tmp[sizeof("255.255.255.255")];
  size_t len;
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `software`

```
 *
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `some`

```
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake value
...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `specific`

```
 * Returns pointer to presentation format address (`buf').
 * Returns NULL on error and errno set with the specific
 * error, EAFNOSUPPORT or ENOSPC.
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `specified`

```
   * Note that int32_t and int16_t need only be "at least" large enough
   * to contain a value of the specified size. On some systems, like
   * Cray...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `src`

```
 */
static char *inet_ntop4(const unsigned char *src, char *dst, size_t size)
{
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `static`

```
 * Note:
 *  - uses no statics
 *  - takes a unsigned char* not an in_addr as input
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `statics`

```
 * Note:
 *  - uses no statics
 *  - takes a unsigned char* not an in_addr as input
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `still`

```
/*
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake val...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `store`

```
 *
 * On Windows we store the error in the thread errno, not in the winsock error
 * code. This is to avoid losing the actual last winsock error. When...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `strcpy`

```
  }
  strcpy(dst, tmp);
  return dst;
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `strlen`

```

  len = strlen(tmp);
  if(len == 0 || len >= size) {
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `struct`

```
  char *tp;
  struct {
    int base;
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `such`

```
   * to contain a value of the specified size. On some systems, like
   * Crays, there is no such thing as an integer variable with 16 bits.
   * Keep...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `sure`

```
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake value
...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `switch`

```
{
  switch(af) {
  case AF_INET:
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `sys`

```
#ifdef HAVE_SYS_PARAM_H
#include <sys/param.h>
#endif
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `systems`

```
   * Note that int32_t and int16_t need only be "at least" large enough
   * to contain a value of the specified size. On some systems, like
   * Cray...
```

[↑ Back to docs](inet_ntop_c_docs.md)


## T

### `THE`

```
 *
 * THE SOFTWARE IS PROVIDED "AS IS" AND INTERNET SOFTWARE CONSORTIUM
 * DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `THIS`

```
 * THE SOFTWARE IS PROVIDED "AS IS" AND INTERNET SOFTWARE CONSORTIUM
 * DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL
 * IMPLIED...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `TORTIOUS`

```
 * FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT,
 * NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION
 * WIT...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `This`

```
 * On Windows we store the error in the thread errno, not in the winsock error
 * code. This is to avoid losing the actual last winsock error. When th...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `takes`

```
 *  - uses no statics
 *  - takes a unsigned char* not an in_addr as input
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `that`

```
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
 * ...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `the`

```
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
 * ...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `there`

```
   * to contain a value of the specified size. On some systems, like
   * Crays, there is no such thing as an integer variable with 16 bits.
   * Keep...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `thing`

```
   * to contain a value of the specified size. On some systems, like
   * Crays, there is no such thing as an integer variable with 16 bits.
   * Keep...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `think`

```
   * Crays, there is no such thing as an integer variable with 16 bits.
   * Keep this in mind if you think this function should have been coded
   * ...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `this`

```
 *
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `thread`

```
 *
 * On Windows we store the error in the thread errno, not in the winsock error
 * code. This is to avoid losing the actual last winsock error. When...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `tmp`

```
{
  char tmp[sizeof("255.255.255.255")];
  size_t len;
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `trailing`

```

  /* Was it a trailing run of 0x00's?
   */
```

[↑ Back to docs](inet_ntop_c_docs.md)


## U

### `USE`

```
 * INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING
 * FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT,
 * N...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `USE_IPV6`

```
/*
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake val...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `unsigned`

```
 *  - uses no statics
 *  - takes a unsigned char* not an in_addr as input
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `use`

```
 *
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `uses`

```
 * Note:
 *  - uses no statics
 *  - takes a unsigned char* not an in_addr as input
```

[↑ Back to docs](inet_ntop_c_docs.md)


## V

### `VAX`

```
   * Keep this in mind if you think this function should have been coded
   * to use pointer overlays. All the world's not a VAX.
   */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `Vanem`

```
/*
 * Original code by Paul Vixie. "curlified" by Gisle Vanem.
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `Vixie`

```
/*
 * Original code by Paul Vixie. "curlified" by Gisle Vanem.
 */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `value`

```
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake value
...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `variable`

```
   * to contain a value of the specified size. On some systems, like
   * Crays, there is no such thing as an integer variable with 16 bits.
   * Keep...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `void`

```
  tmp[0] = '\0';
  (void)msnprintf(tmp, sizeof(tmp), "%d.%d.%d.%d",
                  ((int)((unsigned char)src[0])) & 0xff,
```

[↑ Back to docs](inet_ntop_c_docs.md)


## W

### `WARRANTIES`

```
 * THE SOFTWARE IS PROVIDED "AS IS" AND INTERNET SOFTWARE CONSORTIUM
 * DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL
 * IMPLIED...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `WHATSOEVER`

```
 * INTERNET SOFTWARE CONSORTIUM BE LIABLE FOR ANY SPECIAL, DIRECT,
 * INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING
 * FROM L...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `WHETHER`

```
 * INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING
 * FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT,
 * N...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `WITH`

```
 * THE SOFTWARE IS PROVIDED "AS IS" AND INTERNET SOFTWARE CONSORTIUM
 * DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL
 * IMPLIED...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `Was`

```

  /* Was it a trailing run of 0x00's?
   */
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `When`

```
 * On Windows we store the error in the thread errno, not in the winsock error
 * code. This is to avoid losing the actual last winsock error. When th...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `Windows`

```
 *
 * On Windows we store the error in the thread errno, not in the winsock error
 * code. This is to avoid losing the actual last winsock error. When...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `want`

```
/*
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake val...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `winsock`

```
 *
 * On Windows we store the error in the thread errno, not in the winsock error
 * code. This is to avoid losing the actual last winsock error. When...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `with`

```
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
 * ...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `without`

```
 * Permission to use, copy, modify, and distribute this software for any
 * purpose with or without fee is hereby granted, provided that the above
 * ...
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `words`

```
  } best, cur;
  unsigned int words[IN6ADDRSZ / INT16SZ];
  int i;
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `wordwise`

```
  /* Preprocess:
   *  Copy the input (bytewise) array into a wordwise array.
   *  Find the longest run of 0x00's in src[] for :: shorthanding.
```

[↑ Back to docs](inet_ntop_c_docs.md)

### `world`

```
   * Keep this in mind if you think this function should have been coded
   * to use pointer overlays. All the world's not a VAX.
   */
```

[↑ Back to docs](inet_ntop_c_docs.md)


## Y

### `you`

```
   * Crays, there is no such thing as an integer variable with 16 bits.
   * Keep this in mind if you think this function should have been coded
   * ...
```

[↑ Back to docs](inet_ntop_c_docs.md)


## _

### `_some_`

```
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake value
...
```

[↑ Back to docs](inet_ntop_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
