# Keywords Index: mime.c

**Source:** `third_party/curl/lib/mime.c`
**Total Keywords:** 500

---


## A

### `ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789`

```
static const char base64enc[] =
  "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/";

```

[↑ Back to docs](mime_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mime_c_docs.md)

### `ASCII`

```

/* Binary --> hexadecimal ASCII table. */
static const char aschex[] =
```

[↑ Back to docs](mime_c_docs.md)

### `Accept`

```

  /* Accept setting twice the same subparts. */
  if(part->kind == MIMEKIND_MULTIPART && part->arg == subparts)
```

[↑ Back to docs](mime_c_docs.md)

### `Add`

```

/* Add a header. */
/* VARARGS2 */
```

[↑ Back to docs](mime_c_docs.md)

### `Allow`

```
  if(part->flags & MIME_USERHEADERS_OWNER) {
    if(part->userheaders != headers)  /* Allow setting twice the same list. */
      curl_slist_free_all(...
```

[↑ Back to docs](mime_c_docs.md)

### `Already`

```
  if(mime->state.state == MIMESTATE_BEGIN)
    return CURL_SEEKFUNC_OK;           /* Already rewound. */

```

[↑ Back to docs](mime_c_docs.md)

### `Always`

```
  size_t sz = curlx_sotouz(part->datasize - part->state.offset);
  (void) size;   /* Always 1.*/

```

[↑ Back to docs](mime_c_docs.md)

### `Append`

```
      case 1:           /* CRLF found. */
        buf[len++] = '\x0A';    /* Append '\n'. */
        consumed = 2;
```

[↑ Back to docs](mime_c_docs.md)

### `Argument`

```
/* In-memory data callbacks. */
/* Argument is a pointer to the mime part. */
static size_t mime_mem_read(char *buffer, size_t size, size_t nitems,
```

[↑ Back to docs](mime_c_docs.md)

### `Avoid`

```
    mime->parent->freefunc = NULL;  /* Be sure we will not be called again. */
    cleanup_part_content(mime->parent);  /* Avoid dangling pointer in p...
```

[↑ Back to docs](mime_c_docs.md)

### `able`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `abort`

```
    res = curl_mime_filedata(dst, src->data);
    /* Do not abort duplication if file is not readable. */
    if(res == CURLE_READ_ERROR)
```

[↑ Back to docs](mime_c_docs.md)

### `aborted`

```
  case CURL_READFUNC_ABORT:
    failf(data, "operation aborted by callback");
    *pnread = 0;
```

[↑ Back to docs](mime_c_docs.md)

### `aborts`

```
        /* this checks for greater-than only to make sure that the
           CURL_READFUNC_ABORT return code still aborts */
        failf(data, "Cou...
```

[↑ Back to docs](mime_c_docs.md)

### `about`

```
  case MIMEKIND_MULTIPART:
    /* No one knows about the cloned subparts, thus always attach ownership
       to the part. */
```

[↑ Back to docs](mime_c_docs.md)

### `above`

```
{
  /* Ignore all the details above for now and make a quick and simple
     implementation here */
```

[↑ Back to docs](mime_c_docs.md)

### `access`

```

  /* Be sure we will not access old headers later. */
  if(part->state.state == MIMESTATE_CURLHEADERS)
```

[↑ Back to docs](mime_c_docs.md)

### `according`

```

    /* Bump buffer and counters according to read size. */
    cursize += sz;
```

[↑ Back to docs](mime_c_docs.md)

### `accumulated`

```
     * one read callback (probably because a content encoder is not able to
     * deliver a new bunch for the few data accumulated so far), force ano...
```

[↑ Back to docs](mime_c_docs.md)

### `add`

```
 * For upload to work as expected on VMS, different optional
 * parameters must be added to the fopen command based on
 * record format of the file.
```

[↑ Back to docs](mime_c_docs.md)

### `add_content_type`

```
/* Add a content type header. */
static CURLcode add_content_type(struct curl_slist **slp,
                                 const char *type, const ch...
```

[↑ Back to docs](mime_c_docs.md)

### `added`

```
 * For upload to work as expected on VMS, different optional
 * parameters must be added to the fopen command based on
 * record format of the file.
```

[↑ Back to docs](mime_c_docs.md)

### `additional`

```
       * Cannot be processed as other kinds since read function requires
       * an additional parameter and is highly recursive.
       */
```

[↑ Back to docs](mime_c_docs.md)

### `adjust`

```
 *
 * For fixed files, find out the size of the EOF block and adjust.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `after`

```
        break;
      default:          /* CRLF after space or tab. */
        buf[0] = '\x3D';    /* '=' */
