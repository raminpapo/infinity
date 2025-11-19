# Keywords Index: imap.h

**Source:** `third_party/curl/lib/imap.h`
**Total Keywords:** 214

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](imap_h_docs.md)

### `All`

```

/* This IMAP struct is used in the Curl_easy. All IMAP data that is
   connection-oriented must be in imap_conn to properly deal with the fact that
```

[↑ Back to docs](imap_h_docs.md)

### `Always`

```
  char *mailbox_uidvalidity;  /* UIDVALIDITY parsed from select response */
  imapstate state;            /* Always use imap.c:state() to change state...
```

[↑ Back to docs](imap_h_docs.md)

### `Authentication`

```

/* Authentication type flags */
#define IMAP_TYPE_CLEARTEXT (1 << 0)
```

[↑ Back to docs](imap_h_docs.md)

### `after`

```
  IMAP_STOP,         /* do nothing state, stops the state machine */
  IMAP_SERVERGREET,  /* waiting for the initial greeting immediately after
      ...
```

[↑ Back to docs](imap_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](imap_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](imap_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](imap_h_docs.md)

### `asynchronously`

```
  IMAP_STARTTLS,
  IMAP_UPGRADETLS,   /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
```

[↑ Back to docs](imap_h_docs.md)

### `authentication`

```
  char resptag[5];            /* Response tag to wait for */
  unsigned char preftype;     /* Preferred authentication type */
  unsigned char cmdid; ...
```

[↑ Back to docs](imap_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](imap_h_docs.md)


## B

### `BIT`

```
  unsigned char cmdid;        /* Last used command ID */
  BIT(ssldone);               /* Is connect() over SSL done? */
  BIT(preauth);              ...
```

[↑ Back to docs](imap_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](imap_h_docs.md)

### `between`

```
   connection-oriented must be in imap_conn to properly deal with the fact that
   perhaps the Curl_easy is changed between the times the connection i...
```

[↑ Back to docs](imap_h_docs.md)

### `box`

```
  curl_pp_transfer transfer;
  char *mailbox;          /* Mailbox to select */
  char *uidvalidity;      /* UIDVALIDITY to check in select */
```

[↑ Back to docs](imap_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](imap_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](imap_h_docs.md)

### `Curl_easy`

```

/* This IMAP struct is used in the Curl_easy. All IMAP data that is
   connection-oriented must be in imap_conn to properly deal with the fact that
```

[↑ Back to docs](imap_h_docs.md)

### `Curl_handler`

```

extern const struct Curl_handler Curl_handler_imap;
extern const struct Curl_handler Curl_handler_imaps;
```

[↑ Back to docs](imap_h_docs.md)

### `Curl_handler_imap`

```

extern const struct Curl_handler Curl_handler_imap;
extern const struct Curl_handler Curl_handler_imaps;
```

[↑ Back to docs](imap_h_docs.md)

### `Curl_handler_imaps`

```
extern const struct Curl_handler Curl_handler_imap;
extern const struct Curl_handler Curl_handler_imaps;

```

[↑ Back to docs](imap_h_docs.md)

### `Custom`

```
  char *query;            /* Query to search for */
  char *custom;           /* Custom request */
  char *custom_params;    /* Parameters for the cus...
```

[↑ Back to docs](imap_h_docs.md)

### `capability`

```
  BIT(preauth);               /* Is this connection PREAUTH? */
  BIT(tls_supported);         /* StartTLS capability supported by server */
  BIT(logi...
```

[↑ Back to docs](imap_h_docs.md)

### `change`

```
   connection-oriented must be in imap_conn to properly deal with the fact that
   perhaps the Curl_easy is changed between the times the connection i...
```

[↑ Back to docs](imap_h_docs.md)

### `changed`

```
   connection-oriented must be in imap_conn to properly deal with the fact that
   perhaps the Curl_easy is changed between the times the connection i...
```

[↑ Back to docs](imap_h_docs.md)

### `char`

```
  curl_pp_transfer transfer;
  char *mailbox;          /* Mailbox to select */
  char *uidvalidity;      /* UIDVALIDITY to check in select */
```

[↑ Back to docs](imap_h_docs.md)

### `check`

