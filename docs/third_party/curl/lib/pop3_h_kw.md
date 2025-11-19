# Keywords Index: pop3.h

**Source:** `third_party/curl/lib/pop3.h`
**Total Keywords:** 204

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](pop3_h_docs.md)

### `APOP`

```
  POP3_AUTH,
  POP3_APOP,
  POP3_USER,
```

[↑ Back to docs](pop3_h_docs.md)

### `Accepted`

```
  char *apoptimestamp;    /* APOP timestamp from the server greeting */
  unsigned char authtypes; /* Accepted authentication types */
  unsigned char...
```

[↑ Back to docs](pop3_h_docs.md)

### `All`

```

/* This POP3 struct is used in the Curl_easy. All POP3 data that is
   connection-oriented must be in pop3_conn to properly deal with the fact that
```

[↑ Back to docs](pop3_h_docs.md)

### `Always`

```
  struct pingpong pp;
  pop3state state;        /* Always use pop3.c:state() to change state! */
  size_t eob;             /* Number of bytes of the E...
```

[↑ Back to docs](pop3_h_docs.md)

### `Authentication`

```

/* Authentication type flags */
#define POP3_TYPE_CLEARTEXT (1 << 0)
```

[↑ Back to docs](pop3_h_docs.md)

### `after`

```
  POP3_STOP,         /* do nothing state, stops the state machine */
  POP3_SERVERGREET,  /* waiting for the initial greeting immediately after
      ...
```

[↑ Back to docs](pop3_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pop3_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pop3_h_docs.md)

### `apoptimestamp`

```
  struct SASL sasl;       /* SASL-related storage */
  char *apoptimestamp;    /* APOP timestamp from the server greeting */
  unsigned char authtypes...
```

[↑ Back to docs](pop3_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pop3_h_docs.md)

### `asynchronously`

```
  POP3_STARTTLS,
  POP3_UPGRADETLS,   /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
```

[↑ Back to docs](pop3_h_docs.md)

### `authentication`

```
  char *apoptimestamp;    /* APOP timestamp from the server greeting */
  unsigned char authtypes; /* Accepted authentication types */
  unsigned char...
```

[↑ Back to docs](pop3_h_docs.md)

### `authtypes`

```
  char *apoptimestamp;    /* APOP timestamp from the server greeting */
  unsigned char authtypes; /* Accepted authentication types */
  unsigned char...
```

[↑ Back to docs](pop3_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pop3_h_docs.md)


## B

### `BIT`

```
  unsigned char preftype;  /* Preferred authentication type */
  BIT(ssldone);           /* Is connect() over SSL done? */
  BIT(tls_supported);     /...
```

[↑ Back to docs](pop3_h_docs.md)

### `Body`

```
  pop3state state;        /* Always use pop3.c:state() to change state! */
  size_t eob;             /* Number of bytes of the EOB (End Of Body) that
...
```

[↑ Back to docs](pop3_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](pop3_h_docs.md)

### `been`

```
  size_t eob;             /* Number of bytes of the EOB (End Of Body) that
                             have been received so far */
  size_t strip;  ...
```

[↑ Back to docs](pop3_h_docs.md)

### `between`

```
   connection-oriented must be in pop3_conn to properly deal with the fact that
   perhaps the Curl_easy is changed between the times the connection i...
```

[↑ Back to docs](pop3_h_docs.md)

### `body`

```
  size_t strip;           /* Number of bytes from the start to ignore as
                             non-body */
  struct SASL sasl;       /* SASL-re...
```

[↑ Back to docs](pop3_h_docs.md)

### `bytes`

```
  pop3state state;        /* Always use pop3.c:state() to change state! */
  size_t eob;             /* Number of bytes of the EOB (End Of Body) that
...
```

[↑ Back to docs](pop3_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pop3_h_docs.md)

### `CURLcode`

```
 * until the end is found */
CURLcode Curl_pop3_write(struct Curl_easy *data,
                         const char *str, size_t nread);
```

[↑ Back to docs](pop3_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](pop3_h_docs.md)

### `Curl_easy`

```

/* This POP3 struct is used in the Curl_easy. All POP3 data that is
   connection-oriented must be in pop3_conn to properly deal with the fact that
```

[↑ Back to docs](pop3_h_docs.md)

### `Curl_handler`

