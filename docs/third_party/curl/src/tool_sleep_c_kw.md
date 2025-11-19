# Keywords Index: tool_sleep.c

**Source:** `third_party/curl/src/tool_sleep.c`
**Total Keywords:** 96

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_sleep_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_sleep_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_sleep_c_docs.md)


## D

### `DWORD`

```
#elif defined(_WIN32)
  Sleep((DWORD)ms);
#elif defined(HAVE_POLL_FINE)
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `defined`

```
#  include <sys/select.h>
#elif defined(HAVE_UNISTD_H)
#  include <unistd.h>
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `delay`

```
#if defined(MSDOS)
  delay(ms);
#elif defined(_WIN32)
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `dos`

```
#ifdef MSDOS
#  include <dos.h>
#endif
```

[↑ Back to docs](tool_sleep_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `elif`

```
#  include <sys/select.h>
#elif defined(HAVE_UNISTD_H)
#  include <unistd.h>
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `else`

```
  (void)poll((void *)0, 0, (int)ms);
#else
  struct timeval timeout;
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `endif`

```
#  include <unistd.h>
#endif

```

[↑ Back to docs](tool_sleep_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_sleep_c_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_sleep_c_docs.md)


## H

### `HAVE_POLL_FINE`

```
  Sleep((DWORD)ms);
#elif defined(HAVE_POLL_FINE)
  (void)poll((void *)0, 0, (int)ms);
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `HAVE_POLL_H`

```

#ifdef HAVE_POLL_H
#  include <poll.h>
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `HAVE_SYS_POLL_H`

```
#  include <poll.h>
#elif defined(HAVE_SYS_POLL_H)
#  include <sys/poll.h>
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `HAVE_SYS_SELECT_H`

```

#ifdef HAVE_SYS_SELECT_H
#  include <sys/select.h>
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `HAVE_UNISTD_H`

```
#  include <sys/select.h>
#elif defined(HAVE_UNISTD_H)
#  include <unistd.h>
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_sleep_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `ifdef`

```

#ifdef HAVE_SYS_SELECT_H
#  include <sys/select.h>
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_sleep_c_docs.md)

### `int`

```
#elif defined(HAVE_POLL_FINE)
  (void)poll((void *)0, 0, (int)ms);
#else
```

[↑ Back to docs](tool_sleep_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_sleep_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_sleep_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `long`

```

void tool_go_sleep(long ms)
{
```

[↑ Back to docs](tool_sleep_c_docs.md)


## M

### `MSDOS`

```

#ifdef MSDOS
#  include <dos.h>
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_sleep_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_sleep_c_docs.md)


## N

### `NULL`

```
  timeout.tv_usec = (int)ms * 1000;
  select(0, NULL,  NULL, NULL, &timeout);
#endif
```

[↑ Back to docs](tool_sleep_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_sleep_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `poll`

```
#ifdef HAVE_POLL_H
#  include <poll.h>
#elif defined(HAVE_SYS_POLL_H)
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_sleep_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_sleep_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `Sleep`

```
#elif defined(_WIN32)
  Sleep((DWORD)ms);
#elif defined(HAVE_POLL_FINE)
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `select`

```
#ifdef HAVE_SYS_SELECT_H
#  include <sys/select.h>
#elif defined(HAVE_UNISTD_H)
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `struct`

```
#else
  struct timeval timeout;
  timeout.tv_sec = ms / 1000L;
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `sys`

```
#ifdef HAVE_SYS_SELECT_H
#  include <sys/select.h>
#elif defined(HAVE_UNISTD_H)
```

[↑ Back to docs](tool_sleep_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `timeout`

```
#else
  struct timeval timeout;
  timeout.tv_sec = ms / 1000L;
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `timeval`

```
#else
  struct timeval timeout;
  timeout.tv_sec = ms / 1000L;
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `tool_go_sleep`

```

void tool_go_sleep(long ms)
{
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_sleep_c_docs.md)

### `tool_sleep`

```

#include "tool_sleep.h"

```

[↑ Back to docs](tool_sleep_c_docs.md)

### `tv_sec`

```
  struct timeval timeout;
  timeout.tv_sec = ms / 1000L;
  ms = ms % 1000L;
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `tv_usec`

```
  ms = ms % 1000L;
  timeout.tv_usec = (int)ms * 1000;
  select(0, NULL,  NULL, NULL, &timeout);
```

[↑ Back to docs](tool_sleep_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `unistd`

```
#elif defined(HAVE_UNISTD_H)
#  include <unistd.h>
#endif
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_sleep_c_docs.md)


## V

### `void`

```

void tool_go_sleep(long ms)
{
```

[↑ Back to docs](tool_sleep_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_sleep_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_sleep_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_sleep_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
