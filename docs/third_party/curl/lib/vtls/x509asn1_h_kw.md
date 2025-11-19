# Keywords Index: x509asn1.h

**Source:** `third_party/curl/lib/vtls/x509asn1.h`
**Total Keywords:** 122

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](x509asn1_h_docs.md)

### `ASN`

```
#ifndef HEADER_CURL_X509ASN1_H
#define HEADER_CURL_X509ASN1_H
```

[↑ Back to docs](x509asn1_h_docs.md)

### `after`

```
  const char *beg;            /* Pointer to element data. */
  const char *end;            /* Pointer to 1st byte after element. */
  unsigned char cl...
```

[↑ Back to docs](x509asn1_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](x509asn1_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](x509asn1_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](x509asn1_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](x509asn1_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](x509asn1_h_docs.md)

### `beg`

```
  const char *header;         /* Pointer to header byte. */
  const char *beg;            /* Pointer to element data. */
  const char *end;           ...
```

[↑ Back to docs](x509asn1_h_docs.md)

### `bool`

```
  unsigned char tag;          /* ASN.1 element tag. */
  bool          constructed;  /* Element is constructed. */
};
```

[↑ Back to docs](x509asn1_h_docs.md)

### `byte`

```
struct Curl_asn1Element {
  const char *header;         /* Pointer to header byte. */
  const char *beg;            /* Pointer to element data. */
```

[↑ Back to docs](x509asn1_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](x509asn1_h_docs.md)

### `CURLcode`

```
                   const char *beg, const char *end);
CURLcode Curl_extract_certinfo(struct Curl_easy *data, int certnum,
                            ...
```

[↑ Back to docs](x509asn1_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](x509asn1_h_docs.md)

### `Curl_X509certificate`

```
/* X509 certificate: RFC 5280. */
struct Curl_X509certificate {
  struct Curl_asn1Element certificate;
```

[↑ Back to docs](x509asn1_h_docs.md)

### `Curl_asn1Element`

```
/* ASN.1 parsed element. */
struct Curl_asn1Element {
  const char *header;         /* Pointer to header byte. */
```

[↑ Back to docs](x509asn1_h_docs.md)

### `Curl_cfilter`

```
                               const char *beg, const char *end);
CURLcode Curl_verifyhost(struct Curl_cfilter *cf, struct Curl_easy *data,
          ...
```

[↑ Back to docs](x509asn1_h_docs.md)

### `Curl_easy`

```
                   const char *beg, const char *end);
CURLcode Curl_extract_certinfo(struct Curl_easy *data, int certnum,
                            ...
```

[↑ Back to docs](x509asn1_h_docs.md)

### `Curl_extract_certinfo`

```
                   const char *beg, const char *end);
CURLcode Curl_extract_certinfo(struct Curl_easy *data, int certnum,
                            ...
```

[↑ Back to docs](x509asn1_h_docs.md)

### `Curl_parseX509`

```

int Curl_parseX509(struct Curl_X509certificate *cert,
                   const char *beg, const char *end);
```

[↑ Back to docs](x509asn1_h_docs.md)

### `Curl_verifyhost`

```
                               const char *beg, const char *end);
CURLcode Curl_verifyhost(struct Curl_cfilter *cf, struct Curl_easy *data,
          ...
```

[↑ Back to docs](x509asn1_h_docs.md)

### `Curl_x509_GTime2str`

```
/* used by unit1656.c */
CURLcode Curl_x509_GTime2str(struct dynbuf *store,
                             const char *beg, const char *end);
```

[↑ Back to docs](x509asn1_h_docs.md)

### `cert`

```

/* X509 certificate: RFC 5280. */
struct Curl_X509certificate {
```

[↑ Back to docs](x509asn1_h_docs.md)

### `certificate`

```

/* X509 certificate: RFC 5280. */
struct Curl_X509certificate {
```

[↑ Back to docs](x509asn1_h_docs.md)

### `certnum`

```
                   const char *beg, const char *end);
CURLcode Curl_extract_certinfo(struct Curl_easy *data, int certnum,
                            ...
```

[↑ Back to docs](x509asn1_h_docs.md)

### `cfilters`

```

#include "cfilters.h"
#include "urldata.h"
```

[↑ Back to docs](x509asn1_h_docs.md)

### `char`

```
struct Curl_asn1Element {
  const char *header;         /* Pointer to header byte. */
  const char *beg;            /* Pointer to element data. */
```

[↑ Back to docs](x509asn1_h_docs.md)

### `class`

```
  const char *end;            /* Pointer to 1st byte after element. */
  unsigned char class;        /* ASN.1 element class. */
  unsigned char tag;  ...
```

