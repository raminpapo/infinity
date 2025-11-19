# Keywords Index: doh.h

**Source:** `third_party/curl/lib/doh.h`
**Total Keywords:** 237

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](doh_h_docs.md)

### `addr`

```
#include "urldata.h"
#include "curl_addrinfo.h"
#ifdef USE_HTTPSRR
```

[↑ Back to docs](doh_h_docs.md)

### `address`

```
 * Curl_doh() resolve a name using DoH (DNS-over-HTTPS). It resolves a name
 * and returns a 'Curl_addrinfo *' with the address information.
 */
```

[↑ Back to docs](doh_h_docs.md)

### `all`

```
 * per draft-ietf-dnsop-svcb-https
 * Not all are supported now, and even those that are may need
 * more work in future to fully support the spec.
```

[↑ Back to docs](doh_h_docs.md)

### `alpn`

```
/*
 * These may need escaping when found within an alpn string
 * value.
```

[↑ Back to docs](doh_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](doh_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](doh_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](doh_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](doh_h_docs.md)


## B

### `BACKSLASH_CHAR`

```
#define COMMA_CHAR                    ','
#define BACKSLASH_CHAR                '\\'

```

[↑ Back to docs](doh_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](doh_h_docs.md)

### `buffer`

```
  DNStype dnstype;
  unsigned char dohbuffer[512];
  size_t dohlen;
```

[↑ Back to docs](doh_h_docs.md)

### `byte`

```
  union {
    unsigned char v4[4]; /* network byte order */
    unsigned char v6[16];
```

[↑ Back to docs](doh_h_docs.md)


## C

### `COMMA_CHAR`

```
 */
#define COMMA_CHAR                    ','
#define BACKSLASH_CHAR                '\\'
```

[↑ Back to docs](doh_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](doh_h_docs.md)

### `CURL`

```
#ifndef HEADER_CURL_DOH_H
#define HEADER_CURL_DOH_H
```

[↑ Back to docs](doh_h_docs.md)

### `CURLE_COULDNT_RESOLVE_HOST`

```
#define Curl_doh(a,b,c,d) NULL
#define Curl_doh_is_resolved(x,y) CURLE_COULDNT_RESOLVE_HOST
#endif
```

[↑ Back to docs](doh_h_docs.md)

### `CURL_DISABLE_DOH`

```

#ifndef CURL_DISABLE_DOH

```

[↑ Back to docs](doh_h_docs.md)

### `CURLcode`

```

CURLcode Curl_doh_is_resolved(struct Curl_easy *data,
                              struct Curl_dns_entry **dns);
```

[↑ Back to docs](doh_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](doh_h_docs.md)

### `Curl_addrinfo`

```
 * Curl_doh() resolve a name using DoH (DNS-over-HTTPS). It resolves a name
 * and returns a 'Curl_addrinfo *' with the address information.
 */
```

[↑ Back to docs](doh_h_docs.md)

### `Curl_dns_entry`

```
CURLcode Curl_doh_is_resolved(struct Curl_easy *data,
                              struct Curl_dns_entry **dns);

```

[↑ Back to docs](doh_h_docs.md)

### `Curl_doh`

```
/*
 * Curl_doh() resolve a name using DoH (DNS-over-HTTPS). It resolves a name
 * and returns a 'Curl_addrinfo *' with the address information.
```

[↑ Back to docs](doh_h_docs.md)

### `Curl_doh_cleanup`

```
void Curl_doh_close(struct Curl_easy *data);
void Curl_doh_cleanup(struct Curl_easy *data);

```

[↑ Back to docs](doh_h_docs.md)

### `Curl_doh_close`

```

void Curl_doh_close(struct Curl_easy *data);
void Curl_doh_cleanup(struct Curl_easy *data);
```

[↑ Back to docs](doh_h_docs.md)

### `Curl_doh_is_resolved`

```

CURLcode Curl_doh_is_resolved(struct Curl_easy *data,
                              struct Curl_dns_entry **dns);
```

[↑ Back to docs](doh_h_docs.md)

### `Curl_doh_trc`

```

extern struct curl_trc_feat Curl_doh_trc;

```

[↑ Back to docs](doh_h_docs.md)

### `Curl_easy`

```

struct Curl_addrinfo *Curl_doh(struct Curl_easy *data,
                               const char *hostname,
```

[↑ Back to docs](doh_h_docs.md)

### `char`

```
  DNStype dnstype;
  unsigned char dohbuffer[512];
  size_t dohlen;
```

