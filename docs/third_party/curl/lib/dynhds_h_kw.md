# Keywords Index: dynhds.h

**Source:** `third_party/curl/lib/dynhds.h`
**Total Keywords:** 226

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dynhds_h_docs.md)

### `Add`

```
/**
 * Add a header, name + value, to `dynhds` at the end. Does *not*
 * check for duplicate names.
```

[↑ Back to docs](dynhds_h_docs.md)

### `Allow`

```
 * Init for use on first time or after a reset.
 * Allow `max_entries` headers to be added, 0 for unlimited.
 * Allow size of all name and values adde...
```

[↑ Back to docs](dynhds_h_docs.md)

### `Any`

```
 * Add a single header from an HTTP/1.1 formatted line at the end. Line
 * may contain a delimiting \r\n or just \n. Any characters after
 * that will...
```

[↑ Back to docs](dynhds_h_docs.md)

### `added`

```
 * Init for use on first time or after a reset.
 * Allow `max_entries` headers to be added, 0 for unlimited.
 * Allow size of all name and values adde...
```

[↑ Back to docs](dynhds_h_docs.md)

### `after`

```
/**
 * Init for use on first time or after a reset.
 * Allow `max_entries` headers to be added, 0 for unlimited.
```

[↑ Back to docs](dynhds_h_docs.md)

### `all`

```
  size_t hds_len;   /* number of entries in hds */
  size_t hds_allc;  /* size of hds allocation */
  size_t max_entries;   /* size limit number of en...
```

[↑ Back to docs](dynhds_h_docs.md)

### `allocation`

```
  size_t hds_len;   /* number of entries in hds */
  size_t hds_allc;  /* size of hds allocation */
  size_t max_entries;   /* size limit number of en...
```

[↑ Back to docs](dynhds_h_docs.md)

### `allocations`

```
/**
 * Reset `dyndns` to the initial init state. May keep allocations
 * around.
```

[↑ Back to docs](dynhds_h_docs.md)

### `already`

```
 * Set the options to use, replacing any existing ones.
 * This will not have an effect on already existing headers.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynhds_h_docs.md)

### `always`

```
 * A single header entry.
 * `name` and `value` are non-NULL and always NUL terminated.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynhds_h_docs.md)

### `any`

```
/**
 * Set the options to use, replacing any existing ones.
 * This will not have an effect on already existing headers.
```

[↑ Back to docs](dynhds_h_docs.md)

### `appears`

```
/**
 * Return how often the given name appears in `dynhds`.
 * Names are case-insensitive.
```

[↑ Back to docs](dynhds_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynhds_h_docs.md)

### `around`

```
 * Reset `dyndns` to the initial init state. May keep allocations
 * around.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynhds_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dynhds_h_docs.md)

### `bool`

```
 */
bool Curl_dynhds_contains(struct dynhds *dynhds,
                          const char *name, size_t namelen);
```

[↑ Back to docs](dynhds_h_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynhds_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynhds_h_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_dynhds_set(struct dynhds *dynhds,
                         const char *name, size_t namelen,
```

[↑ Back to docs](dynhds_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dynhds_h_docs.md)

### `Curl_dynhds_add`

```
 */
CURLcode Curl_dynhds_add(struct dynhds *dynhds,
                         const char *name, size_t namelen,
```

[↑ Back to docs](dynhds_h_docs.md)

### `Curl_dynhds_cadd`

```
 */
CURLcode Curl_dynhds_cadd(struct dynhds *dynhds,
                          const char *name, const char *value);
```

[↑ Back to docs](dynhds_h_docs.md)

### `Curl_dynhds_ccontains`

```
                          const char *name, size_t namelen);
bool Curl_dynhds_ccontains(struct dynhds *dynhds, const char *name);

```

[↑ Back to docs](dynhds_h_docs.md)

### `Curl_dynhds_ccount_name`

```
 */
size_t Curl_dynhds_ccount_name(struct dynhds *dynhds, const char *name);

```

[↑ Back to docs](dynhds_h_docs.md)

### `Curl_dynhds_cget`

```
                                     const char *name, size_t namelen);
struct dynhds_entry *Curl_dynhds_cget(struct dynhds *dynhds, const char *name)...
```

[↑ Back to docs](dynhds_h_docs.md)

