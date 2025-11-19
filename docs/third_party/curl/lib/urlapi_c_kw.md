# Keywords Index: urlapi.c

**Source:** `third_party/curl/lib/urlapi.c`
**Total Keywords:** 500

---


## A

### `AF_INET`

```
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake value
...
```

[↑ Back to docs](urlapi_c_docs.md)

### `AF_INET6`

```
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake value
...
```

[↑ Back to docs](urlapi_c_docs.md)

### `ALPHA`

```
#endif
  if(ISALPHA(url[0]))
    for(i = 1; i < MAX_SCHEME_LEN; ++i) {
```

[↑ Back to docs](urlapi_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](urlapi_c_docs.md)

### `API`

```
      /* this unconditional rejection of control bytes is documented
         API behavior */
      CURLcode res = Curl_urldecode(*part, 0, &decoded, ...
```

[↑ Back to docs](urlapi_c_docs.md)

### `According`

```
      /*
       * According to RFC 8089, a file: URL can be reliably dereferenced if:
       *
```

[↑ Back to docs](urlapi_c_docs.md)

### `Add`

```
       *
       * Additionally, there is an exception for URLs with a Windows drive
       * letter in the authority (which was accidentally omitted f...
```

[↑ Back to docs](urlapi_c_docs.md)

### `Additionally`

```
       *
       * Additionally, there is an exception for URLs with a Windows drive
       * letter in the authority (which was accidentally omitted f...
```

[↑ Back to docs](urlapi_c_docs.md)

### `Allow`

```
    /*
     * Allow a new URL to replace the existing (if any) contents.
     *
```

[↑ Back to docs](urlapi_c_docs.md)

### `Append`

```
       *  o it is an UNC String transformed to an URI (Windows only, RFC 8089
       *    Appendix E.3).
       *
```

[↑ Back to docs](urlapi_c_docs.md)

### `Appendix`

```
       *  o it is an UNC String transformed to an URI (Windows only, RFC 8089
       *    Appendix E.3).
       *
```

[↑ Back to docs](urlapi_c_docs.md)

### `absolute`

```
/*
 * Returns the length of the scheme if the given URL is absolute (as opposed
 * to relative). Stores the scheme in the buffer if TRUE and 'buf' is
```

[↑ Back to docs](urlapi_c_docs.md)

### `accepted`

```
       STARTS_WITH_URL_DRIVE_PREFIX(path)) {
      /* File drive letters are only accepted in MSDOS/Windows */
      result = CURLUE_BAD_FILE_URL;
```

[↑ Back to docs](urlapi_c_docs.md)

### `accidentally`

```
       * Additionally, there is an exception for URLs with a Windows drive
       * letter in the authority (which was accidentally omitted from RFC 8...
```

[↑ Back to docs](urlapi_c_docs.md)

### `according`

```
/* urlencode_str() writes data into an output dynbuf and URL-encodes the
 * spaces in the source URL accordingly.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `accordingly`

```
/* urlencode_str() writes data into an output dynbuf and URL-encodes the
 * spaces in the source URL accordingly.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `act`

```
/*
 * Decide whether a character in a URL must be escaped.
 */
