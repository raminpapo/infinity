# Keywords Index: keylog.c

**Source:** `third_party/curl/lib/vtls/keylog.c`
**Total Keywords:** 166

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](keylog_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](keylog_c_docs.md)

### `always`

```
/*
 * The master secret in TLS 1.2 and before is always 48 bytes. In TLS 1.3, the
 * secret size depends on the cipher suite's hash function which is ...
```

[↑ Back to docs](keylog_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](keylog_c_docs.md)

### `anyway`

```
  if(pos > KEYLOG_LABEL_MAXLEN || !secretlen || secretlen > SECRET_MAXLEN) {
    /* Should never happen - sanity check anyway. */
    return false;
```

[↑ Back to docs](keylog_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](keylog_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](keylog_c_docs.md)


## B

### `backend`

```

#endif  /* TLS or QUIC backend */

```

[↑ Back to docs](keylog_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](keylog_c_docs.md)

### `before`

```
/*
 * The master secret in TLS 1.2 and before is always 48 bytes. In TLS 1.3, the
 * secret size depends on the cipher suite's hash function which is ...
```

[↑ Back to docs](keylog_c_docs.md)

### `big`

```
  if(linelen == 0 || linelen > sizeof(buf) - 2) {
    /* Empty line or too big to fit in a LF and NUL. */
    return false;
```

[↑ Back to docs](keylog_c_docs.md)

### `bool`

```

bool
Curl_tls_keylog_enabled(void)
```

[↑ Back to docs](keylog_c_docs.md)

### `buf`

```
#ifdef _WIN32
        if(setvbuf(keylog_file_fp, NULL, _IONBF, 0))
#else
```

[↑ Back to docs](keylog_c_docs.md)

### `bytes`

```
/*
 * The master secret in TLS 1.2 and before is always 48 bytes. In TLS 1.3, the
 * secret size depends on the cipher suite's hash function which is ...
```

[↑ Back to docs](keylog_c_docs.md)


## C

### `CLIENT_HANDSHAKE_TRAFFIC_SECRET`

```

#define KEYLOG_LABEL_MAXLEN (sizeof("CLIENT_HANDSHAKE_TRAFFIC_SECRET") - 1)

```

[↑ Back to docs](keylog_c_docs.md)

### `CLIENT_RANDOM_SIZE`

```

#define CLIENT_RANDOM_SIZE  32

```

[↑ Back to docs](keylog_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](keylog_c_docs.md)

### `Client`

```

  /* Client Random */
  for(i = 0; i < CLIENT_RANDOM_SIZE; i++) {
```

[↑ Back to docs](keylog_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](keylog_c_docs.md)

### `Curl_safefree`

```
      }
      Curl_safefree(keylog_file_name);
    }
```

[↑ Back to docs](keylog_c_docs.md)

### `Curl_tls_keylog_close`

```
void
Curl_tls_keylog_close(void)
{
```

[↑ Back to docs](keylog_c_docs.md)

### `Curl_tls_keylog_enabled`

```
bool
Curl_tls_keylog_enabled(void)
{
```

[↑ Back to docs](keylog_c_docs.md)

### `Curl_tls_keylog_open`

```
void
Curl_tls_keylog_open(void)
{
```

[↑ Back to docs](keylog_c_docs.md)

### `Curl_tls_keylog_write`

```
bool
Curl_tls_keylog_write_line(const char *line)
{
```

[↑ Back to docs](keylog_c_docs.md)

### `Curl_tls_keylog_write_line`

```
bool
Curl_tls_keylog_write_line(const char *line)
{
```

[↑ Back to docs](keylog_c_docs.md)

### `char`

```
{
  char *keylog_file_name;

```

[↑ Back to docs](keylog_c_docs.md)

### `check`

```
  if(pos > KEYLOG_LABEL_MAXLEN || !secretlen || secretlen > SECRET_MAXLEN) {
    /* Should never happen - sanity check anyway. */
    return false;
```

[↑ Back to docs](keylog_c_docs.md)

### `cipher`

```
 * The master secret in TLS 1.2 and before is always 48 bytes. In TLS 1.3, the
 * secret size depends on the cipher suite's hash function which is 32 ...
```

[↑ Back to docs](keylog_c_docs.md)

### `client_random`