### `Curl_dynhds_contains`

```
 */
bool Curl_dynhds_contains(struct dynhds *dynhds,
                          const char *name, size_t namelen);
```

[↑ Back to docs](dynhds_h_docs.md)

### `Curl_dynhds_count`

```
 */
size_t Curl_dynhds_count(struct dynhds *dynhds);

```

[↑ Back to docs](dynhds_h_docs.md)

### `Curl_dynhds_count_name`

```
 */
size_t Curl_dynhds_count_name(struct dynhds *dynhds,
                              const char *name, size_t namelen);
```

[↑ Back to docs](dynhds_h_docs.md)

### `Curl_dynhds_cremove`

```
                          const char *name, size_t namelen);
size_t Curl_dynhds_cremove(struct dynhds *dynhds, const char *name);

```

[↑ Back to docs](dynhds_h_docs.md)

### `Curl_dynhds_cset`

```

CURLcode Curl_dynhds_cset(struct dynhds *dynhds,
                          const char *name, const char *value);
```

[↑ Back to docs](dynhds_h_docs.md)

### `Curl_dynhds_free`

```
 */
void Curl_dynhds_free(struct dynhds *dynhds);

```

[↑ Back to docs](dynhds_h_docs.md)

### `Curl_dynhds_get`

```
 */
struct dynhds_entry *Curl_dynhds_getn(struct dynhds *dynhds, size_t n);

```

[↑ Back to docs](dynhds_h_docs.md)

### `Curl_dynhds_getn`

```
 */
struct dynhds_entry *Curl_dynhds_getn(struct dynhds *dynhds, size_t n);

```

[↑ Back to docs](dynhds_h_docs.md)

### `Curl_dynhds_h1_add_line`

```
 */
CURLcode Curl_dynhds_h1_add_line(struct dynhds *dynhds,
                                 const char *line, size_t line_len);
```

[↑ Back to docs](dynhds_h_docs.md)

### `Curl_dynhds_h1_cadd_line`

```
 */
CURLcode Curl_dynhds_h1_cadd_line(struct dynhds *dynhds, const char *line);

```

[↑ Back to docs](dynhds_h_docs.md)

### `Curl_dynhds_h1_dprint`

```
 */
CURLcode Curl_dynhds_h1_dprint(struct dynhds *dynhds, struct dynbuf *dbuf);

```

[↑ Back to docs](dynhds_h_docs.md)

### `Curl_dynhds_init`

```
 */
void Curl_dynhds_init(struct dynhds *dynhds, size_t max_entries,
                      size_t max_strs_size);
```

[↑ Back to docs](dynhds_h_docs.md)

### `Curl_dynhds_remove`

```
 */
size_t Curl_dynhds_remove(struct dynhds *dynhds,
                          const char *name, size_t namelen);
```

[↑ Back to docs](dynhds_h_docs.md)

### `Curl_dynhds_reset`

```
 */
void Curl_dynhds_reset(struct dynhds *dynhds);

```

[↑ Back to docs](dynhds_h_docs.md)

### `Curl_dynhds_set`

```
 */
void Curl_dynhds_set_opts(struct dynhds *dynhds, int opts);

```

[↑ Back to docs](dynhds_h_docs.md)

### `Curl_dynhds_set_opts`

```
 */
void Curl_dynhds_set_opts(struct dynhds *dynhds, int opts);

```

[↑ Back to docs](dynhds_h_docs.md)

### `Curl_dynhds_to_nva`

```

nghttp2_nv *Curl_dynhds_to_nva(struct dynhds *dynhds, size_t *pcount);

```

[↑ Back to docs](dynhds_h_docs.md)

### `case`

