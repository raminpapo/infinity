# Keywords Index: cf-socket.h

**Source:** `third_party/curl/lib/cf-socket.h`
**Total Keywords:** 254

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-socket_h_docs.md)

### `API`

```
/*
 * The Curl_sockaddr_ex structure is basically libcurl's external API
 * curl_sockaddr structure with enough space available to directly hold any
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Assign`

```
/**
 * Assign the address `ai` to the Curl_sockaddr_ex `dest` and
 * set the transport used.
```

[↑ Back to docs](cf-socket_h_docs.md)

### `accept`

```
/**
 * Replace the listen socket with the accept()ed one.
 */
```

[↑ Back to docs](cf-socket_h_docs.md)

### `accordingly`

```
 *
 * Fill in 'addr' and 'sockfd' accordingly if OK is returned. If the open
 * socket callback is set, used that!
```

[↑ Back to docs](cf-socket_h_docs.md)

### `addr`

```
#include "nonblock.h" /* for curlx_nonblock(), formerly Curl_nonblock() */
#include "sockaddr.h"

```

[↑ Back to docs](cf-socket_h_docs.md)

### `address`

```
 * curl_sockaddr structure with enough space available to directly hold any
 * protocol-specific address structures. The variable declared here will b...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `addrlen`

```
  int protocol;
  unsigned int addrlen;
  union {
```

[↑ Back to docs](cf-socket_h_docs.md)

### `all`

```
/*
 * The Curl_sockaddr_ex structure is basically libcurl's external API
 * curl_sockaddr structure with enough space available to directly hold any
```

[↑ Back to docs](cf-socket_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-socket_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-socket_h_docs.md)

### `any`

```
 * The Curl_sockaddr_ex structure is basically libcurl's external API
 * curl_sockaddr structure with enough space available to directly hold any
 * p...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-socket_h_docs.md)

### `around`

```

   Work-around: Make the Socket Send Buffer Size Larger Than the Program Send
   Buffer Size
```

[↑ Back to docs](cf-socket_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-socket_h_docs.md)


## B

### `Buffer`

```

   Work-around: Make the Socket Send Buffer Size Larger Than the Program Send
   Buffer Size
```

[↑ Back to docs](cf-socket_h_docs.md)

### `based`

```
/*
 * Create a socket based on info from 'conn' and 'ai'.
 *
```

[↑ Back to docs](cf-socket_h_docs.md)

### `basically`

```
/*
 * The Curl_sockaddr_ex structure is basically libcurl's external API
 * curl_sockaddr structure with enough space available to directly hold any
```

[↑ Back to docs](cf-socket_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-socket_h_docs.md)

### `been`

```
 * used to pass / receive data to/from the fopensocket callback if this has
 * been set, before that, it is initialized from parameters.
 */
```

[↑ Back to docs](cf-socket_h_docs.md)

### `before`

```
 * used to pass / receive data to/from the fopensocket callback if this has
 * been set, before that, it is initialized from parameters.
 */
```

[↑ Back to docs](cf-socket_h_docs.md)

### `buff`

```
    struct sockaddr addr;
    struct Curl_sockaddr_storage buff;
  } _sa_ex_u;
```

[↑ Back to docs](cf-socket_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-socket_h_docs.md)

### `CURLcode`

```
*/
CURLcode Curl_parse_interface(const char *input, size_t len,
                              char **dev, char **iface, char **host);
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Create`

```
/*
 * Create a socket based on info from 'conn' and 'ai'.
 *
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Creates`

```
/**
 * Creates a cfilter that opens a TCP socket to the given address
 * when calling its `connect` implementation.
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Curl_addrinfo`

```

struct Curl_addrinfo;
struct Curl_cfilter;
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Curl_cf_socket_peek`

```
 */
