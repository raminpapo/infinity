# Keywords Index: ntlm.h

**Source:** `third_party/curl/lib/vauth/ntlm.h`
**Total Keywords:** 202

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ntlm_h_docs.md)

### `affects`

```
/* Sent by the client in the Type 3 message to indicate that an anonymous
   context has been established. This also affects the response fields. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_h_docs.md)

### `anonymous`

```
#define NTLMFLAG_NEGOTIATE_ANONYMOUS             (1<<11)
/* Sent by the client in the Type 3 message to indicate that an anonymous
   context has been...
```

[↑ Back to docs](ntlm_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_h_docs.md)

### `authenticated`

```
#define NTLMFLAG_NEGOTIATE_SIGN                  (1<<4)
/* Specifies that authenticated communication between the client and server
   should carry a ...
```

[↑ Back to docs](ntlm_h_docs.md)

### `authentication`

```
#define NTLMFLAG_REQUEST_TARGET                  (1<<2)
/* Requests that the server's authentication realm be included in the Type 2
   message. */
```

[↑ Back to docs](ntlm_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_h_docs.md)


## B

### `BUILDING_CURL_NTLM_MSGS_C`

```
/* Stuff only required for curl_ntlm_msgs.c */
#ifdef BUILDING_CURL_NTLM_MSGS_C

```

[↑ Back to docs](ntlm_h_docs.md)

### `based`

```

/* Flag bits definitions based on
   https://davenport.sourceforge.net/ntlm.html */
```

[↑ Back to docs](ntlm_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ntlm_h_docs.md)

### `been`

```
/* Sent by the client in the Type 3 message to indicate that an anonymous
   context has been established. This also affects the response fields. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `being`

```
#define NTLMFLAG_NEGOTIATE_DATAGRAM_STYLE        (1<<6)
/* Indicates that datagram authentication is being used. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `between`

```
#define NTLMFLAG_NEGOTIATE_SIGN                  (1<<4)
/* Specifies that authenticated communication between the client and server
   should carry a ...
```

[↑ Back to docs](ntlm_h_docs.md)

### `bit`

```

/* Flag bits definitions based on
   https://davenport.sourceforge.net/ntlm.html */
```

[↑ Back to docs](ntlm_h_docs.md)

### `bits`

```

/* Flag bits definitions based on
   https://davenport.sourceforge.net/ntlm.html */
```

[↑ Back to docs](ntlm_h_docs.md)

### `block`

```
/* Sent by the server in the Type 2 message to indicate that it is including a
   Target Information block in the message. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `buffer`

```

/* NTLM buffer fixed size, large enough for long user + host + domain */
#define NTLM_BUFSIZE 1024
```

[↑ Back to docs](ntlm_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ntlm_h_docs.md)

### `carry`

```
/* Specifies that authenticated communication between the client and server
   should carry a digital signature (message integrity). */

```

[↑ Back to docs](ntlm_h_docs.md)

### `challenge`

```
   machine. Implies that the client may use a pre-established local security
   context rather than responding to the challenge. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `client`

```
#define NTLMFLAG_NEGOTIATE_SIGN                  (1<<4)
/* Specifies that authenticated communication between the client and server
   should carry a ...
```

[↑ Back to docs](ntlm_h_docs.md)

### `communication`

```
#define NTLMFLAG_NEGOTIATE_SIGN                  (1<<4)
/* Specifies that authenticated communication between the client and server
   should carry a ...
```

[↑ Back to docs](ntlm_h_docs.md)

### `communications`

```
/* Indicates that the LAN Manager session key should be used for signing and
   sealing authenticated communications. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `confidentiality`

```
/* Specifies that authenticated communication between the client and server
   should be encrypted (message confidentiality). */

