# Keywords Index: smb.h

**Source:** `third_party/curl/lib/smb.h`
**Total Keywords:** 108

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](smb_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smb_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smb_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smb_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smb_h_docs.md)


## B

### `Bill`

```
 *
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](smb_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](smb_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smb_h_docs.md)

### `CURL_DISABLE_SMB`

```

#if !defined(CURL_DISABLE_SMB) && defined(USE_CURL_NTLM_CORE) && \
    (SIZEOF_CURL_OFF_T > 4)
```

[↑ Back to docs](smb_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](smb_h_docs.md)

### `Curl_handler`

```

extern const struct Curl_handler Curl_handler_smb;
extern const struct Curl_handler Curl_handler_smbs;
```

[↑ Back to docs](smb_h_docs.md)

### `Curl_handler_smb`

```

extern const struct Curl_handler Curl_handler_smb;
extern const struct Curl_handler Curl_handler_smbs;
```

[↑ Back to docs](smb_h_docs.md)

### `Curl_handler_smbs`

```
extern const struct Curl_handler Curl_handler_smb;
extern const struct Curl_handler Curl_handler_smbs;

```

[↑ Back to docs](smb_h_docs.md)

### `challenge`

```
  char *share;
  unsigned char challenge[8];
  unsigned int session_key;
```

[↑ Back to docs](smb_h_docs.md)

### `char`

```
  enum smb_conn_state state;
  char *user;
  char *domain;
```

[↑ Back to docs](smb_h_docs.md)

### `com`

```
 *
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](smb_h_docs.md)

### `const`

```

extern const struct Curl_handler Curl_handler_smb;
extern const struct Curl_handler Curl_handler_smbs;
```

[↑ Back to docs](smb_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](smb_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smb_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smb_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smb_h_docs.md)


## D

### `Daniel`

```
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](smb_h_docs.md)

### `daniel`

```
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](smb_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_SMB_H
#define HEADER_CURL_SMB_H
/***************************************************************************
```

[↑ Back to docs](smb_h_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_SMB) && defined(USE_CURL_NTLM_CORE) && \
    (SIZEOF_CURL_OFF_T > 4)
```

[↑ Back to docs](smb_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smb_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smb_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](smb_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smb_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smb_h_docs.md)

### `domain`

```
  char *user;
  char *domain;
  char *share;
```

[↑ Back to docs](smb_h_docs.md)


## E

### `Exacq`

```
 *
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](smb_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](smb_h_docs.md)

### `endif`

```

#endif /* CURL_DISABLE_SMB && USE_CURL_NTLM_CORE &&
          SIZEOF_CURL_OFF_T > 4 */
```

[↑ Back to docs](smb_h_docs.md)

### `enum`

```

enum smb_conn_state {
  SMB_NOT_CONNECTED = 0,
```

[↑ Back to docs](smb_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](smb_h_docs.md)

### `extern`

```

extern const struct Curl_handler Curl_handler_smb;
extern const struct Curl_handler Curl_handler_smbs;
```

[↑ Back to docs](smb_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smb_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](smb_h_docs.md)


## G

### `got`

```
  size_t sent;
  size_t got;
};
```

[↑ Back to docs](smb_h_docs.md)


## H

### `HEADER_CURL_SMB_H`

```
#ifndef HEADER_CURL_SMB_H
#define HEADER_CURL_SMB_H
```

[↑ Back to docs](smb_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smb_h_docs.md)

### `haxx`

```
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](smb_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smb_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smb_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](smb_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_SMB_H
#define HEADER_CURL_SMB_H
```

[↑ Back to docs](smb_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](smb_h_docs.md)

### `int`

```
 *
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](smb_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](smb_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](smb_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smb_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smb_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smb_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smb_h_docs.md)


## N

### `Nagel`

```
 *
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](smb_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smb_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](smb_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smb_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](smb_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](smb_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smb_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smb_h_docs.md)

### `recv_buf`

```
  unsigned short uid;
  char *recv_buf;
  char *send_buf;
```

[↑ Back to docs](smb_h_docs.md)


## S

### `SIZEOF_CURL_OFF_T`

```
#if !defined(CURL_DISABLE_SMB) && defined(USE_CURL_NTLM_CORE) && \
    (SIZEOF_CURL_OFF_T > 4)

