# Keywords Index: tool_libinfo.c

**Source:** `third_party/curl/src/tool_libinfo.c`
**Total Keywords:** 279

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `API`

```
  {"gsasl",          NULL,                CURL_VERSION_GSASL},
  {"GSS-API",        NULL,                CURL_VERSION_GSSAPI},
  {"HSTS",           &f...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `Although`

```
 * not found.
 * Although this may seem useless, this always returns the same address for
 * a given protocol and thus allows comparing pointers rathe...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `AsynchDNS`

```
  {"alt-svc",        &feature_altsvc,     CURL_VERSION_ALTSVC},
  {"AsynchDNS",      NULL,                CURL_VERSION_ASYNCHDNS},
  {"brotli",       ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `about`

```
/*
 * libcurl_info_init: retrieves runtime information about libcurl,
 * setting a global pointer 'curlinfo' to libcurl's runtime info
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `addition`

```
 * a given protocol and thus allows comparing pointers rather than strings.
 * In addition, the returned pointer is not deallocated until the program ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `address`

```
/* Tokenize a protocol name.
 * Return the address of the protocol name listed by the library, or NULL if
 * not found.
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `age`

```

  if(curlinfo->age >= CURLVERSION_ELEVENTH && curlinfo->feature_names)
    feature_names = curlinfo->feature_names;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `allows`

```
 * Although this may seem useless, this always returns the same address for
 * a given protocol and thus allows comparing pointers rather than strings...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `alphabetically`

```
} const maybe_feature[] = {
  /* Keep alphabetically sorted. */
  {"alt-svc",        &feature_altsvc,     CURL_VERSION_ALTSVC},
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `alt`

```

bool feature_altsvc = FALSE;
bool feature_brotli = FALSE;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `always`

```
 * not found.
 * Although this may seem useless, this always returns the same address for
 * a given protocol and thus allows comparing pointers rathe...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `array`

```
 * struct, count protocols and flag those we are interested in.
 * Global pointer feature_names is set to the feature names array. If
 * the latter is...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_libinfo_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `bit`

```
  bool         *feature_presentp;
  int           feature_bitmask;
} const maybe_feature[] = {
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `bool`

```

bool feature_altsvc = FALSE;
bool feature_brotli = FALSE;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `break`

```
          *p->proto_tokenp = *builtin;
          break;
        }
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `brotli`

```
bool feature_altsvc = FALSE;
bool feature_brotli = FALSE;
bool feature_hsts = FALSE;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `built`

```
curl_version_info_data *curlinfo = NULL;
const char * const *built_in_protos = &no_protos;

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `built_in_protos`

```
curl_version_info_data *curlinfo = NULL;
const char * const *built_in_protos = &no_protos;

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `builtin`

```
  CURLcode result = CURLE_OK;
  const char *const *builtin;

```

[↑ Back to docs](tool_libinfo_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURLE_FAILED_INIT`

```
  if(!curlinfo)
    return CURLE_FAILED_INIT;

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURLE_OK`

```
{
  CURLcode result = CURLE_OK;
  const char *const *builtin;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURLVERSION_ELEVENTH`

```

  if(curlinfo->age >= CURLVERSION_ELEVENTH && curlinfo->feature_names)
    feature_names = curlinfo->feature_names;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURLVERSION_NOW`

```
  /* Pointer to libcurl's runtime version information */
  curlinfo = curl_version_info(CURLVERSION_NOW);
  if(!curlinfo)
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_ALTSVC`

```
  /* Keep alphabetically sorted. */
  {"alt-svc",        &feature_altsvc,     CURL_VERSION_ALTSVC},
  {"AsynchDNS",      NULL,                CURL_VER...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_ASYNCHDNS`

```
  {"alt-svc",        &feature_altsvc,     CURL_VERSION_ALTSVC},
  {"AsynchDNS",      NULL,                CURL_VERSION_ASYNCHDNS},
  {"brotli",       ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_BROTLI`

```
  {"AsynchDNS",      NULL,                CURL_VERSION_ASYNCHDNS},
  {"brotli",         &feature_brotli,     CURL_VERSION_BROTLI},
  {"CharConv",     ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_CONV`

