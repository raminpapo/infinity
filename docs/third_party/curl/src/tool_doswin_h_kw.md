# Keywords Index: tool_doswin.h

**Source:** `third_party/curl/src/tool_doswin.h`
**Total Keywords:** 126

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `Allow`

```

#define SANITIZE_ALLOW_COLONS    (1<<0)  /* Allow colons */
#define SANITIZE_ALLOW_PATH      (1<<1)  /* Allow path separators and colons */
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `arg`

```

char **__crt0_glob_function(char *arg);

```

[↑ Back to docs](tool_doswin_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_doswin_h_docs.md)


## B

### `backend`

```
CURLcode FindWin32CACert(struct OperationConfig *config,
                         curl_sslbackend backend,
                         const TCHAR *bundl...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `bad`

```
  SANITIZE_ERR_INVALID_PATH,     /* 1 - the path is invalid */
  SANITIZE_ERR_BAD_ARGUMENT,     /* 2 - bad function parameter */
  SANITIZE_ERR_OUT_OF...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `bundle_file`

```
                         curl_sslbackend backend,
                         const TCHAR *bundle_file);
struct curl_slist *GetLoadedModulePaths(void);
```

[↑ Back to docs](tool_doswin_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `CURLcode`

```

CURLcode FindWin32CACert(struct OperationConfig *config,
                         curl_sslbackend backend,
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `char`

```

SANITIZEcode sanitize_file_name(char **const sanitized, const char *file_name,
                                int flags);
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `colons`

```

#define SANITIZE_ALLOW_COLONS    (1<<0)  /* Allow colons */
#define SANITIZE_ALLOW_PATH      (1<<1)  /* Allow path separators and colons */
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `config`

```

CURLcode FindWin32CACert(struct OperationConfig *config,
                         curl_sslbackend backend,
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `const`

```

SANITIZEcode sanitize_file_name(char **const sanitized, const char *file_name,
                                int flags);
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `curl_slist`

```
                         const TCHAR *bundle_file);
struct curl_slist *GetLoadedModulePaths(void);
CURLcode win32_init(void);
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `curl_sslbackend`

```
CURLcode FindWin32CACert(struct OperationConfig *config,
                         curl_sslbackend backend,
                         const TCHAR *bundl...
```

[↑ Back to docs](tool_doswin_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_TOOL_DOSWIN_H
#define HEADER_CURL_TOOL_DOSWIN_H
/***************************************************************************
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `defined`

```

#if defined(_WIN32) || defined(MSDOS)

```

[↑ Back to docs](tool_doswin_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `device`

```
#define SANITIZE_ALLOW_PATH      (1<<1)  /* Allow path separators and colons */
#define SANITIZE_ALLOW_RESERVED  (1<<2)  /* Allow reserved device name...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_doswin_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `endif`

```
                                                int flags);
#endif /* UNITTESTS */

```

[↑ Back to docs](tool_doswin_h_docs.md)

### `enum`

```

typedef enum {
  SANITIZE_ERR_OK = 0,           /* 0 - OK */
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_doswin_h_docs.md)


## F

### `FindWin32CACert`

```

CURLcode FindWin32CACert(struct OperationConfig *config,
                         curl_sslbackend backend,
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `file_name`

```

SANITIZEcode sanitize_file_name(char **const sanitized, const char *file_name,
                                int flags);
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `filename`

```
#define SANITIZE_ALLOW_RESERVED  (1<<2)  /* Allow reserved device names */
#define SANITIZE_ALLOW_TRUNCATE  (1<<3)  /* Allow truncating a long filenam...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `flags`

```
SANITIZEcode sanitize_file_name(char **const sanitized, const char *file_name,
                                int flags);
#ifdef UNITTESTS
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `function`

```
  SANITIZE_ERR_INVALID_PATH,     /* 1 - the path is invalid */
  SANITIZE_ERR_BAD_ARGUMENT,     /* 2 - bad function parameter */
  SANITIZE_ERR_OUT_OF...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_doswin_h_docs.md)


## G

### `GetLoadedModulePaths`

```
                         const TCHAR *bundle_file);
struct curl_slist *GetLoadedModulePaths(void);
CURLcode win32_init(void);
```

[↑ Back to docs](tool_doswin_h_docs.md)


## H

### `HEADER_CURL_TOOL_DOSWIN_H`

```
#ifndef HEADER_CURL_TOOL_DOSWIN_H
#define HEADER_CURL_TOOL_DOSWIN_H
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_doswin_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `ifdef`

```
                                int flags);
#ifdef UNITTESTS
SANITIZEcode truncate_dryrun(const char *path, const size_t truncate_pos);
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_TOOL_DOSWIN_H
#define HEADER_CURL_TOOL_DOSWIN_H
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_doswin_h_docs.md)

