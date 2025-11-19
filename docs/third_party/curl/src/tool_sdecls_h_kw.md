# Keywords Index: tool_sdecls.h

**Source:** `third_party/curl/src/tool_sdecls.h`
**Total Keywords:** 249

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `Always`

```
 * 'init' member holds original file size or offset at which truncation is
 * taking place. Always zero unless appending to a non-empty regular file.
...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `all`

```
 *
 * 'alloc_filename' member is TRUE when string pointed by 'filename' has been
 * dynamically allocated and 'belongs' to this OutStruct, otherwise F...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `alloc_filename`

```
 *
 * 'alloc_filename' member is TRUE when string pointed by 'filename' has been
 * dynamically allocated and 'belongs' to this OutStruct, otherwise F...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `allocated`

```
 * 'alloc_filename' member is TRUE when string pointed by 'filename' has been
 * dynamically allocated and 'belongs' to this OutStruct, otherwise FALS...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `amount`

```
 *
 * 'bytes' member represents amount written so far.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `any`

```
 * implies that output is 'seekable' and 'appendable' and also that member
 * 'filename' points to filename's string. For any standard stream member
 ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `appendable`

```
 * 's_isreg' member is TRUE when output goes to a regular file, this also
 * implies that output is 'seekable' and 'appendable' and also that member
 ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `appending`

```
 * 'init' member holds original file size or offset at which truncation is
 * taking place. Always zero unless appending to a non-empty regular file.
...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `associated`

```
 *
 * 'config' member is a pointer to associated 'OperationConfig' struct.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)


## B

### `BIN`

```
  TRACE_NONE,  /* no trace/verbose output at all */
  TRACE_BIN,   /* tcpdump inspired look */
  TRACE_ASCII, /* like *BIN but without the hex output ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `been`

```
 *
 * 'alloc_filename' member is TRUE when string pointed by 'filename' has been
 * dynamically allocated and 'belongs' to this OutStruct, otherwise F...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `belongs`

```
 * 'alloc_filename' member is TRUE when string pointed by 'filename' has been
 * dynamically allocated and 'belongs' to this OutStruct, otherwise FALS...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `bits`

```
  char          *infile;    /* file to upload, if GETOUT_UPLOAD is set */
  int            flags;     /* options - composed of GETOUT_* bits */
  int ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `bool`

```
  char *filename;
  bool alloc_filename;
  bool is_cd_filename;
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `bytes`

```
 *
 * 'bytes' member represents amount written so far.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `Complete`

```
/*
 * Complete struct declarations which have OperationConfig struct members,
 * just in case this header is directly included in some source file.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `Content`

```
 * 'is_cd_filename' member is TRUE when string pointed by 'filename' has been
 * set using a server-specified Content-Disposition filename, otherwise ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `call`

```
 * 'alloc_filename' member is TRUE when string pointed by 'filename' has been
 * dynamically allocated and 'belongs' to this OutStruct, otherwise FALS...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `can`

```
 * 'utf8seq' member holds an incomplete UTF-8 sequence destined for the console
 * until it can be completed (1-4 bytes) + NUL.
 */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `case`

