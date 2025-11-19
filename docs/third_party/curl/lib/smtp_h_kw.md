# Keywords Index: smtp.h

**Source:** `third_party/curl/lib/smtp.h`
**Total Keywords:** 210

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](smtp_h_docs.md)

### `AUTH`

```
                       (multi mode only) */
  SMTP_AUTH,
  SMTP_COMMAND,     /* VRFY, EXPN, NOOP, RSET and HELP */
```

[↑ Back to docs](smtp_h_docs.md)

### `All`

```

/* This SMTP struct is used in the Curl_easy. All SMTP data that is
   connection-oriented must be in smtp_conn to properly deal with the fact that
```

[↑ Back to docs](smtp_h_docs.md)

### `Always`

```
  struct SASL sasl;        /* SASL-related storage */
  smtpstate state;         /* Always use smtp.c:state() to change state! */
  char *domain;     ...
```

[↑ Back to docs](smtp_h_docs.md)

### `according`

```
  BIT(tls_supported);      /* StartTLS capability supported by server */
  BIT(size_supported);     /* If server supports SIZE extension according to
...
```

[↑ Back to docs](smtp_h_docs.md)

### `address`

```
  smtpstate state;         /* Always use smtp.c:state() to change state! */
  char *domain;            /* Client address/name to send in the EHLO */
 ...
```

[↑ Back to docs](smtp_h_docs.md)

### `after`

```
  SMTP_STOP,        /* do nothing state, stops the state machine */
  SMTP_SERVERGREET, /* waiting for the initial greeting immediately after
        ...
```

[↑ Back to docs](smtp_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smtp_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smtp_h_docs.md)

### `any`

```
                              have been received so far */
  BIT(rcpt_had_ok);        /* Whether any of RCPT TO commands (depends on
                 ...
```

[↑ Back to docs](smtp_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smtp_h_docs.md)

### `asynchronously`

```
  SMTP_STARTTLS,
  SMTP_UPGRADETLS,  /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
```

[↑ Back to docs](smtp_h_docs.md)

### `auth_supported`

```
                              to RFC 6531 */
  BIT(auth_supported);     /* AUTH capability supported by server */
};
```

[↑ Back to docs](smtp_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smtp_h_docs.md)


## B

### `BIT`

```
                              have been received so far */
  BIT(rcpt_had_ok);        /* Whether any of RCPT TO commands (depends on
                 ...
```

[↑ Back to docs](smtp_h_docs.md)

### `Body`

```
  int rcpt_last_error;     /* The last error received for RCPT TO command */
  size_t eob;              /* Number of bytes of the EOB (End Of Body) th...
```

[↑ Back to docs](smtp_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](smtp_h_docs.md)

### `been`

```
  size_t eob;              /* Number of bytes of the EOB (End Of Body) that
                              have been received so far */
  BIT(rcpt_had_...
```

[↑ Back to docs](smtp_h_docs.md)

### `between`

```
   connection-oriented must be in smtp_conn to properly deal with the fact that
   perhaps the Curl_easy is changed between the times the connection i...
```

[↑ Back to docs](smtp_h_docs.md)

### `bytes`

```
  int rcpt_last_error;     /* The last error received for RCPT TO command */
  size_t eob;              /* Number of bytes of the EOB (End Of Body) th...
```

[↑ Back to docs](smtp_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smtp_h_docs.md)

### `CRLF`

```
                              total number of recipients) succeeded so far */
  BIT(trailing_crlf);      /* Specifies if the trailing CRLF is present ...
```

[↑ Back to docs](smtp_h_docs.md)

### `Client`

```
  smtpstate state;         /* Always use smtp.c:state() to change state! */
  char *domain;            /* Client address/name to send in the EHLO */
 ...
```

[↑ Back to docs](smtp_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](smtp_h_docs.md)

### `Curl_easy`

```

/* This SMTP struct is used in the Curl_easy. All SMTP data that is
   connection-oriented must be in smtp_conn to properly deal with the fact that
```

[↑ Back to docs](smtp_h_docs.md)

### `Curl_handler`

```

extern const struct Curl_handler Curl_handler_smtp;
extern const struct Curl_handler Curl_handler_smtps;
```