```
  char *mailbox;          /* Mailbox to select */
  char *uidvalidity;      /* UIDVALIDITY to check in select */
  char *uid;              /* Message ...
```

[↑ Back to docs](imap_h_docs.md)

### `cmdid`

```
  unsigned char preftype;     /* Preferred authentication type */
  unsigned char cmdid;        /* Last used command ID */
  BIT(ssldone);            ...
```

[↑ Back to docs](imap_h_docs.md)

### `command`

```
  struct SASL sasl;           /* SASL-related parameters */
  struct dynbuf dyn;          /* for the IMAP commands */
  char *mailbox;              /*...
```

[↑ Back to docs](imap_h_docs.md)

### `commands`

```
  struct SASL sasl;           /* SASL-related parameters */
  struct dynbuf dyn;          /* for the IMAP commands */
  char *mailbox;              /*...
```

[↑ Back to docs](imap_h_docs.md)

### `connect`

```
  IMAP_SERVERGREET,  /* waiting for the initial greeting immediately after
                        a connect */
  IMAP_CAPABILITY,
```

[↑ Back to docs](imap_h_docs.md)

### `connectdata`

```

/* imap_conn is used for struct connection-oriented data in the connectdata
   struct */
```

[↑ Back to docs](imap_h_docs.md)

### `connection`

```
  IMAP_STARTTLS,
  IMAP_UPGRADETLS,   /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
```

[↑ Back to docs](imap_h_docs.md)

### `const`

```

extern const struct Curl_handler Curl_handler_imap;
extern const struct Curl_handler Curl_handler_imaps;
```

[↑ Back to docs](imap_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](imap_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](imap_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](imap_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](imap_h_docs.md)

### `curl_pp_transfer`

```
struct IMAP {
  curl_pp_transfer transfer;
  char *mailbox;          /* Mailbox to select */
```

[↑ Back to docs](imap_h_docs.md)

### `curl_sasl`

```
#include "pingpong.h"
#include "curl_sasl.h"

```

[↑ Back to docs](imap_h_docs.md)

### `custom`

```
  char *query;            /* Query to search for */
  char *custom;           /* Custom request */
  char *custom_params;    /* Parameters for the cus...
```

[↑ Back to docs](imap_h_docs.md)

### `custom_params`

```
  char *custom;           /* Custom request */
  char *custom_params;    /* Parameters for the custom request */
};
```

[↑ Back to docs](imap_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](imap_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](imap_h_docs.md)

### `data`

```

/* This IMAP struct is used in the Curl_easy. All IMAP data that is
   connection-oriented must be in imap_conn to properly deal with the fact that
```

[↑ Back to docs](imap_h_docs.md)

### `deal`

```
/* This IMAP struct is used in the Curl_easy. All IMAP data that is
   connection-oriented must be in imap_conn to properly deal with the fact that
  ...
```

