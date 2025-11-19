# Keywords Index: mime.h

**Source:** `third_party/curl/lib/mime.h`
**Total Keywords:** 286

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mime_h_docs.md)

### `Allocated`

```
  MIMEKIND_NONE = 0,            /* Part not set. */
  MIMEKIND_DATA,                /* Allocated mime data. */
  MIMEKIND_FILE,                /* Data...
```

[↑ Back to docs](mime_h_docs.md)

### `Argument`

```
  curl_seek_callback seekfunc;     /* Seek function. */
  curl_free_callback freefunc;     /* Argument free function. */
  void *arg;                 ...
```

[↑ Back to docs](mime_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mime_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mime_h_docs.md)

### `application`

```

#define FILE_CONTENTTYPE_DEFAULT        "application/octet-stream"
#define MULTIPART_CONTENTTYPE_DEFAULT   "multipart/mixed"
```

[↑ Back to docs](mime_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mime_h_docs.md)

### `arg`

```
  curl_free_callback freefunc;     /* Argument free function. */
  void *arg;                       /* Argument to callback functions. */
  FILE *fp; ...
```

[↑ Back to docs](mime_h_docs.md)

### `ateof`

```
  const char *   name;          /* Encoding name. */
  size_t         (*encodefunc)(char *buffer, size_t size, bool ateof,
                           ...
```

[↑ Back to docs](mime_h_docs.md)

### `attachment`

```
#define MULTIPART_CONTENTTYPE_DEFAULT   "multipart/mixed"
#define DISPOSITION_DEFAULT             "attachment"

```

[↑ Back to docs](mime_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mime_h_docs.md)


## B

### `Boundary`

```

/* Boundary string length. */
#define MIME_BOUNDARY_LEN (MIME_BOUNDARY_DASHES + MIME_RAND_BOUNDARY_CHARS)
```

[↑ Back to docs](mime_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mime_h_docs.md)

### `bool`

```
  const char *   name;          /* Encoding name. */
  size_t         (*encodefunc)(char *buffer, size_t size, bool ateof,
                           ...
```

[↑ Back to docs](mime_h_docs.md)

### `boundary`

```

#define MIME_BOUNDARY_DASHES            24  /* leading boundary dashes */
#define MIME_RAND_BOUNDARY_CHARS        22  /* Nb. of random boundary chars...
```

[↑ Back to docs](mime_h_docs.md)

### `buf`

```
#define MAX_ENCODED_LINE_LENGTH         76  /* Maximum encoded line length. */
#define ENCODING_BUFFER_SIZE            256 /* Encoding temp buffers si...
```

[↑ Back to docs](mime_h_docs.md)

### `bufbeg`

```
  size_t         pos;           /* Position on output line. */
  size_t         bufbeg;        /* Next data index in input buffer. */
  size_t        ...
```

[↑ Back to docs](mime_h_docs.md)

### `bufend`

```
  size_t         bufbeg;        /* Next data index in input buffer. */
  size_t         bufend;        /* First unused byte index in input buffer. */
...
```

[↑ Back to docs](mime_h_docs.md)

### `buffer`

```
#define MAX_ENCODED_LINE_LENGTH         76  /* Maximum encoded line length. */
#define ENCODING_BUFFER_SIZE            256 /* Encoding temp buffers si...
```

[↑ Back to docs](mime_h_docs.md)

### `buffers`

```
#define MAX_ENCODED_LINE_LENGTH         76  /* Maximum encoded line length. */
#define ENCODING_BUFFER_SIZE            256 /* Encoding temp buffers si...
```

[↑ Back to docs](mime_h_docs.md)

### `byte`

```
  size_t         bufbeg;        /* Next data index in input buffer. */
  size_t         bufend;        /* First unused byte index in input buffer. */
...
```

[↑ Back to docs](mime_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mime_h_docs.md)

### `CURLE_NOT_BUILT_IN`

```
#define Curl_mime_duppart(x,y,z) CURLE_OK /* Nothing to duplicate. Succeed */
#define Curl_mime_set_subparts(a,b,c) CURLE_NOT_BUILT_IN
#define Curl_mi...
```

[↑ Back to docs](mime_h_docs.md)

### `CURLE_OK`

```
#define Curl_mime_cleanpart(x)
#define Curl_mime_duppart(x,y,z) CURLE_OK /* Nothing to duplicate. Succeed */
#define Curl_mime_set_subparts(a,b,c) CUR...
```

[↑ Back to docs](mime_h_docs.md)

### `CURL_DISABLE_HTTP`

```

#if !defined(CURL_DISABLE_MIME) && (!defined(CURL_DISABLE_HTTP) ||      \
                                    !defined(CURL_DISABLE_SMTP) ||      \
```

[↑ Back to docs](mime_h_docs.md)

### `CURL_DISABLE_IMAP`

```
                                    !defined(CURL_DISABLE_SMTP) ||      \
                                    !defined(CURL_DISABLE_IMAP))

```

[↑ Back to docs](mime_h_docs.md)

### `CURL_DISABLE_MIME`

```

#if !defined(CURL_DISABLE_MIME) && (!defined(CURL_DISABLE_HTTP) ||      \
                                    !defined(CURL_DISABLE_SMTP) ||      \
```

[↑ Back to docs](mime_h_docs.md)

### `CURL_DISABLE_SMTP`

```
#if !defined(CURL_DISABLE_MIME) && (!defined(CURL_DISABLE_HTTP) ||      \
                                    !defined(CURL_DISABLE_SMTP) ||      \
  ...
```

[↑ Back to docs](mime_h_docs.md)

### `CURL_PRINTF`

```
CURLcode Curl_mime_add_header(struct curl_slist **slp, const char *fmt, ...)
  CURL_PRINTF(2, 3);

```

[↑ Back to docs](mime_h_docs.md)

### `CURLcode`

```

CURLcode Curl_mime_add_header(struct curl_slist **slp, const char *fmt, ...)
  CURL_PRINTF(2, 3);
```

[↑ Back to docs](mime_h_docs.md)

### `Content`

```

/* Content transfer encoder. */
struct mime_encoder {
```

[↑ Back to docs](mime_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](mime_h_docs.md)

### `Curl_creader_set_mime`

```
 */
CURLcode Curl_creader_set_mime(struct Curl_easy *data, curl_mimepart *part);

```

[↑ Back to docs](mime_h_docs.md)

### `Curl_easy`

```
void Curl_mime_cleanpart(struct curl_mimepart *part);
CURLcode Curl_mime_duppart(struct Curl_easy *data,
                           struct curl_mimepa...
```

