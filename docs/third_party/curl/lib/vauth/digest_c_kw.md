# Keywords Index: digest.c

**Source:** `third_party/curl/lib/vauth/digest.c`
**Total Keywords:** 500

---


## A

### `ALGO_MD5`

```

#define ALGO_MD5 0
#define ALGO_MD5SESS (ALGO_MD5 | SESSION_ALGO)
```

[↑ Back to docs](digest_c_docs.md)

### `ALGO_MD5SESS`

```
#define ALGO_MD5 0
#define ALGO_MD5SESS (ALGO_MD5 | SESSION_ALGO)
#define ALGO_SHA256 2
```

[↑ Back to docs](digest_c_docs.md)

### `ALGO_SHA256`

```
#define ALGO_MD5SESS (ALGO_MD5 | SESSION_ALGO)
#define ALGO_SHA256 2
#define ALGO_SHA256SESS (ALGO_SHA256 | SESSION_ALGO)
```

[↑ Back to docs](digest_c_docs.md)

### `ALGO_SHA256SESS`

```
#define ALGO_SHA256 2
#define ALGO_SHA256SESS (ALGO_SHA256 | SESSION_ALGO)
#define ALGO_SHA512_256 4
```

[↑ Back to docs](digest_c_docs.md)

### `ALGO_SHA512_256`

```
#define ALGO_SHA256SESS (ALGO_SHA256 | SESSION_ALGO)
#define ALGO_SHA512_256 4
#define ALGO_SHA512_256SESS (ALGO_SHA512_256 | SESSION_ALGO)
```

[↑ Back to docs](digest_c_docs.md)

### `ALGO_SHA512_256SESS`

```
#define ALGO_SHA512_256 4
#define ALGO_SHA512_256SESS (ALGO_SHA512_256 | SESSION_ALGO)

```

[↑ Back to docs](digest_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](digest_c_docs.md)

### `AUTHENTICATE`

```
  char nonceCount[] = "00000001";
  char method[]     = "AUTHENTICATE";
  char qop[]        = DIGEST_QOP_VALUE_STRING_AUTH;
```

[↑ Back to docs](digest_c_docs.md)

### `Add`

```

  /* Add the optional fields */
  if(digest->opaque) {
```

[↑ Back to docs](digest_c_docs.md)

### `Allow`

```

    /* Allow the list to be comma-separated */
    if(',' == *chlg)
```

[↑ Back to docs](digest_c_docs.md)

### `Append`

```
    char *opaque_quoted;
    /* Append the opaque */
    opaque_quoted = auth_digest_string_quoted(digest->opaque);
```

[↑ Back to docs](digest_c_docs.md)

### `Authorization`

```

     Authorization: Digest username="testuser", realm="testrealm", \
     nonce="1053604145", uri="/64", response="c55f7f30d83d774a3d2dcacf725abaca"
```

[↑ Back to docs](digest_c_docs.md)

### `according`

```

  /* So far so good, now calculate A1 and H(A1) according to RFC 2831 */
  ctxt = Curl_MD5_init(Curl_DIGEST_MD5);
```

[↑ Back to docs](digest_c_docs.md)

### `additional`

```

    /* Pass all additional spaces here */
    while(*chlg && ISBLANK(*chlg))
```

[↑ Back to docs](digest_c_docs.md)

### `address`

```
 * digest  [in/out] - The digest data struct being used and modified.
 * outptr  [in/out] - The address where a pointer to newly allocated memory
 *  ...
```

[↑ Back to docs](digest_c_docs.md)

### `after`

```
  if(escape)
    return FALSE; /* No character after backslash */

```

[↑ Back to docs](digest_c_docs.md)

### `alen`

```
 * alg     [in/out] - The buffer where the algorithm will be stored.
 * alen    [in]     - The length of the algorithm buffer.
 * qop     [in/out] - T...
```

[↑ Back to docs](digest_c_docs.md)

### `alg`

```

#define SESSION_ALGO 1 /* for algos with this bit set */

```

[↑ Back to docs](digest_c_docs.md)

### `algo`

```

#define SESSION_ALGO 1 /* for algos with this bit set */

```

[↑ Back to docs](digest_c_docs.md)

### `algorithm`

```
 * rlen    [in]     - The length of the realm buffer.
 * alg     [in/out] - The buffer where the algorithm will be stored.
 * alen    [in]     - The l...
```

[↑ Back to docs](digest_c_docs.md)

### `algos`

```

#define SESSION_ALGO 1 /* for algos with this bit set */

```

[↑ Back to docs](digest_c_docs.md)

### `all`

```

  dest = malloc(n);
  if(dest) {
```

[↑ Back to docs](digest_c_docs.md)

### `allocated`

```
 * digest  [in/out] - The digest data struct being used and modified.
 * outptr  [in/out] - The address where a pointer to newly allocated memory
 *  ...
```

[↑ Back to docs](digest_c_docs.md)

### `already`

```
 *
 * This is used internally to decode an already encoded DIGEST-MD5 challenge
 * message into the separate attributes.
```

[↑ Back to docs](digest_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](digest_c_docs.md)

### `another`

```

  /* We had a nonce since before, and we got another one now without
     'stale=true'. This means we provided bad credentials in the previous
```

[↑ Back to docs](digest_c_docs.md)

### `any`

```

  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_digest_cleanup(digest);
```

[↑ Back to docs](digest_c_docs.md)

### `aprintf`

```
  /* Generate the response */
  response = aprintf("username=\"%s\",realm=\"%s\",nonce=\"%s\","
                     "cnonce=\"%s\",nc=\"%s\",digest-u...
```

[↑ Back to docs](digest_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](digest_c_docs.md)

### `ascii`

```
#if !defined(USE_WINDOWS_SSPI)
/* Convert md5 chunk to RFC2617 (section 3.1.3) -suitable ascii string */
static void auth_digest_md5_to_ascii(unsigned...
```

[↑ Back to docs](digest_c_docs.md)

### `attributes`

```
 * This is used internally to decode an already encoded DIGEST-MD5 challenge
 * message into the separate attributes.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `auth`

```
 *
 * RFC2831 DIGEST-MD5 authentication
 * RFC7616 DIGEST-SHA256, DIGEST-SHA512-256 authentication
```

[↑ Back to docs](digest_c_docs.md)

### `auth_create_digest_http_message`

```
/*
 * auth_create_digest_http_message()
 *
```

[↑ Back to docs](digest_c_docs.md)

### `auth_decode_digest_md5_message`

```
/*
 * auth_decode_digest_md5_message()
 *
```

[↑ Back to docs](digest_c_docs.md)

### `auth_digest_get_key_value`

```
 */