```

[↑ Back to docs](ntlm_h_docs.md)

### `context`

```
/* Sent by the client in the Type 3 message to indicate that an anonymous
   context has been established. This also affects the response fields. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ntlm_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_h_docs.md)

### `curl_ntlm_msgs`

```

/* Stuff only required for curl_ntlm_msgs.c */
#ifdef BUILDING_CURL_NTLM_MSGS_C
```

[↑ Back to docs](ntlm_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](ntlm_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ntlm_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ntlm_h_docs.md)

### `data`

```
/* Indicates that Unicode strings are supported for use in security buffer
   data. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `datagram`

```
#define NTLMFLAG_NEGOTIATE_DATAGRAM_STYLE        (1<<6)
/* Indicates that datagram authentication is being used. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `davenport`

```
/* Flag bits definitions based on
   https://davenport.sourceforge.net/ntlm.html */

```

[↑ Back to docs](ntlm_h_docs.md)

### `define`

```
#ifndef HEADER_VAUTH_NTLM_H
#define HEADER_VAUTH_NTLM_H
/***************************************************************************
```

[↑ Back to docs](ntlm_h_docs.md)

### `definitions`

```

/* Flag bits definitions based on
   https://davenport.sourceforge.net/ntlm.html */
```

[↑ Back to docs](ntlm_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_h_docs.md)

### `desired`

```
#define NTLMFLAG_NEGOTIATE_DOMAIN_SUPPLIED       (1<<12)
/* Sent by the client in the Type 1 message to indicate that a desired
   authentication real...
```

[↑ Back to docs](ntlm_h_docs.md)

### `digital`

```
/* Specifies that authenticated communication between the client and server
   should carry a digital signature (message integrity). */

```

[↑ Back to docs](ntlm_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ntlm_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_h_docs.md)

### `domain`

```

/* NTLM buffer fixed size, large enough for long user + host + domain */
#define NTLM_BUFSIZE 1024
```

[↑ Back to docs](ntlm_h_docs.md)

### `dummy`

```
/* Indicates that authenticated communication between the client and server
   should be signed with a "dummy" signature. */

```

[↑ Back to docs](ntlm_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ntlm_h_docs.md)

### `encrypted`

```
/* Specifies that authenticated communication between the client and server
   should be encrypted (message confidentiality). */

```

[↑ Back to docs](ntlm_h_docs.md)

### `encryption`

```
#define NTLMFLAG_NEGOTIATE_128                   (1<<29)
/* Indicates that 128-bit encryption is supported. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `endif`

```

#endif /* BUILDING_CURL_NTLM_MSGS_C */

```

[↑ Back to docs](ntlm_h_docs.md)

### `enough`

```

/* NTLM buffer fixed size, large enough for long user + host + domain */
#define NTLM_BUFSIZE 1024
```

[↑ Back to docs](ntlm_h_docs.md)

### `established`

```
/* Sent by the client in the Type 3 message to indicate that an anonymous
   context has been established. This also affects the response fields. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ntlm_h_docs.md)


## F

### `Flag`

```

/* Flag bits definitions based on
   https://davenport.sourceforge.net/ntlm.html */
```

[↑ Back to docs](ntlm_h_docs.md)

### `field`

```
/* Sent by the client in the Type 3 message to indicate that an anonymous
   context has been established. This also affects the response fields. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `fields`

```
/* Sent by the client in the Type 3 message to indicate that an anonymous
   context has been established. This also affects the response fields. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_h_docs.md)

### `fixed`

```

/* NTLM buffer fixed size, large enough for long user + host + domain */
#define NTLM_BUFSIZE 1024
```

[↑ Back to docs](ntlm_h_docs.md)

### `for`

```