```
  {"brotli",         &feature_brotli,     CURL_VERSION_BROTLI},
  {"CharConv",       NULL,                CURL_VERSION_CONV},
  {"Debug",          NUL...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_CURLDEBUG`

```
  {"TLS-SRP",        &feature_tls_srp,    CURL_VERSION_TLSAUTH_SRP},
  {"TrackMemory",    NULL,                CURL_VERSION_CURLDEBUG},
  {"Unicode", ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_DEBUG`

```
  {"CharConv",       NULL,                CURL_VERSION_CONV},
  {"Debug",          NULL,                CURL_VERSION_DEBUG},
  {"gsasl",          NULL...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_GSASL`

```
  {"Debug",          NULL,                CURL_VERSION_DEBUG},
  {"gsasl",          NULL,                CURL_VERSION_GSASL},
  {"GSS-API",        NUL...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_GSSAPI`

```
  {"gsasl",          NULL,                CURL_VERSION_GSASL},
  {"GSS-API",        NULL,                CURL_VERSION_GSSAPI},
  {"HSTS",           &f...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_HSTS`

```
  {"GSS-API",        NULL,                CURL_VERSION_GSSAPI},
  {"HSTS",           &feature_hsts,       CURL_VERSION_HSTS},
  {"HTTP2",          &fe...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_HTTP2`

```
  {"HSTS",           &feature_hsts,       CURL_VERSION_HSTS},
  {"HTTP2",          &feature_http2,      CURL_VERSION_HTTP2},
  {"HTTP3",          &fea...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_HTTP3`

```
  {"HTTP2",          &feature_http2,      CURL_VERSION_HTTP2},
  {"HTTP3",          &feature_http3,      CURL_VERSION_HTTP3},
  {"HTTPS-proxy",    &fe...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_HTTPS_PROXY`

```
  {"HTTP3",          &feature_http3,      CURL_VERSION_HTTP3},
  {"HTTPS-proxy",    &feature_httpsproxy, CURL_VERSION_HTTPS_PROXY},
  {"IDN",         ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_IDN`

```
  {"HTTPS-proxy",    &feature_httpsproxy, CURL_VERSION_HTTPS_PROXY},
  {"IDN",            NULL,                CURL_VERSION_IDN},
  {"IPv6",          ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_IPV6`

```
  {"IDN",            NULL,                CURL_VERSION_IDN},
  {"IPv6",           NULL,                CURL_VERSION_IPV6},
  {"Kerberos",       NULL, ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_KERBEROS5`

```
  {"IPv6",           NULL,                CURL_VERSION_IPV6},
  {"Kerberos",       NULL,                CURL_VERSION_KERBEROS5},
  {"Largefile",      ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_LARGEFILE`

```
  {"Kerberos",       NULL,                CURL_VERSION_KERBEROS5},
  {"Largefile",      NULL,                CURL_VERSION_LARGEFILE},
  {"libz",      ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_LIBZ`

```
  {"Largefile",      NULL,                CURL_VERSION_LARGEFILE},
  {"libz",           &feature_libz,       CURL_VERSION_LIBZ},
  {"MultiSSL",       ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_MULTI_SSL`

```
  {"libz",           &feature_libz,       CURL_VERSION_LIBZ},
  {"MultiSSL",       NULL,                CURL_VERSION_MULTI_SSL},
  {"NTLM",           ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_NTLM`

```
  {"MultiSSL",       NULL,                CURL_VERSION_MULTI_SSL},
  {"NTLM",           &feature_ntlm,       CURL_VERSION_NTLM},
  {"NTLM_WB",        ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_NTLM_WB`

```
  {"NTLM",           &feature_ntlm,       CURL_VERSION_NTLM},
  {"NTLM_WB",        &feature_ntlm_wb,    CURL_VERSION_NTLM_WB},
  {"PSL",            NU...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_PSL`

