# Keywords Index: tool_dirhie.c

**Source:** `third_party/curl/src/tool_dirhie.c`
**Total Keywords:** 237

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `Allow`

```

  /* Allow strtok() here since this is not used threaded */
  /* !checksrc! disable BANNEDFUNC 2 */
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `access`

```
      }
      /* Create directory. Ignore access denied error to allow traversal. */
      if(!skip && (-1 == mkdir(dirbuildup, (mode_t)0000750)) &&
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `account`

```
             eg if outfile is X:\foo\bar\filename then do not mkdir X:
             This logic takes into account unsupported drives !:, 1:, etc. */
 ...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `all`

```
 *  curl "http://example.org/dir[1-5]/file[1-5].txt" -o "dir#1/file#2.txt"
 *  should create all the dir* automagically
 */
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `allow`

```
      }
      /* Create directory. Ignore access denied error to allow traversal. */
      if(!skip && (-1 == mkdir(dirbuildup, (mode_t)0000750)) &&
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `automagically`

```
 *  curl "http://example.org/dir[1-5]/file[1-5].txt" -o "dir#1/file#2.txt"
 *  should create all the dir* automagically
 */
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_dirhie_c_docs.md)


## B

### `BANNEDFUNC`

```
  /* Allow strtok() here since this is not used threaded */
  /* !checksrc! disable BANNEDFUNC 2 */
  tempdir = strtok(outdup, PATH_DELIMITERS);
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `bar`

```
             erroneously.
             eg if outfile is X:\foo\bar\filename then do not mkdir X:
             This logic takes into account unsupporte...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `because`

```
  case EDQUOT:
    errorf(global, "Cannot create directory %s because you "
           "exceeded your quota", name);
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `bool`

```
  while(tempdir) {
    bool skip = false;
    tempdir2 = strtok(NULL, PATH_DELIMITERS);
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `break`

```
    errorf(global, "You do not have permission to create %s", name);
    break;
#endif
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_dirhie_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `CURLE_OK`

```
  char *dirbuildup;
  CURLcode result = CURLE_OK;
  size_t outlen;
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!outdup)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `CURLE_WRITE_ERROR`

```
        show_dir_errno(global, dirbuildup);
        result = CURLE_WRITE_ERROR;
        break; /* get out of loop */
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `CURLcode`

```

