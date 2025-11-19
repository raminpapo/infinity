# Keywords Index: progress.c

**Source:** `third_party/curl/lib/progress.c`
**Total Keywords:** 500

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](progress_c_docs.md)

### `Add`

```
   but never longer than 5 columns (+ one zero byte).
   Add suffix k, M, G when suitable... */
static char *max5data(curl_off_t bytes, char *max5)
```

[↑ Back to docs](progress_c_docs.md)

### `Average`

```
    fprintf(data->set.err,
            "  %% Total    %% Received %% Xferd  Average Speed   "
            "Time    Time     Time  Current\n"
```

[↑ Back to docs](progress_c_docs.md)

### `aborted`

```
        if(result)
          failf(data, "Callback aborted");
        return result;
```

[↑ Back to docs](progress_c_docs.md)

### `about`

```
    /* figure out how many index entries of data we have stored in our speeder
       array. With N_ENTRIES filled in, we have about N_ENTRIES-1 secon...
```

[↑ Back to docs](progress_c_docs.md)

### `above`

```
  else if(bytes < CURL_OFF_T_C(10000) * ONE_MEGABYTE)
    /* 'XXXXM' is good until we are at 10000MB or above */
    msnprintf(max5, 6, "%4" CURL_FORM...
```

[↑ Back to docs](progress_c_docs.md)

### `accurate`

```
 * the start of the transfer. This starting point is regularly moved as
 * transfer goes on, to keep getting accurate values (instead of average over
...
```

[↑ Back to docs](progress_c_docs.md)

### `actual`

```
  timediff_t minimum;
  timediff_t actual;

```

[↑ Back to docs](progress_c_docs.md)

### `actually`

```
  /*
   * 'actual' is the time in milliseconds it took to actually download the
   * last 'size' bytes.
```

[↑ Back to docs](progress_c_docs.md)

### `advance`

```

    /* advance our speeder_c counter, which is increased every time we get
       here and we expect it to never wrap as 2^32 is a lot of seconds! */
```

[↑ Back to docs](progress_c_docs.md)

### `after`

```
  case TIMER_POSTQUEUE:
    /* Set when the transfer starts (after potentially having been brought
       back from the waiting queue). It needs to co...
```

[↑ Back to docs](progress_c_docs.md)

### `all`

```
  if(!(data->progress.flags & PGRS_HIDE) &&
     !data->progress.callback)
    /* only output if we do not use a progress callback and we are not
```

[↑ Back to docs](progress_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](progress_c_docs.md)

### `amount`

```
   pgrsSetUploadSize(x) - known expected upload size
   pgrsSetDownloadCounter() - amount of data currently downloaded
   pgrsSetUploadCounter() - amo...
```

[↑ Back to docs](progress_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](progress_c_docs.md)

### `appear`

```

  /* we flush the output stream to make it appear as soon as possible */
  fflush(data->set.err);
```

[↑ Back to docs](progress_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](progress_c_docs.md)

### `array`

```
  if(p->lastshow != now.tv_sec) {
    int countindex; /* amount of seconds stored in the speeder array */
    int nowindex = p->speeder_c% CURR_TIME;
```

[↑ Back to docs](progress_c_docs.md)

### `arrival`

```

  /* Figure out the estimated time of arrival for the upload */
  if((data->progress.flags & PGRS_UL_SIZE_KNOWN) &&
```

[↑ Back to docs](progress_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](progress_c_docs.md)

### `average`

```
 * the start of the transfer. This starting point is regularly moved as
 * transfer goes on, to keep getting accurate values (instead of average over
...
```

[↑ Back to docs](progress_c_docs.md)

### `avrg`

```
          max5data(data->progress.uploaded, max5[1]),   /* xfer size */
          max5data(data->progress.dlspeed, max5[3]),    /* avrg dl speed */
  ...
```

[↑ Back to docs](progress_c_docs.md)


## B

### `back`

```
  if(!(data->progress.flags & PGRS_HIDE) &&
     !data->progress.callback)
    /* only output if we do not use a progress callback and we are not
```

[↑ Back to docs](progress_c_docs.md)

### `bar`

```
#else
 /* progress bar disabled */
#define progress_meter(x) Curl_nop_stmt
```

[↑ Back to docs](progress_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](progress_c_docs.md)

### `been`

```
  case TIMER_POSTQUEUE:
    /* Set when the transfer starts (after potentially having been brought
       back from the waiting queue). It needs to co...
```

[↑ Back to docs](progress_c_docs.md)

### `below`

```
   * 'minimum' is the number of milliseconds 'size' should take to download to
   * stay below 'limit'.
   */
```

[↑ Back to docs](progress_c_docs.md)

### `bigger`

```
      if(amount > CURL_OFF_T_C(4294967) /* 0xffffffff/1000 */)
        /* the 'amount' value is bigger than would fit in 32 bits if
           multipl...
```

[↑ Back to docs](progress_c_docs.md)

### `bit`

```

  /* 16384 petabytes (16 exabytes) is the maximum a 64-bit unsigned number can
     hold, but our data type is signed so 8192PB will be the maximum. ...
```

[↑ Back to docs](progress_c_docs.md)

### `bits`

```
  data->progress.uploaded = 0;
  /* clear all bits except HIDE and HEADERS_OUT */
  data->progress.flags &= PGRS_HIDE|PGRS_HEADERS_OUT;
```

[↑ Back to docs](progress_c_docs.md)

### `bool`

```
/* returns TRUE if it is time to show the progress meter */
static bool progress_calc(struct Curl_easy *data, struct curltime now)
{
```

[↑ Back to docs](progress_c_docs.md)

### `break`

```
    /* mistake filter */
    break;
  case TIMER_STARTOP:
```

[↑ Back to docs](progress_c_docs.md)

### `brought`

```
  case TIMER_POSTQUEUE:
    /* Set when the transfer starts (after potentially having been brought
       back from the waiting queue). It needs to co...
```

[↑ Back to docs](progress_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](progress_c_docs.md)

### `byte`

```
/* Provide a string that is 2 + 1 + 2 + 1 + 2 = 8 letters long (plus the zero
   byte) */
static void time2str(char *r, curl_off_t seconds)
```

[↑ Back to docs](progress_c_docs.md)

### `bytes`

```
   Add suffix k, M, G when suitable... */
static char *max5data(curl_off_t bytes, char *max5)
{
```

[↑ Back to docs](progress_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](progress_c_docs.md)

### `CURLE_OK`

```
  data->progress.downloaded = size;
  return CURLE_OK;
}
```

[↑ Back to docs](progress_c_docs.md)

### `CURL_DISABLE_PROGRESS_METER`

```

#ifndef CURL_DISABLE_PROGRESS_METER
/* Provide a string that is 2 + 1 + 2 + 1 + 2 = 8 letters long (plus the zero
```