[↑ Back to docs](doh_h_docs.md)

### `cname`

```
struct dohentry {
  struct dynbuf cname[DOH_MAX_CNAME];
  struct dohaddr addr[DOH_MAX_ADDR];
```

[↑ Back to docs](doh_h_docs.md)

### `code`

```
  DOH_DNS_NAME_TOO_LONG     /* 13 */
} DOHcode;

```

[↑ Back to docs](doh_h_docs.md)

### `const`

```
  int port;
  const char *host;
};
```

[↑ Back to docs](doh_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](doh_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](doh_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](doh_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](doh_h_docs.md)

### `curl_addrinfo`

```
#include "urldata.h"
#include "curl_addrinfo.h"
#ifdef USE_HTTPSRR
```

[↑ Back to docs](doh_h_docs.md)

### `curl_slist`

```
struct dohdata {
  struct curl_slist *headers;
  struct dnsprobe probe[DOH_PROBE_SLOTS];
```

[↑ Back to docs](doh_h_docs.md)

### `curl_trc_feat`

```

extern struct curl_trc_feat Curl_doh_trc;

```

[↑ Back to docs](doh_h_docs.md)


## D

### `DNS`

```
  DOH_OK,
  DOH_DNS_BAD_LABEL,    /* 1 */
  DOH_DNS_OUT_OF_RANGE, /* 2 */
```

[↑ Back to docs](doh_h_docs.md)

### `DNS_TYPE_A`

```
typedef enum {
  DNS_TYPE_A = 1,
  DNS_TYPE_NS = 2,
```

[↑ Back to docs](doh_h_docs.md)

### `DNS_TYPE_AAAA`

```
  DNS_TYPE_CNAME = 5,
  DNS_TYPE_AAAA = 28,
  DNS_TYPE_DNAME = 39,           /* RFC6672 */
```

[↑ Back to docs](doh_h_docs.md)

### `DNS_TYPE_CNAME`

```
  DNS_TYPE_NS = 2,
  DNS_TYPE_CNAME = 5,
  DNS_TYPE_AAAA = 28,
```

[↑ Back to docs](doh_h_docs.md)

### `DNS_TYPE_DNAME`

```
  DNS_TYPE_AAAA = 28,
  DNS_TYPE_DNAME = 39,           /* RFC6672 */
  DNS_TYPE_HTTPS = 65
```

[↑ Back to docs](doh_h_docs.md)

### `DNS_TYPE_HTTPS`

```
  DNS_TYPE_DNAME = 39,           /* RFC6672 */
  DNS_TYPE_HTTPS = 65
} DNStype;
```

[↑ Back to docs](doh_h_docs.md)

### `DNS_TYPE_NS`

```
  DNS_TYPE_A = 1,
  DNS_TYPE_NS = 2,
  DNS_TYPE_CNAME = 5,
```

[↑ Back to docs](doh_h_docs.md)

### `DNStype`

```
  DNS_TYPE_HTTPS = 65
} DNStype;

```

[↑ Back to docs](doh_h_docs.md)

### `DOH_DNS_BAD_ID`

```
  DOH_NO_CONTENT,           /* 11 */
  DOH_DNS_BAD_ID,           /* 12 */
  DOH_DNS_NAME_TOO_LONG     /* 13 */
```

[↑ Back to docs](doh_h_docs.md)

### `DOH_DNS_BAD_LABEL`

```
  DOH_OK,
  DOH_DNS_BAD_LABEL,    /* 1 */
  DOH_DNS_OUT_OF_RANGE, /* 2 */
```

[↑ Back to docs](doh_h_docs.md)

### `DOH_DNS_BAD_RCODE`

```
  DOH_DNS_MALFORMAT,    /* 7 */
  DOH_DNS_BAD_RCODE,    /* 8 - no such name */
  DOH_DNS_UNEXPECTED_TYPE,  /* 9 */
```

[↑ Back to docs](doh_h_docs.md)

### `DOH_DNS_LABEL_LOOP`

```
  DOH_DNS_OUT_OF_RANGE, /* 2 */
  DOH_DNS_LABEL_LOOP,   /* 3 */
  DOH_TOO_SMALL_BUFFER, /* 4 */
```

[↑ Back to docs](doh_h_docs.md)

### `DOH_DNS_MALFORMAT`

```
  DOH_DNS_RDATA_LEN,    /* 6 */
  DOH_DNS_MALFORMAT,    /* 7 */
  DOH_DNS_BAD_RCODE,    /* 8 - no such name */
```

