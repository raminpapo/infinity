# Keywords Index: tool_cb_hdr.c

**Source:** `third_party/curl/src/tool_cb_hdr.c`
**Total Keywords:** 449

---


## A

### `ALLOCATED`

```
/*
 * Copies a filename part and returns an ALLOCATED data buffer.
 */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `about`

```
    if((response/100 != 2) && (response/100 != 3))
      /* only care about etag and content-disposition headers in 2xx and 3xx
         responses */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `absolute`

```
 * sequence that adds a hyperlink to the displayed text. This makes
 * the absolute URL of the redirect clickable in supported terminals,
 * which cou...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `additionally`

```
     * curl options --remote-name (-O) and --remote-header-name (-J) have
     * been simultaneously given and additionally server returns an HTTP
   ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `adds`

```
 * Treat the Location: header specially, by writing a special escape
 * sequence that adds a hyperlink to the displayed text. This makes
 * the absolu...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `all`

```
#define BOLD "\x1b[1m"
/* Switch off bold by setting "all attributes off" since the explicit
   bold-off code (21) is not supported everywhere - like ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `alloc_filename`

```
          outs->fopened = FALSE;
          outs->alloc_filename = TRUE;
          hdrcbdata->honor_cd_filename = FALSE; /* done now! */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `allow`

```

  /* in case we built debug enabled, we allow an environment variable
   * named CURL_TESTDIR to prefix the given filename to put it into a
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `always`

```
 * which could not happen otherwise for relative URLs. The Location:
 * header is supposed to always be absolute so this theoretically
 * should not b...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `aprintf`

```
          if(per->config->output_dir) {
            outs->filename = aprintf("%s/%s", per->config->output_dir,
                                     fi...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `attributes`

```
#define BOLD "\x1b[1m"
/* Switch off bold by setting "all attributes off" since the explicit
   bold-off code (21) is not supported everywhere - like ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## B

### `BOLD`

```
#ifdef _WIN32
#define BOLD "\x1b[1m"
#define BOLDOFF "\x1b[22m"
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `BOLDOFF`

```
#define BOLD "\x1b[1m"
#define BOLDOFF "\x1b[22m"
#else
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `backslash`

```

  /* If the filename contains a backslash, only use filename portion. The idea
     is that even systems that do not handle backslashes as path separ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `backslashes`

```
  /* If the filename contains a backslash, only use filename portion. The idea
     is that even systems that do not handle backslashes as path separa...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `base`

```

  /* The original URL to use as a base for a relative redirect URL */
  if(curl_easy_getinfo(curl, CURLINFO_EFFECTIVE_URL, &locurl))
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `been`

```
     * curl options --remote-name (-O) and --remote-header-name (-J) have
     * been simultaneously given and additionally server returns an HTTP
   ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `body`

```
#ifdef _WIN32
  /* Discard incomplete UTF-8 sequence buffered from body */
  if(outs->utf8seq[0])
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `bold`

```
#define BOLD "\x1b[1m"
/* Switch off bold by setting "all attributes off" since the explicit
   bold-off code (21) is not supported everywhere - like ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `break`

```
        if(p > end - 9)
          break;

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `buffer`

```
#ifdef _WIN32
  /* Discard incomplete UTF-8 sequence buffered from body */
  if(outs->utf8seq[0])
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `buffered`

```
#ifdef _WIN32
  /* Discard incomplete UTF-8 sequence buffered from body */
  if(outs->utf8seq[0])
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `bugs`

```
    /* Skip formatting for old versions of VTE <= 0.48.1 (Mar 2017) since some
       of those versions have formatting bugs. (#10428) */
    if(0 < v...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `built`

```

  /* in case we built debug enabled, we allow an environment variable
   * named CURL_TESTDIR to prefix the given filename to put it into a
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `CURL`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `CURLINFO_EFFECTIVE_URL`

```
  /* The original URL to use as a base for a relative redirect URL */
  if(curl_easy_getinfo(curl, CURLINFO_EFFECTIVE_URL, &locurl))
    goto locout;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `CURLINFO_REDIRECT_URL`

```
                           FILE *stream) {
  /* This would so simple if CURLINFO_REDIRECT_URL were available here */
  CURLU *u = NULL;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `CURLINFO_RESPONSE_CODE`

```
    long response = 0;
    curl_easy_getinfo(per->curl, CURLINFO_RESPONSE_CODE, &response);

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `CURLINFO_SCHEME`

```

  curl_easy_getinfo(per->curl, CURLINFO_SCHEME, &scheme);
  scheme = proto_token(scheme);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `CURLOPT_HEADERFUNCTION`

```
/*
** callback for CURLOPT_HEADERFUNCTION
*/
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `CURLU`

```
  /* This would so simple if CURLINFO_REDIRECT_URL were available here */
  CURLU *u = NULL;
  char *copyloc = NULL, *locurl = NULL, *scheme = NULL, *...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `CURLUPART_SCHEME`

```

  if(curl_url_get(u, CURLUPART_SCHEME, &scheme, 0))
    goto locout;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `CURLUPART_URL`

```
    goto locout;
  if(curl_url_set(u, CURLUPART_URL, locurl, 0))
    goto locout;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `CURLU_NO_DEFAULT_PORT`

```

  if(curl_url_get(u, CURLUPART_URL, &finalurl, CURLU_NO_DEFAULT_PORT))
    goto locout;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `CURL_MAX_HTTP_HEADER`

```
#ifdef DEBUGBUILD
  if(size * nmemb > (size_t)CURL_MAX_HTTP_HEADER) {
    warnf(per->config->global, "Header data exceeds single call write limit");
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `CURL_TESTDIR`

```
  /* in case we built debug enabled, we allow an environment variable
   * named CURL_TESTDIR to prefix the given filename to put it into a
   * speci...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `CURL_WRITEFUNC_ERROR`

```
  if(!per->config)
    return CURL_WRITEFUNC_ERROR;

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `Content`

```
     * been simultaneously given and additionally server returns an HTTP
     * Content-Disposition header specifying a filename property.
     */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `Copies`

```
/*
 * Copies a filename part and returns an ALLOCATED data buffer.
 */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `Create`

```

  /* Create a NUL-terminated and whitespace-stripped copy of Location: */
  copyloc = malloc(llen + 1);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `Curl_safefree`

```
    if(!*p) {
      Curl_safefree(copy);
      return NULL;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `call`

```
/*
** callback for CURLOPT_HEADERFUNCTION
*/
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `callback`

