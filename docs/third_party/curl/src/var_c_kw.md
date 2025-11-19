# Keywords Index: var.c

**Source:** `third_party/curl/src/var.c`
**Total Keywords:** 314

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](var_c_docs.md)

### `action`

```
    if(*line) {
      /* if there is a default action, we need to copy the name */
      memcpy(buf, name, nlen);
```

[↑ Back to docs](var_c_docs.md)

### `actually`

```
/*
 * Created in a way that is not revealing how variables are actually stored so
 * that we can improve this if we want better performance when manag...
```

[↑ Back to docs](var_c_docs.md)

### `add`

```
      curlx_dyn_reset(out);
      if(curlx_dyn_addn(out, c, len)) {
        err = PARAM_NO_MEM;
```

[↑ Back to docs](var_c_docs.md)

### `added`

```
  char *envp;
  bool added = FALSE;
  const char *input = line;
```

[↑ Back to docs](var_c_docs.md)

### `addvariable`

```
 */
static ParameterError addvariable(struct GlobalConfig *global,
                                  const char *name,
```

[↑ Back to docs](var_c_docs.md)

### `alloc`

```
{
  char *p = malloc(len + 1);
  if(!p)
```

[↑ Back to docs](var_c_docs.md)

### `already`

```
      break;
    /* On entry, this is known to be a colon already. In subsequent laps, it
       is also known to be a colon since that is part of the...
```

[↑ Back to docs](var_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](var_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](var_c_docs.md)

### `apply`

```
          if(funcp) {
            /* apply the list of functions on the value */
            size_t flen = clp - funcp;
```

[↑ Back to docs](var_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](var_c_docs.md)

### `assign`

```
    if(!*line && !ge) {
      /* no assign, no variable, fail */
      errorf(global, "Variable '%s' import fail, not set", name);
```

[↑ Back to docs](var_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](var_c_docs.md)


## B

### `Bad`

```
  if(!nlen || (nlen >= MAX_VAR_LEN)) {
    warnf(global, "Bad variable name length (%zd), skipping", nlen);
    return PARAM_OK;
```

[↑ Back to docs](var_c_docs.md)

### `b64`

```
#define FUNC_URL_LEN (sizeof(FUNC_URL) - 1)
#define FUNC_B64 "b64"
#define FUNC_B64_LEN (sizeof(FUNC_B64) - 1)
```

[↑ Back to docs](var_c_docs.md)

### `backslash`

```
    if((envp > line) && envp[-1] == '\\') {
      /* preceding backslash, we want this verbatim */

```

[↑ Back to docs](var_c_docs.md)

### `bad`

```
      if(!nlen || (nlen >= sizeof(name))) {
        warnf(global, "bad variable name length '%s'", input);
        /* insert the text as-is since this...
```

[↑ Back to docs](var_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](var_c_docs.md)

### `because`

```
  if(import) {
    /* this does not use curl_getenv() because we want "" support for blank
       content */
```

[↑ Back to docs](var_c_docs.md)

### `better`

```
 * Created in a way that is not revealing how variables are actually stored so
 * that we can improve this if we want better performance when managing...
```

[↑ Back to docs](var_c_docs.md)

### `blank`

```
  if(import) {
    /* this does not use curl_getenv() because we want "" support for blank
       content */
```

[↑ Back to docs](var_c_docs.md)

### `bool`

```
{
  bool alloc = FALSE;
  ParameterError err = PARAM_OK;
```

[↑ Back to docs](var_c_docs.md)

### `braces`

```
      if(!clp) {
        /* uneven braces */
        warnf(global, "missing close '}}' in '%s'", input);
```

[↑ Back to docs](var_c_docs.md)

### `break`

```
      /* end of functions */
      break;
    /* On entry, this is known to be a colon already. In subsequent laps, it
```

[↑ Back to docs](var_c_docs.md)

### `buf`

```
#include "tool_parsecfg.h"
#include "dynbuf.h"
#include "curl_base64.h"
```

[↑ Back to docs](var_c_docs.md)

### `buffer`

```

        /* copy the name to separate buffer */
        memcpy(name, envp, nlen);
```

[↑ Back to docs](var_c_docs.md)

### `byte`

```
          if(value && vlen > 0) {
            /* A variable might contain null bytes. Such bytes cannot be shown
               using normal means, th...
```

[↑ Back to docs](var_c_docs.md)

### `bytes`

```
          if(value && vlen > 0) {
            /* A variable might contain null bytes. Such bytes cannot be shown
               using normal means, th...
```

[↑ Back to docs](var_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](var_c_docs.md)

### `CRLF`

```
      if(clen) {
        /* skip leading white space, including CRLF */
        while(*c && ISSPACE(*c)) {
```

[↑ Back to docs](var_c_docs.md)

### `CURLcode`

```
        size_t elen;
        CURLcode result = curlx_base64_encode(c, clen, &enc, &elen);
        if(result) {
```

[↑ Back to docs](var_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](var_c_docs.md)

### `Created`

```
/*
 * Created in a way that is not revealing how variables are actually stored so
 * that we can improve this if we want better performance when manag...
```

[↑ Back to docs](var_c_docs.md)

### `calloc`

```

  p = calloc(1, sizeof(struct var) + nlen);
  if(p) {
```

[↑ Back to docs](var_c_docs.md)

### `can`

```
          if(value && vlen > 0) {
            /* A variable might contain null bytes. Such bytes cannot be shown
               using normal means, th...
```

[↑ Back to docs](var_c_docs.md)