[↑ Back to docs](imap_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_IMAP_H
#define HEADER_CURL_IMAP_H
/***************************************************************************
```

[↑ Back to docs](imap_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](imap_h_docs.md)

### `disabled`

```
  BIT(tls_supported);         /* StartTLS capability supported by server */
  BIT(login_disabled);        /* LOGIN command disabled by server */
  BIT...
```

[↑ Back to docs](imap_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](imap_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](imap_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](imap_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](imap_h_docs.md)

### `done`

```
  unsigned char cmdid;        /* Last used command ID */
  BIT(ssldone);               /* Is connect() over SSL done? */
  BIT(preauth);              ...
```

[↑ Back to docs](imap_h_docs.md)

### `dyn`

```
  struct SASL sasl;           /* SASL-related parameters */
  struct dynbuf dyn;          /* for the IMAP commands */
  char *mailbox;              /*...
```

[↑ Back to docs](imap_h_docs.md)

### `dynbuf`

```
  struct SASL sasl;           /* SASL-related parameters */
  struct dynbuf dyn;          /* for the IMAP commands */
  char *mailbox;              /*...
```

[↑ Back to docs](imap_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](imap_h_docs.md)

### `endif`

```

#endif /* HEADER_CURL_IMAP_H */

```

[↑ Back to docs](imap_h_docs.md)

### `enum`

```
 ***************************************************************************/
typedef enum {
  IMAP_STOP,         /* do nothing state, stops the state...
```

[↑ Back to docs](imap_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](imap_h_docs.md)

### `extern`

```

extern const struct Curl_handler Curl_handler_imap;
extern const struct Curl_handler Curl_handler_imaps;
```

[↑ Back to docs](imap_h_docs.md)


## F

### `fact`

```
/* This IMAP struct is used in the Curl_easy. All IMAP data that is
   connection-oriented must be in imap_conn to properly deal with the fact that
  ...
```

[↑ Back to docs](imap_h_docs.md)

### `fetch`

```
  char *uidvalidity;      /* UIDVALIDITY to check in select */
  char *uid;              /* Message UID to fetch */
  char *mindex;           /* Index...
```

[↑ Back to docs](imap_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](imap_h_docs.md)

### `flags`

```

/* Authentication type flags */
#define IMAP_TYPE_CLEARTEXT (1 << 0)
```

[↑ Back to docs](imap_h_docs.md)

### `for`

```
  IMAP_STOP,         /* do nothing state, stops the state machine */
  IMAP_SERVERGREET,  /* waiting for the initial greeting immediately after
      ...
```

[↑ Back to docs](imap_h_docs.md)

### `from`

```
  char *mailbox;              /* The last selected mailbox */
  char *mailbox_uidvalidity;  /* UIDVALIDITY parsed from select response */
  imapstate ...
```

[↑ Back to docs](imap_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](imap_h_docs.md)


## G

### `greeting`

```
  IMAP_STOP,         /* do nothing state, stops the state machine */
  IMAP_SERVERGREET,  /* waiting for the initial greeting immediately after
      ...
```

[↑ Back to docs](imap_h_docs.md)


## H

### `HEADER_CURL_IMAP_H`

```
#ifndef HEADER_CURL_IMAP_H
#define HEADER_CURL_IMAP_H
```

[↑ Back to docs](imap_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](imap_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](imap_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](imap_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](imap_h_docs.md)


## I

### `IMAP`

```
#ifndef HEADER_CURL_IMAP_H
#define HEADER_CURL_IMAP_H
```

[↑ Back to docs](imap_h_docs.md)

### `IMAP_APPEND`

```
  IMAP_FETCH_FINAL,
  IMAP_APPEND,
  IMAP_APPEND_FINAL,
```

[↑ Back to docs](imap_h_docs.md)

### `IMAP_APPEND_FINAL`

```
  IMAP_APPEND,
  IMAP_APPEND_FINAL,
  IMAP_SEARCH,
```

[↑ Back to docs](imap_h_docs.md)

### `IMAP_AUTHENTICATE`

```
                       (multi mode only) */
  IMAP_AUTHENTICATE,
  IMAP_LOGIN,
```

[↑ Back to docs](imap_h_docs.md)

### `IMAP_CAPABILITY`

```
                        a connect */
  IMAP_CAPABILITY,
  IMAP_STARTTLS,
```

[↑ Back to docs](imap_h_docs.md)

### `IMAP_FETCH`

```
  IMAP_SELECT,
  IMAP_FETCH,
  IMAP_FETCH_FINAL,
```

[↑ Back to docs](imap_h_docs.md)

### `IMAP_FETCH_FINAL`

```
  IMAP_FETCH,
  IMAP_FETCH_FINAL,
  IMAP_APPEND,
```

[↑ Back to docs](imap_h_docs.md)

### `IMAP_LAST`

```
  IMAP_LOGOUT,
  IMAP_LAST          /* never used */
} imapstate;
```

[↑ Back to docs](imap_h_docs.md)

### `IMAP_LIST`

```
  IMAP_LOGIN,
  IMAP_LIST,
  IMAP_SELECT,
```

[↑ Back to docs](imap_h_docs.md)

### `IMAP_LOGIN`

```
  IMAP_AUTHENTICATE,
  IMAP_LOGIN,
  IMAP_LIST,
```

[↑ Back to docs](imap_h_docs.md)

### `IMAP_LOGOUT`

```
  IMAP_SEARCH,
  IMAP_LOGOUT,
  IMAP_LAST          /* never used */
```

[↑ Back to docs](imap_h_docs.md)

### `IMAP_SEARCH`

```
  IMAP_APPEND_FINAL,
  IMAP_SEARCH,
  IMAP_LOGOUT,
```

[↑ Back to docs](imap_h_docs.md)

### `IMAP_SELECT`

```
  IMAP_LIST,
  IMAP_SELECT,
  IMAP_FETCH,
```

[↑ Back to docs](imap_h_docs.md)

### `IMAP_SERVERGREET`

```
  IMAP_STOP,         /* do nothing state, stops the state machine */
  IMAP_SERVERGREET,  /* waiting for the initial greeting immediately after
      ...
```

[↑ Back to docs](imap_h_docs.md)

### `IMAP_STARTTLS`

```
  IMAP_CAPABILITY,
  IMAP_STARTTLS,
  IMAP_UPGRADETLS,   /* asynchronously upgrade the connection to SSL/TLS
```

[↑ Back to docs](imap_h_docs.md)

### `IMAP_STOP`

```
typedef enum {
  IMAP_STOP,         /* do nothing state, stops the state machine */
  IMAP_SERVERGREET,  /* waiting for the initial greeting immediate...
```

[↑ Back to docs](imap_h_docs.md)

### `IMAP_TYPE_ANY`

```
#define IMAP_TYPE_NONE      0
#define IMAP_TYPE_ANY       (IMAP_TYPE_CLEARTEXT|IMAP_TYPE_SASL)

```

[↑ Back to docs](imap_h_docs.md)

### `IMAP_TYPE_CLEARTEXT`

```
/* Authentication type flags */
#define IMAP_TYPE_CLEARTEXT (1 << 0)
#define IMAP_TYPE_SASL      (1 << 1)
```

[↑ Back to docs](imap_h_docs.md)

### `IMAP_TYPE_NONE`

```
/* Authentication type values */
#define IMAP_TYPE_NONE      0
#define IMAP_TYPE_ANY       (IMAP_TYPE_CLEARTEXT|IMAP_TYPE_SASL)
```

[↑ Back to docs](imap_h_docs.md)

### `IMAP_TYPE_SASL`

```
#define IMAP_TYPE_CLEARTEXT (1 << 0)
#define IMAP_TYPE_SASL      (1 << 1)

```

[↑ Back to docs](imap_h_docs.md)

### `IMAP_UPGRADETLS`

```
  IMAP_STARTTLS,
  IMAP_UPGRADETLS,   /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
```

[↑ Back to docs](imap_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](imap_h_docs.md)

### `Index`

```
  char *uid;              /* Message UID to fetch */
  char *mindex;           /* Index in mail box of mail to fetch */
  char *section;          /* M...
```

[↑ Back to docs](imap_h_docs.md)

### `Initial`

```
  BIT(login_disabled);        /* LOGIN command disabled by server */
  BIT(ir_supported);          /* Initial response supported by server */
};
```

[↑ Back to docs](imap_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_IMAP_H
#define HEADER_CURL_IMAP_H
```

