# Keywords Index: doh.c

**Source:** `third_party/curl/lib/doh.c`
**Total Keywords:** 500

---


## A

### `AAAA`

```
    result = dohprobe(data, &dohp->probe[DOH_PROBE_SLOT_IPADDR_V6],
                      DNS_TYPE_AAAA, hostname, data->set.str[STRING_DOH],
        ...
```

[↑ Back to docs](doh_c_docs.md)

### `AF_INET`

```
      ss_size = sizeof(struct sockaddr_in6);
      addrtype = AF_INET6;
#endif
```

[↑ Back to docs](doh_c_docs.md)

### `AF_INET6`

```
      ss_size = sizeof(struct sockaddr_in6);
      addrtype = AF_INET6;
#endif
```

[↑ Back to docs](doh_c_docs.md)

### `ANCOUNT`

```
  *dnsp++ = '\0';
  *dnsp++ = '\0'; /* ANCOUNT */
  *dnsp++ = '\0';
```

[↑ Back to docs](doh_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](doh_c_docs.md)

### `ARCOUNT`

```
  *dnsp++ = '\0';
  *dnsp++ = '\0'; /* ARCOUNT */

```

[↑ Back to docs](doh_c_docs.md)

### `All`

```

    /* All done */
    de_cleanup(&de);
```

[↑ Back to docs](doh_c_docs.md)

### `And`

```
 * The input buffer pointer will be modified so it points to
 * just after the end of the DNS name encoding on output. (And
 * that is why it is an "u...
```

[↑ Back to docs](doh_c_docs.md)

### `able`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](doh_c_docs.md)

### `accept`

```
    if((type != DNS_TYPE_CNAME)    /* may be synthesized from DNAME */
       && (type != DNS_TYPE_DNAME) /* if present, accept and ignore */
       &...
```

[↑ Back to docs](doh_c_docs.md)

### `add`

```
#include "urldata.h"
#include "curl_addrinfo.h"
#include "doh.h"
```

[↑ Back to docs](doh_c_docs.md)

### `added`

```
       have no effect and are not inherited. If that changes then two new
       options should be added to check doh proxy insecure separately,
     ...
```

[↑ Back to docs](doh_c_docs.md)

### `additional`

```
   * making this request breaks a bunch of DoH tests, e.g. test2100,
   * where the additional request does not match the pre-cooked data
   * files, ...
```

[↑ Back to docs](doh_c_docs.md)

### `addr`

```
#include "urldata.h"
#include "curl_addrinfo.h"
#include "doh.h"
```

[↑ Back to docs](doh_c_docs.md)

### `addr6`

```
#ifdef USE_IPV6
  struct sockaddr_in6 *addr6;
#endif
```

[↑ Back to docs](doh_c_docs.md)

### `address`

```
 * Curl_doh() resolves a name using DoH. It resolves a name and returns a
 * 'Curl_addrinfo *' with the address information.
 */
```

[↑ Back to docs](doh_c_docs.md)

### `addresses`

```
{
  /* silently ignore addresses over the limit */
  if(d->numaddr < DOH_MAX_ADDR) {
```

[↑ Back to docs](doh_c_docs.md)

### `addrinfo`

```
#include "urldata.h"
#include "curl_addrinfo.h"
#include "doh.h"
```

[↑ Back to docs](doh_c_docs.md)

### `addrtype`

```
    size_t ss_size;
    CURL_SA_FAMILY_T addrtype;
    if(de->addr[i].type == DNS_TYPE_AAAA) {
```

[↑ Back to docs](doh_c_docs.md)

### `advance`

```
    hostp += labellen;
    /* advance past dot, but only if there is one */
    if(dot)
```

[↑ Back to docs](doh_c_docs.md)

### `after`

```
 * The input buffer pointer will be modified so it points to
 * just after the end of the DNS name encoding on output. (And
 * that is why it is an "u...
```

[↑ Back to docs](doh_c_docs.md)

### `again`

```
   * by one. The encoding is completed by appending a zero byte,
   * representing the zero-length root label, again increasing
   * the overall lengt...
```

[↑ Back to docs](doh_c_docs.md)

### `ai_addr`

```
    }
    ai->ai_addr = (void *)((char *)ai + sizeof(struct Curl_addrinfo));
    ai->ai_canonname = (void *)((char *)ai->ai_addr + ss_size);
```

[↑ Back to docs](doh_c_docs.md)

### `ai_addrlen`

```

    ai->ai_addrlen = (curl_socklen_t)ss_size;

```

[↑ Back to docs](doh_c_docs.md)

### `ai_canonname`

```
    ai->ai_addr = (void *)((char *)ai + sizeof(struct Curl_addrinfo));
    ai->ai_canonname = (void *)((char *)ai->ai_addr + ss_size);
    memcpy(ai->...
```

[↑ Back to docs](doh_c_docs.md)

### `ai_family`

```

    ai->ai_family = addrtype;

```

[↑ Back to docs](doh_c_docs.md)

### `ai_next`

```
      /* make the previous entry point to this */
      prevai->ai_next = ai;

```

[↑ Back to docs](doh_c_docs.md)

### `ai_socktype`

```
       the type must be ignored and conn->socktype be used instead! */
    ai->ai_socktype = SOCK_STREAM;

```

[↑ Back to docs](doh_c_docs.md)

### `aip`

```
static CURLcode doh2ai(const struct dohentry *de, const char *hostname,
                       int port, struct Curl_addrinfo **aip)
{
```

[↑ Back to docs](doh_c_docs.md)

### `all`

```
  "Label loop",
  "Too small",
  "Out of memory",
```

[↑ Back to docs](doh_c_docs.md)

### `allocated`

```
 *
 * This function returns a pointer to the first element of a newly allocated
 * Curl_addrinfo struct linked list filled with the data from a set of...
```

[↑ Back to docs](doh_c_docs.md)

### `allocating`

```

  /* start clean, consider allocating this struct on demand */
  dohp = data->req.doh = calloc(1, sizeof(struct dohdata));
```

[↑ Back to docs](doh_c_docs.md)

### `allow`

```
#else
    /* in debug mode, also allow http */
    ERROR_CHECK_SETOPT(CURLOPT_PROTOCOLS, CURLPROTO_HTTP|CURLPROTO_HTTPS);
```

[↑ Back to docs](doh_c_docs.md)

### `alpns`

```
static CURLcode local_decode_rdata_alpn(unsigned char *rrval, size_t len,
                                        char **alpns)
{
```

[↑ Back to docs](doh_c_docs.md)

### `already`

```
        continue;
      /* data->multi might already be reset at this time */
      if(doh->probe[slot].easy->multi)
```

[↑ Back to docs](doh_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](doh_c_docs.md)

### `always`

```
  }
  /* this string is always null terminated */
  oval = Curl_dyn_ptr(&dval);
```

[↑ Back to docs](doh_c_docs.md)

### `ancount`

```
  unsigned short qdcount;
  unsigned short ancount;
  unsigned short type = 0;
```

[↑ Back to docs](doh_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](doh_c_docs.md)

### `any`

```

    /* Now process any build-specific attributes retrieved from DNS */
#ifdef USE_HTTPSRR
```

[↑ Back to docs](doh_c_docs.md)

### `append`

```
   * also encoded as [ length, label ], increasing overall length
   * by one. The encoding is completed by appending a zero byte,
   * representing t...
```

[↑ Back to docs](doh_c_docs.md)

### `appending`

```
   * also encoded as [ length, label ], increasing overall length
   * by one. The encoding is completed by appending a zero byte,
   * representing t...
```

[↑ Back to docs](doh_c_docs.md)

### `application`

```
    curl_slist_append(NULL,
                      "Content-Type: application/dns-message");
  if(!dohp->headers)
```

[↑ Back to docs](doh_c_docs.md)

### `aprintf`

```
    else
      qname = aprintf("_%d._https.%s", port, hostname);
    if(!qname)
```

[↑ Back to docs](doh_c_docs.md)

### `arcount`

```
  unsigned short nscount;
  unsigned short arcount;
  unsigned int index = 12;
```

[↑ Back to docs](doh_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](doh_c_docs.md)

### `area`

```
    case AF_INET:
      addr = (void *)ai->ai_addr; /* storage area for this info */
      DEBUGASSERT(sizeof(struct in_addr) == sizeof(de->addr[i].ip...
```

[↑ Back to docs](doh_c_docs.md)

### `asked`

```
       && (type != dnstype))
      /* Not the same type as was asked for nor CNAME nor DNAME */
      return DOH_DNS_UNEXPECTED_TYPE;
```

[↑ Back to docs](doh_c_docs.md)

### `assigned`

```

  /* There are assigned TYPE codes beyond 255: use range [1..65535]  */
  *dnsp++ = (unsigned char)(255 & (dnstype>>8)); /* upper 8 bit TYPE */
```

[↑ Back to docs](doh_c_docs.md)

### `associated`

```
 * Curl_freeaddrinfo(). For each successful call to this function there
 * must be an associated call later to Curl_freeaddrinfo().
 */
```

[↑ Back to docs](doh_c_docs.md)

### `async`

```
     !dohp->probe[DOH_PROBE_SLOT_IPADDR_V6].easy) {
    failf(data, "Could not DoH-resolve: %s", data->state.async.hostname);
    return CONN_IS_PROXI...
```

[↑ Back to docs](doh_c_docs.md)

### `attached`

```
   * where the additional request does not match the pre-cooked data
   * files, so there is a bit of work attached to making the request
   * in a no...
```

[↑ Back to docs](doh_c_docs.md)

### `attributes`

```

    /* Now process any build-specific attributes retrieved from DNS */
#ifdef USE_HTTPSRR
```

[↑ Back to docs](doh_c_docs.md)

### `auto_client_cert`

```
         CURLSSLOPT_NATIVE_CA : 0) |
        (data->set.ssl.auto_client_cert ?
         CURLSSLOPT_AUTO_CLIENT_CERT : 0);
```

[↑ Back to docs](doh_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](doh_c_docs.md)

### `aval`

```
  size_t example_len = sizeof(example);
  char *aval = NULL;
  static const char *expected = "f\\\\oo\\,bar,h2";
```

[↑ Back to docs](doh_c_docs.md)

### `avoid`

```

  /* avoid undefined behavior by casting to unsigned before shifting
     24 bits, possibly into the sign bit. codegen is same, but
```

[↑ Back to docs](doh_c_docs.md)


## B

### `BLOB_CAINFO`

```
    }
    if(data->set.blobs[BLOB_CAINFO]) {
      ERROR_CHECK_SETOPT(CURLOPT_CAINFO_BLOB,
```

[↑ Back to docs](doh_c_docs.md)

### `Bad`

```
  "",
  "Bad label",
  "Out of range",
```

[↑ Back to docs](doh_c_docs.md)

### `backslash`

```
   * version of a string, in which case we will precede that by a
   * backslash - same goes for a backslash character, and of course
   * we need to ...
```

[↑ Back to docs](doh_c_docs.md)

### `backslashes`

```
   * backslash - same goes for a backslash character, and of course
   * we need to use two backslashes in strings when we mean one;-)
   */
```

[↑ Back to docs](doh_c_docs.md)

### `bad`

```
    return errors[code];
  return "bad error code";
}
```

[↑ Back to docs](doh_c_docs.md)

### `bail`

```
      if(!dns) {
        /* returned failure, bail out nicely */
        Curl_freeaddrinfo(ai);
```

[↑ Back to docs](doh_c_docs.md)

### `bar`

```
    0x08,                                           /* length 8 */
    0x66, 0x5c, 0x6f, 0x6f, 0x2c, 0x62, 0x61, 0x72, /* value "f\\oo,bar" */
    0x0...
```

[↑ Back to docs](doh_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](doh_c_docs.md)

### `because`

```
       the user via callbacks and the user will be able to identify them as
       internal handles because private data is not set. The user can then...
```