CURLcode create_dir_hierarchy(const char *outfile, struct GlobalConfig *global)
{
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `Cannot`

```
  case EDQUOT:
    errorf(global, "Cannot create directory %s because you "
           "exceeded your quota", name);
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `Create`

```
/*
 * Create the needed directory hierarchy recursively in order to save
 *  multi-GETs in file output, ie:
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `Curl_safefree`

```
  if(!dirbuildup) {
    Curl_safefree(outdup);
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `case`

```
#ifdef EACCES
  case EACCES:
    errorf(global, "You do not have permission to create %s", name);
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `char`

```

static void show_dir_errno(struct GlobalConfig *global, const char *name)
{
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `checksrc`

```
  /* Allow strtok() here since this is not used threaded */
  /* !checksrc! disable BANNEDFUNC 2 */
  tempdir = strtok(outdup, PATH_DELIMITERS);
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `const`

```

static void show_dir_errno(struct GlobalConfig *global, const char *name)
{
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `contain`

```
    errorf(global, "No space left on the file system that will "
           "contain the directory %s", name);
    break;
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `corner`

```
             It may seem as though that would harmlessly fail but it could be
             a corner case if X: did not exist, since we would be creati...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `could`

```
          /* Skip creating a drive's current directory.
             It may seem as though that would harmlessly fail but it could be
             a c...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `create`

```
  case EACCES:
    errorf(global, "You do not have permission to create %s", name);
    break;
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `create_dir_hierarchy`

```

CURLcode create_dir_hierarchy(const char *outfile, struct GlobalConfig *global)
{
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `creating`

```
  default:
    errorf(global, "Error creating directory %s", name);
    break;
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `curlx`

```
/* use our own printf() functions */
#include "curlx.h"

```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `current`

```
#if defined(_WIN32) || defined(MSDOS)
          /* Skip creating a drive's current directory.
             It may seem as though that would harmlessly...
```

[↑ Back to docs](tool_dirhie_c_docs.md)


## D

### `DIR_CHAR`

```
#else
#define PATH_DELIMITERS DIR_CHAR
#endif
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `default`

```
#endif
  default:
    errorf(global, "Error creating directory %s", name);
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `define`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `defined`

```

#if defined(_WIN32) || (defined(MSDOS) && !defined(__DJGPP__))
#  define mkdir(x,y) (mkdir)((x))
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `denied`

```
      }
      /* Create directory. Ignore access denied error to allow traversal. */
      if(!skip && (-1 == mkdir(dirbuildup, (mode_t)0000750)) &&
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `did`

```
             It may seem as though that would harmlessly fail but it could be
             a corner case if X: did not exist, since we would be creati...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `dir`

```
#ifdef _WIN32
#  include <direct.h>
#endif
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `dirbuildup`

```
  char *outdup;
  char *dirbuildup;
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `direct`

```
#ifdef _WIN32
#  include <direct.h>
#endif
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `directory`

```
  case ENAMETOOLONG:
    errorf(global, "The directory name %s is too long", name);
    break;
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `disable`

```
  /* Allow strtok() here since this is not used threaded */
  /* !checksrc! disable BANNEDFUNC 2 */
  tempdir = strtok(outdup, PATH_DELIMITERS);
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `dlen`

```
    if(tempdir2) {
      size_t dlen = strlen(dirbuildup);
      if(dlen)
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `does`

```
#endif
          /* the output string does not start with a separator */
          strcpy(dirbuildup, tempdir);
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `drive`

```
#if defined(_WIN32) || defined(MSDOS)
          /* Skip creating a drive's current directory.
             It may seem as though that would harmlessly...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `drives`

```
             eg if outfile is X:\foo\bar\filename then do not mkdir X:
             This logic takes into account unsupported drives !:, 1:, etc. */
 ...
```

[↑ Back to docs](tool_dirhie_c_docs.md)


## E

### `EACCES`

```
  switch(errno) {
#ifdef EACCES
  case EACCES:
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `EDQUOT`

```
#endif
#ifdef EDQUOT
  case EDQUOT:
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `EEXIST`

```
      if(!skip && (-1 == mkdir(dirbuildup, (mode_t)0000750)) &&
         (errno != EACCES) && (errno != EEXIST)) {
        show_dir_errno(global, dirb...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `ENAMETOOLONG`

```
#endif
#ifdef ENAMETOOLONG
  case ENAMETOOLONG:
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `ENOSPC`

```
#endif
#ifdef ENOSPC
  case ENOSPC:
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `EROFS`

```
#endif
#ifdef EROFS
  case EROFS:
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `Error`

```
  default:
    errorf(global, "Error creating directory %s", name);
    break;
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `else`

```
#define PATH_DELIMITERS "\\/"
#else
#define PATH_DELIMITERS DIR_CHAR
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `endif`

```
#  include <direct.h>
#endif

```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `ending`

```
    /* since strtok returns a token for the last word even
       if not ending with DIR_CHAR, we need to prune it */
    if(tempdir2) {
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `errno`

```

static void show_dir_errno(struct GlobalConfig *global, const char *name)
{
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `erroneously`

```
             a corner case if X: did not exist, since we would be creating it
             erroneously.
             eg if outfile is X:\foo\bar\filen...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `error`

```
  case EACCES:
    errorf(global, "You do not have permission to create %s", name);
    break;
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `errorf`

```
  case EACCES:
    errorf(global, "You do not have permission to create %s", name);
    break;
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `etc`

```
             eg if outfile is X:\foo\bar\filename then do not mkdir X:
             This logic takes into account unsupported drives !:, 1:, etc. */
 ...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `even`

```
    tempdir2 = strtok(NULL, PATH_DELIMITERS);
    /* since strtok returns a token for the last word even
       if not ending with DIR_CHAR, we need t...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `example`

```
 *  multi-GETs in file output, ie:
 *  curl "http://example.org/dir[1-5]/file[1-5].txt" -o "dir#1/file#2.txt"
 *  should create all the dir* automagic...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `exceeded`

```
    errorf(global, "Cannot create directory %s because you "
           "exceeded your quota", name);
    break;
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `exist`

```
             It may seem as though that would harmlessly fail but it could be
             a corner case if X: did not exist, since we would be creati...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_dirhie_c_docs.md)


## F

### `F_OK`

```
#  define mkdir(x,y) (mkdir)((x))
#  ifndef F_OK
#    define F_OK 0
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `fail`

```
          /* Skip creating a drive's current directory.
             It may seem as though that would harmlessly fail but it could be
             a c...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `false`

```
  while(tempdir) {
    bool skip = false;
    tempdir2 = strtok(NULL, PATH_DELIMITERS);
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `filename`

```
             erroneously.
             eg if outfile is X:\foo\bar\filename then do not mkdir X:
             This logic takes into account unsupporte...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `foo`

```
             erroneously.
             eg if outfile is X:\foo\bar\filename then do not mkdir X:
             This logic takes into account unsupporte...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `for`

```
    tempdir2 = strtok(NULL, PATH_DELIMITERS);
    /* since strtok returns a token for the last word even
       if not ending with DIR_CHAR, we need t...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `functions`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_dirhie_c_docs.md)


## G

### `GETs`

```
 * Create the needed directory hierarchy recursively in order to save
 *  multi-GETs in file output, ie:
 *  curl "http://example.org/dir[1-5]/file[1-...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `GlobalConfig`

```

static void show_dir_errno(struct GlobalConfig *global, const char *name)
{
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `get`

```
        result = CURLE_WRITE_ERROR;
        break; /* get out of loop */
      }
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `global`

```

static void show_dir_errno(struct GlobalConfig *global, const char *name)
{
```

[↑ Back to docs](tool_dirhie_c_docs.md)


## H

### `harmlessly`

```
          /* Skip creating a drive's current directory.
             It may seem as though that would harmlessly fail but it could be
             a c...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `here`

```

  /* Allow strtok() here since this is not used threaded */
  /* !checksrc! disable BANNEDFUNC 2 */
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `hierarchy`

```
/*
 * Create the needed directory hierarchy recursively in order to save
 *  multi-GETs in file output, ie:
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_dirhie_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `Ignore`

```
      }
      /* Create directory. Ignore access denied error to allow traversal. */
      if(!skip && (-1 == mkdir(dirbuildup, (mode_t)0000750)) &&
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `ifdef`

```

#ifdef _WIN32
#  include <direct.h>
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `ifndef`

```
#  define mkdir(x,y) (mkdir)((x))
#  ifndef F_OK
#    define F_OK 0
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `into`

```
             eg if outfile is X:\foo\bar\filename then do not mkdir X:
             This logic takes into account unsupported drives !:, 1:, etc. */
 ...
```

[↑ Back to docs](tool_dirhie_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_dirhie_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `last`

```
    tempdir2 = strtok(NULL, PATH_DELIMITERS);
    /* since strtok returns a token for the last word even
       if not ending with DIR_CHAR, we need t...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `left`

```
  case ENOSPC:
    errorf(global, "No space left on the file system that will "
           "contain the directory %s", name);
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `logic`

```
             eg if outfile is X:\foo\bar\filename then do not mkdir X:
             This logic takes into account unsupported drives !:, 1:, etc. */
 ...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `long`

```
  case ENAMETOOLONG:
    errorf(global, "The directory name %s is too long", name);
    break;
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `loop`

```
        result = CURLE_WRITE_ERROR;
        break; /* get out of loop */
      }
```

[↑ Back to docs](tool_dirhie_c_docs.md)


## M

### `MSDOS`

```

#if defined(_WIN32) || (defined(MSDOS) && !defined(__DJGPP__))
#  define mkdir(x,y) (mkdir)((x))
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `malloc`

```

  dirbuildup = malloc(outlen + 1);
  if(!dirbuildup) {
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `mkdir`

```
#if defined(_WIN32) || (defined(MSDOS) && !defined(__DJGPP__))
#  define mkdir(x,y) (mkdir)((x))
#  ifndef F_OK
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `mode_t`

```
      /* Create directory. Ignore access denied error to allow traversal. */
      if(!skip && (-1 == mkdir(dirbuildup, (mode_t)0000750)) &&
         ...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `msnprintf`

```
      if(dlen)
        msnprintf(&dirbuildup[dlen], outlen - dlen, "%s%s", DIR_CHAR, tempdir);
      else {
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `multi`

```
 * Create the needed directory hierarchy recursively in order to save
 *  multi-GETs in file output, ie:
 *  curl "http://example.org/dir[1-5]/file[1-...
```

[↑ Back to docs](tool_dirhie_c_docs.md)


## N

### `NULL`

```
    bool skip = false;
    tempdir2 = strtok(NULL, PATH_DELIMITERS);
    /* since strtok returns a token for the last word even
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `name`

```

static void show_dir_errno(struct GlobalConfig *global, const char *name)
{
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `need`

```
/*
 * Create the needed directory hierarchy recursively in order to save
 *  multi-GETs in file output, ie:
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `needed`

```
/*
 * Create the needed directory hierarchy recursively in order to save
 *  multi-GETs in file output, ie:
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `not`

```
  case EACCES:
    errorf(global, "You do not have permission to create %s", name);
    break;
```

[↑ Back to docs](tool_dirhie_c_docs.md)


## O

### `only`

```
  case EROFS:
    errorf(global, "%s resides on a read-only file system", name);
    break;
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `order`

```
/*
 * Create the needed directory hierarchy recursively in order to save
 *  multi-GETs in file output, ie:
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `org`

```
 *  multi-GETs in file output, ie:
 *  curl "http://example.org/dir[1-5]/file[1-5].txt" -o "dir#1/file#2.txt"
 *  should create all the dir* automagic...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `our`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `out`

```
 * Create the needed directory hierarchy recursively in order to save
 *  multi-GETs in file output, ie:
 *  curl "http://example.org/dir[1-5]/file[1-...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `outdup`

```
  char *tempdir2;
  char *outdup;
  char *dirbuildup;
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `outfile`

```

CURLcode create_dir_hierarchy(const char *outfile, struct GlobalConfig *global)
{
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `outlen`

```
  CURLcode result = CURLE_OK;
  size_t outlen;

```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `output`

```
 * Create the needed directory hierarchy recursively in order to save
 *  multi-GETs in file output, ie:
 *  curl "http://example.org/dir[1-5]/file[1-...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `own`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_dirhie_c_docs.md)


## P

### `PATH_DELIMITERS`

```
/* systems that may use either or when specifying a path */
#define PATH_DELIMITERS "\\/"
#else
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `path`

```
#if defined(_WIN32) || defined(__DJGPP__)
/* systems that may use either or when specifying a path */
#define PATH_DELIMITERS "\\/"
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `permission`

```
  case EACCES:
    errorf(global, "You do not have permission to create %s", name);
    break;
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `printf`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `prune`

```
    /* since strtok returns a token for the last word even
       if not ending with DIR_CHAR, we need to prune it */
    if(tempdir2) {
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_dirhie_c_docs.md)


## Q

### `quota`

```
    errorf(global, "Cannot create directory %s because you "
           "exceeded your quota", name);
    break;
```

[↑ Back to docs](tool_dirhie_c_docs.md)


## R

### `read`

```
  case EROFS:
    errorf(global, "%s resides on a read-only file system", name);
    break;
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `recursively`

```
/*
 * Create the needed directory hierarchy recursively in order to save
 *  multi-GETs in file output, ie:
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `resides`

```
  case EROFS:
    errorf(global, "%s resides on a read-only file system", name);
    break;
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `result`

```
  char *dirbuildup;
  CURLcode result = CURLE_OK;
  size_t outlen;
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `return`

```
  if(!outdup)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `returns`

```
    tempdir2 = strtok(NULL, PATH_DELIMITERS);
    /* since strtok returns a token for the last word even
       if not ending with DIR_CHAR, we need t...
```

[↑ Back to docs](tool_dirhie_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `Skip`

```
#if defined(_WIN32) || defined(MSDOS)
          /* Skip creating a drive's current directory.
             It may seem as though that would harmlessly...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `save`

```
/*
 * Create the needed directory hierarchy recursively in order to save
 *  multi-GETs in file output, ie:
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `seem`

```
          /* Skip creating a drive's current directory.
             It may seem as though that would harmlessly fail but it could be
             a c...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `separator`

```
#endif
          /* the output string does not start with a separator */
          strcpy(dirbuildup, tempdir);
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `show_dir_errno`

```

static void show_dir_errno(struct GlobalConfig *global, const char *name)
{
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `since`

```

  /* Allow strtok() here since this is not used threaded */
  /* !checksrc! disable BANNEDFUNC 2 */
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `size_t`

```
  CURLcode result = CURLE_OK;
  size_t outlen;

```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `skip`

```
  while(tempdir) {
    bool skip = false;
    tempdir2 = strtok(NULL, PATH_DELIMITERS);
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `space`

```
  case ENOSPC:
    errorf(global, "No space left on the file system that will "
           "contain the directory %s", name);
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `specifying`

```
#if defined(_WIN32) || defined(__DJGPP__)
/* systems that may use either or when specifying a path */
#define PATH_DELIMITERS "\\/"
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `start`

```
#endif
          /* the output string does not start with a separator */
          strcpy(dirbuildup, tempdir);
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `stat`

```

#include <sys/stat.h>

```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `static`

```

static void show_dir_errno(struct GlobalConfig *global, const char *name)
{
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `strchr`

```
             This logic takes into account unsupported drives !:, 1:, etc. */
          char *p = strchr(tempdir, ':');
          if(p && !p[1])
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `strcpy`

```
          /* the output string does not start with a separator */
          strcpy(dirbuildup, tempdir);
        }
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `strdup`

```
  outlen = strlen(outfile);
  outdup = strdup(outfile);
  if(!outdup)
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `string`

```
#endif
          /* the output string does not start with a separator */
          strcpy(dirbuildup, tempdir);
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `strlen`

```

  outlen = strlen(outfile);
  outdup = strdup(outfile);
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `strtok`

```

  /* Allow strtok() here since this is not used threaded */
  /* !checksrc! disable BANNEDFUNC 2 */
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `struct`

```

static void show_dir_errno(struct GlobalConfig *global, const char *name)
{
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `switch`

```
{
  switch(errno) {
#ifdef EACCES
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `sys`

```

#include <sys/stat.h>

```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `system`

```
  case EROFS:
    errorf(global, "%s resides on a read-only file system", name);
    break;
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `systems`

```
#if defined(_WIN32) || defined(__DJGPP__)
/* systems that may use either or when specifying a path */
#define PATH_DELIMITERS "\\/"
```

[↑ Back to docs](tool_dirhie_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `takes`

```
             eg if outfile is X:\foo\bar\filename then do not mkdir X:
             This logic takes into account unsupported drives !:, 1:, etc. */
 ...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `tempdir`

```
{
  char *tempdir;
  char *tempdir2;
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `tempdir2`

```
  char *tempdir;
  char *tempdir2;
  char *outdup;
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `that`

```
  case ENOSPC:
    errorf(global, "No space left on the file system that will "
           "contain the directory %s", name);
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `then`

```
             erroneously.
             eg if outfile is X:\foo\bar\filename then do not mkdir X:
             This logic takes into account unsupporte...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `though`

```
          /* Skip creating a drive's current directory.
             It may seem as though that would harmlessly fail but it could be
             a c...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `threaded`

```

  /* Allow strtok() here since this is not used threaded */
  /* !checksrc! disable BANNEDFUNC 2 */
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `token`

```
    tempdir2 = strtok(NULL, PATH_DELIMITERS);
    /* since strtok returns a token for the last word even
       if not ending with DIR_CHAR, we need t...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `too`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `tool_dirhie`

```

#include "tool_dirhie.h"
#include "tool_msgs.h"
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `tool_msgs`

```
#include "tool_dirhie.h"
#include "tool_msgs.h"

```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `traversal`

```
      }
      /* Create directory. Ignore access denied error to allow traversal. */
      if(!skip && (-1 == mkdir(dirbuildup, (mode_t)0000750)) &&
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `true`

```
          if(p && !p[1])
            skip = true;
#endif
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `txt`

```
 *  multi-GETs in file output, ie:
 *  curl "http://example.org/dir[1-5]/file[1-5].txt" -o "dir#1/file#2.txt"
 *  should create all the dir* automagic...
```

[↑ Back to docs](tool_dirhie_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `unsupported`

```
             eg if outfile is X:\foo\bar\filename then do not mkdir X:
             This logic takes into account unsupported drives !:, 1:, etc. */
 ...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `used`

```

  /* Allow strtok() here since this is not used threaded */
  /* !checksrc! disable BANNEDFUNC 2 */
```

[↑ Back to docs](tool_dirhie_c_docs.md)


## V

### `void`

```

static void show_dir_errno(struct GlobalConfig *global, const char *name)
{
```

[↑ Back to docs](tool_dirhie_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `when`

```
#if defined(_WIN32) || defined(__DJGPP__)
/* systems that may use either or when specifying a path */
#define PATH_DELIMITERS "\\/"
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `while`

```

  while(tempdir) {
    bool skip = false;
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `will`

```
  case ENOSPC:
    errorf(global, "No space left on the file system that will "
           "contain the directory %s", name);
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `with`

```
    /* since strtok returns a token for the last word even
       if not ending with DIR_CHAR, we need to prune it */
    if(tempdir2) {
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `word`

```
    tempdir2 = strtok(NULL, PATH_DELIMITERS);
    /* since strtok returns a token for the last word even
       if not ending with DIR_CHAR, we need t...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `would`

```
          /* Skip creating a drive's current directory.
             It may seem as though that would harmlessly fail but it could be
             a c...
```

[↑ Back to docs](tool_dirhie_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_dirhie_c_docs.md)

### `your`

```
    errorf(global, "Cannot create directory %s because you "
           "exceeded your quota", name);
    break;
```

[↑ Back to docs](tool_dirhie_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
