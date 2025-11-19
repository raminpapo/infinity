# Keywords Index: tool_cb_wrt.c

**Source:** `third_party/curl/src/tool_cb_wrt.c`
**Total Keywords:** 329

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `added`

```
  if(bytes == rc)
    /* we added this amount of data to the output */
    outs->bytes += bytes;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `against`

```
      char *newname;
      /* Guard against wraparound in new filename */
      if(newlen < len) {
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `alloc_filename`

```
      outs->filename = newname; /* remember the new one */
      outs->alloc_filename = TRUE;
    }
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `already`

```
            (errno == EEXIST || errno == EISDIR) &&
            /* because we keep having files that already exist */
            next_num < 100 /* an...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `amount`

```
  if(bytes == rc)
    /* we added this amount of data to the output */
    outs->bytes += bytes;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `anyway`

```
            "Use \"--output -\" to tell curl to output it to your terminal "
            "anyway, or consider \"--output <FILE>\" to save to a file.")...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `attempt`

```

    /* attempt to complete an incomplete UTF-8 sequence from previous call.
       the sequence does not have to be well-formed. */
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)


## B

### `Binary`

```
    if(memchr(buffer, 0, bytes)) {
      warnf(config->global, "Binary output can mess up your terminal. "
            "Use \"--output -\" to tell cur...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `because`

```
            (errno == EEXIST || errno == EISDIR) &&
            /* because we keep having files that already exist */
            next_num < 100 /* an...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `binary`

```

  if(is_tty && (outs->bytes < 2000) && !config->terminal_binary_ok) {
    /* binary output to terminal? */
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `bool`

```
/* create/open a local file for writing, return TRUE on success */
bool tool_create_output_file(struct OutStruct *outs,
                             s...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `buffer`

```

