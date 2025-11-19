# Keywords Index: tool_filetime.c

**Source:** `third_party/curl/src/tool_filetime.c`
**Total Keywords:** 168

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `access`

```
   saving time offset and since it is GMT that is bad behavior. When we have
   access to a 64-bit type we can bypass stat and get the times directly....
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `actime`

```
    struct utimbuf times;
    times.actime = (time_t)filetime;
    times.modtime = (time_t)filetime;
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `adjust`

```

/* Windows stat() may attempt to adjust the unix GMT file time by a daylight
   saving time offset and since it is GMT that is bad behavior. When we ...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `attempt`

```

/* Windows stat() may attempt to adjust the unix GMT file time by a daylight
   saving time offset and since it is GMT that is bad behavior. When we ...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_filetime_c_docs.md)


## B

### `bad`

```
/* Windows stat() may attempt to adjust the unix GMT file time by a daylight
   saving time offset and since it is GMT that is bad behavior. When we h...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `behavior`

```
/* Windows stat() may attempt to adjust the unix GMT file time by a daylight
   saving time offset and since it is GMT that is bad behavior. When we h...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `bit`

```
   saving time offset and since it is GMT that is bad behavior. When we have
   access to a 64-bit type we can bypass stat and get the times directly....
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `bypass`

```
   saving time offset and since it is GMT that is bad behavior. When we have
   access to a 64-bit type we can bypass stat and get the times directly....
```

[↑ Back to docs](tool_filetime_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
    if(filetime > CURL_OFF_T_C(910670515199)) {
      warnf(global, "Failed to set filetime %" CURL_FORMAT_CURL_OFF_T
            " on outfile: overfl...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `CURL_OFF_T_C`

```

      if(converted < CURL_OFF_T_C(116444736000000000))
        warnf(global, "Failed to get filetime: underflow");
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `CURL_WINDOWS_APP`

```
   access to a 64-bit type we can bypass stat and get the times directly. */
#if defined(_WIN32) && !defined(CURL_WINDOWS_APP)
  HANDLE hfile;
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `CloseHandle`

