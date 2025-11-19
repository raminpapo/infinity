# Keywords Index: fopen.c

**Source:** `third_party/curl/lib/fopen.c`
**Total Keywords:** 209

---


## A

### `AND`

```
  directory and filename components then returns the directory component up
  to, *AND INCLUDING*, a final '/'. If there is no directory in the path,
...
```

[↑ Back to docs](fopen_c_docs.md)

### `ANDROID`

```
  result = CURLE_WRITE_ERROR;
#if (defined(ANDROID) || defined(__ANDROID__)) && \
    (defined(__i386__) || defined(__arm__))
```

[↑ Back to docs](fopen_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](fopen_c_docs.md)

### `after`

```
 * name at the time of the open, this function will clone the mode from that
 * file. if 'tempname' is non-NULL, it needs a rename after the file is
 ...
```

[↑ Back to docs](fopen_c_docs.md)

### `all`

```

  This function returns a pointer to malloc'ed memory.

```

[↑ Back to docs](fopen_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](fopen_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](fopen_c_docs.md)

### `any`

```
  if(n) {
    /* find the rightmost path separator, if any */
    while(n && !IS_SEP(path[n-1]))
```

[↑ Back to docs](fopen_c_docs.md)

### `append`

```
    return NULL;
  /* if there was a directory, append a single trailing slash */
  if(n && Curl_dyn_addn(&out, PATHSEP, 1))
```

[↑ Back to docs](fopen_c_docs.md)

### `aprintf`

```
       system */
    tempstore = aprintf("%s%s.tmp", dir, randbuf);
    free(dir);
```

[↑ Back to docs](fopen_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](fopen_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](fopen_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](fopen_c_docs.md)

### `breaks`

```
/*
  The dirslash() function breaks a null-terminated pathname string into
  directory and filename components then returns the directory component up
```

[↑ Back to docs](fopen_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](fopen_c_docs.md)

### `CURLE_OK`

```
  if(fstat(fileno(*fh), &sb) == -1 || !S_ISREG(sb.st_mode)) {
    return CURLE_OK;
  }
```

