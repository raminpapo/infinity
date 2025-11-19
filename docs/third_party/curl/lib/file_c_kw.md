# Keywords Index: file.c

**Source:** `third_party/curl/lib/file.c`
**Total Keywords:** 500

---


## A

### `AMIGA_FILESYSTEM`

```
#elif defined(__amigaos4__)
#define AMIGA_FILESYSTEM 1
#endif
```

[↑ Back to docs](file_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](file_c_docs.md)

### `Absolute`

```
   * directory, and hence we block this as it is relative.
   * Absolute paths start with 'volumename:', so we check for
   * this first. Failing that...
```

[↑ Back to docs](file_c_docs.md)

### `Accept`

```
    int headerlen;
    static const char accept_ranges[]= { "Accept-ranges: bytes\r\n" };
    if(expected_size >= 0) {
```

[↑ Back to docs](file_c_docs.md)

### `Adjust`

```

  /* Adjust the start offset in case we want to get the N last bytes
   * of the stream if the filesize could be determined */
```

[↑ Back to docs](file_c_docs.md)

### `Amiga`

```
  /*
   * A leading slash in an AmigaDOS path denotes the parent
   * directory, and hence we block this as it is relative.
```

[↑ Back to docs](file_c_docs.md)

### `AmigaDOS`

```
  /*
   * A leading slash in an AmigaDOS path denotes the parent
   * directory, and hence we block this as it is relative.
```

[↑ Back to docs](file_c_docs.md)

### `above`

```
 * file_do() is the protocol-specific function for the do-phase, separated
 * from the connect-phase above. Other protocols merely setup the transfer ...
```

[↑ Back to docs](file_c_docs.md)

### `absolute`

```
     On other platforms, we need the slash to indicate an
     absolute pathname. On Windows, absolute paths start
     with a drive letter.
```

[↑ Back to docs](file_c_docs.md)

### `accept`

```

     Some browsers accept | instead of : as the drive letter
     separator, so we do too.
```

[↑ Back to docs](file_c_docs.md)

### `accept_ranges`

```
    int headerlen;
    static const char accept_ranges[]= { "Accept-ranges: bytes\r\n" };
    if(expected_size >= 0) {
```

[↑ Back to docs](file_c_docs.md)

### `accessed`

```
     are supported. This means that files on remotely mounted directories
     (via NFS, Samba, NT sharing) can be accessed through a file:// URL
  */
```

[↑ Back to docs](file_c_docs.md)

### `actions`

```
 * file_connect() gets called from Curl_protocol_connect() to allow us to
 * do protocol-specific actions at connect-time. We emulate a
 * connect-the...
```

[↑ Back to docs](file_c_docs.md)

### `actual_path`

```
  size_t i;
  char *actual_path;
#endif
```

[↑ Back to docs](file_c_docs.md)

### `adjust`

```
     * expected_size may be -1 if we do not know how large the file is,
     * in which case we should not adjust it. */
    if(data->state.resume_fro...
```

[↑ Back to docs](file_c_docs.md)

### `all`

```
  (void)conn;
  /* allocate the FILE specific struct */
  data->req.p.file = calloc(1, sizeof(struct FILEPROTO));
```

[↑ Back to docs](file_c_docs.md)

### `allocate`

```
  (void)conn;
  /* allocate the FILE specific struct */
  data->req.p.file = calloc(1, sizeof(struct FILEPROTO));
```

[↑ Back to docs](file_c_docs.md)

### `allow`

```
/*
 * file_connect() gets called from Curl_protocol_connect() to allow us to
 * do protocol-specific actions at connect-time. We emulate a
```

[↑ Back to docs](file_c_docs.md)

### `already`

```
  if(file->path) {
    /* already connected.
     * the handler->connect_it() is normally only called once, but
```

[↑ Back to docs](file_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](file_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](file_c_docs.md)

### `application`

```
   * this first. Failing that, we treat the path as a real unix
   * path, but only if the application was compiled with -lunix.
   */
```

[↑ Back to docs](file_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](file_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](file_c_docs.md)

### `assignments`

```
   * Since FILE: does not do the full init, we need to provide some extra
   * assignments here.
   */
```

[↑ Back to docs](file_c_docs.md)

### `attach`

```
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,                            /* attach connection */
  0,                   ...
```

[↑ Back to docs](file_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](file_c_docs.md)

### `avoids`

```
     this is both more efficient than the former call to download() and
     it avoids problems with select() and recv() on file descriptors
     in W...
```

[↑ Back to docs](file_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](file_c_docs.md)

### `because`

```
  if(data->state.resume_from > 0) {
    /* We check explicitly if we have a start offset, because
     * expected_size may be -1 if we do not know how...
```

[↑ Back to docs](file_c_docs.md)

### `been`

```

  /* Check whether file range has been specified */
  result = Curl_range(data);
```

[↑ Back to docs](file_c_docs.md)

### `before`

```

    /* skip bytes before resume point */
    if(data->state.resume_from) {
```

[↑ Back to docs](file_c_docs.md)

### `beginning`

```
  /* If the first character is a slash, and there is
     something that looks like a drive at the beginning of
     the path, skip the slash. If we r...
```

[↑ Back to docs](file_c_docs.md)

### `better`

```
  if(!dir)
    return CURLE_FILE_COULDNT_READ_FILE; /* fix: better error code */

```

[↑ Back to docs](file_c_docs.md)

### `binary`

```
      actual_path[i] = '\\';
    else if(!actual_path[i]) { /* binary zero */
      Curl_safefree(real_path);
```

[↑ Back to docs](file_c_docs.md)

### `block`

```
   * A leading slash in an AmigaDOS path denotes the parent
   * directory, and hence we block this as it is relative.
   * Absolute paths start with ...
```

[↑ Back to docs](file_c_docs.md)

### `bool`

```

static CURLcode file_do(struct Curl_easy *data, bool *done);
static CURLcode file_done(struct Curl_easy *data,
```

[↑ Back to docs](file_c_docs.md)

### `both`

```
  /* The following is a shortcut implementation of file reading
     this is both more efficient than the former call to download() and
     it avoids...
```

[↑ Back to docs](file_c_docs.md)

### `break`

```
    if(result)
      break;

```

[↑ Back to docs](file_c_docs.md)

### `browsers`

```
     relative to the current directory which is not how
     browsers work.

```

[↑ Back to docs](file_c_docs.md)

### `buffer`

```
    time_t filetime;
    struct tm buffer;
    const struct tm *tm = &buffer;
```

[↑ Back to docs](file_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](file_c_docs.md)

### `bytecount`

```
  size_t xfer_ulblen;
  curl_off_t bytecount = 0;
  struct_stat file_stat;
```

[↑ Back to docs](file_c_docs.md)

### `bytes`

```

    /* skip bytes before resume point */
    if(data->state.resume_from) {
```

[↑ Back to docs](file_c_docs.md)

### `bytestoread`

```
      /* Do not fill a whole buffer if we want less than all data */
      size_t bytestoread;

```

[↑ Back to docs](file_c_docs.md)


## C

### `CLIENTWRITE_BODY`

```

      result = Curl_client_write(data, CLIENTWRITE_BODY, xfer_buf, nread);
      if(result)
```

[↑ Back to docs](file_c_docs.md)

### `CLIENTWRITE_HEADER`

```
                  expected_size);
      result = Curl_client_write(data, CLIENTWRITE_HEADER, header, headerlen);
      if(result)
```

[↑ Back to docs](file_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](file_c_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```
    if(Curl_pgrsUpdate(data))
      result = CURLE_ABORTED_BY_CALLBACK;
    else
```

[↑ Back to docs](file_c_docs.md)

### `CURLE_BAD_DOWNLOAD_RESUME`

```
      failf(data, "failed to resume file:// transfer");
      return CURLE_BAD_DOWNLOAD_RESUME;
    }
```

[↑ Back to docs](file_c_docs.md)

### `CURLE_FILE_COULDNT_READ_FILE`

```
    failf(data, "Couldn't open file %s", data->state.up.path);
    file_done(data, CURLE_FILE_COULDNT_READ_FILE, FALSE);
    return CURLE_FILE_COULDNT...
```

[↑ Back to docs](file_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](file_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!data->req.p.file)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](file_c_docs.md)

### `CURLE_READ_ERROR`

```
      failf(data, "cannot get the size of file.");
      return CURLE_READ_ERROR;
    }
```

[↑ Back to docs](file_c_docs.md)

### `CURLE_SEND_ERROR`

```
    if((size_t)nwrite != nread) {
      result = CURLE_SEND_ERROR;
      break;
```

[↑ Back to docs](file_c_docs.md)

### `CURLE_URL_MALFORMAT`

```
      Curl_safefree(real_path);
      return CURLE_URL_MALFORMAT;
    }
```

[↑ Back to docs](file_c_docs.md)

### `CURLE_WRITE_ERROR`

```
    failf(data, "cannot open %s for writing", file->path);
    return CURLE_WRITE_ERROR;
  }
```

[↑ Back to docs](file_c_docs.md)

### `CURLPROTO_FILE`

```
  0,                                    /* defport */
  CURLPROTO_FILE,                       /* protocol */
  CURLPROTO_FILE,                       /...
```

[↑ Back to docs](file_c_docs.md)

### `CURL_DISABLE_FILE`

```

#ifndef CURL_DISABLE_FILE

```

