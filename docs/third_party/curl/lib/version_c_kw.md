# Keywords Index: version.c

**Source:** `third_party/curl/lib/version.c`
**Total Keywords:** 477

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](version_c_docs.md)

### `API`

```
  {
    LDAPAPIInfo api;
    api.ldapai_info_version = LDAP_API_INFO_VERSION;
```

[↑ Back to docs](version_c_docs.md)

### `AppleIDN`

```
#elif defined(USE_APPLE_IDN)
  src[i++] = (char *)"AppleIDN";
#endif
```

[↑ Back to docs](version_c_docs.md)

### `AsynchDNS`

```
#ifdef CURLRES_ASYNCH
  FEATURE("AsynchDNS",   NULL,                CURL_VERSION_ASYNCHDNS),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `allows`

```
 * Keep the features alphabetically sorted.
 * Use FEATURE() macro to define an entry: this allows documentation check.
 */
```

[↑ Back to docs](version_c_docs.md)

### `alphabetically`

```

   Keep the list sorted alphabetically. It is also written so that each
   protocol line has its own #if line to make things easier on the eye.
```

[↑ Back to docs](version_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](version_c_docs.md)

### `alt`

```
#ifndef CURL_DISABLE_ALTSVC
  FEATURE("alt-svc",     NULL,                CURL_VERSION_ALTSVC),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](version_c_docs.md)

### `any`

```
 * It is implemented to work multi-threaded by making sure repeated invokes
 * generate the exact same string and never write any temporary data like
...
```

[↑ Back to docs](version_c_docs.md)

### `api`

```
  {
    LDAPAPIInfo api;
    api.ldapai_info_version = LDAP_API_INFO_VERSION;
```

[↑ Back to docs](version_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](version_c_docs.md)

### `ares`

```
#  endif
#  include <ares.h>
#endif
```

[↑ Back to docs](version_c_docs.md)

### `ares_num`

```
    version_info.ares = ares_version(&aresnum);
    version_info.ares_num = aresnum;
  }
```

[↑ Back to docs](version_c_docs.md)

### `ares_version`

```
#ifdef USE_ARES
  char cares_version[40];
#endif
```

[↑ Back to docs](version_c_docs.md)

### `aresnum`

```
  {
    int aresnum;
    version_info.ares = ares_version(&aresnum);
```

[↑ Back to docs](version_c_docs.md)

### `array`

```

  /* Get available features, build bitmask and names array. */
  n = 0;
```

[↑ Back to docs](version_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](version_c_docs.md)

### `avoid`

```

  (void)stamp; /* avoid compiler warnings, we do not use this */

```

[↑ Back to docs](version_c_docs.md)


## B

### `BrotliDecoderVersion`

```
{
  uint32_t brotli_version = BrotliDecoderVersion();
  unsigned int major = brotli_version >> 24;
```

[↑ Back to docs](version_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](version_c_docs.md)

### `ber_memvfree`

```
      ldap_memfree(api.ldapai_vendor_name);
      ber_memvfree((void **)api.ldapai_extensions);
    }
```

[↑ Back to docs](version_c_docs.md)

### `between`

```
 *
 * Warning: the value returned by these should not change between
 * curl_global_init() and curl_global_cleanup() calls.
```

[↑ Back to docs](version_c_docs.md)

### `bitmask`

```

#define FEATURE(name, present, bitmask) {(name), (present), (bitmask)}

```

[↑ Back to docs](version_c_docs.md)

### `br_version`

```
#ifdef HAVE_BROTLI
  char br_version[40] = "brotli/";
#endif
```

[↑ Back to docs](version_c_docs.md)

### `break`

```
    if(outlen <= (n + 2))
      break;
    if(j) {
```

[↑ Back to docs](version_c_docs.md)

### `brotli`

```
#if defined(__GNUC__)
/* Ignore -Wvla warnings in brotli headers */
#pragma GCC diagnostic push
```

[↑ Back to docs](version_c_docs.md)

### `brotli_buffer`

```
#ifdef HAVE_BROTLI
  static char brotli_buffer[80];
#endif
```

[↑ Back to docs](version_c_docs.md)

### `brotli_ver_num`

```
  NULL, /* ssh lib version */
  0,    /* brotli_ver_num */
  NULL, /* brotli version */
```

[↑ Back to docs](version_c_docs.md)

### `brotli_version`

```
#ifdef HAVE_BROTLI
static void brotli_version(char *buf, size_t bufsz)
{
```

[↑ Back to docs](version_c_docs.md)

### `buf`

```
#ifdef HAVE_BROTLI
static void brotli_version(char *buf, size_t bufsz)
{
```

[↑ Back to docs](version_c_docs.md)

### `buffer`

```
/*
 * curl_version() returns a pointer to a static buffer.
 *
```

[↑ Back to docs](version_c_docs.md)

### `bufsz`

```
#ifdef HAVE_BROTLI
static void brotli_version(char *buf, size_t bufsz)
{
```

[↑ Back to docs](version_c_docs.md)

### `build`

```
  LIBCURL_VERSION_NUM,
  OS,   /* as found by configure or set by hand at build-time */
  0,    /* features bitmask is built at runtime */
```

[↑ Back to docs](version_c_docs.md)

### `built`

```
  OS,   /* as found by configure or set by hand at build-time */
  0,    /* features bitmask is built at runtime */
  NULL, /* ssl_version */
```

[↑ Back to docs](version_c_docs.md)


## C

### `CARES_STATICLIB`

```
#ifdef USE_ARES
#  if defined(CURL_STATICLIB) && !defined(CARES_STATICLIB) &&   \
  defined(_WIN32)
```

[↑ Back to docs](version_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](version_c_docs.md)

### `CURLDEBUG`

```
#endif
#ifdef CURLDEBUG
  FEATURE("TrackMemory", NULL,                CURL_VERSION_CURLDEBUG),
```

[↑ Back to docs](version_c_docs.md)

### `CURLRES_ASYNCH`

```
#endif
#ifdef CURLRES_ASYNCH
  FEATURE("AsynchDNS",   NULL,                CURL_VERSION_ASYNCHDNS),
```

[↑ Back to docs](version_c_docs.md)

### `CURLVERSION_NOW`

```
static curl_version_info_data version_info = {
  CURLVERSION_NOW,
  LIBCURL_VERSION,
```

[↑ Back to docs](version_c_docs.md)

### `CURL_CA_BUNDLE`

```
  NULL, /* quic library string */
#ifdef CURL_CA_BUNDLE
  CURL_CA_BUNDLE, /* cainfo */
```

[↑ Back to docs](version_c_docs.md)

### `CURL_CA_PATH`

```
#endif
#ifdef CURL_CA_PATH
  CURL_CA_PATH,  /* capath */
```

[↑ Back to docs](version_c_docs.md)

### `CURL_DISABLE_ALTSVC`

```
static const struct feat features_table[] = {
#ifndef CURL_DISABLE_ALTSVC
  FEATURE("alt-svc",     NULL,                CURL_VERSION_ALTSVC),
```

[↑ Back to docs](version_c_docs.md)

### `CURL_DISABLE_DICT`

```
static const char * const supported_protocols[] = {
#ifndef CURL_DISABLE_DICT
  "dict",
```

[↑ Back to docs](version_c_docs.md)

### `CURL_DISABLE_FILE`

```
#endif
#ifndef CURL_DISABLE_FILE
  "file",
```

[↑ Back to docs](version_c_docs.md)

### `CURL_DISABLE_FTP`

```
#endif
#ifndef CURL_DISABLE_FTP
  "ftp",
```

[↑ Back to docs](version_c_docs.md)

### `CURL_DISABLE_GOPHER`

```
#endif
#ifndef CURL_DISABLE_GOPHER
  "gopher",
```

[↑ Back to docs](version_c_docs.md)

### `CURL_DISABLE_HSTS`

```
#endif
#ifndef CURL_DISABLE_HSTS
  FEATURE("HSTS",        NULL,                CURL_VERSION_HSTS),
```

[↑ Back to docs](version_c_docs.md)

### `CURL_DISABLE_HTTP`

```
#endif
#ifndef CURL_DISABLE_HTTP
  "http",
```

[↑ Back to docs](version_c_docs.md)

### `CURL_DISABLE_IMAP`

```
#endif
#ifndef CURL_DISABLE_IMAP
  "imap",
```

[↑ Back to docs](version_c_docs.md)

### `CURL_DISABLE_LDAP`

```
#endif
#ifndef CURL_DISABLE_LDAP
  "ldap",
```

[↑ Back to docs](version_c_docs.md)

### `CURL_DISABLE_LDAPS`

```
  "ldap",
#if !defined(CURL_DISABLE_LDAPS) && \
    ((defined(USE_OPENLDAP) && defined(USE_SSL)) || \
```

[↑ Back to docs](version_c_docs.md)

### `CURL_DISABLE_MQTT`

```
#endif
#ifndef CURL_DISABLE_MQTT
  "mqtt",
```

[↑ Back to docs](version_c_docs.md)

### `CURL_DISABLE_POP3`

```
#endif
#ifndef CURL_DISABLE_POP3
  "pop3",
```

[↑ Back to docs](version_c_docs.md)

### `CURL_DISABLE_PROXY`

```

#if defined(USE_SSL) && !defined(CURL_DISABLE_PROXY) && \
  !defined(CURL_DISABLE_HTTP)
```

[↑ Back to docs](version_c_docs.md)

### `CURL_DISABLE_RTSP`

```
#endif
#ifndef CURL_DISABLE_RTSP
  "rtsp",
```

[↑ Back to docs](version_c_docs.md)

### `CURL_DISABLE_SMB`

```
#endif
#if !defined(CURL_DISABLE_SMB) && defined(USE_CURL_NTLM_CORE)
  "smb",
```