```

[↑ Back to docs](smb_h_docs.md)

### `SMB_CONNECTED`

```
  SMB_SETUP,
  SMB_CONNECTED
};
```

[↑ Back to docs](smb_h_docs.md)

### `SMB_CONNECTING`

```
  SMB_NOT_CONNECTED = 0,
  SMB_CONNECTING,
  SMB_NEGOTIATE,
```

[↑ Back to docs](smb_h_docs.md)

### `SMB_NEGOTIATE`

```
  SMB_CONNECTING,
  SMB_NEGOTIATE,
  SMB_SETUP,
```

[↑ Back to docs](smb_h_docs.md)

### `SMB_NOT_CONNECTED`

```
enum smb_conn_state {
  SMB_NOT_CONNECTED = 0,
  SMB_CONNECTING,
```

[↑ Back to docs](smb_h_docs.md)

### `SMB_SETUP`

```
  SMB_NEGOTIATE,
  SMB_SETUP,
  SMB_CONNECTED
```

[↑ Back to docs](smb_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](smb_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](smb_h_docs.md)

### `Stenberg`

```
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](smb_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smb_h_docs.md)

### `send_buf`

```
  char *recv_buf;
  char *send_buf;
  size_t upload_size;
```

[↑ Back to docs](smb_h_docs.md)

### `send_size`

```
  size_t upload_size;
  size_t send_size;
  size_t sent;
```

[↑ Back to docs](smb_h_docs.md)

### `sent`

```
  size_t send_size;
  size_t sent;
  size_t got;
```

[↑ Back to docs](smb_h_docs.md)

### `session_key`

```
  unsigned char challenge[8];
  unsigned int session_key;
  unsigned short uid;
```

[↑ Back to docs](smb_h_docs.md)

### `share`

```
  char *domain;
  char *share;
  unsigned char challenge[8];
```

[↑ Back to docs](smb_h_docs.md)

### `short`

```
  unsigned int session_key;
  unsigned short uid;
  char *recv_buf;
```

[↑ Back to docs](smb_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smb_h_docs.md)

### `size_t`

```
  char *send_buf;
  size_t upload_size;
  size_t send_size;
```

[↑ Back to docs](smb_h_docs.md)

### `smb_conn`

```

enum smb_conn_state {
  SMB_NOT_CONNECTED = 0,
```

[↑ Back to docs](smb_h_docs.md)

### `smb_conn_state`

```

enum smb_conn_state {
  SMB_NOT_CONNECTED = 0,
```

[↑ Back to docs](smb_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smb_h_docs.md)

### `state`

```

enum smb_conn_state {
  SMB_NOT_CONNECTED = 0,
```

[↑ Back to docs](smb_h_docs.md)

### `struct`

```

struct smb_conn {
  enum smb_conn_state state;
```

[↑ Back to docs](smb_h_docs.md)


## T

### `Technologies`

```
 *
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](smb_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smb_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smb_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smb_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smb_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smb_h_docs.md)

### `tycoint`

```
 *
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](smb_h_docs.md)


## U

### `USE_CURL_NTLM_CORE`

```

#if !defined(CURL_DISABLE_SMB) && defined(USE_CURL_NTLM_CORE) && \
    (SIZEOF_CURL_OFF_T > 4)
```

[↑ Back to docs](smb_h_docs.md)

### `uid`

```
  unsigned int session_key;
  unsigned short uid;
  char *recv_buf;
```

[↑ Back to docs](smb_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](smb_h_docs.md)

### `unsigned`

```
  char *share;
  unsigned char challenge[8];
  unsigned int session_key;
```

[↑ Back to docs](smb_h_docs.md)

### `upload_size`

```
  char *send_buf;
  size_t upload_size;
  size_t send_size;
```

[↑ Back to docs](smb_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smb_h_docs.md)

### `user`

```
  enum smb_conn_state state;
  char *user;
  char *domain;
```

[↑ Back to docs](smb_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](smb_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](smb_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smb_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](smb_h_docs.md)

### `wnagel`

```
 *
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](smb_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smb_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smb_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