[↑ Back to docs](imap_h_docs.md)

### `imap`

```
  IMAP_LAST          /* never used */
} imapstate;

```

[↑ Back to docs](imap_h_docs.md)

### `imap_conn`

```
/* This IMAP struct is used in the Curl_easy. All IMAP data that is
   connection-oriented must be in imap_conn to properly deal with the fact that
  ...
```

[↑ Back to docs](imap_h_docs.md)

### `imapstate`

```
  IMAP_LAST          /* never used */
} imapstate;

```

[↑ Back to docs](imap_h_docs.md)

### `immediately`

```
  IMAP_STOP,         /* do nothing state, stops the state machine */
  IMAP_SERVERGREET,  /* waiting for the initial greeting immediately after
      ...
```

[↑ Back to docs](imap_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](imap_h_docs.md)

### `include`

```

#include "pingpong.h"
#include "curl_sasl.h"
```

[↑ Back to docs](imap_h_docs.md)

### `initial`

```
  IMAP_STOP,         /* do nothing state, stops the state machine */
  IMAP_SERVERGREET,  /* waiting for the initial greeting immediately after
      ...
```

[↑ Back to docs](imap_h_docs.md)

### `ir_supported`

```
  BIT(login_disabled);        /* LOGIN command disabled by server */
  BIT(ir_supported);          /* Initial response supported by server */
};
```

