# Keywords Index: netrc.c

**Source:** `third_party/curl/lib/netrc.c`
**Total Keywords:** 261

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](netrc_c_docs.md)

### `after`

```
               delimiter that starts the stuff entered for this machine,
               after this we need to search for 'login' and
               'p...
```

[↑ Back to docs](netrc_c_docs.md)

### `allocated`

```
 *
 * *loginp and *passwordp MUST be allocated if they are not NULL when passed
 * in.
```

[↑ Back to docs](netrc_c_docs.md)

### `allocation`

```
              if(!login) {
                retcode = NETRC_FAILED; /* allocation failed */
                goto out;
```

[↑ Back to docs](netrc_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](netrc_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](netrc_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](netrc_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](netrc_c_docs.md)


## B

### `bad`

```
          if(escape || !endquote) {
            /* bad syntax, get out */
            retcode = NETRC_FAILED;
```

[↑ Back to docs](netrc_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](netrc_c_docs.md)

### `begin`

```
            /* Define a macro. A macro is defined with the specified name; its
               contents begin with the next .netrc line and continue un...
```

[↑ Back to docs](netrc_c_docs.md)

### `bool`

```
  char *password = *passwordp;
  bool specific_login = (login && *login != 0);
  bool login_alloc = FALSE;
```

[↑ Back to docs](netrc_c_docs.md)

### `break`

```
          /* end of line or the rest is a comment */
          break;

```

[↑ Back to docs](netrc_c_docs.md)

### `buf`

```
    bool done = FALSE;
    struct dynbuf buf;
    Curl_dyn_init(&buf, MAX_NETRC_LINE);
```

[↑ Back to docs](netrc_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](netrc_c_docs.md)

### `CURL_DISABLE_NETRC`

```
#include "curl_setup.h"
#ifndef CURL_DISABLE_NETRC

```

[↑ Back to docs](netrc_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](netrc_c_docs.md)

### `Curl_dyn_free`

```
out:
    Curl_dyn_free(&buf);
    if(!retcode) {
```

[↑ Back to docs](netrc_c_docs.md)

### `Curl_dyn_init`

```
    struct dynbuf buf;
    Curl_dyn_init(&buf, MAX_NETRC_LINE);

```

[↑ Back to docs](netrc_c_docs.md)

### `Curl_dyn_ptr`

```
      bool quoted;
      char *netrcbuffer = Curl_dyn_ptr(&buf);
      if(state == MACDEF) {
```

[↑ Back to docs](netrc_c_docs.md)

### `Curl_get_line`

```

    while(!done && Curl_get_line(&buf, file)) {
      char *tok;
```

[↑ Back to docs](netrc_c_docs.md)

### `Curl_parsenetrc`

```
 */
int Curl_parsenetrc(const char *host, char **loginp, char **passwordp,
                    char *netrcfile)
```

[↑ Back to docs](netrc_c_docs.md)

### `Curl_timestrcmp`

```
            if(specific_login) {
              state_our_login = !Curl_timestrcmp(login, tok);
            }
```

[↑ Back to docs](netrc_c_docs.md)

### `case`

```
#include "strtok.h"
#include "strcase.h"
#include "curl_get_line.h"
```

[↑ Back to docs](netrc_c_docs.md)

### `char`

```
 */
static int parsenetrc(const char *host,
                      char **loginp,
```

[↑ Back to docs](netrc_c_docs.md)

### `characters`

```
               contents begin with the next .netrc line and continue until a
               null line (consecutive new-line characters) is encountered...
```

[↑ Back to docs](netrc_c_docs.md)

### `comment`

```
        if(!*tok || (*tok == '#'))
          /* end of line or the rest is a comment */
          break;
```

[↑ Back to docs](netrc_c_docs.md)

### `concerning`

```
        case HOSTVALID:
          /* we are now parsing sub-keywords concerning "our" host */
          if(state_login) {
```

[↑ Back to docs](netrc_c_docs.md)

### `consecutive`

```
               contents begin with the next .netrc line and continue until a
               null line (consecutive new-line characters) is encountered...
```

[↑ Back to docs](netrc_c_docs.md)

### `const`

```
 */
static int parsenetrc(const char *host,
                      char **loginp,
```

[↑ Back to docs](netrc_c_docs.md)

### `contents`

```
            /* Define a macro. A macro is defined with the specified name; its
               contents begin with the next .netrc line and continue un...
```

[↑ Back to docs](netrc_c_docs.md)

### `continue`

