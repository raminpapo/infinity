# Keywords Index: curl_trc.c

**Source:** `third_party/curl/lib/curl_trc.c`
**Total Keywords:** 245

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_trc_c_docs.md)

### `all`

```
    if(data->set.fdebug) {
      bool inCallback = Curl_is_in_callback(data);
      Curl_set_in_callback(data, true);
```

[↑ Back to docs](curl_trc_c_docs.md)

### `along`

```

/* Curl_infof() is for info message along the way */
#define MAXINFO 2048
```

[↑ Back to docs](curl_trc_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_trc_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_trc_c_docs.md)

### `any`

```
/* Curl_failf() is for messages stating why we failed.
 * The message SHALL NOT include any LF or CR.
 */
```

[↑ Back to docs](curl_trc_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_trc_c_docs.md)

### `auto`

```
#ifdef DEBUGBUILD
  /* WIP: we use the auto-init from an env var only in DEBUG builds for
   * convenience. */
```

[↑ Back to docs](curl_trc_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_trc_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_trc_c_docs.md)

### `bool`

```
    if(data->set.fdebug) {
      bool inCallback = Curl_is_in_callback(data);
      Curl_set_in_callback(data, true);
```

[↑ Back to docs](curl_trc_c_docs.md)

### `break`

```
        fwrite(ptr, size, 1, data->set.err);
        break;
      default: /* nada */
```

[↑ Back to docs](curl_trc_c_docs.md)

### `buffer`

```
  DEBUGASSERT(!strchr(fmt, '\n'));
  if(data->set.verbose || data->set.errorbuffer) {
    va_list ap;
```

[↑ Back to docs](curl_trc_c_docs.md)

### `builds`

```
#ifdef DEBUGBUILD
  /* WIP: we use the auto-init from an env var only in DEBUG builds for
   * convenience. */
```

[↑ Back to docs](curl_trc_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_trc_c_docs.md)

### `CURLE_OK`

```
  free(tmp);
  return CURLE_OK;
}
```

[↑ Back to docs](curl_trc_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!tmp)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](curl_trc_c_docs.md)

### `CURLINFO_END`

```
  if(data->set.verbose) {
    static const char s_infotype[CURLINFO_END][3] = {
      "* ", "< ", "> ", "{ ", "} ", "{ ", "} " };
```

[↑ Back to docs](curl_trc_c_docs.md)

### `CURLINFO_HEADER_IN`

```
      case CURLINFO_HEADER_OUT:
      case CURLINFO_HEADER_IN:
        fwrite(s_infotype[type], 2, 1, data->set.err);
```

[↑ Back to docs](curl_trc_c_docs.md)

### `CURLINFO_HEADER_OUT`

```
      case CURLINFO_TEXT:
      case CURLINFO_HEADER_OUT:
      case CURLINFO_HEADER_IN:
```

[↑ Back to docs](curl_trc_c_docs.md)

### `CURLINFO_TEXT`

```
      switch(type) {
      case CURLINFO_TEXT:
      case CURLINFO_HEADER_OUT:
```

[↑ Back to docs](curl_trc_c_docs.md)

### `CURL_DEBUG`

```
   * convenience. */
  const char *config = getenv("CURL_DEBUG");
  if(config) {
```

[↑ Back to docs](curl_trc_c_docs.md)

### `CURL_DISABLE_DOH`

```
#endif
#ifndef CURL_DISABLE_DOH
  &Curl_doh_trc,
```

[↑ Back to docs](curl_trc_c_docs.md)

### `CURL_DISABLE_FTP`

```

#ifndef CURL_DISABLE_FTP
struct curl_trc_feat Curl_trc_feat_ftp = {
```

[↑ Back to docs](curl_trc_c_docs.md)

### `CURL_DISABLE_HTTP`

```
#if !defined(CURL_DISABLE_PROXY)
#if !defined(CURL_DISABLE_HTTP)
  &Curl_cft_h1_proxy,
```

[↑ Back to docs](curl_trc_c_docs.md)

### `CURL_DISABLE_PROXY`

```
  &Curl_cft_ssl,
#ifndef CURL_DISABLE_PROXY
  &Curl_cft_ssl_proxy,
```