[↑ Back to docs](mime_h_docs.md)

### `Curl_mime_add_header`

```

CURLcode Curl_mime_add_header(struct curl_slist **slp, const char *fmt, ...)
  CURL_PRINTF(2, 3);
```

[↑ Back to docs](mime_h_docs.md)

### `Curl_mime_cleanpart`

```
void Curl_mime_initpart(struct curl_mimepart *part);
void Curl_mime_cleanpart(struct curl_mimepart *part);
CURLcode Curl_mime_duppart(struct Curl_easy...
```

[↑ Back to docs](mime_h_docs.md)

### `Curl_mime_contenttype`

```
                      void *instream);
const char *Curl_mime_contenttype(const char *filename);

```

[↑ Back to docs](mime_h_docs.md)

### `Curl_mime_duppart`

```
void Curl_mime_cleanpart(struct curl_mimepart *part);
CURLcode Curl_mime_duppart(struct Curl_easy *data,
                           struct curl_mimepa...
```

[↑ Back to docs](mime_h_docs.md)

### `Curl_mime_initpart`

```
/* Prototypes. */
void Curl_mime_initpart(struct curl_mimepart *part);
void Curl_mime_cleanpart(struct curl_mimepart *part);
```

[↑ Back to docs](mime_h_docs.md)

### `Curl_mime_prepare_headers`

```
                                int take_ownership);
CURLcode Curl_mime_prepare_headers(struct Curl_easy *data,
                                   str...
```

[↑ Back to docs](mime_h_docs.md)

### `Curl_mime_read`

```
                                   enum mimestrategy strategy);
size_t Curl_mime_read(char *buffer, size_t size, size_t nitems,
                      ...
```

[↑ Back to docs](mime_h_docs.md)

### `Curl_mime_set_subparts`

```
                           const curl_mimepart *src);
CURLcode Curl_mime_set_subparts(struct curl_mimepart *part,
                                stru...
```

[↑ Back to docs](mime_h_docs.md)

### `Current`

```
struct mime_state {
  enum mimestate state;       /* Current state token. */
  void *ptr;                  /* State-dependent pointer. */
```

[↑ Back to docs](mime_h_docs.md)

### `callback`

```
  MIMEKIND_FILE,                /* Data from file. */
  MIMEKIND_CALLBACK,            /* Data from `read' callback. */
  MIMEKIND_MULTIPART,          ...
```

[↑ Back to docs](mime_h_docs.md)

### `caller`

```
  MIMESTATE_CURLHEADERS,        /* In curl-generated headers. */
  MIMESTATE_USERHEADERS,        /* In caller's supplied headers. */
  MIMESTATE_EOH, ...
```

[↑ Back to docs](mime_h_docs.md)

### `char`

```
#define MIME_BOUNDARY_DASHES            24  /* leading boundary dashes */
#define MIME_RAND_BOUNDARY_CHARS        22  /* Nb. of random boundary chars....
```

[↑ Back to docs](mime_h_docs.md)

### `chars`

```
#define MIME_BOUNDARY_DASHES            24  /* leading boundary dashes */
#define MIME_RAND_BOUNDARY_CHARS        22  /* Nb. of random boundary chars....
```

[↑ Back to docs](mime_h_docs.md)

### `client`

```
/**
 * Install a client reader as upload source that reads the given
 * mime part.
```

[↑ Back to docs](mime_h_docs.md)

### `const`

```
struct mime_encoder {
  const char *   name;          /* Encoding name. */
  size_t         (*encodefunc)(char *buffer, size_t size, bool ateof,
```

[↑ Back to docs](mime_h_docs.md)

### `content`

```
  MIMESTATE_BOUNDARY2,          /* In boundary. */
  MIMESTATE_CONTENT,            /* In content. */
  MIMESTATE_END,                /* End of part re...
```

[↑ Back to docs](mime_h_docs.md)

### `contenttype`

```
                                   struct curl_mimepart *part,
                                   const char *contenttype,
                           ...
```

[↑ Back to docs](mime_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mime_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mime_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mime_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mime_h_docs.md)

### `curl_free_callback`

```
  curl_seek_callback seekfunc;     /* Seek function. */
  curl_free_callback freefunc;     /* Argument free function. */
  void *arg;                 ...
```

[↑ Back to docs](mime_h_docs.md)

### `curl_mime`

```
  size_t         (*encodefunc)(char *buffer, size_t size, bool ateof,
                               curl_mimepart *part);  /* Encoded read. */
  curl...
```

[↑ Back to docs](mime_h_docs.md)

### `curl_mimepart`

```
  size_t         (*encodefunc)(char *buffer, size_t size, bool ateof,
                               curl_mimepart *part);  /* Encoded read. */
  curl...
```

[↑ Back to docs](mime_h_docs.md)

### `curl_off_t`

```
                               curl_mimepart *part);  /* Encoded read. */
  curl_off_t     (*sizefunc)(curl_mimepart *part);  /* Encoded size. */
};
```

[↑ Back to docs](mime_h_docs.md)

### `curl_read_callback`

```
  char *data;                      /* Memory data or filename. */
  curl_read_callback readfunc;     /* Read function. */
  curl_seek_callback seekfun...
