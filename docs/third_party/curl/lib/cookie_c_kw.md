# Keywords Index: cookie.c

**Source:** `third_party/curl/lib/cookie.c`
**Total Keywords:** 500

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cookie_c_docs.md)

### `Add`

```
 *
 * Add a single cookie line to the cookie keeping object. Be aware that
 * sometimes we get an IP-only hostname, and that might also be a numerical
```

[↑ Back to docs](cookie_c_docs.md)

### `Added`

```
          "expire %" CURL_FORMAT_CURL_OFF_T,
          replace_old?"Replaced":"Added", co->name, co->value,
          co->domain, co->path, co->expire...
```

[↑ Back to docs](cookie_c_docs.md)

### `After`

```
           * cookie, in seconds. The delta-seconds value is a decimal non-
           * negative integer. After delta-seconds seconds elapse, the
    ...
```

[↑ Back to docs](cookie_c_docs.md)

### `Age`

```
           *
           * Optional. The Max-Age attribute defines the lifetime of the
           * cookie, in seconds. The delta-seconds value is a de...
```

[↑ Back to docs](cookie_c_docs.md)

### `Attribute`

```
   * A lead char of cookie_domain is not '.'.
   * RFC6265 4.1.2.3. The Domain Attribute says:
   * For example, if the value of the Domain attribute ...
```

[↑ Back to docs](cookie_c_docs.md)

### `Avoid`

```

/* Avoid C1001, an "internal error" with MSVC14 */
#if defined(_MSC_VER) && (_MSC_VER == 1900)
```

[↑ Back to docs](cookie_c_docs.md)

### `a1c8`

```
    Set-cookie:
    Session_Key@6791a9e0-901a-11d0-a1c8-9b012c88aa77=none;expires=Monday,
    13-Jun-1988 03:04:55 GMT; domain=.fidelity.com; path=/; ...
```

[↑ Back to docs](cookie_c_docs.md)

### `about`

```
        /*
         * Else, this is the second (or more) name we do not know about!
         */
```

[↑ Back to docs](cookie_c_docs.md)

### `accept`

```
/*
  RFC 6265 section 4.1.1 says a server should accept this range:

```

[↑ Back to docs](cookie_c_docs.md)

### `acceptable`

```
  if(data && (domain && co->domain && !Curl_host_is_ipnum(co->domain))) {
    bool acceptable = FALSE;
    char lcase[256];
```

[↑ Back to docs](cookie_c_docs.md)

### `access`

```
     * IE introduced HTTP-only cookies to prevent XSS attacks. Cookies marked
     * with httpOnly after the domain name are not accessible from javas...
```

[↑ Back to docs](cookie_c_docs.md)

### `accessible`

```
     * IE introduced HTTP-only cookies to prevent XSS attacks. Cookies marked
     * with httpOnly after the domain name are not accessible from javas...
```

[↑ Back to docs](cookie_c_docs.md)

### `according`

```
 *
 * Helper function to sort cookies according to creation time.
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `achieved`

```
        the client should send to the server if used now. The secure
        boolean informs the cookie if a secure connection is achieved or
        ...