[↑ Back to docs](smtp_h_docs.md)

### `Curl_handler_smtp`

```

extern const struct Curl_handler Curl_handler_smtp;
extern const struct Curl_handler Curl_handler_smtps;
```

[↑ Back to docs](smtp_h_docs.md)

### `Curl_handler_smtps`

```
extern const struct Curl_handler Curl_handler_smtp;
extern const struct Curl_handler Curl_handler_smtps;

```

[↑ Back to docs](smtp_h_docs.md)

### `Custom`

```
  curl_pp_transfer transfer;
  char *custom;            /* Custom Request */
  struct curl_slist *rcpt; /* Recipient list */
```

[↑ Back to docs](smtp_h_docs.md)

### `capability`

```
  BIT(ssldone);            /* Is connect() over SSL done? */
  BIT(tls_supported);      /* StartTLS capability supported by server */
  BIT(size_suppo...
```

[↑ Back to docs](smtp_h_docs.md)

### `change`

```
   connection-oriented must be in smtp_conn to properly deal with the fact that
   perhaps the Curl_easy is changed between the times the connection i...
```

[↑ Back to docs](smtp_h_docs.md)

### `changed`

```
   connection-oriented must be in smtp_conn to properly deal with the fact that
   perhaps the Curl_easy is changed between the times the connection i...
```

[↑ Back to docs](smtp_h_docs.md)

### `char`

```
  curl_pp_transfer transfer;
  char *custom;            /* Custom Request */
  struct curl_slist *rcpt; /* Recipient list */
```

[↑ Back to docs](smtp_h_docs.md)

### `command`

```
  struct curl_slist *rcpt; /* Recipient list */
  int rcpt_last_error;     /* The last error received for RCPT TO command */
  size_t eob;            ...
```

[↑ Back to docs](smtp_h_docs.md)

### `commands`

```
                              have been received so far */
  BIT(rcpt_had_ok);        /* Whether any of RCPT TO commands (depends on
                 ...
```

[↑ Back to docs](smtp_h_docs.md)

### `connect`

```
  SMTP_SERVERGREET, /* waiting for the initial greeting immediately after
                       a connect */
  SMTP_EHLO,
```

[↑ Back to docs](smtp_h_docs.md)

### `connectdata`

```

/* smtp_conn is used for struct connection-oriented data in the connectdata
   struct */
```

[↑ Back to docs](smtp_h_docs.md)

### `connection`

```
  SMTP_STARTTLS,
  SMTP_UPGRADETLS,  /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
```

[↑ Back to docs](smtp_h_docs.md)

### `const`

```

extern const struct Curl_handler Curl_handler_smtp;
extern const struct Curl_handler Curl_handler_smtps;
```

[↑ Back to docs](smtp_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](smtp_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smtp_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smtp_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smtp_h_docs.md)

### `curl_pp_transfer`

```
struct SMTP {
  curl_pp_transfer transfer;
  char *custom;            /* Custom Request */
```

[↑ Back to docs](smtp_h_docs.md)

### `curl_sasl`

```
#include "pingpong.h"
#include "curl_sasl.h"

```

[↑ Back to docs](smtp_h_docs.md)

### `curl_slist`

```
  char *custom;            /* Custom Request */
  struct curl_slist *rcpt; /* Recipient list */
  int rcpt_last_error;     /* The last error received ...
```

[↑ Back to docs](smtp_h_docs.md)

### `custom`

```
  curl_pp_transfer transfer;
  char *custom;            /* Custom Request */
  struct curl_slist *rcpt; /* Recipient list */
```

[↑ Back to docs](smtp_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](smtp_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](smtp_h_docs.md)

### `data`

```

/* This SMTP struct is used in the Curl_easy. All SMTP data that is
   connection-oriented must be in smtp_conn to properly deal with the fact that
```

[↑ Back to docs](smtp_h_docs.md)

### `deal`

```
/* This SMTP struct is used in the Curl_easy. All SMTP data that is
   connection-oriented must be in smtp_conn to properly deal with the fact that
  ...
```

