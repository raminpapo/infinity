# Keywords Index: tool_cb_prg.c

**Source:** `third_party/curl/src/tool_cb_prg.c`
**Total Keywords:** 226

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `after`

```
  if(bar->calls) {
    /* after first call... */
    if(total) {
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `assigned`

```

  /* bar->width is range checked when assigned */
  DEBUGASSERT(bar->width <= MAX_BARLENGTH);
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `assume`

```
#else
   /* assume SIZEOF_CURL_OFF_T == 8 */
#  define CURL_OFF_T_MAX CURL_OFF_T_C(0x7FFFFFFFFFFFFFFF)
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_prg_c_docs.md)


## B

### `bar`

```

static void fly(struct ProgressData *bar, bool moved)
{
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `barmove`

```

  bar->bar += (moved?bar->barmove:0);
  if(bar->bar >= (bar->width - 6)) {
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `barwidth`

```
    double percent;
    int barwidth;
    size_t num;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `bool`

```

static void fly(struct ProgressData *bar, bool moved)
{
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `buf`

```
{
  char buf[MAX_BARLENGTH + 2];
  int pos;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `CURLOPT_XFERINFOFUNCTION`

```
/*
** callback for CURLOPT_XFERINFOFUNCTION
*/
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `CURLPAUSE_CONT`

```
    config->readbusy = FALSE;
    curl_easy_pause(per->curl, CURLPAUSE_CONT);
  }
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `CURL_OFF_T_C`

```
   /* assume SIZEOF_CURL_OFF_T == 8 */
#  define CURL_OFF_T_MAX CURL_OFF_T_C(0x7FFFFFFFFFFFFFFF)
#endif
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `CURL_OFF_T_MAX`

```
   /* assume SIZEOF_CURL_OFF_T == 8 */
#  define CURL_OFF_T_MAX CURL_OFF_T_C(0x7FFFFFFFFFFFFFFF)
#endif
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `Calculate`

```

  /* Calculate expected transfer size. initial_size can be less than zero when
     indicating that we are expecting to get the filesize from the rem...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `call`

```
/*
** callback for CURLOPT_XFERINFOFUNCTION
*/
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `callback`

```
/*
** callback for CURLOPT_XFERINFOFUNCTION
*/
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `calls`

```

  if(bar->calls) {
    /* after first call... */
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `can`

```

  /* Calculate expected transfer size. initial_size can be less than zero when
     indicating that we are expecting to get the filesize from the rem...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `change`

```
      if(bar->prev == point)
        /* progress did not change since last invoke */
        return 0;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `char`

```
{
  char buf[MAX_BARLENGTH + 2];
  int pos;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `check`

```
  int pos;
  int check = bar->width - 2;

```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `checked`

```

  /* bar->width is range checked when assigned */
  DEBUGASSERT(bar->width <= MAX_BARLENGTH);
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `clang`

```
    msnprintf(format, sizeof(format), "\r%%-%ds %%5.1f%%%%", barwidth);
#ifdef __clang__
#pragma clang diagnostic push
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `clientp`

```

int tool_progress_cb(void *clientp,
                     curl_off_t dltotal, curl_off_t dlnow,
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `code`

```

/* 200 values generated by this perl code:

```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `cols`

```
{
  unsigned int cols;
  memset(bar, 0, sizeof(struct ProgressData));
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `config`

```
  struct per_transfer *per = clientp;
  struct OperationConfig *config = per->config;
  struct ProgressData *bar = &per->progressbar;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `const`

```
*/
static const int sinus[] = {
  515704, 531394, 547052, 562664, 578214, 593687, 609068, 624341, 639491,
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `count`

```

  /* simply count invokes */
  bar->calls++;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `curl_easy_pause`

```
    config->readbusy = FALSE;
    curl_easy_pause(per->curl, CURLPAUSE_CONT);
  }
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `curl_off_t`

```
#if (SIZEOF_CURL_OFF_T < 8)
#error "too small curl_off_t"
#else
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `curlx`

```
/* use our own printf() functions */
#include "curlx.h"

```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `current`

```

  /* Calculate the current progress. initial_size can be less than zero when
     indicating that we are expecting to get the filesize from the remot...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)


## D

### `DEBUGASSERT`

```
  /* bar->width is range checked when assigned */
  DEBUGASSERT(bar->width <= MAX_BARLENGTH);
  buf[0] = '\r';
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `data`

```
    if(total) {
      /* we know the total data to get... */
      if(bar->prev == point)
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `define`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `diagnostic`

```
#ifdef __clang__
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wformat-nonliteral"
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `did`

```
      if(bar->prev == point)
        /* progress did not change since last invoke */
        return 0;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `display`

```
  /* pass the resume from value through to the progress function so it can
   * display progress towards total file not just the part that is left. */...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `dlnow`

```
int tool_progress_cb(void *clientp,
                     curl_off_t dltotal, curl_off_t dlnow,
                     curl_off_t ultotal, curl_off_t uln...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `dltotal`

```
int tool_progress_cb(void *clientp,
                     curl_off_t dltotal, curl_off_t dlnow,
                     curl_off_t ultotal, curl_off_t uln...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `double`

```
    char format[40];
    double frac;
    double percent;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)


## E

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `else`

```
  }
  else if(bar->bar < 0) {
    bar->barmove = 1;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `endif`

```
#  define CURL_OFF_T_MAX CURL_OFF_T_C(0x7FFFFFFFFFFFFFFF)
#endif

```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `error`

```
#if (SIZEOF_CURL_OFF_T < 8)
#error "too small curl_off_t"
#else
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `except`

```
      else if((tvdiff(now, bar->prevtime) < 100L) && point < total)
        /* limit progress-bar updating to 10 Hz except when we are at 100% */
    ...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `expected`

```

  /* Calculate expected transfer size. initial_size can be less than zero when
     indicating that we are expecting to get the filesize from the rem...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `expecting`

```
  /* Calculate expected transfer size. initial_size can be less than zero when
     indicating that we are expecting to get the filesize from the remo...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_prg_c_docs.md)


## F

### `FALSE`

```
  if(config->readbusy) {
    config->readbusy = FALSE;
    curl_easy_pause(per->curl, CURLPAUSE_CONT);
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `fflush`

```
  }
  fflush(bar->out);
  bar->prev = point;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `filesize`

```
  /* Calculate expected transfer size. initial_size can be less than zero when
     indicating that we are expecting to get the filesize from the remo...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `first`

```
  if(bar->calls) {
    /* after first call... */
    if(total) {
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `fly`

```

static void fly(struct ProgressData *bar, bool moved)
{
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `for`

```
   my $pi = 3.1415;
   foreach my $i (1 .. 200) {
     printf "%d, ", sin($i/200 * 2 * $pi) * 500000 + 500000;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `foreach`

```
   my $pi = 3.1415;
   foreach my $i (1 .. 200) {
     printf "%d, ", sin($i/200 * 2 * $pi) * 500000 + 500000;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `format`

```
    char line[MAX_BARLENGTH + 1];
    char format[40];
    double frac;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `fprintf`

```
#endif
    fprintf(bar->out, format, line, percent);
#ifdef __clang__
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `fputs`

```

  fputs(buf, bar->out);
  bar->tick += 2;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `frac`

```
    char format[40];
    double frac;
    double percent;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `from`

```
  /* Calculate expected transfer size. initial_size can be less than zero when
     indicating that we are expecting to get the filesize from the remo...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `function`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `functions`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_cb_prg_c_docs.md)


## G

### `generated`

```

/* 200 values generated by this perl code:

```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `get`

```
  /* Calculate expected transfer size. initial_size can be less than zero when
     indicating that we are expecting to get the filesize from the remo...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `get_terminal_columns`

```

  cols = get_terminal_columns();
  if(cols > MAX_BARLENGTH)
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `got`

```
    if(point > total)
      /* we have got more than the expected total! */
      total = point;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_prg_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `ifdef`

```
    msnprintf(format, sizeof(format), "\r%%-%ds %%5.1f%%%%", barwidth);
#ifdef __clang__
#pragma clang diagnostic push
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `ignored`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wformat-nonliteral"
#endif
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `indicating`

```
  /* Calculate expected transfer size. initial_size can be less than zero when
     indicating that we are expecting to get the filesize from the remo...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `initial_size`

```

  /* Calculate expected transfer size. initial_size can be less than zero when
     indicating that we are expecting to get the filesize from the rem...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `int`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `invoke`

```
      if(bar->prev == point)
        /* progress did not change since last invoke */
        return 0;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `invokes`

```

  /* simply count invokes */
  bar->calls++;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)


## J

### `just`

```
  /* pass the resume from value through to the progress function so it can
   * display progress towards total file not just the part that is left. */...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `know`

```
    if(total) {
      /* we know the total data to get... */
      if(bar->prev == point)
```

[↑ Back to docs](tool_cb_prg_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `last`

```
      if(bar->prev == point)
        /* progress did not change since last invoke */
        return 0;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `left`

```
  /* pass the resume from value through to the progress function so it can
   * display progress towards total file not just the part that is left. */...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `less`

```

  /* Calculate expected transfer size. initial_size can be less than zero when
     indicating that we are expecting to get the filesize from the rem...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `limit`

```
      else if((tvdiff(now, bar->prevtime) < 100L) && point < total)
        /* limit progress-bar updating to 10 Hz except when we are at 100% */
    ...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `line`

```
  if((total > 0) && (point != bar->prev)) {
    char line[MAX_BARLENGTH + 1];
    char format[40];
```

[↑ Back to docs](tool_cb_prg_c_docs.md)


## M

### `MAX_BARLENGTH`

```

#define MAX_BARLENGTH 256

```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `memcpy`

```

  memcpy(&buf[bar->bar + 1], "-=O=-", 5);

```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `memset`

```
  buf[0] = '\r';
  memset(&buf[1], ' ', bar->width);
  buf[bar->width + 1] = '\0';
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `more`

```
    if(point > total)
      /* we have got more than the expected total! */
      total = point;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `moved`

```

static void fly(struct ProgressData *bar, bool moved)
{
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `msnprintf`

```
    line[num] = '\0';
    msnprintf(format, sizeof(format), "\r%%-%ds %%5.1f%%%%", barwidth);
#ifdef __clang__
```

[↑ Back to docs](tool_cb_prg_c_docs.md)


## N

### `nonliteral`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wformat-nonliteral"
#endif
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `not`

```
      if(bar->prev == point)
        /* progress did not change since last invoke */
        return 0;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `now`

```
int tool_progress_cb(void *clientp,
                     curl_off_t dltotal, curl_off_t dlnow,
                     curl_off_t ultotal, curl_off_t uln...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `num`

```
    int barwidth;
    size_t num;
    if(point > total)
```

[↑ Back to docs](tool_cb_prg_c_docs.md)


## O

### `OperationConfig`

```
  struct per_transfer *per = clientp;
  struct OperationConfig *config = per->config;
  struct ProgressData *bar = &per->progressbar;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `our`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `out`

```

  fputs(buf, bar->out);
  bar->tick += 2;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `own`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_prg_c_docs.md)


## P

### `ProgressData`

```

static void fly(struct ProgressData *bar, bool moved)
{
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `pass`

```

  /* pass the resume from value through to the progress function so it can
   * display progress towards total file not just the part that is left. *...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `per`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `per_transfer`

```
  struct timeval now = tvnow();
  struct per_transfer *per = clientp;
  struct OperationConfig *config = per->config;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `percent`

```
    double frac;
    double percent;
    int barwidth;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `perl`

```

/* 200 values generated by this perl code:

```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `point`

```
  curl_off_t total;
  curl_off_t point;

```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `pop`

```
#ifdef __clang__
#pragma clang diagnostic pop
#endif
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `pos`

```
  char buf[MAX_BARLENGTH + 2];
  int pos;
  int check = bar->width - 2;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `pragma`

```
#ifdef __clang__
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wformat-nonliteral"
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `prev`

```
      /* we know the total data to get... */
      if(bar->prev == point)
        /* progress did not change since last invoke */
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `prevtime`

```
        return 0;
      else if((tvdiff(now, bar->prevtime) < 100L) && point < total)
        /* limit progress-bar updating to 10 Hz except when we a...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `printf`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `progress`

```

int tool_progress_cb(void *clientp,
                     curl_off_t dltotal, curl_off_t dlnow,
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `progressbar`

```
  struct OperationConfig *config = per->config;
  struct ProgressData *bar = &per->progressbar;
  curl_off_t total;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `progressbarinit`

```

void progressbarinit(struct ProgressData *bar,
                     struct OperationConfig *config)
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `push`

```
#ifdef __clang__
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wformat-nonliteral"
```

[↑ Back to docs](tool_cb_prg_c_docs.md)


## R

### `range`

```

  /* bar->width is range checked when assigned */
  DEBUGASSERT(bar->width <= MAX_BARLENGTH);
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `readbusy`

```

  if(config->readbusy) {
    config->readbusy = FALSE;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `remote`

```
  /* Calculate expected transfer size. initial_size can be less than zero when
     indicating that we are expecting to get the filesize from the remo...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `resume`

```

  /* pass the resume from value through to the progress function so it can
   * display progress towards total file not just the part that is left. *...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `resume_from`

```
  if(config->use_resume)
    bar->initial_size = config->resume_from;

```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `return`

```
        /* progress did not change since last invoke */
        return 0;
      else if((tvdiff(now, bar->prevtime) < 100L) && point < total)
```

[↑ Back to docs](tool_cb_prg_c_docs.md)


## S

### `SIZEOF_CURL_OFF_T`

```

#if (SIZEOF_CURL_OFF_T < 8)
#error "too small curl_off_t"
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `simply`

```

  /* simply count invokes */
  bar->calls++;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `sin`

```
   foreach my $i (1 .. 200) {
     printf "%d, ", sin($i/200 * 2 * $pi) * 500000 + 500000;
   }
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `since`

```
      if(bar->prev == point)
        /* progress did not change since last invoke */
        return 0;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `sinus`

```
*/
static const int sinus[] = {
  515704, 531394, 547052, 562664, 578214, 593687, 609068, 624341, 639491,
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `size`

```

  /* Calculate expected transfer size. initial_size can be less than zero when
     indicating that we are expecting to get the filesize from the rem...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `size_t`

```
    int barwidth;
    size_t num;
    if(point > total)
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `sizeof`

```
    line[num] = '\0';
    msnprintf(format, sizeof(format), "\r%%-%ds %%5.1f%%%%", barwidth);
#ifdef __clang__
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `small`

```
#if (SIZEOF_CURL_OFF_T < 8)
#error "too small curl_off_t"
#else
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `so`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `static`

```
*/
static const int sinus[] = {
  515704, 531394, 547052, 562664, 578214, 593687, 609068, 624341, 639491,
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `struct`

```

static void fly(struct ProgressData *bar, bool moved)
{
```

[↑ Back to docs](tool_cb_prg_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `terminal`

```
#include "tool_operate.h"
#include "terminal.h"

```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `than`

```

  /* Calculate expected transfer size. initial_size can be less than zero when
     indicating that we are expecting to get the filesize from the rem...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `that`

```
  /* Calculate expected transfer size. initial_size can be less than zero when
     indicating that we are expecting to get the filesize from the remo...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `through`

```

  /* pass the resume from value through to the progress function so it can
   * display progress towards total file not just the part that is left. *...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `tick`

```

  pos = sinus[bar->tick%200] / (1000000 / check) + 1;
  buf[pos] = '#';
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `timeval`

```
{
  struct timeval now = tvnow();
  struct per_transfer *per = clientp;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `too`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `tool_cb_prg`

```
#include "tool_cfgable.h"
#include "tool_cb_prg.h"
#include "tool_util.h"
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `tool_cfgable`

```

#include "tool_cfgable.h"
#include "tool_cb_prg.h"
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `tool_operate`

```
#include "tool_util.h"
#include "tool_operate.h"
#include "terminal.h"
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `tool_progress_cb`

```

int tool_progress_cb(void *clientp,
                     curl_off_t dltotal, curl_off_t dlnow,
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `tool_stderr`

```

  bar->out = tool_stderr;
  bar->tick = 150;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `tool_util`

```
#include "tool_cb_prg.h"
#include "tool_util.h"
#include "tool_operate.h"
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `total`

```
int tool_progress_cb(void *clientp,
                     curl_off_t dltotal, curl_off_t dlnow,
                     curl_off_t ultotal, curl_off_t uln...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `towards`

```
  /* pass the resume from value through to the progress function so it can
   * display progress towards total file not just the part that is left. */...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `transfer`

```
  struct timeval now = tvnow();
  struct per_transfer *per = clientp;
  struct OperationConfig *config = per->config;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `tvdiff`

```
        return 0;
      else if((tvdiff(now, bar->prevtime) < 100L) && point < total)
        /* limit progress-bar updating to 10 Hz except when we a...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `tvnow`

```
{
  struct timeval now = tvnow();
  struct per_transfer *per = clientp;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)


## U

### `ulnow`

```
                     curl_off_t dltotal, curl_off_t dlnow,
                     curl_off_t ultotal, curl_off_t ulnow)
{
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `ultotal`

```
                     curl_off_t dltotal, curl_off_t dlnow,
                     curl_off_t ultotal, curl_off_t ulnow)
{
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `unknown`

```
    else {
      /* total is unknown */
      if(tvdiff(now, bar->prevtime) < 100L)
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `unsigned`

```
{
  unsigned int cols;
  memset(bar, 0, sizeof(struct ProgressData));
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `updating`

```
      else if((tvdiff(now, bar->prevtime) < 100L) && point < total)
        /* limit progress-bar updating to 10 Hz except when we are at 100% */
    ...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `use_resume`

```
   * display progress towards total file not just the part that is left. */
  if(config->use_resume)
    bar->initial_size = config->resume_from;
```

[↑ Back to docs](tool_cb_prg_c_docs.md)


## V

### `value`

```

/* 200 values generated by this perl code:

```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `values`

```

/* 200 values generated by this perl code:

```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `void`

```

static void fly(struct ProgressData *bar, bool moved)
{
```

[↑ Back to docs](tool_cb_prg_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `Wformat`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wformat-nonliteral"
#endif
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `when`

```

  /* bar->width is range checked when assigned */
  DEBUGASSERT(bar->width <= MAX_BARLENGTH);
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `width`

```
  int pos;
  int check = bar->width - 2;

```

[↑ Back to docs](tool_cb_prg_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_prg_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)


## Z

### `zero`

```

  /* Calculate expected transfer size. initial_size can be less than zero when
     indicating that we are expecting to get the filesize from the rem...
```

[↑ Back to docs](tool_cb_prg_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
