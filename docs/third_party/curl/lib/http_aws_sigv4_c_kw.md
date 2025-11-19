# Keywords Index: http_aws_sigv4.c

**Source:** `third_party/curl/lib/http_aws_sigv4.c`
**Total Keywords:** 500

---


## A

### `AMZ`

```
   * Google and Outscale use the same OSC or GOOG,
   * but Amazon uses AWS and AMZ for header arguments.
   * AWS is the default because most of non-...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `AWS`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_AWS)

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Algorithm`

```
   */
  str_to_sign = curl_maprintf("%s4-HMAC-SHA256\n" /* Algorithm */
                              "%s\n" /* RequestDateTime */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Amazon`

```
   * Google and Outscale use the same OSC or GOOG,
   * but Amazon uses AWS and AMZ for header arguments.
   * AWS is the default because most of non-...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Authorization`

```

  if(Curl_checkheaders(data, STRCONST("Authorization"))) {
    /* Authorization already present, Bailing out */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `add`

```
     internal header of that name should be removed. those user headers are not
     added to this list.

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `added`

```
     internal header of that name should be removed. those user headers are not
     added to this list.

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `again`

```
  struct curl_slist *l;
  int again = 1;

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `all`

```

/* remove whitespace, and lowercase all headers */
static void trim_headers(struct curl_slist *head)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `allowed`

```
      case '~':
        /* allowed as-is */
        result = Curl_dyn_addn(dq, q, 1);
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `allows`

