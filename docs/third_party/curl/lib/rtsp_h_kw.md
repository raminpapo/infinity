# Keywords Index: rtsp.h

**Source:** `third_party/curl/lib/rtsp.h`
**Total Keywords:** 116

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](rtsp_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rtsp_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rtsp_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rtsp_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rtsp_h_docs.md)


## B

### `BIT`

```
  rtp_parse_st state;
  BIT(in_header);
};
```

[↑ Back to docs](rtsp_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](rtsp_h_docs.md)

### `buf`

```
struct rtsp_conn {
  struct dynbuf buf;
  int rtp_channel;
```

[↑ Back to docs](rtsp_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rtsp_h_docs.md)

### `CSeq`

```
struct RTSP {
  long CSeq_sent; /* CSeq of this request */
  long CSeq_recv; /* CSeq received */
```

[↑ Back to docs](rtsp_h_docs.md)

### `CSeq_recv`

```
  long CSeq_sent; /* CSeq of this request */
  long CSeq_recv; /* CSeq received */
};
```

[↑ Back to docs](rtsp_h_docs.md)

### `CSeq_sent`

```
struct RTSP {
  long CSeq_sent; /* CSeq of this request */
  long CSeq_recv; /* CSeq received */
```

[↑ Back to docs](rtsp_h_docs.md)

### `CURLE_NOT_BUILT_IN`

```
/* disabled */
#define Curl_rtsp_parseheader(x,y) CURLE_NOT_BUILT_IN

```

[↑ Back to docs](rtsp_h_docs.md)

### `CURL_DISABLE_RTSP`

```
#ifdef USE_HYPER
#define CURL_DISABLE_RTSP 1
#endif
```

[↑ Back to docs](rtsp_h_docs.md)

### `CURLcode`

```

CURLcode Curl_rtsp_parseheader(struct Curl_easy *data, const char *header);

```

[↑ Back to docs](rtsp_h_docs.md)

### `Connection`

```
/*
 * RTSP Connection data
 *
```

[↑ Back to docs](rtsp_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](rtsp_h_docs.md)

### `Curl_easy`

```

CURLcode Curl_rtsp_parseheader(struct Curl_easy *data, const char *header);

```

[↑ Back to docs](rtsp_h_docs.md)

### `Curl_handler`

```

extern const struct Curl_handler Curl_handler_rtsp;

```

[↑ Back to docs](rtsp_h_docs.md)

### `Curl_handler_rtsp`

```

extern const struct Curl_handler Curl_handler_rtsp;

```

[↑ Back to docs](rtsp_h_docs.md)

### `Curl_rtsp_parseheader`

```

CURLcode Curl_rtsp_parseheader(struct Curl_easy *data, const char *header);

```

[↑ Back to docs](rtsp_h_docs.md)

### `Currently`

```
 *
 * Currently, only used for tracking incomplete RTP data reads
 */
```

[↑ Back to docs](rtsp_h_docs.md)

### `char`

```

CURLcode Curl_rtsp_parseheader(struct Curl_easy *data, const char *header);

```

[↑ Back to docs](rtsp_h_docs.md)

### `const`

```

extern const struct Curl_handler Curl_handler_rtsp;

```

[↑ Back to docs](rtsp_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](rtsp_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rtsp_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rtsp_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rtsp_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](rtsp_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](rtsp_h_docs.md)

### `data`

```

CURLcode Curl_rtsp_parseheader(struct Curl_easy *data, const char *header);

```