```
    }
    CloseHandle(hfile);
  }
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `CreateFile`

```

  hfile = CreateFile(tchar_filename, FILE_READ_ATTRIBUTES,
                      (FILE_SHARE_READ | FILE_SHARE_WRITE |
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `can`

```
   saving time offset and since it is GMT that is bad behavior. When we have
   access to a 64-bit type we can bypass stat and get the times directly....
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `char`

```
/* Returns 0 on success, non-zero on file problems */
int getfiletime(const char *filename, struct GlobalConfig *global,
                curl_off_t *s...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `const`

```
/* Returns 0 on success, non-zero on file problems */
int getfiletime(const char *filename, struct GlobalConfig *global,
                curl_off_t *s...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `converted`

```
    if(GetFileTime(hfile, NULL, NULL, &ft)) {
      curl_off_t converted = (curl_off_t)ft.dwLowDateTime
        | ((curl_off_t)ft.dwHighDateTime) << 3...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `curl_off_t`

```
int getfiletime(const char *filename, struct GlobalConfig *global,
                curl_off_t *stamp)
{
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `curlx`

```
#include "tool_msgs.h"
#include "curlx.h"

```

[↑ Back to docs](tool_filetime_c_docs.md)

### `curlx_unicodefree`

```
                      NULL, OPEN_EXISTING, 0, NULL);
  curlx_unicodefree(tchar_filename);
  if(hfile != INVALID_HANDLE_VALUE) {
```

[↑ Back to docs](tool_filetime_c_docs.md)


## D

### `DWORD`

```
      FILETIME ft;
      ft.dwLowDateTime = (DWORD)(converted & 0xFFFFFFFF);
      ft.dwHighDateTime = (DWORD)(converted >> 32);
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `daylight`

```

/* Windows stat() may attempt to adjust the unix GMT file time by a daylight
   saving time offset and since it is GMT that is bad behavior. When we ...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `defined`

```
#  include <utime.h>
#elif defined(HAVE_SYS_UTIME_H)
#  include <sys/utime.h>
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `directly`

```
   saving time offset and since it is GMT that is bad behavior. When we have
   access to a 64-bit type we can bypass stat and get the times directly....
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_filetime_c_docs.md)


## E

### `ERROR_FILE_NOT_FOUND`

```
  }
  else if(GetLastError() != ERROR_FILE_NOT_FOUND) {
    warnf(global, "Failed to get filetime: "
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `elif`

```
#  include <utime.h>
#elif defined(HAVE_SYS_UTIME_H)
#  include <sys/utime.h>
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `else`

```
        warnf(global, "Failed to get filetime: underflow");
      else {
        *stamp = (converted - CURL_OFF_T_C(116444736000000000)) / 10000000;
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `endif`

```
#  include <sys/utime.h>
#endif

```

[↑ Back to docs](tool_filetime_c_docs.md)

### `errno`

```
  else
    warnf(global, "Failed to get filetime: %s", strerror(errno));
#endif
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_filetime_c_docs.md)


## F

### `FILETIME`

```
  if(hfile != INVALID_HANDLE_VALUE) {
    FILETIME ft;
    if(GetFileTime(hfile, NULL, NULL, &ft)) {
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `FILE_READ_ATTRIBUTES`

```

  hfile = CreateFile(tchar_filename, FILE_READ_ATTRIBUTES,
                      (FILE_SHARE_READ | FILE_SHARE_WRITE |
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `FILE_SHARE_DELETE`

```
                      (FILE_SHARE_READ | FILE_SHARE_WRITE |
                       FILE_SHARE_DELETE),
                      NULL, OPEN_EXISTING, 0, N...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `FILE_SHARE_READ`

```
  hfile = CreateFile(tchar_filename, FILE_READ_ATTRIBUTES,
                      (FILE_SHARE_READ | FILE_SHARE_WRITE |
                       FILE_SHA...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `FILE_SHARE_WRITE`

```
  hfile = CreateFile(tchar_filename, FILE_READ_ATTRIBUTES,
                      (FILE_SHARE_READ | FILE_SHARE_WRITE |
                       FILE_SHA...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `FILE_WRITE_ATTRIBUTES`

```

    hfile = CreateFile(tchar_filename, FILE_WRITE_ATTRIBUTES,
                       (FILE_SHARE_READ | FILE_SHARE_WRITE |
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `Failed`

```
      if(converted < CURL_OFF_T_C(116444736000000000))
        warnf(global, "Failed to get filetime: underflow");
      else {
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `failed`

```
      warnf(global, "Failed to get filetime: "
            "GetFileTime failed: GetLastError %u",
            (unsigned int)GetLastError());
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `filename`

```
/* Returns 0 on success, non-zero on file problems */
int getfiletime(const char *filename, struct GlobalConfig *global,
                curl_off_t *s...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `filetime`

```
 ***************************************************************************/
#include "tool_filetime.h"
#include "tool_cfgable.h"
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_filetime_c_docs.md)


## G

### `GMT`

```

/* Windows stat() may attempt to adjust the unix GMT file time by a daylight
   saving time offset and since it is GMT that is bad behavior. When we ...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `GetFileTime`

```
    FILETIME ft;
    if(GetFileTime(hfile, NULL, NULL, &ft)) {
      curl_off_t converted = (curl_off_t)ft.dwLowDateTime
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `GetLastError`

```
      warnf(global, "Failed to get filetime: "
            "GetFileTime failed: GetLastError %u",
            (unsigned int)GetLastError());
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `GlobalConfig`

```
/* Returns 0 on success, non-zero on file problems */
int getfiletime(const char *filename, struct GlobalConfig *global,
                curl_off_t *s...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `get`

```
/* Returns 0 on success, non-zero on file problems */
int getfiletime(const char *filename, struct GlobalConfig *global,
                curl_off_t *s...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `getfiletime`

```
/* Returns 0 on success, non-zero on file problems */
int getfiletime(const char *filename, struct GlobalConfig *global,
                curl_off_t *s...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `global`

```
/* Returns 0 on success, non-zero on file problems */
int getfiletime(const char *filename, struct GlobalConfig *global,
                curl_off_t *s...
```

[↑ Back to docs](tool_filetime_c_docs.md)


## H

### `HANDLE`

```
#if defined(_WIN32) && !defined(CURL_WINDOWS_APP)
  HANDLE hfile;
  TCHAR *tchar_filename = curlx_convert_UTF8_to_tchar((char *)filename);
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `HAVE_SYS_UTIME_H`

```
#  include <utime.h>
#elif defined(HAVE_SYS_UTIME_H)
#  include <sys/utime.h>
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `HAVE_UTIME`

```

#ifdef HAVE_UTIME_H
#  include <utime.h>
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `HAVE_UTIMES`

```

#if defined(HAVE_UTIME) || defined(HAVE_UTIMES) || defined(_WIN32)
void setfiletime(curl_off_t filetime, const char *filename,
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `HAVE_UTIME_H`

```

#ifdef HAVE_UTIME_H
#  include <utime.h>
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `hfile`

```
#if defined(_WIN32) && !defined(CURL_WINDOWS_APP)
  HANDLE hfile;
  TCHAR *tchar_filename = curlx_convert_UTF8_to_tchar((char *)filename);
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_filetime_c_docs.md)


## I

### `INVALID_HANDLE_VALUE`

```
  curlx_unicodefree(tchar_filename);
  if(hfile != INVALID_HANDLE_VALUE) {
    FILETIME ft;
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `ifdef`

```

#ifdef HAVE_UTIME_H
#  include <utime.h>
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_filetime.h"
#include "tool_cfgable.h"
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `int`

```
/* Returns 0 on success, non-zero on file problems */
int getfiletime(const char *filename, struct GlobalConfig *global,
                curl_off_t *s...
```

[↑ Back to docs](tool_filetime_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_filetime_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_filetime_c_docs.md)


## M

### `maximum`

```

    /* 910670515199 is the maximum unix filetime that can be used as a
       Windows FILETIME without overflow: 30827-12-31T23:59:59. */
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `modtime`

```
    times.actime = (time_t)filetime;
    times.modtime = (time_t)filetime;
    if(utime(filename, &times)) {
```

[↑ Back to docs](tool_filetime_c_docs.md)


## N

### `NULL`

```
                       FILE_SHARE_DELETE),
                      NULL, OPEN_EXISTING, 0, NULL);
  curlx_unicodefree(tchar_filename);
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `non`

```

/* Returns 0 on success, non-zero on file problems */
int getfiletime(const char *filename, struct GlobalConfig *global,
```

[↑ Back to docs](tool_filetime_c_docs.md)


## O

### `OPEN_EXISTING`

```
                       FILE_SHARE_DELETE),
                      NULL, OPEN_EXISTING, 0, NULL);
  curlx_unicodefree(tchar_filename);
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `offset`

```
/* Windows stat() may attempt to adjust the unix GMT file time by a daylight
   saving time offset and since it is GMT that is bad behavior. When we h...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `outfile`

```
      warnf(global, "Failed to set filetime %" CURL_FORMAT_CURL_OFF_T
            " on outfile: overflow", filetime);
      curlx_unicodefree(tchar_fi...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `overflow`

```
    /* 910670515199 is the maximum unix filetime that can be used as a
       Windows FILETIME without overflow: 30827-12-31T23:59:59. */
    if(filet...
```

[↑ Back to docs](tool_filetime_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `problems`

```

/* Returns 0 on success, non-zero on file problems */
int getfiletime(const char *filename, struct GlobalConfig *global,
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_filetime_c_docs.md)


## R

### `Returns`

```

/* Returns 0 on success, non-zero on file problems */
int getfiletime(const char *filename, struct GlobalConfig *global,
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `return`

```
#endif
  return rc;
}
```

[↑ Back to docs](tool_filetime_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `SetFileTime`

```
      ft.dwHighDateTime = (DWORD)(converted >> 32);
      if(!SetFileTime(hfile, NULL, &ft, &ft)) {
        warnf(global, "Failed to set filetime %" C...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `saving`

```
/* Windows stat() may attempt to adjust the unix GMT file time by a daylight
   saving time offset and since it is GMT that is bad behavior. When we h...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `set`

```
/* Windows stat() may attempt to adjust the unix GMT file time by a daylight
   saving time offset and since it is GMT that is bad behavior. When we h...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `setfiletime`

```
#if defined(HAVE_UTIME) || defined(HAVE_UTIMES) || defined(_WIN32)
void setfiletime(curl_off_t filetime, const char *filename,
                 struct...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `since`

```
/* Windows stat() may attempt to adjust the unix GMT file time by a daylight
   saving time offset and since it is GMT that is bad behavior. When we h...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `st_mtime`

```
  if(-1 != stat(filename, &statbuf)) {
    *stamp = (curl_off_t)statbuf.st_mtime;
    rc = 0;
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `stamp`

```
int getfiletime(const char *filename, struct GlobalConfig *global,
                curl_off_t *stamp)
{
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `stat`

```

/* Windows stat() may attempt to adjust the unix GMT file time by a daylight
   saving time offset and since it is GMT that is bad behavior. When we ...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `statbuf`

```
#else
  struct_stat statbuf;
  if(-1 != stat(filename, &statbuf)) {
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `strerror`

```
  else
    warnf(global, "Failed to get filetime: %s", strerror(errno));
#endif
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `struct`

```
/* Returns 0 on success, non-zero on file problems */
int getfiletime(const char *filename, struct GlobalConfig *global,
                curl_off_t *s...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `struct_stat`

```
#else
  struct_stat statbuf;
  if(-1 != stat(filename, &statbuf)) {
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `success`

```

/* Returns 0 on success, non-zero on file problems */
int getfiletime(const char *filename, struct GlobalConfig *global,
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `sys`

```
#elif defined(HAVE_SYS_UTIME_H)
#  include <sys/utime.h>
#endif
```

[↑ Back to docs](tool_filetime_c_docs.md)


## T

### `TCHAR`

```
  HANDLE hfile;
  TCHAR *tchar_filename = curlx_convert_UTF8_to_tchar((char *)filename);

```

[↑ Back to docs](tool_filetime_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `tchar_filename`

```
  HANDLE hfile;
  TCHAR *tchar_filename = curlx_convert_UTF8_to_tchar((char *)filename);

```

[↑ Back to docs](tool_filetime_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `that`

```
/* Windows stat() may attempt to adjust the unix GMT file time by a daylight
   saving time offset and since it is GMT that is bad behavior. When we h...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `time`

```
 ***************************************************************************/
#include "tool_filetime.h"
#include "tool_cfgable.h"
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `time_t`

```
    struct timeval times[2];
    times[0].tv_sec = times[1].tv_sec = (time_t)filetime;
    times[0].tv_usec = times[1].tv_usec = 0;
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `times`

```
   saving time offset and since it is GMT that is bad behavior. When we have
   access to a 64-bit type we can bypass stat and get the times directly....
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `timeval`

```
#elif defined(HAVE_UTIMES)
    struct timeval times[2];
    times[0].tv_sec = times[1].tv_sec = (time_t)filetime;
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `tool_cfgable`

```
#include "tool_filetime.h"
#include "tool_cfgable.h"
#include "tool_msgs.h"
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `tool_filetime`

```
 ***************************************************************************/
#include "tool_filetime.h"
#include "tool_cfgable.h"
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `tool_msgs`

```
#include "tool_cfgable.h"
#include "tool_msgs.h"
#include "curlx.h"
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `tv_sec`

```
    struct timeval times[2];
    times[0].tv_sec = times[1].tv_sec = (time_t)filetime;
    times[0].tv_usec = times[1].tv_usec = 0;
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `tv_usec`

```
    times[0].tv_sec = times[1].tv_sec = (time_t)filetime;
    times[0].tv_usec = times[1].tv_usec = 0;
    if(utimes(filename, times)) {
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `type`

```
   saving time offset and since it is GMT that is bad behavior. When we have
   access to a 64-bit type we can bypass stat and get the times directly....
```

[↑ Back to docs](tool_filetime_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `underflow`

```
      if(converted < CURL_OFF_T_C(116444736000000000))
        warnf(global, "Failed to get filetime: underflow");
      else {
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `unix`

```

/* Windows stat() may attempt to adjust the unix GMT file time by a daylight
   saving time offset and since it is GMT that is bad behavior. When we ...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `unsigned`

```
            "GetFileTime failed: GetLastError %u",
            (unsigned int)GetLastError());
    }
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `used`

```

    /* 910670515199 is the maximum unix filetime that can be used as a
       Windows FILETIME without overflow: 30827-12-31T23:59:59. */
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `utimbuf`

```
#elif defined(HAVE_UTIME)
    struct utimbuf times;
    times.actime = (time_t)filetime;
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `utime`

```
#ifdef HAVE_UTIME_H
#  include <utime.h>
#elif defined(HAVE_SYS_UTIME_H)
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `utimes`

```
    times[0].tv_usec = times[1].tv_usec = 0;
    if(utimes(filename, times)) {
      warnf(global, "Failed to set filetime %" CURL_FORMAT_CURL_OFF_T
```

[↑ Back to docs](tool_filetime_c_docs.md)


## V

### `void`

```
#if defined(HAVE_UTIME) || defined(HAVE_UTIMES) || defined(_WIN32)
void setfiletime(curl_off_t filetime, const char *filename,
                 struct...
```

[↑ Back to docs](tool_filetime_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `When`

```
/* Windows stat() may attempt to adjust the unix GMT file time by a daylight
   saving time offset and since it is GMT that is bad behavior. When we h...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `Windows`

```

/* Windows stat() may attempt to adjust the unix GMT file time by a daylight
   saving time offset and since it is GMT that is bad behavior. When we ...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `warnf`

```
      if(converted < CURL_OFF_T_C(116444736000000000))
        warnf(global, "Failed to get filetime: underflow");
      else {
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `without`

```
    /* 910670515199 is the maximum unix filetime that can be used as a
       Windows FILETIME without overflow: 30827-12-31T23:59:59. */
    if(filet...
```

[↑ Back to docs](tool_filetime_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_filetime_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_filetime_c_docs.md)


## Z

### `zero`

```

/* Returns 0 on success, non-zero on file problems */
int getfiletime(const char *filename, struct GlobalConfig *global,
```

[↑ Back to docs](tool_filetime_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
