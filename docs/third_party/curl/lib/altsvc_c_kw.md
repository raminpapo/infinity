# Keywords Index: altsvc.c

**Source:** `third_party/curl/lib/altsvc.c`
**Total Keywords:** 486

---


## A

### `AF_INET6`

```
    char ipv6_unused[16];
    if(1 == Curl_inet_pton(AF_INET6, as->dst.host, ipv6_unused)) {
      dst6_pre = "[";
```

[↑ Back to docs](altsvc_c_docs.md)

### `ALPN`

```
#define MAX_ALTSVC_HOSTLEN 512
#define MAX_ALTSVC_ALPNLENSTR "10"
#define MAX_ALTSVC_ALPNLEN 10
```

[↑ Back to docs](altsvc_c_docs.md)

### `ALPN_h1`

```
  if(strcasecompare(name, "h1"))
    return ALPN_h1;
  if(strcasecompare(name, "h2"))
```

[↑ Back to docs](altsvc_c_docs.md)

### `ALPN_h2`

```
  if(strcasecompare(name, "h2"))
    return ALPN_h2;
  if(strcasecompare(name, H3VERSION))
```

[↑ Back to docs](altsvc_c_docs.md)

### `ALPN_h3`

```
  if(strcasecompare(name, H3VERSION))
    return ALPN_h3;
  return ALPN_none; /* unknown, probably rubbish input */
```

[↑ Back to docs](altsvc_c_docs.md)

### `ALPN_none`

```
    return ALPN_h3;
  return ALPN_none; /* unknown, probably rubbish input */
}
```

[↑ Back to docs](altsvc_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](altsvc_c_docs.md)

### `Added`

