# Keywords Index: hsts.c

**Source:** `third_party/curl/lib/hsts.c`
**Total Keywords:** 408

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hsts_c_docs.md)

### `activated`

```
  if(!h)
    /* no cache activated */
    return CURLE_OK;
```

[↑ Back to docs](hsts_c_docs.md)

### `add`

```
  if(Curl_host_is_ipnum(hostname))
    /* "explicit IP address identification of all forms is excluded."
       / RFC 6797 */
```

[↑ Back to docs](hsts_c_docs.md)

### `address`

```
  if(Curl_host_is_ipnum(hostname))
    /* "explicit IP address identification of all forms is excluded."
       / RFC 6797 */
```

[↑ Back to docs](hsts_c_docs.md)

### `adjustments`

```
   return */
time_t deltatime; /* allow for "adjustments" for unit test purposes */
static time_t hsts_debugtime(void *unused)
```

[↑ Back to docs](hsts_c_docs.md)

### `age`

```
      p++;
    if(strncasecompare("max-age=", p, 8)) {
      bool quoted = FALSE;
```

[↑ Back to docs](hsts_c_docs.md)

### `all`

```
   return */
time_t deltatime; /* allow for "adjustments" for unit test purposes */
static time_t hsts_debugtime(void *unused)
```

[↑ Back to docs](hsts_c_docs.md)

### `allow`

```
   return */
time_t deltatime; /* allow for "adjustments" for unit test purposes */
static time_t hsts_debugtime(void *unused)
```

[↑ Back to docs](hsts_c_docs.md)

### `already`

```

  /* check if it already exists */
  sts = Curl_hsts(h, hostname, FALSE);
```

[↑ Back to docs](hsts_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hsts_c_docs.md)

### `any`

```
  if(hlen && (hostname[hlen - 1] == '.'))
    /* strip off any trailing dot */
    --hlen;
```

[↑ Back to docs](hsts_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hsts_c_docs.md)

### `argument`

```
 *
 * The 'subdomain' argument tells the function if subdomain matching should be
 * attempted.
```

[↑ Back to docs](hsts_c_docs.md)

### `attempt`

```
    else {
      /* unknown directive, do a lame attempt to skip */
      while(*p && (*p != ';'))
```

[↑ Back to docs](hsts_c_docs.md)

### `attempted`

```
 * The 'subdomain' argument tells the function if subdomain matching should be
 * attempted.
 */
```

[↑ Back to docs](hsts_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hsts_c_docs.md)


## B

### `bail`

```
        if(!e.name[0])
          /* bail out if no name was stored */
          return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](hsts_c_docs.md)

### `based`

```
/*
 * Load the HSTS cache from the given file. The text based line-oriented file
 * format is documented here: https://curl.se/docs/hsts.html
```

[↑ Back to docs](hsts_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hsts_c_docs.md)

### `bitfield`

```
        result = hsts_create(h, e.name,
                             /* bitfield to bool conversion: */
                             e.includeSubDomai...
```

[↑ Back to docs](hsts_c_docs.md)

### `bool`

```
                            const char *hostname,
                            bool subdomains,
                            curl_off_t expires)
```

[↑ Back to docs](hsts_c_docs.md)

### `break`

```
      if(result)
        break;
    }
