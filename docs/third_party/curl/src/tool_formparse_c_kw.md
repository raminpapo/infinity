# Keywords Index: tool_formparse.c

**Source:** `third_party/curl/src/tool_formparse.c`
**Total Keywords:** 500

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Allocate`

```

  /* Allocate the main mime structure if needed. */
  if(!*mimecurrent) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Always`

```
  curl_off_t bytesleft;
  (void) size;  /* Always 1: ignored. */

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Append`

```

/* Append slist item and return -1 if failed. */
static int slist_append(struct curl_slist **plist, const char *data)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `added`

```
 *
 * If you want custom headers added for a single part, write them in a separate
 * file and do like this:
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `after`

```
 * helper function to get a word from form param
 * after call get_parm_word, str either point to string end
 * or point to any of end chars.
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `allowed`

```
  else if(type)
    warnf(config->global, "Field content type not allowed here: %s", type);

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `another`

```
        /* *contp could be '\0', so we just check with the delimiter */
      } while(sep); /* loop if there is another filename */
      part = (*mim...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `any`

```
 * after call get_parm_word, str either point to string end
 * or point to any of end chars.
 */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `append`

```
/* Append slist item and return -1 if failed. */
static int slist_append(struct curl_slist **plist, const char *data)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `appropriate`

```
 *
 * Reads a 'name=value' parameter and builds the appropriate linked list.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `arg`

```
size_t tool_mime_stdin_read(char *buffer,
                            size_t size, size_t nitems, void *arg)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)


## B

### `back`

```

/* Mime part callbacks for stdin. */
size_t tool_mime_stdin_read(char *buffer,
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `backslash`

```
 * else curl will fail to figure out the correct filename. if the filename
 * tobe quoted contains '"' or '\', '"' and '\' must be escaped by backslas...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `been`

```
        if(!stdinsize) {
          /* Zero-length data has been freed. Re-create it. */
          data = strdup("");
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `beyond`

```

      /* now point beyond the content-type specifier */
      p = type + strlen(type_major) + strlen(type_minor) + 1;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `block`

```
    else {
      /* unknown prefix, skip to next block */
      char *unknown = get_param_word(config, &p, &endpos, endchar);
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `bool`

```
                                                const char *filename,
                                                bool isremotefile,
             ...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `both`

```
        /* since this was a file, it may have a content-type specifier
           at the end too, or a filename. Or both. */
        ++contp;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `break`

```
        result = CURLE_READ_ERROR;
        break;
      default:
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `buffer`

```
    origin = ftell(stdin);
    /* If stdin is a regular file, do not buffer data but read it
       when needed. */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `build`

```
 *
 * Reads a 'name=value' parameter and builds the appropriate linked list.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `builds`

```
 *
 * Reads a 'name=value' parameter and builds the appropriate linked list.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `bytesleft`

```
  struct tool_mime *sip = (struct tool_mime *) arg;
  curl_off_t bytesleft;
  (void) size;  /* Always 1: ignored. */
