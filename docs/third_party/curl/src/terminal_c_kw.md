# Keywords Index: terminal.c

**Source:** `third_party/curl/src/terminal.c`
**Total Keywords:** 140

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](terminal_c_docs.md)

### `Also`

```
 * get_terminal_columns() returns the number of columns in the current
 * terminal. It will return 79 on failure. Also, the number can be very big.
 *...
```

[↑ Back to docs](terminal_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](terminal_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](terminal_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](terminal_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](terminal_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](terminal_c_docs.md)

### `big`

```
 * get_terminal_columns() returns the number of columns in the current
 * terminal. It will return 79 on failure. Also, the number can be very big.
 *...
```

[↑ Back to docs](terminal_c_docs.md)


## C

### `COLUMNS`

```
  unsigned int width = 0;
  char *colp = curl_getenv("COLUMNS");
  if(colp) {
```

[↑ Back to docs](terminal_c_docs.md)

### `CONSOLE_SCREEN_BUFFER_INFO`

```
      HANDLE  stderr_hnd = GetStdHandle(STD_ERROR_HANDLE);
      CONSOLE_SCREEN_BUFFER_INFO console_info;

```

[↑ Back to docs](terminal_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](terminal_c_docs.md)

### `CURL_WINDOWS_APP`

```
      cols = (int)ts.ws_col;
#elif defined(_WIN32) && !defined(CURL_WINDOWS_APP)
    {
```

[↑ Back to docs](terminal_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](terminal_c_docs.md)

### `can`

```
 * get_terminal_columns() returns the number of columns in the current
 * terminal. It will return 79 on failure. Also, the number can be very big.
 *...
```

[↑ Back to docs](terminal_c_docs.md)

### `cause`

```
         * Do not use +1 to get the true screen-width since writing a
         * character at the right edge will cause a line wrap.
         */
```

[↑ Back to docs](terminal_c_docs.md)

### `char`

```
  unsigned int width = 0;
  char *colp = curl_getenv("COLUMNS");
  if(colp) {
```

[↑ Back to docs](terminal_c_docs.md)

### `character`

```
         * Do not use +1 to get the true screen-width since writing a
         * character at the right edge will cause a line wrap.
         */
```

[↑ Back to docs](terminal_c_docs.md)

### `colp`

```
  unsigned int width = 0;
  char *colp = curl_getenv("COLUMNS");
  if(colp) {
```

[↑ Back to docs](terminal_c_docs.md)

### `cols`

```
  if(!width) {
    int cols = 0;

```

[↑ Back to docs](terminal_c_docs.md)

### `columns`

```
/*
 * get_terminal_columns() returns the number of columns in the current
 * terminal. It will return 79 on failure. Also, the number can be very big.
```

[↑ Back to docs](terminal_c_docs.md)

### `console_info`

```
      HANDLE  stderr_hnd = GetStdHandle(STD_ERROR_HANDLE);
      CONSOLE_SCREEN_BUFFER_INFO console_info;

```

[↑ Back to docs](terminal_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](terminal_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](terminal_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](terminal_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](terminal_c_docs.md)

### `curl_free`

```
      width = (unsigned int)num;
    curl_free(colp);
  }
```

[↑ Back to docs](terminal_c_docs.md)

### `curl_getenv`

```
  unsigned int width = 0;
  char *colp = curl_getenv("COLUMNS");
  if(colp) {
```

[↑ Back to docs](terminal_c_docs.md)

### `current`

```
/*
 * get_terminal_columns() returns the number of columns in the current
 * terminal. It will return 79 on failure. Also, the number can be very big.
```

[↑ Back to docs](terminal_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](terminal_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](terminal_c_docs.md)

### `defined`

```
#  include <termios.h>
#elif defined(HAVE_TERMIO_H)
#  include <termio.h>
```

[↑ Back to docs](terminal_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](terminal_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](terminal_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](terminal_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](terminal_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](terminal_c_docs.md)


## E

### `edge`

