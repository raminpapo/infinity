# Keywords Index: tool_cb_dbg.c

**Source:** `third_party/curl/src/tool_cb_dbg.c`
**Total Keywords:** 271

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `about`

```
        /* if the data is output to a tty and we are sending this debug trace
           to stderr or stdout, we do not display the alert about the da...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `again`

```
              ptr[i + c] : UNPRINTABLE_CHAR);
      /* check again for 0D0A, to avoid an extra \n if it is at width */
      if((tracetype == TRACE_AS...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `alert`

```
        /* if the data is output to a tty and we are sending this debug trace
           to stderr or stdout, we do not display the alert about the da...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `append`

```
  if(!config->trace_stream) {
    /* open for append */
    if(!strcmp("-", config->trace_dump))
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `avoid`

```
              ptr[i + c] : UNPRINTABLE_CHAR);
      /* check again for 0D0A, to avoid an extra \n if it is at width */
      if((tracetype == TRACE_AS...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## B

### `BANNEDFUNC`

```
    secs = epoch_offset + tv_sec;
    /* !checksrc! disable BANNEDFUNC 1 */
    now = localtime(&secs);  /* not thread safe but we do not care */
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `becomes`

```
   * max length in decimal: 1 + (6*3) = 19
   * formatted via TRC_IDS_FORMAT_IDS_2 this becomes 2 + 19 + 1 + 19 + 2 = 43
   * negative xfer-id are not...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `being`

```
           to stderr or stdout, we do not display the alert about the data not
           being shown as the data _is_ shown then just not via this
  ...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `bit`

```
  char timebuf[20];
  /* largest signed 64-bit is: 9,223,372,036,854,775,807
   * max length in decimal: 1 + (6*3) = 19
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `bool`

```
  if(config->tracetype == TRACE_PLAIN) {
    static bool newl = FALSE;
    static bool traced_data = FALSE;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `break`

```
      traced_data = FALSE;
      break;
    case CURLINFO_TEXT:
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `bytes`

```
            log_line_start(output, timebuf, idsbuf, type);
          fprintf(output, "[%zu bytes data]\n", size);
          newl = FALSE;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `CURL`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `CURLINFO_CONN_ID`

```
     !curl_easy_getinfo(handle, CURLINFO_XFER_ID, &xfer_id) && xfer_id >= 0) {
    if(!curl_easy_getinfo(handle, CURLINFO_CONN_ID, &conn_id) &&
      ...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `CURLINFO_DATA_IN`

```
    case CURLINFO_DATA_OUT:
    case CURLINFO_DATA_IN:
    case CURLINFO_SSL_DATA_IN:
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `CURLINFO_DATA_OUT`

```
      break;
    case CURLINFO_DATA_OUT:
    case CURLINFO_DATA_IN:
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `CURLINFO_HEADER_IN`

```
    case CURLINFO_TEXT:
    case CURLINFO_HEADER_IN:
      if(!newl)
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `CURLINFO_HEADER_OUT`

```
    switch(type) {
    case CURLINFO_HEADER_OUT:
      if(size > 0) {
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `CURLINFO_SSL_DATA_IN`

```
    case CURLINFO_DATA_IN:
    case CURLINFO_SSL_DATA_IN:
    case CURLINFO_SSL_DATA_OUT:
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `CURLINFO_SSL_DATA_OUT`

```
    case CURLINFO_SSL_DATA_IN:
    case CURLINFO_SSL_DATA_OUT:
      if(!traced_data) {
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `CURLINFO_TEXT`

```
      break;
    case CURLINFO_TEXT:
    case CURLINFO_HEADER_IN:
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `CURLINFO_XFER_ID`

```
  if(handle && config->traceids &&
     !curl_easy_getinfo(handle, CURLINFO_XFER_ID, &xfer_id) && xfer_id >= 0) {
    if(!curl_easy_getinfo(handle, CU...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `CURLOPT_DEBUGFUNCTION`

```
/*
** callback for CURLOPT_DEBUGFUNCTION
*/
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```

#define TRC_IDS_FORMAT_IDS_1  "[%" CURL_FORMAT_CURL_OFF_T "-x] "
#define TRC_IDS_FORMAT_IDS_2  "[%" CURL_FORMAT_CURL_OFF_T "-%" \
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `cached_tv_sec`

```
{
  static time_t cached_tv_sec;
  static char hms_buf[12];
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `callback`

```
/*
** callback for CURLOPT_DEBUGFUNCTION
*/
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `can`

```
  if(tracetype == TRACE_ASCII)
    /* without the hex output, we can fit more on screen */
    width = 0x40;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `care`

```
    /* !checksrc! disable BANNEDFUNC 1 */
    now = localtime(&secs);  /* not thread safe but we do not care */
    msnprintf(hms_buf, sizeof(hms_buf)...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `case`

```
    switch(type) {
    case CURLINFO_HEADER_OUT:
      if(size > 0) {
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `char`

```

static void dump(const char *timebuf, const char *idsbuf, const char *text,
                 FILE *stream, const unsigned char *ptr, size_t size,
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `check`

```
    secs = epoch_offset + tv_sec;
    /* !checksrc! disable BANNEDFUNC 1 */
    now = localtime(&secs);  /* not thread safe but we do not care */
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `checksrc`

```
    secs = epoch_offset + tv_sec;
    /* !checksrc! disable BANNEDFUNC 1 */
    now = localtime(&secs);  /* not thread safe but we do not care */
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `config`

```
  struct OperationConfig *operation = userdata;
  struct GlobalConfig *config = operation->global;
  FILE *output = tool_stderr;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `conn`

```
   * formatted via TRC_IDS_FORMAT_IDS_2 this becomes 2 + 19 + 1 + 19 + 2 = 43
   * negative xfer-id are not printed, negative conn-ids use TRC_IDS_FOR...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `conn_id`

```
  char idsbuf[60];
  curl_off_t xfer_id, conn_id;

```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `const`

```

static void dump(const char *timebuf, const char *idsbuf, const char *text,
                 FILE *stream, const unsigned char *ptr, size_t size,
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `create`

```
  if(!output) {
    warnf(config, "Failed to create/open output");
    return 0;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `curl_easy_getinfo`

```
  if(handle && config->traceids &&
     !curl_easy_getinfo(handle, CURLINFO_XFER_ID, &xfer_id) && xfer_id >= 0) {
    if(!curl_easy_getinfo(handle, CU...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `curl_infotype`

```
                 FILE *stream, const unsigned char *ptr, size_t size,
                 trace tracetype, curl_infotype infotype);

```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `curl_off_t`

```
  char idsbuf[60];
  curl_off_t xfer_id, conn_id;

```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `curlx`

```
/* use our own printf() functions */
#include "curlx.h"

```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `data`

```
int tool_debug_cb(CURL *handle, curl_infotype type,
                  char *data, size_t size,
                  void *userdata)
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `debug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `decimal`

```
  /* largest signed 64-bit is: 9,223,372,036,854,775,807
   * max length in decimal: 1 + (6*3) = 19
   * formatted via TRC_IDS_FORMAT_IDS_2 this becom...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `default`

```
      break;
    default: /* nada */
      newl = FALSE;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `define`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `disable`

```
    secs = epoch_offset + tv_sec;
    /* !checksrc! disable BANNEDFUNC 1 */
    now = localtime(&secs);  /* not thread safe but we do not care */
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `disabled`

```
    if(tracetype == TRACE_BIN) {
      /* hex not disabled, show it */
      for(c = 0; c < width; c++)
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `display`

```
        /* if the data is output to a tty and we are sending this debug trace
           to stderr or stdout, we do not display the alert about the da...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `dump`

```

static void dump(const char *timebuf, const char *idsbuf, const char *text,
                 FILE *stream, const unsigned char *ptr, size_t size,
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## E

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `else`

```
    fprintf(log, "%s%s%s", timebuf, idsbuf, s_infotype[type]);
  else
    fputs(s_infotype[type], log);
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `epoch_offset`

```
  static char hms_buf[12];
  static time_t epoch_offset;
  static int known_epoch;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `extra`

```
              ptr[i + c] : UNPRINTABLE_CHAR);
      /* check again for 0D0A, to avoid an extra \n if it is at width */
      if((tracetype == TRACE_AS...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## F

### `FALLTHROUGH`

```
    fprintf(output, "%s%s== Info: %.*s", timebuf, idsbuf, (int)size, data);
    FALLTHROUGH();
  default: /* in case a new one is introduced to shock ...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `FALSE`

```
  if(config->tracetype == TRACE_PLAIN) {
    static bool newl = FALSE;
    static bool traced_data = FALSE;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `FILE`

```
static void dump(const char *timebuf, const char *idsbuf, const char *text,
                 FILE *stream, const unsigned char *ptr, size_t size,
    ...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `FOPEN_WRITETEXT`

```
    else {
      config->trace_stream = fopen(config->trace_dump, FOPEN_WRITETEXT);
      config->trace_fopened = TRUE;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `Failed`

```
  if(!output) {
    warnf(config, "Failed to create/open output");
    return 0;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `fflush`

```
  }
  fflush(stream);
}
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `fit`

```
  if(tracetype == TRACE_ASCII)
    /* without the hex output, we can fit more on screen */
    width = 0x40;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `fopen`

```
    else {
      config->trace_stream = fopen(config->trace_dump, FOPEN_WRITETEXT);
      config->trace_fopened = TRUE;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `for`

```
/*
 * Return the formatted HH:MM:SS for the tv_sec given.
 * NOT thread safe.
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `formatted`

```
/*
 * Return the formatted HH:MM:SS for the tv_sec given.
 * NOT thread safe.
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `found`

```
    for(c = 0; (c < width) && (i + c < size); c++) {
      /* check for 0D0A; if found, skip past and start a new line of output */
      if((tracetyp...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `fprintf`

```
  if((timebuf && *timebuf) || (idsbuf && *idsbuf))
    fprintf(log, "%s%s%s", timebuf, idsbuf, s_infotype[type]);
  else
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `fputc`

```
    }
    fputc('\n', stream); /* newline */
  }
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `fputs`

```
  else
    fputs(s_infotype[type], log);
}
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `function`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `functions`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `fwrite`

```
            }
            (void)fwrite(data + st, i - st + 1, 1, output);
            st = i + 1;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## G

### `GlobalConfig`

```
  struct OperationConfig *operation = userdata;
  struct GlobalConfig *config = operation->global;
  FILE *output = tool_stderr;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `given`

```
/*
 * Return the formatted HH:MM:SS for the tv_sec given.
 * NOT thread safe.
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `global`

```
  struct OperationConfig *operation = userdata;
  struct GlobalConfig *config = operation->global;
  FILE *output = tool_stderr;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## H

### `hackish`

```
    else if(!strcmp("%", config->trace_dump))
      /* Ok, this is somewhat hackish but we do it undocumented for now */
      config->trace_stream = ...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `handle`

```
*/
int tool_debug_cb(CURL *handle, curl_infotype type,
                  char *data, size_t size,
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `header`

```
  case CURLINFO_HEADER_OUT:
    text = "=> Send header";
    break;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `hex`

```
  if(tracetype == TRACE_ASCII)
    /* without the hex output, we can fit more on screen */
    width = 0x40;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `hms_buf`

```
  static time_t cached_tv_sec;
  static char hms_buf[12];
  static time_t epoch_offset;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `hms_for_sec`

```
 */
static const char *hms_for_sec(time_t tv_sec)
{
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `Info`

```
  case CURLINFO_TEXT:
    fprintf(output, "%s%s== Info: %.*s", timebuf, idsbuf, (int)size, data);
    FALLTHROUGH();
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `ids`

```

static void dump(const char *timebuf, const char *idsbuf, const char *text,
                 FILE *stream, const unsigned char *ptr, size_t size,
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `idsbuf`

```

static void dump(const char *timebuf, const char *idsbuf, const char *text,
                 FILE *stream, const unsigned char *ptr, size_t size,
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `infotype`

```
                 FILE *stream, const unsigned char *ptr, size_t size,
                 trace tracetype, curl_infotype infotype);

```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `int`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `introduced`

```
    FALLTHROUGH();
  default: /* in case a new one is introduced to shock us */
    return 0;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `isatty`

```
           function */
        if(!config->isatty ||
           ((output != tool_stderr) && (output != stdout))) {
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `its`

```
  /*
   * This is the trace look that is similar to what libcurl makes on its
   * own.
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## J

### `just`

```
           to stderr or stdout, we do not display the alert about the data not
           being shown as the data _is_ shown then just not via this
  ...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `known_epoch`

```
  static time_t epoch_offset;
  static int known_epoch;

```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `largest`

```
  char timebuf[20];
  /* largest signed 64-bit is: 9,223,372,036,854,775,807
   * max length in decimal: 1 + (6*3) = 19
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `length`

```
  /* largest signed 64-bit is: 9,223,372,036,854,775,807
   * max length in decimal: 1 + (6*3) = 19
   * formatted via TRC_IDS_FORMAT_IDS_2 this becom...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `libcurl`

```
  /*
   * This is the trace look that is similar to what libcurl makes on its
   * own.
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `line`

```

static void log_line_start(FILE *log, const char *timebuf,
                           const char *idsbuf, curl_infotype type)
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `localtime`

```
    /* !checksrc! disable BANNEDFUNC 1 */
    now = localtime(&secs);  /* not thread safe but we do not care */
    msnprintf(hms_buf, sizeof(hms_buf)...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `log`

```

static void log_line_start(FILE *log, const char *timebuf,
                           const char *idsbuf, curl_infotype type)
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `log_line_start`

```

static void log_line_start(FILE *log, const char *timebuf,
                           const char *idsbuf, curl_infotype type)
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `long`

```
    msnprintf(timebuf, sizeof(timebuf), "%s.%06ld ",
              hms_for_sec(tv.tv_sec), (long)tv.tv_usec);
  }
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `look`

```
  /*
   * This is the trace look that is similar to what libcurl makes on its
   * own.
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## M

### `makes`

```
  /*
   * This is the trace look that is similar to what libcurl makes on its
   * own.
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `max`

```
  /* largest signed 64-bit is: 9,223,372,036,854,775,807
   * max length in decimal: 1 + (6*3) = 19
   * formatted via TRC_IDS_FORMAT_IDS_2 this becom...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `more`

```
  if(tracetype == TRACE_ASCII)
    /* without the hex output, we can fit more on screen */
    width = 0x40;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `msnprintf`

```
    now = localtime(&secs);  /* not thread safe but we do not care */
    msnprintf(hms_buf, sizeof(hms_buf), "%02d:%02d:%02d",
              now->tm_...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## N

### `NOT`

```
 * Return the formatted HH:MM:SS for the tv_sec given.
 * NOT thread safe.
 */
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `NULL`

```
    if(!known_epoch) {
      epoch_offset = time(NULL) - tv_sec;
      known_epoch = 1;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `nada`

```
      break;
    default: /* nada */
      newl = FALSE;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `negative`

```
   * formatted via TRC_IDS_FORMAT_IDS_2 this becomes 2 + 19 + 1 + 19 + 2 = 43
   * negative xfer-id are not printed, negative conn-ids use TRC_IDS_FOR...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `new`

```
  if(config->tracetype == TRACE_PLAIN) {
    static bool newl = FALSE;
    static bool traced_data = FALSE;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `newl`

```
  if(config->tracetype == TRACE_PLAIN) {
    static bool newl = FALSE;
    static bool traced_data = FALSE;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `newline`

```
    }
    fputc('\n', stream); /* newline */
  }
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `not`

```
    /* !checksrc! disable BANNEDFUNC 1 */
    now = localtime(&secs);  /* not thread safe but we do not care */
    msnprintf(hms_buf, sizeof(hms_buf)...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `now`

```
  static time_t epoch_offset;
  static int known_epoch;

```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## O

### `OperationConfig`

```
{
  struct OperationConfig *operation = userdata;
  struct GlobalConfig *config = operation->global;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `one`

```
    FALLTHROUGH();
  default: /* in case a new one is introduced to shock us */
    return 0;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `open`

```
  if(!config->trace_stream) {
    /* open for append */
    if(!strcmp("-", config->trace_dump))
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `operation`

```
{
  struct OperationConfig *operation = userdata;
  struct GlobalConfig *config = operation->global;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `our`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `output`

```
  struct GlobalConfig *config = operation->global;
  FILE *output = tool_stderr;
  const char *text;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `own`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `past`

```
    for(c = 0; (c < width) && (i + c < size); c++) {
      /* check for 0D0A; if found, skip past and start a new line of output */
      if((tracetyp...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `printed`

```
   * formatted via TRC_IDS_FORMAT_IDS_2 this becomes 2 + 19 + 1 + 19 + 2 = 43
   * negative xfer-id are not printed, negative conn-ids use TRC_IDS_FOR...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `printf`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `ptr`

```
static void dump(const char *timebuf, const char *idsbuf, const char *text,
                 FILE *stream, const unsigned char *ptr, size_t size,
    ...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## R

### `Recv`

```
  case CURLINFO_HEADER_IN:
    text = "<= Recv header";
    break;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `Return`

```
/*
 * Return the formatted HH:MM:SS for the tv_sec given.
 * NOT thread safe.
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `recalculate`

```
    time_t secs;
    /* recalculate */
    if(!known_epoch) {
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `return`

```
  }
  return hms_buf;
}
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `SSL`

```
    case CURLINFO_DATA_IN:
    case CURLINFO_SSL_DATA_IN:
    case CURLINFO_SSL_DATA_OUT:
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `Send`

```
  case CURLINFO_HEADER_OUT:
    text = "=> Send header";
    break;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `s_infotype`

```
   */
  static const char * const s_infotype[] = {
    "* ", "< ", "> ", "{ ", "} ", "{ ", "} "
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `safe`

```
 * Return the formatted HH:MM:SS for the tv_sec given.
 * NOT thread safe.
 */
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `screen`

```
  if(tracetype == TRACE_ASCII)
    /* without the hex output, we can fit more on screen */
    width = 0x40;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `secs`

```
    struct tm *now;
    time_t secs;
    /* recalculate */
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `sending`

```
      if(!traced_data) {
        /* if the data is output to a tty and we are sending this debug trace
           to stderr or stdout, we do not displ...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `shock`

```
    FALLTHROUGH();
  default: /* in case a new one is introduced to shock us */
    return 0;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `show`

```
           to stderr or stdout, we do not display the alert about the data not
           being shown as the data _is_ shown then just not via this
  ...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `shown`

```
           to stderr or stdout, we do not display the alert about the data not
           being shown as the data _is_ shown then just not via this
  ...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `signed`

```
static void dump(const char *timebuf, const char *idsbuf, const char *text,
                 FILE *stream, const unsigned char *ptr, size_t size,
    ...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `similar`

```
  /*
   * This is the trace look that is similar to what libcurl makes on its
   * own.
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `size`

```
static void dump(const char *timebuf, const char *idsbuf, const char *text,
                 FILE *stream, const unsigned char *ptr, size_t size,
    ...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `size_t`

```
static void dump(const char *timebuf, const char *idsbuf, const char *text,
                 FILE *stream, const unsigned char *ptr, size_t size,
    ...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `sizeof`

```
    now = localtime(&secs);  /* not thread safe but we do not care */
    msnprintf(hms_buf, sizeof(hms_buf), "%02d:%02d:%02d",
              now->tm_...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `skip`

```
    for(c = 0; (c < width) && (i + c < size); c++) {
      /* check for 0D0A; if found, skip past and start a new line of output */
      if((tracetyp...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `somewhat`

```
    else if(!strcmp("%", config->trace_dump))
      /* Ok, this is somewhat hackish but we do it undocumented for now */
      config->trace_stream = ...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `start`

```

static void log_line_start(FILE *log, const char *timebuf,
                           const char *idsbuf, curl_infotype type)
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `static`

```

static void dump(const char *timebuf, const char *idsbuf, const char *text,
                 FILE *stream, const unsigned char *ptr, size_t size,
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `stderr`

```
  struct GlobalConfig *config = operation->global;
  FILE *output = tool_stderr;
  const char *text;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `stdout`

```
    if(!strcmp("-", config->trace_dump))
      config->trace_stream = stdout;
    else if(!strcmp("%", config->trace_dump))
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `strcmp`

```
    /* open for append */
    if(!strcmp("-", config->trace_dump))
      config->trace_stream = stdout;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `stream`

```
static void dump(const char *timebuf, const char *idsbuf, const char *text,
                 FILE *stream, const unsigned char *ptr, size_t size,
    ...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `struct`

```
  if(tv_sec != cached_tv_sec) {
    struct tm *now;
    time_t secs;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `switch`

```

    switch(type) {
    case CURLINFO_HEADER_OUT:
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## T

### `TRACE_ASCII`

```

  if(tracetype == TRACE_ASCII)
    /* without the hex output, we can fit more on screen */
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `TRACE_BIN`

```

    if(tracetype == TRACE_BIN) {
      /* hex not disabled, show it */
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `TRACE_PLAIN`

```

  if(config->tracetype == TRACE_PLAIN) {
    static bool newl = FALSE;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `TRC_IDS_FORMAT_1`

```
   * formatted via TRC_IDS_FORMAT_IDS_2 this becomes 2 + 19 + 1 + 19 + 2 = 43
   * negative xfer-id are not printed, negative conn-ids use TRC_IDS_FOR...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `TRC_IDS_FORMAT_IDS_1`

```

#define TRC_IDS_FORMAT_IDS_1  "[%" CURL_FORMAT_CURL_OFF_T "-x] "
#define TRC_IDS_FORMAT_IDS_2  "[%" CURL_FORMAT_CURL_OFF_T "-%" \
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `TRC_IDS_FORMAT_IDS_2`

```
#define TRC_IDS_FORMAT_IDS_1  "[%" CURL_FORMAT_CURL_OFF_T "-x] "
#define TRC_IDS_FORMAT_IDS_2  "[%" CURL_FORMAT_CURL_OFF_T "-%" \
                    ...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `TRUE`

```
      config->trace_stream = fopen(config->trace_dump, FOPEN_WRITETEXT);
      config->trace_fopened = TRUE;
    }
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `text`

```

static void dump(const char *timebuf, const char *idsbuf, const char *text,
                 FILE *stream, const unsigned char *ptr, size_t size,
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `that`

```
  /*
   * This is the trace look that is similar to what libcurl makes on its
   * own.
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `then`

```
           to stderr or stdout, we do not display the alert about the data not
           being shown as the data _is_ shown then just not via this
  ...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `thread`

```
 * Return the formatted HH:MM:SS for the tv_sec given.
 * NOT thread safe.
 */
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `time`

```

static void dump(const char *timebuf, const char *idsbuf, const char *text,
                 FILE *stream, const unsigned char *ptr, size_t size,
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `time_t`

```
 */
static const char *hms_for_sec(time_t tv_sec)
{
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `timebuf`

```

static void dump(const char *timebuf, const char *idsbuf, const char *text,
                 FILE *stream, const unsigned char *ptr, size_t size,
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `timeval`

```
  const char *text;
  struct timeval tv;
  char timebuf[20];
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `tm`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `tm_hour`

```
    msnprintf(hms_buf, sizeof(hms_buf), "%02d:%02d:%02d",
              now->tm_hour, now->tm_min, now->tm_sec);
    cached_tv_sec = tv_sec;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `tm_min`

```
    msnprintf(hms_buf, sizeof(hms_buf), "%02d:%02d:%02d",
              now->tm_hour, now->tm_min, now->tm_sec);
    cached_tv_sec = tv_sec;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `tm_sec`

```
    msnprintf(hms_buf, sizeof(hms_buf), "%02d:%02d:%02d",
              now->tm_hour, now->tm_min, now->tm_sec);
    cached_tv_sec = tv_sec;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `tool_cb_dbg`

```
#include "tool_msgs.h"
#include "tool_cb_dbg.h"
#include "tool_util.h"
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `tool_cfgable`

```

#include "tool_cfgable.h"
#include "tool_msgs.h"
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `tool_debug_cb`

```
*/
int tool_debug_cb(CURL *handle, curl_infotype type,
                  char *data, size_t size,
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `tool_msgs`

```
#include "tool_cfgable.h"
#include "tool_msgs.h"
#include "tool_cb_dbg.h"
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `tool_stderr`

```
  struct GlobalConfig *config = operation->global;
  FILE *output = tool_stderr;
  const char *text;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `tool_util`

```
#include "tool_cb_dbg.h"
#include "tool_util.h"

```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `trace`

```
                 FILE *stream, const unsigned char *ptr, size_t size,
                 trace tracetype, curl_infotype infotype);

```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `trace_dump`

```
    /* open for append */
    if(!strcmp("-", config->trace_dump))
      config->trace_stream = stdout;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `trace_fopened`

```
      config->trace_stream = fopen(config->trace_dump, FOPEN_WRITETEXT);
      config->trace_fopened = TRUE;
    }
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `trace_stream`

```

  if(!config->trace_stream) {
    /* open for append */
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `traced_data`

```
    static bool newl = FALSE;
    static bool traced_data = FALSE;

```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `traceids`

```

  if(handle && config->traceids &&
     !curl_easy_getinfo(handle, CURLINFO_XFER_ID, &xfer_id) && xfer_id >= 0) {
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `tracetime`

```

  if(config->tracetime) {
    tv = tvnow();
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `tracetype`

```
                 FILE *stream, const unsigned char *ptr, size_t size,
                 trace tracetype, curl_infotype infotype);

```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `tty`

```
      if(!traced_data) {
        /* if the data is output to a tty and we are sending this debug trace
           to stderr or stdout, we do not displ...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `tv_sec`

```
/*
 * Return the formatted HH:MM:SS for the tv_sec given.
 * NOT thread safe.
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `tv_usec`

```
    msnprintf(timebuf, sizeof(timebuf), "%s.%06ld ",
              hms_for_sec(tv.tv_sec), (long)tv.tv_usec);
  }
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `tvnow`

```
  if(config->tracetime) {
    tv = tvnow();
    msnprintf(timebuf, sizeof(timebuf), "%s.%06ld ",
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `type`

```
                 FILE *stream, const unsigned char *ptr, size_t size,
                 trace tracetype, curl_infotype infotype);

```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## U

### `UNPRINTABLE_CHAR`

```
      fprintf(stream, "%c", ((ptr[i + c] >= 0x20) && (ptr[i + c] < 0x7F)) ?
              ptr[i + c] : UNPRINTABLE_CHAR);
      /* check again for 0D0...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `undocumented`

```
    else if(!strcmp("%", config->trace_dump))
      /* Ok, this is somewhat hackish but we do it undocumented for now */
      config->trace_stream = ...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `unsigned`

```
static void dump(const char *timebuf, const char *idsbuf, const char *text,
                 FILE *stream, const unsigned char *ptr, size_t size,
    ...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `used`

```

  (void)handle; /* not used */

```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `userdata`

```
                  char *data, size_t size,
                  void *userdata)
{
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## V

### `via`

```
   * max length in decimal: 1 + (6*3) = 19
   * formatted via TRC_IDS_FORMAT_IDS_2 this becomes 2 + 19 + 1 + 19 + 2 = 43
   * negative xfer-id are not...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `void`

```

static void dump(const char *timebuf, const char *idsbuf, const char *text,
                 FILE *stream, const unsigned char *ptr, size_t size,
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `warnf`

```
  if(!output) {
    warnf(config, "Failed to create/open output");
    return 0;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `what`

```
  /*
   * This is the trace look that is similar to what libcurl makes on its
   * own.
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `width`

```

  unsigned int width = 0x10;

```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `without`

```
  if(tracetype == TRACE_ASCII)
    /* without the hex output, we can fit more on screen */
    width = 0x40;
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## X

### `xfer`

```
   * formatted via TRC_IDS_FORMAT_IDS_2 this becomes 2 + 19 + 1 + 19 + 2 = 43
   * negative xfer-id are not printed, negative conn-ids use TRC_IDS_FOR...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `xfer_id`

```
  char idsbuf[60];
  curl_off_t xfer_id, conn_id;

```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


## _

### `_is_`

```
           to stderr or stdout, we do not display the alert about the data not
           being shown as the data _is_ shown then just not via this
  ...
```

[↑ Back to docs](tool_cb_dbg_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