```
  /*
   * Google allows using RSA key instead of HMAC, so this code might change
   * in the future. For now we only support HMAC.
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `alpha`

```

  /* alpha-sort in a case sensitive manner */
  do {
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `already`

```
  if(Curl_checkheaders(data, STRCONST("Authorization"))) {
    /* Authorization already present, Bailing out */
    return CURLE_OK;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `always`

```
  const struct pair *bb = b;
  /* If one element is empty, the other is always sorted higher */
  if(aa->len == 0)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `amazon`

```
   * but Amazon uses AWS and AMZ for header arguments.
   * AWS is the default because most of non-amazon providers
   * are still using aws:amz as a ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `amp`

```

/* timestamp should point to a buffer of at last TIMESTAMP_SIZE bytes */
static CURLcode make_headers(struct Curl_easy *data,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `ampersand`

```
    if(amp)
      ap->len = amp - p; /* excluding the ampersand */
    else {
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `ampersands`

```
    if(!result && i < entry - 1) {
      /* insert ampersands between query pairs */
      result = Curl_dyn_addn(dq, "&", 1);
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `amz`

```
   * AWS is the default because most of non-amazon providers
   * are still using aws:amz as a prefix.
   */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `any`

```
      if(space) {
        /* replace any number of consecutive whitespace with a single space,
           unless at the end of the string, then nothin...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `aptr`

```

    if(data->state.aptr.host) {
      size_t pos;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `arg`

```
  size_t len;
  const char *arg;
  char provider0[MAX_SIGV4_LEN + 1]="";
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `arguments`

```
   * Google and Outscale use the same OSC or GOOG,
   * but Amazon uses AWS and AMZ for header arguments.
   * AWS is the default because most of non-...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `array`

```
  const char *p = query;
  struct pair array[MAX_QUERYPAIRS];
  struct pair *ap = &array[0];
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `assuming`

```
        if(!found_equals) {
          /* if found_equals is NULL assuming, been in path */
          if(*q == '/') {
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `auth_headers`

```
  unsigned char sign1[SHA256_DIGEST_LENGTH] = {0};
  char *auth_headers = NULL;

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `authhost`

```
  data->state.aptr.userpwd = auth_headers;
  data->state.authhost.done = TRUE;
  result = CURLE_OK;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `aws`

```
#include "strdup.h"
#include "http_aws_sigv4.h"
#include "curl_sha256.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `aws_sigv4`

```
#include "strdup.h"
#include "http_aws_sigv4.h"
#include "curl_sha256.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)


## B

### `Bailing`

```
  if(Curl_checkheaders(data, STRCONST("Authorization"))) {
    /* Authorization already present, Bailing out */
    return CURLE_OK;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `back`

```
  else {
    /* Fall back to s3's UNSIGNED-PAYLOAD */
    size_t len = sizeof(S3_UNSIGNED_PAYLOAD) - 1;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `bad`

```
    else
      /* bad timestamp length */
      timestamp[0] = 0;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `based`

```

  /* copy user headers to our header list. the logic is based on how http.c
     handles user headers.
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `because`

```
   * but Amazon uses AWS and AMZ for header arguments.
   * AWS is the default because most of non-amazon providers
   * are still using aws:amz as a ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `been`

```

/* string been x-PROVIDER-date:TIMESTAMP, I need +1 for ':' */
#define DATE_FULL_HDR_LEN (DATE_HDR_KEY_LEN + TIMESTAMP_SIZE + 1)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `between`

```
#define CONTENT_SHA256_KEY_LEN (MAX_SIGV4_LEN + sizeof("X--Content-Sha256"))
/* add 2 for ": " between header name and value */
#define CONTENT_SHA256...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `bool`

```
{
  bool empty_method = (httpreq == HTTPREQ_GET || httpreq == HTTPREQ_HEAD);
  /* The request method or filesize indicate no request payload */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `break`

```
        result = Curl_dyn_addn(dq, q, 1);
        break;
      case '%':
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `buffer`

```

/* timestamp should point to a buffer of at last TIMESTAMP_SIZE bytes */
static CURLcode make_headers(struct Curl_easy *data,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `buffers`

```

  /* we init those buffers here, so goto fail will free initialized dynbuf */
  Curl_dyn_init(&canonical_headers, CURL_MAX_HTTP_HEADER);
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `byte`

```

/* timestamp should point to a buffer of at last TIMESTAMP_SIZE bytes */
static CURLcode make_headers(struct Curl_easy *data,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `bytes`

```

/* timestamp should point to a buffer of at last TIMESTAMP_SIZE bytes */
static CURLcode make_headers(struct Curl_easy *data,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)


## C

### `CONTENT_SHA256_HDR_LEN`

```
/* add 2 for ": " between header name and value */
#define CONTENT_SHA256_HDR_LEN (CONTENT_SHA256_KEY_LEN + 2 + \
                                SHA2...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `CONTENT_SHA256_KEY_LEN`

```

#define CONTENT_SHA256_KEY_LEN (MAX_SIGV4_LEN + sizeof("X--Content-Sha256"))
/* add 2 for ": " between header name and value */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
    failf(data, "first aws-sigv4 provider cannot be empty");
    result = CURLE_BAD_FUNCTION_ARGUMENT;
    goto fail;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `CURLE_OK`

```

  ret = CURLE_OK;
fail:
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  struct curl_slist *tmp_head = NULL;
  CURLcode ret = CURLE_OUT_OF_MEMORY;
  struct curl_slist *l;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `CURLE_URL_MALFORMAT`

```
      if(strlen(data->state.aptr.host) > FULL_HOST_LEN) {
        ret = CURLE_URL_MALFORMAT;
        goto fail;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `CURLOPT_HTTPHEADER`

```
                                * date_header is added here, only if it was not
                                * user-specified (using CURLOPT_HTTPHE...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `CURL_DISABLE_AWS`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_AWS)

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `CURL_DISABLE_HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_AWS)

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `CURL_FORCETIME`

```
  {
    char *force_timestamp = getenv("CURL_FORCETIME");
    if(force_timestamp)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `CURL_MAX_HTTP_HEADER`

```
  /* we init those buffers here, so goto fail will free initialized dynbuf */
  Curl_dyn_init(&canonical_headers, CURL_MAX_HTTP_HEADER);
  Curl_dyn_in...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `CURLcode`

```
/* timestamp should point to a buffer of at last TIMESTAMP_SIZE bytes */
static CURLcode make_headers(struct Curl_easy *data,
                        ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Calculate`

```
  if(empty_payload || post_payload) {
    /* Calculate a real hash when we know the request payload */
    ret = calc_payload_hash(data, sha_hash, sha...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Canonical`

```
    curl_maprintf("%s\n" /* HTTPRequestMethod */
                  "%s\n" /* CanonicalURI */
                  "%s\n" /* CanonicalQueryString */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `CanonicalHeaders`

```
                  "%s\n" /* CanonicalQueryString */
                  "%s\n" /* CanonicalHeaders */
                  "%s\n" /* SignedHeaders */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `CanonicalQueryString`

```
                  "%s\n" /* CanonicalURI */
                  "%s\n" /* CanonicalQueryString */
                  "%s\n" /* CanonicalHeaders */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `CanonicalURI`

```
    curl_maprintf("%s\n" /* HTTPRequestMethod */
                  "%s\n" /* CanonicalURI */
                  "%s\n" /* CanonicalQueryString */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Content`

```

#define CONTENT_SHA256_KEY_LEN (MAX_SIGV4_LEN + sizeof("X--Content-Sha256"))
/* add 2 for ": " between header name and value */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Credential`

```
                              "%s\n" /* RequestDateTime */
                              "%s\n" /* CredentialScope */
                              "%...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `CredentialScope`

```
                              "%s\n" /* RequestDateTime */
                              "%s\n" /* CredentialScope */
                              "%...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Curl_HMAC_SHA256`

```
  do {                                         \
    result = Curl_hmacit(Curl_HMAC_SHA256,     \
                         (unsigned char *)k,   \
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Curl_HttpReq`

```
static CURLcode calc_s3_payload_hash(struct Curl_easy *data,
                                     Curl_HttpReq httpreq, char *provider1,
             ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Curl_checkheaders`

```
{
  char *tmp = Curl_checkheaders(data, sig_hdr, strlen(sig_hdr));

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Curl_dyn_add`

```

    if(Curl_dyn_add(canonical_headers, l->data))
      goto fail;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Curl_dyn_addn`

```
    if(ISALNUM(*q))
      result = Curl_dyn_addn(dq, q, 1);
    else {
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Curl_dyn_free`

```
fail:
  Curl_dyn_free(&canonical_query);
  Curl_dyn_free(&canonical_path);
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Curl_dyn_init`

```
  /* we init those buffers here, so goto fail will free initialized dynbuf */
  Curl_dyn_init(&canonical_headers, CURL_MAX_HTTP_HEADER);
  Curl_dyn_in...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Curl_dyn_ptr`

```
                  method,
                  Curl_dyn_ptr(&canonical_path),
                  Curl_dyn_ptr(&canonical_query) ?
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Curl_easy`

```

static char *find_date_hdr(struct Curl_easy *data, const char *sig_hdr)
{
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Curl_gmtime`

```
#endif
  result = Curl_gmtime(clock, &tm);
  if(result) {
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Curl_hexencode`

```
{
  Curl_hexencode(sha, SHA256_DIGEST_LENGTH,
                 (unsigned char *)dst, SHA256_HEX_LENGTH);
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Curl_hmacit`

```
  do {                                         \
    result = Curl_hmacit(Curl_HMAC_SHA256,     \
                         (unsigned char *)k,   \
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Curl_http_method`

```

  Curl_http_method(data, conn, &method, &httpreq);

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Curl_output_aws_sigv4`

```

CURLcode Curl_output_aws_sigv4(struct Curl_easy *data, bool proxy)
{
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Curl_raw_toupper`

```
  Curl_strntolower(provider1, provider1, strlen(provider1));
  provider1[0] = Curl_raw_toupper(provider1[0]);

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Curl_safefree`

```

  Curl_safefree(data->state.aptr.userpwd);
  data->state.aptr.userpwd = auth_headers;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Curl_sha256it`

```
  }
  result = Curl_sha256it(sha_hash, (const unsigned char *) post_data,
                         post_data_len);
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Curl_slist_append_nodup`

```
    dupdata[sep - l->data] = ':';
    tmp_head = Curl_slist_append_nodup(head, dupdata);
    if(!tmp_head) {
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Curl_strntolower`

```
    size_t colon = strcspn(l->data, ":");
    Curl_strntolower(l->data, l->data, colon);

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Curl_strntoupper`

```
  /* provider 0 uppercase */
  Curl_strntoupper(provider0, provider0, strlen(provider0));

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `calc_payload_hash`

```

static CURLcode calc_payload_hash(struct Curl_easy *data,
                                  unsigned char *sha_hash, char *sha_hex)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `calc_s3_payload_hash`

```

static CURLcode calc_s3_payload_hash(struct Curl_easy *data,
                                     Curl_HttpReq httpreq, char *provider1,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `called`

```
 * found_equals have a double meaning,
 * detect if an equal have been found when called from canon_query,
 * and mark that this function is called to...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `can`

```
                             char *content_sha256_header,
                             struct dynbuf *canonical_headers,
                             ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `cannot`

```
  if(!provider0[0]) {
    failf(data, "first aws-sigv4 provider cannot be empty");
    result = CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `canon_query`

```
 * found_equals have a double meaning,
 * detect if an equal have been found when called from canon_query,
 * and mark that this function is called to...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `canon_string`

```
 */
static CURLcode canon_string(const char *q, size_t len,
                             struct dynbuf *dq, bool *found_equals)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `canonical`

```
                             char *content_sha256_header,
                             struct dynbuf *canonical_headers,
                             ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `canonical_headers`

```
                             char *content_sha256_header,
                             struct dynbuf *canonical_headers,
                             ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `canonical_path`

```
  struct dynbuf canonical_query;
  struct dynbuf canonical_path;
  char *date_header = NULL;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `canonical_query`

```
  struct dynbuf signed_headers;
  struct dynbuf canonical_query;
  struct dynbuf canonical_path;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `canonical_request`

```
  char content_sha256_hdr[CONTENT_SHA256_HDR_LEN + 2] = ""; /* add \r\n */
  char *canonical_request = NULL;
  char *request_type = NULL;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `canonicalization`

```
  if(*content_sha256_hdr) {
    /* make_headers() needed this without the \r\n for canonicalization */
    size_t hdrlen = strlen(content_sha256_hdr);
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `case`

```
#include "urldata.h"
#include "strcase.h"
#include "strdup.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `change`

```
     added to this list but in the format that they will be sent, ie the
     semi-colon is changed to a colon for format 'name:'.

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `changed`

```
     added to this list but in the format that they will be sent, ie the
     semi-colon is changed to a colon for format 'name:'.

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `char`

```
    result = Curl_hmacit(Curl_HMAC_SHA256,     \
                         (unsigned char *)k,   \
                         kl,                   \
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `clock`

```
  const char *hostname = conn->host.name;
  time_t clock;
  struct tm tm;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `code`

```

/* hex-encoded with trailing null */
#define SHA256_HEX_LENGTH (2 * SHA256_DIGEST_LENGTH + 1)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `colon`

```
    char *store;
    size_t colon = strcspn(l->data, ":");
    Curl_strntolower(l->data, l->data, colon);
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `compare_func`

```

static int compare_func(const void *a, const void *b)
{
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `compute`

```
 * detect if an equal have been found when called from canon_query,
 * and mark that this function is called to compute the path,
 * if found_equals i...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `conn`

```
  CURLcode result = CURLE_OUT_OF_MEMORY;
  struct connectdata *conn = data->conn;
  size_t len;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `connectdata`

```
  CURLcode result = CURLE_OUT_OF_MEMORY;
  struct connectdata *conn = data->conn;
  size_t len;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `consecutive`

```
      if(space) {
        /* replace any number of consecutive whitespace with a single space,
           unless at the end of the string, then nothin...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `const`

```

static char *find_date_hdr(struct Curl_easy *data, const char *sig_hdr)
{
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `content`

```
                             char **date_header,
                             char *content_sha256_header,
                             struct dynbuf ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `content_sha256_hdr`

```
  char sha_hex[SHA256_HEX_LENGTH];
  char content_sha256_hdr[CONTENT_SHA256_HDR_LEN + 2] = ""; /* add \r\n */
  char *canonical_request = NULL;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `content_sha256_header`

```
                             char **date_header,
                             char *content_sha256_header,
                             struct dynbuf ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `continue`

```
    if(!*value)
      continue;
    ++value;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `credential_scope`

```
  char *request_type = NULL;
  char *credential_scope = NULL;
  char *str_to_sign = NULL;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `curl_maprintf`

```
    head = tmp_head;
    *date_header = curl_maprintf("%s: %s\r\n", date_hdr_key, timestamp);
  }
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `curl_sha256`

```
#include "http_aws_sigv4.h"
#include "curl_sha256.h"
#include "transfer.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `curl_slist`

```
/* remove whitespace, and lowercase all headers */
static void trim_headers(struct curl_slist *head)
{
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `curl_slist_append`

```

    head = curl_slist_append(NULL, full_host);
    if(!head)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `curl_slist_free_all`

```
fail:
  curl_slist_free_all(head);

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)


## D

### `DATE_FULL_HDR_LEN`

```
/* string been x-PROVIDER-date:TIMESTAMP, I need +1 for ':' */
#define DATE_FULL_HDR_LEN (DATE_HDR_KEY_LEN + TIMESTAMP_SIZE + 1)

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `DATE_HDR_KEY_LEN`

```

#define DATE_HDR_KEY_LEN (MAX_SIGV4_LEN + sizeof("X--Date"))

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `DEBUGASSERT`

```
    size_t len = sizeof(S3_UNSIGNED_PAYLOAD) - 1;
    DEBUGASSERT(len < SHA256_HEX_LENGTH); /* 16 < 65 */
    memcpy(sha_hex, S3_UNSIGNED_PAYLOAD, len...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `DEBUGBUILD`

```

#ifdef DEBUGBUILD
  {
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `DEBUGF`

```

  DEBUGF(infof(data, "Canonical request: %s", canonical_request));

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Date`

```
    return tmp;
  return Curl_checkheaders(data, STRCONST("Date"));
}
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `data`

```

#include "urldata.h"
#include "strcase.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `date`

```
#include "transfer.h"
#include "parsedate.h"
#include "sendf.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `date_full_hdr`

```
  char date_hdr_key[DATE_HDR_KEY_LEN];
  char date_full_hdr[DATE_FULL_HDR_LEN];
  struct curl_slist *head = NULL;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `date_hdr_key`

```
{
  char date_hdr_key[DATE_HDR_KEY_LEN];
  char date_full_hdr[DATE_FULL_HDR_LEN];
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `date_header`

```
                             char *provider1,
                             char **date_header,
                             char *content_sha256_heade...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `default`

```
        break;
      default: {
        const char hex[] = "0123456789ABCDEF";
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `define`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_AWS)

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_AWS)

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `detect`

```
 * found_equals have a double meaning,
 * detect if an equal have been found when called from canon_query,
 * and mark that this function is called to...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `digit`

```
        else
          /* '%' without a following two-digit hex, encode it */
          result = Curl_dyn_addn(dq, "%25", 3);
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `done`

```
  data->state.aptr.userpwd = auth_headers;
  data->state.authhost.done = TRUE;
  result = CURLE_OK;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `double`

```
/**
 * found_equals have a double meaning,
 * detect if an equal have been found when called from canon_query,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `dst`

```

static void sha256_to_hex(char *dst, unsigned char *sha)
{
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `dupdata`

```
  for(l = data->set.headers; l; l = l->next) {
    char *dupdata, *ptr;
    char *sep = strchr(l->data, ':');
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `dynbuf`

```
                             char *content_sha256_header,
                             struct dynbuf *canonical_headers,
                             ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `element`

```
  const struct pair *bb = b;
  /* If one element is empty, the other is always sorted higher */
  if(aa->len == 0)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `else`

```
      }
      else
        *store++ = *value++;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `empty`

```
{
  bool empty_method = (httpreq == HTTPREQ_GET || httpreq == HTTPREQ_HEAD);
  /* The request method or filesize indicate no request payload */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `empty_method`

```
{
  bool empty_method = (httpreq == HTTPREQ_GET || httpreq == HTTPREQ_HEAD);
  /* The request method or filesize indicate no request payload */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `empty_payload`

```
  /* The request method or filesize indicate no request payload */
  bool empty_payload = (empty_method || data->set.filesize == 0);
  /* The POST pay...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `encode`

```

/* hex-encoded with trailing null */
#define SHA256_HEX_LENGTH (2 * SHA256_DIGEST_LENGTH + 1)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `encoded`

```

/* hex-encoded with trailing null */
#define SHA256_HEX_LENGTH (2 * SHA256_DIGEST_LENGTH + 1)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `end`

```
#include "parsedate.h"
#include "sendf.h"
#include "escape.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `endif`

```
  clock = time(NULL);
#endif
  result = Curl_gmtime(clock, &tm);
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `endp`

```
    char *value;
    char *endp;
    value = strchr(*date_header, ':');
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `entry`

```
  CURLcode result = CURLE_OK;
  int entry = 0;
  int i;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `equal`

```
/**
 * found_equals have a double meaning,
 * detect if an equal have been found when called from canon_query,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `equals`

```
/**
 * found_equals have a double meaning,
 * detect if an equal have been found when called from canon_query,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `escape`

```
#include "sendf.h"
#include "escape.h"

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `excluding`

```
    if(amp)
      ap->len = amp - p; /* excluding the ampersand */
    else {
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)


## F

### `FQDN`

```
#define MAX_HOST_LEN 255
/* FQDN + host: */
#define FULL_HOST_LEN (MAX_HOST_LEN + sizeof("host:"))
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `FULL_HOST_LEN`

```
/* FQDN + host: */
#define FULL_HOST_LEN (MAX_HOST_LEN + sizeof("host:"))

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Fall`

```
  else {
    /* Fall back to s3's UNSIGNED-PAYLOAD */
    size_t len = sizeof(S3_UNSIGNED_PAYLOAD) - 1;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `For`

```
   * Google allows using RSA key instead of HMAC, so this code might change
   * in the future. For now we only support HMAC.
   */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `fail`

```
    if(result) {                               \
      goto fail;                               \
    }                                          \
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `failf`

```
    /* too many query pairs for us */
    failf(data, "aws-sigv4: too many query pairs in URL");
    return CURLE_URL_MALFORMAT;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `false`

```
    const char *q = ap->p;
    bool found_equals = false;
    if(!ap->len)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `filesize`

```
  bool empty_method = (httpreq == HTTPREQ_GET || httpreq == HTTPREQ_HEAD);
  /* The request method or filesize indicate no request payload */
  bool e...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `find_date_hdr`

```

static char *find_date_hdr(struct Curl_easy *data, const char *sig_hdr)
{
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `first`

```
  /* provider1 lowercase */
  Curl_strntolower(provider1, provider1, 1); /* first byte only */
  msnprintf(date_full_hdr, DATE_FULL_HDR_LEN,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `following`

```
      case '%':
        /* uppercase the following if hexadecimal */
        if(ISXDIGIT(q[1]) && ISXDIGIT(q[2])) {
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `for`

```
  struct curl_slist *l;
  for(l = head; l; l = l->next) {
    char *value; /* to read from */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `force_timestamp`

```
  {
    char *force_timestamp = getenv("CURL_FORCETIME");
    if(force_timestamp)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `format`

```

     user headers in format 'name:' with no value are used to signal that an
     internal header of that name should be removed. those user headers ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `found`

```
/**
 * found_equals have a double meaning,
 * detect if an equal have been found when called from canon_query,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `found_equals`

```
/**
 * found_equals have a double meaning,
 * detect if an equal have been found when called from canon_query,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `free`

```
    if(!tmp_head) {
      free(dupdata);
      goto fail;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `from`

```
  for(l = head; l; l = l->next) {
    char *value; /* to read from */
    char *store;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `full_host`

```
  if(!Curl_checkheaders(data, STRCONST("Host"))) {
    char full_host[FULL_HOST_LEN + 1];

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `function`

```
 * detect if an equal have been found when called from canon_query,
 * and mark that this function is called to compute the path,
 * if found_equals i...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `future`

```
   * Google allows using RSA key instead of HMAC, so this code might change
   * in the future. For now we only support HMAC.
   */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)


## G

### `GOOG`

```
   * Parameters parsing
   * Google and Outscale use the same OSC or GOOG,
   * but Amazon uses AWS and AMZ for header arguments.
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Google`

```
   * Parameters parsing
   * Google and Outscale use the same OSC or GOOG,
   * but Amazon uses AWS and AMZ for header arguments.
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `getenv`

```
  {
    char *force_timestamp = getenv("CURL_FORCETIME");
    if(force_timestamp)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `goto`

```
    if(result) {                               \
      goto fail;                               \
    }                                          \
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)


## H

### `HMAC`

```

#define HMAC_SHA256(k, kl, d, dl, o)           \
  do {                                         \
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `HMAC_SHA256`

```

#define HMAC_SHA256(k, kl, d, dl, o)           \
  do {                                         \
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `HTTPREQ_GET`

```
{
  bool empty_method = (httpreq == HTTPREQ_GET || httpreq == HTTPREQ_HEAD);
  /* The request method or filesize indicate no request payload */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `HTTPREQ_HEAD`

```
{
  bool empty_method = (httpreq == HTTPREQ_GET || httpreq == HTTPREQ_HEAD);
  /* The request method or filesize indicate no request payload */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `HTTPREQ_POST`

```
  /* The POST payload is in memory */
  bool post_payload = (httpreq == HTTPREQ_POST && data->set.postfields);
  CURLcode ret = CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `HTTPRequestMethod`

```
  canonical_request =
    curl_maprintf("%s\n" /* HTTPRequestMethod */
                  "%s\n" /* CanonicalURI */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `HashedCanonicalRequest`

```
                              "%s\n" /* CredentialScope */
                              "%s",  /* HashedCanonicalRequest in hex */
                  ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `HashedRequestPayload`

```
                  "%s\n" /* SignedHeaders */
                  "%.*s",  /* HashedRequestPayload in hex */
                  method,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Host`

```

  if(!Curl_checkheaders(data, STRCONST("Host"))) {
    char full_host[FULL_HOST_LEN + 1];
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `handles`

```
  /* copy user headers to our header list. the logic is based on how http.c
     handles user headers.

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `hash`

```

/* try to parse a payload hash from the content-sha256 header */
static char *parse_content_sha_hdr(struct Curl_easy *data,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `hdrlen`

```
    /* make_headers() needed this without the \r\n for canonicalization */
    size_t hdrlen = strlen(content_sha256_hdr);
    DEBUGASSERT(hdrlen + 3 ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `head`

```
{
  char *tmp = Curl_checkheaders(data, sig_hdr, strlen(sig_hdr));

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `header`

```
{
  char *tmp = Curl_checkheaders(data, sig_hdr, strlen(sig_hdr));

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `headers`

```
{
  char *tmp = Curl_checkheaders(data, sig_hdr, strlen(sig_hdr));

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `here`

```

  /* we init those buffers here, so goto fail will free initialized dynbuf */
  Curl_dyn_init(&canonical_headers, CURL_MAX_HTTP_HEADER);
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `hex`

```

/* hex-encoded with trailing null */
#define SHA256_HEX_LENGTH (2 * SHA256_DIGEST_LENGTH + 1)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `hexadecimal`

```
      case '%':
        /* uppercase the following if hexadecimal */
        if(ISXDIGIT(q[1]) && ISXDIGIT(q[2])) {
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `higher`

```
  const struct pair *bb = b;
  /* If one element is empty, the other is always sorted higher */
  if(aa->len == 0)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `host`

```
#define MAX_HOST_LEN 255
/* FQDN + host: */
#define FULL_HOST_LEN (MAX_HOST_LEN + sizeof("host:"))
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `hostdot`

```
  if(!service[0]) {
    char *hostdot = strchr(hostname, '.');
    if(!hostdot) {
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `hostname`

```
static CURLcode make_headers(struct Curl_easy *data,
                             const char *hostname,
                             char *timestamp,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `hostreg`

```
      const char *reg = hostdot + 1;
      const char *hostreg = strchr(reg, '.');
      if(!hostreg) {
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `how`

```

  /* copy user headers to our header list. the logic is based on how http.c
     handles user headers.
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `http_aws_sigv4`

```
#include "strdup.h"
#include "http_aws_sigv4.h"
#include "curl_sha256.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `httpreq`

```
static CURLcode calc_s3_payload_hash(struct Curl_easy *data,
                                     Curl_HttpReq httpreq, char *provider1,
             ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)


## I

### `ISALNUM`

```
    endp = value;
    while(*endp && ISALNUM(*endp))
      ++endp;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `ISBLANK`

```
    /* skip leading whitespace */
    while(*value && ISBLANK(*value))
      value++;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `ISSPACE`

```
      continue;
    for(ptr = sep + 1; ISSPACE(*ptr); ++ptr)
      ;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `ISXDIGIT`

```
        /* uppercase the following if hexadecimal */
        if(ISXDIGIT(q[1]) && ISXDIGIT(q[2])) {
          char tmp[3]="%";
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `ifdef`

```

#ifdef DEBUGBUILD
  {
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `includes`

```
                                * user-specified (using CURLOPT_HTTPHEADER).
                                * date_header includes \r\n
             ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `indicate`

```
  bool empty_method = (httpreq == HTTPREQ_GET || httpreq == HTTPREQ_HEAD);
  /* The request method or filesize indicate no request payload */
  bool e...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `infof`

```

    infof(data, "aws_sigv4: picked service %s from host", service);

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `init`

```

  /* we init those buffers here, so goto fail will free initialized dynbuf */
  Curl_dyn_init(&canonical_headers, CURL_MAX_HTTP_HEADER);
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `initialized`

```

  /* we init those buffers here, so goto fail will free initialized dynbuf */
  Curl_dyn_init(&canonical_headers, CURL_MAX_HTTP_HEADER);
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `insert`

```
    if(!result && i < entry - 1) {
      /* insert ampersands between query pairs */
      result = Curl_dyn_addn(dq, "&", 1);
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `instead`

```
  /*
   * Google allows using RSA key instead of HMAC, so this code might change
   * in the future. For now we only support HMAC.
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `internal`

```
     user headers in format 'name:' with no value are used to signal that an
     internal header of that name should be removed. those user headers a...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `key`

```
{
  char date_hdr_key[DATE_HDR_KEY_LEN];
  char date_full_hdr[DATE_FULL_HDR_LEN];
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `key_len`

```
  char key[CONTENT_SHA256_KEY_LEN];
  size_t key_len;
  char *value;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `know`

```
  if(empty_payload || post_payload) {
    /* Calculate a real hash when we know the request payload */
    ret = calc_payload_hash(data, sha_hash, sha...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `leading`

```

    /* skip leading whitespace */
    while(*value && ISBLANK(*value))
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `len`

```
{
  char *tmp = Curl_checkheaders(data, sig_hdr, strlen(sig_hdr));

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `length`

```

/* maximum length for the aws sivg4 parts */
#define MAX_SIGV4_LEN 64
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `like`

```
  /* AWS S3 requires a x-amz-content-sha256 header, and supports special
   * values like UNSIGNED-PAYLOAD */
  sign_as_s3 = (strcasecompare(provider0...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `list`

```

#include "slist.h"

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `logic`

```

  /* copy user headers to our header list. the logic is based on how http.c
     handles user headers.
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `long`

```

     No string can be longer than N bytes of non-whitespace
  */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `longer`

```

     No string can be longer than N bytes of non-whitespace
  */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `lowercase`

```

/* remove whitespace, and lowercase all headers */
static void trim_headers(struct curl_slist *head)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)


## M

### `MAX_HOST_LEN`

```

#define MAX_HOST_LEN 255
/* FQDN + host: */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `MAX_QUERYPAIRS`

```

#define MAX_QUERYPAIRS 64

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `MAX_SIGV4_LEN`

```
/* maximum length for the aws sivg4 parts */
#define MAX_SIGV4_LEN 64
#define MAX_SIGV4_LEN_TXT "64"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `MAX_SIGV4_LEN_TXT`

```
#define MAX_SIGV4_LEN 64
#define MAX_SIGV4_LEN_TXT "64"

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `make_headers`

```
/* timestamp should point to a buffer of at last TIMESTAMP_SIZE bytes */
static CURLcode make_headers(struct Curl_easy *data,
                        ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `manner`

```

  /* alpha-sort in a case sensitive manner */
  do {
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `many`

```
  if(entry == MAX_QUERYPAIRS) {
    /* too many query pairs for us */
    failf(data, "aws-sigv4: too many query pairs in URL");
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `mark`

```
 * detect if an equal have been found when called from canon_query,
 * and mark that this function is called to compute the path,
 * if found_equals i...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `maximum`

```

/* maximum length for the aws sivg4 parts */
#define MAX_SIGV4_LEN 64
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `meaning`

```
/**
 * found_equals have a double meaning,
 * detect if an equal have been found when called from canon_query,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `memcpy`

```
    if((endp - value) == TIMESTAMP_SIZE - 1) {
      memcpy(timestamp, value, TIMESTAMP_SIZE - 1);
      timestamp[TIMESTAMP_SIZE - 1] = 0;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `method`

```
{
  bool empty_method = (httpreq == HTTPREQ_GET || httpreq == HTTPREQ_HEAD);
  /* The request method or filesize indicate no request payload */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `mid`

```

  /* provider1 mid */
  Curl_strntolower(provider1, provider1, strlen(provider1));
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `might`

```
  /*
   * Google allows using RSA key instead of HMAC, so this code might change
   * in the future. For now we only support HMAC.
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `missing`

```
    if(!hostdot) {
      failf(data, "aws-sigv4: service missing in parameters and hostname");
      result = CURLE_URL_MALFORMAT;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `most`

```
   * but Amazon uses AWS and AMZ for header arguments.
   * AWS is the default because most of non-amazon providers
   * are still using aws:amz as a ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `msnprintf`

```

  msnprintf(date_hdr_key, DATE_HDR_KEY_LEN, "X-%s-Date", provider1);

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `must`

```
      strcpy(full_host, data->state.aptr.host);
      /* remove /r/n as the separator for canonical request must be '\n' */
      pos = strcspn(full_h...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)


## N

### `NULL`

```
  char date_full_hdr[DATE_FULL_HDR_LEN];
  struct curl_slist *head = NULL;
  struct curl_slist *tmp_head = NULL;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `name`

```
static CURLcode make_headers(struct Curl_easy *data,
                             const char *hostname,
                             char *timestamp,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `need`

```

/* string been x-PROVIDER-date:TIMESTAMP, I need +1 for ':' */
#define DATE_FULL_HDR_LEN (DATE_HDR_KEY_LEN + TIMESTAMP_SIZE + 1)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `needed`

```
  if(*content_sha256_hdr) {
    /* make_headers() needed this without the \r\n for canonicalization */
    size_t hdrlen = strlen(content_sha256_hdr);
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `next`

```
  struct curl_slist *l;
  for(l = head; l; l = l->next) {
    char *value; /* to read from */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `non`

```
                             char *content_sha256_header,
                             struct dynbuf *canonical_headers,
                             ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `not`

```
        /* replace any number of consecutive whitespace with a single space,
           unless at the end of the string, then nothing */
        if(*v...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `nothing`

```
        /* replace any number of consecutive whitespace with a single space,
           unless at the end of the string, then nothing */
        if(*v...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `now`

```
  if(empty_payload || post_payload) {
    /* Calculate a real hash when we know the request payload */
    ret = calc_payload_hash(data, sha_hash, sha...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `null`

```

/* hex-encoded with trailing null */
#define SHA256_HEX_LENGTH (2 * SHA256_DIGEST_LENGTH + 1)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `number`

```
      if(space) {
        /* replace any number of consecutive whitespace with a single space,
           unless at the end of the string, then nothin...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)


## O

### `OSC`

```
   * Parameters parsing
   * Google and Outscale use the same OSC or GOOG,
   * but Amazon uses AWS and AMZ for header arguments.
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Outscale`

```
   * Parameters parsing
   * Google and Outscale use the same OSC or GOOG,
   * but Amazon uses AWS and AMZ for header arguments.
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `one`

```
  const struct pair *bb = b;
  /* If one element is empty, the other is always sorted higher */
  if(aa->len == 0)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `only`

```
  /* provider1 lowercase */
  Curl_strntolower(provider1, provider1, 1); /* first byte only */
  msnprintf(date_full_hdr, DATE_FULL_HDR_LEN,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `optional`

```
                               "%s"
                               "%s", /* optional sha256 header includes \r\n */
                               pro...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `other`

```
  const struct pair *bb = b;
  /* If one element is empty, the other is always sorted higher */
  if(aa->len == 0)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `our`

```

  /* copy user headers to our header list. the logic is based on how http.c
     handles user headers.
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `out`

```

     user headers with a value of whitespace only, or without a colon or
     semi-colon, are not added to this list.
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)


## P

### `PAYLOAD`

```

#define S3_UNSIGNED_PAYLOAD "UNSIGNED-PAYLOAD"

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `POST`

```
  bool empty_payload = (empty_method || data->set.filesize == 0);
  /* The POST payload is in memory */
  bool post_payload = (httpreq == HTTPREQ_POST...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `PROVIDER`

```

/* string been x-PROVIDER-date:TIMESTAMP, I need +1 for ':' */
#define DATE_FULL_HDR_LEN (DATE_HDR_KEY_LEN + TIMESTAMP_SIZE + 1)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Parameters`

```
  /*
   * Parameters parsing
   * Google and Outscale use the same OSC or GOOG,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `pair`

```

struct pair {
  const char *p;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `pairs`

```

  /* sort the name=value pairs first */
  do {
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `parameters`

```
    if(!hostdot) {
      failf(data, "aws-sigv4: service missing in parameters and hostname");
      result = CURLE_URL_MALFORMAT;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `parse`

```
#include "transfer.h"
#include "parsedate.h"
#include "sendf.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `parse_content_sha_hdr`

```
/* try to parse a payload hash from the content-sha256 header */
static char *parse_content_sha_hdr(struct Curl_easy *data,
                          ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `parsedate`

```
#include "transfer.h"
#include "parsedate.h"
#include "sendf.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `parsing`

```
  /*
   * Parameters parsing
   * Google and Outscale use the same OSC or GOOG,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `parts`

```

/* maximum length for the aws sivg4 parts */
#define MAX_SIGV4_LEN 64
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `passwd`

```
  secret = curl_maprintf("%s4%s", provider0,
                         data->state.aptr.passwd ?
                         data->state.aptr.passwd : "")...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `path`

```
 * detect if an equal have been found when called from canon_query,
 * and mark that this function is called to compute the path,
 * if found_equals i...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `payload`

```

/* try to parse a payload hash from the content-sha256 header */
static char *parse_content_sha_hdr(struct Curl_easy *data,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `payload_hash`

```

static CURLcode calc_payload_hash(struct Curl_easy *data,
                                  unsigned char *sha_hash, char *sha_hex)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `payload_hash_len`

```
  char *payload_hash = NULL;
  size_t payload_hash_len = 0;
  unsigned char sha_hash[SHA256_DIGEST_LENGTH];
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `picked`

```

    infof(data, "aws_sigv4: picked service %s from host", service);

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `point`

```

/* timestamp should point to a buffer of at last TIMESTAMP_SIZE bytes */
static CURLcode make_headers(struct Curl_easy *data,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `pos`

```
    if(data->state.aptr.host) {
      size_t pos;

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `post_data`

```
{
  const char *post_data = data->set.postfields;
  size_t post_data_len = 0;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `post_data_len`

```
  const char *post_data = data->set.postfields;
  size_t post_data_len = 0;
  CURLcode result;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `post_payload`

```
  /* The POST payload is in memory */
  bool post_payload = (httpreq == HTTPREQ_POST && data->set.postfields);
  CURLcode ret = CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `postfields`

```
{
  const char *post_data = data->set.postfields;
  size_t post_data_len = 0;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `postfieldsize`

```
  if(post_data) {
    if(data->set.postfieldsize < 0)
      post_data_len = strlen(post_data);
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `prefix`

```
   * AWS is the default because most of non-amazon providers
   * are still using aws:amz as a prefix.
   */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `present`

```
  if(Curl_checkheaders(data, STRCONST("Authorization"))) {
    /* Authorization already present, Bailing out */
    return CURLE_OK;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `provider`

```
                             char *timestamp,
                             char *provider1,
                             char **date_header,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `provider0`

```
  const char *arg;
  char provider0[MAX_SIGV4_LEN + 1]="";
  char provider1[MAX_SIGV4_LEN + 1]="";
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `provider1`

```
                             char *timestamp,
                             char *provider1,
                             char **date_header,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `provider2`

```

  /* provider1[:provider2[:region[:service]]]

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `providers`

```
   * but Amazon uses AWS and AMZ for header arguments.
   * AWS is the default because most of non-amazon providers
   * are still using aws:amz as a ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `proxy`

```

CURLcode Curl_output_aws_sigv4(struct Curl_easy *data, bool proxy)
{
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `ptr`

```

    if(data->state.aptr.host) {
      size_t pos;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)


## Q

### `qsort`

```

  qsort(&array[0], entry, sizeof(struct pair), compare_func);

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `queries`

```
    if(!result && !found_equals) {
      /* queries without value still need an equals */
      result = Curl_dyn_addn(dq, "=", 1);
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `query`

```
 * found_equals have a double meaning,
 * detect if an equal have been found when called from canon_query,
 * and mark that this function is called to...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)


## R

### `RSA`

```
  /*
   * Google allows using RSA key instead of HMAC, so this code might change
   * in the future. For now we only support HMAC.
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `RequestDateTime`

```
  str_to_sign = curl_maprintf("%s4-HMAC-SHA256\n" /* Algorithm */
                              "%s\n" /* RequestDateTime */
                         ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `read`

```
  for(l = head; l; l = l->next) {
    char *value; /* to read from */
    char *store;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `real`

```
  if(empty_payload || post_payload) {
    /* Calculate a real hash when we know the request payload */
    ret = calc_payload_hash(data, sha_hash, sha...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `reg`

```
  char provider1[MAX_SIGV4_LEN + 1]="";
  char region[MAX_SIGV4_LEN + 1]="";
  char service[MAX_SIGV4_LEN + 1]="";
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `region`

```
  char provider1[MAX_SIGV4_LEN + 1]="";
  char region[MAX_SIGV4_LEN + 1]="";
  char service[MAX_SIGV4_LEN + 1]="";
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `remove`

```

/* remove whitespace, and lowercase all headers */
static void trim_headers(struct curl_slist *head)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `removed`

```
     user headers in format 'name:' with no value are used to signal that an
     internal header of that name should be removed. those user headers a...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `replace`

```
      if(space) {
        /* replace any number of consecutive whitespace with a single space,
           unless at the end of the string, then nothin...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `request`

```
      strcpy(full_host, data->state.aptr.host);
      /* remove /r/n as the separator for canonical request must be '\n' */
      pos = strcspn(full_h...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `request_type`

```
  char *canonical_request = NULL;
  char *request_type = NULL;
  char *credential_scope = NULL;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `required`

```

  /* format the required content-sha256 header */
  msnprintf(header, CONTENT_SHA256_HDR_LEN,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `requires`

```

  /* AWS S3 requires a x-amz-content-sha256 header, and supports special
   * values like UNSIGNED-PAYLOAD */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `result`

```
  do {                                         \
    result = Curl_hmacit(Curl_HMAC_SHA256,     \
                         (unsigned char *)k,   \
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `ret`

```
  if(tmp)
    return tmp;
  return Curl_checkheaders(data, STRCONST("Date"));
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `return`

```
  if(tmp)
    return tmp;
  return Curl_checkheaders(data, STRCONST("Date"));
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)


## S

### `S3_UNSIGNED_PAYLOAD`

```

#define S3_UNSIGNED_PAYLOAD "UNSIGNED-PAYLOAD"

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `SHA256`

```

#define HMAC_SHA256(k, kl, d, dl, o)           \
  do {                                         \
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `SHA256_DIGEST_LENGTH`

```
/* hex-encoded with trailing null */
#define SHA256_HEX_LENGTH (2 * SHA256_DIGEST_LENGTH + 1)

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `SHA256_HEX_LENGTH`

```
/* hex-encoded with trailing null */
#define SHA256_HEX_LENGTH (2 * SHA256_DIGEST_LENGTH + 1)

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `STRCONST`

```
    return tmp;
  return Curl_checkheaders(data, STRCONST("Date"));
}
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `STRING_AWS_SIGV4`

```
   */
  arg = data->set.str[STRING_AWS_SIGV4] ?
    data->set.str[STRING_AWS_SIGV4] : "aws:amz";
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Sha256`

```

#define CONTENT_SHA256_KEY_LEN (MAX_SIGV4_LEN + sizeof("X--Content-Sha256"))
/* add 2 for ": " between header name and value */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Signature`

```
                               "SignedHeaders=%s, "
                               "Signature=%s\r\n"
                               /*
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `SignedHeaders`

```
                  "%s\n" /* CanonicalHeaders */
                  "%s\n" /* SignedHeaders */
                  "%.*s",  /* HashedRequestPayload in hex...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `s4_request`

```
  Curl_strntolower(provider0, provider0, strlen(provider0));
  request_type = curl_maprintf("%s4_request", provider0);
  if(!request_type)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `same`

```
   * Parameters parsing
   * Google and Outscale use the same OSC or GOOG,
   * but Amazon uses AWS and AMZ for header arguments.
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `secret`

```
  const char *user = data->state.aptr.user ? data->state.aptr.user : "";
  char *secret = NULL;
  unsigned char sign0[SHA256_DIGEST_LENGTH] = {0};
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `semi`

```
     added to this list but in the format that they will be sent, ie the
     semi-colon is changed to a colon for format 'name:'.

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `sendf`

```
#include "parsedate.h"
#include "sendf.h"
#include "escape.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `sensitive`

```

  /* alpha-sort in a case sensitive manner */
  do {
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `sent`

```
     user headers in format 'name;' with no value are used to signal that a
     header of that name with no value should be sent. those user headers ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `sep`

```
      strcpy(full_host, data->state.aptr.host);
      /* remove /r/n as the separator for canonical request must be '\n' */
      pos = strcspn(full_h...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `separator`

```
      strcpy(full_host, data->state.aptr.host);
      /* remove /r/n as the separator for canonical request must be '\n' */
      pos = strcspn(full_h...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `service`

```
  char region[MAX_SIGV4_LEN + 1]="";
  char service[MAX_SIGV4_LEN + 1]="";
  bool sign_as_s3 = false;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `sha`

```
#include "http_aws_sigv4.h"
#include "curl_sha256.h"
#include "transfer.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `sha256`

```
#include "http_aws_sigv4.h"
#include "curl_sha256.h"
#include "transfer.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `sha256_to_hex`

```

static void sha256_to_hex(char *dst, unsigned char *sha)
{
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `sha_hash`

```
static CURLcode calc_payload_hash(struct Curl_easy *data,
                                  unsigned char *sha_hash, char *sha_hex)
{
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `sha_hex`

```
static CURLcode calc_payload_hash(struct Curl_easy *data,
                                  unsigned char *sha_hash, char *sha_hex)
{
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `shorter`

```
    payload_hash = sha_hex;
    /* may be shorter than SHA256_HEX_LENGTH, like S3_UNSIGNED_PAYLOAD */
    payload_hash_len = strlen(sha_hex);
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `sig_hdr`

```

static char *find_date_hdr(struct Curl_easy *data, const char *sig_hdr)
{
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `sign0`

```
  char *secret = NULL;
  unsigned char sign0[SHA256_DIGEST_LENGTH] = {0};
  unsigned char sign1[SHA256_DIGEST_LENGTH] = {0};
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `sign1`

```
  unsigned char sign0[SHA256_DIGEST_LENGTH] = {0};
  unsigned char sign1[SHA256_DIGEST_LENGTH] = {0};
  char *auth_headers = NULL;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `sign_as_s3`

```
  char service[MAX_SIGV4_LEN + 1]="";
  bool sign_as_s3 = false;
  const char *hostname = conn->host.name;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `signal`

```

     user headers in format 'name:' with no value are used to signal that an
     internal header of that name should be removed. those user headers ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `signed_headers`

```
                             struct dynbuf *canonical_headers,
                             struct dynbuf *signed_headers)
{
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `sigv4`

```
#include "strdup.h"
#include "http_aws_sigv4.h"
#include "curl_sha256.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `single`

```
      if(space) {
        /* replace any number of consecutive whitespace with a single space,
           unless at the end of the string, then nothin...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `sivg4`

```

/* maximum length for the aws sivg4 parts */
#define MAX_SIGV4_LEN 64
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `size_t`

```
    char *store;
    size_t colon = strcspn(l->data, ":");
    Curl_strntolower(l->data, l->data, colon);
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `sizeof`

```

#define DATE_HDR_KEY_LEN (MAX_SIGV4_LEN + sizeof("X--Date"))

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `skip`

```

    /* skip leading whitespace */
    while(*value && ISBLANK(*value))
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `slist`

```

#include "slist.h"

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `sort`

```

  /* alpha-sort in a case sensitive manner */
  do {
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `sorted`

```
  const struct pair *bb = b;
  /* If one element is empty, the other is always sorted higher */
  if(aa->len == 0)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `space`

```

/* remove whitespace, and lowercase all headers */
static void trim_headers(struct curl_slist *head)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `special`

```

  /* AWS S3 requires a x-amz-content-sha256 header, and supports special
   * values like UNSIGNED-PAYLOAD */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `specified`

```
                                * date_header is added here, only if it was not
                                * user-specified (using CURLOPT_HTTPHE...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `sscanf`

```
  */
  (void)sscanf(arg, "%" MAX_SIGV4_LEN_TXT "[^:]"
               ":%" MAX_SIGV4_LEN_TXT "[^:]"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `state`

```

    if(data->state.aptr.host) {
      size_t pos;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `static`

```

static void sha256_to_hex(char *dst, unsigned char *sha)
{
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `still`

```
    if(!result && !found_equals) {
      /* queries without value still need an equals */
      result = Curl_dyn_addn(dq, "=", 1);
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `store`

```
    char *value; /* to read from */
    char *store;
    size_t colon = strcspn(l->data, ":");
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `str_to_sign`

```
  char *credential_scope = NULL;
  char *str_to_sign = NULL;
  const char *user = data->state.aptr.user ? data->state.aptr.user : "";
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `strcase`

```
#include "urldata.h"
#include "strcase.h"
#include "strdup.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `strcasecompare`

```
   * values like UNSIGNED-PAYLOAD */
  sign_as_s3 = (strcasecompare(provider0, "aws") &&
                strcasecompare(service, "s3"));
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `strchr`

```
    char *dupdata, *ptr;
    char *sep = strchr(l->data, ':');
    if(!sep)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `strcmp`

```

      if(next && strcmp(l->data, next->data) > 0) {
        char *tmp = l->data;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `strcpy`

```
      }
      strcpy(full_host, data->state.aptr.host);
      /* remove /r/n as the separator for canonical request must be '\n' */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `strcspn`

```
    char *store;
    size_t colon = strcspn(l->data, ":");
    Curl_strntolower(l->data, l->data, colon);
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `strdup`

```
#include "strcase.h"
#include "strdup.h"
#include "http_aws_sigv4.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `strftime`

```
  }
  if(!strftime(timestamp, sizeof(timestamp), "%Y%m%dT%H%M%SZ", &tm)) {
    result = CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `string`

```
        /* replace any number of consecutive whitespace with a single space,
           unless at the end of the string, then nothing */
        if(*v...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `strlen`

```
{
  char *tmp = Curl_checkheaders(data, sig_hdr, strlen(sig_hdr));

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `strncmp`

```
    return 1;
  return strncmp(aa->p, bb->p, aa->len < bb->len ? aa->len : bb->len);
}
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `struct`

```

static char *find_date_hdr(struct Curl_easy *data, const char *sig_hdr)
{
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `support`

```

  /* AWS S3 requires a x-amz-content-sha256 header, and supports special
   * values like UNSIGNED-PAYLOAD */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `supports`

```

  /* AWS S3 requires a x-amz-content-sha256 header, and supports special
   * values like UNSIGNED-PAYLOAD */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `switch`

```
    else {
      switch(*q) {
      case '-':
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)


## T

### `TIMESTAMP`

```

#define TIMESTAMP_SIZE 17

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `TIMESTAMP_SIZE`

```

#define TIMESTAMP_SIZE 17

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `TRUE`

```
  data->state.aptr.userpwd = auth_headers;
  data->state.authhost.done = TRUE;
  result = CURLE_OK;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `terminate`

```
    }
    *store = 0; /* null terminate */
  }
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `than`

```

     No string can be longer than N bytes of non-whitespace
  */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `that`

```

     user headers in format 'name:' with no value are used to signal that an
     internal header of that name should be removed. those user headers ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `then`

```
        /* replace any number of consecutive whitespace with a single space,
           unless at the end of the string, then nothing */
        if(*v...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `they`

```
     header of that name with no value should be sent. those user headers are
     added to this list but in the format that they will be sent, ie the...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `those`

```
     user headers in format 'name:' with no value are used to signal that an
     internal header of that name should be removed. those user headers a...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `time`

```

#include <time.h>

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `time_t`

```
  const char *hostname = conn->host.name;
  time_t clock;
  struct tm tm;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `timestamp`

```

/* timestamp should point to a buffer of at last TIMESTAMP_SIZE bytes */
static CURLcode make_headers(struct Curl_easy *data,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `tm`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `tmp`

```
{
  char *tmp = Curl_checkheaders(data, sig_hdr, strlen(sig_hdr));

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `tmp_head`

```
  struct curl_slist *head = NULL;
  struct curl_slist *tmp_head = NULL;
  CURLcode ret = CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `too`

```
  if(entry == MAX_QUERYPAIRS) {
    /* too many query pairs for us */
    failf(data, "aws-sigv4: too many query pairs in URL");
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `trailing`

```

/* hex-encoded with trailing null */
#define SHA256_HEX_LENGTH (2 * SHA256_DIGEST_LENGTH + 1)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `transfer`

```
#include "curl_sha256.h"
#include "transfer.h"
#include "parsedate.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `trim_headers`

```
/* remove whitespace, and lowercase all headers */
static void trim_headers(struct curl_slist *head)
{
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `true`

```
            result = Curl_dyn_addn(dq, q, 1);
            *found_equals = true;
            break;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `try`

```

/* try to parse a payload hash from the content-sha256 header */
static char *parse_content_sha_hdr(struct Curl_easy *data,
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `two`

```
        else
          /* '%' without a following two-digit hex, encode it */
          result = Curl_dyn_addn(dq, "%25", 3);
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)


## U

### `UNSIGNED`

```

#define S3_UNSIGNED_PAYLOAD "UNSIGNED-PAYLOAD"

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `URL`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_AWS)

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `unless`

```
        /* replace any number of consecutive whitespace with a single space,
           unless at the end of the string, then nothing */
        if(*v...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `unsigned`

```
    result = Curl_hmacit(Curl_HMAC_SHA256,     \
                         (unsigned char *)k,   \
                         kl,                   \
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `uppercase`

```
      case '%':
        /* uppercase the following if hexadecimal */
        if(ISXDIGIT(q[1]) && ISXDIGIT(q[2])) {
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include "strcase.h"
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `used`

```

     user headers in format 'name:' with no value are used to signal that an
     internal header of that name should be removed. those user headers ...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `user`

```

  /* copy user headers to our header list. the logic is based on how http.c
     handles user headers.
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `userpwd`

```

  Curl_safefree(data->state.aptr.userpwd);
  data->state.aptr.userpwd = auth_headers;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `uses`

```
   * Google and Outscale use the same OSC or GOOG,
   * but Amazon uses AWS and AMZ for header arguments.
   * AWS is the default because most of non-...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `using`

```
   * AWS is the default because most of non-amazon providers
   * are still using aws:amz as a prefix.
   */
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)


## V

### `value`

```
  for(l = head; l; l = l->next) {
    char *value; /* to read from */
    char *store;
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `value_len`

```
                                   const char *provider1,
                                   size_t *value_len)
{
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `values`

```
  /* AWS S3 requires a x-amz-content-sha256 header, and supports special
   * values like UNSIGNED-PAYLOAD */
  sign_as_s3 = (strcasecompare(provider0...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `void`

```

static void sha256_to_hex(char *dst, unsigned char *sha)
{
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `was`

```
                               /*
                                * date_header is added here, only if it was not
                                * us...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `when`

```
  if(empty_payload || post_payload) {
    /* Calculate a real hash when we know the request payload */
    ret = calc_payload_hash(data, sha_hash, sha...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `while`

```
    }                                          \
  } while(0)

```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `whitespace`

```

/* remove whitespace, and lowercase all headers */
static void trim_headers(struct curl_slist *head)
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_aws_sigv4_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
