# Keywords Index: tool_operate.h

**Source:** `third_party/curl/src/tool_operate.h`
**Total Keywords:** 187

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_operate_h_docs.md)

### `abort`

```
                     should get started (again) */
  bool abort; /* when doing parallel transfers and this is TRUE then a critical
                 er...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `aborted`

```
                 error (eg --fail-early) has occurred in another transfer and
                 this transfer will be aborted in the progress callback ...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `added`

```

  bool added; /* set TRUE when added to the multi handle */
  time_t startat; /* when doing parallel transfers, this is a retry transfer
```

[↑ Back to docs](tool_operate_h_docs.md)

### `again`

```
                     that has been set to sleep until this time before it
                     should get started (again) */
  bool abort; /* when doi...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `allocated`

```
  char *uploadfile;
  char *errorbuffer; /* allocated and assigned while this is used for a
                        transfer */
```

[↑ Back to docs](tool_operate_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_operate_h_docs.md)

### `amount`

```
  curl_off_t ulnow;
  curl_off_t uploadfilesize; /* expected total amount */
  curl_off_t uploadedsofar; /* amount delivered from the callback */
```

[↑ Back to docs](tool_operate_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_operate_h_docs.md)

### `another`

```
  bool abort; /* when doing parallel transfers and this is TRUE then a critical
                 error (eg --fail-early) has occurred in another trans...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_operate_h_docs.md)

### `argc`

```

CURLcode operate(struct GlobalConfig *config, int argc, argv_item_t argv[]);
void single_transfer_cleanup(struct OperationConfig *config);
```

[↑ Back to docs](tool_operate_h_docs.md)

### `argv`

```

CURLcode operate(struct GlobalConfig *config, int argc, argv_item_t argv[]);
void single_transfer_cleanup(struct OperationConfig *config);
```

[↑ Back to docs](tool_operate_h_docs.md)

### `argv_item_t`

```

CURLcode operate(struct GlobalConfig *config, int argc, argv_item_t argv[]);
void single_transfer_cleanup(struct OperationConfig *config);
```

[↑ Back to docs](tool_operate_h_docs.md)

### `assigned`

```
  char *uploadfile;
  char *errorbuffer; /* allocated and assigned while this is used for a
                        transfer */
```

[↑ Back to docs](tool_operate_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_operate_h_docs.md)


## B

### `bar`

```
  bool noprogress;
  struct ProgressData progressbar;
  struct OutStruct outs;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_operate_h_docs.md)

### `been`

```
  time_t startat; /* when doing parallel transfers, this is a retry transfer
                     that has been set to sleep until this time before it...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `before`

```
  time_t startat; /* when doing parallel transfers, this is a retry transfer
                     that has been set to sleep until this time before it...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `bool`

```
  char *outfile;
  bool infdopen; /* TRUE if infd needs closing */
  int infd;
```

[↑ Back to docs](tool_operate_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_operate_h_docs.md)

### `CURL`

```
#ifndef HEADER_CURL_TOOL_OPERATE_H
#define HEADER_CURL_TOOL_OPERATE_H
```

[↑ Back to docs](tool_operate_h_docs.md)

### `CURLcode`

```

CURLcode operate(struct GlobalConfig *config, int argc, argv_item_t argv[]);
void single_transfer_cleanup(struct OperationConfig *config);
```

[↑ Back to docs](tool_operate_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_operate_h_docs.md)

### `callback`

```
                 error (eg --fail-early) has occurred in another transfer and
                 this transfer will be aborted in the progress callback ...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `certinfo`

```
  struct OperationConfig *config; /* for this transfer */
  struct curl_certinfo *certinfo;
  CURL *curl;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `char`

```
  struct timeval retrystart;
  char *this_url;
  unsigned int urlnum; /* the index of the given URL */
```

[↑ Back to docs](tool_operate_h_docs.md)

### `closing`

```
  char *outfile;
  bool infdopen; /* TRUE if infd needs closing */
  int infd;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `config`

```
  struct per_transfer *prev;
  struct OperationConfig *config; /* for this transfer */
  struct curl_certinfo *certinfo;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_operate_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_operate_h_docs.md)

### `counts`

```
  long retry_sleep;
  long num_retries; /* counts the performed retries */
  struct timeval start; /* start of this transfer */