[↑ Back to docs](version_c_docs.md)

### `CURL_DISABLE_SMTP`

```
#endif
#ifndef CURL_DISABLE_SMTP
  "smtp",
```

[↑ Back to docs](version_c_docs.md)

### `CURL_DISABLE_TELNET`

```
#endif
#ifndef CURL_DISABLE_TELNET
  "telnet",
```

[↑ Back to docs](version_c_docs.md)

### `CURL_DISABLE_TFTP`

```
#endif
#ifndef CURL_DISABLE_TFTP
  "tftp",
```

[↑ Back to docs](version_c_docs.md)

### `CURL_STATICLIB`

```
#ifdef USE_ARES
#  if defined(CURL_STATICLIB) && !defined(CARES_STATICLIB) &&   \
  defined(_WIN32)
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION`

```
#ifdef DEBUGBUILD
  /* Override version string when environment variable CURL_VERSION is set */
  const char *debugversion = getenv("CURL_VERSION");
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_ALTSVC`

```
#ifndef CURL_DISABLE_ALTSVC
  FEATURE("alt-svc",     NULL,                CURL_VERSION_ALTSVC),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_ASYNCHDNS`

```
#ifdef CURLRES_ASYNCH
  FEATURE("AsynchDNS",   NULL,                CURL_VERSION_ASYNCHDNS),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_BROTLI`

```
#ifdef HAVE_BROTLI
  FEATURE("brotli",      NULL,                CURL_VERSION_BROTLI),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_CURLDEBUG`

```
#ifdef CURLDEBUG
  FEATURE("TrackMemory", NULL,                CURL_VERSION_CURLDEBUG),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_DEBUG`

```
#ifdef DEBUGBUILD
  FEATURE("Debug",       NULL,                CURL_VERSION_DEBUG),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_GSASL`

```
#ifdef USE_GSASL
  FEATURE("gsasl",       NULL,                CURL_VERSION_GSASL),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_GSSAPI`

```
#ifdef HAVE_GSSAPI
  FEATURE("GSS-API",     NULL,                CURL_VERSION_GSSAPI),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_HSTS`

```
#ifndef CURL_DISABLE_HSTS
  FEATURE("HSTS",        NULL,                CURL_VERSION_HSTS),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_HTTP2`

```
#if defined(USE_NGHTTP2)
  FEATURE("HTTP2",       NULL,                CURL_VERSION_HTTP2),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_HTTP3`

```
#if defined(USE_HTTP3)
  FEATURE("HTTP3",       NULL,                CURL_VERSION_HTTP3),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_HTTPS_PROXY`

```
  !defined(CURL_DISABLE_HTTP)
  FEATURE("HTTPS-proxy", https_proxy_present, CURL_VERSION_HTTPS_PROXY),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_IDN`

```
#if defined(USE_LIBIDN2) || defined(USE_WIN32_IDN) || defined(USE_APPLE_IDN)
  FEATURE("IDN",         idn_present,         CURL_VERSION_IDN),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_IPV6`

```
#ifdef USE_IPV6
  FEATURE("IPv6",        NULL,                CURL_VERSION_IPV6),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_KERBEROS5`

```
#ifdef USE_KERBEROS5
  FEATURE("Kerberos",    NULL,                CURL_VERSION_KERBEROS5),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_LARGEFILE`

```
    ( (SIZEOF_OFF_T > 4) || defined(USE_WIN32_LARGE_FILES) )
  FEATURE("Largefile",   NULL,                CURL_VERSION_LARGEFILE),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_LIBZ`

```
#ifdef HAVE_LIBZ
  FEATURE("libz",        NULL,                CURL_VERSION_LIBZ),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_MULTI_SSL`

```
#ifdef CURL_WITH_MULTI_SSL
  FEATURE("MultiSSL",    NULL,                CURL_VERSION_MULTI_SSL),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_NTLM`

```
#ifdef USE_NTLM
  FEATURE("NTLM",        NULL,                CURL_VERSION_NTLM),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_PSL`

```
#if defined(USE_LIBPSL)
  FEATURE("PSL",         NULL,                CURL_VERSION_PSL),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_SPNEGO`

```
#ifdef USE_SPNEGO
  FEATURE("SPNEGO",      NULL,                CURL_VERSION_SPNEGO),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_SSL`

```
#ifdef USE_SSL
  FEATURE("SSL",         NULL,                CURL_VERSION_SSL),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_SSPI`

```
#ifdef USE_WINDOWS_SSPI
  FEATURE("SSPI",        NULL,                CURL_VERSION_SSPI),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_THREADSAFE`

```
#ifdef GLOBAL_INIT_IS_THREADSAFE
  FEATURE("threadsafe",  NULL,                CURL_VERSION_THREADSAFE),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_TLSAUTH_SRP`

```
#ifdef USE_TLS_SRP
  FEATURE("TLS-SRP",     NULL,                CURL_VERSION_TLSAUTH_SRP),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_UNICODE`

```
#if defined(_WIN32) && defined(UNICODE) && defined(_UNICODE)
  FEATURE("Unicode",     NULL,                CURL_VERSION_UNICODE),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_UNIX_SOCKETS`

```
#ifdef USE_UNIX_SOCKETS
  FEATURE("UnixSockets", NULL,                CURL_VERSION_UNIX_SOCKETS),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_VERSION_ZSTD`

```
#ifdef HAVE_ZSTD
  FEATURE("zstd",        NULL,                CURL_VERSION_ZSTD),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `CURL_WITH_MULTI_SSL`

```
#endif
#ifdef CURL_WITH_MULTI_SSL
  FEATURE("MultiSSL",    NULL,                CURL_VERSION_MULTI_SSL),
```

[↑ Back to docs](version_c_docs.md)

### `CURLversion`

```

curl_version_info_data *curl_version_info(CURLversion stamp)
{
```

[↑ Back to docs](version_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](version_c_docs.md)

### `Curl_http2_ver`

```
#ifdef USE_NGHTTP2
  Curl_http2_ver(h2_version, sizeof(h2_version));
  src[i++] = h2_version;
```

[↑ Back to docs](version_c_docs.md)

### `Curl_quic_ver`

```
#ifdef USE_HTTP3
  Curl_quic_ver(h3_version, sizeof(h3_version));
  src[i++] = h3_version;
```

[↑ Back to docs](version_c_docs.md)

### `Curl_rtmp_version`

```
#ifdef USE_LIBRTMP
  Curl_rtmp_version(rtmp_version, sizeof(rtmp_version));
  src[i++] = rtmp_version;
```

[↑ Back to docs](version_c_docs.md)

### `Curl_ssh_version`

```
#ifdef USE_SSH
  Curl_ssh_version(ssh_version, sizeof(ssh_version));
  src[i++] = ssh_version;
```

[↑ Back to docs](version_c_docs.md)

### `Curl_ssl_supports`

```
  (void) info;
  return Curl_ssl_supports(NULL, SSLSUPP_HTTPS_PROXY);
}
```

[↑ Back to docs](version_c_docs.md)

### `Curl_ssl_version`

```
#ifdef USE_SSL
  Curl_ssl_version(ssl_version, sizeof(ssl_version));
  src[i++] = ssl_version;
```

[↑ Back to docs](version_c_docs.md)

### `cainfo`

```
#ifdef CURL_CA_BUNDLE
  CURL_CA_BUNDLE, /* cainfo */
#else
```

[↑ Back to docs](version_c_docs.md)

### `calls`

```
 * Warning: the value returned by these should not change between
 * curl_global_init() and curl_global_cleanup() calls.
 */
```

[↑ Back to docs](version_c_docs.md)

### `can`

```

#define VERSION_PARTS 16 /* number of substrings we can concatenate */

```

[↑ Back to docs](version_c_docs.md)

### `capath`

```
#ifdef CURL_CA_PATH
  CURL_CA_PATH,  /* capath */
#else
```

[↑ Back to docs](version_c_docs.md)

### `cares_version`

```
#ifdef USE_ARES
  char cares_version[40];
#endif
```

[↑ Back to docs](version_c_docs.md)

### `change`

```
 *
 * Warning: the value returned by these should not change between
 * curl_global_init() and curl_global_cleanup() calls.
```

[↑ Back to docs](version_c_docs.md)

### `char`

```
#ifdef HAVE_BROTLI
static void brotli_version(char *buf, size_t bufsz)
{
```

[↑ Back to docs](version_c_docs.md)

### `check`

```
  msnprintf(idn_version, sizeof(idn_version),
            "libidn2/%s", idn2_check_version(NULL));
  src[i++] = idn_version;
```

[↑ Back to docs](version_c_docs.md)

### `compiler`

```

  (void)stamp; /* avoid compiler warnings, we do not use this */

```

[↑ Back to docs](version_c_docs.md)

### `concatenate`

```

#define VERSION_PARTS 16 /* number of substrings we can concatenate */

```

[↑ Back to docs](version_c_docs.md)

### `configure`

```
  LIBCURL_VERSION_NUM,
  OS,   /* as found by configure or set by hand at build-time */
  0,    /* features bitmask is built at runtime */
```

[↑ Back to docs](version_c_docs.md)

### `const`

```
  size_t outlen;
  const char *src[VERSION_PARTS];
#ifdef USE_SSL
```

[↑ Back to docs](version_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](version_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](version_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](version_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](version_c_docs.md)

### `curl_global_cleanup`

```
 * Warning: the value returned by these should not change between
 * curl_global_init() and curl_global_cleanup() calls.
 */
```

[↑ Back to docs](version_c_docs.md)

### `curl_global_init`

```
 * Warning: the value returned by these should not change between
 * curl_global_init() and curl_global_cleanup() calls.
 */
```

[↑ Back to docs](version_c_docs.md)

### `curl_printf`

```
#include "vquic/vquic.h"
#include "curl_printf.h"
#include "easy_lock.h"
```

[↑ Back to docs](version_c_docs.md)

### `curl_rtmp`

```
#include <librtmp/rtmp.h>
#include "curl_rtmp.h"
#endif
```

[↑ Back to docs](version_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](version_c_docs.md)

### `curl_version`

```
/*
 * curl_version() returns a pointer to a static buffer.
 *
```

[↑ Back to docs](version_c_docs.md)

### `curl_version_info`

```

/* data for curl_version_info

```

[↑ Back to docs](version_c_docs.md)

### `curl_version_info_data`

```
#if defined(USE_LIBIDN2)
static int idn_present(curl_version_info_data *info)
{
```

[↑ Back to docs](version_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(i <= VERSION_PARTS);

```

[↑ Back to docs](version_c_docs.md)

### `DEBUGBUILD`

```

#ifdef DEBUGBUILD
  /* Override version string when environment variable CURL_VERSION is set */
```

[↑ Back to docs](version_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](version_c_docs.md)

### `Debug`

```
#ifdef DEBUGBUILD
  FEATURE("Debug",       NULL,                CURL_VERSION_DEBUG),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](version_c_docs.md)

