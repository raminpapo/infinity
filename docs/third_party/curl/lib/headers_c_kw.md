# Keywords Index: headers.c

**Source:** `third_party/curl/lib/headers.c`
**Total Keywords:** 353

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](headers_c_docs.md)

### `API`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_HEADERS_API)

```

[↑ Back to docs](headers_c_docs.md)

### `Adjust`

```
  /* ->name and ->value point into ->buffer (to keep the header allocation
     in a single memory block), which now potentially have moved. Adjust
  ...
```

[↑ Back to docs](headers_c_docs.md)

### `added`

```
  /* since this header block might move in the realloc below, it needs to
     first be unlinked from the list and then re-added again after the
     ...
```

[↑ Back to docs](headers_c_docs.md)

### `after`

```
  /* since this header block might move in the realloc below, it needs to
     first be unlinked from the list and then re-added again after the
     ...
```

[↑ Back to docs](headers_c_docs.md)

### `again`

```
  /* since this header block might move in the realloc below, it needs to
     first be unlinked from the list and then re-added again after the
     ...
```

[↑ Back to docs](headers_c_docs.md)

### `all`

```

/* Generate the curl_header struct for the user. This function MUST assign all
   struct fields in the output struct. */
```

[↑ Back to docs](headers_c_docs.md)

### `allocation`

```
    return CURLE_OUT_OF_MEMORY;
  /* ->name and ->value point into ->buffer (to keep the header allocation
     in a single memory block), which now p...
```

[↑ Back to docs](headers_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](headers_c_docs.md)

### `amount`

```
                                 size_t index,
                                 size_t amount,
                                 struct Curl_llist_elem...
```

[↑ Back to docs](headers_c_docs.md)

### `anchor`

```
  h->origin = (unsigned int)(hs->type | (1<<27));
  h->anchor = e;
}
```

[↑ Back to docs](headers_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](headers_c_docs.md)

### `anymore`

```
     be very tempting and then lead to the reserved bits not being reserved
     anymore. */
  h->origin = (unsigned int)(hs->type | (1<<27));
```

[↑ Back to docs](headers_c_docs.md)

### `append`

```
  /* insert this node into the list of headers */
  Curl_llist_append(&data->state.httphdrs, newhs, &newhs->node);
  data->state.prevhead = newhs;
```

[↑ Back to docs](headers_c_docs.md)

### `applications`

```
  /* this will randomly OR a reserved bit for the sole purpose of making it
     impossible for applications to do == comparisons, as that would other...
```

[↑ Back to docs](headers_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](headers_c_docs.md)

### `asked`

```
  if(nameindex == amount - 1)
    /* if the last or only occurrence is what's asked for, then we know it */
    hs = pick;
```

[↑ Back to docs](headers_c_docs.md)

### `assign`

```

/* Generate the curl_header struct for the user. This function MUST assign all
   struct fields in the output struct. */
```

[↑ Back to docs](headers_c_docs.md)

### `associated`

```
/*
 * Curl_headers_cleanup(). Free all stored headers and associated memory.
 */