### `cannot`

```
          if(value && vlen > 0) {
            /* A variable might contain null bytes. Such bytes cannot be shown
               using normal means, th...
```

[↑ Back to docs](var_c_docs.md)

### `case`

```
    err = file2memory(&content, &clen, file);
    /* in case of out of memory, this should fail the entire operation */
    contalloc = TRUE;
```

[↑ Back to docs](var_c_docs.md)

### `char`

```

static char *Memdup(const char *data, size_t len)
{
```

[↑ Back to docs](var_c_docs.md)

### `check`

```
       is also known to be a colon since that is part of the FUNCMATCH()
       checks */
    f++;
```

[↑ Back to docs](var_c_docs.md)

### `checks`

```
       is also known to be a colon since that is part of the FUNCMATCH()
       checks */
    f++;
```

[↑ Back to docs](var_c_docs.md)

### `clen`

```
                              char *c, /* content */
                              size_t clen, /* content length */
                              cha...
```

[↑ Back to docs](var_c_docs.md)

### `close`

```
        /* uneven braces */
        warnf(global, "missing close '}}' in '%s'", input);
        break;
```

[↑ Back to docs](var_c_docs.md)

### `clp`

```
      char *funcp;
      char *clp = strstr(envp, "}}");
      size_t prefix;
```

[↑ Back to docs](var_c_docs.md)

### `colon`

```
      break;
    /* On entry, this is known to be a colon already. In subsequent laps, it
       is also known to be a colon since that is part of the...
```

[↑ Back to docs](var_c_docs.md)

### `const`

```

static char *Memdup(const char *data, size_t len)
{
```

[↑ Back to docs](var_c_docs.md)

### `contain`

```
          if(value && vlen > 0) {
            /* A variable might contain null bytes. Such bytes cannot be shown
               using normal means, th...
```

[↑ Back to docs](var_c_docs.md)

### `contains`

```
            if(nb) {
              errorf(global, "variable contains null byte");
              return PARAM_EXPAND_ERROR;
```

[↑ Back to docs](var_c_docs.md)

### `contalloc`

```
                                  size_t clen,
                                  bool contalloc)
{
```

[↑ Back to docs](var_c_docs.md)

### `content`

```
    list = list->next;
    free((char *)t->content);
    free(t);
```

[↑ Back to docs](var_c_docs.md)

### `continue`

```

      /* output '{{' then continue from here */
      result = curlx_dyn_addn(out, "{{", 2);
```

[↑ Back to docs](var_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](var_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](var_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](var_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](var_c_docs.md)

### `curl_base64`

```
#include "dynbuf.h"
#include "curl_base64.h"
#include "tool_paramhlp.h"
```

[↑ Back to docs](var_c_docs.md)

### `curl_easy_escape`

```
      if(clen) {
        char *enc = curl_easy_escape(NULL, c, (int)clen);
        if(!enc) {
```

[↑ Back to docs](var_c_docs.md)

### `curl_free`

```
          err = PARAM_NO_MEM;
        curl_free(enc);
        if(err)
```

[↑ Back to docs](var_c_docs.md)

### `curl_getenv`

```
  if(import) {
    /* this does not use curl_getenv() because we want "" support for blank
       content */
```

[↑ Back to docs](var_c_docs.md)

### `curlx`

```
/* use our own printf() functions */
#include "curlx.h"

```

[↑ Back to docs](var_c_docs.md)

### `curlx_base64_encode`

```
        size_t elen;
        CURLcode result = curlx_base64_encode(c, clen, &enc, &elen);
        if(result) {
```

[↑ Back to docs](var_c_docs.md)

### `curlx_dyn_add`

```
      curlx_dyn_reset(out);
      if(curlx_dyn_addn(out, c, len)) {
        err = PARAM_NO_MEM;
```

[↑ Back to docs](var_c_docs.md)

### `curlx_dyn_addn`

```
      curlx_dyn_reset(out);
      if(curlx_dyn_addn(out, c, len)) {
        err = PARAM_NO_MEM;
```

[↑ Back to docs](var_c_docs.md)

### `curlx_dyn_free`

```
  if(err)
    curlx_dyn_free(out);
  return err;
```

[↑ Back to docs](var_c_docs.md)

### `curlx_dyn_init`

```
  *replaced = FALSE;
  curlx_dyn_init(out, MAX_EXPAND_CONTENT);
  do {
```

[↑ Back to docs](var_c_docs.md)

### `curlx_dyn_len`

```

    clen = curlx_dyn_len(out);
    c = Memdup(curlx_dyn_ptr(out), clen);
```

[↑ Back to docs](var_c_docs.md)

### `curlx_dyn_ptr`

```
    clen = curlx_dyn_len(out);
    c = Memdup(curlx_dyn_ptr(out), clen);
    if(!c) {
```

[↑ Back to docs](var_c_docs.md)

### `curlx_dyn_reset`

```
      /* put it in the output */
      curlx_dyn_reset(out);
      if(curlx_dyn_addn(out, c, len)) {
```

[↑ Back to docs](var_c_docs.md)

### `curlx_dynbuf`

```
                              size_t flen, /* function string length */
                              struct curlx_dynbuf *out)
{
```

[↑ Back to docs](var_c_docs.md)


## D

### `DEBUGASSERT`

```
  const struct var *check = varcontent(global, name, nlen);
  DEBUGASSERT(nlen);
  if(check)
```

[↑ Back to docs](var_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](var_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](var_c_docs.md)

