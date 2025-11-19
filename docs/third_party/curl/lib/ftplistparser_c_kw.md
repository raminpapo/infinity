# Keywords Index: ftplistparser.c

**Source:** `third_party/curl/lib/ftplistparser.c`
**Total Keywords:** 371

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `APM0123456789`

```
          }
          else if(!strchr("APM0123456789:", c)) {
            parser->error = CURLE_FTP_BAD_FILE_LIST;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `about`

```
  if(parser->os_type == OS_TYPE_UNKNOWN && bufflen > 0) {
    /* considering info about FILE response format */
    parser->os_type = ISDIGIT(buffer[0...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `add`

```
  struct ftp_parselist_data *parser = ftpwc->parser;
  bool add = TRUE;
  struct curl_fileinfo *finfo = &infop->info;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `again`

```
            parser->state.UNIX.main = PL_UNIX_FILETYPE;
            /* start FSM again not considering size of directory */
            Curl_dyn_reset...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `allocated`

```
    struct curl_fileinfo *finfo;
    if(!parser->file_data) { /* tmp file data is not allocated yet */
      parser->file_data = Curl_fileinfo_alloc()...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `any`

```

  /* Clean up any allocated memory. */
  if(parser->file_data) {
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `arbitrarily`

```

#define MAX_FTPLIST_BUFFER 10000 /* arbitrarily set */

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `bool`

```
  struct ftp_parselist_data *parser = ftpwc->parser;
  bool add = TRUE;
  struct curl_fileinfo *finfo = &infop->info;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `break`

```
          }
          break;
        case PL_UNIX_TOTALSIZE_READING:
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `buf`

```
  /* set the finfo pointers */
  char *str = Curl_dyn_ptr(&infop->buf);
  finfo->filename       = str + parser->offsets.filename;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `buffer`

```

size_t Curl_ftp_parselist(char *buffer, size_t size, size_t nmemb,
                          void *connptr)
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `bufflen`

```
{
  size_t bufflen = size*nmemb;
  struct Curl_easy *data = (struct Curl_easy *)connptr;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `bytes`

```
    char *mem;
    size_t len; /* number of bytes of data in the dynbuf */
    char c = buffer[i];
```

[↑ Back to docs](ftplistparser_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `CURLE_FTP_BAD_FILE_LIST`

```
              if(*endptr) {
                parser->error = CURLE_FTP_BAD_FILE_LIST;
                goto fail;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
      if(!parser->file_data) {
        parser->error = CURLE_OUT_OF_MEMORY;
        goto fail;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `CURLFILETYPE_DEVICE_BLOCK`

```
        case 'b':
          finfo->filetype = CURLFILETYPE_DEVICE_BLOCK;
          break;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `CURLFILETYPE_DEVICE_CHAR`

```
        case 'c':
          finfo->filetype = CURLFILETYPE_DEVICE_CHAR;
          break;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `CURLFILETYPE_DIRECTORY`

```
        case 'd':
          finfo->filetype = CURLFILETYPE_DIRECTORY;
          break;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `CURLFILETYPE_DOOR`

```
        case 'D':
          finfo->filetype = CURLFILETYPE_DOOR;
          break;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `CURLFILETYPE_FILE`

```
        case '-':
          finfo->filetype = CURLFILETYPE_FILE;
          break;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `CURLFILETYPE_NAMEDPIPE`

```
        case 'p':
          finfo->filetype = CURLFILETYPE_NAMEDPIPE;
          break;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `CURLFILETYPE_SOCKET`

```
        case 's':
          finfo->filetype = CURLFILETYPE_SOCKET;
          break;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `CURLFILETYPE_SYMLINK`

```
    /* discard symlink which is containing multiple " -> " */
    if((finfo->filetype == CURLFILETYPE_SYMLINK) && finfo->strings.target &&
       (str...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `CURLFINFOFLAG_KNOWN_HLINKCOUNT`

```
            if(p[0] == '\0' && hlinks != LONG_MAX && hlinks != LONG_MIN) {
              parser->file_data->info.flags |= CURLFINFOFLAG_KNOWN_HLINKCOU...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `CURLFINFOFLAG_KNOWN_PERM`

```
          }
          parser->file_data->info.flags |= CURLFINFOFLAG_KNOWN_PERM;
          parser->file_data->info.perm = perm;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `CURLFINFOFLAG_KNOWN_SIZE`

```
                 fsize != CURL_OFF_T_MIN) {
                parser->file_data->info.flags |= CURLFINFOFLAG_KNOWN_SIZE;
                parser->file_da...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `CURLFINFOFLAG_KNOWN_TIME`

```
              if(ftp_pl_gettime(parser, finfo->mem + parser->item_offset)) {
                parser->file_data->flags |= CURLFINFOFLAG_KNOWN_TIME;
   ...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `CURLWC_INIT`

```
  Curl_llist_init(&wc->filelist, fileinfo_dtor);
  wc->state = CURLWC_INIT;

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `CURL_DISABLE_FTP`

```

#ifndef CURL_DISABLE_FTP

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `CURL_OFF_T_MAX`

```
                                &p, 10, &fsize)) {
              if(p[0] == '\0' && fsize != CURL_OFF_T_MAX &&
                 fsize != CURL_OFF_T_MI...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `CURL_OFF_T_MIN`

```
              if(p[0] == '\0' && fsize != CURL_OFF_T_MAX &&
                 fsize != CURL_OFF_T_MIN) {
                parser->file_data->info.flags ...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `CURLcode`

```

  CURLcode error;
  struct fileinfo *file_data;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Clean`

```

  /* Clean up any allocated memory. */
  if(parser->file_data) {
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Curl_dyn_addn`

```

    if(Curl_dyn_addn(&infop->buf, &c, 1)) {
      parser->error = CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Curl_dyn_init`

```
      parser->item_length = 0;
      Curl_dyn_init(&parser->file_data->buf, MAX_FTPLIST_BUFFER);
    }
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Curl_dyn_len`

```
    }
    len = Curl_dyn_len(&infop->buf);
    mem = Curl_dyn_ptr(&infop->buf);
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Curl_dyn_ptr`

```
  /* set the finfo pointers */
  char *str = Curl_dyn_ptr(&infop->buf);
  finfo->filename       = str + parser->offsets.filename;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Curl_dyn_reset`

```
            /* start FSM again not considering size of directory */
            Curl_dyn_reset(&infop->buf);
            continue;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Curl_dyn_setlen`

```
            parser->item_length--;
            Curl_dyn_setlen(&infop->buf, --len);
          }
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Curl_easy`

```

static CURLcode ftp_pl_insert_finfo(struct Curl_easy *data,
                                    struct fileinfo *infop)
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Curl_fileinfo_alloc`

```
    if(!parser->file_data) { /* tmp file data is not allocated yet */
      parser->file_data = Curl_fileinfo_alloc();
      if(!parser->file_data) {
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Curl_fileinfo_cleanup`

```
  (void)user;
  Curl_fileinfo_cleanup(element);
}
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Curl_fnmatch`

```
  if(!compare)
    compare = Curl_fnmatch;

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Curl_ftp_parselist`

```

struct ftp_parselist_data *Curl_ftp_parselist_data_alloc(void)
{
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Curl_ftp_parselist_data_alloc`

```

struct ftp_parselist_data *Curl_ftp_parselist_data_alloc(void)
{
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Curl_ftp_parselist_data_free`

```

void Curl_ftp_parselist_data_free(struct ftp_parselist_data **parserp)
{
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Curl_ftp_parselist_geterror`

```

CURLcode Curl_ftp_parselist_geterror(struct ftp_parselist_data *pl_data)
{
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Curl_llist`

```
{
  Curl_llist_init(&wc->filelist, fileinfo_dtor);
  wc->state = CURLWC_INIT;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Curl_llist_append`

```
  if(add) {
    Curl_llist_append(llist, finfo, &infop->list);
  }
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Curl_llist_destroy`

```

  Curl_llist_destroy(&wc->filelist, NULL);
  free(wc->path);
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Curl_llist_init`

```
{
  Curl_llist_init(&wc->filelist, fileinfo_dtor);
  wc->state = CURLWC_INIT;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Curl_set_in_callback`

```
  /* filter pattern-corresponding filenames */
  Curl_set_in_callback(data, true);
  if(compare(data->set.fnmatch_data, wc->pattern,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Curl_wildcard_dtor`

```

void Curl_wildcard_dtor(struct WildcardData **wcp)
{
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Curl_wildcard_init`

```

CURLcode Curl_wildcard_init(struct WildcardData *wc)
{
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `call`

```
{
  return calloc(1, sizeof(struct ftp_parselist_data));
}
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `callback`

```
{
  curl_fnmatch_callback compare;
  struct WildcardData *wc = data->wildcard;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `calloc`

```
{
  return calloc(1, sizeof(struct ftp_parselist_data));
}
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `can`

```
              char *endptr = mem + 6;
              /* here we can deal with directory size, pass the leading
                 whitespace and then the...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `case`

```
    switch(parser->os_type) {
    case OS_TYPE_UNIX:
      switch(parser->state.UNIX.main) {
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `char`

```

static unsigned int ftp_pl_get_permission(const char *str)
{
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `compare`

```
{
  curl_fnmatch_callback compare;
  struct WildcardData *wc = data->wildcard;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `connptr`

```
size_t Curl_ftp_parselist(char *buffer, size_t size, size_t nmemb,
                          void *connptr)
{
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `considering`

```
  if(parser->os_type == OS_TYPE_UNKNOWN && bufflen > 0) {
    /* considering info about FILE response format */
    parser->os_type = ISDIGIT(buffer[0...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `const`

```

static unsigned int ftp_pl_get_permission(const char *str)
{
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `containing`

```
             finfo->filename) == 0) {
    /* discard symlink which is containing multiple " -> " */
    if((finfo->filetype == CURLFILETYPE_SYMLINK) &...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `continue`

```
            Curl_dyn_reset(&infop->buf);
            continue;
          }
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `control`

```
        if(parser->item_length < 9) {
          if(!strchr("0123456789-", c)) { /* only simple control */
            parser->error = CURLE_FTP_BAD_FI...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `correct`

```

  /* get correct fnmatch callback */
  compare = data->set.fnmatch;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `corresponding`

```

  /* filter pattern-corresponding filenames */
  Curl_set_in_callback(data, true);
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `curl_fileinfo`

```
  bool add = TRUE;
  struct curl_fileinfo *finfo = &infop->info;

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `curl_fnmatch`

```
#include "ftplistparser.h"
#include "curl_fnmatch.h"
#include "curl_memory.h"
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `curl_fnmatch_callback`

```
{
  curl_fnmatch_callback compare;
  struct WildcardData *wc = data->wildcard;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `curl_memory`

```
#include "curl_fnmatch.h"
#include "curl_memory.h"
#include "multiif.h"
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `curl_off_t`

```
            char *p;
            curl_off_t fsize;
            mem[parser->item_offset + parser->item_length - 1] = 0;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `curlx_strtoofft`

```
            mem[parser->item_offset + parser->item_length - 1] = 0;
            if(!curlx_strtoofft(mem + parser->item_offset,
                       ...
```

[↑ Back to docs](ftplistparser_c_docs.md)


## D

### `DEBUGASSERT`

```
  }
  DEBUGASSERT(wc->ftpwc == NULL);

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `DIR`

```
 * 5) DOS style
 * 01-29-97 11:32PM <DIR> prog
 */
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `DOS`

```
 * lrwxr-xr-x 1 user01 ftp  512 Jan 29 23:32 prog -> prog2000
 * 5) DOS style
 * 01-29-97 11:32PM <DIR> prog
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `data`

```

#include "urldata.h"
#include "fileinfo.h"
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `deal`

```
              char *endptr = mem + 6;
              /* here we can deal with directory size, pass the leading
                 whitespace and then the...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `default`

```
          break;
        default:
          parser->error = CURLE_FTP_BAD_FILE_LIST;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `define`

```

#define FTP_LP_MALFORMATED_PERM 0x01000000

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `digits`

```
              /* here we can deal with directory size, pass the leading
                 whitespace and then the digits */
              while(ISBLANK...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `directory`

```
            parser->state.UNIX.main = PL_UNIX_FILETYPE;
            /* start FSM again not considering size of directory */
            Curl_dyn_reset...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `dirorsize`

```
    PL_WINNT_DIRORSIZE_CONTENT
  } dirorsize;
  enum {
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `discard`

```
             finfo->filename) == 0) {
    /* discard symlink which is containing multiple " -> " */
    if((finfo->filetype == CURLFILETYPE_SYMLINK) &...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `downloading`

```

/* This struct is used in wildcard downloading - for parsing LIST response */
struct ftp_parselist_data {
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `drwxr`

```
 * 1) Unix version 1
 * drwxr-xr-x 1 user01 ftp  512 Jan 29 23:32 prog
 * 2) Unix version 2
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `dtor`

```

static void fileinfo_dtor(void *user, void *element)
{
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `dynbuf`

```
    char *mem;
    size_t len; /* number of bytes of data in the dynbuf */
    char c = buffer[i];
```

[↑ Back to docs](ftplistparser_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `element`

```

static void fileinfo_dtor(void *user, void *element)
{
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `else`

```
    permissions |= 1 << 8;
  else if(str[0] != '-')
    permissions |= FTP_LP_MALFORMATED_PERM;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `endif`

```

#endif /* CURL_DISABLE_FTP */

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `endptr`

```
            if(!strncmp("total ", mem, 6)) {
              char *endptr = mem + 6;
              /* here we can deal with directory size, pass the lea...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `enum`

```

typedef enum {
  PL_UNIX_TOTALSIZE = 0,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `error`

```

  CURLcode error;
  struct fileinfo *file_data;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)


## F

### `FALSE`

```
       (strstr(finfo->strings.target, " -> "))) {
      add = FALSE;
    }
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `FILE`

```
  PL_UNIX_TOTALSIZE = 0,
  PL_UNIX_FILETYPE,
  PL_UNIX_PERMISSION,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `FSM`

```

  while(i < bufflen) { /* FSM */
    char *mem;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `FTP_LP_MALFORMATED_PERM`

```

#define FTP_LP_MALFORMATED_PERM 0x01000000

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `fail`

```
     */
    goto fail;
  }
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `false`

```
  }
  Curl_set_in_callback(data, false);

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `file_data`

```
  CURLcode error;
  struct fileinfo *file_data;
  unsigned int item_length;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `fileinfo`

```
#include "urldata.h"
#include "fileinfo.h"
#include "llist.h"
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `fileinfo_dtor`

```

static void fileinfo_dtor(void *user, void *element)
{
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `filelist`

```
{
  Curl_llist_init(&wc->filelist, fileinfo_dtor);
  wc->state = CURLWC_INIT;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `filename`

```
    PL_UNIX_FILENAME_WINDOWSEOL
  } filename;

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `filenames`

```

  /* filter pattern-corresponding filenames */
  Curl_set_in_callback(data, true);
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `filetype`

```
    /* discard symlink which is containing multiple " -> " */
    if((finfo->filetype == CURLFILETYPE_SYMLINK) && finfo->strings.target &&
       (str...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `filter`

```

  /* filter pattern-corresponding filenames */
  Curl_set_in_callback(data, true);
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `finfo`

```

static CURLcode ftp_pl_insert_finfo(struct Curl_easy *data,
                                    struct fileinfo *infop)
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `flags`

```
          }
          parser->file_data->info.flags |= CURLFINFOFLAG_KNOWN_PERM;
          parser->file_data->info.perm = perm;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `fnmatch`

```
#include "ftplistparser.h"
#include "curl_fnmatch.h"
#include "curl_memory.h"
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `fnmatch_data`

```
  Curl_set_in_callback(data, true);
  if(compare(data->set.fnmatch_data, wc->pattern,
             finfo->filename) == 0) {
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `following`

```
            parser->state.UNIX.sub.symlink = PL_UNIX_SYMLINK_PRETARGET4;
            /* now place where is symlink following */
            mem[parser...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `for`

```

/* This struct is used in wildcard downloading - for parsing LIST response */
struct ftp_parselist_data {
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `format`

```
  if(parser->os_type == OS_TYPE_UNKNOWN && bufflen > 0) {
    /* considering info about FILE response format */
    parser->os_type = ISDIGIT(buffer[0...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `free`

```
  Curl_llist_destroy(&wc->filelist, NULL);
  free(wc->path);
  wc->path = NULL;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `fsize`

```
            char *p;
            curl_off_t fsize;
            mem[parser->item_offset + parser->item_length - 1] = 0;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `ftp`

```
 * 1) Unix version 1
 * drwxr-xr-x 1 user01 ftp  512 Jan 29 23:32 prog
 * 2) Unix version 2
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `ftp_parselist_data`

```
/* This struct is used in wildcard downloading - for parsing LIST response */
struct ftp_parselist_data {
  enum {
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `ftp_pl_get_permission`

```

static unsigned int ftp_pl_get_permission(const char *str)
{
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `ftp_pl_gettime`

```
            /*
              if(ftp_pl_gettime(parser, finfo->mem + parser->item_offset)) {
                parser->file_data->flags |= CURLFINFOFLAG_...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `ftp_pl_insert_finfo`

```

static CURLcode ftp_pl_insert_finfo(struct Curl_easy *data,
                                    struct fileinfo *infop)
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `ftp_wc`

```
  struct WildcardData *wc = data->wildcard;
  struct ftp_wc *ftpwc = wc->ftpwc;
  struct Curl_llist *llist = &wc->filelist;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `ftplistparser`

```
#include "ftp.h"
#include "ftplistparser.h"
#include "curl_fnmatch.h"
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `ftpwc`

```
  if(wc->dtor) {
    wc->dtor(wc->ftpwc);
    wc->dtor = ZERO_NULL;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)


## G

### `GROUP`

```
  PL_UNIX_USER,
  PL_UNIX_GROUP,
  PL_UNIX_SIZE,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `get`

```
    size_t perm;
    size_t symlink_target;
  } offsets;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `goto`

```
     */
    goto fail;
  }
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `group`

```
    PL_UNIX_GROUP_NAME
  } group;

```

[↑ Back to docs](ftplistparser_c_docs.md)


## H

### `HERE`

```
     * 2. call => OUT_OF_MEMORY (or other error)
     * 3. (last) call => is skipped RIGHT HERE and the error is handled later
     *    in wc_statema...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `handled`

```
     * 2. call => OUT_OF_MEMORY (or other error)
     * 3. (last) call => is skipped RIGHT HERE and the error is handled later
     *    in wc_statema...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `hardlinks`

```
              parser->file_data->info.flags |= CURLFINFOFLAG_KNOWN_HLINKCOUNT;
              parser->file_data->info.hardlinks = hlinks;
            }
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `here`

```
              char *endptr = mem + 6;
              /* here we can deal with directory size, pass the leading
                 whitespace and then the...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `hlinks`

```
    PL_UNIX_HLINKS_NUMBER
  } hlinks;

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)


## I

### `ISALNUM`

```
          if(c != ' ') {
            if(ISALNUM(c)) {
              parser->item_offset = len -1;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `ISBLANK`

```
                 whitespace and then the digits */
              while(ISBLANK(*endptr))
                endptr++;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `ISDIGIT`

```
    /* considering info about FILE response format */
    parser->os_type = ISDIGIT(buffer[0]) ? OS_TYPE_WIN_NT : OS_TYPE_UNIX;
  }
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_FTP

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `implemented`

```
/**
 * Now implemented:
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `info`

```
#include "urldata.h"
#include "fileinfo.h"
#include "llist.h"
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `infop`

```
static CURLcode ftp_pl_insert_finfo(struct Curl_easy *data,
                                    struct fileinfo *infop)
{
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `int`

```
  struct fileinfo *file_data;
  unsigned int item_length;
  size_t item_offset;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `item_length`

```
  struct fileinfo *file_data;
  unsigned int item_length;
  size_t item_offset;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `item_offset`

```
  unsigned int item_length;
  size_t item_offset;
  struct {
```

[↑ Back to docs](ftplistparser_c_docs.md)


## J

### `Jan`

```
 * 1) Unix version 1
 * drwxr-xr-x 1 user01 ftp  512 Jan 29 23:32 prog
 * 2) Unix version 2
```

[↑ Back to docs](ftplistparser_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)


## L

### `LIST`

```

/* This struct is used in wildcard downloading - for parsing LIST response */
struct ftp_parselist_data {
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `LONG_MAX`

```
            hlinks = strtol(mem + parser->item_offset, &p, 10);
            if(p[0] == '\0' && hlinks != LONG_MAX && hlinks != LONG_MIN) {
           ...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `LONG_MIN`

```
            hlinks = strtol(mem + parser->item_offset, &p, 10);
            if(p[0] == '\0' && hlinks != LONG_MAX && hlinks != LONG_MIN) {
           ...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `last`

```
#include "multiif.h"
/* The last #include file should be: */
#include "memdebug.h"
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `later`

```
     * 2. call => OUT_OF_MEMORY (or other error)
     * 3. (last) call => is skipped RIGHT HERE and the error is handled later
     *    in wc_statema...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `leading`

```
              char *endptr = mem + 6;
              /* here we can deal with directory size, pass the leading
                 whitespace and then the...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `len`

```
    PL_UNIX_FILENAME_WINDOWSEOL
  } filename;

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `list`

```
#include "fileinfo.h"
#include "llist.h"
#include "strtoofft.h"
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `llist`

```
#include "fileinfo.h"
#include "llist.h"
#include "strtoofft.h"
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `long`

```
            char *p;
            long int hlinks;
            mem[parser->item_offset + parser->item_length - 1] = 0;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `lrwxr`

```
 * 4) Unix symlink
 * lrwxr-xr-x 1 user01 ftp  512 Jan 29 23:32 prog -> prog2000
 * 5) DOS style
```

[↑ Back to docs](ftplistparser_c_docs.md)


## M

### `MAX_FTPLIST_BUFFER`

```

#define MAX_FTPLIST_BUFFER 10000 /* arbitrarily set */

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `main`

```
  PL_UNIX_SYMLINK
} pl_unix_mainstate;

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `mem`

```
#include "curl_fnmatch.h"
#include "curl_memory.h"
#include "multiif.h"
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `memdebug`

```
/* The last #include file should be: */
#include "memdebug.h"

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `memory`

```
#include "curl_fnmatch.h"
#include "curl_memory.h"
#include "multiif.h"
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `multiif`

```
#include "curl_memory.h"
#include "multiif.h"
/* The last #include file should be: */
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `multiple`

```
             finfo->filename) == 0) {
    /* discard symlink which is containing multiple " -> " */
    if((finfo->filetype == CURLFILETYPE_SYMLINK) &...
```

[↑ Back to docs](ftplistparser_c_docs.md)


## N

### `NULL`

```
    wc->dtor(wc->ftpwc);
    wc->dtor = ZERO_NULL;
    wc->ftpwc = NULL;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Now`

```
/**
 * Now implemented:
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `nmemb`

```

size_t Curl_ftp_parselist(char *buffer, size_t size, size_t nmemb,
                          void *connptr)
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `not`

```
    struct curl_fileinfo *finfo;
    if(!parser->file_data) { /* tmp file data is not allocated yet */
      parser->file_data = Curl_fileinfo_alloc()...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `now`

```
            parser->state.UNIX.sub.symlink = PL_UNIX_SYMLINK_PRETARGET4;
            /* now place where is symlink following */
            mem[parser...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `number`

```
    char *mem;
    size_t len; /* number of bytes of data in the dynbuf */
    char c = buffer[i];
```

[↑ Back to docs](ftplistparser_c_docs.md)


## O

### `OS_TYPE_UNIX`

```
    OS_TYPE_UNKNOWN = 0,
    OS_TYPE_UNIX,
    OS_TYPE_WIN_NT
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `OS_TYPE_UNKNOWN`

```
  enum {
    OS_TYPE_UNKNOWN = 0,
    OS_TYPE_UNIX,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `OS_TYPE_WIN_NT`

```
    OS_TYPE_UNIX,
    OS_TYPE_WIN_NT
  } os_type;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `OUT_OF_MEMORY`

```
     * 1. call => OK..
     * 2. call => OUT_OF_MEMORY (or other error)
     * 3. (last) call => is skipped RIGHT HERE and the error is handled later
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `offsets`

```
    size_t symlink_target;
  } offsets;
};
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `only`

```
        if(parser->item_length < 9) {
          if(!strchr("0123456789-", c)) { /* only simple control */
            parser->error = CURLE_FTP_BAD_FI...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `os_type`

```
    OS_TYPE_WIN_NT
  } os_type;

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `other`

```
    permissions |= FTP_LP_MALFORMATED_PERM;
  /* others */
  if(str[6] == 'r')
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `others`

```
    permissions |= FTP_LP_MALFORMATED_PERM;
  /* others */
  if(str[6] == 'r')
```

[↑ Back to docs](ftplistparser_c_docs.md)


## P

### `PL_UNIX_FILENAME`

```
  PL_UNIX_TIME,
  PL_UNIX_FILENAME,
  PL_UNIX_SYMLINK
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_FILENAME_NAME`

```
    PL_UNIX_FILENAME_PRESPACE = 0,
    PL_UNIX_FILENAME_NAME,
    PL_UNIX_FILENAME_WINDOWSEOL
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_FILENAME_PRESPACE`

```
  enum {
    PL_UNIX_FILENAME_PRESPACE = 0,
    PL_UNIX_FILENAME_NAME,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_FILENAME_WINDOWSEOL`

```
    PL_UNIX_FILENAME_NAME,
    PL_UNIX_FILENAME_WINDOWSEOL
  } filename;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_FILETYPE`

```
  PL_UNIX_TOTALSIZE = 0,
  PL_UNIX_FILETYPE,
  PL_UNIX_PERMISSION,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_GROUP`

```
  PL_UNIX_USER,
  PL_UNIX_GROUP,
  PL_UNIX_SIZE,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_GROUP_NAME`

```
    PL_UNIX_GROUP_PRESPACE = 0,
    PL_UNIX_GROUP_NAME
  } group;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_GROUP_PRESPACE`

```
  enum {
    PL_UNIX_GROUP_PRESPACE = 0,
    PL_UNIX_GROUP_NAME
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_HLINKS`

```
  PL_UNIX_PERMISSION,
  PL_UNIX_HLINKS,
  PL_UNIX_USER,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_HLINKS_NUMBER`

```
    PL_UNIX_HLINKS_PRESPACE = 0,
    PL_UNIX_HLINKS_NUMBER
  } hlinks;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_HLINKS_PRESPACE`

```
  enum {
    PL_UNIX_HLINKS_PRESPACE = 0,
    PL_UNIX_HLINKS_NUMBER
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_PERMISSION`

```
  PL_UNIX_FILETYPE,
  PL_UNIX_PERMISSION,
  PL_UNIX_HLINKS,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_SIZE`

```
  PL_UNIX_GROUP,
  PL_UNIX_SIZE,
  PL_UNIX_TIME,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_SIZE_NUMBER`

```
    PL_UNIX_SIZE_PRESPACE = 0,
    PL_UNIX_SIZE_NUMBER
  } size;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_SIZE_PRESPACE`

```
  enum {
    PL_UNIX_SIZE_PRESPACE = 0,
    PL_UNIX_SIZE_NUMBER
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_SYMLINK`

```
  PL_UNIX_FILENAME,
  PL_UNIX_SYMLINK
} pl_unix_mainstate;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_SYMLINK_NAME`

```
    PL_UNIX_SYMLINK_PRESPACE = 0,
    PL_UNIX_SYMLINK_NAME,
    PL_UNIX_SYMLINK_PRETARGET1,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_SYMLINK_PRESPACE`

```
  enum {
    PL_UNIX_SYMLINK_PRESPACE = 0,
    PL_UNIX_SYMLINK_NAME,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_SYMLINK_PRETARGET1`

```
    PL_UNIX_SYMLINK_NAME,
    PL_UNIX_SYMLINK_PRETARGET1,
    PL_UNIX_SYMLINK_PRETARGET2,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_SYMLINK_PRETARGET2`

```
    PL_UNIX_SYMLINK_PRETARGET1,
    PL_UNIX_SYMLINK_PRETARGET2,
    PL_UNIX_SYMLINK_PRETARGET3,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_SYMLINK_PRETARGET3`

```
    PL_UNIX_SYMLINK_PRETARGET2,
    PL_UNIX_SYMLINK_PRETARGET3,
    PL_UNIX_SYMLINK_PRETARGET4,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_SYMLINK_PRETARGET4`

```
    PL_UNIX_SYMLINK_PRETARGET3,
    PL_UNIX_SYMLINK_PRETARGET4,
    PL_UNIX_SYMLINK_TARGET,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_SYMLINK_TARGET`

```
    PL_UNIX_SYMLINK_PRETARGET4,
    PL_UNIX_SYMLINK_TARGET,
    PL_UNIX_SYMLINK_WINDOWSEOL
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_SYMLINK_WINDOWSEOL`

```
    PL_UNIX_SYMLINK_TARGET,
    PL_UNIX_SYMLINK_WINDOWSEOL
  } symlink;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_TIME`

```
  PL_UNIX_SIZE,
  PL_UNIX_TIME,
  PL_UNIX_FILENAME,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_TIME_PART1`

```
    PL_UNIX_TIME_PREPART1 = 0,
    PL_UNIX_TIME_PART1,
    PL_UNIX_TIME_PREPART2,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_TIME_PART2`

```
    PL_UNIX_TIME_PREPART2,
    PL_UNIX_TIME_PART2,
    PL_UNIX_TIME_PREPART3,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_TIME_PART3`

```
    PL_UNIX_TIME_PREPART3,
    PL_UNIX_TIME_PART3
  } time;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_TIME_PREPART1`

```
  enum {
    PL_UNIX_TIME_PREPART1 = 0,
    PL_UNIX_TIME_PART1,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_TIME_PREPART2`

```
    PL_UNIX_TIME_PART1,
    PL_UNIX_TIME_PREPART2,
    PL_UNIX_TIME_PART2,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_TIME_PREPART3`

```
    PL_UNIX_TIME_PART2,
    PL_UNIX_TIME_PREPART3,
    PL_UNIX_TIME_PART3
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_TOTALSIZE`

```
typedef enum {
  PL_UNIX_TOTALSIZE = 0,
  PL_UNIX_FILETYPE,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_TOTALSIZE_INIT`

```
  enum {
    PL_UNIX_TOTALSIZE_INIT = 0,
    PL_UNIX_TOTALSIZE_READING
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_TOTALSIZE_READING`

```
    PL_UNIX_TOTALSIZE_INIT = 0,
    PL_UNIX_TOTALSIZE_READING
  } total_dirsize;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_USER`

```
  PL_UNIX_HLINKS,
  PL_UNIX_USER,
  PL_UNIX_GROUP,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_USER_PARSING`

```
    PL_UNIX_USER_PRESPACE = 0,
    PL_UNIX_USER_PARSING
  } user;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_UNIX_USER_PRESPACE`

```
  enum {
    PL_UNIX_USER_PRESPACE = 0,
    PL_UNIX_USER_PARSING
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_WINNT_DATE`

```
typedef enum {
  PL_WINNT_DATE = 0,
  PL_WINNT_TIME,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_WINNT_DIRORSIZE`

```
  PL_WINNT_TIME,
  PL_WINNT_DIRORSIZE,
  PL_WINNT_FILENAME
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_WINNT_DIRORSIZE_CONTENT`

```
    PL_WINNT_DIRORSIZE_PRESPACE = 0,
    PL_WINNT_DIRORSIZE_CONTENT
  } dirorsize;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_WINNT_DIRORSIZE_PRESPACE`

```
  enum {
    PL_WINNT_DIRORSIZE_PRESPACE = 0,
    PL_WINNT_DIRORSIZE_CONTENT
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_WINNT_FILENAME`

```
  PL_WINNT_DIRORSIZE,
  PL_WINNT_FILENAME
} pl_winNT_mainstate;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_WINNT_FILENAME_CONTENT`

```
    PL_WINNT_FILENAME_PRESPACE = 0,
    PL_WINNT_FILENAME_CONTENT,
    PL_WINNT_FILENAME_WINEOL
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_WINNT_FILENAME_PRESPACE`

```
  enum {
    PL_WINNT_FILENAME_PRESPACE = 0,
    PL_WINNT_FILENAME_CONTENT,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_WINNT_FILENAME_WINEOL`

```
    PL_WINNT_FILENAME_CONTENT,
    PL_WINNT_FILENAME_WINEOL
  } filename;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_WINNT_TIME`

```
  PL_WINNT_DATE = 0,
  PL_WINNT_TIME,
  PL_WINNT_DIRORSIZE,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_WINNT_TIME_PRESPACE`

```
  enum {
    PL_WINNT_TIME_PRESPACE = 0,
    PL_WINNT_TIME_TIME
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `PL_WINNT_TIME_TIME`

```
    PL_WINNT_TIME_PRESPACE = 0,
    PL_WINNT_TIME_TIME
  } time;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `parser`

```
#include "ftp.h"
#include "ftplistparser.h"
#include "curl_fnmatch.h"
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `parserp`

```

void Curl_ftp_parselist_data_free(struct ftp_parselist_data **parserp)
{
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `parsing`

```

/* This struct is used in wildcard downloading - for parsing LIST response */
struct ftp_parselist_data {
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `pass`

```
              char *endptr = mem + 6;
              /* here we can deal with directory size, pass the leading
                 whitespace and then the...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `path`

```
  Curl_llist_destroy(&wc->filelist, NULL);
  free(wc->path);
  wc->path = NULL;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `pattern`

```
  wc->path = NULL;
  free(wc->pattern);
  wc->pattern = NULL;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `perm`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `permissions`

```
{
  unsigned int permissions = 0;
  /* USER */
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `pl_data`

```

CURLcode Curl_ftp_parselist_geterror(struct ftp_parselist_data *pl_data)
{
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `pl_unix_mainstate`

```
  PL_UNIX_SYMLINK
} pl_unix_mainstate;

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `pl_unix_substate`

```
  } symlink;
} pl_unix_substate;

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `place`

```
            parser->state.UNIX.sub.symlink = PL_UNIX_SYMLINK_PRETARGET4;
            /* now place where is symlink following */
            mem[parser...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `pointers`

```

  /* set the finfo pointers */
  char *str = Curl_dyn_ptr(&infop->buf);
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `previous`

```

  if(parser->error) { /* error in previous call */
    /* scenario:
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `prog`

```
 * 1) Unix version 1
 * drwxr-xr-x 1 user01 ftp  512 Jan 29 23:32 prog
 * 2) Unix version 2
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `prog2000`

```
 * 4) Unix symlink
 * lrwxr-xr-x 1 user01 ftp  512 Jan 29 23:32 prog -> prog2000
 * 5) DOS style
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftplistparser_c_docs.md)


## R

### `RIGHT`

```
     * 2. call => OUT_OF_MEMORY (or other error)
     * 3. (last) call => is skipped RIGHT HERE and the error is handled later
     *    in wc_statema...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `response`

```

/* This struct is used in wildcard downloading - for parsing LIST response */
struct ftp_parselist_data {
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `result`

```
  size_t i = 0;
  CURLcode result;
  size_t retsize = bufflen;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `retsize`

```
  CURLcode result;
  size_t retsize = bufflen;

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `return`

```

  return CURLE_OK;
}
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `rwx`

```
 * 1) Unix version 1
 * drwxr-xr-x 1 user01 ftp  512 Jan 29 23:32 prog
 * 2) Unix version 2
```

[↑ Back to docs](ftplistparser_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `scenario`

```
  if(parser->error) { /* error in previous call */
    /* scenario:
     * 1. call => OK..
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `simple`

```
        if(parser->item_length < 9) {
          if(!strchr("0123456789-", c)) { /* only simple control */
            parser->error = CURLE_FTP_BAD_FI...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `size`

```
    PL_UNIX_TOTALSIZE_READING
  } total_dirsize;

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `size_t`

```
  unsigned int item_length;
  size_t item_offset;
  struct {
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `sizeof`

```
{
  return calloc(1, sizeof(struct ftp_parselist_data));
}
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `skipped`

```
     * 2. call => OUT_OF_MEMORY (or other error)
     * 3. (last) call => is skipped RIGHT HERE and the error is handled later
     *    in wc_statema...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `start`

```
            parser->state.UNIX.main = PL_UNIX_FILETYPE;
            /* start FSM again not considering size of directory */
            Curl_dyn_reset...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `state`

```
  PL_UNIX_SYMLINK
} pl_unix_mainstate;

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `static`

```

static void fileinfo_dtor(void *user, void *element)
{
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `strchr`

```
        if(parser->item_length <= 9) {
          if(!strchr("rwx-tTsS", c)) {
            parser->error = CURLE_FTP_BAD_FILE_LIST;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `strcmp`

```
            mem[parser->item_offset + parser->item_length - 1] = 0;
            if(strcmp("<DIR>", mem + parser->item_offset) == 0) {
              fi...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `strings`

```
  finfo->filename       = str + parser->offsets.filename;
  finfo->strings.group  = parser->offsets.group ?
                          str + parser->of...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `strncmp`

```
            mem[parser->item_length - 1] = 0;
            if(!strncmp("total ", mem, 6)) {
              char *endptr = mem + 6;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `strstr`

```
    if((finfo->filetype == CURLFILETYPE_SYMLINK) && finfo->strings.target &&
       (strstr(finfo->strings.target, " -> "))) {
      add = FALSE;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `strtol`

```
            mem[parser->item_offset + parser->item_length - 1] = 0;
            hlinks = strtol(mem + parser->item_offset, &p, 10);
            if(p[0...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `strtoofft`

```
#include "llist.h"
#include "strtoofft.h"
#include "ftp.h"
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `struct`

```

/* This struct is used in wildcard downloading - for parsing LIST response */
struct ftp_parselist_data {
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `style`

```
 * lrwxr-xr-x 1 user01 ftp  512 Jan 29 23:32 prog -> prog2000
 * 5) DOS style
 * 01-29-97 11:32PM <DIR> prog
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `sub`

```
  } symlink;
} pl_unix_substate;

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `switch`

```

    switch(parser->os_type) {
    case OS_TYPE_UNIX:
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `symlink`

```
 * drwxr-xr-x 1      1   1  512 Jan 29 23:32 prog
 * 4) Unix symlink
 * lrwxr-xr-x 1 user01 ftp  512 Jan 29 23:32 prog -> prog2000
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `symlink_target`

```
    size_t perm;
    size_t symlink_target;
  } offsets;
```

[↑ Back to docs](ftplistparser_c_docs.md)


## T

### `TRUE`

```
  struct ftp_parselist_data *parser = ftpwc->parser;
  bool add = TRUE;
  struct curl_fileinfo *finfo = &infop->info;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `target`

```
    size_t perm;
    size_t symlink_target;
  } offsets;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `terminate`

```
          }
          mem[10] = 0; /* terminate permissions */
          perm = ftp_pl_get_permission(mem + parser->item_offset);
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `then`

```
              /* here we can deal with directory size, pass the leading
                 whitespace and then the digits */
              while(ISBLANK...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `time`

```
    PL_UNIX_TIME_PART3
  } time;

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `tmp`

```
    struct curl_fileinfo *finfo;
    if(!parser->file_data) { /* tmp file data is not allocated yet */
      parser->file_data = Curl_fileinfo_alloc()...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `total`

```
    PL_UNIX_TOTALSIZE_READING
  } total_dirsize;

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `total_dirsize`

```
    PL_UNIX_TOTALSIZE_READING
  } total_dirsize;

```

[↑ Back to docs](ftplistparser_c_docs.md)

### `true`

```
  /* filter pattern-corresponding filenames */
  Curl_set_in_callback(data, true);
  if(compare(data->set.fnmatch_data, wc->pattern,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `type`

```

typedef enum {
  PL_UNIX_TOTALSIZE = 0,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `typedef`

```

typedef enum {
  PL_UNIX_TOTALSIZE = 0,
```

[↑ Back to docs](ftplistparser_c_docs.md)


## U

### `UNIX`

```
typedef enum {
  PL_UNIX_TOTALSIZE = 0,
  PL_UNIX_FILETYPE,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `USER`

```
  PL_UNIX_HLINKS,
  PL_UNIX_USER,
  PL_UNIX_GROUP,
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `Unix`

```
 *
 * 1) Unix version 1
 * drwxr-xr-x 1 user01 ftp  512 Jan 29 23:32 prog
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `union`

```

typedef union {
  enum {
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `unsigned`

```
  struct fileinfo *file_data;
  unsigned int item_length;
  size_t item_offset;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include "fileinfo.h"
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `used`

```

/* This struct is used in wildcard downloading - for parsing LIST response */
struct ftp_parselist_data {
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `user`

```
 * 1) Unix version 1
 * drwxr-xr-x 1 user01 ftp  512 Jan 29 23:32 prog
 * 2) Unix version 2
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `user01`

```
 * 1) Unix version 1
 * drwxr-xr-x 1 user01 ftp  512 Jan 29 23:32 prog
 * 2) Unix version 2
```

[↑ Back to docs](ftplistparser_c_docs.md)


## V

### `version`

```
 *
 * 1) Unix version 1
 * drwxr-xr-x 1 user01 ftp  512 Jan 29 23:32 prog
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `void`

```

static void fileinfo_dtor(void *user, void *element)
{
```

[↑ Back to docs](ftplistparser_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `WildcardData`

```

CURLcode Curl_wildcard_init(struct WildcardData *wc)
{
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `wc_statemach`

```
     * 3. (last) call => is skipped RIGHT HERE and the error is handled later
     *    in wc_statemach()
     */
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `wcp`

```

void Curl_wildcard_dtor(struct WildcardData **wcp)
{
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `where`

```
            parser->state.UNIX.sub.symlink = PL_UNIX_SYMLINK_PRETARGET4;
            /* now place where is symlink following */
            mem[parser...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `while`

```

  while(i < bufflen) { /* FSM */
    char *mem;
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `whitespace`

```
              /* here we can deal with directory size, pass the leading
                 whitespace and then the digits */
              while(ISBLANK...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `wildcard`

```

/* This struct is used in wildcard downloading - for parsing LIST response */
struct ftp_parselist_data {
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `with`

```
              char *endptr = mem + 6;
              /* here we can deal with directory size, pass the leading
                 whitespace and then the...
```

[↑ Back to docs](ftplistparser_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `yet`

```
    struct curl_fileinfo *finfo;
    if(!parser->file_data) { /* tmp file data is not allocated yet */
      parser->file_data = Curl_fileinfo_alloc()...
```

[↑ Back to docs](ftplistparser_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftplistparser_c_docs.md)


## Z

### `ZERO_NULL`

```
    wc->dtor(wc->ftpwc);
    wc->dtor = ZERO_NULL;
    wc->ftpwc = NULL;
```

[↑ Back to docs](ftplistparser_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
