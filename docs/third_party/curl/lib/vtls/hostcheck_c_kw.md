# Keywords Index: hostcheck.c

**Source:** `third_party/curl/lib/vtls/hostcheck.c`
**Total Keywords:** 189

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostcheck_c_docs.md)

### `addition`

```
 *
 * In addition: ignore trailing dots in the hostnames and wildcards, so that
 * the names are used normalized. This is what the browsers do.
```

[↑ Back to docs](hostcheck_c_docs.md)

### `address`

```
 * Do not allow wildcard matching on IP numbers. There are apparently
 * certificates being used with an IP address in the CN field, thus making no
 *...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `against`

```
/*
 * Match a hostname against a wildcard pattern.
 * E.g.
```

[↑ Back to docs](hostcheck_c_docs.md)

### `allow`

```
 *
 * Do not allow wildcard matching on IP numbers. There are apparently
 * certificates being used with an IP address in the CN field, thus making no
```

[↑ Back to docs](hostcheck_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostcheck_c_docs.md)

### `apparent`

```
 *
 * Do not allow wildcard matching on IP numbers. There are apparently
 * certificates being used with an IP address in the CN field, thus making no
```

[↑ Back to docs](hostcheck_c_docs.md)

### `apparently`

```
 *
 * Do not allow wildcard matching on IP numbers. There are apparently
 * certificates being used with an IP address in the CN field, thus making no
```

[↑ Back to docs](hostcheck_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostcheck_c_docs.md)

### `assume`

```
/* check the two input strings with given length, but do not
   assume they end in nul-bytes */