```

[↑ Back to docs](tool_formparse_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `CURL`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `CURLE_OK`

```
{
  CURLcode result = CURLE_OK;
  struct tool_mime *m = NULL;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```

  *errcode = CURLE_OUT_OF_MEMORY;
  if(strcmp(filename, "-")) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `CURLE_READ_ERROR`

```
      case PARAM_READ_ERROR:
        result = CURLE_READ_ERROR;
        break;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `CURL_READFUNC_ABORT`

```
        }
        return CURL_READFUNC_ABORT;
      }
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `CURL_SEEKFUNC_CANTSEEK`

```
  if(offset < 0)
    return CURL_SEEKFUNC_CANTSEEK;
  if(!sip->data) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `CURL_SEEKFUNC_OK`

```
  sip->curpos = offset;
  return CURL_SEEKFUNC_OK;
}
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `CURL_ZERO_TERMINATED`

```
      case TOOLMIME_DATA:
        ret = curl_mime_data(part, m->data, CURL_ZERO_TERMINATED);
        break;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `CURLcode`

```
                                                bool isremotefile,
                                                CURLcode *errcode)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `C_VAR`

```
#ifdef __VMS
       sbuf.st_fab_rfm != FAB$C_VAR && sbuf.st_fab_rfm != FAB$C_VFC &&
#endif
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `C_VFC`

```
#ifdef __VMS
       sbuf.st_fab_rfm != FAB$C_VAR && sbuf.st_fab_rfm != FAB$C_VFC &&
#endif
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Cannot`

```
        if(!fp)
          warnf(config->global, "Cannot read from %s: %s", hdrfile,
                strerror(errno));
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Content`

```
 * in case the filename contain ',' or ';'. Supports specified
 * given Content-Type of the files. Such as ';type=<content-type>'.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Curl_safefree`

```
    if(!m)
      Curl_safefree(data);
    else {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `call`

```
{
  struct tool_mime *m = (struct tool_mime *) calloc(1, sizeof(*m));

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `callbacks`

```

/* Mime part callbacks for stdin. */
size_t tool_mime_stdin_read(char *buffer,
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `calloc`

```
{
  struct tool_mime *m = (struct tool_mime *) calloc(1, sizeof(*m));

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `can`

```
      /* verify that this is a fine type specifier */
      if(2 != sscanf(type, "%127[^/ ]/%127[^;, \n]", type_major, type_minor)) {
        warnf(co...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `case`

```

#include "strcase.h"

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `cases`

```
      default:
        /* Other cases not possible in this context. */
        break;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `char`

```
static struct tool_mime *tool_mime_new_data(struct tool_mime *parent,
                                            char *mime_data)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `chars`

```
 * after call get_parm_word, str either point to string end
 * or point to any of end chars.
 */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `check`

```

    if(!endct && checkprefix("type=", p)) {
      for(p += 5; ISSPACE(*p); p++)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `checkprefix`

```

    if(!endct && checkprefix("type=", p)) {
      for(p += 5; ISSPACE(*p); p++)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `come`

```
        /* now contp point to comma or string end.
           If more files to come, make sure we have multiparts. */
        if(!subparts) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `comma`

```

        /* now contp point to comma or string end.
           If more files to come, make sure we have multiparts. */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `config`

```
        /* Show error only once. */
        if(sip->config) {
          warnf(sip->config, "stdin: %s", strerror(errno));
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `const`

```
static struct tool_mime *tool_mime_new_filedata(struct tool_mime *parent,
                                                const char *filename,
      ...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `contain`

```
 * Specify files to upload with 'name=@filename', or 'name=@"filename"'
 * in case the filename contain ',' or ';'. Supports specified
 * given Conten...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `contains`

```
 *
 * If filename/path contains ',' or ';', it must be quoted by double-quotes,
 * else curl will fail to figure out the correct filename. if the file...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `content`

```
      if(2 != sscanf(type, "%127[^/ ]/%127[^;, \n]", type_major, type_minor)) {
        warnf(config->global, "Illegally formatted content-type field"...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `contents`

```
{
  /* input MUST be a string in the format 'name=contents' and we will
     build a linked list with the info */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `context`

```
      default:
        /* Other cases not possible in this context. */
        break;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `continue`

```
          ptr += 2;
          continue;
        }
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `contp`

```
  char *contents = NULL;
  char *contp;
  char *data;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `correct`

```
 * If filename/path contains ',' or ';', it must be quoted by double-quotes,
 * else curl will fail to figure out the correct filename. if the filenam...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `could`

```

        /* *contp could be '\0', so we just check with the delimiter */
      } while(sep); /* loop if there is another filename */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `create`

```
        if(!stdinsize) {
          /* Zero-length data has been freed. Re-create it. */
          data = strdup("");
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curl_mime`

```
static CURLcode tool2curlparts(CURL *curl, struct tool_mime *m,
                               curl_mime *mime)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curl_mime_addpart`

```
    if(!ret) {
      part = curl_mime_addpart(mime);
      if(!part)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curl_mime_data`

```
      case TOOLMIME_DATA:
        ret = curl_mime_data(part, m->data, CURL_ZERO_TERMINATED);
        break;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curl_mime_data_cb`

```
      case TOOLMIME_STDINDATA:
        ret = curl_mime_data_cb(part, m->size,
                                (curl_read_callback) tool_mime_stdin_rea...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curl_mime_encoder`

```
    if(!ret)
      ret = curl_mime_encoder(part, m->encoder);
    if(!ret)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curl_mime_filedata`

```
      case TOOLMIME_FILEDATA:
        ret = curl_mime_filedata(part, m->data);
        if(!ret && m->kind == TOOLMIME_FILEDATA && !filename)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curl_mime_filename`

```
        if(!ret && m->kind == TOOLMIME_FILEDATA && !filename)
          ret = curl_mime_filename(part, NULL);
        break;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curl_mime_free`

```
          if(ret)
            curl_mime_free(submime);
        }
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curl_mime_headers`

```
    if(!ret)
      ret = curl_mime_headers(part, m->headers, 0);
    if(!ret)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curl_mime_init`

```

  *mime = curl_mime_init(curl);
  if(!*mime)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curl_mime_name`

```
    if(!ret)
      ret = curl_mime_name(part, m->name);
  }
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curl_mime_subparts`

```
        if(!ret) {
          ret = curl_mime_subparts(part, submime);
          if(ret)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curl_mime_type`

```
    if(!ret)
      ret = curl_mime_type(part, m->type);
    if(!ret)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curl_mimepart`

```
  CURLcode ret = CURLE_OK;
  curl_mimepart *part = NULL;
  curl_mime *submime = NULL;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curl_off_t`

```
    char *data = NULL;
    curl_off_t size;
    curl_off_t origin;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curl_read_callback`

```
        ret = curl_mime_data_cb(part, m->size,
                                (curl_read_callback) tool_mime_stdin_read,
                            ...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curl_seek_callback`

```
                                (curl_read_callback) tool_mime_stdin_read,
                                (curl_seek_callback) tool_mime_stdin_seek,
...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curl_slist`

```
    Curl_safefree(mime->data);
    curl_slist_free_all(mime->headers);
    free(mime);
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curl_slist_append`

```
{
  struct curl_slist *s = curl_slist_append(*plist, data);

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curl_slist_free_all`

```
    Curl_safefree(mime->data);
    curl_slist_free_all(mime->headers);
    free(mime);
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curlx`

```
/* use our own printf() functions */
#include "curlx.h"

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curlx_sotouz`

```
    if(curlx_uztoso(nitems) > bytesleft)
      nitems = curlx_sotouz(bytesleft);
  }
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curlx_uztoso`

```
      }
      size = curlx_uztoso(stdinsize);
      origin = 0;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `curpos`

```
      m->size = size;
      m->curpos = 0;
      if(!isremotefile)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `current`

```
    if(c == EOF || (!pos && !ISSPACE(c))) {
      /* Strip and flush the current header. */
      while(hdrlen && ISSPACE(hdrbuf[hdrlen - 1]))
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `custom`

```
 *
 * If you want custom headers added for a single part, write them in a separate
 * file and do like this:
```

[↑ Back to docs](tool_formparse_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Done`

```
      }
      return 0;    /* Done. */
    case '\r':
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `data`

```

static struct tool_mime *tool_mime_new_data(struct tool_mime *parent,
                                            char *mime_data)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `default`

```
        break;
      default:
        if(!stdinsize) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `define`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `delay`

```
            /* An error occurred while reading stdin: if read has started,
               issue the error now. Else, delay it until processed by
     ...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `delimiter`

```

        /* *contp could be '\0', so we just check with the delimiter */
      } while(sep); /* loop if there is another filename */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `dev`

```
 *
 * 'name=@filename;filename=/dev/null' or quote the faked filename like:
 * 'name=@filename;filename="play, play, and play.txt"'
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `direct`

```
    }
    else {  /* Not suitable for direct use, buffer stdin data. */
      size_t stdinsize = 0;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `does`

```
 * If literal_value is set, any initial '@' or '<' in the value string
 * loses its special meaning, as does any embedded ';type='.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `double`

```
            escape = ptr;
          /* skip escape of back-slash or double-quote */
          ptr += 2;
```

[↑ Back to docs](tool_formparse_c_docs.md)


## E

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `EOF`

```
    int c = getc(fp);
    if(c == EOF || (!pos && !ISSPACE(c))) {
      /* Strip and flush the current header. */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Else`

```
            /* An error occurred while reading stdin: if read has started,
               issue the error now. Else, delay it until processed by
     ...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Ending`

```
    else if(!name && !strcmp(contp, ")") && !literal_value) {
      /* Ending a multipart. */
      if(*mimecurrent == *mimeroot) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `each`

```
 *
 * If you want content-types specified for each too, write them like:
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `else`

```
      free(mime_data_copy);
    else
      m->data = mime_data_copy;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `embedded`

```
 * If literal_value is set, any initial '@' or '<' in the value string
 * loses its special meaning, as does any embedded ';type='.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `encoder`

```
    Curl_safefree(mime->type);
    Curl_safefree(mime->encoder);
    Curl_safefree(mime->data);
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `end`

```
       sbuf.st_fab_rfm != FAB$C_VAR && sbuf.st_fab_rfm != FAB$C_VFC &&
#endif
       S_ISREG(sbuf.st_mode)) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `end_pos`

```
static char *get_param_word(struct OperationConfig *config, char **str,
                            char **end_pos, char endchar)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `endchar`

```
static char *get_param_word(struct OperationConfig *config, char **str,
                            char **end_pos, char endchar)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `endct`

```
  char type_minor[128] = "";
  char *endct = NULL;
  struct curl_slist *headers = NULL;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `endif`

```
       sbuf.st_fab_rfm != FAB$C_VAR && sbuf.st_fab_rfm != FAB$C_VFC &&
#endif
       S_ISREG(sbuf.st_mode)) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `endpos`

```
  char *encoder = NULL;
  char *endpos;
  char *tp;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `eof`

```
{
  struct tool_mime *m = (struct tool_mime *) calloc(1, sizeof(*m));

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `err`

```
                                                bool isremotefile,
                                                CURLcode *errcode)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `errcode`

```
                                                bool isremotefile,
                                                CURLcode *errcode)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `errno`

```
        if(sip->config) {
          warnf(sip->config, "stdin: %s", strerror(errno));
          sip->config = NULL;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `error`

```
      nitems = fread(buffer, 1, nitems, stdin);
      if(ferror(stdin)) {
        /* Show error only once. */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `errorf`

```
        if(slist_append(pheaders, hdrbuf)) {
          errorf(config->global, "Out of memory for field headers");
          return -1;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `escape`

```
  char *ptr2;
  char *escape = NULL;

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `escaped`

```
        if(escape) {
          /* has escape, we restore the unescaped string here */
          ptr = ptr2 = escape;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)


## F

### `FAB`

```
#ifdef __VMS
       sbuf.st_fab_rfm != FAB$C_VAR && sbuf.st_fab_rfm != FAB$C_VFC &&
#endif
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `FALLTHROUGH`

```
          filename = "-";
        FALLTHROUGH();
      case TOOLMIME_STDINDATA:
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `FALSE`

```
      if(*ptr == '"') {
        bool trailing_data = FALSE;
        *end_pos = ptr;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `FILE`

```
    if(filedup) {
      m = tool_mime_new(parent, TOOLMIME_FILE);
      if(!m)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `FOPEN_READTEXT`

```
        *endpos = '\0';
        fp = fopen(hdrfile, FOPEN_READTEXT);
        if(!fp)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Field`

```
  else if(type)
    warnf(config->global, "Field content type not allowed here: %s", type);

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `File`

```
      if(hdrlen == sizeof(hdrbuf) - 1) {
        warnf(config->global, "File %s line %d: header too long (truncated)",
              filename, lineno)...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `fail`

```

/* Append slist item and return -1 if failed. */
static int slist_append(struct curl_slist **plist, const char *data)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `failed`

```

/* Append slist item and return -1 if failed. */
static int slist_append(struct curl_slist **plist, const char *data)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `fake`

```
 *
 * To upload a file, but to fake the filename that will be included in the
 * formpost, do like this:
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `faked`

```
 *
 * 'name=@filename;filename=/dev/null' or quote the faked filename like:
 * 'name=@filename;filename="play, play, and play.txt"'
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `fclose`

```

          fclose(fp);
          if(i) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `ferror`

```
      nitems = fread(buffer, 1, nitems, stdin);
      if(ferror(stdin)) {
        /* Show error only once. */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `field`

```
/* Read headers from a file and append to list. */
static int read_field_headers(struct OperationConfig *config,
                              const c...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `figure`

```
 * If filename/path contains ',' or ';', it must be quoted by double-quotes,
 * else curl will fail to figure out the correct filename. if the filenam...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `file2memory`

```

      switch(file2memory(&data, &stdinsize, stdin)) {
      case PARAM_NO_MEM:
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `filedup`

```
    /* This is a normal file. */
    char *filedup = strdup(filename);
    if(filedup) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `filemame`

```
 * 'name=foo;headers=@headerfile' or why not
 * 'name=@filemame;headers=@headerfile'
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `filename`

```
static struct tool_mime *tool_mime_new_filedata(struct tool_mime *parent,
                                                const char *filename,
      ...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `filename2`

```
 *
 * 'name=@filename,filename2,filename3'
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `filename3`

```
 *
 * 'name=@filename,filename2,filename3'
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `fileno`

```
  else {        /* Standard input. */
    int fd = fileno(stdin);
    char *data = NULL;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `files`

```

 * Specify files to upload with 'name=@filename', or 'name=@"filename"'
 * in case the filename contain ',' or ';'. Supports specified
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `fine`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `first`

```
  char *ptr = *str;
  /* the first non-space char is here */
  char *word_begin = ptr;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `flush`

```
    if(c == EOF || (!pos && !ISSPACE(c))) {
      /* Strip and flush the current header. */
      while(hdrlen && ISSPACE(hdrbuf[hdrlen - 1]))
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `foo`

```
 *
 * 'name=foo;headers=@headerfile' or why not
 * 'name=@filemame;headers=@headerfile'
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `fopen`

```
        *endpos = '\0';
        fp = fopen(hdrfile, FOPEN_READTEXT);
        if(!fp)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `for`

```
#include "tool_paramhlp.h"
#include "tool_formparse.h"

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `form`

```
#include "tool_paramhlp.h"
#include "tool_formparse.h"

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `format`

```
      if(2 != sscanf(type, "%127[^/ ]/%127[^;, \n]", type_major, type_minor)) {
        warnf(config->global, "Illegally formatted content-type field"...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `formatted`

```
      if(2 != sscanf(type, "%127[^/ ]/%127[^;, \n]", type_major, type_minor)) {
        warnf(config->global, "Illegally formatted content-type field"...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `formparse`

```
#include "tool_paramhlp.h"
#include "tool_formparse.h"

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `formpost`

```
 * To upload a file, but to fake the filename that will be included in the
 * formpost, do like this:
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `fread`

```
      /* Read from stdin. */
      nitems = fread(buffer, 1, nitems, stdin);
      if(ferror(stdin)) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `free`

```
    if(!m)
      free(mime_data_copy);
    else
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `freed`

```
        if(!stdinsize) {
          /* Zero-length data has been freed. Re-create it. */
          data = strdup("");
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `from`

```
    if(sip->data) {
      /* Return data from memory. */
      memcpy(buffer, sip->data + curlx_sotouz(sip->curpos), nitems);
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `fseek`

```
  if(!sip->data) {
    if(fseek(stdin, (long) (offset + sip->origin), SEEK_SET))
      return CURL_SEEKFUNC_CANTSEEK;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `fstat`

```
       when needed. */
    if(fd >= 0 && origin >= 0 && !fstat(fd, &sbuf) &&
#ifdef __VMS
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `ftell`

```
    set_binmode(stdin);
    origin = ftell(stdin);
    /* If stdin is a regular file, do not buffer data but read it
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `function`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `functions`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)


## G

### `garbage`

```
        warnf(config->global,
              "garbage at end of field specification: %s", contp);
      }
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `get`

```
#include "tool_binmode.h"
#include "tool_getparam.h"
#include "tool_paramhlp.h"
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `get_param_part`

```

static int get_param_part(struct OperationConfig *config, char endchar,
                          char **str, char **pdata, char **ptype,
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `get_param_word`

```
 */
static char *get_param_word(struct OperationConfig *config, char **str,
                            char **end_pos, char endchar)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `get_parm_word`

```
 * helper function to get a word from form param
 * after call get_parm_word, str either point to string end
 * or point to any of end chars.
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `getc`

```
  for(;;) {
    int c = getc(fp);
    if(c == EOF || (!pos && !ISSPACE(c))) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `gif`

```
 *
 * 'name=@filename;type=image/gif,filename2,filename3'
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `given`

```
 * If the value is of the form '<filename', field data is read from the
 * given file.

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `global`

```
        if(trailing_data)
          warnf(config->global, "Trailing data after quoted form parameter");
        *str = ptr;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `goto`

```
      if(!(m)->field)                                                   \
        goto fail;                                                      \
  ...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `group`

```
      } while(sep); /* loop if there is another filename */
      part = (*mimecurrent)->subparts;  /* Set name on group. */
    }
```

[↑ Back to docs](tool_formparse_c_docs.md)


## H

### `Header`

```
      if(ferror(fp)) {
        errorf(config->global, "Header file %s read error: %s", filename,
               strerror(errno));
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `has`

```
        if(!stdinsize) {
          /* Zero-length data has been freed. Re-create it. */
          data = strdup("");
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `hdr`

```
{
  size_t hdrlen = 0;
  size_t pos = 0;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `hdrbuf`

```
  int lineno = 1;
  char hdrbuf[999] = ""; /* Max. header length + 1. */

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `hdrfile`

```
      if(*p == '@' || *p == '<') {
        char *hdrfile;
        FILE *fp;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `hdrlen`

```
{
  size_t hdrlen = 0;
  size_t pos = 0;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `header`

```
    Curl_safefree(mime->data);
    curl_slist_free_all(mime->headers);
    free(mime);
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `headerfile`

```
 *
 * 'name=foo;headers=@headerfile' or why not
 * 'name=@filemame;headers=@headerfile'
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `headers`

```
    Curl_safefree(mime->data);
    curl_slist_free_all(mime->headers);
    free(mime);
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `helper`

```
/*
 * helper function to get a word from form param
 * after call get_parm_word, str either point to string end
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `here`

```
  char *ptr = *str;
  /* the first non-space char is here */
  char *word_begin = ptr;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)


## I

### `ISSPACE`

```
        while(*ptr && *ptr != ';' && *ptr != endchar) {
          if(!ISSPACE(*ptr))
            trailing_data = TRUE;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Ignore`

```
    case '\r':
      continue;    /* Ignore. */
    case '\n':
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Illegally`

```
      if(2 != sscanf(type, "%127[^/ ]/%127[^;, \n]", type_major, type_minor)) {
        warnf(config->global, "Illegally formatted content-type field"...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `ifdef`

```
    if(fd >= 0 && origin >= 0 && !fstat(fd, &sbuf) &&
#ifdef __VMS
       sbuf.st_fab_rfm != FAB$C_VAR && sbuf.st_fab_rfm != FAB$C_VFC &&
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `ignored`

```
  curl_off_t bytesleft;
  (void) size;  /* Always 1: ignored. */

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `illegal`

```
        curl_slist_free_all(headers);
        return -1; /* illegal content-type syntax! */
      }
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `image`

```
 *
 * 'name=@filename;type=image/gif,filename2,filename3'
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `included`

```
 *
 * To upload a file, but to fake the filename that will be included in the
 * formpost, do like this:
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `incomment`

```
  size_t pos = 0;
  bool incomment = FALSE;
  int lineno = 1;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `indicate`

```

      /* we use the @-letter to indicate filename(s) */

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `info`

```
  /* input MUST be a string in the format 'name=contents' and we will
     build a linked list with the info */
  char *name = NULL;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `initial`

```
 *
 * If literal_value is set, any initial '@' or '<' in the value string
 * loses its special meaning, as does any embedded ';type='.
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `input`

```
  }
  else {        /* Standard input. */
    int fd = fileno(stdin);
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `instream`

```

int tool_mime_stdin_seek(void *instream, curl_off_t offset, int whence)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `int`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `internal`

```

/* Translate an internal mime tree into a libcurl mime tree. */

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `into`

```

/* Translate an internal mime tree into a libcurl mime tree. */

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `isremotefile`

```
                                                const char *filename,
                                                bool isremotefile,
             ...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `issue`

```
            /* An error occurred while reading stdin: if read has started,
               issue the error now. Else, delay it until processed by
     ...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `item`

```
size_t tool_mime_stdin_read(char *buffer,
                            size_t size, size_t nitems, void *arg)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `its`

```
 * If literal_value is set, any initial '@' or '<' in the value string
 * loses its special meaning, as does any embedded ';type='.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)


## J

### `just`

```

        /* *contp could be '\0', so we just check with the delimiter */
      } while(sep); /* loop if there is another filename */
```

[↑ Back to docs](tool_formparse_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `kind`

```
static struct tool_mime *tool_mime_new(struct tool_mime *parent,
                                       toolmimekind kind)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `length`

```
        if(!stdinsize) {
          /* Zero-length data has been freed. Re-create it. */
          data = strdup("");
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `letter`

```

      /* we use the @-letter to indicate filename(s) */

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `libcurl`

```

/* Translate an internal mime tree into a libcurl mime tree. */

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `like`

```
 * You may specify more than one file for a single name (field). Specify
 * multiple files by writing it like:
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `line`

```
  bool incomment = FALSE;
  int lineno = 1;
  char hdrbuf[999] = ""; /* Max. header length + 1. */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `lineno`

```
  bool incomment = FALSE;
  int lineno = 1;
  char hdrbuf[999] = ""; /* Max. header length + 1. */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `linked`

```
 *
 * Reads a 'name=value' parameter and builds the appropriate linked list.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `list`

```
    Curl_safefree(mime->data);
    curl_slist_free_all(mime->headers);
    free(mime);
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `literal_value`

```
 *
 * If literal_value is set, any initial '@' or '<' in the value string
 * loses its special meaning, as does any embedded ';type='.
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `long`

```
  if(!sip->data) {
    if(fseek(stdin, (long) (offset + sip->origin), SEEK_SET))
      return CURL_SEEKFUNC_CANTSEEK;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `loop`

```
        /* *contp could be '\0', so we just check with the delimiter */
      } while(sep); /* loop if there is another filename */
      part = (*mim...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `loses`

```
 * If literal_value is set, any initial '@' or '<' in the value string
 * loses its special meaning, as does any embedded ';type='.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)


## M

### `MUST`

```
{
  /* input MUST be a string in the format 'name=contents' and we will
     build a linked list with the info */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Make`

```

  /* Make a copy we can overwrite. */
  contents = strdup(input);
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Max`

```
  int lineno = 1;
  char hdrbuf[999] = ""; /* Max. header length + 1. */

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Mime`

```

/* Mime part callbacks for stdin. */
size_t tool_mime_stdin_read(char *buffer,
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `main`

```

  /* Allocate the main mime structure if needed. */
  if(!*mimecurrent) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `make`

```
        /* now contp point to comma or string end.
           If more files to come, make sure we have multiparts. */
        if(!subparts) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `meaning`

```
 * If literal_value is set, any initial '@' or '<' in the value string
 * loses its special meaning, as does any embedded ';type='.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `memcpy`

```
      /* Return data from memory. */
      memcpy(buffer, sip->data + curlx_sotouz(sip->curpos), nitems);
    }
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `memory`

```

      switch(file2memory(&data, &stdinsize, stdin)) {
      case PARAM_NO_MEM:
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `mime`

```

/* tool_mime functions. */
static struct tool_mime *tool_mime_new(struct tool_mime *parent,
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `mime_data`

```
static struct tool_mime *tool_mime_new_data(struct tool_mime *parent,
                                            char *mime_data)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `mime_data_copy`

```
{
  char *mime_data_copy;
  struct tool_mime *m = NULL;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `mimecurrent`

```
              struct tool_mime **mimeroot,
              struct tool_mime **mimecurrent,
              bool literal_value)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `mimeroot`

```
              const char *input,
              struct tool_mime **mimeroot,
              struct tool_mime **mimecurrent,
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `missing`

```
    }
    /* end quote is missing, treat it as non-quoted. */
    ptr = word_begin;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `more`

```
 *
 * You may specify more than one file for a single name (field). Specify
 * multiple files by writing it like:
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `multipart`

```
    if(*contp == '(' && !literal_value) {
      /* Starting a multipart. */
      sep = get_param_part(config, '\0',
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `multiparts`

```
        /* now contp point to comma or string end.
           If more files to come, make sure we have multiparts. */
        if(!subparts) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `multiple`

```
 * You may specify more than one file for a single name (field). Specify
 * multiple files by writing it like:
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `must`

```
 *
 * If filename/path contains ',' or ';', it must be quoted by double-quotes,
 * else curl will fail to figure out the correct filename. if the file...
```

[↑ Back to docs](tool_formparse_c_docs.md)


## N

### `NOTREACHED`

```
  }
  /* NOTREACHED */
}
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `NULL`

```
  char *mime_data_copy;
  struct tool_mime *m = NULL;

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Not`

```
    }
    else {  /* Not suitable for direct use, buffer stdin data. */
      size_t stdinsize = 0;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `name`

```
static struct tool_mime *tool_mime_new_filedata(struct tool_mime *parent,
                                                const char *filename,
      ...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `needed`

```
    /* If stdin is a regular file, do not buffer data but read it
       when needed. */
    if(fd >= 0 && origin >= 0 && !fstat(fd, &sbuf) &&
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `next`

```
    else {
      /* unknown prefix, skip to next block */
      char *unknown = get_param_word(config, &p, &endpos, endchar);
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `nitems`

```
size_t tool_mime_stdin_read(char *buffer,
                            size_t size, size_t nitems, void *arg)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `non`

```
  char *ptr = *str;
  /* the first non-space char is here */
  char *word_begin = ptr;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `normal`

```
  if(strcmp(filename, "-")) {
    /* This is a normal file. */
    char *filedup = strdup(filename);
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `not`

```
    origin = ftell(stdin);
    /* If stdin is a regular file, do not buffer data but read it
       when needed. */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `now`

```

      /* now point beyond the content-type specifier */
      p = type + strlen(type_major) + strlen(type_minor) + 1;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `null`

```
 *
 * 'name=@filename;filename=/dev/null' or quote the faked filename like:
 * 'name=@filename;filename="play, play, and play.txt"'
```

[↑ Back to docs](tool_formparse_c_docs.md)


## O

### `OperationConfig`

```
 */
static char *get_param_word(struct OperationConfig *config, char **str,
                            char **end_pos, char endchar)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Other`

```
      default:
        /* Other cases not possible in this context. */
        break;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Out`

```
        if(slist_append(pheaders, hdrbuf)) {
          errorf(config->global, "Out of memory for field headers");
          return -1;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `occurred`

```
        if(res == CURLE_READ_ERROR) {
            /* An error occurred while reading stdin: if read has started,
               issue the error now. E...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `offset`

```

int tool_mime_stdin_seek(void *instream, curl_off_t offset, int whence)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `once`

```
      if(ferror(stdin)) {
        /* Show error only once. */
        if(sip->config) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `one`

```
      }
      return 0;    /* Done. */
    case '\r':
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `only`

```
      if(ferror(stdin)) {
        /* Show error only once. */
        if(sip->config) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `origin`

```
    curl_off_t size;
    curl_off_t origin;
    struct_stat sbuf;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `our`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `out`

```
 * If filename/path contains ',' or ';', it must be quoted by double-quotes,
 * else curl will fail to figure out the correct filename. if the filenam...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `overwrite`

```

  /* Make a copy we can overwrite. */
  contents = strdup(input);
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `own`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_formparse_c_docs.md)


## P

### `PARAM_NO_MEM`

```
      switch(file2memory(&data, &stdinsize, stdin)) {
      case PARAM_NO_MEM:
        return m;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `PARAM_READ_ERROR`

```
        return m;
      case PARAM_READ_ERROR:
        result = CURLE_READ_ERROR;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `param`

```
#include "tool_binmode.h"
#include "tool_getparam.h"
#include "tool_paramhlp.h"
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `parameter`

```
        if(trailing_data)
          warnf(config->global, "Trailing data after quoted form parameter");
        *str = ptr;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `parent`

```
/* tool_mime functions. */
static struct tool_mime *tool_mime_new(struct tool_mime *parent,
                                       toolmimekind kind)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `path`

```
 *
 * If filename/path contains ',' or ';', it must be quoted by double-quotes,
 * else curl will fail to figure out the correct filename. if the file...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `pdata`

```
static int get_param_part(struct OperationConfig *config, char endchar,
                          char **str, char **pdata, char **ptype,
            ...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `pencoder`

```
                          char **str, char **pdata, char **ptype,
                          char **pfilename, char **pencoder,
                       ...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `pfilename`

```
                          char **str, char **pdata, char **ptype,
                          char **pfilename, char **pencoder,
                       ...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `pheaders`

```
                              const char *filename, FILE *fp,
                              struct curl_slist **pheaders)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `play`

```
 * 'name=@filename;filename=/dev/null' or quote the faked filename like:
 * 'name=@filename;filename="play, play, and play.txt"'
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `plist`

```
/* Append slist item and return -1 if failed. */
static int slist_append(struct curl_slist **plist, const char *data)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `point`

```
 * helper function to get a word from form param
 * after call get_parm_word, str either point to string end
 * or point to any of end chars.
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `pointer`

```
        ;
      /* set type pointer */
      type = p;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `pos`

```
      m->size = size;
      m->curpos = 0;
      if(!isremotefile)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `position`

```
        if(ptr[1] == '\\' || ptr[1] == '"') {
          /* remember the first escape position */
          if(!escape)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `possible`

```
      default:
        /* Other cases not possible in this context. */
        break;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `prefix`

```

    if(!endct && checkprefix("type=", p)) {
      for(p += 5; ISSPACE(*p); p++)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `prev`

```
    if(parent) {
      m->prev = parent->subparts;
      parent->subparts = m;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `printf`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `processed`

```
            /* An error occurred while reading stdin: if read has started,
               issue the error now. Else, delay it until processed by
     ...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `ptr`

```
{
  char *ptr = *str;
  /* the first non-space char is here */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `ptr2`

```
  char *word_begin = ptr;
  char *ptr2;
  char *escape = NULL;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `ptype`

```
static int get_param_part(struct OperationConfig *config, char endchar,
                          char **str, char **pdata, char **ptype,
            ...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_formparse_c_docs.md)


## Q

### `quote`

```
            escape = ptr;
          /* skip escape of back-slash or double-quote */
          ptr += 2;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `quoted`

```
        if(trailing_data)
          warnf(config->global, "Trailing data after quoted form parameter");
        *str = ptr;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `quotes`

```
 *
 * or use double-quotes quote the filename:
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)


## R

### `Read`

```
    else {
      /* Read from stdin. */
      nitems = fread(buffer, 1, nitems, stdin);
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Reads`

```
 *
 * Reads a 'name=value' parameter and builds the appropriate linked list.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Return`

```
    if(sip->data) {
      /* Return data from memory. */
      memcpy(buffer, sip->data + curlx_sotouz(sip->curpos), nitems);
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `read`

```
    origin = ftell(stdin);
    /* If stdin is a regular file, do not buffer data but read it
       when needed. */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `read_field_headers`

```
/* Read headers from a file and append to list. */
static int read_field_headers(struct OperationConfig *config,
                              const c...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `reading`

```
        if(res == CURLE_READ_ERROR) {
            /* An error occurred while reading stdin: if read has started,
               issue the error now. E...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `regular`

```
    origin = ftell(stdin);
    /* If stdin is a regular file, do not buffer data but read it
       when needed. */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `remember`

```
        if(ptr[1] == '\\' || ptr[1] == '"') {
          /* remember the first escape position */
          if(!escape)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `res`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `restore`

```
        if(escape) {
          /* has escape, we restore the unescaped string here */
          ptr = ptr2 = escape;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `result`

```
{
  CURLcode result = CURLE_OK;
  struct tool_mime *m = NULL;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `ret`

```
  }
  return m;
}
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `return`

```
  }
  return m;
}
```

[↑ Back to docs](tool_formparse_c_docs.md)


## S

### `SEEK_CUR`

```
  switch(whence) {
  case SEEK_CUR:
    offset += sip->curpos;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `SEEK_END`

```
    break;
  case SEEK_END:
    offset += sip->size;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `SEEK_SET`

```
  if(!sip->data) {
    if(fseek(stdin, (long) (offset + sip->origin), SEEK_SET))
      return CURL_SEEKFUNC_CANTSEEK;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `SET_TOOL_MIME_PTR`

```

#define SET_TOOL_MIME_PTR(m, field)                                     \
  do {                                                                  \
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `S_ISREG`

```
#endif
       S_ISREG(sbuf.st_mode)) {
      size = sbuf.st_size - origin;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Scan`

```

  /* Scan for the end of the name. */
  contp = strchr(contents, '=');
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Set`

```
      } while(sep); /* loop if there is another filename */
      part = (*mimecurrent)->subparts;  /* Set name on group. */
    }
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Show`

```
      if(ferror(stdin)) {
        /* Show error only once. */
        if(sip->config) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Specify`

```

 * Specify files to upload with 'name=@filename', or 'name=@"filename"'
 * in case the filename contain ',' or ';'. Supports specified
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Standard`

```
  }
  else {        /* Standard input. */
    int fd = fileno(stdin);
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Starting`

```
    if(*contp == '(' && !literal_value) {
      /* Starting a multipart. */
      sep = get_param_part(config, '\0',
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Store`

```

        /* Store that file in a part. */
        part = tool_mime_new_filedata(subparts, data, TRUE, &res);
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Strip`

```
    if(c == EOF || (!pos && !ISSPACE(c))) {
      /* Strip and flush the current header. */
      while(hdrlen && ISSPACE(hdrbuf[hdrlen - 1]))
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Such`

```
 * in case the filename contain ',' or ';'. Supports specified
 * given Content-Type of the files. Such as ';type=<content-type>'.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Supports`

```
 * Specify files to upload with 'name=@filename', or 'name=@"filename"'
 * in case the filename contain ',' or ';'. Supports specified
 * given Conten...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `sbuf`

```
    curl_off_t origin;
    struct_stat sbuf;

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `sep`

```
  char *tp;
  char sep;
  char type_major[128] = "";
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `separate`

```
 *
 * If you want custom headers added for a single part, write them in a separate
 * file and do like this:
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `set`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `set_binmode`

```

    set_binmode(stdin);
    origin = ftell(stdin);
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `since`

```
      do {
        /* since this was a file, it may have a content-type specifier
           at the end too, or a filename. Or both. */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `single`

```
 *
 * You may specify more than one file for a single name (field). Specify
 * multiple files by writing it like:
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `sip`

```
{
  struct tool_mime *sip = (struct tool_mime *) arg;
  curl_off_t bytesleft;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `size`

```
{
  struct tool_mime *m = (struct tool_mime *) calloc(1, sizeof(*m));

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `size_t`

```
    else {  /* Not suitable for direct use, buffer stdin data. */
      size_t stdinsize = 0;

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `sizeof`

```
{
  struct tool_mime *m = (struct tool_mime *) calloc(1, sizeof(*m));

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `skip`

```
            escape = ptr;
          /* skip escape of back-slash or double-quote */
          ptr += 2;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `slash`

```
            escape = ptr;
          /* skip escape of back-slash or double-quote */
          ptr += 2;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `slist`

```
    Curl_safefree(mime->data);
    curl_slist_free_all(mime->headers);
    free(mime);
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `slist_append`

```
/* Append slist item and return -1 if failed. */
static int slist_append(struct curl_slist **plist, const char *data)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `space`

```
  char *ptr = *str;
  /* the first non-space char is here */
  char *word_begin = ptr;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `spaces`

```
  *pdata = get_param_word(config, &p, &endpos, endchar);
  /* If not quoted, strip trailing spaces. */
  if(*pdata == tp)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `special`

```
 * If literal_value is set, any initial '@' or '<' in the value string
 * loses its special meaning, as does any embedded ';type='.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `specification`

```
        warnf(config->global,
              "garbage at end of field specification: %s", contp);
      }
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `specified`

```
 * Specify files to upload with 'name=@filename', or 'name=@"filename"'
 * in case the filename contain ',' or ';'. Supports specified
 * given Conten...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `specifier`

```

      /* verify that this is a fine type specifier */
      if(2 != sscanf(type, "%127[^/ ]/%127[^;, \n]", type_major, type_minor)) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `specify`

```
 *
 * You may specify more than one file for a single name (field). Specify
 * multiple files by writing it like:
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `sscanf`

```
      /* verify that this is a fine type specifier */
      if(2 != sscanf(type, "%127[^/ ]/%127[^;, \n]", type_major, type_minor)) {
        warnf(co...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `st_fab_rfm`

```
#ifdef __VMS
       sbuf.st_fab_rfm != FAB$C_VAR && sbuf.st_fab_rfm != FAB$C_VFC &&
#endif
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `st_mode`

```
#endif
       S_ISREG(sbuf.st_mode)) {
      size = sbuf.st_size - origin;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `st_size`

```
       S_ISREG(sbuf.st_mode)) {
      size = sbuf.st_size - origin;
      if(size < 0)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `standard`

```
            warnf(config->global,
                  "error while reading standard input");
            goto fail;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `started`

```
        if(res == CURLE_READ_ERROR) {
            /* An error occurred while reading stdin: if read has started,
               issue the error now. E...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `static`

```
/* tool_mime functions. */
static struct tool_mime *tool_mime_new(struct tool_mime *parent,
                                       toolmimekind kind)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `stdin`

```
  else {        /* Standard input. */
    int fd = fileno(stdin);
    char *data = NULL;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `stdinsize`

```
    else {  /* Not suitable for direct use, buffer stdin data. */
      size_t stdinsize = 0;

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `strcase`

```

#include "strcase.h"

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `strchr`

```
  /* Scan for the end of the name. */
  contp = strchr(contents, '=');
  if(contp) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `strcmp`

```
  *errcode = CURLE_OUT_OF_MEMORY;
  if(strcmp(filename, "-")) {
    /* This is a normal file. */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `strdup`

```

  mime_data_copy = strdup(mime_data);
  if(mime_data_copy) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `strerror`

```
        if(sip->config) {
          warnf(sip->config, "stdin: %s", strerror(errno));
          sip->config = NULL;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `string`

```
 * helper function to get a word from form param
 * after call get_parm_word, str either point to string end
 * or point to any of end chars.
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `strip`

```
  *pdata = get_param_word(config, &p, &endpos, endchar);
  /* If not quoted, strip trailing spaces. */
  if(*pdata == tp)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `strlen`

```
      /* now point beyond the content-type specifier */
      p = type + strlen(type_major) + strlen(type_minor) + 1;
      for(endct = p; *p && *p !=...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `struct`

```
/* tool_mime functions. */
static struct tool_mime *tool_mime_new(struct tool_mime *parent,
                                       toolmimekind kind)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `struct_stat`

```
    curl_off_t origin;
    struct_stat sbuf;

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `structure`

```

  /* Allocate the main mime structure if needed. */
  if(!*mimecurrent) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `submime`

```
  curl_mimepart *part = NULL;
  curl_mime *submime = NULL;
  const char *filename = NULL;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `subparts`

```
    if(parent) {
      m->prev = parent->subparts;
      parent->subparts = m;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `suitable`

```
    }
    else {  /* Not suitable for direct use, buffer stdin data. */
      size_t stdinsize = 0;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `sure`

```
        /* now contp point to comma or string end.
           If more files to come, make sure we have multiparts. */
        if(!subparts) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `switch`

```

      switch(file2memory(&data, &stdinsize, stdin)) {
      case PARAM_NO_MEM:
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `syntax`

```
        curl_slist_free_all(headers);
        return -1; /* illegal content-type syntax! */
      }
```

[↑ Back to docs](tool_formparse_c_docs.md)


## T

### `TOOLMIME_DATA`

```
  if(mime_data_copy) {
    m = tool_mime_new(parent, TOOLMIME_DATA);
    if(!m)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `TOOLMIME_FILE`

```
    if(filedup) {
      m = tool_mime_new(parent, TOOLMIME_FILE);
      if(!m)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `TOOLMIME_FILEDATA`

```
        if(!isremotefile)
          m->kind = TOOLMIME_FILEDATA;
       *errcode = CURLE_OK;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `TOOLMIME_PARTS`

```
{
  return tool_mime_new(parent, TOOLMIME_PARTS);
}
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `TOOLMIME_STDIN`

```
    }
    m = tool_mime_new(parent, TOOLMIME_STDIN);
    if(!m)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `TOOLMIME_STDINDATA`

```
      if(!isremotefile)
        m->kind = TOOLMIME_STDINDATA;
      *errcode = result;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `TRUE`

```
          if(!ISSPACE(*ptr))
            trailing_data = TRUE;
          ++ptr;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Terminate`

```

  /* Terminate content type. */
  if(endct)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Trailing`

```
        if(trailing_data)
          warnf(config->global, "Trailing data after quoted form parameter");
        *str = ptr;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Translate`

```

/* Translate an internal mime tree into a libcurl mime tree. */

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `Type`

```
 * in case the filename contain ',' or ';'. Supports specified
 * given Content-Type of the files. Such as ';type=<content-type>'.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `terminate`

```
      if(*mimecurrent == *mimeroot) {
        warnf(config->global, "no multipart to terminate");
        goto fail;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `than`

```
 *
 * You may specify more than one file for a single name (field). Specify
 * multiple files by writing it like:
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `that`

```

      /* verify that this is a fine type specifier */
      if(2 != sscanf(type, "%127[^/ ]/%127[^;, \n]", type_major, type_minor)) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `them`

```
 *
 * If you want content-types specified for each too, write them like:
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `there`

```
        if(!subparts) {
          if(sep != ',')    /* If there is a single file. */
            subparts = *mimecurrent;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `to`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `tobe`

```
 * else curl will fail to figure out the correct filename. if the filename
 * tobe quoted contains '"' or '\', '"' and '\' must be escaped by backslas...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `too`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `tool2curlmime`

```
      case TOOLMIME_PARTS:
        ret = tool2curlmime(curl, m, &submime);
        if(!ret) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `tool2curlparts`

```

static CURLcode tool2curlparts(CURL *curl, struct tool_mime *m,
                               curl_mime *mime)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `tool_binmode`

```
#include "tool_msgs.h"
#include "tool_binmode.h"
#include "tool_getparam.h"
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `tool_cfgable`

```

#include "tool_cfgable.h"
#include "tool_msgs.h"
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `tool_formparse`

```
#include "tool_paramhlp.h"
#include "tool_formparse.h"

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `tool_getparam`

```
#include "tool_binmode.h"
#include "tool_getparam.h"
#include "tool_paramhlp.h"
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `tool_mime`

```

/* tool_mime functions. */
static struct tool_mime *tool_mime_new(struct tool_mime *parent,
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `tool_mime_free`

```

void tool_mime_free(struct tool_mime *mime)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `tool_mime_new`

```
/* tool_mime functions. */
static struct tool_mime *tool_mime_new(struct tool_mime *parent,
                                       toolmimekind kind)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `tool_mime_new_data`

```

static struct tool_mime *tool_mime_new_data(struct tool_mime *parent,
                                            char *mime_data)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `tool_mime_new_filedata`

```

static struct tool_mime *tool_mime_new_filedata(struct tool_mime *parent,
                                                const char *filename,
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `tool_mime_new_parts`

```

static struct tool_mime *tool_mime_new_parts(struct tool_mime *parent)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `tool_mime_stdin_read`

```
/* Mime part callbacks for stdin. */
size_t tool_mime_stdin_read(char *buffer,
                            size_t size, size_t nitems, void *arg)
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `tool_mime_stdin_seek`

```

int tool_mime_stdin_seek(void *instream, curl_off_t offset, int whence)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `tool_msgs`

```
#include "tool_cfgable.h"
#include "tool_msgs.h"
#include "tool_binmode.h"
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `tool_paramhlp`

```
#include "tool_getparam.h"
#include "tool_paramhlp.h"
#include "tool_formparse.h"
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `toolmimekind`

```
static struct tool_mime *tool_mime_new(struct tool_mime *parent,
                                       toolmimekind kind)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `trailing`

```
      if(*ptr == '"') {
        bool trailing_data = FALSE;
        *end_pos = ptr;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `trailing_data`

```
      if(*ptr == '"') {
        bool trailing_data = FALSE;
        *end_pos = ptr;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `treat`

```
    }
    /* end quote is missing, treat it as non-quoted. */
    ptr = word_begin;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `tree`

```

/* Translate an internal mime tree into a libcurl mime tree. */

```

[↑ Back to docs](tool_formparse_c_docs.md)

### `truncated`

```
      if(hdrlen == sizeof(hdrbuf) - 1) {
        warnf(config->global, "File %s line %d: header too long (truncated)",
              filename, lineno)...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `txt`

```
 * 'name=@filename;filename=/dev/null' or quote the faked filename like:
 * 'name=@filename;filename="play, play, and play.txt"'
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `type`

```
    Curl_safefree(mime->filename);
    Curl_safefree(mime->type);
    Curl_safefree(mime->encoder);
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `type_major`

```
  char sep;
  char type_major[128] = "";
  char type_minor[128] = "";
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `type_minor`

```
  char type_major[128] = "";
  char type_minor[128] = "";
  char *endct = NULL;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `types`

```
 *
 * If you want content-types specified for each too, write them like:
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `unescaped`

```
        if(escape) {
          /* has escape, we restore the unescaped string here */
          ptr = ptr2 = escape;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `unknown`

```
    else {
      /* unknown prefix, skip to next block */
      char *unknown = get_param_word(config, &p, &endpos, endchar);
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `until`

```
            /* An error occurred while reading stdin: if read has started,
               issue the error now. Else, delay it until processed by
     ...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `upload`

```

 * Specify files to upload with 'name=@filename', or 'name=@"filename"'
 * in case the filename contain ',' or ';'. Supports specified
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_formparse_c_docs.md)


## V

### `value`

```
 *
 * Reads a 'name=value' parameter and builds the appropriate linked list.
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `verify`

```

      /* verify that this is a fine type specifier */
      if(2 != sscanf(type, "%127[^/ ]/%127[^;, \n]", type_major, type_minor)) {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `void`

```

void tool_mime_free(struct tool_mime *mime)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `want`

```
 *
 * If you want content-types specified for each too, write them like:
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `warnf`

```
        if(sip->config) {
          warnf(sip->config, "stdin: %s", strerror(errno));
          sip->config = NULL;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `was`

```
      do {
        /* since this was a file, it may have a content-type specifier
           at the end too, or a filename. Or both. */
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `when`

```
    /* If stdin is a regular file, do not buffer data but read it
       when needed. */
    if(fd >= 0 && origin >= 0 && !fstat(fd, &sbuf) &&
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `whence`

```

int tool_mime_stdin_seek(void *instream, curl_off_t offset, int whence)
{
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `while`

```
    ++ptr;
    while(*ptr) {
      if(*ptr == '\\') {
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `why`

```
 *
 * 'name=foo;headers=@headerfile' or why not
 * 'name=@filemame;headers=@headerfile'
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `will`

```
 *
 * To upload a file, but to fake the filename that will be included in the
 * formpost, do like this:
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `with`

```

 * Specify files to upload with 'name=@filename', or 'name=@"filename"'
 * in case the filename contain ',' or ';'. Supports specified
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `word`

```
/*
 * helper function to get a word from form param
 * after call get_parm_word, str either point to string end
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `word_begin`

```
  /* the first non-space char is here */
  char *word_begin = ptr;
  char *ptr2;
```

[↑ Back to docs](tool_formparse_c_docs.md)

### `write`

```
 *
 * If you want content-types specified for each too, write them like:
 *
```

[↑ Back to docs](tool_formparse_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_formparse_c_docs.md)


## Z

### `Zero`

```
        if(!stdinsize) {
          /* Zero-length data has been freed. Re-create it. */
          data = strdup("");
```

[↑ Back to docs](tool_formparse_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