### `data`

```

static char *Memdup(const char *data, size_t len)
{
```

[↑ Back to docs](var_c_docs.md)

### `default`

```
    if(*line) {
      /* if there is a default action, we need to copy the name */
      memcpy(buf, name, nlen);
```

[↑ Back to docs](var_c_docs.md)

### `define`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](var_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](var_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](var_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](var_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](var_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](var_c_docs.md)

### `does`

```
  if(import) {
    /* this does not use curl_getenv() because we want "" support for blank
       content */
```

[↑ Back to docs](var_c_docs.md)

### `dynbuf`

```
#include "tool_parsecfg.h"
#include "dynbuf.h"
#include "curl_base64.h"
```

[↑ Back to docs](var_c_docs.md)


## E

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](var_c_docs.md)

### `ENDOFFUNC`

```

#define ENDOFFUNC(x) (((x) == '}') || ((x) == ':'))
#define FUNCMATCH(ptr,name,len)                         \
```

[↑ Back to docs](var_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](var_c_docs.md)

### `elen`

```
        char *enc;
        size_t elen;
        CURLcode result = curlx_base64_encode(c, clen, &enc, &elen);
```

[↑ Back to docs](var_c_docs.md)

### `else`

```
    }
    else if(FUNCMATCH(f, FUNC_JSON, FUNC_JSON_LEN)) {
      f += FUNC_JSON_LEN;
```

[↑ Back to docs](var_c_docs.md)

### `enc`

```
      if(clen) {
        char *enc = curl_easy_escape(NULL, c, (int)clen);
        if(!enc) {
```

[↑ Back to docs](var_c_docs.md)

### `end`

```

  /* The functions are independent and runs left to right */
  while(*f && !err) {
```

[↑ Back to docs](var_c_docs.md)

### `ends`

```

      /* if there is a function, it ends the name with a colon */
      funcp = memchr(envp, ':', clp - envp);
```

[↑ Back to docs](var_c_docs.md)

### `entire`

```
    err = file2memory(&content, &clen, file);
    /* in case of out of memory, this should fail the entire operation */
    contalloc = TRUE;
```

[↑ Back to docs](var_c_docs.md)

### `entry`

```
      break;
    /* On entry, this is known to be a colon already. In subsequent laps, it
       is also known to be a colon since that is part of the...
```

[↑ Back to docs](var_c_docs.md)

### `env`

```
  CURLcode result;
  char *envp;
  bool added = FALSE;
```

[↑ Back to docs](var_c_docs.md)

### `envp`

```
  CURLcode result;
  char *envp;
  bool added = FALSE;
```

[↑ Back to docs](var_c_docs.md)

### `err`

```
  bool alloc = FALSE;
  ParameterError err = PARAM_OK;
  const char *finput = f;
```

[↑ Back to docs](var_c_docs.md)

### `error`

```
      /* unsupported function */
      errorf(global, "unknown variable function in '%.*s'",
             (int)flen, finput);
```

[↑ Back to docs](var_c_docs.md)

### `errorf`

```
      /* unsupported function */
      errorf(global, "unknown variable function in '%.*s'",
             (int)flen, finput);
```

[↑ Back to docs](var_c_docs.md)

### `everything`

```

/* free everything */
void varcleanup(struct GlobalConfig *global)
```

[↑ Back to docs](var_c_docs.md)

### `exact`

```
    line++;
    /* this is the exact content */
    content = (char *)line;
```

[↑ Back to docs](var_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](var_c_docs.md)


## F

### `FALSE`

```
{
  bool alloc = FALSE;
  ParameterError err = PARAM_OK;
```

[↑ Back to docs](var_c_docs.md)

### `FILE`

```
    /* read from file or stdin */
    FILE *file;
    bool use_stdin;
```

[↑ Back to docs](var_c_docs.md)

### `FUNCMATCH`

```
#define ENDOFFUNC(x) (((x) == '}') || ((x) == ':'))
#define FUNCMATCH(ptr,name,len)                         \
  (!strncmp(ptr, name, len) && ENDOFFUNC...
```

[↑ Back to docs](var_c_docs.md)

### `FUNC_B64`

```
#define FUNC_URL_LEN (sizeof(FUNC_URL) - 1)
#define FUNC_B64 "b64"
#define FUNC_B64_LEN (sizeof(FUNC_B64) - 1)
```

[↑ Back to docs](var_c_docs.md)

### `FUNC_B64_LEN`

```
#define FUNC_B64 "b64"
#define FUNC_B64_LEN (sizeof(FUNC_B64) - 1)

```

[↑ Back to docs](var_c_docs.md)

### `FUNC_JSON`

```
#define FUNC_TRIM_LEN (sizeof(FUNC_TRIM) - 1)
#define FUNC_JSON "json"
#define FUNC_JSON_LEN (sizeof(FUNC_JSON) - 1)
```

[↑ Back to docs](var_c_docs.md)

### `FUNC_JSON_LEN`

```
#define FUNC_JSON "json"
#define FUNC_JSON_LEN (sizeof(FUNC_JSON) - 1)
#define FUNC_URL "url"
```

[↑ Back to docs](var_c_docs.md)

### `FUNC_TRIM`

```

#define FUNC_TRIM "trim"
#define FUNC_TRIM_LEN (sizeof(FUNC_TRIM) - 1)
```

[↑ Back to docs](var_c_docs.md)

### `FUNC_TRIM_LEN`