```

[↑ Back to docs](mime_h_docs.md)

### `curl_seek_callback`

```
  curl_read_callback readfunc;     /* Read function. */
  curl_seek_callback seekfunc;     /* Seek function. */
  curl_free_callback freefunc;     /* ...
```

[↑ Back to docs](mime_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](mime_h_docs.md)

### `curl_slist`

```
  FILE *fp;                        /* File pointer. */
  struct curl_slist *curlheaders;  /* Part headers. */
  struct curl_slist *userheaders;  /* Pa...
```

[↑ Back to docs](mime_h_docs.md)

### `curlheaders`

```
  FILE *fp;                        /* File pointer. */
  struct curl_slist *curlheaders;  /* Part headers. */
  struct curl_slist *userheaders;  /* Pa...
```

[↑ Back to docs](mime_h_docs.md)


## D

### `DISPOSITION_DEFAULT`

```
#define MULTIPART_CONTENTTYPE_DEFAULT   "multipart/mixed"
#define DISPOSITION_DEFAULT             "attachment"

```

[↑ Back to docs](mime_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](mime_h_docs.md)

### `Data`

```
  MIMEKIND_DATA,                /* Allocated mime data. */
  MIMEKIND_FILE,                /* Data from file. */
  MIMEKIND_CALLBACK,            /* Da...
```

[↑ Back to docs](mime_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](mime_h_docs.md)

### `dashes`

```

#define MIME_BOUNDARY_DASHES            24  /* leading boundary dashes */
#define MIME_RAND_BOUNDARY_CHARS        22  /* Nb. of random boundary chars...
```

[↑ Back to docs](mime_h_docs.md)

### `data`

```
  MIMEKIND_NONE = 0,            /* Part not set. */
  MIMEKIND_DATA,                /* Allocated mime data. */
  MIMEKIND_FILE,                /* Data...
```

[↑ Back to docs](mime_h_docs.md)

### `datasize`

```
  char *name;                      /* Data name. */
  curl_off_t datasize;             /* Expected data size. */
  struct mime_state state;         /*...
```

[↑ Back to docs](mime_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_MIME_H
#define HEADER_CURL_MIME_H
/***************************************************************************
```

[↑ Back to docs](mime_h_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_MIME) && (!defined(CURL_DISABLE_HTTP) ||      \
                                    !defined(CURL_DISABLE_SMTP) ||      \
```

[↑ Back to docs](mime_h_docs.md)

### `dependent`

```
  enum mimestate state;       /* Current state token. */
  void *ptr;                  /* State-dependent pointer. */
  curl_off_t offset;          /*...
```

[↑ Back to docs](mime_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mime_h_docs.md)

### `disabled`

```
#else
/* if disabled */
#define Curl_mime_initpart(x)
```

[↑ Back to docs](mime_h_docs.md)

### `disposition`

```
                                   const char *contenttype,
                                   const char *disposition,
                              ...
```

[↑ Back to docs](mime_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mime_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mime_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mime_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mime_h_docs.md)

### `dst`

```
  struct mime_encoder_state encstate; /* Data encoder state. */
  size_t lastreadstatus;           /* Last read callback returned status. */
};
```

[↑ Back to docs](mime_h_docs.md)

### `duplicate`

```
#define Curl_mime_cleanpart(x)
#define Curl_mime_duppart(x,y,z) CURLE_OK /* Nothing to duplicate. Succeed */
#define Curl_mime_set_subparts(a,b,c) CUR...
```

[↑ Back to docs](mime_h_docs.md)


## E

### `ENCODING_BUFFER_SIZE`

```
#define MAX_ENCODED_LINE_LENGTH         76  /* Maximum encoded line length. */
#define ENCODING_BUFFER_SIZE            256 /* Encoding temp buffers si...
```

[↑ Back to docs](mime_h_docs.md)

### `Encoded`

```
  size_t         (*encodefunc)(char *buffer, size_t size, bool ateof,
                               curl_mimepart *part);  /* Encoded read. */
  curl...
```

[↑ Back to docs](mime_h_docs.md)

### `Encoding`

```
#define MAX_ENCODED_LINE_LENGTH         76  /* Maximum encoded line length. */
#define ENCODING_BUFFER_SIZE            256 /* Encoding temp buffers si...
```

[↑ Back to docs](mime_h_docs.md)

### `End`

```
  MIMESTATE_USERHEADERS,        /* In caller's supplied headers. */
  MIMESTATE_EOH,                /* End of headers. */
  MIMESTATE_BODY,           ...