[↑ Back to docs](imap_h_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](imap_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](imap_h_docs.md)


## L

### `LOGIN`

```
  IMAP_AUTHENTICATE,
  IMAP_LOGIN,
  IMAP_LIST,
```

[↑ Back to docs](imap_h_docs.md)

### `Last`

```
  unsigned char preftype;     /* Preferred authentication type */
  unsigned char cmdid;        /* Last used command ID */
  BIT(ssldone);            ...
```

[↑ Back to docs](imap_h_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](imap_h_docs.md)

### `last`

```
  struct dynbuf dyn;          /* for the IMAP commands */
  char *mailbox;              /* The last selected mailbox */
  char *mailbox_uidvalidity;  ...
```

[↑ Back to docs](imap_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](imap_h_docs.md)

### `login_disabled`

```
  BIT(tls_supported);         /* StartTLS capability supported by server */
  BIT(login_disabled);        /* LOGIN command disabled by server */
  BIT...
```

[↑ Back to docs](imap_h_docs.md)


## M

### `Mailbox`

```
  curl_pp_transfer transfer;
  char *mailbox;          /* Mailbox to select */
  char *uidvalidity;      /* UIDVALIDITY to check in select */
```

[↑ Back to docs](imap_h_docs.md)

### `Message`

```
  char *uidvalidity;      /* UIDVALIDITY to check in select */
  char *uid;              /* Message UID to fetch */
  char *mindex;           /* Index...
```

[↑ Back to docs](imap_h_docs.md)

### `machine`

```
typedef enum {
  IMAP_STOP,         /* do nothing state, stops the state machine */
  IMAP_SERVERGREET,  /* waiting for the initial greeting immediate...
```

[↑ Back to docs](imap_h_docs.md)

### `mail`

```
  curl_pp_transfer transfer;
  char *mailbox;          /* Mailbox to select */
  char *uidvalidity;      /* UIDVALIDITY to check in select */
```

[↑ Back to docs](imap_h_docs.md)

### `mailbox`

```
  curl_pp_transfer transfer;
  char *mailbox;          /* Mailbox to select */
  char *uidvalidity;      /* UIDVALIDITY to check in select */
```

[↑ Back to docs](imap_h_docs.md)

### `mailbox_uidvalidity`

```
  char *mailbox;              /* The last selected mailbox */
  char *mailbox_uidvalidity;  /* UIDVALIDITY parsed from select response */
  imapstate ...
```

[↑ Back to docs](imap_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](imap_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](imap_h_docs.md)

### `mindex`

```
  char *uid;              /* Message UID to fetch */
  char *mindex;           /* Index in mail box of mail to fetch */
  char *section;          /* M...
```

[↑ Back to docs](imap_h_docs.md)

### `mode`

```
  IMAP_UPGRADETLS,   /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
  IMAP_AUTHENTICATE,
```

[↑ Back to docs](imap_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](imap_h_docs.md)

### `multi`

```
  IMAP_UPGRADETLS,   /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
  IMAP_AUTHENTICATE,
```

[↑ Back to docs](imap_h_docs.md)

### `must`

```
/* This IMAP struct is used in the Curl_easy. All IMAP data that is
   connection-oriented must be in imap_conn to properly deal with the fact that
  ...
```

[↑ Back to docs](imap_h_docs.md)


## N

### `never`

```
  IMAP_LOGOUT,
  IMAP_LAST          /* never used */
} imapstate;
```

[↑ Back to docs](imap_h_docs.md)

### `nothing`

```
typedef enum {
  IMAP_STOP,         /* do nothing state, stops the state machine */
  IMAP_SERVERGREET,  /* waiting for the initial greeting immediate...
```

[↑ Back to docs](imap_h_docs.md)


## O

### `only`

```
  IMAP_UPGRADETLS,   /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
  IMAP_AUTHENTICATE,
```

[↑ Back to docs](imap_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](imap_h_docs.md)

### `oriented`

```
/* This IMAP struct is used in the Curl_easy. All IMAP data that is
   connection-oriented must be in imap_conn to properly deal with the fact that
  ...
```