```

[↑ Back to docs](hsts_c_docs.md)

### `buf`

```
  if(h) {
    char buffer[MAX_HSTS_HOSTLEN + 1];
    time_t now = time(NULL);
```

[↑ Back to docs](hsts_c_docs.md)

### `buffer`

```
  if(h) {
    char buffer[MAX_HSTS_HOSTLEN + 1];
    time_t now = time(NULL);
```

[↑ Back to docs](hsts_c_docs.md)

### `builds`

```
#if defined(DEBUGBUILD) || defined(UNITTESTS)
/* to play well with debug builds, we can *set* a fixed time this will
   return */
```

[↑ Back to docs](hsts_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hsts_c_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```
      else if(sc == CURLSTS_FAIL)
        return CURLE_ABORTED_BY_CALLBACK;
    } while(sc == CURLSTS_OK);
```

[↑ Back to docs](hsts_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
      if(gotma)
        return CURLE_BAD_FUNCTION_ARGUMENT;

```

[↑ Back to docs](hsts_c_docs.md)

### `CURLE_OK`

```
  }
  return CURLE_OK;
}
```

[↑ Back to docs](hsts_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    if(!sts)
      return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](hsts_c_docs.md)

### `CURLE_WRITE_ERROR`

```
    if(!result && tempstore && Curl_rename(tempstore, file))
      result = CURLE_WRITE_ERROR;

```

[↑ Back to docs](hsts_c_docs.md)

### `CURLHSTS_READONLYFILE`

```

  if((h->flags & CURLHSTS_READONLYFILE) || !file || !file[0])
    /* marked as read-only, no file or zero length filename */
```

[↑ Back to docs](hsts_c_docs.md)

### `CURLSTS_FAIL`

```
  *stop = (sc != CURLSTS_OK);
  return sc == CURLSTS_FAIL ? CURLE_BAD_FUNCTION_ARGUMENT : CURLE_OK;
}
```

[↑ Back to docs](hsts_c_docs.md)

### `CURLSTS_OK`

```
                            data->set.hsts_write_userp);
  *stop = (sc != CURLSTS_OK);
  return sc == CURLSTS_FAIL ? CURLE_BAD_FUNCTION_ARGUMENT : CUR...
```

[↑ Back to docs](hsts_c_docs.md)

### `CURLSTScode`

```
  struct curl_hstsentry e;
  CURLSTScode sc;
  struct tm stamp;
```

[↑ Back to docs](hsts_c_docs.md)

### `CURL_DISABLE_HSTS`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_HSTS)
#include <curl/curl.h>
```

[↑ Back to docs](hsts_c_docs.md)

### `CURL_DISABLE_HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_HSTS)
#include <curl/curl.h>
```

[↑ Back to docs](hsts_c_docs.md)

### `CURL_LOCK_ACCESS_SINGLE`

```
  if(l) {
    Curl_share_lock(data, CURL_LOCK_DATA_HSTS, CURL_LOCK_ACCESS_SINGLE);

```

[↑ Back to docs](hsts_c_docs.md)

### `CURL_LOCK_DATA_HSTS`

```
  if(l) {
    Curl_share_lock(data, CURL_LOCK_DATA_HSTS, CURL_LOCK_ACCESS_SINGLE);

```

[↑ Back to docs](hsts_c_docs.md)

### `CURL_OFFT_FLOW`

```
      offt = curlx_strtoofft(p, &endp, 10, &expires);
      if(offt == CURL_OFFT_FLOW)
        expires = CURL_OFF_T_MAX;
```

[↑ Back to docs](hsts_c_docs.md)

### `CURL_OFF_T_MAX`

```
      if(offt == CURL_OFFT_FLOW)
        expires = CURL_OFF_T_MAX;
      else if(offt)
```

[↑ Back to docs](hsts_c_docs.md)

### `CURL_TIME`

```
{
  char *timestr = getenv("CURL_TIME");
  (void)unused;
```

[↑ Back to docs](hsts_c_docs.md)

### `CURLcode`

```

static CURLcode hsts_create(struct hsts *h,
                            const char *hostname,
```

[↑ Back to docs](hsts_c_docs.md)

### `CURLofft`

```
      bool quoted = FALSE;
      CURLofft offt;
      char *endp;
```

[↑ Back to docs](hsts_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_dyn_free`

```
    }
    Curl_dyn_free(&buf); /* free the line buffer */
    fclose(fp);
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_dyn_init`

```
    struct dynbuf buf;
    Curl_dyn_init(&buf, MAX_HSTS_LINE);
    while(Curl_get_line(&buf, fp)) {
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_dyn_ptr`

```
    while(Curl_get_line(&buf, fp)) {
      char *lineptr = Curl_dyn_ptr(&buf);
      while(*lineptr && ISBLANK(*lineptr))
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_easy`

```
 */
static CURLcode hsts_push(struct Curl_easy *data,
                          struct curl_index *i,
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_fopen`

```

  result = Curl_fopen(data, file, &out, &tempstore);
  if(!result) {
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_get_line`

```
    Curl_dyn_init(&buf, MAX_HSTS_LINE);
    while(Curl_get_line(&buf, fp)) {
      char *lineptr = Curl_dyn_ptr(&buf);
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_getdate_capped`

```
  if(2 == rc) {
    time_t expires = strcmp(date, UNLIMITED) ? Curl_getdate_capped(date) :
      TIME_T_MAX;
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_gmtime`

```
  if(sts->expires != TIME_T_MAX) {
    result = Curl_gmtime((time_t)sts->expires, &stamp);
    if(result)
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_host_is_ipnum`

```

  if(Curl_host_is_ipnum(hostname))
    /* "explicit IP address identification of all forms is excluded."
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_hsts`

```

struct hsts *Curl_hsts_init(void)
{
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_hsts_cleanup`

```

void Curl_hsts_cleanup(struct hsts **hp)
{
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_hsts_init`

```

struct hsts *Curl_hsts_init(void)
{
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_hsts_loadcb`

```
/*
 * Curl_hsts_loadcb() loads HSTS from callback
 */
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_hsts_loadfile`

```
/*
 * Curl_hsts_loadfile() loads HSTS from file
 */
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_hsts_loadfiles`

```

void Curl_hsts_loadfiles(struct Curl_easy *data)
{
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_hsts_parse`

```

CURLcode Curl_hsts_parse(struct hsts *h, const char *hostname,
                         const char *header)
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_hsts_save`

```
 */
CURLcode Curl_hsts_save(struct Curl_easy *data, struct hsts *h,
                        const char *file)
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_https_save`

```
/*
 * Curl_https_save() writes the HSTS cache to file and callback.
 */
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_llist_append`

```
    sts->includeSubDomains = subdomains;
    Curl_llist_append(&h->list, sts, &sts->node);
  }
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_llist_element`

```
  if(h) {
    struct Curl_llist_element *e;
    struct Curl_llist_element *n;
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_llist_init`

```
  if(h) {
    Curl_llist_init(&h->list, NULL);
  }
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_llist_remove`

```
    if(sts) {
      Curl_llist_remove(&h->list, &sts->node, NULL);
      hsts_free(sts);
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_memdup0`

```

    duphost = Curl_memdup0(hostname, hlen);
    if(!duphost) {
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_rename`

```
    fclose(out);
    if(!result && tempstore && Curl_rename(tempstore, file))
      result = CURLE_WRITE_ERROR;
```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_share_lock`

```
  if(l) {
    Curl_share_lock(data, CURL_LOCK_DATA_HSTS, CURL_LOCK_ACCESS_SINGLE);

```

[↑ Back to docs](hsts_c_docs.md)

### `Curl_share_unlock`

```
    }
    Curl_share_unlock(data, CURL_LOCK_DATA_HSTS);
  }
```

[↑ Back to docs](hsts_c_docs.md)

### `cache`

```
/*
 * Curl_https_save() writes the HSTS cache to file and callback.
 */
```

[↑ Back to docs](hsts_c_docs.md)

### `callback`

```
/*
 * Send this HSTS entry to the write callback.
 */
```

[↑ Back to docs](hsts_c_docs.md)

### `calloc`

```
{
  struct hsts *h = calloc(1, sizeof(struct hsts));
  if(h) {
```

[↑ Back to docs](hsts_c_docs.md)

### `can`

```
#if defined(DEBUGBUILD) || defined(UNITTESTS)
/* to play well with debug builds, we can *set* a fixed time this will
   return */
```

[↑ Back to docs](hsts_c_docs.md)

### `char`

```
{
  char *timestr = getenv("CURL_TIME");
  (void)unused;
```

[↑ Back to docs](hsts_c_docs.md)

### `check`

```

  /* check if it already exists */
  sts = Curl_hsts(h, hostname, FALSE);
```

[↑ Back to docs](hsts_c_docs.md)

### `clean`

```

void Curl_hsts_cleanup(struct hsts **hp)
{
```

[↑ Back to docs](hsts_c_docs.md)

### `com`

```
      p++;
    if(strncasecompare("max-age=", p, 8)) {
      bool quoted = FALSE;
```

[↑ Back to docs](hsts_c_docs.md)

### `commented`

```
      /*
       * Skip empty or commented lines, since we know the line will have a
       * trailing newline from Curl_get_line we can treat length 1...
```

[↑ Back to docs](hsts_c_docs.md)

### `completely`

```
 * This function only returns error on major problems that prevent hsts
 * handling to work completely. It will ignore individual syntactical errors
 ...
```

[↑ Back to docs](hsts_c_docs.md)

### `const`

```
static CURLcode hsts_create(struct hsts *h,
                            const char *hostname,
                            bool subdomains,
```

[↑ Back to docs](hsts_c_docs.md)

### `continue`

```
        hsts_free(sts);
        continue;
      }
```

[↑ Back to docs](hsts_c_docs.md)

### `conversion`

```
        result = hsts_create(h, e.name,
                             /* bitfield to bool conversion: */
                             e.includeSubDomai...
```

[↑ Back to docs](hsts_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hsts_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `count`

```
    /* if there is a write callback */
    struct curl_index i; /* count */
    i.total = h->list.size;
```

[↑ Back to docs](hsts_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `curl_get_line`

```
#include "hsts.h"
#include "curl_get_line.h"
#include "strcase.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `curl_hstsentry`

```
{
  struct curl_hstsentry e;
  CURLSTScode sc;
```

[↑ Back to docs](hsts_c_docs.md)

### `curl_index`

```
static CURLcode hsts_push(struct Curl_easy *data,
                          struct curl_index *i,
                          struct stsentry *sts,
```

[↑ Back to docs](hsts_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `curl_off_t`

```
  if(timestr) {
    curl_off_t val;
    (void)curlx_strtoofft(timestr, NULL, 10, &val);
```

[↑ Back to docs](hsts_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `curl_setup`

```
 */
#include "curl_setup.h"

```

[↑ Back to docs](hsts_c_docs.md)

### `curl_slist`

```
{
  struct curl_slist *l = data->state.hstslist;
  if(l) {
```

[↑ Back to docs](hsts_c_docs.md)

### `curlx_strtoofft`

```
    curl_off_t val;
    (void)curlx_strtoofft(timestr, NULL, 10, &val);

```

[↑ Back to docs](hsts_c_docs.md)

### `currently`

```
/*
 * Return TRUE if the given hostname is currently an HSTS one.
 *
```

[↑ Back to docs](hsts_c_docs.md)


## D

### `DEBUGASSERT`

```
  size_t hlen;
  DEBUGASSERT(h);
  DEBUGASSERT(hostname);
```

[↑ Back to docs](hsts_c_docs.md)

### `DEBUGBUILD`

```

#if defined(DEBUGBUILD) || defined(UNITTESTS)
/* to play well with debug builds, we can *set* a fixed time this will
```

[↑ Back to docs](hsts_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `data`

```
 * The Strict-Transport-Security header is defined in RFC 6797:
 * https://datatracker.ietf.org/doc/html/rfc6797
 */
```

[↑ Back to docs](hsts_c_docs.md)

### `datatracker`

```
 * The Strict-Transport-Security header is defined in RFC 6797:
 * https://datatracker.ietf.org/doc/html/rfc6797
 */
```

[↑ Back to docs](hsts_c_docs.md)

### `date`

```
#include "strtoofft.h"
#include "parsedate.h"
#include "fopen.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `debug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](hsts_c_docs.md)

### `default`

```
      e.namelen = sizeof(buffer)-1;
      e.includeSubDomains = FALSE; /* default */
      e.expire[0] = 0;
```

[↑ Back to docs](hsts_c_docs.md)

### `define`

```
/*
 * The Strict-Transport-Security header is defined in RFC 6797:
 * https://datatracker.ietf.org/doc/html/rfc6797
```

[↑ Back to docs](hsts_c_docs.md)

### `defined`

```
/*
 * The Strict-Transport-Security header is defined in RFC 6797:
 * https://datatracker.ietf.org/doc/html/rfc6797
```

[↑ Back to docs](hsts_c_docs.md)

### `deltatime`

```
   return */
time_t deltatime; /* allow for "adjustments" for unit test purposes */
static time_t hsts_debugtime(void *unused)
```

[↑ Back to docs](hsts_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hsts_c_docs.md)

### `directive`

```
    else {
      /* unknown directive, do a lame attempt to skip */
      while(*p && (*p != ';'))
```

[↑ Back to docs](hsts_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hsts_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hsts_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hsts_c_docs.md)

### `doc`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `documented`

```
 * Load the HSTS cache from the given file. The text based line-oriented file
 * format is documented here: https://curl.se/docs/hsts.html
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `dot`

```
  if(hlen && (hostname[hlen - 1] == '.'))
    /* strip off any trailing dot */
    --hlen;
```

[↑ Back to docs](hsts_c_docs.md)

### `duphost`

```
  if(hlen) {
    char *duphost;
    struct stsentry *sts = calloc(1, sizeof(struct stsentry));
```

[↑ Back to docs](hsts_c_docs.md)

### `dynbuf`

```
  if(fp) {
    struct dynbuf buf;
    Curl_dyn_init(&buf, MAX_HSTS_LINE);
```

[↑ Back to docs](hsts_c_docs.md)


## E

### `Edit`

```
    fputs("# Your HSTS cache. https://curl.se/docs/hsts.html\n"
          "# This file was generated by libcurl! Edit at your own risk.\n",
          ...
```

[↑ Back to docs](hsts_c_docs.md)

### `Example`

```
{
  /* Example lines:
     example.com "20191231 10:00:00"
```

[↑ Back to docs](hsts_c_docs.md)

### `easy`

```
 */
static CURLcode hsts_push(struct Curl_easy *data,
                          struct curl_index *i,
```

[↑ Back to docs](hsts_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `else`

```
        expires = CURL_OFF_T_MAX;
      else if(offt)
        /* invalid max-age */
```

[↑ Back to docs](hsts_c_docs.md)

### `empty`

```
      /*
       * Skip empty or commented lines, since we know the line will have a
       * trailing newline from Curl_get_line we can treat length 1...
```

[↑ Back to docs](hsts_c_docs.md)

### `end`

```
#include "strcase.h"
#include "sendf.h"
#include "strtoofft.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `endif`

```
#define time(x) hsts_debugtime(x)
#endif

```

[↑ Back to docs](hsts_c_docs.md)

### `endp`

```
      CURLofft offt;
      char *endp;

```

[↑ Back to docs](hsts_c_docs.md)

### `entries`

```
      if(sts->expires <= now) {
        /* remove expired entries */
        Curl_llist_remove(&h->list, &sts->node, NULL);
```

[↑ Back to docs](hsts_c_docs.md)

### `entry`

```

static void hsts_free(struct stsentry *e)
{
```

[↑ Back to docs](hsts_c_docs.md)

### `error`

```

/* only returns SERIOUS errors */
static CURLcode hsts_add(struct hsts *h, char *line)
```

[↑ Back to docs](hsts_c_docs.md)

### `errors`

```

/* only returns SERIOUS errors */
static CURLcode hsts_add(struct hsts *h, char *line)
```

[↑ Back to docs](hsts_c_docs.md)

### `etc`

```
 * handling to work completely. It will ignore individual syntactical errors
 * etc.
 */
```

[↑ Back to docs](hsts_c_docs.md)

### `example`

```
  /* Example lines:
     example.com "20191231 10:00:00"
     .example.net "20191231 10:00:00"
```

[↑ Back to docs](hsts_c_docs.md)

### `excluded`

```
  if(Curl_host_is_ipnum(hostname))
    /* "explicit IP address identification of all forms is excluded."
       / RFC 6797 */
```

[↑ Back to docs](hsts_c_docs.md)

### `exists`

```

  /* check if it already exists */
  sts = Curl_hsts(h, hostname, FALSE);
```

[↑ Back to docs](hsts_c_docs.md)

### `expire`

```
                            bool subdomains,
                            curl_off_t expires)
{
```

[↑ Back to docs](hsts_c_docs.md)

### `expired`

```
      if(sts->expires <= now) {
        /* remove expired entries */
        Curl_llist_remove(&h->list, &sts->node, NULL);
```

[↑ Back to docs](hsts_c_docs.md)

### `expires`

```
                            bool subdomains,
                            curl_off_t expires)
{
```

[↑ Back to docs](hsts_c_docs.md)

### `explicit`

```
  if(Curl_host_is_ipnum(hostname))
    /* "explicit IP address identification of all forms is excluded."
       / RFC 6797 */
```

[↑ Back to docs](hsts_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hsts_c_docs.md)


## F

### `FALSE`

```
  curl_off_t expires = 0;
  bool gotma = FALSE;
  bool gotinc = FALSE;
```

[↑ Back to docs](hsts_c_docs.md)

### `FILE`

```
 */
static CURLcode hsts_out(struct stsentry *sts, FILE *fp)
{
```

[↑ Back to docs](hsts_c_docs.md)

### `FOPEN_READTEXT`

```

  fp = fopen(file, FOPEN_READTEXT);
  if(fp) {
```

[↑ Back to docs](hsts_c_docs.md)

### `fclose`

```
    }
    fclose(out);
    if(!result && tempstore && Curl_rename(tempstore, file))
```

[↑ Back to docs](hsts_c_docs.md)

### `fields`

```
  if(sts) {
    /* just update these fields */
    sts->expires = expires;
```

[↑ Back to docs](hsts_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hsts_c_docs.md)

### `filename`

```
    }
    free(h->filename);
    free(h);
```

[↑ Back to docs](hsts_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `fixed`

```
#if defined(DEBUGBUILD) || defined(UNITTESTS)
/* to play well with debug builds, we can *set* a fixed time this will
   return */
```

[↑ Back to docs](hsts_c_docs.md)

### `flags`

```

  if((h->flags & CURLHSTS_READONLYFILE) || !file || !file[0])
    /* marked as read-only, no file or zero length filename */
```

[↑ Back to docs](hsts_c_docs.md)

### `fopen`

```
#include "parsedate.h"
#include "fopen.h"
#include "rename.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `for`

```
   return */
time_t deltatime; /* allow for "adjustments" for unit test purposes */
static time_t hsts_debugtime(void *unused)
```

[↑ Back to docs](hsts_c_docs.md)

### `format`

```
 * Load the HSTS cache from the given file. The text based line-oriented file
 * format is documented here: https://curl.se/docs/hsts.html
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `forms`

```
  if(Curl_host_is_ipnum(hostname))
    /* "explicit IP address identification of all forms is excluded."
       / RFC 6797 */
```

[↑ Back to docs](hsts_c_docs.md)

### `fprintf`

```
      return result;
    fprintf(fp, "%s%s \"%d%02d%02d %02d:%02d:%02d\"\n",
            sts->includeSubDomains ? ".": "", sts->host,
```

[↑ Back to docs](hsts_c_docs.md)

### `fputs`

```
  if(!result) {
    fputs("# Your HSTS cache. https://curl.se/docs/hsts.html\n"
          "# This file was generated by libcurl! Edit at your own risk...
```

[↑ Back to docs](hsts_c_docs.md)

### `free`

```

static void hsts_free(struct stsentry *e)
{
```

[↑ Back to docs](hsts_c_docs.md)

### `from`

```

  /* if no new name is given, use the one we stored from the load */
  if(!file && h->filename)
```

[↑ Back to docs](hsts_c_docs.md)

### `function`

```
 *
 * The 'subdomain' argument tells the function if subdomain matching should be
 * attempted.
```

[↑ Back to docs](hsts_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](hsts_c_docs.md)


## G

### `generated`

```
    fputs("# Your HSTS cache. https://curl.se/docs/hsts.html\n"
          "# This file was generated by libcurl! Edit at your own risk.\n",
          ...
```

[↑ Back to docs](hsts_c_docs.md)

### `getenv`

```
{
  char *timestr = getenv("CURL_TIME");
  (void)unused;
```

[↑ Back to docs](hsts_c_docs.md)

### `given`

```
/*
 * Return TRUE if the given hostname is currently an HSTS one.
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `gotinc`

```
  bool gotma = FALSE;
  bool gotinc = FALSE;
  bool subdomains = FALSE;
```

[↑ Back to docs](hsts_c_docs.md)

### `gotma`

```
  curl_off_t expires = 0;
  bool gotma = FALSE;
  bool gotinc = FALSE;
```

[↑ Back to docs](hsts_c_docs.md)

### `goto`

```
    /* marked as read-only, no file or zero length filename */
    goto skipsave;

```

[↑ Back to docs](hsts_c_docs.md)


## H

### `HSTS`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_HSTS)
#include <curl/curl.h>
```

[↑ Back to docs](hsts_c_docs.md)

### `handle`

```
  /* we need a private copy of the filename so that the hsts cache file
     name survives an easy handle reset */
  free(h->filename);
```

[↑ Back to docs](hsts_c_docs.md)

### `handling`

```
 * This function only returns error on major problems that prevent hsts
 * handling to work completely. It will ignore individual syntactical errors
 ...
```

[↑ Back to docs](hsts_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hsts_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `head`

```
/*
 * The Strict-Transport-Security header is defined in RFC 6797:
 * https://datatracker.ietf.org/doc/html/rfc6797
```

[↑ Back to docs](hsts_c_docs.md)

### `header`

```
/*
 * The Strict-Transport-Security header is defined in RFC 6797:
 * https://datatracker.ietf.org/doc/html/rfc6797
```

[↑ Back to docs](hsts_c_docs.md)

### `here`

```
  if(data->set.hsts_write) {
    /* if there is a write callback */
    struct curl_index i; /* count */
```

[↑ Back to docs](hsts_c_docs.md)

### `hlen`

```
{
  size_t hlen;
  DEBUGASSERT(h);
```

[↑ Back to docs](hsts_c_docs.md)

### `host`

```
{
  free((char *)e->host);
  free(e);
```

[↑ Back to docs](hsts_c_docs.md)

### `hostname`

```
static CURLcode hsts_create(struct hsts *h,
                            const char *hostname,
                            bool subdomains,
```

[↑ Back to docs](hsts_c_docs.md)

### `hsts`

```
#include "llist.h"
#include "hsts.h"
#include "curl_get_line.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `hsts_add`

```
/* only returns SERIOUS errors */
static CURLcode hsts_add(struct hsts *h, char *line)
{
```

[↑ Back to docs](hsts_c_docs.md)

### `hsts_create`

```

static CURLcode hsts_create(struct hsts *h,
                            const char *hostname,
```

[↑ Back to docs](hsts_c_docs.md)

### `hsts_debugtime`

```
time_t deltatime; /* allow for "adjustments" for unit test purposes */
static time_t hsts_debugtime(void *unused)
{
```

[↑ Back to docs](hsts_c_docs.md)

### `hsts_free`

```

static void hsts_free(struct stsentry *e)
{
```

[↑ Back to docs](hsts_c_docs.md)

### `hsts_load`

```
 */
static CURLcode hsts_load(struct hsts *h, const char *file)
{
```

[↑ Back to docs](hsts_c_docs.md)

### `hsts_out`

```
 */
static CURLcode hsts_out(struct stsentry *sts, FILE *fp)
{
```

[↑ Back to docs](hsts_c_docs.md)

### `hsts_pull`

```
 */
static CURLcode hsts_pull(struct Curl_easy *data, struct hsts *h)
{
```

[↑ Back to docs](hsts_c_docs.md)

### `hsts_push`

```
 */
static CURLcode hsts_push(struct Curl_easy *data,
                          struct curl_index *i,
```

[↑ Back to docs](hsts_c_docs.md)

### `hsts_read`

```
  /* if the HSTS read callback is set, use it */
  if(data->set.hsts_read) {
    CURLSTScode sc;
```

[↑ Back to docs](hsts_c_docs.md)

### `hsts_read_userp`

```
      e.name[0] = 0; /* just to make it clean */
      sc = data->set.hsts_read(data, &e, data->set.hsts_read_userp);
      if(sc == CURLSTS_OK) {
```

[↑ Back to docs](hsts_c_docs.md)

### `hsts_write`

```

  sc = data->set.hsts_write(data, &e, i,
                            data->set.hsts_write_userp);
```

[↑ Back to docs](hsts_c_docs.md)

### `hsts_write_userp`

```
  sc = data->set.hsts_write(data, &e, i,
                            data->set.hsts_write_userp);
  *stop = (sc != CURLSTS_OK);
```

[↑ Back to docs](hsts_c_docs.md)

### `hstslist`

```
{
  struct curl_slist *l = data->state.hstslist;
  if(l) {
```

[↑ Back to docs](hsts_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hsts_c_docs.md)


## I

### `ISBLANK`

```
  do {
    while(*p && ISBLANK(*p))
      p++;
```

[↑ Back to docs](hsts_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `identification`

```
  if(Curl_host_is_ipnum(hostname))
    /* "explicit IP address identification of all forms is excluded."
       / RFC 6797 */
```

[↑ Back to docs](hsts_c_docs.md)

### `ietf`

```
 * The Strict-Transport-Security header is defined in RFC 6797:
 * https://datatracker.ietf.org/doc/html/rfc6797
 */
```

[↑ Back to docs](hsts_c_docs.md)

### `if`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hsts_c_docs.md)

### `ignore`

```
 * This function only returns error on major problems that prevent hsts
 * handling to work completely. It will ignore individual syntactical errors
 ...
```

[↑ Back to docs](hsts_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `include`

```
 */
#include "curl_setup.h"

```

[↑ Back to docs](hsts_c_docs.md)

### `includesubdomains`

```
    }
    else if(strncasecompare("includesubdomains", p, 17)) {
      if(gotinc)
```

[↑ Back to docs](hsts_c_docs.md)

### `index`

```
static CURLcode hsts_push(struct Curl_easy *data,
                          struct curl_index *i,
                          struct stsentry *sts,
```

[↑ Back to docs](hsts_c_docs.md)

### `individual`

```
 * This function only returns error on major problems that prevent hsts
 * handling to work completely. It will ignore individual syntactical errors
 ...
```

[↑ Back to docs](hsts_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `invalid`

```
      else if(offt)
        /* invalid max-age */
        return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](hsts_c_docs.md)


## J

### `just`

```
   return */
time_t deltatime; /* allow for "adjustments" for unit test purposes */
static time_t hsts_debugtime(void *unused)
```

[↑ Back to docs](hsts_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `know`

```
    else {
      /* unknown directive, do a lame attempt to skip */
      while(*p && (*p != ';'))
```

[↑ Back to docs](hsts_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `Load`

```
/*
 * Load HSTS data from callback.
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `lame`

```
    else {
      /* unknown directive, do a lame attempt to skip */
      while(*p && (*p != ';'))
```

[↑ Back to docs](hsts_c_docs.md)

### `largest`

```
    else {
      /* the same hostname, use the largest expire time */
      if(expires > e->expires)
```

[↑ Back to docs](hsts_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `length`

```
  if((h->flags & CURLHSTS_READONLYFILE) || !file || !file[0])
    /* marked as read-only, no file or zero length filename */
    goto skipsave;
```

[↑ Back to docs](hsts_c_docs.md)

### `libcurl`

```
    fputs("# Your HSTS cache. https://curl.se/docs/hsts.html\n"
          "# This file was generated by libcurl! Edit at your own risk.\n",
          ...
```

[↑ Back to docs](hsts_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hsts_c_docs.md)

### `line`

```
#include "hsts.h"
#include "curl_get_line.h"
#include "strcase.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `lineptr`

```
    while(Curl_get_line(&buf, fp)) {
      char *lineptr = Curl_dyn_ptr(&buf);
      while(*lineptr && ISBLANK(*lineptr))
```

[↑ Back to docs](hsts_c_docs.md)

### `lines`

```
{
  /* Example lines:
     example.com "20191231 10:00:00"
```

[↑ Back to docs](hsts_c_docs.md)

### `list`

```
#include "urldata.h"
#include "llist.h"
#include "hsts.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `llist`

```
#include "urldata.h"
#include "llist.h"
#include "hsts.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `load`

```

  /* if no new name is given, use the one we stored from the load */
  if(!file && h->filename)
```

[↑ Back to docs](hsts_c_docs.md)

### `loads`

```
/*
 * Curl_hsts_loadfile() loads HSTS from file
 */
```

[↑ Back to docs](hsts_c_docs.md)


## M

### `MAX_HSTS_DATELEN`

```
#define MAX_HSTS_HOSTLENSTR "256"
#define MAX_HSTS_DATELEN 64
#define MAX_HSTS_DATELENSTR "64"
```

[↑ Back to docs](hsts_c_docs.md)

### `MAX_HSTS_DATELENSTR`

```
#define MAX_HSTS_DATELEN 64
#define MAX_HSTS_DATELENSTR "64"
#define UNLIMITED "unlimited"
```

[↑ Back to docs](hsts_c_docs.md)

### `MAX_HSTS_HOSTLEN`

```
#define MAX_HSTS_LINE 4095
#define MAX_HSTS_HOSTLEN 256
#define MAX_HSTS_HOSTLENSTR "256"
```

[↑ Back to docs](hsts_c_docs.md)

### `MAX_HSTS_HOSTLENSTR`

```
#define MAX_HSTS_HOSTLEN 256
#define MAX_HSTS_HOSTLENSTR "256"
#define MAX_HSTS_DATELEN 64
```

[↑ Back to docs](hsts_c_docs.md)

### `MAX_HSTS_LINE`

```

#define MAX_HSTS_LINE 4095
#define MAX_HSTS_HOSTLEN 256
```

[↑ Back to docs](hsts_c_docs.md)

### `major`

```
 *
 * This function only returns error on major problems that prevent hsts
 * handling to work completely. It will ignore individual syntactical error...
```

[↑ Back to docs](hsts_c_docs.md)

### `make`

```
      e.expire[0] = 0;
      e.name[0] = 0; /* just to make it clean */
      sc = data->set.hsts_read(data, &e, data->set.hsts_read_userp);
```

[↑ Back to docs](hsts_c_docs.md)

### `mandatory`

```
  if(!gotma)
    /* max-age is mandatory */
    return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](hsts_c_docs.md)

### `marked`

```
  if((h->flags & CURLHSTS_READONLYFILE) || !file || !file[0])
    /* marked as read-only, no file or zero length filename */
    goto skipsave;
```

[↑ Back to docs](hsts_c_docs.md)

### `match`

```
  if(!expires) {
    /* remove the entry if present verbatim (without subdomain match) */
    sts = Curl_hsts(h, hostname, FALSE);
```

[↑ Back to docs](hsts_c_docs.md)

### `matching`

```
 *
 * The 'subdomain' argument tells the function if subdomain matching should be
 * attempted.
```

[↑ Back to docs](hsts_c_docs.md)

### `max`

```
      p++;
    if(strncasecompare("max-age=", p, 8)) {
      bool quoted = FALSE;
```

[↑ Back to docs](hsts_c_docs.md)

### `maximum`

```
  if(CURL_OFF_T_MAX - now < expires)
    /* would overflow, use maximum value */
    expires = CURL_OFF_T_MAX;
```

[↑ Back to docs](hsts_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hsts_c_docs.md)

### `memcpy`

```
      return NULL;
    memcpy(buffer, hostname, hlen);
    if(hostname[hlen-1] == '.')
```

[↑ Back to docs](hsts_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](hsts_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hsts_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hsts_c_docs.md)

### `msnprintf`

```

    msnprintf(e.expire, sizeof(e.expire), "%d%02d%02d %02d:%02d:%02d",
              stamp.tm_year + 1900, stamp.tm_mon + 1, stamp.tm_mday,
```

[↑ Back to docs](hsts_c_docs.md)


## N

### `NULL`

```
    curl_off_t val;
    (void)curlx_strtoofft(timestr, NULL, 10, &val);

```

[↑ Back to docs](hsts_c_docs.md)

### `name`

```
#include "fopen.h"
#include "rename.h"
#include "share.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `namelen`

```
  e.name = (char *)sts->host;
  e.namelen = strlen(sts->host);
  e.includeSubDomains = sts->includeSubDomains;
```

[↑ Back to docs](hsts_c_docs.md)

### `need`

```

  /* we need a private copy of the filename so that the hsts cache file
     name survives an easy handle reset */
```

[↑ Back to docs](hsts_c_docs.md)

### `net`

```
     example.com "20191231 10:00:00"
     .example.net "20191231 10:00:00"
   */
```

[↑ Back to docs](hsts_c_docs.md)

### `new`

```

  /* if no new name is given, use the one we stored from the load */
  if(!file && h->filename)
```

[↑ Back to docs](hsts_c_docs.md)

### `newline`

```
       * Skip empty or commented lines, since we know the line will have a
       * trailing newline from Curl_get_line we can treat length 1 as empty...
```

[↑ Back to docs](hsts_c_docs.md)

### `next`

```
      struct stsentry *sts = e->ptr;
      n = e->next;
      hsts_free(sts);
```

[↑ Back to docs](hsts_c_docs.md)

### `node`

```
    sts->includeSubDomains = subdomains;
    Curl_llist_append(&h->list, sts, &sts->node);
  }
```

[↑ Back to docs](hsts_c_docs.md)

### `not`

```
    }
    /* only add it if not already present */
    e = Curl_hsts(h, p, subdomain);
```

[↑ Back to docs](hsts_c_docs.md)

### `now`

```
  struct stsentry *sts;
  time_t now = time(NULL);

```

[↑ Back to docs](hsts_c_docs.md)

### `ntail`

```
      if(subdomain && sts->includeSubDomains) {
        size_t ntail = strlen(sts->host);
        if(ntail < hlen) {
```

[↑ Back to docs](hsts_c_docs.md)


## O

### `of`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hsts_c_docs.md)

### `off`

```
#include "sendf.h"
#include "strtoofft.h"
#include "parsedate.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `offs`

```
        if(ntail < hlen) {
          size_t offs = hlen - ntail;
          if((hostname[offs-1] == '.') &&
```

[↑ Back to docs](hsts_c_docs.md)

### `offt`

```
#include "sendf.h"
#include "strtoofft.h"
#include "parsedate.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `one`

```
/*
 * Return TRUE if the given hostname is currently an HSTS one.
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `only`

```
  if((h->flags & CURLHSTS_READONLYFILE) || !file || !file[0])
    /* marked as read-only, no file or zero length filename */
    goto skipsave;
```

[↑ Back to docs](hsts_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hsts_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `org`

```
 * The Strict-Transport-Security header is defined in RFC 6797:
 * https://datatracker.ietf.org/doc/html/rfc6797
 */
```

[↑ Back to docs](hsts_c_docs.md)

### `oriented`

```
/*
 * Load the HSTS cache from the given file. The text based line-oriented file
 * format is documented here: https://curl.se/docs/hsts.html
```

[↑ Back to docs](hsts_c_docs.md)

### `out`

```
  if(!expires) {
    /* remove the entry if present verbatim (without subdomain match) */
    sts = Curl_hsts(h, hostname, FALSE);
```

[↑ Back to docs](hsts_c_docs.md)

### `output`

```
/*
 * Write this single hsts entry to a single output line
 */
```

[↑ Back to docs](hsts_c_docs.md)

### `overflow`

```
  if(CURL_OFF_T_MAX - now < expires)
    /* would overflow, use maximum value */
    expires = CURL_OFF_T_MAX;
```

[↑ Back to docs](hsts_c_docs.md)

### `own`

```
    else {
      /* unknown directive, do a lame attempt to skip */
      while(*p && (*p != ';'))
```

[↑ Back to docs](hsts_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](hsts_c_docs.md)

### `parsedate`

```
#include "strtoofft.h"
#include "parsedate.h"
#include "fopen.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hsts_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hsts_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hsts_c_docs.md)

### `play`

```
#if defined(DEBUGBUILD) || defined(UNITTESTS)
/* to play well with debug builds, we can *set* a fixed time this will
   return */
```

[↑ Back to docs](hsts_c_docs.md)

### `present`

```
  if(!expires) {
    /* remove the entry if present verbatim (without subdomain match) */
    sts = Curl_hsts(h, hostname, FALSE);
```

[↑ Back to docs](hsts_c_docs.md)

### `prevent`

```
 *
 * This function only returns error on major problems that prevent hsts
 * handling to work completely. It will ignore individual syntactical error...
```

[↑ Back to docs](hsts_c_docs.md)

### `private`

```

  /* we need a private copy of the filename so that the hsts cache file
     name survives an easy handle reset */
```

[↑ Back to docs](hsts_c_docs.md)

### `problems`

```
 *
 * This function only returns error on major problems that prevent hsts
 * handling to work completely. It will ignore individual syntactical error...
```

[↑ Back to docs](hsts_c_docs.md)

### `ptr`

```
    for(e = h->list.head; e; e = n) {
      struct stsentry *sts = e->ptr;
      n = e->next;
```

[↑ Back to docs](hsts_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hsts_c_docs.md)

### `purposes`

```
   return */
time_t deltatime; /* allow for "adjustments" for unit test purposes */
static time_t hsts_debugtime(void *unused)
```

[↑ Back to docs](hsts_c_docs.md)


## Q

### `quoted`

```
    if(strncasecompare("max-age=", p, 8)) {
      bool quoted = FALSE;
      CURLofft offt;
```

[↑ Back to docs](hsts_c_docs.md)


## R

### `RFC`

```
/*
 * The Strict-Transport-Security header is defined in RFC 6797:
 * https://datatracker.ietf.org/doc/html/rfc6797
```

[↑ Back to docs](hsts_c_docs.md)

### `Return`

```
/*
 * Return TRUE if the given hostname is currently an HSTS one.
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `read`

```

  /* check if it already exists */
  sts = Curl_hsts(h, hostname, FALSE);
```

[↑ Back to docs](hsts_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hsts_c_docs.md)

### `remove`

```
  if(!expires) {
    /* remove the entry if present verbatim (without subdomain match) */
    sts = Curl_hsts(h, hostname, FALSE);
```

[↑ Back to docs](hsts_c_docs.md)

### `rename`

```
#include "fopen.h"
#include "rename.h"
#include "share.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `reset`

```
  /* we need a private copy of the filename so that the hsts cache file
     name survives an easy handle reset */
  free(h->filename);
```

[↑ Back to docs](hsts_c_docs.md)

### `result`

```
  struct tm stamp;
  CURLcode result;

```

[↑ Back to docs](hsts_c_docs.md)

### `return`

```
/* to play well with debug builds, we can *set* a fixed time this will
   return */
time_t deltatime; /* allow for "adjustments" for unit test purpose...
```

[↑ Back to docs](hsts_c_docs.md)

### `returns`

```

/* only returns SERIOUS errors */
static CURLcode hsts_add(struct hsts *h, char *line)
```

[↑ Back to docs](hsts_c_docs.md)

### `rfc6797`

```
 * The Strict-Transport-Security header is defined in RFC 6797:
 * https://datatracker.ietf.org/doc/html/rfc6797
 */
```

[↑ Back to docs](hsts_c_docs.md)

### `risk`

```
    fputs("# Your HSTS cache. https://curl.se/docs/hsts.html\n"
          "# This file was generated by libcurl! Edit at your own risk.\n",
          ...
```

[↑ Back to docs](hsts_c_docs.md)


## S

### `SERIOUS`

```

/* only returns SERIOUS errors */
static CURLcode hsts_add(struct hsts *h, char *line)
```

[↑ Back to docs](hsts_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `Security`

```
/*
 * The Strict-Transport-Security header is defined in RFC 6797:
 * https://datatracker.ietf.org/doc/html/rfc6797
```

[↑ Back to docs](hsts_c_docs.md)

### `Send`

```
/*
 * Send this HSTS entry to the write callback.
 */
```

[↑ Back to docs](hsts_c_docs.md)

### `Skip`

```
      /*
       * Skip empty or commented lines, since we know the line will have a
       * trailing newline from Curl_get_line we can treat length 1...
```

[↑ Back to docs](hsts_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hsts_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `Strict`

```
/*
 * The Strict-Transport-Security header is defined in RFC 6797:
 * https://datatracker.ietf.org/doc/html/rfc6797
```

[↑ Back to docs](hsts_c_docs.md)

### `same`

```
    else {
      /* the same hostname, use the largest expire time */
      if(expires > e->expires)
```

[↑ Back to docs](hsts_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hsts_c_docs.md)

### `sendf`

```
#include "strcase.h"
#include "sendf.h"
#include "strtoofft.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `set`

```
 */
#include "curl_setup.h"

```

[↑ Back to docs](hsts_c_docs.md)

### `share`

```
#include "rename.h"
#include "share.h"
#include "strdup.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hsts_c_docs.md)

### `since`

```
      /*
       * Skip empty or commented lines, since we know the line will have a
       * trailing newline from Curl_get_line we can treat length 1...
```

[↑ Back to docs](hsts_c_docs.md)

### `single`

```
/*
 * Write this single hsts entry to a single output line
 */
```

[↑ Back to docs](hsts_c_docs.md)

### `size`

```
{
  struct hsts *h = calloc(1, sizeof(struct hsts));
  if(h) {
```

[↑ Back to docs](hsts_c_docs.md)

### `size_t`

```
{
  size_t hlen;
  DEBUGASSERT(h);
```

[↑ Back to docs](hsts_c_docs.md)

### `sizeof`

```
{
  struct hsts *h = calloc(1, sizeof(struct hsts));
  if(h) {
```

[↑ Back to docs](hsts_c_docs.md)

### `skip`

```
    else {
      /* unknown directive, do a lame attempt to skip */
      while(*p && (*p != ';'))
```

[↑ Back to docs](hsts_c_docs.md)

### `skipsave`

```
    /* marked as read-only, no file or zero length filename */
    goto skipsave;

```

[↑ Back to docs](hsts_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hsts_c_docs.md)

### `sscanf`

```

  rc = sscanf(line,
              "%" MAX_HSTS_HOSTLENSTR "s \"%" MAX_HSTS_DATELENSTR "[^\"]\"",
```

[↑ Back to docs](hsts_c_docs.md)

### `stamp`

```
  CURLSTScode sc;
  struct tm stamp;
  CURLcode result;
```

[↑ Back to docs](hsts_c_docs.md)

### `state`

```
{
  struct curl_slist *l = data->state.hstslist;
  if(l) {
```

[↑ Back to docs](hsts_c_docs.md)

### `static`

```
time_t deltatime; /* allow for "adjustments" for unit test purposes */
static time_t hsts_debugtime(void *unused)
{
```

[↑ Back to docs](hsts_c_docs.md)

### `stop`

```
                          struct stsentry *sts,
                          bool *stop)
{
```

[↑ Back to docs](hsts_c_docs.md)

### `stored`

```

  /* if no new name is given, use the one we stored from the load */
  if(!file && h->filename)
```

[↑ Back to docs](hsts_c_docs.md)

### `strcase`

```
#include "curl_get_line.h"
#include "strcase.h"
#include "sendf.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `strcasecompare`

```
      }
      if(strcasecompare(hostname, sts->host))
        return sts;
```

[↑ Back to docs](hsts_c_docs.md)

### `strcmp`

```
  if(2 == rc) {
    time_t expires = strcmp(date, UNLIMITED) ? Curl_getdate_capped(date) :
      TIME_T_MAX;
```

[↑ Back to docs](hsts_c_docs.md)

### `strcpy`

```
  else
    strcpy(e.expire, UNLIMITED);

```

[↑ Back to docs](hsts_c_docs.md)

### `strdup`

```
#include "share.h"
#include "strdup.h"

```

[↑ Back to docs](hsts_c_docs.md)

### `strip`

```
  if(hlen && (hostname[hlen - 1] == '.'))
    /* strip off any trailing dot */
    --hlen;
```

[↑ Back to docs](hsts_c_docs.md)

### `strlen`

```

  hlen = strlen(hostname);
  if(hlen && (hostname[hlen - 1] == '.'))
```

[↑ Back to docs](hsts_c_docs.md)

### `strncasecompare`

```
      p++;
    if(strncasecompare("max-age=", p, 8)) {
      bool quoted = FALSE;
```

[↑ Back to docs](hsts_c_docs.md)

### `strtoofft`

```
#include "sendf.h"
#include "strtoofft.h"
#include "parsedate.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `struct`

```

struct hsts *Curl_hsts_init(void)
{
```

[↑ Back to docs](hsts_c_docs.md)

### `sts`

```
#include "llist.h"
#include "hsts.h"
#include "curl_get_line.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `stsentry`

```

static void hsts_free(struct stsentry *e)
{
```

[↑ Back to docs](hsts_c_docs.md)

### `subdomain`

```
                            const char *hostname,
                            bool subdomains,
                            curl_off_t expires)
```

[↑ Back to docs](hsts_c_docs.md)

### `subdomains`

```
                            const char *hostname,
                            bool subdomains,
                            curl_off_t expires)
```

[↑ Back to docs](hsts_c_docs.md)

### `survives`

```
  /* we need a private copy of the filename so that the hsts cache file
     name survives an easy handle reset */
  free(h->filename);
```

[↑ Back to docs](hsts_c_docs.md)

### `syntactical`

```
 * This function only returns error on major problems that prevent hsts
 * handling to work completely. It will ignore individual syntactical errors
 ...
```

[↑ Back to docs](hsts_c_docs.md)


## T

### `TIME_T_MAX`

```

  if(sts->expires != TIME_T_MAX) {
    result = Curl_gmtime((time_t)sts->expires, &stamp);
```

[↑ Back to docs](hsts_c_docs.md)

### `TRUE`

```
        p++;
        quoted = TRUE;
      }
```

[↑ Back to docs](hsts_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hsts_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hsts_c_docs.md)

### `Transport`

```
/*
 * The Strict-Transport-Security header is defined in RFC 6797:
 * https://datatracker.ietf.org/doc/html/rfc6797
```

[↑ Back to docs](hsts_c_docs.md)

### `tells`

```
 *
 * The 'subdomain' argument tells the function if subdomain matching should be
 * attempted.
```

[↑ Back to docs](hsts_c_docs.md)

### `tempstore`

```
  FILE *out;
  char *tempstore = NULL;

```

[↑ Back to docs](hsts_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hsts_c_docs.md)

### `test`

```
   return */
time_t deltatime; /* allow for "adjustments" for unit test purposes */
static time_t hsts_debugtime(void *unused)
```

[↑ Back to docs](hsts_c_docs.md)

### `text`

```
/*
 * Load the HSTS cache from the given file. The text based line-oriented file
 * format is documented here: https://curl.se/docs/hsts.html
```

[↑ Back to docs](hsts_c_docs.md)

### `that`

```
 *
 * This function only returns error on major problems that prevent hsts
 * handling to work completely. It will ignore individual syntactical error...
```

[↑ Back to docs](hsts_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hsts_c_docs.md)

### `there`

```
  if(data->set.hsts_write) {
    /* if there is a write callback */
    struct curl_index i; /* count */
```

[↑ Back to docs](hsts_c_docs.md)

### `these`

```
  if(sts) {
    /* just update these fields */
    sts->expires = expires;
```

[↑ Back to docs](hsts_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hsts_c_docs.md)

### `time`

```
#if defined(DEBUGBUILD) || defined(UNITTESTS)
/* to play well with debug builds, we can *set* a fixed time this will
   return */
```

[↑ Back to docs](hsts_c_docs.md)

### `time_t`

```
   return */
time_t deltatime; /* allow for "adjustments" for unit test purposes */
static time_t hsts_debugtime(void *unused)
```

[↑ Back to docs](hsts_c_docs.md)

### `timestr`

```
{
  char *timestr = getenv("CURL_TIME");
  (void)unused;
```

[↑ Back to docs](hsts_c_docs.md)

### `tm`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `tm_hour`

```
              stamp.tm_year + 1900, stamp.tm_mon + 1, stamp.tm_mday,
              stamp.tm_hour, stamp.tm_min, stamp.tm_sec);
  }
```

[↑ Back to docs](hsts_c_docs.md)

### `tm_mday`

```
    msnprintf(e.expire, sizeof(e.expire), "%d%02d%02d %02d:%02d:%02d",
              stamp.tm_year + 1900, stamp.tm_mon + 1, stamp.tm_mday,
          ...
```

[↑ Back to docs](hsts_c_docs.md)

### `tm_min`

```
              stamp.tm_year + 1900, stamp.tm_mon + 1, stamp.tm_mday,
              stamp.tm_hour, stamp.tm_min, stamp.tm_sec);
  }
```

[↑ Back to docs](hsts_c_docs.md)

### `tm_mon`

```
    msnprintf(e.expire, sizeof(e.expire), "%d%02d%02d %02d:%02d:%02d",
              stamp.tm_year + 1900, stamp.tm_mon + 1, stamp.tm_mday,
          ...
```

[↑ Back to docs](hsts_c_docs.md)

### `tm_sec`

```
              stamp.tm_year + 1900, stamp.tm_mon + 1, stamp.tm_mday,
              stamp.tm_hour, stamp.tm_min, stamp.tm_sec);
  }
```

[↑ Back to docs](hsts_c_docs.md)

### `tm_year`

```
    msnprintf(e.expire, sizeof(e.expire), "%d%02d%02d %02d:%02d:%02d",
              stamp.tm_year + 1900, stamp.tm_mon + 1, stamp.tm_mday,
          ...
```

[↑ Back to docs](hsts_c_docs.md)

### `total`

```
    struct curl_index i; /* count */
    i.total = h->list.size;
    i.index = 0;
```

[↑ Back to docs](hsts_c_docs.md)

### `trailing`

```
  if(hlen && (hostname[hlen - 1] == '.'))
    /* strip off any trailing dot */
    --hlen;
```

[↑ Back to docs](hsts_c_docs.md)

### `treat`

```
       * Skip empty or commented lines, since we know the line will have a
       * trailing newline from Curl_get_line we can treat length 1 as empty...
```

[↑ Back to docs](hsts_c_docs.md)


## U

### `UNITTESTS`

```

#if defined(DEBUGBUILD) || defined(UNITTESTS)
/* to play well with debug builds, we can *set* a fixed time this will
```

[↑ Back to docs](hsts_c_docs.md)

### `UNLIMITED`

```
#define MAX_HSTS_DATELENSTR "64"
#define UNLIMITED "unlimited"

```

[↑ Back to docs](hsts_c_docs.md)

### `undef`

```
}
#undef time
#define time(x) hsts_debugtime(x)
```

[↑ Back to docs](hsts_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](hsts_c_docs.md)

### `unit`

```
   return */
time_t deltatime; /* allow for "adjustments" for unit test purposes */
static time_t hsts_debugtime(void *unused)
```

[↑ Back to docs](hsts_c_docs.md)

### `unknown`

```
    else {
      /* unknown directive, do a lame attempt to skip */
      while(*p && (*p != ';'))
```

[↑ Back to docs](hsts_c_docs.md)

### `unlimited`

```
#define MAX_HSTS_DATELENSTR "64"
#define UNLIMITED "unlimited"

```

[↑ Back to docs](hsts_c_docs.md)

### `unlink`

```
    if(result && tempstore)
      unlink(tempstore);
  }
```

[↑ Back to docs](hsts_c_docs.md)

### `unused`

```
time_t deltatime; /* allow for "adjustments" for unit test purposes */
static time_t hsts_debugtime(void *unused)
{
```

[↑ Back to docs](hsts_c_docs.md)

### `update`

```
  if(sts) {
    /* just update these fields */
    sts->expires = expires;
```

[↑ Back to docs](hsts_c_docs.md)

### `urldata`

```
#include <curl/curl.h>
#include "urldata.h"
#include "llist.h"
```

[↑ Back to docs](hsts_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hsts_c_docs.md)


## V

### `val`

```
  if(timestr) {
    curl_off_t val;
    (void)curlx_strtoofft(timestr, NULL, 10, &val);
```

[↑ Back to docs](hsts_c_docs.md)

### `value`

```
  if(CURL_OFF_T_MAX - now < expires)
    /* would overflow, use maximum value */
    expires = CURL_OFF_T_MAX;
```

[↑ Back to docs](hsts_c_docs.md)

### `verbatim`

```
  if(!expires) {
    /* remove the entry if present verbatim (without subdomain match) */
    sts = Curl_hsts(h, hostname, FALSE);
```

[↑ Back to docs](hsts_c_docs.md)

### `void`

```
time_t deltatime; /* allow for "adjustments" for unit test purposes */
static time_t hsts_debugtime(void *unused)
{
```

[↑ Back to docs](hsts_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hsts_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hsts_c_docs.md)

### `Write`

```
/*
 * Write this single hsts entry to a single output line
 */
```

[↑ Back to docs](hsts_c_docs.md)

### `was`

```
    fputs("# Your HSTS cache. https://curl.se/docs/hsts.html\n"
          "# This file was generated by libcurl! Edit at your own risk.\n",
          ...
```

[↑ Back to docs](hsts_c_docs.md)

### `well`

```
#if defined(DEBUGBUILD) || defined(UNITTESTS)
/* to play well with debug builds, we can *set* a fixed time this will
   return */
```

[↑ Back to docs](hsts_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hsts_c_docs.md)

### `while`

```
  do {
    while(*p && ISBLANK(*p))
      p++;
```

[↑ Back to docs](hsts_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hsts_c_docs.md)

### `will`

```
#if defined(DEBUGBUILD) || defined(UNITTESTS)
/* to play well with debug builds, we can *set* a fixed time this will
   return */
```

[↑ Back to docs](hsts_c_docs.md)

### `with`

```
#if defined(DEBUGBUILD) || defined(UNITTESTS)
/* to play well with debug builds, we can *set* a fixed time this will
   return */
```

[↑ Back to docs](hsts_c_docs.md)

### `without`

```
  if(!expires) {
    /* remove the entry if present verbatim (without subdomain match) */
    sts = Curl_hsts(h, hostname, FALSE);
```

[↑ Back to docs](hsts_c_docs.md)

### `work`

```
 * This function only returns error on major problems that prevent hsts
 * handling to work completely. It will ignore individual syntactical errors
 ...
```

[↑ Back to docs](hsts_c_docs.md)

### `would`

```
  if(CURL_OFF_T_MAX - now < expires)
    /* would overflow, use maximum value */
    expires = CURL_OFF_T_MAX;
```

[↑ Back to docs](hsts_c_docs.md)

### `write`

```
/*
 * Send this HSTS entry to the write callback.
 */
```

[↑ Back to docs](hsts_c_docs.md)

### `writes`

```
/*
 * Curl_https_save() writes the HSTS cache to file and callback.
 */
```

[↑ Back to docs](hsts_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hsts_c_docs.md)

### `Your`

```
  if(!result) {
    fputs("# Your HSTS cache. https://curl.se/docs/hsts.html\n"
          "# This file was generated by libcurl! Edit at your own risk...
```

[↑ Back to docs](hsts_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hsts_c_docs.md)

### `your`

```
    fputs("# Your HSTS cache. https://curl.se/docs/hsts.html\n"
          "# This file was generated by libcurl! Edit at your own risk.\n",
          ...
```

[↑ Back to docs](hsts_c_docs.md)


## Z

### `zero`

```
  if((h->flags & CURLHSTS_READONLYFILE) || !file || !file[0])
    /* marked as read-only, no file or zero length filename */
    goto skipsave;
```

[↑ Back to docs](hsts_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