```
 * has been fopen'ed, requiring it to be closed later on. In any other
 * case this is FALSE.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `char`

```
struct OutStruct {
  char *filename;
  bool alloc_filename;
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `closed`

```
 * 'fopened' member is TRUE when output goes to a regular file and it
 * has been fopen'ed, requiring it to be closed later on. In any other
 * case t...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `completed`

```
 * 'utf8seq' member holds an incomplete UTF-8 sequence destined for the console
 * until it can be completed (1-4 bytes) + NUL.
 */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `composed`

```
  char          *infile;    /* file to upload, if GETOUT_UPLOAD is set */
  int            flags;     /* options - composed of GETOUT_* bits */
  int ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `config`

```
 *
 * 'config' member is a pointer to associated 'OperationConfig' struct.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `console`

```
 * [Windows]
 * 'utf8seq' member holds an incomplete UTF-8 sequence destined for the console
 * until it can be completed (1-4 bytes) + NUL.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `contain`

```
/*
 * A linked list of these 'getout' nodes contain URL's to fetch,
 * as well as information relative to where URL contents should
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `contents`

```
 * A linked list of these 'getout' nodes contain URL's to fetch,
 * as well as information relative to where URL contents should
 * be stored or which...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `controlling`

```
 *
 * 'stream' member is a pointer to a stream controlling object as returned
 * from a 'fopen' call or a standard stream.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `curl_off_t`

```
  FILE *stream;
  curl_off_t bytes;
  curl_off_t init;
```

[↑ Back to docs](tool_sdecls_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `Disposition`

```
 * 'is_cd_filename' member is TRUE when string pointed by 'filename' has been
 * set using a server-specified Content-Disposition filename, otherwise ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `deal`

```
 * 'filename' member is either a pointer to a filename string or NULL
 * when dealing with a standard stream.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `dealing`

```
 * 'filename' member is either a pointer to a filename string or NULL
 * when dealing with a standard stream.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `declarations`

```
/*
 * Complete struct declarations which have OperationConfig struct members,
 * just in case this header is directly included in some source file.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `deemed`

```

#define GETOUT_OUTFILE    (1<<0)  /* set when outfile is deemed done */
#define GETOUT_URL        (1<<1)  /* set when URL is deemed done */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_TOOL_SDECLS_H
#define HEADER_CURL_TOOL_SDECLS_H
/***************************************************************************
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `destined`

```
 * [Windows]
 * 'utf8seq' member holds an incomplete UTF-8 sequence destined for the console
 * until it can be completed (1-4 bytes) + NUL.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `directly`

```
 * Complete struct declarations which have OperationConfig struct members,
 * just in case this header is directly included in some source file.
 */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `done`

```

#define GETOUT_OUTFILE    (1<<0)  /* set when outfile is deemed done */
#define GETOUT_URL        (1<<1)  /* set when URL is deemed done */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `dynamically`

```
 * 'alloc_filename' member is TRUE when string pointed by 'filename' has been
 * dynamically allocated and 'belongs' to this OutStruct, otherwise FALS...
```

[↑ Back to docs](tool_sdecls_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `empty`

```
 * 'init' member holds original file size or offset at which truncation is
 * taking place. Always zero unless appending to a non-empty regular file.
...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `endif`

```
  unsigned char utf8seq[5];
#endif
};
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `enum`

```
/*
 * 'trace' enumeration represents curl's output look'n feel possibilities.
 */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `enumeration`

```
/*
 * 'trace' enumeration represents curl's output look'n feel possibilities.
 */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)


## F

### `FALSE`

```
 * 'alloc_filename' member is TRUE when string pointed by 'filename' has been
 * dynamically allocated and 'belongs' to this OutStruct, otherwise FALS...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `FILE`

```
  bool fopened;
  FILE *stream;
  curl_off_t bytes;
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `For`

```
 * implies that output is 'seekable' and 'appendable' and also that member
 * 'filename' points to filename's string. For any standard stream member
 ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `far`

```
 *
 * 'bytes' member represents amount written so far.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `feel`

```
/*
 * 'trace' enumeration represents curl's output look'n feel possibilities.
 */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `fetch`

```
/*
 * A linked list of these 'getout' nodes contain URL's to fetch,
 * as well as information relative to where URL contents should
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `filename`

```
 *
 * 'filename' member is either a pointer to a filename string or NULL
 * when dealing with a standard stream.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `first`

```
typedef enum {
  HTTPREQ_UNSPEC,  /* first in list */
  HTTPREQ_GET,
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `flags`

```
  char          *infile;    /* file to upload, if GETOUT_UPLOAD is set */
  int            flags;     /* options - composed of GETOUT_* bits */
  int ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `fopen`

```
 *
 * 'fopened' member is TRUE when output goes to a regular file and it
 * has been fopen'ed, requiring it to be closed later on. In any other
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `fopened`

```
 *
 * 'fopened' member is TRUE when output goes to a regular file and it
 * has been fopen'ed, requiring it to be closed later on. In any other
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `for`

```
/*
 * OutStruct variables keep track of information relative to curl's
 * output writing, which may take place to a standard stream or a file.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `from`

```
 * 'stream' member is a pointer to a stream controlling object as returned
 * from a 'fopen' call or a standard stream.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)