### `int`

```
SANITIZEcode sanitize_file_name(char **const sanitized, const char *file_name,
                                int flags);
#ifdef UNITTESTS
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `invalid`

```
  SANITIZE_ERR_OK = 0,           /* 0 - OK */
  SANITIZE_ERR_INVALID_PATH,     /* 1 - the path is invalid */
  SANITIZE_ERR_BAD_ARGUMENT,     /* 2 - b...
```

[↑ Back to docs](tool_doswin_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_doswin_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `long`

```
#define SANITIZE_ALLOW_RESERVED  (1<<2)  /* Allow reserved device names */
#define SANITIZE_ALLOW_TRUNCATE  (1<<3)  /* Allow truncating a long filenam...
```

[↑ Back to docs](tool_doswin_h_docs.md)


## M

### `MSDOS`

```

#if defined(_WIN32) || defined(MSDOS)

```

[↑ Back to docs](tool_doswin_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `memory`

```
  SANITIZE_ERR_BAD_ARGUMENT,     /* 2 - bad function parameter */
  SANITIZE_ERR_OUT_OF_MEMORY,    /* 3 - out of memory */
  SANITIZE_ERR_LAST /* neve...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `msdosify`

```
SANITIZEcode truncate_dryrun(const char *path, const size_t truncate_pos);
SANITIZEcode msdosify(char **const sanitized, const char *file_name,
      ...
```

[↑ Back to docs](tool_doswin_h_docs.md)


## N

### `names`

```
#define SANITIZE_ALLOW_PATH      (1<<1)  /* Allow path separators and colons */
#define SANITIZE_ALLOW_RESERVED  (1<<2)  /* Allow reserved device name...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `never`

```
  SANITIZE_ERR_OUT_OF_MEMORY,    /* 3 - out of memory */
  SANITIZE_ERR_LAST /* never use! */
} SANITIZEcode;
```

[↑ Back to docs](tool_doswin_h_docs.md)


## O

### `OperationConfig`

```

CURLcode FindWin32CACert(struct OperationConfig *config,
                         curl_sslbackend backend,
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `out`

```
  SANITIZE_ERR_BAD_ARGUMENT,     /* 2 - bad function parameter */
  SANITIZE_ERR_OUT_OF_MEMORY,    /* 3 - out of memory */
  SANITIZE_ERR_LAST /* neve...
```

[↑ Back to docs](tool_doswin_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `parameter`

```
  SANITIZE_ERR_INVALID_PATH,     /* 1 - the path is invalid */
  SANITIZE_ERR_BAD_ARGUMENT,     /* 2 - bad function parameter */
  SANITIZE_ERR_OUT_OF...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `path`

```
#define SANITIZE_ALLOW_COLONS    (1<<0)  /* Allow colons */
#define SANITIZE_ALLOW_PATH      (1<<1)  /* Allow path separators and colons */
#define SA...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_doswin_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `rename_if_reserved_dos_device_name`

```
                      int flags);