[↑ Back to docs](imap_h_docs.md)

### `over`

```
  unsigned char cmdid;        /* Last used command ID */
  BIT(ssldone);               /* Is connect() over SSL done? */
  BIT(preauth);              ...
```

[↑ Back to docs](imap_h_docs.md)


## P

### `PARTIAL`

```
  char *section;          /* Message SECTION to fetch */
  char *partial;          /* Message PARTIAL to fetch */
  char *query;            /* Query t...
```

[↑ Back to docs](imap_h_docs.md)

### `PREAUTH`

```
  BIT(ssldone);               /* Is connect() over SSL done? */
  BIT(preauth);               /* Is this connection PREAUTH? */
  BIT(tls_supported); ...
```

[↑ Back to docs](imap_h_docs.md)

### `Parameters`

```
  char *custom;           /* Custom request */
  char *custom_params;    /* Parameters for the custom request */
};
```

[↑ Back to docs](imap_h_docs.md)

### `Preferred`

```
  char resptag[5];            /* Response tag to wait for */
  unsigned char preftype;     /* Preferred authentication type */
  unsigned char cmdid; ...
```

[↑ Back to docs](imap_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](imap_h_docs.md)

### `parameters`

```
  struct pingpong pp;
  struct SASL sasl;           /* SASL-related parameters */
  struct dynbuf dyn;          /* for the IMAP commands */
```

[↑ Back to docs](imap_h_docs.md)

### `parsed`

```
  char *mailbox;              /* The last selected mailbox */
  char *mailbox_uidvalidity;  /* UIDVALIDITY parsed from select response */
  imapstate ...
```

[↑ Back to docs](imap_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](imap_h_docs.md)

### `partial`

```
  char *section;          /* Message SECTION to fetch */
  char *partial;          /* Message PARTIAL to fetch */
  char *query;            /* Query t...
```

[↑ Back to docs](imap_h_docs.md)

### `perhaps`

```
   connection-oriented must be in imap_conn to properly deal with the fact that
   perhaps the Curl_easy is changed between the times the connection i...
```

[↑ Back to docs](imap_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](imap_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](imap_h_docs.md)

### `pingpong`

```

#include "pingpong.h"
#include "curl_sasl.h"
```

[↑ Back to docs](imap_h_docs.md)

### `preauth`

```
  BIT(ssldone);               /* Is connect() over SSL done? */
  BIT(preauth);               /* Is this connection PREAUTH? */
  BIT(tls_supported); ...
```

[↑ Back to docs](imap_h_docs.md)

### `preftype`

```
  char resptag[5];            /* Response tag to wait for */
  unsigned char preftype;     /* Preferred authentication type */
  unsigned char cmdid; ...
```

[↑ Back to docs](imap_h_docs.md)

### `properly`

```
/* This IMAP struct is used in the Curl_easy. All IMAP data that is
   connection-oriented must be in imap_conn to properly deal with the fact that
  ...
```

[↑ Back to docs](imap_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](imap_h_docs.md)


## Q

### `Query`

```
  char *partial;          /* Message PARTIAL to fetch */
  char *query;            /* Query to search for */
  char *custom;           /* Custom reque...
```

[↑ Back to docs](imap_h_docs.md)

### `query`

```
  char *partial;          /* Message PARTIAL to fetch */
  char *query;            /* Query to search for */
  char *custom;           /* Custom reque...
```

[↑ Back to docs](imap_h_docs.md)


## R

### `Response`

```
  imapstate state;            /* Always use imap.c:state() to change state! */
  char resptag[5];            /* Response tag to wait for */
  unsigned...
```

[↑ Back to docs](imap_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](imap_h_docs.md)

### `related`

```
  struct pingpong pp;
  struct SASL sasl;           /* SASL-related parameters */
  struct dynbuf dyn;          /* for the IMAP commands */
```

[↑ Back to docs](imap_h_docs.md)

### `request`

```
  char *query;            /* Query to search for */
  char *custom;           /* Custom request */
  char *custom_params;    /* Parameters for the cus...
```

[↑ Back to docs](imap_h_docs.md)

### `response`