static bool pmatch(const char *hostname, size_t hostle...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `avoid`

```

  /* We require at least 2 dots in the pattern to avoid too wide wildcard
     match. */
```

[↑ Back to docs](hostcheck_c_docs.md)


## B

### `backends`

```
  || defined(USE_SCHANNEL)
/* these backends use functions from this file */

```

[↑ Back to docs](hostcheck_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostcheck_c_docs.md)

### `being`

```
 * Do not allow wildcard matching on IP numbers. There are apparently
 * certificates being used with an IP address in the CN field, thus making no
 *...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `between`

```
 * certificates being used with an IP address in the CN field, thus making no
 * apparent distinction between a name and an IP. We need to detect the ...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `bool`

```
   assume they end in nul-bytes */
static bool pmatch(const char *hostname, size_t hostlen,
                   const char *pattern, size_t patternlen)
```

[↑ Back to docs](hostcheck_c_docs.md)

### `browsers`

```
 * In addition: ignore trailing dots in the hostnames and wildcards, so that
 * the names are used normalized. This is what the browsers do.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `bytes`

```
/* check the two input strings with given length, but do not
   assume they end in nul-bytes */
static bool pmatch(const char *hostname, size_t hostle...
```

[↑ Back to docs](hostcheck_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostcheck_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `Curl_cert_hostcheck`

```
/*
 * Curl_cert_hostcheck() returns TRUE if a match and FALSE if not.
 */
```

[↑ Back to docs](hostcheck_c_docs.md)

### `Curl_host_is_ipnum`

```
  /* detect IP address as hostname and fail the match if so */
  else if(Curl_host_is_ipnum(hostname))
    return FALSE;
```

[↑ Back to docs](hostcheck_c_docs.md)

### `certificates`

```
 * Do not allow wildcard matching on IP numbers. There are apparently
 * certificates being used with an IP address in the CN field, thus making no
 *...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `char`

```
   assume they end in nul-bytes */
static bool pmatch(const char *hostname, size_t hostlen,
                   const char *pattern, size_t patternlen)
```

[↑ Back to docs](hostcheck_c_docs.md)

### `check`

```

#include "hostcheck.h"
#include "strcase.h"
```

[↑ Back to docs](hostcheck_c_docs.md)

### `com`

```
    return FALSE;
  return strncasecompare(hostname, pattern, hostlen);
}
```

[↑ Back to docs](hostcheck_c_docs.md)

### `const`

```
   assume they end in nul-bytes */
static bool pmatch(const char *hostname, size_t hostlen,
                   const char *pattern, size_t patternlen)
```

[↑ Back to docs](hostcheck_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `curl_memory`

```

#include "curl_memory.h"
/* The last #include file should be: */
```

[↑ Back to docs](hostcheck_c_docs.md)

### `curl_memrchr`

```
#endif
#include "curl_memrchr.h"

```

[↑ Back to docs](hostcheck_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](hostcheck_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(pattern);
  DEBUGASSERT(patternlen);
```

[↑ Back to docs](hostcheck_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `datatracker`

```
 * We use the matching rule described in RFC6125, section 6.4.3.
 * https://datatracker.ietf.org/doc/html/rfc6125#section-6.4.3
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `defined`

```

#if defined(USE_OPENSSL)                        \
  || defined(USE_SCHANNEL)
```

[↑ Back to docs](hostcheck_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostcheck_c_docs.md)

### `detect`

```
 * certificates being used with an IP address in the CN field, thus making no
 * apparent distinction between a name and an IP. We need to detect the ...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `distinction`

```
 * certificates being used with an IP address in the CN field, thus making no
 * apparent distinction between a name and an IP. We need to detect the ...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostcheck_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostcheck_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `doc`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `dots`

```
 *
 * In addition: ignore trailing dots in the hostnames and wildcards, so that
 * the names are used normalized. This is what the browsers do.
```

[↑ Back to docs](hostcheck_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `else`

```
  /* detect IP address as hostname and fail the match if so */
  else if(Curl_host_is_ipnum(hostname))
    return FALSE;
```

[↑ Back to docs](hostcheck_c_docs.md)

### `end`

```
  || defined(USE_SCHANNEL)
/* these backends use functions from this file */

```

[↑ Back to docs](hostcheck_c_docs.md)

### `endif`

```
#include <netinet/in.h>
#endif
#ifdef HAVE_NETINET_IN6_H
```

[↑ Back to docs](hostcheck_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)


## F

### `FALSE`

```
  if(hostlen != patternlen)
    return FALSE;
  return strncasecompare(hostname, pattern, hostlen);
```

[↑ Back to docs](hostcheck_c_docs.md)

### `fail`

```

  /* detect IP address as hostname and fail the match if so */
  else if(Curl_host_is_ipnum(hostname))
```

[↑ Back to docs](hostcheck_c_docs.md)

### `field`

```
 * Do not allow wildcard matching on IP numbers. There are apparently
 * certificates being used with an IP address in the CN field, thus making no
 *...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostcheck_c_docs.md)

### `foo`

```
 * E.g.
 *  "foo.host.com" matches "*.host.com".
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `for`

```
 *
 * Only match on "*" being used for the leftmost label, not "a*", "a*b" nor
 * "*b".
```

[↑ Back to docs](hostcheck_c_docs.md)

### `from`

```
  || defined(USE_SCHANNEL)
/* these backends use functions from this file */

```

[↑ Back to docs](hostcheck_c_docs.md)

### `functions`

```
  || defined(USE_SCHANNEL)
/* these backends use functions from this file */

```

[↑ Back to docs](hostcheck_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)


## G

### `given`

```

/* check the two input strings with given length, but do not
   assume they end in nul-bytes */
```

[↑ Back to docs](hostcheck_c_docs.md)


## H

### `HAVE_NETINET_IN6_H`

```
#endif
#ifdef HAVE_NETINET_IN6_H
#include <netinet/in6.h>
```

[↑ Back to docs](hostcheck_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](hostcheck_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `host`

```

#include "hostcheck.h"
#include "strcase.h"
```

[↑ Back to docs](hostcheck_c_docs.md)

### `hostcheck`

```

#include "hostcheck.h"
#include "strcase.h"
```

[↑ Back to docs](hostcheck_c_docs.md)

### `hostip`

```
#include "strcase.h"
#include "hostip.h"

```

[↑ Back to docs](hostcheck_c_docs.md)

### `hostlen`

```
   assume they end in nul-bytes */
static bool pmatch(const char *hostname, size_t hostlen,
                   const char *pattern, size_t patternlen)
```

[↑ Back to docs](hostcheck_c_docs.md)

### `hostmatch`

```

static bool hostmatch(const char *hostname,
                      size_t hostlen,
```

[↑ Back to docs](hostcheck_c_docs.md)

### `hostname`

```
   assume they end in nul-bytes */
static bool pmatch(const char *hostname, size_t hostlen,
                   const char *pattern, size_t patternlen)
```

[↑ Back to docs](hostcheck_c_docs.md)

### `hostname_label_end`

```
  else {
    const char *hostname_label_end = memchr(hostname, '.', hostlen);
    if(hostname_label_end) {
```

[↑ Back to docs](hostcheck_c_docs.md)

### `hostnames`

```
 *
 * In addition: ignore trailing dots in the hostnames and wildcards, so that
 * the names are used normalized. This is what the browsers do.
```

[↑ Back to docs](hostcheck_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `ietf`

```
 * We use the matching rule described in RFC6125, section 6.4.3.
 * https://datatracker.ietf.org/doc/html/rfc6125#section-6.4.3
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `ifdef`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](hostcheck_c_docs.md)

### `ignore`

```
 *
 * In addition: ignore trailing dots in the hostnames and wildcards, so that
 * the names are used normalized. This is what the browsers do.
```

[↑ Back to docs](hostcheck_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `in6`

```
#ifdef HAVE_NETINET_IN6_H
#include <netinet/in6.h>
#endif
```

[↑ Back to docs](hostcheck_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](hostcheck_c_docs.md)

### `input`

```

/* check the two input strings with given length, but do not
   assume they end in nul-bytes */
```

[↑ Back to docs](hostcheck_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `label`

```
 *
 * Only match on "*" being used for the leftmost label, not "a*", "a*b" nor
 * "*b".
```

[↑ Back to docs](hostcheck_c_docs.md)

### `last`

```
#include "curl_memory.h"
/* The last #include file should be: */
#include "memdebug.h"
```

[↑ Back to docs](hostcheck_c_docs.md)

### `least`

```

  /* We require at least 2 dots in the pattern to avoid too wide wildcard
     match. */
```

[↑ Back to docs](hostcheck_c_docs.md)

### `leftmost`

```
 *
 * Only match on "*" being used for the leftmost label, not "a*", "a*b" nor
 * "*b".
```

[↑ Back to docs](hostcheck_c_docs.md)

### `length`

```

/* check the two input strings with given length, but do not
   assume they end in nul-bytes */
```

[↑ Back to docs](hostcheck_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostcheck_c_docs.md)


## M

### `Match`

```
/*
 * Match a hostname against a wildcard pattern.
 * E.g.
```

[↑ Back to docs](hostcheck_c_docs.md)

### `making`

```
 * Do not allow wildcard matching on IP numbers. There are apparently
 * certificates being used with an IP address in the CN field, thus making no
 *...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `match`

```
   assume they end in nul-bytes */
static bool pmatch(const char *hostname, size_t hostlen,
                   const char *pattern, size_t patternlen)
```

[↑ Back to docs](hostcheck_c_docs.md)

### `matches`

```
 * E.g.
 *  "foo.host.com" matches "*.host.com".
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `matching`

```
 *
 * We use the matching rule described in RFC6125, section 6.4.3.
 * https://datatracker.ietf.org/doc/html/rfc6125#section-6.4.3
```

[↑ Back to docs](hostcheck_c_docs.md)

### `matchlen`

```
 */
bool Curl_cert_hostcheck(const char *match, size_t matchlen,
                         const char *hostname, size_t hostlen)
```

[↑ Back to docs](hostcheck_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostcheck_c_docs.md)

### `memchr`

```
     match. */
  pattern_label_end = memchr(pattern, '.', patternlen);
  if(!pattern_label_end ||
```

[↑ Back to docs](hostcheck_c_docs.md)

### `memdebug`

```
/* The last #include file should be: */
#include "memdebug.h"

```

[↑ Back to docs](hostcheck_c_docs.md)

### `memrchr`

```
#endif
#include "curl_memrchr.h"

```

[↑ Back to docs](hostcheck_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostcheck_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostcheck_c_docs.md)


## N

### `name`

```
   assume they end in nul-bytes */
static bool pmatch(const char *hostname, size_t hostlen,
                   const char *pattern, size_t patternlen)
```

[↑ Back to docs](hostcheck_c_docs.md)

### `names`

```
 *
 * In addition: ignore trailing dots in the hostnames and wildcards, so that
 * the names are used normalized. This is what the browsers do.
```

[↑ Back to docs](hostcheck_c_docs.md)

### `need`

```
 * certificates being used with an IP address in the CN field, thus making no
 * apparent distinction between a name and an IP. We need to detect the ...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `netinet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](hostcheck_c_docs.md)

### `nor`

```
 *
 * In addition: ignore trailing dots in the hostnames and wildcards, so that
 * the names are used normalized. This is what the browsers do.
```

[↑ Back to docs](hostcheck_c_docs.md)

### `normalize`

```
 * In addition: ignore trailing dots in the hostnames and wildcards, so that
 * the names are used normalized. This is what the browsers do.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `normalized`

```
 * In addition: ignore trailing dots in the hostnames and wildcards, so that
 * the names are used normalized. This is what the browsers do.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `not`

```

/* check the two input strings with given length, but do not
   assume they end in nul-bytes */
```

[↑ Back to docs](hostcheck_c_docs.md)

### `nul`

```
/* check the two input strings with given length, but do not
   assume they end in nul-bytes */
static bool pmatch(const char *hostname, size_t hostle...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `numbers`

```
 *
 * Do not allow wildcard matching on IP numbers. There are apparently
 * certificates being used with an IP address in the CN field, thus making no
```

[↑ Back to docs](hostcheck_c_docs.md)


## O

### `OPENSSL`

```

#if defined(USE_OPENSSL)                        \
  || defined(USE_SCHANNEL)
```

[↑ Back to docs](hostcheck_c_docs.md)

### `Only`

```
 *
 * Only match on "*" being used for the leftmost label, not "a*", "a*b" nor
 * "*b".
```

[↑ Back to docs](hostcheck_c_docs.md)

### `off`

```

  /* normalize pattern and hostname by stripping off trailing dots */
  if(hostname[hostlen-1]=='.')
```

[↑ Back to docs](hostcheck_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostcheck_c_docs.md)

### `org`

```
 * We use the matching rule described in RFC6125, section 6.4.3.
 * https://datatracker.ietf.org/doc/html/rfc6125#section-6.4.3
 *
```

[↑ Back to docs](hostcheck_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `pattern`

```
static bool pmatch(const char *hostname, size_t hostlen,
                   const char *pattern, size_t patternlen)
{
```

[↑ Back to docs](hostcheck_c_docs.md)

### `pattern_label_end`

```
{
  const char *pattern_label_end;

```

[↑ Back to docs](hostcheck_c_docs.md)

### `patternlen`

```
static bool pmatch(const char *hostname, size_t hostlen,
                   const char *pattern, size_t patternlen)
{
```

[↑ Back to docs](hostcheck_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `pmatch`

```
   assume they end in nul-bytes */
static bool pmatch(const char *hostname, size_t hostlen,
                   const char *pattern, size_t patternlen)
```

[↑ Back to docs](hostcheck_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostcheck_c_docs.md)


## R

### `RFC6125`

```
 *
 * We use the matching rule described in RFC6125, section 6.4.3.
 * https://datatracker.ietf.org/doc/html/rfc6125#section-6.4.3
```

[↑ Back to docs](hostcheck_c_docs.md)

### `Return`

```
 *
 * Return TRUE on a match. FALSE if not.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `require`

```

  /* We require at least 2 dots in the pattern to avoid too wide wildcard
     match. */
```

[↑ Back to docs](hostcheck_c_docs.md)

### `return`

```
  if(hostlen != patternlen)
    return FALSE;
  return strncasecompare(hostname, pattern, hostlen);
```

[↑ Back to docs](hostcheck_c_docs.md)

### `returns`

```
/*
 * Curl_cert_hostcheck() returns TRUE if a match and FALSE if not.
 */
```

[↑ Back to docs](hostcheck_c_docs.md)

### `rfc6125`

```
 * We use the matching rule described in RFC6125, section 6.4.3.
 * https://datatracker.ietf.org/doc/html/rfc6125#section-6.4.3
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `rule`

```
 *
 * We use the matching rule described in RFC6125, section 6.4.3.
 * https://datatracker.ietf.org/doc/html/rfc6125#section-6.4.3
```

[↑ Back to docs](hostcheck_c_docs.md)


## S

### `SCHANNEL`

```
#if defined(USE_OPENSSL)                        \
  || defined(USE_SCHANNEL)
/* these backends use functions from this file */
```

[↑ Back to docs](hostcheck_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `section`

```
 *
 * We use the matching rule described in RFC6125, section 6.4.3.
 * https://datatracker.ietf.org/doc/html/rfc6125#section-6.4.3
```

[↑ Back to docs](hostcheck_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostcheck_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `size_t`

```
   assume they end in nul-bytes */
static bool pmatch(const char *hostname, size_t hostlen,
                   const char *pattern, size_t patternlen)
```

[↑ Back to docs](hostcheck_c_docs.md)

### `skiphost`

```
    if(hostname_label_end) {
      size_t skiphost = hostname_label_end - hostname;
      size_t skiplen = pattern_label_end - pattern;
```

[↑ Back to docs](hostcheck_c_docs.md)

### `skiplen`

```
      size_t skiphost = hostname_label_end - hostname;
      size_t skiplen = pattern_label_end - pattern;
      return pmatch(hostname_label_end, hos...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostcheck_c_docs.md)

### `static`

```
   assume they end in nul-bytes */
static bool pmatch(const char *hostname, size_t hostlen,
                   const char *pattern, size_t patternlen)
```

[↑ Back to docs](hostcheck_c_docs.md)

### `strcase`

```
#include "hostcheck.h"
#include "strcase.h"
#include "hostip.h"
```

[↑ Back to docs](hostcheck_c_docs.md)

### `strings`

```

/* check the two input strings with given length, but do not
   assume they end in nul-bytes */
```

[↑ Back to docs](hostcheck_c_docs.md)

### `stripping`

```

  /* normalize pattern and hostname by stripping off trailing dots */
  if(hostname[hostlen-1]=='.')
```

[↑ Back to docs](hostcheck_c_docs.md)

### `strncasecompare`

```
    return FALSE;
  return strncasecompare(hostname, pattern, hostlen);
}
```

[↑ Back to docs](hostcheck_c_docs.md)

### `strncmp`

```

  if(strncmp(pattern, "*.", 2))
    return pmatch(hostname, hostlen, pattern, patternlen);
```

[↑ Back to docs](hostcheck_c_docs.md)

### `such`

```
 * apparent distinction between a name and an IP. We need to detect the use of
 * an IP address and not wildcard match on such names.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)


## T

### `TRUE`

```
 *
 * Return TRUE on a match. FALSE if not.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `There`

```
 *
 * Do not allow wildcard matching on IP numbers. There are apparently
 * certificates being used with an IP address in the CN field, thus making no
```

[↑ Back to docs](hostcheck_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostcheck_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `that`

```
 *
 * In addition: ignore trailing dots in the hostnames and wildcards, so that
 * the names are used normalized. This is what the browsers do.
```

[↑ Back to docs](hostcheck_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostcheck_c_docs.md)

### `these`

```
  || defined(USE_SCHANNEL)
/* these backends use functions from this file */

```

[↑ Back to docs](hostcheck_c_docs.md)

### `they`

```
/* check the two input strings with given length, but do not
   assume they end in nul-bytes */
static bool pmatch(const char *hostname, size_t hostle...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `thus`

```
 * Do not allow wildcard matching on IP numbers. There are apparently
 * certificates being used with an IP address in the CN field, thus making no
 *...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `too`

```

  /* We require at least 2 dots in the pattern to avoid too wide wildcard
     match. */
```

[↑ Back to docs](hostcheck_c_docs.md)

### `trailing`

```
 *
 * In addition: ignore trailing dots in the hostnames and wildcards, so that
 * the names are used normalized. This is what the browsers do.
```

[↑ Back to docs](hostcheck_c_docs.md)

### `two`

```

/* check the two input strings with given length, but do not
   assume they end in nul-bytes */
```

[↑ Back to docs](hostcheck_c_docs.md)


## U

### `USE_OPENSSL`

```

#if defined(USE_OPENSSL)                        \
  || defined(USE_SCHANNEL)
```

[↑ Back to docs](hostcheck_c_docs.md)

### `USE_SCHANNEL`

```
#if defined(USE_OPENSSL)                        \
  || defined(USE_SCHANNEL)
/* these backends use functions from this file */
```

[↑ Back to docs](hostcheck_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `unittest`

```
 *
 * @unittest: 1397
 */
```

[↑ Back to docs](hostcheck_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostcheck_c_docs.md)

### `used`

```
 * In addition: ignore trailing dots in the hostnames and wildcards, so that
 * the names are used normalized. This is what the browsers do.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostcheck_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostcheck_c_docs.md)

### `what`

```
 * In addition: ignore trailing dots in the hostnames and wildcards, so that
 * the names are used normalized. This is what the browsers do.
 *
```

[↑ Back to docs](hostcheck_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostcheck_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostcheck_c_docs.md)

### `wide`

```

  /* We require at least 2 dots in the pattern to avoid too wide wildcard
     match. */
```

[↑ Back to docs](hostcheck_c_docs.md)

### `wildcard`

```
/*
 * Match a hostname against a wildcard pattern.
 * E.g.
```

[↑ Back to docs](hostcheck_c_docs.md)

### `wildcards`

```
 *
 * In addition: ignore trailing dots in the hostnames and wildcards, so that
 * the names are used normalized. This is what the browsers do.
```

[↑ Back to docs](hostcheck_c_docs.md)

### `with`

```

/* check the two input strings with given length, but do not
   assume they end in nul-bytes */
```

[↑ Back to docs](hostcheck_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostcheck_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostcheck_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