### `data`

```
#include <curl/curl.h>
#include "urldata.h"
#include "vtls/vtls.h"
```

[↑ Back to docs](version_c_docs.md)

### `debugversion`

```
  /* Override version string when environment variable CURL_VERSION is set */
  const char *debugversion = getenv("CURL_VERSION");
  if(debugversion) ...
```

[↑ Back to docs](version_c_docs.md)

### `decode`

```
#endif
#include <brotli/decode.h>
#if defined(__GNUC__)
```

[↑ Back to docs](version_c_docs.md)

### `define`

```
#ifdef USE_ARES
#  if defined(CURL_STATICLIB) && !defined(CARES_STATICLIB) &&   \
  defined(_WIN32)
```

[↑ Back to docs](version_c_docs.md)

### `defined`

```
#ifdef USE_ARES
#  if defined(CURL_STATICLIB) && !defined(CARES_STATICLIB) &&   \
  defined(_WIN32)
```

[↑ Back to docs](version_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](version_c_docs.md)

### `diagnostic`

```
/* Ignore -Wvla warnings in brotli headers */
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wvla"
```

[↑ Back to docs](version_c_docs.md)

### `dict`

```
#ifndef CURL_DISABLE_DICT
  "dict",
#endif
```

[↑ Back to docs](version_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](version_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](version_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](version_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](version_c_docs.md)

### `documentation`

```
 * Keep the features alphabetically sorted.
 * Use FEATURE() macro to define an entry: this allows documentation check.
 */
```

[↑ Back to docs](version_c_docs.md)


## E

### `ECH`

```

#if defined(USE_SSL) && defined(USE_ECH)
static int ech_present(curl_version_info_data *info)
```

[↑ Back to docs](version_c_docs.md)

### `each`

```

   Keep the list sorted alphabetically. It is also written so that each
   protocol line has its own #if line to make things easier on the eye.
```

[↑ Back to docs](version_c_docs.md)

### `easier`

```
   Keep the list sorted alphabetically. It is also written so that each
   protocol line has its own #if line to make things easier on the eye.
 */
```

[↑ Back to docs](version_c_docs.md)

### `easy_lock`

```
#include "curl_printf.h"
#include "easy_lock.h"

```

[↑ Back to docs](version_c_docs.md)

### `ech_present`

```
#if defined(USE_SSL) && defined(USE_ECH)
static int ech_present(curl_version_info_data *info)
{
```

[↑ Back to docs](version_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](version_c_docs.md)

### `elif`

```
  src[i++] = idn_version;
#elif defined(USE_WIN32_IDN)
  src[i++] = (char *)"WinIDN";
```

[↑ Back to docs](version_c_docs.md)

### `else`

```
              num >> 16, (num >> 8) & 0xff, num & 0xff);
#else
    msnprintf(psl_version, sizeof(psl_version), "libpsl/%s",
```

[↑ Back to docs](version_c_docs.md)

### `endif`

```
#include <nghttp2/nghttp2.h>
#endif

```

[↑ Back to docs](version_c_docs.md)

### `entry`

```
 * Keep the features alphabetically sorted.
 * Use FEATURE() macro to define an entry: this allows documentation check.
 */
```

[↑ Back to docs](version_c_docs.md)

### `environment`

```
#ifdef DEBUGBUILD
  /* Override version string when environment variable CURL_VERSION is set */
  const char *debugversion = getenv("CURL_VERSION");
```

[↑ Back to docs](version_c_docs.md)

### `exact`

```
 * It is implemented to work multi-threaded by making sure repeated invokes
 * generate the exact same string and never write any temporary data like
...
```

[↑ Back to docs](version_c_docs.md)

### `existing`

```
  version_info.libz_version = zlibVersion();
  /* libz left NULL if non-existing */
#endif
```

[↑ Back to docs](version_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](version_c_docs.md)

### `eye`

```
   Keep the list sorted alphabetically. It is also written so that each
   protocol line has its own #if line to make things easier on the eye.
 */
```

[↑ Back to docs](version_c_docs.md)


## F

### `FEATURE`

```
 * Keep the features alphabetically sorted.
 * Use FEATURE() macro to define an entry: this allows documentation check.
 */
```

[↑ Back to docs](version_c_docs.md)

### `Feature`

```
/*
 * Feature presence runtime check functions.
 *
```

[↑ Back to docs](version_c_docs.md)

### `Features`

```
/*
 * Features table.
 *
```

[↑ Back to docs](version_c_docs.md)

### `feat`

```
 *
 * Keep the features alphabetically sorted.
 * Use FEATURE() macro to define an entry: this allows documentation check.
```

[↑ Back to docs](version_c_docs.md)

### `feature_names`

```

static const char *feature_names[sizeof(features_table) /
                                 sizeof(features_table[0])] = {NULL};
```

[↑ Back to docs](version_c_docs.md)

### `features`

```
 *
 * Keep the features alphabetically sorted.
 * Use FEATURE() macro to define an entry: this allows documentation check.
```

[↑ Back to docs](version_c_docs.md)

### `features_table`

```

static const struct feat features_table[] = {
#ifndef CURL_DISABLE_ALTSVC
```

[↑ Back to docs](version_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](version_c_docs.md)

### `final`

```
    size_t n = strlen(src[j]);
    /* we need room for a space, the string and the final zero */
    if(outlen <= (n + 2))
```

[↑ Back to docs](version_c_docs.md)

### `first`

```
    if(j) {
      /* prepend a space if not the first */
      *outp++ = ' ';
```

[↑ Back to docs](version_c_docs.md)

### `for`

```
  outlen = sizeof(out);
  for(j = 0; j < i; j++) {
    size_t n = strlen(src[j]);
```

[↑ Back to docs](version_c_docs.md)

### `found`

```
  LIBCURL_VERSION_NUM,
  OS,   /* as found by configure or set by hand at build-time */
  0,    /* features bitmask is built at runtime */
```

[↑ Back to docs](version_c_docs.md)

### `ftp`

```
#ifndef CURL_DISABLE_FTP
  "ftp",
#endif
```

[↑ Back to docs](version_c_docs.md)

### `ftps`

```
#if defined(USE_SSL) && !defined(CURL_DISABLE_FTP)
  "ftps",
#endif
```

[↑ Back to docs](version_c_docs.md)

### `functions`

```
/*
 * Feature presence runtime check functions.
 *
```

[↑ Back to docs](version_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](version_c_docs.md)


## G

### `GCC`

```
/* Ignore -Wvla warnings in brotli headers */
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wvla"
```

[↑ Back to docs](version_c_docs.md)

### `GLOBAL_INIT_IS_THREADSAFE`

```
#endif
#ifdef GLOBAL_INIT_IS_THREADSAFE
  FEATURE("threadsafe",  NULL,                CURL_VERSION_THREADSAFE),
```

[↑ Back to docs](version_c_docs.md)

### `GSS`

```
#endif
#ifdef HAVE_GSSAPI
  FEATURE("GSS-API",     NULL,                CURL_VERSION_GSSAPI),
```

[↑ Back to docs](version_c_docs.md)

### `Get`

```

  /* Get available features, build bitmask and names array. */
  n = 0;
```

[↑ Back to docs](version_c_docs.md)

### `generate`

```
 * It is implemented to work multi-threaded by making sure repeated invokes
 * generate the exact same string and never write any temporary data like
...
```

[↑ Back to docs](version_c_docs.md)

### `getenv`

```
  /* Override version string when environment variable CURL_VERSION is set */
  const char *debugversion = getenv("CURL_VERSION");
  if(debugversion) ...
```

[↑ Back to docs](version_c_docs.md)

### `given`

```
#ifdef USE_LIBIDN2
  /* This returns a version string if we use the given version or later,
     otherwise it returns NULL */
```

[↑ Back to docs](version_c_docs.md)

### `gopher`

```
#ifndef CURL_DISABLE_GOPHER
  "gopher",
#endif
```

[↑ Back to docs](version_c_docs.md)

### `gophers`

```
#if defined(USE_SSL) && !defined(CURL_DISABLE_GOPHER)
  "gophers",
#endif
```

[↑ Back to docs](version_c_docs.md)

### `gsasl`

```
#ifdef USE_GSASL
#include <gsasl.h>
#endif
```

[↑ Back to docs](version_c_docs.md)

### `gsasl_buf`

```
#ifdef USE_GSASL
  char gsasl_buf[30];
#endif
```

[↑ Back to docs](version_c_docs.md)

### `gsasl_check_version`

```
  msnprintf(gsasl_buf, sizeof(gsasl_buf), "libgsasl/%s",
            gsasl_check_version(NULL));
  src[i++] = gsasl_buf;
```

