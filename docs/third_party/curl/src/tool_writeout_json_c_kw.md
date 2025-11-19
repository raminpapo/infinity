# Keywords Index: tool_writeout_json.c

**Source:** `third_party/curl/src/tool_writeout_json.c`
**Total Keywords:** 184

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `act`

```
  /* The variables are sorted in alphabetical order but as a special case
     curl_version (which is not actually a --write-out variable) is last. */...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `actually`

```
  /* The variables are sorted in alphabetical order but as a special case
     curl_version (which is not actually a --write-out variable) is last. */...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `alphabetical`

```

  /* The variables are sorted in alphabetical order but as a special case
     curl_version (which is not actually a --write-out variable) is last. *...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `amount`

```
                                       prev))) {
    if(header->amount > 1) {
      if(!header->index) {
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `assignment`

```
#ifdef _MSC_VER
/* warning C4706: assignment within conditional expression */
#pragma warning(disable:4706)
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `bool`

```
int jsonquoted(const char *in, size_t len,
               struct curlx_dynbuf *out, bool lowercase)
{
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `break`

```
      result = curlx_dyn_addn(out, "\\\\", 2);
      break;
    case '\"':
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `buffer`

```
/* provide the given string in dynbuf as a quoted json string, but without the
   outer quotes. The buffer is not inited by this function.

```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## C

### `C4706`

```
#ifdef _MSC_VER
/* warning C4706: assignment within conditional expression */
#pragma warning(disable:4706)
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `CURLE_OK`

```
  const unsigned char *in_end = &i[len];
  CURLcode result = CURLE_OK;

```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `CURLH_HEADER`

```
  fputc('{', stream);
  while((header = curl_easy_nextheader(per->curl, CURLH_HEADER, -1,
                                       prev))) {
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `CURLcode`

```
  const unsigned char *in_end = &i[len];
  CURLcode result = CURLE_OK;

```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `case`

```
int jsonquoted(const char *in, size_t len,
               struct curlx_dynbuf *out, bool lowercase)
{
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `char`

```
*/
int jsonquoted(const char *in, size_t len,
               struct curlx_dynbuf *out, bool lowercase)
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `conditional`

```
#ifdef _MSC_VER
/* warning C4706: assignment within conditional expression */
#pragma warning(disable:4706)
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `const`

```
*/
int jsonquoted(const char *in, size_t len,
               struct curlx_dynbuf *out, bool lowercase)
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `curl_easy_header`

```
          fputc(',', stream);
          if(curl_easy_header(per->curl, name, i, CURLH_HEADER,
                              -1, &header))
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `curl_easy_nextheader`

```
  fputc('{', stream);
  while((header = curl_easy_nextheader(per->curl, CURLH_HEADER, -1,
                                       prev))) {
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `curl_header`

```
{
  struct curl_header *header;
  struct curl_header *prev = NULL;
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `curl_version`

```
  /* The variables are sorted in alphabetical order but as a special case
     curl_version (which is not actually a --write-out variable) is last. */...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `curlx`

```
/* use our own printf() functions */
#include "curlx.h"
#include "tool_cfgable.h"
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `curlx_dyn_addf`

```
      if(*i < 32)
        result = curlx_dyn_addf(out, "\\u%04x", *i);
      else {
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `curlx_dyn_addn`

```
    case '\\':
      result = curlx_dyn_addn(out, "\\\\", 2);
      break;
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `curlx_dyn_free`

```
  }
  curlx_dyn_free(&out);
}
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `curlx_dyn_init`

```
  struct curlx_dynbuf out;
  curlx_dyn_init(&out, MAX_JSON_STRING);

```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `curlx_dyn_len`

```
    fputc('\"', stream);
    if(curlx_dyn_len(&out))
      fputs(curlx_dyn_ptr(&out), stream);
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `curlx_dyn_ptr`

```
    if(curlx_dyn_len(&out))
      fputs(curlx_dyn_ptr(&out), stream);
    fputc('\"', stream);
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `curlx_dynbuf`

```
int jsonquoted(const char *in, size_t len,
               struct curlx_dynbuf *out, bool lowercase)
{
```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `default`

```
      break;
    default:
      if(*i < 32)
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `define`

```

#define ENABLE_CURLX_PRINTF

```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `disable`

```
/* warning C4706: assignment within conditional expression */
#pragma warning(disable:4706)
#endif
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `dynbuf`

```

/* provide the given string in dynbuf as a quoted json string, but without the
   outer quotes. The buffer is not inited by this function.
```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## E

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF

```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `else`

```
        result = curlx_dyn_addf(out, "\\u%04x", *i);
      else {
        char o = (char)*i;
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `endif`

```
#pragma warning(disable:4706)
#endif

```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `entry`

```
      if(!header->index) {
        /* act on the 0-index entry and pull the others in, then output in a
           JSON list */
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `error`

```

   Return 0 on success, non-zero on error.
*/
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `expression`

```
#ifdef _MSC_VER
/* warning C4706: assignment within conditional expression */
#pragma warning(disable:4706)
```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## F

### `FALSE`

```
  fprintf(stream, "\"curl_version\":");
  jsonWriteString(stream, curl_version(), FALSE);
  fprintf(stream, "}");
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `FILE`

```

void jsonWriteString(FILE *stream, const char *in, bool lowercase)
{
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `for`

```

  for(; (i < in_end) && !result; i++) {
    switch(*i) {
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `fprintf`

```
     curl_version (which is not actually a --write-out variable) is last. */
  fprintf(stream, "\"curl_version\":");
  jsonWriteString(stream, curl_ve...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `fputc`

```
  if(!jsonquoted(in, strlen(in), &out, lowercase)) {
    fputc('\"', stream);
    if(curlx_dyn_len(&out))
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `fputs`

```
    if(curlx_dyn_len(&out))
      fputs(curlx_dyn_ptr(&out), stream);
    fputc('\"', stream);
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `function`

```

/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `functions`

```

/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## G

### `given`

```

/* provide the given string in dynbuf as a quoted json string, but without the
   outer quotes. The buffer is not inited by this function.
```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `header`

```

void headerJSON(FILE *stream, struct per_transfer *per)
{
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `ifdef`

```

#ifdef _MSC_VER
/* warning C4706: assignment within conditional expression */
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `in_end`

```
  const unsigned char *i = (unsigned char *)in;
  const unsigned char *in_end = &i[len];
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `index`

```
    if(header->amount > 1) {
      if(!header->index) {
        /* act on the 0-index entry and pull the others in, then output in a
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `inited`

```
/* provide the given string in dynbuf as a quoted json string, but without the
   outer quotes. The buffer is not inited by this function.

```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `int`

```

/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## J

### `JSON`

```

#define MAX_JSON_STRING 100000

```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `json`

```
#include "tool_cfgable.h"
#include "tool_writeout_json.h"
#include "tool_writeout.h"
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `jsonquoted`

```
*/
int jsonquoted(const char *in, size_t len,
               struct curlx_dynbuf *out, bool lowercase)
```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `last`

```
  /* The variables are sorted in alphabetical order but as a special case
     curl_version (which is not actually a --write-out variable) is last. */...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `len`

```
*/
int jsonquoted(const char *in, size_t len,
               struct curlx_dynbuf *out, bool lowercase)
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `list`

```
        /* act on the 0-index entry and pull the others in, then output in a
           JSON list */
        size_t a = header->amount;
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `locale`

```
        if(lowercase && (o >= 'A' && o <= 'Z'))
          /* do not use tolower() since that is locale specific */
          o |= ('a' - 'A');
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `lowercase`

```
int jsonquoted(const char *in, size_t len,
               struct curlx_dynbuf *out, bool lowercase)
{
```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## M

### `MAX_JSON_STRING`

```

#define MAX_JSON_STRING 100000

```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `mappings`

```

void ourWriteOutJSON(FILE *stream, const struct writeoutvar mappings[],
                     size_t nentries,
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## N

### `NULL`

```
  struct curl_header *header;
  struct curl_header *prev = NULL;

```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `name`

```
        size_t i = 0;
        char *name = header->name;
        if(prev)
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `nentries`

```
void ourWriteOutJSON(FILE *stream, const struct writeoutvar mappings[],
                     size_t nentries,
                     struct per_transfer...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `non`

```

   Return 0 on success, non-zero on error.
*/
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `not`

```
/* provide the given string in dynbuf as a quoted json string, but without the
   outer quotes. The buffer is not inited by this function.

```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `order`

```

  /* The variables are sorted in alphabetical order but as a special case
     curl_version (which is not actually a --write-out variable) is last. *...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `others`

```
      if(!header->index) {
        /* act on the 0-index entry and pull the others in, then output in a
           JSON list */
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `our`

```

/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `out`

```
#include "tool_cfgable.h"
#include "tool_writeout_json.h"
#include "tool_writeout.h"
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `outer`

```
/* provide the given string in dynbuf as a quoted json string, but without the
   outer quotes. The buffer is not inited by this function.

```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `output`

```
      if(!header->index) {
        /* act on the 0-index entry and pull the others in, then output in a
           JSON list */
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `own`

```

/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `per`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `per_result`

```
                     size_t nentries,
                     struct per_transfer *per, CURLcode per_result)
{
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `per_transfer`

```
                     size_t nentries,
                     struct per_transfer *per, CURLcode per_result)
{
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `pragma`

```
/* warning C4706: assignment within conditional expression */
#pragma warning(disable:4706)
#endif
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `prev`

```
  struct curl_header *header;
  struct curl_header *prev = NULL;

```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `printf`

```

/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `provide`

```

/* provide the given string in dynbuf as a quoted json string, but without the
   outer quotes. The buffer is not inited by this function.
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `pull`

```
      if(!header->index) {
        /* act on the 0-index entry and pull the others in, then output in a
           JSON list */
```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## Q

### `quoted`

```

/* provide the given string in dynbuf as a quoted json string, but without the
   outer quotes. The buffer is not inited by this function.
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `quotes`

```
/* provide the given string in dynbuf as a quoted json string, but without the
   outer quotes. The buffer is not inited by this function.

```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## R

### `Return`

```

   Return 0 on success, non-zero on error.
*/
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `result`

```
  const unsigned char *in_end = &i[len];
  CURLcode result = CURLE_OK;

```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `return`

```
  if(result)
    return (int)result;
  return 0;
```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `since`

```
        if(lowercase && (o >= 'A' && o <= 'Z'))
          /* do not use tolower() since that is locale specific */
          o |= ('a' - 'A');
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `size_t`

```
*/
int jsonquoted(const char *in, size_t len,
               struct curlx_dynbuf *out, bool lowercase)
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `sorted`

```

  /* The variables are sorted in alphabetical order but as a special case
     curl_version (which is not actually a --write-out variable) is last. *...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `special`

```

  /* The variables are sorted in alphabetical order but as a special case
     curl_version (which is not actually a --write-out variable) is last. *...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `specific`

```
        if(lowercase && (o >= 'A' && o <= 'Z'))
          /* do not use tolower() since that is locale specific */
          o |= ('a' - 'A');
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `stream`

```

void jsonWriteString(FILE *stream, const char *in, bool lowercase)
{
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `string`

```

/* provide the given string in dynbuf as a quoted json string, but without the
   outer quotes. The buffer is not inited by this function.
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `strlen`

```

  if(!jsonquoted(in, strlen(in), &out, lowercase)) {
    fputc('\"', stream);
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `struct`

```
int jsonquoted(const char *in, size_t len,
               struct curlx_dynbuf *out, bool lowercase)
{
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `success`

```

   Return 0 on success, non-zero on error.
*/
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `switch`

```
  for(; (i < in_end) && !result; i++) {
    switch(*i) {
    case '\\':
```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## T

### `TRUE`

```
          fputs(",\n", stream);
        jsonWriteString(stream, header->name, TRUE);
        fputc(':', stream);
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `that`

```
        if(lowercase && (o >= 'A' && o <= 'Z'))
          /* do not use tolower() since that is locale specific */
          o |= ('a' - 'A');
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `then`

```
      if(!header->index) {
        /* act on the 0-index entry and pull the others in, then output in a
           JSON list */
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `tolower`

```
        if(lowercase && (o >= 'A' && o <= 'Z'))
          /* do not use tolower() since that is locale specific */
          o |= ('a' - 'A');
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `tool_cfgable`

```
#include "curlx.h"
#include "tool_cfgable.h"
#include "tool_writeout_json.h"
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `tool_writeout`

```
#include "tool_cfgable.h"
#include "tool_writeout_json.h"
#include "tool_writeout.h"
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `tool_writeout_json`

```
#include "tool_cfgable.h"
#include "tool_writeout_json.h"
#include "tool_writeout.h"
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `true`

```
    if(mappings[i].writefunc &&
       mappings[i].writefunc(stream, &mappings[i], per, per_result, true))
      fputs(",", stream);
```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `unsigned`

```
{
  const unsigned char *i = (unsigned char *)in;
  const unsigned char *in_end = &i[len];
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## V

### `value`

```
        do {
          jsonWriteString(stream, header->value, FALSE);
          if(++i >= a)
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `variable`

```

  /* The variables are sorted in alphabetical order but as a special case
     curl_version (which is not actually a --write-out variable) is last. *...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `variables`

```

  /* The variables are sorted in alphabetical order but as a special case
     curl_version (which is not actually a --write-out variable) is last. *...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `void`

```

void jsonWriteString(FILE *stream, const char *in, bool lowercase)
{
```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `warning`

```
#ifdef _MSC_VER
/* warning C4706: assignment within conditional expression */
#pragma warning(disable:4706)
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `while`

```
  fputc('{', stream);
  while((header = curl_easy_nextheader(per->curl, CURLH_HEADER, -1,
                                       prev))) {
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `within`

```
#ifdef _MSC_VER
/* warning C4706: assignment within conditional expression */
#pragma warning(disable:4706)
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `without`

```

/* provide the given string in dynbuf as a quoted json string, but without the
   outer quotes. The buffer is not inited by this function.
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `write`

```
#include "tool_cfgable.h"
#include "tool_writeout_json.h"
#include "tool_writeout.h"
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `writefunc`

```
  for(i = 0; i < nentries; i++) {
    if(mappings[i].writefunc &&
       mappings[i].writefunc(stream, &mappings[i], per, per_result, true))
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `writeoutvar`

```

void ourWriteOutJSON(FILE *stream, const struct writeoutvar mappings[],
                     size_t nentries,
```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_writeout_json_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_writeout_json_c_docs.md)


## Z

### `zero`

```

   Return 0 on success, non-zero on error.
*/
```

[↑ Back to docs](tool_writeout_json_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