[↑ Back to docs](file_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
        msnprintf(header, sizeof(header),
                  "Content-Length: %" CURL_FORMAT_CURL_OFF_T "\r\n",
                  expected_size);
```

[↑ Back to docs](file_c_docs.md)

### `CURLcode`

```

static CURLcode file_do(struct Curl_easy *data, bool *done);
static CURLcode file_done(struct Curl_easy *data,
```

[↑ Back to docs](file_c_docs.md)

### `Check`

```

  /* Check whether file range has been specified */
  result = Curl_range(data);
```

[↑ Back to docs](file_c_docs.md)

### `Content`

```
        msnprintf(header, sizeof(header),
                  "Content-Length: %" CURL_FORMAT_CURL_OFF_T "\r\n",
                  expected_size);
```

[↑ Back to docs](file_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](file_c_docs.md)

### `Couldn`

```
  if(!data->state.upload && (fd == -1)) {
    failf(data, "Couldn't open file %s", data->state.up.path);
    file_done(data, CURLE_FILE_COULDNT_READ_F...
```

[↑ Back to docs](file_c_docs.md)

### `Curl_client_read`

```

    result = Curl_client_read(data, xfer_ulbuf, xfer_ulblen, &readcount, &eos);
    if(result)
```

[↑ Back to docs](file_c_docs.md)

### `Curl_client_write`

```
                  expected_size);
      result = Curl_client_write(data, CLIENTWRITE_HEADER, header, headerlen);
      if(result)
```

[↑ Back to docs](file_c_docs.md)

### `Curl_easy`

```

static CURLcode file_do(struct Curl_easy *data, bool *done);
static CURLcode file_done(struct Curl_easy *data,
```

[↑ Back to docs](file_c_docs.md)

### `Curl_gmtime`

```
    filetime = (time_t)statbuf.st_mtime;
    result = Curl_gmtime(filetime, &buffer);
    if(result)
```

[↑ Back to docs](file_c_docs.md)

### `Curl_handler`

```

const struct Curl_handler Curl_handler_file = {
  "file",                               /* scheme */
```

[↑ Back to docs](file_c_docs.md)

### `Curl_handler_file`

```

const struct Curl_handler Curl_handler_file = {
  "file",                               /* scheme */
```

[↑ Back to docs](file_c_docs.md)

### `Curl_meets_timecondition`

```
  if(fstated && !data->state.range && data->set.timecondition &&
     !Curl_meets_timecondition(data, data->info.filetime))
    return CURLE_OK;
```

[↑ Back to docs](file_c_docs.md)

### `Curl_month`

```
                tm->tm_mday,
                Curl_month[tm->tm_mon],
                tm->tm_year + 1900,
```

[↑ Back to docs](file_c_docs.md)

### `Curl_multi_xfer_buf_borrow`

```

  result = Curl_multi_xfer_buf_borrow(data, &xfer_buf, &xfer_blen);
  if(result)
```

[↑ Back to docs](file_c_docs.md)

### `Curl_multi_xfer_buf_release`

```
out:
  Curl_multi_xfer_buf_release(data, xfer_buf);
  return result;
```

[↑ Back to docs](file_c_docs.md)

### `Curl_multi_xfer_ulbuf_borrow`

```

  result = Curl_multi_xfer_ulbuf_borrow(data, &xfer_ulbuf, &xfer_ulblen);
  if(result)
```

[↑ Back to docs](file_c_docs.md)

### `Curl_multi_xfer_ulbuf_release`

```
  close(fd);
  Curl_multi_xfer_ulbuf_release(data, xfer_ulbuf);

```

[↑ Back to docs](file_c_docs.md)

### `Curl_now`

```
    else
      result = Curl_speedcheck(data, Curl_now());
  }
```

[↑ Back to docs](file_c_docs.md)

### `Curl_pgrsSetDownloadSize`

```
    /* set the file size to make it available post transfer */
    Curl_pgrsSetDownloadSize(data, expected_size);
    if(data->req.no_body)
```

[↑ Back to docs](file_c_docs.md)

### `Curl_pgrsSetUploadCounter`

```

    Curl_pgrsSetUploadCounter(data, bytecount);

```

[↑ Back to docs](file_c_docs.md)

### `Curl_pgrsSetUploadSize`

```
    /* known size of data to "upload" */
    Curl_pgrsSetUploadSize(data, data->state.infilesize);

```

[↑ Back to docs](file_c_docs.md)

### `Curl_pgrsUpdate`

```

    if(Curl_pgrsUpdate(data))
      result = CURLE_ABORTED_BY_CALLBACK;
```

[↑ Back to docs](file_c_docs.md)

### `Curl_protocol_connect`

```
/*
 * file_connect() gets called from Curl_protocol_connect() to allow us to
 * do protocol-specific actions at connect-time. We emulate a
```

[↑ Back to docs](file_c_docs.md)

### `Curl_range`

```
  /* Check whether file range has been specified */
  result = Curl_range(data);
  if(result)
```

[↑ Back to docs](file_c_docs.md)

### `Curl_safefree`

```
    else if(!actual_path[i]) { /* binary zero */
      Curl_safefree(real_path);
      return CURLE_URL_MALFORMAT;
```

[↑ Back to docs](file_c_docs.md)

### `Curl_speedcheck`

```
    else
      result = Curl_speedcheck(data, Curl_now());
  }
```

[↑ Back to docs](file_c_docs.md)

### `Curl_urldecode`

```

  result = Curl_urldecode(data->state.up.path, 0, &real_path,
                          &real_path_len, REJECT_ZERO);
```

[↑ Back to docs](file_c_docs.md)

### `Curl_wkday`

```
                "Last-Modified: %s, %02d %s %4d %02d:%02d:%02d GMT\r\n",
                Curl_wkday[tm->tm_wday?tm->tm_wday-1:6],
                tm->...
```

[↑ Back to docs](file_c_docs.md)

### `call`

```
  /* allocate the FILE specific struct */
  data->req.p.file = calloc(1, sizeof(struct FILEPROTO));
  if(!data->req.p.file)
```

[↑ Back to docs](file_c_docs.md)

### `called`

```
/*
 * file_connect() gets called from Curl_protocol_connect() to allow us to
 * do protocol-specific actions at connect-time. We emulate a
```

[↑ Back to docs](file_c_docs.md)

### `calloc`

```
  /* allocate the FILE specific struct */
  data->req.p.file = calloc(1, sizeof(struct FILEPROTO));
  if(!data->req.p.file)
```

[↑ Back to docs](file_c_docs.md)

### `calls`

```
     * FILE does a special check on setting up the connection which
     * calls this explicitly. */
    *done = TRUE;
```

[↑ Back to docs](file_c_docs.md)

### `can`

```
  if(fd < 0) {
    failf(data, "cannot open %s for writing", file->path);
    return CURLE_WRITE_ERROR;
```

[↑ Back to docs](file_c_docs.md)

### `cannot`

```
  if(fd < 0) {
    failf(data, "cannot open %s for writing", file->path);
    return CURLE_WRITE_ERROR;
```

[↑ Back to docs](file_c_docs.md)

### `case`

```
     the path, skip the slash. If we remove the initial
     slash in all cases, paths without drive letters end up
     relative to the current direc...
```

[↑ Back to docs](file_c_docs.md)

### `cases`

```
     the path, skip the slash. If we remove the initial
     slash in all cases, paths without drive letters end up
     relative to the current direc...
```

[↑ Back to docs](file_c_docs.md)

### `change`

```

  /* change path separators from '/' to '\\' for DOS, Windows and OS/2 */
  for(i = 0; i < real_path_len; ++i)
```

[↑ Back to docs](file_c_docs.md)

### `char`

```
{
  char *real_path;
  struct FILEPROTO *file = data->req.p.file;
```

[↑ Back to docs](file_c_docs.md)

### `character`

```
#ifdef DOS_FILESYSTEM
  /* If the first character is a slash, and there is
     something that looks like a drive at the beginning of
```

[↑ Back to docs](file_c_docs.md)

### `check`

```
#include "file.h"
#include "speedcheck.h"
#include "getinfo.h"
```

[↑ Back to docs](file_c_docs.md)

### `close`

```
    if(file->fd != -1)
      close(file->fd);
    file->fd = -1;
```

[↑ Back to docs](file_c_docs.md)

### `closedir`

```
      }
      closedir(dir);
    }
```

[↑ Back to docs](file_c_docs.md)

### `code`

```

static CURLcode file_do(struct Curl_easy *data, bool *done);
static CURLcode file_done(struct Curl_easy *data,
```

[↑ Back to docs](file_c_docs.md)

### `compiled`

```
   * this first. Failing that, we treat the path as a real unix
   * path, but only if the application was compiled with -lunix.
   */
```

[↑ Back to docs](file_c_docs.md)

### `conformance`

```
{
  /* This implementation ignores the hostname in conformance with
     RFC 1738. Only local files (reachable via the standard file system)
```

[↑ Back to docs](file_c_docs.md)

### `conn`

```
                          CURLcode status, bool premature);
static CURLcode file_connect(struct Curl_easy *data, bool *done);
static CURLcode file_dis...
```

[↑ Back to docs](file_c_docs.md)

### `connect`

```
                          CURLcode status, bool premature);
static CURLcode file_connect(struct Curl_easy *data, bool *done);
static CURLcode file_dis...
```

[↑ Back to docs](file_c_docs.md)

### `connect_it`

```
  ZERO_NULL,                            /* do_more */
  file_connect,                         /* connect_it */
  ZERO_NULL,                           ...
```

[↑ Back to docs](file_c_docs.md)

### `connectdata`

```
static CURLcode file_disconnect(struct Curl_easy *data,
                                struct connectdata *conn,
                                bool...
```

[↑ Back to docs](file_c_docs.md)

### `connected`

```
  if(file->path) {
    /* already connected.
     * the handler->connect_it() is normally only called once, but
```

[↑ Back to docs](file_c_docs.md)

### `connecting`

```
  file_connect,                         /* connect_it */
  ZERO_NULL,                            /* connecting */
  ZERO_NULL,                        ...
```

[↑ Back to docs](file_c_docs.md)

### `connection`

```
                                struct connectdata *conn,
                                bool dead_connection);
static CURLcode file_setup_connection...
```

[↑ Back to docs](file_c_docs.md)

### `connection_check`

```
  ZERO_NULL,                            /* write_resp_hd */
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,               ...
```

[↑ Back to docs](file_c_docs.md)

### `const`

```

const struct Curl_handler Curl_handler_file = {
  "file",                               /* scheme */
```

[↑ Back to docs](file_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](file_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](file_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](file_c_docs.md)

### `could`

```
  /* Adjust the start offset in case we want to get the N last bytes
   * of the stream if the filesize could be determined */
  if(data->state.resume...
```

[↑ Back to docs](file_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](file_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](file_c_docs.md)

### `curl_off_t`

```
  size_t xfer_ulblen;
  curl_off_t bytecount = 0;
  struct_stat file_stat;
```

[↑ Back to docs](file_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](file_c_docs.md)

### `curl_range`

```
#include "warnless.h"
#include "curl_range.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](file_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](file_c_docs.md)

### `curlx_sotouz`

```
        bytestoread = (expected_size < (curl_off_t)(xfer_blen-1)) ?
          curlx_sotouz(expected_size) : (xfer_blen-1);
      }
```

[↑ Back to docs](file_c_docs.md)

### `current`

```
     slash in all cases, paths without drive letters end up
     relative to the current directory which is not how
     browsers work.
```

[↑ Back to docs](file_c_docs.md)


## D

### `DIR`

```

#ifdef HAVE_DIRENT_H
#include <dirent.h>
```

[↑ Back to docs](file_c_docs.md)

### `DIRSEP`

```
#ifdef DOS_FILESYSTEM
#define DIRSEP '\\'
#else
```

[↑ Back to docs](file_c_docs.md)

### `DOS`

```

#if defined(_WIN32) || defined(MSDOS) || defined(__EMX__)
#define DOS_FILESYSTEM 1
```

[↑ Back to docs](file_c_docs.md)

### `DOS_FILESYSTEM`

```
#if defined(_WIN32) || defined(MSDOS) || defined(__EMX__)
#define DOS_FILESYSTEM 1
#elif defined(__amigaos4__)
```

[↑ Back to docs](file_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](file_c_docs.md)

### `Directory`

```
#else
    failf(data, "Directory listing not yet implemented on this platform.");
    result = CURLE_READ_ERROR;
```

[↑ Back to docs](file_c_docs.md)

### `d_name`

```
      while((entry = readdir(dir))) {
        if(entry->d_name[0] != '.') {
          result = Curl_client_write(data, CLIENTWRITE_BODY,
```

[↑ Back to docs](file_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](file_c_docs.md)

### `data`

```
#include "strtoofft.h"
#include "urldata.h"
#include <curl/curl.h>
```

[↑ Back to docs](file_c_docs.md)

### `day`

```
#include "url.h"
#include "parsedate.h" /* for the week day and month names */
#include "warnless.h"
```

[↑ Back to docs](file_c_docs.md)

### `dead_connection`

```
                                struct connectdata *conn,
                                bool dead_connection);
static CURLcode file_setup_connection...
```

[↑ Back to docs](file_c_docs.md)

### `declarations`

```
/*
 * Forward declarations.
 */
```

[↑ Back to docs](file_c_docs.md)

### `define`

```

#if defined(_WIN32) || defined(MSDOS) || defined(__EMX__)
#define DOS_FILESYSTEM 1
```

[↑ Back to docs](file_c_docs.md)

### `defined`

```

#if defined(_WIN32) || defined(MSDOS) || defined(__EMX__)
#define DOS_FILESYSTEM 1
```

[↑ Back to docs](file_c_docs.md)

### `defport`

```
  ZERO_NULL,                            /* attach connection */
  0,                                    /* defport */
  CURLPROTO_FILE,               ...
```

[↑ Back to docs](file_c_docs.md)

### `denotes`

```
  /*
   * A leading slash in an AmigaDOS path denotes the parent
   * directory, and hence we block this as it is relative.
```

[↑ Back to docs](file_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](file_c_docs.md)

### `descriptors`

```
     this is both more efficient than the former call to download() and
     it avoids problems with select() and recv() on file descriptors
     in W...
```

[↑ Back to docs](file_c_docs.md)

### `determined`

```
  /* Adjust the start offset in case we want to get the N last bytes
   * of the stream if the filesize could be determined */
  if(data->state.resume...
```

[↑ Back to docs](file_c_docs.md)

### `different`

```
  struct_stat statbuf; /* struct_stat instead of struct stat just to allow the
                          Windows version to have a different struct wi...
```

[↑ Back to docs](file_c_docs.md)

### `dir`

```
#ifdef HAVE_DIRENT_H
#include <dirent.h>
#endif
```

[↑ Back to docs](file_c_docs.md)

### `directories`

```
     RFC 1738. Only local files (reachable via the standard file system)
     are supported. This means that files on remotely mounted directories
   ...
```

[↑ Back to docs](file_c_docs.md)

### `directory`

```
     slash in all cases, paths without drive letters end up
     relative to the current directory which is not how
     browsers work.
```

[↑ Back to docs](file_c_docs.md)

### `dirent`

```
#ifdef HAVE_DIRENT_H
#include <dirent.h>
#endif
```

[↑ Back to docs](file_c_docs.md)

### `disconnect`

```
static CURLcode file_connect(struct Curl_easy *data, bool *done);
static CURLcode file_disconnect(struct Curl_easy *data,
                            ...
```

[↑ Back to docs](file_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](file_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](file_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](file_c_docs.md)

### `do_it`

```
  file_setup_connection,                /* setup_connection */
  file_do,                              /* do_it */
  file_done,                       ...
```

[↑ Back to docs](file_c_docs.md)

### `do_more`

```
  file_done,                            /* done */
  ZERO_NULL,                            /* do_more */
  file_connect,                         /* co...
```

[↑ Back to docs](file_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](file_c_docs.md)

### `does`

```
     * the handler->connect_it() is normally only called once, but
     * FILE does a special check on setting up the connection which
     * calls th...
```

[↑ Back to docs](file_c_docs.md)

### `doing`

```
  ZERO_NULL,                            /* connecting */
  ZERO_NULL,                            /* doing */
  ZERO_NULL,                            /...
```

[↑ Back to docs](file_c_docs.md)

### `doing_getsock`

```
  ZERO_NULL,                            /* proto_getsock */
  ZERO_NULL,                            /* doing_getsock */
  ZERO_NULL,                  ...
```

[↑ Back to docs](file_c_docs.md)

### `domore_getsock`

```
  ZERO_NULL,                            /* doing_getsock */
  ZERO_NULL,                            /* domore_getsock */
  ZERO_NULL,                 ...
```

[↑ Back to docs](file_c_docs.md)

### `done`

```

static CURLcode file_do(struct Curl_easy *data, bool *done);
static CURLcode file_done(struct Curl_easy *data,
```

[↑ Back to docs](file_c_docs.md)

### `download`

```
  /* A high water mark has been specified so we obey... */
  if(data->req.maxdownload > 0)
    expected_size = data->req.maxdownload;
```

[↑ Back to docs](file_c_docs.md)

### `drive`

```
  /* If the first character is a slash, and there is
     something that looks like a drive at the beginning of
     the path, skip the slash. If we r...
```

[↑ Back to docs](file_c_docs.md)


## E

### `efficient`

```
  /* The following is a shortcut implementation of file reading
     this is both more efficient than the former call to download() and
     it avoids...
```

[↑ Back to docs](file_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](file_c_docs.md)

### `elif`

```
#define DOS_FILESYSTEM 1
#elif defined(__amigaos4__)
#define AMIGA_FILESYSTEM 1
```

[↑ Back to docs](file_c_docs.md)

### `else`

```
#  define open_readonly(p,f) open((p),(f),(0))
#else
#  define open_readonly(p,f) open((p),(f))
```

[↑ Back to docs](file_c_docs.md)

### `emulate`

```
 * file_connect() gets called from Curl_protocol_connect() to allow us to
 * do protocol-specific actions at connect-time. We emulate a
 * connect-the...
```

[↑ Back to docs](file_c_docs.md)

### `end`

```
#include <netinet/in.h>
#endif
#ifdef HAVE_NETDB_H
```

[↑ Back to docs](file_c_docs.md)

### `endif`

```
#include <netinet/in.h>
#endif
#ifdef HAVE_NETDB_H
```

[↑ Back to docs](file_c_docs.md)

### `entry`

```
    DIR *dir = opendir(file->path);
    struct dirent *entry;

```

[↑ Back to docs](file_c_docs.md)

### `eos`

```
  const char *sendbuf;
  bool eos = FALSE;

```

[↑ Back to docs](file_c_docs.md)

### `error`

```
  if(!dir)
    return CURLE_FILE_COULDNT_READ_FILE; /* fix: better error code */

```

[↑ Back to docs](file_c_docs.md)

### `escape`

```
#include "sendf.h"
#include "escape.h"
#include "file.h"
```

[↑ Back to docs](file_c_docs.md)

### `etc`

```
 * the do-phase, to have it done in the main transfer loop but since some
 * platforms we support do not allow select()ing etc on file handles (as
 * ...
```

[↑ Back to docs](file_c_docs.md)

### `expected_size`

```
                          having to redefine the simple word 'stat' */
  curl_off_t expected_size = -1;
  bool size_known;
```

[↑ Back to docs](file_c_docs.md)

### `explicitly`

```
     * FILE does a special check on setting up the connection which
     * calls this explicitly. */
    *done = TRUE;
```

[↑ Back to docs](file_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](file_c_docs.md)

### `extern`

```
  if(real_path[0] == '/') {
    extern int __unix_path_semantics;
    if(strchr(real_path + 1, ':')) {
```

[↑ Back to docs](file_c_docs.md)

### `extra`

```
  /*
   * Since FILE: does not do the full init, we need to provide some extra
   * assignments here.
```

[↑ Back to docs](file_c_docs.md)


## F

### `FALSE`

```
    failf(data, "Couldn't open file %s", data->state.up.path);
    file_done(data, CURLE_FILE_COULDNT_READ_FILE, FALSE);
    return CURLE_FILE_COULDNT...
```

[↑ Back to docs](file_c_docs.md)

### `FILE`

```

#ifndef CURL_DISABLE_FILE

```

[↑ Back to docs](file_c_docs.md)

### `FILEPROTO`

```
  /* allocate the FILE specific struct */
  data->req.p.file = calloc(1, sizeof(struct FILEPROTO));
  if(!data->req.p.file)
```

[↑ Back to docs](file_c_docs.md)

### `Failing`

```
   * Absolute paths start with 'volumename:', so we check for
   * this first. Failing that, we treat the path as a real unix
   * path, but only if t...
```

[↑ Back to docs](file_c_docs.md)

### `Forward`

```
/*
 * Forward declarations.
 */
```

[↑ Back to docs](file_c_docs.md)

### `failed`

```
    else {
      failf(data, "failed to resume file:// transfer");
      return CURLE_BAD_DOWNLOAD_RESUME;
```

[↑ Back to docs](file_c_docs.md)

### `failf`

```
  if(!data->state.upload && (fd == -1)) {
    failf(data, "Couldn't open file %s", data->state.up.path);
    file_done(data, CURLE_FILE_COULDNT_READ_F...
```

[↑ Back to docs](file_c_docs.md)

### `fallback`

```
    else if(__unix_path_semantics) {
      /* -lunix fallback */
      fd = open_readonly(real_path, O_RDONLY);
```

[↑ Back to docs](file_c_docs.md)

### `family`

```
  CURLPROTO_FILE,                       /* protocol */
  CURLPROTO_FILE,                       /* family */
  PROTOPT_NONETWORK | PROTOPT_NOURLQUERY /...
```

[↑ Back to docs](file_c_docs.md)

### `fcntl`

```
#ifdef HAVE_FCNTL_H
#include <fcntl.h>
#endif
```

[↑ Back to docs](file_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](file_c_docs.md)

### `file_connect`

```
                          CURLcode status, bool premature);
static CURLcode file_connect(struct Curl_easy *data, bool *done);
static CURLcode file_dis...
```

[↑ Back to docs](file_c_docs.md)

### `file_disconnect`

```
static CURLcode file_connect(struct Curl_easy *data, bool *done);
static CURLcode file_disconnect(struct Curl_easy *data,
                            ...
```

[↑ Back to docs](file_c_docs.md)

### `file_do`

```

static CURLcode file_do(struct Curl_easy *data, bool *done);
static CURLcode file_done(struct Curl_easy *data,
```

[↑ Back to docs](file_c_docs.md)

### `file_done`

```
static CURLcode file_do(struct Curl_easy *data, bool *done);
static CURLcode file_done(struct Curl_easy *data,
                          CURLcode stat...
```

[↑ Back to docs](file_c_docs.md)

### `file_setup_connection`

```
                                bool dead_connection);
static CURLcode file_setup_connection(struct Curl_easy *data,
                                 ...
```

[↑ Back to docs](file_c_docs.md)

### `file_stat`

```
  curl_off_t bytecount = 0;
  struct_stat file_stat;
  const char *sendbuf;
```

[↑ Back to docs](file_c_docs.md)

### `file_upload`

```

static CURLcode file_upload(struct Curl_easy *data)
{
```

[↑ Back to docs](file_c_docs.md)

### `files`

```
#include "curl_range.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](file_c_docs.md)

### `filesize`

```

  if(-1 != data->state.infilesize)
    /* known size of data to "upload" */
```

[↑ Back to docs](file_c_docs.md)

### `filetime`

```
    /* and store the modification time */
    data->info.filetime = statbuf.st_mtime;
    fstated = TRUE;
```

[↑ Back to docs](file_c_docs.md)

### `fill`

```
      ssize_t nread;
      /* Do not fill a whole buffer if we want less than all data */
      size_t bytestoread;
```

[↑ Back to docs](file_c_docs.md)

### `first`

```
#ifdef DOS_FILESYSTEM
  /* If the first character is a slash, and there is
     something that looks like a drive at the beginning of
```

[↑ Back to docs](file_c_docs.md)

### `fix`

```
  if(!dir)
    return CURLE_FILE_COULDNT_READ_FILE; /* fix: better error code */

```

[↑ Back to docs](file_c_docs.md)

### `flags`

```
  CURLPROTO_FILE,                       /* family */
  PROTOPT_NONETWORK | PROTOPT_NOURLQUERY /* flags */
};
```

[↑ Back to docs](file_c_docs.md)

### `following`

```

  /* The following is a shortcut implementation of file reading
     this is both more efficient than the former call to download() and
```

[↑ Back to docs](file_c_docs.md)

### `for`

```
#include "url.h"
#include "parsedate.h" /* for the week day and month names */
#include "warnless.h"
```

[↑ Back to docs](file_c_docs.md)

### `format`

```

    /* format: "Tue, 15 Nov 1994 12:45:26 GMT" */
    headerlen =
```

[↑ Back to docs](file_c_docs.md)

### `former`

```
  /* The following is a shortcut implementation of file reading
     this is both more efficient than the former call to download() and
     it avoids...
```

[↑ Back to docs](file_c_docs.md)

### `foul`

```
  if(memchr(real_path, 0, real_path_len)) {
    /* binary zeroes indicate foul play */
    Curl_safefree(real_path);
```

[↑ Back to docs](file_c_docs.md)

### `free`

```
    else if(!actual_path[i]) { /* binary zero */
      Curl_safefree(real_path);
      return CURLE_URL_MALFORMAT;
```

[↑ Back to docs](file_c_docs.md)

### `freepath`

```
#endif
  Curl_safefree(file->freepath);
  file->freepath = real_path; /* free this when done */
```

[↑ Back to docs](file_c_docs.md)

### `from`

```
/*
 * file_connect() gets called from Curl_protocol_connect() to allow us to
 * do protocol-specific actions at connect-time. We emulate a
```

[↑ Back to docs](file_c_docs.md)

### `fstat`

```
  if(data->state.resume_from < 0) {
    if(fstat(fd, &file_stat)) {
      close(fd);
```

[↑ Back to docs](file_c_docs.md)

### `fstated`

```
  bool size_known;
  bool fstated = FALSE;
  int fd;
```

[↑ Back to docs](file_c_docs.md)

### `full`

```
  /*
   * Since FILE: does not do the full init, we need to provide some extra
   * assignments here.
```

[↑ Back to docs](file_c_docs.md)

### `function`

```
/*
 * file_do() is the protocol-specific function for the do-phase, separated
 * from the connect-phase above. Other protocols merely setup the transf...
```

[↑ Back to docs](file_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](file_c_docs.md)


## G

### `GMT`

```

    /* format: "Tue, 15 Nov 1994 12:45:26 GMT" */
    headerlen =
```

[↑ Back to docs](file_c_docs.md)

### `get`

```
#include "speedcheck.h"
#include "getinfo.h"
#include "multiif.h"
```

[↑ Back to docs](file_c_docs.md)

### `getinfo`

```
#include "speedcheck.h"
#include "getinfo.h"
#include "multiif.h"
```

[↑ Back to docs](file_c_docs.md)

### `gets`

```
  ZERO_NULL,                            /* doing */
  ZERO_NULL,                            /* proto_getsock */
  ZERO_NULL,                          ...
```

[↑ Back to docs](file_c_docs.md)

### `goto`

```
  if(result)
    goto out;

```

[↑ Back to docs](file_c_docs.md)


## H

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](file_c_docs.md)

### `HAVE_DIRENT_H`

```

#ifdef HAVE_DIRENT_H
#include <dirent.h>
```

[↑ Back to docs](file_c_docs.md)

### `HAVE_FCNTL_H`

```

#ifdef HAVE_FCNTL_H
#include <fcntl.h>
```

[↑ Back to docs](file_c_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](file_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](file_c_docs.md)

### `HAVE_NET_IF_H`

```
#endif
#ifdef HAVE_NET_IF_H
#include <net/if.h>
```

[↑ Back to docs](file_c_docs.md)

### `HAVE_OPENDIR`

```
  else {
#ifdef HAVE_OPENDIR
    DIR *dir = opendir(file->path);
```

[↑ Back to docs](file_c_docs.md)

### `HAVE_SYS_IOCTL_H`

```
#endif
#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
```

[↑ Back to docs](file_c_docs.md)

### `HAVE_SYS_PARAM_H`

```

#ifdef HAVE_SYS_PARAM_H
#include <sys/param.h>
```

[↑ Back to docs](file_c_docs.md)

### `HAVE_SYS_TYPES_H`

```

#ifdef HAVE_SYS_TYPES_H
#include <sys/types.h>
```

[↑ Back to docs](file_c_docs.md)

### `handler`

```
/*
 * FILE scheme handler.
 */
```

[↑ Back to docs](file_c_docs.md)

### `handles`

```
 * the do-phase, to have it done in the main transfer loop but since some
 * platforms we support do not allow select()ing etc on file handles (as
 * ...
```

[↑ Back to docs](file_c_docs.md)

### `has`

```
/*
 * file_do() is the protocol-specific function for the do-phase, separated
 * from the connect-phase above. Other protocols merely setup the transf...
```

[↑ Back to docs](file_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](file_c_docs.md)

### `having`

```
                          Windows version to have a different struct without
                          having to redefine the simple word 'stat' */
  ...
```

[↑ Back to docs](file_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](file_c_docs.md)

### `header`

```
    const struct tm *tm = &buffer;
    char header[80];
    int headerlen;
```

[↑ Back to docs](file_c_docs.md)

### `headerlen`

```
    char header[80];
    int headerlen;
    static const char accept_ranges[]= { "Accept-ranges: bytes\r\n" };
```

[↑ Back to docs](file_c_docs.md)

### `headers`

```
    if(!result)
      /* end of headers */
      result = Curl_client_write(data, CLIENTWRITE_HEADER, "\r\n", 2);
```

[↑ Back to docs](file_c_docs.md)

### `hence`

```
   * A leading slash in an AmigaDOS path denotes the parent
   * directory, and hence we block this as it is relative.
   * Absolute paths start with ...
```

[↑ Back to docs](file_c_docs.md)

### `here`

```
 * do protocol-specific actions at connect-time. We emulate a
 * connect-then-transfer protocol and "connect" to the file here
 */
```

[↑ Back to docs](file_c_docs.md)

### `high`

```

  /* A high water mark has been specified so we obey... */
  if(data->req.maxdownload > 0)
```

[↑ Back to docs](file_c_docs.md)

### `hostname`

```
{
  /* This implementation ignores the hostname in conformance with
     RFC 1738. Only local files (reachable via the standard file system)
```

[↑ Back to docs](file_c_docs.md)

### `how`

```
     slash in all cases, paths without drive letters end up
     relative to the current directory which is not how
     browsers work.
```

[↑ Back to docs](file_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](file_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](file_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](file_c_docs.md)

### `ifdef`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](file_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_FILE

```

[↑ Back to docs](file_c_docs.md)

### `ignores`

```
{
  /* This implementation ignores the hostname in conformance with
     RFC 1738. Only local files (reachable via the standard file system)
```

[↑ Back to docs](file_c_docs.md)

### `implementation`

```
{
  /* This implementation ignores the hostname in conformance with
     RFC 1738. Only local files (reachable via the standard file system)
```

[↑ Back to docs](file_c_docs.md)

### `implemented`

```
#else
    failf(data, "Directory listing not yet implemented on this platform.");
    result = CURLE_READ_ERROR;
```

[↑ Back to docs](file_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](file_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](file_c_docs.md)

### `indicate`

```

     On other platforms, we need the slash to indicate an
     absolute pathname. On Windows, absolute paths start
```

[↑ Back to docs](file_c_docs.md)

### `inet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](file_c_docs.md)

### `infilesize`

```

  if(-1 != data->state.infilesize)
    /* known size of data to "upload" */
```

[↑ Back to docs](file_c_docs.md)

### `info`

```
#include "speedcheck.h"
#include "getinfo.h"
#include "multiif.h"
```

[↑ Back to docs](file_c_docs.md)

### `ing`

```
  file_connect,                         /* connect_it */
  ZERO_NULL,                            /* connecting */
  ZERO_NULL,                        ...
```

[↑ Back to docs](file_c_docs.md)

### `init`

```
     something that looks like a drive at the beginning of
     the path, skip the slash. If we remove the initial
     slash in all cases, paths with...
```

[↑ Back to docs](file_c_docs.md)

### `initial`

```
     something that looks like a drive at the beginning of
     the path, skip the slash. If we remove the initial
     slash in all cases, paths with...
```

[↑ Back to docs](file_c_docs.md)

### `instead`

```

     Some browsers accept | instead of : as the drive letter
     separator, so we do too.
```

[↑ Back to docs](file_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](file_c_docs.md)

### `ioctl`

```
#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
#endif
```

[↑ Back to docs](file_c_docs.md)


## J

### `just`

```
  CURLcode result = CURLE_OK;
  struct_stat statbuf; /* struct_stat instead of struct stat just to allow the
                          Windows version...
```

[↑ Back to docs](file_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](file_c_docs.md)

### `know`

```
  if(-1 != data->state.infilesize)
    /* known size of data to "upload" */
    Curl_pgrsSetUploadSize(data, data->state.infilesize);
```

[↑ Back to docs](file_c_docs.md)

### `known`

```
  if(-1 != data->state.infilesize)
    /* known size of data to "upload" */
    Curl_pgrsSetUploadSize(data, data->state.infilesize);
```

[↑ Back to docs](file_c_docs.md)


## L

### `Last`

```
      msnprintf(header, sizeof(header),
                "Last-Modified: %s, %02d %s %4d %02d:%02d:%02d GMT\r\n",
                Curl_wkday[tm->tm_wda...
```

[↑ Back to docs](file_c_docs.md)

### `Length`

```
        msnprintf(header, sizeof(header),
                  "Content-Length: %" CURL_FORMAT_CURL_OFF_T "\r\n",
                  expected_size);
```

[↑ Back to docs](file_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](file_c_docs.md)

### `large`

```
    /* We check explicitly if we have a start offset, because
     * expected_size may be -1 if we do not know how large the file is,
     * in which ...
```

[↑ Back to docs](file_c_docs.md)

### `last`

```
#include "curl_range.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](file_c_docs.md)

### `leading`

```
  /*
   * A leading slash in an AmigaDOS path denotes the parent
   * directory, and hence we block this as it is relative.
```

[↑ Back to docs](file_c_docs.md)

### `less`

```
#include "parsedate.h" /* for the week day and month names */
#include "warnless.h"
#include "curl_range.h"
```

[↑ Back to docs](file_c_docs.md)

### `letter`

```
     the path, skip the slash. If we remove the initial
     slash in all cases, paths without drive letters end up
     relative to the current direc...
```

[↑ Back to docs](file_c_docs.md)

### `letters`

```
     the path, skip the slash. If we remove the initial
     slash in all cases, paths without drive letters end up
     relative to the current direc...
```

[↑ Back to docs](file_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](file_c_docs.md)

### `like`

```
  /* If the first character is a slash, and there is
     something that looks like a drive at the beginning of
     the path, skip the slash. If we r...
```

[↑ Back to docs](file_c_docs.md)

### `listing`

```
#else
    failf(data, "Directory listing not yet implemented on this platform.");
    result = CURLE_READ_ERROR;
```

[↑ Back to docs](file_c_docs.md)

### `local`

```
  /* This implementation ignores the hostname in conformance with
     RFC 1738. Only local files (reachable via the standard file system)
     are su...
```

[↑ Back to docs](file_c_docs.md)

### `looks`

```
  /* If the first character is a slash, and there is
     something that looks like a drive at the beginning of
     the path, skip the slash. If we r...
```

[↑ Back to docs](file_c_docs.md)

### `loop`

```
 * from the connect-phase above. Other protocols merely setup the transfer in
 * the do-phase, to have it done in the main transfer loop but since som...
```

[↑ Back to docs](file_c_docs.md)

### `lseek`

```
      if(data->state.resume_from !=
          lseek(fd, data->state.resume_from, SEEK_SET))
        return CURLE_BAD_DOWNLOAD_RESUME;
```

[↑ Back to docs](file_c_docs.md)

### `lunix`

```
   * this first. Failing that, we treat the path as a real unix
   * path, but only if the application was compiled with -lunix.
   */
```

[↑ Back to docs](file_c_docs.md)


## M

### `MODE_DEFAULT`

```
#ifdef O_BINARY
#define MODE_DEFAULT O_WRONLY|O_CREAT|O_BINARY
#else
```

[↑ Back to docs](file_c_docs.md)

### `MSDOS`

```

#if defined(_WIN32) || defined(MSDOS) || defined(__EMX__)
#define DOS_FILESYSTEM 1
```

[↑ Back to docs](file_c_docs.md)

### `Modified`

```
      msnprintf(header, sizeof(header),
                "Last-Modified: %s, %02d %s %4d %02d:%02d:%02d GMT\r\n",
                Curl_wkday[tm->tm_wda...
```

[↑ Back to docs](file_c_docs.md)

### `main`

```
 * from the connect-phase above. Other protocols merely setup the transfer in
 * the do-phase, to have it done in the main transfer loop but since som...
```

[↑ Back to docs](file_c_docs.md)

### `make`

```
      return result;
    /* set the file size to make it available post transfer */
    Curl_pgrsSetDownloadSize(data, expected_size);
```

[↑ Back to docs](file_c_docs.md)

### `mark`

```

  /* A high water mark has been specified so we obey... */
  if(data->req.maxdownload > 0)
```

[↑ Back to docs](file_c_docs.md)

### `maxdownload`

```
  /* A high water mark has been specified so we obey... */
  if(data->req.maxdownload > 0)
    expected_size = data->req.maxdownload;
```

[↑ Back to docs](file_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](file_c_docs.md)

### `means`

```
     RFC 1738. Only local files (reachable via the standard file system)
     are supported. This means that files on remotely mounted directories
   ...
```

[↑ Back to docs](file_c_docs.md)

### `memchr`

```
#else
  if(memchr(real_path, 0, real_path_len)) {
    /* binary zeroes indicate foul play */
```

[↑ Back to docs](file_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](file_c_docs.md)

### `merely`

```
 * file_do() is the protocol-specific function for the do-phase, separated
 * from the connect-phase above. Other protocols merely setup the transfer ...
```

[↑ Back to docs](file_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](file_c_docs.md)

### `mode`

```
  int fd;
  int mode;
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](file_c_docs.md)

### `modification`

```
      expected_size = statbuf.st_size;
    /* and store the modification time */
    data->info.filetime = statbuf.st_mtime;
```

[↑ Back to docs](file_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](file_c_docs.md)

### `month`

```
#include "url.h"
#include "parsedate.h" /* for the week day and month names */
#include "warnless.h"
```

[↑ Back to docs](file_c_docs.md)

### `more`

```
  file_done,                            /* done */
  ZERO_NULL,                            /* do_more */
  file_connect,                         /* co...
```

[↑ Back to docs](file_c_docs.md)

### `mounted`

```
     RFC 1738. Only local files (reachable via the standard file system)
     are supported. This means that files on remotely mounted directories
   ...
```

[↑ Back to docs](file_c_docs.md)

### `msnprintf`

```
      headerlen =
        msnprintf(header, sizeof(header),
                  "Content-Length: %" CURL_FORMAT_CURL_OFF_T "\r\n",
```

[↑ Back to docs](file_c_docs.md)

### `multiif`

```
#include "getinfo.h"
#include "multiif.h"
#include "transfer.h"
```

[↑ Back to docs](file_c_docs.md)


## N

### `NFS`

```
     are supported. This means that files on remotely mounted directories
     (via NFS, Samba, NT sharing) can be accessed through a file:// URL
  */
```

[↑ Back to docs](file_c_docs.md)

### `NULL`

```
  file_done,                            /* done */
  ZERO_NULL,                            /* do_more */
  file_connect,                         /* co...
```

[↑ Back to docs](file_c_docs.md)

### `Nov`

```

    /* format: "Tue, 15 Nov 1994 12:45:26 GMT" */
    headerlen =
```

[↑ Back to docs](file_c_docs.md)

### `names`

```
#include "url.h"
#include "parsedate.h" /* for the week day and month names */
#include "warnless.h"
```

[↑ Back to docs](file_c_docs.md)

### `need`

```

     On other platforms, we need the slash to indicate an
     absolute pathname. On Windows, absolute paths start
```

[↑ Back to docs](file_c_docs.md)

### `negative`

```

  /* treat the negative resume offset value as the case of "-" */
  if(data->state.resume_from < 0) {
```

[↑ Back to docs](file_c_docs.md)

### `net`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](file_c_docs.md)

### `netdb`

```
#ifdef HAVE_NETDB_H
#include <netdb.h>
#endif
```

[↑ Back to docs](file_c_docs.md)

### `netinet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](file_c_docs.md)

### `new_file_perms`

```

  fd = open(file->path, mode, data->set.new_file_perms);
  if(fd < 0) {
```

[↑ Back to docs](file_c_docs.md)

### `no_body`

```
    Curl_pgrsSetDownloadSize(data, expected_size);
    if(data->req.no_body)
      return CURLE_OK;
```

[↑ Back to docs](file_c_docs.md)

### `normally`

```
    /* already connected.
     * the handler->connect_it() is normally only called once, but
     * FILE does a special check on setting up the connec...
```

[↑ Back to docs](file_c_docs.md)

### `not`

```
     slash in all cases, paths without drive letters end up
     relative to the current directory which is not how
     browsers work.
```

[↑ Back to docs](file_c_docs.md)

### `nread`

```
  while(!result && !eos) {
    size_t nread;
    ssize_t nwrite;
```

[↑ Back to docs](file_c_docs.md)

### `nwrite`

```
    size_t nread;
    ssize_t nwrite;
    size_t readcount;
```

[↑ Back to docs](file_c_docs.md)


## O

### `OPEN_NEEDS_ARG3`

```

#ifdef OPEN_NEEDS_ARG3
#  define open_readonly(p,f) open((p),(f),(0))
```

[↑ Back to docs](file_c_docs.md)

### `O_APPEND`

```
  if(data->state.resume_from)
    mode = MODE_DEFAULT|O_APPEND;
  else
```

[↑ Back to docs](file_c_docs.md)

### `O_BINARY`

```

  fd = open_readonly(actual_path, O_RDONLY|O_BINARY);
  file->path = actual_path;
```

[↑ Back to docs](file_c_docs.md)

### `O_CREAT`

```
#ifdef O_BINARY
#define MODE_DEFAULT O_WRONLY|O_CREAT|O_BINARY
#else
```

[↑ Back to docs](file_c_docs.md)

### `O_RDONLY`

```

  fd = open_readonly(actual_path, O_RDONLY|O_BINARY);
  file->path = actual_path;
```

[↑ Back to docs](file_c_docs.md)

### `O_TRUNC`

```
  else
    mode = MODE_DEFAULT|O_TRUNC;

```

[↑ Back to docs](file_c_docs.md)

### `O_WRONLY`

```
#ifdef O_BINARY
#define MODE_DEFAULT O_WRONLY|O_CREAT|O_BINARY
#else
```

[↑ Back to docs](file_c_docs.md)

### `Only`

```
  /* This implementation ignores the hostname in conformance with
     RFC 1738. Only local files (reachable via the standard file system)
     are su...
```

[↑ Back to docs](file_c_docs.md)

### `Other`

```
 * file_do() is the protocol-specific function for the do-phase, separated
 * from the connect-phase above. Other protocols merely setup the transfer ...
```

[↑ Back to docs](file_c_docs.md)

### `obey`

```

  /* A high water mark has been specified so we obey... */
  if(data->req.maxdownload > 0)
```

[↑ Back to docs](file_c_docs.md)

### `offset`

```

  /* treat the negative resume offset value as the case of "-" */
  if(data->state.resume_from < 0) {
```

[↑ Back to docs](file_c_docs.md)

### `once`

```
    /* already connected.
     * the handler->connect_it() is normally only called once, but
     * FILE does a special check on setting up the connec...
```

[↑ Back to docs](file_c_docs.md)

### `only`

```
#ifdef OPEN_NEEDS_ARG3
#  define open_readonly(p,f) open((p),(f),(0))
#else
```

[↑ Back to docs](file_c_docs.md)

### `open`

```
#ifdef OPEN_NEEDS_ARG3
#  define open_readonly(p,f) open((p),(f),(0))
#else
```

[↑ Back to docs](file_c_docs.md)

### `open_readonly`

```
#ifdef OPEN_NEEDS_ARG3
#  define open_readonly(p,f) open((p),(f),(0))
#else
```

[↑ Back to docs](file_c_docs.md)

### `opendir`

```
#ifdef HAVE_OPENDIR
    DIR *dir = opendir(file->path);
    struct dirent *entry;
```

[↑ Back to docs](file_c_docs.md)

### `operation`

```
 * platforms we support do not allow select()ing etc on file handles (as
 * opposed to sockets) we instead perform the whole do-operation in this
 * f...
```

[↑ Back to docs](file_c_docs.md)

### `opposed`

```
 * platforms we support do not allow select()ing etc on file handles (as
 * opposed to sockets) we instead perform the whole do-operation in this
 * f...
```

[↑ Back to docs](file_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](file_c_docs.md)

### `order`

```
#include "curl_range.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](file_c_docs.md)

### `other`

```

     On other platforms, we need the slash to indicate an
     absolute pathname. On Windows, absolute paths start
```

[↑ Back to docs](file_c_docs.md)

### `out`

```
     the path, skip the slash. If we remove the initial
     slash in all cases, paths without drive letters end up
     relative to the current direc...
```

[↑ Back to docs](file_c_docs.md)


## P

### `PROTOPT_NONETWORK`

```
  CURLPROTO_FILE,                       /* family */
  PROTOPT_NONETWORK | PROTOPT_NOURLQUERY /* flags */
};
```

[↑ Back to docs](file_c_docs.md)

### `PROTOPT_NOURLQUERY`

```
  CURLPROTO_FILE,                       /* family */
  PROTOPT_NONETWORK | PROTOPT_NOURLQUERY /* flags */
};
```

[↑ Back to docs](file_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](file_c_docs.md)

### `param`

```
#ifdef HAVE_SYS_PARAM_H
#include <sys/param.h>
#endif
```

[↑ Back to docs](file_c_docs.md)

### `parent`

```
  /*
   * A leading slash in an AmigaDOS path denotes the parent
   * directory, and hence we block this as it is relative.
```

[↑ Back to docs](file_c_docs.md)

### `parsedate`

```
#include "url.h"
#include "parsedate.h" /* for the week day and month names */
#include "warnless.h"
```

[↑ Back to docs](file_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](file_c_docs.md)

### `path`

```
{
  char *real_path;
  struct FILEPROTO *file = data->req.p.file;
```

[↑ Back to docs](file_c_docs.md)

### `pathname`

```
     On other platforms, we need the slash to indicate an
     absolute pathname. On Windows, absolute paths start
     with a drive letter.
```

[↑ Back to docs](file_c_docs.md)

### `paths`

```
     the path, skip the slash. If we remove the initial
     slash in all cases, paths without drive letters end up
     relative to the current direc...
```

[↑ Back to docs](file_c_docs.md)

### `perform`

```
  ZERO_NULL,                            /* domore_getsock */
  ZERO_NULL,                            /* perform_getsock */
  file_disconnect,         ...
```

[↑ Back to docs](file_c_docs.md)

### `perform_getsock`

```
  ZERO_NULL,                            /* domore_getsock */
  ZERO_NULL,                            /* perform_getsock */
  file_disconnect,         ...
```

[↑ Back to docs](file_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](file_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](file_c_docs.md)

### `phase`

```
/*
 * file_do() is the protocol-specific function for the do-phase, separated
 * from the connect-phase above. Other protocols merely setup the transf...
```

[↑ Back to docs](file_c_docs.md)

### `platform`

```

     On other platforms, we need the slash to indicate an
     absolute pathname. On Windows, absolute paths start
```

[↑ Back to docs](file_c_docs.md)

### `platforms`

```

     On other platforms, we need the slash to indicate an
     absolute pathname. On Windows, absolute paths start
```

[↑ Back to docs](file_c_docs.md)

### `play`

```
  if(memchr(real_path, 0, real_path_len)) {
    /* binary zeroes indicate foul play */
    Curl_safefree(real_path);
```

[↑ Back to docs](file_c_docs.md)

### `point`

```

    /* skip bytes before resume point */
    if(data->state.resume_from) {
```

[↑ Back to docs](file_c_docs.md)

### `post`

```
      return result;
    /* set the file size to make it available post transfer */
    Curl_pgrsSetDownloadSize(data, expected_size);
```

[↑ Back to docs](file_c_docs.md)

### `premature`

```
static CURLcode file_done(struct Curl_easy *data,
                          CURLcode status, bool premature);
static CURLcode file_connect(struct Curl...
```

[↑ Back to docs](file_c_docs.md)

### `problems`

```
     this is both more efficient than the former call to download() and
     it avoids problems with select() and recv() on file descriptors
     in W...
```

[↑ Back to docs](file_c_docs.md)

### `progress`

```
#include <curl/curl.h>
#include "progress.h"
#include "sendf.h"
```

[↑ Back to docs](file_c_docs.md)

### `proto_getsock`

```
  ZERO_NULL,                            /* doing */
  ZERO_NULL,                            /* proto_getsock */
  ZERO_NULL,                          ...
```

[↑ Back to docs](file_c_docs.md)

### `protocol`

```
  0,                                    /* defport */
  CURLPROTO_FILE,                       /* protocol */
  CURLPROTO_FILE,                       /...
```

[↑ Back to docs](file_c_docs.md)

### `protocols`

```
 * file_do() is the protocol-specific function for the do-phase, separated
 * from the connect-phase above. Other protocols merely setup the transfer ...
```

[↑ Back to docs](file_c_docs.md)

### `provide`

```
  /*
   * Since FILE: does not do the full init, we need to provide some extra
   * assignments here.
```

[↑ Back to docs](file_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](file_c_docs.md)


## R

### `REJECT_ZERO`

```
  result = Curl_urldecode(data->state.up.path, 0, &real_path,
                          &real_path_len, REJECT_ZERO);
  if(result)
```

[↑ Back to docs](file_c_docs.md)

### `RFC`

```
  /* This implementation ignores the hostname in conformance with
     RFC 1738. Only local files (reachable via the standard file system)
     are su...
```

[↑ Back to docs](file_c_docs.md)

### `range`

```
#include "warnless.h"
#include "curl_range.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](file_c_docs.md)

### `ranges`

```
    int headerlen;
    static const char accept_ranges[]= { "Accept-ranges: bytes\r\n" };
    if(expected_size >= 0) {
```

[↑ Back to docs](file_c_docs.md)

### `reachable`

```
  /* This implementation ignores the hostname in conformance with
     RFC 1738. Only local files (reachable via the standard file system)
     are su...
```

[↑ Back to docs](file_c_docs.md)

### `read`

```
#ifdef OPEN_NEEDS_ARG3
#  define open_readonly(p,f) open((p),(f),(0))
#else
```

[↑ Back to docs](file_c_docs.md)

### `readcount`

```
    ssize_t nwrite;
    size_t readcount;

```

[↑ Back to docs](file_c_docs.md)

### `readdir`

```
    else {
      while((entry = readdir(dir))) {
        if(entry->d_name[0] != '.') {
```

[↑ Back to docs](file_c_docs.md)

### `reading`

```

  /* The following is a shortcut implementation of file reading
     this is both more efficient than the former call to download() and
```

[↑ Back to docs](file_c_docs.md)

### `real`

```
{
  char *real_path;
  struct FILEPROTO *file = data->req.p.file;
```

[↑ Back to docs](file_c_docs.md)

### `real_path`

```
{
  char *real_path;
  struct FILEPROTO *file = data->req.p.file;
```

[↑ Back to docs](file_c_docs.md)

### `real_path_len`

```
#endif
  size_t real_path_len;
  CURLcode result;
```

[↑ Back to docs](file_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](file_c_docs.md)

### `recv`

```
     this is both more efficient than the former call to download() and
     it avoids problems with select() and recv() on file descriptors
     in W...
```

[↑ Back to docs](file_c_docs.md)

### `redefine`

```
                          Windows version to have a different struct without
                          having to redefine the simple word 'stat' */
  ...
```

[↑ Back to docs](file_c_docs.md)

### `relative`

```
     slash in all cases, paths without drive letters end up
     relative to the current directory which is not how
     browsers work.
```

[↑ Back to docs](file_c_docs.md)

### `reliable`

```

  /* VMS: This only works reliable for STREAMLF files */
  if(-1 != fstat(fd, &statbuf)) {
```

[↑ Back to docs](file_c_docs.md)

### `remotely`

```
     RFC 1738. Only local files (reachable via the standard file system)
     are supported. This means that files on remotely mounted directories
   ...
```

[↑ Back to docs](file_c_docs.md)

### `remove`

```
     something that looks like a drive at the beginning of
     the path, skip the slash. If we remove the initial
     slash in all cases, paths with...
```

[↑ Back to docs](file_c_docs.md)

### `req`

```
  /* allocate the FILE specific struct */
  data->req.p.file = calloc(1, sizeof(struct FILEPROTO));
  if(!data->req.p.file)
```

[↑ Back to docs](file_c_docs.md)

### `result`

```
  size_t real_path_len;
  CURLcode result;

```

[↑ Back to docs](file_c_docs.md)

### `resume`

```

  if(data->state.resume_from)
    mode = MODE_DEFAULT|O_APPEND;
```

[↑ Back to docs](file_c_docs.md)

### `resume_from`

```

  if(data->state.resume_from)
    mode = MODE_DEFAULT|O_APPEND;
```

[↑ Back to docs](file_c_docs.md)

### `return`

```
  if(!data->req.p.file)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](file_c_docs.md)


## S

### `SEEK_SET`

```
      if(data->state.resume_from !=
          lseek(fd, data->state.resume_from, SEEK_SET))
        return CURLE_BAD_DOWNLOAD_RESUME;
```

[↑ Back to docs](file_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](file_c_docs.md)

### `STREAMLF`

```

  /* VMS: This only works reliable for STREAMLF files */
  if(-1 != fstat(fd, &statbuf)) {
```

[↑ Back to docs](file_c_docs.md)

### `S_ISDIR`

```
  if(-1 != fstat(fd, &statbuf)) {
    if(!S_ISDIR(statbuf.st_mode))
      expected_size = statbuf.st_size;
```

[↑ Back to docs](file_c_docs.md)

### `Samba`

```
     are supported. This means that files on remotely mounted directories
     (via NFS, Samba, NT sharing) can be accessed through a file:// URL
  */
```

[↑ Back to docs](file_c_docs.md)

### `Since`

```
  /*
   * Since FILE: does not do the full init, we need to provide some extra
   * assignments here.
```

[↑ Back to docs](file_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](file_c_docs.md)

### `Some`

```

     Some browsers accept | instead of : as the drive letter
     separator, so we do too.
```

[↑ Back to docs](file_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](file_c_docs.md)

### `scheme`

```
/*
 * FILE scheme handler.
 */
```

[↑ Back to docs](file_c_docs.md)

### `select`

```
 * the do-phase, to have it done in the main transfer loop but since some
 * platforms we support do not allow select()ing etc on file handles (as
 * ...
```

[↑ Back to docs](file_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](file_c_docs.md)

### `sendbuf`

```
  struct_stat file_stat;
  const char *sendbuf;
  bool eos = FALSE;
```

[↑ Back to docs](file_c_docs.md)

### `sendf`

```
#include "progress.h"
#include "sendf.h"
#include "escape.h"
```

[↑ Back to docs](file_c_docs.md)

### `separated`

```
/*
 * file_do() is the protocol-specific function for the do-phase, separated
 * from the connect-phase above. Other protocols merely setup the transf...
```

[↑ Back to docs](file_c_docs.md)

### `separator`

```
     Some browsers accept | instead of : as the drive letter
     separator, so we do too.

```

[↑ Back to docs](file_c_docs.md)

### `separators`

```

  /* change path separators from '/' to '\\' for DOS, Windows and OS/2 */
  for(i = 0; i < real_path_len; ++i)
```

[↑ Back to docs](file_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](file_c_docs.md)

### `setting`

```
     * the handler->connect_it() is normally only called once, but
     * FILE does a special check on setting up the connection which
     * calls th...
```

[↑ Back to docs](file_c_docs.md)

### `setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](file_c_docs.md)

### `setup_connection`

```
                                bool dead_connection);
static CURLcode file_setup_connection(struct Curl_easy *data,
                                 ...
```

[↑ Back to docs](file_c_docs.md)

### `sharing`

```
     are supported. This means that files on remotely mounted directories
     (via NFS, Samba, NT sharing) can be accessed through a file:// URL
  */
```

[↑ Back to docs](file_c_docs.md)

### `shortcut`

```

  /* The following is a shortcut implementation of file reading
     this is both more efficient than the former call to download() and
```

[↑ Back to docs](file_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](file_c_docs.md)

### `simple`

```
                          Windows version to have a different struct without
                          having to redefine the simple word 'stat' */
  ...
```

[↑ Back to docs](file_c_docs.md)

### `since`

```
 * from the connect-phase above. Other protocols merely setup the transfer in
 * the do-phase, to have it done in the main transfer loop but since som...
```

[↑ Back to docs](file_c_docs.md)

### `size`

```
  /* allocate the FILE specific struct */
  data->req.p.file = calloc(1, sizeof(struct FILEPROTO));
  if(!data->req.p.file)
```

[↑ Back to docs](file_c_docs.md)

### `size_known`

```
  curl_off_t expected_size = -1;
  bool size_known;
  bool fstated = FALSE;
```

[↑ Back to docs](file_c_docs.md)

### `size_t`

```
#ifdef DOS_FILESYSTEM
  size_t i;
  char *actual_path;
```

[↑ Back to docs](file_c_docs.md)

### `sizeof`

```
  /* allocate the FILE specific struct */
  data->req.p.file = calloc(1, sizeof(struct FILEPROTO));
  if(!data->req.p.file)
```

[↑ Back to docs](file_c_docs.md)

### `skip`

```
     something that looks like a drive at the beginning of
     the path, skip the slash. If we remove the initial
     slash in all cases, paths with...
```

[↑ Back to docs](file_c_docs.md)

### `slash`

```
#ifdef DOS_FILESYSTEM
  /* If the first character is a slash, and there is
     something that looks like a drive at the beginning of
```

[↑ Back to docs](file_c_docs.md)

### `sockets`

```
 * platforms we support do not allow select()ing etc on file handles (as
 * opposed to sockets) we instead perform the whole do-operation in this
 * f...
```

[↑ Back to docs](file_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](file_c_docs.md)

### `some`

```
  /* If the first character is a slash, and there is
     something that looks like a drive at the beginning of
     the path, skip the slash. If we r...
```

[↑ Back to docs](file_c_docs.md)

### `something`

```
  /* If the first character is a slash, and there is
     something that looks like a drive at the beginning of
     the path, skip the slash. If we r...
```

[↑ Back to docs](file_c_docs.md)

### `special`

```
     * the handler->connect_it() is normally only called once, but
     * FILE does a special check on setting up the connection which
     * calls th...
```

[↑ Back to docs](file_c_docs.md)

### `specific`

```
  (void)conn;
  /* allocate the FILE specific struct */
  data->req.p.file = calloc(1, sizeof(struct FILEPROTO));
```

[↑ Back to docs](file_c_docs.md)

### `specified`

```

  /* Check whether file range has been specified */
  result = Curl_range(data);
```

[↑ Back to docs](file_c_docs.md)

### `speedcheck`

```
#include "file.h"
#include "speedcheck.h"
#include "getinfo.h"
```

[↑ Back to docs](file_c_docs.md)

### `ssize_t`

```
    size_t nread;
    ssize_t nwrite;
    size_t readcount;
```

[↑ Back to docs](file_c_docs.md)

### `st_mode`

```
  if(-1 != fstat(fd, &statbuf)) {
    if(!S_ISDIR(statbuf.st_mode))
      expected_size = statbuf.st_size;
```

[↑ Back to docs](file_c_docs.md)

### `st_mtime`

```
    /* and store the modification time */
    data->info.filetime = statbuf.st_mtime;
    fstated = TRUE;
```

[↑ Back to docs](file_c_docs.md)

### `st_size`

```
    }
    data->state.resume_from = (curl_off_t)file_stat.st_size;
  }
```

[↑ Back to docs](file_c_docs.md)

### `standard`

```
  /* This implementation ignores the hostname in conformance with
     RFC 1738. Only local files (reachable via the standard file system)
     are su...
```

[↑ Back to docs](file_c_docs.md)

### `start`

```
     On other platforms, we need the slash to indicate an
     absolute pathname. On Windows, absolute paths start
     with a drive letter.
```

[↑ Back to docs](file_c_docs.md)

### `stat`

```

static CURLcode file_do(struct Curl_easy *data, bool *done);
static CURLcode file_done(struct Curl_easy *data,
```

[↑ Back to docs](file_c_docs.md)

### `statbuf`

```
  CURLcode result = CURLE_OK;
  struct_stat statbuf; /* struct_stat instead of struct stat just to allow the
                          Windows version...
```

[↑ Back to docs](file_c_docs.md)

### `state`

```

  result = Curl_urldecode(data->state.up.path, 0, &real_path,
                          &real_path_len, REJECT_ZERO);
```

[↑ Back to docs](file_c_docs.md)

### `static`

```

static CURLcode file_do(struct Curl_easy *data, bool *done);
static CURLcode file_done(struct Curl_easy *data,
```

[↑ Back to docs](file_c_docs.md)

### `status`

```
static CURLcode file_done(struct Curl_easy *data,
                          CURLcode status, bool premature);
static CURLcode file_connect(struct Curl...
```

[↑ Back to docs](file_c_docs.md)

### `store`

```
      expected_size = statbuf.st_size;
    /* and store the modification time */
    data->info.filetime = statbuf.st_mtime;
```

[↑ Back to docs](file_c_docs.md)

### `strchr`

```
    extern int __unix_path_semantics;
    if(strchr(real_path + 1, ':')) {
      /* Amiga absolute path */
```

[↑ Back to docs](file_c_docs.md)

### `stream`

```
  /* Adjust the start offset in case we want to get the N last bytes
   * of the stream if the filesize could be determined */
  if(data->state.resume...
```

[↑ Back to docs](file_c_docs.md)

### `strlen`

```
          result = Curl_client_write(data, CLIENTWRITE_BODY,
                   entry->d_name, strlen(entry->d_name));
          if(result)
```

[↑ Back to docs](file_c_docs.md)

### `strtoofft`

```

#include "strtoofft.h"
#include "urldata.h"
```

[↑ Back to docs](file_c_docs.md)

### `struct`

```

static CURLcode file_do(struct Curl_easy *data, bool *done);
static CURLcode file_done(struct Curl_easy *data,
```

[↑ Back to docs](file_c_docs.md)

### `struct_stat`

```
  curl_off_t bytecount = 0;
  struct_stat file_stat;
  const char *sendbuf;
```

[↑ Back to docs](file_c_docs.md)

### `support`

```
 * the do-phase, to have it done in the main transfer loop but since some
 * platforms we support do not allow select()ing etc on file handles (as
 * ...
```

[↑ Back to docs](file_c_docs.md)

### `supported`

```
     RFC 1738. Only local files (reachable via the standard file system)
     are supported. This means that files on remotely mounted directories
   ...
```

[↑ Back to docs](file_c_docs.md)

### `sys`

```
#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
#endif
```

[↑ Back to docs](file_c_docs.md)

### `system`

```
  /* This implementation ignores the hostname in conformance with
     RFC 1738. Only local files (reachable via the standard file system)
     are su...
```

[↑ Back to docs](file_c_docs.md)


## T

### `TRUE`

```
     * calls this explicitly. */
    *done = TRUE;
    return CURLE_OK;
```

[↑ Back to docs](file_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](file_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](file_c_docs.md)

### `Tue`

```

    /* format: "Tue, 15 Nov 1994 12:45:26 GMT" */
    headerlen =
```

[↑ Back to docs](file_c_docs.md)

### `target`

```

    /* write the data to the target */
    nwrite = write(fd, sendbuf, nread);
```

[↑ Back to docs](file_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](file_c_docs.md)

### `than`

```
  /* The following is a shortcut implementation of file reading
     this is both more efficient than the former call to download() and
     it avoids...
```

[↑ Back to docs](file_c_docs.md)

### `that`

```
  /* If the first character is a slash, and there is
     something that looks like a drive at the beginning of
     the path, skip the slash. If we r...
```

[↑ Back to docs](file_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](file_c_docs.md)

### `then`

```
 * do protocol-specific actions at connect-time. We emulate a
 * connect-then-transfer protocol and "connect" to the file here
 */
```

[↑ Back to docs](file_c_docs.md)

### `there`

```
#ifdef DOS_FILESYSTEM
  /* If the first character is a slash, and there is
     something that looks like a drive at the beginning of
```

[↑ Back to docs](file_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](file_c_docs.md)

### `through`

```
     are supported. This means that files on remotely mounted directories
     (via NFS, Samba, NT sharing) can be accessed through a file:// URL
  */
```

[↑ Back to docs](file_c_docs.md)

### `time`

```
 * file_connect() gets called from Curl_protocol_connect() to allow us to
 * do protocol-specific actions at connect-time. We emulate a
 * connect-the...
```

[↑ Back to docs](file_c_docs.md)

### `time_t`

```
  if(fstated) {
    time_t filetime;
    struct tm buffer;
```

[↑ Back to docs](file_c_docs.md)

### `timecondition`

```

  if(fstated && !data->state.range && data->set.timecondition &&
     !Curl_meets_timecondition(data, data->info.filetime))
```

[↑ Back to docs](file_c_docs.md)

### `tm`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](file_c_docs.md)

### `tm_hour`

```
                tm->tm_year + 1900,
                tm->tm_hour,
                tm->tm_min,
```

[↑ Back to docs](file_c_docs.md)

### `tm_mday`

```
                Curl_wkday[tm->tm_wday?tm->tm_wday-1:6],
                tm->tm_mday,
                Curl_month[tm->tm_mon],
```

[↑ Back to docs](file_c_docs.md)

### `tm_min`

```
                tm->tm_hour,
                tm->tm_min,
                tm->tm_sec);
```

[↑ Back to docs](file_c_docs.md)

### `tm_mon`

```
                tm->tm_mday,
                Curl_month[tm->tm_mon],
                tm->tm_year + 1900,
```

[↑ Back to docs](file_c_docs.md)

### `tm_sec`

```
                tm->tm_min,
                tm->tm_sec);
    result = Curl_client_write(data, CLIENTWRITE_HEADER, header, headerlen);
```

[↑ Back to docs](file_c_docs.md)

### `tm_wday`

```
                "Last-Modified: %s, %02d %s %4d %02d:%02d:%02d GMT\r\n",
                Curl_wkday[tm->tm_wday?tm->tm_wday-1:6],
                tm->...
```

[↑ Back to docs](file_c_docs.md)

### `tm_year`

```
                Curl_month[tm->tm_mon],
                tm->tm_year + 1900,
                tm->tm_hour,
```

[↑ Back to docs](file_c_docs.md)

### `too`

```

#include "strtoofft.h"
#include "urldata.h"
```

[↑ Back to docs](file_c_docs.md)

### `transfer`

```
#include "multiif.h"
#include "transfer.h"
#include "url.h"
```

[↑ Back to docs](file_c_docs.md)

### `treat`

```
   * Absolute paths start with 'volumename:', so we check for
   * this first. Failing that, we treat the path as a real unix
   * path, but only if t...
```

[↑ Back to docs](file_c_docs.md)

### `types`

```
#ifdef HAVE_SYS_TYPES_H
#include <sys/types.h>
#endif
```

[↑ Back to docs](file_c_docs.md)


## U

### `URL`

```

#ifndef CURL_DISABLE_FILE

```

[↑ Back to docs](file_c_docs.md)

### `unconditionally`

```

  *done = TRUE; /* unconditionally */

```

[↑ Back to docs](file_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](file_c_docs.md)

### `unix`

```
   * Absolute paths start with 'volumename:', so we check for
   * this first. Failing that, we treat the path as a real unix
   * path, but only if t...
```

[↑ Back to docs](file_c_docs.md)


## V

### `VMS`

```

  /* VMS: This only works reliable for STREAMLF files */
  if(-1 != fstat(fd, &statbuf)) {
```

[↑ Back to docs](file_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](file_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](file_c_docs.md)

### `Windows`

```
     On other platforms, we need the slash to indicate an
     absolute pathname. On Windows, absolute paths start
     with a drive letter.
```

[↑ Back to docs](file_c_docs.md)

### `Winsock`

```
     it avoids problems with select() and recv() on file descriptors
     in Winsock */
  if(size_known)
```

[↑ Back to docs](file_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](file_c_docs.md)


## Z

### `ZERO_NULL`

```
  file_done,                            /* done */
  ZERO_NULL,                            /* do_more */
  file_connect,                         /* co...
```

[↑ Back to docs](file_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