```
            Curl_llist_append(&asi->list, as, &as->node);
            infof(data, "Added alt-svc: %s:%d over %s", dsthost, dstport,
                  ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `Age`

```
          if(as) {
            /* The expires time also needs to take the Age: value (if any) into
               account. [See RFC 7838 section 3.1] ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `Alt`

```
/*
 * The Alt-Svc: header is defined in RFC 7838:
 * https://datatracker.ietf.org/doc/html/rfc7838
```

[↑ Back to docs](altsvc_c_docs.md)

### `account`

```
            /* The expires time also needs to take the Age: value (if any) into
               account. [See RFC 7838 section 3.1] */
            as->...
```

[↑ Back to docs](altsvc_c_docs.md)

### `activated`

```
  if(!altsvc)
    /* no cache activated */
    return CURLE_OK;
```

[↑ Back to docs](altsvc_c_docs.md)

### `address`

```
  if((hlen > 2) && srchost[0] == '[') {
    /* IPv6 address, strip off brackets */
    srchost++;
```

[↑ Back to docs](altsvc_c_docs.md)

### `after`

```
        break;
      /* after the double quote there can be a comma if there is another
         string or a semicolon if no more */
```

[↑ Back to docs](altsvc_c_docs.md)

### `all`

```
{
  struct altsvc *as = calloc(1, sizeof(struct altsvc));
  size_t hlen;
```

[↑ Back to docs](altsvc_c_docs.md)

### `alpn2alpnid`

```

static enum alpnid alpn2alpnid(char *name)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `alpnbuf`

```

static CURLcode getalnum(const char **ptr, char *alpnbuf, size_t buflen)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `alpnid`

```

static enum alpnid alpn2alpnid(char *name)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `alt`

```
#include "urldata.h"
#include "altsvc.h"
#include "curl_get_line.h"
```

[↑ Back to docs](altsvc_c_docs.md)

### `alternative`

```

/* altsvc_flush() removes all alternatives for this source origin from the
   list */
```

[↑ Back to docs](altsvc_c_docs.md)

### `alternatives`

```

/* altsvc_flush() removes all alternatives for this source origin from the
   list */
```

[↑ Back to docs](altsvc_c_docs.md)

### `altsvc`

```
#include "urldata.h"
#include "altsvc.h"
#include "curl_get_line.h"
```

[↑ Back to docs](altsvc_c_docs.md)

### `altsvc_add`

```
/* only returns SERIOUS errors */
static CURLcode altsvc_add(struct altsvcinfo *asi, char *line)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `altsvc_create`

```

static struct altsvc *altsvc_createid(const char *srchost,
                                      const char *dsthost,
```

[↑ Back to docs](altsvc_c_docs.md)

### `altsvc_createid`

```

static struct altsvc *altsvc_createid(const char *srchost,
                                      const char *dsthost,
```

[↑ Back to docs](altsvc_c_docs.md)

### `altsvc_debugtime`

```
   return */
static time_t altsvc_debugtime(void *unused)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `altsvc_flush`

```

/* altsvc_flush() removes all alternatives for this source origin from the
   list */
```

[↑ Back to docs](altsvc_c_docs.md)

### `altsvc_free`

```

static void altsvc_free(struct altsvc *as)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `altsvc_load`

```
 */
static CURLcode altsvc_load(struct altsvcinfo *asi, const char *file)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `altsvc_out`

```

static CURLcode altsvc_out(struct altsvc *as, FILE *fp)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `altsvcinfo`

```
/* only returns SERIOUS errors */
static CURLcode altsvc_add(struct altsvcinfo *asi, char *line)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `altsvcp`

```
 */
void Curl_altsvc_cleanup(struct altsvcinfo **altsvcp)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](altsvc_c_docs.md)

### `another`

```
        break;
      /* after the double quote there can be a comma if there is another
         string or a semicolon if no more */
```

[↑ Back to docs](altsvc_c_docs.md)

### `any`

```
          if(!entries++)
            /* Flush cached alternatives for this source origin, if any - when
               this is the first entry of the ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](altsvc_c_docs.md)

### `argument`

```
/* hostcompare() returns true if 'host' matches 'check'. The first host
 * argument may have a trailing dot present that will be ignored.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `asi`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](altsvc_c_docs.md)

### `associated`

```
/*
 * Curl_altsvc_cleanup() frees an altsvc cache instance and all associated
 * resources.
```

[↑ Back to docs](altsvc_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](altsvc_c_docs.md)


## B

### `bad`

```
  default:
    return ""; /* bad */
  }
```

[↑ Back to docs](altsvc_c_docs.md)

### `bail`

```
            if(p[len] != ']')
              /* invalid host syntax, bail out */
              break;
```

[↑ Back to docs](altsvc_c_docs.md)

### `based`

```
/*
 * Load alt-svc entries from the given file. The text based line-oriented file
 * format is documented here: https://curl.se/docs/alt-svc.html
```

[↑ Back to docs](altsvc_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](altsvc_c_docs.md)

### `behavior`

```

  /* set default behavior */
  asi->flags = CURLALTSVC_H1
```

[↑ Back to docs](altsvc_c_docs.md)

### `being`

```
 * Invalid hostname, port number will result in the specific alternative
 * being rejected. Unknown protocols are skipped.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `below`

```

/* ---- library-wide functions below ---- */

```

[↑ Back to docs](altsvc_c_docs.md)

### `bitmask`

```
/*
 * Curl_altsvc_ctrl() passes on the external bitmask.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `bits`

```
                        struct altsvc **dstentry,
                        const int versions) /* one or more bits */
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `bool`

```
 */
static bool hostcompare(const char *host, const char *check)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `brackets`

```
  if((hlen > 2) && srchost[0] == '[') {
    /* IPv6 address, strip off brackets */
    srchost++;
```

[↑ Back to docs](altsvc_c_docs.md)

### `break`

```
      if(result)
        break;
    }
```

[↑ Back to docs](altsvc_c_docs.md)

### `buf`

```
  if(fp) {
    struct dynbuf buf;
    Curl_dyn_init(&buf, MAX_ALTSVC_LINE);
```

[↑ Back to docs](altsvc_c_docs.md)

### `buffer`

```
    }
    Curl_dyn_free(&buf); /* free the line buffer */
    fclose(fp);
```

[↑ Back to docs](altsvc_c_docs.md)

### `buflen`

```

static CURLcode getalnum(const char **ptr, char *alpnbuf, size_t buflen)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `builds`

```
#ifdef DEBUGBUILD
/* to play well with debug builds, we can *set* a fixed time this will
   return */
```

[↑ Back to docs](altsvc_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](altsvc_c_docs.md)

### `CURLALTSVC_H1`

```
  /* set default behavior */
  asi->flags = CURLALTSVC_H1
#ifdef USE_HTTP2
```

[↑ Back to docs](altsvc_c_docs.md)

### `CURLALTSVC_H2`

```
#ifdef USE_HTTP2
    | CURLALTSVC_H2
#endif
```

[↑ Back to docs](altsvc_c_docs.md)

### `CURLALTSVC_H3`

```
#ifdef USE_HTTP3
    | CURLALTSVC_H3
#endif
```

[↑ Back to docs](altsvc_c_docs.md)

### `CURLALTSVC_READONLYFILE`

```

  if((altsvc->flags & CURLALTSVC_READONLYFILE) || !file || !file[0])
    /* marked as read-only, no file or zero length filename */
```

[↑ Back to docs](altsvc_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
  if(!len || (len >= buflen))
    return CURLE_BAD_FUNCTION_ARGUMENT;
  memcpy(alpnbuf, protop, len);
```

[↑ Back to docs](altsvc_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](altsvc_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!asi->filename)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](altsvc_c_docs.md)

### `CURLE_WRITE_ERROR`

```
    if(!result && tempstore && Curl_rename(tempstore, file))
      result = CURLE_WRITE_ERROR;

```

[↑ Back to docs](altsvc_c_docs.md)

### `CURL_DISABLE_ALTSVC`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_ALTSVC)
#include <curl/curl.h>
```

[↑ Back to docs](altsvc_c_docs.md)

### `CURL_DISABLE_HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_ALTSVC)
#include <curl/curl.h>
```

[↑ Back to docs](altsvc_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
  size_t entries = 0;
#ifdef CURL_DISABLE_VERBOSE_STRINGS
  (void)data;
```

[↑ Back to docs](altsvc_c_docs.md)

### `CURL_TIME`

```
{
  char *timestr = getenv("CURL_TIME");
  (void)unused;
```

[↑ Back to docs](altsvc_c_docs.md)

### `CURLcode`

```
/* only returns SERIOUS errors */
static CURLcode altsvc_add(struct altsvcinfo *asi, char *line)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `Curl_alpnid2str`

```
/* Given the ALPN ID, return the name */
const char *Curl_alpnid2str(enum alpnid id)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `Curl_altsvc_cleanup`

```
/*
 * Curl_altsvc_cleanup() frees an altsvc cache instance and all associated
 * resources.
```

[↑ Back to docs](altsvc_c_docs.md)

### `Curl_altsvc_ctrl`

```
/*
 * Curl_altsvc_ctrl() passes on the external bitmask.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `Curl_altsvc_init`

```
/*
 * Curl_altsvc_init() creates a new altsvc cache.
 * It returns the new instance or NULL if something goes wrong.
```

[↑ Back to docs](altsvc_c_docs.md)

### `Curl_altsvc_load`

```
/*
 * Curl_altsvc_load() loads alt-svc from file.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `Curl_altsvc_lookup`

```
 */
bool Curl_altsvc_lookup(struct altsvcinfo *asi,
                        enum alpnid srcalpnid, const char *srchost,
```

[↑ Back to docs](altsvc_c_docs.md)

### `Curl_altsvc_parse`

```
/*
 * Curl_altsvc_parse() takes an incoming alt-svc response header and stores
 * the data correctly in the cache.
```

[↑ Back to docs](altsvc_c_docs.md)

### `Curl_altsvc_save`

```
/*
 * Curl_altsvc_save() writes the altsvc cache to a file.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `Curl_dyn_free`

```
    }
    Curl_dyn_free(&buf); /* free the line buffer */
    fclose(fp);
```

[↑ Back to docs](altsvc_c_docs.md)

### `Curl_dyn_init`

```
    struct dynbuf buf;
    Curl_dyn_init(&buf, MAX_ALTSVC_LINE);
    while(Curl_get_line(&buf, fp)) {
```

[↑ Back to docs](altsvc_c_docs.md)

### `Curl_dyn_ptr`

```
    while(Curl_get_line(&buf, fp)) {
      char *lineptr = Curl_dyn_ptr(&buf);
      while(*lineptr && ISBLANK(*lineptr))
```

[↑ Back to docs](altsvc_c_docs.md)

### `Curl_easy`

```
 */
CURLcode Curl_altsvc_save(struct Curl_easy *data,
                          struct altsvcinfo *altsvc, const char *file)
```

[↑ Back to docs](altsvc_c_docs.md)

### `Curl_fopen`

```

  result = Curl_fopen(data, file, &out, &tempstore);
  if(!result) {
```

[↑ Back to docs](altsvc_c_docs.md)

### `Curl_get_line`

```
    Curl_dyn_init(&buf, MAX_ALTSVC_LINE);
    while(Curl_get_line(&buf, fp)) {
      char *lineptr = Curl_dyn_ptr(&buf);
```

[↑ Back to docs](altsvc_c_docs.md)

### `Curl_getdate_capped`

```
    struct altsvc *as;
    time_t expires = Curl_getdate_capped(date);
    as = altsvc_create(srchost, dsthost, srcalpn, dstalpn, srcport, dstport);
```

[↑ Back to docs](altsvc_c_docs.md)

### `Curl_gmtime`

```
  const char *src6_post = "";
  CURLcode result = Curl_gmtime(as->expires, &stamp);
  if(result)
```

[↑ Back to docs](altsvc_c_docs.md)

### `Curl_inet_pton`

```
    char ipv6_unused[16];
    if(1 == Curl_inet_pton(AF_INET6, as->dst.host, ipv6_unused)) {
      dst6_pre = "[";
```

[↑ Back to docs](altsvc_c_docs.md)

### `Curl_llist_append`

```
      as->persist = persist ? 1 : 0;
      Curl_llist_append(&asi->list, as, &as->node);
    }
```

[↑ Back to docs](altsvc_c_docs.md)

### `Curl_llist_element`

```
{
  struct Curl_llist_element *e;
  struct Curl_llist_element *n;
```

[↑ Back to docs](altsvc_c_docs.md)

### `Curl_llist_init`

```
    return NULL;
  Curl_llist_init(&asi->list, NULL);

```

[↑ Back to docs](altsvc_c_docs.md)

### `Curl_llist_remove`

```
       hostcompare(srchost, as->src.host)) {
      Curl_llist_remove(&asi->list, e, NULL);
      altsvc_free(as);
```

[↑ Back to docs](altsvc_c_docs.md)

### `Curl_memdup0`

```

  as->src.host = Curl_memdup0(srchost, hlen);
  if(!as->src.host)
```

[↑ Back to docs](altsvc_c_docs.md)

### `Curl_rename`

```
    fclose(out);
    if(!result && tempstore && Curl_rename(tempstore, file))
      result = CURLE_WRITE_ERROR;
```

[↑ Back to docs](altsvc_c_docs.md)

### `Currently`

```
 *
 * Currently this function rejects invalid data without returning an error.
 * Invalid hostname, port number will result in the specific alternativ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `cache`

```

  /* we need a private copy of the filename so that the altsvc cache file
     name survives an easy handle reset */
```

[↑ Back to docs](altsvc_c_docs.md)

### `cached`

```
  if(strcasecompare(alpnbuf, "clear")) {
    /* Flush cached alternatives for this source origin */
    altsvc_flush(asi, srcalpnid, srchost, srcport)...
```

[↑ Back to docs](altsvc_c_docs.md)

### `calloc`

```
{
  struct altsvc *as = calloc(1, sizeof(struct altsvc));
  size_t hlen;
```

[↑ Back to docs](altsvc_c_docs.md)

### `can`

```

  rc = sscanf(line,
              "%" MAX_ALTSVC_ALPNLENSTR "s %" MAX_ALTSVC_HOSTLENSTR "s %u "
```

[↑ Back to docs](altsvc_c_docs.md)

### `cannot`

```
  if(hlen != clen)
    /* they cannot match if they have different lengths */
    return FALSE;
```

[↑ Back to docs](altsvc_c_docs.md)

### `case`

```
#include "curl_get_line.h"
#include "strcase.h"
#include "parsedate.h"
```

[↑ Back to docs](altsvc_c_docs.md)

### `char`

```

static enum alpnid alpn2alpnid(char *name)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `check`

```

/* hostcompare() returns true if 'host' matches 'check'. The first host
 * argument may have a trailing dot present that will be ignored.
```

[↑ Back to docs](altsvc_c_docs.md)

### `clear`

```
    free(altsvc);
    *altsvcp = NULL; /* clear the pointer */
  }
```

[↑ Back to docs](altsvc_c_docs.md)

### `clen`

```
  size_t hlen = strlen(host);
  size_t clen = strlen(check);

```

[↑ Back to docs](altsvc_c_docs.md)

### `com`

```
{
  if(strcasecompare(name, "h1"))
    return ALPN_h1;
```

[↑ Back to docs](altsvc_c_docs.md)

### `comma`

```
        break;
      /* after the double quote there can be a comma if there is another
         string or a semicolon if no more */
```

[↑ Back to docs](altsvc_c_docs.md)

### `commented`

```
      if(*lineptr == '#')
        /* skip commented lines */
        continue;
```

[↑ Back to docs](altsvc_c_docs.md)

### `completely`

```
 * This function only returns error on major problems that prevent alt-svc
 * handling to work completely. It will ignore individual syntactical error...
```

[↑ Back to docs](altsvc_c_docs.md)

### `const`

```
/* Given the ALPN ID, return the name */
const char *Curl_alpnid2str(enum alpnid id)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `contents`

```
 *
 * 'value' points to the header *value*. That is contents to the right of the
 * header name.
```

[↑ Back to docs](altsvc_c_docs.md)

### `continue`

```
        /* skip commented lines */
        continue;

```

[↑ Back to docs](altsvc_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](altsvc_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `correctly`

```
 * Curl_altsvc_parse() takes an incoming alt-svc response header and stores
 * the data correctly in the cache.
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `creates`

```
/*
 * Curl_altsvc_init() creates a new altsvc cache.
 * It returns the new instance or NULL if something goes wrong.
```

[↑ Back to docs](altsvc_c_docs.md)

### `ctrl`

```
/*
 * Curl_altsvc_ctrl() passes on the external bitmask.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `curl_get_line`

```
#include "altsvc.h"
#include "curl_get_line.h"
#include "strcase.h"
```

[↑ Back to docs](altsvc_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](altsvc_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](altsvc_c_docs.md)

### `curl_setup`

```
 */
#include "curl_setup.h"

```

[↑ Back to docs](altsvc_c_docs.md)

### `curlx_ultous`

```
  as->dst.alpnid = dstalpnid;
  as->src.port = curlx_ultous(srcport);
  as->dst.port = curlx_ultous(dstport);
```

[↑ Back to docs](altsvc_c_docs.md)


## D

### `DEBUGASSERT`

```
  dlen = strlen(dsthost);
  DEBUGASSERT(hlen);
  DEBUGASSERT(dlen);
```

[↑ Back to docs](altsvc_c_docs.md)

### `DEBUGBUILD`

```

#ifdef DEBUGBUILD
/* to play well with debug builds, we can *set* a fixed time this will
```

[↑ Back to docs](altsvc_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `data`

```
 * The Alt-Svc: header is defined in RFC 7838:
 * https://datatracker.ietf.org/doc/html/rfc7838
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `datatracker`

```
 * The Alt-Svc: header is defined in RFC 7838:
 * https://datatracker.ietf.org/doc/html/rfc7838
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `date`

```
#include "strcase.h"
#include "parsedate.h"
#include "sendf.h"
```

[↑ Back to docs](altsvc_c_docs.md)

### `debug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](altsvc_c_docs.md)

### `default`

```
    return H3VERSION;
  default:
    return ""; /* bad */
```

[↑ Back to docs](altsvc_c_docs.md)

### `define`

```
/*
 * The Alt-Svc: header is defined in RFC 7838:
 * https://datatracker.ietf.org/doc/html/rfc7838
```

[↑ Back to docs](altsvc_c_docs.md)

### `defined`

```
/*
 * The Alt-Svc: header is defined in RFC 7838:
 * https://datatracker.ietf.org/doc/html/rfc7838
```

[↑ Back to docs](altsvc_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](altsvc_c_docs.md)

### `destination`

```
        else {
          /* no destination name, use source host */
          dsthost = srchost;
```

[↑ Back to docs](altsvc_c_docs.md)

### `different`

```
  if(hlen != clen)
    /* they cannot match if they have different lengths */
    return FALSE;
```

[↑ Back to docs](altsvc_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](altsvc_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](altsvc_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](altsvc_c_docs.md)

### `dlen`

```
  size_t hlen;
  size_t dlen;
  if(!as)
```

[↑ Back to docs](altsvc_c_docs.md)

### `doc`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `documented`

```
 * Load alt-svc entries from the given file. The text based line-oriented file
 * format is documented here: https://curl.se/docs/alt-svc.html
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `does`

```
          if(*p == '[') {
            /* pass all valid IPv6 letters - does not handle zone id */
            len = strspn(++p, "0123456789abcdefABCDE...
```

[↑ Back to docs](altsvc_c_docs.md)

### `dot`

```
  else if(srchost[hlen - 1] == '.')
    /* strip off trailing dot */
    hlen--;
```

[↑ Back to docs](altsvc_c_docs.md)

### `double`

```
        break;
      /* after the double quote there can be a comma if there is another
         string or a semicolon if no more */
```

[↑ Back to docs](altsvc_c_docs.md)

### `dst`

```
  free(as->src.host);
  free(as->dst.host);
  free(as);
```

[↑ Back to docs](altsvc_c_docs.md)

### `dst6_post`

```
  const char *dst6_pre = "";
  const char *dst6_post = "";
  const char *src6_pre = "";
```

[↑ Back to docs](altsvc_c_docs.md)

### `dst6_pre`

```
  struct tm stamp;
  const char *dst6_pre = "";
  const char *dst6_post = "";
```

[↑ Back to docs](altsvc_c_docs.md)

### `dstalpn`

```
                                      enum alpnid srcalpnid,
                                      enum alpnid dstalpnid,
                            ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `dstalpnid`

```
                                      enum alpnid srcalpnid,
                                      enum alpnid dstalpnid,
                            ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `dstentry`

```
                        int srcport,
                        struct altsvc **dstentry,
                        const int versions) /* one or more bits...
```

[↑ Back to docs](altsvc_c_docs.md)

### `dsthost`

```
static struct altsvc *altsvc_createid(const char *srchost,
                                      const char *dsthost,
                                ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `dstport`

```
                                      unsigned int srcport,
                                      unsigned int dstport)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `dynbuf`

```
  if(fp) {
    struct dynbuf buf;
    Curl_dyn_init(&buf, MAX_ALTSVC_LINE);
```

[↑ Back to docs](altsvc_c_docs.md)


## E

### `Edit`

```
    fputs("# Your alt-svc cache. https://curl.se/docs/alt-svc.html\n"
          "# This file was generated by libcurl! Edit at your own risk.\n",
    ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `Example`

```
{
  /* Example line:
     h2 example.com 443 h3 shiny.example.com 8443 "20191231 10:00:00" 1
```

[↑ Back to docs](altsvc_c_docs.md)

### `Excessive`

```
  if(result) {
    infof(data, "Excessive alt-svc header, ignoring.");
    return CURLE_OK;
```

[↑ Back to docs](altsvc_c_docs.md)

### `easy`

```
  /* we need a private copy of the filename so that the altsvc cache file
     name survives an easy handle reset */
  free(asi->filename);
```

[↑ Back to docs](altsvc_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `else`

```
  }
  else if(srchost[hlen - 1] == '.')
    /* strip off trailing dot */
```

[↑ Back to docs](altsvc_c_docs.md)

### `end_ptr`

```
        unsigned long num;
        char *end_ptr;
        bool quoted = FALSE;
```

[↑ Back to docs](altsvc_c_docs.md)

### `endif`

```
  }
#endif
  fprintf(fp,
```

[↑ Back to docs](altsvc_c_docs.md)

### `entries`

```
/*
 * Load alt-svc entries from the given file. The text based line-oriented file
 * format is documented here: https://curl.se/docs/alt-svc.html
```

[↑ Back to docs](altsvc_c_docs.md)

### `entry`

```
/*
 * Write this single altsvc entry to a single output line
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `enum`

```

static enum alpnid alpn2alpnid(char *name)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `error`

```
  if(!as->src.host)
    goto error;

```

[↑ Back to docs](altsvc_c_docs.md)

### `errors`

```

/* only returns SERIOUS errors */
static CURLcode altsvc_add(struct altsvcinfo *asi, char *line)
```

[↑ Back to docs](altsvc_c_docs.md)

### `etc`

```
 * handling to work completely. It will ignore individual syntactical errors
 * etc.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `example`

```
  /* Example line:
     h2 example.com 443 h3 shiny.example.com 8443 "20191231 10:00:00" 1
   */
```

[↑ Back to docs](altsvc_c_docs.md)

### `expired`

```
    if(as->expires < now) {
      /* an expired entry, remove */
      Curl_llist_remove(&asi->list, e, NULL);
```

[↑ Back to docs](altsvc_c_docs.md)

### `expires`

```
    struct altsvc *as;
    time_t expires = Curl_getdate_capped(date);
    as = altsvc_create(srchost, dsthost, srcalpn, dstalpn, srcport, dstport);
```

[↑ Back to docs](altsvc_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `external`

```
/*
 * Curl_altsvc_ctrl() passes on the external bitmask.
 */
```

[↑ Back to docs](altsvc_c_docs.md)


## F

### `FALSE`

```
    /* they cannot match if they have different lengths */
    return FALSE;
  return strncasecompare(host, check, hlen);
```

[↑ Back to docs](altsvc_c_docs.md)

### `FILE`

```
  CURLcode result = CURLE_OK;
  FILE *fp;

```

[↑ Back to docs](altsvc_c_docs.md)

### `FOPEN_READTEXT`

```

  fp = fopen(file, FOPEN_READTEXT);
  if(fp) {
```

[↑ Back to docs](altsvc_c_docs.md)

### `Flush`

```
  if(strcasecompare(alpnbuf, "clear")) {
    /* Flush cached alternatives for this source origin */
    altsvc_flush(asi, srcalpnid, srchost, srcport)...
```

[↑ Back to docs](altsvc_c_docs.md)

### `fclose`

```
    Curl_dyn_free(&buf); /* free the line buffer */
    fclose(fp);
  }
```

[↑ Back to docs](altsvc_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](altsvc_c_docs.md)

### `filename`

```

  /* we need a private copy of the filename so that the altsvc cache file
     name survives an easy handle reset */
```

[↑ Back to docs](altsvc_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](altsvc_c_docs.md)

### `first`

```

/* hostcompare() returns true if 'host' matches 'check'. The first host
 * argument may have a trailing dot present that will be ignored.
```

[↑ Back to docs](altsvc_c_docs.md)

### `fixed`

```
#ifdef DEBUGBUILD
/* to play well with debug builds, we can *set* a fixed time this will
   return */
```

[↑ Back to docs](altsvc_c_docs.md)

### `flags`

```
  /* set default behavior */
  asi->flags = CURLALTSVC_H1
#ifdef USE_HTTP2
```

[↑ Back to docs](altsvc_c_docs.md)

### `fopen`

```
#include "warnless.h"
#include "fopen.h"
#include "rename.h"
```

[↑ Back to docs](altsvc_c_docs.md)

### `for`

```
 * Load alt-svc entries from the given file. The text based line-oriented file
 * format is documented here: https://curl.se/docs/alt-svc.html
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `format`

```
 * Load alt-svc entries from the given file. The text based line-oriented file
 * format is documented here: https://curl.se/docs/alt-svc.html
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `fprintf`

```
#endif
  fprintf(fp,
          "%s %s%s%s %u "
```

[↑ Back to docs](altsvc_c_docs.md)

### `fputs`

```
  if(!result) {
    fputs("# Your alt-svc cache. https://curl.se/docs/alt-svc.html\n"
          "# This file was generated by libcurl! Edit at your ow...
```

[↑ Back to docs](altsvc_c_docs.md)

### `free`

```

static void altsvc_free(struct altsvc *as)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `frees`

```
/*
 * Curl_altsvc_cleanup() frees an altsvc cache instance and all associated
 * resources.
```

[↑ Back to docs](altsvc_c_docs.md)

### `from`

```
/*
 * Load alt-svc entries from the given file. The text based line-oriented file
 * format is documented here: https://curl.se/docs/alt-svc.html
```

[↑ Back to docs](altsvc_c_docs.md)

### `function`

```
 *
 * This function only returns error on major problems that prevent alt-svc
 * handling to work completely. It will ignore individual syntactical er...
```

[↑ Back to docs](altsvc_c_docs.md)

### `functions`

```

/* ---- library-wide functions below ---- */

```

[↑ Back to docs](altsvc_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](altsvc_c_docs.md)


## G

### `Given`

```

/* Given the ALPN ID, return the name */
const char *Curl_alpnid2str(enum alpnid id)
```

[↑ Back to docs](altsvc_c_docs.md)

### `generated`

```
    fputs("# Your alt-svc cache. https://curl.se/docs/alt-svc.html\n"
          "# This file was generated by libcurl! Edit at your own risk.\n",
    ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `getalnum`

```

static CURLcode getalnum(const char **ptr, char *alpnbuf, size_t buflen)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `getenv`

```
{
  char *timestr = getenv("CURL_TIME");
  (void)unused;
```

[↑ Back to docs](altsvc_c_docs.md)

### `given`

```
/*
 * Load alt-svc entries from the given file. The text based line-oriented file
 * format is documented here: https://curl.se/docs/alt-svc.html
```

[↑ Back to docs](altsvc_c_docs.md)

### `goes`

```
 * Curl_altsvc_init() creates a new altsvc cache.
 * It returns the new instance or NULL if something goes wrong.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `goto`

```
  if(!as->src.host)
    goto error;

```

[↑ Back to docs](altsvc_c_docs.md)


## H

### `H3VERSION`

```

#define H3VERSION "h3"

```

[↑ Back to docs](altsvc_c_docs.md)

### `Handle`

```
          break;
        /* Handle the optional 'ma' and 'persist' flags. Unknown flags
           are skipped. */
```

[↑ Back to docs](altsvc_c_docs.md)

### `handle`

```
  /* we need a private copy of the filename so that the altsvc cache file
     name survives an easy handle reset */
  free(asi->filename);
```

[↑ Back to docs](altsvc_c_docs.md)

### `handling`

```
 * This function only returns error on major problems that prevent alt-svc
 * handling to work completely. It will ignore individual syntactical error...
```

[↑ Back to docs](altsvc_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](altsvc_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `head`

```
/*
 * The Alt-Svc: header is defined in RFC 7838:
 * https://datatracker.ietf.org/doc/html/rfc7838
```

[↑ Back to docs](altsvc_c_docs.md)

### `header`

```
/*
 * The Alt-Svc: header is defined in RFC 7838:
 * https://datatracker.ietf.org/doc/html/rfc7838
```

[↑ Back to docs](altsvc_c_docs.md)

### `here`

```
 * Load alt-svc entries from the given file. The text based line-oriented file
 * format is documented here: https://curl.se/docs/alt-svc.html
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `hlen`

```
  struct altsvc *as = calloc(1, sizeof(struct altsvc));
  size_t hlen;
  size_t dlen;
```

[↑ Back to docs](altsvc_c_docs.md)

### `host`

```
{
  free(as->src.host);
  free(as->dst.host);
```

[↑ Back to docs](altsvc_c_docs.md)

### `hostcompare`

```

/* hostcompare() returns true if 'host' matches 'check'. The first host
 * argument may have a trailing dot present that will be ignored.
```

[↑ Back to docs](altsvc_c_docs.md)

### `hostname`

```
 * Currently this function rejects invalid data without returning an error.
 * Invalid hostname, port number will result in the specific alternative
 ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `hostp`

```
          /* hostname starts here */
          const char *hostp = p;
          if(*p == '[') {
```

[↑ Back to docs](altsvc_c_docs.md)

### `hours`

```
        bool quoted = FALSE;
        time_t maxage = 24 * 3600; /* default is 24 hours */
        bool persist = FALSE;
```

[↑ Back to docs](altsvc_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](altsvc_c_docs.md)


## I

### `IPv6`

```
  if((hlen > 2) && srchost[0] == '[') {
    /* IPv6 address, strip off brackets */
    srchost++;
```

[↑ Back to docs](altsvc_c_docs.md)

### `ISALNUM`

```
          else {
            while(*p && (ISALNUM(*p) || (*p == '.') || (*p == '-')))
              p++;
```

[↑ Back to docs](altsvc_c_docs.md)

### `ISBLANK`

```
      char *lineptr = Curl_dyn_ptr(&buf);
      while(*lineptr && ISBLANK(*lineptr))
        lineptr++;
```

[↑ Back to docs](altsvc_c_docs.md)

### `ISDIGIT`

```
          p++;
          if(ISDIGIT(*p))
            /* a port number */
```

[↑ Back to docs](altsvc_c_docs.md)

### `ISNEWLINE`

```

#define ISNEWLINE(x) (((x) == '\n') || (x) == '\r')

```

[↑ Back to docs](altsvc_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `Invalid`

```
 * Currently this function rejects invalid data without returning an error.
 * Invalid hostname, port number will result in the specific alternative
 ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `ietf`

```
 * The Alt-Svc: header is defined in RFC 7838:
 * https://datatracker.ietf.org/doc/html/rfc7838
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `ifdef`

```
    return result;
#ifdef USE_IPV6
  else {
```

[↑ Back to docs](altsvc_c_docs.md)

### `ignore`

```
 * This function only returns error on major problems that prevent alt-svc
 * handling to work completely. It will ignore individual syntactical error...
```

[↑ Back to docs](altsvc_c_docs.md)

### `ignored`

```
/* hostcompare() returns true if 'host' matches 'check'. The first host
 * argument may have a trailing dot present that will be ignored.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `ignoring`

```
  if(result) {
    infof(data, "Excessive alt-svc header, ignoring.");
    return CURLE_OK;
```

[↑ Back to docs](altsvc_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `include`

```
 */
#include "curl_setup.h"

```

[↑ Back to docs](altsvc_c_docs.md)

### `incoming`

```
/*
 * Curl_altsvc_parse() takes an incoming alt-svc response header and stores
 * the data correctly in the cache.
```

[↑ Back to docs](altsvc_c_docs.md)

### `individual`

```
 * This function only returns error on major problems that prevent alt-svc
 * handling to work completely. It will ignore individual syntactical error...
```

[↑ Back to docs](altsvc_c_docs.md)

### `inet_pton`

```
#include "strdup.h"
#include "inet_pton.h"

```

[↑ Back to docs](altsvc_c_docs.md)

### `infof`

```
  if(result) {
    infof(data, "Excessive alt-svc header, ignoring.");
    return CURLE_OK;
```

[↑ Back to docs](altsvc_c_docs.md)

### `input`

```
    return ALPN_h3;
  return ALPN_none; /* unknown, probably rubbish input */
}
```

[↑ Back to docs](altsvc_c_docs.md)

### `instance`

```
 * Curl_altsvc_init() creates a new altsvc cache.
 * It returns the new instance or NULL if something goes wrong.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](altsvc_c_docs.md)

### `into`

```
          if(as) {
            /* The expires time also needs to take the Age: value (if any) into
               account. [See RFC 7838 section 3.1] ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `invalid`

```
 *
 * Currently this function rejects invalid data without returning an error.
 * Invalid hostname, port number will result in the specific alternativ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `ipv6_unused`

```
  else {
    char ipv6_unused[16];
    if(1 == Curl_inet_pton(AF_INET6, as->dst.host, ipv6_unused)) {
```

[↑ Back to docs](altsvc_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `keyword`

```

  /* "clear" is a magic keyword */
  if(strcasecompare(alpnbuf, "clear")) {
```

[↑ Back to docs](altsvc_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `Load`

```
/*
 * Load alt-svc entries from the given file. The text based line-oriented file
 * format is documented here: https://curl.se/docs/alt-svc.html
```

[↑ Back to docs](altsvc_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](altsvc_c_docs.md)

### `left`

```
          else
            end_ptr = (char *)p; /* not left uninitialized */
          if(!port || port > USHRT_MAX || end_ptr == p || *end_ptr != '\"...
```

[↑ Back to docs](altsvc_c_docs.md)

### `len`

```
  struct altsvc *as = calloc(1, sizeof(struct altsvc));
  size_t hlen;
  size_t dlen;
```

[↑ Back to docs](altsvc_c_docs.md)

### `length`

```
  if((altsvc->flags & CURLALTSVC_READONLYFILE) || !file || !file[0])
    /* marked as read-only, no file or zero length filename */
    return CURLE_O...
```

[↑ Back to docs](altsvc_c_docs.md)

### `lengths`

```
  if(hlen != clen)
    /* they cannot match if they have different lengths */
    return FALSE;
```

[↑ Back to docs](altsvc_c_docs.md)

### `letters`

```
          if(*p == '[') {
            /* pass all valid IPv6 letters - does not handle zone id */
            len = strspn(++p, "0123456789abcdefABCDE...
```

[↑ Back to docs](altsvc_c_docs.md)

### `libcurl`

```
    fputs("# Your alt-svc cache. https://curl.se/docs/alt-svc.html\n"
          "# This file was generated by libcurl! Edit at your own risk.\n",
    ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `library`

```

/* ---- library-wide functions below ---- */

```

[↑ Back to docs](altsvc_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](altsvc_c_docs.md)

### `line`

```
#include "altsvc.h"
#include "curl_get_line.h"
#include "strcase.h"
```

[↑ Back to docs](altsvc_c_docs.md)

### `lineptr`

```
    while(Curl_get_line(&buf, fp)) {
      char *lineptr = Curl_dyn_ptr(&buf);
      while(*lineptr && ISBLANK(*lineptr))
```

[↑ Back to docs](altsvc_c_docs.md)

### `lines`

```
      if(*lineptr == '#')
        /* skip commented lines */
        continue;
```

[↑ Back to docs](altsvc_c_docs.md)

### `list`

```
      as->persist = persist ? 1 : 0;
      Curl_llist_append(&asi->list, as, &as->node);
    }
```

[↑ Back to docs](altsvc_c_docs.md)

### `load`

```
 */
static CURLcode altsvc_load(struct altsvcinfo *asi, const char *file)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `loads`

```
/*
 * Curl_altsvc_load() loads alt-svc from file.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `long`

```
 */
CURLcode Curl_altsvc_ctrl(struct altsvcinfo *asi, const long ctrl)
{
```

[↑ Back to docs](altsvc_c_docs.md)


## M

### `MAX_ALTSVC_ALPNLEN`

```
#define MAX_ALTSVC_HOSTLEN 512
#define MAX_ALTSVC_ALPNLENSTR "10"
#define MAX_ALTSVC_ALPNLEN 10
```

[↑ Back to docs](altsvc_c_docs.md)

### `MAX_ALTSVC_ALPNLENSTR`

```
#define MAX_ALTSVC_HOSTLEN 512
#define MAX_ALTSVC_ALPNLENSTR "10"
#define MAX_ALTSVC_ALPNLEN 10
```

[↑ Back to docs](altsvc_c_docs.md)

### `MAX_ALTSVC_DATELEN`

```
#define MAX_ALTSVC_LINE 4095
#define MAX_ALTSVC_DATELENSTR "64"
#define MAX_ALTSVC_DATELEN 64
```

[↑ Back to docs](altsvc_c_docs.md)

### `MAX_ALTSVC_DATELENSTR`

```
#define MAX_ALTSVC_LINE 4095
#define MAX_ALTSVC_DATELENSTR "64"
#define MAX_ALTSVC_DATELEN 64
```

[↑ Back to docs](altsvc_c_docs.md)

### `MAX_ALTSVC_HOSTLEN`

```
#define MAX_ALTSVC_DATELEN 64
#define MAX_ALTSVC_HOSTLENSTR "512"
#define MAX_ALTSVC_HOSTLEN 512
```

[↑ Back to docs](altsvc_c_docs.md)

### `MAX_ALTSVC_HOSTLENSTR`

```
#define MAX_ALTSVC_DATELEN 64
#define MAX_ALTSVC_HOSTLENSTR "512"
#define MAX_ALTSVC_HOSTLEN 512
```

[↑ Back to docs](altsvc_c_docs.md)

### `MAX_ALTSVC_LINE`

```

#define MAX_ALTSVC_LINE 4095
#define MAX_ALTSVC_DATELENSTR "64"
```

[↑ Back to docs](altsvc_c_docs.md)

### `magic`

```

  /* "clear" is a magic keyword */
  if(strcasecompare(alpnbuf, "clear")) {
```

[↑ Back to docs](altsvc_c_docs.md)

### `major`

```
 *
 * This function only returns error on major problems that prevent alt-svc
 * handling to work completely. It will ignore individual syntactical er...
```

[↑ Back to docs](altsvc_c_docs.md)

### `marked`

```
  if((altsvc->flags & CURLALTSVC_READONLYFILE) || !file || !file[0])
    /* marked as read-only, no file or zero length filename */
    return CURLE_O...
```

[↑ Back to docs](altsvc_c_docs.md)

### `match`

```

/* hostcompare() returns true if 'host' matches 'check'. The first host
 * argument may have a trailing dot present that will be ignored.
```

[↑ Back to docs](altsvc_c_docs.md)

### `matches`

```

/* hostcompare() returns true if 'host' matches 'check'. The first host
 * argument may have a trailing dot present that will be ignored.
```

[↑ Back to docs](altsvc_c_docs.md)

### `maxage`

```
        bool quoted = FALSE;
        time_t maxage = 24 * 3600; /* default is 24 hours */
        bool persist = FALSE;
```

[↑ Back to docs](altsvc_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](altsvc_c_docs.md)

### `means`

```
      if(*p == ',') {
        /* comma means another alternative is presented */
        p++;
```

[↑ Back to docs](altsvc_c_docs.md)

### `memcpy`

```
    return CURLE_BAD_FUNCTION_ARGUMENT;
  memcpy(alpnbuf, protop, len);
  alpnbuf[len] = 0;
```

[↑ Back to docs](altsvc_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](altsvc_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](altsvc_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](altsvc_c_docs.md)

### `more`

```
      /* after the double quote there can be a comma if there is another
         string or a semicolon if no more */
      if(*p == ',') {
```

[↑ Back to docs](altsvc_c_docs.md)


## N

### `NULL`

```
  if(!as)
    return NULL;
  hlen = strlen(srchost);
```

[↑ Back to docs](altsvc_c_docs.md)

### `name`

```
#include "fopen.h"
#include "rename.h"
#include "strdup.h"
```

[↑ Back to docs](altsvc_c_docs.md)

### `namebuf`

```
  size_t len;
  char namebuf[MAX_ALTSVC_HOSTLEN] = "";
  char alpnbuf[MAX_ALTSVC_ALPNLEN] = "";
```

[↑ Back to docs](altsvc_c_docs.md)

### `need`

```

  /* we need a private copy of the filename so that the altsvc cache file
     name survives an easy handle reset */
```

[↑ Back to docs](altsvc_c_docs.md)

### `needs`

```
          if(as) {
            /* The expires time also needs to take the Age: value (if any) into
               account. [See RFC 7838 section 3.1] ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `new`

```
/*
 * Curl_altsvc_init() creates a new altsvc cache.
 * It returns the new instance or NULL if something goes wrong.
```

[↑ Back to docs](altsvc_c_docs.md)

### `next`

```
      struct altsvc *as = e->ptr;
      n = e->next;
      altsvc_free(as);
```

[↑ Back to docs](altsvc_c_docs.md)

### `node`

```
      as->persist = persist ? 1 : 0;
      Curl_llist_append(&asi->list, as, &as->node);
    }
```

[↑ Back to docs](altsvc_c_docs.md)

### `not`

```

  /* if not new name is given, use the one we stored from the load */
  if(!file && altsvc->filename)
```

[↑ Back to docs](altsvc_c_docs.md)

### `now`

```
    return ALPN_h3;
  return ALPN_none; /* unknown, probably rubbish input */
}
```

[↑ Back to docs](altsvc_c_docs.md)

### `num`

```

static enum alpnid alpn2alpnid(char *name)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `number`

```
 * Currently this function rejects invalid data without returning an error.
 * Invalid hostname, port number will result in the specific alternative
 ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `numerical`

```
              break;
            /* we store the IPv6 numerical address *with* brackets */
            len += 2;
```

[↑ Back to docs](altsvc_c_docs.md)


## O

### `of`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](altsvc_c_docs.md)

### `off`

```
  if((hlen > 2) && srchost[0] == '[') {
    /* IPv6 address, strip off brackets */
    srchost++;
```

[↑ Back to docs](altsvc_c_docs.md)

### `one`

```
    return ALPN_h3;
  return ALPN_none; /* unknown, probably rubbish input */
}
```

[↑ Back to docs](altsvc_c_docs.md)

### `only`

```

/* only returns SERIOUS errors */
static CURLcode altsvc_add(struct altsvcinfo *asi, char *line)
```

[↑ Back to docs](altsvc_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](altsvc_c_docs.md)

### `option`

```
        const char *value_ptr;
        char option[32];
        unsigned long num;
```

[↑ Back to docs](altsvc_c_docs.md)

### `optional`

```
          break;
        /* Handle the optional 'ma' and 'persist' flags. Unknown flags
           are skipped. */
```

[↑ Back to docs](altsvc_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](altsvc_c_docs.md)

### `org`

```
 * The Alt-Svc: header is defined in RFC 7838:
 * https://datatracker.ietf.org/doc/html/rfc7838
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `oriented`

```
/*
 * Load alt-svc entries from the given file. The text based line-oriented file
 * format is documented here: https://curl.se/docs/alt-svc.html
```

[↑ Back to docs](altsvc_c_docs.md)

### `origin`

```

/* altsvc_flush() removes all alternatives for this source origin from the
   list */
```

[↑ Back to docs](altsvc_c_docs.md)

### `out`

```
/*
 * Write this single altsvc entry to a single output line
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `output`

```
/*
 * Write this single altsvc entry to a single output line
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `over`

```
            Curl_llist_append(&asi->list, as, &as->node);
            infof(data, "Added alt-svc: %s:%d over %s", dsthost, dstport,
                  ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `own`

```
    return ALPN_h3;
  return ALPN_none; /* unknown, probably rubbish input */
}
```

[↑ Back to docs](altsvc_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `parsedate`

```
#include "strcase.h"
#include "parsedate.h"
#include "sendf.h"
```

[↑ Back to docs](altsvc_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](altsvc_c_docs.md)

### `pass`

```
/*
 * Curl_altsvc_ctrl() passes on the external bitmask.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `passes`

```
/*
 * Curl_altsvc_ctrl() passes on the external bitmask.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](altsvc_c_docs.md)

### `persist`

```
  unsigned int prio;
  unsigned int persist;
  int rc;
```

[↑ Back to docs](altsvc_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](altsvc_c_docs.md)

### `play`

```
#ifdef DEBUGBUILD
/* to play well with debug builds, we can *set* a fixed time this will
   return */
```

[↑ Back to docs](altsvc_c_docs.md)

### `pointer`

```
    free(altsvc);
    *altsvcp = NULL; /* clear the pointer */
  }
```

[↑ Back to docs](altsvc_c_docs.md)

### `points`

```
 *
 * 'value' points to the header *value*. That is contents to the right of the
 * header name.
```

[↑ Back to docs](altsvc_c_docs.md)

### `port`

```
                                      enum alpnid dstalpnid,
                                      unsigned int srcport,
                             ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `present`

```
/* hostcompare() returns true if 'host' matches 'check'. The first host
 * argument may have a trailing dot present that will be ignored.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `presented`

```
      if(*p == ',') {
        /* comma means another alternative is presented */
        p++;
```

[↑ Back to docs](altsvc_c_docs.md)

### `prevent`

```
 *
 * This function only returns error on major problems that prevent alt-svc
 * handling to work completely. It will ignore individual syntactical er...
```

[↑ Back to docs](altsvc_c_docs.md)

### `prio`

```
  unsigned int dstport;
  unsigned int prio;
  unsigned int persist;
```

[↑ Back to docs](altsvc_c_docs.md)

### `private`

```

  /* we need a private copy of the filename so that the altsvc cache file
     name survives an easy handle reset */
```

[↑ Back to docs](altsvc_c_docs.md)

### `probably`

```
    return ALPN_h3;
  return ALPN_none; /* unknown, probably rubbish input */
}
```

[↑ Back to docs](altsvc_c_docs.md)

### `problems`

```
 *
 * This function only returns error on major problems that prevent alt-svc
 * handling to work completely. It will ignore individual syntactical er...
```

[↑ Back to docs](altsvc_c_docs.md)

### `protocol`

```
 * Invalid hostname, port number will result in the specific alternative
 * being rejected. Unknown protocols are skipped.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `protocols`

```
 * Invalid hostname, port number will result in the specific alternative
 * being rejected. Unknown protocols are skipped.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `protop`

```
  size_t len;
  const char *protop;
  const char *p = *ptr;
```

[↑ Back to docs](altsvc_c_docs.md)

### `ptr`

```
    while(Curl_get_line(&buf, fp)) {
      char *lineptr = Curl_dyn_ptr(&buf);
      while(*lineptr && ISBLANK(*lineptr))
```

[↑ Back to docs](altsvc_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](altsvc_c_docs.md)


## Q

### `quote`

```
        char *end_ptr;
        bool quoted = FALSE;
        time_t maxage = 24 * 3600; /* default is 24 hours */
```

[↑ Back to docs](altsvc_c_docs.md)

### `quoted`

```
        char *end_ptr;
        bool quoted = FALSE;
        time_t maxage = 24 * 3600; /* default is 24 hours */
```

[↑ Back to docs](altsvc_c_docs.md)


## R

### `RFC`

```
/*
 * The Alt-Svc: header is defined in RFC 7838:
 * https://datatracker.ietf.org/doc/html/rfc7838
```

[↑ Back to docs](altsvc_c_docs.md)

### `Return`

```
/*
 * Return TRUE on a match
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `read`

```
  if((altsvc->flags & CURLALTSVC_READONLYFILE) || !file || !file[0])
    /* marked as read-only, no file or zero length filename */
    return CURLE_O...
```

[↑ Back to docs](altsvc_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](altsvc_c_docs.md)

### `rejected`

```
 * Invalid hostname, port number will result in the specific alternative
 * being rejected. Unknown protocols are skipped.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `rejects`

```
 *
 * Currently this function rejects invalid data without returning an error.
 * Invalid hostname, port number will result in the specific alternativ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `remove`

```

/* altsvc_flush() removes all alternatives for this source origin from the
   list */
```

[↑ Back to docs](altsvc_c_docs.md)

### `removes`

```

/* altsvc_flush() removes all alternatives for this source origin from the
   list */
```

[↑ Back to docs](altsvc_c_docs.md)

### `rename`

```
#include "fopen.h"
#include "rename.h"
#include "strdup.h"
```

[↑ Back to docs](altsvc_c_docs.md)

### `reset`

```
  /* we need a private copy of the filename so that the altsvc cache file
     name survives an easy handle reset */
  free(asi->filename);
```

[↑ Back to docs](altsvc_c_docs.md)

### `resources`

```
 * Curl_altsvc_cleanup() frees an altsvc cache instance and all associated
 * resources.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `response`

```
/*
 * Curl_altsvc_parse() takes an incoming alt-svc response header and stores
 * the data correctly in the cache.
```

[↑ Back to docs](altsvc_c_docs.md)

### `result`

```
{
  CURLcode result = CURLE_OK;
  FILE *fp;
```

[↑ Back to docs](altsvc_c_docs.md)

### `return`

```
  if(strcasecompare(name, "h1"))
    return ALPN_h1;
  if(strcasecompare(name, "h2"))
```

[↑ Back to docs](altsvc_c_docs.md)

### `returning`

```
 *
 * Currently this function rejects invalid data without returning an error.
 * Invalid hostname, port number will result in the specific alternativ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `returns`

```

/* only returns SERIOUS errors */
static CURLcode altsvc_add(struct altsvcinfo *asi, char *line)
```

[↑ Back to docs](altsvc_c_docs.md)

### `rfc7838`

```
 * The Alt-Svc: header is defined in RFC 7838:
 * https://datatracker.ietf.org/doc/html/rfc7838
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `right`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `risk`

```
    fputs("# Your alt-svc cache. https://curl.se/docs/alt-svc.html\n"
          "# This file was generated by libcurl! Edit at your own risk.\n",
    ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `rubbish`

```
    return ALPN_h3;
  return ALPN_none; /* unknown, probably rubbish input */
}
```

[↑ Back to docs](altsvc_c_docs.md)


## S

### `SERIOUS`

```

/* only returns SERIOUS errors */
static CURLcode altsvc_add(struct altsvcinfo *asi, char *line)
```

[↑ Back to docs](altsvc_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `See`

```
            /* The expires time also needs to take the Age: value (if any) into
               account. [See RFC 7838 section 3.1] */
            as->...
```

[↑ Back to docs](altsvc_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](altsvc_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `Svc`

```
/*
 * The Alt-Svc: header is defined in RFC 7838:
 * https://datatracker.ietf.org/doc/html/rfc7838
```

[↑ Back to docs](altsvc_c_docs.md)

### `same`

```
  struct altsvc *as;
  unsigned short dstport = srcport; /* the same by default */
  CURLcode result = getalnum(&p, alpnbuf, sizeof(alpnbuf));
```

[↑ Back to docs](altsvc_c_docs.md)

### `section`

```
            /* The expires time also needs to take the Age: value (if any) into
               account. [See RFC 7838 section 3.1] */
            as->...
```

[↑ Back to docs](altsvc_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](altsvc_c_docs.md)

### `semicolon`

```
            break;
          p++; /* pass the semicolon */
          if(!*p || ISNEWLINE(*p))
```

[↑ Back to docs](altsvc_c_docs.md)

### `sendf`

```
#include "parsedate.h"
#include "sendf.h"
#include "warnless.h"
```

[↑ Back to docs](altsvc_c_docs.md)

### `set`

```
 */
#include "curl_setup.h"

```

[↑ Back to docs](altsvc_c_docs.md)

### `shiny`

```
  /* Example line:
     h2 example.com 443 h3 shiny.example.com 8443 "20191231 10:00:00" 1
   */
```

[↑ Back to docs](altsvc_c_docs.md)

### `short`

```
static void altsvc_flush(struct altsvcinfo *asi, enum alpnid srcalpnid,
                         const char *srchost, unsigned short srcport)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](altsvc_c_docs.md)

### `single`

```
/*
 * Write this single altsvc entry to a single output line
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `size_t`

```
  struct altsvc *as = calloc(1, sizeof(struct altsvc));
  size_t hlen;
  size_t dlen;
```

[↑ Back to docs](altsvc_c_docs.md)

### `sizeof`

```
{
  struct altsvc *as = calloc(1, sizeof(struct altsvc));
  size_t hlen;
```

[↑ Back to docs](altsvc_c_docs.md)

### `skip`

```
      if(*lineptr == '#')
        /* skip commented lines */
        continue;
```

[↑ Back to docs](altsvc_c_docs.md)

### `skipped`

```
 * Invalid hostname, port number will result in the specific alternative
 * being rejected. Unknown protocols are skipped.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](altsvc_c_docs.md)

### `something`

```
 * Curl_altsvc_init() creates a new altsvc cache.
 * It returns the new instance or NULL if something goes wrong.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `source`

```
 * Curl_altsvc_cleanup() frees an altsvc cache instance and all associated
 * resources.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `specific`

```
 * Currently this function rejects invalid data without returning an error.
 * Invalid hostname, port number will result in the specific alternative
 ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `src`

```
{
  free(as->src.host);
  free(as->dst.host);
```

[↑ Back to docs](altsvc_c_docs.md)

### `src6_post`

```
  const char *src6_pre = "";
  const char *src6_post = "";
  CURLcode result = Curl_gmtime(as->expires, &stamp);
```

[↑ Back to docs](altsvc_c_docs.md)

### `src6_pre`

```
  const char *dst6_post = "";
  const char *src6_pre = "";
  const char *src6_post = "";
```

[↑ Back to docs](altsvc_c_docs.md)

### `srcalpn`

```
                                      const char *dsthost,
                                      enum alpnid srcalpnid,
                              ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `srcalpnid`

```
                                      const char *dsthost,
                                      enum alpnid srcalpnid,
                              ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `srchost`

```

static struct altsvc *altsvc_createid(const char *srchost,
                                      const char *dsthost,
```

[↑ Back to docs](altsvc_c_docs.md)

### `srcport`

```
                                      enum alpnid dstalpnid,
                                      unsigned int srcport,
                             ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `sscanf`

```

  rc = sscanf(line,
              "%" MAX_ALTSVC_ALPNLENSTR "s %" MAX_ALTSVC_HOSTLENSTR "s %u "
```

[↑ Back to docs](altsvc_c_docs.md)

### `stamp`

```
{
  struct tm stamp;
  const char *dst6_pre = "";
```

[↑ Back to docs](altsvc_c_docs.md)

### `starts`

```
        if(*p != ':') {
          /* hostname starts here */
          const char *hostp = p;
```

[↑ Back to docs](altsvc_c_docs.md)

### `static`

```

static enum alpnid alpn2alpnid(char *name)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `store`

```
  FILE *out;
  char *tempstore = NULL;

```

[↑ Back to docs](altsvc_c_docs.md)

### `stored`

```

  /* if not new name is given, use the one we stored from the load */
  if(!file && altsvc->filename)
```

[↑ Back to docs](altsvc_c_docs.md)

### `stores`

```
/*
 * Curl_altsvc_parse() takes an incoming alt-svc response header and stores
 * the data correctly in the cache.
```

[↑ Back to docs](altsvc_c_docs.md)

### `strcase`

```
#include "curl_get_line.h"
#include "strcase.h"
#include "parsedate.h"
```

[↑ Back to docs](altsvc_c_docs.md)

### `strcasecompare`

```
{
  if(strcasecompare(name, "h1"))
    return ALPN_h1;
```

[↑ Back to docs](altsvc_c_docs.md)

### `strdup`

```
#include "rename.h"
#include "strdup.h"
#include "inet_pton.h"
```

[↑ Back to docs](altsvc_c_docs.md)

### `string`

```
      /* after the double quote there can be a comma if there is another
         string or a semicolon if no more */
      if(*p == ',') {
```

[↑ Back to docs](altsvc_c_docs.md)

### `strip`

```
  if((hlen > 2) && srchost[0] == '[') {
    /* IPv6 address, strip off brackets */
    srchost++;
```

[↑ Back to docs](altsvc_c_docs.md)

### `strlen`

```
    return NULL;
  hlen = strlen(srchost);
  dlen = strlen(dsthost);
```

[↑ Back to docs](altsvc_c_docs.md)

### `strncasecompare`

```
    return FALSE;
  return strncasecompare(host, check, hlen);
}
```

[↑ Back to docs](altsvc_c_docs.md)

### `strspn`

```
            /* pass all valid IPv6 letters - does not handle zone id */
            len = strspn(++p, "0123456789abcdefABCDEF:.");
            if(p[le...
```

[↑ Back to docs](altsvc_c_docs.md)

### `strtol`

```
  if(timestr) {
    long val = strtol(timestr, NULL, 10);
    return (time_t)val;
```

[↑ Back to docs](altsvc_c_docs.md)

### `strtoul`

```
            /* a port number */
            port = strtoul(p, &end_ptr, 10);
          else
```

[↑ Back to docs](altsvc_c_docs.md)

### `struct`

```

static void altsvc_free(struct altsvc *as)
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `survives`

```
  /* we need a private copy of the filename so that the altsvc cache file
     name survives an easy handle reset */
  free(asi->filename);
```

[↑ Back to docs](altsvc_c_docs.md)

### `svc`

```
#include "urldata.h"
#include "altsvc.h"
#include "curl_get_line.h"
```

[↑ Back to docs](altsvc_c_docs.md)

### `switch`

```
{
  switch(id) {
  case ALPN_h1:
```

[↑ Back to docs](altsvc_c_docs.md)

### `syntactical`

```
 * This function only returns error on major problems that prevent alt-svc
 * handling to work completely. It will ignore individual syntactical error...
```

[↑ Back to docs](altsvc_c_docs.md)

### `syntax`

```
            if(p[len] != ']')
              /* invalid host syntax, bail out */
              break;
```

[↑ Back to docs](altsvc_c_docs.md)


## T

### `TRUE`

```
        bool persist = FALSE;
        bool valid = TRUE;
        p++;
```

[↑ Back to docs](altsvc_c_docs.md)

### `That`

```
 *
 * 'value' points to the header *value*. That is contents to the right of the
 * header name.
```

[↑ Back to docs](altsvc_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](altsvc_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](altsvc_c_docs.md)

### `take`

```
/*
 * Curl_altsvc_parse() takes an incoming alt-svc response header and stores
 * the data correctly in the cache.
```

[↑ Back to docs](altsvc_c_docs.md)

### `takes`

```
/*
 * Curl_altsvc_parse() takes an incoming alt-svc response header and stores
 * the data correctly in the cache.
```

[↑ Back to docs](altsvc_c_docs.md)

### `tempstore`

```
  FILE *out;
  char *tempstore = NULL;

```

[↑ Back to docs](altsvc_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](altsvc_c_docs.md)

### `text`

```
/*
 * Load alt-svc entries from the given file. The text based line-oriented file
 * format is documented here: https://curl.se/docs/alt-svc.html
```

[↑ Back to docs](altsvc_c_docs.md)

### `that`

```
 *
 * This function only returns error on major problems that prevent alt-svc
 * handling to work completely. It will ignore individual syntactical er...
```

[↑ Back to docs](altsvc_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](altsvc_c_docs.md)

### `there`

```
        break;
      /* after the double quote there can be a comma if there is another
         string or a semicolon if no more */
```

[↑ Back to docs](altsvc_c_docs.md)

### `they`

```
  if(hlen != clen)
    /* they cannot match if they have different lengths */
    return FALSE;
```

[↑ Back to docs](altsvc_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](altsvc_c_docs.md)

### `time`

```
    struct altsvc *as;
    time_t expires = Curl_getdate_capped(date);
    as = altsvc_create(srchost, dsthost, srcalpn, dstalpn, srcport, dstport);
```

[↑ Back to docs](altsvc_c_docs.md)

### `time_t`

```
    struct altsvc *as;
    time_t expires = Curl_getdate_capped(date);
    as = altsvc_create(srchost, dsthost, srcalpn, dstalpn, srcport, dstport);
```

[↑ Back to docs](altsvc_c_docs.md)

### `timestr`

```
{
  char *timestr = getenv("CURL_TIME");
  (void)unused;
```

[↑ Back to docs](altsvc_c_docs.md)

### `tm`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `tm_hour`

```
          stamp.tm_year + 1900, stamp.tm_mon + 1, stamp.tm_mday,
          stamp.tm_hour, stamp.tm_min, stamp.tm_sec,
          as->persist, as->prio)...
```

[↑ Back to docs](altsvc_c_docs.md)

### `tm_mday`

```

          stamp.tm_year + 1900, stamp.tm_mon + 1, stamp.tm_mday,
          stamp.tm_hour, stamp.tm_min, stamp.tm_sec,
```

[↑ Back to docs](altsvc_c_docs.md)

### `tm_min`

```
          stamp.tm_year + 1900, stamp.tm_mon + 1, stamp.tm_mday,
          stamp.tm_hour, stamp.tm_min, stamp.tm_sec,
          as->persist, as->prio)...
```

[↑ Back to docs](altsvc_c_docs.md)

### `tm_mon`

```

          stamp.tm_year + 1900, stamp.tm_mon + 1, stamp.tm_mday,
          stamp.tm_hour, stamp.tm_min, stamp.tm_sec,
```

[↑ Back to docs](altsvc_c_docs.md)

### `tm_sec`

```
          stamp.tm_year + 1900, stamp.tm_mon + 1, stamp.tm_mday,
          stamp.tm_hour, stamp.tm_min, stamp.tm_sec,
          as->persist, as->prio)...
```

[↑ Back to docs](altsvc_c_docs.md)

### `tm_year`

```

          stamp.tm_year + 1900, stamp.tm_mon + 1, stamp.tm_mday,
          stamp.tm_hour, stamp.tm_min, stamp.tm_sec,
```

[↑ Back to docs](altsvc_c_docs.md)

### `too`

```
          if(result) {
            /* skip option if name is too long */
            option[0] = '\0';
```

[↑ Back to docs](altsvc_c_docs.md)

### `trailing`

```
  else if(srchost[hlen - 1] == '.')
    /* strip off trailing dot */
    hlen--;
```

[↑ Back to docs](altsvc_c_docs.md)

### `true`

```

/* hostcompare() returns true if 'host' matches 'check'. The first host
 * argument may have a trailing dot present that will be ignored.
```

[↑ Back to docs](altsvc_c_docs.md)


## U

### `ULONG_MAX`

```
          num = strtoul(value_ptr, &end_ptr, 10);
          if((end_ptr != value_ptr) && (num < ULONG_MAX)) {
            if(strcasecompare("ma", opti...
```

[↑ Back to docs](altsvc_c_docs.md)

### `USE_HTTP2`

```
  asi->flags = CURLALTSVC_H1
#ifdef USE_HTTP2
    | CURLALTSVC_H2
```

[↑ Back to docs](altsvc_c_docs.md)

### `USE_HTTP3`

```
#endif
#ifdef USE_HTTP3
    | CURLALTSVC_H3
```

[↑ Back to docs](altsvc_c_docs.md)

### `USE_IPV6`

```
    return result;
#ifdef USE_IPV6
  else {
```

[↑ Back to docs](altsvc_c_docs.md)

### `USHRT_MAX`

```
            end_ptr = (char *)p; /* not left uninitialized */
          if(!port || port > USHRT_MAX || end_ptr == p || *end_ptr != '\"') {
          ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `Unknown`

```
 * Invalid hostname, port number will result in the specific alternative
 * being rejected. Unknown protocols are skipped.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `undef`

```
}
#undef time
#define time(x) altsvc_debugtime(x)
```

[↑ Back to docs](altsvc_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](altsvc_c_docs.md)

### `uninitialized`

```
          else
            end_ptr = (char *)p; /* not left uninitialized */
          if(!port || port > USHRT_MAX || end_ptr == p || *end_ptr != '\"...
```

[↑ Back to docs](altsvc_c_docs.md)

### `unknown`

```
    return ALPN_h3;
  return ALPN_none; /* unknown, probably rubbish input */
}
```

[↑ Back to docs](altsvc_c_docs.md)

### `unlink`

```
    if(result && tempstore)
      unlink(tempstore);
  }
```

[↑ Back to docs](altsvc_c_docs.md)

### `unsigned`

```
                                      enum alpnid dstalpnid,
                                      unsigned int srcport,
                             ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `unused`

```
  else {
    char ipv6_unused[16];
    if(1 == Curl_inet_pton(AF_INET6, as->dst.host, ipv6_unused)) {
```

[↑ Back to docs](altsvc_c_docs.md)

### `urldata`

```
#include <curl/curl.h>
#include "urldata.h"
#include "altsvc.h"
```

[↑ Back to docs](altsvc_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](altsvc_c_docs.md)


## V

### `val`

```
  if(timestr) {
    long val = strtol(timestr, NULL, 10);
    return (time_t)val;
```

[↑ Back to docs](altsvc_c_docs.md)

### `valid`

```
 *
 * Currently this function rejects invalid data without returning an error.
 * Invalid hostname, port number will result in the specific alternativ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `value`

```
 *
 * 'value' points to the header *value*. That is contents to the right of the
 * header name.
```

[↑ Back to docs](altsvc_c_docs.md)

### `value_ptr`

```
        const char *dsthost = "";
        const char *value_ptr;
        char option[32];
```

[↑ Back to docs](altsvc_c_docs.md)

### `versions`

```
                        struct altsvc **dstentry,
                        const int versions) /* one or more bits */
{
```

[↑ Back to docs](altsvc_c_docs.md)

### `void`

```

static void altsvc_free(struct altsvc *as)
{
```

[↑ Back to docs](altsvc_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](altsvc_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](altsvc_c_docs.md)

### `Write`

```
/*
 * Write this single altsvc entry to a single output line
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `warnless`

```
#include "sendf.h"
#include "warnless.h"
#include "fopen.h"
```

[↑ Back to docs](altsvc_c_docs.md)

### `was`

```
    fputs("# Your alt-svc cache. https://curl.se/docs/alt-svc.html\n"
          "# This file was generated by libcurl! Edit at your own risk.\n",
    ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `well`

```
#ifdef DEBUGBUILD
/* to play well with debug builds, we can *set* a fixed time this will
   return */
```

[↑ Back to docs](altsvc_c_docs.md)

### `when`

```
          if(!entries++)
            /* Flush cached alternatives for this source origin, if any - when
               this is the first entry of the ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](altsvc_c_docs.md)

### `while`

```
    Curl_dyn_init(&buf, MAX_ALTSVC_LINE);
    while(Curl_get_line(&buf, fp)) {
      char *lineptr = Curl_dyn_ptr(&buf);
```

[↑ Back to docs](altsvc_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](altsvc_c_docs.md)

### `wide`

```

/* ---- library-wide functions below ---- */

```

[↑ Back to docs](altsvc_c_docs.md)

### `will`

```
 * This function only returns error on major problems that prevent alt-svc
 * handling to work completely. It will ignore individual syntactical error...
```

[↑ Back to docs](altsvc_c_docs.md)

### `with`

```
#ifdef DEBUGBUILD
/* to play well with debug builds, we can *set* a fixed time this will
   return */
```

[↑ Back to docs](altsvc_c_docs.md)

### `without`

```
 *
 * Currently this function rejects invalid data without returning an error.
 * Invalid hostname, port number will result in the specific alternativ...
```

[↑ Back to docs](altsvc_c_docs.md)

### `work`

```
 * This function only returns error on major problems that prevent alt-svc
 * handling to work completely. It will ignore individual syntactical error...
```

[↑ Back to docs](altsvc_c_docs.md)

### `writes`

```
/*
 * Curl_altsvc_save() writes the altsvc cache to a file.
 */
```

[↑ Back to docs](altsvc_c_docs.md)

### `wrong`

```
 * Curl_altsvc_init() creates a new altsvc cache.
 * It returns the new instance or NULL if something goes wrong.
 */
```

[↑ Back to docs](altsvc_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](altsvc_c_docs.md)

### `Your`

```
  if(!result) {
    fputs("# Your alt-svc cache. https://curl.se/docs/alt-svc.html\n"
          "# This file was generated by libcurl! Edit at your ow...
```

[↑ Back to docs](altsvc_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](altsvc_c_docs.md)

### `your`

```
    fputs("# Your alt-svc cache. https://curl.se/docs/alt-svc.html\n"
          "# This file was generated by libcurl! Edit at your own risk.\n",
    ...
```

[↑ Back to docs](altsvc_c_docs.md)


## Z

### `zero`

```
  if((altsvc->flags & CURLALTSVC_READONLYFILE) || !file || !file[0])
    /* marked as read-only, no file or zero length filename */
    return CURLE_O...
```

[↑ Back to docs](altsvc_c_docs.md)

### `zone`

```
          if(*p == '[') {
            /* pass all valid IPv6 letters - does not handle zone id */
            len = strspn(++p, "0123456789abcdefABCDE...
```

[↑ Back to docs](altsvc_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