```
  {"NTLM_WB",        &feature_ntlm_wb,    CURL_VERSION_NTLM_WB},
  {"PSL",            NULL,                CURL_VERSION_PSL},
  {"SPNEGO",         &fe...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_SPNEGO`

```
  {"PSL",            NULL,                CURL_VERSION_PSL},
  {"SPNEGO",         &feature_spnego,     CURL_VERSION_SPNEGO},
  {"SSL",            &fea...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_SSL`

```
  {"SPNEGO",         &feature_spnego,     CURL_VERSION_SPNEGO},
  {"SSL",            &feature_ssl,        CURL_VERSION_SSL},
  {"SSPI",           NULL...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_SSPI`

```
  {"SSL",            &feature_ssl,        CURL_VERSION_SSL},
  {"SSPI",           NULL,                CURL_VERSION_SSPI},
  {"threadsafe",     NULL, ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_THREADSAFE`

```
  {"SSPI",           NULL,                CURL_VERSION_SSPI},
  {"threadsafe",     NULL,                CURL_VERSION_THREADSAFE},
  {"TLS-SRP",       ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_TLSAUTH_SRP`

```
  {"threadsafe",     NULL,                CURL_VERSION_THREADSAFE},
  {"TLS-SRP",        &feature_tls_srp,    CURL_VERSION_TLSAUTH_SRP},
  {"TrackMemo...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_UNICODE`

```
  {"TrackMemory",    NULL,                CURL_VERSION_CURLDEBUG},
  {"Unicode",        NULL,                CURL_VERSION_UNICODE},
  {"UnixSockets", ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_UNIX_SOCKETS`

```
  {"Unicode",        NULL,                CURL_VERSION_UNICODE},
  {"UnixSockets",    NULL,                CURL_VERSION_UNIX_SOCKETS},
  {"zstd",     ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURL_VERSION_ZSTD`

```
  {"UnixSockets",    NULL,                CURL_VERSION_UNIX_SOCKETS},
  {"zstd",           &feature_zstd,       CURL_VERSION_ZSTD},
  {NULL,          ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CURLcode`