```

extern const struct Curl_handler Curl_handler_pop3;
extern const struct Curl_handler Curl_handler_pop3s;
```

[↑ Back to docs](pop3_h_docs.md)

### `Curl_handler_pop3`

```

extern const struct Curl_handler Curl_handler_pop3;
extern const struct Curl_handler Curl_handler_pop3s;
```

[↑ Back to docs](pop3_h_docs.md)

### `Curl_handler_pop3s`

```
extern const struct Curl_handler Curl_handler_pop3;
extern const struct Curl_handler Curl_handler_pop3s;

```

[↑ Back to docs](pop3_h_docs.md)

### `Curl_pop3_write`

```
 * until the end is found */
CURLcode Curl_pop3_write(struct Curl_easy *data,
                         const char *str, size_t nread);
```

[↑ Back to docs](pop3_h_docs.md)

### `Custom`

```
  char *id;               /* Message ID */
  char *custom;           /* Custom Request */
};
```

[↑ Back to docs](pop3_h_docs.md)

### `capability`

```
  BIT(ssldone);           /* Is connect() over SSL done? */
  BIT(tls_supported);     /* StartTLS capability supported by server */
};
```

[↑ Back to docs](pop3_h_docs.md)

### `change`

```
   connection-oriented must be in pop3_conn to properly deal with the fact that
   perhaps the Curl_easy is changed between the times the connection i...
```

[↑ Back to docs](pop3_h_docs.md)

### `changed`

```
   connection-oriented must be in pop3_conn to properly deal with the fact that
   perhaps the Curl_easy is changed between the times the connection i...
```

[↑ Back to docs](pop3_h_docs.md)

### `char`

```
  curl_pp_transfer transfer;
  char *id;               /* Message ID */
  char *custom;           /* Custom Request */
```

[↑ Back to docs](pop3_h_docs.md)

### `connect`

```
  POP3_SERVERGREET,  /* waiting for the initial greeting immediately after
                        a connect */
  POP3_CAPA,
```

[↑ Back to docs](pop3_h_docs.md)

### `connectdata`

```

/* pop3_conn is used for struct connection-oriented data in the connectdata
   struct */
```

[↑ Back to docs](pop3_h_docs.md)

### `connection`

```
  POP3_STARTTLS,
  POP3_UPGRADETLS,   /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
```

[↑ Back to docs](pop3_h_docs.md)

### `const`

```

extern const struct Curl_handler Curl_handler_pop3;
extern const struct Curl_handler Curl_handler_pop3s;
```

[↑ Back to docs](pop3_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](pop3_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pop3_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pop3_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pop3_h_docs.md)

### `curl_pp_transfer`

```
struct POP3 {
  curl_pp_transfer transfer;
  char *id;               /* Message ID */
```

[↑ Back to docs](pop3_h_docs.md)

### `curl_sasl`

```
#include "pingpong.h"
#include "curl_sasl.h"

```

[↑ Back to docs](pop3_h_docs.md)

### `custom`

```
  char *id;               /* Message ID */
  char *custom;           /* Custom Request */
};
```

[↑ Back to docs](pop3_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](pop3_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](pop3_h_docs.md)

### `data`

```

/* This POP3 struct is used in the Curl_easy. All POP3 data that is
   connection-oriented must be in pop3_conn to properly deal with the fact that
```

[↑ Back to docs](pop3_h_docs.md)

### `deal`

```
/* This POP3 struct is used in the Curl_easy. All POP3 data that is
   connection-oriented must be in pop3_conn to properly deal with the fact that
  ...
```