/* NTLM buffer fixed size, large enough for long user + host + domain */
#define NTLM_BUFSIZE 1024
```

[↑ Back to docs](ntlm_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](ntlm_h_docs.md)


## H

### `HEADER_VAUTH_NTLM_H`

```
#ifndef HEADER_VAUTH_NTLM_H
#define HEADER_VAUTH_NTLM_H
```

[↑ Back to docs](ntlm_h_docs.md)

### `has`

```
/* Sent by the client in the Type 3 message to indicate that an anonymous
   context has been established. This also affects the response fields. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ntlm_h_docs.md)

### `host`

```

/* NTLM buffer fixed size, large enough for long user + host + domain */
#define NTLM_BUFSIZE 1024
```

[↑ Back to docs](ntlm_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ntlm_h_docs.md)

### `Implies`

```
/* Sent by the server to indicate that the server and client are on the same
   machine. Implies that the client may use a pre-established local secur...
```

[↑ Back to docs](ntlm_h_docs.md)

### `Indicates`

```
#define NTLMFLAG_NEGOTIATE_UNICODE               (1<<0)
/* Indicates that Unicode strings are supported for use in security buffer
   data. */
```

[↑ Back to docs](ntlm_h_docs.md)

### `Information`

```
/* Sent by the server in the Type 2 message to indicate that it is including a
   Target Information block in the message. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `ifdef`

```

#ifdef USE_NTLM

```

[↑ Back to docs](ntlm_h_docs.md)

### `ifndef`

```
#ifndef HEADER_VAUTH_NTLM_H
#define HEADER_VAUTH_NTLM_H
```

[↑ Back to docs](ntlm_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ntlm_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](ntlm_h_docs.md)

### `included`

```
#define NTLMFLAG_REQUEST_TARGET                  (1<<2)
/* Requests that the server's authentication realm be included in the Type 2
   message. */
```

[↑ Back to docs](ntlm_h_docs.md)

### `including`

```
#define NTLMFLAG_NEGOTIATE_TARGET_INFO           (1<<23)
/* Sent by the server in the Type 2 message to indicate that it is including a
   Target Info...
```

[↑ Back to docs](ntlm_h_docs.md)

### `indicate`

```
#define NTLMFLAG_NEGOTIATE_ANONYMOUS             (1<<11)
/* Sent by the client in the Type 3 message to indicate that an anonymous
   context has been...
```

[↑ Back to docs](ntlm_h_docs.md)

### `integrity`

```
/* Specifies that authenticated communication between the client and server
   should carry a digital signature (message integrity). */

```

[↑ Back to docs](ntlm_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ntlm_h_docs.md)

### `Key`

```
/* Indicates that the client will provide an encrypted master key in
   the "Session Key" field of the Type 3 message. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `key`

```
#define NTLMFLAG_NEGOTIATE_LM_KEY                (1<<7)
/* Indicates that the LAN Manager session key should be used for signing and
   sealing authen...
```

[↑ Back to docs](ntlm_h_docs.md)


## L

### `LAN`

```
#define NTLMFLAG_NEGOTIATE_LM_KEY                (1<<7)
/* Indicates that the LAN Manager session key should be used for signing and
   sealing authen...
```

[↑ Back to docs](ntlm_h_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ntlm_h_docs.md)

### `large`

```

/* NTLM buffer fixed size, large enough for long user + host + domain */
#define NTLM_BUFSIZE 1024
```

[↑ Back to docs](ntlm_h_docs.md)

### `level`

```
/* Sent by the server in the Type 2 message to indicate that the target
   authentication realm is a share. Presumably, this is for share-level
   aut...
```

[↑ Back to docs](ntlm_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_h_docs.md)

### `local`

```
/* Sent by the server to indicate that the server and client are on the same
   machine. Implies that the client may use a pre-established local secur...
```

[↑ Back to docs](ntlm_h_docs.md)

### `long`

```

/* NTLM buffer fixed size, large enough for long user + host + domain */
#define NTLM_BUFSIZE 1024
```

[↑ Back to docs](ntlm_h_docs.md)


## M

### `Manager`

```
#define NTLMFLAG_NEGOTIATE_LM_KEY                (1<<7)
/* Indicates that the LAN Manager session key should be used for signing and
   sealing authen...
```

[↑ Back to docs](ntlm_h_docs.md)

### `machine`

```
/* Sent by the server to indicate that the server and client are on the same
   machine. Implies that the client may use a pre-established local secur...
```

[↑ Back to docs](ntlm_h_docs.md)

### `master`

```
#define NTLMFLAG_NEGOTIATE_KEY_EXCHANGE          (1<<30)
/* Indicates that the client will provide an encrypted master key in
   the "Session Key" fie...
```

[↑ Back to docs](ntlm_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_h_docs.md)

### `message`

```
/* Requests that the server's authentication realm be included in the Type 2
   message. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_h_docs.md)


## N

### `NTLM`

```
#ifndef HEADER_VAUTH_NTLM_H
#define HEADER_VAUTH_NTLM_H
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLM2`

```

#define NTLMFLAG_NEGOTIATE_NTLM2_KEY             (1<<19)
/* Indicates that the NTLM2 signing and sealing scheme should be used for
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_NEGOTIATE_128`

```

#define NTLMFLAG_NEGOTIATE_128                   (1<<29)
/* Indicates that 128-bit encryption is supported. */
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_NEGOTIATE_56`

```