[↑ Back to docs](doh_c_docs.md)

### `before`

```

  /* avoid undefined behavior by casting to unsigned before shifting
     24 bits, possibly into the sign bit. codegen is same, but
```

[↑ Back to docs](doh_c_docs.md)

### `beginning`

```
   * A valid DNS name may not contain a zero-length label, except at
   * the end. For this reason, a name beginning with a dot, or
   * containing a ...
```

[↑ Back to docs](doh_c_docs.md)

### `behavior`

```

  /* avoid undefined behavior by casting to unsigned before shifting
     24 bits, possibly into the sign bit. codegen is same, but
```

[↑ Back to docs](doh_c_docs.md)

### `being`

```
   * in a non-ECH use-case. For the present, we will only make the
   * request when ECH is enabled in the build and is being used for
   * the curl o...
```

[↑ Back to docs](doh_c_docs.md)

### `best`

```
    /* Inherit *some* SSL options from the user's transfer. This is a
       best-guess as to which options are needed for compatibility. #3661

```

[↑ Back to docs](doh_c_docs.md)

### `better`

```

    result = CURLE_COULDNT_RESOLVE_HOST; /* until we know better */
    if(!rc[DOH_PROBE_SLOT_IPADDR_V4] || !rc[DOH_PROBE_SLOT_IPADDR_V6]) {
```

[↑ Back to docs](doh_c_docs.md)

### `beyond`

```

  /* There are assigned TYPE codes beyond 255: use range [1..65535]  */
  *dnsp++ = (unsigned char)(255 & (dnstype>>8)); /* upper 8 bit TYPE */
```

[↑ Back to docs](doh_c_docs.md)

### `binary`

```
/*
 * @brief decode the DNS name in a binary RRData
 * @param buf points to the buffer (in/out)
```

[↑ Back to docs](doh_c_docs.md)

### `bit`

```

  *dnsp++ = 0; /* 16 bit id */
  *dnsp++ = 0;
```

[↑ Back to docs](doh_c_docs.md)

### `bits`

```

  conn->bits.doh = TRUE;
  dohp->host = hostname;
```

[↑ Back to docs](doh_c_docs.md)

### `blobs`

```
    }
    if(data->set.blobs[BLOB_CAINFO]) {
      ERROR_CHECK_SETOPT(CURLOPT_CAINFO_BLOB,
```

[↑ Back to docs](doh_c_docs.md)

### `bool`

```
  size_t hlen = LOCAL_PB_HEXMAX;
  bool truncated = false;

```

[↑ Back to docs](doh_c_docs.md)

### `break`

```
   * a request for an HTTPS RR when we are not doing ECH. For now,
   * making this request breaks a bunch of DoH tests, e.g. test2100,
   * where the...
```

[↑ Back to docs](doh_c_docs.md)

### `breaks`

```
   * a request for an HTTPS RR when we are not doing ECH. For now,
   * making this request breaks a bunch of DoH tests, e.g. test2100,
   * where the...
```

[↑ Back to docs](doh_c_docs.md)

### `brief`

```
/*
 * @brief decode the DNS name in a binary RRData
 * @param buf points to the buffer (in/out)
```

[↑ Back to docs](doh_c_docs.md)

### `bswap`

```
{
  /* make clang and gcc optimize this to bswap by incrementing
     the pointer first. */
```

[↑ Back to docs](doh_c_docs.md)

### `buf`

```
#include "strdup.h"
#include "dynbuf.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](doh_c_docs.md)

### `buffer`

```
                            DNStype dnstype,
                            unsigned char *dnsp, /* buffer */
                            size_t len,  /*...
```

[↑ Back to docs](doh_c_docs.md)

### `build`

```
   * in a non-ECH use-case. For the present, we will only make the
   * request when ECH is enabled in the build and is being used for
   * the curl o...
```

[↑ Back to docs](doh_c_docs.md)

### `bunch`

```
   * a request for an HTTPS RR when we are not doing ECH. For now,
   * making this request breaks a bunch of DoH tests, e.g. test2100,
   * where the...
```

[↑ Back to docs](doh_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](doh_c_docs.md)

### `byte`

```

  /* The expected output length is 16 bytes more than the length of
   * the QNAME-encoding of the hostname.
```

[↑ Back to docs](doh_c_docs.md)

### `bytes`

```

  /* The expected output length is 16 bytes more than the length of
   * the QNAME-encoding of the hostname.
```

[↑ Back to docs](doh_c_docs.md)


## C

### `CLASS`

```

#define DNS_CLASS_IN 0x01

```

[↑ Back to docs](doh_c_docs.md)

### `CNAME`

```

  if(d->numcname == DOH_MAX_CNAME)
    return DOH_OK; /* skip! */
```

[↑ Back to docs](doh_c_docs.md)

### `CONN_IS_PROXIED`

```
    failf(data, "Could not DoH-resolve: %s", data->state.async.hostname);
    return CONN_IS_PROXIED(data->conn)?CURLE_COULDNT_RESOLVE_PROXY:
      CU...