[↑ Back to docs](pop3_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_POP3_H
#define HEADER_CURL_POP3_H
/***************************************************************************
```

[↑ Back to docs](pop3_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pop3_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pop3_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](pop3_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pop3_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pop3_h_docs.md)

### `done`

```
  unsigned char preftype;  /* Preferred authentication type */
  BIT(ssldone);           /* Is connect() over SSL done? */
  BIT(tls_supported);     /...
```

[↑ Back to docs](pop3_h_docs.md)


## E

### `EOB`

```
  pop3state state;        /* Always use pop3.c:state() to change state! */
  size_t eob;             /* Number of bytes of the EOB (End Of Body) that
...
```

[↑ Back to docs](pop3_h_docs.md)

### `End`

```
  pop3state state;        /* Always use pop3.c:state() to change state! */
  size_t eob;             /* Number of bytes of the EOB (End Of Body) that
...
```

[↑ Back to docs](pop3_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](pop3_h_docs.md)

### `end`

```

/* This function scans the body after the end-of-body and writes everything
 * until the end is found */
```

[↑ Back to docs](pop3_h_docs.md)

### `endif`

```

#endif /* HEADER_CURL_POP3_H */

```

[↑ Back to docs](pop3_h_docs.md)

### `enum`

```
 ***************************************************************************/
typedef enum {
  POP3_STOP,         /* do nothing state, stops the state...
```

[↑ Back to docs](pop3_h_docs.md)

### `eob`

```
  pop3state state;        /* Always use pop3.c:state() to change state! */
  size_t eob;             /* Number of bytes of the EOB (End Of Body) that
...
```

[↑ Back to docs](pop3_h_docs.md)

### `everything`

```

/* This function scans the body after the end-of-body and writes everything
 * until the end is found */
```

[↑ Back to docs](pop3_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](pop3_h_docs.md)

### `extern`

```

extern const struct Curl_handler Curl_handler_pop3;
extern const struct Curl_handler Curl_handler_pop3s;
```

[↑ Back to docs](pop3_h_docs.md)


## F

### `fact`

```
/* This POP3 struct is used in the Curl_easy. All POP3 data that is
   connection-oriented must be in pop3_conn to properly deal with the fact that
  ...
```

[↑ Back to docs](pop3_h_docs.md)

### `far`

```
  size_t eob;             /* Number of bytes of the EOB (End Of Body) that
                             have been received so far */
  size_t strip;  ...
```

[↑ Back to docs](pop3_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pop3_h_docs.md)

### `flags`

```

/* Authentication type flags */
#define POP3_TYPE_CLEARTEXT (1 << 0)
```

[↑ Back to docs](pop3_h_docs.md)

### `for`

```
  POP3_STOP,         /* do nothing state, stops the state machine */
  POP3_SERVERGREET,  /* waiting for the initial greeting immediately after
      ...
```

[↑ Back to docs](pop3_h_docs.md)

### `found`

```
/* This function scans the body after the end-of-body and writes everything
 * until the end is found */
CURLcode Curl_pop3_write(struct Curl_easy *da...
```

[↑ Back to docs](pop3_h_docs.md)

### `from`

```
                             have been received so far */
  size_t strip;           /* Number of bytes from the start to ignore as
                   ...
```

[↑ Back to docs](pop3_h_docs.md)

### `function`

```

/* This function scans the body after the end-of-body and writes everything
 * until the end is found */
```

[↑ Back to docs](pop3_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](pop3_h_docs.md)


## G

### `greeting`

```
  POP3_STOP,         /* do nothing state, stops the state machine */
  POP3_SERVERGREET,  /* waiting for the initial greeting immediately after
      ...
```

[↑ Back to docs](pop3_h_docs.md)


## H

### `HEADER_CURL_POP3_H`

```
#ifndef HEADER_CURL_POP3_H
#define HEADER_CURL_POP3_H
```

[↑ Back to docs](pop3_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pop3_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](pop3_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pop3_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pop3_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](pop3_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_POP3_H
#define HEADER_CURL_POP3_H
```

[↑ Back to docs](pop3_h_docs.md)

### `ignore`

```
                             have been received so far */
  size_t strip;           /* Number of bytes from the start to ignore as
                   ...
```

[↑ Back to docs](pop3_h_docs.md)

### `immediately`

```
  POP3_STOP,         /* do nothing state, stops the state machine */
  POP3_SERVERGREET,  /* waiting for the initial greeting immediately after
      ...
```

[↑ Back to docs](pop3_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](pop3_h_docs.md)

### `include`

```

#include "pingpong.h"
#include "curl_sasl.h"
```

[↑ Back to docs](pop3_h_docs.md)

### `initial`

```
  POP3_STOP,         /* do nothing state, stops the state machine */
  POP3_SERVERGREET,  /* waiting for the initial greeting immediately after
      ...
```

[↑ Back to docs](pop3_h_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pop3_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](pop3_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](pop3_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pop3_h_docs.md)


## M

### `Message`

```
  curl_pp_transfer transfer;
  char *id;               /* Message ID */
  char *custom;           /* Custom Request */
```

[↑ Back to docs](pop3_h_docs.md)

### `machine`

```
typedef enum {
  POP3_STOP,         /* do nothing state, stops the state machine */
  POP3_SERVERGREET,  /* waiting for the initial greeting immediate...
```

[↑ Back to docs](pop3_h_docs.md)

### `marker`

```

/* This is the 5-bytes End-Of-Body marker for POP3 */
#define POP3_EOB "\x0d\x0a\x2e\x0d\x0a"
```

[↑ Back to docs](pop3_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pop3_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pop3_h_docs.md)

### `mode`

```
  POP3_UPGRADETLS,   /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
  POP3_AUTH,
```

[↑ Back to docs](pop3_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pop3_h_docs.md)

### `multi`

```
  POP3_UPGRADETLS,   /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
  POP3_AUTH,
```

[↑ Back to docs](pop3_h_docs.md)

### `must`

```
/* This POP3 struct is used in the Curl_easy. All POP3 data that is
   connection-oriented must be in pop3_conn to properly deal with the fact that
  ...
```

[↑ Back to docs](pop3_h_docs.md)


## N

### `Number`

```
  pop3state state;        /* Always use pop3.c:state() to change state! */
  size_t eob;             /* Number of bytes of the EOB (End Of Body) that
...
```

[↑ Back to docs](pop3_h_docs.md)

### `never`

```
  POP3_QUIT,
  POP3_LAST          /* never used */
} pop3state;
```

[↑ Back to docs](pop3_h_docs.md)

### `non`

```
  size_t strip;           /* Number of bytes from the start to ignore as
                             non-body */
  struct SASL sasl;       /* SASL-re...
```

[↑ Back to docs](pop3_h_docs.md)

### `nothing`

```
typedef enum {
  POP3_STOP,         /* do nothing state, stops the state machine */
  POP3_SERVERGREET,  /* waiting for the initial greeting immediate...
```

[↑ Back to docs](pop3_h_docs.md)

### `nread`

```
CURLcode Curl_pop3_write(struct Curl_easy *data,
                         const char *str, size_t nread);

```

[↑ Back to docs](pop3_h_docs.md)


## O

### `only`

```
  POP3_UPGRADETLS,   /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
  POP3_AUTH,
```

[↑ Back to docs](pop3_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pop3_h_docs.md)

### `oriented`

```
/* This POP3 struct is used in the Curl_easy. All POP3 data that is
   connection-oriented must be in pop3_conn to properly deal with the fact that
  ...
```

[↑ Back to docs](pop3_h_docs.md)

### `over`

```
  unsigned char preftype;  /* Preferred authentication type */
  BIT(ssldone);           /* Is connect() over SSL done? */
  BIT(tls_supported);     /...
```

[↑ Back to docs](pop3_h_docs.md)


## P

### `POP3`

```
#ifndef HEADER_CURL_POP3_H
#define HEADER_CURL_POP3_H
```

[↑ Back to docs](pop3_h_docs.md)

### `POP3_APOP`

```
  POP3_AUTH,
  POP3_APOP,
  POP3_USER,
```

[↑ Back to docs](pop3_h_docs.md)

### `POP3_AUTH`

```
                       (multi mode only) */
  POP3_AUTH,
  POP3_APOP,
```

[↑ Back to docs](pop3_h_docs.md)

### `POP3_CAPA`

```
                        a connect */
  POP3_CAPA,
  POP3_STARTTLS,
```

[↑ Back to docs](pop3_h_docs.md)

### `POP3_COMMAND`

```
  POP3_PASS,
  POP3_COMMAND,
  POP3_QUIT,
```

[↑ Back to docs](pop3_h_docs.md)

### `POP3_EOB`

```
/* This is the 5-bytes End-Of-Body marker for POP3 */
#define POP3_EOB "\x0d\x0a\x2e\x0d\x0a"
#define POP3_EOB_LEN 5
```

[↑ Back to docs](pop3_h_docs.md)

### `POP3_EOB_LEN`

```
#define POP3_EOB "\x0d\x0a\x2e\x0d\x0a"
#define POP3_EOB_LEN 5

```

[↑ Back to docs](pop3_h_docs.md)

### `POP3_LAST`

```
  POP3_QUIT,
  POP3_LAST          /* never used */
} pop3state;
```

[↑ Back to docs](pop3_h_docs.md)

### `POP3_PASS`

```
  POP3_USER,
  POP3_PASS,
  POP3_COMMAND,
```

[↑ Back to docs](pop3_h_docs.md)

### `POP3_QUIT`

```
  POP3_COMMAND,
  POP3_QUIT,
  POP3_LAST          /* never used */
```

[↑ Back to docs](pop3_h_docs.md)

### `POP3_SERVERGREET`

```
  POP3_STOP,         /* do nothing state, stops the state machine */
  POP3_SERVERGREET,  /* waiting for the initial greeting immediately after
      ...
```

[↑ Back to docs](pop3_h_docs.md)

### `POP3_STARTTLS`

```
  POP3_CAPA,
  POP3_STARTTLS,
  POP3_UPGRADETLS,   /* asynchronously upgrade the connection to SSL/TLS
```

[↑ Back to docs](pop3_h_docs.md)

### `POP3_STOP`

```
typedef enum {
  POP3_STOP,         /* do nothing state, stops the state machine */
  POP3_SERVERGREET,  /* waiting for the initial greeting immediate...
```

[↑ Back to docs](pop3_h_docs.md)

### `POP3_TYPE_ANY`

```
#define POP3_TYPE_NONE      0
#define POP3_TYPE_ANY       (POP3_TYPE_CLEARTEXT|POP3_TYPE_APOP|POP3_TYPE_SASL)

```

[↑ Back to docs](pop3_h_docs.md)

### `POP3_TYPE_APOP`

```
#define POP3_TYPE_CLEARTEXT (1 << 0)
#define POP3_TYPE_APOP      (1 << 1)
#define POP3_TYPE_SASL      (1 << 2)
```

[↑ Back to docs](pop3_h_docs.md)

### `POP3_TYPE_CLEARTEXT`

```
/* Authentication type flags */
#define POP3_TYPE_CLEARTEXT (1 << 0)
#define POP3_TYPE_APOP      (1 << 1)
```

[↑ Back to docs](pop3_h_docs.md)

### `POP3_TYPE_NONE`

```
/* Authentication type values */
#define POP3_TYPE_NONE      0
#define POP3_TYPE_ANY       (POP3_TYPE_CLEARTEXT|POP3_TYPE_APOP|POP3_TYPE_SASL)
```

[↑ Back to docs](pop3_h_docs.md)

### `POP3_TYPE_SASL`

```
#define POP3_TYPE_APOP      (1 << 1)
#define POP3_TYPE_SASL      (1 << 2)

```

[↑ Back to docs](pop3_h_docs.md)

### `POP3_UPGRADETLS`

```
  POP3_STARTTLS,
  POP3_UPGRADETLS,   /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
```

[↑ Back to docs](pop3_h_docs.md)

### `POP3_USER`

```
  POP3_APOP,
  POP3_USER,
  POP3_PASS,
```

[↑ Back to docs](pop3_h_docs.md)

### `Preferred`

```
  unsigned char authtypes; /* Accepted authentication types */
  unsigned char preftype;  /* Preferred authentication type */
  BIT(ssldone);         ...
```

[↑ Back to docs](pop3_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](pop3_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pop3_h_docs.md)

### `perhaps`

```
   connection-oriented must be in pop3_conn to properly deal with the fact that
   perhaps the Curl_easy is changed between the times the connection i...
```

[↑ Back to docs](pop3_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](pop3_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](pop3_h_docs.md)

### `pingpong`

```

#include "pingpong.h"
#include "curl_sasl.h"
```

[↑ Back to docs](pop3_h_docs.md)

### `pop3`

```
  POP3_LAST          /* never used */
} pop3state;

```

[↑ Back to docs](pop3_h_docs.md)

### `pop3_conn`

```
/* This POP3 struct is used in the Curl_easy. All POP3 data that is
   connection-oriented must be in pop3_conn to properly deal with the fact that
  ...
```

[↑ Back to docs](pop3_h_docs.md)

### `pop3state`

```
  POP3_LAST          /* never used */
} pop3state;