[↑ Back to docs](x509asn1_h_docs.md)

### `const`

```
struct Curl_asn1Element {
  const char *header;         /* Pointer to header byte. */
  const char *beg;            /* Pointer to element data. */
```

[↑ Back to docs](x509asn1_h_docs.md)

### `constructed`

```
  unsigned char tag;          /* ASN.1 element tag. */
  bool          constructed;  /* Element is constructed. */
};
```

[↑ Back to docs](x509asn1_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](x509asn1_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](x509asn1_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](x509asn1_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](x509asn1_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](x509asn1_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](x509asn1_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](x509asn1_h_docs.md)

### `data`

```
#include "cfilters.h"
#include "urldata.h"

```

[↑ Back to docs](x509asn1_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_X509ASN1_H
#define HEADER_CURL_X509ASN1_H

```

[↑ Back to docs](x509asn1_h_docs.md)

### `defined`

```

#if defined(USE_GNUTLS) || defined(USE_WOLFSSL) || \
  defined(USE_SCHANNEL) || defined(USE_SECTRANSP) || \
```

[↑ Back to docs](x509asn1_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](x509asn1_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](x509asn1_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](x509asn1_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](x509asn1_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](x509asn1_h_docs.md)

### `dynbuf`

```
/* used by unit1656.c */
CURLcode Curl_x509_GTime2str(struct dynbuf *store,
                             const char *beg, const char *end);
```

[↑ Back to docs](x509asn1_h_docs.md)


## E

### `Element`

```
/* ASN.1 parsed element. */
struct Curl_asn1Element {
  const char *header;         /* Pointer to header byte. */
```

[↑ Back to docs](x509asn1_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](x509asn1_h_docs.md)

### `element`

```

/* ASN.1 parsed element. */
struct Curl_asn1Element {
```

[↑ Back to docs](x509asn1_h_docs.md)

### `end`

```
  const char *beg;            /* Pointer to element data. */
  const char *end;            /* Pointer to 1st byte after element. */
  unsigned char cl...
```

[↑ Back to docs](x509asn1_h_docs.md)

### `endif`

```
                             const char *beg, const char *end);
#endif
#endif
```

[↑ Back to docs](x509asn1_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](x509asn1_h_docs.md)

### `extensions`

```
  struct Curl_asn1Element subjectUniqueID;
  struct Curl_asn1Element extensions;
};
```

[↑ Back to docs](x509asn1_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](x509asn1_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](x509asn1_h_docs.md)


## H

### `HEADER_CURL_X509ASN1_H`

```
#ifndef HEADER_CURL_X509ASN1_H
#define HEADER_CURL_X509ASN1_H
```

[↑ Back to docs](x509asn1_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](x509asn1_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](x509asn1_h_docs.md)

### `header`

```
struct Curl_asn1Element {
  const char *header;         /* Pointer to header byte. */
  const char *beg;            /* Pointer to element data. */
```

[↑ Back to docs](x509asn1_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](x509asn1_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](x509asn1_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](x509asn1_h_docs.md)

### `ifdef`

```

#ifdef UNITTESTS
#if defined(USE_GNUTLS) || defined(USE_SCHANNEL) || defined(USE_SECTRANSP) || \
```

[↑ Back to docs](x509asn1_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_X509ASN1_H
#define HEADER_CURL_X509ASN1_H
```

[↑ Back to docs](x509asn1_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](x509asn1_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](x509asn1_h_docs.md)

### `int`

```
struct Curl_asn1Element {
  const char *header;         /* Pointer to header byte. */
  const char *beg;            /* Pointer to element data. */
```

[↑ Back to docs](x509asn1_h_docs.md)

### `issuer`

```
  struct Curl_asn1Element signature;
  struct Curl_asn1Element issuer;
  struct Curl_asn1Element notBefore;
```

[↑ Back to docs](x509asn1_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](x509asn1_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](x509asn1_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](x509asn1_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](x509asn1_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](x509asn1_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](x509asn1_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](x509asn1_h_docs.md)


## P

### `Pointer`

```
struct Curl_asn1Element {
  const char *header;         /* Pointer to header byte. */
  const char *beg;            /* Pointer to element data. */
```

[↑ Back to docs](x509asn1_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](x509asn1_h_docs.md)

### `Prototypes`

```
/*
 * Prototypes.
 */
```

[↑ Back to docs](x509asn1_h_docs.md)

### `parsed`

```

/* ASN.1 parsed element. */
struct Curl_asn1Element {
```

[↑ Back to docs](x509asn1_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](x509asn1_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](x509asn1_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](x509asn1_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](x509asn1_h_docs.md)


## R

### `RFC`

```

/* X509 certificate: RFC 5280. */
struct Curl_X509certificate {
```

[↑ Back to docs](x509asn1_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](x509asn1_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](x509asn1_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](x509asn1_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](x509asn1_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](x509asn1_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](x509asn1_h_docs.md)

### `signature`

```
  struct Curl_asn1Element serialNumber;
  struct Curl_asn1Element signatureAlgorithm;
  struct Curl_asn1Element signature;
```

[↑ Back to docs](x509asn1_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](x509asn1_h_docs.md)

### `store`

```
/* used by unit1656.c */
CURLcode Curl_x509_GTime2str(struct dynbuf *store,
                             const char *beg, const char *end);
```

[↑ Back to docs](x509asn1_h_docs.md)

### `struct`

```
/* ASN.1 parsed element. */
struct Curl_asn1Element {
  const char *header;         /* Pointer to header byte. */
```

[↑ Back to docs](x509asn1_h_docs.md)

### `subject`

```
  struct Curl_asn1Element notAfter;
  struct Curl_asn1Element subject;
  struct Curl_asn1Element subjectPublicKeyInfo;
```

[↑ Back to docs](x509asn1_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](x509asn1_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](x509asn1_h_docs.md)

### `Types`

```
/*
 * Types.
 */
```

[↑ Back to docs](x509asn1_h_docs.md)

### `tag`

```
  unsigned char class;        /* ASN.1 element class. */
  unsigned char tag;          /* ASN.1 element tag. */
  bool          constructed;  /* Eleme...
```

[↑ Back to docs](x509asn1_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](x509asn1_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](x509asn1_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](x509asn1_h_docs.md)


## U

### `UNITTESTS`

```

#ifdef UNITTESTS
#if defined(USE_GNUTLS) || defined(USE_SCHANNEL) || defined(USE_SECTRANSP) || \
```

[↑ Back to docs](x509asn1_h_docs.md)

### `USE_GNUTLS`

```

#if defined(USE_GNUTLS) || defined(USE_WOLFSSL) || \
  defined(USE_SCHANNEL) || defined(USE_SECTRANSP) || \
```

[↑ Back to docs](x509asn1_h_docs.md)

### `USE_MBEDTLS`

```
  defined(USE_SCHANNEL) || defined(USE_SECTRANSP) || \
  defined(USE_MBEDTLS)

```

[↑ Back to docs](x509asn1_h_docs.md)

### `USE_SCHANNEL`

```
#if defined(USE_GNUTLS) || defined(USE_WOLFSSL) || \
  defined(USE_SCHANNEL) || defined(USE_SECTRANSP) || \
  defined(USE_MBEDTLS)
```

[↑ Back to docs](x509asn1_h_docs.md)

### `USE_SECTRANSP`

```
#if defined(USE_GNUTLS) || defined(USE_WOLFSSL) || \
  defined(USE_SCHANNEL) || defined(USE_SECTRANSP) || \
  defined(USE_MBEDTLS)
```

[↑ Back to docs](x509asn1_h_docs.md)

### `USE_WOLFSSL`

```

#if defined(USE_GNUTLS) || defined(USE_WOLFSSL) || \
  defined(USE_SCHANNEL) || defined(USE_SECTRANSP) || \
```

[↑ Back to docs](x509asn1_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](x509asn1_h_docs.md)

### `unit1656`

```

/* used by unit1656.c */
CURLcode Curl_x509_GTime2str(struct dynbuf *store,
```

[↑ Back to docs](x509asn1_h_docs.md)

### `unsigned`

```
  const char *end;            /* Pointer to 1st byte after element. */
  unsigned char class;        /* ASN.1 element class. */
  unsigned char tag;  ...
```

[↑ Back to docs](x509asn1_h_docs.md)

### `urldata`

```
#include "cfilters.h"
#include "urldata.h"

```

[↑ Back to docs](x509asn1_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](x509asn1_h_docs.md)

### `used`

```

/* used by unit1656.c */
CURLcode Curl_x509_GTime2str(struct dynbuf *store,
```

[↑ Back to docs](x509asn1_h_docs.md)


## V

### `version`

```
  struct Curl_asn1Element certificate;
  struct Curl_asn1Element version;
  struct Curl_asn1Element serialNumber;
```

[↑ Back to docs](x509asn1_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](x509asn1_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](x509asn1_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](x509asn1_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](x509asn1_h_docs.md)


## X

### `X509`

```
#ifndef HEADER_CURL_X509ASN1_H
#define HEADER_CURL_X509ASN1_H
```

[↑ Back to docs](x509asn1_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](x509asn1_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](x509asn1_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
