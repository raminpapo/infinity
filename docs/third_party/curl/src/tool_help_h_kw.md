# Keywords Index: tool_help.h

**Source:** `third_party/curl/src/tool_help.h`
**Total Keywords:** 119

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_help_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_help_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_help_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_help_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_help_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_help_h_docs.md)

### `bitmask`

```
/*
 * The bitmask output is generated with the following command
 ------------------------------------------------------------
```

[↑ Back to docs](tool_help_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_ALL`

```

#define CURLHELP_ALL        (0xfffffffu)

```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_AUTH`

```

#define CURLHELP_AUTH       (1u << 0u)
#define CURLHELP_CONNECTION (1u << 1u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_CONNECTION`

```
#define CURLHELP_AUTH       (1u << 0u)
#define CURLHELP_CONNECTION (1u << 1u)
#define CURLHELP_CURL       (1u << 2u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_CURL`

```
#define CURLHELP_CONNECTION (1u << 1u)
#define CURLHELP_CURL       (1u << 2u)
#define CURLHELP_DEPRECATED (1u << 3u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_DEPRECATED`

```
#define CURLHELP_CURL       (1u << 2u)
#define CURLHELP_DEPRECATED (1u << 3u)
#define CURLHELP_DNS        (1u << 4u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_DNS`

```
#define CURLHELP_DEPRECATED (1u << 3u)
#define CURLHELP_DNS        (1u << 4u)
#define CURLHELP_FILE       (1u << 5u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_FILE`

```
#define CURLHELP_DNS        (1u << 4u)
#define CURLHELP_FILE       (1u << 5u)
#define CURLHELP_FTP        (1u << 6u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_FTP`

```
#define CURLHELP_FILE       (1u << 5u)
#define CURLHELP_FTP        (1u << 6u)
#define CURLHELP_GLOBAL     (1u << 7u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_GLOBAL`

```
#define CURLHELP_FTP        (1u << 6u)
#define CURLHELP_GLOBAL     (1u << 7u)
#define CURLHELP_HTTP       (1u << 8u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_HTTP`

```
#define CURLHELP_GLOBAL     (1u << 7u)
#define CURLHELP_HTTP       (1u << 8u)
#define CURLHELP_IMAP       (1u << 9u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_IMAP`

```
#define CURLHELP_HTTP       (1u << 8u)
#define CURLHELP_IMAP       (1u << 9u)
#define CURLHELP_IMPORTANT  (1u << 10u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_IMPORTANT`

```
#define CURLHELP_IMAP       (1u << 9u)
#define CURLHELP_IMPORTANT  (1u << 10u)
#define CURLHELP_LDAP       (1u << 11u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_LDAP`

```
#define CURLHELP_IMPORTANT  (1u << 10u)
#define CURLHELP_LDAP       (1u << 11u)
#define CURLHELP_OUTPUT     (1u << 12u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_OUTPUT`

```
#define CURLHELP_LDAP       (1u << 11u)
#define CURLHELP_OUTPUT     (1u << 12u)
#define CURLHELP_POP3       (1u << 13u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_POP3`

```
#define CURLHELP_OUTPUT     (1u << 12u)
#define CURLHELP_POP3       (1u << 13u)
#define CURLHELP_POST       (1u << 14u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_POST`

```
#define CURLHELP_POP3       (1u << 13u)
#define CURLHELP_POST       (1u << 14u)
#define CURLHELP_PROXY      (1u << 15u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_PROXY`

```
#define CURLHELP_POST       (1u << 14u)
#define CURLHELP_PROXY      (1u << 15u)
#define CURLHELP_SCP        (1u << 16u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_SCP`

```
#define CURLHELP_PROXY      (1u << 15u)
#define CURLHELP_SCP        (1u << 16u)
#define CURLHELP_SFTP       (1u << 17u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_SFTP`

```
#define CURLHELP_SCP        (1u << 16u)
#define CURLHELP_SFTP       (1u << 17u)
#define CURLHELP_SMTP       (1u << 18u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_SMTP`

```
#define CURLHELP_SFTP       (1u << 17u)
#define CURLHELP_SMTP       (1u << 18u)
#define CURLHELP_SSH        (1u << 19u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_SSH`

```
#define CURLHELP_SMTP       (1u << 18u)
#define CURLHELP_SSH        (1u << 19u)
#define CURLHELP_TELNET     (1u << 20u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_TELNET`

```
#define CURLHELP_SSH        (1u << 19u)
#define CURLHELP_TELNET     (1u << 20u)
#define CURLHELP_TFTP       (1u << 21u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_TFTP`

```
#define CURLHELP_TELNET     (1u << 20u)
#define CURLHELP_TFTP       (1u << 21u)
#define CURLHELP_TIMEOUT    (1u << 22u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_TIMEOUT`

```
#define CURLHELP_TFTP       (1u << 21u)
#define CURLHELP_TIMEOUT    (1u << 22u)
#define CURLHELP_TLS        (1u << 23u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_TLS`

```
#define CURLHELP_TIMEOUT    (1u << 22u)
#define CURLHELP_TLS        (1u << 23u)
#define CURLHELP_UPLOAD     (1u << 24u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_UPLOAD`

```
#define CURLHELP_TLS        (1u << 23u)
#define CURLHELP_UPLOAD     (1u << 24u)
#define CURLHELP_VERBOSE    (1u << 25u)
```

[↑ Back to docs](tool_help_h_docs.md)

### `CURLHELP_VERBOSE`

```
#define CURLHELP_UPLOAD     (1u << 24u)
#define CURLHELP_VERBOSE    (1u << 25u)

```

[↑ Back to docs](tool_help_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_help_h_docs.md)

### `categories`

```
  const char *desc;
  unsigned int categories;
};
```

[↑ Back to docs](tool_help_h_docs.md)

### `category`

```

void tool_help(char *category);
void tool_list_engines(void);
```

[↑ Back to docs](tool_help_h_docs.md)

### `char`

```

void tool_help(char *category);
void tool_list_engines(void);
```

[↑ Back to docs](tool_help_h_docs.md)

### `cmdline`

```
 ------------------------------------------------------------
  make -C docs/cmdline-opts listcats
 */
```

[↑ Back to docs](tool_help_h_docs.md)

### `command`

```
/*
 * The bitmask output is generated with the following command
 ------------------------------------------------------------
```

[↑ Back to docs](tool_help_h_docs.md)

### `const`

```
struct helptxt {
  const char *opt;
  const char *desc;
```

[↑ Back to docs](tool_help_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_help_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_help_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_help_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_help_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_help_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_help_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_TOOL_HELP_H
#define HEADER_CURL_TOOL_HELP_H
/***************************************************************************
```

[↑ Back to docs](tool_help_h_docs.md)

### `desc`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_help_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_help_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_help_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_help_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_help_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_help_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_help_h_docs.md)

### `endif`

```

#endif /* HEADER_CURL_TOOL_HELP_H */

```

[↑ Back to docs](tool_help_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_help_h_docs.md)

### `extern`

```

extern const struct helptxt helptext[];

```

[↑ Back to docs](tool_help_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_help_h_docs.md)

### `following`

```
/*
 * The bitmask output is generated with the following command
 ------------------------------------------------------------
```

[↑ Back to docs](tool_help_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_help_h_docs.md)


## G

### `generated`

```
/*
 * The bitmask output is generated with the following command
 ------------------------------------------------------------
```

[↑ Back to docs](tool_help_h_docs.md)


## H

### `HEADER_CURL_TOOL_HELP_H`

```
#ifndef HEADER_CURL_TOOL_HELP_H
#define HEADER_CURL_TOOL_HELP_H
```

[↑ Back to docs](tool_help_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_help_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_help_h_docs.md)

### `helptext`

```

extern const struct helptxt helptext[];

```

[↑ Back to docs](tool_help_h_docs.md)

### `helptxt`

```

struct helptxt {
  const char *opt;
```

[↑ Back to docs](tool_help_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_help_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_help_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_help_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_TOOL_HELP_H
#define HEADER_CURL_TOOL_HELP_H
```

[↑ Back to docs](tool_help_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_help_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_help_h_docs.md)

### `int`

```
  const char *desc;
  unsigned int categories;
};
```

[↑ Back to docs](tool_help_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_help_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_help_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_help_h_docs.md)

### `listcats`

```
 ------------------------------------------------------------
  make -C docs/cmdline-opts listcats
 */
```

[↑ Back to docs](tool_help_h_docs.md)


## M

### `make`

```
 ------------------------------------------------------------
  make -C docs/cmdline-opts listcats
 */
```

[↑ Back to docs](tool_help_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_help_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_help_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_help_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_help_h_docs.md)

### `opts`

```
 ------------------------------------------------------------
  make -C docs/cmdline-opts listcats
 */
```

[↑ Back to docs](tool_help_h_docs.md)

### `output`

```
/*
 * The bitmask output is generated with the following command
 ------------------------------------------------------------
```

[↑ Back to docs](tool_help_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_help_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_help_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_help_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_help_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_help_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_help_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_help_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_help_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_help_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_help_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_help_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_help_h_docs.md)

### `struct`

```

struct helptxt {
  const char *opt;
```

[↑ Back to docs](tool_help_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_help_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_help_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_help_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_help_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_help_h_docs.md)

### `tool_help`

```

void tool_help(char *category);
void tool_list_engines(void);
```

[↑ Back to docs](tool_help_h_docs.md)

### `tool_list_engines`

```
void tool_help(char *category);
void tool_list_engines(void);
void tool_version_info(void);
```

[↑ Back to docs](tool_help_h_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_help_h_docs.md)

### `tool_version_info`

```
void tool_list_engines(void);
void tool_version_info(void);

```

[↑ Back to docs](tool_help_h_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_help_h_docs.md)

### `unsigned`

```
  const char *desc;
  unsigned int categories;
};
```

[↑ Back to docs](tool_help_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_help_h_docs.md)


## V

### `void`

```

void tool_help(char *category);
void tool_list_engines(void);
```

[↑ Back to docs](tool_help_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_help_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_help_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_help_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_help_h_docs.md)

### `with`

```
/*
 * The bitmask output is generated with the following command
 ------------------------------------------------------------
```

[↑ Back to docs](tool_help_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_help_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_help_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