```
        else
          continue;
      }
```

[↑ Back to docs](netrc_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](netrc_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](netrc_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](netrc_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](netrc_c_docs.md)

### `curl_get_line`

```
#include "strcase.h"
#include "curl_get_line.h"

```

[↑ Back to docs](netrc_c_docs.md)

### `curl_getenv`

```
    char *home = NULL;
    char *homea = curl_getenv("HOME"); /* portable environment reader */
    if(homea) {
```

[↑ Back to docs](netrc_c_docs.md)

### `curl_maprintf`

```

    filealloc = curl_maprintf("%s%s.netrc", home, DIR_CHAR);
    if(!filealloc) {
```

[↑ Back to docs](netrc_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](netrc_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](netrc_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"
#ifndef CURL_DISABLE_NETRC
```

[↑ Back to docs](netrc_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(netrcfile);

```

[↑ Back to docs](netrc_c_docs.md)

### `DIR_CHAR`

```

    filealloc = curl_maprintf("%s%s.netrc", home, DIR_CHAR);
    if(!filealloc) {
```

[↑ Back to docs](netrc_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](netrc_c_docs.md)

### `Define`

```
          if(strcasecompare("macdef", tok)) {
            /* Define a macro. A macro is defined with the specified name; its
               contents b...
```

[↑ Back to docs](netrc_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](netrc_c_docs.md)

### `default`

```
          }
          else if(strcasecompare("default", tok)) {
            state = HOSTVALID;
```

[↑ Back to docs](netrc_c_docs.md)

### `define`

```

#define NETRC_FILE_MISSING 1
#define NETRC_FAILED -1
```

[↑ Back to docs](netrc_c_docs.md)

### `defined`

```
          if(strcasecompare("macdef", tok)) {
            /* Define a macro. A macro is defined with the specified name; its
               contents b...
```

[↑ Back to docs](netrc_c_docs.md)

### `delimiter`

```
            /* the next tok is the machine name, this is in itself the
               delimiter that starts the stuff entered for this machine,
      ...
```

[↑ Back to docs](netrc_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](netrc_c_docs.md)

### `did`

```
            state = HOSTVALID;
            retcode = NETRC_SUCCESS; /* we did find our host */
          }
```

[↑ Back to docs](netrc_c_docs.md)

### `directory`

```
    if(!home)
      return retcode; /* no home directory found (or possibly out of
                         memory) */
```

[↑ Back to docs](netrc_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](netrc_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](netrc_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](netrc_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](netrc_c_docs.md)

### `done`

```
  if(file) {
    bool done = FALSE;
    struct dynbuf buf;
```

[↑ Back to docs](netrc_c_docs.md)

### `double`

```

        /* leading double-quote means quoted string */
        quoted = (*tok == '\"');
```

[↑ Back to docs](netrc_c_docs.md)

### `dynbuf`

```
    bool done = FALSE;
    struct dynbuf buf;
    Curl_dyn_init(&buf, MAX_NETRC_LINE);
```

[↑ Back to docs](netrc_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](netrc_c_docs.md)

### `elif`

```
      }
#elif defined(HAVE_GETPWUID) && defined(HAVE_GETEUID)
    }
```

[↑ Back to docs](netrc_c_docs.md)

### `else`

```
          state = NOTHING;
        else
          continue;
```

[↑ Back to docs](netrc_c_docs.md)

### `encountered`

```
               contents begin with the next .netrc line and continue until a
               null line (consecutive new-line characters) is encountered...
```

[↑ Back to docs](netrc_c_docs.md)

### `end`

```
#include <pwd.h>
#endif

```

[↑ Back to docs](netrc_c_docs.md)

### `endif`

```
#include <pwd.h>
#endif

```

[↑ Back to docs](netrc_c_docs.md)

### `ending`

```
            else if(s == '\"') {
              tok_end++; /* pass the ending quote */
              endquote = TRUE;
```

[↑ Back to docs](netrc_c_docs.md)

### `endquote`

```
          bool escape = FALSE;
          bool endquote = FALSE;
          char *store = tok;
```

[↑ Back to docs](netrc_c_docs.md)

### `entered`

```
            /* the next tok is the machine name, this is in itself the
               delimiter that starts the stuff entered for this machine,
      ...
```

[↑ Back to docs](netrc_c_docs.md)

### `enum`

```

enum host_lookup_state {
  NOTHING,
```

[↑ Back to docs](netrc_c_docs.md)

### `environment`

```
    char *home = NULL;
    char *homea = curl_getenv("HOME"); /* portable environment reader */
    if(homea) {
```

[↑ Back to docs](netrc_c_docs.md)

### `escape`

```
        else {
          bool escape = FALSE;
          bool endquote = FALSE;
```

[↑ Back to docs](netrc_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](netrc_c_docs.md)


## F

### `FALSE`

```
  bool specific_login = (login && *login != 0);
  bool login_alloc = FALSE;
  bool password_alloc = FALSE;
```

[↑ Back to docs](netrc_c_docs.md)

### `FILE`

```

#define NETRC_FILE_MISSING 1
#define NETRC_FAILED -1
```

[↑ Back to docs](netrc_c_docs.md)

### `FOPEN_READTEXT`

```

  file = fopen(netrcfile, FOPEN_READTEXT);
  if(file) {
```

[↑ Back to docs](netrc_c_docs.md)

### `Found`

```

  char state_login = 0;      /* Found a login keyword */
  char state_password = 0;   /* Found a password keyword */
```

[↑ Back to docs](netrc_c_docs.md)

### `failed`

```
              if(!login) {
                retcode = NETRC_FAILED; /* allocation failed */
                goto out;
```

[↑ Back to docs](netrc_c_docs.md)

### `fallback`

```
    if(retcode == NETRC_FILE_MISSING) {
      /* fallback to the old-style "_netrc" file */
      filealloc = curl_maprintf("%s%s_netrc", home, DIR_CH...
```

[↑ Back to docs](netrc_c_docs.md)

### `fclose`

```
    }
    fclose(file);
  }
```

[↑ Back to docs](netrc_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](netrc_c_docs.md)

### `filealloc`

```
  int retcode = 1;
  char *filealloc = NULL;

```

[↑ Back to docs](netrc_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](netrc_c_docs.md)

### `find`

```
            state = HOSTVALID;
            retcode = NETRC_SUCCESS; /* we did find our host */
          }
```

[↑ Back to docs](netrc_c_docs.md)

### `first`

```
          tok++;
        /* tok is first non-space letter */
        if(!*tok || (*tok == '#'))
```

[↑ Back to docs](netrc_c_docs.md)

### `fopen`

```

  file = fopen(netrcfile, FOPEN_READTEXT);
  if(file) {
```

[↑ Back to docs](netrc_c_docs.md)

### `for`

```
            /* the next tok is the machine name, this is in itself the
               delimiter that starts the stuff entered for this machine,
      ...
```

[↑ Back to docs](netrc_c_docs.md)

### `found`

```
  NOTHING,
  HOSTFOUND,    /* the 'machine' keyword was found */
  HOSTVALID,    /* this is "our" machine! */
```

[↑ Back to docs](netrc_c_docs.md)

### `free`

```
              if(login_alloc) {
                free(login);
                login_alloc = FALSE;
```

[↑ Back to docs](netrc_c_docs.md)

### `from`

```

/* Get user and password from .netrc when given a machine name */

```

[↑ Back to docs](netrc_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](netrc_c_docs.md)


## G

### `Get`

```

/* Get user and password from .netrc when given a machine name */

```

[↑ Back to docs](netrc_c_docs.md)

### `get`

```
#include "strcase.h"
#include "curl_get_line.h"

```

[↑ Back to docs](netrc_c_docs.md)

### `geteuid`

```
      struct passwd pw, *pw_res;
      if(!getpwuid_r(geteuid(), &pw, pwbuf, sizeof(pwbuf), &pw_res)
         && pw_res) {
```

[↑ Back to docs](netrc_c_docs.md)

### `getpwuid`

```
      struct passwd pw, *pw_res;
      if(!getpwuid_r(geteuid(), &pw, pwbuf, sizeof(pwbuf), &pw_res)
         && pw_res) {
```

[↑ Back to docs](netrc_c_docs.md)

### `getpwuid_r`

```
      struct passwd pw, *pw_res;
      if(!getpwuid_r(geteuid(), &pw, pwbuf, sizeof(pwbuf), &pw_res)
         && pw_res) {
```

[↑ Back to docs](netrc_c_docs.md)

### `given`

```

/* Get user and password from .netrc when given a machine name */

```

[↑ Back to docs](netrc_c_docs.md)

### `goto`

```
            retcode = NETRC_FAILED;
            goto out;
          }
```

[↑ Back to docs](netrc_c_docs.md)


## H

### `HAVE_GETEUID`

```
  if(!netrcfile) {
#if defined(HAVE_GETPWUID_R) && defined(HAVE_GETEUID)
    char pwbuf[1024];
```

[↑ Back to docs](netrc_c_docs.md)

### `HAVE_GETPWUID`

```
  if(!netrcfile) {
#if defined(HAVE_GETPWUID_R) && defined(HAVE_GETEUID)
    char pwbuf[1024];
```

[↑ Back to docs](netrc_c_docs.md)

### `HAVE_GETPWUID_R`

```
  if(!netrcfile) {
#if defined(HAVE_GETPWUID_R) && defined(HAVE_GETEUID)
    char pwbuf[1024];
```

[↑ Back to docs](netrc_c_docs.md)

### `HAVE_PWD_H`

```

#ifdef HAVE_PWD_H
#include <pwd.h>
```

[↑ Back to docs](netrc_c_docs.md)

### `HOME`

```
    char *home = NULL;
    char *homea = curl_getenv("HOME"); /* portable environment reader */
    if(homea) {
```

[↑ Back to docs](netrc_c_docs.md)

### `HOSTFOUND`

```
  NOTHING,
  HOSTFOUND,    /* the 'machine' keyword was found */
  HOSTVALID,    /* this is "our" machine! */
```

[↑ Back to docs](netrc_c_docs.md)

### `HOSTVALID`

```
  HOSTFOUND,    /* the 'machine' keyword was found */
  HOSTVALID,    /* this is "our" machine! */
  MACDEF
```

[↑ Back to docs](netrc_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](netrc_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](netrc_c_docs.md)

### `here`

```
          else if(strcasecompare("machine", tok)) {
            /* ok, there is machine here go => */
            state = HOSTFOUND;
```

[↑ Back to docs](netrc_c_docs.md)

### `home`

```
#endif
    char *home = NULL;
    char *homea = curl_getenv("HOME"); /* portable environment reader */
```

[↑ Back to docs](netrc_c_docs.md)

### `homea`

```
    char *home = NULL;
    char *homea = curl_getenv("HOME"); /* portable environment reader */
    if(homea) {
```

[↑ Back to docs](netrc_c_docs.md)

### `host`

```

enum host_lookup_state {
  NOTHING,
```

[↑ Back to docs](netrc_c_docs.md)

### `host_lookup_state`

```

enum host_lookup_state {
  NOTHING,
```

[↑ Back to docs](netrc_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](netrc_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](netrc_c_docs.md)


## I

### `ISBLANK`

```
      while(tok) {
        while(ISBLANK(*tok))
          tok++;
```

[↑ Back to docs](netrc_c_docs.md)

### `ISSPACE`

```
        if(!quoted) {
          while(!ISSPACE(*tok_end))
            tok_end++;
```

[↑ Back to docs](netrc_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](netrc_c_docs.md)

### `ifdef`

```

#ifdef HAVE_PWD_H
#include <pwd.h>
```

[↑ Back to docs](netrc_c_docs.md)

### `ifndef`

```
#include "curl_setup.h"
#ifndef CURL_DISABLE_NETRC

```

[↑ Back to docs](netrc_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](netrc_c_docs.md)

### `include`

```

#include "curl_setup.h"
#ifndef CURL_DISABLE_NETRC
```

[↑ Back to docs](netrc_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](netrc_c_docs.md)

### `its`

```
          if(strcasecompare("macdef", tok)) {
            /* Define a macro. A macro is defined with the specified name; its
               contents b...
```

[↑ Back to docs](netrc_c_docs.md)

### `itself`

```
          else if(strcasecompare("machine", tok)) {
            /* the next tok is the machine name, this is in itself the
               delimiter th...
```

[↑ Back to docs](netrc_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](netrc_c_docs.md)

### `keyword`

```
  NOTHING,
  HOSTFOUND,    /* the 'machine' keyword was found */
  HOSTVALID,    /* this is "our" machine! */
```

[↑ Back to docs](netrc_c_docs.md)

### `keywords`

```
        case HOSTVALID:
          /* we are now parsing sub-keywords concerning "our" host */
          if(state_login) {
```

[↑ Back to docs](netrc_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](netrc_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](netrc_c_docs.md)

### `leading`

```

        /* leading double-quote means quoted string */
        quoted = (*tok == '\"');
```

[↑ Back to docs](netrc_c_docs.md)

### `less`

```
  int state_our_login = TRUE;  /* With specific_login, found *our* login
                                  name (or login-less line) */

```

[↑ Back to docs](netrc_c_docs.md)

### `letter`

```
          tok++;
        /* tok is first non-space letter */
        if(!*tok || (*tok == '#'))
```

[↑ Back to docs](netrc_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](netrc_c_docs.md)

### `line`

```
#include "strcase.h"
#include "curl_get_line.h"

```

[↑ Back to docs](netrc_c_docs.md)

### `login`

```
static int parsenetrc(const char *host,
                      char **loginp,
                      char **passwordp,
```

[↑ Back to docs](netrc_c_docs.md)

### `login_alloc`

```
  bool specific_login = (login && *login != 0);
  bool login_alloc = FALSE;
  bool password_alloc = FALSE;
```

[↑ Back to docs](netrc_c_docs.md)

### `loginp`

```
static int parsenetrc(const char *host,
                      char **loginp,
                      char **passwordp,
```

[↑ Back to docs](netrc_c_docs.md)


## M

### `MACDEF`

```
  HOSTVALID,    /* this is "our" machine! */
  MACDEF
};
```

[↑ Back to docs](netrc_c_docs.md)

### `MAX_NETRC_LINE`

```

#define MAX_NETRC_LINE 4096

```

[↑ Back to docs](netrc_c_docs.md)

### `MUST`

```
 *
 * *loginp and *passwordp MUST be allocated if they are not NULL when passed
 * in.
```

[↑ Back to docs](netrc_c_docs.md)

### `macdef`

```
        case NOTHING:
          if(strcasecompare("macdef", tok)) {
            /* Define a macro. A macro is defined with the specified name; its
```

[↑ Back to docs](netrc_c_docs.md)

### `machine`

```

/* Get user and password from .netrc when given a machine name */

```

[↑ Back to docs](netrc_c_docs.md)

### `macro`

```
          if(strcasecompare("macdef", tok)) {
            /* Define a macro. A macro is defined with the specified name; its
               contents b...
```

[↑ Back to docs](netrc_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](netrc_c_docs.md)

### `means`

```

        /* leading double-quote means quoted string */
        quoted = (*tok == '\"');
```

[↑ Back to docs](netrc_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](netrc_c_docs.md)

### `memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](netrc_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](netrc_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](netrc_c_docs.md)


## N

### `NETRC_FAILED`

```
#define NETRC_FILE_MISSING 1
#define NETRC_FAILED -1
#define NETRC_SUCCESS 0
```

[↑ Back to docs](netrc_c_docs.md)

### `NETRC_FILE_MISSING`

```

#define NETRC_FILE_MISSING 1
#define NETRC_FAILED -1
```

[↑ Back to docs](netrc_c_docs.md)

### `NETRC_SUCCESS`

```
#define NETRC_FAILED -1
#define NETRC_SUCCESS 0

```

[↑ Back to docs](netrc_c_docs.md)

### `NOTHING`

```
enum host_lookup_state {
  NOTHING,
  HOSTFOUND,    /* the 'machine' keyword was found */
```

[↑ Back to docs](netrc_c_docs.md)

### `NULL`

```
 *
 * *loginp and *passwordp MUST be allocated if they are not NULL when passed
 * in.
```

[↑ Back to docs](netrc_c_docs.md)

### `name`

```

/* Get user and password from .netrc when given a machine name */

```

[↑ Back to docs](netrc_c_docs.md)

### `need`

```
               delimiter that starts the stuff entered for this machine,
               after this we need to search for 'login' and
               'p...
```

[↑ Back to docs](netrc_c_docs.md)

### `netrc`

```
#include <curl/curl.h>
#include "netrc.h"
#include "strtok.h"
```

[↑ Back to docs](netrc_c_docs.md)

### `netrcbuffer`

```
      bool quoted;
      char *netrcbuffer = Curl_dyn_ptr(&buf);
      if(state == MACDEF) {
```

[↑ Back to docs](netrc_c_docs.md)

### `netrcfile`

```
                      char **passwordp,
                      char *netrcfile)
{
```

[↑ Back to docs](netrc_c_docs.md)

### `new`

```
               contents begin with the next .netrc line and continue until a
               null line (consecutive new-line characters) is encountered...
```

[↑ Back to docs](netrc_c_docs.md)

### `next`

```
            /* Define a macro. A macro is defined with the specified name; its
               contents begin with the next .netrc line and continue un...
```

[↑ Back to docs](netrc_c_docs.md)

### `non`

```
          tok++;
        /* tok is first non-space letter */
        if(!*tok || (*tok == '#'))
```

[↑ Back to docs](netrc_c_docs.md)

### `not`

```
          else
            /* not our host */
            state = NOTHING;
```

[↑ Back to docs](netrc_c_docs.md)

### `now`

```
        case HOSTVALID:
          /* we are now parsing sub-keywords concerning "our" host */
          if(state_login) {
```

[↑ Back to docs](netrc_c_docs.md)

### `null`

```
               contents begin with the next .netrc line and continue until a
               null line (consecutive new-line characters) is encountered...
```

[↑ Back to docs](netrc_c_docs.md)


## O

### `old`

```
    if(retcode == NETRC_FILE_MISSING) {
      /* fallback to the old-style "_netrc" file */
      filealloc = curl_maprintf("%s%s_netrc", home, DIR_CH...
```

[↑ Back to docs](netrc_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](netrc_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](netrc_c_docs.md)

### `our`

```
  HOSTFOUND,    /* the 'machine' keyword was found */
  HOSTVALID,    /* this is "our" machine! */
  MACDEF
```

[↑ Back to docs](netrc_c_docs.md)

### `out`

```
          if(escape || !endquote) {
            /* bad syntax, get out */
            retcode = NETRC_FAILED;
```

[↑ Back to docs](netrc_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](netrc_c_docs.md)

### `parsenetrc`

```
 */
static int parsenetrc(const char *host,
                      char **loginp,
```

[↑ Back to docs](netrc_c_docs.md)

### `parsing`

```
        case HOSTVALID:
          /* we are now parsing sub-keywords concerning "our" host */
          if(state_login) {
```

[↑ Back to docs](netrc_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](netrc_c_docs.md)

### `pass`

```

/* Get user and password from .netrc when given a machine name */

```

[↑ Back to docs](netrc_c_docs.md)

### `passed`

```
 *
 * *loginp and *passwordp MUST be allocated if they are not NULL when passed
 * in.
```

[↑ Back to docs](netrc_c_docs.md)

### `passwd`

```
    else {
      struct passwd pw, *pw_res;
      if(!getpwuid_r(geteuid(), &pw, pwbuf, sizeof(pwbuf), &pw_res)
```

[↑ Back to docs](netrc_c_docs.md)

### `password`

```

/* Get user and password from .netrc when given a machine name */

```

[↑ Back to docs](netrc_c_docs.md)

### `password_alloc`

```
  bool login_alloc = FALSE;
  bool password_alloc = FALSE;
  enum host_lookup_state state = NOTHING;
```

[↑ Back to docs](netrc_c_docs.md)

### `passwordp`

```
                      char **loginp,
                      char **passwordp,
                      char *netrcfile)
```

[↑ Back to docs](netrc_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](netrc_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](netrc_c_docs.md)

### `portable`

```
    char *home = NULL;
    char *homea = curl_getenv("HOME"); /* portable environment reader */
    if(homea) {
```

[↑ Back to docs](netrc_c_docs.md)

### `possibly`

```
    if(!home)
      return retcode; /* no home directory found (or possibly out of
                         memory) */
```

[↑ Back to docs](netrc_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](netrc_c_docs.md)

### `pw_dir`

```
         && pw_res) {
        home = pw.pw_dir;
      }
```

[↑ Back to docs](netrc_c_docs.md)

### `pw_res`

```
    else {
      struct passwd pw, *pw_res;
      if(!getpwuid_r(geteuid(), &pw, pwbuf, sizeof(pwbuf), &pw_res)
```

[↑ Back to docs](netrc_c_docs.md)

### `pwbuf`

```
#if defined(HAVE_GETPWUID_R) && defined(HAVE_GETEUID)
    char pwbuf[1024];
#endif
```

[↑ Back to docs](netrc_c_docs.md)

### `pwd`

```
#ifdef HAVE_PWD_H
#include <pwd.h>
#endif
```

[↑ Back to docs](netrc_c_docs.md)


## Q

### `quote`

```
      char *tok_end;
      bool quoted;
      char *netrcbuffer = Curl_dyn_ptr(&buf);
```

[↑ Back to docs](netrc_c_docs.md)

### `quoted`

```
      char *tok_end;
      bool quoted;
      char *netrcbuffer = Curl_dyn_ptr(&buf);
```

[↑ Back to docs](netrc_c_docs.md)


## R

### `Returns`

```
/*
 * Returns zero on success.
 */
```

[↑ Back to docs](netrc_c_docs.md)

### `reader`

```
    char *home = NULL;
    char *homea = curl_getenv("HOME"); /* portable environment reader */
    if(homea) {
```

[↑ Back to docs](netrc_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](netrc_c_docs.md)

### `rest`

```
        if(!*tok || (*tok == '#'))
          /* end of line or the rest is a comment */
          break;
```

[↑ Back to docs](netrc_c_docs.md)

### `retcode`

```
  FILE *file;
  int retcode = NETRC_FILE_MISSING;
  char *login = *loginp;
```

[↑ Back to docs](netrc_c_docs.md)

### `return`

```

  return retcode;
}
```

[↑ Back to docs](netrc_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](netrc_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](netrc_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](netrc_c_docs.md)

### `s_netrc`

```
      /* fallback to the old-style "_netrc" file */
      filealloc = curl_maprintf("%s%s_netrc", home, DIR_CHAR);
      if(!filealloc) {
```

[↑ Back to docs](netrc_c_docs.md)

### `search`

```
               delimiter that starts the stuff entered for this machine,
               after this we need to search for 'login' and
               'p...
```

[↑ Back to docs](netrc_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](netrc_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](netrc_c_docs.md)

### `sizeof`

```
      struct passwd pw, *pw_res;
      if(!getpwuid_r(geteuid(), &pw, pwbuf, sizeof(pwbuf), &pw_res)
         && pw_res) {
```

[↑ Back to docs](netrc_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](netrc_c_docs.md)

### `space`

```
          tok++;
        /* tok is first non-space letter */
        if(!*tok || (*tok == '#'))
```

[↑ Back to docs](netrc_c_docs.md)

### `specific_login`

```
  char *password = *passwordp;
  bool specific_login = (login && *login != 0);
  bool login_alloc = FALSE;
```

[↑ Back to docs](netrc_c_docs.md)

### `specified`

```
          if(strcasecompare("macdef", tok)) {
            /* Define a macro. A macro is defined with the specified name; its
               contents b...
```

[↑ Back to docs](netrc_c_docs.md)

### `starts`

```
            /* the next tok is the machine name, this is in itself the
               delimiter that starts the stuff entered for this machine,
      ...
```

[↑ Back to docs](netrc_c_docs.md)

### `state`

```

enum host_lookup_state {
  NOTHING,
```

[↑ Back to docs](netrc_c_docs.md)

### `state_login`

```

  char state_login = 0;      /* Found a login keyword */
  char state_password = 0;   /* Found a password keyword */
```

[↑ Back to docs](netrc_c_docs.md)

### `state_our_login`

```
  char state_password = 0;   /* Found a password keyword */
  int state_our_login = TRUE;  /* With specific_login, found *our* login
                 ...
```

[↑ Back to docs](netrc_c_docs.md)

### `state_password`

```
  char state_login = 0;      /* Found a login keyword */
  char state_password = 0;   /* Found a password keyword */
  int state_our_login = TRUE;  /*...
```

[↑ Back to docs](netrc_c_docs.md)

### `static`

```
 */
static int parsenetrc(const char *host,
                      char **loginp,
```

[↑ Back to docs](netrc_c_docs.md)

### `store`

```
          bool endquote = FALSE;
          char *store = tok;
          tok_end++; /* pass the leading quote */
```

[↑ Back to docs](netrc_c_docs.md)

### `strcase`

```
#include "strtok.h"
#include "strcase.h"
#include "curl_get_line.h"
```

[↑ Back to docs](netrc_c_docs.md)

### `strcasecompare`

```
        case NOTHING:
          if(strcasecompare("macdef", tok)) {
            /* Define a macro. A macro is defined with the specified name; its
```

[↑ Back to docs](netrc_c_docs.md)

### `strdup`

```
              }
              login = strdup(tok);
              if(!login) {
```

[↑ Back to docs](netrc_c_docs.md)

### `string`

```

        /* leading double-quote means quoted string */
        quoted = (*tok == '\"');
```

[↑ Back to docs](netrc_c_docs.md)

### `strlen`

```
        case MACDEF:
          if(!strlen(tok)) {
            state = NOTHING;
```

[↑ Back to docs](netrc_c_docs.md)

### `strtok`

```
#include "netrc.h"
#include "strtok.h"
#include "strcase.h"
```

[↑ Back to docs](netrc_c_docs.md)

### `struct`

```
    bool done = FALSE;
    struct dynbuf buf;
    Curl_dyn_init(&buf, MAX_NETRC_LINE);
```

[↑ Back to docs](netrc_c_docs.md)

### `stuff`

```
            /* the next tok is the machine name, this is in itself the
               delimiter that starts the stuff entered for this machine,
      ...
```

[↑ Back to docs](netrc_c_docs.md)

### `style`

```
    if(retcode == NETRC_FILE_MISSING) {
      /* fallback to the old-style "_netrc" file */
      filealloc = curl_maprintf("%s%s_netrc", home, DIR_CH...
```

[↑ Back to docs](netrc_c_docs.md)

### `sub`

```
        case HOSTVALID:
          /* we are now parsing sub-keywords concerning "our" host */
          if(state_login) {
```

[↑ Back to docs](netrc_c_docs.md)

### `success`

```
/*
 * Returns zero on success.
 */
```

[↑ Back to docs](netrc_c_docs.md)

### `switch`

```
              escape = FALSE;
              switch(s) {
              case 'n':
```

[↑ Back to docs](netrc_c_docs.md)

### `syntax`

```
          if(escape || !endquote) {
            /* bad syntax, get out */
            retcode = NETRC_FAILED;
```

[↑ Back to docs](netrc_c_docs.md)


## T

### `TRUE`

```
  char state_password = 0;   /* Found a password keyword */
  int state_our_login = TRUE;  /* With specific_login, found *our* login
                 ...
```

[↑ Back to docs](netrc_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](netrc_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](netrc_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](netrc_c_docs.md)

### `that`

```
            /* the next tok is the machine name, this is in itself the
               delimiter that starts the stuff entered for this machine,
      ...
```

[↑ Back to docs](netrc_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](netrc_c_docs.md)

### `there`

```
          else if(strcasecompare("machine", tok)) {
            /* ok, there is machine here go => */
            state = HOSTFOUND;
```

[↑ Back to docs](netrc_c_docs.md)

### `they`

```
 *
 * *loginp and *passwordp MUST be allocated if they are not NULL when passed
 * in.
```

[↑ Back to docs](netrc_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](netrc_c_docs.md)

### `tok`

```
#include "netrc.h"
#include "strtok.h"
#include "strcase.h"
```

[↑ Back to docs](netrc_c_docs.md)

### `tok_end`

```
      char *tok;
      char *tok_end;
      bool quoted;
```

[↑ Back to docs](netrc_c_docs.md)


## U

### `USERPROFILE`

```
    else {
      homea = curl_getenv("USERPROFILE");
      if(homea) {
```

[↑ Back to docs](netrc_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](netrc_c_docs.md)

### `unittest`

```
/*
 * @unittest: 1304
 *
```

[↑ Back to docs](netrc_c_docs.md)

### `until`

```
            /* Define a macro. A macro is defined with the specified name; its
               contents begin with the next .netrc line and continue un...
```

[↑ Back to docs](netrc_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](netrc_c_docs.md)

### `user`

```

/* Get user and password from .netrc when given a machine name */

```

[↑ Back to docs](netrc_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](netrc_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](netrc_c_docs.md)

### `With`

```
  char state_password = 0;   /* Found a password keyword */
  int state_our_login = TRUE;  /* With specific_login, found *our* login
                 ...
```

[↑ Back to docs](netrc_c_docs.md)

### `was`

```
  NOTHING,
  HOSTFOUND,    /* the 'machine' keyword was found */
  HOSTVALID,    /* this is "our" machine! */
```

[↑ Back to docs](netrc_c_docs.md)

### `when`

```

/* Get user and password from .netrc when given a machine name */

```

[↑ Back to docs](netrc_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](netrc_c_docs.md)

### `while`

```

    while(!done && Curl_get_line(&buf, file)) {
      char *tok;
```

[↑ Back to docs](netrc_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](netrc_c_docs.md)

### `with`

```
          if(strcasecompare("macdef", tok)) {
            /* Define a macro. A macro is defined with the specified name; its
               contents b...
```

[↑ Back to docs](netrc_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](netrc_c_docs.md)

### `yes`

```
          if(strcasecompare(host, tok)) {
            /* and yes, this is our host! */
            state = HOSTVALID;
```

[↑ Back to docs](netrc_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](netrc_c_docs.md)


## Z

### `zero`

```
/*
 * Returns zero on success.
 */
```

[↑ Back to docs](netrc_c_docs.md)


## _

### `_netrc`

```
    if(retcode == NETRC_FILE_MISSING) {
      /* fallback to the old-style "_netrc" file */
      filealloc = curl_maprintf("%s%s_netrc", home, DIR_CH...
```

[↑ Back to docs](netrc_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
