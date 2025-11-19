# Keywords Index: curl_sasl.h

**Source:** `third_party/curl/lib/curl_sasl.h`
**Total Keywords:** 275

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Accepted`

```
  const char *curmech;       /* Current mechanism id. */
  unsigned short authmechs;  /* Accepted authentication mechanisms */
  unsigned short prefme...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Auth`

```

/* Authentication mechanism flags */
#define SASL_MECH_LOGIN             (1 << 0)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Authentication`

```

/* Authentication mechanism flags */
#define SASL_MECH_LOGIN             (1 << 0)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `always`

```
  BIT(mutual_auth);          /* Mutual authentication enabled (GSSAPI only) */
  BIT(force_ir);             /* Protocol always supports initial respon...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `any`

```

/* This is used to cleanup any libraries or curl modules used by the sasl
   functions */
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `auth`

```
  const char *service;     /* The service name */
  CURLcode (*sendauth)(struct Curl_easy *data, const char *mech,
                       const struct...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `authenticate`

```

/* Check if we have enough auth data and capabilities to authenticate */
bool Curl_sasl_can_authenticate(struct SASL *sasl, struct Curl_easy *data);
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `authentication`

```
                       const struct bufref *ir);
                           /* Send authentication command */
  CURLcode (*contauth)(struct Curl_easy ...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `authmechs`

```
  const char *curmech;       /* Current mechanism id. */
  unsigned short authmechs;  /* Accepted authentication mechanisms */
  unsigned short prefme...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `authused`