[↑ Back to docs](progress_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
    curl_off_t s = (seconds - (h*CURL_OFF_T_C(3600))) - (m*CURL_OFF_T_C(60));
    msnprintf(r, 9, "%2" CURL_FORMAT_CURL_OFF_T ":%02" CURL_FORMAT_CURL_...
```

[↑ Back to docs](progress_c_docs.md)

### `CURL_OFF_T_C`

```
  }
  h = seconds / CURL_OFF_T_C(3600);
  if(h <= CURL_OFF_T_C(99)) {
```

[↑ Back to docs](progress_c_docs.md)

### `CURL_OFF_T_MAX`

```
   */
  if(size < CURL_OFF_T_MAX/1000)
    minimum = (timediff_t) (CURL_OFF_T_C(1000) * size / limit);
```

[↑ Back to docs](progress_c_docs.md)

### `CURL_PROGRESSFUNC_CONTINUE`

```
      Curl_set_in_callback(data, false);
      if(result != CURL_PROGRESSFUNC_CONTINUE) {
        if(result)
```

[↑ Back to docs](progress_c_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_pgrsSetDownloadCounter(struct Curl_easy *data, curl_off_t size)
{
```

[↑ Back to docs](progress_c_docs.md)

### `CURR_TIME`

```
    int countindex; /* amount of seconds stored in the speeder array */
    int nowindex = p->speeder_c% CURR_TIME;
    p->lastshow = now.tv_sec;
```

[↑ Back to docs](progress_c_docs.md)

### `Calculate`

```

      /* Calculate the average speed the last 'span_ms' milliseconds */
      amount = p->speeder[nowindex]- p->speeder[checkindex];
```

[↑ Back to docs](progress_c_docs.md)

### `Calculations`

```

  /* Calculations done at most once a second, unless end is reached */
  if(p->lastshow != now.tv_sec) {
```

[↑ Back to docs](progress_c_docs.md)

### `Callback`

```
        if(result)
          failf(data, "Callback aborted");
        return result;
```

[↑ Back to docs](progress_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](progress_c_docs.md)

### `Curl_easy`

```

int Curl_pgrsDone(struct Curl_easy *data)
{
```

[↑ Back to docs](progress_c_docs.md)

### `Curl_nop_stmt`

```
 /* progress bar disabled */
#define progress_meter(x) Curl_nop_stmt
#endif
```

[↑ Back to docs](progress_c_docs.md)

### `Curl_now`

```
{
  struct curltime now = Curl_now();

```

[↑ Back to docs](progress_c_docs.md)

### `Curl_pgrsDone`

```

int Curl_pgrsDone(struct Curl_easy *data)
{
```

[↑ Back to docs](progress_c_docs.md)

### `Curl_pgrsLimitWaitTime`

```
 */
timediff_t Curl_pgrsLimitWaitTime(curl_off_t cursize,
                                  curl_off_t startsize,
```

[↑ Back to docs](progress_c_docs.md)

### `Curl_pgrsResetTransferSizes`

```
/* reset the known transfer sizes */
void Curl_pgrsResetTransferSizes(struct Curl_easy *data)
{
```

[↑ Back to docs](progress_c_docs.md)

### `Curl_pgrsSetDownloadCounter`

```
 */
CURLcode Curl_pgrsSetDownloadCounter(struct Curl_easy *data, curl_off_t size)
{
```

[↑ Back to docs](progress_c_docs.md)

### `Curl_pgrsSetDownloadSize`

```
{
  Curl_pgrsSetDownloadSize(data, -1);
  Curl_pgrsSetUploadSize(data, -1);
```

[↑ Back to docs](progress_c_docs.md)

### `Curl_pgrsSetUploadCounter`

```
 */
void Curl_pgrsSetUploadCounter(struct Curl_easy *data, curl_off_t size)
{
```

[↑ Back to docs](progress_c_docs.md)

### `Curl_pgrsSetUploadSize`

```
  Curl_pgrsSetDownloadSize(data, -1);
  Curl_pgrsSetUploadSize(data, -1);
}
```

[↑ Back to docs](progress_c_docs.md)

### `Curl_pgrsStartNow`

```

void Curl_pgrsStartNow(struct Curl_easy *data)
{
```

[↑ Back to docs](progress_c_docs.md)

### `Curl_pgrsTime`

```
 *
 * Curl_pgrsTimeWas(). Store the timestamp time at the given label.
 */
```

[↑ Back to docs](progress_c_docs.md)

### `Curl_pgrsTimeWas`

```
 *
 * Curl_pgrsTimeWas(). Store the timestamp time at the given label.
 */
```

[↑ Back to docs](progress_c_docs.md)

### `Curl_pgrsUpdate`

```
  data->progress.lastshow = 0;
  rc = Curl_pgrsUpdate(data); /* the final (forced) update */
  if(rc)
```

[↑ Back to docs](progress_c_docs.md)

### `Curl_pgrsUpdate_nometer`

```
 */
void Curl_pgrsUpdate_nometer(struct Curl_easy *data)
{
```

[↑ Back to docs](progress_c_docs.md)

### `Curl_ratelimit`

```
  data->progress.flags &= PGRS_HIDE|PGRS_HEADERS_OUT;
  Curl_ratelimit(data, data->progress.start);
}
```

[↑ Back to docs](progress_c_docs.md)

### `Curl_set_in_callback`

```
      /* There is a callback set, call that */
      Curl_set_in_callback(data, true);
      result = data->set.fxferinfo(data->set.progress_client,
```

[↑ Back to docs](progress_c_docs.md)

### `Curl_timediff`

```
    data->progress.t_postqueue =
      Curl_timediff_us(timestamp, data->progress.t_startop);
    break;
```

[↑ Back to docs](progress_c_docs.md)

### `Curl_timediff_ceil`

```
   */
  actual = Curl_timediff_ceil(now, start);
  if(actual < minimum) {
```

[↑ Back to docs](progress_c_docs.md)

### `Curl_timediff_us`

```
    data->progress.t_postqueue =
      Curl_timediff_us(timestamp, data->progress.t_startop);
    break;
```

[↑ Back to docs](progress_c_docs.md)

### `Current`

```
            "  %% Total    %% Received %% Xferd  Average Speed   "
            "Time    Time     Time  Current\n"
            "                       ...
```

[↑ Back to docs](progress_c_docs.md)

### `calculating`

```
/*
 * This is used to handle speed limits, calculating how many milliseconds to
 * wait until we are back under the speed limit, if needed.
```

[↑ Back to docs](progress_c_docs.md)

### `calculations`

```
/*
 * Update the timestamp and sizestamp to use for rate limit calculations.
 */
```

[↑ Back to docs](progress_c_docs.md)

### `call`

```
  if(!(data->progress.flags & PGRS_HIDE) &&
     !data->progress.callback)
    /* only output if we do not use a progress callback and we are not
```

[↑ Back to docs](progress_c_docs.md)

### `callback`

```
  if(!(data->progress.flags & PGRS_HIDE) &&
     !data->progress.callback)
    /* only output if we do not use a progress callback and we are not
```

[↑ Back to docs](progress_c_docs.md)

### `callbacks`

```
/*
 * Update all progress, do not do progress meter/callbacks.
 */
```

[↑ Back to docs](progress_c_docs.md)

### `can`

```

  /* 16384 petabytes (16 exabytes) is the maximum a 64-bit unsigned number can
     hold, but our data type is signed so 8192PB will be the maximum. ...
```

[↑ Back to docs](progress_c_docs.md)

### `case`

```
  default:
  case TIMER_NONE:
    /* mistake filter */
```

[↑ Back to docs](progress_c_docs.md)

### `changing`

```
     * This prevents repeated invocations of the function from incorrectly
     * changing the t_starttransfer time.
     */
```

[↑ Back to docs](progress_c_docs.md)

### `char`

```
   byte) */
static void time2str(char *r, curl_off_t seconds)
{
```

[↑ Back to docs](progress_c_docs.md)

### `check`

```

/* check rate limits within this many recent milliseconds, at minimum. */
#define MIN_RATE_LIMIT_PERIOD 3000
```

[↑ Back to docs](progress_c_docs.md)

### `checkindex`

```
    if(countindex) {
      int checkindex;
      timediff_t span_ms;
```

[↑ Back to docs](progress_c_docs.md)

### `clear`

```
  data->progress.uploaded = 0;
  /* clear all bits except HIDE and HEADERS_OUT */
  data->progress.flags &= PGRS_HIDE|PGRS_HEADERS_OUT;
```

[↑ Back to docs](progress_c_docs.md)

### `columns`

```
/* The point of this function would be to return a string of the input data,
   but never longer than 5 columns (+ one zero byte).
   Add suffix k, M,...
```

[↑ Back to docs](progress_c_docs.md)

### `combined`

```
    /* Let's do the "current speed" thing, with the dl + ul speeds
       combined. Store the speed at entry 'nowindex'. */
    p->speeder[ nowindex ]...
```

[↑ Back to docs](progress_c_docs.md)

### `compare`

```

      /* Get the index position to compare with the 'nowindex' position.
         Get the oldest entry possible. While we have less than CURR_TIME
```

[↑ Back to docs](progress_c_docs.md)

### `complete`

```
   pgrsUpdate() - show progress
   pgrsDone() - transfer complete

```

[↑ Back to docs](progress_c_docs.md)

### `computation`

```
 * The way it works is by having a "starting point" (time & amount of data
 * transferred by then) used in the speed computation, to be used instead o...
```

[↑ Back to docs](progress_c_docs.md)

### `connection`

```
       back from the waiting queue). It needs to count from t_startop and not
       t_startsingle since the latter is reset when a connection is brou...
```

[↑ Back to docs](progress_c_docs.md)

### `const`

```
  bool timetoshow = FALSE;
  struct Progress * const p = &data->progress;

```

[↑ Back to docs](progress_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](progress_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](progress_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](progress_c_docs.md)

### `count`

```
    /* Set when the transfer starts (after potentially having been brought
       back from the waiting queue). It needs to count from t_startop and n...
```

[↑ Back to docs](progress_c_docs.md)

### `counted`

```

    /* first of all, we do not do this if there is no counted seconds yet */
    if(countindex) {
```

[↑ Back to docs](progress_c_docs.md)

### `counter`

```

    /* advance our speeder_c counter, which is increased every time we get
       here and we expect it to never wrap as 2^32 is a lot of seconds! */
```

[↑ Back to docs](progress_c_docs.md)

### `countindex`

```
  if(p->lastshow != now.tv_sec) {
    int countindex; /* amount of seconds stored in the speeder array */
    int nowindex = p->speeder_c% CURR_TIME;
```

[↑ Back to docs](progress_c_docs.md)

### `create`

```

  /* create the three time strings */
  time2str(time_left, total_estimate > 0?(total_estimate - timespent):0);
```

[↑ Back to docs](progress_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](progress_c_docs.md)

### `curl_off_t`

```
   byte) */
static void time2str(char *r, curl_off_t seconds)
{
```

[↑ Back to docs](progress_c_docs.md)

### `curl_printf`

```
#include "timeval.h"
#include "curl_printf.h"

```

[↑ Back to docs](progress_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](progress_c_docs.md)

### `curltime`

```
void Curl_pgrsTimeWas(struct Curl_easy *data, timerid timer,
                      struct curltime timestamp)
{
```

[↑ Back to docs](progress_c_docs.md)

### `current`

```
   pgrsSetUploadSize(x) - known expected upload size
   pgrsSetDownloadCounter() - amount of data currently downloaded
   pgrsSetUploadCounter() - amo...
```

[↑ Back to docs](progress_c_docs.md)

### `current_speed`

```
           multiplied with 1000, so we use the double math for this */
        p->current_speed = (curl_off_t)
          ((double)amount/((double)span...
```

[↑ Back to docs](progress_c_docs.md)

### `currently`

```
   pgrsSetUploadSize(x) - known expected upload size
   pgrsSetDownloadCounter() - amount of data currently downloaded
   pgrsSetUploadCounter() - amo...
```

[↑ Back to docs](progress_c_docs.md)

### `cursize`

```
 */
timediff_t Curl_pgrsLimitWaitTime(curl_off_t cursize,
                                  curl_off_t startsize,
```

[↑ Back to docs](progress_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](progress_c_docs.md)

### `Dload`

```
            "Time    Time     Time  Current\n"
            "                                 Dload  Upload   "
            "Total   Spent    Left  Spe...
```

[↑ Back to docs](progress_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](progress_c_docs.md)

### `data`

```

#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](progress_c_docs.md)

### `decimal`

```
  else if(bytes < CURL_OFF_T_C(10000) * ONE_GIGABYTE)
    /* up to 10000GB, display without decimal: XXXXG */
    msnprintf(max5, 6, "%4" CURL_FORMAT_...
```

[↑ Back to docs](progress_c_docs.md)

### `default`

```
  switch(timer) {
  default:
  case TIMER_NONE:
```

[↑ Back to docs](progress_c_docs.md)

### `define`

```
/* check rate limits within this many recent milliseconds, at minimum. */
#define MIN_RATE_LIMIT_PERIOD 3000

```

[↑ Back to docs](progress_c_docs.md)

### `delta`

```
{
  timediff_t *delta = NULL;

```

[↑ Back to docs](progress_c_docs.md)

### `deprecated`

```
      int result;
      /* The older deprecated callback is set, call that */
      Curl_set_in_callback(data, true);
```

[↑ Back to docs](progress_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](progress_c_docs.md)

### `difference`

```
    /* if it downloaded the data faster than the limit, make it wait the
       difference */
    return (minimum - actual);
```

[↑ Back to docs](progress_c_docs.md)

### `disabled`

```
#else
 /* progress bar disabled */
#define progress_meter(x) Curl_nop_stmt
```

[↑ Back to docs](progress_c_docs.md)

### `display`

```
  else if(bytes < CURL_OFF_T_C(10000) * ONE_GIGABYTE)
    /* up to 10000GB, display without decimal: XXXXG */
    msnprintf(max5, 6, "%4" CURL_FORMAT_...
```

[↑ Back to docs](progress_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](progress_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](progress_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](progress_c_docs.md)

### `dl_limit_size`

```
  data->progress.ul_limit_size = 0;
  data->progress.dl_limit_size = 0;
  data->progress.downloaded = 0;
```

[↑ Back to docs](progress_c_docs.md)

### `dl_limit_start`

```
  data->progress.ul_limit_start = data->progress.start;
  data->progress.dl_limit_start = data->progress.start;
  data->progress.ul_limit_size = 0;
```

[↑ Back to docs](progress_c_docs.md)

### `dlestimate`

```
  curl_off_t ulestimate = 0;
  curl_off_t dlestimate = 0;
  curl_off_t total_estimate;
```

[↑ Back to docs](progress_c_docs.md)

### `dlpercen`

```
  char max5[6][10];
  curl_off_t dlpercen = 0;
  curl_off_t ulpercen = 0;
```

[↑ Back to docs](progress_c_docs.md)

### `dlspeed`

```
  p->timespent = Curl_timediff_us(now, p->start);
  p->dlspeed = trspeed(p->downloaded, p->timespent);
  p->ulspeed = trspeed(p->uploaded, p->timespen...
```

[↑ Back to docs](progress_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](progress_c_docs.md)

### `done`

```

  /* Calculations done at most once a second, unless end is reached */
  if(p->lastshow != now.tv_sec) {
```

[↑ Back to docs](progress_c_docs.md)

### `double`

```
        /* the 'amount' value is bigger than would fit in 32 bits if
           multiplied with 1000, so we use the double math for this */
        p-...
```

[↑ Back to docs](progress_c_docs.md)

### `download`

```
   pgrsStartNow() - sets start time
   pgrsSetDownloadSize(x) - known expected download size
   pgrsSetUploadSize(x) - known expected upload size
```

[↑ Back to docs](progress_c_docs.md)

### `downloaded`

```
   pgrsSetUploadSize(x) - known expected upload size
   pgrsSetDownloadCounter() - amount of data currently downloaded
   pgrsSetUploadCounter() - amo...
```

[↑ Back to docs](progress_c_docs.md)


## E

### `each`

```
  case TIMER_STARTSINGLE:
    /* This is set at the start of each single transfer */
    data->progress.t_startsingle = timestamp;
```

[↑ Back to docs](progress_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](progress_c_docs.md)

### `else`

```
  }
  else {
    /* this equals to more than 99 hours, switch to a more suitable output
```

[↑ Back to docs](progress_c_docs.md)

### `end`

```
#include "urldata.h"
#include "sendf.h"
#include "multiif.h"
```

[↑ Back to docs](progress_c_docs.md)

### `endif`

```
}
#endif

```

[↑ Back to docs](progress_c_docs.md)

### `enough`

```
{
  /* do not set a new stamp unless the time since last update is long enough */
  if(data->set.max_recv_speed) {
```

[↑ Back to docs](progress_c_docs.md)

### `entire`

```
 * transfer goes on, to keep getting accurate values (instead of average over
 * the entire transfer).
 *
```

[↑ Back to docs](progress_c_docs.md)

### `entries`

```

    /* figure out how many index entries of data we have stored in our speeder
       array. With N_ENTRIES filled in, we have about N_ENTRIES-1 seco...
```

[↑ Back to docs](progress_c_docs.md)

### `entry`

```
    /* Let's do the "current speed" thing, with the dl + ul speeds
       combined. Store the speed at entry 'nowindex'. */
    p->speeder[ nowindex ]...
```

[↑ Back to docs](progress_c_docs.md)

### `equals`

```
  else {
    /* this equals to more than 99 hours, switch to a more suitable output
       format to fit within the limits. */
```

[↑ Back to docs](progress_c_docs.md)

### `err`

```
     * hidden */
    fprintf(data->set.err, "\n");

```

[↑ Back to docs](progress_c_docs.md)

### `estimate`

```
  char time_spent[10];
  curl_off_t ulestimate = 0;
  curl_off_t dlestimate = 0;
```

[↑ Back to docs](progress_c_docs.md)

### `estimated`

```

  /* Figure out the estimated time of arrival for the upload */
  if((data->progress.flags & PGRS_UL_SIZE_KNOWN) &&
```

[↑ Back to docs](progress_c_docs.md)

### `etc`

```
 *
 * Curl_pgrsTime(). Store the current time at the given label. This fetches a
 * fresh "now" and returns it.
```

[↑ Back to docs](progress_c_docs.md)

### `even`

```
    delta = &data->progress.t_starttransfer;
    /* prevent updating t_starttransfer unless:
     *   1) this is the first time we are setting t_start...
```

[↑ Back to docs](progress_c_docs.md)

### `every`

```

    /* advance our speeder_c counter, which is increased every time we get
       here and we expect it to never wrap as 2^32 is a lot of seconds! */
```

[↑ Back to docs](progress_c_docs.md)

### `exabytes`

```

  /* 16384 petabytes (16 exabytes) is the maximum a 64-bit unsigned number can
     hold, but our data type is signed so 8192PB will be the maximum. ...
```

[↑ Back to docs](progress_c_docs.md)

### `exact`

```

    /* remember the exact time for this moment */
    p->speeder_time [ nowindex ] = now;
```

[↑ Back to docs](progress_c_docs.md)

### `except`

```
  data->progress.uploaded = 0;
  /* clear all bits except HIDE and HEADERS_OUT */
  data->progress.flags &= PGRS_HIDE|PGRS_HEADERS_OUT;
```

[↑ Back to docs](progress_c_docs.md)

### `expect`

```
   pgrsStartNow() - sets start time
   pgrsSetDownloadSize(x) - known expected download size
   pgrsSetUploadSize(x) - known expected upload size
```

[↑ Back to docs](progress_c_docs.md)

### `expected`

```
   pgrsStartNow() - sets start time
   pgrsSetDownloadSize(x) - known expected download size
   pgrsSetUploadSize(x) - known expected upload size
```

[↑ Back to docs](progress_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](progress_c_docs.md)


## F

### `FALSE`

```
{
  bool timetoshow = FALSE;
  struct Progress * const p = &data->progress;
```

[↑ Back to docs](progress_c_docs.md)

### `February`

```

   New proposed interface, 9th of February 2000:

```

[↑ Back to docs](progress_c_docs.md)

### `Figure`

```

      /* Figure out the exact time for the time span */
      span_ms = Curl_timediff(now, p->speeder_time[checkindex]);
```

[↑ Back to docs](progress_c_docs.md)

### `failf`

```
        if(result)
          failf(data, "Callback aborted");
        return result;
```

[↑ Back to docs](progress_c_docs.md)

### `false`

```
    data->progress.t_startsingle = timestamp;
    data->progress.is_t_startransfer_set = false;
    break;
```

[↑ Back to docs](progress_c_docs.md)

### `far`

```
/*
 * Set the number of downloaded bytes so far.
 */
```

[↑ Back to docs](progress_c_docs.md)

### `faster`

```
  if(actual < minimum) {
    /* if it downloaded the data faster than the limit, make it wait the
       difference */
```

[↑ Back to docs](progress_c_docs.md)

### `fetches`

```
 *
 * Curl_pgrsTime(). Store the current time at the given label. This fetches a
 * fresh "now" and returns it.
```

[↑ Back to docs](progress_c_docs.md)

### `fflush`

```
  /* we flush the output stream to make it appear as soon as possible */
  fflush(data->set.err);
}
```

[↑ Back to docs](progress_c_docs.md)

### `figure`

```

    /* figure out how many index entries of data we have stored in our speeder
       array. With N_ENTRIES filled in, we have about N_ENTRIES-1 seco...
```

[↑ Back to docs](progress_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](progress_c_docs.md)

### `filled`

```
    /* figure out how many index entries of data we have stored in our speeder
       array. With N_ENTRIES filled in, we have about N_ENTRIES-1 secon...
```

[↑ Back to docs](progress_c_docs.md)

### `filter`

```
  case TIMER_NONE:
    /* mistake filter */
    break;
```

[↑ Back to docs](progress_c_docs.md)

### `final`

```
  data->progress.lastshow = 0;
  rc = Curl_pgrsUpdate(data); /* the final (forced) update */
  if(rc)
```

[↑ Back to docs](progress_c_docs.md)

### `first`

```
    /* prevent updating t_starttransfer unless:
     *   1) this is the first time we are setting t_starttransfer
     *   2) a redirect has occurred ...
```

[↑ Back to docs](progress_c_docs.md)

### `fit`

```
    /* this equals to more than 99 hours, switch to a more suitable output
       format to fit within the limits. */
    curl_off_t d = seconds / CUR...
```

[↑ Back to docs](progress_c_docs.md)

### `flags`

```

  if(!(data->progress.flags & PGRS_HIDE) &&
     !data->progress.callback)
```

[↑ Back to docs](progress_c_docs.md)

### `flush`

```

  /* we flush the output stream to make it appear as soon as possible */
  fflush(data->set.err);
```

[↑ Back to docs](progress_c_docs.md)

### `for`

```
    /* this equals to more than 99 hours, switch to a more suitable output
       format to fit within the limits. */
    curl_off_t d = seconds / CUR...
```

[↑ Back to docs](progress_c_docs.md)

### `forced`

```
  data->progress.lastshow = 0;
  rc = Curl_pgrsUpdate(data); /* the final (forced) update */
  if(rc)
```

[↑ Back to docs](progress_c_docs.md)

### `format`

```
    /* this equals to more than 99 hours, switch to a more suitable output
       format to fit within the limits. */
    curl_off_t d = seconds / CUR...
```

[↑ Back to docs](progress_c_docs.md)

### `fprintf`

```
     * hidden */
    fprintf(data->set.err, "\n");

```

[↑ Back to docs](progress_c_docs.md)

### `fprogress`

```
    }
    else if(data->set.fprogress) {
      int result;
```

[↑ Back to docs](progress_c_docs.md)

### `fresh`

```
 * Curl_pgrsTime(). Store the current time at the given label. This fetches a
 * fresh "now" and returns it.
 *
```

[↑ Back to docs](progress_c_docs.md)

### `from`

```
    /* Set when the transfer starts (after potentially having been brought
       back from the waiting queue). It needs to count from t_startop and n...
```

[↑ Back to docs](progress_c_docs.md)

### `function`

```

/* The point of this function would be to return a string of the input data,
   but never longer than 5 columns (+ one zero byte).
```

[↑ Back to docs](progress_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](progress_c_docs.md)

### `fxferinfo`

```
  if(!(data->progress.flags & PGRS_HIDE)) {
    if(data->set.fxferinfo) {
      int result;
```

[↑ Back to docs](progress_c_docs.md)


## G

### `Get`

```

      /* Get the index position to compare with the 'nowindex' position.
         Get the oldest entry possible. While we have less than CURR_TIME
```

[↑ Back to docs](progress_c_docs.md)

### `get`

```
 * the start of the transfer. This starting point is regularly moved as
 * transfer goes on, to keep getting accurate values (instead of average over
...
```

[↑ Back to docs](progress_c_docs.md)

### `getting`

```
 * the start of the transfer. This starting point is regularly moved as
 * transfer goes on, to keep getting accurate values (instead of average over
...
```

[↑ Back to docs](progress_c_docs.md)

### `given`

```
 *
 * Curl_pgrsTimeWas(). Store the timestamp time at the given label.
 */
```

[↑ Back to docs](progress_c_docs.md)

### `goes`

```
 * the start of the transfer. This starting point is regularly moved as
 * transfer goes on, to keep getting accurate values (instead of average over
...
```

[↑ Back to docs](progress_c_docs.md)

### `good`

```
  else if(bytes < CURL_OFF_T_C(100) * ONE_MEGABYTE)
    /* 'XX.XM' is good as long as we are less than 100 megs */
    msnprintf(max5, 6, "%2" CURL_FO...
```

[↑ Back to docs](progress_c_docs.md)


## H

### `HEADERS_OUT`

```
  data->progress.uploaded = 0;
  /* clear all bits except HIDE and HEADERS_OUT */
  data->progress.flags &= PGRS_HIDE|PGRS_HEADERS_OUT;
```

[↑ Back to docs](progress_c_docs.md)

### `HIDE`

```

  if(!(data->progress.flags & PGRS_HIDE) &&
     !data->progress.callback)
```

[↑ Back to docs](progress_c_docs.md)

### `handle`

```
/*
 * This is used to handle speed limits, calculating how many milliseconds to
 * wait until we are back under the speed limit, if needed.
```

[↑ Back to docs](progress_c_docs.md)

### `has`

```
     *   1) this is the first time we are setting t_starttransfer
     *   2) a redirect has occurred since the last time t_starttransfer was set
    ...
```

[↑ Back to docs](progress_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](progress_c_docs.md)

### `having`

```
  case TIMER_POSTQUEUE:
    /* Set when the transfer starts (after potentially having been brought
       back from the waiting queue). It needs to co...
```

[↑ Back to docs](progress_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](progress_c_docs.md)

### `headers`

```
            "Total   Spent    Left  Speed\n");
    data->progress.flags |= PGRS_HEADERS_OUT; /* headers are shown */
  }
```

[↑ Back to docs](progress_c_docs.md)

### `here`

```
    /* advance our speeder_c counter, which is increased every time we get
       here and we expect it to never wrap as 2^32 is a lot of seconds! */
...
```

[↑ Back to docs](progress_c_docs.md)

### `hidden`

```
    /* only output if we do not use a progress callback and we are not
     * hidden */
    fprintf(data->set.err, "\n");
```

[↑ Back to docs](progress_c_docs.md)

### `hold`

```
  /* 16384 petabytes (16 exabytes) is the maximum a 64-bit unsigned number can
     hold, but our data type is signed so 8192PB will be the maximum. *...
```

[↑ Back to docs](progress_c_docs.md)

### `hours`

```
  else {
    /* this equals to more than 99 hours, switch to a more suitable output
       format to fit within the limits. */
```

[↑ Back to docs](progress_c_docs.md)

### `how`

```
  else if(bytes < CURL_OFF_T_C(100) * ONE_GIGABYTE)
    /* 10000 MB - 100 GB, we show it as XX.XG */
    msnprintf(max5, 6, "%2" CURL_FORMAT_CURL_OFF_...
```

[↑ Back to docs](progress_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](progress_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](progress_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](progress_c_docs.md)

### `Imagine`

```
       array. With N_ENTRIES filled in, we have about N_ENTRIES-1 seconds of
       transfer. Imagine, after one second we have filled in two entries,...
```

[↑ Back to docs](progress_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_PROGRESS_METER
/* Provide a string that is 2 + 1 + 2 + 1 + 2 = 8 letters long (plus the zero
```

[↑ Back to docs](progress_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](progress_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](progress_c_docs.md)

### `incorrectly`

```
     *   2) a redirect has occurred since the last time t_starttransfer was set
     * This prevents repeated invocations of the function from incorre...
```

[↑ Back to docs](progress_c_docs.md)

### `increased`

```

    /* advance our speeder_c counter, which is increased every time we get
       here and we expect it to never wrap as 2^32 is a lot of seconds! */
```

[↑ Back to docs](progress_c_docs.md)

### `index`

```
  if(p->lastshow != now.tv_sec) {
    int countindex; /* amount of seconds stored in the speeder array */
    int nowindex = p->speeder_c% CURR_TIME;
```

[↑ Back to docs](progress_c_docs.md)

### `input`

```

/* The point of this function would be to return a string of the input data,
   but never longer than 5 columns (+ one zero byte).
```

[↑ Back to docs](progress_c_docs.md)

### `instead`

```
 * The way it works is by having a "starting point" (time & amount of data
 * transferred by then) used in the speed computation, to be used instead o...
```

[↑ Back to docs](progress_c_docs.md)

### `int`

```
#include "timeval.h"
#include "curl_printf.h"

```

[↑ Back to docs](progress_c_docs.md)

### `interface`

```

   New proposed interface, 9th of February 2000:

```

[↑ Back to docs](progress_c_docs.md)

### `invocations`

```
     *   2) a redirect has occurred since the last time t_starttransfer was set
     * This prevents repeated invocations of the function from incorre...
```

[↑ Back to docs](progress_c_docs.md)

### `is_t_startransfer_set`

```
    data->progress.t_startsingle = timestamp;
    data->progress.is_t_startransfer_set = false;
    break;
```

[↑ Back to docs](progress_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](progress_c_docs.md)

### `keep`

```
 * the start of the transfer. This starting point is regularly moved as
 * transfer goes on, to keep getting accurate values (instead of average over
...
```

[↑ Back to docs](progress_c_docs.md)

### `known`

```
   pgrsStartNow() - sets start time
   pgrsSetDownloadSize(x) - known expected download size
   pgrsSetUploadSize(x) - known expected upload size
```

[↑ Back to docs](progress_c_docs.md)


## L

### `Left`

```
            "                                 Dload  Upload   "
            "Total   Spent    Left  Speed\n");
    data->progress.flags |= PGRS_HEADER...
```

[↑ Back to docs](progress_c_docs.md)

### `Let`

```

    /* Let's do the "current speed" thing, with the dl + ul speeds
       combined. Store the speed at entry 'nowindex'. */
```

[↑ Back to docs](progress_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](progress_c_docs.md)

### `label`

```
 *
 * Curl_pgrsTimeWas(). Store the timestamp time at the given label.
 */
```

[↑ Back to docs](progress_c_docs.md)

### `last`

```
  int rc;
  data->progress.lastshow = 0;
  rc = Curl_pgrsUpdate(data); /* the final (forced) update */
```

[↑ Back to docs](progress_c_docs.md)

### `lastshow`

```
  int rc;
  data->progress.lastshow = 0;
  rc = Curl_pgrsUpdate(data); /* the final (forced) update */
```

[↑ Back to docs](progress_c_docs.md)

### `latter`

```
       back from the waiting queue). It needs to count from t_startop and not
       t_startsingle since the latter is reset when a connection is brou...
```

[↑ Back to docs](progress_c_docs.md)

### `least`

```
    if(us < 1)
      us = 1; /* make sure at least one microsecond passed */
    *delta += us;
```

[↑ Back to docs](progress_c_docs.md)

### `left`

```
  curl_off_t total_expected_transfer;
  char time_left[10];
  char time_total[10];
```

[↑ Back to docs](progress_c_docs.md)

### `less`

```
  else if(bytes < CURL_OFF_T_C(100) * ONE_MEGABYTE)
    /* 'XX.XM' is good as long as we are less than 100 megs */
    msnprintf(max5, 6, "%2" CURL_FO...
```

[↑ Back to docs](progress_c_docs.md)

### `letters`

```
#ifndef CURL_DISABLE_PROGRESS_METER
/* Provide a string that is 2 + 1 + 2 + 1 + 2 = 8 letters long (plus the zero
   byte) */
```

[↑ Back to docs](progress_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](progress_c_docs.md)

### `limit`

```

/* check rate limits within this many recent milliseconds, at minimum. */
#define MIN_RATE_LIMIT_PERIOD 3000
```

[↑ Back to docs](progress_c_docs.md)

### `limits`

```

/* check rate limits within this many recent milliseconds, at minimum. */
#define MIN_RATE_LIMIT_PERIOD 3000
```

[↑ Back to docs](progress_c_docs.md)

### `long`

```
#ifndef CURL_DISABLE_PROGRESS_METER
/* Provide a string that is 2 + 1 + 2 + 1 + 2 = 8 letters long (plus the zero
   byte) */
```

[↑ Back to docs](progress_c_docs.md)

### `longer`

```
/* The point of this function would be to return a string of the input data,
   but never longer than 5 columns (+ one zero byte).
   Add suffix k, M,...
```

[↑ Back to docs](progress_c_docs.md)

### `lot`

```
    /* advance our speeder_c counter, which is increased every time we get
       here and we expect it to never wrap as 2^32 is a lot of seconds! */
...
```

[↑ Back to docs](progress_c_docs.md)


## M

### `MIN_RATE_LIMIT_PERIOD`

```
/* check rate limits within this many recent milliseconds, at minimum. */
#define MIN_RATE_LIMIT_PERIOD 3000

```

[↑ Back to docs](progress_c_docs.md)

### `MUST`

```
      if(0 == span_ms)
        span_ms = 1; /* at least one millisecond MUST have passed */

```

[↑ Back to docs](progress_c_docs.md)

### `make`

```
    if(us < 1)
      us = 1; /* make sure at least one microsecond passed */
    *delta += us;
```

[↑ Back to docs](progress_c_docs.md)

### `many`

```

/* check rate limits within this many recent milliseconds, at minimum. */
#define MIN_RATE_LIMIT_PERIOD 3000
```

[↑ Back to docs](progress_c_docs.md)

### `math`

```
        /* the 'amount' value is bigger than would fit in 32 bits if
           multiplied with 1000, so we use the double math for this */
        p-...
```

[↑ Back to docs](progress_c_docs.md)

### `max5`

```
   Add suffix k, M, G when suitable... */
static char *max5data(curl_off_t bytes, char *max5)
{
```

[↑ Back to docs](progress_c_docs.md)

### `max5data`

```
   Add suffix k, M, G when suitable... */
static char *max5data(curl_off_t bytes, char *max5)
{
```

[↑ Back to docs](progress_c_docs.md)

### `max_recv_speed`

```
  /* do not set a new stamp unless the time since last update is long enough */
  if(data->set.max_recv_speed) {
    if(Curl_timediff(now, data->progr...
```

[↑ Back to docs](progress_c_docs.md)

### `max_send_speed`

```
  }
  if(data->set.max_send_speed) {
    if(Curl_timediff(now, data->progress.ul_limit_start) >=
```

[↑ Back to docs](progress_c_docs.md)

### `maximum`

```

  /* 16384 petabytes (16 exabytes) is the maximum a 64-bit unsigned number can
     hold, but our data type is signed so 8192PB will be the maximum. ...
```

[↑ Back to docs](progress_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](progress_c_docs.md)

### `megs`

```
  else if(bytes < CURL_OFF_T_C(100) * ONE_MEGABYTE)
    /* 'XX.XM' is good as long as we are less than 100 megs */
    msnprintf(max5, 6, "%2" CURL_FO...
```

[↑ Back to docs](progress_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](progress_c_docs.md)

### `meter`

```

  data->progress.speeder_c = 0; /* reset the progress meter display */
  return 0;
```

[↑ Back to docs](progress_c_docs.md)

### `microsecond`

```
    if(us < 1)
      us = 1; /* make sure at least one microsecond passed */
    *delta += us;
```

[↑ Back to docs](progress_c_docs.md)

### `microseconds`

```
static curl_off_t trspeed(curl_off_t size, /* number of bytes */
                          curl_off_t us)   /* microseconds */
{
```

[↑ Back to docs](progress_c_docs.md)

### `millisecond`

```

/* check rate limits within this many recent milliseconds, at minimum. */
#define MIN_RATE_LIMIT_PERIOD 3000
```

[↑ Back to docs](progress_c_docs.md)

### `milliseconds`

```

/* check rate limits within this many recent milliseconds, at minimum. */
#define MIN_RATE_LIMIT_PERIOD 3000
```

[↑ Back to docs](progress_c_docs.md)

### `minimum`

```

/* check rate limits within this many recent milliseconds, at minimum. */
#define MIN_RATE_LIMIT_PERIOD 3000
```

[↑ Back to docs](progress_c_docs.md)

### `mistake`

```
  case TIMER_NONE:
    /* mistake filter */
    break;
```

[↑ Back to docs](progress_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](progress_c_docs.md)

### `moment`

```

    /* remember the exact time for this moment */
    p->speeder_time [ nowindex ] = now;
```

[↑ Back to docs](progress_c_docs.md)

### `more`

```
  else {
    /* this equals to more than 99 hours, switch to a more suitable output
       format to fit within the limits. */
```

[↑ Back to docs](progress_c_docs.md)

### `most`

```

  /* Calculations done at most once a second, unless end is reached */
  if(p->lastshow != now.tv_sec) {
```

[↑ Back to docs](progress_c_docs.md)

### `moved`

```
 * transferred by then) used in the speed computation, to be used instead of
 * the start of the transfer. This starting point is regularly moved as
 ...
```

[↑ Back to docs](progress_c_docs.md)

### `msnprintf`

```
    curl_off_t s = (seconds - (h*CURL_OFF_T_C(3600))) - (m*CURL_OFF_T_C(60));
    msnprintf(r, 9, "%2" CURL_FORMAT_CURL_OFF_T ":%02" CURL_FORMAT_CURL_...
```

[↑ Back to docs](progress_c_docs.md)

### `much`

```

  /* We have transferred this much so far */
  total_transfer = data->progress.downloaded + data->progress.uploaded;
```

[↑ Back to docs](progress_c_docs.md)

### `multiif`

```
#include "sendf.h"
#include "multiif.h"
#include "progress.h"
```

[↑ Back to docs](progress_c_docs.md)

### `multiplied`

```
        /* the 'amount' value is bigger than would fit in 32 bits if
           multiplied with 1000, so we use the double math for this */
        p-...
```

[↑ Back to docs](progress_c_docs.md)


## N

### `NULL`

```
{
  timediff_t *delta = NULL;

```

[↑ Back to docs](progress_c_docs.md)

### `N_ENTRIES`

```
    /* figure out how many index entries of data we have stored in our speeder
       array. With N_ENTRIES filled in, we have about N_ENTRIES-1 secon...
```

[↑ Back to docs](progress_c_docs.md)

### `New`

```

   New proposed interface, 9th of February 2000:

```

[↑ Back to docs](progress_c_docs.md)

### `Now`

```

   pgrsStartNow() - sets start time
   pgrsSetDownloadSize(x) - known expected download size
```

[↑ Back to docs](progress_c_docs.md)

### `needed`

```
 * This is used to handle speed limits, calculating how many milliseconds to
 * wait until we are back under the speed limit, if needed.
 *
```

[↑ Back to docs](progress_c_docs.md)

### `needs`

```
    /* Set when the transfer starts (after potentially having been brought
       back from the waiting queue). It needs to count from t_startop and n...
```

[↑ Back to docs](progress_c_docs.md)

### `never`

```
/* The point of this function would be to return a string of the input data,
   but never longer than 5 columns (+ one zero byte).
   Add suffix k, M,...
```

[↑ Back to docs](progress_c_docs.md)

### `new`

```
{
  /* do not set a new stamp unless the time since last update is long enough */
  if(data->set.max_recv_speed) {
```

[↑ Back to docs](progress_c_docs.md)

### `normal`

```
  case TIMER_POSTRANSFER:
    /* this is the normal end-of-transfer thing */
    break;
```

[↑ Back to docs](progress_c_docs.md)

### `not`

```
     !data->progress.callback)
    /* only output if we do not use a progress callback and we are not
     * hidden */
```

[↑ Back to docs](progress_c_docs.md)

### `now`

```
   pgrsStartNow() - sets start time
   pgrsSetDownloadSize(x) - known expected download size
   pgrsSetUploadSize(x) - known expected upload size
```

[↑ Back to docs](progress_c_docs.md)

### `nowindex`

```
    int countindex; /* amount of seconds stored in the speeder array */
    int nowindex = p->speeder_c% CURR_TIME;
    p->lastshow = now.tv_sec;
```

[↑ Back to docs](progress_c_docs.md)

### `number`

```

  /* 16384 petabytes (16 exabytes) is the maximum a 64-bit unsigned number can
     hold, but our data type is signed so 8192PB will be the maximum. ...
```

[↑ Back to docs](progress_c_docs.md)


## O

### `ONE_GIGABYTE`

```
#define ONE_MEGABYTE (CURL_OFF_T_C(1024) * ONE_KILOBYTE)
#define ONE_GIGABYTE (CURL_OFF_T_C(1024) * ONE_MEGABYTE)
#define ONE_TERABYTE (CURL_OFF_T_C(1...
```

[↑ Back to docs](progress_c_docs.md)

### `ONE_KILOBYTE`

```
{
#define ONE_KILOBYTE  CURL_OFF_T_C(1024)
#define ONE_MEGABYTE (CURL_OFF_T_C(1024) * ONE_KILOBYTE)
```

[↑ Back to docs](progress_c_docs.md)

### `ONE_MEGABYTE`

```
#define ONE_KILOBYTE  CURL_OFF_T_C(1024)
#define ONE_MEGABYTE (CURL_OFF_T_C(1024) * ONE_KILOBYTE)
#define ONE_GIGABYTE (CURL_OFF_T_C(1024) * ONE_MEGAB...
```

[↑ Back to docs](progress_c_docs.md)

### `ONE_PETABYTE`

```
#define ONE_TERABYTE (CURL_OFF_T_C(1024) * ONE_GIGABYTE)
#define ONE_PETABYTE (CURL_OFF_T_C(1024) * ONE_TERABYTE)

```

[↑ Back to docs](progress_c_docs.md)

### `ONE_TERABYTE`

```
#define ONE_GIGABYTE (CURL_OFF_T_C(1024) * ONE_MEGABYTE)
#define ONE_TERABYTE (CURL_OFF_T_C(1024) * ONE_GIGABYTE)
#define ONE_PETABYTE (CURL_OFF_T_C(1...
```

[↑ Back to docs](progress_c_docs.md)

### `occurred`

```
     *   1) this is the first time we are setting t_starttransfer
     *   2) a redirect has occurred since the last time t_starttransfer was set
    ...
```

[↑ Back to docs](progress_c_docs.md)

### `older`

```
      int result;
      /* The older deprecated callback is set, call that */
      Curl_set_in_callback(data, true);
```

[↑ Back to docs](progress_c_docs.md)

### `oldest`

```
      /* Get the index position to compare with the 'nowindex' position.
         Get the oldest entry possible. While we have less than CURR_TIME
   ...
```

[↑ Back to docs](progress_c_docs.md)

### `once`

```

  /* Calculations done at most once a second, unless end is reached */
  if(p->lastshow != now.tv_sec) {
```

[↑ Back to docs](progress_c_docs.md)

### `one`

```
/* The point of this function would be to return a string of the input data,
   but never longer than 5 columns (+ one zero byte).
   Add suffix k, M,...
```

[↑ Back to docs](progress_c_docs.md)

### `only`

```
     !data->progress.callback)
    /* only output if we do not use a progress callback and we are not
     * hidden */
```

[↑ Back to docs](progress_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](progress_c_docs.md)

### `our`

```
  else {
    /* this equals to more than 99 hours, switch to a more suitable output
       format to fit within the limits. */
```

[↑ Back to docs](progress_c_docs.md)

### `out`

```
  else {
    /* this equals to more than 99 hours, switch to a more suitable output
       format to fit within the limits. */
```

[↑ Back to docs](progress_c_docs.md)

### `output`

```
  else {
    /* this equals to more than 99 hours, switch to a more suitable output
       format to fit within the limits. */
```

[↑ Back to docs](progress_c_docs.md)

### `over`

```
 * the start of the transfer. This starting point is regularly moved as
 * transfer goes on, to keep getting accurate values (instead of average over
...
```

[↑ Back to docs](progress_c_docs.md)


## P

### `PGRS_DL_SIZE_KNOWN`

```
    data->progress.size_dl = size;
    data->progress.flags |= PGRS_DL_SIZE_KNOWN;
  }
```

[↑ Back to docs](progress_c_docs.md)

### `PGRS_HEADERS_OUT`

```
  /* clear all bits except HIDE and HEADERS_OUT */
  data->progress.flags &= PGRS_HIDE|PGRS_HEADERS_OUT;
  Curl_ratelimit(data, data->progress.start);
```

[↑ Back to docs](progress_c_docs.md)

### `PGRS_HIDE`

```

  if(!(data->progress.flags & PGRS_HIDE) &&
     !data->progress.callback)
```

[↑ Back to docs](progress_c_docs.md)

### `PGRS_UL_SIZE_KNOWN`

```
    data->progress.size_ul = size;
    data->progress.flags |= PGRS_UL_SIZE_KNOWN;
  }
```

[↑ Back to docs](progress_c_docs.md)

### `Progress`

```
  bool timetoshow = FALSE;
  struct Progress * const p = &data->progress;

```

[↑ Back to docs](progress_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](progress_c_docs.md)

### `Provide`

```
#ifndef CURL_DISABLE_PROGRESS_METER
/* Provide a string that is 2 + 1 + 2 + 1 + 2 = 8 letters long (plus the zero
   byte) */
```

[↑ Back to docs](progress_c_docs.md)

### `p`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](progress_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](progress_c_docs.md)

### `passed`

```
    if(us < 1)
      us = 1; /* make sure at least one microsecond passed */
    *delta += us;
```

[↑ Back to docs](progress_c_docs.md)

### `pending`

```
       t_startsingle since the latter is reset when a connection is brought
       back from the pending queue. */
    data->progress.t_postqueue =
```

[↑ Back to docs](progress_c_docs.md)

### `percentage`

```

  /* Get the percentage of data transferred so far */
  if(total_expected_transfer > CURL_OFF_T_C(10000))
```

[↑ Back to docs](progress_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](progress_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](progress_c_docs.md)

### `petabytes`

```

  /* 16384 petabytes (16 exabytes) is the maximum a 64-bit unsigned number can
     hold, but our data type is signed so 8192PB will be the maximum. ...
```

[↑ Back to docs](progress_c_docs.md)

### `pgrsupdate`

```
 */
static int pgrsupdate(struct Curl_easy *data, bool showprogress)
{
```

[↑ Back to docs](progress_c_docs.md)

### `plus`

```
#ifndef CURL_DISABLE_PROGRESS_METER
/* Provide a string that is 2 + 1 + 2 + 1 + 2 = 8 letters long (plus the zero
   byte) */
```

[↑ Back to docs](progress_c_docs.md)

### `point`

```

/* The point of this function would be to return a string of the input data,
   but never longer than 5 columns (+ one zero byte).
```

[↑ Back to docs](progress_c_docs.md)

### `position`

```

      /* Get the index position to compare with the 'nowindex' position.
         Get the oldest entry possible. While we have less than CURR_TIME
```

[↑ Back to docs](progress_c_docs.md)

### `possible`

```
      /* Get the index position to compare with the 'nowindex' position.
         Get the oldest entry possible. While we have less than CURR_TIME
   ...
```

[↑ Back to docs](progress_c_docs.md)

### `potentially`

```
  case TIMER_POSTQUEUE:
    /* Set when the transfer starts (after potentially having been brought
       back from the waiting queue). It needs to co...
```

[↑ Back to docs](progress_c_docs.md)

### `prevent`

```
    delta = &data->progress.t_starttransfer;
    /* prevent updating t_starttransfer unless:
     *   1) this is the first time we are setting t_start...
```

[↑ Back to docs](progress_c_docs.md)

### `prevents`

```
     *   2) a redirect has occurred since the last time t_starttransfer was set
     * This prevents repeated invocations of the function from incorre...
```

[↑ Back to docs](progress_c_docs.md)

### `progress`

```
#include "multiif.h"
#include "progress.h"
#include "timeval.h"
```

[↑ Back to docs](progress_c_docs.md)

### `progress_calc`

```
/* returns TRUE if it is time to show the progress meter */
static bool progress_calc(struct Curl_easy *data, struct curltime now)
{
```

[↑ Back to docs](progress_c_docs.md)

### `progress_client`

```
      Curl_set_in_callback(data, true);
      result = data->set.fxferinfo(data->set.progress_client,
                                   data->progres...
```

[↑ Back to docs](progress_c_docs.md)

### `progress_meter`

```
#ifndef CURL_DISABLE_PROGRESS_METER
static void progress_meter(struct Curl_easy *data)
{
```

[↑ Back to docs](progress_c_docs.md)

### `proposed`

```

   New proposed interface, 9th of February 2000:

```

[↑ Back to docs](progress_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](progress_c_docs.md)


## Q

### `queue`

```
    /* Set when the transfer starts (after potentially having been brought
       back from the waiting queue). It needs to count from t_startop and n...
```

[↑ Back to docs](progress_c_docs.md)


## R

### `Received`

```
    fprintf(data->set.err,
            "  %% Total    %% Received %% Xferd  Average Speed   "
            "Time    Time     Time  Current\n"
```

[↑ Back to docs](progress_c_docs.md)

### `Resuming`

```
      fprintf(data->set.err,
              "** Resuming transfer from byte position %"
              CURL_FORMAT_CURL_OFF_T "\n", data->state.resume_f...
```

[↑ Back to docs](progress_c_docs.md)

### `Returns`

```
 *
 * Returns 0 if no waiting is needed or when no waiting is needed but the
 * starting point should be reset (to current); or the number of millisec...
```

[↑ Back to docs](progress_c_docs.md)

### `rate`

```

/* check rate limits within this many recent milliseconds, at minimum. */
#define MIN_RATE_LIMIT_PERIOD 3000
```

[↑ Back to docs](progress_c_docs.md)

### `rcvd`

```
          max5data(total_expected_transfer, max5[2]),   /* total size */
          dlpercen,      /* 3 letters */                /* rcvd % */
        ...
```

[↑ Back to docs](progress_c_docs.md)

### `reached`

```

  /* Calculations done at most once a second, unless end is reached */
  if(p->lastshow != now.tv_sec) {
```

[↑ Back to docs](progress_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](progress_c_docs.md)

### `recent`

```

/* check rate limits within this many recent milliseconds, at minimum. */
#define MIN_RATE_LIMIT_PERIOD 3000
```

[↑ Back to docs](progress_c_docs.md)

### `redirect`

```
     *   1) this is the first time we are setting t_starttransfer
     *   2) a redirect has occurred since the last time t_starttransfer was set
    ...
```

[↑ Back to docs](progress_c_docs.md)

### `regularly`

```
 * transferred by then) used in the speed computation, to be used instead of
 * the start of the transfer. This starting point is regularly moved as
 ...
```

[↑ Back to docs](progress_c_docs.md)

### `remain`

```
         Get the oldest entry possible. While we have less than CURR_TIME
         entries, the first entry will remain the oldest. */
      checkinde...
```

[↑ Back to docs](progress_c_docs.md)

### `remember`

```

    /* remember the exact time for this moment */
    p->speeder_time [ nowindex ] = now;
```

[↑ Back to docs](progress_c_docs.md)

### `repeated`

```
     *   2) a redirect has occurred since the last time t_starttransfer was set
     * This prevents repeated invocations of the function from incorre...
```

[↑ Back to docs](progress_c_docs.md)

### `reset`

```

  data->progress.speeder_c = 0; /* reset the progress meter display */
  return 0;
```

[↑ Back to docs](progress_c_docs.md)

### `result`

```
    if(data->set.fxferinfo) {
      int result;
      /* There is a callback set, call that */
```

[↑ Back to docs](progress_c_docs.md)

### `resume_from`

```
  if(!(data->progress.flags & PGRS_HEADERS_OUT)) {
    if(data->state.resume_from) {
      fprintf(data->set.err,
```

[↑ Back to docs](progress_c_docs.md)

### `return`

```
    strcpy(r, "--:--:--");
    return;
  }
```

[↑ Back to docs](progress_c_docs.md)

### `returned`

```
/*
 * Curl_pgrsUpdate() returns 0 for success or the value returned by the
 * progress callback!
```

[↑ Back to docs](progress_c_docs.md)

### `returns`

```
 * Curl_pgrsTime(). Store the current time at the given label. This fetches a
 * fresh "now" and returns it.
 *
```

[↑ Back to docs](progress_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](progress_c_docs.md)

### `Set`

```
   pgrsStartNow() - sets start time
   pgrsSetDownloadSize(x) - known expected download size
   pgrsSetUploadSize(x) - known expected upload size
```

[↑ Back to docs](progress_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](progress_c_docs.md)

### `Speed`

```
    fprintf(data->set.err,
            "  %% Total    %% Received %% Xferd  Average Speed   "
            "Time    Time     Time  Current\n"
```

[↑ Back to docs](progress_c_docs.md)

### `Spent`

```
            "                                 Dload  Upload   "
            "Total   Spent    Left  Speed\n");
    data->progress.flags |= PGRS_HEADER...
```

[↑ Back to docs](progress_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](progress_c_docs.md)

### `Store`

```
 *
 * Curl_pgrsTimeWas(). Store the timestamp time at the given label.
 */
```

[↑ Back to docs](progress_c_docs.md)

### `second`

```

/* check rate limits within this many recent milliseconds, at minimum. */
#define MIN_RATE_LIMIT_PERIOD 3000
```

[↑ Back to docs](progress_c_docs.md)

### `seconds`

```

/* check rate limits within this many recent milliseconds, at minimum. */
#define MIN_RATE_LIMIT_PERIOD 3000
```

[↑ Back to docs](progress_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](progress_c_docs.md)

### `sendf`

```
#include "urldata.h"
#include "sendf.h"
#include "multiif.h"
```

[↑ Back to docs](progress_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](progress_c_docs.md)

### `sets`

```

   pgrsStartNow() - sets start time
   pgrsSetDownloadSize(x) - known expected download size
```

[↑ Back to docs](progress_c_docs.md)

### `setting`

```
    /* prevent updating t_starttransfer unless:
     *   1) this is the first time we are setting t_starttransfer
     *   2) a redirect has occurred ...
```

[↑ Back to docs](progress_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](progress_c_docs.md)

### `show`

```
  else if(bytes < CURL_OFF_T_C(100) * ONE_GIGABYTE)
    /* 10000 MB - 100 GB, we show it as XX.XG */
    msnprintf(max5, 6, "%2" CURL_FORMAT_CURL_OFF_...
```

[↑ Back to docs](progress_c_docs.md)

### `shown`

```
            "Total   Spent    Left  Speed\n");
    data->progress.flags |= PGRS_HEADERS_OUT; /* headers are shown */
  }
```

[↑ Back to docs](progress_c_docs.md)

### `showprogress`

```
 */
static int pgrsupdate(struct Curl_easy *data, bool showprogress)
{
```

[↑ Back to docs](progress_c_docs.md)

### `signed`

```

  /* 16384 petabytes (16 exabytes) is the maximum a 64-bit unsigned number can
     hold, but our data type is signed so 8192PB will be the maximum. ...
```

[↑ Back to docs](progress_c_docs.md)

### `since`

```
       back from the waiting queue). It needs to count from t_startop and not
       t_startsingle since the latter is reset when a connection is brou...
```

[↑ Back to docs](progress_c_docs.md)

### `single`

```
  case TIMER_STARTSINGLE:
    /* This is set at the start of each single transfer */
    data->progress.t_startsingle = timestamp;
```

[↑ Back to docs](progress_c_docs.md)

### `size`

```
   pgrsStartNow() - sets start time
   pgrsSetDownloadSize(x) - known expected download size
   pgrsSetUploadSize(x) - known expected upload size
```

[↑ Back to docs](progress_c_docs.md)

### `size_dl`

```
  if(size >= 0) {
    data->progress.size_dl = size;
    data->progress.flags |= PGRS_DL_SIZE_KNOWN;
```

[↑ Back to docs](progress_c_docs.md)

### `size_ul`

```
  if(size >= 0) {
    data->progress.size_ul = size;
    data->progress.flags |= PGRS_UL_SIZE_KNOWN;
```

[↑ Back to docs](progress_c_docs.md)

### `sizes`

```

/* reset the known transfer sizes */
void Curl_pgrsResetTransferSizes(struct Curl_easy *data)
```

[↑ Back to docs](progress_c_docs.md)

### `sizestamp`

```
/*
 * Update the timestamp and sizestamp to use for rate limit calculations.
 */
```

[↑ Back to docs](progress_c_docs.md)

### `slower`

```

  /* Now figure out which of them is slower and use that one for the
     total estimate! */
```

[↑ Back to docs](progress_c_docs.md)

### `small`

```
      else
        /* the 'amount' value is small enough to fit within 32 bits even
           when multiplied with 1000 */
```

[↑ Back to docs](progress_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](progress_c_docs.md)

### `soon`

```

  /* we flush the output stream to make it appear as soon as possible */
  fflush(data->set.err);
```

[↑ Back to docs](progress_c_docs.md)

### `span`

```
      int checkindex;
      timediff_t span_ms;
      curl_off_t amount;
```

[↑ Back to docs](progress_c_docs.md)

### `span_ms`

```
      int checkindex;
      timediff_t span_ms;
      curl_off_t amount;
```

[↑ Back to docs](progress_c_docs.md)

### `speed`

```

  data->progress.speeder_c = 0; /* reset the progress meter display */
  return 0;
```

[↑ Back to docs](progress_c_docs.md)

### `speeder`

```

  data->progress.speeder_c = 0; /* reset the progress meter display */
  return 0;
```

[↑ Back to docs](progress_c_docs.md)

### `speeder_c`

```

  data->progress.speeder_c = 0; /* reset the progress meter display */
  return 0;
```

[↑ Back to docs](progress_c_docs.md)

### `speeder_time`

```
    /* remember the exact time for this moment */
    p->speeder_time [ nowindex ] = now;

```

[↑ Back to docs](progress_c_docs.md)

### `speeds`

```

    /* Let's do the "current speed" thing, with the dl + ul speeds
       combined. Store the speed at entry 'nowindex'. */
```

[↑ Back to docs](progress_c_docs.md)

### `spent`

```

  /* The time spent so far (from the start) in microseconds */
  p->timespent = Curl_timediff_us(now, p->start);
```

[↑ Back to docs](progress_c_docs.md)

### `stamp`

```
 *
 * Curl_pgrsTimeWas(). Store the timestamp time at the given label.
 */
```

[↑ Back to docs](progress_c_docs.md)

### `start`

```

   pgrsStartNow() - sets start time
   pgrsSetDownloadSize(x) - known expected download size
```

[↑ Back to docs](progress_c_docs.md)

### `starting`

```
 *
 * The way it works is by having a "starting point" (time & amount of data
 * transferred by then) used in the speed computation, to be used instea...
```

[↑ Back to docs](progress_c_docs.md)

### `starts`

```
    /* This is set at the start of each single transfer */
    data->progress.t_startsingle = timestamp;
    data->progress.is_t_startransfer_set = fa...
```

[↑ Back to docs](progress_c_docs.md)

### `startsize`

```
timediff_t Curl_pgrsLimitWaitTime(curl_off_t cursize,
                                  curl_off_t startsize,
                                  curl_o...
```

[↑ Back to docs](progress_c_docs.md)

### `state`

```
  if(!(data->progress.flags & PGRS_HEADERS_OUT)) {
    if(data->state.resume_from) {
      fprintf(data->set.err,
```

[↑ Back to docs](progress_c_docs.md)

### `static`

```
   byte) */
static void time2str(char *r, curl_off_t seconds)
{
```

[↑ Back to docs](progress_c_docs.md)

### `stay`

```
   * 'minimum' is the number of milliseconds 'size' should take to download to
   * stay below 'limit'.
   */
```

[↑ Back to docs](progress_c_docs.md)

### `stored`

```
  if(p->lastshow != now.tv_sec) {
    int countindex; /* amount of seconds stored in the speeder array */
    int nowindex = p->speeder_c% CURR_TIME;
```

[↑ Back to docs](progress_c_docs.md)

### `strcpy`

```
  if(seconds <= 0) {
    strcpy(r, "--:--:--");
    return;
```

[↑ Back to docs](progress_c_docs.md)

### `stream`

```

  /* we flush the output stream to make it appear as soon as possible */
  fflush(data->set.err);
```

[↑ Back to docs](progress_c_docs.md)

### `string`

```
#ifndef CURL_DISABLE_PROGRESS_METER
/* Provide a string that is 2 + 1 + 2 + 1 + 2 = 8 letters long (plus the zero
   byte) */
```

[↑ Back to docs](progress_c_docs.md)

### `strings`

```

  /* create the three time strings */
  time2str(time_left, total_estimate > 0?(total_estimate - timespent):0);
```

[↑ Back to docs](progress_c_docs.md)

### `struct`

```

int Curl_pgrsDone(struct Curl_easy *data)
{
```

[↑ Back to docs](progress_c_docs.md)

### `success`

```
/*
 * Curl_pgrsUpdate() returns 0 for success or the value returned by the
 * progress callback!
```

[↑ Back to docs](progress_c_docs.md)

### `suffix`

```
   but never longer than 5 columns (+ one zero byte).
   Add suffix k, M, G when suitable... */
static char *max5data(curl_off_t bytes, char *max5)
```

[↑ Back to docs](progress_c_docs.md)

### `suitable`

```
  else {
    /* this equals to more than 99 hours, switch to a more suitable output
       format to fit within the limits. */
```

[↑ Back to docs](progress_c_docs.md)

### `sure`

```
    if(us < 1)
      us = 1; /* make sure at least one microsecond passed */
    *delta += us;
```

[↑ Back to docs](progress_c_docs.md)

### `switch`

```
  else {
    /* this equals to more than 99 hours, switch to a more suitable output
       format to fit within the limits. */
```

[↑ Back to docs](progress_c_docs.md)


## T

### `TIMEDIFF_T_MAX`

```
    minimum = (timediff_t) (size / limit);
    if(minimum < TIMEDIFF_T_MAX/1000)
      minimum *= 1000;
```

[↑ Back to docs](progress_c_docs.md)

### `TIMER_APPCONNECT`

```
    break;
  case TIMER_APPCONNECT:
    delta = &data->progress.t_appconnect;
```

[↑ Back to docs](progress_c_docs.md)

### `TIMER_CONNECT`

```
    break;
  case TIMER_CONNECT:
    delta = &data->progress.t_connect;
```

[↑ Back to docs](progress_c_docs.md)

### `TIMER_NAMELOOKUP`

```
    break;
  case TIMER_NAMELOOKUP:
    delta = &data->progress.t_nslookup;
```

[↑ Back to docs](progress_c_docs.md)

### `TIMER_NONE`

```
  default:
  case TIMER_NONE:
    /* mistake filter */
```

[↑ Back to docs](progress_c_docs.md)

### `TIMER_POSTQUEUE`

```
    break;
  case TIMER_POSTQUEUE:
    /* Set when the transfer starts (after potentially having been brought
```

[↑ Back to docs](progress_c_docs.md)

### `TIMER_POSTRANSFER`

```
    }
  case TIMER_POSTRANSFER:
    /* this is the normal end-of-transfer thing */
```

[↑ Back to docs](progress_c_docs.md)

### `TIMER_PRETRANSFER`

```
    break;
  case TIMER_PRETRANSFER:
    delta = &data->progress.t_pretransfer;
```

[↑ Back to docs](progress_c_docs.md)

### `TIMER_REDIRECT`

```
    break;
  case TIMER_REDIRECT:
    data->progress.t_redirect = Curl_timediff_us(timestamp,
```

[↑ Back to docs](progress_c_docs.md)

### `TIMER_STARTACCEPT`

```
    break;
  case TIMER_STARTACCEPT:
    data->progress.t_acceptdata = timestamp;
```

[↑ Back to docs](progress_c_docs.md)

### `TIMER_STARTOP`

```
    break;
  case TIMER_STARTOP:
    /* This is set at the start of a transfer */
```

[↑ Back to docs](progress_c_docs.md)

### `TIMER_STARTSINGLE`

```
    break;
  case TIMER_STARTSINGLE:
    /* This is set at the start of each single transfer */
```

[↑ Back to docs](progress_c_docs.md)

### `TIMER_STARTTRANSFER`

```
    break;
  case TIMER_STARTTRANSFER:
    delta = &data->progress.t_starttransfer;
```

[↑ Back to docs](progress_c_docs.md)

### `TRUE`

```

/* returns TRUE if it is time to show the progress meter */
static bool progress_calc(struct Curl_easy *data, struct curltime now)
```

[↑ Back to docs](progress_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](progress_c_docs.md)

### `There`

```
      int result;
      /* There is a callback set, call that */
      Curl_set_in_callback(data, true);
```

[↑ Back to docs](progress_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](progress_c_docs.md)

### `Time`

```
 *
 * Curl_pgrsTimeWas(). Store the timestamp time at the given label.
 */
```

[↑ Back to docs](progress_c_docs.md)

### `Total`

```
    fprintf(data->set.err,
            "  %% Total    %% Received %% Xferd  Average Speed   "
            "Time    Time     Time  Current\n"
```

[↑ Back to docs](progress_c_docs.md)

### `t_acceptdata`

```
  case TIMER_STARTACCEPT:
    data->progress.t_acceptdata = timestamp;
    break;
```

[↑ Back to docs](progress_c_docs.md)

### `t_appconnect`

```
  case TIMER_APPCONNECT:
    delta = &data->progress.t_appconnect;
    break;
```

[↑ Back to docs](progress_c_docs.md)

### `t_connect`

```
  case TIMER_CONNECT:
    delta = &data->progress.t_connect;
    break;
```

[↑ Back to docs](progress_c_docs.md)

### `t_nslookup`

```
  case TIMER_NAMELOOKUP:
    delta = &data->progress.t_nslookup;
    break;
```

[↑ Back to docs](progress_c_docs.md)

### `t_postqueue`

```
       back from the pending queue. */
    data->progress.t_postqueue =
      Curl_timediff_us(timestamp, data->progress.t_startop);
```

[↑ Back to docs](progress_c_docs.md)

### `t_pretransfer`

```
  case TIMER_PRETRANSFER:
    delta = &data->progress.t_pretransfer;
    break;
```

[↑ Back to docs](progress_c_docs.md)

### `t_redirect`

```
  case TIMER_REDIRECT:
    data->progress.t_redirect = Curl_timediff_us(timestamp,
                                                 data->progress.sta...
```

[↑ Back to docs](progress_c_docs.md)

### `t_startop`

```
    /* This is set at the start of a transfer */
    data->progress.t_startop = timestamp;
    break;
```

[↑ Back to docs](progress_c_docs.md)

### `t_startsingle`

```
    /* This is set at the start of each single transfer */
    data->progress.t_startsingle = timestamp;
    data->progress.is_t_startransfer_set = fa...
```

[↑ Back to docs](progress_c_docs.md)

### `t_starttransfer`

```
  case TIMER_STARTTRANSFER:
    delta = &data->progress.t_starttransfer;
    /* prevent updating t_starttransfer unless:
```

[↑ Back to docs](progress_c_docs.md)

### `take`

```
  case TIMER_NONE:
    /* mistake filter */
    break;
```

[↑ Back to docs](progress_c_docs.md)

### `takes`

```
 *
 * This function takes the current amount of data transferred, the amount at
 * the starting point, the limit (in bytes/s), the time of the startin...
```

[↑ Back to docs](progress_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](progress_c_docs.md)

### `than`

```
  else {
    /* this equals to more than 99 hours, switch to a more suitable output
       format to fit within the limits. */
```

[↑ Back to docs](progress_c_docs.md)

### `that`

```
#ifndef CURL_DISABLE_PROGRESS_METER
/* Provide a string that is 2 + 1 + 2 + 1 + 2 = 8 letters long (plus the zero
   byte) */
```

[↑ Back to docs](progress_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](progress_c_docs.md)

### `them`

```

  /* Now figure out which of them is slower and use that one for the
     total estimate! */
```

[↑ Back to docs](progress_c_docs.md)

### `then`

```
 * The way it works is by having a "starting point" (time & amount of data
 * transferred by then) used in the speed computation, to be used instead o...
```

[↑ Back to docs](progress_c_docs.md)

### `there`

```

    /* first of all, we do not do this if there is no counted seconds yet */
    if(countindex) {
```

[↑ Back to docs](progress_c_docs.md)

### `thing`

```
  case TIMER_POSTRANSFER:
    /* this is the normal end-of-transfer thing */
    break;
```

[↑ Back to docs](progress_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](progress_c_docs.md)

### `three`

```
       transfer. Imagine, after one second we have filled in two entries,
       after two seconds we have filled in three entries etc. */
    countin...
```

[↑ Back to docs](progress_c_docs.md)

### `time`

```
#include "progress.h"
#include "timeval.h"
#include "curl_printf.h"
```

[↑ Back to docs](progress_c_docs.md)

### `time2str`

```
   byte) */
static void time2str(char *r, curl_off_t seconds)
{
```

[↑ Back to docs](progress_c_docs.md)

### `time_left`

```
  curl_off_t total_expected_transfer;
  char time_left[10];
  char time_total[10];
```

[↑ Back to docs](progress_c_docs.md)

### `time_spent`

```
  char time_total[10];
  char time_spent[10];
  curl_off_t ulestimate = 0;
```

[↑ Back to docs](progress_c_docs.md)

### `time_total`

```
  char time_left[10];
  char time_total[10];
  char time_spent[10];
```

[↑ Back to docs](progress_c_docs.md)

### `timediff_t`

```
{
  timediff_t *delta = NULL;

```

[↑ Back to docs](progress_c_docs.md)

### `timer`

```
 */
void Curl_pgrsTimeWas(struct Curl_easy *data, timerid timer,
                      struct curltime timestamp)
```

[↑ Back to docs](progress_c_docs.md)

### `timerid`

```
 */
void Curl_pgrsTimeWas(struct Curl_easy *data, timerid timer,
                      struct curltime timestamp)
```

[↑ Back to docs](progress_c_docs.md)

### `timespent`

```
  /* The time spent so far (from the start) in microseconds */
  p->timespent = Curl_timediff_us(now, p->start);
  p->dlspeed = trspeed(p->downloaded,...
```

[↑ Back to docs](progress_c_docs.md)

### `timestamp`

```
 *
 * Curl_pgrsTimeWas(). Store the timestamp time at the given label.
 */
```

[↑ Back to docs](progress_c_docs.md)

### `timetoshow`

```
{
  bool timetoshow = FALSE;
  struct Progress * const p = &data->progress;
```

[↑ Back to docs](progress_c_docs.md)

### `timeval`

```
#include "progress.h"
#include "timeval.h"
#include "curl_printf.h"
```

[↑ Back to docs](progress_c_docs.md)

### `took`

```
  /*
   * 'actual' is the time in milliseconds it took to actually download the
   * last 'size' bytes.
```

[↑ Back to docs](progress_c_docs.md)

### `total`

```
  curl_off_t ulpercen = 0;
  curl_off_t total_percen = 0;
  curl_off_t total_transfer;
```

[↑ Back to docs](progress_c_docs.md)

### `total_estimate`

```
  curl_off_t dlestimate = 0;
  curl_off_t total_estimate;
  curl_off_t timespent =
```

[↑ Back to docs](progress_c_docs.md)

### `total_expected_transfer`

```
  curl_off_t total_transfer;
  curl_off_t total_expected_transfer;
  char time_left[10];
```

[↑ Back to docs](progress_c_docs.md)

### `total_percen`

```
  curl_off_t ulpercen = 0;
  curl_off_t total_percen = 0;
  curl_off_t total_transfer;
```

[↑ Back to docs](progress_c_docs.md)

### `total_transfer`

```
  curl_off_t total_percen = 0;
  curl_off_t total_transfer;
  curl_off_t total_expected_transfer;
```

[↑ Back to docs](progress_c_docs.md)

### `transfer`

```
   pgrsUpdate() - show progress
   pgrsDone() - transfer complete

```

[↑ Back to docs](progress_c_docs.md)

### `transferred`

```
 * The way it works is by having a "starting point" (time & amount of data
 * transferred by then) used in the speed computation, to be used instead o...
```

[↑ Back to docs](progress_c_docs.md)

### `trspeed`

```
/* returns the average speed in bytes / second */
static curl_off_t trspeed(curl_off_t size, /* number of bytes */
                          curl_off_...
```

[↑ Back to docs](progress_c_docs.md)

### `true`

```
    else {
      data->progress.is_t_startransfer_set = true;
      break;
```

[↑ Back to docs](progress_c_docs.md)

### `tv_sec`

```
  /* Calculations done at most once a second, unless end is reached */
  if(p->lastshow != now.tv_sec) {
    int countindex; /* amount of seconds stor...
```

[↑ Back to docs](progress_c_docs.md)

### `two`

```
       array. With N_ENTRIES filled in, we have about N_ENTRIES-1 seconds of
       transfer. Imagine, after one second we have filled in two entries,...
```

[↑ Back to docs](progress_c_docs.md)

### `type`

```
  /* 16384 petabytes (16 exabytes) is the maximum a 64-bit unsigned number can
     hold, but our data type is signed so 8192PB will be the maximum. *...
```

[↑ Back to docs](progress_c_docs.md)


## U

### `Update`

```
   pgrsSetUploadCounter() - amount of data currently uploaded
   pgrsUpdate() - show progress
   pgrsDone() - transfer complete
```

[↑ Back to docs](progress_c_docs.md)

### `Upload`

```
   pgrsSetDownloadSize(x) - known expected download size
   pgrsSetUploadSize(x) - known expected upload size
   pgrsSetDownloadCounter() - amount of ...
```

[↑ Back to docs](progress_c_docs.md)

### `ul_limit_size`

```
  data->progress.dl_limit_start = data->progress.start;
  data->progress.ul_limit_size = 0;
  data->progress.dl_limit_size = 0;
```

[↑ Back to docs](progress_c_docs.md)

### `ul_limit_start`

```
  data->progress.is_t_startransfer_set = false;
  data->progress.ul_limit_start = data->progress.start;
  data->progress.dl_limit_start = data->progre...
```

[↑ Back to docs](progress_c_docs.md)

### `ulestimate`

```
  char time_spent[10];
  curl_off_t ulestimate = 0;
  curl_off_t dlestimate = 0;
```

[↑ Back to docs](progress_c_docs.md)

### `ulpercen`

```
  curl_off_t dlpercen = 0;
  curl_off_t ulpercen = 0;
  curl_off_t total_percen = 0;
```

[↑ Back to docs](progress_c_docs.md)

### `ulspeed`

```
  p->dlspeed = trspeed(p->downloaded, p->timespent);
  p->ulspeed = trspeed(p->uploaded, p->timespent);

```

[↑ Back to docs](progress_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](progress_c_docs.md)

### `unittest`

```
 *
 * @unittest: 1399
 */
```

[↑ Back to docs](progress_c_docs.md)

### `unless`

```
    delta = &data->progress.t_starttransfer;
    /* prevent updating t_starttransfer unless:
     *   1) this is the first time we are setting t_start...
```

[↑ Back to docs](progress_c_docs.md)

### `unsigned`

```

  /* 16384 petabytes (16 exabytes) is the maximum a 64-bit unsigned number can
     hold, but our data type is signed so 8192PB will be the maximum. ...
```

[↑ Back to docs](progress_c_docs.md)

### `until`

```
  else if(bytes < CURL_OFF_T_C(10000) * ONE_MEGABYTE)
    /* 'XXXXM' is good until we are at 10000MB or above */
    msnprintf(max5, 6, "%4" CURL_FORM...
```

[↑ Back to docs](progress_c_docs.md)

### `update`

```
  data->progress.lastshow = 0;
  rc = Curl_pgrsUpdate(data); /* the final (forced) update */
  if(rc)
```

[↑ Back to docs](progress_c_docs.md)

### `updating`

```
    delta = &data->progress.t_starttransfer;
    /* prevent updating t_starttransfer unless:
     *   1) this is the first time we are setting t_start...
```

[↑ Back to docs](progress_c_docs.md)

### `upload`

```
   pgrsSetDownloadSize(x) - known expected download size
   pgrsSetUploadSize(x) - known expected upload size
   pgrsSetDownloadCounter() - amount of ...
```

[↑ Back to docs](progress_c_docs.md)

### `uploaded`

```
   pgrsSetDownloadCounter() - amount of data currently downloaded
   pgrsSetUploadCounter() - amount of data currently uploaded
   pgrsUpdate() - show...
```

[↑ Back to docs](progress_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](progress_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](progress_c_docs.md)

### `used`

```
/*
 * This is used to handle speed limits, calculating how many milliseconds to
 * wait until we are back under the speed limit, if needed.
```

[↑ Back to docs](progress_c_docs.md)


## V

### `value`

```
 * the start of the transfer. This starting point is regularly moved as
 * transfer goes on, to keep getting accurate values (instead of average over
...
```

[↑ Back to docs](progress_c_docs.md)

### `values`

```
 * the start of the transfer. This starting point is regularly moved as
 * transfer goes on, to keep getting accurate values (instead of average over
...
```

[↑ Back to docs](progress_c_docs.md)

### `void`

```
   byte) */
static void time2str(char *r, curl_off_t seconds)
{
```

[↑ Back to docs](progress_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](progress_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](progress_c_docs.md)

### `While`

```
      /* Get the index position to compare with the 'nowindex' position.
         Get the oldest entry possible. While we have less than CURR_TIME
   ...
```

[↑ Back to docs](progress_c_docs.md)

### `With`

```
    /* figure out how many index entries of data we have stored in our speeder
       array. With N_ENTRIES filled in, we have about N_ENTRIES-1 secon...
```

[↑ Back to docs](progress_c_docs.md)

### `wait`

```
    /* Set when the transfer starts (after potentially having been brought
       back from the waiting queue). It needs to count from t_startop and n...
```

[↑ Back to docs](progress_c_docs.md)


## X

### `XXXXG`

```
  else if(bytes < CURL_OFF_T_C(10000) * ONE_GIGABYTE)
    /* up to 10000GB, display without decimal: XXXXG */
    msnprintf(max5, 6, "%4" CURL_FORMAT_...
```

[↑ Back to docs](progress_c_docs.md)

### `XXXXM`

```
  else if(bytes < CURL_OFF_T_C(10000) * ONE_MEGABYTE)
    /* 'XXXXM' is good until we are at 10000MB or above */
    msnprintf(max5, 6, "%4" CURL_FORM...
```

[↑ Back to docs](progress_c_docs.md)

### `XXXXP`

```
  else
    /* up to 10000PB, display without decimal: XXXXP */
    msnprintf(max5, 6, "%4" CURL_FORMAT_CURL_OFF_T "P", bytes/ONE_PETABYTE);
```

[↑ Back to docs](progress_c_docs.md)

### `XXXXT`

```
  else if(bytes < CURL_OFF_T_C(10000) * ONE_TERABYTE)
    /* up to 10000TB, display without decimal: XXXXT */
    msnprintf(max5, 6, "%4" CURL_FORMAT_...
```

[↑ Back to docs](progress_c_docs.md)

### `Xferd`

```
    fprintf(data->set.err,
            "  %% Total    %% Received %% Xferd  Average Speed   "
            "Time    Time     Time  Current\n"
```

[↑ Back to docs](progress_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](progress_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
