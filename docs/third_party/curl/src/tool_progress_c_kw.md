# Keywords Index: tool_progress.c

**Source:** `third_party/curl/src/tool_progress.c`
**Total Keywords:** 265

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_progress_c_docs.md)

### `Add`

```
   but never longer than 5 columns (+ one zero byte).
   Add suffix k, M, G when suitable... */
static char *max5data(curl_off_t bytes, char *max5)
```

[↑ Back to docs](tool_progress_c_docs.md)

### `abort`

```

  if(per->abort)
    return 1;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `above`

```
  else if(bytes < CURL_OFF_T_C(10000) * ONE_MEGABYTE)
    /* 'XXXXM' is good until we are at 10000MB or above */
    msnprintf(max5, 6, "%4" CURL_FORM...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `add`

```

    /* first add the amounts of the already completed transfers */
    all_dlnow += all_dlalready;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `added`

```
        dlknown = FALSE;
      else if(!per->dltotal_added) {
        /* only add this amount once */
```

[↑ Back to docs](tool_progress_c_docs.md)

### `all_dlalready`

```
static curl_off_t all_ultotal = 0;
static curl_off_t all_dlalready = 0;
static curl_off_t all_ulalready = 0;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `all_dlnow`

```
    struct per_transfer *per;
    curl_off_t all_dlnow = 0;
    curl_off_t all_ulnow = 0;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `all_dltotal`

```

static curl_off_t all_dltotal = 0;
static curl_off_t all_ultotal = 0;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `all_running`

```
    bool ulknown = TRUE;
    curl_off_t all_running = 0; /* in progress */
    curl_off_t speed = 0;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `all_ulalready`

```
static curl_off_t all_dlalready = 0;
static curl_off_t all_ulalready = 0;

```

[↑ Back to docs](tool_progress_c_docs.md)

### `all_ulnow`

```
    curl_off_t all_dlnow = 0;
    curl_off_t all_ulnow = 0;
    bool dlknown = TRUE;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `all_ultotal`

```
static curl_off_t all_dltotal = 0;
static curl_off_t all_ultotal = 0;
static curl_off_t all_dlalready = 0;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `all_xfers`

```

curl_off_t all_xfers = 0;   /* current total */

```

[↑ Back to docs](tool_progress_c_docs.md)

### `already`

```
static curl_off_t all_ultotal = 0;
static curl_off_t all_dlalready = 0;
static curl_off_t all_ulalready = 0;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_progress_c_docs.md)

### `amount`

```

    /* first add the amounts of the already completed transfers */
    all_dlnow += all_dlalready;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `amounts`

```

    /* first add the amounts of the already completed transfers */
    all_dlnow += all_dlalready;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_progress_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_progress_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_progress_c_docs.md)

### `away`

```
{
  /* get the numbers before this transfer goes away */
  all_dlalready += per->dlnow;
```

[↑ Back to docs](tool_progress_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_progress_c_docs.md)

### `before`