```

[↑ Back to docs](urlapi_c_docs.md)

### `actually`

```
    if(urllen <= 6) {
      /* file:/ is not enough to actually be a complete file: URL */
      result = CURLUE_BAD_FILE_URL;
```

[↑ Back to docs](urlapi_c_docs.md)

### `adaptation`

```

    /* Browser behavior adaptation. If there is a colon with no digits after,
       just cut off the name there which makes us ignore the colon and ...
```

[↑ Back to docs](urlapi_c_docs.md)

### `add`

```
/*
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake val...
```

[↑ Back to docs](urlapi_c_docs.md)

### `addamperand`

```
      size_t querylen = u->query ? strlen(u->query) : 0;
      bool addamperand = querylen && (u->query[querylen -1] != '&');
      if(querylen) {
```

[↑ Back to docs](urlapi_c_docs.md)

### `address`

```
/*
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake val...
```

[↑ Back to docs](urlapi_c_docs.md)

### `addresses`

```
/*
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake val...
```

[↑ Back to docs](urlapi_c_docs.md)

### `after`

```

      /* Check if there is any slash after the hostname, and if so, remember
         that position instead */
```

[↑ Back to docs](urlapi_c_docs.md)

### `all`

```

  /* MSDOS/Windows style drive prefix, optionally with
   * a '|' instead of ':', followed by a slash or NUL */
```

[↑ Back to docs](urlapi_c_docs.md)

### `allocated`

```
 *
 * Zero for success and 'out' set to an allocated dedotdotified string.
 */
```

[↑ Back to docs](urlapi_c_docs.md)

### `allochost`

```
    char *port = u->port;
    char *allochost = NULL;
    bool show_fragment =
```

[↑ Back to docs](urlapi_c_docs.md)

### `allow`

```
    if(!ISDIGIT(*c))
      /* most importantly this does not allow a leading plus or minus */
      return HOST_NAME;
```

[↑ Back to docs](urlapi_c_docs.md)

### `allowed`

```

          /* the hostname, NetBIOS computer name, can not contain disallowed
             chars, and the delimiting slash character must be appended ...
```

[↑ Back to docs](urlapi_c_docs.md)

### `already`

```
 * The function handles a query part ('?' + stuff) appended but it expects
 * that fragments ('#' + stuff) have already been cut off.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `always`

```
  if(buf)
    buf[0] = 0; /* always leave a defined value in buf */
#ifdef _WIN32
```

[↑ Back to docs](urlapi_c_docs.md)

### `amount`

```

      /* now deal with one "./" or any amount of "../" in the newurl
         and act accordingly */
```

[↑ Back to docs](urlapi_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](urlapi_c_docs.md)

### `any`

```
 * Concatenate a relative URL to a base URL making it absolute.
 * URL-encodes any spaces.
 * The returned pointer must be freed by the caller unless ...
```

[↑ Back to docs](urlapi_c_docs.md)

### `append`

```
  /***
   TRY to append this new path to the old URL
   to the right of the host part. Oh crap, this is doomed to cause
```

[↑ Back to docs](urlapi_c_docs.md)

### `appended`

```
 *
 * The function handles a query part ('?' + stuff) appended but it expects
 * that fragments ('#' + stuff) have already been cut off.
```

[↑ Back to docs](urlapi_c_docs.md)

### `appendquery`

```
  bool leadingslash = FALSE;
  bool appendquery = FALSE;
  bool equalsencode = FALSE;
```

[↑ Back to docs](urlapi_c_docs.md)

### `apply`

```

    /* apply the relative part to create a new URL
     * and replace the existing one with it. */
```

[↑ Back to docs](urlapi_c_docs.md)

### `aprintf`

```
    free(u->port);
    u->port = aprintf("%ld", port);
    if(!u->port)
```

[↑ Back to docs](urlapi_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](urlapi_c_docs.md)

### `ask`

```
    if(!ptr && (flags & CURLU_DEFAULT_PORT) && u->scheme) {
      /* there is no stored port number, but asked to deliver
         a default one for t...
```

[↑ Back to docs](urlapi_c_docs.md)

### `asked`

```
    if(!ptr && (flags & CURLU_DEFAULT_PORT) && u->scheme) {
      /* there is no stored port number, but asked to deliver
         a default one for t...
```

[↑ Back to docs](urlapi_c_docs.md)

### `asks`

```
    if(!ptr && u->fragment_present && flags & CURLU_GET_EMPTY)
      /* there was a blank fragment and the user asks for it */
      ptr = "";
```

[↑ Back to docs](urlapi_c_docs.md)

### `assume`

```

  /* At this point, we assume all the other special cases have been taken
   * care of, so the host is at most
```

[↑ Back to docs](urlapi_c_docs.md)

### `assumes`

```

/* this assumes 'hostname' now starts with [ */
static CURLUcode ipv6_parse(struct Curl_URL *u, char *hostname,
```

[↑ Back to docs](urlapi_c_docs.md)

### `auth`

```

static CURLUcode parse_authority(struct Curl_URL *u,
                                 const char *auth, size_t authlen,
```

[↑ Back to docs](urlapi_c_docs.md)

### `authlen`

```
static CURLUcode parse_authority(struct Curl_URL *u,
                                 const char *auth, size_t authlen,
                              ...
```

[↑ Back to docs](urlapi_c_docs.md)

### `authority`

```

static CURLUcode parse_authority(struct Curl_URL *u,
                                 const char *auth, size_t authlen,
```

[↑ Back to docs](urlapi_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](urlapi_c_docs.md)


## B

### `BIT`

```
  unsigned short portnum; /* the numerical version (if 'port' is set) */
  BIT(query_present);    /* to support blank */
  BIT(fragment_present); /* t...
```

[↑ Back to docs](urlapi_c_docs.md)

### `Bad`

```
  default:
    uc = CURLUE_BAD_HOSTNAME; /* Bad IPv4 address even */
    break;
```

[↑ Back to docs](urlapi_c_docs.md)

### `Browser`

```

    /* Browser behavior adaptation. If there is a colon with no digits after,
       just cut off the name there which makes us ignore the colon and ...
```

[↑ Back to docs](urlapi_c_docs.md)

### `bad`

```
      if(pathsep) {
        /* When people use badly formatted URLs, such as
           "http://www.example.com?dir=/home/daniel" we must not use the ...
```

[↑ Back to docs](urlapi_c_docs.md)

### `badbytes`

```
{
  static const char badbytes[]={
    /* */ 0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07,
```

[↑ Back to docs](urlapi_c_docs.md)

### `badly`

```
      if(pathsep) {
        /* When people use badly formatted URLs, such as
           "http://www.example.com?dir=/home/daniel" we must not use the ...
```

[↑ Back to docs](urlapi_c_docs.md)

### `base`

```
/*
 * Concatenate a relative URL to a base URL making it absolute.
 * URL-encodes any spaces.
```

[↑ Back to docs](urlapi_c_docs.md)

### `based`

```
        const char *hostname = Curl_dyn_ptr(&host);
        /* legacy curl-style guess based on hostname */
        if(checkprefix("ftp.", hostname))
```

[↑ Back to docs](urlapi_c_docs.md)

### `bases`

```
/*
 * Handle partial IPv4 numerical addresses and different bases, like
 * '16843009', '0x7f', '0x7f.1' '0177.1.1.1' etc.
```

[↑ Back to docs](urlapi_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](urlapi_c_docs.md)

### `been`

```

  /* At this point, we assume all the other special cases have been taken
   * care of, so the host is at most
```

[↑ Back to docs](urlapi_c_docs.md)

### `before`

```
           "http://www.example.com?dir=/home/daniel" we must not use the first
           slash, if there is a ?-letter before it! */
        char *se...
```

[↑ Back to docs](urlapi_c_docs.md)

### `begins`

```
    if(*input == '.') {
      /*  A. If the input buffer begins with a prefix of "../" or "./", then
          remove that prefix from the input buffe...
```

[↑ Back to docs](urlapi_c_docs.md)

### `behavior`

```

    /* Browser behavior adaptation. If there is a colon with no digits after,
       just cut off the name there which makes us ignore the colon and ...
```

[↑ Back to docs](urlapi_c_docs.md)

### `believe`

```
       * letter in the authority (which was accidentally omitted from RFC 8089
       * Appendix E, but believe me, it was meant to be there. --MK)
  ...
```

[↑ Back to docs](urlapi_c_docs.md)

### `big`

```
 * If the given input string is syntactically wrong IPv4 or any part for
 * example is too big, this function returns HOST_NAME.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `binary`

```
  {
    char dest[16]; /* fits a binary IPv6 address */
    char norm[MAX_IPADR_LEN];
```

[↑ Back to docs](urlapi_c_docs.md)

### `bits`

```
#if SIZEOF_LONG > 4
    /* a value larger than 32 bits */
    if(l > UINT_MAX)
```

[↑ Back to docs](urlapi_c_docs.md)

### `blank`

```
  unsigned short portnum; /* the numerical version (if 'port' is set) */
  BIT(query_present);    /* to support blank */
  BIT(fragment_present); /* t...
```

[↑ Back to docs](urlapi_c_docs.md)

### `bool`

```
static CURLUcode urlencode_str(struct dynbuf *o, const char *url,
                               size_t len, bool relative,
                          ...
```

[↑ Back to docs](urlapi_c_docs.md)

### `both`

```
    /* Do not allow Windows drive letters when not in Windows.
     * This catches both "file:/c:" and "file:c:" */
    if(('/' == path[0] && STARTS_W...
```

[↑ Back to docs](urlapi_c_docs.md)

### `bracket`

```
  /*
   * Find the end of an IPv6 address on the ']' ending bracket.
   */
```

[↑ Back to docs](urlapi_c_docs.md)

### `break`

```
      else {
        break;
      }
```

[↑ Back to docs](urlapi_c_docs.md)

### `brevity`

```
       *
       * For brevity, we only consider URLs with empty, "localhost", or
       * "127.0.0.1" hostnames as local, otherwise as an UNC String.
```

[↑ Back to docs](urlapi_c_docs.md)

### `buf`

```
static const char hexdigits[] = "0123456789abcdef";
/* urlencode_str() writes data into an output dynbuf and URL-encodes the
 * spaces in the source U...
```

[↑ Back to docs](urlapi_c_docs.md)

### `buffer`

```
 * Returns the length of the scheme if the given URL is absolute (as opposed
 * to relative). Stores the scheme in the buffer if TRUE and 'buf' is
 * ...
```

[↑ Back to docs](urlapi_c_docs.md)

### `buflen`

```
 * to relative). Stores the scheme in the buffer if TRUE and 'buf' is
 * non-NULL. The buflen must be larger than MAX_SCHEME_LEN if buf is set.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `builds`

```
  DEBUGASSERT(!buf || (buflen > MAX_SCHEME_LEN));
  (void)buflen; /* only used in debug-builds */
  if(buf)
```

[↑ Back to docs](urlapi_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](urlapi_c_docs.md)

### `byte`

```

/* scan for byte values <= 31, 127 and sometimes space */
static CURLUcode junkscan(const char *url, size_t *urllen, unsigned int flags)
```

[↑ Back to docs](urlapi_c_docs.md)

### `bytes`

```
{
  static const char badbytes[]={
    /* */ 0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07,
```

[↑ Back to docs](urlapi_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLE_OK`

```
  const char *useurl = relurl;
  CURLcode result = CURLE_OK;
  CURLUcode uc;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(uc)
    return (uc == CURLUE_TOO_LARGE) ? CURLE_TOO_LARGE : CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLE_TOO_LARGE`

```
/* convert CURLcode to CURLUcode */
#define cc2cu(x) ((x) == CURLE_TOO_LARGE ? CURLUE_TOO_LARGE :   \
                  CURLUE_OUT_OF_MEMORY)
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLU`

```

/* Internal representation of CURLU. Point to URL-encoded strings. */
struct Curl_URL {
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_BAD_FILE_URL`

```
      /* file:/ is not enough to actually be a complete file: URL */
      result = CURLUE_BAD_FILE_URL;
      goto fail;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_BAD_HANDLE`

```
  if(!u)
    return CURLUE_BAD_HANDLE;
  if(!part)
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_BAD_HOSTNAME`

```
      /* hostname with bad content */
      return CURLUE_BAD_HOSTNAME;
  }
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_BAD_IPV6`

```
    if(!portptr)
      return CURLUE_BAD_IPV6;
    portptr++;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_BAD_LOGIN`

```
  if(ccode) {
    result = CURLUE_BAD_LOGIN;
    goto out;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_BAD_PARTPOINTER`

```
  if(!part)
    return CURLUE_BAD_PARTPOINTER;
  *part = NULL;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_BAD_PORT_NUMBER`

```
      if(*portptr != ':')
        return CURLUE_BAD_PORT_NUMBER;
    }
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_BAD_SCHEME`

```
      if(!(flags & (CURLU_DEFAULT_SCHEME|CURLU_GUESS_SCHEME))) {
        result = CURLUE_BAD_SCHEME;
        goto fail;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_BAD_SLASHES`

```
        /* less than one or more than three slashes */
        result = CURLUE_BAD_SLASHES;
        goto fail;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_LACKS_IDN`

```
#ifndef USE_IDN
          return CURLUE_LACKS_IDN;
#else
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_MALFORMED_INPUT`

```
    /* excessive input length */
    return CURLUE_MALFORMED_INPUT;

```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_NO_FRAGMENT`

```
    ptr = u->fragment;
    ifmissing = CURLUE_NO_FRAGMENT;
    if(!ptr && u->fragment_present && flags & CURLU_GET_EMPTY)
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_NO_HOST`

```
  if(!hlen)
    return CURLUE_NO_HOST;
  else if(hostname[0] == '[')
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_NO_OPTIONS`

```
    ptr = u->options;
    ifmissing = CURLUE_NO_OPTIONS;
    break;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_NO_PASSWORD`

```
    ptr = u->password;
    ifmissing = CURLUE_NO_PASSWORD;
    break;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_NO_PORT`

```
    ptr = u->port;
    ifmissing = CURLUE_NO_PORT;
    urldecode = FALSE; /* never for port */
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_NO_QUERY`

```
    ptr = u->query;
    ifmissing = CURLUE_NO_QUERY;
    plusdecode = urldecode;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_NO_SCHEME`

```
    ptr = u->scheme;
    ifmissing = CURLUE_NO_SCHEME;
    urldecode = FALSE; /* never for schemes */
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_NO_USER`

```
    ptr = u->user;
    ifmissing = CURLUE_NO_USER;
    break;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_NO_ZONEID`

```
    ptr = u->zoneid;
    ifmissing = CURLUE_NO_ZONEID;
    break;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_OK`

```

  return CURLUE_OK;
}
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_OUT_OF_MEMORY`

```
#define cc2cu(x) ((x) == CURLE_TOO_LARGE ? CURLUE_TOO_LARGE :   \
                  CURLUE_OUT_OF_MEMORY)
/*
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_TOO_LARGE`

```
/* convert CURLcode to CURLUcode */
#define cc2cu(x) ((x) == CURLE_TOO_LARGE ? CURLUE_TOO_LARGE :   \
                  CURLUE_OUT_OF_MEMORY)
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_UNKNOWN_PART`

```
  const char *ptr;
  CURLUcode ifmissing = CURLUE_UNKNOWN_PART;
  char portbuf[7];
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_UNSUPPORTED_SCHEME`

```
         !(flags & CURLU_NON_SUPPORT_SCHEME)) {
        result = CURLUE_UNSUPPORTED_SCHEME;
        goto fail;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_URLDECODE`

```
        *part = NULL;
        return CURLUE_URLDECODE;
      }
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUE_USER_NOT_ALLOWED`

```
      /* Option DISALLOW_USER is set and URL contains username. */
      result = CURLUE_USER_NOT_ALLOWED;
      goto out;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUPART_FRAGMENT`

```
    break;
  case CURLUPART_FRAGMENT:
    ptr = u->fragment;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUPART_HOST`

```
    break;
  case CURLUPART_HOST:
    ptr = u->host;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUPART_OPTIONS`

```
    break;
  case CURLUPART_OPTIONS:
    ptr = u->options;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUPART_PASSWORD`

```
    break;
  case CURLUPART_PASSWORD:
    ptr = u->password;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUPART_PATH`

```
    break;
  case CURLUPART_PATH:
    ptr = u->path;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUPART_PORT`

```
    break;
  case CURLUPART_PORT:
    ptr = u->port;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUPART_QUERY`

```
    break;
  case CURLUPART_QUERY:
    ptr = u->query;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUPART_SCHEME`

```
  switch(what) {
  case CURLUPART_SCHEME:
    ptr = u->scheme;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUPART_URL`

```
    break;
  case CURLUPART_URL: {
    char *url;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUPART_USER`

```
    break;
  case CURLUPART_USER:
    ptr = u->user;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUPART_ZONEID`

```
    break;
  case CURLUPART_ZONEID:
    ptr = u->zoneid;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUPart`

```

CURLUcode curl_url_get(const CURLU *u, CURLUPart what,
                       char **part, unsigned int flags)
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLU_ALLOW_SPACE`

```
  if((nfine != n) ||
     (!(flags & CURLU_ALLOW_SPACE) && strchr(url, ' ')))
    return CURLUE_MALFORMED_INPUT;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLU_APPENDQUERY`

```
    plusencode = urlencode;
    appendquery = (flags & CURLU_APPENDQUERY)?1:0;
    equalsencode = appendquery;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLU_DEFAULT_PORT`

```
    urldecode = FALSE; /* never for port */
    if(!ptr && (flags & CURLU_DEFAULT_PORT) && u->scheme) {
      /* there is no stored port number, but a...
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLU_DEFAULT_SCHEME`

```
                                   flags & (CURLU_GUESS_SCHEME|
                                            CURLU_DEFAULT_SCHEME));

```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLU_DISALLOW_USER`

```
  if(userp) {
    if(flags & CURLU_DISALLOW_USER) {
      /* Option DISALLOW_USER is set and URL contains username. */
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLU_GET_EMPTY`

```
    plusdecode = urldecode;
    if(ptr && !ptr[0] && !(flags & CURLU_GET_EMPTY))
      /* there was a blank query and the user do not ask for it */
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLU_GUESS_SCHEME`

```
  schemelen = Curl_is_absolute_url(url, schemebuf, sizeof(schemebuf),
                                   flags & (CURLU_GUESS_SCHEME|
                ...
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLU_NON_SUPPORT_SCHEME`

```
      if(!Curl_get_scheme_handler(schemep) &&
         !(flags & CURLU_NON_SUPPORT_SCHEME)) {
        result = CURLUE_UNSUPPORTED_SCHEME;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLU_NO_AUTHORITY`

```
    }
    else if(flags & CURLU_NO_AUTHORITY) {
      /* allowed to be empty. */
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLU_NO_DEFAULT_PORT`

```
      if(h && (h->defport == u->portnum) &&
         (flags & CURLU_NO_DEFAULT_PORT))
        ptr = NULL;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLU_NO_GUESS_SCHEME`

```
    urldecode = FALSE; /* never for schemes */
    if((flags & CURLU_NO_GUESS_SCHEME) && u->guessed_scheme)
      return CURLUE_NO_SCHEME;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLU_PATH_AS_IS`

```

    if(!(flags & CURLU_PATH_AS_IS)) {
      /* remove ../ and ./ sequences according to RFC3986 */
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLU_PUNY2IDN`

```
    punycode = (flags & CURLU_PUNYCODE)?1:0;
    depunyfy = (flags & CURLU_PUNY2IDN)?1:0;
    break;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLU_PUNYCODE`

```
    ifmissing = CURLUE_NO_HOST;
    punycode = (flags & CURLU_PUNYCODE)?1:0;
    depunyfy = (flags & CURLU_PUNY2IDN)?1:0;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLU_URLDECODE`

```
  char portbuf[7];
  bool urldecode = (flags & CURLU_URLDECODE)?1:0;
  bool urlencode = (flags & CURLU_URLENCODE)?1:0;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLU_URLENCODE`

```
      /* skip the leading '#' in the copy but include the terminating null */
      if(flags & CURLU_URLENCODE) {
        struct dynbuf enc;
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLUcode`

```

/* convert CURLcode to CURLUcode */
#define cc2cu(x) ((x) == CURLE_TOO_LARGE ? CURLUE_TOO_LARGE :   \
```

[↑ Back to docs](urlapi_c_docs.md)

### `CURL_MAX_INPUT_LENGTH`

```

  Curl_dyn_init(&newest, CURL_MAX_INPUT_LENGTH);

```

[↑ Back to docs](urlapi_c_docs.md)

### `CURLcode`

```

/* convert CURLcode to CURLUcode */
#define cc2cu(x) ((x) == CURLE_TOO_LARGE ? CURLUE_TOO_LARGE :   \
```

[↑ Back to docs](urlapi_c_docs.md)

### `Check`

```

      /* Check if there is any slash after the hostname, and if so, remember
         that position instead */
```

[↑ Back to docs](urlapi_c_docs.md)

### `Chrome`

```
       just cut off the name there which makes us ignore the colon and just
       use the default port. Firefox, Chrome and Safari all do that.

```

[↑ Back to docs](urlapi_c_docs.md)

### `Concatenate`

```
/*
 * Concatenate a relative URL to a base URL making it absolute.
 * URL-encodes any spaces.
```

[↑ Back to docs](urlapi_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_URL`

```
/* Internal representation of CURLU. Point to URL-encoded strings. */
struct Curl_URL {
  char *scheme;
```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_dyn_add`

```
    if(iptr < host_sep) {
      result = Curl_dyn_addn(o, iptr, 1);
      if(result)
```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_dyn_addf`

```

    result = Curl_dyn_addf(host, "%u.%u.%u.%u",
                           (unsigned int)(parts[0] >> 24),
```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_dyn_addn`

```
    if(iptr < host_sep) {
      result = Curl_dyn_addn(o, iptr, 1);
      if(result)
```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_dyn_free`

```
  if(result)
    Curl_dyn_free(&host);
  else {
```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_dyn_init`

```

  Curl_dyn_init(&newest, CURL_MAX_INPUT_LENGTH);

```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_dyn_len`

```

  if(!Curl_dyn_len(host))
    return CURLUE_NO_HOST;
```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_dyn_ptr`

```

  *newurl = Curl_dyn_ptr(&newest);
  return CURLE_OK;
```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_dyn_reset`

```
  case 0: /* a -- 32 bits */
    Curl_dyn_reset(host);

```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_dyn_setlen`

```
    */
    Curl_dyn_setlen(host, keep);
    portptr++;
```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_get_scheme_handler`

```
  if(u->scheme)
    h = Curl_get_scheme_handler(u->scheme);

```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_handler`

```
  char *optionsp = NULL;
  const struct Curl_handler *h = NULL;

```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_idn_decode`

```
#else
          CURLcode result = Curl_idn_decode(u->host, &allochost);
          if(result)
```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_idn_encode`

```
#else
          CURLcode result = Curl_idn_encode(u->host, &allochost);
          if(result)
```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_inet_ntop`

```
    /* check if it can be done shorter */
    if(Curl_inet_ntop(AF_INET6, dest, norm, sizeof(norm)) &&
       (strlen(norm) < hlen)) {
```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_inet_pton`

```
    hostname[hlen] = 0; /* end the address there */
    if(1 != Curl_inet_pton(AF_INET6, hostname, dest))
      return CURLUE_BAD_IPV6;
```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_is_ASCII_name`

```
      else if(punycode) {
        if(!Curl_is_ASCII_name(u->host)) {
#ifndef USE_IDN
```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_is_absolute_url`

```
 */
size_t Curl_is_absolute_url(const char *url, char *buf, size_t buflen,
                            bool guess_scheme)
```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_memdup0`

```
      else {
        u->fragment = Curl_memdup0(fragment + 1, fraglen - 1);
        if(!u->fragment) {
```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_parse_login_details`

```
     options if the handler says we should. Note that 'h' might be NULL! */
  ccode = Curl_parse_login_details(login, ptr - login - 1,
               ...
```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_parse_port`

```

UNITTEST CURLUcode Curl_parse_port(struct Curl_URL *u, struct dynbuf *host,
                                   bool has_scheme)
```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_raw_tolower`

```
           (ISUPPER(p[1]) || ISUPPER(p[2]))) {
          p[1] = Curl_raw_tolower(p[1]);
          p[2] = Curl_raw_tolower(p[2]);
```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_safefree`

```
    if(storep && *storep) {
      Curl_safefree(*storep);
    }
```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_strntolower`

```
    if(buf) {
      Curl_strntolower(buf, url, i);
      buf[i] = 0;
```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_url_set_authority`

```
/* used for HTTP/2 server push */
CURLUcode Curl_url_set_authority(CURLU *u, const char *authority)
{
```

[↑ Back to docs](urlapi_c_docs.md)

### `Curl_urldecode`

```
    char *decoded;
    CURLcode result = Curl_urldecode(hostname, 0, &decoded, &dlen,
                                     REJECT_CTRL);
```

[↑ Back to docs](urlapi_c_docs.md)

### `caller`

```
 * URL-encodes any spaces.
 * The returned pointer must be freed by the caller unless NULL
 * (returns NULL on out of memory).
```

[↑ Back to docs](urlapi_c_docs.md)

### `calloc`

```
{
  return calloc(1, sizeof(struct Curl_URL));
}
```

[↑ Back to docs](urlapi_c_docs.md)

### `can`

```

/* scan for byte values <= 31, 127 and sometimes space */
static CURLUcode junkscan(const char *url, size_t *urllen, unsigned int flags)
```

[↑ Back to docs](urlapi_c_docs.md)

### `cannot`

```
    if('/' == path[0] && STARTS_WITH_URL_DRIVE_PREFIX(&path[1])) {
      /* This cannot be done with strcpy, as the memory chunks overlap! */
      pa...
```

[↑ Back to docs](urlapi_c_docs.md)

### `care`

```
  /* At this point, we assume all the other special cases have been taken
   * care of, so the host is at most
   *
```

[↑ Back to docs](urlapi_c_docs.md)

### `case`

```
#include "urlapi-int.h"
#include "strcase.h"
#include "url.h"
```

[↑ Back to docs](urlapi_c_docs.md)

### `cases`

```
/*
 * Find the separator at the end of the hostname, or the '?' in cases like
 * http://www.example.com?id=2380
```

[↑ Back to docs](urlapi_c_docs.md)

### `catches`

```
    /* Do not allow Windows drive letters when not in Windows.
     * This catches both "file:/c:" and "file:c:" */
    if(('/' == path[0] && STARTS_W...
```

[↑ Back to docs](urlapi_c_docs.md)

### `cause`

```
   TRY to append this new path to the old URL
   to the right of the host part. Oh crap, this is doomed to cause
   problems in the future...
```

[↑ Back to docs](urlapi_c_docs.md)

### `cc2cu`

```
/* convert CURLcode to CURLUcode */
#define cc2cu(x) ((x) == CURLE_TOO_LARGE ? CURLUE_TOO_LARGE :   \
                  CURLUE_OUT_OF_MEMORY)
```

[↑ Back to docs](urlapi_c_docs.md)

### `ccode`

```
  CURLUcode result = CURLUE_OK;
  CURLcode ccode;
  char *userp = NULL;
```

[↑ Back to docs](urlapi_c_docs.md)

### `char`

```
struct Curl_URL {
  char *scheme;
  char *user;
```

[↑ Back to docs](urlapi_c_docs.md)

### `character`

```
/*
 * Decide whether a character in a URL must be escaped.
 */
```

[↑ Back to docs](urlapi_c_docs.md)

### `characters`

```
          the output buffer, including the initial "/" character (if any) and
          any subsequent characters up to, but not including, the next "...
```

[↑ Back to docs](urlapi_c_docs.md)

### `chars`

```
          /* the hostname, NetBIOS computer name, can not contain disallowed
             chars, and the delimiting slash character must be appended t...
```

[↑ Back to docs](urlapi_c_docs.md)

### `check`

```
           formatted URL, such as "http://www.example.com?id=2380" which does
           not use a slash separator as it is supposed to, we need to ch...
```

[↑ Back to docs](urlapi_c_docs.md)

### `checkprefix`

```
           "127.0.0.1" to be valid */
        if(checkprefix("localhost/", ptr) ||
           checkprefix("127.0.0.1/", ptr)) {
```

[↑ Back to docs](urlapi_c_docs.md)

### `chunks`

```
    if('/' == path[0] && STARTS_WITH_URL_DRIVE_PREFIX(&path[1])) {
      /* This cannot be done with strcpy, as the memory chunks overlap! */
      pa...
```

[↑ Back to docs](urlapi_c_docs.md)

### `clear`

```
  else {
    /* clear path */
    const char *schemep = NULL;
```

[↑ Back to docs](urlapi_c_docs.md)

### `clears`

```
  if(!part) {
    /* setting a part to NULL clears it */
    switch(what) {
```

[↑ Back to docs](urlapi_c_docs.md)

### `clen`

```
 */
UNITTEST int dedotdotify(const char *input, size_t clen, char **outp);
UNITTEST int dedotdotify(const char *input, size_t clen, char **outp)
```

[↑ Back to docs](urlapi_c_docs.md)

### `code`

```

/* scheme is not URL encoded, the longest libcurl supported ones are... */
#define MAX_SCHEME_LEN 40
```

[↑ Back to docs](urlapi_c_docs.md)

### `colon`

```
  if(i && (url[i] == ':') && ((url[i + 1] == '/') || !guess_scheme)) {
    /* If this does not guess scheme, the scheme always ends with the colon so
...
```

[↑ Back to docs](urlapi_c_docs.md)

### `com`

```
 * Find the separator at the end of the hostname, or the '?' in cases like
 * http://www.example.com?id=2380
 */
```

[↑ Back to docs](urlapi_c_docs.md)

### `complete`

```
      /*  B. if the input buffer begins with a prefix of "/./" or "/.", where
          "."  is a complete path segment, then replace that prefix with...
```

[↑ Back to docs](urlapi_c_docs.md)

### `component`

```

    /* Extra handling URLs with an authority component (i.e. that start with
     * "file://")
```

[↑ Back to docs](urlapi_c_docs.md)

### `computer`

```

          /* the hostname, NetBIOS computer name, can not contain disallowed
             chars, and the delimiting slash character must be appended ...
```

[↑ Back to docs](urlapi_c_docs.md)

### `concat_url`

```
 */
static CURLcode concat_url(char *base, const char *relurl, char **newurl)
{
```

[↑ Back to docs](urlapi_c_docs.md)

### `consider`

```
       *
       * For brevity, we only consider URLs with empty, "localhost", or
       * "127.0.0.1" hostnames as local, otherwise as an UNC String.
```

[↑ Back to docs](urlapi_c_docs.md)

### `consists`

```
      }
      /*  D. if the input buffer consists only of "." or "..", then remove
          that from the input buffer; otherwise, */
```

[↑ Back to docs](urlapi_c_docs.md)

### `const`

```
 */
static const char *find_host_sep(const char *url)
{
```

[↑ Back to docs](urlapi_c_docs.md)

### `contain`

```
    if(flags & CURLU_DISALLOW_USER) {
      /* Option DISALLOW_USER is set and URL contains username. */
      result = CURLUE_USER_NOT_ALLOWED;
```

[↑ Back to docs](urlapi_c_docs.md)

### `contains`

```
    if(flags & CURLU_DISALLOW_USER) {
      /* Option DISALLOW_USER is set and URL contains username. */
      result = CURLUE_USER_NOT_ALLOWED;
```

[↑ Back to docs](urlapi_c_docs.md)

### `content`

```
    if(hlen != len)
      /* hostname with bad content */
      return CURLUE_BAD_HOSTNAME;
```

[↑ Back to docs](urlapi_c_docs.md)

### `contents`

```
    /*
     * Allow a new URL to replace the existing (if any) contents.
     *
```

[↑ Back to docs](urlapi_c_docs.md)

### `continue`

```
        return cc2cu(result);
      continue;
    }
```

[↑ Back to docs](urlapi_c_docs.md)

### `control`

```
      size_t dlen;
      /* this unconditional rejection of control bytes is documented
         API behavior */
```

[↑ Back to docs](urlapi_c_docs.md)

### `convert`

```

/* convert CURLcode to CURLUcode */
#define cc2cu(x) ((x) == CURLE_TOO_LARGE ? CURLUE_TOO_LARGE :   \
```

[↑ Back to docs](urlapi_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](urlapi_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `could`

```
    /* If this does not guess scheme, the scheme always ends with the colon so
       that this also detects data: URLs etc. In guessing mode, data: c...
```

[↑ Back to docs](urlapi_c_docs.md)

### `crap`

```
   TRY to append this new path to the old URL
   to the right of the host part. Oh crap, this is doomed to cause
   problems in the future...
```

[↑ Back to docs](urlapi_c_docs.md)

### `create`

```

    /* apply the relative part to create a new URL
     * and replace the existing one with it. */
```

[↑ Back to docs](urlapi_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `curl_ctype`

```
#include "escape.h"
#include "curl_ctype.h"
#include "inet_pton.h"
```

[↑ Back to docs](urlapi_c_docs.md)

### `curl_easy_escape`

```
      else if(urlencode) {
        allochost = curl_easy_escape(NULL, u->host, 0);
        if(!allochost)
```

[↑ Back to docs](urlapi_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](urlapi_c_docs.md)

### `curl_memrchr`

```
#include "idn.h"
#include "curl_memrchr.h"

```

[↑ Back to docs](urlapi_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](urlapi_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](urlapi_c_docs.md)

### `curl_url`

```
 */
CURLU *curl_url(void)
{
```

[↑ Back to docs](urlapi_c_docs.md)

### `curl_url_cleanup`

```

void curl_url_cleanup(CURLU *u)
{
```

[↑ Back to docs](urlapi_c_docs.md)

### `curl_url_dup`

```

CURLU *curl_url_dup(const CURLU *in)
{
```

[↑ Back to docs](urlapi_c_docs.md)

### `curl_url_get`

```

CURLUcode curl_url_get(const CURLU *u, CURLUPart what,
                       char **part, unsigned int flags)
```

[↑ Back to docs](urlapi_c_docs.md)

### `curl_url_set`

```

CURLUcode curl_url_set(CURLU *u, CURLUPart what,
                       const char *part, unsigned int flags)
```

[↑ Back to docs](urlapi_c_docs.md)

### `current`

```
       a fragment (starts with '#') we append the new one at the end of the
       current URL */
    if((useurl[0] != '?') && (useurl[0] != '#')) {
```

[↑ Back to docs](urlapi_c_docs.md)

### `cut`

```
    /* First we need to find out if there is a ?-letter in the URL,
       and cut it and the right-side of that off */
    pathsep = strchr(protsep, ...
```

[↑ Back to docs](urlapi_c_docs.md)


## D

### `DEBUGASSERT`

```
  size_t i = 0;
  DEBUGASSERT(!buf || (buflen > MAX_SCHEME_LEN));
  (void)buflen; /* only used in debug-builds */
```

[↑ Back to docs](urlapi_c_docs.md)

### `DEFAULT_SCHEME`

```

#define DEFAULT_SCHEME "https"

```

[↑ Back to docs](urlapi_c_docs.md)

### `DIGIT`

```
        /* RFC 3986 3.1 explains:
           scheme      = ALPHA *( ALPHA / DIGIT / "+" / "-" / "." )
        */
```

[↑ Back to docs](urlapi_c_docs.md)

### `DISALLOW_USER`

```
  if(userp) {
    if(flags & CURLU_DISALLOW_USER) {
      /* Option DISALLOW_USER is set and URL contains username. */
```

[↑ Back to docs](urlapi_c_docs.md)

### `DUP`

```

#define DUP(dest, src, name)                    \
  do {                                          \
```

[↑ Back to docs](urlapi_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `Decide`

```
/*
 * Decide whether a character in a URL must be escaped.
 */
```

[↑ Back to docs](urlapi_c_docs.md)

### `Dot`

```
/*
 * "Remove Dot Segments"
 * https://datatracker.ietf.org/doc/html/rfc3986#section-5.2.4
```

[↑ Back to docs](urlapi_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `data`

```

#include "urldata.h"
#include "urlapi-int.h"
```

[↑ Back to docs](urlapi_c_docs.md)

### `datatracker`

```
 * "Remove Dot Segments"
 * https://datatracker.ietf.org/doc/html/rfc3986#section-5.2.4
 */
```

[↑ Back to docs](urlapi_c_docs.md)

### `deal`

```

      /* now deal with one "./" or any amount of "../" in the newurl
         and act accordingly */
```

[↑ Back to docs](urlapi_c_docs.md)

### `debug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](urlapi_c_docs.md)

### `decimal`

```
    errno = 0;
    port = strtoul(portptr, &rest, 10);  /* Port number must be decimal */

```

[↑ Back to docs](urlapi_c_docs.md)

### `decode`

```

/* if necessary, replace the host content with a URL decoded version */
static CURLUcode urldecode_host(struct dynbuf *host)
```

[↑ Back to docs](urlapi_c_docs.md)

### `decoded`

```

/* if necessary, replace the host content with a URL decoded version */
static CURLUcode urldecode_host(struct dynbuf *host)
```

[↑ Back to docs](urlapi_c_docs.md)

### `dedot`

```
/*
 * dedotdotify()
 * @unittest: 1395
```

[↑ Back to docs](urlapi_c_docs.md)

### `dedotdotified`

```
 *
 * Zero for success and 'out' set to an allocated dedotdotified string.
 */
```

[↑ Back to docs](urlapi_c_docs.md)

### `dedotdotify`

```
/*
 * dedotdotify()
 * @unittest: 1395
```

[↑ Back to docs](urlapi_c_docs.md)

### `default`

```
       just cut off the name there which makes us ignore the colon and just
       use the default port. Firefox, Chrome and Safari all do that.

```

[↑ Back to docs](urlapi_c_docs.md)

### `define`

```
  /* MSDOS/Windows style drive prefix, eg c: in c:foo */
#define STARTS_WITH_DRIVE_PREFIX(str) \
  ((('a' <= str[0] && str[0] <= 'z') || \
```

[↑ Back to docs](urlapi_c_docs.md)

### `defined`

```
 */
#if !defined(USE_IPV6) && !defined(AF_INET6)
#define AF_INET6 (AF_INET + 1)
```

[↑ Back to docs](urlapi_c_docs.md)

### `defport`

```
      if(h) {
        msnprintf(portbuf, sizeof(portbuf), "%u", h->defport);
        ptr = portbuf;
```

[↑ Back to docs](urlapi_c_docs.md)

### `delimiting`

```
          /* the hostname, NetBIOS computer name, can not contain disallowed
             chars, and the delimiting slash character must be appended t...
```

[↑ Back to docs](urlapi_c_docs.md)

### `deliver`

```
    if(!ptr && (flags & CURLU_DEFAULT_PORT) && u->scheme) {
      /* there is no stored port number, but asked to deliver
         a default one for t...
```

[↑ Back to docs](urlapi_c_docs.md)

### `depunyfy`

```
  bool punycode = FALSE;
  bool depunyfy = FALSE;
  bool plusdecode = FALSE;
```

[↑ Back to docs](urlapi_c_docs.md)

### `dereferenced`

```
      /*
       * According to RFC 8089, a file: URL can be reliably dereferenced if:
       *
```

[↑ Back to docs](urlapi_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](urlapi_c_docs.md)

### `dest`

```
 *
 * Note that this function destroys the 'base' string.
 */
```

[↑ Back to docs](urlapi_c_docs.md)

### `destroys`

```
 *
 * Note that this function destroys the 'base' string.
 */
```

[↑ Back to docs](urlapi_c_docs.md)

### `details`

```
 *
 * Parse the login details (username, password and options) from the URL and
 * strip them out of the hostname
```

[↑ Back to docs](urlapi_c_docs.md)

### `detects`

```
    /* If this does not guess scheme, the scheme always ends with the colon so
       that this also detects data: URLs etc. In guessing mode, data: c...
```

[↑ Back to docs](urlapi_c_docs.md)

### `dict`

```
          schemep = "ftp";
        else if(checkprefix("dict.", hostname))
          schemep = "dict";
```

[↑ Back to docs](urlapi_c_docs.md)

### `different`

```
/*
 * Handle partial IPv4 numerical addresses and different bases, like
 * '16843009', '0x7f', '0x7f.1' '0177.1.1.1' etc.
```

[↑ Back to docs](urlapi_c_docs.md)

### `digits`

```

static const char hexdigits[] = "0123456789abcdef";
/* urlencode_str() writes data into an output dynbuf and URL-encodes the
```

[↑ Back to docs](urlapi_c_docs.md)

### `dir`

```
        /* When people use badly formatted URLs, such as
           "http://www.example.com?dir=/home/daniel" we must not use the first
           sla...
```

[↑ Back to docs](urlapi_c_docs.md)

### `disabled`

```
/*
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake val...
```

[↑ Back to docs](urlapi_c_docs.md)

### `disallowed`

```

          /* the hostname, NetBIOS computer name, can not contain disallowed
             chars, and the delimiting slash character must be appended ...
```

[↑ Back to docs](urlapi_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](urlapi_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](urlapi_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](urlapi_c_docs.md)

### `ditch`

```
#else
    /* If the path starts with a slash and a drive letter, ditch the slash */
    if('/' == path[0] && STARTS_WITH_URL_DRIVE_PREFIX(&path[1])) {
```

[↑ Back to docs](urlapi_c_docs.md)

### `dlen`

```
    /* encoded */
    size_t dlen;
    char *decoded;
```

[↑ Back to docs](urlapi_c_docs.md)

### `doc`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `documented`

```
      size_t dlen;
      /* this unconditional rejection of control bytes is documented
         API behavior */
```

[↑ Back to docs](urlapi_c_docs.md)

### `does`

```
  if(i && (url[i] == ':') && ((url[i + 1] == '/') || !guess_scheme)) {
    /* If this does not guess scheme, the scheme always ends with the colon so
...
```

[↑ Back to docs](urlapi_c_docs.md)

### `done`

```

    /* check if it can be done shorter */
    if(Curl_inet_ntop(AF_INET6, dest, norm, sizeof(norm)) &&
```

[↑ Back to docs](urlapi_c_docs.md)

### `doomed`

```
   TRY to append this new path to the old URL
   to the right of the host part. Oh crap, this is doomed to cause
   problems in the future...
```

[↑ Back to docs](urlapi_c_docs.md)

### `dot`

```
/*
 * dedotdotify()
 * @unittest: 1395
```

[↑ Back to docs](urlapi_c_docs.md)

### `dotdot`

```
/*
 * dedotdotify()
 * @unittest: 1395
```

[↑ Back to docs](urlapi_c_docs.md)

### `drive`

```

  /* MSDOS/Windows style drive prefix, eg c: in c:foo */
#define STARTS_WITH_DRIVE_PREFIX(str) \
```

[↑ Back to docs](urlapi_c_docs.md)

### `dynbuf`

```
static const char hexdigits[] = "0123456789abcdef";
/* urlencode_str() writes data into an output dynbuf and URL-encodes the
 * spaces in the source U...
```

[↑ Back to docs](urlapi_c_docs.md)


## E

### `Extra`

```

    /* Extra handling URLs with an authority component (i.e. that start with
     * "file://")
```

[↑ Back to docs](urlapi_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `else`

```
    sep = url;
  else
    sep += 2;
```

[↑ Back to docs](urlapi_c_docs.md)

### `embedded`

```
   *
   * We need somewhere to put the embedded details, so do that first.
   */
```

[↑ Back to docs](urlapi_c_docs.md)

### `empty`

```
       *
       * For brevity, we only consider URLs with empty, "localhost", or
       * "127.0.0.1" hostnames as local, otherwise as an UNC String.
```

[↑ Back to docs](urlapi_c_docs.md)

### `enc`

```

/* scheme is not URL encoded, the longest libcurl supported ones are... */
#define MAX_SCHEME_LEN 40
```

[↑ Back to docs](urlapi_c_docs.md)

### `encoded`

```

/* scheme is not URL encoded, the longest libcurl supported ones are... */
#define MAX_SCHEME_LEN 40
```

[↑ Back to docs](urlapi_c_docs.md)

### `encodes`

```
static const char hexdigits[] = "0123456789abcdef";
/* urlencode_str() writes data into an output dynbuf and URL-encodes the
 * spaces in the source U...
```

[↑ Back to docs](urlapi_c_docs.md)

### `encoding`

```
 *
 * URL encoding should be skipped for hostnames, otherwise IDN resolution
 * will fail.
```

[↑ Back to docs](urlapi_c_docs.md)

### `end`

```
#define AF_INET6 (AF_INET + 1)
#endif

```

[↑ Back to docs](urlapi_c_docs.md)

### `endif`

```
#define AF_INET6 (AF_INET + 1)
#endif

```

[↑ Back to docs](urlapi_c_docs.md)

### `ending`

```
  /*
   * Find the end of an IPv6 address on the ']' ending bracket.
   */
```

[↑ Back to docs](urlapi_c_docs.md)

### `endp`

```
  while(!done) {
    char *endp = NULL;
    unsigned long l;
```

[↑ Back to docs](urlapi_c_docs.md)

### `ends`

```
  if(i && (url[i] == ':') && ((url[i + 1] == '/') || !guess_scheme)) {
    /* If this does not guess scheme, the scheme always ends with the colon so
...
```

[↑ Back to docs](urlapi_c_docs.md)

### `enforce`

```
    urlskipslash = TRUE;
    leadingslash = TRUE; /* enforce */
    storep = &u->path;
```

[↑ Back to docs](urlapi_c_docs.md)

### `enough`

```
    if(urllen <= 6) {
      /* file:/ is not enough to actually be a complete file: URL */
      result = CURLUE_BAD_FILE_URL;
```

[↑ Back to docs](urlapi_c_docs.md)

### `equals`

```
  bool appendquery = FALSE;
  bool equalsencode = FALSE;
  size_t nalloc;
```

[↑ Back to docs](urlapi_c_docs.md)

### `equalsencode`

```
  bool appendquery = FALSE;
  bool equalsencode = FALSE;
  size_t nalloc;
```

[↑ Back to docs](urlapi_c_docs.md)

### `err`

```

    errno = 0;
    port = strtoul(portptr, &rest, 10);  /* Port number must be decimal */
```

[↑ Back to docs](urlapi_c_docs.md)

### `errno`

```

    errno = 0;
    port = strtoul(portptr, &rest, 10);  /* Port number must be decimal */
```

[↑ Back to docs](urlapi_c_docs.md)

### `error`

```
          if(result)
            /* this is the most likely error */
            return (result == CURLE_OUT_OF_MEMORY) ?
```

[↑ Back to docs](urlapi_c_docs.md)

### `escape`

```
#include "url.h"
#include "escape.h"
#include "curl_ctype.h"
```

[↑ Back to docs](urlapi_c_docs.md)

### `escaped`

```
/*
 * Decide whether a character in a URL must be escaped.
 */
```

[↑ Back to docs](urlapi_c_docs.md)

### `etc`

```
    /* If this does not guess scheme, the scheme always ends with the colon so
       that this also detects data: URLs etc. In guessing mode, data: c...
```

[↑ Back to docs](urlapi_c_docs.md)

### `even`

```
  default:
    uc = CURLUE_BAD_HOSTNAME; /* Bad IPv4 address even */
    break;
```

[↑ Back to docs](urlapi_c_docs.md)

### `everything`

```
/*
 * Parse the URL and, if successful, replace everything in the Curl_URL struct.
 */
```

[↑ Back to docs](urlapi_c_docs.md)

### `everywhere`

```
 * sure we have _some_ value for AF_INET6 without polluting our fake value
 * everywhere.
 */
```

[↑ Back to docs](urlapi_c_docs.md)

### `example`

```
 * Find the separator at the end of the hostname, or the '?' in cases like
 * http://www.example.com?id=2380
 */
```

[↑ Back to docs](urlapi_c_docs.md)

### `exception`

```
       *
       * Additionally, there is an exception for URLs with a Windows drive
       * letter in the authority (which was accidentally omitted f...
```

[↑ Back to docs](urlapi_c_docs.md)

### `excessive`

```
  if(n > CURL_MAX_INPUT_LENGTH)
    /* excessive input length */
    return CURLUE_MALFORMED_INPUT;
```

[↑ Back to docs](urlapi_c_docs.md)

### `existing`

```
    /*
     * Allow a new URL to replace the existing (if any) contents.
     *
```

[↑ Back to docs](urlapi_c_docs.md)

### `expected`

```
#else
          /* Invalid file://hostname/, expected localhost or 127.0.0.1 or
             none */
```

[↑ Back to docs](urlapi_c_docs.md)

### `expects`

```
 *
 * The function handles a query part ('?' + stuff) appended but it expects
 * that fragments ('#' + stuff) have already been cut off.
```

[↑ Back to docs](urlapi_c_docs.md)

### `explains`

```
      if(s && (ISALNUM(s) || (s == '+') || (s == '-') || (s == '.') )) {
        /* RFC 3986 3.1 explains:
           scheme      = ALPHA *( ALPHA / D...
```

[↑ Back to docs](urlapi_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `extract`

```

  /* We will now try to extract the
   * possible login information in a string like:
```

[↑ Back to docs](urlapi_c_docs.md)


## F

### `FALSE`

```
    if(*iptr == '?')
      left = FALSE;

```

[↑ Back to docs](urlapi_c_docs.md)

### `FQDN`

```
       *
       *  o the hostname is a FQDN that resolves to this machine, or
       *
```

[↑ Back to docs](urlapi_c_docs.md)

### `File`

```
       STARTS_WITH_URL_DRIVE_PREFIX(path)) {
      /* File drive letters are only accepted in MSDOS/Windows */
      result = CURLUE_BAD_FILE_URL;
```

[↑ Back to docs](urlapi_c_docs.md)

### `Find`

```
/*
 * Find the separator at the end of the hostname, or the '?' in cases like
 * http://www.example.com?id=2380
```

[↑ Back to docs](urlapi_c_docs.md)

### `Firefox`

```
       just cut off the name there which makes us ignore the colon and just
       use the default port. Firefox, Chrome and Safari all do that.

```

[↑ Back to docs](urlapi_c_docs.md)

### `First`

```

    /* First we need to find out if there is a ?-letter in the URL,
       and cut it and the right-side of that off */
```

[↑ Back to docs](urlapi_c_docs.md)

### `For`

```
       *
       * For brevity, we only consider URLs with empty, "localhost", or
       * "127.0.0.1" hostnames as local, otherwise as an UNC String.
```

[↑ Back to docs](urlapi_c_docs.md)

### `fail`

```
 * URL encoding should be skipped for hostnames, otherwise IDN resolution
 * will fail.
 */
```

[↑ Back to docs](urlapi_c_docs.md)

### `fake`

```
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake value
...
```

[↑ Back to docs](urlapi_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](urlapi_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](urlapi_c_docs.md)

### `find`

```
 */
static const char *find_host_sep(const char *url)
{
```

[↑ Back to docs](urlapi_c_docs.md)

### `find_host_sep`

```
 */
static const char *find_host_sep(const char *url)
{
```

[↑ Back to docs](urlapi_c_docs.md)

### `fine`

```
  /* MSDOS/Windows style drive prefix, eg c: in c:foo */
#define STARTS_WITH_DRIVE_PREFIX(str) \
  ((('a' <= str[0] && str[0] <= 'z') || \
```

[↑ Back to docs](urlapi_c_docs.md)

### `first`

```
    else {
      /* cut off the original URL from the first slash, or deal with URLs
         without slash */
```

[↑ Back to docs](urlapi_c_docs.md)

### `fits`

```
  {
    char dest[16]; /* fits a binary IPv6 address */
    char norm[MAX_IPADR_LEN];
```

[↑ Back to docs](urlapi_c_docs.md)

### `flags`

```
/* scan for byte values <= 31, 127 and sometimes space */
static CURLUcode junkscan(const char *url, size_t *urllen, unsigned int flags)
{
```

[↑ Back to docs](urlapi_c_docs.md)

### `followed`

```
  /* MSDOS/Windows style drive prefix, optionally with
   * a '|' instead of ':', followed by a slash or NUL */
#define STARTS_WITH_URL_DRIVE_PREFIX(s...
```

[↑ Back to docs](urlapi_c_docs.md)

### `foo`

```

  /* MSDOS/Windows style drive prefix, eg c: in c:foo */
#define STARTS_WITH_DRIVE_PREFIX(str) \
```

[↑ Back to docs](urlapi_c_docs.md)

### `for`

```
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake value
...
```

[↑ Back to docs](urlapi_c_docs.md)

### `formatted`

```
      if(pathsep) {
        /* When people use badly formatted URLs, such as
           "http://www.example.com?dir=/home/daniel" we must not use the ...
```

[↑ Back to docs](urlapi_c_docs.md)

### `fraglen`

```
  CURLUcode result = CURLUE_OK;
  size_t fraglen = 0;
  struct dynbuf host;
```

[↑ Back to docs](urlapi_c_docs.md)

### `fragment`

```
  char *query;
  char *fragment;
  unsigned short portnum; /* the numerical version (if 'port' is set) */
```

[↑ Back to docs](urlapi_c_docs.md)

### `fragment_present`

```
  BIT(query_present);    /* to support blank */
  BIT(fragment_present); /* to support blank */
  BIT(guessed_scheme);   /* when a URL without scheme ...
```

[↑ Back to docs](urlapi_c_docs.md)

### `fragments`

```
 * The function handles a query part ('?' + stuff) appended but it expects
 * that fragments ('#' + stuff) have already been cut off.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `free`

```

static void free_urlhandle(struct Curl_URL *u)
{
```

[↑ Back to docs](urlapi_c_docs.md)

### `free_urlhandle`

```

static void free_urlhandle(struct Curl_URL *u)
{
```

[↑ Back to docs](urlapi_c_docs.md)

### `freed`

```
 * URL-encodes any spaces.
 * The returned pointer must be freed by the caller unless NULL
 * (returns NULL on out of memory).
```

[↑ Back to docs](urlapi_c_docs.md)

### `from`

```

  for(iptr = (unsigned char *)url;    /* read from here */
      len; iptr++, len--) {
```

[↑ Back to docs](urlapi_c_docs.md)

### `ftp`

```
   * possible login information in a string like:
   * ftp://user:password@ftp.my.site:8021/README */
  ptr++;
```

[↑ Back to docs](urlapi_c_docs.md)

### `function`

```
 *
 * Note that this function destroys the 'base' string.
 */
```

[↑ Back to docs](urlapi_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `future`

```
   to the right of the host part. Oh crap, this is doomed to cause
   problems in the future...
  */
```

[↑ Back to docs](urlapi_c_docs.md)


## G

### `generate`

```
    u->portnum = (unsigned short) port;
    /* generate a new port number string to get rid of leading zeroes etc */
    free(u->port);
```

[↑ Back to docs](urlapi_c_docs.md)

### `get`

```

  /* if this is a known scheme, get some details */
  if(u->scheme)
```

[↑ Back to docs](urlapi_c_docs.md)

### `gets`

```
 *
 * This function gets a null-terminated path with dot and dotdot sequences
 * passed in and strips them off according to the rules in RFC 3986 sect...
```

[↑ Back to docs](urlapi_c_docs.md)

### `given`

```
/*
 * Returns the length of the scheme if the given URL is absolute (as opposed
 * to relative). Stores the scheme in the buffer if TRUE and 'buf' is
```

[↑ Back to docs](urlapi_c_docs.md)

### `good`

```
      if(errno || (port > 0xffff) || *endp)
        /* weirdly provided number, not good! */
        return CURLUE_BAD_PORT_NUMBER;
```

[↑ Back to docs](urlapi_c_docs.md)

### `got`

```
  else {
    /* We got a new absolute path for this server */

```

[↑ Back to docs](urlapi_c_docs.md)

### `goto`

```
  if(!ptr)
    goto out;

```

[↑ Back to docs](urlapi_c_docs.md)

### `guess`

```
  BIT(fragment_present); /* to support blank */
  BIT(guessed_scheme);   /* when a URL without scheme is parsed */
};
```

[↑ Back to docs](urlapi_c_docs.md)

### `guess_scheme`

```
 *
 * If 'guess_scheme' is TRUE, it means the URL might be provided without
 * scheme.
```

[↑ Back to docs](urlapi_c_docs.md)

### `guessed_scheme`

```
  BIT(fragment_present); /* to support blank */
  BIT(guessed_scheme);   /* when a URL without scheme is parsed */
};
```

[↑ Back to docs](urlapi_c_docs.md)

### `guessing`

```
    /* If this does not guess scheme, the scheme always ends with the colon so
       that this also detects data: URLs etc. In guessing mode, data: c...
```

[↑ Back to docs](urlapi_c_docs.md)


## H

### `HOST_ERROR`

```

#define HOST_ERROR   -1 /* out of memory */

```

[↑ Back to docs](urlapi_c_docs.md)

### `HOST_IPV4`

```
#define HOST_NAME    1
#define HOST_IPV4    2
#define HOST_IPV6    3
```

[↑ Back to docs](urlapi_c_docs.md)

### `HOST_IPV6`

```
#define HOST_IPV4    2
#define HOST_IPV6    3

```

[↑ Back to docs](urlapi_c_docs.md)

### `HOST_NAME`

```
 * If the given input string is syntactically wrong IPv4 or any part for
 * example is too big, this function returns HOST_NAME.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `HTTP`

```

/* used for HTTP/2 server push */
CURLUcode Curl_url_set_authority(CURLU *u, const char *authority)
```

[↑ Back to docs](urlapi_c_docs.md)

### `Handle`

```
/*
 * Handle partial IPv4 numerical addresses and different bases, like
 * '16843009', '0x7f', '0x7f.1' '0177.1.1.1' etc.
```

[↑ Back to docs](urlapi_c_docs.md)

### `handle`

```

static void free_urlhandle(struct Curl_URL *u)
{
```

[↑ Back to docs](urlapi_c_docs.md)

### `handler`

```
  char *optionsp = NULL;
  const struct Curl_handler *h = NULL;

```

[↑ Back to docs](urlapi_c_docs.md)

### `handles`

```
 *
 * The function handles a query part ('?' + stuff) appended but it expects
 * that fragments ('#' + stuff) have already been cut off.
```

[↑ Back to docs](urlapi_c_docs.md)

### `handling`

```

    /* Extra handling URLs with an authority component (i.e. that start with
     * "file://")
```

[↑ Back to docs](urlapi_c_docs.md)

### `has`

```
UNITTEST CURLUcode Curl_parse_port(struct Curl_URL *u, struct dynbuf *host,
                                   bool has_scheme)
{
```

[↑ Back to docs](urlapi_c_docs.md)

### `has_scheme`

```
UNITTEST CURLUcode Curl_parse_port(struct Curl_URL *u, struct dynbuf *host,
                                   bool has_scheme)
{
```

[↑ Back to docs](urlapi_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](urlapi_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `here`

```
 * sure we have _some_ value for AF_INET6 without polluting our fake value
 * everywhere.
 */
```

[↑ Back to docs](urlapi_c_docs.md)

### `hexdigits`

```

static const char hexdigits[] = "0123456789abcdef";
/* urlencode_str() writes data into an output dynbuf and URL-encodes the
```

[↑ Back to docs](urlapi_c_docs.md)

### `hlen`

```
static CURLUcode ipv6_parse(struct Curl_URL *u, char *hostname,
                            size_t hlen) /* length of hostname */
{
```

[↑ Back to docs](urlapi_c_docs.md)

### `hold`

```

    /* path has been allocated large enough to hold this */
    path = (char *)&url[5];
```

[↑ Back to docs](urlapi_c_docs.md)

### `home`

```
        /* When people use badly formatted URLs, such as
           "http://www.example.com?dir=/home/daniel" we must not use the first
           sla...
```

[↑ Back to docs](urlapi_c_docs.md)

### `host`

```
  char *options; /* IMAP only? */
  char *host;
  char *zoneid; /* for numerical IPv6 addresses */
```

[↑ Back to docs](urlapi_c_docs.md)

### `host_changed`

```
  char *pathsep;
  bool host_changed = FALSE;
  const char *useurl = relurl;
```

[↑ Back to docs](urlapi_c_docs.md)

### `host_sep`

```
 */
static const char *find_host_sep(const char *url)
{
```

[↑ Back to docs](urlapi_c_docs.md)

### `hostlen`

```
    const char *hostp;
    size_t hostlen;

```

[↑ Back to docs](urlapi_c_docs.md)

### `hostname`

```
/*
 * Find the separator at the end of the hostname, or the '?' in cases like
 * http://www.example.com?id=2380
```

[↑ Back to docs](urlapi_c_docs.md)

### `hostname_check`

```

static CURLUcode hostname_check(struct Curl_URL *u, char *hostname,
                                size_t hlen) /* length of hostname */
```

[↑ Back to docs](urlapi_c_docs.md)

### `hostnames`

```
 *
 * URL encoding should be skipped for hostnames, otherwise IDN resolution
 * will fail.
```

[↑ Back to docs](urlapi_c_docs.md)

### `hostp`

```
    const char *schemep = NULL;
    const char *hostp;
    size_t hostlen;
```

[↑ Back to docs](urlapi_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](urlapi_c_docs.md)


## I

### `IDN`

```
 *
 * URL encoding should be skipped for hostnames, otherwise IDN resolution
 * will fail.
```

[↑ Back to docs](urlapi_c_docs.md)

### `IMAP`

```
  char *password;
  char *options; /* IMAP only? */
  char *host;
```

[↑ Back to docs](urlapi_c_docs.md)

### `IPv4`

```
/*
 * Handle partial IPv4 numerical addresses and different bases, like
 * '16843009', '0x7f', '0x7f.1' '0177.1.1.1' etc.
```

[↑ Back to docs](urlapi_c_docs.md)

### `IPv6`

```
/*
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake val...
```

[↑ Back to docs](urlapi_c_docs.md)

### `ISALNUM`

```
      char s = url[i];
      if(s && (ISALNUM(s) || (s == '+') || (s == '-') || (s == '.') )) {
        /* RFC 3986 3.1 explains:
```

[↑ Back to docs](urlapi_c_docs.md)

### `ISALPHA`

```
#endif
  if(ISALPHA(url[0]))
    for(i = 1; i < MAX_SCHEME_LEN; ++i) {
```

[↑ Back to docs](urlapi_c_docs.md)

### `ISCNTRL`

```
 */
#define urlchar_needs_escaping(c) (!(ISCNTRL(c) || ISSPACE(c) || ISGRAPH(c)))

```

[↑ Back to docs](urlapi_c_docs.md)

### `ISDIGIT`

```

    if(!ISDIGIT(*portptr))
      return CURLUE_BAD_PORT_NUMBER;
```

[↑ Back to docs](urlapi_c_docs.md)

### `ISGRAPH`

```
 */
#define urlchar_needs_escaping(c) (!(ISCNTRL(c) || ISSPACE(c) || ISGRAPH(c)))

```

[↑ Back to docs](urlapi_c_docs.md)

### `ISSPACE`

```
 */
#define urlchar_needs_escaping(c) (!(ISCNTRL(c) || ISSPACE(c) || ISGRAPH(c)))

```

[↑ Back to docs](urlapi_c_docs.md)

### `ISUNRESERVED`

```
        }
        else if(ISUNRESERVED(*i) ||
                ((*i == '/') && urlskipslash) ||
```

[↑ Back to docs](urlapi_c_docs.md)

### `ISUPPER`

```
        if((*p == '%') && ISXDIGIT(p[1]) && ISXDIGIT(p[2]) &&
           (ISUPPER(p[1]) || ISUPPER(p[2]))) {
          p[1] = Curl_raw_tolower(p[1]);
```

[↑ Back to docs](urlapi_c_docs.md)

### `ISXDIGIT`

```
        /* make sure percent encoded are lower case */
        if((*p == '%') && ISXDIGIT(p[1]) && ISXDIGIT(p[2]) &&
           (ISUPPER(p[1]) || ISUP...
```

[↑ Back to docs](urlapi_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `Internal`

```

/* Internal representation of CURLU. Point to URL-encoded strings. */
struct Curl_URL {
```

[↑ Back to docs](urlapi_c_docs.md)

### `Invalid`

```
#else
          /* Invalid file://hostname/, expected localhost or 127.0.0.1 or
             none */
```

[↑ Back to docs](urlapi_c_docs.md)

### `idn`

```
#include "strdup.h"
#include "idn.h"
#include "curl_memrchr.h"
```

[↑ Back to docs](urlapi_c_docs.md)

### `ietf`

```
 * "Remove Dot Segments"
 * https://datatracker.ietf.org/doc/html/rfc3986#section-5.2.4
 */
```

[↑ Back to docs](urlapi_c_docs.md)

### `ifdef`

```
    buf[0] = 0; /* always leave a defined value in buf */
#ifdef _WIN32
  if(guess_scheme && STARTS_WITH_DRIVE_PREFIX(url))
```

[↑ Back to docs](urlapi_c_docs.md)

### `ifmissing`

```
  const char *ptr;
  CURLUcode ifmissing = CURLUE_UNKNOWN_PART;
  char portbuf[7];
```

[↑ Back to docs](urlapi_c_docs.md)

### `ifndef`

```
        if(!Curl_is_ASCII_name(u->host)) {
#ifndef USE_IDN
          return CURLUE_LACKS_IDN;
```

[↑ Back to docs](urlapi_c_docs.md)

### `ignore`

```
    /* Browser behavior adaptation. If there is a colon with no digits after,
       just cut off the name there which makes us ignore the colon and j...
```

[↑ Back to docs](urlapi_c_docs.md)

### `imap`

```
          schemep = "ldap";
        else if(checkprefix("imap.", hostname))
          schemep = "imap";
```

[↑ Back to docs](urlapi_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `importantly`

```
    if(!ISDIGIT(*c))
      /* most importantly this does not allow a leading plus or minus */
      return HOST_NAME;
```

[↑ Back to docs](urlapi_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](urlapi_c_docs.md)

### `includes`

```
      if(ptr[0] != '/' && !STARTS_WITH_URL_DRIVE_PREFIX(ptr)) {
        /* the URL includes a hostname, it must match "localhost" or
           "127.0...
```

[↑ Back to docs](urlapi_c_docs.md)

### `including`

```
      /*  E. move the first path segment in the input buffer to the end of
          the output buffer, including the initial "/" character (if any) a...
```

[↑ Back to docs](urlapi_c_docs.md)

### `inet_ntop`

```
#include "inet_pton.h"
#include "inet_ntop.h"
#include "strdup.h"
```

[↑ Back to docs](urlapi_c_docs.md)

### `inet_pton`

```
#include "curl_ctype.h"
#include "inet_pton.h"
#include "inet_ntop.h"
```

[↑ Back to docs](urlapi_c_docs.md)

### `information`

```
  /* We will now try to extract the
   * possible login information in a string like:
   * ftp://user:password@ftp.my.site:8021/README */
```

[↑ Back to docs](urlapi_c_docs.md)

### `inhibit`

```
    else if(ptr && u->scheme) {
      /* there is a stored port number, but ask to inhibit if
         it matches the default one for the scheme */
```

[↑ Back to docs](urlapi_c_docs.md)

### `initial`

```
      /*  E. move the first path segment in the input buffer to the end of
          the output buffer, including the initial "/" character (if any) a...
```

[↑ Back to docs](urlapi_c_docs.md)

### `input`

```
  if(n > CURL_MAX_INPUT_LENGTH)
    /* excessive input length */
    return CURLUE_MALFORMED_INPUT;
```

[↑ Back to docs](urlapi_c_docs.md)

### `inputs`

```

  *out = 0; /* null-terminates, for inputs like "./" */
  outptr = out;
```

[↑ Back to docs](urlapi_c_docs.md)

### `insensitively`

```
       *
       *  o the hostname matches "localhost" (case-insensitively), or
       *
```

[↑ Back to docs](urlapi_c_docs.md)

### `insert`

```
        return CURLUE_OUT_OF_MEMORY;
      hostname[len] = ']'; /* insert end bracket */
      hostname[len + 1] = 0; /* terminate the hostname */
```

[↑ Back to docs](urlapi_c_docs.md)

### `instead`

```
  /* MSDOS/Windows style drive prefix, optionally with
   * a '|' instead of ':', followed by a slash or NUL */
#define STARTS_WITH_URL_DRIVE_PREFIX(s...
```

[↑ Back to docs](urlapi_c_docs.md)

### `int`

```
#include "urldata.h"
#include "urlapi-int.h"
#include "strcase.h"
```

[↑ Back to docs](urlapi_c_docs.md)

### `integers`

```
 * Output the "normalized" version of that input string in plain quad decimal
 * integers.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `into`

```
static const char hexdigits[] = "0123456789abcdef";
/* urlencode_str() writes data into an output dynbuf and URL-encodes the
 * spaces in the source U...
```

[↑ Back to docs](urlapi_c_docs.md)

### `iptr`

```
  bool left = !query;
  const unsigned char *iptr;
  const unsigned char *host_sep = (const unsigned char *) url;
```

[↑ Back to docs](urlapi_c_docs.md)

### `ipv4_normalize`

```

static int ipv4_normalize(struct dynbuf *host)
{
```

[↑ Back to docs](urlapi_c_docs.md)

### `ipv6_parse`

```
/* this assumes 'hostname' now starts with [ */
static CURLUcode ipv6_parse(struct Curl_URL *u, char *hostname,
                            size_t hle...
```

[↑ Back to docs](urlapi_c_docs.md)

### `its`

```

static const char hexdigits[] = "0123456789abcdef";
/* urlencode_str() writes data into an output dynbuf and URL-encodes the
```

[↑ Back to docs](urlapi_c_docs.md)


## J

### `junkscan`

```
/* scan for byte values <= 31, 127 and sometimes space */
static CURLUcode junkscan(const char *url, size_t *urllen, unsigned int flags)
{
```

[↑ Back to docs](urlapi_c_docs.md)

### `just`

```
    /* we have a relative path to append to the last slash if there is one
       available, or the new URL is just a query string (starts with a '?')...
```

[↑ Back to docs](urlapi_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](urlapi_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](urlapi_c_docs.md)


## M

### `MAX_IPADR_LEN`

```
    char dest[16]; /* fits a binary IPv6 address */
    char norm[MAX_IPADR_LEN];
    hostname[hlen] = 0; /* end the address there */
```

[↑ Back to docs](urlapi_c_docs.md)

### `MAX_SCHEME_LEN`

```
/* scheme is not URL encoded, the longest libcurl supported ones are... */
#define MAX_SCHEME_LEN 40

```

[↑ Back to docs](urlapi_c_docs.md)

### `MSDOS`

```

  /* MSDOS/Windows style drive prefix, eg c: in c:foo */
#define STARTS_WITH_DRIVE_PREFIX(str) \
```

[↑ Back to docs](urlapi_c_docs.md)


## N

### `NUL`

```
  /* MSDOS/Windows style drive prefix, optionally with
   * a '|' instead of ':', followed by a slash or NUL */
#define STARTS_WITH_URL_DRIVE_PREFIX(s...
```

[↑ Back to docs](urlapi_c_docs.md)

### `NULL`

```
 * to relative). Stores the scheme in the buffer if TRUE and 'buf' is
 * non-NULL. The buflen must be larger than MAX_SCHEME_LEN if buf is set.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `NetBIOS`

```

          /* the hostname, NetBIOS computer name, can not contain disallowed
             chars, and the delimiting slash character must be appended ...
```

[↑ Back to docs](urlapi_c_docs.md)

### `Note`

```
 *
 * Note that this function destroys the 'base' string.
 */
```

[↑ Back to docs](urlapi_c_docs.md)

### `Now`

```
      else {
        /* There was no slash. Now, since we might be operating on a badly
           formatted URL, such as "http://www.example.com?id=2...
```

[↑ Back to docs](urlapi_c_docs.md)


## O

### `Only`

```

  /* We could use the login information in the URL so extract it. Only parse
     options if the handler says we should. Note that 'h' might be NULL!...
```

[↑ Back to docs](urlapi_c_docs.md)

### `Option`

```
    if(flags & CURLU_DISALLOW_USER) {
      /* Option DISALLOW_USER is set and URL contains username. */
      result = CURLUE_USER_NOT_ALLOWED;
```

[↑ Back to docs](urlapi_c_docs.md)

### `Output`

```
 *
 * Output the "normalized" version of that input string in plain quad decimal
 * integers.
```

[↑ Back to docs](urlapi_c_docs.md)


## P

### `PROTOPT_URLOPTIONS`

```
                                   &userp, &passwdp,
                                   (h && (h->flags & PROTOPT_URLOPTIONS)) ?
                     ...
```

[↑ Back to docs](urlapi_c_docs.md)

### `Parse`

```
 *
 * Parse the login details (username, password and options) from the URL and
 * strip them out of the hostname
```

[↑ Back to docs](urlapi_c_docs.md)

### `Point`

```

/* Internal representation of CURLU. Point to URL-encoded strings. */
struct Curl_URL {
```

[↑ Back to docs](urlapi_c_docs.md)

### `Port`

```
    errno = 0;
    port = strtoul(portptr, &rest, 10);  /* Port number must be decimal */

```

[↑ Back to docs](urlapi_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](urlapi_c_docs.md)


## R

### `README`

```
   * possible login information in a string like:
   * ftp://user:password@ftp.my.site:8021/README */
  ptr++;
```

[↑ Back to docs](urlapi_c_docs.md)

### `REJECT_CTRL`

```
    CURLcode result = Curl_urldecode(hostname, 0, &decoded, &dlen,
                                     REJECT_CTRL);
    if(result)
```

[↑ Back to docs](urlapi_c_docs.md)

### `RETURNS`

```
 *
 * RETURNS
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `RFC`

```
      if(s && (ISALNUM(s) || (s == '+') || (s == '-') || (s == '.') )) {
        /* RFC 3986 3.1 explains:
           scheme      = ALPHA *( ALPHA / D...
```

[↑ Back to docs](urlapi_c_docs.md)

### `RFC2732`

```
    portptr++;
    /* this is a RFC2732-style specified IP-address */
    if(*portptr) {
```

[↑ Back to docs](urlapi_c_docs.md)

### `RFC3986`

```
    if(!(flags & CURLU_PATH_AS_IS)) {
      /* remove ../ and ./ sequences according to RFC3986 */
      char *dedot;
```

[↑ Back to docs](urlapi_c_docs.md)

### `Remove`

```
/*
 * "Remove Dot Segments"
 * https://datatracker.ietf.org/doc/html/rfc3986#section-5.2.4
```

[↑ Back to docs](urlapi_c_docs.md)

### `Returns`

```
/*
 * Returns the length of the scheme if the given URL is absolute (as opposed
 * to relative). Stores the scheme in the buffer if TRUE and 'buf' is
```

[↑ Back to docs](urlapi_c_docs.md)


## S

### `SIZEOF_LONG`

```
      return HOST_NAME;
#if SIZEOF_LONG > 4
    /* a value larger than 32 bits */
```

[↑ Back to docs](urlapi_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `STARTS_WITH_DRIVE_PREFIX`

```
  /* MSDOS/Windows style drive prefix, eg c: in c:foo */
#define STARTS_WITH_DRIVE_PREFIX(str) \
  ((('a' <= str[0] && str[0] <= 'z') || \
```

[↑ Back to docs](urlapi_c_docs.md)

### `STARTS_WITH_URL_DRIVE_PREFIX`

```
   * a '|' instead of ':', followed by a slash or NUL */
#define STARTS_WITH_URL_DRIVE_PREFIX(str) \
  ((('a' <= (str)[0] && (str)[0] <= 'z') || \
```

[↑ Back to docs](urlapi_c_docs.md)

### `Safari`

```
       just cut off the name there which makes us ignore the colon and just
       use the default port. Firefox, Chrome and Safari all do that.

```

[↑ Back to docs](urlapi_c_docs.md)

### `Segments`

```
/*
 * "Remove Dot Segments"
 * https://datatracker.ietf.org/doc/html/rfc3986#section-5.2.4
```

[↑ Back to docs](urlapi_c_docs.md)

### `Skip`

```
      if(!n && (flags & CURLU_NO_AUTHORITY)) {
        /* Skip hostname check, it is allowed to be empty. */
      }
```

[↑ Back to docs](urlapi_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](urlapi_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](urlapi_c_docs.md)

### `Stores`

```
 * Returns the length of the scheme if the given URL is absolute (as opposed
 * to relative). Stores the scheme in the buffer if TRUE and 'buf' is
 * ...
```

[↑ Back to docs](urlapi_c_docs.md)

### `String`

```
       *
       *  o it is an UNC String transformed to an URI (Windows only, RFC 8089
       *    Appendix E.3).
```

[↑ Back to docs](urlapi_c_docs.md)


## T

### `TRUE`

```
 * Returns the length of the scheme if the given URL is absolute (as opposed
 * to relative). Stores the scheme in the buffer if TRUE and 'buf' is
 * ...
```

[↑ Back to docs](urlapi_c_docs.md)

### `TRY`

```
  /***
   TRY to append this new path to the old URL
   to the right of the host part. Oh crap, this is doomed to cause
```

[↑ Back to docs](urlapi_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](urlapi_c_docs.md)

### `There`

```
      else {
        /* There was no slash. Now, since we might be operating on a badly
           formatted URL, such as "http://www.example.com?id=2...
```

[↑ Back to docs](urlapi_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](urlapi_c_docs.md)


## U

### `UINT_MAX`

```
    /* a value larger than 32 bits */
    if(l > UINT_MAX)
      return HOST_NAME;
```

[↑ Back to docs](urlapi_c_docs.md)

### `UNC`

```
       *
       *  o it is an UNC String transformed to an URI (Windows only, RFC 8089
       *    Appendix E.3).
```

[↑ Back to docs](urlapi_c_docs.md)

### `UNITTEST`

```

UNITTEST CURLUcode Curl_parse_port(struct Curl_URL *u, struct dynbuf *host,
                                   bool has_scheme)
```

[↑ Back to docs](urlapi_c_docs.md)

### `URI`

```
       *
       *  o it is an UNC String transformed to an URI (Windows only, RFC 8089
       *    Appendix E.3).
```

[↑ Back to docs](urlapi_c_docs.md)

### `URL`

```
   * a '|' instead of ':', followed by a slash or NUL */
#define STARTS_WITH_URL_DRIVE_PREFIX(str) \
  ((('a' <= (str)[0] && (str)[0] <= 'z') || \
```

[↑ Back to docs](urlapi_c_docs.md)

### `URLs`

```
    /* If this does not guess scheme, the scheme always ends with the colon so
       that this also detects data: URLs etc. In guessing mode, data: c...
```

[↑ Back to docs](urlapi_c_docs.md)

### `USE_IDN`

```
        if(!Curl_is_ASCII_name(u->host)) {
#ifndef USE_IDN
          return CURLUE_LACKS_IDN;
```

[↑ Back to docs](urlapi_c_docs.md)

### `USE_IPV6`

```
/*
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake val...
```

[↑ Back to docs](urlapi_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](urlapi_c_docs.md)

### `WHAT`

```
     * We allow omitted hostname (e.g. file:/<path>) -- valid according to
     * RFC 8089, but not the (current) WHAT-WG URL spec.
     */
```

[↑ Back to docs](urlapi_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](urlapi_c_docs.md)

### `When`

```
      if(pathsep) {
        /* When people use badly formatted URLs, such as
           "http://www.example.com?dir=/home/daniel" we must not use the ...
```

[↑ Back to docs](urlapi_c_docs.md)

### `Windows`

```

  /* MSDOS/Windows style drive prefix, eg c: in c:foo */
#define STARTS_WITH_DRIVE_PREFIX(str) \
```

[↑ Back to docs](urlapi_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](urlapi_c_docs.md)


## Z

### `Zero`

```
 *
 * Zero for success and 'out' set to an allocated dedotdotified string.
 */
```

[↑ Back to docs](urlapi_c_docs.md)


## _

### `_some_`

```
 * If USE_IPV6 is disabled, we still want to parse IPv6 addresses, so make
 * sure we have _some_ value for AF_INET6 without polluting our fake value
...
```

[↑ Back to docs](urlapi_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