```
  char *mailbox;              /* The last selected mailbox */
  char *mailbox_uidvalidity;  /* UIDVALIDITY parsed from select response */
  imapstate ...
```

[↑ Back to docs](imap_h_docs.md)

### `resptag`

```
  imapstate state;            /* Always use imap.c:state() to change state! */
  char resptag[5];            /* Response tag to wait for */
  unsigned...
```

[↑ Back to docs](imap_h_docs.md)


## S

### `SASL`

```
  struct pingpong pp;
  struct SASL sasl;           /* SASL-related parameters */
  struct dynbuf dyn;          /* for the IMAP commands */
```

[↑ Back to docs](imap_h_docs.md)

### `SECTION`

```
  char *mindex;           /* Index in mail box of mail to fetch */
  char *section;          /* Message SECTION to fetch */
  char *partial;          ...
```

[↑ Back to docs](imap_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](imap_h_docs.md)

### `SSL`

```
  IMAP_STARTTLS,
  IMAP_UPGRADETLS,   /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
```

[↑ Back to docs](imap_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](imap_h_docs.md)

### `StartTLS`

```
  BIT(preauth);               /* Is this connection PREAUTH? */
  BIT(tls_supported);         /* StartTLS capability supported by server */
  BIT(logi...
```

[↑ Back to docs](imap_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](imap_h_docs.md)

### `sasl`

```
#include "pingpong.h"
#include "curl_sasl.h"

```

[↑ Back to docs](imap_h_docs.md)

### `search`

```
  char *partial;          /* Message PARTIAL to fetch */
  char *query;            /* Query to search for */
  char *custom;           /* Custom reque...
```

[↑ Back to docs](imap_h_docs.md)

### `section`

```
  char *mindex;           /* Index in mail box of mail to fetch */
  char *section;          /* Message SECTION to fetch */
  char *partial;          ...
```

[↑ Back to docs](imap_h_docs.md)

### `select`

```
  curl_pp_transfer transfer;
  char *mailbox;          /* Mailbox to select */
  char *uidvalidity;      /* UIDVALIDITY to check in select */
```

[↑ Back to docs](imap_h_docs.md)

### `selected`

```
  struct dynbuf dyn;          /* for the IMAP commands */
  char *mailbox;              /* The last selected mailbox */
  char *mailbox_uidvalidity;  ...
```

[↑ Back to docs](imap_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](imap_h_docs.md)

### `server`

```
  BIT(preauth);               /* Is this connection PREAUTH? */
  BIT(tls_supported);         /* StartTLS capability supported by server */
  BIT(logi...
```

[↑ Back to docs](imap_h_docs.md)

### `setup`

```
/****************************************************************************
 * IMAP unique setup
 **************************************************...
```

[↑ Back to docs](imap_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](imap_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](imap_h_docs.md)

### `ssldone`

```
  unsigned char cmdid;        /* Last used command ID */
  BIT(ssldone);               /* Is connect() over SSL done? */
  BIT(preauth);              ...
```

[↑ Back to docs](imap_h_docs.md)

### `state`

```
typedef enum {
  IMAP_STOP,         /* do nothing state, stops the state machine */
  IMAP_SERVERGREET,  /* waiting for the initial greeting immediate...
```

[↑ Back to docs](imap_h_docs.md)

### `stops`

```
typedef enum {
  IMAP_STOP,         /* do nothing state, stops the state machine */
  IMAP_SERVERGREET,  /* waiting for the initial greeting immediate...
```

[↑ Back to docs](imap_h_docs.md)

### `struct`

```

/* This IMAP struct is used in the Curl_easy. All IMAP data that is
   connection-oriented must be in imap_conn to properly deal with the fact that
```

[↑ Back to docs](imap_h_docs.md)

### `supported`

```
  BIT(preauth);               /* Is this connection PREAUTH? */
  BIT(tls_supported);         /* StartTLS capability supported by server */
  BIT(logi...
```

[↑ Back to docs](imap_h_docs.md)


## T

### `TLS`

```
  IMAP_CAPABILITY,
  IMAP_STARTTLS,
  IMAP_UPGRADETLS,   /* asynchronously upgrade the connection to SSL/TLS
```

[↑ Back to docs](imap_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](imap_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](imap_h_docs.md)