```
 * Return how often the given name appears in `dynhds`.
 * Names are case-insensitive.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `char`

```
struct dynhds_entry {
  char *name;
  char *value;
```

[↑ Back to docs](dynhds_h_docs.md)

### `characters`

```
 * Add a single header from an HTTP/1.1 formatted line at the end. Line
 * may contain a delimiting \r\n or just \n. Any characters after
 * that will...
```

[↑ Back to docs](dynhds_h_docs.md)

### `check`

```
 * Add a header, name + value, to `dynhds` at the end. Does *not*
 * check for duplicate names.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `const`

```
struct dynhds_entry *Curl_dynhds_get(struct dynhds *dynhds,
                                     const char *name, size_t namelen);
struct dynhds_entr...
```

[↑ Back to docs](dynhds_h_docs.md)

### `contain`

```
 */
bool Curl_dynhds_contains(struct dynhds *dynhds,
                          const char *name, size_t namelen);
```

[↑ Back to docs](dynhds_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dynhds_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynhds_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynhds_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynhds_h_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](dynhds_h_docs.md)


## D

### `DYNHDS_OPT_LOWERCASE`

```
#define DYNHDS_OPT_NONE          (0)
#define DYNHDS_OPT_LOWERCASE     (1 << 0)

```

[↑ Back to docs](dynhds_h_docs.md)

### `DYNHDS_OPT_NONE`

```

#define DYNHDS_OPT_NONE          (0)
#define DYNHDS_OPT_LOWERCASE     (1 << 0)
```

[↑ Back to docs](dynhds_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dynhds_h_docs.md)

### `Does`

```
/**
 * Add a header, name + value, to `dynhds` at the end. Does *not*
 * check for duplicate names.
```

[↑ Back to docs](dynhds_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dynhds_h_docs.md)

### `data`

```
/**
 * Frees all data held in `dynhds`, but not the struct itself.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `dbuf`

```
 */
CURLcode Curl_dynhds_h1_dprint(struct dynhds *dynhds, struct dynbuf *dbuf);

```

[↑ Back to docs](dynhds_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_DYNHDS_H
#define HEADER_CURL_DYNHDS_H
/***************************************************************************
```

[↑ Back to docs](dynhds_h_docs.md)

### `delimiting`

```
 * Add a single header from an HTTP/1.1 formatted line at the end. Line
 * may contain a delimiting \r\n or just \n. Any characters after
 * that will...
```

[↑ Back to docs](dynhds_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynhds_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynhds_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dynhds_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynhds_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynhds_h_docs.md)

### `does`

```
/**
 * Return the n-th header entry or NULL if it does not exist.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `duplicate`

```
 * Add a header, name + value, to `dynhds` at the end. Does *not*
 * check for duplicate names.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `dynbuf`

```
#include <curl/curl.h>
#include "dynbuf.h"

```

[↑ Back to docs](dynhds_h_docs.md)

### `dyndns`

```
/**
 * Reset `dyndns` to the initial init state. May keep allocations
 * around.
```

[↑ Back to docs](dynhds_h_docs.md)

### `dynhds`

```
 */
struct dynhds_entry {
  char *name;
```

[↑ Back to docs](dynhds_h_docs.md)

### `dynhds_entry`

```
 */
struct dynhds_entry {
  char *name;
```

[↑ Back to docs](dynhds_h_docs.md)


## E

### `effect`

```
 * Set the options to use, replacing any existing ones.
 * This will not have an effect on already existing headers.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dynhds_h_docs.md)

### `empty`

```
 * Add the headers to the given `dynbuf` in HTTP/1.1 format with
 * cr+lf line endings. Will NOT output a last empty line.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `end`

```
 * Set the give header name and value, replacing any entries with
 * the same name. The header is added at the end of all (remaining)
 * entries.
```

[↑ Back to docs](dynhds_h_docs.md)

### `endif`

```
                         const char *value, size_t valuelen);
#endif

```

[↑ Back to docs](dynhds_h_docs.md)

### `endings`

```
 * Add the headers to the given `dynbuf` in HTTP/1.1 format with
 * cr+lf line endings. Will NOT output a last empty line.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `entries`

```
  struct dynhds_entry **hds;
  size_t hds_len;   /* number of entries in hds */
  size_t hds_allc;  /* size of hds allocation */
```

[↑ Back to docs](dynhds_h_docs.md)

### `entry`

```
/**
 * A single header entry.
 * `name` and `value` are non-NULL and always NUL terminated.
```

[↑ Back to docs](dynhds_h_docs.md)

### `exceed`

```
 * Allow `max_entries` headers to be added, 0 for unlimited.
 * Allow size of all name and values added to not exceed `max_strs_size``
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `exist`

```
/**
 * Set the options to use, replacing any existing ones.
 * This will not have an effect on already existing headers.
```

[↑ Back to docs](dynhds_h_docs.md)

### `existing`

```
/**
 * Set the options to use, replacing any existing ones.
 * This will not have an effect on already existing headers.
```

[↑ Back to docs](dynhds_h_docs.md)

### `exists`

```
/**
 * Return the 1st header entry of the name or NULL if none exists.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dynhds_h_docs.md)


## F

### `Frees`

```
/**
 * Frees all data held in `dynhds`, but not the struct itself.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynhds_h_docs.md)

### `first`

```
/**
 * Init for use on first time or after a reset.
 * Allow `max_entries` headers to be added, 0 for unlimited.
```

[↑ Back to docs](dynhds_h_docs.md)

### `for`

```
/**
 * Init for use on first time or after a reset.
 * Allow `max_entries` headers to be added, 0 for unlimited.
```

[↑ Back to docs](dynhds_h_docs.md)

### `format`

```
/**
 * Add a single header from an HTTP/1.1 formatted line at the end. Line
 * may contain a delimiting \r\n or just \n. Any characters after
```

[↑ Back to docs](dynhds_h_docs.md)

### `formatted`

```
/**
 * Add a single header from an HTTP/1.1 formatted line at the end. Line
 * may contain a delimiting \r\n or just \n. Any characters after
```

[↑ Back to docs](dynhds_h_docs.md)

### `from`

```
/**
 * Add a single header from an HTTP/1.1 formatted line at the end. Line
 * may contain a delimiting \r\n or just \n. Any characters after
```

[↑ Back to docs](dynhds_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](dynhds_h_docs.md)


## G

### `give`

```
/**
 * Return TRUE iff one or more headers with the given name exist.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `given`

```
/**
 * Return TRUE iff one or more headers with the given name exist.
 */
```

[↑ Back to docs](dynhds_h_docs.md)


## H

### `HEADER_CURL_DYNHDS_H`

```
#ifndef HEADER_CURL_DYNHDS_H
#define HEADER_CURL_DYNHDS_H
```

[↑ Back to docs](dynhds_h_docs.md)

### `HTTP`

```
/**
 * Add a single header from an HTTP/1.1 formatted line at the end. Line
 * may contain a delimiting \r\n or just \n. Any characters after
```

[↑ Back to docs](dynhds_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynhds_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dynhds_h_docs.md)

### `hds`

```
 */
struct dynhds_entry {
  char *name;
```

[↑ Back to docs](dynhds_h_docs.md)

### `hds_allc`

```
  size_t hds_len;   /* number of entries in hds */
  size_t hds_allc;  /* size of hds allocation */
  size_t max_entries;   /* size limit number of en...
```

[↑ Back to docs](dynhds_h_docs.md)

### `hds_len`

```
  struct dynhds_entry **hds;
  size_t hds_len;   /* number of entries in hds */
  size_t hds_allc;  /* size of hds allocation */
```

[↑ Back to docs](dynhds_h_docs.md)

### `header`

```
/**
 * A single header entry.
 * `name` and `value` are non-NULL and always NUL terminated.
```

[↑ Back to docs](dynhds_h_docs.md)

### `headers`

```
 * Init for use on first time or after a reset.
 * Allow `max_entries` headers to be added, 0 for unlimited.
 * Allow size of all name and values adde...
```

[↑ Back to docs](dynhds_h_docs.md)

### `held`

```
/**
 * Frees all data held in `dynhds`, but not the struct itself.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `how`

```
/**
 * Return how often the given name appears in `dynhds`.
 * Names are case-insensitive.
```

[↑ Back to docs](dynhds_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynhds_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynhds_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](dynhds_h_docs.md)

### `Init`

```
/**
 * Init for use on first time or after a reset.
 * Allow `max_entries` headers to be added, 0 for unlimited.
```

[↑ Back to docs](dynhds_h_docs.md)

### `ifdef`

```

#ifdef UNITTESTS
/* used by unit2602.c */
```

[↑ Back to docs](dynhds_h_docs.md)

### `iff`

```
/**
 * Return TRUE iff one or more headers with the given name exist.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_DYNHDS_H
#define HEADER_CURL_DYNHDS_H
```

[↑ Back to docs](dynhds_h_docs.md)

### `ignored`

```
 * may contain a delimiting \r\n or just \n. Any characters after
 * that will be ignored.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dynhds_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](dynhds_h_docs.md)

### `init`

```
 */
void Curl_dynhds_init(struct dynhds *dynhds, size_t max_entries,
                      size_t max_strs_size);
```

[↑ Back to docs](dynhds_h_docs.md)

### `initial`

```
/**
 * Reset `dyndns` to the initial init state. May keep allocations
 * around.
```

[↑ Back to docs](dynhds_h_docs.md)

### `insensitive`

```
 * Return how often the given name appears in `dynhds`.
 * Names are case-insensitive.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `int`

```
  size_t max_strs_size; /* max length of all strings */
  int opts;
};
```

[↑ Back to docs](dynhds_h_docs.md)

### `itself`

```
/**
 * Frees all data held in `dynhds`, but not the struct itself.
 */
```

[↑ Back to docs](dynhds_h_docs.md)


## J

### `just`

```
 * Add a single header from an HTTP/1.1 formatted line at the end. Line
 * may contain a delimiting \r\n or just \n. Any characters after
 * that will...
```

[↑ Back to docs](dynhds_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dynhds_h_docs.md)

### `keep`

```
/**
 * Reset `dyndns` to the initial init state. May keep allocations
 * around.
```

[↑ Back to docs](dynhds_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](dynhds_h_docs.md)

### `Line`

```
/**
 * Add a single header from an HTTP/1.1 formatted line at the end. Line
 * may contain a delimiting \r\n or just \n. Any characters after
```

[↑ Back to docs](dynhds_h_docs.md)

### `last`

```
 * Add the headers to the given `dynbuf` in HTTP/1.1 format with
 * cr+lf line endings. Will NOT output a last empty line.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `length`

```
  size_t max_entries;   /* size limit number of entries */
  size_t strs_len; /* length of all strings */
  size_t max_strs_size; /* max length of all...
```

[↑ Back to docs](dynhds_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynhds_h_docs.md)

### `limit`

```
  size_t hds_allc;  /* size of hds allocation */
  size_t max_entries;   /* size limit number of entries */
  size_t strs_len; /* length of all string...
```

[↑ Back to docs](dynhds_h_docs.md)

### `line`

```
/**
 * Add a single header from an HTTP/1.1 formatted line at the end. Line
 * may contain a delimiting \r\n or just \n. Any characters after
```

[↑ Back to docs](dynhds_h_docs.md)

### `line_len`

```
CURLcode Curl_dynhds_h1_add_line(struct dynhds *dynhds,
                                 const char *line, size_t line_len);

```

[↑ Back to docs](dynhds_h_docs.md)


## M

### `May`

```
/**
 * Reset `dyndns` to the initial init state. May keep allocations
 * around.
```

[↑ Back to docs](dynhds_h_docs.md)

### `max`

```
  size_t hds_allc;  /* size of hds allocation */
  size_t max_entries;   /* size limit number of entries */
  size_t strs_len; /* length of all string...
```

[↑ Back to docs](dynhds_h_docs.md)

### `max_entries`

```
  size_t hds_allc;  /* size of hds allocation */
  size_t max_entries;   /* size limit number of entries */
  size_t strs_len; /* length of all string...
```

[↑ Back to docs](dynhds_h_docs.md)

### `max_strs_size`

```
  size_t strs_len; /* length of all strings */
  size_t max_strs_size; /* max length of all strings */
  int opts;
```

[↑ Back to docs](dynhds_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynhds_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynhds_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynhds_h_docs.md)

### `more`

```
/**
 * Return TRUE iff one or more headers with the given name exist.
 */
```

[↑ Back to docs](dynhds_h_docs.md)


## N

### `NOT`

```
 * Add the headers to the given `dynbuf` in HTTP/1.1 format with
 * cr+lf line endings. Will NOT output a last empty line.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `NUL`

```
 * A single header entry.
 * `name` and `value` are non-NULL and always NUL terminated.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `NULL`

```
 * A single header entry.
 * `name` and `value` are non-NULL and always NUL terminated.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `Names`

```
 * Return how often the given name appears in `dynhds`.
 * Names are case-insensitive.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `name`

```
 * A single header entry.
 * `name` and `value` are non-NULL and always NUL terminated.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `namelen`

```
  char *value;
  size_t namelen;
  size_t valuelen;
```

[↑ Back to docs](dynhds_h_docs.md)

### `names`

```
 * Add a header, name + value, to `dynhds` at the end. Does *not*
 * check for duplicate names.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `nghttp2`

```
#include <stdint.h>
#include <nghttp2/nghttp2.h>

```

[↑ Back to docs](dynhds_h_docs.md)

### `nghttp2_nv`

```

nghttp2_nv *Curl_dynhds_to_nva(struct dynhds *dynhds, size_t *pcount);

```

[↑ Back to docs](dynhds_h_docs.md)

### `non`

```
 * A single header entry.
 * `name` and `value` are non-NULL and always NUL terminated.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `none`

```
/**
 * Return the 1st header entry of the name or NULL if none exists.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `not`

```
 * Allow `max_entries` headers to be added, 0 for unlimited.
 * Allow size of all name and values added to not exceed `max_strs_size``
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `number`

```
  struct dynhds_entry **hds;
  size_t hds_len;   /* number of entries in hds */
  size_t hds_allc;  /* size of hds allocation */
```

[↑ Back to docs](dynhds_h_docs.md)


## O

### `often`

```
/**
 * Return how often the given name appears in `dynhds`.
 * Names are case-insensitive.
```

[↑ Back to docs](dynhds_h_docs.md)

### `one`

```
/**
 * Set the options to use, replacing any existing ones.
 * This will not have an effect on already existing headers.
```

[↑ Back to docs](dynhds_h_docs.md)

### `ones`

```
/**
 * Set the options to use, replacing any existing ones.
 * This will not have an effect on already existing headers.
```

[↑ Back to docs](dynhds_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynhds_h_docs.md)

### `options`

```
/**
 * Set the options to use, replacing any existing ones.
 * This will not have an effect on already existing headers.
```

[↑ Back to docs](dynhds_h_docs.md)

### `opts`

```
  size_t max_strs_size; /* max length of all strings */
  int opts;
};
```

[↑ Back to docs](dynhds_h_docs.md)

### `output`

```
 * Add the headers to the given `dynbuf` in HTTP/1.1 format with
 * cr+lf line endings. Will NOT output a last empty line.
 */