#define NTLMFLAG_NEGOTIATE_56                    (1<<31)
/* Indicates that 56-bit encryption is supported. */
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_NEGOTIATE_ALWAYS_SIGN`

```

#define NTLMFLAG_NEGOTIATE_ALWAYS_SIGN           (1<<15)
/* Indicates that authenticated communication between the client and server
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_NEGOTIATE_ANONYMOUS`

```

#define NTLMFLAG_NEGOTIATE_ANONYMOUS             (1<<11)
/* Sent by the client in the Type 3 message to indicate that an anonymous
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_NEGOTIATE_DATAGRAM_STYLE`

```

#define NTLMFLAG_NEGOTIATE_DATAGRAM_STYLE        (1<<6)
/* Indicates that datagram authentication is being used. */
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_NEGOTIATE_DOMAIN_SUPPLIED`

```

#define NTLMFLAG_NEGOTIATE_DOMAIN_SUPPLIED       (1<<12)
/* Sent by the client in the Type 1 message to indicate that a desired
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_NEGOTIATE_KEY_EXCHANGE`

```

#define NTLMFLAG_NEGOTIATE_KEY_EXCHANGE          (1<<30)
/* Indicates that the client will provide an encrypted master key in
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_NEGOTIATE_LM_KEY`

```

#define NTLMFLAG_NEGOTIATE_LM_KEY                (1<<7)
/* Indicates that the LAN Manager session key should be used for signing and
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_NEGOTIATE_LOCAL_CALL`

```

#define NTLMFLAG_NEGOTIATE_LOCAL_CALL            (1<<14)
/* Sent by the server to indicate that the server and client are on the same
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_NEGOTIATE_NTLM2_KEY`

```

#define NTLMFLAG_NEGOTIATE_NTLM2_KEY             (1<<19)
/* Indicates that the NTLM2 signing and sealing scheme should be used for
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_NEGOTIATE_NTLM_KEY`

```

#define NTLMFLAG_NEGOTIATE_NTLM_KEY              (1<<9)
/* Indicates that NTLM authentication is being used. */
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_NEGOTIATE_OEM`

```

#define NTLMFLAG_NEGOTIATE_OEM                   (1<<1)
/* Indicates that OEM strings are supported for use in security buffer data. */
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_NEGOTIATE_SEAL`

```