[↑ Back to docs](doh_h_docs.md)

### `DOH_DNS_NAME_TOO_LONG`

```
  DOH_DNS_BAD_ID,           /* 12 */
  DOH_DNS_NAME_TOO_LONG     /* 13 */
} DOHcode;
```

[↑ Back to docs](doh_h_docs.md)

### `DOH_DNS_OUT_OF_RANGE`

```
  DOH_DNS_BAD_LABEL,    /* 1 */
  DOH_DNS_OUT_OF_RANGE, /* 2 */
  DOH_DNS_LABEL_LOOP,   /* 3 */
```

[↑ Back to docs](doh_h_docs.md)

### `DOH_DNS_RDATA_LEN`

```
  DOH_OUT_OF_MEM,       /* 5 */
  DOH_DNS_RDATA_LEN,    /* 6 */
  DOH_DNS_MALFORMAT,    /* 7 */
```

[↑ Back to docs](doh_h_docs.md)

### `DOH_DNS_UNEXPECTED_CLASS`

```
  DOH_DNS_UNEXPECTED_TYPE,  /* 9 */
  DOH_DNS_UNEXPECTED_CLASS, /* 10 */
  DOH_NO_CONTENT,           /* 11 */
```

[↑ Back to docs](doh_h_docs.md)

### `DOH_DNS_UNEXPECTED_TYPE`

```
  DOH_DNS_BAD_RCODE,    /* 8 - no such name */
  DOH_DNS_UNEXPECTED_TYPE,  /* 9 */
  DOH_DNS_UNEXPECTED_CLASS, /* 10 */
```

[↑ Back to docs](doh_h_docs.md)

### `DOH_MAX_ADDR`

```

#define DOH_MAX_ADDR 24
#define DOH_MAX_CNAME 4
```

[↑ Back to docs](doh_h_docs.md)

### `DOH_MAX_CNAME`

```
#define DOH_MAX_ADDR 24
#define DOH_MAX_CNAME 4
#define DOH_MAX_HTTPS 4
```

[↑ Back to docs](doh_h_docs.md)

### `DOH_MAX_HTTPS`

```
#define DOH_MAX_CNAME 4
#define DOH_MAX_HTTPS 4

```

[↑ Back to docs](doh_h_docs.md)

### `DOH_NO_CONTENT`

```
  DOH_DNS_UNEXPECTED_CLASS, /* 10 */
  DOH_NO_CONTENT,           /* 11 */
  DOH_DNS_BAD_ID,           /* 12 */
```

[↑ Back to docs](doh_h_docs.md)

### `DOH_OK`

```
typedef enum {
  DOH_OK,
  DOH_DNS_BAD_LABEL,    /* 1 */
```

[↑ Back to docs](doh_h_docs.md)

### `DOH_OUT_OF_MEM`

```
  DOH_TOO_SMALL_BUFFER, /* 4 */
  DOH_OUT_OF_MEM,       /* 5 */
  DOH_DNS_RDATA_LEN,    /* 6 */
```

[↑ Back to docs](doh_h_docs.md)

### `DOH_PROBE_SLOTS`

```
  struct curl_slist *headers;
  struct dnsprobe probe[DOH_PROBE_SLOTS];
  unsigned int pending; /* still outstanding requests */
```

[↑ Back to docs](doh_h_docs.md)

### `DOH_TOO_SMALL_BUFFER`

```
  DOH_DNS_LABEL_LOOP,   /* 3 */
  DOH_TOO_SMALL_BUFFER, /* 4 */
  DOH_OUT_OF_MEM,       /* 5 */
```

[↑ Back to docs](doh_h_docs.md)

### `DOHcode`

```
  DOH_DNS_NAME_TOO_LONG     /* 13 */
} DOHcode;

```

[↑ Back to docs](doh_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](doh_h_docs.md)

### `DoH`

```

/* one of these for each DoH request */
struct dnsprobe {
```

[↑ Back to docs](doh_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](doh_h_docs.md)

### `data`

```

#include "urldata.h"
#include "curl_addrinfo.h"
```

[↑ Back to docs](doh_h_docs.md)

### `de_cleanup`

```
UNITTEST void de_init(struct dohentry *d);
UNITTEST void de_cleanup(struct dohentry *d);
#endif
```

[↑ Back to docs](doh_h_docs.md)

### `de_init`

```

UNITTEST void de_init(struct dohentry *d);
UNITTEST void de_cleanup(struct dohentry *d);
```

