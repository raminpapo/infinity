# Keywords Index: tool_easysrc.h

**Source:** `third_party/curl/src/tool_easysrc.h`
**Total Keywords:** 123

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_easysrc_h_docs.md)


## B

### `Build`

```
extern struct slist_wc *easysrc_decl; /* Variable declarations */
extern struct slist_wc *easysrc_data; /* Build slists, forms etc. */
extern struct s...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `bupf`

```
extern CURLcode easysrc_init(void);
extern CURLcode easysrc_add(struct slist_wc **plist, const char *bupf);
extern CURLcode easysrc_addf(struct slist_...
```

[↑ Back to docs](tool_easysrc_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `CURLE_OK`

```

#define easysrc_init() CURLE_OK
#define easysrc_cleanup()
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `CURL_DISABLE_LIBCURL_OPTION`

```
#include "tool_setup.h"
#ifndef CURL_DISABLE_LIBCURL_OPTION

```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `CURL_PRINTF`

```
extern CURLcode easysrc_addf(struct slist_wc **plist,
                             const char *fmt, ...) CURL_PRINTF(2, 3);
extern CURLcode easysrc_pe...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `CURLcode`

```

extern CURLcode easysrc_init(void);
extern CURLcode easysrc_add(struct slist_wc **plist, const char *bupf);
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `Clean`

```
extern struct slist_wc *easysrc_toohard; /* Unconvertible setopt */
extern struct slist_wc *easysrc_clean;  /* Clean up (reverse order) */

```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `calls`

```
extern struct slist_wc *easysrc_data; /* Build slists, forms etc. */
extern struct slist_wc *easysrc_code; /* Setopt calls etc. */
extern struct slist...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `char`

```
extern CURLcode easysrc_init(void);
extern CURLcode easysrc_add(struct slist_wc **plist, const char *bupf);
extern CURLcode easysrc_addf(struct slist_...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `code`

```

/* global variable declarations, for easy-interface source code generation */

```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `config`

```

void dumpeasysrc(struct GlobalConfig *config);

```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `const`

```
extern CURLcode easysrc_init(void);
extern CURLcode easysrc_add(struct slist_wc **plist, const char *bupf);
extern CURLcode easysrc_addf(struct slist_...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `curl_mime`

```

extern int easysrc_mime_count;  /* Number of curl_mime variables */
extern int easysrc_slist_count; /* Number of curl_slist variables */
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `curl_slist`

```
extern int easysrc_mime_count;  /* Number of curl_mime variables */
extern int easysrc_slist_count; /* Number of curl_slist variables */

```

[↑ Back to docs](tool_easysrc_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `declarations`

```

/* global variable declarations, for easy-interface source code generation */

```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_TOOL_EASYSRC_H
#define HEADER_CURL_TOOL_EASYSRC_H
/***************************************************************************
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `defined`

```

#else /* CURL_DISABLE_LIBCURL_OPTION is defined */

```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `dumpeasysrc`

```

void dumpeasysrc(struct GlobalConfig *config);

```

[↑ Back to docs](tool_easysrc_h_docs.md)


## E

### `easy`

```

/* global variable declarations, for easy-interface source code generation */

```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `easysrc_add`

```
extern CURLcode easysrc_init(void);
extern CURLcode easysrc_add(struct slist_wc **plist, const char *bupf);
extern CURLcode easysrc_addf(struct slist_...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `easysrc_addf`

```
extern CURLcode easysrc_add(struct slist_wc **plist, const char *bupf);
extern CURLcode easysrc_addf(struct slist_wc **plist,
                        ...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `easysrc_clean`

```
extern struct slist_wc *easysrc_toohard; /* Unconvertible setopt */
extern struct slist_wc *easysrc_clean;  /* Clean up (reverse order) */

```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `easysrc_cleanup`

```
extern CURLcode easysrc_perform(void);
extern CURLcode easysrc_cleanup(void);

```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `easysrc_code`

```
extern struct slist_wc *easysrc_data; /* Build slists, forms etc. */
extern struct slist_wc *easysrc_code; /* Setopt calls etc. */
extern struct slist...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `easysrc_data`

```
extern struct slist_wc *easysrc_decl; /* Variable declarations */
extern struct slist_wc *easysrc_data; /* Build slists, forms etc. */
extern struct s...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `easysrc_decl`

```

extern struct slist_wc *easysrc_decl; /* Variable declarations */
extern struct slist_wc *easysrc_data; /* Build slists, forms etc. */
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `easysrc_init`

```

extern CURLcode easysrc_init(void);
extern CURLcode easysrc_add(struct slist_wc **plist, const char *bupf);
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `easysrc_mime_count`

```

extern int easysrc_mime_count;  /* Number of curl_mime variables */
extern int easysrc_slist_count; /* Number of curl_slist variables */
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `easysrc_perform`

```
                             const char *fmt, ...) CURL_PRINTF(2, 3);
extern CURLcode easysrc_perform(void);
extern CURLcode easysrc_cleanup(void);
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `easysrc_slist_count`

```
extern int easysrc_mime_count;  /* Number of curl_mime variables */
extern int easysrc_slist_count; /* Number of curl_slist variables */

```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `easysrc_toohard`

```
extern struct slist_wc *easysrc_code; /* Setopt calls etc. */
extern struct slist_wc *easysrc_toohard; /* Unconvertible setopt */
extern struct slist_...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `else`

```

#else /* CURL_DISABLE_LIBCURL_OPTION is defined */

```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `endif`

```

#endif /* CURL_DISABLE_LIBCURL_OPTION */

```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `etc`

```
extern struct slist_wc *easysrc_decl; /* Variable declarations */
extern struct slist_wc *easysrc_data; /* Build slists, forms etc. */
extern struct s...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `extern`

```

extern struct slist_wc *easysrc_decl; /* Variable declarations */
extern struct slist_wc *easysrc_data; /* Build slists, forms etc. */
```

[↑ Back to docs](tool_easysrc_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `fmt`

```
extern CURLcode easysrc_addf(struct slist_wc **plist,
                             const char *fmt, ...) CURL_PRINTF(2, 3);
extern CURLcode easysrc_pe...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `for`

```

/* global variable declarations, for easy-interface source code generation */

```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `forms`

```
extern struct slist_wc *easysrc_decl; /* Variable declarations */
extern struct slist_wc *easysrc_data; /* Build slists, forms etc. */
extern struct s...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_easysrc_h_docs.md)


## G

### `GlobalConfig`

```

void dumpeasysrc(struct GlobalConfig *config);

```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `generation`

```

/* global variable declarations, for easy-interface source code generation */

```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `global`

```

/* global variable declarations, for easy-interface source code generation */

```

[↑ Back to docs](tool_easysrc_h_docs.md)


## H

### `HEADER_CURL_TOOL_EASYSRC_H`

```
#ifndef HEADER_CURL_TOOL_EASYSRC_H
#define HEADER_CURL_TOOL_EASYSRC_H
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_easysrc_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_TOOL_EASYSRC_H
#define HEADER_CURL_TOOL_EASYSRC_H
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"
#ifndef CURL_DISABLE_LIBCURL_OPTION
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `int`

```

/* global variable declarations, for easy-interface source code generation */

```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `interface`

```

/* global variable declarations, for easy-interface source code generation */

```

[↑ Back to docs](tool_easysrc_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_easysrc_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_easysrc_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_easysrc_h_docs.md)


## N

### `Number`

```

extern int easysrc_mime_count;  /* Number of curl_mime variables */
extern int easysrc_slist_count; /* Number of curl_slist variables */
```

[↑ Back to docs](tool_easysrc_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `order`

```
extern struct slist_wc *easysrc_toohard; /* Unconvertible setopt */
extern struct slist_wc *easysrc_clean;  /* Clean up (reverse order) */

```

[↑ Back to docs](tool_easysrc_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `plist`

```
extern CURLcode easysrc_init(void);
extern CURLcode easysrc_add(struct slist_wc **plist, const char *bupf);
extern CURLcode easysrc_addf(struct slist_...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_easysrc_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `reverse`

```
extern struct slist_wc *easysrc_toohard; /* Unconvertible setopt */
extern struct slist_wc *easysrc_clean;  /* Clean up (reverse order) */

```

[↑ Back to docs](tool_easysrc_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `Setopt`

```
extern struct slist_wc *easysrc_data; /* Build slists, forms etc. */
extern struct slist_wc *easysrc_code; /* Setopt calls etc. */
extern struct slist...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `setopt`

```
extern struct slist_wc *easysrc_code; /* Setopt calls etc. */
extern struct slist_wc *easysrc_toohard; /* Unconvertible setopt */
extern struct slist_...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `slist_wc`

```

extern struct slist_wc *easysrc_decl; /* Variable declarations */
extern struct slist_wc *easysrc_data; /* Build slists, forms etc. */
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `slists`

```
extern struct slist_wc *easysrc_decl; /* Variable declarations */
extern struct slist_wc *easysrc_data; /* Build slists, forms etc. */
extern struct s...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `source`

```

/* global variable declarations, for easy-interface source code generation */

```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `struct`

```

extern struct slist_wc *easysrc_decl; /* Variable declarations */
extern struct slist_wc *easysrc_data; /* Build slists, forms etc. */
```

[↑ Back to docs](tool_easysrc_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"
#ifndef CURL_DISABLE_LIBCURL_OPTION
```

[↑ Back to docs](tool_easysrc_h_docs.md)


## U

### `Unconvertible`

```
extern struct slist_wc *easysrc_code; /* Setopt calls etc. */
extern struct slist_wc *easysrc_toohard; /* Unconvertible setopt */
extern struct slist_...
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_easysrc_h_docs.md)


## V

### `Variable`

```

extern struct slist_wc *easysrc_decl; /* Variable declarations */
extern struct slist_wc *easysrc_data; /* Build slists, forms etc. */
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `variable`

```

/* global variable declarations, for easy-interface source code generation */

```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `variables`

```

extern int easysrc_mime_count;  /* Number of curl_mime variables */
extern int easysrc_slist_count; /* Number of curl_slist variables */
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `void`

```

extern CURLcode easysrc_init(void);
extern CURLcode easysrc_add(struct slist_wc **plist, const char *bupf);
```

[↑ Back to docs](tool_easysrc_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_easysrc_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_easysrc_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_easysrc_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