```
#define FUNC_TRIM "trim"
#define FUNC_TRIM_LEN (sizeof(FUNC_TRIM) - 1)
#define FUNC_JSON "json"
```

[↑ Back to docs](var_c_docs.md)

### `FUNC_URL`

```
#define FUNC_JSON_LEN (sizeof(FUNC_JSON) - 1)
#define FUNC_URL "url"
#define FUNC_URL_LEN (sizeof(FUNC_URL) - 1)
```

[↑ Back to docs](var_c_docs.md)

### `FUNC_URL_LEN`

```
#define FUNC_URL "url"
#define FUNC_URL_LEN (sizeof(FUNC_URL) - 1)
#define FUNC_B64 "b64"
```

[↑ Back to docs](var_c_docs.md)

### `Failed`

```
      if(!file) {
        errorf(global, "Failed to open %s", line);
        return PARAM_READ_ERROR;
```

[↑ Back to docs](var_c_docs.md)

### `fail`

```
    if(!*line && !ge) {
      /* no assign, no variable, fail */
      errorf(global, "Variable '%s' import fail, not set", name);
```

[↑ Back to docs](var_c_docs.md)

### `fclose`

```
    if(!use_stdin)
      fclose(file);
    if(err)
```

[↑ Back to docs](var_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](var_c_docs.md)

### `file2memory`

```
    }
    err = file2memory(&content, &clen, file);
    /* in case of out of memory, this should fail the entire operation */
```

[↑ Back to docs](var_c_docs.md)

### `finput`

```
  ParameterError err = PARAM_OK;
  const char *finput = f;

```

[↑ Back to docs](var_c_docs.md)

### `flen`

```
                              char *f, /* functions */
                              size_t flen, /* function string length */
                       ...
```

[↑ Back to docs](var_c_docs.md)

### `fopen`

```
    else {
      file = fopen(line, "rb");
      if(!file) {
```

[↑ Back to docs](var_c_docs.md)

### `for`

```
        /* verify that the name looks sensible */
        for(i = 0; (i < nlen) &&
              (ISALNUM(name[i]) || (name[i] == '_')); i++);
```

[↑ Back to docs](var_c_docs.md)

### `free`

```

/* free everything */
void varcleanup(struct GlobalConfig *global)
```

[↑ Back to docs](var_c_docs.md)

### `from`

```

      /* output '{{' then continue from here */
      result = curlx_dyn_addn(out, "{{", 2);
```

[↑ Back to docs](var_c_docs.md)

### `funcp`

```
      size_t i;
      char *funcp;
      char *clp = strstr(envp, "}}");
```

[↑ Back to docs](var_c_docs.md)

### `function`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](var_c_docs.md)

### `functions`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](var_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](var_c_docs.md)


## G

### `GlobalConfig`

```
/* free everything */
void varcleanup(struct GlobalConfig *global)
{
```

[↑ Back to docs](var_c_docs.md)

### `getenv`

```
  if(import) {
    /* this does not use curl_getenv() because we want "" support for blank
       content */
```

[↑ Back to docs](var_c_docs.md)

### `global`

```
/* free everything */
void varcleanup(struct GlobalConfig *global)
{
```

[↑ Back to docs](var_c_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](var_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](var_c_docs.md)

### `here`

```

      /* output '{{' then continue from here */
      result = curlx_dyn_addn(out, "{{", 2);
```

[↑ Back to docs](var_c_docs.md)

### `how`

```
          if(value && vlen > 0) {
            /* A variable might contain null bytes. Such bytes cannot be shown
               using normal means, th...
```

[↑ Back to docs](var_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](var_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](var_c_docs.md)


## I

### `ISALNUM`

```
        for(i = 0; (i < nlen) &&
              (ISALNUM(name[i]) || (name[i] == '_')); i++);
        if(i != nlen) {
```

[↑ Back to docs](var_c_docs.md)

### `ISSPACE`

```
        /* skip leading white space, including CRLF */
        while(*c && ISSPACE(*c)) {
          c++;
```

[↑ Back to docs](var_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](var_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](var_c_docs.md)

### `import`

```
  ParameterError err = PARAM_OK;
  bool import = FALSE;
  char *ge = NULL;
```

[↑ Back to docs](var_c_docs.md)

### `improve`

```
 * Created in a way that is not revealing how variables are actually stored so
 * that we can improve this if we want better performance when managing...
```

[↑ Back to docs](var_c_docs.md)

### `in`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](var_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](var_c_docs.md)

### `including`

```
      if(clen) {
        /* skip leading white space, including CRLF */
        while(*c && ISSPACE(*c)) {
```

[↑ Back to docs](var_c_docs.md)

### `independent`

```

  /* The functions are independent and runs left to right */
  while(*f && !err) {
```

[↑ Back to docs](var_c_docs.md)

### `input`

```
  ParameterError err = PARAM_OK;
  const char *finput = f;

```

[↑ Back to docs](var_c_docs.md)

### `insert`

```

      /* insert the text up to this point, minus the backslash */
      result = curlx_dyn_addn(out, line, envp - line - 1);
```

[↑ Back to docs](var_c_docs.md)

### `int`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](var_c_docs.md)


## J

### `json`

```
#include "tool_paramhlp.h"
#include "tool_writeout_json.h"
#include "var.h"
```

[↑ Back to docs](var_c_docs.md)

### `jsonquoted`

```
      if(clen) {
        if(jsonquoted(c, clen, out, FALSE)) {
          err = PARAM_NO_MEM;
```

[↑ Back to docs](var_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](var_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](var_c_docs.md)