```

[↑ Back to docs](mime_h_docs.md)

### `Expected`

```
  char *name;                      /* Data name. */
  curl_off_t datasize;             /* Expected data size. */
  struct mime_state state;         /*...
```

[↑ Back to docs](mime_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mime_h_docs.md)

### `else`

```

#else
/* if disabled */
```

[↑ Back to docs](mime_h_docs.md)

### `encoded`

```
#define MIME_RAND_BOUNDARY_CHARS        22  /* Nb. of random boundary chars. */
#define MAX_ENCODED_LINE_LENGTH         76  /* Maximum encoded line le...
```

[↑ Back to docs](mime_h_docs.md)

### `encodefunc`

```
  const char *   name;          /* Encoding name. */
  size_t         (*encodefunc)(char *buffer, size_t size, bool ateof,
                           ...
```

[↑ Back to docs](mime_h_docs.md)

### `encoder`

```

/* Content transfer encoder. */
struct mime_encoder {
```

[↑ Back to docs](mime_h_docs.md)

### `encstate`

```
  const struct mime_encoder *encoder; /* Content data encoder. */
  struct mime_encoder_state encstate; /* Data encoder state. */
  size_t lastreadsta...
```

[↑ Back to docs](mime_h_docs.md)

### `endif`

```
#define Curl_creader_set_mime(x,y) ((void)x, CURLE_NOT_BUILT_IN)
#endif

```

[↑ Back to docs](mime_h_docs.md)

### `enum`

```
/* Part source kinds. */
enum mimekind {
  MIMEKIND_NONE = 0,            /* Part not set. */
```

[↑ Back to docs](mime_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mime_h_docs.md)


## F

### `FILE`

```

#define FILE_CONTENTTYPE_DEFAULT        "application/octet-stream"
#define MULTIPART_CONTENTTYPE_DEFAULT   "multipart/mixed"
```

[↑ Back to docs](mime_h_docs.md)

### `FILE_CONTENTTYPE_DEFAULT`

```

#define FILE_CONTENTTYPE_DEFAULT        "application/octet-stream"
#define MULTIPART_CONTENTTYPE_DEFAULT   "multipart/mixed"
```

[↑ Back to docs](mime_h_docs.md)

### `File`

```
  void *arg;                       /* Argument to callback functions. */
  FILE *fp;                        /* File pointer. */
  struct curl_slist *c...
```

[↑ Back to docs](mime_h_docs.md)

### `First`

```
  size_t         bufbeg;        /* Next data index in input buffer. */
  size_t         bufend;        /* First unused byte index in input buffer. */
...
```

[↑ Back to docs](mime_h_docs.md)

### `Flags`

```
  enum mimekind kind;              /* The part kind. */
  unsigned int flags;              /* Flags. */
  char *data;                      /* Memory d...
```

[↑ Back to docs](mime_h_docs.md)

### `Forward`

```
  curl_mime *parent;               /* Parent mime structure. */
  curl_mimepart *nextpart;         /* Forward linked list. */
  enum mimekind kind;   ...
```

[↑ Back to docs](mime_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mime_h_docs.md)

### `filename`

```
  unsigned int flags;              /* Flags. */
  char *data;                      /* Memory data or filename. */
  curl_read_callback readfunc;     /...
```

[↑ Back to docs](mime_h_docs.md)

### `firstpart`

```
  curl_mimepart *parent;           /* Parent part. */
  curl_mimepart *firstpart;        /* First part. */
  curl_mimepart *lastpart;         /* Last ...
```

[↑ Back to docs](mime_h_docs.md)

### `flags`

```

/* Part flags. */
#define MIME_USERHEADERS_OWNER  (1 << 0)
```

[↑ Back to docs](mime_h_docs.md)

### `fmt`

```

CURLcode Curl_mime_add_header(struct curl_slist **slp, const char *fmt, ...)
  CURL_PRINTF(2, 3);
```

[↑ Back to docs](mime_h_docs.md)

### `form`

```
  MIMESTRATEGY_MAIL,            /* Mime mail. */
  MIMESTRATEGY_FORM,            /* HTTP post form. */
  MIMESTRATEGY_LAST
```

[↑ Back to docs](mime_h_docs.md)

### `free`

```
  curl_seek_callback seekfunc;     /* Seek function. */
  curl_free_callback freefunc;     /* Argument free function. */
  void *arg;                 ...
```

[↑ Back to docs](mime_h_docs.md)

### `freefunc`

```
  curl_seek_callback seekfunc;     /* Seek function. */
  curl_free_callback freefunc;     /* Argument free function. */
  void *arg;                 ...
```

[↑ Back to docs](mime_h_docs.md)

### `from`

```
  MIMEKIND_DATA,                /* Allocated mime data. */
  MIMEKIND_FILE,                /* Data from file. */
  MIMEKIND_CALLBACK,            /* Da...
```

[↑ Back to docs](mime_h_docs.md)

### `function`

```
  char *data;                      /* Memory data or filename. */
  curl_read_callback readfunc;     /* Read function. */
  curl_seek_callback seekfun...
```

[↑ Back to docs](mime_h_docs.md)

### `functions`

```
  curl_free_callback freefunc;     /* Argument free function. */
  void *arg;                       /* Argument to callback functions. */
  FILE *fp; ...
```

[↑ Back to docs](mime_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](mime_h_docs.md)


## G

### `generated`

```
  MIMESTATE_BEGIN,              /* Readback has not yet started. */
  MIMESTATE_CURLHEADERS,        /* In curl-generated headers. */
  MIMESTATE_USERH...
```

[↑ Back to docs](mime_h_docs.md)

### `given`

```
/**
 * Install a client reader as upload source that reads the given
 * mime part.
```

[↑ Back to docs](mime_h_docs.md)


## H

### `HEADER_CURL_MIME_H`

```
#ifndef HEADER_CURL_MIME_H
#define HEADER_CURL_MIME_H
```

[↑ Back to docs](mime_h_docs.md)

### `HTTP`

```
  MIMESTRATEGY_MAIL,            /* Mime mail. */
  MIMESTRATEGY_FORM,            /* HTTP post form. */
  MIMESTRATEGY_LAST
```

[↑ Back to docs](mime_h_docs.md)

### `has`

```
enum mimestate {
  MIMESTATE_BEGIN,              /* Readback has not yet started. */
  MIMESTATE_CURLHEADERS,        /* In curl-generated headers. */
```

[↑ Back to docs](mime_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mime_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](mime_h_docs.md)

### `headers`

```
  MIMESTATE_BEGIN,              /* Readback has not yet started. */
  MIMESTATE_CURLHEADERS,        /* In curl-generated headers. */
  MIMESTATE_USERH...
```

[↑ Back to docs](mime_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mime_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mime_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](mime_h_docs.md)

### `Input`

```
  size_t         bufend;        /* First unused byte index in input buffer. */
  char           buf[ENCODING_BUFFER_SIZE]; /* Input buffer. */
};
```

[↑ Back to docs](mime_h_docs.md)

### `Install`

```
/**
 * Install a client reader as upload source that reads the given
 * mime part.
```

[↑ Back to docs](mime_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_MIME_H
#define HEADER_CURL_MIME_H
```

[↑ Back to docs](mime_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mime_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](mime_h_docs.md)

### `index`

```
  size_t         pos;           /* Position on output line. */
  size_t         bufbeg;        /* Next data index in input buffer. */
  size_t        ...
```

[↑ Back to docs](mime_h_docs.md)

### `input`

```
  size_t         pos;           /* Position on output line. */
  size_t         bufbeg;        /* Next data index in input buffer. */
  size_t        ...
```

[↑ Back to docs](mime_h_docs.md)

### `instream`

```
size_t Curl_mime_read(char *buffer, size_t size, size_t nitems,
                      void *instream);
const char *Curl_mime_contenttype(const char *f...
```

[↑ Back to docs](mime_h_docs.md)

### `int`

```
  enum mimestate state;       /* Current state token. */
  void *ptr;                  /* State-dependent pointer. */
  curl_off_t offset;          /*...
```

[↑ Back to docs](mime_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mime_h_docs.md)

### `kind`

```

/* Part source kinds. */
enum mimekind {
```

[↑ Back to docs](mime_h_docs.md)

### `kinds`

```

/* Part source kinds. */
enum mimekind {
```

[↑ Back to docs](mime_h_docs.md)


## L

### `Last`

```
  curl_mimepart *firstpart;        /* First part. */
  curl_mimepart *lastpart;         /* Last part. */
  char boundary[MIME_BOUNDARY_LEN + 1]; /* Th...
```

[↑ Back to docs](mime_h_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](mime_h_docs.md)

### `lastpart`

```
  curl_mimepart *firstpart;        /* First part. */
  curl_mimepart *lastpart;         /* Last part. */
  char boundary[MIME_BOUNDARY_LEN + 1]; /* Th...
```

[↑ Back to docs](mime_h_docs.md)

### `lastreadstatus`

```
  struct mime_encoder_state encstate; /* Data encoder state. */
  size_t lastreadstatus;           /* Last read callback returned status. */
};
```

[↑ Back to docs](mime_h_docs.md)

### `leading`

```

#define MIME_BOUNDARY_DASHES            24  /* leading boundary dashes */
#define MIME_RAND_BOUNDARY_CHARS        22  /* Nb. of random boundary chars...
```

[↑ Back to docs](mime_h_docs.md)

### `length`

```
#define MIME_RAND_BOUNDARY_CHARS        22  /* Nb. of random boundary chars. */
#define MAX_ENCODED_LINE_LENGTH         76  /* Maximum encoded line le...
```

[↑ Back to docs](mime_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mime_h_docs.md)

### `line`

```
#define MIME_RAND_BOUNDARY_CHARS        22  /* Nb. of random boundary chars. */
#define MAX_ENCODED_LINE_LENGTH         76  /* Maximum encoded line le...
```

[↑ Back to docs](mime_h_docs.md)

### `linked`

```
  curl_mime *parent;               /* Parent mime structure. */
  curl_mimepart *nextpart;         /* Forward linked list. */
  enum mimekind kind;   ...
```

[↑ Back to docs](mime_h_docs.md)

### `list`

```
  curl_mime *parent;               /* Parent mime structure. */
  curl_mimepart *nextpart;         /* Forward linked list. */
  enum mimekind kind;   ...
```

[↑ Back to docs](mime_h_docs.md)


## M

### `MAX_ENCODED_LINE_LENGTH`

```
#define MIME_RAND_BOUNDARY_CHARS        22  /* Nb. of random boundary chars. */
#define MAX_ENCODED_LINE_LENGTH         76  /* Maximum encoded line le...
```

[↑ Back to docs](mime_h_docs.md)

### `MIMEKIND_CALLBACK`

```
  MIMEKIND_FILE,                /* Data from file. */
  MIMEKIND_CALLBACK,            /* Data from `read' callback. */
  MIMEKIND_MULTIPART,          ...
```

[↑ Back to docs](mime_h_docs.md)

### `MIMEKIND_DATA`

```
  MIMEKIND_NONE = 0,            /* Part not set. */
  MIMEKIND_DATA,                /* Allocated mime data. */
  MIMEKIND_FILE,                /* Data...
```

[↑ Back to docs](mime_h_docs.md)

### `MIMEKIND_FILE`

```
  MIMEKIND_DATA,                /* Allocated mime data. */
  MIMEKIND_FILE,                /* Data from file. */
  MIMEKIND_CALLBACK,            /* Da...
```

[↑ Back to docs](mime_h_docs.md)

### `MIMEKIND_LAST`

```
  MIMEKIND_MULTIPART,           /* Data is a mime subpart. */
  MIMEKIND_LAST
};
```

[↑ Back to docs](mime_h_docs.md)

### `MIMEKIND_MULTIPART`

```
  MIMEKIND_CALLBACK,            /* Data from `read' callback. */
  MIMEKIND_MULTIPART,           /* Data is a mime subpart. */
  MIMEKIND_LAST
```

[↑ Back to docs](mime_h_docs.md)

### `MIMEKIND_NONE`

```
enum mimekind {
  MIMEKIND_NONE = 0,            /* Part not set. */
  MIMEKIND_DATA,                /* Allocated mime data. */
```

[↑ Back to docs](mime_h_docs.md)

### `MIMESTATE_BEGIN`

```
enum mimestate {
  MIMESTATE_BEGIN,              /* Readback has not yet started. */
  MIMESTATE_CURLHEADERS,        /* In curl-generated headers. */
```

[↑ Back to docs](mime_h_docs.md)

### `MIMESTATE_BODY`

```
  MIMESTATE_EOH,                /* End of headers. */
  MIMESTATE_BODY,               /* Placeholder. */
  MIMESTATE_BOUNDARY1,          /* In boundar...
```

[↑ Back to docs](mime_h_docs.md)

### `MIMESTATE_BOUNDARY1`

```
  MIMESTATE_BODY,               /* Placeholder. */
  MIMESTATE_BOUNDARY1,          /* In boundary prefix. */
  MIMESTATE_BOUNDARY2,          /* In bou...
```

[↑ Back to docs](mime_h_docs.md)

### `MIMESTATE_BOUNDARY2`

```
  MIMESTATE_BOUNDARY1,          /* In boundary prefix. */
  MIMESTATE_BOUNDARY2,          /* In boundary. */
  MIMESTATE_CONTENT,            /* In con...
```

[↑ Back to docs](mime_h_docs.md)

### `MIMESTATE_CONTENT`

```
  MIMESTATE_BOUNDARY2,          /* In boundary. */
  MIMESTATE_CONTENT,            /* In content. */
  MIMESTATE_END,                /* End of part re...
```

[↑ Back to docs](mime_h_docs.md)

### `MIMESTATE_CURLHEADERS`

```
  MIMESTATE_BEGIN,              /* Readback has not yet started. */
  MIMESTATE_CURLHEADERS,        /* In curl-generated headers. */
  MIMESTATE_USERH...
```

[↑ Back to docs](mime_h_docs.md)

### `MIMESTATE_END`

```
  MIMESTATE_CONTENT,            /* In content. */
  MIMESTATE_END,                /* End of part reached. */
  MIMESTATE_LAST
```

[↑ Back to docs](mime_h_docs.md)

### `MIMESTATE_EOH`

```
  MIMESTATE_USERHEADERS,        /* In caller's supplied headers. */
  MIMESTATE_EOH,                /* End of headers. */
  MIMESTATE_BODY,           ...
```

[↑ Back to docs](mime_h_docs.md)

### `MIMESTATE_LAST`

```
  MIMESTATE_END,                /* End of part reached. */
  MIMESTATE_LAST
};
```

[↑ Back to docs](mime_h_docs.md)

### `MIMESTATE_USERHEADERS`

```
  MIMESTATE_CURLHEADERS,        /* In curl-generated headers. */
  MIMESTATE_USERHEADERS,        /* In caller's supplied headers. */
  MIMESTATE_EOH, ...
```

[↑ Back to docs](mime_h_docs.md)

### `MIMESTRATEGY_FORM`

```
  MIMESTRATEGY_MAIL,            /* Mime mail. */
  MIMESTRATEGY_FORM,            /* HTTP post form. */
  MIMESTRATEGY_LAST
```

[↑ Back to docs](mime_h_docs.md)

### `MIMESTRATEGY_LAST`

```
  MIMESTRATEGY_FORM,            /* HTTP post form. */
  MIMESTRATEGY_LAST
};
```

[↑ Back to docs](mime_h_docs.md)

### `MIMESTRATEGY_MAIL`

```
enum mimestrategy {
  MIMESTRATEGY_MAIL,            /* Mime mail. */
  MIMESTRATEGY_FORM,            /* HTTP post form. */
```

[↑ Back to docs](mime_h_docs.md)

### `MIME_BODY_ONLY`

```
#define MIME_USERHEADERS_OWNER  (1 << 0)
#define MIME_BODY_ONLY          (1 << 1)
#define MIME_FAST_READ          (1 << 2)
```

[↑ Back to docs](mime_h_docs.md)

### `MIME_BOUNDARY_DASHES`

```

#define MIME_BOUNDARY_DASHES            24  /* leading boundary dashes */
#define MIME_RAND_BOUNDARY_CHARS        22  /* Nb. of random boundary chars...
```

[↑ Back to docs](mime_h_docs.md)

### `MIME_BOUNDARY_LEN`

```
/* Boundary string length. */
#define MIME_BOUNDARY_LEN (MIME_BOUNDARY_DASHES + MIME_RAND_BOUNDARY_CHARS)

```

[↑ Back to docs](mime_h_docs.md)

### `MIME_FAST_READ`

```
#define MIME_BODY_ONLY          (1 << 1)
#define MIME_FAST_READ          (1 << 2)

```

[↑ Back to docs](mime_h_docs.md)

### `MIME_RAND_BOUNDARY_CHARS`

```
#define MIME_BOUNDARY_DASHES            24  /* leading boundary dashes */
#define MIME_RAND_BOUNDARY_CHARS        22  /* Nb. of random boundary chars....
```

[↑ Back to docs](mime_h_docs.md)

### `MIME_USERHEADERS_OWNER`

```
/* Part flags. */
#define MIME_USERHEADERS_OWNER  (1 << 0)
#define MIME_BODY_ONLY          (1 << 1)
```

[↑ Back to docs](mime_h_docs.md)

### `MULTIPART_CONTENTTYPE_DEFAULT`

```
#define FILE_CONTENTTYPE_DEFAULT        "application/octet-stream"
#define MULTIPART_CONTENTTYPE_DEFAULT   "multipart/mixed"
#define DISPOSITION_DEFAU...
```

[↑ Back to docs](mime_h_docs.md)

### `Maximum`

```
#define MIME_RAND_BOUNDARY_CHARS        22  /* Nb. of random boundary chars. */
#define MAX_ENCODED_LINE_LENGTH         76  /* Maximum encoded line le...
```

[↑ Back to docs](mime_h_docs.md)

### `Memory`

```
  unsigned int flags;              /* Flags. */
  char *data;                      /* Memory data or filename. */
  curl_read_callback readfunc;     /...
```

[↑ Back to docs](mime_h_docs.md)

### `Mime`

```

/* Mime headers strategies. */
enum mimestrategy {
```

[↑ Back to docs](mime_h_docs.md)

### `mail`

```
enum mimestrategy {
  MIMESTRATEGY_MAIL,            /* Mime mail. */
  MIMESTRATEGY_FORM,            /* HTTP post form. */
```

[↑ Back to docs](mime_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mime_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mime_h_docs.md)

### `mime`

```
/* Part source kinds. */
enum mimekind {
  MIMEKIND_NONE = 0,            /* Part not set. */
```

[↑ Back to docs](mime_h_docs.md)

### `mime_encoder`

```
/* Content transfer encoder. */
struct mime_encoder {
  const char *   name;          /* Encoding name. */
```

[↑ Back to docs](mime_h_docs.md)

### `mime_encoder_state`

```
/* Content transfer encoder state. */
struct mime_encoder_state {
  size_t         pos;           /* Position on output line. */
```

[↑ Back to docs](mime_h_docs.md)

### `mime_state`

```
/* Mime readback state. */
struct mime_state {
  enum mimestate state;       /* Current state token. */
```

[↑ Back to docs](mime_h_docs.md)

### `mimekind`

```
/* Part source kinds. */
enum mimekind {
  MIMEKIND_NONE = 0,            /* Part not set. */
```

[↑ Back to docs](mime_h_docs.md)

### `mimestate`

```
/* Readback state tokens. */
enum mimestate {
  MIMESTATE_BEGIN,              /* Readback has not yet started. */
```

[↑ Back to docs](mime_h_docs.md)

### `mimestrategy`

```
/* Mime headers strategies. */
enum mimestrategy {
  MIMESTRATEGY_MAIL,            /* Mime mail. */
```

[↑ Back to docs](mime_h_docs.md)

### `mimetype`

```
  struct curl_slist *userheaders;  /* Part headers. */
  char *mimetype;                  /* Part mime type. */
  char *filename;                  /* ...
```

[↑ Back to docs](mime_h_docs.md)

### `mixed`

```
#define FILE_CONTENTTYPE_DEFAULT        "application/octet-stream"
#define MULTIPART_CONTENTTYPE_DEFAULT   "multipart/mixed"
#define DISPOSITION_DEFAU...
```

[↑ Back to docs](mime_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mime_h_docs.md)

### `multipart`

```
#define FILE_CONTENTTYPE_DEFAULT        "application/octet-stream"
#define MULTIPART_CONTENTTYPE_DEFAULT   "multipart/mixed"
#define DISPOSITION_DEFAU...
```

[↑ Back to docs](mime_h_docs.md)


## N

### `NULL`

```
#define Curl_mime_prepare_headers(a,b,c,d,e) CURLE_NOT_BUILT_IN
#define Curl_mime_read NULL
#define Curl_creader_set_mime(x,y) ((void)x, CURLE_NOT_BUI...
```

[↑ Back to docs](mime_h_docs.md)

### `Next`

```
  size_t         pos;           /* Position on output line. */
  size_t         bufbeg;        /* Next data index in input buffer. */
  size_t        ...
```

[↑ Back to docs](mime_h_docs.md)

### `Nothing`

```
#define Curl_mime_cleanpart(x)
#define Curl_mime_duppart(x,y,z) CURLE_OK /* Nothing to duplicate. Succeed */
#define Curl_mime_set_subparts(a,b,c) CUR...
```

[↑ Back to docs](mime_h_docs.md)

### `name`

```
struct mime_encoder {
  const char *   name;          /* Encoding name. */
  size_t         (*encodefunc)(char *buffer, size_t size, bool ateof,
```

[↑ Back to docs](mime_h_docs.md)

### `nextpart`

```
  curl_mime *parent;               /* Parent mime structure. */
  curl_mimepart *nextpart;         /* Forward linked list. */
  enum mimekind kind;   ...
```

[↑ Back to docs](mime_h_docs.md)

### `nitems`

```
                                   enum mimestrategy strategy);
size_t Curl_mime_read(char *buffer, size_t size, size_t nitems,
                      ...
```

[↑ Back to docs](mime_h_docs.md)

### `not`

```
enum mimekind {
  MIMEKIND_NONE = 0,            /* Part not set. */
  MIMEKIND_DATA,                /* Allocated mime data. */
```

[↑ Back to docs](mime_h_docs.md)


## O

### `octet`

```

#define FILE_CONTENTTYPE_DEFAULT        "application/octet-stream"
#define MULTIPART_CONTENTTYPE_DEFAULT   "multipart/mixed"
```

[↑ Back to docs](mime_h_docs.md)

### `offset`

```
  void *ptr;                  /* State-dependent pointer. */
  curl_off_t offset;          /* State-dependent offset. */
};
```

[↑ Back to docs](mime_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mime_h_docs.md)

### `output`

```
struct mime_encoder_state {
  size_t         pos;           /* Position on output line. */
  size_t         bufbeg;        /* Next data index in input...
```

[↑ Back to docs](mime_h_docs.md)


## P

### `Parent`

```
struct curl_mime {
  curl_mimepart *parent;           /* Parent part. */
  curl_mimepart *firstpart;        /* First part. */
```

[↑ Back to docs](mime_h_docs.md)

### `Part`

```

/* Part flags. */
#define MIME_USERHEADERS_OWNER  (1 << 0)
```

[↑ Back to docs](mime_h_docs.md)

### `Placeholder`

```
  MIMESTATE_EOH,                /* End of headers. */
  MIMESTATE_BODY,               /* Placeholder. */
  MIMESTATE_BOUNDARY1,          /* In boundar...
```

[↑ Back to docs](mime_h_docs.md)

### `Position`

```
struct mime_encoder_state {
  size_t         pos;           /* Position on output line. */
  size_t         bufbeg;        /* Next data index in input...
```

[↑ Back to docs](mime_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](mime_h_docs.md)

### `Prototypes`

```

/* Prototypes. */
void Curl_mime_initpart(struct curl_mimepart *part);
```

[↑ Back to docs](mime_h_docs.md)

### `parent`

```
struct curl_mime {
  curl_mimepart *parent;           /* Parent part. */
  curl_mimepart *firstpart;        /* First part. */
```

[↑ Back to docs](mime_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mime_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mime_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mime_h_docs.md)

### `pointer`

```
  enum mimestate state;       /* Current state token. */
  void *ptr;                  /* State-dependent pointer. */
  curl_off_t offset;          /*...
```

[↑ Back to docs](mime_h_docs.md)

### `pos`

```
  MIMESTRATEGY_MAIL,            /* Mime mail. */
  MIMESTRATEGY_FORM,            /* HTTP post form. */
  MIMESTRATEGY_LAST
```

[↑ Back to docs](mime_h_docs.md)

### `post`

```
  MIMESTRATEGY_MAIL,            /* Mime mail. */
  MIMESTRATEGY_FORM,            /* HTTP post form. */
  MIMESTRATEGY_LAST
```

[↑ Back to docs](mime_h_docs.md)

### `prefix`

```
  MIMESTATE_BODY,               /* Placeholder. */
  MIMESTATE_BOUNDARY1,          /* In boundary prefix. */
  MIMESTATE_BOUNDARY2,          /* In bou...
```

[↑ Back to docs](mime_h_docs.md)

### `ptr`

```
  enum mimestate state;       /* Current state token. */
  void *ptr;                  /* State-dependent pointer. */
  curl_off_t offset;          /*...
```

[↑ Back to docs](mime_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mime_h_docs.md)


## R

### `Read`

```

/* Readback state tokens. */
enum mimestate {
```

[↑ Back to docs](mime_h_docs.md)

### `Readback`

```

/* Readback state tokens. */
enum mimestate {
```

[↑ Back to docs](mime_h_docs.md)

### `Remote`

```
  char *mimetype;                  /* Part mime type. */
  char *filename;                  /* Remote filename. */
  char *name;                      ...
```

[↑ Back to docs](mime_h_docs.md)

### `random`

```
#define MIME_BOUNDARY_DASHES            24  /* leading boundary dashes */
#define MIME_RAND_BOUNDARY_CHARS        22  /* Nb. of random boundary chars....
```

[↑ Back to docs](mime_h_docs.md)

### `reached`

```
  MIMESTATE_CONTENT,            /* In content. */
  MIMESTATE_END,                /* End of part reached. */
  MIMESTATE_LAST
```

[↑ Back to docs](mime_h_docs.md)

### `read`

```
  MIMEKIND_FILE,                /* Data from file. */
  MIMEKIND_CALLBACK,            /* Data from `read' callback. */
  MIMEKIND_MULTIPART,          ...
```

[↑ Back to docs](mime_h_docs.md)

### `readback`

```

/* Mime readback state. */
struct mime_state {
```

[↑ Back to docs](mime_h_docs.md)

### `reader`

```
/**
 * Install a client reader as upload source that reads the given
 * mime part.
```

[↑ Back to docs](mime_h_docs.md)

### `readfunc`

```
  char *data;                      /* Memory data or filename. */
  curl_read_callback readfunc;     /* Read function. */
  curl_seek_callback seekfun...
```

[↑ Back to docs](mime_h_docs.md)

### `reads`

```
  struct mime_encoder_state encstate; /* Data encoder state. */
  size_t lastreadstatus;           /* Last read callback returned status. */
};
```

[↑ Back to docs](mime_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mime_h_docs.md)

### `returned`

```
  struct mime_encoder_state encstate; /* Data encoder state. */
  size_t lastreadstatus;           /* Last read callback returned status. */
};
```

[↑ Back to docs](mime_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](mime_h_docs.md)

### `Seek`

```
  curl_read_callback readfunc;     /* Read function. */
  curl_seek_callback seekfunc;     /* Seek function. */
  curl_free_callback freefunc;     /* ...
```

[↑ Back to docs](mime_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mime_h_docs.md)

### `State`

```
  enum mimestate state;       /* Current state token. */
  void *ptr;                  /* State-dependent pointer. */
  curl_off_t offset;          /*...
```

[↑ Back to docs](mime_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](mime_h_docs.md)

### `Succeed`

```
#define Curl_mime_cleanpart(x)
#define Curl_mime_duppart(x,y,z) CURLE_OK /* Nothing to duplicate. Succeed */
#define Curl_mime_set_subparts(a,b,c) CUR...
```

[↑ Back to docs](mime_h_docs.md)

### `seekfunc`

```
  curl_read_callback readfunc;     /* Read function. */
  curl_seek_callback seekfunc;     /* Seek function. */
  curl_free_callback freefunc;     /* ...
```

[↑ Back to docs](mime_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mime_h_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](mime_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mime_h_docs.md)

### `size`

```
#define MAX_ENCODED_LINE_LENGTH         76  /* Maximum encoded line length. */
#define ENCODING_BUFFER_SIZE            256 /* Encoding temp buffers si...
```

[↑ Back to docs](mime_h_docs.md)

### `size_t`

```
  const char *   name;          /* Encoding name. */
  size_t         (*encodefunc)(char *buffer, size_t size, bool ateof,
                           ...
```

[↑ Back to docs](mime_h_docs.md)

### `sizefunc`

```
                               curl_mimepart *part);  /* Encoded read. */
  curl_off_t     (*sizefunc)(curl_mimepart *part);  /* Encoded size. */
};
```

[↑ Back to docs](mime_h_docs.md)

### `slp`

```

CURLcode Curl_mime_add_header(struct curl_slist **slp, const char *fmt, ...)
  CURL_PRINTF(2, 3);
```

[↑ Back to docs](mime_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mime_h_docs.md)

### `source`

```

/* Part source kinds. */
enum mimekind {
```

[↑ Back to docs](mime_h_docs.md)

### `src`

```
                           struct curl_mimepart *dst,
                           const curl_mimepart *src);
CURLcode Curl_mime_set_subparts(struct cur...
```

[↑ Back to docs](mime_h_docs.md)

### `started`

```
enum mimestate {
  MIMESTATE_BEGIN,              /* Readback has not yet started. */
  MIMESTATE_CURLHEADERS,        /* In curl-generated headers. */
```

[↑ Back to docs](mime_h_docs.md)

### `state`

```

/* Readback state tokens. */
enum mimestate {
```

[↑ Back to docs](mime_h_docs.md)

### `status`

```
  struct mime_encoder_state encstate; /* Data encoder state. */
  size_t lastreadstatus;           /* Last read callback returned status. */
};
```

[↑ Back to docs](mime_h_docs.md)

### `strategies`

```

/* Mime headers strategies. */
enum mimestrategy {
```

[↑ Back to docs](mime_h_docs.md)

### `strategy`

```
/* Mime headers strategies. */
enum mimestrategy {
  MIMESTRATEGY_MAIL,            /* Mime mail. */
```

[↑ Back to docs](mime_h_docs.md)

### `stream`

```

#define FILE_CONTENTTYPE_DEFAULT        "application/octet-stream"
#define MULTIPART_CONTENTTYPE_DEFAULT   "multipart/mixed"
```

[↑ Back to docs](mime_h_docs.md)

### `string`

```

/* Boundary string length. */
#define MIME_BOUNDARY_LEN (MIME_BOUNDARY_DASHES + MIME_RAND_BOUNDARY_CHARS)
```

[↑ Back to docs](mime_h_docs.md)

### `struct`

```
/* Content transfer encoder. */
struct mime_encoder {
  const char *   name;          /* Encoding name. */
```

[↑ Back to docs](mime_h_docs.md)

### `structure`

```
struct curl_mimepart {
  curl_mime *parent;               /* Parent mime structure. */
  curl_mimepart *nextpart;         /* Forward linked list. */
```

[↑ Back to docs](mime_h_docs.md)

### `subpart`

```
  MIMEKIND_CALLBACK,            /* Data from `read' callback. */
  MIMEKIND_MULTIPART,           /* Data is a mime subpart. */
  MIMEKIND_LAST
```

[↑ Back to docs](mime_h_docs.md)

### `subparts`

```
                           const curl_mimepart *src);
CURLcode Curl_mime_set_subparts(struct curl_mimepart *part,
                                stru...
```

[↑ Back to docs](mime_h_docs.md)

### `supplied`

```
  MIMESTATE_CURLHEADERS,        /* In curl-generated headers. */
  MIMESTATE_USERHEADERS,        /* In caller's supplied headers. */
  MIMESTATE_EOH, ...
```

[↑ Back to docs](mime_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mime_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mime_h_docs.md)

### `take_ownership`

```
                                struct curl_mime *subparts,
                                int take_ownership);
CURLcode Curl_mime_prepare_headers(st...
```

[↑ Back to docs](mime_h_docs.md)

### `temp`

```
#define MAX_ENCODED_LINE_LENGTH         76  /* Maximum encoded line length. */
#define ENCODING_BUFFER_SIZE            256 /* Encoding temp buffers si...
```

[↑ Back to docs](mime_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mime_h_docs.md)

### `that`

```
/**
 * Install a client reader as upload source that reads the given
 * mime part.
```

[↑ Back to docs](mime_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mime_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mime_h_docs.md)

### `token`

```

/* Readback state tokens. */
enum mimestate {
```

[↑ Back to docs](mime_h_docs.md)

### `tokens`

```

/* Readback state tokens. */
enum mimestate {
```

[↑ Back to docs](mime_h_docs.md)

### `transfer`

```

/* Content transfer encoder. */
struct mime_encoder {
```

[↑ Back to docs](mime_h_docs.md)

### `type`

```
  struct curl_slist *userheaders;  /* Part headers. */
  char *mimetype;                  /* Part mime type. */
  char *filename;                  /* ...
```

[↑ Back to docs](mime_h_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](mime_h_docs.md)

### `unsigned`

```
  enum mimekind kind;              /* The part kind. */
  unsigned int flags;              /* Flags. */
  char *data;                      /* Memory d...
```

[↑ Back to docs](mime_h_docs.md)

### `unused`

```
  size_t         bufbeg;        /* Next data index in input buffer. */
  size_t         bufend;        /* First unused byte index in input buffer. */
...
```

[↑ Back to docs](mime_h_docs.md)

### `upload`

```
/**
 * Install a client reader as upload source that reads the given
 * mime part.
```

[↑ Back to docs](mime_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mime_h_docs.md)

### `userheaders`

```
  struct curl_slist *curlheaders;  /* Part headers. */
  struct curl_slist *userheaders;  /* Part headers. */
  char *mimetype;                  /* Pa...
```

[↑ Back to docs](mime_h_docs.md)


## V

### `void`

```
  enum mimestate state;       /* Current state token. */
  void *ptr;                  /* State-dependent pointer. */
  curl_off_t offset;          /*...
```

[↑ Back to docs](mime_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mime_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mime_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mime_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mime_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mime_h_docs.md)

### `yet`

```
enum mimestate {
  MIMESTATE_BEGIN,              /* Readback has not yet started. */
  MIMESTATE_CURLHEADERS,        /* In curl-generated headers. */
```

[↑ Back to docs](mime_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mime_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
