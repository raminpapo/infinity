# Keywords Index: tool_urlglob.c

**Source:** `third_party/curl/src/tool_urlglob.c`
**Total Keywords:** 390

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `above`

```

    /* typecasting to ints are fine here since we make sure above that we
       are within 31 bits */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `actual`

```
  CURLcode res = CURLE_OK;
  int globindex = 0; /* count "actual" globs */

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `add`

```

      /* add 1 to size since it will be incremented below */
      if(multiply(amount, pat->content.Set.size + 1))
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `all`

```

  pat->content.Set.elements = malloc(sizeof(char *));

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `allow`

```

      /* only allow \ to escape known "special letters" */
      if(*pattern == '\\' &&
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `amount`

```
 */
static int multiply(curl_off_t *amount, curl_off_t with)
{
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `any`

```
    if(++glob->size >= GLOB_PATTERN_NUM)
      return GLOBERROR("too many globs", pos, CURLE_URL_MALFORMAT);
  }
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `appendlen`

```
  char *appendthis = (char *)"";
  size_t appendlen = 0;
  struct curlx_dynbuf dyn;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `appendthis`

```
  char numbuf[18];
  char *appendthis = (char *)"";
  size_t appendlen = 0;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `ask`

```

  /* ask to "guess scheme" as then it works without an https:// prefix */
  rc = curl_url_set(u, CURLUPART_URL, hostname, CURLU_GUESS_SCHEME);
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)


## B

### `bad`

```
      /* the pattern is not well-formed */
      return GLOBERROR("bad range", *posp, CURLE_URL_MALFORMAT);

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `bail`

```
    if(sum/with != *amount)
      return 1; /* did not fit, bail out */
#endif
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `based`

```
        unsigned long i;
        num--; /* make it zero based */
        /* find the correct glob entry */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `beenhere`

```

  if(!glob->beenhere)
    glob->beenhere = 1;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `behind`

```
{
  /* processes a set expression with the point behind the opening '{'
     ','-separated elements are collected until the next closing '}'
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `below`

```

      /* add 1 to size since it will be incremented below */
      if(multiply(amount, pat->content.Set.size + 1))
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `bits`

```
    /* typecasting to ints are fine here since we make sure above that we
       are within 31 bits */
    pat->content.NumRange.ptr_n = pat->content....
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `bool`

```
  struct URLPattern *pat;
  bool done = FALSE;
  char *buf = glob->glob_buffer;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `brace`

```
    case '\0':                  /* URL ended while set was still open */
      return GLOBERROR("unmatched brace", opos, CURLE_URL_MALFORMAT);

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `braces`

```
      if(opattern == pattern)
        return GLOBERROR("empty string within braces", *posp,
                         CURLE_URL_MALFORMAT);
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `bracket`

```

    case ']':                           /* illegal closing bracket */
      return GLOBERROR("unexpected close bracket", *posp, CURLE_URL_MALFORMAT);
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `branch`

```
  /* processes a literal string component of a URL
     special characters '{' and '[' branch to set/range processing functions
   */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `break`

```
      ++(*posp);
      break;

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `buf`

```
#include "tool_vms.h"
#include "dynbuf.h"

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `buffer`

```
  bool done = FALSE;
  char *buf = glob->glob_buffer;
  char *pattern = *patternp;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `buflen`

```
  size_t len;
  size_t buflen = glob->urllen + 1;
  char *buf = glob->glob_buffer;
```

[↑ Back to docs](tool_urlglob_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `CURLE_FAILED_INIT`

```
        printf("internal error: invalid pattern type (%d)\n", (int)pat->type);
        return CURLE_FAILED_INIT;
      }
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!pat->content.Set.elements)
    return GLOBERROR("out of memory", 0, CURLE_OUT_OF_MEMORY);

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `CURLE_URL_MALFORMAT`

```
    case '\0':                  /* URL ended while set was still open */
      return GLOBERROR("unmatched brace", opos, CURLE_URL_MALFORMAT);

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `CURLU`

```
  char hostname[MAX_IP6LEN];
  CURLU *u;
  char *endbr = strchr(str, ']');
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `CURLUPART_URL`

```
  /* ask to "guess scheme" as then it works without an https:// prefix */
  rc = curl_url_set(u, CURLUPART_URL, hostname, CURLU_GUESS_SCHEME);

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `CURLU_GUESS_SCHEME`

```
  /* ask to "guess scheme" as then it works without an https:// prefix */
  rc = curl_url_set(u, CURLUPART_URL, hostname, CURLU_GUESS_SCHEME);

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `CURLUcode`

```
  size_t hlen;
  CURLUcode rc;
  if(!endbr)
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
    case UPTNumRange:
      msnprintf(buf, buflen, "%0*" CURL_FORMAT_CURL_OFF_T,
                pat->content.NumRange.padlength,
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `CURLcode`

```