[↑ Back to docs](curl_trc_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```

#if !defined(CURL_DISABLE_VERBOSE_STRINGS)

```

[↑ Back to docs](curl_trc_c_docs.md)

### `CURL_ERROR_SIZE`

```
    int len;
    char error[CURL_ERROR_SIZE + 2];
    va_start(ap, fmt);
```

[↑ Back to docs](curl_trc_c_docs.md)

### `CURL_LOG_LVL_INFO`

```
      case '+':
        lvl = CURL_LOG_LVL_INFO;
        ++token;
```

[↑ Back to docs](curl_trc_c_docs.md)

### `CURL_LOG_LVL_NONE`

```
  "READ",
  CURL_LOG_LVL_NONE,
};
```

[↑ Back to docs](curl_trc_c_docs.md)

### `CURL_PRINTF`

```
static void trc_infof(struct Curl_easy *data, struct curl_trc_feat *feat,
                      const char * const fmt, va_list ap)  CURL_PRINTF(3, 0)...
```

[↑ Back to docs](curl_trc_c_docs.md)

### `CURLcode`

```

CURLcode Curl_trc_opt(const char *config)
{
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_cfilter`

```

void Curl_trc_cf_infof(struct Curl_easy *data, struct Curl_cfilter *cf,
                       const char *fmt, ...)
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_cft_h1_proxy`

```
#if !defined(CURL_DISABLE_HTTP)
  &Curl_cft_h1_proxy,
#ifdef USE_NGHTTP2
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_cft_h2_proxy`

```
#ifdef USE_NGHTTP2
  &Curl_cft_h2_proxy,
#endif
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_cft_happy_eyeballs`

```
  &Curl_cft_tcp_accept,
  &Curl_cft_happy_eyeballs,
  &Curl_cft_setup,
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_cft_haproxy`

```
#endif /* !CURL_DISABLE_HTTP */
  &Curl_cft_haproxy,
  &Curl_cft_socks_proxy,
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_cft_http3`

```
#ifdef USE_HTTP3
  &Curl_cft_http3,
#endif
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_cft_http_connect`

```
#if !defined(CURL_DISABLE_HTTP) && !defined(USE_HYPER)
  &Curl_cft_http_connect,
#endif
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_cft_http_proxy`

```
#endif
  &Curl_cft_http_proxy,
#endif /* !CURL_DISABLE_HTTP */
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_cft_nghttp2`

```
#ifdef USE_NGHTTP2
  &Curl_cft_nghttp2,
#endif
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_cft_setup`

```
  &Curl_cft_happy_eyeballs,
  &Curl_cft_setup,
#ifdef USE_NGHTTP2
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_cft_socks_proxy`

```
  &Curl_cft_haproxy,
  &Curl_cft_socks_proxy,
#endif /* !CURL_DISABLE_PROXY */
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_cft_ssl`

```
#ifdef USE_SSL
  &Curl_cft_ssl,
#ifndef CURL_DISABLE_PROXY
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_cft_ssl_proxy`

```
#ifndef CURL_DISABLE_PROXY
  &Curl_cft_ssl_proxy,
#endif
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_cft_tcp`

```
static struct Curl_cftype *cf_types[] = {
  &Curl_cft_tcp,
  &Curl_cft_udp,
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_cft_tcp_accept`

```
  &Curl_cft_unix,
  &Curl_cft_tcp_accept,
  &Curl_cft_happy_eyeballs,
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_cft_udp`

```
  &Curl_cft_tcp,
  &Curl_cft_udp,
  &Curl_cft_unix,
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_cft_unix`

```
  &Curl_cft_udp,
  &Curl_cft_unix,
  &Curl_cft_tcp_accept,
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_cftype`

```

static struct Curl_cftype *cf_types[] = {
  &Curl_cft_tcp,
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_debug`

```

void Curl_debug(struct Curl_easy *data, curl_infotype type,
                char *ptr, size_t size)
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_doh_trc`

```
#ifndef CURL_DISABLE_DOH
  &Curl_doh_trc,
#endif
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_easy`

```

void Curl_debug(struct Curl_easy *data, curl_infotype type,
                char *ptr, size_t size)
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_failf`

```

/* Curl_failf() is for messages stating why we failed.
 * The message SHALL NOT include any LF or CR.
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_infof`

```

/* Curl_infof() is for info message along the way */
#define MAXINFO 2048
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_is_in_callback`

```
    if(data->set.fdebug) {
      bool inCallback = Curl_is_in_callback(data);
      Curl_set_in_callback(data, true);
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_set_in_callback`

```
      bool inCallback = Curl_is_in_callback(data);
      Curl_set_in_callback(data, true);
      (void)(*data->set.fdebug)(data, type, ptr, size, data...
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_trc_cf_infof`

```

void Curl_trc_cf_infof(struct Curl_easy *data, struct Curl_cfilter *cf,
                       const char *fmt, ...)
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_trc_cf_is_verbose`

```
  DEBUGASSERT(cf);
  if(Curl_trc_cf_is_verbose(cf, data)) {
    va_list ap;
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_trc_feat_ftp`

```
#ifndef CURL_DISABLE_FTP
struct curl_trc_feat Curl_trc_feat_ftp = {
  "FTP",
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_trc_feat_read`

```

struct curl_trc_feat Curl_trc_feat_read = {
  "READ",
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_trc_feat_write`

```
};
struct curl_trc_feat Curl_trc_feat_write = {
  "WRITE",
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_trc_ft_is_verbose`

```
  DEBUGASSERT(!strchr(fmt, '\n'));
  if(Curl_trc_ft_is_verbose(data, &Curl_trc_feat_read)) {
    va_list ap;
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_trc_ftp`

```

void Curl_trc_ftp(struct Curl_easy *data, const char *fmt, ...)
{
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_trc_init`

```

CURLcode Curl_trc_init(void)
{
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_trc_is_verbose`

```
  DEBUGASSERT(!strchr(fmt, '\n'));
  if(Curl_trc_is_verbose(data)) {
    va_list ap;
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_trc_opt`

```

CURLcode Curl_trc_opt(const char *config)
{
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_trc_read`

```

void Curl_trc_read(struct Curl_easy *data, const char *fmt, ...)
{
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Curl_trc_write`

```

void Curl_trc_write(struct Curl_easy *data, const char *fmt, ...)
{
```

[↑ Back to docs](curl_trc_c_docs.md)

### `case`

```
#include "multiif.h"
#include "strcase.h"

```

[↑ Back to docs](curl_trc_c_docs.md)

### `cf_types`

```

static struct Curl_cftype *cf_types[] = {
  &Curl_cft_tcp,
```

[↑ Back to docs](curl_trc_c_docs.md)

### `cfilters`

```
#include "easyif.h"
#include "cfilters.h"
#include "timeval.h"
```

[↑ Back to docs](curl_trc_c_docs.md)

### `cft`

```
      len += msnprintf(buffer + len, MAXINFO - len, "[%s-%d] ",
                      cf->cft->name, cf->sockindex);
    else
```

[↑ Back to docs](curl_trc_c_docs.md)

### `char`

```
void Curl_debug(struct Curl_easy *data, curl_infotype type,
                char *ptr, size_t size)
{
```

[↑ Back to docs](curl_trc_c_docs.md)

### `config`

```

CURLcode Curl_trc_opt(const char *config)
{
```

[↑ Back to docs](curl_trc_c_docs.md)

### `connect`

```
#include "cf-socket.h"
#include "connect.h"
#include "doh.h"
```

[↑ Back to docs](curl_trc_c_docs.md)

### `const`

```
  if(data->set.verbose) {
    static const char s_infotype[CURLINFO_END][3] = {
      "* ", "< ", "> ", "{ ", "} ", "{ ", "} " };
```

[↑ Back to docs](curl_trc_c_docs.md)

### `convenience`

```
  /* WIP: we use the auto-init from an env var only in DEBUG builds for
   * convenience. */
  const char *config = getenv("CURL_DEBUG");
```

[↑ Back to docs](curl_trc_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_trc_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_trc_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_trc_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_trc_c_docs.md)

### `curl_infotype`

```

void Curl_debug(struct Curl_easy *data, curl_infotype type,
                char *ptr, size_t size)
```

[↑ Back to docs](curl_trc_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](curl_trc_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](curl_trc_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_trc_c_docs.md)

### `curl_trc`

```

#include "curl_trc.h"
#include "urldata.h"
```

[↑ Back to docs](curl_trc_c_docs.md)

### `curl_trc_feat`

```

static void trc_infof(struct Curl_easy *data, struct curl_trc_feat *feat,
                      const char * const fmt, va_list ap)  CURL_PRINTF(3, 0...
```

[↑ Back to docs](curl_trc_c_docs.md)


## D

### `DEBUG`

```
{
  DEBUGASSERT(!strchr(fmt, '\n'));
  if(data->set.verbose || data->set.errorbuffer) {
```

[↑ Back to docs](curl_trc_c_docs.md)

### `DEBUGASSERT`

```
{
  DEBUGASSERT(!strchr(fmt, '\n'));
  if(data->set.verbose || data->set.errorbuffer) {
```

[↑ Back to docs](curl_trc_c_docs.md)

### `DEBUGBUILD`

```
{
#ifdef DEBUGBUILD
  /* WIP: we use the auto-init from an env var only in DEBUG builds for
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_trc_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_trc_c_docs.md)

### `data`

```
#include "curl_trc.h"
#include "urldata.h"
#include "easyif.h"
```

[↑ Back to docs](curl_trc_c_docs.md)

### `debugdata`

```
      Curl_set_in_callback(data, true);
      (void)(*data->set.fdebug)(data, type, ptr, size, data->set.debugdata);
      Curl_set_in_callback(data, ...
```

[↑ Back to docs](curl_trc_c_docs.md)

### `default`

```
        break;
      default: /* nada */
        break;
```

[↑ Back to docs](curl_trc_c_docs.md)

### `define`

```

#if !defined(CURL_DISABLE_VERBOSE_STRINGS)

```

[↑ Back to docs](curl_trc_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_VERBOSE_STRINGS)

```

[↑ Back to docs](curl_trc_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_trc_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_trc_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_trc_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_trc_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_trc_c_docs.md)

### `doh`

```
#include "connect.h"
#include "doh.h"
#include "http2.h"
```

[↑ Back to docs](curl_trc_c_docs.md)


## E

### `easyif`

```
#include "urldata.h"
#include "easyif.h"
#include "cfilters.h"
```

[↑ Back to docs](curl_trc_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_trc_c_docs.md)

### `else`

```
    }
    else {
      switch(type) {
```

[↑ Back to docs](curl_trc_c_docs.md)

### `endif`

```
}
#endif /* !CURL_DISABLE_FTP */

```

[↑ Back to docs](curl_trc_c_docs.md)

### `env`

```
#ifdef DEBUGBUILD
  /* WIP: we use the auto-init from an env var only in DEBUG builds for
   * convenience. */
```

[↑ Back to docs](curl_trc_c_docs.md)

### `err`

```
      case CURLINFO_HEADER_IN:
        fwrite(s_infotype[type], 2, 1, data->set.err);
        fwrite(ptr, size, 1, data->set.err);
```

[↑ Back to docs](curl_trc_c_docs.md)

### `error`

```
  DEBUGASSERT(!strchr(fmt, '\n'));
  if(data->set.verbose || data->set.errorbuffer) {
    va_list ap;
```

[↑ Back to docs](curl_trc_c_docs.md)

### `errorbuf`

```
  DEBUGASSERT(!strchr(fmt, '\n'));
  if(data->set.verbose || data->set.errorbuffer) {
    va_list ap;
```

[↑ Back to docs](curl_trc_c_docs.md)

### `errorbuffer`

```
  DEBUGASSERT(!strchr(fmt, '\n'));
  if(data->set.verbose || data->set.errorbuffer) {
    va_list ap;
```

[↑ Back to docs](curl_trc_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_trc_c_docs.md)


## F

### `FTP`

```

#ifndef CURL_DISABLE_FTP
struct curl_trc_feat Curl_trc_feat_ftp = {
```

[↑ Back to docs](curl_trc_c_docs.md)

### `failed`

```

/* Curl_failf() is for messages stating why we failed.
 * The message SHALL NOT include any LF or CR.
```

[↑ Back to docs](curl_trc_c_docs.md)

### `fdebug`

```
      "* ", "< ", "> ", "{ ", "} ", "{ ", "} " };
    if(data->set.fdebug) {
      bool inCallback = Curl_is_in_callback(data);
```

[↑ Back to docs](curl_trc_c_docs.md)

### `feat`

```

static void trc_infof(struct Curl_easy *data, struct curl_trc_feat *feat,
                      const char * const fmt, va_list ap)  CURL_PRINTF(3, 0...
```

[↑ Back to docs](curl_trc_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_trc_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](curl_trc_c_docs.md)

### `fmt`

```
 */
void Curl_failf(struct Curl_easy *data, const char *fmt, ...)
{
```

[↑ Back to docs](curl_trc_c_docs.md)

### `for`

```

/* Curl_failf() is for messages stating why we failed.
 * The message SHALL NOT include any LF or CR.
```

[↑ Back to docs](curl_trc_c_docs.md)

### `free`

```
  }
  free(tmp);
  return CURLE_OK;
```

[↑ Back to docs](curl_trc_c_docs.md)

### `from`

```
#ifdef DEBUGBUILD
  /* WIP: we use the auto-init from an env var only in DEBUG builds for
   * convenience. */
```

[↑ Back to docs](curl_trc_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_trc_c_docs.md)

### `fwrite`

```
      case CURLINFO_HEADER_IN:
        fwrite(s_infotype[type], 2, 1, data->set.err);
        fwrite(ptr, size, 1, data->set.err);
```

[↑ Back to docs](curl_trc_c_docs.md)


## G

### `getenv`

```
   * convenience. */
  const char *config = getenv("CURL_DEBUG");
  if(config) {
```

[↑ Back to docs](curl_trc_c_docs.md)


## H

### `haproxy`

```
#include "cf-h2-proxy.h"
#include "cf-haproxy.h"
#include "cf-https-connect.h"
```

[↑ Back to docs](curl_trc_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_trc_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_trc_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_trc_c_docs.md)

### `http2`

```
#include "doh.h"
#include "http2.h"
#include "http_proxy.h"
```

[↑ Back to docs](curl_trc_c_docs.md)

### `http_proxy`

```
#include "http2.h"
#include "http_proxy.h"
#include "cf-h1-proxy.h"
```

[↑ Back to docs](curl_trc_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_trc_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_trc_c_docs.md)

### `ifdef`

```
  &Curl_cft_setup,
#ifdef USE_NGHTTP2
  &Curl_cft_nghttp2,
```

[↑ Back to docs](curl_trc_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_FTP
struct curl_trc_feat Curl_trc_feat_ftp = {
```

[↑ Back to docs](curl_trc_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_trc_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_trc_c_docs.md)

### `info`

```

void Curl_debug(struct Curl_easy *data, curl_infotype type,
                char *ptr, size_t size)
```

[↑ Back to docs](curl_trc_c_docs.md)

### `init`

```

CURLcode Curl_trc_init(void)
{
```

[↑ Back to docs](curl_trc_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](curl_trc_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_trc_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_trc_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](curl_trc_c_docs.md)

### `len`

```
    va_list ap;
    int len;
    char error[CURL_ERROR_SIZE + 2];
```

[↑ Back to docs](curl_trc_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_trc_c_docs.md)

### `log_level`

```
      if(strcasecompare(token, "all")) {
        cf_types[i]->log_level = lvl;
      }
```

[↑ Back to docs](curl_trc_c_docs.md)

### `lvl`

```
  size_t i;
  int lvl;

```

[↑ Back to docs](curl_trc_c_docs.md)


## M

### `MAXINFO`

```
/* Curl_infof() is for info message along the way */
#define MAXINFO 2048

```

[↑ Back to docs](curl_trc_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_trc_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](curl_trc_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_trc_c_docs.md)

### `message`

```

/* Curl_failf() is for messages stating why we failed.
 * The message SHALL NOT include any LF or CR.
```

[↑ Back to docs](curl_trc_c_docs.md)

### `messages`

```

/* Curl_failf() is for messages stating why we failed.
 * The message SHALL NOT include any LF or CR.
```

[↑ Back to docs](curl_trc_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_trc_c_docs.md)

### `msnprintf`

```
  if(feat)
    len = msnprintf(buffer, MAXINFO, "[%s] ", feat->name);
  len += mvsnprintf(buffer + len, MAXINFO - len, fmt, ap);
```

[↑ Back to docs](curl_trc_c_docs.md)

### `multiif`

```
#include "timeval.h"
#include "multiif.h"
#include "strcase.h"
```

[↑ Back to docs](curl_trc_c_docs.md)

### `mvsnprintf`

```
    va_start(ap, fmt);
    len = mvsnprintf(error, CURL_ERROR_SIZE, fmt, ap);

```

[↑ Back to docs](curl_trc_c_docs.md)


## N

### `NOT`

```
/* Curl_failf() is for messages stating why we failed.
 * The message SHALL NOT include any LF or CR.
 */
```

[↑ Back to docs](curl_trc_c_docs.md)

### `NULL`

```
#endif
  NULL,
};
```

[↑ Back to docs](curl_trc_c_docs.md)

### `nada`

```
        break;
      default: /* nada */
        break;
```

[↑ Back to docs](curl_trc_c_docs.md)

### `name`

```
  if(feat)
    len = msnprintf(buffer, MAXINFO, "[%s] ", feat->name);
  len += mvsnprintf(buffer + len, MAXINFO - len, fmt, ap);
```

[↑ Back to docs](curl_trc_c_docs.md)


## O

### `only`

```
#ifdef DEBUGBUILD
  /* WIP: we use the auto-init from an env var only in DEBUG builds for
   * convenience. */
```

[↑ Back to docs](curl_trc_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_trc_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](curl_trc_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_trc_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_trc_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_trc_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_trc_c_docs.md)

### `proxy`

```
#include "http2.h"
#include "http_proxy.h"
#include "cf-h1-proxy.h"
```

[↑ Back to docs](curl_trc_c_docs.md)

### `ptr`

```
void Curl_debug(struct Curl_easy *data, curl_infotype type,
                char *ptr, size_t size)
{
```

[↑ Back to docs](curl_trc_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_trc_c_docs.md)


## R

### `READ`

```
struct curl_trc_feat Curl_trc_feat_read = {
  "READ",
  CURL_LOG_LVL_NONE,
```

[↑ Back to docs](curl_trc_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_trc_c_docs.md)

### `return`

```
  if(!tmp)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](curl_trc_c_docs.md)


## S

### `SHALL`

```
/* Curl_failf() is for messages stating why we failed.
 * The message SHALL NOT include any LF or CR.
 */
```

[↑ Back to docs](curl_trc_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_trc_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_trc_c_docs.md)

### `s_infotype`

```
  if(data->set.verbose) {
    static const char s_infotype[CURLINFO_END][3] = {
      "* ", "< ", "> ", "{ ", "} ", "{ ", "} " };
```

[↑ Back to docs](curl_trc_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_trc_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_trc_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_trc_c_docs.md)

### `size`

```
void Curl_debug(struct Curl_easy *data, curl_infotype type,
                char *ptr, size_t size)
{
```

[↑ Back to docs](curl_trc_c_docs.md)

### `size_t`

```
void Curl_debug(struct Curl_easy *data, curl_infotype type,
                char *ptr, size_t size)
{
```

[↑ Back to docs](curl_trc_c_docs.md)

### `socket`

```

#include "cf-socket.h"
#include "connect.h"
```

[↑ Back to docs](curl_trc_c_docs.md)

### `sockindex`

```
                       data->state.feat->name);
    if(cf->sockindex)
      len += msnprintf(buffer + len, MAXINFO - len, "[%s-%d] ",
```

[↑ Back to docs](curl_trc_c_docs.md)

### `socks`

```
#include "cf-https-connect.h"
#include "socks.h"
#include "strtok.h"
```

[↑ Back to docs](curl_trc_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_trc_c_docs.md)

### `state`

```

    if(data->set.errorbuffer && !data->state.errorbuf) {
      strcpy(data->set.errorbuffer, error);
```

[↑ Back to docs](curl_trc_c_docs.md)

### `static`

```
  if(data->set.verbose) {
    static const char s_infotype[CURLINFO_END][3] = {
      "* ", "< ", "> ", "{ ", "} ", "{ ", "} " };
```

[↑ Back to docs](curl_trc_c_docs.md)

### `stating`

```

/* Curl_failf() is for messages stating why we failed.
 * The message SHALL NOT include any LF or CR.
```

[↑ Back to docs](curl_trc_c_docs.md)

### `strcase`

```
#include "multiif.h"
#include "strcase.h"

```

[↑ Back to docs](curl_trc_c_docs.md)

### `strcasecompare`

```
    for(i = 0; cf_types[i]; ++i) {
      if(strcasecompare(token, "all")) {
        cf_types[i]->log_level = lvl;
```

[↑ Back to docs](curl_trc_c_docs.md)

### `strchr`

```
{
  DEBUGASSERT(!strchr(fmt, '\n'));
  if(data->set.verbose || data->set.errorbuffer) {
```

[↑ Back to docs](curl_trc_c_docs.md)

### `strcpy`

```
    if(data->set.errorbuffer && !data->state.errorbuf) {
      strcpy(data->set.errorbuffer, error);
      data->state.errorbuf = TRUE; /* wrote error...
```

[↑ Back to docs](curl_trc_c_docs.md)

### `strdup`

```

  tmp = strdup(config);
  if(!tmp)
```

[↑ Back to docs](curl_trc_c_docs.md)

### `string`

```
      strcpy(data->set.errorbuffer, error);
      data->state.errorbuf = TRUE; /* wrote error string */
    }
```

[↑ Back to docs](curl_trc_c_docs.md)

### `strtok`

```
#include "socks.h"
#include "strtok.h"
#include "vtls/vtls.h"
```

[↑ Back to docs](curl_trc_c_docs.md)

### `strtok_r`

```

  token = strtok_r(tmp, ", ", &tok_buf);
  while(token) {
```

[↑ Back to docs](curl_trc_c_docs.md)

### `struct`

```

void Curl_debug(struct Curl_easy *data, curl_infotype type,
                char *ptr, size_t size)
```

[↑ Back to docs](curl_trc_c_docs.md)

### `switch`

```
    else {
      switch(type) {
      case CURLINFO_TEXT:
```

[↑ Back to docs](curl_trc_c_docs.md)


## T

### `TRUE`

```
      strcpy(data->set.errorbuffer, error);
      data->state.errorbuf = TRUE; /* wrote error string */
    }
```

[↑ Back to docs](curl_trc_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_trc_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_trc_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_trc_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_trc_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_trc_c_docs.md)

### `timeval`

```
#include "cfilters.h"
#include "timeval.h"
#include "multiif.h"
```

[↑ Back to docs](curl_trc_c_docs.md)

### `tmp`

```
{
  char *token, *tok_buf, *tmp;
  size_t i;
```

[↑ Back to docs](curl_trc_c_docs.md)

### `tok_buf`

```
{
  char *token, *tok_buf, *tmp;
  size_t i;
```

[↑ Back to docs](curl_trc_c_docs.md)

### `token`

```
{
  char *token, *tok_buf, *tmp;
  size_t i;
```

[↑ Back to docs](curl_trc_c_docs.md)

### `trc_feats`

```

static struct curl_trc_feat *trc_feats[] = {
  &Curl_trc_feat_read,
```

[↑ Back to docs](curl_trc_c_docs.md)

### `trc_infof`

```

static void trc_infof(struct Curl_easy *data, struct curl_trc_feat *feat,
                      const char * const fmt, va_list ap)  CURL_PRINTF(3, 0...
```

[↑ Back to docs](curl_trc_c_docs.md)

### `true`

```
      bool inCallback = Curl_is_in_callback(data);
      Curl_set_in_callback(data, true);
      (void)(*data->set.fdebug)(data, type, ptr, size, data...
```

[↑ Back to docs](curl_trc_c_docs.md)

### `type`

```

void Curl_debug(struct Curl_easy *data, curl_infotype type,
                char *ptr, size_t size)
```

[↑ Back to docs](curl_trc_c_docs.md)


## U

### `USE_HTTP3`

```
#endif /* !CURL_DISABLE_PROXY */
#ifdef USE_HTTP3
  &Curl_cft_http3,
```

[↑ Back to docs](curl_trc_c_docs.md)

### `USE_HYPER`

```
#endif
#if !defined(CURL_DISABLE_HTTP) && !defined(USE_HYPER)
  &Curl_cft_http_connect,
```

[↑ Back to docs](curl_trc_c_docs.md)

### `USE_NGHTTP2`

```
  &Curl_cft_setup,
#ifdef USE_NGHTTP2
  &Curl_cft_nghttp2,
```

[↑ Back to docs](curl_trc_c_docs.md)

### `USE_SSL`

```
#endif
#ifdef USE_SSL
  &Curl_cft_ssl,
```

[↑ Back to docs](curl_trc_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_trc_c_docs.md)

### `urldata`

```
#include "curl_trc.h"
#include "urldata.h"
#include "easyif.h"
```

[↑ Back to docs](curl_trc_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_trc_c_docs.md)


## V

### `va_end`

```
    Curl_debug(data, CURLINFO_TEXT, error, len);
    va_end(ap);
  }
```

[↑ Back to docs](curl_trc_c_docs.md)

### `va_list`

```
  if(data->set.verbose || data->set.errorbuffer) {
    va_list ap;
    int len;
```

[↑ Back to docs](curl_trc_c_docs.md)

### `va_start`

```
    char error[CURL_ERROR_SIZE + 2];
    va_start(ap, fmt);
    len = mvsnprintf(error, CURL_ERROR_SIZE, fmt, ap);
```

[↑ Back to docs](curl_trc_c_docs.md)

### `var`

```
#ifdef DEBUGBUILD
  /* WIP: we use the auto-init from an env var only in DEBUG builds for
   * convenience. */
```

[↑ Back to docs](curl_trc_c_docs.md)

### `verbose`

```
{
  if(data->set.verbose) {
    static const char s_infotype[CURLINFO_END][3] = {
```

[↑ Back to docs](curl_trc_c_docs.md)

### `void`

```

void Curl_debug(struct Curl_easy *data, curl_infotype type,
                char *ptr, size_t size)
```

[↑ Back to docs](curl_trc_c_docs.md)

### `vquic`

```
#include "vtls/vtls.h"
#include "vquic/vquic.h"

```

[↑ Back to docs](curl_trc_c_docs.md)

### `vtls`

```
#include "strtok.h"
#include "vtls/vtls.h"
#include "vquic/vquic.h"
```

[↑ Back to docs](curl_trc_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_trc_c_docs.md)

### `WIP`

```
#ifdef DEBUGBUILD
  /* WIP: we use the auto-init from an env var only in DEBUG builds for
   * convenience. */
```

[↑ Back to docs](curl_trc_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_trc_c_docs.md)

### `WRITE`

```
struct curl_trc_feat Curl_trc_feat_write = {
  "WRITE",
  CURL_LOG_LVL_NONE,
```

[↑ Back to docs](curl_trc_c_docs.md)

### `way`

```

/* Curl_infof() is for info message along the way */
#define MAXINFO 2048
```

[↑ Back to docs](curl_trc_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_trc_c_docs.md)

### `while`

```
  token = strtok_r(tmp, ", ", &tok_buf);
  while(token) {
    switch(*token) {
```

[↑ Back to docs](curl_trc_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_trc_c_docs.md)

### `why`

```

/* Curl_failf() is for messages stating why we failed.
 * The message SHALL NOT include any LF or CR.
```

[↑ Back to docs](curl_trc_c_docs.md)

### `wrote`

```
      strcpy(data->set.errorbuffer, error);
      data->state.errorbuf = TRUE; /* wrote error string */
    }
```

[↑ Back to docs](curl_trc_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_trc_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_trc_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
