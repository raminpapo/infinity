# Keywords Index: tool_msgs.c

**Source:** `third_party/curl/src/tool_msgs.c`
**Total Keywords:** 171

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `arguments`

```
 * Emit help formatted message on given stream. This is for errors with or
 * related to command line arguments.
 */
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_msgs_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_msgs_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `CURL_PRINTF`

```
                  const char *fmt,
                  va_list ap) CURL_PRINTF(3, 0);

```

[↑ Back to docs](tool_msgs_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `char`

```
static void voutf(struct GlobalConfig *config,
                  const char *prefix,
                  const char *fmt,
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `command`

```
 * Emit help formatted message on given stream. This is for errors with or
 * related to command line arguments.
 */
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `config`

```

static void voutf(struct GlobalConfig *config,
                  const char *prefix,
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `configured`

```
/*
 * Emit 'note' formatted message on configured 'errors' stream, if verbose was
 * selected.
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `const`

```
static void voutf(struct GlobalConfig *config,
                  const char *prefix,
                  const char *fmt,
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `curl_free`

```
    }
    curl_free(print_buffer);
  }
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `curlx`

```
/* use our own printf() functions */
#include "curlx.h"

```

[↑ Back to docs](tool_msgs_c_docs.md)

### `curlx_mvaprintf`

```

    print_buffer = curlx_mvaprintf(fmt, ap);
    if(!print_buffer)
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `cut`

```
      if(len > width) {
        size_t cut = width-1;

```

[↑ Back to docs](tool_msgs_c_docs.md)

### `cutting`

```
        if(0 == cut)
          /* not a single cutting position was found, just cut it at the
             max text width then! */
```

[↑ Back to docs](tool_msgs_c_docs.md)


## D

### `DEBUGASSERT`

```
  size_t width = (get_terminal_columns() - strlen(prefix));
  DEBUGASSERT(!strchr(fmt, '\n'));
  if(!config->silent) {
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `define`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_msgs_c_docs.md)


## E

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `ERROR_PREFIX`

```
#define NOTE_PREFIX "Note: "
#define ERROR_PREFIX "curl: "

```

[↑ Back to docs](tool_msgs_c_docs.md)

### `Emit`

```
/*
 * Emit 'note' formatted message on configured 'errors' stream, if verbose was
 * selected.
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `else`

```
      }
      else {
        fputs(ptr, tool_stderr);
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `endif`

```
          "or 'curl --manual' "
#endif
          "for more information\n");
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `error`

```
/*
 * Emit 'note' formatted message on configured 'errors' stream, if verbose was
 * selected.
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `errorf`

```
 */
void errorf(struct GlobalConfig *config, const char *fmt, ...)
{
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `errors`

```
/*
 * Emit 'note' formatted message on configured 'errors' stream, if verbose was
 * selected.
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_msgs_c_docs.md)


## F

### `FILE`

```
 */
void helpf(FILE *errors, const char *fmt, ...)
{
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `fmt`

```
                  const char *prefix,
                  const char *fmt,
                  va_list ap) CURL_PRINTF(3, 0);
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `for`

```
/*
 * Emit 'note' formatted message on configured 'errors' stream, if verbose was
 * selected.
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `formatted`

```
/*
 * Emit 'note' formatted message on configured 'errors' stream, if verbose was
 * selected.
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `found`

```
        if(0 == cut)
          /* not a single cutting position was found, just cut it at the
             max text width then! */
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `fprintf`

```
    fputs("curl: ", errors); /* prefix it */
    vfprintf(errors, fmt, ap);
    va_end(ap);
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `fputs`

```
    while(len > 0) {
      fputs(prefix, tool_stderr);

```

[↑ Back to docs](tool_msgs_c_docs.md)

### `functions`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `fwrite`

```

        (void)fwrite(ptr, cut + 1, 1, tool_stderr);
        fputs("\n", tool_stderr);
```

[↑ Back to docs](tool_msgs_c_docs.md)


## G

### `GlobalConfig`

```

static void voutf(struct GlobalConfig *config,
                  const char *prefix,
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `get_terminal_columns`

```
{
  size_t width = (get_terminal_columns() - strlen(prefix));
  DEBUGASSERT(!strchr(fmt, '\n'));
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `given`

```
/*
 * Emit help formatted message on given stream. This is for errors with or
 * related to command line arguments.
```

[↑ Back to docs](tool_msgs_c_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `help`

```
/*
 * Emit help formatted message on given stream. This is for errors with or
 * related to command line arguments.
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `helpf`

```
 */
void helpf(FILE *errors, const char *fmt, ...)
{
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_msgs_c_docs.md)


## I

### `ISBLANK`

```

        while(!ISBLANK(ptr[cut]) && cut) {
          cut--;
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `ifdef`

```
  fprintf(errors, "curl: try 'curl --help' "
#ifdef USE_MANUAL
          "or 'curl --manual' "
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_msgs_c_docs.md)

### `information`

```
#endif
          "for more information\n");
}
```

[↑ Back to docs](tool_msgs_c_docs.md)


## J

### `just`

```
        if(0 == cut)
          /* not a single cutting position was found, just cut it at the
             max text width then! */
```

[↑ Back to docs](tool_msgs_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_msgs_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_msgs_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `len`

```
{
  size_t width = (get_terminal_columns() - strlen(prefix));
  DEBUGASSERT(!strchr(fmt, '\n'));
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `line`

```
 * Emit help formatted message on given stream. This is for errors with or
 * related to command line arguments.
 */
```

[↑ Back to docs](tool_msgs_c_docs.md)


## M

### `manual`

```
#ifdef USE_MANUAL
          "or 'curl --manual' "
#endif
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `max`

```
          /* not a single cutting position was found, just cut it at the
             max text width then! */
          cut = width-1;
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_msgs_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `message`

```
/*
 * Emit 'note' formatted message on configured 'errors' stream, if verbose was
 * selected.
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `more`

```
#endif
          "for more information\n");
}
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `mute`

```
 * Emit warning formatted message on configured 'errors' stream unless
 * mute (--silent) was selected.
 */
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `muted`

```
/*
 * Emit error message on error stream if not muted. When errors are not tied
 * to command line arguments, use helpf() for such errors.
```

[↑ Back to docs](tool_msgs_c_docs.md)


## N

### `NOTE_PREFIX`

```
#define WARN_PREFIX "Warning: "
#define NOTE_PREFIX "Note: "
#define ERROR_PREFIX "curl: "
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `Note`

```
#define WARN_PREFIX "Warning: "
#define NOTE_PREFIX "Note: "
#define ERROR_PREFIX "curl: "
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `newline`

```
    va_end(ap);
    fputs("\n", errors); /* newline it */
  }
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `not`

```
        if(0 == cut)
          /* not a single cutting position was found, just cut it at the
             max text width then! */
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `note`

```
/*
 * Emit 'note' formatted message on configured 'errors' stream, if verbose was
 * selected.
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `notef`

```
 */
void notef(struct GlobalConfig *config, const char *fmt, ...)
{
```

[↑ Back to docs](tool_msgs_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `our`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `own`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_msgs_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `position`

```
        if(0 == cut)
          /* not a single cutting position was found, just cut it at the
             max text width then! */
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `prefix`

```
static void voutf(struct GlobalConfig *config,
                  const char *prefix,
                  const char *fmt,
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `print_buffer`

```
    char *ptr;
    char *print_buffer;

```

[↑ Back to docs](tool_msgs_c_docs.md)

### `printf`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `ptr`

```
    size_t len;
    char *ptr;
    char *print_buffer;
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_msgs_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `related`

```
 * Emit help formatted message on given stream. This is for errors with or
 * related to command line arguments.
 */
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `return`

```
    if(!print_buffer)
      return;
    len = strlen(print_buffer);
```

[↑ Back to docs](tool_msgs_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `selected`

```
 * Emit 'note' formatted message on configured 'errors' stream, if verbose was
 * selected.
 */
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `showerror`

```
{
  if(!config->silent || config->showerror) {
    va_list ap;
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `silent`

```
  DEBUGASSERT(!strchr(fmt, '\n'));
  if(!config->silent) {
    size_t len;
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `single`

```
        if(0 == cut)
          /* not a single cutting position was found, just cut it at the
             max text width then! */
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `size_t`

```
{
  size_t width = (get_terminal_columns() - strlen(prefix));
  DEBUGASSERT(!strchr(fmt, '\n'));
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `skip`

```
        fputs("\n", tool_stderr);
        ptr += cut + 1; /* skip the space too */
        len -= cut + 1;
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `space`

```
        fputs("\n", tool_stderr);
        ptr += cut + 1; /* skip the space too */
        len -= cut + 1;
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `static`

```

static void voutf(struct GlobalConfig *config,
                  const char *prefix,
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `strchr`

```
  size_t width = (get_terminal_columns() - strlen(prefix));
  DEBUGASSERT(!strchr(fmt, '\n'));
  if(!config->silent) {
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `stream`

```
/*
 * Emit 'note' formatted message on configured 'errors' stream, if verbose was
 * selected.
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `strlen`

```
{
  size_t width = (get_terminal_columns() - strlen(prefix));
  DEBUGASSERT(!strchr(fmt, '\n'));
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `struct`

```

static void voutf(struct GlobalConfig *config,
                  const char *prefix,
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `such`

```
 * Emit error message on error stream if not muted. When errors are not tied
 * to command line arguments, use helpf() for such errors.
 */
```

[↑ Back to docs](tool_msgs_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `terminal`

```
#include "tool_cb_prg.h"
#include "terminal.h"

```

[↑ Back to docs](tool_msgs_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `text`

```
          /* not a single cutting position was found, just cut it at the
             max text width then! */
          cut = width-1;
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `then`

```
          /* not a single cutting position was found, just cut it at the
             max text width then! */
          cut = width-1;
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `tied`

```
/*
 * Emit error message on error stream if not muted. When errors are not tied
 * to command line arguments, use helpf() for such errors.
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `too`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_msgs_c_docs.md)

### `tool_cb_prg`

```
#include "tool_msgs.h"
#include "tool_cb_prg.h"
#include "terminal.h"
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `tool_cfgable`

```

#include "tool_cfgable.h"
#include "tool_msgs.h"
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `tool_msgs`

```
#include "tool_cfgable.h"
#include "tool_msgs.h"
#include "tool_cb_prg.h"
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_msgs_c_docs.md)

### `tool_stderr`

```
    while(len > 0) {
      fputs(prefix, tool_stderr);

```

[↑ Back to docs](tool_msgs_c_docs.md)

### `tracetype`

```
  va_start(ap, fmt);
  if(config->tracetype)
    voutf(config, NOTE_PREFIX, fmt, ap);
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `try`

```
  }
  fprintf(errors, "curl: try 'curl --help' "
#ifdef USE_MANUAL
```

[↑ Back to docs](tool_msgs_c_docs.md)


## U

### `USE_MANUAL`

```
  fprintf(errors, "curl: try 'curl --help' "
#ifdef USE_MANUAL
          "or 'curl --manual' "
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `unless`

```
/*
 * Emit warning formatted message on configured 'errors' stream unless
 * mute (--silent) was selected.
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_msgs_c_docs.md)


## V

### `va_end`

```
    voutf(config, NOTE_PREFIX, fmt, ap);
  va_end(ap);
}
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `va_list`

```
                  const char *fmt,
                  va_list ap) CURL_PRINTF(3, 0);

```

[↑ Back to docs](tool_msgs_c_docs.md)

### `va_start`

```
  va_list ap;
  va_start(ap, fmt);
  if(config->tracetype)
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `verbose`

```
/*
 * Emit 'note' formatted message on configured 'errors' stream, if verbose was
 * selected.
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `vfprintf`

```
    fputs("curl: ", errors); /* prefix it */
    vfprintf(errors, fmt, ap);
    va_end(ap);
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `void`

```

static void voutf(struct GlobalConfig *config,
                  const char *prefix,
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `voutf`

```

static void voutf(struct GlobalConfig *config,
                  const char *prefix,
```

[↑ Back to docs](tool_msgs_c_docs.md)


## W

### `WARN_PREFIX`

```

#define WARN_PREFIX "Warning: "
#define NOTE_PREFIX "Note: "
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `Warning`

```

#define WARN_PREFIX "Warning: "
#define NOTE_PREFIX "Note: "
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `When`

```
/*
 * Emit error message on error stream if not muted. When errors are not tied
 * to command line arguments, use helpf() for such errors.
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `warnf`

```
 */
void warnf(struct GlobalConfig *config, const char *fmt, ...)
{
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `warning`

```
/*
 * Emit warning formatted message on configured 'errors' stream unless
 * mute (--silent) was selected.
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `was`

```
        if(0 == cut)
          /* not a single cutting position was found, just cut it at the
             max text width then! */
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `while`

```
    ptr = print_buffer;
    while(len > 0) {
      fputs(prefix, tool_stderr);
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `width`

```
{
  size_t width = (get_terminal_columns() - strlen(prefix));
  DEBUGASSERT(!strchr(fmt, '\n'));
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `with`

```
/*
 * Emit help formatted message on given stream. This is for errors with or
 * related to command line arguments.
```

[↑ Back to docs](tool_msgs_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_msgs_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_msgs_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