```
Curl_tls_keylog_write(const char *label,
                      const unsigned char client_random[CLIENT_RANDOM_SIZE],
                      const unsi...
```

[↑ Back to docs](keylog_c_docs.md)

### `const`

```
bool
Curl_tls_keylog_write_line(const char *line)
{
```

[↑ Back to docs](keylog_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](keylog_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](keylog_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](keylog_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](keylog_c_docs.md)

### `curl_getenv`

```
  if(!keylog_file_fp) {
    keylog_file_name = curl_getenv("SSLKEYLOGFILE");
    if(keylog_file_name) {
```

[↑ Back to docs](keylog_c_docs.md)

### `curl_memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](keylog_c_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](keylog_c_docs.md)

### `current`

```
{
  /* The current maximum valid keylog line length LF and NUL is 195. */
  size_t linelen;
```

[↑ Back to docs](keylog_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](keylog_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](keylog_c_docs.md)

### `define`

```

#if defined(USE_OPENSSL) || \
  defined(USE_GNUTLS) || \
```

[↑ Back to docs](keylog_c_docs.md)

### `defined`

```

#if defined(USE_OPENSSL) || \
  defined(USE_GNUTLS) || \
```

[↑ Back to docs](keylog_c_docs.md)

### `depends`

```
 * The master secret in TLS 1.2 and before is always 48 bytes. In TLS 1.3, the
 * secret size depends on the cipher suite's hash function which is 32 ...
```

[↑ Back to docs](keylog_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](keylog_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](keylog_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](keylog_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](keylog_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](keylog_c_docs.md)


## E

### `Empty`

```
  if(linelen == 0 || linelen > sizeof(buf) - 2) {
    /* Empty line or too big to fit in a LF and NUL. */
    return false;
```

[↑ Back to docs](keylog_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](keylog_c_docs.md)

### `else`

```
        if(setvbuf(keylog_file_fp, NULL, _IONBF, 0))
#else
        if(setvbuf(keylog_file_fp, NULL, _IOLBF, 4096))
```

[↑ Back to docs](keylog_c_docs.md)

### `endif`

```
        if(setvbuf(keylog_file_fp, NULL, _IOLBF, 4096))
#endif
        {
```

[↑ Back to docs](keylog_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](keylog_c_docs.md)


## F

### `FILE`

```

/* The fp for the open SSLKEYLOGFILE, or NULL if not open */
static FILE *keylog_file_fp;
```

[↑ Back to docs](keylog_c_docs.md)

### `FOPEN_APPENDTEXT`

```
    if(keylog_file_name) {
      keylog_file_fp = fopen(keylog_file_name, FOPEN_APPENDTEXT);
      if(keylog_file_fp) {
```

[↑ Back to docs](keylog_c_docs.md)

### `false`

```
  if(!keylog_file_fp || !line) {
    return false;
  }
```

[↑ Back to docs](keylog_c_docs.md)

### `fclose`

```
        {
          fclose(keylog_file_fp);
          keylog_file_fp = NULL;
```

[↑ Back to docs](keylog_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](keylog_c_docs.md)

### `files`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](keylog_c_docs.md)

### `fit`

```
  if(linelen == 0 || linelen > sizeof(buf) - 2) {
    /* Empty line or too big to fit in a LF and NUL. */
    return false;
```

[↑ Back to docs](keylog_c_docs.md)

### `fopen`

```
    if(keylog_file_name) {
      keylog_file_fp = fopen(keylog_file_name, FOPEN_APPENDTEXT);
      if(keylog_file_fp) {
```

[↑ Back to docs](keylog_c_docs.md)

### `for`

```
/*
 * The master secret in TLS 1.2 and before is always 48 bytes. In TLS 1.3, the
 * secret size depends on the cipher suite's hash function which is ...
```

[↑ Back to docs](keylog_c_docs.md)

### `fprintf`

```

  /* Using fputs here instead of fprintf since libcurl's fprintf replacement
     may not be thread-safe. */
```

[↑ Back to docs](keylog_c_docs.md)

### `fputs`

```

  /* Using fputs here instead of fprintf since libcurl's fprintf replacement
     may not be thread-safe. */
```

[↑ Back to docs](keylog_c_docs.md)

### `function`

```
 * The master secret in TLS 1.2 and before is always 48 bytes. In TLS 1.3, the
 * secret size depends on the cipher suite's hash function which is 32 ...
```