## G

### `GETOUT_`

```
  char          *outfile;   /* where to store the output */
  char          *infile;    /* file to upload, if GETOUT_UPLOAD is set */
  int           ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `GETOUT_NOUPLOAD`

```
#define GETOUT_UPLOAD     (1<<3)  /* if set, -T has been used */
#define GETOUT_NOUPLOAD   (1<<4)  /* if set, -T "" has been used */

```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `GETOUT_OUTFILE`

```

#define GETOUT_OUTFILE    (1<<0)  /* set when outfile is deemed done */
#define GETOUT_URL        (1<<1)  /* set when URL is deemed done */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `GETOUT_UPLOAD`

```
  char          *outfile;   /* where to store the output */
  char          *infile;    /* file to upload, if GETOUT_UPLOAD is set */
  int           ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `GETOUT_URL`

```
#define GETOUT_OUTFILE    (1<<0)  /* set when outfile is deemed done */
#define GETOUT_URL        (1<<1)  /* set when URL is deemed done */
#define GE...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `GETOUT_USEREMOTE`

```
#define GETOUT_URL        (1<<1)  /* set when URL is deemed done */
#define GETOUT_USEREMOTE  (1<<2)  /* use remote filename locally */
#define GETOUT...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `getout`

```
/*
 * A linked list of these 'getout' nodes contain URL's to fetch,
 * as well as information relative to where URL contents should
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `goes`

```
 *
 * 's_isreg' member is TRUE when output goes to a regular file, this also
 * implies that output is 'seekable' and 'appendable' and also that membe...
```

[↑ Back to docs](tool_sdecls_h_docs.md)


## H

### `HEADER_CURL_TOOL_SDECLS_H`

```
#ifndef HEADER_CURL_TOOL_SDECLS_H
#define HEADER_CURL_TOOL_SDECLS_H
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `HTTP`

```
/*
 * 'HttpReq' enumeration represents HTTP request types.
 */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `HTTPREQ_GET`

```
  HTTPREQ_UNSPEC,  /* first in list */
  HTTPREQ_GET,
  HTTPREQ_HEAD,
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `HTTPREQ_HEAD`

```
  HTTPREQ_GET,
  HTTPREQ_HEAD,
  HTTPREQ_MIMEPOST,
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `HTTPREQ_MIMEPOST`

```
  HTTPREQ_HEAD,
  HTTPREQ_MIMEPOST,
  HTTPREQ_SIMPLEPOST,
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `HTTPREQ_PUT`

```
  HTTPREQ_SIMPLEPOST,
  HTTPREQ_PUT
} HttpReq;
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `HTTPREQ_SIMPLEPOST`