#define NTLMFLAG_NEGOTIATE_SEAL                  (1<<5)
/* Specifies that authenticated communication between the client and server
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_NEGOTIATE_SIGN`

```
/* unknown (1<<3) */
#define NTLMFLAG_NEGOTIATE_SIGN                  (1<<4)
/* Specifies that authenticated communication between the client and serv...
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_NEGOTIATE_TARGET_INFO`

```

#define NTLMFLAG_NEGOTIATE_TARGET_INFO           (1<<23)
/* Sent by the server in the Type 2 message to indicate that it is including a
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_NEGOTIATE_UNICODE`

```

#define NTLMFLAG_NEGOTIATE_UNICODE               (1<<0)
/* Indicates that Unicode strings are supported for use in security buffer
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_NEGOTIATE_WORKSTATION_SUPPLIED`

```

#define NTLMFLAG_NEGOTIATE_WORKSTATION_SUPPLIED  (1<<13)
/* Sent by the client in the Type 1 message to indicate that the client
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_REQUEST_ACCEPT_RESPONSE`

```

#define NTLMFLAG_REQUEST_ACCEPT_RESPONSE         (1<<21)
/* unknown purpose */
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_REQUEST_INIT_RESPONSE`

```

#define NTLMFLAG_REQUEST_INIT_RESPONSE           (1<<20)
/* unknown purpose */
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_REQUEST_NONNT_SESSION_KEY`

```

#define NTLMFLAG_REQUEST_NONNT_SESSION_KEY       (1<<22)
/* unknown purpose */
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_REQUEST_TARGET`

```

#define NTLMFLAG_REQUEST_TARGET                  (1<<2)
/* Requests that the server's authentication realm be included in the Type 2
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_TARGET_TYPE_DOMAIN`

```

#define NTLMFLAG_TARGET_TYPE_DOMAIN              (1<<16)
/* Sent by the server in the Type 2 message to indicate that the target
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_TARGET_TYPE_SERVER`

```

#define NTLMFLAG_TARGET_TYPE_SERVER              (1<<17)
/* Sent by the server in the Type 2 message to indicate that the target
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLMFLAG_TARGET_TYPE_SHARE`

```

#define NTLMFLAG_TARGET_TYPE_SHARE               (1<<18)
/* Sent by the server in the Type 2 message to indicate that the target
```

[↑ Back to docs](ntlm_h_docs.md)

### `NTLM_BUFSIZE`

```
/* NTLM buffer fixed size, large enough for long user + host + domain */
#define NTLM_BUFSIZE 1024

```

[↑ Back to docs](ntlm_h_docs.md)

### `name`

```
/* Sent by the client in the Type 1 message to indicate that the client
   workstation's name is included in the message. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `net`

```
/* Flag bits definitions based on
   https://davenport.sourceforge.net/ntlm.html */

```

[↑ Back to docs](ntlm_h_docs.md)

### `ntlm`

```

/* Stuff only required for curl_ntlm_msgs.c */
#ifdef BUILDING_CURL_NTLM_MSGS_C
```

[↑ Back to docs](ntlm_h_docs.md)


## O

### `OEM`

```

#define NTLMFLAG_NEGOTIATE_OEM                   (1<<1)
/* Indicates that OEM strings are supported for use in security buffer data. */
```

[↑ Back to docs](ntlm_h_docs.md)

### `only`

```

/* Stuff only required for curl_ntlm_msgs.c */
#ifdef BUILDING_CURL_NTLM_MSGS_C
```

[↑ Back to docs](ntlm_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_h_docs.md)


## P

### `Presumably`

```
/* Sent by the server in the Type 2 message to indicate that the target
   authentication realm is a share. Presumably, this is for share-level
   aut...
```

[↑ Back to docs](ntlm_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](ntlm_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ntlm_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ntlm_h_docs.md)

### `pre`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ntlm_h_docs.md)

### `protecting`

```
/* Indicates that the NTLM2 signing and sealing scheme should be used for
   protecting authenticated communications. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `provide`

```
#define NTLMFLAG_NEGOTIATE_KEY_EXCHANGE          (1<<30)
/* Indicates that the client will provide an encrypted master key in
   the "Session Key" fie...
```

[↑ Back to docs](ntlm_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_h_docs.md)

### `purpose`

```
#define NTLMFLAG_REQUEST_INIT_RESPONSE           (1<<20)
/* unknown purpose */