[↑ Back to docs](keylog_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](keylog_c_docs.md)


## H

### `happen`

```
  if(pos > KEYLOG_LABEL_MAXLEN || !secretlen || secretlen > SECRET_MAXLEN) {
    /* Should never happen - sanity check anyway. */
    return false;
```

[↑ Back to docs](keylog_c_docs.md)

### `hash`

```
 * The master secret in TLS 1.2 and before is always 48 bytes. In TLS 1.3, the
 * secret size depends on the cipher suite's hash function which is 32 ...
```

[↑ Back to docs](keylog_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](keylog_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](keylog_c_docs.md)

### `here`

```

  /* Using fputs here instead of fprintf since libcurl's fprintf replacement
     may not be thread-safe. */
```

[↑ Back to docs](keylog_c_docs.md)

### `hex`

```
{
  const char *hex = "0123456789ABCDEF";
  size_t pos, i;
```

[↑ Back to docs](keylog_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](keylog_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](keylog_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](keylog_c_docs.md)

### `ifdef`

```
      if(keylog_file_fp) {
#ifdef _WIN32
        if(setvbuf(keylog_file_fp, NULL, _IONBF, 0))
```

[↑ Back to docs](keylog_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](keylog_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](keylog_c_docs.md)

### `instead`

```

  /* Using fputs here instead of fprintf since libcurl's fprintf replacement
     may not be thread-safe. */
```

[↑ Back to docs](keylog_c_docs.md)


## K

### `KEYLOG_LABEL_MAXLEN`

```

#define KEYLOG_LABEL_MAXLEN (sizeof("CLIENT_HANDSHAKE_TRAFFIC_SECRET") - 1)

```

[↑ Back to docs](keylog_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](keylog_c_docs.md)

### `keylog`

```

#include "keylog.h"
#include <curl/curl.h>
```

[↑ Back to docs](keylog_c_docs.md)

### `keylog_file_fp`

```
/* The fp for the open SSLKEYLOGFILE, or NULL if not open */
static FILE *keylog_file_fp;

```

[↑ Back to docs](keylog_c_docs.md)

### `keylog_file_name`

```
{
  char *keylog_file_name;

```

[↑ Back to docs](keylog_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](keylog_c_docs.md)

### `label`

```
bool
Curl_tls_keylog_write(const char *label,
                      const unsigned char client_random[CLIENT_RANDOM_SIZE],
```

[↑ Back to docs](keylog_c_docs.md)

### `last`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](keylog_c_docs.md)

### `length`

```
{
  /* The current maximum valid keylog line length LF and NUL is 195. */
  size_t linelen;
```

[↑ Back to docs](keylog_c_docs.md)

### `libcurl`

```

  /* Using fputs here instead of fprintf since libcurl's fprintf replacement
     may not be thread-safe. */
```

[↑ Back to docs](keylog_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](keylog_c_docs.md)

### `line`

```
bool
Curl_tls_keylog_write_line(const char *line)
{
```

[↑ Back to docs](keylog_c_docs.md)

### `linelen`

```
  /* The current maximum valid keylog line length LF and NUL is 195. */
  size_t linelen;
  char buf[256];
```

[↑ Back to docs](keylog_c_docs.md)


## M

### `master`

```
/*
 * The master secret in TLS 1.2 and before is always 48 bytes. In TLS 1.3, the
 * secret size depends on the cipher suite's hash function which is ...
```

[↑ Back to docs](keylog_c_docs.md)

### `maximum`

```
{
  /* The current maximum valid keylog line length LF and NUL is 195. */
  size_t linelen;
```

[↑ Back to docs](keylog_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](keylog_c_docs.md)

### `memcpy`

```

  memcpy(buf, line, linelen);
  if(line[linelen - 1] != '\n') {
```

[↑ Back to docs](keylog_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](keylog_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](keylog_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](keylog_c_docs.md)


## N

### `NUL`

```

/* The fp for the open SSLKEYLOGFILE, or NULL if not open */
static FILE *keylog_file_fp;
```

[↑ Back to docs](keylog_c_docs.md)

### `NULL`

```

/* The fp for the open SSLKEYLOGFILE, or NULL if not open */
static FILE *keylog_file_fp;
```

[↑ Back to docs](keylog_c_docs.md)