[↑ Back to docs](version_c_docs.md)

### `gsasl_version`

```
  {
    version_info.gsasl_version = gsasl_check_version(NULL);
  }
```

[↑ Back to docs](version_c_docs.md)


## H

### `HAVE_BROTLI`

```

#ifdef HAVE_BROTLI
#if defined(__GNUC__)
```

[↑ Back to docs](version_c_docs.md)

### `HAVE_GSSAPI`

```
#endif
#ifdef HAVE_GSSAPI
  FEATURE("GSS-API",     NULL,                CURL_VERSION_GSSAPI),
```

[↑ Back to docs](version_c_docs.md)

### `HAVE_LDAP_SSL`

```
    ((defined(USE_OPENLDAP) && defined(USE_SSL)) || \
     (!defined(USE_OPENLDAP) && defined(HAVE_LDAP_SSL)))
  "ldaps",
```

[↑ Back to docs](version_c_docs.md)

### `HAVE_LIBZ`

```

#ifdef HAVE_LIBZ
#include <zlib.h>
```

[↑ Back to docs](version_c_docs.md)

### `HAVE_ZSTD`

```

#ifdef HAVE_ZSTD
#include <zstd.h>
```

[↑ Back to docs](version_c_docs.md)

### `HSTS`

```
#endif
#ifndef CURL_DISABLE_HSTS
  FEATURE("HSTS",        NULL,                CURL_VERSION_HSTS),
```

[↑ Back to docs](version_c_docs.md)

### `HTTP2`

```

#ifdef USE_NGHTTP2
#include <nghttp2/nghttp2.h>
```

[↑ Back to docs](version_c_docs.md)

### `HTTP3`

```
#endif
#ifdef USE_HTTP3
  char h3_version[40];
```

[↑ Back to docs](version_c_docs.md)

### `HTTPS`

```
  (void) info;
  return Curl_ssl_supports(NULL, SSLSUPP_HTTPS_PROXY);
}
```

[↑ Back to docs](version_c_docs.md)

### `Hyper`

```
#ifdef USE_HYPER
  msnprintf(hyper_buf, sizeof(hyper_buf), "Hyper/%s", hyper_version());
  src[i++] = hyper_buf;
```

[↑ Back to docs](version_c_docs.md)

### `h2_version`

```
#ifdef USE_NGHTTP2
  char h2_version[40];
#endif
```

[↑ Back to docs](version_c_docs.md)

### `h3_version`

```
#ifdef USE_HTTP3
  char h3_version[40];
#endif
```

[↑ Back to docs](version_c_docs.md)

### `hand`

```
  LIBCURL_VERSION_NUM,
  OS,   /* as found by configure or set by hand at build-time */
  0,    /* features bitmask is built at runtime */
```

[↑ Back to docs](version_c_docs.md)

### `has`

```
   Keep the list sorted alphabetically. It is also written so that each
   protocol line has its own #if line to make things easier on the eye.
 */
```

[↑ Back to docs](version_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](version_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](version_c_docs.md)

### `headers`

```
#if defined(__GNUC__)
/* Ignore -Wvla warnings in brotli headers */
#pragma GCC diagnostic push
```

[↑ Back to docs](version_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](version_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](version_c_docs.md)

### `http2`

```
#ifdef USE_NGHTTP2
#include <nghttp2/nghttp2.h>
#endif
```

[↑ Back to docs](version_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](version_c_docs.md)

### `https_proxy_present`

```
  !defined(CURL_DISABLE_HTTP)
static int https_proxy_present(curl_version_info_data *info)
{
```

[↑ Back to docs](version_c_docs.md)

### `hyper_buf`

```
#ifdef USE_HYPER
  char hyper_buf[30];
#endif
```

[↑ Back to docs](version_c_docs.md)

### `hyper_buffer`

```
  {
    static char hyper_buffer[30];
    msnprintf(hyper_buffer, sizeof(hyper_buffer), "Hyper/%s", hyper_version());
```

[↑ Back to docs](version_c_docs.md)

### `hyper_version`

```
#ifdef USE_HYPER
  msnprintf(hyper_buf, sizeof(hyper_buf), "Hyper/%s", hyper_version());
  src[i++] = hyper_buf;
```

[↑ Back to docs](version_c_docs.md)


## I

### `IDN`

```

#ifdef USE_LIBIDN2
#include <idn2.h>
```

[↑ Back to docs](version_c_docs.md)

### `IDN2_VERSION`

```
     otherwise it returns NULL */
  version_info.libidn = idn2_check_version(IDN2_VERSION);
#endif
```

[↑ Back to docs](version_c_docs.md)

### `IPv6`

```
#ifdef USE_IPV6
  FEATURE("IPv6",        NULL,                CURL_VERSION_IPV6),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](version_c_docs.md)

### `Ignore`

```
#if defined(__GNUC__)
/* Ignore -Wvla warnings in brotli headers */
#pragma GCC diagnostic push
```

[↑ Back to docs](version_c_docs.md)

### `iconv`

```
  NULL, /* libidn version */
  0,    /* iconv version */
  NULL, /* ssh lib version */
```

[↑ Back to docs](version_c_docs.md)

### `idn2`

```
#ifdef USE_LIBIDN2
#include <idn2.h>
#endif
```

[↑ Back to docs](version_c_docs.md)

### `idn2_check_version`

```
  msnprintf(idn_version, sizeof(idn_version),
            "libidn2/%s", idn2_check_version(NULL));
  src[i++] = idn_version;