### `known`

```
      break;
    /* On entry, this is known to be a colon already. In subsequent laps, it
       is also known to be a colon since that is part of the...
```

[↑ Back to docs](var_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](var_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](var_c_docs.md)

### `laps`

```
      break;
    /* On entry, this is known to be a colon already. In subsequent laps, it
       is also known to be a colon since that is part of the...
```

[↑ Back to docs](var_c_docs.md)

### `later`

```
 * that we can improve this if we want better performance when managing many
 * at a later point.
 */
```

[↑ Back to docs](var_c_docs.md)

### `leading`

```
      if(clen) {
        /* skip leading white space, including CRLF */
        while(*c && ISSPACE(*c)) {
```

[↑ Back to docs](var_c_docs.md)

### `left`

```

  /* The functions are independent and runs left to right */
  while(*f && !err) {
```

[↑ Back to docs](var_c_docs.md)

### `len`

```
#define MAX_EXPAND_CONTENT 10000000
#define MAX_VAR_LEN 128 /* max length of a name */

```

[↑ Back to docs](var_c_docs.md)

### `length`

```
#define MAX_EXPAND_CONTENT 10000000
#define MAX_VAR_LEN 128 /* max length of a name */

```

[↑ Back to docs](var_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](var_c_docs.md)

### `line`

```
ParameterError varexpand(struct GlobalConfig *global,
                         const char *line, struct curlx_dynbuf *out,
                         bo...
```

[↑ Back to docs](var_c_docs.md)

### `list`

```
{
  struct var *list = global->variables;
  while(list) {
```

[↑ Back to docs](var_c_docs.md)

### `looks`

```

        /* verify that the name looks sensible */
        for(i = 0; (i < nlen) &&
```

[↑ Back to docs](var_c_docs.md)


## M

### `MAX_EXPAND_CONTENT`

```

#define MAX_EXPAND_CONTENT 10000000
#define MAX_VAR_LEN 128 /* max length of a name */
```

[↑ Back to docs](var_c_docs.md)

### `MAX_VAR_LEN`

```
#define MAX_EXPAND_CONTENT 10000000
#define MAX_VAR_LEN 128 /* max length of a name */

```

[↑ Back to docs](var_c_docs.md)

### `Memdup`

```

static char *Memdup(const char *data, size_t len)
{
```

[↑ Back to docs](var_c_docs.md)

### `malloc`

```
{
  char *p = malloc(len + 1);
  if(!p)
```

[↑ Back to docs](var_c_docs.md)

### `managing`

```
 * Created in a way that is not revealing how variables are actually stored so
 * that we can improve this if we want better performance when managing...
```

[↑ Back to docs](var_c_docs.md)

### `many`

```
 * Created in a way that is not revealing how variables are actually stored so
 * that we can improve this if we want better performance when managing...
```

[↑ Back to docs](var_c_docs.md)

### `max`

```
#define MAX_EXPAND_CONTENT 10000000
#define MAX_VAR_LEN 128 /* max length of a name */

```

[↑ Back to docs](var_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](var_c_docs.md)

### `means`

```
            /* A variable might contain null bytes. Such bytes cannot be shown
               using normal means, this is an error. */
            cha...
```

[↑ Back to docs](var_c_docs.md)

### `memchr`

```
      /* if there is a function, it ends the name with a colon */
      funcp = memchr(envp, ':', clp - envp);
      if(funcp)
```

[↑ Back to docs](var_c_docs.md)

### `memcpy`

```
  if(len)
    memcpy(p, data, len);
  p[len] = 0;
```

[↑ Back to docs](var_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](var_c_docs.md)

### `memory`

```
    }
    err = file2memory(&content, &clen, file);
    /* in case of out of memory, this should fail the entire operation */
```

[↑ Back to docs](var_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](var_c_docs.md)

### `might`

```
          if(value && vlen > 0) {
            /* A variable might contain null bytes. Such bytes cannot be shown
               using normal means, th...
```

[↑ Back to docs](var_c_docs.md)

### `minus`

```

      /* insert the text up to this point, minus the backslash */
      result = curlx_dyn_addn(out, line, envp - line - 1);
```

[↑ Back to docs](var_c_docs.md)

### `missing`

```
        /* uneven braces */
        warnf(global, "missing close '}}' in '%s'", input);
        break;
```

[↑ Back to docs](var_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](var_c_docs.md)

### `move`

```
      prefix = 2;
      envp += 2; /* move over the {{ */

```

[↑ Back to docs](var_c_docs.md)


## N

### `NULL`

```
  if(!p)
    return NULL;
  if(len)
```

[↑ Back to docs](var_c_docs.md)

### `name`

```
#define MAX_EXPAND_CONTENT 10000000
#define MAX_VAR_LEN 128 /* max length of a name */

```

[↑ Back to docs](var_c_docs.md)

### `need`

```
    if(*line) {
      /* if there is a default action, we need to copy the name */
      memcpy(buf, name, nlen);
```

[↑ Back to docs](var_c_docs.md)

### `next`

```
    struct var *t = list;
    list = list->next;
    free((char *)t->content);
```

[↑ Back to docs](var_c_docs.md)

### `nlen`

```
static const struct var *varcontent(struct GlobalConfig *global,
                                    const char *name, size_t nlen)
{
```

[↑ Back to docs](var_c_docs.md)

### `normal`

```
            /* A variable might contain null bytes. Such bytes cannot be shown
               using normal means, this is an error. */
            cha...
```