```
/*
** callback for CURLOPT_HEADERFUNCTION
*/
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `can`

```
          /*
           * Truncate the etag save stream, it can have an existing etag value.
           */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `care`

```
    if((response/100 != 2) && (response/100 != 3))
      /* only care about etag and content-disposition headers in 2xx and 3xx
         responses */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `case`

```

#include "strcase.h"
#ifdef HAVE_UNISTD_H
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `char`

```

static char *parse_filename(const char *ptr, size_t len);

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `characters`

```

  /* Strip the trailing end-of-line characters, normally "\r\n" */
  while(llen && (loc[llen-1] == '\n' || loc[llen-1] == '\r'))
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `checkprefix`

```
            /* match only header that start with etag (case insensitive) */
            checkprefix("etag:", str)) {
      const char *etag_h = &str[5...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `clickable`

```
 * sequence that adds a hyperlink to the displayed text. This makes
 * the absolute URL of the redirect clickable in supported terminals,
 * which cou...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `clone`

```
      Curl_safefree(copy);
      copy = strdup(buffer); /* clone the buffer, we do not use the libcurl
                                aprintf() or si...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `code`

```
/* Switch off bold by setting "all attributes off" since the explicit
   bold-off code (21) is not supported everywhere - like in the mac
   Terminal....
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `config`

```

  if(!per->config)
    return CURL_WRITEFUNC_ERROR;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `const`

```

static char *parse_filename(const char *ptr, size_t len);

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `contains`

```

  /* if the filename contains a path, only use filename portion */
  q = strrchr(p, '/');
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `content`

```
    if((response/100 != 2) && (response/100 != 3))
      /* only care about etag and content-disposition headers in 2xx and 3xx
         responses */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `continue`

```
          if((p < end) && *p)
            continue;
          else
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `convenience`

```
     is that even systems that do not handle backslashes as path separators
     probably want the path removed for convenience. */
  q = strrchr(p, '...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `copyloc`

```
  CURLU *u = NULL;
  char *copyloc = NULL, *locurl = NULL, *scheme = NULL, *finalurl = NULL;
  const char *loc = location;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `could`

```
 * the absolute URL of the redirect clickable in supported terminals,
 * which could not happen otherwise for relative URLs. The Location:
 * header i...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `curl_easy_getinfo`

```

  curl_easy_getinfo(per->curl, CURLINFO_SCHEME, &scheme);
  scheme = proto_token(scheme);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `curl_free`