```

[↑ Back to docs](version_c_docs.md)

### `idn_present`

```
#if defined(USE_LIBIDN2)
static int idn_present(curl_version_info_data *info)
{
```

[↑ Back to docs](version_c_docs.md)

### `idn_version`

```
#if defined(USE_LIBIDN2)
  char idn_version[40];
#endif
```

[↑ Back to docs](version_c_docs.md)

### `ifdef`

```

#ifdef USE_NGHTTP2
#include <nghttp2/nghttp2.h>
```

[↑ Back to docs](version_c_docs.md)

### `ifndef`

```
static const char * const supported_protocols[] = {
#ifndef CURL_DISABLE_DICT
  "dict",
```

[↑ Back to docs](version_c_docs.md)

### `ignored`

```
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wvla"
#endif
```

[↑ Back to docs](version_c_docs.md)

### `imap`

```
#ifndef CURL_DISABLE_IMAP
  "imap",
#endif
```

[↑ Back to docs](version_c_docs.md)

### `imaps`

```
#if defined(USE_SSL) && !defined(CURL_DISABLE_IMAP)
  "imaps",
#endif
```

[↑ Back to docs](version_c_docs.md)

### `implemented`

```
 *
 * It is implemented to work multi-threaded by making sure repeated invokes
 * generate the exact same string and never write any temporary data li...
```

[↑ Back to docs](version_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](version_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](version_c_docs.md)

### `info`

```
    LDAPAPIInfo api;
    api.ldapai_info_version = LDAP_API_INFO_VERSION;

```

[↑ Back to docs](version_c_docs.md)

### `int`

```
#include "vquic/vquic.h"
#include "curl_printf.h"
#include "easy_lock.h"
```

[↑ Back to docs](version_c_docs.md)

### `invokes`

```
 *
 * It is implemented to work multi-threaded by making sure repeated invokes
 * generate the exact same string and never write any temporary data li...
```

[↑ Back to docs](version_c_docs.md)

### `its`

```
   Keep the list sorted alphabetically. It is also written so that each
   protocol line has its own #if line to make things easier on the eye.
 */
```

[↑ Back to docs](version_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](version_c_docs.md)

### `Keep`

```

   Keep the list sorted alphabetically. It is also written so that each
   protocol line has its own #if line to make things easier on the eye.
```

[↑ Back to docs](version_c_docs.md)

### `Kerberos`

```
#ifdef USE_KERBEROS5
  FEATURE("Kerberos",    NULL,                CURL_VERSION_KERBEROS5),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `kept`

```
  NULL, /* ssl_version */
  0,    /* ssl_version_num, this is kept at zero */
  NULL, /* zlib_version */
```

[↑ Back to docs](version_c_docs.md)


## L

### `LDAPAPIInfo`

```
  {
    LDAPAPIInfo api;
    api.ldapai_info_version = LDAP_API_INFO_VERSION;
```

[↑ Back to docs](version_c_docs.md)

### `LDAP_API_INFO_VERSION`

```
    LDAPAPIInfo api;
    api.ldapai_info_version = LDAP_API_INFO_VERSION;

```

[↑ Back to docs](version_c_docs.md)

### `LDAP_OPT_API_INFO`

```

    if(ldap_get_option(NULL, LDAP_OPT_API_INFO, &api) == LDAP_OPT_SUCCESS) {
      unsigned int patch = (unsigned int)(api.ldapai_vendor_version % 10...
```

[↑ Back to docs](version_c_docs.md)

### `LDAP_OPT_SUCCESS`

```

    if(ldap_get_option(NULL, LDAP_OPT_API_INFO, &api) == LDAP_OPT_SUCCESS) {
      unsigned int patch = (unsigned int)(api.ldapai_vendor_version % 10...
```

[↑ Back to docs](version_c_docs.md)

### `LIBCURL_NAME`

```

  src[i++] = LIBCURL_NAME "/" LIBCURL_VERSION;
#ifdef USE_SSL
```

[↑ Back to docs](version_c_docs.md)

### `LIBCURL_VERSION`

```

  src[i++] = LIBCURL_NAME "/" LIBCURL_VERSION;
#ifdef USE_SSL
```

[↑ Back to docs](version_c_docs.md)

### `LIBCURL_VERSION_NUM`

```
  LIBCURL_VERSION,
  LIBCURL_VERSION_NUM,
  OS,   /* as found by configure or set by hand at build-time */
```

[↑ Back to docs](version_c_docs.md)

### `Largefile`

```
    ( (SIZEOF_OFF_T > 4) || defined(USE_WIN32_LARGE_FILES) )
  FEATURE("Largefile",   NULL,                CURL_VERSION_LARGEFILE),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](version_c_docs.md)

### `later`

```
#ifdef USE_LIBIDN2
  /* This returns a version string if we use the given version or later,
     otherwise it returns NULL */
```

[↑ Back to docs](version_c_docs.md)

### `ldap`

```
#ifdef USE_OPENLDAP
#include <ldap.h>
#endif
```

[↑ Back to docs](version_c_docs.md)

### `ldap_buf`

```
#ifdef USE_OPENLDAP
  char ldap_buf[30];
#endif
```

[↑ Back to docs](version_c_docs.md)

### `ldap_get_option`

```

    if(ldap_get_option(NULL, LDAP_OPT_API_INFO, &api) == LDAP_OPT_SUCCESS) {
      unsigned int patch = (unsigned int)(api.ldapai_vendor_version % 10...
```

[↑ Back to docs](version_c_docs.md)

### `ldap_memfree`

```
      src[i++] = ldap_buf;
      ldap_memfree(api.ldapai_vendor_name);
      ber_memvfree((void **)api.ldapai_extensions);
```

[↑ Back to docs](version_c_docs.md)

### `ldapai_extensions`

```
      ldap_memfree(api.ldapai_vendor_name);
      ber_memvfree((void **)api.ldapai_extensions);
    }
```

[↑ Back to docs](version_c_docs.md)

### `ldapai_info_version`

```
    LDAPAPIInfo api;
    api.ldapai_info_version = LDAP_API_INFO_VERSION;

```

[↑ Back to docs](version_c_docs.md)

### `ldapai_vendor_name`

```
      msnprintf(ldap_buf, sizeof(ldap_buf), "%s/%u.%u.%u",
                api.ldapai_vendor_name, major, minor, patch);
      src[i++] = ldap_buf;
```

[↑ Back to docs](version_c_docs.md)

### `ldapai_vendor_version`

```
    if(ldap_get_option(NULL, LDAP_OPT_API_INFO, &api) == LDAP_OPT_SUCCESS) {
      unsigned int patch = (unsigned int)(api.ldapai_vendor_version % 100...
```

[↑ Back to docs](version_c_docs.md)

### `ldaps`

```
     (!defined(USE_OPENLDAP) && defined(HAVE_LDAP_SSL)))
  "ldaps",
#endif
```

[↑ Back to docs](version_c_docs.md)

### `left`

```
  version_info.libz_version = zlibVersion();
  /* libz left NULL if non-existing */
#endif
```

[↑ Back to docs](version_c_docs.md)

### `lib`

```
#ifdef USE_LIBPSL
#include <libpsl.h>
#endif
```

[↑ Back to docs](version_c_docs.md)

### `libgsasl`

```
#ifdef USE_GSASL
  msnprintf(gsasl_buf, sizeof(gsasl_buf), "libgsasl/%s",
            gsasl_check_version(NULL));
```

[↑ Back to docs](version_c_docs.md)

### `libidn`

```
  msnprintf(idn_version, sizeof(idn_version),
            "libidn2/%s", idn2_check_version(NULL));
  src[i++] = idn_version;
```

[↑ Back to docs](version_c_docs.md)

### `libidn2`

```
  msnprintf(idn_version, sizeof(idn_version),
            "libidn2/%s", idn2_check_version(NULL));
  src[i++] = idn_version;
```

[↑ Back to docs](version_c_docs.md)

### `libpsl`

```
#ifdef USE_LIBPSL
#include <libpsl.h>
#endif
```

[↑ Back to docs](version_c_docs.md)

### `library`

```
  NULL, /* nghttp2 version string */
  NULL, /* quic library string */
#ifdef CURL_CA_BUNDLE
```

[↑ Back to docs](version_c_docs.md)

### `librtmp`

```
#ifdef USE_LIBRTMP
#include <librtmp/rtmp.h>
#include "curl_rtmp.h"
```

[↑ Back to docs](version_c_docs.md)

### `libssh_version`

```
  Curl_ssh_version(ssh_buffer, sizeof(ssh_buffer));
  version_info.libssh_version = ssh_buffer;
#endif
```

[↑ Back to docs](version_c_docs.md)

### `libz`

```
#ifdef HAVE_LIBZ
  FEATURE("libz",        NULL,                CURL_VERSION_LIBZ),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `libz_version`

```
#ifdef HAVE_LIBZ
  version_info.libz_version = zlibVersion();
  /* libz left NULL if non-existing */
```

[↑ Back to docs](version_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](version_c_docs.md)

### `like`

```
 * It is implemented to work multi-threaded by making sure repeated invokes
 * generate the exact same string and never write any temporary data like
...
```

[↑ Back to docs](version_c_docs.md)

### `line`

```
   Keep the list sorted alphabetically. It is also written so that each
   protocol line has its own #if line to make things easier on the eye.
 */
```

[↑ Back to docs](version_c_docs.md)

### `list`

```

   Keep the list sorted alphabetically. It is also written so that each
   protocol line has its own #if line to make things easier on the eye.
```

[↑ Back to docs](version_c_docs.md)

### `long`

```
{
  unsigned long zstd_version = (unsigned long)ZSTD_versionNumber();
  unsigned int major = (unsigned int)(zstd_version / (100 * 100));
```

[↑ Back to docs](version_c_docs.md)


## M

### `MultiSSL`

```
#ifdef CURL_WITH_MULTI_SSL
  FEATURE("MultiSSL",    NULL,                CURL_VERSION_MULTI_SSL),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `macro`

```
 * Keep the features alphabetically sorted.
 * Use FEATURE() macro to define an entry: this allows documentation check.
 */
```

[↑ Back to docs](version_c_docs.md)

### `major`

```
  uint32_t brotli_version = BrotliDecoderVersion();
  unsigned int major = brotli_version >> 24;
  unsigned int minor = (brotli_version & 0x00FFFFFF) ...
```

[↑ Back to docs](version_c_docs.md)

### `make`

```
   Keep the list sorted alphabetically. It is also written so that each
   protocol line has its own #if line to make things easier on the eye.
 */
```

[↑ Back to docs](version_c_docs.md)

### `making`

```
 *
 * It is implemented to work multi-threaded by making sure repeated invokes
 * generate the exact same string and never write any temporary data li...
```

[↑ Back to docs](version_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](version_c_docs.md)

### `memcpy`

```
    }
    memcpy(outp, src[j], n);
    outp += n;
```

[↑ Back to docs](version_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](version_c_docs.md)

### `minor`

```
  unsigned int major = brotli_version >> 24;
  unsigned int minor = (brotli_version & 0x00FFFFFF) >> 12;
  unsigned int patch = brotli_version & 0x000...
```

[↑ Back to docs](version_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](version_c_docs.md)

### `mqtt`

```
#ifndef CURL_DISABLE_MQTT
  "mqtt",
#endif
```

[↑ Back to docs](version_c_docs.md)

### `msnprintf`

```
  unsigned int patch = brotli_version & 0x00000FFF;
  (void)msnprintf(buf, bufsz, "%u.%u.%u", major, minor, patch);
}
```

[↑ Back to docs](version_c_docs.md)

### `multi`

```
 *
 * It is implemented to work multi-threaded by making sure repeated invokes
 * generate the exact same string and never write any temporary data li...
```

[↑ Back to docs](version_c_docs.md)


## N

### `NTLM`

```
#endif
#if !defined(CURL_DISABLE_SMB) && defined(USE_CURL_NTLM_CORE)
  "smb",
```

[↑ Back to docs](version_c_docs.md)

### `NULL`

```
  msnprintf(cares_version, sizeof(cares_version),
            "c-ares/%s", ares_version(NULL));
  src[i++] = cares_version;
```

[↑ Back to docs](version_c_docs.md)

### `name`

```
      msnprintf(ldap_buf, sizeof(ldap_buf), "%s/%u.%u.%u",
                api.ldapai_vendor_name, major, minor, patch);
      src[i++] = ldap_buf;
```

[↑ Back to docs](version_c_docs.md)

### `names`

```

static const char *feature_names[sizeof(features_table) /
                                 sizeof(features_table[0])] = {NULL};
```

[↑ Back to docs](version_c_docs.md)

### `need`

```
    size_t n = strlen(src[j]);
    /* we need room for a space, the string and the final zero */
    if(outlen <= (n + 2))
```

[↑ Back to docs](version_c_docs.md)

### `never`

```
 * It is implemented to work multi-threaded by making sure repeated invokes
 * generate the exact same string and never write any temporary data like
...
```

[↑ Back to docs](version_c_docs.md)

### `nghttp2`

```
#ifdef USE_NGHTTP2
#include <nghttp2/nghttp2.h>
#endif
```

[↑ Back to docs](version_c_docs.md)

### `nghttp2_info`

```
  {
    nghttp2_info *h2 = nghttp2_version(0);
    version_info.nghttp2_ver_num = (unsigned int)h2->version_num;
```

[↑ Back to docs](version_c_docs.md)

### `nghttp2_ver_num`

```
    nghttp2_info *h2 = nghttp2_version(0);
    version_info.nghttp2_ver_num = (unsigned int)h2->version_num;
    version_info.nghttp2_version = h2->ve...
```

[↑ Back to docs](version_c_docs.md)

### `nghttp2_version`

```
  {
    nghttp2_info *h2 = nghttp2_version(0);
    version_info.nghttp2_ver_num = (unsigned int)h2->version_num;
```

[↑ Back to docs](version_c_docs.md)

### `non`

```
  version_info.libz_version = zlibVersion();
  /* libz left NULL if non-existing */
#endif
```

[↑ Back to docs](version_c_docs.md)

### `not`

```
    if(j) {
      /* prepend a space if not the first */
      *outp++ = ' ';
```

[↑ Back to docs](version_c_docs.md)

### `num`

```

#define VERSION_PARTS 16 /* number of substrings we can concatenate */

```

[↑ Back to docs](version_c_docs.md)

### `number`

```

#define VERSION_PARTS 16 /* number of substrings we can concatenate */

```

[↑ Back to docs](version_c_docs.md)

### `numerical`

```
  NULL, /* c-ares version */
  0,    /* c-ares version numerical */
  NULL, /* libidn version */
```

[↑ Back to docs](version_c_docs.md)


## O

### `Override`

```
#ifdef DEBUGBUILD
  /* Override version string when environment variable CURL_VERSION is set */
  const char *debugversion = getenv("CURL_VERSION");
```

[↑ Back to docs](version_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](version_c_docs.md)

### `otherwise`

```
  /* This returns a version string if we use the given version or later,
     otherwise it returns NULL */
  version_info.libidn = idn2_check_version(...
```

[↑ Back to docs](version_c_docs.md)

### `out`

```
{
  static char out[300];
  char *outp;
```

[↑ Back to docs](version_c_docs.md)

### `outlen`

```
  char *outp;
  size_t outlen;
  const char *src[VERSION_PARTS];
```

[↑ Back to docs](version_c_docs.md)

### `outp`

```
  static char out[300];
  char *outp;
  size_t outlen;
```

[↑ Back to docs](version_c_docs.md)

### `own`

```
   Keep the list sorted alphabetically. It is also written so that each
   protocol line has its own #if line to make things easier on the eye.
 */
```

[↑ Back to docs](version_c_docs.md)


## P

### `PSL`

```

#ifdef USE_LIBPSL
#include <libpsl.h>
```

[↑ Back to docs](version_c_docs.md)

### `PSL_VERSION_MAJOR`

```
  {
#if defined(PSL_VERSION_MAJOR) && (PSL_VERSION_MAJOR > 0 ||     \
                                   PSL_VERSION_MINOR >= 11)
```

[↑ Back to docs](version_c_docs.md)

### `PSL_VERSION_MINOR`

```
#if defined(PSL_VERSION_MAJOR) && (PSL_VERSION_MAJOR > 0 ||     \
                                   PSL_VERSION_MINOR >= 11)
    int num = psl_check_...
```

[↑ Back to docs](version_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](version_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](version_c_docs.md)

### `patch`

```
  unsigned int minor = (brotli_version & 0x00FFFFFF) >> 12;
  unsigned int patch = brotli_version & 0x00000FFF;
  (void)msnprintf(buf, bufsz, "%u.%u.%...
```

[↑ Back to docs](version_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](version_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](version_c_docs.md)

### `pointer`

```
/*
 * curl_version() returns a pointer to a static buffer.
 *
```

[↑ Back to docs](version_c_docs.md)

### `pop`

```
#if defined(__GNUC__)
#pragma GCC diagnostic pop
#endif
```

[↑ Back to docs](version_c_docs.md)

### `pop3`

```
#ifndef CURL_DISABLE_POP3
  "pop3",
#endif
```

[↑ Back to docs](version_c_docs.md)

### `pop3s`

```
#if defined(USE_SSL) && !defined(CURL_DISABLE_POP3)
  "pop3s",
#endif
```

[↑ Back to docs](version_c_docs.md)

### `pragma`

```
/* Ignore -Wvla warnings in brotli headers */
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wvla"
```

[↑ Back to docs](version_c_docs.md)

### `prepend`

```
    if(j) {
      /* prepend a space if not the first */
      *outp++ = ' ';
```

[↑ Back to docs](version_c_docs.md)

### `presence`

```
/*
 * Feature presence runtime check functions.
 *
```

[↑ Back to docs](version_c_docs.md)

### `present`

```
#if defined(USE_LIBIDN2)
static int idn_present(curl_version_info_data *info)
{
```

[↑ Back to docs](version_c_docs.md)

### `protocol`

```
   Keep the list sorted alphabetically. It is also written so that each
   protocol line has its own #if line to make things easier on the eye.
 */
```

[↑ Back to docs](version_c_docs.md)

### `proxy`

```
  !defined(CURL_DISABLE_HTTP)
static int https_proxy_present(curl_version_info_data *info)
{
```

[↑ Back to docs](version_c_docs.md)

### `psl_check_version_number`

```
                                   PSL_VERSION_MINOR >= 11)
    int num = psl_check_version_number(0);
    msnprintf(psl_version, sizeof(psl_version),...
```

[↑ Back to docs](version_c_docs.md)

### `psl_get_version`

```
    msnprintf(psl_version, sizeof(psl_version), "libpsl/%s",
              psl_get_version());
#endif
```

[↑ Back to docs](version_c_docs.md)

### `psl_version`

```
#ifdef USE_LIBPSL
  char psl_version[40];
#endif
```

[↑ Back to docs](version_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](version_c_docs.md)

### `push`

```
/* Ignore -Wvla warnings in brotli headers */
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wvla"
```

[↑ Back to docs](version_c_docs.md)


## Q

### `quic`

```
#include "vssh/ssh.h"
#include "vquic/vquic.h"
#include "curl_printf.h"
```

[↑ Back to docs](version_c_docs.md)

### `quic_version`

```
    Curl_quic_ver(quicbuffer, sizeof(quicbuffer));
    version_info.quic_version = quicbuffer;
  }
```

[↑ Back to docs](version_c_docs.md)

### `quicbuffer`

```
  {
    static char quicbuffer[80];
    Curl_quic_ver(quicbuffer, sizeof(quicbuffer));
```

[↑ Back to docs](version_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](version_c_docs.md)

### `repeated`

```
 *
 * It is implemented to work multi-threaded by making sure repeated invokes
 * generate the exact same string and never write any temporary data li...
```

[↑ Back to docs](version_c_docs.md)

### `return`

```
/*
 * curl_version() returns a pointer to a static buffer.
 *
```

[↑ Back to docs](version_c_docs.md)

### `returned`

```
 *
 * Warning: the value returned by these should not change between
 * curl_global_init() and curl_global_cleanup() calls.
```

[↑ Back to docs](version_c_docs.md)

### `returns`

```
/*
 * curl_version() returns a pointer to a static buffer.
 *
```

[↑ Back to docs](version_c_docs.md)

### `room`

```
    size_t n = strlen(src[j]);
    /* we need room for a space, the string and the final zero */
    if(outlen <= (n + 2))
```

[↑ Back to docs](version_c_docs.md)

### `rtmp`

```
#ifdef USE_LIBRTMP
#include <librtmp/rtmp.h>
#include "curl_rtmp.h"
```

[↑ Back to docs](version_c_docs.md)

### `rtmp_version`

```
#ifdef USE_LIBRTMP
  char rtmp_version[40];
#endif
```

[↑ Back to docs](version_c_docs.md)

### `rtmpe`

```
  "rtmp",
  "rtmpe",
  "rtmps",
```

[↑ Back to docs](version_c_docs.md)

### `rtmps`

```
  "rtmpe",
  "rtmps",
  "rtmpt",
```

[↑ Back to docs](version_c_docs.md)

### `rtmpt`

```
  "rtmps",
  "rtmpt",
  "rtmpte",
```

[↑ Back to docs](version_c_docs.md)

### `rtmpte`

```
  "rtmpt",
  "rtmpte",
  "rtmpts",
```

[↑ Back to docs](version_c_docs.md)

### `rtmpts`

```
  "rtmpte",
  "rtmpts",
#endif
```

[↑ Back to docs](version_c_docs.md)

### `rtsp`

```
#ifndef CURL_DISABLE_RTSP
  "rtsp",
#endif
```

[↑ Back to docs](version_c_docs.md)

### `runtime`

```
/*
 * Feature presence runtime check functions.
 *
```

[↑ Back to docs](version_c_docs.md)


## S

### `SIZEOF_CURL_OFF_T`

```
#endif
#if (SIZEOF_CURL_OFF_T > 4) && \
    ( (SIZEOF_OFF_T > 4) || defined(USE_WIN32_LARGE_FILES) )
```

[↑ Back to docs](version_c_docs.md)

### `SIZEOF_OFF_T`

```
#if (SIZEOF_CURL_OFF_T > 4) && \
    ( (SIZEOF_OFF_T > 4) || defined(USE_WIN32_LARGE_FILES) )
  FEATURE("Largefile",   NULL,                CURL_VERSI...
```

[↑ Back to docs](version_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](version_c_docs.md)

### `SPNEGO`

```
#endif
#ifdef USE_SPNEGO
  FEATURE("SPNEGO",      NULL,                CURL_VERSION_SPNEGO),
```

[↑ Back to docs](version_c_docs.md)

### `SRP`

```
#endif
#ifdef USE_TLS_SRP
  FEATURE("TLS-SRP",     NULL,                CURL_VERSION_TLSAUTH_SRP),
```

[↑ Back to docs](version_c_docs.md)

### `SSL`

```
  const char *src[VERSION_PARTS];
#ifdef USE_SSL
  char ssl_version[200];
```

[↑ Back to docs](version_c_docs.md)

### `SSLSUPP_ECH`

```
  (void) info;
  return Curl_ssl_supports(NULL, SSLSUPP_ECH);
}
```

[↑ Back to docs](version_c_docs.md)

### `SSLSUPP_HTTPS_PROXY`

```
  (void) info;
  return Curl_ssl_supports(NULL, SSLSUPP_HTTPS_PROXY);
}
```

[↑ Back to docs](version_c_docs.md)

### `SSPI`

```
#endif
#ifdef USE_WINDOWS_SSPI
  FEATURE("SSPI",        NULL,                CURL_VERSION_SSPI),
```

[↑ Back to docs](version_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](version_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](version_c_docs.md)

### `same`

```
 * It is implemented to work multi-threaded by making sure repeated invokes
 * generate the exact same string and never write any temporary data like
...
```

[↑ Back to docs](version_c_docs.md)

### `scp`

```
#if defined(USE_SSH) && !defined(USE_WOLFSSH)
  "scp",
#endif
```

[↑ Back to docs](version_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](version_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](version_c_docs.md)

### `sftp`

```
#ifdef USE_SSH
  "sftp",
#endif
```

[↑ Back to docs](version_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](version_c_docs.md)

### `size_t`

```
#ifdef HAVE_BROTLI
static void brotli_version(char *buf, size_t bufsz)
{
```

[↑ Back to docs](version_c_docs.md)

### `sizeof`

```
  if(debugversion) {
    msnprintf(out, sizeof(out), "%s", debugversion);
    return out;
```

[↑ Back to docs](version_c_docs.md)

### `smb`

```
#if !defined(CURL_DISABLE_SMB) && defined(USE_CURL_NTLM_CORE)
  "smb",
#  ifdef USE_SSL
```

[↑ Back to docs](version_c_docs.md)

### `smbs`

```
#  ifdef USE_SSL
  "smbs",
#  endif
```

[↑ Back to docs](version_c_docs.md)

### `smtp`

```
#ifndef CURL_DISABLE_SMTP
  "smtp",
#endif
```

[↑ Back to docs](version_c_docs.md)

### `smtps`

```
#if defined(USE_SSL) && !defined(CURL_DISABLE_SMTP)
  "smtps",
#endif
```

[↑ Back to docs](version_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](version_c_docs.md)

### `sorted`

```

   Keep the list sorted alphabetically. It is also written so that each
   protocol line has its own #if line to make things easier on the eye.
```

[↑ Back to docs](version_c_docs.md)

### `space`

```
    size_t n = strlen(src[j]);
    /* we need room for a space, the string and the final zero */
    if(outlen <= (n + 2))
```

[↑ Back to docs](version_c_docs.md)

### `src`

```
  size_t outlen;
  const char *src[VERSION_PARTS];
#ifdef USE_SSL
```

[↑ Back to docs](version_c_docs.md)

### `ssh`

```
#include "http2.h"
#include "vssh/ssh.h"
#include "vquic/vquic.h"
```

[↑ Back to docs](version_c_docs.md)

### `ssh_buffer`

```
#if defined(USE_SSH)
  static char ssh_buffer[80];
#endif
```

[↑ Back to docs](version_c_docs.md)

### `ssh_version`

```
#ifdef USE_SSH
  char ssh_version[40];
#endif
```

[↑ Back to docs](version_c_docs.md)

### `ssl_buffer`

```
#ifdef CURL_WITH_MULTI_SSL
  static char ssl_buffer[200];
#else
```

[↑ Back to docs](version_c_docs.md)

### `ssl_version`

```
#ifdef USE_SSL
  char ssl_version[200];
#endif
```

[↑ Back to docs](version_c_docs.md)

### `ssl_version_num`

```
  NULL, /* ssl_version */
  0,    /* ssl_version_num, this is kept at zero */
  NULL, /* zlib_version */
```

[↑ Back to docs](version_c_docs.md)

### `stamp`

```

curl_version_info_data *curl_version_info(CURLversion stamp)
{
```

[↑ Back to docs](version_c_docs.md)

### `static`

```
#ifdef HAVE_BROTLI
static void brotli_version(char *buf, size_t bufsz)
{
```

[↑ Back to docs](version_c_docs.md)

### `string`

```
 * It is implemented to work multi-threaded by making sure repeated invokes
 * generate the exact same string and never write any temporary data like
...
```

[↑ Back to docs](version_c_docs.md)

### `strlen`

```
  for(j = 0; j < i; j++) {
    size_t n = strlen(src[j]);
    /* we need room for a space, the string and the final zero */
```

[↑ Back to docs](version_c_docs.md)

### `struct`

```

struct feat {
  const char *name;
```

[↑ Back to docs](version_c_docs.md)

### `substrings`

```

#define VERSION_PARTS 16 /* number of substrings we can concatenate */

```

[↑ Back to docs](version_c_docs.md)

### `supported_protocols`

```

static const char * const supported_protocols[] = {
#ifndef CURL_DISABLE_DICT
```

[↑ Back to docs](version_c_docs.md)

### `sure`

```
 *
 * It is implemented to work multi-threaded by making sure repeated invokes
 * generate the exact same string and never write any temporary data li...
```

[↑ Back to docs](version_c_docs.md)

### `svc`

```
#ifndef CURL_DISABLE_ALTSVC
  FEATURE("alt-svc",     NULL,                CURL_VERSION_ALTSVC),
#endif
```

[↑ Back to docs](version_c_docs.md)


## T

### `TLS`

```
#endif
#ifdef USE_TLS_SRP
  FEATURE("TLS-SRP",     NULL,                CURL_VERSION_TLSAUTH_SRP),
```

[↑ Back to docs](version_c_docs.md)

### `Terminate`

```

  feature_names[n] = NULL;  /* Terminate array. */
  version_info.features = features;
```

[↑ Back to docs](version_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](version_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](version_c_docs.md)

### `TrackMemory`

```
#ifdef CURLDEBUG
  FEATURE("TrackMemory", NULL,                CURL_VERSION_CURLDEBUG),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `table`

```
/*
 * Features table.
 *
```

[↑ Back to docs](version_c_docs.md)

### `telnet`

```
#ifndef CURL_DISABLE_TELNET
  "telnet",
#endif
```

[↑ Back to docs](version_c_docs.md)

### `temporary`

```
 * It is implemented to work multi-threaded by making sure repeated invokes
 * generate the exact same string and never write any temporary data like
...
```

[↑ Back to docs](version_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](version_c_docs.md)

### `tftp`

```
#ifndef CURL_DISABLE_TFTP
  "tftp",
#endif
```

[↑ Back to docs](version_c_docs.md)

### `that`

```

   Keep the list sorted alphabetically. It is also written so that each
   protocol line has its own #if line to make things easier on the eye.
```

[↑ Back to docs](version_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](version_c_docs.md)

### `these`

```
 *
 * Warning: the value returned by these should not change between
 * curl_global_init() and curl_global_cleanup() calls.
```

[↑ Back to docs](version_c_docs.md)

### `things`

```
   Keep the list sorted alphabetically. It is also written so that each
   protocol line has its own #if line to make things easier on the eye.
 */
```

[↑ Back to docs](version_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](version_c_docs.md)

### `threaded`

```
 *
 * It is implemented to work multi-threaded by making sure repeated invokes
 * generate the exact same string and never write any temporary data li...
```

[↑ Back to docs](version_c_docs.md)

### `threadsafe`

```
#ifdef GLOBAL_INIT_IS_THREADSAFE
  FEATURE("threadsafe",  NULL,                CURL_VERSION_THREADSAFE),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `time`

```
/*
 * Feature presence runtime check functions.
 *
```

[↑ Back to docs](version_c_docs.md)


## U

### `UNICODE`

```
#endif
#if defined(_WIN32) && defined(UNICODE) && defined(_UNICODE)
  FEATURE("Unicode",     NULL,                CURL_VERSION_UNICODE),
```

[↑ Back to docs](version_c_docs.md)

### `USE_APPLE_IDN`

```
  src[i++] = (char *)"WinIDN";
#elif defined(USE_APPLE_IDN)
  src[i++] = (char *)"AppleIDN";
```

[↑ Back to docs](version_c_docs.md)

### `USE_ARES`

```

#ifdef USE_ARES
#  if defined(CURL_STATICLIB) && !defined(CARES_STATICLIB) &&   \
```

[↑ Back to docs](version_c_docs.md)

### `USE_CURL_NTLM_CORE`

```
#endif
#if !defined(CURL_DISABLE_SMB) && defined(USE_CURL_NTLM_CORE)
  "smb",
```

[↑ Back to docs](version_c_docs.md)

### `USE_ECH`

```

#if defined(USE_SSL) && defined(USE_ECH)
static int ech_present(curl_version_info_data *info)
```

[↑ Back to docs](version_c_docs.md)

### `USE_GSASL`

```

#ifdef USE_GSASL
#include <gsasl.h>
```

[↑ Back to docs](version_c_docs.md)

### `USE_HTTP3`

```
#endif
#ifdef USE_HTTP3
  char h3_version[40];
```

[↑ Back to docs](version_c_docs.md)

### `USE_HYPER`

```
#endif
#ifdef USE_HYPER
  char hyper_buf[30];
```

[↑ Back to docs](version_c_docs.md)

### `USE_IPV6`

```
#endif
#ifdef USE_IPV6
  FEATURE("IPv6",        NULL,                CURL_VERSION_IPV6),
```

[↑ Back to docs](version_c_docs.md)

### `USE_KERBEROS5`

```
#endif
#ifdef USE_KERBEROS5
  FEATURE("Kerberos",    NULL,                CURL_VERSION_KERBEROS5),
```

[↑ Back to docs](version_c_docs.md)

### `USE_LIBIDN2`

```

#ifdef USE_LIBIDN2
#include <idn2.h>
```

[↑ Back to docs](version_c_docs.md)

### `USE_LIBPSL`

```

#ifdef USE_LIBPSL
#include <libpsl.h>
```

[↑ Back to docs](version_c_docs.md)

### `USE_LIBRTMP`

```

#ifdef USE_LIBRTMP
#include <librtmp/rtmp.h>
```

[↑ Back to docs](version_c_docs.md)

### `USE_NGHTTP2`

```

#ifdef USE_NGHTTP2
#include <nghttp2/nghttp2.h>
```

[↑ Back to docs](version_c_docs.md)

### `USE_NTLM`

```
#endif
#ifdef USE_NTLM
  FEATURE("NTLM",        NULL,                CURL_VERSION_NTLM),
```

[↑ Back to docs](version_c_docs.md)

### `USE_OPENLDAP`

```

#ifdef USE_OPENLDAP
#include <ldap.h>
```

[↑ Back to docs](version_c_docs.md)

### `USE_SPNEGO`

```
#endif
#ifdef USE_SPNEGO
  FEATURE("SPNEGO",      NULL,                CURL_VERSION_SPNEGO),
```

[↑ Back to docs](version_c_docs.md)

### `USE_SSH`

```
#endif
#ifdef USE_SSH
  char ssh_version[40];
```

[↑ Back to docs](version_c_docs.md)

### `USE_SSL`

```
  const char *src[VERSION_PARTS];
#ifdef USE_SSL
  char ssl_version[200];
```

[↑ Back to docs](version_c_docs.md)

### `USE_TLS_SRP`

```
#endif
#ifdef USE_TLS_SRP
  FEATURE("TLS-SRP",     NULL,                CURL_VERSION_TLSAUTH_SRP),
```

[↑ Back to docs](version_c_docs.md)

### `USE_UNIX_SOCKETS`

```
#endif
#ifdef USE_UNIX_SOCKETS
  FEATURE("UnixSockets", NULL,                CURL_VERSION_UNIX_SOCKETS),
```

[↑ Back to docs](version_c_docs.md)

### `USE_WEBSOCKETS`

```
#endif
#ifdef USE_WEBSOCKETS
  "ws",
```

[↑ Back to docs](version_c_docs.md)

### `USE_WIN32_IDN`

```
  src[i++] = idn_version;
#elif defined(USE_WIN32_IDN)
  src[i++] = (char *)"WinIDN";
```

[↑ Back to docs](version_c_docs.md)

### `USE_WIN32_LARGE_FILES`

```
#if (SIZEOF_CURL_OFF_T > 4) && \
    ( (SIZEOF_OFF_T > 4) || defined(USE_WIN32_LARGE_FILES) )
  FEATURE("Largefile",   NULL,                CURL_VERSI...
```

[↑ Back to docs](version_c_docs.md)

### `USE_WINDOWS_SSPI`

```
#endif
#ifdef USE_WINDOWS_SSPI
  FEATURE("SSPI",        NULL,                CURL_VERSION_SSPI),
```

[↑ Back to docs](version_c_docs.md)

### `USE_WOLFSSH`

```
#endif
#if defined(USE_SSH) && !defined(USE_WOLFSSH)
  "scp",
```

[↑ Back to docs](version_c_docs.md)

### `Unicode`

```
#if defined(_WIN32) && defined(UNICODE) && defined(_UNICODE)
  FEATURE("Unicode",     NULL,                CURL_VERSION_UNICODE),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `UnixSockets`

```
#ifdef USE_UNIX_SOCKETS
  FEATURE("UnixSockets", NULL,                CURL_VERSION_UNIX_SOCKETS),
#endif
```

[↑ Back to docs](version_c_docs.md)

### `Use`

```
 * Keep the features alphabetically sorted.
 * Use FEATURE() macro to define an entry: this allows documentation check.
 */
```

[↑ Back to docs](version_c_docs.md)

### `uint32_t`

```
{
  uint32_t brotli_version = BrotliDecoderVersion();
  unsigned int major = brotli_version >> 24;
```

[↑ Back to docs](version_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](version_c_docs.md)

### `unsigned`

```
  uint32_t brotli_version = BrotliDecoderVersion();
  unsigned int major = brotli_version >> 24;
  unsigned int minor = (brotli_version & 0x00FFFFFF) ...
```

[↑ Back to docs](version_c_docs.md)

### `urldata`

```
#include <curl/curl.h>
#include "urldata.h"
#include "vtls/vtls.h"
```

[↑ Back to docs](version_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](version_c_docs.md)


## V

### `VERSION_PARTS`

```

#define VERSION_PARTS 16 /* number of substrings we can concatenate */

```

[↑ Back to docs](version_c_docs.md)

### `value`

```
 *
 * Warning: the value returned by these should not change between
 * curl_global_init() and curl_global_cleanup() calls.
```

[↑ Back to docs](version_c_docs.md)

### `variable`

```
#ifdef DEBUGBUILD
  /* Override version string when environment variable CURL_VERSION is set */
  const char *debugversion = getenv("CURL_VERSION");
```

[↑ Back to docs](version_c_docs.md)

### `version`

```
#ifdef HAVE_BROTLI
static void brotli_version(char *buf, size_t bufsz)
{
```

[↑ Back to docs](version_c_docs.md)

### `version_info`

```

/* data for curl_version_info

```

[↑ Back to docs](version_c_docs.md)

### `version_num`

```
                                   PSL_VERSION_MINOR >= 11)
    int num = psl_check_version_number(0);
    msnprintf(psl_version, sizeof(psl_version),...
```

[↑ Back to docs](version_c_docs.md)

### `version_str`

```
    version_info.nghttp2_ver_num = (unsigned int)h2->version_num;
    version_info.nghttp2_version = h2->version_str;
  }
```

[↑ Back to docs](version_c_docs.md)

### `void`

```
#ifdef HAVE_BROTLI
static void brotli_version(char *buf, size_t bufsz)
{
```

[↑ Back to docs](version_c_docs.md)

### `vquic`

```
#include "vssh/ssh.h"
#include "vquic/vquic.h"
#include "curl_printf.h"
```

[↑ Back to docs](version_c_docs.md)

### `vssh`

```
#include "http2.h"
#include "vssh/ssh.h"
#include "vquic/vquic.h"
```

[↑ Back to docs](version_c_docs.md)

### `vtls`

```
#include "urldata.h"
#include "vtls/vtls.h"
#include "http2.h"
```

[↑ Back to docs](version_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](version_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](version_c_docs.md)

### `Warning`

```
 *
 * Warning: the value returned by these should not change between
 * curl_global_init() and curl_global_cleanup() calls.
```

[↑ Back to docs](version_c_docs.md)

### `WinIDN`

```
#elif defined(USE_WIN32_IDN)
  src[i++] = (char *)"WinIDN";
#elif defined(USE_APPLE_IDN)
```

[↑ Back to docs](version_c_docs.md)

### `Wvla`

```
#if defined(__GNUC__)
/* Ignore -Wvla warnings in brotli headers */
#pragma GCC diagnostic push
```

[↑ Back to docs](version_c_docs.md)

### `warnings`

```
#if defined(__GNUC__)
/* Ignore -Wvla warnings in brotli headers */
#pragma GCC diagnostic push
```

[↑ Back to docs](version_c_docs.md)

### `when`

```
#ifdef DEBUGBUILD
  /* Override version string when environment variable CURL_VERSION is set */
  const char *debugversion = getenv("CURL_VERSION");
```

[↑ Back to docs](version_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](version_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](version_c_docs.md)

### `work`

```
 *
 * It is implemented to work multi-threaded by making sure repeated invokes
 * generate the exact same string and never write any temporary data li...
```

[↑ Back to docs](version_c_docs.md)

### `write`

```
 * It is implemented to work multi-threaded by making sure repeated invokes
 * generate the exact same string and never write any temporary data like
...
```

[↑ Back to docs](version_c_docs.md)

### `written`

```

   Keep the list sorted alphabetically. It is also written so that each
   protocol line has its own #if line to make things easier on the eye.
```

[↑ Back to docs](version_c_docs.md)

### `wss`

```
#if defined(USE_SSL) && defined(USE_WEBSOCKETS)
  "wss",
#endif
```

[↑ Back to docs](version_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](version_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](version_c_docs.md)


## Z

### `ZSTD_versionNumber`

```
{
  unsigned long zstd_version = (unsigned long)ZSTD_versionNumber();
  unsigned int major = (unsigned int)(zstd_version / (100 * 100));
```

[↑ Back to docs](version_c_docs.md)

### `z_version`

```
#ifdef HAVE_LIBZ
  char z_version[40];
#endif
```

[↑ Back to docs](version_c_docs.md)

### `zero`

```
 * generate the exact same string and never write any temporary data like
 * zeros in the data.
 */
```

[↑ Back to docs](version_c_docs.md)

### `zeros`

```
 * generate the exact same string and never write any temporary data like
 * zeros in the data.
 */
```

[↑ Back to docs](version_c_docs.md)

### `zlib`

```
#ifdef HAVE_LIBZ
#include <zlib.h>
#endif
```

[↑ Back to docs](version_c_docs.md)

### `zlib_version`

```
  0,    /* ssl_version_num, this is kept at zero */
  NULL, /* zlib_version */
  supported_protocols,
```

[↑ Back to docs](version_c_docs.md)

### `zst_version`

```
#ifdef HAVE_ZSTD
  char zst_version[40] = "zstd/";
#endif
```

[↑ Back to docs](version_c_docs.md)

### `zstd`

```
#ifdef HAVE_ZSTD
#include <zstd.h>
#endif
```

[↑ Back to docs](version_c_docs.md)

### `zstd_buffer`

```
#ifdef HAVE_ZSTD
  static char zstd_buffer[80];
#endif
```

[↑ Back to docs](version_c_docs.md)

### `zstd_ver_num`

```
#endif
  0,    /* zstd_ver_num */
  NULL, /* zstd version */
```

[↑ Back to docs](version_c_docs.md)

### `zstd_version`

```
#ifdef HAVE_ZSTD
static void zstd_version(char *buf, size_t bufsz)
{
```

[↑ Back to docs](version_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