```

[↑ Back to docs](mime_c_docs.md)

### `again`

```
  if(mime && mime->parent) {
    mime->parent->freefunc = NULL;  /* Be sure we will not be called again. */
    cleanup_part_content(mime->parent);  /...
```

[↑ Back to docs](mime_c_docs.md)

### `agent`

```
     and 0x22 (") with `%22`.
     The user agent must not perform any other escapes. */
  static const char * const formtable[] = {
```

[↑ Back to docs](mime_c_docs.md)

### `all`

```
 *
 * For all others, have to read the entire file in, discarding the contents.
 * Most posted text files will be small, and binary files like zlib ar...
```

[↑ Back to docs](mime_c_docs.md)

### `allocated`

```

/* Escape header string into allocated memory. */
static char *escape_string(struct Curl_easy *data,
```

[↑ Back to docs](mime_c_docs.md)

### `already`

```
  if(whence == SEEK_SET && !offset && !part->fp)
    return CURL_SEEKFUNC_OK;   /* Not open: implicitly already at BOF. */

```

[↑ Back to docs](mime_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `always`

```
      mimesetstate(&mime->state, MIMESTATE_BOUNDARY1, mime->firstpart);
      /* The first boundary always follows the header termination empty line,
...
```

[↑ Back to docs](mime_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mime_c_docs.md)

### `another`

```
     * one read callback (probably because a content encoder is not able to
     * deliver a new bunch for the few data accumulated so far), force ano...
```

[↑ Back to docs](mime_c_docs.md)

### `any`

```
  The basename() function shall take the pathname pointed to by path and
  return a pointer to the final component of the pathname, deleting any
  tra...
```

[↑ Back to docs](mime_c_docs.md)

### `anymore`

```
  if(mime) {
    mime_subparts_unbind(mime);  /* Be sure it is not referenced anymore. */
    while(mime->firstpart) {
```

[↑ Back to docs](mime_c_docs.md)

### `append`

```

/* Create a mime part and append it to a mime handle's part list. */
curl_mimepart *curl_mime_addpart(curl_mime *mime)
```

[↑ Back to docs](mime_c_docs.md)

### `application`

```
    {".html", "text/html"},
    {".pdf",  "application/pdf"},
    {".xml",  "application/xml"}
```

[↑ Back to docs](mime_c_docs.md)

### `archives`

```
 * For all others, have to read the entire file in, discarding the contents.
 * Most posted text files will be small, and binary files like zlib archi...
```

[↑ Back to docs](mime_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mime_c_docs.md)

### `arg`

```
       */
       sz = mime_subparts_read(buffer, 1, bufsize, part->arg, hasread);
       break;
```

[↑ Back to docs](mime_c_docs.md)

### `argument`

```
           It is possible to withdraw this by explicitly calling
           curl_mime_filename() with a NULL filename argument after the current
     ...
```

[↑ Back to docs](mime_c_docs.md)

### `aschex`

```
/* Binary --> hexadecimal ASCII table. */
static const char aschex[] =
  "\x30\x31\x32\x33\x34\x35\x36\x37\x38\x39\x41\x42\x43\x44\x45\x46";
```

[↑ Back to docs](mime_c_docs.md)

### `ascii`

```
 * We cannot rely on ctype functions since quoted-printable input data
 * is assumed to be ascii-compatible, even on non-ascii platforms. */
#define Q...
```

[↑ Back to docs](mime_c_docs.md)

### `assumed`

```
 * We cannot rely on ctype functions since quoted-printable input data
 * is assumed to be ascii-compatible, even on non-ascii platforms. */
#define Q...
```

[↑ Back to docs](mime_c_docs.md)

### `ateof`

```
/* Encoders. */
static size_t encoder_nop_read(char *buffer, size_t size, bool ateof,
                                curl_mimepart *part);
```

[↑ Back to docs](mime_c_docs.md)

### `attach`

```
  case MIMEKIND_MULTIPART:
    /* No one knows about the cloned subparts, thus always attach ownership
       to the part. */
```

[↑ Back to docs](mime_c_docs.md)

### `attached`

```
  if(subparts) {
    /* Should not have been attached already. */
    if(subparts->parent)
```

[↑ Back to docs](mime_c_docs.md)

### `attachment`

```
          disposition = DISPOSITION_DEFAULT;
    if(disposition && curl_strequal(disposition, "attachment") &&
     !part->name && !part->filename)
```

[↑ Back to docs](mime_c_docs.md)

### `attempt`

```
  default:  /* Invalid kind: should not occur. */
    DEBUGF(infof(data, "invalid MIMEKIND* attempt"));
    res = CURLE_BAD_FUNCTION_ARGUMENT;  /* Int...
```

[↑ Back to docs](mime_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mime_c_docs.md)


## B

### `BIT`

```
  CURLcode error_result;
  BIT(seen_eos);
  BIT(errored);
```

[↑ Back to docs](mime_c_docs.md)

### `BOF`

```
  if(whence == SEEK_SET && !offset && !part->fp)
    return CURL_SEEKFUNC_OK;   /* Not open: implicitly already at BOF. */

```

[↑ Back to docs](mime_c_docs.md)

### `Base`

```

/* Base64 encoding table */
static const char base64enc[] =
```

[↑ Back to docs](mime_c_docs.md)

### `Base64`

```

/* Base64 encoding table */
static const char base64enc[] =
```

[↑ Back to docs](mime_c_docs.md)

### `Binary`

```

/* Binary --> hexadecimal ASCII table. */
static const char aschex[] =
```

[↑ Back to docs](mime_c_docs.md)

### `Buffer`

```
    else {
      /* Buffered data size can only be 0, 1 or 2. */
      ptr[2] = ptr[3] = '=';
```

[↑ Back to docs](mime_c_docs.md)

### `Buffered`

```
    else {
      /* Buffered data size can only be 0, 1 or 2. */
      ptr[2] = ptr[3] = '=';
```

[↑ Back to docs](mime_c_docs.md)

### `Bump`

```

    /* Bump buffer and counters according to read size. */
    cursize += sz;
```

[↑ Back to docs](mime_c_docs.md)

### `bail`

```
                       MIME_RAND_BOUNDARY_CHARS + 1)) {
      /* failed to get random separator, bail out */
      free(mime);
```

[↑ Back to docs](mime_c_docs.md)

### `base`

```
                                curl_mimepart *part);
static size_t encoder_base64_read(char *buffer, size_t size, bool ateof,
                       ...
```

[↑ Back to docs](mime_c_docs.md)

### `base64`

```
                                curl_mimepart *part);
static size_t encoder_base64_read(char *buffer, size_t size, bool ateof,
                       ...
```

[↑ Back to docs](mime_c_docs.md)

### `base64enc`

```
/* Base64 encoding table */
static const char base64enc[] =
  "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/";
```

[↑ Back to docs](mime_c_docs.md)

### `based`

```
 * For upload to work as expected on VMS, different optional
 * parameters must be added to the fopen command based on
 * record format of the file.
```

[↑ Back to docs](mime_c_docs.md)

### `basename`

```

  The basename() function shall take the pathname pointed to by path and
  return a pointer to the final component of the pathname, deleting any
```

[↑ Back to docs](mime_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mime_c_docs.md)

### `because`

```
     * If this is not possible to get some data without calling more than
     * one read callback (probably because a content encoder is not able to
...
```

[↑ Back to docs](mime_c_docs.md)

### `been`

```
  if(subparts) {
    /* Should not have been attached already. */
    if(subparts->parent)
```

[↑ Back to docs](mime_c_docs.md)

### `binary`

```
static const struct mime_encoder encoders[] = {
  {"binary", encoder_nop_read, encoder_nop_size},
  {"8bit", encoder_nop_read, encoder_nop_size},
```

[↑ Back to docs](mime_c_docs.md)

### `blen`

```
                             struct Curl_creader *reader,
                             char *buf, size_t blen,
                             size_t *pn...
```

[↑ Back to docs](mime_c_docs.md)

### `block`

```
 *
 * For fixed files, find out the size of the EOF block and adjust.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `bool`

```
static size_t mime_subparts_read(char *buffer, size_t size, size_t nitems,
                                 void *instream, bool *hasread);

```

[↑ Back to docs](mime_c_docs.md)

### `boundary`

```
      mimesetstate(&mime->state, MIMESTATE_BOUNDARY1, mime->firstpart);
      /* The first boundary always follows the header termination empty line,
...
```

[↑ Back to docs](mime_c_docs.md)

### `boundarysize`

```
  curl_off_t size;
  curl_off_t boundarysize;
  curl_mimepart *part;
```

[↑ Back to docs](mime_c_docs.md)

### `break`

```
    return VmsRealFileSize(name, stat_buf);
    break;
  default:
```

[↑ Back to docs](mime_c_docs.md)

### `buf`

```
#include "strcase.h"
#include "dynbuf.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](mime_c_docs.md)

### `bufbeg`

```
  p->pos = 0;
  p->bufbeg = 0;
  p->bufend = 0;
```

[↑ Back to docs](mime_c_docs.md)

### `bufend`

```
  p->bufbeg = 0;
  p->bufend = 0;
}
```

[↑ Back to docs](mime_c_docs.md)

### `buffer`

```

static size_t mime_subparts_read(char *buffer, size_t size, size_t nitems,
                                 void *instream, bool *hasread);
```

[↑ Back to docs](mime_c_docs.md)

### `buffered`

```

  /* If at eof, we have to flush the buffered data. */
  if(ateof) {
```

[↑ Back to docs](mime_c_docs.md)

### `bufsize`

```
static size_t readback_bytes(struct mime_state *state,
                             char *buffer, size_t bufsize,
                             const c...
```

[↑ Back to docs](mime_c_docs.md)

### `build`

```
/*
 * Mime build functions.
 */
```

[↑ Back to docs](mime_c_docs.md)

### `bullet`

```
     For field names and filenames for file fields, the result of the
     encoding in the previous bullet point must be escaped by replacing
     any...
```

[↑ Back to docs](mime_c_docs.md)

### `bunch`

```
     * one read callback (probably because a content encoder is not able to
     * deliver a new bunch for the few data accumulated so far), force ano...
```

[↑ Back to docs](mime_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mime_c_docs.md)

### `byte`

```
     encoding in the previous bullet point must be escaped by replacing
     any 0x0A (LF) bytes with the byte sequence `%0A`, 0x0D (CR) with `%0D`
  ...
```

[↑ Back to docs](mime_c_docs.md)

### `bytes`

```
     encoding in the previous bullet point must be escaped by replacing
     any 0x0A (LF) bytes with the byte sequence `%0A`, 0x0D (CR) with `%0D`
  ...
```

[↑ Back to docs](mime_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mime_c_docs.md)

### `CRLF`

```
    if(st->pos > MAX_ENCODED_LINE_LENGTH - 4) {
      /* Yes, we need 2 characters for CRLF. */
      if(size < 2) {
```

[↑ Back to docs](mime_c_docs.md)

### `CRLFs`

```

  /* Effective character count must include CRLFs. */
  return size + 2 * ((size - 1) / MAX_ENCODED_LINE_LENGTH);
```

[↑ Back to docs](mime_c_docs.md)

### `CURL`

```

#if !defined(CURL_DISABLE_MIME) && (!defined(CURL_DISABLE_HTTP) ||      \
                                    !defined(CURL_DISABLE_SMTP) ||      \
```

[↑ Back to docs](mime_c_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```
    ctx->errored = TRUE;
    ctx->error_result = CURLE_ABORTED_BY_CALLBACK;
    return CURLE_ABORTED_BY_CALLBACK;
```

[↑ Back to docs](mime_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
    DEBUGF(infof(data, "invalid MIMEKIND* attempt"));
    res = CURLE_BAD_FUNCTION_ARGUMENT;  /* Internal error? */
    break;
```

[↑ Back to docs](mime_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
  (void) name;
  return CURLE_NOT_BUILT_IN;
}
```

[↑ Back to docs](mime_c_docs.md)

### `CURLE_OK`

```
  const curl_mimepart *s;
  CURLcode res = CURLE_OK;

```

[↑ Back to docs](mime_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    mime = curl_mime_init(data);
    res = mime? curl_mime_subparts(dst, mime): CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](mime_c_docs.md)

### `CURLE_PARTIAL_FILE`

```
        failf(data, "Mime post already completely uploaded");
        return CURLE_PARTIAL_FILE;
      }
```

[↑ Back to docs](mime_c_docs.md)

### `CURLE_READ_ERROR`

```
    /* Do not abort duplication if file is not readable. */
    if(res == CURLE_READ_ERROR)
      res = CURLE_OK;
```

[↑ Back to docs](mime_c_docs.md)

### `CURLE_SEND_FAIL_REWIND`

```
  return mime_part_rewind(part) == CURL_SEEKFUNC_OK?
         CURLE_OK: CURLE_SEND_FAIL_REWIND;
}
```

[↑ Back to docs](mime_c_docs.md)

### `CURL_CR_CLIENT`

```

  result = Curl_creader_create(&r, data, &cr_mime, CURL_CR_CLIENT);
  if(result)
```

[↑ Back to docs](mime_c_docs.md)

### `CURL_DISABLE_HTTP`

```

#if !defined(CURL_DISABLE_MIME) && (!defined(CURL_DISABLE_HTTP) ||      \
                                    !defined(CURL_DISABLE_SMTP) ||      \
```

[↑ Back to docs](mime_c_docs.md)

### `CURL_DISABLE_IMAP`

```
                                    !defined(CURL_DISABLE_SMTP) ||      \
                                    !defined(CURL_DISABLE_IMAP))

```

[↑ Back to docs](mime_c_docs.md)

### `CURL_DISABLE_MIME`

```

#if !defined(CURL_DISABLE_MIME) && (!defined(CURL_DISABLE_HTTP) ||      \
                                    !defined(CURL_DISABLE_SMTP) ||      \
```

[↑ Back to docs](mime_c_docs.md)

### `CURL_DISABLE_SMTP`

```
#if !defined(CURL_DISABLE_MIME) && (!defined(CURL_DISABLE_HTTP) ||      \
                                    !defined(CURL_DISABLE_SMTP) ||      \
  ...
```

[↑ Back to docs](mime_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
      failf(data, "client mime read EOF fail, "
            "only %"CURL_FORMAT_CURL_OFF_T"/%"CURL_FORMAT_CURL_OFF_T
            " of needed bytes rea...
```

[↑ Back to docs](mime_c_docs.md)

### `CURL_MAX_INPUT_LENGTH`

```

  Curl_dyn_init(&db, CURL_MAX_INPUT_LENGTH);

```

[↑ Back to docs](mime_c_docs.md)

### `CURL_READFUNC_ABORT`

```
  case 0:
  case CURL_READFUNC_ABORT:
  case CURL_READFUNC_PAUSE:
```

[↑ Back to docs](mime_c_docs.md)

### `CURL_READFUNC_PAUSE`

```
  case CURL_READFUNC_ABORT:
  case CURL_READFUNC_PAUSE:
  case READ_ERROR:
```

[↑ Back to docs](mime_c_docs.md)

### `CURL_SEEKFUNC_CANTSEEK`

```
  return fseek(part->fp, (long) offset, whence)?
               CURL_SEEKFUNC_CANTSEEK: CURL_SEEKFUNC_OK;
}
```

[↑ Back to docs](mime_c_docs.md)

### `CURL_SEEKFUNC_FAIL`

```
  if(offset < 0 || offset > part->datasize)
    return CURL_SEEKFUNC_FAIL;

```

[↑ Back to docs](mime_c_docs.md)

### `CURL_SEEKFUNC_OK`

```
  part->state.offset = offset;
  return CURL_SEEKFUNC_OK;
}
```

[↑ Back to docs](mime_c_docs.md)

### `CURL_ZERO_TERMINATED`

```
  if(ptr) {
    if(datasize == CURL_ZERO_TERMINATED)
      datasize = strlen(ptr);
```

[↑ Back to docs](mime_c_docs.md)

### `CURLcode`

```
{
  CURLcode result;
  struct dynbuf db;
```

[↑ Back to docs](mime_c_docs.md)

### `C_STMCR`

```
  case FAB$C_VFC:
  case FAB$C_STMCR:
    return fopen(file, FOPEN_READTEXT); /* VMS */
```

[↑ Back to docs](mime_c_docs.md)

### `C_VAR`

```
  switch(stat_buf->st_fab_rfm) {
  case FAB$C_VAR:
  case FAB$C_VFC:
```

[↑ Back to docs](mime_c_docs.md)

### `C_VFC`

```
  case FAB$C_VAR:
  case FAB$C_VFC:
    return VmsRealFileSize(name, stat_buf);
```

[↑ Back to docs](mime_c_docs.md)

### `Can`

```
 * is assumed to be ascii-compatible, even on non-ascii platforms. */
#define QP_OK           1       /* Can be represented by itself. */
#define QP_S...
```

[↑ Back to docs](mime_c_docs.md)

### `Cannot`

```
      /*
       * Cannot be processed as other kinds since read function requires
       * an additional parameter and is highly recursive.
```

[↑ Back to docs](mime_c_docs.md)

### `Carriage`

```
#define QP_SP           2       /* Space or tab. */
#define QP_CR           3       /* Carriage return. */
#define QP_LF           4       /* Line-fee...
```

[↑ Back to docs](mime_c_docs.md)

### `Character`

```
      break;
    default:            /* Character must be escaped. */
      buf[0] = '\x3D';    /* '=' */
```

[↑ Back to docs](mime_c_docs.md)

### `Check`

```

/* Check if header matches. */
static char *match_header(struct curl_slist *hdr, const char *lbl, size_t len)
```

[↑ Back to docs](mime_c_docs.md)

### `Compute`

```

  /* Compute base64 character count. */
  size = 4 * (1 + (size - 1) / 3);
```

[↑ Back to docs](mime_c_docs.md)

### `Content`

```
      }
      if(match_header(hdr, "Content-Type", 12)) {
        mimesetstate(&part->state, MIMESTATE_USERHEADERS, hdr->next);
```

[↑ Back to docs](mime_c_docs.md)

### `ContentType`

```
   */
  struct ContentType {
    const char *extension;
```

[↑ Back to docs](mime_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `Could`

```
           CURL_READFUNC_ABORT return code still aborts */
        failf(data, "Could only read %" CURL_FORMAT_CURL_OFF_T
              " bytes from t...
```

[↑ Back to docs](mime_c_docs.md)

### `Create`

```

/* Create a mime handle. */
curl_mime *curl_mime_init(struct Curl_easy *easy)
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_basename`

```
*/
static char *Curl_basename(char *path)
{
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_creader`

```
struct cr_mime_ctx {
  struct Curl_creader super;
  curl_mimepart *part;
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_creader_create`

```

  result = Curl_creader_create(&r, data, &cr_mime, CURL_CR_CLIENT);
  if(result)
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_creader_def_close`

```
  cr_mime_read,
  Curl_creader_def_close,
  cr_mime_needs_rewind,
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_creader_def_done`

```
  cr_mime_is_paused,
  Curl_creader_def_done,
  sizeof(struct cr_mime_ctx)
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_creader_free`

```
  if(result) {
    Curl_creader_free(data, r);
    return result;
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_creader_set`

```

CURLcode Curl_creader_set_mime(struct Curl_easy *data, curl_mimepart *part)
{
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_creader_set_mime`

```

CURLcode Curl_creader_set_mime(struct Curl_easy *data, curl_mimepart *part)
{
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_crtype`

```

static const struct Curl_crtype cr_mime = {
  "cr-mime",
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_dyn_add`

```

  for(result = Curl_dyn_addn(&db, STRCONST("")); !result && *src; src++) {
    for(p = table; *p && **p != *src; p++)
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_dyn_addn`

```

  for(result = Curl_dyn_addn(&db, STRCONST("")); !result && *src; src++) {
    for(p = table; *p && **p != *src; p++)
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_dyn_init`

```

  Curl_dyn_init(&db, CURL_MAX_INPUT_LENGTH);

```

[↑ Back to docs](mime_c_docs.md)

### `Curl_dyn_ptr`

```

  return Curl_dyn_ptr(&db);
}
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_easy`

```
/* Escape header string into allocated memory. */
static char *escape_string(struct Curl_easy *data,
                           const char *src, enum ...
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_memdup0`

```

    part->data = Curl_memdup0(ptr, datasize);
    if(!part->data)
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_mime_add_header`

```
/* VARARGS2 */
CURLcode Curl_mime_add_header(struct curl_slist **slp, const char *fmt, ...)
{
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_mime_cleanpart`

```

void Curl_mime_cleanpart(curl_mimepart *part)
{
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_mime_contenttype`

```

const char *Curl_mime_contenttype(const char *filename)
{
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_mime_duppart`

```

CURLcode Curl_mime_duppart(struct Curl_easy *data,
                           curl_mimepart *dst, const curl_mimepart *src)
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_mime_initpart`

```
    Curl_safefree(part->filename);
    Curl_mime_initpart(part);
  }
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_mime_prepare_headers`

```

CURLcode Curl_mime_prepare_headers(struct Curl_easy *data,
                                   curl_mimepart *part,
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_mime_read`

```
/* Argument is the dummy top part. */
size_t Curl_mime_read(char *buffer, size_t size, size_t nitems, void *instream)
{
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_mime_set_subparts`

```
/* Set mime part content from subparts. */
CURLcode Curl_mime_set_subparts(curl_mimepart *part,
                                curl_mime *subparts, i...
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_rand_alnum`

```
    memset(mime->boundary, '-', MIME_BOUNDARY_DASHES);
    if(Curl_rand_alnum(easy,
                       (unsigned char *) &mime->boundary[MIME_BOUN...
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_safefree`

```
{
  Curl_safefree(((curl_mimepart *) ptr)->data);
}
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_slist_append_nodup`

```
  if(s) {
    hdr = Curl_slist_append_nodup(*slp, s);
    if(hdr)
```

[↑ Back to docs](mime_c_docs.md)

### `Curl_slist_duplicate`

```
  if(!res && src->userheaders) {
    struct curl_slist *hdrs = Curl_slist_duplicate(src->userheaders);

```

[↑ Back to docs](mime_c_docs.md)

### `call`

```
 *  VmsSpecialSize checks to see if the stat st_size can be trusted and
 *  if not to call a routine to get the correct size.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `callback`

```

/* In-memory data callbacks. */
/* Argument is a pointer to the mime part. */
```

[↑ Back to docs](mime_c_docs.md)

### `callbacks`

```

/* In-memory data callbacks. */
/* Argument is a pointer to the mime part. */
```

[↑ Back to docs](mime_c_docs.md)

### `called`

```
  table = formtable;
  /* data can be NULL when this function is called indirectly from
     curl_formget(). */
```

[↑ Back to docs](mime_c_docs.md)

### `caller`

```

  /* Issue content-disposition header only if not already set by caller. */
  if(!search_header(part->userheaders, STRCONST("Content-Disposition"))) ...
```

[↑ Back to docs](mime_c_docs.md)

### `calling`

```
        /* As a side effect, set the filename to the current file's base name.
           It is possible to withdraw this by explicitly calling
      ...
```

[↑ Back to docs](mime_c_docs.md)

### `can`

```
 *
 * We cannot rely on ctype functions since quoted-printable input data
 * is assumed to be ascii-compatible, even on non-ascii platforms. */
```

[↑ Back to docs](mime_c_docs.md)

### `cannot`

```
 *
 * We cannot rely on ctype functions since quoted-printable input data
 * is assumed to be ascii-compatible, even on non-ascii platforms. */
```

[↑ Back to docs](mime_c_docs.md)

### `case`

```
#include "slist.h"
#include "strcase.h"
#include "dynbuf.h"
```

[↑ Back to docs](mime_c_docs.md)

### `char`

```

static size_t mime_subparts_read(char *buffer, size_t size, size_t nitems,
                                 void *instream, bool *hasread);
```

[↑ Back to docs](mime_c_docs.md)

### `character`

```

/* Quoted-printable character class table.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `characters`

```
  return a pointer to the final component of the pathname, deleting any
  trailing '/' characters.

```

[↑ Back to docs](mime_c_docs.md)

### `check`

```
 *
 *  VmsSpecialSize checks to see if the stat st_size can be trusted and
 *  if not to call a routine to get the correct size.
```

[↑ Back to docs](mime_c_docs.md)

### `checks`

```
 *
 *  VmsSpecialSize checks to see if the stat st_size can be trusted and
 *  if not to call a routine to get the correct size.
```

[↑ Back to docs](mime_c_docs.md)

### `class`

```

/* Quoted-printable character class table.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `cleanup_encoder_state`

```
/* Initialize data encoder state. */
static void cleanup_encoder_state(struct mime_encoder_state *p)
{
```

[↑ Back to docs](mime_c_docs.md)

### `cleanup_part_content`

```
/* Release part content. */
static void cleanup_part_content(curl_mimepart *part)
{
```

[↑ Back to docs](mime_c_docs.md)

### `client`

```

/* Real client reader to installed client callbacks. */
static CURLcode cr_mime_read(struct Curl_easy *data,
```

[↑ Back to docs](mime_c_docs.md)

### `cloned`

```
  case MIMEKIND_MULTIPART:
    /* No one knows about the cloned subparts, thus always attach ownership
       to the part. */
```

[↑ Back to docs](mime_c_docs.md)

### `code`

```

/* Encoders. */
static size_t encoder_nop_read(char *buffer, size_t size, bool ateof,
```

[↑ Back to docs](mime_c_docs.md)

### `codes`

```
  /* On all platforms, input is supposed to be ASCII compatible: for this
     reason, we use hexadecimal ASCII codes in this function rather than
   ...
```

[↑ Back to docs](mime_c_docs.md)

### `command`

```
 * For upload to work as expected on VMS, different optional
 * parameters must be added to the fopen command based on
 * record format of the file.
```

[↑ Back to docs](mime_c_docs.md)

### `compatible`

```
 * We cannot rely on ctype functions since quoted-printable input data
 * is assumed to be ascii-compatible, even on non-ascii platforms. */
#define Q...
```

[↑ Back to docs](mime_c_docs.md)

### `compiled`

```

/* Mime not compiled in: define stubs for externally-referenced functions. */
curl_mime *curl_mime_init(CURL *easy)
```

[↑ Back to docs](mime_c_docs.md)

### `completely`

```
      if(ctx->total_len <= 0) {
        failf(data, "Mime post already completely uploaded");
        return CURLE_PARTIAL_FILE;
```

[↑ Back to docs](mime_c_docs.md)

### `component`

```
  The basename() function shall take the pathname pointed to by path and
  return a pointer to the final component of the pathname, deleting any
  tra...
```

[↑ Back to docs](mime_c_docs.md)

### `compute`

```

/* Get/compute multipart size. */
static curl_off_t multipart_size(curl_mime *mime)
```

[↑ Back to docs](mime_c_docs.md)

### `consists`

```

  If the string pointed to by path consists entirely of the '/' character,
  basename() shall return a pointer to the string "/". If the string point...
```

[↑ Back to docs](mime_c_docs.md)

### `const`

```

static const struct mime_encoder encoders[] = {
  {"binary", encoder_nop_read, encoder_nop_size},
```

[↑ Back to docs](mime_c_docs.md)

### `constants`

```
     reason, we use hexadecimal ASCII codes in this function rather than
     character constants that can be interpreted as non-ascii on some
     pl...
```

[↑ Back to docs](mime_c_docs.md)

### `consumed`

```
    size_t len = 1;
    size_t consumed = 1;
    int i = st->buf[st->bufbeg];
```

[↑ Back to docs](mime_c_docs.md)

### `content`

```
 *
 * For all others, have to read the entire file in, discarding the contents.
 * Most posted text files will be small, and binary files like zlib ar...
```

[↑ Back to docs](mime_c_docs.md)

### `content_type_match`

```

static bool content_type_match(const char *contenttype,
                               const char *target, size_t len)
```

[↑ Back to docs](mime_c_docs.md)

### `contents`

```
 *
 * For all others, have to read the entire file in, discarding the contents.
 * Most posted text files will be small, and binary files like zlib ar...
```

[↑ Back to docs](mime_c_docs.md)

### `contenttype`

```

const char *Curl_mime_contenttype(const char *filename)
{
```

[↑ Back to docs](mime_c_docs.md)

### `continue`

```
        bufsize -= sz;
        continue;
      }
```

[↑ Back to docs](mime_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mime_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `correct`

```
 *  VmsSpecialSize checks to see if the stat st_size can be trusted and
 *  if not to call a routine to get the correct size.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `count`

```
  char buffer[8192];
  curl_off_t count;
  int ret_stat;
```

[↑ Back to docs](mime_c_docs.md)

### `counters`

```

    /* Bump buffer and counters according to read size. */
    cursize += sz;
```

[↑ Back to docs](mime_c_docs.md)

### `cr_mime`

```

struct cr_mime_ctx {
  struct Curl_creader super;
```

[↑ Back to docs](mime_c_docs.md)

### `cr_mime_ctx`

```

struct cr_mime_ctx {
  struct Curl_creader super;
```

[↑ Back to docs](mime_c_docs.md)

### `cr_mime_init`

```

static CURLcode cr_mime_init(struct Curl_easy *data,
                             struct Curl_creader *reader)
```

[↑ Back to docs](mime_c_docs.md)

### `cr_mime_is_paused`

```

static bool cr_mime_is_paused(struct Curl_easy *data,
                              struct Curl_creader *reader)
```

[↑ Back to docs](mime_c_docs.md)

### `cr_mime_needs_rewind`

```

static bool cr_mime_needs_rewind(struct Curl_easy *data,
                                 struct Curl_creader *reader)
```

[↑ Back to docs](mime_c_docs.md)

### `cr_mime_read`

```
/* Real client reader to installed client callbacks. */
static CURLcode cr_mime_read(struct Curl_easy *data,
                             struct Curl_...
```

[↑ Back to docs](mime_c_docs.md)

### `cr_mime_resume_from`

```

static CURLcode cr_mime_resume_from(struct Curl_easy *data,
                                    struct Curl_creader *reader,
```

[↑ Back to docs](mime_c_docs.md)

### `cr_mime_rewind`

```

static CURLcode cr_mime_rewind(struct Curl_easy *data,
                               struct Curl_creader *reader)
```

[↑ Back to docs](mime_c_docs.md)

### `cr_mime_total_length`

```

static curl_off_t cr_mime_total_length(struct Curl_easy *data,
                                       struct Curl_creader *reader)
```

[↑ Back to docs](mime_c_docs.md)

### `cr_mime_unpause`

```

static CURLcode cr_mime_unpause(struct Curl_easy *data,
                                struct Curl_creader *reader)
```

[↑ Back to docs](mime_c_docs.md)

### `cte`

```

/* Quoted-printable character class table.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `ctts`

```
  };
  static const struct ContentType ctts[] = {
    {".gif",  "image/gif"},
```

[↑ Back to docs](mime_c_docs.md)

### `ctx`

```
  default:
    return fopen(file, FOPEN_READTEXT, "rfm=stmlf", "ctx=stm");
  }
```

[↑ Back to docs](mime_c_docs.md)

### `ctype`

```
 *
 * We cannot rely on ctype functions since quoted-printable input data
 * is assumed to be ascii-compatible, even on non-ascii platforms. */
```

[↑ Back to docs](mime_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `curl_formget`

```
  /* data can be NULL when this function is called indirectly from
     curl_formget(). */
  if(strategy == MIMESTRATEGY_MAIL || (data && (data->set.m...
```

[↑ Back to docs](mime_c_docs.md)

### `curl_free_callback`

```
                           curl_seek_callback seekfunc,
                           curl_free_callback freefunc, void *arg)
{
```

[↑ Back to docs](mime_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](mime_c_docs.md)

### `curl_mime`

```
static size_t encoder_nop_read(char *buffer, size_t size, bool ateof,
                                curl_mimepart *part);
static curl_off_t encoder_...
```

[↑ Back to docs](mime_c_docs.md)

### `curl_mime_addpart`

```
    for(s = ((curl_mime *) src->arg)->firstpart; !res && s; s = s->nextpart) {
      d = curl_mime_addpart(mime);
      res = d? Curl_mime_duppart(dat...
```

[↑ Back to docs](mime_c_docs.md)

### `curl_mime_data`

```
  case MIMEKIND_DATA:
    res = curl_mime_data(dst, src->data, (size_t) src->datasize);
    break;
```

[↑ Back to docs](mime_c_docs.md)

### `curl_mime_data_cb`

```
  case MIMEKIND_CALLBACK:
    res = curl_mime_data_cb(dst, src->datasize, src->readfunc,
                            src->seekfunc, src->freefunc, src...
```

[↑ Back to docs](mime_c_docs.md)

### `curl_mime_encoder`

```
/* Set mime data transfer encoder. */
CURLcode curl_mime_encoder(curl_mimepart *part, const char *encoding)
{
```

[↑ Back to docs](mime_c_docs.md)

### `curl_mime_filedata`

```
  case MIMEKIND_FILE:
    res = curl_mime_filedata(dst, src->data);
    /* Do not abort duplication if file is not readable. */
```

[↑ Back to docs](mime_c_docs.md)

### `curl_mime_filename`

```
  if(!res)
    res = curl_mime_filename(dst, src->filename);

```

[↑ Back to docs](mime_c_docs.md)

### `curl_mime_free`

```
  }
  curl_mime_free(mime);
}
```

[↑ Back to docs](mime_c_docs.md)

### `curl_mime_headers`

```
         so always take ownership. */
      res = curl_mime_headers(dst, hdrs, TRUE);
      if(res)
```

[↑ Back to docs](mime_c_docs.md)

### `curl_mime_init`

```
       to the part. */
    mime = curl_mime_init(data);
    res = mime? curl_mime_subparts(dst, mime): CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](mime_c_docs.md)

### `curl_mime_name`

```
  if(!res)
    res = curl_mime_name(dst, src->name);
  if(!res)
```

[↑ Back to docs](mime_c_docs.md)

### `curl_mime_subparts`

```
    mime = curl_mime_init(data);
    res = mime? curl_mime_subparts(dst, mime): CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](mime_c_docs.md)

### `curl_mime_type`

```
    dst->encoder = src->encoder;
    res = curl_mime_type(dst, src->mimetype);
  }
```

[↑ Back to docs](mime_c_docs.md)

### `curl_mimepart`

```
static size_t encoder_nop_read(char *buffer, size_t size, bool ateof,
                                curl_mimepart *part);
static curl_off_t encoder_...
```

[↑ Back to docs](mime_c_docs.md)

### `curl_mvaprintf`

```
  va_start(ap, fmt);
  s = curl_mvaprintf(fmt, ap);
  va_end(ap);
```

[↑ Back to docs](mime_c_docs.md)

### `curl_off_t`

```
                                curl_mimepart *part);
static curl_off_t encoder_nop_size(curl_mimepart *part);
static size_t encoder_7bit_read(char *b...
```

[↑ Back to docs](mime_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](mime_c_docs.md)

### `curl_read_callback`

```
CURLcode curl_mime_data_cb(curl_mimepart *part, curl_off_t datasize,
                           curl_read_callback readfunc,
                         ...
```

[↑ Back to docs](mime_c_docs.md)

### `curl_seek_callback`

```
                           curl_read_callback readfunc,
                           curl_seek_callback seekfunc,
                           curl_free_c...
```

[↑ Back to docs](mime_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](mime_c_docs.md)

### `curl_slist`

```
/* Check if header matches. */
static char *match_header(struct curl_slist *hdr, const char *lbl, size_t len)
{
```

[↑ Back to docs](mime_c_docs.md)

### `curl_slist_free_all`

```
    cleanup_part_content(part);
    curl_slist_free_all(part->curlheaders);
    if(part->flags & MIME_USERHEADERS_OWNER)
```

[↑ Back to docs](mime_c_docs.md)

### `curl_strequal`

```
          disposition = DISPOSITION_DEFAULT;
    if(disposition && curl_strequal(disposition, "attachment") &&
     !part->name && !part->filename)
```

[↑ Back to docs](mime_c_docs.md)

### `curlheaders`

```
                     MIMESTATE_BODY: MIMESTATE_CURLHEADERS,
                   part->curlheaders);
      break;
```

[↑ Back to docs](mime_c_docs.md)

### `curlx_sotouz`

```
  curl_mimepart *part = (curl_mimepart *) instream;
  size_t sz = curlx_sotouz(part->datasize - part->state.offset);
  (void) size;   /* Always 1.*/
```

[↑ Back to docs](mime_c_docs.md)

### `current`

```
 *
 * Check if a CRLF or end of data is in input buffer at current position + n.
 * Return -1 if more data needed, 1 if CRLF or end of data, else 0.
```

[↑ Back to docs](mime_c_docs.md)

### `cursize`

```
  struct mime_encoder_state *st = &part->encstate;
  size_t cursize = st->bufend - st->bufbeg;

```

[↑ Back to docs](mime_c_docs.md)

### `customct`

```
  const char *boundary = NULL;
  char *customct;
  const char *cte = NULL;
```

[↑ Back to docs](mime_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(dst);

```

[↑ Back to docs](mime_c_docs.md)

### `DEBUGF`

```
  default:  /* Invalid kind: should not occur. */
    DEBUGF(infof(data, "invalid MIMEKIND* attempt"));
    res = CURLE_BAD_FUNCTION_ARGUMENT;  /* Int...
```

[↑ Back to docs](mime_c_docs.md)

### `DISPOSITION_DEFAULT`

```
        (contenttype && !strncasecompare(contenttype, "multipart/", 10)))
          disposition = DISPOSITION_DEFAULT;
    if(disposition && curl_stre...
```

[↑ Back to docs](mime_c_docs.md)

### `DVD`

```
 * Most posted text files will be small, and binary files like zlib archives
 * and CD/DVD images should be either a STREAM_LF format or a fixed forma...
```

[↑ Back to docs](mime_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `Defaults`

```
  part->freefunc = NULL;
  part->arg = (void *) part;          /* Defaults to part itself. */
  part->data = NULL;
```

[↑ Back to docs](mime_c_docs.md)

### `Determining`

```
{
  /* Determining the size can only be done by reading the data: unless the
     data size is 0, we return it as unknown (-1). */
```

[↑ Back to docs](mime_c_docs.md)

### `Disposition`

```
  /* Issue content-disposition header only if not already set by caller. */
  if(!search_header(part->userheaders, STRCONST("Content-Disposition"))) {...
```

[↑ Back to docs](mime_c_docs.md)

### `Dummy`

```

/* Dummy encoder. This is used for 8bit and binary content encodings. */
static size_t encoder_nop_read(char *buffer, size_t size, bool ateof,
```

[↑ Back to docs](mime_c_docs.md)

### `Duplicate`

```

  /* Duplicate content. */
  switch(src->kind) {
```

[↑ Back to docs](mime_c_docs.md)

### `dangling`

```
    mime->parent->freefunc = NULL;  /* Be sure we will not be called again. */
    cleanup_part_content(mime->parent);  /* Avoid dangling pointer in p...
```

[↑ Back to docs](mime_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `data`

```
#include "warnless.h"
#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](mime_c_docs.md)

### `datasize`

```
{
  return part->datasize;
}
```

[↑ Back to docs](mime_c_docs.md)

### `decrease`

```

    /* now, decrease the size of the read */
    if(ctx->total_len > 0) {
```

[↑ Back to docs](mime_c_docs.md)

### `default`

```
    break;
  default:
    return stat_buf->st_size;
```

[↑ Back to docs](mime_c_docs.md)

### `define`

```

#if !defined(CURL_DISABLE_MIME) && (!defined(CURL_DISABLE_HTTP) ||      \
                                    !defined(CURL_DISABLE_SMTP) ||      \
```

[↑ Back to docs](mime_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_MIME) && (!defined(CURL_DISABLE_HTTP) ||      \
                                    !defined(CURL_DISABLE_SMTP) ||      \
```

[↑ Back to docs](mime_c_docs.md)

### `delete`

```

/* Recursively delete a mime handle and its parts. */
void curl_mime_free(curl_mime *mime)
```

[↑ Back to docs](mime_c_docs.md)

### `deleting`

```
  The basename() function shall take the pathname pointed to by path and
  return a pointer to the final component of the pathname, deleting any
  tra...
```

[↑ Back to docs](mime_c_docs.md)

### `deliver`

```
     * one read callback (probably because a content encoder is not able to
     * deliver a new bunch for the few data accumulated so far), force ano...
```

[↑ Back to docs](mime_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mime_c_docs.md)

### `descriptors`

```
        mimesetstate(&part->state, MIMESTATE_END, NULL);
        /* Try sparing open file descriptors. */
        if(part->kind == MIMEKIND_FILE && pa...
```

[↑ Back to docs](mime_c_docs.md)

### `details`

```
{
  /* Ignore all the details above for now and make a quick and simple
     implementation here */
```

[↑ Back to docs](mime_c_docs.md)

### `determine`

```

  /* If we can determine we are at end of part data, spare a read. */
  if(part->datasize != (curl_off_t) -1 &&
```

[↑ Back to docs](mime_c_docs.md)

### `different`

```
 *
 * For upload to work as expected on VMS, different optional
 * parameters must be added to the fopen command based on
```

[↑ Back to docs](mime_c_docs.md)

### `disabled`

```

#endif /* if disabled */

```

[↑ Back to docs](mime_c_docs.md)

### `discarding`

```
 *
 * For all others, have to read the entire file in, discarding the contents.
 * Most posted text files will be small, and binary files like zlib ar...
```

[↑ Back to docs](mime_c_docs.md)

### `disposition`

```
                                   const char *contenttype,
                                   const char *disposition,
                              ...
```

[↑ Back to docs](mime_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mime_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mime_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mime_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `does`

```
/*
 * get_vms_file_size does what it takes to get the real size of the file
 *
```

[↑ Back to docs](mime_c_docs.md)

### `done`

```
{
  /* Determining the size can only be done by reading the data: unless the
     data size is 0, we return it as unknown (-1). */
```

[↑ Back to docs](mime_c_docs.md)

### `dst`

```

  switch(part->lastreadstatus) {
  case 0:
```

[↑ Back to docs](mime_c_docs.md)

### `dummy`

```
/* Readback from top mime. */
/* Argument is the dummy top part. */
size_t Curl_mime_read(char *buffer, size_t size, size_t nitems, void *instream)
```

[↑ Back to docs](mime_c_docs.md)

### `duplicate`

```
  char *base;
  filename = strdup(fullfile); /* duplicate since basename() may ruin the
                                  buffer it works on */
```

[↑ Back to docs](mime_c_docs.md)

### `duplication`

```
    res = curl_mime_filedata(dst, src->data);
    /* Do not abort duplication if file is not readable. */
    if(res == CURLE_READ_ERROR)
```

[↑ Back to docs](mime_c_docs.md)

### `dynbuf`

```
#include "strcase.h"
#include "dynbuf.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](mime_c_docs.md)


## E

### `EOF`

```
 *
 * For fixed files, find out the size of the EOF block and adjust.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `Edition`

```
  (Quote from The Open Group Base Specifications Issue 6 IEEE Std 1003.1, 2004
  Edition)

```

[↑ Back to docs](mime_c_docs.md)

### `Effective`

```

  /* Effective character count must include CRLFs. */
  return size + 2 * ((size - 1) / MAX_ENCODED_LINE_LENGTH);
```

[↑ Back to docs](mime_c_docs.md)

### `Else`

```
      /* If followed by a line-feed, output the CRLF pair.
         Else escape it. */
      switch(qp_lookahead_eol(st, ateof, 0)) {
```

[↑ Back to docs](mime_c_docs.md)

### `Encode`

```

/* Encoders. */
static size_t encoder_nop_read(char *buffer, size_t size, bool ateof,
```

[↑ Back to docs](mime_c_docs.md)

### `Encoders`

```

/* Encoders. */
static size_t encoder_nop_read(char *buffer, size_t size, bool ateof,
```

[↑ Back to docs](mime_c_docs.md)

### `Encoding`

```

  /* Content-Transfer-Encoding header. */
  if(!search_header(part->userheaders,
```

[↑ Back to docs](mime_c_docs.md)

### `Escape`

```

/* Escape header string into allocated memory. */
static char *escape_string(struct Curl_easy *data,
```

[↑ Back to docs](mime_c_docs.md)

### `easy`

```
/* Escape header string into allocated memory. */
static char *escape_string(struct Curl_easy *data,
                           const char *src, enum ...
```

[↑ Back to docs](mime_c_docs.md)

### `effect`

```

        /* As a side effect, set the filename to the current file's base name.
           It is possible to withdraw this by explicitly calling
```

[↑ Back to docs](mime_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `else`

```

#else

```

[↑ Back to docs](mime_c_docs.md)

### `empty`

```

  If path is a null pointer or points to an empty string, basename() shall
  return a pointer to the string ".".
```

[↑ Back to docs](mime_c_docs.md)

### `encode`

```
/* Encoders. */
static size_t encoder_nop_read(char *buffer, size_t size, bool ateof,
                                curl_mimepart *part);
```

[↑ Back to docs](mime_c_docs.md)

### `encoded`

```

    /* Be sure the encoded character fits within maximum line length. */
    if(buf[len - 1] != '\x0A') {    /* '\n' */
```

[↑ Back to docs](mime_c_docs.md)

### `encodefunc`

```
      /* Encode buffered data. */
      sz = part->encoder->encodefunc(buffer, bufsize, ateof, part);
      switch(sz) {
```

[↑ Back to docs](mime_c_docs.md)

### `encoder`

```
/* Encoders. */
static size_t encoder_nop_read(char *buffer, size_t size, bool ateof,
                                curl_mimepart *part);
```

[↑ Back to docs](mime_c_docs.md)

### `encoder_7bit_read`

```
static curl_off_t encoder_nop_size(curl_mimepart *part);
static size_t encoder_7bit_read(char *buffer, size_t size, bool ateof,
                      ...
```

[↑ Back to docs](mime_c_docs.md)

### `encoder_base64_read`

```
                                curl_mimepart *part);
static size_t encoder_base64_read(char *buffer, size_t size, bool ateof,
                       ...
```

[↑ Back to docs](mime_c_docs.md)

### `encoder_base64_size`

```
                                curl_mimepart *part);
static curl_off_t encoder_base64_size(curl_mimepart *part);
static size_t encoder_qp_read(char *...
```

[↑ Back to docs](mime_c_docs.md)

### `encoder_nop_read`

```
/* Encoders. */
static size_t encoder_nop_read(char *buffer, size_t size, bool ateof,
                                curl_mimepart *part);
```

[↑ Back to docs](mime_c_docs.md)

### `encoder_nop_size`

```
                                curl_mimepart *part);
static curl_off_t encoder_nop_size(curl_mimepart *part);
static size_t encoder_7bit_read(char *b...
```

[↑ Back to docs](mime_c_docs.md)

### `encoder_qp_read`

```
static curl_off_t encoder_base64_size(curl_mimepart *part);
static size_t encoder_qp_read(char *buffer, size_t size, bool ateof,
                     ...
```

[↑ Back to docs](mime_c_docs.md)

### `encoder_qp_size`

```
                              curl_mimepart *part);
static curl_off_t encoder_qp_size(curl_mimepart *part);
static curl_off_t mime_size(curl_mimepart ...
```

[↑ Back to docs](mime_c_docs.md)

### `encoders`

```

static const struct mime_encoder encoders[] = {
  {"binary", encoder_nop_read, encoder_nop_size},
```

[↑ Back to docs](mime_c_docs.md)

### `encoding`

```

/* Base64 encoding table */
static const char base64enc[] =
```

[↑ Back to docs](mime_c_docs.md)

### `encodings`

```

/* Dummy encoder. This is used for 8bit and binary content encodings. */
static size_t encoder_nop_read(char *buffer, size_t size, bool ateof,
```

[↑ Back to docs](mime_c_docs.md)

### `encstate`

```
{
  struct mime_encoder_state *st = &part->encstate;
  size_t insize = st->bufend - st->bufbeg;
```

[↑ Back to docs](mime_c_docs.md)

### `end`

```
#include "urldata.h"
#include "sendf.h"
#include "strdup.h"
```

[↑ Back to docs](mime_c_docs.md)

### `endif`

```
#include <libgen.h>
#endif

```

[↑ Back to docs](mime_c_docs.md)

### `enough`

```

    /* Be sure there is enough space and input data for a base64 group. */
    if(size < 4) {
```

[↑ Back to docs](mime_c_docs.md)

### `entire`

```
 *
 * For all others, have to read the entire file in, discarding the contents.
 * Most posted text files will be small, and binary files like zlib ar...
```

[↑ Back to docs](mime_c_docs.md)

### `entirely`

```

  If the string pointed to by path consists entirely of the '/' character,
  basename() shall return a pointer to the string "/". If the string point...
```

[↑ Back to docs](mime_c_docs.md)

### `enum`

```
static void mimesetstate(struct mime_state *state,
                         enum mimestate tok, void *ptr)
{
```

[↑ Back to docs](mime_c_docs.md)

### `eof`

```
/* Encoders. */
static size_t encoder_nop_read(char *buffer, size_t size, bool ateof,
                                curl_mimepart *part);
```

[↑ Back to docs](mime_c_docs.md)

### `error`

```
        break;
      case -1:    /* For fseek() error. */
        res = CURL_SEEKFUNC_CANTSEEK;
```

[↑ Back to docs](mime_c_docs.md)

### `error_result`

```
  curl_off_t read_len;
  CURLcode error_result;
  BIT(seen_eos);
```

[↑ Back to docs](mime_c_docs.md)

### `errored`

```
  BIT(seen_eos);
  BIT(errored);
};
```

[↑ Back to docs](mime_c_docs.md)

### `escape`

```
/* Escape header string into allocated memory. */
static char *escape_string(struct Curl_easy *data,
                           const char *src, enum ...
```

[↑ Back to docs](mime_c_docs.md)

### `escape_string`

```
/* Escape header string into allocated memory. */
static char *escape_string(struct Curl_easy *data,
                           const char *src, enum ...
```

[↑ Back to docs](mime_c_docs.md)

### `escaped`

```
     For field names and filenames for file fields, the result of the
     encoding in the previous bullet point must be escaped by replacing
     any...
```

[↑ Back to docs](mime_c_docs.md)

### `escapes`

```
     and 0x22 (") with `%22`.
     The user agent must not perform any other escapes. */
  static const char * const formtable[] = {
```

[↑ Back to docs](mime_c_docs.md)

### `even`

```
 * We cannot rely on ctype functions since quoted-printable input data
 * is assumed to be ascii-compatible, even on non-ascii platforms. */
#define Q...
```

[↑ Back to docs](mime_c_docs.md)

### `exactly`

```
  basename() shall return a pointer to the string "/". If the string pointed
  to by path is exactly "//", it is implementation-defined whether '/' or...
```

[↑ Back to docs](mime_c_docs.md)

### `exit`

```
     * deliver a new bunch for the few data accumulated so far), force another
     * read until we get enough data or a special exit code.
     */
```

[↑ Back to docs](mime_c_docs.md)

### `expected`

```
 *
 * For upload to work as expected on VMS, different optional
 * parameters must be added to the fopen command based on
```

[↑ Back to docs](mime_c_docs.md)

### `explicitly`

```
        /* As a side effect, set the filename to the current file's base name.
           It is possible to withdraw this by explicitly calling
      ...
```

[↑ Back to docs](mime_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `extension`

```
   * If no content type was specified, we scan through a few well-known
   * extensions and pick the first we match!
   */
```

[↑ Back to docs](mime_c_docs.md)

### `extensions`

```
   * If no content type was specified, we scan through a few well-known
   * extensions and pick the first we match!
   */
```

[↑ Back to docs](mime_c_docs.md)

### `externally`

```

/* Mime not compiled in: define stubs for externally-referenced functions. */
curl_mime *curl_mime_init(CURL *easy)
```

[↑ Back to docs](mime_c_docs.md)


## F

### `FAB`

```
  switch(stat_buf->st_fab_rfm) {
  case FAB$C_VAR:
  case FAB$C_VFC:
```

[↑ Back to docs](mime_c_docs.md)

### `FALLTHROUGH`

```
        break;  /* At EOF. */
      FALLTHROUGH();
    default:
```

[↑ Back to docs](mime_c_docs.md)

### `FALSE`

```
  size_t sz;
  bool ateof = FALSE;

```

[↑ Back to docs](mime_c_docs.md)

### `FILE`

```
  int ret_stat;
  FILE * file;

```

[↑ Back to docs](mime_c_docs.md)

### `FILE_CONTENTTYPE_DEFAULT`

```
      if(!contenttype && part->filename)
        contenttype = FILE_CONTENTTYPE_DEFAULT;
      break;
```

[↑ Back to docs](mime_c_docs.md)

### `FOPEN_READTEXT`

```

  file = fopen(name, FOPEN_READTEXT); /* VMS */
  if(!file)
```

[↑ Back to docs](mime_c_docs.md)

### `Final`

```
  boundarysize = 4 + MIME_BOUNDARY_LEN + 2;
  size = boundarysize;  /* Final boundary - CRLF after headers. */

```

[↑ Back to docs](mime_c_docs.md)

### `For`

```
 *
 * For fixed files, find out the size of the EOF block and adjust.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `fabdef`

```

#include <fabdef.h>
/*
```

[↑ Back to docs](mime_c_docs.md)

### `fail`

```
                       MIME_RAND_BOUNDARY_CHARS + 1)) {
      /* failed to get random separator, bail out */
      free(mime);
```

[↑ Back to docs](mime_c_docs.md)

### `failed`

```
                       MIME_RAND_BOUNDARY_CHARS + 1)) {
      /* failed to get random separator, bail out */
      free(mime);
```

[↑ Back to docs](mime_c_docs.md)

### `failf`

```
    if((ctx->total_len >= 0) && (ctx->read_len < ctx->total_len)) {
      failf(data, "client mime read EOF fail, "
            "only %"CURL_FORMAT_CU...
```

[↑ Back to docs](mime_c_docs.md)

### `far`

```
     * one read callback (probably because a content encoder is not able to
     * deliver a new bunch for the few data accumulated so far), force ano...
```

[↑ Back to docs](mime_c_docs.md)

### `fclose`

```
  }
  fclose(file);

```

[↑ Back to docs](mime_c_docs.md)

### `feed`

```
#define QP_CR           3       /* Carriage return. */
#define QP_LF           4       /* Line-feed. */
static const unsigned char qp_class[] = {
```

[↑ Back to docs](mime_c_docs.md)

### `feof`

```
    case MIMEKIND_FILE:
      if(part->fp && feof(part->fp))
        break;  /* At EOF. */
```

[↑ Back to docs](mime_c_docs.md)

### `few`

```
     * one read callback (probably because a content encoder is not able to
     * deliver a new bunch for the few data accumulated so far), force ano...
```

[↑ Back to docs](mime_c_docs.md)

### `field`

```
  /* WHATWG HTML living standard 4.10.21.8 2 specifies:
     For field names and filenames for file fields, the result of the
     encoding in the pre...
```

[↑ Back to docs](mime_c_docs.md)

### `fields`

```
  /* WHATWG HTML living standard 4.10.21.8 2 specifies:
     For field names and filenames for file fields, the result of the
     encoding in the pre...
```

[↑ Back to docs](mime_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mime_c_docs.md)

### `filename`

```
  /* WHATWG HTML living standard 4.10.21.8 2 specifies:
     For field names and filenames for file fields, the result of the
     encoding in the pre...
```

[↑ Back to docs](mime_c_docs.md)

### `filenames`

```
  /* WHATWG HTML living standard 4.10.21.8 2 specifies:
     For field names and filenames for file fields, the result of the
     encoding in the pre...
```

[↑ Back to docs](mime_c_docs.md)

### `files`

```
#include "dynbuf.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](mime_c_docs.md)

### `filesize`

```
#ifndef __VMS
#define filesize(name, stat_data) (stat_data.st_size)
#define fopen_read fopen
```

[↑ Back to docs](mime_c_docs.md)

### `final`

```
  The basename() function shall take the pathname pointed to by path and
  return a pointer to the final component of the pathname, deleting any
  tra...
```

[↑ Back to docs](mime_c_docs.md)

### `find`

```
 *
 * For fixed files, find out the size of the EOF block and adjust.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `first`

```
  const char * const *p;
  /* replace first character by rest of string. */
  static const char * const mimetable[] = {
```

[↑ Back to docs](mime_c_docs.md)

### `firstpart`

```
    case MIMESTATE_BODY:
      mimesetstate(&mime->state, MIMESTATE_BOUNDARY1, mime->firstpart);
      /* The first boundary always follows the header...
```

[↑ Back to docs](mime_c_docs.md)

### `fits`

```

    /* Be sure the encoded character fits within maximum line length. */
    if(buf[len - 1] != '\x0A') {    /* '\n' */
```

[↑ Back to docs](mime_c_docs.md)

### `fixed`

```
 *
 * For fixed files, find out the size of the EOF block and adjust.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `flags`

```
      if(part->readfunc) {
        if(!(part->flags & MIME_FAST_READ)) {
          if(*hasread)
```

[↑ Back to docs](mime_c_docs.md)

### `flush`

```

  /* If at eof, we have to flush the buffered data. */
  if(ateof) {
```

[↑ Back to docs](mime_c_docs.md)

### `fmt`

```
/* VARARGS2 */
CURLcode Curl_mime_add_header(struct curl_slist **slp, const char *fmt, ...)
{
```

[↑ Back to docs](mime_c_docs.md)

### `followed`

```
    case QP_SP:          /* Space or tab. */
      /* Spacing must be escaped if followed by CRLF. */
      switch(qp_lookahead_eol(st, ateof, 1)) {
```

[↑ Back to docs](mime_c_docs.md)

### `follows`

```
      mimesetstate(&mime->state, MIMESTATE_BOUNDARY1, mime->firstpart);
      /* The first boundary always follows the header termination empty line,
...
```

[↑ Back to docs](mime_c_docs.md)

### `fopen`

```
#define filesize(name, stat_data) (stat_data.st_size)
#define fopen_read fopen

```

[↑ Back to docs](mime_c_docs.md)

### `fopen_read`

```
#define filesize(name, stat_data) (stat_data.st_size)
#define fopen_read fopen

```

[↑ Back to docs](mime_c_docs.md)

### `for`

```
 * We cannot rely on ctype functions since quoted-printable input data
 * is assumed to be ascii-compatible, even on non-ascii platforms. */
#define Q...
```

[↑ Back to docs](mime_c_docs.md)

### `force`

```
     * one read callback (probably because a content encoder is not able to
     * deliver a new bunch for the few data accumulated so far), force ano...
```

[↑ Back to docs](mime_c_docs.md)

### `forever`

```

  /* Once we have errored, we will return the same error forever */
  if(ctx->errored) {
```

[↑ Back to docs](mime_c_docs.md)

### `form`

```
 * We cannot rely on ctype functions since quoted-printable input data
 * is assumed to be ascii-compatible, even on non-ascii platforms. */
#define Q...
```

[↑ Back to docs](mime_c_docs.md)

### `format`

```
 * Most posted text files will be small, and binary files like zlib archives
 * and CD/DVD images should be either a STREAM_LF format or a fixed forma...
```

[↑ Back to docs](mime_c_docs.md)

### `formtable`

```
     The user agent must not perform any other escapes. */
  static const char * const formtable[] = {
    "\"%22",
```

[↑ Back to docs](mime_c_docs.md)

### `found`

```
        return cursize;
      case 1:           /* CRLF found. */
        buf[len++] = '\x0A';    /* Append '\n'. */
```

[↑ Back to docs](mime_c_docs.md)

### `four`

```

    /* Encode three bytes as four characters. */
    i = st->buf[st->bufbeg++] & 0xFF;
```

[↑ Back to docs](mime_c_docs.md)

### `fread`

```
  while(ret_stat > 0) {
    ret_stat = fread(buffer, 1, sizeof(buffer), file);
    if(ret_stat)
```

[↑ Back to docs](mime_c_docs.md)

### `free`

```

  free(filename); /* free temporary buffer */

```

[↑ Back to docs](mime_c_docs.md)

### `freefunc`

```
{
  if(part->freefunc)
    part->freefunc(part->arg);
```

[↑ Back to docs](mime_c_docs.md)

### `from`

```
/*
  (Quote from The Open Group Base Specifications Issue 6 IEEE Std 1003.1, 2004
  Edition)
```

[↑ Back to docs](mime_c_docs.md)

### `fseek`

```

  return fseek(part->fp, (long) offset, whence)?
               CURL_SEEKFUNC_CANTSEEK: CURL_SEEKFUNC_OK;
```

[↑ Back to docs](mime_c_docs.md)

### `full`

```

static char *strippath(const char *fullfile)
{
```

[↑ Back to docs](mime_c_docs.md)

### `fullfile`

```

static char *strippath(const char *fullfile)
{
```

[↑ Back to docs](mime_c_docs.md)

### `function`

```
 *
 * We cannot rely on ctype functions since quoted-printable input data
 * is assumed to be ascii-compatible, even on non-ascii platforms. */
```

[↑ Back to docs](mime_c_docs.md)

### `functions`

```
 *
 * We cannot rely on ctype functions since quoted-printable input data
 * is assumed to be ascii-compatible, even on non-ascii platforms. */
```

[↑ Back to docs](mime_c_docs.md)

### `funny`

```
      /* the read function returned a too large value */
      failf(data, "read function returned funny value");
      *pnread = 0;
```

[↑ Back to docs](mime_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](mime_c_docs.md)


## G

### `Get`

```

/* Get a header from an slist. */
static char *search_header(struct curl_slist *hdrlist,
```

[↑ Back to docs](mime_c_docs.md)

### `Group`

```
/*
  (Quote from The Open Group Base Specifications Issue 6 IEEE Std 1003.1, 2004
  Edition)
```

[↑ Back to docs](mime_c_docs.md)

### `generated`

```

  /* If we were reading curl-generated headers, restart with new ones (this
     should not occur). */
```

[↑ Back to docs](mime_c_docs.md)

### `get`

```
/*
 * get_vms_file_size does what it takes to get the real size of the file
 *
```

[↑ Back to docs](mime_c_docs.md)


## H

### `HAVE_BASENAME`

```

#if defined(HAVE_LIBGEN_H) && defined(HAVE_BASENAME)
#include <libgen.h>
```

[↑ Back to docs](mime_c_docs.md)

### `HAVE_LIBGEN_H`

```

#if defined(HAVE_LIBGEN_H) && defined(HAVE_BASENAME)
#include <libgen.h>
```

[↑ Back to docs](mime_c_docs.md)

### `HTML`

```
  };
  /* WHATWG HTML living standard 4.10.21.8 2 specifies:
     For field names and filenames for file fields, the result of the
```

[↑ Back to docs](mime_c_docs.md)


## I

### `IEEE`

```
/*
  (Quote from The Open Group Base Specifications Issue 6 IEEE Std 1003.1, 2004
  Edition)
```

[↑ Back to docs](mime_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](mime_c_docs.md)

### `Ignore`

```
{
  /* Ignore all the details above for now and make a quick and simple
     implementation here */
```

[↑ Back to docs](mime_c_docs.md)

### `Initialize`

```

/* Initialize data encoder state. */
static void cleanup_encoder_state(struct mime_encoder_state *p)
```

[↑ Back to docs](mime_c_docs.md)

### `Internal`

```
    DEBUGF(infof(data, "invalid MIMEKIND* attempt"));
    res = CURLE_BAD_FUNCTION_ARGUMENT;  /* Internal error? */
    break;
```

[↑ Back to docs](mime_c_docs.md)

### `Invalid`

```
    break;
  default:  /* Invalid kind: should not occur. */
    DEBUGF(infof(data, "invalid MIMEKIND* attempt"));
```

[↑ Back to docs](mime_c_docs.md)

### `Issue`

```
/*
  (Quote from The Open Group Base Specifications Issue 6 IEEE Std 1003.1, 2004
  Edition)
```

[↑ Back to docs](mime_c_docs.md)


## K

### `KEEP_SEND_PAUSE`

```
    /* CURL_READFUNC_PAUSE pauses read callbacks that feed socket writes */
    data->req.keepon |= KEEP_SEND_PAUSE; /* mark socket send as paused */
...
```

[↑ Back to docs](mime_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mime_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](mime_c_docs.md)

### `Line`

```
#define QP_CR           3       /* Carriage return. */
#define QP_LF           4       /* Line-feed. */
static const unsigned char qp_class[] = {
```

[↑ Back to docs](mime_c_docs.md)


## M

### `MAX_ENCODED_LINE_LENGTH`

```
    /* Line full ? */
    if(st->pos > MAX_ENCODED_LINE_LENGTH - 4) {
      /* Yes, we need 2 characters for CRLF. */
```

[↑ Back to docs](mime_c_docs.md)

### `MIMEKIND`

```
{
  /* Open a MIMEKIND_FILE part. */

```

[↑ Back to docs](mime_c_docs.md)

### `MIMEKIND_CALLBACK`

```
    break;
  case MIMEKIND_CALLBACK:
    res = curl_mime_data_cb(dst, src->datasize, src->readfunc,
```

[↑ Back to docs](mime_c_docs.md)

### `MIMEKIND_DATA`

```
    break;
  case MIMEKIND_DATA:
    res = curl_mime_data(dst, src->data, (size_t) src->datasize);
```

[↑ Back to docs](mime_c_docs.md)

### `MIMEKIND_FILE`

```
{
  /* Open a MIMEKIND_FILE part. */

```

[↑ Back to docs](mime_c_docs.md)

### `MIMEKIND_MULTIPART`

```
    switch(part->kind) {
    case MIMEKIND_MULTIPART:
      /*
```

[↑ Back to docs](mime_c_docs.md)

### `MIMEKIND_NONE`

```
  cleanup_encoder_state(&part->encstate);
  part->kind = MIMEKIND_NONE;
  part->flags &= ~(unsigned int)MIME_FAST_READ;
```

[↑ Back to docs](mime_c_docs.md)

### `MIMESTATE_BEGIN`

```
    switch(part->state.state) {
    case MIMESTATE_BEGIN:
      mimesetstate(&part->state,
```

[↑ Back to docs](mime_c_docs.md)

### `MIMESTATE_BODY`

```
                   (part->flags & MIME_BODY_ONLY)?
                     MIMESTATE_BODY: MIMESTATE_CURLHEADERS,
                   part->curlheaders);
```

[↑ Back to docs](mime_c_docs.md)

### `MIMESTATE_BOUNDARY1`

```
    case MIMESTATE_BODY:
      mimesetstate(&mime->state, MIMESTATE_BOUNDARY1, mime->firstpart);
      /* The first boundary always follows the header...
```

[↑ Back to docs](mime_c_docs.md)

### `MIMESTATE_BOUNDARY2`

```
      if(!sz)
        mimesetstate(&mime->state, MIMESTATE_BOUNDARY2, part);
      break;
```

[↑ Back to docs](mime_c_docs.md)

### `MIMESTATE_CONTENT`

```
      cleanup_encoder_state(&part->encstate);
      mimesetstate(&part->state, MIMESTATE_CONTENT, NULL);
      break;
```

[↑ Back to docs](mime_c_docs.md)

### `MIMESTATE_CURLHEADERS`

```
                   (part->flags & MIME_BODY_ONLY)?
                     MIMESTATE_BODY: MIMESTATE_CURLHEADERS,
                   part->curlheaders);
```

[↑ Back to docs](mime_c_docs.md)

### `MIMESTATE_END`

```
      case 0:
        mimesetstate(&part->state, MIMESTATE_END, NULL);
        /* Try sparing open file descriptors. */
```

[↑ Back to docs](mime_c_docs.md)

### `MIMESTATE_EOH`

```
      if(!hdr) {
        mimesetstate(&part->state, MIMESTATE_EOH, NULL);
        break;
```

[↑ Back to docs](mime_c_docs.md)

### `MIMESTATE_USERHEADERS`

```
      break;
    case MIMESTATE_USERHEADERS:
      if(!hdr) {
```

[↑ Back to docs](mime_c_docs.md)

### `MIMESTRATEGY_MAIL`

```
     curl_formget(). */
  if(strategy == MIMESTRATEGY_MAIL || (data && (data->set.mime_formescape)))
    table = mimetable;
```

[↑ Back to docs](mime_c_docs.md)

### `MIME_BODY_ONLY`

```
      mimesetstate(&part->state,
                   (part->flags & MIME_BODY_ONLY)?
                     MIMESTATE_BODY: MIMESTATE_CURLHEADERS,
```

[↑ Back to docs](mime_c_docs.md)

### `MIME_BOUNDARY_DASHES`

```

    memset(mime->boundary, '-', MIME_BOUNDARY_DASHES);
    if(Curl_rand_alnum(easy,
```

[↑ Back to docs](mime_c_docs.md)

### `MIME_BOUNDARY_LEN`

```
        sz = readback_bytes(&mime->state, buffer, nitems, mime->boundary,
                            MIME_BOUNDARY_LEN, STRCONST("\r\n"));
      else
```

[↑ Back to docs](mime_c_docs.md)

### `MIME_FAST_READ`

```
      if(part->readfunc) {
        if(!(part->flags & MIME_FAST_READ)) {
          if(*hasread)
```

[↑ Back to docs](mime_c_docs.md)

### `MIME_RAND_BOUNDARY_CHARS`

```
                       (unsigned char *) &mime->boundary[MIME_BOUNDARY_DASHES],
                       MIME_RAND_BOUNDARY_CHARS + 1)) {
      /* faile...
```

[↑ Back to docs](mime_c_docs.md)

### `MIME_USERHEADERS_OWNER`

```
    curl_slist_free_all(part->curlheaders);
    if(part->flags & MIME_USERHEADERS_OWNER)
      curl_slist_free_all(part->userheaders);
```

[↑ Back to docs](mime_c_docs.md)

### `MULTIPART_CONTENTTYPE_DEFAULT`

```
    case MIMEKIND_MULTIPART:
      contenttype = MULTIPART_CONTENTTYPE_DEFAULT;
      break;
```

[↑ Back to docs](mime_c_docs.md)

### `Make`

```
  ctx->part = part;
  /* Make sure we will read the entire mime structure. */
  result = mime_rewind(ctx->part);
```

[↑ Back to docs](mime_c_docs.md)

### `Mime`

```
/*
 * Mime build functions.
 */
```

[↑ Back to docs](mime_c_docs.md)

### `More`

```
      switch(qp_lookahead_eol(st, ateof, 1)) {
      case -1:          /* More input data needed. */
        return cursize;
```

[↑ Back to docs](mime_c_docs.md)

### `Most`

```
 * For all others, have to read the entire file in, discarding the contents.
 * Most posted text files will be small, and binary files like zlib archi...
```

[↑ Back to docs](mime_c_docs.md)


## N

### `NOTREACHED`

```

  /* NOTREACHED */
}
```

[↑ Back to docs](mime_c_docs.md)

### `NULL`

```
  {"quoted-printable", encoder_qp_read, encoder_qp_size},
  {ZERO_NULL, ZERO_NULL, ZERO_NULL}
};
```

[↑ Back to docs](mime_c_docs.md)

### `Named`

```

/* Named file callbacks. */
/* Argument is a pointer to the mime part. */
```

[↑ Back to docs](mime_c_docs.md)

### `Need`

```
      switch(qp_lookahead_eol(st, ateof, 0)) {
      case -1:          /* Need more data. */
        return cursize;
```

[↑ Back to docs](mime_c_docs.md)

### `Not`

```
    switch(qp_class[st->buf[st->bufbeg] & 0xFF]) {
    case QP_OK:          /* Not a special character. */
      break;
```

[↑ Back to docs](mime_c_docs.md)


## O

### `Once`

```

  /* Once we have errored, we will return the same error forever */
  if(ctx->errored) {
```

[↑ Back to docs](mime_c_docs.md)

### `Only`

```
  if(whence != SEEK_SET || offset)
    return CURL_SEEKFUNC_CANTSEEK;    /* Only support full rewind. */

```

[↑ Back to docs](mime_c_docs.md)

### `Open`

```
/*
  (Quote from The Open Group Base Specifications Issue 6 IEEE Std 1003.1, 2004
  Edition)
```

[↑ Back to docs](mime_c_docs.md)

### `Other`

```
    default:
      break;    /* Other values not in part state. */
    }
```

[↑ Back to docs](mime_c_docs.md)


## P

### `Preserve`

```
     character constants that can be interpreted as non-ascii on some
     platforms. Preserve ASCII encoding on output too. */
  while(st->bufbeg < s...
```

[↑ Back to docs](mime_c_docs.md)

### `Process`

```

  /* Process subparts. */
  if(part->kind == MIMEKIND_MULTIPART && mime) {
```

[↑ Back to docs](mime_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](mime_c_docs.md)


## Q

### `QP_CR`

```
#define QP_SP           2       /* Space or tab. */
#define QP_CR           3       /* Carriage return. */
#define QP_LF           4       /* Line-fee...
```

[↑ Back to docs](mime_c_docs.md)

### `QP_LF`

```
#define QP_CR           3       /* Carriage return. */
#define QP_LF           4       /* Line-feed. */
static const unsigned char qp_class[] = {
```

[↑ Back to docs](mime_c_docs.md)

### `QP_OK`

```
 * is assumed to be ascii-compatible, even on non-ascii platforms. */
#define QP_OK           1       /* Can be represented by itself. */
#define QP_S...
```

[↑ Back to docs](mime_c_docs.md)

### `QP_SP`

```
#define QP_OK           1       /* Can be represented by itself. */
#define QP_SP           2       /* Space or tab. */
#define QP_CR           3     ...
```

[↑ Back to docs](mime_c_docs.md)

### `Quote`

```

/* Quoted-printable character class table.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `Quoted`

```

/* Quoted-printable character class table.
 *
```

[↑ Back to docs](mime_c_docs.md)


## R

### `READ_ERROR`

```

#define READ_ERROR                      ((size_t) -1)
#define STOP_FILLING                    ((size_t) -2)
```

[↑ Back to docs](mime_c_docs.md)

### `R_OK`

```
#ifdef _WIN32
# ifndef R_OK
#  define R_OK 4
```

[↑ Back to docs](mime_c_docs.md)

### `Read`

```

/* Readback a byte string segment. */
static size_t readback_bytes(struct mime_state *state,
```

[↑ Back to docs](mime_c_docs.md)

### `Readback`

```

/* Readback a byte string segment. */
static size_t readback_bytes(struct mime_state *state,
```

[↑ Back to docs](mime_c_docs.md)

### `Real`

```
 */
curl_off_t VmsRealFileSize(const char *name,
                           const struct_stat *stat_buf)
```

[↑ Back to docs](mime_c_docs.md)

### `Recursively`

```

/* Recursively delete a mime handle and its parts. */
void curl_mime_free(curl_mime *mime)
```

[↑ Back to docs](mime_c_docs.md)

### `Release`

```

/* Release part content. */
static void cleanup_part_content(curl_mimepart *part)
```

[↑ Back to docs](mime_c_docs.md)

### `Removing`

```
  if(!encoding)
    return CURLE_OK;    /* Removing current encoder. */

```

[↑ Back to docs](mime_c_docs.md)

### `Return`

```
 * Check if a CRLF or end of data is in input buffer at current position + n.
 * Return -1 if more data needed, 1 if CRLF or end of data, else 0.
 */
```

[↑ Back to docs](mime_c_docs.md)

### `Rewind`

```

/* Rewind mime stream. */
static CURLcode mime_rewind(curl_mimepart *part)
```

[↑ Back to docs](mime_c_docs.md)


## S

### `SEEK_CUR`

```
  switch(whence) {
  case SEEK_CUR:
    offset += part->state.offset;
```

[↑ Back to docs](mime_c_docs.md)

### `SEEK_END`

```
    break;
  case SEEK_END:
    offset += part->datasize;
```

[↑ Back to docs](mime_c_docs.md)

### `SEEK_SET`

```

  if(whence == SEEK_SET && !offset && !part->fp)
    return CURL_SEEKFUNC_OK;   /* Not open: implicitly already at BOF. */
```

[↑ Back to docs](mime_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](mime_c_docs.md)

### `STOP_FILLING`

```
#define READ_ERROR                      ((size_t) -1)
#define STOP_FILLING                    ((size_t) -2)

```

[↑ Back to docs](mime_c_docs.md)

### `STRCONST`

```

  for(result = Curl_dyn_addn(&db, STRCONST("")); !result && *src; src++) {
    for(p = table; *p && **p != *src; p++)
```

[↑ Back to docs](mime_c_docs.md)

### `STREAM_LF`

```
 * Most posted text files will be small, and binary files like zlib archives
 * and CD/DVD images should be either a STREAM_LF format or a fixed forma...
```

[↑ Back to docs](mime_c_docs.md)

### `S_ISREG`

```
        part->datasize = -1;
        if(S_ISREG(sbuf.st_mode)) {
          part->datasize = filesize(filename, sbuf);
```

[↑ Back to docs](mime_c_docs.md)

### `Set`

```

/* Set readback state. */
static void mimesetstate(struct mime_state *state,
```

[↑ Back to docs](mime_c_docs.md)

### `Should`

```
  if(subparts) {
    /* Should not have been attached already. */
    if(subparts->parent)
```

[↑ Back to docs](mime_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mime_c_docs.md)

### `Space`

```
#define QP_OK           1       /* Can be represented by itself. */
#define QP_SP           2       /* Space or tab. */
#define QP_CR           3     ...
```

[↑ Back to docs](mime_c_docs.md)

### `Spacing`

```
    case QP_SP:          /* Space or tab. */
      /* Spacing must be escaped if followed by CRLF. */
      switch(qp_lookahead_eol(st, ateof, 1)) {
```

[↑ Back to docs](mime_c_docs.md)

### `Specifications`

```
/*
  (Quote from The Open Group Base Specifications Issue 6 IEEE Std 1003.1, 2004
  Edition)
```

[↑ Back to docs](mime_c_docs.md)

### `Std`

```
/*
  (Quote from The Open Group Base Specifications Issue 6 IEEE Std 1003.1, 2004
  Edition)
```

[↑ Back to docs](mime_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](mime_c_docs.md)

### `Subparts`

```

/* Subparts callbacks. */
/* Argument is a pointer to the mime structure. */
```

[↑ Back to docs](mime_c_docs.md)

### `Successful`

```

  part->lastreadstatus = 1; /* Successful read status. */
  return res;
```

[↑ Back to docs](mime_c_docs.md)


## T

### `TRUE`

```
            return STOP_FILLING;
          *hasread = TRUE;
        }
```

[↑ Back to docs](mime_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mime_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mime_c_docs.md)

### `Transfer`

```

  /* Content-Transfer-Encoding header. */
  if(!search_header(part->userheaders,
```

[↑ Back to docs](mime_c_docs.md)

### `Try`

```
        mimesetstate(&part->state, MIMESTATE_END, NULL);
        /* Try sparing open file descriptors. */
        if(part->kind == MIMEKIND_FILE && pa...
```

[↑ Back to docs](mime_c_docs.md)

### `Type`

```
      }
      if(match_header(hdr, "Content-Type", 12)) {
        mimesetstate(&part->state, MIMESTATE_USERHEADERS, hdr->next);
```

[↑ Back to docs](mime_c_docs.md)


## U

### `Unknown`

```
  if(size <= 0)
    return size;    /* Unknown size or no data. */

```

[↑ Back to docs](mime_c_docs.md)


## V

### `VARARGS2`

```
/* Add a header. */
/* VARARGS2 */
CURLcode Curl_mime_add_header(struct curl_slist **slp, const char *fmt, ...)
```

[↑ Back to docs](mime_c_docs.md)

### `VMS`

```

#ifndef __VMS
#define filesize(name, stat_data) (stat_data.st_size)
```

[↑ Back to docs](mime_c_docs.md)

### `VmsRealFileSize`

```
 */
curl_off_t VmsRealFileSize(const char *name,
                           const struct_stat *stat_buf)
```

[↑ Back to docs](mime_c_docs.md)

### `VmsSpecialSize`

```
 *
 *  VmsSpecialSize checks to see if the stat st_size can be trusted and
 *  if not to call a routine to get the correct size.
```

[↑ Back to docs](mime_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mime_c_docs.md)

### `WHATWG`

```
  };
  /* WHATWG HTML living standard 4.10.21.8 2 specifies:
     For field names and filenames for file fields, the result of the
```

[↑ Back to docs](mime_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mime_c_docs.md)

### `Warning`

```

/* Readback from mime. Warning: not a read callback function. */
static size_t mime_subparts_read(char *buffer, size_t size, size_t nitems,
```

[↑ Back to docs](mime_c_docs.md)


## Y

### `Yes`

```
    if(st->pos > MAX_ENCODED_LINE_LENGTH - 4) {
      /* Yes, we need 2 characters for CRLF. */
      if(size < 2) {
```

[↑ Back to docs](mime_c_docs.md)

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mime_c_docs.md)


## Z

### `ZERO_NULL`

```
  {"quoted-printable", encoder_qp_read, encoder_qp_size},
  {ZERO_NULL, ZERO_NULL, ZERO_NULL}
};
```

[↑ Back to docs](mime_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