SANITIZEcode rename_if_reserved_dos_device_name(char **const sanitized,
                                            ...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `reserved`

```
#define SANITIZE_ALLOW_PATH      (1<<1)  /* Allow path separators and colons */
#define SANITIZE_ALLOW_RESERVED  (1<<2)  /* Allow reserved device name...
```

[↑ Back to docs](tool_doswin_h_docs.md)


## S

### `SANITIZE_ALLOW_COLONS`

```

#define SANITIZE_ALLOW_COLONS    (1<<0)  /* Allow colons */
#define SANITIZE_ALLOW_PATH      (1<<1)  /* Allow path separators and colons */
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `SANITIZE_ALLOW_PATH`

```
#define SANITIZE_ALLOW_COLONS    (1<<0)  /* Allow colons */
#define SANITIZE_ALLOW_PATH      (1<<1)  /* Allow path separators and colons */
#define SA...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `SANITIZE_ALLOW_RESERVED`

```
#define SANITIZE_ALLOW_PATH      (1<<1)  /* Allow path separators and colons */
#define SANITIZE_ALLOW_RESERVED  (1<<2)  /* Allow reserved device name...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `SANITIZE_ALLOW_TRUNCATE`

```
#define SANITIZE_ALLOW_RESERVED  (1<<2)  /* Allow reserved device names */
#define SANITIZE_ALLOW_TRUNCATE  (1<<3)  /* Allow truncating a long filenam...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `SANITIZE_ERR_BAD_ARGUMENT`

```
  SANITIZE_ERR_INVALID_PATH,     /* 1 - the path is invalid */
  SANITIZE_ERR_BAD_ARGUMENT,     /* 2 - bad function parameter */
  SANITIZE_ERR_OUT_OF...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `SANITIZE_ERR_INVALID_PATH`

```
  SANITIZE_ERR_OK = 0,           /* 0 - OK */
  SANITIZE_ERR_INVALID_PATH,     /* 1 - the path is invalid */
  SANITIZE_ERR_BAD_ARGUMENT,     /* 2 - b...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `SANITIZE_ERR_LAST`

```
  SANITIZE_ERR_OUT_OF_MEMORY,    /* 3 - out of memory */
  SANITIZE_ERR_LAST /* never use! */
} SANITIZEcode;
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `SANITIZE_ERR_OK`

```
typedef enum {
  SANITIZE_ERR_OK = 0,           /* 0 - OK */
  SANITIZE_ERR_INVALID_PATH,     /* 1 - the path is invalid */
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `SANITIZE_ERR_OUT_OF_MEMORY`

```
  SANITIZE_ERR_BAD_ARGUMENT,     /* 2 - bad function parameter */
  SANITIZE_ERR_OUT_OF_MEMORY,    /* 3 - out of memory */
  SANITIZE_ERR_LAST /* neve...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `SANITIZEcode`

```
  SANITIZE_ERR_LAST /* never use! */
} SANITIZEcode;

```

[↑ Back to docs](tool_doswin_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `sanitize_file_name`

```

SANITIZEcode sanitize_file_name(char **const sanitized, const char *file_name,
                                int flags);
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `sanitized`

```

SANITIZEcode sanitize_file_name(char **const sanitized, const char *file_name,
                                int flags);
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `separators`

```
#define SANITIZE_ALLOW_COLONS    (1<<0)  /* Allow colons */
#define SANITIZE_ALLOW_PATH      (1<<1)  /* Allow path separators and colons */
#define SA...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `size_t`

```
#ifdef UNITTESTS
SANITIZEcode truncate_dryrun(const char *path, const size_t truncate_pos);
SANITIZEcode msdosify(char **const sanitized, const char *...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `struct`

```

CURLcode FindWin32CACert(struct OperationConfig *config,
                         curl_sslbackend backend,
```

[↑ Back to docs](tool_doswin_h_docs.md)


## T

### `TCHAR`

```
                         curl_sslbackend backend,
                         const TCHAR *bundle_file);
struct curl_slist *GetLoadedModulePaths(void);
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_doswin_h_docs.md)

### `truncate_dryrun`

```
#ifdef UNITTESTS
SANITIZEcode truncate_dryrun(const char *path, const size_t truncate_pos);
SANITIZEcode msdosify(char **const sanitized, const char *...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `truncate_pos`

```
#ifdef UNITTESTS
SANITIZEcode truncate_dryrun(const char *path, const size_t truncate_pos);
SANITIZEcode msdosify(char **const sanitized, const char *...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `truncating`

```
#define SANITIZE_ALLOW_RESERVED  (1<<2)  /* Allow reserved device names */
#define SANITIZE_ALLOW_TRUNCATE  (1<<3)  /* Allow truncating a long filenam...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `typedef`

```

typedef enum {
  SANITIZE_ERR_OK = 0,           /* 0 - OK */
```

[↑ Back to docs](tool_doswin_h_docs.md)


## U

### `UNITTESTS`

```
                                int flags);
#ifdef UNITTESTS
SANITIZEcode truncate_dryrun(const char *path, const size_t truncate_pos);
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_doswin_h_docs.md)


## V

### `void`

```
                         const TCHAR *bundle_file);
struct curl_slist *GetLoadedModulePaths(void);
CURLcode win32_init(void);
```

[↑ Back to docs](tool_doswin_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `win32_init`

```
struct curl_slist *GetLoadedModulePaths(void);
CURLcode win32_init(void);

```

[↑ Back to docs](tool_doswin_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_doswin_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_doswin_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