static CURLcode glob_fixed(struct URLGlob *glob, char *fixed, size_t len)
{
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `CharRange`

```

    pat->type = UPTCharRange;

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `Curl_safefree`

```
  if(!glob_expand) {
    Curl_safefree(glob_buffer);
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `calloc`

```

  glob_expand = calloc(1, sizeof(struct URLGlob));
  if(!glob_expand) {
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `can`

```

    rc = sscanf(pattern, "%c-%c%c", &min_c, &max_c, &end_c);

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `cannot`

```

  /* We cannot use the glob_buffer for storage since the filename may be
   * longer than the URL we use.
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `carry`

```
  else {
    bool carry = TRUE;

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `case`

```
    switch(*pattern) {
    case '\0':                  /* URL ended while set was still open */
      return GLOBERROR("unmatched brace", opos, CURLE_...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `char`

```

static CURLcode glob_fixed(struct URLGlob *glob, char *fixed, size_t len)
{
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `character`

```

    case '\\':                          /* escaped character, skip '\' */
      if(pattern[1]) {
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `characters`

```
  /* processes a literal string component of a URL
     special characters '{' and '[' branch to set/range processing functions
   */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `checked`

```
     - num range with leading zeros: e.g. "001-999]"
     expression is checked for well-formedness and collected until the next ']'
  */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `checks`

```
 *
 * Multiplies and checks for overflow.
 */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `cleanup`

```

  curl_url_cleanup(u);
  if(!rc)
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `close`

```
    case ']':                           /* illegal closing bracket */
      return GLOBERROR("unexpected close bracket", *posp, CURLE_URL_MALFORMAT);

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `closing`

```
  /* processes a set expression with the point behind the opening '{'
     ','-separated elements are collected until the next closing '}'
  */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `code`

```

#define GLOBERROR(string, column, code) \
  glob->error = string, glob->pos = column, code
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `collected`

```
  /* processes a set expression with the point behind the opening '{'
     ','-separated elements are collected until the next closing '}'
  */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `colon`

```
   * Scan for a potential IPv6 literal.
   * - Valid globs contain a hyphen and <= 1 colon.
   * - IPv6 literals contain no hyphens and >= 2 colons.
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `colons`

```
   * - Valid globs contain a hyphen and <= 1 colon.
   * - IPv6 literals contain no hyphens and >= 2 colons.
   */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `column`

```

#define GLOBERROR(string, column, code) \
  glob->error = string, glob->pos = column, code
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `completed`

```

    case '}':                           /* set element completed */
      if(opattern == pattern)
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `component`

```
{
  /* processes a literal string component of a URL
     special characters '{' and '[' branch to set/range processing functions
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `const`

```

static bool peek_ipv6(const char *str, size_t *skip)
{
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `contain`

```
   * Scan for a potential IPv6 literal.
   * - Valid globs contain a hyphen and <= 1 colon.
   * - IPv6 literals contain no hyphens and >= 2 colons.
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `content`

```
  pat->type = UPTSet;
  pat->content.Set.size = 1;
  pat->content.Set.ptr_s = 0;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `continue`

```
        done = TRUE;
        continue;
      }
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `correct`

```
        num--; /* make it zero based */
        /* find the correct glob entry */
        for(i = 0; i<glob->size; i++) {
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `correspond`

```
  pat = &glob->pattern[glob->size];
  /* patterns 0,1,2,... correspond to size=1,3,5,... */
  pat->type = UPTSet;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `count`

```
    if(*pattern == '0') {
      /* leading zero specified, count them! */
      c = pattern;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `counter`

```

    /* implement a counter over the index ranges of all patterns, starting
       with the rightmost pattern */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `curl_off_t`

```
 */
static int multiply(curl_off_t *amount, curl_off_t with)
{
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `curl_url`

```

  u = curl_url();
  if(!u)
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `curl_url_cleanup`

```

  curl_url_cleanup(u);
  if(!rc)
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `curl_url_set`

```
  /* ask to "guess scheme" as then it works without an https:// prefix */
  rc = curl_url_set(u, CURLUPART_URL, hostname, CURLU_GUESS_SCHEME);

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `curlx`

```
/* use our own printf() functions */
#include "curlx.h"
#include "tool_cfgable.h"
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `curlx_dyn_addn`

```
    }
    if(curlx_dyn_addn(&dyn, appendthis, appendlen))
      return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `curlx_dyn_free`

```
                  (int)pat->type);
          curlx_dyn_free(&dyn);
          return CURLE_FAILED_INIT;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `curlx_dyn_init`

```
   */
  curlx_dyn_init(&dyn, MAX_OUTPUT_GLOB_LENGTH);

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `curlx_dyn_ptr`

```
    char *sanitized;
    SANITIZEcode sc = sanitize_file_name(&sanitized, curlx_dyn_ptr(&dyn),
                                         (SANITIZE_ALLO...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `curlx_dynbuf`

```
  size_t appendlen = 0;
  struct curlx_dynbuf dyn;

```

[↑ Back to docs](tool_urlglob_c_docs.md)


## D

### `DEBUGASSERT`

```
  curl_off_t sum;
  DEBUGASSERT(*amount >= 0);
  DEBUGASSERT(with >= 0);
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `deal`

```
  /*
   * We can deal with any-size, just make a buffer with the same length
   * as the specified URL!
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `default`

```
      FALLTHROUGH();
    default:
      *buf++ = *pattern++;              /* copy character to set element */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `define`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `defined`

```
  else {
#if defined(__GNUC__) && \
  ((__GNUC__ > 5) || ((__GNUC__ == 5) && (__GNUC_MINOR__ >= 1)))
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `description`

```

      /* send error description to the error-stream */
      fprintf(error, "curl: (%d) %s\n", res, t);
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `detected`

```
  if(ISALPHA(*pattern)) {
    /* character range detected */
    char min_c;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `did`

```
    if(sum/with != *amount)
      return 1; /* did not fit, bail out */
#endif
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `done`

```
  struct URLPattern *pat;
  bool done = FALSE;
  char *buf = glob->glob_buffer;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `dyn`

```
#include "tool_vms.h"
#include "dynbuf.h"

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `dynbuf`

```
#include "tool_vms.h"
#include "dynbuf.h"

```

[↑ Back to docs](tool_urlglob_c_docs.md)


## E

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `elem`

```

  pat->content.Set.elements = malloc(sizeof(char *));

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `element`

```

  pat->content.Set.elements = malloc(sizeof(char *));

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `elements`

```

  pat->content.Set.elements = malloc(sizeof(char *));

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `else`

```
  }
  else {
#if defined(__GNUC__) && \
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `empty`

```
      if(opattern == pattern)
        return GLOBERROR("empty string within braces", *posp,
                         CURLE_URL_MALFORMAT);
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `end_c`

```
    char max_c;
    char end_c;
    unsigned long step = 1;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `endbr`

```
  CURLU *u;
  char *endbr = strchr(str, ']');
  size_t hlen;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `ended`

```
    switch(*pattern) {
    case '\0':                  /* URL ended while set was still open */
      return GLOBERROR("unmatched brace", opos, CURLE_...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `endif`

```
      return 1; /* did not fit, bail out */
#endif
  }
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `endp`

```
      if(end_c == ':') {
        char *endp;
        errno = 0;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `entry`

```
        num--; /* make it zero based */
        /* find the correct glob entry */
        for(i = 0; i<glob->size; i++) {
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `errno`

```
        char *endp;
        errno = 0;
        step = strtoul(&pattern[4], &endp, 10);
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `error`

```
#define GLOBERROR(string, column, code) \
  glob->error = string, glob->pos = column, code

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `escape`

```

    case '\\':                          /* escaped character, skip '\' */
      if(pattern[1]) {
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `escaped`

```

    case '\\':                          /* escaped character, skip '\' */
      if(pattern[1]) {
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `expression`

```
{
  /* processes a set expression with the point behind the opening '{'
     ','-separated elements are collected until the next closing '}'
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `expressions`

```
    case '{':
    case '[':                   /* no nested expressions at this time */
      return GLOBERROR("nested brace", *posp, CURLE_URL_MALFORM...
```

[↑ Back to docs](tool_urlglob_c_docs.md)


## F

### `FALLTHROUGH`

```

      FALLTHROUGH();
    case ',':
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `FALSE`

```
  struct URLPattern *pat;
  bool done = FALSE;
  char *buf = glob->glob_buffer;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `FILE`

```
CURLcode glob_url(struct URLGlob **glob, char *url, curl_off_t *urlnum,
                  FILE *error)
{
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `fail`

```
          endp = NULL;
          goto fail;
        }
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `failed`

```
    }
    /* it failed, we cleanup */
    glob_cleanup(glob_expand);
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `filename`

```

CURLcode glob_match_url(char **result, char *filename, struct URLGlob *glob)
{
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `find`

```
        num--; /* make it zero based */
        /* find the correct glob entry */
        for(i = 0; i<glob->size; i++) {
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `fine`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `first`

```
    }
    if(carry) {         /* first pattern ptr has run into overflow, done! */
      return CURLE_OK;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `fit`

```
    if(sum/with != *amount)
      return 1; /* did not fit, bail out */
#endif
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `fixed`

```

static CURLcode glob_fixed(struct URLGlob *glob, char *fixed, size_t len)
{
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `for`

```
 *
 * Multiplies and checks for overflow.
 */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `formed`

```
     - num range with leading zeros: e.g. "001-999]"
     expression is checked for well-formedness and collected until the next ']'
  */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `formedness`

```
     - num range with leading zeros: e.g. "001-999]"
     expression is checked for well-formedness and collected until the next ']'
  */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `fprintf`

```
      /* send error description to the error-stream */
      fprintf(error, "curl: (%d) %s\n", res, t);
    }
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `functions`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)


## G

### `GLOBERROR`

```

#define GLOBERROR(string, column, code) \
  glob->error = string, glob->pos = column, code
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `GLOB_PATTERN_NUM`

```

    if(++glob->size >= GLOB_PATTERN_NUM)
      return GLOBERROR("too many globs", pos, CURLE_URL_MALFORMAT);
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `glob`

```
#include "tool_doswin.h"
#include "tool_urlglob.h"
#include "tool_vms.h"
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `glob_buffer`

```
  bool done = FALSE;
  char *buf = glob->glob_buffer;
  char *pattern = *patternp;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `glob_cleanup`

```
    /* it failed, we cleanup */
    glob_cleanup(glob_expand);
    *urlnum = 1;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `glob_expand`

```
   */
  struct URLGlob *glob_expand;
  curl_off_t amount = 0;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `glob_fixed`

```

static CURLcode glob_fixed(struct URLGlob *glob, char *fixed, size_t len)
{
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `glob_match_url`

```

CURLcode glob_match_url(char **result, char *filename, struct URLGlob *glob)
{
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `glob_next_url`

```

CURLcode glob_next_url(char **globbed, struct URLGlob *glob)
{
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `glob_parse`

```

static CURLcode glob_parse(struct URLGlob *glob, char *pattern,
                           size_t pos, curl_off_t *amount)
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `glob_range`

```

static CURLcode glob_range(struct URLGlob *glob, char **patternp,
                           size_t *posp, curl_off_t *amount,
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `glob_set`

```

static CURLcode glob_set(struct URLGlob *glob, char **patternp,
                         size_t *posp, curl_off_t *amount,
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `glob_url`

```

CURLcode glob_url(struct URLGlob **glob, char *url, curl_off_t *urlnum,
                  FILE *error)
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `globbed`

```

CURLcode glob_next_url(char **globbed, struct URLGlob *glob)
{
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `globindex`

```
  pat->content.Set.ptr_s = 0;
  pat->globindex = -1;

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `globs`

```
   * Scan for a potential IPv6 literal.
   * - Valid globs contain a hyphen and <= 1 colon.
   * - IPv6 literals contain no hyphens and >= 2 colons.
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `got`

```
          endp = NULL;
          goto fail;
        }
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `goto`

```
          endp = NULL;
          goto fail;
        }
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `guess`

```

  /* ask to "guess scheme" as then it works without an https:// prefix */
  rc = curl_url_set(u, CURLUPART_URL, hostname, CURLU_GUESS_SCHEME);
```

[↑ Back to docs](tool_urlglob_c_docs.md)


## H

### `has`

```
    }
    if(carry) {         /* first pattern ptr has run into overflow, done! */
      return CURLE_OK;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `here`

```

    /* if there was a ":[num]" thing, use that as step or else use 1 */
    pat->content.CharRange.step = (int)step;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `hlen`

```
  char *endbr = strchr(str, ']');
  size_t hlen;
  CURLUcode rc;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `hostname`

```
   */
  char hostname[MAX_IP6LEN];
  CURLU *u;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `hyphen`

```
   * Scan for a potential IPv6 literal.
   * - Valid globs contain a hyphen and <= 1 colon.
   * - IPv6 literals contain no hyphens and >= 2 colons.
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `hyphens`

```
   * - Valid globs contain a hyphen and <= 1 colon.
   * - IPv6 literals contain no hyphens and >= 2 colons.
   */
```

[↑ Back to docs](tool_urlglob_c_docs.md)


## I

### `INT_MAX`

```

    if(rc != 3 || !step || step > (unsigned)INT_MAX ||
       (min_c == max_c && step != 1) ||
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `IPv6`

```
  /*
   * Scan for a potential IPv6 literal.
   * - Valid globs contain a hyphen and <= 1 colon.
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `ISALPHA`

```

  if(ISALPHA(*pattern)) {
    /* character range detected */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `ISBLANK`

```
        pattern = endp + 1;
        while(*pattern && ISBLANK(*pattern))
          pattern++;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `ISDIGIT`

```
  }
  else if(ISDIGIT(*pattern)) {
    /* numeric range detected */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `illegal`

```

    case ']':                           /* illegal closing bracket */
      return GLOBERROR("unexpected close bracket", *posp, CURLE_URL_MALFORMAT);
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `implement`

```

    /* implement a counter over the index ranges of all patterns, starting
       with the rightmost pattern */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `incremented`

```

      /* add 1 to size since it will be incremented below */
      if(multiply(amount, pat->content.Set.size + 1))
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `index`

```
  pat->content.Set.ptr_s = 0;
  pat->globindex = -1;

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `instances`

```
        ++pat->content.NumRange.padlength; /* padding length is set for all
                                              instances of this pattern */...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `int`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `internal`

```
      default:
        printf("internal error: invalid pattern type (%d)\n", (int)pat->type);
        return CURLE_FAILED_INIT;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `into`

```
    }
    if(carry) {         /* first pattern ptr has run into overflow, done! */
      return CURLE_OK;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `ints`

```

    /* typecasting to ints are fine here since we make sure above that we
       are within 31 bits */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `invalid`

```
      default:
        printf("internal error: invalid pattern type (%d)\n", (int)pat->type);
        return CURLE_FAILED_INIT;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `item`

```
    if(sublen) {
      /* we got a literal string, add it as a single-item list */
      *buf = '\0';
```

[↑ Back to docs](tool_urlglob_c_docs.md)


## J

### `just`

```
  /*
   * We can deal with any-size, just make a buffer with the same length
   * as the specified URL!
```

[↑ Back to docs](tool_urlglob_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `known`

```

      /* only allow \ to escape known "special letters" */
      if(*pattern == '\\' &&
```

[↑ Back to docs](tool_urlglob_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `leading`

```
     - num range: e.g. "0-9]", "17-2000]"
     - num range with leading zeros: e.g. "001-999]"
     expression is checked for well-formedness and coll...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `len`

```

static CURLcode glob_fixed(struct URLGlob *glob, char *fixed, size_t len)
{
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `length`

```
    pat->type = UPTNumRange;
    pat->content.NumRange.padlength = 0;

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `letters`

```

      /* only allow \ to escape known "special letters" */
      if(*pattern == '\\' &&
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `list`

```
    if(sublen) {
      /* we got a literal string, add it as a single-item list */
      *buf = '\0';
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `literal`

```
  /*
   * Scan for a potential IPv6 literal.
   * - Valid globs contain a hyphen and <= 1 colon.
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `literals`

```
   * - Valid globs contain a hyphen and <= 1 colon.
   * - IPv6 literals contain no hyphens and >= 2 colons.
   */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `long`

```
    char end_c;
    unsigned long step = 1;

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `longer`

```
  /* We cannot use the glob_buffer for storage since the filename may be
   * longer than the URL we use.
   */
```

[↑ Back to docs](tool_urlglob_c_docs.md)


## M

### `MAX_IP6LEN`

```

#define MAX_IP6LEN 128

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `MAX_OUTPUT_GLOB_LENGTH`

```

#define MAX_OUTPUT_GLOB_LENGTH (10*1024)

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `MSDOS`

```

#if defined(_WIN32) || defined(MSDOS)
  {
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `Multiplies`

```
 *
 * Multiplies and checks for overflow.
 */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `make`

```

    /* typecasting to ints are fine here since we make sure above that we
       are within 31 bits */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `malloc`

```

  pat->content.Set.elements = malloc(sizeof(char *));

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `many`

```
    if(++glob->size >= GLOB_PATTERN_NUM)
      return GLOBERROR("too many globs", pos, CURLE_URL_MALFORMAT);
  }
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `max_c`

```
    char min_c;
    char max_c;
    char end_c;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `max_n`

```
    unsigned long min_n;
    unsigned long max_n = 0;
    unsigned long step_n = 0;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `memcpy`

```

  memcpy(pat->content.Set.elements[0], fixed, len);
  pat->content.Set.elements[0][len] = 0;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `memory`

```
  if(!pat->content.Set.elements)
    return GLOBERROR("out of memory", 0, CURLE_OUT_OF_MEMORY);

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `min_c`

```
    /* character range detected */
    char min_c;
    char max_c;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `min_n`

```
    /* numeric range detected */
    unsigned long min_n;
    unsigned long max_n = 0;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `msnprintf`

```
      if(glob_expand->pos) {
        msnprintf(text, sizeof(text), "%s in URL position %zu:\n%s\n%*s^",
                  glob_expand->error,
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `multiply`

```

/* multiply
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)


## N

### `NULL`

```
  pat->content.Set.ptr_s = 0;
  pat->content.Set.elements = NULL;
  pat->globindex = globindex;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `NumRange`

```

    pat->type = UPTNumRange;
    pat->content.NumRange.padlength = 0;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `nested`

```
    case '{':
    case '[':                   /* no nested expressions at this time */
      return GLOBERROR("nested brace", *posp, CURLE_URL_MALFORM...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `new`

```
      if(pat->content.Set.elements) {
        char **new_arr = realloc(pat->content.Set.elements,
                                 (size_t)(pat->conte...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `new_arr`

```
      if(pat->content.Set.elements) {
        char **new_arr = realloc(pat->content.Set.elements,
                                 (size_t)(pat->conte...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `next`

```
  /* processes a set expression with the point behind the opening '{'
     ','-separated elements are collected until the next closing '}'
  */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `not`

```
    if(sum/with != *amount)
      return 1; /* did not fit, bail out */
#endif
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `num`

```
     - char range: e.g. "a-z]", "B-Q]"
     - num range: e.g. "0-9]", "17-2000]"
     - num range with leading zeros: e.g. "001-999]"
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `numbuf`

```
{
  char numbuf[18];
  char *appendthis = (char *)"";
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `numeric`

```
  else if(ISDIGIT(*pattern)) {
    /* numeric range detected */
    unsigned long min_n;
```

[↑ Back to docs](tool_urlglob_c_docs.md)


## O

### `only`

```

      /* only allow \ to escape known "special letters" */
      if(*pattern == '\\' &&
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `opattern`

```
  char *pattern = *patternp;
  char *opattern = pattern;
  size_t opos = *posp-1;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `open`

```
{
  /* processes a set expression with the point behind the opening '{'
     ','-separated elements are collected until the next closing '}'
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `opening`

```
{
  /* processes a set expression with the point behind the opening '{'
     ','-separated elements are collected until the next closing '}'
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `opos`

```
  char *opattern = pattern;
  size_t opos = *posp-1;

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `our`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `out`

```
  if(!pat->content.Set.elements)
    return GLOBERROR("out of memory", 0, CURLE_OUT_OF_MEMORY);

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `output`

```
      else {
        /* #[num] out of range, use the #[num] in the output */
        filename = ptr;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `over`

```
 *
 * Multiplies and checks for overflow.
 */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `overflow`

```
 *
 * Multiplies and checks for overflow.
 */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `own`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_urlglob_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `padding`

```
        c++;
        ++pat->content.NumRange.padlength; /* padding length is set for all
                                              instances of th...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `padlength`

```
    pat->type = UPTNumRange;
    pat->content.NumRange.padlength = 0;

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `pass`

```
      if(*pattern == '}') {
        pattern++; /* pass the closing brace */
        done = TRUE;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `pat`

```
{
  struct URLPattern *pat = &glob->pattern[glob->size];
  pat->type = UPTSet;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `pattern`

```
{
  struct URLPattern *pat = &glob->pattern[glob->size];
  pat->type = UPTSet;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `patternp`

```

static CURLcode glob_set(struct URLGlob *glob, char **patternp,
                         size_t *posp, curl_off_t *amount,
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `patterns`

```
  pat = &glob->pattern[glob->size];
  /* patterns 0,1,2,... correspond to size=1,3,5,... */
  pat->type = UPTSet;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `peek_ipv6`

```

static bool peek_ipv6(const char *str, size_t *skip)
{
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `point`

```
{
  /* processes a set expression with the point behind the opening '{'
     ','-separated elements are collected until the next closing '}'
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `pos`

```
#define GLOBERROR(string, column, code) \
  glob->error = string, glob->pos = column, code

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `position`

```

  *patternp = pattern; /* return with the new position */
  return CURLE_OK;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `posp`

```
static CURLcode glob_set(struct URLGlob *glob, char **patternp,
                         size_t *posp, curl_off_t *amount,
                         in...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `potential`

```
  /*
   * Scan for a potential IPv6 literal.
   * - Valid globs contain a hyphen and <= 1 colon.
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `prefix`

```

  /* ask to "guess scheme" as then it works without an https:// prefix */
  rc = curl_url_set(u, CURLUPART_URL, hostname, CURLU_GUESS_SCHEME);
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `printf`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `process`

```
{
  /* processes a set expression with the point behind the opening '{'
     ','-separated elements are collected until the next closing '}'
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `processes`

```
{
  /* processes a set expression with the point behind the opening '{'
     ','-separated elements are collected until the next closing '}'
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `processing`

```
  /* processes a literal string component of a URL
     special characters '{' and '[' branch to set/range processing functions
   */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `ptr`

```
  pat->content.Set.size = 1;
  pat->content.Set.ptr_s = 0;
  pat->globindex = -1;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `ptr_c`

```
    pat->content.CharRange.step = (int)step;
    pat->content.CharRange.ptr_c = pat->content.CharRange.min_c = min_c;
    pat->content.CharRange.max_c...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `ptr_n`

```
       are within 31 bits */
    pat->content.NumRange.ptr_n = pat->content.NumRange.min_n = min_n;
    pat->content.NumRange.max_n = max_n;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `ptr_s`

```
  pat->content.Set.size = 1;
  pat->content.Set.ptr_s = 0;
  pat->globindex = -1;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_urlglob_c_docs.md)


## R

### `range`

```
      if(multiply(amount, pat->content.Set.size + 1))
        return GLOBERROR("range overflow", 0, CURLE_URL_MALFORMAT);

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `ranges`

```

    /* implement a counter over the index ranges of all patterns, starting
       with the rightmost pattern */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `realloc`

```
      if(pat->content.Set.elements) {
        char **new_arr = realloc(pat->content.Set.elements,
                                 (size_t)(pat->conte...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `res`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `result`

```

CURLcode glob_match_url(char **result, char *filename, struct URLGlob *glob)
{
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `return`

```
  if(!pat->content.Set.elements)
    return GLOBERROR("out of memory", 0, CURLE_OUT_OF_MEMORY);

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `rightmost`

```
    /* implement a counter over the index ranges of all patterns, starting
       with the rightmost pattern */
    for(i = 0; carry && (i < glob->siz...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `run`

```
    }
    if(carry) {         /* first pattern ptr has run into overflow, done! */
      return CURLE_OK;
```

[↑ Back to docs](tool_urlglob_c_docs.md)


## S

### `SANITIZE_ALLOW_PATH`

```
    SANITIZEcode sc = sanitize_file_name(&sanitized, curlx_dyn_ptr(&dyn),
                                         (SANITIZE_ALLOW_PATH |
            ...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `SANITIZE_ALLOW_RESERVED`

```
                                         (SANITIZE_ALLOW_PATH |
                                          SANITIZE_ALLOW_RESERVED));
    curlx_dyn_fre...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `SANITIZEcode`

```
    char *sanitized;
    SANITIZEcode sc = sanitize_file_name(&sanitized, curlx_dyn_ptr(&dyn),
                                         (SANITIZE_ALLO...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `Scan`

```
  /*
   * Scan for a potential IPv6 literal.
   * - Valid globs contain a hyphen and <= 1 colon.
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `Set`

```
  struct URLPattern *pat = &glob->pattern[glob->size];
  pat->type = UPTSet;
  pat->content.Set.size = 1;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `same`

```
  /*
   * We can deal with any-size, just make a buffer with the same length
   * as the specified URL!
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `sanitize_file_name`

```
    char *sanitized;
    SANITIZEcode sc = sanitize_file_name(&sanitized, curlx_dyn_ptr(&dyn),
                                         (SANITIZE_ALLO...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `sanitized`

```
  {
    char *sanitized;
    SANITIZEcode sc = sanitize_file_name(&sanitized, curlx_dyn_ptr(&dyn),
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `scheme`

```

  /* ask to "guess scheme" as then it works without an https:// prefix */
  rc = curl_url_set(u, CURLUPART_URL, hostname, CURLU_GUESS_SCHEME);
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `send`

```

      /* send error description to the error-stream */
      fprintf(error, "curl: (%d) %s\n", res, t);
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `separated`

```
  /* processes a set expression with the point behind the opening '{'
     ','-separated elements are collected until the next closing '}'
  */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `set`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `since`

```

      /* add 1 to size since it will be incremented below */
      if(multiply(amount, pat->content.Set.size + 1))
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `single`

```
    if(sublen) {
      /* we got a literal string, add it as a single-item list */
      *buf = '\0';
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `situation`

```
          if(errno)
            /* over/underflow situation */
            endp = NULL;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `size`

```

static CURLcode glob_fixed(struct URLGlob *glob, char *fixed, size_t len)
{
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `size_t`

```

static CURLcode glob_fixed(struct URLGlob *glob, char *fixed, size_t len)
{
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `sizeof`

```

  pat->content.Set.elements = malloc(sizeof(char *));

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `skip`

```

    case '\\':                          /* escaped character, skip '\' */
      if(pattern[1]) {
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `special`

```
  /* processes a literal string component of a URL
     special characters '{' and '[' branch to set/range processing functions
   */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `specification`

```
  else
    return GLOBERROR("bad range specification", *posp, CURLE_URL_MALFORMAT);

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `specified`

```
    if(*pattern == '0') {
      /* leading zero specified, count them! */
      c = pattern;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `sscanf`

```

    rc = sscanf(pattern, "%c-%c%c", &min_c, &max_c, &end_c);

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `starting`

```

    /* implement a counter over the index ranges of all patterns, starting
       with the rightmost pattern */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `static`

```

static CURLcode glob_fixed(struct URLGlob *glob, char *fixed, size_t len)
{
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `step`

```
    char end_c;
    unsigned long step = 1;

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `step_n`

```
    unsigned long max_n = 0;
    unsigned long step_n = 0;
    char *endp;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `still`

```
    switch(*pattern) {
    case '\0':                  /* URL ended while set was still open */
      return GLOBERROR("unmatched brace", opos, CURLE_...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `storage`

```

  /* We cannot use the glob_buffer for storage since the filename may be
   * longer than the URL we use.
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `strchr`

```
  CURLU *u;
  char *endbr = strchr(str, ']');
  size_t hlen;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `strdup`

```
      pat->content.Set.elements[pat->content.Set.size] =
        strdup(glob->glob_buffer);
      if(!pat->content.Set.elements[pat->content.Set.size]...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `stream`

```

      /* send error description to the error-stream */
      fprintf(error, "curl: (%d) %s\n", res, t);
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `string`

```

#define GLOBERROR(string, column, code) \
  glob->error = string, glob->pos = column, code
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `strlen`

```

  glob_buffer = malloc(strlen(url) + 1);
  if(!glob_buffer)
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `strtoul`

```
        errno = 0;
        step = strtoul(&pattern[4], &endp, 10);
        if(errno || &pattern[4] == endp || *endp != ']')
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `struct`

```

static CURLcode glob_fixed(struct URLGlob *glob, char *fixed, size_t len)
{
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `sublen`

```
    char *buf = glob->glob_buffer;
    size_t sublen = 0;
    while(*pattern && *pattern != '{') {
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `sum`

```
{
  curl_off_t sum;
  DEBUGASSERT(*amount >= 0);
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `sure`

```

    /* typecasting to ints are fine here since we make sure above that we
       are within 31 bits */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `switch`

```
  while(!done) {
    switch(*pattern) {
    case '\0':                  /* URL ended while set was still open */
```

[↑ Back to docs](tool_urlglob_c_docs.md)


## T

### `TRUE`

```
        pattern++; /* pass the closing brace */
        done = TRUE;
        continue;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `text`

```
    if(error && glob_expand->error) {
      char text[512];
      const char *t;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `than`

```
  /* We cannot use the glob_buffer for storage since the filename may be
   * longer than the URL we use.
   */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `that`

```

    /* if there was a ":[num]" thing, use that as step or else use 1 */
    pat->content.CharRange.step = (int)step;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `them`

```
    if(*pattern == '0') {
      /* leading zero specified, count them! */
      c = pattern;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `then`

```
      else if(end_c != ']')
        /* then this is wrong */
        rc = 0;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `there`

```

    /* if there was a ":[num]" thing, use that as step or else use 1 */
    pat->content.CharRange.step = (int)step;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `thing`

```

    /* if there was a ":[num]" thing, use that as step or else use 1 */
    pat->content.CharRange.step = (int)step;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `time`

```
    case '{':
    case '[':                   /* no nested expressions at this time */
      return GLOBERROR("nested brace", *posp, CURLE_URL_MALFORM...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `too`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `tool_cfgable`

```
#include "curlx.h"
#include "tool_cfgable.h"
#include "tool_doswin.h"
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `tool_doswin`

```
#include "tool_cfgable.h"
#include "tool_doswin.h"
#include "tool_urlglob.h"
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `tool_stderr`

```
        default:
          fprintf(tool_stderr, "internal error: invalid pattern type (%d)\n",
                  (int)pat->type);
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `tool_urlglob`

```
#include "tool_doswin.h"
#include "tool_urlglob.h"
#include "tool_vms.h"
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `tool_vms`

```
#include "tool_urlglob.h"
#include "tool_vms.h"
#include "dynbuf.h"
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `type`

```
  struct URLPattern *pat = &glob->pattern[glob->size];
  pat->type = UPTSet;
  pat->content.Set.size = 1;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `typecasting`

```

    /* typecasting to ints are fine here since we make sure above that we
       are within 31 bits */
```

[↑ Back to docs](tool_urlglob_c_docs.md)


## U

### `UPTCharRange`

```

    pat->type = UPTCharRange;

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `UPTNumRange`

```

    pat->type = UPTNumRange;
    pat->content.NumRange.padlength = 0;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `UPTSet`

```
  struct URLPattern *pat = &glob->pattern[glob->size];
  pat->type = UPTSet;
  pat->content.Set.size = 1;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `URL`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `URLGlob`

```

static CURLcode glob_fixed(struct URLGlob *glob, char *fixed, size_t len)
{
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `URLPattern`

```
{
  struct URLPattern *pat = &glob->pattern[glob->size];
  pat->type = UPTSet;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `underflow`

```
          if(errno)
            /* over/underflow situation */
            endp = NULL;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `unexpected`

```
    case ']':                           /* illegal closing bracket */
      return GLOBERROR("unexpected close bracket", *posp, CURLE_URL_MALFORMAT);

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `unmatched`

```
    case '\0':                  /* URL ended while set was still open */
      return GLOBERROR("unmatched brace", opos, CURLE_URL_MALFORMAT);

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `unsigned`

```
    char end_c;
    unsigned long step = 1;

```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `until`

```
  /* processes a set expression with the point behind the opening '{'
     ','-separated elements are collected until the next closing '}'
  */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `urllen`

```
  }
  glob_expand->urllen = strlen(url);
  glob_expand->glob_buffer = glob_buffer;
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `urlnum`

```

CURLcode glob_url(struct URLGlob **glob, char *url, curl_off_t *urlnum,
                  FILE *error)
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_urlglob_c_docs.md)


## V

### `Valid`

```
   * Scan for a potential IPv6 literal.
   * - Valid globs contain a hyphen and <= 1 colon.
   * - IPv6 literals contain no hyphens and >= 2 colons.
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `void`

```

void glob_cleanup(struct URLGlob *glob)
{
```

[↑ Back to docs](tool_urlglob_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `was`

```
    switch(*pattern) {
    case '\0':                  /* URL ended while set was still open */
      return GLOBERROR("unmatched brace", opos, CURLE_...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `well`

```
     - num range with leading zeros: e.g. "001-999]"
     expression is checked for well-formedness and collected until the next ']'
  */
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `while`

```

  while(!done) {
    switch(*pattern) {
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `will`

```

      /* add 1 to size since it will be incremented below */
      if(multiply(amount, pat->content.Set.size + 1))
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `with`

```
 */
static int multiply(curl_off_t *amount, curl_off_t with)
{
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `within`

```
      if(opattern == pattern)
        return GLOBERROR("empty string within braces", *posp,
                         CURLE_URL_MALFORMAT);
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `without`

```

  /* ask to "guess scheme" as then it works without an https:// prefix */
  rc = curl_url_set(u, CURLUPART_URL, hostname, CURLU_GUESS_SCHEME);
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `works`

```

  /* ask to "guess scheme" as then it works without an https:// prefix */
  rc = curl_url_set(u, CURLUPART_URL, hostname, CURLU_GUESS_SCHEME);
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `wrong`

```
      else if(end_c != ']')
        /* then this is wrong */
        rc = 0;
```

[↑ Back to docs](tool_urlglob_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_urlglob_c_docs.md)


## Z

### `zero`

```
     - num range: e.g. "0-9]", "17-2000]"
     - num range with leading zeros: e.g. "001-999]"
     expression is checked for well-formedness and coll...
```

[↑ Back to docs](tool_urlglob_c_docs.md)

### `zeros`

```
     - num range: e.g. "0-9]", "17-2000]"
     - num range with leading zeros: e.g. "001-999]"
     expression is checked for well-formedness and coll...
```

[↑ Back to docs](tool_urlglob_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