[↑ Back to docs](smtp_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_SMTP_H
#define HEADER_CURL_SMTP_H
/***************************************************************************
```

[↑ Back to docs](smtp_h_docs.md)

### `depends`

```
                              have been received so far */
  BIT(rcpt_had_ok);        /* Whether any of RCPT TO commands (depends on
                 ...
```

[↑ Back to docs](smtp_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smtp_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smtp_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](smtp_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smtp_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smtp_h_docs.md)

### `domain`

```
  smtpstate state;         /* Always use smtp.c:state() to change state! */
  char *domain;            /* Client address/name to send in the EHLO */
 ...
```

[↑ Back to docs](smtp_h_docs.md)

### `done`

```
  char *domain;            /* Client address/name to send in the EHLO */
  BIT(ssldone);            /* Is connect() over SSL done? */
  BIT(tls_suppor...
```

[↑ Back to docs](smtp_h_docs.md)


## E

### `EHLO`

```
                       a connect */
  SMTP_EHLO,
  SMTP_HELO,
```

[↑ Back to docs](smtp_h_docs.md)

### `EOB`

```
  int rcpt_last_error;     /* The last error received for RCPT TO command */
  size_t eob;              /* Number of bytes of the EOB (End Of Body) th...
```

[↑ Back to docs](smtp_h_docs.md)

### `EXPN`

```
  SMTP_AUTH,
  SMTP_COMMAND,     /* VRFY, EXPN, NOOP, RSET and HELP */
  SMTP_MAIL,        /* MAIL FROM */
```

[↑ Back to docs](smtp_h_docs.md)

### `End`

```
  int rcpt_last_error;     /* The last error received for RCPT TO command */
  size_t eob;              /* Number of bytes of the EOB (End Of Body) th...
```

[↑ Back to docs](smtp_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](smtp_h_docs.md)

### `endif`

```

#endif /* HEADER_CURL_SMTP_H */

```

[↑ Back to docs](smtp_h_docs.md)

### `enum`

```
 ***************************************************************************/
typedef enum {
  SMTP_STOP,        /* do nothing state, stops the state ...
```

[↑ Back to docs](smtp_h_docs.md)

### `eob`

```
  int rcpt_last_error;     /* The last error received for RCPT TO command */
  size_t eob;              /* Number of bytes of the EOB (End Of Body) th...
```

[↑ Back to docs](smtp_h_docs.md)

### `error`

```
  struct curl_slist *rcpt; /* Recipient list */
  int rcpt_last_error;     /* The last error received for RCPT TO command */
  size_t eob;            ...
```

[↑ Back to docs](smtp_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](smtp_h_docs.md)

### `extension`

```
  BIT(tls_supported);      /* StartTLS capability supported by server */
  BIT(size_supported);     /* If server supports SIZE extension according to
...
```

[↑ Back to docs](smtp_h_docs.md)

### `extern`

```

extern const struct Curl_handler Curl_handler_smtp;
extern const struct Curl_handler Curl_handler_smtps;
```

[↑ Back to docs](smtp_h_docs.md)


## F

### `FROM`

```
  SMTP_COMMAND,     /* VRFY, EXPN, NOOP, RSET and HELP */
  SMTP_MAIL,        /* MAIL FROM */
  SMTP_RCPT,        /* RCPT TO */
```

[↑ Back to docs](smtp_h_docs.md)

### `fact`

```
/* This SMTP struct is used in the Curl_easy. All SMTP data that is
   connection-oriented must be in smtp_conn to properly deal with the fact that
  ...
```

[↑ Back to docs](smtp_h_docs.md)

### `far`

```
  size_t eob;              /* Number of bytes of the EOB (End Of Body) that
                              have been received so far */
  BIT(rcpt_had_...
```

[↑ Back to docs](smtp_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smtp_h_docs.md)

### `for`

```
  SMTP_STOP,        /* do nothing state, stops the state machine */
  SMTP_SERVERGREET, /* waiting for the initial greeting immediately after
        ...
```

[↑ Back to docs](smtp_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](smtp_h_docs.md)


## G

### `greeting`

```
  SMTP_STOP,        /* do nothing state, stops the state machine */
  SMTP_SERVERGREET, /* waiting for the initial greeting immediately after
        ...
```

[↑ Back to docs](smtp_h_docs.md)


## H

### `HEADER_CURL_SMTP_H`

```
#ifndef HEADER_CURL_SMTP_H
#define HEADER_CURL_SMTP_H
```

[↑ Back to docs](smtp_h_docs.md)

### `HELP`

```
  SMTP_AUTH,
  SMTP_COMMAND,     /* VRFY, EXPN, NOOP, RSET and HELP */
  SMTP_MAIL,        /* MAIL FROM */
```

[↑ Back to docs](smtp_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smtp_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](smtp_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smtp_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smtp_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](smtp_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_SMTP_H
#define HEADER_CURL_SMTP_H
```

[↑ Back to docs](smtp_h_docs.md)

### `immediately`

```
  SMTP_STOP,        /* do nothing state, stops the state machine */
  SMTP_SERVERGREET, /* waiting for the initial greeting immediately after
        ...
```

[↑ Back to docs](smtp_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](smtp_h_docs.md)

### `include`

```

#include "pingpong.h"
#include "curl_sasl.h"
```

[↑ Back to docs](smtp_h_docs.md)

### `initial`

```
  SMTP_STOP,        /* do nothing state, stops the state machine */
  SMTP_SERVERGREET, /* waiting for the initial greeting immediately after
        ...
```

[↑ Back to docs](smtp_h_docs.md)

### `int`

```
  struct curl_slist *rcpt; /* Recipient list */
  int rcpt_last_error;     /* The last error received for RCPT TO command */
  size_t eob;            ...
```

[↑ Back to docs](smtp_h_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smtp_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](smtp_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](smtp_h_docs.md)

### `last`

```
  struct curl_slist *rcpt; /* Recipient list */
  int rcpt_last_error;     /* The last error received for RCPT TO command */
  size_t eob;            ...
```

[↑ Back to docs](smtp_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smtp_h_docs.md)

### `list`

```
  char *custom;            /* Custom Request */
  struct curl_slist *rcpt; /* Recipient list */
  int rcpt_last_error;     /* The last error received ...
```

[↑ Back to docs](smtp_h_docs.md)


## M

### `MAIL`

```
  SMTP_COMMAND,     /* VRFY, EXPN, NOOP, RSET and HELP */
  SMTP_MAIL,        /* MAIL FROM */
  SMTP_RCPT,        /* RCPT TO */
```

[↑ Back to docs](smtp_h_docs.md)

### `machine`

```
typedef enum {
  SMTP_STOP,        /* do nothing state, stops the state machine */
  SMTP_SERVERGREET, /* waiting for the initial greeting immediately...
```

[↑ Back to docs](smtp_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smtp_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smtp_h_docs.md)

### `mode`

```
  SMTP_UPGRADETLS,  /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
  SMTP_AUTH,
```

[↑ Back to docs](smtp_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smtp_h_docs.md)

### `multi`

```
  SMTP_UPGRADETLS,  /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
  SMTP_AUTH,
```

[↑ Back to docs](smtp_h_docs.md)

### `must`

```
/* This SMTP struct is used in the Curl_easy. All SMTP data that is
   connection-oriented must be in smtp_conn to properly deal with the fact that
  ...
```

[↑ Back to docs](smtp_h_docs.md)


## N

### `NOOP`

```
  SMTP_AUTH,
  SMTP_COMMAND,     /* VRFY, EXPN, NOOP, RSET and HELP */
  SMTP_MAIL,        /* MAIL FROM */
```

[↑ Back to docs](smtp_h_docs.md)

### `Number`

```
  int rcpt_last_error;     /* The last error received for RCPT TO command */
  size_t eob;              /* Number of bytes of the EOB (End Of Body) th...
```

[↑ Back to docs](smtp_h_docs.md)

### `name`

```
  smtpstate state;         /* Always use smtp.c:state() to change state! */
  char *domain;            /* Client address/name to send in the EHLO */
 ...
```

[↑ Back to docs](smtp_h_docs.md)

### `never`

```
  SMTP_QUIT,
  SMTP_LAST         /* never used */
} smtpstate;
```

[↑ Back to docs](smtp_h_docs.md)

### `nothing`

```
typedef enum {
  SMTP_STOP,        /* do nothing state, stops the state machine */
  SMTP_SERVERGREET, /* waiting for the initial greeting immediately...
```

[↑ Back to docs](smtp_h_docs.md)

### `number`

```
  BIT(rcpt_had_ok);        /* Whether any of RCPT TO commands (depends on
                              total number of recipients) succeeded so far *...
```

[↑ Back to docs](smtp_h_docs.md)


## O

### `only`

```
  SMTP_UPGRADETLS,  /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
  SMTP_AUTH,
```

[↑ Back to docs](smtp_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smtp_h_docs.md)

### `oriented`

```
/* This SMTP struct is used in the Curl_easy. All SMTP data that is
   connection-oriented must be in smtp_conn to properly deal with the fact that
  ...
```

[↑ Back to docs](smtp_h_docs.md)

### `over`

```
  char *domain;            /* Client address/name to send in the EHLO */
  BIT(ssldone);            /* Is connect() over SSL done? */
  BIT(tls_suppor...
```

[↑ Back to docs](smtp_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](smtp_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smtp_h_docs.md)

### `perhaps`

```
   connection-oriented must be in smtp_conn to properly deal with the fact that
   perhaps the Curl_easy is changed between the times the connection i...
```

[↑ Back to docs](smtp_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](smtp_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](smtp_h_docs.md)

### `pingpong`

```

#include "pingpong.h"
#include "curl_sasl.h"
```

[↑ Back to docs](smtp_h_docs.md)

### `present`

```
                              total number of recipients) succeeded so far */
  BIT(trailing_crlf);      /* Specifies if the trailing CRLF is present ...
```

[↑ Back to docs](smtp_h_docs.md)

### `properly`

```
/* This SMTP struct is used in the Curl_easy. All SMTP data that is
   connection-oriented must be in smtp_conn to properly deal with the fact that
  ...
```

[↑ Back to docs](smtp_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smtp_h_docs.md)


## R

### `RCPT`

```
  SMTP_MAIL,        /* MAIL FROM */
  SMTP_RCPT,        /* RCPT TO */
  SMTP_DATA,
```

[↑ Back to docs](smtp_h_docs.md)

### `RFC`

```
  BIT(size_supported);     /* If server supports SIZE extension according to
                              RFC 1870 */
  BIT(utf8_supported);     /* I...
```

[↑ Back to docs](smtp_h_docs.md)

### `RSET`

```
  SMTP_AUTH,
  SMTP_COMMAND,     /* VRFY, EXPN, NOOP, RSET and HELP */
  SMTP_MAIL,        /* MAIL FROM */
```

[↑ Back to docs](smtp_h_docs.md)

### `Recipient`

```
  char *custom;            /* Custom Request */
  struct curl_slist *rcpt; /* Recipient list */
  int rcpt_last_error;     /* The last error received ...
```

[↑ Back to docs](smtp_h_docs.md)

### `Request`

```
  curl_pp_transfer transfer;
  char *custom;            /* Custom Request */
  struct curl_slist *rcpt; /* Recipient list */
```

[↑ Back to docs](smtp_h_docs.md)

### `rcpt`

```
  char *custom;            /* Custom Request */
  struct curl_slist *rcpt; /* Recipient list */
  int rcpt_last_error;     /* The last error received ...
```

[↑ Back to docs](smtp_h_docs.md)

### `rcpt_had_ok`

```
                              have been received so far */
  BIT(rcpt_had_ok);        /* Whether any of RCPT TO commands (depends on
                 ...
```

[↑ Back to docs](smtp_h_docs.md)

### `rcpt_last_error`

```
  struct curl_slist *rcpt; /* Recipient list */
  int rcpt_last_error;     /* The last error received for RCPT TO command */
  size_t eob;            ...
```

[↑ Back to docs](smtp_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smtp_h_docs.md)

### `recipients`

```
  BIT(rcpt_had_ok);        /* Whether any of RCPT TO commands (depends on
                              total number of recipients) succeeded so far *...
```

[↑ Back to docs](smtp_h_docs.md)

### `related`

```
  struct pingpong pp;
  struct SASL sasl;        /* SASL-related storage */
  smtpstate state;         /* Always use smtp.c:state() to change state! *...
```

[↑ Back to docs](smtp_h_docs.md)


## S

### `SASL`

```
  struct pingpong pp;
  struct SASL sasl;        /* SASL-related storage */
  smtpstate state;         /* Always use smtp.c:state() to change state! *...
```

[↑ Back to docs](smtp_h_docs.md)

### `SIZE`

```
  BIT(tls_supported);      /* StartTLS capability supported by server */
  BIT(size_supported);     /* If server supports SIZE extension according to
...
```

[↑ Back to docs](smtp_h_docs.md)

### `SMTP`

```
#ifndef HEADER_CURL_SMTP_H
#define HEADER_CURL_SMTP_H
```

[↑ Back to docs](smtp_h_docs.md)

### `SMTPUTF8`

```
                              RFC 1870 */
  BIT(utf8_supported);     /* If server supports SMTPUTF8 extension according
                              ...
```

[↑ Back to docs](smtp_h_docs.md)

### `SMTP_AUTH`

```
                       (multi mode only) */
  SMTP_AUTH,
  SMTP_COMMAND,     /* VRFY, EXPN, NOOP, RSET and HELP */
```

[↑ Back to docs](smtp_h_docs.md)

### `SMTP_COMMAND`

```
  SMTP_AUTH,
  SMTP_COMMAND,     /* VRFY, EXPN, NOOP, RSET and HELP */
  SMTP_MAIL,        /* MAIL FROM */
```

[↑ Back to docs](smtp_h_docs.md)

### `SMTP_DATA`

```
  SMTP_RCPT,        /* RCPT TO */
  SMTP_DATA,
  SMTP_POSTDATA,
```

[↑ Back to docs](smtp_h_docs.md)

### `SMTP_EHLO`

```
                       a connect */
  SMTP_EHLO,
  SMTP_HELO,
```

[↑ Back to docs](smtp_h_docs.md)

### `SMTP_HELO`

```
  SMTP_EHLO,
  SMTP_HELO,
  SMTP_STARTTLS,
```

[↑ Back to docs](smtp_h_docs.md)

### `SMTP_LAST`

```
  SMTP_QUIT,
  SMTP_LAST         /* never used */
} smtpstate;
```

[↑ Back to docs](smtp_h_docs.md)

### `SMTP_MAIL`

```
  SMTP_COMMAND,     /* VRFY, EXPN, NOOP, RSET and HELP */
  SMTP_MAIL,        /* MAIL FROM */
  SMTP_RCPT,        /* RCPT TO */
```

[↑ Back to docs](smtp_h_docs.md)

### `SMTP_POSTDATA`

```
  SMTP_DATA,
  SMTP_POSTDATA,
  SMTP_QUIT,
```

[↑ Back to docs](smtp_h_docs.md)

### `SMTP_QUIT`

```
  SMTP_POSTDATA,
  SMTP_QUIT,
  SMTP_LAST         /* never used */
```

[↑ Back to docs](smtp_h_docs.md)

### `SMTP_RCPT`

```
  SMTP_MAIL,        /* MAIL FROM */
  SMTP_RCPT,        /* RCPT TO */
  SMTP_DATA,
```

[↑ Back to docs](smtp_h_docs.md)

### `SMTP_SERVERGREET`

```
  SMTP_STOP,        /* do nothing state, stops the state machine */
  SMTP_SERVERGREET, /* waiting for the initial greeting immediately after
        ...
```

[↑ Back to docs](smtp_h_docs.md)

### `SMTP_STARTTLS`

```
  SMTP_HELO,
  SMTP_STARTTLS,
  SMTP_UPGRADETLS,  /* asynchronously upgrade the connection to SSL/TLS
```

[↑ Back to docs](smtp_h_docs.md)

### `SMTP_STOP`

```
typedef enum {
  SMTP_STOP,        /* do nothing state, stops the state machine */
  SMTP_SERVERGREET, /* waiting for the initial greeting immediately...
```

[↑ Back to docs](smtp_h_docs.md)

### `SMTP_UPGRADETLS`

```
  SMTP_STARTTLS,
  SMTP_UPGRADETLS,  /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
```

[↑ Back to docs](smtp_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](smtp_h_docs.md)

### `SSL`

```
  SMTP_STARTTLS,
  SMTP_UPGRADETLS,  /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
```

[↑ Back to docs](smtp_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](smtp_h_docs.md)

### `Specifies`

```
                              total number of recipients) succeeded so far */
  BIT(trailing_crlf);      /* Specifies if the trailing CRLF is present ...
```

[↑ Back to docs](smtp_h_docs.md)

### `StartTLS`

```
  BIT(ssldone);            /* Is connect() over SSL done? */
  BIT(tls_supported);      /* StartTLS capability supported by server */
  BIT(size_suppo...
```

[↑ Back to docs](smtp_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](smtp_h_docs.md)

### `sasl`

```
#include "pingpong.h"
#include "curl_sasl.h"

```

[↑ Back to docs](smtp_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smtp_h_docs.md)

### `send`

```
  smtpstate state;         /* Always use smtp.c:state() to change state! */
  char *domain;            /* Client address/name to send in the EHLO */
 ...
```

[↑ Back to docs](smtp_h_docs.md)

### `server`

```
  BIT(ssldone);            /* Is connect() over SSL done? */
  BIT(tls_supported);      /* StartTLS capability supported by server */
  BIT(size_suppo...
```

[↑ Back to docs](smtp_h_docs.md)

### `setup`

```
/****************************************************************************
 * SMTP unique setup
 **************************************************...
```

[↑ Back to docs](smtp_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smtp_h_docs.md)

### `size_supported`

```
  BIT(tls_supported);      /* StartTLS capability supported by server */
  BIT(size_supported);     /* If server supports SIZE extension according to
...
```

[↑ Back to docs](smtp_h_docs.md)

### `size_t`

```
  int rcpt_last_error;     /* The last error received for RCPT TO command */
  size_t eob;              /* Number of bytes of the EOB (End Of Body) th...
```

[↑ Back to docs](smtp_h_docs.md)

### `smtp`

```
  SMTP_LAST         /* never used */
} smtpstate;

```

[↑ Back to docs](smtp_h_docs.md)

### `smtp_conn`

```
/* This SMTP struct is used in the Curl_easy. All SMTP data that is
   connection-oriented must be in smtp_conn to properly deal with the fact that
  ...
```

[↑ Back to docs](smtp_h_docs.md)

### `smtpstate`

```
  SMTP_LAST         /* never used */
} smtpstate;

```

[↑ Back to docs](smtp_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smtp_h_docs.md)

### `ssldone`

```
  char *domain;            /* Client address/name to send in the EHLO */
  BIT(ssldone);            /* Is connect() over SSL done? */
  BIT(tls_suppor...
```

[↑ Back to docs](smtp_h_docs.md)

### `state`

```
typedef enum {
  SMTP_STOP,        /* do nothing state, stops the state machine */
  SMTP_SERVERGREET, /* waiting for the initial greeting immediately...
```

[↑ Back to docs](smtp_h_docs.md)

### `stops`

```
typedef enum {
  SMTP_STOP,        /* do nothing state, stops the state machine */
  SMTP_SERVERGREET, /* waiting for the initial greeting immediately...
```

[↑ Back to docs](smtp_h_docs.md)

### `storage`

```
  struct pingpong pp;
  struct SASL sasl;        /* SASL-related storage */
  smtpstate state;         /* Always use smtp.c:state() to change state! *...
```

[↑ Back to docs](smtp_h_docs.md)

### `struct`

```

/* This SMTP struct is used in the Curl_easy. All SMTP data that is
   connection-oriented must be in smtp_conn to properly deal with the fact that
```

[↑ Back to docs](smtp_h_docs.md)

### `succeeded`

```
  BIT(rcpt_had_ok);        /* Whether any of RCPT TO commands (depends on
                              total number of recipients) succeeded so far *...
```

[↑ Back to docs](smtp_h_docs.md)

### `supported`

```
  BIT(ssldone);            /* Is connect() over SSL done? */
  BIT(tls_supported);      /* StartTLS capability supported by server */
  BIT(size_suppo...
```

[↑ Back to docs](smtp_h_docs.md)

### `supports`

```
  BIT(tls_supported);      /* StartTLS capability supported by server */
  BIT(size_supported);     /* If server supports SIZE extension according to
...
```

[↑ Back to docs](smtp_h_docs.md)


## T

### `TLS`

```
  SMTP_HELO,
  SMTP_STARTTLS,
  SMTP_UPGRADETLS,  /* asynchronously upgrade the connection to SSL/TLS
```

[↑ Back to docs](smtp_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smtp_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smtp_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smtp_h_docs.md)

### `that`

```

/* This SMTP struct is used in the Curl_easy. All SMTP data that is
   connection-oriented must be in smtp_conn to properly deal with the fact that
```

[↑ Back to docs](smtp_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smtp_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smtp_h_docs.md)

### `times`

```
   connection-oriented must be in smtp_conn to properly deal with the fact that
   perhaps the Curl_easy is changed between the times the connection i...
```

[↑ Back to docs](smtp_h_docs.md)

### `tls_supported`

```
  BIT(ssldone);            /* Is connect() over SSL done? */
  BIT(tls_supported);      /* StartTLS capability supported by server */
  BIT(size_suppo...
```

[↑ Back to docs](smtp_h_docs.md)

### `total`

```
  BIT(rcpt_had_ok);        /* Whether any of RCPT TO commands (depends on
                              total number of recipients) succeeded so far *...
```

[↑ Back to docs](smtp_h_docs.md)

### `trailing`

```
                              total number of recipients) succeeded so far */
  BIT(trailing_crlf);      /* Specifies if the trailing CRLF is present ...
```

[↑ Back to docs](smtp_h_docs.md)

### `trailing_crlf`

```
                              total number of recipients) succeeded so far */
  BIT(trailing_crlf);      /* Specifies if the trailing CRLF is present ...
```

[↑ Back to docs](smtp_h_docs.md)

### `transfer`

```
struct SMTP {
  curl_pp_transfer transfer;
  char *custom;            /* Custom Request */
```

[↑ Back to docs](smtp_h_docs.md)

### `typedef`

```
 ***************************************************************************/
typedef enum {
  SMTP_STOP,        /* do nothing state, stops the state ...
```

[↑ Back to docs](smtp_h_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](smtp_h_docs.md)

### `unique`

```
/****************************************************************************
 * SMTP unique setup
 **************************************************...
```

[↑ Back to docs](smtp_h_docs.md)

### `upgrade`

```
  SMTP_STARTTLS,
  SMTP_UPGRADETLS,  /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
```

[↑ Back to docs](smtp_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smtp_h_docs.md)

### `used`

```
  SMTP_QUIT,
  SMTP_LAST         /* never used */
} smtpstate;
```

[↑ Back to docs](smtp_h_docs.md)

### `utf8_supported`

```
                              RFC 1870 */
  BIT(utf8_supported);     /* If server supports SMTPUTF8 extension according
                              ...
```

[↑ Back to docs](smtp_h_docs.md)


## V

### `VRFY`

```
  SMTP_AUTH,
  SMTP_COMMAND,     /* VRFY, EXPN, NOOP, RSET and HELP */
  SMTP_MAIL,        /* MAIL FROM */
```

[↑ Back to docs](smtp_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](smtp_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](smtp_h_docs.md)

### `Whether`

```
                              have been received so far */
  BIT(rcpt_had_ok);        /* Whether any of RCPT TO commands (depends on
                 ...
```

[↑ Back to docs](smtp_h_docs.md)

### `waiting`

```
  SMTP_STOP,        /* do nothing state, stops the state machine */
  SMTP_SERVERGREET, /* waiting for the initial greeting immediately after
        ...
```

[↑ Back to docs](smtp_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smtp_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](smtp_h_docs.md)

### `with`

```
/* This SMTP struct is used in the Curl_easy. All SMTP data that is
   connection-oriented must be in smtp_conn to properly deal with the fact that
  ...
```

[↑ Back to docs](smtp_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smtp_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smtp_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