```

[↑ Back to docs](tool_operate_h_docs.md)

### `critical`

```
                     should get started (again) */
  bool abort; /* when doing parallel transfers and this is TRUE then a critical
                 er...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_operate_h_docs.md)

### `curl_certinfo`

```
  struct OperationConfig *config; /* for this transfer */
  struct curl_certinfo *certinfo;
  CURL *curl;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `curl_off_t`

```
  /* for parallel progress bar */
  curl_off_t dltotal;
  curl_off_t dlnow;
```

[↑ Back to docs](tool_operate_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_operate_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_operate_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_TOOL_OPERATE_H
#define HEADER_CURL_TOOL_OPERATE_H
/***************************************************************************
```

[↑ Back to docs](tool_operate_h_docs.md)

### `delivered`

```
  curl_off_t uploadfilesize; /* expected total amount */
  curl_off_t uploadedsofar; /* amount delivered from the callback */
  bool dltotal_added; /*...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_operate_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_operate_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_operate_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `dlnow`

```
  curl_off_t dltotal;
  curl_off_t dlnow;
  curl_off_t ultotal;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `dltotal`

```
  /* for parallel progress bar */
  curl_off_t dltotal;
  curl_off_t dlnow;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `dltotal_added`

```
  curl_off_t uploadedsofar; /* amount delivered from the callback */
  bool dltotal_added; /* if the total has been added from this */
  bool ultotal_...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_operate_h_docs.md)

### `doing`

```
  bool added; /* set TRUE when added to the multi handle */
  time_t startat; /* when doing parallel transfers, this is a retry transfer
             ...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `double`

```
struct per_transfer {
  /* double linked */
  struct per_transfer *next;
```

[↑ Back to docs](tool_operate_h_docs.md)


## E

### `early`

```
  bool abort; /* when doing parallel transfers and this is TRUE then a critical
                 error (eg --fail-early) has occurred in another trans...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_operate_h_docs.md)

### `endif`

```

#endif /* HEADER_CURL_TOOL_OPERATE_H */

```

[↑ Back to docs](tool_operate_h_docs.md)

### `error`

```
  bool abort; /* when doing parallel transfers and this is TRUE then a critical
                 error (eg --fail-early) has occurred in another trans...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `errorbuffer`

```
  char *uploadfile;
  char *errorbuffer; /* allocated and assigned while this is used for a
                        transfer */
```

[↑ Back to docs](tool_operate_h_docs.md)

### `etag_save`

```
  struct OutStruct heads;
  struct OutStruct etag_save;
  struct HdrCbData hdrcbdata;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `expected`

```
  curl_off_t ulnow;
  curl_off_t uploadfilesize; /* expected total amount */
  curl_off_t uploadedsofar; /* amount delivered from the callback */
```

[↑ Back to docs](tool_operate_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_operate_h_docs.md)

### `extern`

```

extern struct per_transfer *transfers; /* first node */

```

[↑ Back to docs](tool_operate_h_docs.md)


## F

### `fail`

```
  bool abort; /* when doing parallel transfers and this is TRUE then a critical
                 error (eg --fail-early) has occurred in another trans...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_operate_h_docs.md)

### `first`

```

extern struct per_transfer *transfers; /* first node */

```

[↑ Back to docs](tool_operate_h_docs.md)

### `for`

```
  struct per_transfer *prev;
  struct OperationConfig *config; /* for this transfer */
  struct curl_certinfo *certinfo;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `from`

```
  curl_off_t uploadfilesize; /* expected total amount */
  curl_off_t uploadedsofar; /* amount delivered from the callback */
  bool dltotal_added; /*...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_operate_h_docs.md)


## G

### `GlobalConfig`

```

CURLcode operate(struct GlobalConfig *config, int argc, argv_item_t argv[]);
void single_transfer_cleanup(struct OperationConfig *config);
```

[↑ Back to docs](tool_operate_h_docs.md)

### `get`

```
                     that has been set to sleep until this time before it
                     should get started (again) */
  bool abort; /* when doi...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `given`

```
  char *this_url;
  unsigned int urlnum; /* the index of the given URL */
  char *outfile;
```

[↑ Back to docs](tool_operate_h_docs.md)


## H

### `HEADER_CURL_TOOL_OPERATE_H`

```
#ifndef HEADER_CURL_TOOL_OPERATE_H
#define HEADER_CURL_TOOL_OPERATE_H
```

[↑ Back to docs](tool_operate_h_docs.md)

### `HdrCbData`

```
  struct OutStruct etag_save;
  struct HdrCbData hdrcbdata;
  long num_headers;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `handle`

```

  bool added; /* set TRUE when added to the multi handle */
  time_t startat; /* when doing parallel transfers, this is a retry transfer
```

[↑ Back to docs](tool_operate_h_docs.md)

### `has`

```
  time_t startat; /* when doing parallel transfers, this is a retry transfer
                     that has been set to sleep until this time before it...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_operate_h_docs.md)

### `hdrcbdata`

```
  struct OutStruct etag_save;
  struct HdrCbData hdrcbdata;
  long num_headers;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `heads`

```
  struct OutStruct outs;
  struct OutStruct heads;
  struct OutStruct etag_save;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_operate_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_operate_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_operate_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_TOOL_OPERATE_H
#define HEADER_CURL_TOOL_OPERATE_H
```

[↑ Back to docs](tool_operate_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_operate_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"
#include "tool_cb_hdr.h"
```

[↑ Back to docs](tool_operate_h_docs.md)

### `index`

```
  char *this_url;
  unsigned int urlnum; /* the index of the given URL */
  char *outfile;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `infd`

```
  char *outfile;
  bool infdopen; /* TRUE if infd needs closing */
  int infd;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `infdopen`

```
  char *outfile;
  bool infdopen; /* TRUE if infd needs closing */
  int infd;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `int`

```
  char *this_url;
  unsigned int urlnum; /* the index of the given URL */
  char *outfile;
```

[↑ Back to docs](tool_operate_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_operate_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_operate_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_operate_h_docs.md)

### `linked`

```
struct per_transfer {
  /* double linked */
  struct per_transfer *next;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `long`

```
  CURL *curl;
  long retry_remaining;
  long retry_sleep_default;
```

[↑ Back to docs](tool_operate_h_docs.md)


## M

### `malloced`

```

  /* NULL or malloced */
  char *uploadfile;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_operate_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_operate_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_operate_h_docs.md)

### `multi`

```

  bool added; /* set TRUE when added to the multi handle */
  time_t startat; /* when doing parallel transfers, this is a retry transfer
```

[↑ Back to docs](tool_operate_h_docs.md)


## N

### `NULL`

```

  /* NULL or malloced */
  char *uploadfile;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `needs`

```
  char *outfile;
  bool infdopen; /* TRUE if infd needs closing */
  int infd;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `next`

```
  /* double linked */
  struct per_transfer *next;
  struct per_transfer *prev;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `node`

```

extern struct per_transfer *transfers; /* first node */

```

[↑ Back to docs](tool_operate_h_docs.md)

### `noprogress`

```
  int infd;
  bool noprogress;
  struct ProgressData progressbar;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `num_headers`

```
  struct HdrCbData hdrcbdata;
  long num_headers;
  bool was_last_header_empty;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `num_retries`

```
  long retry_sleep;
  long num_retries; /* counts the performed retries */
  struct timeval start; /* start of this transfer */
```

[↑ Back to docs](tool_operate_h_docs.md)


## O

### `OperationConfig`

```
  struct per_transfer *prev;
  struct OperationConfig *config; /* for this transfer */
  struct curl_certinfo *certinfo;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `OutStruct`

```
  struct ProgressData progressbar;
  struct OutStruct outs;
  struct OutStruct heads;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `occurred`

```
  bool abort; /* when doing parallel transfers and this is TRUE then a critical
                 error (eg --fail-early) has occurred in another trans...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `operate`

```

CURLcode operate(struct GlobalConfig *config, int argc, argv_item_t argv[]);
void single_transfer_cleanup(struct OperationConfig *config);
```

[↑ Back to docs](tool_operate_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_operate_h_docs.md)

### `outfile`

```
  unsigned int urlnum; /* the index of the given URL */
  char *outfile;
  bool infdopen; /* TRUE if infd needs closing */
```

[↑ Back to docs](tool_operate_h_docs.md)

### `outs`

```
  struct ProgressData progressbar;
  struct OutStruct outs;
  struct OutStruct heads;
```

[↑ Back to docs](tool_operate_h_docs.md)


## P

### `ProgressData`

```
  bool noprogress;
  struct ProgressData progressbar;
  struct OutStruct outs;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `parallel`

```
  bool added; /* set TRUE when added to the multi handle */
  time_t startat; /* when doing parallel transfers, this is a retry transfer
             ...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `per_transfer`

```

struct per_transfer {
  /* double linked */
```

[↑ Back to docs](tool_operate_h_docs.md)

### `performed`

```
  long retry_sleep;
  long num_retries; /* counts the performed retries */
  struct timeval start; /* start of this transfer */
```

[↑ Back to docs](tool_operate_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `prev`

```
  struct per_transfer *next;
  struct per_transfer *prev;
  struct OperationConfig *config; /* for this transfer */
```

[↑ Back to docs](tool_operate_h_docs.md)

### `progress`

```
  int infd;
  bool noprogress;
  struct ProgressData progressbar;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `progressbar`

```
  bool noprogress;
  struct ProgressData progressbar;
  struct OutStruct outs;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_operate_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `retries`

```
  long retry_sleep;
  long num_retries; /* counts the performed retries */
  struct timeval start; /* start of this transfer */
```

[↑ Back to docs](tool_operate_h_docs.md)

### `retry`

```
  CURL *curl;
  long retry_remaining;
  long retry_sleep_default;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `retry_remaining`

```
  CURL *curl;
  long retry_remaining;
  long retry_sleep_default;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `retry_sleep`

```
  long retry_remaining;
  long retry_sleep_default;
  long retry_sleep;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `retry_sleep_default`

```
  long retry_remaining;
  long retry_sleep_default;
  long retry_sleep;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `retrystart`

```
  struct timeval start; /* start of this transfer */
  struct timeval retrystart;
  char *this_url;
```

[↑ Back to docs](tool_operate_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_operate_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_operate_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_operate_h_docs.md)

### `set`

```
 ***************************************************************************/
#include "tool_setup.h"
#include "tool_cb_hdr.h"
```

[↑ Back to docs](tool_operate_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `single_transfer_cleanup`

```
CURLcode operate(struct GlobalConfig *config, int argc, argv_item_t argv[]);
void single_transfer_cleanup(struct OperationConfig *config);

```

[↑ Back to docs](tool_operate_h_docs.md)

### `sleep`

```
  long retry_remaining;
  long retry_sleep_default;
  long retry_sleep;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_operate_h_docs.md)

### `start`

```
  long num_retries; /* counts the performed retries */
  struct timeval start; /* start of this transfer */
  struct timeval retrystart;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `startat`

```
  bool added; /* set TRUE when added to the multi handle */
  time_t startat; /* when doing parallel transfers, this is a retry transfer
             ...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `started`

```
                     that has been set to sleep until this time before it
                     should get started (again) */
  bool abort; /* when doi...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `struct`

```

struct per_transfer {
  /* double linked */
```

[↑ Back to docs](tool_operate_h_docs.md)


## T

### `TRUE`

```
  char *outfile;
  bool infdopen; /* TRUE if infd needs closing */
  int infd;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_operate_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `that`

```
  time_t startat; /* when doing parallel transfers, this is a retry transfer
                     that has been set to sleep until this time before it...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_operate_h_docs.md)

### `then`

```
                     should get started (again) */
  bool abort; /* when doing parallel transfers and this is TRUE then a critical
                 er...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `this_url`

```
  struct timeval retrystart;
  char *this_url;
  unsigned int urlnum; /* the index of the given URL */
```

[↑ Back to docs](tool_operate_h_docs.md)

### `time`

```
  long num_retries; /* counts the performed retries */
  struct timeval start; /* start of this transfer */
  struct timeval retrystart;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `time_t`

```
  bool added; /* set TRUE when added to the multi handle */
  time_t startat; /* when doing parallel transfers, this is a retry transfer
             ...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `timeval`

```
  long num_retries; /* counts the performed retries */
  struct timeval start; /* start of this transfer */
  struct timeval retrystart;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `tool_cb_hdr`

```
#include "tool_setup.h"
#include "tool_cb_hdr.h"
#include "tool_cb_prg.h"
```

[↑ Back to docs](tool_operate_h_docs.md)

### `tool_cb_prg`

```
#include "tool_cb_hdr.h"
#include "tool_cb_prg.h"
#include "tool_sdecls.h"
```

[↑ Back to docs](tool_operate_h_docs.md)

### `tool_sdecls`

```
#include "tool_cb_prg.h"
#include "tool_sdecls.h"

```

[↑ Back to docs](tool_operate_h_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"
#include "tool_cb_hdr.h"
```

[↑ Back to docs](tool_operate_h_docs.md)

### `total`

```
  /* for parallel progress bar */
  curl_off_t dltotal;
  curl_off_t dlnow;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `transfer`

```

struct per_transfer {
  /* double linked */
```

[↑ Back to docs](tool_operate_h_docs.md)

### `transfers`

```
  bool added; /* set TRUE when added to the multi handle */
  time_t startat; /* when doing parallel transfers, this is a retry transfer
             ...
```

[↑ Back to docs](tool_operate_h_docs.md)


## U

### `URL`

```
#ifndef HEADER_CURL_TOOL_OPERATE_H
#define HEADER_CURL_TOOL_OPERATE_H
```

[↑ Back to docs](tool_operate_h_docs.md)

### `ulnow`

```
  curl_off_t ultotal;
  curl_off_t ulnow;
  curl_off_t uploadfilesize; /* expected total amount */
```

[↑ Back to docs](tool_operate_h_docs.md)

### `ultotal`

```
  curl_off_t dlnow;
  curl_off_t ultotal;
  curl_off_t ulnow;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `ultotal_added`

```
  bool dltotal_added; /* if the total has been added from this */
  bool ultotal_added;

```

[↑ Back to docs](tool_operate_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_operate_h_docs.md)

### `unsigned`

```
  char *this_url;
  unsigned int urlnum; /* the index of the given URL */
  char *outfile;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `until`

```
  time_t startat; /* when doing parallel transfers, this is a retry transfer
                     that has been set to sleep until this time before it...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `uploadedsofar`

```
  curl_off_t uploadfilesize; /* expected total amount */
  curl_off_t uploadedsofar; /* amount delivered from the callback */
  bool dltotal_added; /*...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `uploadfile`

```
  curl_off_t ulnow;
  curl_off_t uploadfilesize; /* expected total amount */
  curl_off_t uploadedsofar; /* amount delivered from the callback */
```

[↑ Back to docs](tool_operate_h_docs.md)

### `uploadfilesize`

```
  curl_off_t ulnow;
  curl_off_t uploadfilesize; /* expected total amount */
  curl_off_t uploadedsofar; /* amount delivered from the callback */
```

[↑ Back to docs](tool_operate_h_docs.md)

### `urlnum`

```
  char *this_url;
  unsigned int urlnum; /* the index of the given URL */
  char *outfile;
```

[↑ Back to docs](tool_operate_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_operate_h_docs.md)

### `used`

```
  char *uploadfile;
  char *errorbuffer; /* allocated and assigned while this is used for a
                        transfer */
```

[↑ Back to docs](tool_operate_h_docs.md)


## V

### `void`

```
CURLcode operate(struct GlobalConfig *config, int argc, argv_item_t argv[]);
void single_transfer_cleanup(struct OperationConfig *config);

```

[↑ Back to docs](tool_operate_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_operate_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_operate_h_docs.md)

### `was_last_header_empty`

```
  long num_headers;
  bool was_last_header_empty;

```

[↑ Back to docs](tool_operate_h_docs.md)

### `when`

```

  bool added; /* set TRUE when added to the multi handle */
  time_t startat; /* when doing parallel transfers, this is a retry transfer
```

[↑ Back to docs](tool_operate_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_operate_h_docs.md)

### `while`

```
  char *uploadfile;
  char *errorbuffer; /* allocated and assigned while this is used for a
                        transfer */
```

[↑ Back to docs](tool_operate_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_operate_h_docs.md)

### `will`

```
                 error (eg --fail-early) has occurred in another transfer and
                 this transfer will be aborted in the progress callback ...
```

[↑ Back to docs](tool_operate_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_operate_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_operate_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
