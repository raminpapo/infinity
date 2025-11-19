# Keywords Index: tool_cb_prg.h

**Source:** `third_party/curl/src/tool_cb_prg.h`
**Total Keywords:** 104

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_prg_h_docs.md)


## B

### `bar`

```
  unsigned int tick;
  int bar;
  int barmove;
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `barmove`

```
  int bar;
  int barmove;
};
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_prg_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `CURLOPT_PROGRESSFUNCTION`

```
/*
** callback for CURLOPT_PROGRESSFUNCTION
*/
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `CURL_PROGRESS_BAR`

```
#define CURL_PROGRESS_STATS 0 /* default progress display */
#define CURL_PROGRESS_BAR   1

```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `CURL_PROGRESS_STATS`

```

#define CURL_PROGRESS_STATS 0 /* default progress display */
#define CURL_PROGRESS_BAR   1
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `callback`

```
/*
** callback for CURLOPT_PROGRESSFUNCTION
*/
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `calls`

```
struct ProgressData {
  int         calls;
  curl_off_t  prev;
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `clientp`

```

int tool_progress_cb(void *clientp,
                     curl_off_t dltotal, curl_off_t dlnow,
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `config`

```
void progressbarinit(struct ProgressData *bar,
                     struct OperationConfig *config);

```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `curl_off_t`

```
  int         calls;
  curl_off_t  prev;
  struct timeval prevtime;
```

[↑ Back to docs](tool_cb_prg_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `default`

```

#define CURL_PROGRESS_STATS 0 /* default progress display */
#define CURL_PROGRESS_BAR   1
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_TOOL_CB_PRG_H
#define HEADER_CURL_TOOL_CB_PRG_H
/***************************************************************************
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `display`

```

#define CURL_PROGRESS_STATS 0 /* default progress display */
#define CURL_PROGRESS_BAR   1
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `dlnow`

```
int tool_progress_cb(void *clientp,
                     curl_off_t dltotal, curl_off_t dlnow,
                     curl_off_t ultotal, curl_off_t uln...
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `dltotal`

```
int tool_progress_cb(void *clientp,
                     curl_off_t dltotal, curl_off_t dlnow,
                     curl_off_t ultotal, curl_off_t uln...
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_prg_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `endif`

```

#endif /* HEADER_CURL_TOOL_CB_PRG_H */

```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `everything`

```
  int         width;
  FILE       *out;  /* where to write everything to */
  curl_off_t  initial_size;
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_prg_h_docs.md)


## F

### `FILE`

```
  int         width;
  FILE       *out;  /* where to write everything to */
  curl_off_t  initial_size;
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `for`

```
/*
** callback for CURLOPT_PROGRESSFUNCTION
*/
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_cb_prg_h_docs.md)


## H

### `HEADER_CURL_TOOL_CB_PRG_H`

```
#ifndef HEADER_CURL_TOOL_CB_PRG_H
#define HEADER_CURL_TOOL_CB_PRG_H
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_prg_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_TOOL_CB_PRG_H
#define HEADER_CURL_TOOL_CB_PRG_H
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `initial_size`

```
  FILE       *out;  /* where to write everything to */
  curl_off_t  initial_size;
  unsigned int tick;
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `int`

```
struct ProgressData {
  int         calls;
  curl_off_t  prev;
```

[↑ Back to docs](tool_cb_prg_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_prg_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_prg_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_prg_h_docs.md)


## O

### `OperationConfig`

```

struct OperationConfig;

```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `out`

```
  int         width;
  FILE       *out;  /* where to write everything to */
  curl_off_t  initial_size;
```

[↑ Back to docs](tool_cb_prg_h_docs.md)


## P

### `ProgressData`

```

struct ProgressData {
  int         calls;
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `prev`

```
  int         calls;
  curl_off_t  prev;
  struct timeval prevtime;
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `prevtime`

```
  curl_off_t  prev;
  struct timeval prevtime;
  int         width;
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `progress`

```

#define CURL_PROGRESS_STATS 0 /* default progress display */
#define CURL_PROGRESS_BAR   1
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `progressbarinit`

```

void progressbarinit(struct ProgressData *bar,
                     struct OperationConfig *config);
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_prg_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_prg_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `struct`

```

struct ProgressData {
  int         calls;
```

[↑ Back to docs](tool_cb_prg_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `tick`

```
  curl_off_t  initial_size;
  unsigned int tick;
  int bar;
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `timeval`

```
  curl_off_t  prev;
  struct timeval prevtime;
  int         width;
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `tool_progress_cb`

```

int tool_progress_cb(void *clientp,
                     curl_off_t dltotal, curl_off_t dlnow,
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_cb_prg_h_docs.md)


## U

### `ulnow`

```
                     curl_off_t dltotal, curl_off_t dlnow,
                     curl_off_t ultotal, curl_off_t ulnow);

```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `ultotal`

```
                     curl_off_t dltotal, curl_off_t dlnow,
                     curl_off_t ultotal, curl_off_t ulnow);

```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `unsigned`

```
  curl_off_t  initial_size;
  unsigned int tick;
  int bar;
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_prg_h_docs.md)


## V

### `void`

```

void progressbarinit(struct ProgressData *bar,
                     struct OperationConfig *config);
```

[↑ Back to docs](tool_cb_prg_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `where`

```
  int         width;
  FILE       *out;  /* where to write everything to */
  curl_off_t  initial_size;
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `width`

```
  struct timeval prevtime;
  int         width;
  FILE       *out;  /* where to write everything to */
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `write`

```
  int         width;
  FILE       *out;  /* where to write everything to */
  curl_off_t  initial_size;
```

[↑ Back to docs](tool_cb_prg_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_prg_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_prg_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