[↑ Back to docs](rtsp_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_RTSP_H
#define HEADER_CURL_RTSP_H
/***************************************************************************
```

[↑ Back to docs](rtsp_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rtsp_h_docs.md)

### `disabled`

```
#else
/* disabled */
#define Curl_rtsp_parseheader(x,y) CURLE_NOT_BUILT_IN
```

[↑ Back to docs](rtsp_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rtsp_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](rtsp_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rtsp_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rtsp_h_docs.md)

### `dynbuf`

```
struct rtsp_conn {
  struct dynbuf buf;
  int rtp_channel;
```

[↑ Back to docs](rtsp_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](rtsp_h_docs.md)

### `else`

```

#else
/* disabled */
```

[↑ Back to docs](rtsp_h_docs.md)

### `endif`

```
#define CURL_DISABLE_RTSP 1
#endif

```

[↑ Back to docs](rtsp_h_docs.md)

### `enum`

```

typedef enum {
  RTP_PARSE_SKIP,
```

[↑ Back to docs](rtsp_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](rtsp_h_docs.md)

### `extern`

```

extern const struct Curl_handler Curl_handler_rtsp;

```

[↑ Back to docs](rtsp_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rtsp_h_docs.md)

### `for`

```
 *
 * Currently, only used for tracking incomplete RTP data reads
 */
```

[↑ Back to docs](rtsp_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](rtsp_h_docs.md)


## H

### `HEADER_CURL_RTSP_H`

```
#ifndef HEADER_CURL_RTSP_H
#define HEADER_CURL_RTSP_H
```

[↑ Back to docs](rtsp_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rtsp_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](rtsp_h_docs.md)

### `header`

```

CURLcode Curl_rtsp_parseheader(struct Curl_easy *data, const char *header);

```

[↑ Back to docs](rtsp_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rtsp_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rtsp_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](rtsp_h_docs.md)

### `ifdef`

```
 ***************************************************************************/
#ifdef USE_HYPER
#define CURL_DISABLE_RTSP 1
```

[↑ Back to docs](rtsp_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_RTSP_H
#define HEADER_CURL_RTSP_H
```

[↑ Back to docs](rtsp_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](rtsp_h_docs.md)

### `in_header`

```
  rtp_parse_st state;
  BIT(in_header);
};
```

[↑ Back to docs](rtsp_h_docs.md)

### `incomplete`

```
 *
 * Currently, only used for tracking incomplete RTP data reads
 */
```

[↑ Back to docs](rtsp_h_docs.md)

### `int`

```
  struct dynbuf buf;
  int rtp_channel;
  size_t rtp_len;
```

[↑ Back to docs](rtsp_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](rtsp_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](rtsp_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rtsp_h_docs.md)

### `long`

```
struct RTSP {
  long CSeq_sent; /* CSeq of this request */
  long CSeq_recv; /* CSeq received */
```

[↑ Back to docs](rtsp_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rtsp_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rtsp_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rtsp_h_docs.md)


## O

### `only`

```
 *
 * Currently, only used for tracking incomplete RTP data reads
 */
```

[↑ Back to docs](rtsp_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rtsp_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](rtsp_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rtsp_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](rtsp_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](rtsp_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rtsp_h_docs.md)


## R

### `RTP`

```
typedef enum {
  RTP_PARSE_SKIP,
  RTP_PARSE_CHANNEL,
```

[↑ Back to docs](rtsp_h_docs.md)

### `RTP_PARSE_CHANNEL`

```
  RTP_PARSE_SKIP,
  RTP_PARSE_CHANNEL,
  RTP_PARSE_LEN,
```

[↑ Back to docs](rtsp_h_docs.md)

### `RTP_PARSE_DATA`

```
  RTP_PARSE_LEN,
  RTP_PARSE_DATA
} rtp_parse_st;
```

[↑ Back to docs](rtsp_h_docs.md)

### `RTP_PARSE_LEN`

```
  RTP_PARSE_CHANNEL,
  RTP_PARSE_LEN,
  RTP_PARSE_DATA
```

[↑ Back to docs](rtsp_h_docs.md)

### `RTP_PARSE_SKIP`

```
typedef enum {
  RTP_PARSE_SKIP,
  RTP_PARSE_CHANNEL,
```

[↑ Back to docs](rtsp_h_docs.md)

### `RTSP`

```
#ifndef HEADER_CURL_RTSP_H
#define HEADER_CURL_RTSP_H
```

[↑ Back to docs](rtsp_h_docs.md)

### `reads`

```
 *
 * Currently, only used for tracking incomplete RTP data reads
 */
```

[↑ Back to docs](rtsp_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rtsp_h_docs.md)

### `request`

```
struct RTSP {
  long CSeq_sent; /* CSeq of this request */
  long CSeq_recv; /* CSeq received */
```

[↑ Back to docs](rtsp_h_docs.md)

### `rtp_channel`

```
  struct dynbuf buf;
  int rtp_channel;
  size_t rtp_len;
```

[↑ Back to docs](rtsp_h_docs.md)

### `rtp_len`

```
  int rtp_channel;
  size_t rtp_len;
  rtp_parse_st state;
```

[↑ Back to docs](rtsp_h_docs.md)

### `rtp_parse_st`

```
  RTP_PARSE_DATA
} rtp_parse_st;
/*
```

[↑ Back to docs](rtsp_h_docs.md)

### `rtsp_conn`

```
 */
struct rtsp_conn {
  struct dynbuf buf;
```

[↑ Back to docs](rtsp_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](rtsp_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](rtsp_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](rtsp_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rtsp_h_docs.md)

### `setup`

```
/****************************************************************************
 * RTSP unique setup
 **************************************************...
```

[↑ Back to docs](rtsp_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rtsp_h_docs.md)

### `size_t`

```
  int rtp_channel;
  size_t rtp_len;
  rtp_parse_st state;
```

[↑ Back to docs](rtsp_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rtsp_h_docs.md)

### `state`

```
  size_t rtp_len;
  rtp_parse_st state;
  BIT(in_header);
```

[↑ Back to docs](rtsp_h_docs.md)

### `struct`

```

extern const struct Curl_handler Curl_handler_rtsp;

```

[↑ Back to docs](rtsp_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rtsp_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rtsp_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rtsp_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rtsp_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rtsp_h_docs.md)

### `tracking`

```
 *
 * Currently, only used for tracking incomplete RTP data reads
 */
```

[↑ Back to docs](rtsp_h_docs.md)

### `typedef`

```

typedef enum {
  RTP_PARSE_SKIP,
```

[↑ Back to docs](rtsp_h_docs.md)


## U

### `USE_HYPER`

```
 ***************************************************************************/
#ifdef USE_HYPER
#define CURL_DISABLE_RTSP 1
```

[↑ Back to docs](rtsp_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](rtsp_h_docs.md)

### `unique`

```
/****************************************************************************
 * RTSP unique setup
 **************************************************...
```

[↑ Back to docs](rtsp_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rtsp_h_docs.md)

### `used`

```
 *
 * Currently, only used for tracking incomplete RTP data reads
 */
```

[↑ Back to docs](rtsp_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](rtsp_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](rtsp_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rtsp_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](rtsp_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rtsp_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rtsp_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