```

[↑ Back to docs](ntlm_h_docs.md)


## R

### `Requests`

```
#define NTLMFLAG_REQUEST_TARGET                  (1<<2)
/* Requests that the server's authentication realm be included in the Type 2
   message. */
```

[↑ Back to docs](ntlm_h_docs.md)

### `rather`

```
   machine. Implies that the client may use a pre-established local security
   context rather than responding to the challenge. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `realm`

```
#define NTLMFLAG_REQUEST_TARGET                  (1<<2)
/* Requests that the server's authentication realm be included in the Type 2
   message. */
```

[↑ Back to docs](ntlm_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_h_docs.md)

### `required`

```

/* Stuff only required for curl_ntlm_msgs.c */
#ifdef BUILDING_CURL_NTLM_MSGS_C
```

[↑ Back to docs](ntlm_h_docs.md)

### `responding`

```
   machine. Implies that the client may use a pre-established local security
   context rather than responding to the challenge. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `response`

```
/* Sent by the client in the Type 3 message to indicate that an anonymous
   context has been established. This also affects the response fields. */

```

[↑ Back to docs](ntlm_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ntlm_h_docs.md)

### `Sent`

```
#define NTLMFLAG_NEGOTIATE_ANONYMOUS             (1<<11)
/* Sent by the client in the Type 3 message to indicate that an anonymous
   context has been...
```

[↑ Back to docs](ntlm_h_docs.md)

### `Session`

```
/* Indicates that the client will provide an encrypted master key in
   the "Session Key" field of the Type 3 message. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ntlm_h_docs.md)

### `Specifies`

```
#define NTLMFLAG_NEGOTIATE_SIGN                  (1<<4)
/* Specifies that authenticated communication between the client and server
   should carry a ...
```

[↑ Back to docs](ntlm_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ntlm_h_docs.md)

### `Stuff`

```

/* Stuff only required for curl_ntlm_msgs.c */
#ifdef BUILDING_CURL_NTLM_MSGS_C
```

[↑ Back to docs](ntlm_h_docs.md)

### `same`

```
#define NTLMFLAG_NEGOTIATE_LOCAL_CALL            (1<<14)
/* Sent by the server to indicate that the server and client are on the same
   machine. Impl...
```

[↑ Back to docs](ntlm_h_docs.md)

### `scheme`

```
#define NTLMFLAG_NEGOTIATE_NTLM2_KEY             (1<<19)
/* Indicates that the NTLM2 signing and sealing scheme should be used for
   protecting authe...
```

[↑ Back to docs](ntlm_h_docs.md)

### `sealing`

```
/* Indicates that the LAN Manager session key should be used for signing and
   sealing authenticated communications. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `security`

```
#define NTLMFLAG_NEGOTIATE_UNICODE               (1<<0)
/* Indicates that Unicode strings are supported for use in security buffer
   data. */
```

[↑ Back to docs](ntlm_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_h_docs.md)

### `server`

```
#define NTLMFLAG_REQUEST_TARGET                  (1<<2)
/* Requests that the server's authentication realm be included in the Type 2
   message. */
```

[↑ Back to docs](ntlm_h_docs.md)

### `session`

```
#define NTLMFLAG_NEGOTIATE_LM_KEY                (1<<7)
/* Indicates that the LAN Manager session key should be used for signing and
   sealing authen...
```

[↑ Back to docs](ntlm_h_docs.md)

### `share`

```
/* Sent by the server in the Type 2 message to indicate that the target
   authentication realm is a share. Presumably, this is for share-level
   aut...
```

[↑ Back to docs](ntlm_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_h_docs.md)

### `signature`

```
/* Specifies that authenticated communication between the client and server
   should carry a digital signature (message integrity). */

