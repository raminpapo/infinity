# Keywords Index: tool_parsecfg.c

**Source:** `third_party/curl/src/tool_parsecfg.c`
**Total Keywords:** 330

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `ASCII`

```
   * via inclusions done in setup header file. We assume that we are using
   * the ASCII version here.
   */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `Allocate`

```
        if(operation->url_list && operation->url_list->url) {
          /* Allocate the next config */
          operation->next = malloc(sizeof(struc...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `acknowledge`

```

/* only acknowledge colon or equals as separators if the option was not
   specified with an initial dash! */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `after`

```
 * end of the input string. param must be at least as long as the input
 * string. Returns the pointer after the last handled input character.
 */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `all`

```
  struct OperationConfig *operation = global->last;
  char *pathalloc = NULL;

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `alloced_param`

```
      ParameterError res;
      bool alloced_param = FALSE;
      lineno++;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `already`

```
  static char filebuffer[512];
  /* Get the filename of our executable. GetModuleFileName is already declared
   * via inclusions done in setup header...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `always`

```
          /* do this so getparameter can check for required parameters.
             Otherwise it always thinks there is a parameter. */
          par...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `assume`

```
  /* Get the filename of our executable. GetModuleFileName is already declared
   * via inclusions done in setup header file. We assume that we are us...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## B

### `backslash`

```
 * Copies the string from line to the buffer at param, unquoting
 * backslash-quoted characters and NUL-terminating the output string.
 * Stops at the...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `been`

```
    /* fgets() returns s on success, and NULL on error or when end of file
       occurs while no characters have been read. */
    if(!fgets(buf, siz...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `better`

```

          /* to detect mistakes better, see if there is data following */
          line++;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `blank`

```

      /* line with # in the first non-blank column is a comment! */
      while(*line && ISSPACE(*line))
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `bool`

```
#define MAX_CONFIG_LINE_LENGTH (10*1024*1024)
static bool my_get_line(FILE *fp, struct curlx_dynbuf *, bool *error);

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `break`

```
        rc = 1; /* out of memory */
        break;
      }
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `buf`

```
#include "tool_parsecfg.h"
#include "dynbuf.h"

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `buffer`

```
{
  static char filebuffer[512];
  /* Get the filename of our executable. GetModuleFileName is already declared
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `build`

```
      *lastdirchar = 0;
      /* If we have enough space, build the RC filename */
      remaining = sizeof(filebuffer) - strlen(filebuffer);
```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `CURLRC_DOTSCORE`

```
    /* NULL means load .curlrc from homedir! */
    char *curlrc = findfile(".curlrc", CURLRC_DOTSCORE);
    if(curlrc) {
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `Consider`

```
            warnf(operation->global, "This may cause side-effects. "
                  "Consider using double quotes?");
          }
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `Copies`

```
/*
 * Copies the string from line to the buffer at param, unquoting
 * backslash-quoted characters and NUL-terminating the output string.
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `Curl_safefree`

```
      if(alloced_param)
        Curl_safefree(param);

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `can`

```
        if(!*param)
          /* do this so getparameter can check for required parameters.
             Otherwise it always thinks there is a paramet...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `case`

```
      switch(*line) {
      case '#':
      case '/':
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `cause`

```
                  "whitespace", filename, lineno, option);
            warnf(operation->global, "This may cause side-effects. "
                  "Con...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `char`

```

static const char *unslashquote(const char *line, char *param);

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `character`

```
 * Copies the string from line to the buffer at param, unquoting
 * backslash-quoted characters and NUL-terminating the output string.
 * Stops at the...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `characters`

```
 * Copies the string from line to the buffer at param, unquoting
 * backslash-quoted characters and NUL-terminating the output string.
 * Stops at the...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `check`

```
      char *fullp;
      /* check for .curlrc then _curlrc in the dir of the executable */
      file = execpath(".curlrc", &fullp);
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `colon`

```

/* only acknowledge colon or equals as separators if the option was not
   specified with an initial dash! */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `column`

```

      /* line with # in the first non-blank column is a comment! */
      while(*line && ISSPACE(*line))
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `comment`

```

      /* line with # in the first non-blank column is a comment! */
      while(*line && ISSPACE(*line))
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `config`

```
/* return 0 on everything-is-fine, and non-zero otherwise */
int parseconfig(const char *filename, struct GlobalConfig *global)
{
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `config_init`

```
            /* Initialise the newly created config */
            config_init(operation->next);

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `const`

```

static const char *unslashquote(const char *line, char *param);

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `continue`

```
        curlx_dyn_reset(&buf);
        continue;
      }
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `could`

```
  else
    rc = 1; /* could not open the file */

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `created`

```
          if(operation->next) {
            /* Initialise the newly created config */
            config_init(operation->next);
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `curlrc`

```
  if(!filename) {
    /* NULL means load .curlrc from homedir! */
    char *curlrc = findfile(".curlrc", CURLRC_DOTSCORE);
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `curlx`

```
/* use our own printf() functions */
#include "curlx.h"

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `curlx_dyn_add`

```
      return curlx_dyn_len(db) ? TRUE : FALSE;
    if(curlx_dyn_add(db, buf)) {
      *error = TRUE; /* error */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `curlx_dyn_free`

```
    }
    curlx_dyn_free(&buf);
    if(file != stdin)
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `curlx_dyn_init`

```
    bool fileerror = FALSE;
    curlx_dyn_init(&buf, MAX_CONFIG_LINE_LENGTH);
    DEBUGASSERT(filename);
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `curlx_dyn_len`

```
      /* only if there is data in the line, return TRUE */
      return curlx_dyn_len(db) ? TRUE : FALSE;
    if(curlx_dyn_add(db, buf)) {
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `curlx_dyn_ptr`

```
      lineno++;
      line = curlx_dyn_ptr(&buf);
      if(!line) {
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `curlx_dyn_reset`

```
      case '\0':
        curlx_dyn_reset(&buf);
        continue;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `curlx_dynbuf`

```
#define MAX_CONFIG_LINE_LENGTH (10*1024*1024)
static bool my_get_line(FILE *fp, struct curlx_dynbuf *, bool *error);

```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## D

### `DEBUGASSERT`

```
    curlx_dyn_init(&buf, MAX_CONFIG_LINE_LENGTH);
    DEBUGASSERT(filename);

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `DEBUG_CONFIG`

```

#ifdef DEBUG_CONFIG
      fprintf(tool_stderr, "GOT: %s\n", option);
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `DIR_CHAR`

```
        FILE *f;
        msnprintf(lastdirchar, remaining, "%s%s", DIR_CHAR, filename);
        *pathp = filebuffer;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `dance`

```
      if(*line == '\"') {
        /* quoted parameter, do the quote dance */
        line++;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `dash`

```
/* only acknowledge colon or equals as separators if the option was not
   specified with an initial dash! */
#define ISSEP(x,dash) (!dash && (((x) ==...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `dashed_option`

```
    int lineno = 0;
    bool dashed_option;
    struct curlx_dynbuf buf;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `data`

```
      if(*line)
        *line++ = '\0'; /* null-terminate, we have a local copy of the data */

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `declared`

```
  static char filebuffer[512];
  /* Get the filename of our executable. GetModuleFileName is already declared
   * via inclusions done in setup header...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `default`

```
            break;
          default:
            warnf(operation->global, "%s:%d: warning: '%s' uses unquoted "
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `define`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `detect`

```

          /* to detect mistakes better, see if there is data following */
          line++;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `dir`

```
  if(len > 0 && len < sizeof(filebuffer)) {
    /* We got a valid filename - get the directory part */
    char *lastdirchar = strrchr(filebuffer, '\\...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `directory`

```
  if(len > 0 && len < sizeof(filebuffer)) {
    /* We got a valid filename - get the directory part */
    char *lastdirchar = strrchr(filebuffer, '\\...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `done`

```
  /* Get the filename of our executable. GetModuleFileName is already declared
   * via inclusions done in setup header file. We assume that we are us...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `double`

```
            warnf(operation->global, "This may cause side-effects. "
                  "Consider using double quotes?");
          }
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `dynbuf`

```
#include "tool_parsecfg.h"
#include "dynbuf.h"

```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## E

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `effects`

```
                  "whitespace", filename, lineno, option);
            warnf(operation->global, "This may cause side-effects. "
                  "Con...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `else`

```
#ifdef _WIN32 /* Windows */
    else {
      char *fullp;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `end`

```
}
#endif

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `ended`

```
        line++;
      /* ... and has ended here */

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `endif`

```
}
#endif

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `enough`

```
      *lastdirchar = 0;
      /* If we have enough space, build the RC filename */
      remaining = sizeof(filebuffer) - strlen(filebuffer);
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `ensuring`

```
/*
 * Reads a line from the given file, ensuring is NUL terminated.
 */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `equals`

```

/* only acknowledge colon or equals as separators if the option was not
   specified with an initial dash! */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `error`

```
#define MAX_CONFIG_LINE_LENGTH (10*1024*1024)
static bool my_get_line(FILE *fp, struct curlx_dynbuf *, bool *error);

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `errorf`

```
          const char *reason = param2text(res);
          errorf(operation->global, "%s:%d: '%s' %s",
                 filename, lineno, option, reaso...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `everything`

```

/* return 0 on everything-is-fine, and non-zero otherwise */
int parseconfig(const char *filename, struct GlobalConfig *global)
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `execpath`

```
#ifdef _WIN32
static FILE *execpath(const char *filename, char **pathp)
{
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `executable`

```
  static char filebuffer[512];
  /* Get the filename of our executable. GetModuleFileName is already declared
   * via inclusions done in setup header...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## F

### `FALSE`

```
  FILE *file = NULL;
  bool usedarg = FALSE;
  int rc = 0;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `FILE`

```
#define MAX_CONFIG_LINE_LENGTH (10*1024*1024)
static bool my_get_line(FILE *fp, struct curlx_dynbuf *, bool *error);

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `FOPEN_READTEXT`

```
        *pathp = filebuffer;
        f = fopen(filebuffer, FOPEN_READTEXT);
        return f;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `fclose`

```
    if(file != stdin)
      fclose(file);
    if(fileerror)
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `fgets`

```
  do {
    /* fgets() returns s on success, and NULL on error or when end of file
       occurs while no characters have been read. */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `filebuffer`

```
{
  static char filebuffer[512];
  /* Get the filename of our executable. GetModuleFileName is already declared
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `fileerror`

```
    struct curlx_dynbuf buf;
    bool fileerror = FALSE;
    curlx_dyn_init(&buf, MAX_CONFIG_LINE_LENGTH);
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `filename`

```
#ifdef _WIN32
static FILE *execpath(const char *filename, char **pathp)
{
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `findfile`

```
#include "tool_helpers.h"
#include "tool_findfile.h"
#include "tool_msgs.h"
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `fine`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `first`

```

      /* line with # in the first non-blank column is a comment! */
      while(*line && ISSPACE(*line))
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `following`

```

          /* to detect mistakes better, see if there is data following */
          line++;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `fopen`

```
        *pathp = filebuffer;
        f = fopen(filebuffer, FOPEN_READTEXT);
        return f;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `for`

```
      char *fullp;
      /* check for .curlrc then _curlrc in the dir of the executable */
      file = execpath(".curlrc", &fullp);
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `fprintf`

```
#ifdef DEBUG_CONFIG
      fprintf(tool_stderr, "GOT: %s\n", option);
#endif
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `free`

```
      if(!file) {
        free(curlrc);
        return 1;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `from`

```
  if(!filename) {
    /* NULL means load .curlrc from homedir! */
    char *curlrc = findfile(".curlrc", CURLRC_DOTSCORE);
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `fullp`

```
    else {
      char *fullp;
      /* check for .curlrc then _curlrc in the dir of the executable */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `functions`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## G

### `GOT`

```
#ifdef DEBUG_CONFIG
      fprintf(tool_stderr, "GOT: %s\n", option);
#endif
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `Get`

```
  static char filebuffer[512];
  /* Get the filename of our executable. GetModuleFileName is already declared
   * via inclusions done in setup header...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `GetModuleFileName`

```
  static char filebuffer[512];
  /* Get the filename of our executable. GetModuleFileName is already declared
   * via inclusions done in setup header...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `GetModuleFileNameA`

```
   */
  unsigned long len = GetModuleFileNameA(0, filebuffer, sizeof(filebuffer));
  if(len > 0 && len < sizeof(filebuffer)) {
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `GlobalConfig`

```
/* return 0 on everything-is-fine, and non-zero otherwise */
int parseconfig(const char *filename, struct GlobalConfig *global)
{
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `get`

```
#include "tool_cfgable.h"
#include "tool_getparam.h"
#include "tool_helpers.h"
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `getparameter`

```
        if(!*param)
          /* do this so getparameter can check for required parameters.
             Otherwise it always thinks there is a paramet...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `given`

```
/*
 * Reads a line from the given file, ensuring is NUL terminated.
 */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `global`

```
/* return 0 on everything-is-fine, and non-zero otherwise */
int parseconfig(const char *filename, struct GlobalConfig *global)
{
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `got`

```
  if(len > 0 && len < sizeof(filebuffer)) {
    /* We got a valid filename - get the directory part */
    char *lastdirchar = strrchr(filebuffer, '\\...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## H

### `handled`

```
 * end of the input string. param must be at least as long as the input
 * string. Returns the pointer after the last handled input character.
 */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `has`

```
        line++;
      /* ... and has ended here */

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `header`

```
  /* Get the filename of our executable. GetModuleFileName is already declared
   * via inclusions done in setup header file. We assume that we are us...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `help`

```
#include "tool_getparam.h"
#include "tool_helpers.h"
#include "tool_findfile.h"
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `here`

```
   * via inclusions done in setup header file. We assume that we are using
   * the ASCII version here.
   */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `homedir`

```
  if(!filename) {
    /* NULL means load .curlrc from homedir! */
    char *curlrc = findfile(".curlrc", CURLRC_DOTSCORE);
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## I

### `ISSEP`

```
   specified with an initial dash! */
#define ISSEP(x,dash) (!dash && (((x) == '=') || ((x) == ':')))

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `ISSPACE`

```
      /* line with # in the first non-blank column is a comment! */
      while(*line && ISSPACE(*line))
        line++;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `Initialise`

```
          if(operation->next) {
            /* Initialise the newly created config */
            config_init(operation->next);
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `ifdef`

```

#ifdef _WIN32
static FILE *execpath(const char *filename, char **pathp)
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `inclusions`

```
  /* Get the filename of our executable. GetModuleFileName is already declared
   * via inclusions done in setup header file. We assume that we are us...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `initial`

```
/* only acknowledge colon or equals as separators if the option was not
   specified with an initial dash! */
#define ISSEP(x,dash) (!dash && (((x) ==...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `input`

```
 * Stops at the first non-backslash-quoted double quote character or the
 * end of the input string. param must be at least as long as the input
 * st...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `int`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `keywords`

```

      /* the option keywords starts here */
      option = line;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `last`

```
    /* We got a valid filename - get the directory part */
    char *lastdirchar = strrchr(filebuffer, '\\');
    if(lastdirchar) {
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `lastdirchar`

```
    /* We got a valid filename - get the directory part */
    char *lastdirchar = strrchr(filebuffer, '\\');
    if(lastdirchar) {
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `least`

```
 * Stops at the first non-backslash-quoted double quote character or the
 * end of the input string. param must be at least as long as the input
 * st...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `len`

```
#ifdef _WIN32
static FILE *execpath(const char *filename, char **pathp)
{
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `letter`

```

      /* default is to output the letter after the backslash */
      switch(out = *line) {
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `line`

```

static const char *unslashquote(const char *line, char *param);

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `lineno`

```
    char *param;
    int lineno = 0;
    bool dashed_option;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `load`

```
  if(!filename) {
    /* NULL means load .curlrc from homedir! */
    char *curlrc = findfile(".curlrc", CURLRC_DOTSCORE);
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `local`

```
      if(*line)
        *line++ = '\0'; /* null-terminate, we have a local copy of the data */

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `long`

```
   */
  unsigned long len = GetModuleFileNameA(0, filebuffer, sizeof(filebuffer));
  if(len > 0 && len < sizeof(filebuffer)) {
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `loop`

```
      case '\0':
        continue; /* this'll break out of the loop */
      case 't':
```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## M

### `MAX_CONFIG_LINE_LENGTH`

```

#define MAX_CONFIG_LINE_LENGTH (10*1024*1024)
static bool my_get_line(FILE *fp, struct curlx_dynbuf *, bool *error);
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `Move`

```

            /* Move onto the new config */
            operation->next->prev = operation;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `malloc`

```
        line++;
        param = malloc(strlen(line) + 1); /* parameter */
        if(!param) {
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `means`

```
  if(!filename) {
    /* NULL means load .curlrc from homedir! */
    char *curlrc = findfile(".curlrc", CURLRC_DOTSCORE);
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `memory`

```
      if(!line) {
        rc = 1; /* out of memory */
        break;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `mistakes`

```

          /* to detect mistakes better, see if there is data following */
          line++;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `msnprintf`

```
        FILE *f;
        msnprintf(lastdirchar, remaining, "%s%s", DIR_CHAR, filename);
        *pathp = filebuffer;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `must`

```
 * Stops at the first non-backslash-quoted double quote character or the
 * end of the input string. param must be at least as long as the input
 * st...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `my_get_line`

```
#define MAX_CONFIG_LINE_LENGTH (10*1024*1024)
static bool my_get_line(FILE *fp, struct curlx_dynbuf *, bool *error);

```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## N

### `NUL`

```

  return NULL;
}
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `NULL`

```

  return NULL;
}
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `new`

```
          if(operation->next) {
            /* Initialise the newly created config */
            config_init(operation->next);
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `newly`

```
          if(operation->next) {
            /* Initialise the newly created config */
            config_init(operation->next);
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `next`

```
        if(operation->url_list && operation->url_list->url) {
          /* Allocate the next config */
          operation->next = malloc(sizeof(struc...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `non`

```

/* return 0 on everything-is-fine, and non-zero otherwise */
int parseconfig(const char *filename, struct GlobalConfig *global)
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `not`

```

/* only acknowledge colon or equals as separators if the option was not
   specified with an initial dash! */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `null`

```
      if(*line)
        *line++ = '\0'; /* null-terminate, we have a local copy of the data */

```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## O

### `OperationConfig`

```
  int rc = 0;
  struct OperationConfig *operation = global->last;
  char *pathalloc = NULL;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `Otherwise`

```
          /* do this so getparameter can check for required parameters.
             Otherwise it always thinks there is a parameter. */
          par...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `occurs`

```
    /* fgets() returns s on success, and NULL on error or when end of file
       occurs while no characters have been read. */
    if(!fgets(buf, siz...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `only`

```

/* only acknowledge colon or equals as separators if the option was not
   specified with an initial dash! */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `onto`

```

            /* Move onto the new config */
            operation->next->prev = operation;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `open`

```
        *pathp = filebuffer;
        f = fopen(filebuffer, FOPEN_READTEXT);
        return f;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `operation`

```
  int rc = 0;
  struct OperationConfig *operation = global->last;
  char *pathalloc = NULL;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `option`

```

/* only acknowledge colon or equals as separators if the option was not
   specified with an initial dash! */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `otherwise`

```

/* return 0 on everything-is-fine, and non-zero otherwise */
int parseconfig(const char *filename, struct GlobalConfig *global)
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `our`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `out`

```
      if(!line) {
        rc = 1; /* out of memory */
        break;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `output`

```
 * Copies the string from line to the buffer at param, unquoting
 * backslash-quoted characters and NUL-terminating the output string.
 * Stops at the...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `own`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## P

### `PARAM`

```
#ifdef DEBUG_CONFIG
      fprintf(tool_stderr, "PARAM: \"%s\"\n",(param ? param : "(null)"));
#endif
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `PARAM_ENGINES_REQUESTED`

```
           res != PARAM_VERSION_INFO_REQUESTED &&
           res != PARAM_ENGINES_REQUESTED) {
          const char *reason = param2text(res);
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `PARAM_GOT_EXTRA_PARAMETER`

```
        /* we passed in a parameter that was not used! */
        res = PARAM_GOT_EXTRA_PARAMETER;

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `PARAM_HELP_REQUESTED`

```
        }
        if(res != PARAM_HELP_REQUESTED &&
           res != PARAM_MANUAL_REQUESTED &&
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `PARAM_MANUAL_REQUESTED`

```
        if(res != PARAM_HELP_REQUESTED &&
           res != PARAM_MANUAL_REQUESTED &&
           res != PARAM_VERSION_INFO_REQUESTED &&
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `PARAM_NEXT_OPERATION`

```

      if(res == PARAM_NEXT_OPERATION) {
        if(operation->url_list && operation->url_list->url) {
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `PARAM_NO_MEM`

```
          else
            res = PARAM_NO_MEM;
        }
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `PARAM_OK`

```

      if(res != PARAM_OK && res != PARAM_NEXT_OPERATION) {
        /* the help request is not really an error */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `PARAM_VERSION_INFO_REQUESTED`

```
           res != PARAM_MANUAL_REQUESTED &&
           res != PARAM_VERSION_INFO_REQUESTED &&
           res != PARAM_ENGINES_REQUESTED) {
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `ParameterError`

```
    while(!rc && my_get_line(file, &buf, &fileerror)) {
      ParameterError res;
      bool alloced_param = FALSE;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `param`

```
#include "tool_cfgable.h"
#include "tool_getparam.h"
#include "tool_helpers.h"
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `param2text`

```
           res != PARAM_ENGINES_REQUESTED) {
          const char *reason = param2text(res);
          errorf(operation->global, "%s:%d: '%s' %s",
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `parameter`

```

      /* the parameter starts here (unless quoted) */
      if(*line == '\"') {
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `parameters`

```
        if(!*param)
          /* do this so getparameter can check for required parameters.
             Otherwise it always thinks there is a paramet...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `parseconfig`

```
/* return 0 on everything-is-fine, and non-zero otherwise */
int parseconfig(const char *filename, struct GlobalConfig *global)
{
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `pass`

```

      /* pass spaces and separator(s) */
      while(*line && (ISSPACE(*line) || ISSEP(*line, dashed_option)))
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `passed`

```
      if(!res && param && *param && !usedarg)
        /* we passed in a parameter that was not used! */
        res = PARAM_GOT_EXTRA_PARAMETER;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `pathalloc`

```
  struct OperationConfig *operation = global->last;
  char *pathalloc = NULL;

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `pathp`

```
#ifdef _WIN32
static FILE *execpath(const char *filename, char **pathp)
{
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `pointer`

```

            /* Set the global config pointer */
            operation->next->global = global;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `prev`

```
            /* Move onto the new config */
            operation->next->prev = operation;
            operation = operation->next;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `printf`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## Q

### `quote`

```

static const char *unslashquote(const char *line, char *param);

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `quoted`

```

      /* the parameter starts here (unless quoted) */
      if(*line == '\"') {
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `quotes`

```
            warnf(operation->global, "This may cause side-effects. "
                  "Consider using double quotes?");
          }
```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## R

### `Reads`

```
/*
 * Reads a line from the given file, ensuring is NUL terminated.
 */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `Returns`

```
 * end of the input string. param must be at least as long as the input
 * string. Returns the pointer after the last handled input character.
 */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `read`

```
  static char filebuffer[512];
  /* Get the filename of our executable. GetModuleFileName is already declared
   * via inclusions done in setup header...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `reading`

```
      *error = TRUE; /* error */
      return FALSE; /* stop reading */
    }
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `really`

```
      if(res != PARAM_OK && res != PARAM_NEXT_OPERATION) {
        /* the help request is not really an error */
        if(!strcmp(filename, "-")) {
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `reason`

```
           res != PARAM_ENGINES_REQUESTED) {
          const char *reason = param2text(res);
          errorf(operation->global, "%s:%d: '%s' %s",
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `remaining`

```
    if(lastdirchar) {
      size_t remaining;
      *lastdirchar = 0;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `request`

```
      if(res != PARAM_OK && res != PARAM_NEXT_OPERATION) {
        /* the help request is not really an error */
        if(!strcmp(filename, "-")) {
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `required`

```
        if(!*param)
          /* do this so getparameter can check for required parameters.
             Otherwise it always thinks there is a paramet...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `res`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `return`

```
        f = fopen(filebuffer, FOPEN_READTEXT);
        return f;
      }
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `returns`

```
  do {
    /* fgets() returns s on success, and NULL on error or when end of file
       occurs while no characters have been read. */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `Set`

```

            /* Set the global config pointer */
            operation->next->global = global;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `Stops`

```
 * backslash-quoted characters and NUL-terminating the output string.
 * Stops at the first non-backslash-quoted double quote character or the
 * end ...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `see`

```

          /* to detect mistakes better, see if there is data following */
          line++;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `separator`

```

/* only acknowledge colon or equals as separators if the option was not
   specified with an initial dash! */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `separators`

```

/* only acknowledge colon or equals as separators if the option was not
   specified with an initial dash! */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `side`

```
                  "whitespace", filename, lineno, option);
            warnf(operation->global, "This may cause side-effects. "
                  "Con...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `size_t`

```
    if(lastdirchar) {
      size_t remaining;
      *lastdirchar = 0;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `sizeof`

```
   */
  unsigned long len = GetModuleFileNameA(0, filebuffer, sizeof(filebuffer));
  if(len > 0 && len < sizeof(filebuffer)) {
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `space`

```
      *lastdirchar = 0;
      /* If we have enough space, build the RC filename */
      remaining = sizeof(filebuffer) - strlen(filebuffer);
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `spaces`

```

      /* pass spaces and separator(s) */
      while(*line && (ISSPACE(*line) || ISSEP(*line, dashed_option)))
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `specified`

```
/* only acknowledge colon or equals as separators if the option was not
   specified with an initial dash! */
#define ISSEP(x,dash) (!dash && (((x) ==...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `starts`

```

      /* the option keywords starts here */
      option = line;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `static`

```

static const char *unslashquote(const char *line, char *param);

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `stdin`

```
    else
      file = stdin;
  }
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `stop`

```
      *error = TRUE; /* error */
      return FALSE; /* stop reading */
    }
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `strchr`

```
    }
  } while(!strchr(buf, '\n'));

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `strcmp`

```
  else {
    if(strcmp(filename, "-"))
      file = fopen(filename, FOPEN_READTEXT);
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `string`

```
/*
 * Copies the string from line to the buffer at param, unquoting
 * backslash-quoted characters and NUL-terminating the output string.
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `strlen`

```
      /* If we have enough space, build the RC filename */
      remaining = sizeof(filebuffer) - strlen(filebuffer);
      if(strlen(filename) < rema...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `strrchr`

```
    /* We got a valid filename - get the directory part */
    char *lastdirchar = strrchr(filebuffer, '\\');
    if(lastdirchar) {
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `struct`

```
#define MAX_CONFIG_LINE_LENGTH (10*1024*1024)
static bool my_get_line(FILE *fp, struct curlx_dynbuf *, bool *error);

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `success`

```
  do {
    /* fgets() returns s on success, and NULL on error or when end of file
       occurs while no characters have been read. */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `switch`

```

      switch(*line) {
      case '#':
```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## T

### `TRUE`

```
      /* the option starts with a dash? */
      dashed_option = option[0]=='-'?TRUE:FALSE;

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `terminate`

```
      if(*line)
        *line++ = '\0'; /* null-terminate, we have a local copy of the data */

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `terminated`

```
/*
 * Reads a line from the given file, ensuring is NUL terminated.
 */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `terminating`

```
 * Copies the string from line to the buffer at param, unquoting
 * backslash-quoted characters and NUL-terminating the output string.
 * Stops at the...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `that`

```
  /* Get the filename of our executable. GetModuleFileName is already declared
   * via inclusions done in setup header file. We assume that we are us...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `then`

```
      char *fullp;
      /* check for .curlrc then _curlrc in the dir of the executable */
      file = execpath(".curlrc", &fullp);
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `there`

```

          /* to detect mistakes better, see if there is data following */
          line++;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `thinks`

```
          /* do this so getparameter can check for required parameters.
             Otherwise it always thinks there is a parameter. */
          par...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `tool_cfgable`

```

#include "tool_cfgable.h"
#include "tool_getparam.h"
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `tool_findfile`

```
#include "tool_helpers.h"
#include "tool_findfile.h"
#include "tool_msgs.h"
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `tool_getparam`

```
#include "tool_cfgable.h"
#include "tool_getparam.h"
#include "tool_helpers.h"
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `tool_helpers`

```
#include "tool_getparam.h"
#include "tool_helpers.h"
#include "tool_findfile.h"
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `tool_msgs`

```
#include "tool_findfile.h"
#include "tool_msgs.h"
#include "tool_parsecfg.h"
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `tool_parsecfg`

```
#include "tool_msgs.h"
#include "tool_parsecfg.h"
#include "dynbuf.h"
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `tool_stderr`

```
#ifdef DEBUG_CONFIG
      fprintf(tool_stderr, "GOT: %s\n", option);
#endif
```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## U

### `Update`

```

            /* Update the last operation pointer */
            global->last = operation->next;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `unless`

```

      /* the parameter starts here (unless quoted) */
      if(*line == '\"') {
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `unquoted`

```
          default:
            warnf(operation->global, "%s:%d: warning: '%s' uses unquoted "
                  "whitespace", filename, lineno, option...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `unquoting`

```
/*
 * Copies the string from line to the buffer at param, unquoting
 * backslash-quoted characters and NUL-terminating the output string.
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `unsigned`

```
   */
  unsigned long len = GetModuleFileNameA(0, filebuffer, sizeof(filebuffer));
  if(len > 0 && len < sizeof(filebuffer)) {
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `unslashquote`

```

static const char *unslashquote(const char *line, char *param);

```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `url_list`

```
      if(res == PARAM_NEXT_OPERATION) {
        if(operation->url_list && operation->url_list->url) {
          /* Allocate the next config */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `used`

```
  FILE *file = NULL;
  bool usedarg = FALSE;
  int rc = 0;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `usedarg`

```
  FILE *file = NULL;
  bool usedarg = FALSE;
  int rc = 0;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `uses`

```
          default:
            warnf(operation->global, "%s:%d: warning: '%s' uses unquoted "
                  "whitespace", filename, lineno, option...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `using`

```
  /* Get the filename of our executable. GetModuleFileName is already declared
   * via inclusions done in setup header file. We assume that we are us...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## V

### `valid`

```
  if(len > 0 && len < sizeof(filebuffer)) {
    /* We got a valid filename - get the directory part */
    char *lastdirchar = strrchr(filebuffer, '\\...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `version`

```
   * via inclusions done in setup header file. We assume that we are using
   * the ASCII version here.
   */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `via`

```
  /* Get the filename of our executable. GetModuleFileName is already declared
   * via inclusions done in setup header file. We assume that we are us...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `void`

```
        alloced_param = TRUE;
        (void)unslashquote(line, param);
      }
```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `Windows`

```
    }
#ifdef _WIN32 /* Windows */
    else {
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `warnf`

```
          default:
            warnf(operation->global, "%s:%d: warning: '%s' uses unquoted "
                  "whitespace", filename, lineno, option...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `warning`

```
          default:
            warnf(operation->global, "%s:%d: warning: '%s' uses unquoted "
                  "whitespace", filename, lineno, option...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `was`

```

/* only acknowledge colon or equals as separators if the option was not
   specified with an initial dash! */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `when`

```
  do {
    /* fgets() returns s on success, and NULL on error or when end of file
       occurs while no characters have been read. */
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `while`

```

    while(!rc && my_get_line(file, &buf, &fileerror)) {
      ParameterError res;
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `whitespace`

```
            warnf(operation->global, "%s:%d: warning: '%s' uses unquoted "
                  "whitespace", filename, lineno, option);
            warn...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `with`

```
/* only acknowledge colon or equals as separators if the option was not
   specified with an initial dash! */
#define ISSEP(x,dash) (!dash && (((x) ==...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_parsecfg_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## Z

### `zero`

```

/* return 0 on everything-is-fine, and non-zero otherwise */
int parseconfig(const char *filename, struct GlobalConfig *global)
```

[↑ Back to docs](tool_parsecfg_c_docs.md)


## _

### `_curlrc`

```
      char *fullp;
      /* check for .curlrc then _curlrc in the dir of the executable */
      file = execpath(".curlrc", &fullp);
```

[↑ Back to docs](tool_parsecfg_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
