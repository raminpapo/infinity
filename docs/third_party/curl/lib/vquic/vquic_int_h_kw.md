# Keywords Index: vquic_int.h

**Source:** `third_party/curl/lib/vquic/vquic_int.h`
**Total Keywords:** 170

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic_int_h_docs.md)

### `address`

```
  curl_socket_t sockfd; /* connected UDP socket */
  struct sockaddr_storage local_addr; /* address socket is bound to */
  socklen_t local_addrlen; /...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `after`

```
  size_t gsolen; /* length of individual packets in send buf */
  size_t split_len; /* if != 0, buffer length after which GSO differs */
  size_t spli...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_int_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_int_h_docs.md)

### `announce`

```
#define MAX_UDP_PAYLOAD_SIZE  1452
/* Default QUIC connection timeout we announce from our side */
#define CURL_QUIC_MAX_IDLE_MS   (120 * 1000)
```

[↑ Back to docs](vquic_int_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_int_h_docs.md)

### `attempted`

```
  struct curltime first_byte_at;     /* when first byte was recvd */
  struct curltime last_op; /* last (attempted) send/recv operation */
  struct cu...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_int_h_docs.md)


## B

### `BIT`

```
#endif
  BIT(got_first_byte); /* if first byte was received */
  BIT(no_gso); /* do not use gso on sending */
```

[↑ Back to docs](vquic_int_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic_int_h_docs.md)

### `bound`

```
  curl_socket_t sockfd; /* connected UDP socket */
  struct sockaddr_storage local_addr; /* address socket is bound to */
  socklen_t local_addrlen; /...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `buf`

```
#include "curl_setup.h"
#include "bufq.h"

```

[↑ Back to docs](vquic_int_h_docs.md)

### `buffer`

```

  struct bufq sendbuf; /* buffer for sending one or more packets */
  struct curltime first_byte_at;     /* when first byte was recvd */
```

[↑ Back to docs](vquic_int_h_docs.md)

### `bufq`

```
#include "curl_setup.h"
#include "bufq.h"

```

[↑ Back to docs](vquic_int_h_docs.md)

### `byte`

```
  struct bufq sendbuf; /* buffer for sending one or more packets */
  struct curltime first_byte_at;     /* when first byte was recvd */
  struct curl...
```

[↑ Back to docs](vquic_int_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_int_h_docs.md)

### `CURL_QUIC_MAX_IDLE_MS`

```
/* Default QUIC connection timeout we announce from our side */
#define CURL_QUIC_MAX_IDLE_MS   (120 * 1000)

```

[↑ Back to docs](vquic_int_h_docs.md)

### `CURLcode`

```

CURLcode vquic_ctx_init(struct cf_quic_ctx *qctx);
void vquic_ctx_free(struct cf_quic_ctx *qctx);
```

[↑ Back to docs](vquic_int_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic_int_h_docs.md)

### `Curl_cfilter`

```

void vquic_push_blocked_pkt(struct Curl_cfilter *cf,
                            struct cf_quic_ctx *qctx,
```

[↑ Back to docs](vquic_int_h_docs.md)

### `Curl_easy`

```
CURLcode vquic_send_blocked_pkts(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
                                 st...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `cf_quic_ctx`

```