```
         * Do not use +1 to get the true screen-width since writing a
         * character at the right edge will cause a line wrap.
         */
```

[↑ Back to docs](terminal_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](terminal_c_docs.md)

### `elif`

```
#  include <termios.h>
#elif defined(HAVE_TERMIO_H)
#  include <termio.h>
```

[↑ Back to docs](terminal_c_docs.md)

### `endif`

```
#include <sys/ioctl.h>
#endif

```

[↑ Back to docs](terminal_c_docs.md)

### `endptr`

```
  if(colp) {
    char *endptr;
    long num = strtol(colp, &endptr, 10);
```

[↑ Back to docs](terminal_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](terminal_c_docs.md)


## F

### `failure`

```
 * get_terminal_columns() returns the number of columns in the current
 * terminal. It will return 79 on failure. Also, the number can be very big.
 *...
```

[↑ Back to docs](terminal_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](terminal_c_docs.md)

### `for`

```
    width = 79;
  return width; /* 79 for unknown, might also be very small or very big */
}
```

[↑ Back to docs](terminal_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](terminal_c_docs.md)


## G

### `GetConsoleScreenBufferInfo`

```
      if((stderr_hnd != INVALID_HANDLE_VALUE) &&
         GetConsoleScreenBufferInfo(stderr_hnd, &console_info)) {
        /*
```

[↑ Back to docs](terminal_c_docs.md)

### `GetStdHandle`

```
    {
      HANDLE  stderr_hnd = GetStdHandle(STD_ERROR_HANDLE);
      CONSOLE_SCREEN_BUFFER_INFO console_info;
```

[↑ Back to docs](terminal_c_docs.md)

### `get`

```
/*
 * get_terminal_columns() returns the number of columns in the current
 * terminal. It will return 79 on failure. Also, the number can be very big.
```

[↑ Back to docs](terminal_c_docs.md)

### `get_terminal_columns`

```
/*
 * get_terminal_columns() returns the number of columns in the current
 * terminal. It will return 79 on failure. Also, the number can be very big.
```

[↑ Back to docs](terminal_c_docs.md)


## H

### `HANDLE`

```
    {
      HANDLE  stderr_hnd = GetStdHandle(STD_ERROR_HANDLE);
      CONSOLE_SCREEN_BUFFER_INFO console_info;
```

[↑ Back to docs](terminal_c_docs.md)

### `HAVE_SYS_IOCTL_H`

```

#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
```

[↑ Back to docs](terminal_c_docs.md)

### `HAVE_TERMIOS_H`

```

#ifdef HAVE_TERMIOS_H
#  include <termios.h>
```

[↑ Back to docs](terminal_c_docs.md)

### `HAVE_TERMIO_H`

```
#  include <termios.h>
#elif defined(HAVE_TERMIO_H)
#  include <termio.h>
```

[↑ Back to docs](terminal_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](terminal_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](terminal_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](terminal_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](terminal_c_docs.md)


## I

### `INVALID_HANDLE_VALUE`

```

      if((stderr_hnd != INVALID_HANDLE_VALUE) &&
         GetConsoleScreenBufferInfo(stderr_hnd, &console_info)) {
```

[↑ Back to docs](terminal_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](terminal_c_docs.md)

### `ifdef`

```

#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
```

[↑ Back to docs](terminal_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](terminal_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](terminal_c_docs.md)

### `int`

```

unsigned int get_terminal_columns(void)
{
```

[↑ Back to docs](terminal_c_docs.md)

### `ioctl`

```
#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
#endif
```

[↑ Back to docs](terminal_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](terminal_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](terminal_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](terminal_c_docs.md)

### `Left`

```
        cols = (int)
          (console_info.srWindow.Right - console_info.srWindow.Left);
      }
```

[↑ Back to docs](terminal_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](terminal_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](terminal_c_docs.md)

### `line`

```
         * Do not use +1 to get the true screen-width since writing a
         * character at the right edge will cause a line wrap.
         */
```