```

[↑ Back to docs](pop3_h_docs.md)

### `preftype`

```
  unsigned char authtypes; /* Accepted authentication types */
  unsigned char preftype;  /* Preferred authentication type */
  BIT(ssldone);         ...
```

[↑ Back to docs](pop3_h_docs.md)

### `properly`

```
/* This POP3 struct is used in the Curl_easy. All POP3 data that is
   connection-oriented must be in pop3_conn to properly deal with the fact that
  ...
```

[↑ Back to docs](pop3_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pop3_h_docs.md)


## R

### `Request`

```
  char *id;               /* Message ID */
  char *custom;           /* Custom Request */
};
```

[↑ Back to docs](pop3_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pop3_h_docs.md)

### `related`

```
                             non-body */
  struct SASL sasl;       /* SASL-related storage */
  char *apoptimestamp;    /* APOP timestamp from the ser...
```

[↑ Back to docs](pop3_h_docs.md)


## S

### `SASL`

```
                             non-body */
  struct SASL sasl;       /* SASL-related storage */
  char *apoptimestamp;    /* APOP timestamp from the ser...
```

[↑ Back to docs](pop3_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](pop3_h_docs.md)

### `SSL`

```
  POP3_STARTTLS,
  POP3_UPGRADETLS,   /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
```

[↑ Back to docs](pop3_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](pop3_h_docs.md)

### `StartTLS`

```
  BIT(ssldone);           /* Is connect() over SSL done? */
  BIT(tls_supported);     /* StartTLS capability supported by server */
};
```

[↑ Back to docs](pop3_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](pop3_h_docs.md)

### `sasl`

```
#include "pingpong.h"
#include "curl_sasl.h"