static bool auth_digest_get_key_value(const char *chlg,
                                      const char *key,
```

[↑ Back to docs](digest_c_docs.md)

### `auth_digest_get_qop_values`

```

static CURLcode auth_digest_get_qop_values(const char *options, int *value)
{
```

[↑ Back to docs](digest_c_docs.md)

### `auth_digest_md5_to_ascii`

```
/* Convert md5 chunk to RFC2617 (section 3.1.3) -suitable ascii string */
static void auth_digest_md5_to_ascii(unsigned char *source, /* 16 bytes */
 ...
```

[↑ Back to docs](digest_c_docs.md)

### `auth_digest_sha256_to_ascii`

```
/* Convert sha256 or SHA-512/256 chunk to RFC7616 -suitable ascii string */
static void auth_digest_sha256_to_ascii(unsigned char *source, /* 32 bytes...
```

[↑ Back to docs](digest_c_docs.md)

### `auth_digest_string_quoted`

```
/* Perform quoted-string escaping as described in RFC2616 and its errata */
static char *auth_digest_string_quoted(const char *source)
{
```

[↑ Back to docs](digest_c_docs.md)

### `authentication`

```
 *
 * RFC2831 DIGEST-MD5 authentication
 * RFC7616 DIGEST-SHA256, DIGEST-SHA512-256 authentication
```

[↑ Back to docs](digest_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](digest_c_docs.md)


## B

### `backslash`

```
  if(escape)
    return FALSE; /* No character after backslash */

```

[↑ Back to docs](digest_c_docs.md)

### `backslashes`

```
     Digest parameters are all quoted strings. Username which is provided by
     the user will need double quotes and backslashes within it escaped.
...
```

[↑ Back to docs](digest_c_docs.md)

### `bad`

```
  /* We had a nonce since before, and we got another one now without
     'stale=true'. This means we provided bad credentials in the previous
     re...
```

[↑ Back to docs](digest_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](digest_c_docs.md)

### `before`

```
{
  bool before = FALSE; /* got a nonce before */
  bool foundAuth = FALSE;
```

[↑ Back to docs](digest_c_docs.md)

### `being`

```
 * chlg    [in]     - The challenge message.
 * digest  [in/out] - The digest data struct being used and modified.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `bit`

```

#define SESSION_ALGO 1 /* for algos with this bit set */

```

[↑ Back to docs](digest_c_docs.md)

### `bits`

```
  CURLcode result;
  unsigned char hashbuf[32]; /* 32 bytes/256 bits */
  unsigned char request_digest[65];
```

[↑ Back to docs](digest_c_docs.md)

### `body`

```

      A2 = Method ":" digest-uri-value ":" H(entity-body)

```

[↑ Back to docs](digest_c_docs.md)

### `bool`

```

bool Curl_auth_digest_get_pair(const char *str, char *value, char *content,
                               const char **endptr)
```

[↑ Back to docs](digest_c_docs.md)

### `break`

```
        }
        break;

```

[↑ Back to docs](digest_c_docs.md)

### `buffer`

```

  /* Tokenise the list of qop values. Use a temporary clone of the buffer since
     strtok_r() ruins it. */
```

[↑ Back to docs](digest_c_docs.md)

### `bufref`

```
 */
static CURLcode auth_decode_digest_md5_message(const struct bufref *chlgref,
                                               char *nonce, size_t nl...
```

[↑ Back to docs](digest_c_docs.md)

### `byte`

```
/* Convert md5 chunk to RFC2617 (section 3.1.3) -suitable ascii string */
static void auth_digest_md5_to_ascii(unsigned char *source, /* 16 bytes */
 ...
```

[↑ Back to docs](digest_c_docs.md)

### `bytes`

```
/* Convert md5 chunk to RFC2617 (section 3.1.3) -suitable ascii string */
static void auth_digest_md5_to_ascii(unsigned char *source, /* 16 bytes */
 ...
```

[↑ Back to docs](digest_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](digest_c_docs.md)

### `CURLE_BAD_CONTENT_ENCODING`

```
  if(!Curl_bufref_len(chlgref))
    return CURLE_BAD_CONTENT_ENCODING;

```

[↑ Back to docs](digest_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
#else  /* ! CURL_HAVE_SHA512_256 */
          return CURLE_NOT_BUILT_IN;
#endif /* ! CURL_HAVE_SHA512_256 */
```

[↑ Back to docs](digest_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](digest_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!tmp)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](digest_c_docs.md)

### `CURL_DISABLE_DIGEST_AUTH`

```

#ifndef CURL_DISABLE_DIGEST_AUTH

```

[↑ Back to docs](digest_c_docs.md)

### `CURL_HAVE_SHA512_256`

```
        else if(strcasecompare(content, "SHA-512-256")) {
#ifdef CURL_HAVE_SHA512_256
          digest->algo = ALGO_SHA512_256;
```

[↑ Back to docs](digest_c_docs.md)

### `CURLcode`

```

static CURLcode auth_digest_get_qop_values(const char *options, int *value)
{
```

[↑ Back to docs](digest_c_docs.md)

### `Calculate`

```

  /* Calculate size needed */
  while(*s) {
```

[↑ Back to docs](digest_c_docs.md)

### `Challenge`

```
  if(!auth_digest_get_key_value(chlg, "realm=\"", realm, rlen, '\"')) {
    /* Challenge does not have a realm, set empty string [RFC2831] page 6 */
 ...
```

[↑ Back to docs](digest_c_docs.md)

### `Clean`

```

  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_digest_cleanup(digest);
```

[↑ Back to docs](digest_c_docs.md)

### `Convert`

```
#if !defined(USE_WINDOWS_SSPI)
/* Convert md5 chunk to RFC2617 (section 3.1.3) -suitable ascii string */
static void auth_digest_md5_to_ascii(unsigned...
```

[↑ Back to docs](digest_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `Curl_DIGEST_MD5`

```
  /* So far so good, now calculate A1 and H(A1) according to RFC 2831 */
  ctxt = Curl_MD5_init(Curl_DIGEST_MD5);
  if(!ctxt)
```

[↑ Back to docs](digest_c_docs.md)

### `Curl_MD5_final`

```
                  curlx_uztoui(strlen(passwdp)));
  Curl_MD5_final(ctxt, digest);

```

[↑ Back to docs](digest_c_docs.md)

### `Curl_MD5_init`

```
  /* So far so good, now calculate A1 and H(A1) according to RFC 2831 */
  ctxt = Curl_MD5_init(Curl_DIGEST_MD5);
  if(!ctxt)
```

[↑ Back to docs](digest_c_docs.md)

### `Curl_MD5_update`

```

  Curl_MD5_update(ctxt, (const unsigned char *) userp,
                  curlx_uztoui(strlen(userp)));
```

[↑ Back to docs](digest_c_docs.md)

### `Curl_auth_build_spn`

```
  /* Generate our SPN */
  spn = Curl_auth_build_spn(service, data->conn->host.name, NULL);
  if(!spn)
```

[↑ Back to docs](digest_c_docs.md)

### `Curl_auth_create_digest_http_message`

```
/*
 * Curl_auth_create_digest_http_message()
 *
```

[↑ Back to docs](digest_c_docs.md)

### `Curl_auth_create_digest_md5_message`

```
/*
 * Curl_auth_create_digest_md5_message()
 *
```

[↑ Back to docs](digest_c_docs.md)

### `Curl_auth_decode_digest_http_message`

```
/*
 * Curl_auth_decode_digest_http_message()
 *
```

[↑ Back to docs](digest_c_docs.md)

### `Curl_auth_digest_cleanup`

```
  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_digest_cleanup(digest);

```

[↑ Back to docs](digest_c_docs.md)

### `Curl_auth_digest_get_pair`

```

bool Curl_auth_digest_get_pair(const char *str, char *value, char *content,
                               const char **endptr)
```

[↑ Back to docs](digest_c_docs.md)

### `Curl_auth_is_digest_supported`

```
/*
 * Curl_auth_is_digest_supported()
 *
```

[↑ Back to docs](digest_c_docs.md)

### `Curl_base64_encode`

```

    result = Curl_base64_encode(cnoncebuf, strlen(cnoncebuf),
                                &cnonce, &cnonce_sz);
```

[↑ Back to docs](digest_c_docs.md)

### `Curl_bufref_len`

```
  /* Ensure we have a valid challenge message */
  if(!Curl_bufref_len(chlgref))
    return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](digest_c_docs.md)

### `Curl_bufref_ptr`

```
{
  const char *chlg = (const char *) Curl_bufref_ptr(chlgref);

```

[↑ Back to docs](digest_c_docs.md)

### `Curl_bufref_set`

```
  /* Return the response. */
  Curl_bufref_set(out, response, strlen(response), curl_free);
  return result;
```

[↑ Back to docs](digest_c_docs.md)

### `Curl_easy`

```
 */
CURLcode Curl_auth_create_digest_md5_message(struct Curl_easy *data,
                                             const struct bufref *chlg,
```

[↑ Back to docs](digest_c_docs.md)

### `Curl_md5it`

```
                                           auth_digest_md5_to_ascii,
                                           Curl_md5it);

```

[↑ Back to docs](digest_c_docs.md)

### `Curl_rand_hex`

```
  /* Generate 32 random hex chars, 32 bytes + 1 null-termination */
  result = Curl_rand_hex(data, (unsigned char *)cnonce, sizeof(cnonce));
  if(resu...
```

[↑ Back to docs](digest_c_docs.md)

### `Curl_safefree`

```
{
  Curl_safefree(digest->nonce);
  Curl_safefree(digest->cnonce);
```

[↑ Back to docs](digest_c_docs.md)

### `Curl_sha256it`

```
                                           auth_digest_sha256_to_ascii,
                                           Curl_sha256it);
#ifdef CURL_HAVE_SH...
```

[↑ Back to docs](digest_c_docs.md)

### `Curl_sha512_256it`

```
                                           auth_digest_sha256_to_ascii,
                                           Curl_sha512_256it);
#endif /* CURL_...
```

[↑ Back to docs](digest_c_docs.md)

### `c55f7f30d83d774a3d2dcacf725abaca`

```
     Authorization: Digest username="testuser", realm="testrealm", \
     nonce="1053604145", uri="/64", response="c55f7f30d83d774a3d2dcacf725abaca"

```

[↑ Back to docs](digest_c_docs.md)

### `calculate`

```

  /* So far so good, now calculate A1 and H(A1) according to RFC 2831 */
  ctxt = Curl_MD5_init(Curl_DIGEST_MD5);
```

[↑ Back to docs](digest_c_docs.md)

### `calculated`

```

  /* Convert calculated 16 octet hex into 32 bytes string */
  for(i = 0; i < MD5_DIGEST_LEN; i++)
```

[↑ Back to docs](digest_c_docs.md)

### `case`

```
#include "strtok.h"
#include "strcase.h"
#include "curl_printf.h"
```

[↑ Back to docs](digest_c_docs.md)

### `challenge`

```

/* Retrieves the value for a corresponding key from the challenge string
 * returns TRUE if the key could be found, FALSE if it does not exists
```

[↑ Back to docs](digest_c_docs.md)

### `char`

```

bool Curl_auth_digest_get_pair(const char *str, char *value, char *content,
                               const char **endptr)
```

[↑ Back to docs](digest_c_docs.md)

### `character`

```
  if(escape)
    return FALSE; /* No character after backslash */

```

[↑ Back to docs](digest_c_docs.md)

### `characters`

```
     de-escaped when copied from request header. cnonce is generated with
     web-safe characters. uri is already percent encoded. nc is 8 hex
     c...
```

[↑ Back to docs](digest_c_docs.md)

### `chars`

```

  /* Generate 32 random hex chars, 32 bytes + 1 null-termination */
  result = Curl_rand_hex(data, (unsigned char *)cnonce, sizeof(cnonce));
```

[↑ Back to docs](digest_c_docs.md)

### `chlg`

```
 */
static bool auth_digest_get_key_value(const char *chlg,
                                      const char *key,
```

[↑ Back to docs](digest_c_docs.md)

### `chlgref`

```
 *
 * chlgref [in]     - The challenge message.
 * nonce   [in/out] - The buffer where the nonce will be stored.
```

[↑ Back to docs](digest_c_docs.md)

### `choose`

```
        char *tok_buf = NULL;
        /* Tokenize the list and choose auth if possible, use a temporary
           clone of the buffer since strtok_r(...
```

[↑ Back to docs](digest_c_docs.md)

### `chunk`

```
#if !defined(USE_WINDOWS_SSPI)
/* Convert md5 chunk to RFC2617 (section 3.1.3) -suitable ascii string */
static void auth_digest_md5_to_ascii(unsigned...
```

[↑ Back to docs](digest_c_docs.md)

### `clean`

```
  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_digest_cleanup(digest);

```

[↑ Back to docs](digest_c_docs.md)

### `cleaned`

```
 *
 * digest    [in/out] - The digest data struct being cleaned up.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `clone`

```

  /* Tokenise the list of qop values. Use a temporary clone of the buffer since
     strtok_r() ruins it. */
```

[↑ Back to docs](digest_c_docs.md)

### `closing`

```
        if(starts_with_quote)
          return FALSE; /* No closing quote */
        c = 0;
```

[↑ Back to docs](digest_c_docs.md)

### `cnonce`

```
  int qop_values;
  char cnonce[33];
  char nonceCount[] = "00000001";
```

[↑ Back to docs](digest_c_docs.md)

### `cnonce_sz`

```
  char *cnonce = NULL;
  size_t cnonce_sz = 0;
  char *userp_quoted;
```

[↑ Back to docs](digest_c_docs.md)

### `cnoncebuf`

```
  if(!digest->cnonce) {
    char cnoncebuf[33];
    result = Curl_rand_hex(data, (unsigned char *)cnoncebuf,
```

[↑ Back to docs](digest_c_docs.md)

### `comma`

```

    /* Allow the list to be comma-separated */
    if(',' == *chlg)
```

[↑ Back to docs](digest_c_docs.md)

### `completion`

```
 * outptr  [in/out] - The address where a pointer to newly allocated memory
 *                    holding the result will be stored upon completion.
 ...
```

[↑ Back to docs](digest_c_docs.md)

### `conf`

```
#define DIGEST_QOP_VALUE_STRING_AUTH_INT  "auth-int"
#define DIGEST_QOP_VALUE_STRING_AUTH_CONF "auth-conf"
#endif
```

[↑ Back to docs](digest_c_docs.md)

### `conn`

```
  /* Generate our SPN */
  spn = Curl_auth_build_spn(service, data->conn->host.name, NULL);
  if(!spn)
```

[↑ Back to docs](digest_c_docs.md)

### `const`

```

bool Curl_auth_digest_get_pair(const char *str, char *value, char *content,
                               const char **endptr)
```

[↑ Back to docs](digest_c_docs.md)

### `contain`

```
     web-safe characters. uri is already percent encoded. nc is 8 hex
     characters. algorithm and qop with standard values only contain web-safe
  ...
```

[↑ Back to docs](digest_c_docs.md)

### `content`

```

bool Curl_auth_digest_get_pair(const char *str, char *value, char *content,
                               const char **endptr)
```

[↑ Back to docs](digest_c_docs.md)

### `continue`

```
          escape = TRUE;
          continue;
        }
```

[↑ Back to docs](digest_c_docs.md)

### `convert_to_ascii`

```
                  char **outptr, size_t *outlen,
                  void (*convert_to_ascii)(unsigned char *, unsigned char *),
                  CURLc...
```

[↑ Back to docs](digest_c_docs.md)

### `copied`

```
     realm, nonce, and opaque will need backslashes as well as they were
     de-escaped when copied from request header. cnonce is generated with
   ...
```

[↑ Back to docs](digest_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](digest_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `corresponding`

```

/* Retrieves the value for a corresponding key from the challenge string
 * returns TRUE if the key could be found, FALSE if it does not exists
```

[↑ Back to docs](digest_c_docs.md)

### `could`

```
/* Retrieves the value for a corresponding key from the challenge string
 * returns TRUE if the key could be found, FALSE if it does not exists
 */
```

[↑ Back to docs](digest_c_docs.md)

### `count`

```

    /* Increment nonce-count to use another nc value for the next request */
    digest->nc++;
```

[↑ Back to docs](digest_c_docs.md)

### `credentials`

```
  /* We had a nonce since before, and we got another one now without
     'stale=true'. This means we provided bad credentials in the previous
     re...
```

[↑ Back to docs](digest_c_docs.md)

### `ctxt`

```
  size_t i;
  struct MD5_context *ctxt;
  char *response = NULL;
```

[↑ Back to docs](digest_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `curl_base64`

```
#include "urldata.h"
#include "curl_base64.h"
#include "curl_hmac.h"
```

[↑ Back to docs](digest_c_docs.md)

### `curl_free`

```
  /* Return the response. */
  Curl_bufref_set(out, response, strlen(response), curl_free);
  return result;
```

[↑ Back to docs](digest_c_docs.md)

### `curl_hmac`

```
#include "curl_base64.h"
#include "curl_hmac.h"
#include "curl_md5.h"
```

[↑ Back to docs](digest_c_docs.md)

### `curl_md5`

```
#include "curl_hmac.h"
#include "curl_md5.h"
#include "curl_sha256.h"
```

[↑ Back to docs](digest_c_docs.md)

### `curl_memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](digest_c_docs.md)

### `curl_printf`

```
#include "strcase.h"
#include "curl_printf.h"
#include "rand.h"
```

[↑ Back to docs](digest_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](digest_c_docs.md)

### `curl_sha256`

```
#include "curl_md5.h"
#include "curl_sha256.h"
#include "curl_sha512_256.h"
```

[↑ Back to docs](digest_c_docs.md)

### `curl_sha512_256`

```
#include "curl_sha256.h"
#include "curl_sha512_256.h"
#include "vtls/vtls.h"
```

[↑ Back to docs](digest_c_docs.md)

### `curlx_uztoui`

```
  Curl_MD5_update(ctxt, (const unsigned char *) userp,
                  curlx_uztoui(strlen(userp)));
  Curl_MD5_update(ctxt, (const unsigned char *)...
```

[↑ Back to docs](digest_c_docs.md)


## D

### `DIGEST`

```
 *
 * RFC2831 DIGEST-MD5 authentication
 * RFC7616 DIGEST-SHA256, DIGEST-SHA512-256 authentication
```

[↑ Back to docs](digest_c_docs.md)

### `DIGEST_MAX_CONTENT_LENGTH`

```

  for(c = DIGEST_MAX_CONTENT_LENGTH - 1; *str && c--; str++) {
    if(!escape) {
```

[↑ Back to docs](digest_c_docs.md)

### `DIGEST_MAX_VALUE_LENGTH`

```

  for(c = DIGEST_MAX_VALUE_LENGTH - 1; (*str && (*str != '=') && c--);)
    *value++ = *str++;
```

[↑ Back to docs](digest_c_docs.md)

### `DIGEST_QOP_VALUE_AUTH`

```
#if !defined(USE_WINDOWS_SSPI)
#define DIGEST_QOP_VALUE_AUTH             (1 << 0)
#define DIGEST_QOP_VALUE_AUTH_INT         (1 << 1)
```

[↑ Back to docs](digest_c_docs.md)

### `DIGEST_QOP_VALUE_AUTH_CONF`

```
#define DIGEST_QOP_VALUE_AUTH_INT         (1 << 1)
#define DIGEST_QOP_VALUE_AUTH_CONF        (1 << 2)

```

[↑ Back to docs](digest_c_docs.md)

### `DIGEST_QOP_VALUE_AUTH_INT`

```
#define DIGEST_QOP_VALUE_AUTH             (1 << 0)
#define DIGEST_QOP_VALUE_AUTH_INT         (1 << 1)
#define DIGEST_QOP_VALUE_AUTH_CONF        (1 << ...
```

[↑ Back to docs](digest_c_docs.md)

### `DIGEST_QOP_VALUE_STRING_AUTH`

```

#define DIGEST_QOP_VALUE_STRING_AUTH      "auth"
#define DIGEST_QOP_VALUE_STRING_AUTH_INT  "auth-int"
```

[↑ Back to docs](digest_c_docs.md)

### `DIGEST_QOP_VALUE_STRING_AUTH_CONF`

```
#define DIGEST_QOP_VALUE_STRING_AUTH_INT  "auth-int"
#define DIGEST_QOP_VALUE_STRING_AUTH_CONF "auth-conf"
#endif
```

[↑ Back to docs](digest_c_docs.md)

### `DIGEST_QOP_VALUE_STRING_AUTH_INT`

```
#define DIGEST_QOP_VALUE_STRING_AUTH      "auth"
#define DIGEST_QOP_VALUE_STRING_AUTH_INT  "auth-int"
#define DIGEST_QOP_VALUE_STRING_AUTH_CONF "auth-...
```

[↑ Back to docs](digest_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `Decode`

```

  /* Decode the challenge message */
  CURLcode result = auth_decode_digest_md5_message(chlg,
```

[↑ Back to docs](digest_c_docs.md)

### `Digest`

```

  /* We got this header without a nonce, that is a bad Digest line! */
  if(!digest->nonce)
```

[↑ Back to docs](digest_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `data`

```
#include "vauth/digest.h"
#include "urldata.h"
#include "curl_base64.h"
```

[↑ Back to docs](digest_c_docs.md)

### `decode`

```
/*
 * auth_decode_digest_md5_message()
 *
```

[↑ Back to docs](digest_c_docs.md)

### `default`

```

  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_digest_cleanup(digest);
```

[↑ Back to docs](digest_c_docs.md)

### `defaults`

```

  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_digest_cleanup(digest);
```

[↑ Back to docs](digest_c_docs.md)

### `define`

```

#define SESSION_ALGO 1 /* for algos with this bit set */

```

[↑ Back to docs](digest_c_docs.md)

### `defined`

```

#if !defined(USE_WINDOWS_SSPI)
#define DIGEST_QOP_VALUE_AUTH             (1 << 0)
```

[↑ Back to docs](digest_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](digest_c_docs.md)

### `dest`

```
static void auth_digest_md5_to_ascii(unsigned char *source, /* 16 bytes */
                                     unsigned char *dest) /* 33 bytes */
{
```

[↑ Back to docs](digest_c_docs.md)

### `did`

```
        if(!starts_with_quote) {
          /* This signals the end of the content if we did not get a starting
             quote and then we do "slop...
```

[↑ Back to docs](digest_c_docs.md)

### `digest`

```
#include "vauth/vauth.h"
#include "vauth/digest.h"
#include "urldata.h"
```

[↑ Back to docs](digest_c_docs.md)

### `digestdata`

```
CURLcode Curl_auth_decode_digest_http_message(const char *chlg,
                                              struct digestdata *digest)
{
```

[↑ Back to docs](digest_c_docs.md)

### `digits`

```
  unsigned char request_digest[65];
  unsigned char ha1[65];    /* 64 digits and 1 zero byte */
  unsigned char ha2[65];    /* 64 digits and 1 zero by...
```

[↑ Back to docs](digest_c_docs.md)

### `directive`

```
  /*
    If the "qop" directive's value is "auth" or is unspecified, then A2 is:

```

[↑ Back to docs](digest_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](digest_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](digest_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](digest_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `does`

```
/* Retrieves the value for a corresponding key from the challenge string
 * returns TRUE if the key could be found, FALSE if it does not exists
 */
```

[↑ Back to docs](digest_c_docs.md)

### `done`

```
    else
      break; /* We are done here */

```

[↑ Back to docs](digest_c_docs.md)

### `double`

```
     Digest parameters are all quoted strings. Username which is provided by
     the user will need double quotes and backslashes within it escaped.
...
```

[↑ Back to docs](digest_c_docs.md)


## E

### `Ensure`

```

  /* Ensure we have a valid challenge message */
  if(!Curl_bufref_len(chlgref))
```

[↑ Back to docs](digest_c_docs.md)

### `Extract`

```

    /* Extract a value=content pair */
    if(Curl_auth_digest_get_pair(chlg, value, content, &chlg)) {
```

[↑ Back to docs](digest_c_docs.md)

### `eek`

```
  if('=' != *str++)
    /* eek, no match */
    return FALSE;
```

[↑ Back to docs](digest_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `else`

```
        }
        else
          return FALSE;
```

[↑ Back to docs](digest_c_docs.md)

### `empty`

```
  if(!auth_digest_get_key_value(chlg, "realm=\"", realm, rlen, '\"')) {
    /* Challenge does not have a realm, set empty string [RFC2831] page 6 */
 ...
```

[↑ Back to docs](digest_c_docs.md)

### `encoded`

```
 *
 * This is used internally to decode an already encoded DIGEST-MD5 challenge
 * message into the separate attributes.
```

[↑ Back to docs](digest_c_docs.md)

### `end`

```
#define DIGEST_QOP_VALUE_STRING_AUTH_CONF "auth-conf"
#endif

```

[↑ Back to docs](digest_c_docs.md)

### `end_char`

```
                                      size_t max_val_len,
                                      char end_char)
{
```

[↑ Back to docs](digest_c_docs.md)

### `endif`

```
#define DIGEST_QOP_VALUE_STRING_AUTH_CONF "auth-conf"
#endif

```

[↑ Back to docs](digest_c_docs.md)

### `endptr`

```
bool Curl_auth_digest_get_pair(const char *str, char *value, char *content,
                               const char **endptr)
{
```

[↑ Back to docs](digest_c_docs.md)

### `entity`

```

      A2 = Method ":" digest-uri-value ":" H(entity-body)

```

[↑ Back to docs](digest_c_docs.md)

### `errata`

```

/* Perform quoted-string escaping as described in RFC2616 and its errata */
static char *auth_digest_string_quoted(const char *source)
```

[↑ Back to docs](digest_c_docs.md)

### `escape`

```
  bool starts_with_quote = FALSE;
  bool escape = FALSE;

```

[↑ Back to docs](digest_c_docs.md)

### `escaped`

```
        if(starts_with_quote) {
          /* the start of an escaped quote */
          escape = TRUE;
```

[↑ Back to docs](digest_c_docs.md)

### `escaping`

```

/* Perform quoted-string escaping as described in RFC2616 and its errata */
static char *auth_digest_string_quoted(const char *source)
```

[↑ Back to docs](digest_c_docs.md)

### `evaluate`

```
 *
 * This is used to evaluate if DIGEST is supported.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `exists`

```
/* Retrieves the value for a corresponding key from the challenge string
 * returns TRUE if the key could be found, FALSE if it does not exists
 */
```

[↑ Back to docs](digest_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](digest_c_docs.md)


## F

### `FALSE`

```
  int c;
  bool starts_with_quote = FALSE;
  bool escape = FALSE;
```

[↑ Back to docs](digest_c_docs.md)

### `For`

```

  /* For test case 64 (snooped from a Mozilla 1.3a request)

```

[↑ Back to docs](digest_c_docs.md)

### `far`

```

  /* So far so good, now calculate A1 and H(A1) according to RFC 2831 */
  ctxt = Curl_MD5_init(Curl_DIGEST_MD5);
```

[↑ Back to docs](digest_c_docs.md)

### `fields`

```

  /* Add the optional fields */
  if(digest->opaque) {
```

[↑ Back to docs](digest_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](digest_c_docs.md)

### `files`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](digest_c_docs.md)

### `find_pos`

```
{
  char *find_pos;
  size_t i;
```

[↑ Back to docs](digest_c_docs.md)

### `for`

```

#define SESSION_ALGO 1 /* for algos with this bit set */

```

[↑ Back to docs](digest_c_docs.md)

### `former`

```

  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_digest_cleanup(digest);
```

[↑ Back to docs](digest_c_docs.md)

### `found`

```
/* Retrieves the value for a corresponding key from the challenge string
 * returns TRUE if the key could be found, FALSE if it does not exists
 */
```

[↑ Back to docs](digest_c_docs.md)

### `free`

```

  free(tmp);

```

[↑ Back to docs](digest_c_docs.md)

### `from`

```

/* Retrieves the value for a corresponding key from the challenge string
 * returns TRUE if the key could be found, FALSE if it does not exists
```

[↑ Back to docs](digest_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](digest_c_docs.md)


## G

### `Generate`

```

  /* Generate 32 random hex chars, 32 bytes + 1 null-termination */
  result = Curl_rand_hex(data, (unsigned char *)cnonce, sizeof(cnonce));
```

[↑ Back to docs](digest_c_docs.md)

### `Get`

```

  /* Get the qop-values from the qop-options */
  result = auth_digest_get_qop_values(qop_options, &qop_values);
```

[↑ Back to docs](digest_c_docs.md)

### `generate`

```
 *
 * This is used to generate an already encoded DIGEST-MD5 response message
 * ready for sending to the recipient.
```

[↑ Back to docs](digest_c_docs.md)

### `generated`

```
     realm, nonce, and opaque will need backslashes as well as they were
     de-escaped when copied from request header. cnonce is generated with
   ...
```

[↑ Back to docs](digest_c_docs.md)

### `get`

```

bool Curl_auth_digest_get_pair(const char *str, char *value, char *content,
                               const char **endptr)
```

[↑ Back to docs](digest_c_docs.md)

### `good`

```

  /* So far so good, now calculate A1 and H(A1) according to RFC 2831 */
  ctxt = Curl_MD5_init(Curl_DIGEST_MD5);
```

[↑ Back to docs](digest_c_docs.md)

### `got`

```
{
  bool before = FALSE; /* got a nonce before */
  bool foundAuth = FALSE;
```

[↑ Back to docs](digest_c_docs.md)


## H

### `HA1_hex`

```
  unsigned char digest[MD5_DIGEST_LEN];
  char HA1_hex[2 * MD5_DIGEST_LEN + 1];
  char HA2_hex[2 * MD5_DIGEST_LEN + 1];
```

[↑ Back to docs](digest_c_docs.md)

### `HA2_hex`

```
  char HA1_hex[2 * MD5_DIGEST_LEN + 1];
  char HA2_hex[2 * MD5_DIGEST_LEN + 1];
  char resp_hash_hex[2 * MD5_DIGEST_LEN + 1];
```

[↑ Back to docs](digest_c_docs.md)

### `HTTP`

```
 *
 * This is used to decode an HTTP DIGEST challenge message into the separate
 * attributes.
```

[↑ Back to docs](digest_c_docs.md)

### `ha1`

```
  unsigned char request_digest[65];
  unsigned char ha1[65];    /* 64 digits and 1 zero byte */
  unsigned char ha2[65];    /* 64 digits and 1 zero by...
```

[↑ Back to docs](digest_c_docs.md)

### `ha2`

```
#include "curl_md5.h"
#include "curl_sha256.h"
#include "curl_sha512_256.h"
```

[↑ Back to docs](digest_c_docs.md)

### `had`

```

  /* We had a nonce since before, and we got another one now without
     'stale=true'. This means we provided bad credentials in the previous
```

[↑ Back to docs](digest_c_docs.md)

### `handle`

```
 *
 * Returns TRUE as DIGEST as handled by libcurl.
 */
```

[↑ Back to docs](digest_c_docs.md)

### `handled`

```
 *
 * Returns TRUE as DIGEST as handled by libcurl.
 */
```

[↑ Back to docs](digest_c_docs.md)

### `hash`

```
  char HA2_hex[2 * MD5_DIGEST_LEN + 1];
  char resp_hash_hex[2 * MD5_DIGEST_LEN + 1];
  char nonce[64];
```

[↑ Back to docs](digest_c_docs.md)

### `hashbuf`

```
  CURLcode result;
  unsigned char hashbuf[32]; /* 32 bytes/256 bits */
  unsigned char request_digest[65];
```

[↑ Back to docs](digest_c_docs.md)

### `hashed`

```
    /* We do not support auth-int for PUT or POST */
    char hashed[65];
    char *hashthis2;
```

[↑ Back to docs](digest_c_docs.md)

### `hashthis`

```
  char *response = NULL;
  char *hashthis = NULL;
  char *tmp = NULL;
```

[↑ Back to docs](digest_c_docs.md)

### `hashthis2`

```
    char hashed[65];
    char *hashthis2;

```

[↑ Back to docs](digest_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](digest_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `header`

```

  /* We got this header without a nonce, that is a bad Digest line! */
  if(!digest->nonce)
```

[↑ Back to docs](digest_c_docs.md)

### `here`

```
 * chlgref [in]     - The challenge message.
 * nonce   [in/out] - The buffer where the nonce will be stored.
 * nlen    [in]     - The length of the ...
```

[↑ Back to docs](digest_c_docs.md)

### `hex`

```
  unsigned char digest[MD5_DIGEST_LEN];
  char HA1_hex[2 * MD5_DIGEST_LEN + 1];
  char HA2_hex[2 * MD5_DIGEST_LEN + 1];
```

[↑ Back to docs](digest_c_docs.md)

### `holding`

```
 * outptr  [in/out] - The address where a pointer to newly allocated memory
 *                    holding the result will be stored upon completion.
 ...
```

[↑ Back to docs](digest_c_docs.md)

### `host`

```
  /* Generate our SPN */
  spn = Curl_auth_build_spn(service, data->conn->host.name, NULL);
  if(!spn)
```

[↑ Back to docs](digest_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](digest_c_docs.md)


## I

### `ISBLANK`

```
    /* Pass all additional spaces here */
    while(*chlg && ISBLANK(*chlg))
      chlg++;
```

[↑ Back to docs](digest_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](digest_c_docs.md)

### `Increment`

```

    /* Increment nonce-count to use another nc value for the next request */
    digest->nc++;
```

[↑ Back to docs](digest_c_docs.md)

### `Initialise`

```

  /* Initialise the output */
  *value = 0;
```

[↑ Back to docs](digest_c_docs.md)

### `ifdef`

```
        else if(strcasecompare(content, "SHA-512-256")) {
#ifdef CURL_HAVE_SHA512_256
          digest->algo = ALGO_SHA512_256;
```

[↑ Back to docs](digest_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_DIGEST_AUTH

```

[↑ Back to docs](digest_c_docs.md)

### `ignore`

```

        /* Select only auth or auth-int. Otherwise, ignore */
        if(foundAuth) {
```

[↑ Back to docs](digest_c_docs.md)

### `imap`

```
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
 * out     [out]    - The result st...
```

[↑ Back to docs](digest_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](digest_c_docs.md)

### `initialise`

```

  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_digest_cleanup(digest);
```

[↑ Back to docs](digest_c_docs.md)

### `int`

```
#include "strcase.h"
#include "curl_printf.h"
#include "rand.h"
```

[↑ Back to docs](digest_c_docs.md)

### `internally`

```
 *
 * This is used internally to decode an already encoded DIGEST-MD5 challenge
 * message into the separate attributes.
```

[↑ Back to docs](digest_c_docs.md)

### `into`

```
 * This is used internally to decode an already encoded DIGEST-MD5 challenge
 * message into the separate attributes.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `its`

```

/* Perform quoted-string escaping as described in RFC2616 and its errata */
static char *auth_digest_string_quoted(const char *source)
```

[↑ Back to docs](digest_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `keep`

```

  /* If we already have received a nonce, keep that in mind */
  if(digest->nonce)
```

[↑ Back to docs](digest_c_docs.md)

### `key`

```

/* Retrieves the value for a corresponding key from the challenge string
 * returns TRUE if the key could be found, FALSE if it does not exists
```

[↑ Back to docs](digest_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](digest_c_docs.md)

### `last`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](digest_c_docs.md)

### `leftovers`

```

  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_digest_cleanup(digest);
```

[↑ Back to docs](digest_c_docs.md)

### `length`

```
 * nonce   [in/out] - The buffer where the nonce will be stored.
 * nlen    [in]     - The length of the nonce buffer.
 * realm   [in/out] - The buffe...
```

[↑ Back to docs](digest_c_docs.md)

### `libcurl`

```
 *
 * Returns TRUE as DIGEST as handled by libcurl.
 */
```

[↑ Back to docs](digest_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](digest_c_docs.md)

### `line`

```

  /* We got this header without a nonce, that is a bad Digest line! */
  if(!digest->nonce)
```

[↑ Back to docs](digest_c_docs.md)

### `list`

```

  /* Tokenise the list of qop values. Use a temporary clone of the buffer since
     strtok_r() ruins it. */
```

[↑ Back to docs](digest_c_docs.md)


## M

### `MD5`

```
 *
 * RFC2831 DIGEST-MD5 authentication
 * RFC7616 DIGEST-SHA256, DIGEST-SHA512-256 authentication
```

[↑ Back to docs](digest_c_docs.md)

### `MD5_DIGEST_LEN`

```
  char *response = NULL;
  unsigned char digest[MD5_DIGEST_LEN];
  char HA1_hex[2 * MD5_DIGEST_LEN + 1];
```

[↑ Back to docs](digest_c_docs.md)

### `MD5_context`

```
  size_t i;
  struct MD5_context *ctxt;
  char *response = NULL;
```

[↑ Back to docs](digest_c_docs.md)

### `Method`

```

      A2 = Method ":" digest-uri-value

```

[↑ Back to docs](digest_c_docs.md)

### `Mozilla`

```

  /* For test case 64 (snooped from a Mozilla 1.3a request)

```

[↑ Back to docs](digest_c_docs.md)

### `make`

```
          digest->stale = TRUE;
          digest->nc = 1; /* we make a new nonce now */
        }
```

[↑ Back to docs](digest_c_docs.md)

### `malloc`

```

  dest = malloc(n);
  if(dest) {
```

[↑ Back to docs](digest_c_docs.md)

### `match`

```
  if('=' != *str++)
    /* eek, no match */
    return FALSE;
```

[↑ Back to docs](digest_c_docs.md)

### `max_val_len`

```
                                      char *value,
                                      size_t max_val_len,
                                      cha...
```

[↑ Back to docs](digest_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](digest_c_docs.md)

### `md5`

```
#include "curl_hmac.h"
#include "curl_md5.h"
#include "curl_sha256.h"
```

[↑ Back to docs](digest_c_docs.md)

### `means`

```
  /* We had a nonce since before, and we got another one now without
     'stale=true'. This means we provided bad credentials in the previous
     re...
```

[↑ Back to docs](digest_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](digest_c_docs.md)

### `memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](digest_c_docs.md)

### `memset`

```

  memset(hashbuf, 0, sizeof(hashbuf));
  if(!digest->nc)
```

[↑ Back to docs](digest_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](digest_c_docs.md)

### `message`

```
/*
 * auth_decode_digest_md5_message()
 *
```

[↑ Back to docs](digest_c_docs.md)

### `method`

```
  char nonceCount[] = "00000001";
  char method[]     = "AUTHENTICATE";
  char qop[]        = DIGEST_QOP_VALUE_STRING_AUTH;
```

[↑ Back to docs](digest_c_docs.md)

### `mind`

```

  /* If we already have received a nonce, keep that in mind */
  if(digest->nonce)
```

[↑ Back to docs](digest_c_docs.md)

### `modified`

```
 * chlg    [in]     - The challenge message.
 * digest  [in/out] - The digest data struct being used and modified.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](digest_c_docs.md)

### `msnprintf`

```
  for(i = 0; i < 16; i++)
    msnprintf((char *) &dest[i * 2], 3, "%02x", source[i]);
}
```

[↑ Back to docs](digest_c_docs.md)

### `must`

```
  if('\"' == *str) {
    /* This starts with a quote so it must end with one as well! */
    str++;
```

[↑ Back to docs](digest_c_docs.md)


## N

### `NULL`

```
  char *token;
  char *tok_buf = NULL;

```

[↑ Back to docs](digest_c_docs.md)

### `None`

```
 *
 * Parameters: None
 *
```

[↑ Back to docs](digest_c_docs.md)

### `Now`

```

  /* Now calculate the response hash */
  ctxt = Curl_MD5_init(Curl_DIGEST_MD5);
```

[↑ Back to docs](digest_c_docs.md)

### `name`

```
 * chlg    [in]     - The challenge message.
 * userp   [in]     - The username.
 * passwdp [in]     - The user's password.
```

[↑ Back to docs](digest_c_docs.md)

### `need`

```

  /* Calculate size needed */
  while(*s) {
```

[↑ Back to docs](digest_c_docs.md)

### `needed`

```

  /* Calculate size needed */
  while(*s) {
```

[↑ Back to docs](digest_c_docs.md)

### `new`

```
          digest->stale = TRUE;
          digest->nc = 1; /* we make a new nonce now */
        }
```

[↑ Back to docs](digest_c_docs.md)

### `newly`

```
 * digest  [in/out] - The digest data struct being used and modified.
 * outptr  [in/out] - The address where a pointer to newly allocated memory
 *  ...
```

[↑ Back to docs](digest_c_docs.md)

### `next`

```

    /* Increment nonce-count to use another nc value for the next request */
    digest->nc++;
```

[↑ Back to docs](digest_c_docs.md)

### `nlen`

```
 * nonce   [in/out] - The buffer where the nonce will be stored.
 * nlen    [in]     - The length of the nonce buffer.
 * realm   [in/out] - The buffe...
```

[↑ Back to docs](digest_c_docs.md)

### `nonce`

```
 * chlgref [in]     - The challenge message.
 * nonce   [in/out] - The buffer where the nonce will be stored.
 * nlen    [in]     - The length of the ...
```

[↑ Back to docs](digest_c_docs.md)

### `nonce_quoted`

```
  char *realm_quoted;
  char *nonce_quoted;
  char *response = NULL;
```

[↑ Back to docs](digest_c_docs.md)

### `normal`

```
  digest->algo = ALGO_MD5; /* default algorithm */
  digest->stale = FALSE; /* default means normal, not stale */
  digest->userhash = FALSE;
```

[↑ Back to docs](digest_c_docs.md)

### `not`

```
        if(!starts_with_quote) {
          /* This signals the end of the content if we did not get a starting
             quote and then we do "slop...
```

[↑ Back to docs](digest_c_docs.md)

### `now`

```

  /* So far so good, now calculate A1 and H(A1) according to RFC 2831 */
  ctxt = Curl_MD5_init(Curl_DIGEST_MD5);
```

[↑ Back to docs](digest_c_docs.md)

### `null`

```
  const char *s = source;
  size_t n = 1; /* null terminator */

```

[↑ Back to docs](digest_c_docs.md)


## O

### `OUTSIDE`

```
  if(digest->algo & SESSION_ALGO) {
    /* nonce and cnonce are OUTSIDE the hash */
    tmp = aprintf("%s:%s:%s", ha1, digest->nonce, digest->cnonce);
```

[↑ Back to docs](digest_c_docs.md)

### `Otherwise`

```

        /* Select only auth or auth-int. Otherwise, ignore */
        if(foundAuth) {
```

[↑ Back to docs](digest_c_docs.md)

### `octet`

```

  /* Convert calculated 16 octet hex into 32 bytes string */
  for(i = 0; i < MD5_DIGEST_LEN; i++)
```

[↑ Back to docs](digest_c_docs.md)

### `one`

```
  if('\"' == *str) {
    /* This starts with a quote so it must end with one as well! */
    str++;
```

[↑ Back to docs](digest_c_docs.md)

### `only`

```

  /* We only support md5 sessions */
  if(strcmp(algorithm, "md5-sess") != 0)
```

[↑ Back to docs](digest_c_docs.md)

### `opaque`

```
      }
      else if(strcasecompare(value, "opaque")) {
        free(digest->opaque);
```

[↑ Back to docs](digest_c_docs.md)

### `opaque_quoted`

```
  if(digest->opaque) {
    char *opaque_quoted;
    /* Append the opaque */
```

[↑ Back to docs](digest_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](digest_c_docs.md)

### `optional`

```

  /* Add the optional fields */
  if(digest->opaque) {
```

[↑ Back to docs](digest_c_docs.md)

### `options`

```

static CURLcode auth_digest_get_qop_values(const char *options, int *value)
{
```

[↑ Back to docs](digest_c_docs.md)

### `our`

```
/* Convert md5 chunk to RFC2617 (section 3.1.3) -suitable ascii string */
static void auth_digest_md5_to_ascii(unsigned char *source, /* 16 bytes */
 ...
```

[↑ Back to docs](digest_c_docs.md)

### `out`

```

  /* Initialise the output */
  *value = 0;
```

[↑ Back to docs](digest_c_docs.md)

### `outlen`

```
 *                    holding the result will be stored upon completion.
 * outlen  [out]    - The length of the output message.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `outptr`

```
 * digest  [in/out] - The digest data struct being used and modified.
 * outptr  [in/out] - The address where a pointer to newly allocated memory
 *  ...
```

[↑ Back to docs](digest_c_docs.md)

### `output`

```

  /* Initialise the output */
  *value = 0;
```

[↑ Back to docs](digest_c_docs.md)


## P

### `POST`

```
  if(digest->qop && strcasecompare(digest->qop, "auth-int")) {
    /* We do not support auth-int for PUT or POST */
    char hashed[65];
```

[↑ Back to docs](digest_c_docs.md)

### `PUT`

```
  if(digest->qop && strcasecompare(digest->qop, "auth-int")) {
    /* We do not support auth-int for PUT or POST */
    char hashed[65];
```

[↑ Back to docs](digest_c_docs.md)

### `Parameters`

```
 *
 * Parameters:
 *
```

[↑ Back to docs](digest_c_docs.md)

### `Pass`

```

    /* Pass all additional spaces here */
    while(*chlg && ISBLANK(*chlg))
```

[↑ Back to docs](digest_c_docs.md)

### `Perform`

```

/* Perform quoted-string escaping as described in RFC2616 and its errata */
static char *auth_digest_string_quoted(const char *source)
```

[↑ Back to docs](digest_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](digest_c_docs.md)

### `page`

```
  if(!auth_digest_get_key_value(chlg, "realm=\"", realm, rlen, '\"')) {
    /* Challenge does not have a realm, set empty string [RFC2831] page 6 */
 ...
```

[↑ Back to docs](digest_c_docs.md)

### `pair`

```

bool Curl_auth_digest_get_pair(const char *str, char *value, char *content,
                               const char **endptr)
```

[↑ Back to docs](digest_c_docs.md)

### `parameters`

```

     Digest parameters are all quoted strings. Username which is provided by
     the user will need double quotes and backslashes within it escaped.
```

[↑ Back to docs](digest_c_docs.md)

### `parsing`

```
          /* This signals the end of the content if we did not get a starting
             quote and then we do "sloppy" parsing */
          c = 0; /...
```

[↑ Back to docs](digest_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](digest_c_docs.md)

### `passwd`

```
 * userp   [in]     - The username.
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
```

[↑ Back to docs](digest_c_docs.md)

### `passwdp`

```
 * userp   [in]     - The username.
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
```

[↑ Back to docs](digest_c_docs.md)

### `password`

```
 * userp   [in]     - The username.
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
```

[↑ Back to docs](digest_c_docs.md)

### `path`

```
 * request [in]     - The HTTP request.
 * uripath [in]     - The path of the HTTP uri.
 * digest  [in/out] - The digest data struct being used and mo...
```

[↑ Back to docs](digest_c_docs.md)

### `percent`

```
     de-escaped when copied from request header. cnonce is generated with
     web-safe characters. uri is already percent encoded. nc is 8 hex
     c...
```

[↑ Back to docs](digest_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](digest_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](digest_c_docs.md)

### `pointer`

```
 * digest  [in/out] - The digest data struct being used and modified.
 * outptr  [in/out] - The address where a pointer to newly allocated memory
 *  ...
```

[↑ Back to docs](digest_c_docs.md)

### `pop`

```
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
 * out     [out]    - The result st...
```

[↑ Back to docs](digest_c_docs.md)

### `possible`

```
        char *tok_buf = NULL;
        /* Tokenize the list and choose auth if possible, use a temporary
           clone of the buffer since strtok_r(...
```

[↑ Back to docs](digest_c_docs.md)

### `previous`

```
  /* We had a nonce since before, and we got another one now without
     'stale=true'. This means we provided bad credentials in the previous
     re...
```

[↑ Back to docs](digest_c_docs.md)

### `protection`

```

  /* We only support auth quality-of-protection */
  if(!(qop_values & DIGEST_QOP_VALUE_AUTH))
```

[↑ Back to docs](digest_c_docs.md)

### `protocol`

```

  /* "<algo>-sess" protocol versions require "auth" or "auth-int" qop */
  if(!digest->qop && (digest->algo & SESSION_ALGO))
```

[↑ Back to docs](digest_c_docs.md)

### `provided`

```
  /* We had a nonce since before, and we got another one now without
     'stale=true'. This means we provided bad credentials in the previous
     re...
```

[↑ Back to docs](digest_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](digest_c_docs.md)


## Q

### `qlen`

```
 * qop     [in/out] - The buffer where the qop-options will be stored.
 * qlen    [in]     - The length of the qop buffer.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `qop`

```

static CURLcode auth_digest_get_qop_values(const char *options, int *value)
{
```

[↑ Back to docs](digest_c_docs.md)

### `qop_options`

```
  char algorithm[64];
  char qop_options[64];
  int qop_values;
```

[↑ Back to docs](digest_c_docs.md)

### `qop_values`

```

static CURLcode auth_digest_get_qop_values(const char *options, int *value)
{
```

[↑ Back to docs](digest_c_docs.md)

### `quality`

```

  /* We only support auth quality-of-protection */
  if(!(qop_values & DIGEST_QOP_VALUE_AUTH))
```

[↑ Back to docs](digest_c_docs.md)

### `quote`

```
  int c;
  bool starts_with_quote = FALSE;
  bool escape = FALSE;
```

[↑ Back to docs](digest_c_docs.md)

### `quoted`

```

/* Perform quoted-string escaping as described in RFC2616 and its errata */
static char *auth_digest_string_quoted(const char *source)
```

[↑ Back to docs](digest_c_docs.md)

### `quotes`

```
     Digest parameters are all quoted strings. Username which is provided by
     the user will need double quotes and backslashes within it escaped.
...
```

[↑ Back to docs](digest_c_docs.md)


## R

### `RFC`

```
 *
 * RFC2831 DIGEST-MD5 authentication
 * RFC7616 DIGEST-SHA256, DIGEST-SHA512-256 authentication
```

[↑ Back to docs](digest_c_docs.md)

### `RFC2616`

```

/* Perform quoted-string escaping as described in RFC2616 and its errata */
static char *auth_digest_string_quoted(const char *source)
```

[↑ Back to docs](digest_c_docs.md)

### `RFC2617`

```
#if !defined(USE_WINDOWS_SSPI)
/* Convert md5 chunk to RFC2617 (section 3.1.3) -suitable ascii string */
static void auth_digest_md5_to_ascii(unsigned...
```

[↑ Back to docs](digest_c_docs.md)

### `RFC2831`

```
 *
 * RFC2831 DIGEST-MD5 authentication
 * RFC7616 DIGEST-SHA256, DIGEST-SHA512-256 authentication
```

[↑ Back to docs](digest_c_docs.md)

### `RFC7616`

```
 * RFC2831 DIGEST-MD5 authentication
 * RFC7616 DIGEST-SHA256, DIGEST-SHA512-256 authentication
 *
```

[↑ Back to docs](digest_c_docs.md)

### `Retrieve`

```

/* Retrieves the value for a corresponding key from the challenge string
 * returns TRUE if the key could be found, FALSE if it does not exists
```

[↑ Back to docs](digest_c_docs.md)

### `Retrieves`

```

/* Retrieves the value for a corresponding key from the challenge string
 * returns TRUE if the key could be found, FALSE if it does not exists
```

[↑ Back to docs](digest_c_docs.md)

### `Return`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](digest_c_docs.md)

### `Returns`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](digest_c_docs.md)

### `rand`

```
#include "curl_printf.h"
#include "rand.h"

```

[↑ Back to docs](digest_c_docs.md)

### `random`

```

  /* Generate 32 random hex chars, 32 bytes + 1 null-termination */
  result = Curl_rand_hex(data, (unsigned char *)cnonce, sizeof(cnonce));
```

[↑ Back to docs](digest_c_docs.md)

### `ready`

```
 *
 * This is used internally to decode an already encoded DIGEST-MD5 challenge
 * message into the separate attributes.
```

[↑ Back to docs](digest_c_docs.md)

### `realm`

```
 * nlen    [in]     - The length of the nonce buffer.
 * realm   [in/out] - The buffer where the realm will be stored.
 * rlen    [in]     - The lengt...
```

[↑ Back to docs](digest_c_docs.md)

### `realm_quoted`

```
  char *userp_quoted;
  char *realm_quoted;
  char *nonce_quoted;
```

[↑ Back to docs](digest_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](digest_c_docs.md)

### `recipient`

```
 * This is used to generate an already encoded DIGEST-MD5 response message
 * ready for sending to the recipient.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `request`

```
     'stale=true'. This means we provided bad credentials in the previous
     request */
  if(before && !digest->stale)
```

[↑ Back to docs](digest_c_docs.md)

### `request_digest`

```
  unsigned char hashbuf[32]; /* 32 bytes/256 bits */
  unsigned char request_digest[65];
  unsigned char ha1[65];    /* 64 digits and 1 zero byte */
```

[↑ Back to docs](digest_c_docs.md)

### `require`

```

  /* "<algo>-sess" protocol versions require "auth" or "auth-int" qop */
  if(!digest->qop && (digest->algo & SESSION_ALGO))
```

[↑ Back to docs](digest_c_docs.md)

### `resp_hash_hex`

```
  char HA2_hex[2 * MD5_DIGEST_LEN + 1];
  char resp_hash_hex[2 * MD5_DIGEST_LEN + 1];
  char nonce[64];
```

[↑ Back to docs](digest_c_docs.md)

### `response`

```
 *
 * This is used to generate an already encoded DIGEST-MD5 response message
 * ready for sending to the recipient.
```

[↑ Back to docs](digest_c_docs.md)

### `result`

```
 * service [in]     - The service type such as http, smtp, pop or imap.
 * out     [out]    - The result storage.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `return`

```
    /* eek, no match */
    return FALSE;

```

[↑ Back to docs](digest_c_docs.md)

### `returns`

```
/* Retrieves the value for a corresponding key from the challenge string
 * returns TRUE if the key could be found, FALSE if it does not exists
 */
```

[↑ Back to docs](digest_c_docs.md)

### `rlen`

```

  find_pos += strlen(key);

```

[↑ Back to docs](digest_c_docs.md)

### `ruins`

```
  /* Tokenise the list of qop values. Use a temporary clone of the buffer since
     strtok_r() ruins it. */
  tmp = strdup(options);
```

[↑ Back to docs](digest_c_docs.md)


## S

### `SESS`

```

#define SESSION_ALGO 1 /* for algos with this bit set */

```

[↑ Back to docs](digest_c_docs.md)

### `SESSION_ALGO`

```

#define SESSION_ALGO 1 /* for algos with this bit set */

```

[↑ Back to docs](digest_c_docs.md)

### `SHA`

```
 * RFC2831 DIGEST-MD5 authentication
 * RFC7616 DIGEST-SHA256, DIGEST-SHA512-256 authentication
 *
```

[↑ Back to docs](digest_c_docs.md)

### `SHA256`

```
 * RFC2831 DIGEST-MD5 authentication
 * RFC7616 DIGEST-SHA256, DIGEST-SHA512-256 authentication
 *
```

[↑ Back to docs](digest_c_docs.md)

### `SHA512`

```
 * RFC2831 DIGEST-MD5 authentication
 * RFC7616 DIGEST-SHA256, DIGEST-SHA512-256 authentication
 *
```

[↑ Back to docs](digest_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](digest_c_docs.md)

### `SPN`

```

  /* Generate our SPN */
  spn = Curl_auth_build_spn(service, data->conn->host.name, NULL);
```

[↑ Back to docs](digest_c_docs.md)

### `Select`

```

        /* Select only auth or auth-int. Otherwise, ignore */
        if(foundAuth) {
```

[↑ Back to docs](digest_c_docs.md)

### `Should`

```

  /* Should be unreachable */
  return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](digest_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](digest_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `safe`

```
     de-escaped when copied from request header. cnonce is generated with
     web-safe characters. uri is already percent encoded. nc is 8 hex
     c...
```

[↑ Back to docs](digest_c_docs.md)

### `section`

```
#if !defined(USE_WINDOWS_SSPI)
/* Convert md5 chunk to RFC2617 (section 3.1.3) -suitable ascii string */
static void auth_digest_md5_to_ascii(unsigned...
```

[↑ Back to docs](digest_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](digest_c_docs.md)

### `sending`

```
 * This is used to generate an already encoded DIGEST-MD5 response message
 * ready for sending to the recipient.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `separate`

```
 * This is used internally to decode an already encoded DIGEST-MD5 challenge
 * message into the separate attributes.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `separated`

```

    /* Allow the list to be comma-separated */
    if(',' == *chlg)
```

[↑ Back to docs](digest_c_docs.md)

### `service`

```
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
 * out     [out]    - The result st...
```

[↑ Back to docs](digest_c_docs.md)

### `sess`

```
 *
 * data    [in]     - The session handle.
 * chlg    [in]     - The challenge message.
```

[↑ Back to docs](digest_c_docs.md)

### `session`

```
 *
 * data    [in]     - The session handle.
 * chlg    [in]     - The challenge message.
```

[↑ Back to docs](digest_c_docs.md)

### `sessions`

```

  /* We only support md5 sessions */
  if(strcmp(algorithm, "md5-sess") != 0)
```

[↑ Back to docs](digest_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](digest_c_docs.md)

### `sha256`

```
#include "curl_md5.h"
#include "curl_sha256.h"
#include "curl_sha512_256.h"
```

[↑ Back to docs](digest_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](digest_c_docs.md)

### `signals`

```
        if(!starts_with_quote) {
          /* This signals the end of the content if we did not get a starting
             quote and then we do "slop...
```

[↑ Back to docs](digest_c_docs.md)

### `since`

```

  /* Tokenise the list of qop values. Use a temporary clone of the buffer since
     strtok_r() ruins it. */
```

[↑ Back to docs](digest_c_docs.md)

### `size`

```
  const char *s = source;
  size_t n = 1; /* null terminator */

```

[↑ Back to docs](digest_c_docs.md)

### `size_t`

```
  const char *s = source;
  size_t n = 1; /* null terminator */

```

[↑ Back to docs](digest_c_docs.md)

### `sizeof`

```
  CURLcode result = auth_decode_digest_md5_message(chlg,
                                                   nonce, sizeof(nonce),
                    ...
```

[↑ Back to docs](digest_c_docs.md)

### `sloppy`

```
          /* This signals the end of the content if we did not get a starting
             quote and then we do "sloppy" parsing */
          c = 0; /...
```

[↑ Back to docs](digest_c_docs.md)

### `smtp`

```
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
 * out     [out]    - The result st...
```

[↑ Back to docs](digest_c_docs.md)

### `snooped`

```

  /* For test case 64 (snooped from a Mozilla 1.3a request)

```

[↑ Back to docs](digest_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](digest_c_docs.md)

### `source`

```
/* Convert md5 chunk to RFC2617 (section 3.1.3) -suitable ascii string */
static void auth_digest_md5_to_ascii(unsigned char *source, /* 16 bytes */
 ...
```

[↑ Back to docs](digest_c_docs.md)

### `spaces`

```

    /* Pass all additional spaces here */
    while(*chlg && ISBLANK(*chlg))
```

[↑ Back to docs](digest_c_docs.md)

### `specific`

```
 *
 * This is used to clean up the digest specific data.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `specified`

```
  /*
    If the algorithm is "MD5" or unspecified (which then defaults to MD5):

```

[↑ Back to docs](digest_c_docs.md)

### `specifier`

```
      else {
        /* Unknown specifier, ignore it! */
      }
```

[↑ Back to docs](digest_c_docs.md)

### `spn`

```
  char qop[]        = DIGEST_QOP_VALUE_STRING_AUTH;
  char *spn         = NULL;

```

[↑ Back to docs](digest_c_docs.md)

### `stale`

```
      }
      else if(strcasecompare(value, "stale")) {
        if(strcasecompare(content, "true")) {
```

[↑ Back to docs](digest_c_docs.md)

### `standard`

```
     web-safe characters. uri is already percent encoded. nc is 8 hex
     characters. algorithm and qop with standard values only contain web-safe
  ...
```

[↑ Back to docs](digest_c_docs.md)

### `start`

```
  int c;
  bool starts_with_quote = FALSE;
  bool escape = FALSE;
```

[↑ Back to docs](digest_c_docs.md)

### `starting`

```
        if(!starts_with_quote) {
          /* This signals the end of the content if we did not get a starting
             quote and then we do "slop...
```

[↑ Back to docs](digest_c_docs.md)

### `starts`

```
  int c;
  bool starts_with_quote = FALSE;
  bool escape = FALSE;
```

[↑ Back to docs](digest_c_docs.md)

### `starts_with_quote`

```
  int c;
  bool starts_with_quote = FALSE;
  bool escape = FALSE;
```

[↑ Back to docs](digest_c_docs.md)

### `static`

```
/* Convert md5 chunk to RFC2617 (section 3.1.3) -suitable ascii string */
static void auth_digest_md5_to_ascii(unsigned char *source, /* 16 bytes */
 ...
```

[↑ Back to docs](digest_c_docs.md)

### `storage`

```
 * service [in]     - The service type such as http, smtp, pop or imap.
 * out     [out]    - The result storage.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `stored`

```
 * chlgref [in]     - The challenge message.
 * nonce   [in/out] - The buffer where the nonce will be stored.
 * nlen    [in]     - The length of the ...
```

[↑ Back to docs](digest_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](digest_c_docs.md)

### `strcase`

```
#include "strtok.h"
#include "strcase.h"
#include "curl_printf.h"
```

[↑ Back to docs](digest_c_docs.md)

### `strcasecompare`

```
  while(token) {
    if(strcasecompare(token, DIGEST_QOP_VALUE_STRING_AUTH))
      *value |= DIGEST_QOP_VALUE_AUTH;
```

[↑ Back to docs](digest_c_docs.md)

### `strcmp`

```
  /* We only support md5 sessions */
  if(strcmp(algorithm, "md5-sess") != 0)
    return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](digest_c_docs.md)

### `strdup`

```
     strtok_r() ruins it. */
  tmp = strdup(options);
  if(!tmp)
```

[↑ Back to docs](digest_c_docs.md)

### `string`

```
      case '\n':
        /* end of string */
        if(starts_with_quote)
```

[↑ Back to docs](digest_c_docs.md)

### `strings`

```

     Digest parameters are all quoted strings. Username which is provided by
     the user will need double quotes and backslashes within it escaped.
```

[↑ Back to docs](digest_c_docs.md)

### `strlen`

```

  find_pos += strlen(key);

```

[↑ Back to docs](digest_c_docs.md)

### `strstr`

```

  find_pos = strstr(chlg, key);
  if(!find_pos)
```

[↑ Back to docs](digest_c_docs.md)

### `strtok`

```
#include "warnless.h"
#include "strtok.h"
#include "strcase.h"
```

[↑ Back to docs](digest_c_docs.md)

### `strtok_r`

```
  /* Tokenise the list of qop values. Use a temporary clone of the buffer since
     strtok_r() ruins it. */
  tmp = strdup(options);
```

[↑ Back to docs](digest_c_docs.md)

### `struct`

```
 */
static CURLcode auth_decode_digest_md5_message(const struct bufref *chlgref,
                                               char *nonce, size_t nl...
```

[↑ Back to docs](digest_c_docs.md)

### `success`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](digest_c_docs.md)

### `such`

```
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
 * out     [out]    - The result st...
```

[↑ Back to docs](digest_c_docs.md)

### `suitable`

```
#if !defined(USE_WINDOWS_SSPI)
/* Convert md5 chunk to RFC2617 (section 3.1.3) -suitable ascii string */
static void auth_digest_md5_to_ascii(unsigned...
```

[↑ Back to docs](digest_c_docs.md)

### `support`

```
/*
 * Curl_auth_is_digest_supported()
 *
```

[↑ Back to docs](digest_c_docs.md)

### `supported`

```
/*
 * Curl_auth_is_digest_supported()
 *
```

[↑ Back to docs](digest_c_docs.md)

### `switch`

```
    if(!escape) {
      switch(*str) {
      case '\\':
```

[↑ Back to docs](digest_c_docs.md)


## T

### `TRUE`

```
    str++;
    starts_with_quote = TRUE;
  }
```

[↑ Back to docs](digest_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](digest_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](digest_c_docs.md)

### `Tokenise`

```

  /* Tokenise the list of qop values. Use a temporary clone of the buffer since
     strtok_r() ruins it. */
```

[↑ Back to docs](digest_c_docs.md)

### `Tokenize`

```
        char *tok_buf = NULL;
        /* Tokenize the list and choose auth if possible, use a temporary
           clone of the buffer since strtok_r(...
```

[↑ Back to docs](digest_c_docs.md)

### `temporary`

```

  /* Tokenise the list of qop values. Use a temporary clone of the buffer since
     strtok_r() ruins it. */
```

[↑ Back to docs](digest_c_docs.md)

### `termination`

```

  /* Generate 32 random hex chars, 32 bytes + 1 null-termination */
  result = Curl_rand_hex(data, (unsigned char *)cnonce, sizeof(cnonce));
```

[↑ Back to docs](digest_c_docs.md)

### `terminator`

```
  const char *s = source;
  size_t n = 1; /* null terminator */

```

[↑ Back to docs](digest_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](digest_c_docs.md)

### `test`

```

  /* For test case 64 (snooped from a Mozilla 1.3a request)

```

[↑ Back to docs](digest_c_docs.md)

### `testrealm`

```

     Authorization: Digest username="testuser", realm="testrealm", \
     nonce="1053604145", uri="/64", response="c55f7f30d83d774a3d2dcacf725abaca"
```

[↑ Back to docs](digest_c_docs.md)

### `testuser`

```

     Authorization: Digest username="testuser", realm="testrealm", \
     nonce="1053604145", uri="/64", response="c55f7f30d83d774a3d2dcacf725abaca"
```

[↑ Back to docs](digest_c_docs.md)

### `that`

```

  /* If we already have received a nonce, keep that in mind */
  if(digest->nonce)
```

[↑ Back to docs](digest_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](digest_c_docs.md)

### `then`

```
 *
 * RFC2831 DIGEST-MD5 authentication
 * RFC7616 DIGEST-SHA256, DIGEST-SHA512-256 authentication
```

[↑ Back to docs](digest_c_docs.md)

### `they`

```
     the user will need double quotes and backslashes within it escaped.
     realm, nonce, and opaque will need backslashes as well as they were
    ...
```

[↑ Back to docs](digest_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](digest_c_docs.md)

### `tmp`

```
{
  char *tmp;
  char *token;
```

[↑ Back to docs](digest_c_docs.md)

### `tok_buf`

```
  char *token;
  char *tok_buf = NULL;

```

[↑ Back to docs](digest_c_docs.md)

### `token`

```
  char *tmp;
  char *token;
  char *tok_buf = NULL;
```

[↑ Back to docs](digest_c_docs.md)

### `true`

```
      else if(strcasecompare(value, "stale")) {
        if(strcasecompare(content, "true")) {
          digest->stale = TRUE;
```

[↑ Back to docs](digest_c_docs.md)

### `type`

```
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
 * out     [out]    - The result st...
```

[↑ Back to docs](digest_c_docs.md)


## U

### `USE_WINDOWS_SSPI`

```

#if !defined(USE_WINDOWS_SSPI)
#define DIGEST_QOP_VALUE_AUTH             (1 << 0)
```

[↑ Back to docs](digest_c_docs.md)

### `Unknown`

```
      else {
        /* Unknown specifier, ignore it! */
      }
```

[↑ Back to docs](digest_c_docs.md)

### `Use`

```

  /* Tokenise the list of qop values. Use a temporary clone of the buffer since
     strtok_r() ruins it. */
```

[↑ Back to docs](digest_c_docs.md)

### `Username`

```

     Digest parameters are all quoted strings. Username which is provided by
     the user will need double quotes and backslashes within it escaped.
```

[↑ Back to docs](digest_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](digest_c_docs.md)

### `unq`

```

      A1 = unq(username-value) ":" unq(realm-value) ":" passwd

```

[↑ Back to docs](digest_c_docs.md)

### `unreachable`

```

  /* Should be unreachable */
  return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](digest_c_docs.md)

### `unsigned`

```
/* Convert md5 chunk to RFC2617 (section 3.1.3) -suitable ascii string */
static void auth_digest_md5_to_ascii(unsigned char *source, /* 16 bytes */
 ...
```

[↑ Back to docs](digest_c_docs.md)

### `unspecified`

```
  /*
    If the algorithm is "MD5" or unspecified (which then defaults to MD5):

```

[↑ Back to docs](digest_c_docs.md)

### `upon`

```
 * outptr  [in/out] - The address where a pointer to newly allocated memory
 *                    holding the result will be stored upon completion.
 ...
```

[↑ Back to docs](digest_c_docs.md)

### `uri`

```
  response = aprintf("username=\"%s\",realm=\"%s\",nonce=\"%s\","
                     "cnonce=\"%s\",nc=\"%s\",digest-uri=\"%s\",response=%s,"
      ...
```

[↑ Back to docs](digest_c_docs.md)

### `uripath`

```
 * request [in]     - The HTTP request.
 * uripath [in]     - The path of the HTTP uri.
 * digest  [in/out] - The digest data struct being used and mo...
```

[↑ Back to docs](digest_c_docs.md)

### `urldata`

```
#include "vauth/digest.h"
#include "urldata.h"
#include "curl_base64.h"
```

[↑ Back to docs](digest_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](digest_c_docs.md)

### `used`

```
 *
 * This is used internally to decode an already encoded DIGEST-MD5 challenge
 * message into the separate attributes.
```

[↑ Back to docs](digest_c_docs.md)

### `user`

```
 * chlg    [in]     - The challenge message.
 * userp   [in]     - The username.
 * passwdp [in]     - The user's password.
```

[↑ Back to docs](digest_c_docs.md)

### `userh`

```
      }
      else if(strcasecompare(value, "userhash")) {
        if(strcasecompare(content, "true")) {
```

[↑ Back to docs](digest_c_docs.md)

### `userhash`

```
      }
      else if(strcasecompare(value, "userhash")) {
        if(strcasecompare(content, "true")) {
```

[↑ Back to docs](digest_c_docs.md)

### `username`

```
 * chlg    [in]     - The challenge message.
 * userp   [in]     - The username.
 * passwdp [in]     - The user's password.
```

[↑ Back to docs](digest_c_docs.md)

### `userp`

```
 * chlg    [in]     - The challenge message.
 * userp   [in]     - The username.
 * passwdp [in]     - The user's password.
```

[↑ Back to docs](digest_c_docs.md)

### `userp_quoted`

```
  size_t cnonce_sz = 0;
  char *userp_quoted;
  char *realm_quoted;
```

[↑ Back to docs](digest_c_docs.md)


## V

### `valid`

```

  /* Ensure we have a valid challenge message */
  if(!Curl_bufref_len(chlgref))
```

[↑ Back to docs](digest_c_docs.md)

### `value`

```

bool Curl_auth_digest_get_pair(const char *str, char *value, char *content,
                               const char **endptr)
```

[↑ Back to docs](digest_c_docs.md)

### `values`

```

static CURLcode auth_digest_get_qop_values(const char *options, int *value)
{
```

[↑ Back to docs](digest_c_docs.md)

### `vauth`

```

#include "vauth/vauth.h"
#include "vauth/digest.h"
```

[↑ Back to docs](digest_c_docs.md)

### `versions`

```

  /* "<algo>-sess" protocol versions require "auth" or "auth-int" qop */
  if(!digest->qop && (digest->algo & SESSION_ALGO))
```

[↑ Back to docs](digest_c_docs.md)

### `void`

```
/* Convert md5 chunk to RFC2617 (section 3.1.3) -suitable ascii string */
static void auth_digest_md5_to_ascii(unsigned char *source, /* 16 bytes */
 ...
```

[↑ Back to docs](digest_c_docs.md)

### `vtls`

```
#include "curl_sha512_256.h"
#include "vtls/vtls.h"
#include "warnless.h"
```

[↑ Back to docs](digest_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](digest_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](digest_c_docs.md)

### `warnless`

```
#include "vtls/vtls.h"
#include "warnless.h"
#include "strtok.h"
```

[↑ Back to docs](digest_c_docs.md)

### `web`

```
     de-escaped when copied from request header. cnonce is generated with
     web-safe characters. uri is already percent encoded. nc is 8 hex
     c...
```

[↑ Back to docs](digest_c_docs.md)

### `well`

```
  if('\"' == *str) {
    /* This starts with a quote so it must end with one as well! */
    str++;
```

[↑ Back to docs](digest_c_docs.md)

### `were`

```
     the user will need double quotes and backslashes within it escaped.
     realm, nonce, and opaque will need backslashes as well as they were
    ...
```

[↑ Back to docs](digest_c_docs.md)

### `when`

```
     realm, nonce, and opaque will need backslashes as well as they were
     de-escaped when copied from request header. cnonce is generated with
   ...
```

[↑ Back to docs](digest_c_docs.md)

### `where`

```
 * chlgref [in]     - The challenge message.
 * nonce   [in/out] - The buffer where the nonce will be stored.
 * nlen    [in]     - The length of the ...
```

[↑ Back to docs](digest_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](digest_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