[↑ Back to docs](fopen_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!tempstore) {
    result = CURLE_OUT_OF_MEMORY;
    goto fail;
```

[↑ Back to docs](fopen_c_docs.md)

### `CURLE_WRITE_ERROR`

```
{
  CURLcode result = CURLE_WRITE_ERROR;
  unsigned char randbuf[41];
```

[↑ Back to docs](fopen_c_docs.md)

### `CURL_DISABLE_ALTSVC`

```

#if !defined(CURL_DISABLE_COOKIES) || !defined(CURL_DISABLE_ALTSVC) ||  \
  !defined(CURL_DISABLE_HSTS)
```

[↑ Back to docs](fopen_c_docs.md)

### `CURL_DISABLE_COOKIES`

```

#if !defined(CURL_DISABLE_COOKIES) || !defined(CURL_DISABLE_ALTSVC) ||  \
  !defined(CURL_DISABLE_HSTS)
```

[↑ Back to docs](fopen_c_docs.md)

### `CURL_DISABLE_HSTS`

```
#if !defined(CURL_DISABLE_COOKIES) || !defined(CURL_DISABLE_ALTSVC) ||  \
  !defined(CURL_DISABLE_HSTS)

```

[↑ Back to docs](fopen_c_docs.md)

### `CURL_MAX_INPUT_LENGTH`

```
  DEBUGASSERT(path);
  Curl_dyn_init(&out, CURL_MAX_INPUT_LENGTH);
  n = strlen(path);
```

[↑ Back to docs](fopen_c_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_fopen(struct Curl_easy *data, const char *filename,
                    FILE **fh, char **tempname)
```

[↑ Back to docs](fopen_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](fopen_c_docs.md)

### `Curl_dyn_addn`

```
  }
  if(Curl_dyn_addn(&out, path, n))
    return NULL;
```

[↑ Back to docs](fopen_c_docs.md)

### `Curl_dyn_init`

```
  DEBUGASSERT(path);
  Curl_dyn_init(&out, CURL_MAX_INPUT_LENGTH);
  n = strlen(path);
```

[↑ Back to docs](fopen_c_docs.md)

### `Curl_dyn_ptr`

```
    return NULL;
  return Curl_dyn_ptr(&out);
}
```

[↑ Back to docs](fopen_c_docs.md)

### `Curl_easy`

```
 */
CURLcode Curl_fopen(struct Curl_easy *data, const char *filename,
                    FILE **fh, char **tempname)
```

[↑ Back to docs](fopen_c_docs.md)

### `Curl_fopen`

```
/*
 * Curl_fopen() opens a file for writing with a temp name, to be renamed
 * to the final name when completed. If there is an existing file using th...
```

[↑ Back to docs](fopen_c_docs.md)

### `Curl_rand_alnum`

```

  result = Curl_rand_alnum(data, randbuf, sizeof(randbuf));
  if(result)
```

[↑ Back to docs](fopen_c_docs.md)

### `char`

```

static char *dirslash(const char *path)
{
```

[↑ Back to docs](fopen_c_docs.md)

### `clone`

```
 * to the final name when completed. If there is an existing file using this
 * name at the time of the open, this function will clone the mode from t...
```

[↑ Back to docs](fopen_c_docs.md)

### `close`

```
  }
  fclose(*fh);
  *fh = NULL;
```

[↑ Back to docs](fopen_c_docs.md)

### `completed`

```
 * Curl_fopen() opens a file for writing with a temp name, to be renamed
 * to the final name when completed. If there is an existing file using this
...
```

[↑ Back to docs](fopen_c_docs.md)

### `component`

```
  The dirslash() function breaks a null-terminated pathname string into
  directory and filename components then returns the directory component up
  ...
```

[↑ Back to docs](fopen_c_docs.md)

### `components`

```
  The dirslash() function breaks a null-terminated pathname string into
  directory and filename components then returns the directory component up
  ...
```

[↑ Back to docs](fopen_c_docs.md)

### `const`

```

static char *dirslash(const char *path)
{
```

[↑ Back to docs](fopen_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](fopen_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](fopen_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](fopen_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](fopen_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](fopen_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](fopen_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](fopen_c_docs.md)


## D

### `DEBUGASSERT`

```
  struct dynbuf out;
  DEBUGASSERT(path);
  Curl_dyn_init(&out, CURL_MAX_INPUT_LENGTH);
```

[↑ Back to docs](fopen_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](fopen_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](fopen_c_docs.md)

### `data`

```

#include "urldata.h"
#include "rand.h"
```

[↑ Back to docs](fopen_c_docs.md)

### `define`

```

#if !defined(CURL_DISABLE_COOKIES) || !defined(CURL_DISABLE_ALTSVC) ||  \
  !defined(CURL_DISABLE_HSTS)
```

[↑ Back to docs](fopen_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_COOKIES) || !defined(CURL_DISABLE_ALTSVC) ||  \
  !defined(CURL_DISABLE_HSTS)
```

[↑ Back to docs](fopen_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](fopen_c_docs.md)

### `dir`

```
/*
  The dirslash() function breaks a null-terminated pathname string into
  directory and filename components then returns the directory component up
```

[↑ Back to docs](fopen_c_docs.md)

### `directory`

```
  The dirslash() function breaks a null-terminated pathname string into
  directory and filename components then returns the directory component up
  ...
```

[↑ Back to docs](fopen_c_docs.md)

### `dirslash`

```
/*
  The dirslash() function breaks a null-terminated pathname string into
  directory and filename components then returns the directory component up
```

[↑ Back to docs](fopen_c_docs.md)

### `disabled`

```

#endif /* ! disabled */

```

[↑ Back to docs](fopen_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](fopen_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](fopen_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](fopen_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](fopen_c_docs.md)

### `dynbuf`

```
  size_t n;
  struct dynbuf out;
  DEBUGASSERT(path);
```

[↑ Back to docs](fopen_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](fopen_c_docs.md)

### `elif`

```
#define IS_SEP(x) (((x) == '/') || ((x) == '\\'))
#elif defined(MSDOS) || defined(__EMX__) || defined(OS2)
#define PATHSEP "\\"
```

[↑ Back to docs](fopen_c_docs.md)

### `else`

```
#define IS_SEP(x) ((x) == '\\')
#else
#define PATHSEP "/"
```

[↑ Back to docs](fopen_c_docs.md)

### `end`

```
#include <fcntl.h>
#endif

```

[↑ Back to docs](fopen_c_docs.md)

### `endif`

```
#include <fcntl.h>
#endif

```

[↑ Back to docs](fopen_c_docs.md)

### `existing`

```
 * Curl_fopen() opens a file for writing with a temp name, to be renamed
 * to the final name when completed. If there is an existing file using this
...
```

[↑ Back to docs](fopen_c_docs.md)

### `expected`

```

  The input path to this function is expected to have a filename part.
*/
```

[↑ Back to docs](fopen_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](fopen_c_docs.md)


## F

### `FILE`

```
CURLcode Curl_fopen(struct Curl_easy *data, const char *filename,
                    FILE **fh, char **tempname)
{
```

[↑ Back to docs](fopen_c_docs.md)

### `FOPEN_WRITETEXT`

```

  *fh = fopen(filename, FOPEN_WRITETEXT);
  if(!*fh)
```

[↑ Back to docs](fopen_c_docs.md)

### `fail`

```
  if(!*fh)
    goto fail;
  if(fstat(fileno(*fh), &sb) == -1 || !S_ISREG(sb.st_mode)) {
```

[↑ Back to docs](fopen_c_docs.md)

### `fclose`

```
  }
  fclose(*fh);
  *fh = NULL;
```

[↑ Back to docs](fopen_c_docs.md)

### `fcntl`

```
#ifdef HAVE_FCNTL_H
#include <fcntl.h>
#endif
```

[↑ Back to docs](fopen_c_docs.md)

### `fdopen`

```

  *fh = fdopen(fd, FOPEN_WRITETEXT);
  if(!*fh)
```

[↑ Back to docs](fopen_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](fopen_c_docs.md)

### `filename`

```
  The dirslash() function breaks a null-terminated pathname string into
  directory and filename components then returns the directory component up
  ...
```

[↑ Back to docs](fopen_c_docs.md)

### `fileno`

```
    goto fail;
  if(fstat(fileno(*fh), &sb) == -1 || !S_ISREG(sb.st_mode)) {
    return CURLE_OK;
```

[↑ Back to docs](fopen_c_docs.md)

### `files`

```
#include "fopen.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](fopen_c_docs.md)

### `final`

```
  directory and filename components then returns the directory component up
  to, *AND INCLUDING*, a final '/'. If there is no directory in the path,
...
```

[↑ Back to docs](fopen_c_docs.md)

### `find`

```
  if(n) {
    /* find the rightmost path separator, if any */
    while(n && !IS_SEP(path[n-1]))
```

[↑ Back to docs](fopen_c_docs.md)

### `fopen`

```
#include "rand.h"
#include "fopen.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](fopen_c_docs.md)

### `for`

```
/*
 * Curl_fopen() opens a file for writing with a temp name, to be renamed
 * to the final name when completed. If there is an existing file using th...
```

[↑ Back to docs](fopen_c_docs.md)

### `free`

```
    tempstore = aprintf("%s%s.tmp", dir, randbuf);
    free(dir);
  }
```

[↑ Back to docs](fopen_c_docs.md)

### `from`

```
 * to the final name when completed. If there is an existing file using this
 * name at the time of the open, this function will clone the mode from t...
```

[↑ Back to docs](fopen_c_docs.md)

### `fstat`

```
    goto fail;
  if(fstat(fileno(*fh), &sb) == -1 || !S_ISREG(sb.st_mode)) {
    return CURLE_OK;
```

[↑ Back to docs](fopen_c_docs.md)

### `function`

```
/*
  The dirslash() function breaks a null-terminated pathname string into
  directory and filename components then returns the directory component up
```

[↑ Back to docs](fopen_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](fopen_c_docs.md)


## G

### `goto`

```
  if(!*fh)
    goto fail;
  if(fstat(fileno(*fh), &sb) == -1 || !S_ISREG(sb.st_mode)) {
```

[↑ Back to docs](fopen_c_docs.md)


## H

### `HAVE_FCNTL_H`

```

#ifdef HAVE_FCNTL_H
#include <fcntl.h>
```

[↑ Back to docs](fopen_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](fopen_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](fopen_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](fopen_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](fopen_c_docs.md)


## I

### `INCLUDING`

```
  directory and filename components then returns the directory component up
  to, *AND INCLUDING*, a final '/'. If there is no directory in the path,
...
```

[↑ Back to docs](fopen_c_docs.md)

### `IS_SEP`

```
#define PATHSEP "\\"
#define IS_SEP(x) (((x) == '/') || ((x) == '\\'))
#elif defined(MSDOS) || defined(__EMX__) || defined(OS2)
```

[↑ Back to docs](fopen_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](fopen_c_docs.md)

### `ifdef`

```

#ifdef HAVE_FCNTL_H
#include <fcntl.h>
```

[↑ Back to docs](fopen_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](fopen_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](fopen_c_docs.md)

### `input`

```

  The input path to this function is expected to have a filename part.
*/
```

[↑ Back to docs](fopen_c_docs.md)

### `instead`

```
  to, *AND INCLUDING*, a final '/'. If there is no directory in the path,
  this instead returns a "" string.

```

[↑ Back to docs](fopen_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](fopen_c_docs.md)

### `into`

```
/*
  The dirslash() function breaks a null-terminated pathname string into
  directory and filename components then returns the directory component up
```

[↑ Back to docs](fopen_c_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](fopen_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](fopen_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](fopen_c_docs.md)

### `last`

```
#include "fopen.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](fopen_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](fopen_c_docs.md)

### `long`

```
  if(dir) {
    /* The temp filename should not end up too long for the target file
       system */
```

[↑ Back to docs](fopen_c_docs.md)


## M

### `MSDOS`

```
#define IS_SEP(x) (((x) == '/') || ((x) == '\\'))
#elif defined(MSDOS) || defined(__EMX__) || defined(OS2)
#define PATHSEP "\\"
```

[↑ Back to docs](fopen_c_docs.md)

### `malloc`

```

  This function returns a pointer to malloc'ed memory.

```

[↑ Back to docs](fopen_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](fopen_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](fopen_c_docs.md)

### `memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](fopen_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](fopen_c_docs.md)

### `mode`

```
 * to the final name when completed. If there is an existing file using this
 * name at the time of the open, this function will clone the mode from t...
```

[↑ Back to docs](fopen_c_docs.md)

### `mode_t`

```
    (defined(__i386__) || defined(__arm__))
  fd = open(tempstore, O_WRONLY | O_CREAT | O_EXCL, (mode_t)(0600|sb.st_mode));
#else
```

[↑ Back to docs](fopen_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](fopen_c_docs.md)


## N

### `NULL`

```
  if(Curl_dyn_addn(&out, path, n))
    return NULL;
  /* if there was a directory, append a single trailing slash */
```

[↑ Back to docs](fopen_c_docs.md)

### `name`

```
/*
  The dirslash() function breaks a null-terminated pathname string into
  directory and filename components then returns the directory component up
```

[↑ Back to docs](fopen_c_docs.md)

### `needs`

```
 * name at the time of the open, this function will clone the mode from that
 * file. if 'tempname' is non-NULL, it needs a rename after the file is
 ...
```

[↑ Back to docs](fopen_c_docs.md)

### `non`

```
 * name at the time of the open, this function will clone the mode from that
 * file. if 'tempname' is non-NULL, it needs a rename after the file is
 ...
```

[↑ Back to docs](fopen_c_docs.md)

### `not`

```
  if(dir) {
    /* The temp filename should not end up too long for the target file
       system */
```

[↑ Back to docs](fopen_c_docs.md)

### `null`

```
/*
  The dirslash() function breaks a null-terminated pathname string into
  directory and filename components then returns the directory component up
```

[↑ Back to docs](fopen_c_docs.md)


## O

### `OS2`

```
#define IS_SEP(x) (((x) == '/') || ((x) == '\\'))
#elif defined(MSDOS) || defined(__EMX__) || defined(OS2)
#define PATHSEP "\\"
```

[↑ Back to docs](fopen_c_docs.md)

### `O_CREAT`

```
    (defined(__i386__) || defined(__arm__))
  fd = open(tempstore, O_WRONLY | O_CREAT | O_EXCL, (mode_t)(0600|sb.st_mode));
#else
```

[↑ Back to docs](fopen_c_docs.md)

### `O_EXCL`

```
    (defined(__i386__) || defined(__arm__))
  fd = open(tempstore, O_WRONLY | O_CREAT | O_EXCL, (mode_t)(0600|sb.st_mode));
#else
```

[↑ Back to docs](fopen_c_docs.md)

### `O_WRONLY`

```
    (defined(__i386__) || defined(__arm__))
  fd = open(tempstore, O_WRONLY | O_CREAT | O_EXCL, (mode_t)(0600|sb.st_mode));
#else
```

[↑ Back to docs](fopen_c_docs.md)

### `open`

```
#include "rand.h"
#include "fopen.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](fopen_c_docs.md)

### `opens`

```
/*
 * Curl_fopen() opens a file for writing with a temp name, to be renamed
 * to the final name when completed. If there is an existing file using th...
```

[↑ Back to docs](fopen_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](fopen_c_docs.md)

### `order`

```
#include "fopen.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](fopen_c_docs.md)

### `out`

```
  size_t n;
  struct dynbuf out;
  DEBUGASSERT(path);
```

[↑ Back to docs](fopen_c_docs.md)

### `over`

```
      --n;
    /* skip over all the path separators, if any */
    while(n && IS_SEP(path[n-1]))
```

[↑ Back to docs](fopen_c_docs.md)


## P

### `PATHSEP`

```
#ifdef _WIN32
#define PATHSEP "\\"
#define IS_SEP(x) (((x) == '/') || ((x) == '\\'))
```

[↑ Back to docs](fopen_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](fopen_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](fopen_c_docs.md)

### `path`

```
/*
  The dirslash() function breaks a null-terminated pathname string into
  directory and filename components then returns the directory component up
```

[↑ Back to docs](fopen_c_docs.md)

### `pathname`

```
/*
  The dirslash() function breaks a null-terminated pathname string into
  directory and filename components then returns the directory component up
```

[↑ Back to docs](fopen_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](fopen_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](fopen_c_docs.md)

### `pointer`

```

  This function returns a pointer to malloc'ed memory.

```

[↑ Back to docs](fopen_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](fopen_c_docs.md)


## R

### `rand`

```
#include "urldata.h"
#include "rand.h"
#include "fopen.h"
```

[↑ Back to docs](fopen_c_docs.md)

### `randbuf`

```
  CURLcode result = CURLE_WRITE_ERROR;
  unsigned char randbuf[41];
  char *tempstore = NULL;
```

[↑ Back to docs](fopen_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](fopen_c_docs.md)

### `rename`

```
/*
 * Curl_fopen() opens a file for writing with a temp name, to be renamed
 * to the final name when completed. If there is an existing file using th...
```

[↑ Back to docs](fopen_c_docs.md)

### `renamed`

```
/*
 * Curl_fopen() opens a file for writing with a temp name, to be renamed
 * to the final name when completed. If there is an existing file using th...
```

[↑ Back to docs](fopen_c_docs.md)

### `result`

```
{
  CURLcode result = CURLE_WRITE_ERROR;
  unsigned char randbuf[41];
```

[↑ Back to docs](fopen_c_docs.md)

### `return`

```
  The dirslash() function breaks a null-terminated pathname string into
  directory and filename components then returns the directory component up
  ...
```

[↑ Back to docs](fopen_c_docs.md)

### `returns`

```
  The dirslash() function breaks a null-terminated pathname string into
  directory and filename components then returns the directory component up
  ...
```

[↑ Back to docs](fopen_c_docs.md)

### `rightmost`

```
  if(n) {
    /* find the rightmost path separator, if any */
    while(n && !IS_SEP(path[n-1]))
```

[↑ Back to docs](fopen_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](fopen_c_docs.md)

### `S_ISREG`

```
    goto fail;
  if(fstat(fileno(*fh), &sb) == -1 || !S_ISREG(sb.st_mode)) {
    return CURLE_OK;
```

[↑ Back to docs](fopen_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](fopen_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](fopen_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](fopen_c_docs.md)

### `separator`

```
  if(n) {
    /* find the rightmost path separator, if any */
    while(n && !IS_SEP(path[n-1]))
```

[↑ Back to docs](fopen_c_docs.md)

### `separators`

```
      --n;
    /* skip over all the path separators, if any */
    while(n && IS_SEP(path[n-1]))
```

[↑ Back to docs](fopen_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](fopen_c_docs.md)

### `single`

```
    return NULL;
  /* if there was a directory, append a single trailing slash */
  if(n && Curl_dyn_addn(&out, PATHSEP, 1))
```

[↑ Back to docs](fopen_c_docs.md)

### `size_t`

```
{
  size_t n;
  struct dynbuf out;
```

[↑ Back to docs](fopen_c_docs.md)

### `sizeof`

```

  result = Curl_rand_alnum(data, randbuf, sizeof(randbuf));
  if(result)
```

[↑ Back to docs](fopen_c_docs.md)

### `skip`

```
      --n;
    /* skip over all the path separators, if any */
    while(n && IS_SEP(path[n-1]))
```

[↑ Back to docs](fopen_c_docs.md)

### `slash`

```
/*
  The dirslash() function breaks a null-terminated pathname string into
  directory and filename components then returns the directory component up
```

[↑ Back to docs](fopen_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](fopen_c_docs.md)

### `st_mode`

```
    goto fail;
  if(fstat(fileno(*fh), &sb) == -1 || !S_ISREG(sb.st_mode)) {
    return CURLE_OK;
```

[↑ Back to docs](fopen_c_docs.md)

### `static`

```

static char *dirslash(const char *path)
{
```

[↑ Back to docs](fopen_c_docs.md)

### `string`

```
/*
  The dirslash() function breaks a null-terminated pathname string into
  directory and filename components then returns the directory component up
```

[↑ Back to docs](fopen_c_docs.md)

### `strlen`

```
  Curl_dyn_init(&out, CURL_MAX_INPUT_LENGTH);
  n = strlen(path);
  if(n) {
```

[↑ Back to docs](fopen_c_docs.md)

### `struct`

```
  size_t n;
  struct dynbuf out;
  DEBUGASSERT(path);
```

[↑ Back to docs](fopen_c_docs.md)

### `struct_stat`

```
  char *tempstore = NULL;
  struct_stat sb;
  int fd = -1;
```

[↑ Back to docs](fopen_c_docs.md)

### `system`

```
    /* The temp filename should not end up too long for the target file
       system */
    tempstore = aprintf("%s%s.tmp", dir, randbuf);
```

[↑ Back to docs](fopen_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](fopen_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](fopen_c_docs.md)

### `target`

```
  if(dir) {
    /* The temp filename should not end up too long for the target file
       system */
```

[↑ Back to docs](fopen_c_docs.md)

### `temp`

```
/*
 * Curl_fopen() opens a file for writing with a temp name, to be renamed
 * to the final name when completed. If there is an existing file using th...
```

[↑ Back to docs](fopen_c_docs.md)

### `tempname`

```
 * name at the time of the open, this function will clone the mode from that
 * file. if 'tempname' is non-NULL, it needs a rename after the file is
 ...
```

[↑ Back to docs](fopen_c_docs.md)

### `tempstore`

```
  unsigned char randbuf[41];
  char *tempstore = NULL;
  struct_stat sb;
```

[↑ Back to docs](fopen_c_docs.md)

### `terminated`

```
/*
  The dirslash() function breaks a null-terminated pathname string into
  directory and filename components then returns the directory component up
```

[↑ Back to docs](fopen_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](fopen_c_docs.md)

### `that`

```
 * to the final name when completed. If there is an existing file using this
 * name at the time of the open, this function will clone the mode from t...
```

[↑ Back to docs](fopen_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](fopen_c_docs.md)

### `then`

```
  The dirslash() function breaks a null-terminated pathname string into
  directory and filename components then returns the directory component up
  ...
```

[↑ Back to docs](fopen_c_docs.md)

### `there`

```
  directory and filename components then returns the directory component up
  to, *AND INCLUDING*, a final '/'. If there is no directory in the path,
...
```

[↑ Back to docs](fopen_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](fopen_c_docs.md)

### `time`

```
 * to the final name when completed. If there is an existing file using this
 * name at the time of the open, this function will clone the mode from t...
```

[↑ Back to docs](fopen_c_docs.md)

### `tmp`

```
       system */
    tempstore = aprintf("%s%s.tmp", dir, randbuf);
    free(dir);
```

[↑ Back to docs](fopen_c_docs.md)

### `too`

```
  if(dir) {
    /* The temp filename should not end up too long for the target file
       system */
```

[↑ Back to docs](fopen_c_docs.md)

### `trailing`

```
    return NULL;
  /* if there was a directory, append a single trailing slash */
  if(n && Curl_dyn_addn(&out, PATHSEP, 1))
```

[↑ Back to docs](fopen_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](fopen_c_docs.md)

### `unlink`

```
    close(fd);
    unlink(tempstore);
  }
```

[↑ Back to docs](fopen_c_docs.md)

### `unsigned`

```
  CURLcode result = CURLE_WRITE_ERROR;
  unsigned char randbuf[41];
  char *tempstore = NULL;
```

[↑ Back to docs](fopen_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include "rand.h"
```

[↑ Back to docs](fopen_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](fopen_c_docs.md)

### `using`

```
 * Curl_fopen() opens a file for writing with a temp name, to be renamed
 * to the final name when completed. If there is an existing file using this
...
```

[↑ Back to docs](fopen_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](fopen_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](fopen_c_docs.md)

### `was`

```
    return NULL;
  /* if there was a directory, append a single trailing slash */
  if(n && Curl_dyn_addn(&out, PATHSEP, 1))
```

[↑ Back to docs](fopen_c_docs.md)

### `when`

```
 * Curl_fopen() opens a file for writing with a temp name, to be renamed
 * to the final name when completed. If there is an existing file using this
...
```

[↑ Back to docs](fopen_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](fopen_c_docs.md)

### `while`

```
    /* find the rightmost path separator, if any */
    while(n && !IS_SEP(path[n-1]))
      --n;
```

[↑ Back to docs](fopen_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](fopen_c_docs.md)

### `will`

```
 * to the final name when completed. If there is an existing file using this
 * name at the time of the open, this function will clone the mode from t...
```

[↑ Back to docs](fopen_c_docs.md)

### `with`

```
/*
 * Curl_fopen() opens a file for writing with a temp name, to be renamed
 * to the final name when completed. If there is an existing file using th...
```

[↑ Back to docs](fopen_c_docs.md)

### `writing`

```
/*
 * Curl_fopen() opens a file for writing with a temp name, to be renamed
 * to the final name when completed. If there is an existing file using th...
```

[↑ Back to docs](fopen_c_docs.md)

### `written`

```
 * file. if 'tempname' is non-NULL, it needs a rename after the file is
 * written.
 */
```

[↑ Back to docs](fopen_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](fopen_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](fopen_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
