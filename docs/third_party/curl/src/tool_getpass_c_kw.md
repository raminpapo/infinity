# Keywords Index: tool_getpass.c

**Source:** `third_party/curl/src/tool_getpass.c`
**Total Keywords:** 222

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `actually`

```
  if(disabled) {
    /* if echo actually was disabled, add a newline */
    fputs("\n", tool_stderr);
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `add`

```
  if(disabled) {
    /* if echo actually was disabled, add a newline */
    fputs("\n", tool_stderr);
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `always`

```
  }
  return buffer; /* we always return success */
}
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `assign`

```
  buffer[0] = '\0';
  sts = sys$assign(&ttdesc, &chan, 0, 0);
  if(sts & 1) {
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `assumes`

```
  }
  /* re-enable echo, assumes we disabled it before (and set the structs we
     now use to reset the terminal status) */
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_getpass_c_docs.md)


## B

### `back`

```
  /* MSK, 23-JAN-2004, iosbdef.h was not in VAX V7.2 or CC 6.4  */
  /* distribution so I created this. May revert back later to */
  /* struct _iosb ...
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `before`

```
  }
  /* re-enable echo, assumes we disabled it before (and set the structs we
     now use to reset the terminal status) */
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `bit`

```
    /* disable echo by extracting the current 'withecho' mode and remove the
       ECHO bit and set back the struct */
#ifdef HAVE_TERMIOS_H
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `bool`

```

static bool ttyecho(bool enable, int fd)
{
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `break`

```
      buffer[i] = '\0';
      break;
    }
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `buffer`

```
/* VMS implementation */
char *getpass_r(const char *prompt, char *buffer, size_t buflen)
{
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `buflen`

```
/* VMS implementation */
char *getpass_r(const char *prompt, char *buffer, size_t buflen)
{
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `byte`

```
     short int iosb$w_status; /* status     */
     short int iosb$w_bcnt;   /* byte count */
     int       unused;        /* unused     */
```

[↑ Back to docs](tool_getpass_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `c_lflag`

```
    noecho = withecho;
    noecho.c_lflag &= ~(tcflag_t)ECHO;
    tcsetattr(fd, TCSANOW, &noecho);
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `cannot`

```
#else
    /* neither HAVE_TERMIO_H nor HAVE_TERMIOS_H, we cannot disable echo! */
    (void)fd;
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `chan`

```
  long sts;
  short chan;

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `char`

```
/* VMS implementation */
char *getpass_r(const char *prompt, char *buffer, size_t buflen)
{
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `close`

```
  if(STDIN_FILENO != fd)
    close(fd);

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `conio`

```
#ifdef _WIN32
#  include <conio.h>
#endif
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `const`

```
/* VMS implementation */
char *getpass_r(const char *prompt, char *buffer, size_t buflen)
{
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `could`

```
  if(-1 == fd)
    fd = STDIN_FILENO; /* use stdin if the tty could not be used */

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `count`

```
     short int iosb$w_status; /* status     */
     short int iosb$w_bcnt;   /* byte count */
     int       unused;        /* unused     */
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `created`

```
  /* MSK, 23-JAN-2004, iosbdef.h was not in VAX V7.2 or CC 6.4  */
  /* distribution so I created this. May revert back later to */
  /* struct _iosb ...
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `current`

```
  if(!enable) {
    /* disable echo by extracting the current 'withecho' mode and remove the
       ECHO bit and set back the struct */
```

[↑ Back to docs](tool_getpass_c_docs.md)


## D

### `DESCRIPTOR`

```

  $DESCRIPTOR(ttdesc, "TT");

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `DONE`

```
}
#define DONE
#endif /* __VMS */
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `dassgn`

```

    sys$dassgn(chan);
  }
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `define`

```

#if defined(__AMIGA__) && !defined(__amigaos4__)
#  undef HAVE_TERMIOS_H
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `defined`

```

#if defined(__AMIGA__) && !defined(__amigaos4__)
#  undef HAVE_TERMIOS_H
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `descrip`

```
#ifdef __VMS
#  include descrip
#  include starlet
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `dev`

```
  bool disabled;
  int fd = open("/dev/tty", O_RDONLY);
  if(-1 == fd)
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `did`

```
  fputs("\n", tool_stderr);
  /* if user did not hit ENTER, terminate buffer */
  if(i == buflen)
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `disable`

```
  }
  /* since echo is disabled, print a newline */
  fputs("\n", tool_stderr);
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `disabled`

```
  }
  /* since echo is disabled, print a newline */
  fputs("\n", tool_stderr);
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `display`

```

char *getpass_r(const char *prompt, /* prompt to display */
                char *password,     /* buffer to store password in */
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_getpass_c_docs.md)


## E

### `ECHO`

```
    sts = sys$qiow(0, chan,
                   IO$_READPROMPT | IO$M_NOECHO,
                   &iosb, 0, 0, buffer, buflen, 0, 0,
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `ENTER`

```
  fputs("\n", tool_stderr);
  /* if user did not hit ENTER, terminate buffer */
  if(i == buflen)
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `echo`

```
  }
  /* since echo is disabled, print a newline */
  fputs("\n", tool_stderr);
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `elif`

```
#  include <termios.h>
#elif defined(HAVE_TERMIO_H)
#  include <termio.h>
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `else`

```
    }
    else
      if(buffer[i] == '\b')
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `enable`

```

static bool ttyecho(bool enable, int fd)
{
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `enabled`

```
#else
  return FALSE; /* not enabled */
#endif
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `endif`

```
#  undef HAVE_TERMIOS_H
#endif

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `enter`

```
  if(nread > 0)
    password[--nread] = '\0'; /* null-terminate where enter is stored */
  else
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `extracting`

```
  if(!enable) {
    /* disable echo by extracting the current 'withecho' mode and remove the
       ECHO bit and set back the struct */
```

[↑ Back to docs](tool_getpass_c_docs.md)


## F

### `FALSE`

```
    (void)fd;
    return FALSE; /* not disabled */
#endif
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `fcntl`

```
#ifdef HAVE_FCNTL_H
#  include <fcntl.h>
#endif
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `first`

```
      if(buffer[i] == '\b')
        /* remove this letter and if this is not the first key, remove the
           previous one as well */
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `for`

```
#ifndef HAVE_GETPASS_R
/* this file is only for systems without getpass_r() */

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `fputs`

```
  size_t i;
  fputs(prompt, tool_stderr);

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_getpass_c_docs.md)


## G

### `getch`

```
  for(i = 0; i < buflen; i++) {
    buffer[i] = (char)getch();
    if(buffer[i] == '\r' || buffer[i] == '\n') {
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `getpass_r`

```
#ifndef HAVE_GETPASS_R
/* this file is only for systems without getpass_r() */

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `got`

```
  else
    password[0] = '\0'; /* got nothing */

```

[↑ Back to docs](tool_getpass_c_docs.md)


## H

### `HAVE_FCNTL_H`

```

#ifdef HAVE_FCNTL_H
#  include <fcntl.h>
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `HAVE_GETPASS_R`

```

#ifndef HAVE_GETPASS_R
/* this file is only for systems without getpass_r() */
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `HAVE_TERMIOS_H`

```
#if defined(__AMIGA__) && !defined(__amigaos4__)
#  undef HAVE_TERMIOS_H
#endif
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `HAVE_TERMIO_H`

```
#  include <termios.h>
#elif defined(HAVE_TERMIO_H)
#  include <termio.h>
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `HAVE_UNISTD_H`

```

#ifdef HAVE_UNISTD_H
#include <unistd.h>
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `hit`

```
  fputs("\n", tool_stderr);
  /* if user did not hit ENTER, terminate buffer */
  if(i == buflen)
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_getpass_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `ifdef`

```

#ifdef HAVE_FCNTL_H
#  include <fcntl.h>
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `ifndef`

```

#ifndef HAVE_GETPASS_R
/* this file is only for systems without getpass_r() */
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `implementation`

```
#ifdef __VMS
/* VMS implementation */
char *getpass_r(const char *prompt, char *buffer, size_t buflen)
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `int`

```
     {
     short int iosb$w_status; /* status     */
     short int iosb$w_bcnt;   /* byte count */
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `ioctl`

```
#elif defined(HAVE_TERMIO_H)
    ioctl(fd, TCGETA, &withecho);
    noecho = withecho;
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `iodef`

```
#  include starlet
#  include iodef
#endif
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `iosb`

```

  /* MSK, 23-JAN-2004, iosbdef.h was not in VAX V7.2 or CC 6.4  */
  /* distribution so I created this. May revert back later to */
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `iosbdef`

```

  /* MSK, 23-JAN-2004, iosbdef.h was not in VAX V7.2 or CC 6.4  */
  /* distribution so I created this. May revert back later to */
```

[↑ Back to docs](tool_getpass_c_docs.md)


## J

### `JAN`

```

  /* MSK, 23-JAN-2004, iosbdef.h was not in VAX V7.2 or CC 6.4  */
  /* distribution so I created this. May revert back later to */
```

[↑ Back to docs](tool_getpass_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `key`

```
      if(buffer[i] == '\b')
        /* remove this letter and if this is not the first key, remove the
           previous one as well */
```

[↑ Back to docs](tool_getpass_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `later`

```
  /* MSK, 23-JAN-2004, iosbdef.h was not in VAX V7.2 or CC 6.4  */
  /* distribution so I created this. May revert back later to */
  /* struct _iosb ...
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `letter`

```
      if(buffer[i] == '\b')
        /* remove this letter and if this is not the first key, remove the
           previous one as well */
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `long`

```
{
  long sts;
  short chan;
```

[↑ Back to docs](tool_getpass_c_docs.md)


## M

### `MSK`

```

  /* MSK, 23-JAN-2004, iosbdef.h was not in VAX V7.2 or CC 6.4  */
  /* distribution so I created this. May revert back later to */
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `M_NOECHO`

```
    sts = sys$qiow(0, chan,
                   IO$_READPROMPT | IO$M_NOECHO,
                   &iosb, 0, 0, buffer, buflen, 0, 0,
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `May`

```
  /* MSK, 23-JAN-2004, iosbdef.h was not in VAX V7.2 or CC 6.4  */
  /* distribution so I created this. May revert back later to */
  /* struct _iosb ...
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `mode`

```
  if(!enable) {
    /* disable echo by extracting the current 'withecho' mode and remove the
       ECHO bit and set back the struct */
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_getpass_c_docs.md)


## N

### `neither`

```
#else
    /* neither HAVE_TERMIO_H nor HAVE_TERMIOS_H, we cannot disable echo! */
    (void)fd;
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `newline`

```
  }
  /* since echo is disabled, print a newline */
  fputs("\n", tool_stderr);
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `noecho`

```
  static struct_term withecho;
  static struct_term noecho;
#endif
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `nor`

```
#else
    /* neither HAVE_TERMIO_H nor HAVE_TERMIOS_H, we cannot disable echo! */
    (void)fd;
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `not`

```

  /* MSK, 23-JAN-2004, iosbdef.h was not in VAX V7.2 or CC 6.4  */
  /* distribution so I created this. May revert back later to */
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `nothing`

```
  else
    password[0] = '\0'; /* got nothing */

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `now`

```
  /* re-enable echo, assumes we disabled it before (and set the structs we
     now use to reset the terminal status) */
#ifdef HAVE_TERMIOS_H
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `nread`

```
{
  ssize_t nread;
  bool disabled;
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `null`

```
  if(nread > 0)
    password[--nread] = '\0'; /* null-terminate where enter is stored */
  else
```

[↑ Back to docs](tool_getpass_c_docs.md)


## O

### `O_RDONLY`

```
  bool disabled;
  int fd = open("/dev/tty", O_RDONLY);
  if(-1 == fd)
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `one`

```
        /* remove this letter and if this is not the first key, remove the
           previous one as well */
        i = i - (i >= 1 ? 2 : 1);
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `only`

```
#ifndef HAVE_GETPASS_R
/* this file is only for systems without getpass_r() */

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `open`

```
  bool disabled;
  int fd = open("/dev/tty", O_RDONLY);
  if(-1 == fd)
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_getpass_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `password`

```
char *getpass_r(const char *prompt, /* prompt to display */
                char *password,     /* buffer to store password in */
                size...
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `pointer`

```

  return password; /* return pointer to buffer */
}
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `previous`

```
        /* remove this letter and if this is not the first key, remove the
           previous one as well */
        i = i - (i >= 1 ? 2 : 1);
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `previously`

```

#ifndef DONE /* not previously provided */

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `print`

```
  }
  /* since echo is disabled, print a newline */
  fputs("\n", tool_stderr);
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `prompt`

```
/* VMS implementation */
char *getpass_r(const char *prompt, char *buffer, size_t buflen)
{
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `provided`

```

#ifndef DONE /* not previously provided */

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_getpass_c_docs.md)


## Q

### `qiow`

```
  if(sts & 1) {
    sts = sys$qiow(0, chan,
                   IO$_READPROMPT | IO$M_NOECHO,
```

[↑ Back to docs](tool_getpass_c_docs.md)


## R

### `read`

```
{
  ssize_t nread;
  bool disabled;
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `remove`

```
      if(buffer[i] == '\b')
        /* remove this letter and if this is not the first key, remove the
           previous one as well */
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `reset`

```
  /* re-enable echo, assumes we disabled it before (and set the structs we
     now use to reset the terminal status) */
#ifdef HAVE_TERMIOS_H
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `return`

```
  }
  return buffer; /* we always return success */
}
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `revert`

```
  /* MSK, 23-JAN-2004, iosbdef.h was not in VAX V7.2 or CC 6.4  */
  /* distribution so I created this. May revert back later to */
  /* struct _iosb ...
```

[↑ Back to docs](tool_getpass_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `STDIN_FILENO`

```
  if(-1 == fd)
    fd = STDIN_FILENO; /* use stdin if the tty could not be used */

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `set`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `short`

```
  long sts;
  short chan;

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `since`

```
  }
  /* since echo is disabled, print a newline */
  fputs("\n", tool_stderr);
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `size`

```
/* VMS implementation */
char *getpass_r(const char *prompt, char *buffer, size_t buflen)
{
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `size_t`

```
/* VMS implementation */
char *getpass_r(const char *prompt, char *buffer, size_t buflen)
{
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `ssize_t`

```
{
  ssize_t nread;
  bool disabled;
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `starlet`

```
#  include descrip
#  include starlet
#  include iodef
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `static`

```

static bool ttyecho(bool enable, int fd)
{
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `status`

```
     {
     short int iosb$w_status; /* status     */
     short int iosb$w_bcnt;   /* byte count */
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `stdin`

```
  if(-1 == fd)
    fd = STDIN_FILENO; /* use stdin if the tty could not be used */

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `store`

```
char *getpass_r(const char *prompt, /* prompt to display */
                char *password,     /* buffer to store password in */
                size...
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `stored`

```
  if(nread > 0)
    password[--nread] = '\0'; /* null-terminate where enter is stored */
  else
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `strlen`

```
                   &iosb, 0, 0, buffer, buflen, 0, 0,
                   prompt, strlen(prompt));

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `struct`

```
  /* distribution so I created this. May revert back later to */
  /* struct _iosb iosb;                                        */
  struct _iosb
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `struct_term`

```
#ifdef HAVE_TERMIOS_H
#  define struct_term  struct termios
#elif defined(HAVE_TERMIO_H)
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `structs`

```
  }
  /* re-enable echo, assumes we disabled it before (and set the structs we
     now use to reset the terminal status) */
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `sts`

```
{
  long sts;
  short chan;
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `success`

```
  }
  return buffer; /* we always return success */
}
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `sys`

```
#ifndef HAVE_GETPASS_R
/* this file is only for systems without getpass_r() */

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `systems`

```
#ifndef HAVE_GETPASS_R
/* this file is only for systems without getpass_r() */

```

[↑ Back to docs](tool_getpass_c_docs.md)


## T

### `TCGETA`

```
#elif defined(HAVE_TERMIO_H)
    ioctl(fd, TCGETA, &withecho);
    noecho = withecho;
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `TCSAFLUSH`

```
#ifdef HAVE_TERMIOS_H
  tcsetattr(fd, TCSAFLUSH, &withecho);
#elif defined(HAVE_TERMIO_H)
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `TCSANOW`

```
    noecho.c_lflag &= ~(tcflag_t)ECHO;
    tcsetattr(fd, TCSANOW, &noecho);
#elif defined(HAVE_TERMIO_H)
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `TCSETA`

```
    noecho.c_lflag &= ~(tcflag_t)ECHO;
    ioctl(fd, TCSETA, &noecho);
#else
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `TRUE`

```
#endif
    return TRUE; /* disabled */
  }
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `tcflag_t`

```
    noecho = withecho;
    noecho.c_lflag &= ~(tcflag_t)ECHO;
    tcsetattr(fd, TCSANOW, &noecho);
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `tcgetattr`

```
#ifdef HAVE_TERMIOS_H
    tcgetattr(fd, &withecho);
    noecho = withecho;
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `tcsetattr`

```
    noecho.c_lflag &= ~(tcflag_t)ECHO;
    tcsetattr(fd, TCSANOW, &noecho);
#elif defined(HAVE_TERMIO_H)
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `terminal`

```
  /* re-enable echo, assumes we disabled it before (and set the structs we
     now use to reset the terminal status) */
#ifdef HAVE_TERMIOS_H
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `terminate`

```
  fputs("\n", tool_stderr);
  /* if user did not hit ENTER, terminate buffer */
  if(i == buflen)
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `termio`

```
#ifdef HAVE_TERMIOS_H
#  include <termios.h>
#elif defined(HAVE_TERMIO_H)
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `termios`

```
#ifdef HAVE_TERMIOS_H
#  include <termios.h>
#elif defined(HAVE_TERMIO_H)
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `tool_getpass`

```
#endif
#include "tool_getpass.h"

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `tool_stderr`

```
  size_t i;
  fputs(prompt, tool_stderr);

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `ttdesc`

```

  $DESCRIPTOR(ttdesc, "TT");

```

[↑ Back to docs](tool_getpass_c_docs.md)

### `tty`

```

static bool ttyecho(bool enable, int fd)
{
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `ttyecho`

```

static bool ttyecho(bool enable, int fd)
{
```

[↑ Back to docs](tool_getpass_c_docs.md)


## U

### `undef`

```
#if defined(__AMIGA__) && !defined(__amigaos4__)
#  undef HAVE_TERMIOS_H
#endif
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `unistd`

```
#ifdef HAVE_UNISTD_H
#include <unistd.h>
#endif
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `unused`

```
     short int iosb$w_bcnt;   /* byte count */
     int       unused;        /* unused     */
     } iosb;
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `used`

```
     short int iosb$w_bcnt;   /* byte count */
     int       unused;        /* unused     */
     } iosb;
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `user`

```
  fputs("\n", tool_stderr);
  /* if user did not hit ENTER, terminate buffer */
  if(i == buflen)
```

[↑ Back to docs](tool_getpass_c_docs.md)


## V

### `VAX`

```

  /* MSK, 23-JAN-2004, iosbdef.h was not in VAX V7.2 or CC 6.4  */
  /* distribution so I created this. May revert back later to */
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `VMS`

```

#ifdef __VMS
#  include descrip
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `void`

```
    /* neither HAVE_TERMIO_H nor HAVE_TERMIOS_H, we cannot disable echo! */
    (void)fd;
    return FALSE; /* not disabled */
```

[↑ Back to docs](tool_getpass_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `w_bcnt`

```
     short int iosb$w_status; /* status     */
     short int iosb$w_bcnt;   /* byte count */
     int       unused;        /* unused     */
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `w_status`

```
     {
     short int iosb$w_status; /* status     */
     short int iosb$w_bcnt;   /* byte count */
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `was`

```

  /* MSK, 23-JAN-2004, iosbdef.h was not in VAX V7.2 or CC 6.4  */
  /* distribution so I created this. May revert back later to */
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `well`

```
        /* remove this letter and if this is not the first key, remove the
           previous one as well */
        i = i - (i >= 1 ? 2 : 1);
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `where`

```
  if(nread > 0)
    password[--nread] = '\0'; /* null-terminate where enter is stored */
  else
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `withecho`

```
#ifdef struct_term
  static struct_term withecho;
  static struct_term noecho;
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `without`

```
#ifndef HAVE_GETPASS_R
/* this file is only for systems without getpass_r() */

```

[↑ Back to docs](tool_getpass_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_getpass_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_getpass_c_docs.md)


## _

### `_iosb`

```
  /* distribution so I created this. May revert back later to */
  /* struct _iosb iosb;                                        */
  struct _iosb
```

[↑ Back to docs](tool_getpass_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