```

[↑ Back to docs](pop3_h_docs.md)

### `scans`

```

/* This function scans the body after the end-of-body and writes everything
 * until the end is found */
```

[↑ Back to docs](pop3_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pop3_h_docs.md)

### `server`

```
  struct SASL sasl;       /* SASL-related storage */
  char *apoptimestamp;    /* APOP timestamp from the server greeting */
  unsigned char authtypes...
```

[↑ Back to docs](pop3_h_docs.md)

### `setup`

```
/****************************************************************************
 * POP3 unique setup
 **************************************************...
```

[↑ Back to docs](pop3_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pop3_h_docs.md)

### `size_t`

```
  pop3state state;        /* Always use pop3.c:state() to change state! */
  size_t eob;             /* Number of bytes of the EOB (End Of Body) that
...
```

[↑ Back to docs](pop3_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pop3_h_docs.md)

### `ssldone`

```
  unsigned char preftype;  /* Preferred authentication type */
  BIT(ssldone);           /* Is connect() over SSL done? */
  BIT(tls_supported);     /...
```

[↑ Back to docs](pop3_h_docs.md)

### `start`

```
                             have been received so far */
  size_t strip;           /* Number of bytes from the start to ignore as
                   ...
```

[↑ Back to docs](pop3_h_docs.md)

### `state`

```
typedef enum {
  POP3_STOP,         /* do nothing state, stops the state machine */
  POP3_SERVERGREET,  /* waiting for the initial greeting immediate...
```

[↑ Back to docs](pop3_h_docs.md)

### `stops`

```
typedef enum {
  POP3_STOP,         /* do nothing state, stops the state machine */
  POP3_SERVERGREET,  /* waiting for the initial greeting immediate...
```

[↑ Back to docs](pop3_h_docs.md)

### `storage`

```
                             non-body */
  struct SASL sasl;       /* SASL-related storage */
  char *apoptimestamp;    /* APOP timestamp from the ser...
```

[↑ Back to docs](pop3_h_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pop3_h_docs.md)

### `strip`

```
                             have been received so far */
  size_t strip;           /* Number of bytes from the start to ignore as
                   ...
```

[↑ Back to docs](pop3_h_docs.md)

### `struct`

```

/* This POP3 struct is used in the Curl_easy. All POP3 data that is
   connection-oriented must be in pop3_conn to properly deal with the fact that
```

[↑ Back to docs](pop3_h_docs.md)

### `supported`

```
  BIT(ssldone);           /* Is connect() over SSL done? */
  BIT(tls_supported);     /* StartTLS capability supported by server */
};
```

[↑ Back to docs](pop3_h_docs.md)


## T

### `TLS`

```
  POP3_CAPA,
  POP3_STARTTLS,
  POP3_UPGRADETLS,   /* asynchronously upgrade the connection to SSL/TLS
```

[↑ Back to docs](pop3_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pop3_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pop3_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pop3_h_docs.md)

### `that`

```

/* This POP3 struct is used in the Curl_easy. All POP3 data that is
   connection-oriented must be in pop3_conn to properly deal with the fact that
```

[↑ Back to docs](pop3_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pop3_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pop3_h_docs.md)

### `times`

```
   connection-oriented must be in pop3_conn to properly deal with the fact that
   perhaps the Curl_easy is changed between the times the connection i...
```

[↑ Back to docs](pop3_h_docs.md)

### `timestamp`

```
  struct SASL sasl;       /* SASL-related storage */
  char *apoptimestamp;    /* APOP timestamp from the server greeting */
  unsigned char authtypes...