### `never`

```
  if(pos > KEYLOG_LABEL_MAXLEN || !secretlen || secretlen > SECRET_MAXLEN) {
    /* Should never happen - sanity check anyway. */
    return false;
```

[↑ Back to docs](keylog_c_docs.md)

### `not`

```

/* The fp for the open SSLKEYLOGFILE, or NULL if not open */
static FILE *keylog_file_fp;
```

[↑ Back to docs](keylog_c_docs.md)


## O

### `open`

```

/* The fp for the open SSLKEYLOGFILE, or NULL if not open */
static FILE *keylog_file_fp;
```

[↑ Back to docs](keylog_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](keylog_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](keylog_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](keylog_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](keylog_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](keylog_c_docs.md)

### `pos`

```
  const char *hex = "0123456789ABCDEF";
  size_t pos, i;
  char line[KEYLOG_LABEL_MAXLEN + 1 + 2 * CLIENT_RANDOM_SIZE + 1 +
```

[↑ Back to docs](keylog_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](keylog_c_docs.md)


## Q

### `QUIC`

```
  (defined(USE_NGTCP2) && defined(USE_NGHTTP3)) || \
  defined(USE_QUICHE)

```

[↑ Back to docs](keylog_c_docs.md)


## R

### `Random`

```

  /* Client Random */
  for(i = 0; i < CLIENT_RANDOM_SIZE; i++) {
```

[↑ Back to docs](keylog_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](keylog_c_docs.md)

### `replacement`

```

  /* Using fputs here instead of fprintf since libcurl's fprintf replacement
     may not be thread-safe. */
```

[↑ Back to docs](keylog_c_docs.md)

### `return`

```
{
  return keylog_file_fp != NULL;
}
```

[↑ Back to docs](keylog_c_docs.md)


## S

### `SECRET_MAXLEN`

```
 */
#define SECRET_MAXLEN       48

```

[↑ Back to docs](keylog_c_docs.md)

### `SHA`

```

#define KEYLOG_LABEL_MAXLEN (sizeof("CLIENT_HANDSHAKE_TRAFFIC_SECRET") - 1)

```

[↑ Back to docs](keylog_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](keylog_c_docs.md)

### `SSLKEYLOGFILE`

```

/* The fp for the open SSLKEYLOGFILE, or NULL if not open */
static FILE *keylog_file_fp;
```

[↑ Back to docs](keylog_c_docs.md)

### `Secret`

```

  /* Secret */
  for(i = 0; i < secretlen; i++) {
```

[↑ Back to docs](keylog_c_docs.md)

### `Should`

```
  if(pos > KEYLOG_LABEL_MAXLEN || !secretlen || secretlen > SECRET_MAXLEN) {
    /* Should never happen - sanity check anyway. */
    return false;
```

[↑ Back to docs](keylog_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](keylog_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](keylog_c_docs.md)

### `safe`

```
      }
      Curl_safefree(keylog_file_name);
    }
```

[↑ Back to docs](keylog_c_docs.md)

### `sanity`

```
  if(pos > KEYLOG_LABEL_MAXLEN || !secretlen || secretlen > SECRET_MAXLEN) {
    /* Should never happen - sanity check anyway. */
    return false;
```

[↑ Back to docs](keylog_c_docs.md)

### `secret`

```
/*
 * The master secret in TLS 1.2 and before is always 48 bytes. In TLS 1.3, the
 * secret size depends on the cipher suite's hash function which is ...
```

[↑ Back to docs](keylog_c_docs.md)

### `secretlen`

```
                      const unsigned char client_random[CLIENT_RANDOM_SIZE],
                      const unsigned char *secret, size_t secretlen)
{
```

[↑ Back to docs](keylog_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](keylog_c_docs.md)

### `setvbuf`

```
#ifdef _WIN32
        if(setvbuf(keylog_file_fp, NULL, _IONBF, 0))
#else
```

[↑ Back to docs](keylog_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](keylog_c_docs.md)

### `since`

```

  /* Using fputs here instead of fprintf since libcurl's fprintf replacement
     may not be thread-safe. */
```

[↑ Back to docs](keylog_c_docs.md)

### `size`

```

#define KEYLOG_LABEL_MAXLEN (sizeof("CLIENT_HANDSHAKE_TRAFFIC_SECRET") - 1)

```