[↑ Back to docs](doh_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_DOH_H
#define HEADER_CURL_DOH_H
/***************************************************************************
```

[↑ Back to docs](doh_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](doh_h_docs.md)

### `disabled`

```

#else /* if DoH is disabled */
#define Curl_doh(a,b,c,d) NULL
```

[↑ Back to docs](doh_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](doh_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](doh_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](doh_h_docs.md)

### `dns`

```
/* one of these for each DoH request */
struct dnsprobe {
  CURL *easy;
```

[↑ Back to docs](doh_h_docs.md)

### `dnsop`

```
 * These are the code points for DNS wire format SvcParams as
 * per draft-ietf-dnsop-svcb-https
 * Not all are supported now, and even those that are...
```

[↑ Back to docs](doh_h_docs.md)

### `dnsp`

```
/* one of these for each DoH request */
struct dnsprobe {
  CURL *easy;
```

[↑ Back to docs](doh_h_docs.md)

### `dnsprobe`

```
/* one of these for each DoH request */
struct dnsprobe {
  CURL *easy;
```

[↑ Back to docs](doh_h_docs.md)

### `dnstype`

```
  CURL *easy;
  DNStype dnstype;
  unsigned char dohbuffer[512];
```

[↑ Back to docs](doh_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](doh_h_docs.md)

### `doh`

```
  DNStype dnstype;
  unsigned char dohbuffer[512];
  size_t dohlen;
```

[↑ Back to docs](doh_h_docs.md)

### `doh_decode`

```
                            size_t *olen);  /* output length */
UNITTEST DOHcode doh_decode(const unsigned char *doh,
                            size...
```

[↑ Back to docs](doh_h_docs.md)

### `doh_encode`

```
#ifdef UNITTESTS
UNITTEST DOHcode doh_encode(const char *host,
                            DNStype dnstype,
```

[↑ Back to docs](doh_h_docs.md)

### `dohaddr`

```

struct dohaddr {
  int type;
```

[↑ Back to docs](doh_h_docs.md)

### `dohbuffer`

```
  DNStype dnstype;
  unsigned char dohbuffer[512];
  size_t dohlen;
```

[↑ Back to docs](doh_h_docs.md)

### `dohdata`

```

struct dohdata {
  struct curl_slist *headers;
```

[↑ Back to docs](doh_h_docs.md)

### `dohentry`

```

struct dohentry {
  struct dynbuf cname[DOH_MAX_CNAME];
```

[↑ Back to docs](doh_h_docs.md)

### `dohhttps_rr`

```

struct dohhttps_rr {
  uint16_t len; /* raw encoded length */
```

[↑ Back to docs](doh_h_docs.md)

### `dohlen`

```
  unsigned char dohbuffer[512];
  size_t dohlen;
  struct dynbuf serverdoh;
```

[↑ Back to docs](doh_h_docs.md)

### `draft`

```
 * These are the code points for DNS wire format SvcParams as
 * per draft-ietf-dnsop-svcb-https
 * Not all are supported now, and even those that are...
```

[↑ Back to docs](doh_h_docs.md)

### `dynbuf`

```
  size_t dohlen;
  struct dynbuf serverdoh;
};
```

[↑ Back to docs](doh_h_docs.md)


## E

### `each`

```

/* one of these for each DoH request */
struct dnsprobe {
```

[↑ Back to docs](doh_h_docs.md)

### `easy`

```
struct dnsprobe {
  CURL *easy;
  DNStype dnstype;
```

[↑ Back to docs](doh_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](doh_h_docs.md)

### `else`

```

#else /* if DoH is disabled */
#define Curl_doh(a,b,c,d) NULL
```

[↑ Back to docs](doh_h_docs.md)

### `encoded`

```
struct dohhttps_rr {
  uint16_t len; /* raw encoded length */
  unsigned char *val; /* raw encoded octets */
```

[↑ Back to docs](doh_h_docs.md)

### `endif`

```
# include <stdint.h>
#endif

```

[↑ Back to docs](doh_h_docs.md)

### `enum`

```

typedef enum {
  DOH_OK,
```

[↑ Back to docs](doh_h_docs.md)

### `escaping`

```
/*
 * These may need escaping when found within an alpn string
 * value.
```

[↑ Back to docs](doh_h_docs.md)

### `even`

```
 * per draft-ietf-dnsop-svcb-https
 * Not all are supported now, and even those that are may need
 * more work in future to fully support the spec.
```

[↑ Back to docs](doh_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](doh_h_docs.md)

### `extern`

```

extern struct curl_trc_feat Curl_doh_trc;

```

[↑ Back to docs](doh_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](doh_h_docs.md)

### `for`

```

/* one of these for each DoH request */
struct dnsprobe {
```

[↑ Back to docs](doh_h_docs.md)

### `format`

```
 * Curl_doh() resolve a name using DoH (DNS-over-HTTPS). It resolves a name
 * and returns a 'Curl_addrinfo *' with the address information.
 */
```

[↑ Back to docs](doh_h_docs.md)

### `found`

```
/*
 * These may need escaping when found within an alpn string
 * value.
```

[↑ Back to docs](doh_h_docs.md)

### `fully`

```
 * Not all are supported now, and even those that are may need
 * more work in future to fully support the spec.
 */
```

[↑ Back to docs](doh_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](doh_h_docs.md)

### `future`

```
 * Not all are supported now, and even those that are may need
 * more work in future to fully support the spec.
 */
```

[↑ Back to docs](doh_h_docs.md)


## H

### `HEADER_CURL_DOH_H`

```
#ifndef HEADER_CURL_DOH_H
#define HEADER_CURL_DOH_H
```

[↑ Back to docs](doh_h_docs.md)

### `HTTPS`

```
#include "curl_addrinfo.h"
#ifdef USE_HTTPSRR
# include <stdint.h>
```

[↑ Back to docs](doh_h_docs.md)

### `HTTPS_RR_CODE_ALPN`

```
 */
#define HTTPS_RR_CODE_ALPN            0x01
#define HTTPS_RR_CODE_NO_DEF_ALPN     0x02
```

[↑ Back to docs](doh_h_docs.md)

### `HTTPS_RR_CODE_ECH`

```
#define HTTPS_RR_CODE_IPV4            0x04
#define HTTPS_RR_CODE_ECH             0x05
#define HTTPS_RR_CODE_IPV6            0x06
```

[↑ Back to docs](doh_h_docs.md)

### `HTTPS_RR_CODE_IPV4`

```
#define HTTPS_RR_CODE_PORT            0x03
#define HTTPS_RR_CODE_IPV4            0x04
#define HTTPS_RR_CODE_ECH             0x05
```

[↑ Back to docs](doh_h_docs.md)

### `HTTPS_RR_CODE_IPV6`

```
#define HTTPS_RR_CODE_ECH             0x05
#define HTTPS_RR_CODE_IPV6            0x06

```

[↑ Back to docs](doh_h_docs.md)

### `HTTPS_RR_CODE_NO_DEF_ALPN`

```
#define HTTPS_RR_CODE_ALPN            0x01
#define HTTPS_RR_CODE_NO_DEF_ALPN     0x02
#define HTTPS_RR_CODE_PORT            0x03
```

[↑ Back to docs](doh_h_docs.md)

### `HTTPS_RR_CODE_PORT`

```
#define HTTPS_RR_CODE_NO_DEF_ALPN     0x02
#define HTTPS_RR_CODE_PORT            0x03
#define HTTPS_RR_CODE_IPV4            0x04
```

[↑ Back to docs](doh_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](doh_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](doh_h_docs.md)

### `headers`

```
struct dohdata {
  struct curl_slist *headers;
  struct dnsprobe probe[DOH_PROBE_SLOTS];
```

[↑ Back to docs](doh_h_docs.md)

### `host`

```
  int port;
  const char *host;
};
```

[↑ Back to docs](doh_h_docs.md)

### `hostname`

```
struct Curl_addrinfo *Curl_doh(struct Curl_easy *data,
                               const char *hostname,
                               int port,
```

[↑ Back to docs](doh_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](doh_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](doh_h_docs.md)

### `https_rrs`

```
#ifdef USE_HTTPSRR
  struct dohhttps_rr https_rrs[DOH_MAX_HTTPS];
  int numhttps_rrs;
```

[↑ Back to docs](doh_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](doh_h_docs.md)

### `ietf`

```
 * These are the code points for DNS wire format SvcParams as
 * per draft-ietf-dnsop-svcb-https
 * Not all are supported now, and even those that are...
```

[↑ Back to docs](doh_h_docs.md)

### `ifdef`

```
#include "curl_addrinfo.h"
#ifdef USE_HTTPSRR
# include <stdint.h>
```

[↑ Back to docs](doh_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_DOH_H
#define HEADER_CURL_DOH_H
```

[↑ Back to docs](doh_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](doh_h_docs.md)

### `include`

```

#include "urldata.h"
#include "curl_addrinfo.h"
```

[↑ Back to docs](doh_h_docs.md)

### `information`

```
 * Curl_doh() resolve a name using DoH (DNS-over-HTTPS). It resolves a name
 * and returns a 'Curl_addrinfo *' with the address information.
 */
```

[↑ Back to docs](doh_h_docs.md)

### `int`

```
#ifdef USE_HTTPSRR
# include <stdint.h>
#endif
```

[↑ Back to docs](doh_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](doh_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](doh_h_docs.md)

### `len`

```
  unsigned char dohbuffer[512];
  size_t dohlen;
  struct dynbuf serverdoh;
```

[↑ Back to docs](doh_h_docs.md)

### `length`

```
struct dohhttps_rr {
  uint16_t len; /* raw encoded length */
  unsigned char *val; /* raw encoded octets */
```

[↑ Back to docs](doh_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](doh_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](doh_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](doh_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](doh_h_docs.md)

### `more`

```
 * Not all are supported now, and even those that are may need
 * more work in future to fully support the spec.
 */
```

[↑ Back to docs](doh_h_docs.md)


## N

### `NULL`

```
#else /* if DoH is disabled */
#define Curl_doh(a,b,c,d) NULL
#define Curl_doh_is_resolved(x,y) CURLE_COULDNT_RESOLVE_HOST
```

[↑ Back to docs](doh_h_docs.md)

### `Not`

```
 * per draft-ietf-dnsop-svcb-https
 * Not all are supported now, and even those that are may need
 * more work in future to fully support the spec.
```

[↑ Back to docs](doh_h_docs.md)

### `name`

```
  DOH_DNS_MALFORMAT,    /* 7 */
  DOH_DNS_BAD_RCODE,    /* 8 - no such name */
  DOH_DNS_UNEXPECTED_TYPE,  /* 9 */
```

[↑ Back to docs](doh_h_docs.md)

### `need`

```
 * per draft-ietf-dnsop-svcb-https
 * Not all are supported now, and even those that are may need
 * more work in future to fully support the spec.
```

[↑ Back to docs](doh_h_docs.md)

### `network`

```
  union {
    unsigned char v4[4]; /* network byte order */
    unsigned char v6[16];
```

[↑ Back to docs](doh_h_docs.md)

### `now`

```
 * per draft-ietf-dnsop-svcb-https
 * Not all are supported now, and even those that are may need
 * more work in future to fully support the spec.
```

[↑ Back to docs](doh_h_docs.md)

### `numaddr`

```
  struct dohaddr addr[DOH_MAX_ADDR];
  int numaddr;
  unsigned int ttl;
```

[↑ Back to docs](doh_h_docs.md)

### `numcname`

```
  unsigned int ttl;
  int numcname;
#ifdef USE_HTTPSRR
```

[↑ Back to docs](doh_h_docs.md)

### `numhttps_rrs`

```
  struct dohhttps_rr https_rrs[DOH_MAX_HTTPS];
  int numhttps_rrs;
#endif
```

[↑ Back to docs](doh_h_docs.md)


## O

### `octets`

```
  uint16_t len; /* raw encoded length */
  unsigned char *val; /* raw encoded octets */
};
```

[↑ Back to docs](doh_h_docs.md)

### `olen`

```
                            size_t len,  /* buffer size */
                            size_t *olen);  /* output length */
UNITTEST DOHcode doh_decode...
```

[↑ Back to docs](doh_h_docs.md)

### `one`

```

/* one of these for each DoH request */
struct dnsprobe {
```

[↑ Back to docs](doh_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](doh_h_docs.md)

### `order`

```
  union {
    unsigned char v4[4]; /* network byte order */
    unsigned char v6[16];
```

[↑ Back to docs](doh_h_docs.md)

### `output`

```
                            size_t len,  /* buffer size */
                            size_t *olen);  /* output length */
UNITTEST DOHcode doh_decode...
```

[↑ Back to docs](doh_h_docs.md)

### `outstanding`

```
  struct dnsprobe probe[DOH_PROBE_SLOTS];
  unsigned int pending; /* still outstanding requests */
  int port;
```

[↑ Back to docs](doh_h_docs.md)

### `over`

```
/*
 * Curl_doh() resolve a name using DoH (DNS-over-HTTPS). It resolves a name
 * and returns a 'Curl_addrinfo *' with the address information.
```

[↑ Back to docs](doh_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](doh_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](doh_h_docs.md)

### `pending`

```
  struct dnsprobe probe[DOH_PROBE_SLOTS];
  unsigned int pending; /* still outstanding requests */
  int port;
```

[↑ Back to docs](doh_h_docs.md)

### `per`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](doh_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](doh_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](doh_h_docs.md)

### `points`

```
/*
 * These are the code points for DNS wire format SvcParams as
 * per draft-ietf-dnsop-svcb-https
```

[↑ Back to docs](doh_h_docs.md)

### `port`

```
  unsigned int pending; /* still outstanding requests */
  int port;
  const char *host;
```

[↑ Back to docs](doh_h_docs.md)

### `probe`

```
/* one of these for each DoH request */
struct dnsprobe {
  CURL *easy;
```

[↑ Back to docs](doh_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](doh_h_docs.md)


## R

### `RFC6672`

```
  DNS_TYPE_AAAA = 28,
  DNS_TYPE_DNAME = 39,           /* RFC6672 */
  DNS_TYPE_HTTPS = 65
```

[↑ Back to docs](doh_h_docs.md)

### `raw`

```
struct dohhttps_rr {
  uint16_t len; /* raw encoded length */
  unsigned char *val; /* raw encoded octets */
```

[↑ Back to docs](doh_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](doh_h_docs.md)

### `request`

```

/* one of these for each DoH request */
struct dnsprobe {
```

[↑ Back to docs](doh_h_docs.md)

### `requests`

```
  struct dnsprobe probe[DOH_PROBE_SLOTS];
  unsigned int pending; /* still outstanding requests */
  int port;
```

[↑ Back to docs](doh_h_docs.md)

### `resolve`

```
/*
 * Curl_doh() resolve a name using DoH (DNS-over-HTTPS). It resolves a name
 * and returns a 'Curl_addrinfo *' with the address information.
```

[↑ Back to docs](doh_h_docs.md)

### `resolves`

```
/*
 * Curl_doh() resolve a name using DoH (DNS-over-HTTPS). It resolves a name
 * and returns a 'Curl_addrinfo *' with the address information.
```

[↑ Back to docs](doh_h_docs.md)

### `returns`

```
 * Curl_doh() resolve a name using DoH (DNS-over-HTTPS). It resolves a name
 * and returns a 'Curl_addrinfo *' with the address information.
 */
```

[↑ Back to docs](doh_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](doh_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](doh_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](doh_h_docs.md)

### `SvcParams`

```
/*
 * These are the code points for DNS wire format SvcParams as
 * per draft-ietf-dnsop-svcb-https
```

[↑ Back to docs](doh_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](doh_h_docs.md)

### `serverdoh`

```
  size_t dohlen;
  struct dynbuf serverdoh;
};
```

[↑ Back to docs](doh_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](doh_h_docs.md)

### `size`

```
  unsigned char dohbuffer[512];
  size_t dohlen;
  struct dynbuf serverdoh;
```

[↑ Back to docs](doh_h_docs.md)

### `size_t`

```
  unsigned char dohbuffer[512];
  size_t dohlen;
  struct dynbuf serverdoh;
```

[↑ Back to docs](doh_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](doh_h_docs.md)

### `spec`

```
 * Not all are supported now, and even those that are may need
 * more work in future to fully support the spec.
 */
```

[↑ Back to docs](doh_h_docs.md)

### `stdint`

```
#ifdef USE_HTTPSRR
# include <stdint.h>
#endif
```

[↑ Back to docs](doh_h_docs.md)

### `still`

```
  struct dnsprobe probe[DOH_PROBE_SLOTS];
  unsigned int pending; /* still outstanding requests */
  int port;
```

[↑ Back to docs](doh_h_docs.md)

### `string`

```
/*
 * These may need escaping when found within an alpn string
 * value.
```

[↑ Back to docs](doh_h_docs.md)

### `struct`

```
/* one of these for each DoH request */
struct dnsprobe {
  CURL *easy;
```

[↑ Back to docs](doh_h_docs.md)

### `such`

```
  DOH_DNS_MALFORMAT,    /* 7 */
  DOH_DNS_BAD_RCODE,    /* 8 - no such name */
  DOH_DNS_UNEXPECTED_TYPE,  /* 9 */
```

[↑ Back to docs](doh_h_docs.md)

### `support`

```
 * per draft-ietf-dnsop-svcb-https
 * Not all are supported now, and even those that are may need
 * more work in future to fully support the spec.
```

[↑ Back to docs](doh_h_docs.md)

### `supported`

```
 * per draft-ietf-dnsop-svcb-https
 * Not all are supported now, and even those that are may need
 * more work in future to fully support the spec.
```

[↑ Back to docs](doh_h_docs.md)

### `svcb`

```
 * These are the code points for DNS wire format SvcParams as
 * per draft-ietf-dnsop-svcb-https
 * Not all are supported now, and even those that are...
```

[↑ Back to docs](doh_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](doh_h_docs.md)

### `These`

```
/*
 * These are the code points for DNS wire format SvcParams as
 * per draft-ietf-dnsop-svcb-https
```

[↑ Back to docs](doh_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](doh_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](doh_h_docs.md)

### `that`

```
 * per draft-ietf-dnsop-svcb-https
 * Not all are supported now, and even those that are may need
 * more work in future to fully support the spec.
```

[↑ Back to docs](doh_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](doh_h_docs.md)

### `these`

```

/* one of these for each DoH request */
struct dnsprobe {
```

[↑ Back to docs](doh_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](doh_h_docs.md)

### `those`

```
 * per draft-ietf-dnsop-svcb-https
 * Not all are supported now, and even those that are may need
 * more work in future to fully support the spec.
```

[↑ Back to docs](doh_h_docs.md)

### `ttl`

```
  int numaddr;
  unsigned int ttl;
  int numcname;
```

[↑ Back to docs](doh_h_docs.md)

### `type`

```

typedef enum {
  DOH_OK,
```

[↑ Back to docs](doh_h_docs.md)

### `typedef`

```

typedef enum {
  DOH_OK,
```

[↑ Back to docs](doh_h_docs.md)


## U

### `UNITTEST`

```

#ifdef UNITTESTS
UNITTEST DOHcode doh_encode(const char *host,
```

[↑ Back to docs](doh_h_docs.md)

### `UNITTESTS`

```

#ifdef UNITTESTS
UNITTEST DOHcode doh_encode(const char *host,
```

[↑ Back to docs](doh_h_docs.md)

### `USE_HTTPSRR`

```
#include "curl_addrinfo.h"
#ifdef USE_HTTPSRR
# include <stdint.h>
```

[↑ Back to docs](doh_h_docs.md)

### `uint16_t`

```
struct dohhttps_rr {
  uint16_t len; /* raw encoded length */
  unsigned char *val; /* raw encoded octets */
```

[↑ Back to docs](doh_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](doh_h_docs.md)

### `union`

```
  int type;
  union {
    unsigned char v4[4]; /* network byte order */
```

[↑ Back to docs](doh_h_docs.md)

### `unsigned`

```
  DNStype dnstype;
  unsigned char dohbuffer[512];
  size_t dohlen;
```

[↑ Back to docs](doh_h_docs.md)

### `urldata`

```

#include "urldata.h"
#include "curl_addrinfo.h"
```

[↑ Back to docs](doh_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](doh_h_docs.md)

### `using`

```
/*
 * Curl_doh() resolve a name using DoH (DNS-over-HTTPS). It resolves a name
 * and returns a 'Curl_addrinfo *' with the address information.
```

[↑ Back to docs](doh_h_docs.md)


## V

### `val`

```
 * These may need escaping when found within an alpn string
 * value.
 */
```

[↑ Back to docs](doh_h_docs.md)

### `value`

```
 * These may need escaping when found within an alpn string
 * value.
 */
```

[↑ Back to docs](doh_h_docs.md)

### `void`

```

void Curl_doh_close(struct Curl_easy *data);
void Curl_doh_cleanup(struct Curl_easy *data);
```

[↑ Back to docs](doh_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](doh_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](doh_h_docs.md)

### `waitp`

```
                               int port,
                               int *waitp);

```

[↑ Back to docs](doh_h_docs.md)

### `when`

```
/*
 * These may need escaping when found within an alpn string
 * value.
```

[↑ Back to docs](doh_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](doh_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](doh_h_docs.md)

### `wire`

```
/*
 * These are the code points for DNS wire format SvcParams as
 * per draft-ietf-dnsop-svcb-https
```

[↑ Back to docs](doh_h_docs.md)

### `with`

```
 * Curl_doh() resolve a name using DoH (DNS-over-HTTPS). It resolves a name
 * and returns a 'Curl_addrinfo *' with the address information.
 */
```

[↑ Back to docs](doh_h_docs.md)

### `within`

```
/*
 * These may need escaping when found within an alpn string
 * value.
```

[↑ Back to docs](doh_h_docs.md)

### `work`

```
  union {
    unsigned char v4[4]; /* network byte order */
    unsigned char v6[16];
```

[↑ Back to docs](doh_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](doh_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](doh_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