```

[↑ Back to docs](pop3_h_docs.md)

### `tls_supported`

```
  BIT(ssldone);           /* Is connect() over SSL done? */
  BIT(tls_supported);     /* StartTLS capability supported by server */
};
```

[↑ Back to docs](pop3_h_docs.md)

### `transfer`

```
struct POP3 {
  curl_pp_transfer transfer;
  char *id;               /* Message ID */
```

[↑ Back to docs](pop3_h_docs.md)

### `type`

```
 ***************************************************************************/
typedef enum {
  POP3_STOP,         /* do nothing state, stops the state...
```

[↑ Back to docs](pop3_h_docs.md)

### `typedef`

```
 ***************************************************************************/
typedef enum {
  POP3_STOP,         /* do nothing state, stops the state...
```

[↑ Back to docs](pop3_h_docs.md)

### `types`

```
  char *apoptimestamp;    /* APOP timestamp from the server greeting */
  unsigned char authtypes; /* Accepted authentication types */
  unsigned char...
```

[↑ Back to docs](pop3_h_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](pop3_h_docs.md)

### `unique`

```
/****************************************************************************
 * POP3 unique setup
 **************************************************...
```

[↑ Back to docs](pop3_h_docs.md)

### `unsigned`

```
  char *apoptimestamp;    /* APOP timestamp from the server greeting */
  unsigned char authtypes; /* Accepted authentication types */
  unsigned char...
```

[↑ Back to docs](pop3_h_docs.md)

### `until`

```
/* This function scans the body after the end-of-body and writes everything
 * until the end is found */
CURLcode Curl_pop3_write(struct Curl_easy *da...
```

[↑ Back to docs](pop3_h_docs.md)

### `upgrade`

```
  POP3_STARTTLS,
  POP3_UPGRADETLS,   /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
```

[↑ Back to docs](pop3_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pop3_h_docs.md)

### `used`

```
  POP3_QUIT,
  POP3_LAST          /* never used */
} pop3state;
```

[↑ Back to docs](pop3_h_docs.md)


## V

### `values`

```

/* Authentication type values */
#define POP3_TYPE_NONE      0
```

[↑ Back to docs](pop3_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](pop3_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](pop3_h_docs.md)

### `waiting`

```
  POP3_STOP,         /* do nothing state, stops the state machine */
  POP3_SERVERGREET,  /* waiting for the initial greeting immediately after
      ...
```

[↑ Back to docs](pop3_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pop3_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](pop3_h_docs.md)

### `with`

```
/* This POP3 struct is used in the Curl_easy. All POP3 data that is
   connection-oriented must be in pop3_conn to properly deal with the fact that
  ...
```

[↑ Back to docs](pop3_h_docs.md)

### `writes`

```

/* This function scans the body after the end-of-body and writes everything
 * until the end is found */
```

[↑ Back to docs](pop3_h_docs.md)


## X

### `x0a`

```
/* This is the 5-bytes End-Of-Body marker for POP3 */
#define POP3_EOB "\x0d\x0a\x2e\x0d\x0a"
#define POP3_EOB_LEN 5
```

[↑ Back to docs](pop3_h_docs.md)

### `x0d`

```
/* This is the 5-bytes End-Of-Body marker for POP3 */
#define POP3_EOB "\x0d\x0a\x2e\x0d\x0a"
#define POP3_EOB_LEN 5
```

[↑ Back to docs](pop3_h_docs.md)

### `x2e`

```
/* This is the 5-bytes End-Of-Body marker for POP3 */
#define POP3_EOB "\x0d\x0a\x2e\x0d\x0a"
#define POP3_EOB_LEN 5
```

[↑ Back to docs](pop3_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pop3_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pop3_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