[↑ Back to docs](var_c_docs.md)

### `not`

```
        warnf(global, "bad variable name length '%s'", input);
        /* insert the text as-is since this is not an env variable */
        result = ...
```

[↑ Back to docs](var_c_docs.md)

### `notef`

```
  if(check)
    notef(global, "Overwriting variable '%s'", check->name);

```

[↑ Back to docs](var_c_docs.md)

### `null`

```
          if(value && vlen > 0) {
            /* A variable might contain null bytes. Such bytes cannot be shown
               using normal means, th...
```

[↑ Back to docs](var_c_docs.md)


## O

### `Overwriting`

```
  if(check)
    notef(global, "Overwriting variable '%s'", check->name);

```

[↑ Back to docs](var_c_docs.md)

### `open`

```
    else {
      file = fopen(line, "rb");
      if(!file) {
```

[↑ Back to docs](var_c_docs.md)

### `operation`

```
    err = file2memory(&content, &clen, file);
    /* in case of out of memory, this should fail the entire operation */
    contalloc = TRUE;
```

[↑ Back to docs](var_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](var_c_docs.md)

### `our`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](var_c_docs.md)

### `out`

```
#include "tool_paramhlp.h"
#include "tool_writeout_json.h"
#include "var.h"
```

[↑ Back to docs](var_c_docs.md)

### `output`

```
      }
      /* put it in the output */
      curlx_dyn_reset(out);
```

[↑ Back to docs](var_c_docs.md)

### `over`

```
      prefix = 2;
      envp += 2; /* move over the {{ */

```

[↑ Back to docs](var_c_docs.md)

### `own`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](var_c_docs.md)


## P

### `PARAM_EXPAND_ERROR`

```
             (int)flen, finput);
      err = PARAM_EXPAND_ERROR;
      break;
```

[↑ Back to docs](var_c_docs.md)

### `PARAM_NO_MEM`

```
      if(curlx_dyn_addn(out, c, len)) {
        err = PARAM_NO_MEM;
        break;
```

[↑ Back to docs](var_c_docs.md)

### `PARAM_OK`

```
  bool alloc = FALSE;
  ParameterError err = PARAM_OK;
  const char *finput = f;
```

[↑ Back to docs](var_c_docs.md)

### `PARAM_READ_ERROR`

```
        errorf(global, "Failed to open %s", line);
        return PARAM_READ_ERROR;
      }
```

[↑ Back to docs](var_c_docs.md)

### `ParameterError`

```

static ParameterError varfunc(struct GlobalConfig *global,
                              char *c, /* content */
```

[↑ Back to docs](var_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](var_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](var_c_docs.md)

### `performance`

```
 * Created in a way that is not revealing how variables are actually stored so
 * that we can improve this if we want better performance when managing...
```

[↑ Back to docs](var_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](var_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](var_c_docs.md)

### `point`

```

      /* insert the text up to this point, minus the backslash */
      result = curlx_dyn_addn(out, line, envp - line - 1);
```

[↑ Back to docs](var_c_docs.md)

### `preceding`

```
    if((envp > line) && envp[-1] == '\\') {
      /* preceding backslash, we want this verbatim */

```

[↑ Back to docs](var_c_docs.md)

### `prefix`

```
      char *clp = strstr(envp, "}}");
      size_t prefix;

```

[↑ Back to docs](var_c_docs.md)

### `printf`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](var_c_docs.md)

### `ptr`

```
#define ENDOFFUNC(x) (((x) == '}') || ((x) == ':'))
#define FUNCMATCH(ptr,name,len)                         \
  (!strncmp(ptr, name, len) && ENDOFFUNC...
```

[↑ Back to docs](var_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](var_c_docs.md)

### `put`

```
  ParameterError err = PARAM_OK;
  const char *finput = f;

```

[↑ Back to docs](var_c_docs.md)


## R

### `read`

```
      break;
    /* On entry, this is known to be a colon already. In subsequent laps, it
       is also known to be a colon since that is part of the...
```

[↑ Back to docs](var_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](var_c_docs.md)

### `replaced`

```
                         const char *line, struct curlx_dynbuf *out,
                         bool *replaced)
{
```

[↑ Back to docs](var_c_docs.md)

### `result`

```
        size_t elen;
        CURLcode result = curlx_base64_encode(c, clen, &enc, &elen);
        if(result) {
```

[↑ Back to docs](var_c_docs.md)

### `return`

```
  if(!p)
    return NULL;
  if(len)
```

[↑ Back to docs](var_c_docs.md)

### `revealing`

```
/*
 * Created in a way that is not revealing how variables are actually stored so
 * that we can improve this if we want better performance when manag...
```

[↑ Back to docs](var_c_docs.md)

### `right`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](var_c_docs.md)

### `runs`

```

  /* The functions are independent and runs left to right */
  while(*f && !err) {
```

[↑ Back to docs](var_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](var_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](var_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](var_c_docs.md)

### `Such`

```
          if(value && vlen > 0) {
            /* A variable might contain null bytes. Such bytes cannot be shown
               using normal means, th...
```

[↑ Back to docs](var_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](var_c_docs.md)

### `sensible`

```

        /* verify that the name looks sensible */
        for(i = 0; (i < nlen) &&
```

[↑ Back to docs](var_c_docs.md)

### `separate`

```

        /* copy the name to separate buffer */
        memcpy(name, envp, nlen);
```

[↑ Back to docs](var_c_docs.md)

### `set`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](var_c_docs.md)