```

[↑ Back to docs](cookie_c_docs.md)

### `actual`

```
        if(!co->name) {
          /* The very first name/value pair is the actual cookie name */
          if(!sep) {
```

[↑ Back to docs](cookie_c_docs.md)

### `add`

```

struct Cookie *Curl_cookie_add(struct Curl_easy *data,
                 struct CookieInfo *c, bool httpheader, bool noexpire,
```

[↑ Back to docs](cookie_c_docs.md)

### `added`

```
  /*
   * Now that we have added a new cookie to the jar, update the expiration
   * tracker in case it is the next one to expire.
```

[↑ Back to docs](cookie_c_docs.md)

### `address`

```
 * sometimes we get an IP-only hostname, and that might also be a numerical
 * IPv6 address.
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `after`

```

        /* trim trailing spaces and tabs after name */
        while(nlen && ISBLANK(namep[nlen - 1]))
```

[↑ Back to docs](cookie_c_docs.md)

### `again`

```
          }
          free(co->spath); /* if this is set again */
          co->spath = sanitize_cookie_path(co->path);
```

[↑ Back to docs](cookie_c_docs.md)

### `age`

```
   * For example, if the value of the Domain attribute is
   * "example.com", the user agent will include the cookie in the Cookie
   * header when ma...
```

[↑ Back to docs](cookie_c_docs.md)

### `agent`

```
   * For example, if the value of the Domain attribute is
   * "example.com", the user agent will include the cookie in the Cookie
   * header when ma...
```

[↑ Back to docs](cookie_c_docs.md)

### `algorithm`

```
   *  without redirect.
   *  Ignore this algorithm because /hoge is uri path for this case
   *  (uri path is not /).
```

[↑ Back to docs](cookie_c_docs.md)

### `alive`

```
  if(!c)
    /* no cookie engine alive */
    return CURLE_OK;
```

[↑ Back to docs](cookie_c_docs.md)

### `all`

```
        Inits a cookie struct to store data in a local file. This is always
        called before any cookies are set.

```

[↑ Back to docs](cookie_c_docs.md)

### `alloc`

```
 *
 * A thin wrapper around strdup which ensures that any memory allocated at
 * *str will be freed before the string allocated by strdup is stored th...
```

[↑ Back to docs](cookie_c_docs.md)

### `allocated`

```
 *
 * A thin wrapper around strdup which ensures that any memory allocated at
 * *str will be freed before the string allocated by strdup is stored th...
```

[↑ Back to docs](cookie_c_docs.md)

### `allow`

```
          /*
           * this was a "<name>=" with no content, and we must allow
           * 'secure' and 'httponly' specified this weirdly
```

[↑ Back to docs](cookie_c_docs.md)

### `allowed`

```
          /*
           * secure cookies are only allowed to be set when the connection is
           * using a secure protocol, or when the cookie is...
```

[↑ Back to docs](cookie_c_docs.md)

### `allows`

```
      case 2:
        /* The file format allows the path field to remain not filled in */
        if(strcmp("TRUE", ptr) && strcmp("FALSE", ptr)) {
```

[↑ Back to docs](cookie_c_docs.md)

### `alone`

```

      /* we have a <name>=<value> pair or a stand-alone word here */
      nlen = strcspn(ptr, ";\t\r\n=");
```

[↑ Back to docs](cookie_c_docs.md)

### `already`

```

  /* #-fragments are already cut off! */
  if(0 == strlen(uri_path) || uri_path[0] != '/') {
```

[↑ Back to docs](cookie_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `always`

```

        Inits a cookie struct to store data in a local file. This is always
        called before any cookies are set.
```

[↑ Back to docs](cookie_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cookie_c_docs.md)

### `any`

```
        Inits a cookie struct to store data in a local file. This is always
        called before any cookies are set.

```

[↑ Back to docs](cookie_c_docs.md)

### `anything`

```
        /*
         * Check if we have a reserved prefix set before anything else, as we
         * otherwise have to test for the prefix in both the ...
```

[↑ Back to docs](cookie_c_docs.md)

### `anyway`

```
     * but since curl does not operate at javascript level, we include them
     * anyway. In Firefox's cookie files, these lines are preceded with
  ...
```

[↑ Back to docs](cookie_c_docs.md)

### `appearing`

```
    /*
     * Now we need to make sure that if there is a name appearing more than
     * once, the longest specified path version comes first. To mak...
```

[↑ Back to docs](cookie_c_docs.md)

### `aprintf`

```
{
  return aprintf(
    "%s"     /* httponly preamble */
```

[↑ Back to docs](cookie_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cookie_c_docs.md)

### `around`

```
 *
 * A thin wrapper around strdup which ensures that any memory allocated at
 * *str will be freed before the string allocated by strdup is stored th...
```

[↑ Back to docs](cookie_c_docs.md)

### `array`

```
     */
    struct Cookie **array;
    size_t i;
```

[↑ Back to docs](cookie_c_docs.md)

### `as`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cookie_c_docs.md)

### `assignments`

```
 * *str will be freed before the string allocated by strdup is stored there.
 * The intended usecase is repeated assignments to the same variable duri...
```

[↑ Back to docs](cookie_c_docs.md)

### `attacks`

```
    /*
     * IE introduced HTTP-only cookies to prevent XSS attacks. Cookies marked
     * with httpOnly after the domain name are not accessible fro...
```

[↑ Back to docs](cookie_c_docs.md)

### `attempted`

```
            /*
             * We did not get a tailmatch and then the attempted set domain is
             * not a domain to which the current host be...
```

[↑ Back to docs](cookie_c_docs.md)

### `attribute`

```
   * RFC6265 4.1.2.3. The Domain Attribute says:
   * For example, if the value of the Domain attribute is
   * "example.com", the user agent will inc...
```

[↑ Back to docs](cookie_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `avoid`

```
  if(l1 != l2)
    return (l2 > l1) ? 1 : -1 ; /* avoid size_t <=> int conversions */

```

[↑ Back to docs](cookie_c_docs.md)

### `aware`

```
 *
 * Add a single cookie line to the cookie keeping object. Be aware that
 * sometimes we get an IP-only hostname, and that might also be a numerical
```

[↑ Back to docs](cookie_c_docs.md)


## B

### `Bad`

```
          if(!sep) {
            /* Bad name/value pair. */
            badcookie = TRUE;
```

[↑ Back to docs](cookie_c_docs.md)

### `Both`

```
        /*
         * Both cookies matched fine, except that the already present cookie
         * is "live", which means it was set from a header, wh...
```

[↑ Back to docs](cookie_c_docs.md)

### `But`

```

  But Firefox and Chrome as of June 2022 accept space, comma and double-quotes
  fine. The prime reason for filtering out control bytes is that some ...
```

[↑ Back to docs](cookie_c_docs.md)

### `back`

```
   * recorded first expiration is the max offset, then perform the safe
   * fallback of checking all cookies.
   */
```

[↑ Back to docs](cookie_c_docs.md)

### `bad`

```
        /*
         * Failure may be due to OOM or a bad cookie; both are ignored
         * but only the first should be
```

[↑ Back to docs](cookie_c_docs.md)

### `bad_domain`

```
/* Make sure domain contains a dot or is localhost. */
static bool bad_domain(const char *domain, size_t len)
{
```

[↑ Back to docs](cookie_c_docs.md)

### `badcookie`

```
  bool replace_old = FALSE;
  bool badcookie = FALSE; /* cookies are good by default. mmmmm yummy */
  size_t myhash;
```

[↑ Back to docs](cookie_c_docs.md)

### `badoctets`

```
  /* Reject all bytes \x01 - \x1f (*except* \x09, TAB) + \x7f */
  static const char badoctets[] = {
    "\x01\x02\x03\x04\x05\x06\x07\x08\x0a"
```

[↑ Back to docs](cookie_c_docs.md)

### `bail`

```
  if(!co)
    return NULL; /* bail out if we are this low on memory */

```

[↑ Back to docs](cookie_c_docs.md)

### `base`

```
     * once, the longest specified path version comes first. To make this
     * the swiftest way, we just sort them all based on path length.
     */
```

[↑ Back to docs](cookie_c_docs.md)

### `based`

```
     * once, the longest specified path version comes first. To make this
     * the swiftest way, we just sort them all based on path length.
     */
```

[↑ Back to docs](cookie_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cookie_c_docs.md)

### `because`

```
   *  without redirect.
   *  Ignore this algorithm because /hoge is uri path for this case
   *  (uri path is not /).
```

[↑ Back to docs](cookie_c_docs.md)

### `before`

```
        Inits a cookie struct to store data in a local file. This is always
        called before any cookies are set.

```

[↑ Back to docs](cookie_c_docs.md)

### `beg`

```
  struct curl_slist *list = NULL;
  struct curl_slist *beg;
  struct Cookie *c;
```

[↑ Back to docs](cookie_c_docs.md)

### `being`

```
           * secure cookies are only allowed to be set when the connection is
           * using a secure protocol, or when the cookie is being set by...
```

[↑ Back to docs](cookie_c_docs.md)

### `belongs`

```
             * We did not get a tailmatch and then the attempted set domain is
             * not a domain to which the current host belongs. Mark as ...
```

[↑ Back to docs](cookie_c_docs.md)

### `below`

```
        /*
         * Use strstore() below to properly deal with received cookie
         * headers that have the same string property set more than o...
```

[↑ Back to docs](cookie_c_docs.md)

### `blank`

```
    if(6 == fields) {
      /* we got a cookie with blank contents, fix it */
      co->value = strdup("");
```

[↑ Back to docs](cookie_c_docs.md)

### `block`

```
   * no need to inspect the error, any error case should have jumped into the
   * error block below.
   */
```

[↑ Back to docs](cookie_c_docs.md)

### `bool`

```
struct CookieInfo *Curl_cookie_init(struct Curl_easy *data,
                    const char *file, struct CookieInfo *inc, bool newsession);

```

[↑ Back to docs](cookie_c_docs.md)

### `boolean`

```
        the client should send to the server if used now. The secure
        boolean informs the cookie if a secure connection is achieved or
        ...
```

[↑ Back to docs](cookie_c_docs.md)

### `both`

```
        /*
         * Failure may be due to OOM or a bad cookie; both are ignored
         * but only the first should be
```

[↑ Back to docs](cookie_c_docs.md)

### `break`

```
            badcookie = TRUE;
            break;
          }
```

[↑ Back to docs](cookie_c_docs.md)

### `buf`

```
    char *firstptr;
    char *tok_buf = NULL;
    int fields;
```

[↑ Back to docs](cookie_c_docs.md)

### `buffer`

```
      }
      Curl_dyn_free(&buf); /* free the line buffer */

```

[↑ Back to docs](cookie_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cookie_c_docs.md)

### `byte`

```
      if((len - i) > 1)
        /* the dot is not the last byte */
        return FALSE;
```

[↑ Back to docs](cookie_c_docs.md)

### `bytes`

```
  But Firefox and Chrome as of June 2022 accept space, comma and double-quotes
  fine. The prime reason for filtering out control bytes is that some H...
```

[↑ Back to docs](cookie_c_docs.md)


## C

### `C1001`

```

/* Avoid C1001, an "internal error" with MSVC14 */
#if defined(_MSC_VER) && (_MSC_VER == 1900)
```

[↑ Back to docs](cookie_c_docs.md)

### `CLONE`

```

#define CLONE(field)                     \
  do {                                   \
```

[↑ Back to docs](cookie_c_docs.md)

### `COOKIE`

```

RECEIVING COOKIE INFORMATION
============================
```

[↑ Back to docs](cookie_c_docs.md)

### `COOKIE_HASH_SIZE`

```

  return (h % COOKIE_HASH_SIZE);
}
```

[↑ Back to docs](cookie_c_docs.md)

### `COOKIE_PREFIX__HOST`

```
          else if(strncasecompare("__Host-", namep, 7))
            co->prefix |= COOKIE_PREFIX__HOST;
        }
```

[↑ Back to docs](cookie_c_docs.md)

### `COOKIE_PREFIX__SECURE`

```
          if(strncasecompare("__Secure-", namep, 9))
            co->prefix |= COOKIE_PREFIX__SECURE;
          else if(strncasecompare("__Host-", nam...
```

[↑ Back to docs](cookie_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cookie_c_docs.md)

### `CURLE_OK`

```
  char *tempstore = NULL;
  CURLcode error = CURLE_OK;

```

[↑ Back to docs](cookie_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    if(!array) {
      error = CURLE_OUT_OF_MEMORY;
      goto error;
```

[↑ Back to docs](cookie_c_docs.md)

### `CURLE_WRITE_ERROR`

```
      unlink(tempstore);
      error = CURLE_WRITE_ERROR;
      goto error;
```

[↑ Back to docs](cookie_c_docs.md)

### `CURLOPT_COOKIEFILE`

```
/*
 * Load cookies from all given cookie files (CURLOPT_COOKIEFILE).
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `CURL_DISABLE_COOKIES`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_COOKIES)

```

[↑ Back to docs](cookie_c_docs.md)

### `CURL_DISABLE_HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_COOKIES)

```

[↑ Back to docs](cookie_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
    infof(data, "%s cookie %s=\"%s\" for domain %s, path %s, "
          "expire %" CURL_FORMAT_CURL_OFF_T,
          replace_old?"Replaced":"Added", ...
```

[↑ Back to docs](cookie_c_docs.md)

### `CURL_LOCK_ACCESS_SINGLE`

```
  if(list) {
    Curl_share_lock(data, CURL_LOCK_DATA_COOKIE, CURL_LOCK_ACCESS_SINGLE);
    while(list) {
```

[↑ Back to docs](cookie_c_docs.md)

### `CURL_LOCK_DATA_COOKIE`

```
  if(list) {
    Curl_share_lock(data, CURL_LOCK_DATA_COOKIE, CURL_LOCK_ACCESS_SINGLE);
    while(list) {
```

[↑ Back to docs](cookie_c_docs.md)

### `CURL_OFFT_FLOW`

```
          switch(offt) {
          case CURL_OFFT_FLOW:
            /* overflow, used max value */
```

[↑ Back to docs](cookie_c_docs.md)

### `CURL_OFFT_INVAL`

```
            break;
          case CURL_OFFT_INVAL:
            /* negative or otherwise bad, expire */
```

[↑ Back to docs](cookie_c_docs.md)

### `CURL_OFFT_OK`

```
            break;
          case CURL_OFFT_OK:
            if(!co->expires)
```

[↑ Back to docs](cookie_c_docs.md)

### `CURL_OFF_T_MAX`

```
  if(now < cookies->next_expiration &&
      cookies->next_expiration != CURL_OFF_T_MAX)
    return;
```

[↑ Back to docs](cookie_c_docs.md)

### `CURLcode`

```
 */
static CURLcode cookie_output(struct Curl_easy *data,
                              struct CookieInfo *c, const char *filename)
```

[↑ Back to docs](cookie_c_docs.md)

### `CURLofft`

```
           */
          CURLofft offt;
          const char *maxage = valuep;
```

[↑ Back to docs](cookie_c_docs.md)

### `Check`

```
        /*
         * Check for too long individual name or contents, or too long
         * combination of name + contents. Chrome and Firefox suppor...
```

[↑ Back to docs](cookie_c_docs.md)

### `Chrome`

```

  But Firefox and Chrome as of June 2022 accept space, comma and double-quotes
  fine. The prime reason for filtering out control bytes is that some ...
```

[↑ Back to docs](cookie_c_docs.md)

### `Clear`

```
 *
 * Clear all existing cookies and reset the counter.
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `Cookie`

```

struct CookieInfo *Curl_cookie_init(struct Curl_easy *data,
                    const char *file, struct CookieInfo *inc, bool newsession);
```

[↑ Back to docs](cookie_c_docs.md)

### `CookieInfo`

```

struct CookieInfo *Curl_cookie_init(struct Curl_easy *data,
                    const char *file, struct CookieInfo *inc, bool newsession);
```

[↑ Back to docs](cookie_c_docs.md)

### `Cookies`

```

struct Cookies *Curl_cookie_getlist(struct CookieInfo *cookie,
                                    char *host, char *path, bool secure);
```

[↑ Back to docs](cookie_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_cookie_add`

```

struct Cookie *Curl_cookie_add(struct Curl_easy *data,
                 struct CookieInfo *c, bool httpheader, bool noexpire,
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_cookie_cleanup`

```
/*
 * Curl_cookie_cleanup()
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_cookie_clearall`

```
/*
 * Curl_cookie_clearall
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_cookie_clearsess`

```
/*
 * Curl_cookie_clearsess
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_cookie_freelist`

```
  /* failure, clear up the allocated chain and return NULL */
  Curl_cookie_freelist(mainco);
  return NULL;
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_cookie_getlist`

```

struct Cookies *Curl_cookie_getlist(struct CookieInfo *cookie,
                                    char *host, char *path, bool secure);
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_cookie_init`

```

struct CookieInfo *Curl_cookie_init(struct Curl_easy *data,
                    const char *file, struct CookieInfo *inc, bool newsession);
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_cookie_list`

```

struct curl_slist *Curl_cookie_list(struct Curl_easy *data)
{
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_cookie_loadfiles`

```
 */
void Curl_cookie_loadfiles(struct Curl_easy *data)
{
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_dyn_free`

```
      }
      Curl_dyn_free(&buf); /* free the line buffer */

```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_dyn_init`

```
      struct dynbuf buf;
      Curl_dyn_init(&buf, MAX_COOKIE_LINE);
      while(Curl_get_line(&buf, fp)) {
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_dyn_ptr`

```
      while(Curl_get_line(&buf, fp)) {
        char *lineptr = Curl_dyn_ptr(&buf);
        bool headerline = FALSE;
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_easy`

```

struct CookieInfo *Curl_cookie_init(struct Curl_easy *data,
                    const char *file, struct CookieInfo *inc, bool newsession);
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_flush_cookies`

```

void Curl_flush_cookies(struct Curl_easy *data, bool cleanup)
{
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_fopen`

```
  else {
    error = Curl_fopen(data, filename, &out, &tempstore);
    if(error)
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_get_line`

```
      Curl_dyn_init(&buf, MAX_COOKIE_LINE);
      while(Curl_get_line(&buf, fp)) {
        char *lineptr = Curl_dyn_ptr(&buf);
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_getdate_capped`

```
             */
            co->expires = Curl_getdate_capped(date);

```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_host_is_ipnum`

```

  if(!domain || Curl_host_is_ipnum(domain))
    return 0;
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_memdup0`

```
  free(*str);
  *str = Curl_memdup0(newstr, len);
}
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_psl_release`

```
        acceptable = psl_is_cookie_domain_acceptable(psl, lcase, lcookie);
        Curl_psl_release(data);
      }
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_psl_use`

```
    if((dlen < sizeof(lcase)) && (clen < sizeof(lcookie))) {
      const psl_ctx_t *psl = Curl_psl_use(data);
      if(psl) {
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_raw_toupper`

```
  while(domain < end) {
    size_t j = (size_t)Curl_raw_toupper(*domain++);
    h += h << 5;
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_rename`

```
    out = NULL;
    if(tempstore && Curl_rename(tempstore, filename)) {
      unlink(tempstore);
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_share_lock`

```
  if(list) {
    Curl_share_lock(data, CURL_LOCK_DATA_COOKIE, CURL_LOCK_ACCESS_SINGLE);
    while(list) {
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_share_unlock`

```
    }
    Curl_share_unlock(data, CURL_LOCK_DATA_COOKIE);
  }
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_slist_append_nodup`

```
      }
      beg = Curl_slist_append_nodup(list, line);
      if(!beg) {
```

[↑ Back to docs](cookie_c_docs.md)

### `Curl_strntolower`

```
        /* the PSL check requires lowercase domain name and pattern */
        Curl_strntolower(lcase, domain, dlen + 1);
        Curl_strntolower(lco...
```

[↑ Back to docs](cookie_c_docs.md)

### `called`

```
        Inits a cookie struct to store data in a local file. This is always
        called before any cookies are set.

```

[↑ Back to docs](cookie_c_docs.md)

### `caller`

```
 * The intended usecase is repeated assignments to the same variable during
 * parsing in a last-wins scenario. The caller is responsible for checking...
```

[↑ Back to docs](cookie_c_docs.md)

### `calloc`

```
  /* First, alloc and init a new struct for it */
  co = calloc(1, sizeof(struct Cookie));
  if(!co)
```

[↑ Back to docs](cookie_c_docs.md)

### `can`

```
  /*
   * If the earliest expiration timestamp in the jar is in the future we can
   * skip scanning the whole jar and instead exit early as there wil...
```

[↑ Back to docs](cookie_c_docs.md)

### `cannot`

```
           * Now, we make sure that our host is within the given domain, or
           * the given domain is not valid and thus cannot be set.
       ...
```

[↑ Back to docs](cookie_c_docs.md)

### `case`

```
#include "strtoofft.h"
#include "strcase.h"
#include "curl_get_line.h"
```

[↑ Back to docs](cookie_c_docs.md)

### `cgi`

```
   *     to, but not including, the right-most %x2F ("/").
   *  but URL path /hoge?fuga=xxx means /hoge/index.cgi?fuga=xxx in some site
   *  without...
```

[↑ Back to docs](cookie_c_docs.md)

### `chain`

```
fail:
  /* failure, clear up the allocated chain and return NULL */
  Curl_cookie_freelist(mainco);
```

[↑ Back to docs](cookie_c_docs.md)

### `char`

```
struct CookieInfo *Curl_cookie_init(struct Curl_easy *data,
                    const char *file, struct CookieInfo *inc, bool newsession);

```

[↑ Back to docs](cookie_c_docs.md)

### `character`

```
   * here, RFC6265 5.1.4 says
   *  4. Output the characters of the uri-path from the first character up
   *     to, but not including, the right-mos...
```

[↑ Back to docs](cookie_c_docs.md)

### `characters`

```
   * here, RFC6265 5.1.4 says
   *  4. Output the characters of the uri-path from the first character up
   *     to, but not including, the right-mos...
```

[↑ Back to docs](cookie_c_docs.md)

### `check`

```

  /* not using checkprefix() because matching should be case-sensitive */
  if(strncmp(cookie_path, uri_path, cookie_path_len)) {
```

[↑ Back to docs](cookie_c_docs.md)

### `checking`

```
 * The intended usecase is repeated assignments to the same variable during
 * parsing in a last-wins scenario. The caller is responsible for checking...
```

[↑ Back to docs](cookie_c_docs.md)

### `checkprefix`

```

  /* not using checkprefix() because matching should be case-sensitive */
  if(strncmp(cookie_path, uri_path, cookie_path_len)) {
```

[↑ Back to docs](cookie_c_docs.md)

### `clean`

```
  if(!c->running &&    /* read from a file */
     c->newsession &&  /* clean session cookies */
     !co->expires) {   /* this is a session cookie si...
```

[↑ Back to docs](cookie_c_docs.md)

### `cleanup`

```
/*
 * Curl_cookie_cleanup()
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `clear`

```
    if(ptr)
      *ptr = 0; /* clear it */
    ptr = strchr(lineptr, '\n');
```

[↑ Back to docs](cookie_c_docs.md)

### `clen`

```
    size_t dlen = strlen(domain);
    size_t clen = strlen(co->domain);
    if((dlen < sizeof(lcase)) && (clen < sizeof(lcookie))) {
```

[↑ Back to docs](cookie_c_docs.md)

### `client`

```
        For a given host and path, return a linked list of cookies that
        the client should send to the server if used now. The secure
        b...
```

[↑ Back to docs](cookie_c_docs.md)

### `clist`

```
{
  struct Cookie *clist;
  struct Cookie *co;
```

[↑ Back to docs](cookie_c_docs.md)

### `cllen`

```
         clist->secure && !co->secure && !secure) {
        size_t cllen;
        const char *sep;
```

[↑ Back to docs](cookie_c_docs.md)

### `code`

```
   * Check if the domain is a Public Suffix and if yes, ignore the cookie. We
   * must also check that the data handle is not NULL since the psl code...
```

[↑ Back to docs](cookie_c_docs.md)

### `com`

```

    Set-cookie: PRODUCTINFO=webxpress; domain=.fidelity.com; path=/; secure
    Set-cookie: PERSONALIZE=none;expires=Monday, 13-Jun-1988 03:04:55 GMT...
```

[↑ Back to docs](cookie_c_docs.md)

### `combination`

```
         * Check for too long individual name or contents, or too long
         * combination of name + contents. Chrome and Firefox support 4095 or
 ...
```

[↑ Back to docs](cookie_c_docs.md)

### `combo`

```
         * combination of name + contents. Chrome and Firefox support 4095 or
         * 4096 bytes combo
         */
```

[↑ Back to docs](cookie_c_docs.md)

### `comes`

```
     * Now we need to make sure that if there is a name appearing more than
     * once, the longest specified path version comes first. To make this
...
```

[↑ Back to docs](cookie_c_docs.md)

### `comma`

```

  But Firefox and Chrome as of June 2022 accept space, comma and double-quotes
  fine. The prime reason for filtering out control bytes is that some ...
```

[↑ Back to docs](cookie_c_docs.md)

### `comments`

```
    if(lineptr[0]=='#') {
      /* do not even try the comments */
      free(co);
```

[↑ Back to docs](cookie_c_docs.md)

### `compare`

```

  if(!strncasecompare(cookie_domain,
                      hostname + hostname_len-cookie_domain_len,
```

[↑ Back to docs](cookie_c_docs.md)

### `complete`

```
         * domain can access the variable. Set TRUE when the cookie says
         * .domain.com and to false when the domain is complete www.domain.co...
```

[↑ Back to docs](cookie_c_docs.md)

### `connection`

```
        the client should send to the server if used now. The secure
        boolean informs the cookie if a secure connection is achieved or
        ...
```

[↑ Back to docs](cookie_c_docs.md)

### `considered`

```
 * Helper function to sort cookies such that the longest path gets before the
 * shorter path. Path, domain and name lengths are considered in that or...
```

[↑ Back to docs](cookie_c_docs.md)

### `const`

```
struct CookieInfo *Curl_cookie_init(struct Curl_easy *data,
                    const char *file, struct CookieInfo *inc, bool newsession);

```

[↑ Back to docs](cookie_c_docs.md)

### `contain`

```
#ifndef USE_LIBPSL
/* Make sure domain contains a dot or is localhost. */
static bool bad_domain(const char *domain, size_t len)
```

[↑ Back to docs](cookie_c_docs.md)

### `contains`

```
#ifndef USE_LIBPSL
/* Make sure domain contains a dot or is localhost. */
static bool bad_domain(const char *domain, size_t len)
```

[↑ Back to docs](cookie_c_docs.md)

### `content`

```
        /*
         * Check for too long individual name or contents, or too long
         * combination of name + contents. Chrome and Firefox suppor...
```

[↑ Back to docs](cookie_c_docs.md)

### `contents`

```
        /*
         * Check for too long individual name or contents, or too long
         * combination of name + contents. Chrome and Firefox suppor...
```

[↑ Back to docs](cookie_c_docs.md)

### `continue`

```
  while(co) {
    /* if the cookie requires we are secure we must only continue if we are! */
    if(co->secure?secure:TRUE) {
```

[↑ Back to docs](cookie_c_docs.md)

### `control`

```
  But Firefox and Chrome as of June 2022 accept space, comma and double-quotes
  fine. The prime reason for filtering out control bytes is that some H...
```

[↑ Back to docs](cookie_c_docs.md)

### `conversions`

```
  if(l1 != l2)
    return (l2 > l1) ? 1 : -1 ; /* avoid size_t <=> int conversions */

```

[↑ Back to docs](cookie_c_docs.md)

### `convert`

```

  /* convert /hoge/ to /hoge */
  if(len && new_path[len - 1] == '/') {
```

[↑ Back to docs](cookie_c_docs.md)

### `cookie`

```

struct CookieInfo *Curl_cookie_init(struct Curl_easy *data,
                    const char *file, struct CookieInfo *inc, bool newsession);
```

[↑ Back to docs](cookie_c_docs.md)

### `cookie_domain`

```

static bool cookie_tailmatch(const char *cookie_domain,
                             size_t cookie_domain_len,
```

[↑ Back to docs](cookie_c_docs.md)

### `cookie_domain_len`

```
static bool cookie_tailmatch(const char *cookie_domain,
                             size_t cookie_domain_len,
                             const char...
```

[↑ Back to docs](cookie_c_docs.md)

### `cookie_engine`

```
    }
    data->state.cookie_engine = TRUE;
  }
```

[↑ Back to docs](cookie_c_docs.md)

### `cookie_hash_domain`

```
 */
static size_t cookie_hash_domain(const char *domain, const size_t len)
{
```

[↑ Back to docs](cookie_c_docs.md)

### `cookie_init`

```

struct CookieInfo *Curl_cookie_init(struct Curl_easy *data,
                    const char *file, struct CookieInfo *inc, bool newsession);
```

[↑ Back to docs](cookie_c_docs.md)

### `cookie_list`

```

static struct curl_slist *cookie_list(struct Curl_easy *data)
{
```

[↑ Back to docs](cookie_c_docs.md)

### `cookie_output`

```
/*
 * cookie_output()
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `cookie_path`

```
 */
static bool pathmatch(const char *cookie_path, const char *request_uri)
{
```

[↑ Back to docs](cookie_c_docs.md)

### `cookie_path_len`

```
{
  size_t cookie_path_len;
  size_t uri_path_len;
```

[↑ Back to docs](cookie_c_docs.md)

### `cookie_sort`

```
/*
 * cookie_sort
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `cookie_sort_ct`

```
/*
 * cookie_sort_ct
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `cookie_tailmatch`

```

static bool cookie_tailmatch(const char *cookie_domain,
                             size_t cookie_domain_len,
```

[↑ Back to docs](cookie_c_docs.md)

### `cookiehash`

```
 */
static size_t cookiehash(const char * const domain)
{
```

[↑ Back to docs](cookie_c_docs.md)

### `cookiejar`

```
 * each cookie in the hash, freeing and deleting any where the timestamp is in
 * the past. If the cookiejar has recorded the next timestamp at which ...
```

[↑ Back to docs](cookie_c_docs.md)

### `cookielist`

```
{
  struct curl_slist *list = data->state.cookielist;
  if(list) {
```

[↑ Back to docs](cookie_c_docs.md)

### `cookies`

```
        Inits a cookie struct to store data in a local file. This is always
        called before any cookies are set.

```

[↑ Back to docs](cookie_c_docs.md)

### `cookiesession`

```
        Curl_cookie_init(data, list->data, data->cookies,
                         data->set.cookiesession);
      if(!newcookies)
```

[↑ Back to docs](cookie_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cookie_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `corp`

```
   * header when making HTTP requests to example.com, www.example.com, and
   * www.corp.example.com.
   */
```

[↑ Back to docs](cookie_c_docs.md)

### `correct`

```

      /* now check if the domain is correct */
      if(!co->domain ||
```

[↑ Back to docs](cookie_c_docs.md)

### `counter`

```
   * any cookies to evict. If we need to evict however, reset the
   * next_expiration counter in order to track the next one. In case the
   * record...
```

[↑ Back to docs](cookie_c_docs.md)

### `create`

```
  if(!inc) {
    /* we did not get a struct, create one */
    c = calloc(1, sizeof(struct CookieInfo));
```

[↑ Back to docs](cookie_c_docs.md)

### `created`

```
 *
 * Free a "cookie object" previous created with Curl_cookie_init().
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `creation`

```
  co->livecookie = c->running;
  co->creationtime = ++c->lastct;

```

[↑ Back to docs](cookie_c_docs.md)

### `creationtime`

```
  co->livecookie = c->running;
  co->creationtime = ++c->lastct;

```

[↑ Back to docs](cookie_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `curl_easy_strerror`

```
      infof(data, "WARNING: failed to save cookies in %s: %s",
            data->set.str[STRING_COOKIEJAR], curl_easy_strerror(res));
  }
```

[↑ Back to docs](cookie_c_docs.md)

### `curl_get_line`

```
#include "strcase.h"
#include "curl_get_line.h"
#include "curl_memrchr.h"
```

[↑ Back to docs](cookie_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](cookie_c_docs.md)

### `curl_memrchr`

```
#include "curl_get_line.h"
#include "curl_memrchr.h"
#include "parsedate.h"
```

[↑ Back to docs](cookie_c_docs.md)

### `curl_off_t`

```
  struct Cookie *co, *nx;
  curl_off_t now = (curl_off_t)time(NULL);
  unsigned int i;
```

[↑ Back to docs](cookie_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](cookie_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](cookie_c_docs.md)

### `curl_slist`

```
{
  struct curl_slist *list = data->state.cookielist;
  if(list) {
```

[↑ Back to docs](cookie_c_docs.md)

### `curl_slist_free_all`

```
      if(!line) {
        curl_slist_free_all(list);
        return NULL;
```

[↑ Back to docs](cookie_c_docs.md)

### `curlx_strtoofft`

```
          const char *maxage = valuep;
          offt = curlx_strtoofft((*maxage == '\"')?
                                 &maxage[1]:&maxage[0], NUL...
```

[↑ Back to docs](cookie_c_docs.md)

### `curr`

```
             * We did not get a tailmatch and then the attempted set domain is
             * not a domain to which the current host belongs. Mark as ...
```

[↑ Back to docs](cookie_c_docs.md)

### `current`

```
             * We did not get a tailmatch and then the attempted set domain is
             * not a domain to which the current host belongs. Mark as ...
```

[↑ Back to docs](cookie_c_docs.md)

### `cut`

```

  /* #-fragments are already cut off! */
  if(0 == strlen(uri_path) || uri_path[0] != '/') {
```

[↑ Back to docs](cookie_c_docs.md)


## D

### `DEBUGASSERT`

```
{
  DEBUGASSERT(newstr);
  DEBUGASSERT(str);
```

[↑ Back to docs](cookie_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `Defined`

```
          /*
           * Defined in RFC2109:
           *
```

[↑ Back to docs](cookie_c_docs.md)

### `DisPend`

```
    domain=.fidelity.com; path=/; secure
    Set-cookie: DisPend=none;expires=Monday, 13-Jun-1988 03:04:55 GMT;
    domain=.fidelity.com; path=/; secu...
```

[↑ Back to docs](cookie_c_docs.md)

### `Domain`

```
   * A lead char of cookie_domain is not '.'.
   * RFC6265 4.1.2.3. The Domain Attribute says:
   * For example, if the value of the Domain attribute ...
```

[↑ Back to docs](cookie_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `data`

```

struct CookieInfo *Curl_cookie_init(struct Curl_easy *data,
                    const char *file, struct CookieInfo *inc, bool newsession);
```

[↑ Back to docs](cookie_c_docs.md)

### `date`

```
#include "curl_memrchr.h"
#include "parsedate.h"
#include "rename.h"
```

[↑ Back to docs](cookie_c_docs.md)

### `deal`

```
        /*
         * Use strstore() below to properly deal with received cookie
         * headers that have the same string property set more than o...
```

[↑ Back to docs](cookie_c_docs.md)

### `decimal`

```
           * Optional. The Max-Age attribute defines the lifetime of the
           * cookie, in seconds. The delta-seconds value is a decimal non-
  ...
```

[↑ Back to docs](cookie_c_docs.md)

### `default`

```
  if(new_path[0] != '/') {
    /* Let cookie-path be the default-path. */
    strstore(&new_path, "/", 1);
```

[↑ Back to docs](cookie_c_docs.md)

### `define`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_COOKIES)

```

[↑ Back to docs](cookie_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_COOKIES)

```

[↑ Back to docs](cookie_c_docs.md)

### `defines`

```
           *
           * Optional. The Max-Age attribute defines the lifetime of the
           * cookie, in seconds. The delta-seconds value is a de...
```

[↑ Back to docs](cookie_c_docs.md)

### `deleting`

```
 * Remove expired cookies from the hash by inspecting the expires timestamp on
 * each cookie in the hash, freeing and deleting any where the timestam...
```

[↑ Back to docs](cookie_c_docs.md)

### `delta`

```
           * Optional. The Max-Age attribute defines the lifetime of the
           * cookie, in seconds. The delta-seconds value is a decimal non-
  ...
```

[↑ Back to docs](cookie_c_docs.md)

### `dereference`

```
   * must also check that the data handle is not NULL since the psl code will
   * dereference it.
   */
```

[↑ Back to docs](cookie_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cookie_c_docs.md)

### `destination`

```

    /* if we have a destination file for all the cookies to get dumped to */
    res = cookie_output(data, data->cookies, data->set.str[STRING_COOKIE...
```

[↑ Back to docs](cookie_c_docs.md)

### `did`

```
            /*
             * We did not get a tailmatch and then the attempted set domain is
             * not a domain to which the current host be...
```

[↑ Back to docs](cookie_c_docs.md)

### `discard`

```
    if(linelength > MAX_COOKIE_LINE) {
      /* discard overly long lines at once */
      free(co);
```

[↑ Back to docs](cookie_c_docs.md)

### `discarded`

```
           * client should discard the cookie. A value of zero means the
           * cookie should be discarded immediately.
           */
```

[↑ Back to docs](cookie_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cookie_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cookie_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cookie_c_docs.md)

### `dlen`

```
    char lcookie[256];
    size_t dlen = strlen(domain);
    size_t clen = strlen(co->domain);
```

[↑ Back to docs](cookie_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `does`

```
     * with httpOnly after the domain name are not accessible from javascripts,
     * but since curl does not operate at javascript level, we include...
```

[↑ Back to docs](cookie_c_docs.md)

### `domain`

```
                 struct CookieInfo *c, bool httpheader, bool noexpire,
                 char *lineptr, const char *domain, const char *path,
         ...
```

[↑ Back to docs](cookie_c_docs.md)

### `domains`

```
/*
 * A case-insensitive hash for the cookie domains.
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `done`

```
      if(nlen) {
        bool done = FALSE;
        bool sep = FALSE;
```

[↑ Back to docs](cookie_c_docs.md)

### `dot`

```
#ifndef USE_LIBPSL
/* Make sure domain contains a dot or is localhost. */
static bool bad_domain(const char *domain, size_t len)
```

[↑ Back to docs](cookie_c_docs.md)

### `dots`

```
      case 0:
        if(ptr[0]=='.') /* skip preceding dots */
          ptr++;
```

[↑ Back to docs](cookie_c_docs.md)

### `double`

```

  But Firefox and Chrome as of June 2022 accept space, comma and double-quotes
  fine. The prime reason for filtering out control bytes is that some ...
```

[↑ Back to docs](cookie_c_docs.md)

### `down`

```
          badcookie = TRUE;
        fields++; /* add a field and fall down to secure */
        FALLTHROUGH();
```

[↑ Back to docs](cookie_c_docs.md)

### `dropped`

```
          freecookie(co);
          infof(data, "oversized cookie dropped, name/val %zu + %zu bytes",
                nlen, vlen);
```

[↑ Back to docs](cookie_c_docs.md)

### `dropping`

```
            freecookie(co);
            infof(data, "cookie contains TAB, dropping");
            return NULL;
```

[↑ Back to docs](cookie_c_docs.md)

### `due`

```
        /*
         * Failure may be due to OOM or a bad cookie; both are ignored
         * but only the first should be
```

[↑ Back to docs](cookie_c_docs.md)

### `dumped`

```

    /* if we have a destination file for all the cookies to get dumped to */
    res = cookie_output(data, data->cookies, data->set.str[STRING_COOKIE...
```

[↑ Back to docs](cookie_c_docs.md)

### `dup_cookie`

```

static struct Cookie *dup_cookie(struct Cookie *src)
{
```

[↑ Back to docs](cookie_c_docs.md)

### `during`

```
 * *str will be freed before the string allocated by strdup is stored there.
 * The intended usecase is repeated assignments to the same variable duri...
```

[↑ Back to docs](cookie_c_docs.md)

### `dynbuf`

```
    if(fp) {
      struct dynbuf buf;
      Curl_dyn_init(&buf, MAX_COOKIE_LINE);
```

[↑ Back to docs](cookie_c_docs.md)


## E

### `Edit`

```
        "# https://curl.se/docs/http-cookies.html\n"
        "# This file was generated by libcurl! Edit at your own risk.\n\n",
        out);
```

[↑ Back to docs](cookie_c_docs.md)

### `Else`

```
        /*
         * Else, this is the second (or more) name we do not know about!
         */
```

[↑ Back to docs](cookie_c_docs.md)

### `Example`

```

Example set of cookies:

```

[↑ Back to docs](cookie_c_docs.md)

### `each`

```
 * Remove expired cookies from the hash by inspecting the expires timestamp on
 * each cookie in the hash, freeing and deleting any where the timestam...
```

[↑ Back to docs](cookie_c_docs.md)

### `earlier`

```
        /*
         * If this cookie has an expiration timestamp earlier than what we have
         * seen so far then record it for the next round of...
```

[↑ Back to docs](cookie_c_docs.md)

### `earliest`

```
  /*
   * If the earliest expiration timestamp in the jar is in the future we can
   * skip scanning the whole jar and instead exit early as there wil...
```

[↑ Back to docs](cookie_c_docs.md)

### `early`

```
 * the past. If the cookiejar has recorded the next timestamp at which one or
 * more cookies expire, then processing will exit early in case this tim...
```

[↑ Back to docs](cookie_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `elapse`

```
           * cookie, in seconds. The delta-seconds value is a decimal non-
           * negative integer. After delta-seconds seconds elapse, the
    ...
```

[↑ Back to docs](cookie_c_docs.md)

### `else`

```
        infof(data, "ignoring failed cookie_init for %s", list->data);
      else
        data->cookies = newcookies;
```

[↑ Back to docs](cookie_c_docs.md)

### `end`

```
        For a given host and path, return a linked list of cookies that
        the client should send to the server if used now. The secure
        b...
```

[↑ Back to docs](cookie_c_docs.md)

### `endif`

```
#pragma optimize("", off)
#endif

```

[↑ Back to docs](cookie_c_docs.md)

### `ends`

```

  /* some stupid site sends path attribute with '"'. */
  len = strlen(new_path);
```

[↑ Back to docs](cookie_c_docs.md)

### `endslash`

```
       */
      char *endslash;
      if(!queryp)
```

[↑ Back to docs](cookie_c_docs.md)

### `engine`

```
    }
    data->state.cookie_engine = TRUE;
  }
```

[↑ Back to docs](cookie_c_docs.md)

### `enough`

```
    /*
     * Initialize the next_expiration time to signal that we do not have enough
     * information yet.
```

[↑ Back to docs](cookie_c_docs.md)

### `ensures`

```
 *
 * A thin wrapper around strdup which ensures that any memory allocated at
 * *str will be freed before the string allocated by strdup is stored th...
```

[↑ Back to docs](cookie_c_docs.md)

### `entry`

```
           * and now, we know this is a match and we should create an
           * entry for the return-linked-list
           */
```

[↑ Back to docs](cookie_c_docs.md)

### `error`

```

        It should return an indication of success/error.

```

[↑ Back to docs](cookie_c_docs.md)

### `errors`

```
 * parsing in a last-wins scenario. The caller is responsible for checking
 * for OOM errors.
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `even`

```
    /*
     * IE introduced HTTP-only cookies to prevent XSS attacks. Cookies marked
     * with httpOnly after the domain name are not accessible fro...
```

[↑ Back to docs](cookie_c_docs.md)

### `every`

```
     * anyway. In Firefox's cookie files, these lines are preceded with
     * #HttpOnly_ and then everything is as usual, so we skip 10 characters of...
```

[↑ Back to docs](cookie_c_docs.md)

### `everything`

```
     * anyway. In Firefox's cookie files, these lines are preceded with
     * #HttpOnly_ and then everything is as usual, so we skip 10 characters of...
```

[↑ Back to docs](cookie_c_docs.md)

### `evict`

```
   * skip scanning the whole jar and instead exit early as there will not be
   * any cookies to evict. If we need to evict however, reset the
   * ne...
```

[↑ Back to docs](cookie_c_docs.md)

### `exact`

```
           * TLD or otherwise "protected" suffix. To reduce risk, we require a
           * dot OR the exact hostname being "localhost".
           */
```

[↑ Back to docs](cookie_c_docs.md)

### `example`

```
   * RFC6265 4.1.2.3. The Domain Attribute says:
   * For example, if the value of the Domain attribute is
   * "example.com", the user agent will inc...
```

[↑ Back to docs](cookie_c_docs.md)

### `except`

```
{
  /* Reject all bytes \x01 - \x1f (*except* \x09, TAB) + \x7f */
  static const char badoctets[] = {
```

[↑ Back to docs](cookie_c_docs.md)

### `existing`

```
   * Now we have parsed the incoming line, we must now check if this supersedes
   * an already existing cookie, which it may if the previous have the...
```

[↑ Back to docs](cookie_c_docs.md)

### `exit`

```
 * the past. If the cookiejar has recorded the next timestamp at which one or
 * more cookies expire, then processing will exit early in case this tim...
```

[↑ Back to docs](cookie_c_docs.md)

### `expiration`

```
  /*
   * If the earliest expiration timestamp in the jar is in the future we can
   * skip scanning the whole jar and instead exit early as there wil...
```

[↑ Back to docs](cookie_c_docs.md)

### `expirations`

```
         * If this cookie has an expiration timestamp earlier than what we have
         * seen so far then record it for the next round of expiration...
```

[↑ Back to docs](cookie_c_docs.md)

### `expire`

```
struct Cookie *Curl_cookie_add(struct Curl_easy *data,
                 struct CookieInfo *c, bool httpheader, bool noexpire,
                 char *l...
```

[↑ Back to docs](cookie_c_docs.md)

### `expired`

```

        It may remove lines that are expired.

```

[↑ Back to docs](cookie_c_docs.md)

### `expires`

```
    Set-cookie: PRODUCTINFO=webxpress; domain=.fidelity.com; path=/; secure
    Set-cookie: PERSONALIZE=none;expires=Monday, 13-Jun-1988 03:04:55 GMT;...
```

[↑ Back to docs](cookie_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cookie_c_docs.md)


## F

### `FALLTHROUGH`

```
        fields++; /* add a field and fall down to secure */
        FALLTHROUGH();
      case 3:
```

[↑ Back to docs](cookie_c_docs.md)

### `FALSE`

```
  if(hostname_len < cookie_domain_len)
    return FALSE;

```

[↑ Back to docs](cookie_c_docs.md)

### `FILE`

```
/*
 * Load cookies from all given cookie files (CURLOPT_COOKIEFILE).
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `Failure`

```
        /*
         * Failure may be due to OOM or a bad cookie; both are ignored
         * but only the first should be
```

[↑ Back to docs](cookie_c_docs.md)

### `FidDis`

```
    domain=.fidelity.com; path=/; secure
    Set-cookie: FidDis=none;expires=Monday, 13-Jun-1988 03:04:55 GMT;
    domain=.fidelity.com; path=/; secur...
```

[↑ Back to docs](cookie_c_docs.md)

### `FidHist`

```
    domain=.fidelity.com; path=/ftgw; secure
    Set-cookie: FidHist=none;expires=Monday, 13-Jun-1988 03:04:55 GMT;
    domain=.fidelity.com; path=/; ...
```

[↑ Back to docs](cookie_c_docs.md)

### `FidOrder`

```
    domain=.fidelity.com; path=/; secure
    Set-cookie: FidOrder=none;expires=Monday, 13-Jun-1988 03:04:55 GMT;
    domain=.fidelity.com; path=/; sec...
```

[↑ Back to docs](cookie_c_docs.md)

### `File`

```
 * Inits a cookie struct to read data from a local file. This is always
 * called before any cookies are set. File may be NULL in which case only the
...
```

[↑ Back to docs](cookie_c_docs.md)

### `Firefox`

```

  But Firefox and Chrome as of June 2022 accept space, comma and double-quotes
  fine. The prime reason for filtering out control bytes is that some ...
```

[↑ Back to docs](cookie_c_docs.md)

### `First`

```

  /* First, alloc and init a new struct for it */
  co = calloc(1, sizeof(struct Cookie));
```

[↑ Back to docs](cookie_c_docs.md)

### `For`

```

        For a given host and path, return a linked list of cookies that
        the client should send to the server if used now. The secure
```

[↑ Back to docs](cookie_c_docs.md)

### `Formats`

```
 *
 * Formats a string for Netscape output file, w/o a newline at the end.
 * Function returns a char * to a formatted line. The caller is responsible
```

[↑ Back to docs](cookie_c_docs.md)

### `Free`

```
 *
 * Free a list of cookies previously returned by Curl_cookie_getlist();
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `Function`

```
 * Formats a string for Netscape output file, w/o a newline at the end.
 * Function returns a char * to a formatted line. The caller is responsible
 *...
```

[↑ Back to docs](cookie_c_docs.md)

### `fail`

```
 *
 * NOTE: OOM or cookie parsing failures are ignored.
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `failed`

```
         */
        infof(data, "ignoring failed cookie_init for %s", list->data);
      else
```

[↑ Back to docs](cookie_c_docs.md)

### `failure`

```
 *
 * NOTE: OOM or cookie parsing failures are ignored.
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `failures`

```
 *
 * NOTE: OOM or cookie parsing failures are ignored.
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `fall`

```
   * recorded first expiration is the max offset, then perform the safe
   * fallback of checking all cookies.
   */
```

[↑ Back to docs](cookie_c_docs.md)

### `fallback`

```
   * recorded first expiration is the max offset, then perform the safe
   * fallback of checking all cookies.
   */
```

[↑ Back to docs](cookie_c_docs.md)

### `false`

```
         * domain can access the variable. Set TRUE when the cookie says
         * .domain.com and to false when the domain is complete www.domain.co...
```

[↑ Back to docs](cookie_c_docs.md)

### `far`

```
         * If this cookie has an expiration timestamp earlier than what we have
         * seen so far then record it for the next round of expiration...
```

[↑ Back to docs](cookie_c_docs.md)

### `fclose`

```
      if(handle)
        fclose(handle);
    }
```

[↑ Back to docs](cookie_c_docs.md)

### `fidelity`

```

    Set-cookie: PRODUCTINFO=webxpress; domain=.fidelity.com; path=/; secure
    Set-cookie: PERSONALIZE=none;expires=Monday, 13-Jun-1988 03:04:55 GMT...
```

[↑ Back to docs](cookie_c_docs.md)

### `field`

```
          else if(sep)
            /* there was a '=' so we are not done parsing this field */
            done = FALSE;
```

[↑ Back to docs](cookie_c_docs.md)

### `fields`

```
    char *tok_buf = NULL;
    int fields;

```

[↑ Back to docs](cookie_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cookie_c_docs.md)

### `filename`

```
 * Writes all internally known cookies to the specified file. Specify
 * "-" as filename to write to stdout.
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](cookie_c_docs.md)

### `filled`

```
      case 2:
        /* The file format allows the path field to remain not filled in */
        if(strcmp("TRUE", ptr) && strcmp("FALSE", ptr)) {
```

[↑ Back to docs](cookie_c_docs.md)

### `filtering`

```
  But Firefox and Chrome as of June 2022 accept space, comma and double-quotes
  fine. The prime reason for filtering out control bytes is that some H...
```

[↑ Back to docs](cookie_c_docs.md)

### `find`

```
       * queryp is where the interesting part of the path ends, so now we
       * want to the find the last
       */
```

[↑ Back to docs](cookie_c_docs.md)

### `fine`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_COOKIES)

```

[↑ Back to docs](cookie_c_docs.md)

### `first`

```
   * here, RFC6265 5.1.4 says
   *  4. Output the characters of the uri-path from the first character up
   *     to, but not including, the right-mos...
```

[↑ Back to docs](cookie_c_docs.md)

### `firstptr`

```
    char *ptr;
    char *firstptr;
    char *tok_buf = NULL;
```

[↑ Back to docs](cookie_c_docs.md)

### `fix`

```

  /* not using checkprefix() because matching should be case-sensitive */
  if(strncmp(cookie_path, uri_path, cookie_path_len)) {
```

[↑ Back to docs](cookie_c_docs.md)

### `flag`

```
        /*
         * flag: A TRUE/FALSE value indicating if all machines within a given
         * domain can access the variable. Set TRUE when the ...
```

[↑ Back to docs](cookie_c_docs.md)

### `following`

```
       * No path was given in the header line, set the default. Note that the
       * passed-in path to this function MAY have a '?' and following pa...
```

[↑ Back to docs](cookie_c_docs.md)

### `fopen`

```
#include "rename.h"
#include "fopen.h"
#include "strdup.h"
```

[↑ Back to docs](cookie_c_docs.md)

### `for`

```
        Inits a cookie struct to store data in a local file. This is always
        called before any cookies are set.

```

[↑ Back to docs](cookie_c_docs.md)

### `format`

```
     * This line is NOT an HTTP header style line, we do offer support for
     * reading the odd netscape cookies-file format here
     */
```

[↑ Back to docs](cookie_c_docs.md)

### `format_ptr`

```
    for(i = 0; i < nvalid; i++) {
      char *format_ptr = get_netscape_format(array[i]);
      if(!format_ptr) {
```

[↑ Back to docs](cookie_c_docs.md)

### `formatted`

```
 * Formats a string for Netscape output file, w/o a newline at the end.
 * Function returns a char * to a formatted line. The caller is responsible
 *...
```

[↑ Back to docs](cookie_c_docs.md)

### `fprintf`

```
      }
      fprintf(out, "%s\n", format_ptr);
      free(format_ptr);
```

[↑ Back to docs](cookie_c_docs.md)

### `fputs`

```

  fputs("# Netscape HTTP Cookie File\n"
        "# https://curl.se/docs/http-cookies.html\n"
```

[↑ Back to docs](cookie_c_docs.md)

### `fragments`

```

  /* #-fragments are already cut off! */
  if(0 == strlen(uri_path) || uri_path[0] != '/') {
```

[↑ Back to docs](cookie_c_docs.md)

### `free`

```

static void freecookie(struct Cookie *co)
{
```

[↑ Back to docs](cookie_c_docs.md)

### `freecookie`

```

static void freecookie(struct Cookie *co)
{
```

[↑ Back to docs](cookie_c_docs.md)

### `freed`

```
 * A thin wrapper around strdup which ensures that any memory allocated at
 * *str will be freed before the string allocated by strdup is stored there...
```

[↑ Back to docs](cookie_c_docs.md)

### `freeing`

```
 * Remove expired cookies from the hash by inspecting the expires timestamp on
 * each cookie in the hash, freeing and deleting any where the timestam...
```

[↑ Back to docs](cookie_c_docs.md)

### `from`

```
        The 'lineptr' parameter is a full "Set-cookie:" line as
        received from a server.

```

[↑ Back to docs](cookie_c_docs.md)

### `ftgw`

```
    Set-cookie: PERSONALIZE=none;expires=Monday, 13-Jun-1988 03:04:55 GMT;
    domain=.fidelity.com; path=/ftgw; secure
    Set-cookie: FidHist=none;e...
```

[↑ Back to docs](cookie_c_docs.md)

### `fuga`

```
   *     to, but not including, the right-most %x2F ("/").
   *  but URL path /hoge?fuga=xxx means /hoge/index.cgi?fuga=xxx in some site
   *  without...
```

[↑ Back to docs](cookie_c_docs.md)

### `full`

```

        The 'lineptr' parameter is a full "Set-cookie:" line as
        received from a server.
```

[↑ Back to docs](cookie_c_docs.md)

### `function`

```

        The function need to replace previously stored lines that this new
        line supersedes.
```

[↑ Back to docs](cookie_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `future`

```
 * more cookies expire, then processing will exit early in case this timestamp
 * is in the future.
 */
```

[↑ Back to docs](cookie_c_docs.md)


## G

### `GMT`

```
    Set-cookie: PRODUCTINFO=webxpress; domain=.fidelity.com; path=/; secure
    Set-cookie: PERSONALIZE=none;expires=Monday, 13-Jun-1988 03:04:55 GMT;...
```

[↑ Back to docs](cookie_c_docs.md)

### `generated`

```
        "# https://curl.se/docs/http-cookies.html\n"
        "# This file was generated by libcurl! Edit at your own risk.\n\n",
        out);
```

[↑ Back to docs](cookie_c_docs.md)

### `get`

```

struct Cookies *Curl_cookie_getlist(struct CookieInfo *cookie,
                                    char *host, char *path, bool secure);
```

[↑ Back to docs](cookie_c_docs.md)

### `get_netscape_format`

```
/*
 * get_netscape_format()
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `get_top_domain`

```
 */
static const char *get_top_domain(const char * const domain, size_t *outlen)
{
```

[↑ Back to docs](cookie_c_docs.md)

### `gets`

```
 *
 * Helper function to sort cookies such that the longest path gets before the
 * shorter path. Path, domain and name lengths are considered in that...
```

[↑ Back to docs](cookie_c_docs.md)

### `given`

```

        For a given host and path, return a linked list of cookies that
        the client should send to the server if used now. The secure
```

[↑ Back to docs](cookie_c_docs.md)

### `good`

```
  bool replace_old = FALSE;
  bool badcookie = FALSE; /* cookies are good by default. mmmmm yummy */
  size_t myhash;
```

[↑ Back to docs](cookie_c_docs.md)

### `got`

```
    ret = FALSE;
    goto pathmatched;
  }
```

[↑ Back to docs](cookie_c_docs.md)

### `goto`

```
    ret = FALSE;
    goto pathmatched;
  }
```

[↑ Back to docs](cookie_c_docs.md)

### `guaranteed`

```
 * shorter path. Path, domain and name lengths are considered in that order,
 * with the creationtime as the tiebreaker. The creationtime is guarantee...
```

[↑ Back to docs](cookie_c_docs.md)


## H

### `HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_COOKIES)

```

[↑ Back to docs](cookie_c_docs.md)

### `Hash`

```
/*
 * Hash this domain.
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `Helper`

```
 *
 * Helper function to sort cookies such that the longest path gets before the
 * shorter path. Path, domain and name lengths are considered in that...
```

[↑ Back to docs](cookie_c_docs.md)

### `HttpOnly_`

```
     * anyway. In Firefox's cookie files, these lines are preceded with
     * #HttpOnly_ and then everything is as usual, so we skip 10 characters of...
```

[↑ Back to docs](cookie_c_docs.md)

### `handle`

```
   * Check if the domain is a Public Suffix and if yes, ignore the cookie. We
   * must also check that the data handle is not NULL since the psl code...
```

[↑ Back to docs](cookie_c_docs.md)

### `has`

```
/*
 * Return the top-level domain, for optimal hashing.
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `hash`

```
/*
 * Return the top-level domain, for optimal hashing.
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `hashing`

```
/*
 * Return the top-level domain, for optimal hashing.
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cookie_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `header`

```
struct Cookie *Curl_cookie_add(struct Curl_easy *data,
                 struct CookieInfo *c, bool httpheader, bool noexpire,
                 char *l...
```

[↑ Back to docs](cookie_c_docs.md)

### `headerline`

```
        char *lineptr = Curl_dyn_ptr(&buf);
        bool headerline = FALSE;
        if(checkprefix("Set-Cookie:", lineptr)) {
```

[↑ Back to docs](cookie_c_docs.md)

### `headers`

```
         * Use strstore() below to properly deal with received cookie
         * headers that have the same string property set more than once,
      ...
```

[↑ Back to docs](cookie_c_docs.md)

### `here`

```
  /*
   * here, RFC6265 5.1.4 says
   *  4. Output the characters of the uri-path from the first character up
```

[↑ Back to docs](cookie_c_docs.md)

### `hoge`

```
   *     to, but not including, the right-most %x2F ("/").
   *  but URL path /hoge?fuga=xxx means /hoge/index.cgi?fuga=xxx in some site
   *  without...
```

[↑ Back to docs](cookie_c_docs.md)

### `host`

```
struct Cookies *Curl_cookie_getlist(struct CookieInfo *cookie,
                                    char *host, char *path, bool secure);

```

[↑ Back to docs](cookie_c_docs.md)

### `hostname`

```
                             size_t cookie_domain_len,
                             const char *hostname)
{
```

[↑ Back to docs](cookie_c_docs.md)

### `hostname_len`

```
{
  size_t hostname_len = strlen(hostname);

```

[↑ Back to docs](cookie_c_docs.md)

### `however`

```
   * skip scanning the whole jar and instead exit early as there will not be
   * any cookies to evict. If we need to evict however, reset the
   * ne...
```

[↑ Back to docs](cookie_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `httpheader`

```
struct Cookie *Curl_cookie_add(struct Curl_easy *data,
                 struct CookieInfo *c, bool httpheader, bool noexpire,
                 char *l...
```

[↑ Back to docs](cookie_c_docs.md)

### `httponly`

```
           * this was a "<name>=" with no content, and we must allow
           * 'secure' and 'httponly' specified this weirdly
           */
```

[↑ Back to docs](cookie_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cookie_c_docs.md)


## I

### `INFORMATION`

```

RECEIVING COOKIE INFORMATION
============================
```

[↑ Back to docs](cookie_c_docs.md)

### `IPv6`

```
 * sometimes we get an IP-only hostname, and that might also be a numerical
 * IPv6 address.
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `ISBLANK`

```

      while(*ptr && ISBLANK(*ptr))
        ptr++;
```

[↑ Back to docs](cookie_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `Ignore`

```
   *  without redirect.
   *  Ignore this algorithm because /hoge is uri path for this case
   *  (uri path is not /).
```

[↑ Back to docs](cookie_c_docs.md)

### `Included`

```
            if(matches >= MAX_COOKIE_SEND_AMOUNT) {
              infof(data, "Included max number of cookies (%zu) in request!",
                    ...
```

[↑ Back to docs](cookie_c_docs.md)

### `Initialize`

```
    /*
     * Initialize the next_expiration time to signal that we do not have enough
     * information yet.
```

[↑ Back to docs](cookie_c_docs.md)

### `Inits`

```

        Inits a cookie struct to store data in a local file. This is always
        called before any cookies are set.
```

[↑ Back to docs](cookie_c_docs.md)

### `Invalid`

```
 *
 * Returns NULL on out of memory. Invalid cookies are ignored.
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `identical`

```

  /* The cookie-path and the uri-path are identical. */
  if(cookie_path_len == uri_path_len) {
```

[↑ Back to docs](cookie_c_docs.md)

### `ifdef`

```

#ifdef USE_LIBPSL
  /*
```

[↑ Back to docs](cookie_c_docs.md)

### `ifndef`

```

#ifndef USE_LIBPSL
/* Make sure domain contains a dot or is localhost. */
```

[↑ Back to docs](cookie_c_docs.md)

### `ignore`

```
 *
 * NOTE: OOM or cookie parsing failures are ignored.
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `ignored`

```
 *
 * NOTE: OOM or cookie parsing failures are ignored.
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `ignoring`

```
         */
        infof(data, "ignoring failed cookie_init for %s", list->data);
      else
```

[↑ Back to docs](cookie_c_docs.md)

### `illegal`

```
      else {
        /* this is an "illegal" <what>=<this> pair */
      }
```

[↑ Back to docs](cookie_c_docs.md)

### `immediately`

```
           * client should discard the cookie. A value of zero means the
           * cookie should be discarded immediately.
           */
```

[↑ Back to docs](cookie_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `inc`

```
struct CookieInfo *Curl_cookie_init(struct Curl_easy *data,
                    const char *file, struct CookieInfo *inc, bool newsession);

```

[↑ Back to docs](cookie_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](cookie_c_docs.md)

### `including`

```
   *  4. Output the characters of the uri-path from the first character up
   *     to, but not including, the right-most %x2F ("/").
   *  but URL pa...
```

[↑ Back to docs](cookie_c_docs.md)

### `incoming`

```
          /*
           * Without PSL we do not know when the incoming cookie is set on a
           * TLD or otherwise "protected" suffix. To reduce ...
```

[↑ Back to docs](cookie_c_docs.md)

### `index`

```
   *     to, but not including, the right-most %x2F ("/").
   *  but URL path /hoge?fuga=xxx means /hoge/index.cgi?fuga=xxx in some site
   *  without...
```

[↑ Back to docs](cookie_c_docs.md)

### `indicating`

```
        /*
         * flag: A TRUE/FALSE value indicating if all machines within a given
         * domain can access the variable. Set TRUE when the ...
```

[↑ Back to docs](cookie_c_docs.md)

### `indication`

```

        It should return an indication of success/error.

```

[↑ Back to docs](cookie_c_docs.md)

### `individual`

```
        /*
         * Check for too long individual name or contents, or too long
         * combination of name + contents. Chrome and Firefox suppor...
```

[↑ Back to docs](cookie_c_docs.md)

### `infof`

```
         */
        infof(data, "ignoring failed cookie_init for %s", list->data);
      else
```

[↑ Back to docs](cookie_c_docs.md)

### `information`

```
     * Initialize the next_expiration time to signal that we do not have enough
     * information yet.
     */
```

[↑ Back to docs](cookie_c_docs.md)

### `informs`

```
        the client should send to the server if used now. The secure
        boolean informs the cookie if a secure connection is achieved or
        ...
```

[↑ Back to docs](cookie_c_docs.md)

### `init`

```

struct CookieInfo *Curl_cookie_init(struct Curl_easy *data,
                    const char *file, struct CookieInfo *inc, bool newsession);
```

[↑ Back to docs](cookie_c_docs.md)

### `initialized`

```
 * called before any cookies are set. File may be NULL in which case only the
 * struct is initialized. Is file is "-" then STDIN is read.
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `insensitive`

```
/*
 * A case-insensitive hash for the cookie domains.
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `inside`

```

          /* Reject cookies with a TAB inside the value */
          if(memchr(valuep, '\t', vlen)) {
```

[↑ Back to docs](cookie_c_docs.md)

### `inspect`

```
 *
 * Remove expired cookies from the hash by inspecting the expires timestamp on
 * each cookie in the hash, freeing and deleting any where the times...
```

[↑ Back to docs](cookie_c_docs.md)

### `inspecting`

```
 *
 * Remove expired cookies from the hash by inspecting the expires timestamp on
 * each cookie in the hash, freeing and deleting any where the times...
```

[↑ Back to docs](cookie_c_docs.md)

### `instead`

```
   * If the earliest expiration timestamp in the jar is in the future we can
   * skip scanning the whole jar and instead exit early as there will not...
```

[↑ Back to docs](cookie_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](cookie_c_docs.md)


## J

### `Jun`

```
    Set-cookie: PRODUCTINFO=webxpress; domain=.fidelity.com; path=/; secure
    Set-cookie: PERSONALIZE=none;expires=Monday, 13-Jun-1988 03:04:55 GMT;...
```

[↑ Back to docs](cookie_c_docs.md)

### `June`

```

  But Firefox and Chrome as of June 2022 accept space, comma and double-quotes
  fine. The prime reason for filtering out control bytes is that some ...
```

[↑ Back to docs](cookie_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cookie_c_docs.md)


## L

### `Let`

```
  if(new_path[0] != '/') {
    /* Let cookie-path be the default-path. */
    strstore(&new_path, "/", 1);
```

[↑ Back to docs](cookie_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `Load`

```
/*
 * Load cookies from all given cookie files (CURLOPT_COOKIEFILE).
 *
```

[↑ Back to docs](cookie_c_docs.md)


## M

### `MAX_COOKIE_LINE`

```
    size_t linelength = strlen(lineptr);
    if(linelength > MAX_COOKIE_LINE) {
      /* discard overly long lines at once */
```

[↑ Back to docs](cookie_c_docs.md)

### `MAX_COOKIE_SEND_AMOUNT`

```
            matches++;
            if(matches >= MAX_COOKIE_SEND_AMOUNT) {
              infof(data, "Included max number of cookies (%zu) in request!...
```

[↑ Back to docs](cookie_c_docs.md)

### `MAX_NAME`

```
         */
        if(nlen >= (MAX_NAME-1) || vlen >= (MAX_NAME-1) ||
           ((nlen + vlen) > MAX_NAME)) {
```

[↑ Back to docs](cookie_c_docs.md)

### `MAX_SET_COOKIE_AMOUNT`

```
  DEBUGASSERT(data);
  DEBUGASSERT(MAX_SET_COOKIE_AMOUNT <= 255); /* counter is an unsigned char */
  if(data->req.setcookies >= MAX_SET_COOKIE_AMOUNT...
```

[↑ Back to docs](cookie_c_docs.md)

### `MAY`

```
       * No path was given in the header line, set the default. Note that the
       * passed-in path to this function MAY have a '?' and following pa...
```

[↑ Back to docs](cookie_c_docs.md)

### `MSVC14`

```

/* Avoid C1001, an "internal error" with MSVC14 */
#if defined(_MSC_VER) && (_MSC_VER == 1900)
```

[↑ Back to docs](cookie_c_docs.md)

### `MUST`

```
       * passed-in path to this function MAY have a '?' and following part that
       * MUST NOT be stored as part of the path.
       */
```

[↑ Back to docs](cookie_c_docs.md)

### `Make`

```
#ifndef USE_LIBPSL
/* Make sure domain contains a dot or is localhost. */
static bool bad_domain(const char *domain, size_t len)
```

[↑ Back to docs](cookie_c_docs.md)

### `Mark`

```
             * We did not get a tailmatch and then the attempted set domain is
             * not a domain to which the current host belongs. Mark as ...
```

[↑ Back to docs](cookie_c_docs.md)

### `Match`

```
 * matching cookie path and URL path
 * RFC6265 5.1.4 Paths and Path-Match
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `Max`

```
           *
           * Optional. The Max-Age attribute defines the lifetime of the
           * cookie, in seconds. The delta-seconds value is a de...
```

[↑ Back to docs](cookie_c_docs.md)

### `Monday`

```
    Set-cookie: PRODUCTINFO=webxpress; domain=.fidelity.com; path=/; secure
    Set-cookie: PERSONALIZE=none;expires=Monday, 13-Jun-1988 03:04:55 GMT;...
```

[↑ Back to docs](cookie_c_docs.md)

### `Mozilla`

```
     * Make sure all domains are prefixed with a dot if they allow
     * tailmatching. This is Mozilla-style.
     */
```

[↑ Back to docs](cookie_c_docs.md)


## N

### `NOT`

```
 *
 * NOTE: OOM or cookie parsing failures are ignored.
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `NOTE`

```
 *
 * NOTE: OOM or cookie parsing failures are ignored.
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `NULL`

```
  size_t uri_path_len;
  char *uri_path = NULL;
  char *pos;
```

[↑ Back to docs](cookie_c_docs.md)

### `Netscape`

```
        else {
          /* For Netscape file format cookies we check prefix on the name */
          if(strncasecompare("__Secure-", co->name, 9))
```

[↑ Back to docs](cookie_c_docs.md)

### `Note`

```
      /*
       * No path was given in the header line, set the default. Note that the
       * passed-in path to this function MAY have a '?' and fol...
```

[↑ Back to docs](cookie_c_docs.md)

### `Now`

```
          /*
           * Now, we make sure that our host is within the given domain, or
           * the given domain is not valid and thus cannot be...
```

[↑ Back to docs](cookie_c_docs.md)


## O

### `OOM`

```
 *
 * NOTE: OOM or cookie parsing failures are ignored.
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `Only`

```
     * IE introduced HTTP-only cookies to prevent XSS attacks. Cookies marked
     * with httpOnly after the domain name are not accessible from javas...
```

[↑ Back to docs](cookie_c_docs.md)

### `Optional`

```
           *
           * Optional. The Max-Age attribute defines the lifetime of the
           * cookie, in seconds. The delta-seconds value is a de...
```

[↑ Back to docs](cookie_c_docs.md)

### `Output`

```
   * here, RFC6265 5.1.4 says
   *  4. Output the characters of the uri-path from the first character up
   *     to, but not including, the right-mos...
```

[↑ Back to docs](cookie_c_docs.md)


## P

### `PERSONALIZE`

```
    Set-cookie: PRODUCTINFO=webxpress; domain=.fidelity.com; path=/; secure
    Set-cookie: PERSONALIZE=none;expires=Monday, 13-Jun-1988 03:04:55 GMT;...
```

[↑ Back to docs](cookie_c_docs.md)

### `PRODUCTINFO`

```

    Set-cookie: PRODUCTINFO=webxpress; domain=.fidelity.com; path=/; secure
    Set-cookie: PERSONALIZE=none;expires=Monday, 13-Jun-1988 03:04:55 GMT...
```

[↑ Back to docs](cookie_c_docs.md)

### `PSL`

```

#ifndef USE_LIBPSL
/* Make sure domain contains a dot or is localhost. */
```

[↑ Back to docs](cookie_c_docs.md)

### `Path`

```
 * matching cookie path and URL path
 * RFC6265 5.1.4 Paths and Path-Match
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `Paths`

```
 * matching cookie path and URL path
 * RFC6265 5.1.4 Paths and Path-Match
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `Prefixes`

```
         * otherwise have to test for the prefix in both the cookie name and
         * "the rest". Prefixes must start with '__' and end with a '-', ...
```

[↑ Back to docs](cookie_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](cookie_c_docs.md)

### `Public`

```
  /*
   * Check if the domain is a Public Suffix and if yes, ignore the cookie. We
   * must also check that the data handle is not NULL since the psl...
```

[↑ Back to docs](cookie_c_docs.md)


## R

### `RECEIVING`

```

RECEIVING COOKIE INFORMATION
============================
```

[↑ Back to docs](cookie_c_docs.md)

### `RFC`

```
   * A lead char of cookie_domain is not '.'.
   * RFC6265 4.1.2.3. The Domain Attribute says:
   * For example, if the value of the Domain attribute ...
```

[↑ Back to docs](cookie_c_docs.md)

### `RFC2109`

```
          /*
           * Defined in RFC2109:
           *
```

[↑ Back to docs](cookie_c_docs.md)

### `RFC6265`

```
   * A lead char of cookie_domain is not '.'.
   * RFC6265 4.1.2.3. The Domain Attribute says:
   * For example, if the value of the Domain attribute ...
```

[↑ Back to docs](cookie_c_docs.md)

### `Reject`

```
{
  /* Reject all bytes \x01 - \x1f (*except* \x09, TAB) + \x7f */
  static const char badoctets[] = {
```

[↑ Back to docs](cookie_c_docs.md)

### `Remove`

```
 *
 * Remove expired cookies from the hash by inspecting the expires timestamp on
 * each cookie in the hash, freeing and deleting any where the times...
```

[↑ Back to docs](cookie_c_docs.md)

### `Replaced`

```
          "expire %" CURL_FORMAT_CURL_OFF_T,
          replace_old?"Replaced":"Added", co->name, co->value,
          co->domain, co->path, co->expire...
```

[↑ Back to docs](cookie_c_docs.md)

### `Return`

```
/*
 * Return the top-level domain, for optimal hashing.
 */
```

[↑ Back to docs](cookie_c_docs.md)

### `Returns`

```
 *
 * Returns NULL on out of memory or invalid cookie. This is suboptimal,
 * as they should be treated separately.
```

[↑ Back to docs](cookie_c_docs.md)


## S

### `SENDING`

```

SENDING COOKIE INFORMATION
==========================
```

[↑ Back to docs](cookie_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `STDIN`

```
 * called before any cookies are set. File may be NULL in which case only the
 * struct is initialized. Is file is "-" then STDIN is read.
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `STRING_COOKIEJAR`

```

  if(data->set.str[STRING_COOKIEJAR]) {
    Curl_share_lock(data, CURL_LOCK_DATA_COOKIE, CURL_LOCK_ACCESS_SINGLE);
```

[↑ Back to docs](cookie_c_docs.md)

### `Session`

```
    Set-cookie:
    Session_Key@6791a9e0-901a-11d0-a1c8-9b012c88aa77=none;expires=Monday,
    13-Jun-1988 03:04:55 GMT; domain=.fidelity.com; path=/; ...
```

[↑ Back to docs](cookie_c_docs.md)

### `Session_Key`

```
    Set-cookie:
    Session_Key@6791a9e0-901a-11d0-a1c8-9b012c88aa77=none;expires=Monday,
    13-Jun-1988 03:04:55 GMT; domain=.fidelity.com; path=/; ...
```

[↑ Back to docs](cookie_c_docs.md)

### `Set`

```

        The 'lineptr' parameter is a full "Set-cookie:" line as
        received from a server.
```

[↑ Back to docs](cookie_c_docs.md)

### `Skip`

```

          /* Skip leading whitespace from the value */
          while(vlen && ISBLANK(*valuep)) {
```

[↑ Back to docs](cookie_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cookie_c_docs.md)

### `Specify`

```
 *
 * Writes all internally known cookies to the specified file. Specify
 * "-" as filename to write to stdout.
```

[↑ Back to docs](cookie_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cookie_c_docs.md)

### `Strip`

```

          /* Strip off trailing whitespace from the value */
          while(vlen && ISBLANK(valuep[vlen-1]))
```

[↑ Back to docs](cookie_c_docs.md)

### `Suffix`

```
  /*
   * Check if the domain is a Public Suffix and if yes, ignore the cookie. We
   * must also check that the data handle is not NULL since the psl...
```

[↑ Back to docs](cookie_c_docs.md)


## T

### `TAB`

```
{
  /* Reject all bytes \x01 - \x1f (*except* \x09, TAB) + \x7f */
  static const char badoctets[] = {
```

[↑ Back to docs](cookie_c_docs.md)

### `TLD`

```
           * Without PSL we do not know when the incoming cookie is set on a
           * TLD or otherwise "protected" suffix. To reduce risk, we requ...
```

[↑ Back to docs](cookie_c_docs.md)

### `TRUE`

```
  if(hostname_len == cookie_domain_len)
    return TRUE;
  if('.' == *(hostname + hostname_len - cookie_domain_len - 1))
```

[↑ Back to docs](cookie_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cookie_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cookie_c_docs.md)


## U

### `URL`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_COOKIES)

```

[↑ Back to docs](cookie_c_docs.md)

### `USE_LIBPSL`

```

#ifndef USE_LIBPSL
/* Make sure domain contains a dot or is localhost. */
```

[↑ Back to docs](cookie_c_docs.md)

### `Use`

```
        /*
         * Use strstore() below to properly deal with received cookie
         * headers that have the same string property set more than o...
```

[↑ Back to docs](cookie_c_docs.md)


## W

### `WARNING`

```
        if(!fp)
          infof(data, "WARNING: failed to open cookie file \"%s\"", file);
        else
```

[↑ Back to docs](cookie_c_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cookie_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cookie_c_docs.md)

### `Without`

```
          /*
           * Without PSL we do not know when the incoming cookie is set on a
           * TLD or otherwise "protected" suffix. To reduce ...
```

[↑ Back to docs](cookie_c_docs.md)

### `Writes`

```
 *
 * Writes all internally known cookies to the specified file. Specify
 * "-" as filename to write to stdout.
```

[↑ Back to docs](cookie_c_docs.md)


## X

### `XSS`

```
    /*
     * IE introduced HTTP-only cookies to prevent XSS attacks. Cookies marked
     * with httpOnly after the domain name are not accessible fro...
```

[↑ Back to docs](cookie_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cookie_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