```

[↑ Back to docs](headers_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](headers_c_docs.md)

### `avoid`

```
  if(data->conn && (data->conn->handler->protocol & PROTO_FAMILY_HTTP)) {
    /* avoid installing it twice */
    if(Curl_cwriter_get_by_name(data, hd...
```

[↑ Back to docs](headers_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](headers_c_docs.md)

### `before`

```
 * Curl_headers_push() gets passed a full HTTP header to store. It gets called
 * immediately before the header callback. The header is CRLF terminate...
```

[↑ Back to docs](headers_c_docs.md)

### `being`

```
     impossible for applications to do == comparisons, as that would otherwise
     be very tempting and then lead to the reserved bits not being rese...
```

[↑ Back to docs](headers_c_docs.md)

### `below`

```

  /* since this header block might move in the realloc below, it needs to
     first be unlinked from the list and then re-added again after the
```

[↑ Back to docs](headers_c_docs.md)

### `bit`

```
  h->index = index;
  /* this will randomly OR a reserved bit for the sole purpose of making it
     impossible for applications to do == comparisons,...
```

[↑ Back to docs](headers_c_docs.md)

### `bits`

```
     impossible for applications to do == comparisons, as that would otherwise
     be very tempting and then lead to the reserved bits not being rese...
```

[↑ Back to docs](headers_c_docs.md)

### `blanks`

```
      /* cannot unfold without a previous header. Instead of erroring, just
         pass the leading blanks. */
      while(hlen && ISBLANK(*header))...
```

[↑ Back to docs](headers_c_docs.md)

### `blen`

```
                                     struct Curl_cwriter *writer, int type,
                                     const char *buf, size_t blen)
{
```

[↑ Back to docs](headers_c_docs.md)

### `block`

```

  /* since this header block might move in the realloc below, it needs to
     first be unlinked from the list and then re-added again after the
```

[↑ Back to docs](headers_c_docs.md)

### `body`

```
  if((header[0] == '\r') || (header[0] == '\n'))
    /* ignore the body separator */
    return CURLE_OK;
```

[↑ Back to docs](headers_c_docs.md)

### `break`

```
        e_pick = e;
        break;
      }
```

[↑ Back to docs](headers_c_docs.md)

### `buf`

```
  olen = strlen(hs->value);
  offset = hs->value - hs->buffer;
  oalloc = olen + offset + 1;
```

[↑ Back to docs](headers_c_docs.md)

### `buffer`

```
  olen = strlen(hs->value);
  offset = hs->value - hs->buffer;
  oalloc = olen + offset + 1;
```

[↑ Back to docs](headers_c_docs.md)

### `builds`

```

#else /* HTTP-disabled builds below */

```

[↑ Back to docs](headers_c_docs.md)

### `byte`

```
{
  char *end = header + hlen - 1; /* point to the last byte */
  DEBUGASSERT(hlen);
```

[↑ Back to docs](headers_c_docs.md)


## C

### `CLIENTWRITE_1XX`

```
      (type & CLIENTWRITE_CONNECT ? CURLH_CONNECT :
       (type & CLIENTWRITE_1XX ? CURLH_1XX :
        (type & CLIENTWRITE_TRAILER ? CURLH_TRAILER :
```

[↑ Back to docs](headers_c_docs.md)

### `CLIENTWRITE_CONNECT`

```
    unsigned char htype = (unsigned char)
      (type & CLIENTWRITE_CONNECT ? CURLH_CONNECT :
       (type & CLIENTWRITE_1XX ? CURLH_1XX :
```

[↑ Back to docs](headers_c_docs.md)

### `CLIENTWRITE_HEADER`

```
{
  if((type & CLIENTWRITE_HEADER) && !(type & CLIENTWRITE_STATUS)) {
    unsigned char htype = (unsigned char)
```

[↑ Back to docs](headers_c_docs.md)

### `CLIENTWRITE_STATUS`

```
{
  if((type & CLIENTWRITE_HEADER) && !(type & CLIENTWRITE_STATUS)) {
    unsigned char htype = (unsigned char)
```

[↑ Back to docs](headers_c_docs.md)

### `CLIENTWRITE_TRAILER`

```
       (type & CLIENTWRITE_1XX ? CURLH_1XX :
        (type & CLIENTWRITE_TRAILER ? CURLH_TRAILER :
         CURLH_HEADER)));
```

[↑ Back to docs](headers_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](headers_c_docs.md)

### `CRLF`

```
 * Curl_headers_push() gets passed a full HTTP header to store. It gets called
 * immediately before the header callback. The header is CRLF terminate...
```

[↑ Back to docs](headers_c_docs.md)

### `CURL`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_HEADERS_API)

```

[↑ Back to docs](headers_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
    if(*header != ':')
      return CURLE_BAD_FUNCTION_ARGUMENT;
    header++;
```

[↑ Back to docs](headers_c_docs.md)

### `CURLE_OK`

```
    *end-- = 0; /* nul terminate */
  return CURLE_OK;
}
```

[↑ Back to docs](headers_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!newhs)
    return CURLE_OUT_OF_MEMORY;
  /* ->name and ->value point into ->buffer (to keep the header allocation
```

[↑ Back to docs](headers_c_docs.md)

### `CURLE_WEIRD_SERVER_REPLY`

```
      /* neither CR nor LF as terminator is not a valid header */
      return CURLE_WEIRD_SERVER_REPLY;
  }
```

[↑ Back to docs](headers_c_docs.md)

### `CURLHE_BADINDEX`

```
  else if(nameindex >= amount)
    return CURLHE_BADINDEX;

```

[↑ Back to docs](headers_c_docs.md)

### `CURLHE_BAD_ARGUMENT`

```
              CURLH_PSEUDO)) || !type || (request < -1))
    return CURLHE_BAD_ARGUMENT;
  if(!Curl_llist_count(&data->state.httphdrs))
```

[↑ Back to docs](headers_c_docs.md)

### `CURLHE_MISSING`

```
  if(!amount)
    return CURLHE_MISSING;
  else if(nameindex >= amount)
```

[↑ Back to docs](headers_c_docs.md)

### `CURLHE_NOHEADERS`

```
  if(!Curl_llist_count(&data->state.httphdrs))
    return CURLHE_NOHEADERS; /* no headers available */
  if(request > data->state.requests)
```

[↑ Back to docs](headers_c_docs.md)

### `CURLHE_NOREQUEST`

```
  if(request > data->state.requests)
    return CURLHE_NOREQUEST;
  if(request == -1)
```

[↑ Back to docs](headers_c_docs.md)

### `CURLHE_NOT_BUILT_IN`

```
  (void)hout;
  return CURLHE_NOT_BUILT_IN;
}
```

[↑ Back to docs](headers_c_docs.md)

### `CURLHE_OK`

```
  *hout = &data->state.headerout[0];
  return CURLHE_OK;
}
```

[↑ Back to docs](headers_c_docs.md)

### `CURLH_1XX`

```
  if(!name || !hout || !data ||
     (type > (CURLH_HEADER|CURLH_TRAILER|CURLH_CONNECT|CURLH_1XX|
              CURLH_PSEUDO)) || !type || (request < ...
```

[↑ Back to docs](headers_c_docs.md)

### `CURLH_CONNECT`

```
  if(!name || !hout || !data ||
     (type > (CURLH_HEADER|CURLH_TRAILER|CURLH_CONNECT|CURLH_1XX|
              CURLH_PSEUDO)) || !type || (request < ...
```

[↑ Back to docs](headers_c_docs.md)

### `CURLH_HEADER`

```
  if(!name || !hout || !data ||
     (type > (CURLH_HEADER|CURLH_TRAILER|CURLH_CONNECT|CURLH_1XX|
              CURLH_PSEUDO)) || !type || (request < ...
```

[↑ Back to docs](headers_c_docs.md)

### `CURLH_PSEUDO`

```
     (type > (CURLH_HEADER|CURLH_TRAILER|CURLH_CONNECT|CURLH_1XX|
              CURLH_PSEUDO)) || !type || (request < -1))
    return CURLHE_BAD_ARGUM...
```

[↑ Back to docs](headers_c_docs.md)

### `CURLH_TRAILER`

```
  if(!name || !hout || !data ||
     (type > (CURLH_HEADER|CURLH_TRAILER|CURLH_CONNECT|CURLH_1XX|
              CURLH_PSEUDO)) || !type || (request < ...
```

[↑ Back to docs](headers_c_docs.md)

### `CURLHcode`

```
/* public API */
CURLHcode curl_easy_header(CURL *easy,
                           const char *name,
```

[↑ Back to docs](headers_c_docs.md)

### `CURL_CW_PROTOCOL`

```
    result = Curl_cwriter_create(&writer, data, &hds_cw_collect,
                                 CURL_CW_PROTOCOL);
    if(result)
```

[↑ Back to docs](headers_c_docs.md)

### `CURL_DISABLE_HEADERS_API`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_HEADERS_API)

```

[↑ Back to docs](headers_c_docs.md)

### `CURL_DISABLE_HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_HEADERS_API)

```

[↑ Back to docs](headers_c_docs.md)

### `CURL_TRC_WRITE`

```
    CURLcode result = Curl_headers_push(data, buf, htype);
    CURL_TRC_WRITE(data, "header_collect pushed(type=%x, len=%zu) -> %d",
                 ...
```

[↑ Back to docs](headers_c_docs.md)

### `CURLcode`

```

static CURLcode namevalue(char *header, size_t hlen, unsigned int type,
                          char **name, char **value)
```

[↑ Back to docs](headers_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](headers_c_docs.md)

### `Curl_cwriter`

```
struct hds_cw_collect_ctx {
  struct Curl_cwriter super;
};
```

[↑ Back to docs](headers_c_docs.md)

### `Curl_cwriter_add`

```

    result = Curl_cwriter_add(data, writer);
    if(result) {
```

[↑ Back to docs](headers_c_docs.md)

### `Curl_cwriter_create`

```

    result = Curl_cwriter_create(&writer, data, &hds_cw_collect,
                                 CURL_CW_PROTOCOL);
```

[↑ Back to docs](headers_c_docs.md)

### `Curl_cwriter_def_close`

```
  hds_cw_collect_write,
  Curl_cwriter_def_close,
  sizeof(struct hds_cw_collect_ctx)
```

[↑ Back to docs](headers_c_docs.md)

### `Curl_cwriter_def_init`

```
  NULL,
  Curl_cwriter_def_init,
  hds_cw_collect_write,
```

[↑ Back to docs](headers_c_docs.md)

### `Curl_cwriter_free`

```
    if(result) {
      Curl_cwriter_free(data, writer);
      return result;
```

[↑ Back to docs](headers_c_docs.md)

### `Curl_cwriter_get_by_name`

```
    /* avoid installing it twice */
    if(Curl_cwriter_get_by_name(data, hds_cw_collect.name))
      return CURLE_OK;
```

[↑ Back to docs](headers_c_docs.md)

### `Curl_cwriter_write`

```
  }
  return Curl_cwriter_write(data, writer->next, type, buf, blen);
}
```

[↑ Back to docs](headers_c_docs.md)

### `Curl_cwtype`

```

static const struct Curl_cwtype hds_cw_collect = {
  "hds-collect",
```

[↑ Back to docs](headers_c_docs.md)

### `Curl_easy`

```
  struct Curl_llist_element *e_pick = NULL;
  struct Curl_easy *data = easy;
  size_t match = 0;
```

[↑ Back to docs](headers_c_docs.md)

### `Curl_header_store`

```
   struct fields in the output struct. */
static void copy_header_external(struct Curl_header_store *hs,
                                 size_t index...
```

[↑ Back to docs](headers_c_docs.md)

### `Curl_headers_cleanup`

```
/*
 * Curl_headers_cleanup(). Free all stored headers and associated memory.
 */
```

[↑ Back to docs](headers_c_docs.md)

### `Curl_headers_init`

```

CURLcode Curl_headers_init(struct Curl_easy *data)
{
```

[↑ Back to docs](headers_c_docs.md)

### `Curl_headers_push`

```
/*
 * Curl_headers_push() gets passed a full HTTP header to store. It gets called
 * immediately before the header callback. The header is CRLF termin...
```

[↑ Back to docs](headers_c_docs.md)

### `Curl_headers_reset`

```
/*
 * Curl_headers_reset(). Reset the headers subsystem.
 */
```

[↑ Back to docs](headers_c_docs.md)

### `Curl_llist_append`

```
  /* insert this node into the list of headers */
  Curl_llist_append(&data->state.httphdrs, newhs, &newhs->node);
  data->state.prevhead = newhs;
```

[↑ Back to docs](headers_c_docs.md)

### `Curl_llist_count`

```
    return CURLHE_BAD_ARGUMENT;
  if(!Curl_llist_count(&data->state.httphdrs))
    return CURLHE_NOHEADERS; /* no headers available */
```

[↑ Back to docs](headers_c_docs.md)

### `Curl_llist_element`

```
                                 size_t amount,
                                 struct Curl_llist_element *e,
                                 struct...
```

[↑ Back to docs](headers_c_docs.md)

### `Curl_llist_init`

```
{
  Curl_llist_init(&data->state.httphdrs, NULL);
  data->state.prevhead = NULL;
```

[↑ Back to docs](headers_c_docs.md)

### `Curl_llist_remove`

```
     realloc */
  Curl_llist_remove(&data->state.httphdrs, &hs->node, NULL);

```

[↑ Back to docs](headers_c_docs.md)

### `Curl_saferealloc`

```
  /* new size = struct + new value length + old name+value length */
  newhs = Curl_saferealloc(hs, sizeof(*hs) + vlen + oalloc + 1);
  if(!newhs)
```

[↑ Back to docs](headers_c_docs.md)

### `callback`

```
 * Curl_headers_push() gets passed a full HTTP header to store. It gets called
 * immediately before the header callback. The header is CRLF terminate...
```

[↑ Back to docs](headers_c_docs.md)

### `called`

```
/*
 * Curl_headers_push() gets passed a full HTTP header to store. It gets called
 * immediately before the header callback. The header is CRLF termin...
```

[↑ Back to docs](headers_c_docs.md)

### `calloc`

```

  hs = calloc(1, sizeof(*hs) + hlen);
  if(!hs)
```

[↑ Back to docs](headers_c_docs.md)

### `cannot`

```
    else {
      /* cannot unfold without a previous header. Instead of erroring, just
         pass the leading blanks. */
```

[↑ Back to docs](headers_c_docs.md)

### `char`

```
CURLHcode curl_easy_header(CURL *easy,
                           const char *name,
                           size_t nameindex,
```

[↑ Back to docs](headers_c_docs.md)

### `check`

```
  for(e = data->state.httphdrs.head; e; e = e->next) {
    struct Curl_header_store *check = e->ptr;
    if(strcasecompare(hs->name, check->name) &&
```

[↑ Back to docs](headers_c_docs.md)

### `collect`

```

struct hds_cw_collect_ctx {
  struct Curl_cwriter super;
```

[↑ Back to docs](headers_c_docs.md)

### `colon`

```
  if(*header)
    /* Skip over colon, null it */
    *header++ = 0;
```

[↑ Back to docs](headers_c_docs.md)

### `comparisons`

```
  /* this will randomly OR a reserved bit for the sole purpose of making it
     impossible for applications to do == comparisons, as that would other...
```

[↑ Back to docs](headers_c_docs.md)

### `conn`

```

  if(data->conn && (data->conn->handler->protocol & PROTO_FAMILY_HTTP)) {
    /* avoid installing it twice */
```

[↑ Back to docs](headers_c_docs.md)

### `const`

```
CURLHcode curl_easy_header(CURL *easy,
                           const char *name,
                           size_t nameindex,
```

[↑ Back to docs](headers_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](headers_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](headers_c_docs.md)

### `copy_header_external`

```
   struct fields in the output struct. */
static void copy_header_external(struct Curl_header_store *hs,
                                 size_t index...
```

[↑ Back to docs](headers_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](headers_c_docs.md)

### `count`

```
    return CURLHE_BAD_ARGUMENT;
  if(!Curl_llist_count(&data->state.httphdrs))
    return CURLHE_NOHEADERS; /* no headers available */
```

[↑ Back to docs](headers_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](headers_c_docs.md)

### `curl_easy_header`

```
/* public API */
CURLHcode curl_easy_header(CURL *easy,
                           const char *name,
```

[↑ Back to docs](headers_c_docs.md)

### `curl_easy_nextheader`

```
/* public API */
struct curl_header *curl_easy_nextheader(CURL *easy,
                                         unsigned int type,
```

[↑ Back to docs](headers_c_docs.md)

### `curl_header`

```

/* Generate the curl_header struct for the user. This function MUST assign all
   struct fields in the output struct. */
```

[↑ Back to docs](headers_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](headers_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](headers_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](headers_c_docs.md)

### `currently`

```
  /* count number of occurrences of this name within the mask and figure out
     the index for the currently selected entry */
  for(e = data->state....
```

[↑ Back to docs](headers_c_docs.md)


## D

### `DEBUGASSERT`

```
  char *end = header + hlen - 1; /* point to the last byte */
  DEBUGASSERT(hlen);
  *name = header;
```

[↑ Back to docs](headers_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](headers_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](headers_c_docs.md)

### `data`

```

#include "urldata.h"
#include "strdup.h"
```

[↑ Back to docs](headers_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_HEADERS_API)

```

[↑ Back to docs](headers_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](headers_c_docs.md)

### `desired`

```
  if(pick) {
    /* make sure it is the next header of the desired type */
    do {
```

[↑ Back to docs](headers_c_docs.md)

### `disabled`

```

#else /* HTTP-disabled builds below */

```

[↑ Back to docs](headers_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](headers_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](headers_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](headers_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](headers_c_docs.md)


## E

### `e_pick`

```
  struct Curl_llist_element *e;
  struct Curl_llist_element *e_pick = NULL;
  struct Curl_easy *data = easy;
```

[↑ Back to docs](headers_c_docs.md)

### `easy`

```
/* public API */
CURLHcode curl_easy_header(CURL *easy,
                           const char *name,
```

[↑ Back to docs](headers_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](headers_c_docs.md)

### `else`

```
    return CURLHE_MISSING;
  else if(nameindex >= amount)
    return CURLHE_BADINDEX;
```

[↑ Back to docs](headers_c_docs.md)

### `end`

```
#include "strcase.h"
#include "sendf.h"
#include "headers.h"
```

[↑ Back to docs](headers_c_docs.md)

### `endif`

```
}
#endif

```

[↑ Back to docs](headers_c_docs.md)

### `entry`

```
  /* count number of occurrences of this name within the mask and figure out
     the index for the currently selected entry */
  for(e = data->state....
```

[↑ Back to docs](headers_c_docs.md)

### `erroring`

```
    else {
      /* cannot unfold without a previous header. Instead of erroring, just
         pass the leading blanks. */
```

[↑ Back to docs](headers_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](headers_c_docs.md)


## F

### `Find`

```

  /* Find the end of the header name */
  while(*header && (*header != ':'))
```

[↑ Back to docs](headers_c_docs.md)

### `Free`

```
/*
 * Curl_headers_cleanup(). Free all stored headers and associated memory.
 */
```

[↑ Back to docs](headers_c_docs.md)

### `fields`

```
/* Generate the curl_header struct for the user. This function MUST assign all
   struct fields in the output struct. */
static void copy_header_exter...
```

[↑ Back to docs](headers_c_docs.md)

### `figure`

```

  /* count number of occurrences of this name within the mask and figure out
     the index for the currently selected entry */
```

[↑ Back to docs](headers_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](headers_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](headers_c_docs.md)

### `first`

```

  /* we need a first round to count amount of this header */
  for(e = data->state.httphdrs.head; e; e = e->next) {
```

[↑ Back to docs](headers_c_docs.md)

### `folding`

```
    if(data->state.prevhead)
      /* line folding, append value to the previous header's value */
      return unfold_value(data, header, hlen);
```

[↑ Back to docs](headers_c_docs.md)

### `for`

```

/* Generate the curl_header struct for the user. This function MUST assign all
   struct fields in the output struct. */
```

[↑ Back to docs](headers_c_docs.md)

### `free`

```
  else
    free(hs);
  return result;
```

[↑ Back to docs](headers_c_docs.md)

### `from`

```
  /* since this header block might move in the realloc below, it needs to
     first be unlinked from the list and then re-added again after the
     ...
```

[↑ Back to docs](headers_c_docs.md)

### `full`

```
/*
 * Curl_headers_push() gets passed a full HTTP header to store. It gets called
 * immediately before the header callback. The header is CRLF termin...
```

[↑ Back to docs](headers_c_docs.md)

### `function`

```

/* Generate the curl_header struct for the user. This function MUST assign all
   struct fields in the output struct. */
```

[↑ Back to docs](headers_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](headers_c_docs.md)


## G

### `Generate`

```

/* Generate the curl_header struct for the user. This function MUST assign all
   struct fields in the output struct. */
```

[↑ Back to docs](headers_c_docs.md)

### `gets`

```
/*
 * Curl_headers_push() gets passed a full HTTP header to store. It gets called
 * immediately before the header callback. The header is CRLF termin...
```

[↑ Back to docs](headers_c_docs.md)


## H

### `HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_HEADERS_API)

```

[↑ Back to docs](headers_c_docs.md)

### `handler`

```

  if(data->conn && (data->conn->handler->protocol & PROTO_FAMILY_HTTP)) {
    /* avoid installing it twice */
```

[↑ Back to docs](headers_c_docs.md)

### `happen`

```
    }
    if(!e) /* this should not happen */
      return CURLHE_MISSING;
```

[↑ Back to docs](headers_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](headers_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](headers_c_docs.md)

### `hds`

```

struct hds_cw_collect_ctx {
  struct Curl_cwriter super;
```

[↑ Back to docs](headers_c_docs.md)

### `hds_cw_collect`

```

struct hds_cw_collect_ctx {
  struct Curl_cwriter super;
```

[↑ Back to docs](headers_c_docs.md)

### `hds_cw_collect_ctx`

```

struct hds_cw_collect_ctx {
  struct Curl_cwriter super;
```

[↑ Back to docs](headers_c_docs.md)

### `hds_cw_collect_write`

```

static CURLcode hds_cw_collect_write(struct Curl_easy *data,
                                     struct Curl_cwriter *writer, int type,
```

[↑ Back to docs](headers_c_docs.md)

### `head`

```
#include "sendf.h"
#include "headers.h"

```

[↑ Back to docs](headers_c_docs.md)

### `header`

```
#include "sendf.h"
#include "headers.h"

```

[↑ Back to docs](headers_c_docs.md)

### `header_collect`

```
    CURLcode result = Curl_headers_push(data, buf, htype);
    CURL_TRC_WRITE(data, "header_collect pushed(type=%x, len=%zu) -> %d",
                 ...
```

[↑ Back to docs](headers_c_docs.md)

### `headerout`

```
  copy_header_external(hs, nameindex, amount, e_pick,
                       &data->state.headerout[0]);
  *hout = &data->state.headerout[0];
```

[↑ Back to docs](headers_c_docs.md)

### `headers`

```
#include "sendf.h"
#include "headers.h"

```

[↑ Back to docs](headers_c_docs.md)

### `headers_reset`

```
/*
 * Curl_headers_reset(). Reset the headers subsystem.
 */
```

[↑ Back to docs](headers_c_docs.md)

### `hlen`

```

static CURLcode namevalue(char *header, size_t hlen, unsigned int type,
                          char **name, char **value)
```

[↑ Back to docs](headers_c_docs.md)

### `hout`

```
                                 struct Curl_llist_element *e,
                                 struct curl_header *hout)
{
```

[↑ Back to docs](headers_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](headers_c_docs.md)

### `httphdrs`

```
    return CURLHE_BAD_ARGUMENT;
  if(!Curl_llist_count(&data->state.httphdrs))
    return CURLHE_NOHEADERS; /* no headers available */
```

[↑ Back to docs](headers_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](headers_c_docs.md)

### `htype`

```
  if((type & CLIENTWRITE_HEADER) && !(type & CLIENTWRITE_STATUS)) {
    unsigned char htype = (unsigned char)
      (type & CLIENTWRITE_CONNECT ? CURL...
```

[↑ Back to docs](headers_c_docs.md)


## I

### `ISBLANK`

```
  /* skip all leading space letters */
  while(*header && ISBLANK(*header))
    header++;
```

[↑ Back to docs](headers_c_docs.md)

### `ISSPACE`

```
  /* skip all trailing space letters */
  while((end > header) && ISSPACE(*end))
    *end-- = 0; /* nul terminate */
```

[↑ Back to docs](headers_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](headers_c_docs.md)

### `Instead`

```
    else {
      /* cannot unfold without a previous header. Instead of erroring, just
         pass the leading blanks. */
```

[↑ Back to docs](headers_c_docs.md)

### `ignore`

```
  if((header[0] == '\r') || (header[0] == '\n'))
    /* ignore the body separator */
    return CURLE_OK;
```

[↑ Back to docs](headers_c_docs.md)

### `immediately`

```
 * Curl_headers_push() gets passed a full HTTP header to store. It gets called
 * immediately before the header callback. The header is CRLF terminate...
```

[↑ Back to docs](headers_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](headers_c_docs.md)

### `impossible`

```
  /* this will randomly OR a reserved bit for the sole purpose of making it
     impossible for applications to do == comparisons, as that would other...
```

[↑ Back to docs](headers_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](headers_c_docs.md)

### `incoming`

```
static CURLcode unfold_value(struct Curl_easy *data, const char *value,
                             size_t vlen)  /* length of the incoming header */...
```

[↑ Back to docs](headers_c_docs.md)

### `index`

```
static void copy_header_external(struct Curl_header_store *hs,
                                 size_t index,
                                 size_t ...
```

[↑ Back to docs](headers_c_docs.md)

### `insert`

```

  /* insert this node into the list of headers */
  Curl_llist_append(&data->state.httphdrs, newhs, &newhs->node);
```

[↑ Back to docs](headers_c_docs.md)

### `installing`

```
  if(data->conn && (data->conn->handler->protocol & PROTO_FAMILY_HTTP)) {
    /* avoid installing it twice */
    if(Curl_cwriter_get_by_name(data, hd...
```

[↑ Back to docs](headers_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](headers_c_docs.md)

### `into`

```
    return CURLE_OUT_OF_MEMORY;
  /* ->name and ->value point into ->buffer (to keep the header allocation
     in a single memory block), which now p...
```

[↑ Back to docs](headers_c_docs.md)


## J

### `just`

```
  /* ->name and ->value point into ->buffer (to keep the header allocation
     in a single memory block), which now potentially have moved. Adjust
  ...
```

[↑ Back to docs](headers_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](headers_c_docs.md)

### `keep`

```
    return CURLE_OUT_OF_MEMORY;
  /* ->name and ->value point into ->buffer (to keep the header allocation
     in a single memory block), which now p...
```

[↑ Back to docs](headers_c_docs.md)

### `know`

```
  if(nameindex == amount - 1)
    /* if the last or only occurrence is what's asked for, then we know it */
    hs = pick;
```

[↑ Back to docs](headers_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](headers_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](headers_c_docs.md)

### `lead`

```
     impossible for applications to do == comparisons, as that would otherwise
     be very tempting and then lead to the reserved bits not being rese...
```

[↑ Back to docs](headers_c_docs.md)

### `leading`

```

  /* skip all leading space letters */
  while(*header && ISBLANK(*header))
```

[↑ Back to docs](headers_c_docs.md)

### `len`

```

static CURLcode namevalue(char *header, size_t hlen, unsigned int type,
                          char **name, char **value)
```

[↑ Back to docs](headers_c_docs.md)

### `length`

```
static CURLcode unfold_value(struct Curl_easy *data, const char *value,
                             size_t vlen)  /* length of the incoming header */...
```

[↑ Back to docs](headers_c_docs.md)

### `letters`

```

  /* skip all leading space letters */
  while(*header && ISBLANK(*header))
```

[↑ Back to docs](headers_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](headers_c_docs.md)

### `line`

```

  /* put the data at the end of the previous data, not the newline */
  memcpy(&newhs->value[olen], value, vlen);
```

[↑ Back to docs](headers_c_docs.md)

### `list`

```
                                 size_t amount,
                                 struct Curl_llist_element *e,
                                 struct...
```

[↑ Back to docs](headers_c_docs.md)


## M

### `MUST`

```

/* Generate the curl_header struct for the user. This function MUST assign all
   struct fields in the output struct. */
```

[↑ Back to docs](headers_c_docs.md)

### `make`

```
  if(pick) {
    /* make sure it is the next header of the desired type */
    do {
```

[↑ Back to docs](headers_c_docs.md)

### `making`

```
  h->index = index;
  /* this will randomly OR a reserved bit for the sole purpose of making it
     impossible for applications to do == comparisons,...
```

[↑ Back to docs](headers_c_docs.md)

### `mask`

```

  /* count number of occurrences of this name within the mask and figure out
     the index for the currently selected entry */
```

[↑ Back to docs](headers_c_docs.md)

### `match`

```
  struct Curl_easy *data = easy;
  size_t match = 0;
  size_t amount = 0;
```

[↑ Back to docs](headers_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](headers_c_docs.md)

### `memcpy`

```
  /* put the data at the end of the previous data, not the newline */
  memcpy(&newhs->value[olen], value, vlen);
  newhs->value[olen + vlen] = 0; /* ...
```

[↑ Back to docs](headers_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](headers_c_docs.md)

### `memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](headers_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](headers_c_docs.md)

### `might`

```

  /* since this header block might move in the realloc below, it needs to
     first be unlinked from the list and then re-added again after the
```

[↑ Back to docs](headers_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](headers_c_docs.md)

### `more`

```
     be very tempting and then lead to the reserved bits not being reserved
     anymore. */
  h->origin = (unsigned int)(hs->type | (1<<27));
```

[↑ Back to docs](headers_c_docs.md)

### `move`

```

  /* since this header block might move in the realloc below, it needs to
     first be unlinked from the list and then re-added again after the
```

[↑ Back to docs](headers_c_docs.md)

### `moved`

```
  /* ->name and ->value point into ->buffer (to keep the header allocation
     in a single memory block), which now potentially have moved. Adjust
  ...
```

[↑ Back to docs](headers_c_docs.md)


## N

### `NULL`

```
  struct Curl_llist_element *e;
  struct Curl_llist_element *e_pick = NULL;
  struct Curl_easy *data = easy;
```

[↑ Back to docs](headers_c_docs.md)

### `name`

```
  struct curl_header *h = hout;
  h->name = hs->name;
  h->value = hs->value;
```

[↑ Back to docs](headers_c_docs.md)

### `nameindex`

```
                           const char *name,
                           size_t nameindex,
                           unsigned int type,
```

[↑ Back to docs](headers_c_docs.md)

### `namevalue`

```

static CURLcode namevalue(char *header, size_t hlen, unsigned int type,
                          char **name, char **value)
```

[↑ Back to docs](headers_c_docs.md)

### `need`

```

  /* we need a first round to count amount of this header */
  for(e = data->state.httphdrs.head; e; e = e->next) {
```

[↑ Back to docs](headers_c_docs.md)

### `needs`

```

  /* since this header block might move in the realloc below, it needs to
     first be unlinked from the list and then re-added again after the
```

[↑ Back to docs](headers_c_docs.md)

### `neither`

```
    if(!end)
      /* neither CR nor LF as terminator is not a valid header */
      return CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](headers_c_docs.md)

### `new`

```
  struct Curl_header_store *hs;
  struct Curl_header_store *newhs;
  size_t olen; /* length of the old value */
```

[↑ Back to docs](headers_c_docs.md)

### `newhs`

```
  struct Curl_header_store *hs;
  struct Curl_header_store *newhs;
  size_t olen; /* length of the old value */
```

[↑ Back to docs](headers_c_docs.md)

### `newline`

```

  /* put the data at the end of the previous data, not the newline */
  memcpy(&newhs->value[olen], value, vlen);
```

[↑ Back to docs](headers_c_docs.md)

### `next`

```
  /* we need a first round to count amount of this header */
  for(e = data->state.httphdrs.head; e; e = e->next) {
    hs = e->ptr;
```

[↑ Back to docs](headers_c_docs.md)

### `node`

```
     realloc */
  Curl_llist_remove(&data->state.httphdrs, &hs->node, NULL);

```

[↑ Back to docs](headers_c_docs.md)

### `nor`

```
  if((header[0] == '\r') || (header[0] == '\n'))
    /* ignore the body separator */
    return CURLE_OK;
```

[↑ Back to docs](headers_c_docs.md)

### `not`

```
     impossible for applications to do == comparisons, as that would otherwise
     be very tempting and then lead to the reserved bits not being rese...
```

[↑ Back to docs](headers_c_docs.md)

### `now`

```
  if(nameindex == amount - 1)
    /* if the last or only occurrence is what's asked for, then we know it */
    hs = pick;
```

[↑ Back to docs](headers_c_docs.md)

### `nul`

```
  if(*header)
    /* Skip over colon, null it */
    *header++ = 0;
```

[↑ Back to docs](headers_c_docs.md)

### `null`

```
  if(*header)
    /* Skip over colon, null it */
    *header++ = 0;
```

[↑ Back to docs](headers_c_docs.md)

### `number`

```

  /* count number of occurrences of this name within the mask and figure out
     the index for the currently selected entry */
```

[↑ Back to docs](headers_c_docs.md)


## O

### `oalloc`

```
  size_t olen; /* length of the old value */
  size_t oalloc; /* length of the old name + value + separator */
  size_t offset;
```

[↑ Back to docs](headers_c_docs.md)

### `occurrence`

```
  if(nameindex == amount - 1)
    /* if the last or only occurrence is what's asked for, then we know it */
    hs = pick;
```

[↑ Back to docs](headers_c_docs.md)

### `occurrences`

```

  /* count number of occurrences of this name within the mask and figure out
     the index for the currently selected entry */
```

[↑ Back to docs](headers_c_docs.md)

### `offset`

```
  size_t oalloc; /* length of the old name + value + separator */
  size_t offset;
  DEBUGASSERT(data->state.prevhead);
```

[↑ Back to docs](headers_c_docs.md)

### `old`

```

static CURLcode unfold_value(struct Curl_easy *data, const char *value,
                             size_t vlen)  /* length of the incoming header *...
```

[↑ Back to docs](headers_c_docs.md)

### `olen`

```
  struct Curl_header_store *newhs;
  size_t olen; /* length of the old value */
  size_t oalloc; /* length of the old name + value + separator */
```

[↑ Back to docs](headers_c_docs.md)

### `one`

```

  /* save only one leading space */
  while((vlen > 1) && ISBLANK(value[0]) && ISBLANK(value[1])) {
```

[↑ Back to docs](headers_c_docs.md)

### `only`

```
  if(nameindex == amount - 1)
    /* if the last or only occurrence is what's asked for, then we know it */
    hs = pick;
```

[↑ Back to docs](headers_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](headers_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](headers_c_docs.md)

### `origin`

```
     anymore. */
  h->origin = (unsigned int)(hs->type | (1<<27));
  h->anchor = e;
```

[↑ Back to docs](headers_c_docs.md)

### `otherwise`

```
  /* this will randomly OR a reserved bit for the sole purpose of making it
     impossible for applications to do == comparisons, as that would other...
```

[↑ Back to docs](headers_c_docs.md)

### `out`

```
/* Generate the curl_header struct for the user. This function MUST assign all
   struct fields in the output struct. */
static void copy_header_exter...
```

[↑ Back to docs](headers_c_docs.md)

### `output`

```
/* Generate the curl_header struct for the user. This function MUST assign all
   struct fields in the output struct. */
static void copy_header_exter...
```

[↑ Back to docs](headers_c_docs.md)

### `over`

```
  if(*header)
    /* Skip over colon, null it */
    *header++ = 0;
```

[↑ Back to docs](headers_c_docs.md)


## P

### `PROTO_FAMILY_HTTP`

```

  if(data->conn && (data->conn->handler->protocol & PROTO_FAMILY_HTTP)) {
    /* avoid installing it twice */
```

[↑ Back to docs](headers_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](headers_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](headers_c_docs.md)

### `pass`

```
/*
 * Curl_headers_push() gets passed a full HTTP header to store. It gets called
 * immediately before the header callback. The header is CRLF termin...
```

[↑ Back to docs](headers_c_docs.md)

### `passed`

```
/*
 * Curl_headers_push() gets passed a full HTTP header to store. It gets called
 * immediately before the header callback. The header is CRLF termin...
```

[↑ Back to docs](headers_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](headers_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](headers_c_docs.md)

### `pick`

```
  struct Curl_llist_element *e;
  struct Curl_llist_element *e_pick = NULL;
  struct Curl_easy *data = easy;
```

[↑ Back to docs](headers_c_docs.md)

### `point`

```
{
  char *end = header + hlen - 1; /* point to the last byte */
  DEBUGASSERT(hlen);
```

[↑ Back to docs](headers_c_docs.md)

### `potentially`

```
  /* ->name and ->value point into ->buffer (to keep the header allocation
     in a single memory block), which now potentially have moved. Adjust
  ...
```

[↑ Back to docs](headers_c_docs.md)

### `prev`

```
                                         int request,
                                         struct curl_header *prev)
{
```

[↑ Back to docs](headers_c_docs.md)

### `prevhead`

```
  size_t offset;
  DEBUGASSERT(data->state.prevhead);
  hs = data->state.prevhead;
```

[↑ Back to docs](headers_c_docs.md)

### `previous`

```

  /* put the data at the end of the previous data, not the newline */
  memcpy(&newhs->value[olen], value, vlen);
```

[↑ Back to docs](headers_c_docs.md)

### `protocol`

```

  if(data->conn && (data->conn->handler->protocol & PROTO_FAMILY_HTTP)) {
    /* avoid installing it twice */
```

[↑ Back to docs](headers_c_docs.md)

### `ptr`

```
  for(e = data->state.httphdrs.head; e; e = e->next) {
    hs = e->ptr;
    if(strcasecompare(hs->name, name) &&
```

[↑ Back to docs](headers_c_docs.md)

### `public`

```

/* public API */
CURLHcode curl_easy_header(CURL *easy,
```

[↑ Back to docs](headers_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](headers_c_docs.md)

### `purpose`

```
  h->index = index;
  /* this will randomly OR a reserved bit for the sole purpose of making it
     impossible for applications to do == comparisons,...
```

[↑ Back to docs](headers_c_docs.md)

### `pushed`

```
    CURLcode result = Curl_headers_push(data, buf, htype);
    CURL_TRC_WRITE(data, "header_collect pushed(type=%x, len=%zu) -> %d",
                 ...
```

[↑ Back to docs](headers_c_docs.md)

### `put`

```
/* Generate the curl_header struct for the user. This function MUST assign all
   struct fields in the output struct. */
static void copy_header_exter...
```

[↑ Back to docs](headers_c_docs.md)


## R

### `Reset`

```
/*
 * Curl_headers_reset(). Reset the headers subsystem.
 */
```

[↑ Back to docs](headers_c_docs.md)

### `randomly`

```
  h->index = index;
  /* this will randomly OR a reserved bit for the sole purpose of making it
     impossible for applications to do == comparisons,...
```

[↑ Back to docs](headers_c_docs.md)

### `realloc`

```

  /* since this header block might move in the realloc below, it needs to
     first be unlinked from the list and then re-added again after the
```

[↑ Back to docs](headers_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](headers_c_docs.md)

### `request`

```
                           unsigned int type,
                           int request,
                           struct curl_header **hout)
```

[↑ Back to docs](headers_c_docs.md)

### `requests`

```
    return CURLHE_NOHEADERS; /* no headers available */
  if(request > data->state.requests)
    return CURLHE_NOREQUEST;
```

[↑ Back to docs](headers_c_docs.md)

### `reserved`

```
  h->index = index;
  /* this will randomly OR a reserved bit for the sole purpose of making it
     impossible for applications to do == comparisons,...
```

[↑ Back to docs](headers_c_docs.md)

### `result`

```
  struct Curl_header_store *hs;
  CURLcode result = CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](headers_c_docs.md)

### `return`

```
              CURLH_PSEUDO)) || !type || (request < -1))
    return CURLHE_BAD_ARGUMENT;
  if(!Curl_llist_count(&data->state.httphdrs))
```

[↑ Back to docs](headers_c_docs.md)

### `round`

```

  /* we need a first round to count amount of this header */
  for(e = data->state.httphdrs.head; e; e = e->next) {
```

[↑ Back to docs](headers_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](headers_c_docs.md)

### `Skip`

```
  if(*header)
    /* Skip over colon, null it */
    *header++ = 0;
```

[↑ Back to docs](headers_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](headers_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](headers_c_docs.md)

### `save`

```

  /* save only one leading space */
  while((vlen > 1) && ISBLANK(value[0]) && ISBLANK(value[1])) {
```

[↑ Back to docs](headers_c_docs.md)

### `selected`

```
  /* count number of occurrences of this name within the mask and figure out
     the index for the currently selected entry */
  for(e = data->state....
```

[↑ Back to docs](headers_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](headers_c_docs.md)

### `sendf`

```
#include "strcase.h"
#include "sendf.h"
#include "headers.h"
```

[↑ Back to docs](headers_c_docs.md)

### `separator`

```
  size_t olen; /* length of the old value */
  size_t oalloc; /* length of the old name + value + separator */
  size_t offset;
```

[↑ Back to docs](headers_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](headers_c_docs.md)

### `since`

```

  /* since this header block might move in the realloc below, it needs to
     first be unlinked from the list and then re-added again after the
```

[↑ Back to docs](headers_c_docs.md)

### `single`

```
  /* ->name and ->value point into ->buffer (to keep the header allocation
     in a single memory block), which now potentially have moved. Adjust
  ...
```

[↑ Back to docs](headers_c_docs.md)

### `size`

```
static void copy_header_external(struct Curl_header_store *hs,
                                 size_t index,
                                 size_t ...
```

[↑ Back to docs](headers_c_docs.md)

### `size_t`

```
static void copy_header_external(struct Curl_header_store *hs,
                                 size_t index,
                                 size_t ...
```

[↑ Back to docs](headers_c_docs.md)

### `sizeof`

```
  /* new size = struct + new value length + old name+value length */
  newhs = Curl_saferealloc(hs, sizeof(*hs) + vlen + oalloc + 1);
  if(!newhs)
```

[↑ Back to docs](headers_c_docs.md)

### `skip`

```

  /* skip all leading space letters */
  while(*header && ISBLANK(*header))
```

[↑ Back to docs](headers_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](headers_c_docs.md)

### `sole`

```
  h->index = index;
  /* this will randomly OR a reserved bit for the sole purpose of making it
     impossible for applications to do == comparisons,...
```

[↑ Back to docs](headers_c_docs.md)

### `something`

```
    if(!pick)
      /* something is wrong */
      return NULL;
```

[↑ Back to docs](headers_c_docs.md)

### `space`

```

  /* skip all leading space letters */
  while(*header && ISBLANK(*header))
```

[↑ Back to docs](headers_c_docs.md)

### `state`

```
    return CURLHE_BAD_ARGUMENT;
  if(!Curl_llist_count(&data->state.httphdrs))
    return CURLHE_NOHEADERS; /* no headers available */
```

[↑ Back to docs](headers_c_docs.md)

### `static`

```
   struct fields in the output struct. */
static void copy_header_external(struct Curl_header_store *hs,
                                 size_t index...
```

[↑ Back to docs](headers_c_docs.md)

### `store`

```
   struct fields in the output struct. */
static void copy_header_external(struct Curl_header_store *hs,
                                 size_t index...
```

[↑ Back to docs](headers_c_docs.md)

### `stored`

```
/*
 * Curl_headers_cleanup(). Free all stored headers and associated memory.
 */
```

[↑ Back to docs](headers_c_docs.md)

### `strcase`

```
#include "strdup.h"
#include "strcase.h"
#include "sendf.h"
```

[↑ Back to docs](headers_c_docs.md)

### `strcasecompare`

```
    hs = e->ptr;
    if(strcasecompare(hs->name, name) &&
       (hs->type & type) &&
```

[↑ Back to docs](headers_c_docs.md)

### `strchr`

```

  end = strchr(header, '\r');
  if(!end) {
```

[↑ Back to docs](headers_c_docs.md)

### `strdup`

```
#include "urldata.h"
#include "strdup.h"
#include "strcase.h"
```

[↑ Back to docs](headers_c_docs.md)

### `strlen`

```
  hs = data->state.prevhead;
  olen = strlen(hs->value);
  offset = hs->value - hs->buffer;
```

[↑ Back to docs](headers_c_docs.md)

### `struct`

```

/* Generate the curl_header struct for the user. This function MUST assign all
   struct fields in the output struct. */
```

[↑ Back to docs](headers_c_docs.md)

### `subsystem`

```
/*
 * Curl_headers_reset(). Reset the headers subsystem.
 */
```

[↑ Back to docs](headers_c_docs.md)

### `super`

```
struct hds_cw_collect_ctx {
  struct Curl_cwriter super;
};
```

[↑ Back to docs](headers_c_docs.md)

### `sure`

```
  if(pick) {
    /* make sure it is the next header of the desired type */
    do {
```

[↑ Back to docs](headers_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](headers_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](headers_c_docs.md)

### `tempting`

```
     impossible for applications to do == comparisons, as that would otherwise
     be very tempting and then lead to the reserved bits not being rese...
```

[↑ Back to docs](headers_c_docs.md)

### `terminate`

```
  while((end > header) && ISSPACE(*end))
    *end-- = 0; /* nul terminate */
  return CURLE_OK;
```

[↑ Back to docs](headers_c_docs.md)

### `terminated`

```
 * Curl_headers_push() gets passed a full HTTP header to store. It gets called
 * immediately before the header callback. The header is CRLF terminate...
```

[↑ Back to docs](headers_c_docs.md)

### `terminator`

```
    if(!end)
      /* neither CR nor LF as terminator is not a valid header */
      return CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](headers_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](headers_c_docs.md)

### `that`

```
  /* this will randomly OR a reserved bit for the sole purpose of making it
     impossible for applications to do == comparisons, as that would other...
```

[↑ Back to docs](headers_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](headers_c_docs.md)

### `them`

```
     in a single memory block), which now potentially have moved. Adjust
     them. */
  newhs->name = newhs->buffer;
```

[↑ Back to docs](headers_c_docs.md)

### `then`

```
     impossible for applications to do == comparisons, as that would otherwise
     be very tempting and then lead to the reserved bits not being rese...
```

[↑ Back to docs](headers_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](headers_c_docs.md)

### `trailing`

```

  /* skip all trailing space letters */
  while((end > header) && ISSPACE(*end))
```

[↑ Back to docs](headers_c_docs.md)

### `twice`

```
  if(data->conn && (data->conn->handler->protocol & PROTO_FAMILY_HTTP)) {
    /* avoid installing it twice */
    if(Curl_cwriter_get_by_name(data, hd...
```

[↑ Back to docs](headers_c_docs.md)

### `type`

```
     anymore. */
  h->origin = (unsigned int)(hs->type | (1<<27));
  h->anchor = e;
```

[↑ Back to docs](headers_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](headers_c_docs.md)

### `unfold`

```

static CURLcode unfold_value(struct Curl_easy *data, const char *value,
                             size_t vlen)  /* length of the incoming header *...
```

[↑ Back to docs](headers_c_docs.md)

### `unfold_value`

```

static CURLcode unfold_value(struct Curl_easy *data, const char *value,
                             size_t vlen)  /* length of the incoming header *...
```

[↑ Back to docs](headers_c_docs.md)

### `unlinked`

```
  /* since this header block might move in the realloc below, it needs to
     first be unlinked from the list and then re-added again after the
     ...
```

[↑ Back to docs](headers_c_docs.md)

### `unsigned`

```
     anymore. */
  h->origin = (unsigned int)(hs->type | (1<<27));
  h->anchor = e;
```

[↑ Back to docs](headers_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include "strdup.h"
```

[↑ Back to docs](headers_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](headers_c_docs.md)

### `user`

```

/* Generate the curl_header struct for the user. This function MUST assign all
   struct fields in the output struct. */
```

[↑ Back to docs](headers_c_docs.md)


## V

### `valid`

```
    if(!end)
      /* neither CR nor LF as terminator is not a valid header */
      return CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](headers_c_docs.md)

### `value`

```
  h->name = hs->name;
  h->value = hs->value;
  h->amount = amount;
```

[↑ Back to docs](headers_c_docs.md)

### `very`

```
     impossible for applications to do == comparisons, as that would otherwise
     be very tempting and then lead to the reserved bits not being rese...
```

[↑ Back to docs](headers_c_docs.md)

### `vlen`

```
static CURLcode unfold_value(struct Curl_easy *data, const char *value,
                             size_t vlen)  /* length of the incoming header */...
```

[↑ Back to docs](headers_c_docs.md)

### `void`

```
   struct fields in the output struct. */
static void copy_header_external(struct Curl_header_store *hs,
                                 size_t index...
```

[↑ Back to docs](headers_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](headers_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](headers_c_docs.md)

### `want`

```
  }
  /* this is the name we want */
  copy_header_external(hs, nameindex, amount, e_pick,
```

[↑ Back to docs](headers_c_docs.md)

### `what`

```
  if(nameindex == amount - 1)
    /* if the last or only occurrence is what's asked for, then we know it */
    hs = pick;
```

[↑ Back to docs](headers_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](headers_c_docs.md)

### `while`

```
      pick = pick->next;
    } while(pick);
  }
```

[↑ Back to docs](headers_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](headers_c_docs.md)

### `will`

```
  h->index = index;
  /* this will randomly OR a reserved bit for the sole purpose of making it
     impossible for applications to do == comparisons,...
```

[↑ Back to docs](headers_c_docs.md)

### `within`

```

  /* count number of occurrences of this name within the mask and figure out
     the index for the currently selected entry */
```

[↑ Back to docs](headers_c_docs.md)

### `without`

```
    else {
      /* cannot unfold without a previous header. Instead of erroring, just
         pass the leading blanks. */
```

[↑ Back to docs](headers_c_docs.md)

### `would`

```
  /* this will randomly OR a reserved bit for the sole purpose of making it
     impossible for applications to do == comparisons, as that would other...
```

[↑ Back to docs](headers_c_docs.md)

### `writer`

```
struct hds_cw_collect_ctx {
  struct Curl_cwriter super;
};
```

[↑ Back to docs](headers_c_docs.md)

### `wrong`

```
    if(!pick)
      /* something is wrong */
      return NULL;
```

[↑ Back to docs](headers_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](headers_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](headers_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