```

[↑ Back to docs](ntlm_h_docs.md)

### `signed`

```
/* Indicates that authenticated communication between the client and server
   should be signed with a "dummy" signature. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `signing`

```
#define NTLMFLAG_NEGOTIATE_LM_KEY                (1<<7)
/* Indicates that the LAN Manager session key should be used for signing and
   sealing authen...
```

[↑ Back to docs](ntlm_h_docs.md)

### `size`

```

/* NTLM buffer fixed size, large enough for long user + host + domain */
#define NTLM_BUFSIZE 1024
```

[↑ Back to docs](ntlm_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_h_docs.md)

### `sourceforge`

```
/* Flag bits definitions based on
   https://davenport.sourceforge.net/ntlm.html */

```

[↑ Back to docs](ntlm_h_docs.md)

### `strings`

```
#define NTLMFLAG_NEGOTIATE_UNICODE               (1<<0)
/* Indicates that Unicode strings are supported for use in security buffer
   data. */
```

[↑ Back to docs](ntlm_h_docs.md)

### `supported`

```
#define NTLMFLAG_NEGOTIATE_UNICODE               (1<<0)
/* Indicates that Unicode strings are supported for use in security buffer
   data. */
```

[↑ Back to docs](ntlm_h_docs.md)


## T

### `Target`

```
/* Sent by the server in the Type 2 message to indicate that it is including a
   Target Information block in the message. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_h_docs.md)

### `Type`

```
#define NTLMFLAG_REQUEST_TARGET                  (1<<2)
/* Requests that the server's authentication realm be included in the Type 2
   message. */
```

[↑ Back to docs](ntlm_h_docs.md)

### `target`

```
#define NTLMFLAG_TARGET_TYPE_DOMAIN              (1<<16)
/* Sent by the server in the Type 2 message to indicate that the target
   authentication rea...
```

[↑ Back to docs](ntlm_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_h_docs.md)

### `than`

```
   machine. Implies that the client may use a pre-established local security
   context rather than responding to the challenge. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `that`

```
#define NTLMFLAG_NEGOTIATE_UNICODE               (1<<0)
/* Indicates that Unicode strings are supported for use in security buffer
   data. */
```

[↑ Back to docs](ntlm_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_h_docs.md)


## U

### `USE_NTLM`

```

#ifdef USE_NTLM

```

[↑ Back to docs](ntlm_h_docs.md)

### `Unicode`

```
#define NTLMFLAG_NEGOTIATE_UNICODE               (1<<0)
/* Indicates that Unicode strings are supported for use in security buffer
   data. */
```

[↑ Back to docs](ntlm_h_docs.md)

### `Usage`

```
   authentication realm is a share. Presumably, this is for share-level
   authentication. Usage is unclear. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `unclear`

```
   authentication realm is a share. Presumably, this is for share-level
   authentication. Usage is unclear. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](ntlm_h_docs.md)

### `unknown`

```

/* unknown (1<<3) */
#define NTLMFLAG_NEGOTIATE_SIGN                  (1<<4)
```

[↑ Back to docs](ntlm_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_h_docs.md)

### `used`

```
#define NTLMFLAG_NEGOTIATE_DATAGRAM_STYLE        (1<<6)
/* Indicates that datagram authentication is being used. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `user`

```

/* NTLM buffer fixed size, large enough for long user + host + domain */
#define NTLM_BUFSIZE 1024
```

[↑ Back to docs](ntlm_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ntlm_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ntlm_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ntlm_h_docs.md)

### `will`

```
#define NTLMFLAG_NEGOTIATE_KEY_EXCHANGE          (1<<30)
/* Indicates that the client will provide an encrypted master key in
   the "Session Key" fie...
```

[↑ Back to docs](ntlm_h_docs.md)

### `with`

```
/* Indicates that authenticated communication between the client and server
   should be signed with a "dummy" signature. */

```

[↑ Back to docs](ntlm_h_docs.md)

### `workstation`

```
/* Sent by the client in the Type 1 message to indicate that the client
   workstation's name is included in the message. */

```

[↑ Back to docs](ntlm_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
