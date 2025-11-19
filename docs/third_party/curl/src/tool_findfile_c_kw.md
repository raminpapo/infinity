# Keywords Index: tool_findfile.c

**Source:** `third_party/curl/src/tool_findfile.c`
**Total Keywords:** 173

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `APPDATA`

```
  { "USERPROFILE", NULL, FALSE },
  { "APPDATA", NULL, FALSE },
  { "USERPROFILE", "\\Application Data", FALSE},
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `AmigaOS`

```
#ifdef HAVE_PWD_H
#  undef __NO_NET_API /* required for building for AmigaOS */
#  include <pwd.h>
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `Application`

```
  { "APPDATA", NULL, FALSE },
  { "USERPROFILE", "\\Application Data", FALSE},
#endif
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `accessed`

```
 * 1. Iterate over the environment variables in order, and if set, check for
 *    the given file to be accessed there, then it is a match.
 * 2. Non-...
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `append`

```
  const char *env;
  const char *append;
  bool withoutdot;
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `below`

```

/* The order of the variables below is important, as the index number is used
   in the findfile() function */
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `bool`

```
  const char *append;
  bool withoutdot;
};
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `building`

```
#ifdef HAVE_PWD_H
#  undef __NO_NET_API /* required for building for AmigaOS */
#  include <pwd.h>
```

[↑ Back to docs](tool_findfile_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `CURL_HOME`

```
static const struct finder conf_list[] = {
  { "CURL_HOME", NULL, FALSE },
  { "XDG_CONFIG_HOME", NULL, FALSE }, /* index == 1, used in the code */
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `char`

```
struct finder {
  const char *env;
  const char *append;
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `check`

```

static char *checkhome(const char *home, const char *fname, bool dotscore)
{
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `checkhome`

```

static char *checkhome(const char *home, const char *fname, bool dotscore)
{
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `close`

```
        char *path = strdup(c);
        close(fd);
        curl_free(c);
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `code`

```
  { "CURL_HOME", NULL, FALSE },
  { "XDG_CONFIG_HOME", NULL, FALSE }, /* index == 1, used in the code */
  { "HOME", NULL, FALSE },
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `conf_list`

```
   in the findfile() function */
static const struct finder conf_list[] = {
  { "CURL_HOME", NULL, FALSE },
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `config`

```
  /* these are for .curlrc if XDG_CONFIG_HOME is not defined */
  { "CURL_HOME", "/.config", TRUE },
  { "HOME", "/.config", TRUE },
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `const`

```
struct finder {
  const char *env;
  const char *append;
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `continue`

```
        curl_free(home);
        continue;
      }
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `curl_free`

```
        close(fd);
        curl_free(c);
        return path;
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `curl_getenv`

```
  for(i = 0; conf_list[i].env; i++) {
    char *home = curl_getenv(conf_list[i].env);
    if(home) {
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `curl_maprintf`

```
    if(dotscore)
      c = curl_maprintf("%s" DIR_CHAR "%c%s", home, pref[i], &fname[1]);
    else
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `curlrc`

```
#endif
  /* these are for .curlrc if XDG_CONFIG_HOME is not defined */
  { "CURL_HOME", "/.config", TRUE },
```

[↑ Back to docs](tool_findfile_c_docs.md)


## D

### `DEBUGASSERT`

```
  bool xdg = FALSE;
  DEBUGASSERT(fname && fname[0]);
  DEBUGASSERT((dotscore != 1) || (fname[0] == '.'));
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `DIR_CHAR`

```
    if(dotscore)
      c = curl_maprintf("%s" DIR_CHAR "%c%s", home, pref[i], &fname[1]);
    else
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `Data`

```
  { "APPDATA", NULL, FALSE },
  { "USERPROFILE", "\\Application Data", FALSE},
#endif
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `defined`

```
#endif
  /* these are for .curlrc if XDG_CONFIG_HOME is not defined */
  { "CURL_HOME", "/.config", TRUE },
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `disable`

```
        filename++; /* move past the leading dot */
        dotscore = 0; /* disable it for this check */
      }
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `dot`

```
  const char *append;
  bool withoutdot;
};
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `dotscore`

```

static char *checkhome(const char *home, const char *fname, bool dotscore)
{
```

[↑ Back to docs](tool_findfile_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `else`

```
      c = curl_maprintf("%s" DIR_CHAR "%c%s", home, pref[i], &fname[1]);
    else
      c = curl_maprintf("%s" DIR_CHAR "%s", home, fname);
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `endif`

```
#  include <pwd.h>
#endif

```

[↑ Back to docs](tool_findfile_c_docs.md)

### `env`

```
struct finder {
  const char *env;
  const char *append;
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `environment`

```
 *
 * 1. Iterate over the environment variables in order, and if set, check for
 *    the given file to be accessed there, then it is a match.
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `extended`

```
          /* this is not looking for .curlrc, or the XDG_CONFIG_HOME was
             defined so we skip the extended check */
          curl_free(hom...
```

[↑ Back to docs](tool_findfile_c_docs.md)


## F

### `FALSE`

```
static const struct finder conf_list[] = {
  { "CURL_HOME", NULL, FALSE },
  { "XDG_CONFIG_HOME", NULL, FALSE }, /* index == 1, used in the code */
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `fcntl`

```
#ifdef HAVE_FCNTL_H
#include <fcntl.h>
#endif
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `filename`

```
      char *path;
      const char *filename = fname;
      if(i == 1 /* XDG_CONFIG_HOME */)
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `finder`

```

struct finder {
  const char *env;
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `findfile`

```

#include "tool_findfile.h"

```

[↑ Back to docs](tool_findfile_c_docs.md)

### `first`

```
 *
 * If 'dotscore' is TRUE, then check for the file first with a leading dot
 * and then with a leading underscore.
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `fname`

```

static char *checkhome(const char *home, const char *fname, bool dotscore)
{
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `for`

```
#ifdef HAVE_PWD_H
#  undef __NO_NET_API /* required for building for AmigaOS */
#  include <pwd.h>
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `full`

```
/*
 * findfile() - return the full path name of the file.
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `function`

```
/* The order of the variables below is important, as the index number is used
   in the findfile() function */
static const struct finder conf_list[] ...
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)


## G

### `geteuid`

```
  {
    struct passwd *pw = getpwuid(geteuid());
    if(pw) {
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `getpwuid`

```
 *    the given file to be accessed there, then it is a match.
 * 2. Non-windows: try getpwuid
 */
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `given`

```
 * 1. Iterate over the environment variables in order, and if set, check for
 *    the given file to be accessed there, then it is a match.
 * 2. Non-...
```

[↑ Back to docs](tool_findfile_c_docs.md)


## H

### `HAVE_FCNTL_H`

```
#endif
#ifdef HAVE_FCNTL_H
#include <fcntl.h>
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `HAVE_GETEUID`

```
  }
#if defined(HAVE_GETPWUID) && defined(HAVE_GETEUID)
  {
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `HAVE_GETPWUID`

```
  }
#if defined(HAVE_GETPWUID) && defined(HAVE_GETEUID)
  {
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `HAVE_PWD_H`

```

#ifdef HAVE_PWD_H
#  undef __NO_NET_API /* required for building for AmigaOS */
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `HAVE_SYS_STAT_H`

```

#ifdef HAVE_SYS_STAT_H
#include <sys/stat.h>
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `HOME`

```
static const struct finder conf_list[] = {
  { "CURL_HOME", NULL, FALSE },
  { "XDG_CONFIG_HOME", NULL, FALSE }, /* index == 1, used in the code */
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `home`

```

static char *checkhome(const char *home, const char *fname, bool dotscore)
{
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `Iterate`

```
 *
 * 1. Iterate over the environment variables in order, and if set, check for
 *    the given file to be accessed there, then it is a match.
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `ifdef`

```

#ifdef HAVE_PWD_H
#  undef __NO_NET_API /* required for building for AmigaOS */
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `important`

```

/* The order of the variables below is important, as the index number is used
   in the findfile() function */
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_findfile_c_docs.md)

### `index`

```

/* The order of the variables below is important, as the index number is used
   in the findfile() function */
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `int`

```

#include <curl/mprintf.h>

```

[↑ Back to docs](tool_findfile_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_findfile_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_findfile_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `leading`

```
 *
 * If 'dotscore' is TRUE, then check for the file first with a leading dot
 * and then with a leading underscore.
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `looking`

```
        if(!dotscore || xdg) {
          /* this is not looking for .curlrc, or the XDG_CONFIG_HOME was
             defined so we skip the extended c...
```

[↑ Back to docs](tool_findfile_c_docs.md)


## M

### `match`

```
 * 1. Iterate over the environment variables in order, and if set, check for
 *    the given file to be accessed there, then it is a match.
 * 2. Non-...
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_findfile_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `move`

```
        }
        filename++; /* move past the leading dot */
        dotscore = 0; /* disable it for this check */
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `mprintf`

```

#include <curl/mprintf.h>

```

[↑ Back to docs](tool_findfile_c_docs.md)


## N

### `NULL`

```
static const struct finder conf_list[] = {
  { "CURL_HOME", NULL, FALSE },
  { "XDG_CONFIG_HOME", NULL, FALSE }, /* index == 1, used in the code */
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `Non`

```
 *    the given file to be accessed there, then it is a match.
 * 2. Non-windows: try getpwuid
 */
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `name`

```

static char *checkhome(const char *home, const char *fname, bool dotscore)
{
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `not`

```
#endif
  /* these are for .curlrc if XDG_CONFIG_HOME is not defined */
  { "CURL_HOME", "/.config", TRUE },
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `number`

```

/* The order of the variables below is important, as the index number is used
   in the findfile() function */
```

[↑ Back to docs](tool_findfile_c_docs.md)


## O

### `O_RDONLY`

```
    if(c) {
      int fd = open(c, O_RDONLY);
      if(fd >= 0) {
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `open`

```
    if(c) {
      int fd = open(c, O_RDONLY);
      if(fd >= 0) {
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `order`

```

/* The order of the variables below is important, as the index number is used
   in the findfile() function */
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `over`

```
 *
 * 1. Iterate over the environment variables in order, and if set, check for
 *    the given file to be accessed there, then it is a match.
```

[↑ Back to docs](tool_findfile_c_docs.md)


## P

### `PWD`

```

#ifdef HAVE_PWD_H
#  undef __NO_NET_API /* required for building for AmigaOS */
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `passwd`

```
  {
    struct passwd *pw = getpwuid(geteuid());
    if(pw) {
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `past`

```
        }
        filename++; /* move past the leading dot */
        dotscore = 0; /* disable it for this check */
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `path`

```
      if(fd >= 0) {
        char *path = strdup(c);
        close(fd);
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `pref`

```
{
  const char pref[2] = { '.', '_' };
  int i;
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `pw_dir`

```
    if(pw) {
      char *home = pw->pw_dir;
      if(home && home[0])
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `pwd`

```
#  undef __NO_NET_API /* required for building for AmigaOS */
#  include <pwd.h>
#endif
```

[↑ Back to docs](tool_findfile_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `required`

```
#ifdef HAVE_PWD_H
#  undef __NO_NET_API /* required for building for AmigaOS */
#  include <pwd.h>
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `return`

```
        curl_free(c);
        return path;
      }
```

[↑ Back to docs](tool_findfile_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `set`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_findfile_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `skip`

```
          /* this is not looking for .curlrc, or the XDG_CONFIG_HOME was
             defined so we skip the extended check */
          curl_free(hom...
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `stat`

```
#ifdef HAVE_SYS_STAT_H
#include <sys/stat.h>
#endif
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `static`

```
   in the findfile() function */
static const struct finder conf_list[] = {
  { "CURL_HOME", NULL, FALSE },
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `strdup`

```
      if(fd >= 0) {
        char *path = strdup(c);
        close(fd);
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `struct`

```

struct finder {
  const char *env;
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `stuff`

```
  }
#endif /* PWD-stuff */
  return NULL;
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `sys`

```
#ifdef HAVE_SYS_STAT_H
#include <sys/stat.h>
#endif
```

[↑ Back to docs](tool_findfile_c_docs.md)


## T

### `TRUE`

```
  /* these are for .curlrc if XDG_CONFIG_HOME is not defined */
  { "CURL_HOME", "/.config", TRUE },
  { "HOME", "/.config", TRUE },
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `then`

```
 *
 * If 'dotscore' is TRUE, then check for the file first with a leading dot
 * and then with a leading underscore.
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `there`

```
 * 1. Iterate over the environment variables in order, and if set, check for
 *    the given file to be accessed there, then it is a match.
 * 2. Non-...
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `these`

```
#endif
  /* these are for .curlrc if XDG_CONFIG_HOME is not defined */
  { "CURL_HOME", "/.config", TRUE },
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `tool_findfile`

```

#include "tool_findfile.h"

```

[↑ Back to docs](tool_findfile_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_findfile_c_docs.md)

### `try`

```
 *    the given file to be accessed there, then it is a match.
 * 2. Non-windows: try getpwuid
 */
```

[↑ Back to docs](tool_findfile_c_docs.md)


## U

### `USERPROFILE`

```
#ifdef _WIN32
  { "USERPROFILE", NULL, FALSE },
  { "APPDATA", NULL, FALSE },
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `undef`

```
#ifdef HAVE_PWD_H
#  undef __NO_NET_API /* required for building for AmigaOS */
#  include <pwd.h>
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `underscore`

```
 * If 'dotscore' is TRUE, then check for the file first with a leading dot
 * and then with a leading underscore.
 *
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `used`

```

/* The order of the variables below is important, as the index number is used
   in the findfile() function */
```

[↑ Back to docs](tool_findfile_c_docs.md)


## V

### `variables`

```

/* The order of the variables below is important, as the index number is used
   in the findfile() function */
```

[↑ Back to docs](tool_findfile_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `was`

```
        if(!dotscore || xdg) {
          /* this is not looking for .curlrc, or the XDG_CONFIG_HOME was
             defined so we skip the extended c...
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `windows`

```
 *    the given file to be accessed there, then it is a match.
 * 2. Non-windows: try getpwuid
 */
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `with`

```
  const char *append;
  bool withoutdot;
};
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `withoutdot`

```
  const char *append;
  bool withoutdot;
};
```

[↑ Back to docs](tool_findfile_c_docs.md)


## X

### `XDG_CONFIG_HOME`

```
  { "CURL_HOME", NULL, FALSE },
  { "XDG_CONFIG_HOME", NULL, FALSE }, /* index == 1, used in the code */
  { "HOME", NULL, FALSE },
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `xdg`

```
  int i;
  bool xdg = FALSE;
  DEBUGASSERT(fname && fname[0]);
```

[↑ Back to docs](tool_findfile_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_findfile_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_findfile_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
