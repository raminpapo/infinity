# Keywords Index: curl_trc.h

**Source:** `third_party/curl/lib/curl_trc.h`
**Total Keywords:** 196

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_trc_h_docs.md)

### `All`

```
#else /* defined(CURL_DISABLE_VERBOSE_STRINGS) */
/* All informational messages are not compiled in for size savings */

```

[↑ Back to docs](curl_trc_h_docs.md)

### `all`

```
/**
 * Configure tracing. May be called several times during global
 * initialization. Later calls may not take effect.
```

[↑ Back to docs](curl_trc_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_trc_h_docs.md)

### `applies`

```
 *   case-insensitive.
 * - component 'all' applies to all known log components
 * - prefixing a component with '+' or '-' will en-/disable logging fo...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_trc_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_trc_h_docs.md)

### `both`

```
/**
 * Output an informational message when both transfer's verbose logging
 * and connection filters verbose logging are enabled.
```

[↑ Back to docs](curl_trc_h_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_trc_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_trc_h_docs.md)

### `CURL_DISABLE_FTP`

```

#ifndef CURL_DISABLE_FTP
#define CURL_TRC_FTP(data, ...) \
```

[↑ Back to docs](curl_trc_h_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```

#ifndef CURL_DISABLE_VERBOSE_STRINGS
/* informational messages enabled */
```

[↑ Back to docs](curl_trc_h_docs.md)

### `CURL_HAVE_C99`

```
#if defined(__STDC_VERSION__) && __STDC_VERSION__ >= 199901L
#define CURL_HAVE_C99
#endif
```

[↑ Back to docs](curl_trc_h_docs.md)

### `CURL_LOG_LVL_INFO`

```
#define CURL_LOG_LVL_NONE  0
#define CURL_LOG_LVL_INFO  1

```

[↑ Back to docs](curl_trc_h_docs.md)

### `CURL_LOG_LVL_NONE`

```

#define CURL_LOG_LVL_NONE  0
#define CURL_LOG_LVL_INFO  1
```

[↑ Back to docs](curl_trc_h_docs.md)

### `CURL_PRINTF`

```
void Curl_failf(struct Curl_easy *data,
                const char *fmt, ...) CURL_PRINTF(2, 3);

```

[↑ Back to docs](curl_trc_h_docs.md)

### `CURL_TRC_CF`

```
         Curl_infof(data, __VA_ARGS__); } while(0)