struct cf_quic_ctx {
  curl_socket_t sockfd; /* connected UDP socket */
```

[↑ Back to docs](vquic_int_h_docs.md)

### `char`

```

typedef CURLcode vquic_recv_pkt_cb(const unsigned char *pkt, size_t pktlen,
                                   struct sockaddr_storage *remote_addr,
```

[↑ Back to docs](vquic_int_h_docs.md)

### `connected`

```
struct cf_quic_ctx {
  curl_socket_t sockfd; /* connected UDP socket */
  struct sockaddr_storage local_addr; /* address socket is bound to */
```

[↑ Back to docs](vquic_int_h_docs.md)

### `connection`

```
#define MAX_UDP_PAYLOAD_SIZE  1452
/* Default QUIC connection timeout we announce from our side */
#define CURL_QUIC_MAX_IDLE_MS   (120 * 1000)
```

[↑ Back to docs](vquic_int_h_docs.md)

### `const`

```
                            struct cf_quic_ctx *qctx,
                            const uint8_t *pkt, size_t pktlen, size_t gsolen);

```

[↑ Back to docs](vquic_int_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_int_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_int_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_int_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"
#include "bufq.h"
```

[↑ Back to docs](vquic_int_h_docs.md)

### `curl_socket_t`

```
struct cf_quic_ctx {
  curl_socket_t sockfd; /* connected UDP socket */
  struct sockaddr_storage local_addr; /* address socket is bound to */
```

[↑ Back to docs](vquic_int_h_docs.md)

### `curltime`

```
  struct bufq sendbuf; /* buffer for sending one or more packets */
  struct curltime first_byte_at;     /* when first byte was recvd */
  struct curl...
```

[↑ Back to docs](vquic_int_h_docs.md)


## D

### `DEBUGBUILD`

```
  size_t split_gsolen; /* length of individual packets after split_len */
#ifdef DEBUGBUILD
  int wblock_percent; /* percent of writes doing EAGAIN */
```

[↑ Back to docs](vquic_int_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic_int_h_docs.md)

### `Default`

```
#define MAX_UDP_PAYLOAD_SIZE  1452
/* Default QUIC connection timeout we announce from our side */
#define CURL_QUIC_MAX_IDLE_MS   (120 * 1000)
```

[↑ Back to docs](vquic_int_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic_int_h_docs.md)

### `data`

```
CURLcode vquic_send_blocked_pkts(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
                                 st...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_VQUIC_QUIC_INT_H
#define HEADER_CURL_VQUIC_QUIC_INT_H
/***************************************************************************
```

[↑ Back to docs](vquic_int_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_int_h_docs.md)

### `differs`

```
  size_t gsolen; /* length of individual packets in send buf */
  size_t split_len; /* if != 0, buffer length after which GSO differs */
  size_t spli...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_int_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic_int_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_int_h_docs.md)

### `doing`

```
#ifdef DEBUGBUILD
  int wblock_percent; /* percent of writes doing EAGAIN */
#endif
```

[↑ Back to docs](vquic_int_h_docs.md)


## E

### `EAGAIN`

```
#ifdef DEBUGBUILD
  int wblock_percent; /* percent of writes doing EAGAIN */
#endif
```

[↑ Back to docs](vquic_int_h_docs.md)

### `ecn`

```
                                   struct sockaddr_storage *remote_addr,
                                   socklen_t remote_addrlen, int ecn,
       ...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vquic_int_h_docs.md)

### `endif`

```
  int wblock_percent; /* percent of writes doing EAGAIN */
#endif
  BIT(got_first_byte); /* if first byte was received */
```

[↑ Back to docs](vquic_int_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vquic_int_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_int_h_docs.md)

### `first`

```
  struct bufq sendbuf; /* buffer for sending one or more packets */
  struct curltime first_byte_at;     /* when first byte was recvd */
  struct curl...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `first_byte_at`

```
  struct bufq sendbuf; /* buffer for sending one or more packets */
  struct curltime first_byte_at;     /* when first byte was recvd */
  struct curl...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `for`

```

  struct bufq sendbuf; /* buffer for sending one or more packets */
  struct curltime first_byte_at;     /* when first byte was recvd */
```

[↑ Back to docs](vquic_int_h_docs.md)

### `from`

```
#define MAX_UDP_PAYLOAD_SIZE  1452
/* Default QUIC connection timeout we announce from our side */
#define CURL_QUIC_MAX_IDLE_MS   (120 * 1000)
```

[↑ Back to docs](vquic_int_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](vquic_int_h_docs.md)


## G

### `GSO`

```
  size_t gsolen; /* length of individual packets in send buf */
  size_t split_len; /* if != 0, buffer length after which GSO differs */
  size_t spli...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `got_first_byte`

```
#endif
  BIT(got_first_byte); /* if first byte was received */
  BIT(no_gso); /* do not use gso on sending */
```

[↑ Back to docs](vquic_int_h_docs.md)

### `gso`

```
  struct curltime last_io; /* last successful socket IO */
  size_t gsolen; /* length of individual packets in send buf */
  size_t split_len; /* if !...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `gsolen`

```
  struct curltime last_io; /* last successful socket IO */
  size_t gsolen; /* length of individual packets in send buf */
  size_t split_len; /* if !...
```

[↑ Back to docs](vquic_int_h_docs.md)


## H

### `HEADER_CURL_VQUIC_QUIC_INT_H`

```
#ifndef HEADER_CURL_VQUIC_QUIC_INT_H
#define HEADER_CURL_VQUIC_QUIC_INT_H
```

[↑ Back to docs](vquic_int_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic_int_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_int_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_int_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vquic_int_h_docs.md)

### `ifdef`

```

#ifdef USE_HTTP3

```

[↑ Back to docs](vquic_int_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_VQUIC_QUIC_INT_H
#define HEADER_CURL_VQUIC_QUIC_INT_H
```

[↑ Back to docs](vquic_int_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vquic_int_h_docs.md)

### `include`

```

#include "curl_setup.h"
#include "bufq.h"
```

[↑ Back to docs](vquic_int_h_docs.md)

### `individual`

```
  struct curltime last_io; /* last successful socket IO */
  size_t gsolen; /* length of individual packets in send buf */
  size_t split_len; /* if !...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `int`

```
#ifdef DEBUGBUILD
  int wblock_percent; /* percent of writes doing EAGAIN */
#endif
```

[↑ Back to docs](vquic_int_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vquic_int_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vquic_int_h_docs.md)

### `last`

```
  struct curltime first_byte_at;     /* when first byte was recvd */
  struct curltime last_op; /* last (attempted) send/recv operation */
  struct cu...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `last_io`

```
  struct curltime last_op; /* last (attempted) send/recv operation */
  struct curltime last_io; /* last successful socket IO */
  size_t gsolen; /* l...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `last_op`

```
  struct curltime first_byte_at;     /* when first byte was recvd */
  struct curltime last_op; /* last (attempted) send/recv operation */
  struct cu...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `length`

```
  struct sockaddr_storage local_addr; /* address socket is bound to */
  socklen_t local_addrlen; /* length of local address */

```

[↑ Back to docs](vquic_int_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_int_h_docs.md)

### `local`

```
  curl_socket_t sockfd; /* connected UDP socket */
  struct sockaddr_storage local_addr; /* address socket is bound to */
  socklen_t local_addrlen; /...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `local_addr`

```
  curl_socket_t sockfd; /* connected UDP socket */
  struct sockaddr_storage local_addr; /* address socket is bound to */
  socklen_t local_addrlen; /...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `local_addrlen`

```
  struct sockaddr_storage local_addr; /* address socket is bound to */
  socklen_t local_addrlen; /* length of local address */

```

[↑ Back to docs](vquic_int_h_docs.md)


## M

### `MAX_PKT_BURST`

```

#define MAX_PKT_BURST 10
#define MAX_UDP_PAYLOAD_SIZE  1452
```

[↑ Back to docs](vquic_int_h_docs.md)

### `MAX_UDP_PAYLOAD_SIZE`

```
#define MAX_PKT_BURST 10
#define MAX_UDP_PAYLOAD_SIZE  1452
/* Default QUIC connection timeout we announce from our side */
```

[↑ Back to docs](vquic_int_h_docs.md)

### `max_pkts`

```
                            struct cf_quic_ctx *qctx,
                            size_t max_pkts,
                            vquic_recv_pkt_cb *recv...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_int_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_int_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_int_h_docs.md)

### `more`

```