### `setvariable`

```

ParameterError setvariable(struct GlobalConfig *global,
                           const char *input)
```

[↑ Back to docs](var_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](var_c_docs.md)

### `shown`

```
          if(value && vlen > 0) {
            /* A variable might contain null bytes. Such bytes cannot be shown
               using normal means, th...
```

[↑ Back to docs](var_c_docs.md)

### `since`

```
    /* On entry, this is known to be a colon already. In subsequent laps, it
       is also known to be a colon since that is part of the FUNCMATCH()
...
```

[↑ Back to docs](var_c_docs.md)

### `size_t`

```

static char *Memdup(const char *data, size_t len)
{
```

[↑ Back to docs](var_c_docs.md)

### `sizeof`

```
#define FUNC_TRIM "trim"
#define FUNC_TRIM_LEN (sizeof(FUNC_TRIM) - 1)
#define FUNC_JSON "json"
```

[↑ Back to docs](var_c_docs.md)

### `skip`

```
      if(clen) {
        /* skip leading white space, including CRLF */
        while(*c && ISSPACE(*c)) {
```

[↑ Back to docs](var_c_docs.md)

### `skipping`

```
  if(!nlen || (nlen >= MAX_VAR_LEN)) {
    warnf(global, "Bad variable name length (%zd), skipping", nlen);
    return PARAM_OK;
```

[↑ Back to docs](var_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](var_c_docs.md)

### `space`

```
      if(clen) {
        /* skip leading white space, including CRLF */
        while(*c && ISSPACE(*c)) {
```

[↑ Back to docs](var_c_docs.md)

### `static`

```

static char *Memdup(const char *data, size_t len)
{
```

[↑ Back to docs](var_c_docs.md)

### `stdin`

```
  else if(*line == '@') {
    /* read from file or stdin */
    FILE *file;
```

[↑ Back to docs](var_c_docs.md)

### `stored`

```
/*
 * Created in a way that is not revealing how variables are actually stored so
 * that we can improve this if we want better performance when manag...
```

[↑ Back to docs](var_c_docs.md)

### `strcmp`

```
    line++;
    use_stdin = !strcmp(line, "-");
    if(use_stdin)
```

[↑ Back to docs](var_c_docs.md)

### `string`

```
                              char *f, /* functions */
                              size_t flen, /* function string length */
                       ...
```

[↑ Back to docs](var_c_docs.md)

### `strlen`

```
  while(list) {
    if((strlen(list->name) == nlen) &&
       !strncmp(name, list->name, nlen)) {
```

[↑ Back to docs](var_c_docs.md)

### `strncmp`

```
    if((strlen(list->name) == nlen) &&
       !strncmp(name, list->name, nlen)) {
      return list;
```

[↑ Back to docs](var_c_docs.md)

### `strstr`

```
  do {
    envp = strstr(line, "{{");
    if((envp > line) && envp[-1] == '\\') {
```

[↑ Back to docs](var_c_docs.md)

### `struct`

```
/* free everything */
void varcleanup(struct GlobalConfig *global)
{
```

[↑ Back to docs](var_c_docs.md)

### `subsequent`

```
      break;
    /* On entry, this is known to be a colon already. In subsequent laps, it
       is also known to be a colon since that is part of the...
```

[↑ Back to docs](var_c_docs.md)

### `suffix`

```
  if(added && *line) {
    /* add the "suffix" as well */
    result = curlx_dyn_add(out, line);
```

[↑ Back to docs](var_c_docs.md)

### `support`

```
    else {
      /* unsupported function */
      errorf(global, "unknown variable function in '%.*s'",
```

[↑ Back to docs](var_c_docs.md)

### `syntax`

```
  else {
    warnf(global, "Bad --variable syntax, skipping: %s", input);
    return PARAM_OK;
```

[↑ Back to docs](var_c_docs.md)


## T

### `TRUE`

```
    }
    alloc = TRUE;
  }
```

[↑ Back to docs](var_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](var_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](var_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](var_c_docs.md)

### `text`

```

      /* insert the text up to this point, minus the backslash */
      result = curlx_dyn_addn(out, line, envp - line - 1);
```

[↑ Back to docs](var_c_docs.md)

### `that`

```
    /* On entry, this is known to be a colon already. In subsequent laps, it
       is also known to be a colon since that is part of the FUNCMATCH()
...
```

[↑ Back to docs](var_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](var_c_docs.md)

### `then`

```

      /* output '{{' then continue from here */
      result = curlx_dyn_addn(out, "{{", 2);
```

[↑ Back to docs](var_c_docs.md)

### `there`

```

      /* if there is a function, it ends the name with a colon */
      funcp = memchr(envp, ':', clp - envp);
```

[↑ Back to docs](var_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](var_c_docs.md)

### `tool_cfgable`

```

#include "tool_cfgable.h"
#include "tool_getparam.h"
```

[↑ Back to docs](var_c_docs.md)

### `tool_findfile`

```
#include "tool_helpers.h"
#include "tool_findfile.h"
#include "tool_msgs.h"
```

[↑ Back to docs](var_c_docs.md)

### `tool_getparam`

```
#include "tool_cfgable.h"
#include "tool_getparam.h"
#include "tool_helpers.h"
```

[↑ Back to docs](var_c_docs.md)

### `tool_helpers`

```
#include "tool_getparam.h"
#include "tool_helpers.h"
#include "tool_findfile.h"
```

[↑ Back to docs](var_c_docs.md)

### `tool_msgs`