```
{
  /* get the numbers before this transfer goes away */
  all_dlalready += per->dlnow;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `beginning`

```
      else {
        /* since the beginning */
        deltams = tvdiff(now, *start);
```

[↑ Back to docs](tool_progress_c_docs.md)

### `bit`

```

  /* 16384 petabytes (16 exabytes) is the maximum a 64-bit unsigned number can
     hold, but our data type is signed so 8192PB will be the maximum. ...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `bool`

```
static unsigned int speedindex;
static bool indexwrapped;
static struct speedcount speedstore[SPEEDCNT];
```

[↑ Back to docs](tool_progress_c_docs.md)

### `buffer`

```
    char time_spent[10];
    char buffer[3][6];
    curl_off_t spent = tvdiff(now, *start)/1000;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `byte`

```
/* The point of this function would be to return a string of the input data,
   but never longer than 5 columns (+ one zero byte).
   Add suffix k, M,...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `bytes`

```
   Add suffix k, M, G when suitable... */
static char *max5data(curl_off_t bytes, char *max5)
{
```

[↑ Back to docs](tool_progress_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_progress_c_docs.md)

### `CURLPAUSE_CONT`

```
    config->readbusy = FALSE;
    curl_easy_pause(per->curl, CURLPAUSE_CONT);
  }
```

[↑ Back to docs](tool_progress_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
  if(bytes < CURL_OFF_T_C(100000))
    msnprintf(max5, 6, "%5" CURL_FORMAT_CURL_OFF_T, bytes);

```

[↑ Back to docs](tool_progress_c_docs.md)

### `CURL_OFF_T_C`

```
{
#define ONE_KILOBYTE  CURL_OFF_T_C(1024)
#define ONE_MEGABYTE (CURL_OFF_T_C(1024) * ONE_KILOBYTE)
```

[↑ Back to docs](tool_progress_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_progress_c_docs.md)

### `Current`

```
/*
  |DL% UL%  Dled  Uled  Xfers  Live Total     Current  Left    Speed
  |  6 --   9.9G     0     2     2   0:00:40  0:00:02  0:00:37 4087M
```

[↑ Back to docs](tool_progress_c_docs.md)

### `can`

```

  /* 16384 petabytes (16 exabytes) is the maximum a 64-bit unsigned number can
     hold, but our data type is signed so 8192PB will be the maximum. ...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `char`

```
   Add suffix k, M, G when suitable... */
static char *max5data(curl_off_t bytes, char *max5)
{
```

[↑ Back to docs](tool_progress_c_docs.md)

### `clientp`

```

int xferinfo_cb(void *clientp,
                curl_off_t dltotal,
```

[↑ Back to docs](tool_progress_c_docs.md)

### `columns`

```
/* The point of this function would be to return a string of the input data,
   but never longer than 5 columns (+ one zero byte).
   Add suffix k, M,...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `completed`

```

    /* first add the amounts of the already completed transfers */
    all_dlnow += all_dlalready;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `config`

```
  struct per_transfer *per = clientp;
  struct OperationConfig *config = per->config;
  per->dltotal = dltotal;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_progress_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_progress_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_progress_c_docs.md)

### `curl_easy_pause`

```
    config->readbusy = FALSE;
    curl_easy_pause(per->curl, CURLPAUSE_CONT);
  }
```

[↑ Back to docs](tool_progress_c_docs.md)

### `curl_off_t`

```
   Add suffix k, M, G when suitable... */
static char *max5data(curl_off_t bytes, char *max5)
{
```

[↑ Back to docs](tool_progress_c_docs.md)

### `curlx`

```
/* use our own printf() functions */
#include "curlx.h"

```

[↑ Back to docs](tool_progress_c_docs.md)

### `current`

```

curl_off_t all_xfers = 0;   /* current total */

```

[↑ Back to docs](tool_progress_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_progress_c_docs.md)

### `Dled`

```
/*
  |DL% UL%  Dled  Uled  Xfers  Live Total     Current  Left    Speed
  |  6 --   9.9G     0     2     2   0:00:40  0:00:02  0:00:37 4087M
```

[↑ Back to docs](tool_progress_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_progress_c_docs.md)

### `data`

```

/* The point of this function would be to return a string of the input data,
   but never longer than 5 columns (+ one zero byte).
```

[↑ Back to docs](tool_progress_c_docs.md)

### `decimal`

```
  else if(bytes < CURL_OFF_T_C(10000) * ONE_GIGABYTE)
    /* up to 10000GB, display without decimal: XXXXG */
    msnprintf(max5, 6, "%4" CURL_FORMAT_...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `define`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_progress_c_docs.md)

### `deltams`

```
    {
      long deltams;
      curl_off_t dl;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_progress_c_docs.md)

### `diff`

```
  struct timeval now;
  long diff;

```

[↑ Back to docs](tool_progress_c_docs.md)

### `display`

```
  else if(bytes < CURL_OFF_T_C(10000) * ONE_GIGABYTE)
    /* up to 10000GB, display without decimal: XXXXG */
    msnprintf(max5, 6, "%4" CURL_FORMAT_...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_progress_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_progress_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `division`

```
      }
      if(!deltams) /* no division by zero please */
        deltams++;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `dlknown`

```
    curl_off_t all_ulnow = 0;
    bool dlknown = TRUE;
    bool ulknown = TRUE;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `dlnow`

```
                curl_off_t dltotal,
                curl_off_t dlnow,
                curl_off_t ultotal,
```

[↑ Back to docs](tool_progress_c_docs.md)

### `dlpercen`

```
    curl_off_t spent = tvdiff(now, *start)/1000;
    char dlpercen[4]="--";
    char ulpercen[4]="--";
```

[↑ Back to docs](tool_progress_c_docs.md)

### `dls`

```
      curl_off_t ul;
      curl_off_t dls;
      curl_off_t uls;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `dltotal`

```
int xferinfo_cb(void *clientp,
                curl_off_t dltotal,
                curl_off_t dlnow,
```

[↑ Back to docs](tool_progress_c_docs.md)

### `dltotal_added`

```
        dlknown = FALSE;
      else if(!per->dltotal_added) {
        /* only add this amount once */
```

[↑ Back to docs](tool_progress_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_progress_c_docs.md)

### `double`

```
        deltams++;
      dls = (curl_off_t)((double)dl / ((double)deltams/1000.0));
      uls = (curl_off_t)((double)ul / ((double)deltams/1000.0));
```

[↑ Back to docs](tool_progress_c_docs.md)

### `downloaded`

```
            "\r"
            "%-3s " /* percent downloaded */
            "%-3s " /* percent uploaded */
```

[↑ Back to docs](tool_progress_c_docs.md)


## E

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_progress_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_progress_c_docs.md)

### `else`

```

  else if(bytes < CURL_OFF_T_C(10000) * ONE_KILOBYTE)
    msnprintf(max5, 6, "%4" CURL_FORMAT_CURL_OFF_T "k", bytes/ONE_KILOBYTE);
```

[↑ Back to docs](tool_progress_c_docs.md)

### `equals`

```
  else {
    /* this equals to more than 99 hours, switch to a more suitable output
       format to fit within the limits. */
```

[↑ Back to docs](tool_progress_c_docs.md)

### `est`

```
      if(indexwrapped) {
        /* 'speedindex' is the oldest stored data */
        deltams = tvdiff(now, speedstore[speedindex].stamp);
```

[↑ Back to docs](tool_progress_c_docs.md)

### `exabytes`

```

  /* 16384 petabytes (16 exabytes) is the maximum a 64-bit unsigned number can
     hold, but our data type is signed so 8192PB will be the maximum. ...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_progress_c_docs.md)


## F

### `FALSE`

```
  if(config->readbusy) {
    config->readbusy = FALSE;
    curl_easy_pause(per->curl, CURLPAUSE_CONT);
```

[↑ Back to docs](tool_progress_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_progress_c_docs.md)

### `final`

```
                    struct timeval *start,
                    bool final)
{
```

[↑ Back to docs](tool_progress_c_docs.md)

### `first`

```

    /* first add the amounts of the already completed transfers */
    all_dlnow += all_dlalready;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `fit`

```
    /* this equals to more than 99 hours, switch to a more suitable output
       format to fit within the limits. */
    curl_off_t d = seconds / CUR...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `for`

```
    /* this equals to more than 99 hours, switch to a more suitable output
       format to fit within the limits. */
    curl_off_t d = seconds / CUR...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `format`

```
    /* this equals to more than 99 hours, switch to a more suitable output
       format to fit within the limits. */
    curl_off_t d = seconds / CUR...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `fprintf`

```

    fprintf(tool_stderr,
            "\r"
```

[↑ Back to docs](tool_progress_c_docs.md)

### `fputs`

```
    header = TRUE;
    fputs("DL% UL%  Dled  Uled  Xfers  Live "
          "Total     Current  Left    Speed\n",
```

[↑ Back to docs](tool_progress_c_docs.md)

### `function`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_progress_c_docs.md)

### `functions`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_progress_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_progress_c_docs.md)


## G

### `GlobalConfig`

```
*/
bool progress_meter(struct GlobalConfig *global,
                    struct timeval *start,
```

[↑ Back to docs](tool_progress_c_docs.md)

### `get`

```

    /* get the transfer speed, the higher of the two */

```

[↑ Back to docs](tool_progress_c_docs.md)

### `global`

```
*/
bool progress_meter(struct GlobalConfig *global,
                    struct timeval *start,
```

[↑ Back to docs](tool_progress_c_docs.md)

### `goes`

```
{
  /* get the numbers before this transfer goes away */
  all_dlalready += per->dlnow;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `good`

```
  else if(bytes < CURL_OFF_T_C(100) * ONE_MEGABYTE)
    /* 'XX.XM' is good as long as we are less than 100 megs */
    msnprintf(max5, 6, "%2" CURL_FO...
```

[↑ Back to docs](tool_progress_c_docs.md)


## H

### `handle`

```
    if(dlknown && all_dltotal)
      /* TODO: handle integer overflow */
      msnprintf(dlpercen, sizeof(dlpercen), "%3" CURL_FORMAT_CURL_OFF_T,
```

[↑ Back to docs](tool_progress_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_progress_c_docs.md)

### `header`

```
  static struct timeval stamp;
  static bool header = FALSE;
  struct timeval now;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `higher`

```

    /* get the transfer speed, the higher of the two */

```

[↑ Back to docs](tool_progress_c_docs.md)

### `hold`

```
  /* 16384 petabytes (16 exabytes) is the maximum a 64-bit unsigned number can
     hold, but our data type is signed so 8192PB will be the maximum. *...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `hours`

```
  else {
    /* this equals to more than 99 hours, switch to a more suitable output
       format to fit within the limits. */
```

[↑ Back to docs](tool_progress_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_progress_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_progress_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_progress_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_progress_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"
#include "tool_operate.h"
```

[↑ Back to docs](tool_progress_c_docs.md)

### `indexwrapped`

```
static unsigned int speedindex;
static bool indexwrapped;
static struct speedcount speedstore[SPEEDCNT];
```

[↑ Back to docs](tool_progress_c_docs.md)

### `input`

```

/* The point of this function would be to return a string of the input data,
   but never longer than 5 columns (+ one zero byte).
```

[↑ Back to docs](tool_progress_c_docs.md)

### `int`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_progress_c_docs.md)

### `integer`

```
    if(dlknown && all_dltotal)
      /* TODO: handle integer overflow */
      msnprintf(dlpercen, sizeof(dlpercen), "%3" CURL_FORMAT_CURL_OFF_T,
```

[↑ Back to docs](tool_progress_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_progress_c_docs.md)


## L

### `Left`

```
/*
  |DL% UL%  Dled  Uled  Xfers  Live Total     Current  Left    Speed
  |  6 --   9.9G     0     2     2   0:00:40  0:00:02  0:00:37 4087M
```

[↑ Back to docs](tool_progress_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_progress_c_docs.md)

### `Live`

```
/*
  |DL% UL%  Dled  Uled  Xfers  Live Total     Current  Left    Speed
  |  6 --   9.9G     0     2     2   0:00:40  0:00:02  0:00:37 4087M
```

[↑ Back to docs](tool_progress_c_docs.md)

### `left`

```
  if(final || (diff > 500)) {
    char time_left[10];
    char time_total[10];
```

[↑ Back to docs](tool_progress_c_docs.md)

### `less`

```
  else if(bytes < CURL_OFF_T_C(100) * ONE_MEGABYTE)
    /* 'XX.XM' is good as long as we are less than 100 megs */
    msnprintf(max5, 6, "%2" CURL_FO...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `letters`

```

/* Provide a string that is 2 + 1 + 2 + 1 + 2 = 8 letters long (plus the zero
   byte) */
```

[↑ Back to docs](tool_progress_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_progress_c_docs.md)

### `limits`

```
    /* this equals to more than 99 hours, switch to a more suitable output
       format to fit within the limits. */
    curl_off_t d = seconds / CUR...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `long`

```
/* The point of this function would be to return a string of the input data,
   but never longer than 5 columns (+ one zero byte).
   Add suffix k, M,...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `longer`

```
/* The point of this function would be to return a string of the input data,
   but never longer than 5 columns (+ one zero byte).
   Add suffix k, M,...
```

[↑ Back to docs](tool_progress_c_docs.md)


## M

### `max5`

```
   Add suffix k, M, G when suitable... */
static char *max5data(curl_off_t bytes, char *max5)
{
```

[↑ Back to docs](tool_progress_c_docs.md)

### `max5data`

```
   Add suffix k, M, G when suitable... */
static char *max5data(curl_off_t bytes, char *max5)
{
```

[↑ Back to docs](tool_progress_c_docs.md)

### `maximum`

```

  /* 16384 petabytes (16 exabytes) is the maximum a 64-bit unsigned number can
     hold, but our data type is signed so 8192PB will be the maximum. ...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_progress_c_docs.md)

### `megs`

```
  else if(bytes < CURL_OFF_T_C(100) * ONE_MEGABYTE)
    /* 'XX.XM' is good as long as we are less than 100 megs */
    msnprintf(max5, 6, "%2" CURL_FO...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_progress_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_progress_c_docs.md)

### `more`

```
  else {
    /* this equals to more than 99 hours, switch to a more suitable output
       format to fit within the limits. */
```

[↑ Back to docs](tool_progress_c_docs.md)

### `msnprintf`

```
  if(bytes < CURL_OFF_T_C(100000))
    msnprintf(max5, 6, "%5" CURL_FORMAT_CURL_OFF_T, bytes);

```

[↑ Back to docs](tool_progress_c_docs.md)


## N

### `never`

```
/* The point of this function would be to return a string of the input data,
   but never longer than 5 columns (+ one zero byte).
   Add suffix k, M,...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `newline`

```
            "%s "  /* Speed */
            "%5s" /* final newline */,

```

[↑ Back to docs](tool_progress_c_docs.md)

### `next`

```

    for(per = transfers; per; per = per->next) {
      all_dlnow += per->dlnow;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `noprogress`

```

  if(global->noprogress || global->silent)
    return FALSE;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `now`

```
                curl_off_t dltotal,
                curl_off_t dlnow,
                curl_off_t ultotal,
```

[↑ Back to docs](tool_progress_c_docs.md)

### `number`

```

  /* 16384 petabytes (16 exabytes) is the maximum a 64-bit unsigned number can
     hold, but our data type is signed so 8192PB will be the maximum. ...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `numbers`

```
{
  /* get the numbers before this transfer goes away */
  all_dlalready += per->dlnow;
```

[↑ Back to docs](tool_progress_c_docs.md)


## O

### `ONE_GIGABYTE`

```
#define ONE_MEGABYTE (CURL_OFF_T_C(1024) * ONE_KILOBYTE)
#define ONE_GIGABYTE (CURL_OFF_T_C(1024) * ONE_MEGABYTE)
#define ONE_TERABYTE (CURL_OFF_T_C(1...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `ONE_KILOBYTE`

```
{
#define ONE_KILOBYTE  CURL_OFF_T_C(1024)
#define ONE_MEGABYTE (CURL_OFF_T_C(1024) * ONE_KILOBYTE)
```

[↑ Back to docs](tool_progress_c_docs.md)

### `ONE_MEGABYTE`

```
#define ONE_KILOBYTE  CURL_OFF_T_C(1024)
#define ONE_MEGABYTE (CURL_OFF_T_C(1024) * ONE_KILOBYTE)
#define ONE_GIGABYTE (CURL_OFF_T_C(1024) * ONE_MEGAB...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `ONE_PETABYTE`

```
#define ONE_TERABYTE (CURL_OFF_T_C(1024) * ONE_GIGABYTE)
#define ONE_PETABYTE (CURL_OFF_T_C(1024) * ONE_TERABYTE)

```

[↑ Back to docs](tool_progress_c_docs.md)

### `ONE_TERABYTE`

```
#define ONE_GIGABYTE (CURL_OFF_T_C(1024) * ONE_MEGABYTE)
#define ONE_TERABYTE (CURL_OFF_T_C(1024) * ONE_GIGABYTE)
#define ONE_PETABYTE (CURL_OFF_T_C(1...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `OperationConfig`

```
  struct per_transfer *per = clientp;
  struct OperationConfig *config = per->config;
  per->dltotal = dltotal;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `oldest`

```
      if(indexwrapped) {
        /* 'speedindex' is the oldest stored data */
        deltams = tvdiff(now, speedstore[speedindex].stamp);
```

[↑ Back to docs](tool_progress_c_docs.md)

### `once`

```
      else if(!per->dltotal_added) {
        /* only add this amount once */
        all_dltotal += per->dltotal;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `one`

```
/* The point of this function would be to return a string of the input data,
   but never longer than 5 columns (+ one zero byte).
   Add suffix k, M,...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `only`

```
      else if(!per->dltotal_added) {
        /* only add this amount once */
        all_dltotal += per->dltotal;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_progress_c_docs.md)

### `our`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_progress_c_docs.md)

### `output`

```
  else {
    /* this equals to more than 99 hours, switch to a more suitable output
       format to fit within the limits. */
```

[↑ Back to docs](tool_progress_c_docs.md)

### `overflow`

```
    if(dlknown && all_dltotal)
      /* TODO: handle integer overflow */
      msnprintf(dlpercen, sizeof(dlpercen), "%3" CURL_FORMAT_CURL_OFF_T,
```

[↑ Back to docs](tool_progress_c_docs.md)

### `own`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_progress_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `Provide`

```

/* Provide a string that is 2 + 1 + 2 + 1 + 2 = 8 letters long (plus the zero
   byte) */
```

[↑ Back to docs](tool_progress_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `per`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `per_transfer`

```
{
  struct per_transfer *per = clientp;
  struct OperationConfig *config = per->config;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `percent`

```
            "\r"
            "%-3s " /* percent downloaded */
            "%-3s " /* percent uploaded */
```

[↑ Back to docs](tool_progress_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `petabytes`

```

  /* 16384 petabytes (16 exabytes) is the maximum a 64-bit unsigned number can
     hold, but our data type is signed so 8192PB will be the maximum. ...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `please`

```
      }
      if(!deltams) /* no division by zero please */
        deltams++;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `plus`

```

/* Provide a string that is 2 + 1 + 2 + 1 + 2 = 8 letters long (plus the zero
   byte) */
```

[↑ Back to docs](tool_progress_c_docs.md)

### `point`

```

/* The point of this function would be to return a string of the input data,
   but never longer than 5 columns (+ one zero byte).
```

[↑ Back to docs](tool_progress_c_docs.md)

### `printf`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_progress_c_docs.md)

### `progress`

```
#include "tool_operate.h"
#include "tool_progress.h"
#include "tool_util.h"
```

[↑ Back to docs](tool_progress_c_docs.md)

### `progress_finalize`

```

void progress_finalize(struct per_transfer *per)
{
```

[↑ Back to docs](tool_progress_c_docs.md)

### `progress_meter`

```
*/
bool progress_meter(struct GlobalConfig *global,
                    struct timeval *start,
```

[↑ Back to docs](tool_progress_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_progress_c_docs.md)


## R

### `readbusy`

```

  if(config->readbusy) {
    config->readbusy = FALSE;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `return`

```

/* The point of this function would be to return a string of the input data,
   but never longer than 5 columns (+ one zero byte).
```

[↑ Back to docs](tool_progress_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_progress_c_docs.md)

### `SPEEDCNT`

```
};
#define SPEEDCNT 10
static unsigned int speedindex;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `Speed`

```
/*
  |DL% UL%  Dled  Uled  Xfers  Live Total     Current  Left    Speed
  |  6 --   9.9G     0     2     2   0:00:40  0:00:02  0:00:37 4087M
```

[↑ Back to docs](tool_progress_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_progress_c_docs.md)

### `seconds`

```
   byte) */
static void time2str(char *r, curl_off_t seconds)
{
```

[↑ Back to docs](tool_progress_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_progress_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `show`

```
  else if(bytes < CURL_OFF_T_C(100) * ONE_GIGABYTE)
    /* 10000 MB - 100 GB, we show it as XX.XG */
    msnprintf(max5, 6, "%2" CURL_FORMAT_CURL_OFF_...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `signed`

```

  /* 16384 petabytes (16 exabytes) is the maximum a 64-bit unsigned number can
     hold, but our data type is signed so 8192PB will be the maximum. ...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `silent`

```

  if(global->noprogress || global->silent)
    return FALSE;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `since`

```
      else {
        /* since the beginning */
        deltams = tvdiff(now, *start);
```

[↑ Back to docs](tool_progress_c_docs.md)

### `sizeof`

```
      /* TODO: handle integer overflow */
      msnprintf(dlpercen, sizeof(dlpercen), "%3" CURL_FORMAT_CURL_OFF_T,
                all_dlnow * 100 / a...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_progress_c_docs.md)

### `speed`

```

struct speedcount {
  curl_off_t dl;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `speedcount`

```

struct speedcount {
  curl_off_t dl;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `speedindex`

```
#define SPEEDCNT 10
static unsigned int speedindex;
static bool indexwrapped;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `speedstore`

```
static bool indexwrapped;
static struct speedcount speedstore[SPEEDCNT];

```

[↑ Back to docs](tool_progress_c_docs.md)

### `spent`

```
    char time_total[10];
    char time_spent[10];
    char buffer[3][6];
```

[↑ Back to docs](tool_progress_c_docs.md)

### `stamp`

```
  curl_off_t ul;
  struct timeval stamp;
};
```

[↑ Back to docs](tool_progress_c_docs.md)

### `start`

```
bool progress_meter(struct GlobalConfig *global,
                    struct timeval *start,
                    bool final)
```

[↑ Back to docs](tool_progress_c_docs.md)

### `static`

```
   Add suffix k, M, G when suitable... */
static char *max5data(curl_off_t bytes, char *max5)
{
```

[↑ Back to docs](tool_progress_c_docs.md)

### `stored`

```
      if(indexwrapped) {
        /* 'speedindex' is the oldest stored data */
        deltams = tvdiff(now, speedstore[speedindex].stamp);
```

[↑ Back to docs](tool_progress_c_docs.md)

### `strcpy`

```
  if(seconds <= 0) {
    strcpy(r, "--:--:--");
    return;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `string`

```

/* The point of this function would be to return a string of the input data,
   but never longer than 5 columns (+ one zero byte).
```

[↑ Back to docs](tool_progress_c_docs.md)

### `struct`

```
{
  struct per_transfer *per = clientp;
  struct OperationConfig *config = per->config;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `suffix`

```
   but never longer than 5 columns (+ one zero byte).
   Add suffix k, M, G when suitable... */
static char *max5data(curl_off_t bytes, char *max5)
```

[↑ Back to docs](tool_progress_c_docs.md)

### `suitable`

```
   but never longer than 5 columns (+ one zero byte).
   Add suffix k, M, G when suitable... */
static char *max5data(curl_off_t bytes, char *max5)
```

[↑ Back to docs](tool_progress_c_docs.md)

### `switch`

```
  else {
    /* this equals to more than 99 hours, switch to a more suitable output
       format to fit within the limits. */
```

[↑ Back to docs](tool_progress_c_docs.md)


## T

### `TODO`

```
    if(dlknown && all_dltotal)
      /* TODO: handle integer overflow */
      msnprintf(dlpercen, sizeof(dlpercen), "%3" CURL_FORMAT_CURL_OFF_T,
```

[↑ Back to docs](tool_progress_c_docs.md)

### `TRUE`

```
  if(!header) {
    header = TRUE;
    fputs("DL% UL%  Dled  Uled  Xfers  Live "
```

[↑ Back to docs](tool_progress_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_progress_c_docs.md)

### `Time`

```
            "%s "  /* Current time */
            "%s "  /* Time left */
            "%s "  /* Speed */
```

[↑ Back to docs](tool_progress_c_docs.md)

### `Total`

```
/*
  |DL% UL%  Dled  Uled  Xfers  Live Total     Current  Left    Speed
  |  6 --   9.9G     0     2     2   0:00:40  0:00:02  0:00:37 4087M
```

[↑ Back to docs](tool_progress_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `than`

```
/* The point of this function would be to return a string of the input data,
   but never longer than 5 columns (+ one zero byte).
   Add suffix k, M,...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `that`

```

/* Provide a string that is 2 + 1 + 2 + 1 + 2 = 8 letters long (plus the zero
   byte) */
```

[↑ Back to docs](tool_progress_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_progress_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `time`

```
   byte) */
static void time2str(char *r, curl_off_t seconds)
{
```

[↑ Back to docs](tool_progress_c_docs.md)

### `time2str`

```
   byte) */
static void time2str(char *r, curl_off_t seconds)
{
```

[↑ Back to docs](tool_progress_c_docs.md)

### `time_left`

```
  if(final || (diff > 500)) {
    char time_left[10];
    char time_total[10];
```

[↑ Back to docs](tool_progress_c_docs.md)

### `time_spent`

```
    char time_total[10];
    char time_spent[10];
    char buffer[3][6];
```

[↑ Back to docs](tool_progress_c_docs.md)

### `time_total`

```
    char time_left[10];
    char time_total[10];
    char time_spent[10];
```

[↑ Back to docs](tool_progress_c_docs.md)

### `timeval`

```
  curl_off_t ul;
  struct timeval stamp;
};
```

[↑ Back to docs](tool_progress_c_docs.md)

### `tool_operate`

```
#include "tool_setup.h"
#include "tool_operate.h"
#include "tool_progress.h"
```

[↑ Back to docs](tool_progress_c_docs.md)

### `tool_progress`

```
#include "tool_operate.h"
#include "tool_progress.h"
#include "tool_util.h"
```

[↑ Back to docs](tool_progress_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"
#include "tool_operate.h"
```

[↑ Back to docs](tool_progress_c_docs.md)

### `tool_stderr`

```
          "Total     Current  Left    Speed\n",
          tool_stderr);
  }
```

[↑ Back to docs](tool_progress_c_docs.md)

### `tool_util`

```
#include "tool_progress.h"
#include "tool_util.h"

```

[↑ Back to docs](tool_progress_c_docs.md)

### `total`

```
int xferinfo_cb(void *clientp,
                curl_off_t dltotal,
                curl_off_t dlnow,
```

[↑ Back to docs](tool_progress_c_docs.md)

### `transfer`

```
{
  struct per_transfer *per = clientp;
  struct OperationConfig *config = per->config;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `transfers`

```

    /* first add the amounts of the already completed transfers */
    all_dlnow += all_dlalready;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `tvdiff`

```
  now = tvnow();
  diff = tvdiff(now, stamp);

```

[↑ Back to docs](tool_progress_c_docs.md)

### `tvnow`

```

  now = tvnow();
  diff = tvdiff(now, stamp);
```

[↑ Back to docs](tool_progress_c_docs.md)

### `two`

```

    /* get the transfer speed, the higher of the two */

```

[↑ Back to docs](tool_progress_c_docs.md)

### `type`

```
  /* 16384 petabytes (16 exabytes) is the maximum a 64-bit unsigned number can
     hold, but our data type is signed so 8192PB will be the maximum. *...
```

[↑ Back to docs](tool_progress_c_docs.md)


## U

### `Uled`

```
/*
  |DL% UL%  Dled  Uled  Xfers  Live Total     Current  Left    Speed
  |  6 --   9.9G     0     2     2   0:00:40  0:00:02  0:00:37 4087M
```

[↑ Back to docs](tool_progress_c_docs.md)

### `ulknown`

```
    bool dlknown = TRUE;
    bool ulknown = TRUE;
    curl_off_t all_running = 0; /* in progress */
```

[↑ Back to docs](tool_progress_c_docs.md)

### `ulnow`

```
                curl_off_t ultotal,
                curl_off_t ulnow)
{
```

[↑ Back to docs](tool_progress_c_docs.md)

### `ulpercen`

```
    char dlpercen[4]="--";
    char ulpercen[4]="--";
    struct per_transfer *per;
```

[↑ Back to docs](tool_progress_c_docs.md)

### `uls`

```
      curl_off_t dls;
      curl_off_t uls;
      if(indexwrapped) {
```

[↑ Back to docs](tool_progress_c_docs.md)

### `ultotal`

```
                curl_off_t dlnow,
                curl_off_t ultotal,
                curl_off_t ulnow)
```

[↑ Back to docs](tool_progress_c_docs.md)

### `ultotal_added`

```
        ulknown = FALSE;
      else if(!per->ultotal_added) {
        /* only add this amount once */
```

[↑ Back to docs](tool_progress_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_progress_c_docs.md)

### `unsigned`

```

  /* 16384 petabytes (16 exabytes) is the maximum a 64-bit unsigned number can
     hold, but our data type is signed so 8192PB will be the maximum. ...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `until`

```
  else if(bytes < CURL_OFF_T_C(10000) * ONE_MEGABYTE)
    /* 'XXXXM' is good until we are at 10000MB or above */
    msnprintf(max5, 6, "%4" CURL_FORM...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `uploaded`

```
            "%-3s " /* percent downloaded */
            "%-3s " /* percent uploaded */
            "%s " /* Dled */
```

[↑ Back to docs](tool_progress_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_progress_c_docs.md)


## V

### `void`

```

int xferinfo_cb(void *clientp,
                curl_off_t dltotal,
```

[↑ Back to docs](tool_progress_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_progress_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_progress_c_docs.md)

### `when`

```
   but never longer than 5 columns (+ one zero byte).
   Add suffix k, M, G when suitable... */
static char *max5data(curl_off_t bytes, char *max5)
```

[↑ Back to docs](tool_progress_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_progress_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `will`

```
  /* 16384 petabytes (16 exabytes) is the maximum a 64-bit unsigned number can
     hold, but our data type is signed so 8192PB will be the maximum. *...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `within`

```
    /* this equals to more than 99 hours, switch to a more suitable output
       format to fit within the limits. */
    curl_off_t d = seconds / CUR...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `without`

```
  else if(bytes < CURL_OFF_T_C(10000) * ONE_GIGABYTE)
    /* up to 10000GB, display without decimal: XXXXG */
    msnprintf(max5, 6, "%4" CURL_FORMAT_...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `would`

```

/* The point of this function would be to return a string of the input data,
   but never longer than 5 columns (+ one zero byte).
```

[↑ Back to docs](tool_progress_c_docs.md)


## X

### `XXXXG`

```
  else if(bytes < CURL_OFF_T_C(10000) * ONE_GIGABYTE)
    /* up to 10000GB, display without decimal: XXXXG */
    msnprintf(max5, 6, "%4" CURL_FORMAT_...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `XXXXM`

```
  else if(bytes < CURL_OFF_T_C(10000) * ONE_MEGABYTE)
    /* 'XXXXM' is good until we are at 10000MB or above */
    msnprintf(max5, 6, "%4" CURL_FORM...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `XXXXP`

```
  else
    /* up to 10000PB, display without decimal: XXXXP */
    msnprintf(max5, 6, "%4" CURL_FORMAT_CURL_OFF_T "P", bytes/ONE_PETABYTE);
```

[↑ Back to docs](tool_progress_c_docs.md)

### `XXXXT`

```
  else if(bytes < CURL_OFF_T_C(10000) * ONE_TERABYTE)
    /* up to 10000TB, display without decimal: XXXXT */
    msnprintf(max5, 6, "%4" CURL_FORMAT_...
```

[↑ Back to docs](tool_progress_c_docs.md)

### `Xfers`

```
/*
  |DL% UL%  Dled  Uled  Xfers  Live Total     Current  Left    Speed
  |  6 --   9.9G     0     2     2   0:00:40  0:00:02  0:00:37 4087M
```

[↑ Back to docs](tool_progress_c_docs.md)

### `xferinfo_cb`

```

int xferinfo_cb(void *clientp,
                curl_off_t dltotal,
```

[↑ Back to docs](tool_progress_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_progress_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_progress_c_docs.md)


## Z

### `zero`

```
/* The point of this function would be to return a string of the input data,
   but never longer than 5 columns (+ one zero byte).
   Add suffix k, M,...
```

[↑ Back to docs](tool_progress_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