```
  HTTPREQ_MIMEPOST,
  HTTPREQ_SIMPLEPOST,
  HTTPREQ_PUT
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `HTTPREQ_UNSPEC`

```
typedef enum {
  HTTPREQ_UNSPEC,  /* first in list */
  HTTPREQ_GET,
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `HttpReq`

```
/*
 * 'HttpReq' enumeration represents HTTP request types.
 */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `has`

```
 *
 * 'alloc_filename' member is TRUE when string pointed by 'filename' has been
 * dynamically allocated and 'belongs' to this OutStruct, otherwise F...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `header`

```
 * Complete struct declarations which have OperationConfig struct members,
 * just in case this header is directly included in some source file.
 */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `hex`

```
  TRACE_BIN,   /* tcpdump inspired look */
  TRACE_ASCII, /* like *BIN but without the hex output */
  TRACE_PLAIN  /* -v/--verbose type */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `holds`

```
 *
 * 'init' member holds original file size or offset at which truncation is
 * taking place. Always zero unless appending to a non-empty regular fil...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `ifdef`

```
  curl_off_t init;
#ifdef _WIN32
  unsigned char utf8seq[5];
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_TOOL_SDECLS_H
#define HEADER_CURL_TOOL_SDECLS_H
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `implies`

```
 * 's_isreg' member is TRUE when output goes to a regular file, this also
 * implies that output is 'seekable' and 'appendable' and also that member
 ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `included`

```
 * Complete struct declarations which have OperationConfig struct members,
 * just in case this header is directly included in some source file.
 */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `incomplete`

```
 * [Windows]
 * 'utf8seq' member holds an incomplete UTF-8 sequence destined for the console
 * until it can be completed (1-4 bytes) + NUL.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `infile`

```
  char          *outfile;   /* where to store the output */
  char          *infile;    /* file to upload, if GETOUT_UPLOAD is set */
  int           ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `information`

```
/*
 * OutStruct variables keep track of information relative to curl's
 * output writing, which may take place to a standard stream or a file.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `init`

```
 *
 * 'init' member holds original file size or offset at which truncation is
 * taking place. Always zero unless appending to a non-empty regular fil...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `inspired`

```
  TRACE_NONE,  /* no trace/verbose output at all */
  TRACE_BIN,   /* tcpdump inspired look */
  TRACE_ASCII, /* like *BIN but without the hex output ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `int`

```
 *
 * 'filename' member is either a pointer to a filename string or NULL
 * when dealing with a standard stream.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `invocation`

```
  int            flags;     /* options - composed of GETOUT_* bits */
  int            num;       /* which URL number in an invocation */
};
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `is_cd_filename`

```
 *
 * 'is_cd_filename' member is TRUE when string pointed by 'filename' has been
 * set using a server-specified Content-Disposition filename, otherwi...
```

[↑ Back to docs](tool_sdecls_h_docs.md)


## J

### `just`

```
 * Complete struct declarations which have OperationConfig struct members,
 * just in case this header is directly included in some source file.
 */
```

[↑ Back to docs](tool_sdecls_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `keep`

```
/*
 * OutStruct variables keep track of information relative to curl's
 * output writing, which may take place to a standard stream or a file.
```

[↑ Back to docs](tool_sdecls_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `later`

```
 * 'fopened' member is TRUE when output goes to a regular file and it
 * has been fopen'ed, requiring it to be closed later on. In any other
 * case t...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `like`

```
  TRACE_BIN,   /* tcpdump inspired look */
  TRACE_ASCII, /* like *BIN but without the hex output */
  TRACE_PLAIN  /* -v/--verbose type */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `linked`

```
/*
 * A linked list of these 'getout' nodes contain URL's to fetch,
 * as well as information relative to where URL contents should
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `list`

```
/*
 * A linked list of these 'getout' nodes contain URL's to fetch,
 * as well as information relative to where URL contents should
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `locally`

```
#define GETOUT_URL        (1<<1)  /* set when URL is deemed done */
#define GETOUT_USEREMOTE  (1<<2)  /* use remote filename locally */
#define GETOUT...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `look`

```
/*
 * 'trace' enumeration represents curl's output look'n feel possibilities.
 */
```

[↑ Back to docs](tool_sdecls_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `member`

```
 *
 * 'filename' member is either a pointer to a filename string or NULL
 * when dealing with a standard stream.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `members`

```
/*
 * Complete struct declarations which have OperationConfig struct members,
 * just in case this header is directly included in some source file.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_sdecls_h_docs.md)


## N

### `NUL`

```
 *
 * 'filename' member is either a pointer to a filename string or NULL
 * when dealing with a standard stream.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `NULL`

```
 *
 * 'filename' member is either a pointer to a filename string or NULL
 * when dealing with a standard stream.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `next`

```
struct getout {
  struct getout *next;      /* next one */
  char          *url;       /* the URL we deal with */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `nodes`

```
/*
 * A linked list of these 'getout' nodes contain URL's to fetch,
 * as well as information relative to where URL contents should
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `non`

```
 * 'init' member holds original file size or offset at which truncation is
 * taking place. Always zero unless appending to a non-empty regular file.
...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `num`

```
  int            flags;     /* options - composed of GETOUT_* bits */
  int            num;       /* which URL number in an invocation */
};
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `number`

```
  int            flags;     /* options - composed of GETOUT_* bits */
  int            num;       /* which URL number in an invocation */
};
```

[↑ Back to docs](tool_sdecls_h_docs.md)


## O

### `OperationConfig`

```
 *
 * 'config' member is a pointer to associated 'OperationConfig' struct.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `OutStruct`

```
/*
 * OutStruct variables keep track of information relative to curl's
 * output writing, which may take place to a standard stream or a file.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `object`

```
 *
 * 'stream' member is a pointer to a stream controlling object as returned
 * from a 'fopen' call or a standard stream.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `offset`

```
 *
 * 'init' member holds original file size or offset at which truncation is
 * taking place. Always zero unless appending to a non-empty regular fil...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `one`

```
struct getout {
  struct getout *next;      /* next one */
  char          *url;       /* the URL we deal with */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `options`

```
  char          *infile;    /* file to upload, if GETOUT_UPLOAD is set */
  int            flags;     /* options - composed of GETOUT_* bits */
  int ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `original`

```
 *
 * 'init' member holds original file size or offset at which truncation is
 * taking place. Always zero unless appending to a non-empty regular fil...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `other`

```
 * 'alloc_filename' member is TRUE when string pointed by 'filename' has been
 * dynamically allocated and 'belongs' to this OutStruct, otherwise FALS...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `otherwise`

```
 * 'alloc_filename' member is TRUE when string pointed by 'filename' has been
 * dynamically allocated and 'belongs' to this OutStruct, otherwise FALS...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `outfile`

```
  char          *url;       /* the URL we deal with */
  char          *outfile;   /* where to store the output */
  char          *infile;    /* file...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `output`

```
 * OutStruct variables keep track of information relative to curl's
 * output writing, which may take place to a standard stream or a file.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `place`

```
 * OutStruct variables keep track of information relative to curl's
 * output writing, which may take place to a standard stream or a file.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `pointed`

```
 *
 * 'alloc_filename' member is TRUE when string pointed by 'filename' has been
 * dynamically allocated and 'belongs' to this OutStruct, otherwise F...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `pointer`

```
 *
 * 'filename' member is either a pointer to a filename string or NULL
 * when dealing with a standard stream.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `points`

```
 * implies that output is 'seekable' and 'appendable' and also that member
 * 'filename' points to filename's string. For any standard stream member
 ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `possibilities`

```
/*
 * 'trace' enumeration represents curl's output look'n feel possibilities.
 */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_sdecls_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `regular`

```
 *
 * 's_isreg' member is TRUE when output goes to a regular file, this also
 * implies that output is 'seekable' and 'appendable' and also that membe...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `relative`

```
/*
 * OutStruct variables keep track of information relative to curl's
 * output writing, which may take place to a standard stream or a file.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `remote`

```
#define GETOUT_URL        (1<<1)  /* set when URL is deemed done */
#define GETOUT_USEREMOTE  (1<<2)  /* use remote filename locally */
#define GETOUT...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `represents`

```
 *
 * 'bytes' member represents amount written so far.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `request`

```
/*
 * 'HttpReq' enumeration represents HTTP request types.
 */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `requiring`

```
 * 'fopened' member is TRUE when output goes to a regular file and it
 * has been fopen'ed, requiring it to be closed later on. In any other
 * case t...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `returned`

```
 *
 * 'stream' member is a pointer to a stream controlling object as returned
 * from a 'fopen' call or a standard stream.
```

[↑ Back to docs](tool_sdecls_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `s_isreg`

```
 *
 * 's_isreg' member is TRUE when output goes to a regular file, this also
 * implies that output is 'seekable' and 'appendable' and also that membe...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `seekable`

```
 * 's_isreg' member is TRUE when output goes to a regular file, this also
 * implies that output is 'seekable' and 'appendable' and also that member
 ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `sequence`

```
 * [Windows]
 * 'utf8seq' member holds an incomplete UTF-8 sequence destined for the console
 * until it can be completed (1-4 bytes) + NUL.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `server`

```
 * 'is_cd_filename' member is TRUE when string pointed by 'filename' has been
 * set using a server-specified Content-Disposition filename, otherwise ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `set`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `size`

```
 *
 * 'init' member holds original file size or offset at which truncation is
 * taking place. Always zero unless appending to a non-empty regular fil...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `some`

```
 * Complete struct declarations which have OperationConfig struct members,
 * just in case this header is directly included in some source file.
 */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `source`

```
 * Complete struct declarations which have OperationConfig struct members,
 * just in case this header is directly included in some source file.
 */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `specified`

```
 * 'is_cd_filename' member is TRUE when string pointed by 'filename' has been
 * set using a server-specified Content-Disposition filename, otherwise ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `standard`

```
 * OutStruct variables keep track of information relative to curl's
 * output writing, which may take place to a standard stream or a file.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `store`

```
 * as well as information relative to where URL contents should
 * be stored or which file should be uploaded.
 */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `stored`

```
 * as well as information relative to where URL contents should
 * be stored or which file should be uploaded.
 */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `stream`

```
 * OutStruct variables keep track of information relative to curl's
 * output writing, which may take place to a standard stream or a file.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `string`

```
 *
 * 'filename' member is either a pointer to a filename string or NULL
 * when dealing with a standard stream.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `struct`

```
 *
 * 'config' member is a pointer to associated 'OperationConfig' struct.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)


## T

### `TRACE_ASCII`

```
  TRACE_BIN,   /* tcpdump inspired look */
  TRACE_ASCII, /* like *BIN but without the hex output */
  TRACE_PLAIN  /* -v/--verbose type */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `TRACE_BIN`

```
  TRACE_NONE,  /* no trace/verbose output at all */
  TRACE_BIN,   /* tcpdump inspired look */
  TRACE_ASCII, /* like *BIN but without the hex output ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `TRACE_NONE`

```
typedef enum {
  TRACE_NONE,  /* no trace/verbose output at all */
  TRACE_BIN,   /* tcpdump inspired look */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `TRACE_PLAIN`

```
  TRACE_ASCII, /* like *BIN but without the hex output */
  TRACE_PLAIN  /* -v/--verbose type */
} trace;
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `TRUE`

```
 *
 * 'alloc_filename' member is TRUE when string pointed by 'filename' has been
 * dynamically allocated and 'belongs' to this OutStruct, otherwise F...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `take`

```
 * OutStruct variables keep track of information relative to curl's
 * output writing, which may take place to a standard stream or a file.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `taking`

```
 * 'init' member holds original file size or offset at which truncation is
 * taking place. Always zero unless appending to a non-empty regular file.
...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `tcpdump`

```
  TRACE_NONE,  /* no trace/verbose output at all */
  TRACE_BIN,   /* tcpdump inspired look */
  TRACE_ASCII, /* like *BIN but without the hex output ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `that`

```
 * 's_isreg' member is TRUE when output goes to a regular file, this also
 * implies that output is 'seekable' and 'appendable' and also that member
 ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `these`

```
/*
 * A linked list of these 'getout' nodes contain URL's to fetch,
 * as well as information relative to where URL contents should
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `tool_cfgable`

```

#include "tool_cfgable.h"

```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `trace`

```
/*
 * 'trace' enumeration represents curl's output look'n feel possibilities.
 */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `track`

```
/*
 * OutStruct variables keep track of information relative to curl's
 * output writing, which may take place to a standard stream or a file.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `truncation`

```
 *
 * 'init' member holds original file size or offset at which truncation is
 * taking place. Always zero unless appending to a non-empty regular fil...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `type`

```

typedef enum {
  TRACE_NONE,  /* no trace/verbose output at all */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `typedef`

```

typedef enum {
  TRACE_NONE,  /* no trace/verbose output at all */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `types`

```
/*
 * 'HttpReq' enumeration represents HTTP request types.
 */
```

[↑ Back to docs](tool_sdecls_h_docs.md)


## U

### `URL`

```
#ifndef HEADER_CURL_TOOL_SDECLS_H
#define HEADER_CURL_TOOL_SDECLS_H
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `UTF`

```
 * [Windows]
 * 'utf8seq' member holds an incomplete UTF-8 sequence destined for the console
 * until it can be completed (1-4 bytes) + NUL.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `unless`

```
 * 'init' member holds original file size or offset at which truncation is
 * taking place. Always zero unless appending to a non-empty regular file.
...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `unsigned`

```
#ifdef _WIN32
  unsigned char utf8seq[5];
#endif
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `until`

```
 * 'utf8seq' member holds an incomplete UTF-8 sequence destined for the console
 * until it can be completed (1-4 bytes) + NUL.
 */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `upload`

```
 * as well as information relative to where URL contents should
 * be stored or which file should be uploaded.
 */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `uploaded`

```
 * as well as information relative to where URL contents should
 * be stored or which file should be uploaded.
 */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `used`

```
#define GETOUT_USEREMOTE  (1<<2)  /* use remote filename locally */
#define GETOUT_UPLOAD     (1<<3)  /* if set, -T has been used */
#define GETOUT_NO...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `using`

```
 * 'is_cd_filename' member is TRUE when string pointed by 'filename' has been
 * set using a server-specified Content-Disposition filename, otherwise ...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `utf8seq`

```
 * [Windows]
 * 'utf8seq' member holds an incomplete UTF-8 sequence destined for the console
 * until it can be completed (1-4 bytes) + NUL.
```

[↑ Back to docs](tool_sdecls_h_docs.md)


## V

### `variables`

```
/*
 * OutStruct variables keep track of information relative to curl's
 * output writing, which may take place to a standard stream or a file.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `verbose`

```
typedef enum {
  TRACE_NONE,  /* no trace/verbose output at all */
  TRACE_BIN,   /* tcpdump inspired look */
```

[↑ Back to docs](tool_sdecls_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `Windows`

```
 *
 * [Windows]
 * 'utf8seq' member holds an incomplete UTF-8 sequence destined for the console
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `well`

```
 * A linked list of these 'getout' nodes contain URL's to fetch,
 * as well as information relative to where URL contents should
 * be stored or which...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `when`

```
 * 'filename' member is either a pointer to a filename string or NULL
 * when dealing with a standard stream.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `where`

```
 * A linked list of these 'getout' nodes contain URL's to fetch,
 * as well as information relative to where URL contents should
 * be stored or which...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `will`

```
 * 'filename' points to filename's string. For any standard stream member
 * 's_isreg' will be FALSE.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `with`

```
 * 'filename' member is either a pointer to a filename string or NULL
 * when dealing with a standard stream.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `without`

```
  TRACE_BIN,   /* tcpdump inspired look */
  TRACE_ASCII, /* like *BIN but without the hex output */
  TRACE_PLAIN  /* -v/--verbose type */
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `writing`

```
 * OutStruct variables keep track of information relative to curl's
 * output writing, which may take place to a standard stream or a file.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `written`

```
 *
 * 'bytes' member represents amount written so far.
 *
```

[↑ Back to docs](tool_sdecls_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_sdecls_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_sdecls_h_docs.md)


## Z

### `zero`

```
 * 'init' member holds original file size or offset at which truncation is
 * taking place. Always zero unless appending to a non-empty regular file.
...
```

[↑ Back to docs](tool_sdecls_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