size_t tool_write_cb(char *buffer, size_t sz, size_t nmemb, void *userdata)
{
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `buffering`

```
  if(config->nobuffer) {
    /* output buffering disabled */
    int res = fflush(outs->stream);
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `byte`

```
  outs->stream = file;
  outs->bytes = 0;
  outs->init = 0;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `bytes`

```
  outs->stream = file;
  outs->bytes = 0;
  outs->init = 0;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)


## C

### `CLOBBER_ALWAYS`

```

  if(config->file_clobber_mode == CLOBBER_ALWAYS ||
     (config->file_clobber_mode == CLOBBER_DEFAULT &&
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `CLOBBER_DEFAULT`

```
  if(config->file_clobber_mode == CLOBBER_ALWAYS ||
     (config->file_clobber_mode == CLOBBER_DEFAULT &&
      !outs->is_cd_filename)) {
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `CLOBBER_NEVER`

```
    } while(fd == -1 && errno == EINTR);
    if(config->file_clobber_mode == CLOBBER_NEVER && fd == -1) {
      int next_num = 1;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `CONSOLE_SCREEN_BUFFER_INFO`

```
#ifdef _WIN32
  CONSOLE_SCREEN_BUFFER_INFO console_info;
  intptr_t fhnd;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `CP_UTF8`

```

        if(MultiByteToWideChar(CP_UTF8, 0, (LPCSTR)outs->utf8seq, -1,
                               prefix, sizeof(prefix)/sizeof(prefix[0]))) {
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `CURLOPT_WRITEFUNCTION`

```
/*
** callback for CURLOPT_WRITEFUNCTION
*/
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `CURLPAUSE_CONT`

```
    config->readbusy = FALSE;
    curl_easy_pause(per->curl, CURLPAUSE_CONT);
  }
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `CURL_ISATTY`

```
  {
    char *tty = curl_getenv("CURL_ISATTY");
    if(tty) {
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `CURL_MAX_HTTP_HEADER`

```
  if(config->show_headers) {
    if(bytes > (size_t)CURL_MAX_HTTP_HEADER) {
      warnf(config->global, "Header data size exceeds single call write "
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `CURL_MAX_WRITE_SIZE`

```
  else {
    if(bytes > (size_t)CURL_MAX_WRITE_SIZE) {
      warnf(config->global, "Data size exceeds single call write limit");
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `CURL_WRITEFUNC_ERROR`

```
            "limit");
      return CURL_WRITEFUNC_ERROR;
    }
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `calculate`

```
    if(rlen) {
      /* calculate buffer size for wide characters */
      wc_len = (DWORD)MultiByteToWideChar(CP_UTF8, 0, (LPCSTR)rbuf, (int)rlen,
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `call`

```
/*
** callback for CURLOPT_WRITEFUNCTION
*/
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `callback`

```
/*
** callback for CURLOPT_WRITEFUNCTION
*/
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `can`

```
    if(memchr(buffer, 0, bytes)) {
      warnf(config->global, "Binary output can mess up your terminal. "
            "Use \"--output -\" to tell cur...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `char`

```
  FILE *file = NULL;
  char *fname = outs->filename;
  DEBUGASSERT(outs);
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `characters`

```
        /* else: UTF-8 input was not well formed and OS is pre-Vista which
           drops invalid characters instead of writing U+FFFD to output.  *...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `chars_written`

```
    wchar_t *wc_buf;
    DWORD wc_len, chars_written;
    unsigned char *rbuf = (unsigned char *)buffer;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `check`

```
  {
    /* Some internal congruency checks on received OutStruct */
    bool check_fails = FALSE;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `check_fails`

```
    /* Some internal congruency checks on received OutStruct */
    bool check_fails = FALSE;
    if(outs->filename) {
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `checks`

```
  {
    /* Some internal congruency checks on received OutStruct */
    bool check_fails = FALSE;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `close`

```
      if(!file)
        close(fd);
    }
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `complete`

```

    /* attempt to complete an incomplete UTF-8 sequence from previous call.
       the sequence does not have to be well-formed. */
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `config`

```
bool tool_create_output_file(struct OutStruct *outs,
                             struct OperationConfig *config)
{
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `congruency`

```
  {
    /* Some internal congruency checks on received OutStruct */
    bool check_fails = FALSE;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `consider`

```
            "Use \"--output -\" to tell curl to output it to your terminal "
            "anyway, or consider \"--output <FILE>\" to save to a file.")...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `console`

```
#ifdef _WIN32
  CONSOLE_SCREEN_BUFFER_INFO console_info;
  intptr_t fhnd;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `console_info`

```
#ifdef _WIN32
  CONSOLE_SCREEN_BUFFER_INFO console_info;
  intptr_t fhnd;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `converted`

```
  fhnd = _get_osfhandle(fileno(outs->stream));
  /* if windows console then UTF-8 must be converted to UTF-16 */
  if(isatty(fileno(outs->stream)) &&
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `cover`

```
    /* An else statement to not overwrite existing files and not retry with
       new numbered names (which would cover
       config->file_clobber_m...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `create`

```

/* create/open a local file for writing, return TRUE on success */
bool tool_create_output_file(struct OutStruct *outs,
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `curl_easy_pause`

```
    config->readbusy = FALSE;
    curl_easy_pause(per->curl, CURLPAUSE_CONT);
  }
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `curl_free`

```
      is_tty = TRUE;
      curl_free(tty);
    }
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `curl_getenv`

```
  {
    char *tty = curl_getenv("CURL_ISATTY");
    if(tty) {
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `curlx`

```
/* use our own printf() functions */
#include "curlx.h"

```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `curlx_msnprintf`

```
            next_num < 100 /* and we have not reached the retry limit */ ) {
        curlx_msnprintf(newname + len + 1, 12, "%d", next_num);
        n...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)


## D

### `DEBUGASSERT`

```
  char *fname = outs->filename;
  DEBUGASSERT(outs);
  DEBUGASSERT(config);
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `DEBUGBUILD`

```

#ifdef DEBUGBUILD
  {
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `DWORD`

```
    wchar_t *wc_buf;
    DWORD wc_len, chars_written;
    unsigned char *rbuf = (unsigned char *)buffer;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `Data`

```
    if(bytes > (size_t)CURL_MAX_WRITE_SIZE) {
      warnf(config->global, "Data size exceeds single call write limit");
      return CURL_WRITEFUNC_ER...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `data`

```

size_t tool_write_cb(char *buffer, size_t sz, size_t nmemb, void *userdata)
{
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `define`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `digits`

```
      size_t len = strlen(fname);
      size_t newlen = len + 13; /* nul + 1-11 digits + dot */
      char *newname;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `disabled`

```
  if(config->nobuffer) {
    /* output buffering disabled */
    int res = fflush(outs->stream);
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `does`

```
    /* attempt to complete an incomplete UTF-8 sequence from previous call.
       the sequence does not have to be well-formed. */
    if(outs->utf8s...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `dot`

```
      size_t len = strlen(fname);
      size_t newlen = len + 13; /* nul + 1-11 digits + dot */
      char *newname;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `drops`

```
        /* else: UTF-8 input was not well formed and OS is pre-Vista which
           drops invalid characters instead of writing U+FFFD to output.  *...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)


## E

### `EEXIST`

```
      while(fd == -1 && /* have not successfully opened a file */
            (errno == EEXIST || errno == EISDIR) &&
            /* because we keep h...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `EINTR`

```
      /* Keep retrying in the hope that it is not interrupted sometime */
    } while(fd == -1 && errno == EINTR);
    if(config->file_clobber_mode ==...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `EISDIR`

```
      while(fd == -1 && /* have not successfully opened a file */
            (errno == EEXIST || errno == EISDIR) &&
            /* because we keep h...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `earlier`

```
       config->file_clobber_mode == CLOBBER_DEFAULT && outs->is_cd_filename)
       is not needed because we would have failed earlier, in the while l...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `else`

```
#define OPENMODE S_IREAD | S_IWRITE
#else
#define OPENMODE S_IRUSR | S_IWUSR | S_IRGRP | S_IWGRP | S_IROTH | S_IWOTH
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `end`

```
#include <fcntl.h>
#endif

```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `endif`

```
#include <fcntl.h>
#endif

```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `errno`

```
      /* Keep retrying in the hope that it is not interrupted sometime */
    } while(fd == -1 && errno == EINTR);
    if(config->file_clobber_mode ==...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `errorf`

```
      if(newlen < len) {
        errorf(global, "overflow in filename generation");
        return FALSE;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `exceeds`

```
    if(bytes > (size_t)CURL_MAX_HTTP_HEADER) {
      warnf(config->global, "Header data size exceeds single call write "
            "limit");
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `exist`

```
            (errno == EEXIST || errno == EISDIR) &&
            /* because we keep having files that already exist */
            next_num < 100 /* an...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `existing`

```
    }
    /* An else statement to not overwrite existing files and not retry with
       new numbered names (which would cover
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)


## F

### `FALSE`

```
    warnf(global, "Remote filename has no length");
    return FALSE;
  }
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `FFFD`

```
        /* else: UTF-8 input was not well formed and OS is pre-Vista which
           drops invalid characters instead of writing U+FFFD to output.  *...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `FILE`

```
  struct GlobalConfig *global;
  FILE *file = NULL;
  char *fname = outs->filename;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `Failed`

```
  if(!file) {
    warnf(global, "Failed to open the file %s: %s", fname,
          strerror(errno));
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `failed`

```
       config->file_clobber_mode == CLOBBER_DEFAULT && outs->is_cd_filename)
       is not needed because we would have failed earlier, in the while l...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `false`

```
    if(outs->utf8seq[0] && rlen) {
      bool complete = false;
      /* two byte sequence (lead byte 110yyyyy) */
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `fcntl`

```
/* for open() */
#include <fcntl.h>
#endif
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `fdopen`

```
    if(fd != -1) {
      file = fdopen(fd, "wb");
      if(!file)
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `fflush`

```
    /* output buffering disabled */
    int res = fflush(outs->stream);
    if(res)
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `fhnd`

```
  CONSOLE_SCREEN_BUFFER_INFO console_info;
  intptr_t fhnd;
#endif
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `file_clobber_mode`

```

  if(config->file_clobber_mode == CLOBBER_ALWAYS ||
     (config->file_clobber_mode == CLOBBER_DEFAULT &&
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `filename`

```
  FILE *file = NULL;
  char *fname = outs->filename;
  DEBUGASSERT(outs);
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `fileno`

```
#ifdef _WIN32
  fhnd = _get_osfhandle(fileno(outs->stream));
  /* if windows console then UTF-8 must be converted to UTF-16 */
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `files`

```
            (errno == EEXIST || errno == EISDIR) &&
            /* because we keep having files that already exist */
            next_num < 100 /* an...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `fname`

```
  FILE *file = NULL;
  char *fname = outs->filename;
  DEBUGASSERT(outs);
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `fopen`

```
    /* open file for writing */
    file = fopen(fname, "wb");
  }
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `fopened`

```
  outs->s_isreg = TRUE;
  outs->fopened = TRUE;
  outs->stream = file;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `for`

```
#ifdef HAVE_FCNTL_H
/* for open() */
#include <fcntl.h>
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `formed`

```
    /* attempt to complete an incomplete UTF-8 sequence from previous call.
       the sequence does not have to be well-formed. */
    if(outs->utf8s...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `four`

```
      }
      /* four byte sequence (lead byte 11110uuu) */
      else if(0xF0 <= outs->utf8seq[0] && outs->utf8seq[0] < 0xF8) {
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `free`

```
      is_tty = TRUE;
      curl_free(tty);
    }
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `from`

```

    /* attempt to complete an incomplete UTF-8 sequence from previous call.
       the sequence does not have to be well-formed. */
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `functions`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `fwrite`

```
#endif
    rc = fwrite(buffer, sz, nmemb, outs->stream);

```

[↑ Back to docs](tool_cb_wrt_c_docs.md)


## G

### `GetConsoleScreenBufferInfo`

```
  if(isatty(fileno(outs->stream)) &&
     GetConsoleScreenBufferInfo((HANDLE)fhnd, &console_info)) {
    wchar_t *wc_buf;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `GlobalConfig`

```
{
  struct GlobalConfig *global;
  FILE *file = NULL;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `Guard`

```
      char *newname;
      /* Guard against wraparound in new filename */
      if(newlen < len) {
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `generation`

```
      if(newlen < len) {
        errorf(global, "overflow in filename generation");
        return FALSE;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `global`

```
{
  struct GlobalConfig *global;
  FILE *file = NULL;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)


## H

### `HANDLE`

```
  if(isatty(fileno(outs->stream)) &&
     GetConsoleScreenBufferInfo((HANDLE)fhnd, &console_info)) {
    wchar_t *wc_buf;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `HAVE_FCNTL_H`

```

#ifdef HAVE_FCNTL_H
/* for open() */
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `Header`

```
    if(bytes > (size_t)CURL_MAX_HTTP_HEADER) {
      warnf(config->global, "Header data size exceeds single call write "
            "limit");
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `has`

```
  if(!fname || !*fname) {
    warnf(global, "Remote filename has no length");
    return FALSE;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `having`

```
            (errno == EEXIST || errno == EISDIR) &&
            /* because we keep having files that already exist */
            next_num < 100 /* an...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `hope`

```
      fd = open(fname, O_CREAT | O_WRONLY | O_EXCL | O_BINARY, OPENMODE);
      /* Keep retrying in the hope that it is not interrupted sometime */
  ...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)


## I

### `IS_TRAILING_BYTE`

```

#define IS_TRAILING_BYTE(x) (0x80 <= (x) && (x) < 0xC0)

```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `Invalid`

```
    if(check_fails) {
      warnf(config->global, "Invalid output struct data for write callback");
      return CURL_WRITEFUNC_ERROR;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `ifdef`

```

#ifdef HAVE_FCNTL_H
/* for open() */
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `ifndef`

```

#ifndef O_BINARY
#define O_BINARY 0
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `incomplete`

```

    /* attempt to complete an incomplete UTF-8 sequence from previous call.
       the sequence does not have to be well-formed. */
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `init`

```
  outs->bytes = 0;
  outs->init = 0;
  return TRUE;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `input`

```
        }
        /* else: UTF-8 input was not well formed and OS is pre-Vista which
           drops invalid characters instead of writing U+FFFD to ...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `instead`

```
        /* else: UTF-8 input was not well formed and OS is pre-Vista which
           drops invalid characters instead of writing U+FFFD to output.  *...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `int`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `internal`

```
  {
    /* Some internal congruency checks on received OutStruct */
    bool check_fails = FALSE;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `interrupted`

```
      fd = open(fname, O_CREAT | O_WRONLY | O_EXCL | O_BINARY, OPENMODE);
      /* Keep retrying in the hope that it is not interrupted sometime */
  ...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `intptr_t`

```
  CONSOLE_SCREEN_BUFFER_INFO console_info;
  intptr_t fhnd;
#endif
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `invalid`

```
        /* else: UTF-8 input was not well formed and OS is pre-Vista which
           drops invalid characters instead of writing U+FFFD to output.  *...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `is_cd_filename`

```
     (config->file_clobber_mode == CLOBBER_DEFAULT &&
      !outs->is_cd_filename)) {
    /* open file for writing */
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `is_tty`

```
  size_t bytes = sz * nmemb;
  bool is_tty = config->global->isatty;
#ifdef _WIN32
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `isatty`

```
  size_t bytes = sz * nmemb;
  bool is_tty = config->global->isatty;
#ifdef _WIN32
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `Keep`

```
      fd = open(fname, O_CREAT | O_WRONLY | O_EXCL | O_BINARY, OPENMODE);
      /* Keep retrying in the hope that it is not interrupted sometime */
  ...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_cb_wrt_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `LPCSTR`

```

        if(MultiByteToWideChar(CP_UTF8, 0, (LPCSTR)outs->utf8seq, -1,
                               prefix, sizeof(prefix)/sizeof(prefix[0]))) {
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `lead`

```
      bool complete = false;
      /* two byte sequence (lead byte 110yyyyy) */
      if(0xC0 <= outs->utf8seq[0] && outs->utf8seq[0] < 0xE0) {
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `len`

```
  FILE *file = NULL;
  char *fname = outs->filename;
  DEBUGASSERT(outs);
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `length`

```
  if(!fname || !*fname) {
    warnf(global, "Remote filename has no length");
    return FALSE;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `limit`

```
            /* because we keep having files that already exist */
            next_num < 100 /* and we have not reached the retry limit */ ) {
       ...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `local`

```

/* create/open a local file for writing, return TRUE on success */
bool tool_create_output_file(struct OutStruct *outs,
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `loop`

```
       config->file_clobber_mode == CLOBBER_DEFAULT && outs->is_cd_filename)
       is not needed because we would have failed earlier, in the while l...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)


## M

### `MultiByteToWideChar`

```

        if(MultiByteToWideChar(CP_UTF8, 0, (LPCSTR)outs->utf8seq, -1,
                               prefix, sizeof(prefix)/sizeof(prefix[0]))) {
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `malloc`

```
      }
      newname = malloc(newlen);
      if(!newname) {
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `memchr`

```
    /* binary output to terminal? */
    if(memchr(buffer, 0, bytes)) {
      warnf(config->global, "Binary output can mess up your terminal. "
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `memcpy`

```
      }
      memcpy(newname, fname, len);
      newname[len] = '.';
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `memory`

```
      if(!newname) {
        errorf(global, "out of memory");
        return FALSE;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `memset`

```

        memset(outs->utf8seq, 0, sizeof(outs->utf8seq));
      }
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `mess`

```
    if(memchr(buffer, 0, bytes)) {
      warnf(config->global, "Binary output can mess up your terminal. "
            "Use \"--output -\" to tell cur...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `must`

```
  fhnd = _get_osfhandle(fileno(outs->stream));
  /* if windows console then UTF-8 must be converted to UTF-16 */
  if(isatty(fileno(outs->stream)) &&
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)


## N

### `NUL`

```
  struct GlobalConfig *global;
  FILE *file = NULL;
  char *fname = outs->filename;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `NULL`

```
  struct GlobalConfig *global;
  FILE *file = NULL;
  char *fname = outs->filename;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `names`

```
    /* An else statement to not overwrite existing files and not retry with
       new numbered names (which would cover
       config->file_clobber_m...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `needed`

```
       config->file_clobber_mode == CLOBBER_DEFAULT && outs->is_cd_filename)
       is not needed because we would have failed earlier, in the while l...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `new`

```
      size_t len = strlen(fname);
      size_t newlen = len + 13; /* nul + 1-11 digits + dot */
      char *newname;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `newlen`

```
      size_t len = strlen(fname);
      size_t newlen = len + 13; /* nul + 1-11 digits + dot */
      char *newname;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `newname`

```
      size_t newlen = len + 13; /* nul + 1-11 digits + dot */
      char *newname;
      /* Guard against wraparound in new filename */
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `next_num`

```
    if(config->file_clobber_mode == CLOBBER_NEVER && fd == -1) {
      int next_num = 1;
      size_t len = strlen(fname);
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `nmemb`

```

size_t tool_write_cb(char *buffer, size_t sz, size_t nmemb, void *userdata)
{
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `nobuffer`

```

  if(config->nobuffer) {
    /* output buffering disabled */
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `not`

```
      fd = open(fname, O_CREAT | O_WRONLY | O_EXCL | O_BINARY, OPENMODE);
      /* Keep retrying in the hope that it is not interrupted sometime */
  ...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `now`

```
       is not needed because we would have failed earlier, in the while loop
       and `fd` would now be -1 */
    if(fd != -1) {
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `nul`

```
      size_t len = strlen(fname);
      size_t newlen = len + 13; /* nul + 1-11 digits + dot */
      char *newname;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `numbered`

```
    /* An else statement to not overwrite existing files and not retry with
       new numbered names (which would cover
       config->file_clobber_m...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)


## O

### `OPENMODE`

```
#ifdef _WIN32
#define OPENMODE S_IREAD | S_IWRITE
#else
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `O_BINARY`

```

#ifndef O_BINARY
#define O_BINARY 0
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `O_CREAT`

```
    do {
      fd = open(fname, O_CREAT | O_WRONLY | O_EXCL | O_BINARY, OPENMODE);
      /* Keep retrying in the hope that it is not interrupted somet...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `O_EXCL`

```
    do {
      fd = open(fname, O_CREAT | O_WRONLY | O_EXCL | O_BINARY, OPENMODE);
      /* Keep retrying in the hope that it is not interrupted somet...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `O_WRONLY`

```
    do {
      fd = open(fname, O_CREAT | O_WRONLY | O_EXCL | O_BINARY, OPENMODE);
      /* Keep retrying in the hope that it is not interrupted somet...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `OperationConfig`

```
bool tool_create_output_file(struct OutStruct *outs,
                             struct OperationConfig *config)
{
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `OutStruct`

```
/* create/open a local file for writing, return TRUE on success */
bool tool_create_output_file(struct OutStruct *outs,
                             s...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `one`

```
      }
      outs->filename = newname; /* remember the new one */
      outs->alloc_filename = TRUE;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `open`

```
#ifdef HAVE_FCNTL_H
/* for open() */
#include <fcntl.h>
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `opened`

```
      newname[len] = '.';
      while(fd == -1 && /* have not successfully opened a file */
            (errno == EEXIST || errno == EISDIR) &&
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `our`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `out`

```
/* create/open a local file for writing, return TRUE on success */
bool tool_create_output_file(struct OutStruct *outs,
                             s...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `output`

```
/* create/open a local file for writing, return TRUE on success */
bool tool_create_output_file(struct OutStruct *outs,
                             s...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `outs`

```
/* create/open a local file for writing, return TRUE on success */
bool tool_create_output_file(struct OutStruct *outs,
                             s...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `overflow`

```
      if(newlen < len) {
        errorf(global, "overflow in filename generation");
        return FALSE;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `overwrite`

```
    }
    /* An else statement to not overwrite existing files and not retry with
       new numbered names (which would cover
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `own`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `per`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `per_transfer`

```
  size_t rc;
  struct per_transfer *per = userdata;
  struct OutStruct *outs = &per->outs;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `pre`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `prefix`

```
      if(complete) {
        WCHAR prefix[3] = {0};  /* UTF-16 (1-2 WCHARs) + NUL */

```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `previous`

```

    /* attempt to complete an incomplete UTF-8 sequence from previous call.
       the sequence does not have to be well-formed. */
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `printf`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)


## R

### `Remote`

```
  if(!fname || !*fname) {
    warnf(global, "Remote filename has no length");
    return FALSE;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `rbuf`

```
    DWORD wc_len, chars_written;
    unsigned char *rbuf = (unsigned char *)buffer;
    DWORD rlen = (DWORD)bytes;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `reached`

```
            /* because we keep having files that already exist */
            next_num < 100 /* and we have not reached the retry limit */ ) {
       ...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `readbusy`

```

  if(config->readbusy) {
    config->readbusy = FALSE;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `regular`

```
    if(outs->filename) {
      /* regular file */
      if(!*outs->filename)
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `remember`

```
      }
      outs->filename = newname; /* remember the new one */
      outs->alloc_filename = TRUE;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `res`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `retry`

```
      fd = open(fname, O_CREAT | O_WRONLY | O_EXCL | O_BINARY, OPENMODE);
      /* Keep retrying in the hope that it is not interrupted sometime */
  ...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `retrying`

```
      fd = open(fname, O_CREAT | O_WRONLY | O_EXCL | O_BINARY, OPENMODE);
      /* Keep retrying in the hope that it is not interrupted sometime */
  ...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `return`

```

/* create/open a local file for writing, return TRUE on success */
bool tool_create_output_file(struct OutStruct *outs,
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `rlen`

```
      int next_num = 1;
      size_t len = strlen(fname);
      size_t newlen = len + 13; /* nul + 1-11 digits + dot */
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `S_IREAD`

```
#ifdef _WIN32
#define OPENMODE S_IREAD | S_IWRITE
#else
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `S_IRGRP`

```
#else
#define OPENMODE S_IRUSR | S_IWUSR | S_IRGRP | S_IWGRP | S_IROTH | S_IWOTH
#endif
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `S_IROTH`

```
#else
#define OPENMODE S_IRUSR | S_IWUSR | S_IRGRP | S_IWGRP | S_IROTH | S_IWOTH
#endif
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `S_IRUSR`

```
#else
#define OPENMODE S_IRUSR | S_IWUSR | S_IRGRP | S_IWGRP | S_IROTH | S_IWOTH
#endif
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `S_IWGRP`

```
#else
#define OPENMODE S_IRUSR | S_IWUSR | S_IRGRP | S_IWGRP | S_IROTH | S_IWOTH
#endif
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `S_IWOTH`

```
#else
#define OPENMODE S_IRUSR | S_IWUSR | S_IRGRP | S_IWGRP | S_IROTH | S_IWOTH
#endif
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `S_IWRITE`

```
#ifdef _WIN32
#define OPENMODE S_IREAD | S_IWRITE
#else
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `S_IWUSR`

```
#else
#define OPENMODE S_IRUSR | S_IWUSR | S_IRGRP | S_IWGRP | S_IROTH | S_IWOTH
#endif
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `Some`

```
  {
    /* Some internal congruency checks on received OutStruct */
    bool check_fails = FALSE;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `s_isreg`

```
  }
  outs->s_isreg = TRUE;
  outs->fopened = TRUE;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `save`

```
            "Use \"--output -\" to tell curl to output it to your terminal "
            "anyway, or consider \"--output <FILE>\" to save to a file.")...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `sequence`

```

    /* attempt to complete an incomplete UTF-8 sequence from previous call.
       the sequence does not have to be well-formed. */
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `show_headers`

```

  if(config->show_headers) {
    if(bytes > (size_t)CURL_MAX_HTTP_HEADER) {
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `single`

```
    if(bytes > (size_t)CURL_MAX_HTTP_HEADER) {
      warnf(config->global, "Header data size exceeds single call write "
            "limit");
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `size`

```
      int next_num = 1;
      size_t len = strlen(fname);
      size_t newlen = len + 13; /* nul + 1-11 digits + dot */
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `size_t`

```
      int next_num = 1;
      size_t len = strlen(fname);
      size_t newlen = len + 13; /* nul + 1-11 digits + dot */
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `sizeof`

```
        if(MultiByteToWideChar(CP_UTF8, 0, (LPCSTR)outs->utf8seq, -1,
                               prefix, sizeof(prefix)/sizeof(prefix[0]))) {
    ...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `sometime`

```
      fd = open(fname, O_CREAT | O_WRONLY | O_EXCL | O_BINARY, OPENMODE);
      /* Keep retrying in the hope that it is not interrupted sometime */
  ...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `standard`

```
    else {
      /* standard stream */
      if(!outs->stream || outs->s_isreg || outs->fopened)
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `stat`

```

#include <sys/stat.h>

```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `statement`

```
    }
    /* An else statement to not overwrite existing files and not retry with
       new numbered names (which would cover
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `stream`

```
  outs->fopened = TRUE;
  outs->stream = file;
  outs->bytes = 0;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `strerror`

```
    warnf(global, "Failed to open the file %s: %s", fname,
          strerror(errno));
    return FALSE;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `strlen`

```
      int next_num = 1;
      size_t len = strlen(fname);
      size_t newlen = len + 13; /* nul + 1-11 digits + dot */
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `struct`

```
/* create/open a local file for writing, return TRUE on success */
bool tool_create_output_file(struct OutStruct *outs,
                             s...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `success`

```

/* create/open a local file for writing, return TRUE on success */
bool tool_create_output_file(struct OutStruct *outs,
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `successfully`

```
      newname[len] = '.';
      while(fd == -1 && /* have not successfully opened a file */
            (errno == EEXIST || errno == EISDIR) &&
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `suppress`

```

    /* suppress an incomplete utf-8 sequence at end of rbuf */
    if(!outs->utf8seq[0] && rlen && (rbuf[rlen - 1] & 0x80)) {
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `synthetic_error`

```
            "anyway, or consider \"--output <FILE>\" to save to a file.");
      config->synthetic_error = TRUE;
      return CURL_WRITEFUNC_ERROR;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `sys`

```

#include <sys/stat.h>

```

[↑ Back to docs](tool_cb_wrt_c_docs.md)


## T

### `TRUE`

```

/* create/open a local file for writing, return TRUE on success */
bool tool_create_output_file(struct OutStruct *outs,
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `tell`

```
      warnf(config->global, "Binary output can mess up your terminal. "
            "Use \"--output -\" to tell curl to output it to your terminal "
 ...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `terminal`

```

  if(is_tty && (outs->bytes < 2000) && !config->terminal_binary_ok) {
    /* binary output to terminal? */
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `terminal_binary_ok`

```

  if(is_tty && (outs->bytes < 2000) && !config->terminal_binary_ok) {
    /* binary output to terminal? */
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `that`

```
      fd = open(fname, O_CREAT | O_WRONLY | O_EXCL | O_BINARY, OPENMODE);
      /* Keep retrying in the hope that it is not interrupted sometime */
  ...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `then`

```
  fhnd = _get_osfhandle(fileno(outs->stream));
  /* if windows console then UTF-8 must be converted to UTF-16 */
  if(isatty(fileno(outs->stream)) &&
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `three`

```
      }
      /* three byte sequence (lead byte 1110zzzz) */
      else if(0xE0 <= outs->utf8seq[0] && outs->utf8seq[0] < 0xF0) {
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `tool_cb_wrt`

```
#include "tool_msgs.h"
#include "tool_cb_wrt.h"
#include "tool_operate.h"
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `tool_cfgable`

```

#include "tool_cfgable.h"
#include "tool_msgs.h"
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `tool_create_output_file`

```
/* create/open a local file for writing, return TRUE on success */
bool tool_create_output_file(struct OutStruct *outs,
                             s...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `tool_msgs`

```
#include "tool_cfgable.h"
#include "tool_msgs.h"
#include "tool_cb_wrt.h"
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `tool_operate`

```
#include "tool_cb_wrt.h"
#include "tool_operate.h"

```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `tool_write_cb`

```

size_t tool_write_cb(char *buffer, size_t sz, size_t nmemb, void *userdata)
{
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `true`

```
        --rlen;
        complete = true;
      }
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `tty`

```
  size_t bytes = sz * nmemb;
  bool is_tty = config->global->isatty;
#ifdef _WIN32
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `two`

```
      bool complete = false;
      /* two byte sequence (lead byte 110yyyyy) */
      if(0xC0 <= outs->utf8seq[0] && outs->utf8seq[0] < 0xE0) {
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)


## U

### `UTF`

```
  fhnd = _get_osfhandle(fileno(outs->stream));
  /* if windows console then UTF-8 must be converted to UTF-16 */
  if(isatty(fileno(outs->stream)) &&
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `Use`

```
      warnf(config->global, "Binary output can mess up your terminal. "
            "Use \"--output -\" to tell curl to output it to your terminal "
 ...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `unsigned`

```
    DWORD wc_len, chars_written;
    unsigned char *rbuf = (unsigned char *)buffer;
    DWORD rlen = (DWORD)bytes;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `userdata`

```

size_t tool_write_cb(char *buffer, size_t sz, size_t nmemb, void *userdata)
{
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `utf`

```
       the sequence does not have to be well-formed. */
    if(outs->utf8seq[0] && rlen) {
      bool complete = false;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `utf8seq`

```
       the sequence does not have to be well-formed. */
    if(outs->utf8seq[0] && rlen) {
      bool complete = false;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)


## V

### `Vista`

```
        }
        /* else: UTF-8 input was not well formed and OS is pre-Vista which
           drops invalid characters instead of writing U+FFFD to ...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `void`

```

size_t tool_write_cb(char *buffer, size_t sz, size_t nmemb, void *userdata)
{
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `WCHAR`

```
      if(complete) {
        WCHAR prefix[3] = {0};  /* UTF-16 (1-2 WCHARs) + NUL */

```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `WCHARs`

```
      if(complete) {
        WCHAR prefix[3] = {0};  /* UTF-16 (1-2 WCHARs) + NUL */

```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `WriteConsoleW`

```
          DEBUGASSERT(prefix[2] == L'\0');
          if(!WriteConsoleW(
              (HANDLE) fhnd,
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `warnf`

```
  if(!fname || !*fname) {
    warnf(global, "Remote filename has no length");
    return FALSE;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `was`

```
        }
        /* else: UTF-8 input was not well formed and OS is pre-Vista which
           drops invalid characters instead of writing U+FFFD to ...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `wc_buf`

```
     GetConsoleScreenBufferInfo((HANDLE)fhnd, &console_info)) {
    wchar_t *wc_buf;
    DWORD wc_len, chars_written;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `wc_len`

```
    wchar_t *wc_buf;
    DWORD wc_len, chars_written;
    unsigned char *rbuf = (unsigned char *)buffer;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `wchar_t`

```
     GetConsoleScreenBufferInfo((HANDLE)fhnd, &console_info)) {
    wchar_t *wc_buf;
    DWORD wc_len, chars_written;
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `well`

```
    /* attempt to complete an incomplete UTF-8 sequence from previous call.
       the sequence does not have to be well-formed. */
    if(outs->utf8s...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `while`

```
      /* Keep retrying in the hope that it is not interrupted sometime */
    } while(fd == -1 && errno == EINTR);
    if(config->file_clobber_mode ==...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `wide`

```
    if(rlen) {
      /* calculate buffer size for wide characters */
      wc_len = (DWORD)MultiByteToWideChar(CP_UTF8, 0, (LPCSTR)rbuf, (int)rlen,
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `windows`

```
  fhnd = _get_osfhandle(fileno(outs->stream));
  /* if windows console then UTF-8 must be converted to UTF-16 */
  if(isatty(fileno(outs->stream)) &&
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `with`

```
    }
    /* An else statement to not overwrite existing files and not retry with
       new numbered names (which would cover
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `would`

```
    /* An else statement to not overwrite existing files and not retry with
       new numbered names (which would cover
       config->file_clobber_m...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `wraparound`

```
      char *newname;
      /* Guard against wraparound in new filename */
      if(newlen < len) {
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `write`

```
    }
    /* An else statement to not overwrite existing files and not retry with
       new numbered names (which would cover
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `writing`

```

/* create/open a local file for writing, return TRUE on success */
bool tool_create_output_file(struct OutStruct *outs,
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)

### `your`

```
    if(memchr(buffer, 0, bytes)) {
      warnf(config->global, "Binary output can mess up your terminal. "
            "Use \"--output -\" to tell cur...
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)


## _

### `_get_osfhandle`

```
#ifdef _WIN32
  fhnd = _get_osfhandle(fileno(outs->stream));
  /* if windows console then UTF-8 must be converted to UTF-16 */
```

[↑ Back to docs](tool_cb_wrt_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
