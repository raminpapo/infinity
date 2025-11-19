# Keywords Index: tool_operhlp.c

**Source:** `third_party/curl/src/tool_operhlp.c`
**Total Keywords:** 239

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `Adds`

```
/*
 * Adds the filename to the URL if it does not already have one.
 * url will be freed before return if the returned pointer is different
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `able`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `add`

```
 */
CURLcode add_file_name_to_url(CURL *curl, char **inurlp, const char *filename)
{
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `add_file_name_to_url`

```
 */
CURLcode add_file_name_to_url(CURL *curl, char **inurlp, const char *filename)
{
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `allocated`

```
/* Extracts the name portion of the URL.
 * Returns a pointer to a heap-allocated string or NULL if
 * no name part, at location indicated by first ar...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `allow`

```

      /* in case we built debug enabled, we allow an environment variable
       * named CURL_TESTDIR to prefix the given filename to put it into a
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `already`

```
/*
 * Adds the filename to the URL if it does not already have one.
 * url will be freed before return if the returned pointer is different
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `alt`

```
        if(tdir) {
          char *alt = aprintf("%s/%s", tdir, *filename);
          Curl_safefree(*filename);
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `another`

```
      /* The URL path has no filename part, add the local filename. In order
         to be able to do so, we have to create a new URL in another buff...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `aprintf`

```
          /* there is a trailing slash on the path */
          newpath = aprintf("%s%s", path, encfile);
        else
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `argument`

```
 * Returns a pointer to a heap-allocated string or NULL if
 * no name part, at location indicated by first argument.
 */
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)


## B

### `backslash`

```
      /* We only want the part of the local path that is on the right
         side of the rightmost slash and backslash. */
      const char *filep =...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `before`

```
 * Adds the filename to the URL if it does not already have one.
 * url will be freed before return if the returned pointer is different
 */
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `beyond`

```
      if(pc)
        /* duplicate the string beyond the slash */
        pc++;
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `bool`

```

bool output_expected(const char *url, const char *uploadfile)
{
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `buffer`

```
      /* The URL path has no filename part, add the local filename. In order
         to be able to do so, we have to create a new URL in another buff...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `built`

```

      /* in case we built debug enabled, we allow an environment variable
       * named CURL_TESTDIR to prefix the given filename to put it into a
```

[↑ Back to docs](tool_operhlp_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `CURL`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
  else if(ucode == CURLUE_BAD_HANDLE)
    return CURLE_BAD_FUNCTION_ARGUMENT;
  return CURLE_URL_MALFORMAT;
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
  else if(ucode == CURLUE_LACKS_IDN)
    return CURLE_NOT_BUILT_IN;
  else if(ucode == CURLUE_BAD_HANDLE)
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `CURLE_OK`

```
      curl_url_cleanup(uh);
      return CURLE_OK;
    }
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(ucode == CURLUE_OUT_OF_MEMORY)
    return CURLE_OUT_OF_MEMORY;
  else if(ucode == CURLUE_UNSUPPORTED_SCHEME)
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `CURLE_UNSUPPORTED_PROTOCOL`

```
  else if(ucode == CURLUE_UNSUPPORTED_SCHEME)
    return CURLE_UNSUPPORTED_PROTOCOL;
  else if(ucode == CURLUE_LACKS_IDN)
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `CURLE_URL_MALFORMAT`

```
    return CURLE_BAD_FUNCTION_ARGUMENT;
  return CURLE_URL_MALFORMAT;
}
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `CURLU`

```

/* Convert a CURLUcode into a CURLcode */
CURLcode urlerr_cvt(CURLUcode ucode)
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `CURLUE_BAD_HANDLE`

```
    return CURLE_NOT_BUILT_IN;
  else if(ucode == CURLUE_BAD_HANDLE)
    return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `CURLUE_LACKS_IDN`

```
    return CURLE_UNSUPPORTED_PROTOCOL;
  else if(ucode == CURLUE_LACKS_IDN)
    return CURLE_NOT_BUILT_IN;
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `CURLUE_OUT_OF_MEMORY`

```
{
  if(ucode == CURLUE_OUT_OF_MEMORY)
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `CURLUE_UNSUPPORTED_SCHEME`

```
    return CURLE_OUT_OF_MEMORY;
  else if(ucode == CURLUE_UNSUPPORTED_SCHEME)
    return CURLE_UNSUPPORTED_PROTOCOL;
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `CURLUPART_PATH`

```
    }
    uerr = curl_url_get(uh, CURLUPART_PATH, &path, 0);
    if(uerr) {
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `CURLUPART_QUERY`

```
    }
    uerr = curl_url_get(uh, CURLUPART_QUERY, &query, 0);
    if(!uerr && query) {
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `CURLUPART_URL`

```
    char *ptr;
    uerr = curl_url_set(uh, CURLUPART_URL, *inurlp,
                    CURLU_GUESS_SCHEME|CURLU_NON_SUPPORT_SCHEME);
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `CURLU_DEFAULT_SCHEME`

```
        }
        uerr = curl_url_get(uh, CURLUPART_URL, &newurl, CURLU_DEFAULT_SCHEME);
        if(uerr) {
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `CURLU_GUESS_SCHEME`

```
    uerr = curl_url_set(uh, CURLUPART_URL, *inurlp,
                    CURLU_GUESS_SCHEME|CURLU_NON_SUPPORT_SCHEME);
    if(uerr) {
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `CURLU_NON_SUPPORT_SCHEME`

```
    uerr = curl_url_set(uh, CURLUPART_URL, *inurlp,
                    CURLU_GUESS_SCHEME|CURLU_NON_SUPPORT_SCHEME);
    if(uerr) {
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `CURLUcode`

```

/* Convert a CURLUcode into a CURLcode */
CURLcode urlerr_cvt(CURLUcode ucode)
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `CURL_TESTDIR`

```
      /* in case we built debug enabled, we allow an environment variable
       * named CURL_TESTDIR to prefix the given filename to put it into a
  ...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `CURLcode`

```

/* Convert a CURLUcode into a CURLcode */
CURLcode urlerr_cvt(CURLUcode ucode)
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `Convert`

```

/* Convert a CURLUcode into a CURLcode */
CURLcode urlerr_cvt(CURLUcode ucode)
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `Curl_safefree`

```
      next = node->next;
      Curl_safefree(node->url);
      Curl_safefree(node->outfile);
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `case`

```

#include "strcase.h"

```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `char`

```

bool output_expected(const char *url, const char *uploadfile)
{
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `checkprefix`

```
    return TRUE;  /* download */
  if(checkprefix("http://", url) || checkprefix("https://", url))
    return TRUE;   /* HTTP(S) upload */
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `clean_getout`

```

void clean_getout(struct OperationConfig *config)
{
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `config`

```

void clean_getout(struct OperationConfig *config)
{
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `const`

```

bool output_expected(const char *url, const char *uploadfile)
{
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `create`

```
      /* The URL path has no filename part, add the local filename. In order
         to be able to do so, we have to create a new URL in another buff...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `curl_easy_escape`

```
      /* URL encode the filename */
      encfile = curl_easy_escape(curl, filep, 0 /* use strlen */);
      if(encfile) {
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `curl_free`

```
    if(!uerr && query) {
      curl_free(query);
      curl_free(path);
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `curl_getenv`

```
      {
        char *tdir = curl_getenv("CURL_TESTDIR");
        if(tdir) {
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `curl_url`

```
  CURLUcode uerr;
  CURLU *uh = curl_url();
  char *path = NULL;
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `curl_url_cleanup`

```
      curl_free(path);
      curl_url_cleanup(uh);
      return CURLE_OK;
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `curl_url_get`

```
    }
    uerr = curl_url_get(uh, CURLUPART_PATH, &path, 0);
    if(uerr) {
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `curl_url_set`

```
    char *ptr;
    uerr = curl_url_set(uh, CURLUPART_URL, *inurlp,
                    CURLU_GUESS_SCHEME|CURLU_NON_SUPPORT_SCHEME);
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `curlx`

```
/* use our own printf() functions */
#include "curlx.h"

```

[↑ Back to docs](tool_operhlp_c_docs.md)


## D

### `DEBUGBUILD`

```
       */
#ifdef DEBUGBUILD
      {
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `debug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `define`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `defined`

```

#if defined(_WIN32) || defined(MSDOS)
      {
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `different`

```
 * Adds the filename to the URL if it does not already have one.
 * url will be freed before return if the returned pointer is different
 */
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `directory`

```
       * named CURL_TESTDIR to prefix the given filename to put it into a
       * specific directory
       */
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `does`

```
/*
 * Adds the filename to the URL if it does not already have one.
 * url will be freed before return if the returned pointer is different
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `download`

```
  if(!uploadfile)
    return TRUE;  /* download */
  if(checkprefix("http://", url) || checkprefix("https://", url))
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `duplicate`

```
      if(pc)
        /* duplicate the string beyond the slash */
        pc++;
```

[↑ Back to docs](tool_operhlp_c_docs.md)


## E

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `Extracts`

```

/* Extracts the name portion of the URL.
 * Returns a pointer to a heap-allocated string or NULL if
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `else`

```
    return CURLE_OUT_OF_MEMORY;
  else if(ucode == CURLUE_UNSUPPORTED_SCHEME)
    return CURLE_UNSUPPORTED_PROTOCOL;
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `empty`

```
      else
        /* no slash => empty string */
        pc = "";
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `enabled`

```

      /* in case we built debug enabled, we allow an environment variable
       * named CURL_TESTDIR to prefix the given filename to put it into a
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `encfile`

```
      char *file2 = strrchr(filep?filep:filename, '\\');
      char *encfile;

```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `encode`

```

      /* URL encode the filename */
      encfile = curl_easy_escape(curl, filep, 0 /* use strlen */);
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `endif`

```
      }
#endif /* _WIN32 || MSDOS */

```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `environment`

```

      /* in case we built debug enabled, we allow an environment variable
       * named CURL_TESTDIR to prefix the given filename to put it into a
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `expected`

```

bool output_expected(const char *url, const char *uploadfile)
{
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)


## F

### `FALSE`

```

  return FALSE; /* non-HTTP upload, probably no output should be expected */
}
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `fail`

```
      result = urlerr_cvt(uerr);
      goto fail;
    }
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `file2`

```
      const char *filep = strrchr(filename, '/');
      char *file2 = strrchr(filep?filep:filename, '\\');
      char *encfile;
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `filename`

```
/*
 * Adds the filename to the URL if it does not already have one.
 * url will be freed before return if the returned pointer is different
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `filep`

```
         side of the rightmost slash and backslash. */
      const char *filep = strrchr(filename, '/');
      char *file2 = strrchr(filep?filep:filen...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `first`

```
 * Returns a pointer to a heap-allocated string or NULL if
 * no name part, at location indicated by first argument.
 */
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `free`

```
      next = node->next;
      Curl_safefree(node->url);
      Curl_safefree(node->outfile);
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `freed`

```
 * Adds the filename to the URL if it does not already have one.
 * url will be freed before return if the returned pointer is different
 */
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `functions`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)


## G

### `get_url_file_name`

```
 */
CURLcode get_url_file_name(char **filename, const char *url)
{
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `getout`

```

void clean_getout(struct OperationConfig *config)
{
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `given`

```
      /* in case we built debug enabled, we allow an environment variable
       * named CURL_TESTDIR to prefix the given filename to put it into a
  ...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `goto`

```
      result = urlerr_cvt(uerr);
      goto fail;
    }
```

[↑ Back to docs](tool_operhlp_c_docs.md)


## H

### `HTTP`

```
  if(checkprefix("http://", url) || checkprefix("https://", url))
    return TRUE;   /* HTTP(S) upload */

```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `has`

```
    if(!ptr || !*++ptr) {
      /* The URL path has no filename part, add the local filename. In order
         to be able to do so, we have to create...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `heap`

```
/* Extracts the name portion of the URL.
 * Returns a pointer to a heap-allocated string or NULL if
 * no name part, at location indicated by first ar...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `ifdef`

```
       */
#ifdef DEBUGBUILD
      {
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"
#include "tool_operate.h"
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `indicated`

```
 * Returns a pointer to a heap-allocated string or NULL if
 * no name part, at location indicated by first argument.
 */
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `infile`

```
      Curl_safefree(node->outfile);
      Curl_safefree(node->infile);
      Curl_safefree(node);
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `into`

```

/* Convert a CURLUcode into a CURLcode */
CURLcode urlerr_cvt(CURLUcode ucode)
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `inurlp`

```
 */
CURLcode add_file_name_to_url(CURL *curl, char **inurlp, const char *filename)
{
```

[↑ Back to docs](tool_operhlp_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_operhlp_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `local`

```
    if(!ptr || !*++ptr) {
      /* The URL path has no filename part, add the local filename. In order
         to be able to do so, we have to create...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `location`

```
 * Returns a pointer to a heap-allocated string or NULL if
 * no name part, at location indicated by first argument.
 */
```

[↑ Back to docs](tool_operhlp_c_docs.md)


## M

### `MSDOS`

```

#if defined(_WIN32) || defined(MSDOS)
      {
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_operhlp_c_docs.md)


## N

### `NULL`

```
    }
    config->url_list = NULL;
  }
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `name`

```
/*
 * Adds the filename to the URL if it does not already have one.
 * url will be freed before return if the returned pointer is different
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `named`

```
      /* in case we built debug enabled, we allow an environment variable
       * named CURL_TESTDIR to prefix the given filename to put it into a
  ...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `new`

```
      /* The URL path has no filename part, add the local filename. In order
         to be able to do so, we have to create a new URL in another buff...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `newpath`

```
      if(encfile) {
        char *newpath;
        char *newurl;
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `newurl`

```
        char *newpath;
        char *newurl;
        if(ptr)
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `next`

```
  if(config) {
    struct getout *next;
    struct getout *node = config->url_list;
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `node`

```
    struct getout *next;
    struct getout *node = config->url_list;

```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `non`

```

  return FALSE; /* non-HTTP upload, probably no output should be expected */
}
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `not`

```
/*
 * Adds the filename to the URL if it does not already have one.
 * url will be freed before return if the returned pointer is different
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `nothing`

```
    else
      /* nothing to do */
      result = CURLE_OK;
```

[↑ Back to docs](tool_operhlp_c_docs.md)


## O

### `OperationConfig`

```

void clean_getout(struct OperationConfig *config)
{
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `one`

```
/*
 * Adds the filename to the URL if it does not already have one.
 * url will be freed before return if the returned pointer is different
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `only`

```

      /* We only want the part of the local path that is on the right
         side of the rightmost slash and backslash. */
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `order`

```
    if(!ptr || !*++ptr) {
      /* The URL path has no filename part, add the local filename. In order
         to be able to do so, we have to create...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `our`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `outfile`

```
      Curl_safefree(node->url);
      Curl_safefree(node->outfile);
      Curl_safefree(node->infile);
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `output`

```

bool output_expected(const char *url, const char *uploadfile)
{
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `output_expected`

```

bool output_expected(const char *url, const char *uploadfile)
{
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `own`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_operhlp_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `path`

```
  CURLU *uh = curl_url();
  char *path = NULL;
  char *query = NULL;
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `pc2`

```
{
  const char *pc, *pc2;
  CURLU *uh = curl_url();
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `pointer`

```
 * Adds the filename to the URL if it does not already have one.
 * url will be freed before return if the returned pointer is different
 */
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `portion`

```

/* Extracts the name portion of the URL.
 * Returns a pointer to a heap-allocated string or NULL if
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `prefix`

```
    return TRUE;  /* download */
  if(checkprefix("http://", url) || checkprefix("https://", url))
    return TRUE;   /* HTTP(S) upload */
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `printf`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `probably`

```

  return FALSE; /* non-HTTP upload, probably no output should be expected */
}
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `ptr`

```
  if(uh) {
    char *ptr;
    uerr = curl_url_set(uh, CURLUPART_URL, *inurlp,
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `put`

```

bool output_expected(const char *url, const char *uploadfile)
{
```

[↑ Back to docs](tool_operhlp_c_docs.md)


## Q

### `query`

```
  char *path = NULL;
  char *query = NULL;
  if(uh) {
```

[↑ Back to docs](tool_operhlp_c_docs.md)


## R

### `Returns`

```
/* Extracts the name portion of the URL.
 * Returns a pointer to a heap-allocated string or NULL if
 * no name part, at location indicated by first ar...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `result`

```
{
  CURLcode result = CURLE_URL_MALFORMAT;
  CURLUcode uerr;
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `return`

```
  if(!uploadfile)
    return TRUE;  /* download */
  if(checkprefix("http://", url) || checkprefix("https://", url))
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `returned`

```
 * Adds the filename to the URL if it does not already have one.
 * url will be freed before return if the returned pointer is different
 */
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `right`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `rightmost`

```
      /* We only want the part of the local path that is on the right
         side of the rightmost slash and backslash. */
      const char *filep =...
```

[↑ Back to docs](tool_operhlp_c_docs.md)


## S

### `SANITIZE_ERR_OUT_OF_MEMORY`

```
        if(sc) {
          if(sc == SANITIZE_ERR_OUT_OF_MEMORY)
            return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `SANITIZEcode`

```
        char *sanitized;
        SANITIZEcode sc = sanitize_file_name(&sanitized, *filename, 0);
        Curl_safefree(*filename);
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `sanitize_file_name`

```
        char *sanitized;
        SANITIZEcode sc = sanitize_file_name(&sanitized, *filename, 0);
        Curl_safefree(*filename);
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `sanitized`

```
      {
        char *sanitized;
        SANITIZEcode sc = sanitize_file_name(&sanitized, *filename, 0);
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `side`

```
      /* We only want the part of the local path that is on the right
         side of the rightmost slash and backslash. */
      const char *filep =...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `single_transfer_cleanup`

```
  }
  single_transfer_cleanup(config);
}
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `slash`

```
      /* We only want the part of the local path that is on the right
         side of the rightmost slash and backslash. */
      const char *filep =...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `specific`

```
       * named CURL_TESTDIR to prefix the given filename to put it into a
       * specific directory
       */
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `stdin_upload`

```

bool stdin_upload(const char *uploadfile)
{
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `strcase`

```

#include "strcase.h"

```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `strcmp`

```
{
  return (!strcmp(uploadfile, "-") ||
          !strcmp(uploadfile, ".")) ? TRUE : FALSE;
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `strdup`

```

      *filename = strdup(pc);
      curl_free(path);
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `string`

```
/* Extracts the name portion of the URL.
 * Returns a pointer to a heap-allocated string or NULL if
 * no name part, at location indicated by first ar...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `strlen`

```
      /* URL encode the filename */
      encfile = curl_easy_escape(curl, filep, 0 /* use strlen */);
      if(encfile) {
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `strrchr`

```
    }
    ptr = strrchr(path, '/');
    if(!ptr || !*++ptr) {
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `struct`

```

void clean_getout(struct OperationConfig *config)
{
```

[↑ Back to docs](tool_operhlp_c_docs.md)


## T

### `TRUE`

```
  if(!uploadfile)
    return TRUE;  /* download */
  if(checkprefix("http://", url) || checkprefix("https://", url))
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `tdir`

```
      {
        char *tdir = curl_getenv("CURL_TESTDIR");
        if(tdir) {
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `that`

```

      /* We only want the part of the local path that is on the right
         side of the rightmost slash and backslash. */
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `there`

```
        if(ptr)
          /* there is a trailing slash on the path */
          newpath = aprintf("%s%s", path, encfile);
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `tool_cfgable`

```

#include "tool_cfgable.h"
#include "tool_doswin.h"
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `tool_doswin`

```
#include "tool_cfgable.h"
#include "tool_doswin.h"
#include "tool_operhlp.h"
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `tool_operate`

```
#include "tool_setup.h"
#include "tool_operate.h"

```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `tool_operhlp`

```
#include "tool_doswin.h"
#include "tool_operhlp.h"

```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"
#include "tool_operate.h"
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `trailing`

```
        if(ptr)
          /* there is a trailing slash on the path */
          newpath = aprintf("%s%s", path, encfile);
```

[↑ Back to docs](tool_operhlp_c_docs.md)


## U

### `URL`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `ucode`

```
/* Convert a CURLUcode into a CURLcode */
CURLcode urlerr_cvt(CURLUcode ucode)
{
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `uerr`

```
  CURLcode result = CURLE_URL_MALFORMAT;
  CURLUcode uerr;
  CURLU *uh = curl_url();
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `upload`

```

bool output_expected(const char *url, const char *uploadfile)
{
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `uploadfile`

```

bool output_expected(const char *url, const char *uploadfile)
{
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `url_list`

```
    struct getout *next;
    struct getout *node = config->url_list;

```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `urlerr_cvt`

```
/* Convert a CURLUcode into a CURLcode */
CURLcode urlerr_cvt(CURLUcode ucode)
{
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_operhlp_c_docs.md)


## V

### `variable`

```

      /* in case we built debug enabled, we allow an environment variable
       * named CURL_TESTDIR to prefix the given filename to put it into a
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `void`

```

void clean_getout(struct OperationConfig *config)
{
```

[↑ Back to docs](tool_operhlp_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `want`

```

      /* We only want the part of the local path that is on the right
         side of the rightmost slash and backslash. */
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `while`

```

    while(node) {
      next = node->next;
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `will`

```
 * Adds the filename to the URL if it does not already have one.
 * url will be freed before return if the returned pointer is different
 */
```

[↑ Back to docs](tool_operhlp_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_operhlp_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_operhlp_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