```

CURLcode get_libcurl_info(void)
{
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `CharConv`

```
  {"brotli",         &feature_brotli,     CURL_VERSION_BROTLI},
  {"CharConv",       NULL,                CURL_VERSION_CONV},
  {"Debug",          NUL...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `char`

```

static const char *no_protos = NULL;

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `comparing`

```
 * Although this may seem useless, this always returns the same address for
 * a given protocol and thus allows comparing pointers rather than strings...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `const`

```

static const char *no_protos = NULL;

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `count`

```

size_t proto_count = 0;

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `cpp`

```
    const struct feature_name_presentp *p;
    const char **cpp = fnames;

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `curl_strequal`

```
      for(p = possibly_built_in; p->proto_name; p++)
        if(curl_strequal(p->proto_name, *builtin)) {
          *p->proto_tokenp = *builtin;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `curl_version_info`

```

curl_version_info_data *curlinfo = NULL;
const char * const *built_in_protos = &no_protos;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `curl_version_info_data`

```

curl_version_info_data *curlinfo = NULL;
const char * const *built_in_protos = &no_protos;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `curlinfo`

```

curl_version_info_data *curlinfo = NULL;
const char * const *built_in_protos = &no_protos;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `curlx`

```
/* use our own printf() functions */
#include "curlx.h"

```

[↑ Back to docs](tool_libinfo_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `Debug`

```
  {"CharConv",       NULL,                CURL_VERSION_CONV},
  {"Debug",          NULL,                CURL_VERSION_DEBUG},
  {"gsasl",          NULL...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `deallocated`

```
 * a given protocol and thus allows comparing pointers rather than strings.
 * In addition, the returned pointer is not deallocated until the program ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `define`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `definitions`

```

/* global variable definitions, for libcurl runtime info */

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_libinfo_c_docs.md)


## E

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `else`

```
    feature_names = curlinfo->feature_names;
  else {
    const struct feature_name_presentp *p;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `ends`

```
 * a given protocol and thus allows comparing pointers rather than strings.
 * In addition, the returned pointer is not deallocated until the program ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_libinfo_c_docs.md)


## F

### `FALSE`

```

bool feature_altsvc = FALSE;
bool feature_brotli = FALSE;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `feature`

```

bool feature_altsvc = FALSE;
bool feature_brotli = FALSE;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `feature_altsvc`

```

bool feature_altsvc = FALSE;
bool feature_brotli = FALSE;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `feature_bitmask`

```
  bool         *feature_presentp;
  int           feature_bitmask;
} const maybe_feature[] = {
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `feature_brotli`

```
bool feature_altsvc = FALSE;
bool feature_brotli = FALSE;
bool feature_hsts = FALSE;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `feature_hsts`

```
bool feature_brotli = FALSE;
bool feature_hsts = FALSE;
bool feature_http2 = FALSE;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `feature_http2`

```
bool feature_hsts = FALSE;
bool feature_http2 = FALSE;
bool feature_http3 = FALSE;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `feature_http3`

```
bool feature_http2 = FALSE;
bool feature_http3 = FALSE;
bool feature_httpsproxy = FALSE;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `feature_httpsproxy`

```
bool feature_http3 = FALSE;
bool feature_httpsproxy = FALSE;
bool feature_libz = FALSE;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `feature_libz`

```
bool feature_httpsproxy = FALSE;
bool feature_libz = FALSE;
bool feature_ntlm = FALSE;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `feature_name`

```

static struct feature_name_presentp {
  const char   *feature_name;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `feature_name_presentp`

```

static struct feature_name_presentp {
  const char   *feature_name;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `feature_names`

```
static const char *fnames[sizeof(maybe_feature) / sizeof(maybe_feature[0])];
const char * const *feature_names = fnames;

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `feature_ntlm`

```
bool feature_libz = FALSE;
bool feature_ntlm = FALSE;
bool feature_ntlm_wb = FALSE;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `feature_ntlm_wb`

```
bool feature_ntlm = FALSE;
bool feature_ntlm_wb = FALSE;
bool feature_spnego = FALSE;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `feature_presentp`

```
  const char   *feature_name;
  bool         *feature_presentp;
  int           feature_bitmask;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `feature_spnego`

```
bool feature_ntlm_wb = FALSE;
bool feature_spnego = FALSE;
bool feature_ssl = FALSE;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `feature_ssl`

```
bool feature_spnego = FALSE;
bool feature_ssl = FALSE;
bool feature_tls_srp = FALSE;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `feature_tls_srp`

```
bool feature_ssl = FALSE;
bool feature_tls_srp = FALSE;
bool feature_zstd = FALSE;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `feature_zstd`

```
bool feature_tls_srp = FALSE;
bool feature_zstd = FALSE;

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `features`

```
 * the latter is not returned by curl_version_info(), it is built from
 * the returned features bit mask.
 */
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `flag`

```
 * setting a global pointer 'curlinfo' to libcurl's runtime info
 * struct, count protocols and flag those we are interested in.
 * Global pointer fea...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `fnames`

```

static const char *fnames[sizeof(maybe_feature) / sizeof(maybe_feature[0])];
const char * const *feature_names = fnames;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `for`

```

/* global variable definitions, for libcurl runtime info */

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `found`

```
 * Return the address of the protocol name listed by the library, or NULL if
 * not found.
 * Although this may seem useless, this always returns the ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `from`

```
 * Global pointer feature_names is set to the feature names array. If
 * the latter is not returned by curl_version_info(), it is built from
 * the re...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `ftp`

```
const char *proto_file = NULL;
const char *proto_ftp = NULL;
const char *proto_ftps = NULL;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `ftps`

```
const char *proto_ftp = NULL;
const char *proto_ftps = NULL;
const char *proto_http = NULL;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `functions`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_libinfo_c_docs.md)


## G

### `GSS`

```
  {"gsasl",          NULL,                CURL_VERSION_GSASL},
  {"GSS-API",        NULL,                CURL_VERSION_GSSAPI},
  {"HSTS",           &f...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `Global`

```
 * struct, count protocols and flag those we are interested in.
 * Global pointer feature_names is set to the feature names array. If
 * the latter is...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `get_libcurl_info`

```

CURLcode get_libcurl_info(void)
{
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `given`

```
 * Although this may seem useless, this always returns the same address for
 * a given protocol and thus allows comparing pointers rather than strings...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `global`

```

/* global variable definitions, for libcurl runtime info */

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `gsasl`

```
  {"Debug",          NULL,                CURL_VERSION_DEBUG},
  {"gsasl",          NULL,                CURL_VERSION_GSASL},
  {"GSS-API",        NUL...
```

[↑ Back to docs](tool_libinfo_c_docs.md)


## H

### `HSTS`

```
  {"GSS-API",        NULL,                CURL_VERSION_GSSAPI},
  {"HSTS",           &feature_hsts,       CURL_VERSION_HSTS},
  {"HTTP2",          &fe...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `HTTP2`

```
  {"HSTS",           &feature_hsts,       CURL_VERSION_HSTS},
  {"HTTP2",          &feature_http2,      CURL_VERSION_HTTP2},
  {"HTTP3",          &fea...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `HTTP3`

```
  {"HTTP2",          &feature_http2,      CURL_VERSION_HTTP2},
  {"HTTP3",          &feature_http3,      CURL_VERSION_HTTP3},
  {"HTTPS-proxy",    &fe...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `HTTPS`

```
  {"HTTP3",          &feature_http3,      CURL_VERSION_HTTP3},
  {"HTTPS-proxy",    &feature_httpsproxy, CURL_VERSION_HTTPS_PROXY},
  {"IDN",         ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_libinfo_c_docs.md)


## I

### `IDN`

```
  {"HTTPS-proxy",    &feature_httpsproxy, CURL_VERSION_HTTPS_PROXY},
  {"IDN",            NULL,                CURL_VERSION_IDN},
  {"IPv6",          ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `IPv6`

```
  {"IDN",            NULL,                CURL_VERSION_IDN},
  {"IPv6",           NULL,                CURL_VERSION_IPV6},
  {"Kerberos",       NULL, ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `Identify`

```
    for(builtin = built_in_protos; !result && *builtin; builtin++) {
      /* Identify protocols we are interested in. */
      for(p = possibly_built...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `info`

```

#include "tool_libinfo.h"

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `information`

```
/*
 * libcurl_info_init: retrieves runtime information about libcurl,
 * setting a global pointer 'curlinfo' to libcurl's runtime info
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `int`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `interested`

```
 * setting a global pointer 'curlinfo' to libcurl's runtime info
 * struct, count protocols and flag those we are interested in.
 * Global pointer fea...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `ipfs`

```
const char *proto_tftp = NULL;
const char *proto_ipfs = "ipfs";
const char *proto_ipns = "ipns";
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `ipns`

```
const char *proto_ipfs = "ipfs";
const char *proto_ipns = "ipns";

```

[↑ Back to docs](tool_libinfo_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `Keep`

```
} const maybe_feature[] = {
  /* Keep alphabetically sorted. */
  {"alt-svc",        &feature_altsvc,     CURL_VERSION_ALTSVC},
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `Kerberos`

```
  {"IPv6",           NULL,                CURL_VERSION_IPV6},
  {"Kerberos",       NULL,                CURL_VERSION_KERBEROS5},
  {"Largefile",      ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_libinfo_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `Largefile`

```
  {"Kerberos",       NULL,                CURL_VERSION_KERBEROS5},
  {"Largefile",      NULL,                CURL_VERSION_LARGEFILE},
  {"libz",      ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `latter`

```
 * Global pointer feature_names is set to the feature names array. If
 * the latter is not returned by curl_version_info(), it is built from
 * the re...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `libcurl`

```

/* global variable definitions, for libcurl runtime info */

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `libcurl_info_init`

```
/*
 * libcurl_info_init: retrieves runtime information about libcurl,
 * setting a global pointer 'curlinfo' to libcurl's runtime info
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `library`

```
/* Tokenize a protocol name.
 * Return the address of the protocol name listed by the library, or NULL if
 * not found.
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `libz`

```
bool feature_httpsproxy = FALSE;
bool feature_libz = FALSE;
bool feature_ntlm = FALSE;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `listed`

```
/* Tokenize a protocol name.
 * Return the address of the protocol name listed by the library, or NULL if
 * not found.
```

[↑ Back to docs](tool_libinfo_c_docs.md)


## M

### `MultiSSL`

```
  {"libz",           &feature_libz,       CURL_VERSION_LIBZ},
  {"MultiSSL",       NULL,                CURL_VERSION_MULTI_SSL},
  {"NTLM",           ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `mask`

```
  bool         *feature_presentp;
  int           feature_bitmask;
} const maybe_feature[] = {
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `maybe_feature`

```
  int           feature_bitmask;
} const maybe_feature[] = {
  /* Keep alphabetically sorted. */
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_libinfo_c_docs.md)


## N

### `NTLM`

```
  {"MultiSSL",       NULL,                CURL_VERSION_MULTI_SSL},
  {"NTLM",           &feature_ntlm,       CURL_VERSION_NTLM},
  {"NTLM_WB",        ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `NTLM_WB`

```
  {"NTLM",           &feature_ntlm,       CURL_VERSION_NTLM},
  {"NTLM_WB",        &feature_ntlm_wb,    CURL_VERSION_NTLM_WB},
  {"PSL",            NU...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `NULL`

```

static const char *no_protos = NULL;

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `name`

```

static struct proto_name_tokenp {
  const char   *proto_name;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `names`

```

static const char *fnames[sizeof(maybe_feature) / sizeof(maybe_feature[0])];
const char * const *feature_names = fnames;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `no_protos`

```

static const char *no_protos = NULL;

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `not`

```
 * Global pointer feature_names is set to the feature names array. If
 * the latter is not returned by curl_version_info(), it is built from
 * the re...
```

[↑ Back to docs](tool_libinfo_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `our`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `own`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_libinfo_c_docs.md)


## P

### `PSL`

```
  {"NTLM_WB",        &feature_ntlm_wb,    CURL_VERSION_NTLM_WB},
  {"PSL",            NULL,                CURL_VERSION_PSL},
  {"SPNEGO",         &fe...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `Pointer`

```

  /* Pointer to libcurl's runtime version information */
  curlinfo = curl_version_info(CURLVERSION_NOW);
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `pointer`

```
 * libcurl_info_init: retrieves runtime information about libcurl,
 * setting a global pointer 'curlinfo' to libcurl's runtime info
 * struct, count p...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `pointers`

```
 * Although this may seem useless, this always returns the same address for
 * a given protocol and thus allows comparing pointers rather than strings...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `possibly_built_in`

```
  const char  **proto_tokenp;
} const possibly_built_in[] = {
  { "file",     &proto_file  },
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `printf`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `program`

```
 * a given protocol and thus allows comparing pointers rather than strings.
 * In addition, the returned pointer is not deallocated until the program ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `proto`

```

static const char *no_protos = NULL;

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `proto_count`

```

size_t proto_count = 0;

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `proto_file`

```

const char *proto_file = NULL;
const char *proto_ftp = NULL;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `proto_ftp`

```
const char *proto_file = NULL;
const char *proto_ftp = NULL;
const char *proto_ftps = NULL;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `proto_ftps`

```
const char *proto_ftp = NULL;
const char *proto_ftps = NULL;
const char *proto_http = NULL;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `proto_http`

```
const char *proto_ftps = NULL;
const char *proto_http = NULL;
const char *proto_https = NULL;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `proto_https`

```
const char *proto_http = NULL;
const char *proto_https = NULL;
const char *proto_rtsp = NULL;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `proto_ipfs`

```
const char *proto_tftp = NULL;
const char *proto_ipfs = "ipfs";
const char *proto_ipns = "ipns";
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `proto_ipns`

```
const char *proto_ipfs = "ipfs";
const char *proto_ipns = "ipns";

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `proto_name`

```

static struct proto_name_tokenp {
  const char   *proto_name;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `proto_name_tokenp`

```

static struct proto_name_tokenp {
  const char   *proto_name;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `proto_rtsp`

```
const char *proto_https = NULL;
const char *proto_rtsp = NULL;
const char *proto_scp = NULL;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `proto_scp`

```
const char *proto_rtsp = NULL;
const char *proto_scp = NULL;
const char *proto_sftp = NULL;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `proto_sftp`

```
const char *proto_scp = NULL;
const char *proto_sftp = NULL;
const char *proto_tftp = NULL;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `proto_tftp`

```
const char *proto_sftp = NULL;
const char *proto_tftp = NULL;
const char *proto_ipfs = "ipfs";
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `proto_token`

```
  const char   *proto_name;
  const char  **proto_tokenp;
} const possibly_built_in[] = {
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `proto_tokenp`

```
  const char   *proto_name;
  const char  **proto_tokenp;
} const possibly_built_in[] = {
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `protocol`

```
 * setting a global pointer 'curlinfo' to libcurl's runtime info
 * struct, count protocols and flag those we are interested in.
 * Global pointer fea...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `protocols`

```
 * setting a global pointer 'curlinfo' to libcurl's runtime info
 * struct, count protocols and flag those we are interested in.
 * Global pointer fea...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `proxy`

```
bool feature_http3 = FALSE;
bool feature_httpsproxy = FALSE;
bool feature_libz = FALSE;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_libinfo_c_docs.md)


## R

### `Return`

```
/* Tokenize a protocol name.
 * Return the address of the protocol name listed by the library, or NULL if
 * not found.
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `rather`

```
 * Although this may seem useless, this always returns the same address for
 * a given protocol and thus allows comparing pointers rather than strings...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `result`

```
{
  CURLcode result = CURLE_OK;
  const char *const *builtin;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `retrieves`

```
/*
 * libcurl_info_init: retrieves runtime information about libcurl,
 * setting a global pointer 'curlinfo' to libcurl's runtime info
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `return`

```
 * Global pointer feature_names is set to the feature names array. If
 * the latter is not returned by curl_version_info(), it is built from
 * the re...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `returned`

```
 * Global pointer feature_names is set to the feature names array. If
 * the latter is not returned by curl_version_info(), it is built from
 * the re...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `returns`

```
 * not found.
 * Although this may seem useless, this always returns the same address for
 * a given protocol and thus allows comparing pointers rathe...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `rtsp`

```
const char *proto_https = NULL;
const char *proto_rtsp = NULL;
const char *proto_scp = NULL;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `runtime`

```

/* global variable definitions, for libcurl runtime info */

```

[↑ Back to docs](tool_libinfo_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `SPNEGO`

```
  {"PSL",            NULL,                CURL_VERSION_PSL},
  {"SPNEGO",         &feature_spnego,     CURL_VERSION_SPNEGO},
  {"SSL",            &fea...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `SRP`

```
  {"threadsafe",     NULL,                CURL_VERSION_THREADSAFE},
  {"TLS-SRP",        &feature_tls_srp,    CURL_VERSION_TLSAUTH_SRP},
  {"TrackMemo...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `SSL`

```
  {"libz",           &feature_libz,       CURL_VERSION_LIBZ},
  {"MultiSSL",       NULL,                CURL_VERSION_MULTI_SSL},
  {"NTLM",           ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `SSPI`

```
  {"SSL",            &feature_ssl,        CURL_VERSION_SSL},
  {"SSPI",           NULL,                CURL_VERSION_SSPI},
  {"threadsafe",     NULL, ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `same`

```
 * not found.
 * Although this may seem useless, this always returns the same address for
 * a given protocol and thus allows comparing pointers rathe...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `scp`

```
const char *proto_rtsp = NULL;
const char *proto_scp = NULL;
const char *proto_sftp = NULL;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `seem`

```
 * not found.
 * Although this may seem useless, this always returns the same address for
 * a given protocol and thus allows comparing pointers rathe...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `set`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `setting`

```
 * libcurl_info_init: retrieves runtime information about libcurl,
 * setting a global pointer 'curlinfo' to libcurl's runtime info
 * struct, count p...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `sftp`

```
const char *proto_scp = NULL;
const char *proto_sftp = NULL;
const char *proto_tftp = NULL;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `size_t`

```

size_t proto_count = 0;

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `sizeof`

```

static const char *fnames[sizeof(maybe_feature) / sizeof(maybe_feature[0])];
const char * const *feature_names = fnames;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `sorted`

```
} const maybe_feature[] = {
  /* Keep alphabetically sorted. */
  {"alt-svc",        &feature_altsvc,     CURL_VERSION_ALTSVC},
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `static`

```

static const char *no_protos = NULL;

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `strcase`

```

#include "strcase.h"

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `strings`

```
 * Although this may seem useless, this always returns the same address for
 * a given protocol and thus allows comparing pointers rather than strings...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `struct`

```

static struct proto_name_tokenp {
  const char   *proto_name;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `svc`

```

bool feature_altsvc = FALSE;
bool feature_brotli = FALSE;
```

[↑ Back to docs](tool_libinfo_c_docs.md)


## T

### `TLS`

```
  {"threadsafe",     NULL,                CURL_VERSION_THREADSAFE},
  {"TLS-SRP",        &feature_tls_srp,    CURL_VERSION_TLSAUTH_SRP},
  {"TrackMemo...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `TRUE`

```
        if(p->feature_presentp)
          *p->feature_presentp = TRUE;
        break;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `Tokenize`

```

/* Tokenize a protocol name.
 * Return the address of the protocol name listed by the library, or NULL if
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `TrackMemory`

```
  {"TLS-SRP",        &feature_tls_srp,    CURL_VERSION_TLSAUTH_SRP},
  {"TrackMemory",    NULL,                CURL_VERSION_CURLDEBUG},
  {"Unicode", ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `tftp`

```
const char *proto_sftp = NULL;
const char *proto_tftp = NULL;
const char *proto_ipfs = "ipfs";
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `than`

```
 * Although this may seem useless, this always returns the same address for
 * a given protocol and thus allows comparing pointers rather than strings...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `those`

```
 * setting a global pointer 'curlinfo' to libcurl's runtime info
 * struct, count protocols and flag those we are interested in.
 * Global pointer fea...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `threadsafe`

```
  {"SSPI",           NULL,                CURL_VERSION_SSPI},
  {"threadsafe",     NULL,                CURL_VERSION_THREADSAFE},
  {"TLS-SRP",       ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `thus`

```
 * Although this may seem useless, this always returns the same address for
 * a given protocol and thus allows comparing pointers rather than strings...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `tool_libinfo`

```

#include "tool_libinfo.h"

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_libinfo_c_docs.md)


## U

### `Unicode`

```
  {"TrackMemory",    NULL,                CURL_VERSION_CURLDEBUG},
  {"Unicode",        NULL,                CURL_VERSION_UNICODE},
  {"UnixSockets", ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `UnixSockets`

```
  {"Unicode",        NULL,                CURL_VERSION_UNICODE},
  {"UnixSockets",    NULL,                CURL_VERSION_UNIX_SOCKETS},
  {"zstd",     ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `until`

```
 * a given protocol and thus allows comparing pointers rather than strings.
 * In addition, the returned pointer is not deallocated until the program ...
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `useless`

```
 * not found.
 * Although this may seem useless, this always returns the same address for
 * a given protocol and thus allows comparing pointers rathe...
```

[↑ Back to docs](tool_libinfo_c_docs.md)


## V

### `variable`

```

/* global variable definitions, for libcurl runtime info */

```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `version`

```

curl_version_info_data *curlinfo = NULL;
const char * const *built_in_protos = &no_protos;
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `void`

```

CURLcode get_libcurl_info(void)
{
```

[↑ Back to docs](tool_libinfo_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_libinfo_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_libinfo_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_libinfo_c_docs.md)


## Z

### `zstd`

```
bool feature_tls_srp = FALSE;
bool feature_zstd = FALSE;

```

[↑ Back to docs](tool_libinfo_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