[↑ Back to docs](terminal_c_docs.md)

### `long`

```
    char *endptr;
    long num = strtol(colp, &endptr, 10);
    if((endptr != colp) && (endptr == colp + strlen(colp)) && (num > 20) &&
```

[↑ Back to docs](terminal_c_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](terminal_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](terminal_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](terminal_c_docs.md)

### `might`

```
    width = 79;
  return width; /* 79 for unknown, might also be very small or very big */
}
```

[↑ Back to docs](terminal_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](terminal_c_docs.md)


## N

### `not`

```
        /*
         * Do not use +1 to get the true screen-width since writing a
         * character at the right edge will cause a line wrap.
```

[↑ Back to docs](terminal_c_docs.md)

### `num`

```
/*
 * get_terminal_columns() returns the number of columns in the current
 * terminal. It will return 79 on failure. Also, the number can be very big.
```

[↑ Back to docs](terminal_c_docs.md)

### `number`

```
/*
 * get_terminal_columns() returns the number of columns in the current
 * terminal. It will return 79 on failure. Also, the number can be very big.
```

[↑ Back to docs](terminal_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](terminal_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](terminal_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](terminal_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](terminal_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](terminal_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](terminal_c_docs.md)


## R

### `Right`

```
        cols = (int)
          (console_info.srWindow.Right - console_info.srWindow.Left);
      }
```

[↑ Back to docs](terminal_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](terminal_c_docs.md)

### `return`

```
/*
 * get_terminal_columns() returns the number of columns in the current
 * terminal. It will return 79 on failure. Also, the number can be very big.
```

[↑ Back to docs](terminal_c_docs.md)

### `returns`

```
/*
 * get_terminal_columns() returns the number of columns in the current
 * terminal. It will return 79 on failure. Also, the number can be very big.
```

[↑ Back to docs](terminal_c_docs.md)

### `right`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](terminal_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](terminal_c_docs.md)

### `STDIN_FILENO`

```
    struct ttysize ts;
    if(!ioctl(STDIN_FILENO, TIOCGSIZE, &ts))
      cols = ts.ts_cols;
```

[↑ Back to docs](terminal_c_docs.md)

### `STD_ERROR_HANDLE`

```
    {
      HANDLE  stderr_hnd = GetStdHandle(STD_ERROR_HANDLE);
      CONSOLE_SCREEN_BUFFER_INFO console_info;
```

[↑ Back to docs](terminal_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](terminal_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](terminal_c_docs.md)

### `screen`

```
        /*
         * Do not use +1 to get the true screen-width since writing a
         * character at the right edge will cause a line wrap.
```

[↑ Back to docs](terminal_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](terminal_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](terminal_c_docs.md)

### `since`

```
        /*
         * Do not use +1 to get the true screen-width since writing a
         * character at the right edge will cause a line wrap.
```

[↑ Back to docs](terminal_c_docs.md)

### `small`

```
    width = 79;
  return width; /* 79 for unknown, might also be very small or very big */
}
```

[↑ Back to docs](terminal_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](terminal_c_docs.md)

### `stderr_hnd`

```
    {
      HANDLE  stderr_hnd = GetStdHandle(STD_ERROR_HANDLE);
      CONSOLE_SCREEN_BUFFER_INFO console_info;
```

[↑ Back to docs](terminal_c_docs.md)

### `strlen`

```
    long num = strtol(colp, &endptr, 10);
    if((endptr != colp) && (endptr == colp + strlen(colp)) && (num > 20) &&
       (num < 10000))
```

[↑ Back to docs](terminal_c_docs.md)

### `strtol`

```
    char *endptr;
    long num = strtol(colp, &endptr, 10);
    if((endptr != colp) && (endptr == colp + strlen(colp)) && (num > 20) &&
```

[↑ Back to docs](terminal_c_docs.md)

### `struct`

```
#ifdef TIOCGSIZE
    struct ttysize ts;
    if(!ioctl(STDIN_FILENO, TIOCGSIZE, &ts))
```