  struct bufq sendbuf; /* buffer for sending one or more packets */
  struct curltime first_byte_at;     /* when first byte was recvd */
```

[↑ Back to docs](vquic_int_h_docs.md)


## N

### `no_gso`

```
  BIT(got_first_byte); /* if first byte was received */
  BIT(no_gso); /* do not use gso on sending */
};
```

[↑ Back to docs](vquic_int_h_docs.md)

### `not`

```
  BIT(got_first_byte); /* if first byte was received */
  BIT(no_gso); /* do not use gso on sending */
};
```

[↑ Back to docs](vquic_int_h_docs.md)


## O

### `one`

```

  struct bufq sendbuf; /* buffer for sending one or more packets */
  struct curltime first_byte_at;     /* when first byte was recvd */
```

[↑ Back to docs](vquic_int_h_docs.md)

### `operation`

```
  struct curltime first_byte_at;     /* when first byte was recvd */
  struct curltime last_op; /* last (attempted) send/recv operation */
  struct cu...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_int_h_docs.md)

### `our`

```
#define MAX_UDP_PAYLOAD_SIZE  1452
/* Default QUIC connection timeout we announce from our side */
#define CURL_QUIC_MAX_IDLE_MS   (120 * 1000)
```

[↑ Back to docs](vquic_int_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `packets`

```

  struct bufq sendbuf; /* buffer for sending one or more packets */
  struct curltime first_byte_at;     /* when first byte was recvd */
```

[↑ Back to docs](vquic_int_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `percent`

```
#ifdef DEBUGBUILD
  int wblock_percent; /* percent of writes doing EAGAIN */
#endif
```

[↑ Back to docs](vquic_int_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `pkt`

```

void vquic_push_blocked_pkt(struct Curl_cfilter *cf,
                            struct cf_quic_ctx *qctx,
```

[↑ Back to docs](vquic_int_h_docs.md)

### `pktlen`

```
                            struct cf_quic_ctx *qctx,
                            const uint8_t *pkt, size_t pktlen, size_t gsolen);

```

[↑ Back to docs](vquic_int_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_int_h_docs.md)


## Q

### `QUIC`

```
#ifndef HEADER_CURL_VQUIC_QUIC_INT_H
#define HEADER_CURL_VQUIC_QUIC_INT_H
```

[↑ Back to docs](vquic_int_h_docs.md)

### `qctx`

```

CURLcode vquic_ctx_init(struct cf_quic_ctx *qctx);
void vquic_ctx_free(struct cf_quic_ctx *qctx);
```

[↑ Back to docs](vquic_int_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `recv`

```
  struct bufq sendbuf; /* buffer for sending one or more packets */
  struct curltime first_byte_at;     /* when first byte was recvd */
  struct curl...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `recv_cb`

```
                            size_t max_pkts,
                            vquic_recv_pkt_cb *recv_cb, void *userp);

```

[↑ Back to docs](vquic_int_h_docs.md)

### `recvd`

```
  struct bufq sendbuf; /* buffer for sending one or more packets */
  struct curltime first_byte_at;     /* when first byte was recvd */
  struct curl...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `remote_addr`

```
typedef CURLcode vquic_recv_pkt_cb(const unsigned char *pkt, size_t pktlen,
                                   struct sockaddr_storage *remote_addr,
 ...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `remote_addrlen`

```
                                   struct sockaddr_storage *remote_addr,
                                   socklen_t remote_addrlen, int ecn,
       ...
```

[↑ Back to docs](vquic_int_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vquic_int_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic_int_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_int_h_docs.md)

### `send`

```

  struct bufq sendbuf; /* buffer for sending one or more packets */
  struct curltime first_byte_at;     /* when first byte was recvd */
```

[↑ Back to docs](vquic_int_h_docs.md)

### `sendbuf`

```

  struct bufq sendbuf; /* buffer for sending one or more packets */
  struct curltime first_byte_at;     /* when first byte was recvd */
```

[↑ Back to docs](vquic_int_h_docs.md)

### `sending`

```

  struct bufq sendbuf; /* buffer for sending one or more packets */
  struct curltime first_byte_at;     /* when first byte was recvd */
```

[↑ Back to docs](vquic_int_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `side`

```
#define MAX_UDP_PAYLOAD_SIZE  1452
/* Default QUIC connection timeout we announce from our side */
#define CURL_QUIC_MAX_IDLE_MS   (120 * 1000)
```

[↑ Back to docs](vquic_int_h_docs.md)

### `size_t`

```
  struct curltime last_io; /* last successful socket IO */
  size_t gsolen; /* length of individual packets in send buf */
  size_t split_len; /* if !...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `sockaddr_storage`

```
  curl_socket_t sockfd; /* connected UDP socket */
  struct sockaddr_storage local_addr; /* address socket is bound to */
  socklen_t local_addrlen; /...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `socket`

```
struct cf_quic_ctx {
  curl_socket_t sockfd; /* connected UDP socket */
  struct sockaddr_storage local_addr; /* address socket is bound to */
```

[↑ Back to docs](vquic_int_h_docs.md)

### `sockfd`

```
struct cf_quic_ctx {
  curl_socket_t sockfd; /* connected UDP socket */
  struct sockaddr_storage local_addr; /* address socket is bound to */
```

[↑ Back to docs](vquic_int_h_docs.md)

### `socklen_t`

```
  struct sockaddr_storage local_addr; /* address socket is bound to */
  socklen_t local_addrlen; /* length of local address */

```

[↑ Back to docs](vquic_int_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_int_h_docs.md)

### `split_gsolen`

```
  size_t split_len; /* if != 0, buffer length after which GSO differs */
  size_t split_gsolen; /* length of individual packets after split_len */
#if...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `split_len`

```
  size_t gsolen; /* length of individual packets in send buf */
  size_t split_len; /* if != 0, buffer length after which GSO differs */
  size_t spli...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `struct`

```

struct cf_quic_ctx {
  curl_socket_t sockfd; /* connected UDP socket */
```

[↑ Back to docs](vquic_int_h_docs.md)

### `successful`

```
  struct curltime last_op; /* last (attempted) send/recv operation */
  struct curltime last_io; /* last successful socket IO */
  size_t gsolen; /* l...
```

[↑ Back to docs](vquic_int_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_int_h_docs.md)

### `tail_gsolen`

```
                               struct cf_quic_ctx *qctx, size_t gsolen,
                               size_t tail_len, size_t tail_gsolen);

```

[↑ Back to docs](vquic_int_h_docs.md)

### `tail_len`

```
                               struct cf_quic_ctx *qctx, size_t gsolen,
                               size_t tail_len, size_t tail_gsolen);

```

[↑ Back to docs](vquic_int_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_int_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `timeout`

```
#define MAX_UDP_PAYLOAD_SIZE  1452
/* Default QUIC connection timeout we announce from our side */
#define CURL_QUIC_MAX_IDLE_MS   (120 * 1000)
```

[↑ Back to docs](vquic_int_h_docs.md)

### `typedef`

```

typedef CURLcode vquic_recv_pkt_cb(const unsigned char *pkt, size_t pktlen,
                                   struct sockaddr_storage *remote_addr,
```

[↑ Back to docs](vquic_int_h_docs.md)


## U

### `UDP`

```
#define MAX_PKT_BURST 10
#define MAX_UDP_PAYLOAD_SIZE  1452
/* Default QUIC connection timeout we announce from our side */
```

[↑ Back to docs](vquic_int_h_docs.md)

### `USE_HTTP3`

```

#ifdef USE_HTTP3

```

[↑ Back to docs](vquic_int_h_docs.md)

### `uint8_t`

```
                            struct cf_quic_ctx *qctx,
                            const uint8_t *pkt, size_t pktlen, size_t gsolen);

```

[↑ Back to docs](vquic_int_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](vquic_int_h_docs.md)

### `unsigned`

```

typedef CURLcode vquic_recv_pkt_cb(const unsigned char *pkt, size_t pktlen,
                                   struct sockaddr_storage *remote_addr,
```

[↑ Back to docs](vquic_int_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_int_h_docs.md)

### `userp`

```
                                   socklen_t remote_addrlen, int ecn,
                                   void *userp);

```

[↑ Back to docs](vquic_int_h_docs.md)


## V

### `void`

```
CURLcode vquic_ctx_init(struct cf_quic_ctx *qctx);
void vquic_ctx_free(struct cf_quic_ctx *qctx);

```

[↑ Back to docs](vquic_int_h_docs.md)

### `vquic_ctx_free`

```
CURLcode vquic_ctx_init(struct cf_quic_ctx *qctx);
void vquic_ctx_free(struct cf_quic_ctx *qctx);

```

[↑ Back to docs](vquic_int_h_docs.md)

### `vquic_ctx_init`

```

CURLcode vquic_ctx_init(struct cf_quic_ctx *qctx);
void vquic_ctx_free(struct cf_quic_ctx *qctx);
```

[↑ Back to docs](vquic_int_h_docs.md)

### `vquic_ctx_update_time`

```

void vquic_ctx_update_time(struct cf_quic_ctx *qctx);

```

[↑ Back to docs](vquic_int_h_docs.md)

### `vquic_flush`

```

CURLcode vquic_flush(struct Curl_cfilter *cf, struct Curl_easy *data,
                     struct cf_quic_ctx *qctx);
```

[↑ Back to docs](vquic_int_h_docs.md)

### `vquic_push_blocked_pkt`

```

void vquic_push_blocked_pkt(struct Curl_cfilter *cf,
                            struct cf_quic_ctx *qctx,
```

[↑ Back to docs](vquic_int_h_docs.md)

### `vquic_recv_packets`

```

CURLcode vquic_recv_packets(struct Curl_cfilter *cf,
                            struct Curl_easy *data,
```

[↑ Back to docs](vquic_int_h_docs.md)

### `vquic_recv_pkt_cb`

```

typedef CURLcode vquic_recv_pkt_cb(const unsigned char *pkt, size_t pktlen,
                                   struct sockaddr_storage *remote_addr,
```

[↑ Back to docs](vquic_int_h_docs.md)

### `vquic_send`

```

CURLcode vquic_send_blocked_pkts(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](vquic_int_h_docs.md)

### `vquic_send_blocked_pkts`

```

CURLcode vquic_send_blocked_pkts(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](vquic_int_h_docs.md)

### `vquic_send_tail_split`

```

CURLcode vquic_send_tail_split(struct Curl_cfilter *cf, struct Curl_easy *data,
                               struct cf_quic_ctx *qctx, size_t gsole...
```

[↑ Back to docs](vquic_int_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic_int_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic_int_h_docs.md)

### `was`

```
  struct bufq sendbuf; /* buffer for sending one or more packets */
  struct curltime first_byte_at;     /* when first byte was recvd */
  struct curl...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `wblock_percent`

```
#ifdef DEBUGBUILD
  int wblock_percent; /* percent of writes doing EAGAIN */
#endif
```

[↑ Back to docs](vquic_int_h_docs.md)

### `when`

```
  struct bufq sendbuf; /* buffer for sending one or more packets */
  struct curltime first_byte_at;     /* when first byte was recvd */
  struct curl...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_int_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic_int_h_docs.md)

### `writes`

```
#ifdef DEBUGBUILD
  int wblock_percent; /* percent of writes doing EAGAIN */
#endif
```

[↑ Back to docs](vquic_int_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_int_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_int_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
