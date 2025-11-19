# Keywords Index: timediff.h

**Source:** `third_party/curl/lib/timediff.h`
**Total Keywords:** 110

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](timediff_h_docs.md)

### `accuracy`

```
/* Use a larger type even for 32-bit time_t systems so that we can keep
   microsecond accuracy in it */
typedef curl_off_t timediff_t;
```

[↑ Back to docs](timediff_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](timediff_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](timediff_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](timediff_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](timediff_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](timediff_h_docs.md)

### `bit`

```

/* Use a larger type even for 32-bit time_t systems so that we can keep
   microsecond accuracy in it */
```

[↑ Back to docs](timediff_h_docs.md)

### `blocking`

```
 * Return values:
 *    NULL IF tv is NULL or ms < 0 (eg. no timeout -> blocking select)
 *    tv with 0 in both fields IF ms == 0 (eg. 0ms timeout ->...
```

[↑ Back to docs](timediff_h_docs.md)

### `both`

```
 *    NULL IF tv is NULL or ms < 0 (eg. no timeout -> blocking select)
 *    tv with 0 in both fields IF ms == 0 (eg. 0ms timeout -> polling select)
 ...
```

[↑ Back to docs](timediff_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](timediff_h_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
typedef curl_off_t timediff_t;
#define CURL_FORMAT_TIMEDIFF_T CURL_FORMAT_CURL_OFF_T

```

[↑ Back to docs](timediff_h_docs.md)

### `CURL_FORMAT_TIMEDIFF_T`

```
typedef curl_off_t timediff_t;
#define CURL_FORMAT_TIMEDIFF_T CURL_FORMAT_CURL_OFF_T

```

[↑ Back to docs](timediff_h_docs.md)

### `CURL_OFF_T_MAX`

```

#define TIMEDIFF_T_MAX CURL_OFF_T_MAX
#define TIMEDIFF_T_MIN CURL_OFF_T_MIN
```

[↑ Back to docs](timediff_h_docs.md)

### `CURL_OFF_T_MIN`

```
#define TIMEDIFF_T_MAX CURL_OFF_T_MAX
#define TIMEDIFF_T_MIN CURL_OFF_T_MIN

```

[↑ Back to docs](timediff_h_docs.md)

### `Converts`

```
/*
 * Converts number of milliseconds into a timeval structure.
 *
```

[↑ Back to docs](timediff_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](timediff_h_docs.md)

### `can`

```

/* Use a larger type even for 32-bit time_t systems so that we can keep
   microsecond accuracy in it */
```

[↑ Back to docs](timediff_h_docs.md)

### `converted`

```
 *    tv with 0 in both fields IF ms == 0 (eg. 0ms timeout -> polling select)
 *    tv with converted fields IF ms > 0 (eg. >0ms timeout -> waiting se...
```

[↑ Back to docs](timediff_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](timediff_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](timediff_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](timediff_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](timediff_h_docs.md)

### `curl_off_t`

```
   microsecond accuracy in it */
typedef curl_off_t timediff_t;
#define CURL_FORMAT_TIMEDIFF_T CURL_FORMAT_CURL_OFF_T
```

[↑ Back to docs](timediff_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](timediff_h_docs.md)

### `curlx_mstotv`

```
 */
struct timeval *curlx_mstotv(struct timeval *tv, timediff_t ms);

```

[↑ Back to docs](timediff_h_docs.md)

### `curlx_tvtoms`

```
 */
timediff_t curlx_tvtoms(struct timeval *tv);

```

[↑ Back to docs](timediff_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](timediff_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](timediff_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_TIMEDIFF_H
#define HEADER_CURL_TIMEDIFF_H
/***************************************************************************
```

[↑ Back to docs](timediff_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](timediff_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](timediff_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](timediff_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](timediff_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](timediff_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](timediff_h_docs.md)

### `endif`

```

#endif /* HEADER_CURL_TIMEDIFF_H */

```

[↑ Back to docs](timediff_h_docs.md)

### `even`

```

/* Use a larger type even for 32-bit time_t systems so that we can keep
   microsecond accuracy in it */
```

[↑ Back to docs](timediff_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](timediff_h_docs.md)


## F

### `fields`

```
 *    NULL IF tv is NULL or ms < 0 (eg. no timeout -> blocking select)
 *    tv with 0 in both fields IF ms == 0 (eg. 0ms timeout -> polling select)
 ...
```

[↑ Back to docs](timediff_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](timediff_h_docs.md)

### `for`

```

/* Use a larger type even for 32-bit time_t systems so that we can keep
   microsecond accuracy in it */
```

[↑ Back to docs](timediff_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](timediff_h_docs.md)


## H

### `HEADER_CURL_TIMEDIFF_H`

```
#ifndef HEADER_CURL_TIMEDIFF_H
#define HEADER_CURL_TIMEDIFF_H
```

[↑ Back to docs](timediff_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](timediff_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](timediff_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](timediff_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](timediff_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](timediff_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_TIMEDIFF_H
#define HEADER_CURL_TIMEDIFF_H
```

[↑ Back to docs](timediff_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](timediff_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](timediff_h_docs.md)

### `into`

```
/*
 * Converts number of milliseconds into a timeval structure.
 *
```

[↑ Back to docs](timediff_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](timediff_h_docs.md)

### `keep`

```

/* Use a larger type even for 32-bit time_t systems so that we can keep
   microsecond accuracy in it */
```

[↑ Back to docs](timediff_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](timediff_h_docs.md)

### `larger`

```

/* Use a larger type even for 32-bit time_t systems so that we can keep
   microsecond accuracy in it */
```

[↑ Back to docs](timediff_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](timediff_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](timediff_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](timediff_h_docs.md)

### `microsecond`

```
/* Use a larger type even for 32-bit time_t systems so that we can keep
   microsecond accuracy in it */
typedef curl_off_t timediff_t;
```

[↑ Back to docs](timediff_h_docs.md)

### `milliseconds`

```
/*
 * Converts number of milliseconds into a timeval structure.
 *
```

[↑ Back to docs](timediff_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](timediff_h_docs.md)


## N

### `NULL`

```
 * Return values:
 *    NULL IF tv is NULL or ms < 0 (eg. no timeout -> blocking select)
 *    tv with 0 in both fields IF ms == 0 (eg. 0ms timeout ->...
```

[↑ Back to docs](timediff_h_docs.md)

### `number`

```
/*
 * Converts number of milliseconds into a timeval structure.
 *
```

[↑ Back to docs](timediff_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](timediff_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](timediff_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](timediff_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](timediff_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](timediff_h_docs.md)

### `polling`

```
 *    NULL IF tv is NULL or ms < 0 (eg. no timeout -> blocking select)
 *    tv with 0 in both fields IF ms == 0 (eg. 0ms timeout -> polling select)
 ...
```

[↑ Back to docs](timediff_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](timediff_h_docs.md)


## R

### `Return`

```
 *
 * Return values:
 *    NULL IF tv is NULL or ms < 0 (eg. no timeout -> blocking select)
```

[↑ Back to docs](timediff_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](timediff_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](timediff_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](timediff_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](timediff_h_docs.md)

### `select`

```
 * Return values:
 *    NULL IF tv is NULL or ms < 0 (eg. no timeout -> blocking select)
 *    tv with 0 in both fields IF ms == 0 (eg. 0ms timeout ->...
```

[↑ Back to docs](timediff_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](timediff_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](timediff_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](timediff_h_docs.md)

### `struct`

```
/*
 * Converts number of milliseconds into a timeval structure.
 *
```

[↑ Back to docs](timediff_h_docs.md)

### `structure`

```
/*
 * Converts number of milliseconds into a timeval structure.
 *
```

[↑ Back to docs](timediff_h_docs.md)

### `systems`

```

/* Use a larger type even for 32-bit time_t systems so that we can keep
   microsecond accuracy in it */
```

[↑ Back to docs](timediff_h_docs.md)


## T

### `TIMEDIFF_T_MAX`

```

#define TIMEDIFF_T_MAX CURL_OFF_T_MAX
#define TIMEDIFF_T_MIN CURL_OFF_T_MIN
```

[↑ Back to docs](timediff_h_docs.md)

### `TIMEDIFF_T_MIN`

```
#define TIMEDIFF_T_MAX CURL_OFF_T_MAX
#define TIMEDIFF_T_MIN CURL_OFF_T_MIN

```

[↑ Back to docs](timediff_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](timediff_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](timediff_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](timediff_h_docs.md)

### `that`

```

/* Use a larger type even for 32-bit time_t systems so that we can keep
   microsecond accuracy in it */
```

[↑ Back to docs](timediff_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](timediff_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](timediff_h_docs.md)

### `time_t`

```

/* Use a larger type even for 32-bit time_t systems so that we can keep
   microsecond accuracy in it */
```

[↑ Back to docs](timediff_h_docs.md)

### `timediff_t`

```
   microsecond accuracy in it */
typedef curl_off_t timediff_t;
#define CURL_FORMAT_TIMEDIFF_T CURL_FORMAT_CURL_OFF_T
```

[↑ Back to docs](timediff_h_docs.md)

### `timeout`

```
 * Return values:
 *    NULL IF tv is NULL or ms < 0 (eg. no timeout -> blocking select)
 *    tv with 0 in both fields IF ms == 0 (eg. 0ms timeout ->...
```

[↑ Back to docs](timediff_h_docs.md)

### `timeval`

```
/*
 * Converts number of milliseconds into a timeval structure.
 *
```

[↑ Back to docs](timediff_h_docs.md)

### `type`

```

/* Use a larger type even for 32-bit time_t systems so that we can keep
   microsecond accuracy in it */
```

[↑ Back to docs](timediff_h_docs.md)

### `typedef`

```
   microsecond accuracy in it */
typedef curl_off_t timediff_t;
#define CURL_FORMAT_TIMEDIFF_T CURL_FORMAT_CURL_OFF_T
```

[↑ Back to docs](timediff_h_docs.md)


## U

### `Use`

```

/* Use a larger type even for 32-bit time_t systems so that we can keep
   microsecond accuracy in it */
```

[↑ Back to docs](timediff_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](timediff_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](timediff_h_docs.md)


## V

### `values`

```
 *
 * Return values:
 *    NULL IF tv is NULL or ms < 0 (eg. no timeout -> blocking select)
```

[↑ Back to docs](timediff_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](timediff_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](timediff_h_docs.md)

### `waiting`

```
 *    tv with 0 in both fields IF ms == 0 (eg. 0ms timeout -> polling select)
 *    tv with converted fields IF ms > 0 (eg. >0ms timeout -> waiting se...
```

[↑ Back to docs](timediff_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](timediff_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](timediff_h_docs.md)

### `with`

```
 *    NULL IF tv is NULL or ms < 0 (eg. no timeout -> blocking select)
 *    tv with 0 in both fields IF ms == 0 (eg. 0ms timeout -> polling select)
 ...
```

[↑ Back to docs](timediff_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](timediff_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](timediff_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