[↑ Back to docs](keylog_c_docs.md)

### `size_t`

```
  /* The current maximum valid keylog line length LF and NUL is 195. */
  size_t linelen;
  char buf[256];
```

[↑ Back to docs](keylog_c_docs.md)

### `sizeof`

```

#define KEYLOG_LABEL_MAXLEN (sizeof("CLIENT_HANDSHAKE_TRAFFIC_SECRET") - 1)

```

[↑ Back to docs](keylog_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](keylog_c_docs.md)

### `static`

```
/* The fp for the open SSLKEYLOGFILE, or NULL if not open */
static FILE *keylog_file_fp;

```

[↑ Back to docs](keylog_c_docs.md)

### `strlen`

```

  linelen = strlen(line);
  if(linelen == 0 || linelen > sizeof(buf) - 2) {
```

[↑ Back to docs](keylog_c_docs.md)

### `suite`

```
 * The master secret in TLS 1.2 and before is always 48 bytes. In TLS 1.3, the
 * secret size depends on the cipher suite's hash function which is 32 ...
```

[↑ Back to docs](keylog_c_docs.md)


## T

### `TLS`

```
#if defined(USE_OPENSSL) || \
  defined(USE_GNUTLS) || \
  defined(USE_WOLFSSL) || \
```

[↑ Back to docs](keylog_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](keylog_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](keylog_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](keylog_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](keylog_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](keylog_c_docs.md)

### `thread`

```
  /* Using fputs here instead of fprintf since libcurl's fprintf replacement
     may not be thread-safe. */
  fputs(buf, keylog_file_fp);
```

[↑ Back to docs](keylog_c_docs.md)

### `too`

```
  if(linelen == 0 || linelen > sizeof(buf) - 2) {
    /* Empty line or too big to fit in a LF and NUL. */
    return false;
```

[↑ Back to docs](keylog_c_docs.md)

### `true`

```
  fputs(buf, keylog_file_fp);
  return true;
}
```

[↑ Back to docs](keylog_c_docs.md)


## U

### `USE_GNUTLS`

```
#if defined(USE_OPENSSL) || \
  defined(USE_GNUTLS) || \
  defined(USE_WOLFSSL) || \
```

[↑ Back to docs](keylog_c_docs.md)

### `USE_NGHTTP3`

```
  defined(USE_WOLFSSL) || \
  (defined(USE_NGTCP2) && defined(USE_NGHTTP3)) || \
  defined(USE_QUICHE)
```

[↑ Back to docs](keylog_c_docs.md)

### `USE_NGTCP2`

```
  defined(USE_WOLFSSL) || \
  (defined(USE_NGTCP2) && defined(USE_NGHTTP3)) || \
  defined(USE_QUICHE)
```

[↑ Back to docs](keylog_c_docs.md)

### `USE_OPENSSL`

```

#if defined(USE_OPENSSL) || \
  defined(USE_GNUTLS) || \
```

[↑ Back to docs](keylog_c_docs.md)

### `USE_QUICHE`

```
  (defined(USE_NGTCP2) && defined(USE_NGHTTP3)) || \
  defined(USE_QUICHE)

```

[↑ Back to docs](keylog_c_docs.md)

### `USE_WOLFSSL`

```
  defined(USE_GNUTLS) || \
  defined(USE_WOLFSSL) || \
  (defined(USE_NGTCP2) && defined(USE_NGHTTP3)) || \
```

[↑ Back to docs](keylog_c_docs.md)

### `Using`

```

  /* Using fputs here instead of fprintf since libcurl's fprintf replacement
     may not be thread-safe. */
```

[↑ Back to docs](keylog_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](keylog_c_docs.md)

### `unsigned`

```
Curl_tls_keylog_write(const char *label,
                      const unsigned char client_random[CLIENT_RANDOM_SIZE],
                      const unsi...
```

[↑ Back to docs](keylog_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](keylog_c_docs.md)


## V

### `valid`

```
{
  /* The current maximum valid keylog line length LF and NUL is 195. */
  size_t linelen;
```

[↑ Back to docs](keylog_c_docs.md)

### `void`

```

void
Curl_tls_keylog_open(void)
```

[↑ Back to docs](keylog_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](keylog_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](keylog_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](keylog_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](keylog_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](keylog_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](keylog_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