```
  unsigned short prefmech;   /* Preferred authentication mechanism */
  unsigned short authused;   /* Auth mechanism used for the connection */
  BIT(...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sasl_h_docs.md)


## B

### `BIT`

```
  unsigned short authused;   /* Auth mechanism used for the connection */
  BIT(resetprefs);           /* For URL auth option parsing. */
  BIT(mutual...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `base64`

```
/* SASL flags */
#define SASL_FLAG_BASE64        0x0001  /* Messages are base64-encoded */

```

[↑ Back to docs](curl_sasl_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `bool`

```
/* Check if we have enough auth data and capabilities to authenticate */
bool Curl_sasl_can_authenticate(struct SASL *sasl, struct Curl_easy *data);

```

[↑ Back to docs](curl_sasl_h_docs.md)

### `bufref`

```

#include "bufref.h"

```

[↑ Back to docs](curl_sasl_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `CRAM`

```
#define SASL_MECH_PLAIN             (1 << 1)
#define SASL_MECH_CRAM_MD5          (1 << 2)
#define SASL_MECH_DIGEST_MD5        (1 << 3)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `CURLcode`

```
  const char *service;     /* The service name */
  CURLcode (*sendauth)(struct Curl_easy *data, const char *mech,
                       const struct...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Calculate`

```

/* Calculate the required login details for SASL authentication  */
CURLcode Curl_sasl_start(struct SASL *sasl, struct Curl_easy *data,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Cancel`

```
  CURLcode (*cancelauth)(struct Curl_easy *data, const char *mech);
                           /* Cancel authentication. */
  CURLcode (*getmessage)(s...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Check`

```

/* Check if we have enough auth data and capabilities to authenticate */
bool Curl_sasl_can_authenticate(struct SASL *sasl, struct Curl_easy *data);
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Code`

```
                              This has to be zero for non-base64 protocols. */
  int contcode;            /* Code to receive when continuation is expe...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Configuration`

```
  unsigned short defmechs; /* Mechanisms enabled by default */
  unsigned short flags;    /* Configuration flags. */
};
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Continue`

```

/* Continue an SASL authentication  */
CURLcode Curl_sasl_continue(struct SASL *sasl, struct Curl_easy *data,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Convert`

```

/* Convert a mechanism name to a token */
unsigned short Curl_sasl_decode_mech(const char *ptr,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Curl_easy`

```

struct Curl_easy;
struct connectdata;
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Curl_sasl_can_authenticate`

```
/* Check if we have enough auth data and capabilities to authenticate */
bool Curl_sasl_can_authenticate(struct SASL *sasl, struct Curl_easy *data);

```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Curl_sasl_cleanup`

```
   functions */
void Curl_sasl_cleanup(struct connectdata *conn, unsigned short authused);

```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Curl_sasl_continue`

```
/* Continue an SASL authentication  */
CURLcode Curl_sasl_continue(struct SASL *sasl, struct Curl_easy *data,
                            int code, sa...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Curl_sasl_decode_mech`

```
/* Convert a mechanism name to a token */
unsigned short Curl_sasl_decode_mech(const char *ptr,
                                     size_t maxlen, si...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Curl_sasl_init`

```
/* Initializes an SASL structure */
void Curl_sasl_init(struct SASL *sasl, struct Curl_easy *data,
                    const struct SASLproto *params)...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Curl_sasl_parse_url_auth_option`

```
/* Parse the URL login options */
CURLcode Curl_sasl_parse_url_auth_option(struct SASL *sasl,
                                         const char *val...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Curl_sasl_start`

```
/* Calculate the required login details for SASL authentication  */
CURLcode Curl_sasl_start(struct SASL *sasl, struct Curl_easy *data,
              ...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Current`

```
  const struct SASLproto *params; /* Protocol dependent parameters */
  saslstate state;           /* Current machine state */
  const char *curmech; ...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `cancelauth`

```
                           /* Send authentication continuation */
  CURLcode (*cancelauth)(struct Curl_easy *data, const char *mech);
                ...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `capabilities`

```

/* Check if we have enough auth data and capabilities to authenticate */
bool Curl_sasl_can_authenticate(struct SASL *sasl, struct Curl_easy *data);
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `char`

```
struct SASLproto {
  const char *service;     /* The service name */
  CURLcode (*sendauth)(struct Curl_easy *data, const char *mech,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `characters`

```
                              or zero if no max. This is normally the max
                              command length - other characters count.
     ...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `cleanup`

```

/* This is used to cleanup any libraries or curl modules used by the sasl
   functions */
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `code`

```
/* SASL flags */
#define SASL_FLAG_BASE64        0x0001  /* Messages are base64-encoded */

```

[↑ Back to docs](curl_sasl_h_docs.md)

### `command`

```
                       const struct bufref *ir);
                           /* Send authentication command */
  CURLcode (*contauth)(struct Curl_easy ...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `conn`

```
struct Curl_easy;
struct connectdata;

```

[↑ Back to docs](curl_sasl_h_docs.md)

### `connectdata`

```
struct Curl_easy;
struct connectdata;

```

[↑ Back to docs](curl_sasl_h_docs.md)

### `connection`

```

/* Per-connection parameters */
struct SASL {
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `const`

```
struct SASLproto {
  const char *service;     /* The service name */
  CURLcode (*sendauth)(struct Curl_easy *data, const char *mech,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `contauth`

```
                           /* Send authentication command */
  CURLcode (*contauth)(struct Curl_easy *data, const char *mech,
                       c...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `contcode`

```
                              This has to be zero for non-base64 protocols. */
  int contcode;            /* Code to receive when continuation is expe...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `continuation`

```
                       const struct bufref *contauth);
                           /* Send authentication continuation */
  CURLcode (*cancelauth)(stru...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `count`

```
                              or zero if no max. This is normally the max
                              command length - other characters count.
     ...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `curmech`

```
  saslstate state;           /* Current machine state */
  const char *curmech;       /* Current mechanism id. */
  unsigned short authmechs;  /* Acce...
```

[↑ Back to docs](curl_sasl_h_docs.md)


## D

### `DIGEST`

```
#define SASL_MECH_CRAM_MD5          (1 << 2)
#define SASL_MECH_DIGEST_MD5        (1 << 3)
#define SASL_MECH_GSSAPI            (1 << 4)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `data`

```
struct Curl_easy;
struct connectdata;

```

[↑ Back to docs](curl_sasl_h_docs.md)

### `default`

```
  int finalcode;           /* Code to receive upon authentication success */
  unsigned short defmechs; /* Mechanisms enabled by default */
  unsigned...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_SASL_H
#define HEADER_CURL_SASL_H
/***************************************************************************
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `defmechs`

```
  int finalcode;           /* Code to receive upon authentication success */
  unsigned short defmechs; /* Mechanisms enabled by default */
  unsigned...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `dependent`

```

/* Protocol dependent SASL parameters */
struct SASLproto {
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `details`

```

/* Calculate the required login details for SASL authentication  */
CURLcode Curl_sasl_start(struct SASL *sasl, struct Curl_easy *data,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sasl_h_docs.md)


## E

### `EXTERNAL`

```
#define SASL_MECH_GSSAPI            (1 << 4)
#define SASL_MECH_EXTERNAL          (1 << 5)
#define SASL_MECH_NTLM              (1 << 6)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `enabled`

```
  int finalcode;           /* Code to receive upon authentication success */
  unsigned short defmechs; /* Mechanisms enabled by default */
  unsigned...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `encoded`

```
/* SASL flags */
#define SASL_FLAG_BASE64        0x0001  /* Messages are base64-encoded */

```

[↑ Back to docs](curl_sasl_h_docs.md)

### `endif`

```

#endif /* HEADER_CURL_SASL_H */

```

[↑ Back to docs](curl_sasl_h_docs.md)

### `enough`

```

/* Check if we have enough auth data and capabilities to authenticate */
bool Curl_sasl_can_authenticate(struct SASL *sasl, struct Curl_easy *data);
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `enum`

```
/* SASL machine states */
typedef enum {
  SASL_STOP,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `expected`

```
                              This has to be zero for non-base64 protocols. */
  int contcode;            /* Code to receive when continuation is expe...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_sasl_h_docs.md)


## F

### `For`

```
  unsigned short authused;   /* Auth mechanism used for the connection */
  BIT(resetprefs);           /* For URL auth option parsing. */
  BIT(mutual...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `finalcode`

```
  int contcode;            /* Code to receive when continuation is expected */
  int finalcode;           /* Code to receive upon authentication succe...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `flags`

```

/* Authentication mechanism flags */
#define SASL_MECH_LOGIN             (1 << 0)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `for`

```
                              command length - other characters count.
                              This has to be zero for non-base64 protocols. */
...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `force_ir`

```
  BIT(mutual_auth);          /* Mutual authentication enabled (GSSAPI only) */
  BIT(force_ir);             /* Protocol always supports initial respon...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `functions`

```
/* This is used to cleanup any libraries or curl modules used by the sasl
   functions */
void Curl_sasl_cleanup(struct connectdata *conn, unsigned sh...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_sasl_h_docs.md)


## G

### `GSSAPI`

```
#define SASL_MECH_DIGEST_MD5        (1 << 3)
#define SASL_MECH_GSSAPI            (1 << 4)
#define SASL_MECH_EXTERNAL          (1 << 5)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Get`

```
  CURLcode (*getmessage)(struct Curl_easy *data, struct bufref *out);
                           /* Get SASL response message */
  size_t maxirlen;   ...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `getmessage`

```
                           /* Cancel authentication. */
  CURLcode (*getmessage)(struct Curl_easy *data, struct bufref *out);
                        ...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `given`

```

/* This is used to test whether the line starts with the given mechanism */
#define sasl_mech_equal(line, wordlen, mech) \
```

[↑ Back to docs](curl_sasl_h_docs.md)


## H

### `HEADER_CURL_SASL_H`

```
#ifndef HEADER_CURL_SASL_H
#define HEADER_CURL_SASL_H
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `has`

```
                              command length - other characters count.
                              This has to be zero for non-base64 protocols. */
...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sasl_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Initializes`

```

/* Initializes an SASL structure */
void Curl_sasl_init(struct SASL *sasl, struct Curl_easy *data,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_SASL_H
#define HEADER_CURL_SASL_H
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `include`

```

#include <curl/curl.h>

```

[↑ Back to docs](curl_sasl_h_docs.md)

### `indicator`

```

/* Progress indicator */
typedef enum {
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `initial`

```
                           /* Get SASL response message */
  size_t maxirlen;         /* Maximum initial response + mechanism length,
                ...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `int`

```
                              This has to be zero for non-base64 protocols. */
  int contcode;            /* Code to receive when continuation is expe...
```

[↑ Back to docs](curl_sasl_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_sasl_h_docs.md)


## L

### `LOGIN`

```
/* Authentication mechanism flags */
#define SASL_MECH_LOGIN             (1 << 0)
#define SASL_MECH_PLAIN             (1 << 1)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `len`

```
                           /* Get SASL response message */
  size_t maxirlen;         /* Maximum initial response + mechanism length,
                ...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `length`

```
                           /* Get SASL response message */
  size_t maxirlen;         /* Maximum initial response + mechanism length,
                ...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `libraries`

```

/* This is used to cleanup any libraries or curl modules used by the sasl
   functions */
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `line`

```

/* This is used to test whether the line starts with the given mechanism */
#define sasl_mech_equal(line, wordlen, mech) \
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `login`

```

/* Parse the URL login options */
CURLcode Curl_sasl_parse_url_auth_option(struct SASL *sasl,
```

[↑ Back to docs](curl_sasl_h_docs.md)


## M

### `MD5`

```
#define SASL_MECH_PLAIN             (1 << 1)
#define SASL_MECH_CRAM_MD5          (1 << 2)
#define SASL_MECH_DIGEST_MD5        (1 << 3)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Maximum`

```
                           /* Get SASL response message */
  size_t maxirlen;         /* Maximum initial response + mechanism length,
                ...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Mechanisms`

```
  int finalcode;           /* Code to receive upon authentication success */
  unsigned short defmechs; /* Mechanisms enabled by default */
  unsigned...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Messages`

```
/* SASL flags */
#define SASL_FLAG_BASE64        0x0001  /* Messages are base64-encoded */

```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Mutual`

```
  BIT(resetprefs);           /* For URL auth option parsing. */
  BIT(mutual_auth);          /* Mutual authentication enabled (GSSAPI only) */
  BIT(f...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `machine`

```

/* SASL machine states */
typedef enum {
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `max`

```
                           /* Get SASL response message */
  size_t maxirlen;         /* Maximum initial response + mechanism length,
                ...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `maxirlen`

```
                           /* Get SASL response message */
  size_t maxirlen;         /* Maximum initial response + mechanism length,
                ...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `maxlen`

```
unsigned short Curl_sasl_decode_mech(const char *ptr,
                                     size_t maxlen, size_t *len);

```

[↑ Back to docs](curl_sasl_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `mech`

```

/* Authentication mechanism flags */
#define SASL_MECH_LOGIN             (1 << 0)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `mechanism`

```

/* Authentication mechanism flags */
#define SASL_MECH_LOGIN             (1 << 0)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `mechanisms`

```
  const char *curmech;       /* Current mechanism id. */
  unsigned short authmechs;  /* Accepted authentication mechanisms */
  unsigned short prefme...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `memcmp`

```
  (wordlen == (sizeof(mech) - 1) / sizeof(char) && \
   !memcmp(line, mech, wordlen))

```

[↑ Back to docs](curl_sasl_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `message`

```
                           /* Cancel authentication. */
  CURLcode (*getmessage)(struct Curl_easy *data, struct bufref *out);
                        ...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `modules`

```

/* This is used to cleanup any libraries or curl modules used by the sasl
   functions */
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `mutual_auth`

```
  BIT(resetprefs);           /* For URL auth option parsing. */
  BIT(mutual_auth);          /* Mutual authentication enabled (GSSAPI only) */
  BIT(f...
```

[↑ Back to docs](curl_sasl_h_docs.md)


## N

### `NTLM`

```
#define SASL_MECH_EXTERNAL          (1 << 5)
#define SASL_MECH_NTLM              (1 << 6)
#define SASL_MECH_XOAUTH2           (1 << 7)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `name`

```
struct SASLproto {
  const char *service;     /* The service name */
  CURLcode (*sendauth)(struct Curl_easy *data, const char *mech,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `non`

```
                              command length - other characters count.
                              This has to be zero for non-base64 protocols. */
...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `normally`

```
  size_t maxirlen;         /* Maximum initial response + mechanism length,
                              or zero if no max. This is normally the max
 ...
```

[↑ Back to docs](curl_sasl_h_docs.md)


## O

### `OAUTHBEARER`

```
#define SASL_MECH_XOAUTH2           (1 << 7)
#define SASL_MECH_OAUTHBEARER       (1 << 8)
#define SASL_MECH_SCRAM_SHA_1       (1 << 9)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `only`

```
  BIT(resetprefs);           /* For URL auth option parsing. */
  BIT(mutual_auth);          /* Mutual authentication enabled (GSSAPI only) */
  BIT(f...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `option`

```
  unsigned short authused;   /* Auth mechanism used for the connection */
  BIT(resetprefs);           /* For URL auth option parsing. */
  BIT(mutual...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `options`

```

/* Parse the URL login options */
CURLcode Curl_sasl_parse_url_auth_option(struct SASL *sasl,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `other`

```
                              or zero if no max. This is normally the max
                              command length - other characters count.
     ...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `out`

```
                           /* Cancel authentication. */
  CURLcode (*getmessage)(struct Curl_easy *data, struct bufref *out);
                        ...
```

[↑ Back to docs](curl_sasl_h_docs.md)


## P

### `PLAIN`

```
#define SASL_MECH_LOGIN             (1 << 0)
#define SASL_MECH_PLAIN             (1 << 1)
#define SASL_MECH_CRAM_MD5          (1 << 2)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Parse`

```

/* Parse the URL login options */
CURLcode Curl_sasl_parse_url_auth_option(struct SASL *sasl,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Per`

```

/* Per-connection parameters */
struct SASL {
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Preferred`

```
  unsigned short authmechs;  /* Accepted authentication mechanisms */
  unsigned short prefmech;   /* Preferred authentication mechanism */
  unsigned...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Progress`

```

/* Progress indicator */
typedef enum {
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Protocol`

```

/* Protocol dependent SASL parameters */
struct SASLproto {
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `parameters`

```

/* Protocol dependent SASL parameters */
struct SASLproto {
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `params`

```
struct SASL {
  const struct SASLproto *params; /* Protocol dependent parameters */
  saslstate state;           /* Current machine state */
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `parsing`

```
  unsigned short authused;   /* Auth mechanism used for the connection */
  BIT(resetprefs);           /* For URL auth option parsing. */
  BIT(mutual...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `prefmech`

```
  unsigned short authmechs;  /* Accepted authentication mechanisms */
  unsigned short prefmech;   /* Preferred authentication mechanism */
  unsigned...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `progress`

```
  SASL_DONE
} saslprogress;

```

[↑ Back to docs](curl_sasl_h_docs.md)

### `protocols`

```
                              command length - other characters count.
                              This has to be zero for non-base64 protocols. */
...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `ptr`

```
/* Convert a mechanism name to a token */
unsigned short Curl_sasl_decode_mech(const char *ptr,
                                     size_t maxlen, si...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sasl_h_docs.md)


## R

### `receive`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `required`

```

/* Calculate the required login details for SASL authentication  */
CURLcode Curl_sasl_start(struct SASL *sasl, struct Curl_easy *data,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `resetprefs`

```
  unsigned short authused;   /* Auth mechanism used for the connection */
  BIT(resetprefs);           /* For URL auth option parsing. */
  BIT(mutual...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `response`

```
  CURLcode (*getmessage)(struct Curl_easy *data, struct bufref *out);
                           /* Get SASL response message */
  size_t maxirlen;   ...
```

[↑ Back to docs](curl_sasl_h_docs.md)


## S

### `SASL`

```
#ifndef HEADER_CURL_SASL_H
#define HEADER_CURL_SASL_H
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_AUTH_ANY`

```
#define SASL_AUTH_NONE          0
#define SASL_AUTH_ANY           0xffff
#define SASL_AUTH_DEFAULT       (SASL_AUTH_ANY & ~SASL_MECH_EXTERNAL)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_AUTH_DEFAULT`

```
#define SASL_AUTH_ANY           0xffff
#define SASL_AUTH_DEFAULT       (SASL_AUTH_ANY & ~SASL_MECH_EXTERNAL)

```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_AUTH_NONE`

```
/* Authentication mechanism values */
#define SASL_AUTH_NONE          0
#define SASL_AUTH_ANY           0xffff
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_CANCEL`

```
  SASL_GSASL,
  SASL_CANCEL,
  SASL_FINAL
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_CRAMMD5`

```
  SASL_EXTERNAL,
  SASL_CRAMMD5,
  SASL_DIGESTMD5,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_DIGESTMD5`

```
  SASL_CRAMMD5,
  SASL_DIGESTMD5,
  SASL_DIGESTMD5_RESP,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_DIGESTMD5_RESP`

```
  SASL_DIGESTMD5,
  SASL_DIGESTMD5_RESP,
  SASL_NTLM,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_DONE`

```
  SASL_INPROGRESS,
  SASL_DONE
} saslprogress;
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_EXTERNAL`

```
  SASL_LOGIN_PASSWD,
  SASL_EXTERNAL,
  SASL_CRAMMD5,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_FINAL`

```
  SASL_CANCEL,
  SASL_FINAL
} saslstate;
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_FLAG_BASE64`

```
/* SASL flags */
#define SASL_FLAG_BASE64        0x0001  /* Messages are base64-encoded */

```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_GSASL`

```
  SASL_OAUTH2_RESP,
  SASL_GSASL,
  SASL_CANCEL,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_GSSAPI`

```
  SASL_NTLM_TYPE2MSG,
  SASL_GSSAPI,
  SASL_GSSAPI_TOKEN,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_GSSAPI_NO_DATA`

```
  SASL_GSSAPI_TOKEN,
  SASL_GSSAPI_NO_DATA,
  SASL_OAUTH2,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_GSSAPI_TOKEN`

```
  SASL_GSSAPI,
  SASL_GSSAPI_TOKEN,
  SASL_GSSAPI_NO_DATA,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_IDLE`

```
typedef enum {
  SASL_IDLE,
  SASL_INPROGRESS,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_INPROGRESS`

```
  SASL_IDLE,
  SASL_INPROGRESS,
  SASL_DONE
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_LOGIN`

```
  SASL_PLAIN,
  SASL_LOGIN,
  SASL_LOGIN_PASSWD,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_LOGIN_PASSWD`

```
  SASL_LOGIN,
  SASL_LOGIN_PASSWD,
  SASL_EXTERNAL,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_MECH_CRAM_MD5`

```
#define SASL_MECH_PLAIN             (1 << 1)
#define SASL_MECH_CRAM_MD5          (1 << 2)
#define SASL_MECH_DIGEST_MD5        (1 << 3)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_MECH_DIGEST_MD5`

```
#define SASL_MECH_CRAM_MD5          (1 << 2)
#define SASL_MECH_DIGEST_MD5        (1 << 3)
#define SASL_MECH_GSSAPI            (1 << 4)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_MECH_EXTERNAL`

```
#define SASL_MECH_GSSAPI            (1 << 4)
#define SASL_MECH_EXTERNAL          (1 << 5)
#define SASL_MECH_NTLM              (1 << 6)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_MECH_GSSAPI`

```
#define SASL_MECH_DIGEST_MD5        (1 << 3)
#define SASL_MECH_GSSAPI            (1 << 4)
#define SASL_MECH_EXTERNAL          (1 << 5)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_MECH_LOGIN`

```
/* Authentication mechanism flags */
#define SASL_MECH_LOGIN             (1 << 0)
#define SASL_MECH_PLAIN             (1 << 1)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_MECH_NTLM`

```
#define SASL_MECH_EXTERNAL          (1 << 5)
#define SASL_MECH_NTLM              (1 << 6)
#define SASL_MECH_XOAUTH2           (1 << 7)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_MECH_OAUTHBEARER`

```
#define SASL_MECH_XOAUTH2           (1 << 7)
#define SASL_MECH_OAUTHBEARER       (1 << 8)
#define SASL_MECH_SCRAM_SHA_1       (1 << 9)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_MECH_PLAIN`

```
#define SASL_MECH_LOGIN             (1 << 0)
#define SASL_MECH_PLAIN             (1 << 1)
#define SASL_MECH_CRAM_MD5          (1 << 2)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_MECH_SCRAM_SHA_1`

```
#define SASL_MECH_OAUTHBEARER       (1 << 8)
#define SASL_MECH_SCRAM_SHA_1       (1 << 9)
#define SASL_MECH_SCRAM_SHA_256     (1 << 10)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_MECH_SCRAM_SHA_256`

```
#define SASL_MECH_SCRAM_SHA_1       (1 << 9)
#define SASL_MECH_SCRAM_SHA_256     (1 << 10)

```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_MECH_STRING_CRAM_MD5`

```
#define SASL_MECH_STRING_PLAIN          "PLAIN"
#define SASL_MECH_STRING_CRAM_MD5       "CRAM-MD5"
#define SASL_MECH_STRING_DIGEST_MD5     "DIGEST-MD5...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_MECH_STRING_DIGEST_MD5`

```
#define SASL_MECH_STRING_CRAM_MD5       "CRAM-MD5"
#define SASL_MECH_STRING_DIGEST_MD5     "DIGEST-MD5"
#define SASL_MECH_STRING_GSSAPI         "GSSAP...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_MECH_STRING_EXTERNAL`

```
#define SASL_MECH_STRING_GSSAPI         "GSSAPI"
#define SASL_MECH_STRING_EXTERNAL       "EXTERNAL"
#define SASL_MECH_STRING_NTLM           "NTLM"
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_MECH_STRING_GSSAPI`

```
#define SASL_MECH_STRING_DIGEST_MD5     "DIGEST-MD5"
#define SASL_MECH_STRING_GSSAPI         "GSSAPI"
#define SASL_MECH_STRING_EXTERNAL       "EXTERNA...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_MECH_STRING_LOGIN`

```
/* Authentication mechanism strings */
#define SASL_MECH_STRING_LOGIN          "LOGIN"
#define SASL_MECH_STRING_PLAIN          "PLAIN"
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_MECH_STRING_NTLM`

```
#define SASL_MECH_STRING_EXTERNAL       "EXTERNAL"
#define SASL_MECH_STRING_NTLM           "NTLM"
#define SASL_MECH_STRING_XOAUTH2        "XOAUTH2"
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_MECH_STRING_OAUTHBEARER`

```
#define SASL_MECH_STRING_XOAUTH2        "XOAUTH2"
#define SASL_MECH_STRING_OAUTHBEARER    "OAUTHBEARER"
#define SASL_MECH_STRING_SCRAM_SHA_1    "SCRAM...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_MECH_STRING_PLAIN`

```
#define SASL_MECH_STRING_LOGIN          "LOGIN"
#define SASL_MECH_STRING_PLAIN          "PLAIN"
#define SASL_MECH_STRING_CRAM_MD5       "CRAM-MD5"
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_MECH_STRING_SCRAM_SHA_1`

```
#define SASL_MECH_STRING_OAUTHBEARER    "OAUTHBEARER"
#define SASL_MECH_STRING_SCRAM_SHA_1    "SCRAM-SHA-1"
#define SASL_MECH_STRING_SCRAM_SHA_256  "S...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_MECH_STRING_SCRAM_SHA_256`

```
#define SASL_MECH_STRING_SCRAM_SHA_1    "SCRAM-SHA-1"
#define SASL_MECH_STRING_SCRAM_SHA_256  "SCRAM-SHA-256"

```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_MECH_STRING_XOAUTH2`

```
#define SASL_MECH_STRING_NTLM           "NTLM"
#define SASL_MECH_STRING_XOAUTH2        "XOAUTH2"
#define SASL_MECH_STRING_OAUTHBEARER    "OAUTHBEARER"
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_MECH_XOAUTH2`

```
#define SASL_MECH_NTLM              (1 << 6)
#define SASL_MECH_XOAUTH2           (1 << 7)
#define SASL_MECH_OAUTHBEARER       (1 << 8)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_NTLM`

```
  SASL_DIGESTMD5_RESP,
  SASL_NTLM,
  SASL_NTLM_TYPE2MSG,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_NTLM_TYPE2MSG`

```
  SASL_NTLM,
  SASL_NTLM_TYPE2MSG,
  SASL_GSSAPI,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_OAUTH2`

```
  SASL_GSSAPI_NO_DATA,
  SASL_OAUTH2,
  SASL_OAUTH2_RESP,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_OAUTH2_RESP`

```
  SASL_OAUTH2,
  SASL_OAUTH2_RESP,
  SASL_GSASL,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_PLAIN`

```
  SASL_STOP,
  SASL_PLAIN,
  SASL_LOGIN,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASL_STOP`

```
typedef enum {
  SASL_STOP,
  SASL_PLAIN,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SASLproto`

```
/* Protocol dependent SASL parameters */
struct SASLproto {
  const char *service;     /* The service name */
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SCRAM`

```
#define SASL_MECH_OAUTHBEARER       (1 << 8)
#define SASL_MECH_SCRAM_SHA_1       (1 << 9)
#define SASL_MECH_SCRAM_SHA_256     (1 << 10)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SHA`

```
#define SASL_MECH_OAUTHBEARER       (1 << 8)
#define SASL_MECH_SCRAM_SHA_1       (1 << 9)
#define SASL_MECH_SCRAM_SHA_256     (1 << 10)
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Send`

```
                       const struct bufref *ir);
                           /* Send authentication command */
  CURLcode (*contauth)(struct Curl_easy ...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `sasl`

```
  SASL_FINAL
} saslstate;

```

[↑ Back to docs](curl_sasl_h_docs.md)

### `sasl_mech_equal`

```
/* This is used to test whether the line starts with the given mechanism */
#define sasl_mech_equal(line, wordlen, mech) \
  (wordlen == (sizeof(mech)...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `saslprogress`

```
  SASL_DONE
} saslprogress;

```

[↑ Back to docs](curl_sasl_h_docs.md)

### `saslstate`

```
  SASL_FINAL
} saslstate;

```

[↑ Back to docs](curl_sasl_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `sendauth`

```
  const char *service;     /* The service name */
  CURLcode (*sendauth)(struct Curl_easy *data, const char *mech,
                       const struct...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `service`

```
struct SASLproto {
  const char *service;     /* The service name */
  CURLcode (*sendauth)(struct Curl_easy *data, const char *mech,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `short`

```
  int finalcode;           /* Code to receive upon authentication success */
  unsigned short defmechs; /* Mechanisms enabled by default */
  unsigned...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `size_t`

```
                           /* Get SASL response message */
  size_t maxirlen;         /* Maximum initial response + mechanism length,
                ...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `sizeof`

```
#define sasl_mech_equal(line, wordlen, mech) \
  (wordlen == (sizeof(mech) - 1) / sizeof(char) && \
   !memcmp(line, mech, wordlen))
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `starts`

```

/* This is used to test whether the line starts with the given mechanism */
#define sasl_mech_equal(line, wordlen, mech) \
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `state`

```

/* SASL machine states */
typedef enum {
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `states`

```

/* SASL machine states */
typedef enum {
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `strings`

```

/* Authentication mechanism strings */
#define SASL_MECH_STRING_LOGIN          "LOGIN"
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `struct`

```

struct Curl_easy;
struct connectdata;
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `structure`

```

/* Initializes an SASL structure */
void Curl_sasl_init(struct SASL *sasl, struct Curl_easy *data,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `success`

```
  int contcode;            /* Code to receive when continuation is expected */
  int finalcode;           /* Code to receive upon authentication succe...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `supports`

```
  BIT(mutual_auth);          /* Mutual authentication enabled (GSSAPI only) */
  BIT(force_ir);             /* Protocol always supports initial respon...
```

[↑ Back to docs](curl_sasl_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `test`

```

/* This is used to test whether the line starts with the given mechanism */
#define sasl_mech_equal(line, wordlen, mech) \
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `token`

```

/* Convert a mechanism name to a token */
unsigned short Curl_sasl_decode_mech(const char *ptr,
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `typedef`

```
/* SASL machine states */
typedef enum {
  SASL_STOP,
```

[↑ Back to docs](curl_sasl_h_docs.md)


## U

### `URL`

```
#ifndef HEADER_CURL_SASL_H
#define HEADER_CURL_SASL_H
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `unsigned`

```
  int finalcode;           /* Code to receive upon authentication success */
  unsigned short defmechs; /* Mechanisms enabled by default */
  unsigned...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `upon`

```
  int contcode;            /* Code to receive when continuation is expected */
  int finalcode;           /* Code to receive upon authentication succe...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `used`

```
  unsigned short prefmech;   /* Preferred authentication mechanism */
  unsigned short authused;   /* Auth mechanism used for the connection */
  BIT(...
```

[↑ Back to docs](curl_sasl_h_docs.md)


## V

### `value`

```

/* Authentication mechanism values */
#define SASL_AUTH_NONE          0
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `values`

```

/* Authentication mechanism values */
#define SASL_AUTH_NONE          0
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `void`

```
   functions */
void Curl_sasl_cleanup(struct connectdata *conn, unsigned short authused);

```

[↑ Back to docs](curl_sasl_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `when`

```
                              This has to be zero for non-base64 protocols. */
  int contcode;            /* Code to receive when continuation is expe...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `whether`

```

/* This is used to test whether the line starts with the given mechanism */
#define sasl_mech_equal(line, wordlen, mech) \
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `with`

```

/* This is used to test whether the line starts with the given mechanism */
#define sasl_mech_equal(line, wordlen, mech) \
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `wordlen`

```
/* This is used to test whether the line starts with the given mechanism */
#define sasl_mech_equal(line, wordlen, mech) \
  (wordlen == (sizeof(mech)...
```

[↑ Back to docs](curl_sasl_h_docs.md)


## X

### `XOAUTH2`

```
#define SASL_MECH_NTLM              (1 << 6)
#define SASL_MECH_XOAUTH2           (1 << 7)
#define SASL_MECH_OAUTHBEARER       (1 << 8)
```

[↑ Back to docs](curl_sasl_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sasl_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sasl_h_docs.md)


## Z

### `zero`

```
  size_t maxirlen;         /* Maximum initial response + mechanism length,
                              or zero if no max. This is normally the max
 ...
```

[↑ Back to docs](curl_sasl_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
