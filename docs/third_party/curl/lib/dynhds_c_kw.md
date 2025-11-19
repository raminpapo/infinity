# Keywords Index: dynhds.c

**Source:** `third_party/curl/lib/dynhds.c`
**Total Keywords:** 177

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dynhds_c_docs.md)

### `again`

```
        }
        --i; /* do this index again */
      }
```

[↑ Back to docs](dynhds_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynhds_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynhds_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynhds_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynhds_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dynhds_c_docs.md)

### `bool`

```

bool Curl_dynhds_contains(struct dynhds *dynhds,
                          const char *name, size_t namelen)
```

[↑ Back to docs](dynhds_c_docs.md)

### `break`

```
      if(!ISBLANK(*p))
        break;
    }
```

[↑ Back to docs](dynhds_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynhds_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
    if(!dynhds->hds_len)
      return CURLE_BAD_FUNCTION_ARGUMENT;

```

[↑ Back to docs](dynhds_c_docs.md)

### `CURLE_OK`

```
  dynhds->strs_len += namelen + valuelen;
  result = CURLE_OK;

```

[↑ Back to docs](dynhds_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  struct dynhds_entry *entry = NULL;
  CURLcode result = CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](dynhds_c_docs.md)

### `CURLcode`

```

CURLcode Curl_dynhds_add(struct dynhds *dynhds,
                         const char *name, size_t namelen,
```

[↑ Back to docs](dynhds_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_dyn_addf`

```
  for(i = 0; i < dynhds->hds_len; ++i) {
    result = Curl_dyn_addf(dbuf, "%.*s: %.*s\r\n",
               (int)dynhds->hds[i]->namelen, dynhds->hds[i...
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_dynhds_add`

```

CURLcode Curl_dynhds_add(struct dynhds *dynhds,
                         const char *name, size_t namelen,
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_dynhds_cadd`

```

CURLcode Curl_dynhds_cadd(struct dynhds *dynhds,
                          const char *name, const char *value)
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_dynhds_ccontains`

```

bool Curl_dynhds_ccontains(struct dynhds *dynhds, const char *name)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_dynhds_ccount_name`

```

size_t Curl_dynhds_ccount_name(struct dynhds *dynhds, const char *name)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_dynhds_cget`

```

struct dynhds_entry *Curl_dynhds_cget(struct dynhds *dynhds, const char *name)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_dynhds_contains`

```

bool Curl_dynhds_contains(struct dynhds *dynhds,
                          const char *name, size_t namelen)
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_dynhds_count`

```

size_t Curl_dynhds_count(struct dynhds *dynhds)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_dynhds_count_name`

```

size_t Curl_dynhds_count_name(struct dynhds *dynhds,
                              const char *name, size_t namelen)
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_dynhds_cremove`

```

size_t Curl_dynhds_cremove(struct dynhds *dynhds, const char *name)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_dynhds_free`

```

void Curl_dynhds_free(struct dynhds *dynhds)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_dynhds_get`

```

struct dynhds_entry *Curl_dynhds_getn(struct dynhds *dynhds, size_t n)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_dynhds_getn`

```

struct dynhds_entry *Curl_dynhds_getn(struct dynhds *dynhds, size_t n)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_dynhds_h1_add_line`

```

CURLcode Curl_dynhds_h1_add_line(struct dynhds *dynhds,
                                 const char *line, size_t line_len)
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_dynhds_h1_cadd_line`

```

CURLcode Curl_dynhds_h1_cadd_line(struct dynhds *dynhds, const char *line)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_dynhds_h1_dprint`

```

CURLcode Curl_dynhds_h1_dprint(struct dynhds *dynhds, struct dynbuf *dbuf)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_dynhds_init`

```

void Curl_dynhds_init(struct dynhds *dynhds, size_t max_entries,
                      size_t max_strs_size)
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_dynhds_remove`

```
{
  Curl_dynhds_remove(dynhds, name, namelen);
  return Curl_dynhds_add(dynhds, name, namelen, value, valuelen);
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_dynhds_reset`

```

void Curl_dynhds_reset(struct dynhds *dynhds)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_dynhds_set`

```

void Curl_dynhds_set_opts(struct dynhds *dynhds, int opts)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_dynhds_set_opts`

```

void Curl_dynhds_set_opts(struct dynhds *dynhds, int opts)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_dynhds_to_nva`

```

nghttp2_nv *Curl_dynhds_to_nva(struct dynhds *dynhds, size_t *pcount)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_safefree`

```
  }
  Curl_safefree(dynhds->hds);
  dynhds->hds_len = dynhds->hds_allc = dynhds->strs_len = 0;
```

[↑ Back to docs](dynhds_c_docs.md)

### `Curl_strntolower`

```
  if(opts & DYNHDS_OPT_LOWERCASE)
    Curl_strntolower(e->name, e->name, e->namelen);
  return e;
```

[↑ Back to docs](dynhds_c_docs.md)

### `calloc`

```
  DEBUGASSERT(value);
  e = calloc(1, sizeof(*e) + namelen + valuelen + 2);
  if(!e)
```

[↑ Back to docs](dynhds_c_docs.md)

### `char`

```
static struct dynhds_entry *
entry_new(const char *name, size_t namelen,
          const char *value, size_t valuelen, int opts)
```

[↑ Back to docs](dynhds_c_docs.md)

### `colon`

```
    namelen = p - line;
    p++; /* move past the colon */
    for(i = namelen + 1; i < line_len; ++i, ++p) {
```

[↑ Back to docs](dynhds_c_docs.md)

### `const`

```
static struct dynhds_entry *
entry_new(const char *name, size_t namelen,
          const char *value, size_t valuelen, int opts)
```

[↑ Back to docs](dynhds_c_docs.md)

### `continuation`

```
    struct dynhds_entry *e, *e2;
    /* header continuation, yikes! */
    if(!dynhds->hds_len)
```

[↑ Back to docs](dynhds_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dynhds_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynhds_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynhds_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynhds_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](dynhds_c_docs.md)

### `curl_printf`

```
#endif /* USE_NGHTTP2 */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](dynhds_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"
#include "dynhds.h"
```

[↑ Back to docs](dynhds_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(name);
  DEBUGASSERT(value);
```

[↑ Back to docs](dynhds_c_docs.md)

### `DYNHDS_OPT_LOWERCASE`

```
  e->valuelen = valuelen;
  if(opts & DYNHDS_OPT_LOWERCASE)
    Curl_strntolower(e->name, e->name, e->namelen);
```

[↑ Back to docs](dynhds_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dynhds_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dynhds_c_docs.md)

### `dbuf`

```

CURLcode Curl_dynhds_h1_dprint(struct dynhds *dynhds, struct dynbuf *dbuf)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynhds_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynhds_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dynhds_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynhds_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynhds_c_docs.md)

### `dynbuf`

```

CURLcode Curl_dynhds_h1_dprint(struct dynhds *dynhds, struct dynbuf *dbuf)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `dynhds`

```
#include "curl_setup.h"
#include "dynhds.h"
#include "strcase.h"
```

[↑ Back to docs](dynhds_c_docs.md)

### `dynhds_entry`

```

static struct dynhds_entry *
entry_new(const char *name, size_t namelen,
```

[↑ Back to docs](dynhds_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dynhds_c_docs.md)

### `else`

```
  }
  else {
    p = memchr(line, ':', line_len);
```

[↑ Back to docs](dynhds_c_docs.md)

### `end`

```
#include <nghttp2/nghttp2.h>
#endif /* USE_NGHTTP2 */
#include "curl_printf.h"
```

[↑ Back to docs](dynhds_c_docs.md)

### `endif`

```
#include <nghttp2/nghttp2.h>
#endif /* USE_NGHTTP2 */
#include "curl_printf.h"
```

[↑ Back to docs](dynhds_c_docs.md)

### `entries`

```

void Curl_dynhds_init(struct dynhds *dynhds, size_t max_entries,
                      size_t max_strs_size)
```

[↑ Back to docs](dynhds_c_docs.md)

### `entry`

```

static struct dynhds_entry *
entry_new(const char *name, size_t namelen,
```

[↑ Back to docs](dynhds_c_docs.md)

### `entry_append`

```
static struct dynhds_entry *
entry_append(struct dynhds_entry *e,
             const char *value, size_t valuelen)
```

[↑ Back to docs](dynhds_c_docs.md)

### `entry_free`

```

static void entry_free(struct dynhds_entry *e)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `entry_new`

```
static struct dynhds_entry *
entry_new(const char *name, size_t namelen,
          const char *value, size_t valuelen, int opts)
```

[↑ Back to docs](dynhds_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dynhds_c_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynhds_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#ifdef USE_NGHTTP2
```

[↑ Back to docs](dynhds_c_docs.md)

### `flags`

```
    nva[i].valuelen = e->valuelen;
    nva[i].flags = NGHTTP2_NV_FLAG_NONE;
  }
```

[↑ Back to docs](dynhds_c_docs.md)

### `for`

```
    DEBUGASSERT(dynhds->hds);
    for(i = 0; i < dynhds->hds_len; ++i) {
      entry_free(dynhds->hds[i]);
```

[↑ Back to docs](dynhds_c_docs.md)

### `free`

```

static void entry_free(struct dynhds_entry *e)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](dynhds_c_docs.md)


## G

### `goto`

```
  if(!entry)
    goto out;

```

[↑ Back to docs](dynhds_c_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynhds_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dynhds_c_docs.md)

### `hds`

```
#include "curl_setup.h"
#include "dynhds.h"
#include "strcase.h"
```

[↑ Back to docs](dynhds_c_docs.md)

### `hds_allc`

```
  dynhds->hds = NULL;
  dynhds->hds_len = dynhds->hds_allc = dynhds->strs_len = 0;
  dynhds->max_entries = max_entries;
```

[↑ Back to docs](dynhds_c_docs.md)

### `hds_len`

```
  dynhds->hds = NULL;
  dynhds->hds_len = dynhds->hds_allc = dynhds->strs_len = 0;
  dynhds->max_entries = max_entries;
```

[↑ Back to docs](dynhds_c_docs.md)

### `header`

```
    struct dynhds_entry *e, *e2;
    /* header continuation, yikes! */
    if(!dynhds->hds_len)
```

[↑ Back to docs](dynhds_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynhds_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynhds_c_docs.md)


## I

### `ISBLANK`

```

    while(line_len && ISBLANK(line[0])) {
      ++line;
```

[↑ Back to docs](dynhds_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](dynhds_c_docs.md)

### `ifdef`

```
/* The last 3 #include files should be in this order */
#ifdef USE_NGHTTP2
#include <stdint.h>
```

[↑ Back to docs](dynhds_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dynhds_c_docs.md)

### `include`

```

#include "curl_setup.h"
#include "dynhds.h"
```

[↑ Back to docs](dynhds_c_docs.md)

### `index`

```
        }
        --i; /* do this index again */
      }
```

[↑ Back to docs](dynhds_c_docs.md)

### `int`

```
#ifdef USE_NGHTTP2
#include <stdint.h>
#include <nghttp2/nghttp2.h>
```

[↑ Back to docs](dynhds_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dynhds_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](dynhds_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#ifdef USE_NGHTTP2
```

[↑ Back to docs](dynhds_c_docs.md)

### `leave`

```
  e->namelen = namelen;
  e->value = p += namelen + 1; /* leave a \0 at the end of name */
  memcpy(p, value, valuelen);
```

[↑ Back to docs](dynhds_c_docs.md)

### `len`

```
static struct dynhds_entry *
entry_new(const char *name, size_t namelen,
          const char *value, size_t valuelen, int opts)
```

[↑ Back to docs](dynhds_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynhds_c_docs.md)

### `line`

```

CURLcode Curl_dynhds_h1_add_line(struct dynhds *dynhds,
                                 const char *line, size_t line_len)
```

[↑ Back to docs](dynhds_c_docs.md)

### `line_len`

```
CURLcode Curl_dynhds_h1_add_line(struct dynhds *dynhds,
                                 const char *line, size_t line_len)
{
```

[↑ Back to docs](dynhds_c_docs.md)


## M

### `max_entries`

```

void Curl_dynhds_init(struct dynhds *dynhds, size_t max_entries,
                      size_t max_strs_size)
```

[↑ Back to docs](dynhds_c_docs.md)

### `max_strs_size`

```
void Curl_dynhds_init(struct dynhds *dynhds, size_t max_entries,
                      size_t max_strs_size)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynhds_c_docs.md)

### `memchr`

```
  else {
    p = memchr(line, ':', line_len);
    if(!p)
```

[↑ Back to docs](dynhds_c_docs.md)

### `memcpy`

```
  e->name = p = ((char *)e) + sizeof(*e);
  memcpy(p, name, namelen);
  e->namelen = namelen;
```

[↑ Back to docs](dynhds_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](dynhds_c_docs.md)

### `memmove`

```
        if(len) {
          memmove(&dynhds->hds[i], &dynhds->hds[i + 1],
                  len * sizeof(dynhds->hds[i]));
```

[↑ Back to docs](dynhds_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynhds_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynhds_c_docs.md)

### `move`

```
    namelen = p - line;
    p++; /* move past the colon */
    for(i = namelen + 1; i < line_len; ++i, ++p) {
```

[↑ Back to docs](dynhds_c_docs.md)


## N

### `NGHTTP2_NV_FLAG_NONE`

```
    nva[i].valuelen = e->valuelen;
    nva[i].flags = NGHTTP2_NV_FLAG_NONE;
  }
```

[↑ Back to docs](dynhds_c_docs.md)

### `NULL`

```
  if(!e)
    return NULL;
  e->name = p = ((char *)e) + sizeof(*e);
```

[↑ Back to docs](dynhds_c_docs.md)

### `nallc`

```
  if(dynhds->hds_len + 1 >= dynhds->hds_allc) {
    size_t nallc = dynhds->hds_len + 16;
    struct dynhds_entry **nhds;
```

[↑ Back to docs](dynhds_c_docs.md)

### `name`

```
static struct dynhds_entry *
entry_new(const char *name, size_t namelen,
          const char *value, size_t valuelen, int opts)
```

[↑ Back to docs](dynhds_c_docs.md)

### `namelen`

```
static struct dynhds_entry *
entry_new(const char *name, size_t namelen,
          const char *value, size_t valuelen, int opts)
```

[↑ Back to docs](dynhds_c_docs.md)

### `nghttp2`

```
#include <stdint.h>
#include <nghttp2/nghttp2.h>
#endif /* USE_NGHTTP2 */
```

[↑ Back to docs](dynhds_c_docs.md)

### `nghttp2_nv`

```

nghttp2_nv *Curl_dynhds_to_nva(struct dynhds *dynhds, size_t *pcount)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `nhds`

```
#include "curl_setup.h"
#include "dynhds.h"
#include "strcase.h"
```

[↑ Back to docs](dynhds_c_docs.md)

### `nva`

```

nghttp2_nv *Curl_dynhds_to_nva(struct dynhds *dynhds, size_t *pcount)
{
```

[↑ Back to docs](dynhds_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynhds_c_docs.md)

### `opts`

```
entry_new(const char *name, size_t namelen,
          const char *value, size_t valuelen, int opts)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#ifdef USE_NGHTTP2
```

[↑ Back to docs](dynhds_c_docs.md)

### `out`

```
  if(!entry)
    goto out;

```

[↑ Back to docs](dynhds_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](dynhds_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynhds_c_docs.md)

### `past`

```
    namelen = p - line;
    p++; /* move past the colon */
    for(i = namelen + 1; i < line_len; ++i, ++p) {
```

[↑ Back to docs](dynhds_c_docs.md)

### `pcount`

```

nghttp2_nv *Curl_dynhds_to_nva(struct dynhds *dynhds, size_t *pcount)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dynhds_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dynhds_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynhds_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynhds_c_docs.md)

### `remaining`

```
        entry_free(dynhds->hds[i]);
        len = dynhds->hds_len - i; /* remaining entries */
        if(len) {
```

[↑ Back to docs](dynhds_c_docs.md)

### `result`

```
  struct dynhds_entry *entry = NULL;
  CURLcode result = CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](dynhds_c_docs.md)

### `return`

```
  if(!e)
    return NULL;
  e->name = p = ((char *)e) + sizeof(*e);
```

[↑ Back to docs](dynhds_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](dynhds_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dynhds_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dynhds_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynhds_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynhds_c_docs.md)

### `size_t`

```
static struct dynhds_entry *
entry_new(const char *name, size_t namelen,
          const char *value, size_t valuelen, int opts)
```

[↑ Back to docs](dynhds_c_docs.md)

### `sizeof`

```
  DEBUGASSERT(value);
  e = calloc(1, sizeof(*e) + namelen + valuelen + 2);
  if(!e)
```

[↑ Back to docs](dynhds_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynhds_c_docs.md)

### `static`

```

static struct dynhds_entry *
entry_new(const char *name, size_t namelen,
```

[↑ Back to docs](dynhds_c_docs.md)

### `stdint`

```
#ifdef USE_NGHTTP2
#include <stdint.h>
#include <nghttp2/nghttp2.h>
```

[↑ Back to docs](dynhds_c_docs.md)

### `strcase`

```
#include "dynhds.h"
#include "strcase.h"

```

[↑ Back to docs](dynhds_c_docs.md)

### `strlen`

```
{
  return Curl_dynhds_get(dynhds, name, strlen(name));
}
```

[↑ Back to docs](dynhds_c_docs.md)

### `strncasecompare`

```
    if(dynhds->hds[i]->namelen == namelen &&
       strncasecompare(dynhds->hds[i]->name, name, namelen)) {
      return dynhds->hds[i];
```

[↑ Back to docs](dynhds_c_docs.md)

### `strs_len`

```
  dynhds->hds = NULL;
  dynhds->hds_len = dynhds->hds_allc = dynhds->strs_len = 0;
  dynhds->max_entries = max_entries;
```

[↑ Back to docs](dynhds_c_docs.md)

### `struct`

```

static struct dynhds_entry *
entry_new(const char *name, size_t namelen,
```

[↑ Back to docs](dynhds_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynhds_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynhds_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynhds_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynhds_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynhds_c_docs.md)


## U

### `UNITTESTS`

```

#ifdef UNITTESTS
/* used by unit2602.c */
```

[↑ Back to docs](dynhds_c_docs.md)

### `USE_NGHTTP2`

```
/* The last 3 #include files should be in this order */
#ifdef USE_NGHTTP2
#include <stdint.h>
```

[↑ Back to docs](dynhds_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](dynhds_c_docs.md)

### `unit2602`

```
#ifdef UNITTESTS
/* used by unit2602.c */

```

[↑ Back to docs](dynhds_c_docs.md)

### `unsigned`

```
    DEBUGASSERT(e);
    nva[i].name = (unsigned char *)e->name;
    nva[i].namelen = e->namelen;
```

[↑ Back to docs](dynhds_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynhds_c_docs.md)

### `used`

```
#ifdef UNITTESTS
/* used by unit2602.c */

```

[↑ Back to docs](dynhds_c_docs.md)


## V

### `value`

```
entry_new(const char *name, size_t namelen,
          const char *value, size_t valuelen, int opts)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `valuelen`

```
entry_new(const char *name, size_t namelen,
          const char *value, size_t valuelen, int opts)
{
```

[↑ Back to docs](dynhds_c_docs.md)

### `valuelen2`

```
  struct dynhds_entry *e2;
  size_t valuelen2 = e->valuelen + 1 + valuelen;
  char *p;
```

[↑ Back to docs](dynhds_c_docs.md)

### `void`

```

static void entry_free(struct dynhds_entry *e)
{
```

[↑ Back to docs](dynhds_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dynhds_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dynhds_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynhds_c_docs.md)

### `while`

```

    while(line_len && ISBLANK(line[0])) {
      ++line;
```

[↑ Back to docs](dynhds_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dynhds_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynhds_c_docs.md)

### `yikes`

```
    struct dynhds_entry *e, *e2;
    /* header continuation, yikes! */
    if(!dynhds->hds_len)
```

[↑ Back to docs](dynhds_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynhds_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