[↑ Back to docs](terminal_c_docs.md)

### `sys`

```
#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
#endif
```

[↑ Back to docs](terminal_c_docs.md)


## T

### `TIOCGSIZE`

```

#ifdef TIOCGSIZE
    struct ttysize ts;
```

[↑ Back to docs](terminal_c_docs.md)

### `TIOCGWINSZ`

```
      cols = ts.ts_cols;
#elif defined(TIOCGWINSZ)
    struct winsize ts;
```

[↑ Back to docs](terminal_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](terminal_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](terminal_c_docs.md)

### `terminal`

```

#include "terminal.h"

```

[↑ Back to docs](terminal_c_docs.md)

### `termio`

```
#ifdef HAVE_TERMIOS_H
#  include <termios.h>
#elif defined(HAVE_TERMIO_H)
```

[↑ Back to docs](terminal_c_docs.md)

### `termios`

```
#ifdef HAVE_TERMIOS_H
#  include <termios.h>
#elif defined(HAVE_TERMIO_H)
```

[↑ Back to docs](terminal_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](terminal_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](terminal_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](terminal_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](terminal_c_docs.md)

### `true`

```
        /*
         * Do not use +1 to get the true screen-width since writing a
         * character at the right edge will cause a line wrap.
```

[↑ Back to docs](terminal_c_docs.md)

### `ts_cols`

```
    if(!ioctl(STDIN_FILENO, TIOCGSIZE, &ts))
      cols = ts.ts_cols;
#elif defined(TIOCGWINSZ)
```

[↑ Back to docs](terminal_c_docs.md)

### `ttysize`

```
#ifdef TIOCGSIZE
    struct ttysize ts;
    if(!ioctl(STDIN_FILENO, TIOCGSIZE, &ts))
```

[↑ Back to docs](terminal_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](terminal_c_docs.md)

### `unknown`

```
    width = 79;
  return width; /* 79 for unknown, might also be very small or very big */
}
```

[↑ Back to docs](terminal_c_docs.md)

### `unsigned`

```

unsigned int get_terminal_columns(void)
{
```

[↑ Back to docs](terminal_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](terminal_c_docs.md)


## V

### `very`

```
 * get_terminal_columns() returns the number of columns in the current
 * terminal. It will return 79 on failure. Also, the number can be very big.
 *...
```

[↑ Back to docs](terminal_c_docs.md)

### `void`

```

unsigned int get_terminal_columns(void)
{
```

[↑ Back to docs](terminal_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](terminal_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](terminal_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](terminal_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](terminal_c_docs.md)

### `width`

```
{
  unsigned int width = 0;
  char *colp = curl_getenv("COLUMNS");
```

[↑ Back to docs](terminal_c_docs.md)

### `will`

```
 * get_terminal_columns() returns the number of columns in the current
 * terminal. It will return 79 on failure. Also, the number can be very big.
 *...
```

[↑ Back to docs](terminal_c_docs.md)

### `winsize`

```
#elif defined(TIOCGWINSZ)
    struct winsize ts;
    if(!ioctl(STDIN_FILENO, TIOCGWINSZ, &ts))
```

[↑ Back to docs](terminal_c_docs.md)

### `wrap`

```
         * Do not use +1 to get the true screen-width since writing a
         * character at the right edge will cause a line wrap.
         */
```

[↑ Back to docs](terminal_c_docs.md)

### `writing`

```
        /*
         * Do not use +1 to get the true screen-width since writing a
         * character at the right edge will cause a line wrap.
```

[↑ Back to docs](terminal_c_docs.md)

### `ws_col`

```
    if(!ioctl(STDIN_FILENO, TIOCGWINSZ, &ts))
      cols = (int)ts.ws_col;
#elif defined(_WIN32) && !defined(CURL_WINDOWS_APP)
```

[↑ Back to docs](terminal_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](terminal_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](terminal_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
