# Keywords Index: tool_setopt.c

**Source:** `third_party/curl/src/tool_setopt.c`
**Total Keywords:** 467

---


## A

### `ADD`

```
/* Format and add code; jump to nomem on malloc error */
#define ADD(args) do { \
  ret = easysrc_add args; \
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `ADDF`

```
} while(0)
#define ADDF(args) do { \
  ret = easysrc_addf args; \
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `Avoid`

```
      CODE2("curl_mime_subparts(part%d, mime%d);", mimeno, submimeno);
      CODE1("mime%d = NULL;", submimeno);   /* Avoid freeing in CLEAN. */
    }
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `accidental`

```
  for(s = str; !result && len; s++, len--) {
    /* escape question marks as well, to prevent generating accidental
       trigraphs */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `add`

```

/* Format and add code; jump to nomem on malloc error */
#define ADD(args) do { \
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `all`

```
/* For bit masks, put combinations first, then single bits, */
/* and finally any "NONE" value. */

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `any`

```
/* Lookup tables for converting setopt values back to symbols */
/* For enums, values may be in any order. */
/* For bit masks, put combinations first...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `arg`

```
/* Format and add code; jump to nomem on malloc error */
#define ADD(args) do { \
  ret = easysrc_add args; \
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `args`

```
/* Format and add code; jump to nomem on malloc error */
#define ADD(args) do { \
  ret = easysrc_add args; \
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `avoid`

```
        result = curlx_dyn_addf(&escaped,
                                /* Octal escape to avoid >2 digit hex. */
                                (l...
```

[↑ Back to docs](tool_setopt_c_docs.md)


## B

### `back`

```

/* Lookup tables for converting setopt values back to symbols */
/* For enums, values may be in any order. */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `bit`

```
/* For enums, values may be in any order. */
/* For bit masks, put combinations first, then single bits, */
/* and finally any "NONE" value. */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `bitmasks`

```

/* setopt wrapper for bitmasks */
CURLcode tool_setopt_bitmask(CURL *curl, struct GlobalConfig *config,
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `bits`

```
/* For enums, values may be in any order. */
/* For bit masks, put combinations first, then single bits, */
/* and finally any "NONE" value. */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `blob`

```
  else {
    /* Value is a blob */
    void *pblob = va_arg(arg, void *);
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `blobs`

```

    /* blobs are never printable */
    if(pblob) {
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `bool`

```
  CURLcode ret = CURLE_OK;
  bool skip = FALSE;

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `break`

```
      if(nv->value == lval)
        break; /* found it */
    }
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `buf`

```
#include "tool_msgs.h"
#include "dynbuf.h"

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_setopt_c_docs.md)


## C

### `CLEAN`

```

#define CLEAN0(s) ADD((&easysrc_clean, s))
#define CLEAN1(f,a) ADDF((&easysrc_clean, f,a))
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CLEAN0`

```

#define CLEAN0(s) ADD((&easysrc_clean, s))
#define CLEAN1(f,a) ADDF((&easysrc_clean, f,a))
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CLEAN1`

```
#define CLEAN0(s) ADD((&easysrc_clean, s))
#define CLEAN1(f,a) ADDF((&easysrc_clean, f,a))

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CLEANing`

```
      CODE2("curl_mime_headers(part%d, slist%d, 1);", mimeno, slistno);
      CODE1("slist%d = NULL;", slistno); /* Prevent CLEANing. */
    }
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CODE0`

```

#define CODE0(s) ADD((&easysrc_code, s))
#define CODE1(f,a) ADDF((&easysrc_code, f,a))
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CODE1`

```
#define CODE0(s) ADD((&easysrc_code, s))
#define CODE1(f,a) ADDF((&easysrc_code, f,a))
#define CODE2(f,a,b) ADDF((&easysrc_code, f,a,b))
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CODE2`

```
#define CODE1(f,a) ADDF((&easysrc_code, f,a))
#define CODE2(f,a,b) ADDF((&easysrc_code, f,a,b))
#define CODE3(f,a,b,c) ADDF((&easysrc_code, f,a,b,c))
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CODE3`

```
#define CODE2(f,a,b) ADDF((&easysrc_code, f,a,b))
#define CODE3(f,a,b,c) ADDF((&easysrc_code, f,a,b,c))

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL`

```

#ifndef CURL_DISABLE_LIBCURL_OPTION

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLAUTH_ANY`

```
const struct NameValueUnsigned setopt_nv_CURLAUTH[] = {
  NV(CURLAUTH_ANY),             /* combination */
  NV(CURLAUTH_ANYSAFE),         /* combinati...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLAUTH_ANYSAFE`

```
  NV(CURLAUTH_ANY),             /* combination */
  NV(CURLAUTH_ANYSAFE),         /* combination */
  NV(CURLAUTH_BASIC),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLAUTH_BASIC`

```
  NV(CURLAUTH_ANYSAFE),         /* combination */
  NV(CURLAUTH_BASIC),
  NV(CURLAUTH_DIGEST),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLAUTH_DIGEST`

```
  NV(CURLAUTH_BASIC),
  NV(CURLAUTH_DIGEST),
  NV(CURLAUTH_GSSNEGOTIATE),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLAUTH_DIGEST_IE`

```
  NV(CURLAUTH_NTLM),
  NV(CURLAUTH_DIGEST_IE),
  NV(CURLAUTH_ONLY),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLAUTH_GSSNEGOTIATE`

```
  NV(CURLAUTH_DIGEST),
  NV(CURLAUTH_GSSNEGOTIATE),
  NV(CURLAUTH_NTLM),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLAUTH_NONE`

```
  NV(CURLAUTH_ONLY),
  NV(CURLAUTH_NONE),
  NVEND,
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLAUTH_NTLM`

```
  NV(CURLAUTH_GSSNEGOTIATE),
  NV(CURLAUTH_NTLM),
  NV(CURLAUTH_DIGEST_IE),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLAUTH_ONLY`

```
  NV(CURLAUTH_DIGEST_IE),
  NV(CURLAUTH_ONLY),
  NV(CURLAUTH_NONE),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLE_OK`

```
{
  CURLcode ret = CURLE_OK;
  bool skip = FALSE;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!p) { \
    ret = CURLE_OUT_OF_MEMORY; \
    goto nomem; \
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLFTPSSL_CCC_ACTIVE`

```
  NV(CURLFTPSSL_CCC_PASSIVE),
  NV(CURLFTPSSL_CCC_ACTIVE),
  NVEND,
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLFTPSSL_CCC_NONE`

```
const struct NameValue setopt_nv_CURLFTPSSL_CCC[] = {
  NV(CURLFTPSSL_CCC_NONE),
  NV(CURLFTPSSL_CCC_PASSIVE),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLFTPSSL_CCC_PASSIVE`

```
  NV(CURLFTPSSL_CCC_NONE),
  NV(CURLFTPSSL_CCC_PASSIVE),
  NV(CURLFTPSSL_CCC_ACTIVE),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLHSTS_ENABLE`

```
const struct NameValueUnsigned setopt_nv_CURLHSTS[] = {
  NV(CURLHSTS_ENABLE),
  NVEND,
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLOPTTYPE_BLOB`

```
  }
  else if(tag < CURLOPTTYPE_BLOB) {
    /* Value is expected to be curl_off_t */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLOPTTYPE_FUNCTIONPOINT`

```
    /* function pointers are never printable */
    if(tag >= CURLOPTTYPE_FUNCTIONPOINT) {
      if(pval) {
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLOPTTYPE_OBJECTPOINT`

```

  if(tag < CURLOPTTYPE_OBJECTPOINT) {
    /* Value is expected to be a long */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLOPTTYPE_OFF_T`

```
  }
  else if(tag < CURLOPTTYPE_OFF_T) {
    /* Value is some sort of object pointer */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLOPT_MIMEPOST`

```

/* setopt wrapper for CURLOPT_MIMEPOST */
CURLcode tool_setopt_mimepost(CURL *curl, struct GlobalConfig *config,
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLOPT_POSTFIELDS`

```
        curl_off_t len = ZERO_TERMINATED;
        if(tag == CURLOPT_POSTFIELDS)
          len = curlx_dyn_len(&config->postdata);
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLOPT_PROXY_SSL_VERIFYHOST`

```
  NV1(CURLOPT_PROXY_SSL_VERIFYPEER, 1),
  NV1(CURLOPT_PROXY_SSL_VERIFYHOST, 1),
  NV1(CURLOPT_SOCKS5_AUTH, 1),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLOPT_PROXY_SSL_VERIFYPEER`

```
  NV1(CURLOPT_TCP_NODELAY, 1),
  NV1(CURLOPT_PROXY_SSL_VERIFYPEER, 1),
  NV1(CURLOPT_PROXY_SSL_VERIFYHOST, 1),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLOPT_SOCKS5_AUTH`

```
  NV1(CURLOPT_PROXY_SSL_VERIFYHOST, 1),
  NV1(CURLOPT_SOCKS5_AUTH, 1),
  NVEND
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLOPT_SSLVERSION`

```

/* setopt wrapper for CURLOPT_SSLVERSION */
CURLcode tool_setopt_SSLVERSION(CURL *curl, struct GlobalConfig *config,
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLOPT_SSL_ENABLE_ALPN`

```
  NV1(CURLOPT_SSL_ENABLE_NPN, 1),
  NV1(CURLOPT_SSL_ENABLE_ALPN, 1),
  NV1(CURLOPT_TCP_NODELAY, 1),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLOPT_SSL_ENABLE_NPN`

```
  NV1(CURLOPT_SSL_VERIFYHOST, 1),
  NV1(CURLOPT_SSL_ENABLE_NPN, 1),
  NV1(CURLOPT_SSL_ENABLE_ALPN, 1),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLOPT_SSL_VERIFYHOST`

```
  NV1(CURLOPT_SSL_VERIFYPEER, 1),
  NV1(CURLOPT_SSL_VERIFYHOST, 1),
  NV1(CURLOPT_SSL_ENABLE_NPN, 1),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLOPT_SSL_VERIFYPEER`

```
static const struct NameValue setopt_nv_CURLNONZERODEFAULTS[] = {
  NV1(CURLOPT_SSL_VERIFYPEER, 1),
  NV1(CURLOPT_SSL_VERIFYHOST, 1),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLOPT_TCP_NODELAY`

```
  NV1(CURLOPT_SSL_ENABLE_ALPN, 1),
  NV1(CURLOPT_TCP_NODELAY, 1),
  NV1(CURLOPT_PROXY_SSL_VERIFYPEER, 1),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLPROXY_HTTP`

```
const struct NameValue setopt_nv_CURLPROXY[] = {
  NV(CURLPROXY_HTTP),
  NV(CURLPROXY_HTTP_1_0),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLPROXY_HTTPS`

```
  NV(CURLPROXY_HTTP_1_0),
  NV(CURLPROXY_HTTPS),
  NV(CURLPROXY_SOCKS4),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLPROXY_HTTP_1_0`

```
  NV(CURLPROXY_HTTP),
  NV(CURLPROXY_HTTP_1_0),
  NV(CURLPROXY_HTTPS),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLPROXY_SOCKS4`

```
  NV(CURLPROXY_HTTPS),
  NV(CURLPROXY_SOCKS4),
  NV(CURLPROXY_SOCKS5),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLPROXY_SOCKS4A`

```
  NV(CURLPROXY_SOCKS5),
  NV(CURLPROXY_SOCKS4A),
  NV(CURLPROXY_SOCKS5_HOSTNAME),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLPROXY_SOCKS5`

```
  NV(CURLPROXY_SOCKS4),
  NV(CURLPROXY_SOCKS5),
  NV(CURLPROXY_SOCKS4A),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLPROXY_SOCKS5_HOSTNAME`

```
  NV(CURLPROXY_SOCKS4A),
  NV(CURLPROXY_SOCKS5_HOSTNAME),
  NVEND,
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLSSLOPT_ALLOW_BEAST`

```
const struct NameValueUnsigned setopt_nv_CURLSSLOPT[] = {
  NV(CURLSSLOPT_ALLOW_BEAST),
  NV(CURLSSLOPT_NO_REVOKE),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLSSLOPT_AUTO_CLIENT_CERT`

```
  NV(CURLSSLOPT_NATIVE_CA),
  NV(CURLSSLOPT_AUTO_CLIENT_CERT),
  NVEND,
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLSSLOPT_NATIVE_CA`

```
  NV(CURLSSLOPT_REVOKE_BEST_EFFORT),
  NV(CURLSSLOPT_NATIVE_CA),
  NV(CURLSSLOPT_AUTO_CLIENT_CERT),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLSSLOPT_NO_PARTIALCHAIN`

```
  NV(CURLSSLOPT_NO_REVOKE),
  NV(CURLSSLOPT_NO_PARTIALCHAIN),
  NV(CURLSSLOPT_REVOKE_BEST_EFFORT),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLSSLOPT_NO_REVOKE`

```
  NV(CURLSSLOPT_ALLOW_BEAST),
  NV(CURLSSLOPT_NO_REVOKE),
  NV(CURLSSLOPT_NO_PARTIALCHAIN),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLSSLOPT_REVOKE_BEST_EFFORT`

```
  NV(CURLSSLOPT_NO_PARTIALCHAIN),
  NV(CURLSSLOPT_REVOKE_BEST_EFFORT),
  NV(CURLSSLOPT_NATIVE_CA),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLUSESSL_ALL`

```
  NV(CURLUSESSL_CONTROL),
  NV(CURLUSESSL_ALL),
  NVEND,
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLUSESSL_CONTROL`

```
  NV(CURLUSESSL_TRY),
  NV(CURLUSESSL_CONTROL),
  NV(CURLUSESSL_ALL),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLUSESSL_NONE`

```
const struct NameValue setopt_nv_CURLUSESSL[] = {
  NV(CURLUSESSL_NONE),
  NV(CURLUSESSL_TRY),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLUSESSL_TRY`

```
  NV(CURLUSESSL_NONE),
  NV(CURLUSESSL_TRY),
  NV(CURLUSESSL_CONTROL),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_DISABLE_LIBCURL_OPTION`

```

#ifndef CURL_DISABLE_LIBCURL_OPTION

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
    msnprintf(buf, sizeof(buf),
              "(curl_off_t)%" CURL_FORMAT_CURL_OFF_T, oval);
    value = buf;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_HTTP_VERSION_1_0`

```
  NV(CURL_HTTP_VERSION_NONE),
  NV(CURL_HTTP_VERSION_1_0),
  NV(CURL_HTTP_VERSION_1_1),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_HTTP_VERSION_1_1`

```
  NV(CURL_HTTP_VERSION_1_0),
  NV(CURL_HTTP_VERSION_1_1),
  NV(CURL_HTTP_VERSION_2_0),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_HTTP_VERSION_2TLS`

```
  NV(CURL_HTTP_VERSION_2_0),
  NV(CURL_HTTP_VERSION_2TLS),
  NV(CURL_HTTP_VERSION_3),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_HTTP_VERSION_2_0`

```
  NV(CURL_HTTP_VERSION_1_1),
  NV(CURL_HTTP_VERSION_2_0),
  NV(CURL_HTTP_VERSION_2TLS),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_HTTP_VERSION_3`

```
  NV(CURL_HTTP_VERSION_2TLS),
  NV(CURL_HTTP_VERSION_3),
  NV(CURL_HTTP_VERSION_3ONLY),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_HTTP_VERSION_3ONLY`

```
  NV(CURL_HTTP_VERSION_3),
  NV(CURL_HTTP_VERSION_3ONLY),
  NVEND,
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_HTTP_VERSION_NONE`

```
const struct NameValue setopt_nv_CURL_HTTP_VERSION[] = {
  NV(CURL_HTTP_VERSION_NONE),
  NV(CURL_HTTP_VERSION_1_0),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_NETRC_IGNORED`

```
const struct NameValue setopt_nv_CURL_NETRC[] = {
  NV(CURL_NETRC_IGNORED),
  NV(CURL_NETRC_OPTIONAL),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_NETRC_OPTIONAL`

```
  NV(CURL_NETRC_IGNORED),
  NV(CURL_NETRC_OPTIONAL),
  NV(CURL_NETRC_REQUIRED),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_NETRC_REQUIRED`

```
  NV(CURL_NETRC_OPTIONAL),
  NV(CURL_NETRC_REQUIRED),
  NVEND,
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_SSLVERSION_DEFAULT`

```
const struct NameValue setopt_nv_CURL_SSLVERSION[] = {
  NV(CURL_SSLVERSION_DEFAULT),
  NV(CURL_SSLVERSION_TLSv1),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_SSLVERSION_MAX_DEFAULT`

```
  NV(CURL_SSLVERSION_MAX_NONE),
  NV(CURL_SSLVERSION_MAX_DEFAULT),
  NV(CURL_SSLVERSION_MAX_TLSv1_0),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_SSLVERSION_MAX_NONE`

```
const struct NameValue setopt_nv_CURL_SSLVERSION_MAX[] = {
  NV(CURL_SSLVERSION_MAX_NONE),
  NV(CURL_SSLVERSION_MAX_DEFAULT),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_SSLVERSION_MAX_TLSv1_0`

```
  NV(CURL_SSLVERSION_MAX_DEFAULT),
  NV(CURL_SSLVERSION_MAX_TLSv1_0),
  NV(CURL_SSLVERSION_MAX_TLSv1_1),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_SSLVERSION_MAX_TLSv1_1`

```
  NV(CURL_SSLVERSION_MAX_TLSv1_0),
  NV(CURL_SSLVERSION_MAX_TLSv1_1),
  NV(CURL_SSLVERSION_MAX_TLSv1_2),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_SSLVERSION_MAX_TLSv1_2`

```
  NV(CURL_SSLVERSION_MAX_TLSv1_1),
  NV(CURL_SSLVERSION_MAX_TLSv1_2),
  NV(CURL_SSLVERSION_MAX_TLSv1_3),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_SSLVERSION_MAX_TLSv1_3`

```
  NV(CURL_SSLVERSION_MAX_TLSv1_2),
  NV(CURL_SSLVERSION_MAX_TLSv1_3),
  NVEND,
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_SSLVERSION_SSLv2`

```
  NV(CURL_SSLVERSION_TLSv1),
  NV(CURL_SSLVERSION_SSLv2),
  NV(CURL_SSLVERSION_SSLv3),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_SSLVERSION_SSLv3`

```
  NV(CURL_SSLVERSION_SSLv2),
  NV(CURL_SSLVERSION_SSLv3),
  NV(CURL_SSLVERSION_TLSv1_0),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_SSLVERSION_TLSv1`

```
  NV(CURL_SSLVERSION_DEFAULT),
  NV(CURL_SSLVERSION_TLSv1),
  NV(CURL_SSLVERSION_SSLv2),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_SSLVERSION_TLSv1_0`

```
  NV(CURL_SSLVERSION_SSLv3),
  NV(CURL_SSLVERSION_TLSv1_0),
  NV(CURL_SSLVERSION_TLSv1_1),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_SSLVERSION_TLSv1_1`

```
  NV(CURL_SSLVERSION_TLSv1_0),
  NV(CURL_SSLVERSION_TLSv1_1),
  NV(CURL_SSLVERSION_TLSv1_2),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_SSLVERSION_TLSv1_2`

```
  NV(CURL_SSLVERSION_TLSv1_1),
  NV(CURL_SSLVERSION_TLSv1_2),
  NV(CURL_SSLVERSION_TLSv1_3),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_SSLVERSION_TLSv1_3`

```
  NV(CURL_SSLVERSION_TLSv1_2),
  NV(CURL_SSLVERSION_TLSv1_3),
  NVEND,
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_TIMECOND_IFMODSINCE`

```
const struct NameValue setopt_nv_CURL_TIMECOND[] = {
  NV(CURL_TIMECOND_IFMODSINCE),
  NV(CURL_TIMECOND_IFUNMODSINCE),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_TIMECOND_IFUNMODSINCE`

```
  NV(CURL_TIMECOND_IFMODSINCE),
  NV(CURL_TIMECOND_IFUNMODSINCE),
  NV(CURL_TIMECOND_LASTMOD),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_TIMECOND_LASTMOD`

```
  NV(CURL_TIMECOND_IFUNMODSINCE),
  NV(CURL_TIMECOND_LASTMOD),
  NV(CURL_TIMECOND_NONE),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_TIMECOND_NONE`

```
  NV(CURL_TIMECOND_LASTMOD),
  NV(CURL_TIMECOND_NONE),
  NVEND,
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURL_ZERO_TERMINATED`

```
      NULL_CHECK(escaped);
      CODE2("curl_mime_data(part%d, \"%s\", CURL_ZERO_TERMINATED);",
                            mimeno, escaped);
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLcode`

```
  unsigned int cutoff = 0;
  CURLcode result;
  struct curlx_dynbuf escaped;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `CURLoption`

```
CURLcode tool_setopt_enum(CURL *curl, struct GlobalConfig *config,
                          const char *name, CURLoption tag,
                       ...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `Can`

```
  case TOOLMIME_STDINDATA:
    /* Can only be reading stdin in the current context. */
    CODE1("curl_mime_data_cb(part%d, -1, (curl_read_callback) f...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `Create`

```

  /* Create the part. */
  CODE2("part%d = curl_mime_addpart(mime%d);", mimeno, mimeno);
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `Curl_safefree`

```
  for(; slist; slist = slist->next) {
    Curl_safefree(escaped);
    escaped = c_escape(slist->data, ZERO_TERMINATED);
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `c_escape`

```

static char *c_escape(const char *str, curl_off_t len)
{
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `cap`

```

/* Escape string to C string syntax. Return NULL if out of memory.
 * Is this correct for those wacky EBCDIC guys? */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `case`

```
  switch(part->kind) {
  case TOOLMIME_PARTS:
    ret = libcurl_generate_mime(curl, config, part, &submimeno);
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `cases`

```
  default:
    /* Other cases not possible in this context. */
    break;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `char`

```

static char *c_escape(const char *str, curl_off_t len)
{
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `code`

```

/* Format and add code; jump to nomem on malloc error */
#define ADD(args) do { \
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `combination`

```
/* For enums, values may be in any order. */
/* For bit masks, put combinations first, then single bits, */
/* and finally any "NONE" value. */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `combinations`

```
/* For enums, values may be in any order. */
/* For bit masks, put combinations first, then single bits, */
/* and finally any "NONE" value. */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `config`

```
/* setopt wrapper for enum types */
CURLcode tool_setopt_enum(CURL *curl, struct GlobalConfig *config,
                          const char *name, CUR...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `const`

```

const struct NameValue setopt_nv_CURLPROXY[] = {
  NV(CURLPROXY_HTTP),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `contained`

```
      if((nv->value & ~ rest) == 0) {
        /* all value flags contained in rest */
        rest &= ~ nv->value;    /* remove bits handled here */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `context`

```
  case TOOLMIME_STDINDATA:
    /* Can only be reading stdin in the current context. */
    CODE1("curl_mime_data_cb(part%d, -1, (curl_read_callback) f...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `continuation`

```
          break;                /* handled them all */
        /* replace with all spaces for continuation line */
        msnprintf(preamble, sizeof(...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `continue`

```
    if(!p && ISPRINT(*s))
      continue;

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `converting`

```

/* Lookup tables for converting setopt values back to symbols */
/* For enums, values may be in any order. */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `correct`

```
/* Escape string to C string syntax. Return NULL if out of memory.
 * Is this correct for those wacky EBCDIC guys? */

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `could`

```
      /* If no definition was found, output an explicit value.
       * This could happen if new values are defined and used
       * but the NameValu...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curl_easy_setopt`

```

  ret = curl_easy_setopt(curl, tag, lval);
  if(!lval)
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curl_mime`

```
  /* Create the part. */
  CODE2("part%d = curl_mime_addpart(mime%d);", mimeno, mimeno);

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curl_mime_addpart`

```
  /* Create the part. */
  CODE2("part%d = curl_mime_addpart(mime%d);", mimeno, mimeno);

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curl_mime_data`

```
      NULL_CHECK(escaped);
      CODE2("curl_mime_data(part%d, \"%s\", CURL_ZERO_TERMINATED);",
                            mimeno, escaped);
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curl_mime_data_cb`

```
    /* Can only be reading stdin in the current context. */
    CODE1("curl_mime_data_cb(part%d, -1, (curl_read_callback) fread, \\",
          mimeno...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curl_mime_encoder`

```
    NULL_CHECK(escaped);
    CODE2("curl_mime_encoder(part%d, \"%s\");", mimeno, escaped);
  }
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curl_mime_filedata`

```
    NULL_CHECK(escaped);
    CODE2("curl_mime_filedata(part%d, \"%s\");", mimeno, escaped);
    if(part->kind == TOOLMIME_FILEDATA && !filename) {
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curl_mime_filename`

```
    if(part->kind == TOOLMIME_FILEDATA && !filename) {
      CODE1("curl_mime_filename(part%d, NULL);", mimeno);
    }
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curl_mime_free`

```
  CODE1("mime%d = curl_mime_init(hnd);", *mimeno);
  CLEAN1("curl_mime_free(mime%d);", *mimeno);
  CLEAN1("mime%d = NULL;", *mimeno);
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curl_mime_headers`

```
    if(!ret) {
      CODE2("curl_mime_headers(part%d, slist%d, 1);", mimeno, slistno);
      CODE1("slist%d = NULL;", slistno); /* Prevent CLEANing. *...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curl_mime_init`

```
  DATA1("mime%d = NULL;", *mimeno);
  CODE1("mime%d = curl_mime_init(hnd);", *mimeno);
  CLEAN1("curl_mime_free(mime%d);", *mimeno);
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curl_mime_name`

```
    NULL_CHECK(escaped);
    CODE2("curl_mime_name(part%d, \"%s\");", mimeno, escaped);
  }
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curl_mime_subparts`

```
    if(!ret) {
      CODE2("curl_mime_subparts(part%d, mime%d);", mimeno, submimeno);
      CODE1("mime%d = NULL;", submimeno);   /* Avoid freeing in ...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curl_mime_type`

```
    NULL_CHECK(escaped);
    CODE2("curl_mime_type(part%d, \"%s\");", mimeno, escaped);
  }
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curl_mimepart`

```
  if(toolmime->subparts) {
    DECL1("curl_mimepart *part%d;", *mimeno);
    ret = libcurl_generate_mime_part(curl, config,
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curl_off_t`

```

static char *c_escape(const char *str, curl_off_t len)
{
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curl_read_callback`

```
    /* Can only be reading stdin in the current context. */
    CODE1("curl_mime_data_cb(part%d, -1, (curl_read_callback) fread, \\",
          mimeno...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curl_seek_callback`

```
          mimeno);
    CODE0("                  (curl_seek_callback) fseek, NULL, stdin);");
    break;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curl_slist`

```

/* Generate code for a struct curl_slist. */
static CURLcode libcurl_generate_slist(struct curl_slist *slist, int *slistno)
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curl_slist_append`

```
      return CURLE_OUT_OF_MEMORY;
    DATA3("slist%d = curl_slist_append(slist%d, \"%s\");",
                                       *slistno, *slistno...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curl_slist_free_all`

```
  DATA1("slist%d = NULL;", *slistno);
  CLEAN1("curl_slist_free_all(slist%d);", *slistno);
  CLEAN1("slist%d = NULL;", *slistno);
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curlx`

```
/* use our own printf() functions */
#include "curlx.h"

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curlx_dyn_addf`

```
      else {
        result = curlx_dyn_addf(&escaped,
                                /* Octal escape to avoid >2 digit hex. */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curlx_dyn_addn`

```

  result = curlx_dyn_addn(&escaped, STRCONST(""));
  for(s = str; !result && len; s++, len--) {
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curlx_dyn_init`

```

  curlx_dyn_init(&escaped, 4 * MAX_STRING_LENGTH_OUTPUT + 3);

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curlx_dyn_len`

```
        if(tag == CURLOPT_POSTFIELDS)
          len = curlx_dyn_len(&config->postdata);
        escaped = c_escape(value, len);
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curlx_dyn_ptr`

```

  return curlx_dyn_ptr(&escaped);
}
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `curlx_dynbuf`

```
  CURLcode result;
  struct curlx_dynbuf escaped;

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `current`

```
  case TOOLMIME_STDINDATA:
    /* Can only be reading stdin in the current context. */
    CODE1("curl_mime_data_cb(part%d, -1, (curl_read_callback) f...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `cutoff`

```
  const char *s;
  unsigned int cutoff = 0;
  CURLcode result;
```

[↑ Back to docs](tool_setopt_c_docs.md)


## D

### `DATA0`

```

#define DATA0(s) ADD((&easysrc_data, s))
#define DATA1(f,a) ADDF((&easysrc_data, f,a))
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `DATA1`

```
#define DATA0(s) ADD((&easysrc_data, s))
#define DATA1(f,a) ADDF((&easysrc_data, f,a))
#define DATA2(f,a,b) ADDF((&easysrc_data, f,a,b))
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `DATA2`

```
#define DATA1(f,a) ADDF((&easysrc_data, f,a))
#define DATA2(f,a,b) ADDF((&easysrc_data, f,a,b))
#define DATA3(f,a,b,c) ADDF((&easysrc_data, f,a,b,c))
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `DATA3`

```
#define DATA2(f,a,b) ADDF((&easysrc_data, f,a,b))
#define DATA3(f,a,b,c) ADDF((&easysrc_data, f,a,b,c))

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `DEBUGBUILD`

```

#ifdef DEBUGBUILD
  if(ret)
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `DECL0`

```

#define DECL0(s) ADD((&easysrc_decl, s))
#define DECL1(f,a) ADDF((&easysrc_decl, f,a))
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `DECL1`

```
#define DECL0(s) ADD((&easysrc_decl, s))
#define DECL1(f,a) ADDF((&easysrc_decl, f,a))

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `data`

```

#define DATA0(s) ADD((&easysrc_data, s))
#define DATA1(f,a) ADDF((&easysrc_data, f,a))
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `default`

```

/* These options have non-zero default values. */
static const struct NameValue setopt_nv_CURLNONZERODEFAULTS[] = {
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `define`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `defined`

```
      /* If no definition was found, output an explicit value.
       * This could happen if new values are defined and used
       * but the NameValu...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `definition`

```
    if(!nv->name) {
      /* If no definition was found, output an explicit value.
       * This could happen if new values are defined and used
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `defval`

```
    long lval = va_arg(arg, long);
    long defval = 0L;
    const struct NameValue *nv = NULL;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `digit`

```
        result = curlx_dyn_addf(&escaped,
                                /* Octal escape to avoid >2 digit hex. */
                                (l...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `dynbuf`

```
#include "tool_msgs.h"
#include "dynbuf.h"

```

[↑ Back to docs](tool_setopt_c_docs.md)


## E

### `EBCDIC`

```
/* Escape string to C string syntax. Return NULL if out of memory.
 * Is this correct for those wacky EBCDIC guys? */

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `Escape`

```

/* Escape string to C string syntax. Return NULL if out of memory.
 * Is this correct for those wacky EBCDIC guys? */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `easysrc_add`

```
#define ADD(args) do { \
  ret = easysrc_add args; \
  if(ret) \
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `easysrc_addf`

```
#define ADDF(args) do { \
  ret = easysrc_addf args; \
  if(ret) \
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `easysrc_clean`

```

#define CLEAN0(s) ADD((&easysrc_clean, s))
#define CLEAN1(f,a) ADDF((&easysrc_clean, f,a))
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `easysrc_code`

```

#define CODE0(s) ADD((&easysrc_code, s))
#define CODE1(f,a) ADDF((&easysrc_code, f,a))
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `easysrc_data`

```

#define DATA0(s) ADD((&easysrc_data, s))
#define DATA1(f,a) ADDF((&easysrc_data, f,a))
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `easysrc_decl`

```

#define DECL0(s) ADD((&easysrc_decl, s))
#define DECL1(f,a) ADDF((&easysrc_decl, f,a))
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `easysrc_mime_count`

```
  /* May need several mime variables, so invent name. */
  *mimeno = ++easysrc_mime_count;
  DECL1("curl_mime *mime%d;", *mimeno);
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `easysrc_slist_count`

```
  /* May need several slist variables, so invent name */
  *slistno = ++easysrc_slist_count;

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `easysrc_toohard`

```

#define REM0(s) ADD((&easysrc_toohard, s))
#define REM1(f,a) ADDF((&easysrc_toohard, f,a))
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `else`

```
        result = curlx_dyn_addn(&escaped, to + 2 * (p - from), 2);
      else {
        result = curlx_dyn_addf(&escaped,
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `encoded`

```
/* generic setopt wrapper for all other options.
 * Some type information is encoded in the tag value. */
CURLcode tool_setopt(CURL *curl, bool str, s...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `encoder`

```

  if(!ret && part->encoder) {
    Curl_safefree(escaped);
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `end`

```
#define NV1(e, v) {#e, (v)}
#define NVEND {NULL, 0}         /* sentinel to mark end of list */

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `endif`

```
    warnf(config, "option %s returned error (%d)", name, (int)ret);
#endif
nomem:
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `enum`

```
/* Lookup tables for converting setopt values back to symbols */
/* For enums, values may be in any order. */
/* For bit masks, put combinations first...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `enums`

```
/* Lookup tables for converting setopt values back to symbols */
/* For enums, values may be in any order. */
/* For bit masks, put combinations first...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `error`

```

/* Format and add code; jump to nomem on malloc error */
#define ADD(args) do { \
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `escape`

```

static char *c_escape(const char *str, curl_off_t len)
{
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `escaped`

```
  CURLcode result;
  struct curlx_dynbuf escaped;

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `expected`

```
  if(tag < CURLOPTTYPE_OBJECTPOINT) {
    /* Value is expected to be a long */
    long lval = va_arg(arg, long);
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `explicit`

```
    if(!nv->name) {
      /* If no definition was found, output an explicit value.
       * This could happen if new values are defined and used
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_setopt_c_docs.md)


## F

### `FALLTHROUGH`

```
      filename = "-";
    FALLTHROUGH();
  case TOOLMIME_STDINDATA:
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `FALSE`

```
  CURLcode ret = CURLE_OK;
  bool skip = FALSE;

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `For`

```
/* Lookup tables for converting setopt values back to symbols */
/* For enums, values may be in any order. */
/* For bit masks, put combinations first...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `Format`

```

/* Format and add code; jump to nomem on malloc error */
#define ADD(args) do { \
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `Forward`

```
                                      struct tool_mime *toolmime,
                                      int *mimeno);     /* Forward. */

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `filename`

```
  const char *data = NULL;
  const char *filename = part->filename;

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `finally`

```
/* For bit masks, put combinations first, then single bits, */
/* and finally any "NONE" value. */

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `first`

```
/* For enums, values may be in any order. */
/* For bit masks, put combinations first, then single bits, */
/* and finally any "NONE" value. */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `flags`

```
      if((nv->value & ~ rest) == 0) {
        /* all value flags contained in rest */
        rest &= ~ nv->value;    /* remove bits handled here */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `for`

```

/* Lookup tables for converting setopt values back to symbols */
/* For enums, values may be in any order. */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `found`

```
      if(nv->value == lval)
        break; /* found it */
    }
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `fread`

```
    /* Can only be reading stdin in the current context. */
    CODE1("curl_mime_data_cb(part%d, -1, (curl_read_callback) fread, \\",
          mimeno...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `freeing`

```
      CODE2("curl_mime_subparts(part%d, mime%d);", mimeno, submimeno);
      CODE1("mime%d = NULL;", submimeno);   /* Avoid freeing in CLEAN. */
    }
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `from`

```
       trigraphs */
    static const char from[] = "\t\r\n?\"\\";
    static const char to[] = "\\t\\r\\n\\?\\\"\\\\";
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `fseek`

```
          mimeno);
    CODE0("                  (curl_seek_callback) fseek, NULL, stdin);");
    break;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `function`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `functions`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_setopt_c_docs.md)


## G

### `Generate`

```

/* Generate code for a struct curl_slist. */
static CURLcode libcurl_generate_slist(struct curl_slist *slist, int *slistno)
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `GlobalConfig`

```
/* setopt wrapper for enum types */
CURLcode tool_setopt_enum(CURL *curl, struct GlobalConfig *config,
                          const char *name, CUR...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `generate`

```
/* Generate code for a struct curl_slist. */
static CURLcode libcurl_generate_slist(struct curl_slist *slist, int *slistno)
{
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `generating`

```
  for(s = str; !result && len; s++, len--) {
    /* escape question marks as well, to prevent generating accidental
       trigraphs */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `generic`

```

/* generic setopt wrapper for all other options.
 * Some type information is encoded in the tag value. */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `global`

```
 * Some type information is encoded in the tag value. */
CURLcode tool_setopt(CURL *curl, bool str, struct GlobalConfig *global,
                     ...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `goto`

```
  if(ret) \
    goto nomem; \
} while(0)
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `guys`

```
/* Escape string to C string syntax. Return NULL if out of memory.
 * Is this correct for those wacky EBCDIC guys? */

```

[↑ Back to docs](tool_setopt_c_docs.md)


## H

### `handled`

```
        /* all value flags contained in rest */
        rest &= ~ nv->value;    /* remove bits handled here */
        CODE3("%s(long)%s%s",
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `happen`

```
      /* If no definition was found, output an explicit value.
       * This could happen if new values are defined and used
       * but the NameValu...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `headers`

```

  if(!ret && part->headers) {
    int slistno;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `here`

```
        /* all value flags contained in rest */
        rest &= ~ nv->value;    /* remove bits handled here */
        CODE3("%s(long)%s%s",
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `hex`

```
        result = curlx_dyn_addf(&escaped,
                                /* Octal escape to avoid >2 digit hex. */
                                (l...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `hnd`

```
       * but the NameValue list is not updated. */
      CODE2("curl_easy_setopt(hnd, %s, %ldL);", name, lval);
    }
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_setopt_c_docs.md)


## I

### `ISPRINT`

```

    if(!p && ISPRINT(*s))
      continue;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `ISXDIGIT`

```
                                /* Octal escape to avoid >2 digit hex. */
                                (len > 1 && ISXDIGIT(s[1])) ?
              ...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `ifdef`

```

#ifdef DEBUGBUILD
  if(ret)
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_LIBCURL_OPTION

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `information`

```
/* generic setopt wrapper for all other options.
 * Some type information is encoded in the tag value. */
CURLcode tool_setopt(CURL *curl, bool str, s...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `int`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `invent`

```

  /* May need several slist variables, so invent name */
  *slistno = ++easysrc_slist_count;
```

[↑ Back to docs](tool_setopt_c_docs.md)


## J

### `jump`

```

/* Format and add code; jump to nomem on malloc error */
#define ADD(args) do { \
```

[↑ Back to docs](tool_setopt_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `kind`

```

  switch(part->kind) {
  case TOOLMIME_PARTS:
```

[↑ Back to docs](tool_setopt_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `Lookup`

```

/* Lookup tables for converting setopt values back to symbols */
/* For enums, values may be in any order. */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `len`

```

static char *c_escape(const char *str, curl_off_t len)
{
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `libcurl`

```

  if(config->libcurl && !skip && !ret) {
    /* we only use this for real if --libcurl was used */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `libcurl_generate_mime`

```

static CURLcode libcurl_generate_mime(CURL *curl,
                                      struct GlobalConfig *config,
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `libcurl_generate_mime_part`

```
/* Wrapper to generate source code for a mime part. */
static CURLcode libcurl_generate_mime_part(CURL *curl,
                                        ...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `libcurl_generate_slist`

```
/* Generate code for a struct curl_slist. */
static CURLcode libcurl_generate_slist(struct curl_slist *slist, int *slistno)
{
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `line`

```
          break;                /* handled them all */
        /* replace with all spaces for continuation line */
        msnprintf(preamble, sizeof(...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `linked`

```

  /* Parts are linked in reverse order. */
  if(part->prev) {
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `list`

```
#define NV1(e, v) {#e, (v)}
#define NVEND {NULL, 0}         /* sentinel to mark end of list */

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `long`

```
  if(len > MAX_STRING_LENGTH_OUTPUT) {
    /* cap ridiculously long strings */
    len = MAX_STRING_LENGTH_OUTPUT;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `lval`

```
                          const char *name, CURLoption tag,
                          const struct NameValue *nvlist, long lval)
{
```

[↑ Back to docs](tool_setopt_c_docs.md)


## M

### `MAX_STRING_LENGTH_OUTPUT`

```

#define MAX_STRING_LENGTH_OUTPUT 2000
#define ZERO_TERMINATED -1
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `May`

```

  /* May need several slist variables, so invent name */
  *slistno = ++easysrc_slist_count;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `malloc`

```

/* Format and add code; jump to nomem on malloc error */
#define ADD(args) do { \
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `mark`

```
#define NV1(e, v) {#e, (v)}
#define NVEND {NULL, 0}         /* sentinel to mark end of list */

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `marks`

```
  for(s = str; !result && len; s++, len--) {
    /* escape question marks as well, to prevent generating accidental
       trigraphs */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `masks`

```
/* For enums, values may be in any order. */
/* For bit masks, put combinations first, then single bits, */
/* and finally any "NONE" value. */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `memory`

```

/* Escape string to C string syntax. Return NULL if out of memory.
 * Is this correct for those wacky EBCDIC guys? */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `mime`

```

static CURLcode libcurl_generate_mime(CURL *curl,
                                      struct GlobalConfig *config,
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `mimeno`

```
                                      struct tool_mime *toolmime,
                                      int *mimeno);     /* Forward. */

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `mimepost`

```
/* setopt wrapper for CURLOPT_MIMEPOST */
CURLcode tool_setopt_mimepost(CURL *curl, struct GlobalConfig *config,
                              const c...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `mimeroot`

```
    ret = libcurl_generate_mime(curl, config,
                                config->current->mimeroot, &mimeno);

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `msnprintf`

```
    const struct NameValueUnsigned *nv = NULL;
    msnprintf(preamble, sizeof(preamble),
              "curl_easy_setopt(hnd, %s, ", name);
```

[↑ Back to docs](tool_setopt_c_docs.md)


## N

### `NONE`

```
/* For bit masks, put combinations first, then single bits, */
/* and finally any "NONE" value. */

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `NULL`

```
#define NV1(e, v) {#e, (v)}
#define NVEND {NULL, 0}         /* sentinel to mark end of list */

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `NULL_CHECK`

```
} while(0)
#define NULL_CHECK(p) do { \
  if(!p) { \
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `NV1`

```
#define NV(e) {#e, e}
#define NV1(e, v) {#e, (v)}
#define NVEND {NULL, 0}         /* sentinel to mark end of list */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `NVEND`

```
#define NV1(e, v) {#e, (v)}
#define NVEND {NULL, 0}         /* sentinel to mark end of list */

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `NameValue`

```

const struct NameValue setopt_nv_CURLPROXY[] = {
  NV(CURLPROXY_HTTP),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `NameValueUnsigned`

```

const struct NameValueUnsigned setopt_nv_CURLHSTS[] = {
  NV(CURLHSTS_ENABLE),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `name`

```
CURLcode tool_setopt_enum(CURL *curl, struct GlobalConfig *config,
                          const char *name, CURLoption tag,
                       ...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `need`

```

  /* May need several slist variables, so invent name */
  *slistno = ++easysrc_slist_count;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `never`

```

    /* function pointers are never printable */
    if(tag >= CURLOPTTYPE_FUNCTIONPOINT) {
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `new`

```
      /* If no definition was found, output an explicit value.
       * This could happen if new values are defined and used
       * but the NameValu...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `next`

```
  CLEAN1("slist%d = NULL;", *slistno);
  for(; slist; slist = slist->next) {
    Curl_safefree(escaped);
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `nomem`

```

/* Format and add code; jump to nomem on malloc error */
#define ADD(args) do { \
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `non`

```

/* These options have non-zero default values. */
static const struct NameValue setopt_nv_CURLNONZERODEFAULTS[] = {
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `not`

```
       * This could happen if new values are defined and used
       * but the NameValue list is not updated. */
      CODE2("curl_easy_setopt(hnd, %s...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `nv2`

```
    const struct NameValue *nv = NULL;
    const struct NameValue *nv2 = NULL;
    for(nv = setopt_nv_CURL_SSLVERSION; nv->name; nv++) {
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `nvlist`

```
                          const char *name, CURLoption tag,
                          const struct NameValue *nvlist, long lval)
{
```

[↑ Back to docs](tool_setopt_c_docs.md)


## O

### `Octal`

```
        result = curlx_dyn_addf(&escaped,
                                /* Octal escape to avoid >2 digit hex. */
                                (l...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `OperationConfig`

```
CURLcode tool_setopt(CURL *curl, bool str, struct GlobalConfig *global,
                     struct OperationConfig *config,
                     cons...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `Other`

```
  default:
    /* Other cases not possible in this context. */
    break;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `object`

```
  else if(tag < CURLOPTTYPE_OFF_T) {
    /* Value is some sort of object pointer */
    void *pval = va_arg(arg, void *);
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `only`

```
  if(config->libcurl && !skip && !ret) {
    /* we only use this for real if --libcurl was used */
    const struct NameValue *nv = NULL;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `option`

```

/* These options have non-zero default values. */
static const struct NameValue setopt_nv_CURLNONZERODEFAULTS[] = {
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `options`

```

/* These options have non-zero default values. */
static const struct NameValue setopt_nv_CURLNONZERODEFAULTS[] = {
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `order`

```
/* Lookup tables for converting setopt values back to symbols */
/* For enums, values may be in any order. */
/* For bit masks, put combinations first...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `other`

```

/* generic setopt wrapper for all other options.
 * Some type information is encoded in the tag value. */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `our`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `out`

```

/* Escape string to C string syntax. Return NULL if out of memory.
 * Is this correct for those wacky EBCDIC guys? */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `output`

```
    if(!nv->name) {
      /* If no definition was found, output an explicit value.
       * This could happen if new values are defined and used
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `oval`

```
    /* Value is expected to be curl_off_t */
    curl_off_t oval = va_arg(arg, curl_off_t);
    msnprintf(buf, sizeof(buf),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `own`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_setopt_c_docs.md)


## P

### `Parts`

```

  /* Parts are linked in reverse order. */
  if(part->prev) {
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `Prevent`

```
      CODE2("curl_mime_headers(part%d, slist%d, 1);", mimeno, slistno);
      CODE1("slist%d = NULL;", slistno); /* Prevent CLEANing. */
    }
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `pblob`

```
    /* Value is a blob */
    void *pblob = va_arg(arg, void *);

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `pointer`

```
  else if(tag < CURLOPTTYPE_OFF_T) {
    /* Value is some sort of object pointer */
    void *pval = va_arg(arg, void *);
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `pointers`

```

    /* function pointers are never printable */
    if(tag >= CURLOPTTYPE_FUNCTIONPOINT) {
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `possible`

```
  default:
    /* Other cases not possible in this context. */
    break;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `postdata`

```
        if(tag == CURLOPT_POSTFIELDS)
          len = curlx_dyn_len(&config->postdata);
        escaped = c_escape(value, len);
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `preamble`

```
    /* we only use this for real if --libcurl was used */
    char preamble[80];
    unsigned long rest = (unsigned long)lval;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `prev`

```
  for(s = str; !result && len; s++, len--) {
    /* escape question marks as well, to prevent generating accidental
       trigraphs */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `prevent`

```
  for(s = str; !result && len; s++, len--) {
    /* escape question marks as well, to prevent generating accidental
       trigraphs */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `printable`

```

    /* function pointers are never printable */
    if(tag >= CURLOPTTYPE_FUNCTIONPOINT) {
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `printf`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `put`

```
/* For enums, values may be in any order. */
/* For bit masks, put combinations first, then single bits, */
/* and finally any "NONE" value. */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `pval`

```
    /* Value is some sort of object pointer */
    void *pval = va_arg(arg, void *);

```

[↑ Back to docs](tool_setopt_c_docs.md)


## Q

### `question`

```
  for(s = str; !result && len; s++, len--) {
    /* escape question marks as well, to prevent generating accidental
       trigraphs */
```

[↑ Back to docs](tool_setopt_c_docs.md)


## R

### `REM0`

```

#define REM0(s) ADD((&easysrc_toohard, s))
#define REM1(f,a) ADDF((&easysrc_toohard, f,a))
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `REM1`

```
#define REM0(s) ADD((&easysrc_toohard, s))
#define REM1(f,a) ADDF((&easysrc_toohard, f,a))
#define REM3(f,a,b,c) ADDF((&easysrc_toohard, f,a,b,c))
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `REM3`

```
#define REM1(f,a) ADDF((&easysrc_toohard, f,a))
#define REM3(f,a,b,c) ADDF((&easysrc_toohard, f,a,b,c))

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `Return`

```

/* Escape string to C string syntax. Return NULL if out of memory.
 * Is this correct for those wacky EBCDIC guys? */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `reading`

```
  case TOOLMIME_STDINDATA:
    /* Can only be reading stdin in the current context. */
    CODE1("curl_mime_data_cb(part%d, -1, (curl_read_callback) f...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `real`

```
  if(config->libcurl && !skip && !ret) {
    /* we only use this for real if --libcurl was used */
    const struct NameValue *nv = NULL;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `remark`

```
  const char *value = NULL;
  bool remark = FALSE;
  bool skip = FALSE;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `remove`

```
        /* all value flags contained in rest */
        rest &= ~ nv->value;    /* remove bits handled here */
        CODE3("%s(long)%s%s",
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `replace`

```
          break;                /* handled them all */
        /* replace with all spaces for continuation line */
        msnprintf(preamble, sizeof(...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `rest`

```
    char preamble[80];
    unsigned long rest = (unsigned long)lval;
    const struct NameValueUnsigned *nv = NULL;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `result`

```
  unsigned int cutoff = 0;
  CURLcode result;
  struct curlx_dynbuf escaped;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `ret`

```
#define ADD(args) do { \
  ret = easysrc_add args; \
  if(ret) \
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `return`

```

  return curlx_dyn_ptr(&escaped);
}
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `returned`

```
  if(ret)
    warnf(config, "option %s returned error (%d)", name, (int)ret);
#endif
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `reverse`

```

  /* Parts are linked in reverse order. */
  if(part->prev) {
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `ridiculously`

```
  if(len > MAX_STRING_LENGTH_OUTPUT) {
    /* cap ridiculously long strings */
    len = MAX_STRING_LENGTH_OUTPUT;
```

[↑ Back to docs](tool_setopt_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `STRCONST`

```

  result = curlx_dyn_addn(&escaped, STRCONST(""));
  for(s = str; !result && len; s++, len--) {
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `Some`

```
/* generic setopt wrapper for all other options.
 * Some type information is encoded in the tag value. */
CURLcode tool_setopt(CURL *curl, bool str, s...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `sentinel`

```
#define NV1(e, v) {#e, (v)}
#define NVEND {NULL, 0}         /* sentinel to mark end of list */

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `set`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `setopt`

```
#include "tool_easysrc.h"
#include "tool_setopt.h"
#include "tool_msgs.h"
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `several`

```

  /* May need several slist variables, so invent name */
  *slistno = ++easysrc_slist_count;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `single`

```
/* For enums, values may be in any order. */
/* For bit masks, put combinations first, then single bits, */
/* and finally any "NONE" value. */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `sizeof`

```
    const struct NameValueUnsigned *nv = NULL;
    msnprintf(preamble, sizeof(preamble),
              "curl_easy_setopt(hnd, %s, ", name);
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `skip`

```
  CURLcode ret = CURLE_OK;
  bool skip = FALSE;

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `slist`

```

/* Generate code for a struct curl_slist. */
static CURLcode libcurl_generate_slist(struct curl_slist *slist, int *slistno)
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `slistno`

```
/* Generate code for a struct curl_slist. */
static CURLcode libcurl_generate_slist(struct curl_slist *slist, int *slistno)
{
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `some`

```
  else if(tag < CURLOPTTYPE_OFF_T) {
    /* Value is some sort of object pointer */
    void *pval = va_arg(arg, void *);
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `sort`

```
  else if(tag < CURLOPTTYPE_OFF_T) {
    /* Value is some sort of object pointer */
    void *pval = va_arg(arg, void *);
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `source`

```

/* Wrapper to generate source code for a mime part. */
static CURLcode libcurl_generate_mime_part(CURL *curl,
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `spaces`

```
          break;                /* handled them all */
        /* replace with all spaces for continuation line */
        msnprintf(preamble, sizeof(...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `static`

```
/* These options have non-zero default values. */
static const struct NameValue setopt_nv_CURLNONZERODEFAULTS[] = {
  NV1(CURLOPT_SSL_VERIFYPEER, 1),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `stdin`

```
  case TOOLMIME_STDINDATA:
    /* Can only be reading stdin in the current context. */
    CODE1("curl_mime_data_cb(part%d, -1, (curl_read_callback) f...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `strchr`

```
    static const char to[] = "\\t\\r\\n\\?\\\"\\\\";
    const char *p = strchr(from, *s);

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `strcmp`

```
    for(nv = setopt_nv_CURLNONZERODEFAULTS; nv->name; nv++) {
      if(!strcmp(name, nv->name)) {
        defval = nv->value;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `string`

```

/* Escape string to C string syntax. Return NULL if out of memory.
 * Is this correct for those wacky EBCDIC guys? */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `strings`

```
  if(len > MAX_STRING_LENGTH_OUTPUT) {
    /* cap ridiculously long strings */
    len = MAX_STRING_LENGTH_OUTPUT;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `strlen`

```
  if(len == ZERO_TERMINATED)
    len = strlen(str);

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `struct`

```

const struct NameValue setopt_nv_CURLPROXY[] = {
  NV(CURLPROXY_HTTP),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `structure`

```

/* Wrapper to generate source code for a mime structure. */
static CURLcode libcurl_generate_mime(CURL *curl,
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `submimeno`

```
  CURLcode ret = CURLE_OK;
  int submimeno = 0;
  char *escaped = NULL;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `subparts`

```
    if(!ret) {
      CODE2("curl_mime_subparts(part%d, mime%d);", mimeno, submimeno);
      CODE1("mime%d = NULL;", submimeno);   /* Avoid freeing in ...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `switch`

```

  switch(part->kind) {
  case TOOLMIME_PARTS:
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `symbols`

```

/* Lookup tables for converting setopt values back to symbols */
/* For enums, values may be in any order. */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `syntax`

```

/* Escape string to C string syntax. Return NULL if out of memory.
 * Is this correct for those wacky EBCDIC guys? */
```

[↑ Back to docs](tool_setopt_c_docs.md)


## T

### `TOOLMIME_DATA`

```

  case TOOLMIME_DATA:
    data = part->data;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `TOOLMIME_FILE`

```

  case TOOLMIME_FILE:
  case TOOLMIME_FILEDATA:
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `TOOLMIME_FILEDATA`

```
  case TOOLMIME_FILE:
  case TOOLMIME_FILEDATA:
    escaped = c_escape(part->data, ZERO_TERMINATED);
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `TOOLMIME_PARTS`

```
  switch(part->kind) {
  case TOOLMIME_PARTS:
    ret = libcurl_generate_mime(curl, config, part, &submimeno);
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `TOOLMIME_STDIN`

```

  case TOOLMIME_STDIN:
    if(!filename)
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `TOOLMIME_STDINDATA`

```
    FALLTHROUGH();
  case TOOLMIME_STDINDATA:
    /* Can only be reading stdin in the current context. */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `TRUE`

```
  if(!lval)
    skip = TRUE;

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `These`

```

/* These options have non-zero default values. */
static const struct NameValue setopt_nv_CURLNONZERODEFAULTS[] = {
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `tables`

```

/* Lookup tables for converting setopt values back to symbols */
/* For enums, values may be in any order. */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `tag`

```
CURLcode tool_setopt_enum(CURL *curl, struct GlobalConfig *config,
                          const char *name, CURLoption tag,
                       ...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `them`

```
        if(!rest)
          break;                /* handled them all */
        /* replace with all spaces for continuation line */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `then`

```
/* For enums, values may be in any order. */
/* For bit masks, put combinations first, then single bits, */
/* and finally any "NONE" value. */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `those`

```
/* Escape string to C string syntax. Return NULL if out of memory.
 * Is this correct for those wacky EBCDIC guys? */

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `tool_cfgable`

```

#include "tool_cfgable.h"
#include "tool_easysrc.h"
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `tool_easysrc`

```
#include "tool_cfgable.h"
#include "tool_easysrc.h"
#include "tool_setopt.h"
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `tool_mime`

```
                                      struct GlobalConfig *config,
                                      struct tool_mime *toolmime,
                 ...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `tool_msgs`

```
#include "tool_setopt.h"
#include "tool_msgs.h"
#include "dynbuf.h"
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `tool_setopt`

```
#include "tool_easysrc.h"
#include "tool_setopt.h"
#include "tool_msgs.h"
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `tool_setopt_bitmask`

```
/* setopt wrapper for bitmasks */
CURLcode tool_setopt_bitmask(CURL *curl, struct GlobalConfig *config,
                             const char *name,...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `tool_setopt_enum`

```
/* setopt wrapper for enum types */
CURLcode tool_setopt_enum(CURL *curl, struct GlobalConfig *config,
                          const char *name, CUR...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `tool_setopt_mimepost`

```
/* setopt wrapper for CURLOPT_MIMEPOST */
CURLcode tool_setopt_mimepost(CURL *curl, struct GlobalConfig *config,
                              const c...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `tool_setopt_slist`

```
/* setopt wrapper for curl_slist options */
CURLcode tool_setopt_slist(CURL *curl, struct GlobalConfig *config,
                           const char ...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `toolmime`

```
                                      struct GlobalConfig *config,
                                      struct tool_mime *toolmime,
                 ...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `trigraphs`

```
    /* escape question marks as well, to prevent generating accidental
       trigraphs */
    static const char from[] = "\t\r\n?\"\\";
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `type`

```

/* setopt wrapper for enum types */
CURLcode tool_setopt_enum(CURL *curl, struct GlobalConfig *config,
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `types`

```

/* setopt wrapper for enum types */
CURLcode tool_setopt_enum(CURL *curl, struct GlobalConfig *config,
```

[↑ Back to docs](tool_setopt_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `unsigned`

```
  const char *s;
  unsigned int cutoff = 0;
  CURLcode result;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `updated`

```
       * This could happen if new values are defined and used
       * but the NameValue list is not updated. */
      CODE2("curl_easy_setopt(hnd, %s...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `used`

```
  if(config->libcurl && !skip && !ret) {
    /* we only use this for real if --libcurl was used */
    const struct NameValue *nv = NULL;
```

[↑ Back to docs](tool_setopt_c_docs.md)


## V

### `Value`

```

const struct NameValue setopt_nv_CURLPROXY[] = {
  NV(CURLPROXY_HTTP),
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `va_arg`

```
    /* Value is expected to be a long */
    long lval = va_arg(arg, long);
    long defval = 0L;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `va_end`

```

  va_end(arg);

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `va_list`

```
{
  va_list arg;
  char buf[256];
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `va_start`

```

  va_start(arg, tag);

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `value`

```

/* Lookup tables for converting setopt values back to symbols */
/* For enums, values may be in any order. */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `values`

```

/* Lookup tables for converting setopt values back to symbols */
/* For enums, values may be in any order. */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `variables`

```

  /* May need several slist variables, so invent name */
  *slistno = ++easysrc_slist_count;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `void`

```
        result = curlx_dyn_addf(&escaped,
                                /* Octal escape to avoid >2 digit hex. */
                                (l...
```

[↑ Back to docs](tool_setopt_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `Wrapper`

```

/* Wrapper to generate source code for a mime part. */
static CURLcode libcurl_generate_mime_part(CURL *curl,
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `wacky`

```
/* Escape string to C string syntax. Return NULL if out of memory.
 * Is this correct for those wacky EBCDIC guys? */

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `warnf`

```
  if(ret)
    warnf(config, "option %s returned error (%d)", name, (int)ret);
#endif
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `was`

```
  if(config->libcurl && !skip && !ret) {
    /* we only use this for real if --libcurl was used */
    const struct NameValue *nv = NULL;
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `well`

```
  for(s = str; !result && len; s++, len--) {
    /* escape question marks as well, to prevent generating accidental
       trigraphs */
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `while`

```
    goto nomem; \
} while(0)
#define ADDF(args) do { \
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `with`

```
          break;                /* handled them all */
        /* replace with all spaces for continuation line */
        msnprintf(preamble, sizeof(...
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `wrapper`

```

/* setopt wrapper for enum types */
CURLcode tool_setopt_enum(CURL *curl, struct GlobalConfig *config,
```

[↑ Back to docs](tool_setopt_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_setopt_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_setopt_c_docs.md)


## Z

### `ZERO_TERMINATED`

```
#define MAX_STRING_LENGTH_OUTPUT 2000
#define ZERO_TERMINATED -1

```

[↑ Back to docs](tool_setopt_c_docs.md)

### `zero`

```

/* These options have non-zero default values. */
static const struct NameValue setopt_nv_CURLNONZERODEFAULTS[] = {
```

[↑ Back to docs](tool_setopt_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