```
                                function */
      curl_free(tdir);
    }
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `curl_getenv`

```
  {
    char *tdir = curl_getenv("CURL_TESTDIR");
    if(tdir) {
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `curl_strnequal`

```
#else
      if(curl_strnequal("Location", ptr, namelen)) {
        write_linked_location(per->curl, &value[1], cb - namelen - 1,
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `curl_url`

```
  /* CURLU makes it easy to handle the relative URL case */
  u = curl_url();
  if(!u)
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `curl_url_cleanup`

```
    curl_free(scheme);
    curl_url_cleanup(u);
    free(copyloc);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `curl_url_get`

```

  if(curl_url_get(u, CURLUPART_URL, &finalurl, CURLU_NO_DEFAULT_PORT))
    goto locout;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `curl_url_set`

```
    goto locout;
  if(curl_url_set(u, CURLUPART_URL, locurl, 0))
    goto locout;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `curlx`

```
/* use our own printf() functions */
#include "curlx.h"

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## D

### `DEBUGBUILD`

```

#ifdef DEBUGBUILD
  if(size * nmemb > (size_t)CURL_MAX_HTTP_HEADER) {
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `Discard`

```
#ifdef _WIN32
  /* Discard incomplete UTF-8 sequence buffered from body */
  if(outs->utf8seq[0])
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `Disposition`

```
     * been simultaneously given and additionally server returns an HTTP
     * Content-Disposition header specifying a filename property.
     */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `data`

```

size_t tool_header_cb(char *ptr, size_t size, size_t nmemb, void *userdata)
{
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `debug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `define`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `defined`

```

#if defined(_WIN32) || defined(MSDOS)
  {
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `directory`

```
   * named CURL_TESTDIR to prefix the given filename to put it into a
   * specific directory
   */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `displayed`

```
 * Treat the Location: header specially, by writing a special escape
 * sequence that adds a hyperlink to the displayed text. This makes
 * the absolu...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `disposition`

```
    if((response/100 != 2) && (response/100 != 3))
      /* only care about etag and content-disposition headers in 2xx and 3xx
         responses */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `does`

```

  /* make sure the filename does not end in \r or \n */
  q = strchr(p, '\r');
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `done`

```
          outs->alloc_filename = TRUE;
          hdrcbdata->honor_cd_filename = FALSE; /* done now! */
          if(!tool_create_output_file(outs, per...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `dump`

```
  /*
   * Write header data when curl option --dump-header (-D) is given.
   */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## E

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `earlier`

```
      return rc;
    /* flush the stream to send off what we got earlier */
    if(fflush(heads->stream)) {
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `easy`

```

  curl_easy_getinfo(per->curl, CURLINFO_SCHEME, &scheme);
  scheme = proto_token(scheme);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `else`

```
#define BOLDOFF "\x1b[22m"
#else
#define BOLD "\x1b[1m"
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `enabled`

```

  /* in case we built debug enabled, we allow an environment variable
   * named CURL_TESTDIR to prefix the given filename to put it into a
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `encoded`

```
      /* look for the 'filename=' parameter
         (encoded filenames (*=) are not supported) */
      for(;;) {
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `end`

```
#include <unistd.h>
#endif

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `endif`

```
#include <unistd.h>
#endif

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `environment`

```

  /* in case we built debug enabled, we allow an environment variable
   * named CURL_TESTDIR to prefix the given filename to put it into a
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `eot`

```
      const char *etag_h = &str[5];
      const char *eot = end - 1;
      if(*eot == '\n') {
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `error`

```
    if(fflush(heads->stream)) {
      errorf(per->config->global, "Failed writing headers to %s",
             per->config->headerfile);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `errorf`

```
    if(fflush(heads->stream)) {
      errorf(per->config->global, "Failed writing headers to %s",
             per->config->headerfile);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `escape`

```
#define BOLDOFF "\x1b[0m"
/* OSC 8 hyperlink escape sequence */
#define LINK "\x1b]8;;"
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `etag`

```
  struct OutStruct *heads = &per->heads;
  struct OutStruct *etag_save = &per->etag_save;
  const char *str = ptr;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `etag_h`

```
            checkprefix("etag:", str)) {
      const char *etag_h = &str[5];
      const char *eot = end - 1;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `etag_length`

```
        if(eot >= etag_h) {
          size_t etag_length = eot - etag_h + 1;
          /*
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `etag_save`

```
  struct OutStruct *heads = &per->heads;
  struct OutStruct *etag_save = &per->etag_save;
  const char *str = ptr;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `etag_save_file`

```
     */
    else if(per->config->etag_save_file && etag_save->stream &&
            /* match only header that start with etag (case insensitive) */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `even`

```
  /* If the filename contains a backslash, only use filename portion. The idea
     is that even systems that do not handle backslashes as path separa...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `everywhere`

```
/* Switch off bold by setting "all attributes off" since the explicit
   bold-off code (21) is not supported everywhere - like in the mac
   Terminal....
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `exceeds`

```
  if(size * nmemb > (size_t)CURL_MAX_HTTP_HEADER) {
    warnf(per->config->global, "Header data exceeds single call write limit");
    return CURL_WRI...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `existing`

```
          /*
           * Truncate the etag save stream, it can have an existing etag value.
           */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `explicit`

```
#define BOLD "\x1b[1m"
/* Switch off bold by setting "all attributes off" since the explicit
   bold-off code (21) is not supported everywhere - like ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## F

### `FALSE`

```
          outs->s_isreg = TRUE;
          outs->fopened = FALSE;
          outs->alloc_filename = TRUE;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `FILE`

```
static void write_linked_location(CURL *curl, const char *location,
    size_t loclen, FILE *stream);
#endif
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `Failed`

```
    if(fflush(heads->stream)) {
      errorf(per->config->global, "Failed writing headers to %s",
             per->config->headerfile);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `fflush`

```
    /* flush the stream to send off what we got earlier */
    if(fflush(heads->stream)) {
      errorf(per->config->global, "Failed writing headers t...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `filename`

```

static char *parse_filename(const char *ptr, size_t len);

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `filenames`

```
      /* look for the 'filename=' parameter
         (encoded filenames (*=) are not supported) */
      for(;;) {
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `fileno`

```
#ifdef HAVE_FTRUNCATE
          if(ftruncate(fileno(etag_save->stream), 0)) {
            return CURL_WRITEFUNC_ERROR;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `finalurl`

```
  CURLU *u = NULL;
  char *copyloc = NULL, *locurl = NULL, *scheme = NULL, *finalurl = NULL;
  const char *loc = location;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `find`

```
        if(memcmp(p, "filename=", 9)) {
          /* no match, find next parameter */
          while((p < end) && *p && (*p != ';'))
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `flush`

```
      return rc;
    /* flush the stream to send off what we got earlier */
    if(fflush(heads->stream)) {
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `fopened`

```
          outs->s_isreg = TRUE;
          outs->fopened = FALSE;
          outs->alloc_filename = TRUE;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `for`

```
/*
** callback for CURLOPT_HEADERFUNCTION
*/
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `formatting`

```
    long vvn = strtol(vver, NULL, 10);
    /* Skip formatting for old versions of VTE <= 0.48.1 (Mar 2017) since some
       of those versions have fo...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `fprintf`

```
      size_t namelen = value - ptr;
      fprintf(outs->stream, BOLD "%.*s" BOLDOFF ":", (int)namelen, ptr);
#ifndef LINK
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `fputc`

```
          /* terminate with newline */
          fputc('\n', etag_save->stream);
          (void)fflush(etag_save->stream);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `free`

```
            /* indication of problem, get out! */
            free(filename);
            return CURL_WRITEFUNC_ERROR;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `from`

```
#ifdef _WIN32
  /* Discard incomplete UTF-8 sequence buffered from body */
  if(outs->utf8seq[0])
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `fseek`

```
#else
          if(fseek(etag_save->stream, 0, SEEK_SET)) {
            return CURL_WRITEFUNC_ERROR;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `ftp`

```
     !strcmp("https", scheme) ||
     !strcmp("ftp", scheme) ||
     !strcmp("ftps", scheme)) {
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `ftps`

```
     !strcmp("ftp", scheme) ||
     !strcmp("ftps", scheme)) {
    fprintf(stream, "%.*s" LINK "%s" LINKST "%.*s" LINKOFF,
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `ftruncate`

```
#ifdef HAVE_FTRUNCATE
          if(ftruncate(fileno(etag_save->stream), 0)) {
            return CURL_WRITEFUNC_ERROR;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `function`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `functions`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `fwrite`

```
  if(per->config->headerfile && heads->stream) {
    size_t rc = fwrite(ptr, size, nmemb, heads->stream);
    if(rc != cb)
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## G

### `get`

```

  curl_easy_getinfo(per->curl, CURLINFO_SCHEME, &scheme);
  scheme = proto_token(scheme);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `getenv`

```
  {
    char *tdir = curl_getenv("CURL_TESTDIR");
    if(tdir) {
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `given`

```
  /*
   * Write header data when curl option --dump-header (-D) is given.
   */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `global`

```
  if(size * nmemb > (size_t)CURL_MAX_HTTP_HEADER) {
    warnf(per->config->global, "Header data exceeds single call write limit");
    return CURL_WRI...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `got`

```
      return rc;
    /* flush the stream to send off what we got earlier */
    if(fflush(heads->stream)) {
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `goto`

```
    if(0 < vvn && vvn <= 4801)
      goto locout;
  }
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## H

### `HAVE_FTRUNCATE`

```
           */
#ifdef HAVE_FTRUNCATE
          if(ftruncate(fileno(etag_save->stream), 0)) {
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `HAVE_UNISTD_H`

```
#include "strcase.h"
#ifdef HAVE_UNISTD_H
#include <unistd.h>
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `HTTP`

```
#ifdef DEBUGBUILD
  if(size * nmemb > (size_t)CURL_MAX_HTTP_HEADER) {
    warnf(per->config->global, "Header data exceeds single call write limit");
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `HdrCbData`

```
  struct per_transfer *per = userdata;
  struct HdrCbData *hdrcbdata = &per->hdrcbdata;
  struct OutStruct *outs = &per->outs;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `Header`

```
  if(size * nmemb > (size_t)CURL_MAX_HTTP_HEADER) {
    warnf(per->config->global, "Header data exceeds single call write limit");
    return CURL_WRI...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `handle`

```
    else
      /* not "handled", just show it */
      fwrite(ptr, cb, 1, outs->stream);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `handled`

```
    else
      /* not "handled", just show it */
      fwrite(ptr, cb, 1, outs->stream);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `happen`

```
 * the absolute URL of the redirect clickable in supported terminals,
 * which could not happen otherwise for relative URLs. The Location:
 * header i...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `hdrcbdata`

```
  struct per_transfer *per = userdata;
  struct HdrCbData *hdrcbdata = &per->hdrcbdata;
  struct OutStruct *outs = &per->outs;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `header`

```

size_t tool_header_cb(char *ptr, size_t size, size_t nmemb, void *userdata)
{
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `headerfile`

```

  if(per->config->headerfile && heads->stream) {
    size_t rc = fwrite(ptr, size, nmemb, heads->stream);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `headers`

```
    if(fflush(heads->stream)) {
      errorf(per->config->global, "Failed writing headers to %s",
             per->config->headerfile);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `heads`

```
  struct OutStruct *outs = &per->outs;
  struct OutStruct *heads = &per->heads;
  struct OutStruct *etag_save = &per->etag_save;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `here`

```
/* Switch off bold by setting "all attributes off" since the explicit
   bold-off code (21) is not supported everywhere - like in the mac
   Terminal....
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `honor_cd_filename`

```

    else if(hdrcbdata->honor_cd_filename &&
            (cb > 20) && checkprefix("Content-disposition:", str)) {
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `hyperlink`

```
#define BOLDOFF "\x1b[0m"
/* OSC 8 hyperlink escape sequence */
#define LINK "\x1b]8;;"
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## I

### `ISALPHA`

```

        while((p < end) && *p && !ISALPHA(*p))
          p++;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `ISBLANK`

```
      if(*eot == '\n') {
        while(ISBLANK(*etag_h) && (etag_h < eot))
          etag_h++;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `ISSPACE`

```
          etag_h++;
        while(ISSPACE(*eot))
          eot--;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `idea`

```

  /* If the filename contains a backslash, only use filename portion. The idea
     is that even systems that do not handle backslashes as path separ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `ifdef`

```
#include "strcase.h"
#ifdef HAVE_UNISTD_H
#include <unistd.h>
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `ifndef`

```
      fprintf(outs->stream, BOLD "%.*s" BOLDOFF ":", (int)namelen, ptr);
#ifndef LINK
      fwrite(&value[1], cb - namelen - 1, 1, outs->stream);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `implementation`

```

  /* simple implementation of strndup() */
  copy = malloc(len + 1);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `incomplete`

```
#ifdef _WIN32
  /* Discard incomplete UTF-8 sequence buffered from body */
  if(outs->utf8seq[0])
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `indication`

```
          if(outs->stream) {
            /* indication of problem, get out! */
            free(filename);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `insensitive`

```
    else if(per->config->etag_save_file && etag_save->stream &&
            /* match only header that start with etag (case insensitive) */
          ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `int`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `into`

```
  /* in case we built debug enabled, we allow an environment variable
   * named CURL_TESTDIR to prefix the given filename to put it into a
   * speci...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `is_cd_filename`

```

          outs->is_cd_filename = TRUE;
          outs->s_isreg = TRUE;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `isatty`

```

    if(hdrcbdata->global->isatty &&
#ifdef _WIN32
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## J

### `just`

```
    else
      /* not "handled", just show it */
      fwrite(ptr, cb, 1, outs->stream);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `LINK`

```
/* OSC 8 hyperlink escape sequence */
#define LINK "\x1b]8;;"
#define LINKST "\x1b\\"
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `LINKOFF`

```
#define LINKST "\x1b\\"
#define LINKOFF LINK LINKST
#endif
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `LINKST`

```
#define LINK "\x1b]8;;"
#define LINKST "\x1b\\"
#define LINKOFF LINK LINKST
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `Location`

```
#else
      if(curl_strnequal("Location", ptr, namelen)) {
        write_linked_location(per->curl, &value[1], cb - namelen - 1,
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `large`

```
    if(tdir) {
      char buffer[512]; /* suitably large */
      msnprintf(buffer, sizeof(buffer), "%s/%s", tdir, copy);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `leading`

```

  /* Strip leading whitespace of the redirect URL */
  while(llen && (*loc == ' ' || *loc == '\t')) {
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `len`

```

static char *parse_filename(const char *ptr, size_t len);

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `letter`

```

  /* scan for the end letter and stop there */
  q = strchr(p, stop);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `libcurl`

```
      Curl_safefree(copy);
      copy = strdup(buffer); /* clone the buffer, we do not use the libcurl
                                aprintf() or si...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `like`

```
/* Switch off bold by setting "all attributes off" since the explicit
   bold-off code (21) is not supported everywhere - like in the mac
   Terminal....
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `limit`

```
  if(size * nmemb > (size_t)CURL_MAX_HTTP_HEADER) {
    warnf(per->config->global, "Header data exceeds single call write limit");
    return CURL_WRI...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `line`

```
          fwrite(etag_h, size, etag_length, etag_save->stream);
          /* terminate with newline */
          fputc('\n', etag_save->stream);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `linkify`

```

  /* Not a "safe" URL: do not linkify it */

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `llen`

```
  const char *loc = location;
  size_t llen = loclen;
  int space_skipped = 0;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `loc`

```
#ifdef LINK
static void write_linked_location(CURL *curl, const char *location,
    size_t loclen, FILE *stream);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `location`

```
#ifdef LINK
static void write_linked_location(CURL *curl, const char *location,
    size_t loclen, FILE *stream);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `locdone`

```
            (int)loclen - space_skipped, loc);
    goto locdone;
  }
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `loclen`

```
static void write_linked_location(CURL *curl, const char *location,
    size_t loclen, FILE *stream);
#endif
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `locout`

```
    if(0 < vvn && vvn <= 4801)
      goto locout;
  }
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `locurl`

```
  CURLU *u = NULL;
  char *copyloc = NULL, *locurl = NULL, *scheme = NULL, *finalurl = NULL;
  const char *loc = location;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `long`

```
  if((scheme == proto_http || scheme == proto_https)) {
    long response = 0;
    curl_easy_getinfo(per->curl, CURLINFO_RESPONSE_CODE, &response);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `look`

```

      /* look for the 'filename=' parameter
         (encoded filenames (*=) are not supported) */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## M

### `MSDOS`

```

#if defined(_WIN32) || defined(MSDOS)
  {
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `Mar`

```
    long vvn = strtol(vver, NULL, 10);
    /* Skip formatting for old versions of VTE <= 0.48.1 (Mar 2017) since some
       of those versions have fo...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `mac`

```
/* Switch off bold by setting "all attributes off" since the explicit
   bold-off code (21) is not supported everywhere - like in the mac
   Terminal....
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `make`

```

  /* make sure the filename does not end in \r or \n */
  q = strchr(p, '\r');
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `makes`

```
 * Treat the Location: header specially, by writing a special escape
 * sequence that adds a hyperlink to the displayed text. This makes
 * the absolu...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `malloc`

```
  /* simple implementation of strndup() */
  copy = malloc(len + 1);
  if(!copy)
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `match`

```
    else if(per->config->etag_save_file && etag_save->stream &&
            /* match only header that start with etag (case insensitive) */
          ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `memchr`

```
  if(hdrcbdata->config->writeout) {
    char *value = memchr(ptr, ':', cb);
    if(value) {
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `memcmp`

```

        if(memcmp(p, "filename=", 9)) {
          /* no match, find next parameter */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `memcpy`

```
    return NULL;
  memcpy(copy, ptr, len);
  copy[len] = '\0';
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `memmove`

```
  if(copy != p)
    memmove(copy, p, strlen(p) + 1);

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `memory`

```
                                aprintf() or similar since we want to use the
                                same memory code as the "real" parse_fil...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `memset`

```
  if(outs->utf8seq[0])
    memset(outs->utf8seq, 0, sizeof(outs->utf8seq));
#endif
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `msnprintf`

```
      char buffer[512]; /* suitably large */
      msnprintf(buffer, sizeof(buffer), "%s/%s", tdir, copy);
      Curl_safefree(copy);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## N

### `NUL`

```
  const char *end = (char *)ptr + cb;
  const char *scheme = NULL;

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `NULL`

```
  const char *end = (char *)ptr + cb;
  const char *scheme = NULL;

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `Not`

```

  /* Not a "safe" URL: do not linkify it */

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `name`

```

static char *parse_filename(const char *ptr, size_t len);

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `named`

```
  /* in case we built debug enabled, we allow an environment variable
   * named CURL_TESTDIR to prefix the given filename to put it into a
   * speci...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `namelen`

```
    if(value) {
      size_t namelen = value - ptr;
      fprintf(outs->stream, BOLD "%.*s" BOLDOFF ":", (int)namelen, ptr);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `needed`

```
 * header is supposed to always be absolute so this theoretically
 * should not be needed but the real world returns plenty of relative
 * URLs here.
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `newline`

```
          fwrite(etag_h, size, etag_length, etag_save->stream);
          /* terminate with newline */
          fputc('\n', etag_save->stream);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `next`

```
        if(memcmp(p, "filename=", 9)) {
          /* no match, find next parameter */
          while((p < end) && *p && (*p != ';'))
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `nmemb`

```

size_t tool_header_cb(char *ptr, size_t size, size_t nmemb, void *userdata)
{
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `normal`

```

  /* Strip the trailing end-of-line characters, normally "\r\n" */
  while(llen && (loc[llen-1] == '\n' || loc[llen-1] == '\r'))
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `normally`

```

  /* Strip the trailing end-of-line characters, normally "\r\n" */
  while(llen && (loc[llen-1] == '\n' || loc[llen-1] == '\r'))
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `not`

```
/* Switch off bold by setting "all attributes off" since the explicit
   bold-off code (21) is not supported everywhere - like in the mac
   Terminal....
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `now`

```
          outs->alloc_filename = TRUE;
          hdrcbdata->honor_cd_filename = FALSE; /* done now! */
          if(!tool_create_output_file(outs, per...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `num_headers`

```
      if(per->was_last_header_empty)
        per->num_headers = 0;
      per->was_last_header_empty = FALSE;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## O

### `OSC`

```
#define BOLDOFF "\x1b[0m"
/* OSC 8 hyperlink escape sequence */
#define LINK "\x1b]8;;"
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `OutStruct`

```
  struct HdrCbData *hdrcbdata = &per->hdrcbdata;
  struct OutStruct *outs = &per->outs;
  struct OutStruct *heads = &per->heads;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `off`

```
#define BOLD "\x1b[1m"
/* Switch off bold by setting "all attributes off" since the explicit
   bold-off code (21) is not supported everywhere - like ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `old`

```
#define BOLD "\x1b[1m"
/* Switch off bold by setting "all attributes off" since the explicit
   bold-off code (21) is not supported everywhere - like ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `only`

```
    if((response/100 != 2) && (response/100 != 3))
      /* only care about etag and content-disposition headers in 2xx and 3xx
         responses */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `option`

```
  /*
   * Write header data when curl option --dump-header (-D) is given.
   */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `options`

```
     * This callback sets the filename where output shall be written when
     * curl options --remote-name (-O) and --remote-header-name (-J) have
  ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `original`

```

  /* The original URL to use as a base for a relative redirect URL */
  if(curl_easy_getinfo(curl, CURLINFO_EFFECTIVE_URL, &locurl))
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `otherwise`

```
 * the absolute URL of the redirect clickable in supported terminals,
 * which could not happen otherwise for relative URLs. The Location:
 * header i...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `our`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `out`

```
  struct HdrCbData *hdrcbdata = &per->hdrcbdata;
  struct OutStruct *outs = &per->outs;
  struct OutStruct *heads = &per->heads;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `output`

```
    /*
     * This callback sets the filename where output shall be written when
     * curl options --remote-name (-O) and --remote-header-name (-J) ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `output_dir`

```

          if(per->config->output_dir) {
            outs->filename = aprintf("%s/%s", per->config->output_dir,
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `outs`

```
  struct HdrCbData *hdrcbdata = &per->hdrcbdata;
  struct OutStruct *outs = &per->outs;
  struct OutStruct *heads = &per->heads;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `own`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `parameter`

```

      /* look for the 'filename=' parameter
         (encoded filenames (*=) are not supported) */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `parse_filename`

```

static char *parse_filename(const char *ptr, size_t len);

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `path`

```

  /* if the filename contains a path, only use filename portion */
  q = strrchr(p, '/');
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `per`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `per_transfer`

```
{
  struct per_transfer *per = userdata;
  struct HdrCbData *hdrcbdata = &per->hdrcbdata;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `plenty`

```
 * header is supposed to always be absolute so this theoretically
 * should not be needed but the real world returns plenty of relative
 * URLs here.
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `portion`

```

  /* if the filename contains a path, only use filename portion */
  q = strrchr(p, '/');
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `prefix`

```
            /* match only header that start with etag (case insensitive) */
            checkprefix("etag:", str)) {
      const char *etag_h = &str[5...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `printf`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `probably`

```
     is that even systems that do not handle backslashes as path separators
     probably want the path removed for convenience. */
  q = strrchr(p, '...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `problem`

```
          if(outs->stream) {
            /* indication of problem, get out! */
            free(filename);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `property`

```
     * been simultaneously given and additionally server returns an HTTP
     * Content-Disposition header specifying a filename property.
     */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `proto_file`

```
    (scheme == proto_http || scheme == proto_https ||
     scheme == proto_rtsp || scheme == proto_file)) {
    /* bold headers only for selected prot...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `proto_http`

```
  scheme = proto_token(scheme);
  if((scheme == proto_http || scheme == proto_https)) {
    long response = 0;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `proto_https`

```
  scheme = proto_token(scheme);
  if((scheme == proto_http || scheme == proto_https)) {
    long response = 0;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `proto_rtsp`

```
    (scheme == proto_http || scheme == proto_https ||
     scheme == proto_rtsp || scheme == proto_file)) {
    /* bold headers only for selected prot...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `proto_token`

```
  curl_easy_getinfo(per->curl, CURLINFO_SCHEME, &scheme);
  scheme = proto_token(scheme);
  if((scheme == proto_http || scheme == proto_https)) {
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `protocols`

```
     scheme == proto_rtsp || scheme == proto_file)) {
    /* bold headers only for selected protocols */
    char *value = NULL;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `ptr`

```

static char *parse_filename(const char *ptr, size_t len);

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `put`

```
          /* terminate with newline */
          fputc('\n', etag_save->stream);
          (void)fflush(etag_save->stream);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## Q

### `quote`

```
  if(*p == '\'' || *p == '"') {
    /* store the starting quote */
    stop = *p;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## R

### `Redirected`

```

  /* Redirected location. This can be either absolute or relative. */
  if(curl_url_set(u, CURLUPART_URL, copyloc, 0))
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `real`

```
                                aprintf() or similar since we want to use the
                                same memory code as the "real" parse_fil...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `redirect`

```
 * sequence that adds a hyperlink to the displayed text. This makes
 * the absolute URL of the redirect clickable in supported terminals,
 * which cou...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `relative`

```
 * the absolute URL of the redirect clickable in supported terminals,
 * which could not happen otherwise for relative URLs. The Location:
 * header i...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `remote`

```
     * This callback sets the filename where output shall be written when
     * curl options --remote-name (-O) and --remote-header-name (-J) have
  ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `removed`

```
     is that even systems that do not handle backslashes as path separators
     probably want the path removed for convenience. */
  q = strrchr(p, '...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `response`

```
  if((scheme == proto_http || scheme == proto_https)) {
    long response = 0;
    curl_easy_getinfo(per->curl, CURLINFO_RESPONSE_CODE, &response);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `responses`

```
      /* only care about etag and content-disposition headers in 2xx and 3xx
         responses */
      ;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `return`

```
  if(!per->config)
    return CURL_WRITEFUNC_ERROR;

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `returns`

```
     * curl options --remote-name (-O) and --remote-header-name (-J) have
     * been simultaneously given and additionally server returns an HTTP
   ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## S

### `SANITIZEcode`

```
    char *sanitized;
    SANITIZEcode sc = sanitize_file_name(&sanitized, copy, 0);
    Curl_safefree(copy);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `SEEK_SET`

```
#else
          if(fseek(etag_save->stream, 0, SEEK_SET)) {
            return CURL_WRITEFUNC_ERROR;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `Skip`

```
    long vvn = strtol(vver, NULL, 10);
    /* Skip formatting for old versions of VTE <= 0.48.1 (Mar 2017) since some
       of those versions have fo...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `Strip`

```

  /* Strip leading whitespace of the redirect URL */
  while(llen && (*loc == ' ' || *loc == '\t')) {
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `Switch`

```
#define BOLD "\x1b[1m"
/* Switch off bold by setting "all attributes off" since the explicit
   bold-off code (21) is not supported everywhere - like ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `s_isreg`

```
          outs->is_cd_filename = TRUE;
          outs->s_isreg = TRUE;
          outs->fopened = FALSE;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `safe`

```
    if(!*p) {
      Curl_safefree(copy);
      return NULL;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `same`

```
                                aprintf() or similar since we want to use the
                                same memory code as the "real" parse_fil...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `sanitize_file_name`

```
    char *sanitized;
    SANITIZEcode sc = sanitize_file_name(&sanitized, copy, 0);
    Curl_safefree(copy);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `sanitized`

```
  {
    char *sanitized;
    SANITIZEcode sc = sanitize_file_name(&sanitized, copy, 0);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `save`

```
  struct OutStruct *heads = &per->heads;
  struct OutStruct *etag_save = &per->etag_save;
  const char *str = ptr;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `scan`

```

  /* scan for the end letter and stop there */
  q = strchr(p, stop);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `scheme`

```
  const char *end = (char *)ptr + cb;
  const char *scheme = NULL;

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `selected`

```
     scheme == proto_rtsp || scheme == proto_file)) {
    /* bold headers only for selected protocols */
    char *value = NULL;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `send`

```
      return rc;
    /* flush the stream to send off what we got earlier */
    if(fflush(heads->stream)) {
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `separators`

```
  /* If the filename contains a backslash, only use filename portion. The idea
     is that even systems that do not handle backslashes as path separa...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `sequence`

```
#define BOLDOFF "\x1b[0m"
/* OSC 8 hyperlink escape sequence */
#define LINK "\x1b]8;;"
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `server`

```
     * curl options --remote-name (-O) and --remote-header-name (-J) have
     * been simultaneously given and additionally server returns an HTTP
   ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `sets`

```
    /*
     * This callback sets the filename where output shall be written when
     * curl options --remote-name (-O) and --remote-header-name (-J) ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `setting`

```
#define BOLD "\x1b[1m"
/* Switch off bold by setting "all attributes off" since the explicit
   bold-off code (21) is not supported everywhere - like ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `shall`

```
    /*
     * This callback sets the filename where output shall be written when
     * curl options --remote-name (-O) and --remote-header-name (-J) ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `show`

```
  }
  if(hdrcbdata->config->show_headers &&
    (scheme == proto_http || scheme == proto_https ||
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `show_headers`

```
  }
  if(hdrcbdata->config->show_headers &&
    (scheme == proto_http || scheme == proto_https ||
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `similar`

```
      copy = strdup(buffer); /* clone the buffer, we do not use the libcurl
                                aprintf() or similar since we want to use ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `simple`

```

  /* simple implementation of strndup() */
  copy = malloc(len + 1);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `simultaneously`

```
     * curl options --remote-name (-O) and --remote-header-name (-J) have
     * been simultaneously given and additionally server returns an HTTP
   ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `since`

```
#define BOLD "\x1b[1m"
/* Switch off bold by setting "all attributes off" since the explicit
   bold-off code (21) is not supported everywhere - like ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `single`

```
  if(size * nmemb > (size_t)CURL_MAX_HTTP_HEADER) {
    warnf(per->config->global, "Header data exceeds single call write limit");
    return CURL_WRI...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `size`

```

static char *parse_filename(const char *ptr, size_t len);

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `size_t`

```

static char *parse_filename(const char *ptr, size_t len);

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `sizeof`

```
  if(outs->utf8seq[0])
    memset(outs->utf8seq, 0, sizeof(outs->utf8seq));
#endif
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `some`

```
    long vvn = strtol(vver, NULL, 10);
    /* Skip formatting for old versions of VTE <= 0.48.1 (Mar 2017) since some
       of those versions have fo...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `space_skipped`

```
  size_t llen = loclen;
  int space_skipped = 0;
  char *vver = getenv("VTE_VERSION");
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `special`

```
/*
 * Treat the Location: header specially, by writing a special escape
 * sequence that adds a hyperlink to the displayed text. This makes
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `specially`

```
/*
 * Treat the Location: header specially, by writing a special escape
 * sequence that adds a hyperlink to the displayed text. This makes
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `specific`

```
   * named CURL_TESTDIR to prefix the given filename to put it into a
   * specific directory
   */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `specifying`

```
     * been simultaneously given and additionally server returns an HTTP
     * Content-Disposition header specifying a filename property.
     */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `start`

```
    else if(per->config->etag_save_file && etag_save->stream &&
            /* match only header that start with etag (case insensitive) */
          ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `starting`

```
  if(*p == '\'' || *p == '"') {
    /* store the starting quote */
    stop = *p;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `static`

```

static char *parse_filename(const char *ptr, size_t len);

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `stop`

```
  char *q;
  char  stop = '\0';

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `store`

```
  if(*p == '\'' || *p == '"') {
    /* store the starting quote */
    stop = *p;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `strcase`

```

#include "strcase.h"
#ifdef HAVE_UNISTD_H
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `strchr`

```
  /* scan for the end letter and stop there */
  q = strchr(p, stop);
  if(q)
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `strcmp`

```

  if(!strcmp("http", scheme) ||
     !strcmp("https", scheme) ||
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `strdup`

```
      Curl_safefree(copy);
      copy = strdup(buffer); /* clone the buffer, we do not use the libcurl
                                aprintf() or si...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `stream`

```
static void write_linked_location(CURL *curl, const char *location,
    size_t loclen, FILE *stream);
#endif
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `stripped`

```

  /* Create a NUL-terminated and whitespace-stripped copy of Location: */
  copyloc = malloc(llen + 1);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `strlen`

```
  if(copy != p)
    memmove(copy, p, strlen(p) + 1);

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `strndup`

```

  /* simple implementation of strndup() */
  copy = malloc(len + 1);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `strrchr`

```
  /* if the filename contains a path, only use filename portion */
  q = strrchr(p, '/');
  if(q) {
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `strtol`

```
  if(vver) {
    long vvn = strtol(vver, NULL, 10);
    /* Skip formatting for old versions of VTE <= 0.48.1 (Mar 2017) since some
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `struct`

```
{
  struct per_transfer *per = userdata;
  struct HdrCbData *hdrcbdata = &per->hdrcbdata;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `styled_output`

```
#endif
       hdrcbdata->global->styled_output)
      value = memchr(ptr, ':', cb);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `suitably`

```
    if(tdir) {
      char buffer[512]; /* suitably large */
      msnprintf(buffer, sizeof(buffer), "%s/%s", tdir, copy);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `supported`

```
/* Switch off bold by setting "all attributes off" since the explicit
   bold-off code (21) is not supported everywhere - like in the mac
   Terminal....
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `supposed`

```
 * which could not happen otherwise for relative URLs. The Location:
 * header is supposed to always be absolute so this theoretically
 * should not b...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `sure`

```

  /* make sure the filename does not end in \r or \n */
  q = strchr(p, '\r');
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `systems`

```
  /* If the filename contains a backslash, only use filename portion. The idea
     is that even systems that do not handle backslashes as path separa...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## T

### `TRUE`

```

          outs->is_cd_filename = TRUE;
          outs->s_isreg = TRUE;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `Terminal`

```
   bold-off code (21) is not supported everywhere - like in the mac
   Terminal. */
#define BOLDOFF "\x1b[0m"
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `Treat`

```
/*
 * Treat the Location: header specially, by writing a special escape
 * sequence that adds a hyperlink to the displayed text. This makes
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `Truncate`

```
          /*
           * Truncate the etag save stream, it can have an existing etag value.
           */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `tdir`

```
  {
    char *tdir = curl_getenv("CURL_TESTDIR");
    if(tdir) {
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `terminals`

```
 * sequence that adds a hyperlink to the displayed text. This makes
 * the absolute URL of the redirect clickable in supported terminals,
 * which cou...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `terminate`

```
          fwrite(etag_h, size, etag_length, etag_save->stream);
          /* terminate with newline */
          fputc('\n', etag_save->stream);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `terminated`

```

  /* Create a NUL-terminated and whitespace-stripped copy of Location: */
  copyloc = malloc(llen + 1);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `text`

```
 * Treat the Location: header specially, by writing a special escape
 * sequence that adds a hyperlink to the displayed text. This makes
 * the absolu...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `that`

```
    else if(per->config->etag_save_file && etag_save->stream &&
            /* match only header that start with etag (case insensitive) */
          ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `theoretically`

```
 * which could not happen otherwise for relative URLs. The Location:
 * header is supposed to always be absolute so this theoretically
 * should not b...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `there`

```

  /* scan for the end letter and stop there */
  q = strchr(p, stop);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `those`

```
    /* Skip formatting for old versions of VTE <= 0.48.1 (Mar 2017) since some
       of those versions have formatting bugs. (#10428) */
    if(0 < v...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `tool_cb_hdr`

```
#include "tool_msgs.h"
#include "tool_cb_hdr.h"
#include "tool_cb_wrt.h"
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `tool_cb_wrt`

```
#include "tool_cb_hdr.h"
#include "tool_cb_wrt.h"
#include "tool_operate.h"
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `tool_cfgable`

```

#include "tool_cfgable.h"
#include "tool_doswin.h"
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `tool_create_output_file`

```
          hdrcbdata->honor_cd_filename = FALSE; /* done now! */
          if(!tool_create_output_file(outs, per->config))
            return CURL_WRIT...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `tool_doswin`

```
#include "tool_cfgable.h"
#include "tool_doswin.h"
#include "tool_msgs.h"
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `tool_header_cb`

```

size_t tool_header_cb(char *ptr, size_t size, size_t nmemb, void *userdata)
{
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `tool_libinfo`

```
#include "tool_operate.h"
#include "tool_libinfo.h"

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `tool_msgs`

```
#include "tool_doswin.h"
#include "tool_msgs.h"
#include "tool_cb_hdr.h"
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `tool_operate`

```
#include "tool_cb_wrt.h"
#include "tool_operate.h"
#include "tool_libinfo.h"
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `tool_term_has_bold`

```
#ifdef _WIN32
       tool_term_has_bold &&
#endif
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `trailing`

```

  /* Strip the trailing end-of-line characters, normally "\r\n" */
  while(llen && (loc[llen-1] == '\n' || loc[llen-1] == '\r'))
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## U

### `URL`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `URLs`

```
 * the absolute URL of the redirect clickable in supported terminals,
 * which could not happen otherwise for relative URLs. The Location:
 * header i...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `UTF`

```
#ifdef _WIN32
  /* Discard incomplete UTF-8 sequence buffered from body */
  if(outs->utf8seq[0])
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `unistd`

```
#ifdef HAVE_UNISTD_H
#include <unistd.h>
#endif
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `unsafe`

```
locout:
  /* Write the normal output in case of error or unsafe */
  fwrite(location, loclen, 1, stream);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `userdata`

```

size_t tool_header_cb(char *ptr, size_t size, size_t nmemb, void *userdata)
{
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `utf8seq`

```
  /* Discard incomplete UTF-8 sequence buffered from body */
  if(outs->utf8seq[0])
    memset(outs->utf8seq, 0, sizeof(outs->utf8seq));
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## V

### `VTE`

```
  int space_skipped = 0;
  char *vver = getenv("VTE_VERSION");

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `VTE_VERSION`

```
  int space_skipped = 0;
  char *vver = getenv("VTE_VERSION");

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `value`

```
          /*
           * Truncate the etag save stream, it can have an existing etag value.
           */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `variable`

```

  /* in case we built debug enabled, we allow an environment variable
   * named CURL_TESTDIR to prefix the given filename to put it into a
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `versions`

```
    long vvn = strtol(vver, NULL, 10);
    /* Skip formatting for old versions of VTE <= 0.48.1 (Mar 2017) since some
       of those versions have fo...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `void`

```
#ifdef LINK
static void write_linked_location(CURL *curl, const char *location,
    size_t loclen, FILE *stream);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `vver`

```
  int space_skipped = 0;
  char *vver = getenv("VTE_VERSION");

```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `vvn`

```
  if(vver) {
    long vvn = strtol(vver, NULL, 10);
    /* Skip formatting for old versions of VTE <= 0.48.1 (Mar 2017) since some
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `Write`

```
  /*
   * Write header data when curl option --dump-header (-D) is given.
   */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `want`

```
     is that even systems that do not handle backslashes as path separators
     probably want the path removed for convenience. */
  q = strrchr(p, '...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `warnf`

```
  if(size * nmemb > (size_t)CURL_MAX_HTTP_HEADER) {
    warnf(per->config->global, "Header data exceeds single call write limit");
    return CURL_WRI...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `was_last_header_empty`

```
    if(value) {
      if(per->was_last_header_empty)
        per->num_headers = 0;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `were`

```
                           FILE *stream) {
  /* This would so simple if CURLINFO_REDIRECT_URL were available here */
  CURLU *u = NULL;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `what`

```
      return rc;
    /* flush the stream to send off what we got earlier */
    if(fflush(heads->stream)) {
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `when`

```
  /*
   * Write header data when curl option --dump-header (-D) is given.
   */
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `where`

```
/* Switch off bold by setting "all attributes off" since the explicit
   bold-off code (21) is not supported everywhere - like in the mac
   Terminal....
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `while`

```
      if(*eot == '\n') {
        while(ISBLANK(*etag_h) && (etag_h < eot))
          etag_h++;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `whitespace`

```

  /* Strip leading whitespace of the redirect URL */
  while(llen && (*loc == ' ' || *loc == '\t')) {
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `with`

```
    else if(per->config->etag_save_file && etag_save->stream &&
            /* match only header that start with etag (case insensitive) */
          ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `world`

```
 * header is supposed to always be absolute so this theoretically
 * should not be needed but the real world returns plenty of relative
 * URLs here.
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `would`

```
                           FILE *stream) {
  /* This would so simple if CURLINFO_REDIRECT_URL were available here */
  CURLU *u = NULL;
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `write`

```
#ifdef LINK
static void write_linked_location(CURL *curl, const char *location,
    size_t loclen, FILE *stream);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `write_linked_location`

```
#ifdef LINK
static void write_linked_location(CURL *curl, const char *location,
    size_t loclen, FILE *stream);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `writeout`

```
  }
  if(hdrcbdata->config->writeout) {
    char *value = memchr(ptr, ':', cb);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `writing`

```
    if(fflush(heads->stream)) {
      errorf(per->config->global, "Failed writing headers to %s",
             per->config->headerfile);
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `written`

```
    /*
     * This callback sets the filename where output shall be written when
     * curl options --remote-name (-O) and --remote-header-name (-J) ...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## X

### `x1b`

```
#ifdef _WIN32
#define BOLD "\x1b[1m"
#define BOLDOFF "\x1b[22m"
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_hdr_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