```

[↑ Back to docs](dynhds_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](dynhds_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynhds_h_docs.md)

### `pcount`

```

nghttp2_nv *Curl_dynhds_to_nva(struct dynhds *dynhds, size_t *pcount);

```

[↑ Back to docs](dynhds_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dynhds_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dynhds_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynhds_h_docs.md)


## R

### `Remove`

```
/**
 * Remove all entries with the given name.
 * Returns number of entries removed.
```

[↑ Back to docs](dynhds_h_docs.md)

### `Reset`

```
/**
 * Reset `dyndns` to the initial init state. May keep allocations
 * around.
```

[↑ Back to docs](dynhds_h_docs.md)

### `Return`

```
/**
 * Return the number of header entries.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `Returns`

```
 * Remove all entries with the given name.
 * Returns number of entries removed.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynhds_h_docs.md)

### `remaining`

```
 * Set the give header name and value, replacing any entries with
 * the same name. The header is added at the end of all (remaining)
 * entries.
```

[↑ Back to docs](dynhds_h_docs.md)

### `removed`

```
 * Remove all entries with the given name.
 * Returns number of entries removed.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `replacing`

```
/**
 * Set the options to use, replacing any existing ones.
 * This will not have an effect on already existing headers.
```

[↑ Back to docs](dynhds_h_docs.md)

### `reset`

```
/**
 * Init for use on first time or after a reset.
 * Allow `max_entries` headers to be added, 0 for unlimited.
```

[↑ Back to docs](dynhds_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](dynhds_h_docs.md)

### `Set`

```
/**
 * Set the options to use, replacing any existing ones.
 * This will not have an effect on already existing headers.
```

[↑ Back to docs](dynhds_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dynhds_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dynhds_h_docs.md)

### `same`

```
 * Set the give header name and value, replacing any entries with
 * the same name. The header is added at the end of all (remaining)
 * entries.
```

[↑ Back to docs](dynhds_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynhds_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynhds_h_docs.md)

### `single`

```
/**
 * A single header entry.
 * `name` and `value` are non-NULL and always NUL terminated.
```

[↑ Back to docs](dynhds_h_docs.md)

### `size`

```
  char *value;
  size_t namelen;
  size_t valuelen;
```

[↑ Back to docs](dynhds_h_docs.md)

### `size_t`

```
  char *value;
  size_t namelen;
  size_t valuelen;
```

[↑ Back to docs](dynhds_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynhds_h_docs.md)

### `state`

```
/**
 * Reset `dyndns` to the initial init state. May keep allocations
 * around.
```

[↑ Back to docs](dynhds_h_docs.md)

### `stdint`

```

#include <stdint.h>
#include <nghttp2/nghttp2.h>
```

[↑ Back to docs](dynhds_h_docs.md)

### `string`

```
  size_t max_entries;   /* size limit number of entries */
  size_t strs_len; /* length of all strings */
  size_t max_strs_size; /* max length of all...
```

[↑ Back to docs](dynhds_h_docs.md)

### `strings`

```
  size_t max_entries;   /* size limit number of entries */
  size_t strs_len; /* length of all strings */
  size_t max_strs_size; /* max length of all...
```

[↑ Back to docs](dynhds_h_docs.md)

### `strs_len`

```
  size_t max_entries;   /* size limit number of entries */
  size_t strs_len; /* length of all strings */
  size_t max_strs_size; /* max length of all...
```

[↑ Back to docs](dynhds_h_docs.md)

### `struct`

```

struct dynbuf;

```

[↑ Back to docs](dynhds_h_docs.md)


## T

### `TRUE`

```
/**
 * Return TRUE iff one or more headers with the given name exist.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynhds_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynhds_h_docs.md)

### `terminated`

```
 * A single header entry.
 * `name` and `value` are non-NULL and always NUL terminated.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynhds_h_docs.md)

### `that`

```
 * may contain a delimiting \r\n or just \n. Any characters after
 * that will be ignored.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynhds_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynhds_h_docs.md)

### `time`

```
/**
 * Init for use on first time or after a reset.
 * Allow `max_entries` headers to be added, 0 for unlimited.
```

[↑ Back to docs](dynhds_h_docs.md)


## U

### `UNITTESTS`

```

#ifdef UNITTESTS
/* used by unit2602.c */
```

[↑ Back to docs](dynhds_h_docs.md)

### `USE_NGHTTP2`

```