#define CURL_TRC_CF(data, cf, ...) \
  do { if(Curl_trc_cf_is_verbose(cf, data)) \
```

[↑ Back to docs](curl_trc_h_docs.md)

### `CURL_TRC_FTP`

```
#ifndef CURL_DISABLE_FTP
#define CURL_TRC_FTP(data, ...) \
  do { if(Curl_trc_ft_is_verbose(data, &Curl_trc_feat_ftp)) \
```

[↑ Back to docs](curl_trc_h_docs.md)

### `CURL_TRC_READ`

```
         Curl_trc_write(data, __VA_ARGS__); } while(0)
#define CURL_TRC_READ(data, ...) \
  do { if(Curl_trc_ft_is_verbose(data, &Curl_trc_feat_read))...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `CURL_TRC_WRITE`

```
         Curl_trc_cf_infof(data, cf, __VA_ARGS__); } while(0)
#define CURL_TRC_WRITE(data, ...) \
  do { if(Curl_trc_ft_is_verbose(data, &Curl_trc_fea...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_trc_init(void);

```

[↑ Back to docs](curl_trc_h_docs.md)

### `Configuration`

```
 *
 * Configuration format supported:
 * - comma-separated list of component names to enable logging on.
```

[↑ Back to docs](curl_trc_h_docs.md)

### `Configure`

```
/**
 * Configure tracing. May be called several times during global
 * initialization. Later calls may not take effect.
```

[↑ Back to docs](curl_trc_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `Curl_cfilter`

```
struct Curl_easy;
struct Curl_cfilter;

```

[↑ Back to docs](curl_trc_h_docs.md)

### `Curl_debug`

```
/* the function used to output verbose information */
void Curl_debug(struct Curl_easy *data, curl_infotype type,
                char *ptr, size_t si...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `Curl_easy`

```

struct Curl_easy;
struct Curl_cfilter;
```

[↑ Back to docs](curl_trc_h_docs.md)

### `Curl_failf`

```
 */
void Curl_failf(struct Curl_easy *data,
                const char *fmt, ...) CURL_PRINTF(2, 3);
```

[↑ Back to docs](curl_trc_h_docs.md)

### `Curl_infof`

```
  do { if(Curl_trc_is_verbose(data)) \
         Curl_infof(data, __VA_ARGS__); } while(0)
#define CURL_TRC_CF(data, cf, ...) \
```

[↑ Back to docs](curl_trc_h_docs.md)

### `Curl_trc_cf_infof`

```
  do { if(Curl_trc_cf_is_verbose(cf, data)) \
         Curl_trc_cf_infof(data, cf, __VA_ARGS__); } while(0)
#define CURL_TRC_WRITE(data, ...) \
```

[↑ Back to docs](curl_trc_h_docs.md)

### `Curl_trc_cf_is_verbose`

```
#define CURL_TRC_CF(data, cf, ...) \
  do { if(Curl_trc_cf_is_verbose(cf, data)) \
         Curl_trc_cf_infof(data, cf, __VA_ARGS__); } while(0)
```

[↑ Back to docs](curl_trc_h_docs.md)

### `Curl_trc_feat_ftp`

```
#define CURL_TRC_FTP(data, ...) \
  do { if(Curl_trc_ft_is_verbose(data, &Curl_trc_feat_ftp)) \
         Curl_trc_ftp(data, __VA_ARGS__); } while(0)
```

[↑ Back to docs](curl_trc_h_docs.md)

### `Curl_trc_feat_read`

```
#define CURL_TRC_READ(data, ...) \
  do { if(Curl_trc_ft_is_verbose(data, &Curl_trc_feat_read)) \
         Curl_trc_read(data, __VA_ARGS__); } while(0...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `Curl_trc_feat_write`

```
#define CURL_TRC_WRITE(data, ...) \
  do { if(Curl_trc_ft_is_verbose(data, &Curl_trc_feat_write)) \
         Curl_trc_write(data, __VA_ARGS__); } whil...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `Curl_trc_ft_infof`

```
                       const char *fmt, ...) CURL_PRINTF(3, 4);
void Curl_trc_ft_infof(struct Curl_easy *data, struct curl_trc_feat *ft,
             ...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `Curl_trc_ft_is_verbose`

```
#define CURL_TRC_WRITE(data, ...) \
  do { if(Curl_trc_ft_is_verbose(data, &Curl_trc_feat_write)) \
         Curl_trc_write(data, __VA_ARGS__); } whil...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `Curl_trc_ftp`

```
  do { if(Curl_trc_ft_is_verbose(data, &Curl_trc_feat_ftp)) \
         Curl_trc_ftp(data, __VA_ARGS__); } while(0)
#endif /* !CURL_DISABLE_FTP */
```

[↑ Back to docs](curl_trc_h_docs.md)

### `Curl_trc_init`

```
 */
CURLcode Curl_trc_init(void);

```

[↑ Back to docs](curl_trc_h_docs.md)

### `Curl_trc_is_verbose`

```
#define infof(data, ...) \
  do { if(Curl_trc_is_verbose(data)) \
         Curl_infof(data, __VA_ARGS__); } while(0)
```

[↑ Back to docs](curl_trc_h_docs.md)

### `Curl_trc_opt`

```
 */
CURLcode Curl_trc_opt(const char *config);

```

[↑ Back to docs](curl_trc_h_docs.md)

### `Curl_trc_read`

```
  do { if(Curl_trc_ft_is_verbose(data, &Curl_trc_feat_read)) \
         Curl_trc_read(data, __VA_ARGS__); } while(0)

```

[↑ Back to docs](curl_trc_h_docs.md)

### `Curl_trc_write`

```
  do { if(Curl_trc_ft_is_verbose(data, &Curl_trc_feat_write)) \
         Curl_trc_write(data, __VA_ARGS__); } while(0)
#define CURL_TRC_READ(data, ......
```

[↑ Back to docs](curl_trc_h_docs.md)

### `callbacks`

```
/**
 * Output a failure message on registered callbacks for transfer.
 */
```

[↑ Back to docs](curl_trc_h_docs.md)

### `called`

```
/**
 * Configure tracing. May be called several times during global
 * initialization. Later calls may not take effect.
```

[↑ Back to docs](curl_trc_h_docs.md)

### `calls`

```
 * Configure tracing. May be called several times during global
 * initialization. Later calls may not take effect.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `case`

```
 *   E.g. 'http/2,ssl'. Unknown names are ignored. Names are compared
 *   case-insensitive.
 * - component 'all' applies to all known log components
```

[↑ Back to docs](curl_trc_h_docs.md)

### `cft`

```
            (Curl_trc_is_verbose(data) && \
             (cf) && (cf)->cft->log_level >= CURL_LOG_LVL_INFO)
#define Curl_trc_ft_is_verbose(data, ft) \
```

[↑ Back to docs](curl_trc_h_docs.md)

### `char`

```
 */
CURLcode Curl_trc_opt(const char *config);

```

[↑ Back to docs](curl_trc_h_docs.md)

### `comma`

```
 * Configuration format supported:
 * - comma-separated list of component names to enable logging on.
 *   E.g. 'http/2,ssl'. Unknown names are ignore...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `compared`

```
 * - comma-separated list of component names to enable logging on.
 *   E.g. 'http/2,ssl'. Unknown names are ignored. Names are compared
 *   case-ins...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `compiled`

```
#else /* defined(CURL_DISABLE_VERBOSE_STRINGS) */
/* All informational messages are not compiled in for size savings */

```

[↑ Back to docs](curl_trc_h_docs.md)

### `component`

```
 * Configuration format supported:
 * - comma-separated list of component names to enable logging on.
 *   E.g. 'http/2,ssl'. Unknown names are ignore...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `components`

```
 *   case-insensitive.
 * - component 'all' applies to all known log components
 * - prefixing a component with '+' or '-' will en-/disable logging fo...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `config`

```
 *
 * @param config configuration string
 */
```

[↑ Back to docs](curl_trc_h_docs.md)

### `configuration`

```
 *
 * @param config configuration string
 */
```

[↑ Back to docs](curl_trc_h_docs.md)

### `connection`

```
 * Output an informational message when both transfer's verbose logging
 * and connection filters verbose logging are enabled.
 */
```

[↑ Back to docs](curl_trc_h_docs.md)

### `const`

```
 */
CURLcode Curl_trc_opt(const char *config);

```

[↑ Back to docs](curl_trc_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `curl_infotype`

```
/* the function used to output verbose information */
void Curl_debug(struct Curl_easy *data, curl_infotype type,
                char *ptr, size_t si...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `curl_trc_feat`

```

struct curl_trc_feat {
  const char *name;
```

[↑ Back to docs](curl_trc_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `data`

```
/* the function used to output verbose information */
void Curl_debug(struct Curl_easy *data, curl_infotype type,
                char *ptr, size_t si...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_TRC_H
#define HEADER_CURL_TRC_H
/***************************************************************************
```

[↑ Back to docs](curl_trc_h_docs.md)

### `defined`

```

#if defined(__STDC_VERSION__) && __STDC_VERSION__ >= 199901L
#define CURL_HAVE_C99
```

[↑ Back to docs](curl_trc_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_trc_h_docs.md)

### `disable`

```
 * - component 'all' applies to all known log components
 * - prefixing a component with '+' or '-' will en-/disable logging for
 *   that component
```

[↑ Back to docs](curl_trc_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_trc_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_trc_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `during`

```
/**
 * Configure tracing. May be called several times during global
 * initialization. Later calls may not take effect.
```

[↑ Back to docs](curl_trc_h_docs.md)


## E

### `Example`

```
 *   that component
 * Example: 'all,-ssl' would enable logging for all components but the
 * SSL filters.
```

[↑ Back to docs](curl_trc_h_docs.md)

### `effect`

```
 * Configure tracing. May be called several times during global
 * initialization. Later calls may not take effect.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `else`

```

#else /* CURL_HAVE_C99 */

```

[↑ Back to docs](curl_trc_h_docs.md)

### `enable`

```
 * Configuration format supported:
 * - comma-separated list of component names to enable logging on.
 *   E.g. 'http/2,ssl'. Unknown names are ignore...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `enabled`

```
#ifndef CURL_DISABLE_VERBOSE_STRINGS
/* informational messages enabled */

```

[↑ Back to docs](curl_trc_h_docs.md)

### `endif`

```
#define CURL_HAVE_C99
#endif

```

[↑ Back to docs](curl_trc_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `extern`

```
};
extern struct curl_trc_feat Curl_trc_feat_read;
extern struct curl_trc_feat Curl_trc_feat_write;
```

[↑ Back to docs](curl_trc_h_docs.md)


## F

### `FALSE`

```

#define Curl_trc_is_verbose(d)        (FALSE)
#define Curl_trc_cf_is_verbose(x,y)   (FALSE)
```

[↑ Back to docs](curl_trc_h_docs.md)

### `failf`

```
 */
void Curl_failf(struct Curl_easy *data,
                const char *fmt, ...) CURL_PRINTF(2, 3);
```

[↑ Back to docs](curl_trc_h_docs.md)

### `failure`

```
/**
 * Init logging, return != 0 on failure.
 */
```

[↑ Back to docs](curl_trc_h_docs.md)

### `feat`

```
#define CURL_TRC_WRITE(data, ...) \
  do { if(Curl_trc_ft_is_verbose(data, &Curl_trc_feat_write)) \
         Curl_trc_write(data, __VA_ARGS__); } whil...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_trc_h_docs.md)

### `filters`

```
 * Example: 'all,-ssl' would enable logging for all components but the
 * SSL filters.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `fmt`

```
void Curl_failf(struct Curl_easy *data,
                const char *fmt, ...) CURL_PRINTF(2, 3);

```

[↑ Back to docs](curl_trc_h_docs.md)

### `for`

```
 *
 * Configuration format supported:
 * - comma-separated list of component names to enable logging on.
```

[↑ Back to docs](curl_trc_h_docs.md)

### `format`

```
 *
 * Configuration format supported:
 * - comma-separated list of component names to enable logging on.
```

[↑ Back to docs](curl_trc_h_docs.md)

### `function`

```

/* the function used to output verbose information */
void Curl_debug(struct Curl_easy *data, curl_infotype type,
```

[↑ Back to docs](curl_trc_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)


## G

### `global`

```
/**
 * Configure tracing. May be called several times during global
 * initialization. Later calls may not take effect.
```

[↑ Back to docs](curl_trc_h_docs.md)


## H

### `HEADER_CURL_TRC_H`

```
#ifndef HEADER_CURL_TRC_H
#define HEADER_CURL_TRC_H
```

[↑ Back to docs](curl_trc_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `Init`

```
/**
 * Init logging, return != 0 on failure.
 */
```

[↑ Back to docs](curl_trc_h_docs.md)

### `ifdef`

```

#ifdef CURL_HAVE_C99
#define infof(data, ...) \
```

[↑ Back to docs](curl_trc_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_TRC_H
#define HEADER_CURL_TRC_H
```

[↑ Back to docs](curl_trc_h_docs.md)

### `ignored`

```
 * - comma-separated list of component names to enable logging on.
 *   E.g. 'http/2,ssl'. Unknown names are ignored. Names are compared
 *   case-ins...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `infof`

```
#ifdef CURL_HAVE_C99
#define infof(data, ...) \
  do { if(Curl_trc_is_verbose(data)) \
```

[↑ Back to docs](curl_trc_h_docs.md)

### `information`

```

/* the function used to output verbose information */
void Curl_debug(struct Curl_easy *data, curl_infotype type,
```

[↑ Back to docs](curl_trc_h_docs.md)

### `informational`

```
#ifndef CURL_DISABLE_VERBOSE_STRINGS
/* informational messages enabled */

```

[↑ Back to docs](curl_trc_h_docs.md)

### `initialization`

```
 * Configure tracing. May be called several times during global
 * initialization. Later calls may not take effect.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `insensitive`

```
 *   E.g. 'http/2,ssl'. Unknown names are ignored. Names are compared
 *   case-insensitive.
 * - component 'all' applies to all known log components
```

[↑ Back to docs](curl_trc_h_docs.md)

### `int`

```
  const char *name;
  int log_level;
};
```

[↑ Back to docs](curl_trc_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `known`

```
 * - comma-separated list of component names to enable logging on.
 *   E.g. 'http/2,ssl'. Unknown names are ignored. Names are compared
 *   case-ins...
```

[↑ Back to docs](curl_trc_h_docs.md)


## L

### `Later`

```
 * Configure tracing. May be called several times during global
 * initialization. Later calls may not take effect.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_trc_h_docs.md)

### `list`

```
 * Configuration format supported:
 * - comma-separated list of component names to enable logging on.
 *   E.g. 'http/2,ssl'. Unknown names are ignore...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `log`

```
/**
 * Init logging, return != 0 on failure.
 */
```

[↑ Back to docs](curl_trc_h_docs.md)

### `log_level`

```
  const char *name;
  int log_level;
};
```

[↑ Back to docs](curl_trc_h_docs.md)

### `logging`

```
/**
 * Init logging, return != 0 on failure.
 */
```

[↑ Back to docs](curl_trc_h_docs.md)


## M

### `May`

```
/**
 * Configure tracing. May be called several times during global
 * initialization. Later calls may not take effect.
```

[↑ Back to docs](curl_trc_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_trc_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_trc_h_docs.md)

### `message`

```
/**
 * Output a failure message on registered callbacks for transfer.
 */
```

[↑ Back to docs](curl_trc_h_docs.md)

### `messages`

```
#ifndef CURL_DISABLE_VERBOSE_STRINGS
/* informational messages enabled */

```

[↑ Back to docs](curl_trc_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_trc_h_docs.md)


## N

### `Names`

```
 * - comma-separated list of component names to enable logging on.
 *   E.g. 'http/2,ssl'. Unknown names are ignored. Names are compared
 *   case-ins...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `name`

```
 * Configuration format supported:
 * - comma-separated list of component names to enable logging on.
 *   E.g. 'http/2,ssl'. Unknown names are ignore...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `names`

```
 * Configuration format supported:
 * - comma-separated list of component names to enable logging on.
 *   E.g. 'http/2,ssl'. Unknown names are ignore...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `not`

```
 * Configure tracing. May be called several times during global
 * initialization. Later calls may not take effect.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)


## O

### `Output`

```
/**
 * Output a failure message on registered callbacks for transfer.
 */
```

[↑ Back to docs](curl_trc_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_trc_h_docs.md)

### `output`

```

/* the function used to output verbose information */
void Curl_debug(struct Curl_easy *data, curl_infotype type,
```

[↑ Back to docs](curl_trc_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `param`

```
 *
 * @param config configuration string
 */
```

[↑ Back to docs](curl_trc_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `prefixing`

```
 * - component 'all' applies to all known log components
 * - prefixing a component with '+' or '-' will en-/disable logging for
 *   that component
```

[↑ Back to docs](curl_trc_h_docs.md)

### `ptr`

```
void Curl_debug(struct Curl_easy *data, curl_infotype type,
                char *ptr, size_t size);

```

[↑ Back to docs](curl_trc_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_trc_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `registered`

```
/**
 * Output a failure message on registered callbacks for transfer.
 */
```

[↑ Back to docs](curl_trc_h_docs.md)

### `return`

```
/**
 * Init logging, return != 0 on failure.
 */
```

[↑ Back to docs](curl_trc_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `SSL`

```
 * Example: 'all,-ssl' would enable logging for all components but the
 * SSL filters.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `savings`

```
#else /* defined(CURL_DISABLE_VERBOSE_STRINGS) */
/* All informational messages are not compiled in for size savings */

```

[↑ Back to docs](curl_trc_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_trc_h_docs.md)

### `separated`

```
 * Configuration format supported:
 * - comma-separated list of component names to enable logging on.
 *   E.g. 'http/2,ssl'. Unknown names are ignore...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `set`

```
#define Curl_trc_is_verbose(data) \
            ((data) && (data)->set.verbose && \
            (!(data)->state.feat || \
```

[↑ Back to docs](curl_trc_h_docs.md)

### `several`

```
/**
 * Configure tracing. May be called several times during global
 * initialization. Later calls may not take effect.
```

[↑ Back to docs](curl_trc_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `size`

```
void Curl_debug(struct Curl_easy *data, curl_infotype type,
                char *ptr, size_t size);

```

[↑ Back to docs](curl_trc_h_docs.md)

### `size_t`

```
void Curl_debug(struct Curl_easy *data, curl_infotype type,
                char *ptr, size_t size);

```

[↑ Back to docs](curl_trc_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_trc_h_docs.md)

### `ssl`

```
 * - comma-separated list of component names to enable logging on.
 *   E.g. 'http/2,ssl'. Unknown names are ignored. Names are compared
 *   case-ins...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `state`

```
            ((data) && (data)->set.verbose && \
            (!(data)->state.feat || \
             ((data)->state.feat->log_level >= CURL_LOG_LVL_INFO...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `static`

```

static void Curl_infof(struct Curl_easy *data, const char *fmt, ...)
{
```

[↑ Back to docs](curl_trc_h_docs.md)

### `string`

```
 *
 * @param config configuration string
 */
```

[↑ Back to docs](curl_trc_h_docs.md)

### `struct`

```

struct Curl_easy;
struct Curl_cfilter;
```

[↑ Back to docs](curl_trc_h_docs.md)

### `supported`

```
 *
 * Configuration format supported:
 * - comma-separated list of component names to enable logging on.
```

[↑ Back to docs](curl_trc_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_trc_h_docs.md)

### `take`

```
 * Configure tracing. May be called several times during global
 * initialization. Later calls may not take effect.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `that`

```
 * - prefixing a component with '+' or '-' will en-/disable logging for
 *   that component
 * Example: 'all,-ssl' would enable logging for all compon...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_trc_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `times`

```
/**
 * Configure tracing. May be called several times during global
 * initialization. Later calls may not take effect.
```

[↑ Back to docs](curl_trc_h_docs.md)

### `tracing`

```
/**
 * Configure tracing. May be called several times during global
 * initialization. Later calls may not take effect.
```

[↑ Back to docs](curl_trc_h_docs.md)

### `transfer`

```
/**
 * Output a failure message on registered callbacks for transfer.
 */
```

[↑ Back to docs](curl_trc_h_docs.md)

### `type`

```
/* the function used to output verbose information */
void Curl_debug(struct Curl_easy *data, curl_infotype type,
                char *ptr, size_t si...
```

[↑ Back to docs](curl_trc_h_docs.md)


## U

### `Unknown`

```
 * - comma-separated list of component names to enable logging on.
 *   E.g. 'http/2,ssl'. Unknown names are ignored. Names are compared
 *   case-ins...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_trc_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_trc_h_docs.md)

### `used`

```

/* the function used to output verbose information */
void Curl_debug(struct Curl_easy *data, curl_infotype type,
```

[↑ Back to docs](curl_trc_h_docs.md)


## V

### `verbose`

```

/* the function used to output verbose information */
void Curl_debug(struct Curl_easy *data, curl_infotype type,
```

[↑ Back to docs](curl_trc_h_docs.md)

### `void`

```
 */
CURLcode Curl_trc_init(void);

```

[↑ Back to docs](curl_trc_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_trc_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_trc_h_docs.md)

### `when`

```
/**
 * Output an informational message when transfer's verbose logging is enabled.
 */
```

[↑ Back to docs](curl_trc_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_trc_h_docs.md)

### `while`

```
  do { if(Curl_trc_is_verbose(data)) \
         Curl_infof(data, __VA_ARGS__); } while(0)
#define CURL_TRC_CF(data, cf, ...) \
```

[↑ Back to docs](curl_trc_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_trc_h_docs.md)

### `will`

```
 * - component 'all' applies to all known log components
 * - prefixing a component with '+' or '-' will en-/disable logging for
 *   that component
```

[↑ Back to docs](curl_trc_h_docs.md)

### `with`

```
 * - component 'all' applies to all known log components
 * - prefixing a component with '+' or '-' will en-/disable logging for
 *   that component
```

[↑ Back to docs](curl_trc_h_docs.md)

### `would`

```
 *   that component
 * Example: 'all,-ssl' would enable logging for all components but the
 * SSL filters.
```

[↑ Back to docs](curl_trc_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_trc_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_trc_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