CURLcode Curl_cf_socket_peek(struct Curl_cfilter *cf,
                             struct Curl_easy *data,
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Curl_cf_tcp_create`

```
 */
CURLcode Curl_cf_tcp_create(struct Curl_cfilter **pcf,
                            struct Curl_easy *data,
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Curl_cf_udp_create`

```
 */
CURLcode Curl_cf_udp_create(struct Curl_cfilter **pcf,
                            struct Curl_easy *data,
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Curl_cf_unix_create`

```
 */
CURLcode Curl_cf_unix_create(struct Curl_cfilter **pcf,
                             struct Curl_easy *data,
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Curl_cfilter`

```
struct Curl_addrinfo;
struct Curl_cfilter;
struct Curl_easy;
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Curl_cft_tcp`

```

extern struct Curl_cftype Curl_cft_tcp;
extern struct Curl_cftype Curl_cft_udp;
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Curl_cft_tcp_accept`

```
extern struct Curl_cftype Curl_cft_unix;
extern struct Curl_cftype Curl_cft_tcp_accept;

```

[↑ Back to docs](cf-socket_h_docs.md)

### `Curl_cft_udp`

```
extern struct Curl_cftype Curl_cft_tcp;
extern struct Curl_cftype Curl_cft_udp;
extern struct Curl_cftype Curl_cft_unix;
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Curl_cft_unix`

```
extern struct Curl_cftype Curl_cft_udp;
extern struct Curl_cftype Curl_cft_unix;
extern struct Curl_cftype Curl_cft_tcp_accept;
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Curl_cftype`

```

extern struct Curl_cftype Curl_cft_tcp;
extern struct Curl_cftype Curl_cft_udp;
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Curl_conn_tcp_accepted_set`

```
 */
CURLcode Curl_conn_tcp_accepted_set(struct Curl_easy *data,
                                    struct connectdata *conn,
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Curl_conn_tcp_listen_set`

```
 */
CURLcode Curl_conn_tcp_listen_set(struct Curl_easy *data,
                                  struct connectdata *conn,
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Curl_easy`

```
struct Curl_cfilter;
struct Curl_easy;
struct connectdata;
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Curl_nonblock`

```

#include "nonblock.h" /* for curlx_nonblock(), formerly Curl_nonblock() */
#include "sockaddr.h"
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Curl_nop_stmt`

```
#else
#define Curl_sndbuf_init(y) Curl_nop_stmt
#endif
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Curl_parse_interface`

```
*/
CURLcode Curl_parse_interface(const char *input, size_t len,
                              char **dev, char **iface, char **host);
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Curl_sndbuf_init`

```
*/
void Curl_sndbuf_init(curl_socket_t sockfd);
#else
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Curl_sock_assign_addr`

```
 */
void Curl_sock_assign_addr(struct Curl_sockaddr_ex *dest,
                           const struct Curl_addrinfo *ai,
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Curl_sockaddr_ex`

```
struct connectdata;
struct Curl_sockaddr_ex;
struct ip_quadruple;
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Curl_sockaddr_storage`

```
    struct sockaddr addr;
    struct Curl_sockaddr_storage buff;
  } _sa_ex_u;
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Curl_socket_close`

```

int Curl_socket_close(struct Curl_easy *data, struct connectdata *conn,
                      curl_socket_t sock);
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Curl_socket_open`

```
 */
CURLcode Curl_socket_open(struct Curl_easy *data,
                            const struct Curl_addrinfo *ai,
```

[↑ Back to docs](cf-socket_h_docs.md)

### `callback`

```
 * protocol-specific address structures. The variable declared here will be
 * used to pass / receive data to/from the fopensocket callback if this ha...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `called`

```
 * used in happy eyeballing. Once selected for use, its `_active()`
 * method needs to be called.
 */
```

[↑ Back to docs](cf-socket_h_docs.md)

### `calling`

```
 * Creates a cfilter that opens a TCP socket to the given address
 * when calling its `connect` implementation.
 * The filter will not touch any conne...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `can`

```
 * when calling its `connect` implementation.
 * The filter will not touch any connection/data flags and can be
 * used in happy eyeballing. Once sele...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `cfilter`

```
struct Curl_addrinfo;
struct Curl_cfilter;
struct Curl_easy;
```

[↑ Back to docs](cf-socket_h_docs.md)

### `char`

```
*/
CURLcode Curl_parse_interface(const char *input, size_t len,
                              char **dev, char **iface, char **host);
```

[↑ Back to docs](cf-socket_h_docs.md)

### `com`

```

   https://support.microsoft.com/kb/823764

```

[↑ Back to docs](cf-socket_h_docs.md)

### `conn`

```
struct Curl_easy;
struct connectdata;
struct Curl_sockaddr_ex;
```

[↑ Back to docs](cf-socket_h_docs.md)

### `connect`

```
struct Curl_easy;
struct connectdata;
struct Curl_sockaddr_ex;
```

[↑ Back to docs](cf-socket_h_docs.md)

### `connectdata`

```
struct Curl_easy;
struct connectdata;
struct Curl_sockaddr_ex;
```

[↑ Back to docs](cf-socket_h_docs.md)

### `connection`

```
 * when calling its `connect` implementation.
 * The filter will not touch any connection/data flags and can be
 * used in happy eyeballing. Once sele...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `const`

```
*/
CURLcode Curl_parse_interface(const char *input, size_t len,
                              char **dev, char **iface, char **host);
```

[↑ Back to docs](cf-socket_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-socket_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-socket_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-socket_h_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](cf-socket_h_docs.md)

### `curl_sockaddr`

```
 * The Curl_sockaddr_ex structure is basically libcurl's external API
 * curl_sockaddr structure with enough space available to directly hold any
 * p...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `curl_socket_t`

```
                            int transport,
                            curl_socket_t *sockfd);

```

[↑ Back to docs](cf-socket_h_docs.md)

### `curlx_nonblock`

```

#include "nonblock.h" /* for curlx_nonblock(), formerly Curl_nonblock() */
#include "sockaddr.h"
```

[↑ Back to docs](cf-socket_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-socket_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-socket_h_docs.md)

### `data`

```
struct Curl_easy;
struct connectdata;
struct Curl_sockaddr_ex;
```

[↑ Back to docs](cf-socket_h_docs.md)

### `declared`

```
 * curl_sockaddr structure with enough space available to directly hold any
 * protocol-specific address structures. The variable declared here will b...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_CF_SOCKET_H
#define HEADER_CURL_CF_SOCKET_H
/***************************************************************************
```

[↑ Back to docs](cf-socket_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-socket_h_docs.md)

### `descriptor`

```
 * The filter owns all returned values.
 * @param psock             pointer to hold socket descriptor or NULL
 * @param paddr             pointer to h...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `dest`

```
/**
 * Assign the address `ai` to the Curl_sockaddr_ex `dest` and
 * set the transport used.
```

[↑ Back to docs](cf-socket_h_docs.md)

### `dev`

```
CURLcode Curl_parse_interface(const char *input, size_t len,
                              char **dev, char **iface, char **host);

```

[↑ Back to docs](cf-socket_h_docs.md)

### `directly`

```
 * The Curl_sockaddr_ex structure is basically libcurl's external API
 * curl_sockaddr structure with enough space available to directly hold any
 * p...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-socket_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-socket_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-socket_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-socket_h_docs.md)

### `else`

```
void Curl_sndbuf_init(curl_socket_t sockfd);
#else
#define Curl_sndbuf_init(y) Curl_nop_stmt
```

[↑ Back to docs](cf-socket_h_docs.md)

### `endif`

```
#define Curl_sndbuf_init(y) Curl_nop_stmt
#endif

```

[↑ Back to docs](cf-socket_h_docs.md)

### `enough`

```
 * The Curl_sockaddr_ex structure is basically libcurl's external API
 * curl_sockaddr structure with enough space available to directly hold any
 * p...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `error`

```
 * @param pip               pointer to get IP quadruple or NULL
 * Returns error if the filter is of invalid type.
 */
```

[↑ Back to docs](cf-socket_h_docs.md)

### `experience`

```
/* When you run a program that uses the Windows Sockets API, you may
   experience slow performance when you copy data to a TCP server.

```

[↑ Back to docs](cf-socket_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-socket_h_docs.md)

### `extern`

```
/*
 * The Curl_sockaddr_ex structure is basically libcurl's external API
 * curl_sockaddr structure with enough space available to directly hold any
```

[↑ Back to docs](cf-socket_h_docs.md)

### `external`

```
/*
 * The Curl_sockaddr_ex structure is basically libcurl's external API
 * curl_sockaddr structure with enough space available to directly hold any
```

[↑ Back to docs](cf-socket_h_docs.md)

### `eyeballing`

```
 * The filter will not touch any connection/data flags and can be
 * used in happy eyeballing. Once selected for use, its `_active()`
 * method needs ...
```

[↑ Back to docs](cf-socket_h_docs.md)


## F

### `Fill`

```
 *
 * Fill in 'addr' and 'sockfd' accordingly if OK is returned. If the open
 * socket callback is set, used that!
```

[↑ Back to docs](cf-socket_h_docs.md)

### `family`

```
struct Curl_sockaddr_ex {
  int family;
  int socktype;
```

[↑ Back to docs](cf-socket_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-socket_h_docs.md)

### `filter`

```
struct Curl_addrinfo;
struct Curl_cfilter;
struct Curl_easy;
```

[↑ Back to docs](cf-socket_h_docs.md)

### `flags`

```
 * when calling its `connect` implementation.
 * The filter will not touch any connection/data flags and can be
 * used in happy eyeballing. Once sele...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `fopensocket`

```
 * protocol-specific address structures. The variable declared here will be
 * used to pass / receive data to/from the fopensocket callback if this ha...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `for`

```

#include "nonblock.h" /* for curlx_nonblock(), formerly Curl_nonblock() */
#include "sockaddr.h"
```

[↑ Back to docs](cf-socket_h_docs.md)

### `formerly`

```

#include "nonblock.h" /* for curlx_nonblock(), formerly Curl_nonblock() */
#include "sockaddr.h"
```

[↑ Back to docs](cf-socket_h_docs.md)

### `from`

```
 * protocol-specific address structures. The variable declared here will be
 * used to pass / receive data to/from the fopensocket callback if this ha...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cf-socket_h_docs.md)


## G

### `get`

```
 * @param paddr             pointer to hold addr reference or NULL
 * @param pip               pointer to get IP quadruple or NULL
 * Returns error if...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `given`

```
/**
 * Creates a cfilter that opens a TCP socket to the given address
 * when calling its `connect` implementation.
```

[↑ Back to docs](cf-socket_h_docs.md)


## H

### `HEADER_CURL_CF_SOCKET_H`

```
#ifndef HEADER_CURL_CF_SOCKET_H
#define HEADER_CURL_CF_SOCKET_H
```

[↑ Back to docs](cf-socket_h_docs.md)

### `happy`

```
 * The filter will not touch any connection/data flags and can be
 * used in happy eyeballing. Once selected for use, its `_active()`
 * method needs ...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `has`

```
 * protocol-specific address structures. The variable declared here will be
 * used to pass / receive data to/from the fopensocket callback if this ha...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-socket_h_docs.md)

### `here`

```
 * curl_sockaddr structure with enough space available to directly hold any
 * protocol-specific address structures. The variable declared here will b...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `hold`

```
 * The Curl_sockaddr_ex structure is basically libcurl's external API
 * curl_sockaddr structure with enough space available to directly hold any
 * p...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `host`

```
/*
 * Parse interface option, and return the interface name and the host part.
*/
```

[↑ Back to docs](cf-socket_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-socket_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-socket_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cf-socket_h_docs.md)

### `iface`

```
CURLcode Curl_parse_interface(const char *input, size_t len,
                              char **dev, char **iface, char **host);

```

[↑ Back to docs](cf-socket_h_docs.md)

### `ifdef`

```

#ifdef USE_WINSOCK
/* When you run a program that uses the Windows Sockets API, you may
```

[↑ Back to docs](cf-socket_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_CF_SOCKET_H
#define HEADER_CURL_CF_SOCKET_H
```

[↑ Back to docs](cf-socket_h_docs.md)

### `implementation`

```
 * Creates a cfilter that opens a TCP socket to the given address
 * when calling its `connect` implementation.
 * The filter will not touch any conne...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-socket_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](cf-socket_h_docs.md)

### `info`

```

struct Curl_addrinfo;
struct Curl_cfilter;
```

[↑ Back to docs](cf-socket_h_docs.md)

### `initialized`

```
 * used to pass / receive data to/from the fopensocket callback if this has
 * been set, before that, it is initialized from parameters.
 */
```

[↑ Back to docs](cf-socket_h_docs.md)

### `input`

```
*/
CURLcode Curl_parse_interface(const char *input, size_t len,
                              char **dev, char **iface, char **host);
```

[↑ Back to docs](cf-socket_h_docs.md)

### `int`

```
struct Curl_sockaddr_ex {
  int family;
  int socktype;
```

[↑ Back to docs](cf-socket_h_docs.md)

### `interface`

```
/*
 * Parse interface option, and return the interface name and the host part.
*/
```

[↑ Back to docs](cf-socket_h_docs.md)

### `invalid`

```
 * @param pip               pointer to get IP quadruple or NULL
 * Returns error if the filter is of invalid type.
 */
```

[↑ Back to docs](cf-socket_h_docs.md)

### `ip_quadruple`

```
struct Curl_sockaddr_ex;
struct ip_quadruple;

```

[↑ Back to docs](cf-socket_h_docs.md)

### `its`

```
 * Creates a cfilter that opens a TCP socket to the given address
 * when calling its `connect` implementation.
 * The filter will not touch any conne...
```

[↑ Back to docs](cf-socket_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-socket_h_docs.md)

### `keeps`

```
/**
 * Creates a cfilter that keeps a listening socket.
 */
```

[↑ Back to docs](cf-socket_h_docs.md)


## L

### `Larger`

```

   Work-around: Make the Socket Send Buffer Size Larger Than the Program Send
   Buffer Size
```

[↑ Back to docs](cf-socket_h_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cf-socket_h_docs.md)

### `len`

```
  int protocol;
  unsigned int addrlen;
  union {
```

[↑ Back to docs](cf-socket_h_docs.md)

### `libcurl`

```
/*
 * The Curl_sockaddr_ex structure is basically libcurl's external API
 * curl_sockaddr structure with enough space available to directly hold any
```

[↑ Back to docs](cf-socket_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-socket_h_docs.md)

### `listen`

```
/**
 * Creates a cfilter that keeps a listening socket.
 */
```

[↑ Back to docs](cf-socket_h_docs.md)

### `listening`

```
/**
 * Creates a cfilter that keeps a listening socket.
 */
```

[↑ Back to docs](cf-socket_h_docs.md)


## M

### `Make`

```

   Work-around: Make the Socket Send Buffer Size Larger Than the Program Send
   Buffer Size
```

[↑ Back to docs](cf-socket_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-socket_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-socket_h_docs.md)

### `method`

```
 * used in happy eyeballing. Once selected for use, its `_active()`
 * method needs to be called.
 */
```

[↑ Back to docs](cf-socket_h_docs.md)

### `microsoft`

```

   https://support.microsoft.com/kb/823764

```

[↑ Back to docs](cf-socket_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-socket_h_docs.md)


## N

### `NULL`

```
 * The filter owns all returned values.
 * @param psock             pointer to hold socket descriptor or NULL
 * @param paddr             pointer to h...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `name`

```
/*
 * Parse interface option, and return the interface name and the host part.
*/
```

[↑ Back to docs](cf-socket_h_docs.md)

### `needs`

```
 * used in happy eyeballing. Once selected for use, its `_active()`
 * method needs to be called.
 */
```

[↑ Back to docs](cf-socket_h_docs.md)

### `nonblock`

```

#include "nonblock.h" /* for curlx_nonblock(), formerly Curl_nonblock() */
#include "sockaddr.h"
```

[↑ Back to docs](cf-socket_h_docs.md)

### `not`

```
 * when calling its `connect` implementation.
 * The filter will not touch any connection/data flags and can be
 * used in happy eyeballing. Once sele...
```

[↑ Back to docs](cf-socket_h_docs.md)


## O

### `Once`

```
 * The filter will not touch any connection/data flags and can be
 * used in happy eyeballing. Once selected for use, its `_active()`
 * method needs ...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `one`

```
/**
 * Replace the listen socket with the accept()ed one.
 */
```

[↑ Back to docs](cf-socket_h_docs.md)

### `open`

```
 * protocol-specific address structures. The variable declared here will be
 * used to pass / receive data to/from the fopensocket callback if this ha...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `opens`

```
 * protocol-specific address structures. The variable declared here will be
 * used to pass / receive data to/from the fopensocket callback if this ha...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-socket_h_docs.md)

### `option`

```
/*
 * Parse interface option, and return the interface name and the host part.
*/
```

[↑ Back to docs](cf-socket_h_docs.md)

### `owns`

```
 * Peek at the socket and remote ip/port the socket filter is using.
 * The filter owns all returned values.
 * @param psock             pointer to ho...
```

[↑ Back to docs](cf-socket_h_docs.md)


## P

### `Parse`

```
/*
 * Parse interface option, and return the interface name and the host part.
*/
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Peek`

```
/**
 * Peek at the socket and remote ip/port the socket filter is using.
 * The filter owns all returned values.
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Program`

```

   Work-around: Make the Socket Send Buffer Size Larger Than the Program Send
   Buffer Size
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `paddr`

```
 * @param psock             pointer to hold socket descriptor or NULL
 * @param paddr             pointer to hold addr reference or NULL
 * @param pip...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `param`

```
 * used to pass / receive data to/from the fopensocket callback if this has
 * been set, before that, it is initialized from parameters.
 */
```

[↑ Back to docs](cf-socket_h_docs.md)

### `parameters`

```
 * used to pass / receive data to/from the fopensocket callback if this has
 * been set, before that, it is initialized from parameters.
 */
```

[↑ Back to docs](cf-socket_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `pass`

```
 * protocol-specific address structures. The variable declared here will be
 * used to pass / receive data to/from the fopensocket callback if this ha...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `pcf`

```
 */
CURLcode Curl_cf_tcp_create(struct Curl_cfilter **pcf,
                            struct Curl_easy *data,
```

[↑ Back to docs](cf-socket_h_docs.md)

### `performance`

```
/* When you run a program that uses the Windows Sockets API, you may
   experience slow performance when you copy data to a TCP server.

```

[↑ Back to docs](cf-socket_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `pip`

```
 * @param paddr             pointer to hold addr reference or NULL
 * @param pip               pointer to get IP quadruple or NULL
 * Returns error if...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `pointer`

```
 * The filter owns all returned values.
 * @param psock             pointer to hold socket descriptor or NULL
 * @param paddr             pointer to h...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `port`

```
                            struct Curl_sockaddr_ex *addr,
                            int transport,
                            curl_socket_t *sockf...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `program`

```
#ifdef USE_WINSOCK
/* When you run a program that uses the Windows Sockets API, you may
   experience slow performance when you copy data to a TCP ser...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `protocol`

```
 * curl_sockaddr structure with enough space available to directly hold any
 * protocol-specific address structures. The variable declared here will b...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `psock`

```
 * The filter owns all returned values.
 * @param psock             pointer to hold socket descriptor or NULL
 * @param paddr             pointer to h...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-socket_h_docs.md)


## Q

### `quadruple`

```
struct Curl_sockaddr_ex;
struct ip_quadruple;

```

[↑ Back to docs](cf-socket_h_docs.md)


## R

### `Replace`

```
/**
 * Replace the listen socket with the accept()ed one.
 */
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Returns`

```
 * @param pip               pointer to get IP quadruple or NULL
 * Returns error if the filter is of invalid type.
 */
```

[↑ Back to docs](cf-socket_h_docs.md)

### `receive`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `reference`

```
 * @param psock             pointer to hold socket descriptor or NULL
 * @param paddr             pointer to hold addr reference or NULL
 * @param pip...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `remote`

```
/**
 * Peek at the socket and remote ip/port the socket filter is using.
 * The filter owns all returned values.
```

[↑ Back to docs](cf-socket_h_docs.md)

### `return`

```
/*
 * Parse interface option, and return the interface name and the host part.
*/
```

[↑ Back to docs](cf-socket_h_docs.md)

### `returned`

```
 *
 * Fill in 'addr' and 'sockfd' accordingly if OK is returned. If the open
 * socket callback is set, used that!
```

[↑ Back to docs](cf-socket_h_docs.md)

### `run`

```
#ifdef USE_WINSOCK
/* When you run a program that uses the Windows Sockets API, you may
   experience slow performance when you copy data to a TCP ser...
```

[↑ Back to docs](cf-socket_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Send`

```

   Work-around: Make the Socket Send Buffer Size Larger Than the Program Send
   Buffer Size
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Size`

```

   Work-around: Make the Socket Send Buffer Size Larger Than the Program Send
   Buffer Size
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Socket`

```
#ifdef USE_WINSOCK
/* When you run a program that uses the Windows Sockets API, you may
   experience slow performance when you copy data to a TCP ser...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Sockets`

```
#ifdef USE_WINSOCK
/* When you run a program that uses the Windows Sockets API, you may
   experience slow performance when you copy data to a TCP ser...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-socket_h_docs.md)

### `sa_addr`

```
};
#define sa_addr _sa_ex_u.addr

```

[↑ Back to docs](cf-socket_h_docs.md)

### `selected`

```
 * The filter will not touch any connection/data flags and can be
 * used in happy eyeballing. Once selected for use, its `_active()`
 * method needs ...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-socket_h_docs.md)

### `server`

```
/* When you run a program that uses the Windows Sockets API, you may
   experience slow performance when you copy data to a TCP server.

```

[↑ Back to docs](cf-socket_h_docs.md)

### `set`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](cf-socket_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `size_t`

```
*/
CURLcode Curl_parse_interface(const char *input, size_t len,
                              char **dev, char **iface, char **host);
```

[↑ Back to docs](cf-socket_h_docs.md)

### `slow`

```
/* When you run a program that uses the Windows Sockets API, you may
   experience slow performance when you copy data to a TCP server.

```

[↑ Back to docs](cf-socket_h_docs.md)

### `sock`

```
#include "nonblock.h" /* for curlx_nonblock(), formerly Curl_nonblock() */
#include "sockaddr.h"

```

[↑ Back to docs](cf-socket_h_docs.md)

### `sockaddr`

```
#include "nonblock.h" /* for curlx_nonblock(), formerly Curl_nonblock() */
#include "sockaddr.h"

```

[↑ Back to docs](cf-socket_h_docs.md)

### `socket`

```
 * protocol-specific address structures. The variable declared here will be
 * used to pass / receive data to/from the fopensocket callback if this ha...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `sockfd`

```
 *
 * Fill in 'addr' and 'sockfd' accordingly if OK is returned. If the open
 * socket callback is set, used that!
```

[↑ Back to docs](cf-socket_h_docs.md)

### `sockindex`

```
                                  struct connectdata *conn,
                                  int sockindex,
                                  curl_so...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `socktype`

```
  int family;
  int socktype;
  int protocol;
```

[↑ Back to docs](cf-socket_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-socket_h_docs.md)

### `space`

```
 * The Curl_sockaddr_ex structure is basically libcurl's external API
 * curl_sockaddr structure with enough space available to directly hold any
 * p...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `specific`

```
 * curl_sockaddr structure with enough space available to directly hold any
 * protocol-specific address structures. The variable declared here will b...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `struct`

```

struct Curl_addrinfo;
struct Curl_cfilter;
```

[↑ Back to docs](cf-socket_h_docs.md)

### `structure`

```
/*
 * The Curl_sockaddr_ex structure is basically libcurl's external API
 * curl_sockaddr structure with enough space available to directly hold any
```

[↑ Back to docs](cf-socket_h_docs.md)

### `structures`

```
 * curl_sockaddr structure with enough space available to directly hold any
 * protocol-specific address structures. The variable declared here will b...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `support`

```

   https://support.microsoft.com/kb/823764

```

[↑ Back to docs](cf-socket_h_docs.md)


## T

### `TCP`

```
/* When you run a program that uses the Windows Sockets API, you may
   experience slow performance when you copy data to a TCP server.

```

[↑ Back to docs](cf-socket_h_docs.md)

### `Than`

```

   Work-around: Make the Socket Send Buffer Size Larger Than the Program Send
   Buffer Size
```

[↑ Back to docs](cf-socket_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-socket_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `that`

```
 * used to pass / receive data to/from the fopensocket callback if this has
 * been set, before that, it is initialized from parameters.
 */
```

[↑ Back to docs](cf-socket_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-socket_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `touch`

```
 * when calling its `connect` implementation.
 * The filter will not touch any connection/data flags and can be
 * used in happy eyeballing. Once sele...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `transport`

```
                            struct Curl_sockaddr_ex *addr,
                            int transport,
                            curl_socket_t *sockf...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `type`

```
  int family;
  int socktype;
  int protocol;
```

[↑ Back to docs](cf-socket_h_docs.md)


## U

### `UDP`

```
/**
 * Creates a cfilter that opens a UDP socket to the given address
 * when calling its `connect` implementation.
```

[↑ Back to docs](cf-socket_h_docs.md)

### `UNIX`

```
/**
 * Creates a cfilter that opens a UNIX socket to the given address
 * when calling its `connect` implementation.
```

[↑ Back to docs](cf-socket_h_docs.md)

### `USE_WINSOCK`

```

#ifdef USE_WINSOCK
/* When you run a program that uses the Windows Sockets API, you may
```

[↑ Back to docs](cf-socket_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cf-socket_h_docs.md)

### `union`

```
  unsigned int addrlen;
  union {
    struct sockaddr addr;
```

[↑ Back to docs](cf-socket_h_docs.md)

### `unsigned`

```
  int protocol;
  unsigned int addrlen;
  union {
```

[↑ Back to docs](cf-socket_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-socket_h_docs.md)

### `used`

```
 * protocol-specific address structures. The variable declared here will be
 * used to pass / receive data to/from the fopensocket callback if this ha...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `uses`

```
#ifdef USE_WINSOCK
/* When you run a program that uses the Windows Sockets API, you may
   experience slow performance when you copy data to a TCP ser...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `using`

```
/**
 * Peek at the socket and remote ip/port the socket filter is using.
 * The filter owns all returned values.
```

[↑ Back to docs](cf-socket_h_docs.md)


## V

### `values`

```
 * Peek at the socket and remote ip/port the socket filter is using.
 * The filter owns all returned values.
 * @param psock             pointer to ho...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `variable`

```
 * curl_sockaddr structure with enough space available to directly hold any
 * protocol-specific address structures. The variable declared here will b...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `void`

```
*/
void Curl_sndbuf_init(curl_socket_t sockfd);
#else
```

[↑ Back to docs](cf-socket_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-socket_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-socket_h_docs.md)

### `When`

```
#ifdef USE_WINSOCK
/* When you run a program that uses the Windows Sockets API, you may
   experience slow performance when you copy data to a TCP ser...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Windows`

```
#ifdef USE_WINSOCK
/* When you run a program that uses the Windows Sockets API, you may
   experience slow performance when you copy data to a TCP ser...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `Work`

```

   Work-around: Make the Socket Send Buffer Size Larger Than the Program Send
   Buffer Size
```

[↑ Back to docs](cf-socket_h_docs.md)

### `when`

```
/* When you run a program that uses the Windows Sockets API, you may
   experience slow performance when you copy data to a TCP server.

```

[↑ Back to docs](cf-socket_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-socket_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `will`

```
 * curl_sockaddr structure with enough space available to directly hold any
 * protocol-specific address structures. The variable declared here will b...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `with`

```
 * The Curl_sockaddr_ex structure is basically libcurl's external API
 * curl_sockaddr structure with enough space available to directly hold any
 * p...
```

[↑ Back to docs](cf-socket_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-socket_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-socket_h_docs.md)


## _

### `_active`

```
 * The filter will not touch any connection/data flags and can be
 * used in happy eyeballing. Once selected for use, its `_active()`
 * method needs ...
```

[↑ Back to docs](cf-socket_h_docs.md)

### `_sa_ex_u`

```
    struct Curl_sockaddr_storage buff;
  } _sa_ex_u;
};
```

[↑ Back to docs](cf-socket_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