### `tag`

```
  imapstate state;            /* Always use imap.c:state() to change state! */
  char resptag[5];            /* Response tag to wait for */
  unsigned...
```

[↑ Back to docs](imap_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](imap_h_docs.md)

### `that`

```

/* This IMAP struct is used in the Curl_easy. All IMAP data that is
   connection-oriented must be in imap_conn to properly deal with the fact that
```

[↑ Back to docs](imap_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](imap_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](imap_h_docs.md)

### `times`

```
   connection-oriented must be in imap_conn to properly deal with the fact that
   perhaps the Curl_easy is changed between the times the connection i...
```

[↑ Back to docs](imap_h_docs.md)

### `tls_supported`

```
  BIT(preauth);               /* Is this connection PREAUTH? */
  BIT(tls_supported);         /* StartTLS capability supported by server */
  BIT(logi...
```

[↑ Back to docs](imap_h_docs.md)

### `transfer`

```
struct IMAP {
  curl_pp_transfer transfer;
  char *mailbox;          /* Mailbox to select */
```

[↑ Back to docs](imap_h_docs.md)

### `type`

```
 ***************************************************************************/
typedef enum {
  IMAP_STOP,         /* do nothing state, stops the state...
```

[↑ Back to docs](imap_h_docs.md)

### `typedef`

```
 ***************************************************************************/
typedef enum {
  IMAP_STOP,         /* do nothing state, stops the state...
```

[↑ Back to docs](imap_h_docs.md)


## U

### `UID`

```
  char *mailbox;          /* Mailbox to select */
  char *uidvalidity;      /* UIDVALIDITY to check in select */
  char *uid;              /* Message ...
```

[↑ Back to docs](imap_h_docs.md)

### `UIDVALIDITY`

```
  char *mailbox;          /* Mailbox to select */
  char *uidvalidity;      /* UIDVALIDITY to check in select */
  char *uid;              /* Message ...
```

[↑ Back to docs](imap_h_docs.md)

### `uid`

```
  char *mailbox;          /* Mailbox to select */
  char *uidvalidity;      /* UIDVALIDITY to check in select */
  char *uid;              /* Message ...
```

[↑ Back to docs](imap_h_docs.md)

### `uidvalidity`

```
  char *mailbox;          /* Mailbox to select */
  char *uidvalidity;      /* UIDVALIDITY to check in select */
  char *uid;              /* Message ...
```

[↑ Back to docs](imap_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](imap_h_docs.md)

### `unique`

```
/****************************************************************************
 * IMAP unique setup
 **************************************************...
```

[↑ Back to docs](imap_h_docs.md)

### `unsigned`

```
  char resptag[5];            /* Response tag to wait for */
  unsigned char preftype;     /* Preferred authentication type */
  unsigned char cmdid; ...
```

[↑ Back to docs](imap_h_docs.md)

### `upgrade`

```
  IMAP_STARTTLS,
  IMAP_UPGRADETLS,   /* asynchronously upgrade the connection to SSL/TLS
                       (multi mode only) */
```

[↑ Back to docs](imap_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](imap_h_docs.md)

### `used`

```
  IMAP_LOGOUT,
  IMAP_LAST          /* never used */
} imapstate;
```

[↑ Back to docs](imap_h_docs.md)


## V

### `values`

```

/* Authentication type values */
#define IMAP_TYPE_NONE      0
```

[↑ Back to docs](imap_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](imap_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](imap_h_docs.md)

### `wait`

```
  IMAP_STOP,         /* do nothing state, stops the state machine */
  IMAP_SERVERGREET,  /* waiting for the initial greeting immediately after
      ...
```

[↑ Back to docs](imap_h_docs.md)

### `waiting`

```
  IMAP_STOP,         /* do nothing state, stops the state machine */
  IMAP_SERVERGREET,  /* waiting for the initial greeting immediately after
      ...
```

[↑ Back to docs](imap_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](imap_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](imap_h_docs.md)

### `with`

```
/* This IMAP struct is used in the Curl_easy. All IMAP data that is
   connection-oriented must be in imap_conn to properly deal with the fact that
  ...
```

[↑ Back to docs](imap_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](imap_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](imap_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