#ifdef USE_NGHTTP2

```

[↑ Back to docs](dynhds_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](dynhds_h_docs.md)

### `unit2602`

```
#ifdef UNITTESTS
/* used by unit2602.c */

```

[↑ Back to docs](dynhds_h_docs.md)

### `unlimited`

```
 * Init for use on first time or after a reset.
 * Allow `max_entries` headers to be added, 0 for unlimited.
 * Allow size of all name and values adde...
```

[↑ Back to docs](dynhds_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynhds_h_docs.md)

### `used`

```
#ifdef UNITTESTS
/* used by unit2602.c */

```

[↑ Back to docs](dynhds_h_docs.md)


## V

### `value`

```
 * A single header entry.
 * `name` and `value` are non-NULL and always NUL terminated.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `valuelen`

```
  size_t namelen;
  size_t valuelen;
};
```

[↑ Back to docs](dynhds_h_docs.md)

### `values`

```
 * Allow `max_entries` headers to be added, 0 for unlimited.
 * Allow size of all name and values added to not exceed `max_strs_size``
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `void`

```
 */
void Curl_dynhds_init(struct dynhds *dynhds, size_t max_entries,
                      size_t max_strs_size);
```

[↑ Back to docs](dynhds_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dynhds_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dynhds_h_docs.md)

### `Will`

```
 * Add the headers to the given `dynbuf` in HTTP/1.1 format with
 * cr+lf line endings. Will NOT output a last empty line.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynhds_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dynhds_h_docs.md)

### `will`

```
 * Set the options to use, replacing any existing ones.
 * This will not have an effect on already existing headers.
 */
```

[↑ Back to docs](dynhds_h_docs.md)

### `with`

```
/**
 * Return TRUE iff one or more headers with the given name exist.
 */
```

[↑ Back to docs](dynhds_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynhds_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynhds_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