```
#include "tool_findfile.h"
#include "tool_msgs.h"
#include "tool_parsecfg.h"
```

[↑ Back to docs](var_c_docs.md)

### `tool_paramhlp`

```
#include "curl_base64.h"
#include "tool_paramhlp.h"
#include "tool_writeout_json.h"
```

[↑ Back to docs](var_c_docs.md)

### `tool_parsecfg`

```
#include "tool_msgs.h"
#include "tool_parsecfg.h"
#include "dynbuf.h"
```

[↑ Back to docs](var_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](var_c_docs.md)

### `tool_writeout_json`

```
#include "tool_paramhlp.h"
#include "tool_writeout_json.h"
#include "var.h"
```

[↑ Back to docs](var_c_docs.md)

### `trim`

```

#define FUNC_TRIM "trim"
#define FUNC_TRIM_LEN (sizeof(FUNC_TRIM) - 1)
```

[↑ Back to docs](var_c_docs.md)

### `true`

```

          added = true;
        }
```

[↑ Back to docs](var_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](var_c_docs.md)

### `uneven`

```
      if(!clp) {
        /* uneven braces */
        warnf(global, "missing close '}}' in '%s'", input);
```

[↑ Back to docs](var_c_docs.md)

### `unknown`

```
      /* unsupported function */
      errorf(global, "unknown variable function in '%.*s'",
             (int)flen, finput);
```

[↑ Back to docs](var_c_docs.md)

### `unsupported`

```
    else {
      /* unsupported function */
      errorf(global, "unknown variable function in '%.*s'",
```

[↑ Back to docs](var_c_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](var_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](var_c_docs.md)

### `use_stdin`

```
    FILE *file;
    bool use_stdin;
    line++;
```

[↑ Back to docs](var_c_docs.md)

### `using`

```
            /* A variable might contain null bytes. Such bytes cannot be shown
               using normal means, this is an error. */
            cha...
```

[↑ Back to docs](var_c_docs.md)


## V

### `Variable`

```
      /* no assign, no variable, fail */
      errorf(global, "Variable '%s' import fail, not set", name);
      return PARAM_EXPAND_ERROR;
```

[↑ Back to docs](var_c_docs.md)

### `value`

```
        else {
          char *value;
          size_t vlen = 0;
```

[↑ Back to docs](var_c_docs.md)

### `var`

```
#include "tool_writeout_json.h"
#include "var.h"

```

[↑ Back to docs](var_c_docs.md)

### `varcleanup`

```
/* free everything */
void varcleanup(struct GlobalConfig *global)
{
```

[↑ Back to docs](var_c_docs.md)

### `varcontent`

```

static const struct var *varcontent(struct GlobalConfig *global,
                                    const char *name, size_t nlen)
```

[↑ Back to docs](var_c_docs.md)

### `varexpand`

```

ParameterError varexpand(struct GlobalConfig *global,
                         const char *line, struct curlx_dynbuf *out,
```

[↑ Back to docs](var_c_docs.md)

### `varfunc`

```

static ParameterError varfunc(struct GlobalConfig *global,
                              char *c, /* content */
```

[↑ Back to docs](var_c_docs.md)

### `variable`

```
{
  struct var *list = global->variables;
  while(list) {
```

[↑ Back to docs](var_c_docs.md)

### `variables`

```
{
  struct var *list = global->variables;
  while(list) {
```

[↑ Back to docs](var_c_docs.md)

### `verbatim`

```
    if((envp > line) && envp[-1] == '\\') {
      /* preceding backslash, we want this verbatim */

```

[↑ Back to docs](var_c_docs.md)

### `verify`

```

        /* verify that the name looks sensible */
        for(i = 0; (i < nlen) &&
```

[↑ Back to docs](var_c_docs.md)

### `vlen`

```
          char *value;
          size_t vlen = 0;
          struct curlx_dynbuf buf;
```

[↑ Back to docs](var_c_docs.md)

### `void`

```
/* free everything */
void varcleanup(struct GlobalConfig *global)
{
```

[↑ Back to docs](var_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](var_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](var_c_docs.md)

### `want`

```
    if((envp > line) && envp[-1] == '\\') {
      /* preceding backslash, we want this verbatim */

```

[↑ Back to docs](var_c_docs.md)

### `warnf`

```
        /* uneven braces */
        warnf(global, "missing close '}}' in '%s'", input);
        break;
```

[↑ Back to docs](var_c_docs.md)

### `way`

```
/*
 * Created in a way that is not revealing how variables are actually stored so
 * that we can improve this if we want better performance when manag...
```

[↑ Back to docs](var_c_docs.md)

### `well`

```
  if(added && *line) {
    /* add the "suffix" as well */
    result = curlx_dyn_add(out, line);
```

[↑ Back to docs](var_c_docs.md)

### `when`

```
 * Created in a way that is not revealing how variables are actually stored so
 * that we can improve this if we want better performance when managing...
```

[↑ Back to docs](var_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](var_c_docs.md)

### `while`

```
  struct var *list = global->variables;
  while(list) {
    struct var *t = list;
```

[↑ Back to docs](var_c_docs.md)

### `white`

```
      if(clen) {
        /* skip leading white space, including CRLF */
        while(*c && ISSPACE(*c)) {
```

[↑ Back to docs](var_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](var_c_docs.md)

### `with`

```

      /* if there is a function, it ends the name with a colon */
      funcp = memchr(envp, ':', clp - envp);
```

[↑ Back to docs](var_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](var_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](var_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