```

[↑ Back to docs](doh_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](doh_c_docs.md)

### `CURLECH_ENABLE`

```
# ifdef USE_ECH
  if(data->set.tls_ech & CURLECH_ENABLE
     || data->set.tls_ech & CURLECH_HARD) {
```

[↑ Back to docs](doh_c_docs.md)

### `CURLECH_HARD`

```
  if(data->set.tls_ech & CURLECH_ENABLE
     || data->set.tls_ech & CURLECH_HARD) {
    if(port == 443)
```

[↑ Back to docs](doh_c_docs.md)

### `CURLE_BAD_CONTENT_ENCODING`

```
  Curl_dyn_free(&dval);
  return CURLE_BAD_CONTENT_ENCODING;
}
```

[↑ Back to docs](doh_c_docs.md)

### `CURLE_COULDNT_RESOLVE_HOST`

```
  if(!de->numaddr)
    return CURLE_COULDNT_RESOLVE_HOST;

```

[↑ Back to docs](doh_c_docs.md)

### `CURLE_COULDNT_RESOLVE_PROXY`

```
    failf(data, "Could not DoH-resolve: %s", data->state.async.hostname);
    return CONN_IS_PROXIED(data->conn)?CURLE_COULDNT_RESOLVE_PROXY:
      CU...
```

[↑ Back to docs](doh_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
  if(result &&                                \
     result != CURLE_NOT_BUILT_IN &&          \
     result != CURLE_UNKNOWN_OPTION)          \
```

[↑ Back to docs](doh_c_docs.md)

### `CURLE_OK`

```
  struct Curl_easy *doh = NULL;
  CURLcode result = CURLE_OK;
  timediff_t timeout_ms;
```

[↑ Back to docs](doh_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
  if(timeout_ms <= 0) {
    result = CURLE_OPERATION_TIMEDOUT;
    goto error;
```

[↑ Back to docs](doh_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    failf(data, "Failed to encode DoH packet [%d]", d);
    return CURLE_OUT_OF_MEMORY;
  }
```

[↑ Back to docs](doh_c_docs.md)

### `CURLE_TOO_LARGE`

```
       Curl_dyn_addn(&thename, ".", 1))
      return CURLE_TOO_LARGE;

```

[↑ Back to docs](doh_c_docs.md)

### `CURLE_UNKNOWN_OPTION`

```
     result != CURLE_NOT_BUILT_IN &&          \
     result != CURLE_UNKNOWN_OPTION)          \
    goto error;                               \
```

[↑ Back to docs](doh_c_docs.md)

### `CURLM`

```
                         const char *host,
                         const char *url, CURLM *multi,
                         struct curl_slist *headers...
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_CAINFO`

```
    if(data->set.str[STRING_SSL_CAFILE]) {
      ERROR_CHECK_SETOPT(CURLOPT_CAINFO,
                         data->set.str[STRING_SSL_CAFILE]);
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_CAINFO_BLOB`

```
    if(data->set.blobs[BLOB_CAINFO]) {
      ERROR_CHECK_SETOPT(CURLOPT_CAINFO_BLOB,
                         data->set.blobs[BLOB_CAINFO]);
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_CAPATH`

```
    if(data->set.str[STRING_SSL_CAPATH]) {
      ERROR_CHECK_SETOPT(CURLOPT_CAPATH,
                         data->set.str[STRING_SSL_CAPATH]);
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_CERTINFO`

```
    if(data->set.ssl.certinfo)
      ERROR_CHECK_SETOPT(CURLOPT_CERTINFO, 1L);
    if(data->set.ssl.fsslctx)
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_CRLFILE`

```
    if(data->set.str[STRING_SSL_CRLFILE]) {
      ERROR_CHECK_SETOPT(CURLOPT_CRLFILE,
                         data->set.str[STRING_SSL_CRLFILE]);
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_DEBUGDATA`

```
    if(data->set.debugdata)
      ERROR_CHECK_SETOPT(CURLOPT_DEBUGDATA, data->set.debugdata);
    if(data->set.str[STRING_SSL_EC_CURVES]) {
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_DEBUGFUNCTION`

```
    if(data->set.fdebug)
      ERROR_CHECK_SETOPT(CURLOPT_DEBUGFUNCTION, data->set.fdebug);
    if(data->set.debugdata)
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_DEFAULT_PROTOCOL`

```
    ERROR_CHECK_SETOPT(CURLOPT_URL, url);
    ERROR_CHECK_SETOPT(CURLOPT_DEFAULT_PROTOCOL, "https");
    ERROR_CHECK_SETOPT(CURLOPT_WRITEFUNCTION, doh...
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_DOH_PROXY_SSL_VERIFYHOST`

```
       options should be added to check doh proxy insecure separately,
       CURLOPT_DOH_PROXY_SSL_VERIFYHOST and CURLOPT_DOH_PROXY_SSL_VERIFYPEER.
 ...
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_DOH_PROXY_SSL_VERIFYPEER`

```
       options should be added to check doh proxy insecure separately,
       CURLOPT_DOH_PROXY_SSL_VERIFYHOST and CURLOPT_DOH_PROXY_SSL_VERIFYPEER.
 ...
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_HTTPHEADER`

```
    ERROR_CHECK_SETOPT(CURLOPT_POSTFIELDSIZE, (long)p->dohlen);
    ERROR_CHECK_SETOPT(CURLOPT_HTTPHEADER, headers);
#ifdef USE_HTTP2
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_HTTP_VERSION`

```
#ifdef USE_HTTP2
    ERROR_CHECK_SETOPT(CURLOPT_HTTP_VERSION, CURL_HTTP_VERSION_2TLS);
    ERROR_CHECK_SETOPT(CURLOPT_PIPEWAIT, 1L);
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_NOSIGNAL`

```
    if(data->set.no_signal)
      ERROR_CHECK_SETOPT(CURLOPT_NOSIGNAL, 1L);

```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_PIPEWAIT`

```
    ERROR_CHECK_SETOPT(CURLOPT_HTTP_VERSION, CURL_HTTP_VERSION_2TLS);
    ERROR_CHECK_SETOPT(CURLOPT_PIPEWAIT, 1L);
#endif
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_POSTFIELDS`

```
    ERROR_CHECK_SETOPT(CURLOPT_WRITEDATA, resp);
    ERROR_CHECK_SETOPT(CURLOPT_POSTFIELDS, p->dohbuffer);
    ERROR_CHECK_SETOPT(CURLOPT_POSTFIELDSIZ...
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_POSTFIELDSIZE`

```
    ERROR_CHECK_SETOPT(CURLOPT_POSTFIELDS, p->dohbuffer);
    ERROR_CHECK_SETOPT(CURLOPT_POSTFIELDSIZE, (long)p->dohlen);
    ERROR_CHECK_SETOPT(CURLO...
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_PRIVATE`

```
       internal handles because private data is not set. The user can then set
       private_data via CURLOPT_PRIVATE if they so choose. */
    DEBUG...
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_PROTOCOLS`

```
    /* enforce HTTPS if not debug */
    ERROR_CHECK_SETOPT(CURLOPT_PROTOCOLS, CURLPROTO_HTTPS);
#else
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_SHARE`

```
    ERROR_CHECK_SETOPT(CURLOPT_TIMEOUT_MS, (long)timeout_ms);
    ERROR_CHECK_SETOPT(CURLOPT_SHARE, data->share);
    if(data->set.err && data->set.er...
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_SSL_CTX_DATA`

```
    if(data->set.ssl.fsslctxp)
      ERROR_CHECK_SETOPT(CURLOPT_SSL_CTX_DATA, data->set.ssl.fsslctxp);
    if(data->set.fdebug)
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_SSL_CTX_FUNCTION`

```
    if(data->set.ssl.fsslctx)
      ERROR_CHECK_SETOPT(CURLOPT_SSL_CTX_FUNCTION, data->set.ssl.fsslctx);
    if(data->set.ssl.fsslctxp)
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_SSL_EC_CURVES`

```
    if(data->set.str[STRING_SSL_EC_CURVES]) {
      ERROR_CHECK_SETOPT(CURLOPT_SSL_EC_CURVES,
                         data->set.str[STRING_SSL_EC_CUR...
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_SSL_FALSESTART`

```
    if(data->set.ssl.falsestart)
      ERROR_CHECK_SETOPT(CURLOPT_SSL_FALSESTART, 1L);
    if(data->set.str[STRING_SSL_CAFILE]) {
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_SSL_OPTIONS`

```

      (void)curl_easy_setopt(doh, CURLOPT_SSL_OPTIONS, mask);
    }
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_SSL_VERIFYHOST`

```

    ERROR_CHECK_SETOPT(CURLOPT_SSL_VERIFYHOST,
      data->set.doh_verifyhost ? 2L : 0L);
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_SSL_VERIFYPEER`

```
      data->set.doh_verifyhost ? 2L : 0L);
    ERROR_CHECK_SETOPT(CURLOPT_SSL_VERIFYPEER,
      data->set.doh_verifypeer ? 1L : 0L);
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_SSL_VERIFYSTATUS`

```
      data->set.doh_verifypeer ? 1L : 0L);
    ERROR_CHECK_SETOPT(CURLOPT_SSL_VERIFYSTATUS,
      data->set.doh_verifystatus ? 1L : 0L);
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_STDERR`

```
    if(data->set.err && data->set.err != stderr)
      ERROR_CHECK_SETOPT(CURLOPT_STDERR, data->set.err);
    if(Curl_trc_ft_is_verbose(data, &Curl_do...
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_TIMEOUT_MS`

```
#endif
    ERROR_CHECK_SETOPT(CURLOPT_TIMEOUT_MS, (long)timeout_ms);
    ERROR_CHECK_SETOPT(CURLOPT_SHARE, data->share);
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_URL`

```
#endif
    ERROR_CHECK_SETOPT(CURLOPT_URL, url);
    ERROR_CHECK_SETOPT(CURLOPT_DEFAULT_PROTOCOL, "https");
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_VERBOSE`

```
    if(Curl_trc_ft_is_verbose(data, &Curl_doh_trc))
      ERROR_CHECK_SETOPT(CURLOPT_VERBOSE, 1L);
    if(data->set.no_signal)
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_WRITEDATA`

```
    ERROR_CHECK_SETOPT(CURLOPT_WRITEFUNCTION, doh_write_cb);
    ERROR_CHECK_SETOPT(CURLOPT_WRITEDATA, resp);
    ERROR_CHECK_SETOPT(CURLOPT_POSTFIELD...
```

[↑ Back to docs](doh_c_docs.md)

### `CURLOPT_WRITEFUNCTION`

```
    ERROR_CHECK_SETOPT(CURLOPT_DEFAULT_PROTOCOL, "https");
    ERROR_CHECK_SETOPT(CURLOPT_WRITEFUNCTION, doh_write_cb);
    ERROR_CHECK_SETOPT(CURLOPT...
```

[↑ Back to docs](doh_c_docs.md)

### `CURLPROTO_HTTP`

```
    /* enforce HTTPS if not debug */
    ERROR_CHECK_SETOPT(CURLOPT_PROTOCOLS, CURLPROTO_HTTPS);
#else
```

[↑ Back to docs](doh_c_docs.md)

### `CURLPROTO_HTTPS`

```
    /* enforce HTTPS if not debug */
    ERROR_CHECK_SETOPT(CURLOPT_PROTOCOLS, CURLPROTO_HTTPS);
#else
```

[↑ Back to docs](doh_c_docs.md)

### `CURLSSLOPT_ALLOW_BEAST`

```
        (data->set.ssl.enable_beast ?
         CURLSSLOPT_ALLOW_BEAST : 0) |
        (data->set.ssl.no_revoke ?
```

[↑ Back to docs](doh_c_docs.md)

### `CURLSSLOPT_AUTO_CLIENT_CERT`

```
        (data->set.ssl.auto_client_cert ?
         CURLSSLOPT_AUTO_CLIENT_CERT : 0);

```

[↑ Back to docs](doh_c_docs.md)

### `CURLSSLOPT_NATIVE_CA`

```
        (data->set.ssl.native_ca_store ?
         CURLSSLOPT_NATIVE_CA : 0) |
        (data->set.ssl.auto_client_cert ?
```

[↑ Back to docs](doh_c_docs.md)

### `CURLSSLOPT_NO_PARTIALCHAIN`

```
        (data->set.ssl.no_partialchain ?
         CURLSSLOPT_NO_PARTIALCHAIN : 0) |
        (data->set.ssl.revoke_best_effort ?
```

[↑ Back to docs](doh_c_docs.md)

### `CURLSSLOPT_NO_REVOKE`

```
        (data->set.ssl.no_revoke ?
         CURLSSLOPT_NO_REVOKE : 0) |
        (data->set.ssl.no_partialchain ?
```

[↑ Back to docs](doh_c_docs.md)

### `CURLSSLOPT_REVOKE_BEST_EFFORT`

```
        (data->set.ssl.revoke_best_effort ?
         CURLSSLOPT_REVOKE_BEST_EFFORT : 0) |
        (data->set.ssl.native_ca_store ?
```

[↑ Back to docs](doh_c_docs.md)

### `CURL_DISABLE_DOH`

```

#ifndef CURL_DISABLE_DOH

```

[↑ Back to docs](doh_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```

#ifndef CURL_DISABLE_VERBOSE_STRINGS
static const char * const errors[]={
```

[↑ Back to docs](doh_c_docs.md)

### `CURL_HTTP_VERSION_2TLS`

```
#ifdef USE_HTTP2
    ERROR_CHECK_SETOPT(CURLOPT_HTTP_VERSION, CURL_HTTP_VERSION_2TLS);
    ERROR_CHECK_SETOPT(CURLOPT_PIPEWAIT, 1L);
```

[↑ Back to docs](doh_c_docs.md)

### `CURL_IPRESOLVE_V4`

```
#ifdef USE_IPV6
  if((conn->ip_version != CURL_IPRESOLVE_V4) && Curl_ipv6works(data)) {
    /* create IPv6 DoH request */
```

[↑ Back to docs](doh_c_docs.md)

### `CURL_LOCK_ACCESS_SINGLE`

```
      if(data->share)
        Curl_share_lock(data, CURL_LOCK_DATA_DNS, CURL_LOCK_ACCESS_SINGLE);

```

[↑ Back to docs](doh_c_docs.md)

### `CURL_LOCK_DATA_DNS`

```
      if(data->share)
        Curl_share_lock(data, CURL_LOCK_DATA_DNS, CURL_LOCK_ACCESS_SINGLE);

```

[↑ Back to docs](doh_c_docs.md)

### `CURL_LOG_LVL_NONE`

```
  "DoH",
  CURL_LOG_LVL_NONE,
};
```

[↑ Back to docs](doh_c_docs.md)

### `CURL_MAXLEN_host_name`

```
  }
  Curl_dyn_init(&thename, CURL_MAXLEN_host_name);
  cp = *buf;
```

[↑ Back to docs](doh_c_docs.md)

### `CURL_SA_FAMILY_T`

```
    size_t ss_size;
    CURL_SA_FAMILY_T addrtype;
    if(de->addr[i].type == DNS_TYPE_AAAA) {
```

[↑ Back to docs](doh_c_docs.md)

### `CURLcode`

```
/* called from multi.c when this DoH transfer is complete */
static int doh_done(struct Curl_easy *doh, CURLcode result)
{
```

[↑ Back to docs](doh_c_docs.md)

### `Content`

```
    curl_slist_append(NULL,
                      "Content-Type: application/dns-message");
  if(!dohp->headers)
```

[↑ Back to docs](doh_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](doh_c_docs.md)

### `Could`

```
     !dohp->probe[DOH_PROBE_SLOT_IPADDR_V6].easy) {
    failf(data, "Could not DoH-resolve: %s", data->state.async.hostname);
    return CONN_IS_PROXI...
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_addrinfo`

```
 * Curl_doh() resolves a name using DoH. It resolves a name and returns a
 * 'Curl_addrinfo *' with the address information.
 */
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_cache_addr`

```
      /* we got a response, store it in the cache */
      dns = Curl_cache_addr(data, ai, dohp->host, 0, dohp->port);

```

[↑ Back to docs](doh_c_docs.md)

### `Curl_close`

```
error:
  Curl_close(&doh);
  return result;
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_dns_entry`

```
CURLcode Curl_doh_is_resolved(struct Curl_easy *data,
                              struct Curl_dns_entry **dnsp)
{
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_doh`

```

struct curl_trc_feat Curl_doh_trc = {
  "DoH",
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_doh_cleanup`

```
error:
  Curl_doh_cleanup(data);
  return NULL;
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_doh_close`

```
    /* remove DoH handles from multi handle and close them */
    Curl_doh_close(data);
    /* parse the responses, create the struct and return it! *...
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_doh_decode_httpsrr`

```

static CURLcode Curl_doh_decode_httpsrr(unsigned char *rrval, size_t len,
                                        struct Curl_https_rrinfo **hrr)
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_doh_is_resolved`

```

CURLcode Curl_doh_is_resolved(struct Curl_easy *data,
                              struct Curl_dns_entry **dnsp)
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_doh_trc`

```

struct curl_trc_feat Curl_doh_trc = {
  "DoH",
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_dyn_addn`

```

  if(Curl_dyn_addn(mem, contents, realsize))
    return 0;
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_dyn_free`

```
  for(i = 0; i < d->numcname; i++) {
    Curl_dyn_free(&d->cname[i]);
  }
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_dyn_init`

```
  p->dnstype = dnstype;
  Curl_dyn_init(&p->serverdoh, DYN_DOH_RESPONSE);

```

[↑ Back to docs](doh_c_docs.md)

### `Curl_dyn_len`

```
    if(length) {
      if(Curl_dyn_len(c)) {
        if(Curl_dyn_addn(c, STRCONST(".")))
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_dyn_ptr`

```
  for(i = 0; i < d->numcname; i++) {
    infof(data, "CNAME: %s", Curl_dyn_ptr(&d->cname[i]));
  }
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_dyn_uptr`

```
        continue;
      rc[slot] = doh_decode(Curl_dyn_uptr(&p->serverdoh),
                            Curl_dyn_len(&p->serverdoh),
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_easy`

```
#if defined(USE_HTTPSRR) && defined(DEBUGBUILD)
static void local_print_buf(struct Curl_easy *data,
                            const char *prefix,
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_expire`

```
    dohp->headers = NULL;
    Curl_expire(data, 0, EXPIRE_RUN_NOW);
  }
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_freeaddrinfo`

```
 * The memory allocated by this function *MUST* be free'd later on calling
 * Curl_freeaddrinfo(). For each successful call to this function there
 * ...
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_hexencode`

```
    truncated = true;
  Curl_hexencode(buf, len, hexstr, hlen);
  if(!truncated)
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_https_rrinfo`

```
static CURLcode Curl_doh_decode_httpsrr(unsigned char *rrval, size_t len,
                                        struct Curl_https_rrinfo **hrr)
{
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_ipv6works`

```
#ifdef USE_IPV6
  if((conn->ip_version != CURL_IPRESOLVE_V4) && Curl_ipv6works(data)) {
    /* create IPv6 DoH request */
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_memdup`

```
    struct dohhttps_rr *h = &d->https_rrs[d->numhttps_rrs];
    h->val = Curl_memdup(&doh[index], len);
    if(!h->val)
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_open`

```
  }
  /* Curl_open() is the internal version of curl_easy_init() */
  result = Curl_open(&doh);
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_safefree`

```
                      data->multi, dohp->headers);
    Curl_safefree(qname);
    if(result)
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_share_lock`

```
      if(data->share)
        Curl_share_lock(data, CURL_LOCK_DATA_DNS, CURL_LOCK_ACCESS_SINGLE);

```

[↑ Back to docs](doh_c_docs.md)

### `Curl_share_unlock`

```
      if(data->share)
        Curl_share_unlock(data, CURL_LOCK_DATA_DNS);

```

[↑ Back to docs](doh_c_docs.md)

### `Curl_timeleft`

```

  timeout_ms = Curl_timeleft(data, NULL, TRUE);
  if(timeout_ms <= 0) {
```

[↑ Back to docs](doh_c_docs.md)

### `Curl_trc_ft_is_verbose`

```
      ERROR_CHECK_SETOPT(CURLOPT_STDERR, data->set.err);
    if(Curl_trc_ft_is_verbose(data, &Curl_doh_trc))
      ERROR_CHECK_SETOPT(CURLOPT_VERBOSE,...
```

[↑ Back to docs](doh_c_docs.md)

### `cache`

```

      /* we got a response, store it in the cache */
      dns = Curl_cache_addr(data, ai, dohp->host, 0, dohp->port);
```

[↑ Back to docs](doh_c_docs.md)

### `call`

```

/* called from multi.c when this DoH transfer is complete */
static int doh_done(struct Curl_easy *doh, CURLcode result)
```

[↑ Back to docs](doh_c_docs.md)

### `callbacks`

```
    /* DoH handles must not inherit private_data. The handles may be passed to
       the user via callbacks and the user will be able to identify the...
```

[↑ Back to docs](doh_c_docs.md)

### `called`

```

/* called from multi.c when this DoH transfer is complete */
static int doh_done(struct Curl_easy *doh, CURLcode result)
```

[↑ Back to docs](doh_c_docs.md)

### `calling`

```
 *
 * The memory allocated by this function *MUST* be free'd later on calling
 * Curl_freeaddrinfo(). For each successful call to this function there
```

[↑ Back to docs](doh_c_docs.md)

### `calloc`

```
  /* start clean, consider allocating this struct on demand */
  dohp = data->req.doh = calloc(1, sizeof(struct dohdata));
  if(!dohp)
```

[↑ Back to docs](doh_c_docs.md)

### `can`

```
   * containing a sequence of two or more consecutive dots, is invalid
   * and cannot be encoded as a QNAME.
   *
```

[↑ Back to docs](doh_c_docs.md)

### `cannot`

```
   * containing a sequence of two or more consecutive dots, is invalid
   * and cannot be encoded as a QNAME.
   *
```

[↑ Back to docs](doh_c_docs.md)

### `case`

```
   * files, so there is a bit of work attached to making the request
   * in a non-ECH use-case. For the present, we will only make the
   * request w...
```

[↑ Back to docs](doh_c_docs.md)

### `casting`

```

  /* avoid undefined behavior by casting to unsigned before shifting
     24 bits, possibly into the sign bit. codegen is same, but
```

[↑ Back to docs](doh_c_docs.md)

### `catenated`

```
   * spec here is as per draft-ietf-dnsop-svcb-https, section-7.1.1
   * encoding is catenated list of strings each preceded by a one
   * octet lengt...
```

[↑ Back to docs](doh_c_docs.md)

### `certinfo`

```
    }
    if(data->set.ssl.certinfo)
      ERROR_CHECK_SETOPT(CURLOPT_CERTINFO, 1L);
```

[↑ Back to docs](doh_c_docs.md)

### `changes`

```
       Note DoH does not inherit the user's proxy server so proxy SSL settings
       have no effect and are not inherited. If that changes then two n...
```

[↑ Back to docs](doh_c_docs.md)

### `char`

```
#ifndef CURL_DISABLE_VERBOSE_STRINGS
static const char * const errors[]={
  "",
```

[↑ Back to docs](doh_c_docs.md)

### `character`

```
   * version of a string, in which case we will precede that by a
   * backslash - same goes for a backslash character, and of course
   * we need to ...
```

[↑ Back to docs](doh_c_docs.md)

### `check`

```
    /* pass in the struct pointer via a local variable to please coverity and
       the gcc typecheck helpers */
    struct dynbuf *resp = &p->server...
```

[↑ Back to docs](doh_c_docs.md)

### `choose`

```
       internal handles because private data is not set. The user can then set
       private_data via CURLOPT_PRIVATE if they so choose. */
    DEBUG...
```

[↑ Back to docs](doh_c_docs.md)

### `chunk`

```
  int rem = 0;
  unsigned char clen = 0; /* chunk len */
  struct dynbuf thename;
```

[↑ Back to docs](doh_c_docs.md)

### `clang`

```
{
  /* make clang and gcc optimize this to bswap by incrementing
     the pointer first. */
```

[↑ Back to docs](doh_c_docs.md)

### `clarity`

```
  case DNS_TYPE_DNAME:
    /* explicit for clarity; just skip; rely on synthesized CNAME  */
    break;
```

[↑ Back to docs](doh_c_docs.md)

### `class`

```
      return DOH_DNS_OUT_OF_RANGE;
    index += 4; /* skip question's type and class */
    qdcount--;
```

[↑ Back to docs](doh_c_docs.md)

### `clean`

```

  /* start clean, consider allocating this struct on demand */
  dohp = data->req.doh = calloc(1, sizeof(struct dohdata));
```

[↑ Back to docs](doh_c_docs.md)

### `clen`

```
  int rem = 0;
  unsigned char clen = 0; /* chunk len */
  struct dynbuf thename;
```

[↑ Back to docs](doh_c_docs.md)

### `close`

```
error:
  Curl_close(&doh);
  return result;
```

[↑ Back to docs](doh_c_docs.md)

### `clunky`

```
      goto err;
    /* add escape char if needed, clunky but easier to read */
    for(i = 0; i != tlen; i++) {
```

[↑ Back to docs](doh_c_docs.md)

### `cname`

```

static DOHcode store_cname(const unsigned char *doh,
                           size_t dohlen,
```

[↑ Back to docs](doh_c_docs.md)

### `code`

```

static const char *doh_strerror(DOHcode code)
{
```

[↑ Back to docs](doh_c_docs.md)

### `codegen`

```
  /* avoid undefined behavior by casting to unsigned before shifting
     24 bits, possibly into the sign bit. codegen is same, but
     ub sanitizer ...
```

[↑ Back to docs](doh_c_docs.md)

### `codes`

```

  /* There are assigned TYPE codes beyond 255: use range [1..65535]  */
  *dnsp++ = (unsigned char)(255 & (dnstype>>8)); /* upper 8 bit TYPE */
```

[↑ Back to docs](doh_c_docs.md)

### `comma`

```
   * octet length
   * output is comma-sep list of the strings
   * implementations may or may not handle quoting of comma within
```

[↑ Back to docs](doh_c_docs.md)

### `compatibility`

```
    /* Inherit *some* SSL options from the user's transfer. This is a
       best-guess as to which options are needed for compatibility. #3661

```

[↑ Back to docs](doh_c_docs.md)

### `complete`

```
   * also encoded as [ length, label ], increasing overall length
   * by one. The encoding is completed by appending a zero byte,
   * representing t...
```

[↑ Back to docs](doh_c_docs.md)

### `completed`

```
   * also encoded as [ length, label ], increasing overall length
   * by one. The encoding is completed by appending a zero byte,
   * representing t...
```

[↑ Back to docs](doh_c_docs.md)

### `conditions`

```
  /*
   * TODO: Figure out the conditions under which we want to make
   * a request for an HTTPS RR when we are not doing ECH. For now,
```

[↑ Back to docs](doh_c_docs.md)

### `conn`

```
#include "curl_base64.h"
#include "connect.h"
#include "strdup.h"
```

[↑ Back to docs](doh_c_docs.md)

### `connect`

```
#include "curl_base64.h"
#include "connect.h"
#include "strdup.h"
```

[↑ Back to docs](doh_c_docs.md)

### `connectdata`

```
  struct dohdata *dohp;
  struct connectdata *conn = data->conn;
#ifdef USE_HTTPSRR
```

[↑ Back to docs](doh_c_docs.md)

### `consecutive`

```
   * the end. For this reason, a name beginning with a dot, or
   * containing a sequence of two or more consecutive dots, is invalid
   * and cannot ...
```

[↑ Back to docs](doh_c_docs.md)

### `consider`

```

  /* start clean, consider allocating this struct on demand */
  dohp = data->req.doh = calloc(1, sizeof(struct dohdata));
```

[↑ Back to docs](doh_c_docs.md)

### `const`

```
#ifndef CURL_DISABLE_VERBOSE_STRINGS
static const char * const errors[]={
  "",
```

[↑ Back to docs](doh_c_docs.md)

### `contain`

```
   *
   * A valid DNS name may not contain a zero-length label, except at
   * the end. For this reason, a name beginning with a dot, or
```

[↑ Back to docs](doh_c_docs.md)

### `containing`

```
   * the end. For this reason, a name beginning with a dot, or
   * containing a sequence of two or more consecutive dots, is invalid
   * and cannot ...
```

[↑ Back to docs](doh_c_docs.md)

### `content`

```
  "Unexpected CLASS",
  "No content",
  "Bad ID",
```

[↑ Back to docs](doh_c_docs.md)

### `contents`

```
static size_t
doh_write_cb(const void *contents, size_t size, size_t nmemb, void *userp)
{
```

[↑ Back to docs](doh_c_docs.md)

### `continue`

```
      index = (unsigned int)newpos;
      continue;
    }
```

[↑ Back to docs](doh_c_docs.md)

### `cooked`

```
   * making this request breaks a bunch of DoH tests, e.g. test2100,
   * where the additional request does not match the pre-cooked data
   * files, ...
```

[↑ Back to docs](doh_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](doh_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](doh_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](doh_c_docs.md)

### `corresponding`

```
   *
   * If the hostname ends with a trailing dot, the corresponding
   * QNAME-encoding is one byte longer than the hostname. If (as is
```

[↑ Back to docs](doh_c_docs.md)

### `course`

```
   * version of a string, in which case we will precede that by a
   * backslash - same goes for a backslash character, and of course
   * we need to ...
```

[↑ Back to docs](doh_c_docs.md)

### `coverity`

```
  if(!result) {
    /* pass in the struct pointer via a local variable to please coverity and
       the gcc typecheck helpers */
```

[↑ Back to docs](doh_c_docs.md)

### `create`

```

  /* create IPv4 DoH request */
  result = dohprobe(data, &dohp->probe[DOH_PROBE_SLOT_IPADDR_V4],
```

[↑ Back to docs](doh_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](doh_c_docs.md)

### `curl_addrinfo`

```
#include "urldata.h"
#include "curl_addrinfo.h"
#include "doh.h"
```

[↑ Back to docs](doh_c_docs.md)

### `curl_base64`

```
#include "share.h"
#include "curl_base64.h"
#include "connect.h"
```

[↑ Back to docs](doh_c_docs.md)

### `curl_easy_init`

```
  }
  /* Curl_open() is the internal version of curl_easy_init() */
  result = Curl_open(&doh);
```

[↑ Back to docs](doh_c_docs.md)

### `curl_easy_setopt`

```
do {                                          \
  result = curl_easy_setopt(doh, x, y);       \
  if(result &&                                \
```

[↑ Back to docs](doh_c_docs.md)

### `curl_easy_strerror`

```
  if(result)
    infof(doh, "DoH request %s", curl_easy_strerror(result));

```

[↑ Back to docs](doh_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](doh_c_docs.md)

### `curl_multi_add_handle`

```

    if(curl_multi_add_handle(multi, doh))
      goto error;
```

[↑ Back to docs](doh_c_docs.md)

### `curl_multi_remove_handle`

```
      if(doh->probe[slot].easy->multi)
        curl_multi_remove_handle(doh->probe[slot].easy->multi,
                                 doh->probe[slot...
```

[↑ Back to docs](doh_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](doh_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](doh_c_docs.md)

### `curl_slist`

```
    /* DoH completed */
    curl_slist_free_all(dohp->headers);
    dohp->headers = NULL;
```

[↑ Back to docs](doh_c_docs.md)

### `curl_slist_append`

```
  dohp->headers =
    curl_slist_append(NULL,
                      "Content-Type: application/dns-message");
```

[↑ Back to docs](doh_c_docs.md)

### `curl_slist_free_all`

```
    /* DoH completed */
    curl_slist_free_all(dohp->headers);
    dohp->headers = NULL;
```

[↑ Back to docs](doh_c_docs.md)

### `curl_socklen_t`

```

    ai->ai_addrlen = (curl_socklen_t)ss_size;

```

[↑ Back to docs](doh_c_docs.md)

### `curl_trc_feat`

```

struct curl_trc_feat Curl_doh_trc = {
  "DoH",
```

[↑ Back to docs](doh_c_docs.md)


## D

### `DEBUGASSERT`

```
  size_t expected_len;
  DEBUGASSERT(hostlen);
  expected_len = 12 + 1 + hostlen + 4;
```

[↑ Back to docs](doh_c_docs.md)

### `DEBUGBUILD`

```

#if defined(USE_HTTPSRR) && defined(DEBUGBUILD)
static void local_print_buf(struct Curl_easy *data,
```

[↑ Back to docs](doh_c_docs.md)

### `DNAME`

```
    break;
  case DNS_TYPE_DNAME:
    /* explicit for clarity; just skip; rely on synthesized CNAME  */
```

[↑ Back to docs](doh_c_docs.md)

### `DNS`

```

#define DNS_CLASS_IN 0x01

```

[↑ Back to docs](doh_c_docs.md)

### `DNS_CLASS_IN`

```

#define DNS_CLASS_IN 0x01

```

[↑ Back to docs](doh_c_docs.md)

### `DNS_TYPE_A`

```
  result = dohprobe(data, &dohp->probe[DOH_PROBE_SLOT_IPADDR_V4],
                    DNS_TYPE_A, hostname, data->set.str[STRING_DOH],
               ...
```

[↑ Back to docs](doh_c_docs.md)

### `DNS_TYPE_AAAA`

```
    result = dohprobe(data, &dohp->probe[DOH_PROBE_SLOT_IPADDR_V6],
                      DNS_TYPE_AAAA, hostname, data->set.str[STRING_DOH],
        ...
```

[↑ Back to docs](doh_c_docs.md)

### `DNS_TYPE_CNAME`

```
#endif
  case DNS_TYPE_CNAME:
    rc = store_cname(doh, dohlen, (unsigned int)index, d);
```

[↑ Back to docs](doh_c_docs.md)

### `DNS_TYPE_DNAME`

```
    break;
  case DNS_TYPE_DNAME:
    /* explicit for clarity; just skip; rely on synthesized CNAME  */
```

[↑ Back to docs](doh_c_docs.md)

### `DNS_TYPE_HTTPS`

```
    result = dohprobe(data, &dohp->probe[DOH_PROBE_SLOT_HTTPS],
                      DNS_TYPE_HTTPS, qname, data->set.str[STRING_DOH],
              ...
```

[↑ Back to docs](doh_c_docs.md)

### `DNS_TYPE_NS`

```
#ifdef USE_HTTTPS
  if((type != DNS_TYPE_NS) && !d->numcname && !d->numaddr && !d->numhttps_rrs)
#else
```

[↑ Back to docs](doh_c_docs.md)

### `DNStype`

```
UNITTEST DOHcode doh_encode(const char *host,
                            DNStype dnstype,
                            unsigned char *dnsp, /* buffer ...
```

[↑ Back to docs](doh_c_docs.md)

### `DOH_DNS_BAD_ID`

```
  if(!doh || doh[0] || doh[1])
    return DOH_DNS_BAD_ID; /* bad ID */
  rcode = doh[3] & 0x0f;
```

[↑ Back to docs](doh_c_docs.md)

### `DOH_DNS_BAD_LABEL`

```
      *olen = 0;
      return DOH_DNS_BAD_LABEL;
    }
```

[↑ Back to docs](doh_c_docs.md)

### `DOH_DNS_BAD_RCODE`

```
  if(rcode)
    return DOH_DNS_BAD_RCODE; /* bad rcode */

```

[↑ Back to docs](doh_c_docs.md)

### `DOH_DNS_LABEL_LOOP`

```
  if(!loop)
    return DOH_DNS_LABEL_LOOP;
  return DOH_OK;
```

[↑ Back to docs](doh_c_docs.md)

### `DOH_DNS_MALFORMAT`

```
  if(index != dohlen)
    return DOH_DNS_MALFORMAT; /* something is wrong */

```

[↑ Back to docs](doh_c_docs.md)

### `DOH_DNS_NAME_TOO_LONG`

```
{
  if((code >= DOH_OK) && (code <= DOH_DNS_NAME_TOO_LONG))
    return errors[code];
```

[↑ Back to docs](doh_c_docs.md)

### `DOH_DNS_OUT_OF_RANGE`

```
    if(dohlen < (*indexp + 1))
      return DOH_DNS_OUT_OF_RANGE;
    length = doh[*indexp];
```

[↑ Back to docs](doh_c_docs.md)

### `DOH_DNS_RDATA_LEN`

```
    if(rdlength != 4)
      return DOH_DNS_RDATA_LEN;
    rc = store_a(doh, index, d);
```

[↑ Back to docs](doh_c_docs.md)

### `DOH_DNS_UNEXPECTED_CLASS`

```
    if(DNS_CLASS_IN != class)
      return DOH_DNS_UNEXPECTED_CLASS; /* unsupported */
    index += 2;
```

[↑ Back to docs](doh_c_docs.md)

### `DOH_DNS_UNEXPECTED_TYPE`

```
      /* Not the same type as was asked for nor CNAME nor DNAME */
      return DOH_DNS_UNEXPECTED_TYPE;
    index += 2;
```

[↑ Back to docs](doh_c_docs.md)

### `DOH_MAX_ADDR`

```
  /* silently ignore addresses over the limit */
  if(d->numaddr < DOH_MAX_ADDR) {
    struct dohaddr *a = &d->addr[d->numaddr];
```

[↑ Back to docs](doh_c_docs.md)

### `DOH_MAX_CNAME`

```

  if(d->numcname == DOH_MAX_CNAME)
    return DOH_OK; /* skip! */
```

[↑ Back to docs](doh_c_docs.md)

### `DOH_MAX_HTTPS`

```
  /* silently ignore RRs over the limit */
  if(d->numhttps_rrs < DOH_MAX_HTTPS) {
    struct dohhttps_rr *h = &d->https_rrs[d->numhttps_rrs];
```

[↑ Back to docs](doh_c_docs.md)

### `DOH_NO_CONTENT`

```
    /* nothing stored! */
    return DOH_NO_CONTENT;

```

[↑ Back to docs](doh_c_docs.md)

### `DOH_OK`

```
{
  if((code >= DOH_OK) && (code <= DOH_DNS_NAME_TOO_LONG))
    return errors[code];
```

[↑ Back to docs](doh_c_docs.md)

### `DOH_OUT_OF_MEM`

```
    if(!h->val)
      return DOH_OUT_OF_MEM;
    h->len = len;
```

[↑ Back to docs](doh_c_docs.md)

### `DOH_PROBE_SLOTS`

```
#ifndef USE_HTTPSRR
    DOHcode rc[DOH_PROBE_SLOTS] = {
      DOH_OK, DOH_OK
```

[↑ Back to docs](doh_c_docs.md)

### `DOH_PROBE_SLOT_HTTPS`

```
      goto error;
    result = dohprobe(data, &dohp->probe[DOH_PROBE_SLOT_HTTPS],
                      DNS_TYPE_HTTPS, qname, data->set.str[STRING_DO...
```

[↑ Back to docs](doh_c_docs.md)

### `DOH_PROBE_SLOT_IPADDR_V4`

```
  /* create IPv4 DoH request */
  result = dohprobe(data, &dohp->probe[DOH_PROBE_SLOT_IPADDR_V4],
                    DNS_TYPE_A, hostname, data->set....
```

[↑ Back to docs](doh_c_docs.md)

### `DOH_PROBE_SLOT_IPADDR_V6`

```
    /* create IPv6 DoH request */
    result = dohprobe(data, &dohp->probe[DOH_PROBE_SLOT_IPADDR_V6],
                      DNS_TYPE_AAAA, hostname, d...
```

[↑ Back to docs](doh_c_docs.md)

### `DOH_TOO_SMALL_BUFFER`

```
  if(len < expected_len)
    return DOH_TOO_SMALL_BUFFER;

```

[↑ Back to docs](doh_c_docs.md)

### `DOHcode`

```

static const char *doh_strerror(DOHcode code)
{
```

[↑ Back to docs](doh_c_docs.md)

### `DYN_DOH_CNAME`

```
  for(i = 0; i < DOH_MAX_CNAME; i++)
    Curl_dyn_init(&de->cname[i], DYN_DOH_CNAME);
}
```

[↑ Back to docs](doh_c_docs.md)

### `DYN_DOH_RESPONSE`

```
  p->dnstype = dnstype;
  Curl_dyn_init(&p->serverdoh, DYN_DOH_RESPONSE);

```

[↑ Back to docs](doh_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](doh_c_docs.md)

### `DoH`

```
struct curl_trc_feat Curl_doh_trc = {
  "DoH",
  CURL_LOG_LVL_NONE,
```

[↑ Back to docs](doh_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](doh_c_docs.md)

### `data`

```

#include "urldata.h"
#include "curl_addrinfo.h"
```

[↑ Back to docs](doh_c_docs.md)

### `de_cleanup`

```

UNITTEST void de_cleanup(struct dohentry *d)
{
```

[↑ Back to docs](doh_c_docs.md)

### `de_init`

```

UNITTEST void de_init(struct dohentry *de)
{
```

[↑ Back to docs](doh_c_docs.md)

### `debug`

```
#include "curl_memory.h"
#include "memdebug.h"
#include "escape.h"
```

[↑ Back to docs](doh_c_docs.md)

### `debugdata`

```
      ERROR_CHECK_SETOPT(CURLOPT_DEBUGFUNCTION, data->set.fdebug);
    if(data->set.debugdata)
      ERROR_CHECK_SETOPT(CURLOPT_DEBUGDATA, data->set.d...
```

[↑ Back to docs](doh_c_docs.md)

### `decode`

```

UNITTEST DOHcode doh_decode(const unsigned char *doh,
                            size_t dohlen,
```

[↑ Back to docs](doh_c_docs.md)

### `default`

```
    break;
  default:
    /* unsupported type, just skip it */
```

[↑ Back to docs](doh_c_docs.md)

### `defaults`

```
  struct dohdata *dohp = data->req.doh;
  *dnsp = NULL; /* defaults to no response */
  if(!dohp)
```

[↑ Back to docs](doh_c_docs.md)

### `define`

```

#define DNS_CLASS_IN 0x01

```

[↑ Back to docs](doh_c_docs.md)

### `defined`

```

#if defined(USE_HTTPSRR) && defined(DEBUGBUILD)
static void local_print_buf(struct Curl_easy *data,
```

[↑ Back to docs](doh_c_docs.md)

### `demand`

```

  /* start clean, consider allocating this struct on demand */
  dohp = data->req.doh = calloc(1, sizeof(struct dohdata));
```

[↑ Back to docs](doh_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](doh_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](doh_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](doh_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](doh_c_docs.md)

### `dns`

```
UNITTEST DOHcode doh_encode(const char *host,
                            DNStype dnstype,
                            unsigned char *dnsp, /* buffer ...
```

[↑ Back to docs](doh_c_docs.md)

### `dnsname`

```
 * @param remaining points to the remaining buffer length (in/out)
 * @param dnsname returns the string form name on success
 * @return is 1 for succe...
```

[↑ Back to docs](doh_c_docs.md)

### `dnsop`

```
  /*
   * spec here is as per draft-ietf-dnsop-svcb-https, section-7.1.1
   * encoding is catenated list of strings each preceded by a one
```

[↑ Back to docs](doh_c_docs.md)

### `dnsp`

```
                            DNStype dnstype,
                            unsigned char *dnsp, /* buffer */
                            size_t len,  /*...
```

[↑ Back to docs](doh_c_docs.md)

### `dnsprobe`

```
static CURLcode dohprobe(struct Curl_easy *data,
                         struct dnsprobe *p, DNStype dnstype,
                         const char *ho...
```

[↑ Back to docs](doh_c_docs.md)

### `dnstype`

```
UNITTEST DOHcode doh_encode(const char *host,
                            DNStype dnstype,
                            unsigned char *dnsp, /* buffer ...
```

[↑ Back to docs](doh_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](doh_c_docs.md)

### `does`

```

       Note DoH does not inherit the user's proxy server so proxy SSL settings
       have no effect and are not inherited. If that changes then two ...
```

[↑ Back to docs](doh_c_docs.md)

### `doh`

```
#include "curl_addrinfo.h"
#include "doh.h"

```

[↑ Back to docs](doh_c_docs.md)

### `doh2ai`

```
/*
 * doh2ai()
 *
```

[↑ Back to docs](doh_c_docs.md)

### `doh_decode`

```

UNITTEST DOHcode doh_decode(const unsigned char *doh,
                            size_t dohlen,
```

[↑ Back to docs](doh_c_docs.md)

### `doh_done`

```
/* called from multi.c when this DoH transfer is complete */
static int doh_done(struct Curl_easy *doh, CURLcode result)
{
```

[↑ Back to docs](doh_c_docs.md)

### `doh_encode`

```
 */
UNITTEST DOHcode doh_encode(const char *host,
                            DNStype dnstype,
```

[↑ Back to docs](doh_c_docs.md)

### `doh_strerror`

```

static const char *doh_strerror(DOHcode code)
{
```

[↑ Back to docs](doh_c_docs.md)

### `doh_verifyhost`

```
    ERROR_CHECK_SETOPT(CURLOPT_SSL_VERIFYHOST,
      data->set.doh_verifyhost ? 2L : 0L);
    ERROR_CHECK_SETOPT(CURLOPT_SSL_VERIFYPEER,
```

[↑ Back to docs](doh_c_docs.md)

### `doh_verifypeer`

```
    ERROR_CHECK_SETOPT(CURLOPT_SSL_VERIFYPEER,
      data->set.doh_verifypeer ? 1L : 0L);
    ERROR_CHECK_SETOPT(CURLOPT_SSL_VERIFYSTATUS,
```

[↑ Back to docs](doh_c_docs.md)

### `doh_verifystatus`

```
    ERROR_CHECK_SETOPT(CURLOPT_SSL_VERIFYSTATUS,
      data->set.doh_verifystatus ? 1L : 0L);

```

[↑ Back to docs](doh_c_docs.md)

### `doh_write_cb`

```
static size_t
doh_write_cb(const void *contents, size_t size, size_t nmemb, void *userp)
{
```

[↑ Back to docs](doh_c_docs.md)

### `dohaddr`

```
  if(d->numaddr < DOH_MAX_ADDR) {
    struct dohaddr *a = &d->addr[d->numaddr];
    a->type = DNS_TYPE_A;
```

[↑ Back to docs](doh_c_docs.md)

### `dohbuffer`

```
  timediff_t timeout_ms;
  DOHcode d = doh_encode(host, dnstype, p->dohbuffer, sizeof(p->dohbuffer),
                         &p->dohlen);
```

[↑ Back to docs](doh_c_docs.md)

### `dohdata`

```
  struct Curl_easy *data = doh->set.dohfor;
  struct dohdata *dohp = data->req.doh;
  /* so one of the DoH request done for the 'data' transfer is now...
```

[↑ Back to docs](doh_c_docs.md)

### `dohentry`

```

static DOHcode store_a(const unsigned char *doh, int index, struct dohentry *d)
{
```

[↑ Back to docs](doh_c_docs.md)

### `dohfor`

```
{
  struct Curl_easy *data = doh->set.dohfor;
  struct dohdata *dohp = data->req.doh;
```

[↑ Back to docs](doh_c_docs.md)

### `dohhttps_rr`

```
  if(d->numhttps_rrs < DOH_MAX_HTTPS) {
    struct dohhttps_rr *h = &d->https_rrs[d->numhttps_rrs];
    h->val = Curl_memdup(&doh[index], len);
```

[↑ Back to docs](doh_c_docs.md)

### `dohlen`

```
  DOHcode d = doh_encode(host, dnstype, p->dohbuffer, sizeof(p->dohbuffer),
                         &p->dohlen);
  if(d) {
```

[↑ Back to docs](doh_c_docs.md)

### `dohp`

```
  struct Curl_easy *data = doh->set.dohfor;
  struct dohdata *dohp = data->req.doh;
  /* so one of the DoH request done for the 'data' transfer is now...
```

[↑ Back to docs](doh_c_docs.md)

### `dohprobe`

```

static CURLcode dohprobe(struct Curl_easy *data,
                         struct dnsprobe *p, DNStype dnstype,
```

[↑ Back to docs](doh_c_docs.md)

### `doing`

```
   * TODO: Figure out the conditions under which we want to make
   * a request for an HTTPS RR when we are not doing ECH. For now,
   * making this r...
```

[↑ Back to docs](doh_c_docs.md)

### `done`

```
/* called from multi.c when this DoH transfer is complete */
static int doh_done(struct Curl_easy *doh, CURLcode result)
{
```

[↑ Back to docs](doh_c_docs.md)

### `dot`

```
   * A valid DNS name may not contain a zero-length label, except at
   * the end. For this reason, a name beginning with a dot, or
   * containing a ...
```

[↑ Back to docs](doh_c_docs.md)

### `dots`

```
   * the end. For this reason, a name beginning with a dot, or
   * containing a sequence of two or more consecutive dots, is invalid
   * and cannot ...
```

[↑ Back to docs](doh_c_docs.md)

### `draft`

```
  /*
   * spec here is as per draft-ietf-dnsop-svcb-https, section-7.1.1
   * encoding is catenated list of strings each preceded by a one
```

[↑ Back to docs](doh_c_docs.md)

### `dval`

```
  unsigned char *cp = rrval;
  struct dynbuf dval;

```

[↑ Back to docs](doh_c_docs.md)

### `dynbuf`

```
#include "strdup.h"
#include "dynbuf.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](doh_c_docs.md)


## E

### `ECH`

```
#ifdef USE_HTTPSRR
  /* for now, this is only used when ECH is enabled */
# ifdef USE_ECH
```

[↑ Back to docs](doh_c_docs.md)

### `ECHConfigList`

```
  if(hrr->echconfiglist) {
    local_print_buf(data, "HTTPS RR: ECHConfigList",
                    hrr->echconfiglist, hrr->echconfiglist_len);
```

[↑ Back to docs](doh_c_docs.md)

### `ERROR_CHECK_SETOPT`

```

#define ERROR_CHECK_SETOPT(x,y) \
do {                                          \
```

[↑ Back to docs](doh_c_docs.md)

### `EXPIRE_RUN_NOW`

```
    dohp->headers = NULL;
    Curl_expire(data, 0, EXPIRE_RUN_NOW);
  }
```

[↑ Back to docs](doh_c_docs.md)

### `Each`

```
   *
   * Each [ label, dot ] pair is encoded as [ length, label ],
   * preserving overall length. A final [ label ] without a dot is
```

[↑ Back to docs](doh_c_docs.md)

### `each`

```

  /* encode each label and store it in the QNAME */
  while(*hostp) {
```

[↑ Back to docs](doh_c_docs.md)

### `easier`

```
      goto err;
    /* add escape char if needed, clunky but easier to read */
    for(i = 0; i != tlen; i++) {
```

[↑ Back to docs](doh_c_docs.md)

### `easy`

```
#if defined(USE_HTTPSRR) && defined(DEBUGBUILD)
static void local_print_buf(struct Curl_easy *data,
                            const char *prefix,
```

[↑ Back to docs](doh_c_docs.md)

### `echconfiglist`

```
        goto err;
      lhrr->echconfiglist = Curl_memdup(cp, plen);
      if(!lhrr->echconfiglist)
```

[↑ Back to docs](doh_c_docs.md)

### `echconfiglist_len`

```
        goto err;
      lhrr->echconfiglist_len = (size_t)plen;
    }
```

[↑ Back to docs](doh_c_docs.md)

### `effect`

```
       Note DoH does not inherit the user's proxy server so proxy SSL settings
       have no effect and are not inherited. If that changes then two n...
```

[↑ Back to docs](doh_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](doh_c_docs.md)

### `element`

```
 *
 * This function returns a pointer to the first element of a newly allocated
 * Curl_addrinfo struct linked list filled with the data from a set of...
```

[↑ Back to docs](doh_c_docs.md)

### `else`

```
      labellen = dot - hostp;
    else
      labellen = strlen(hostp);
```

[↑ Back to docs](doh_c_docs.md)

### `empty`

```
    }
    /* label is non-empty, process it */
    *dnsp++ = (unsigned char)labellen;
```

[↑ Back to docs](doh_c_docs.md)

### `enable_beast`

```
      long mask =
        (data->set.ssl.enable_beast ?
         CURLSSLOPT_ALLOW_BEAST : 0) |
```

[↑ Back to docs](doh_c_docs.md)

### `enabled`

```
#ifdef USE_HTTPSRR
  /* for now, this is only used when ECH is enabled */
# ifdef USE_ECH
```

[↑ Back to docs](doh_c_docs.md)

### `encode`

```
 */
UNITTEST DOHcode doh_encode(const char *host,
                            DNStype dnstype,
```

[↑ Back to docs](doh_c_docs.md)

### `encoded`

```
   * containing a sequence of two or more consecutive dots, is invalid
   * and cannot be encoded as a QNAME.
   *
```

[↑ Back to docs](doh_c_docs.md)

### `encoding`

```
  /* The expected output length is 16 bytes more than the length of
   * the QNAME-encoding of the hostname.
   *
```

[↑ Back to docs](doh_c_docs.md)

### `end`

```

#include "sendf.h"
#include "multiif.h"
```

[↑ Back to docs](doh_c_docs.md)

### `endif`

```
};
#endif /* !CURL_DISABLE_VERBOSE_STRINGS */

```

[↑ Back to docs](doh_c_docs.md)

### `ends`

```
   *
   * If the hostname ends with a trailing dot, the corresponding
   * QNAME-encoding is one byte longer than the hostname. If (as is
```

[↑ Back to docs](doh_c_docs.md)

### `enforce`

```
#ifndef DEBUGBUILD
    /* enforce HTTPS if not debug */
    ERROR_CHECK_SETOPT(CURLOPT_PROTOCOLS, CURLPROTO_HTTPS);
```

[↑ Back to docs](doh_c_docs.md)

### `entries`

```
  *dnsp++ = '\0';
  *dnsp++ = 1;    /* QDCOUNT (number of entries in the question section) */
  *dnsp++ = '\0';
```

[↑ Back to docs](doh_c_docs.md)

### `entry`

```

static DOHcode store_a(const unsigned char *doh, int index, struct dohentry *d)
{
```

[↑ Back to docs](doh_c_docs.md)

### `environments`

```
 * lookups. Curl_addrinfo is meant to work like the addrinfo struct does for
 * a IPv6 stack, but usable also for IPv4, all hosts and environments.
 *
```

[↑ Back to docs](doh_c_docs.md)

### `err`

```
#ifndef CURL_DISABLE_VERBOSE_STRINGS
static const char * const errors[]={
  "",
```

[↑ Back to docs](doh_c_docs.md)

### `error`

```
#ifndef CURL_DISABLE_VERBOSE_STRINGS
static const char * const errors[]={
  "",
```

[↑ Back to docs](doh_c_docs.md)

### `errors`

```
#ifndef CURL_DISABLE_VERBOSE_STRINGS
static const char * const errors[]={
  "",
```

[↑ Back to docs](doh_c_docs.md)

### `escape`

```
#include "memdebug.h"
#include "escape.h"

```

[↑ Back to docs](doh_c_docs.md)

### `escaping`

```
#ifdef DEBUGBUILD
  /* a few tests of escaping, should not be here but ok for now */
  if(test_alpn_escapes() != CURLE_OK)
```

[↑ Back to docs](doh_c_docs.md)

### `estimation`

```

  /* verify that our estimation of length is valid, since
   * this has led to buffer overflows in this function */
```

[↑ Back to docs](doh_c_docs.md)

### `example`

```
{
  /* we will use an example from draft-ietf-dnsop-svcb, figure 10 */
  static unsigned char example[] = {
```

[↑ Back to docs](doh_c_docs.md)

### `example_len`

```
  };
  size_t example_len = sizeof(example);
  char *aval = NULL;
```

[↑ Back to docs](doh_c_docs.md)

### `except`

```
   *
   * A valid DNS name may not contain a zero-length label, except at
   * the end. For this reason, a name beginning with a dot, or
```

[↑ Back to docs](doh_c_docs.md)

### `expected`

```
  "Bad RCODE",
  "Unexpected TYPE",
  "Unexpected CLASS",
```

[↑ Back to docs](doh_c_docs.md)

### `expected_len`

```

  size_t expected_len;
  DEBUGASSERT(hostlen);
```

[↑ Back to docs](doh_c_docs.md)

### `explicit`

```
  case DNS_TYPE_DNAME:
    /* explicit for clarity; just skip; rely on synthesized CNAME  */
    break;
```

[↑ Back to docs](doh_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](doh_c_docs.md)


## F

### `FALSE`

```
    if(data->set.ssl.falsestart)
      ERROR_CHECK_SETOPT(CURLOPT_SSL_FALSESTART, 1L);
    if(data->set.str[STRING_SSL_CAFILE]) {
```

[↑ Back to docs](doh_c_docs.md)

### `Failed`

```
  if(d) {
    failf(data, "Failed to encode DoH packet [%d]", d);
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](doh_c_docs.md)

### `Figure`

```
  /*
   * TODO: Figure out the conditions under which we want to make
   * a request for an HTTPS RR when we are not doing ECH. For now,
```

[↑ Back to docs](doh_c_docs.md)

### `For`

```
   * A valid DNS name may not contain a zero-length label, except at
   * the end. For this reason, a name beginning with a dot, or
   * containing a ...
```

[↑ Back to docs](doh_c_docs.md)

### `failf`

```
  if(d) {
    failf(data, "Failed to encode DoH packet [%d]", d);
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](doh_c_docs.md)

### `failure`

```
      if(!dns) {
        /* returned failure, bail out nicely */
        Curl_freeaddrinfo(ai);
```

[↑ Back to docs](doh_c_docs.md)

### `false`

```
  size_t hlen = LOCAL_PB_HEXMAX;
  bool truncated = false;

```

[↑ Back to docs](doh_c_docs.md)

### `falsestart`

```
       */
    if(data->set.ssl.falsestart)
      ERROR_CHECK_SETOPT(CURLOPT_SSL_FALSESTART, 1L);
```

[↑ Back to docs](doh_c_docs.md)

### `fdebug`

```
      ERROR_CHECK_SETOPT(CURLOPT_SSL_CTX_DATA, data->set.ssl.fsslctxp);
    if(data->set.fdebug)
      ERROR_CHECK_SETOPT(CURLOPT_DEBUGFUNCTION, data-...
```

[↑ Back to docs](doh_c_docs.md)

### `feat`

```

struct curl_trc_feat Curl_doh_trc = {
  "DoH",
```

[↑ Back to docs](doh_c_docs.md)

### `few`

```
#ifdef DEBUGBUILD
  /* a few tests of escaping, should not be here but ok for now */
  if(test_alpn_escapes() != CURLE_OK)
```

[↑ Back to docs](doh_c_docs.md)

### `figure`

```
{
  /* we will use an example from draft-ietf-dnsop-svcb, figure 10 */
  static unsigned char example[] = {
```

[↑ Back to docs](doh_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](doh_c_docs.md)

### `files`

```
#include "dynbuf.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](doh_c_docs.md)

### `filled`

```
 * This function returns a pointer to the first element of a newly allocated
 * Curl_addrinfo struct linked list filled with the data from a set of Do...
```

[↑ Back to docs](doh_c_docs.md)

### `final`

```
   * Each [ label, dot ] pair is encoded as [ length, label ],
   * preserving overall length. A final [ label ] without a dot is
   * also encoded as...
```

[↑ Back to docs](doh_c_docs.md)

### `first`

```
  /* make clang and gcc optimize this to bswap by incrementing
     the pointer first. */
  doh += index;
```

[↑ Back to docs](doh_c_docs.md)

### `firstai`

```
  struct Curl_addrinfo *prevai = NULL;
  struct Curl_addrinfo *firstai = NULL;
  struct sockaddr_in *addr;
```

[↑ Back to docs](doh_c_docs.md)

### `fmultidone`

```

    doh->set.fmultidone = doh_done;
    doh->set.dohfor = data; /* identify for which transfer this is done */
```

[↑ Back to docs](doh_c_docs.md)

### `for`

```
  "RDATA length",
  "Malformat",
  "Bad RCODE",
```

[↑ Back to docs](doh_c_docs.md)

### `form`

```
  "RDATA length",
  "Malformat",
  "Bad RCODE",
```

[↑ Back to docs](doh_c_docs.md)

### `format`

```
  "RDATA length",
  "Malformat",
  "Bad RCODE",
```

[↑ Back to docs](doh_c_docs.md)

### `free`

```
    /* DoH completed */
    curl_slist_free_all(dohp->headers);
    dohp->headers = NULL;
```

[↑ Back to docs](doh_c_docs.md)

### `from`

```

/* called from multi.c when this DoH transfer is complete */
static int doh_done(struct Curl_easy *doh, CURLcode result)
```

[↑ Back to docs](doh_c_docs.md)

### `fsslctx`

```
      ERROR_CHECK_SETOPT(CURLOPT_CERTINFO, 1L);
    if(data->set.ssl.fsslctx)
      ERROR_CHECK_SETOPT(CURLOPT_SSL_CTX_FUNCTION, data->set.ssl.fsslctx...
```

[↑ Back to docs](doh_c_docs.md)

### `fsslctxp`

```
      ERROR_CHECK_SETOPT(CURLOPT_SSL_CTX_FUNCTION, data->set.ssl.fsslctx);
    if(data->set.ssl.fsslctxp)
      ERROR_CHECK_SETOPT(CURLOPT_SSL_CTX_DAT...
```

[↑ Back to docs](doh_c_docs.md)

### `function`

```
  /* verify that our estimation of length is valid, since
   * this has led to buffer overflows in this function */
  DEBUGASSERT(*olen == expected_le...
```

[↑ Back to docs](doh_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](doh_c_docs.md)


## G

### `gcc`

```
    /* pass in the struct pointer via a local variable to please coverity and
       the gcc typecheck helpers */
    struct dynbuf *resp = &p->server...
```

[↑ Back to docs](doh_c_docs.md)

### `get`

```

static unsigned short get16bit(const unsigned char *doh, unsigned int index)
{
```

[↑ Back to docs](doh_c_docs.md)

### `get16bit`

```

static unsigned short get16bit(const unsigned char *doh, unsigned int index)
{
```

[↑ Back to docs](doh_c_docs.md)

### `get32bit`

```

static unsigned int get32bit(const unsigned char *doh, unsigned int index)
{
```

[↑ Back to docs](doh_c_docs.md)

### `goes`

```
   * version of a string, in which case we will precede that by a
   * backslash - same goes for a backslash character, and of course
   * we need to ...
```

[↑ Back to docs](doh_c_docs.md)

### `got`

```
     result != CURLE_UNKNOWN_OPTION)          \
    goto error;                               \
} while(0)
```

[↑ Back to docs](doh_c_docs.md)

### `goto`

```
     result != CURLE_UNKNOWN_OPTION)          \
    goto error;                               \
} while(0)
```

[↑ Back to docs](doh_c_docs.md)

### `guess`

```
    /* Inherit *some* SSL options from the user's transfer. This is a
       best-guess as to which options are needed for compatibility. #3661

```

[↑ Back to docs](doh_c_docs.md)


## H

### `HTTPS`

```

#if defined(USE_HTTPSRR) && defined(DEBUGBUILD)
static void local_print_buf(struct Curl_easy *data,
```

[↑ Back to docs](doh_c_docs.md)

### `HTTPS_RR_CODE_ALPN`

```
    remaining -= 4;
    if(pcode == HTTPS_RR_CODE_ALPN) {
      if(local_decode_rdata_alpn(cp, plen, &lhrr->alpns) != CURLE_OK)
```

[↑ Back to docs](doh_c_docs.md)

### `HTTPS_RR_CODE_ECH`

```
    }
    else if(pcode == HTTPS_RR_CODE_ECH) {
      if(!plen)
```

[↑ Back to docs](doh_c_docs.md)

### `HTTPS_RR_CODE_IPV4`

```
      lhrr->no_def_alpn = TRUE;
    else if(pcode == HTTPS_RR_CODE_IPV4) {
      if(!plen)
```

[↑ Back to docs](doh_c_docs.md)

### `HTTPS_RR_CODE_IPV6`

```
    }
    else if(pcode == HTTPS_RR_CODE_IPV6) {
      if(!plen)
```

[↑ Back to docs](doh_c_docs.md)

### `HTTPS_RR_CODE_NO_DEF_ALPN`

```
    }
    if(pcode == HTTPS_RR_CODE_NO_DEF_ALPN)
      lhrr->no_def_alpn = TRUE;
```

[↑ Back to docs](doh_c_docs.md)

### `handle`

```

    /* DoH handles must not inherit private_data. The handles may be passed to
       the user via callbacks and the user will be able to identify th...
```

[↑ Back to docs](doh_c_docs.md)

### `handles`

```

    /* DoH handles must not inherit private_data. The handles may be passed to
       the user via callbacks and the user will be able to identify th...
```

[↑ Back to docs](doh_c_docs.md)

### `has`

```
  /* verify that our estimation of length is valid, since
   * this has led to buffer overflows in this function */
  DEBUGASSERT(*olen == expected_le...
```

[↑ Back to docs](doh_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](doh_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](doh_c_docs.md)

### `headers`

```
    /* DoH completed */
    curl_slist_free_all(dohp->headers);
    dohp->headers = NULL;
```

[↑ Back to docs](doh_c_docs.md)

### `helpers`

```
    /* pass in the struct pointer via a local variable to please coverity and
       the gcc typecheck helpers */
    struct dynbuf *resp = &p->server...
```

[↑ Back to docs](doh_c_docs.md)

### `here`

```
    hostp += labellen;
    /* advance past dot, but only if there is one */
    if(dot)
```

[↑ Back to docs](doh_c_docs.md)

### `hex`

```

/* local_print_buf truncates if the hex string will be more than this */
#define LOCAL_PB_HEXMAX 400
```

[↑ Back to docs](doh_c_docs.md)

### `hexstr`

```
{
  unsigned char hexstr[LOCAL_PB_HEXMAX];
  size_t hlen = LOCAL_PB_HEXMAX;
```

[↑ Back to docs](doh_c_docs.md)


## I

### `INT_MAX`

```
  memset(de, 0, sizeof(*de));
  de->ttl = INT_MAX;
  for(i = 0; i < DOH_MAX_CNAME; i++)
```

[↑ Back to docs](doh_c_docs.md)

### `IPv4`

```

  /* create IPv4 DoH request */
  result = dohprobe(data, &dohp->probe[DOH_PROBE_SLOT_IPADDR_V4],
```

[↑ Back to docs](doh_c_docs.md)

### `IPv6`

```
  if((conn->ip_version != CURL_IPRESOLVE_V4) && Curl_ipv6works(data)) {
    /* create IPv6 DoH request */
    result = dohprobe(data, &dohp->probe[DOH...
```

[↑ Back to docs](doh_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](doh_c_docs.md)

### `Inherit`

```

    /* Inherit *some* SSL options from the user's transfer. This is a
       best-guess as to which options are needed for compatibility. #3661
```

[↑ Back to docs](doh_c_docs.md)

### `Internet`

```
  *dnsp++ = '\0'; /* upper 8 bit CLASS */
  *dnsp++ = DNS_CLASS_IN; /* IN - "the Internet" */

```

[↑ Back to docs](doh_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](doh_c_docs.md)


## L

### `LOCAL_PB_HEXMAX`

```
/* local_print_buf truncates if the hex string will be more than this */
#define LOCAL_PB_HEXMAX 400

```

[↑ Back to docs](doh_c_docs.md)

### `Label`

```
  "Out of range",
  "Label loop",
  "Too small",
```

[↑ Back to docs](doh_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](doh_c_docs.md)


## M

### `MUST`

```
 *
 * The memory allocated by this function *MUST* be free'd later on calling
 * Curl_freeaddrinfo(). For each successful call to this function there
```

[↑ Back to docs](doh_c_docs.md)

### `Malformat`

```
  "RDATA length",
  "Malformat",
  "Bad RCODE",
```

[↑ Back to docs](doh_c_docs.md)


## N

### `NSCOUNT`

```
  *dnsp++ = '\0';
  *dnsp++ = '\0'; /* NSCOUNT */
  *dnsp++ = '\0';
```

[↑ Back to docs](doh_c_docs.md)

### `NULL`

```
    curl_slist_free_all(dohp->headers);
    dohp->headers = NULL;
    Curl_expire(data, 0, EXPIRE_RUN_NOW);
```

[↑ Back to docs](doh_c_docs.md)

### `Name`

```
  "Bad ID",
  "Name too long"
};
```

[↑ Back to docs](doh_c_docs.md)

### `Not`

```

       Note DoH does not inherit the user's proxy server so proxy SSL settings
       have no effect and are not inherited. If that changes then two ...
```

[↑ Back to docs](doh_c_docs.md)

### `Note`

```

       Note DoH does not inherit the user's proxy server so proxy SSL settings
       have no effect and are not inherited. If that changes then two ...
```

[↑ Back to docs](doh_c_docs.md)

### `Now`

```

    /* Now process any build-specific attributes retrieved from DNS */
#ifdef USE_HTTPSRR
```

[↑ Back to docs](doh_c_docs.md)


## O

### `Opcode`

```
  *dnsp++ = 0;
  *dnsp++ = 0x01; /* |QR|   Opcode  |AA|TC|RD| Set the RD bit */
  *dnsp++ = '\0'; /* |RA|   Z    |   RCODE   |                */
```

[↑ Back to docs](doh_c_docs.md)

### `Out`

```
  "Bad label",
  "Out of range",
  "Label loop",
```

[↑ Back to docs](doh_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](doh_c_docs.md)


## Q

### `QDCOUNT`

```
  *dnsp++ = '\0';
  *dnsp++ = 1;    /* QDCOUNT (number of entries in the question section) */
  *dnsp++ = '\0';
```

[↑ Back to docs](doh_c_docs.md)

### `QNAME`

```
  /* The expected output length is 16 bytes more than the length of
   * the QNAME-encoding of the hostname.
   *
```

[↑ Back to docs](doh_c_docs.md)


## R

### `RCODE`

```
  "Malformat",
  "Bad RCODE",
  "Unexpected TYPE",
```

[↑ Back to docs](doh_c_docs.md)

### `RDATA`

```
  "Out of memory",
  "RDATA length",
  "Malformat",
```

[↑ Back to docs](doh_c_docs.md)

### `RFCs`

```

  if(expected_len > (256 + 16)) /* RFCs 1034, 1035 */
    return DOH_DNS_NAME_TOO_LONG;
```

[↑ Back to docs](doh_c_docs.md)

### `RRData`

```
/*
 * @brief decode the DNS name in a binary RRData
 * @param buf points to the buffer (in/out)
```

[↑ Back to docs](doh_c_docs.md)

### `RRs`

```
{
  /* silently ignore RRs over the limit */
  if(d->numhttps_rrs < DOH_MAX_HTTPS) {
```

[↑ Back to docs](doh_c_docs.md)


## S

### `SOCK_STREAM`

```
       the type must be ignored and conn->socktype be used instead! */
    ai->ai_socktype = SOCK_STREAM;

```

[↑ Back to docs](doh_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](doh_c_docs.md)

### `SSL`

```

    ERROR_CHECK_SETOPT(CURLOPT_SSL_VERIFYHOST,
      data->set.doh_verifyhost ? 2L : 0L);
```

[↑ Back to docs](doh_c_docs.md)

### `STRCONST`

```
      if(Curl_dyn_len(c)) {
        if(Curl_dyn_addn(c, STRCONST(".")))
          return DOH_OUT_OF_MEM;
```

[↑ Back to docs](doh_c_docs.md)

### `STREAM`

```

    /* we return all names as STREAM, so when using this address for TFTP
       the type must be ignored and conn->socktype be used instead! */
```

[↑ Back to docs](doh_c_docs.md)

### `STRING_DOH`

```
  result = dohprobe(data, &dohp->probe[DOH_PROBE_SLOT_IPADDR_V4],
                    DNS_TYPE_A, hostname, data->set.str[STRING_DOH],
               ...
```

[↑ Back to docs](doh_c_docs.md)

### `STRING_SSL_CAFILE`

```
      ERROR_CHECK_SETOPT(CURLOPT_SSL_FALSESTART, 1L);
    if(data->set.str[STRING_SSL_CAFILE]) {
      ERROR_CHECK_SETOPT(CURLOPT_CAINFO,
```

[↑ Back to docs](doh_c_docs.md)

### `STRING_SSL_CAPATH`

```
    }
    if(data->set.str[STRING_SSL_CAPATH]) {
      ERROR_CHECK_SETOPT(CURLOPT_CAPATH,
```

[↑ Back to docs](doh_c_docs.md)

### `STRING_SSL_CRLFILE`

```
    }
    if(data->set.str[STRING_SSL_CRLFILE]) {
      ERROR_CHECK_SETOPT(CURLOPT_CRLFILE,
```

[↑ Back to docs](doh_c_docs.md)

### `STRING_SSL_EC_CURVES`

```
      ERROR_CHECK_SETOPT(CURLOPT_DEBUGDATA, data->set.debugdata);
    if(data->set.str[STRING_SSL_EC_CURVES]) {
      ERROR_CHECK_SETOPT(CURLOPT_SSL_E...
```

[↑ Back to docs](doh_c_docs.md)

### `Set`

```
  *dnsp++ = 0;
  *dnsp++ = 0x01; /* |QR|   Opcode  |AA|TC|RD| Set the RD bit */
  *dnsp++ = '\0'; /* |RA|   Z    |   RCODE   |                */
```

[↑ Back to docs](doh_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](doh_c_docs.md)

### `Some`

```
      }
      infof(data, "Some HTTPS RR to process");
# ifdef DEBUGBUILD
```

[↑ Back to docs](doh_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](doh_c_docs.md)


## T

### `TFTP`

```

    /* we return all names as STREAM, so when using this address for TFTP
       the type must be ignored and conn->socktype be used instead! */
```

[↑ Back to docs](doh_c_docs.md)

### `TODO`

```
  /*
   * TODO: Figure out the conditions under which we want to make
   * a request for an HTTPS RR when we are not doing ECH. For now,
```

[↑ Back to docs](doh_c_docs.md)

### `TRUE`

```

  timeout_ms = Curl_timeleft(data, NULL, TRUE);
  if(timeout_ms <= 0) {
```

[↑ Back to docs](doh_c_docs.md)

### `TTL`

```
  int i;
  infof(data, "[DoH] TTL: %u seconds", d->ttl);
  for(i = 0; i < d->numaddr; i++) {
```

[↑ Back to docs](doh_c_docs.md)

### `TYPE`

```
  "Bad RCODE",
  "Unexpected TYPE",
  "Unexpected CLASS",
```

[↑ Back to docs](doh_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](doh_c_docs.md)

### `There`

```

  /* There are assigned TYPE codes beyond 255: use range [1..65535]  */
  *dnsp++ = (unsigned char)(255 & (dnstype>>8)); /* upper 8 bit TYPE */
```

[↑ Back to docs](doh_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](doh_c_docs.md)

### `Too`

```
  "Label loop",
  "Too small",
  "Out of memory",
```

[↑ Back to docs](doh_c_docs.md)

### `Type`

```
    curl_slist_append(NULL,
                      "Content-Type: application/dns-message");
  if(!dohp->headers)
```

[↑ Back to docs](doh_c_docs.md)


## U

### `UNITTEST`

```
 */
UNITTEST DOHcode doh_encode(const char *host,
                            DNStype dnstype,
```

[↑ Back to docs](doh_c_docs.md)

### `USE_ECH`

```
  /* for now, this is only used when ECH is enabled */
# ifdef USE_ECH
  char *qname = NULL;
```

[↑ Back to docs](doh_c_docs.md)

### `USE_HTTP2`

```
    ERROR_CHECK_SETOPT(CURLOPT_HTTPHEADER, headers);
#ifdef USE_HTTP2
    ERROR_CHECK_SETOPT(CURLOPT_HTTP_VERSION, CURL_HTTP_VERSION_2TLS);
```

[↑ Back to docs](doh_c_docs.md)

### `USE_HTTPSRR`

```

#if defined(USE_HTTPSRR) && defined(DEBUGBUILD)
static void local_print_buf(struct Curl_easy *data,
```

[↑ Back to docs](doh_c_docs.md)

### `USE_HTTTPS`

```

#ifdef USE_HTTTPS
  if((type != DNS_TYPE_NS) && !d->numcname && !d->numaddr && !d->numhttps_rrs)
```

[↑ Back to docs](doh_c_docs.md)

### `USE_IPV6`

```

#ifdef USE_IPV6
  if((conn->ip_version != CURL_IPRESOLVE_V4) && Curl_ipv6works(data)) {
```

[↑ Back to docs](doh_c_docs.md)

### `Unexpected`

```
  "Bad RCODE",
  "Unexpected TYPE",
  "Unexpected CLASS",
```

[↑ Back to docs](doh_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](doh_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](doh_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](doh_c_docs.md)


## _

### `_https`

```
    else
      qname = aprintf("_%d._https.%s", port, hostname);
    if(!qname)
```

[↑ Back to docs](doh_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
